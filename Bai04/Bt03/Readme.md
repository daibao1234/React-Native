StudentApp – Ứng dụng quản lý sinh viên
Sinh viên: Cao Bảo Đại
MSSV: CDCNTT18B07
Lớp: CDCNTT18B
Công nghệ: React Native, Expo Snack, SQLite.
1. Giới thiệu

StudentApp là ứng dụng quản lý sinh viên được xây dựng bằng React Native, hỗ trợ quản lý lớp học, sinh viên và thống kê kết quả học tập.

2. Cơ sở dữ liệu

Ứng dụng sử dụng 2 bảng có quan hệ một-nhiều:

classes(id, name): Lưu thông tin lớp học.
students(id, class_id, code, fullname, email, phone, score): Lưu thông tin sinh viên.
3. Chức năng chính
Thêm, sửa, xóa và hiển thị lớp học.
Thêm, sửa, xóa và hiển thị sinh viên.
Tìm kiếm sinh viên theo mã hoặc họ tên.
Lọc sinh viên theo lớp.
Sắp xếp theo họ tên hoặc điểm.
Thống kê số lượng sinh viên và điểm trung bình từng lớp.
Kiểm tra dữ liệu và không cho phép trùng mã sinh viên.
Sử dụng truy vấn SQL có tham số.
Lưu trữ dữ liệu sau khi khởi động lại ứng dụng.
4. Cấu trúc thư mục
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

5. Hình ảnh minh chứng
Hình 1. Màn hình danh sách sinh viên

!Màn hình sinh viên

Hình 2. Thêm sinh viên và kiểm tra trùng mã

!Modal sinh viên

Hình 3. Quản lý lớp học

!Danh sách lớp

Hình 4. Thống kê sinh viên

!Thống kê

Hình 5. Kiểm tra lưu trữ dữ liệu sau khi khởi động lại

!Lưu trữ dữ liệu

Hình 6. Ứng dụng chạy trên điện thoại bằng Expo Go

!Expo Go

6. Link ứng dụng
Expo Snack: StudentApp
GitHub: Repository
7. Kết luận

Ứng dụng StudentApp đã xây dựng các chức năng quản lý sinh viên, quản lý lớp học, tìm kiếm, lọc, sắp xếp và thống kê. Đồng thời sử dụng SQLite để lưu trữ dữ liệu và đảm bảo dữ liệu không bị mất khi khởi động lại ứng dụng.
