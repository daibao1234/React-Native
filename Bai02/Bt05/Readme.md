# BÀI TẬP 5 – THIẾT KẾ GIAO DIỆN CÓ HIỆU ỨNG ĐỘNG

## 1. Giới thiệu

**Tên ứng dụng:** Focus Journey

Focus Journey là ứng dụng theo dõi mục tiêu học tập được xây dựng bằng React Native và Expo. Ứng dụng giúp người dùng quản lý lộ trình học tập thông qua các bước thực hiện, theo dõi tiến độ hoàn thành và ghi nhận thời gian học tập.

Giao diện sử dụng màu sắc hiện đại, bố cục trực quan và các hiệu ứng chuyển động nhằm tăng trải nghiệm tương tác với người dùng.

### Công nghệ sử dụng

- React Native
- Expo Snack
- JavaScript
- React Hooks: `useState`, `useEffect`, `useRef`
- Animated API của React Native

## 2. Chức năng chính

- Hiển thị thông tin mục tiêu học tập React Native.
- Theo dõi tiến độ hoàn thành theo phần trăm.
- Chia mục tiêu thành 5 bước học tập cụ thể.
- Cập nhật trạng thái từng bước khi người dùng nhấn nút.
- Tính tổng thời gian học tập đã hoàn thành.
- Hiển thị thông báo khi hoàn thành toàn bộ mục tiêu.
- Hỗ trợ đặt lại tiến độ để thực hiện lại từ đầu.

## 3. Cấu trúc Component

Ứng dụng được chia thành 5 Component gồm 3 Component chính theo yêu cầu bài tập và 2 Component phụ hỗ trợ giao diện.

### 3.1. ProgressCard

Component ProgressCard hiển thị thông tin mục tiêu và tiến độ học tập.

Chức năng:
- Hiển thị tên mục tiêu hiện tại.
- Tính phần trăm hoàn thành dựa trên số bước đã thực hiện.
- Hiển thị thanh tiến trình.
- Tạo hiệu ứng thanh tiến trình chạy mượt bằng `Animated.timing`.
- Hiệu ứng phóng to biểu tượng bằng `Animated.spring`.

**Props sử dụng:**
- `done`: Số bước đã hoàn thành.
- `total`: Tổng số bước cần thực hiện.

### 3.2. ActionButton

Component ActionButton tạo nút tương tác để người dùng cập nhật tiến độ.

Chức năng:
- Bắt đầu thực hiện mục tiêu.
- Chuyển sang bước học tập tiếp theo.
- Vô hiệu hóa nút khi hoàn thành tất cả các bước.
- Tạo hiệu ứng nhấn nút bằng `Animated.spring`.
- Tạo hiệu ứng nhịp nhẹ khi mục tiêu chưa hoàn thành.

**Props sử dụng:**
- `done`: Số bước đã hoàn thành.
- `total`: Tổng số bước.
- `onPress`: Hàm xử lý sự kiện nhấn nút.

### 3.3. AnimatedMessage

Component AnimatedMessage hiển thị thông báo khi người dùng hoàn thành mục tiêu học tập.

Chức năng:
- Hiển thị thông báo khi tiến độ đạt 100%.
- Tạo hiệu ứng xuất hiện dần bằng `Animated.timing`.
- Tạo hiệu ứng trượt bằng `Animated.spring`.
- Kết hợp hiệu ứng phóng to khi thông báo xuất hiện.

**Props sử dụng:**
- `visible`: Xác định trạng thái hiển thị thông báo.

### 3.4. StatCard

Component StatCard hiển thị các thông tin thống kê của mục tiêu học tập.

Các thông tin bao gồm:
- Tổng số mục tiêu.
- Số bước đã hoàn thành.
- Tổng số phút học tập.

### 3.5. StepItem

Component StepItem hiển thị từng bước trong lộ trình học tập.

Chức năng:
- Hiển thị tên và mô tả từng bước.
- Hiển thị thời gian dự kiến.
- Phân biệt trạng thái đã hoàn thành, đang thực hiện và chưa thực hiện.
- Tạo hiệu ứng nảy nhẹ khi một bước được hoàn thành.

## 4. Các hiệu ứng động được sử dụng

Ứng dụng sử dụng Animated API của React Native để triển khai các hiệu ứng:

| Hiệu ứng | Thành phần | API sử dụng |
|---|---|---|
| Thanh tiến trình chạy mượt | ProgressCard | Animated.timing |
| Biểu tượng phóng to | ProgressCard | Animated.spring |
| Nút nhấn co lại và trở về | ActionButton | Animated.sequence |
| Nút nhịp nhẹ | ActionButton | Animated.loop |
| Thông báo xuất hiện dần | AnimatedMessage | Animated.timing |
| Thông báo trượt và phóng to | AnimatedMessage | Animated.spring |
| Bước học tập nảy nhẹ | StepItem | Animated.spring |

## 5. Quản lý trạng thái

Ứng dụng sử dụng `useState` để quản lý số bước đã hoàn thành.

```jsx
const [done, setDone] = useState(0);

const completed = done >= TOTAL;

const handleAction = () =>
  setDone((d) => Math.min(d + 1, TOTAL));

const handleReset = () => setDone(0);
```

Mỗi lần nhấn nút, số bước hoàn thành tăng thêm một đơn vị. Tiến độ được tính dựa trên tổng số bước trong lộ trình.

```jsx
const progress = Math.round((done / total) * 100);
```

## 6. Hình ảnh giao diện ứng dụng

### Hình 1. Giao diện chính

Ảnh chụp toàn bộ màn hình ứng dụng, bao gồm lời chào, thẻ mục tiêu và thông tin tiến độ ban đầu.

![Giao diện chính](images/giao-dien-chinh.png)

### Hình 2. Component ProgressCard

Ảnh chụp thẻ mục tiêu với phần trăm hoàn thành và thanh tiến trình sau khi thực hiện một số bước học tập.

![ProgressCard](images/progress-card.png)

### Hình 3. Lộ trình học tập

Ảnh chụp danh sách 5 bước học tập, thể hiện trạng thái đã hoàn thành, đang thực hiện và chưa thực hiện.

![Lộ trình học tập](images/lo-trinh-hoc-tap.png)

### Hình 4. Component ActionButton

Ảnh chụp nút bắt đầu hoặc tiếp tục mục tiêu, thể hiện giao diện tương tác trong quá trình thực hiện.

![ActionButton](images/action-button.png)

### Hình 5. Component AnimatedMessage

Ảnh chụp giao diện khi hoàn thành toàn bộ mục tiêu, tiến độ đạt 100% và thông báo chúc mừng xuất hiện.

![AnimatedMessage](images/animated-message.png)

## 7. Kết luận

xây dựng thành công giao diện ứng dụng React Native có sử dụng hiệu ứng động và khả năng tương tác.

Ứng dụng Focus Journey đã triển khai ba Component chính gồm ProgressCard, ActionButton và AnimatedMessage, sử dụng thêm StatCard và StepItem để tổ chức giao diện và hiển thị thông tin.

## 8. Liên kết ứng dụng

- **Expo Snack:** Dán đường dẫn Snack của ứng dụng tại đây.
- **GitHub:** Dán đường dẫn repository bài tập tại đây.
