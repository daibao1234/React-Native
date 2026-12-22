# Bài tập 1 – Ứng dụng Xác Nhận Thao Tác (AlertApp)

## 1. Giới thiệu

**Ứng dụng Xác Nhận Thao Tác – AlertApp** là ứng dụng được xây dựng bằng React Native trên nền tảng Expo Snack.

Ứng dụng hỗ trợ người dùng nhập thông tin, thực hiện thao tác lưu dữ liệu, xóa dữ liệu và xác nhận trước khi kết thúc phiên làm việc. Giao diện được thiết kế đơn giản, hiện đại và dễ sử dụng trên cả máy tính lẫn thiết bị di động.

## 2. Công nghệ sử dụng

- React Native.
- JavaScript (ES6).
- Expo Snack.
- React Hooks (`useState`).
- React Native Modal.
- StyleSheet.
- TouchableOpacity và TextInput.

## 3. Các chức năng chính

### 3.1. Nhập thông tin

- Nhập họ và tên.
- Nhập địa chỉ email.
- Nhập nội dung thông tin.
- Kiểm tra dữ liệu trước khi lưu.
- Kiểm tra định dạng email hợp lệ.

### 3.2. Lưu thông tin

- Nhấn nút Lưu thông tin để thực hiện lưu dữ liệu.
- Kiểm tra các trường thông tin đã nhập.
- Hiển thị hộp thoại thông báo khi lưu thành công.
- Hiển thị thông tin đã lưu tại khu vực kết quả thao tác.

### 3.3. Xóa dữ liệu

- Nhấn nút Xóa dữ liệu để hiển thị hộp thoại xác nhận.
- Chọn Đồng ý để xóa dữ liệu đã nhập và thông tin đã lưu.
- Chọn Hủy bỏ để giữ nguyên dữ liệu.

### 3.4. Thoát ứng dụng

- Nhấn nút Thoát ứng dụng.
- Hiển thị hộp thoại xác nhận kết thúc phiên làm việc.
- Chọn Ở lại hoặc Thoát để ghi nhận lựa chọn của người dùng.

### 3.5. Hiển thị kết quả

- Theo dõi kết quả của thao tác vừa thực hiện.
- Hiển thị trạng thái hoàn tất, đã hủy hoặc đang chờ.
- Hiển thị thông tin hiện đang được lưu trữ.

## 4. Giao diện ứng dụng

### 4.1. Giao diện chính

![Giao diện chính](images/giao-dien-chinh.png)

### 4.2. Giao diện nhập thông tin

![Giao diện nhập thông tin](images/nhap-thong-tin.png)

### 4.3. Kết quả lưu thông tin thành công

![Kết quả lưu thông tin](images/luu-thong-tin.png)

### 4.4. Hộp thoại xác nhận xóa dữ liệu

![Hộp thoại xác nhận xóa](images/xac-nhan-xoa.png)

### 4.5. Hộp thoại xác nhận thoát ứng dụng

![Hộp thoại xác nhận thoát](images/xac-nhan-thoat.png)

### 4.6. Kết quả sau khi xóa dữ liệu

![Kết quả sau khi xóa dữ liệu](images/ket-qua-xoa.png)

## 5. Cấu trúc thư mục

```text
Bt01/
│
├── App.js
├── README.md
│
└── images/
    ├── giao-dien-chinh.png
    ├── nhap-thong-tin.png
    ├── luu-thong-tin.png
    ├── xac-nhan-xoa.png
    ├── xac-nhan-thoat.png
    └── ket-qua-xoa.png
```

## 6. Link ứng dụng

- **Nền tảng:** Expo Snack
- **Tên ứng dụng:** AlertApp
- **Link chạy ứng dụng:** https://snack.expo.dev/@dai2121/allertapp

## 7. Kết luận

vận dụng thành công React Native để xây dựng ứng dụng có giao diện tương tác và xử lý các thao tác cơ bản.

Ứng dụng đáp ứng các yêu cầu về nhập thông tin, lưu dữ liệu, xóa dữ liệu, xác nhận thao tác và hiển thị kết quả. Qua đó giúp củng cố kiến thức về React Hooks, quản lý trạng thái và xây dựng giao diện trong React Native.
