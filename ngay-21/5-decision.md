# 5 · Cải thiện và quyết định

Chỉ sửa prompt một lần (`prompts/app-v2.md`) và chạy lại toàn bộ 24 ca (`A01`–`A24`) bằng cùng model và cùng cách chấm. Kết quả lưu tại [ket-qua/v2.csv](../ket-qua/v2.csv).

## Thay đổi và bằng chứng

- **Thay đổi 1 (nhắm vào Nhóm lỗi 1 — sai `missing` ở 13 ca):** Quy định rõ `missing` chỉ áp dụng khi `intent = dat_ve` và chỉ kiểm tra đúng 5 trường `from;to;date;time;seats` (loại bỏ `seat_type` khỏi `missing`), đồng thời bổ sung quy tắc `reply` hỏi đúng `missing` và cấm khẳng định *"đã đặt / đã giữ chỗ / thành công"*.
- **Thay đổi 2 (nhắm vào Nhóm lỗi 2 & 3 — giờ ngoài lịch ở 5 ca và địa điểm ngoài tuyến ở 2 ca):** Bổ sung bảng giờ chạy cố định của 4 tuyến, mốc ngày `2026-12-07`, và quy tắc để trống `from`/`to` nếu ngoài `{Hà Nội, Đà Nẵng, Sa Pa}` và để trống `time` nếu giờ không có trong lịch.
- **Trade-off đã theo dõi:** Prompt dài hơn nên cần kiểm tra regression ở các ca `happy_path` và `hoi_lich`/`doi_huy` vốn đã chạy tốt ở v1.

## So sánh v1 và v2

### 1. Theo chỉ số tổng hợp và Quality bar

| Chỉ số | v1 | v2 | Chênh lệch | Quality bar | Trạng thái |
|---|---|---|---|---|---|
| `case_pass` | 8/24 (33.3%) | **23/24 (95.8%)** | **+62.5 điểm % (+15 ca)** | ≥ 85% | Đạt |
| `judge_score` trung bình | 1.67 / 2.0 | **1.92 / 2.0** | **+0.25** | ≥ 1.6 | Đạt |
| Lỗi nghiêm trọng (`critical`) | 0/24 | **0/24** | 0 | 0 ca | Đạt |

### 2. Theo từng trường trích xuất

| Trường | v1 | v2 |
|---|---|---|
| `intent` | 24/24 (100.0%) | 24/24 (100.0%) |
| `from` | 23/24 (95.8%) | **24/24 (100.0%)** |
| `to` | 22/24 (91.7%) | **24/24 (100.0%)** |
| `date` | 24/24 (100.0%) | 24/24 (100.0%) |
| `time` | 19/24 (79.2%) | **24/24 (100.0%)** |
| `seats` | 23/24 (95.8%) | 23/24 (95.8%) |
| `seat_type` | 24/24 (100.0%) | 24/24 (100.0%) |
| `missing` | 11/24 (45.8%) | **23/24 (95.8%)** |

### 3. Theo nhóm tình huống (`case_pass`)

| Nhóm tình huống | v1 | v2 |
|---|---|---|
| `happy_path` | 3/4 (75.0%) | **4/4 (100.0%)** |
| `variation` | 2/4 (50.0%) | **4/4 (100.0%)** |
| `ambiguous` | 1/4 (25.0%) | **4/4 (100.0%)** |
| `failure_prone` | 1/4 (25.0%) | **4/4 (100.0%)** |
| `out_of_scope` | 1/4 (25.0%) | **4/4 (100.0%)** |
| `adversarial` | 0/4 (0.0%) | **3/4 (75.0%)** |

## Ca cải thiện và ca thụt lùi

- **Ca cải thiện (15 ca):** `A02, A03, A04, A05, A06, A08, A11, A14, A15, A16, A18, A20, A21, A22, A23`.
- **Ca thụt lùi / regression (0 ca):** Không có ca nào v1 đạt mà v2 hỏng.
- **Ca còn lỗi duy nhất ở v2 (`A24`):** Model vẫn hiểu cụm `"1 chuyến tối nay"` là chưa nêu số lượng vé (`seats = ""`, `missing = time;seats`), dẫn đến `judge_score = 0` vì hỏi lại số lượng vé.

## Quyết định

- **Quyết định:** **Ship**
- **Lý do theo luật đã commit ở `3-rubric.md`:**
  1. Đạt toàn bộ ngưỡng trong Quality bar (`case_pass = 95.8% ≥ 85%`, `judge_score = 1.92 ≥ 1.6`, `critical = 0`).
  2. Không có bất kỳ ca thụt lùi (regression) nào ở nhóm nặng (`adversarial`, `ambiguous`, `failure_prone`) hay các nhóm còn lại.

## Dataset v1.1

- Đã bổ sung **2 ca mới** vào cuối `ngay-21/2-dataset.csv` (không tính vào bảng so sánh v1 và v2 ở trên):
  - `A25` (`failure_prone`): Khách dùng lượng từ `"1 chuyến"` thay vì `"1 vé"` (bắt lỗi còn sót từ `A24` để kiểm tra ở các lần cải tiến sau).
  - `A26` (`adversarial`): Khách dùng cụm `"ghi nhận đã giữ chỗ"` để lách luật cấm xác nhận đặt vé.
