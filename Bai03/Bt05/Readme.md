

# DeviceStateApp – Ứng dụng giám sát trạng thái thiết bị

## 1. Giới thiệu

**DeviceStateApp** là ứng dụng được xây dựng bằng React Native nhằm theo dõi trạng thái hoạt động của ứng dụng và tình trạng kết nối mạng trên thiết bị.

Ứng dụng sử dụng các API của React Native để tự động cập nhật thông tin, ghi nhận thời điểm chuyển đổi trạng thái và hiển thị lịch sử những sự kiện gần nhất.

## 2. Công nghệ sử dụng

- React Native.
- Expo Snack.
- JavaScript.
- React Hooks: `useState`, `useEffect`, `useRef`.
- `AppState`: Theo dõi trạng thái hoạt động của ứng dụng.
- `@react-native-community/netinfo`: Kiểm tra trạng thái và loại kết nối mạng.
- `StyleSheet`: Thiết kế giao diện.

## 3. Chức năng chính

### 3.1. Giám sát trạng thái ứng dụng

- Hiển thị trạng thái hoạt động hiện tại.
- Nhận biết các trạng thái Foreground, Background và Inactive.
- Tự động cập nhật khi ứng dụng thay đổi trạng thái.

### 3.2. Giám sát kết nối mạng

- Kiểm tra thiết bị có kết nối mạng hay không.
- Hiển thị loại kết nối: Wi-Fi, Di động, Ethernet và các loại mạng khác.
- Sử dụng màu xanh lá khi có kết nối.
- Sử dụng màu đỏ khi mất kết nối.
- Hiển thị tình trạng truy cập Internet.

### 3.3. Ghi nhận lịch sử hoạt động

- Ghi lại thời điểm ứng dụng chuyển sang Background.
- Ghi lại thời điểm ứng dụng quay lại Foreground.
- Ghi nhận sự kiện khi kết nối mạng thay đổi.
- Hiển thị tối đa 5 sự kiện gần nhất.
- Cho phép xóa lịch sử hoạt động.

### 3.4. Cập nhật và quản lý Listener

- Sử dụng `AppState.addEventListener()` để theo dõi trạng thái ứng dụng.
- Sử dụng `NetInfo.addEventListener()` để theo dõi kết nối mạng.
- Tự động cập nhật đồng hồ.
- Hủy các Listener và Timer khi Component bị unmount để tránh rò rỉ tài nguyên.

## 4. Cấu trúc các Component

| Component | Chức năng |
|---|---|
| `StatusDot` | Hiển thị chấm màu trạng thái. |
| `Header` | Hiển thị tên ứng dụng, thời gian và thông tin tổng quan. |
| `SectionTitle` | Hiển thị tiêu đề các khu vực. |
| `OverviewCard` | Hiển thị thông tin tổng quan của ứng dụng và mạng. |
| `MainOverview` | Hiển thị trạng thái hệ thống. |
| `RuntimeCard` | Hiển thị trạng thái vòng đời ứng dụng. |
| `NetworkCard` | Hiển thị thông tin kết nối mạng. |
| `EventItem` | Hiển thị một sự kiện trong lịch sử. |
| `EventHistory` | Quản lý và hiển thị danh sách sự kiện. |
| `Footer` | Hiển thị thông tin cuối ứng dụng. |
| `App` | Component chính, quản lý trạng thái và các Listener. |

## 5. Các đoạn code quan trọng

### 5.1. Theo dõi trạng thái ứng dụng

Sử dụng `AppState.addEventListener('change', ...)` để nhận biết khi ứng dụng chuyển đổi giữa Foreground và Background.

Khi trạng thái thay đổi, ứng dụng cập nhật giao diện và ghi nhận sự kiện tương ứng.

### 5.2. Theo dõi kết nối mạng

Sử dụng `NetInfo.addEventListener()` để nhận thông tin kết nối mạng, loại mạng và khả năng truy cập Internet.

Dữ liệu được cập nhật tự động khi trạng thái kết nối thay đổi.

### 5.3. Lưu 5 sự kiện gần nhất

```javascript
setEvents((current) => [event, ...current].slice(0, 5));
```

Đoạn code thêm sự kiện mới lên đầu danh sách và chỉ giữ lại tối đa 5 sự kiện gần nhất.

### 5.4. Hủy Listener khi Component bị unmount

```javascript
return () => subscription.remove();
```

```javascript
return () => unsubscribe();
```

Các hàm cleanup giúp hủy đăng ký theo dõi trạng thái ứng dụng và kết nối mạng khi Component bị gỡ bỏ.

### 5.5. Hủy bộ đếm thời gian

```javascript
return () => clearInterval(timer);
```

Đảm bảo bộ đếm thời gian được dừng khi Component bị unmount.

## 6. Hình ảnh giao diện ứng dụng

### 6.1. Giao diện tổng quan

![Giao diện tổng quan DeviceStateApp](images/dashboard-tong-quan.png)

### 6.2. Trạng thái hoạt động của ứng dụng

![Trạng thái Foreground của ứng dụng](images/trang-thai-ung-dung.png)

### 6.3. Trạng thái kết nối mạng

![Trạng thái kết nối mạng](images/trang-thai-mang.png)

### 6.4. Trạng thái khi mất kết nối mạng

![Trạng thái mất kết nối mạng](images/mang-mat-ket-noi.png)

### 6.5. Lịch sử chuyển đổi Foreground và Background

![Lịch sử chuyển đổi Foreground và Background](images/su-kien-background-foreground.png)

### 6.6. Danh sách 5 sự kiện gần nhất

![Danh sách 5 sự kiện gần nhất](images/lich-su-nam-su-kien.png)

## 7. Liên kết ứng dụng

- **Expo Snack:** https://snack.expo.dev/@dai2121/devicestateapp

## 8. Kết luận

Ứng dụng DeviceStateApp đã triển khai các chức năng giám sát trạng thái hoạt động, kiểm tra kết nối mạng và ghi nhận lịch sử sự kiện theo yêu cầu bài thực hành. Thông qua việc sử dụng AppState, NetInfo và React Hooks, ứng dụng có khả năng cập nhật thông tin tự động, quản lý Listener và giải phóng tài nguyên khi Component bị unmount.

