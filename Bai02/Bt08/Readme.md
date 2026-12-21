# BÀI 8: XÂY DỰNG ỨNG DỤNG KHÁM PHÁ ĐỊA ĐIỂM DU LỊCH

## 1. Giới thiệu

Xây dựng ứng dụng khám phá địa điểm du lịch (TravellingApp) sử dụng React Native và Expo.

Ứng dụng cho phép người dùng tìm kiếm, khám phá địa điểm du lịch, xem thông tin chi tiết và lưu lại những địa điểm yêu thích.

### Công nghệ sử dụng

- **Giao diện:** React Native, Expo.
- **Điều hướng:** React Navigation.
- **Tab:** Bottom Tab Navigation.
- **Menu:** Drawer Navigation.
- **Chi tiết:** Stack Navigation.
- **Hiển thị danh sách:** FlatList.
- **Bố cục:** Flexbox, ScrollView.
- **Quản lý trạng thái:** useState.

### Các chức năng chính

| Khu vực | Chức năng |
|---|---|
| Trang chủ | Banner du lịch và danh sách địa điểm |
| Danh mục | Phân loại địa điểm du lịch |
| Tìm kiếm | Tìm địa điểm theo tên |
| Chi tiết | Xem thông tin địa điểm |
| Yêu thích | Thêm và xóa địa điểm yêu thích |
| Cá nhân | Hiển thị thông tin người dùng |
| Drawer | Giới thiệu, Cài đặt và Liên hệ |

Ứng dụng sử dụng các component TravelHeader, DestinationCard, DestinationCard, CategoryList, FavoriteCard và ProfileInfo để tổ chức giao diện.

---

## 2. Hình ảnh chạy ứng dụng và kết quả thực hiện

Ứng dụng được xây dựng và chạy thử trên Expo Snack.

### 2.1. Giao diện trang chủ

Hiển thị banner du lịch, thanh tìm kiếm, danh mục và danh sách các địa điểm nổi bật.

**Hình 1: Giao diện trang chủ ứng dụng**

<!-- Chèn ảnh: images/home.png -->

![Trang chủ](images/home.png)

### 2.2. Danh sách địa điểm du lịch

Hiển thị ít nhất 6 địa điểm du lịch với hình ảnh và thông tin giới thiệu.

**Hình 2: Danh sách địa điểm du lịch**

<!-- Chèn ảnh: images/destinations.png -->

![Danh sách địa điểm](images/destinations.png)

### 2.3. Tìm kiếm và phân loại địa điểm

Thực hiện tìm kiếm địa điểm và lựa chọn danh mục để lọc danh sách.

**Hình 3: Tìm kiếm và phân loại địa điểm**

<!-- Chèn ảnh: images/search_category.png -->

![Tìm kiếm và phân loại](images/search_category.png)

### 2.4. Thông tin chi tiết địa điểm

Nhấn vào một địa điểm để mở màn hình chi tiết bằng Stack Navigation.

**Hình 4: Chi tiết địa điểm du lịch**

<!-- Chèn ảnh: images/destination_detail.png -->

![Chi tiết địa điểm](images/destination_detail.png)

### 2.5. Danh sách yêu thích

Hiển thị các địa điểm đã lưu, hỗ trợ thêm và xóa địa điểm yêu thích.

**Hình 5: Danh sách địa điểm yêu thích**

<!-- Chèn ảnh: images/favorites.png -->

![Yêu thích](images/favorites.png)

### 2.6. Thông tin cá nhân

Hiển thị giao diện cá nhân và các thông tin liên quan đến người dùng.

**Hình 6: Giao diện thông tin cá nhân**

<!-- Chèn ảnh: images/profile.png -->

![Thông tin cá nhân](images/profile.png)

### 2.7. Menu Drawer Navigation

Sử dụng Drawer Navigation để hiển thị các mục Giới thiệu, Cài đặt và Liên hệ.

**Hình 7: Menu điều hướng Drawer**

<!-- Chèn ảnh: images/drawer.png -->

![Drawer Navigation](images/drawer.png)

### 2.8. Giao diện trên điện thoại

Kiểm tra khả năng hiển thị và điều chỉnh bố cục trên màn hình điện thoại.

**Hình 8: Giao diện ứng dụng trên điện thoại**

<!-- Chèn ảnh: images/mobile.png -->

![Giao diện điện thoại](images/mobile.png)

---

## 3. Kết quả thực hiện

Ứng dụng đã xây dựng các khu vực chức năng chính:

- Trang khám phá địa điểm du lịch.
- Danh sách địa điểm và thông tin chi tiết.
- Tìm kiếm và phân loại địa điểm.
- Quản lý danh sách yêu thích.
- Trang thông tin cá nhân.
- Hệ thống điều hướng Tab, Drawer và Stack.

Giao diện sử dụng Flexbox và điều chỉnh theo kích thước màn hình để hỗ trợ cả Web và điện thoại.

---

## 4. Liên kết ứng dụng và mã nguồn

### 4.1. Liên kết ứng dụng Expo Snack

- **Tên ứng dụng:** TravellingApp.
- **Link Expo Snack:** Dán liên kết ứng dụng tại đây.

### 4.2. Liên kết GitHub

- **Repository:** Dán liên kết GitHub tại đây.
- **Thư mục bài tập:** Bai02/Bt08.

---

## 5. Kết luận

Qua bài thực hành, đã xây dựng được ứng dụng khám phá địa điểm du lịch bằng React Native và Expo.

Ứng dụng đáp ứng các yêu cầu về giao diện, hiển thị danh sách địa điểm, tìm kiếm, lưu địa điểm yêu thích và thông tin cá nhân.

Đồng thời, bài thực hành giúp vận dụng các kiến thức về Component, Props, State, FlatList, Flexbox và hệ thống điều hướng Tab Navigation, Drawer Navigation, Stack Navigation.
