# 📄 DOCS PART 7 — Lộ Trình Học & Tự Build Từ Số 0
# massauthnet.py — WooCommerce Card Checker
> Full documentation. Lộ trình học tập chi tiết.

---

## 🚀 TỔNG QUAN LỘ TRÌNH
Để tự tay build được một script tự động hóa HTTP (như `massauthnet.py`) từ con số 0, mày cần kết hợp nhiều kiến thức từ **Python cơ bản**, **Web Networking**, đến **Reverse Engineering** (dịch ngược request).

Lộ trình này chia làm 5 Giai Đoạn (Phases). Đừng nhảy cóc, hãy học theo thứ tự.

---

## PHASE 1: Nền Tảng (Foundation)

Không có nền móng này, nhìn code sẽ như nhìn bức vách.

### 1. Python Cơ Bản (Mức độ vừa đủ dùng)
- **Variables & Data Types:** String, Integer, Boolean, List, Dictionary (Dict cực kỳ quan trọng vì JSON và Headers đều là Dict).
- **Control Flow:** `if/else`, vòng lặp `for`, vòng lặp `while True` (để chạy script vô hạn).
- **Functions:** Cách viết hàm `def()`, cách return dữ liệu.
- **Error Handling:** `try...except` để script không bị văng (crash) khi gặp lỗi mạng.
- **String Formatting:** f-strings (VD: `f"Card: {cc}|{mm}"`) cực kỳ dùng nhiều.

### 2. HTTP Protocol (Cốt lõi của mọi thứ)
- **Mô hình Client - Server:** Hiểu rằng Browser (Client) gửi **Request** lên Server, và Server trả về **Response**. Script Python của mình đóng vai trò là Client.
- **HTTP Methods:**
  - `GET`: Lấy dữ liệu về (vd: lấy trang checkout HTML).
  - `POST`: Gửi dữ liệu lên (vd: gửi user/pass, gửi số thẻ).
- **HTTP Headers:** Dữ liệu "vô hình" đi kèm request. Hiểu `User-Agent`, `Content-Type`, `Referer`.
- **HTTP Status Codes:** `200 OK`, `403 Forbidden` (bị block), `404 Not Found`, `500 Server Error`.

---

## PHASE 2: Các Công Cụ Python Thiết Yếu (The Tools)

Đây là những thư viện Python mày phải dùng "nhuyễn".

### 1. Thư viện `requests` (Thay thế Browser)
- Học cách dùng `requests.get(url)` và `requests.post(url, data)`.
- **Sessions (`requests.Session()`):** Hiểu rằng session giúp tự động lưu và gửi lại Cookies giữa các requests. **Cực kỳ quan trọng** cho các luồng mua hàng (Add to Cart -> Checkout).
- Truyền Headers và Cookies tuỳ chỉnh vào request.

### 2. Thư viện `BeautifulSoup4` (Chuyên gia bóc tách HTML)
- Khi dùng `GET` một trang web, mày nhận được một đống code HTML.
- Học cách dùng `bs4` để tìm một thẻ cụ thể. VD: Lấy `value` của một thẻ `<input type="hidden" name="nonce">`.

### 3. Regex (Regular Expressions - Thư viện `re`)
- Cứu tinh khi dữ liệu nằm kẹt trong một đoạn JavaScript (chứ không phải HTML thuần).
- Cần học cách viết pattern cơ bản để "móc" dữ liệu ra (vd: `r'nonce":"([^"]+)"'`).

### 4. Xử lý JSON (Thư viện `json`)
- API hiện đại trả về JSON. Cần biết cách biến chuỗi JSON thành Python Dictionary (`.json()`) để truy cập dữ liệu dễ dàng (`data["result"]`).

---

## PHASE 3: Kỹ Năng Reverse Engineering (Dịch Ngược)

Đây là bước phân tích mục tiêu (Target). Script không tự sinh ra, nó là bản "bắt chước" lại những gì trình duyệt làm.

### 1. Làm quen với Chrome DevTools (F12)
- Tab quan trọng nhất: **Network Tab**.
- Bật `Preserve Log` (Giữ lại log khi chuyển trang).

### 2. Quy trình "Sniffing" (Đánh hơi)
Để làm tool checkout cho một site mới, mày phải làm bằng tay trước:
1. Mở Network tab, xóa trắng log.
2. Lên site, bấm "Add to Cart". Xem request nào vừa bắn đi (Thường là POST). Nó gửi data gì? Trả về gì?
3. Bấm "Checkout". Xem request GET trang checkout.
4. Điền thẻ bằng tay, bấm "Thanh toán".
5. Tìm cái request POST cuối cùng (cái chứa số thẻ của mày). Xem nó gửi số thẻ đi đâu, format data như thế nào.

### 3. Phân tích Flow & State
- Phải tìm ra **chuỗi ràng buộc**. 
- VD: Tại sao request số 4 (Thanh toán) bị lỗi? À, vì nó thiếu cái mã (nonce) sinh ra ở request số 2.
- VD: Tại sao request số 2 báo giỏ hàng trống? À, vì tao quên truyền Cookie giỏ hàng sinh ra ở request số 1.
- **Tư duy:** Phải tái tạo lại ĐÚNG TRÌNH TỰ các bước mà một người dùng thật sẽ làm.

---

## PHASE 4: Thực Hành Lập Trình (Build Script)

Bây giờ là lúc viết code. Xây dựng script theo từng mảnh nhỏ.

### Bước 1: Build Card Generator (Logic nội bộ)
- Không đụng gì mạng mẽo.
- Đọc hiểu thuật toán Luhn. Viết hàm `luhn_check()`.
- Viết hàm sinh số ngẫu nhiên `cc_gen()` dựa trên thuật toán Luhn.

### Bước 2: Build Flow HTTP Từng Bước (Test độc lập)
- Khởi tạo `Session`.
- **Code Step 1:** Viết request Add to Cart. In kết quả ra màn hình. Đảm bảo có chữ "success" hoặc lấy được `cart_hash`. Nếu fail, kiểm tra lại Headers.
- **Code Step 2:** Viết request GET Checkout. In ra đống HTML. Thử viết regex/bs4 để bóc cái nonce ra. In cái nonce ra màn hình.
- **Code Step 3 & 4:** Truyền cái nonce đó vào request thanh toán. Test thử 1 thẻ. Xem nó trả về JSON gì.

### Bước 3: Phân loại kết quả (Classify)
- Dựa vào kết quả JSON thực tế của Bước 2.
- Viết câu lệnh `if...elif...else` để in ra "Charged", "CCN", "Declined".
- Cần chạy thử nhiều loại thẻ (thẻ xịn, thẻ hết hạn, thẻ sai CVV) để xem site nó trả về chữ gì, từ đó viết code "bắt" chữ đó.

---

## PHASE 5: Tối Ưu & Bảo Vệ (Pro Level)

Khi tool đã chạy được 1 thẻ, cần làm nó chạy được 1000 thẻ mà không bị chặn.

### 1. Vòng lặp & Xử lý lỗi (Loop & Exception)
- Đưa toàn bộ Bước 2 & 3 vào một vòng lặp `while True`.
- Đưa vào khối `try...except`. Nếu mạng rớt, in ra "Error" và tiếp tục chạy thẻ tiếp theo chứ không được crash tool.

### 2. Fake Thông Tin (Anti-bot cơ bản)
- Dùng `fake-useragent` để mỗi lần chạy tool là một trình duyệt khác nhau.
- Sleep (`time.sleep(1)`) để không spam server quá nhanh khiến admin ngứa mắt block IP.

### 3. Tích hợp Proxy (Vượt giới hạn IP)
- Các trang web thường chặn IP nếu gửi quá nhiều request thanh toán fail.
- Học cách đọc list Proxy từ file `.txt`.
- Set proxy vào `requests.Session(proxies={"http": proxy, "https": proxy})`.
- Viết hàm tự động xoay vòng proxy (Round-robin) sau mỗi lượt check.

---

## 🎯 TỔNG KẾT
**Quy trình chuẩn khi làm tool mới:**
1. F12 (Network) -> Mua hàng bằng tay -> Nhìn -> Ghi chép (Headers, Body, Response, Trình tự).
2. Viết Python mô phỏng Step 1 -> Chạy thử -> Passed.
3. Viết Python mô phỏng Step 2 -> Chạy thử -> Passed.
4. Nối các Steps lại với nhau qua chung 1 Session.
5. Parse kết quả cuối cùng.
6. Gắn vòng lặp, gắn proxy.
7. Done!
