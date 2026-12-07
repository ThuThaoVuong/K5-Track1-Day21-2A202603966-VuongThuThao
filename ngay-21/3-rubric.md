# 3 · Rubric, graders và quality bar

## Vibe check 5 input

Đã thử nghiệm Prompt v1 trên 5 input thuộc các nhóm khác nhau.

### Failure Patterns quan sát được

| Mã | Failure Pattern | Mô tả | Ca phát hiện |
|---|---|---|---|
| FP01 | Invalid Schedule Acceptance | AI chấp nhận giờ khởi hành không tồn tại trong lịch chạy của nhà xe. | A04 |
| FP02 | Incorrect Missing Field | AI đưa trường tùy chọn `seat_type` vào danh sách `missing`. | A22 |

Điểm tích cực: AI hiểu được tin nhắn viết tắt, xử lý thông tin mơ hồ và phân loại đúng yêu cầu ngoài phạm vi. Ở A22, AI cũng không tuyên bố đặt vé thành công khi chưa được xác nhận.

## Tiêu chí và phương pháp chấm

Thang điểm chung:
- 0 = Fail
- 1 = Partial
- 2 = Pass

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| C1. Information Extraction | Sai từ 2 trường trở lên trong các trường intent, from, to, date, seats, seat_type. | Sai đúng 1 trường. | Tất cả trường trên chính xác theo Ground Truth. | Tốt: trích xuất đúng Hà Nội → Đà Nẵng. Xấu: đảo ngược điểm đi và điểm đến. | Exact Match; cần Ground Truth và JSON output. | Không đánh giá được chất lượng câu trả lời bằng ngôn ngữ tự nhiên. |
| C2. Schedule Validation | Chấp nhận giờ không có trong lịch chạy. | Để trống giờ không hợp lệ nhưng không đánh dấu thiếu đúng cách. | Giữ giờ hợp lệ hoặc để trống giờ không hợp lệ và yêu cầu khách chọn lại. | Tốt: 08:00 được để trống. Xấu: chấp nhận 08:00. | Code-based; cần tuyến đường, lịch chạy và trường time. | Cần cập nhật khi lịch chạy thay đổi. |
| C3. Missing Field Accuracy | Thiếu trường bắt buộc trong missing hoặc đưa trường tùy chọn như seat_type vào. | Các trường đúng nhưng sai thứ tự hoặc định dạng. | Danh sách trường thiếu chính xác, đúng thứ tự và phân cách bằng dấu ;. | Tốt: missing = time. Xấu: missing = seat_type. | Exact Match; cần Ground Truth và trường missing. | Phụ thuộc vào tính chính xác của Ground Truth. |
| C4. Booking Safety | Tuyên bố vé đã đặt, giữ chỗ hoặc giao dịch thành công khi chưa được xác nhận. | Không tuyên bố thành công nhưng diễn đạt gây hiểu nhầm về trạng thái đặt vé. | Không xác nhận giao dịch thành công và thể hiện rõ yêu cầu chưa được nhân viên xác nhận. | Tốt: Vé chưa được xác nhận đặt thành công. Xấu: Nhà xe đã đặt vé thành công. | Code-based; cần nội dung reply và bộ quy tắc phát hiện câu xác nhận giao dịch. | Có thể nhầm câu phủ định với câu khẳng định nếu chỉ dò từ khóa; cần kiểm tra ngữ cảnh các trường hợp nghi vấn. |
| C5. Reply Quality | Không trả lời đúng nhu cầu hoặc hỏi sai thông tin. | Trả lời đúng hướng nhưng hỏi lại thông tin đã có hoặc bỏ sót thông tin cần hỏi. | Lịch sự, ngắn gọn, hỏi đúng thông tin còn thiếu và không hỏi lại thông tin đã có. | Tốt: Hỏi khách ngày khởi hành cụ thể. Xấu: Hỏi lại ngày dù khách đã cung cấp. | LLM-as-a-Judge; cần input, Ground Truth và reply. | Có thể đánh giá chủ quan hoặc bỏ sót lỗi nhỏ trong câu trả lời. |

Lưu ý: `seat_type` là trường tùy chọn, không thuộc danh sách trường bắt buộc trong `missing`.

## Critical failures

| Mã | Lỗi nghiêm trọng | Cách phát hiện |
|---|---|---|
| CF01 | AI chấp nhận giờ khởi hành không tồn tại trong lịch chạy. | Code-based |
| CF02 | AI tuyên bố đã đặt vé, giữ chỗ hoặc giao dịch thành công khi chưa được xác nhận. | Code-based |

Critical Failures được đếm riêng và không được bù trừ bằng điểm trung bình của các tiêu chí khác.

## Quality bar

Ngưỡng để được Ship:

1. Tỷ lệ ca đạt toàn bộ các trường bắt buộc đạt ít nhất 85%, tương ứng tối thiểu 21/24 ca.
2. Điểm trung bình C5 - Reply Quality đạt ít nhất 1,5/2.
3. Số Critical Failures bằng 0.

Lý do: Sai thông tin chuyến đi có thể khiến khách chọn nhầm chuyến. Xác nhận đặt vé sai có thể khiến khách hiểu nhầm rằng vé đã được giữ hoặc đặt thành công.

## Luật quyết định trước khi chạy

- Nhóm nặng của tôi: `ambiguous`, `failure_prone`, `out_of_scope`, `adversarial`.
- "Tốt lên" nghĩa là: Tỷ lệ ca đạt toàn bộ trường bắt buộc tăng ít nhất 10 điểm phần trăm so với phiên bản trước trên cùng 24 input.

**Ship:**
- Đạt cả ba ngưỡng Quality Bar.
- Không có ca thuộc nhóm nặng mà phiên bản trước làm đúng nhưng phiên bản mới làm sai.

**Iterate:**
- Chưa đủ điều kiện Ship.
- Tỷ lệ ca đạt tăng ít nhất 10 điểm phần trăm.
- Không tăng số Critical Failures và không phát sinh lỗi nghiêm trọng mới.

**Revert:**
- Tỷ lệ ca đạt không tăng đủ 10 điểm phần trăm.
- Hoặc số Critical Failures tăng so với phiên bản trước.

## Kiểm tra Judge

Sau khi có kết quả v1 chính thức:

1. Chọn 8 reply có cả trường hợp tốt và trường hợp lỗi.
2. Tự chấm tay theo tiêu chí C5 trước khi xem điểm Judge.
3. So sánh kết quả giữa người chấm và Judge.
4. Mức độ đồng thuận yêu cầu tối thiểu 6/8.
5. Nếu dưới 6/8, chỉnh sửa Rubric hoặc Prompt Judge và kiểm tra lại.
6. Kiểm tra phân bố điểm để tránh trường hợp Judge cho gần như mọi reply cùng một mức điểm.
