# BÀI TẬP 3: THIẾT KẾ DANH SÁCH SẢN PHẨM CÓ THỂ TÁI SỬ DỤNG

## 1. Giới thiệu

Xây dựng ứng dụng **GEAR STORE** bằng React Native trên nền tảng Expo. Ứng dụng mô phỏng giao diện cửa hàng chuyên kinh doanh linh kiện máy tính và thiết bị Gaming.

Ứng dụng cho phép hiển thị danh sách sản phẩm, thông tin chi tiết cơ bản, phân loại sản phẩm và thêm sản phẩm vào giỏ hàng.

## 2. Công nghệ sử dụng

- React Native.
- Expo Snack.
- JavaScript.
- Component và Props.
- FlatList.
- useState.

## 3. Các chức năng chính

- Hiển thị danh sách 8 sản phẩm linh kiện PC.
- Mỗi sản phẩm có hình ảnh, tên, giá bán và mô tả.
- Sử dụng component `ProductCard` để xây dựng giao diện sản phẩm có thể tái sử dụng.
- Truyền dữ liệu sản phẩm thông qua `props`.
- Sử dụng `FlatList` để hiển thị danh sách sản phẩm theo dạng 2 cột.
- Lọc sản phẩm theo từng danh mục.
- Thêm sản phẩm vào giỏ hàng và cập nhật số lượng.

## 4. Cấu trúc dữ liệu sản phẩm

Dữ liệu sản phẩm được khai báo trong mảng `PRODUCTS`. Mỗi sản phẩm gồm các thuộc tính:

| Thuộc tính | Ý nghĩa |
|---|---|
| `id` | Mã sản phẩm |
| `name` | Tên sản phẩm |
| `category` | Danh mục sản phẩm |
| `price` | Giá bán |
| `description` | Mô tả sản phẩm |
| `image` | Đường dẫn hình ảnh |

## 5. Component ProductCard

Component `ProductCard` được xây dựng để hiển thị thông tin của từng sản phẩm.

```jsx
const ProductCard = ({ product, onAddToCart }) => {
  return (
    <View style={styles.card}>
      <Image
        source={{ uri: product.image }}
        style={styles.productImage}
      />

      <Text>{product.name}</Text>
      <Text>{product.description}</Text>
      <Text>
        {product.price.toLocaleString('vi-VN')}đ
      </Text>

      <TouchableOpacity
        onPress={() => onAddToCart(product)}
      >
        <Text>+</Text>
      </TouchableOpacity>
    </View>
  );
};
```

Component nhận dữ liệu thông qua `props`, giúp tái sử dụng cùng một cấu trúc giao diện cho nhiều sản phẩm khác nhau.

## 6. Hiển thị danh sách bằng FlatList

Sử dụng `FlatList` để hiển thị dữ liệu sản phẩm từ mảng `PRODUCTS`.

```jsx
<FlatList
  data={filteredProducts}
  numColumns={2}
  keyExtractor={item => item.id}
  renderItem={({ item }) => (
    <ProductCard
      product={item}
      onAddToCart={addToCart}
    />
  )}
/>
```

Nhờ sử dụng `ProductCard`, mỗi sản phẩm được hiển thị theo cùng một cấu trúc mà không cần viết lại giao diện nhiều lần.

## 7. Hình ảnh giao diện ứng dụng

### 7.1. Giao diện chính GEAR STORE

<!-- Chèn ảnh giao diện chính tại đây: images/home.png -->

### 7.2. Danh sách sản phẩm linh kiện PC

<!-- Chèn ảnh danh sách sản phẩm tại đây: images/products.png -->

### 7.3. Các danh mục sản phẩm

<!-- Chèn ảnh danh mục sản phẩm tại đây: images/categories.png -->

### 7.4. Lọc sản phẩm theo danh mục

<!-- Chèn ảnh kết quả lọc sản phẩm tại đây: images/filter.png -->

### 7.5. Thêm sản phẩm vào giỏ hàng

<!-- Chèn ảnh giỏ hàng sau khi thêm sản phẩm tại đây: images/cart.png -->

## 8. Kết quả đạt được

Sau khi hoàn thành, ứng dụng GEAR STORE đã đáp ứng các nội dung chính của bài tập:

- Xây dựng được danh sách sản phẩm có thể tái sử dụng.
- Tạo component `ProductCard` riêng biệt.
- Truyền dữ liệu giữa các component bằng `props`.
- Sử dụng `FlatList` để hiển thị danh sách sản phẩm.
- Hiển thị đầy đủ thông tin cơ bản của từng sản phẩm.
- Bổ sung chức năng lọc danh mục và thêm sản phẩm vào giỏ hàng.

Qua bài tập, hiểu rõ hơn cách tổ chức component, truyền dữ liệu bằng props và xây dựng danh sách dữ liệu trong React Native.

## 9. Liên kết ứng dụng

- **Expo Snack:** <!-- Dán link Expo Snack của ứng dụng tại đây -->
