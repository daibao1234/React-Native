# Bài 7. Xây dựng ứng dụng nhật ký hành trình GPS

## 1. Giới thiệu

**GPSApp – GPS Journal** là ứng dụng nhật ký hành trình được xây dựng bằng React Native và Expo. Ứng dụng sử dụng GPS để lấy tọa độ hiện tại, ghi nhận quá trình di chuyển và lưu lại lịch sử các hành trình trên thiết bị.

Giao diện được thiết kế theo phong cách bảng điều khiển theo dõi GPS, sử dụng tông màu tối kết hợp xanh ngọc và cam.

## 2. Công nghệ sử dụng

- React Native
- Expo
- Expo Location
- AsyncStorage
- Expo Clipboard
- React Native AppState
- React Native Alert
- Ionicons

## 3. Các chức năng chính

- Yêu cầu quyền truy cập vị trí thiết bị.
- Hiển thị vĩ độ, kinh độ, độ chính xác và thời gian ghi nhận.
- Cập nhật vị trí GPS hiện tại.
- Bắt đầu và kết thúc hành trình.
- Theo dõi sự thay đổi vị trí trong quá trình hoạt động.
- Tính tổng quãng đường dựa trên các tọa độ GPS thu được.
- Hiển thị thời gian thực hiện hành trình.
- Lưu lịch sử hành trình bằng AsyncStorage.
- Khôi phục dữ liệu hành trình đang thực hiện khi mở lại ứng dụng.
- Sao chép thông tin hành trình vào Clipboard.
- Xem chi tiết và xóa lịch sử hành trình.

## 4. Giao diện và kết quả thực hiện

### Ảnh 01 – Giao diện trang chủ

![Giao diện trang chủ](images/01-home.png)

### Ảnh 02 – Cấp quyền và hiển thị tọa độ GPS

![Cấp quyền và tọa độ GPS](images/02-location.png)

### Ảnh 03 – Bắt đầu theo dõi hành trình

![Bắt đầu hành trình](images/03-start-trip.png)

### Ảnh 04 – Theo dõi hành trình đang hoạt động

![Theo dõi hành trình](images/04-tracking.png)

### Ảnh 05 – Kết thúc và lưu hành trình

![Kết thúc hành trình](images/05-stop-trip.png)

### Ảnh 06 – Lịch sử và chi tiết hành trình

![Lịch sử hành trình](images/06-history.png)

### Ảnh 07 – Sao chép và xóa lịch sử

**Ảnh 07:** Sao chép thông tin hành trình.

![Sao chép thông tin hành trình](images/07-copy-delete.png)

**Ảnh 07.1:** Xác nhận xóa lịch sử hành trình.

![Xác nhận xóa lịch sử](images/07.1-copy-delete.png)

## 5. Link ứng dụng Expo

- **Expo Snack:** [Mở ứng dụng GPSApp](DÁN_LINK_EXPO_SNACK_VÀO_ĐÂY)

## 6. Cách chạy ứng dụng

1. Mở dự án bằng Expo Snack hoặc môi trường Expo phù hợp.
2. Bổ sung các thư viện cần thiết nếu môi trường chưa có.
3. Cấp quyền truy cập vị trí khi ứng dụng yêu cầu.
4. Bật dịch vụ định vị trên thiết bị.
5. Chạy ứng dụng và kiểm tra các chức năng GPSApp.

## 7. Lưu trữ dữ liệu

Ứng dụng sử dụng AsyncStorage để lưu lịch sử hành trình và thông tin hành trình đang thực hiện.

Dữ liệu được lưu cục bộ trên thiết bị, không cần máy chủ hoặc kết nối cơ sở dữ liệu bên ngoài.

## 8. Kết luận

Qua bài thực hành, ứng dụng đã vận dụng các API của React Native và Expo để xây dựng chức năng lấy vị trí GPS, theo dõi hành trình, tính quãng đường, lưu trữ dữ liệu, sao chép thông tin và quản lý lịch sử hành trình.
