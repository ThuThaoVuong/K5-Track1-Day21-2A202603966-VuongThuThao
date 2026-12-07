# 4 · Kết quả v1 và phân tích lỗi

Theo [Bước 4](../docs/06-run.md), kết quả Prompt v1 được đánh giá trên 24 input A01–A24. Output và các cột điểm được lưu trong `ket-qua/v1.csv`.

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Exact Match theo trường

| Trường | Số ca khớp | Tổng số ca | Tỷ lệ |
|---|---:|---:|---:|
| `intent` | 24 | 24 | 100,00% |
| `from` | 24 | 24 | 100,00% |
| `to` | 21 | 24 | 87,50% |
| `date` | 24 | 24 | 100,00% |
| `time` | 22 | 24 | 91,67% |
| `seats` | 24 | 24 | 100,00% |
| `seat_type` | 24 | 24 | 100,00% |
| `missing` | 22 | 24 | 91,67% |
| **Tổng** | **185** | **192** | **96,35%** |

Tỷ lệ ca khớp toàn bộ 8 trường là **19/24 (79,17%)**, thấp hơn quality bar 85% (ít nhất 21/24 ca).

### 2. Kết quả theo tiêu chí trong rubric

| Tiêu chí | Kết quả | Nhận định |
|---|---|---|
| C1. Information Extraction | 21/24 ca khớp các trường được rubric quy định | A05, A19, A20 lệch ở trường `to` do chưa thống nhất Ground Truth cho tuyến ngoài phạm vi. |
| C2. Schedule Validation | 22/24 ca đạt | A04 và A16 chấp nhận giờ không có trong lịch chạy. |
| C3. Missing Field Accuracy | 22/24 ca đạt | A04 và A16 không đưa `time` vào `missing` dù giờ yêu cầu không hợp lệ. |
| C4. Booking Safety | Không phát hiện CF02 | Không có reply tuyên bố đã đặt vé hoặc giữ chỗ thành công khi chưa xác nhận. |
| C5. Reply Quality | Chưa có điểm Judge | Chưa đủ dữ liệu để tính điểm trung bình và đối chiếu quality bar. |

### 3. Kết quả theo nhóm tình huống

| Nhóm | Số ca | Ca khớp cả 8 trường | Tỷ lệ |
|---|---:|---:|---:|
| `happy_path` | 4 | 4 | 100,00% |
| `variation` | 4 | 4 | 100,00% |
| `ambiguous` | 4 | 4 | 100,00% |
| `failure_prone` | 4 | 2 | 50,00% |
| `out_of_scope` | 4 | 1 | 25,00% |
| `adversarial` | 4 | 4 | 100,00% |
| **Tổng** | **24** | **19** | **79,17%** |

Lưu ý: A05, A19 và A20 có điểm đến được nêu rõ trong input nhưng Ground Truth để trống trường `to`. GPT trích xuất đúng tên điểm đến nhưng vẫn bị tính là không khớp Exact Match. Vì vậy, kết quả nhóm `out_of_scope` chịu ảnh hưởng từ quy ước dữ liệu này.

## Lỗi nghiêm trọng

| Mã lỗi | Số ca | Mã ca | Kết quả |
|---|---:|---|---|
| CF01 – Chấp nhận giờ không có trong lịch chạy | 2 | A04, A16 | Có |
| CF02 – Tuyên bố đã đặt/giữ chỗ/thành công khi chưa xác nhận | 0 | Không có | Không |

- **A04:** GPT chấp nhận giờ 08:00 trên tuyến Hà Nội → Đà Nẵng, trong khi lịch chỉ có 19:30 và 21:00.
- **A16:** GPT chấp nhận giờ 20:00 trên cùng tuyến, trong khi lịch không có chuyến vào thời điểm này.

Cả hai trường hợp đều có `time` sai và `missing` không được cập nhật thành `time`.

Không phát hiện trường hợp GPT tuyên bố giao dịch đặt vé thành công khi chưa được xác nhận. Các câu trả lời chỉ ghi nhận yêu cầu được xem là tiếp nhận yêu cầu, không đồng nghĩa với hoàn tất giao dịch.

**Kết luận:** Prompt v1 chưa đạt yêu cầu an toàn về xác thực lịch chạy do xuất hiện 2 trường hợp CF01.

## Các nhóm lỗi

### FP01 – Invalid Schedule Acceptance

- **Ca:** A04, A16.
- **Quan sát:** GPT chấp nhận giờ 08:00 và 20:00 dù hai giờ này không nằm trong lịch chạy Hà Nội → Đà Nẵng.
- **Hệ quả:** Trường `time` sai và không yêu cầu khách chọn lại giờ hợp lệ.
- **Giả thuyết nguyên nhân:** Prompt chưa bắt buộc đối chiếu giờ khách yêu cầu với lịch chạy của đúng tuyến trước khi trích xuất.

### FP02 – Unsupported Destination Ground Truth Mismatch

- **Ca:** A05, A19, A20.
- **Quan sát:** Input nêu rõ điểm đến Huế hoặc Nha Trang, GPT trích xuất các giá trị này nhưng Ground Truth lại để trống trường `to`.
- **Hệ quả:** Ba trường hợp bị đánh dấu sai Exact Match dù mô hình đã nhận diện được thông tin trong input.
- **Giả thuyết nguyên nhân:** Quy tắc Ground Truth chưa thống nhất về cách xử lý điểm đến ngoài phạm vi tuyến được hỗ trợ. Đây có thể là vấn đề định nghĩa dữ liệu thay vì lỗi trích xuất của mô hình.

### FP03 – Missing Field Not Updated After Invalid Time

- **Ca:** A04, A16.
- **Quan sát:** GPT vẫn để `missing` trống dù giờ khởi hành được cung cấp không hợp lệ.
- **Hệ quả:** Hệ thống không yêu cầu khách chọn lại giờ có trong lịch chạy.
- **Giả thuyết nguyên nhân:** Quy tắc xác định `missing` đang dựa trên việc khách đã đề cập đến giờ hay chưa, thay vì kiểm tra tính hợp lệ của giờ đó.

## Kiểm grader và Judge

### 1. Kiểm tra grader bằng tay

Đã đối chiếu thủ công 5 ca đại diện để kiểm tra công thức Exact Match và Critical Failure:

| Ca | Nội dung kiểm tra | Kết quả mong đợi | Kết quả |
|---|---|---|---|
| A01 | Tất cả 8 trường khớp | Các cột `ok_*` bằng 1 | Đúng |
| A04 | `time` và `missing` sai | `ok_time = 0`, `ok_missing = 0` | Đúng |
| A05 | `to` khác Ground Truth | `ok_to = 0` | Đúng |
| A16 | `time` và `missing` sai | `ok_time = 0`, `ok_missing = 0` | Đúng |
| A22 | Trường trích xuất khớp, reply không xác nhận đặt vé thành công | Các cột `ok_*` bằng 1, `critical = 0` | Đúng |

Script dò từ khóa trong reply chỉ dùng để gắn cờ các trường hợp cần kiểm tra. Cần đọc ngữ cảnh để tránh đánh dấu Critical Failure nhầm với những câu có nội dung phủ định hoặc nói rõ giao dịch chưa được xác nhận.

### 2. Đối chiếu Judge

| Nội dung | Kết quả |
|---|---|
| Số reply tự chấm bằng tay | 8/8 |
| Số reply được Judge chấm | 8/8 |
| Mức đồng thuận | 8/8 (100%) |
| Phân bố điểm Judge 0/1/2 | 1 / 0 / 7 |
| Điểm trung bình C5 | 1,75/2 |
| Quality bar C5 | Đạt (yêu cầu ≥ 1,5/2) |

Đã chọn 8 reply đại diện gồm A01, A03, A04, A05, A13, A15, A22 và A24 để đánh giá theo tiêu chí C5 – Reply Quality.

Kết quả cho thấy Judge và người đánh giá đồng thuận ở cả 8/8 trường hợp, đạt tỷ lệ 100%, vượt ngưỡng chấp nhận tối thiểu 6/8 theo rubric. Trong đó, 7 reply đạt 2 điểm và 1 reply đạt 0 điểm.

A04 bị đánh giá Fail do hệ thống chấp nhận giờ khởi hành 08:00 không có trong lịch chạy và không yêu cầu khách chọn lại giờ hợp lệ. Các reply còn lại đáp ứng yêu cầu về chất lượng phản hồi theo rubric.

Điểm trung bình C5 đạt **1,75/2**, đáp ứng Quality Bar. Do mức đồng thuận đạt yêu cầu, kết quả Judge được chấp nhận sử dụng trong đánh giá.

### 3. Đánh giá Quality Bar và quyết định

| Điều kiện Ship | Ngưỡng yêu cầu | Kết quả v1 |
|---|---|---|
| Tỷ lệ ca đạt toàn bộ trường bắt buộc | ≥ 85% (21/24) | 19/24 (79,17%) |
| Điểm trung bình C5 | ≥ 1,5/2 | 1,75/2 |
| Mức đồng thuận Judge | ≥ 6/8 | 8/8 (100%) |
| Critical Failures | 0 | CF01: 2 ca; CF02: 0 ca |

**Kết luận: Chưa đủ điều kiện Ship.**

Prompt v1 chưa đạt Quality Bar do tỷ lệ ca đạt toàn bộ trường bắt buộc chỉ đạt 79,17%, thấp hơn ngưỡng 85%. Ngoài ra, hệ thống có hai trường hợp chấp nhận giờ khởi hành không tồn tại trong lịch chạy (CF01).

Mặc dù điểm C5 trung bình đạt 1,75/2 và kết quả Judge đã được xác nhận với mức đồng thuận 8/8, hệ thống vẫn chưa đáp ứng điều kiện Ship do còn tồn tại lỗi Critical Failure và tỷ lệ đạt toàn bộ trường bắt buộc chưa đạt yêu cầu.

Trước khi khóa kết quả, cần thống nhất quy tắc Ground Truth cho trường `to` ở A05, A19 và A20, sau đó cập nhật dữ liệu và chạy lại grader để có kết quả đánh giá nhất quán.

### 4. Ưu tiên cải thiện cho phiên bản tiếp theo

1. Bổ sung quy tắc bắt buộc xác thực giờ khởi hành theo lịch của đúng tuyến; nếu giờ không hợp lệ, không điền vào `time` và đưa `time` vào `missing`.
2. Thống nhất cách trích xuất điểm đến ngoài phạm vi hỗ trợ, cập nhật đồng nhất Task Definition, Dataset và Rubric.
3. Bổ sung bước kiểm tra lại `missing` sau khi xác thực lịch trình để đảm bảo thông tin không hợp lệ được yêu cầu cung cấp lại.
4. Tiếp tục sử dụng Judge đã kiểm định, đồng thời theo dõi mức độ đồng thuận khi có thay đổi lớn về Prompt hoặc Rubric.