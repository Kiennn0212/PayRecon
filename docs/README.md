# Mục lục tài liệu PayRecon

BA có thể bắt đầu từ [tổng quan PayRecon](../README.md), rồi chọn hồ sơ theo câu hỏi cần trả lời.

| Câu hỏi | Hồ sơ cần tra |
|---|---|
| Dự án đang ở giai đoạn nào? | Giai đoạn 0–1 `DONE`, Giai đoạn 2–8 `NOT_STARTED`. [Trạng thái các giai đoạn](../project-management/phase_status.md) |
| Cần bằng chứng gì để PO nghiệm thu? | [Checklist các giai đoạn](../project-management/phase_checklist.md) ghi đầu vào, đầu ra, tiêu chí và bằng chứng theo từng giai đoạn. |
| Người dùng cần gì và vì sao PO chọn demo? | [Phân tích nghiệp vụ và so sánh phương án](phase_1_business_analysis.md) |
| Demo bao gồm những đầu ra nào? | [Phạm vi MVP, điều kiện nghiệm thu và truy vết](phase_1_mvp_scope.md) |
| Quy tắc tính phí, ghép giao dịch hoặc lựa chọn công nghệ đã được duyệt chưa? | [Sổ quyết định](../project-management/decision_log.md) ghi câu hỏi còn mở, phương án, trạng thái và bằng chứng phê duyệt. |
| PO đã yêu cầu thay đổi điều gì và vì sao? | [Nhật ký thay đổi](../project-management/change_log.md) ghi nội dung trước và sau, phạm vi ảnh hưởng và chỉ dẫn của PO. |
| Ai có thẩm quyền duyệt yêu cầu và khi nào phải dừng để hỏi lại? | [Quy tắc làm việc](../AGENTS.md) quy định thẩm quyền của PO, căn cứ triển khai và quy trình nghiệm thu. |

## Hai tài liệu Word tham khảo

Hai tệp Word được lưu riêng ở thư mục gốc của bản làm việc cục bộ.

- `PayRecon_Implementation_Plan_2026.docx` trình bày Demo MVP 8 tuần, dùng dữ liệu giả lập để đối soát giao dịch nội bộ với bảng quyết toán của đối tác thanh toán.
- `PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx` trình bày định hướng sản phẩm 16 tuần, từ khảo sát bài toán đối soát đơn hàng với sao kê ngân hàng đến thử nghiệm Pilot.

## Cách xác định yêu cầu được phép triển khai

Tài liệu tham khảo cung cấp bối cảnh và ví dụ. Nhãn `DRAFT` chỉ nội dung đang soạn hoặc chờ duyệt. Nhãn `PROPOSED` chỉ phương án đang trình PO. Trước khi dùng một yêu cầu để triển khai, BA kiểm tra phạm vi `APPROVED` và bằng chứng quyết định của PO trong hồ sơ liên quan.

**Mốc lịch sử TASK-000C.** Khi đó Giai đoạn 0 đang thực hiện và cả chín quyết định còn ở trạng thái đề xuất. Ngày 08/12/2026, PO đã đóng Giai đoạn 1. DEC-001 hiện `APPROVED` cho phương án A theo KH8, DEC-002–DEC-009 vẫn `PROPOSED`. [Sổ quyết định](../project-management/decision_log.md#dec-001)
