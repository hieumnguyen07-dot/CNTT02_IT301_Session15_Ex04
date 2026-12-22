# Phân tích lỗi: báo cáo số phép so sánh

## 1. Mỗi dòng dem += 1 đang đếm gì

| Hàm | Vị trí bộ đếm | Thực ra đếm |
| --- | --- | --- |
| selection_sort_dem | Ngoài vòng lặp for j, ngay trước lệnh hoán đổi a\[i\], a\[min_index\] = ... | **Số lượt lặp của vòng ngoài** (cũng chính là số lần gọi lệnh đổi chỗ), luôn bằng $n - 1$ (với $n \ge 1$). |
| bubble_sort_dem | Bên trong khối if a\[j\] > a\[j + 1\]: | **Số lần đổi chỗ** hai phần tử liền kề, bỏ sót các lần so sánh mà không đổi chỗ (a\[j\] <= a\[j + 1\]). |
| insertion_sort_dem | Bên trong vòng lặp while j >= 0 and a\[j\] > key: | **Số lần dịch phần tử** sang phải (a\[j + 1\] = a\[j\]), bỏ sót lần so sánh a\[j\] > key làm vòng lặp dừng lại. |

## 2. Selection trên list đã xếp

Với list đã xếp \[12, 18, 25, 31, 40\] ($n = 5$), vòng lặp ngoài i chạy từ 0 đến 3:

* Lượt i = 0: j chạy qua 1, 2, 3, 4 → **4** lần so sánh.
* Lượt i = 1: j chạy qua 2, 3, 4 → **3** lần so sánh.
* Lượt i = 2: j chạy qua 3, 4 → **2** lần so sánh.
* Lượt i = 3: j chạy qua 4 → **1** lần so sánh.

**Tổng số phép so sánh thật:** $4 + 3 + 2 + 1 = 10$ (đúng công thức $\frac{n(n - 1)}{2} = \frac{5 \times 4}{2} = 10$). Mã cũ đặt dem += 1 ngoài vòng j nên chỉ đếm 4 lượt của i.

## 3. Bubble trên list gần xếp xong

Chạy tay bubble_sort_dem trên \[12, 25, 18, 31, 40\] ($n = 5$):

* **Lượt i = 0** (j từ 0 đến 3, swapped = False):

  * j = 0: so 12 > 25 (Sai) → không đổi chỗ.
  * j = 1: so 25 > 18 (Đúng) → **đổi chỗ** → list thành \[12, 18, 25, 31, 40\], swapped = True.
  * j = 2: so 25 > 31 (Sai) → không đổi chỗ.
  * j = 3: so 31 > 40 (Sai) → không đổi chỗ.
  * Cuối lượt: swapped = True, tiếp tục lượt sau. (4 lần so, 1 lần đổi chỗ)

* **Lượt i = 1** (j từ 0 đến 2, swapped = False):

  * j = 0: so 12 > 18 (Sai) → không đổi chỗ.
  * j = 1: so 18 > 25 (Sai) → không đổi chỗ.
  * j = 2: so 25 > 31 (Sai) → không đổi chỗ.
  * Cuối lượt: swapped = False → **dừng sớm (break)**. (3 lần so, 0 lần đổi chỗ)

* **Số phép so sánh thật:** $4 + 3 = \mathbf{7}$.

* **Số mã hiện tại báo:** $\mathbf{1}$ (chỉ đếm đúng 1 cặp (25, 18) bị đổi chỗ).

## 4. Insertion trên list gần xếp xong

Chạy tay insertion_sort_dem trên \[12, 25, 18, 31, 40\] ($n = 5$):

* **Lượt i = 1** (key = 25, j = 0):
  * So a\[0\] > key (12 > 25) → Sai.
  * Vòng dừng vì **a\[j\] > key sai**.
  * Mã cũ: **không đếm** lần so này (báo 0). Đúng: **1** phép so.
* **Lượt i = 2** (key = 18, j = 1):
  * So a\[1\] > key (25 > 18) → Đúng → dịch 25 sang phải, j = 0.
  * So a\[0\] > key (12 > 18) → Sai.
  * Vòng dừng vì **a\[j\] > key sai**.
  * Mã cũ: chỉ đếm 1 lần dịch, **không đếm** lần so 12 > 18 làm vòng dừng. Đúng: **2** phép so.
* **Lượt i = 3** (key = 31, j = 2):
  * So a\[2\] > key (25 > 31) → Sai.
  * Vòng dừng vì **a\[j\] > key sai**.
  * Mã cũ: **không đếm** (báo 0). Đúng: **1** phép so.
* **Lượt i = 4** (key = 40, j = 3):
  * So a\[3\] > key (31 > 40) → Sai.
  * Vòng dừng vì **a\[j\] > key sai**.
  * Mã cũ: **không đếm** (báo 0). Đúng: **1** phép so.

**Tổng số phép so sánh thật:** $1 + 2 + 1 + 1 = \mathbf{5}$ (mã cũ báo $\mathbf{1}$).

## 5. Vì sao dòng xếp ngược trùng số đúng

* Ở **Bubble sort**: Khi list xếp ngược, mọi cặp kề nhau được so sánh đều thỏa điều kiện a\[j\] > a\[j + 1\] (luôn đúng), nên lần so sánh nào cũng dẫn đến đổi chỗ. Do đó số lần đổi chỗ bằng đúng số phép so sánh $\frac{n(n-1)}{2} = 10$.
* Ở **Insertion sort**: Khi list xếp ngược, phần tử key luôn nhỏ hơn toàn bộ các phần tử đứng trước nó. Ở mọi lượt i, vòng lặp while j >= 0 and a\[j\] > key luôn dừng vì điều kiện **j >= 0 sai** (j == -1), **không bao giờ** dừng vì a\[j\] > key sai. Do đó không có lần so sánh a\[j\] > key nào bị bỏ sót; số lần dịch bằng đúng số phép so sánh $\frac{n(n-1)}{2} = 10$.

## 6. Bảng sau khi sửa và thuật toán nên dùng

| Dữ liệu | Selection | Bubble | Insertion | Thuật toán nên dùng |
| --- | --- | --- | --- | --- |
| Đã xếp | 10 | 4 | 4 | **Insertion sort** (hoặc Bubble sort có cờ): đều chỉ tốn $n - 1$ phép so sánh, nhưng Insertion gọn và ít thao tác phụ hơn. |
| Gần xếp xong | 10 | 7 | 5 | **Insertion sort**: chỉ tốn 5 phép so sánh (tốt nhất trong 3 thuật toán), thích nghi tốt với dữ liệu gần xếp. |
| Xáo trộn | 10 | 9 | 8 | **Insertion sort**: trung bình vẫn ít phép so sánh hơn cả Bubble và Selection. |
| Xếp ngược | 10 | 10 | 10 | **Selection sort**: cả ba đều tốn $\frac{n(n-1)}{2}$ phép so sánh, nhưng Selection chỉ tốn tối đa $n - 1$ lần đổi chỗ (ít ghi/hoán đổi nhất). |

## 7. Đếm thêm j >= 0

Trong insertion_sort_dem, ở mỗi lượt i (từ 1 đến n - 1):

* Mỗi lần so a\[j\] > key thì trước đó đều phải kiểm tra j >= 0 (đúng).
* Ngoài ra, những lượt mà key nhỏ hơn tất cả phần tử trước đó (vòng lặp chạy đến j = -1) sẽ tốn **thêm 1** lần kiểm tra j >= 0 (sai) để thoát vòng.
* Số đếm tăng lên:
  * **Đã xếp** (trường hợp tốt nhất): luôn dừng vì a\[j\] > key sai nên mỗi lượt tốn 1 lần kiểm tra j >= 0 và 1 lần so a\[j\] > key → tổng là **$2(n - 1)$** (gấp đôi).
  * **Xếp ngược** (trường hợp xấu nhất): có $\frac{n(n-1)}{2}$ lần j >= 0 đúng + $(n - 1)$ lần j >= 0 sai + $\frac{n(n-1)}{2}$ lần so a\[j\] > key → tổng là **$n^2 - 1$**.
* **Kết luận "gấp đôi $n$ thì số đếm gấp bao nhiêu lần" không đổi:**
  * Trường hợp tốt nhất ($O(n)$): gấp đôi $n$ thì số đếm gấp **\~2 lần**.
  * Trường hợp xấu nhất ($O(n^2)$): gấp đôi $n$ thì số đếm gấp **\~4 lần**.

## 8. Bộ dữ liệu thử

| Dữ liệu | Selection | Bubble | Insertion |
| --- | --- | --- | --- |
| List rỗng \[\] ($n = 0$) | 0 | 0 | 0 |
| Một phần tử \[7\] ($n = 1$) | 0 | 0 | 0 |
| 100 phần tử đã xếp list(range(100)) | 4950 | 99 | 99 |
| 100 phần tử xếp ngược list(range(100, 0, -1)) | 4950 | 4950 | 4950 |
