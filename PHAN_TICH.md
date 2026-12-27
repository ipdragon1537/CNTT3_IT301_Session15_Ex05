# Phân tích lỗi: màn hình thứ tự giao

## 1. Chạy tay mã hiện tại

Chạy tay `delivery_board(["LZ501", "LZ502", "LZ503", "LZ504", "LZ505"], [42, 18, 35, 12, 27])` trên mã hiện tại:

| Lượt | `codes_out` | `minutes_out` |
| --- | --- | --- |
| Ban đầu | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[42, 18, 35, 12, 27]` |
| `i = 0` (`min_index = 3`, đổi `minutes_out[0]` và `minutes_out[3]`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 35, 42, 27]` |
| `i = 1` (`min_index = 1`, đổi `minutes_out[1]` và `minutes_out[1]`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 35, 42, 27]` |
| `i = 2` (`min_index = 4`, đổi `minutes_out[2]` và `minutes_out[4]`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 27, 42, 35]` |
| `i = 3` (`min_index = 4`, đổi `minutes_out[3]` và `minutes_out[4]`) | `['LZ501', 'LZ502', 'LZ503', 'LZ504', 'LZ505']` | `[12, 18, 27, 35, 42]` |

Sau khi xếp, mã `LZ504` (12 phút) vẫn nằm ở **vị trí chỉ số 3** (vị trí thứ 4 trong list) và bị ghép nhầm với `35` phút, thay vì nằm ở đầu danh sách (chỉ số `0`, `12` phút).

## 2. Lỗi sửa dữ liệu gốc

- **Dòng gây lỗi:** dòng 5 (`minutes_out = minutes`) trong `bang_don.py`. Phép gán này chỉ tạo thêm một tên biến trỏ tới cùng đối tượng list `minutes` ban đầu, nên khi sắp xếp trên `minutes_out` thì list `minutes` gốc cũng bị sửa theo.
- **Vì sao `codes` gốc không bị đổi:** ở dòng 4, code đã dùng `codes_out = codes.copy()` để tạo một bản sao độc lập (và trong vòng lặp cũng không hề sửa `codes_out`).

## 3. Lỗi mã không đi cùng thời gian

- **Dòng gây lỗi:** dòng 12 (`minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]`). Code chỉ đổi chỗ hai phần tử trên `minutes_out` mà quên đổi chỗ tương ứng trên `codes_out`.
- **Cần sửa ở bước đổi chỗ (B4):** phải đổi chỗ **đồng thời cả hai list** tại cùng cặp chỉ số `(i, min_index)`:

  ```python
  minutes_out[i], minutes_out[min_index] = minutes_out[min_index], minutes_out[i]
  codes_out[i], codes_out[min_index] = codes_out[min_index], codes_out[i]
  ```

## 4. Lỗi khi không có đơn

- **Dòng gây lỗi:** dòng 19–20 trong `summary`:

  ```python
  return "Gần nhất: %s (%d phút) | Xa nhất: %s (%d phút)" % (
      sorted_codes[0], sorted_minutes[0], sorted_codes[-1], sorted_minutes[-1])
  ```

- **Vị trí xảy ra lỗi:** lỗi xảy ra ở hàm **`summary`** (`IndexError: list index out of range` khi truy cập chỉ số `0` và `-1` trên list rỗng). Hàm `delivery_board([], [])` không bị lỗi vì `n = 0`, `range(-1)` rỗng nên vòng lặp không chạy và trả về `([], [])`.

## 5. Danh sách lỗi và dữ liệu nhỏ nhất làm lộ lỗi

Có **3 lỗi** tất cả:

| Lỗi | Dòng | Dữ liệu làm lộ |
| --- | --- | --- |
| 1. Sửa dữ liệu `minutes` gốc | Dòng 5 (`minutes_out = minutes`) | `codes = ["A", "B"]`, `minutes = [20, 10]` (list `minutes` gốc bị đổi thành `[10, 20]`) |
| 2. Mã không đi cùng thời gian khi đổi chỗ | Dòng 12 (chỉ đổi chỗ `minutes_out`, không đổi `codes_out`) | `codes = ["A", "B"]`, `minutes = [20, 10]` (trả về `(['A', 'B'], [10, 20])` thay vì `(['B', 'A'], [10, 20])`) |
| 3. `IndexError` khi danh sách đơn rỗng | Dòng 19–20 (truy cập `[0]`, `[-1]` trong `summary`) | `codes = []`, `minutes = []` (gọi `summary([], [])`) |

## 6. Bộ nhớ phụ sau khi sửa

- Sau khi sửa, `delivery_board` tạo hai list bản sao `codes_out = codes.copy()` và `minutes_out = minutes.copy()`, mỗi list có kích thước $n$, cùng một số biến đơn (`n`, `i`, `j`, `min_index`) tốn $O(1)$. Vậy độ phức tạp bộ nhớ phụ là **$O(n)$**.
- **Chấp nhận được ở bài này vì:** yêu cầu nghiệp vụ bắt buộc không được làm thay đổi hai list gốc `codes`, `minutes` (còn dùng cho màn hình "Đơn theo giờ nhận"), và số lượng đơn chờ tại một điểm giao thực tế không quá lớn nên chi phí sao chép $O(n)$ là hoàn toàn hợp lý.

## 7. Số phép so sánh và đổi chỗ với 2.000 đơn

Với $n = 2000$:

- **Số phép so sánh** (`minutes_out[j] < minutes_out[min_index]`):
  $$\frac{n(n - 1)}{2} = \frac{2000 \times 1999}{2} = 1.999.000 \text{ phép so sánh.}$$
- **Số lần đổi chỗ tối đa** (mỗi lần đổi ở cả hai list tính là 1 lần):
  $$n - 1 = 1.999 \text{ lần đổi chỗ.}$$

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
| --- | --- | --- |
| Rỗng: `([], [])` | `delivery_board`: `([], [])`<br>`summary`: `Không có đơn` | `delivery_board`: `([], [])`<br>`summary`: `Không có đơn` |
| Một đơn: `(['LZ101'], [15])` | `delivery_board`: `(['LZ101'], [15])`<br>`summary`: `Gần nhất: LZ101 (15 phút) \| Xa nhất: LZ101 (15 phút)` | `delivery_board`: `(['LZ101'], [15])`<br>`summary`: `Gần nhất: LZ101 (15 phút) \| Xa nhất: LZ101 (15 phút)` |
| Hai đơn cùng thời gian: `(['LZ201', 'LZ202'], [20, 20])` | `delivery_board`: `(['LZ201', 'LZ202'], [20, 20])`<br>`summary`: `Gần nhất: LZ201 (20 phút) \| Xa nhất: LZ202 (20 phút)` | `delivery_board`: `(['LZ201', 'LZ202'], [20, 20])`<br>`summary`: `Gần nhất: LZ201 (20 phút) \| Xa nhất: LZ202 (20 phút)` |
| Đơn gần nhất ở cuối: `(['LZ301', 'LZ302', 'LZ303'], [30, 20, 10])` | `delivery_board`: `(['LZ303', 'LZ302', 'LZ301'], [10, 20, 30])`<br>`summary`: `Gần nhất: LZ303 (10 phút) \| Xa nhất: LZ301 (30 phút)` | `delivery_board`: `(['LZ303', 'LZ302', 'LZ301'], [10, 20, 30])`<br>`summary`: `Gần nhất: LZ303 (10 phút) \| Xa nhất: LZ301 (30 phút)` |
| Đơn đã xếp sẵn: `(['LZ401', 'LZ402', 'LZ403'], [10, 20, 30])` | `delivery_board`: `(['LZ401', 'LZ402', 'LZ403'], [10, 20, 30])`<br>`summary`: `Gần nhất: LZ401 (10 phút) \| Xa nhất: LZ403 (30 phút)` | `delivery_board`: `(['LZ401', 'LZ402', 'LZ403'], [10, 20, 30])`<br>`summary`: `Gần nhất: LZ401 (10 phút) \| Xa nhất: LZ403 (30 phút)` |
