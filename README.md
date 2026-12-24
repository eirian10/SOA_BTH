# SOA_BTH
# Bài Thực Hành Kiến Trúc Hướng Dịch Vụ (SOA)

Repository chứa mã nguồn của 2 bài thực hành được tổ chức thành 2 nhánh riêng biệt:

## Cấu trúc các nhánh (Branches)

* **`thuc-hanh-4`**: Xây dựng hệ thống quản lý đơn hàng gồm 3 dịch vụ độc lập:
  * `AuthService` (`http://localhost:5000`): Xác thực người dùng và cấp phát JWT Token.
  * `ProductService` (`http://localhost:5001`): Quản lý thông tin và tồn kho sản phẩm
  * `OrderService` (`http://localhost:5002`): Quản lý đơn hàng và tích hợp giao diện kiểm thử

* **`thuc-hanh-5`**: Phát triển mở rộng từ Bài thực hành 4, bổ sung thêm dịch vụ thứ 4:
  * `ReportService` (`http://localhost:5003`): Thống kê số lượng bán, doanh thu, chi phí và lợi nhuận theo đơn hàng và sản phẩm với cơ sở dữ liệu độc lập (`ReportServiceDB`)
### `thuc-hanh-6`
Hoàn thiện kết nối quy trình bán hàng xuyên suốt cả 4 dịch vụ và xây dựng giao diện Client kiểm thử:
- **Kết nối cập nhật tồn kho (`OrderService` → `ProductService`)**: Khi tạo đơn hàng (`POST /orders`), hệ thống tự động gọi `PUT /products/{id}` để trừ số lượng tồn kho, kèm cơ chế rollback (hoàn kho và hủy đơn) nếu cập nhật thất bại.
- **Giao diện Client kết nối trọn quy trình** (`http://localhost:5002`):
  1. Đăng nhập lấy JWT Token (`POST :5000/login`).
  2. Chọn sản phẩm vào giỏ hàng (`GET :5001/products`) và đặt hàng (`POST :5002/orders` → tự động trừ kho).
  3. Giả lập thanh toán & vận chuyển, cập nhật trạng thái đơn hàng sang `completed` (`PUT :5002/orders/{id}`).
  4. Tạo báo cáo đơn hàng và báo cáo sản phẩm (`POST :5003/reports/orders`, `POST :5003/reports/products`).
  5. Thống kê tổng doanh thu, chi phí, lợi nhuận và xem chi tiết từng báo cáo theo ID (`GET :5003/reports/orders`, `/orders/{id}`, `/products`, `/products/{id}`).
- **Tối ưu cấu trúc SOA**: Gỡ bỏ tham chiếu trực tiếp (`ProjectReference`) từ `ProductService` sang `OrderService` để đảm bảo các dịch vụ hoàn toàn độc lập.
