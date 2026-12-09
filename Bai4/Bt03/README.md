Bài tập 3. Ứng dụng quản lý sinh viên (Student Manager)

## 1. Giới thiệu

StudentApp là ứng dụng quản lý lớp học và sinh viên được xây dựng bằng React Native và Expo. Ứng dụng hỗ trợ quản lý thông tin lớp học, sinh viên và thống kê kết quả học tập.

## 2. Công nghệ sử dụng

- React Native
- Expo
- JavaScript
- Expo SQLite
- LocalStorage (hỗ trợ chạy trên Web)
  ## 3.Link chạy ứng dụng
  https://snack.expo.dev/@baidau/studentapp?platform=web
  

## 4. Chức năng chính

### Quản lý lớp học
- Thêm lớp học mới.
- Chỉnh sửa tên lớp.
- Xóa lớp học.
- Hiển thị số lượng sinh viên của từng lớp.
- Thống kê điểm trung bình của lớp.

### Quản lý sinh viên
- Thêm sinh viên.
- Chỉnh sửa thông tin sinh viên.
- Xóa sinh viên có xác nhận.
- Quản lý mã sinh viên, họ tên, email, số điện thoại và điểm số.
- Kiểm tra dữ liệu nhập và mã sinh viên trùng lặp.

### Tìm kiếm và thống kê
- Tìm kiếm sinh viên theo mã hoặc họ tên.
- Lọc sinh viên theo lớp học.
- Sắp xếp theo tên hoặc điểm.
- Thống kê số lượng sinh viên và điểm trung bình.

### Lưu trữ dữ liệu
- Sử dụng SQLite để lưu dữ liệu trên thiết bị.
- Sử dụng LocalStorage khi chạy trên trình duyệt Web.
- Dữ liệu được lưu để sử dụng lại sau khi tải lại ứng dụng.

## 5. Cấu trúc thư mục

```text
StudentApp/
│
├── App.js
│
├── database/
│   └── database.js
│
└── components/
    ├── ClassForm.js
    ├── StudentForm.js
    ├── ClassCard.js
    ├── StudentCard.js
    ├── StatsCard.js
    ├── StudentSection.js
    └── ClassSection.js
```



## 6. Hình ảnh giao diện

### Giao diện chính

<img width="429" height="636" alt="image" src="https://github.com/user-attachments/assets/ad71f7b0-43b6-4cfd-8a1b-9d1928713881" />


### Giao diện quản lý lớp học

<img width="408" height="387" alt="image" src="https://github.com/user-attachments/assets/8db1d597-86e5-480c-915e-269536a72298" />


### Giao diện xác nhận xóa

<img width="377" height="269" alt="image" src="https://github.com/user-attachments/assets/b743e402-8f00-4336-b84a-3d7d5657aa12" />


## 7. Kết luận

StudentApp giúp quản lý lớp học và sinh viên một cách trực quan, thuận tiện. Ứng dụng áp dụng React Native, Expo và cơ sở dữ liệu SQLite, đồng thời hỗ trợ chạy trên nền tảng Web.

Ứng dụng đáp ứng các chức năng thêm, sửa, xóa, tìm kiếm, lọc, sắp xếp và thống kê dữ liệu sinh viên.
