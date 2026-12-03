# Phân tích và thiết kế

## 1. Input / Output

| Hàm | Đầu vào | Hợp lệ | Bẫy |
|---|---|---|---|
| `savings_schedule` | `balance, goal, monthly, step` | `list[(tháng, số dư)]` | Bẫy 1: `[]`; Bẫy 3, 4: `None`; Bẫy 5: `None` |
| `months_needed` | `balance, goal, monthly, step` | `int` (số tháng) | Bẫy 1: `0`; Bẫy 3, 4: `None`; Bẫy 5: `None` |
| `plan_message` | `balance, goal, monthly, step` | `"Cần N tháng, tháng cuối góp Xđ, số dư Yđ."` | Bẫy 1: `"Đã đủ mục tiêu."`; Bẫy 3, 4: `"Không đạt mục tiêu trong 600 tháng, hãy tăng mức góp."`; Bẫy 5: `"Dữ liệu không hợp lệ."` |

## 2. Ba câu hỏi kiểm tra; call stack; vòng lặp

Dùng vòng lặp cho cả 3 hàm để tránh tốn stack và giới hạn đệ quy.

| Hàm | Cơ sở | Phần ghép | Tiến về cơ sở | Độ sâu tối đa |
|---|---|---|---|---|
| `savings_schedule` | `balance >= goal` hoặc `tháng > 600` hoặc sai dữ liệu | Append `(tháng, số dư)` | `tháng += 1`, cộng góp dương | `600` (đệ quy) / `O(1)` (vòng lặp) |
| `months_needed` | `schedule` là `None` hoặc `[]` | `len(schedule)` | Qua `savings_schedule` | `O(1)` |
| `plan_message` | Kiểm tra bẫy / `schedule` | Format chuỗi tháng cuối | Qua `savings_schedule` | `O(1)` |

## 3. Đệ quy hay vòng lặp; giới hạn 600 tháng

- Đệ quy `savings_schedule`: cơ sở khi sai dữ liệu (`goal <= 0` hoặc `balance < 0` -> `None`), đủ mục tiêu (`balance >= goal`), hoặc `tháng > 600` (`None`). Tiến về cơ sở bằng `tháng + 1` và cộng phần góp dương. Độ sâu tối đa: `600`.
- Giới hạn `600` tháng (`< 1000`) không gây `RecursionError`, nhưng vòng lặp gọn hơn, ít tốn stack và chạy nhanh hơn khi số lớn (Bẫy 4).

## 4. Chạy tay bẫy 2

`balance = 0, goal = 3.000.000, monthly = -200.000, step = 100.000`

| Tháng | Mức góp | Có góp? | Số dư |
|---|---|---|---|
| 1 | `-200.000đ` | Không | `0đ` |
| 2 | `-100.000đ` | Không | `0đ` |
| 3 | `0đ` | Không | `0đ` |
| 4 | `100.000đ` | Có | `100.000đ` |

## 5. Độ phức tạp

Với m là số tháng (m _< 600):

| Hàm | Thời gian | Bộ nhớ |
|---|---|---|
| `savings_schedule` | O(m) | O(m) |
| `months_needed` | O(m) | O(m) |
| `plan_message` | O(m) | O(m) |