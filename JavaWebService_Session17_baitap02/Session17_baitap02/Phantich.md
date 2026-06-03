# BÁO CÁO PHÂN TÍCH LOGIC: LỖI BẢO MẬT API QUẢN LÝ HÀNG TỒN KHO

## 1. Hiện tượng lỗi
Mặc dù người dùng gửi một JWT hoàn toàn hợp lệ lên hệ thống bán lẻ thông qua Header `Authorization: Bearer <token>`, hệ thống vẫn từ chối truy cập và trả về mã lỗi **403 Forbidden**. Thông tin định danh và quyền hạn (Roles) của nhân viên không được hệ thống ghi nhận.

---

## 2. Nguyên nhân gốc rễ (Root Cause)
Nguyên nhân cốt lõi nằm ở **sự mâu thuẫn về thứ tự logic** và **thiếu tham số đầu vào** khi `JwtAuthenticationFilter` gọi phương thức xác thực của `JwtTokenProvider`.



### Phân tích đoạn mã nguồn lỗi:
```java
if (StringUtils.hasText(jwt) && tokenProvider.validateToken(jwt, null)) {
    String username = tokenProvider.getUsernameFromJWT(jwt);
    UserDetails userDetails = userDetailsService.loadUserByUsername(username);
}