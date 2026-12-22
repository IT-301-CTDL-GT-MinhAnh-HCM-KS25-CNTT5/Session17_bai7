# Phân tích lỗi: Bảng Flash Sale

## 1. Chạy tay thêm 89

Giả sử ban đầu:

`board = [49, 79, 99, 99, 149]`

Thêm `89`:

| j | So sánh | Dịch? | board |
|---|---|---|---|
| 4 | 149 > 89 | Có | [49, 79, 99, 99, 149, 149] |
| 3 | 99 > 89 | Có | [49, 79, 99, 99, 99, 149] |
| 2 | 99 > 89 | Có | [49, 79, 99, 99, 99, 149] |
| 1 | 79 > 89 | Không | [49, 79, 89, 99, 99, 149] |

Kết quả: chèn `89` tại vị trí `2`.

## 2. Thêm 29

Ban đầu:

`board = [49, 79, 89, 99, 99, 149]`

Thêm `29`, các phần tử lớn hơn 29 được dịch sang phải.

Kết quả đúng:

`[29, 49, 79, 89, 99, 99, 149]`

Vị trí chèn: `0`.

Lỗi code cũ: điều kiện `j > 0` khiến vòng lặp bỏ qua phần tử đầu tiên, làm danh sách không được sắp xếp đúng.

## 3. Thêm 99 khi đã có hai món 99

Ban đầu:

`board = [49, 79, 89, 99, 99, 149]`

Thêm `99`:

- Nếu dùng `>=`, phần tử 99 cũ bị dịch sang phải.
- Nếu dùng `>`, phần tử 99 cũ được giữ nguyên vị trí.

Kết quả đúng:

`[49, 79, 89, 99, 99, 99, 149]`

Vị trí chèn: `5`.

## 4. Lỗi vị trí trả về

Code cũ trả về `j`, trong khi vị trí chèn thực tế là `j + 1`.

Ví dụ: khi thêm `89`, `j = 1`, vị trí chèn thực tế là `2`.

Cần sửa:

```python
return j + 1
```

## 5. Danh sách lỗi và dữ liệu làm lộ

| Lỗi | Dòng | Dữ liệu làm lộ |
|---|---|---|
| Bỏ qua phần tử đầu tiên | `j > 0` | Thêm 29 vào [49, 79] |
| Dịch chuyển cả phần tử bằng giá | `>= price` | Thêm 99 khi đã có hai giá 99 |
| Trả về sai vị trí | `return j` | Thêm 89 vào [49, 79, 99] |
| Không xử lý đúng bảng trống | `return j` | Thêm 59 vào [] |

## 6. Số phép so sánh khi thêm một món

- Tốt nhất: 1 phép so sánh.
- Trung bình: khoảng n/2 phép so sánh.
- Xấu nhất: n phép so sánh.

Trong đó `n` là số phần tử ban đầu.

- Thời gian: O(n).
- Bộ nhớ phụ: O(1).

## 7. So với xếp lại cả bảng

| Tiêu chí | Chèn có thứ tự | Xếp lại cả bảng |
|---|---|---|
| Cách làm | Chỉ dịch phần tử cần thiết | Sắp xếp toàn bộ |
| Thời gian | O(n) | O(n log n) với thuật toán tốt |
| Giữ thứ tự món cùng giá | Có, nếu dùng `>` | Tùy thuật toán |
| Phù hợp | Thêm từng món | Xử lý nhiều món cùng lúc |

## 8. Bộ dữ liệu thử

| Dữ liệu | board và vị trí mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Thêm 89 vào [49, 79, 99, 99, 149] | [49, 79, 89, 99, 99, 149], vị trí 2 | Đạt |
| Thêm 29 vào [49, 79] | [29, 49, 79], vị trí 0 | Đạt |
| Thêm 99 vào [49, 79, 89, 99, 99, 149] | [49, 79, 89, 99, 99, 99, 149], vị trí 5 | Đạt |
| Thêm 199 vào [49, 79, 89, 99, 99, 99, 149] | [49, 79, 89, 99, 99, 99, 149, 199], vị trí 7 | Đạt |
| Thêm 59 vào [] | [59], vị trí 0 | Đạt |

## 9. Hàm hoàn chỉnh sau khi sửa

```python
def insert_sorted(board, price):
    board.append(price)
    j = len(board) - 2

    while j >= 0 and board[j] > price:
        board[j + 1] = board[j]
        j -= 1

    board[j + 1] = price
    return j + 1
```

## Kết luận

Sửa ba điểm `j >= 0`, `board[j] > price` và `return j + 1` để danh sách luôn tăng dần, giữ thứ tự các món cùng giá và trả về đúng vị trí chèn.