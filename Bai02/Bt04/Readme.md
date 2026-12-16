# Bt04 – Xây dựng ứng dụng nhiều màn hình (MultiScreenApp)

- **Sinh viên:** Cao Bảo Đại
- **Bài:** Bài 2 – Xây dựng giao diện ứng dụng với React Native (Bài tập 4)
- **Tên bài nộp trên Expo:** MultiScreenApp
- **Chủ đề ứng dụng:** Thư viện sách dành cho sinh viên

---

## 1. Link ứng dụng trên Expo

🔗 **Link:** https://snack.expo.dev/@dai2121/b2be45

Ứng dụng được viết và chạy trên **Expo Snack** (SDK 54), thư viện sử dụng:
```json
{
  "dependencies": {
    "@expo/vector-icons": "*",
    "@react-navigation/native": "*",
    "@react-navigation/native-stack": "*",
    "@react-navigation/bottom-tabs": "*",
    "react-native-safe-area-context": "*"
  }
}
```

**[CHÈN ẢNH 1: trang Snack đang chạy ứng dụng, thấy rõ thanh địa chỉ snack.expo.dev/@dai2121/b2be45]**

<!-- ![Expo Snack](images/01-expo-snack.png) -->

---

## 2. Mô tả ứng dụng

| Màn hình | Chức năng |
|---|---|
| **HomeScreen** | Banner chào mừng, thống kê, danh mục, sách nổi bật |
| **ListScreen** | Danh sách sách bằng `FlatList`, có tìm kiếm và lọc theo chủ đề |
| **DetailScreen** | Chi tiết sách đã chọn, có nút **Quay lại** |

- **Stack Navigation:** ListScreen → DetailScreen.
- **Tab Navigation (bổ sung):** Trang chủ – Danh sách – Cá nhân.

---

## 3. Code và hình ảnh giao diện

### 3.1. HomeScreen
```jsx
const goList = (cat = 'Tất cả') =>
  navigation.navigate('List', { screen: 'ListScreen', params: { cat } });
const openDetail = (item) =>
  navigation.navigate('List', { screen: 'DetailScreen', params: { item } });
...
<Pressable onPress={() => goList()} style={styles.bannerBtn}>
  <Text style={styles.bannerBtnText}>Tìm sách trong thư viện</Text>
</Pressable>
```
Giao diện: banner xanh bo góc, 3 ô thống kê, lưới danh mục, dải "Sách nổi bật".

**[CHÈN ẢNH 2: màn hình Trang chủ]**

<!-- ![HomeScreen](images/02-home.png) -->

### 3.2. ListScreen
```jsx
const data = BOOKS.filter(
  (b) => (cat === 'Tất cả' || b.cat === cat) && b.title.toLowerCase().includes(query.toLowerCase())
);

<FlatList
  numColumns={cols}
  data={data}
  keyExtractor={(i) => i.id}
  renderItem={({ item }) => (
    <Pressable onPress={() => navigation.navigate('DetailScreen', { item })}>
      {/* ảnh bìa, tiêu đề, tác giả, đánh giá, chủ đề */}
    </Pressable>
  )}
/>
```
Giao diện: ô tìm kiếm, nút lọc chủ đề, thẻ sách có ảnh bìa và đánh giá; bấm vào một sách để xem chi tiết.

**[CHÈN ẢNH 3: màn hình Danh sách]**

<!-- ![ListScreen](images/03-list.png) -->

### 3.3. DetailScreen (có nút quay lại)
```jsx
const { item } = route.params;

<Btn icon="heart-outline" label="Lưu vào yêu thích" onPress={() => toggle(item.id)} />
<Btn variant="outline" icon="arrow-back" label="Quay lại" onPress={() => navigation.goBack()} />
```
Giao diện: ảnh bìa lớn, 3 ô thông tin (đánh giá, số trang, chủ đề), phần giới thiệu, nút **Quay lại**.

**[CHÈN ẢNH 4: màn hình Chi tiết, thấy rõ nút Quay lại]**

<!-- ![DetailScreen](images/04-detail.png) -->

---

## 4. Navigation

### 4.1. Stack Navigation (Danh sách → Chi tiết)
```jsx
function ListStack() {
  return (
    <Stack.Navigator screenOptions={headerStyle}>
      <Stack.Screen name="ListScreen" component={ListScreen} options={{ title: 'Thư viện sách' }} />
      <Stack.Screen name="DetailScreen" component={DetailScreen} options={{ title: 'Chi tiết sách' }} />
    </Stack.Navigator>
  );
}
```
Từ danh sách bấm vào một sách để sang màn hình chi tiết, bấm **Quay lại** (hoặc mũi tên ở header) để trở về (xem ảnh 4).

### 4.2. Tab Navigation (Trang chủ – Danh sách – Cá nhân)
```jsx
<Tab.Navigator>
  <Tab.Screen name="Home" component={HomeScreen} options={{ title: 'Trang chủ' }} />
  <Tab.Screen name="List" component={ListStack} options={{ title: 'Danh sách', headerShown: false }} />
  <Tab.Screen name="Profile" component={ProfileScreen} options={{ title: 'Cá nhân' }} />
</Tab.Navigator>
```

**[CHÈN ẢNH 5: thanh Tab ở đáy màn hình, thấy rõ 3 mục Trang chủ – Danh sách – Cá nhân]**

<!-- ![Tab Navigation](images/05-tab.png) -->

---

## 5. Link GitHub
`React-Native / Bai02 / Bt04` → https://github.com/TAI_KHOAN/React-Native/tree/main/Bai02/Bt04
