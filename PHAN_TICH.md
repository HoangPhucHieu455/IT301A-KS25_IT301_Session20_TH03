# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh mục** | Chọn `"1"` (`str`) | In danh mục theo `(giá, mã)` tăng dần, cuối danh sách in `Có <n> sản phẩm` | Danh mục rỗng: in `Có 0 sản phẩm` |
| **2. Lọc theo giá** | Lựa chọn phụ (`"1".."4"`); mức giá (`str`, cho phép dấu `.` ngăn cách, `0..200000000`) | - `1`: in các sản phẩm `low <= giá <= high`.<br>- `2`: in sản phẩm `giá < price`.<br>- `3`: in sản phẩm `giá >= price`.<br>- `4`: quay lại menu chính. | - **Bẫy 1 (đúng hai đầu):** `3.990.000`–`8.990.000` lấy đủ 5 sản phẩm.<br>- **Bẫy 2 (khoảng ngược/rỗng):** `low > high` → `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>`; khoảng không có sản phẩm → `Có 0 sản phẩm`.<br>- Chọn lọc ngoài `1..4`: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`. |
| **3. Gợi ý theo ngân sách** | `Ngân sách` (`str`, số nguyên `0..200000000`) | In 2 dòng:<br>`Vừa túi tiền nhất: <Mã> \| <Tên> \| <giá>`<br>`Rẻ nhất vượt ngân sách: <Mã> \| <Tên> \| <giá>` | - **Bẫy 3 (ngân sách ở hai đầu hoặc danh mục rỗng):** Thiếu bên nào thì in `không có` ở dòng đó.<br>- Ngân sách âm/chữ/vượt ngưỡng (`-5`): `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. |
| **4. Thêm sản phẩm** | `Giá` (`str`), `Mã sản phẩm` (`NK` + 4 chữ số), `Tên` (`1..40` ký tự) | Chèn đúng chỗ theo `(giá, mã)`, cập nhật `codes`, in `Đã thêm <MÃ> ở vị trí <i + 1>` | - **Bẫy 4 (cùng giá):** `NK1009` (`3.990.000`) đứng sau `NK1002`, `NK1005`.<br>- Lỗi giá/mã/trùng mã/tên sai: in `Lỗi: ...` và không sửa `catalog`. |
| **5. Thoát** | Chọn `"5"` (`str`) | In `Danh mục có <n> sản phẩm. Tạm biệt!` và dừng | Chọn menu chính ngoài `1..5`: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình và menu phụ

1. **Khởi tạo:** Gọi `catalog = make_catalog()` (8 sản phẩm mẫu đã xếp theo `(giá, mã)`) và tạo tập `codes = {item[1] for item in catalog}` để kiểm tra trùng mã `O(1)`.
2. **Vòng lặp chính (`while True`):**
   - Hiển thị menu chính, đọc `choice`:
   - **Chọn `"1"`:** Gọi `show_rows(catalog)`.
   - **Chọn `"2"` (`filter_menu`):** In 4 lựa chọn lọc, đọc `sub_choice`; đọc mức giá qua `check_price`, gọi `in_range` / `below` / `at_least` (dùng `bisect_left` + lát cắt, không vòng lặp) và in bằng `show_rows`.
   - **Chọn `"3"`:** Đọc ngân sách qua `check_price`, gọi `suggest(catalog, budget)` và in hai dòng gợi ý.
   - **Chọn `"4"`:** Đọc giá, mã, tên → gọi `add_product(catalog, codes, ...)` → in vị trí chèn tính từ `1` (`pos + 1`).
   - **Chọn `"5"`:** In số sản phẩm và thoát.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

- **Mốc tìm `bisect_left` của từng truy vấn:**
  - `in_range(catalog, low, high)`: `start = bisect_left(catalog, (low,))`, `end = bisect_left(catalog, (high + 1,))` → trả `catalog[start:end]`.
  - `below(catalog, price)`: `end = bisect_left(catalog, (price,))` → trả `catalog[:end]`.
  - `at_least(catalog, price)`: `start = bisect_left(catalog, (price,))` → trả `catalog[start:]`.
  - `suggest(catalog, budget)`: `idx = bisect_left(catalog, (budget + 1,))` → vừa túi tiền nhất là `catalog[idx - 1]` (nếu `idx > 0`), rẻ nhất vượt ngân sách là `catalog[idx]` (nếu `idx < len(catalog)`).
  - `add_product`: `pos = bisect_left(catalog, (price, clean_code, clean_name))` → chèn đúng thứ tự `(giá, mã)`.
- **Vì sao tuple 1 phần tử `(gia,)` đứng trước mọi sản phẩm cùng giá:** Trong Python, khi so sánh hai `tuple` có phần tử đầu bằng nhau (`gia == gia`), bộ so sánh xét tiếp độ dài — tuple ngắn hơn `(gia,)` luôn **nhỏ hơn** tuple 3 phần tử `(gia, ma, ten)`. Nhờ vậy `bisect_left(catalog, (gia,))` luôn dừng ngay trước **sản phẩm đầu tiên** có giá `>= gia`.

**Bảng vị trí của các mốc trên 8 sản phẩm mẫu** *(chỉ số `0..7`)*:
`0: 2.490k`, `1: 3.990k (NK1002)`, `2: 3.990k (NK1005)`, `3: 6.490k`, `4: 8.990k (NK1004)`, `5: 8.990k (NK1008)`, `6: 12.990k`, `7: 24.990k`

| Mốc giá `x` | `bisect_left(catalog, (x,))` | Ý nghĩa |
|---|---|---|
| `3.990.000` | **`1`** | Ngay trước `NK1002` (đầu nhóm `3.990.000đ`) |
| `4.000.000` | **`3`** | Ngay sau `NK1005` (`3.990k`), ngay trước `NK1001` (`6.490k`) |
| `8.990.000` | **`4`** | Ngay trước `NK1004` (đầu nhóm `8.990.000đ`) |
| `9.000.000` | **`6`** | Ngay sau `NK1008` (`8.990k`), ngay trước `NK1003` (`12.990k`) |

## 4. Mốc "giá đến + 1"

- Vì `high` là số nguyên, mọi sản phẩm có `giá <= high` đều có `giá < high + 1`. Do đó dùng `bisect_left(catalog, (high + 1,))` sẽ tìm ra đúng vị trí **đứng sau tất cả sản phẩm có giá `<= high`** (chính là vị trí đầu tiên có `giá >= high + 1`), giúp lấy trọn cả các sản phẩm có giá đúng bằng `high`.
- **Vì sao `bisect_right(catalog, (high,))` bị sai:** Vì `(high,)` là tuple 1 phần tử nên vẫn **nhỏ hơn** mọi tuple 3 phần tử `(high, ma, ten)` có cùng giá `high`! Do đó `bisect_right(catalog, (high,))` trả về cùng vị trí với `bisect_left(catalog, (high,))` — tức **đứng trước** các sản phẩm có giá bằng `high` và làm mất sạch toàn bộ sản phẩm ở đầu mút trên `high`!

## 5. Big-O

Với `n = len(catalog)` sản phẩm:
- **Các hàm truy vấn (`below`, `at_least`, `in_range`, `suggest`):**
  - Tìm vị trí bằng `bisect_left`: **`O(log n)`** (với `100.000` sản phẩm chỉ cần tối đa `17` phép so sánh).
  - Hàm `suggest` không cắt lát nên tổng thời gian là **`O(log n)`** và bộ nhớ phụ là **`O(1)`**.
  - Các hàm lọc `in_range`, `below`, `at_least` cắt lát trả về `k` sản phẩm kết quả nên tổng thời gian là **`O(log n + k)`** và bộ nhớ phụ là **`O(k)`**.
- **Thêm sản phẩm (`add_product`):**
  - Kiểm tra trùng mã trên `codes` (`set`): **`O(1)`** trung bình.
  - Tìm vị trí bằng `bisect_left`: **`O(log n)`**.
  - Chèn vào `list` bằng `catalog.insert(pos, item)`: **`O(n)`** xấu nhất (do phải dịch chuyển tối đa `n` phần tử phía sau). Tổng thời gian: **`O(n)`**.
