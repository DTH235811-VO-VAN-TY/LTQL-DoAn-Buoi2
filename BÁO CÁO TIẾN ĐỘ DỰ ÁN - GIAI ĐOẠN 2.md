BÁO CÁO TIẾN ĐỘ DỰ ÁN - GIAI ĐOẠN 2 (BUỔI 2)

**1. Mục tiêu giai đoạn 2**

&#x09;Hoàn thiện các module quản lý danh mục cốt lõi, thiết lập giao diện người dùng (UI) cho các phân hệ, đồng thời triển khai cơ chế kết nối cơ sở dữ liệu và bảo mật hệ thống tài khoản trong ứng dụng WinForms.

**2. Nội dung công việc đã hoàn thành**

**2.1. Tích hợp thư viện bảo mật**

* &#x20;Đã tiến hành cài đặt thành công gói mã hóa BCrypt.Net-Next vào dự án.
* &#x20;Gói thư viện này được sử dụng làm nền tảng để băm (hash) mật khẩu của tài khoản trước khi lưu vào cơ sở dữ liệu, giúp nâng cao tính bảo mật cho hệ thống.

**2.2. Xây dựng và thiết kế giao diện (UI)**

Đã hoàn thiện thiết kế cho các form chức năng quan trọng quản lý thông tin hệ thống và nhà trường, bao gồm:

* &#x20;UC\_TaiKhoan: User Control quản lý thông tin tài khoản người dùng hệ thống.
* &#x20;FrmRole: Giao diện quản lý vai trò và phân quyền.
* &#x20;FrmKhoa: Giao diện quản lý thông tin các khoa.
* &#x20;FrmNganh: Giao diện quản lý các ngành học.
* &#x20;FrmHocKy: Giao diện quản lý tiến trình học kỳ.
* &#x20;Chuẩn hóa giao diện: Các form đều được thiết kế đồng bộ với một lưới hiển thị dữ liệu (DataGridView) và vùng nhập liệu tích hợp đầy đủ các nút chức năng thao tác (Thêm, Sửa, Xóa, Lưu, Hủy bỏ, Tìm kiếm).

**2.3. Lập trình chức năng và đồng bộ dữ liệu**

* Kiểm soát trạng thái giao diện: Đã lập trình hàm xử lý bật/tắt (Enable/Disable) linh hoạt các trường nhập liệu và nút bấm tương ứng với từng trạng thái hành động (như khi đang Thêm mới, Sửa hoặc Xem dữ liệu).
* Thao tác dữ liệu (CRUD): Cập nhật code để liên kết chặt chẽ các form với cơ sở dữ liệu thông qua biến ngữ cảnh (DbContext). Đã hoàn thành các khối lệnh truy vấn danh sách, thêm, sửa, và xóa bản ghi cho từng danh mục.
* Tính năng Đăng nhập \& Xử lý tài khoản: \* Cập nhật code đồng bộ dữ liệu để người dùng có thể sử dụng chức năng đăng nhập một cách mượt mà.
* Trong quá trình thêm hoặc sửa mật khẩu tài khoản, dữ liệu đã được mã hóa bằng thuật toán BC.HashPassword() trước khi gọi hàm SaveChanges() để lưu trữ.
* Bổ sung các bước kiểm tra tính hợp lệ của dữ liệu đầu vào (ví dụ: không bỏ trống tên đăng nhập, mật khẩu, quyền hạn) và tích hợp các hộp thoại thông báo (MessageBox) xác nhận thao tác rõ ràng.

**3. Định hướng công việc tiếp theo**

* Tiếp tục rà soát, kiểm thử các chức năng CRUD vừa xây dựng để triệt tiêu các lỗi (bug) tiềm ẩn.
* Bắt tay vào phát triển các module chức năng nghiệp vụ phức tạp hơn và tối ưu hóa trải nghiệm người dùng.



