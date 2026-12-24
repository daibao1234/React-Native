# SettingsApp – My Settings

#**Bài tập 1: Ứng dụng cài đặt cá nhân**

## 1. Giới thiệu
SettingsApp là ứng dụng quản lý cài đặt cá nhân viết bằng React Native và Expo. Người dùng có thể chỉnh hồ sơ, giao diện, ngôn ngữ, cỡ chữ và thông báo. Cấu hình được lưu trên thiết bị và khôi phục khi mở lại.

## 2. Link bài làm
- **Link Expo (Snack):** `DÁN LINK EXPO VÀO ĐÂY`

## 3. Chức năng đã thực hiện
| Chức năng | Mô tả |
|---|---|
| Thông tin cá nhân | Sửa họ tên, email, có kiểm tra hợp lệ và thông báo kết quả lưu |
| Ngôn ngữ | Tiếng Việt hoặc English |
| Cỡ chữ | Nhỏ, Vừa, Lớn |
| Giao diện | Chuyển Light/Dark bằng Switch |
| Thông báo | Chung, email, khuyến mãi, cập nhật. Tắt mục chung thì các mục con bị khóa |
| Lưu trữ | `getSettings()`, `saveSettings()`, `resetSettings()` với AsyncStorage, dạng JSON |
| Khôi phục | Đọc cấu hình khi khởi động, có màn hình tải |
| Reset | Có hộp thoại Hủy / Xác nhận |
| Responsive | Màn hình hẹp 1 cột, màn hình rộng 2 cột |

Ứng dụng chỉ lưu tùy chọn thông báo, không gửi thông báo đẩy.

## 4. Công nghệ sử dụng
| Công nghệ | Vai trò |
|---|---|
| Expo, React Native | Xây dựng ứng dụng |
| JavaScript | Ngôn ngữ lập trình |
| @react-native-async-storage/async-storage | Lưu dữ liệu trên thiết bị |
| react-native-safe-area-context | Tránh bị che bởi tai thỏ, status bar |
| @expo/vector-icons | Icon |
| expo-status-bar | Thanh trạng thái |

## 5. Cài đặt và chạy
**Cách 1, Expo Snack:** mở link ở mục 2, chọn xem Web hoặc quét QR bằng Expo Go.

**Cách 2, trên máy tính** (trong thư mục `Bt01` đã có `package.json`):
```bash
npm install
npx expo start
```
- Android Emulator: nhấn `a`.
- iOS Simulator (cần macOS): nhấn `i`.
- Điện thoại thật: quét QR bằng Expo Go hỗ trợ đúng phiên bản SDK.

## 6. Screenshots – Hình ảnh minh chứng

### Ảnh 1: Light Mode
Màn hình cài đặt chính ở chế độ sáng.

![Light Mode](docs/screenshots/01-settings-light.png)

### Ảnh 2: Dark Mode
Toàn bộ giao diện chuyển sang tối.

![Dark Mode](docs/screenshots/02-settings-dark.png)

### Ảnh 3: Chỉnh sửa hồ sơ
Form sửa họ tên và email.

![Chỉnh sửa hồ sơ](docs/screenshots/03-profile-edit.png)

### Ảnh 4: Ngôn ngữ và cỡ chữ
Giao diện với English và cỡ chữ Lớn.

![Ngôn ngữ và cỡ chữ](docs/screenshots/04-language-fontsize.png)

### Ảnh 5: Thông báo
Các Switch thông báo.

![Thông báo](docs/screenshots/05-notifications.png)

### Ảnh 6: Xác nhận Reset
Hộp thoại xác nhận khôi phục mặc định.

![Xác nhận Reset](docs/screenshots/06-reset-confirmation.png)

### Ảnh 7: Sau khi Reset
Cấu hình đã trở về mặc định.

![Sau Reset](docs/screenshots/07-reset-success.png)

### Ảnh 8: Dữ liệu được giữ lại
Cấu hình còn nguyên sau khi đóng và mở lại ứng dụng.

![Lưu dữ liệu](docs/screenshots/08-persistence.png)

## 7. Kiểm thử
| STT | Nội dung kiểm thử | Kết quả |
|---|---|---|
| 1 | Chỉnh sửa họ tên | Chưa kiểm thử |
| 2 | Chỉnh sửa email | Chưa kiểm thử |
| 3 | Thay đổi ngôn ngữ | Chưa kiểm thử |
| 4 | Thay đổi cỡ chữ | Chưa kiểm thử |
| 5 | Chuyển Light/Dark Mode | Chưa kiểm thử |
| 6 | Bật/tắt thông báo | Chưa kiểm thử |
| 7 | Lưu AsyncStorage | Chưa kiểm thử |
| 8 | Khôi phục dữ liệu | Chưa kiểm thử |
| 9 | Reset Settings | Chưa kiểm thử |
| 10 | Đóng và mở lại ứng dụng | Chưa kiểm thử |

## 8. Kết luận
Bài tập đã xây dựng ứng dụng cài đặt cá nhân với các chức năng quản lý hồ sơ, giao diện sáng/tối, ngôn ngữ, cỡ chữ, thông báo và khôi phục mặc định. Qua bài này, em thực hành quản lý state trong React Native, lưu dữ liệu bằng AsyncStorage và thiết kế giao diện co giãn theo kích thước màn hình.
