# Phân tích lỗi: ước lượng chi phí thao tác

## 1. Các tham chiếu phải dịch

| Thao tác | Tham chiếu phải dịch | Số lượng | Mã hiện tại |
|---|---|---|---|
| pop(0) | `B`, `C`, `D`, `E`, `F` dồn sang trái | 5 | Mã cũ tính `n - i = 6 - 0 = 6` |
| pop(5) | không có phần tử sau phần tử cuối | 0 | Mã cũ tính `n - i = 6 - 5 = 1` |
| insert(0, x) | `A`, `B`, `C`, `D`, `E`, `F` dịch sang phải | 6 | Mã cũ tính `n - i - 1 = 5` |
| insert(6, x) | không có phần tử sau vị trí chèn | 0 | Mã cũ tính `n - i - 1 = -1` |

## 2. pop(-1)
Chỉ số `-1` được chuẩn hóa thành `-1 + n = 5`. Công thức đúng cho pop là `n - i - 1 = 6 - 5 - 1 = 0`. Mã cũ không chuẩn hóa nên tính `n - i = 6 - (-1) = 7`.

## 3. insert(99, x)
Mã cũ kẹp `i = n = 6` rồi vẫn áp công thức sai `n - i - 1`, nên ra `6 - 6 - 1 = -1`. Sau khi kẹp rồi áp công thức đúng `n - i`, kết quả là `6 - 6 = 0`.

Chỉ số âm `-2` được chuẩn hóa thành `-2 + 6 = 4`, rồi ra `6 - 4 = 2`. Chỉ số rất âm được kẹp về 0, nên insert(-99, x) ra `6`.

## 4. queue_cost: vì sao gấp đôi; công thức đóng
Mã cũ nhân chi phí lần đầu `n - 0 = n` với `k`, nên 5 phần tử phục vụ 3 người cho `3*5=15` thay vì `4+3+2=9`. Tổng đúng cộng chi phí từng hàng sau khi đã rút ngắn:

`T(n,k) = sum(n-t-1, t=0..k-1) = k(2n-k-1)/2`

với `k=min(n,k)`. Với `k=n`: `n(n-1)/2`. Với n=200.000: `200000*199999/2 = 19999900000`.

## 5. Hàng 200.000 người: pop(0) và đảo một lần rồi pop()
Phục vụ bằng `pop(0)`: chi phí lần lượt `199999,199998,...,0`, tổng `n(n-1)/2 = 19999900000`, thời gian O(n²), bộ nhớ phụ O(1).

Đảo hàng một lần rồi dùng `pop()`: đảo tốn O(n), rồi 200.000 lần `pop()` không dịch phần tử, tổng O(n), mỗi pop O(1). Bộ nhớ phụ O(1). Cách đảo rõ ràng tốt hơn về chi phí tham chiếu.

## 6. Bộ dữ liệu thử
| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| `shift_cost("pop", 0, 0)` | `ValueError("chỉ số không hợp lệ")` | `ValueError("chỉ số không hợp lệ")` |
| `shift_cost("pop", 6, -6)` | `5` | `5` |
| `shift_cost("insert", 6, -99)` | `6` | `6` |
| `queue_cost(5, 9)` | `10` | `10` |
