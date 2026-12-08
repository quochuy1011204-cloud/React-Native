# SETTINGS APP – ỨNG DỤNG CÀI ĐẶT CÁ NHÂN

## 1. Giới thiệu

SettingsApp là ứng dụng cài đặt cá nhân được xây dựng bằng React Native và Expo. Ứng dụng cho phép người dùng quản lý thông tin cá nhân và tùy chỉnh giao diện theo sở thích.

## 2. Chức năng chính

- Quản lý họ tên và email cá nhân.
- Thay đổi ngôn ngữ Tiếng Việt và English.
- Tùy chỉnh kích thước chữ: Nhỏ, Vừa, Lớn.
- Bật/tắt giao diện sáng và tối.
- Bật/tắt thông báo.
- Lưu cấu hình bằng AsyncStorage.
- Tự động khôi phục cấu hình khi mở lại ứng dụng.
- Khôi phục toàn bộ cài đặt mặc định.
- Hiển thị hộp thoại xác nhận trước khi khôi phục.

## 3. Công nghệ sử dụng

- React Native
- Expo
- JavaScript
- AsyncStorage
- React Hooks: useState, useEffect
- Expo Vector Icons
## 4 . link chạy ứng dụng
https://snack.expo.dev/@baidau/settingsapp

## 5. Cấu trúc thư mục

```text
SettingsApp/
│
├── App.js
├── package.json
├── README.md
│
└── components/
    ├── ProfileSection.js
    ├── SettingItem.js
    ├── ThemeSelector.js
    └── ResetModal.js
```


## 6. Hình ảnh giao diện

### Giao diện chính
<img width="308" height="639" alt="image" src="https://github.com/user-attachments/assets/7549aa77-f9b7-48a0-bdf4-4e7d636e99d8" />



### Giao diện tối

<img width="316" height="621" alt="image" src="https://github.com/user-attachments/assets/e3724baf-57b7-4572-9d2b-98a82adc39c8" />

### Giao diện tiếng Anh

<img width="292" height="643" alt="image" src="https://github.com/user-attachments/assets/257f7946-4ec8-465d-be0c-7f5aa1d151bb" />


### Hộp thoại khôi phục mặc định

<img width="285" height="286" alt="image" src="https://github.com/user-attachments/assets/25de0648-027e-443c-8c29-1eeda3e65d42" />



