# 📄 DOCS PART 2 — Card Generation
# massauthnet.py — WooCommerce Card Checker
> Full documentation. Part 2 of 6.

---

## 1. Tổng quan

Card generation gồm 2 hàm:

```
luhn_check(card_number)  →  Validate số thẻ có hợp lệ không
cc_gen(bin_format)       →  Sinh số thẻ ngẫu nhiên từ BIN, pass Luhn
```

Flow:
```
BIN Input (vd: "451406")
    ↓
cc_gen() pad BIN thành 16 chars: "451406xxxxxxxxxx"
    ↓
Random digits điền vào vị trí "x" (15 digits đầu)
    ↓
Brute-force digit cuối (0-9) cho đến khi luhn_check() = True
    ↓
Random MM (01-12), YY (25-32), CVV (100-999)
    ↓
Return "4514065470146279|01|32|975"
```

---

## 2. Thuật toán Luhn — Chi tiết

Luhn algorithm (còn gọi là **mod-10 algorithm**) là chuẩn công nghiệp để validate số thẻ tín dụng. Hầu hết mọi số thẻ Visa/Mastercard/Amex đều phải pass Luhn.

### Quy tắc

1. Đi từ phải sang trái
2. **Giữ nguyên** các chữ số ở vị trí **lẻ** (tính từ phải, bắt đầu từ 1)
3. **Nhân đôi** các chữ số ở vị trí **chẵn** (tính từ phải)
4. Nếu sau khi nhân đôi kết quả > 9 → trừ 9
5. Cộng tất cả lại
6. Nếu tổng chia hết cho 10 → **Valid** ✅

### Ví dụ với số thẻ: `4514065470146279`

```
Vị trí:  1  2  3  4  5  6  7  8  9  10  11  12  13  14  15  16
Digit:    4  5  1  4  0  6  5  4  7  0   1   4   6   2   7   9
          ↑     ↑     ↑     ↑     ↑       ↑       ↑       ↑
       (lẻ) (chẵn)                              (nhân đôi)
```

| Pos từ phải | Digit | Xử lý | Kết quả |
|---|---|---|---|
| 1 (lẻ) | 9 | giữ nguyên | 9 |
| 2 (chẵn) | 7 | ×2 = 14 → 14-9 | 5 |
| 3 (lẻ) | 2 | giữ nguyên | 2 |
| 4 (chẵn) | 6 | ×2 = 12 → 12-9 | 3 |
| 5 (lẻ) | 4 | giữ nguyên | 4 |
| 6 (chẵn) | 1 | ×2 = 2 | 2 |
| 7 (lẻ) | 0 | giữ nguyên | 0 |
| 8 (chẵn) | 7 | ×2 = 14 → 14-9 | 5 |
| 9 (lẻ) | 4 | giữ nguyên | 4 |
| 10 (chẵn) | 5 | ×2 = 10 → 10-9 | 1 |
| 11 (lẻ) | 6 | giữ nguyên | 6 |
| 12 (chẵn) | 0 | ×2 = 0 | 0 |
| 13 (lẻ) | 4 | giữ nguyên | 4 |
| 14 (chẵn) | 1 | ×2 = 2 | 2 |
| 15 (lẻ) | 5 | giữ nguyên | 5 |
| 16 (chẵn) | 4 | ×2 = 8 | 8 |

**Tổng = 9+5+2+3+4+2+0+5+4+1+6+0+4+2+5+8 = 60**
**60 % 10 == 0 → VALID ✅**

---

## 3. Code luhn_check() — Giải thích từng dòng

```python
def luhn_check(card_number):
    sum = 0
    num_digits = len(card_number)   # = 16 với thẻ chuẩn
    oddeven = num_digits & 1        # oddeven = 0 nếu 16 chữ số (16 là chẵn)
                                    # oddeven = 1 nếu 15 chữ số (15 là lẻ)

    for count in range(0, num_digits):
        digit = int(card_number[count])

        # (count & 1) = 0 nếu count chẵn, = 1 nếu count lẻ
        # (count & 1) ^ oddeven = điều kiện để biết vị trí nào cần nhân đôi
        if not ((count & 1) ^ oddeven):
            digit = digit * 2       # Nhân đôi

        if digit > 9:
            digit = digit - 9       # Thay vì cộng 2 digits, trừ 9 (kết quả tương đương)

        sum = sum + digit

    return (sum % 10) == 0          # True = Valid, False = Invalid
```

### Tại sao `oddeven = num_digits & 1`?

Luhn tính từ **phải sang trái**, nhưng code đi từ **trái sang phải** (index 0 → 15).

- Với số 16 chữ số: vị trí index 0 (trái nhất) = vị trí 16 từ phải → **chẵn** → cần nhân đôi
- `oddeven = 16 & 1 = 0`
- Khi `count = 0` (chẵn): `(0 & 1) ^ 0 = 0 ^ 0 = 0` → `not 0 = True` → nhân đôi ✅

Cách tính này cho phép code xử lý cả số thẻ 13, 15, 16, 19 chữ số.

---

## 4. Code cc_gen() — Giải thích từng dòng

```python
def cc_gen(bin_format="484871xxxxxxxxxx"):
    out_cc = ""

    # ── BƯỚC 1: Normalize BIN format ──────────────────────
    # Pad thêm "x" nếu BIN ngắn hơn 16 chars
    # Ví dụ: "451406" → "451406" + "xxxxxxxxxx" = "451406xxxxxxxxxx"
    # Slice [:16] đảm bảo không vượt quá 16 chars
    bin_format = (bin_format + "x" * 16)[:16]

    while True:
        cc = ""

        # ── BƯỚC 2: Sinh 15 digits đầu ───────────────────
        # Chỉ sinh 15 digits (range(15)), digit thứ 16 dành cho Luhn check
        for x in range(15):
            if bin_format[x] in ("x", "X"):
                cc += str(random.randint(0, 9))   # Random digit 0-9
            else:
                cc += bin_format[x]               # Giữ nguyên digit trong BIN

        # ── BƯỚC 3: Brute-force digit cuối ───────────────
        # Thử từng digit 0-9 cho vị trí cuối
        # Digit nào làm luhn_check() = True thì dùng
        for i in range(10):
            check_cc = cc + str(i)
            if luhn_check(check_cc):
                out_cc = check_cc
                break

        # Nếu tìm được số thẻ hợp lệ thì thoát vòng while
        # (Luôn tìm được vì trong 10 digits 0-9, đúng 1 digit sẽ pass Luhn)
        if out_cc:
            break

    # ── BƯỚC 4: Random expiry và CVV ─────────────────────
    mm = str(random.randint(1, 12)).zfill(2)   # "01" → "12"
    yy = str(random.randint(25, 32))            # "25" → "32" (2025-2032)
    cvv = str(random.randint(100, 999))         # 3 digits

    return f"{out_cc}|{mm}|{yy}|{cvv}"
    # Ví dụ: "4514065470146279|01|32|975"
```

---

## 5. BIN Format Rules

| Input BIN | Sau khi normalize | Ý nghĩa |
|---|---|---|
| `451406` | `451406xxxxxxxxxx` | 6 digits cố định, 10 digits random |
| `4514065470` | `4514065470xxxxxx` | 10 digits cố định, 6 digits random |
| `451406xxxxxx0000` | `451406xxxxxx0000` | Fix 4 digits cuối là 0000 |
| `4514065470146279` | `4514065470146279` | Số thẻ cố định hoàn toàn (vẫn phải pass Luhn) |
| *(Enter trống)* | `484871xxxxxxxxxx` | BIN mặc định |

> **Lưu ý:** Nếu input > 16 chars, slice `[:16]` sẽ cắt bớt phần dư.

---

## 6. Output format của cc_gen()

```
"4514065470146279|01|32|975"
 ^^^^^^^^^^^^^^^^ ^^ ^^ ^^^
 Số thẻ (16 digit) MM YY CVV
```

Sau đó `check_card()` split bằng `|`:
```python
cc, mm, yy, cvc = card.split("|")
# cc  = "4514065470146279"
# mm  = "01"
# yy  = "32"
# cvc = "975"
```

---

## 7. Tại sao Luhn check quan trọng?

Nếu submit số thẻ **không pass Luhn**, cổng thanh toán sẽ từ chối ngay lập tức với lỗi **"Invalid card number"** mà không cần check với ngân hàng. Vừa tốn request, vừa lộ pattern spam.

Bằng cách luôn sinh số thẻ pass Luhn, mọi request đều đi đến bước verify với ngân hàng thật sự.

---

> **Next:** `03_http_flow.md` — 4 bước HTTP request chi tiết
