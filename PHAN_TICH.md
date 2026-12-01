# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn, 3 đơn/trang: `7 // 3 = 2`

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: `(n_orders + size - 1) // size`
- 6 đơn: (6 + 3 - 1) // 3 = 2
- 7 đơn: (7 + 3 - 1) // 3 = 3
- 0 đơn: (0 + 3 - 1) // 3 = 0

## 2. start của trang 1 và công thức đúng

- Với trang 1 (size = 3), mã cũ tính start = 1 * 3 = 3.
- Đơn mới nhất nằm ở chỉ số 0 trong newest_first.
- Công thức đúng: start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Vì không kiểm tra page, khi page = 0 thì start = 0 * 3 = 0, nên newest_first[0:3] trả về 3 đơn mới nhất.
- Cần kiểm tra trước khi lấy đơn: nếu size <= 0 hoặc page < 1 hoặc page > total_pages(len(orders), size)` thì trả về rỗng

## 4. Bộ nhớ phụ của orders[::-1]

- Với 50.000 đơn, orders[::-1] tạo thêm 50.000 phần tử.
- Bộ nhớ phụ của get_page hiện tại là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Vị trí đơn mới nhất của trang page trong orders: start = len(orders) - 1 - (page - 1) * size
- Chạy tay trang 2 (7 đơn, 3 đơn/trang): start = 7 - 1 - (2 - 1) * 3 = 3

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
