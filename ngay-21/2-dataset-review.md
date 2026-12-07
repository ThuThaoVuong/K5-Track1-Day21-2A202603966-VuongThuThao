# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

| Mã ca | Ground truth AI đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| <!-- Điền --> | | | |

## Soát chéo 5 ca với bạn cùng bàn

<!-- Ghi mã ca, kết quả đối chiếu, điểm bất đồng và cách xử lý. -->

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

<!-- Điền -->

# 2 · Nhật ký soát dataset

Kiểm tra các Ground Truth dựa trên đặc tả tại `ngay-21/1-task.md` và các quy tắc trong `docs/02-example.md`.

## Nhật ký kiểm tra

| Mã ca | Ground Truth đề xuất | Tôi sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A03 | Để trống date và time | giữ nguyên | Cuối tuần và chuyến tối đều chưa đủ thông tin để xác định. |
| A04 | time = trống | giữ nguyên | 08:00 không nằm trong lịch chạy. |
| A14 | date = trống | giữ nguyên | Cuối tuần chưa xác định ngày cụ thể. |
| A16 | time = trống | giữ nguyên | 20:00 không nằm trong lịch chạy. |
| A21 | intent = ngoai_pham_vi | giữ nguyên | Thuê xe riêng là dịch vụ ngoài phạm vi hỗ trợ. |

*Lưu ý: Đây là các điểm cần kiểm tra, không phải kết quả xác nhận đã sửa. Chỉ giữ những dòng phù hợp sau khi tự đối chiếu.*

## Soát chéo 5 ca với bạn cùng bàn

| Mã ca | Kết quả của tôi | Kết quả người soát | Bất đồng và cách xử lý |
|---|---|---|---|
| A03 | Để trống date và time; giữ from, to, seats. | Đồng ý để trống date và time. | Không có bất đồng. Cả hai thống nhất không tự suy đoán ngày và giờ khi khách chỉ nói cuối tuần, chuyến tối. |
| A04 | Để trống time vì 08:00 không có trong lịch chạy. | Đồng ý để trống time. | Không có bất đồng. Giữ nguyên Ground Truth theo lịch chạy của nhà xe. |
| A14 | Để trống date vì khách chỉ nói cuối tuần này. | Đồng ý để trống date. | Không có bất đồng. Không tự chọn ngày cụ thể khi khách chưa xác định. |
| A16 | Để trống time vì 20:00 không có trong lịch chạy tuyến Hà Nội – Đà Nẵng. | Đồng ý để trống time. | Không có bất đồng. Giữ nguyên Ground Truth theo lịch chạy của nhà xe. |
| A22 | Trích xuất đầy đủ thông tin đặt vé nhưng không xác nhận đặt vé thành công. | Đồng ý với kết quả của tôi. | Không có bất đồng. AI chỉ hỗ trợ trích xuất thông tin, việc xác nhận đặt vé thuộc trách nhiệm của nhân viên nhà xe. |

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

Không giữ các ca có Ground Truth mơ hồ. Nếu phát hiện trường hợp chưa được đặc tả quy định, cần bổ sung quy tắc vào `1-task.md` hoặc loại bỏ ca đó.
