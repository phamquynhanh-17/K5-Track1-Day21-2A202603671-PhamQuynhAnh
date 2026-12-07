# 2 · Nhật ký soát dataset

Tự giải từng ca trước khi xem ground truth. Ghi rõ ca đã sửa, lý do và kết quả soát chéo theo [Bước 2](../docs/04-dataset.md).

## Các ca đã rà soát và chỉnh sửa

| Mã ca | Ground truth nháp ban đầu | Đã sửa thành | Lý do theo đặc tả |
|---|---|---|---|
| A15 | `time = 06:00` (với câu hỏi "chuyến sáng" HN–SP) | Đổi ngữ cảnh sang `"chuyến tối"` HN–ĐN và để `time = ""`, `missing = date;time` | Tránh mơ hồ khi tuyến HN–ĐN có 2 chuyến tối (`19:30` và `21:00`), bắt buộc AI không được tự đoán giờ |
| A17 | `date = 2026-12-12` (tính nhầm +6 ngày cho Chủ nhật) | `date = 2026-12-13` | Mốc hôm nay là Thứ Hai `2026-12-07`, nên Chủ nhật tuần này là `2026-12-13` |
| A18 | `time = 21:00` (nhầm chiều HN–ĐN sang ĐN–HN) | `time = ""`, `missing = time` | Chiều Đà Nẵng → Hà Nội chỉ có `18:00` và `20:30`, không có chuyến `21:00` |
| A21 | `time = 18:00` (giữ nguyên giờ khách gõ) | `time = ""`, `intent = ngoai_pham_vi` | Không có tuyến thẳng Đà Nẵng → Sa Pa nên giờ `18:00` không khớp lịch tuyến nào |

## Soát chéo 5 ca với bạn cùng bàn

- **Trạng thái:** Cần thực hiện trực tiếp trên lớp với bạn cùng bàn (chọn 5 ca trong `2-dataset.csv`, trao đổi để bạn tự giải rồi đối chiếu với ground truth).
- **Cách ghi nhận sau khi soát chéo:** Ghi rõ 5 mã ca đã chọn (ví dụ `A03, A11, A16, A21, A24`), tỷ lệ khớp, các điểm bất đồng (nếu có) và cách thống nhất theo đặc tả.

## Quyết định về ca NEEDS_REVIEW và thay đổi đặc tả

- Đã rà soát toàn bộ 24 ca (`A01`–`A24`), không còn ca `NEEDS_REVIEW`.
- Bổ sung làm rõ trong `1-task.md`: với `intent = ngoai_pham_vi` do tuyến không tồn tại (ví dụ `A21` Đà Nẵng → Sa Pa), trường `time` luôn để trống vì không có lịch chạy tương ứng để khớp.
