# Phân tích lỗi: cước giao theo khối lượng

## 1. Bảng tra chín kiện

| Khối lượng (g) | bisect_right | bisect_left | Cước mã hiện tại | Cước đúng |
|---:|:---:|:---:|---|---|
| 350 | 0 | 0 | 22000 | 22000 |
| 500 | 1 | 0 | 27000 | 22000 |
| 501 | 1 | 1 | 27000 | 27000 |
| 1000 | 2 | 1 | 33000 | 27000 |
| 2000 | 3 | 2 | 45000 | 33000 |
| 5000 | 4 | 3 | 60000 | 45000 |
| 7200 | 4 | 4 | 60000 | 60000 |
| 0 | 0 | 0 | 22000 | Khối lượng không hợp lệ: 0 |
| -50 | 0 | 0 | 22000 | Khối lượng không hợp lệ: -50 |

## 2. Vì sao kiện 500 g lên mức trên

`bisect_right(LIMITS, x)` trả về vị trí chèn **sau** mọi phần tử bằng `x` trong `LIMITS`. Vì `LIMITS = [500, 1000, 2000, 5000]` có `500` tại chỉ số `0`, nên `bisect_right(LIMITS, 500)` trả về `1`, làm hàm tra nhầm `FEES[1]` (`27000`) thay vì `FEES[0]` (`22000`). Tương tự với `1000`, `2000`, `5000`.

## 3. Vì sao kiểm thử trước không lộ lỗi

Các giá trị `350`, `501`, `7200` không nằm trong `LIMITS`, nên `bisect_right` và `bisect_left` trả về cùng một chỉ số (`0`, `1`, `4`). Đợt kiểm thử trước chỉ dùng khối lượng "lẻ" nằm giữa khoảng nên không kích hoạt điểm biên.

## 4. Chọn bisect_left hay bisect_right

- Phải chọn **`bisect_left`**, vì quy tắc của GHN là *"đến ngưỡng gồm cả ngưỡng"* (giá trị bằng ngưỡng thuộc mức thấp hơn). `bisect_left(LIMITS, 500)` trả về `0` -> `FEES[0] = 22000`.
- **Quy tắc chung:**
  - Bằng ngưỡng thuộc mức thấp hơn (`<=` ngưỡng): dùng `bisect_left`.
  - Bằng ngưỡng thuộc mức cao hơn (`>=` ngưỡng): dùng `bisect_right`.

## 5. Chặn khối lượng không dương

Thiếu kiểm tra điều kiện đầu vào ở đầu `shipping_fee(weight)`:

```python
if weight <= 0:
    return f"Khối lượng không hợp lệ: {weight}"