# Phân tích lỗi: dải Giá tốt

## 1. Chạy tay k = 3

| Lượt | min_index | List sau lượt |
|---|---|---|
| 1 (i = 0) | 7 | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 2 (i = 1) | 1 | [75, 99, 149, 389, 129, 99, 459, 259, 199] |
| 3 (i = 2) | 5 | [75, 99, 99, 389, 129, 149, 459, 259, 199] |

## 2. Lỗi đổi list gốc
Dòng gây lỗi: prices[i], prices[min_index] = prices[min_index], prices[i].
prices trong hàm và list bên ngoài là cùng một đối tượng. Cách sửa: chép list bằng result = list(prices), sau đó chạy Selection sort trên result và trả về result[:k]. Giải thuật không đổi.

## 3. Lỗi với k âm
- range(-2) rỗng nên vòng for chạy 0 lượt.
- prices[:-2] trả về mọi phần tử trừ hai phần tử cuối, tức 7 giá. Trong kịch bản chạy thử, đó là [75, 99, 99, 389, 129, 149, 459] vì list đã bị lần gọi trước đổi thứ tự.
- k = 0 tình cờ đúng: vòng lặp chạy 0 lượt và prices[:0] là [].
Cách sửa: k = max(0, min(k, len(result))).

## 4. Lỗi khi k lớn hơn số món
List [120, 80, 95, 60], k = 10: bốn lượt đầu (i = 0 đến 3) chạy được. Lỗi ở lượt thứ 5 (i = 4), tại dòng đổi chỗ. Lúc này min_index = 4, vòng trong range(5, 4) rỗng, và việc đọc prices[4] gây IndexError vì chỉ số hợp lệ là 0 đến 3.
Cách sửa: giới hạn k không vượt quá số món (cùng dòng ở mục 3).

## 5. Số phép so sánh của k lượt
Với 0 ≤ k ≤ n:
(n − 1) + (n − 2) + … + (n − k) = k·n − k(k + 1)/2
Với n = 2.000, k = 5:
- Chạy 5 lượt: 1999 + 1998 + 1997 + 1996 + 1995 = **9.985** phép so sánh.
- Xếp cả list: 2000 × 1999 / 2 = 1.999.000 phép so sánh.
- Xếp cả list tốn gấp khoảng 200 lần.

## 6. Khi nào chạy k lượt
Nên chạy k lượt khi chỉ cần vài phần tử nhỏ nhất và k nhỏ hơn n nhiều, như dải Giá tốt (3 đến 6 món trên hàng nghìn món).
Hai cách tốn như nhau về số phép so sánh khi k ≥ n − 1: sau n − 1 lượt, phần tử cuối tự đúng chỗ, và lượt thứ n không có phép so sánh nào. Kết luận này so với Selection sort cả list.

## 7. Bộ nhớ phụ
O(n): bản chép result có n phần tử, list trả về có thêm k phần tử (k ≤ n). Các biến còn lại là O(1).
Ý tưởng không chép cả list: chạy k lượt, mỗi lượt tìm giá nhỏ nhất trong các vị trí chưa được chọn, ghi lại chỉ số đã chọn vào một tập hợp và thêm giá đó vào kết quả. Bộ nhớ phụ chỉ còn O(k), list gốc không bị đổi.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| List rỗng: [], k = 3 | [] | [] |
| k = 0: [3, 1, 2] | [] | [] |
| k âm: [3, 1, 2], k = -2 | [] | [] |
| k lớn hơn số món: [120, 80, 95, 60], k = 10 | [60, 80, 95, 120] | [60, 80, 95, 120] |
| Giá trùng: [50, 20, 50, 20, 10], k = 4 | [10, 20, 20, 50] | [10, 20, 20, 50] |