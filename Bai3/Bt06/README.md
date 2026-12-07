# Bài 06. Xây dựng ứng dụng ghi chú OfflineNoteApp

## 1. Thông tin bài tập

- **Tên ứng dụng:** OfflineNoteApp
- **Môn học:** React Native
- **Bài thực hành:** Bài 03 – Bt06

## 2. Link ứng dụng

- **Expo Snack:https://snack.expo.dev/@baidau/offlinenoteapp

## 3. Giới thiệu

OfflineNoteApp là ứng dụng ghi chú cá nhân, cho phép người dùng tạo, chỉnh sửa, xóa, tìm kiếm và phân loại ghi chú. Ứng dụng hỗ trợ lưu dữ liệu trên thiết bị, khôi phục nội dung đang soạn và sử dụng Clipboard.

## 4. Các chức năng chính

- Thêm ghi chú mới.
- Chỉnh sửa nội dung ghi chú.
- Xóa ghi chú và xác nhận trước khi xóa.
- Tìm kiếm ghi chú theo nội dung.
- Phân loại ghi chú: Học tập, Cá nhân, Công việc.
- Tự động lưu nội dung đang soạn khi ứng dụng chuyển xuống background.
- Khôi phục nội dung đang soạn khi mở lại ứng dụng.
- Sao chép và dán nội dung bằng Clipboard.
- Vuốt sang trái để xóa ghi chú.
- Vuốt sang phải để đánh dấu ghi chú quan trọng.
- Lưu dữ liệu bằng AsyncStorage để không bị mất khi đóng ứng dụng.

## 5. Các API sử dụng

| API | Chức năng |
|---|---|
| AsyncStorage | Lưu và khôi phục ghi chú |
| AppState | Theo dõi trạng thái ứng dụng |
| Clipboard | Sao chép và dán nội dung |
| Keyboard | Ẩn bàn phím khi thao tác |
| PanResponder | Xử lý thao tác vuốt |
| Alert | Hiển thị thông báo xác nhận |


## 6. Hình ảnh giao diện

### . Giao diện màn hình chính

<img width="306" height="638" alt="image" src="https://github.com/user-attachments/assets/6668b157-6453-429c-8fec-4a89d330274f" />


### . Giao diện thêm ghi chú
<img width="288" height="407" alt="image" src="https://github.com/user-attachments/assets/34459649-f405-4191-97c2-4d5a37e52210" />



###  Giao diện chỉnh sửa ghi chú

<img width="255" height="236" alt="image" src="https://github.com/user-attachments/assets/101e86ec-0811-44d4-bc95-529481f36daf" />


### Giao diện xóa 

<img width="311" height="362" alt="image" src="https://github.com/user-attachments/assets/75b8def0-5044-4bb1-a0a6-6782c1832105" />



###  Giao diện sao chép và dán

<img width="288" height="570" alt="image" src="https://github.com/user-attachments/assets/a5761e59-7230-4053-a9e8-61a58b46846f" />

<img width="282" height="544" alt="image" src="https://github.com/user-attachments/assets/661a76d2-7d72-4489-a281-fbc40f20ad38" />



