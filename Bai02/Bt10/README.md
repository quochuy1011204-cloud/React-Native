# BÀI TẬP 10: ỨNG DỤNG MUA SẮM SWEET BAKERY

## 1. Giới thiệu

- **Tên ứng dụng:** Sweet Bakery
- **Nền tảng:** React Native – Expo
- **Quản lý trạng thái:** Redux Toolkit

Sweet Bakery là ứng dụng mua sắm bánh ngọt trên điện thoại. Ứng dụng cho phép người dùng xem danh sách bánh, xem chi tiết sản phẩm, thêm bánh vào giỏ hàng và thực hiện đặt hàng.

## 2. Công nghệ sử dụng

- React Native
- Expo Snack
- JavaScript
- Redux Toolkit
- React Redux

## 3. Các chức năng chính

- Hiển thị danh sách sản phẩm bánh.
- Xem thông tin chi tiết sản phẩm.
- Thêm sản phẩm vào giỏ hàng.
- Tăng, giảm số lượng sản phẩm.
- Xóa sản phẩm khỏi giỏ hàng.
- Tự động tính tổng tiền.
- Hiển thị số lượng sản phẩm trên biểu tượng giỏ hàng.
- Đặt hàng và hiển thị thông báo thành công.
- Xem lịch sử các đơn hàng đã đặt.

## 4. Các component đã xây dựng

| Component | Chức năng |
|---|---|
| ProductCard | Hiển thị thẻ sản phẩm |
| ProductDetail | Hiển thị chi tiết bánh |
| CartItem | Hiển thị sản phẩm trong giỏ |
| CartBadge | Hiển thị số lượng sản phẩm |
| CartSummary | Tính và hiển thị tổng tiền |

## 5. Quản lý dữ liệu bằng Redux

Sử dụng Redux Toolkit để quản lý trạng thái giỏ hàng và lịch sử đơn hàng.

Các chức năng xử lý:
- addToCart: Thêm sản phẩm.
- increaseQuantity: Tăng số lượng.
- decreaseQuantity: Giảm số lượng.
- removeFromCart: Xóa sản phẩm.
- placeOrder: Lưu đơn hàng.
- clearCart: Xóa giỏ hàng.



## 6. Hình ảnh giao diện ứng dụng

### Ảnh 1: Trang chủ

<img width="283" height="632" alt="image" src="https://github.com/user-attachments/assets/b7bc0d6a-0cb1-4ecf-ab94-fe02dcae6a87" />
<img width="302" height="554" alt="image" src="https://github.com/user-attachments/assets/231775a0-760b-40fd-a8eb-01d2dd2be948" />



### Ảnh 2: Chi tiết sản phẩm

<img width="299" height="487" alt="image" src="https://github.com/user-attachments/assets/c1bd03a7-b7c0-490a-8a4d-a5886a59f311" />


### Ảnh 3: Giỏ hàng

<img width="361" height="689" alt="image" src="https://github.com/user-attachments/assets/4b98b733-e028-4fe9-826c-56d74f8baf29" />


### Ảnh 4: Đặt hàng thành công

<img width="278" height="574" alt="image" src="https://github.com/user-attachments/assets/269675b6-815e-4077-81a1-47064b777650" />


### Ảnh 5: Lịch sử đơn hàng

<img width="309" height="317" alt="image" src="https://github.com/user-attachments/assets/db66635b-490c-4b2a-9c39-cd2a79f3b820" />


## 7. Link chạy ứng dụng

https://snack.expo.dev/@baidau/shoppingapp?platform=web

## 8. Kết quả đạt được

Hoàn thành ứng dụng Sweet Bakery bằng React Native. Vận dụng được cách xây dựng component, quản lý trạng thái bằng Redux Toolkit, xử lý giỏ hàng, tính tổng tiền và thực hiện quy trình đặt hàng.

Ứng dụng có giao diện thân thiện, dễ sử dụng và đáp ứng các chức năng chính của bài thực hành.
