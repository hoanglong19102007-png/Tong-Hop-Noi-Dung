## LZW (Lempel–Ziv–Welch):
 **là thuật toán nén dữ liệu không mất mát dựa trên từ điển, do Abraham Lempel, Jacob Ziv khởi xướng và Terry Welch cải tiến năm 1984. Thuật toán hoạt động bằng cách thay thế các chuỗi ký tự lặp lại bằng một mã số duy nhất, được ứng dụng phổ biến trong định dạng ảnh GIF, TIFF, công cụ Unix compress và một số luồng nén trong PDF.

Điểm mạnh nổi bật của LZW là không cần truyền kèm từ điển trong dữ liệu nén: bộ giải mã tự tái tạo lại chính xác từ điển giống hệt bộ mã hóa ngay trong quá trình đọc mã.

## Từ điển khởi tạo:
**Trước khi bắt đầu nén hoặc giải mã, cả bên gửi lẫn bên nhận đều thống nhất chung một từ điển khởi tạo chứa toàn bộ các ký hiệu đơn cơ bản có thể xuất hiện trong dữ liệu đầu vào:

-Với dữ liệu văn bản/nhị phân thông thường (8-bit/byte), từ điển khởi tạo gồm 256 mục tương ứng với các mã từ 0 đến 255 (bảng mã ASCII mở rộng / mọi giá trị byte).

-Các chuỗi mới phát hiện trong quá trình nén sẽ được cấp mã tuần tự bắt đầu từ 256 trở đi.

-Chiều dài mã xuất ra thường dùng 12-bit (tối đa 4.096 mục) hoặc độ dài thay đổi (bắt đầu từ 9-bit rồi tăng dần lên 10, 11, 12-bit khi từ điển đầy dần).

## Cách tạo mã (Encoding):
**Bộ mã hóa giữ một chuỗi tiền tố hiện tại P (đã có trong từ điển) và đọc lần lượt từng ký tự kế tiếp C:

1.Khởi tạo từ điển với các ký tự đơn; đặt P = "" (hoặc gán P bằng ký tự đầu tiên).

2.Khi vẫn còn ký tự C chưa đọc:

-Nếu chuỗi ghép P + C đã có trong từ điển: cập nhật P = P + C rồi tiếp tục đọc ký tự tiếp theo.

-Nếu P + C chưa có trong từ điển:

-Xuất ra mã của P.

-Thêm chuỗi mới P + C vào từ điển với chỉ số trống kế tiếp.

-Cập nhật P = C.

3.Khi hết dữ liệu đầu vào, xuất ra mã của phần P còn lại.

## Cách giải mã (Decoding):
**Bộ giải mã nhận dãy mã nén và xây dựng lại từ điển song song với việc khôi phục văn bản:

1.Khởi tạo từ điển giống hệt bên mã hóa.

2.Đọc mã đầu tiên old, xuất chuỗi dict[old], đặt S = dict[old] và ký tự đầu C = S[0].

3.Lặp lại cho đến hết các mã new tiếp theo:

-Nếu new đã có trong từ điển: đặt S = dict[new].

-Trường hợp đặc biệt (nếu new chưa có trong từ điển): đặt S = dict[old] + C.

-Xuất chuỗi S.

-Lấy ký tự đầu C = S[0].

-Thêm mục mới dict[old] + C vào từ điển với chỉ số kế tiếp.

-Cập nhật old = new.

Lưu ý về trường hợp đặc biệt: Tình huống new chưa có trong từ điển xảy ra khi dữ liệu gốc có dạng lặp cScSc (ví dụ ABABA), khiến bộ mã hóa vừa tạo mã mới xong đã lập tức dùng lại mã đó ở bước ngay sau. Do đó, ký tự đầu của chuỗi mới chắc chắn chính là ký tự đầu của chuỗi ngay trước nó (C).

## Vấn đề giới hạn từ điển:
**Vì số bit dùng cho mỗi mã là hữu hạn (ví dụ mã cố định 12-bit chỉ biểu diễn được $2^{12} = 4.096$ mã, hay từ 0 đến 4095), từ điển sẽ nhanh chóng bị đầy khi nén dữ liệu lớn. Nếu không giới hạn kích thước, số bit mỗi mã sẽ phình to liên tục, làm tốn bộ nhớ và suy giảm hiệu quả nén.
**Trong thực tế, có 3 hướng xử lý phổ biến khi từ điển chạm ngưỡng tối đa:

-Đóng băng từ điển (Freeze): Ngừng thêm mục mới và chỉ dùng các mã đã có cho phần dữ liệu còn lại. Cách này đơn giản nhưng kém hiệu quả nếu cấu trúc dữ liệu ở các đoạn sau thay đổi.

-Xóa và khởi tạo lại (Reset): Dùng một mã điều khiển đặc biệt (như Clear Code trong GIF và TIFF) để báo hiệu cả hai bên xóa sạch các chuỗi mở rộng, quay về từ điển khởi tạo ban đầu rồi học lại mẫu dữ liệu mới.

-Thay thế mục ít dùng (Adaptive / LRU): Loại bỏ các mục lâu chưa được sử dụng để nhường chỗ cho chuỗi mới, nhưng đòi hỏi chi phí quản lý và đồng bộ phức tạp hơn.

## Ví dụ minh họa:
**Giả sử cần nén chuỗi ABABABA với bảng chữ cái chỉ gồm A và B. Để dễ theo dõi, từ điển khởi tạo được rút gọn là {1: "A", 2: "B"}, mã mới bắt đầu từ 3.
Quá trình tạo mã
| Bước | P hiện tại	| Ký tự C |	Kiểm tra P + C | Mã xuất / Từ điển mới |
|---|---|---|---|---|
|  1   | A	        | B	      | AB chưa có     | Xuất 1 (A), thêm 3: AB|
|  2   | B	        | A	      | BA chưa có	   | Xuất 2 (B), thêm 4: BA|
|  3   | A          | B	      | AB đã có (3)   | Cập nhật P = AB|       |      
|  4   | AB	        | A	      | ABA chưa có	   | Xuất 3 (AB), thêm 5: ABA|
|  5   | A	        | B	      | AB đã có (3)   | Cập nhật P = AB|       
|  6   | AB         | A	      | ABA đã có (5)  | Cập nhật P = AB0A|
|Kết thúc| ABA	    | (hết)	  |        —	   | Xuất 5 (ABA)|

**Kết quả sau khi mã hóa: [1, 2, 3, 5] (từ 7 ký tự gốc rút xuống còn 4 mã).
## Quá trình giải mã [1, 2, 3, 5]
Bắt đầu với từ điển khởi tạo {1: "A", 2: "B"}, mã mới từ 3:
|Bước| Mã đọc (new) | Tra từ điển |	 Chuỗi xuất (S) | Thêm vào từ điển|
|---|---|---|---|---|
|1	 |   1	        |    dict[1]  |	     A	        |  (chưa thêm)|
|2 	 |   2	        |    dict[2]  |      B  	    |  3: A + B = AB
3	 |   3	        |    dict[3]  |	     AB	        |  4: B + A = BA|
4	 |   5	        |    Chưa có  |	 AB + A = ABA 	|  5: AB + A = ABA|

**Ghép các chuỗi đã xuất: A + B + AB + ABA = ABABABA, trùng khớp hoàn toàn với dữ liệu gốc. Ở bước 4, mã 5 chưa kịp tồn tại khi đọc đến, nên thuật toán áp dụng quy tắc đặc biệt dict[old] + C = dict[3] + "A" = "ABA" để khôi phục chính xác.


