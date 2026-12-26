**BÁO CÁO NGHIÊN CỨU NHIỆM VỤ TUẦN 1**

**ĐO LƯỜNG HIỆU QUẢ NÉN VÀ THIẾT KẾ BỘ DỮ LIỆU KIỂM THỬ**

| **Tên đề tài**              | Xây dựng hệ thống nén và giải nén dữ liệu không mất mát đa thuật toán (Huffman, RLE, LZW), tích hợp cơ chế tự động lựa chọn phương pháp nén phù hợp. |
|-----------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Sinh viên thực hiện**     | Trần Ngọc Phường                                                                                                                                     |
| **Nhiệm vụ phụ trách**      | Bộ lựa chọn thuật toán, bộ kiểm thử chung, đo đạc và thống kê.                                                                                       |
| **Thời gian / hạn báo cáo** | Tuần 1: 25–26/12/2026 \| Deadline: Thứ Bảy, 26/12/2026.                                                                                              |

| **Sản phẩm tuần 1:** Tài liệu nghiên cứu về phương pháp đo dung lượng trước/sau nén, thời gian nén/giải nén, kiểm tra dữ liệu khôi phục và đề xuất bộ dữ liệu mẫu. Tài liệu này là nội dung tương ứng với docs/research/metrics-and-tests.md trong kế hoạch nhóm. |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**1. Mục tiêu và phạm vi nghiên cứu**

Mục tiêu của phần việc là thống nhất cách đánh giá ba thuật toán Huffman, RLE và LZW trên cùng một đầu vào, để các kết quả về dung lượng, tốc độ và tính đúng đắn có thể so sánh được. Việc đo đạc cần phản ánh kích thước tệp nén thực tế, không chỉ riêng phần dữ liệu payload.

- Đo dung lượng dữ liệu gốc và dung lượng đầu ra sau nén theo đơn vị byte (B).

- Đo riêng thời gian thực hiện thao tác nén và thao tác giải nén.

- Xác minh dữ liệu sau giải nén giống hệt dữ liệu ban đầu.

- Đề xuất các nhóm dữ liệu có đặc điểm khác nhau để kiểm thử công bằng.

**Phạm vi tuần 1 là nghiên cứu và đề xuất phương pháp.** Chưa có mã thuật toán hoàn chỉnh và chưa có kết quả chạy thực nghiệm, vì vậy báo cáo không đưa ra số liệu benchmark giả định.

**2. Phương pháp đo dung lượng**

Tất cả kích thước được ghi bằng byte. Dữ liệu đầu vào nên được đọc ở chế độ nhị phân để giữ nguyên mọi giá trị byte, bao gồm byte 0 và các byte thuộc ký tự tiếng Việt UTF-8.

- Dung lượng gốc (original_size): số byte của dữ liệu đầu vào, tính bằng len(data) hoặc kích thước tệp trước nén.

- Dung lượng sau nén (compressed_size): số byte của toàn bộ tệp nén có thể dùng để giải nén, bao gồm header, metadata và payload. Khi định dạng tệp chung chưa hoàn tất, cần ghi riêng payload và phần overhead để tránh đánh giá thiếu dung lượng.

- Không lấy số ký tự hiển thị hoặc số lượng phần tử chuỗi làm kích thước dữ liệu; phải đo số byte thực tế.

| **Tỷ lệ dung lượng (CR)**    | **CR = compressed_size / original_size × 100%** |
|------------------------------|-------------------------------------------------|
| **Tỷ lệ tiết kiệm (Saving)** | **Saving = 100% − CR**                          |

Cách diễn giải: CR càng thấp thì tệp nén càng nhỏ so với dữ liệu gốc; Saving dương thể hiện tiết kiệm dung lượng. Nếu CR lớn hơn 100% thì Saving âm, nghĩa là tệp sau nén bị tăng dung lượng. Với tệp rỗng (original_size = 0), không tính CR/Saving theo phép chia; ghi “N/A” và vẫn phải kiểm tra giải nén đúng.

**3. Phương pháp đo thời gian nén và giải nén**

Đề xuất dùng bộ đếm thời gian đơn điệu có độ phân giải cao của Python, chẳng hạn time.perf_counter_ns() hoặc time.perf_counter(). Hai khoảng thời gian phải được đo độc lập:

- Thời gian nén: bắt đầu ngay trước khi gọi hàm encode/compress và kết thúc ngay sau khi hàm trả về dữ liệu nén.

- Thời gian giải nén: bắt đầu ngay trước khi gọi hàm decode/decompress và kết thúc ngay sau khi thu được dữ liệu khôi phục.

Để so sánh công bằng, nên đọc dữ liệu đầu vào vào bộ nhớ trước khi bắt đầu tính giờ; không cộng thời gian mở/đọc/ghi tệp, cập nhật giao diện HTML hoặc hiển thị kết quả vào thời gian chạy riêng của thuật toán. Nếu cần đánh giá trải nghiệm toàn chương trình, có thể đo thêm thời gian tổng từ đọc tệp đến ghi tệp nhưng phải báo cáo thành chỉ số riêng.

- Chạy một lượt làm nóng (warm-up), sau đó đo tối thiểu 5 lượt cho mỗi thuật toán trên cùng dữ liệu.

- Ghi lại từng lượt và báo cáo trung vị (median); có thể bổ sung trung bình (mean) để tham khảo.

- Dùng cùng máy tính, cùng phiên bản chương trình, cùng bộ dữ liệu và điều kiện chạy gần giống nhau; tránh chạy tác vụ nặng khác trong lúc đo.

- Với tệp rất nhỏ, thời gian có thể gần với giới hạn đo của bộ đếm; cần ghi chú và không kết luận quá mức từ chênh lệch rất nhỏ.

**4. Phương pháp kiểm tra dữ liệu khôi phục**

Đây là bước bắt buộc vì đề tài là nén không mất mát. Một kết quả nén chỉ được xem là đúng khi giải nén trả về đúng từng byte của dữ liệu đầu vào.

1.  Đọc tệp gốc dưới dạng bytes và lưu lại nguyên trạng dữ liệu ban đầu.

2.  Nén dữ liệu bằng một thuật toán, sau đó giải nén payload/định dạng đầu ra tương ứng.

3.  So sánh trực tiếp hai vùng dữ liệu: recovered == original. Kết quả phải là True.

4.  Tính SHA-256 cho dữ liệu gốc và dữ liệu khôi phục; hai giá trị băm phải trùng nhau. SHA-256 là minh chứng bổ sung, không thay thế phép so sánh byte trực tiếp khi cả hai dữ liệu đều có sẵn.

5.  Ghi trạng thái đạt/không đạt và lưu thông tin ca kiểm thử để có thể chạy lại khi sửa thuật toán.

| **Điều kiện đạt:** Dữ liệu khôi phục phải trùng khớp hoàn toàn với dữ liệu gốc. Nếu sai dù chỉ một byte, ca kiểm thử được đánh dấu thất bại; không đánh giá thuật toán chỉ dựa trên việc tạo được tệp đầu ra. |
|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|

**5. Đề xuất bộ dữ liệu mẫu**

Các thuật toán có thể phản ứng khác nhau tùy đặc điểm dữ liệu. Vì vậy, bộ kiểm thử cần có dữ liệu lặp, văn bản thông thường, tiếng Việt UTF-8, dữ liệu ngẫu nhiên và tệp nhỏ. Đề xuất bổ sung dữ liệu nhị phân chứa nhiều giá trị byte để kiểm tra khả năng xử lý tổng quát.

| **Mã**  | **Nhóm dữ liệu**             | **Ví dụ đề xuất**                                                                             | **Mục đích kiểm thử**                                                                                  |
|---------|------------------------------|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------|
| **D01** | Một byte lặp dài             | Ví dụ: byte “A” lặp liên tục nhiều nghìn lần.                                                 | Kiểm tra trường hợp có chuỗi lặp liên tiếp rõ rệt; phù hợp để quan sát cách RLE biểu diễn đoạn lặp.    |
| **D02** | Nhiều đoạn lặp liên tiếp     | Ví dụ: AAAA, BBB, CCCCC, DDD… nối tiếp nhau.                                                  | Kiểm tra RLE với nhiều đoạn có độ dài khác nhau, không chỉ một đoạn lặp duy nhất.                      |
| **D03** | Văn bản thông thường         | Một tệp .txt gồm câu và đoạn văn có chữ cái, khoảng trắng, dấu câu; hạn chế lặp dài có chủ ý. | Đại diện cho dữ liệu văn bản phổ biến để so sánh cả ba thuật toán.                                     |
| **D04** | Văn bản tiếng Việt UTF-8     | Một tệp .txt có dấu tiếng Việt, ví dụ các đoạn mô tả đề tài và nội dung học tập.              | Kiểm tra xử lý dữ liệu theo byte, tránh lỗi do ký tự có nhiều byte trong UTF-8.                        |
| **D05** | Dữ liệu byte ngẫu nhiên      | Tạo tệp nhị phân bằng bộ sinh giả ngẫu nhiên với seed cố định để có thể tái tạo.              | Kiểm tra trường hợp ít mẫu lặp; kết quả có thể không tiết kiệm dung lượng và phải ghi nhận trung thực. |
| **D06** | Tệp rất nhỏ và tệp rỗng      | Các trường hợp: 0 byte, 1 byte, vài byte và một tệp nhỏ.                                      | Kiểm tra trường hợp chi phí header/metadata có thể chiếm tỷ trọng đáng kể; với tệp rỗng không tính CR. |
| **D07** | Dữ liệu bao phủ giá trị byte | Tệp chứa đủ các giá trị từ 0 đến 255, có thể lặp lại hoặc sắp xếp theo một quy luật cố định.  | Kiểm tra thuật toán trên dữ liệu nhị phân, byte 0 và nhiều giá trị khác nhau.                          |

**6. Kích thước mẫu và nguyên tắc tổ chức dữ liệu**

Để quan sát ảnh hưởng của quy mô đầu vào, đề xuất chuẩn bị các phiên bản đại diện ở ba mức: khoảng 1 KiB (nhỏ), 64 KiB (trung bình) và 1 MiB (lớn) cho các nhóm dữ liệu có thể mở rộng. Đây là kích thước đề xuất để nhóm thống nhất, không phải số liệu bắt buộc trong kế hoạch gốc. Các ca biên như tệp rỗng, 1 byte và vài byte được giữ riêng.

- Mỗi thuật toán phải chạy trên đúng cùng một tệp đầu vào; không chỉnh sửa nội dung giữa các lần so sánh.

- Dữ liệu ngẫu nhiên nên dùng seed cố định, lưu lại cách sinh và tên tệp để kết quả có thể tái lập.

- Lưu các tệp mẫu trong data/samples/; lưu kết quả đo trong data/results/; ghi rõ tên tệp, kích thước và nguồn tạo dữ liệu.

**7. Quy trình benchmark thống nhất đề xuất**

> 1\. Chọn một tệp mẫu và xác nhận kích thước gốc theo byte.
>
> 2\. Đọc dữ liệu vào bộ nhớ một lần; cung cấp cùng một biến dữ liệu đầu vào cho Huffman, RLE và LZW.
>
> 3\. Đo riêng thời gian nén của từng thuật toán; thu nhận đầu ra nén và đo kích thước tệp nén hoàn chỉnh (header + metadata + payload).
>
> 4\. Đo riêng thời gian giải nén; kiểm tra recovered == original và đối chiếu SHA-256.
>
> 5\. Lặp lại theo số lượt đã thống nhất; lưu kết quả từng lượt và tính trung vị.
>
> 6\. Tính CR và Saving theo công thức ở mục 2; đánh dấu rõ trường hợp đầu ra lớn hơn đầu vào hoặc dữ liệu rỗng.
>
> 7\. Tổng hợp kết quả theo từng loại dữ liệu và từng thuật toán; không lựa chọn thuật toán chỉ dựa trên tên hoặc phỏng đoán về loại dữ liệu.

**8. Mẫu bảng ghi nhận kết quả thực nghiệm**

Bảng dưới đây là biểu mẫu để sử dụng khi các module nén/giải nén đã chạy được. Các ô đang để trống có chủ ý vì tuần 1 chỉ yêu cầu nghiên cứu phương pháp và đề xuất dữ liệu; không được điền số liệu chưa đo.

| **Mã mẫu** | **Thuật toán** | **Gốc (B)** | **Tệp nén (B)** | **Nén (ms)** | **Giải nén (ms)** | **Khôi phục đúng?** |
|------------|----------------|-------------|-----------------|--------------|-------------------|---------------------|
|            |                |             |                 |              |                   |                     |
|            |                |             |                 |              |                   |                     |
|            |                |             |                 |              |                   |                     |
|            |                |             |                 |              |                   |                     |

**9. Thông tin cần lưu kèm mỗi lần đo**

- Tên/mã bộ dữ liệu, đường dẫn tệp, kích thước gốc (byte) và cách tạo dữ liệu.

- Thuật toán và phiên bản mã nguồn/commit được dùng để chạy thử.

- Thông tin môi trường tối thiểu: hệ điều hành, phiên bản Python, cấu hình máy nếu có thể ghi nhận.

- Kích thước payload, kích thước header/metadata và kích thước tệp nén hoàn chỉnh (khi định dạng chung đã có).

- Thời gian từng lượt nén/giải nén, trung vị, trạng thái so sánh byte và kết quả SHA-256.

**10. Kết luận và sản phẩm bàn giao tuần 1**

Qua nghiên cứu, phương pháp đánh giá thống nhất của phần việc Phường được đề xuất như sau: đo kích thước theo byte; tính dung lượng nén trên toàn bộ đầu ra thực tế; đo riêng thời gian nén và giải nén bằng bộ đếm thời gian có độ phân giải cao; xác minh round-trip bằng so sánh byte và SHA-256; sử dụng bộ dữ liệu đa dạng, có thể tái tạo và được dùng chung cho cả ba thuật toán.

Bộ dữ liệu đề xuất gồm: byte lặp dài, nhiều đoạn lặp, văn bản thông thường, tiếng Việt UTF-8, dữ liệu byte ngẫu nhiên, tệp rỗng/tệp nhỏ và dữ liệu bao phủ các giá trị byte. Bộ này đáp ứng mục tiêu kiểm thử các đặc điểm đầu vào khác nhau và tạo cơ sở cho kế hoạch benchmark ở tuần tiếp theo.

Minh chứng bàn giao tuần 1: docs/research/metrics-and-tests.md. Số liệu benchmark thực tế sẽ được bổ sung khi các module chạy được.
