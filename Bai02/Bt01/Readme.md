# MyApp_V2 – Thiết kế giao diện ứng dụng React Native

## 1. Link ứng dụng Expo

- Tên ứng dụng: MyApp_V2
- Link Expo: [Dán link Expo tại đây]

## 2. Giới thiệu

Ứng dụng MyApp_V2 được xây dựng bằng React Native và Expo, với chủ đề khám phá các di sản văn hóa và thiên nhiên thế giới.

Ứng dụng sử dụng giao diện tối hiện đại, bố cục rõ ràng và có các chức năng tìm kiếm, lọc danh mục, xem chi tiết, thêm mới và lưu di sản.

## 3. Các component và code giao diện

### 3.1. Component Header

**Chức năng:** Hiển thị tên ứng dụng, tổng số di sản và thanh tìm kiếm.

**Code:**

```jsx
const Header = ({ searchQuery, onChangeSearch, totalCount }) => (
  <View style={styles.header}>
    <View style={styles.container}>
      <View style={styles.headerTop}>
        <View style={styles.headerTextGroup}>
          <Text style={styles.headerTitle}>
            Di Sản Văn Hóa Thế Giới
          </Text>
        </View>
        <View style={styles.countChip}>
          <Text style={styles.countText}>
            {totalCount} di sản
          </Text>
        </View>
      </View>

      <TextInput
        style={styles.searchInput}
        placeholder="Tìm tên di sản hoặc quốc gia..."
        value={searchQuery}
        onChangeText={onChangeSearch}
      />
    </View>
  </View>
);
```

**Hình ảnh giao diện:**

![Header](images/header.png)

### 3.2. Component CategoryBar

**Chức năng:** Hiển thị danh mục và cho phép người dùng lựa chọn để lọc di sản.

**Code:**

```jsx
const CategoryBar = ({ selectedCategory, onSelectCategory }) => (
  <View style={styles.categoryWrap}>
    <View style={styles.container}>
      <ScrollView horizontal showsHorizontalScrollIndicator={false}>
        {CATEGORIES.map((cat) => {
          const active = cat === selectedCategory;
          return (
            <TouchableOpacity
              key={cat}
              style={[
                styles.categoryChip,
                active && styles.categoryChipActive
              ]}
              onPress={() => onSelectCategory(cat)}
            >
              <Text style={[
                styles.categoryText,
                active && styles.categoryTextActive
              ]}>
                {cat}
              </Text>
            </TouchableOpacity>
          );
        })}
      </ScrollView>
    </View>
  </View>
);
```

**Hình ảnh giao diện:**

![CategoryBar](images/category.png)

### 3.3. Component HeritageCard

**Chức năng:** Hiển thị thông tin di sản gồm hình ảnh, tên, quốc gia, năm công nhận và mô tả.

**Code:**

```jsx
<TouchableOpacity
  style={[styles.glassCard, isWide && styles.cardGridItem]}
  onPress={() => onOpen(item)}
  activeOpacity={0.88}
>
  <View style={styles.imageFrame}>
    <Image
      source={{ uri: imgUri }}
      style={styles.cardImage}
      resizeMode="cover"
    />
  </View>

  <View style={styles.cardBody}>
    <Text style={styles.cardMeta}>
      {item.category} · UNESCO {item.year || 'N/A'}
    </Text>
    <Text style={styles.cardTitle}>
      {item.name}
    </Text>
    <Text style={styles.cardCountry}>
      Quốc gia: {item.country}
    </Text>
  </View>
</TouchableOpacity>
```

**Hình ảnh giao diện:**

![HeritageCard](images/heritage-card.png)

### 3.4. Component AddHeritageScreen

**Chức năng:** Cung cấp biểu mẫu nhập thông tin và thêm di sản mới.

**Code:**

```jsx
<Text style={styles.sectionTitle}>Thêm di sản mới</Text>

<Text style={styles.label}>Tên di sản *</Text>
<TextInput
  style={styles.glassInput}
  placeholder="VD: Phố cổ Hội An..."
  value={name}
  onChangeText={setName}
/>

<Text style={styles.label}>Quốc gia *</Text>
<TextInput
  style={styles.glassInput}
  placeholder="VD: Việt Nam..."
  value={country}
  onChangeText={setCountry}
/>

<TouchableOpacity
  style={styles.primaryMistBtn}
  onPress={handleSubmit}
>
  <Text style={styles.primaryMistBtnText}>
    Lưu di sản
  </Text>
</TouchableOpacity>
```

**Hình ảnh giao diện:**

![AddHeritage](images/add.png)

### 3.5. Component SavedScreen

**Chức năng:** Hiển thị danh sách di sản mà người dùng đã lưu.

**Code:**

```jsx
const SavedScreen = ({
  items,
  savedIds,
  isWide,
  onOpenDetail,
  onRemoveFromSaved,
}) => {
  const savedItems = items.filter(
    (item) => savedIds.includes(item.id)
  );

  return (
    <ScrollView>
      <View style={styles.container}>
        <Text style={styles.sectionTitle}>
          Di sản đã lưu ({savedItems.length})
        </Text>
        {savedItems.map((item) => (
          <HeritageCard
            key={item.id}
            item={item}
            isSaved={true}
            showRemoveSavedBtn={true}
            onOpen={onOpenDetail}
            onRemoveFromSaved={onRemoveFromSaved}
          />
        ))}
      </View>
    </ScrollView>
  );
};
```

**Hình ảnh giao diện:**

![SavedScreen](images/saved.png)

### 3.6. Component DetailModal

**Chức năng:** Hiển thị thông tin chi tiết của di sản khi người dùng lựa chọn.

**Code:**

```jsx
<Modal
  visible={!!item}
  animationType="fade"
  onRequestClose={onClose}
>
  <SafeAreaView style={styles.modalScreen}>
    <ScrollView contentContainerStyle={styles.scrollContent}>
      <View style={styles.detailGlass}>
        <Image
          source={{ uri: imgUri }}
          style={styles.modalImage}
          resizeMode="cover"
        />
        <Text style={styles.detailName}>
          {item.name}
        </Text>
        <Text style={styles.cardCountry}>
          Quốc gia: {item.country}
        </Text>
        <Text style={styles.detailDesc}>
          {item.description}
        </Text>
      </View>
    </ScrollView>
  </SafeAreaView>
</Modal>
```

**Hình ảnh giao diện:**

![DetailModal](images/detail.png)

### 3.7. Component BottomNav

**Chức năng:** Thanh điều hướng giữa ba màn hình Khám phá, Thêm mới và Đã lưu.

**Code:**

```jsx
const BottomNav = ({ activeTab, onChangeTab, savedCount }) => (
  <View style={styles.bottomNav}>
    <View style={styles.navInner}>
      <TouchableOpacity
        style={[
          styles.navItem,
          activeTab === 'explore' && styles.navItemActive
        ]}
        onPress={() => onChangeTab('explore')}
      >
        <Text style={styles.navText}>Khám phá</Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.navItem}
        onPress={() => onChangeTab('add')}
      >
        <Text style={styles.navText}>Thêm mới</Text>
      </TouchableOpacity>

      <TouchableOpacity
        style={styles.navItem}
        onPress={() => onChangeTab('saved')}
      >
        <Text style={styles.navText}>
          Đã lưu ({savedCount})
        </Text>
      </TouchableOpacity>
    </View>
  </View>
);
```

**Hình ảnh giao diện:**

![BottomNav](images/bottom-nav.png)

## 4. Công nghệ sử dụng

- React Native
- Expo
- JavaScript
- React Hooks: useState, useMemo, useEffect
- StyleSheet

## 5. Kết quả

Ứng dụng hoàn thiện với các giao diện và chức năng chính:

- Khám phá danh sách di sản.
- Tìm kiếm và lọc theo danh mục.
- Xem thông tin chi tiết.
- Thêm di sản mới.
- Lưu và xóa di sản yêu thích.
- Giao diện thích ứng với kích thước màn hình.

