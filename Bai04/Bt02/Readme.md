# Bài 2: My Notebook (NotebookApp)

### Link Expo Snack: https://snack.expo.dev/@dai2121/notebook_app

### Ứng dụng sổ tay cá nhân viết bằng React Native (Expo). Mỗi ghi chú có mã, tiêu đề, nội dung, danh mục và ngày cập nhật. Dữ liệu được lưu vào `notes.json` bằng `expo-file-system` (riêng bản web dùng `localStorage`).

# Cấu trúc dự án
```
App.js                  màn hình chính
components/NoteItem.js  một ghi chú trong danh sách
components/NoteModal.js form thêm, sửa
storage.js              đọc, ghi, kiểm tra dữ liệu
samples.js              10 ghi chú mẫu
theme.js                màu sắc, phông chữ
```

# 1. Danh sách ghi chú (App.js, NoteItem.js)
```js
<FlatList data={shown} keyExtractor={(n) => n.id}
  renderItem={({ item }) => <NoteItem note={item} ... />} />
```

![Danh sách 10 ghi chú](images/1-danh-sach.png)


# 2. Tìm kiếm và đếm theo danh mục (App.js)
```js
const shown = notes.filter((n) =>
  (filter === 'Tất cả' || n.category === filter) &&
  `${n.title} ${n.content}`.toLowerCase().includes(keyword));
```


![Tìm kiếm](images/2-tim-kiem.png)



![Lọc theo danh mục](images/3-danh-muc.png)


# 3. Thêm và sửa (NoteModal.js)
```js
const submit = () =>
  form.title?.trim() ? onSave(form) : setError('Hãy nhập tiêu đề');
```


![Thêm ghi chú](images/4-them.png)



![Sửa ghi chú](images/5-sua.png)


# 4. Xóa (NoteItem.js, App.js)
```js
confirm(`Xóa ghi chú "${note.title}"?`, () =>
  commit(notes.filter((n) => n.id !== note.id), 'Đã xóa ghi chú'));
```


![Xác nhận xóa](images/6-xoa.png)


# 5. Đọc và kiểm tra dữ liệu (storage.js)
### Tệp không tồn tại thì trả về `null`, dữ liệu sai thì báo lỗi.
```js
if (text === null) return null;
if (!Array.isArray(data) || !data.every(isValid))
  throw new Error(name + ' có dữ liệu không hợp lệ');
```

# 6. Kiểm thử sao lưu và khôi phục
### Với ít nhất 10 ghi chú:

### Sao lưu


![Sao lưu](images/7-sao-luu.png)


### Xóa toàn bộ dữ liệu


![Xóa dữ liệu](images/8-xoa-du-lieu.png)


### Khôi phục thành công


![Khôi phục](images/9-khoi-phuc.png)
