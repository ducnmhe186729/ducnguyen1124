# Clinic Management — Java 17 / Tomcat 10.1 / SQL Server

## Mở dự án
1. Giải nén gói vào một thư mục MỚI. Giữ dự án cũ làm bản sao lưu; không chép chồng hai bộ Controller.
2. Chạy `database/01_schema.sql` bằng SSMS. Script tạo mới hoặc bổ sung schema đã dùng trong cuộc trò chuyện, không xóa dữ liệu, không đổi mật khẩu admin đã có. Không hỗ trợ tự động đổi các schema tùy chỉnh khác.
3. Trong `web/WEB-INF/ConnectDB.properties`, điền URL SQL Server và mật khẩu thật. Mẫu đặt TAOLADUC / MAY1 / ClinicManagement. Không gửi mật khẩu lên chat hoặc Git. Nếu instance không phân giải được, dùng host:port TCP chính xác thay cho instanceName.
4. NetBeans → File → Open Project → chọn thư mục ClinicManagement chứa build.xml và nbproject.
5. Properties → Libraries → Java Platform: JDK 17. Run → Server: Tomcat 10.1; Context Path `/ClinicManagement`; Relative URL `/login`.
6. Clean and Build → Run. Ví dụ nếu Tomcat dùng cổng 9999: http://localhost:9999/ClinicManagement/login
7. Nếu admin chưa tồn tại, tài khoản mẫu là `admin` / `admin123@`. Nếu admin đã có, giữ mật khẩu cũ. Đổi mật khẩu mẫu ở Hồ sơ & mật khẩu sau khi chạy.

Các JAR JDBC/JSTL cần thiết đã nằm trong lib, không thêm sqljdbc42.jar. Không cần Maven, Bootstrap hoặc Internet để tải giao diện.

## Kiến trúc theo bài học
- models, viewmodels, dal, controllers, utils; JDBC PreparedStatement; JSTL trong views; CSS riêng.
- Servlet khai báo duy nhất ở web.xml, không dùng @WebServlet hay AuthFilter.
- BaseController là Servlet cha kiểm tra session, làm mới vai trò từ DB và CSRF. Từng Controller kiểm tra quyền thao tác; AppointmentDAO kiểm tra chủ sở hữu ngay trong truy vấn.
- JSP nằm ở web/views giống mẫu. Mọi JSP kiểm tra cờ request do Controller thiết lập; truy cập trực tiếp bị chuyển về dashboard. Không đặt dữ liệu nhạy cảm ở JSP công khai.
- DBContext của SL14 giữ nguyên. ClinicDAO extends DBContext và đóng kết nối qua try-with-resources; DAO không được lưu làm field dùng chung của Servlet.
- Bố cục tham khảo dự án gara: header, sidebar, footer, dashboard và menu theo vai trò. Không sao chép module xe/phụ tùng hoặc các cơ chế xác thực không phù hợp.

## Chức năng và quyền
ADMIN: CRUD bác sĩ/bệnh nhân/lịch khám; lọc; xem tổng quan; tạo/khóa/mở tài khoản; đặt lại mật khẩu. Không được tự khóa mình. Không xóa hồ sơ đã liên kết lịch/tài khoản.
DOCTOR: xem danh sách bác sĩ; xem lịch được phân; xem hồ sơ bệnh nhân từng có lịch với mình; cập nhật ghi chú/kết quả khi đến giờ; chỉnh điện thoại/email của mình. Không xem lịch người khác hoặc sửa danh mục.
PATIENT: tự đăng ký (server cố định role PATIENT); xem/sửa hồ sơ riêng; đặt lịch cho mình; xem lịch riêng và kết quả; hủy lịch chờ trước giờ khám. Không sửa ID để đặt hộ, không tự cấp ADMIN.
Tài khoản ADMIN/DOCTOR tạo từ trang Tài khoản của ADMIN. Tạo hồ sơ bác sĩ trước, sau đó chọn hồ sơ khi tạo tài khoản DOCTOR. PATIENT có thể tự đăng ký hoặc được ADMIN gắn tài khoản vào hồ sơ có sẵn.

## Quy tắc lịch
- Giờ phòng khám Asia/Ho_Chi_Minh, 08:00–17:00 hằng ngày, ca bắt đầu mỗi 30 phút (08:00 ... 16:30).
- Lịch mới phải ở tương lai. Trùng khoảng thời gian bác sĩ HOẶC bệnh nhân bị chặn trong transaction bằng sp_getapplock; áp dụng kể cả nhiều instance app.
- Chỉ ADMIN sửa lịch chờ. PATIENT muốn đổi lịch phải hủy lịch cũ và đặt lại. Lịch Hủy không giữ chỗ.
- DOCTOR/ADMIN ghi kết quả khi đến giờ; không chuyển lịch Hủy sang Đã khám. Xóa hẳn chỉ dành cho ADMIN, có trang xác nhận.
- Lịch cũ trong DB vẫn hiển thị dù không theo ca 30 phút. Khi sửa phải theo quy tắc mới.
- Dashboard đếm lịch hôm nay bao gồm lịch hủy và chỉ trong phạm vi vai trò.

## Kiểm thử thủ công sau cài đặt
1. Mở /doctors trong cửa sổ ẩn danh → login. Đăng nhập sai → lỗi, đúng → dashboard. Logout → login; mở lại trang quản lý → login.
2. ADMIN tạo bác sĩ, bệnh nhân, tài khoản DOCTOR/PATIENT; kiểm tra khóa tài khoản có hiệu lực ở request tiếp theo.
3. PATIENT đặt lịch, đổi ID trong URL để xem lịch bệnh nhân khác → 404; gửi action sửa/xóa bác sĩ → 403.
4. DOCTOR khác không thấy lịch không được phân; không hoàn tất lịch chưa đến giờ.
5. Hai người cùng đặt một ca → chỉ một lịch được lưu. Hủy lịch giải phóng ca.
6. POST thiếu/sai csrfToken → 403; GET action=delete chỉ mở xác nhận.
7. Truy cập trực tiếp /views/DoctorForm.jsp → dashboard, không lộ dữ liệu.
8. Thử tên có dấu và ký tự HTML: hiển thị dạng chữ nhờ c:out, không thực thi HTML.

## Giới hạn
Đây là đồ án PRJ301, chưa phải sản phẩm bệnh viện triển khai thật: chưa có bệnh án chuẩn, thanh toán, email/SMS, lịch nghỉ bác sĩ, nhật ký audit và sao lưu tự động. Giới hạn thử mật khẩu theo IP chỉ trong bộ nhớ một instance. Đổi mật khẩu không tự hủy mọi session khác; khóa tài khoản có hiệu lực ở request kế tiếp. Chứng chỉ TLS self-signed được tin cậy trong cấu hình local; triển khai thật cần HTTPS và cấu hình chứng chỉ phù hợp.
