# BÀI TẬP 6: ỨNG DỤNG QUẢN LÝ THỜI KHÓA BIỂU CÁ NHÂN

## 1. Giới thiệu

**Tên ứng dụng:** ScheduleApp

ScheduleApp là ứng dụng quản lý thời khóa biểu cá nhân được xây dựng bằng React Native và Expo. Ứng dụng hỗ trợ sinh viên theo dõi lịch học trong tuần, xem thông tin môn học và thay đổi lịch học theo từng ngày.

## 2. Công nghệ sử dụng

- React Native
- JavaScript
- Expo
- React Hooks (`useState`)
- StyleSheet

## 3. Các chức năng chính

- Hiển thị tên ứng dụng và thông tin sinh viên.
- Hiển thị thời khóa biểu gồm 7 ngày trong tuần.
- Hiển thị danh sách môn học theo từng ngày.
- Cung cấp thông tin môn học, mã môn, phòng học, giờ học và giảng viên.
- Sử dụng màu sắc riêng để phân biệt các môn học.
- Cho phép chọn ngày để cập nhật danh sách lịch học tương ứng.
- Hiển thị thông báo khi ngày được chọn không có lịch học.

## 4. Các Component trong ứng dụng

| Component | Chức năng |
|---|---|
| `Header` | Hiển thị tên ứng dụng và biểu tượng |
| `StudentInfo` | Hiển thị thông tin sinh viên |
| `WeekSelector` | Hiển thị và xử lý chọn 7 ngày trong tuần |
| `ScheduleCard` | Hiển thị thông tin chi tiết từng môn học |
| `EmptyState` | Hiển thị thông báo khi không có lịch học |
| `Footer` | Hiển thị thông tin cuối trang |
| `App` | Component chính, quản lý trạng thái và kết hợp các component |

## 5. Hình ảnh giao diện ứng dụng

Giao diện tổng quan

![Trang chủ](./images/trangchu_screenshot.png)

Thanh chọn 7 ngày trong tuần

![Chọn ngày](./images/chonngay_screenshot.png)


Thay đổi lịch học theo ngày

![Lịch học theo ngày](./images/lichhoctheongay_screenshot.png)

Ngày không có lịch học

![Không có lịch](./images/khongcolich_screenshot.png)

## 6. Link ứng dụng Expo

**Tên ứng dụng:** ScheduleApp

**Link Expo Snack:** https://snack.expo.dev/@dai2121/scheduleapp

## 7. Kết luận

Ứng dụng ScheduleApp giúp sinh viên quản lý và theo dõi thời khóa biểu cá nhân một cách trực quan. Thông qua bài thực hành, em đã vận dụng React Native để xây dựng giao diện, chia nhỏ các thành phần bằng Component và sử dụng State để xử lý việc thay đổi lịch học theo ngày.
