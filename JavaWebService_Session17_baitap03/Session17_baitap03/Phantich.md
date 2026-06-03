# BÁO CÁO PHÂN TÍCH LOGIC: PHÂN QUYỀN NÂNG CAO TRÊN MỨC PHƯƠNG THỨC

## 1. Đặt vấn đề
Hệ thống quản lý dự án nội bộ yêu cầu một cơ chế kiểm soát truy cập nghiêm ngặt và linh hoạt. Bên cạnh việc phân quyền tĩnh dựa trên vai trò (như chỉ `PO` được tạo dự án, chỉ `SM` được quản lý sprint), hệ thống còn đòi hỏi khả năng phân quyền động dựa trên dữ liệu ngữ cảnh thực tế tại thời điểm thực thi (Ví dụ: *"Chỉ người tạo ra một tác vụ (Task Creator) hoặc Product Owner (PO) mới được phép xóa tác vụ đó"*).

Để giải quyết bài toán kiểm tra quyền dựa trên dữ liệu đầu vào của phương thức và thông tin thực tế từ Cơ sở dữ liệu, việc lựa chọn công cụ cấu hình bảo mật đóng vai trò quyết định.

---

## 2. So sánh bản chất giữa `@Secured` và `@PreAuthorize`

Để làm rõ lý do lựa chọn giải pháp, dưới đây là bảng so sánh chi tiết tính năng giữa hai Annotation phổ biến trong Spring Security:

| Tiêu chí so sánh | Annotation `@Secured` | Annotation `@PreAuthorize` |
| :--- | :--- | :--- |
| **Cơ chế hoạt động** | **Phân quyền tĩnh (Static):** Chỉ kiểm tra chuỗi ký tự tên Vai trò/Quyền được khai báo sẵn. | **Phân quyền động (Dynamic):** Cho phép viết các biểu thức logic phức tạp dựa trên ngôn ngữ SpEL (Spring Expression Language). |
| **Xử lý tham số đầu vào** | **Không hỗ trợ:** Không thể đọc được các giá trị truyền vào phương thức (như `taskId`, `userId`). | **Hỗ trợ mạnh mẽ:** Sử dụng ký tự `#` để bắt trực tiếp tham số đầu vào (ví dụ: `#taskId`). |
| **Liên kết với Business Layer** | **Không thể:** Chỉ hoạt động độc lập dựa trên thông tin có sẵn trong Token/Session hiện tại. | **Tích hợp sâu:** Có thể gọi trực tiếp đến một Spring Bean/Service khác (`@taskService.method()`) để truy vấn DB. |
| **Cú pháp minh họa** | `@Secured("ROLE_PO")` | `@PreAuthorize("hasRole('PO') or #id == authentication.name")` |

---

## 3. Lý do ưu tiên sử dụng `@PreAuthorize` trong hệ thống

Đối với yêu cầu cụ thể: **"Chỉ người tạo task hoặc PO mới được xóa task"**, annotation `@PreAuthorize` bắt buộc phải được ưu tiên lựa chọn vì những lý do sau:

### A. Khả năng cô lập dữ liệu theo tham số (Method-level Binding)
Mỗi một yêu cầu xóa task gửi lên hệ thống sẽ đi kèm một ID cụ thể thông qua `@PathVariable UUID taskId`. `@PreAuthorize` cho phép ta trích xuất chính xác ID này bằng cú pháp `#taskId` để biết hệ thống chuẩn bị can thiệp vào tài nguyên nào, điều mà `@Secured` hoàn toàn bất lực.

### B. Khả năng kiểm tra ngữ cảnh động (Dynamic Context Evaluation)
Hệ thống không thể biết "ai là người tạo ra task" chỉ bằng cách nhìn vào vai trò (Role) của người đang đăng nhập. Hệ thống bắt buộc phải thực hiện một câu lệnh `SELECT` vào cơ sở dữ liệu để kiểm tra trường `created_by` của Task đó. `@PreAuthorize` hỗ trợ chúng ta kết nối trực tiếp với tầng nghiệp vụ thông qua cú pháp:
`@taskService.getTaskCreator(#taskId)`

### C. Khả năng kết hợp các toán tử logic linh hoạt
Quy tắc nghiệp vụ đưa ra điều kiện dạng **HOẶC** (Hoặc là ông có vai trò Admin cao cấp `PO`, hoặc ông phải là chủ sở hữu của task đó). `@PreAuthorize` hỗ trợ đắc lực các biểu thức logic lồng nhau giúp gộp cả điều kiện phân quyền tĩnh và phân quyền động vào cùng một dòng code vô cùng sạch sẽ:
```java
@PreAuthorize("hasRole('PO') or @taskService.getTaskCreator(#taskId) == authentication.name")