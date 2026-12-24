# Phân tích lỗi: ô "Chuyến rẻ nhất"

## 1. Cây chia và các lần trộn của mã hiện tại

Danh sách đầu vào (đã xếp theo giờ khởi hành trong ngày), khóa là giá `t[1]`:

- `FT101` (`05:30`, `250`)
- `FT108` (`06:30`, `290`)
- `FT102` (`07:00`, `310`)
- `FT103` (`09:15`, `250`)
- `FT110` (`10:00`, `275`)
- `FT105` (`13:00`, `290`)

Mỗi lần chia lấy `mid = len(a) // 2` (`6 -> 3 + 3`, `3 -> 1 + 2`, `2 -> 1 + 1`):

```text
[FT101:250, FT108:290, FT102:310, FT103:250, FT110:275, FT105:290]
├── [FT101:250, FT108:290, FT102:310]
│   ├── [FT101:250]                                 (dừng, độ dài 1)
│   └── [FT108:290, FT102:310]
│       ├── [FT108:290]                             (dừng)
│       └── [FT102:310]                             (dừng)
└── [FT103:250, FT110:275, FT105:290]
    ├── [FT103:250]                                 (dừng, độ dài 1)
    └── [FT110:275, FT105:290]
        ├── [FT110:275]                             (dừng)
        └── [FT105:290]                             (dừng)
```

Thứ tự 5 lần trộn khi đệ quy quay lui ở mã hiện tại (dùng dấu `<`):

1. **Trộn 1 (nhánh trái - phải):** `[FT108:290]` + `[FT102:310]`
   - `290 < 310` → chọn trái `FT108`; nối phần dư phải `FT102`.
   - Kết quả: `[FT108:290, FT102:310]`.
2. **Trộn 2 (nhánh trái):** `[FT101:250]` + `[FT108:290, FT102:310]`
   - `250 < 290` → chọn trái `FT101`; nối phần dư phải `FT108, FT102`.
   - Kết quả: `[FT101:250, FT108:290, FT102:310]`.
3. **Trộn 3 (nhánh phải - phải):** `[FT110:275]` + `[FT105:290]`
   - `275 < 290` → chọn trái `FT110`; nối phần dư phải `FT105`.
   - Kết quả: `[FT110:275, FT105:290]`.
4. **Trộn 4 (nhánh phải):** `[FT103:250]` + `[FT110:275, FT105:290]`
   - `250 < 275` → chọn trái `FT103`; nối phần dư phải `FT110, FT105`.
   - Kết quả: `[FT103:250, FT110:275, FT105:290]`.
5. **Trộn 5 (gốc):** `[FT101:250, FT108:290, FT102:310]` + `[FT103:250, FT110:275, FT105:290]`
   - `FT101 (250) < FT103 (250)` là `False` → lấy phải **`FT103`**
   - `FT101 (250) < FT110 (275)` là `True` → lấy trái `FT101`
   - `FT108 (290) < FT110 (275)` là `False` → lấy phải `FT110`
   - `FT108 (290) < FT105 (290)` là `False` → lấy phải **`FT105`**
   - Nối phần dư trái: `FT108, FT102`.
   - Kết quả cuối cùng: **`[FT103:250, FT101:250, FT110:275, FT105:290, FT108:290, FT102:310]`**.

## 2. Lần trộn đưa FT103 lên trước

`FT103` bị đưa lên trước `FT101` ngay ở **lần trộn thứ 5 (lần trộn cuối ở gốc)**, khi ghép hai nửa:
- `left = [FT101 (05:30, 250), FT108 (06:30, 290), FT102 (07:00, 310)]`
- `right = [FT103 (09:15, 250), FT110 (10:00, 275), FT105 (13:00, 290)]`

Phép so sánh quyết định là ở bước đầu tiên (`i = 0, j = 0`):

```python
if key(left[0]) < key(right[0]):   # 250 < 250 -> False
```

Do `250 < 250` trả về `False`, chương trình rơi vào nhánh `else` và đưa `right[0]` là **`FT103` (`09:15`)** vào `result` trước `FT101` (`05:30`).

Ở cùng lần trộn này còn một cặp bị đảo ngược nữa do cùng nguyên nhân: `FT108 (290)` so với `FT105 (290)` cho `290 < 290 -> False`, khiến chuyến `13:00` (`FT105`) bị xếp trước chuyến `06:30` (`FT108`).

## 3. Tính ổn định và dấu so sánh

- **Phát biểu tính ổn định (stability):** Một thuật toán sắp xếp được gọi là ổn định nếu hai phần tử có cùng giá trị khóa luôn giữ nguyên thứ tự tương đối như trong danh sách ban đầu (phần tử đứng trước ở đầu vào vẫn đứng trước ở đầu ra).
- **Tính ổn định cần ở bước nào trong vòng trộn?** Tại điều kiện rẽ nhánh `if` bên trong vòng `while i < len(left) and j < len(right)` của hàm trộn hai nửa `left` và `right`. Mọi phần tử trong `left` đều có vị trí gốc đứng **trước** mọi phần tử trong `right`.
- **Vì sao dấu `<` làm mất tính ổn định?** Khi `key(left[i]) == key(right[j])`, điều kiện `key(left[i]) < key(right[j])` sai nên chương trình nhảy sang nhánh `else` và ưu tiên chèn `right[j]` trước `left[i]`, tức là cố tình đảo ngược thứ tự gốc của hai phần tử bằng khóa.
- **Cách sửa:** Đổi `<` thành **`<=`**:
  ```python
  if key(left[i]) <= key(right[j]):
  ```
  Khi bằng khóa, phần tử bên trái (đứng sớm hơn trong ngày) được lấy trước nên giữ nguyên thứ tự giờ.

## 4. Vì sao lỗi không lộ khi giá khác nhau

Khi mọi chuyến trong tuyến có giá hoàn toàn khác nhau, trường hợp `key(left[i]) == key(right[j])` **không bao giờ xảy ra** ở bất kỳ lần trộn nào. Khi hai khóa khác nhau, `a < b` và `a <= b` luôn cho đúng một kết quả (`True` khi `a` nhỏ hơn, `False` khi `a` lớn hơn). Vì vậy hai nhánh mã cũ và mới chạy ra danh sách y hệt nhau, che khuất lỗi mất tính ổn định cho đến khi gặp các chuyến trùng giá (như hai chuyến `250` nghìn hoặc `290` nghìn trên tuyến mẫu).

## 5. Lát cắt với k âm và cách sửa

Trong Python, chỉ số âm trong lát cắt `a[:k]` được tính lùi từ cuối danh sách (`len(a) + k`), chứ **không** mang nghĩa "lấy 0 phần tử". Với `ranked` cũ gồm 6 chuyến `[FT103, FT101, FT110, FT105, FT108, FT102]`:

- Khi **`k = -1`**: `ranked[:-1]` tương đương `ranked[:5]`, tức là lấy toàn bộ phần tử từ đầu đến trước phần tử cuối cùng (`FT102`), trả về 5 chuyến:
  `['FT103', 'FT101', 'FT110', 'FT105', 'FT108']`
  *(Tương tự, `k = -2` trả 4 chuyến; chỉ khi `k <= -6` mới ra `[]`.)*
- Khi **`k = 0`**: `ranked[:0]` trả về `[]`.

**Cách sửa:** Kiểm tra `if k <= 0:` ngay đầu hàm `cheapest(trips, k)` trước khi gọi `merge_sort_by`:

```python
def cheapest(trips, k):
    if k <= 0:
        return []
    ranked = merge_sort_by(trips, lambda t: t[1])
    return [t[2] for t in ranked[:k]]
```

Chặn sớm ở đây vừa đảm bảo mọi `k <= 0` đều trả `[]` đúng đặc tả, vừa tránh tốn công chạy `merge_sort_by` vô ích khi không cần lấy chuyến nào.

## 6. Dùng sorted thay thế

Nếu thay lời gọi `merge_sort_by(trips, lambda t: t[1])` bằng `sorted(trips, key=lambda t: t[1])` thì kết quả **vẫn giữ đúng quy định cùng giá thì chuyến sớm đứng trước**.

Lý do là hàm `sorted()` có sẵn trong Python dùng thuật toán **Timsort**, được đảm bảo luôn **ổn định**. Vì danh sách `trips` đầu vào đã theo thứ tự giờ khởi hành trong ngày, các chuyến bằng giá khi đi qua `sorted` sẽ giữ nguyên thứ tự đó: chạy thử trên 6 chuyến mẫu cho kết quả `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']`, trùng khớp hoàn toàn với `merge_sort_by` sau khi sửa.

*(Trong mã nộp của bài này vẫn giữ `merge_sort_by` tự viết và không dùng `sort()` hay `sorted()` theo đúng yêu cầu đề.)*

## 7. Độ phức tạp và ý tưởng khi k nhỏ

Gọi `n = len(trips)`:

- **Thời gian:**
  - Khi `k <= 0`: hàm thoát ngay ở nhánh kiểm tra nên tốn **O(1)**.
  - Khi `k > 0`: `merge_sort_by` luôn chia đôi đệ quy đủ `log₂ n` tầng và trộn toàn bộ `n` phần tử ở mỗi tầng, nên tốn **O(n log n)** trong mọi trường hợp (tốt nhất, trung bình và xấu nhất), sau đó cắt `ranked[:k]` và tạo list mã chuyến tốn thêm `O(min(k, n))`. Tổng cộng vẫn là **O(n log n)**.
- **Bộ nhớ phụ:** **O(n)** (gồm các list con `a[:mid]`, `a[mid:]`, list tạm `result` khi trộn và `O(log n)` khung ngăn xếp đệ quy; cộng lại bậc lớn nhất là `O(n)`).

**Ý tưởng khi `k` rất nhỏ (ví dụ `k = 3`) mà `n` rất lớn:**
Không cần sắp xếp toàn bộ `n` chuyến chỉ để lấy 3 chuyến đầu. Có hai hướng nhẹ hơn:
- **Dùng heap (hàng đợi ưu tiên) kích thước tối đa `k`:** duyệt một lượt qua `n` chuyến, giữ lại `k` chuyến rẻ nhất (kèm chỉ số hoặc giờ khởi hành để phá hòa cùng giá sao cho chuyến sớm hơn được ưu tiên giữ lại). Chi phí giảm xuống **O(n log k)** thời gian và **O(k)** bộ nhớ phụ (nếu dùng `heapq.nsmallest(k, ...)` cũng cho hiệu năng tương tự).
- **Duyệt giữ top `k` trong một list nhỏ:** khi `k` rất bé như `k = 3`, chỉ cần duy trì một list tối đa 3 chuyến tốt nhất đã xếp sẵn; mỗi chuyến mới chỉ chèn vào nếu rẻ hơn phần tử lớn nhất trong top 3. Chi phí là **O(n · k)** thời gian (với `k = 3` xem như tuyến tính `O(n)`) và **O(k)** bộ nhớ phụ.

## 8. Bộ dữ liệu thử

Đã chạy kiểm chứng cả 4 bộ dữ liệu trên `chuyen_re_nhat.py` sau khi sửa (đồng thời xác nhận list gốc `TRIPS` không bị thay đổi):

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| **`k = 0`:** `cheapest(TRIPS, 0)` | `[]` | `[]` |
| **`k` lớn hơn số chuyến:** `cheapest(TRIPS, 10)` (`TRIPS` có 6 chuyến) | Đủ 6 chuyến theo giá (cùng giá sớm trước): `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` | `['FT101', 'FT103', 'FT110', 'FT108', 'FT105', 'FT102']` (`6` chuyến) |
| **List rỗng:** `cheapest([], 3)` | `[]` | `[]` |
| **Ba chuyến cùng giá (`250` nghìn):** `[("06:00", 250, "FT201"), ("09:30", 250, "FT202"), ("14:15", 250, "FT203")]` | Giữ đúng thứ tự giờ: với `k = 3` ra `['FT201', 'FT202', 'FT203']`; với `k = 2` ra `['FT201', 'FT202']` | `k = 3`: `['FT201', 'FT202', 'FT203']`; `k = 2`: `['FT201', 'FT202']` |

Kết quả chạy trực tiếp `python chuyen_re_nhat.py`:

```text
Ba chuyến rẻ nhất: ['FT101', 'FT103', 'FT110']
Hai chuyến rẻ nhất: ['FT101', 'FT103']
Khách nhập -1: []
Khách nhập 10: 6 chuyến
```

Tất cả 5 hàm kiểm thử trong `test_chuyen_re_nhat.py` (`test_ba_chuyen_re_nhat`, `test_cung_gia_chuyen_som_truoc`, `test_k_khong_duong`, `test_k_lon_hon_so_chuyen`, `test_on_dinh_ngau_nhien` với 200 phép thử ngẫu nhiên) đều đạt.
