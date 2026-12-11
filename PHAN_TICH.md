# Phân tích lỗi: nhật ký chuyến đi và mô phỏng mảng động

## 1. Các lần mở rộng khi mô phỏng 10 lần append

Với `capacity = 1` ban đầu, các lần mở rộng xảy ra khi `size == capacity`:

| Lần append thứ | `size` trước khi ghi | `capacity` cũ → mới | Số tham chiếu phải chép |
|---|---|---|---|
| 2 | `1` | `1 → 2` | `1` |
| 3 | `2` | `2 → 4` | `2` |
| 5 | `4` | `4 → 8` | `4` |
| 9 | `8` | `8 → 16` | `8` |

Tổng cộng sau 10 lần append: `capacity` cuối là `16`, tổng số tham chiếu đã chép là `1 + 2 + 4 + 8 = 15`.

**Dòng đếm sai:** Dòng `copies += 1` trong `simulate_append` chỉ cộng `1` mỗi lần mở rộng thay vì cộng toàn bộ số tham chiếu đang có (`copies += size`).

## 2. Tổng số tham chiếu đã chép với $n = 2^k$; $O(1)$ khấu hao

- Khi $n = 2^k$ (với `capacity = 1`), các lần mở rộng diễn ra tại `size = 1, 2, 4, ..., 2^{k-1}`.
- Tổng số tham chiếu đã chép là:
  $$1 + 2 + 4 + \dots + 2^{k-1} = 2^k - 1 = n - 1$$
- Cộng cả $n$ lần ghi phần tử mới và $n - 1$ lần chép tham chiếu khi mở rộng, tổng chi phí cho $n$ lần `append` là $2n - 1$ thao tác, tức trung bình dưới $2$ thao tác cho mỗi lần `append`. Vì vậy, `append` đạt độ phức tạp **$O(1)$ khấu hao** (amortized).

## 3. Chi phí của `log = log + [event]`

- Ở lần lặp thứ $i$ (khi `log` đang có $i - 1$ phần tử), phép `log + [event]` tạo một `list` mới và chép lại toàn bộ $i - 1$ tham chiếu đang có (cộng thêm $1$ phần tử mới).
- Với $n = 100.000$ sự kiện, tổng số tham chiếu phải chép xấp xỉ:
  $$0 + 1 + 2 + \dots + (n - 1) = \frac{n(n - 1)}{2} \approx \frac{100.000 \times 99.999}{2} \approx 5 \times 10^9 \text{ (gần 5 tỷ tham chiếu)}$$
- **Big-O:** $O(n^2)$.

## 4. Thời gian đo được

Đo hàm `build_log` của mã nguồn cũ:

| Số sự kiện | Thời gian (giây) |
|---|---|
| 5.000 | `0.0437` |
| 10.000 | `0.1693` |
| 20.000 | `0.7793` |

Phiên bản Python và máy đo: `Python 3.14.5` trên Windows.

**Nhận xét:** Khi $n$ tăng gấp đôi (`5.000 -> 10.000 -> 20.000`), thời gian chạy tăng khoảng $4\times$ (`0.0437s -> 0.1693s` tăng $\approx 3{,}87\times$; `0.1693s -> 0.7793s` tăng $\approx 4{,}60\times$), đúng với hành vi $O(n^2)$.

## 5. `sys.getsizeof` đo phần nào

- `sys.getsizeof(log)` chỉ đo phần quản lý (header) của đối tượng `list` và mảng các **tham chiếu (con trỏ)** bên trong nó, **không** bao gồm dung lượng của các đối tượng chuỗi bản ghi mà các tham chiếu đó trỏ tới.
- Vì vậy, dù một bản ghi dài `1.000` ký tự, phần `list` chỉ giữ một tham chiếu kích thước cố định (8 byte trên hệ 64-bit) trỏ tới chuỗi đó, nên `sys.getsizeof(log)` vẫn rất nhỏ (chỉ vài chục byte).

## 6. Bộ dữ liệu thử

| Hàm | Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|---|
| `simulate_append` | `n = 5` | `(8, 7)` | `(8, 7)` |
| `simulate_append` | `n = 1000` | `(1024, 1023)` | `(1024, 1023)` |
| `log_bytes` | `["GB2001 " + "x" * 1000]` | `sys.getsizeof(log) + sys.getsizeof(record)` (> 400 byte) | Khớp chính xác (`> 400` là `True`) |
