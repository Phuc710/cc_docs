# 📄 DOCS PART 4 — Nonce, Session & Cookie
# massauthnet.py — WooCommerce Card Checker
> Full documentation. Part 4 of 6.

---

## 1. Nonce là gì?

**Nonce** = "Number used ONCE" — token bảo mật WordPress tạo ra để chống **CSRF (Cross-Site Request Forgery)**.

Mỗi khi mày submit một form trên WordPress, server kiểm tra xem nonce có hợp lệ không trước khi xử lý.

### WooCommerce dùng 2 loại nonce

| Nonce | Dùng ở đâu | Tạo bởi |
|---|---|---|
| `update_order_review_nonce` | STEP 3 — Update order | `wp_create_nonce('update-order-review')` |
| `process_checkout_nonce` | STEP 4 — Submit payment | `wp_create_nonce('woocommerce-process_checkout')` |

---

## 2. Tại sao `update_order_review_nonce` giống nhau cho mọi thẻ?

Từ output thực tế:
```
Card 1: update_order_review_nonce = 27e1e3ad72
Card 2: update_order_review_nonce = 27e1e3ad72
Card 3: update_order_review_nonce = 27e1e3ad72
```

**Lý do:** WordPress tạo nonce dựa trên:
```
nonce = hash( action + user_id + session_token + time_ceil )
```

- `action` = `"update-order-review"` → cố định
- `user_id` = `0` (guest, không login) → cố định
- `session_token` = hash của WP session → **giống nhau cho cùng 1 IP không login**
- `time_ceil` = `ceil(time / 43200)` → thay đổi mỗi **12 tiếng**

→ Với guest user cùng IP, nonce sẽ giống nhau trong vòng 12 tiếng. **Đây là behavior bình thường của WordPress**, không phải bug.

### Còn `process_checkout_nonce` thì sao?

```
Card 1: process_checkout_nonce = cfc71ca91e
Card 2: process_checkout_nonce = 186856ed3e
Card 3: process_checkout_nonce = 72618416de
```

Nonce này **khác nhau** vì session cookie WooCommerce (`woocommerce_session_xxx`) được tạo mới mỗi lần add to cart, nên session_token thay đổi → nonce thay đổi.

---

## 3. Session Isolation — Mỗi thẻ 1 session riêng

### Tại sao cần fresh session?

Nếu dùng chung 1 session:
- Cookie từ order cũ còn đó → WooCommerce nghĩ đang continue order cũ
- Cart state bị reuse → nonce checkout có thể bị invalidate
- Site có thể track và block dễ hơn

### Code tạo fresh session

```python
def check_card(card):
    # ...
    proxy = get_proxy()
    session = make_session(proxy)   # ← Tạo Session MỚI cho mỗi thẻ
```

```python
def make_session(proxy=None):
    session = requests.Session()    # ← Session hoàn toàn mới, không share cookies

    # Retry adapter: tự retry khi gặp 5xx errors
    retry = Retry(
        total=2,              # Retry tối đa 2 lần
        backoff_factor=0.5,   # Chờ 0.5s, 1s giữa các retry
        status_forcelist=[500, 502, 503, 504]  # Retry khi gặp các status này
    )
    adapter = HTTPAdapter(max_retries=retry)
    session.mount('https://', adapter)
    session.mount('http://', adapter)

    if proxy:
        session.proxies.update(proxy)

    return session
```

### requests.Session() làm gì tự động?

| Feature | Mô tả |
|---|---|
| **Cookie persistence** | Tự lưu và gửi cookies qua các request |
| **Connection pooling** | Tái sử dụng TCP connection (nhanh hơn) |
| **Header persistence** | Có thể set headers mặc định cho cả session |
| **Proxy routing** | Route mọi request qua proxy đã config |

---

## 4. Cookie Flow Chi Tiết

WooCommerce dùng cookies để track cart và session. Đây là toàn bộ flow cookie:

### STEP 1 — Add to cart
```
Gửi: (không có cookie)
Nhận: WooCommerce set cookie tự động qua Set-Cookie header:
  - woocommerce_session_xxxxx = session token
  - wp_woocommerce_session_xxxxx = session data

Từ JSON response ta lấy thêm:
  - cart_hash = "8f8b3d18..."  (lưu vào biến, không phải cookie)
```

### STEP 2 — Get checkout
```
Gửi cookies (tự động từ session):
  - woocommerce_session_xxxxx (từ STEP 1)
  + woocommerce_cart_hash = "8f8b3d18..."  (manual, từ STEP 1)

Nhận: Trang HTML với nonces
```

### STEP 3 — Update order
```
Gửi cookies:
  - woocommerce_items_in_cart = 1       (manual)
  - woocommerce_cart_hash = "8f8b3d18..." (manual)
  + session cookies (auto)

Nhận: JSON confirmation
```

### STEP 4 — Submit payment
```
Gửi: (session cookies tự động, không manual cookie)
Nhận: JSON với result/redirect/messages
```

> **Lưu ý:** `requests.Session()` tự động handle `Set-Cookie` headers và gửi lại cookies đúng domain. Ta chỉ cần manual set những cookie "nhân tạo" mà không có trong response header.

---

## 5. Retry Adapter — Cơ chế tự retry

```python
retry = Retry(
    total=2,
    backoff_factor=0.5,
    status_forcelist=[500, 502, 503, 504]
)
```

### Khi nào retry?

| HTTP Status | Ý nghĩa | Hành động |
|---|---|---|
| `500` | Internal Server Error | Retry |
| `502` | Bad Gateway | Retry |
| `503` | Service Unavailable | Retry |
| `504` | Gateway Timeout | Retry |
| `200` | OK | Không retry |
| `403` | Forbidden | **Không retry** (đã bị block) |
| `404` | Not Found | **Không retry** |

### Backoff timing

```
Lần 1 fail → chờ 0.5s → retry
Lần 2 fail → chờ 1.0s → retry
Lần 3 fail → raise exception
```

Công thức: `wait = backoff_factor × (2 ^ retry_number)`
- Retry 1: `0.5 × 2^0 = 0.5s`
- Retry 2: `0.5 × 2^1 = 1.0s`

---

## 6. User-Agent Rotation

```python
us = UserAgent()
useragent = us.random
```

`fake-useragent` library trả về User-Agent ngẫu nhiên từ database các browser thật:

```
Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 ... Chrome/135.0.0.0
Mozilla/5.0 (Windows NT 10.0; Win64; x64) ... Chrome/135.0.0.0
Mozilla/5.0 (iPhone; CPU iPhone OS 18_3_2 ...) ... Safari/604.1
Mozilla/5.0 (X11; CrOS x86_64 14541.0.0) ... Chrome/133.0.0.0
```

User-Agent được dùng nhất quán trong **toàn bộ** một lần check (cùng 1 thẻ), vì:
- Browser thật không đổi UA giữa các request
- Site dùng UA để detect bot nếu thay đổi giữa chừng

---

## 7. Header `sec-ch-ua` và Fingerprint

```python
'sec-ch-ua'         : '"Chromium";v="137", "Not/A)Brand";v="24"',
'sec-ch-ua-mobile'  : '?1',
'sec-ch-ua-platform': '"Android"',
```

**Client Hints** — headers mà Chrome mới gửi để identify browser. Hardcoded ở đây nhưng phải match với UA (nếu UA là Chrome/Android thì `sec-ch-ua-mobile: ?1` và `platform: "Android"` là đúng).

Các `sec-fetch-*` headers:
```python
'sec-fetch-dest' : 'empty'    # Request không phải document/image/...
'sec-fetch-mode' : 'cors'     # Cross-origin request (AJAX)
'sec-fetch-site' : 'same-origin'  # Cùng domain
```

Server dùng những headers này để verify request trông như từ browser thật.

---

> **Next:** `05_classification.md` — Phân loại kết quả Charged/CCN/Declined/Error
