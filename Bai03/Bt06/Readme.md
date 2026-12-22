# BÀI 6 – XÂY DỰNG ỨNG DỤNG QUẢN LÝ GHI CHÚ OFFLINE

## 1. Thông tin ứng dụng

- **Tên ứng dụng:** OfflineNoteApp
- **Nền tảng:** React Native
- **Môi trường phát triển:** Expo
- **Bài thực hành:** Bài 6 – Xây dựng ứng dụng quản lý ghi chú Offline
- **Học phần:** Bài 3 – Sử dụng các API (Application Programming Interface)

## 2. Giới thiệu

OfflineNoteApp là ứng dụng quản lý ghi chú cá nhân được xây dựng bằng React Native và Expo. Ứng dụng cho phép người dùng tạo, chỉnh sửa, xóa, tìm kiếm và phân loại ghi chú.

Ứng dụng sử dụng cơ chế lưu trữ dữ liệu cục bộ để quản lý ghi chú và hỗ trợ tự động lưu nội dung đang soạn khi chuyển ứng dụng xuống background. Khi mở lại ứng dụng, nội dung bản nháp có thể được khôi phục mà không cần kết nối Internet.

## 3. Công nghệ và API sử dụng

| Công nghệ / API | Chức năng |
|---|---|
| React Native | Xây dựng giao diện ứng dụng |
| Expo | Chạy và kiểm tra ứng dụng |
| AsyncStorage | Lưu trữ dữ liệu ghi chú cục bộ |
| AppState | Theo dõi trạng thái hoạt động của ứng dụng |
| Clipboard | Sao chép và dán nội dung ghi chú |
| Keyboard | Xử lý bàn phím khi nhập nội dung |
| PanResponder | Xử lý thao tác vuốt ghi chú |
| Alert | Hiển thị hộp thoại xác nhận trước khi xóa |

## 4. Các chức năng chính

- Thêm ghi chú mới.
- Chỉnh sửa nội dung ghi chú.
- Xóa ghi chú và xác nhận trước khi xóa.
- Tìm kiếm ghi chú.
- Phân loại ghi chú theo danh mục.
- Tự động lưu nội dung đang soạn khi ứng dụng chuyển xuống background.
- Khôi phục nội dung bản nháp khi mở lại ứng dụng.
- Sao chép nội dung ghi chú vào Clipboard.
- Dán nội dung từ Clipboard.
- Vuốt sang trái để xóa ghi chú.
- Vuốt sang phải để đánh dấu ghi chú quan trọng.
- Lưu trữ dữ liệu cục bộ, không yêu cầu kết nối Internet.

## 5. Hình ảnh minh họa ứng dụng

### Ảnh 01 – Giao diện màn hình chính

Hiển thị giao diện chính và danh sách ghi chú trong ứng dụng OfflineNoteApp.

![Màn hình chính](images/01-home.png)

### Ảnh 02 – Tạo ghi chú mới

Minh họa chức năng tạo ghi chú với tiêu đề và nội dung.

![Tạo ghi chú](images/02-create-note.png)

### Ảnh 03 – Chỉnh sửa ghi chú

Minh họa chức năng chỉnh sửa thông tin và nội dung ghi chú.

![Chỉnh sửa ghi chú](images/03-edit-note.png)

### Ảnh 04 – Tìm kiếm và phân loại ghi chú

Minh họa chức năng tìm kiếm và lọc ghi chú theo danh mục.

![Tìm kiếm và phân loại](images/04-search-filter.png)

### Ảnh 05 – Vuốt để xóa ghi chú

Minh họa thao tác vuốt sang trái để xóa ghi chú.

![Vuốt xóa ghi chú](images/05-swipe-delete.png)

### Ảnh 06 – Sao chép nội dung ghi chú

Minh họa chức năng sao chép nội dung ghi chú vào Clipboard.

![Sao chép ghi chú](images/06-clipboard.png)

### Ảnh 07 – Lưu và khôi phục bản nháp

Minh họa chức năng tự động lưu nội dung đang soạn khi chuyển ứng dụng xuống background và khôi phục khi mở lại.

![Lưu và khôi phục bản nháp](images/07-offline-draft.png)

## 6. Link ứng dụng

- **Link ứng dụng Expo:** [Dán link Expo Snack tại đây]
- **Link GitHub:** [Dán link repository Bt06 tại đây]

## 7. Cấu trúc thư mục

```text
Bt06/
│
├── App.js
├── README.md
│
└── images/
    ├── 01-home.png
    ├── 02-create-note.png
    ├── 03-edit-note.png
    ├── 04-search-filter.png
    ├── 05-swipe-delete.png
    ├── 06-clipboard.png
    └── 07-offline-draft.png
```

## 8. Kết luận

Qua bài thực hành, ứng dụng OfflineNoteApp đã vận dụng các API của React Native để xây dựng một ứng dụng quản lý ghi chú hoạt động ngoại tuyến.

Bài thực hành giúp củng cố kiến thức về quản lý trạng thái, xử lý sự kiện, lưu trữ dữ liệu cục bộ, theo dõi trạng thái ứng dụng, thao tác Clipboard và xử lý cử chỉ vuốt trên thiết bị di động.
