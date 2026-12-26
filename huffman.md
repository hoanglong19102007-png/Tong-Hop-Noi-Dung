## 1.Huffman Coding là thuật toán nén dữ liệu không mất mát (Lossless Compression), được phát triển bởi David A. Huffman vào năm 1952.

Nguyên lý hoạt động:
 Ký tự xuất hiện càng nhiều thì thường được gán mã nhị phân càng ngắn.
 Ký tự xuất hiện càng ít thì thường được gán mã nhị phân càng dài.
 Mỗi ký tự được biểu diễn bằng một chuỗi bit riêng biệt.
 Khi giải nén, hệ thống có thể khôi phục chính xác dữ liệu ban đầu.
## 2.Quy trình hoạt động của Huffman
**Bước 1**: Đếm tần suất xuất hiện của các ký tự
Hệ thống đọc dữ liệu đầu vào và đếm số lần xuất hiện của từng ký tự.
**Bước 2**: Tạo cây Huffman
Tạo một nút cho mỗi ký tự, giá trị nút bằng tần suất xuất hiện.
Đưa tất cả các nút vào hàng đợi ưu tiên (Priority Queue).
Lấy ra hai nút có tần suất nhỏ nhất.
Tạo một nút cha mới có tần suất bằng tổng hai nút con.
Đưa nút cha trở lại hàng đợi.
Lặp lại cho đến khi chỉ còn một nút duy nhất.
Nút cuối cùng chính là gốc (Root) của cây Huffman.
**Bước 3**: Sinh mã nhị phân cho từng ký tự
Sau khi tạo xong cây Huffman, hệ thống tiến hành gán mã nhị phân theo quy tắc:
Nhánh bên trái: gán bit 0.
Nhánh bên phải: gán bit 1.
Mã của mỗi ký tự là đường đi từ nút gốc đến nút lá chứa ký tự đó.
## 3.Các cấu trúc dữ liệu cần sử dụng trong Python
Để triển khai thuật toán Huffman, cần sử dụng các cấu trúc dữ liệu sau:
| Cấu trúc dữ liệu | Thư viện |	Chức năng |
|---||---|
| Counter | | collections |	| Đếm tần suất ký tự |
| Priority Queue | 	| heapq |	| Lấy hai nút có tần suất nhỏ nhất |
| Node |	| Class | | tự định nghĩa	Lưu thông tin nút cây |
| Dictionary | 	|dict |	| Lưu mã Huffman của từng ký tự |
| String |	| Có sẵn trong Python |	| Lưu chuỗi mã nhị phân |
## 4.Ví dụ minh họa kết quả mã hóa
dữ liệu ban đầu:
ABRACADABRA
Thay từng ký tự bằng mã Huffman:
| Ký tự |	| Mã |
|---||---|
| A |	| 0 |
| B |	| 110 |
| R |	| 111 |
| A	| | 0 |
| C | | 100 |
| A |	| 0 |
| D |	| 101 |
| A |	| 0 |
| B	| | 110 |
| R	| | 111 |
| A	| | 0 |
Chuỗi sau khi mã hóa:
01101110100010101101110
Tổng số bit sau mã hóa:
\[
5(1)+2(3)+2(3)+1(3)+1(3)=23
\]
Nếu sử dụng mã ASCII 8 bit cho mỗi ký tự:
\[
11\times8=88\text{ bit}
\]
Như vậy, dữ liệu mã hóa cần 23 bit thay vì 88 bit, chưa tính thông tin phụ trợ để giải nén.