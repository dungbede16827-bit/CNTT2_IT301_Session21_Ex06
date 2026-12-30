# Phân tích lỗi: trung bình trượt lượt tìm kiếm

## 1. Chạy tay mã hiện tại (k = 3)

Tổng khởi đầu là `40 + 55 + 70 = 165`, ứng với giờ 0–2. Mã cũ không trừ phần tử rời cửa sổ:

| i | counts[i] | total sau vòng | Tổng đúng của cửa sổ |
|---|---:|---:|---|
| 3 | 120 | 285 | 245 (giờ 1–3) |
| 4 | 90 | 375 | 280 (giờ 2–4) |
| 5 | 60 | 435 | 270 (giờ 3–5) |
| 6 | 30 | 465 | 180 (giờ 4–6) |
| 7 | 85 | 550 | 175 (giờ 5–7) |

## 2. Lỗi làm tổng chỉ tăng

Dòng `total += counts[i]` chỉ cộng giờ mới; nó bỏ mất bước B3 của giải thuật. Khi `i = 3`, giờ 0 (giá trị 40) rời cửa sổ và phải được trừ: `165 + 120 - 40 = 245`.

## 3. Vì sao k = 8 vẫn đúng

Khi `k = 8` và có đúng 8 giờ, chỉ có tổng cửa sổ ban đầu; vòng lặp không chạy nên lỗi cập nhật không bị lộ. Đây là lý do cần thử các trường hợp có nhiều hơn một cửa sổ, gồm cả trường hợp cửa sổ trượt giảm tổng.

## 4. k lớn hơn số giờ

Với `k = 9`, mã cũ lấy `counts[:9]`, thực tế là cả tám phần tử, rồi trả `[550]`. `moving_average` chia cho 9 nên `average_line` in `TB 9 giờ: 61.1`. Đặc tả yêu cầu `window_sums` trả `[]`, từ đó `average_line` in `(không đủ dữ liệu)`. Đây là biểu diễn hợp lý vì không tồn tại đoạn liên tiếp đủ 9 giờ để tính.

## 5. k = 0

`window_sums` cũ tạo tổng 0 rồi cộng dồn toàn dãy. `ZeroDivisionError` xảy ra trong biểu thức `total / k` của list comprehension ở `moving_average`. `window_sums` nên từ chối `k <= 0` ngay bằng `ValueError("k phải lớn hơn 0")`, đúng nơi xác định kích thước cửa sổ không hợp lệ và trước khi thực hiện phép chia.

## 6. Chạy tay sau khi sửa (k = 3)

Sáu tổng lần lượt là `[165, 245, 280, 270, 180, 175]`. Trung bình cao nhất là `280 / 3 = 93.3` (làm tròn một chữ số thập phân), ứng với cửa sổ giờ 2, 3, 4.

## 7. Số phép tính và độ phức tạp

Tính lại từ đầu cho 200.000 giờ với `k = 50.000` có 150.001 cửa sổ, cần khoảng `150.001 × 50.000 = 7.500.050.000` phép cộng trong trường hợp xấu nhất. Cửa sổ trượt cần 49.999 phép cộng để lập tổng đầu, rồi 150.000 lần mỗi lần một phép cộng và một phép trừ: tổng khoảng 199.999 phép cộng và 150.000 phép trừ (khoảng 350.000 phép toán số học).

Cách tính lại từng cửa sổ có thời gian O(nk); cửa sổ trượt có thời gian O(n), với bộ nhớ O(n) cho danh sách kết quả (O(1) bộ nhớ phụ ngoài kết quả).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `counts` mẫu, `k = 1` | `[40, 55, 70, 120, 90, 60, 30, 85]` | `[40, 55, 70, 120, 90, 60, 30, 85]` |
| `counts` mẫu, `k = n = 8` | `[550]` | `[550]` |
| `counts` mẫu, `k = n + 1 = 9` | `[]` | `[]` |
| dãy rỗng `[]`, `k = 1` | `[]` | `[]` |
| `counts` mẫu, `k = 0` | `ValueError: k phải lớn hơn 0` | `ValueError: k phải lớn hơn 0` |
