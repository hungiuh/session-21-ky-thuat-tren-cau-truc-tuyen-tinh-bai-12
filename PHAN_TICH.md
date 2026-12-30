# Phân tích và thiết kế: báo cáo doanh thu theo tuần và so với kỳ trước

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `build_prefix(revenue)` | `revenue`: list số thực (thường là số nguyên), có thể rỗng | `prefix`: list dài n+1, prefix[0]=0 và prefix[k] là tổng k ngày đầu | Rỗng trả `[0]` |
| `period_total(prefix, first_day, last_day)` | `prefix`: list cộng dồn; hai ngày: số nguyên (đếm từ 1) | Tổng kỳ; ví dụ 8 đến 14 là `prefix[14]-prefix[7]` | Sai thứ tự, 0, âm hoặc vượt n: `ValueError("khoảng ngày không hợp lệ")` |
| `week_totals(prefix)` | `prefix`: list cộng dồn | List tổng mỗi tuần 7 ngày; tuần cuối có thể ngắn hơn | Prefix rỗng (`[0]`) trả `[]` |
| `growth(prefix, first_day, last_day)` | Prefix cộng dồn và hai đầu kỳ | `(tổng kỳ này, tổng kỳ trước, chênh lệch)` | Khoảng sai: `ValueError`; kỳ trước không trọn trong sổ: `(tổng, None, None)` |
| `period_line(prefix, first_day, last_day)` | Prefix cộng dồn và hai đầu kỳ | Một dòng gồm tổng, kỳ trước và chênh số có dấu | Khoảng sai ghi `Ngày f đến l: khoảng ngày không hợp lệ`; thiếu kỳ trước ghi `chưa đủ dữ liệu kỳ trước` |
| `report(revenue, periods)` | `revenue`: list số; `periods`: list các cặp `(first_day, last_day)` | Dòng tổng tuần rồi từng dòng kỳ | Sổ rỗng: `Chưa có doanh thu` rồi báo từng kỳ; kỳ sai không làm hỏng kỳ sau |

## 2. Đổi ngày trên lịch sang phép trừ trên prefix

| Cần tính | Đoạn revenue[lo:hi] | Phép trừ | Điều kiện |
|---|---|---|---|
| kỳ `first_day` đến `last_day` | `revenue[first_day-1:last_day]` | `prefix[last_day] - prefix[first_day-1]` | `1 <= first_day <= last_day <= n` |
| tuần thứ w (bắt đầu từ 1) | `revenue[(w-1)*7:w*7]` | `prefix[min(w*7,n)] - prefix[(w-1)*7]` | w>=1, tuần cuối tự cắt ở n |
| kỳ liền trước của kỳ hiện | `revenue[previous_first-1:previous_last]` | `prefix[previous_last] - prefix[previous_first-1]` | Đặt L=`last_day-first_day+1`, trước cần `previous_first=first_day-L >= 1` |

## 3. Mảng cộng dồn của 16 ngày và ba kỳ chạy tay

Dữ liệu mẫu 16 ngày: `[42,38,51,60,75,80,47,39,55,63,70,88,91,52,44,58]`.

`prefix = [0,42,80,131,191,266,346,393,432,487,550,620,708,799,851,895,953]`.

- Ngày 8 đến 14: `prefix[14]-prefix[7] = 851-393 = 458`; kỳ trước ngày 1 đến 7: `393`; chênh `458-393=65`.
- Ngày 15 đến 16: `prefix[16]-prefix[14] = 953-851 = 102`; kỳ trước cùng độ dài 2 là ngày 13 đến 14 nên tổng `851-708=143`; chênh `102-143=-41`.
- Ngày 3 đến 5: `prefix[5]-prefix[2]=266-80=186`; độ dài 3 nên kỳ trước là ngày 0 đến 2, không đủ dữ liệu vì `previous_first=0`.

## 4. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `[]`, kỳ `(1,1)` | `["Chưa có doanh thu","Ngày 1 đến 1: khoảng ngày không hợp lệ"]` | Đã chạy qua test `test_tuan_cuoi_thieu_ngay_va_so_rong` |
| 16 ngày, `(8,14)` | `458`, kỳ trước `393`, chênh `+65` | `458,393,+65` qua test kịch bản |
| 16 ngày, `(15,16)` | `102`, kỳ trước `143`, chênh `-41` | `102,143,-41` qua test kịch bản |
| 16 ngày, `(3,5)` | `186`, chưa đủ kỳ trước | `186, chưa đủ dữ liệu kỳ trước` |
| 16 ngày, `(5,3)` | Khoảng ngày không hợp lệ | `Ngày 5 đến 3: khoảng ngày không hợp lệ` |
| 16 ngày, `(10,17)` | Ngày vượt sổ, khoảng ngày không hợp lệ | `Ngày 10 đến 17: khoảng ngày không hợp lệ` |

## 5. Độ phức tạp

`build_prefix(revenue)`: dựng mảng một lần, O(n) thời gian và O(n) bộ nhớ.

`week_totals`: O(n/7) phép trừ, tức O(n).

`report`: O(n+q) thời gian, mỗi kỳ O(1) cho period/growth/line, O(n) bộ nhớ. Cách cộng lại từ đầu cho q kỳ có thể O(nq) hoặc O(qn) trong trường hợp lát cắt dài, và có thể phải cộng trực tiếp cho ba kỳ nhưng yêu cầu không sử dụng.
