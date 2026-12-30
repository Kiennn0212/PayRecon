# Checklist các giai đoạn PayRecon

[Bảng trạng thái](phase_status.md) ghi tiến độ hiện tại. Giai đoạn 0–2 đã được PO nghiệm thu. PO phê duyệt PLAN và kích hoạt Giai đoạn 3 tại CHG-023 ngày 10/12/2026. Giai đoạn 3 đóng với ngoại lệ tại CHG-030. PO duyệt PLAN và kích hoạt governance Giai đoạn 4 tại CHG-031. Phạm vi và tiêu chí chi tiết của Giai đoạn 5–8 còn `PROPOSED`.

## Giai đoạn 0

**Khởi tạo và quản trị.** Đầu vào gồm kết quả phân tích TASK-000, hai tài liệu Word, hiện trạng Git, [AGENTS.md](../AGENTS.md) và chỉ dẫn triển khai TASK-000B của PO.

| Công việc | Kết quả nghiệm thu | Bằng chứng |
|---|---|---|
| Phân tích hiện trạng và rà soát hai tài liệu định hướng, triển khai | Đạt | PO xác nhận kết quả phân tích TASK-000 khi giao TASK-000B. Hai phạm vi 8 tuần và 16 tuần đã được nhận diện. |
| Khởi tạo Git | Đạt | Nhánh `main` có commit đầu tiên với thông điệp `chore: initialize PayRecon project governance`. |
| Kết nối GitHub | Đạt | Push lên `Kiennn0212/PayRecon` thành công. Nhánh `main` cục bộ theo dõi `origin/main`. Hash trên GitHub khớp với commit cục bộ khi bàn giao. |
| Thiết lập AGENTS.md và .gitignore | Đạt | Hai tệp có ở thư mục gốc. TASK-000A đã thiết lập quy tắc làm việc. TASK-000 đã kiểm tra quy tắc bỏ qua DOCX gốc, dữ liệu cục bộ và ngoại lệ cho `.env.example`. |
| Thiết lập bốn hồ sơ quản lý dự án | Đạt · TASK-000B `DONE` | Ngày 22/11/2026, PO chấp nhận bốn hồ sơ làm nền tảng theo dõi dự án tại mục 1 của chỉ dẫn «TASK-000B — ACCEPTANCE / TASK-000C — PLANNING». |
| Tạo README.md | Đạt · TASK-000C `DONE` | PO chấp nhận README gốc và mục lục tài liệu trong `docs/` tại chỉ dẫn «TASK-000C — ACCEPTANCE / TASK-000D — PLAN» ngày 22/11/2026. |
| Thiết lập cấu trúc repository ban đầu | Đạt · TASK-000C `DONE` | PO đã nghiệm thu hai README, thư mục `docs/` và phần cập nhật `.gitignore`. Bốn hồ sơ `project-management/` đã được nghiệm thu tại TASK-000B. Cấu trúc ứng dụng tiếp tục chờ DEC-008. |
| Rà soát tài liệu và dữ liệu nhạy cảm trước khi commit | Đạt | TASK-000D đã rà soát nội dung và diff của tám tệp được PO duyệt. Không phát hiện dữ liệu tài chính cá nhân hoặc bí mật cấu hình. Cây tệp trên GitHub khớp cả tám tệp và không chứa hai DOCX nội bộ. |
| Nghiệm thu khởi tạo và phê duyệt commit đầu tiên | Đạt · TASK-000D `DONE` | PO cho phép tạo commit tại «TASK-000D — HUMAN APPROVAL: INITIAL COMMIT», sau đó cho phép push. Sau khi kiểm tra kết quả trên GitHub, PO nghiệm thu commit và đóng giai đoạn. |

**Đầu ra đã bàn giao.** Repository GitHub có khung thư mục ban đầu, hai README, `AGENTS.md`, `.gitignore` và bốn hồ sơ quản lý.

**Kết quả nghiệm thu.** Cả chín công việc trên đều đạt. PO đã kiểm tra README, cấu trúc repository và chấp nhận danh sách tám tệp sau rà soát dữ liệu nhạy cảm.

**Quyết định của PO ngày 22/11/2026.** Theo «TASK-000D — FINAL ACCEPTANCE / PHASE 0 CLOSURE», TASK-000D là `DONE` và Giai đoạn 0 là `APPROVED / DONE`. PO đã chấp nhận commit `ddcb202764ee487dd806b13de81f811c89fab799` trên `origin/main`. [Xem commit đã nghiệm thu trên GitHub](https://github.com/Kiennn0212/PayRecon/commit/ddcb202764ee487dd806b13de81f811c89fab799)

## Giai đoạn 1

**Xác định phạm vi MVP**

- **Đầu vào** — Hai tài liệu 8 tuần và 16 tuần, kết quả TASK-000 và câu hỏi tại DEC-001.
- **Công việc và đầu ra** — Phân tích nghiệp vụ đối soát của doanh nghiệp Việt Nam, mô tả người sử dụng, quy trình hiện tại, vấn đề cần giải quyết và ranh giới Demo MVP/Pilot.
- **Tiêu chí nghiệm thu** — PO xác nhận người dùng, mục tiêu, đầu ra thuộc MVP và những việc để sau theo [DEC-001](decision_log.md#dec-001).
- **Đầu ra đã nghiệm thu** — [Phân tích nghiệp vụ](../docs/phase_1_business_analysis.md) và [phạm vi Demo MVP theo KH8](../docs/phase_1_mvp_scope.md).
- **Kết quả HUMAN UAT** — AC-01 (người dùng và vấn đề), AC-02 (lựa chọn phạm vi), AC-03 (ranh giới MVP) và AC-04 (các điểm còn mở) đều `PASS` trong phạm vi tài liệu. AC-05 (nghiệm thu và bàn giao) `PASS` theo quyết định của PO ngày 08/12/2026. [Quyết định đóng Giai đoạn 1](phase_status.md#căn-cứ-cập-nhật) · [CHG-008](change_log.md).

## Giai đoạn 2

**Đặc tả nghiệp vụ · PLAN `APPROVED` · Giai đoạn `DONE` tại CHG-022.** Ngày 09/12/2026, tại «PAYRECON — PHASE 2 PLAN APPROVAL & ACTIVATION», PO phê duyệt PLAN cuối cùng. ChatGPT Reviewer xác nhận FINAL REVIEW PASS, gồm REV-P2-01 đến REV-P2-04. Tại thời điểm mở giai đoạn, quyền thực hiện chỉ gồm cập nhật hồ sơ quản trị. [CHG-009](change_log.md) · [Quyết định mở giai đoạn](phase_status.md#căn-cứ-cập-nhật)

**Giao TASK-002A · 09/12/2026.** PO ACCEPT CHG-009 và cho phép soạn [đặc tả DRAFT](../docs/phase_2_business_rules.md) cùng [kịch bản UAT](../docs/phase_2_business_uat.md). Tại CHG-010, TASK-002A chờ Reviewer và HUMAN UAT. TASK-002B–002F chưa bắt đầu. Cả bảy AC cấp giai đoạn chờ kiểm chứng. Theo CHG-010, phần học và bài tập BA/DA theo task hoãn đến sau khi hoàn thành dự án. Các cổng phê duyệt, kiểm tra và HUMAN UAT tiếp tục áp dụng.

**Đầu vào và mục tiêu.** Theo [phạm vi đã nghiệm thu, mục 9–11 và 16](../docs/phase_1_mvp_scope.md) và [DEC-001](decision_log.md#dec-001), nhân viên đối soát và chuyên viên rà ngoại lệ mô phỏng cần tái hiện kết quả từ giao dịch nội bộ và dữ liệu đối tác giả lập cấp từng giao dịch. Bốn đầu ra là Reconciliation Results, Exception List, Source Traceability và Business Summary. Đối chiếu nhu cầu ở [TASK-001A](../docs/phase_1_business_analysis.md) với KH8, nhất là §7.1–7.3. Các ví dụ KH8 và giả thuyết thực địa là căn cứ phân tích. DEC-002 và DEC-006 được PO duyệt tại CHG-011. DEC-003/004 được duyệt tại CHG-013. DEC-005 được duyệt tại CHG-015. Tại mốc CHG-015, DEC-007–009 còn `PROPOSED`. DEC-007 được duyệt tại CHG-020.

**CHG-011 · TASK-002A `READY FOR UAT`.** Ngày 09/12/2026, sau DRAFT REVIEW PASS, Product Owner duyệt DEC-002/006, chuẩn bằng chứng và năm BR trong giới hạn Demo MVP. [Bảng nghiệm thu trên giấy](../docs/phase_2_business_uat.md) ghi 17 ca AI đã kiểm tra lại, cả 17 chờ PO. Các task sau chưa bắt đầu và P2-AC-01–07 vẫn chờ kiểm chứng cấp giai đoạn.

**CHG-012 · A DONE, B DRAFT.** PO HUMAN UAT ACCEPT TASK-002A, ngày 09/12/2026, tại «PAYRECON — CLOSE TASK-002A & IMPLEMENT TASK-002B (DRAFT)», mục 1–3. ChatGPT Reviewer xác nhận FINAL REVIEW PASS. B nhận cặp 1:1, đơn vị ứng viên, nhóm còn mở, tiền gốc và truy vết từng lần xuất hiện. P2-AC-01–07 chờ kiểm chứng cấp giai đoạn.

**CHG-013 · TASK-002B `READY FOR UAT`.** DRAFT REVIEW PASS. PO duyệt DEC-003/004 và REV-B-01–04 ngày 09/12/2026. BR-B-01–05 đã duyệt, Amount Tolerance = 0 VND. AI kiểm tra 23 ca cũ và B24/B25, 25/25 PASS. [HUMAN UAT trên giấy](../docs/phase_2_business_uat.md) chờ PO cho cả 25 ca. C–F chưa bắt đầu. P2-AC-01–07 chờ kiểm chứng cấp giai đoạn.

**CHG-014 · TASK-002B DONE · 09/12/2026.** PO HUMAN UAT ACCEPT TASK-002B có điều kiện theo «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 1–5. Reviewer: REVIEW PASS WITH CLARIFICATION. REV-B-05 đã ghi vào DEC-004 và BR-B-04/05. Kiểm tra hồi quy B01–B25 đạt 25/25, B26 đạt, đủ điều kiện đóng theo chỉ dẫn PO. Kết quả từng ca là kiểm tra AI, PO nghiệm thu cấp task. Bàn giao kết quả tiền, phần dư, nhóm còn mở và chứng từ cho C–E. Tại CHG-014, C trình DRAFT sau khi đóng B; lúc đó DEC-005 và BR-C-01–04 còn PROPOSED, HUMAN UAT chờ PO. P2-AC-01–07 chờ kiểm chứng cấp giai đoạn.

**CHG-015 · TASK-002C `READY FOR UAT`.** DRAFT REVIEW PASS. Ngày 09/12/2026 PO duyệt DEC-005 và REV-C-01–04, gồm chuẩn chứng từ và biên 48 giờ liên tục đối xứng. Bốn BR-C đã duyệt. AI kiểm tra 23 ca cũ và hai ca biên âm mới, 25/25 PASS. [HUMAN UAT](../docs/phase_2_business_uat.md) chờ PO. D–F chưa bắt đầu. P2-AC-01–07 chờ kiểm chứng cấp giai đoạn.

**CHG-016 · TASK-002C DONE.** PO HUMAN UAT ACCEPT TASK-002C — 09/12/2026, mục 1 và 3 của «PAYRECON — CLOSE TASK-002C & IMPLEMENT TASK-002D (DRAFT)». ChatGPT Reviewer xác nhận FINAL REVIEW PASS. PO nghiệm thu cấp task. AI Verification C01–C25 đạt 25/25. Bảng kiểm từng ca lưu trạng thái tại lần trình, chưa có kết quả PO riêng từng ca. Bàn giao đầu vào A–C cho D. P2-AC-01–07 vẫn chờ kiểm chứng cấp giai đoạn.

**CHG-017 · 09/12/2026 · TASK-002D DRAFT.** Reviewer xác nhận DRAFT REVIEW — CONDITIONAL PASS cho bản trước. PO đồng ý định hướng và giao REV-D-01–06. Bản hoàn thiện có năm BR-D PROPOSED, 21 mã, sáu DT ID và 55/55 ca AI kiểm tra trên giấy. [DEC-010](decision_log.md#dec-010) PROPOSED. HUMAN UAT D PENDING. Chờ Reviewer và PO xem [gói review](../docs/phase_2_task_002d_review_package.md). E–F NOT_STARTED. P2-AC-01–07 chờ kiểm chứng cấp Phase.

**CHG-018 · TASK-002D READY FOR UAT · 09/12/2026.** Product Owner phê duyệt ngày 09/12/2026 trong «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT», mục 1, 3–12 và 14. ChatGPT Reviewer xác nhận FINAL DRAFT REVIEW PASS. [DEC-010](decision_log.md#dec-010) APPROVED trong Demo MVP. REV-D-07–11 đã được đối chiếu với BR-D-01–05 APPROVED, 16 mapping, 25 tổ hợp có hướng, 21 mã thuộc tám bậc và sáu DT ID theo bảy bước. AI Verification trên giấy: 55/55 ID hồi quy và 6/6 ID bổ sung (84 dòng). HUMAN UAT D PENDING. [Phiếu PO](../docs/phase_2_business_uat.md). A–C DONE, E–F NOT_STARTED. P2-AC-01–07 chờ kiểm chứng cấp Phase.

**CHG-019 · 09/12/2026 · TASK-002D DONE.** PO HUMAN UAT ACCEPT TASK-002D có điều kiện — 09/12/2026. ChatGPT Reviewer: FINAL REVIEW PASS với điều kiện D60. Đã xác minh riêng cùng gốc P/7 và nội dung nguyên vẹn ở hai lần xuất. 12 ID hồi quy đạt; D60.a/b và đối chứng D62 đạt trên giấy. [Bằng chứng và lịch sử](../docs/phase_2_task_002d_review_package.md). PO nghiệm thu cấp task. Giao E soạn DRAFT, DEC-007 PROPOSED, F NOT_STARTED; P2-AC-01–07 chờ kiểm chứng cấp Phase.

**CHG-019 · Lịch sử E.** Bản DRAFT đã trình 43 ca và 13 nhóm chỉ số.

**CHG-020 · 09/12/2026 · TASK-002E READY FOR UAT.** Reviewer: DRAFT REVIEW PASS. Product Owner duyệt [DEC-007](decision_log.md#dec-007) tại «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11, 15. Hoàn thiện REV-E-01–06, BR-E-01–07 APPROVED và [13 nhóm KPI](../docs/phase_2_kpi_dictionary.md). AI kiểm tra trên giấy E01–43 và E44–49, 49/49 PASS. [HUMAN UAT E](../docs/phase_2_business_uat.md) PENDING. A–D DONE, F NOT_STARTED; P2-AC-01–07 chờ kiểm chứng cấp Phase.

**CHG-021 · 09/12/2026. PO HUMAN UAT ACCEPT TASK-002E có điều kiện. E28/E49 và hồi quy đạt, E DONE. TASK-002F READY FOR UAT. AI tái kiểm 181 ID A–E và 25 F. P2-AC-01–05/07 đạt trên giấy, P2-AC-06 chờ quyết định HUMAN. Phase 2 IN_PROGRESS, Phase 3 NOT_STARTED.**

**CHG-022 · 10/12/2026 · Phase 2 DONE.** TASK-002A–002F DONE. Năm deliverable theo PLAN đã hoàn thành trong bốn tệp chính, kèm ba hồ sơ hỗ trợ. P2-AC-01–07 ACCEPTED. P2-AC-06 có hai [quyết định PO riêng](../docs/phase_2_business_uat.md#nghiem-thu-phase-2), P2-AC-07 và REV-P2-04 có [ma trận chính thức](../docs/phase_2_business_to_data_handoff.md) với REV-F-06 PASS. 13 OQ OPEN được PO chấp nhận chuyển tiếp có điều kiện. [Bảy AC nguyên văn cùng bằng chứng cuối](../docs/phase_2_validation_report.md). Phase 3 NOT_STARTED.

### Task và cách kiểm tra

| Task | Phụ thuộc và nội dung trình PO quyết định | Điều kiện nghiệm thu và cách kiểm tra |
|---|---|---|
| TASK-002A · Matching & Duplicate | DEC-002, DEC-006. Xác định bằng chứng nhận diện cùng giao dịch, điều kiện dùng khóa chung hoặc 1:1, cấp xét trùng và xử lý thiếu mã hay nhiều ứng viên. | Lần tay ca một ứng viên, thiếu mỗi phía, thiếu mã, nhiều ứng viên, lặp mã giao dịch và lặp mã tham chiếu. Giữ nguyên mã như `0012`. Kiểm tra cả bốn tình huống của REV-P2-01 bên dưới. |
| TASK-002B · Amount & Fees | Sau A, xét DEC-003, DEC-004 về gross/net, chiều tiền, tiền tệ, ngưỡng nếu áp dụng và bằng chứng phí cấp giao dịch. | Tính tay VND chính xác. So hai ca có cùng độ chênh nhưng khác chứng từ phí, xét khác tiền tệ, chưa rõ gross/net và dưới/bằng/trên ngưỡng nếu PO chọn. Truy lại từng số tiền gốc. |
| TASK-002C · Timing | Sau A, xét DEC-005 về hai sự kiện được so, múi giờ, ngưỡng, toán tử biên và kỳ ghi nhận. | Đặt hai mốc lên cùng trục thời gian. Rà ca cùng thời điểm viết khác múi giờ, thiếu mốc, qua kỳ và dưới/bằng/trên ngưỡng đã chọn. Ví dụ lớn hơn 48 giờ trong KH8 chờ PO quyết định. |
| TASK-002D · Exception Classification & Decision Table | Sau A–C. PO quyết định điều kiện chuyển rà, tập kết quả và bằng chứng cần hiển thị. Theo REV-P2-03, chuẩn hóa trạng thái, thứ tự ưu tiên và xử lý nhiều dấu hiệu đồng thời đều cần quyết định PO trước khi thành quy tắc chính thức. | Đối chiếu từng dòng điều kiện với kết quả, bằng chứng, phần còn thiếu và UAT ID. Kiểm tra khoảng trống, chồng lấn, hai ca thiếu phía đối xứng và ca có ít nhất hai dấu hiệu. |
| TASK-002E · KPI & Business Summary | Sau A–D, xét DEC-007 về chỉ số, đơn vị đếm, tử số, mẫu số, kỳ và tập khoản đóng góp. | Hai lượt tính độc lập từ cùng chi tiết cho cùng kết quả. Kiểm tra trùng, nhiều dấu hiệu, tập rỗng, mẫu số bằng 0 và lý do tính hoặc loại từng khoản. |
| TASK-002F · Business Rules Validation & HUMAN UAT | Sau A–E. Rà bốn đầu ra, quyết định chi tiết, ma trận truy vết và hồ sơ UAT. PO quyết định nghiệm thu, làm lại và đóng giai đoạn. | Đi xuôi từ nhu cầu đến UAT và đi ngược từ một kết quả, ngoại lệ và số tổng đến nguồn, BR và quyết định. Đối chiếu từng AC. Theo REV-P2-04, kiểm tra P2-AC-07 cho từng BR, nêu phần có thể bàn giao, phần bị chặn và căn cứ. |

**REV-P2-01 · Bằng chứng tại TASK-002A.** Với cùng một nguồn được nhập lại, BA/PO phải lần từng lần xuất hiện về ghi nhận gốc và chỉ ra bằng chứng nhập lặp. Với giao dịch trùng thực sự, phải truy từng ghi nhận và dẫn tiêu chí trùng được PO chọn. Với nhiều giao dịch hợp lệ cùng `reference_id`, phải truy riêng từng giao dịch và nêu căn cứ phân biệt. Khi bằng chứng chưa đủ, chỉ ra kết luận còn mở, bằng chứng thiếu và mọi ghi nhận cần rà. Không mặc định xóa dòng hoặc chọn ứng viên trước quyết định PO. Cơ chế ingest và deduplication kỹ thuật nằm ngoài task.

### Năm deliverable trong bốn tệp dự kiến

| Đường dẫn được duyệt trong PLAN | Deliverable và task phụ trách |
|---|---|
| `docs/phase_2_business_rules.md` | Business Requirements & Business Rules Specification (A–C) và Requirements Traceability Matrix (F hoàn thiện). Mỗi dòng ma trận nối DEC-001 → vai trò và nhu cầu → đầu ra MVP → yêu cầu → quyết định chi tiết → BR → UAT → bằng chứng PO. |
| `docs/phase_2_decision_table.md` | Decision Table / Exception Classification (D). Ghi tổ hợp điều kiện, kết quả, dấu hiệu đồng thời, bằng chứng và liên kết BR/UAT. |
| `docs/phase_2_kpi_dictionary.md` | KPI Dictionary (E). Ghi mục đích, đơn vị, kỳ, công thức, điều kiện tính/loại, trường hợp biên và ví dụ tính lại. |
| `docs/phase_2_business_uat.md` | Business UAT Scenarios (A–E bổ sung ca tương ứng, F hoàn thiện). Ghi vai trò, ghi nhận nguồn giả lập, bước rà, kỳ vọng, kết quả thực tế và bằng chứng nghiệm thu. |

**Mẫu Business Rule, gồm 13 trường.** (1) Rule ID, (2) mục tiêu nghiệp vụ, (3) nguồn và Decision ID, (4) điều kiện tiên quyết, (5) đầu vào, (6) logic nghiệp vụ, (7) kết quả mong đợi, (8) ngoại lệ, (9) trường hợp biên, (10) tình huống và UAT ID, (11) bằng chứng phê duyệt gồm người duyệt, ngày, chỉ dẫn và phạm vi hiệu lực, (12) Applicability, (13) Non-conclusion conditions.

**REV-P2-02 · Kiểm tra hai trường bổ sung.** Với Applicability, ghi đối tượng, nguồn, tình huống áp dụng và giới hạn. BA/PO thử một tình huống trong phạm vi và một tình huống ngoài phạm vi. Với Non-conclusion conditions, ghi bằng chứng thiếu, mâu thuẫn hoặc chưa phân biệt được các khả năng trong phạm vi, kết luận phải để mở và ghi nhận cần truy lại. UAT phải cho thấy người rà xác định được căn cứ còn thiếu.

### Tiêu chí nghiệm thu đã duyệt trong PLAN

| ID | Điều kiện PO sẽ nghiệm thu |
|---|---|
| P2-AC-01 | Ma trận bao phủ hai vai trò, hai nguồn và bốn đầu ra. Mỗi đầu ra có nhu cầu người dùng và ít nhất một ca UAT. |
| P2-AC-02 | DEC-002–007 đều có kết quả xử lý rõ. Mỗi BR dùng để triển khai có đủ 13 trường và bằng chứng quyết định PO đúng phạm vi. Phần để sau có quyết định cùng ảnh hưởng đến bàn giao. |
| P2-AC-03 | BA/PO tái hiện được ví dụ đầu vào, kết quả kỳ vọng và cách nhận biết ngoại lệ của từng BR. Bảng quyết định giải thích được ca thiếu một phía, thiếu chứng từ, biên và nhiều dấu hiệu thuộc phạm vi đã duyệt. |
| P2-AC-04 | Từ kết quả hoặc ngoại lệ, truy được từng ghi nhận nguồn hiện có, phía thiếu và BR áp dụng. Ví dụ bảo toàn mã dạng chuỗi, giá trị VND chính xác và ngữ nghĩa thời gian theo quy ước `Asia/Ho_Chi_Minh`. |
| P2-AC-05 | BA/PO tính lại từng KPI đã chọn từ chi tiết, khớp kỳ vọng và giải thích từng khoản tính vào hoặc loại ra. |
| P2-AC-06 | Báo cáo F đối chiếu từng AC với bằng chứng thực tế và nêu phần chưa kiểm chứng. PO ghi kết quả HUMAN UAT và quyết định nghiệm thu hoặc làm lại. |
| P2-AC-07 | **Business-to-Data Handoff.** Với từng BR dự kiến bàn giao, F kiểm tra đặc tả và ma trận có đủ căn cứ để xác định yêu cầu dữ liệu, thông tin cần từ từng nguồn, ý nghĩa nghiệp vụ, quy tắc chất lượng và yêu cầu truy vết về từng ghi nhận nguồn. Mỗi nội dung có căn cứ hoặc được ghi rõ là vấn đề mở. |

Theo REV-P2-04, mỗi vấn đề mở khi bàn giao phải ghi đủ (1) nội dung chưa quyết định, (2) người có thẩm quyền quyết định, (3) BR, UAT và đầu ra bị ảnh hưởng, (4) ảnh hưởng với Phase 3, kể cả yêu cầu dữ liệu chưa thể xác định hoặc kiểm chứng, (5) điều kiện cần xử lý trước khi bàn giao phần liên quan. Handoff dừng ở nghiệp vụ. Schema, database và thực hiện Phase 3 nằm ngoài phạm vi.

**Cổng phê duyệt và HUMAN UAT.** Mỗi task theo PLAN → HUMAN APPROVAL → IMPLEMENT → TEST → HUMAN UAT → ACCEPT / REWORK. PO giao riêng trước khi sửa tệp. Tài liệu đang soạn mang nhãn `DRAFT`, phương án chờ chọn là `PROPOSED`, giả định là `ASSUMPTION`, câu hỏi chờ quyết định là `OPEN QUESTION`. Chỉ dùng `APPROVED` khi có bằng chứng PO đúng phạm vi. Khi thiếu quyết định ảnh hưởng kết quả, báo phần bị chặn và BR/UAT phụ thuộc. Trong HUMAN UAT, BA/PO đóng vai hai người dùng mô phỏng, lần tay ví dụ giả lập, truy nguồn và tính lại tổng. AI báo kết quả theo [AGENTS.md](../AGENTS.md). PO nghiệm thu đặc tả trên giấy và quyết định riêng việc đóng giai đoạn.

**Kiến thức BA/DA chuẩn bị theo task.** A phân biệt mã dòng, mã giao dịch và mã tham chiếu. B đọc gross/net, đối chiếu phí và chứng từ. C phân biệt sự kiện, múi giờ và biên. D rà điều kiện chồng lấn và bằng chứng nguyên nhân. E xác định đơn vị đếm và tính lại tổng từ chi tiết. F thực hành viết kỳ vọng độc lập, truy vết hai chiều và kiểm tra căn cứ bàn giao.

## Giai đoạn 3

**Closure ngày 15/12/2026 · DONE WITH APPROVED EXCEPTIONS theo CHG-030.** Đã đóng 6/6 task và nghiệm thu 10/10 deliverable. Quyết định cuối cho từng Phase AC và điều kiện bàn giao ở [mục đóng Phase 3](#đóng-phase-3-tại-chg-030).

**Đặc tả dữ liệu · PLAN `APPROVED` · Giai đoạn `IN_PROGRESS` tại CHG-023.** Ngày 10/12/2026, sau PLAN REVIEW PASS của ChatGPT Reviewer, PO phê duyệt PLAN và cấp quyền kích hoạt governance theo «PAYRECON — PHASE 3 GOVERNANCE ACTIVATION». Mỗi task chờ PO giao riêng sau khi đầu vào phụ thuộc đã được nghiệm thu. Tại mốc kích hoạt, cả sáu task chưa bắt đầu và toàn bộ AC cấp task, cấp phase đều chờ nghiệm thu.

**Đầu vào và phạm vi.** Demo MVP A theo KH8 dùng hai nguồn giao dịch giả lập I/P và chứng từ. [Handoff CHG-022](../docs/phase_2_business_to_data_handoff.md) bàn giao 20 REQ, 26 BR, 18 BDR, 11 DQ và 79 cặp BR–BDR (77 trực tiếp, 2 gián tiếp). DEC-001–007 và DEC-010 đã duyệt trong demo. OQ-F-01–13 tiếp tục OPEN theo owner và điều kiện chặn từng mục. Phase 3 đặc tả dữ liệu ở mức logic cho Reconciliation Results, Exception List, Source Traceability và Business Summary. Thiết kế giải pháp, cấu trúc và công nghệ thuộc Phase 4 (DEC-008/009 còn PROPOSED). Phát triển và kiểm thử phần mềm thuộc các giai đoạn triển khai sau.

### Thứ tự thực hiện, tệp đầu ra và Acceptance Criteria cấp task

| Task theo thứ tự | Trạng thái | Dependency | Tệp đầu ra đã duyệt | Acceptance Criterion và cách kiểm |
|---|---|---|---|---|
| TASK-003A — Source Specification & Logical Data Model | `DONE` | Handoff CHG-022 và PO giao A | `docs/phase_3_source_specification.md` | A-AC — Hai hợp đồng nguồn, chứng từ, owner, grain và cardinality có điều kiện. BA lần một cặp 1:1, một nhóm cạnh tranh và một dòng thiếu phía từ bản xuất qua gốc/lần xuất, ứng viên đến đơn vị đối soát. |
| TASK-003B — Data Dictionary & Field Mapping | `DONE` | A | `docs/phase_3_data_dictionary.md` và `docs/phase_3_field_mapping.md` | B-AC — Đủ 18 BDR. Mỗi trường input và trường của bốn đầu ra có định nghĩa, grain, đơn vị, nguồn/phiếu hoặc phép suy dẫn, điều kiện dùng và nhánh thiếu/sai. BA kiểm hai chiều từ header nguồn đến trường đích. |
| TASK-003C — Data Quality, Evidence, Lineage & Version | `DONE` | A–B | `docs/phase_3_data_quality_and_lineage.md` | C-AC — Mỗi DQ-01–11 có điều kiện đạt, ca đạt/lỗi, cách kiểm, ảnh hưởng và xử lý tiếp. Truy một số tổng, một Reason nhiều vị trí, một phía thiếu và một kết quả đổi giữa T0/T1. |
| TASK-003D — Synthetic Data & Expected Results | `DONE` | A–C và PO cấp quyền tạo mẫu | `docs/phase_3_synthetic_verification_pack.md`, `data/sample/phase_3/internal_transactions.csv` và `data/sample/phase_3/provider_settlements.csv` | D-AC — Manifest nhận diện hai CSV raw, đầy đủ nội dung phiếu, version, hiệu lực, scope, kỳ và T. Chốt expected theo W trước actual. Mỗi dữ kiện cần cho ca dương có vị trí, mỗi ca âm chỉ rõ chứng cứ cố ý thiếu. |
| TASK-003E — Traceability & Raw-to-Summary Verification | `DONE` — WITH APPROVED EXCEPTION | A–D | `docs/phase_3_traceability_matrix.md` và `docs/phase_3_validation_report.md` | E-AC — So đúng 79 cặp và loại T/G ở cả hai chiều. Từ cùng raw/evidence, dựng độc lập bốn đầu ra, tính lại 13 nhóm KPI và so actual/expected đến thành viên, khoản, vị trí, version. Mỗi sai khác có bằng chứng, tác động và kết quả xử lý. |
| TASK-003F — HUMAN UAT & Handoff | `DONE` | A–E | `docs/phase_3_human_uat_and_handoff.md` | F-AC — Reviewer có thể tái kiểm. PO có dữ kiện, hướng dẫn và phiếu để rà trong hai vai trò, ghi kết quả từng P3-AC và quyết định cấp task/cấp phase. Handoff nhận diện đúng bản nghiệm thu và điều kiện còn mở. |

### Nghiệm thu TASK-003A tại CHG-024

Ngày 10/12/2026, theo «PAYRECON — TASK-003A CLOSURE», PO chấp nhận [đặc tả nguồn và mô hình dữ liệu logic](../docs/phase_3_source_specification.md) và cấp quyền đóng TASK-003A. Tiến độ nghiệm thu Giai đoạn 3 là **1/6 task** và **0/7 Phase AC**. P3-AC-01 tiếp tục chờ walkthrough 003F và quyết định của PO.

| Mốc | Kết quả | Căn cứ |
|---|---|---|
| Phê duyệt PLAN chi tiết | PLAN APPROVED | PO duyệt phạm vi, A-AC và REV-003A-01–03 trước khi giao triển khai. |
| Kiểm chứng tài liệu của AI | AI VERIFICATION PASS | §6 đối chiếu năm nhóm walkthrough F01, F09, F08, F10/F11 và F20 với fixture Phase 2. |
| Review của ChatGPT Reviewer | CHATGPT REVIEW PASS | PO chấp nhận kết quả review và ba lưu ý chuyển tiếp dưới đây. |
| HUMAN UAT của PO | HUMAN UAT ACCEPTED | PO trực tiếp nghiệm thu và chấp nhận 6/6 nội dung của phiếu TASK-003A. |
| Quyết định nghiệm thu task | A-AC ACCEPTED · TASK-003A DONE | PO chấp nhận deliverable và nghiệm thu A-AC ngày 10/12/2026. |

**Kết quả đối chiếu yêu cầu Reviewer trong phạm vi 003A**

| Yêu cầu | Kết quả kiểm chứng |
|---|---|
| REV-P3-01 | Đạt phần 003A về owner, nguồn, grain và cardinality. F20 phân biệt Reason ở cấp đơn vị × mã với Reason Occurrence ở cấp đơn vị × mã × vị trí trong snapshot. Với A_VALUE, P(c)=0, A(c)=1, V(c)=2. |
| REV-003A-01 | Đạt. Một Raw Occurrence liên hệ 0..1 Source Original đã chứng minh. F10/F11 kiểm riêng danh tính gốc và tính nguyên vẹn. |
| REV-003A-02 | Đạt. Sáu chiều đánh giá truy được về BR, raw và chứng từ tại T. F06 có primary E_CONFLICT và outcome EXCEPTION dựa trên Timing. |
| REV-003A-03 | Đạt. §7 của deliverable giữ nguyên A-AC chính thức và ghi riêng phương pháp đối chiếu. |

**Ba lưu ý chuyển tiếp đã được PO chấp nhận.** Các mục này dành cho công việc sau closure, TASK-003A đã đủ điều kiện đóng.

1. Tại TASK-003B/C, làm rõ cardinality hai chiều giữa Raw Occurrence và Candidate trong cùng snapshot.
2. Khi lập Data Dictionary và Field Mapping, ghi tường minh danh tính Source Original đã xác minh hoặc chưa xác minh.
3. Ưu tiên đường dẫn tương đối trong tài liệu repository để tăng khả năng bàn giao.

TASK-003B–F chờ PO giao riêng. 13 OQ tiếp tục OPEN theo điều kiện carry-forward tại CHG-022. DEC-008/009 tiếp tục PROPOSED.

### Nghiệm thu TASK-003B tại CHG-025

Ngày 10/12/2026, theo «PAYRECON — TASK-003B GOVERNANCE CLOSURE», PO chấp nhận [Data Dictionary](../docs/phase_3_data_dictionary.md) và [Field Mapping](../docs/phase_3_field_mapping.md) sau targeted rework. PO nghiệm thu **B-AC ACCEPTED** và cấp quyền đóng **TASK-003B DONE**.

| Mốc | Kết quả và bằng chứng |
|---|---|
| PLAN và quyền triển khai | PLAN APPROVED · IMPLEMENTATION AUTHORIZED theo phạm vi TASK-003B. |
| AI Verification | AI VERIFICATION PASS ở cấp đặc tả. 86 Field ID và 86 Mapping ID, 410 quan hệ input → mapping khớp hai chiều. Cả 66 trường dùng trực tiếp trong bốn đầu ra đều có mapping. Số ID trùng, tham chiếu treo và vòng lặp phụ thuộc đều bằng 0. |
| Traceability và độ phủ | 79 cặp BR–BDR (77 trực tiếp, 2 gián tiếp), 293 lượt viện dẫn hợp lệ. Đủ 18/18 BDR, có tham chiếu 11/11 DQ và bao phủ 13/13 nhóm KPI. |
| Initial Review và targeted rework | ChatGPT Reviewer yêu cầu sửa REV-003B-05–07. AI hoàn thành targeted rework và đối chiếu lại W01–W10 với fixture Phase 2. REGRESSION VERIFICATION W01–W10 PASS ở cấp tài liệu. |
| ChatGPT Reviewer | CHATGPT FINAL RE-REVIEW PASS sau rework. PO chấp nhận kết quả và cả bảy yêu cầu REV-003B-01–07. |
| HUMAN UAT | HUMAN UAT ACCEPTED 6/6 nội dung do PO trực tiếp nghiệm thu ngày 10/12/2026. |

| Yêu cầu | Kết quả trong phạm vi 003B | Căn cứ |
|---|---|---|
| REV-003B-01 | SATISFIED | Sổ Raw Occurrence bao quát cả vị trí đã gán và chưa gán Candidate, có locator và lý do cho nhánh chưa gán. |
| REV-003B-02 | SATISFIED | Hai chỉ mục mapping khớp với các định nghĩa, từ input đến target và từ target về từng input. |
| REV-003B-03 | SATISFIED | Data Dictionary §2 phân biệt bảy ngữ nghĩa giá trị. W04, W05 và W09 đối chiếu số 0 có căn cứ, thiếu dữ kiện và trường hợp ngoài miền. |
| REV-003B-04 | SATISFIED | 13 nhóm KPI có miền áp dụng, thành viên và điều kiện công bố. OQ-F-09 giữ điều kiện chặn tại điểm giữa khi làm tròn. |
| REV-003B-05 · Grain consistency | SATISFIED | Mỗi đơn vị × chiều × snapshot có một đánh giá. Mỗi đơn vị × mã × snapshot có một mã với các vị trí phát sinh. W08 cho A_VALUE có P(c)=0, A(c)=1, V(c)=2. |
| REV-003B-06 · Unit membership | SATISFIED | FLD-A-009 và FM-A-28 nhận diện loại unit, tập Candidate, phía, cardinality và đường truy đến mọi Raw Occurrence trong snapshot. F10, F11 và F19 kiểm cặp, nhóm và thay đổi giữa hai snapshot. |
| REV-003B-07 · KPI semantics | SATISFIED | Vai trò KPI-02–06 khớp DEC-007. Trên W, KPI-12 có H=8, hai tổng bằng 172801 giây, hai trung bình bằng 21600,125 giây và max độ lớn bằng 172801 giây. |

**REV-P3-01 và ba lưu ý CHG-024.** PO chấp nhận phần 003B về owner, nguồn cung cấp, grain và cardinality. Ba lưu ý đã được xử lý trong hai deliverable: (1) mỗi Raw Occurrence thuộc 0..1 Candidate tại một snapshot, mỗi Candidate truy được về 1..n Raw Occurrence cùng phía; (2) Data Dictionary và Field Mapping ghi rõ Source Original đã xác minh hoặc còn nghi vấn cùng căn cứ; (3) liên kết tài liệu repository dùng đường dẫn tương đối.

**Bàn giao cho TASK-003C.** Khi PO giao task, dùng Field Mapping để kiểm các Raw Occurrence chưa gán Candidate, tính đầy đủ và hiệu lực của chứng từ, khoản Fee/Adjustment tranh chấp, Reason và việc chọn Primary Reason. Đối chiếu membership theo từng snapshot, kiểm grain để tránh nhân bản và lần từ mỗi KPI Contribution về raw cùng evidence. Giữ điều kiện giới hạn công bố khi dữ liệu thiếu hoặc căn cứ chưa đủ.

**Trạng thái tại CHG-025.** Phase 3 IN_PROGRESS. PO đã nghiệm thu **2/6 task** (A và B) và **0/7 Phase AC**. P3-AC-02 cùng sáu Phase AC còn lại chờ quyết định cấp phase của PO. TASK-003C–F đều NOT_STARTED và chờ quyền triển khai riêng. OQ-F-01–13 tiếp tục OPEN theo điều kiện CHG-022. DEC-008/009 tiếp tục PROPOSED.

### Nghiệm thu TASK-003C tại CHG-026

Ngày 10/12/2026, theo «PAYRECON — TASK-003C GOVERNANCE CLOSURE», PO chấp nhận [Data Quality, Evidence, Lineage & Version Control](../docs/phase_3_data_quality_and_lineage.md), nghiệm thu **C-AC ACCEPTED** và cấp quyền đóng **TASK-003C DONE**. SHA-256 của bản nghiệm thu là `A21DA25816680959534B604297B2E2B80DA9B7DEB106725ECB0A1B4D0954CC52`.

| Mốc | Kết quả và căn cứ |
|---|---|
| PLAN và quyền triển khai | PLAN APPROVED · IMPLEMENTATION AUTHORIZED cho TASK-003C và REV-003C-01–04. |
| Kiểm chứng đặc tả của AI | AI VERIFICATION PASS. Tài liệu có 470 dòng, tám phần, 11/11 DQ gốc và 16 phép kiểm con. V01–V47 đủ 47 ID phân biệt. Actual khớp expected ở 47/47 lượt, gồm 23 lượt dữ kiện đạt DQ và 24 lượt dữ kiện hoặc tiền đề DQ FAIL được phát hiện và xử lý đúng. |
| Đối chiếu 003B | 74 Field ID và 74 Mapping ID được tham chiếu hợp lệ trên baseline 86 Field ID, 86 Mapping ID và 410 quan hệ mapping. Báo cáo Codex xác nhận 18 liên kết tương đối có đích. |
| Review độc lập cấp tài liệu | CHATGPT FULL REVIEW PASS. PO chấp nhận REV-003C-01–04 cùng lưu ý về C-AC dưới đây. |
| HUMAN UAT của PO | HUMAN UAT ACCEPTED 6/6 nội dung ngày 10/12/2026. PO chấp nhận deliverable và nghiệm thu C-AC ở cấp task. |

**Bốn walkthrough C-AC đã đạt**

| Walkthrough | Kết quả được chấp nhận |
|---|---|
| A · Financial Lineage · F02 | Một khoản Fee 2000 VND và Adjustment +500 VND. Gross 100000 VND cho Expected Net = Actual Net = 98500 VND, residual 0. B21 kiểm độc lập hai phiếu của cùng một khoản phí, chỉ tính khoản một lần. |
| B · Reason Lineage · F20 | Một Reconciliation Unit có primary M_MULTI và additional A_VALUE. A_VALUE dẫn về P/7 và P/8; P(c)=0, A(c)=1, V(c)=2. |
| C · Missing Side · F08 | Unit 1:0, DT-D-04, INCONCLUSIVE, M_NO_P. Đường truy dẫn đến I1 và phạm vi P đã thực sự rà. |
| D · Version Lineage · F19 | T0 có một nhóm 1:2, INCONCLUSIVE, B=0/1. T1 có một cặp 1:1, RECONCILED, B=1/1. Cả hai snapshot giữ đúng membership, raw và evidence tại T tương ứng, truy được P1 và P2. |

| Yêu cầu Reviewer | Kết quả trong phạm vi 003C |
|---|---|
| REV-003C-01 | SATISFIED · PASS về nội dung C-AC. PO chấp nhận lưu ý governance bên dưới. |
| REV-003C-02 | SATISFIED · Raw Integrity PASS. Đối chiếu header, locator, nhánh chưa gán và vùng raw lỗi trên từng phần tử. |
| REV-003C-03 | SATISFIED · PASS về phân biệt kết quả kiểm DQ, Business Assessment và AI Verification. |
| REV-003C-04 | SATISFIED · PASS về lineage, membership và grain qua bốn walkthrough và đối chứng E49/E51. |

**Lưu ý governance về REV-003C-01.** Các bản PLAN lịch sử có cách diễn đạt C-AC khác nhau. Codex đã đối chiếu tại local và báo cáo câu C-AC trong deliverable khớp nguyên văn checklist hiện hành. ChatGPT Reviewer xác nhận nội dung đáp ứng đầy đủ yêu cầu nghiệp vụ; Reviewer chưa xác minh độc lập checklist tại local. PO chấp nhận lưu ý này. Quyết định closure bảo toàn nguyên văn C-AC hiện hành và toàn bộ tiêu chí đã duyệt.

**Bàn giao từ CHG-024/025.** PO chấp nhận đủ 11/11 nội dung được đối chiếu ở §8 của deliverable: (1) cardinality hai chiều Raw Occurrence ↔ Candidate, (2) danh tính Source Original và tính nguyên vẹn, (3) raw chưa gán, (4) độ đầy đủ và hiệu lực evidence, (5) tranh chấp Fee/Adjustment, (6) Reason, Reason Occurrence và Primary Reason, (7) membership giữa các snapshot, (8) grain và kiểm soát nhân bản, (9) KPI Contribution truy về raw/evidence, (10) giới hạn công bố và (11) đường dẫn tương đối.

**Phạm vi bàn giao khi PO giao riêng từng task**

| Task nhận | Nội dung bàn giao |
|---|---|
| TASK-003D | Hai CSV synthetic theo source contract và Supporting Evidence tương ứng. Manifest xác định scope, C, T, version, raw locator, membership và snapshot tiền nhiệm. Bao phủ ca hợp lệ, thiếu, sai, tranh chấp, ngoài miền; kiểm kê header, Raw Occurrence và vùng lỗi. Chốt expected trước actual và lưu oracle riêng để input chỉ chứa raw/evidence. Outcome, reason và KPI kỳ vọng thuộc oracle. Giữ W và điều kiện chặn của các OQ liên quan. |
| TASK-003E | Dựng actual độc lập trên cùng raw/evidence. Kiểm tính toàn vẹn byte của CSV và đối chiếu từng thành viên, khoản, vị trí, version trước số tổng. Kiểm raw-to-summary cho bốn đầu ra, traceability toàn phase, 13 nhóm KPI và điều kiện công bố. Ghi sai khác, đường truy còn thiếu và giới hạn kiểm chứng. |

E40/F25 tái lập Summary từ chi tiết W; bằng chứng 003C dừng ở fixture và đặc tả. Việc kiểm toàn luồng trên một bộ raw/evidence đầy đủ thuộc 003D/E.

**Trạng thái tại CHG-026.** Phase 3 IN_PROGRESS. PO đã nghiệm thu **3/6 task** (A, B, C) và **0/7 Phase AC**. P3-AC-03, P3-AC-06 và các Phase AC còn lại chờ quyết định cấp phase. TASK-003D–F đều NOT_STARTED và chờ PO cấp quyền triển khai. OQ-F-01–13 tiếp tục OPEN theo điều kiện CHG-022. DEC-008/009 tiếp tục PROPOSED.

### Nghiệm thu TASK-003D và freeze tại CHG-027

Ngày **11/12/2026**, theo «PAYRECON — TASK-003D GOVERNANCE CLOSURE & FREEZE», PO chấp nhận ba deliverable, nghiệm thu **D-AC ACCEPTED**, quyết định **TASK-003D DONE** và phê duyệt freeze phiên bản dưới đây. Câu chữ D-AC trong bảng task tiếp tục là căn cứ nghiệm thu.

| Mốc đánh giá | Kết quả và người xác nhận |
|---|---|
| PLAN và triển khai | PO phê duyệt PLAN chi tiết và cấp quyền triển khai TASK-003D. |
| Review và rework | ChatGPT Full Review yêu cầu MINOR REWORK. AI hoàn thành rework REV-003D-06–08. |
| AI Verification | PASS 17/17 đối với tính toàn vẹn, khả năng tái lập và tính nhất quán của verification pack. |
| ChatGPT Final Re-review | PASS sau rework. Reviewer xác minh nội dung nghiệp vụ; riêng đối chiếu nguyên văn D-AC với checklist local căn cứ vào báo cáo Codex. |
| HUMAN UAT | PO thực hiện và xác nhận ACCEPTED 6/6 nội dung. |
| Quyết định PO | D-AC ACCEPTED, REV-003D-01–08 SATISFIED, PO FREEZE APPROVED và TASK-003D DONE. |

**Freeze record.** Dataset `DS-01`, scenario chuẩn `SC-00`, version `v1`, scope `A-12` thuộc Demo MVP A, kỳ C tháng 12/2026. T synthetic của fixture là `2026-12-31T23:59:59+07:00`. Ngày PO phê duyệt freeze là 11/12/2026. Trước khi ghi record, Codex đo lại các byte từ working tree và tái lập chỉ mục scenario theo §7 của pack. Cả 11 SHA-256 khớp bản Reviewer xác minh và PO phê duyệt.

| File hoặc nội dung | Byte | SHA-256 |
|---|---:|---|
| [data/sample/phase_3/internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | 556 | `833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92` |
| [data/sample/phase_3/provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | 579 | `283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e` |
| [docs/phase_3_synthetic_verification_pack.md](../docs/phase_3_synthetic_verification_pack.md) | 96134 | `0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270` |
| MANIFEST | 1373 | `bb8ee34b80191fecf0091fcbafbfa88338536e57b54149eb11a4f279094f677a` |
| RAW | 717 | `448cb415d5191e48ba46ae697c33e93e5114533e9ce41987f38982a6b0c26ecf` |
| EVIDENCE | 6222 | `8fd6e9246eea72f94f64bb0b09832f4f4684427de677802c787abb1af4a6b0c5` |
| SCENARIOS | 37812 | `f76717c392ccf715befbbf0214a2ed29c732b9dc68e7752f38bc8fbfebcd9f8f` |
| clean | 46124 | `8f4d67a8a781279112228c7b471afa336ea96233c2bb4a7bf63df7a0eb540ab3` |
| delivery | 47259 | `118ea8c19475c59a916368cfecb986d2c0e6afe82adcfe10d54115928a3ab060` |
| ORACLE | 28519 | `157ade3fef2881770d0120a0606dfd5a832b049404edef61b1cb50baff85b8a2` |
| Chỉ mục raw scenario | 8583 | `f852fef68311362716d0f210016caafe691ccd3de872faa7241766118612529b` |

Các body dùng UTF-8, LF và biên marker tại §7 của pack. `clean` nối MANIFEST → RAW → EVIDENCE → SCENARIOS; `delivery` nối CSV I → CSV P → clean. Chỉ mục raw là JSON canonical của các digest theo scenario, version và phía I/P. Freeze có hiệu lực quản trị theo các hash trên. Các nhãn DRAFT và READY FOR RE-REVIEW trong file thuộc bản đã trình duyệt; governance ghi nhận quyết định chính thức. Trạng thái Git của ba file tại thời điểm freeze là untracked, chưa có khóa kỹ thuật. Mọi sửa đổi sau freeze cần quyền riêng của PO, giữ bản cũ truy hồi được, tạo version mới, ghi lý do, phạm vi và tác động, review và freeze lại trước lần so actual. Giữ oracle đã chốt để điều tra mọi sai khác với actual.

**Bằng chứng được nghiệm thu.** Hai header riêng và 18 Raw Occurrence (9 I, 9 P), 21 Evidence ID cơ sở. Bộ W có 8 cặp và 2 unit đánh giá phạm vi riêng, tổng 10 Reconciliation Unit, 60 đánh giá theo chiều và 5 vị trí phát sinh Reason. Oracle đặc tả Reconciliation Results, Exception List, Source Traceability, Business Summary và đủ 13 nhóm KPI. Catalog có 54 scenario, 58 snapshot kể cả 4 bản v2, không tính SC-00; 6 thao tác byte và 91 chỉ dẫn evidence disposition. Bằng chứng này xác minh verification pack; integrated actual và đối chiếu độc lập thuộc 003E.

| Reviewer Requirement | Nội dung được PO chấp nhận · SATISFIED |
|---|---|
| REV-003D-01 | Bảo toàn D-AC và toàn bộ yêu cầu của PLAN; giới hạn đối chiếu local của Reviewer được ghi ở bảng mốc đánh giá. |
| REV-003D-02 | Raw và evidence đủ locator, version, hiệu lực cho ca dương; ca âm nêu phần cố ý thiếu. |
| REV-003D-03 | Reason Occurrence theo đúng unit × mã × vị trí; W có 5 vị trí, F20 phân biệt một mã tại hai vị trí. |
| REV-003D-04 | Tái lập 54 scenario từ projection, literal và thao tác byte, truy được view về bản cha. |
| REV-003D-05 | Chốt input/evidence, lập expected trước actual và định danh các phần bằng digest. |
| REV-003D-06 | Sổ disposition ấn định KEEP, ADD, REMOVE, REPLACE và CONFLICT cho từng mục và snapshot; tái lập được bản trước khi đổi hiệu lực. |
| REV-003D-07 | SC-19a phân biệt raw chưa gán, Candidate và unit theo chứng từ trong scope đã rà. |
| REV-003D-08 | Có thể trích input sạch và tái lập thao tác byte mà không cần mở oracle. |

**Giới hạn của SC-19a.** Tại T, R={I/2,P/2}, G={P/2}, U={I/2}. P/2 dẫn tới Candidate CP2 và unit UP; Ω quan sát={UP}. I/2 giữ raw, danh tính gốc, xác nhận nguyên vẹn và chứng từ hold, chờ chủ I xác minh phân bổ lô. Nhánh chưa gán chỉ lập mục DQ/lineage. UP là INCONCLUSIVE, primary M_NO_I trong tập đã ký phân bổ và đã rà tại T; việc giao dịch I có thực sự tồn tại vẫn chưa kết luận. B=0/1 và Uᵢ/I=1/1 chỉ trên phần đã rà. Mẫu coverage cấp cặp bằng 0 nên tỷ lệ chưa xác định. Hoãn công bố KPI toàn kỳ phụ thuộc phân bổ I/2. Kết quả trên chỉ áp dụng cho fixture SC-19a.

**Bàn giao TASK-003E khi PO cấp quyền riêng.**

1. Ma trận traceability kế thừa CHG-024/025/026 và 003D: 20 REQ, 26 BR, 18 BDR, 11 DQ, 79 cặp BR–BDR (77 trực tiếp, 2 gián tiếp), 16 MAP-D, 21 reason, 6 DT ID theo 7 bước, 13 nhóm KPI, 86 Field ID, 86 Mapping ID và 410 quan hệ input → mapping. Theo từng liên kết giữ grain, owner, membership, khoản, vị trí, lineage, snapshot, version và điều kiện carry-forward.
2. Người giữ oracle kiểm digest trước giao, chuẩn bị workspace và ngữ cảnh riêng. Chỉ cung cấp hai CSV frozen, bốn body clean và các đoạn quy tắc cần thiết đã rà bỏ ví dụ tiết lộ đáp án. Kiểm quyền đọc repository, tài liệu và hội thoại chứa oracle. Ghi người tiếp cận, thời điểm, version và digest. Giữ riêng oracle chi tiết, W theo locator và báo cáo verification đến khi chốt actual. Nếu còn phơi lộ, ghi rõ mức độ và cách đối chứng độc lập; chỉ xác nhận mức cách ly đã kiểm được.
3. Người dựng actual đi từ raw/evidence, chốt bốn đầu ra cùng digest actual trước khi mở oracle. Đối chiếu thành viên từng phía, khoản, vị trí, snapshot/version và lineage rồi mới so tổng, 13 KPI, coverage và điều kiện công bố. Ghi mọi sai khác, kể cả trường hợp tổng bằng nhau nhưng thành viên sai, tác động và giới hạn kiểm chứng.

**Trạng thái tại CHG-027.** Phase 3 IN_PROGRESS. PO đã nghiệm thu **4/6 task** (A–D) và **0/7 Phase AC**. TASK-003E/F đều NOT_STARTED, chờ quyền riêng của PO. OQ-F-01–13 tiếp tục OPEN theo owner và điều kiện chặn hiện hành; DEC-008/009 tiếp tục PROPOSED. Quyền closure chỉ bao gồm hai cập nhật governance tại CHG-027.

### Nghiệm thu TASK-003E tại CHG-028

Ngày 15/12/2026, theo «PAYRECON — TASK-003E GOVERNANCE CLOSURE», PO đóng TASK-003E ở trạng thái **DONE — WITH APPROVED EXCEPTION**. ChatGPT Final Re-review ghi **PASS WITH APPROVED EXCEPTION**. PO thực hiện **HUMAN UAT 6/6 — ACCEPT WITH APPROVED EXCEPTION** và chấp nhận hai deliverable sau.

| Deliverable được PO nghiệm thu | SHA-256 |
|---|---|
| [Traceability Matrix](../docs/phase_3_traceability_matrix.md) | `39ca95d21c812fa9e9b81e30ce02ea8c9881659566bcc2b0fb6f147d27deadf8` |
| [Validation Report](../docs/phase_3_validation_report.md) | `fd68f14ba14b9878d80a95028e587597f101f762fed7310fc607a29bdffca713` |

| Phạm vi bằng chứng | Kết quả tại closure |
|---|---|
| Quan hệ tài liệu | 79 tuple BR–BDR khớp hai chiều (77 T + 2 G). 86 Field ID, 86 Mapping ID và 410 cạnh dependency. |
| UAT lịch sử và fixture | 206/206 UAT ID có truy vết tài liệu. 52/206 có dẫn chiếu fixture trực tiếp và 154/206 không có dẫn chiếu fixture trực tiếp. |
| Raw projection và nghiệp vụ | 59/59 snapshot có raw projection checkpoint. 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình. Actual v1–v3 đều là PARTIAL DELIVERY. |
| Ngoại lệ PO phê duyệt | 003E.3 expected/actual: NOT_PERFORMED. E-AC: PARTIAL vì mới đáp ứng phần truy vết. P3-AC-05: NOT_VERIFIED đối với raw-to-summary toàn trình. |

**REV-003E-11 và REV-003E-12: SATISFIED.** Validation Report ghi riêng hai quyết định GATE 1. Codex CLI + MXC giữ kết luận isolation BLOCKED. Với Temporary Chat Unpersonalized, PO phê duyệt GATE 1 với mức độc lập có giới hạn. Sau actual v3, PO dừng kiểm chứng độc lập và đối chiếu expected/actual.

**Carry-forward cho TASK-003F và các phase tiếp theo.** Bàn giao nguyên bản hai deliverable trên, custody của actual v1–v3 và ngoại lệ CHG-028. Mục 4 của [Validation Report](../docs/phase_3_validation_report.md) giữ bằng chứng, locator, rủi ro tồn dư và điều kiện kiểm lại đầy đủ cho từng finding. Cả bốn finding tiếp tục OPEN.

| Finding | Bằng chứng và rủi ro còn lại | Điều kiện kiểm lại nếu PO mở lại phạm vi |
|---|---|---|
| REV-003E-07 · OPEN | 171 record evidence g dùng nhầm nội dung l do ghi đè các mục cùng EV ID. Có thể quy sai occurrence về Source Original hoặc Candidate. | Đối chiếu riêng g/l theo EV ID, item, dòng nguồn và snapshot cho đủ 171 record và các liên kết phụ thuộc. |
| REV-003E-08 · OPEN | 22 ADD, 61 REPLACE và 5 CONFLICT thiếu issuer riêng (88 record). Thẩm quyền của lời xác nhận mới hoặc tranh chấp còn chưa rõ. | Đối chiếu từng lời với phiếu, issuer, phạm vi và hiệu lực. Giữ mở kết luận phụ thuộc nếu phiếu còn thiếu căn cứ. |
| REV-003E-09 · OPEN | Một số source receipt kế thừa sai scope, version hoặc số dòng. Receipt I của SC-01a/v1 ghi 9 lần thay vì 1 dòng dữ liệu. Coverage và quyết định công bố có thể sai. | Rà receipt theo phía, scope/C/T/version, digest và số dòng. Phân biệt header-only, nguồn vắng, vùng chưa parse và kiểm riêng bốn biến thể có v2. |
| REV-003E-10 · OPEN | 0/59 snapshot hoàn tất nghiệp vụ. Tính đúng của bốn đầu ra, 13 nhóm KPI, membership, khoản, vị trí, outcome và điều kiện công bố còn chưa được xác minh. | Hoàn tất và khóa independent actual trước khi mở oracle. So thành phần, version, giá trị, coverage và publication theo cùng scope/C/T/version trước khi kết luận. |

**Trạng thái tại CHG-028.** Phase 3 IN_PROGRESS. TASK-003A–D DONE, TASK-003E DONE với ngoại lệ đã duyệt, TASK-003F NOT_STARTED. Tiến độ **5/6 task (83,3%)**. **0/7 Phase AC** được nghiệm thu, chờ PO quyết định cấp phase. OQ-F-01–13 tiếp tục OPEN cùng owner và điều kiện chặn hiện hành. PLAN TASK-003F chờ PO cấp quyền riêng.

### Nghiệm thu TASK-003F tại CHG-029

Ngày 15/12/2026, theo «PAYRECON — TASK-003F GOVERNANCE CLOSURE», PO chấp nhận [Phiếu HUMAN UAT và bàn giao Phase 3](../docs/phase_3_human_uat_and_handoff.md), nghiệm thu **F-AC: ACCEPTED** và cấp quyền đóng **TASK-003F: DONE**. SHA-256 của bản PO nghiệm thu là `c6a370c78e601e6c2aed75c2f239a401863b0df20980232bf312e8567e10d2a8`. Quyết định được ghi tại governance để giữ nguyên byte của bản F.

| Nguồn xác nhận | Kết quả | Phạm vi |
|---|---|---|
| AI Verification | V01–V14 PASS | Kiểm tra tài liệu và tính toàn vẹn của bản F trình Reviewer. |
| ChatGPT Final Review TASK-003F | PASS | REV-003F-01–03 SATISFIED. |
| HUMAN UAT của PO | 7/7 PASS | HU-01 Direct Matching, HU-02 Gross/Net/Fee, HU-03 Evidence Conflict, HU-04 Version & Partition, HU-05 Business Summary, bổ sung A Data Quality và bổ sung B Publication. PO xác nhận đã rà hai vai trò và các grain trong phạm vi tài liệu. PO chưa cung cấp locator và nhận xét chi tiết. |

**Quyết định từng Phase AC của PO ngày 15/12/2026.** Nguyên văn các tiêu chí nằm trong bảng Acceptance Criteria cấp Phase 3 bên dưới.

| Tiêu chí | Quyết định PO | Phạm vi tại CHG-029 |
|---|---|---|
| P3-AC-01 | ACCEPTED | Hai vai trò, hai hợp đồng nguồn và các grain trong phạm vi tài liệu. |
| P3-AC-02 | ACCEPTED | Data Dictionary, Field Mapping và đường truy của đặc tả. |
| P3-AC-03 | PARTIAL | Có đặc tả DQ và fixture demo. Kiểm chứng thực thi toàn trình còn thiếu. |
| P3-AC-04 | ACCEPTED | Truy vết tài liệu giữa yêu cầu, BR–BDR, field, DQ/DT/KPI/UAT, scenario và đầu ra. |
| P3-AC-05 | NOT_VERIFIED | Ngoại lệ CHG-028. Chưa xác minh raw-to-summary toàn trình cho bốn đầu ra và 13 nhóm KPI. |
| P3-AC-06 | ACCEPTED | Đặc tả và fixture demo thể hiện điều kiện giữ mở, chặn công bố và giới hạn OQ. Nghiệm thu P3-AC-04/06 chỉ trong phạm vi tài liệu và fixture demo; thực thi nghiệp vụ toàn trình vẫn chưa được xác minh. |
| P3-AC-07 | PENDING | PO đã xác nhận HUMAN UAT và nghiệm thu task F. Phần quyết định đóng Phase 3 chờ PO sau Final Review. |

**Bàn giao ngoại lệ cho Final Review Phase 3.** TASK-003E DONE WITH APPROVED EXCEPTION, E-AC PARTIAL. REV-003E-07–10 OPEN, REV-003E-11/12 SATISFIED. OQ-F-01–13 tiếp tục OPEN theo owner và điều kiện chặn hiện hành. Actual v1–v3 đều PARTIAL DELIVERY. 59/59 snapshot có raw projection checkpoint, 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình. 003E.3 expected/actual: NOT_PERFORMED.

Reviewer dùng [sổ finding và điều kiện mở lại, mục 4](../docs/phase_3_validation_report.md) và [hồ sơ custody, mục 6](../docs/phase_3_human_uat_and_handoff.md) để rà rủi ro về danh tính gốc, issuer, receipt, membership, khoản, vị trí và publication. Giữ nguyên điều kiện kiểm lại từng finding đã ghi tại CHG-028. Việc mở lại cần quyền riêng của PO, phương pháp độc lập và khóa actual trước khi đối chiếu oracle. PO chịu trách nhiệm lưu custody ngoài repository gồm clean v1/v2, actual v1–v3, manifest, hồ sơ Reviewer và quyết định PO.

**Trạng thái tại CHG-029.** Đã đóng 6/6 task (100%) và nghiệm thu 10/10 deliverable; task E giữ ngoại lệ CHG-028. Phase AC: 4/7 ACCEPTED, 1/7 PARTIAL, 1/7 NOT_VERIFIED, 1/7 PENDING. Phase 3 IN_PROGRESS, chờ Final Review và quyết định đóng phase riêng của PO. Phase 4 NOT_STARTED.

### Đóng Phase 3 tại CHG-030

Ngày 15/12/2026, ChatGPT Final Review Phase 3 kết luận **PASS — CONDITIONAL PHASE CLOSURE**. Theo «PAYRECON — PHASE 3 GOVERNANCE CLOSURE», PO phê duyệt **Phase 3 DONE WITH APPROVED EXCEPTIONS**. Kết quả Final Review ghi nhận khi đóng phase là **PASS WITH APPROVED EXCEPTIONS**. [Trạng thái các phase](phase_status.md) · [Quyết định CHG-030](change_log.md)

**Phạm vi nghiệm thu.** 6/6 task A–F đã đóng (100%) và 10/10 deliverable được PO nghiệm thu. TASK-003E giữ DONE WITH APPROVED EXCEPTION, E-AC PARTIAL. HUMAN UAT cấp phase đạt 7/7 PASS theo xác nhận của PO tại CHG-029, gồm năm walkthrough và hai kiểm tra bổ sung. PO xác nhận đã rà hai vai trò và các grain trong tài liệu; chưa cung cấp locator và nhận xét chi tiết.

| Phase AC | Quyết định cuối của PO | Phạm vi và điều kiện tại closure |
|---|---|---|
| P3-AC-01 | ACCEPTED | Hai vai trò, hai hợp đồng nguồn và các grain trong tài liệu. |
| P3-AC-02 | ACCEPTED | Data Dictionary, Field Mapping và đường truy của đặc tả. |
| P3-AC-03 | PARTIAL | Ngoại lệ cấp phase được PO duyệt. Đã có đặc tả DQ và fixture demo; chưa xác minh đầy đủ thực thi DQ toàn trình. |
| P3-AC-04 | ACCEPTED | Truy vết tài liệu giữa yêu cầu, quy tắc, dữ liệu, scenario và đầu ra. |
| P3-AC-05 | NOT_VERIFIED | Ngoại lệ cấp phase được PO duyệt. Chưa kiểm chứng raw-to-summary toàn trình cho bốn đầu ra và 13 nhóm KPI. |
| P3-AC-06 | ACCEPTED | Đặc tả và fixture demo về OQ, giới hạn áp dụng và điều kiện chặn công bố. |
| P3-AC-07 | ACCEPTED | Tại CHG-029, PO đã xác nhận HUMAN UAT và nghiệm thu TASK-003F. Quyết định đóng Phase 3 riêng của PO tại CHG-030 hoàn tất phần PENDING theo REV-003F-01. |

**Tổng kết Phase AC.** 5/7 ACCEPTED (71,4%), 1/7 PARTIAL và 1/7 NOT_VERIFIED. Hai ngoại lệ P3-AC-03 và P3-AC-05 tiếp tục được ghi theo mức bằng chứng trên. Bộ expected đã freeze là đối chứng tài liệu. Actual v1–v3 giữ PARTIAL DELIVERY; 59/59 snapshot có raw projection checkpoint, 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình, 003E.3 expected/actual NOT_PERFORMED.

**Đầu vào bàn giao cho Phase 4.** Phase 4–8 vẫn NOT_STARTED. Trong phạm vi Demo MVP A, bộ đặc tả đã nghiệm thu được bàn giao cùng điều kiện chặn và giới hạn xác minh tại [HUMAN UAT & Handoff, mục 5–6](../docs/phase_3_human_uat_and_handoff.md). OQ-F-01–13 tiếp tục OPEN theo owner và điều kiện từng dòng. DEC-001–007 và DEC-010 APPROVED, DEC-008/009 PROPOSED. REV-003E-11/12 và REV-003F-01–03 SATISFIED.

| Finding chuyển tiếp | Rủi ro tồn dư | Điều kiện nếu PO cấp quyền mở lại |
|---|---|---|
| REV-003E-07 · OPEN | 171 record g lấy nhầm nội dung l, có thể quy sai gốc và Candidate. | Chủ nguồn và executor đối chiếu theo EV ID, item, dòng và snapshot cho đủ 171 record cùng các liên kết phụ thuộc. |
| REV-003E-08 · OPEN | 88 record thay đổi hoặc tranh chấp thiếu issuer riêng, thẩm quyền của lời xác nhận còn mở. | Chủ phiếu xác minh issuer, scope và hiệu lực từng mục; executor và Reviewer kiểm cả 88 record. |
| REV-003E-09 · OPEN | Receipt có thể kế thừa sai scope, version hoặc số dòng, làm sai coverage và quyết định công bố. | Chủ nguồn và custodian rà mọi receipt theo phía, scope/C/T/version, digest và số dòng, kể cả bản vắng, header-only, vùng lỗi và bốn biến thể v2. |
| REV-003E-10 · OPEN | Chưa có kiểm chứng toàn trình về membership, khoản, vị trí, bốn đầu ra, 13 KPI và publication. | PO cấp quyền và phương pháp độc lập; executor hoàn tất rồi khóa actual trước khi custodian mở oracle. Reviewer kiểm thành phần trước tổng theo cùng scope/C/T/version. |

Người khắc phục cụ thể chờ PO phân công nếu mở lại phạm vi. PO chịu trách nhiệm lưu custody ngoài repository, gồm clean v1/v2, actual v1–v3, manifest, biên nhận hiện có, hồ sơ Reviewer và quyết định PO. [Validation Report, mục 2 và 4](../docs/phase_3_validation_report.md) giữ căn cứ và giới hạn của từng checkpoint. Sau CHG-030, hồ sơ chờ ChatGPT Closure Review và quyền commit/push riêng của PO.

### Acceptance Criteria cấp Phase 3

| ID | Điều kiện nghiệm thu đã duyệt | Bằng chứng dự kiến |
|---|---|---|
| P3-AC-01 | Hai vai trò dùng được hai hợp đồng nguồn để kiểm bốn đầu ra. BA phân biệt grain của lần xuất, gốc, ứng viên, đơn vị, khoản và báo cáo. | 003A, walkthrough 003F |
| P3-AC-02 | Đủ 18 BDR. Mọi trường nguồn/đích có định nghĩa, điều kiện sử dụng và đường truy. Mọi derived field có quy tắc được duyệt hoặc nhánh giữ mở. | 003B, đối chiếu hai chiều |
| P3-AC-03 | Đủ 11 DQ có ca đạt/lỗi. Bảo toàn mã nguyên văn, VND chính xác, ngữ nghĩa thời gian, lần xuất, chứng từ và phiên bản. | 003C–E, raw và phiếu từng ca |
| P3-AC-04 | Đủ 20 REQ, 26 BR và 79 cặp BR–BDR đúng loại ở hai chiều. Từ DQ/DT/KPI/UAT lần được tới field, scenario và đầu ra tương ứng. | Ma trận 003E và đối chiếu REV-F-06 |
| P3-AC-05 | Cùng một bộ raw/evidence tại một scope, kỳ, T và version tái lập đủ bốn đầu ra và 13 nhóm KPI. Actual khớp expected theo thành viên, khoản, vị trí, giá trị, coverage và trạng thái công bố. | Manifest/expected 003D, actual độc lập 003E, PO tái kiểm |
| P3-AC-06 | Đủ 13 OQ với owner, điều kiện và phần chặn cụ thể. Ca OQ-F-07–09 thể hiện đúng điều kiện chặn công bố. Ca OQ-F-11–13 dùng chứng từ/mô hình demo đã duyệt. | Sổ OQ trong handoff và các scenario bị ảnh hưởng |
| P3-AC-07 | PO tự rà một cặp trực tiếp, một cầu nối, một ca thiếu/tranh chấp, một thay đổi phiên bản và một Summary. Có kết quả từng AC, quyết định nghiệm thu task và quyết định đóng phase riêng. | Phiếu HUMAN UAT và quyết định PO tại 003F |

### Yêu cầu kiểm soát đã duyệt

| ID | Yêu cầu và điểm kiểm |
|---|---|
| REV-P3-01 | Ghi owner, nguồn cung cấp, grain và cardinality của dữ liệu. Grain của vị trí Reason là **đơn vị × mã × vị trí**. |
| REV-P3-02 | Chốt raw, evidence và expected trước khi tính actual. Tách outcome kỳ vọng khỏi input. Dùng Synthetic Data và W làm bộ đối chứng, bao gồm cả các trường hợp cố ý thiếu bằng chứng. |
| REV-P3-03 | Kiểm thành viên, khoản, vị trí và version trước khi đối chiếu tổng. Tổng bằng nhau nhưng khác thành phần là sai khác cần ghi nhận. |
| REV-P3-04 | Ghi riêng AI Verification, đánh giá của ChatGPT Reviewer, HUMAN UAT của PO, quyết định nghiệm thu task và quyết định đóng phase. 206 AI paper PASS là bằng chứng kiểm chứng trên giấy của Phase 2. |

F25/E40 tái lập Summary từ chi tiết W đã phân loại. TASK-003D/E phải cung cấp đường truy liên tục từ raw I/P và phiếu qua từng đơn vị, outcome, basis và Reason đến Summary trên cùng bộ dữ liệu. [Giới hạn của bằng chứng Phase 2](../docs/phase_2_validation_report.md#nghiệm-thu-cuối-phase-2--chg-022) · [KPI Dictionary và W](../docs/phase_2_kpi_dictionary.md).

## Giai đoạn 4

**Thiết kế giải pháp**

- **Đầu vào** — Yêu cầu nghiệp vụ, dữ liệu và tiêu chí nghiệm thu đã duyệt.
- **Công việc và đầu ra** — Thiết kế hệ thống, luồng dữ liệu và giao diện tiếng Việt cho việc nhập dữ liệu, xem kết quả và rà soát ngoại lệ. Trình phương án cấu trúc và công nghệ tại DEC-008, DEC-009.
- **Tiêu chí nghiệm thu dự kiến** — Mỗi lựa chọn có căn cứ, phạm vi áp dụng và quyết định của PO. Các luồng giao diện truy được về tình huống nghiệp vụ.
- **Bằng chứng nghiệm thu** — PO đã nghiệm thu 7/7 tài liệu thiết kế, gồm cả bản phác thảo giao diện, và 7/7 tiêu chí cấp giai đoạn. [Hồ sơ đóng Phase 4 tại CHG-039](#phase-4-chg-039) ghi kết quả HUMAN UAT cấp thiết kế và quyết định của PO.

### Activation tại CHG-031 · 15/12/2026

Sau ChatGPT Final PLAN Review PASS, PO duyệt Final Revised PLAN Phase 4 — Solution Design và cấp quyền kích hoạt governance. Phase 4 `IN_PROGRESS`. Quyền tiếp theo cần PO cấp là lập PLAN TASK-004A.

| Task | Tên | Trạng thái | Deliverable theo PLAN |
|---|---|---|---|
| TASK-004A | Solution Architecture & Technology | `DONE` | `docs/phase_4_solution_architecture.md` |
| TASK-004B | Database & Data Model Design | `DONE` | `docs/phase_4_data_model_design.md` |
| TASK-004C | Data Pipeline & Reconciliation Engine Design | `DONE` | `docs/phase_4_pipeline_and_reconciliation_design.md` |
| TASK-004D | UI/UX & Reporting Design | `DONE` | `docs/phase_4_ui_and_reporting_design.md` |
| TASK-004E | Verification & Non-functional Design | `DONE` | `docs/phase_4_verification_strategy.md` |
| TASK-004F | Design Validation & HUMAN UAT | `DONE` | `docs/phase_4_design_traceability_and_validation.md` và `docs/phase_4_human_uat_and_handoff.md` |

Cả bảy deliverable chưa thực hiện. Vị trí chính thức phụ thuộc DEC-008. Trình tự A → B → C → D → E → F. Mỗi task cần PLAN, phê duyệt, quyền thực hiện và nghiệm thu riêng.

**Kết quả ChatGPT Final PLAN Review.** REV-P4-01 PASS, REV-P4-02 PASS, REV-P4-03 PASS, REV-P4-04 SATISFIED, REV-P4-05 PASS, REV-P4-06 SATISFIED, REV-P4-07 SATISFIED, REV-P4-08 PASS. Phạm vi kết quả là review PLAN.

- **REV-P4-04.** Ba bước nội bộ của A gồm A.1 — Architecture & Options Proposal (trình phương án trong phản hồi), A.2 — Decision Gate (ChatGPT Review, PO phê duyệt riêng DEC-008 và DEC-009), A.3 — Architecture Finalization (chờ đủ hai quyết định và quyền ghi tương ứng). Quyền ghi decision log và quyền ghi deliverable A được cấp riêng. B chỉ bắt đầu sau khi PO nghiệm thu A, A đã đóng hợp lệ và PO cấp quyền riêng cho B.
- **REV-P4-06.** Sau verification tài liệu, ChatGPT Review và HUMAN UAT hai vai trò, PO quyết định nghiệm thu và cho đóng F. Tiếp theo là Phase Final Review, quyết định đóng phase của PO và ghi closure theo quyền riêng. Phần closure của P4-AC-07 chờ quyết định cấp phase.
- **REV-P4-07.** E lập và F kiểm bảng 206 UAT ID, giữ locator và mức bằng chứng lịch sử của 52 ID có fixture trực tiếp và 154 ID không có fixture trực tiếp. Ghi test dự kiến, dữ liệu cần và GAP. Phân biệt AI paper verification, design walkthrough, software test và HUMAN UAT. Bảng expected scope cho 59 snapshot ghi assertion và locator oracle theo từng scenario/version. Phân biệt expected đã freeze (kể cả kết luận nghiệp vụ “chưa xác định”) với thuộc tính chưa có expected. Fixture hoặc expected bổ sung cần PO quyết định riêng. Kiểm độc lập tương lai cần quyền riêng, clean input, isolation, receipt và khóa actual trước khi mở oracle.

### Phase Acceptance Criteria theo Final Revised PLAN §11

Tại activation, PO đã duyệt nội dung các tiêu chí. Kết quả nghiệm thu hiện là 0/7.

| AC | Điều kiện nghiệm thu và bằng chứng | Trạng thái nghiệm thu |
|---|---|---|
| **P4-AC-01** | 2/2 nguồn, 2/2 vai trò, 4/4 đầu ra có đường qua thành phần phụ trách. Mỗi lựa chọn được dùng có căn cứ, phạm vi và quyết định PO, gồm DEC-008/009. Kiểm sơ đồ A và hồ sơ hai quyết định | `ACCEPTED` |
| **P4-AC-02** | 14/14 nhóm logic, 86/86 field, 86/86 mapping, 410/410 cạnh input–mapping và 66/66 field đầu ra có đường truy, grain và cách bảo toàn. Kiểm B/F cả hai chiều | `ACCEPTED` |
| **P4-AC-03** | 26/26 BR có bước xử lý hoặc nhánh giữ mở. Đủ 16 MAP-D, 5 status, 5 outcome, 21 reason, 6 DT/7 bước. Truy outcome/basis về sáu chiều đánh giá | `ACCEPTED` |
| **P4-AC-04** | Hai vai trò walkthrough đủ bốn đầu ra. 13/13 nhóm KPI truy được population, contribution, coverage, version và điều kiện công bố. Bằng chứng ở wireframe và phiếu UAT | `ACCEPTED` |
| **P4-AC-05** | 11/11 DQ, 16/16 subcheck có tình huống đạt/lỗi. Có cách kiểm VND, ID, thời gian, raw, retry, audit và rerun. Mỗi phép kiểm xác định phase, dữ liệu, expected có căn cứ và bằng chứng cần thu; phần thiếu được ghi GAP | `ACCEPTED` |
| **P4-AC-06** | 20/20 REQ, 18/18 BDR, 79/79 quan hệ đúng loại, 206/206 UAT ID có đường truy và mức bằng chứng. E/F kiểm phân bố 52/154 và phạm vi oracle cho 59 snapshot. 4/4 finding và 13/13 OQ có owner hoặc thẩm quyền phân công, điểm chặn và trạng thái | `ACCEPTED` |
| **P4-AC-07** | Reviewer tái kiểm được đúng phiên bản. PO ghi kết quả từng AC sau walkthrough hai vai trò. Có quyết định nghiệm thu/đóng F và quyết định đóng phase riêng, cùng phạm vi bàn giao. **Sau khi F đóng, phần quyết định phase closure vẫn `PENDING`.** Trạng thái cuối chỉ ghi theo quyết định PO khi đủ bằng chứng | `ACCEPTED` |

**Bàn giao CHG-030.** [Ngoại lệ và quyết định closure Phase 3](#đóng-phase-3-tại-chg-030) tiếp tục có hiệu lực. DS-01 / SC-00 / v1 được freeze tại CHG-027 với 18 raw occurrence, 54 biến thể và 59 snapshot. Raw projection 59/59, business verification toàn trình 0/59, so expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. DEC-008/009 PROPOSED. OQ-F-01–13 và REV-003E-07–10 OPEN.

### Đóng TASK-004A tại CHG-033

Theo «PO FINAL ACCEPTANCE — TASK-004A» ngày 15/12/2026, PO nghiệm thu [Solution Architecture & Technology, A.3 v1.0](../docs/phase_4_solution_architecture.md). SHA-256 `471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565`. Đóng task ngày 15/12/2026 sau A.1, A.2, A.3, AI Verification, ChatGPT Review và HUMAN UAT. PO chấp nhận giới hạn bằng chứng và không yêu cầu rework.

**A-AC-01–07: 7/7 ACCEPTED.** Điều kiện gốc theo Final TASK-004A PLAN và §18 của deliverable. HUMAN UAT trên tài liệu thiết kế có Reviewer hỗ trợ và PO xác nhận 7/7 PASS.

| HUMAN UAT | Nội dung | Kết quả PO |
|---|---|---|
| U1 | Source Ingestion | PASS |
| U2 | Reconciliation Results | PASS |
| U3 | Business Summary | PASS |
| U4 | Exception & Traceability | PASS |
| U5 | Publication Blocking | PASS |
| U6 | Architecture Decisions | PASS |
| U7 | Handoff & Limitations | PASS |

**ChatGPT Final Deliverable Review: 11/11 PASS** (REV-004A-A3-01–11). REV-004A-A1-01/02/03 và REV-004A-02 SATISFIED. PO chấp nhận các Reviewer Checks còn lại của Final TASK-004A PLAN. Reviewer đã kiểm trực tiếp deliverable, xác minh SHA-256 và đối chiếu traceability trên tài liệu. Phần Git local và hash governance dựa trên báo cáo Codex. Mermaid chưa render, chưa có software test hoặc independent business verification mới.

Bằng chứng kiến trúc được nghiệm thu gồm 20 phần, 9 Architecture Drivers, 2/2 nguồn, 2/2 vai trò, 4/4 đầu ra, 6/6 component C1–C6, 16/16 interface J01–J16 (7 qua biên, 9 nội bộ). Truy vết đủ 20/20 REQ, 26/26 BR, 18/18 BDR, 14/14 nhóm logic, 79/79 quan hệ BR–BDR (77 trực tiếp, 2 gián tiếp), 11/11 DQ Rules, 16/16 subchecks, 13/13 KPI Groups. Đã bàn giao 4/4 finding và 13/13 OQ. Hai walkthrough HU-01/S1 và SC-15b/v1 PASS ở cấp thiết kế. Kiểm bổ sung gồm Q1/O1 có tập Candidate rỗng, raw chưa gán ở SC-19a và bảy tình huống idempotency/rerun/retry.

Phase 4 IN_PROGRESS, đã đóng 1/6 task và nghiệm thu 1/7 deliverable. P4-AC-01–07 PENDING (0/7 ACCEPTED), quyết định cấp phase còn chờ PO. DEC-008 APPROVED — R1 và DEC-009 APPROVED — S2 theo CHG-032. Toàn bộ ngoại lệ Phase 3 tại CHG-030 tiếp tục có hiệu lực. TASK-004B–F NOT_STARTED. Gate kế tiếp là ChatGPT TASK-004A Closure Review, sau đó chờ PO chấp nhận closure và cấp quyền riêng cho TASK-004B PLAN ONLY.

### Đóng TASK-004B tại CHG-034

Ngày 17/12/2026, theo «PO FINAL ACCEPTANCE — TASK-004B» và «TASK-004B CLOSURE ONLY — CHG-034», Product Owner nghiệm thu [Database & Data Model Design, B.4 v1.0](../docs/phase_4_data_model_design.md) và cho phép đóng TASK-004B (`NOT_STARTED` → `DONE`). PO chấp nhận các giới hạn bằng chứng và không yêu cầu rework.

**Bản nghiệm thu.** `docs/phase_4_data_model_design.md` · 306001 byte · 2060 dòng · 29 mục · SHA-256 `984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38`. Quyết định nghiệm thu được ghi tại đây. B.4 giữ nguyên hiện trạng ngày 16/12/2026, gồm nhãn DRAFT ở §1, kết quả AI và cột PO ở §27, các ô UAT ở §28 và giới hạn ở §29.

**B-AC-01–08 · 8/8 ACCEPTED.** Điều kiện và phương pháp gốc tại [B.4 §27](../docs/phase_4_data_model_design.md#s27), dòng 2011–2024. Điều kiện đủ thành viên ở B-AC-02 áp dụng khi chốt theo R05/R06 và TX3. Ở draft, Candidate có thể có 0..n occurrence và 0..1 Unit, với các ràng buộc trên từng dòng hiện hữu vẫn có hiệu lực.

| Task AC | Phạm vi | Điều kiện gốc tại §27 | Dòng B.4 · mục đối chiếu | Kết quả PO |
|---|---|---|---|---|
| B-AC-01 | Logical model và 14 nhóm | 14 nhóm có disposition và đường quan hệ nhất quán. FAIL nếu thiếu nhóm/cạnh hoặc định nghĩa grain mâu thuẫn. | 2017 · §§5–11 | ACCEPTED |
| B-AC-02 | Cardinality, occurrence và assignment | Bảo toàn literal/byte/locator, 0..1, 1..n cùng phía, đúng một Unit/Candidate và Scope Unit rỗng có căn cứ. FAIL nếu mất occurrence hoặc tạo Unit giả. | 2018 · §§7–9,13,15,24 | ACCEPTED |
| B-AC-03 | Evidence, claim và issuer | Hai lời vẫn đọc riêng, issuer thiếu vẫn hiện, fee không nhân. FAIL nếu ghi đè, tự chọn phiếu mới hoặc nhân tiền. | 2019 · §§14–15,18,24 | ACCEPTED |
| B-AC-04 | Money và temporal representation | Có quyết định PO ghi rõ phương án, phạm vi, giới hạn. FAIL nếu thiếu một quyết định, sai VND, mất literal, sai sự kiện hoặc sai biên giây. | 2020 · §§10–13,24 | ACCEPTED |
| B-AC-05 | Snapshot, version và idempotency | Đọc riêng cả hai bản và trace input khi retry. FAIL nếu trộn version, nhân receipt/contribution, hoặc công bố bản dở. | 2021 · §§16,21,24 | ACCEPTED |
| B-AC-06 | Mapping và bidirectional traceability | Có tập nguồn/đích, sai khác thiếu/thừa/trùng/sai loại bằng 0 ở phạm vi bắt buộc. FAIL cả khi đủ tổng nhưng nhầm tuple hoặc bỏ field dẫn xuất. | 2022 · §§22–23,27 | ACCEPTED |
| B-AC-07 | DQ, KPI, output và publication | Mỗi phép rà có grain, locator, căn cứ và giới hạn. FAIL nếu join nhân Unit/khoản, không truy được basis, thiếu nguồn thành zero hoặc mất cờ chặn. | 2023 · §§15–18,23–24 | ACCEPTED |
| B-AC-08 | Verification, HUMAN UAT và handoff | Sẵn sàng trình khi đủ phiếu/locator. Nghiệm thu cần kết quả HUMAN UAT và quyết định PO. FAIL nếu nâng trạng thái bằng chứng, thiếu owner hoặc chưa có quyết định task. | 2024 · §§25–29 | ACCEPTED |

AI Verification ngày 16/12 ghi B-AC-01–07 PASS và B-AC-08 PARTIAL do còn chờ HUMAN UAT và quyết định PO. Ngày 17/12, sau HUMAN UAT, PO nghiệm thu cả B-AC-08. Kết quả AI tại dòng 2024 được giữ nguyên.

**HUMAN UAT cấp thiết kế · 8/8 PASS.** PO xác nhận ngày 17/12/2026 với sự hỗ trợ của ChatGPT Reviewer. Các dòng dưới dẫn đến phiếu gốc tại [B.4 §28](../docs/phase_4_data_model_design.md#s28). Kết quả chỉ áp dụng cho việc rà tài liệu thiết kế.

| HUMAN UAT | Nội dung | Dòng B.4 | Kết quả PO |
|---|---|---|---|
| U1 | Source preservation and traceability | 2036 | PASS |
| U2 | Candidate, Unit and assignment | 2037 | PASS |
| U3 | Money and temporal representation | 2038 | PASS |
| U4 | Evidence, claims and authority | 2039 | PASS |
| U5 | Snapshot, history and retry | 2040 | PASS |
| U6 | Exceptions, reasons and positions | 2041 | PASS |
| U7 | KPI, coverage and publication | 2042 | PASS |
| U8 | Bidirectional traceability and handoff | 2043 | PASS |

**Bằng chứng Reviewer do PO xác nhận.** Final TASK-004B PLAN Review 12/12 PASS và B.1 Review 12/12 PASS. PO duyệt B.2 Revised Logical and Physical Model, chấp nhận REV-004B-B2-17–20 ở cấp thiết kế. B.3 Final Verification Review 18/18 PASS với giới hạn đã công bố, REV-004B-B3-15/17 SATISFIED AT DESIGN LEVEL. B.4 Final Deliverable Review **20/20 PASS WITH DISCLOSED LIMITATIONS**. B3-DOC-01/02 SATISFIED AT DOCUMENTATION LEVEL (AP01 và AP08). CF-004B-01–06 đã được xử lý và bàn giao theo [B.4 §25](../docs/phase_4_data_model_design.md#s25), dòng 1882–1894.

**Phạm vi kiểm chứng thiết kế.** B.4 §§5–23 bao phủ 14 nhóm logic, 45 bảng, 355 cột, 45 PK, 110 FK, 20 UNIQUE bổ sung, 41 yêu cầu CHECK và 14 index ngoài khóa. Có 86 FLD, 86 FM, 410 cạnh input → FM, 79 quan hệ BR–BDR, 11 DQ với 16 subcheck, 13 nhóm KPI và 4 đầu ra. [B.4 §24](../docs/phase_4_data_model_design.md#s24) ghi W1–W12, gồm 7 trường hợp W9 và nhánh xung đột payload của ID-1.

**Quyết định và giới hạn.** Giữ nguyên Business Rules và DEC-001–010, gồm DEC-008 APPROVED — R1 và DEC-009 APPROVED — S2. R-A giữ byte gốc bằng BLOB, M2 dùng TEXT số nguyên chính tắc với phép tính VND chính xác, T1 dùng TEXT UTC chính tắc với bộ so sánh chính xác. PO chấp nhận hai lưu ý Reviewer sau.

- Đọc B.4 §12.3 cùng [FLD-C-001](../docs/phase_3_data_dictionary.md) dòng 140 và [DEC-005](decision_log.md#dec-005). Có thể dùng quy ước múi giờ nguồn được PO phê duyệt khi đủ căn cứ về sự kiện, ngữ nghĩa mốc, múi giờ hoặc offset và độ chính xác. Không tự điền múi giờ.
- B.4 §24.1 dòng 1552 còn dẫn B.1 về Class D. [B.4 §29](../docs/phase_4_data_model_design.md#s29), dòng 2047–2060, xác định giới hạn của B.4. Nghiệm thu thiết kế không cung cấp kết quả kiểm thử phần mềm, runtime hoặc bằng chứng Class D mới.

**Kế thừa toàn bộ [CHG-030](#đóng-phase-3-tại-chg-030).** Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION, E-AC và P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. REV-003E-07–10 và OQ-F-01–13 OPEN. DS-01/SC-00/v1 giữ nguyên bản freeze tại CHG-027, gồm dữ liệu, oracle, locator và lịch sử. Raw projection 59/59, kiểm chứng nghiệp vụ độc lập toàn trình 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY.

**Bàn giao và tiến độ.** Theo [B.4 §26.2](../docs/phase_4_data_model_design.md#s26), dòng 1996–2005, C nhận hợp đồng dữ liệu và xử lý, D nhận bốn đầu ra và truy vết, E nhận các nghĩa vụ kiểm thử, F nhận đối chiếu thiết kế và bằng chứng cấp phase. Mỗi task cần PO cấp quyền riêng.

Phase 4 IN_PROGRESS. TASK-004A và TASK-004B DONE (2/6 task), 2/7 deliverable ACCEPTED. TASK-004C–F NOT_STARTED. P4-AC-01–07 PENDING (0/7 Phase AC ACCEPTED). P4-AC-02 vẫn PENDING sau khi đóng B, chờ F kiểm chéo và PO quyết định cấp phase. Gate tiếp theo là ChatGPT TASK-004B Closure Review, sau đó chờ PO cấp quyền riêng cho TASK-004C PLAN ONLY.

### Đóng TASK-004C tại CHG-035

Ngày 17/12/2026, theo «PAYRECON — TASK-004C GOVERNANCE CLOSURE · CHG-035 — TASK CLOSURE ONLY», Human PO xác nhận Final Acceptance cho [Data Pipeline & Reconciliation Engine Design, C.4 v1.0](../docs/phase_4_pipeline_and_reconciliation_design.md) và cho phép đóng TASK-004C (`NOT_STARTED` → `DONE`). C.1, C.2, C.3 và C.4 đã hoàn thành. PO chấp nhận toàn bộ giới hạn bằng chứng đã công bố và không yêu cầu rework.

**Bản nghiệm thu.** `docs/phase_4_pipeline_and_reconciliation_design.md` · C.4 v1.0 ACCEPTED · 306083 byte · 2398 dòng · UTF-8 không BOM · LF · SHA-256 `b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445`. Quyết định của PO và kết quả UAT được ghi tại đây. Bản C.4 giữ nguyên Document Control, nhãn DRAFT tại §1 và các ô trống tại §29.1, L2333–2342.

**C-AC-01–14 · 14/14 ACCEPTED.** Bảng giữ nguyên điều kiện PASS của Final TASK-004C PLAN §22.2 và [C.4 §28.2](../docs/phase_4_pipeline_and_reconciliation_design.md#s28). Phạm vi, phương pháp, điều kiện FAIL và phụ thuộc của từng tiêu chí giữ nguyên theo các dòng dẫn chiếu. Locator trong cột C.4 là locator tại thời điểm lập thiết kế.

| Task AC | Điều kiện PASS gốc | C.4 §28.2 và nơi đối chiếu | Final PLAN §22.2 | Kết quả PO |
|---|---|---|---|---|
| C-AC-01 | 18/18 nhóm, 2/2 nguồn, 2/2 vai trò, 4/4 output có owner, input/output và nhánh hạn chế | L2252 · C§§4–5,20, DG01–03 | L1713–1724 | ACCEPTED |
| C-AC-02 | Hai contract đủ sáu header, mọi loại raw có locator và disposition, AP01 canonical, claim theo đúng item/version | L2253 · C§§6–8, WT14, WT16–18 | L1726–1737 | ACCEPTED |
| C-AC-03 | 11/11 DQ, 16/16 subcheck, ít nhất 32 nghĩa vụ kiểm đạt/lỗi có nguồn hoặc GAP dữ liệu được ghi rõ | L2254 · C§9, DQ Processing Register | L1739–1750 | ACCEPTED |
| C-AC-04 | Đúng R05/R06, phân hoạch rời và đủ, không chọn đại diện, chỉ ghép cặp đủ điều kiện | L2255 · C§§10–11, WT01–05, WT13 | L1752–1763 | ACCEPTED |
| C-AC-05 | 6/6 chiều có đủ 13 thuộc tính, VND chính xác, tolerance 0, residual đúng căn cứ, Timing đúng hai biên và nhánh thiếu | L2256 · C§§12–16, WT06–11 | L1765–1776 | ACCEPTED |
| C-AC-06 | Đủ 16 MAP-D, 5 status, 25 tổ hợp, 5 outcome, 21 Reason, 8 tier, 6 DT/7 bước. Một outcome/basis trên Unit đã chốt | L2257 · C§§16–18, DG04, WT07, WT09–13 | L1778–1789 | ACCEPTED |
| C-AC-07 | 13/13 KPI có population, grain, contribution, coverage, version và điều kiện công bố. Ba mức chặn được phân biệt | L2258 · C§§19–20, WT07–15 | L1791–1802 | ACCEPTED |
| C-AC-08 | TX1–TX4 đủ điều kiện, một writer, đúng K/s, draft và committed phân biệt, bản cũ đọc lại được | L2259 · C§§21–22, DG05–06, WT05, WT22 | L1804–1815 | ACCEPTED |
| C-AC-09 | 7/7 trường hợp và payload mismatch có expected design behavior, điều kiện retry và visibility rõ ràng | L2260 · C§23, DG07, WT20–22 | L1817–1828 | ACCEPTED |
| C-AC-10 | Đủ 6 component, 16 interface, 45 bảng, 355 cột được phân loại. Không mâu thuẫn với 45 PK, 110 FK, 20 U, 41 CK, 14 index và TX1–4 | L2261 · C§§3,5,21–25, Model and Interface Alignment | L1830–1841 | ACCEPTED |
| C-AC-11 | Đủ 20 REQ, 26 BR, 18 BDR, 79 tuple đúng loại, 14 nhóm, 86 FLD, 86 FM, 410 cạnh và 66 output fields. AP08 S1–S8 được kiểm | L2262 · C§§24–25, WT16–19 | L1843–1854 | ACCEPTED |
| C-AC-12 | 22/22 nhóm walkthrough được xử lý ở cấp thiết kế theo PLAN được duyệt, giữ phân bố 52/154, 59 snapshot, 4 finding và 13 OQ đúng trạng thái | L2263 · C§§26–28 | L1856–1867 | ACCEPTED |
| C-AC-13 | 10/10 phiếu có trường bắt buộc, hai vai trò đi được đủ bốn đầu ra. PO thực hiện và xác nhận kết quả theo quyền riêng | L2264 · C§29 · biên bản PO chờ quyền riêng | L1869–1880 | ACCEPTED |
| C-AC-14 | Đủ bốn nhóm nhận bàn giao, mọi GAP có trách nhiệm hoặc thẩm quyền chỉ định, chỉ một deliverable được tạo trong phạm vi được phép | L2265 · C§§26,30 cùng báo cáo repository integrity | L1882–1893 | ACCEPTED |

C-AC-06 có thêm đối chứng WT07 tại C.4. C-AC-10 dẫn tới Model and Interface Alignment ở §§5, 25.4. Với C-AC-13, PO xác nhận kết quả UAT dưới đây sau khi lập C.4.

**HUMAN UAT U1–U10 · 10/10 PASS.** Human PO/BA xác nhận UAT cấp thiết kế với sự hỗ trợ của ChatGPT Reviewer. Kịch bản, thao tác, kỳ vọng và giới hạn theo [C.4 §29](../docs/phase_4_pipeline_and_reconciliation_design.md#s29). Kết quả chỉ áp dụng cho việc đọc và kiểm thiết kế, không chứng minh phần mềm đã chạy hay nghiệp vụ đã được kiểm chứng độc lập.

| Phiếu | Nội dung PO xác nhận | Dòng C.4 và kịch bản | Kết quả PO |
|---|---|---|---|
| U1 | Direct reconciliation | L2316 · S1, WT01, C§§6–13,17,24 | PASS |
| U2 | Fee and Adjustment | L2317 · F1, SC-08a, WT07, C§§14,19 | PASS |
| U3 | Duplicate and competing candidates | L2318 · SC-02b, 03a/b, 04b, WT03–04, C§§10–11 | PASS |
| U4 | Independent exception basis | L2319 · SC-08c, WT09, C§§14–18 | PASS |
| U5 | Timing boundaries | L2320 · SC-10a–d, 11a/e, WT10, C§15 | PASS |
| U6 | Reason, Unit and position | L2321 · X1, SC-13, 14a, WT12, C§§17–18,24 | PASS |
| U7 | Raw hold and missing source | L2322 · Q1, O1, SC-19a, SC-15b, WT13–14, C§§6–11,20 | PASS |
| U8 | Business Summary and coverage | L2323 · W, SC-16b/c, 17a/b, WT15, C§§19–20,24, SC-15a/b, 16a, WT14 | PASS |
| U9 | Retry and historical preservation | L2324 · SC-05, WT05, WT20–22, C§§21–23 | PASS |
| U10 | Evidence limitations and traceability | L2325 · WT17–19, RTM§§6–7, C§§24–30 | PASS |

**Bằng chứng Reviewer do PO xác nhận.** ChatGPT Independent Final Deliverable Review · REV-004C-01–22 · 22/22 PASS WITH DISCLOSED LIMITATIONS. Danh mục kiểm ở Final PLAN L2277–2298 và [C.4 §28.3](../docs/phase_4_pipeline_and_reconciliation_design.md#s28), L2273–2294. Cột AI tại C.4 là tự kiểm của Executor. Kết quả độc lập ghi trên đây do PO xác nhận trong chỉ dẫn CHG-035.

- REV-004C-C1-01/02 và REV-004C-C2-01/02 SATISFIED. CF-004C-01/02/03 đã được hợp nhất (§§18–20, 26–29).
- C3-F-01/02 SATISFIED về bằng chứng. C3-F-03 SATISFIED ở cấp diễn giải thiết kế. C.4 đã hoàn thành đồng bộ tài liệu, gồm bốn điểm làm rõ dưới đây.

| Điểm làm rõ | Nội dung đã hợp nhất | Dòng C.4 |
|---|---|---|
| Phân quyền | C3 sở hữu L1. C5 phản ánh L1 và quyết định L2/L3. C4 chặn commit kỹ thuật. C6 trình bày đúng snapshot và giới hạn công bố. | §25.6, T12 L2011 |
| J0 | Tách hướng FK vật lý khỏi phụ thuộc nghiệp vụ qua endpoint và usage. Không thêm FK. | §§8, 14, 19 · L581, L2234 |
| Inventory | P05/TX2 ghim inventory nguồn FLD-E-005 trước FM-A-21. | §§21, 25.3 · L1411, L1815, L1880–1882 |
| Raw hold | Giữ `25.raw_review.owner` bên cạnh `assignment_reason` theo điều kiện của B. Bảng 45 giữ disposition, locator, lý do, ảnh hưởng và owner từng vị trí cần giải trình. | §§11, 25.4 · L707, L1935, L1955–1957 |

**Phạm vi bằng chứng thiết kế.** Các số liệu dưới đây thuộc đúng bản C.4 có SHA-256 nêu trên.

| Phạm vi | Kết quả đối chiếu | Locator C.4 |
|---|---|---|
| Cấu trúc và xử lý | 30 mục, 8 sơ đồ DG01–DG08, 18 nhóm xử lý, 20 bước, 6 thành phần, 16 giao diện | §§1–30, §§4.3–4.4, 5.1 · L245–262, L270–289, L301–306, L310–325 |
| Truy vết | 20 REQ, 26 BR, 18 BDR, 79 quan hệ BR–BDR đúng loại (77 T, 2 G), 86 FLD, 86 FM, 410 cạnh ánh xạ trực tiếp | §§25.1–25.3 · L1697–1766, L1795–1880 |
| Mô hình vật lý | 45 bảng, 355 cột, 110 FK | §25.4 · L1911–1957 |
| Chất lượng và báo cáo | 11 nhóm DQ, 16 subcheck, 13 nhóm KPI, 21 mã Reason, 8 tầng hiển thị | §§9.1, 18.1, 19.1 · L593–608, L1054–1074, L1161–1173 |
| Phục hồi | 14 trường hợp phục hồi tiếp nhận, 21 trường hợp phục hồi, 7 trường hợp idempotency | §23 · L1529–1535, L1551–1567, L1573–1593 |
| Assertions C.3 | 381 PASS / 1 PARTIAL trên 382 | §27.1 · L2102 |
| Walkthrough C.4 | 21 PASS / 1 PARTIAL trên 22 nhóm | §27.2 · L2110–2131 |
| Snapshot | 58 PASS / 1 PARTIAL trên 59 snapshot | §27.3 · L2141–2199 |

WT02 và S02 cùng phản ánh một giới hạn lịch sử về receipt tại SC-01a/v1, REV-003E-09 ([C.4 §27](../docs/phase_4_pipeline_and_reconciliation_design.md#s27), L2102, L2111, L2133, L2142). Giữ nguyên PARTIAL ở từng phạm vi. Kết quả Reviewer và nghiệm thu thiết kế không bổ sung bằng chứng runtime.

**Quyết định giữ nguyên.** DEC-001–010, gồm DEC-008 APPROVED — R1 và DEC-009 APPROVED — S2, cùng R-A / M2 / T1 tiếp tục có hiệu lực. Giữ năm lựa chọn tại C.2 §40.1 ([C.4 §2.1](../docs/phase_4_pipeline_and_reconciliation_design.md#s02), L151–155) gồm retry toàn attempt sau kiểm an toàn, kiểm DQ tại điểm sử dụng và đối tập khi chốt, tính lại trong phạm vi cần thiết, audit cấp trường theo B.4, phục hồi writer với quyền ghi độc quyền và kiểm tra trạng thái lưu bền.

**Kế thừa toàn bộ [ngoại lệ Phase 3 tại CHG-030](#đóng-phase-3-tại-chg-030).** Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION, E-AC PARTIAL, P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. REV-003E-07–10 OPEN và OQ-F-01–13 OPEN.

DS-01/SC-00/v1 giữ nguyên bản đóng băng tại CHG-027 với 18 raw occurrence, 54 biến thể, 59 snapshot. Raw projection lịch sử 59/59, kiểm chứng nghiệp vụ độc lập 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. Không mở sealed actual, không tạo actual mới, giữ nguyên dataset và oracle. Trong 206 UAT ID lịch sử, 52 có fixture trực tiếp và 154 không có fixture trực tiếp (C.4 §§26–27, L2024, L2205–2212).

**Tiến độ và gate.** Phase 4 IN_PROGRESS. TASK-004A, TASK-004B và TASK-004C DONE (3/6 task, 50%), 3/7 deliverable ACCEPTED. P4-AC-01–07 PENDING (0/7 Phase AC ACCEPTED). TASK-004D–F NOT_STARTED. Tiếp theo là ChatGPT TASK-004C Closure Review, sau đó chờ Human PO chấp nhận closure và cấp quyền riêng cho TASK-004D PLAN ONLY.

### Đóng TASK-004D tại CHG-036

Ngày 24/12/2026, Human PO xác nhận Final Acceptance và phê duyệt [CHG-036](change_log.md) theo «PAYRECON — PHASE 4 — SOLUTION DESIGN · TASK-004D — GOVERNANCE CLOSURE ONLY», gate G-D6. TASK-004D chuyển từ NOT_STARTED sang DONE. PO chấp nhận các giới hạn bằng chứng đã công bố và không yêu cầu làm lại.

**Bản nghiệm thu.** [UI/UX & Reporting Design](../docs/phase_4_ui_and_reporting_design.md) · `docs/phase_4_ui_and_reporting_design.md` · D.4 v1.0 ACCEPTED · 425271 byte · 7784 dòng · UTF-8 không BOM · LF · SHA-256 `8bd23fc2a133084423f806962a14702aa4d760d9813adf3f39549394cd7ec825`. Bản tại CHG-035 giữ nguyên Document Control, nhãn DRAFT, tình trạng trước nghiệm thu và ô UAT trống. Kết quả chính thức của PO được ghi tại hồ sơ này.

**D-AC-01–16 · 16/16 ACCEPTED.** Bảng chép nguyên điều kiện PASS của [D.4 §28](../docs/phase_4_ui_and_reporting_design.md#s28). Hai số dòng lần lượt dẫn tới tiêu chí gốc và AC-to-Evidence. Phương pháp, điều kiện FAIL và phụ thuộc giữ nguyên tại nguồn. PO chấp nhận D-AC-06 và D-AC-15 với giới hạn lịch sử nêu dưới đây.

| Task AC | Nội dung | Điều kiện PASS gốc | Bằng chứng D.4 | Giới hạn áp dụng | Kết quả PO |
|---|---|---|---|---|---|
| D-AC-01 | Demo MVP scope | Đúng hai vai trò, hai nguồn, bốn output và không phát sinh trách nhiệm nghiệp vụ mới | L7038, L7074 · §02–05, UI01–26 | Phạm vi Demo MVP | ACCEPTED |
| D-AC-02 | User journeys | 8/8 route có mục tiêu, entry, context, action, expected understanding, drill-down và return phù hợp | L7039, L7075 · §06–07, JR01–08, matrix A | Hành trình thiết kế | ACCEPTED |
| D-AC-03 | Information architecture | 11 khu vực chức năng được phân bổ hoặc có lý do rõ, không có đường quan trọng bị cụt, giữ đúng context | L7040, L7076 · §08–10, §19, §25 | Chưa triển khai | ACCEPTED |
| D-AC-04 | Wireframes | Mọi route bắt buộc có bằng chứng trực quan đủ đọc và nhận biết action, state, limit | L7041, L7077 · §11, WF-01–14 và 8 biến thể | Chưa xác nhận render Mermaid | ACCEPTED |
| D-AC-05 | Four output contracts | 4/4 output giữ đúng grain, context, eligibility, detail, filter, return, empty/error và export | L7047, L7078 · §14–17, §20–23 | Hợp đồng thiết kế | ACCEPTED |
| D-AC-06 | Intake and DQ | Phân biệt preview, receipt, invalid, missing, header-only, zero byte, raw hold và hướng xử lý có căn cứ | L7048, L7079 · §12–13, DW01–04/12–13 | SC-01a/v1, DW13 PARTIAL | ACCEPTED |
| D-AC-07 | Assessment, money and timing | 6/6 chiều có disposition và trace. ID nguyên văn, M2 chính xác, T1 đúng hai biên và trường hợp thiếu | L7049, L7080 · §14, DW05–10/23–24 | Chưa kiểm runtime | ACCEPTED |
| D-AC-08 | Exception classification | 16 MAP-D, 5 status, 25 tổ hợp, 5 outcome, 21 Reason, 8 tier, 6 DT/7 bước có đường diễn giải đúng. Phân biệt FULLY_EXPLAINED và EXPLAINED | L7050, L7081 · §14–15, DW08/09/11 | Phân loại trên ví dụ thiết kế | ACCEPTED |
| D-AC-09 | Field-to-UI mapping | 18/12/26/22 bằng 78 quan hệ, 66 FLD phân biệt, không thiếu hoặc thừa semantic, mỗi quan hệ có đường sử dụng | L7056, L7082 · §23–24, M001–078 | Chưa kiểm UI chạy | ACCEPTED |
| D-AC-10 | KPI reporting | 13/13 nhóm truy được population, contribution, coverage, version và điều kiện công bố. Đúng Option B, J0, signed/absolute và member_kind | L7057, L7083 · §17–18, matrix B, K08/K10 | OQ-F-07/09 OPEN | ACCEPTED |
| D-AC-11 | Bidirectional traceability | Mọi đường bắt buộc tới đúng source hoặc căn cứ thiếu, đúng j, đúng selector, s, item và purpose | L7058, L7084 · §16,24, DW20–21 | Chưa kiểm restore/runtime | ACCEPTED |
| D-AC-12 | UI states and publication | 23 tình huống ST được đối chiếu hoặc phân rã tương đương có căn cứ. Mọi transition giữ quyền công bố, version và phạm vi | L7059, L7085 · §19–22, N27 | Chưa kiểm cache runtime | ACCEPTED |
| D-AC-13 | Retry, history and export | Mọi ca có visibility, action, recovery và limitation phù hợp. Đọc lại bản cũ, không nhân request do rerun | L7065, L7086 · §13,21–22, DW03/04/19/22 | Chưa kiểm lỗi thực và xuất nhập lại | ACCEPTED |
| D-AC-14 | UX and feasibility | Hai vai trò có thể phân biệt trạng thái bằng chữ, đọc ID/tiền/thời gian, tìm limitation và quay lại đúng context trên thiết kế | L7066, L7087 · §11–17,25, N28 | Chưa đo accessibility | ACCEPTED |
| D-AC-15 | Walkthrough and HUMAN UAT | 24/24 nhóm DW được xử lý với expected có căn cứ hoặc GAP minh bạch. 15/15 phiếu đủ trường, 8 route và 13 KPI có đường kiểm. HUMAN UAT do PO xác nhận riêng | L7067, L7088 · §27,29, U01–15 | DW13 và V-D19 PARTIAL | ACCEPTED |
| D-AC-16 | Handoff and integrity | Đúng một deliverable, giữ mọi baseline và ngoại lệ, có owner/receiver cho GAP, đủ thông tin tái kiểm phiên bản | L7068, L7089 · §01,03,26,30, V-D22 | Bằng chứng theo phiên bản đã kiểm | ACCEPTED |

**HUMAN UAT U01–U15 · 15/15 PASS.** Human PO/BA xác nhận ngày 24/12/2026 ở cấp thiết kế với sự hỗ trợ của ChatGPT Reviewer. [D.4 §29](../docs/phase_4_ui_and_reporting_design.md#s29) cung cấp phiếu và ma trận 38 quan hệ UAT–DW bao phủ đủ 24 walkthrough. Hai số dòng chỉ tới phiếu và dòng ánh xạ tương ứng trong tài liệu.

| Phiếu | Nội dung PO xác nhận | Vai trò | Dòng D.4 | DW số | Kết quả PO |
|---|---|---|---|---|---|
| U01 | Source intake and receipt | NV | L7175, L7689 | 01–04 | PASS |
| U02 | Direct reconciliation | NV | L7201, L7690 | 05,23 | PASS |
| U03 | Duplicate, competition and scope | CV | L7227, L7691 | 06,24 | PASS |
| U04 | Fee, Adjustment and J0 | NV/CV | L7375, L7692 | 07,08 | PASS |
| U05 | Independent exception and conflict | CV | L7401, L7693 | 08,09 | PASS |
| U06 | Timing | NV/CV | L7427, L7694 | 10 | PASS |
| U07 | Unit, Reason and site | CV | L7453, L7695 | 11 | PASS |
| U08 | Raw hold, missing and header-only | NV/CV | L7479, L7696 | 12,13 | PASS |
| U09 | Zero, missing and withheld | NV | L7505, L7697 | 13,14,18 | PASS |
| U10 | KPI population | NV | L7531, L7698 | 15,21 | PASS |
| U11 | Reason and money duplication | CV | L7557, L7699 | 11,15,16 | PASS |
| U12 | Monetary and timing coverage | NV | L7583, L7700 | 07,10,15,23 | PASS |
| U13 | Scope overlap and history | CV | L7609, L7701 | 17–19 | PASS |
| U14 | Evidence traceability | NV/CV | L7635, L7702 | 20,21 | PASS |
| U15 | Refresh and export | NV/CV | L7661, L7703 | 03,04,13,19,22 | PASS |

U03-A–E thuộc một phiếu U03. U08 PASS ở cấp thiết kế, bằng chứng lịch sử SC-01a/v1 vẫn PARTIAL. U09 giữ OQ-F-09 OPEN và U13 giữ OQ-F-07/09 OPEN (L7519, L7623).

**ChatGPT Independent Final Deliverable Review · 24/24 PASS WITH DISCLOSED LIMITATIONS.** Human PO chấp nhận kết quả REV-004D-01–24. [Reviewer Evidence Index](../docs/phase_4_ui_and_reporting_design.md#s28) xác định phạm vi từng phép kiểm. Reviewer kiểm trực tiếp deliverable, hash, quan hệ và bằng chứng thiết kế. Đối với Git local và remote, Reviewer dựa vào bằng chứng Codex đã báo cáo.

| REV-004D | Phạm vi Reviewer | Dòng D.4 |
|---|---|---|
| 01–03 | Thẩm quyền, danh mục nguồn và MVP | L7142–7144 |
| 04–06 | Vai trò × đầu ra, kiến trúc thông tin và wireframe | L7145–7147 |
| 07–09 | Tiếp nhận, DQ và hợp đồng đầu ra | L7148–7150 |
| 10–12 | Mapping, matching và assessment | L7151–7153 |
| 13–15 | Ngoại lệ, tiền, Timing và KPI | L7154–7156 |
| 16–18 | KPI-08, KPI-10/J0 và quyền công bố | L7157–7159 |
| 19–21 | Lineage, phục hồi và tính khả thi UX | L7160–7162 |
| 22–24 | Bảo toàn lịch sử, UAT và bàn giao | L7163–7165 |

**Phạm vi sửa đã được PO chấp nhận** ([D.4 §01](../docs/phase_4_ui_and_reporting_design.md#s01), L38–55 và [§26](../docs/phase_4_ui_and_reporting_design.md#s26), L5490–5494).

- REV-004D-D1-01 SATISFIED AT ANALYSIS LEVEL. D.1 TR-02.1–7 thay TR-02 cũ, tách quan hệ của occurrence với Original và Candidate, giữ cardinality và ledger.
- D.2 hợp nhất D2-RV01–08 về disposition, overlap, tiền, công bố, export, tám biến thể wireframe và literal nguồn.
- D.3 hợp nhất D3-RV01–14 về mapping, truy vết, hành trình, phiếu, ma trận và bàn giao. REV-004D-D3-01–05 và D3-F-01 SATISFIED AT DESIGN LEVEL.

**Danh mục bằng chứng thiết kế.** Số liệu đối chiếu trên bản D.4 đã nghiệm thu. Các nhóm tình huống có thể dùng chung bằng chứng.

| Phạm vi | Kết quả | Locator D.4 |
|---|---|---|
| Cấu trúc | 30 mục, 254 bảng Markdown, 14 wireframe chính và 8 bổ sung | §§01–30, §11 L1039–1052, §§12–17,21–22 |
| Hành trình | 2 vai trò NV/CV, 2 nguồn giả lập Internal/Provider, 4 đầu ra R/E/T/B, 8 tuyến vai trò–đầu ra, 10 nhóm hành trình | §§06–07 L342–713, §12 L1188–1189, §28 Matrix A |
| Giao diện | 7 trang, 14 view, 11 khu vực chức năng, 16 quyết định DD1 được duyệt | §§08–10 L786–799, L911–948, §30 L7751–7766 |
| Truy vết | 20 REQ, 59 liên kết REQ–BR, 26 BR, 18 BDR, 79 quan hệ BR–BDR đúng loại (77 T và 2 G), 26 yêu cầu UI | §24 L5032–5312 |
| Dữ liệu | 86 FLD và 86 FM, 410 cạnh phụ thuộc, 78 ánh xạ đầu ra trên 66 FLD phân biệt, 9 trường dùng chung, 39 ánh xạ phụ trên 33 trường | §§23–24 L4726–5312 |
| Truy cập và báo cáo | 16 đường truy cập, 13 nhóm KPI | §16 L2567–2582, §18 L3279–3297, §28 Matrix B |
| Trạng thái | 23 trạng thái × 13 hành động, 299 điều kiện kiểm soát | §19 L4176–4202 |
| Chất lượng và phân loại | 11 nhóm DQ, 16 subcheck, 16 MAP-D, 5 trạng thái chuẩn hóa, 25 tổ hợp, 5 outcome, 6 dòng Decision Table và 7 bước đánh giá, 21 mã Reason và 8 tầng hiển thị | §§13–15 L1488, L2017, L2046, L2067, L2286 |
| Design Walkthrough | DW01–DW24 gồm 23 PASS và 1 PARTIAL (DW13) | [§27](../docs/phase_4_ui_and_reporting_design.md#s27) L5591–5614, L6082–6109 |
| AI Verification | V-D01–V-D22 gồm 21 PASS và 1 PARTIAL (V-D19) | §28 L7007–7028, riêng L7025 |
| Tình huống thiết kế | CASE-R01–08, CASE-D2-R01–18, N01–N30 và NC01–NC07 | §27 L6738–6772, L6807–6993 |

**Quyết định và nghĩa vụ kế thừa.** Giữ DEC-001–010, gồm DEC-008 APPROVED — R1, DEC-009 APPROVED — S2, R-A/M2/T1 và năm lựa chọn C.2 §40.1 tại [C.4 §2.1](../docs/phase_4_pipeline_and_reconciliation_design.md#s02) L151–155 về retry, DQ, tính lại, audit và phục hồi writer. Giữ DD1-C01–16, gồm IA-C Hybrid, REP-B kết hợp REP-C, VIS-B và EX-B ([D.4 §30](../docs/phase_4_ui_and_reporting_design.md#s30) L7751–7766).

- CF-004D-01 · SC-19a. Independent Reviewer xác nhận D.4 hợp nhất đúng nhãn và đơn vị đếm. Raw inventory và lineage 2/2 vị trí, receipt 2/2 file, assignment 1/2 occurrence. I/2 ở raw hold. P/2 → CP2 → UP. UP là Unit duy nhất. B=0/1 trên phần đã rà. Chặn công bố toàn kỳ phụ thuộc (§13 L1673–1685, §26 L5492–5494, DW12 L6040–6064).
- CF-004D-02 · SC-08c. IT-027 có claim mâu thuẫn. J0 có căn cứ riêng. Timing +172801 giây độc lập dẫn tới X. E_CONFLICT là primary, T_OUT là additional (§15 L2384–2406).
- CF-004D-03 · Phân biệt 0/1 với 0/0 và missing với withheld. Giữ tổng hiển thị 99,99%, không tự hiệu chỉnh. Midpoint 1/32 = 3,125% giữ OQ-F-09 OPEN (§18 L3555–3591, §27 L6384–6385).
- Giữ CF-004C-01–03 về population, phân số chính xác, overlap, P/A/V, alias, primary/additional, assessment và outcome basis. Không trình phần quan sát được thành toàn kỳ đã xác nhận hoặc suy priority, deadline hay SLA từ tầng hiển thị (§30 L7768–7784).

**Giới hạn nghiệm thu.** PO nghiệm thu trên tài liệu và wireframe. Codex chưa xác nhận Mermaid bằng render thực tế trong D.4. Chưa triển khai Streamlit, chạy kiểm thử phần mềm, kiểm database, concurrency, phục hồi hoặc export round-trip thực tế. Chưa đo accessibility, điều hướng bàn phím, screen reader, độ tương phản và usability thực tế. Các con số trên chỉ phản ánh bằng chứng thiết kế.

**Bảo toàn toàn bộ [ngoại lệ Phase 3 tại CHG-030](#đóng-phase-3-tại-chg-030)** (D.4 §26 L5496–5581). Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION, E-AC PARTIAL, P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. REV-003E-07–10 OPEN và OQ-F-01–13 OPEN.

DS-01/SC-00/v1 đóng băng tại CHG-027 với 18 raw occurrence, 54 biến thể và 59 snapshot. Raw projection lịch sử 59/59, kiểm chứng nghiệp vụ độc lập 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. Trong 206 UAT ID lịch sử, 52 có fixture trực tiếp và 154 không có fixture trực tiếp. Giữ nguyên dataset và oracle, không mở sealed actual hoặc tạo actual. Sai khác receipt lịch sử tại REV-003E-09 vẫn OPEN. SC-01a/v1, WT-02, S02, DW13 và V-D19 cùng giữ PARTIAL.

**Bàn giao và gate.** Giữ đủ D3-H01–18 theo D.4 §30 L7711–7745. H01–16 cho E/F, H17 cho E về kiểm chứng runtime và H18 cho F về ma trận và truy vết. Giữ phạm vi bàn giao cho Phase 5–8. Phase 4 IN_PROGRESS, TASK-004A–D DONE (4/6), 4/7 deliverable đã tạo và 4/7 ACCEPTED. P4-AC-01–07 PENDING (0/7 ACCEPTED). D.4 chỉ cung cấp bằng chứng hỗ trợ P4-AC-04. TASK-004E/F NOT_STARTED. Tiếp theo là ChatGPT TASK-004D Closure Review, sau đó chờ Human PO cấp quyền riêng.

### Đóng TASK-004E tại CHG-037

Theo «PO FINAL ACCEPTANCE — TASK-004E» ngày 26/12/2026, Human Product Owner nghiệm thu TASK-004E và [Verification & Non-functional Design](../docs/phase_4_verification_strategy.md) E.4 v1.0 ngày 26/12/2026, SHA-256 `0e85c5eb550b714b485e441c3e942d88de5179c72099fb3b64ae3ab72a14c50e`. PO chấp nhận kết quả Independent Review, HUMAN UAT và các giới hạn bằng chứng đã công bố, không yêu cầu rework, duyệt CHG-037 và chỉ cấp quyền đóng TASK-004E. TASK-004E NOT_STARTED → DONE.

**E-AC-01–18 · 18/18 ACCEPTED.** Giữ nguyên điều kiện nghiệm thu tại Final TASK-004E PLAN §26 và [E.4 §30](../docs/phase_4_verification_strategy.md#e30). Tên rút gọn theo quyết định PO. Số dòng trong hồ sơ này tra theo đúng bản E.4 đã nghiệm thu.

| Task AC | Phạm vi | E.4 §30 | Kết quả PO |
|---|---|---|---|
| E-AC-01 | Scope and verification levels. | L5179 | ACCEPTED |
| E-AC-02 | Baseline and authority. | L5180 | ACCEPTED |
| E-AC-03 | Requirements traceability. | L5181 | ACCEPTED |
| E-AC-04 | Historical UAT coverage. | L5182 | ACCEPTED |
| E-AC-05 | Expected scope. | L5183 | ACCEPTED |
| E-AC-06 | Business correctness. | L5184 | ACCEPTED |
| E-AC-07 | Financial integrity. | L5185 | ACCEPTED |
| E-AC-08 | Data quality and raw. | L5186 | ACCEPTED |
| E-AC-09 | Model and architecture. | L5187 | ACCEPTED |
| E-AC-10 | KPI and reporting. | L5188 | ACCEPTED |
| E-AC-11 | UI/UX. | L5189 | ACCEPTED |
| E-AC-12 | Transaction and recovery. | L5190 | ACCEPTED |
| E-AC-13 | Non-functional requirements. | L5191 | ACCEPTED |
| E-AC-14 | Performance and capacity. | L5192 | ACCEPTED |
| E-AC-15 | Isolation and custody. | L5193 | ACCEPTED |
| E-AC-16 | Historical preservation and regression. | L5194 | ACCEPTED |
| E-AC-17 | Walkthrough and HUMAN UAT readiness. | L5195 | ACCEPTED |
| E-AC-18 | Handoff and repository integrity. | L5196 | ACCEPTED |

**HUMAN UAT EU01–EU12 · 12/12 PASS.** Human PO xác nhận ngày 26/12/2026 trên tài liệu thiết kế, có ChatGPT Reviewer hỗ trợ. Kết quả ghi tại đây. Giữ nguyên 36 ô PO trong [E.4 §31](../docs/phase_4_verification_strategy.md#e31) và trạng thái lịch sử tại thời điểm lập tài liệu.

| HUMAN UAT | Nội dung | E.4 §31 | Kết quả PO |
|---|---|---|---|
| EU01 | Giao dịch đúng toàn trình. | L5261 | PASS |
| EU02 | Nhập lại, cạnh tranh và lịch sử. | L5283 | PASS |
| EU03 | Tiền, phí và economic item. | L5305 | PASS |
| EU04 | Nhiều căn cứ ngoại lệ. | L5327 | PASS |
| EU05 | Timing và dữ liệu thời gian thiếu. | L5349 | PASS |
| EU06 | Nguồn vắng, header-only và hold. | L5371 | PASS |
| EU07 | KPI đúng tổng nhưng sai thành viên. | L5393 | PASS |
| EU08 | Quyền công bố giá trị KPI. | L5415 | PASS |
| EU09 | Evidence, projection và historical version. | L5437 | PASS |
| EU10 | Lost response, crash và recovery. | L5459 | PASS |
| EU11 | UI, export và publication restrictions. | L5481 | PASS |
| EU12 | Evidence limitations và authority. | L5503 | PASS |

**EU08 theo revision đã duyệt** (§28 L5089 và §31 L5423–5430). SC-05/v1 giữ B=0/1. SC-15a có kỳ rỗng, B=0/0 chưa xác định. SC-15b thiếu P nên hoãn KPI toàn kỳ. SC-16a đủ căn cứ hợp nhất, B=1/3. SC-16b/c giữ riêng từng báo cáo khi chưa đủ proof. SC-17a có tổng chính xác 100%, tổng hiển thị 99,99%. SC-17b giữ chính xác 3,125%, midpoint policy OPEN.

**Lịch sử ChatGPT Independent Review được PO chấp nhận** (§01 L11–18, §29 L5142–5167 và quyết định PO ngày 26/12/2026).

| Mốc | Kết quả | Revision và phạm vi |
|---|---|---|
| Final TASK-004E PLAN | APPROVED | REV-004E-PLAN-01 SATISFIED. Áp dụng EU08 revised. |
| E.1 Independent Final Review | 24/24 PASS | REV-004E-E1-01 SATISFIED. Giữ TR01–15. |
| E.2 Independent Final Review | 28/28 PASS WITH DISCLOSED LIMITATIONS | REV-004E-E2-01, REV-004E-E2-02 và REV-004E-E2-03 SATISFIED AT DESIGN LEVEL. Giữ TR2-01–08. |
| E.3 Independent Final Review | PASS WITH DISCLOSED LIMITATIONS | Đã áp dụng E3-EC-01/02/03. REV-004E-E3-01 và REV-004E-E3-02 SATISFIED. E3-L03 xử lý ở cấp lập chỉ mục thiết kế theo authority xác định và phân loại GAP. Chưa xác nhận toàn bộ expected nghiệp vụ. |
| E.4 Independent Final Deliverable Review | REV-004E-01–24 · 24/24 PASS WITH DISCLOSED LIMITATIONS | Không còn yêu cầu targeted revision hoặc rework cho E.4 v1.0. |

**Đính chính AI Verification.** ChatGPT Reviewer phát hiện báo cáo hội thoại tổng hợp nhầm 8 ĐẠT-TK và 16 ĐẠT-GH. PO chấp nhận kết quả đếm lại dưới đây cho 24/24 AI Verification Checks đã thực hiện (danh mục §29 L5111–5134). Bản E.4 không có lỗi tổng hợp này. Giữ nguyên kết quả từng V-E, tách riêng với 24 Independent Reviewer Checks.

- **9 ĐẠT-TK** — V-E01, V-E02, V-E03, V-E04, V-E05, V-E06, V-E10, V-E23, V-E24.
- **15 ĐẠT-GH** — V-E07, V-E08, V-E09, V-E11, V-E12, V-E13, V-E14, V-E15, V-E16, V-E17, V-E18, V-E19, V-E20, V-E21, V-E22.

**Bằng chứng thiết kế và truy vết do ChatGPT Reviewer kiểm tra.** Nghiệm thu chỉ ở cấp tài liệu thiết kế. Kết quả này không xác nhận kiểm thử phần mềm, runtime, kiểm chứng nghiệp vụ độc lập, khắc phục lịch sử, khả năng vận hành production hoặc nghiệm thu Phase 4.

| Phạm vi | Bằng chứng | Locator E.4 |
|---|---|---|
| Cấp kiểm chứng và nghĩa vụ | 15 cấp, 29 source ID, 18 nhóm nghĩa vụ, 114 cặp nguồn–nghĩa vụ. 63 bản ghi bàn giao, 23 cặp bàn giao phân biệt. 14 nhóm GAP, 41 liên kết GAP–nghĩa vụ. | §04, §06.1–3, §27.1–2 |
| Truy vết | 20 REQ, 59 quan hệ REQ–BR, 26 BR, 18 BDR, 79 quan hệ BR–BDR có phân loại, 86 FLD, 86 FM và 410 cạnh phụ thuộc. | §08 L583–781 |
| UAT lịch sử | 206 parent gồm 52 DIRECT và 154 NO_DIRECT. 462 quan hệ UAT–REQ, 112 UAT–scenario, 119 UAT–snapshot và 888 tham chiếu UAT–snapshot–verification-key. | §09.1–10, §10.7 L2499–2574 |
| Expected scope | 59 snapshot, 54 biến thể scenario, 4 snapshot v2 bổ sung. 2.237 EV active, 2.282 evidence–locator, 1.006 claim part, 6.614 IN, 24.607 META, 3.068 USE, 824 kiểm soát measure–object và 3.120 khóa OUT phân biệt. | §10.1–7, §11 |
| Kiến trúc và dữ liệu | 6 component, 16 interface, 45 bảng, 355 cột, 110 khóa ngoại, 41 ràng buộc CHECK, 14 index và 16 access pattern. | §07, §14 |
| DQ | 11 nhóm, 16 subcheck, 32 nhánh và 47 ca DQ lịch sử. | §13 |
| KPI và UI | 13 nhóm KPI, 8 hành trình UI, 78 tham chiếu chính tới 66 trường phân biệt, 299 tọa độ UI guard và 178 hành động áp dụng. | §19–20, L3555–3666 |
| Phi chức năng và kiểm chứng | 28 NFR thuộc 9 miền, 22 quan hệ Performance–Workload, 24 design walkthrough và 12 biểu mẫu HUMAN UAT. | §21–22, §28, §31 |

**Bằng chứng bổ sung sau khi lập E.4.** Tại E.4 Independent Review, ChatGPT Reviewer tái tạo độc lập 3.120 khóa OUT từ E.4 (§10 L2013, L2291 và các bảng liên quan) và xác nhận SHA-256 `d7eeb8f2cbd4d1f1687820c64b3aa23904f973285767c9c8c3af445793b3455b` khớp R1. Giữ nguyên lịch sử E.4. Tập khóa này chỉ bao phủ phạm vi đã định vị. Global Expected Coverage vẫn UNKNOWN DENOMINATOR.

**Quyết định giữ nguyên** (§02 L72–76, §03–04, §07). DEC-001–010 APPROVED, gồm DEC-008 R1 và DEC-009 S2. Demo MVP local dùng Python, SQLite, Streamlit và CLI dùng chung Business Rules engine. Giữ R-A/M2/T1, ED-01 B, ED-02 B, ED-03 B, ED-04 PF-C và ED-05 A. Không đổi Business Rules, representation hay framework, không phê duyệt thêm threshold hoặc SLA.

**Bảo toàn [ngoại lệ Phase 3 tại CHG-030](#đóng-phase-3-tại-chg-030)** (§10.6, §11, §13, §27 và §32). Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử của TASK-003E giữ PARTIAL. P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED, P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED.

DS-01/SC-00/v1 FROZEN AT CHG-027 với 18 raw occurrence, 54 biến thể và 59 snapshot. Raw projection 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY, KNOWN ORACLE EXPOSURE. Không mở lại Phase 3, tạo expected, mở sealed actual hoặc so sánh oracle.

SC-01a/v1 và WT02/S02/DW13/V-D19 giữ PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. Giữ post-lock restriction của S43/S58/S59, historical subreport limitation của S46–49 và midpoint policy OPEN của S51. Giữ nguyên disposition của từng [EC-G01–12](../docs/phase_4_verification_strategy.md#ec-gap) (§10.6 L2482–2497). Không đóng thêm finding, GAP hoặc OQ.

**Bàn giao và gate.** Phase 4 IN_PROGRESS. TASK-004A–E DONE (5/6), 5/7 deliverable ACCEPTED. P4-AC-01–07 PENDING (0/7 ACCEPTED). E đóng góp thiết kế trực tiếp cho P4-AC-05/06, cả hai chờ nghiệm thu cấp phase (§30). P4-AC-07 vẫn cần Phase Final Review và quyết định đóng phase riêng của PO. TASK-004F NOT_STARTED. Tiếp theo là ChatGPT TASK-004E Closure Review, sau đó chờ Human PO chấp nhận closure và cấp quyền riêng cho TASK-004F PLAN ONLY.

### Đóng TASK-004F tại CHG-038

**Quyết định của Human PO.** Ngày 29/12/2026, Human PO chấp nhận F.4 Final Deliverable Review, xác nhận HUMAN UAT và Final Acceptance cho TASK-004F — Design Validation & HUMAN UAT ở cấp thiết kế. PO chấp nhận các giới hạn đã công bố và không yêu cầu làm lại (NO REWORK REQUIRED). Ngày 30/12/2026, PO phê duyệt [CHG-038](change_log.md) và cấp quyền G-F12 chỉ để đóng task. Ngày thực hiện tại Việt Nam là 30/12/2026. TASK-004F chuyển từ `NOT_STARTED` sang `DONE`.

**Hai bản F.4 v1.0 đã nghiệm thu ngày 29/12/2026.** Dẫn chiếu theo đúng bản khóa tại CHG-037. Giữ nguyên từng byte, Document Control, các ô quyết định và phiếu trống. Hồ sơ dưới đây ghi kết quả theo xác nhận trực tiếp của Human PO trong chỉ dẫn CHG-038.

| Mã | Deliverable | Byte | Dòng | SHA-256 | Kết quả PO |
|---|---|---|---|---|---|
| F-D1 | [docs/phase_4_design_traceability_and_validation.md](../docs/phase_4_design_traceability_and_validation.md) | 441102 | 4241 | `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` | ACCEPTED |
| F-D2 | [docs/phase_4_human_uat_and_handoff.md](../docs/phase_4_human_uat_and_handoff.md) | 77063 | 905 | `d986ead30ed5c124014a22f884fb2aa0cbced559e09cc3d78522d63ed6243966` | ACCEPTED |

**F-AC-01–18 · 18/18 ACCEPTED.** Giữ nguyên điều kiện tại [F-D1 §25](../docs/phase_4_design_traceability_and_validation.md#fd1-25) L4154–4171. Đối chiếu danh mục tại [F-D2 §15](../docs/phase_4_human_uat_and_handoff.md#fd2-15) L748–765. Mỗi liên kết tại cột nguồn dẫn tới dòng tiêu chí, phạm vi kiểm, giới hạn và các chỉ mục bằng chứng.

| Task AC | Nội dung | Điều kiện nghiệm thu gốc | Nguồn và bằng chứng thiết kế | Kết quả PO |
|---|---|---|---|---|
| F-AC-01 | Baseline và authority | Đúng CHG-037, 5/5 digest A–E, DEC-001–010 và nguồn có hiệu lực | [L4154](../docs/phase_4_design_traceability_and_validation.md#f-ac-01) · F-D1 §03, F-D1 §04 | ACCEPTED |
| F-AC-02 | Architecture và interfaces | Đủ 6 components, 16 contracts, 2 nguồn, 2 vai trò và 4 đầu ra | [L4155](../docs/phase_4_design_traceability_and_validation.md#f-ac-02) · F-D1 §06, F-D1 §07 | ACCEPTED |
| F-AC-03 | REQ–BR–BDR | 20 REQ, 59 REQ–BR, 26 BR, 18 BDR, 79 typed relations được đối hai chiều | [L4156](../docs/phase_4_design_traceability_and_validation.md#f-ac-03) · F-D1 §08 | ACCEPTED |
| F-AC-04 | Logical và field traceability | Đủ 14 nhóm, 86 FLD, 86 FM, 410 cạnh, 66 field đầu ra | [L4157](../docs/phase_4_design_traceability_and_validation.md#f-ac-04) · F-D1 §09 | ACCEPTED |
| F-AC-05 | Model integrity | Rà model 45 bảng, 355 cột, 110 FK, 41 CHECK, 14 index, 16 AP và vòng đời | [L4158](../docs/phase_4_design_traceability_and_validation.md#f-ac-05) · F-D1 §10 | ACCEPTED |
| F-AC-06 | Source, DQ và evidence | Đủ 11 DQ, 16 subcheck, 32 nhánh, receipt/projection và claim trace | [L4159](../docs/phase_4_design_traceability_and_validation.md#f-ac-06) · F-D1 §11 | ACCEPTED |
| F-AC-07 | Identity và Matching | Bảo toàn occurrence, Candidate, Unit, duplicate và R05/R06 | [L4160](../docs/phase_4_design_traceability_and_validation.md#f-ac-07) · F-D1 §12 | ACCEPTED |
| F-AC-08 | Financial và Timing | Đủ sáu chiều, exact VND, Signed Δ/r/Δt, basis và biên DEC-005 | [L4161](../docs/phase_4_design_traceability_and_validation.md#f-ac-08) · F-D1 §13 | ACCEPTED |
| F-AC-09 | Outcome và Reason | 16 MAP-D, 5 status, 5 outcome, 21 Reason, 6 DT/7 bước, site và basis | [L4162](../docs/phase_4_design_traceability_and_validation.md#f-ac-09) · F-D1 §14 | ACCEPTED |
| F-AC-10 | KPI và publication | 13/13 nhóm, từng measure có member, contribution, coverage và permission | [L4163](../docs/phase_4_design_traceability_and_validation.md#f-ac-10) · F-D1 §15, F-D2 §12 | ACCEPTED |
| F-AC-11 | UI, export và journeys | Đủ 8 hành trình, 4 output, 299 guard, 178 applicable và EX-B | [L4164](../docs/phase_4_design_traceability_and_validation.md#f-ac-11) · F-D1 §16, F-D2 §07 | ACCEPTED |
| F-AC-12 | Transaction, recovery và NFR | TX1–4, ID-1–7, 28 NFR, 9 domain, 22 workload links có đường kiểm và giới hạn | [L4165](../docs/phase_4_design_traceability_and_validation.md#f-ac-12) · F-D1 §17 | ACCEPTED |
| F-AC-13 | Historical UAT | 206/206 ID, 52 DIRECT, 154 NO_DIRECT, đối đầy đủ quan hệ và locator | [L4166](../docs/phase_4_design_traceability_and_validation.md#f-ac-13) · F-D1 §18 | ACCEPTED |
| F-AC-14 | Expected scope | 59/59 khóa, assertion và disposition đúng authority, reverse reconciliation đầy đủ trong từng population xác định | [L4167](../docs/phase_4_design_traceability_and_validation.md#f-ac-14) · F-D1 §19, F-D1 §20 | ACCEPTED |
| F-AC-15 | Integrated validation | 4/4 tuyến đại diện, 6/6 nhóm walkthrough và mọi bất nhất được giải trình | [L4168](../docs/phase_4_design_traceability_and_validation.md#f-ac-15) · F-D1 §21, F-D1 §22, F-D1 §23 | ACCEPTED |
| F-AC-16 | Historical preservation và custody | 4 findings, 13 OQ, CF/G/H, EC-G01–12, OC12–14 đúng phạm vi | [L4169](../docs/phase_4_design_traceability_and_validation.md#f-ac-16) · F-D1 §23, F-D2 §13, F-D2 §14 | ACCEPTED |
| F-AC-17 | HUMAN UAT thiết kế | Đủ 12 phiếu đề xuất sau khi PO duyệt, bao phủ 2×4 và 6 nhóm, có quan sát và quyết định PO trước nghiệm thu F | [L4170](../docs/phase_4_design_traceability_and_validation.md#f-ac-17) · F-D2 §06, F-D2 §10, F-D2 §15 | ACCEPTED |
| F-AC-18 | Handoff, integrity và closure | Đủ hai deliverable, 7 P4-AC có evidence index, điều kiện bàn giao, version/digest và Git integrity | [L4171](../docs/phase_4_design_traceability_and_validation.md#f-ac-18) · F-D1 §24, F-D1 §25, F-D1 §26, F-D2 §16, F-D2 §18, F-D2 §19, F-D2 §20 | ACCEPTED |

F-AC-17 dựa trên kết quả HUMAN UAT và quyết định PO ngày 29/12/2026 ngoài hai bản khóa. F-AC-18 xác nhận tính toàn vẹn hồ sơ, điều kiện bàn giao và đóng TASK-004F. Quyết định đóng Phase 4 vẫn thuộc gate riêng.

**HUMAN UAT thiết kế · FU01–FU12 · 12/12 PASS.** Human PO cấp quyền và xác nhận kết quả ngày 29/12/2026, với ChatGPT Reviewer hỗ trợ đánh giá thiết kế. Đủ 6/6 nhóm walkthrough, 2 vai trò NV và CV, 4 đầu ra nghiệp vụ và 8 hành trình theo [F-D2 §07](../docs/phase_4_human_uat_and_handoff.md#fd2-07) L130–137. Các locator trong bảng trỏ đến nội dung phiếu gốc tại F-D2 §10. Kết quả PO được ghi riêng tại đây. PO chấp nhận giới hạn và không yêu cầu rework.

| Phiếu | Nhóm | Vai trò và đầu ra | Hành trình | Nội dung PO xác nhận | F-D2 §10 | Kết quả PO |
|---|---|---|---|---|---|---|
| FU01 | F-W01 | NV · Results | JR01 | Direct S1 và bridge F1. | [L308](../docs/phase_4_human_uat_and_handoff.md#fu01) | PASS |
| FU02 | F-W01 | CV · Traceability | JR07 | Financial evidence và contribution. | [L335](../docs/phase_4_human_uat_and_handoff.md#fu02) | PASS |
| FU03 | F-W02 | NV · Results | JR01 | Fee conflict và Timing độc lập. | [L362](../docs/phase_4_human_uat_and_handoff.md#fu03) | PASS |
| FU04 | F-W02 | CV · Exception List | JR06 | Claim, issuer và Adjustment conflict. | [L389](../docs/phase_4_human_uat_and_handoff.md#fu04) | PASS |
| FU05 | F-W03 | NV · Traceability | JR03 | Receipt, occurrence và duplicate proof. | [L416](../docs/phase_4_human_uat_and_handoff.md#fu05) | PASS |
| FU06 | F-W03 | CV · Results | JR05 | Candidate, Unit và historical version. | [L443](../docs/phase_4_human_uat_and_handoff.md#fu06) | PASS |
| FU07 | F-W04 | NV · Business Summary | JR04 | 13 KPI, coverage và publication. | [L470](../docs/phase_4_human_uat_and_handoff.md#fu07) | PASS |
| FU08 | F-W04 | CV · Business Summary | JR08 | Membership, overlap và rounding. | [L497](../docs/phase_4_human_uat_and_handoff.md#fu08) | PASS |
| FU09 | F-W05 | NV · Exception List | JR02 | Missing source, header và raw hold. | [L524](../docs/phase_4_human_uat_and_handoff.md#fu09) | PASS |
| FU10 | F-W05 | CV · Exception List/Traceability | JR06, JR07 | DQ, opaque region và export restriction. | [L551](../docs/phase_4_human_uat_and_handoff.md#fu10) | PASS |
| FU11 | F-W06 | NV · Traceability/Results | JR01, JR03 | DIRECT và NO_DIRECT fixture. | [L578](../docs/phase_4_human_uat_and_handoff.md#fu11) | PASS |
| FU12 | F-W06 | CV · Traceability/Summary | JR07, JR08 | Assertion scope, GAP và custody. | [L605](../docs/phase_4_human_uat_and_handoff.md#fu12) | PASS |

**ChatGPT Independent Review.** Theo xác nhận của Human PO, F.1 Final Review PASS, REV-004F-F1-01/02/03 SATISFIED. F.2 Final Review PASS, REV-004F-F2-01 SATISFIED. F.3 Final Review PASS WITH DISCLOSED LIMITATIONS. F.4 Independent Final Deliverable Review, REV-004F-01–24, đạt 24/24 PASS WITH DISCLOSED LIMITATIONS. PO chấp nhận CF-004F-01/02/03 SATISFIED ở cấp thiết kế. Giữ giới hạn Reviewer đã công bố về Git local Windows và việc chưa trực tiếp xác minh toàn bộ BU, VA, RTM theo hash chính thức.

**Codex AI Verification F.4.** Báo cáo kiểm chứng ngày 29/12/2026 ghi V-F01–24 đã thực hiện 24/24 trên hai bản khóa. F-D1 §25 L4175–4198 là chỉ mục phương pháp kiểm. Giữ nguyên phân loại của báo cáo gốc.

| Phân loại | Số lượng | ID trong phạm vi AI Verification F.4 |
|---|---|---|
| ĐẠT-TK | 6 | V-F01, V-F02, V-F03, V-F04, V-F06, V-F23 |
| ĐẠT-GH | 18 | V-F05, V-F07, V-F08, V-F09, V-F10, V-F11, V-F12, V-F13, V-F14, V-F15, V-F16, V-F17, V-F18, V-F19, V-F20, V-F21, V-F22, V-F24 |
| CẦN SỬA | 0 | — |
| BLOCKED | 0 | — |
| NOT_PERFORMED | 0 | — |

**Phạm vi bằng chứng thiết kế.** Các số dưới đây theo hồ sơ F.4 đã nghiệm thu. Chưa có kết luận kiểm thử phần mềm hay vận hành từ các phép kiểm này.

| Đối tượng | Phạm vi đã đối chiếu | Locator bản khóa |
|---|---|---|
| Kiến trúc và giao tiếp | 6 component, 16 interface, 20 bước. Giữ 19 cặp J–bước khác loại quan hệ. | F-D1 §§06–07 L374–466 |
| Yêu cầu | 20 REQ, 59 REQ–BR, 26 BR, 18 BDR, 79 quan hệ BR–BDR gồm 77 T và 2 G. BR-B-04 giữ T đến BDR-05/06/07/13. | F-D1 §08 L467–555, §21 F-RT02 |
| Field và mapping | 14 nhóm logic, 86 FLD, 86 FM, 410 cạnh input theo ordinal, 78 tham chiếu chính đến 66 field đầu ra phân biệt. | F-D1 §09 L556–828 |
| Mô hình | 45 bảng, 355 cột, 110 FK, 41 CHECK, 14 index, 16 access path. | F-D1 §10 L829–1063 |
| Chất lượng dữ liệu | 11 nhóm DQ, 16 subcheck, 32 nhánh và 47 locator lịch sử. | F-D1 §11 L1064–1169 |
| KPI và giao diện | 13 nhóm KPI, 8 hành trình, 299 ô guard, 178 hành động áp dụng. SC-05 giữ S13 B=0/1, S14 B=1/1 và đọc lại S13 vẫn 0/1. | F-D1 §§15–16 L1476–1778, §22 F-W03 và F-D2 §§07,12 |
| Phi chức năng | 28 NFR, 9 miền, 22 liên kết workload. Không suy SLA. | F-D1 §17 L1779–1958 |
| Ca lịch sử | 206 UAT-ID gồm 52 DIRECT và 154 NO_DIRECT, 462 liên kết UAT–REQ. | F-D1 §18 L1959–2289 |
| Expected | 59 snapshot, 3.120 khóa OUT phân biệt trong phạm vi định vị, 888 liên kết primary tới 648 khóa. Tham chiếu group không cấp thêm expected. | F-D1 §§19–20 L2290–3398 |
| Kiểm tích hợp | 4 tuyến F-RT01–04 và 6 nhóm F-W01–06. | F-D1 §§21–22 L3399–3629 và F-D2 §08 L145–271 |

**Quyết định và ngoại lệ giữ nguyên.** Kế thừa CHG-030–037. Giữ DEC-001–010 APPROVED, gồm DEC-008 R1 và DEC-009 S2, R-A/M2/T1, năm phương án thiết kế C, DD1-C01–16 và ED-01–05 B/B/B/PF-C/A theo [F-D1 §03](../docs/phase_4_design_traceability_and_validation.md#fd1-03). Không thay đổi Business Rules.

Theo [CHG-030](#đóng-phase-3-tại-chg-030), Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử của TASK-003E PARTIAL, P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED, P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED.

DS-01/SC-00/v1 FROZEN AT CHG-027. Historical raw projection 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Global Expected Coverage UNKNOWN DENOMINATOR. Không dùng phiên đã thấy oracle làm clean executor.

Giữ toàn bộ giới hạn và thẩm quyền xử lý tại [F-D1 §23](../docs/phase_4_design_traceability_and_validation.md#fd1-23), [§26](../docs/phase_4_design_traceability_and_validation.md#fd1-26), [F-D2 §13](../docs/phase_4_human_uat_and_handoff.md#fd2-13), [§14](../docs/phase_4_human_uat_and_handoff.md#fd2-14) và [§20](../docs/phase_4_human_uat_and_handoff.md#fd2-20). Không đóng thêm finding, OQ hoặc GAP. EC-G01–12 giữ đúng disposition, OC01–18 chưa kích hoạt. OC12 → OC13 → OC14 cần quyền riêng.

- SC-01a/v1 và WT02/S02/DW13/V-D19 giữ PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. S18 khác currency. S20/S22/S29–32 giữ conditional expected.
- S42–43 thiếu enumeration 24 tọa độ V của x. S43/S58/S59 cần actual lock và quyền riêng. S46–49 giữ giới hạn historical subreport. S51 midpoint policy OPEN.
- Theo CF-004F-03, S52 thiếu currency. S53 thiếu currency đồng thời có hai cột amount, giữ cả hai vị trí và raw, không tự chọn cột (F-D1 L1070–1071, F-D2 L244–245). Giữ biên raw và vùng opaque. S57 giữ I2 ở raw hold và hoãn công bố toàn kỳ phụ thuộc phân bổ.
- Giữ điều kiện chặn khi trình observed/partial thành số toàn kỳ đã xác nhận hoặc biến display tier thành priority, deadline hay SLA chưa được phê duyệt.

**Trạng thái sau G-F12.** Phase 4 IN_PROGRESS. TASK-004A–F DONE, 6/6 task đã đóng, 7/7 deliverable đã được PO nghiệm thu. Đối chiếu hồ sơ CHG-033–038 theo thứ tự A–F cho kết quả 7 + 8 + 14 + 16 + 18 + 18 = 81/81 Task AC ACCEPTED.

P4-AC-01–07 PENDING (0/7 Phase AC ACCEPTED). P4-AC-07 tiếp tục PENDING sau khi đóng TASK-004F. Phase 5–8 NOT_STARTED. Gate tiếp theo là ChatGPT Independent TASK-004F Closure Review. Chỉ sau khi Human PO chấp nhận closure mới xem xét G-P4-1 — Phase Final Review theo [F-D2 §19](../docs/phase_4_human_uat_and_handoff.md#fd2-19). CHG-038 không đóng Phase 4 và không kích hoạt Phase 5.

<a id="phase-4-chg-039"></a>

### Đóng Phase 4 — Solution Design tại CHG-039

Ngày 30/12/2026, Human PO chấp nhận kết quả rà soát CHG-038 và các giới hạn đã công bố. ChatGPT Independent Phase 4 Final Review tại G-P4-1 đạt PASS WITH DISCLOSED LIMITATIONS, không có blocker mới. Human PO quyết định Phase Final Acceptance tại G-P4-2 ngày 30/12/2026, chấp nhận toàn bộ giới hạn và không yêu cầu rework. Cùng ngày, PO phê duyệt CHG-039 và cấp quyền G-P4-3. Ngày ghi closure tại Việt Nam là 30/12/2026. Phase 4 IN_PROGRESS → DONE.

**Hồ sơ nghiệm thu thiết kế tại baseline CHG-038.** Human PO xác nhận HUMAN UAT với sự hỗ trợ của Reviewer. Kết quả chỉ áp dụng ở cấp thiết kế, chưa kiểm thử phần mềm. Các số dòng dưới đây thuộc checklist này.

| Task DONE | Closure | Task AC ACCEPTED | HUMAN UAT PASS | Deliverable ACCEPTED |
|---|---|---|---|---|
| **TASK-004A** | CHG-033 | 7/7 · L448 | 7/7 · L452–458 | 1 |
| **TASK-004B** | CHG-034 | 8/8 · L476–483 | 8/8 · L491–498 | 1 |
| **TASK-004C** | CHG-035 | 14/14 · L525–538 | 10/10 · L546–555 | 1 |
| **TASK-004D** | CHG-036 | 16/16 · L602–617 | 15/15 · L623–637 | 1 |
| **TASK-004E** | CHG-037 | 18/18 · L699–716 | 12/12 · L722–733 | 1 |
| **TASK-004F** | CHG-038 | 18/18 · L792–809 | 12/12 · L817–828 | 2 |
| **6/6** | CHG-033–038 | **81/81** | **64/64** | **7/7** |

**Phase AC · 7/7 ACCEPTED.** Điều kiện gốc tại L434–440. Chỉ mục [F-D1 §24](../docs/phase_4_design_traceability_and_validation.md#fd1-24) ghi bằng chứng lúc khóa bản. Các mốc 0/7 trước đây, nhãn DRAFT, PENDING và phiếu trống phản ánh lịch sử. Quyết định cuối của PO được ghi tại CHG-039.

| Phase AC | Human PO | Bằng chứng thiết kế | Locator bản nghiệm thu | Giới hạn còn hiệu lực |
|---|---|---|---|---|
| P4-AC-01 | ACCEPTED | 2 nguồn, 2 vai trò, 4 đầu ra, 6 component, 16 interface. DEC-008 R1 và DEC-009 S2 APPROVED. Python, SQLite, Streamlit và CLI dùng chung engine. | F-D1 L4027, A §§5–13 | Demo MVP local, một writer. |
| P4-AC-02 | ACCEPTED | 14 nhóm logic, 86 FLD, 86 FM, 410 cạnh input–mapping, 66 field đầu ra. 45 bảng, 355 cột, 110 FK, 41 CHECK, 14 index, 16 access path. | F-D1 L4044, B §§8–23 | Chưa kiểm ràng buộc trên database thực. |
| P4-AC-03 | ACCEPTED | 26 BR, 16 MAP-D, 5 trạng thái chuẩn, 5 outcome, 21 Reason, 6 DT và 7 bước xét. Sáu chiều assessment, VND chính xác, Fee, Adjustment, Timing và quyền công bố. | F-D1 L4061, C §§9–20 | Giữ mở kết luận thiếu chứng từ hoặc policy. |
| P4-AC-04 | ACCEPTED | 8 hành trình, 4 đầu ra, 13 nhóm KPI, 299 ô guard, 178 áp dụng. FU01–12 PASS. | F-D1 L4078, D §§7–24, F-D2 §10 | Giữ nhãn observed/partial, scope, version lịch sử và hạn chế làm tròn. |
| P4-AC-05 | ACCEPTED | 11 DQ, 16 subcheck, tối thiểu 32 nhánh đạt/lỗi, 47 ca DQ lịch sử. 28 NFR, 9 miền, 22 liên kết workload. Thiết kế kiểm VND, ID, thời gian, raw, retry, audit, rerun, transaction và recovery. | F-D1 L4095, E §§12–26 | Chưa chạy phần mềm, đo hiệu năng hay thử khôi phục. |
| P4-AC-06 | ACCEPTED | 20 REQ, 59 REQ–BR, 18 BDR, 79 BR–BDR (77 T, 2 G). 206 UAT-ID (52 DIRECT, 154 NO_DIRECT), 462 UAT–REQ, 59 snapshot, 3.120 OUT phân biệt, 888 liên kết primary. 4 finding và 13 OQ có thẩm quyền hoặc nơi tiếp nhận. | F-D1 L4112, §§18–23, E §§8–11,27 | Giữ F2-OBS-01–05, phân biệt loại quan hệ, thẩm quyền nguồn và giới hạn bằng chứng. |
| P4-AC-07 | ACCEPTED | PO nghiệm thu F rồi quyết định đóng phase riêng sau Phase Final Review. | F-D1 L4129, F-D2 §§18–19, CHG-038–039 | Kích hoạt phase tiếp theo cần quyền riêng. |

**Trình tự P4-AC-07**

1. Codex hoàn tất design verification TASK-004F.
2. ChatGPT hoàn tất Independent F.4 Review.
3. Human PO xác nhận FU01–FU12.
4. Human PO nghiệm thu TASK-004F.
5. CHG-038 đóng TASK-004F.
6. P4-AC-07 vẫn PENDING tại CHG-038.
7. Human PO chấp nhận CHG-038 Closure Review.
8. ChatGPT hoàn tất Phase Final Review tại G-P4-1.
9. Human PO nghiệm thu P4-AC-01–06, hoàn tất P4-AC-07 và quyết định đóng Phase 4 tại G-P4-2.
10. G-P4-3 ghi CHG-039 theo quyền PO. P4-AC-07 ACCEPTED.

**Quyết định kế thừa.** Theo F-D1 §03, giữ DEC-001–010 APPROVED, R-A/M2/T1, năm lựa chọn C, DD1-C01–16, ED-01–05 B/B/B/PF-C/A, Business Rules, KPI, bảo toàn raw và evidence, toàn vẹn tài chính và hạn chế công bố.

**Ngoại lệ và giới hạn.** Theo [CHG-030](#đóng-phase-3-tại-chg-030), F-D1 §§23,26 và F-D2 §§13–14,20, Phase 3 DONE WITH APPROVED EXCEPTIONS, TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử PARTIAL, P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED, P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED. Không đóng thêm finding, OQ hoặc GAP.

DS-01/SC-00/v1 FROZEN AT CHG-027. Historical raw projection 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Global Expected Coverage UNKNOWN DENOMINATOR.

- SC-01a/v1 PARTIAL, WT02/S02/DW13/V-D19 PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. S18 khác currency. S20/S22/S29–32 giữ expected có điều kiện.
- S42–43 thiếu enumeration 24 tọa độ V của x. S43/S58/S59 cần actual lock và quyền riêng. S46–49 giữ giới hạn historical subreport. S51 midpoint policy OPEN.
- S52 thiếu currency. S53 thiếu currency và có hai cột amount, giữ cả hai vị trí và raw, không tự chọn cột. Bảo toàn biên raw và vùng opaque. S57 giữ I2 ở raw hold, assignment 1/2, hoãn công bố toàn kỳ phụ thuộc phân bổ.
- EC-G01–12 giữ disposition. OC01–18 chưa kích hoạt. OC12 → OC13 → OC14 cần đúng thứ tự và quyền riêng.
- Reviewer dựa trên báo cáo Codex để đối chiếu Git Windows và governance local, chưa trực tiếp xác minh toàn bộ BU, VA, RTM theo hash chính thức. Chưa có software execution hoặc independent actual.

**Phạm vi bàn giao thiết kế được PO chấp nhận** theo [F-D2 §18](../docs/phase_4_human_uat_and_handoff.md#fd2-18) và [F-D1 §23](../docs/phase_4_design_traceability_and_validation.md#handoff).

| Nơi tiếp nhận | Nội dung và điều kiện |
|---|---|
| Phase 5 · MVP | Kiến trúc, database và model, pipeline, đối soát, UI, báo cáo và nghĩa vụ kiểm chứng. Implementation và module tests cần quyền riêng. |
| Phase 6 · Integration | Tích hợp, hồi quy, DQ, recovery, concurrency, NFR. Actual, custody và kiểm chứng độc lập theo từng gate. |
| Phase 7 · Business UAT | Hành trình nghiệp vụ, bốn đầu ra, KPI, tình huống bất lợi và HUMAN UAT trên phần mềm thực tế. |
| Phase 8 · MVP Completion | Version, inventory, khả năng tái lập, giới hạn, bằng chứng, rủi ro còn lại và bàn giao MVP. |
| Human PO/BA | Quyết định về finding, OQ, GAP, policy và phạm vi. |
| Custodian tương lai | Isolation, clean input, expected scope, actual lock, manifest và receipt. |

Phase 5–8 NOT_STARTED. Chưa phân công cá nhân, cấp quyền cho việc bị chặn hoặc xác nhận sẵn sàng production. Tiếp theo là ChatGPT Phase 4 Closure Review. Git và kích hoạt Phase 5 cần quyền PO riêng.

## Giai đoạn 5

**Xây dựng MVP**

- **Đầu vào** — Thiết kế, phạm vi chức năng, công nghệ và các task đã duyệt.
- **Công việc và đầu ra** — Thiết lập môi trường kỹ thuật (Technical Setup), phát triển bộ máy đối soát (Reconciliation Engine), dashboard và báo cáo (Reporting) theo phạm vi đã chốt.
- **Tiêu chí nghiệm thu dự kiến** — Có thể dựng lại môi trường theo hướng dẫn. Mỗi quy tắc đã triển khai có ca kiểm thử. Chỉ số trên dashboard và báo cáo khớp kết quả đối soát trên cùng đầu vào và cách tính đã duyệt.
- **Bằng chứng nghiệm thu** — Chờ kết quả thiết lập, kiểm thử chức năng và xác nhận của PO.

## Giai đoạn 6

**Kiểm thử tích hợp**

- **Đầu vào** — Các chức năng đã xây dựng, bộ tình huống được duyệt và dữ liệu kiểm thử giả lập.
- **Công việc và đầu ra** — Chạy luồng nhập → đối soát → dashboard → báo cáo, ghi kết quả thực tế và danh sách lỗi.
- **Tiêu chí nghiệm thu dự kiến** — Đối chiếu được từng kết quả với bản ghi đầu vào và quy tắc áp dụng. Sai lệch giữa kết quả thực tế và kỳ vọng được ghi rõ để xử lý trước UAT.
- **Bằng chứng nghiệm thu** — Chờ báo cáo kiểm thử tích hợp và kết quả xử lý lỗi.

## Giai đoạn 7

**UAT nghiệp vụ**

- **Đầu vào** — Bản đã kiểm thử tích hợp, kịch bản nghiệp vụ, Acceptance Criteria và lỗi còn mở.
- **Công việc và đầu ra** — BA/PO thực hiện UAT, ghi kết quả từng tình huống, vấn đề còn tồn tại và yêu cầu làm lại nếu có.
- **Tiêu chí nghiệm thu dự kiến** — Mỗi tình huống có kết quả thực tế, kết quả mong đợi và đánh giá của BA/PO. PO quyết định nghiệm thu hoặc yêu cầu làm lại.
- **Bằng chứng nghiệm thu** — Chờ biên bản UAT và quyết định của PO.

## Giai đoạn 8

**Hoàn tất MVP**

- **Đầu vào** — Kết quả UAT, danh sách tồn đọng, phạm vi bàn giao và quyết định của PO về triển khai.
- **Công việc và đầu ra** — Chuẩn bị bàn giao, triển khai (Deployment) khi được PO cho phép, hoàn thiện tài liệu sử dụng và vận hành (Documentation), chuẩn bị Portfolio với dữ liệu giả lập và kết quả đã kiểm chứng.
- **Tiêu chí nghiệm thu dự kiến** — PO xác nhận kết quả triển khai trong phạm vi cho phép, tài liệu bàn giao, bằng chứng dùng cho Portfolio và cách xử lý tồn đọng.
- **Bằng chứng nghiệm thu** — Chờ hồ sơ bàn giao và quyết định kết thúc MVP của PO.

Thay đổi về cách chia giai đoạn, phạm vi hoặc tiêu chí được theo dõi trong [Nhật ký thay đổi](change_log.md).
