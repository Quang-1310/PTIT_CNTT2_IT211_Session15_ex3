Khi truy cập vào đường dẫn /products và hệ thống trả về ngay danh sách sản phẩm mà không đòi hỏi bất kỳ bước đăng nhập nào, nguyên nhân gốc rễ đến từ Cơ chế hoạt động mặc định của Spring Boot:

Vắng mặt của Bộ lọc Bảo mật (Security Filters): Mặc định, một ứng dụng Spring Boot thuần túy không tự tích hợp sẵn cơ chế xác thực. Chuỗi bộ lọc FilterChain của ứng dụng lúc này chỉ làm nhiệm vụ điều hướng HTTP Request trực tiếp đến các HandlerMapping (chính là các hàm trong ProductController) để xử lý và trả về dữ liệu.

Thiếu thư viện Spring Security: Do dự án chưa khai báo dependency spring-boot-starter-security, Spring IoC Container không hề khởi tạo bất kỳ cấu hình bảo mật nào. Không có tài khoản mặc định, không có form đăng nhập và mọi endpoint đều ở trạng thái mở hoàn toàn (public).

Mối nguy hại: Bất kỳ ai, hoặc bất kỳ công cụ quét tự động nào (như Postman, Hacker tool) có được địa chỉ IP/URL của server đều có thể kéo toàn bộ danh sách tài sản hàng hóa nhạy cảm của kho hàng ra ngoài một cách dễ dàng.