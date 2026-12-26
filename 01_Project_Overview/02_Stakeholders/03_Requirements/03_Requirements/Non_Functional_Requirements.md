# NON-FUNCTIONAL REQUIREMENTS – TMS

## 1. Giới thiệu

Tài liệu này mô tả các yêu cầu phi chức năng của hệ thống Training Management System (TMS).

Yêu cầu phi chức năng xác định các tiêu chí chất lượng và những điều kiện mà hệ thống cần đáp ứng trong quá trình vận hành.

## 2. Danh sách yêu cầu phi chức năng

Requirement           ID  Tên yêu cầu                                      Mô tả                              Mức độ ưu tiên 

 NFR-01                Hiệu năng             Hệ thống phản hồi các thao tác thông thường trong vòng 3 giây          Cao 
 NFR-02                Bảo mật               Mật khẩu người dùng phải được lưu trữ dưới dạng mã hóa phù hợp         Cao 
 NFR-03                Phân quyền            Người dùng chỉ được truy cập chức năng phù hợp với vai trò             Cao 
 NFR-04                Tính sẵn sàng         Hệ thống hướng đến khả năng hoạt động ổn định trong giờ làm việc       Cao 
 NFR-05                Khả năng sử dụng      Giao diện dễ hiểu và thuận tiện cho người dùng                     Trung bình 
 NFR-06                Tương thích           Hệ thống có thể sử dụng trên các trình duyệt phổ biến               Trung bình 
 NFR-07                Sao lưu dữ liệu       Dữ liệu cần được sao lưu định kỳ                                        Cao 
 NFR-08                Khả năng mở rộng      Hệ thống có khả năng mở rộng khi số lượng người dùng tăng           Trung bình 
 NFR-09                Độ tin cậy            Hệ thống phải đảm bảo tính chính xác và nhất quán của dữ liệu           Cao 
 NFR-10                Bảo trì               Tài liệu và cấu trúc hệ thống cần thuận tiện cho việc bảo trì        Trung bình 

## 3. Chi tiết các yêu cầu phi chức năng

### NFR-01: Hiệu năng

- Thời gian phản hồi các thao tác thông thường không vượt quá 3 giây trong điều kiện tải mục tiêu.
- Hệ thống cần xử lý các yêu cầu tra cứu thông tin hiệu quả.

### NFR-02: Bảo mật

- Mật khẩu phải được lưu bằng thuật toán băm mật khẩu an toàn.
- Thông tin người dùng phải được bảo vệ.
- Chỉ người dùng hợp lệ mới được truy cập hệ thống.

### NFR-03: Phân quyền

- Sinh viên chỉ được sử dụng các chức năng dành cho sinh viên.
- Giảng viên được sử dụng các chức năng dành cho giảng viên.
- Quản trị viên có quyền quản lý hệ thống theo nhiệm vụ.

### NFR-04: Tính sẵn sàng

- Hệ thống cần hoạt động ổn định trong thời gian sử dụng.
- Có phương án xử lý khi xảy ra sự cố.

### NFR-05: Khả năng sử dụng

- Giao diện rõ ràng, dễ hiểu.
- Các chức năng được bố trí hợp lý.
- Thông báo lỗi cần dễ hiểu.

### NFR-06: Tương thích

- Hỗ trợ các trình duyệt phổ biến như Chrome, Edge và Firefox.
- Giao diện có khả năng hiển thị trên máy tính và thiết bị di động.

### NFR-07: Sao lưu dữ liệu

- Dữ liệu cần được sao lưu định kỳ.
- Có khả năng phục hồi dữ liệu khi xảy ra sự cố.

## 4. Quy tắc quản lý

- Mỗi yêu cầu phi chức năng có mã NFR riêng.
- Yêu cầu phải có mô tả cụ thể.
- Các yêu cầu phải có mức độ ưu tiên.
- Khi thay đổi tiêu chí chất lượng phải cập nhật tài liệu.
- Yêu cầu cần được kiểm tra và xác nhận.

## 5. Kết luận

Các yêu cầu phi chức năng giúp đảm bảo hệ thống TMS không chỉ đáp ứng các chức năng nghiệp vụ mà còn đạt được các tiêu chí về chất lượng, bảo mật, hiệu năng và độ tin cậy.
