# BookingApp – Ứng dụng đặt lịch dịch vụ

## 1. Giới thiệu

BookingApp là ứng dụng đặt lịch dịch vụ được xây dựng bằng React Native và Expo. Ứng dụng hỗ trợ người dùng xem danh sách dịch vụ, tìm hiểu thông tin chi tiết, lựa chọn ngày giờ và nhập thông tin cá nhân để thực hiện đặt lịch.

Giao diện được thiết kế theo phong cách hiện đại, sử dụng tông màu xanh navy, xanh coban và cam san hô. Ứng dụng hỗ trợ bố cục linh hoạt trên điện thoại và màn hình rộng.

## 2. Công nghệ sử dụng

- React Native
- Expo
- JavaScript
- React Navigation
- React Hooks: useState, useEffect, useMemo
- React Native Components:
  - View
  - Text
  - Image
  - ScrollView
  - TextInput
  - Pressable
  - StyleSheet
  - StatusBar
  - Alert
- Platform và useWindowDimensions.

## 3. Chức năng chính

- Hiển thị trang chủ với banner giới thiệu BookingApp.
- Hiển thị danh sách dịch vụ kèm hình ảnh, tên, danh mục, đánh giá, giá và thời lượng.
- Xem chi tiết từng dịch vụ.
- Chọn ngày đặt lịch trong 7 ngày tiếp theo.
- Chọn khung giờ phục vụ.
- Nhập họ tên và số điện thoại khách hàng.
- Kiểm tra thông tin trước khi xác nhận.
- Hiển thị bảng tóm tắt dịch vụ, ngày giờ và chi phí.
- Xác nhận đặt lịch thành công.
- Quay lại chỉnh sửa thông tin lịch hẹn.
- Trở về trang chủ sau khi hoàn tất.

## 4. Các màn hình và Component

### 4.1. Các màn hình chính

| Tên màn hình | Chức năng |
|---|---|
| HomeScreen | Trang chủ và danh sách dịch vụ |
| ServiceDetailScreen | Hiển thị thông tin chi tiết dịch vụ |
| BookingScreen | Chọn ngày, giờ và nhập thông tin khách hàng |
| ConfirmationScreen | Hiển thị thông tin xác nhận lịch hẹn |

### 4.2. Các Component bắt buộc

| Component | Chức năng |
|---|---|
| ServiceCard | Hiển thị thông tin từng dịch vụ |
| DateSelector | Cho phép lựa chọn ngày |
| TimeSlot | Cho phép lựa chọn khung giờ |
| BookingSummary | Hiển thị thông tin tóm tắt đặt lịch |
| PrimaryButton | Nút thực hiện các thao tác |
| SectionTitle | Tiêu đề các khu vực giao diện |

### 4.3. Kỹ thuật sử dụng

- Stack Navigation: Điều hướng giữa các màn hình.
- useState: Quản lý ngày, giờ và thông tin khách hàng.
- useEffect: Cập nhật khung giờ khi thay đổi ngày.
- useMemo: Xác định ngày được chọn khi quay lại chỉnh sửa.
- TextInput: Nhập thông tin khách hàng.
- Pressable: Xử lý các thao tác nhấn.
- useWindowDimensions: Điều chỉnh bố cục theo kích thước màn hình.

## 5. Hình ảnh giao diện ứng dụng

### 5.1. Màn hình trang chủ (HomeScreen)

Hiển thị thương hiệu BookingApp, banner giới thiệu và danh sách các dịch vụ có sẵn.

![Trang chủ BookingApp](images/home.png)

### 5.2. Màn hình chi tiết dịch vụ (ServiceDetailScreen)

Hiển thị hình ảnh dịch vụ, danh mục, đánh giá, giá tiền, thời lượng và mô tả chi tiết.

![Chi tiết dịch vụ](images/service-detail.png)

### 5.3. Màn hình đặt lịch (BookingScreen)

Hiển thị chức năng chọn ngày, lựa chọn khung giờ và biểu mẫu nhập thông tin khách hàng.

![Màn hình đặt lịch](images/booking.png)

### 5.4. Màn hình tóm tắt đặt lịch (BookingSummary)

Hiển thị thông tin dịch vụ, ngày đặt, giờ đặt và tổng chi phí trước khi xác nhận.

![Tóm tắt đặt lịch](images/booking-summary.png)

### 5.5. Màn hình xác nhận (ConfirmationScreen)

Hiển thị thông báo đặt lịch thành công cùng thông tin khách hàng và chi tiết lịch hẹn.

![Xác nhận đặt lịch](images/confirmation.png)

## 6. Liên kết ứng dụng

- **Expo Snack:** Dán đường dẫn ứng dụng BookingApp tại đây.

## 7. Kết luận

xây dựng được ứng dụng đặt lịch dịch vụ với nhiều màn hình và các chức năng tương tác cơ bản. Bài tập giúp vận dụng kiến thức React Native, Stack Navigation, React Hooks và các Component để xây dựng giao diện ứng dụng có khả năng điều hướng và xử lý dữ liệu giữa các màn hình.
