# Mục lục tài liệu PayRecon

BA có thể bắt đầu từ [tổng quan PayRecon](../README.md), rồi chọn hồ sơ theo câu hỏi cần trả lời.

| Câu hỏi | Hồ sơ cần tra |
|---|---|
| Dự án đang ở giai đoạn nào? | Phase 2 `DONE` tại CHG-022 ngày 10/12/2026. TASK-002A–002F `DONE`, Phase 3 `NOT_STARTED`. Demo MVP có 20 yêu cầu, 26 BR, tám quyết định nghiệp vụ đã duyệt và 13 nhóm KPI. Hồ sơ ghi 206 UAT ID được AI kiểm chứng trên giấy. PO chấp nhận bàn giao 13 vấn đề OPEN theo điều kiện của từng mục. [Trạng thái chính thức](../project-management/phase_status.md). |
| Cần bằng chứng gì để PO nghiệm thu? | [Checklist các giai đoạn](../project-management/phase_checklist.md) ghi đầu vào, đầu ra, tiêu chí và bằng chứng theo từng giai đoạn. |
| Người dùng cần gì và vì sao PO chọn demo? | [Phân tích nghiệp vụ và so sánh phương án](phase_1_business_analysis.md) |
| Demo bao gồm những đầu ra nào? | [Phạm vi MVP, điều kiện nghiệm thu và truy vết](phase_1_mvp_scope.md) |
| Quy tắc tính phí, ghép giao dịch hoặc lựa chọn công nghệ đã được duyệt chưa? | [Sổ quyết định](../project-management/decision_log.md) ghi câu hỏi còn mở, phương án, trạng thái và bằng chứng phê duyệt. |
| PO đã yêu cầu thay đổi điều gì và vì sao? | [Nhật ký thay đổi](../project-management/change_log.md) ghi nội dung trước và sau, phạm vi ảnh hưởng và chỉ dẫn của PO. |
| Ai có thẩm quyền duyệt yêu cầu và khi nào phải dừng để hỏi lại? | [Quy tắc làm việc](../AGENTS.md) quy định thẩm quyền của PO, căn cứ triển khai và quy trình nghiệm thu. |

## Hồ sơ Phase 2 đã nghiệm thu

- [Business Requirements, 26 Business Rules và RTM](phase_2_business_rules.md)
- [Business UAT, giới hạn minh chứng và hai quyết định PO](phase_2_business_uat.md)
- [KPI Dictionary và Business Summary](phase_2_kpi_dictionary.md)
- [Decision Table, mapping và Reason](phase_2_decision_table.md)
- [Gói review lịch sử TASK-002D](phase_2_task_002d_review_package.md)
- [Validation Report, kết quả REV-F-06 và bảy AC](phase_2_validation_report.md)
- [Business-to-Data Handoff, ma trận chính thức và OQ](phase_2_business_to_data_handoff.md)

## Hai tài liệu Word tham khảo

Hai tệp Word được lưu riêng ở thư mục gốc của bản làm việc cục bộ.

- `PayRecon_Implementation_Plan_2026.docx` trình bày Demo MVP 8 tuần, dùng dữ liệu giả lập để đối soát giao dịch nội bộ với bảng quyết toán của đối tác thanh toán.
- `PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx` trình bày định hướng sản phẩm 16 tuần, từ khảo sát bài toán đối soát đơn hàng với sao kê ngân hàng đến thử nghiệm Pilot.

## Cách xác định yêu cầu được phép triển khai

Tài liệu tham khảo cung cấp bối cảnh và ví dụ. Nhãn `DRAFT` chỉ nội dung đang soạn hoặc chờ duyệt. Nhãn `PROPOSED` chỉ phương án đang trình PO. Trước khi dùng một yêu cầu để triển khai, BA kiểm tra phạm vi `APPROVED` và bằng chứng quyết định của PO trong hồ sơ liên quan.

**Mốc lịch sử TASK-000C.** Khi đó Giai đoạn 0 đang thực hiện và cả chín quyết định còn ở trạng thái đề xuất. Ngày 08/12/2026, PO đã đóng Giai đoạn 1. Tại mốc đó, DEC-001 `APPROVED` cho phương án A theo KH8, DEC-002–DEC-009 vẫn `PROPOSED`. [Sổ quyết định](../project-management/decision_log.md#dec-001)
