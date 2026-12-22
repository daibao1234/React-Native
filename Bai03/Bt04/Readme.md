# BÀI TẬP 4 – ỨNG DỤNG HỒ SƠ CÁ NHÂN (PROFILE APP)

## 1. Giới thiệu

ProfileApp là ứng dụng React Native dùng để quản lý thông tin hồ sơ cá nhân của sinh viên. Ứng dụng cho phép nhập, lưu trữ, hiển thị, cập nhật và xóa thông tin hồ sơ.

Dữ liệu được lưu bằng **AsyncStorage**, giúp thông tin vẫn được giữ lại khi đóng và mở ứng dụng.

## 2. Công nghệ sử dụng

- React Native.
- Expo Snack.
- JavaScript.
- AsyncStorage.
- React Hooks: `useState`, `useEffect`.
- Các thành phần giao diện: `View`, `Text`, `TextInput`, `ScrollView`, `Pressable`, `Alert`.

## 3. Các chức năng chính

- Nhập mã số sinh viên, họ và tên, lớp, email và sở thích.
- Kiểm tra dữ liệu trước khi lưu.
- Lưu hồ sơ bằng AsyncStorage.
- Tự động tải hồ sơ đã lưu khi mở lại ứng dụng.
- Hiển thị thông tin hồ sơ cá nhân.
- Chỉnh sửa và cập nhật thông tin.
- Xóa hồ sơ sau khi xác nhận.
- Hiển thị thông báo khi thao tác thành công hoặc dữ liệu chưa hợp lệ.
- Giao diện responsive, phù hợp với màn hình điện thoại và trình duyệt web.

## 4. Cấu trúc chương trình

| Thành phần | Chức năng |
|---|---|
| `AppHeader` | Hiển thị tiêu đề ứng dụng |
| `FormField` | Tạo ô nhập thông tin |
| `SectionHeading` | Hiển thị tiêu đề từng khu vực |
| `AppButton` | Nút thực hiện thao tác |
| `ProfileForm` | Biểu mẫu nhập và chỉnh sửa hồ sơ |
| `ProfileInfo` | Hiển thị từng thông tin cá nhân |
| `ProfileCard` | Thẻ hiển thị hồ sơ |
| `ProfileView` | Màn hình hồ sơ đã lưu |
| `EmptyProfile` | Màn hình khi chưa có hồ sơ |
| `App` | Quản lý trạng thái, lưu, tải, cập nhật và xóa dữ liệu |

## 5. Hình ảnh minh họa ứng dụng

### 5.1. Giao diện nhập hồ sơ ban đầu

![Giao diện nhập hồ sơ](images/form-ho-so.png)

### 5.2. Nhập thông tin cá nhân

![Nhập thông tin cá nhân](images/nhap-thong-tin.png)

### 5.3. Kiểm tra dữ liệu trước khi lưu

![Kiểm tra dữ liệu](images/kiem-tra-du-lieu.png)

### 5.4. Hồ sơ sau khi lưu thành công

![Hồ sơ đã lưu](images/ho-so-da-luu.png)

### 5.5. Chỉnh sửa và cập nhật hồ sơ

![Cập nhật hồ sơ](images/cap-nhat-ho-so.png)

### 5.6. Xác nhận trước khi xóa hồ sơ

![Xác nhận xóa hồ sơ](images/xac-nhan-xoa.png)

## 6. Kết quả đạt được

Sau khi hoàn thành, ứng dụng đáp ứng các yêu cầu:

- Nhập và kiểm tra thông tin hồ sơ cá nhân.
- Lưu dữ liệu bằng AsyncStorage.
- Tự động tải dữ liệu đã lưu khi mở lại ứng dụng.
- Cho phép cập nhật thông tin hồ sơ.
- Có hộp thoại xác nhận trước khi xóa.
- Giao diện hiển thị phù hợp trên điện thoại và trình duyệt web.

## 7. Liên kết ứng dụng

- **Expo Snack:** Dán liên kết ứng dụng tại đây.
- **GitHub:** Dán liên kết thư mục `Bai03/Bt04` tại đây.

---

**Bài tập 4 – Ứng dụng hồ sơ cá nhân (ProfileApp)**  
Môn học: Sử dụng các API (Application Programming Interface)
