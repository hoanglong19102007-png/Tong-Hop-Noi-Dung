## 1. Thông tin chung

**Tên đề tài:** Xây dựng hệ thống nén và giải nén dữ liệu không mất mát đa thuật toán (Huffman, RLE, LZW), tích hợp cơ chế tự động lựa chọn phương pháp nén phù hợp.

**Thành viên:** Long, Thọ, Tú, Việt, Phường.

## 2. Phân công trách nhiệm chính

| Thành viên | Phần việc phụ trách | Sản phẩm chịu trách nhiệm |
|---|---|---|
| Long | Điều phối kỹ thuật, kiến trúc tổng thể, định dạng tệp nén chung, tích hợp và đóng gói | Tài liệu kiến trúc, giao diện module chung, bộ tích hợp chạy toàn hệ thống |
| Thọ | Thuật toán Huffman | Mã hóa/giải mã Huffman, cây nhị phân, Min-Heap, dữ liệu mô phỏng cây và các bước mã hóa |
| Tú | Thuật toán RLE | Mã hóa/giải mã RLE, xử lý chuỗi lặp, dữ liệu mô phỏng các đoạn lặp |
| Việt | Thuật toán LZW | Mã hóa/giải mã LZW, từ điển mã, xử lý giới hạn từ điển, dữ liệu mô phỏng từ điển |
| Phường | Bộ lựa chọn thuật toán, bộ kiểm thử chung, đo đạc và thống kê | Bộ chọn phương pháp nén, kết quả benchmark, bảng/biểu đồ so sánh và trang trình chiếu HTML điều phối |

## 3. Tiến độ chi tiết theo tuần

### Tuần 1 (23–26/12/2026) – Deadline: Thứ Bảy, 26/12/2026
**Giai đoạn:** Khởi động và thống nhất phạm vi.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long | Tạo thư mục dự án và repository Git; viết `README.md` ban đầu; đề xuất cấu trúc thư mục; lập danh sách chức năng trong và ngoài phạm vi. |
| Thọ | Tìm hiểu nguyên lý Huffman; ghi lại quy trình đếm tần suất, tạo cây và sinh mã; nêu các cấu trúc dữ liệu cần dùng. |
| Tú | Tìm hiểu RLE; xác định cách biểu diễn số lần lặp và giá trị byte; ghi lại trường hợp dữ liệu nén tốt/kém. |
| Việt | Tìm hiểu LZW; mô tả từ điển khởi tạo, cách tạo mã và cách giải mã; ghi nhận vấn đề giới hạn từ điển. |
| Phường | Nghiên cứu cách đo dung lượng trước/sau nén, thời gian nén/giải nén và kiểm tra dữ liệu khôi phục; đề xuất bộ dữ liệu mẫu. |

### Tuần 2 (27/12/2026–02/01/2027) – Deadline: Thứ Bảy, 02/01/2027
**Giai đoạn:** Nghiên cứu sâu và thiết kế quy ước kỹ thuật.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long | Thiết kế kiến trúc module; quy định đầu vào/đầu ra thống nhất; đề xuất định dạng tệp nén chung gồm mã thuật toán, kích thước gốc, metadata và payload. |
| Thọ | Viết giả mã Huffman; thiết kế cấu trúc Node, Min-Heap và cách lưu thông tin cần thiết để giải nén. |
| Tú | Viết giả mã RLE; quy định cách lưu cặp số lượng-byte và giá trị-byte; xử lý đoạn lặp dài hơn giới hạn một byte. |
| Việt | Viết giả mã LZW; xác định từ điển ban đầu, độ rộng mã, giới hạn từ điển và cách đặt lại từ điển khi đầy. |
| Phường | Thiết kế tiêu chí benchmark; chuẩn bị tối thiểu các nhóm dữ liệu: nhiều ký tự lặp, văn bản thường, tiếng Việt UTF-8, dữ liệu ngẫu nhiên và tệp nhỏ. |

### Tuần 3 (03–09/01/2027) – Deadline: Thứ Bảy, 09/01/2027
**Giai đoạn:** Tạo khung chương trình và phiên bản thuật toán đầu tiên.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long | Tạo khung chương trình, quy ước tên hàm và cấu trúc module; viết phần đọc/ghi tệp cơ bản và lệnh chạy thử. |
| Thọ | Cài đặt đếm tần suất byte, tạo Min-Heap/cây Huffman và sinh bảng mã; chưa cần tối ưu ghi tệp nhị phân. |
| Tú | Cài đặt hàm RLE encode/decode trên dữ liệu byte trong bộ nhớ. |
| Việt | Cài đặt LZW encoder bản đầu, tạo và cập nhật từ điển trong quá trình đọc dữ liệu. |
| Phường | Viết bộ khung kiểm thử tự động; thống nhất cấu trúc dữ liệu kết quả để sau này HTML có thể đọc và trình chiếu. |

### Tuần 4 (10–16/01/2027) – Deadline: Thứ Bảy, 16/01/2027
**Giai đoạn:** Hoàn thiện các chức năng mã hóa cơ bản.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |  |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 5 (17–23/01/2027) – Deadline: Thứ Bảy, 23/01/2027
**Giai đoạn:** Giải mã và khôi phục dữ liệu.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |  |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 6 (24–30/01/2027) – Deadline: Thứ Bảy, 30/01/2027
**Giai đoạn:** Ổn định thuật toán và chuẩn bị tích hợp.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |  |
| Thọ |  |
| Tú |  |
| Việt |   |
| Phường |  |

### Tuần 7 (31/01–06/02/2027) – Deadline: Thứ Bảy, 06/02/2027
**Giai đoạn:** Tuần Tết – duy trì tiến độ nhẹ.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 8 (07–13/02/2027) – Deadline: Thứ Bảy, 13/02/2027
**Giai đoạn:** Hoàn thiện LZW và xác nhận round-trip sau Tết.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |  |


### Tuần 9 (14–20/02/2027) – Deadline: Thứ Bảy, 20/02/2027
**Giai đoạn:** Chuẩn hóa module và hoàn thiện bộ chọn tự động phiên bản đầu.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 10 (21–27/02/2027) – Deadline: Thứ Bảy, 27/02/2027
**Giai đoạn:** Xây dựng cơ chế tự động lựa chọn thuật toán.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 11 (28/02–06/03/2027) – Deadline: Thứ Bảy, 06/03/2027
**Giai đoạn:** Kiểm tra tính toàn vẹn và đo hiệu năng.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 12 (07–13/03/2027) – Deadline: Thứ Bảy, 13/03/2027
**Giai đoạn:** Xây dựng phần trình chiếu thuật toán bằng HTML.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |  |
| Tú |   |
| Việt |   |
| Phường |   |


### Tuần 13 (14–20/03/2027) – Deadline: Thứ Bảy, 20/03/2027
**Giai đoạn:** Tích hợp cuối, kiểm thử toàn diện và hoàn thiện tài liệu.

| Thành viên | Công việc cần làm trong tuần |
|---|---|
| Long |   |
| Thọ |   |
| Tú |   |
| Việt |   |
| Phường |   |