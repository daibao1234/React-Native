# BÀI 10: ỨNG DỤNG GIỎ HÀNG MINI VỚI REDUX

## 1. Giới thiệu

Xây dựng ứng dụng ShoppingApp bằng React Native và Expo, sử dụng Redux để quản lý trạng thái giỏ hàng tập trung.

Ứng dụng cho phép người dùng khám phá sản phẩm, xem thông tin chi tiết, thêm sản phẩm vào giỏ hàng, điều chỉnh số lượng và thực hiện thanh toán giả lập.

### Công nghệ sử dụng

- **Giao diện:** React Native, Expo.
- **Quản lý trạng thái:** Redux Toolkit.
- **Kết nối Redux:** React Redux.
- **Hiển thị danh sách:** FlatList.
- **Bố cục:** Flexbox, ScrollView.
- **Biểu tượng:** Expo Vector Icons.
- **Điều hướng:** Quản lý các màn hình trong ứng dụng.

### Các chức năng chính

| Khu vực | Chức năng |
|---|---|
| Trang chủ | Hiển thị danh sách sản phẩm |
| Danh mục | Phân loại sản phẩm |
| Chi tiết | Xem thông tin chi tiết sản phẩm |
| Giỏ hàng | Thêm và quản lý sản phẩm |
| Số lượng | Tăng, giảm số lượng sản phẩm |
| Xóa sản phẩm | Xóa sản phẩm khỏi giỏ hàng |
| Tổng kết | Tính tổng số lượng và tổng tiền |
| Thanh toán | Thanh toán giả lập và thông báo thành công |
| Cá nhân | Hiển thị giao diện thông tin cá nhân |

### Component sử dụng

- **ProductCard:** Hiển thị thông tin sản phẩm trong danh sách.
- **ProductDetail:** Hiển thị thông tin chi tiết sản phẩm.
- **CartItem:** Hiển thị từng sản phẩm trong giỏ hàng.
- **CartBadge:** Hiển thị số lượng sản phẩm trên biểu tượng giỏ hàng.
- **CartSummary:** Hiển thị tổng số lượng và tổng tiền đơn hàng.

---

## 2. Hình ảnh chạy ứng dụng và kết quả thực hiện

Ứng dụng được xây dựng và chạy thử trên Expo Snack.

### 2.1. Giao diện trang chủ và danh sách sản phẩm

Hiển thị danh sách các sản phẩm với hình ảnh, tên, giá bán và danh mục. Giao diện hỗ trợ hiển thị trên cả máy tính và điện thoại.

**Hình 1: Giao diện trang chủ ShoppingApp**

![Trang chủ](images/home.png)

### 2.2. Danh mục sản phẩm

Hiển thị các danh mục giúp người dùng lựa chọn và lọc sản phẩm theo nhu cầu.

**Hình 2: Danh mục sản phẩm**

![Danh mục sản phẩm](images/categories.png)

### 2.3. Chi tiết sản phẩm

Nhấn vào sản phẩm để xem hình ảnh, tên, giá và thông tin mô tả chi tiết. Người dùng có thể thêm sản phẩm vào giỏ hàng.

**Hình 3: Chi tiết sản phẩm**

![Chi tiết sản phẩm](images/product_detail.png)

### 2.4. Thêm sản phẩm vào giỏ hàng

Cho phép thêm sản phẩm vào giỏ hàng. Số lượng sản phẩm được cập nhật trên biểu tượng giỏ hàng.

**Hình 4: Thêm sản phẩm vào giỏ hàng**

![Thêm vào giỏ hàng](images/add_to_cart.png)

### 2.5. Quản lý giỏ hàng

Hiển thị các sản phẩm đã thêm vào giỏ. Người dùng có thể tăng, giảm số lượng hoặc xóa sản phẩm khỏi giỏ hàng.

**Hình 5: Giao diện quản lý giỏ hàng**

![Giỏ hàng](images/cart.png)

### 2.6. Tổng số lượng và tổng tiền

Tự động cập nhật tổng số lượng sản phẩm và tổng tiền khi người dùng thay đổi giỏ hàng.

**Hình 6: Tổng kết giỏ hàng**

![Tổng kết giỏ hàng](images/cart_summary.png)

### 2.7. Thanh toán giả lập

Thực hiện thanh toán giả lập và hiển thị thông báo đặt hàng thành công sau khi hoàn tất.

**Hình 7: Kết quả thanh toán**

![Thanh toán thành công](images/checkout.png)

### 2.8. Giao diện cá nhân

Hiển thị khu vực thông tin cá nhân và các nội dung liên quan trong ứng dụng.

**Hình 8: Giao diện cá nhân**

![Thông tin cá nhân](images/profile.png)

---

## 3. Kết quả thực hiện

Ứng dụng đã xây dựng và triển khai các chức năng chính:

- Hiển thị danh sách hơn 8 sản phẩm.
- Xem thông tin chi tiết sản phẩm.
- Thêm sản phẩm vào giỏ hàng.
- Tăng, giảm số lượng sản phẩm.
- Xóa sản phẩm khỏi giỏ hàng.
- Tự động tính tổng số lượng và tổng tiền.
- Hiển thị số lượng sản phẩm trên biểu tượng giỏ hàng.
- Sử dụng Redux quản lý dữ liệu giỏ hàng tập trung.
- Thanh toán giả lập và thông báo đặt hàng thành công.

Giao diện được thiết kế linh hoạt, hỗ trợ hiển thị trên trình duyệt máy tính và thiết bị di động.

---

## 4. Liên kết ứng dụng và mã nguồn

### 4.1. Liên kết ứng dụng Expo Snack

- **Tên ứng dụng:** ShoppingApp.
- **Link Expo Snack:** Dán liên kết ứng dụng tại đây.

### 4.2. Liên kết GitHub

- **Repository:** https://github.com/daibao1234/React-Native
- **Thư mục bài tập:** `Bai02/Bt10`.

---

## 5. Kết luận

Qua bài thực hành, đã xây dựng được ứng dụng ShoppingApp bằng React Native và Expo, vận dụng Redux Toolkit để quản lý trạng thái giỏ hàng.

Ứng dụng đáp ứng các yêu cầu về hiển thị sản phẩm, xem chi tiết, quản lý giỏ hàng, tính toán tổng tiền và thanh toán giả lập.

Đồng thời, bài thực hành giúp củng cố kiến thức về Component, Props, State, FlatList, Flexbox và cách sử dụng Redux để quản lý trạng thái chung trong ứng dụng React Native.
