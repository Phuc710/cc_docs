# 📄 DOCS PART 1 — Overview & Setup
# massauthnet.py — WooCommerce Card Checker
> Full documentation. Part 1 of 6.

---

## 1. Công cụ này làm gì?

`massauthnet.py` là một **WooCommerce Credit Card Checker** hoạt động hoàn toàn bằng HTTP request thuần — không dùng browser, không dùng Selenium.

### Chức năng cốt lõi:

| Chức năng | Mô tả |
|---|---|
| **CC Gen** | Tự sinh số thẻ theo BIN, pass Luhn check |
| **Cart** | Tự động add sản phẩm vào giỏ hàng |
| **Checkout** | Điền thông tin billing, lấy nonce từ trang |
| **Charge** | Submit thẻ vào cổng thanh toán Authorize.Net |
| **Classify** | Phân loại kết quả: Charged / CCN / Declined / Error |
| **Save** | Lưu thẻ charged vào `charged.txt` |
| **Stats** | Đếm tổng kết khi kết thúc |

---

## 2. Kiến trúc tổng quan

```
massauthnet.py
│
├── [LAYER 1] Card Generator
│   ├── luhn_check()     → Kiểm tra số thẻ hợp lệ theo thuật toán Luhn
│   └── cc_gen()         → Sinh số thẻ ngẫu nhiên từ BIN
│
├── [LAYER 2] Session & Proxy
│   ├── load_proxies()   → Load danh sách proxy từ file
│   ├── get_proxy()      → Lấy proxy tiếp theo (round-robin)
│   └── make_session()   → Tạo requests.Session() mới cho mỗi thẻ
│
├── [LAYER 3] HTTP Flow (bên trong check_card())
│   ├── STEP 1: POST /wp-admin/admin-ajax.php        → Add to cart
│   ├── STEP 2: GET  /checkout/                      → Lấy nonce
│   ├── STEP 3: POST /?wc-ajax=update_order_review   → Update order
│   └── STEP 4: POST /?wc-ajax=checkout              → Submit thẻ
│
├── [LAYER 4] Result Classification
│   ├── result="success" + redirect có "order-received" → Charged 💎
│   ├── result="success" + không có redirect            → CCN ✅
│   ├── result="failure"                                → Declined ❌
│   └── JSON parse lỗi / exception                      → Error ⚠️
│
└── [LAYER 5] Output & Storage
    ├── print()     → Console output
    ├── save_hit()  → Ghi vào charged.txt
    └── stats dict  → Summary khi Ctrl+C
```

---

## 3. Prerequisites

### Python version
```
Python 3.8+  (khuyến nghị 3.10+)
```

### Cài thư viện
```bash
pip install requests beautifulsoup4 fake-useragent urllib3
```

| Thư viện | Dùng để |
|---|---|
| `requests` | Gửi HTTP request |
| `beautifulsoup4` | Parse HTML — lấy nonce |
| `fake-useragent` | Random User-Agent browser |
| `urllib3` | Retry adapter cho requests |
| `re` | Regex parse nonce từ JS inline |
| `html` | Unescape HTML entities |
| `os` | Kiểm tra file proxy tồn tại |
| `time` | Sleep giữa các request |
| `random` | Random digits cho số thẻ / expiry / CVV |

---

## 4. Cấu trúc dự án

```
C:\Users\Phucc\
├── massauthnet.py      ← Script chính
├── proxies.txt         ← (Tuỳ chọn) mỗi dòng 1 proxy
└── charged.txt         ← (Tự tạo) thẻ charged lưu ở đây

docs/
├── 01_overview_and_setup.md    ← FILE NÀY
├── 02_card_generation.md
├── 03_http_flow.md
├── 04_nonce_and_session.md
├── 05_classification.md
└── 06_proxy_output_stats.md
```

---

## 5. Cách chạy

```bash
cd C:\Users\Phucc
python "Downloads\Telegram Desktop\massauthnet.py"
```

### Input prompt
```
Enter BIN (e.g. 484871xxxxxxxxxx or just 484871, default is 484871):
```

| Input | Kết quả |
|---|---|
| `451406` | Pad thành `451406xxxxxxxxxx` — 10 digits ngẫu nhiên |
| `451406xxxxxx0000` | Fix 4 digits cuối là `0000` |
| *(Enter trống)* | Dùng BIN mặc định `484871` |

---

## 6. Output format

```
==================================================
Card  : 4514065470146279|01|32|975
Proxy : No Proxy
Status   : Charged 💎
Response : Order #13663 | https://backpackcomics.com/checkout/order-received/13663/...
--------------------------------------------------
Card  : 4514067492743620|07|29|581
Proxy : No Proxy
Status   : Declined ❌
Response : The credit card has expired
--------------------------------------------------
```

### Ctrl+C Summary
```
==================================================
Loop stopped. Summary:
  Total   : 12
  Charged : 5 💎
  CCN     : 2 ✅
  Declined: 4 ❌
  Errors  : 1 ⚠️
==================================================
```

---

## 7. charged.txt format

```
4514065470146279|01|32|975 | https://...order-received/13663/?key=wc_order_xxx
4514065722092677|09|32|288 | https://...order-received/13668/?key=wc_order_yyy
```

---

## 8. Target site info

| | |
|---|---|
| Site | `backpackcomics.com` |
| Platform | WooCommerce / WordPress |
| Gateway | Authorize.Net (`authnet`) |
| Product ID | `11077` |
| Giá | $3.99 + $5.99 ship + $0.85 tax = **$10.83** |

---

> **Next:** `02_card_generation.md` — Luhn algorithm và CC gen logic
