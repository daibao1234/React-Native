# Bài tập 2: My Notebook (NotebookApp)

### Link Expo Snack: DÁN_LINK_VÀO_ĐÂY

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

<!-- CÁCH CHỤP 1-danh-sach.png: Mở app, bấm "Nạp mẫu". Chọn "Tất cả", chụp thấy tiêu đề, số lượng và vài ghi chú. -->
![Danh sách 10 ghi chú](images/1-danh-sach.png)


# 2. Tìm kiếm và đếm theo danh mục (App.js)
```js
const shown = notes.filter((n) =>
  (filter === 'Tất cả' || n.category === filter) &&
  `${n.title} ${n.content}`.toLowerCase().includes(keyword));
```

<!-- CÁCH CHỤP 2-tim-kiem.png: Gõ "Đà Lạt" vào ô "Tìm trong sổ", chụp kết quả. -->
![Tìm kiếm](images/2-tim-kiem.png)


<!-- CÁCH CHỤP 3-danh-muc.png: Xóa ô tìm, chọn "Học tập", chụp thấy số đếm và danh sách đã lọc. -->
![Lọc theo danh mục](images/3-danh-muc.png)


# 3. Thêm và sửa (NoteModal.js)
```js
const submit = () =>
  form.title?.trim() ? onSave(form) : setError('Hãy nhập tiêu đề');
```

<!-- CÁCH CHỤP 4-them.png: Chọn "Tất cả", bấm nút +, nhập tiêu đề, nội dung, chọn danh mục. Chụp trước khi bấm "Lưu ghi chú". -->
![Thêm ghi chú](images/4-them.png)


<!-- CÁCH CHỤP 5-sua.png: Lưu ghi chú vừa nhập, bấm "Sửa" ở ghi chú đó, đổi tiêu đề. Chụp form, rồi lưu. -->
![Sửa ghi chú](images/5-sua.png)


# 4. Xóa (NoteItem.js, App.js)
```js
confirm(`Xóa ghi chú "${note.title}"?`, () =>
  commit(notes.filter((n) => n.id !== note.id), 'Đã xóa ghi chú'));
```

<!-- CÁCH CHỤP 6-xoa.png: Bấm "Xóa" ở ghi chú vừa sửa, chụp hộp xác nhận, rồi đồng ý. -->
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

<!-- CÁCH CHỤP 7-sao-luu.png: Bấm "Sao lưu", chụp thấy dòng "Đã sao lưu ... ghi chú". -->
![Sao lưu](images/7-sao-luu.png)


### Xóa toàn bộ dữ liệu

<!-- CÁCH CHỤP 8-xoa-du-lieu.png: Bấm "Xóa dữ liệu", đồng ý. Chụp sổ trống. -->
![Xóa dữ liệu](images/8-xoa-du-lieu.png)


### Khôi phục thành công

<!-- CÁCH CHỤP 9-khoi-phuc.png: Bấm "Khôi phục", đồng ý. Chụp dòng "Khôi phục thành công" và danh sách. -->
![Khôi phục](images/9-khoi-phuc.png)
