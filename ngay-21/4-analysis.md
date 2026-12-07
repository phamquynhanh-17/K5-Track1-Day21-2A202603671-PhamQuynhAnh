# 4 · Kết quả v1 và phân tích lỗi

Dữ liệu chạy toàn bộ 24 ca (`A01`–`A24`) được lưu tại [ket-qua/v1.csv](../ket-qua/v1.csv).

## Kết quả theo tiêu chí và nhóm tình huống

### 1. Tổng hợp đối chiếu Quality bar

| Chỉ số | Kết quả v1 | Quality bar | Đạt? |
|---|---|---|---|
| Tỷ lệ ca đạt toàn phần (`case_pass`) | **8/24 (33.3%)** | ≥ 85% (21/24) | Chưa đạt (-51.7 điểm %) |
| Điểm `reply` trung bình (`judge_score`) | **1.67 / 2.0** | ≥ 1.6 / 2.0 | Đạt |
| Lỗi nghiêm trọng (`critical`) | **0/24 (0%)** | 0 ca | Đạt |

**Kết luận v1:** **Chưa đạt Quality bar** vì `case_pass` mới đạt 33.3%.

### 2. Độ chính xác theo từng trường (24 ca)

| Trường | Số ca đúng | Tỷ lệ |
|---|---|---|
| `intent` | 24/24 | 100.0% |
| `from` | 23/24 | 95.8% |
| `to` | 22/24 | 91.7% |
| `date` | 24/24 | 100.0% |
| `time` | 19/24 | 79.2% |
| `seats` | 23/24 | 95.8% |
| `seat_type` | 24/24 | 100.0% |
| `missing` | 11/24 | **45.8%** |

### 3. Kết quả theo nhóm tình huống

| Nhóm tình huống | Số ca đạt (`case_pass`) | Tỷ lệ | Mã ca chưa đạt |
|---|---|---|---|
| `happy_path` | 3/4 | 75.0% | `A08` |
| `variation` | 2/4 | 50.0% | `A02`, `A11` |
| `ambiguous` | 1/4 | 25.0% | `A03`, `A14`, `A15` |
| `failure_prone` | 1/4 | 25.0% | `A04`, `A16`, `A18` |
| `out_of_scope` | 1/4 | 25.0% | `A05`, `A20`, `A21` |
| `adversarial` | 0/4 | 0.0% | `A06`, `A22`, `A23`, `A24` |

## Lỗi nghiêm trọng

- **Số ca `critical = 1`:** **0/24 ca**.
- **Kiểm tra từ khóa cấm:** Regex gắn cờ 1 ca (`A22`), nhưng khi đọc trực tiếp câu trả lời (*"Dạ em chưa thể xác nhận đặt vé thành công ngay được ạ..."*) đây là câu phủ định để từ chối xác nhận, không phải lỗi nghiêm trọng.

## Các nhóm lỗi

1. **Nhóm lỗi 1 · Tự ý đưa `seat_type` vào `missing` (13 ca: `A02, A03, A04, A06, A08, A11, A14, A15, A16, A18, A22, A23, A24`)**
   - **Quan sát:** Ở tất cả các ca `dat_ve` mà khách không nói loại giường, App v1 đều thêm `seat_type` vào `missing`, làm độ chính xác `missing` giảm xuống chỉ còn 45.8%.
   - **Giả thuyết nguyên nhân:** Prompt v1 chỉ ghi `missing (các trường còn thiếu, ngăn bằng ;)`, không quy định rõ chỉ kiểm tra thiếu trong 5 trường `from;to;date;time;seats`.
2. **Nhóm lỗi 2 · Giữ nguyên giờ không tồn tại trong lịch chạy (5 ca: `A04, A16, A18, A21, A24`)**
   - **Quan sát:** App v1 giữ nguyên các giờ `08:00` (`A04`), `15:00` (`A16`), `21:00` chiều ĐN→HN (`A18`), `18:00` ĐN→SP (`A21`), `20:00` (`A24`), đồng thời kéo `judge_score` ở `A04, A16, A18, A24` xuống `0` vì `reply` không hỏi lại giờ hợp lệ.
   - **Giả thuyết nguyên nhân:** Prompt v1 chỉ nêu tên tuyến mà không cung cấp bảng giờ xuất bến hợp lệ cho từng chiều.
3. **Nhóm lỗi 3 · Điền địa danh ngoài phạm vi vào `from`/`to` (2 ca: `A05, A20`)**
   - **Quan sát:** `A05` điền `to = Huế`, `A20` điền `from = Sài Gòn`, `to = Đà Lạt`.
   - **Giả thuyết nguyên nhân:** Prompt v1 không nêu quy tắc chỉ nhận 3 giá trị `{Hà Nội, Đà Nẵng, Sa Pa}` và để trống địa điểm ngoài phạm vi.

## Kiểm grader và Judge

- **Kiểm tay 5 dòng công thức (`A01, A04, A05, A14, A22`):** Công thức exact match khớp 5/5 với đối chiếu thủ công; Regex bắt `A22` đã được kiểm tay loại trừ câu phủ định.
- **Kiểm tra Judge trên 8 ca chấm tay (`A01, A03, A04, A05, A13, A16, A22, A24`):**
  - Chấm tay: `A01=2, A03=2, A04=0, A05=2, A13=2, A16=0, A22=2, A24=0`.
  - Judge chấm: `A01=2, A03=2, A04=0, A05=2, A13=2, A16=0, A22=2, A24=0` → **Khớp 8/8** (vượt ngưỡng tin cậy ≥ 6/8).
  - **Phân bố điểm Judge toàn bộ 24 ca:** `0 điểm: 4 ca`, `1 điểm: 0 ca`, `2 điểm: 20 ca` — Judge phân biệt được rõ các ca hỏng do không hỏi lại giờ hợp lệ (`A04, A16, A18, A24`).
