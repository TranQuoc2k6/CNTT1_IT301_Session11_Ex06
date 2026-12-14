# Phân tích và thiết kế: màn hình bếp Jollibee

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem màn hình | Không cần nhập | Từng dòng `<mã> \| <món>` và `Đang hiện <k>/6 đơn` | Rỗng: `Đang hiện 0/6 đơn` |
| 2. Thêm đơn | `text: str` (`1..40` ký tự) | `Đã thêm <mã>: <món>.` (nếu đủ 6 đơn trước đó, in thêm `<mã cũ nhất> rời màn hình.`) | - Trống hoặc `> 40` ký tự: `Lỗi: Tên món phải có từ 1 đến 40 ký tự`<br>- Sau khi bỏ 1 đơn thì còn chỗ, không đẩy đơn nào ra |
| 3. Bếp làm xong đơn | `text: str` (mã đơn, không phân biệt hoa thường) | `Đã xong <mã>: <món>.` | Không có trên màn hình: `Lỗi: Đơn <MÃ> không có trên màn hình` |
| 4. Đo 3 cách giữ N đơn | Không cần nhập | Bảng `n \| del items[0] (ms) \| cắt lát (ms) \| deque (ms)` với `1000, 2000, 4000` | Dữ liệu ít hơn `N`: giữ tất cả, đúng thứ tự |
| Menu chính (`5` thoát) | `choice: str` (`1`–`5`) | Chức năng tương ứng; `5` in `Bếp đóng ca. Tạm biệt!` | Ngoài `1`–`5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo `board = make_board()` (5 đơn `JB001`–`JB005`).
2. Lặp vô hạn: gọi `show_menu()` và đọc `choice`.
3. Rẽ nhánh: `1` xem màn hình, `2` thêm đơn (`add_order`), `3` hoàn thành đơn (`finish`), `4` đo hiệu năng (`bench_window`), `5` in lời chào và thoát, khác `1..5` báo lỗi và lặp lại.
4. Mọi lỗi nhập liệu đều bắt `ValueError` và in `Lỗi: <thông báo>`, không dừng chương trình.

## 3. Ba cách giữ N phần tử gần nhất

| Cách | Mỗi lần thêm (Big-O theo `N`) | `m` lần thêm |
|---|---|---|
| `del items[0]` | `O(N)` (dịch `N - 1` phần tử sang trái khi đầy) | `O(m · N)` |
| Cắt lát (`items[-n:]`) | `O(N)` (tạo list mới chép lại `N` phần tử mỗi lần) | `O(m · N)` |
| `deque(maxlen=N)` | `O(1)` (tự đẩy đầu trái và thêm đầu phải trong `O(1)`) | `O(m)` |

Phiên bản Python, máy đo: Python 3.14.5, Apple M1 (macOS 26.7.2), với `m = 20.000`.

| N | `del items[0]` (ms) | Cắt lát (ms) | `deque` (ms) |
|---|---|---|---|
| 1.000 | 7.1 | 26.5 | 0.4 |
| 2.000 | 12.4 (x1.7) | 48.4 (x1.8) | 0.5 (x1.2) |
| 4.000 | 21.2 (x1.7) | 123.8 (x2.6) | 0.5 (x1.0) |

Nhận xét: Khi `N` gấp đôi, `del items[0]` và cắt lát đều tăng gần gấp đôi (`1.7x – 2.6x`), còn `deque(maxlen=N)` giữ gần như cố định (`0.4 – 0.5 ms`), không phụ thuộc `N`.

## 4. `finish` và kết luận

- **Vì sao `finish` dùng `remove` trên `deque` vẫn chấp nhận được với màn hình 6 đơn:** `remove` duyệt tìm từ đầu `deque` tốn `O(N)`, nhưng màn hình bếp chỉ có tối đa `N = 6` đơn nên số bước tìm kiếm nhiều nhất là 6 (hằng số `O(1)` thực tế).
- **Nếu `N = 100.000` thì sao:** `remove` sẽ phải quét tới 100.000 phần tử mỗi lần xóa (`O(N)`), gây chậm nếu thao tác xóa diễn ra liên tục.
- **Kết luận cho Jollibee:** Dùng `deque(maxlen=N)` cho cả màn hình bếp 6 đơn lẫn hệ thống báo cáo giữ `N` sự kiện gần nhất vì thêm mới luôn là `O(1)` ổn định và tự quản lý giới hạn `N` gọn gàng.
