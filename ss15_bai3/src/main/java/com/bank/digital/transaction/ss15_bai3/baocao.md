## Phần 1 - Phân tích logic 

Khi bạn truy cập `GET /products` mà vẫn thấy danh sách sản phẩm mà **không cần đăng nhập**, nguyên nhân gốc rễ là do dự án **chưa được tích hợp Spring Security**.

Trong Spring Boot, nếu project **không có dependency** `spring-boot-starter-security` (hoặc chưa có cấu hình `SecurityFilterChain`), thì không có cơ chế:
- chặn request trước khi đi vào controller,
- bắt buộc xác thực (authentication),
- kiểm tra phân quyền (authorization).

Kết quả: request đi thẳng tới `ProductController` và controller trả dữ liệu trực tiếp.


