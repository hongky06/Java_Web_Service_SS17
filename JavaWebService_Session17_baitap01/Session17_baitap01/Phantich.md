# BÁO CÁO PHÂN TÍCH LOGIC: LỖI XÁC THỰC JWT HỆ THỐNG ĐẶT VÉ

## 1. Hiện tượng lỗi
Khi chạy kiểm thử class `MovieTicketJwtExample`, hệ thống không thể xác thực được "vé điện tử" (JWT) vừa tạo. Chương trình ngay lập tức rơi vào khối lệnh `catch` và in ra thông báo lỗi:
> `Invalid JWT: Signature validation failed for JWT string...`

---

## 2. Nguyên nhân gốc rễ (Root Cause)
Nguyên nhân cốt lõi gây ra lỗi là do **Sự bất đối xứng về Khóa (Key Mismatch)** giữa quá trình ký tạo token (Sign) và quá trình giải mã kiểm tra token (Verify).

Hệ thống đặt vé đang sử dụng thuật toán ký đối xứng **HS256 (HMAC using SHA-256)**. Đối với thuật toán này, quy trình bắt buộc là: **Khóa dùng để ký mã hóa và Khóa dùng để giải mã xác thực phải là MỘT khóa duy nhất.**

### So sánh luồng xử lý trong mã nguồn lỗi:

| Giai đoạn | Đoạn mã thực thi | Bản chất hoạt động | Kết quả |
| :--- | :--- | :--- | :--- |
| **1. Tạo & Ký JWT** | `Key key = Keys.secretKeyFor(SignatureAlgorithm.HS256);` | Sinh ngẫu nhiên một khóa bí mật (Tạm gọi là **Khóa A**) | JWT được ký bằng **Khóa A** |
| **2. Xác thực JWT** | `Key differentKey = Keys.secretKeyFor(SignatureAlgorithm.HS256);` | Tiếp tục gọi hàm sinh ngẫu nhiên một khóa mới (Tạm gọi là **Khóa B**) | Sử dụng **Khóa B** để giải mã |

> 📌 **Kết luận:** Cơ chế của hàm `Keys.secretKeyFor()` là luôn tạo ra một Secret Key **ngẫu nhiên và mới hoàn toàn** sau mỗi lần gọi. Vì `differentKey` (Khóa B) không trùng khớp với `key` (Khóa A), thư viện JJWT nhận diện chữ ký trên Token không hợp lệ, nghi ngờ có sự giả mạo dữ liệu và lập tức ném ra ngoại lệ `SignatureException`.

---

## 3. Mối liên hệ với quy trình bảo mật JWT thực tế

Sự cố logic này phản ánh chính xác hai bài toán quan trọng khi triển khai Backend thực tế:

### A. Đảm bảo tính toàn vẹn dữ liệu (Integrity)
Chữ ký (Signature) trong JWT sinh ra để đảm bảo không ai có thể can thiệp vào thông tin vé. Nếu hacker cố tình thay đổi `userId` hoặc nâng quyền `roles` từ `USER` lên `ADMIN`, chữ ký sẽ bị lệch. Việc hệ thống của bạn dùng sai khóa kiểm tra cũng tương tự như việc chữ ký bị lệch $\rightarrow$ Toàn bộ thông tin vé bị coi là bất hợp pháp.

### B. Vấn đề "Mất phiên làm việc" khi Restart Server
Nếu lập trình viên sử dụng hàm sinh khóa ngẫu nhiên trong bộ nhớ RAM như trên:
1. Khách hàng đăng nhập thành công $\rightarrow$ Hệ thống cấp JWT (ký bằng Khóa A).
2. Server được khởi động lại (Restart / Deploy bản mới) $\rightarrow$ Khóa A biến mất, Khóa B được sinh ra.
3. Khách hàng gửi vé JWT cũ lên để chọn ghế $\rightarrow$ Hệ thống báo lỗi `Invalid JWT` dù vé vẫn còn hạn, ép toàn bộ người dùng phải đăng nhập lại từ đầu, gây trải nghiệm rất tệ.

---

## 4. Hướng giải quyết triệt để

* **Trong phạm vi bài tập:** Cần loại bỏ `differentKey` và truyền chính xác đối tượng `key` ban đầu vào hàm `.setSigningKey(key)`.
* **Trong dự án thực tế:** Không dùng hàm sinh ngẫu nhiên. Secret Key phải là một chuỗi cố định (chứa ký tự bảo mật cao) được lưu trong file cấu hình `application.properties` hoặc Biến môi trường (Environment Variables), sau đó chuyển đổi thành đối tượng `Key` cố định:
  ```java
  String secretString = "Chuoi_Bi_Mat_Co_Do_Dai_Toi_Thieu_256_Bit_De_Bao_Mat_He_Thong";
  Key key = Keys.hmacShaKeyFor(secretString.getBytes(StandardCharsets.UTF_8));