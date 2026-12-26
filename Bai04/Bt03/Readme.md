BÀI TẬP 3: ỨNG DỤNG QUẢN LÝ SINH VIÊN
STUDENT MANAGER

Sinh viên: Cao Bảo Đại

MSSV: CDCNTT18B07

Lớp: CDCNTT18B

Công nghệ: React Native, Expo Snack, SQLite.

1. GIỚI THIỆU

StudentApp là ứng dụng quản lý sinh viên được xây dựng bằng React Native. Ứng dụng hỗ trợ quản lý lớp học, sinh viên và thống kê kết quả học tập.

2. CƠ SỞ DỮ LIỆU

Ứng dụng sử dụng 2 bảng có quan hệ một - nhiều:

Bảng classes:

id: Mã lớp.
name: Tên lớp.

Bảng students:

id: Mã định danh sinh viên.
class_id: Mã lớp.
code: Mã sinh viên.
fullname: Họ và tên.
email: Email.
phone: Số điện thoại.
score: Điểm số.
3. CÁC CHỨC NĂNG CHÍNH
Thêm, sửa, xóa và hiển thị lớp học.
Thêm, sửa, xóa và hiển thị sinh viên.
Tìm kiếm sinh viên theo mã hoặc họ tên.
Lọc sinh viên theo lớp học.
Sắp xếp sinh viên theo họ tên hoặc điểm.
Thống kê số lượng sinh viên và điểm trung bình từng lớp.
Kiểm tra dữ liệu đầu vào, không cho phép trùng mã sinh viên.
Sử dụng truy vấn SQL có tham số.
Lưu trữ dữ liệu sau khi khởi động lại ứng dụng.
4. CẤU TRÚC THƯ MỤC
text
StudentApp/
├── App.js
├── package.json
├── db/
│   ├── database.js
│   └── storage.web.js
└── assets/
    ├── 01-students-tab.png
    ├── 02-student-modal-validation.png
    ├── 03-classes-tab.png
    ├── 04-stats-tab.png
    ├── 05-restart-persistence.png
    └── 06-expo-go-mobile.png

5. HÌNH ẢNH MINH CHỨNG
5.1. Màn hình danh sách sinh viên

Hiển thị danh sách sinh viên, tìm kiếm, lọc và sắp xếp.

!Hình 1 - Danh sách sinh viên

5.2. Thêm và sửa sinh viên

Kiểm tra thông tin nhập vào và cảnh báo khi mã sinh viên bị trùng.

!Hình 2 - Thêm sửa sinh viên

5.3. Quản lý lớp học

Hiển thị danh sách lớp và chức năng thêm, sửa, xóa.

!Hình 3 - Quản lý lớp học

5.4. Thống kê sinh viên

Hiển thị sĩ số và điểm trung bình của từng lớp.

!Hình 4 - Thống kê

5.5. Kiểm tra lưu trữ dữ liệu

Thêm sinh viên SV021, khởi động lại ứng dụng và kiểm tra dữ liệu vẫn còn.

!Hình 5 - Lưu trữ dữ liệu

5.6. Ứng dụng chạy trên điện thoại

Hình ảnh ứng dụng chạy thực tế trên điện thoại bằng Expo Go.

!Hình 6 - Expo Go

6. LINK ỨNG DỤNG

Expo Snack: StudentApp

GitHub: Repository

7. KẾT LUẬN

Qua bài thực hành, em đã xây dựng được ứng dụng quản lý sinh viên với các chức năng quản lý lớp học, quản lý sinh viên, tìm kiếm, lọc, sắp xếp và thống kê.

Ứng dụng sử dụng SQLite để lưu trữ dữ liệu, truy vấn SQL có tham số và tách riêng phần xử lý cơ sở dữ liệu với giao diện.
