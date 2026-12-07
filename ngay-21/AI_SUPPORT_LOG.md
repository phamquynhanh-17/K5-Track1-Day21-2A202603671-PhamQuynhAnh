# Nhật ký hỗ trợ AI

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Định nghĩa task (`1-task.md`) | Đề xuất cấu trúc bảng input/output, ràng buộc và 5 ca biên theo đặc tả Bài A | Xác định phạm vi bài toán, rà soát điều kiện để trống của từng trường | Đọc đối chiếu từng dòng với [docs/02-example.md](../docs/02-example.md), bổ sung rõ quy tắc để trống `time` với tuyến không tồn tại |
| Dựng & soát dataset (`2-dataset.csv`) | Sinh 18 ca mới (`A07`–`A24`) kết hợp 6 ca mẫu (`A01`–`A06`) và tạo ground truth ban đầu | Tự giải từng ca trước khi đối chiếu, chạy `kiem_dataset.py` và rà soát lỗi | Sửa 4 ca nháp (`A15, A17, A18, A21`) do nhầm ngày Chủ nhật, nhầm giờ giữa 2 chiều và giữ giờ ở tuyến không tồn tại; ghi vào `2-dataset-review.md` |
| Viết Rubric & Judge (`3-rubric.md`, `prompts/judge.md`) | Đề xuất 3 tiêu chí, thang 0–2 và ngưỡng gợi ý | Chốt ngưỡng Quality bar (`85%`, `1.6`, `critical = 0`), luật Ship/Iterate/Revert và commit trước khi chạy v1 | Loại bỏ từ ngữ mơ hồ, tách rõ mỗi lỗi vào đúng 1 mức 0/1/2, commit `8ade3a3` trước khi tạo `v1.csv` |
| Chạy App v1 & v2, chấm Judge | Chạy tách vai độc lập trên cùng model (không gửi ground truth cho Chat App) | Kiểm tay công thức 5 dòng, kiểm tay ca bị gắn cờ `A22`, tự chấm tay 8 reply đối chiếu Judge (`8/8`), chạy `cham_ket_qua.py` | Xác nhận `A22` là câu phủ định nên `critical = 0`; đối chiếu số liệu từng nhóm lỗi trước khi viết `4-analysis.md` và `5-decision.md` |
| Đề xuất Prompt v2 & đóng vòng lặp | Viết `app-v2.md` nhắm vào lỗi `missing`, giờ chạy và địa điểm ngoài tuyến | Kiểm duyệt thay đổi, xác nhận quyết định **Ship** theo luật đã commit, thêm `A25`–`A26` thành dataset v1.1 | Chạy `kiem_nop_bai.py` xác nhận toàn bộ file, thứ tự commit và số lượng ca hợp lệ |
