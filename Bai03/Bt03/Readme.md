# SCREEN APP – ỨNG DỤNG NHẬN DIỆN KÍCH THƯỚC MÀN HÌNH

**Bài 3: Sử dụng các API (Application Programming Interface)**

## 1. Giới thiệu

ScreenApp là ứng dụng React Native được xây dựng nhằm tìm hiểu và sử dụng API nhận diện kích thước vùng hiển thị của thiết bị.

Ứng dụng có khả năng hiển thị chiều rộng, chiều cao màn hình, xác định hướng hiển thị ngang hoặc dọc. Ngoài ra, ứng dụng còn có danh sách sáu sản phẩm và tự động thay đổi bố cục từ một cột sang hai hoặc ba cột tùy theo kích thước vùng hiển thị.

## 2. Công nghệ sử dụng

- React Native.
- JavaScript.
- Expo Snack.
- React Hooks: `useWindowDimensions`.
- `StyleSheet` để thiết kế giao diện.
- Component tự xây dựng: `ProductCard`.

## 3. Link ứng dụng Expo

- **Tên ứng dụng:** ScreenApp
- **Link Expo Snack:** Dán link ứng dụng tại đây.

## 4. Các chức năng chính và code thực hiện

### 4.1. Nhận diện kích thước màn hình

Sử dụng `useWindowDimensions()` để lấy chiều rộng và chiều cao vùng hiển thị hiện tại.

```jsx
const { width, height } = useWindowDimensions();
```

Các giá trị được hiển thị trực tiếp trên giao diện và tự cập nhật khi kích thước cửa sổ thay đổi.

### 4.2. Xác định hướng màn hình

So sánh chiều rộng với chiều cao để xác định thiết bị đang ở chế độ ngang hay dọc.

```jsx
const isLandscape = width > height;
const orientation = isLandscape ? 'NGANG' : 'DỌC';
```

### 4.3. Tự động thay đổi số cột

Ứng dụng sử dụng điều kiện dựa trên chiều rộng vùng hiển thị:

```jsx
let columns = 1;

if (width >= 900) {
  columns = 3;
} else if (width >= 560) {
  columns = 2;
}
```

- Dưới 560 px: hiển thị một cột.
- Từ 560 px đến dưới 900 px: hiển thị hai cột.
- Từ 900 px trở lên: hiển thị ba cột.

### 4.4. Tính toán kích thước thẻ sản phẩm

Chiều rộng mỗi thẻ được tính toán dựa trên chiều rộng nội dung, số cột và khoảng cách giữa các thẻ.

```jsx
const contentWidth = Math.min(width - 32, 1100);
const gap = 16;

const cardWidth =
  (contentWidth - gap * (columns - 1)) / columns;
```

### 4.5. Tạo Component thẻ sản phẩm

Mỗi sản phẩm được hiển thị thông qua Component `ProductCard`, giúp tái sử dụng giao diện và quản lý nội dung từng sản phẩm.

```jsx
const ProductCard = ({ product, cardWidth }) => {
  return (
    <View style={[styles.productCard, { width: cardWidth }]}>
      {/* Nội dung thẻ sản phẩm */}
    </View>
  );
};
```

Danh sách sáu sản phẩm được hiển thị bằng `map()`:

```jsx
{PRODUCTS.map((product) => (
  <ProductCard
    key={product.id}
    product={product}
    cardWidth={cardWidth}
  />
))}
```

### 4.6. Tự động cập nhật giao diện

Khi thay đổi kích thước cửa sổ hoặc xoay thiết bị, `useWindowDimensions()` cập nhật lại kích thước. Component chính được render lại, từ đó cập nhật hướng màn hình, số cột và kích thước các thẻ sản phẩm.

## 5. Hình ảnh giao diện và kết quả thực hiện

### 5.1. Giao diện màn hình dọc – Một cột

![Giao diện màn hình dọc](./images/giao-dien-doc.png)

### 5.2. Giao diện màn hình rộng – Hai cột

![Giao diện hai cột](./images/giao-dien-2-cot.png)

### 5.3. Giao diện màn hình rộng – Ba cột

![Giao diện ba cột](./images/giao-dien-3-cot.png)

### 5.4. Thông tin kích thước và hướng màn hình

![Thông tin màn hình](./images/thong-tin-man-hinh.png)

### 5.5. Component thẻ sản phẩm

![Component ProductCard](./images/component-san-pham.png)

## 6. Cấu trúc thư mục

```text
Bai03/
└── Bt03/
    ├── App.js
    ├── Readme.md
    └── images/
        ├── giao-dien-doc.png
        ├── giao-dien-2-cot.png
        ├── giao-dien-3-cot.png
        ├── thong-tin-man-hinh.png
        └── component-san-pham.png
```

## 7. Kết luận

Qua bài thực hành ScreenApp, ứng dụng đã sử dụng `useWindowDimensions()` trong React Native để nhận diện kích thước vùng hiển thị của thiết bị.

Các chức năng chính được triển khai gồm: hiển thị chiều rộng và chiều cao màn hình, xác định hướng ngang hoặc dọc, tự động thay đổi số cột sản phẩm theo kích thước vùng hiển thị và cập nhật giao diện khi kích thước cửa sổ thay đổi.

Bên cạnh đó, việc xây dựng Component `ProductCard` giúp tổ chức mã nguồn rõ ràng, tái sử dụng giao diện và thuận tiện hơn trong quá trình phát triển ứng dụng React Native.
