# BÀI 3 – XỬ LÝ ĐƠN HÀNG THEO MỨC ƯU TIÊN

## 1. Mục tiêu
Xây dựng chương trình quản lý và xử lý đơn hàng theo mức độ ưu tiên.

## 2. Cấu trúc dữ liệu sử dụng
- Priority Queue (Heap): lưu trữ các đơn hàng đang chờ xử lý.
- Unordered Set: kiểm tra mã đơn hàng đã được sử dụng hay chưa.

## 3. Nguyên tắc xử lý
- Đơn hàng có mức ưu tiên cao hơn sẽ được xử lý trước.
- Nếu hai đơn hàng có cùng mức ưu tiên, đơn đến trước sẽ được xử lý trước.

## 4. Các chức năng
- ORDER: Thêm đơn hàng mới.
- NEXT: Lấy đơn hàng có mức ưu tiên cao nhất ra xử lý.
- PEEK: Xem đơn hàng có mức ưu tiên cao nhất.
- SIZE: Đếm số đơn hàng đang chờ xử lý.

## 5. Cách chạy chương trình
Biên dịch và chạy file solution.cpp.
Nhập dữ liệu từ bàn phím và xem kết quả trên màn hình.

## 6. Kiểm thử
Các dữ liệu kiểm thử được lưu trong thư mục tests:
- input1.txt: Dữ liệu đầu vào.
- output1.txt: Kết quả đầu ra mong đợi.

## 7. Kết luận
Chương trình sử dụng Priority Queue để quản lý và xử lý đơn hàng theo mức độ ưu tiên.