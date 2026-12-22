# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
| :--- | :--- | :--- |
| `selection_sort_dem` | Ngoài vòng `j`, ngay trước dòng đổi chỗ `a[i], a[min_index] = a[min_index], a[i]` | Số lượt của vòng ngoài / số lần đổi chỗ (`n - 1 = 4` với list 5 phần tử) |
| `bubble_sort_dem` | Bên trong khối `if a[j] > a[j + 1]:` | Số lần đổi chỗ (chỉ các cặp nghịch thế) |
| `insertion_sort_dem` | Bên trong thân vòng `while j >= 0 and a[j] > key:` | Số lần dịch phần tử sang phải (`a[j + 1] = a[j]`) |

## 2. Selection trên list đã xếp
Trên list đã xếp `[12, 18, 25, 31, 40]` (`n = 5`), vòng ngoài `i` chạy `0, 1, 2, 3`:
- `i = 0`: `j` từ `1` đến `4` -> 4 phép so sánh
- `i = 1`: `j` từ `2` đến `4` -> 3 phép so sánh
- `i = 2`: `j` từ `3` đến `4` -> 2 phép so sánh
- `i = 3`: `j` từ `4` đến `4` -> 1 phép so sánh

Tổng số phép so sánh thật: $4 + 3 + 2 + 1 = 10$ (mã cũ chỉ báo `4`).

## 3. Bubble trên list gần xếp xong
Chạy tay `bubble_sort_dem` trên `[12, 25, 18, 31, 40]`:
- Lượt 1 (`i = 0`):
  - `(12, 25)`: không đổi chỗ
  - `(25, 18)`: đổi chỗ -> `[12, 18, 25, 31, 40]`
  - `(25, 31)`: không đổi chỗ
  - `(31, 40)`: không đổi chỗ
- Lượt 2 (`i = 1`):
  - `(12, 18)`: không đổi chỗ
  - `(18, 25)`: không đổi chỗ
  - `(25, 31)`: không đổi chỗ
  - Không có lần đổi chỗ nào -> `break`

Số phép so sánh thật: `7` ($4 + 3$); mã hiện tại báo: `1`.

## 4. Insertion trên list gần xếp xong
Chạy tay `insertion_sort_dem` trên `[12, 25, 18, 31, 40]`:
- `i = 1` (`key = 25`): so `a[0]=12 > 25` (Sai) -> dừng ngay (1 so sánh, 0 dịch)
- `i = 2` (`key = 18`): so `a[1]=25 > 18` (Đúng, dịch `25`); so `a[0]=12 > 18` (Sai) -> dừng (2 so sánh, 1 dịch)
- `i = 3` (`key = 31`): so `a[2]=25 > 31` (Sai) -> dừng (1 so sánh, 0 dịch)
- `i = 4` (`key = 40`): so `a[3]=31 > 40` (Sai) -> dừng (1 so sánh, 0 dịch)

Lần so sánh làm vòng lặp dừng **có** được đếm ở số thật (`5`), nhưng mã cũ đặt `dem += 1` trong thân `while` nên chỉ báo `1`.

## 5. Vì sao dòng xếp ngược trùng số đúng
Với list xếp ngược `[40, 31, 25, 18, 12]` (`n = 5`), mọi cặp đều nghịch thế:
- Bubble sort đổi chỗ ở mọi phép so sánh nên số lần đổi chỗ bằng đúng tổng số phép so sánh (`10`).
- Insertion sort dịch ở mọi phép so sánh và luôn dừng ở biên `j < 0`, nên số lần dịch cũng bằng đúng tổng số phép so sánh (`10`).

## 6. Bảng sau khi sửa và thuật toán nên dùng
| Dữ liệu | Selection | Bubble | Insertion | Nên dùng |
| :--- | :---: | :---: | :---: | :--- |
| đã xếp | 10 | 4 | 4 | Insertion (hoặc Bubble có cờ) |
| gần xếp xong | 10 | 7 | 5 | Insertion |
| xáo trộn | 10 | 9 | 8 | Insertion (hoặc cân nhắc $O(n \log n)$ nếu $n$ lớn) |
| xếp ngược | 10 | 10 | 10 | Không nên dùng cả 3 cho $n$ lớn; ưu tiên Merge/Timsort |

## 7. Đếm thêm j >= 0
Số đếm sẽ tăng thêm số lần kiểm tra chỉ số biên `j >= 0` (bao gồm cả các lần chạm biên `j == -1`). Kết luận "gấp đôi $n$ thì số đếm gấp bao nhiêu lần" **không đổi** về bậc tiệm cận: vẫn là $\Theta(n^2)$, nên khi gấp đôi $n$ số đếm vẫn tăng xấp xỉ **4 lần**.

## 8. Bộ dữ liệu thử
| Dữ liệu | Selection | Bubble | Insertion |
| :--- | :---: | :---: | :---: |
| rỗng `[]` | 0 | 0 | 0 |
| một phần tử `[42]` | 0 | 0 | 0 |
| 100 phần tử đã xếp | 4950 | 99 | 99 |
| 100 phần tử xếp ngược | 4950 | 4950 | 4950 |