# GPSApp – Ứng dụng theo dõi hành trình GPS

## 1. Giới thiệu

GPSApp là ứng dụng được xây dựng bằng React Native và Expo, giúp người dùng xác định vị trí hiện tại, theo dõi hành trình di chuyển, tính tổng quãng đường và lưu lại lịch sử hành trình.

## 2. Chức năng chính

- Xin quyền truy cập vị trí thiết bị.
- Hiển thị vĩ độ, kinh độ, độ chính xác và thời gian ghi nhận.
- Cập nhật vị trí hiện tại.
- Bắt đầu và kết thúc hành trình.
- Theo dõi sự thay đổi vị trí khi ứng dụng hoạt động.
- Tính tổng quãng đường di chuyển.
- Lưu lịch sử hành trình bằng AsyncStorage.
- Sao chép thông tin hành trình vào Clipboard.
- Xóa hành trình đã lưu.
- Xử lý trường hợp người dùng từ chối quyền truy cập vị trí.
- Xử lý trạng thái ứng dụng bằng AppState.

## 3. Công nghệ sử dụng

- React Native
- Expo
- JavaScript
- expo-location
- @react-native-async-storage/async-storage
- expo-clipboard
- AppState

## 4. Cấu trúc thư mục

```text
GPSApp/
├── App.js
├── package.json
└── components/
    ├── HomeScreen.js
    ├── LocationCard.js
    ├── TrackingCard.js
    └── HistoryList.js
```

## 5. Hướng dẫn chạy ứng dụng

1. Mở dự án trên Expo Snack.
2. Kiểm tra các thư viện trong Dependencies.
3. Chạy ứng dụng.
4. Cấp quyền truy cập vị trí.
5. Nhấn Bắt đầu hành trình để theo dõi.
6. Nhấn Dừng hành trình để kết thúc và lưu lịch sử.
7. Sử dụng chức năng Sao chép hoặc Xóa trong phần lịch sử.
8. .link chạy ứng dụng
https://snack.expo.dev/@baidau/gpsapp
## 6. Giao diện ứng dụng

### Màn hình chính

<img width="325" height="610" alt="image" src="https://github.com/user-attachments/assets/d1ab77fc-d759-4fa3-b3d7-033839cfad8f" />


### Vị trí hiện tại

<img width="323" height="292" alt="image" src="https://github.com/user-attachments/assets/96a45089-7495-41fe-a02f-ab88b6d3d715" />


### Theo dõi hành trình

<img width="348" height="290" alt="image" src="https://github.com/user-attachments/assets/f05e9bf2-4e3a-4e30-8651-8f9cc1f8b5fd" />


### Lịch sử hành trình

<img width="305" height="306" alt="image" src="https://github.com/user-attachments/assets/40389b02-2197-430c-ae1b-3e27d8da96ac" />



