# Checklist các giai đoạn PayRecon

[Bảng trạng thái](phase_status.md) ghi tiến độ hiện tại. Giai đoạn 0–2 đã được PO nghiệm thu. PO phê duyệt PLAN và kích hoạt Giai đoạn 3 tại CHG-023 ngày 10/12/2026. Phạm vi và tiêu chí chi tiết của Giai đoạn 4–8 còn `PROPOSED`.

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
- **Bằng chứng nghiệm thu** — Chờ thiết kế, bản phác thảo giao diện và quyết định của PO.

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
