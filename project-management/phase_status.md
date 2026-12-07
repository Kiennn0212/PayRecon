# Trạng thái các giai đoạn PayRecon

Giai đoạn 0 và 1 là `DONE`. Giai đoạn 2–8 là `NOT_STARTED`, với phạm vi và tiêu chí chi tiết còn `PROPOSED`.

| Giai đoạn | Tên dự kiến | Trạng thái | Công việc và tiêu chí nghiệm thu |
|---|---|---|---|
| 0 | Khởi tạo và quản trị | `DONE` | [Checklist 0](phase_checklist.md#giai-đoạn-0) |
| 1 | Xác định phạm vi MVP | `DONE` | [Checklist 1](phase_checklist.md#giai-đoạn-1) |
| 2 | Đặc tả nghiệp vụ | `NOT_STARTED` | [Checklist 2](phase_checklist.md#giai-đoạn-2) |
| 3 | Đặc tả dữ liệu | `NOT_STARTED` | [Checklist 3](phase_checklist.md#giai-đoạn-3) |
| 4 | Thiết kế giải pháp | `NOT_STARTED` | [Checklist 4](phase_checklist.md#giai-đoạn-4) |
| 5 | Xây dựng MVP | `NOT_STARTED` | [Checklist 5](phase_checklist.md#giai-đoạn-5) |
| 6 | Kiểm thử tích hợp | `NOT_STARTED` | [Checklist 6](phase_checklist.md#giai-đoạn-6) |
| 7 | UAT nghiệp vụ | `NOT_STARTED` | [Checklist 7](phase_checklist.md#giai-đoạn-7) |
| 8 | Hoàn tất MVP | `NOT_STARTED` | [Checklist 8](phase_checklist.md#giai-đoạn-8) |

## Căn cứ cập nhật

- **22/11/2026 · TASK-000B.** PO cho phép tạo bốn tài liệu quản lý và yêu cầu giữ Giai đoạn 0 đang thực hiện. Các mục Git, tài liệu, rà soát trước commit và nghiệm thu được theo dõi riêng trong Checklist 0.
- **22/11/2026 · Nghiệm thu TASK-000B.** Tại mục 1 của chỉ dẫn «TASK-000B — ACCEPTANCE / TASK-000C — PLANNING», PO xác nhận TASK-000B hoàn thành và chấp nhận bốn hồ sơ làm nền tảng theo dõi dự án. Giai đoạn 0 tiếp tục `IN_PROGRESS`. DEC-001 đến DEC-009 tiếp tục `PROPOSED`.
- **22/11/2026 · Nghiệm thu TASK-000C.** Tại chỉ dẫn «TASK-000C — ACCEPTANCE / TASK-000D — PLAN», PO xác nhận TASK-000C `DONE` cho hai README, khung thư mục ban đầu và bản cập nhật `.gitignore`. Giai đoạn 0 tiếp tục `IN_PROGRESS`.
- **22/11/2026 · Đóng Giai đoạn 0.** Theo quyết định «TASK-000D — FINAL ACCEPTANCE / PHASE 0 CLOSURE», PO nghiệm thu TASK-000D (`DONE`), phê duyệt hoàn thành Giai đoạn 0 (`APPROVED / DONE`) và chấp nhận commit `ddcb202764ee487dd806b13de81f811c89fab799` trên GitHub. Trạng thái giai đoạn chuyển từ `IN_PROGRESS` sang `DONE`. Các giai đoạn 1–8 vẫn `NOT_STARTED` và DEC-001 đến DEC-009 vẫn `PROPOSED`.
- **07/12/2026 · Bắt đầu TASK-001A.** Theo «PAYRECON — PHASE 1 APPROVAL & TASK-001A IMPLEMENTATION», mục 1, 2 và 5, PO duyệt kế hoạch Business Analysis và cho phép chuyển Giai đoạn 1 từ `NOT_STARTED` sang `IN_PROGRESS` khi bắt đầu mô tả người dùng và hiện trạng. TASK-001A chờ HUMAN UAT. DEC-001 đến DEC-009 vẫn `PROPOSED`. Xem CHG-004 trong [nhật ký thay đổi](change_log.md).
- **07/12/2026 · Nghiệm thu TASK-001A và giao TASK-001B.** Theo «PAYRECON — TASK-001A ACCEPTANCE & TASK-001B IMPLEMENTATION», mục 1–3, PO nghiệm thu TASK-001A trong phạm vi phân tích tài liệu. Các giả thuyết và câu hỏi nghiệp vụ vẫn mở. Giai đoạn 1 tiếp tục `IN_PROGRESS`. TASK-001B chờ HUMAN UAT, tài liệu tổng thể là `DRAFT`, DEC-001 đến DEC-009 vẫn `PROPOSED`. Xem CHG-005 trong [nhật ký thay đổi](change_log.md).
- **08/12/2026 · TASK-001B hoàn thành sau HUMAN UAT.** PO duyệt DEC-001 và cho bắt đầu TASK-001C. Bản phạm vi `DRAFT` chờ HUMAN UAT. Xem CHG-006 và chỉ dẫn «PAYRECON — TASK-001B ACCEPTANCE / DEC-001 APPROVAL / TASK-001C IMPLEMENTATION», mục 1–5.
- **08/12/2026 · Nghiệm thu TASK-001C và bắt đầu TASK-001D.** Theo «PAYRECON — TASK-001C ACCEPTANCE / TASK-001D PHASE REVIEW & HUMAN UAT», mục 1–4, PO nghiệm thu bản phạm vi Demo MVP và giao rà soát toàn Giai đoạn 1. AC-05 chờ quyết định nghiệm thu giai đoạn của PO. Xem CHG-007 trong [nhật ký thay đổi](change_log.md).
- **08/12/2026 · Đóng Giai đoạn 1.** Theo «PAYRECON — TASK-001D FINAL ACCEPTANCE / PHASE 1 CLOSURE», mục 1–2, PO nghiệm thu TASK-001D và quyết định `APPROVED / DONE` cho phân tích nghiệp vụ và xác định phạm vi MVP. TASK-001A–001D đều `DONE`. AC-01–04 đạt ở cấp tài liệu, AC-05 đạt theo quyết định này. Xem [kết quả nghiệm thu](phase_checklist.md#giai-đoạn-1) và CHG-008 trong [nhật ký](change_log.md).
- Khi PO chỉ định thay đổi trạng thái, ghi giai đoạn, trạng thái cũ và mới, ngày và tham chiếu đến chỉ dẫn của PO tại mục này, rồi cập nhật dòng tương ứng trong bảng. Chỉ PO xác nhận `APPROVED` hoặc `DONE` và quyết định chuyển giai đoạn.
- Đối chiếu căn cứ nghiệp vụ tại [Sổ quyết định](decision_log.md), thay đổi phạm vi tại [Nhật ký thay đổi](change_log.md) và thẩm quyền nghiệm thu tại [AGENTS.md](../AGENTS.md).
