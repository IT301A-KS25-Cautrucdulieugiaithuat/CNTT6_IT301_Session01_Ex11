# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: `int`, `percent`: `int` | `int`: giá sau giảm làm tròn xuống đến nghìn đồng, tối thiểu `1000` | `percent < 1` hoặc `percent > 90` (ví dụ `0`, `-5`, `91`, `95`): raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; giá sau làm tròn `< 1000` (ví dụ `1500` giảm `15%` ra `1275` làm tròn xuống `1000`, hoặc giá thấp hơn làm tròn xuống `0`): trả về `1000` |
| `apply_discount_in_place(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `None` (cập nhật trực tiếp các phần tử ngay trên `prices`) | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: không lỗi, giữ nguyên `[]`, trả về `None` |
| `discounted_copy(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `list[int]`: list mới chứa giá đã giảm theo đúng thứ tự; `prices` gốc giữ nguyên | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: trả về list rỗng mới `[]`, `prices` giữ nguyên |
| `total_after_discount(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `int`: tổng giá sau giảm của các sản phẩm trong `prices` | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: trả về `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức số nguyên (không dùng số thực):

    raw_price = price * (100 - percent) // 100
    result = max(1000, (raw_price // 1000) * 1000)

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | `259000 * 85 // 100 = 220150` | `220.000` |
| 99.000 | `99000 * 85 // 100 = 84150` | `84.000` |
| 1.500 | `1500 * 85 // 100 = 1275` | `1.000` (`(1275 // 1000) * 1000 = 1000`, `max(1000, 1000) = 1000`) |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử trước khi gọi hàm, biến `prices` trỏ tới **List A** (`[259000, 99000, 1490000, 1500]`):

- **Sau `apply_discount_in_place(prices, 15)`** (có **1 list** trong bộ nhớ):

    prices ──► [ 220000, 84000, 1266000, 1000 ]  (List A bị ghi đè trực tiếp tại chỗ)

- **Sau `preview = discounted_copy(prices, 15)`** (có **2 list** độc lập trong bộ nhớ):

    prices  ──► [ 259000, 99000, 1490000, 1500 ]  (List A giữ nguyên)
    preview ──► [ 220000, 84000, 1266000, 1000 ]  (List B mới được cấp phát)

- **Sau `total = total_after_discount(prices, 15)`** (chỉ có **1 list** trong bộ nhớ, không tạo list trung gian):

    prices ──► [ 259000, 99000, 1490000, 1500 ]  (List A giữ nguyên)
    total  ──► 1571000                           (giá trị int)

## 4. Độ phức tạp

Gọi $n$ là số lượng sản phẩm trong `prices`:

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | $O(1)$ | $O(1)$ |
| `apply_discount_in_place` | $O(n)$ | $O(1)$ |
| `discounted_copy` | $O(n)$ | $O(n)$ |
| `total_after_discount` | $O(n)$ | $O(1)$ |

Với gian hàng 200.000 sản phẩm, hàm `discounted_copy` tạo thêm **200.000 phần tử** trong một list mới.

Vì sao màn hình "Áp dụng" không dùng `discounted_copy` rồi gán đè (`prices = discounted_copy(prices, percent)`):
- Phép gán `prices = ...` bên trong hàm chỉ làm biến tham số cục bộ `prices` trỏ sang list mới, **không làm thay đổi list gốc** mà biến bên ngoài lời gọi hàm đang tham chiếu tới.
- Việc gọi `discounted_copy` còn cấp phát thêm một list mới tốn $O(n)$ bộ nhớ phụ, không cần thiết khi chỉ cần cập nhật trực tiếp tại chỗ với bộ nhớ phụ $O(1)$.

## 5. Số lần kiểm tra percent; list có bị giảm giá dở dang không

- **Số lần kiểm tra `percent` trong `discounted_copy` với 200.000 sản phẩm:** Kiểm tra `1` lần ở đầu hàm `discounted_copy` và `200.000` lần bên trong `discounted_price` ở mỗi vòng lặp, tổng cộng **200.001 lần** (tức $O(n)$ lần). Việc này **không làm đổi Big-O** của hàm vì mỗi lần kiểm tra chỉ tốn $O(1)$, tổng thời gian toàn hàm vẫn là $O(n)$.
- **List có bị giảm giá dở dang khi `percent` sai không:** **Không.** Do điều kiện `if percent < 1 or percent > 90:` được đặt ở ngay đầu `apply_discount_in_place` trước vòng lặp `for`, hàm sẽ lập tức ném ra `ValueError` trước khi chạm tới bất kỳ phần tử nào của `prices`, giữ nguyên toàn vẹn dữ liệu gốc.