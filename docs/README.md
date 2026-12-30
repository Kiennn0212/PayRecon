# Mục lục tài liệu PayRecon

[Tổng quan PayRecon](../README.md) · [Trạng thái chính thức](../project-management/phase_status.md) · [Bằng chứng đóng Phase 4 tại CHG-039](../project-management/phase_checklist.md#phase-4-chg-039)

**Phase 4 — Thiết kế giải pháp đã hoàn thành ngày 30/12/2026.** Phase 5–8 chưa bắt đầu. PO đã nghiệm thu bảy tài liệu thiết kế. Dự án chưa triển khai hoặc kiểm thử phần mềm.

## Phase 0 — Khởi tạo và quản trị

- [Quy tắc làm việc](../AGENTS.md) quy định vai trò, thẩm quyền của PO và điều kiện dừng.
- [Checklist các giai đoạn](../project-management/phase_checklist.md) ghi đầu vào, đầu ra, tiêu chí và bằng chứng nghiệm thu.
- [Sổ quyết định](../project-management/decision_log.md) ghi các phương án, phạm vi và căn cứ phê duyệt.
- [Nhật ký thay đổi](../project-management/change_log.md) ghi nội dung trước và sau mỗi thay đổi cùng phạm vi ảnh hưởng.

## Phase 1 — Xác định phạm vi MVP

- [Phân tích nghiệp vụ và so sánh phương án](phase_1_business_analysis.md) giải thích nhu cầu người dùng và lý do chọn bản demo.
- [Phạm vi MVP](phase_1_mvp_scope.md) xác định hai vai trò, bốn đầu ra, điều kiện nghiệm thu và cách truy vết.

## Phase 2 — Đặc tả nghiệp vụ

Ngày 10/12/2026, PO đóng Phase 2 tại CHG-022. Hồ sơ gồm 20 yêu cầu, 26 quy tắc nghiệp vụ, tám quyết định nghiệp vụ và 13 nhóm KPI. 206 mã UAT ghi nhận các tình huống đã được AI kiểm tra trên giấy. 13 câu hỏi mở được bàn giao theo điều kiện của từng mục.

- [Yêu cầu, quy tắc nghiệp vụ và ma trận truy vết](phase_2_business_rules.md) liên kết nhu cầu với quy tắc áp dụng.
- [Business UAT](phase_2_business_uat.md) ghi các tình huống, giới hạn bằng chứng và hai quyết định nghiệm thu của PO.
- [Từ điển KPI và báo cáo tổng hợp](phase_2_kpi_dictionary.md) mô tả cách tính và phạm vi từng chỉ số.
- [Bảng quyết định](phase_2_decision_table.md) giải thích cách ánh xạ trạng thái, kết quả và mã lý do.
- [Gói rà soát lịch sử TASK-002D](phase_2_task_002d_review_package.md) lưu căn cứ rà soát bảng quyết định.
- [Báo cáo kiểm chứng nghiệp vụ](phase_2_validation_report.md) tổng hợp kết quả REV-F-06 và bảy tiêu chí nghiệm thu.
- [Bàn giao từ nghiệp vụ sang dữ liệu](phase_2_business_to_data_handoff.md) ghi ma trận chính thức và các câu hỏi mở.

## Phase 3 — Đặc tả dữ liệu

PO đã đóng Phase 3 với [ngoại lệ được phê duyệt tại CHG-030](../project-management/phase_checklist.md#đóng-phase-3-tại-chg-030). P3-AC-03 đạt một phần và P3-AC-05 chưa được kiểm chứng. Bộ dữ liệu mẫu và kết quả kỳ vọng đã được khóa.

- [Đặc tả nguồn](phase_3_source_specification.md) mô tả cấu trúc và ý nghĩa của hai nguồn giao dịch.
- [Từ điển dữ liệu](phase_3_data_dictionary.md) định nghĩa các trường, kiểu dữ liệu và đơn vị ghi nhận.
- [Ánh xạ trường](phase_3_field_mapping.md) chỉ ra từng trường được hình thành từ dữ liệu nào.
- [Chất lượng và truy vết dữ liệu](phase_3_data_quality_and_lineage.md) mô tả các phép kiểm và đường truy về bản ghi gốc.
- [Bộ kiểm chứng giả lập](phase_3_synthetic_verification_pack.md) mô tả tình huống, đầu vào và kết quả kỳ vọng có căn cứ.
- [Ma trận truy vết](phase_3_traceability_matrix.md) liên kết yêu cầu, quy tắc, dữ liệu và tình huống kiểm tra.
- [Báo cáo kiểm chứng dữ liệu](phase_3_validation_report.md) phân biệt phần đã đối chiếu với phần còn thiếu bằng chứng.
- [Hồ sơ HUMAN UAT và bàn giao dữ liệu](phase_3_human_uat_and_handoff.md) ghi nội dung rà soát và các giới hạn chuyển tiếp.

Hai tệp CSV giả lập dùng cho đối soát gồm [giao dịch nội bộ](../data/sample/phase_3/internal_transactions.csv) và [bảng quyết toán của đối tác](../data/sample/phase_3/provider_settlements.csv).

## Phase 4 — Thiết kế giải pháp

| Hồ sơ đã nghiệm thu | Nội dung cần tra |
|---|---|
| [A · Kiến trúc và công nghệ](phase_4_solution_architecture.md) | Thành phần hệ thống, luồng bằng chứng và lựa chọn công nghệ cho demo. |
| [B · Cơ sở dữ liệu và mô hình dữ liệu](phase_4_data_model_design.md) | Thực thể, quan hệ, khóa, ràng buộc và cách lưu từng phiên bản. |
| [C · Luồng xử lý và đối soát](phase_4_pipeline_and_reconciliation_design.md) | Từ tiếp nhận CSV đến ghép giao dịch, đánh giá sai lệch và xác định kết quả. |
| [D · Giao diện và báo cáo](phase_4_ui_and_reporting_design.md) | Hành trình của hai vai trò, bản phác thảo màn hình và điều kiện hiển thị KPI. |
| [E · Chiến lược kiểm chứng](phase_4_verification_strategy.md) | Cách kiểm tra chất lượng dữ liệu, tính toàn vẹn tài chính và yêu cầu phi chức năng. |
| [F-D1 · Truy vết và kiểm tra thiết kế](phase_4_design_traceability_and_validation.md) | Đối chiếu thiết kế A–E với yêu cầu, bằng chứng và tiêu chí nghiệm thu. |
| [F-D2 · HUMAN UAT và bàn giao thiết kế](phase_4_human_uat_and_handoff.md) | Các tình huống rà soát theo vai trò, giới hạn và điều kiện bàn giao. |

[Phạm vi bàn giao tại F-D2 §18](phase_4_human_uat_and_handoff.md#fd2-18) xác định bằng chứng cần thu ở các giai đoạn sau. Việc triển khai cần PO cấp quyền riêng. Kết quả HUMAN UAT hiện có chỉ áp dụng ở cấp thiết kế.

## Hai tài liệu Word tham khảo

Hai tệp Word được lưu riêng ở thư mục gốc của bản làm việc cục bộ.

- `PayRecon_Implementation_Plan_2026.docx` trình bày Demo MVP 8 tuần, dùng dữ liệu giả lập để đối soát giao dịch nội bộ với bảng quyết toán của đối tác thanh toán.
- `PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx` trình bày định hướng sản phẩm 16 tuần, từ khảo sát bài toán đối soát đơn hàng với sao kê ngân hàng đến thử nghiệm Pilot.

## Cách xác định yêu cầu được phép triển khai

Tài liệu tham khảo cung cấp bối cảnh và ví dụ. Nhãn `DRAFT` chỉ nội dung đang soạn hoặc chờ duyệt. Nhãn `PROPOSED` chỉ phương án đang trình PO. Trước khi dùng một yêu cầu để triển khai, BA kiểm tra phạm vi `APPROVED` và bằng chứng quyết định của PO trong hồ sơ liên quan.

Các nhãn và phiếu trống trong bản thiết kế đã khóa phản ánh thời điểm soạn thảo. Tra [hồ sơ đóng Phase 4](../project-management/phase_checklist.md#phase-4-chg-039) để xem quyết định cuối của PO.

**Mốc lịch sử TASK-000C.** Khi đó Giai đoạn 0 đang thực hiện và cả chín quyết định còn ở trạng thái đề xuất. Ngày 08/12/2026, PO đã đóng Giai đoạn 1. Tại mốc đó, DEC-001 `APPROVED` cho phương án A theo KH8, DEC-002–DEC-009 vẫn `PROPOSED`. [Sổ quyết định](../project-management/decision_log.md#dec-001)
