# Bài tập 3: Ứng dụng quản lý sinh viên (Student Manager)

- **Công nghệ:** React Native, Expo Snack, SQLite (`expo-sqlite`)

---

## 1. Giới thiệu

**StudentApp** là ứng dụng quản lý sinh viên được xây dựng bằng React Native. Ứng dụng hỗ trợ quản lý lớp học, quản lý sinh viên, tìm kiếm, lọc, sắp xếp và thống kê kết quả học tập[cite: 1, 4, 5].

---

## 2. Cơ sở dữ liệu

Ứng dụng sử dụng **2 bảng** có quan hệ **một – nhiều**:

- **Bảng `classes`**
  - `id`: Mã lớp.
  - `name`: Tên lớp.
- **Bảng `students`**
  - `id`: Mã định danh sinh viên.
  - `class_id`: Mã lớp (khóa ngoại tham chiếu `classes.id`).
  - `code`: Mã sinh viên.
  - `fullname`: Họ và tên.
  - `email`: Email.
  - `phone`: Số điện thoại.
  - `score`: Điểm số.

---

## 3. Các chức năng chính

- Thêm, sửa, xóa và hiển thị lớp học.
- Thêm, sửa, xóa và hiển thị sinh viên.
- Tìm kiếm sinh viên theo mã hoặc họ tên.
- Lọc sinh viên theo lớp học.
- Sắp xếp sinh viên theo họ tên hoặc điểm.
- Thống kê số lượng sinh viên và điểm trung bình từng lớp.
- Kiểm tra dữ liệu đầu vào, không cho phép trùng mã sinh viên.
- Sử dụng truy vấn SQL có tham số.
- Lưu trữ dữ liệu sau khi khởi động lại ứng dụng.

---

## 4. Cấu trúc thư mục

```text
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
  ```

    5. Hình ảnh minh chứng
5.1. Màn hình danh sách sinh viên
Hiển thị danh sách sinh viên, tìm kiếm, lọc và sắp xếp.

![Hình 1 - Danh sách sinh viên](./images/01-students-tab.png)

5.2. Thêm và sửa sinh viên
Kiểm tra thông tin nhập vào và cảnh báo khi mã sinh viên bị trùng.

![Hình 2 - Thêm sửa sinh viên](./images/02-student-modal-validation.png)

5.3. Quản lý lớp học
Hiển thị danh sách lớp và chức năng thêm, sửa, xóa.

![Hình 3 - Quản lý lớp học](./images/03-classes-tab.png)

5.4. Thống kê sinh viên
Hiển thị sĩ số và điểm trung bình của từng lớp.

![Hình 4 - Thống kê](./images/04-stats-tab.png)

5.5. Kiểm tra lưu trữ dữ liệu
Thêm sinh viên SV021, khởi động lại ứng dụng và kiểm tra dữ liệu vẫn còn.

![Hình 5 - Lưu trữ dữ liệu](./images/05-restart-persistence.png)

5.6. Ứng dụng chạy trên điện thoại
Hình ảnh ứng dụng chạy thực tế trên điện thoại bằng Expo Go.

![Hình 6 - Expo Go](./images/06-expo-go-mobile.png)

6. Link ứng dụng
Expo Snack: https://snack.expo.dev/@dai2121/student_app


7. Kết luận
Qua bài thực hành, xây dựng được ứng dụng quản lý sinh viên với các chức năng quản lý lớp học, quản lý sinh viên, tìm kiếm, lọc, sắp xếp và thống kê. Ứng dụng sử dụng SQLite để lưu trữ dữ liệu, truy vấn SQL có tham số và tách riêng phần xử lý cơ sở dữ liệu với giao diện.
