# Quy trình làm việc (Spec-Driven)

Vai trò người: **PO**, **Tech Lead**, **QA** (hiện cùng 1 người). AI làm phần còn lại.
Đơn vị công việc = **feature** `Fxxx-ten-ngan`, thuộc 1 phase trong [PLAN.md](PLAN.md), truy vết tới ID trong SRS.

## Pipeline
| # | Bước | AI làm | Người duyệt | File | Quay lại khi |
|---|---|---|---|---|---|
| 1 | Specify | Viết spec từ ý tưởng PO | **PO** ⛔ | `spec.md` | — |
| 2 | Clarify | Hỏi chỗ mơ hồ (≤ 5 câu/lượt, ưu tiên trắc nghiệm) | PO trả lời | `spec.md` § Clarifications | — |
| 3 | Plan | Chọn cách làm, ghi ADR nếu là quyết định lớn | **Tech Lead** ⛔ | `plan.md` | — |
| 4 | Checklist | Soạn câu hỏi soát spec (đủ? rõ? đo được? kiểm chứng được?) | **QA** ⛔ | `checklist.md` | Thiếu → **2** |
| 5 | Tasks | Chia việc (mỗi task ≤ ~½ ngày, có ID, phụ thuộc) | — | `tasks.md` | — |
| 6 | Analyze | Soát lệch spec ↔ plan ↔ tasks (thiếu / thừa / mâu thuẫn) | — | `tasks.md` § Analysis | Lệch spec → **2**; lệch plan/tasks → sửa |
| 7 | Test | Viết test từ spec (acceptance + unit + perf budget) | **QA** ⛔ → **khóa** | `tests/…` + `tests.lock` | — |
| 8 | Implement | Viết code tới khi test xanh. **Không sửa test đã khóa** | — | code | — |
| 9 | Converge | So code với spec theo từng yêu cầu | — | `converge.md` | Thiếu → **8** |

⛔ = AI **dừng và chờ** duyệt, không tự đi tiếp.

## Quy ước
- Thư mục: `specs/Fxxx-ten/{spec,plan,checklist,tasks,converge}.md`.
- Đầu mỗi file: `status: draft | approved` · `approved_by:` · `date:`.
- **Khóa test:** `tests.lock` chứa SHA-256 của các file test đã duyệt. CI fail nếu test đổi mà lock không đổi. Muốn đổi test → quay lại bước 7, QA duyệt lại.
- Spec nói **cái gì / vì sao**. Plan nói **thế nào**. Không trộn.
- Mỗi yêu cầu trong spec có ID + tiêu chí đo được. Converge đối chiếu theo ID.

## 10. Tiết kiệm token (bắt buộc)
- **Sửa cục bộ** (edit), không viết lại cả file khi chỉ đổi một phần.
- **Đọc có chọn lọc:** grep / đọc theo dòng; không đọc lại file đã có trong ngữ cảnh.
- **Trả lời ngắn:** báo file nào đổi + tóm tắt ≤ 5 dòng; không chép lại nội dung đã nằm trong file.
- **Output lệnh lọc gọn:** chỉ lỗi / dòng cuối / kết quả tóm tắt.
- **Nghiên cứu web** chỉ khi cần quyết định; gộp các truy vấn; ghi kết quả vào `RESEARCH.md` để không tìm lại.
- **Không dùng subagent** trừ khi PO yêu cầu.
- **Câu hỏi gộp** trong 1 lượt, không hỏi lắt nhắt.
- Template và tài liệu **ngắn**: bảng > đoạn văn; không lặp lại giữa các file, chỉ dẫn link.
