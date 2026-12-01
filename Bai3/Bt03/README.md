Bài tập 3. Ứng dụng nhận diện kích thước màn hình

## 1. Giới thiệu
ScreenApp là ứng dụng React Native nhận diện kích thước màn hình và tự động thay đổi bố cục giao diện theo chiều rộng thiết bị.

## 2. Link ứng dụng Expo
https://snack.expo.dev/@baidau/-screenapp
## 3. Chức năng
- Hiển thị chiều rộng và chiều cao màn hình.
- Xác định chế độ màn hình ngang hoặc dọc.
- Hiển thị danh sách 6 sản phẩm.
- Màn hình hẹp hiển thị 1 cột.
- Màn hình rộng hiển thị 2 hoặc 3 cột.
- Tự động cập nhật giao diện khi kích thước cửa sổ thay đổi.
- Tách thẻ sản phẩm thành Component riêng.

## 4. Các Component sử dụng

### App.js
- Sử dụng `useWindowDimensions()` để lấy kích thước màn hình.
- Sử dụng `FlatList` để hiển thị danh sách sản phẩm.
- Tự động tính số cột dựa vào chiều rộng màn hình.
- Xác định chế độ ngang hoặc dọc.

### ProductCard.js
- Component hiển thị thẻ sản phẩm.
- Hiển thị hình ảnh, tên, giá và mô tả.
- Nhận dữ liệu sản phẩm thông qua Props.

## 5. Công nghệ sử dụng
- React Native
- JavaScript
- Expo Snack
- FlatList
- useWindowDimensions
- Component và Props

## 6. Hình ảnh minh chứng

### Giao diện màn hình dọc
<img width="333" height="689" alt="image" src="https://github.com/user-attachments/assets/fe2053a4-88be-47bb-a198-d4888d6bd6ee" />


### Giao diện màn hình rộng
<img width="549" height="628" alt="image" src="https://github.com/user-attachments/assets/b062e676-65e1-48ad-954d-250902de617f" />



## 7. Kết luận
Ứng dụng ScreenApp hoàn thành yêu cầu bài tập nhận diện kích thước màn hình, hiển thị thông số thiết bị và tự động điều chỉnh bố cục danh sách sản phẩm theo kích thước vùng hiển thị.
```
