# Checklist các giai đoạn PayRecon

[Bảng trạng thái](phase_status.md) ghi tiến độ hiện tại. PO đã nghiệm thu Giai đoạn 0 và 1, phê duyệt PLAN Giai đoạn 2 ngày 09/12/2026. Phạm vi và tiêu chí chi tiết của Giai đoạn 3–8 còn `PROPOSED`.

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

**Đặc tả dữ liệu**

- **Đầu vào** — Phạm vi, Business Rules đã duyệt và mô tả các nguồn dữ liệu trong phạm vi.
- **Công việc và đầu ra** — Lập từ điển dữ liệu và đặc tả đầu vào. Ghi cấu trúc CSV/Excel theo nguồn, mã giao dịch dạng chuỗi, ngữ nghĩa số tiền và phí, mốc thời gian, múi giờ và cách truy về bản ghi gốc.
- **Tiêu chí nghiệm thu dự kiến** — BA đối chiếu được ý nghĩa từng trường giữa hai nguồn. Quy tắc kiểm tra, chuẩn hóa, biểu diễn VND chính xác và xử lý thời gian được kiểm chứng bằng ví dụ giả lập theo quy tắc đã duyệt.
- **Bằng chứng nghiệm thu** — Chờ đặc tả dữ liệu, ví dụ và xác nhận của PO.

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
