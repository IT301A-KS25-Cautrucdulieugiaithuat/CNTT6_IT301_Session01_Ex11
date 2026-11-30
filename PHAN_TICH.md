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

$$\text{raw\_price} = \text{price} \times (100 - \text{percent}) \mathbin{//} 100$$

$$\text{result} = \max\Big(1000,\ (\text{raw\_price} \mathbin{//} 1000) \times 1000\Big)$$

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | `259000 * 85 // 100 = 220150` | `220.000` |
| 99.000 | `99000 * 85 // 100 = 84150` | `84.000` |
| 1.500 | `1500 * 85 // 100 = 1275` | `1.000` (`(1275 // 1000) * 1000 = 1000`, `max(1000, 1000) = 1000`) |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử trước khi gọi hàm, biến `prices` trỏ tới **List A** (`[259000, 99000, 1490000, 1500]`):

- **Sau `apply_discount_in_place(prices, 15)`** (có **1 list** trong bộ nhớ):
```text
prices ──► [ 220000, 84000, 1266000, 1000 ]  (List A bị ghi đè trực tiếp tại chỗ)# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | `price`: `int`, `percent`: `int` | `int`: giá sau giảm làm tròn xuống đến nghìn đồng, tối thiểu `1000` | `percent < 1` hoặc `percent > 90` (ví dụ `0`, `-5`, `91`, `95`): raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; giá sau làm tròn `< 1000` (ví dụ `1500` giảm `15%` ra `1275` làm tròn xuống `1000`, hoặc giá thấp hơn làm tròn xuống `0`): trả về `1000` |
| `apply_discount_in_place(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `None` (cập nhật trực tiếp các phần tử ngay trên `prices`) | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: không lỗi, giữ nguyên `[]`, trả về `None` |
| `discounted_copy(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `list[int]`: list mới chứa giá đã giảm theo đúng thứ tự; `prices` gốc giữ nguyên | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: trả về list rỗng mới `[]`, `prices` giữ nguyên |
| `total_after_discount(prices, percent)` | `prices`: `list[int]`, `percent`: `int` | `int`: tổng giá sau giảm của các sản phẩm trong `prices` | `percent` ngoài `[1, 90]`: raise `ValueError("Phần trăm giảm phải từ 1 đến 90.")`; `prices` rỗng `[]`: trả về `0` |

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức số nguyên (không dùng số thực):

$$\text{raw\_price} = \text{price} \times (100 - \text{percent}) \mathbin{//} 100$$

$$\text{result} = \max\Big(1000,\ (\text{raw\_price} \mathbin{//} 1000) \times 1000\Big)$$

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | `259000 * 85 // 100 = 220150` | `220.000` |
| 99.000 | `99000 * 85 // 100 = 84150` | `84.000` |
| 1.500 | `1500 * 85 // 100 = 1275` | `1.000` (`(1275 // 1000) * 1000 = 1000`, `max(1000, 1000) = 1000`) |

## 3. Hình các list trong bộ nhớ sau mỗi hàm

Giả sử trước khi gọi hàm, biến `prices` trỏ tới **List A** (`[259000, 99000, 1490000, 1500]`):

- **Sau `apply_discount_in_place(prices, 15)`** (có **1 list** trong bộ nhớ):
```text
prices ──► [ 220000, 84000, 1266000, 1000 ]  (List A bị ghi đè trực tiếp tại chỗ)