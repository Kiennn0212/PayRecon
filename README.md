# PayRecon

PayRecon là dự án xây dựng hệ thống hỗ trợ đối soát giao dịch thanh toán cho doanh nghiệp Việt Nam. Mục tiêu là giúp nhân viên đối soát so sánh từng giao dịch nội bộ với ghi nhận của đối tác, phát hiện sai lệch và tổng hợp báo cáo. Khi một khoản chưa khớp, chuyên viên rà soát ngoại lệ cần truy được về dữ liệu gốc và chứng từ để biết cần kiểm tra thêm điều gì.

**Phase 4 — Thiết kế giải pháp (Solution Design) đã hoàn thành ngày 30/12/2026.** Phase 5 — Xây dựng MVP chưa bắt đầu. Dự án chưa triển khai hoặc kiểm thử phần mềm.

[Mục lục tài liệu](docs/README.md) · [Phạm vi MVP](docs/phase_1_mvp_scope.md) · [Trạng thái chính thức](project-management/phase_status.md)

## Tiến độ dự án

| Phase | Giai đoạn | Trạng thái |
|---|---|---|
| 0 | Khởi tạo và quản trị | 🟢 Hoàn thành |
| 1 | Xác định phạm vi MVP | 🟢 Hoàn thành |
| 2 | Đặc tả nghiệp vụ | 🟢 Hoàn thành |
| 3 | Đặc tả dữ liệu | 🟡 Hoàn thành với [ngoại lệ được phê duyệt](project-management/phase_checklist.md#đóng-phase-3-tại-chg-030) |
| 4 | Thiết kế giải pháp | 🟢 [Hoàn thành](project-management/phase_checklist.md#phase-4-chg-039) |
| 5 | Xây dựng MVP | ⚪ Chưa bắt đầu |
| 6 | Kiểm thử tích hợp | ⚪ Chưa bắt đầu |
| 7 | UAT nghiệp vụ | ⚪ Chưa bắt đầu |
| 8 | Hoàn tất MVP | ⚪ Chưa bắt đầu |

## Vì sao hai bên ghi nhận khác nhau?

Một cửa hàng ghi nhận đơn hàng **500.000 đồng** trong hệ thống nội bộ. Bảng quyết toán của đối tác ghi **495.000 đồng**. Khoản chênh **5.000 đồng** có phải là phí giao dịch?

Kế toán cần xác nhận hai bản ghi thuộc cùng giao dịch, so sánh thời điểm ghi nhận và phân biệt số tiền trước phí với số tiền sau phí. Nếu thiếu chứng từ về phí hoặc điều chỉnh, khoản chênh vẫn cần rà soát. Hai con số này chưa đủ để kết luận đối tác đã trừ phí hay khách hàng thanh toán thiếu.

## Phạm vi Demo MVP

Theo [quyết định về phạm vi](project-management/decision_log.md#dec-001), phương án 8 tuần (KH8) dùng hai tệp CSV giả lập để đối soát theo lô ở cấp giao dịch. Một tệp ghi nhận giao dịch nội bộ, tệp còn lại ghi nhận giao dịch hoặc quyết toán của đối tác thanh toán.

| Đầu ra dự kiến | Câu hỏi nghiệp vụ |
|---|---|
| Kết quả đối soát giao dịch | Hai bên ghi nhận khoản thanh toán thế nào và có đủ căn cứ kết luận hay chưa? |
| Danh sách ngoại lệ cần xử lý | Khoản nào còn phải rà soát và vì sao? |
| Truy vết dữ liệu và bằng chứng | Bản ghi, chứng từ và quy tắc nào dẫn đến kết quả này? |
| Báo cáo tổng hợp với [13 nhóm KPI](docs/phase_2_kpi_dictionary.md) | Kết quả trong kỳ ra sao và dữ liệu nào đủ điều kiện đưa vào từng chỉ số? |

Định hướng 16 tuần (ĐH16) đề cập đến khảo sát tại cửa hàng và thử nghiệm đối chiếu đơn hàng với sao kê chuyển khoản hoặc QR. Dự án chưa cam kết triển khai hướng này. Demo không tích hợp ngân hàng hay cổng thanh toán thật, không thực hiện thanh toán hoặc hoàn tiền.

## Công nghệ đã chọn cho bản demo

| Thành phần | Công nghệ |
|---|---|
| Ngôn ngữ lập trình | Python |
| Cơ sở dữ liệu | SQLite |
| Giao diện | Streamlit |
| Dữ liệu đầu vào | CSV |
| Công cụ vận hành | CLI |

Theo [phương án S2](project-management/decision_log.md#dec-009), bản demo dự kiến chạy trên máy cục bộ. Giao diện tiếng Việt và công cụ dòng lệnh (CLI) dùng chung bộ xử lý quy tắc nghiệp vụ (Business Rules engine).

## Kết quả đã hoàn thành

- **Nghiệp vụ** — [20 yêu cầu và 26 quy tắc nghiệp vụ](docs/phase_2_business_rules.md) làm căn cứ phân loại giao dịch, rà soát ngoại lệ và lập báo cáo.
- **Dữ liệu** — [Từ điển dữ liệu](docs/phase_3_data_dictionary.md) và [bảng ánh xạ](docs/phase_3_field_mapping.md) mô tả 86 Field ID và 86 Mapping ID. Việc kiểm chứng nghiệp vụ toàn trình còn giới hạn theo hồ sơ Phase 3.
- **Thiết kế** — Chủ dự án (PO) đã nghiệm thu 7 tài liệu, gồm [kiến trúc](docs/phase_4_solution_architecture.md), [mô hình dữ liệu](docs/phase_4_data_model_design.md), [luồng xử lý và đối soát](docs/phase_4_pipeline_and_reconciliation_design.md), [giao diện và báo cáo](docs/phase_4_ui_and_reporting_design.md), [chiến lược kiểm chứng](docs/phase_4_verification_strategy.md), [truy vết và kiểm tra thiết kế](docs/phase_4_design_traceability_and_validation.md) cùng [hồ sơ nghiệm thu và bàn giao thiết kế](docs/phase_4_human_uat_and_handoff.md).

## Quy ước dữ liệu và cách làm việc

Dự án dùng Unicode, giữ mã giao dịch ở dạng chuỗi kể cả số 0 ở đầu, biểu diễn chính xác số tiền VND và làm rõ thời điểm theo múi giờ `Asia/Ho_Chi_Minh`. Mỗi kết quả cần truy được về bản ghi nguồn và quy tắc đã duyệt.

Chỉ dùng dữ liệu giả lập, loại trừ dữ liệu tài chính cá nhân thật. Theo [quy tắc Git](.gitignore), tệp mẫu CSV hoặc Excel được PO duyệt có thể lưu trong `data/sample/`. Git bỏ qua CSV và Excel ngoài thư mục mẫu. Các thư mục riêng tư và thư mục xuất kết quả vẫn bị bỏ qua ngay cả trong thư mục mẫu. Trước khi công bố, cần kiểm tra cả đường dẫn lẫn nội dung, kể cả tệp mẫu và `.env.example`.

Theo [quy trình dự án](AGENTS.md), BA/PO xác định phạm vi và nghiệm thu. AI Software Engineer lập kế hoạch, thực hiện phần đã duyệt và báo cáo kết quả kiểm tra. Tra [tiêu chí và bằng chứng](project-management/phase_checklist.md), [sổ quyết định](project-management/decision_log.md) và [nhật ký thay đổi](project-management/change_log.md) để xác định căn cứ áp dụng.
