# FUNCTIONAL REQUIREMENTS – TMS

## 1. Giới thiệu

Tài liệu này mô tả các yêu cầu chức năng của hệ thống Training Management System (TMS).

Yêu cầu chức năng xác định những nhiệm vụ và hoạt động mà hệ thống cần thực hiện để đáp ứng nhu cầu của người sử dụng.

## 2. Danh sách yêu cầu chức năng

 Requirement ID  Tên yêu cầu |              Mô tả                                       Đối tượng sử dụng 

 FR-01  Đăng nhập            Cho phép người dùng đăng nhập bằng tài khoản và mật khẩu    Tất cả người dùng 
 FR-02  Đăng xuất            Cho phép người dùng đăng xuất khỏi hệ thống                  Tất cả người dùng 
 FR-03  Quản lý sinh viên     Thêm, sửa, xóa và xem thông tin sinh viên                   Quản trị viên, Phòng đào tạo 
 FR-04 Quản lý giảng viên     Quản lý hồ sơ và thông tin giảng viên                      Quản trị viên, Phòng đào tạo 
 FR-05 Quản lý môn học       Thêm, sửa, xóa và tra cứu môn học                          Phòng đào tạo 
 FR-06  Quản lý lớp học       Tạo và cập nhật thông tin lớp học                           Phòng đào tạo 
 FR-07  Quản lý học phần      Quản lý các học phần được mở trong kỳ                       Phòng đào tạo 
 FR-08  Đăng ký học phần     Cho phép sinh viên đăng ký học phần                         Sinh viên 
 FR-09  Quản lý lịch học      Xem và cập nhật lịch học                               Sinh viên, Giảng viên 
 FR-10  Quản lý điểm          Nhập và cập nhật điểm học tập                               Giảng viên 
 FR-11  Tra cứu kết quả       Cho phép sinh viên xem kết quả học tập                       Sinh viên 
 FR-12  Quản lý tài khoản    Tạo và cập nhật tài khoản người dùng                         Quản trị viên 
 FR-13  Phân quyền             Phân quyền sử dụng theo vai trò                             Quản trị viên 
 FR-14  Báo cáo đào tạo       Tổng hợp thông tin và kết quả đào tạo                  Ban giám hiệu, Phòng đào tạo 
 FR-15  Tra cứu thông tin     Tìm kiếm thông tin sinh viên, môn học và lớp học        Người dùng được cấp quyền 

## 3. Chi tiết một số yêu cầu chức năng

### FR-01: Đăng nhập

- Người dùng nhập tên đăng nhập và mật khẩu.
- Hệ thống kiểm tra thông tin đăng nhập.
- Nếu hợp lệ, hệ thống cho phép truy cập.
- Nếu không hợp lệ, hệ thống thông báo lỗi.

### FR-03: Quản lý sinh viên

- Cho phép thêm hồ sơ sinh viên.
- Cho phép chỉnh sửa thông tin.
- Cho phép xem danh sách sinh viên.
- Cho phép cập nhật thông tin sinh viên.

### FR-08: Đăng ký học phần

- Sinh viên xem danh sách học phần được mở.
- Sinh viên lựa chọn học phần muốn đăng ký.
- Hệ thống kiểm tra điều kiện đăng ký.
- Hệ thống ghi nhận kết quả đăng ký.

### FR-10: Quản lý điểm

- Giảng viên xem danh sách sinh viên.
- Giảng viên nhập điểm.
- Giảng viên cập nhật điểm theo quyền được cấp.
- Hệ thống lưu kết quả học tập.

### FR-14: Báo cáo đào tạo

- Tổng hợp số lượng sinh viên.
- Tổng hợp kết quả học tập.
- Thống kê tình hình đăng ký học phần.
- Hỗ trợ tra cứu báo cáo.

## 4. Quy tắc quản lý yêu cầu

- Mỗi yêu cầu có một mã định danh duy nhất.
- Yêu cầu phải có mô tả rõ ràng.
- Yêu cầu phải xác định đối tượng sử dụng.
- Khi thay đổi yêu cầu phải cập nhật tài liệu.
- Các yêu cầu phải được theo dõi trong quá trình quản lý dự án.

## 5. Kết luận

Danh sách yêu cầu chức năng là cơ sở để phân tích, thiết kế, phát triển và kiểm thử hệ thống TMS. Các yêu cầu được quản lý bằng mã định danh nhằm hỗ trợ kiểm soát và truy vết trong suốt vòng đời dự án.
