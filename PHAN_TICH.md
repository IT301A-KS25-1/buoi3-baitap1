# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách | Không cần nhập thêm | Hiển thị danh sách đơn, số thứ tự và tổng tiền thu hộ | Danh sách rỗng thì tổng là 0 đơn, thu hộ 0đ |
| 2. Thêm đơn | Mã đơn (str), người nhận (str), quận (str), tiền thu hộ (str, chuyển thành int) | `Đã thêm đơn GH1006. Hiện có 6 đơn.` | Mã trống, mã trùng, người nhận trống, quận trống hoặc tiền không phải số nguyên không âm: in `Lỗi: <thông báo>` và giữ nguyên danh sách |
| 3. Tra cứu | Mã đơn (str) | Nếu tìm thấy: in thông tin đơn và số lần so sánh mã | Nếu không tìm thấy: `Không tìm thấy đơn GH9999 (đã so sánh 5 mã).` |
| 4. Đếm theo quận | Tên quận (str) | `Quận Cầu Giấy có 2 đơn.` | Không phân biệt chữ hoa, chữ thường; nếu không có đơn thì kết quả là 0 |
| Menu | Lựa chọn (str) | Chọn chức năng từ 1 đến 5 | Nhập `abc`, `7`, `2.5` hoặc Enter: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và yêu cầu nhập lại |

## 2. Luồng chương trình

1. Khởi tạo danh sách đơn hàng bằng hàm `make_orders()`.
2. Hiển thị menu gồm 5 chức năng.
3. Nhập lựa chọn từ bàn phím.
4. Kiểm tra lựa chọn:
   - Nếu chọn 1: Duyệt danh sách, hiển thị từng đơn và tính tổng tiền thu hộ.
   - Nếu chọn 2: Nhập thông tin đơn mới, kiểm tra dữ liệu hợp lệ và mã trùng. Nếu hợp lệ thì thêm vào cuối danh sách, nếu sai thì báo lỗi.
   - Nếu chọn 3: Nhập mã đơn, chuẩn hóa mã thành chữ in hoa và tìm kiếm từ đầu danh sách. Dừng khi tìm thấy, đồng thời đếm số lần so sánh.
   - Nếu chọn 4: Nhập tên quận, duyệt danh sách và đếm số đơn thuộc quận đó, không phân biệt chữ hoa và chữ thường.
   - Nếu chọn 5: In `Đã lưu ca làm việc. Tạm biệt!` và kết thúc chương trình.
   - Nếu lựa chọn không hợp lệ: In thông báo lỗi và hiển thị lại menu.
5. Lặp lại bước 2 đến bước 4 cho đến khi người dùng chọn 5.

## 3. Số lần so sánh của tra cứu

Sử dụng thuật toán tìm kiếm tuyến tính (Linear Search), duyệt từng đơn từ đầu danh sách và dừng ngay khi tìm thấy mã cần tìm.

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---:|---:|
| Mã ở đầu | 1 lần | 1 lần |
| Mã ở cuối | 5 lần | n lần |
| Mã không có | 5 lần | n lần |

- Trường hợp tốt nhất: Mã nằm ở đầu danh sách, chỉ cần 1 lần so sánh, độ phức tạp O(1).
- Trường hợp xấu nhất: Mã nằm ở cuối hoặc không tồn tại, phải so sánh với toàn bộ n đơn, độ phức tạp O(n).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách và tính tổng tiền | O(n) | Phải duyệt qua toàn bộ n đơn để hiển thị và cộng tiền thu hộ. |
| 2. Thêm đơn mới | O(n) | Phải kiểm tra mã đơn đã tồn tại hay chưa bằng cách duyệt danh sách trước khi thêm. |
| 3. Tra cứu đơn | O(n) | Sử dụng tìm kiếm tuyến tính, trường hợp xấu nhất phải kiểm tra toàn bộ n đơn. |
| 4. Đếm đơn theo quận | O(n) | Phải duyệt toàn bộ n đơn để đếm số đơn thuộc quận cần tìm. |

Trong đó, n là số lượng đơn hàng trong danh sách.