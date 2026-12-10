# Bài 2 – Thiết kế trang chủ ứng dụng học tập

## 1. Giới thiệu

Ứng dụng được xây dựng bằng React Native và Expo, có chức năng hiển thị thông tin sinh viên, thống kê học tập, danh sách môn học và lịch học. Giao diện sử dụng tông màu tối, bố cục đơn giản và thanh menu điều hướng giữa các chức năng.

## 2. Liên kết ứng dụng Expo

- Nền tảng: React Native – Expo
- Link ứng dụng Expo: https://snack.expo.dev/@dai2121/learningapp

## 3. Giao diện trang chủ

Trang chủ hiển thị lời chào, thông tin sinh viên, các thẻ thống kê và danh sách môn học đang tham gia.


## 4. Component Header

Component Header chịu trách nhiệm hiển thị lời chào và thông tin cơ bản của sinh viên như họ tên, mã số sinh viên, lớp và ngành học.

```jsx
function Header({ student }) {
    return (
        <View>
            <Text>Xin chào,</Text>
            <Text>{student.name}</Text>
            <Text>{student.studentId}</Text>
            <Text>{student.className}</Text>
            <Text>{student.major}</Text>
        </View>
    );
}
```

![Giao diện header](images/Home.png)

## 5. Component StatCard

Component StatCard dùng để hiển thị các thông tin thống kê học tập như số môn đang học, số bài tập đã hoàn thành và điểm trung bình.

```jsx
function StatCard({ label, value, accent }) {
    return (
        <View>
            <Text>{label}</Text>
            <Text>{value}</Text>
        </View>
    );
}
```

## 6. Component CourseCard

Component CourseCard hiển thị thông tin chi tiết của từng môn học gồm mã môn, tên môn, giảng viên, lịch học, trạng thái và tiến độ hoàn thành. Người dùng có thể nhấn vào từng môn học để chọn môn.

```jsx
function CourseCard({ course, isSelected, onSelectCourse }) {
    return (
        <TouchableOpacity
            onPress={() => onSelectCourse(course)}
        >
            <Text>{course.code}</Text>
            <Text>{course.title}</Text>
            <Text>{course.lecturer}</Text>
            <Text>{course.schedule}</Text>
            <Text>{course.progress}%</Text>
        </TouchableOpacity>
    );
}
```


## 7. Component BottomMenu

Component BottomMenu tạo thanh điều hướng phía dưới ứng dụng, gồm bốn mục Trang chủ, Môn học, Lịch học và Cá nhân. Người dùng có thể chuyển đổi giữa các giao diện bằng cách nhấn vào từng mục.

```jsx
function BottomMenu({ activeTab, onChangeTab }) {
    const menuItems = [
        'Trang chủ',
        'Môn học',
        'Lịch học',
        'Cá nhân'
    ];

    return (
        <View>
            {menuItems.map((item) => (
                <TouchableOpacity
                    key={item}
                    onPress={() => onChangeTab(item)}
                >
                    <Text>{item}</Text>
                </TouchableOpacity>
            ))}
        </View>
    );
}
```

![Giao diện danh mục](images/danhmuc.png)

## 8. Các giao diện chức năng

### 8.1. Giao diện Môn học

Hiển thị danh sách các môn học cùng thông tin giảng viên, lịch học và tiến độ hoàn thành.

![Thông tin môn học](images/Thongtinmon.png)

### 8.2. Giao diện Lịch học

Hiển thị thông tin lịch học của các môn, giúp sinh viên theo dõi thời gian học tập.

![Thông tin lịch học](images/thongtinlichhoc.png)

### 8.3. Giao diện Cá nhân

Hiển thị thông tin cá nhân của sinh viên như họ tên, mã số sinh viên, lớp và ngành học.

![Thông tin cá nhân](images/thongtincanhan.png)
