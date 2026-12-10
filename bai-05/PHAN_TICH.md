# Phân tích và thiết kế: thông báo Tiki

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả | Lỗi |
|---|---|---|---|
| Xem mới nhất | k nguyên dương | Tối đa k thông báo, rỗng thì không in mục nào | Số thông báo phải là số nguyên dương |
| Thêm | Chuỗi 1 đến 60 ký tự sau khi bỏ khoảng trắng hai đầu | Đã thêm và số thông báo | Thông báo phải có từ 1 đến 60 ký tự |
| Xem thứ i | Số nguyên từ 1 đến size | Nội dung thứ i | Thứ tự phải từ 1 đến size hiện tại |
| Đo | 1 hoặc 2 | Bảng thời gian | Lựa chọn không hợp lệ |
| Thoát | 5 | Lời cảm ơn | Menu sai báo nhập số từ 1 đến 5 |

## 2. Luồng chương trình

- Tạo bảng mẫu gồm 5 thông báo
- In menu, nhập lựa chọn và gọi hàm tương ứng
- Nếu dữ liệu sai thì báo lỗi và quay lại menu
- Chọn 5 thì kết thúc

## 3. Big-O

| Thao tác | list | Danh sách liên kết | Lý do |
|---|---|---|---|
| Thêm vào đầu | O(n) | O(1) | List phải dời phần tử, liên kết chỉ đổi head |
| Đọc vị trí i | O(1) | O(i), xấu nhất O(n) | List truy cập trực tiếp, liên kết duyệt từ head |

## 4. Số đo thực tế

Python 3.13.5, Linux x86_64, trung bình 3 lượt đo trên môi trường thử nghiệm

| Phép đo | n | list (ms) | Danh sách liên kết (ms) | Tăng list | Tăng liên kết |
|---|---:|---:|---:|---:|---:|
| Thêm đầu | 10000 | 10.4596 | 2.9818 | - | - |
| Thêm đầu | 20000 | 37.8517 | 4.1807 | 3.62 lần | 1.40 lần |
| Thêm đầu | 40000 | 149.1788 | 8.9356 | 3.94 lần | 2.14 lần |
| Đọc 200 vị trí | 2000 | 0.0033 | 2.8651 | - | - |
| Đọc 200 vị trí | 4000 | 0.0100 | 5.8638 | 3.07 lần | 2.05 lần |
| Đọc 200 vị trí | 8000 | 0.0028 | 12.0830 | 0.28 lần | 2.06 lần |

Thêm n phần tử bằng list có tổng thời gian O(n²), liên kết O(n), dự kiến tăng khoảng 4 và 2 lần khi n gấp đôi

Đọc 200 vị trí bằng list có thời gian O(1) theo n, liên kết O(n), dự kiến tăng khoảng 2 lần với liên kết, số đo nhỏ có thể dao động

## 5. Kết luận

- Dùng danh sách liên kết cho bảng thường xuyên thêm thông báo mới ở đầu
- Dùng list cho màn hình thường xuyên đọc theo vị trí
- Khi đo đọc vị trí cần tạo dữ liệu trước khi tính giờ
