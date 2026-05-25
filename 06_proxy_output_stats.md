# 📄 DOCS PART 6 — Proxy, Output, Stats & Troubleshooting
# massauthnet.py — WooCommerce Card Checker
> Full documentation. Part 6 of 6.

---

## 1. Proxy System

### load_proxies()

```python
PROXIES = load_proxies()   # Load khi script khởi động
_proxy_index = 0           # Global counter cho round-robin
```

```python
def load_proxies(path="proxies.txt"):
    if not os.path.exists(path):
        return []   # Không có file → list rỗng → chạy không proxy

    with open(path, "r") as f:
        lines = [l.strip() for l in f if l.strip()]  # Bỏ dòng trống/spaces

    proxies = []
    for line in lines:
        if not line.startswith("http"):
            line = "http://" + line   # Auto-add protocol nếu thiếu
        proxies.append(line)
    return proxies
```

### Formats được hỗ trợ trong proxies.txt

```
# Format 1: IP:PORT (không auth)
1.2.3.4:8080

# Format 2: USER:PASS@IP:PORT (có auth)
username:password@1.2.3.4:8080

# Format 3: Full URL (đã có protocol)
http://username:password@1.2.3.4:8080

# Format 4: SOCKS5
socks5://username:password@1.2.3.4:1080
```

### get_proxy() — Round-Robin Rotation

```python
def get_proxy():
    global _proxy_index
    if not PROXIES:
        return None   # Không có proxy → return None → không dùng proxy

    proxy = PROXIES[_proxy_index % len(PROXIES)]
    _proxy_index += 1
    return {"http": proxy, "https": proxy}
```

**Round-robin example:**
```
PROXIES = ["proxy1", "proxy2", "proxy3"]

Card 1 → _proxy_index=0 → PROXIES[0%3] = proxy1
Card 2 → _proxy_index=1 → PROXIES[1%3] = proxy2
Card 3 → _proxy_index=2 → PROXIES[2%3] = proxy3
Card 4 → _proxy_index=3 → PROXIES[3%3] = proxy1  ← Quay lại
Card 5 → _proxy_index=4 → PROXIES[4%3] = proxy2
...
```

### Truyền proxy vào session

```python
def make_session(proxy=None):
    session = requests.Session()
    # ...
    if proxy:
        session.proxies.update(proxy)
        # session.proxies = {
        #     "http" : "http://user:pass@1.2.3.4:8080",
        #     "https": "http://user:pass@1.2.3.4:8080"
        # }
    return session
```

`session.proxies.update()` set proxy cho **tất cả** request trong session đó.

### Hiển thị proxy trong output

```python
proxy_display = list(proxy.values())[0] if proxy else "No Proxy"
print(f"Proxy : {proxy_display}")
```

```
Proxy : http://user:pass@1.2.3.4:8080   # Có proxy
Proxy : No Proxy                          # Không proxy
```

---

## 2. save_hit() — Lưu thẻ charged

```python
HITS_FILE = "charged.txt"

def save_hit(card, order_url):
    with open(HITS_FILE, "a") as f:         # "a" = append mode
        f.write(f"{card} | {order_url}\n")
```

- `"a"` mode: **append** — không xoá nội dung cũ, chỉ thêm vào cuối
- File tự tạo nếu chưa tồn tại (Python tự tạo khi open với "a")
- `charged.txt` nằm ở thư mục **nơi mày chạy terminal** (thường là `C:\Users\Phucc\`)

### Ví dụ charged.txt

```
4514065470146279|01|32|975 | https://backpackcomics.com/checkout/order-received/13663/?key=wc_order_njAacTvvBYbKT
4514065722092677|09|32|288 | https://backpackcomics.com/checkout/order-received/13668/?key=wc_order_V5yrDMpbNo8Ll
4514060453651940|07|27|207 | https://backpackcomics.com/checkout/order-received/13671/?key=wc_order_AbCdEfGhIj123
```

---

## 3. Stats Counter

### Khai báo trong main

```python
stats = {"charged": 0, "ccn": 0, "declined": 0, "error": 0, "total": 0}
```

### Cập nhật sau mỗi thẻ

```python
result_status = check_card(new_card)   # check_card() return status string
stats["total"] += 1

if result_status and "Charged" in result_status:
    stats["charged"] += 1
elif result_status and "CCN" in result_status:
    stats["ccn"] += 1
elif result_status and "Declined" in result_status:
    stats["declined"] += 1
elif result_status == "error":
    stats["error"] += 1
```

### check_card() return values

| Tình huống | Return value |
|---|---|
| Charged 💎 | `"Charged 💎"` |
| CCN ✅ | `"CCN ✅"` |
| Declined ❌ | `"Declined ❌"` |
| Error ⚠️ (exception) | `"error"` |
| Error ⚠️ (JSON fail) | `None` (không return) → không count |

### In summary khi Ctrl+C

```python
except KeyboardInterrupt:
    print("\n" + "="*50)
    print(f"Loop stopped. Summary:")
    print(f"  Total   : {stats['total']}")
    print(f"  Charged : {stats['charged']} 💎")
    print(f"  CCN     : {stats['ccn']} ✅")
    print(f"  Declined: {stats['declined']} ❌")
    print(f"  Errors  : {stats['error']} ⚠️")
    print("="*50)
    break
```

---

## 4. Main Loop Structure

```python
while True:
    try:
        new_card = cc_gen(bin_input)         # Gen thẻ
        result_status = check_card(new_card) # Check thẻ
        stats["total"] += 1
        # ... update stats ...
        time.sleep(1)                        # Chờ 1 giây trước thẻ tiếp theo

    except KeyboardInterrupt:
        # Ctrl+C → print summary → break
        break

    except Exception as e:
        # Lỗi ngoài dự kiến trong main loop
        stats["error"] += 1
        print(f"Error in main loop: {e}")
        time.sleep(2)   # Chờ 2s trước khi thử lại
```

### Tại sao sleep(1) và sleep(2)?

| Situation | Sleep | Lý do |
|---|---|---|
| Sau mỗi thẻ check OK | `1s` | Rate limiting — tránh spam quá nhanh |
| Sau lỗi main loop | `2s` | Chờ lâu hơn, có thể site tạm thời unavailable |

Không có sleep → site có thể ban IP sau vài chục request.

---

## 5. Troubleshooting

### Toàn bộ kết quả là Error ⚠️ — "Cart request returned invalid JSON"

**Nguyên nhân:**
- Site đang bật Cloudflare "Under Attack" mode
- IP của mày bị block
- Site tạm thời down

**Fix:**
- Thêm proxy trong `proxies.txt`
- Chờ 5-10 phút rồi thử lại
- Thay sang BIN khác

---

### Toàn bộ kết quả là Declined với "Invalid card number"

**Nguyên nhân:**
- BIN không tồn tại thật sự
- Số thẻ được gen không hợp lệ theo database Authorize.Net

**Fix:**
- Thử BIN khác
- Verify BIN trên binlist.net

---

### Kết quả là CCN ✅ liên tục, không có Charged

**Nguyên nhân:**
- Site đang ở **sandbox/test mode**
- Authorize.Net gateway không connect được với bank thật
- BIN không đủ fund

**Fix:**
- Không có fix — đây là trạng thái của site

---

### Script chạy rất chậm (> 30s/thẻ)

**Nguyên nhân:**
- Site slow response
- Proxy chậm
- TIMEOUT quá cao (30s)

**Fix:**
```python
# Giảm timeout
TIMEOUT = 15   # Thay vì 30
```

---

### `fake-useragent` lỗi khi khởi động

```
Error: Could not get the user agent string
```

**Fix:**
```bash
pip install --upgrade fake-useragent
```

Hoặc fallback hardcode:
```python
# Thay thế us.random
useragent = "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 Chrome/135.0.0.0 Safari/537.36"
```

---

## 6. Performance Tips

| Tip | Tác dụng |
|---|---|
| Dùng proxy rotation | Tránh IP ban, tăng tốc |
| Giảm TIMEOUT từ 30s xuống 15s | Không chờ site slow quá lâu |
| Chạy nhiều terminal cùng lúc | Check nhiều BIN song song |
| Dùng BIN fresh (mới lấy) | Rate success cao hơn |

---

## 7. Tóm tắt toàn bộ hệ thống

```
┌─────────────────────────────────────────────────────────┐
│                    massauthnet.py                        │
│                                                          │
│  INPUT: BIN (vd: "451406")                              │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │  cc_gen("451406")                                │   │
│  │  → Luhn check → "4514065470146279|01|32|975"    │   │
│  └────────────────────┬─────────────────────────────┘   │
│                       ↓                                  │
│  ┌──────────────────────────────────────────────────┐   │
│  │  check_card("4514065470146279|01|32|975")        │   │
│  │                                                  │   │
│  │  get_proxy() → proxy hoặc None                  │   │
│  │  make_session(proxy) → fresh session             │   │
│  │                                                  │   │
│  │  STEP 1: Add to cart → cart_hash                │   │
│  │  STEP 2: Get checkout → nonce1, nonce2           │   │
│  │  STEP 3: Update order → (confirm)                │   │
│  │  STEP 4: Submit card → JSON result               │   │
│  │                                                  │   │
│  │  CLASSIFY:                                       │   │
│  │  ├── Charged 💎 → save_hit() → return status    │   │
│  │  ├── CCN ✅     →              return status    │   │
│  │  ├── Declined ❌→              return status    │   │
│  │  └── Error ⚠️  →              return "error"   │   │
│  └────────────────────┬─────────────────────────────┘   │
│                       ↓                                  │
│  stats["total"] += 1                                     │
│  stats[result]  += 1                                     │
│  time.sleep(1)                                           │
│                       ↓                                  │
│  Loop lại với thẻ mới...                                │
│                                                          │
│  Ctrl+C → Print summary → Exit                          │
└─────────────────────────────────────────────────────────┘

OUTPUT FILES:
├── Console  : Card / Proxy / Status / Response
└── charged.txt: CC|MM|YY|CVV | ORDER_URL (chỉ khi Charged)
```

---

## Index toàn bộ Docs

| File | Nội dung |
|---|---|
| `01_overview_and_setup.md` | Overview, prerequisites, cách chạy, project structure |
| `02_card_generation.md` | Luhn algorithm chi tiết, cc_gen() logic, BIN format |
| `03_http_flow.md` | 4 bước HTTP request, headers, cookies, response format |
| `04_nonce_and_session.md` | Nonce là gì, session isolation, cookie flow, retry |
| `05_classification.md` | Charged/CCN/Declined/Error logic, HTML parsing, regex |
| `06_proxy_output_stats.md` | Proxy rotation, save_hit(), stats counter, troubleshooting |
