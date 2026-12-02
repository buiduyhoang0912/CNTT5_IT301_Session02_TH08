# Phân tích và thiết kế: kiểm tra voucher Lazada

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| Menu chính | choice (str: 1 đến 5) | Chạy chức năng 1-4 hoặc thoát | Bẫy 5: Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. |
| 1. Xem lô voucher | Cách xem (1 hoặc 2); chọn 2 nhập thêm k (str, số nguyên dương) | Chọn 1: in toàn bộ và Tổng: <n> voucher, giá trị <tổng>k. Chọn 2: in k voucher gần nhất (mới nhất trước) | Bẫy 2 (lô rỗng): Lô voucher đang trống.<br>Bẫy 5 (k sai): Lỗi: Số voucher phải là số nguyên dương; menu phụ sai: Lựa chọn không hợp lệ. |
| 2. Phát thêm voucher | code_text (str), value_text (str: 10, 20, 50, 100) | Mã trùng vẫn phát, in Đã phát <MÃ> trị giá <g>k. Lô có <n> voucher. | Bẫy 3: Lỗi: Mã voucher phải có 8 ký tự chữ hoặc số, bắt đầu bằng LZ / Lỗi: Giá trị phải là 10, 20, 50 hoặc 100 (nghìn đồng) |
| 3. Kiểm tra mã trùng | Chọn giải pháp (1 hoặc 2) | In Mã trùng: <mã> (<k> lần), ... theo mã tăng dần | Bẫy 1: mỗi mã trùng chỉ in 1 lần kèm đúng số lần.<br>Bẫy 2 (rỗng/1 voucher/không trùng): Không có mã trùng.<br>Bẫy 4: giữ nguyên thứ tự lô.<br>Bẫy 5: Lựa chọn không hợp lệ. |
| 4. Đo so sánh | Không có | Bảng n \| giải pháp 1 (ms) \| giải pháp 2 (ms) với n = 1000, 2000, 4000 | Không có |
| 5. Thoát | Chọn 5 | Đã khóa lô voucher. Tạm biệt! | Không có |

## 2. Luồng chương trình

1. Khởi tạo vouchers = make_vouchers().
2. Lặp vô hạn: gọi show_menu(), đọc lựa chọn 1-5.
3. Gọi view_menu, issue (trong try/except ValueError), duplicate_menu, benchmark_menu tương ứng; nhập sai menu thì báo lỗi và hỏi lại; chọn 5 thì thoát.

## 3. Hai giải pháp tìm mã trùng

Ràng buộc: không dùng dict, set hay collections và không làm đổi thứ tự lô gốc.

### Giải pháp 1

Ý tưởng: Duyệt lồng nhau. Với mỗi vị trí i từ 0 đến n-1, kiểm tra xem mã đó đã xuất hiện trước vị trí i chưa (nếu có rồi thì bỏ qua để không đếm lặp); nếu chưa thì đếm tiếp từ i+1 đến n-1. Nếu số lần >= 2 thì thêm (mã, số lần) vào kết quả, cuối cùng sắp xếp kết quả tăng dần theo mã.

Minh họa trên lô mẫu (7 voucher):
- i=0 (LZ8K2Q1A): chưa gặp trước đó -> đếm phía sau thấy thêm 2 lần -> tổng 3 lần -> ghi (LZ8K2Q1A, 3).
- i=1 (LZ3M9P0B): chưa gặp trước đó -> đếm phía sau thấy thêm 1 lần -> tổng 2 lần -> ghi (LZ3M9P0B, 2).
- i=2 (LZ8K2Q1A): đã gặp ở i=0 -> bỏ qua.
- i=3 (LZ7T4R2C): đếm được 1 lần -> bỏ qua.
- i=4 (LZ3M9P0B): đã gặp ở i=1 -> bỏ qua.
- i=5 (LZ1X5W6D): đếm được 1 lần -> bỏ qua.
- i=6 (LZ8K2Q1A): đã gặp trước đó -> bỏ qua.
Sắp xếp kết quả theo mã -> (LZ3M9P0B, 2), (LZ8K2Q1A, 3).

Mã giả:
- Với i từ 0 đến n-1:
  - Nếu vouchers[i][0] đã xuất hiện ở 0..i-1 thì bỏ qua.
  - Đếm count của vouchers[i][0] từ i đến n-1.
  - Nếu count >= 2 thì thêm (mã, count) vào duplicates.
- Sắp xếp duplicates theo mã tăng dần rồi trả về.

### Giải pháp 2

Ý tưởng: Sắp xếp bản sao các mã rồi đếm từng cụm liên tiếp. Tạo danh sách sorted_codes = sorted(v[0] for v in vouchers) để không làm đổi vouchers gốc và không dùng dict/set. Khi đã sắp xếp, các mã giống nhau chắc chắn đứng sát nhau, nên chỉ cần duyệt một lượt đếm độ dài từng cụm liên tiếp; cụm nào có count >= 2 thì đưa vào kết quả (kết quả tự động tăng dần theo mã).

Minh họa trên lô mẫu:
- sorted_codes = [LZ1X5W6D, LZ3M9P0B, LZ3M9P0B, LZ7T4R2C, LZ8K2Q1A, LZ8K2Q1A, LZ8K2Q1A]
- Cụm LZ1X5W6D: 1 lần (bỏ qua)
- Cụm LZ3M9P0B: 2 lần -> ghi (LZ3M9P0B, 2)
- Cụm LZ7T4R2C: 1 lần (bỏ qua)
- Cụm LZ8K2Q1A: 3 lần -> ghi (LZ8K2Q1A, 3).

Mã giả:
- Nếu vouchers rỗng trả về [].
- sorted_codes = sorted(mã của từng voucher).
- Đặt current = sorted_codes[0], count = 1.
- Duyệt từ vị trí 1 đến hết sorted_codes: nếu trùng current thì count += 1; ngược lại nếu count >= 2 thì ghi (current, count), cập nhật current và reset count = 1.
- Kiểm tra cụm cuối cùng nếu count >= 2 thì ghi vào kết quả rồi trả về.

## 4. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Tốc độ (Big-O, số đo) | O(n^2), n = 4.000 mất 382.3 ms | O(n log n), n = 4.000 mất 0.2 ms, n = 200.000 mất 68.4 ms |
| Bộ nhớ phụ | O(k) cho kết quả | O(n) cho bản sao sorted_codes |
| Độ dễ đọc | Dễ hiểu | Dễ hiểu |
| Dễ bảo trì | Dễ | Dễ |
| Phù hợp lô 200.000 mã | Không phù hợp (ước tính mất hơn 15 phút) | Rất phù hợp (chỉ mất ~68.4 ms, đạt giới hạn dưới 2 giây) |

Phiên bản Python, máy đo: Python 3.15.2, Windows (Intel64).

| n | Giải pháp 1 (ms) | Giải pháp 2 (ms) |
|---|---|---|
| 1.000 | 23.0 | 0.1 |
| 2.000 | 87.1 (x3.8) | 0.2 (x1.2) |
| 4.000 | 382.3 (x4.4) | 0.2 (x1.4) |

Lựa chọn và lý do: Chọn Giải pháp 2 (Sắp xếp bản sao + đếm cụm liên tiếp) cho lô 200.000 mã vì độ phức tạp O(n log n) chạy chỉ mất khoảng 68.4 ms (kịp trước giờ mở bán 11.11, dưới xa mức 2 giây), không cần dict/set và giữ nguyên thứ tự lô voucher gốc.
