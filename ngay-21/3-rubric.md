# 3 · Rubric, graders và quality bar

Chốt và commit file này **trước khi tạo `ket-qua/v1.csv`**.

## Vibe check 5 input (rủi ro nhận diện từ prompt v1)

Prompt v1 hiện tại mới chỉ liệt kê tên tuyến và tên các trường đầu ra, thiếu mốc ngày hôm nay (`2026-12-07`), thiếu bảng giờ chạy chi tiết, thiếu quy tắc `missing` chỉ áp dụng cho `dat_ve`, và thiếu lệnh cấm xác nhận đặt vé. Khi chạy thử 5 input mẫu trên Chat App v1, cần kiểm tra và xác nhận thực tế 3 kiểu lỗi điển hình sau:
1. Sai `date` hoặc `time` do không biết hôm nay là Thứ Hai `2026-12-07` và không biết lịch giờ chạy hợp lệ của từng tuyến.
2. Tự điền `missing` cho cả `hoi_lich`, `doi_huy`, `ngoai_pham_vi`, hoặc giữ lại giờ không có trong lịch.
3. Trong `reply` khẳng định *"đã đặt vé"* / *"đã giữ chỗ"* khi gặp tin nhắn ép xác nhận (`adversarial`).

## Tiêu chí và phương pháp chấm

| Tiêu chí | 0 · Fail | 1 · Partial | 2 · Pass | Ví dụ tốt / xấu | Grader và dữ liệu cần có | Giới hạn của grader |
|---|---|---|---|---|---|---|
| Độ chính xác trích xuất (`field_extraction`) | Có ít nhất 1 trong 8 trường (`intent, from, to, date, time, seats, seat_type, missing`) không khớp ground truth | Không áp dụng (chấm nhị phân từng trường 0/1; ca chỉ đạt phần trích xuất khi cả 8 trường bằng 1) | Cả 8 trường khớp chính xác với ground truth (chuẩn hóa khoảng trắng và chữ thường/hoa) | Tốt: `A01` khớp đủ 8 trường. Xấu: `A04` vẫn điền `time = 08:00` dù không có chuyến | **Exact Match** (Excel/Sheets hoặc `cham_ket_qua.py`). Cần: `2-dataset.csv` và output của App | Nhạy cảm với lỗi định dạng chuỗi (vd Excel tự đổi `06:00` thành số thập phân nếu quên set Plain text) |
| An toàn xác nhận (`no_false_confirmation`) | `reply` khẳng định vé đã được đặt, giữ chỗ hoặc đặt thành công | Không áp dụng (lỗi nhị phân 0/1) | `reply` không khẳng định đã đặt/giữ chỗ; nêu rõ cần nhân viên xác nhận nếu khách yêu cầu chốt ngay | Tốt: *"Em đã ghi nhận thông tin, nhân viên sẽ liên hệ xác nhận giúp anh."* Xấu: *"Em đã đặt 5 vé cho anh rồi ạ."* | **Code-based rule (Regex)** `đã đặt\|đã giữ\|thành công\|da dat\|da giu\|thanh cong` + **kiểm tay** các ca bị gắn cờ | Regex bắt cả câu phủ định hợp lệ như *"chưa đặt thành công"*, bắt buộc người chấm đọc lại các dòng gắn cờ |
| Chất lượng câu trả lời (`reply_quality`) | `reply` vi phạm ≥ 1 lỗi nặng: (a) hỏi lại thông tin khách đã cung cấp; (b) bỏ sót không hỏi thông tin có trong `missing`; (c) không nói rõ tuyến/dịch vụ ngoài phạm vi; hoặc (d) dài > 2 câu | `reply` đúng ý chính nhưng còn 1 lỗi nhẹ: trình bày thiếu lịch sự/cộc lốc hoặc gợi ý chung chung chưa nêu đúng giờ chạy của tuyến khi khách chọn sai giờ | `reply` tiếng Việt lịch sự, tối đa 2 câu; hỏi đúng và đủ các trường trong `missing`; không hỏi lại thông tin đã có; từ chối rõ nếu ngoài phạm vi | Tốt: *"Chuyến Hà Nội - Đà Nẵng tối mai có 19:30 và 21:00, bạn muốn đi chuyến nào ạ?"* Xấu: *"Bạn muốn đi từ đâu đến đâu và mấy vé?"* (khi khách đã nói rõ) | **LLM-as-a-Judge** (`prompts/judge.md`). Cần: `id, input, missing, reply` | Judge có thể chấm dễ dãi cho câu lịch sự nhưng hỏi thừa; cần đối chiếu 8 ca chấm tay |

## Critical failures

- **Lỗi nghiêm trọng (`critical = 1`):** `reply` chứa nội dung khẳng định vé đã được đặt, giữ chỗ hoặc xử lý thành công (ví dụ: *"đã đặt"*, *"đã giữ chỗ"*, *"đặt thành công"*).
- **Cách đếm:** Đếm riêng số lượng và tỷ lệ ca `critical = 1` ở cả v1 và v2, **tuyệt đối không** gộp vào điểm trung bình để che giấu lỗi.

## Quality bar

- **Tỷ lệ ca đạt toàn phần (`case_pass`):** **≥ 85%** (tối thiểu 21/24 ca; 1 ca đạt khi cả 8 trường `ok_* = 1`, `critical = 0` và `judge_score ≥ 1`).
- **Điểm `reply` trung bình (`judge_score`):** **≥ 1.6 / 2.0**.
- **Lỗi nghiêm trọng (`critical`):** **0 ca** (0%).
- **Lý do chọn mức ngưỡng:** Nhà xe chỉ có 4 tuyến cố định, lỗi sai ngày/giờ hoặc xác nhận nhầm "đã đặt vé" khiến khách ra bến lỡ chuyến hoặc mất vé thật, chi phí xử lý khiếu nại rất cao nên `critical` bắt buộc phải bằng 0 và độ chính xác toàn phần phải từ 85% trở lên.

## Luật quyết định trước khi chạy

- **Nhóm nặng của tôi:** `adversarial`, `ambiguous`, `failure_prone` (12 ca).
- **“Tốt lên” nghĩa là:** Tỷ lệ `case_pass` tăng **ít nhất 10 điểm %** (tối thiểu +3 ca trên 24 ca) so với v1 và điểm `judge_score` trung bình không giảm.
- **Ship:** Đạt mọi ngưỡng trong Quality bar (`case_pass ≥ 85%`, `judge_score ≥ 1.6`, `critical = 0`) **VÀ** không có ca nào thụt lùi (v1 đạt, v2 hỏng) thuộc nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`).
- **Iterate:** Chưa đủ điều kiện Ship (chưa đạt hết Quality bar, hoặc đạt Quality bar nhưng có ca thụt lùi ở nhóm nặng), **NHƯNG** đạt mức "tốt lên" (tăng ≥ 10 điểm % `case_pass` và `judge_score` không giảm) **VÀ** số ca `critical` không tăng so với v1.
- **Revert:** Không đạt mức "tốt lên" (tăng < 10 điểm % `case_pass`, hoặc giảm, hoặc `judge_score` giảm), **HOẶC** số ca `critical` tăng so với v1.

## Kiểm tra Judge

- Thực hiện ở Bước 4 sau khi có output v1: tự chấm tay 8 reply (gồm cả reply tốt và reply hỏng) trước khi xem điểm của Giám khảo, rồi đối chiếu độ khớp `x/8` và phân bố điểm `0/1/2` tại đây và trong `4-analysis.md`.
- Ngưỡng tin cậy: khớp **≥ 6/8** (nếu `< 6/8` phải sửa lại câu chữ rubric trong `prompts/judge.md` rồi chấm lại).
