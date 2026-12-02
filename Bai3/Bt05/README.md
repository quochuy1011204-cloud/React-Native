# BÀI 5: ỨNG DỤNG GIÁM SÁT TRẠNG THÁI THIẾT BỊ

## 1. Thông tin ứng dụng

- **Tên ứng dụng:** DeviceStateApp
- **Môn học:** Lập trình React Native
- **Bài thực hành:** Bài 5 – Sử dụng các API
- **Nền tảng:** React Native – Expo Snack

## 2. Giới thiệu

DeviceStateApp là ứng dụng theo dõi trạng thái hoạt động của thiết bị và tình trạng kết nối mạng theo thời gian thực.

Ứng dụng sử dụng AppState để theo dõi trạng thái hoạt động của ứng dụng và NetInfo để kiểm tra kết nối mạng.

## 3. Chức năng chính

- Hiển thị trạng thái hoạt động của ứng dụng.
- Theo dõi trạng thái kết nối mạng.
- Hiển thị loại kết nối như Wi-Fi, dữ liệu di động.
- Hiển thị màu xanh khi có kết nối và màu đỏ khi mất kết nối.
- Ghi nhận thời gian ứng dụng chuyển sang chạy nền.
- Ghi nhận thời gian ứng dụng quay lại hoạt động.
- Hiển thị tối đa 5 sự kiện gần nhất.
- Tự động cập nhật trạng thái khi có thay đổi.
- Hủy đăng ký các sự kiện khi component bị gỡ bỏ.

## 4. Công nghệ sử dụng

- React Native
- Expo SDK 56
- JavaScript
- React Hooks: useState, useEffect, useRef
- AppState API
- NetInfo API

## 5. Cấu trúc thư mục

```text
Bt05/
│
├── App.js
├── package.json
├── README.md
│
└── components/
    ├── DeviceMonitor.js
    ├── StatusCard.js
    ├── EventHistory.js
    └── InfoRow.js
```



## 6. Liên kết chạy ứng dụng

**Expo Snack:**

https://snack.expo.dev/@baidau/devicestateapp

## 7. Hình ảnh giao diện

### Giao diện chính

<img width="296" height="637" alt="image" src="https://github.com/user-attachments/assets/c1c956ce-a6bd-4258-b8ae-250d551fdb0f" />


### Trạng thái kết nối mạng

<img width="245" height="489" alt="image" src="https://github.com/user-attachments/assets/8a68037f-6b6d-4061-a6c9-4c9ca73853f4" />


## 8. Kết quả đạt được

Sau khi hoàn thành, ứng dụng có thể theo dõi trạng thái hoạt động, kiểm tra kết nối mạng và ghi nhận các sự kiện thay đổi của thiết bị.

Qua bài thực hành, em hiểu thêm cách sử dụng AppState API, NetInfo API và các React Hooks trong React Native.


