# Bối cảnh Dự án

## 1. Tóm tắt dự án
Dự án hướng tới xây dựng một hệ thống phần mềm quản lý tập trung cho trung tâm dạy học. Hệ thống sẽ số hóa toàn bộ thông tin học viên, khóa học, quy trình đăng ký lớp và theo dõi kết quả học tập. Việc này giúp thay thế các phương thức quản lý thủ công như sổ sách, file Excel, giảm sai sót nhập liệu, tiết kiệm thời gian cho nhân viên giáo vụ, đồng thời cung cấp khả năng truy xuất và thống kê dữ liệu tức thời, chính xác.

## 2. Nhu cầu & Vấn đề
- **Vấn đề:** Quản lý học viên và khóa học hiện tại bằng phương pháp thủ công tốn nhiều thời gian, dễ nhầm lẫn dữ liệu (thông tin cá nhân, lịch sử học). Việc tìm kiếm thông tin học viên cũ hoặc thống kê số lượng học viên theo tỉnh/thành phố rất phức tạp.
- **Tác động:** Gây khó khăn trong việc báo cáo nhanh tình hình hoạt động của trung tâm, theo dõi lịch sử học tập của học viên, và đảm bảo dữ liệu nhất quán.
- **Giải pháp:** Xây dựng hệ thống cơ sở dữ liệu tập trung, quản lý khoa học mọi thông tin học viên, khóa học, đăng ký, cho phép tìm kiếm và thống kê tự động.

## 3. Mục tiêu nghiệp vụ
- **Tập trung hóa:** Quản lý toàn bộ hồ sơ học viên và danh mục khóa học tại một nơi duy nhất.
- **Tự động hóa:** Tự động sinh mã học viên, tính toán và xuất báo cáo thống kê (theo quê quán, theo năm).
- **Tăng hiệu suất:** Giảm thời gian nhập liệu, tìm kiếm, sửa đổi thông tin cho nhân viên giáo vụ.
- **Chính xác:** Cung cấp dữ liệu chính xác, kịp thời về số lượng học viên, tỷ lệ Đạt/Không đạt của các khóa học.
- **Theo dõi:** Truy xuất nhanh lịch sử học tập đầy đủ của bất kỳ học viên nào.

## 4. Phạm vi dự án
- Quản lý hồ sơ học viên (Thêm, sửa, tìm kiếm).
- Quản lý danh mục khóa học (Thêm, sửa thông tin khóa).
- Chức năng đăng ký: Ghi danh học viên vào khóa học cụ thể.
- Quản lý kết quả học tập: Cập nhật trạng thái "Đạt"/"Không đạt" (cấp chứng chỉ) cho học viên sau khóa học.
- Hệ thống báo cáo và thống kê:
  - Thống kê học viên theo quê quán, tỉnh thường trú.
  - Thống kê khóa học theo năm (số lượng, tỷ lệ Đạt/Không đạt).
  - Thống kê lịch sử học tập của học viên.

## 5. Các bên liên quan
- **Quản lý Trung tâm:** Đơn vị nghiệp vụ chính, cần xem báo cáo tổng quan để ra quyết định (Admin).
- **Nhân viên Giáo vụ:** Người dùng hàng ngày, trực tiếp nhập liệu, đăng ký và truy xuất thông tin (Staff/User).