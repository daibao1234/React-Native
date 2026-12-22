# Bài tập 2 – Ứng dụng sao chép văn bản (ClipboardApp)

## 1. Giới thiệu

**ClipboardApp** là ứng dụng sao chép và quản lý văn bản được xây dựng bằng React Native trên nền tảng Expo Snack.

Ứng dụng cho phép người dùng nhập nội dung, sao chép văn bản vào Clipboard, lấy nội dung từ Clipboard và xóa dữ liệu.

## 2. Công nghệ sử dụng

- React Native.
- JavaScript (ES6).
- Expo Snack.
- React Hooks (`useState`).
- Expo Clipboard (`expo-clipboard`).
- React Native `TextInput`.
- React Native `Keyboard`.
- StyleSheet.
- Responsive UI với `useWindowDimensions`.

## 3. Các chức năng chính

### 3.1. Nhập nội dung văn bản

- Cung cấp ô nhập nội dung bằng TextInput.
- Cho phép nhập và chỉnh sửa văn bản.
- Cập nhật nội dung theo thời gian thực.

### 3.2. Sao chép văn bản

- Sử dụng `Clipboard.setStringAsync()` để sao chép nội dung.
- Kiểm tra trường hợp người dùng chưa nhập văn bản.
- Hiển thị thông báo khi sao chép thành công.
- Tự động ẩn bàn phím bằng `Keyboard.dismiss()` sau khi sao chép.

### 3.3. Dán văn bản

- Sử dụng `Clipboard.getStringAsync()` để đọc dữ liệu Clipboard.
- Hiển thị nội dung được dán trong khu vực Clipboard.
- Thông báo khi Clipboard không có nội dung.

### 3.4. Xóa nội dung

- Xóa nội dung đang nhập.
- Xóa nội dung đã dán.
- Cập nhật trạng thái sau khi xóa.

### 3.5. Đếm số ký tự

- Hiển thị số ký tự hiện tại trong ô nhập.
- Tự động cập nhật khi người dùng nhập hoặc xóa văn bản.

### 3.6. Hiển thị trạng thái hoạt động

- Thông báo kết quả sao chép.
- Thông báo kết quả dán.
- Hiển thị cảnh báo khi nội dung trống.
- Theo dõi thao tác vừa thực hiện.

## 4. Giao diện và hình ảnh minh chứng

### 4.1. Giao diện chính của ứng dụng

Giao diện TEXTFORM với khu vực soạn thảo, Clipboard và thanh công cụ.

![Giao diện chính](./images/giao-dien-chinh.png)

### 4.2. Giao diện nhập văn bản

Người dùng nhập nội dung vào khu vực Composer. Số ký tự được cập nhật tự động.

![Giao diện nhập văn bản](./images/nhap-van-ban.png)

### 4.3. Chức năng sao chép văn bản

Nhấn Copy để sao chép nội dung vào Clipboard. Sau khi thực hiện, bàn phím được tự động ẩn và trạng thái được cập nhật.

![Sao chép văn bản](./images/sao-chep.png)

### 4.4. Chức năng dán văn bản

Nhấn Paste để lấy nội dung từ Clipboard và hiển thị trong khu vực Clipboard.

![Dán văn bản](./images/dan-van-ban.png)

### 4.5. Kiểm tra trường hợp chưa nhập nội dung

Khi nhấn Copy mà không nhập văn bản, ứng dụng hiển thị thông báo cảnh báo.

![Kiểm tra nội dung trống](./images/kiem-tra-trong.png)

### 4.6. Chức năng xóa nội dung

Nhấn Clear để xóa nội dung trong Editor và khu vực Clipboard.

![Xóa nội dung](./images/xoa-van-ban.png)

## 5. Một số đoạn code quan trọng

### 5.1. Khởi tạo trạng thái

```javascript
const [text, setText] = useState('');
const [pasted, setPasted] = useState('');
const [message, setMessage] = useState(
  'Workspace is ready. Start writing something.'
);
```

### 5.2. Sao chép văn bản

```javascript
const copyText = async () => {
  if (!text.trim()) {
    notify(
      'Nothing to copy. Please enter some text first.',
      'WARNING',
      'Copy failed'
    );
    return;
  }

  await Clipboard.setStringAsync(text);
  Keyboard.dismiss();

  notify(
    'Your text has been copied to the clipboard.',
    'COPIED',
    'Text copied successfully'
  );
};
```

### 5.3. Dán văn bản

```javascript
const pasteText = async () => {
  const value = await Clipboard.getStringAsync();

  if (!value.trim()) {
    notify(
      'Your clipboard is currently empty.',
      'EMPTY',
      'Paste unavailable'
    );
    return;
  }

  setPasted(value);
};
```

### 5.4. Xóa nội dung

```javascript
const clearText = () => {
  Keyboard.dismiss();
  setText('');
  setPasted('');

  notify(
    'Editor and clipboard preview have been cleared.',
    'CLEARED',
    'Workspace cleared'
  );
};
```

### 5.5. Đếm số ký tự

```jsx
<Text>{text.length}</Text>
```

## 6. Cấu trúc thư mục

```text
Bai03/
│
└── Bt02/
    ├── App.js
    ├── README.md
    │
    └── images/
        ├── giao-dien-chinh.png
        ├── nhap-van-ban.png
        ├── sao-chep.png
        ├── dan-van-ban.png
        ├── kiem-tra-trong.png
        └── xoa-van-ban.png
```

## 7. Link ứng dụng

- **Tên bài nộp:** ClipboardApp
- **Nền tảng:** Expo Snack
- **Link ứng dụng:** https://snack.expo.dev/@dai2121/clipboardapp

## 8. Kết luận

Thông qua bài thực hành, vận dụng thành công API Clipboard trong React Native để xây dựng ứng dụng xử lý văn bản.

Ứng dụng thực hiện được các chức năng nhập nội dung, sao chép, dán, xóa văn bản, đếm số ký tự và kiểm tra dữ liệu đầu vào.
