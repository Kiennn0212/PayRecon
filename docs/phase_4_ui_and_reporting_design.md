# PayRecon · Thiết kế giao diện và báo cáo

**TASK-004D · D.4 v1.0 · Phase 4 — Solution Design**

> DRAFT cho ChatGPT Independent Final Deliverable Review. Đọc theo hành trình tại [§06](#s06) hoặc chọn [wireframe](#s11). Khi rà một giá trị, tra [mapping](#s23), [căn cứ](#s24) và [phiếu UAT](#s29).

**Mục lục**

| Mục | Nội dung | Mục | Nội dung |
| --- | --- | --- | --- |
| 01 | [Document Control](#s01) | 16 | [Source Traceability Design](#s16) |
| 02 | [Purpose and Scope](#s02) | 17 | [Business Summary Design](#s17) |
| 03 | [Source and Governance Baseline](#s03) | 18 | [KPI Presentation Register](#s18) |
| 04 | [UX Principles and Terminology](#s04) | 19 | [UI State and Action Matrix](#s19) |
| 05 | [Business Roles and Responsibilities](#s05) | 20 | [Filters, Search, Sort and Return](#s20) |
| 06 | [User Journey Register](#s06) | 21 | [Publication and Export Controls](#s21) |
| 07 | [Role-to-Output Coverage](#s07) | 22 | [Snapshot, History and Rerun](#s22) |
| 08 | [Information Architecture](#s08) | 23 | [Field-to-UI Mapping](#s23) |
| 09 | [Navigation and Context](#s09) | 24 | [Bidirectional Traceability](#s24) |
| 10 | [Screen Inventory](#s10) | 25 | [Visual Design, Accessibility and Feasibility](#s25) |
| 11 | [Wireframe and Interaction Conventions](#s11) | 26 | [Findings, Open Questions and Limitations](#s26) |
| 12 | [Source Intake and Preview](#s12) | 27 | [Design Walkthrough Verification](#s27) |
| 13 | [Receipt, Data Quality and Recovery](#s13) | 28 | [AI Verification and Acceptance Criteria](#s28) |
| 14 | [Reconciliation Results Design](#s14) | 29 | [HUMAN UAT Preparation](#s29) |
| 15 | [Exception List Design](#s15) | 30 | [Handoff and Deferred Decisions](#s30) |

<a id="s01"></a>

## 01. Document Control

| Thuộc tính | Giá trị |
|---|---|
| Tài liệu | docs/phase_4_ui_and_reporting_design.md · D.4 v1.0 · 24/12/2026 |
| Tác giả và phạm vi | Codex Executor · G-D4 · hợp nhất thiết kế đã duyệt và kiểm chứng tĩnh |
| Thẩm quyền | Human PO/BA quyết định nghiệp vụ và nghiệm thu. ChatGPT review độc lập. |
| Trạng thái | Chờ review. Chưa HUMAN UAT, chưa nghiệm thu D-AC hoặc đóng task. |
| Baseline | main · 868a0443b3ae15a3775588964853f075aa949a5a · CHG-035 |
| Kiểm soát phiên bản | v1.0 hợp nhất PLAN, D.1 + TR-02, D.2 + RV01–08, D.3 + RV01–14. Chỉ áp dụng nội dung sau sửa. |
| Quy ước kiểm | PASS/PARTIAL trong bảng kiểm chỉ mô tả bằng chứng thiết kế. Ô kết quả và nhận xét của PO tại §29 để trống. |

### Lịch sử hợp nhất

| Nguồn | Phạm vi có hiệu lực | Đích trong tài liệu |
| --- | --- | --- |
| D.1 + TR-02.1–7 | Hai quan hệ độc lập của occurrence, cardinality, ledger | §05–07,16,24,27 |
| D2-RV01 | Nhãn chưa gán và disposition | §13,19 |
| D2-RV02–04 | Overlap, tiền, publication và export | §17–18,21 |
| D2-RV05–07 | Tám biến thể WF-11 đến WF-14 | §17,21,22 |
| D2-RV08 | Literal có biên nhìn thấy và byte | §12,16 |
| D3-RV01–02 | UI15, provenance T/G | §24 |
| D3-RV03–06 | Vị trí field, visibility và drill-down | §14–18,23,25 |
| D3-RV07–09 | NV/CV tại DW17/19, JR03, N27–30 | §07,27 |
| D3-RV10–12 | Phiếu, readiness, matrix, handoff | §26–30 |
| D3-RV13 | 39 mapping phụ, 33 field | §23,28,30 |
| D3-RV14 | U03, JR05, DW06/24, điều kiện V09 | §07,14,15,27–30 |

<a id="s02"></a>

## 02. Purpose and Scope

Hai vai trò dùng cùng một phiên bản dữ liệu để kiểm tra kết quả, rà ngoại lệ, truy nguyên và xác định phần báo cáo được phép công bố. PO/BA dùng phiếu để đánh giá thiết kế. Developer và tester có thể đi từ một vùng trên màn hình đến hợp đồng dữ liệu, tình huống kiểm và điều kiện chặn. Toàn bộ ví dụ dùng dữ liệu synthetic của Demo MVP.

### Mục tiêu thiết kế

| Mã nội bộ | Mục tiêu | Dấu hiệu thiết kế đáp ứng |
|---|---|---|
| OBJ-01 | Biết đang xem dữ liệu nào | Scope, kỳ, T, version luôn nhận diện được |
| OBJ-02 | Nhận diện vấn đề nguồn sớm | Source coverage và lỗi ở vùng đầu |
| OBJ-03 | Đọc đúng đơn vị đối soát | Một dòng Results tương ứng một Unit |
| OBJ-04 | Giải thích kết luận | Outcome, basis và sáu chiều truy được |
| OBJ-05 | Rà ngoại lệ | Primary, additional, site, claim và câu hỏi |
| OBJ-06 | Truy căn cứ | Raw, evidence, usage hai chiều |
| OBJ-07 | Đọc KPI đúng mẫu | Tử/mẫu, coverage, member và exclusion |
| OBJ-08 | Phục hồi an toàn | Tra request trước retry, giữ bản chốt cũ |
| OBJ-09 | Hạn chế nhầm phiên bản | Historical label và context được ghim |
| OBJ-10 | Khả thi trong MVP | Dùng chức năng trình bày phù hợp S2 |

### Ranh giới MVP

Ngoài phạm vi

- RBAC hoặc quản trị tài khoản.
- Giao việc, chuyển cấp phê duyệt hay đóng ticket.
- SLA, deadline hoặc ưu tiên xử lý.
- Sửa trực tiếp raw hoặc kết quả đối soát.
- Ghép thủ công khi thiếu Business Rule.
- Dashboard nhiều kỳ chưa hòa giải membership.
- Framework frontend, BI platform hoặc dịch vụ cloud mới.
- Excel ingestion tổng quát ngoài hai CSV contract hiện hành.

<a id="s03"></a>

## 03. Source and Governance Baseline

Phase 4 IN_PROGRESS. TASK-004A/B/C DONE. TASK-004D/E/F NOT_STARTED trong governance. P4-AC-01–07 PENDING. CHG-035 xác nhận C.4 và bảo toàn CHG-030. Xem CK L434–440,590 và CHG L43. Quyết định G-D4 cho phép tạo riêng tài liệu này.

### Nguồn hợp nhất và kiểm soát đầu vào

Gói PayRecon_TASK-004D_D4_Inputs_CHG-035.zip · SHA-256 `3eed811796fa84e86eb1f418fe82e5793c8035d6a7288cb10dc066b05017bc60`. SHA-256 dưới đây tính trên byte gốc. Dùng văn bản nguồn theo phiên bản có hiệu lực, chuẩn hóa bố cục bảng và hàng rào mã khi hợp nhất.

| Tài liệu | SHA-256 |
| --- | --- |
| 01_PLAN.md | `1f91d97acea3fdcad3fca28990c7159898ac2d589ef46c4f9f8995ac7d3a4627` |
| 02_D1.md | `6ca0137a9e1343b59ea340903ae2aa53a2cde2fc07f50929fe8e9defdd18e0f0` |
| 03_D1_TR02.md | `82196fd745ec8c1dca2fe51508d4b9266e66f418341ceb6fa287690a37a74844` |
| 04_D2.md | `1b11633515f38238d5ecd2ed19e3a3b051559b2b75841d3e3fbb6ecfae739944` |
| 05_D2_RV01-08.md | `ea0a4672bb68f4e9adfcd6493500be7d3a123abcdcf65c538c248183277cf4ef` |
| 06_D3.md | `3ff2d66d0b9fbf0103ce4b8b41e03d756c5c57409091bb914cef302c8c1d2984` |
| 07_D3_RV01-12.md | `6cb82d2ddbf35a5c37a881b62164ac316aa235ea5a6cf9c374efbfa462ab5a1f` |
| 08_D3_RV13-14.md | `03a0415a393c0b5e30ba2fcd68938a9fad0f0e7b606bd6f4a0cee152b4a20f32` |

### Chỉ mục nguồn và locator

Số sau mã nguồn là dòng trong file gốc, ví dụ C1822 = C.4 L1822. B và C đứng riêng trong công thức có nghĩa theo ngữ cảnh nghiệp vụ. Các cột View và WF dùng cùng số hai chữ số. JR05, JR-05 hay 05 trong cột JR cùng chỉ một hành trình. Tương tự với DW, KPI, ST, UI, AP và D-AC.

| Mã | Nguồn | Số dòng |
| --- | --- | --- |
| BA | [phase_1_business_analysis.md](phase_1_business_analysis.md) | 121 |
| MVP | [phase_1_mvp_scope.md](phase_1_mvp_scope.md) | 79 |
| BR | [phase_2_business_rules.md](phase_2_business_rules.md) | 738 |
| HAND | [phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) | 124 |
| BU | [phase_2_business_uat.md](phase_2_business_uat.md) | 1028 |
| DT | [phase_2_decision_table.md](phase_2_decision_table.md) | 142 |
| KPI | [phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) | 465 |
| PKG | [phase_2_task_002d_review_package.md](phase_2_task_002d_review_package.md) | 491 |
| VR2 | [phase_2_validation_report.md](phase_2_validation_report.md) | 520 |
| DD | [phase_3_data_dictionary.md](phase_3_data_dictionary.md) | 345 |
| DQ | [phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) | 470 |
| FM | [phase_3_field_mapping.md](phase_3_field_mapping.md) | 740 |
| HU | [phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) | 240 |
| SS | [phase_3_source_specification.md](phase_3_source_specification.md) | 136 |
| PACK | [phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) | 517 |
| RTM | [phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) | 681 |
| VR | [phase_3_validation_report.md](phase_3_validation_report.md) | 162 |
| B | [phase_4_data_model_design.md](phase_4_data_model_design.md) | 2060 |
| C | [phase_4_pipeline_and_reconciliation_design.md](phase_4_pipeline_and_reconciliation_design.md) | 2398 |
| A | [phase_4_solution_architecture.md](phase_4_solution_architecture.md) | 685 |
| CHG | [change_log.md](../project-management/change_log.md) | 49 |
| DEC | [decision_log.md](../project-management/decision_log.md) | 164 |
| CK | [phase_checklist.md](../project-management/phase_checklist.md) | 628 |
| PS | [phase_status.md](../project-management/phase_status.md) | 47 |
| AGENTS | [AGENTS.md](../AGENTS.md) | 80 |

| Thiết kế đã nghiệm thu | SHA-256 |
| --- | --- |
| phase_4_data_model_design.md | `984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38` |
| phase_4_pipeline_and_reconciliation_design.md | `b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445` |
| phase_4_solution_architecture.md | `471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565` |

### Quyết định nghiệp vụ và nền tảng

| ID | Quyết định đã duyệt |
| --- | --- |
| DEC-001 | A — Demo MVP theo KH8. |
| DEC-002 | Ghép 1:1 có kiểm soát theo reference_id nguyên văn trên tập ứng viên đã xác định theo DEC-006. |
| DEC-003 | Exact Amount Matching, Amount Tolerance = 0 VND. BR-B-01–03. |
| DEC-004 | Phí và điều chỉnh cấp giao dịch theo chứng từ và mô hình thu đã xác nhận. BR-B-04–05. |
| DEC-005 | Phương án B · cửa sổ đối xứng 48 giờ liên tục giữa hai mốc thanh toán cùng sự kiện. |
| DEC-006 | Giữ mọi ghi nhận nguồn, phân loại theo bằng chứng. Chỉ nhập lại nguyên vẹn có đủ căn cứ mới cho phép tính chung ứng viên Matching. |
| DEC-007 | Đơn vị DEC-010, ba KPI chính trên Nᵢ, 13 nhóm, kỳ đối soát C và một phiên bản tại T. |
| DEC-008 | R1 — giữ cấu trúc repository hiện hành, bổ sung theo tiến độ. |
| DEC-009 | S2 — Python + SQLite + Streamlit cho Demo MVP local, CLI dùng chung engine. |
| DEC-010 | Một outcome có basis và mọi reason trên một đơn vị theo bảng quyết định của Demo MVP. |

### Ownership

| Component | Trách nhiệm được bảo toàn |
|---|---|
| C1 | Intake, custody, projection |
| C2 | Identity, DQ, assignment, membership |
| C3 | Assessment, DT, outcome, Reason, L1 |
| C4 | Persistence, integrity, snapshot, writer |
| C5 | Aggregation, contribution, coverage, L2/L3 |
| C6 | Interaction, presentation, export |

Đường xử lý UI đi qua J04–06, J13–16. Chuỗi cung cấp dữ liệu giữ J01–03, J07–12.

C6 nhận response từ owner tương ứng. C6 không tự resolve assignment, chọn outcome, tính contribution hoặc mở quyền publication.

Căn cứ C L270–289, L297–339.

Một writer qua C4. Demo MVP local dùng Python, SQLite, Streamlit. CLI dùng chung Business Rules engine. R1 giữ cây repository, S2 giới hạn công nghệ theo DEC-009.

| Representation | Contract |
| --- | --- |
| R-A | Original bytes bất biến trong BLOB, giữ digest, length, locator |
| M2 | Canonical integer TEXT, số nguyên VND chính xác |
| T1 | Canonical UTC TEXT, offset, actual precision và comparator chính xác |

### Năm lựa chọn C.2 · C L147–155

| Chủ đề | Lựa chọn | Lý do | Điều kiện |
| --- | --- | --- | --- |
| Recovery | Retry toàn attempt | Đơn giản hóa proof và isolation | Chỉ sau kiểm an toàn C §23 |
| DQ | Kiểm tại điểm sử dụng và đối tập khi chốt | Phân rõ semantic owner và technical owner | P17 đối tập độc lập |
| Reassessment | Tính lại trong phạm vi cần thiết | Tránh tái dùng kết luận mất hiệu lực | Bảo toàn snapshot cũ |
| Audit | Field-level theo B.4 | Đủ AP08, member và publication trace | Cả input_attr và target_attr |
| Writer recovery | Exclusive authority và durable inspection | Ngăn stale writer và duplicate commit | Mất quyền thì dừng ghi |

<a id="s04"></a>

## 04. UX Principles and Terminology

### Quy ước trình bày tiền, mã và thời gian

- Tiền VND hiển thị chính xác đến đồng, có dấu khi đại lượng có dấu.
- Tách trường tiền nguyên văn khỏi trường tiền đã diễn giải.
- ID luôn được trình bày như chuỗi.
- Không tự trim, case-fold hoặc chuyển `0012` thành `12`.
- Thời gian giữ mốc gốc, offset, precision và semantics.
- Ngày nghiệp vụ từng phía theo `Asia/Ho_Chi_Minh`.
- Tỷ lệ hiển thị hai chữ số thập phân khi đã đủ quy ước.
- Dữ liệu thiếu, invalid, outside, partial và withheld có nhãn riêng.

### Quy ước liên kết

Trong các bảng tiếp theo:

- `A009` = `FLD-A-009`.
- `EV013` = `FLD-EV-013`.
- `A28` = `FM-A-28`.
- `C1822` = C.4 dòng 1822.
- `RT171` = RTM dòng 171.
- `06T` = WF-06, vùng T, tương ứng V06.
- `V1–V6` trong cột visibility là mức hiển thị.
- `DW05` = DW-05.
- `U02` = HUMAN UAT dự kiến U02.
- `AC09` = D-AC-09.

`K=(p,C,T,version)`.

`s` là snapshot identity. Khi đọc kết quả chính thức phải xác định đúng committed `s` của K.

R = Reconciliation Results, E = Exception List, T = Source Traceability, B = Business Summary. Phân biệt I/P là hai phía dữ liệu với I/Q/O là phạm vi của Unit. T trong K là thời điểm chốt. W là DS-01/SC-00/v1. Khi chưa có s, chỉ trình ngữ cảnh tiếp nhận thực có.

### Evidence classes

| Class | Ý nghĩa | Dùng làm bằng chứng thiết kế |
|---|---|---|
| A | Approved requirement, Business Rule, design contract | Có |
| B | Frozen expected đúng scenario, version và thuộc tính | Có |
| C | Counterexample hoặc kiểm tra cơ chế trên giấy | Có |
| D | Runtime, software test hoặc actual | Không |

<a id="s05"></a>

## 05. Business Roles and Responsibilities

### ROLE-01 — Nhân viên đối soát

| Thuộc tính | Kết quả phân tích |
|---|---|
| Business objective | Hoàn thành việc đối chiếu hai nguồn, biết kết quả từng khoản, phần cần rà và phần có thể tổng hợp |
| Responsibilities | Chọn context, chuẩn bị input, preview, xác nhận nhập, theo dõi receipt và xử lý, tra kết quả, xem tổng hợp |
| Business questions | Đã nhận đủ chưa? Khoản này khớp chưa? Vì sao chênh? Phần nào được công bố? |
| Required information | Scope, kỳ, T, version, nguồn dự kiến/thực nhận, Unit, assessment, outcome, limit, KPI, evidence |
| Decision needs | Có cần bổ sung nguồn, kiểm chứng từ, rà tiếp, đọc lịch sử hay thực hiện đánh giá mới? |
| Permitted actions | Preview, xác nhận giao, xác nhận assessment, tra trạng thái, xem bốn output, truy vết, yêu cầu retry hợp lệ, xuất phần được phép |
| Restrictions | Không sửa raw, chọn đại diện tùy ý, phân xử claim, sửa outcome hoặc mở quyền công bố |
| Entry points | Bắt đầu kỳ, giao nguồn, mở request, mở snapshot hoặc tra khoản |
| Expected outcomes | Giải thích được khoản đã xác định, chưa xác định và giới hạn của báo cáo |
| Error/recovery needs | Biết phần nào đã được lưu, có thể gửi lại hay phải tra request, bản nào còn đọc được |
| Evidence needs | Receipt, raw locator, từng phía, Candidate, Unit, assessed dimension, contribution, restriction cause |
| Source | BA L13–28, MVP L19–47,69–72, A L77,121,132,142,146–148, C L313–325 |

#### Nhận định nghiệp vụ

NV có hai trách nhiệm khác nhau cần bảo toàn:

1. Thực hiện thao tác đưa dữ liệu vào hệ thống.
2. Kiểm tra mức độ đáng tin cậy và khả năng sử dụng của đầu ra.

Hoàn tất trách nhiệm thứ nhất chưa chứng minh trách nhiệm thứ hai đã hoàn thành.

NV phải có khả năng trả lời **đã nhận gì**, **đã đối soát được gì** và **được phép sử dụng phần nào**.

### ROLE-02 — Chuyên viên rà soát ngoại lệ

| Thuộc tính | Kết quả phân tích |
|---|---|
| Business objective | Xác định bản chất vấn đề, bằng chứng hiện có, điều chưa rõ và căn cứ cần bổ sung |
| Responsibilities | Xem Review Population, phân tích từng Unit, Reason, site, claim, assessment và tác động báo cáo |
| Business questions | Tại sao khoản này cần rà? Dấu hiệu nào đã xác nhận? Có claim tranh chấp nào? Phần nào độc lập? |
| Required information | Context, membership, outcome, basis, certainty, primary/additional, site, usage, evidence version, owner và restriction |
| Decision needs | Đủ căn cứ giải thích chưa? Cần hỏi ai? Còn thiếu chứng từ hay thiếu policy? Điều gì không bị ảnh hưởng? |
| Permitted actions | Tra cứu đúng phiên bản, xem ngoại lệ, Results liên quan, mở chứng từ, truy raw, xem KPI ảnh hưởng và xuất chi tiết phù hợp |
| Restrictions | Không chọn claim thắng tranh chấp, sửa kết luận, tự áp chính sách mới, giao việc hoặc xác nhận xử lý ngoài MVP |
| Entry points | Ngoại lệ cần rà, Unit liên quan, Reason, vị trí, căn cứ hoặc chỉ tiêu bị hạn chế |
| Expected outcomes | Trình bày được vấn đề, căn cứ chính xác, phần còn mở, đối tượng cần xác minh và tác động |
| Error/recovery needs | Biết locator không hợp lệ, claim chưa đủ quyền, phiên bản khác, bằng chứng bị rút hoặc lịch sử cần chọn lại |
| Evidence needs | Unit, Reason, site, citation, item, từng claim, issuer, purpose, hiệu lực và usage hai chiều |
| Source | BA L15–28, MVP L19,39,69–72, A L78,133,143,146, C L314,324,1054–1135 |

#### Nhận định nghiệp vụ

CV phải có khả năng phân biệt:

- Dấu hiệu quan sát được.
- Căn cứ đã đủ để xác nhận ngoại lệ.
- Giả thuyết chưa được phân xử.
- Phần thông tin còn thiếu.
- Phạm vi kết luận bị ảnh hưởng.

Chức năng rà trong Demo MVP kết thúc ở khả năng xác định và giải thích vấn đề. Chưa bao gồm quản lý vòng đời xử lý ngoại lệ thực tế.

### Vai trò BA/PO

BA/PO xác minh yêu cầu, nguồn, phương án thiết kế và nghiệm thu. Khi kiểm giao diện, BA/PO có thể thực hiện hành trình NV hoặc CV.

Các chủ nguồn I/P và chủ chứng từ là bên cung cấp căn cứ. Không phát sinh persona vận hành hoặc RBAC mới.


### Business Question Register

Các ID BQ dưới đây là mã tham chiếu nội bộ của phân tích.

| ID | Vai trò | Câu hỏi nghiệp vụ | Căn cứ cần tìm được | Nguồn |
|---|---|---|---|---|
| BQ-01 | NV/CV | Tôi đang xem phạm vi, kỳ và bản nào? | K, snapshot, trạng thái bản chốt/lịch sử | C L161,1394–1439 |
| BQ-02 | NV | Gói nhập có đúng nguồn và phiên bản không? | CSV, declaration, export, delivery, evidence | SS L20–36, A L146 |
| BQ-03 | NV | Hệ thống đã thực sự nhận được dữ liệu chưa? | Request, receipt, TX1 và contract state | C L405–455 |
| BQ-04 | NV/CV | Nguồn bị thiếu hay đã nhận nhưng có lỗi? | Expected slot, receipt, header, raw và inventory | C L457–470 |
| BQ-05 | NV | Có thể tiếp tục, tra lại hay thử lại? | Durable state, binding, writer, attempt | C §§21–23 |
| BQ-06 | NV | Hai ghi nhận này có tạo thành cặp hợp lệ không? | H, reference, Candidate và uniqueness | BR-A, C §§10–11 |
| BQ-07 | NV/CV | Vì sao có nhiều dòng cùng mã? | Original, occurrence, G/L/X và phân loại lặp | DEC-006, B W3 |
| BQ-08 | NV | Chênh lệch tiền có thực sự xác định được không? | Hai giá trị, cơ sở, currency, Δ, d | C §13 |
| BQ-09 | NV/CV | Gross và net được giải thích bằng khoản nào? | M, Fee, J, Expected Net và r | C §14 |
| BQ-10 | CV | Những claim nào đang tranh chấp? | Item, từng lời, thời điểm và căn cứ phân xử | PACK L200,353 |
| BQ-11 | NV/CV | Hai mốc thanh toán có đủ căn cứ so và vượt ngưỡng không? | Event, timezone, precision và Δt | C L895–931 |
| BQ-12 | NV/CV | Trạng thái nguồn có nghĩa gì tại T? | Raw status, mapping, authority và compatibility | DT L5–69 |
| BQ-13 | NV/CV | Vì sao Unit có outcome này? | Sáu disposition, DT step và basis | C L996–1026 |
| BQ-14 | CV | Vấn đề nào là primary và phát sinh ở đâu? | Reason, site, citation, certainty | DT L70–98, C §18 |
| BQ-15 | NV | Vì sao khoản của tôi cần chuyển rà? | Review Population, matching scope, raw hold | PACK L403–407 |
| BQ-16 | NV/CV | Dữ liệu hoặc chứng từ nào đã thực sự được sử dụng? | Projection, field selector, usage và item | B AP01/AP08, C §24 |
| BQ-17 | NV | Chỉ tiêu này tính trên những thành viên nào? | Population, contribution, numerator và denominator | KPI L23–414 |
| BQ-18 | NV/CV | Con số này là toàn kỳ, một phần hay chưa xác định? | Coverage, eligibility, limitation và exact value | C L1287–1324 |
| BQ-19 | NV/CV | Tại sao cùng khoản có kết quả khác ở hai bản? | Manifest, predecessor, claim mới và mapping version | PACK L346,355,366 |
| BQ-20 | NV/CV | Tôi có thể xuất phần thông tin nào? | Permission, K/s, coverage, locator và withholding | A L141–143, C §20.2 |

<a id="s06"></a>

## 06. User Journey Register

Mười nhóm công việc JF mô tả thao tác và quyết định. Tám hành trình JR ở §07 ghép chúng theo vai trò và đầu ra.

### JF-01 — Bắt đầu và chọn phạm vi

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-01 · NV/CV |
| 2 | Business goal | Bảo đảm người dùng biết mình đang xem hoặc chuẩn bị đánh giá phạm vi nào |
| 3 | Trigger/entry | Bắt đầu công việc, mở lại lịch sử hoặc chuyển phạm vi |
| 4 | Preconditions | Có căn cứ chọn phạm vi hoặc bản lịch sử cần tìm |
| 5 | Context | p, C, T, business version và s khi đã có kết quả |
| 6 | Input/initial state | Khai báo scope hoặc danh sách bản đã chốt, ST-01/02/15/16 |
| 7 | User actions | Chọn phạm vi, kỳ, cutoff, version và xác minh thông tin |
| 8 | System response | Trả context đã resolve, tình trạng nguồn và availability |
| 9 | Decision points | Xem bản cũ, chuẩn bị giao nguồn hay xác nhận đánh giá mới |
| 10 | Primary path | Chọn K → xác minh version → mở view tương ứng |
| 11 | Alternate path | Chưa có snapshot thì chuyển sang chuẩn bị dữ liệu bằng intent riêng |
| 12 | Empty/error | Không có bản, thiếu context, scope không tương thích hoặc K conflict |
| 13 | Recovery | Bổ sung thông tin hoặc chọn lại đúng context |
| 14 | Drill-down | Xem source inventory, manifest, predecessor và tình trạng bản |
| 15 | Return | Trở về lựa chọn ban đầu, giữ context hợp lệ trước đó |
| 16 | Understanding | Phân biệt phạm vi đang xem với phạm vi sắp tạo |
| 17 | Source | B §16, C L161,1394–1439, A L132–134 |
| 18 | Verification links | DW-01,19,22 · U01,13,15 · D-AC-02,03,12,13 |

### JF-02 — Nhập I/P, khai báo và preview

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-02 · NV |
| 2 | Business goal | Đảm bảo đúng gói dữ liệu trước khi giao |
| 3 | Trigger/entry | Có CSV hoặc chứng từ cần tiếp nhận |
| 4 | Preconditions | Người dùng xác định intent và phía nguồn có căn cứ |
| 5 | Context | Scope, kỳ, T, ngữ cảnh version và nguồn dự kiến |
| 6 | Input/initial state | CSV nguyên gốc, declaration, evidence thực có, ST-01/02 |
| 7 | User actions | Chọn phía, gắn dữ liệu, khai báo bản xuất/lần giao, kiểm preview |
| 8 | System response | Trình lại gói, phần còn thiếu và dấu hiệu lỗi có thể nhận biết |
| 9 | Decision points | Xác nhận, sửa lựa chọn trước khi gửi hoặc bổ sung proof |
| 10 | Primary path | Chọn I/P → gắn khai báo → xem lại từng phần → sẵn sàng xác nhận |
| 11 | Alternate path | Chỉ tiếp nhận declaration hoặc evidence theo contract tương ứng |
| 12 | Empty/error | File vắng, file rỗng, sai cấu trúc hoặc thiếu thông tin giao |
| 13 | Recovery | Chọn lại đúng artifact hoặc bổ sung căn cứ, không sửa raw tự động |
| 14 | Drill-down | Xem header, literal mẫu, phạm vi và danh mục phần dữ liệu |
| 15 | Return | Trở về gói chưa xác nhận, giữ rõ thay đổi do người dùng thực hiện |
| 16 | Understanding | Preview cho biết nội dung dự kiến giao, chưa chứng minh receipt |
| 17 | Source | SS L20–36, A L146–148, C §§6–8 |
| 18 | Verification links | DW-01,02 · U01 · D-AC-01,03,06,14 |

### JF-03 — Xác nhận nhập, receipt và kiểm tra nguồn

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-03 · NV chính, CV tra cứu hỗ trợ |
| 2 | Business goal | Biết chính xác dữ liệu đã nhận và còn thiếu |
| 3 | Trigger/entry | NV xác nhận gửi hoặc người dùng cần tra receipt |
| 4 | Preconditions | Có payload được xác nhận hoặc request/delivery thực có |
| 5 | Context | q, binding, event, delivery, receipt và revision khi có |
| 6 | Input/initial state | Gói preview hoặc lần giao đang thực hiện |
| 7 | User actions | Xác nhận, theo dõi, tra request, mở receipt và inventory |
| 8 | System response | Trả mốc tiếp nhận có bằng chứng và tình trạng từng phần |
| 9 | Decision points | Đã nhận đủ hay phải bổ sung proof, source hoặc xử lý lỗi |
| 10 | Primary path | Confirm → custody → xác minh delivery → inventory → TX1 → acknowledgement |
| 11 | Alternate path | TX1 hợp lệ nhưng CSV có lỗi, báo receipt kèm lỗi |
| 12 | Empty/error | Chưa có byte, commit chưa rõ, payload conflict, nguồn vắng |
| 13 | Recovery | Tra q/d/r và binding, tiếp tục đúng IR case |
| 14 | Drill-down | Receipt → projection → raw position hoặc error interval |
| 15 | Return | Trở về thông tin giao nhận đúng lần giao và scope |
| 16 | Understanding | Phân biệt receipt thành công, hợp lệ cấu trúc và đủ dữ liệu nghiệp vụ |
| 17 | Source | C L405–470,1551–1567, B AP13 |
| 18 | Verification links | DW-01–03,12–13 · U01,08 · D-AC-06,12,13 |

### JF-04 — Theo dõi xử lý, lỗi và retry

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-04 · NV thao tác, CV xem giới hạn của bản đọc |
| 2 | Business goal | Xác định xử lý đã đến đâu và hành động nào an toàn |
| 3 | Trigger/entry | Assessment đã xác nhận, mất phản hồi hoặc attempt bị lỗi |
| 4 | Preconditions | Có identity thực tế cho yêu cầu đang tra |
| 5 | Context | q, m, g, t, s và quyền writer ở mức cần thiết |
| 6 | Input/initial state | Active, failed, recovery required hoặc response chưa nhận |
| 7 | User actions | Đọc trạng thái, tra lại, yêu cầu retry khi đủ điều kiện |
| 8 | System response | Trả durable state, lỗi, dependency và bản chốt đang khả dụng |
| 9 | Decision points | Chờ, đọc bản cũ, retry đúng request hay xác nhận reassessment |
| 10 | Primary path | Xác nhận assessment → theo dõi → C4 kiểm → mở committed s |
| 11 | Alternate path | Mất response sau commit thì trả cùng kết quả đã chốt |
| 12 | Empty/error | Stale writer, incomplete generation, technical block hoặc binding conflict |
| 13 | Recovery | Đối durable state, loại trừ writer cũ, retry toàn attempt nếu đủ điều kiện |
| 14 | Drill-down | Trạng thái request → run/attempt → điểm dừng và nguyên nhân |
| 15 | Return | Trở về đúng request hoặc bản committed đã chọn |
| 16 | Understanding | Attempt lỗi chưa phải kết quả nghiệp vụ, đọc lại không tạo đánh giá mới |
| 17 | Source | A L655–661, B W9, C §§21–23 |
| 18 | Verification links | DW-03,04,19,22 · U01,15 · D-AC-12,13 |

### JF-05 — Tra cứu kết quả từng Unit

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-05 · NV chính, CV hỗ trợ |
| 2 | Business goal | Hiểu kết luận của một đơn vị đối soát |
| 3 | Trigger/entry | Tra cứu reference hoặc mở Unit từ Summary/Exception |
| 4 | Preconditions | View thuộc một committed s hợp lệ |
| 5 | Context | K/s, Unit, tập Candidate và phạm vi filter |
| 6 | Input/initial state | Danh sách Unit hoặc reference nguyên văn |
| 7 | User actions | Tìm, chọn Unit, xem membership, sáu chiều và basis |
| 8 | System response | Trả đầy đủ từng disposition, outcome và nguyên nhân |
| 9 | Decision points | Đủ căn cứ giải thích hay cần xem ngoại lệ/chứng từ |
| 10 | Primary path | Reference → Unit → assessment → outcome → basis → nguồn |
| 11 | Alternate path | Nhóm cạnh tranh, single hoặc Scope Unit có proof |
| 12 | Empty/error | Không tồn tại Unit, tập lọc rỗng, sai K/s hoặc thiếu dependency |
| 13 | Recovery | Đối ID, sửa filter, chọn đúng bản hoặc mở lý do hạn chế |
| 14 | Drill-down | Dimension → quantity/status/claim → raw position |
| 15 | Return | Trở lại đúng Unit, danh sách và filter |
| 16 | Understanding | Biết khoản đạt, có ngoại lệ, chưa kết luận hay ngoài phạm vi và vì sao |
| 17 | Source | C §§10–17,20.2.1, HU L22–28 |
| 18 | Verification links | DW-05–10,23,24 · U02–06 · D-AC-05,07,08 |

### JF-06 — Rà ngoại lệ và nhiều Reason

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-06 · CV chính, NV hỗ trợ |
| 2 | Business goal | Xác định vấn đề, mức xác nhận và câu hỏi còn mở |
| 3 | Trigger/entry | Unit cần rà hoặc nhóm Reason trong Summary |
| 4 | Preconditions | Có confirmed/review membership, hoặc phiếu raw cần rà độc lập |
| 5 | Context | K/s, population, Unit, code và site |
| 6 | Input/initial state | Exception item, code, primary/additional hoặc hold record |
| 7 | User actions | Xem outcome và basis, chọn code, mở từng vị trí và claim |
| 8 | System response | Trả certainty, site, citation, evidence, owner và câu hỏi |
| 9 | Decision points | Có ngoại lệ độc lập? Thiếu chứng từ? Cần xác minh với chủ thể nào? |
| 10 | Primary path | Review Population → Unit → Reason → site → evidence → assessment |
| 11 | Alternate path | Thiếu primary hợp lệ, có nhiều code hoặc chỉ có raw hold |
| 12 | Empty/error | Confirmed rỗng, mapping chưa rõ hoặc chưa có locator đủ căn cứ |
| 13 | Recovery | Xem population phù hợp, mở GAP, trả về bằng chứng gốc |
| 14 | Drill-down | Reason → hai hoặc nhiều vị trí → citation riêng |
| 15 | Return | Trở lại đúng Unit và population, giữ code và filter ban đầu |
| 16 | Understanding | Phân biệt Unit, Reason, vị trí, basis, mức xác nhận và phần còn mở |
| 17 | Source | DT L70–122, C §§17–18, PACK L353,371–373,403–407 |
| 18 | Verification links | DW-06,08,09,11,12 · U03,05,07,08 · D-AC-05,08,11 |

### JF-07 — Truy raw, evidence và usage

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-07 · NV/CV |
| 2 | Business goal | Kiểm chứng căn cứ thực sự của một giá trị hoặc kết luận |
| 3 | Trigger/entry | Chọn field, assessment, Reason, member hoặc evidence |
| 4 | Preconditions | Có endpoint, locus dữ liệu hoặc slot thiếu được giải trình |
| 5 | Context | K/s, m, r, j, selector, purpose và evidence version tương ứng |
| 6 | Input/initial state | Target field hoặc input cụ thể |
| 7 | User actions | Truy ngược input, mở raw/claim, kiểm hiệu lực, truy xuôi nơi sử dụng |
| 8 | System response | Trả đúng quan hệ usage, locator, issuer và trạng thái lời |
| 9 | Decision points | Bằng chứng này được dùng, bị rút, mâu thuẫn hay chưa đủ authority? |
| 10 | Primary path | Kết luận → target selector → usage → input selector → claim/raw |
| 11 | Alternate path | Từ claim hoặc raw truy xuôi tới field đã sử dụng |
| 12 | Empty/error | Nguồn vắng, wrong projection, chưa có usage hoặc selector sai |
| 13 | Recovery | Resolve lại đúng snapshot, chọn đúng item, mở slot hoặc báo integrity gap |
| 14 | Drill-down | Document → version → item → claim → usage → target |
| 15 | Return | Quay lại đúng field, Unit/measure và context trước đó |
| 16 | Understanding | Nhận diện được chứng cứ xác nhận, chứng cứ tranh chấp và phần thiếu |
| 17 | Source | B L1018–1033,1526–1533, C §§8,24 |
| 18 | Verification links | DW-05,07,11,20,21 · U02,04,07,14 · D-AC-09,11 |

### JF-08 — Đọc Summary và kiểm contribution

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-08 · NV chính, CV hỗ trợ |
| 2 | Business goal | Giải thích số liệu tổng hợp và điều kiện sử dụng |
| 3 | Trigger/entry | Xem báo cáo kỳ hoặc ảnh hưởng của một ngoại lệ |
| 4 | Preconditions | Có committed view và permission tương ứng |
| 5 | Context | K/s, population, KPI, measure và đơn vị |
| 6 | Input/initial state | Source coverage, assessment và tập member đã chốt |
| 7 | User actions | Chọn measure, mở tử/mẫu, member, phần thiếu và cause |
| 8 | System response | Trả exact value, displayed value, coverage và restriction |
| 9 | Decision points | Có được công bố toàn kỳ? Có cần bổ sung dữ liệu hoặc giải thích phần thiếu? |
| 10 | Primary path | Summary → measure → member → Results/Trace → quay lại |
| 11 | Alternate path | Xem partial, outside, withheld, empty scope hoặc disputed contribution |
| 12 | Empty/error | Mẫu 0, cardinality chưa biết, source missing, context stale |
| 13 | Recovery | Đối inventory, coverage và dependency, chọn đúng phiên bản |
| 14 | Drill-down | Tử/mẫu hoặc tổng → member đúng grain → evidence |
| 15 | Return | Về đúng KPI, measure, version và bộ lọc trước |
| 16 | Understanding | Số liệu được tính trên tập nào, độ đủ ra sao và cho phép dùng đến đâu |
| 17 | Source | KPI L415–449, B §17, C §§19–20 |
| 18 | Verification links | DW-14–18,21,23 · U09–13 · D-AC-10–12 |

### JF-09 — Mở lịch sử và so ngữ cảnh phiên bản

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-09 · NV/CV |
| 2 | Business goal | Tái hiện kết luận tại đúng thời điểm và hiểu thay đổi |
| 3 | Trigger/entry | Có bản mới, cần xem lại hoặc giải thích thay đổi |
| 4 | Preconditions | Có lịch sử version được lưu và được phép đọc |
| 5 | Context | Hai K/s riêng khi đối chiếu, predecessor và manifest từng bản |
| 6 | Input/initial state | Snapshot đang xem và bản cần tra |
| 7 | User actions | Chọn bản, kiểm thời điểm, membership, claim và quyền công bố |
| 8 | System response | Trả dữ kiện nguyên trạng của từng bản và căn cứ thay đổi khi có |
| 9 | Decision points | Khác biệt do input, chứng từ, membership hay revision nào? |
| 10 | Primary path | v1 → v2 → xem thay đổi → mở lại v1 |
| 11 | Alternate path | Cùng input được reassess bằng intent mới hoặc khác projection |
| 12 | Empty/error | Unit cũ không tồn tại, predecessor sai, version conflict |
| 13 | Recovery | Trở về bản hợp lệ, tìm bằng identity phù hợp, không ghép theo nhãn |
| 14 | Drill-down | Version → manifest → receipt/claim selection → assessment/member |
| 15 | Return | Khôi phục đúng context của bản xuất phát khi còn hợp lệ |
| 16 | Understanding | Bản cũ vẫn có giá trị lịch sử, bằng chứng đến sau không tự sửa kết quả cũ |
| 17 | Source | B §§16,24, C §§21–24, PACK L346,355,366 |
| 18 | Verification links | DW-17,19,20,22 · U13–15 · D-AC-11–13 |

### JF-10 — Xuất thông tin đúng phạm vi

| # | Thuộc tính | Phân tích |
|---:|---|---|
| 1 | ID và role | JF-10 · NV/CV theo view được phép |
| 2 | Business goal | Mang kết quả ra ngoài mà vẫn giữ được nghĩa và căn cứ |
| 3 | Trigger/entry | Người dùng yêu cầu xuất thông tin từ output |
| 4 | Preconditions | C4 resolve đúng committed s và permission hiện hành của bản |
| 5 | Context | K/s, output, population, filter, measure và restriction |
| 6 | Input/initial state | View đã chốt với dữ liệu được phép |
| 7 | User actions | Xác định phạm vi cần xuất và yêu cầu xuất |
| 8 | System response | Trả dữ liệu phù hợp hoặc lý do từ chối, giữ context và nhãn hạn chế |
| 9 | Decision points | Có thể sử dụng toàn bộ hay chỉ phần quan sát được phép? |
| 10 | Primary path | View → kiểm phạm vi → resolve permission → xuất phần hợp lệ |
| 11 | Alternate path | Chỉ được xuất phần đủ điều kiện kèm hạn chế |
| 12 | Empty/error | Không có phần được phép, context sai, version đổi hoặc draft |
| 13 | Recovery | Resolve lại đúng version và quyền, không retry để vượt restriction |
| 14 | Drill-down | Xem nguồn, contribution, coverage và withholding cause trước khi xuất |
| 15 | Return | Giữ nguyên view, filter và version xuất phát |
| 16 | Understanding | Biết bản xuất đại diện cho đúng phần nào và điều gì chưa được xác nhận |
| 17 | Source | A L141–143,450, B AP16, C L1328–1390,1437,1591–1593 |
| 18 | Verification links | DW-12,13,19,22 · U08,09,15 · D-AC-05,12,13 |

<a id="s07"></a>

## 07. Role-to-Output Coverage

### Tám hành trình theo vai trò và đầu ra

| JR | Role/output | Câu hỏi | Đường thực hiện | Mục tiêu hiểu | DW | UAT | D-AC |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JR-01 | NV/R | Giao dịch có khớp, lệch bao nhiêu? | 01M→06F/T/D→07S/M/O | Đọc sáu chiều, Δ, r, Δt, outcome | 05,07,10,23 | 02,04,06 | 02,05,07 |
| JR-02 | NV/E | Vì sao thiếu đối tác hoặc còn raw chưa gán? | 04T → 08P → 09Q nếu có Unit cần rà. Nhánh ledger 08R → 10L/P | Phân biệt raw hold, Unit và nguồn thiếu | 12,13 | 08 | 02,06,08 |
| JR-03 | NV/T | Dòng kết quả đến từ đâu? | Intake 03R/L → 04C/T/A → 10P theo quyền, hoặc committed 06T → 07T → 10P/O/A/U | Xác định receipt, projection và khi có s thì truy Original, Candidate, usage theo dữ liệu thực có | 01,05,20,21 | 01,02,14 | 02,05,06,11,12 |
| JR-04 | NV/B | Tỷ lệ và tiền nào có thể công bố? | 01B→11C/W/B→11R/V12 | Hiểu population, coverage, phần đủ và phần hoãn | 14,15,18,23 | 09,10,12 | 02,10,12 |
| JR-05 | CV/R | Outcome có căn cứ độc lập hay đang cạnh tranh? | 06F/T → 07I/P/S/O/T → V10 theo evidence. V08 chỉ khi Unit thuộc population được xem. V09 khi có căn cứ. Trở về đúng entry, K/s, filter và Unit còn hợp lệ. | Tách membership, status, X và scope | 06,08,09,24 | 03,05 | 02,07 |
| JR-06 | CV/E | Điều gì cần điều tra và căn cứ ở đâu? | 08P/T/D→09O/R/E/Q | Phân biệt primary, additional, claim và basis | 06,08,11,12 | 03,05,07,08 | 02,08 |
| JR-07 | CV/T | Chứng từ dùng ở những kết quả nào? | 09T→10K/U/P/L/B | Truy claim, item, raw và reverse usage | 07,11,20,21 | 04,07,14 | 02,11 |
| JR-08 | CV/B | Tổng hợp ngoại lệ có nhân trùng hay trộn bản? | 11P/R→V12→13D | Kiểm P/A/V, identity, overlap và history | 11,15,16,17,19 | 11,13 | 02,10,13 |

### Nhánh thay thế, phục hồi và quay lại

| JR | Alternative/error path | Drill-down và evidence | Recovery/Return |
|---|---|---|---|
| 01 | Quantity thiếu hoặc outside | 07T → 10U, M/F/J/time | Quay lại đúng Unit và danh sách |
| 02 | Thiếu nguồn hoặc header-only | 08R → 10L, receipt/slot | 04A hoặc 05R, không tạo Unit giả |
| 03 | Projection khác version | AP01, 44(m,r,j) | Chọn lại s hoặc trở về context cũ |
| 04 | L2/L3, mẫu 0 | 12C/W → members/causes | Giữ nhãn hạn chế khi quay lại |
| 05 | Thiếu H/X/B | 07S → 07T → 10U | Giữ nhóm hoặc kết luận mở |
| 06 | Claim tranh chấp | 09E → từng item/claim | Giữ phiếu và yêu cầu bổ sung |
| 07 | Selector sai, thiếu issuer | 10U, 17/42, I06/I13 | Hạn chế kết luận phụ thuộc |
| 08 | Giao chưa rõ hoặc version lệch | WF11A–C, WF13A | Giữ bản riêng, không hợp cưỡng bức |

JR-02 đi qua detail chỉ khi có Unit cần rà. Nhánh raw chưa gán dùng 08R → 10L/P. JR-05 bắt đầu từ V06. SC-03a và O1 dùng V06. V08 trong W chỉ rà {X1,U1,Q1}. 08D mở V09 hoặc V10 theo liên kết có thực, dùng 09T khi phù hợp hoặc tìm lại Unit tại V06 để xem V07. Không có cạnh trực tiếp từ 08D sang V07. Xem U03-A–E tại §29.

### JR-03 · Từ tiếp nhận tới kết quả

**Role:** NV
**Output:** Source Traceability
**Business question:** Dữ liệu đã được tiếp nhận nào có thể đọc và căn cứ nào được sử dụng cho kết quả đã chốt?

#### Nhánh A — Intake only

| Bước | UI | Contract và expected |
|---:|---|---|
| 1 | 03D/A | Xác nhận q, intent và payload binding |
| 2 | 03R | Đọc đúng trạng thái RL01–10 |
| 3 | 03L | Lookup trạng thái bền vững của request |
| 4 | 04C/T | Kiểm inventory và contract disposition |
| 5 | 04A→10P | Đọc raw, projection, locator có thực và được phép |
| 6 | 10B | Quay lại thông tin intake |

Identity có thể sử dụng tùy trạng thái:

```text
01 / 03–08 / 39 / 43
```

Căn cứ C L1567, IR14.

Nếu chưa có assessment:

- Không yêu cầu g, t hoặc s giả.
- Không yêu cầu 44 của một manifest chưa tồn tại.
- Không suy Original hoặc Candidate từ receipt đơn thuần.
- Không tạo Unit, assessment, Reason hoặc KPI.
- Không mở Results như thể đã có kết quả.

Khi người dùng cần assessment mới, phải có intent riêng theo contract.

#### Nhánh B — Committed assessment

| Bước | UI | Contract và expected |
|---:|---|---|
| 1 | 01K hoặc 13D/A | Chọn đúng K và committed s |
| 2 | 06K/C | C4 xác nhận view và permission |
| 3 | 06T/D | Chọn Unit theo identity của s |
| 4 | 07I/P/S/O | Kiểm membership, assessment, outcome và basis |
| 5 | 07T→10K | Xác định đúng manifest |
| 6 | 10P | Xác định đúng receipt, projection và locator |
| 7 | 10O/A/L | Truy Original, Candidate và ledger độc lập |
| 8 | 10U | Truy claim và reverse usage theo selector |
| 9 | 10B→07→06 | Quay lại đúng K/s |

Đường AP01 cho nhánh committed:

```text
20 → 19 → 18 → 14 → 44(m,r,j)
→ 07(r) → 43(r,j) → 08(j,locator)
```

#### Transaction guard

| Boundary | Điều kiện |
|---|---|
| TX1 | Xác nhận custody và inventory |
| TX2 | Assessment intent và manifest hợp lệ |
| TX3 | Ledger, assignment và membership hợp lệ |
| TX4 | Assessment, usage, member, KPI và publication đầy đủ |

Chỉ nhánh B sử dụng Results và assessment của committed snapshot.

### Interface verification

| Interface | Trách nhiệm |
|---|---|
| J04 | NV chuyển lựa chọn và ý định |
| J05 | CV yêu cầu đọc đúng bản |
| J06 | C6 lookup hoặc gửi command tới C4 |
| J13 | C4 trả intake state hoặc committed view |
| J14 | C6 trình Results, Summary, Trace |
| J15 | C6 trình Exception và evidence |
| J16 | C6 gửi gói intake được xác nhận tới C1 |

Căn cứ A L132–144, C L310–325,405–433,1450–1459,1567.

### Negative và recovery

Có receipt hợp lệ nhưng chưa có committed assessment.

Expected:

```text
Receipt lookup       ALLOWED theo quyền
Inventory            ALLOWED theo phần có thực
Raw locator          ALLOWED theo phần có thực
Results              UNAVAILABLE
Unit outcome         UNAVAILABLE
KPI                  UNAVAILABLE
Automatic assessment REJECTED
```

Đối chiếu N30.

**DW:** 01,05,20,21.
**UAT:** U01,U02,U14.
**D-AC:** 02,05,06,11,12.
**Result:** PASS AT DESIGN LEVEL.

<a id="s08"></a>

## 08. Information Architecture

IA-C Hybrid tách tiếp nhận và tra cứu, dùng P1–P7 cho page và C1–C6 cho component. IA-A ưu tiên trình tự, IA-B ưu tiên đầu ra. Bảng điểm là căn cứ lựa chọn thiết kế, số thao tác là ước lượng.

| Phương án | Weighted score | Thao tác dự kiến |
|---|---:|---:|
| IA-A | 4,30/5 | 18 |
| IA-B | 4,25/5 | 15 |
| **IA-C** | **4,55/5** | **16** |

### Ý tưởng

Tách hai nhóm nhu cầu thường xuyên:

- **Chuẩn bị dữ liệu** dành cho quá trình tiếp nhận, kiểm tra và xử lý.
- **Tra cứu và báo cáo** dành cho các đầu ra nghiệp vụ của snapshot được phép đọc.

Tổng quan và lịch sử là các điểm truy cập độc lập.

### Sitemap

```text
PayRecon
│
├── Tổng quan
│
├── CHUẨN BỊ DỮ LIỆU
│   └── Tiếp nhận và xử lý
│       ├── Nhập và khai báo
│       ├── Xác nhận tiếp nhận
│       ├── Kiểm tra nguồn
│       └── Xử lý và phục hồi
│
├── TRA CỨU VÀ BÁO CÁO
│   ├── Kết quả đối soát
│   ├── Ngoại lệ
│   ├── Truy xuất căn cứ
│   └── Báo cáo tổng hợp
│
└── Lịch sử và xuất dữ liệu
```

### WF-IA-C — Wireframe tổng quan

```text
┌───────────────────┬──────────────────────────────────────────────────┐
│ PAYRECON          │ TỔNG QUAN ĐỐI SOÁT                               │
│                   │                                                  │
│ ● Tổng quan       │ A-12    12/2026    v1 ĐÃ CHỐT    [Đổi bản ▾]    │
│                   │ Chốt 31/12/2026 23:59:59 +07                    │
│ CHUẨN BỊ DỮ LIỆU  ├──────────────────────────────────────────────────┤
│   Tiếp nhận       │ [✓] Đã nhận 2/2 nguồn      [Kiểm tra nguồn]     │
│   và xử lý        │ [!] Một số chỉ tiêu chỉ đủ một phần             │
│                   ├──────────────────────────────────────────────────┤
│ TRA CỨU           │                                                  │
│   Kết quả         │ Tìm mã tham chiếu [_______________] [Tra cứu]   │
│   Ngoại lệ        │                                                  │
│   Truy xuất       │  10 ĐƠN VỊ       1 NGOẠI LỆ      3 CẦN RÀ        │
│   Báo cáo         │  [Kết quả]       [Xác nhận]      [Danh sách]     │
│                   │                                                  │
│ QUẢN LÝ BẢN       │  THÀNH CÔNG      NGOẠI LỆ        CHƯA KẾT LUẬN   │
│   Lịch sử         │    75,00%          12,50%           12,50%       │
│   và xuất         │     6/8             1/8              1/8         │
│                   │                                                  │
│                   │ [Nhập nguồn mới]           [Mở báo cáo chi tiết] │
└───────────────────┴──────────────────────────────────────────────────┘
```

Các số liệu là minh họa SC-00/v1. Ba chỉ tiêu cuối sử dụng cùng Nᵢ=8.

| Page | Business view | Wireframe | Mục đích |
|---|---|---|---|
| P1 | V01 | WF-01 | Tổng quan đối soát |
| P2 | V02 | WF-02 | Nhập và xem trước |
| P2 | V03 | WF-03 | Xác nhận tiếp nhận |
| P2 | V04 | WF-04 | Kiểm tra nguồn |
| P2 | V05 | WF-05 | Xử lý và phục hồi |
| P3 | V06 | WF-06 | Kết quả đối soát |
| P3 | V07 | WF-07 | Chi tiết đơn vị |
| P4 | V08 | WF-08 | Danh sách ngoại lệ |
| P4 | V09 | WF-09 | Chi tiết ngoại lệ |
| P5 | V10 | WF-10 | Truy xuất căn cứ |
| P6 | V11 | WF-11 | Báo cáo tổng hợp |
| P6 | V12 | WF-12 | Chi tiết chỉ tiêu |
| P7 | V13 | WF-13 | Lịch sử phiên bản |
| P7 | V14 | WF-14 | Xác nhận xuất |

### Hành vi

| Tình huống | Thiết kế |
|---|---|
| Chưa có dữ liệu | Tổng quan hiển thị hướng dẫn và nút tiếp nhận |
| Đang tiếp nhận | Hiển thị request hiện hành và nút tiếp tục |
| Đã có bản chốt | Tổng quan hiển thị source coverage, hạn chế và các đường tra cứu |
| NV | P1 → P2 → P3/P6 → P5 |
| CV | P1 → P4 → P3/P5 |
| Recovery | P1 dẫn trực tiếp tới request lỗi tại P2 |
| History | P7 hoặc bộ chọn bản dùng chung |
| Export | Mở V14 từ output, giữ nguồn điều hướng để quay về |

### Đánh giá

**Ưu điểm**

- Hai vai trò đều có đường vào trực tiếp.
- Tiếp nhận và tra cứu bản chốt được phân biệt rõ.
- Phù hợp nhu cầu tra cứu nhiều lần sau khi processing kết thúc.
- Có chỗ trình trạng thái request mà vẫn giữ bản committed trước.
- Bốn output có vùng nghiệp vụ riêng, thuận tiện cho trace hai chiều.

**Nhược điểm và rủi ro**

- Số page cao nhất trong ba phương án.
- Tổng quan có nguy cơ lặp thông tin với Business Summary.
- Cần thống nhất component trình bày context giữa các page.
- Cần kiểm soát lựa chọn step tại khu vực tiếp nhận khi Streamlit rerun.

**Khả thi với Streamlit:** Cao ở cấp thiết kế, với điều hướng dạng page, form, bảng, nút mở chi tiết, lựa chọn có điều kiện và truy vấn view theo context.

<a id="s09"></a>

## 09. Navigation and Context

### Ngữ cảnh chung

Dùng một vùng context dùng chung trên mọi page.

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Phạm vi [A-12 ▾]    Kỳ [12/2026 ▾]     Phiên bản [v1 ▾]            │
│ Chốt 31/12/2026 23:59:59 +07        [ĐÃ CHỐT]     [Xem lịch sử]    │
│ Nguồn I: Đã nhận    P: Đã nhận       Biên nhận 2/2                 │
│ [!] Phí, điều chỉnh và số dư mới đủ căn cứ trên 2/3 cặp.           │
└─────────────────────────────────────────────────────────────────────┘
```

Ba mức context:

| Mức | Thông tin | Khả năng nhìn thấy |
|---|---|---|
| Mức 1 | Phạm vi, kỳ, version, T, trạng thái bản | Trực tiếp |
| Mức 2 | Receipt coverage, hạn chế, predecessor | Trực tiếp hoặc mở rộng |
| Mức 3 | p, m, g, t, s, rule/config, projection revision | Chi tiết kỹ thuật có đường truy |

Khi chưa có snapshot, UI hiển thị context thực có. Không tạo `s`, `m`, receipt hoặc version giả chỉ để điền vùng context.

### Luồng màn hình IA-C

```mermaid
flowchart TD
    H["V01 Tổng quan"]
    N["V02 Nhập và xem trước"]
    R["V03 Xác nhận và biên nhận"]
    Q["V04 Kiểm tra nguồn"]
    P["V05 Xử lý và phục hồi"]
    L["V06 Kết quả"]
    U["V07 Chi tiết đơn vị"]
    E["V08 Ngoại lệ"]
    D["V09 Chi tiết ngoại lệ"]
    T["V10 Truy xuất căn cứ"]
    B["V11 Báo cáo tổng hợp"]
    M["V12 Chi tiết chỉ tiêu"]
    V["V13 Lịch sử"]
    X["V14 Xác nhận xuất"]

    H --> N --> R --> Q --> P
    P -->|Đã chốt| L
    P -->|Cần phục hồi| P
    H --> L
    H --> E
    H --> B
    H --> V
    L --> U
    E --> D
    D --> U
    U --> T
    D --> T
    Q --> T
    B --> M
    M --> U
    M --> D
    M --> T
    V -->|Chọn bản| H
    L --> X
    E --> X
    T --> X
    B --> X
```

**Mô tả thay thế:** Từ tổng quan, người dùng có thể thực hiện tiếp nhận hoặc mở trực tiếp dữ liệu đã chốt. Results và Exception có detail riêng. Detail và KPI breakdown dẫn tới Trace. Lịch sử thay đổi bản đang đọc. Xuất dữ liệu luôn đi qua bước kiểm tra context và permission.

Mọi đường drill-down có hành động quay về nguồn đã mở nó.

Các mũi tên trong bảng hành trình biểu diễn thứ tự truy nghiệp vụ. Đường truy có thể qua bước trung gian trong sơ đồ. Resolve đúng K/s, selector và quyền ở mỗi lần mở. Sau khi đổi version, không giữ detail của Unit vắng mặt.

<a id="s10"></a>

## 10. Screen Inventory

### Phân bổ 11 functional areas

| Functional area | View | IA-A | IA-B | IA-C |
|---|---|---|---|---|
| IA-01 Tổng quan | V01 | A1 | B0 | P1 |
| IA-02 Scope và version | V01,V13 | A1 + header | Header | Header + P7 |
| IA-03 Import và preview | V02 | A2 | B0 | P2 |
| IA-04 Declaration và evidence | V02,V10 | A2,A5 | B0,B3 | P2,P5 |
| IA-05 Receipt và DQ | V03,V04 | A2,A3 | B0 | P2 |
| IA-06 Processing và recovery | V05 | A3 | B0 | P2 |
| IA-07 Results | V06,V07 | A4 | B1 | P3 |
| IA-08 Exception | V08,V09 | A4 | B2 | P4 |
| IA-09 Trace | V10 | A5 | B3 | P5 |
| IA-10 Summary | V11,V12 | A6 | B4 | P6 |
| IA-11 History và export | V13,V14 | A1,A6 | B0 | P7 |

### Screen/view register

#### A. Mục tiêu, entry, grain và nguồn

| View | Tên tiếng Việt | Role và mục tiêu | Entry/context | Grain và nguồn |
|---|---|---|---|---|
| V01 | Tổng quan đối soát | NV/CV chọn công việc | Mở ứng dụng, context đã chọn | Scope, request hoặc snapshot. C4/C5 |
| V02 | Nhập và xem trước | NV kiểm gói nhập | Chọn phạm vi, nguồn sẵn có | Gói, file, declaration, item. C1/C6 |
| V03 | Xác nhận tiếp nhận | NV xác định trạng thái giao | Preview, request đã xác nhận | q, delivery, receipt. C1/C4 |
| V04 | Kiểm tra nguồn | NV/CV xem lỗi và giới hạn | Receipt, inventory hoặc snapshot | Slot, position, DQ issue. C1–C5 |
| V05 | Xử lý và phục hồi | NV theo dõi yêu cầu | Input đủ điều kiện hoặc request cũ | Request/run/attempt. C4 |
| V06 | Kết quả đối soát | NV/CV tìm Unit | Committed K/s | Một Unit. C3/C4 |
| V07 | Chi tiết đơn vị | NV/CV giải thích kết quả | V06,V09,V12 | Unit, dimension, quantity. C2–C4 |
| V08 | Danh sách ngoại lệ | CV/NV xác định phần cần rà | Committed K/s | Unit theo population. C3/C5 |
| V09 | Chi tiết ngoại lệ | CV/NV kiểm Reason và evidence | V08,V12,V07 | Unit, code, site, claim. C3/C4 |
| V10 | Truy xuất căn cứ | NV/CV tra hai chiều | Raw, issue, field, member | Một đường lineage. C1–C5 |
| V11 | Báo cáo tổng hợp | NV/CV đọc kết quả kỳ | Committed K/s và permission | Một measure. C5 |
| V12 | Chi tiết chỉ tiêu | NV/CV kiểm thành viên | KPI và measure cụ thể | Member/contribution/cause. C5 |
| V13 | Lịch sử phiên bản | NV/CV đọc lại bản cũ | Scope hoặc current snapshot | K, manifest, generation, predecessor. C4 |
| V14 | Xác nhận xuất | NV/CV kiểm phạm vi xuất | Output và selection hiện tại | View được phép của một `s`. C4/C5/C6 |

#### B. Nội dung và tương tác

| View | Hierarchy, field và đơn vị | Filter/search/sort và action |
|---|---|---|
| V01 | Context → nguồn → giới hạn → tổng quan → công việc | Chọn bản, tìm reference, mở intake hoặc output |
| V02 | Phía, export, version, gói → preview literal → cảnh báo | Đổi file trước xác nhận, xem từng phía, mở declaration |
| V03 | Gói xác nhận → request → custody → receipt | Tra `q`, xem từng phần và biên nhận |
| V04 | Nguồn → DQ → locator → impact → owner | Lọc phía, loại lỗi, trạng thái, tìm locator |
| V05 | Trạng thái → điểm dừng → bản gần nhất đã chốt → recovery | Tra request, làm mới, retry có điều kiện |
| V06 | K → số Unit → filter → danh sách → detail | Tìm ID, reference, outcome, loại Unit, sort |
| V07 | Outcome/basis → membership → sáu chiều → chứng từ | Chọn chiều, xem dữ liệu I/P, mở nguồn |
| V08 | Population → số Unit → reason → danh sách → raw chưa gán | Lọc code, certainty, scope, tìm Unit |
| V09 | Basis → primary/additional → site → claim → câu hỏi | Chọn code, site, claim, mở V07/V10 |
| V10 | Context → vị trí → identity/assignment → usage | Tìm nguồn, locator, claim, chọn chiều truy |
| V11 | Permission → population → KPI chính → bổ sung → coverage | Chọn nhóm thông tin, mở measure, xem xuất |
| V12 | Giá trị → phép tính → membership → contribution/cause | Đủ/thiếu/ngoài, tìm member, sort theo giá trị đúng kiểu |
| V13 | Scope → bản → T → predecessor → thay đổi | Lọc kỳ, chọn version, mở bản |
| V14 | Output → context → selection → quyền → xác nhận | Xem trước, chọn phạm vi hợp lệ, hủy hoặc xuất |

#### C. State, restriction, recovery và verification link

| View/Wireframe | Trạng thái và giới hạn chính | Recovery/return | Source và kiểm chứng dự kiến |
|---|---|---|---|
| V01/WF-01 | ST01–02,15–19 | Chọn lại phạm vi hoặc tiếp tục request | A L121,181. DW01,19 |
| V02/WF-02 | ST02–03,09 | Chỉnh lựa chọn trước gửi | SS L22–36, C §6. DW01–02 |
| V03/WF-03 | ST04–06 | Lookup request, không tự gửi lại | C L405–455. DW01,03 |
| V04/WF-04 | ST07–11 | V10, bổ sung chứng cứ theo bản mới | C §§7–11. DW02,12–14 |
| V05/WF-05 | ST12–14 | Inspect, retry hoặc mở bản cũ | C §§21–23. DW03–04 |
| V06/WF-06 | ST15–16,21 | Bỏ lọc hoặc chọn lại bản | C L1330–1344. DW05–06 |
| V07/WF-07 | ST10–11,15–18 | V10 hoặc quay về danh sách | B AP04–08, C §§12–17. DW05–10,23–24 |
| V08/WF-08 | ST10–11,15–16,21 | Đổi tập rà hoặc V04 | C §§18–20. DW11–12 |
| V09/WF-09 | ST11,15–18 | Xem claim, site, V07/V10 | C L1054–1126. DW08,11 |
| V10/WF-10 | ST07,09–11,15–16,22 | Quay về đúng nguồn truy | B AP01–09,15. DW20–21 |
| V11/WF-11 | ST15–20 | Mở restriction hoặc breakdown | KPI L415–422, C §§19–20. DW15–18 |
| V12/WF-12 | ST17–21 | V07,V09,V10 hoặc Summary | B AP12,16. DW15–16,21 |
| V13/WF-13 | ST15–16,22 | Chọn lại đúng K/s | C §§21–23. DW19 |
| V14/WF-14 | ST17–19,22–23 | Hủy, quay lại output, kiểm quyền | C L1437,2016. DW22 |

Điều kiện chung cho từng view trong ba bảng trên được đọc cùng §19–22. Khi đang tải, chỉ hiển thị tiến trình hoặc trạng thái của request hiện hữu. Phân biệt chưa có dữ liệu, không có kết quả lọc, thiếu nguồn, lỗi và bị chặn. Khi chỉ có một phần, nêu coverage và phạm vi. Chỉ cho đọc hoặc xuất phần được phép. Chọn đúng view và DW tại §24 để tìm REQ/BR/BDR, sau đó tra ngược UAT ở §29.

### Từ view tới tình huống kiểm và nghĩa vụ dữ liệu

Tra mã UI ở §24 để lấy tập REQ, BR, BDR và FM. Đối với view phục vụ nhiều đầu ra, cột nghiệp vụ cho biết căn cứ của dữ liệu được mở khi có quyền, không cấp quyền truy xuất kết quả trước commit. UI21–26 là điều khiển xuyên suốt. Phiếu gợi ý dưới đây là đường đọc, các liên kết UAT–DW chính thức nằm ở §27 và §29.

| View | UI nghiệp vụ liên quan | Điều khiển | Điều kiện và đầu ra khi rời view | UAT gợi ý |
|---|---|---|---|---|
| V01 | UI20 | UI21 | Thiếu K thì chọn phạm vi. Có K thì xem inventory, mở intake hoặc chọn bản | U01, U13 |
| V02 | UI03, UI08, UI11 | UI22 | Chỉ preview literal. Sai cấu trúc thì xem cảnh báo và chọn lại gói trước xác nhận | U01 |
| V03 | UI03, UI20 | UI22, UI23 | Có ý định giao và payload binding. Tra q nếu chưa rõ receipt, chuyển sang kiểm nguồn khi có căn cứ | U01, U15 |
| V04 | UI02, UI03, UI15 | UI23 | Hiện vị trí có thực hoặc slot thiếu. Mở V10 theo quyền, không tự tạo Unit | U01, U08 |
| V05 | UI20 | UI24 | Xem attempt, giữ bản cũ khi bị gián đoạn. Retry theo guard, chỉ mở kết quả khi commit | U01, U15 |
| V06 | UI01, UI02, UI17 | UI25, UI26 | Một Unit trên s. Bỏ lọc khi rỗng, mở V07 hoặc V14 theo quyền | U02, U03 |
| V07 | UI01, UI02, UI05, UI06, UI09, UI13 | UI25 | Đúng Unit. Để ngoài miền khi không có cặp, mở V10 hoặc trở lại danh sách | U02–06, U12 |
| V08 | UI14, UI18 | UI23, UI25, UI26 | Kiểm population, phân biệt raw hold với Unit. Mở V09 hoặc V10 nếu có căn cứ | U03, U05, U07, U08 |
| V09 | UI07, UI10, UI14 | UI25 | Đúng context rà. Giữ claim tranh chấp, mở Unit hoặc evidence theo 09T | U04–07, U11 |
| V10 | UI03, UI08, UI11, UI15, UI19 | UI23, UI25, UI26 | Ghim projection và selector theo nguồn truy. Thiếu target thì báo giới hạn và quay lại | U03, U07, U08, U14 |
| V11 | UI04, UI12, UI16, UI17 | UI25, UI26 | Đọc permission trước card. Theo measure tới V12, theo tập rà tới V08 hoặc V14 để xác nhận xuất | U09–13 |
| V12 | UI04, UI06, UI08, UI12, UI16, UI18, UI19 | UI25 | Giữ member_kind. Truy member và nguyên nhân theo 12A, quay lại measure cũ nếu còn hợp lệ | U04, U09–12, U14 |
| V13 | UI20 | UI21 | Preview K/s, chỉ thay bản khi xác nhận hợp lệ. Không tái sử dụng detail cũ | U13, U15 |
| V14 | UI20 và hợp đồng R/E/T/B được chọn | UI26 | Kiểm lại selection và permission. Chặn draft, giới hạn đúng phần, hủy để quay lại | U13, U15 |

<a id="s11"></a>

## 11. Wireframe and Interaction Conventions

Đây là low-fidelity wireframe. Kích thước và khoảng cách mang tính tương đối.

| Ký hiệu | Nghĩa |
|---|---|
| `[N]` | Navigation |
| `[K]` | Context và version |
| `[C]` | Coverage |
| `[W]` | Warning hoặc restriction |
| `[F]` | Filter/search/sort |
| `[T]` | Bảng dữ liệu |
| `[D]` | Detail |
| `[A]` | Hành động |
| `[←]` | Quay lại |
| `[✓]` | Đã xác nhận, có nhãn chữ |
| `[!]` | Cần lưu ý |
| `[×]` | Hành động bị chặn |
| `[?]` | Chưa đủ căn cứ |

W là DS-01/SC-00/v1, phạm vi A-12, kỳ tháng 12/2026, T=31/12/2026 23:59:59 +07.

Các scenario khác sử dụng namespace, version và T của chính scenario đó theo PACK L57. Các trạng thái request, attempt hoặc nút tương tác chưa có actual được ghi là minh họa khái niệm.

| View | Wireframe | Mục | Biến thể | Vùng được gắn nhãn |
| --- | --- | --- | --- | --- |
| V01 | [WF-01](#wf01) | 12 | — | 01N, 01H, 01K, 01C, 01W, 01F, 01M, 01B, 01A |
| V02 | [WF-02](#wf02) | 12 | — | 02N, 02H, 02K, 02S, 02I, 02E, 02T, 02W, 02A |
| V03 | [WF-03](#wf03) | 13 | — | 03N, 03H, 03K, 03D, 03W, 03A, 03R, 03L |
| V04 | [WF-04](#wf04) | 13 | — | 04N, 04H, 04K, 04C, 04W, 04F, 04T, 04D, 04A |
| V05 | [WF-05](#wf05) | 13 | — | 05N, 05H, 05K, 05R, 05S, 05W, 05D, 05A |
| V06 | [WF-06](#wf06) | 14 | — | 06N, 06H, 06K, 06C, 06F, 06T, 06D, 06A |
| V07 | [WF-07](#wf07) | 14 | — | 07N, 07A, 07K, 07O, 07I, 07P, 07S, 07M, 07T |
| V08 | [WF-08](#wf08) | 15 | — | 08N, 08H, 08K, 08P, 08F, 08T, 08D, 08R, 08A |
| V09 | [WF-09](#wf09) | 15 | — | 09N, 09A, 09K, 09O, 09R, 09E, 09M, 09Q, 09T |
| V10 | [WF-10](#wf10) | 16 | — | 10N, 10H, 10K, 10F, 10P, 10O, 10A, 10L, 10U, 10B |
| V11 | [WF-11](#wf11) | 17 | WF11A/B/C | 11N, 11H, 11K, 11C, 11W, 11P, 11B, 11S, 11T, 11R, 11A |
| V12 | [WF-12](#wf12) | 17 | WF12A/B/C | 12N, 12H, 12K, 12M, 12F, 12T, 12C, 12W, 12A |
| V13 | [WF-13](#wf13) | 22 | WF13A | 13N, 13H, 13K, 13F, 13T, 13D, 13W, 13A |
| V14 | [WF-14](#wf14) | 21 | WF14A | 14N, 14H, 14K, 14C, 14W, 14S, 14D, 14A |

Mọi vùng có locator theo số view. Ký hiệu 07I/P là hai vùng 07I và 07P. Tên WF11A và WF-11A tương đương. Mã có hậu tố như 11A-K chỉ vùng minh họa của biến thể, không tạo view hoặc state mới.

<a id="s12"></a>

## 12. Source Intake and Preview

<a id="wf01"></a>

### WF-01 — Tổng quan đối soát

**View:** V01 · NV/CV
**Evidence:** PACK L14,277,311–327. C L1238–1267.

```text
┌──────────────────┬────────────────────────────────────────────────────┐
│ [01N] PAYRECON   │ [01H] TỔNG QUAN ĐỐI SOÁT                         │
│                  │                                                    │
│ ▣ Tổng quan      │ [01K] A-12  | 12/2026 | v1 ĐÃ CHỐT   [Đổi bản]   │
│                  │       T 31/12/2026 23:59:59 +07                  │
│ CHUẨN BỊ         ├────────────────────────────────────────────────────┤
│   Tiếp nhận      │ [01C] NGUỒN DỮ LIỆU               [Chi tiết →]   │
│   và xử lý       │       I ✓ Đã nhận    P ✓ Đã nhận     2/2         │
│                  │       Đã gán ứng viên 16/18 lần xuất hiện        │
│ TRA CỨU          ├────────────────────────────────────────────────────┤
│   Kết quả        │ [01W] ! Phí, điều chỉnh, số dư đủ 2/3 cặp        │
│   Ngoại lệ       │       Xem phần chưa đủ căn cứ [Mở →]             │
│   Truy xuất      ├────────────────────────────────────────────────────┤
│   Báo cáo        │ [01F] Mã tham chiếu [____________] [Tra cứu]     │
│                  │                                                    │
│ PHIÊN BẢN        │ [01M] 10 đơn vị      1 ngoại lệ       3 cần rà    │
│   Lịch sử        │       [Xem tất cả]   [Đã xác nhận]   [Mở rà]     │
│   và xuất        │                                                    │
│                  │ [01B] Thành công B   Ngoại lệ      Chưa kết luận │
│                  │          75,00%        12,50%           12,50%    │
│                  │           6/8           1/8              1/8      │
│                  │                                                    │
│                  │ [01A] [Tiếp nhận mới]     [Báo cáo chi tiết →]   │
└──────────────────┴────────────────────────────────────────────────────┘
```

| Vùng | Chú thích và interaction |
|---|---|
| 01N/H | Xác định khu vực đang xem |
| 01K | Chọn context, mở V13 |
| 01C | Receipt và assignment dùng hai mẫu riêng, mở V04 |
| 01W | Hiện hạn chế có ảnh hưởng, mở V12 |
| 01F | Tra chuỗi chính xác, chuyển V06 |
| 01M | Mở V06 hoặc V08 với population tương ứng |
| 01B | Ba tỷ lệ trên cùng Nᵢ, mở V11/V12 |
| 01A | Tách hành động nhập mới và đọc báo cáo |

#### Biến thể chưa có dữ liệu

```text
┌──────────────────────────────────────────────────────────┐
│ TỔNG QUAN                                                │
│                                                          │
│ Chưa có bản đối soát nào được chọn.                      │
│                                                          │
│ 1. Chọn phạm vi và kỳ đối soát.                          │
│ 2. Chuẩn bị dữ liệu nội bộ, dữ liệu đối tác và chứng từ. │
│ 3. Kiểm tra trước khi xác nhận tiếp nhận.                │
│                                                          │
│ [Bắt đầu tiếp nhận]            [Mở bản đã có]            │
└──────────────────────────────────────────────────────────┘
```

Không hiển thị thẻ KPI bằng 0 trong trạng thái này.

<a id="wf02"></a>

### WF-02 — Nhập dữ liệu và xem trước

**View:** V02 · NV
**Evidence:** SS L22–36, PACK L14–27 và hai CSV synthetic.

```text
┌──────────────┬───────────────────────────────────────────────────────┐
│ [02N]        │ [02H] TIẾP NHẬN DỮ LIỆU                             │
│ Tổng quan    │                                                       │
│              │ [02K] Phạm vi [A-12 ▾]   Kỳ [12/2026 ▾]             │
│ ▣ Tiếp nhận  │       Bản nguồn [v1]     Mốc chốt [31/12/2026 ...]   │
│              ├───────────────────────────────────────────────────────┤
│ Kết quả      │ [02S] ① Xem trước → ② Xác nhận → ③ Kiểm tra → ④ Xử lý│
│ Ngoại lệ     ├───────────────────────────────────────────────────────┤
│ Truy xuất    │ [02I] NỘI BỘ I                 ĐỐI TÁC P              │
│ Báo cáo      │       internal_transactions    provider_settlements  │
│              │       .csv                     .csv                  │
│ Lịch sử      │       [Chọn tệp]               [Chọn tệp]             │
│              │       556 byte                 579 byte              │
│              ├───────────────────────────────────────────────────────┤
│              │ [02E] Khai báo và chứng từ                            │
│              │       [Phạm vi] [Lần giao] [Chứng từ] [Hiệu lực]    │
│              │       Chủ nguồn / Bản xuất / Phiên bản / Căn cứ      │
│              ├───────────────────────────────────────────────────────┤
│              │ [02T] XEM TRƯỚC   [Nội bộ I] [Đối tác P]            │
│              │ Vị trí   Mã GD     Mã TC    Tiền raw   Trạng thái    │
│              │ I/2      I-0417    0012     100000     paid           │
│              │ I/3      I-0159    5738     100000     paid           │
│              │ I/10     I-0311    6894     10O000     paid           │
│              │      [Xem đủ 6 trường và chuỗi nguyên văn]           │
│              ├───────────────────────────────────────────────────────┤
│              │ [02W] ! I/10.amount chứa ký tự O. Giữ nguyên dữ liệu.│
│              │       Bản xem trước chưa xác nhận tiếp nhận.         │
│              │ [02A] [Hủy]    [Xem lại khai báo]    [Tiếp tục →]   │
└──────────────┴───────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 02K/S | Chọn context thích hợp và nhận diện bước hiện tại |
| 02I | Phân biệt hai phía, tên file và byte thực có |
| 02E | Declaration, authority, delivery, document và effective time |
| 02T | Preview theo từng phía, truy đủ sáu trường |
| 02W | Hiển thị vấn đề có thể phát hiện ở preview, giữ raw |
| 02A | Tiếp tục sang confirmation, chưa tạo receipt |

Cảnh báo preview là minh họa khả năng trình bày khi kết quả kiểm ban đầu đã có. Kết luận DQ chính thức tiếp tục thuộc component có thẩm quyền.

### Intake hierarchy

Khu vực tiếp nhận gồm bốn bước.

1. Chọn nguồn và khai báo.
2. Xem trước và xác nhận.
3. Kiểm biên nhận, inventory và chất lượng.
4. Yêu cầu đánh giá hoặc theo dõi processing.

Thao tác lập đánh giá lần đầu sử dụng ý định xác nhận riêng qua J04/J06. Việc nhận file thành công không tự tạo một assessment command mới.

### Dữ liệu đầu vào

| Thành phần | Thiết kế |
|---|---|
| Internal | `internal_transactions.csv` |
| Provider | `provider_settlements.csv` |
| Encoding | UTF-8, xử lý BOM theo SS |
| Schema | Sáu header bắt buộc theo tên nguyên văn |
| Thứ tự cột | Cho phép thay đổi theo hợp đồng |
| Cột bổ sung | Giữ raw, chờ mapping trước khi sử dụng |
| Record locator | Nguồn, bản xuất, record logic, field và vị trí vật lý khi cần |
| Declaration | Phía, scope, export identity, version, lần giao |
| Evidence | Document, version, item, issuer, claim, hiệu lực, thời điểm sẵn có |
| Preview | Giữ các chuỗi nguyên văn và giới hạn diễn giải |

Sáu trường nguồn:

```text
transaction_id     reference_id     amount
currency           status           transaction_time
```

Ví dụ UX cần bảo toàn từ CSV synthetic:

##### Ví dụ bảo toàn literal nguồn

Dấu `⟦` và `⟧` được đặt ngoài giá trị để người đọc nhận diện chính xác biên chuỗi. Ký hiệu `␠` hỗ trợ quan sát một khoảng trắng U+0020.

Các ký hiệu này không thuộc raw, không tham gia Matching và không được sao chép vào giá trị nguyên văn.

| Locator hoặc ví dụ | Raw có giới hạn trực quan | Chế độ quan sát | Giá trị sử dụng theo contract |
|---|---|---|---|
| I/2, P/5 reference_id | ⟦0012⟧ | 0012 | Giữ đủ bốn ký tự, gồm hai số 0 đầu |
| I/7.reference_id | ⟦ 6204 ⟧ | ␠6204␠ | Giữ đủ sáu ký tự, gồm hai khoảng trắng |
| P/2.reference_id | ⟦ 6204 ⟧ | ␠6204␠ | Giữ đủ sáu ký tự, gồm hai khoảng trắng |
| I/10.amount | ⟦10O000⟧ | 10O000 · Có chữ O | Giữ literal, trạng thái tiền không hợp lệ |
| Source status | ⟦paid⟧ | paid | Giữ raw và xem nghĩa chuẩn hóa riêng |
| Ô rỗng | ⟦⟧ | Thiếu giá trị | Missing theo source contract |
| Chuỗi NULL | ⟦NULL⟧ | Chuỗi NULL | Giữ bốn ký tự, đánh giá theo field |
| Số 0 | ⟦0⟧ | 0 | Giữ literal, xét tư cách giá trị theo field |

Đối với I/7.reference_id và P/2.reference_id:

```text
Raw có giới hạn trực quan     ⟦ 6204 ⟧
Quan sát khoảng trắng          ␠6204␠
Chiều dài                     6 ký tự
UTF-8 hex                     20 36 32 30 34 20
```

**Giá trị dùng để đối sánh:** Chuỗi nguyên văn sau giải mã CSV, giữ đúng số 0 đầu, khoảng trắng, hoa/thường và mọi ký tự thuộc giá trị.

**Giá trị khi sao chép nguyên văn:** Sáu ký tự có UTF-8 hex `20 36 32 30 34 20`. Không bao gồm dấu giới hạn trực quan hoặc ký hiệu quan sát khoảng trắng.

**Giá trị hiển thị hỗ trợ:** Có thể bật chế độ xem khoảng trắng tại Preview và Trace. Chế độ này chỉ thay đổi cách trình bày, không thay đổi raw, identity, assignment hoặc matching semantics.

##### Điều kiện đối sánh

```text
⟦ 6204 ⟧  và  ⟦6204⟧   → Hai literal khác nhau
⟦0012⟧    và  ⟦12⟧     → Hai literal khác nhau
```

Việc bằng nhau nguyên văn chỉ là một điều kiện của Matching. Vẫn phải kiểm H, identity, candidate membership, scope và các điều kiện DEC-002/006 tương ứng.

### Minh họa áp dụng tại WF-02 và WF-10

Khu vực xem nguyên văn hiện có được diễn giải theo D2-RV08.

```text
┌──────────────────────────────────────────────────────────┐
│ CHI TIẾT TRƯỜNG NGUỒN                                    │
│                                                          │
│ Nguồn              Nội bộ I                              │
│ Vị trí             I/7.reference_id                       │
│ Chuỗi gốc          ⟦ 6204 ⟧                              │
│ Xem khoảng trắng   ␠6204␠                                │
│ Chiều dài          6 ký tự                               │
│ UTF-8              20 36 32 30 34 20                    │
│                                                          │
│ [Sao chép nguyên văn] [Ẩn ký hiệu khoảng trắng]         │
└──────────────────────────────────────────────────────────┘
```

Đây là mô tả hành vi đề xuất của vùng thông tin hiện hữu. Chưa kiểm chứng clipboard thực tế.

### User Action → Interface → Owner Matrix

| Action | Interface và owner | Precondition | Response và next state | Restriction và recovery |
|---|---|---|---|---|
| Chọn scope/C/T/version | J04/J05 → J06 → C4 | Xác định intent | Context phù hợp hoặc ST02 | Không đoán version, chọn lại khi thiếu |
| Chọn I/P | J04, C6, tham chiếu J01/J02 | Biết phía nguồn | Danh tính phía và phần dự kiến giao | Chưa rõ phía thì chưa xác nhận giao |
| Gắn CSV nguyên gốc | J04 → J16, C6/C1 | Có artifact thực | Preview hoặc tình trạng phần nhận | Không sửa literal hoặc tự tạo dữ liệu |
| Khai báo export/delivery | J01/J02/J16, C1 | Có thông tin và proof thực tế | Nhận diện bản xuất và lần giao | Thiếu proof dẫn RL10 |
| Gắn evidence | J03/J16/J07, C1/C4 | Có document hoặc declaration | Custody từng phần | Xác nhận tiếp nhận không xác nhận mọi claim |
| Preview | J04, C6 | Gói đang chuẩn bị | ST03 | Chưa gửi và chưa có receipt chỉ từ preview |
| Confirm intake | J04/J16/J07, C6/C1/C4 | Ý định và payload rõ | RL01, request binding | Chống gửi lặp, conflict thì giữ bản gốc |
| Giữ byte và kiểm delivery | J07, C1/C4 | Có request và phần nhận | RL02–04 | Chưa báo successful receipt |
| Tạo receipt kỹ thuật | J07, C4 | Delivery đủ identity | RL05 | Cần hoàn thành inventory/TX1 |
| Đối inventory và locator | J07, C1/C4 | Byte, r và revision hợp lệ | RL06 | Thiếu interval hoặc locator phải xử lý trước completion |
| Xác nhận receipt | J13/J14, C4/C6 | TX1 completed | RL07–08, ST05 hoặc ST09 | Giữ lỗi và trạng thái contract |
| Kiểm DQ và raw hold | J08/09/13, C2/C3/C4 | Có dữ kiện tương ứng | ST07–11 | Chỉ dừng diễn giải phần phụ thuộc khi có thể cô lập |
| Yêu cầu lập đánh giá | J04/J06, C6/C4 | Ý định được xác nhận, K và input phù hợp | TX2, run/attempt, ST12 | Manifest sai thì dừng, không hiển thị assessment |
| Theo dõi kết quả | J06/J13, C4/C6 | Request hoặc run thực | Trạng thái hoặc ST15 | Không đọc draft như kết quả |
| Retry | J06, C4 | Đúng binding và writer an toàn | Attempt mới khi phù hợp | Chưa chắc đã commit thì tra lại trước |
| Lost response | J06/J13, C4 | Có identity có thể tra | Cùng receipt hoặc snapshot đã chốt | Không tạo giao mới |
| Payload conflict | J07/J06, C4 | q cũ nhưng payload/proof khác | F9, ST06/14 | Giữ original binding, ý định mới cần q mới |
| Refresh/rerun | J06/J13, C4/C6 | Context hoặc request đang có | Đọc durable state | Không tự ghi |
| Historical read | J05/J06/J13, C4/C6 | Có K/s lịch sử | ST16 | Sai version chuyển ST22 |
| Reassessment | J04/J06/J08, C6/C4 | Ý định mới được xác nhận | q/g/t/s và version mới theo contract | Giữ predecessor và bản cũ |
| Export | J13–15, C4/C5/C6 | Có permission của committed view | ST23 | Từ chối sai bản hoặc vượt giới hạn |

<a id="s13"></a>

## 13. Receipt, Data Quality and Recovery

<a id="wf03"></a>

### WF-03 — Xác nhận tiếp nhận và receipt

**View:** V03 · NV
**Evidence:** A J04/J16, C L405–455,1551–1567.

```text
┌──────────────┬──────────────────────────────────────────────────────┐
│ [03N]        │ [03H] XÁC NHẬN TIẾP NHẬN                            │
│ ▣ Tiếp nhận  │ [03K] A-12 / 12-2026 / Gói đang kiểm tra          │
│              ├──────────────────────────────────────────────────────┤
│              │ [03D] THÔNG TIN GÓI                                 │
│              │       Nguồn I   internal_transactions.csv             │
│              │       Nguồn P   provider_settlements.csv              │
│              │       Khai báo, lần giao, chứng từ [Xem đầy đủ]      │
│              │       Phiên bản và mã kiểm tra      [Chi tiết]       │
│              │                                                      │
│              │ [03W] Xác nhận sẽ gửi đúng gói đã xem trước.         │
│              │       Dữ liệu có lỗi vẫn cần được bảo toàn.          │
│              │                                                      │
│              │ [03A] [← Sửa lựa chọn]       [Xác nhận tiếp nhận]   │
├──────────────┼──────────────────────────────────────────────────────┤
│              │ [03R] THEO DÕI SAU KHI XÁC NHẬN                     │
│              │                                                      │
│              │       Yêu cầu           <q thực tế>                   │
│              │       Đã giữ dữ liệu    <trạng thái C4>              │
│              │       Lần giao          <đã xác minh/chờ>             │
│              │       Biên nhận         <r khi đủ điều kiện>          │
│              │       Kiểm kê vị trí    <đã đủ/chưa hoàn tất>        │
│              │                                                      │
│              │ [03L] [Tra lại yêu cầu]         [Kiểm tra nguồn →]  │
└──────────────┴──────────────────────────────────────────────────────┘
```

Phần sau xác nhận là conceptual illustration. Chưa có request hoặc receipt actual.

| Vùng | Hành vi |
|---|---|
| 03D | Đối chiếu payload và identity trước submit |
| 03W | Giải thích phạm vi xác nhận |
| 03A | Chỉ gửi khi người dùng xác nhận rõ ý định |
| 03R | Đọc trạng thái RL01–10 từ contract |
| 03L | Lookup cùng request khi mất phản hồi |

Sau submit, vùng 03A chuyển sang trạng thái đã gửi hoặc cần xác minh. Không để nút xác nhận cũ tiếp tục tạo yêu cầu độc lập do rerun.

### Receipt lifecycle RL01–10

| RL | Trạng thái contract | UI hợp lệ | Negative assertion |
|---|---|---|---|
| 01 | Request confirmed | V03 đã ghi nhận ý định | Chưa kết luận nhận byte |
| 02 | Byte preserved | Đã giữ phần nhận được | Chưa xác nhận delivery |
| 03 | Delivery verification | Đang xác minh lần giao | Digest không thay proof |
| 04 | Delivery identified | Đã xác định delivery | Chưa tự cấp receipt thành công |
| 05 | Technical receipt established | Đang hoàn tất tiếp nhận | Không nhầm với TX1 hoàn tất |
| 06 | Inventory/locator formation | Đang lập kiểm kê | Không dùng locator dở |
| 07 | TX1 completed | Có thể trả receipt đã xác minh | Phải đủ predicates |
| 08 | Acknowledged | V03R xác nhận đúng receipt | Không tạo assessment tự động |
| 09 | Recovery required | V05R, tra lại trạng thái | Không ghi lại tùy tiện |
| 10 | Pending evidence | V04W/V05 | Không tạo d/r giả |

Căn cứ C L405–414 và L447–455.

### TX1 predicates

Đã kiểm 14 điều kiện tại C L420–433.

| Số | Điều kiện | Evidence phải giữ |
|---:|---|---|
| 01 | Request binding | 05,06,39 |
| 02 | Delivery identity | 04 và proof |
| 03 | Declaration | 03 và version |
| 04 | Scope liên quan | Quan hệ context |
| 05 | Original artifact | 01.bytes |
| 06 | Digest và length | Byte nhất quán |
| 07 | Receipt linkage | 07.d,07.a |
| 08 | Revision | Parser, contract, locator |
| 09 | Ownership | Đúng r,j,parent |
| 10 | Inventory completeness | Giải trình đủ tập nhận |
| 11 | Locator | Record, field, interval, vùng lỗi |
| 12 | Contract disposition | Trạng thái hợp lệ hoặc có lỗi |
| 13 | Idempotency | Không nhân delivery/receipt |
| 14 | Writer và durable visibility | Commit hoặc durable inspection |

Kết luận thiết kế:

Receipt có thể được xác nhận cho file có lỗi cấu trúc khi custody và điều kiện TX1 tương ứng đã hoàn tất, kèm lỗi và giới hạn rõ ràng.

Receipt không chứng minh assessment thành công.

<a id="wf04"></a>

### WF-04 — Kiểm tra Data Quality

**View:** V04 · NV/CV
**Evidence:** SC-19a/v1, PACK L399–407, C L593–608,741.

```text
┌──────────────┬──────────────────────────────────────────────────────┐
│ [04N]        │ [04H] KIỂM TRA NGUỒN                                │
│ ▣ Tiếp nhận  │ [04K] A-12/SC-19a | 12/2026 | v1 | T 31/12 +07    │
│              ├──────────────────────────────────────────────────────┤
│              │ [04C] BIÊN NHẬN          ĐÃ GÁN          CHỜ RÀ       │
│              │        2/2 nguồn         1/2 lần         1 lần        │
│              ├──────────────────────────────────────────────────────┤
│              │ [04W] ! Phân bổ lô nội bộ chưa được xác minh.       │
│              │       Hoãn công bố toàn kỳ đối với phần phụ thuộc.  │
│              ├──────────────────────────────────────────────────────┤
│              │ [04F] Phía [Tất cả ▾]  Trạng thái [Chưa gán ▾]      │
│              │       Vị trí [___________]       [Áp dụng]           │
│              ├──────────────────────────────────────────────────────┤
│              │ [04T] Vị trí  Danh tính gốc     Quy thuộc    Chủ rà  │
│              │       I/2     Đã xác minh       Chờ phân bổ   Chủ I  │
│              ├──────────────────────────────────────────────────────┤
│              │ [04D] I/2  ·  G-I-0417                              │
│              │       Bằng chứng: Biên nhận và phiếu giữ chờ         │
│              │       Ứng viên: Chưa gán                             │
│              │       Đơn vị đối soát: Chưa hình thành              │
│              │       Cần bổ sung: Xác nhận phân bổ/phân loại lô   │
│              │       Ảnh hưởng: Độ đủ nghiệp vụ kỳ                  │
│              │                                                      │
│              │ [04A] [Xem raw] [Xem phiếu] [Xem phần đã rà →]       │
└──────────────┴──────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 04C | Tách receipt, assignment và số vị trí đang chờ |
| 04W | Quan hệ giữa vấn đề nguồn và publication |
| 04F/T | DQ check, phía, locator, owner và disposition |
| 04D | Hiển thị gốc dù Candidate chưa được gán |
| 04A | V10 hoặc output được phép |

Dòng `I/2` không có Outcome hoặc Reason cấp Unit.

#### Biến thể lỗi cấu trúc

```text
[!] SC-18c/v1 · Nội bộ · I/2
    Dòng có 5 trường, hợp đồng yêu cầu 6 trường.
    Vùng byte [68,118) · Giữ nguyên dữ liệu nhận được.
    Chưa diễn giải phần bị ảnh hưởng.
    [Xem chuỗi gốc] [Xem hợp đồng nguồn]
```

Căn cứ PACK L230,383,415.

### Phân biệt tình trạng nguồn

| Tình trạng | Receipt | Thông điệp | Hành vi |
|---|---|---|---|
| Vắng file | Không | Chưa nhận nguồn P | Giữ slot thiếu, hạn chế toàn kỳ |
| File 0 byte | Có thể nếu đủ TX1 | Đã nhận file 0 byte | Kiểm contract, chưa xác nhận kỳ rỗng |
| Header-only | Có thể nếu đủ TX1 | Có header, không có record dữ liệu | Kiểm bằng chứng về độ đủ |
| Header trùng/thiếu | Có thể kèm lỗi | Cấu trúc header chưa hợp lệ | Dừng diễn giải phần ảnh hưởng |
| Record sai số ô | Có thể kèm lỗi | Sai số trường tại vị trí cụ thể | Giữ từng vị trí, không đệm dữ liệu |
| Quote hỏng | Có thể kèm lỗi | Có vùng chưa xác định biên | Giữ byte interval, không đoán số record |
| Raw hold | Theo receipt thực | Đã nhận, chưa đủ căn cứ gán | Giữ owner và điều kiện xét lại |
| Kỳ rỗng xác nhận | Theo bằng chứng nguồn | Đã xác nhận kỳ không có giao dịch | Count 0, tỷ lệ có mẫu 0 chưa xác định |
| Evidence-only | Xác nhận phần thực nhận | Đã tiếp nhận chứng từ | Không tạo CSV projection giả |

### Data Quality information

V04 cho phép duyệt 11 nhóm DQ và 16 subcheck.

| Nhóm | Trình bày chính |
|---|---|
| DQ-01.1/01.2 | Độ đủ nguồn và chứng từ |
| DQ-02.1/02.2 | Cấu trúc file và giá trị |
| DQ-03.1 | Chứng từ mâu thuẫn |
| DQ-04.1/04.2 | Identity, duplicate và tính duy nhất của khoản |
| DQ-05.1 | Hệ mã và Candidate membership |
| DQ-06.1 | Điều kiện sử dụng số tiền, trạng thái hoặc mốc |
| DQ-07.1 | Authority, hiệu lực và purpose |
| DQ-08.1 | Zone, precision và Timing |
| DQ-09.1 | Scope và population của kỳ |
| DQ-10.1/10.2 | Version và phạm vi chồng lấn |
| DQ-11.1/11.2 | Lineage, locator, primary và site |

Không yêu cầu người dùng phải đọc mã DQ trước khi hiểu vấn đề.

Ví dụ:

> **Không thể xác định số tiền tại I/10.**
> Giá trị nhận được là `10O000`. Chủ nguồn I cần xác minh. Phần tổng tiền phụ thuộc chưa đủ căn cứ.
> `[Xem dữ liệu gốc]` `[Xem chi tiết DQ]`

### DQ — 11 nhóm, 16 subcheck

| DQ | Đối chứng đạt | Đối chứng lỗi | UI response | Result |
|---|---|---|---|---|
| 01.1 | W đủ I/P | SC-15b | Source coverage và L3 | PASS |
| 01.2 | F1/F2 | U1 | Mở Fee/J/r | PASS |
| 02.1 | CSV W | SC-18a–e | Giữ raw và locator lỗi | PASS |
| 02.2 | Amount S1 | I/10 `10O000` | A_VALUE và raw | PASS |
| 03.1 | SC-08a | SC-08b/c | So sánh claim | PASS |
| 04.1 | SC-03a | SC-03b | Bảo toàn các occurrence | PASS |
| 04.2 | Hai item W | Nhân IT-027 theo claim | Chặn tổng sai | PASS |
| 05.1 | S1 đủ H | SC-02a–d | Không ép cặp | PASS |
| 06.1 | Gross/gross W | SC-07a/c | Phân biệt thiếu và ngoài | PASS |
| 07.1 | Claim đúng T | SC-12a, issuer thiếu | Giữ mở usage ảnh hưởng | PASS |
| 08.1 | SC-10a | SC-11a–d | Không tính Δt thiếu căn cứ | PASS |
| 09.1 | W | SC-15b,19a | Hạn chế toàn kỳ | PASS |
| 10.1 | SC-05 đọc lại v1 | Trộn membership v2 | Chặn version sai | PASS |
| 10.2 | SC-16a | SC-16b/c | Giữ báo cáo riêng | PASS |
| 11.1 | Ledger W | SC-19b/c | Phát hiện thiếu/giao/lặp | PASS |
| 11.2 | X1 | SC-14b mutation | Chặn lỗi primary/site | PASS |

Căn cứ C L593–608, DQ và PACK tương ứng.

### CSV lỗi và vùng byte

| Scenario | Observed frozen specification | Presentation |
|---|---|---|
| SC-18a | Thiếu currency, header `[0,59)` | Chỉ vị trí header và dừng diễn giải phụ thuộc |
| SC-18b | Amount lặp, header `[0,66)` | Báo lặp và thiếu cột |
| SC-18c | I/2 `[68,118)`, 5 ô | Giữ record và locator |
| SC-18d | I/2 `[68,124)`, 7 ô | Giữ record và locator |
| SC-18e | `[68,123)`, quote chưa đóng | Giữ opaque region, count chưa biết |
| 0 byte | Đối chứng Class C | Artifact length 0, không suy kỳ trống |

Căn cứ PACK L381–385, L409–418 và C L459–463.

Các byte interval của variant được đối chiếu từ PACK. Không tạo lại file variant hoặc parser runtime.

<a id="wf05"></a>

### WF-05 — Processing, failure và recovery

**View:** V05 · NV
**Evidence:** C §§21–23. Minh họa Class C.

```text
┌──────────────┬──────────────────────────────────────────────────────┐
│ [05N]        │ [05H] XỬ LÝ VÀ PHỤC HỒI                             │
│ ▣ Tiếp nhận  │ [05K] Phạm vi / Kỳ / Phiên bản yêu cầu              │
│              ├──────────────────────────────────────────────────────┤
│              │ [05R] Yêu cầu <q>      Lần chạy <g>                 │
│              │       Lần thử <t>     Bản xử lý <s>                 │
│              │                                                      │
│              │ [05S] ✓ Đã xác định bộ đầu vào                      │
│              │       ✓ Đã kiểm kê nguồn                             │
│              │       ! Gián đoạn trước khi chốt kết quả            │
│              │       ○ Chưa công bố                                 │
│              ├──────────────────────────────────────────────────────┤
│              │ [05W] CẦN XÁC MINH TRẠNG THÁI GHI                   │
│              │       Chưa đủ bằng chứng an toàn để thử lại.         │
│              │       Bản đã chốt trước vẫn có thể đọc.              │
│              ├──────────────────────────────────────────────────────┤
│              │ [05D] Điểm dừng / Mã lỗi / Thành phần / Thời điểm   │
│              │       [Chi tiết kỹ thuật]                            │
│              │                                                      │
│              │ [05A] [Tra trạng thái] [× Thử lại] [Mở bản trước]   │
│              │                                                      │
│              │       Khi đủ điều kiện → [Xác nhận thử lại]         │
└──────────────┴──────────────────────────────────────────────────────┘
```

| Vùng | Hành vi |
|---|---|
| 05R | Identity thực có, không yêu cầu run đối với intake-only |
| 05S | Trạng thái từ dữ liệu bền vững, không tạo tỷ lệ tiến độ giả |
| 05W | Phân biệt failed với commit chưa phân xử |
| 05D | Chi tiết hỗ trợ recovery, giữ request cũ |
| 05A | Chỉ cho retry khi C4 xác nhận an toàn |

#### Biến thể thành công

```text
[✓] Đã chốt bản đánh giá.
    [!] Còn chỉ tiêu bị hạn chế công bố.
    [Xem kết quả] [Xem giới hạn] [Mở báo cáo]
```

Committed không đồng nghĩa với đủ điều kiện công bố toàn kỳ.

### Identity ID-1–7

| ID | Đối chứng | Expected response | Result |
|---|---|---|---|
| ID-1 | Double submit | Trả cùng request/receipt/run | PASS |
| ID-2 | Refresh hoặc mất session | Lookup, không tạo intent | PASS |
| ID-3 | Mất response sau commit | Trả cùng committed result | PASS |
| ID-4 | Attempt lỗi trước chốt | Giữ q,m,g, tạo t/s mới khi an toàn | PASS |
| ID-5 | Hai delivery thật cùng digest | Hai d/r riêng | PASS |
| ID-6 | Reassessment | q,g,t,s/version mới theo contract | PASS |
| ID-7 | Lỗi giữa assessment và publication | Không phát hành generation thiếu | PASS |

### IR01–14

| IR | Kiểm cơ chế phục hồi | Response được phép |
|---|---|---|
| 01 | Trước lưu byte | Tra q/event, chưa xác nhận custody |
| 02 | Có byte, thiếu delivery proof | Giữ dữ liệu, chờ bằng chứng |
| 03 | Có delivery, receipt chưa đủ | Tra 04/U07 |
| 04 | Technical receipt chưa đủ projection | Xác định phần durable |
| 05 | Locator đang hình thành | Đối revision, parent, interval |
| 06 | TX1 commit chưa rõ | Lookup read-only |
| 07 | TX1 đã commit, mất phản hồi | Trả cùng receipt |
| 08 | Submit lại cùng q | Đối binding và từng part |
| 09 | q khác, cùng delivery có proof | Resolve identity cũ phù hợp |
| 10 | Hai delivery cùng digest | Giữ hai identity |
| 11 | q cũ, payload khác | Conflict |
| 12 | Writer cũ chưa dừng | Chưa mở writer mới |
| 13 | Streamlit rerun/session loss | Lookup J06/J13 |
| 14 | Intake chưa có assessment | Không yêu cầu g,t,s giả |

14/14 nhánh đã đối C L1551–1567.

### RC01–21

| RC | Failure scenario | Design response |
|---|---|---|
| 01 | Payload conflict | Từ chối ghi đè |
| 02 | Manifest conflict | Giữ run cũ |
| 03 | Thiếu delivery identity | Pending evidence |
| 04 | Digest/length mismatch | Discrepancy |
| 05 | Manifest thiếu member | Chặn TX2 |
| 06 | Claim thiếu authority | Rút kết luận phụ thuộc |
| 07 | Writer cũ hoạt động | Không retry |
| 08 | Hai writer | Một authority chung |
| 09 | Lỗi sau J10 | Giữ draft, bản chốt cũ |
| 10 | Lỗi giữa J11–12 | Không chốt một phần |
| 11 | Lỗi trước commit | Durable inspection |
| 12 | Lỗi sau commit | Read-back cùng s |
| 13 | UI mất phản hồi | Lookup đúng loại |
| 14 | Generation thiếu | Chặn TX3/TX4 |
| 15 | Predecessor sai | Không liên kết lịch sử |
| 16 | Predecessor cycle | Từ chối chuỗi sai |
| 17 | K conflict | Không ghi đè version |
| 18 | Mixed-version read | Resolve lại một s |
| 19 | Mixed-version export | Chặn xuất sai bản |
| 20 | Evidence đến sau T | Giữ lịch sử, đánh giá mới khi được phép |
| 21 | Retry khi có publication restriction | Giữ restriction của bản đã chốt |

21/21 cơ chế đã đối C L1573–1593.

### CF-004D-01 — JR-02/U08, SC-19a/v1

#### Wireframe chuyên biệt

```text
┌──────────────────────────────────────────────────────────────────────┐
│ NGOẠI LỆ VÀ NGUỒN CẦN RÀ                SC-19a/v1 · 12/2026        │
├──────────────────────────────────────────────────────────────────────┤
│ NHẬN FILE             ĐÃ GÁN               ĐƠN VỊ ĐANG ĐÁNH GIÁ     │
│     2/2                 1/2                         1                │
├──────────────────────────────────────────────────────────────────────┤
│ [!] Chưa đủ căn cứ về phân bổ lô I. Hoãn số toàn kỳ phụ thuộc.    │
├──────────────────────────────────────────────────────────────────────┤
│ NGOẠI LỆ XÁC NHẬN (0)       ĐƠN VỊ CẦN RÀ (1)                     │
│                                                                      │
│ UP    Đơn lẻ phía P    CHƯA KẾT LUẬN    M_NO_I       [Mở chi tiết] │
│                                                                      │
│ Phạm vi tìm: Tập được ký phân bổ và đã rà tại T.                    │
├──────────────────────────────────────────────────────────────────────┤
│ PHẦN NGUỒN GIỮ CHỜ                                                   │
│ I/2 · G-I-0417 · Đã xác minh gốc · Chưa gán ứng viên               │
│ Chủ I cần xác minh phân bổ hoặc phân loại lô.                        │
│ [Xem phiếu giữ chờ]                                                  │
├──────────────────────────────────────────────────────────────────────┤
│ B trên phần đã rà: 0/1 = 0,00%                                      │
│ B toàn kỳ: Hoãn công bố                                              │
└──────────────────────────────────────────────────────────────────────┘
```

#### Nghĩa vụ được bảo toàn

| Assertion | Cách thể hiện |
|---|---|
| Receipt 2/2 | Hai nguồn đã nhận |
| Assignment 1/2 | Chỉ P/2 được gán |
| I/2 có Original | G-I-0417 |
| I/2 chưa gán | Nhánh raw hold |
| Owner | Chủ I, BA rà lại khi có căn cứ |
| Candidate của I/2 | Không |
| Unit của I/2 | Không |
| Outcome/Reason của I/2 | Không |
| P/2 | CP2 → UP |
| Unit duy nhất | UP thuộc phạm vi I |
| Outcome | INCONCLUSIVE, DT-D-04 |
| Primary | M_NO_I giới hạn trong tập đã ký phân bổ |
| Additional | Không |
| Confirmed | ∅ |
| Review | {UP} |
| P gross đủ căn cứ | 100.000 VND |
| Literal I/2 | Giữ riêng, chưa vào tổng I nghiệp vụ |
| B phần đã rà | 0/1 |
| B toàn kỳ | Hoãn công bố phần phụ thuộc |

#### Hành trình của NV

V01 → V08 → UP → V09 → V10 → phiếu I.rc và raw I/2 → quay về V08.

NV cần hiểu rằng có đủ hai file nhưng tư cách quy thuộc một record còn mở. `M_NO_I` của UP không cho phép kết luận giao dịch thực sự vắng trong toàn bộ hệ thống nội bộ.

Căn cứ PACK L399–407, B L709 và C L741,2122.

CF-004D-01 · SC-19a/v1 · PACK L403–407 và C L741. Raw có lineage 2/2 vị trí, receipt 2/2 file, assignment 1/2 occurrence. Chỉ I/2 HELD. B = 0/1 trên phần đã rà. PARTIAL đối với phần phụ thuộc phân bổ, giữ chặn công bố toàn kỳ tương ứng. Không kết luận toàn nguồn thiếu giao dịch.

<a id="s14"></a>

## 14. Reconciliation Results Design

<a id="wf06"></a>

### WF-06 — Danh sách Reconciliation Results

**View:** V06 · NV/CV
**Evidence:** PACK L245–273, C L1238–1249.

```text
┌─────────────┬──────────────────────────────────────────────────────────┐
│ [06N]       │ [06H] KẾT QUẢ ĐỐI SOÁT                                  │
│ ▣ Kết quả   │ [06K] A-12 | 12/2026 | v1 ĐÃ CHỐT | T 31/12 +07       │
│ Ngoại lệ    │ [06C] Nguồn 2/2 · 10 đơn vị · Trong 8 · Chưa rõ 1 · Ngoài 1│
│ Truy xuất   ├──────────────────────────────────────────────────────────┤
│ Báo cáo     │ [06F] Mã tham chiếu [________]   Kết luận [Tất cả ▾]    │
│             │       Loại [Tất cả ▾]  Phạm vi [Tất cả ▾]  [Áp dụng]    │
│             ├──────────────────────────────────────────────────────────┤
│             │ [06T] Đơn vị   Mã TC    Loại       Kết luận       Mở    │
│             │       S1       0012     Cặp        Khớp trực tiếp   [>]  │
│             │       F1       5738     Cặp        Đã giải thích   [>]  │
│             │       X1       0264     Cặp        Ngoại lệ        [>]  │
│             │       U1       0397     Cặp        Chưa kết luận   [>]  │
│             │       Q1       6894     Phạm vi    Chưa kết luận   [>]  │
│             │       O1       6931     Phạm vi    Ngoài phạm vi   [>]  │
│             │       ...                                                │
│             ├──────────────────────────────────────────────────────────┤
│             │ [06D] X1 · Chênh trực tiếp +5 VND · Thời gian +172801 s │
│             │       [Xem sáu chiều]      [Xem lý do]     [Căn cứ]      │
│             ├──────────────────────────────────────────────────────────┤
│             │ [06A] [Bỏ lọc]     [Trang trước] [Trang sau] [Xuất →]   │
└─────────────┴──────────────────────────────────────────────────────────┘
```

Bảng minh họa trích sáu trong mười Unit của W. Mã tham chiếu ở Q1/O1 là dữ kiện đọc từ raw được dẫn chiếu.

| Vùng | Chú thích |
|---|---|
| 06C | Population chính thức luôn giữ nguyên khi lọc |
| 06F | Tìm chuỗi chính xác, chọn outcome, classification và scope |
| 06T | Một dòng tương ứng một Unit |
| 06D | Tóm tắt dòng được chọn, hạn chế hiển thị chỉ tiêu ngoài miền |
| 06A | Điều hướng trang và xuất theo permission |

Với Unit có nhiều reference, hiển thị tập mã hoặc số lượng kèm đường mở toàn bộ. Không chọn một mã làm đại diện nếu chưa có căn cứ.

**M002 và M018.** 06T là điểm chọn Unit, 07O mới trình scope_state. Từ 06D mở 07O đọc outcome và basis, sau đó 07T → 10U kiểm target_attr và input_attr trong s. Không gán basis cho cột kết luận trên danh sách.

<a id="wf07"></a>

### WF-07 — Chi tiết Unit và assessment

**View:** V07 · NV/CV
**Evidence:** PACK L266,302,324–325. C L1244.

```text
┌─────────────┬──────────────────────────────────────────────────────────┐
│ [07N]       │ [07A] ← Kết quả đối soát / F1                            │
│ ▣ Kết quả   │ [07K] A-12 | 12/2026 | v1 | T 31/12/2026 +07           │
│             ├──────────────────────────────────────────────────────────┤
│             │ [07O] F1 · 5738               [ĐÃ GIẢI THÍCH]            │
│             │       Cặp 1:1 · Trong phạm vi · DT-D-05                  │
│             │       Căn cứ: Cầu nối gross/net đầy đủ chứng từ          │
│             ├───────────────────────────┬──────────────────────────────┤
│             │ [07I] NỘI BỘ I            │ [07P] ĐỐI TÁC P              │
│             │       I/3 · CI3           │       P/8 · CP8              │
│             │       I-0159              │       P-0226                 │
│             │       100.000 VND · Gross │        99.000 VND · Net      │
│             │       paid → SUCCESS      │       settled → SUCCESS      │
│             ├───────────────────────────┴──────────────────────────────┤
│             │ [07S] SÁU CHIỀU ĐÁNH GIÁ                                 │
│             │       Ghép giao dịch      Cặp đủ căn cứ          [Mở]    │
│             │       Trùng lặp           Đã rà                  [Mở]    │
│             │       Trạng thái          Tương thích            [Mở]    │
│             │       Số tiền             Gross/Net              [Mở]    │
│             │       Phí, điều chỉnh     Giải thích đầy đủ      [Mở]    │
│             │       Thời gian           0 giây · Trong ngưỡng   [Mở]    │
│             ├──────────────────────────────────────────────────────────┤
│             │ [07M] Gross                       100.000 VND           │
│             │       Phí xác minh                − 1.000 VND [EV-040]   │
│             │       Điều chỉnh có dấu                 0 VND [EV-042]   │
│             │       Net dự kiến                  99.000 VND           │
│             │       Net thực nhận                99.000 VND           │
│             │       Số dư                             0 VND           │
│             │       Mức giải thích          FULLY_EXPLAINED            │
│             ├──────────────────────────────────────────────────────────┤
│             │ [07T] [Thành viên] [Chứng từ] [Nơi sử dụng] [Quay lại]  │
└─────────────┴──────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 07O | Classification, outcome và basis |
| 07I/P | Dữ kiện từng phía, mở đúng occurrence |
| 07S | Sáu assessment, từng chiều có trạng thái và evidence |
| 07M | Cầu nối tiền, hiển thị theo applicability |
| 07T | Drill-down và return |

Dấu trừ tại dòng phí diễn tả phép khấu trừ khi tính Net dự kiến. Giá trị Verified Fee của khoản IT-027 vẫn là 1.000 VND.

#### Biến thể nhóm cạnh tranh

```text
ĐƠN VỊ NHÓM · SC-02b/v1

Trong phạm vi · CHƯA KẾT LUẬN · M_MULTI

Nội bộ I           Đối tác P
  I/2                P/2
                     P/3

Chưa đủ bằng chứng phân bổ đối tác.
So sánh cấp cặp: Không áp dụng.

[Xem từng ứng viên] [Xem căn cứ phân bổ]
```

#### Biến thể Scope Unit

```text
Q1 · ĐỐI TƯỢNG PHẠM VI RIÊNG

Phạm vi: Chưa rõ
Ứng viên: 0
Căn cứ đối tượng: EV-070/tiếp
Vị trí được dẫn: I/10
Dấu hiệu độc lập: A_VALUE

[Xem chứng từ] [Xem vị trí nguồn]
```

Scope Unit được xác lập bằng chứng từ đối tượng riêng. Tập Candidate rỗng vẫn là trạng thái có thể hợp lệ.

**Chú thích chi tiết.** 07S/M ghi rõ quantity, đơn vị, hướng signed Δ và độ lớn abs(Δ) tách riêng, applicability và căn cứ. Tolerance 0 VND khi đủ điều kiện so. Signed adjustment, gross, net và phí có selector riêng. 07T mở 10U để kiểm usage, 10P để đối chiếu mốc nguồn. U03, DW06 và DW24 bắt đầu từ V06. Từ Q1 về 06F bỏ lọc Q, giữ K/s, bỏ detail cũ và mở O1 tại 06T → 07O. Không ép Unit S hoặc O1 qua Exception List.

### Grain và phân tầng

| Cấp | Nội dung |
|---|---|
| Danh sách | Một Unit trong `s` |
| Chi tiết | Membership, classification, scope và outcome |
| Assessment | Sáu dimension với applicability và kết quả |
| Quantity/item | Tiền, Timing, Fee, adjustment, residual |
| Evidence | Raw, claim, usage và selector |

Các đối tượng sau có cách trình bày riêng:

| Loại Unit | Membership |
|---|---|
| Cặp | Đúng một Candidate I và một Candidate P đủ điều kiện |
| Nhóm | Tập cạnh tranh từ hai Candidate trở lên |
| Đơn lẻ | Một Candidate phía quan sát được |
| Đối tượng phạm vi riêng | Có đối tượng và chứng từ, tập Candidate có thể rỗng |

### Sáu chiều đánh giá

| Chiều | Thông tin trọng tâm | Drill-down |
|---|---|---|
| Matching | H, reference, tập Candidate và điều kiện phân bổ | Membership, cạnh cạnh tranh, phía thiếu |
| Duplicate | Identity, integrity, lần xuất, evidence X/L/G | Mọi occurrence và version |
| Source Status | Raw từng phía, nghĩa chuẩn hóa, độ tương thích | MAP-D, S-I/S-P/B tại T |
| Amount | I, P, cơ sở, chiều, tiền tệ, Δ và độ lớn | M và raw amount |
| Fee/Adjustment | Gross, Fee, J, Expected Net, Actual Net, r | Economic item, claim, J0 |
| Timing | Hai mốc, ý nghĩa, offset, precision và Δt | Raw timestamp, căn cứ phép so |

Căn cứ C L752–771.

### Outcome hierarchy

| Outcome | Nhãn tiếng Việt | Cách giải thích |
|---|---|---|
| RECONCILED | Khớp trực tiếp | Đủ điều kiện DT-D-06 |
| EXPLAINED | Đã giải thích | Đủ điều kiện DT-D-05 |
| EXCEPTION | Ngoại lệ xác nhận | Có căn cứ độc lập DT-D-03 |
| INCONCLUSIVE | Chưa kết luận | Giữ rõ scope, model gap hoặc thiếu căn cứ |
| OUT_OF_SCOPE | Ngoài phạm vi | Có chứng từ xác nhận ngoài phạm vi |

Giữ thứ tự đánh giá của sáu DT với bảy bước:

```text
DT02 → DT01(scope) → DT03 → DT01(fallback)
     → DT04 → DT05 → DT06
```

Dòng đã áp dụng và căn cứ được C3 cung cấp cho view.

### Exact Amount

Trình rõ công thức khi đủ điều kiện so:


```math
\Delta = I-P
```



```math
d = \operatorname{abs}(\Delta)
```


| Trường hợp | Cách đọc |
|---|---|
| Δ = 0 VND | Khớp về chiều Amount |
| Δ = +1 VND | Nội bộ cao hơn 1 VND |
| Δ = −1 VND | Nội bộ thấp hơn 1 VND |
| Khác cơ sở gross/net hợp lệ | Chuyển phần cầu nối |
| Thiếu căn cứ so | Chưa xác định |
| Không có cặp | Không áp dụng phép so cấp cặp |

Hai dòng ±1 là minh họa biên nghiệp vụ theo DEC-003, không phải actual mới.

### Fee, Adjustment và Residual


```math
ExpectedNet=Gross-VerifiedFee+SignedAdjustment
```



```math
r=ExpectedNet-ActualNet
```


Giữ riêng bốn classification:

- `FULLY_EXPLAINED`.
- `PARTIALLY_EXPLAINED`.
- `UNEXPLAINED`.
- `INSUFFICIENT_EVIDENCE`.

`FULLY_EXPLAINED` là classification của chiều cầu nối. Outcome `EXPLAINED` còn yêu cầu đáp ứng các điều kiện DT-D-05.

Không kết luận đã giải thích chỉ vì phép tính giả thiết cho residual bằng 0.

### Timing

Hiển thị đồng thời thời gian từng phía và chênh lệch có dấu.


```math
\Delta t = T_P-T_I
```


| Giá trị khi đủ căn cứ | Nhãn |
|---|---|
| −172800 giây | Trong ngưỡng, sớm đúng 48 giờ |
| +172800 giây | Trong ngưỡng, muộn đúng 48 giờ |
| −172801 giây | Ngoài ngưỡng, sớm quá 1 giây |
| +172801 giây | Ngoài ngưỡng, muộn quá 1 giây |
| Thiếu zone hoặc precision | Chưa đủ căn cứ so thời gian |
| Khác sự kiện | Chưa có phép so thanh toán hợp lệ |

Cần bảo toàn cùng sự kiện thanh toán, semantics, timezone, offset, precision và điều kiện đủ căn cứ.

Căn cứ DEC-005, C §§15–16.

### Source status

Giữ 16 MAP-D và năm trạng thái chuẩn hóa:

| Code | Nhãn |
|---|---|
| SUCCESS | Thành công |
| FAILED | Thất bại |
| PENDING | Đang xử lý |
| CANCELLED | Đã hủy |
| UNKNOWN | Chưa xác định nghĩa |

Chi tiết trạng thái cho phép tra đúng mapping theo phía và version. Ví dụ `done` của I và `done` của P có thể có nghĩa khác nhau theo C L964–965.

Không suy kết luận chỉ từ hai chuỗi raw giống nhau.

### Matching và Duplicate

Căn cứ DEC-002, DEC-006, BR-A-01–05, C §§10–11.

| Điều kiện | Expected | Control | Result |
|---|---|---|---|
| `0012` và `12` | Khác nhau | Literal string, WF02/10 | PASS |
| `␠6204␠` và `6204` | Khác nhau | Không trim | PASS |
| Cùng reference thiếu H | Không ép liên kết | 07S/10U | PASS |
| Có Original chưa có Candidate | Giữ hai trạng thái độc lập | 10O/10A | PASS |
| Có Candidate chưa có Original | Không tạo Original giả | AP02/AP03 | PASS |
| Hai occurrence nguyên vẹn cùng gốc | Có thể chung Candidate khi đủ DEC-006 | 10P/O/A | PASS |
| Gửi lại thay đổi | Giữ cả hai nội dung | ST11 | PASS |
| 1:1 đủ căn cứ | Pair | 07I/P | PASS |
| 1:N | Group | 07I/P/S | PASS |
| N:1 | Group | 07I/P/S | PASS |
| N:N | Group đầy đủ membership | 07I/P/S | PASS |
| Một phía | Single | 07I/P, limit | PASS |
| Scope Unit tập rỗng | Có proof độc lập | 10L/U | PASS |

Không tạo thao tác tự chọn đại diện cho một nhóm đang cạnh tranh.

### Cardinality

| Quan hệ | Draft | Committed |
|---|---|---|
| Occurrence → Original | 0..1 | 0..1 |
| Occurrence → Candidate | 0..1 | 0..1 |
| Candidate → Occurrence | 0..n | 1..n cùng phía |
| Candidate → Unit | 0..1 | Đúng 1 |
| Unit → Candidate | 0..n | Theo loại Unit |
| Scope Unit → Candidate | Có thể rỗng | Có thể rỗng với proof riêng |

PK, FK, UNIQUE, CHECK, NOT NULL và typed shape vẫn áp dụng cho row draft đã tồn tại.

Completeness được kiểm tại TX3/TX4 phù hợp.

### MAP-D-01–16

Đã đối từng cột nghiệp vụ của DT L11–26 và C L956–971.

| MAP-D | Side | Raw | Normalized khi đủ điều kiện |
|---|---|---|---|
| 01 | I | paid | SUCCESS |
| 02 | I | completed | SUCCESS |
| 03 | P | settled | SUCCESS |
| 04 | P | success | SUCCESS |
| 05 | I | failed | FAILED |
| 06 | P | failed | FAILED |
| 07 | I | pending | PENDING |
| 08 | P | pending | PENDING |
| 09 | I | done | SUCCESS |
| 10 | P | done | PENDING |
| 11 | I | cancelled | CANCELLED |
| 12 | P | cancelled | CANCELLED |
| 13 | I | refunded | UNKNOWN |
| 14 | P | refunded | UNKNOWN |
| 15 | I | Rỗng/khác | UNKNOWN |
| 16 | P | Rỗng/khác | UNKNOWN |

Điều kiện bắt buộc gồm phía, sự kiện, mapping version, hiệu lực tại T và nghĩa được chứng minh.

`done` có thể mang hai nghĩa. `settled` chỉ có nghĩa SUCCESS khi bằng chứng đúng loại sự kiện.

**16/16 mapping khớp.**

### Ma trận 25 tổ hợp

| I ↓ / P → | SUCCESS | FAILED | PENDING | CANCELLED | UNKNOWN |
|---|---|---|---|---|---|
| SUCCESS | SS | DB | DB | DB | UN |
| FAILED | DB | FF | DB | DB | UN |
| PENDING | DB | DB | PP | DB | UN |
| CANCELLED | DB | DB | DB | CC | UN |
| UNKNOWN | UN | UN | UN | UN | UN |

| Nhóm | Số tổ hợp | Ý nghĩa |
|---|---:|---|
| SS | 1 | Tương thích, tiếp tục xét DT05/06 |
| DB | 12 | Khác nghĩa, cần B để xác nhận S_DIFF |
| FF | 1 | FAILED cuối cùng có thể làm căn cứ X |
| PP | 1 | PENDING, tiếp tục giữ mở |
| CC | 1 | CANCELLED, theo policy có hiệu lực |
| UN | 9 | Thiếu nghĩa hoặc hiệu lực |

Đã kiểm từng cặp I/P giữa DT L34–58 và C L977–981. Không có sai khác phân nhóm.

### Decision precedence

| Step | DT | Điều kiện | Outcome |
|---:|---|---|---|
| 1 | DT02 | Xác nhận ngoài phạm vi | OUT_OF_SCOPE |
| 2 | DT01 scope | Chưa xác định phạm vi | INCONCLUSIVE |
| 3 | DT03 | Có X độc lập, còn hiệu lực | EXCEPTION |
| 4 | DT01 fallback | Model/policy gap hoặc logic bất nhất | INCONCLUSIVE |
| 5 | DT04 | Thiếu, nghi vấn, chờ đã mô hình hóa | INCONCLUSIVE |
| 6 | DT05 | Cầu nối hợp lệ, đủ điều kiện sạch | EXPLAINED |
| 7 | DT06 | Trực tiếp, Δ=0, đủ điều kiện sạch | RECONCILED |

Đã đối bảy bước với DT L116–122, C L1004–1010.

- 6 DT rows.
- 7 evaluation steps.
- 5 outcomes.
- 6 assessment dimensions.

Sáu dimension gồm Matching, Duplicate, Source Status, Amount, Fees/Adjustment và Timing.

`FULLY_EXPLAINED` thuộc classification của một chiều. `EXPLAINED` yêu cầu đủ điều kiện toàn Unit.

### Amount

```text
Δ = I − P
d = abs(Δ)

Tolerance = 0 VND

Expected Net = Gross − Verified Fee + Signed Adjustment

Residual = Expected Net − Actual Net
```

| Đối chứng | Kết quả |
|---|---|
| +1 VND | Sai lệch |
| −1 VND | Sai lệch |
| Gross/net chưa có model chứng minh | Không so trực tiếp |
| Fee thiếu | Không suy phí từ khoảng cách |
| J0 có proof | Được dùng ở phần đủ |
| J tranh chấp | Không chọn giá trị thuận lợi |
| Hai khoản triệt tiêu | Giữ hai contribution |
| USD và VND | Không cộng hoặc tự quy đổi |

### Kiểm biên Timing

Căn cứ DEC L65–71, BR-C-01–04, C L893–946.

Chỉ cho phép xét Timing khi:

- Hai ghi nhận đã được liên kết đúng.
- Hai mốc thuộc cùng sự kiện thanh toán.
- Ngữ nghĩa trường thời gian có căn cứ.
- Xác định được zone hoặc offset.
- Có precision đủ cho phép so.
- Có thể đưa hai thời điểm lên cùng trục UTC.

```text
Δt = P − I

Trong ngưỡng khi abs(Δt) ≤ 172800 giây.
Ngoài ngưỡng khi abs(Δt) > 172800 giây.
```

| Δt | Expected | Class | Result |
|---:|---|---|---|
| −172801 | Ngoài | B | PASS |
| −172800,001 | Ngoài | C | PASS |
| −172800 | Trong | B | PASS |
| −172799,999 | Trong | C | PASS |
| +172799,999 | Trong | C | PASS |
| +172800 | Trong | B | PASS |
| +172800,001 | Ngoài | C | PASS |
| +172801 | Ngoài | B | PASS |

Thiếu zone, sai ngày lịch, thiếu giờ, sai event hoặc thiếu precision giữ mở Timing.

Ngày nghiệp vụ từng phía vẫn được giải trình riêng. Không tự gán `Asia/Ho_Chi_Minh` cho timestamp thiếu căn cứ.

<a id="s15"></a>

## 15. Exception List Design

<a id="wf08"></a>

### WF-08 — Danh sách Exception

**View:** V08 · CV/NV
**Evidence:** PACK L277–296,315–321.

```text
┌──────────────┬────────────────────────────────────────────────────────┐
│ [08N]        │ [08H] NGOẠI LỆ VÀ ĐƠN VỊ CẦN RÀ                       │
│ ▣ Ngoại lệ   │ [08K] A-12 | 12/2026 | v1 ĐÃ CHỐT | T 31/12 +07     │
│              ├────────────────────────────────────────────────────────┤
│              │ [08P] [Ngoại lệ xác nhận 1] [Tất cả cần rà 3]         │
│              │       Một đơn vị có thể có nhiều lý do và vị trí.     │
│              ├────────────────────────────────────────────────────────┤
│              │ [08F] Mã lý do [Tất cả ▾]    Mức xác nhận [Tất cả ▾]  │
│              │       Mã giao dịch [__________]          [Áp dụng]     │
│              ├────────────────────────────────────────────────────────┤
│              │ [08T] Đơn vị   Kết luận       Lý do chính   Phụ  Mở    │
│              │       X1       Ngoại lệ       S_DIFF         2   [>]   │
│              │       U1       Chưa kết luận  F_MISSING      0   [>]   │
│              │       Q1       Chưa kết luận  A_VALUE        0   [>]   │
│              ├────────────────────────────────────────────────────────┤
│              │ [08D] X1 · 3 lý do · 3 vị trí                         │
│              │       Căn cứ: Trạng thái, số tiền, thời gian          │
│              │       [Mở chi tiết] [Truy chứng từ]                    │
│              ├────────────────────────────────────────────────────────┤
│              │ [08R] NGUỒN CHƯA GÁN ỨNG VIÊN                         │
│              │       2 vị trí được giải trình riêng    [Xem sổ raw]  │
│              │       Không cộng vào số Unit cần rà.                  │
│              ├────────────────────────────────────────────────────────┤
│              │ [08A] [Bỏ lọc] [Xem phân bố lý do] [Xem trước xuất]   │
└──────────────┴────────────────────────────────────────────────────────┘
```

| Vùng | Hành vi |
|---|---|
| 08P | Hai population hiển thị số Unit phân biệt |
| 08F | Lọc theo code, certainty, identifier |
| 08T | Một dòng một Unit, không nhân theo Reason |
| 08D | Mở V09 hoặc V10 |
| 08R | Mở raw ledger theo disposition thực tế |
| 08A | Đi tới KPI-07 hoặc V14 |

Không gọi chung mọi vị trí chưa gán là raw hold. Trong W, hai vị trí chưa gán có chứng từ đối tượng phạm vi riêng.

**08P/T/D.** W có Confirmed Exceptions = {X1}, Review Population = {X1,U1,Q1}. 08T cho biết số lý do bổ sung. 08D mở V09 hoặc V10 theo evidence. SC-03a và O1 được kiểm tại Results. 08R dẫn tới ledger khi có căn cứ riêng, không đưa raw hold vào tập Unit cần rà.

<a id="wf09"></a>

### WF-09 — Chi tiết ngoại lệ và disputed evidence

**View:** V09 · CV/NV
**Evidence:** SC-08c/v1, PACK L111–113,200,353. C L1109–1120.

```text
┌─────────────┬──────────────────────────────────────────────────────────┐
│ [09N]       │ [09A] ← Ngoại lệ / SC-08c / Giao dịch 5738              │
│ ▣ Ngoại lệ  │ [09K] A-12/SC-08c | 12/2026 | v1 | T 31/12 +07        │
│             ├──────────────────────────────────────────────────────────┤
│             │ [09O] NGOẠI LỆ XÁC NHẬN · DT-D-03                      │
│             │       Căn cứ kết luận: Thời gian vượt ngưỡng            │
│             │       +172801 giây · Vượt 1 giây               [Mở]     │
│             ├──────────────────────────────────────────────────────────┤
│             │ [09R] LÝ DO HIỂN THỊ                                    │
│             │       Chính   E_CONFLICT   Chứng từ mâu thuẫn   [Mở]    │
│             │       Phụ     T_OUT        Lệch thời gian       [Mở]    │
│             ├──────────────────────────────────────────────────────────┤
│             │ [09E] KHOẢN PHÍ IT-027 · CHƯA PHÂN XỬ                   │
│             │                                                          │
│             │       Lời xác nhận   Chủ phiếu   Giá trị      Hiệu lực  │
│             │       f.a            Chủ phí P   5.000 VND    Cùng T [>]│
│             │       f.b            Chủ phí P   3.000 VND    Cùng T [>]│
│             │                                                          │
│             │       Hai lời xác nhận cùng một khoản.                  │
│             │       Chưa có căn cứ thay thế hoặc phân xử.             │
│             ├──────────────────────────────────────────────────────────┤
│             │ [09M] Gross                         500.000 VND         │
│             │       Net thực nhận                  495.000 VND         │
│             │       Phí đại diện                   Chưa xác định      │
│             │       Điều chỉnh                     0 VND · Có phiếu   │
│             │       Net dự kiến / Số dư            Chưa xác định      │
│             ├──────────────────────────────────────────────────────────┤
│             │ [09Q] Cần chủ phí P xác minh khoản IT-027.              │
│             │       Kết luận thời gian vẫn có căn cứ độc lập.         │
│             │ [09T] [Chi tiết Unit] [Hai lời xác nhận] [Căn cứ giờ]  │
└─────────────┴──────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 09O | Outcome và basis độc lập |
| 09R | Primary và additional theo display tier |
| 09E | Giữ hai claim riêng, cùng economic item |
| 09M | Không tạo Fee hoặc residual đại diện giả |
| 09Q | Câu hỏi nghiệp vụ và chủ thể cần xác minh |
| 09T | V07 hoặc V10 đúng selector |

Không có nút chọn một trong hai lời xác nhận làm phí đúng.

**M022–026.** 09R hiển thị tập mã primary và additional, certainty của từng Reason và vị trí theo code. M023 phân biệt số lượng ở 08T và mã ở 09R. M025 gắn certainty với code đang đọc. 09T mở site, citation và 10U theo selector. 09O giữ basis độc lập. V09 chỉ mở khi có đường truy hợp lệ.

### Population

Đầu danh sách hiển thị hai lựa chọn.

| Population | Định nghĩa | W |
|---|---|---:|
| Ngoại lệ xác nhận | X | 1 |
| Tất cả đơn vị cần rà | X ∪ Uᵢ ∪ Uq | 3 |

Hai tập có quan hệ bao hàm. Không cộng hai con số với nhau để suy tổng số đơn vị cần xử lý.

### Phân cấp Unit, Reason và site

```text
Đơn vị X1
│
├── S_DIFF · Lý do chính
│   └── check-status
│       ├── I/4.status
│       ├── P/3.status
│       └── Các chứng từ liên quan
│
├── A_DIFF · Lý do bổ sung
│   └── check-amount
│
└── T_OUT · Lý do bổ sung
    └── check-time
```

Một site có thể dẫn tới nhiều citation. Số citation không làm tăng số site.

### Reason catalog và display tier

Giữ đủ 21 Reason tại C L1054–1074.

| Tier | Nhóm hiển thị | Mã | Nhãn đề xuất |
|---:|---|---|---|
| 1 | Matching | M_REF | Thiếu mã tham chiếu |
| 1 | Matching | M_NO_P | Chưa thấy phía đối tác trong tập đã rà |
| 1 | Matching | M_NO_I | Chưa thấy phía nội bộ trong tập đã rà |
| 1 | Matching | M_KEY | Chưa xác minh hệ mã chung |
| 1 | Matching | M_MULTI | Nhiều ứng viên chưa phân bổ |
| 2 | Duplicate | DUP_TRUE | Đã xác nhận ghi thừa |
| 2 | Duplicate | DUP_SUSPECT | Nghi vấn trùng |
| 2 | Duplicate | DUP_CHANGED | Bản gửi lại có thay đổi |
| 3 | Evidence | E_CONFLICT | Chứng từ mâu thuẫn |
| 4 | Status | S_DIFF | Trạng thái không tương thích |
| 4 | Status | S_NONFINAL | Trạng thái cần rà điều kiện kết luận |
| 5 | Amount & Fees | A_DIFF | Chênh tiền trực tiếp |
| 5 | Amount & Fees | F_PART | Mới giải thích được một phần |
| 5 | Amount & Fees | F_UNEXP | Chưa giải thích được chênh lệch |
| 6 | Timing | T_OUT | Thời gian ngoài ngưỡng |
| 7 | Missing Information | A_BASIS | Chưa đủ căn cứ về cơ sở tiền |
| 7 | Missing Information | A_VALUE | Số tiền thiếu hoặc không hợp lệ |
| 7 | Missing Information | F_MISSING | Thiếu chứng từ cầu nối |
| 7 | Missing Information | T_DATA | Thiếu căn cứ thời gian |
| 7 | Missing Information | S_UNKNOWN | Chưa xác định nghĩa trạng thái |
| 8 | Model gap | MODEL_GAP | Cần xác nhận quy tắc áp dụng |

Primary tiếp tục do contract chọn theo tier tăng dần và mã ASCII tăng dần trong cùng tier.

UI có thể cho người dùng thay đổi thứ tự xem danh sách. Hành động này không thay đổi primary, outcome hoặc display tier của dữ liệu.

**Display tier chỉ phục vụ trình bày.** Không có nhãn P1/P2, ưu tiên khẩn cấp, deadline hoặc SLA.

### Outcome basis và primary Reason

Hai vùng có tiêu đề riêng.

```text
VÌ SAO CÓ KẾT LUẬN NÀY?
    Thời gian vượt ngưỡng +172801 giây.

NHỮNG LÝ DO CẦN RÀ
    Chính      E_CONFLICT
    Bổ sung    T_OUT
```

Điều này đặc biệt quan trọng với SC-08c và SC-04a.

### Missing primary

| Trường hợp | Hành vi |
|---|---|
| Chưa có mã hợp lệ | Để trống primary và hiện câu hỏi rà |
| Có mã hợp lệ nhưng thiếu primary do lỗi draft | C4 chặn chốt |
| Một Reason có nhiều site | Trình đủ từng site |
| Nhiều citation cùng site | Gộp theo canonical site identity, giữ citation |
| Chưa chứng minh được alias site | Hạn chế số liệu V(c) bị ảnh hưởng |

Căn cứ C L1087–1105.

### Disputed claims

Từng claim cần truy được:

- Claim identity và economic item.
- Issuer, document, version và item.
- Giá trị, currency và chiều.
- Khoảng hiệu lực, thời điểm có thể sử dụng.
- Purpose và trạng thái tranh chấp.
- Các assessment, khoản hoặc KPI phụ thuộc.
- Căn cứ thay thế hoặc điều kiện xử lý tiếp nếu có.

Các action phù hợp gồm xem, so sánh, truy nguồn, mở nơi sử dụng và quay lại. Không đề xuất action phân xử claim trực tiếp trong Demo MVP.

### CF-004D-02 — SC-08c/v1, U05

Áp dụng trực tiếp WF-09.

#### Đường truy của CV

```text
V08 Ngoại lệ
    → V09 Đơn vị có E_CONFLICT
    → V07 Chiều Fee/Adjustment
    → V10 Khoản IT-027
        ├── f.a · 5.000 VND
        └── f.b · 3.000 VND

V09 Căn cứ kết luận
    → V07 Timing
    → V10 Hai mốc thanh toán và chứng từ M
```

| Thuộc tính | Proposal |
|---|---|
| Gross | 500.000 VND |
| Actual Net | 495.000 VND |
| Economic item | IT-027 |
| Claim f.a | 5.000 VND |
| Claim f.b | 3.000 VND |
| Hiệu lực | Cùng T, chưa có lời thay thế |
| Fee | Chưa xác định |
| Adjustment | J0 có chứng từ độc lập |
| Expected Net | Chưa xác định |
| Residual | Chưa xác định |
| Mốc I | 04/12/2026 10:00:00 +07 |
| Mốc P | 06/12/2026 10:00:01 +07 |
| Δt | +172801 giây |
| Outcome | EXCEPTION |
| Basis | Timing |
| Primary | E_CONFLICT |
| Additional | T_OUT |

Đề xuất thông điệp giải thích:

> Hai lời xác nhận phí của cùng khoản IT-027 chưa được phân xử. Chưa thể xác định phí và số dư. Hai mốc thanh toán có đủ căn cứ độc lập và lệch quá 48 giờ một giây, nên kết luận ngoại lệ vẫn có hiệu lực.

Căn cứ PACK L111–113,200,353 và C L1109–1120,2118.

CF-004D-02 · Với SC-08c, kiểm riêng bằng chứng J0. Không suy J0 từ việc phí có tranh chấp. Δt = +172801 giây có căn cứ độc lập dẫn tới X. E_CONFLICT là primary Reason, T_OUT là additional. Đọc lại claim ở 09E và mốc tại 10P/U.

<a id="s16"></a>

## 16. Source Traceability Design

<a id="wf10"></a>

### WF-10 — Source Traceability

**View:** V10 · NV/CV
**Evidence:** D.1 TR-02 revised, B AP01–AP09, C L1653–1685.

```text
┌─────────────┬──────────────────────────────────────────────────────────┐
│ [10N]       │ [10H] TRUY XUẤT CĂN CỨ                                  │
│ ▣ Truy xuất │ [10K] A-12/SC-19a | v1 | T 31/12/2026 +07              │
│             │       [Xem bộ đầu vào và phiên bản đọc]                 │
│             ├──────────────────────────────────────────────────────────┤
│             │ [10F] [Nguồn] [Chứng từ] [Nơi sử dụng]                  │
│             │       Phía [I ▾]  Vị trí [I/2____]       [Tra cứu]       │
│             ├──────────────────────────────────────────────────────────┤
│             │ [10P] BẢN NGUỒN                                         │
│             │       Bản xuất → Lần giao → Biên nhận → Bản đọc         │
│             │       Vị trí I/2 · Mã 0012 · [Xem raw nguyên văn]        │
│             ├───────────────────────────┬──────────────────────────────┤
│             │ [10O] DANH TÍNH GỐC      │ [10A] QUY THUỘC              │
│             │       Đã xác minh         │       Chưa gán ứng viên      │
│             │       G-I-0417            │       Chờ phân bổ lô         │
│             │       [Xem G/L]           │       [Xem phiếu giữ chờ]    │
│             ├───────────────────────────┴──────────────────────────────┤
│             │ [10L] SỔ GIẢI TRÌNH                                      │
│             │       Chủ rà         Chủ I                              │
│             │       Điều kiện      Có chứng từ phân bổ hoặc phân loại │
│             │       Ảnh hưởng      Chưa xác nhận độ đủ toàn kỳ        │
│             │       Đơn vị         Chưa hình thành                    │
│             ├──────────────────────────────────────────────────────────┤
│             │ [10U] CĂN CỨ VÀ NƠI SỬ DỤNG                             │
│             │       [Phiếu] [Thuộc tính nguồn] [Thuộc tính đích]      │
│             │       [Mục đích] [Hiệu lực tại T] [Lần theo chiều ngược]│
│             ├──────────────────────────────────────────────────────────┤
│             │ [10B] [← Về danh sách đang rà]     [Chi tiết kỹ thuật] │
└─────────────┴──────────────────────────────────────────────────────────┘
```

| Vùng | Nghĩa vụ |
|---|---|
| 10K | K/s, version và manifest đúng bản |
| 10P | AP01, projection j, raw position v và locator |
| 10O | AP02, Original optional |
| 10A | AP03 và AP04 độc lập với AP02 |
| 10L | Ledger, owner, disposition, reason, impact |
| 10U | AP08, selector, purpose, issuer, evidence version |
| 10B | Return theo điểm xuất phát |

#### Biến thể SC-05/v1 — Original chưa xác minh, Candidate đã gán

```text
┌───────────────────────────────┬─────────────────────────────────────┐
│ DANH TÍNH GỐC                │ QUY THUỘC                           │
│                               │                                     │
│ [?] Chưa đủ bằng chứng cùng gốc│ ✓ Đã gán ứng viên phía P            │
│     Chờ xác nhận L/X          │   Giữ riêng P/2 và P/3              │
│                               │   Đơn vị nhóm 1I + 2P               │
│ [Xem giả thuyết]              │   [Mở nhóm] [Xem mọi lần nhận]      │
└───────────────────────────────┴─────────────────────────────────────┘
```

#### Biến thể evidence usage

```text
CHỨNG TỪ VÀ NƠI SỬ DỤNG

Phiếu EV-040 / f.1 · W/v1 · Chủ phí P
Khoản IT-027 · Giao dịch 5738 · 1.000 VND

Thuộc tính nguồn        Mục đích          Thuộc tính đích
Giá trị phí             Xác minh phí      Phí khoản IT-027
Phí đã xác minh         Cầu nối tiền      Net dự kiến của F1
Phí khoản IT-027        Tổng hợp          Đóng góp KPI-10

[Mở từng cạnh bằng chứng] [Truy ngược] [Về F1]
```

Các dòng hiển thị là diễn giải nghiệp vụ của đường dependency. Mỗi cạnh thực tế phải lấy từ usage và selector tương ứng của B.4/C.4.

#### TR-02 — Truy xuất occurrence, Original, Candidate, Unit và nhánh chưa gán

Cho phép cả hai vai trò truy xuất từ từng occurrence theo các quan hệ độc lập trong đúng snapshot, bao gồm các trường hợp danh tính gốc chưa được xác minh hoặc occurrence chưa được gán Candidate.

**TR-02.1 — Xác định occurrence và ngữ cảnh**

Giữ đúng `K = (p, C, T, business version)`, generation `s`, manifest `m`, receipt `r`, projection `j`, raw position `v` và locator tương ứng khi áp dụng.

Theo AP01, xác định projection được ghim qua `20 → 19 → 18 → 14 → 44(m,r,j)`, sau đó truy `07 → 43(r,j) → 08(j,locator)` và đối chiếu ledger `45(s,v)`.

Không sử dụng riêng receipt và locator để chọn projection. Đối với record đã xác định được biên, truy `25(s,v)` trong đúng snapshot.

**TR-02.2 — Occurrence → Original**

Theo AP02, từ `(s,v)` truy `25.o → 21.o`, cardinality `0..1`.

Chỉ dẫn Original đã được xác minh theo bằng chứng có hiệu lực tại T. Khi chưa xác minh hoặc còn tranh chấp, giữ trạng thái identity, giả thuyết, dữ kiện còn thiếu, locator và căn cứ rà tương ứng.

Việc chưa xác minh Original không tự động loại occurrence khỏi Candidate.

**TR-02.3 — Occurrence → Candidate**

Theo AP03, từ `(s,v)` truy `25.k → 24(s,k)`, cardinality `0..1` ở cả draft và committed.

Khi đủ căn cứ assignment, giữ Candidate theo approved assignment contract, kể cả khi `25.o` chưa xác định. Không dùng sự hiện hữu của `25.o` làm điều kiện bắt buộc để truy `25.k`.

Chỉ tính chung nhiều occurrence thành một Candidate khi đáp ứng DEC-006, gồm cùng gốc đã xác minh, nguyên vẹn và không còn tranh chấp danh tính ảnh hưởng việc tính chung. Giữ mọi occurrence và locator.

**TR-02.4 — Candidate → Unit**

Theo AP04, từ `(s,k)` truy `24.u → 23(s,u)`.

- Draft cho phép Candidate có `0..n` occurrence và `0..1` Unit.
- Committed yêu cầu mỗi Candidate có `1..n` occurrence cùng phía và thuộc đúng một Unit.
- Mọi row đã tồn tại trong draft phải tuân thủ các ràng buộc và typed shape áp dụng.
- TX3 kiểm completeness của membership và phân hoạch. Chỉ sử dụng snapshot đã committed cho kết quả nghiệp vụ được phép công bố.

**TR-02.5 — Occurrence chưa gán Candidate**

Khi `25.k` chưa được gán, vẫn truy được raw position, identity nếu có căn cứ, assignment disposition, `25.assignment_reason` và `25.owner` theo điều kiện áp dụng.

Đối chiếu `45(s,v)` để lấy disposition, `why`, owner, impact và locator liên kết qua `08(v)`. Giữ phiếu, bằng chứng đã rà và điều kiện xét lại.

Phân biệt các nguyên nhân chưa gán, bao gồm trường hợp giữ chờ xác minh, ngoài tập ứng viên có chứng từ và các giới hạn xử lý nguồn tương ứng với contract. Cho phép kết thúc đường truy tại phiếu raw hold khi áp dụng.

Không tạo Candidate, Unit, Outcome hoặc Reason giả để hoàn thiện đường truy. Header, vùng chưa tách và các vị trí không đủ điều kiện tạo occurrence tiếp tục được giải trình theo raw ledger, không tạo record giả.

**TR-02.6 — Scope Unit có chứng từ độc lập**

Cho phép truy Scope Unit có tập Candidate rỗng khi tồn tại đối tượng phạm vi và chứng từ độc lập đủ điều kiện theo `22.business_object`, `23.z` và các căn cứ liên quan.

Từ Scope Unit, truy về chứng từ và mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán Candidate.

Không suy ra Scope Unit chỉ từ việc occurrence chưa được gán. Phân biệt Q1/O1 của SC-00/v1 với I/2 của SC-19a/v1.

**TR-02.7 — Reverse trace và lịch sử**

Cho phép truy ngược:

- Unit → Candidate theo AP04, qua `24(s,u,k)`.
- Candidate → mọi occurrence theo AP03, qua `25(s,k,v)`.
- Original → mọi occurrence có quan hệ đã xác minh theo AP02, qua `25(s,o,v)`.
- Occurrence → ledger, raw position, projection, receipt và bản nguồn tương ứng.
- Scope Unit có chứng từ riêng → đối tượng, chứng từ và các locator được dẫn.

Không bắt buộc đường truy Unit hoặc Candidate phải đi qua Original. Không loại bỏ occurrence vì thiếu Original.

Mọi chiều truy giữ đúng K/s và projection đã ghim. Khi identity hoặc assignment thay đổi, sử dụng membership của từng snapshot. Đọc lại snapshot cũ phải bảo toàn quan hệ, bằng chứng và giới hạn tại version đó.

**Căn cứ:** DEC-006, B.4 R04–R06, AP01–AP04, C.4 §§10–11,22, FLD-A-003–012 và FM-A-22–31.

### Đường đọc và chỉ mục hai chiều · B §20

| AP | Điều kiện và đường đọc | Khóa, độ chọn lọc và thứ tự |
| --- | --- | --- |
| AP01 Export→occurrence | Theo x qua 03 → 04 → 07. Từ 20 → 19 → 18 → 14 → 44(m,r,j) lấy j. Đọc 07 → 43(r,j) → 08(j,locator). Đối đúng 45(s,v) khi thuộc ledger. | I01 04(x,d), U07(d), PK44(m,r), U43(r,j), U08(j,locator). Một r có thể có nhiều j. I14 45(v,s) cho chiều ngược. Sắp theo byte hoặc ordinal trong j. |
| AP02 Occurrence→original | `s,v` bằng →25.o→21 · chiều ngược theo `s,o` | PK25 cho 0..1, **I02 25(s,o,v)** cho 1..n, thứ tự v |
| AP03 Occurrence→Candidate | `s,v` bằng →25.k · ngược theo `s,k` | PK25 và **I03 25(s,k,v)**. Nhánh chưa gán đọc trong K |
| AP04 Candidate→Unit | `s,k` bằng →24.u→23 · ngược theo Unit | PK24/23, **I04 24(s,u,k)** cho danh sách Candidate |
| AP05 Unit→sáu chiều | `s,u` bằng →26 | Prefix PK26, tối đa sáu mã chiều ở bản chốt. Thứ tự hiển thị theo catalog |
| AP06 Unit→outcome/basis | `s,u` bằng →29, mở usage khi cần | PK29 một row, PK34 theo target. Trì hoãn mở nhánh 1:n cho tới drill-down |
| AP07 Unit→reason/vị trí | `s,u[,code]` →30→32→31 | Prefix PK30/32. **I05 32(s,l,u,code)** cho chiều site→reason. Sắp tier qua catalog |
| AP08 Evidence item→claim→assessment | Theo ei qua 11 → 12 → 33 CLAIM. Xác nhận membership 17/42. Từ input và input_attr qua 34 tới target và target_attr trong cùng s. | U12 theo ei, U33 theo token. I06 34(s,input,input_attr,target,target_attr) cho mọi nơi dùng lời. I13 34(s,target,target_attr,edge_no) lần từ một thuộc tính về mọi input. Một lời có thể có nhiều đích. |
| AP09 Khoản→tất cả claim | Theo s,f qua 28 → 33 → 34.target với selector khoản → 33 input → 12. Mở từng claim tại đúng s. | PK28, U33, prefix PK34. Sort theo mục khi xem. Aggregate item trước để không nhân khoản |
| AP10 Snapshot→manifest/predecessor | `s` bằng →20→19→18→14 và previous_s | Các PK. **I07 18(m,version_label,g)** chỉ phục vụ chiều ngược manifest→lịch sử |
| AP11 Scope→Summary | `p` bằng, cutoff hoặc version range →14→18→20→36 | **I08 14(p,cutoff,m)** hỗ trợ equality/prefix. Với T1 phần lẻ biến độ dài, thứ tự thời gian cuối do comparator exact xác minh |
| AP12 Contribution→member | `s,kpi,measure,h` bằng →37→33→typed FK · ngược theo member | PK37/33. **I10 37(s,h,kpi,measure)** phục vụ nhiều measure của member |
| AP13 Request→receipt/run | `q` bằng →05.d→07 hoặc U18(q) | PK05/U07/U18. **I09 05(d,q)** cho tra ngược các request về cùng giao |
| AP14 Run→attempt/snapshot chốt | `g` bằng →19/20, đọc `t` theo thứ tự | Prefix PK19 và U20(g,t), partial U20(g) cho committed. 0..n attempts, tối đa một bản chốt |
| AP15 DQ issue→raw locator | `s,issue` bằng →35→31→08/12/slot | PK35/31. **I11 35(s,l,check_code)** cho tra ngược theo vị trí |
| AP16 Scope/version→publication | `p,K` chọn một 20 đã chốt →36, lọc publication | Prefix PK36 theo `s` · **I12 36(s,publication,kpi,measure)** cho tập bị chặn/được xuất |

### Ba điểm vào

| Điểm vào | Câu hỏi | Hành động tiếp |
|---|---|---|
| Nguồn | Dữ liệu này đến từ đâu? | Receipt → projection → locator |
| Chứng từ | Ai xác nhận thông tin này? | Document → item → claim |
| Nơi sử dụng | Thông tin này ảnh hưởng kết quả nào? | Input selector → usage → target selector |

### AP01 — Projection đúng bản

Giữ đúng canonical access path của B.4.

```text
Snapshot và manifest
20 → 19 → 18 → 14 → 44(m,r,j)

Receipt và raw
07 → 43(r,j) → 08(j,locator)
```

Index `U08(j,locator)`.

Trường hợp cùng receipt có hai projection:

- Hiển thị parser/contract revision của projection đã chọn.
- Khi mở snapshot lịch sử, lấy `j` được manifest của bản đó ghim.
- Không tự chuyển sang projection mới hơn.
- Truy đúng raw position và locator.

### AP02–AP04 — Independent relationships

| Quan hệ | Access path | Draft | Committed |
|---|---|---|---|
| Occurrence → Original | `(s,v) → 25.o → 21` | 0..1 | 0..1 |
| Occurrence → Candidate | `(s,v) → 25.k → 24` | 0..1 | 0..1 |
| Candidate → Occurrence | I03 `25(s,k,v)` | 0..n | 1..n cùng phía |
| Candidate → Unit | `(s,k) → 24.u → 23` | 0..1 | Đúng 1 |
| Unit → Candidate | I04 `24(s,u,k)` | 0..n | Theo loại Unit |
| Original → occurrence | I02 `25(s,o,v)` | Theo liên kết có thực | Tất cả vị trí đã xác minh ở `s` |

Mọi row draft hiện hữu chịu PK, FK, UNIQUE, CHECK, NOT NULL và typed shape áp dụng.

Completeness được kiểm tại TX3. Giao diện nghiệp vụ chỉ đọc kết quả đã committed theo quyền.

#### Bốn tổ hợp trên giao diện

| Original | Candidate | Khu vực Identity | Khu vực Quy thuộc |
|---|---|---|---|
| Có | Có | Xem gốc | Xem Candidate và Unit |
| Chưa rõ | Có | Xem tình trạng và giả thuyết | Vẫn mở Candidate và Unit |
| Có | Chưa gán | Xem gốc | Xem lý do và phiếu chưa gán |
| Chưa rõ | Chưa gán | Xem phần thiếu | Xem disposition và trách nhiệm rà |

Raw ledger truy `45(s,v)` tới `08(v)` để lấy locator. Giữ `assignment_reason`, `owner`, `why`, `impact` tương ứng.

### Scope Unit

V07 và V10 cần có nhánh truy độc lập tới đối tượng phạm vi:

```text
Q1 → Đối tượng phạm vi → EV-070/tiếp → I/10
O1 → Đối tượng tổng lô → EV-071/kê   → P/10
```

Đây là đường truy nghiệp vụ dựa trên chứng từ.

I/2 của SC-19a không có chứng từ tương đương. Đường truy kết thúc ở raw hold khi áp dụng.

### AP08 — Evidence usage

Giữ canonical index:

```text
I06 34(s,input,input_attr,target,target_attr)

I13 34(s,target,target_attr,edge_no)
```

#### Chiều từ evidence

```text
Document/version
    → Item
    → Claim
    → Endpoint
    → Thuộc tính nguồn
    → Mục đích sử dụng
    → Thuộc tính đích
```

#### Chiều từ kết luận

```text
Giá trị hoặc căn cứ kết luận
    → Target selector
    → Usage
    → Input selector
    → Claim hoặc raw tương ứng
    → Bản chứng từ và locator
```

Phải phân biệt:

- `amount` với `status` trên cùng một occurrence.
- `outcome_code` với `basis` trên cùng outcome.
- `value`, `coverage` và `publication` trên cùng metric.
- Claim cùng ID nhưng được sử dụng trong các snapshot khác nhau.
- Các mục `g` và `l` thuộc cùng Evidence ID.

Không suy một claim được sử dụng chỉ vì nó cùng xuất hiện trong snapshot.

### Reverse trace

Từ một Unit, người dùng có thể lần:

1. Candidate và membership đúng `s`.
2. Mọi occurrence cùng phía.
3. Original khi đã chứng minh.
4. Ledger, raw position và receipt.
5. Evidence thực sự được dùng cho thuộc tính cần kiểm.

Đường truy vẫn tồn tại khi thiếu Original.

Dùng cùng quy ước biên chuỗi của WF-02 tại 10P. I/7 và P/2 là ⟦ 6204 ⟧, I/2 và P/5 là ⟦0012⟧, I/10.amount là ⟦10O000⟧. Trace từ Q1 hoặc O1 không đi qua Candidate giả.

<a id="s17"></a>

## 17. Business Summary Design

REP-B Control-first đặt tình trạng nguồn, quyền công bố và coverage trước các card. Bảng REP-C dùng trong phần chi tiết. Ba card chính lần lượt là KPI-03/05/06 trên cùng mẫu Nᵢ theo DEC-007 Option B.

<a id="wf11"></a>

### WF-11 — Business Summary dashboard

**View:** V11 · NV/CV
**Evidence:** PACK L311–327, C L1161–1267.

```text
┌──────────────┬────────────────────────────────────────────────────────┐
│ [11N]        │ [11H] BÁO CÁO TỔNG HỢP ĐỐI SOÁT                       │
│ ▣ Báo cáo    │ [11K] A-12 | 12/2026 | v1 ĐÃ CHỐT | T 31/12 +07     │
│              ├────────────────────────────────────────────────────────┤
│              │ [11C] Nguồn 2/2   Đã gán 16/18     [Xem căn cứ]      │
│              │ [11W] ! Phí, điều chỉnh, số dư chỉ đủ 2/3 cặp.       │
│              ├────────────────────────────────────────────────────────┤
│              │ [11P] 10 ĐƠN VỊ   Trong 8    Chưa rõ 1    Ngoài 1     │
│              │       8 cặp  ·  0 nhóm  ·  0 đơn lẻ  ·  2 scope       │
│              ├──────────────────┬──────────────────┬──────────────────┤
│              │ [11B] THÀNH CÔNG │ NGOẠI LỆ XÁC NHẬN│ CHƯA KẾT LUẬN    │
│              │                  │                  │ TRONG PHẠM VI    │
│              │      75,00%      │      12,50%      │      12,50%      │
│              │        6/8       │        1/8       │        1/8       │
│              │  [Thành viên →] │  [Ngoại lệ →]    │  [Cần rà →]      │
│              ├──────────────────┴──────────────────┴──────────────────┤
│              │ [11S] Trực tiếp A 50,00%    Chưa kết luận Ω 20,00%    │
│              │       So sánh C 85,71% · 6/7 · Mẫu số riêng           │
│              ├────────────────────────────────────────────────────────┤
│              │ [11T] CHỈ TIÊU                       GIÁ TRỊ   ĐỘ PHỦ │
│              │       Nội bộ · Gross              800.005 VND    8/8   │
│              │       Đối tác · Gross             500.000 VND    5/5   │
│              │       Đối tác · Net thực nhận     297.500 VND    3/3   │
│              │       Chênh tiền trực tiếp             +5 VND    5/5   │
│              │       Phí xác minh (*)              2.000 VND    2/3   │
│              │       Điều chỉnh (*)                    0 VND    2/3   │
│              │       Số dư (*)                         0 VND    2/3   │
│              │       Thời gian trong/ngoài/thiếu       7/1/0    8/8   │
│              │       (*) Phần đã xác minh                 [Mở →]     │
│              ├────────────────────────────────────────────────────────┤
│              │ [11R] [Lý do rà] [Chi tiết tiền] [Thời gian] [Độ phủ]│
│              │ [11A] [Xem giới hạn công bố]       [Xem trước xuất]  │
└──────────────┴────────────────────────────────────────────────────────┘
```

| Vùng | Mục đích |
|---|---|
| 11C/W | Nhìn thấy độ đầy đủ và hạn chế trước khi đọc KPI |
| 11P | KPI-01 và việc kiểm soát population |
| 11B | KPI-03,05,06 chính |
| 11S | KPI-02,04 và KPI-06 bổ sung |
| 11T | KPI-08–12 kèm coverage |
| 11R | KPI-07,08–13 và breakdown |
| 11A | V12 hoặc V14 |

Ba tổng tiền theo nguồn trong W có cả tập quan sát và tập nghiệp vụ đã xác minh trùng nhau về giá trị. Giao diện chi tiết vẫn phải cung cấp hai nhãn và hai tập căn cứ riêng.

Bổ sung khu vực kiểm tra phạm vi vào vùng 11K,11C,11W,11P và 11R khi có reporting overlap.

#### WF-11A — SC-16a/v1, đủ căn cứ hợp nhất

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [11A-K] BÁO CÁO TỔNG HỢP · ĐỐI CHIẾU PHẠM VI                       │
│         A-12/SC-16a · Kỳ 12/2026 · T 31/12 23:59:59 +07           │
├─────────────────────────────────────────────────────────────────────┤
│ [11A-R] BÁO CÁO a/v1                   BÁO CÁO b/v1                │
│         Snapshot <s-a1>                 Snapshot <s-b1>             │
│         I/2,I/3,P/2,P/3                 I/3,I/4,P/3,P/4            │
│         Thành viên S1, X1               Thành viên X1, U1           │
│         [Xem bản khai a]                [Xem bản khai b]           │
├─────────────────────────────────────────────────────────────────────┤
│ [11A-I] ✓ ĐÃ XÁC MINH PHẦN GIAO                                    │
│         X1 · I/3 và P/3 của view                                   │
│         Cùng đối tượng, sự kiện, dữ kiện và phiên bản              │
│         [Xem chứng từ I3+P3.cross]                                 │
├─────────────────────────────────────────────────────────────────────┤
│ [11A-M] Thành viên       a      b       Số lần tính trong tập hợp  │
│         S1               ✓      —                    1             │
│         X1               ✓      ✓                    1             │
│         U1               —      ✓                    1             │
├─────────────────────────────────────────────────────────────────────┤
│ [11A-B] THÀNH CÔNG B TRÊN TẬP HỢP ĐỦ CĂN CỨ                        │
│                                                                     │
│                         33,33% · 1/3                               │
│                                                                     │
│         3 đơn vị phân biệt · X1 được tính một lần                  │
│         [Xem thành viên] [Xem điều kiện công bố]                   │
├─────────────────────────────────────────────────────────────────────┤
│ [11A-A] [← Báo cáo] [Xem căn cứ] [Xem trước phần được phép xuất]  │
└─────────────────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 11A-K | Scope, kỳ, T và version của scenario |
| 11A-R | Hai report identity và bản khai độc lập |
| 11A-I | Proof xác nhận giao từ PACK L156 |
| 11A-M | Membership distinct theo chứng cứ |
| 11A-B | B hợp đã được xác định đủ điều kiện |
| 11A-A | Điều hướng tới V12,V10 hoặc V14 |

Không có nút `Tự hợp nhất`.

#### WF-11B — SC-16b/v1, thiếu proof liên bản

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [11B-K] ĐỐI CHIẾU PHẠM VI · SC-16b/v1 · Kỳ 12/2026                 │
│         T 31/12/2026 23:59:59 +07                                  │
├───────────────────────────────────┬─────────────────────────────────┤
│ [11B-A] BÁO CÁO a/v1              │ [11B-B] BÁO CÁO b/v1            │
│ Snapshot <s-a1>                   │ Snapshot <s-b1>                 │
│ I/2,I/3,P/2,P/3                  │ I/3,I/4,P/3,P/4                │
│ [Xem thành viên]                 │ [Xem thành viên]               │
│ [Mở báo cáo riêng]               │ [Mở báo cáo riêng]             │
├───────────────────────────────────┴─────────────────────────────────┤
│ [11B-W] ! CHƯA CHỨNG MINH ĐƯỢC PHẦN GIAO                           │
│                                                                     │
│         Thiếu xác nhận quan hệ giữa các định danh cục bộ.          │
│         Vị trí hoặc mã giống nhau chưa đủ căn cứ.                  │
│                                                                     │
│ [11B-M] B hợp nhất                    — Chưa xác định              │
│         Công bố hợp nhất              Hoãn                         │
│                                                                     │
│ [11B-D] [Xem căn cứ còn thiếu] [Xem từng bản khai]                 │
│ [11B-X] [× Xuất số hợp nhất]   [Xem phần được xuất riêng]         │
└─────────────────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 11B-A/B | Duy trì hai báo cáo riêng |
| 11B-W | Thiếu cross-report identity proof |
| 11B-M | Không tạo B hoặc mẫu số hợp nhất |
| 11B-D | BA và chủ nguồn cần cung cấp căn cứ đối chiếu |
| 11B-X | Chặn số hợp nhất, giữ permission từng báo cáo |

#### WF-11C — SC-16c/v2, khác version hoặc chi tiết

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [11C-K] ĐỐI CHIẾU PHẠM VI · SC-16c/v2 · Kỳ 12/2026                 │
├───────────────────────────────────┬─────────────────────────────────┤
│ [11C-A] BẢN KHAI a/v1             │ [11C-B] BẢN KHAI b/v2           │
│ T 29/12/2026 23:59:59 +07         │ T 31/12/2026 23:59:59 +07       │
│ Snapshot <s-a1>                   │ Snapshot <s-b2>                 │
│ P/3.status   failed               │ P/3.status   settled            │
│ Căn cứ tại t0                     │ S-P cập nhật tại t1             │
│ [Mở bản đã ghim]                 │ [Xem thay đổi]                 │
├───────────────────────────────────┴─────────────────────────────────┤
│ [11C-W] ! CHI TIẾT GIỮA HAI BẢN CHƯA ĐƯỢC HÒA GIẢI                │
│                                                                     │
│         Cùng nhãn thành viên, khác phiên bản hoặc căn cứ.          │
│         Phiếu B cũ không áp dụng cho trạng thái mới của b.         │
│                                                                     │
│ [11C-M] Kết quả hợp nhất              Chưa đủ căn cứ               │
│         Cách trình hiện tại           Hai báo cáo riêng            │
│                                                                     │
│ [11C-D] [Xem lịch sử] [Xem chứng từ từng bản] [Về báo cáo]         │
└─────────────────────────────────────────────────────────────────────┘
```

`P/3.status` của a/v1 và b/v2 được đọc tại hai context riêng. Việc đặt hai cột cạnh nhau chỉ phục vụ giải thích sự khác biệt do contract cung cấp.

Không chuyển trạng thái mới của b về a/v1.

<a id="wf12"></a>

### WF-12 — KPI breakdown và member drill-down

**View:** V12 · NV/CV
**Evidence:** KPI-10, PACK L324, C L866–878,1213–1234.

```text
┌──────────────┬────────────────────────────────────────────────────────┐
│ [12N]        │ [12H] ← Báo cáo / KPI-10 / Phí đã xác minh             │
│ ▣ Báo cáo    │ [12K] A-12 | 12/2026 | v1 | T 31/12 +07              │
│              ├────────────────────────────────────────────────────────┤
│              │ [12M] TỔNG PHÍ PHẦN ĐÃ XÁC MINH                       │
│              │                         2.000 VND                      │
│              │       Độ phủ chứng từ phí     2/3 cặp · 66,67%        │
│              │       Chưa xác định số khoản phí còn thiếu.           │
│              ├────────────────────────────────────────────────────────┤
│              │ [12F] [Khoản đóng góp] [Độ phủ theo cặp] [Ngoài miền] │
│              │       Tìm khoản [_________]             [Áp dụng]     │
│              ├────────────────────────────────────────────────────────┤
│              │ [12T] KHOẢN ĐÓNG GÓP                                  │
│              │       Khoản     Đơn vị   Chứng từ    Số tiền          │
│              │       IT-027    F1       EV-040      1.000 VND  [>]   │
│              │       IT-084    F2       EV-041      1.000 VND  [>]   │
│              ├────────────────────────────────────────────────────────┤
│              │ [12C] ĐỘ PHỦ THEO CẶP                                 │
│              │       F1   Đủ           F2   Đủ          U1   Thiếu   │
│              │       Ngoài miền 7 đơn vị                [Chi tiết]   │
│              ├────────────────────────────────────────────────────────┤
│              │ [12W] ! U1 cần chứng từ phí. Không suy phí bằng 0.    │
│              │ [12A] [Xem U1] [Xem điều chỉnh] [Về báo cáo]          │
└──────────────┴────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 12M | Giá trị và permission của measure |
| 12F | Tách tập economic item khỏi tập coverage |
| 12T | FINANCIAL_ITEM contribution |
| 12C | UNIT coverage, distinct pair |
| 12W | Missing cause và giới hạn |
| 12A | Mở Unit, chứng từ hoặc quay lại |

#### Biến thể KPI-10 — Điều chỉnh J0

```text
ĐIỀU CHỈNH CÓ DẤU

Phần đã xác minh                         0 VND
Cặp đủ chứng từ                          2/3

F1    EV-042/j.1    Xác nhận không phát sinh
F2    EV-043/j.1    Xác nhận không phát sinh
U1    Chưa có căn cứ xác nhận điều chỉnh

Số khoản điều chỉnh thực phát sinh
trong hai cặp đã xác minh                     0

[Xem chứng từ J0] [Xem phần còn thiếu]
```

Không có dòng financial item giả mang giá trị 0.

#### WF-12A — Miền tiền rỗng và mọi member thiếu

Hai khung dưới đây là hai ca độc lập.

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [12A-K] SC-07c/v1 · KPI-09 · CHÊNH TIỀN TRỰC TIẾP VND              │
├─────────────────────────────────────────────────────────────────────┤
│ [12A-M] TỔNG CHÊNH TIỀN                — TẬP ÁP DỤNG RỖNG          │
│                                                                     │
│ [12A-C] Cặp thuộc miền         0       Ngoài miền             1     │
│         Đủ                     0       Thiếu                  0     │
│         Độ phủ               0/0       Không thể tính               │
├─────────────────────────────────────────────────────────────────────┤
│ [12A-D] Nội bộ I/2        100 USD                                   │
│         Đối tác P/2       100 VND                                   │
│         Chưa có cơ sở quy đổi hoặc so trực tiếp phù hợp.           │
│                                                                     │
│ [12A-A] [Xem căn cứ tiền tệ] [Xem phần loại] [← Báo cáo]          │
└─────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────┐
│ [12B-K] SC-07b/v1 · KPI-11 · SỐ DƯ CẦU NỐI                        │
├─────────────────────────────────────────────────────────────────────┤
│ [12B-M] TỔNG SỐ DƯ                     — CHƯA XÁC ĐỊNH             │
│                                                                     │
│ [12B-C] Cặp thuộc miền         1       Đủ                     0     │
│         Cặp thiếu              1       Độ phủ       0/1 · 0,00%     │
├─────────────────────────────────────────────────────────────────────┤
│ [12B-D] Giao dịch 0397 · Thiếu chứng từ phí và điều chỉnh          │
│         Phí                  Chưa xác định                         │
│         Số dư                Chưa xác định                         │
│                                                                     │
│ [12B-A] [Xem cặp còn thiếu] [Xem nguyên nhân] [← Báo cáo]         │
└─────────────────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 12A-M/C | Không có member áp dụng, không hiển thị tổng 0 VND |
| 12A-D | Hiển thị hai currency riêng, không cộng hoặc quy đổi |
| 12B-M | Member còn tồn tại nhưng giá trị thiếu |
| 12B-C | Coverage có mẫu dương, tử bằng 0 |
| 12B-D | Giữ member thiếu cùng cause, không suy Fee=500 |

#### WF-12B — Confirmed zero, J0 và signed sum bằng 0

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [12Z-1] GIÁ TRỊ ĐÃ XÁC NHẬN                         CLASS C        │
│                                                                     │
│         Giá trị thành viên                           0 VND         │
│         Tư cách                           Đủ căn cứ xác nhận       │
│         Member đủ                                      1           │
│         [Xem ghi nhận nguồn] [Xem chứng từ xác nhận]               │
├─────────────────────────────────────────────────────────────────────┤
│ [12Z-2] ĐIỀU CHỈNH KHÔNG PHÁT SINH                 W · KPI-10      │
│                                                                     │
│         Điều chỉnh phần đã xác minh                 0 VND          │
│         Số khoản thực phát sinh tại F1,F2              0           │
│         Cặp đủ chứng từ                           2/3              │
│                                                                     │
│         F1     EV-042/j.1   Xác nhận không phát sinh               │
│         F2     EV-043/j.1   Xác nhận không phát sinh               │
│         U1     Chưa đủ chứng từ                                    │
│                                                                     │
│         [Xem chứng từ J0] [Xem U1]                                 │
├─────────────────────────────────────────────────────────────────────┤
│ [12Z-3] TỔNG ĐIỀU CHỈNH CÓ DẤU                     CLASS C         │
│                                                                     │
│         Khoản thực thứ nhất                      +200 VND          │
│         Khoản thực thứ hai                       −200 VND          │
│         Tổng có dấu                                 0 VND          │
│         Số khoản thực                                   2          │
│                                                                     │
│         Có phát sinh hai khoản điều chỉnh.                          │
│         [Xem khoản thứ nhất] [Xem khoản thứ hai]                   │
└─────────────────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 12Z-1 | K08-10, member hợp lệ có số tiền bằng 0 và evidence |
| 12Z-2 | J0, không tạo financial item hoặc money contribution giả |
| 12Z-3 | Hai identity khoản, hai contribution thực, signed sum bằng 0 |

Tại 12Z-3, coverage theo cặp tiếp tục phụ thuộc bằng chứng về toàn bộ tập adjustment áp dụng. Hai contribution không tự xác định số cặp của mẫu coverage.

#### WF-12C — Partial monetary coverage trên W

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [12P-K] W · A-12 · 12/2026 · v1 · T 31/12/2026 23:59:59 +07       │
├─────────────────────────────────────────────────────────────────────┤
│ [12P-W] ! CÁC GIÁ TRỊ DƯỚI ĐÂY CHỈ THUỘC PHẦN ĐÃ XÁC MINH          │
├─────────────────────────────────────────────────────────────────────┤
│ [12P-T] Chỉ tiêu                 Giá trị     Đủ   Thiếu   Ngoài    │
│         Phí xác minh           2.000 VND      2      1       7     │
│         Điều chỉnh có dấu          0 VND      2      1       7     │
│         Số dư                      0 VND      2      1       7     │
│                                                                     │
│ [12P-C] Độ phủ theo cặp                                             │
│         Phí             2/3 · 66,67%                               │
│         Điều chỉnh      2/3 · 66,67%                               │
│         Số dư           2/3 · 66,67%                               │
├─────────────────────────────────────────────────────────────────────┤
│ [12P-D] Chi tiết                  Phí          J             r     │
│         F1                    1.000 VND       J0          0 VND    │
│         F2                    1.000 VND       J0          0 VND    │
│         U1                    Chưa rõ     Chưa rõ     Chưa rõ     │
│                                                                     │
│         Chưa xác định số khoản phí còn thiếu.                       │
│         Chưa có tổng đầy đủ cho toàn bộ các cặp áp dụng.          │
├─────────────────────────────────────────────────────────────────────┤
│ [12P-A] [Xem IT-027] [Xem IT-084] [Chứng từ J0] [Căn cứ thiếu U1] │
└─────────────────────────────────────────────────────────────────────┘
```

Các cột Đủ/Thiếu/Ngoài tại 12P-T thể hiện **coverage theo cặp/Unit của từng measure**. Contribution tiền của Fee vẫn theo economic item.

Căn cứ PACK L324–325, C L1219–1234,1258–1267.

| Variant | Region thực tế | Use |
|---|---|---|
| WF-12A, SC-07c | 12A-M/C/D | Miền tiền rỗng |
| WF-12A, SC-07b | 12B-M/C/D | Mọi member áp dụng đều thiếu |
| WF-12B | 12Z-1/2/3 | Confirmed zero, J0, signed sum zero |
| WF-12C | 12P-K/W/T/C/D/A | Partial monetary coverage |

**Đường kiểm hạn chế** · 11W → 12M → 12C/12W → 12A → 10P/10U → 10B. Chọn theo loại evidence. 12T là FINANCIAL_ITEM trong minh họa KPI-10. 12C kiểm UNIT của cặp. Các measure khác mở V12 theo grain tương ứng, không suy loại member từ vị trí bảng minh họa.

### Lựa chọn hình thức trực quan

| Hình thức | Phù hợp | Cần tránh |
|---|---|---|
| KPI card | Ba KPI chính, tử/mẫu rõ | Card chỉ có phần trăm |
| Bảng đối chiếu | Tiền, signed value, coverage | Trộn gross/net trong một tổng |
| Thanh ngang | Đếm Unit theo outcome hoặc Reason cùng grain | So độ dài giữa các mẫu khác nhau mà không ghi mẫu |
| Thanh phân đoạn | Phân bố các tập thực sự rời nhau | Dùng cho các Reason có thể đồng thời |
| Bảng P/A/V | Phân tích Reason và site | Cộng P, A, V thành tổng Unit |
| Hai cột I/P | Chi tiết một cặp | Ép nhóm 1:N thành cặp |
| Biểu đồ đường | Chỉ xem xét khi có series thời gian đồng nhất được phép | Ghép nhiều snapshot thành xu hướng |
| Pie/donut | Có thể dùng phụ cho partition đủ căn cứ | Ép ba tỷ lệ đã làm tròn thành 100% |
| Màu nền | Hỗ trợ nhận diện trạng thái | Truyền đạt bằng màu duy nhất |

### Minh họa lựa chọn chart

#### Phương án chart bổ sung cho W

```text
PHÂN BỐ KẾT QUẢ · 10 ĐƠN VỊ

Khớp trực tiếp       ████████   4
Đã giải thích        ████       2
Ngoại lệ xác nhận    ██         1
Chưa kết luận        ████       2
Ngoài phạm vi        ██         1

Trong 2 đơn vị chưa kết luận có 1 đơn vị chưa rõ phạm vi.
[Xem danh sách]
```

Biểu đồ biểu diễn số đếm Unit theo năm outcome. Số liệu từ PACK L315.

Khuyến nghị dùng biểu đồ thanh ngang này như lựa chọn bổ sung. Bảng số liệu vẫn phải truy cập được khi mất màu hoặc không sử dụng chart.

#### Kiểm tra phạm vi báo cáo chồng lấn

Khi có các báo cáo thuộc phạm vi có khả năng chồng lấn, Business Summary cung cấp khu vực **Đối chiếu phạm vi báo cáo** tại WF-11.

Khu vực này trình kết quả kiểm tra eligibility, membership và publication do C5 cung cấp qua committed view của C4.

| Thông tin | Nội dung bắt buộc |
|---|---|
| Report identity | Nhận diện riêng từng báo cáo |
| Scope declaration | Bản khai, phạm vi được phép sử dụng |
| Reporting period | Kỳ C của từng báo cáo |
| Cutoff | T và offset |
| Business version | Version nghiệp vụ từng bản |
| Snapshot | `s`, manifest và predecessor khi áp dụng |
| Population | Member của từng báo cáo theo grain |
| Intersection | Thành viên giao đã được chứng minh |
| Identity evidence | Chứng từ xác nhận cùng đối tượng/sự kiện |
| Version evidence | Tính tương thích của dữ kiện và chứng từ |
| Unresolved differences | Phần giao hoặc khác biệt chưa hòa giải |
| Eligibility | Có đủ căn cứ trình kết quả hợp nhất hay không |
| Publication | Quyền công bố và điều kiện bị hạn chế |
| Drill-down | Mở từng member, locator, claim và version |
| Reassessment | Căn cứ cần bổ sung trước khi đánh giá lại |

#### Hành vi

1. Trình riêng từng báo cáo và context của nó.
2. Cho phép xem bằng chứng đối chiếu do contract cung cấp.
3. Nếu đã chứng minh được tập thành viên và version phù hợp, trình kết quả hợp nhất đã được C5 xác định đủ điều kiện.
4. Nếu chưa đủ căn cứ, giữ riêng các báo cáo và ghi rõ nguyên nhân.
5. Không tự suy phần giao từ reference, cùng tên member hoặc cùng literal.
6. Không cộng trực tiếp numerator, denominator hoặc tổng tiền của các báo cáo có giao.
7. Không có nút tự động hợp nhất hoặc nút cho người dùng tự xác nhận hai member là một.
8. Điều kiện xét lại là có thêm căn cứ identity, version, membership hoặc hòa giải chi tiết được xử lý qua assessment phù hợp.

Căn cứ BR-E-06 L685, KPI L8–9, DD L179, B L211,931,946, C L606,1324,2045.

#### Ba trạng thái overlap bắt buộc

| Trường hợp | Presentation |
|---|---|
| Đã chứng minh phần giao | Hiện member giao, căn cứ, tập hợp đã loại lặp theo identity và chỉ tiêu hợp được phép |
| Chưa chứng minh phần giao | Hiện hai báo cáo riêng, nguyên nhân thiếu proof, B hợp chưa xác định |
| Khác version hoặc chi tiết chưa hòa giải | Hiện context từng bản, sự khác biệt và restriction, giữ riêng kết quả |

OQ-F-07 tiếp tục `OPEN`.


### Đối chiếu SC-16a/b/c

#### CASE-D2-R05 — SC-16a/v1

Theo PACK L82,150–151,156,223,376 và DQ L263:

| Bản khai | Locator thuộc bản khai | Member |
|---|---|---|
| a/v1 | I/2,I/3,P/2,P/3 | {S1,X1} |
| b/v1 | I/3,I/4,P/3,P/4 | {X1,U1} |

Cả hai báo cáo thuộc kỳ C tháng 12/2026, tại T của SC-16a/v1.

Mục `I3+P3.cross` xác nhận cùng đối tượng tại I/3 và P/3 của view, tương ứng I/4 và P/3 ở base, cùng sự kiện, dữ kiện và chứng từ cùng version.

Kiểm tra tập trong bộ nhớ:


```math
A\cap B=\{X1\}
```



```math
A\cup B=\{S1,X1,U1\}
```


| Member | a | b | Số lần trong tập hợp |
|---|---:|---:|---:|
| S1 | 1 | 0 | 1 |
| X1 | 1 | 1 | 1 |
| U1 | 0 | 1 | 1 |

Kết quả:


```math
B_{\text{hợp}}=\frac{1}{3}\approx33,33\%
```


Cách cộng trực tiếp hai báo cáo thành mẫu số 4 sẽ lặp X1. UI không trình kết quả sai đó như số liệu hợp lệ.

#### CASE-D2-R06 — SC-16b/v1

Theo PACK L82,152–153,224,377:

- a và b có bản khai riêng.
- Hai báo cáo có locator nhìn tương ứng.
- Chứng từ liên bản xác nhận cùng đối tượng đã bị rút.
- Chưa có xác nhận quan hệ giữa định danh cục bộ của hai phía báo cáo.

Presentation bắt buộc:

```text
[!] CHƯA ĐỦ CĂN CỨ HỢP NHẤT

Hai báo cáo có dữ liệu có thể giao nhau.
Chưa có bằng chứng xác nhận thành viên chung.

B hợp nhất              — Chưa xác định

[Xem báo cáo a] [Xem báo cáo b] [Xem căn cứ còn thiếu]
```

Không tự lập tập hợp dựa trên nhãn S1, X1 hoặc U1.

#### CASE-D2-R07 — SC-16c/v1 và v2

Theo PACK L57,82,154–155,157–158,225,378 và C L2188–2189.

| Thuộc tính | SC-16c/v1 | SC-16c/v2 |
|---|---|---|
| Thời điểm | t0 = 29/12/2026 23:59:59 +07 | t1 = 31/12/2026 23:59:59 +07 |
| Bản khai a | a/v1 | Vẫn a/v1 tại t0 |
| Bản khai b | b/v1 | b/v2 tại t1 |
| P/3 của b | Dữ kiện đã ghim v1 | `settled` thay `failed` |
| Chứng từ trạng thái P | Theo bản v1 | `P3.s` được thay tại b/v2 |
| Phiếu B cũ | Theo phạm vi bản trước | Không còn áp dụng cho trạng thái mới của b |
| Kết quả cần bảo toàn | Báo cáo theo bản đã ghim | Khác version, giữ riêng |
| Căn cứ | C S48 | C S49 |

**Giới hạn expected của v1:** S48 xác nhận đọc báo cáo theo bản đã ghim. Không đưa thay đổi `settled`, thao tác REPLACE/REMOVE hoặc kết luận khác version của v2 vào expected của v1. Không xác lập B hợp của v1 nếu không có proof tương ứng.

Với v2, cùng nhãn member chưa đủ căn cứ để hòa giải các dữ kiện thuộc a/v1 và b/v2. Giao diện phải cho xem từng bản và căn cứ thay đổi.

<a id="s18"></a>

## 18. KPI Presentation Register

C5 tính và công bố theo measure, C3 cung cấp đánh giá từng phần, C4 khóa đúng K/s. C6 chỉ trình bày. Mỗi dòng dưới đây đọc cùng điều kiện chung, bảng thành viên W, các tình huống biên và matrix B ở §28. Chỉ chuyển sang V14 với permission hiện hành. Tập đã lọc không đổi tử, mẫu, coverage hoặc quyền.

### Population và thuật ngữ

- Ω là toàn bộ Unit của báo cáo.
- I là tập Unit trong phạm vi.
- Q là tập chưa rõ phạm vi.
- O là tập ngoài phạm vi.
- S là RECONCILED.
- F là EXPLAINED.
- X là EXCEPTION.
- Uᵢ là INCONCLUSIVE trong I.
- Uq là INCONCLUSIVE trong Q.

Giữ:


```math
N_\Omega=S+F+X+U_i+U_q+O
```



```math
N_i=S+F+X+U_i
```


Tập I ở đây là tập Unit trong scope. Trong tên nguồn, I tiếp tục chỉ nguồn nội bộ.

### KPI presentation register

Các số minh họa dưới đây thuộc W theo PACK L311–327.

| KPI | Vị trí và nhãn | Population, phép đo và minh họa | Coverage, quyền và đường truy |
|---|---|---|---|
| 01 | V11.11P — Phân bố đơn vị | Ω=10, I/Q/O=8/1/1. S/F/X/Uᵢ/Uq/O=4/2/1/1/1/1 | 10/10 phân loại. Mở V06 theo tập |
| 02 | V11.11S — Khớp trực tiếp A | S/Nᵢ=4/8=50,00% | Đủ I, Q/O ngoài. V12→V07 |
| 03 | Card chính — Thành công B | (S+F)/Nᵢ=6/8=75,00% | Giữ cả X/Uᵢ trong mẫu. Hoãn toàn kỳ nếu thiếu nguồn. V12 |
| 04 | So sánh — Tập đã xác định C | (S+F)/(S+F+X)=6/7≈85,71% | U1,Q1,O1 ngoài mẫu. Ghi rõ KPI so sánh |
| 05 | Card chính — Ngoại lệ xác nhận | X/Nᵢ=1/8=12,50% | Một Unit X1, dù có ba mã. V08 |
| 06 | Card chính và bổ sung — Chưa kết luận | Uᵢ/Nᵢ=1/8=12,50%. Toàn Ω=2/10=20,00% | Hai mẫu riêng, Q báo riêng. V12→V08 |
| 07 | Panel — Phân bố lý do | P(c), A(c), V(c) theo từng tập | Confirmed 1/3/3, Review 3/5/5. V09→V10 |
| 08 | Bảng — Tiền theo nguồn | I gross 800.005, P gross 500.000, P actual net 297.500 VND | 8/8,5/5,3/3. Tách observed/verified. V12→V10 |
| 09 | Bảng — Chênh trực tiếp | ΣΔ=+5 VND, Σabs(Δ)=5 VND | 5 đủ, 0 thiếu, 5 ngoài. V12→V07 |
| 10 | Bảng — Phí và điều chỉnh | ΣFee=2.000 VND, ΣJ=0 VND phần đã xác minh | Mỗi measure 2/3 cặp. V12→item hoặc J0 |
| 11 | Bảng — Số dư cầu nối | Σr=0, Σabs(r)=0 VND phần đủ. Hai FULL, một thiếu | 2/3 cặp. V12→V07 |
| 12 | Bảng — Thời gian | Trong/ngoài/thiếu=7/1/0. H=8 | 8/8 cặp. Chi tiết mốc và selector |
| 13 | Cột độ phủ + panel riêng | n_đủ/(n_đủ+n_thiếu) theo từng measure | Tách từng grain. V12→cause, slot, DQ |

Tỷ lệ được nhân 100 khi trình bày theo phần trăm.

### Ba KPI chính — DEC-007 Option B

```text
┌──────────────────────┬──────────────────────┬────────────────────────┐
│ THÀNH CÔNG B         │ NGOẠI LỆ XÁC NHẬN    │ CHƯA KẾT LUẬN TRONG I │
│                      │                      │                        │
│        75,00%        │        12,50%        │         12,50%         │
│          6/8         │          1/8         │           1/8          │
│                      │                      │                        │
│ Khớp 4 + Giải thích 2│ 1 đơn vị xác nhận    │ 1 đơn vị cần thêm căn cứ│
└──────────────────────┴──────────────────────┴────────────────────────┘
```

Khi cùng population đủ điều kiện và mẫu dương:


```math
\frac{S+F}{N_i}+\frac{X}{N_i}+\frac{U_i}{N_i}=1
```


Đối chiếu bằng phân số gốc.

Không điều chỉnh một card để ép tổng hiển thị sau làm tròn thành 100%.

### KPI-07 — Reason distribution

Bảng có thể chuyển population.

```text
LÝ DO RÀ                      [Ngoại lệ xác nhận ▾]

Mã             Chính P     Có mã A     Vị trí V
S_DIFF               1            1            1
A_DIFF               0            1            1
T_OUT                0            1            1

Tổng lượt            1            3            3
Đơn vị phân biệt                                1
Đơn vị thiếu lý do chính                         0

[Mở các đơn vị và vị trí]
```

Trong Review Population của W, ba Unit cho tổng P/A/V=3/5/5.

Giữ riêng:

- P(c) theo số Unit mang primary.
- A(c) theo số Unit có code.
- V(c) theo vị trí phân biệt `(s,u,code,l)`.

SC-13 giữ A_VALUE với P/A/V=0/1/2. SC-14a giữ một vị trí cho F_MISSING dù cùng citation được dẫn lại.

### KPI-08 — RAW/ORIGINAL

Thông tin được chia thành hai lớp.

```text
TỔNG TIỀN THEO NGUỒN

[Quan sát]  [Đã xác minh nghiệp vụ]

Nguồn       Cơ sở         Tiền VND       Độ phủ
I           Gross          800.005         8/8
P           Gross          500.000         5/5
P           Actual Net     297.500         3/3
```

Khi mở một member:

```text
Ghi nhận nguồn
    Đại diện được sử dụng      ORIGINAL hoặc RAW đủ căn cứ
    Bằng chứng nhận diện       [Xem]
    Các lần nhận liên quan     [Xem tất cả]
    Tư cách quan sát           <C5>
    Tư cách nghiệp vụ          <C5>
    Phần bị loại/thiếu         <C5>
```

Bảo toàn các nguyên tắc:

1. `36.member_kind` xác định grain logic của measure.
2. `33.kind` xác định endpoint thực.
3. `37.h` tham chiếu member tương ứng trong `s`.
4. ORIGINAL và RAW có thể đại diện cùng một ghi nhận.
5. RAW chỉ trở thành đại diện khi được chứng minh độc lập.
6. C5 kiểm alias trước tổng hợp.
7. Khi đã resolve cùng gốc, giữ RAW làm evidence và chỉ góp một lần.
8. Chưa đủ căn cứ về identity thì giữ GAP hoặc phần hạn chế tương ứng.

Không mở rộng `member_kind`.

### KPI-10 — Money contribution và coverage

| Đối tượng | Grain | Vị trí trình bày |
|---|---|---|
| Phí đủ điều kiện | FINANCIAL_ITEM | Khoản đóng góp |
| Điều chỉnh thực phát sinh | FINANCIAL_ITEM | Khoản đóng góp |
| Coverage phí | UNIT của cặp áp dụng | Độ phủ |
| Coverage adjustment | UNIT của cặp áp dụng | Độ phủ |
| J0 | Assessment có chứng từ | Điều chỉnh và căn cứ |
| Số khoản chưa biết | Chưa xác định | Cảnh báo |

#### Phân biệt J0 và khoản thực

| Tình huống | Kết quả trình bày |
|---|---|
| J0 có chứng từ | 0 VND phần đã xác minh, không có item phát sinh |
| Hai khoản +200 và −200 | Tổng 0 VND, hai item thực |
| Không có khoản và chưa có proof J0 | Chưa xác định |
| Adjustment ngoài miền | Không áp dụng |
| Claim mâu thuẫn | Chưa xác định phần tranh chấp |
| Fee thiếu, J0 đủ | Giữ J0, Fee và residual còn mở |

#### Physical FK và business dependency

Phần chi tiết kỹ thuật cho phép truy:

| Nội dung | Căn cứ |
|---|---|
| Claim membership | F17.1–2, F42.1–2 |
| CLAIM endpoint | F33.14 |
| DIMENSION endpoint | F33.6 |
| UNIT endpoint | F33.5 |
| PAIR_QUANTITY endpoint | F33.15 |
| METRIC endpoint | F33.17 |
| Basis target/input | F34.1 và F34.2 |
| Contribution → metric/member | F37.1 và F37.2 |

Đường nghiệp vụ của J0:

```text
Claim có thẩm quyền
    → Usage theo purpose và selector
    → Assessment điều chỉnh cấp cặp
    → Pair quantity hoặc metric phù hợp
    → Coverage theo UNIT
```

Đường này sử dụng quan hệ và endpoint đã có. Không khai báo FK mới, không tạo `28.financial_item` hoặc `37` money member giả.

Căn cứ C L568–581,866–878,1213–1234 và B L455–456,507–512,522–523.

### KPI-11 — Residual

```text
SỐ DƯ CẦU NỐI · W

Số dư có dấu                         0 VND (*)
Tổng độ lớn số dư                    0 VND (*)

Giải thích đầy đủ                        2
Giải thích một phần                      0
Chưa giải thích được                     0
Thiếu bằng chứng                         1

Độ phủ                                  2/3
(*) Chỉ trên phần đủ căn cứ.
```

Giữ U1 trong tập thiếu. Không cộng Δ và residual thành một chỉ tiêu tổn thất.

### KPI-12 — Timing

```text
THỜI GIAN THANH TOÁN

Trong ngưỡng           7 cặp
Ngoài ngưỡng           1 cặp
Thiếu căn cứ           0 cặp
Cặp so được H          8 cặp

Trung bình có dấu     +21.600,125 giây
Trung bình độ lớn      21.600,125 giây
Độ lớn lớn nhất       172.801 giây

[Xem cặp ngoài ngưỡng]
```

Giữ `ΣΔt/H`, `Σabs(Δt)/H` và `max abs(Δt)` khi H dương. H=0 thì giữ các count, chưa xác định trung bình và max.

### KPI-13 — Coverage

| Measure của W | Đủ | Thiếu | Ngoài | Coverage |
|---|---:|---:|---:|---:|
| Biên nhận nguồn | 2 | 0 | 0 | 2/2 |
| Chênh tiền trực tiếp | 5 | 0 | 5 | 5/5 |
| Phí | 2 | 1 | 7 | 2/3 |
| Điều chỉnh | 2 | 1 | 7 | 2/3 |
| Residual | 2 | 1 | 7 | 2/3 |
| Timing | 8 | 0 | 2 | 8/8 |

Không cộng các mẫu số giữa những grain khác nhau.

Một member thiếu có thể có nhiều nguyên nhân. Member vẫn được tính một lần trong mẫu thiếu của measure tương ứng.

#### Monetary applicability và trạng thái giá trị

Trước khi trình một tổng tiền, UI phải nhận diện được:

- Measure và population.
- Grain của contribution.
- Grain của coverage.
- Currency, đơn vị, chiều và gross/net.
- Số member đủ, thiếu và ngoài miền nếu xác định được.
- Tư cách observed hoặc verified.
- Quyền công bố và phần bị hoãn.
- Căn cứ của giá trị 0 nếu có.

##### Monetary presentation matrix

| Case | Nhãn tiếng Việt | Giá trị | Population và count | Coverage |
|---|---|---|---|---|
| R08 | Không có đối tượng áp dụng | `— Tập áp dụng rỗng` | SC-07c, KPI-09 trực tiếp VND, 0 cặp áp dụng, 1 ngoài | 0/0, không thể tính |
| R09 | Chưa đủ căn cứ tính tổng | `— Chưa xác định` | SC-07b, KPI-11, 1 cặp áp dụng, 0 đủ, 1 thiếu | 0/1, 0,00% |
| R10 | Giá trị 0 đã xác nhận | `0 VND` | Một member có giá trị 0 được chứng minh | Member đủ theo bằng chứng |
| R11 | Xác nhận không phát sinh điều chỉnh | `0 VND` phần đủ | W F1,F2 có J0, 0 khoản J thực phát sinh trong phần đủ | 2/3 cặp của W |
| R12 | Tổng có dấu bằng 0 | `0 VND` | Hai khoản thực +200 và −200 VND | Theo cặp và proof của từng measure |
| R13 | Tổng trên phần đã xác minh | Fee 2.000, J 0, r 0 VND | W, F1/F2 đủ và U1 còn thiếu | Mỗi measure 2/3 cặp |

##### Publication, drill-down và export

| Case | Permission và nguyên nhân | Drill-down | Điều kiện xuất | Không được suy |
|---|---|---|---|---|
| R08 | Δ trực tiếp VND ngoài miền do khác currency | I/2 100 USD, P/2 100 VND, phiếu M | Xuất trạng thái, count và exclusion nếu được phép | Tổng bằng 0 hoặc có tỷ giá hợp lệ |
| R09 | Không đủ F/J để xác định r | Cặp 0397, missing cause và hồ sơ cần bổ sung | Xuất trạng thái thiếu, không điền số tiền giả | Fee=500, r=0 hoặc xóa member |
| R10 | Giá trị 0 có evidence đủ điều kiện | Member, raw và chứng từ xác nhận | Xuất 0 VND khi đủ permission | Mọi unknown đều bằng 0 |
| R11 | J0 chứng minh không phát sinh trên phần đủ | EV-042/j.1, EV-043/j.1 | Xuất 0 VND với nhãn phần đủ và coverage | Có financial item giả hoặc U1 đã đủ |
| R12 | Tổng signed hợp lệ khi từng khoản đủ tư cách | Hai item và hai contribution riêng | Xuất tổng kèm hai khoản và dấu nếu được phép | J0 hoặc không có giao dịch |
| R13 | Chỉ đủ 2/3 cặp, U1 thiếu | F1,F2,U1 và từng cause | Xuất phần đủ với restriction | Tổng toàn bộ population hoặc số khoản thiếu bằng 1 |

#### Lưu ý về cấp bằng chứng

- R08 sử dụng SC-07c để minh họa miền **KPI-09 so trực tiếp VND**. Không suy các measure độc lập khác cũng rỗng.
- R09 sử dụng SC-07b để kiểm phần residual của cặp cần cầu nối. Tỷ lệ coverage 0/1 được suy theo công thức đã duyệt và population của ca.
- R10 dùng K08-10 của C.4 như đối chứng conceptual cho source money bằng 0 đã chứng minh. W S1 bổ sung minh họa frozen cho Δ bằng 0.
- R11 và R13 có căn cứ frozen trực tiếp trong W.
- R12 sử dụng đối chứng conceptual tại C L873.

#### Điều kiện phân biệt các loại zero

| Kiểm tra | Giá trị 0 đã xác nhận | J0 | Tổng signed 0 do bù trừ |
|---|---|---|---|
| Có member tiền thực | Có khi grain yêu cầu | Không có adjustment phát sinh | Hai khoản thực trong minh họa |
| Có căn cứ | Có | Có | Có cho từng khoản |
| Có thể hiển thị 0 VND | Có | Có trên phần đủ | Có trên phần đủ |
| Cho phép tạo item giả | Không | Không | Không |
| Đối tượng cần truy | Member và evidence | Claim J0, assessment và UNIT coverage | Từng item/contribution |
| Có thể suy không có giao dịch | Không | Không | Không |

Giữ nguyên định nghĩa FINANCIAL_ITEM, UNIT, endpoint, selector và contribution của B.4/C.4.

### CF-004D-03 — U09, reporting semantics

#### Ba trạng thái có thể bị nhầm

```text
┌──────────────────────┬──────────────────────┬────────────────────────┐
│ SC-05/v1             │ SC-15a/v1            │ SC-15b/v1              │
│                      │                      │                        │
│ THÀNH CÔNG B         │ THÀNH CÔNG B         │ THÀNH CÔNG B TOÀN KỲ  │
│                      │                      │                        │
│       0,00%          │         —            │     HOÃN CÔNG BỐ       │
│         0/1          │        0/0           │                        │
│                      │                      │  Thiếu nguồn đối tác P │
│ Có một đơn vị        │ Không thể tính       │  Nguồn đã nhận 1/2    │
│ trong mẫu.           │ Kỳ rỗng đã xác nhận. │                        │
│                      │                      │                        │
│ [Xem thành viên]     │ [Xem xác nhận]       │ [Xem phần đã nhận]     │
└──────────────────────┴──────────────────────┴────────────────────────┘
```

#### SC-17a — Rounding

```text
THÀNH CÔNG        NGOẠI LỆ         CHƯA KẾT LUẬN
   33,33%            33,33%             33,33%
     1/3               1/3                1/3

Tổng theo phân số gốc                    100%
Tổng các tỷ lệ đang hiển thị           99,99%

[i] Chênh lệch hiển thị do làm tròn từng tỷ lệ.
```

#### SC-17b — Midpoint

```text
Tỷ lệ chính xác                1/32 = 3,125%

[!] Chưa có quy ước xử lý điểm giữa khi làm tròn.
    Tạm hoãn giá trị hiển thị hai chữ số thập phân.
    OQ-F-09 · OPEN
```

Không tự chọn 3,12% hoặc 3,13%.

Căn cứ PACK L346,374–375,379–380 và C L1295–1312.

### Context W

Căn cứ PACK L14, L245–327.

```text
Dataset       DS-01
Scenario      SC-00
Version       v1
Scope         A-12
Period C      12/2026
T             2026-12-31T23:59:59+07:00
Receipt       I và P
Predecessor   Không có
```

Tập thành viên:

```text
S  = {S1,S2,S3,S4}
F  = {F1,F2}
X  = {X1}
Ui = {U1}
Q  = {Q1}
O  = {O1}

I  = S ∪ F ∪ X ∪ Ui
Ω  = I ∪ Q ∪ O

D  = S ∪ X
N  = F ∪ Ui
L  = I
```

### Member ledger đối chiếu độc lập

Đã lấy locator từ PACK L249–258, đối chiếu transaction ID với hai CSV và bảng thành viên C L1240–1249.

| Unit | I/P locator | Reference | I amount | P amount | Δ hoặc r | Δt | Outcome |
|---|---|---|---:|---:|---|---:|---|
| S1 | 2/5 | `0012` | 100000 | 100000 | Δ=0 | 0 | S |
| S2 | 5/9 | `8451` | 100000 | 100000 | Δ=0 | 0 | S |
| S3 | 7/2 | `␠6204␠` | 100000 | 100000 | Δ=0 | 0 | S |
| S4 | 9/6 | `0539` | 100000 | 100000 | Δ=0 | 0 | S |
| F1 | 3/8 | `5738` | 100000 | 99000 | r=0 | 0 | F |
| F2 | 8/7 | `7185` | 100000 | 99000 | r=0 | 0 | F |
| X1 | 4/3 | `0264` | 100005 | 100000 | Δ=+5 | +172801 | X |
| U1 | 6/4 | `0397` | 100000 | 99500 | r chưa biết | 0 | Uᵢ |
| Q1 | 10/— | `6894` | `10O000` | — | NA | NA | Uq |
| O1 | —/10 | `6931` | — | 300000 | NA | NA | O |

Số tiền trong bảng dùng VND khi hợp lệ. `10O000` là raw literal lỗi.

Kết quả:

- Đúng 10/10 bộ locator.
- 8/8 cặp có reference giống nguyên văn trên hai CSV.
- 18/18 occurrence có đường về nguồn gốc theo PACK.
- 16 occurrence đã gán Candidate.
- 2 occurrence chưa gán thuộc nhánh scope riêng.

Ký hiệu `␠` tại S3 chỉ dùng để quan sát.

### KPI register — công thức, population và expected

Authority chung là DEC-007, BR-E-01–07, KPI Dictionary, C L1161–1188 và PACK L311–327.

| KPI | Câu hỏi / Grain | Formula và contribution | Expected W | Coverage / Exclusion |
|---|---|---|---|---|
| 01 | Có bao nhiêu Unit? | Distinct `(s,u)` theo partition | Ω=10, I/Q/O=8/1/1, S/F/X/Uᵢ/Uq/O=4/2/1/1/1/1 | 10/10 |
| 02 | Bao nhiêu khớp trực tiếp? | 100×S/I | 4/8=50% | I đủ 8, loại Q/O |
| 03 | Bao nhiêu thành công? | 100×(S+F)/I | 6/8=75% | 8/8, giữ X/Uᵢ ở mẫu |
| 04 | Bao nhiêu trong số đã xác định? | 100×(S+F)/(S+F+X) | 6/7≈85,71% | 7/7, loại Uᵢ/Q/O |
| 05 | Tỷ lệ ngoại lệ? | 100×X/I | 1/8=12,50% | 8/8, một X1 |
| 06 | Tỷ lệ chưa kết luận? | 100×Uᵢ/I và 100×(Uᵢ+Q)/Ω | 1/8=12,50%, 2/10=20% | Hai population riêng |
| 07 | Có bao nhiêu Unit/mã/site? | P(c), A(c), V(c) | Confirmed 1/3/3, Review 3/5/5 | Primary 1/1 và 3/3 |
| 08 | Tổng tiền từng phía/cơ sở? | Tổng từng ghi nhận có identity | I gross 800005, P gross 500000, P net 297500 | 8/8,5/5,3/3 |
| 09 | Sai lệch trực tiếp bao nhiêu? | ΣΔ, Σabs(Δ) | +5 và 5 VND | D đủ 5/5 |
| 10 | Phí và điều chỉnh đã chứng minh? | ΣFee, ΣJ tách riêng | 2000 và 0 VND phần đủ | Mỗi measure 2/3 cặp |
| 11 | Residual được giải thích đến đâu? | Σr, Σabs(r), classification | 0 và 0 VND phần đủ | F/N=2/3 |
| 12 | Độ lệch thời gian? | Counts, ΣΔt, Σabs, mean, max | 7/1/0, H=8, 172801 giây | 8/8 |
| 13 | Độ đủ từng đại lượng? | Đủ/(đủ+thiếu) | 2/2,5/5,2/3,2/3,2/3,8/8 | Theo grain từng measure |

### KPI-01–06 — kiểm population

Các tỷ lệ được đối lại bằng phân số nguyên:

```text
NΩ = 4 + 2 + 1 + 1 + 1 + 1 = 10
Ni = 4 + 2 + 1 + 1 = 8

A = 4/8
B = (4+2)/8
C = (4+2)/(4+2+1)

X/I  = 1/8
Ui/I = 1/8

B + X/I + Ui/I
= 6/8 + 1/8 + 1/8
= 8/8
```

Kiểm đối chứng:

- B không được đổi thành 6/7.
- C không được thay B trên KPI card chính.
- Uq nằm trong tỷ lệ bổ sung toàn Ω.
- O1 vẫn thuộc mẫu Ω của tỷ lệ bổ sung.
- Không dùng 18 occurrence làm 18 Unit.

**Result: PASS.**

### KPI-07 — kiểm code và site

Căn cứ PACK L277–292.

| Unit | Reason | Site | Role |
|---|---|---|---|
| X1 | S_DIFF | check-status | Primary |
| X1 | A_DIFF | check-amount | Additional |
| X1 | T_OUT | check-time | Additional |
| U1 | F_MISSING | EV-081/r.1 | Primary |
| Q1 | A_VALUE | I/10.amount | Primary |

Đã tính lại ba vector theo từng quần thể.

| Reason | Confirmed P | A | V | Review P | A | V |
|---|---:|---:|---:|---:|---:|---:|
| S_DIFF | 1 | 1 | 1 | 1 | 1 | 1 |
| A_DIFF | 0 | 1 | 1 | 0 | 1 | 1 |
| T_OUT | 0 | 1 | 1 | 0 | 1 | 1 |
| F_MISSING | 0 | 0 | 0 | 1 | 1 | 1 |
| A_VALUE | 0 | 0 | 0 | 1 | 1 | 1 |
| 16 mã còn lại | 0 | 0 | 0 | 0 | 0 | 0 |
| **Tổng** | **1** | **3** | **3** | **3** | **5** | **5** |

Kết quả khớp C L1255–1256.

WF-11/WF-12 hỗ trợ xem từng population. WF-08/09 cho phép xem lại Unit và vị trí. WF-10 lần tới từng citation.

**Result: PASS.**

### KPI-08–11 — đối chiếu số tiền

Sử dụng số nguyên chính xác trong bộ nhớ.

#### KPI-08

```text
I gross:
I/2–9
= 7 × 100000 + 100005
= 800005 VND

P gross:
P/2,3,5,6,9
= 5 × 100000
= 500000 VND

P actual net:
P/4,7,8
= 99500 + 99000 + 99000
= 297500 VND
```

I/10 là literal invalid và còn câu hỏi phạm vi.

P/10 là tổng lô 300000 VND, được trình riêng ngoài tổng giao dịch.

Observed và verified của ba miền có cùng tổng trong W nhờ G/L/X/M. Hai nhãn và điều kiện bằng chứng vẫn độc lập.

#### KPI-09

```text
D = {S1,S2,S3,S4,X1}

Δ = {0,0,0,0,+5}

ΣΔ      = +5 VND
Σabs(Δ) = 5 VND
```

#### KPI-10

| Unit | Item / Evidence | Fee | Adjustment |
|---|---|---:|---|
| F1 | IT-027, EV-040, EV-042 | 1000 | J0 |
| F2 | IT-084, EV-041, EV-043 | 1000 | J0 |
| U1 | EV-081 | Thiếu | Chưa xác nhận |

```text
Verified Fee = 1000 + 1000 = 2000 VND
Verified J   = 0 + 0 = 0 VND
```

Hai tổng trên chỉ sử dụng phần đủ căn cứ.

#### KPI-11

```text
F1 r = 100000 − 1000 + 0 − 99000 = 0
F2 r = 100000 − 1000 + 0 − 99000 = 0
```

| Classification | Count |
|---|---:|
| FULLY_EXPLAINED | 2 |
| PARTIALLY_EXPLAINED | 0 |
| UNEXPLAINED | 0 |
| INSUFFICIENT_EVIDENCE | 1 |

Residual của U1 không được suy từ khoảng cách 500 VND.

**KPI-08–11 result: PASS.**

### KPI-12 — Timing

Đã đối hai timestamp có offset tại từng cặp W.

| Member | Δt, giây |
|---|---:|
| S1 | 0 |
| S2 | 0 |
| S3 | 0 |
| S4 | 0 |
| F1 | 0 |
| F2 | 0 |
| X1 | +172801 |
| U1 | 0 |

X1:

```text
I/4 = 2026-12-04T10:00:00+07:00
P/3 = 2026-12-06T10:00:01+07:00

Δt = 2 × 86400 + 1
   = +172801 giây
```

| Measure | Kết quả |
|---|---:|
| Trong ngưỡng | 7 |
| Ngoài ngưỡng | 1 |
| Thiếu mốc trong miền | 0 |
| H | 8 |
| ΣΔt | 172801 |
| Σabs(Δt) | 172801 |
| Trung bình có dấu | 21600,125 |
| Trung bình độ lớn | 21600,125 |
| Max abs | 172801 |

Giữ phân số `172801/8`. Không làm tròn trước phép kiểm biên.

**Result: PASS.**

### KPI-13 — Coverage

| Measure | Đủ | Thiếu | Ngoài | Coverage |
|---|---:|---:|---:|---|
| Receipt | 2 | 0 | 0 | 2/2 |
| Direct Δ | 5 | 0 | 5 | 5/5 |
| Fee | 2 | 1 | 7 | 2/3 |
| Adjustment | 2 | 1 | 7 | 2/3 |
| Residual | 2 | 1 | 7 | 2/3 |
| Timing | 8 | 0 | 2 | 8/8 |

Đã đối C L1260–1265.

Không cộng các mẫu coverage thành một tỷ lệ chung.

### Grain và selector chi tiết của V12

Căn cứ C L1177–1188.

| KPI | Member/endpoint áp dụng | Detail được kiểm |
|---|---|---|
| 01–06 | UNIT hoặc OUTCOME theo định nghĩa | Population, distinct Unit, numerator/denominator |
| 07 primary | REASON hoặc UNIT | Primary theo Unit |
| 07 any | REASON | `(s,u,code)` |
| 07 site | REASON_POSITION | `(s,u,code,l)` |
| 08 | ORIGINAL hoặc RAW đủ proof, UNIT khi measure là cặp | Identity và representation |
| 09 | UNIT pair hoặc PAIR_QUANTITY | Signed/absolute quantity |
| 10 money | FINANCIAL_ITEM | Một khoản một contribution |
| 10 coverage | UNIT pair | Distinct pair |
| 11 | Pair/PAIR_QUANTITY | Residual đủ căn cứ |
| 12 | Pair/PAIR_QUANTITY | Duration và H |
| 13 | Member của population đang đo | Đủ, thiếu, ngoài đúng grain |

WF-12 chính sử dụng:

- 12M cho giá trị và permission.
- 12F phân biệt khoản và coverage trong ví dụ KPI-10.
- 12T cho financial item của ví dụ.
- 12C cho coverage theo cặp của ví dụ.
- 12W cho missing cause và giới hạn.
- 12A cho drill-down và return.

### K08-01–12

Căn cứ C L1194–1211, B §17.3–17.4.

| Case | Điều kiện và đối chứng | Expected | Observed design control | Class | Result |
|---|---|---|---|---|---|
| K08-01 | G/L và giá trị hợp lệ, W | Một Original | 11T/R→12A→10O, kiểm identity | A/B | PASS |
| K08-02 | RAW được chứng minh độc lập | Một member RAW có proof | Hiển thị loại đại diện và căn cứ | A/C | PASS |
| K08-03 | Nhiều occurrence cùng gốc, SC-03a | Một member, nhiều locator | 10O/A/P giữ hai lần nhận | A/B | PASS |
| K08-04 | RAW và ORIGINAL cùng representation | Một giá trị | Loại alias khỏi summation, giữ raw evidence | A/C | PASS |
| K08-05 | Cùng gốc, 100000/120000 tranh chấp | Hoãn representative | Hai quan sát có nhãn, 12W | A/C | PASS |
| K08-06 | Thiếu identity | Chưa biết member | Raw và GAP, không tạo money member | A/C | PASS |
| K08-07 | Duplicate chưa phân xử | Giữ phần có căn cứ | ST11, 10O, hạn chế verified | A/B | PASS |
| K08-08 | X xác nhận ghi thừa | Observed riêng theo tư cách | Không mặc định đưa cả hai vào verified | A/B/C | PASS |
| K08-09 | Member biết, tiền invalid | Một missing member | 37 missing, 38 cause, giữ raw | A/C | PASS |
| K08-10 | Giá trị 0 được xác nhận | M2 `"0"` và coverage đủ | WF-12B, confirmed zero | A/C | PASS |
| K08-11 | Measure theo cặp | UNIT loại pair | 12M ghi đúng population | A/C | PASS |
| K08-12 | Đối tượng ngoài miền | Outside | P/10 và nhãn tổng lô riêng | A/B | PASS |

#### Đối chứng alias

Hai representation:

```text
RAW(v1) → ORIGINAL(o1)
RAW(v2) → ORIGINAL(o1)
```

Khi cùng gốc đã được resolve và nguyên vẹn:

- Observed/verified measure sử dụng một representative hợp lệ.
- Hai occurrence vẫn tồn tại.
- Không tăng coverage thành 2 chỉ vì có hai locator.

Nếu `v1.amount=100000` và `v2.amount=120000` chưa phân xử:

- Giữ hai observed facts có locator.
- Không công bố 220000.
- Không tự chọn 100000 hoặc 120000 làm representative.

B L855–861.

### K10-01–10

Căn cứ C L1213–1224.

| Case | Điều kiện | Expected contribution | Pair coverage / publication | Class | Result |
|---|---|---|---|---|---|
| K10-01 | Một J hợp lệ | Một FINANCIAL_ITEM | Đủ nếu tập J đầy đủ | A/C | PASS |
| K10-02 | Nhiều J độc lập | Mỗi khoản một contribution | Một cặp mỗi measure | A/C | PASS |
| K10-03 | Nhiều claim cùng J | Một item, nhiều usage | Không nhân số khoản | A/C | PASS |
| K10-04 | Hai J khác identity cùng số tiền | Hai contribution | Không deduplicate theo tiền | A/C | PASS |
| K10-05 | J0 có chứng từ | Không tạo khoản | UNIT đủ J, tổng phần đủ bằng 0 | A/B | PASS |
| K10-06 | Không item, thiếu J0 | Chưa biết số khoản | UNIT thiếu J | A/B | PASS |
| K10-07 | J không áp dụng | Không có contribution | Outside | A/C | PASS |
| K10-08 | Claim J mâu thuẫn | Giữ tranh chấp | Hoãn J liên quan | A/B | PASS |
| K10-09 | Fee đủ, J thiếu | Fee được sử dụng độc lập | J/r mở | A/B | PASS |
| K10-10 | J đủ, Fee thiếu | Giữ J hoặc J0 có proof | Fee/r mở | A/B | PASS |

### Monetary distinctions

| Tình huống | Item thực | Money contribution | Coverage | Cách hiểu |
|---|---:|---:|---|---|
| Confirmed zero nguồn | Theo identity thực | 0 VND hợp lệ | Đủ | Đã xác nhận |
| J0 có chứng từ | 0 | Không tạo giả | Cặp đủ | Không phát sinh adjustment |
| Thiếu J0 | Chưa biết | Chưa xác định | Cặp thiếu | Thiếu bằng chứng |
| Hai khoản +200/−200 | 2 | 2 | Theo proof | Tổng signed 0 |
| Miền tiền rỗng | 0 applicable | Không tổng hợp | 0/0 | Không áp dụng |
| Tất cả member thiếu | Có applicable | Chưa xác định | 0/n | Thiếu căn cứ |
| W Fee/J/r | Theo từng measure | Phần đủ | 2/3 | Partial |

Không mở rộng `member_kind`.

Không tạo endpoint hoặc contribution mới cho J0.

<a id="s19"></a>

## 19. UI State and Action Matrix

### Sơ đồ chuyển trạng thái

```mermaid
stateDiagram-v2
    [*] --> Empty
    Empty --> Context
    Context --> Preview
    Preview --> Intake: Xác nhận
    Intake --> Pending: Thiếu căn cứ
    Pending --> Intake: Bổ sung hợp lệ
    Intake --> Receipt: TX1 xác nhận
    Receipt --> Processing: Xác nhận đánh giá
    Processing --> Failed: Gián đoạn
    Failed --> Recovery: Tra trạng thái
    Recovery --> Processing: Retry an toàn
    Recovery --> Committed: Đã chốt trước mất phản hồi
    Processing --> Committed: TX3 và TX4
    Committed --> Historical: Mở bản cũ
    Historical --> Committed: Chọn bản
    Committed --> NewAssessment: Xác nhận đánh giá mới
    NewAssessment --> Processing
```

**Mô tả thay thế:** Nhập và đánh giá sử dụng hai xác nhận khác nhau. Sau tiếp nhận, processing có thể hoàn tất hoặc cần phục hồi. Việc tra lại có thể phát hiện kết quả đã được chốt. Đánh giá mới luôn dùng identity và version phù hợp.

Các trạng thái thiếu, invalid, hold, disputed, partial và publication restriction là các trạng thái có thể cùng tồn tại với tiến trình trên.

| State | Nhãn và thông tin phải hiện | Owner | Action khả dụng có điều kiện | Chặn và recovery |
|---|---|---|---|---|
| ST-01 | Chưa chọn dữ liệu | C6 | L,V,P,H,B | Không hiện KPI giả. Chọn context |
| ST-02 | Thiếu thông tin phạm vi | C4/C6 | L,V,P,H,D,B | Chưa gửi gói thiếu binding bắt buộc |
| ST-03 | Đang xem trước | C6 | L,P,N,H,D,B | N cần xác nhận payload |
| ST-04 | Đang tiếp nhận | C1/C4 | L,H,D,B | Không tự gửi lại |
| ST-05 | Biên nhận đã xác nhận | C1/C4 | L,FQS,V,P,H,D,B | Kiểm inventory, mở ý định đánh giá riêng |
| ST-06 | Đã giữ dữ liệu, chờ xác minh | C1/C4 | L,P,H,D,B | Chưa xác nhận receipt, bổ sung proof đúng binding |
| ST-07 | Thiếu nguồn bắt buộc | C1/C2/C5 | L,FQS,V,P,H,D,B,X | Hoãn toàn kỳ, chỉ xuất phần được phép |
| ST-08 | Chỉ có header | C1/C4 | L,FQS,V,P,H,D,B | Cần bằng chứng kỳ rỗng |
| ST-09 | Dữ liệu gốc không hợp lệ | C1–C3 | L,FQS,V,P,H,D,B | Giữ raw và locator, hạn chế phần ảnh hưởng |
| ST-10 | **Chưa gán ứng viên** · Trình disposition thực tế, lý do, locator, owner, bằng chứng và ảnh hưởng theo contract | C2/C4 | L,FQS,V,P,H,D,B,X | Không tự sinh Candidate, Unit, Outcome hoặc Reason. HELD giữ điều kiện xét lại. OUTSIDE giữ căn cứ ngoài tập ứng viên. Chỉ xuất phần được phép. |
| ST-11 | Chứng từ thiếu hoặc tranh chấp | C2/C3 | L,FQS,V,P,H,D,B,X | Giữ claim, rút kết luận phụ thuộc |
| ST-12 | Đang xử lý, chưa chốt | C4 | L,H,D,B | Không đọc draft như kết quả |
| ST-13 | Xử lý gián đoạn | C4 | L,V,H,D,B | Tra trạng thái và điểm dừng |
| ST-14 | Có thể thử lại an toàn | C4 | L,Y,H,D,B | Y cần xác nhận và recheck |
| ST-15 | Bản đã chốt | C4 | L,FQS,V,A,H,D,B,X | Tuân thủ restriction thực tế |
| ST-16 | Bản lịch sử | C4 | L,FQS,V,A,H,D,B,X | Không sửa bản cũ. A tạo đánh giá riêng |
| ST-17 | Độ phủ một phần | C5 | L,FQS,V,A,H,D,B,X | Duy trì nhãn phần đủ |
| ST-18 | Hoãn một chỉ tiêu | C5 | L,FQS,V,A,H,D,B,X | X loại phần giá trị không được phép |
| ST-19 | Hoãn công bố toàn kỳ | C5 | L,FQS,V,A,H,D,B,X | Chỉ phần quan sát phù hợp |
| ST-20 | Kỳ rỗng đã xác nhận | C5 | L,FQS,V,A,H,D,B,X | Count 0, tỷ lệ chưa xác định |
| ST-21 | Không có kết quả theo bộ lọc | C6 | L,FQS,V,H,D,B | Bỏ lọc, giữ population chính thức |
| ST-22 | Ngữ cảnh không còn hợp lệ | C4/C6 | L,V,H,B | Chặn ghi hoặc xuất sai bản, chọn lại |
| ST-23 | Giới hạn xuất | C4/C6, theo C5 | L,FQS,V,H,D,B,X | Chỉ xuất phạm vi được phép hoặc hủy |

Các action liệt kê là khả năng tại view tương ứng khi có đủ điều kiện. Không suy mọi action đều được phép cho mọi đối tượng trên view.

Ví dụ ST-09 có thể cùng tồn tại với ST-15. Khi đó chỉ phần kết quả committed đủ căn cứ mới có thể được đọc hoặc xuất. Raw invalid vẫn giữ giới hạn riêng.

### Trình bày hành động chính

| Tình huống | Primary action | Secondary action |
|---|---|---|
| Chưa có dữ liệu | Bắt đầu tiếp nhận | Mở bản đã có |
| Preview | Tiếp tục xác nhận | Hủy |
| Đang tiếp nhận | Tra trạng thái | Xem gói |
| Receipt đủ | Kiểm tra nguồn | Xem biên nhận |
| Đủ điều kiện lập đánh giá | Xác nhận lập đánh giá | Xem bộ đầu vào |
| Failure chưa rõ | Tra lại trạng thái | Mở bản đã chốt trước |
| Retry an toàn | Xác nhận thử lại | Xem lỗi |
| Committed | Xem kết quả | Xem báo cáo |
| Withheld | Xem nguyên nhân | Xem phần được phép |
| Historical | Mở bản đã chọn | Xem căn cứ thay đổi |
| Export restriction | Xem phần được phép | Hủy |

#### ST-10 — Presentation variants

ST-10 áp dụng cho occurrence đã xác định biên và chưa gán Candidate trong snapshot đang xét.

##### A. HELD — Giữ chờ xác minh

Khi disposition được xác định là `HELD`, trình:

- Nhãn `Chưa gán ứng viên · Chờ xác minh`.
- `assignment_reason` và owner của raw review theo contract.
- Locator, lý do, owner và impact từ raw ledger.
- Evidence đã nhận và thông tin còn thiếu.
- Điều kiện xét lại, bao gồm chứng từ hoặc xác nhận cần bổ sung.
- Phạm vi kết quả và báo cáo bị ảnh hưởng.

Có thể truy Original nếu đã xác minh. Không buộc phải có Candidate hoặc Unit để truy phiếu giữ chờ.

##### B. OUTSIDE — Ngoài tập ứng viên

Khi disposition được xác định là `OUTSIDE`, trình:

- Nhãn `Chưa gán ứng viên · Ngoài tập ứng viên`.
- Căn cứ xác nhận record nằm ngoài tập Candidate tương ứng.
- Phạm vi, locator, raw và lineage.
- Owner, impact và điều kiện rà lại khi contract có yêu cầu.

Không tự gắn nhãn đang chờ xác minh đối với một trường hợp đã có căn cứ loại hợp lệ.

Không suy từ `OUTSIDE` của raw ledger sang outcome `OUT_OF_SCOPE` của Unit.

##### C. Giới hạn diễn giải

Nếu bộ dữ kiện bắt buộc để giải trình disposition bị thiếu, hiển thị lỗi hoặc giới hạn do component có thẩm quyền trả về. Không tự chọn `HELD`, `OUTSIDE` hoặc bổ sung disposition mới.

Việc chưa gán Candidate được xác định độc lập với tình trạng danh tính Original theo TR-02 đã sửa.

### Presentation comparison

```text
┌──────────────────────────────────┬──────────────────────────────────┐
│ CHƯA GÁN ỨNG VIÊN                │ CHƯA GÁN ỨNG VIÊN                │
│                                  │                                  │
│ [!] Chờ xác minh                 │ [i] Ngoài tập ứng viên           │
│                                  │                                  │
│ Lý do: Chờ xác nhận phân bổ lô   │ Lý do: Có căn cứ loại           │
│ Chủ rà: Chủ nguồn I              │ Căn cứ: [Xem chứng từ]          │
│ Vị trí: I/2                      │ Vị trí: <locator thực>          │
│                                  │                                  │
│ Cần bổ sung chứng từ phân bổ.    │ Giữ dữ liệu và căn cứ loại.     │
│                                  │                                  │
│ [Xem phiếu] [Xem raw]            │ [Xem chứng từ] [Xem raw]        │
└──────────────────────────────────┴──────────────────────────────────┘
       SC-19a/v1                            Class C
```

Hai cột là hai presentation variants của ST-10 trên vùng thông tin đang có trong WF-04/WF-10.

### Phân biệt các quan hệ nghiệp vụ

| Trường hợp | Record biết biên | Candidate | Unit | Cách trình bày |
|---|---|---|---|---|
| Occurrence chưa gán | Có | Không | Không tự suy | ST-10, xem disposition |
| Raw hold | Có | Không | Không tự sinh | ST-10, HELD, owner và điều kiện rà |
| OUTSIDE có căn cứ | Có | Không | Không tự suy | ST-10, căn cứ loại |
| Scope Unit rỗng | Có thể có vị trí nguồn được dẫn | Tập rỗng | Có khi đủ proof độc lập | Chi tiết đối tượng và chứng từ |
| Record invalid | Có nếu biết biên | Có thể có | Theo membership thực | ST-09, giữ literal và DQ |
| Header | Không phải occurrence | Không | Không | Vị trí cấu trúc, `STRUCTURE` |
| Opaque region | Chưa xác định số record bên trong | Không | Không | `UNRESOLVED_REGION`, interval và impact |
| Missing source | Không có record nguồn vắng | Không | Không tạo từ phần vắng | ST-07, expected slot, không có receipt giả |

Căn cứ B L630–642, C L688–707, DD L99,202 và FM L151,155.

### Đối chiếu Q1/O1 với I/2

| Thuộc tính | SC-19a I/2 | W I/10 | W P/10 |
|---|---|---|---|
| Original | G-I-0417 | G-I-0311 | G-P-0171 |
| Assignment | Chưa gán | Chưa gán | Chưa gán |
| Căn cứ riêng | Phiếu giữ chờ | EV-070/tiếp | EV-071/kê |
| Scope Unit | Không | Q1 | O1 |
| Candidate trong Scope Unit | Không áp dụng | ∅ | ∅ |
| Scope | Không có Unit tại I/2 | Q | O |
| Outcome | Không | INCONCLUSIVE | OUT_OF_SCOPE |
| Nghĩa vụ | Chủ I xác minh phân bổ | Giữ `10O000`, A_VALUE, rà bản chất | Giữ 300.000 VND tổng lô riêng |
| Disposition vật lý | Nhánh raw hold phù hợp contract | Không tự suy mã | Không tự suy mã |

PACK xác lập hai occurrence chưa gán của W và đường chứng từ riêng của Q1/O1. Bằng chứng này không được sử dụng để tự gán giá trị vật lý `HELD` hoặc `OUTSIDE` cho hai record.

### Danh mục hành động

| Ký hiệu | Action |
|---|---|
| L | Read |
| F | Filter |
| Q | Search |
| S | Sort |
| V | Select version |
| P | Preview |
| N | Confirm intake |
| Y | Retry |
| A | Reassessment |
| H | Refresh/rerun |
| D | Drill-down |
| B | Return |
| X | Export |

### Quy ước ma trận

- `+` Available trong phạm vi đọc hợp lệ.
- `?` Conditional.
- `−` Disabled hoặc rejected.
- `·` Not applicable.
- `!` Requires explicit confirmation, đồng thời phải đạt các predicate tương ứng.

Thứ tự cột:

```text
L   FQS   VPNYA   HDBX
```

Mỗi dòng biểu diễn đủ 13 action categories.

Đây là ma trận kiểm chứng D.3 được khai triển từ action inventory của D.1/D.2 và các guard của A/B/C. Các ký hiệu biểu diễn trạng thái kiểm chứng, không bổ sung UI state mới.

### Ma trận 23 × 13

| State | Nội dung | Owner | L | FQS | VPNYA | HDBX |
|---|---|---|---|---|---|---|
| ST01 | Initial | C6 | + | ··· | ??−·− | +·?− |
| ST02 | Incomplete context | C4/6 | + | ··· | ??−·− | +??− |
| ST03 | Preview | C6 | + | ··· | ·?!·− | +??− |
| ST04 | Intake | C1/4 | + | ··· | ··−−− | +??− |
| ST05 | Receipt confirmed | C1/4 | + | ??? | ??−−− | +??− |
| ST06 | Pending evidence/recovery | C1/4 | + | ··· | ·?−−− | +??− |
| ST07 | Missing source | C1/2/5 | + | ??? | ??−−− | +??! |
| ST08 | Header-only | C1/4 | + | ??? | ??−−− | +??− |
| ST09 | Invalid raw | C1/2/3 | + | ??? | ??−−− | +??− |
| ST10 | Chưa gán ứng viên | C2/4 | + | ??? | ??−−− | +??! |
| ST11 | Missing/disputed evidence | C2/3 | + | ??? | ??−−− | +??! |
| ST12 | Processing/draft | C4 | + | ··· | ··−−− | +??− |
| ST13 | Failed attempt | C4 | + | ··· | ?·−−− | +??− |
| ST14 | Recovery/retry | C4 | + | ··· | ··−!− | +??− |
| ST15 | Committed snapshot | C4 | + | ??? | ?·−·! | +??! |
| ST16 | Historical snapshot | C4 | + | ??? | ?·−·! | +??! |
| ST17 | Partial coverage | C5 | + | ??? | ?·−·! | +??! |
| ST18 | Withheld measure | C5 | + | ??? | ?·−·! | +??! |
| ST19 | Full-period restriction | C5 | + | ??? | ?·−·! | +??! |
| ST20 | Confirmed empty period | C5 | + | ??? | ?·−·! | +??! |
| ST21 | Empty filtered result | C6 | + | ??? | ?·−·− | +??− |
| ST22 | Stale context | C4/6 | + | −−− | ?·−−− | +−?− |
| ST23 | Export state | C4/6 | + | ??? | ?·−·− | +??! |

Kết quả khai triển trong bộ nhớ:

| Classification | Số tổ hợp |
|---|---:|
| Available | 46 |
| Conditional | 114 |
| Explicit confirmation | 18 |
| Disabled/Rejected | 67 |
| Not applicable | 54 |
| **Tổng** | **299** |

### Predicate độc lập F/Q/S

| Action | Predicate |
|---|---|
| Filter | Có collection phù hợp, filter thuộc view, không thay population gốc |
| Search | Có searchable field, giữ Unicode và literal chính xác, không sửa source value |
| Sort | Có cột được sắp xếp, đúng semantic type và identity của bản đang xem |

Ví dụ với V06:

- Filter theo outcome chỉ thay tập dòng hiển thị.
- Search `0012` không chuyển thành số 12.
- Sort amount theo giá trị VND chính xác.
- Missing và outside được giữ trạng thái riêng.

Ba predicate có thể được đánh giá độc lập dù được trình chung thành FQS.

### Guard theo action

| Action | Guard |
|---|---|
| V | Target version tồn tại, preview trước khi đổi K/s |
| P | Có input/context đủ cho preview tương ứng |
| N | Người dùng xác nhận gói, binding và intent |
| Y | Writer cũ đã bị loại trừ, durable inspection và retry eligibility đạt |
| A | Intent đánh giá mới, version và predecessor hợp lệ |
| H | Lookup theo identity có thực, không tự ghi |
| D | Có target hoặc locator được phép đọc |
| B | Có context gọi còn hợp lệ |
| X | Committed view, đúng K/s, permission, selection và xác nhận |

Dấu `!` ở ST18/19 không cấp quyền xuất giá trị đang bị withheld. Chỉ phần còn được phép mới có thể qua EX-B.

### Khi các trạng thái cùng tồn tại

| Tổ hợp | Kết quả kiểm |
|---|---|
| ST05 + ST09 | Receipt có thể xác nhận cùng lỗi raw. Không coi raw hợp lệ |
| ST05 + ST08 | Đã nhận header-only. Không suy đủ nguồn nghiệp vụ |
| ST15 + ST18 | Snapshot đã chốt, measure cụ thể vẫn bị hoãn |
| ST15 + ST17 + ST19 | Chỉ trình phần được phép, chặn toàn kỳ |
| ST16 + ST23 | Export giữ bản lịch sử đang chọn |
| ST12 + ST16 | Draft mới tách biệt bản lịch sử đã chốt |
| ST10 + ST15 | Raw chưa gán vẫn có thể tồn tại trong snapshot hợp lệ |
| ST11 + ST15 | Claim tranh chấp không loại bỏ X độc lập |
| ST21 + ST15 | Không có dòng lọc, official population giữ nguyên |
| ST22 + ST23 | Chặn xác nhận xuất khi context stale |
| ST13 + ST16 | Attempt lỗi không làm mất bản chốt trước |
| ST06 + ST14 | Chưa đủ authority thì chưa kích hoạt retry |

### ST-10

Nhãn tổng quát **Chưa gán ứng viên**.

| Disposition | Presentation | Nghĩa |
|---|---|---|
| HELD | Chờ xác minh | Chưa đủ căn cứ gán |
| OUTSIDE | Ngoài tập ứng viên | Không thuộc tập Candidate theo proof tương ứng |

Kèm theo:

- `25.assignment_reason`
- `25.owner`
- `45.disposition`
- `45.why`
- `45.owner`
- `45.impact`
- `08.v` và locator

Q1 hoặc O1 không tự quyết định giá trị vật lý HELD/OUTSIDE nếu không có proof riêng.

**State × Action verification: PASS AT DESIGN LEVEL.**

Đọc từng ô theo state của đối tượng và action ở đầu cột. Với L chỉ đọc phần đã resolve và được phép. Với ? hoặc !, thiếu một điều kiện thì giữ nguyên dữ liệu, nêu lý do và áp dụng đường phục hồi của dòng ST. Với − chặn thao tác, với · không đưa thao tác ra cho đối tượng này. Đồng thời áp dụng guard kỹ thuật, giới hạn nghiệp vụ và quyền trên từng measure. Luôn kiểm lại trước xác nhận.

<a id="s20"></a>

## 20. Filters, Search, Sort and Return

### Search và sort

- Tìm đúng literal và giữ khả năng phân biệt `0012` với `12`.
- Sắp tiền theo giá trị số nguyên exact.
- Sắp thời gian theo comparator instant chính xác.
- Không dùng thứ tự chuỗi lưu tiền hoặc timestamp để suy thứ tự nghiệp vụ khi không bảo đảm đúng.
- Khi tập lọc thay đổi, giữ nguyên outcome và membership chính thức.

### Trạng thái điều hướng

Lưu trạng thái điều hướng có phạm vi theo phiên đọc, gồm:

- Output và view trước.
- K, m, s khi có.
- Filter, search và sort.
- Vị trí trang kết quả hoặc identity dòng đã chọn.
- Unit, Reason, site, KPI measure, contribution hay evidence được chọn.
- Projection, locator và selector khi áp dụng.
- Đường quay về.

Đây là trạng thái trình bày. C4 vẫn là căn cứ về dữ liệu nghiệp vụ bền vững.

#### Trường hợp không thể khôi phục nguyên trạng

| Tình huống | Hành vi |
|---|---|
| Session mất | Tra lại version hoặc request qua C4 |
| Unit không tồn tại trong bản khác | Thông báo và cho phép mở lại bản trước |
| Filter cũ không còn phù hợp | Báo bộ lọc cần đặt lại |
| Locator thuộc projection khác | Yêu cầu xác định đúng projection đã ghim |
| Không xác minh được quyền đọc | Chặn phần bị ảnh hưởng |
| View không còn liên kết hợp lệ | Hiện lỗi technical context và đường tra lại |

Không tự nhảy sang snapshot mới nhất để thay thế snapshot đang đọc.

### Context preservation register

| Chuyển tiếp | Phải giữ | Cần resolve lại |
|---|---|---|
| Chọn version | Scope và lựa chọn người dùng | Input, manifest, s, membership và permission |
| Thay phạm vi | Ý định xem hoặc lập mới | p, C, T, version và population |
| KPI → Member | K/s, KPI, measure, population | Identity, eligibility và trạng thái contribution |
| Member → Results | K/s, linkage tới Unit khi có | Đúng Unit, dimension và outcome |
| Member → Exception | K/s và member thực | Tư cách Confirmed/Review, code và site |
| Reason → Site | K/s, Unit, code | Site identity, citation, raw/claim |
| Outcome → Basis | K/s, Unit | DT, basis selector và dependency |
| Evidence → Claim | Document và version | Item, part, issuer và hiệu lực |
| Claim → Usage | s, claim, purpose | Input/target selector và usage của s |
| Detail → Return | Context trước, filter, selection khi hợp lệ | Đối tượng còn tồn tại và permission |
| Export | K/s, version, tập dữ liệu và restriction | Quyền thực tế trước khi phát hành |
| Historical replay | Intent và identity cũ | Durable outcome đúng loại yêu cầu |

### Return behavior

Yêu cầu suy ra từ mục tiêu nghiệp vụ và source handoff:

- Quay lại đúng Unit hoặc KPI đã mở chi tiết.
- Phục hồi điều kiện lọc và vị trí đã xem khi còn hợp lệ.
- Không tự bỏ restriction khi quay lại.
- Nếu version đổi và đối tượng không còn tồn tại, báo rõ sự khác biệt.
- Không lựa chọn một Unit khác chỉ vì cùng nhãn reference.
- Có thể trở về context trước để tiếp tục đối chiếu.

Cách lưu và triển khai return state trong Streamlit thuộc các phase triển khai.

Ở V08 lọc từng population và từng code theo đúng grain. Ở V11–12 luôn phân biệt official population và selection. Từ Q1 chuyển sang O1 phải về Results, clear scope Q, giữ K/s và chọn lại identity. Không dùng chi tiết cũ khi đích không tồn tại. Hủy xác nhận xuất trở lại đúng selection nếu còn hợp lệ.

<a id="s21"></a>

## 21. Publication and Export Controls

<a id="wf14"></a>

### WF-14 — Export và publication restriction

**View:** V14 · NV/CV
**Evidence:** SC-15b/v1, PACK L222,375, C L1287–1324,1437.

```text
┌──────────────┬────────────────────────────────────────────────────────┐
│ [14N]        │ [14H] XÁC NHẬN XUẤT DỮ LIỆU                           │
│              │ [14K] A-12/SC-15b | 12/2026 | v1 | T 31/12 +07      │
│              ├────────────────────────────────────────────────────────┤
│              │ [14C] Nguồn đã nhận 1/2                               │
│              │       I ✓ Đã nhận      P ! Chưa nhận                  │
│              ├────────────────────────────────────────────────────────┤
│              │ [14W] HOÃN CÔNG BỐ TOÀN KỲ                            │
│              │       Thiếu toàn bộ nguồn đối tác P.                  │
│              │       Chỉ xuất phần quan sát được phép.               │
│              ├────────────────────────────────────────────────────────┤
│              │ [14S] PHẠM VI XUẤT                                    │
│              │       (●) Phần dữ liệu đã nhận được phép              │
│              │       (×) Báo cáo toàn kỳ đã xác nhận                 │
│              │                                                        │
│              │       Đầu ra: Báo cáo tổng hợp                        │
│              │       Bộ lọc: <điều kiện áp dụng nếu có>              │
│              │       Định dạng đề xuất: CSV UTF-8                    │
│              ├────────────────────────────────────────────────────────┤
│              │ [14D] THÔNG TIN ĐI KÈM                                │
│              │       Phạm vi, T, phiên bản, nguồn, độ phủ, giới hạn │
│              │       Giá trị chưa công bố giữ nguyên trạng thái.     │
│              ├────────────────────────────────────────────────────────┤
│              │ [14A] [← Hủy] [Xem trước] [Xuất phần được phép]       │
└──────────────┴────────────────────────────────────────────────────────┘
```

| Vùng | Hành vi |
|---|---|
| 14K | Kiểm lại K/s và output trước xuất |
| 14C/W | Trình restriction từ C5 |
| 14S | Chỉ cho chọn phạm vi có permission |
| 14D | Giữ metadata, coverage, locator và withholding reason |
| 14A | Kiểm lại permission trước khi xuất, không ghi nghiệp vụ |

Nếu C4 không xác minh được đúng version hoặc C5 không cho phép xuất phần nào, toàn bộ hành động xuất tương ứng bị chặn.

#### WF-14A — Xuất khi báo cáo chưa đủ căn cứ hợp nhất

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [14A-H] XÁC NHẬN XUẤT BÁO CÁO                                      │
│ [14A-K] SC-16b/v1 · Kỳ 12/2026 · T 31/12/2026 23:59:59 +07         │
├─────────────────────────────────────────────────────────────────────┤
│ [14A-W] ! CHƯA ĐỦ CĂN CỨ XUẤT SỐ HỢP NHẤT                         │
│         Thiếu bằng chứng xác minh phần giao giữa a và b.           │
├─────────────────────────────────────────────────────────────────────┤
│ [14A-S] LỰA CHỌN PHẠM VI                                            │
│                                                                     │
│         ( ) Báo cáo a/v1 · Theo quyền của a                       │
│         ( ) Báo cáo b/v1 · Theo quyền của b                       │
│         (×) Kết quả hợp nhất a và b                               │
│                                                                     │
│         [Xem quyền công bố của từng bản]                            │
├─────────────────────────────────────────────────────────────────────┤
│ [14A-M] THÔNG TIN ĐI KÈM                                            │
│         Phạm vi / Kỳ / T / Version / Snapshot                       │
│         Population / Member / Đủ - Thiếu - Ngoài                   │
│         Đơn vị / Giá trị / Độ phủ / Giới hạn                       │
│         Locator / Căn cứ và lý do hoãn                             │
├─────────────────────────────────────────────────────────────────────┤
│ [14A-A] [Hủy] [Xem trước] [Xuất báo cáo riêng được phép]          │
└─────────────────────────────────────────────────────────────────────┘
```

#### Các biến thể permission tại cùng WF-14

| Scenario | Phần có thể xuất khi được cấp quyền | Phần không được xuất |
|---|---|---|
| SC-16a/v1 | Báo cáo riêng hoặc view hợp đủ proof do C5 cung cấp | Tổng do UI tự cộng |
| SC-16b/v1 | Từng báo cáo riêng | B hợp được trình như số xác nhận |
| SC-16c/v1 | Bản đã ghim đúng t0 | Dữ kiện cập nhật của v2 dưới danh nghĩa v1 |
| SC-16c/v2 | a/v1 và b/v2 theo từng context riêng | Tổng chéo version chưa hòa giải |
| SC-07c/v1 | Count, exclusion và trạng thái phù hợp | Tổng Δ bằng 0 VND giả |
| SC-07b/v1 | Member thiếu, nguyên nhân và restriction | Residual hoặc Fee giả định |
| W KPI-10/11 | Giá trị phần đủ cùng coverage và cause | Tổng đã xác nhận cho toàn bộ phần còn thiếu |

Metadata cần giữ đúng bản, kể cả khi xuất subset đang lọc.

### Publication authority

| Mức | Owner | Hành vi giao diện |
|---|---|---|
| L1 | C3 | Kết luận, chiều, khoản hoặc J0 chưa đủ căn cứ |
| L2 | C5 | Một measure hoặc tập contribution chưa đủ điều kiện |
| L3 | C5 | Hoãn công bố toàn kỳ |
| Technical blocking | C4 | Chặn bản không nhất quán, stale hoặc chưa committed |
| Presentation | C6 | Hiển thị đúng nhãn, phạm vi và quyền |

C5 phản ánh L1 khi xác định eligibility, coverage và tổng hợp.

### Presentation semantics

| Trạng thái | Nhãn | Điều cần tránh |
|---|---|---|
| Confirmed zero | `0 VND · Đã xác nhận` | Dùng chung với missing |
| Tử 0, mẫu dương | `0,00% · 0/1` | Gắn nhãn không thể tính |
| Mẫu 0 | `— Không thể tính · 0/0` | Hiện 0% |
| Missing | `Chưa có dữ liệu` | Điền giá trị thay thế |
| Invalid | `Không hợp lệ · Xem nguồn` | Tự sửa raw |
| Outside | `Không áp dụng` | Cộng vào mẫu coverage |
| Partial | `Phần đã xác minh · 2/3` | Gọi là tổng đầy đủ |
| Withheld | `Hoãn công bố · Xem lý do` | Hiện giá trị giả định |
| Draft | `Đang xử lý · Chưa chốt` | Cho tải kết quả nghiệp vụ |
| Historical | `Bản lịch sử · v1` | Diễn giải bằng evidence mới |

### EX-B · Xác nhận toàn bộ hoặc tập đã lọc

Nội dung đi kèm bản xuất

- Tên output.
- Scope, kỳ, T, version và identity bản được phép.
- Trạng thái bản và nguồn.
- Filter/search áp dụng nếu xuất phần lọc.
- Official population và selection được phân biệt.
- Tử/mẫu, giá trị chính xác và đơn vị.
- Coverage, trạng thái đủ/thiếu/ngoài.
- Publication restriction và nguyên nhân hoãn.
- Locator và đường truy phù hợp.
- Trạng thái observed, verified hoặc historical.

CSV UTF-8 trong phạm vi đầu ra đã có tại A L450. Giữ literal theo chuỗi và M2 khi xuất. Hành vi mở bằng phần mềm bảng tính, nguy cơ tự chuyển kiểu ID, round-trip và cách xử lý nội dung nguồn cần được kiểm ở giai đoạn có triển khai.

#### Publication và export khi có scope overlap

1. C5 quyết định eligibility của từng population, measure và kết quả tổng hợp.
2. C4 cung cấp view đã ghim đúng context, kiểm technical integrity và permission.
3. C6 chỉ hiển thị kết quả đã được phép và các giới hạn liên quan.
4. C6 không hợp nhất dữ liệu bằng cách nối các bảng trên màn hình.
5. Khi có kết quả hợp nhất hợp lệ, xuất đúng view được cấp quyền, giữ provenance của các báo cáo tham gia.
6. Khi chưa chứng minh được phần giao hoặc version chưa hòa giải, chỉ cho phép xuất từng báo cáo riêng theo quyền của bản đó.
7. Không xuất một số hợp nhất do UI tự tính từ các báo cáo đang hiển thị.
8. Không sử dụng filter để né restriction của population hoặc version.

#### Export tiền và coverage

Bản xuất được phép cần bảo toàn:

- Giá trị và trạng thái riêng.
- Đơn vị VND, sign và cơ sở tiền.
- Tập member đủ/thiếu/ngoài.
- Coverage đúng grain.
- Missing cause hoặc căn cứ loại.
- Nhãn phần quan sát, phần xác minh hoặc hoãn công bố.
- Evidence và selector có liên quan.
- Scope, cutoff, version, snapshot và reporting permission.

Với miền tiền rỗng hoặc toàn bộ member thiếu, không tự xuất trường số tiền bằng 0. Với confirmed zero hoặc J0, giữ giá trị 0 và căn cứ giải thích đúng loại.

Không tự bổ sung cột vật lý hoặc thay đổi approved Data Model qua revision này.

### EX-B

Đường kiểm:

```text
V06 / V08 / V10 / V11
→ chọn phần dữ liệu được phép
→ V14 xác nhận context
→ kiểm selection và permission
→ xác nhận xuất
```

Bản xuất phải giữ:

- Output và K/s.
- Scope, C, T, version.
- Filter/selection nếu có.
- Grain và identity.
- Giá trị exact, unit và direction.
- Coverage, nguyên nhân và restriction.
- Locator và reference bằng chuỗi.
- Giới hạn observed, partial, missing, outside, withheld.

CSV UTF-8 và cách hiển thị literal thuộc design contract. Chưa thực hiện tạo file xuất hoặc kiểm ứng dụng đọc CSV.

<a id="s22"></a>

## 22. Snapshot, History and Rerun

<a id="wf13"></a>

### WF-13 — History và version selection

**View:** V13 · NV/CV
**Evidence:** SC-05, PACK L57,193,346 và C L2114.

```text
┌──────────────┬────────────────────────────────────────────────────────┐
│ [13N]        │ [13H] LỊCH SỬ PHIÊN BẢN                               │
│ ▣ Lịch sử    │ [13K] A-12/SC-05 · Kỳ 12/2026                        │
│              ├────────────────────────────────────────────────────────┤
│              │ [13F] Phạm vi [SC-05 ▾]   Phiên bản [Tất cả ▾]        │
│              ├────────────────────────────────────────────────────────┤
│              │ [13T] Bản  Mốc chốt +07         Phân hoạch      Mở    │
│              │       v2   31/12 23:59:59        1 cặp          [>]   │
│              │       v1   29/12 23:59:59        1 nhóm         [>]   │
│              ├────────────────────────────────────────────────────────┤
│              │ [13D] ĐANG CHỌN v1 · BẢN LỊCH SỬ                      │
│              │       Tại thời điểm này chưa có L/X mới.              │
│              │       1 ứng viên I + 2 ứng viên P                      │
│              │       Chưa kết luận · M_MULTI · B = 0/1               │
│              │                                                        │
│              │       Bản kế tiếp v2 có thêm chứng từ xác minh.       │
│              │       [Xem căn cứ thay đổi]                            │
│              ├────────────────────────────────────────────────────────┤
│              │ [13W] Bản đang chọn được đọc theo dữ kiện tại T.      │
│              │       Không cộng số liệu giữa các phiên bản.          │
│              │ [13A] [Hủy] [Mở kết quả v1] [Mở báo cáo v1]            │
└──────────────┴────────────────────────────────────────────────────────┘
```

| Vùng | Chú thích |
|---|---|
| 13K/F | Scope, kỳ và version khả dụng |
| 13T | Danh sách bản có timestamp đầy đủ |
| 13D | Preview bản sắp mở và predecessor tương ứng |
| 13W | Giới hạn historical read |
| 13A | Người dùng chủ động áp dụng lựa chọn |

Trong trường hợp chỉ còn một version, selector vẫn thể hiện version và trạng thái bản.

#### WF-13A — Historical context của SC-16c

```text
┌─────────────────────────────────────────────────────────────────────┐
│ [13A-H] LỊCH SỬ PHẠM VI BÁO CÁO · SC-16c                           │
│ [13A-K] Kỳ 12/2026 · Múi giờ +07                                   │
├─────────────────────────────────────────────────────────────────────┤
│ [13A-T] Bản khai  Phiên bản  Mốc chốt              Tiền nhiệm      │
│         a         v1         29/12 23:59:59         —              │
│         b         v1         29/12 23:59:59         —              │
│         b         v2         31/12 23:59:59         b/v1           │
├─────────────────────────────────────────────────────────────────────┤
│ [13A-V] [Xem tại t0]                  [Xem tại t1]                 │
│                                                                     │
│         a/v1  +  b/v1                a/v1  +  b/v2                 │
│         Đọc dữ kiện đã ghim          Chỉ b được cập nhật           │
├─────────────────────────────────────────────────────────────────────┤
│ [13A-D] CHI TIẾT BẢN KHAI b                                        │
│                                                                     │
│         Thuộc tính           b/v1              b/v2                 │
│         P/3.status           failed            settled              │
│         Nghĩa trạng thái     Theo phiếu v1     Theo phiếu mới      │
│         Phiếu B cũ           Theo bản trước    Không áp dụng       │
│                                                                     │
│         [Xem manifest] [Xem từng chứng từ] [Mở raw theo bản]       │
├─────────────────────────────────────────────────────────────────────┤
│ [13A-W] ! Chưa hòa giải chi tiết giữa a/v1 và b/v2.                │
│         Giữ riêng các báo cáo tại t1.                              │
│ [13A-A] [Mở bản đã chọn]              [← Đối chiếu phạm vi]       │
└─────────────────────────────────────────────────────────────────────┘
```

| Vùng | Hành vi |
|---|---|
| 13A-T | Phân biệt chuỗi phiên bản của từng bản khai |
| 13A-V | Hai điểm đọc t0/t1 không làm thay đổi dữ kiện lịch sử |
| 13A-D | Chi tiết thay đổi chỉ thuộc b/v2 |
| 13A-W | Restriction được gắn vào context tại t1 |
| 13A-A | Chọn bản cụ thể và quay lại đúng báo cáo |

Khi chọn t0, không sử dụng thay đổi của b/v2 để đánh giá lại hai báo cáo v1. Phần đối chiếu sự thay đổi là thông tin lịch sử có version riêng.

### History và reassessment

| Action | Identity và tác động |
|---|---|
| Mở bản cũ | Đọc đúng `s` đã committed |
| Chọn version khác | Thay context đọc, không tạo run |
| Refresh | Giữ q,d,r,m,g,t,s thực có |
| Đổi bộ lọc | Chỉ thay selection |
| Retry | Giữ business version, t/s mới nếu an toàn |
| Đánh giá mới cùng input | q,g,t,s và business version mới, predecessor phù hợp |
| Có chứng từ mới | Ghim evidence phù hợp trong manifest của lần đánh giá mới |
| Đổi scope | p mới và liên kết phạm vi khi có căn cứ |

Bảo toàn C L1411–1437.

Đặc biệt, FLD-E-005 được xác định và ghim tại TX2 trước khi cố định FLD-A-002 qua FM-A-21.

### Đối chiếu lịch sử SC-05

Theo PACK L346, B W7 và C WT05:

| Nội dung | v1 | v2 |
|---|---|---|
| Căn cứ L/X | Chưa đủ | Đã bổ sung |
| Candidate | Ba Candidate | Một Candidate P chứa hai occurrence, ghép với I |
| Phân hoạch | Một nhóm U/M_MULTI | Một cặp S |
| B | 0/1 | 1/1 |
| Đọc lại v1 sau v2 | Vẫn giữ ba Candidate, một Unit và B=0/1 | Không thay đổi v1 |

Không cộng hai phiên bản và không ghi lại v1 theo kết luận v2.

### Transaction boundaries

| Boundary | Invariant | UI control |
|---|---|---|
| TX1 | Custody và inventory đủ theo loại intake | V03/V04 chỉ xác nhận sau durable completion |
| TX2 | Binding manifest, scope, C, T, receipt, projection, evidence | V05 và K không trộn input |
| TX3 | Ledger, assignment, membership, interval integrity | Không trả kết quả draft |
| TX4 | Six dimensions, outcome, usage, KPI, publication cùng s | V06–14 chỉ dùng committed view |

C L1449–1461.

### L1/L2/L3

| Level | Owner | Ví dụ | Hành vi UI |
|---|---|---|---|
| L1 | C3 | Thiếu M, J hoặc status authority | Giữ mở chiều phụ thuộc |
| L2 | C5 | Residual chỉ đủ 2/3 | Hiện phần đủ và coverage |
| L3 | C5 | Thiếu P hoặc scope chưa đủ | Hoãn công bố toàn kỳ |

C4 xác nhận bản và quyền. C6 bảo toàn trạng thái theo response.

#### Điều kiện chặn closure thứ hai

Nếu observed hoặc partial được trình thành số liệu toàn kỳ đã xác nhận, thiết kế phải bị chặn tại gate tương ứng.

Trong các đường kiểm hiện có, WF-11, WF-12 và WF-14 giữ được sự phân biệt này.

### Recovery và idempotency

| Contract | Cách thể hiện trên UI |
|---|---|
| ID-1 Double submit | Resolve q và binding, trả trạng thái hiện hữu |
| ID-2 Refresh/rerun | Lookup read-only |
| ID-3 Lost acknowledgement | Trả cùng receipt hoặc committed snapshot |
| ID-4 Retry failed attempt | Giữ q,m,g và business version, tạo t/s mới khi an toàn |
| ID-5 Hai delivery cùng digest | Hiển thị từng d/r khi có proof riêng |
| ID-6 Reassessment | Xác nhận đánh giá mới, version và predecessor riêng |
| ID-7 Lỗi giữa assessment và publication | Giữ draft kỹ thuật, không công bố |

Bảo toàn toàn bộ IR01–14 và RC01–21 tại C §23.

#### Ví dụ payload conflict

```text
[×] Gói dữ liệu khác với yêu cầu đã xác nhận.

Yêu cầu cũ vẫn được giữ nguyên.
Hãy kiểm tra lại tệp, khai báo và căn cứ lần giao.

[Xem yêu cầu cũ] [Xem lại gói đang chọn]
```

Không tự ghi đè original binding. Ý định mới cần request phù hợp sau xác nhận.

Refresh, đổi tab và rerun giao diện chỉ đọc lại theo identity. Không ngầm xác nhận giao nhận, tạo assessment, retry hay xuất file. Nếu mất phản hồi, kiểm tra trạng thái bền vững trước. Xem ID, IR và RC ở §13, đối chứng N27–30 ở §27.

<a id="s23"></a>

## 23. Field-to-UI Mapping

### Mức hiển thị

| Mức | Ý nghĩa | Cách triển khai |
|---|---|---|
| V1 | Trực tiếp | Header, card, cột chính |
| V2 | Mở chi tiết | Detail panel, bảng mở rộng |
| V3 | Filter, search, context | Bộ chọn và bộ lọc |
| V4 | Lineage, drill-down | Liên kết đến evidence/membership |
| V5 | Có điều kiện | Hiển thị khi applicable hoặc có vấn đề |
| V6 | Không mặc định, vẫn truy được | Chi tiết kỹ thuật hoặc bằng chứng mở rộng |

Mã V1–V6 tại §23 là visibility levels. Mã V01–V14 là screen/view.

#### A. Output, owner và access path

| Output | Grain | Producer | Processing | Access path | Page |
|---|---|---|---|---|---|
| R | Một Unit/s | C3, C4 resolve | P07–13,17–19 | AP04–06,08 | P3 |
| E | Unit cần rà, tập Reason và site riêng | C3/C5, C4 resolve | P12–19 | AP07,08,15 | P4 |
| T | Một đường truy có selector | C1–C5, C4 resolve | P02–18 | AP01–10,12,15 | P5 |
| B | Measure/K/s | C5, C4 resolve | P14–19 | AP10–12,16,08 | P6 |

Căn cứ C L1330–1390.

#### B. Grain, type và identity

| Mã | Quy tắc áp dụng |
|---|---|
| G-Raw | Receipt, projection, position. `r,j,v`. Bytes BLOB và literal Unicode nguyên văn |
| G-Ev | Document/version/item/claim. `ev,ei,c`, issuer, purpose, effective, available |
| G-Occ | `25(s,v)`. Một review record tại snapshot |
| G-Cand | `24(s,k)`. Một Candidate cùng phía |
| G-Unit | `23(s,u)`. Unit gắn đúng loại và membership |
| G-Dim | `26(s,u,dim)`. Một assessment theo chiều |
| G-Pair | `27(s,u,quantity)`. Một quantity hợp lệ trên cặp |
| G-Item | `28(s,f)`. Khoản kinh tế theo identity U28 |
| G-DT | `29(s,u)`. Một outcome, DT step, basis |
| G-Reason | `30(s,u,code)` |
| G-Site | `31(s,l)`, `32(s,u,code,l)` |
| G-ClaimUse | Endpoint 33 và usage 34, có selector hai phía |
| G-Metric | `36(s,kpi,measure)` |
| G-Member | `37(s,kpi,measure,h)` và causes 38 |
| G-Ledger | `45(s,v)` |
| G-Version | 14,18–20,44. Manifest, generation, attempt và snapshot |

Căn cứ B L308–326, L392–412, C L1601–1625.

#### C. Hành vi và publication

| Profile | Interaction và control |
|---|---|
| PR | V06 lọc/tìm/sắp xếp → V07 → V10 → quay lại V06. Giữ Unit/s. Quantity chưa đủ giữ trạng thái tương ứng |
| PE | V08 chọn quần thể → V09 Reason/site/claim → V10 → quay lại. Không nhân Unit theo Reason |
| PT | V10 chọn projection, position, evidence hoặc selector → reverse usage → quay lại context gọi |
| PB | V11 kiểm source coverage và permission → V12 chọn member → R/E/T → quay lại đúng measure |

Mọi profile đều áp dụng:

- ST15 cho committed hiện hành, ST16 cho historical.
- ST17–19 theo coverage và restriction thực.
- ST21 chỉ mô tả tập lọc rỗng.
- ST22 từ chối context không còn hợp lệ.
- ST23 chỉ xuất phần được C4 cho phép.
- L1 theo C3, L2/L3 theo C5.
- Filter/search/sort không thay official population.
- Không chuyển missing, invalid, outside hoặc withheld thành số 0.
- Khi đổi snapshot, resolve lại membership và selector.
- EX-B phải xác nhận tại V14.

#### D. Đường truy nguồn chính xác của từng mapping

C/RT trỏ tới C.4 và RTM. DD, FM và B là dòng nguồn tương ứng.

Tại C.4, dòng tương ứng chứa FM, target FLD, danh sách dependency, grain, điều kiện áp dụng, processing step, owner, nhánh thiếu và model attribute, cùng locator FM/DD/RTM/B.

Tại RTM, dòng tương ứng xác định BR–BDR và loại quan hệ T/G của riêng field.

Ký hiệu verification:

| Mã | Ý nghĩa |
|---|---|
| D | DIRECT, giá trị hoặc thông tin được thể hiện trực tiếp |
| N | NAVIGATION, action hoặc đường truy tới target |
| C | CONDITIONAL, chỉ khi applicable hoặc có vấn đề |
| T | TECHNICAL, chi tiết kỹ thuật mở rộng |
| U | UNVERIFIED, chưa có bằng chứng xác nhận vị trí cụ thể |
| P | PASS ở cấp contract và đường sử dụng được kiểm |

`S1–S9` trong cột phụ dẫn tới chín nhóm secondary visibility trong mục này. Đây là mã nhóm kiểm chứng của mapping, không phải UI state hay version.

`—` trong cột phụ nghĩa là field không thuộc chín nhóm secondary do Reviewer cung cấp.

#### Shared contract cho register

| Output | Page / View | Grain và owner | State / reverse trace |
|---|---|---|---|
| R | P3/V06–07 | Unit/s, C3, C4 resolve | ST15/16, AP04–06/08 |
| E | P4/V08–09 | Unit/code/site độc lập, C3/C5 | ST10/11/15/16, AP07/08/15 |
| T | P5/V10 | Position, item, claim hoặc usage theo selector, C1–5 | AP01–10/12/15, theo identity có thực |
| B | P6/V11–12 | Measure và member/K/s, C5 | ST15–20, AP10–12/16/08 |

ST17–19 hạn chế theo measure hoặc toàn kỳ. ST22 từ chối context stale. ST23 áp EX-B.

Trong register, dấu `→` biểu diễn đường truy có thể đi qua action hoặc view trung gian đã duyệt. Không mặc định mọi cặp region có một nút liên kết trực tiếp.

Mỗi mapping có locator C cụ thể để đọc đầy đủ grain, dependency, owner, missing behavior và model attribute tại C L1795–1880.

### OUT-R · 18 quan hệ

| ID | FLD | FM | Nhãn và nghĩa | Model và selector | Mức | Vùng và hành vi | Phụ | DW | C/RT | DD/FM/B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M001 | FLD-A-009 | FM-A-28 | Đơn vị và thành viên | 23.kind,24.u,22.z, Unit | V1 | 06T D→07O | — | 06 | 1822/171 | 105/152/1154 |
| M002 | FLD-A-010 | FM-A-29 | Tư cách I/Q/O | 23.scope_state | V1 | 06T N→07O D | — | 24 | 1823/172 | 106/153/1155 |
| M003 | FLD-A-011 | FM-A-30 | Phía thiếu, phạm vi đã rà | 23.limit_note,15.slot,26.state | V5 | 07I/P/S C | — | 12 | 1824/173 | 107/154/1156 |
| M004 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | 06K D/N | S1 | 19 | 1815/164 | 83/145/1147 |
| M005 | FLD-D-002 | FM-D-04 | Kết quả từng chiều | 26.result,34.target_attr | V2 | 07S D→07T N | — | 05 | 1851/200 | 155/196/1266 |
| M006 | FLD-B-005 | FM-B-09 | Chênh tiền I−P | 27.money signed_delta | V2 | 07S C→07T N | S4 | 23 | 1834/183 | 127/169/1207 |
| M007 | FLD-B-006 | FM-B-10 | Độ lớn chênh tiền | 27.money abs_delta | V2 | 07S C→07T N | S4 | 23 | 1835/184 | 128/170/1208 |
| M008 | FLD-B-007 | FM-B-11 | Tổng tiền trước phí | 27.money gross | V2 | 07M C | S4 | 07 | 1836/185 | 129/171/1209 |
| M009 | FLD-B-008 | FM-B-12 | Thực nhận | 27.money actual_net | V2 | 07M C | S4 | 07 | 1837/186 | 130/172/1210 |
| M010 | FLD-B-009 | FM-B-13 | Thực nhận kỳ vọng | 27.money expected_net | V2 | 07M C | S4 | 07 | 1838/187 | 131/173/1211 |
| M011 | FLD-B-010 | FM-B-14 | Phần dư có dấu | 27.money residual | V2 | 07M C | S4 | 07 | 1839/188 | 132/174/1212 |
| M012 | FLD-B-012 | FM-B-16 | Mức giải thích | 26.result,27.explanation | V2 | 07S/M C | S4 | 07 | 1841/190 | 134/176/1214 |
| M013 | FLD-C-003 | FM-C-05 | Chênh thời gian P−I | 27.elapsed signed/absolute | V2 | 07S C→07T N | S5 | 10 | 1846/195 | 147/186/1245 |
| M014 | FLD-C-004 | FM-C-06 | Trong/ngoài ngưỡng giờ | 26.result,27.state | V2 | 07S C | S5 | 10 | 1847/196 | 148/187/1246 |
| M015 | FLD-D-001 | FM-D-03 | Trạng thái từng phía tại T | 25.status_norm/map/state | V2 | 07I/P→07S D | — | 09 | 1850/199 | 154/195/1265 |
| M016 | FLD-D-003 | FM-D-05 | Nhánh quyết định | 29.dt,29.step | V2 | 07O D | — | 05 | 1852/201 | 156/197/1267 |
| M017 | FLD-D-004 | FM-D-06 | Kết quả đối soát | 29.outcome_code | V1 | 06T D→07O D | — | 05 | 1853/202 | 157/198/1268 |
| M018 | FLD-D-005 | FM-D-07 | Căn cứ kết quả | 29.basis,34.target_attr | V1 | 06D N→07O D→07T/10U N | S2 | 08 | 1854/203 | 158/199/1269 |

### OUT-E · 12 quan hệ

| ID | FLD | FM | Nhãn và nghĩa | Model và selector | Mức | Vùng và hành vi | Phụ | DW | C/RT | DD/FM/B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M019 | FLD-E-002 | FM-E-02 | Quần thể đang rà | 23,29,36.population,37.eligibility | V1 | 08P D | — | 11 | 1861/210 | 180/211/1298 |
| M020 | FLD-A-009 | FM-A-28 | Đơn vị cần rà | 23.kind,24.u,22.z | V1 | 08T D | — | 06 | 1822/171 | 105/152/1154 |
| M021 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | Shared header N→13D/10K | S1 | 19 | 1815/164 | 83/145/1147 |
| M022 | FLD-D-008 | FM-D-10 | Lý do chính | 30.role primary | V1 | 08D N→09R D | S3 | 11 | 1857/206 | 171/202/1272 |
| M023 | FLD-D-009 | FM-D-11 | Lý do bổ sung | 30.role additional | V1 | 08T D count→09R D codes | S3 | 11 | 1858/207 | 172/203/1273 |
| M024 | FLD-D-006 | FM-D-08 | Vị trí phát sinh | 31.l,32.l | V4 | 09R→09T N→10U | — | 11 | 1855/204 | 164/200/1270 |
| M025 | FLD-D-007 | FM-D-09 | Mã và mức xác nhận | 30.code,30.certainty | V2 | 09R D code và certainty→09T/10U N | — | 11 | 1856/205 | 170/201/1271 |
| M026 | FLD-D-005 | FM-D-07 | Căn cứ outcome | 29.basis,34.target_attr | V1 | 09O D→09T/10U N | S2 | 08 | 1854/203 | 158/199/1269 |
| M027 | FLD-EV-001 | FM-A-08 | Chứng từ và lời xác nhận | 10.ev,11.ei,12.c | V4 | 09E→09T/10U N | S9 | 08 | 1802/151 | 65/132/1134 |
| M028 | FLD-A-011 | FM-A-30 | Phía thiếu và giới hạn | 23.limit_note,15.slot,26.state | V5 | 09Q C→09T/07S | — | 12 | 1824/173 | 107/154/1156 |
| M029 | FLD-D-010 | FM-D-12 | Việc cần rà, người phụ trách | 41.state/question/owner | V2 | 09Q D | — | 12 | 1859/208 | 173/204/1274 |
| M030 | FLD-A-012 | FM-A-31 | Sổ raw chưa gán | 45,25.k,08.v,43.j,44.j | V5 | 08R C→10L/10P | S7 | 12 | 1825/174 | 202/155/1157 |

### OUT-T · 26 quan hệ

| ID | FLD | FM | Nhãn và nghĩa | Model và selector | Mức | Vùng và hành vi | Phụ | DW | C/RT | DD/FM/B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M031 | FLD-SRC-001 | FM-A-05 | Bản xuất và lần giao | 03.x,04.d,07.r,44.r | V3 | 10F N→10P | S8 | 20 | 1799/148 | 53/129/1131 |
| M032 | FLD-SRC-002 | FM-A-06 | Vị trí gốc | 08.locator,43.j | V1 | 10P D | S8 | 20 | 1800/149 | 54/130/1132 |
| M033 | FLD-SRC-003 | FM-A-07 | Nội dung nguyên văn | 01.bytes,08.v | V2 | 10P D→10B T | S8 | 01 | 1801/150 | 55/131/1133 |
| M034 | FLD-EV-002 | FM-A-09 | Hệ mã chung | 12.c,34.input_attr H | V4 | 10U N | S9 | 05 | 1803/152 | 66/133/1135 |
| M035 | FLD-EV-003 | FM-A-10 | Xác minh gốc và lần xuất | 12.c,34.input_attr L/G | V4 | 10U N | S9 | 06 | 1804/153 | 67/134/1136 |
| M036 | FLD-EV-004 | FM-A-11 | Chứng cứ sự kiện lặp | 12.c,34.input_attr X | V4 | 10U N | S9 | 06 | 1805/154 | 68/135/1137 |
| M037 | FLD-EV-005 | FM-A-12 | Cơ sở phép so | 12.c,34.input_attr M | V4 | 10U N | S9 | 23 | 1806/155 | 69/136/1138 |
| M038 | FLD-EV-006 | FM-A-13 | Xác nhận phí | 12.c,28.f,34.input_attr F | V4 | 10U N | S9 | 07 | 1807/156 | 70/137/1139 |
| M039 | FLD-EV-007 | FM-A-14 | Xác nhận điều chỉnh/J0 | 12.c,28.f nếu có item,34 | V4 | 10U N | S9 | 07 | 1808/157 | 71/138/1140 |
| M040 | FLD-EV-008 | FM-A-15 | Nghĩa trạng thái I | 12.c,17.c,34 S-I | V4 | 10U N | S9 | 09 | 1809/158 | 72/139/1141 |
| M041 | FLD-EV-009 | FM-A-16 | Nghĩa trạng thái P | 12.c,17.c,34 S-P | V4 | 10U N | S9 | 09 | 1810/159 | 73/140/1142 |
| M042 | FLD-EV-010 | FM-A-17 | Xác nhận trạng thái tại T | 12.c,17.c,34 B | V4 | 10U N | S9 | 09 | 1811/160 | 74/141/1143 |
| M043 | FLD-EV-011 | FM-A-18 | Khai báo phạm vi | 02.p,40.expectation,12.c | V4 | 10K→10U N | S9 | 24 | 1812/161 | 75/142/1144 |
| M044 | FLD-A-003 | FM-A-22 | Tình trạng danh tính | 25.identity_state | V1 | 10O D | — | 12 | 1816/165 | 89/146/1148 |
| M045 | FLD-A-004 | FM-A-23 | Gốc đã chứng minh | 25.o,21.o | V2 | 10O C | — | 12 | 1817/166 | 90/147/1149 |
| M046 | FLD-A-005 | FM-A-24 | Gốc nghi vấn | 25.duplicate_state,12,34,35 | V5 | 10O C→10U | — | 06 | 1818/167 | 91/148/1150 |
| M047 | FLD-A-006 | FM-A-25 | Tính nguyên vẹn | 25.integrity_state | V2 | 10O→10U N | — | 06 | 1819/168 | 92/149/1151 |
| M048 | FLD-A-007 | FM-A-26 | Thành viên ứng viên | 24.k,25.k | V2 | 10A N | — | 06 | 1820/169 | 98/150/1152 |
| M049 | FLD-A-008 | FM-A-27 | Quy thuộc occurrence | 25.k,45.disposition | V1 | 10A D | — | 12 | 1821/170 | 99/151/1153 |
| M050 | FLD-A-012 | FM-A-31 | Sổ rà raw | 45,25.k,08.v,43.j,44.j | V1 | 10L D→10P | S7 | 12 | 1825/174 | 202/155/1157 |
| M051 | FLD-A-009 | FM-A-28 | Đơn vị liên quan | 23.kind,24.u,22.z | V2 | 10A N→07O | — | 05 | 1822/171 | 105/152/1154 |
| M052 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | 10K D/N | S1 | 20 | 1815/164 | 83/145/1147 |
| M053 | FLD-D-002 | FM-D-04 | Assessment được sử dụng | 26.result,34.target_attr | V2 | 10U N→07S | — | 21 | 1851/200 | 155/196/1266 |
| M054 | FLD-D-003 | FM-D-05 | Bước DT | 29.dt,29.step | V2 | 10U N→07O | — | 21 | 1852/201 | 156/197/1267 |
| M055 | FLD-D-005 | FM-D-07 | Căn cứ kết luận | 29.basis,34.target_attr | V4 | 10U N→basis 07O/09O | S2 | 21 | 1854/203 | 158/199/1269 |
| M056 | FLD-EV-001 | FM-A-08 | Document, item và claim | 10.ev,11.ei,12.c | V4 | 10F N→10U | S9 | 21 | 1802/151 | 65/132/1134 |

### OUT-B · 22 quan hệ

| ID | FLD | FM | Nhãn và nghĩa | Model và selector | Mức | Vùng và hành vi | Phụ | DW | C/RT | DD/FM/B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M057 | FLD-EV-013 | FM-E-18 | Kỳ đối soát C | 02.period_c | V3 | 11K D/N | S1 | 17 | 1877/226 | 194/227/1314 |
| M058 | FLD-A-001 | FM-A-20 | Phạm vi rà | 02.p,02.scope_root,15.slot | V3 | 11K D/N | — | 17 | 1814/163 | 82/144/1146 |
| M059 | FLD-EV-014 | FM-E-19 | Thời điểm chốt T | 14.cutoff | V3 | 11K D/N | S1 | 19 | 1878/227 | 195/228/1315 |
| M060 | FLD-EV-015 | FM-E-20 | Phiên bản và tiền nhiệm | 18.version_label,previous_s | V3 | 11K→13D N | S1 | 19 | 1879/228 | 196/229/1316 |
| M061 | FLD-E-005 | FM-E-21 | Độ đầy đủ nguồn | 15.slot,16.r,40,44,36.enough | V1 | 11C D→04C N | S6 | 13 | 1880/229 | 181/230/1317 |
| M062 | FLD-E-001 | FM-E-01 | Bản báo cáo và thành viên | 20.s,36.kpi,37.h,38.n | V2 | 11R N→12M/12A | — | 15 | 1860/209 | 179/210/1297 |
| M063 | FLD-E-003 | FM-E-03 | Đóng góp và loại trừ | 37.h,38.n,33.h | V4 | 11R N→V12 theo grain | — | 21 | 1862/211 | 187/212/1299 |
| M064 | FLD-E-004 | FM-E-04 | Điều kiện công bố | 36.publication/withholding | V1 | 11W D→12M/12W | S6 | 22 | 1863/212 | 188/213/1300 |
| M065 | FLD-E-002 | FM-E-02 | Quần thể đo | 23,29,36.population,37 | V2 | 11R N→08P | — | 11 | 1861/210 | 180/211/1298 |
| M066 | FLD-KPI-001 | FM-E-05 | Phân bố | 36.measure,37.h UNIT | V1 | 11P D | — | 15 | 1864/213 | 219/214/1301 |
| M067 | FLD-KPI-002 | FM-E-06 | Tỷ lệ trực tiếp A | 36/37 Direct A | V2 | 11S D→V12 N | — | 15 | 1865/214 | 220/215/1302 |
| M068 | FLD-KPI-003 | FM-E-07 | Tỷ lệ thành công B | 36/37 Successful B | V1 | 11B D→V12 N | — | 15 | 1866/215 | 221/216/1303 |
| M069 | FLD-KPI-004 | FM-E-08 | Tỷ lệ đã xác định C | 36/37 Resolved C | V2 | 11S D→V12 N | — | 15 | 1867/216 | 222/217/1304 |
| M070 | FLD-KPI-005 | FM-E-09 | Tỷ lệ ngoại lệ | 36/37 X/I | V1 | 11B D→08P | — | 15 | 1868/217 | 223/218/1305 |
| M071 | FLD-KPI-006 | FM-E-10 | Tỷ lệ chưa kết luận | 36/37 Uᵢ/I, overall | V1 | 11B D và 11S bổ sung | — | 15 | 1869/218 | 224/219/1306 |
| M072 | FLD-KPI-007 | FM-E-11 | Phân bố Reason | 36/37,30,32 P/A/V | V2 | 11R N→08P/09R | — | 11 | 1870/219 | 225/220/1307 |
| M073 | FLD-KPI-008 | FM-E-12 | Tổng tiền nguồn | 36/37 money,21.o,25.amount | V2 | 11T D→11R/10O | — | 16 | 1871/220 | 226/221/1308 |
| M074 | FLD-KPI-009 | FM-E-13 | Chênh tiền trực tiếp | 36/37 money,27.money | V2 | 11T D→11R/07S | — | 23 | 1872/221 | 227/222/1309 |
| M075 | FLD-KPI-010 | FM-E-14 | Phí và điều chỉnh | 36/37 money,28.f,34 | V2 | 11T→12F/12T/12C | — | 07 | 1873/222 | 228/223/1310 |
| M076 | FLD-KPI-011 | FM-E-15 | Phần dư và giải thích | 36/37 money,27,28 | V2 | 11T D→11R/07M | — | 07 | 1874/223 | 229/224/1311 |
| M077 | FLD-KPI-012 | FM-E-16 | Phân bố thời gian | 36/37 elapsed,27.elapsed | V2 | 11T D→11R/07S | — | 10 | 1875/224 | 230/225/1312 |
| M078 | FLD-KPI-013 | FM-E-17 | Độ bao phủ | 36.enough/missing/outside,37,38 | V1 | 11C/11T D→11R/V12 | — | 15 | 1876/225 | 231/226/1313 |

### Kiểm M061/M064/M078

| Đại lượng | W | SC-19a | Region phù hợp |
|---|---|---|---|
| Receipt | 2/2 | 2/2 | 01C,04C,11C |
| Assignment | 16/18 occurrence | 1/2 occurrence | 01C,04C,10L |
| Direct Δ coverage | 5/5 | Mẫu 0 | 11T/11R, V12 |
| Fee coverage | 2/3 cặp | Mẫu 0 | 11T,12C |
| J coverage | 2/3 cặp | Mẫu 0 | 11T,12C |
| Residual coverage | 2/3 cặp | Mẫu 0 | 11T/11R, V12 |
| Timing coverage | 8/8 | Mẫu 0 | 11T/11R, V12 |
| Permission | Theo measure | Hoãn toàn kỳ phụ thuộc | 11W,12M,12W |

Receipt 2/2 không làm assignment thành 100%. Assignment coverage không thay coverage của từng đại lượng.

### Multiplicity và visibility

| Output | V1 | V2 | V3 | V4 | V5 | V6 primary | Tổng |
|---|---:|---:|---:|---:|---:|---:|---:|
| R | 4 | 12 | 1 | 0 | 1 | 0 | 18 |
| E | 5 | 2 | 1 | 2 | 2 | 0 | 12 |
| T | 4 | 7 | 2 | 12 | 1 | 0 | 26 |
| B | 7 | 10 | 4 | 1 | 0 | 0 | 22 |
| **Tổng** | **20** | **31** | **8** | **15** | **4** | **0** | **78** |

| Multiplicity | Distinct FLD | References |
|---|---:|---:|
| Một output | 57 | 57 |
| Hai output | 6 | 12 |
| Ba output | 3 | 9 |
| **Tổng** | **66** | **78** |

Chín shared fields giữ nguyên A009, A002, D005, D002, D003, A011, E002, EV001, A012.

### Secondary Visibility Verification Register

| Group | FLD | Output và Mapping IDs | Expected secondary level | Entry → Target | Result |
|---|---|---|---|---|---|
| S1 | A002,EV013–015 | R004,E021,T052,B057/059/060 | V1,V3 | Shared header→13K/F/T/D | PASS |
| S2 | D005 | R018,E026,T055 | V4 | 07O/09O→07T/09T→10U | PASS |
| S3 | D008,D009 | E022,023 | V4 | 09R→09T→10U | PASS |
| S4 | B005–010,B012 | R006–012 | V4,V5 | 07S/M→07T→10U | PASS |
| S5 | C003–004 | R013,014 | V4 | 07S→07T→10P/U | PASS |
| S6 | E004,E005 | B064,061 | V4 | 11C/W→04C hoặc 12W/10U | PASS |
| S7 | A012 | E030,T050 | V4,V5 | 08R→10L/P | PASS |
| S8 | SRC001–003 | T031–033 | V6 | 10F/P→10B | PASS |
| S9 | EV001–011 | E027,T034–043/056 | V6 | 09E/10U→10B | PASS |

D3-RV13 · 6 + 3 + 2 + 7 + 2 + 2 + 3 + 12 = 39 Mapping ID phân biệt trên 33 field. 39 mapping còn lại không thuộc S1–S9. Không sinh reference mới.

| Phân hoạch | Số lượng | Mapping ID |
| --- | --- | --- |
| S1 | 6 | M004, M021, M052, M057, M059, M060 |
| S2 | 3 | M018, M026, M055 |
| S3 | 2 | M022, M023 |
| S4 | 7 | M006, M007, M008, M009, M010, M011, M012 |
| S5 | 2 | M013, M014 |
| S6 | 2 | M061, M064 |
| S7 | 2 | M030, M050 |
| S8 | 3 | M031, M032, M033 |
| S9 | 12 | M027, M034, M035, M036, M037, M038, M039, M040, M041, M042, M043, M056 |
| — | 39 | M001, M002, M003, M005, M015, M016, M017, M019, M020, M024, M025, M028, M029, M044, M045, M046, M047, M048, M049, M051, M053, M054, M058, M062, M063, M065, M066, M067, M068, M069, M070, M071, M072, M073, M074, M075, M076, M077, M078 |

Hai tập không giao nhau và hợp thành M001–M078 theo khóa (output, FLD). Dấu — chỉ phần bù. Mức hiển thị phụ có thể trùng mức chính khi hành vi hoặc điều kiện sử dụng khác nhau.

### Applicability, usage và reverse trace

| Group | Điều kiện | Observed design evidence | Reverse trace | Quan hệ primary/secondary |
|---|---|---|---|---|
| S1 | Context có identity đã resolve | 06K,10K,11K và shared selector | 20→19→18→14, scope 02 | V1 nhận diện, V3 lựa chọn |
| S2 | Unit có basis được phép đọc | 07O/09O và 10U | I13 từ basis về usage | R/E V1, T V4; V4 giữ khả năng truy đầy đủ |
| S3 | Có Reason và site hợp lệ | 09R và 09T | 30→32→31→34 | Primary visibility của mã khác chức năng mở site |
| S4 | Cặp và miền tiền phù hợp | 07S/M, quantity và bridge | 27→34→25/28→claim | V2 detail, V4 lineage, V5 applicability |
| S5 | Có mốc hoặc vấn đề Timing | 07S,10P/U | 27→25→08 và evidence thời gian | V2 assessment, V4 event/zone/precision |
| S6 | Có inventory hoặc restriction cần giải trình | 11C/W,04C,12M/W | 36.publication→SLOT/DQ, 44→07 | V1 cảnh báo, V4 cause |
| S7 | Ledger cần giải trình | 08R,10L/P | 45→25/08→43/07 | E V5, T V1; V4 truy ledger, V5 khi cần |
| S8 | Người dùng mở thông tin kỹ thuật nguồn | 10P,10B | AP01, 01.bytes,08,43 | V1–3 giữ đường nghiệp vụ, V6 chi tiết |
| S9 | Người dùng mở selector/version/operation | 10U,10B | I06/I13,17/42,12→11→10 | V4 evidence, V6 thông tin kỹ thuật |

### Kiểm trường hợp trùng level

#### A002

A002 có primary V3.

Secondary V3 không tạo quan hệ mới, chỉ xác nhận công dụng lựa chọn context. Secondary V1 là mục đích nhận diện snapshot đang xem.

#### D005 tại OUT-T

Primary V4 đã bao gồm đường truy basis. Secondary V4 xác nhận độ đầy đủ của đường đi về căn cứ.

#### A012 tại OUT-E

Primary V5 quy định khi nào phải trình raw review. Secondary V5 giữ điều kiện cần giải trình trên đường detail. V4 cung cấp lineage.

V6 bổ sung byte interval, revision, operation hoặc selector. Vẫn truy được raw và claim nghiệp vụ ở V10. Chỉ mở chi tiết theo quyền.

<a id="s24"></a>

## 24. Bidirectional Traceability

Đọc xuôi theo UI → REQ → BR → BDR → FM → FLD → vùng. Đọc ngược từ M tại §23 qua FM, đối selector tại B và C, lấy cạnh typed theo RTM rồi lần lại UI, DW và phiếu §29. Một quan hệ G không thay cho T. AP là căn cứ đã duyệt, DR là nghĩa vụ UI suy ra từ hợp đồng.

### Nhu cầu, sự kiện khởi đầu, thao tác và phản hồi

| ID | Loại, role | Business need và rationale | Trigger, thông tin và hành động | Expected response |
|---|---|---|---|---|
| UI-01 | AP→DR · NV | Nhận diện cặp đủ căn cứ để tránh ghép sai | Tìm giao dịch, mở reference, H và hai Candidate | Trả quan hệ ghép, điều kiện 1:1 hoặc lý do chưa ghép |
| UI-02 | AP→DR · CV | Xác minh phía thiếu, cạnh tranh và lặp | Mở nhóm từ Exception, xem từng Candidate và occurrence | Phân biệt phía thiếu trong phạm vi đã rà, nhiều ứng viên và nhập lại |
| UI-03 | AP→DR · NV/CV | Truy từng lần xuất hiện để kiểm căn cứ | Chọn ghi nhận, mở export, receipt, projection và vị trí | Tái hiện đúng literal và locator nguyên gốc |
| UI-04 | AP→DR · NV/CV | Đọc số lần xuất hiện và số ứng viên ở đúng cấp | Mở căn cứ population, đối occurrence với Candidate | Trình số lượng theo từng grain, giải thích phần được tính chung |
| UI-05 | AP→DR · NV | Biết hai khoản tiền có thể so hay chưa | Mở I/P amount, M, currency, sự kiện, cơ sở | Trả eligibility và lý do thiếu điều kiện |
| UI-06 | AP→DR · NV | Hiểu chiều và độ lớn sai lệch | Xem Δ và d, truy hai số tiền được dùng | Giá trị chính xác, tolerance 0 VND, chỉ rõ hướng |
| UI-07 | AP→DR · CV | Rà Fee, J và phần tranh chấp | Mở từng item, claim và chứng từ đang có hiệu lực | Phân biệt khoản xác nhận, J0, thiếu hoặc tranh chấp |
| UI-08 | AP→DR · NV/CV | Tái lập phép tính từ tiền gốc | Mở thành phần Gross, Fee, J, Actual Net, Expected Net | Trả phép tính có căn cứ, r và classification hoặc dependency bị giữ mở |
| UI-09 | AP→DR · NV | Biết hai mốc có thể so được không | Mở mốc I/P, semantics, offset và precision | Trả eligibility Timing đúng sự kiện |
| UI-10 | AP→DR · CV | Rà hướng và ngưỡng thời gian | Đọc Δt, độ lớn, biên và Reason | Phân biệt trong/ngoài/thiếu, bảo toàn dấu |
| UI-11 | AP→DR · NV/CV | Truy căn cứ của phép tính thời gian | Chọn một mốc hoặc dependency thiếu | Trả raw timestamp, zone, source rule và hiệu lực |
| UI-12 | AP→DR · NV/CV | Biết ngày nghiệp vụ và kỳ báo cáo | Mở context và ngày từng phía | Giữ riêng ngày I/P, kỳ C và trường hợp chưa phân kỳ |
| UI-13 | AP→DR · NV | Hiểu status nguồn và kết luận tại T | Mở raw status, trạng thái chuẩn hóa và kết luận | Trả mapping có chứng từ, compatibility, outcome và basis |
| UI-14 | AP→DR · CV | Tìm lý do, vị trí và tranh chấp | Chọn Unit, primary/additional rồi từng site | Trả toàn bộ code, certainty, citation, câu hỏi và hướng rà |
| UI-15 | AP→DR · NV/CV | Lần lại outcome và rule đã sử dụng | Mở basis, sáu chiều, DT và evidence | Truy đúng usage tới input, và ngược lại từ input tới kết luận |
| UI-16 | AP→DR · NV/CV | Hiểu tác động của outcome và Reason lên tập tổng hợp | Chọn population hoặc loại outcome | Phân biệt Confirmed, Review, I/Q/O, Unit và vị trí |
| UI-17 | AP→DR · NV | Kiểm phân bố và tỷ lệ | Mở KPI-01–06, tử/mẫu và member | Trả đúng population, version, contribution và phần loại |
| UI-18 | AP→DR · CV | Đếm đúng Unit, mã và site | Từ KPI-07 mở từng Reason và Unit | Trả P/A/V theo population và từng vị trí |
| UI-19 | AP→DR · NV/CV | Kiểm tổng tiền, thời gian và độ phủ | Mở KPI-08–13, member, cause và evidence | Phân biệt đủ, thiếu, ngoài, quyền công bố và phép đo |
| UI-20 | AP→DR · NV/CV | Đọc lại kỳ và thay đổi giữa các bản | Chọn snapshot, predecessor và manifest | Trả kết quả theo đúng phiên bản, giải thích phần thay đổi |
| UI-21 | DR · NV/CV | Tránh đọc sai ngữ cảnh | Chọn hoặc thay phạm vi, kỳ, cutoff và version | Xác định rõ context và phần còn thiếu trước khi đọc hoặc lập đánh giá |
| UI-22 | DR · NV | Ngăn giao nhận nhầm gói | Chuẩn bị CSV, declaration, evidence, xem lại và xác nhận | Preview riêng, bind đúng payload khi xác nhận |
| UI-23 | DR · NV/CV | Biết dữ liệu nào thực sự được nhận | Tra request, delivery, receipt, inventory, DQ và raw hold | Phân biệt custody, receipt, lỗi, source coverage và assignment |
| UI-24 | DR · NV | Phục hồi đúng ý định sau lỗi | Tra request/attempt, xác định retry hay assessment mới | Trả trạng thái bền vững và hành động an toàn có căn cứ |
| UI-25 | DR · NV/CV | Tra cứu nhiều bước mà không mất ngữ cảnh | Tìm, lọc, sắp, mở chi tiết, quay lại | Giữ đúng K/s, tập kết quả, selection và hạn chế khi còn hợp lệ |
| UI-26 | DR · NV/CV | Xuất thông tin đúng phạm vi | Chọn phần cần xuất từ view được phép | Trả dữ liệu, version, coverage, restriction và locator tương ứng |

### Grain, state, restriction và recovery

| ID | Grain | Trạng thái và giới hạn | Error/recovery |
|---|---|---|---|
| UI-01 | Unit và Candidate | Chỉ cặp đủ điều kiện mới có phép so cấp cặp | Thiếu H hoặc cạnh tranh dẫn về căn cứ còn thiếu |
| UI-02 | Nhóm, Candidate và occurrence | Không chọn đại diện khi chưa đủ proof | Giữ mọi ghi nhận và câu hỏi phân bổ |
| UI-03 | Raw position trong projection | Phải chọn đúng j và locator | Không tìm thấy thì báo ngữ cảnh sai hoặc thiếu chứng cứ, không lấy bản gần nhất |
| UI-04 | Occurrence/Original/Candidate riêng | Không cộng các cấp với nhau | Truy tập member và trạng thái identity chưa xác minh |
| UI-05 | Record và cặp | Thiếu M, khác miền hoặc chưa hợp lệ | Giữ literal và lý do không thể so |
| UI-06 | Quantity của cặp | Δ chưa xác định khi thiếu eligibility | Đi tới thành phần chưa đủ, không hiển thị 0 giả |
| UI-07 | Economic item và từng claim | Giữ tranh chấp, không chọn một khoản tùy ý | Xem toàn bộ lời và thẩm quyền cần phân xử |
| UI-08 | Cặp cần cầu nối | Chỉ r được xác nhận mới dùng cho tổng | Giữ phần Fee hoặc J độc lập, hoãn phần phụ thuộc |
| UI-09 | Cặp và hai instant | Không đủ sự kiện/zone/precision thì không có Δt xác nhận | Xem mốc thiếu và chứng từ cần bổ sung |
| UI-10 | Elapsed quantity | So trước làm tròn, giữ hai biên | Mở raw và giải thích classification |
| UI-11 | Raw field và usage | Đúng timezone, version, precision | Chỉ ra dependency bị thiếu hoặc sai |
| UI-12 | Ngày mỗi phía và kỳ của K | Không ép ngày I/P hoặc tự phân kỳ | Giữ phần chưa phân kỳ và căn cứ cần xác minh |
| UI-13 | Status mỗi phía và Unit | Raw chưa đủ mapping giữ UNKNOWN theo quy tắc | Truy từ điển, hiệu lực và B khi cần |
| UI-14 | Unit × code × site | Một primary hợp lệ tối đa, không ép có mã | Ghi basis, câu hỏi hoặc missing site tương ứng |
| UI-15 | Field-level usage | Không suy dependency từ cùng snapshot | Thiếu usage bắt buộc thì nhận diện lỗi integrity |
| UI-16 | Unit theo population | Không cộng chồng các tập Reason | Xem membership và điều kiện vào tập |
| UI-17 | Unit theo measure | Mẫu 0 và thiếu nguồn có trạng thái riêng | Truy denominator, slot và publication cause |
| UI-18 | Unit/code/site | Citation trùng không tự tăng V | Truy alias hoặc giới hạn khi chưa xác định được site |
| UI-19 | Member đúng measure | Missing, outside, partial và withheld độc lập | Mở member và cause, giữ phần đủ |
| UI-20 | K/s và assessment version | Bản đã chốt không bị thay bằng dữ liệu hiện tại | Resolve lại đúng phiên bản hoặc báo không tồn tại |
| UI-21 | Scope/version hoặc intake identity | Không mặc định bản mới nhất thay bản đã chọn | Bổ sung context hoặc chọn lại |
| UI-22 | Request và payload part | Preview chưa phải receipt | Thiếu declaration thì giữ trạng thái chưa đủ, yêu cầu bổ sung đúng phần |
| UI-23 | Delivery, receipt, slot, raw position | Ghi nhận đúng phần thực nhận | Tra durable state, bổ sung proof hoặc truy lỗi |
| UI-24 | Request/run/attempt/generation | Không retry khi writer cũ chưa an toàn | Chỉ tra lại hoặc thử lại đúng điều kiện |
| UI-25 | View subset trong K/s | Không tái định nghĩa KPI bằng filter | Xóa/sửa bộ lọc, chọn lại đúng bản khi context không hợp lệ |
| UI-26 | Output và tập dữ liệu được phép | Cấm xuất sai bản hoặc vượt mức publication | Kiểm lại context, permission, lý do giữ lại |

### Owner, contract, verification và downstream

Quy ước trong cột FM sử dụng mã rút gọn, ví dụ `A28` là `FM-A-28`. Các Field ID đích được tra theo FM và C §25.3.

C6 chịu trách nhiệm trình bày trong tất cả các dòng. Cột owner ghi thêm thành phần cung cấp kết quả hoặc kiểm soát.

| ID | Output | Owner và contract trọng tâm | Source locator | Kiểm chứng tiếp theo | OQ liên quan |
|---|---|---|---|---|---|
| UI-01 | R | C2/C3 · A02/04/09/28 | C §§10–11 | DW-05,06 | 11 |
| UI-02 | E | C2/C3 · A22–30, D04 | C §§10–11,18 | DW-06,12 | 08,11 |
| UI-03 | T | C1/C4 · A05–07, AP01 | B L1018 | DW-20 | — |
| UI-04 | B | C2/C5 · A22–28, E03 | B §17, C §19 | DW-06,16 | 11 |
| UI-05 | R | C3 · B01–06/09 | C §13 | DW-23 | 12 |
| UI-06 | R/B | C3/C5 · B09/10, E13 | C L791,1169 | DW-23 | 12 |
| UI-07 | E | C3 · A13/14, B07/08 | C §14 | DW-07,08 | 08,12 |
| UI-08 | T/B | C3/C5 · B11–16, E14/15 | C L827–878 | DW-07,08,15 | 12 |
| UI-09 | R | C3 · C03/05 | C L895–919 | DW-10 | 13 |
| UI-10 | E | C3 · C05/06, D04 | C L919–931 | DW-10 | 13 |
| UI-11 | T | C3/C4 · C01–05, AP08 | B §12.3, C §15 | DW-10,21 | 13 |
| UI-12 | B | C3/C5 · C04, E18 | DE L118 | DW-10,19 | 10 |
| UI-13 | R | C3 · D01–07 | C §§16–17 | DW-09 | 01–03 |
| UI-14 | E | C3 · D08–12, AP07 | C §§17–18 | DW-08,11 | 06,08 |
| UI-15 | T | C3/C4 · D04–07, AP08 | C §24 | DW-21 | 08 |
| UI-16 | B | C3/C5 · D06–11, E01/02 | DE L115–116 | DW-11,15 | 06 |
| UI-17 | R/B | C5 · E01–10, AP11/12 | C L1161–1166 | DW-14,15,18 | 07,09,10 |
| UI-18 | E/B | C3/C5 · D09/10, E11 | C L1122–1135 | DW-11,15 | 06 |
| UI-19 | T/B | C5 · E12–17, AP12/16 | C §§19–20 | DW-07,15,16,23 | 08,12,13 |
| UI-20 | RETB | C4/C5 · A21, E04/18–21, AP10 | C §§21–24 | DW-17,19,22 | 07,10 |
| UI-21 | RETB | C4 · J04–06/13, AP10/11 | C L161,1411–1439 | DW-01,19 | 07,10 |
| UI-22 | Input→T | C1/C4 · J04/16/07 | A L146–148, C §6 | DW-01,02 | 11 |
| UI-23 | T/E/B | C1/C2/C4/C5 · A31, E21, AP13/15 | C §§6–9,11 | DW-02,12,13 | 11 |
| UI-24 | RETB | C4 · J06/13, AP13/14 | C §§22–23 | DW-03,04,19 | — |
| UI-25 | RETB | C4/C6 · J05/06/13–15 | A §§8–9, C §20.2 | DW-20–22 | — |
| UI-26 | RETB | C4/C5/C6 · AP16, J13–15 | A L141–143, C L1437 | DW-22 | 04,05 |

### Hai mươi REQ và 59 liên kết BR

| UI | REQ | BR | BDR trực tiếp | Nguồn G | Output | View | DW |
| --- | --- | --- | --- | --- | --- | --- | --- |
| UI01 | REQ-A-01 | A01–03 | 01,02,03,10,11,12 | — | R | 06,07 | 05,06 |
| UI02 | REQ-A-02 | A02–05 | 01,02,03,04,10,11,12,13 | — | E | 08,09 | 06,12 |
| UI03 | REQ-A-03 | A01–05 | 01,02,03,04,10,11,12,13 | — | T | 10 | 01,20 |
| UI04 | REQ-A-04 | A03–05 | 01,02,04,12,13 | — | B | 11,12 | 15,16 |
| UI05 | REQ-B-01 | B01,02 | 04,05,11 | — | R | 07 | 05,23 |
| UI06 | REQ-B-02 | B02,03 | 05,14 | — | R,B | 07,12 | 23 |
| UI07 | REQ-B-03 | B04,05 | 05,06,07,13,14 | — | E | 09 | 07,08 |
| UI08 | REQ-B-04 | B01–05 | 04,05,06,07,11,13,14 | — | T,B | 10,12 | 07,21 |
| UI09 | REQ-C-01 | C01,02 | 04,08,11,13 | — | R | 07 | 10 |
| UI10 | REQ-C-02 | C03 | 08,14 | — | E | 09 | 10 |
| UI11 | REQ-C-03 | C01–04 | 04,08,11,13,14,17 | — | T | 10 | 10,21 |
| UI12 | REQ-C-04 | C04 | 08,17 | — | B | 11,12 | 10,15 |
| UI13 | REQ-D-01 | D01,D03 | 04,09,10,13,14,15 | — | R | 07 | 09 |
| UI14 | REQ-D-02 | D02,D04,D05 | 01,11,13,14,15,16 | — | E | 08,09 | 08,11 |
| UI15 | REQ-D-03 | D01–05 | 01,04,09,10,11,13,14,15,16 | — | T | 10 | 21 |
| UI16 | REQ-D-04 | D02–05 | 01,09,10,11,13,14,15,16 | — | B | 11,12 | 11,15 |
| UI17 | REQ-E-01 | E01,02,06,07 | 10,11,14,15,17,18 | E02→17, E07→13 | R,B | 06,11 | 14,15 |
| UI18 | REQ-E-02 | E03 | 15,16,18 | — | E,B | 08,12 | 11 |
| UI19 | REQ-E-03 | E04,05,07 | 05,06,07,08,13,14,17,18 | E07→13 | T,B | 10,12 | 15,16,23 |
| UI20 | REQ-E-04 | E01,06,07 | 10,11,14,15,17,18 | E07→13 | R,E,T,B | 01,13 | 17,19 |

UI15 → REQ-D-03 → BR-D-05 → BDR-11 là quan hệ trực tiếp, kiểm cả hai chiều qua DW21 và U14. Dùng C L1697–1766, HAND L36–61 và RTM L19–92. Mã A01–03 mở thành BR-A-01 đến BR-A-03. Dãy B01,02 dùng cùng tiền tố. BDR ghi hai số cuối.

### UI requirements bổ sung

| UI | Requirement | Owner | View | Evidence |
|---|---|---|---|---|
| 21 | Chọn context và version | C4/C6 | 01,13 | DW19,22 |
| 22 | Preview và xác nhận intake | C1/C6 | 02,03 | DW01–03 |
| 23 | Receipt, inventory, raw hold | C1/C2/C4 | 03,04,10 | DW02,12,13 |
| 24 | Processing và recovery | C4/C6 | 05 | DW03,04 |
| 25 | Filter, search, sort, detail, return | C6 | 06–12 | DW21,22 |
| 26 | Export có kiểm soát | C4/C6 | 14 | DW22 |

### 26 BR × 18 BDR · 77 quan hệ T và 2 G

| BR | Direct BDR | Indirect BDR |
|---|---|---|
| A01 | 03,11 | — |
| A02 | 03,10,11 | — |
| A03 | 01,02,12 | — |
| A04 | 04,12 | — |
| A05 | 02,12,13 | — |
| B01 | 04,05,11 | — |
| B02 | 05 | — |
| B03 | 05,14 | — |
| B04 | 05,06,07,13 | — |
| B05 | 06,07,13,14 | — |
| C01 | 04,08,11 | — |
| C02 | 08,13 | — |
| C03 | 08,14 | — |
| C04 | 08,17 | — |
| D01 | 04,09,13 | — |
| D02 | 13,14,16 | — |
| D03 | 09,10,14,15 | — |
| D04 | 15,16 | — |
| D05 | 01,11,13,14,15,16 | — |
| E01 | 10,11,15,17,18 | — |
| E02 | 15,18 | 17 |
| E03 | 15,16,18 | — |
| E04 | 05,06,07,13,18 | — |
| E05 | 08,14,18 | — |
| E06 | 10,14,17 | — |
| E07 | 17,18 | 13 |

### Đường truy trực tiếp và gián tiếp cùng tồn tại

Hai trường hợp cần giữ đồng thời T/G:

| REQ | BDR | Direct provenance | Indirect provenance |
|---|---|---|---|
| REQ-E-01 | 17 | E01, E06, E07 | E02 |
| REQ-E-03 | 13 | E04 | E07 |

Ngoài ra:

- REQ-E-01 nhận BDR-13 gián tiếp qua E07.
- REQ-E-04 nhận BDR-13 gián tiếp qua E07.

Trong phép hợp, một BDR đã xuất hiện trực tiếp vẫn cần giữ provenance gián tiếp tương ứng.

### Sổ phụ thuộc · 86 cặp FM/FLD và 410 cạnh

Mỗi phần tử cột input là một cạnh đến FM ở cùng dòng. Cặp BR→BDR ghi theo RTM, đọc theo cùng tiền tố như A-03→01. Cột M tra thẳng §23. Nếu không có M trực tiếp, lần theo cột input tới field tiêu thụ và owner. Không tự thêm output cho field trung gian.

| Mapping | Target | Input trực tiếp | BR→BDR (loại) | Mapping UI |
| --- | --- | --- | --- | --- |
| FM-A-01 | FLD-I-001 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 | A-03→01 (T) | — |
| FM-A-02 | FLD-I-002 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 | A-01→03 (T) | — |
| FM-A-03 | FLD-P-001 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 | A-03→01 (T) | — |
| FM-A-04 | FLD-P-002 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 | A-01→03 (T) | — |
| FM-A-05 | FLD-SRC-001 | SRC-EXPORT.label | A-03→01/02 (T), A-05→02 (T) | M031 |
| FM-A-06 | FLD-SRC-002 | FLD-SRC-001, SRC-EXPORT.position | A-03→01/02 (T), D-05→01 (T) | M032 |
| FM-A-07 | FLD-SRC-003 | FLD-SRC-002, SRC-EXPORT.record | A-05→02/13 (T) | M033 |
| FM-A-08 | FLD-EV-001 | EV-DOC.locator | D-02→13 (T) | M027, M056 |
| FM-A-09 | FLD-EV-002 | FLD-EV-001, EV-H.system_scope | A-01→03 (T) | M034 |
| FM-A-10 | FLD-EV-003 | FLD-EV-001, EV-L.original_occurrences | A-03→02/12 (T), A-05→02/12/13 (T) | M035 |
| FM-A-11 | FLD-EV-004 | FLD-EV-001, EV-X.event_finding | A-04→04/12 (T) | M036 |
| FM-A-12 | FLD-EV-005 | FLD-EV-001, EV-M.semantics | B-01→04/05 (T), C-02→08/13 (T) | M037 |
| FM-A-13 | FLD-EV-006 | FLD-EV-001, EV-F.item_amount | B-04→06/13 (T) | M038 |
| FM-A-14 | FLD-EV-007 | FLD-EV-001, EV-J.item_signed | B-04→07/13 (T) | M039 |
| FM-A-15 | FLD-EV-008 | FLD-EV-001, EV-SI.meaning_validity | D-01→09/13 (T) | M040 |
| FM-A-16 | FLD-EV-009 | FLD-EV-001, EV-SP.meaning_validity | D-01→09/13 (T) | M041 |
| FM-A-17 | FLD-EV-010 | FLD-EV-001, EV-B.event_at_T | D-01→09/13 (T), D-02→13 (T) | M042 |
| FM-A-18 | FLD-EV-011 | FLD-EV-001, EV-SCOPE.declaration | E-06→10/17 (T) | M043 |
| FM-A-19 | FLD-EV-012 | FLD-EV-001, EV-REVIEW.observation | D-05→13/16 (T) | — |
| FM-A-20 | FLD-A-001 | FLD-EV-011, FLD-SRC-001 | E-06→10/17 (T) | M058 |
| FM-A-21 | FLD-A-002 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | E-06→14/17 (T), D-05→14 (T) | M004, M021, M052 |
| FM-A-22 | FLD-A-003 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 | A-03→01/02/12 (T), A-05→02/12/13 (T) | M044 |
| FM-A-23 | FLD-A-004 | FLD-A-003, FLD-EV-003, FLD-SRC-003 | A-03→01/12 (T) | M045 |
| FM-A-24 | FLD-A-005 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 | A-05→02/12/13 (T) | M046 |
| FM-A-25 | FLD-A-006 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 | A-03→02/12 (T), A-05→02/12 (T) | M047 |
| FM-A-26 | FLD-A-007 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 | A-03→01/02/12 (T), A-04→12 (T), A-05→02/12 (T) | M048 |
| FM-A-27 | FLD-A-008 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 | A-02→10/11 (T), A-03→01/02 (T), D-05→01/11 (T) | M049 |
| FM-A-28 | FLD-A-009 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 | A-01→03/11 (T), A-02→03/10/11 (T), D-05→11/15 (T), E-01→10/11/15 (T) | M001, M020, M051 |
| FM-A-29 | FLD-A-010 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 | D-03→10/15 (T), E-01→10/15 (T) | M002 |
| FM-A-30 | FLD-A-011 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 | A-02→03/10/11 (T), D-05→11 (T) | M003, M028 |
| FM-A-31 | FLD-A-012 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 | D-05→01/11/14 (T), E-06→14/17 (T) | M030, M050 |
| FM-B-01 | FLD-I-003 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | — |
| FM-B-02 | FLD-I-004 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | — |
| FM-B-03 | FLD-P-003 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | — |
| FM-B-04 | FLD-P-004 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | — |
| FM-B-05 | FLD-B-001 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 | B-01→05 (T), E-04→05 (T) | — |
| FM-B-06 | FLD-B-002 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 | B-01→04/05 (T) | — |
| FM-B-07 | FLD-B-003 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | B-04→05/06/13 (T), E-04→05/06/13 (T) | — |
| FM-B-08 | FLD-B-004 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | B-04→07/13 (T), E-04→07/13 (T) | — |
| FM-B-09 | FLD-B-005 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 | B-01→04/05/11 (T), B-02→05 (T), B-03→05/14 (T) | M006 |
| FM-B-10 | FLD-B-006 | FLD-B-005 | B-02→05 (T) | M007 |
| FM-B-11 | FLD-B-007 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | B-04→05/13 (T) | M008 |
| FM-B-12 | FLD-B-008 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | B-04→05/13 (T) | M009 |
| FM-B-13 | FLD-B-009 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) | M010 |
| FM-B-14 | FLD-B-010 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) | M011 |
| FM-B-15 | FLD-B-011 | FLD-B-010 | E-04→18 (T) | — |
| FM-B-16 | FLD-B-012 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 | B-05→06/07/13/14 (T) | M012 |
| FM-C-01 | FLD-I-006 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 | C-02→08 (T) | — |
| FM-C-02 | FLD-P-006 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 | C-02→08 (T) | — |
| FM-C-03 | FLD-C-001 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 | C-01→04/08 (T), C-02→08/13 (T) | — |
| FM-C-04 | FLD-C-002 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 | C-04→08/17 (T) | — |
| FM-C-05 | FLD-C-003 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 | C-01→04/08/11 (T), C-02→08 (T), C-03→08/14 (T) | M013 |
| FM-C-06 | FLD-C-004 | FLD-C-003, FLD-C-001, FLD-A-009 | C-03→08/14 (T) | M014 |
| FM-D-01 | FLD-I-005 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 | D-01→09 (T) | — |
| FM-D-02 | FLD-P-005 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 | D-01→09 (T) | — |
| FM-D-03 | FLD-D-001 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 | D-01→04/09/13 (T) | M015 |
| FM-D-04 | FLD-D-002 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 | A-05→13 (T), B-05→13/14 (T), C-03→14 (T), D-01→09/13 (T), D-02→13/14/16 (T) | M005, M053 |
| FM-D-05 | FLD-D-003 | FLD-D-002, FLD-A-010, FLD-A-002 | D-03→09/10/14/15 (T) | M016, M054 |
| FM-D-06 | FLD-D-004 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 | D-03→15 (T) | M017 |
| FM-D-07 | FLD-D-005 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 | D-03→14/15 (T), D-05→14/15 (T) | M018, M026, M055 |
| FM-D-08 | FLD-D-006 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 | D-02→13/16 (T), D-04→15/16 (T), D-05→13/15/16 (T) | M024 |
| FM-D-09 | FLD-D-007 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 | D-02→14/16 (T), D-04→15/16 (T), E-03→15/16/18 (T) | M025 |
| FM-D-10 | FLD-D-008 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 | D-04→15/16 (T), E-03→15/16/18 (T) | M022 |
| FM-D-11 | FLD-D-009 | FLD-D-007, FLD-D-008, FLD-D-006 | D-04→15/16 (T) | M023 |
| FM-D-12 | FLD-D-010 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 | D-05→13/15/16 (T) | M029 |
| FM-E-01 | FLD-E-001 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | E-01→10/15/17/18 (T), E-06→10/14/17 (T) | M062 |
| FM-E-02 | FLD-E-002 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 | E-02→15/18 (T), E-03→15/16/18 (T) | M019, M065 |
| FM-E-03 | FLD-E-003 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 | E-01→15/17/18 (T), E-03→15/16/18 (T), E-04→05/06/07/13/18 (T), E-05→08/14/18 (T), E-07→17/18 (T), E-07→13 (G) | M063 |
| FM-E-04 | FLD-E-004 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 | E-06→10/14/17 (T), E-07→17/18 (T), E-07→13 (G) | M064 |
| FM-E-05 | FLD-KPI-001 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 | E-01→10/11/15/17/18 (T) | M066 |
| FM-E-06 | FLD-KPI-002 | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T), E-02→17 (G) | M067 |
| FM-E-07 | FLD-KPI-003 | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T) | M068 |
| FM-E-08 | FLD-KPI-004 | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T) | M069 |
| FM-E-09 | FLD-KPI-005 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 | E-02→15/18 (T), E-03→15/16/18 (T) | M070 |
| FM-E-10 | FLD-KPI-006 | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-01→10/15/18 (T), E-02→15/18 (T) | M071 |
| FM-E-11 | FLD-KPI-007 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 | E-03→15/16/18 (T) | M072 |
| FM-E-12 | FLD-KPI-008 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 | E-04→05/13/18 (T) | M073 |
| FM-E-13 | FLD-KPI-009 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 | E-04→05/18 (T) | M074 |
| FM-E-14 | FLD-KPI-010 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 | E-04→06/07/13/18 (T) | M075 |
| FM-E-15 | FLD-KPI-011 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 | E-04→05/06/07/13/18 (T) | M076 |
| FM-E-16 | FLD-KPI-012 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 | E-05→08/14/18 (T) | M077 |
| FM-E-17 | FLD-KPI-013 | FLD-E-003, FLD-E-004, FLD-E-001 | E-07→17/18 (T) | M078 |
| FM-E-18 | FLD-EV-013 | FLD-EV-011 | C-04→17 (T), E-06→17 (T) | M057 |
| FM-E-19 | FLD-EV-014 | FLD-EV-011 | E-06→14/17 (T) | M059 |
| FM-E-20 | FLD-EV-015 | FLD-EV-011 | E-06→14/17 (T) | M060 |
| FM-E-21 | FLD-E-005 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 | E-06→10/17 (T) | M061 |

<a id="s25"></a>

## 25. Visual Design, Accessibility and Feasibility

VIS-B · light navy, mật độ vừa. Ưu tiên khả năng đọc tiếng Việt, giữ dấu và phân biệt bằng nhãn chữ. Đánh giá tính khả thi trên thiết kế. Chưa đo contrast thực, thao tác bàn phím, clipboard hoặc screen reader trong trình duyệt.

### Typography

Đề xuất ưu tiên font hệ thống hỗ trợ đầy đủ Unicode tiếng Việt.

| Thành phần | Đề xuất |
|---|---|
| Tiêu đề trang | 22–26 px tương đương |
| Tiêu đề nhóm | 16–18 px tương đương |
| Nội dung | 14–16 px tương đương |
| Bảng | 14–15 px tương đương |
| Chỉ tiêu chính | 26–32 px tương đương |
| ID, literal và locator | Kiểu monospace khi cần đối chiếu |

Đây là định hướng kích thước tương đối. Không yêu cầu cài font mới hoặc CSS riêng trong scope hiện tại.

### Spacing và density

Đề xuất sử dụng khoảng cách tương đối theo các mức 4, 8, 12, 16 và 24 px khi khả năng trình bày cho phép.

- Khoảng nhỏ giữa label và value.
- Khoảng vừa giữa các trường liên quan.
- Khoảng lớn giữa các nhóm tài chính, evidence và action.
- Không đặt hai nút xác nhận ghi khác mục đích sát nhau.
- Bảng dài mở detail theo dòng, giảm số cột mặc định.

### Color palette — PROPOSED

| Vai trò | Màu đề xuất | Nhãn đi kèm |
|---|---|---|
| Navigation / primary | Xanh đậm `#17365D` | Tiêu đề, hành động chính |
| Text | `#172033` | Nội dung |
| Background | `#F5F7FA` | Nền trang |
| Surface | `#FFFFFF` | Bảng và vùng thông tin |
| Confirmed | `#166534` | ✓ Đã xác nhận |
| Attention | `#854D0E` | ! Cần xác minh |
| Blocking | `#991B1B` | × Bị chặn |
| Information | `#1E40AF` | i Thông tin |
| Historical | `#475569` | Bản lịch sử |

Màu xanh và đỏ không được tự động áp dụng cho số tiền dương/âm để ngụ ý tốt/xấu. Dấu và chiều nghiệp vụ phải được hiển thị trực tiếp.

Chưa kiểm tỷ lệ tương phản trên giao diện chạy thật.

### Monetary alignment

```text
Khoản                         Số tiền (VND)
──────────────────────────────────────────
Gross                              100.000
Phí xác minh                         1.000
Điều chỉnh có dấu                       0
Net dự kiến                         99.000
Net thực nhận                       99.000
Số dư                                    0
```

Tiền căn phải. Cột header ghi đơn vị. Giá trị có dấu dùng dấu rõ ràng. Không rút gọn số tiền thành `100K` trong bảng dùng để đối chiếu.

### Long ID và literal

- Cho phép xem toàn bộ ID bằng vùng mở rộng.
- Không mất ký tự cuối khi thu hẹp bảng.
- Cho phép sao chép giá trị nguyên văn nếu khả năng nền tảng hỗ trợ.
- Tách hiển thị khoảng trắng khỏi nội dung thực.
- Cho phép xuống dòng đối với evidence dài.
- Không chỉ dựa vào hover để xem thông tin bắt buộc.

### Keyboard và accessibility

Đề xuất:

- Thứ tự focus tương ứng với luồng đọc.
- Label rõ cho từng trường.
- Action có tên đầy đủ, không chỉ dùng icon.
- Nút bị chặn có lời giải thích gần vị trí thao tác.
- Có đường quay lại rõ ràng.
- Thông tin giữ được ý nghĩa khi mất màu.
- Form có hành động xác nhận rõ ràng.
- Các bảng có tiêu đề cột và đơn vị.
- Lỗi diễn đạt bằng đối tượng, vấn đề, ảnh hưởng và hành động phù hợp.

Keyboard operation, focus behavior sau rerun, khả năng đọc bằng công cụ hỗ trợ và contrast là `NOT_VERIFIED` ở runtime.

### Streamlit feasibility

| Mong muốn UX | Giải pháp đề xuất trong S2 | Giới hạn cần kiểm sau |
|---|---|---|
| Điều hướng chính | Page và bộ chọn khu vực | Khôi phục context |
| Shared context | Vùng đầu trang dùng chung | Đồng bộ giữa page |
| Form nhập | Form và bước xác nhận | Rerun, double submit |
| Danh sách | Bảng và bộ lọc | Dung lượng, selection |
| Detail | Khu vực mở rộng hoặc view con | Giữ dòng đã chọn |
| Dashboard | Metric, cột, bảng, chart đơn giản | Responsive và độ chính xác |
| Evidence | Bảng và lựa chọn theo cấp | Truy vấn selector đúng s |
| History | Danh sách version và preview | Stale selection |
| Export | Xem trước và tải phần được phép | Permission và round-trip |

Không yêu cầu framework hoặc dịch vụ bổ sung. Các chi tiết phụ thuộc phiên bản Streamlit cụ thể tiếp tục được giữ ở mức đề xuất.

### Căn cứ lựa chọn IA · đánh giá thiết kế đã duyệt

### Phương pháp

Áp dụng thang điểm 1–5 và trọng số được duyệt.

| Điểm | Diễn giải sử dụng trong proposal |
|---:|---|
| 1 | Có bất lợi lớn |
| 2 | Cần xử lý nhiều hạn chế |
| 3 | Đáp ứng nhưng có trade-off đáng kể |
| 4 | Phù hợp tốt trong bối cảnh demo |
| 5 | Có lợi thế rõ theo tiêu chí đánh giá |

Giả định chung:

- Cùng hai vai trò.
- Cùng dữ liệu synthetic và approved scope.
- Cùng 14 view nghiệp vụ.
- Cùng cơ chế context, evidence và publication.
- Cùng nền tảng S2.
- Chưa có dữ liệu đo usability hoặc performance thực tế.

### Bảng điểm

| Tiêu chí | Trọng số | IA-A | IA-B | IA-C |
|---|---:|---:|---:|---:|
| Business usability | 20% | 4 | 4 | 5 |
| Accuracy | 20% | 5 | 5 | 5 |
| Traceability | 15% | 4 | 5 | 5 |
| Error prevention | 15% | 5 | 3 | 4 |
| Cognitive load | 10% | 3 | 4 | 4 |
| Streamlit feasibility | 10% | 4 | 4 | 4 |
| Maintainability | 5% | 4 | 4 | 4 |
| Demo MVP scope | 5% | 5 | 5 | 4 |
| **Tổng** | **100%** | **4,30** | **4,25** | **4,55** |

### Quy ước đếm

Các con số dưới đây là **ước lượng thao tác từ thiết kế**.

- Một lần chọn page, tab, dòng hoặc nút được tính một bước.
- Nhập một chuỗi vào trường được tính một bước.
- Quan sát thông tin đã nằm trên màn hình được tính 0 bước.
- Số lần đổi context chỉ tính thay đổi bản nghiệp vụ K/s.
- Mở detail hoặc đổi page trong cùng snapshot không tính là thay đổi K/s.
- Đầu vào sử dụng cùng trạng thái dữ liệu tương ứng cho cả ba phương án.

Khi đã có snapshot, điểm bắt đầu mặc định là A1 của IA-A, B4 của IA-B và P1 của IA-C, ngoại trừ task có điểm bắt đầu riêng được nêu rõ.

### Số bước và context switches

Mỗi ô ghi `số bước / số lần đổi K/s`.

| UX task | IA-A | IA-B | IA-C |
|---|---:|---:|---:|
| UX-01 Tìm reference `0012` | 3/0 | 3/0 | 2/0 |
| UX-02 Xác định phiên bản đang xem | 0/0 | 0/0 | 0/0 |
| UX-03 Nhận biết thiếu P trước khi đọc KPI | 0/0 | 0/0 | 0/0 |
| UX-04 Tìm chứng từ khoản phí IT-027 | 3/0 | 2/0 | 3/0 |
| UX-05 Giải thích outcome khác primary | 3/0 | 2/0 | 2/0 |
| UX-06 Trở về danh sách đang lọc sau khi xem raw | 3/0 | 3/0 | 3/0 |
| UX-07 Giải thích KPI bị hoãn | 3/0 | 2/0 | 3/0 |
| UX-08 Mở lại snapshot cũ | 3/1 | 3/1 | 3/1 |
| **Tổng ước lượng** | **18/1** | **15/1** | **16/1** |

Tổng là phép cộng tám task độc lập, không đại diện một phiên sử dụng liên tục.

UX-07 · từ cảnh báo 11W mở 12M, xem 12C/12W, chọn 12A rồi 10P/10U theo chứng cứ và trở về qua 10B. Số bước ước lượng theo task nghiệp vụ. Đây không phải phép đo click hay thời gian sử dụng.

<a id="s26"></a>

## 26. Findings, Open Questions and Limitations

PO đã chấp nhận D.1 với TR-02, D.2 với D2-RV01–08 và D.3 với D3-RV01–14. REV-004D-D3-01–05 và D3-F-01 SATISFIED AT DESIGN LEVEL theo G-D4. Bảng hợp nhất ở §01 xác định vị trí áp dụng. Việc xử lý lỗi tài liệu không thay đổi OQ, dữ liệu, quyết định nghiệp vụ hoặc trạng thái nghiệm thu D.4.

### Đối chiếu nhãn của CF-004D-01

Cụm số liệu tại G-D4 §18 có thứ tự nhãn khác với PACK L403–407, C L741, WF-04 và 07_D3_RV01-12.md §32.2. Để kiểm chứng mà không đổi fixture, dùng đúng grain trong các nguồn đã duyệt ở §13, DW12 và U08. Có hai vị trí raw truy được, hai file đã nhận, một occurrence đã gán và một occurrence giữ chờ. Chỉ một Unit được rà, chưa có Unit thành công. Không dùng tử số assignment làm tử số receipt. Điểm lệch nhãn được trình lại PO và Reviewer cùng tài liệu.

### Governance và giới hạn lịch sử

| Nội dung | Trạng thái bảo toàn |
|---|---|
| Phase 3 | DONE WITH APPROVED EXCEPTIONS |
| TASK-003E | DONE WITH APPROVED EXCEPTION |
| E-AC | PARTIAL |
| P3-AC-03 | PARTIAL |
| P3-AC-05 | NOT_VERIFIED |
| Frozen baseline | DS-01/SC-00/v1, CHG-027 |
| Raw occurrences | 18 |
| Variants | 54 |
| Snapshots | 59 |
| Historical raw projection | 59/59 |
| Independent business verification | 0/59 |
| Expected/actual | NOT_PERFORMED |
| Actual v1–v3 | PARTIAL DELIVERY |

### Các finding lịch sử

| Finding | Nội dung | Status |
|---|---|---|
| REV-003E-07 | 171 record evidence g/l | OPEN |
| REV-003E-08 | 88 record thiếu issuer | OPEN |
| REV-003E-09 | Receipt lịch sử sai scope/version/count | OPEN |
| REV-003E-10 | Business verification toàn trình chưa hoàn tất | OPEN |

Căn cứ VR L115–118, C L2024–2031.

Không mở sealed actual và không tái kiểm implementation lịch sử.

### Kiểm kê UAT lịch sử

Đối chiếu RTM L408–613 với ID tại Business UAT. Fixture trực tiếp chỉ chứng minh thuộc tính có trong scenario.

| Nhóm | IDs | Direct fixture | Without direct fixture |
|---|---:|---:|---:|
| A | 17 | 2 | 15 |
| B | 26 | 2 | 24 |
| C | 25 | 8 | 17 |
| D | 62 | 12 | 50 |
| E | 51 | 9 | 42 |
| F | 25 | 19 | 6 |
| **Tổng** | **206** | **52** | **154** |

Đã xác định đủ 206 distinct ID và kiểm được mã ca tại 206 locator, kể cả các dòng nguồn dùng mã rút gọn không có prefix `UAT-`.

Đây là kiểm tra traceability tài liệu.

### OQ-F-01–13

| OQ | Vấn đề | Nghĩa vụ UI | Trạng thái |
|---|---|---|---|
| 01 | Từ điển trạng thái nguồn thật | Giữ raw, version, UNKNOWN | OPEN |
| 02 | Chính sách hủy | Không tự quyết định CANCELLED | OPEN |
| 03 | Thời hạn PENDING | Không tạo quá hạn | OPEN |
| 04 | Người nhận cuối kỳ | Giữ hai vai trò demo | OPEN |
| 05 | Phương thức bàn giao | EX-B trong phạm vi design | OPEN |
| 06 | Ưu tiên xử lý | Không dùng tier làm SLA | OPEN |
| 07 | Scope chồng lấn | Thiếu proof giữ riêng | OPEN |
| 08 | Version nguồn tranh chấp | Giữ hai claim và hạn chế | OPEN |
| 09 | Midpoint rounding | Giữ phân số exact | OPEN |
| 10 | Kỳ kế toán và hồi tố | Giữ C/T/version | OPEN |
| 11 | H/L/X và danh tính | Không suy identity | OPEN |
| 12 | Cơ sở tiền, Fee/J thật | Dùng authority phù hợp | OPEN |
| 13 | Event, precision, zone, SLA thật | Không suy timestamp hoặc SLA | OPEN |

Authority và owner kế thừa HU L169–181, C L2039–2051.

### Kết quả kiểm lịch sử C

| Population | PASS | PARTIAL |
|---|---:|---:|
| C.3 verification | 381 | 1 |
| C.4 walkthrough | 21 | 1 |
| C.4 snapshot verification | 58 | 1 |

Đã đếm lại register 22 WT và 59 snapshot từ C L2110–2131,2141–2199.

WT02 và S02 phản ánh cùng giới hạn REV-003E-09.

DW13 kế thừa đúng giới hạn này.

Không phát sinh business verification mới. Không dùng D.3 PASS để đóng lịch sử.

Bằng chứng lịch sử theo CHG-030. SC-01a/v1, WT-02, S02 và DW13 giữ PARTIAL do REV-003E-09. Kết quả W là expected theo fixture. Không dựng actual, không chạy đối chiếu expected/actual hoặc nâng 0/59.

<a id="s27"></a>

## 27. Design Walkthrough Verification

Walkthrough trên giấy. Mỗi DW dùng đúng role, K, fixture và version nêu trong ca. Điều kiện vào là quyền đọc hợp lệ và dữ liệu được mô tả trong fixture. Nhánh intake có thể chưa có snapshot. Dùng entry và vùng trong bảng dưới cùng các bước chi tiết. PASS chỉ xác nhận hành vi mô tả, không chứng minh ứng dụng chạy. A/B/C theo §04, không dùng D. Liên kết UAT là phép đảo chính xác của §29.

| DW | Scenario | Entry và vùng kiểm | UAT | Mức thiết kế |
| --- | --- | --- | --- | --- |
| [DW01](#dw01) | Valid intake | 02I/E/T → 03A/R/L → 04C | U01 | PASS |
| [DW02](#dw02) | SC-18a–e | 02W → 04T → 10P | U01 | PASS |
| [DW03](#dw03) | Replay | 03L → 05R/S → 13D | U01, U15 | PASS |
| [DW04](#dw04) | Retry | 05R/S/W/A | U01, U15 | PASS |
| [DW05](#dw05) | S1 | 06T → 07S/O → 10P | U02 | PASS |
| [DW06](#dw06) | SC02–04 | 06T → 07I/P/O/T → 10P/O/A/U | U03 | PASS |
| [DW07](#dw07) | F1,F2,08a | 07M → 07T → 10U → 12F/T/C | U04, U12 | PASS |
| [DW08](#dw08) | SC08b/c/d | 08T → 09O/R/E/M → 10U | U04, U05 | PASS |
| [DW09](#dw09) | SC12 | 07S/O → 10U | U05 | PASS |
| [DW10](#dw10) | SC10–11 | 07S/T → 10P/U | U06, U12 | PASS |
| [DW11](#dw11) | X1,13,14a/b | 11R → 08P/T → 09R/T | U07, U11 | PASS |
| [DW12](#dw12) | SC19a | 04C/T → 10L/P → 08R | U08 | PASS |
| [DW13](#dw13) | SC15b,01a | 03R → 04C → 11W | U08, U09, U15 | PARTIAL |
| [DW14](#dw14) | SC15a | 11C → 12M/W | U09 | PASS |
| [DW15](#dw15) | W | 11P/B/S/T/R → 12M/A | U10, U11, U12 | PASS |
| [DW16](#dw16) | K08-01–12 | 11T/R → 12A → 10O/P/U | U11 | PASS |
| [DW17](#dw17) | SC16a/b/c | 11K/C/W → WF11A–C | U13 | PASS |
| [DW18](#dw18) | SC17a/b | 11W → 12M/W | U09, U13 | PASS |
| [DW19](#dw19) | SC05,09,12b | 13T/D/A → 07O | U13, U15 | PASS |
| [DW20](#dw20) | Historical projection | 13D → 10K/P | U14 | PASS |
| [DW21](#dw21) | AP08 | 11R → 12A → 07T → 10U | U10, U14 | PASS |
| [DW22](#dw22) | Export | 14K/C/W/S/D/A | U15 | PASS |
| [DW23](#dw23) | SC06,07a/b/c | 06T → 07S/M → 11T | U02, U12 | PASS |
| [DW24](#dw24) | Q1/O1 | 06F/T → 07O/T → 10P/A/L/U | U03 | PASS |

<a id="dw01"></a>

### DW-01 — Valid intake

**Role:** NV
**Scenario:** DS-01/SC-00/v1, HU-01
**Class:** A/B
**Source:** HU L22, A L601–619, PACK L14–19, C WT01.

**Mục tiêu:** Nhận đúng hai nguồn, xác định receipt và truy được locator.

**Precondition:** Có khai báo scope A-12, C, T, hai CSV và proof EV-010/011.

| Bước | Page / Wireframe | Thao tác | Observed design |
|---:|---|---|---|
| 1 | P1/01K | Chọn context | Nhận diện scope và kỳ |
| 2 | P2/02I | Chọn I/P | Hai nguồn riêng |
| 3 | 02T | Preview | `0012` và 6 header giữ nguyên |
| 4 | 03D/A | Xác nhận gói | Intent và binding rõ |
| 5 | 03R/L | Đọc receipt | Chỉ xác nhận khi TX1 đủ |
| 6 | 04C/T | Kiểm inventory | 9 data record từng phía |
| 7 | P5/10P | Truy raw | I/2, P/5 và projection |

**Expected:** Hai receipt đúng bản, giữ byte, locator và leading zero.

**Negative:** Preview hoặc technical receipt không được tự tạo assessment.

**Recovery:** Thiếu declaration đi ST06. Mất response tra lại q.

**Return:** V10 → V04/V03 với context intake đã chọn.

**Publication:** Chưa có committed assessment thì không công bố kết quả đối soát.

**D-AC:** 02,03,06,11.
**UAT:** U01.
**Result:** PASS.

<a id="dw02"></a>

### DW-02 — Invalid CSV

**Role:** NV
**Scenario:** SC-18a–e/v1 và 0 byte conceptual
**Class:** A/B/C
**Source:** PACK L381–385,409–418, C WT14.

**Mục tiêu:** Nhìn thấy lỗi cấu trúc và giữ đường truy byte.

1. Mở P2/V02, kiểm 02T và 02W.
2. Đối header với contract.
3. Xác nhận tiếp nhận theo TX1 nếu đủ căn cứ.
4. Mở V04, đọc lỗi theo position.
5. Chuyển V10 để xem byte interval và projection.
6. Quay lại V04 để biết phần cần bổ sung.

| Input | Expected | Observed |
|---|---|---|
| 18a | Thiếu currency | Cảnh báo header và ngừng dependency |
| 18b | Amount lặp | Phân biệt duplicate header |
| 18c | 5 ô | Locator I/2 |
| 18d | 7 ô | Locator I/2 |
| 18e | Opaque region | Vùng lỗi và count chưa biết |
| 0 byte | Length 0 | Không suy kỳ rỗng |

**Negative:** Không vá header, tự thêm ô hoặc giả định số record trong vùng quote lỗi.

**Recovery:** Chủ nguồn cung cấp bản mới, xử lý theo identity mới phù hợp.

**Publication:** Hoãn phần diễn giải phụ thuộc.

**D-AC:** 06,11,12.
**UAT:** U01.
**Result:** PASS.

<a id="dw03"></a>

### DW-03 — Replay, rerun và payload conflict

**Role:** NV, CV khi tra cứu
**Scenario:** C WT20, ID-1–3
**Class:** A/C
**Source:** A L181,655–657, C L1529–1531, IR06–13, RC01.

**Mục tiêu:** Phân biệt xác nhận ghi với thao tác chỉ đọc.

1. Từ V03 xác nhận một request q.
2. Giả định người dùng bấm hai lần với cùng payload.
3. Lần lại q qua V03L hoặc V05R.
4. Giả định refresh và mất session.
5. Đối binding cũ với presented binding.
6. Thử đối chứng q cũ, payload khác.

| Tình huống | Observed contract |
|---|---|
| Cùng q, payload giống | Trả cùng trạng thái |
| Reload | Lookup |
| Mất phản hồi sau commit | Trả cùng receipt/snapshot |
| q cũ, payload khác | Conflict, giữ original binding |
| Delivery khác nhưng cùng bytes | Hai delivery identity nếu có proof |

**Negative:** Không tạo request ghi mới do Streamlit rerun.

**Return:** V05 → V03 hoặc V01, dùng trạng thái bền vững.

**Publication:** Không thay quyền công bố do retry/replay.

**D-AC:** 06,12,13.
**UAT:** U01, U15.
**Result:** PASS — runtime replay deferred.

<a id="dw04"></a>

### DW-04 — Retry và incomplete generation

**Role:** NV
**Scenario:** B W9, C WT21–22
**Class:** A/C
**Source:** B L1584–1871, C L1429–1461,1529–1593.

**Mục tiêu:** Phục hồi an toàn và giữ bản chốt trước.

1. Mở V05 tại một failed attempt.
2. Đọc q, g, t, stop point và durable status tại 05R/S.
3. Đối writer authority.
4. Khi writer cũ chưa bị loại trừ, kiểm retry bị khóa.
5. Khi đủ điều kiện, xác nhận safe retry.
6. Kiểm q/m/g giữ nguyên, t/s mới.
7. Mở V13 đọc snapshot đã chốt trước đó.

**Đối chứng lỗi:** Dừng sau J10 hoặc giữa J11–12.

**Observed:** V05 có đường trình trạng thái attempt. V06–12 chỉ đọc bản committed. Generation thiếu không được công bố.

**Recovery:** Retry toàn attempt theo C L147–155. Reassessment có intent mới và kiểm predecessor riêng.

**Return:** Giữ bản đã chốt cũ, không tự đổi sang draft.

**D-AC:** 06,12,13,16.
**UAT:** U01, U15.
**Result:** PASS — cơ chế thiết kế.


<a id="dw05"></a>

### DW-05 — Direct reconciliation

**Role:** NV
**Scenario:** W/S1
**Source:** PACK L249,262, A L607–619, B W1, C WT01.
**Class:** A/B.

1. P3/V06 tìm `0012`.
2. Mở S1 tại V07.
3. Đọc 07I/P với I/2 và P/5.
4. Đối 07S, 07M và 07O.
5. Mở 07T → V10.
6. Kiểm H, G/L/X, M, S-I/P và hai mốc thời gian.

| Thuộc tính | Expected / Observed design |
|---|---|
| I/P | I-0417 / P-0151 |
| Reference | `0012` |
| Candidate | CI2, CP5 |
| Amount | 100000/100000 |
| Δ | 0 VND |
| Timing | 0 giây |
| Status | SUCCESS/SUCCESS |
| DT | DT06 |
| Outcome | RECONCILED |

**Alternative:** Thiếu H giữ mở liên kết. Không nội suy SUCCESS từ tên trạng thái khi thiếu authority.

**Return:** V10 → V07 → V06, giữ search.

**Publication:** S1 vào S và mẫu I của W.

**AC:** 05,07,09,11.
**UAT:** U02.
**Result:** PASS.

<a id="dw06"></a>

### DW-06 — Duplicate và competition

**Role:** CV
**Scenario:** SC-02b/c/d,03a/b,04a/b
**Class:** A/B
**Source:** PACK L338–345, C WT03–04.

**Thao tác:** V06 → 06T → 07I/P/O/T → 10P/O/A/U. V08 chỉ khi thuộc population, 09R khi có Reason hợp lệ. SC-03a dùng V06 và giữ hai locator. Trở về đúng danh sách, bộ lọc và Unit nếu còn hợp lệ. Xem U03-A–C.

| Scenario | Expected và đối chiếu trên thiết kế |
|---|---|
| 02b | Một nhóm 1:2, U/M_MULTI |
| 02c | Một nhóm 2:1, U/M_MULTI |
| 02d | Một nhóm 2:2, U/M_MULTI |
| 03a | Hai occurrence I, một Candidate I, một cặp S |
| 03b | Nhóm 1:2, M_MULTI + DUP_CHANGED |
| 04a | Nhóm 2:1, X, basis ghi thừa độc lập |
| 04b | Hai Candidate I giữ nguyên, U/M_MULTI |

SC-04a giữ M_MULTI primary, DUP_TRUE và E_CONFLICT additional.

**Negative:** Không chọn một P/I tùy ý. Không nhân Candidate theo số lần occurrence khi đã chứng minh nhập lại nguyên vẹn. Không tự loại giao dịch trùng.

**Recovery:** Bổ sung L/X hoặc phân bổ tại version kế tiếp.

**Publication:** Quantity cấp cặp ngoài miền với group. Tổng đại diện bị hạn chế khi chưa phân xử.

**AC:** 07,08,11.
**UAT:** U03.
**Result:** PASS.

<a id="dw07"></a>

### DW-07 — Fee, Adjustment và J0

**Role:** NV/CV
**Scenario:** W/F1,F2 và SC-08a/v1
**Class:** A/B
**Source:** PACK L47–48,198,266–267,324,351, B W2/W12, C WT07.

1. Mở V07M của F1, F2.
2. Kiểm gross, actual net, Fee, J, expected net và residual.
3. Mở claim qua 07T → 10U, chỉ mở 09E khi có đường hợp lệ.
4. Mở KPI-10 tại V12T.
5. Đối danh tính khoản thay vì chỉ đối số tiền.
6. Chuyển sang SC-08a.

| Scenario | Item | Claim | Verified Fee |
|---|---|---:|---:|
| F1 | IT-027 | EV-040 | 1000 |
| F2 | IT-084 | EV-041 | 1000 |
| SC-08a | IT-027 | f.a và f.b | 5000 |

SC-08a:

```text
500000 − 5000 + 0 − 495000 = 0
```

**Observed:** Từng claim có thể xem riêng. Contribution giữ một lần theo item. J0 có proof được giữ ở assessment và pair coverage.

**Negative:** Không cộng hai claim thành 10000. Không loại một trong hai khoản 1000 hợp lệ của W.

**Recovery:** Claim không đủ authority thì rút phần phụ thuộc.

**Return:** V10 → V12 hoặc V07, đúng K/s.

**Publication:** Giữ coverage và nhãn phần đủ.

**AC:** 07,09,10,11,12.
**UAT:** U04, U12.
**Result:** PASS.

<a id="dw08"></a>

### DW-08 — Independent exception

**Role:** CV, NV hỗ trợ
**Scenario:** SC-08b/c/d
**Class:** A/B
**Source:** PACK L199–201,352–354, C WT08–09.

1. V08 chọn Exception/Review.
2. Mở V09O xem outcome basis trước.
3. Mở V09R kiểm primary/additional.
4. Mở V09E đối từng claim cùng item.
5. Đọc V07S về Timing.
6. Kiểm V12 về phần tiền có thể công bố.

| Scenario | Fee | J | Residual | Outcome |
|---|---|---|---|---|
| 08b | Tranh chấp 5000/3000 | J0 đủ | 0/2000 chỉ là giả thiết | U |
| 08c | Tranh chấp 5000/3000 | J0 đủ | Mở | X do Timing |
| 08d | 1000 đủ | +200/−200 tranh chấp cùng JT-201 | Mở | U |

SC-08c:

```text
Economic item     IT-027
Claim f.a         5000 VND
Claim f.b         3000 VND
Timing            +172801 giây
Primary           E_CONFLICT
Additional        T_OUT
Outcome basis     Timing
Outcome           EXCEPTION
```

**Negative:** Không chọn claim thuận lợi để tạo r=0. Không biến primary thành outcome basis.

**Recovery:** Claim mới cần kiểm authority và hiệu lực, reassess bằng version thích hợp.

**Return:** V10 → V09 → V08, giữ Unit.

**Publication:** Fee/r mở, J0 giữ độc lập, Timing vẫn dùng được.

**AC:** 07,08,10,11,12.
**UAT:** U04, U05.
**Result:** PASS.

<a id="dw09"></a>

### DW-09 — Status và precedence

**Role:** CV
**Scenario:** SC-12a–f
**Class:** A/B
**Source:** PACK L212–217,365–370, C WT11.

**Thao tác:** V07S → V10U → kiểm raw, S-I, S-P, B, T → V07O → V09R khi có Reason hợp lệ.

| Scenario | Expected / Observed |
|---|---|
| 12a | I done có nghĩa SUCCESS, P thiếu nghĩa phù hợp, UNKNOWN, U/S_UNKNOWN |
| 12b v1 | T=09:30, paid/pending có B, X/S_DIFF |
| 12b v2 | T=10:15, P settled với mapping mới, S |
| 12c | Pending/SUCCESS có B, X/S_DIFF |
| 12d | FAILED cuối cùng hai phía, X/S_NONFINAL |
| 12e | PENDING/PENDING, U/S_NONFINAL |
| 12f | CANCELLED/FAILED thiếu policy, DT01 fallback, MODEL_GAP |

**Negative:** Không làm cho mọi cặp PENDING thành quá hạn, không dùng B cũ cho v2.

**Recovery:** Tra lại mapping theo T, giữ OQ-F-01–03.

**Return:** V13 preview → mở lại v1 khi cần đối chiếu.

**Publication:** Rút dependency chưa đủ, giữ snapshot cũ nguyên vẹn.

**AC:** 07,08,11,13.
**UAT:** U05.
**Result:** PASS.

<a id="dw10"></a>

### DW-10 — Timing

**Role:** NV/CV
**Scenario:** SC-10a–d, SC-11a–e
**Class:** A/B/C
**Source:** PACK L356–364, C WT10, B §12.3.

**Thao tác:** V06 → V07S → V10P/U → V12 Timing → quay lại Unit.

| Scenario | Expected |
|---|---|
| 10a | +172800 giây, trong |
| 10b | +172801, ngoài |
| 10c | −172800, trong |
| 10d | −172801, ngoài |
| 11a | Thiếu zone |
| 11b | Thiếu giờ/precision |
| 11c | Ngày lịch sai |
| 11d | Khác event |
| 11e | +2 giây, C=12, ngày I thuộc tháng 11 |

Đối chứng phần lẻ thực hiện tại §14.

**Observed:** Đường đọc giữ raw, offset, event, direction, duration exact và trạng thái ngoài/thiếu riêng.

**Negative:** Không làm tròn 172800,001 thành 172800 trước khi phân loại. Không loại case 11e do khác tháng.

**Recovery:** Ghi yêu cầu đối chiếu mốc nguồn và giữ T_DATA khi phù hợp.

**Publication:** Chỉ các cặp đủ căn cứ vào H.

**AC:** 07,09,10,11.
**UAT:** U06, U12.
**Result:** PASS.


<a id="dw11"></a>

### DW-11 — Unit, Reason và site

**Role:** CV
**Scenario:** X1, SC-13, SC-14a/b
**Class:** A/B/C
**Source:** PACK L281–292,371–373,394, C WT12.

1. V11R chọn KPI-07.
2. V08P chọn Confirmed hoặc Review.
3. Mở V08P/T.
4. V09R đi từ Unit tới code và site.
5. V10U xem citation.
6. Quay lại quần thể ban đầu.

| Đối chứng | Expected | Observed |
|---|---|---|
| X1 | Một Unit, ba code, ba site | P/A/V=1/3/3 |
| SC-13 | A_VALUE additional, hai site | 0/1/2 |
| SC-14a | u/7 được dẫn hai lần | V(F_MISSING)=1 |
| SC-14a q | Chưa có code hợp lệ | Primary trống, câu hỏi giữ lại |
| SC-14b sạch | Review 3/2/1/5 | Giữ đủ quan hệ |
| SC-14b mutation | Thiếu primary x và u | Phát hiện thiếu 3 trước phân xử |
| SC-14b phục hồi | x:S_DIFF, u:F_MISSING | Còn một thiếu do q |

**Negative:** Không đếm citation thành site. Không dùng số Reason làm số Exception Unit.

**Recovery:** Kiểm canonical site và phục hồi primary theo tier/ASCII khi mã đã hợp lệ.

**Publication:** Hạn chế V(c) nếu chưa resolve tập site.

**AC:** 08,10,11,12.
**UAT:** U07, U11.
**Result:** PASS.

<a id="dw12"></a>

### DW-12 — Raw hold

**Role:** NV/CV
**Scenario:** SC-19a/v1
**Class:** A/B
**Source:** PACK L399–407, B W5, C WT13.

**Mục tiêu:** Bảo toàn khác biệt giữa tiếp nhận raw và quyền gán Candidate.

1. P2/V04 xem receipt và ledger.
2. Mở I/2 qua V10P/O.
3. Kiểm Original G-I-0417 và 25.k chưa gán.
4. Xem 10L có owner, lý do và impact.
5. Theo P/2 → CP2 → UP.
6. Mở V08 và V09 của UP.
7. Kiểm V11C/W.

| Thuộc tính | Expected / Observed |
|---|---|
| Receipt | 2/2 |
| G | {P/2} |
| U | {I/2} |
| Assignment | 1/2 occurrence |
| I/2 | Có Original, chưa gán |
| P/2 | G-P-0151 → CP2 |
| Unit | UP duy nhất |
| Scope | UP thuộc I |
| DT | DT04 |
| Outcome | INCONCLUSIVE |
| Primary | M_NO_I |
| Additional | Không có |
| Confirmed | ∅ |
| Review | {UP} |
| B | 0/1 phần đã rà |
| Uᵢ/I | 1/1 |
| P gross đủ | 100000 VND |
| I gross nghiệp vụ | Chưa đủ tư cách |
| Coverage phép so cặp | Mẫu 0 |

M_NO_I chỉ áp dụng trong tập giao dịch đã được ký phân bổ và rà tại T.

**Negative:** Không kết luận toàn bộ hệ I thực sự thiếu giao dịch. Không tạo Unit, Candidate hoặc Reason cho I/2.

**Recovery:** Chủ I bổ sung chứng từ phân bổ, BA rà tại version mới.

**Return:** V10 → V04 hoặc V09 của UP.

**Publication:** Ghi rõ phần đã rà tại T. Hoãn các KPI toàn kỳ phụ thuộc phân bổ.

**AC:** 06,07,08,11,12.
**UAT:** U08.
**Result:** PASS.

<a id="dw13"></a>

### DW-13 — Missing source và header-only

**Role:** NV/CV
**Scenario:** SC-15b/v1, SC-01a/v1
**Class:** A/B
**Source:** PACK L86,182,335,375, VR L117, C WT02/14, S02.

1. V01C và V04C kiểm expected slots.
2. Đối receipt thực nhận.
3. Kiểm V10P có header hay không.
4. Mở V08 nếu có Unit cần rà.
5. Mở V11W kiểm publication.
6. Kiểm V14 chỉ cho phép phần phù hợp.

| Thuộc tính | SC-15b | SC-01a |
|---|---|---|
| Nguồn P | Thiếu file | Có header-only theo frozen specification |
| Receipt | 1/2 | Cần receipt hợp lệ |
| Data P | Chưa nhận | 0 record |
| Unit đơn I | Không tự suy từ nguồn thiếu | I/2 theo expected có điều kiện |
| Reason | Theo evidence thực | M_NO_P nếu đủ receipt |
| Publication | Hoãn toàn kỳ phụ thuộc | Theo độ đủ thực |

**Observed design:** WF-04, WF-10 và WF-11 phân biệt được hai nhánh.

**Historical limitation:** Không dùng projection để xác nhận receipt lịch sử của S02 vì VR L117 ghi nhận chênh scope và số dòng trong actual lịch sử.

**Negative:** Header-only không tương đương file vắng.

**Recovery:** Bổ sung hoặc đối lại biên nhận; giữ lịch sử.

**Return:** V11 → V04 → V10.

**AC:** 06,12,15.
**UAT:** U08, U09, U15.

**Result: PARTIAL.**

- Design behavior: PASS.
- SC-15b expected: PASS.
- SC-01a historical receipt: PARTIAL — REV-003E-09.

Không mở lại hoặc xử lý actual.

<a id="dw14"></a>

### DW-14 — Confirmed empty scope

**Role:** NV
**Scenario:** SC-15a/v1
**Class:** A/B
**Source:** PACK L374, C L1297–1305,1309.

1. V04 kiểm có hai phiếu xác nhận trống.
2. V11C đọc receipt.
3. V11P xác nhận Ω=0.
4. Mở KPI-03 và chi tiết V12.
5. Kiểm phân số gốc.
6. Quay lại Dashboard.

```text
Ω = 0
B = 0/0
```

**Observed:** ST20 thể hiện kỳ rỗng đã xác nhận. Tỷ lệ không thể tính.

**Negative:** Không hiển thị 0% hoặc 100%. Không gán tổng tiền 0 VND chỉ từ miền rỗng.

**Recovery:** Khi xuất hiện evidence mới, sử dụng assessment/version phù hợp.

**Publication:** Có thể báo count 0 nếu đủ authority. Giữ undefined cho tỷ lệ.

**AC:** 10,12,15.
**UAT:** U09.
**Result:** PASS.


<a id="dw15"></a>

### DW-15 — Full KPI verification

**Role:** NV/CV
**Scenario:** W
**Class:** A/B
**Source:** PACK L311–327, C L1161–1267, WT15.

1. Chọn W tại V01K.
2. Mở V11, kiểm version và source receipt trước.
3. Đọc ba KPI card chính.
4. Đối các measure bổ sung.
5. Mở V12 cho từng KPI.
6. Kiểm member, excluded member, missing cause và coverage.
7. Chuyển tới V07/09/10 để truy.
8. Quay lại KPI đúng measure.

**Observed:** 13/13 KPI có đường truy về member theo §18.

Ba card chính:

| Card | W |
|---|---:|
| Thành công B | 75% |
| Ngoại lệ | 12,50% |
| Chưa kết luận trong phạm vi | 12,50% |

Các chỉ tiêu tiền có coverage 2/3 vẫn cần nhãn phần đủ.

**Negative:** Không loại U1 khỏi mẫu B. Không dùng 6/7 thay 6/8. Không nhân X1 thành ba Unit.

**Recovery:** Điều hướng từ measure bị hạn chế tới cause và owner.

**Publication:** Theo từng measure, không toàn bộ Dashboard có cùng một quyền mặc định.

**AC:** 05,09,10,11,12.
**UAT:** U10, U11, U12.
**Result:** PASS.

<a id="dw16"></a>

### DW-16 — KPI-08 representation

**Role:** CV
**Scenario:** W, SC-03a và conceptual alias/dispute
**Class:** A/B/C
**Source:** C L1194–1211, B L849–861.

1. V11T chọn một miền tiền nguồn.
2. V12M kiểm member_kind và eligibility.
3. Mở V12 theo member_kind, dùng 12A để truy từng member.
4. V10O/A/P đối Original, RAW và các occurrence.
5. Đọc usage xác nhận basis M.
6. Kiểm nhãn observed/verified.
7. Quay lại miền ban đầu.

Đã lần đủ K08-01–12 tại §18.

**Negative:** Cùng tiền không chứng minh cùng member. Cùng Original với raw khác nhau không cho phép chọn đại diện tùy ý.

**Recovery:** Khi thiếu identity giữ raw và nguyên nhân. Khi có claim mới, reassessment theo version.

**Publication:** Không cộng gross với net. Không cộng RAW alias với ORIGINAL.

**AC:** 09,10,11,12.
**UAT:** U11.
**Result:** PASS.

<a id="dw17"></a>

### DW-17 — Scope overlap

**Role:** NV/CV
**Source:** Final PLAN L1530, PACK L57,82,150–156,223–225,376–378, C WT15, L2188–2189.
**Evidence:** A/B.

#### NV walkthrough

**Business question**

Hai báo cáo có thể hợp để tính một tỷ lệ thành công chung hay phải giữ riêng?

**Preconditions**

- Có hai báo cáo a và b.
- Xác định scope, C, T, version của từng báo cáo.
- Có thông tin membership và quyền publication thích hợp.

| Bước | Entry / Action | Thông tin được đọc |
|---:|---|---|
| 1 | P1/01K→P6/11K | Context của từng báo cáo |
| 2 | 11C/W | Coverage và restriction |
| 3 | WF-11A/B/C | Điều kiện hợp và phần giao |
| 4 | 11R→V12 | Thành viên theo từng scope |
| 5 | WF-13A | Bản lịch sử và predecessor |
| 6 | WF-14A | Khả năng xuất chung hoặc riêng |

**Expected understanding**

NV giải thích được tại sao cùng số lượng hoặc cùng ID chưa đủ chứng minh khả năng hợp.

**Failure**

- Cộng X1 hai lần.
- Dùng B hợp khi thiếu cross-proof.
- Tự sử dụng b/v2 cho bản a/v1.
- Xuất báo cáo hợp chưa được phép.

**Recovery**

Giữ hai báo cáo riêng, mở chi tiết nguyên nhân và yêu cầu BA đối chiếu theo OQ-F-07.

**Return**

Quay lại Dashboard với context ban đầu. Không tự thay K/s.

#### CV walkthrough

**Business question**

Có bằng chứng độc lập nào chứng minh member tại phần giao thực sự là cùng đối tượng và cùng version?

| Bước | Entry / Action | Nội dung kiểm |
|---:|---|---|
| 1 | 11R→V12 | Danh sách member hai phía |
| 2 | V07/V10 | Identity và locator theo từng báo cáo |
| 3 | 10P/U | Projection, event, claim và cross-proof |
| 4 | WF-13A | Version và thời điểm hiệu lực |
| 5 | WF-11A/B/C | Điều kiện hợp sau đối chiếu |
| 6 | WF-14A | Restriction được mang sang export |

**Expected understanding**

CV phân biệt identity cục bộ với identity đã được hòa giải và chỉ ra evidence còn thiếu.

**Failure**

- Suy cùng member từ cùng ID.
- Bỏ qua khác biệt raw, claim hoặc version.
- Áp evidence mới cho snapshot cũ.

**Recovery**

Giữ từng bản cùng citation, ghi nhận câu hỏi cho BA, chưa xác nhận hợp.

**Return**

V10 → V12 → báo cáo nguồn đang rà.

#### Scenario verification chung

#### SC-16a/v1

```text
a = {S1,X1}
b = {X1,U1}

a ∩ b = {X1}
a ∪ b = {S1,X1,U1}

S + F = 1
I = 3

B hợp = 1/3
```

Đã tính lại phép hợp trong bộ nhớ.

PACK L156 và L223 cung cấp cross-proof tương ứng.

X1 chỉ được tính một lần.

#### SC-16b/v1

Cùng cấu trúc báo cáo nhưng thiếu xác nhận phần giao.

Expected:

- Giữ độc lập a và b.
- B hợp chưa xác định.
- Không xuất combined report.

#### SC-16c

| Context | Expected |
|---|---|
| v1 | Đọc đúng dữ kiện đã ghim của từng báo cáo |
| t1 | a/v1 và b/v2 được giữ riêng |
| b/v2 | P/3 đổi failed thành settled, S-P và phạm vi B thay đổi |
| Mở lại v1 | Không hồi tố thay đổi của b/v2 |

C L2188 và L2189 được kiểm riêng.

#### Result

| Role | Design result | HUMAN UAT allocation |
|---|---|---|
| NV | PASS | Không tự bổ sung NV vào U13 |
| CV | PASS | U13 theo Final PLAN |

**Publication:** Chỉ hợp khi đủ membership proof, compatible version và permission.
**D-AC:** 02,10,11,12,13.
**Result:** PASS AT DESIGN LEVEL.

<a id="dw18"></a>

### DW-18 — Rounding và zero

**Role:** NV/CV
**Scenario:** SC-17a/b, đối chứng SC-05/v1 và SC-15a
**Class:** A/B
**Source:** PACK L346,374,379–380,395, C L1297–1312.

1. Đọc chính xác tử/mẫu tại V11 và V12.
2. Đối giá trị trình bày.
3. Kiểm điều kiện làm tròn và cảnh báo.
4. Quay lại báo cáo.

| Trường hợp | Giá trị chính xác | Presentation |
|---|---|---|
| SC-05/v1 | 0/1 | 0,00% |
| SC-15a | 0/0 | Không thể tính |
| SC-17a | 1/3 từng lớp | 33,33% từng lớp |
| SC-17a tổng | 3/3 | Chính xác 100%, tổng hiển thị 99,99% |
| SC-17b | 1/32 | 3,125% chính xác |

SC-17b giữ hoãn giá trị cần quy ước midpoint.

**Negative:** Không tự điều chỉnh một lớp thành 33,34% để làm đẹp tổng. Không tự chọn quy tắc làm tròn tại điểm giữa.

**Recovery:** Chờ PO giải quyết OQ-F-09 khi cần.

**Publication:** Cho phép trình phân số chính xác theo căn cứ, giữ hạn chế đoạn phụ thuộc.

**AC:** 10,12.
**UAT:** U09, U13.
**Result:** PASS.

<a id="dw19"></a>

### DW-19 — Historical assessment

**Role:** NV/CV
**Source:** Final PLAN L1532, PACK L57,193,202,213,346,355,366, C WT05/09/11.
**Evidence:** A/B.

#### NV walkthrough

**Business question**

Vì sao số liệu thay đổi sau khi đánh giá lại và liệu bản cũ còn đọc được nguyên trạng?

**Precondition:** Có hai committed snapshot v1 và v2 của cùng scenario, có liên hệ lịch sử phù hợp.

| Bước | Region | Thao tác |
|---:|---|---|
| 1 | 13K/F | Chọn scenario và kỳ |
| 2 | 13T/D | Preview v1 |
| 3 | 13A→06K/11K | Áp dụng v1 |
| 4 | 06T,07O,11B | Đọc Unit, outcome, KPI |
| 5 | 13D/A | Xem trước và chọn v2 |
| 6 | 06C/T,11C/B | Đối membership và tỷ lệ |
| 7 | 13T/D/A | Mở lại v1 |
| 8 | 06K/11K | Xác nhận dữ kiện ban đầu |

**Failure:** Tự đổi KPI của v1 sau khi v2 xuất hiện, giữ nhầm dòng theo index hoặc thay unknown bằng zero.

**Recovery:** Resolve lại đúng committed K/s. Khi Unit cũ không còn tồn tại tại s mới, thông báo không có Unit tương ứng.

**Return:** Giữ hoặc khôi phục bộ lọc hợp lệ của snapshot được đọc.

#### CV walkthrough

**Business question**

Bằng chứng nào làm membership, basis hoặc trạng thái thay đổi giữa hai version?

| Bước | Region | Thao tác |
|---:|---|---|
| 1 | 13D | Đọc predecessor và T |
| 2 | 07S/O | Đọc assessment và basis v1 |
| 3 | 10O/A/U | Lần claim và membership v1 |
| 4 | 13A | Chủ động đổi v2 |
| 5 | 10K/U | Đối claim mới, authority, available và effective |
| 6 | 09O/R | Đối outcome, primary và additional |
| 7 | 13A→10K | Mở lại v1, kiểm usage cũ |

**Failure:** Dùng S-P, B, L/X hoặc M của version khác cho historical assessment.

**Recovery:** C4 resolve lại manifest và pinned evidence. Usage gãy bắt buộc giữ limitation hoặc từ chối kết quả không hợp lệ.

**Return:** Quay lại đúng Unit nếu identity còn hợp lệ trong s đang chọn.

#### Scenario regression

| Scenario | v1 | v2 | Mở lại v1 |
|---|---|---|---|
| SC-05 | 3 Candidate, group U, B=0/1 | 2 Candidate, pair S, B=1/1 | 3 Candidate, group U, B=0/1 |
| SC-09 | X/A_DIFF, Δ=+1 | U/E_CONFLICT, Δ chưa xác định | X/A_DIFF, Δ=+1 |
| SC-12b | PENDING, X/S_DIFF | Settled, S | PENDING, X/S_DIFF |

#### Evidence tại SC-12b

| Thuộc tính | v1 | v2 |
|---|---|---|
| T | 01/12 09:30 +07 | 01/12 10:15 +07 |
| P status | pending | settled |
| Mapping | Có hiệu lực từ 09:00 đến trước 10:00 | Có hiệu lực từ 10:00 |
| B trước | Áp dụng tại 09:30 | Không dùng làm B hiện tại |

Căn cứ PACK L213,366.

#### Result

| Role | Result | UAT liên quan |
|---|---|---|
| NV | PASS | U15 theo phạm vi history/export |
| CV | PASS | U13 và U15 |

**Publication:** Theo quyền của từng snapshot.
**D-AC:** 02,11,12,13.
**Result:** PASS AT DESIGN LEVEL.

<a id="dw20"></a>

### DW-20 — Historical projection

**Role:** NV/CV
**Scenario:** B L1575, C WT17
**Class:** A/C.

Đối chứng cùng receipt r, cùng locator L, hai parser/projection revision.

```text
43(j0,r)
43(j1,r)

44(m0,r,j0)
44(m1,r,j1)

U08(j0,L) → v0
U08(j1,L) → v1
```

1. Chọn s0 tại V13.
2. Mở V10K/P.
3. Truy 20→19→18→14→44.
4. Xác định j0 và v0.
5. Đổi s1, kiểm j1 và v1.
6. Mở lại s0.

**Observed:** WF-10 có đường tới projection và raw position, đủ để phân biệt hai bản theo manifest.

**Negative:** `(r,L)` không đủ để xác định position.

**Recovery:** Thiếu 44 hoặc projection không khớp thì chặn trả dữ kiện trộn bản.

**Return:** Quay lại đúng s0.

**Publication:** Không dùng dữ kiện parser khác revision cho bản đã chốt.

**AC:** 09,11,13.
**UAT:** U14.
**Result:** PASS.

<a id="dw21"></a>

### DW-21 — Field-level evidence và return

**Role:** NV/CV
**Scenario:** W, EV-013, AP08 S1–S8
**Class:** A/B/C
**Source:** PACK L39–40, B L1526–1533, C WT18–19.

Đường walkthrough:

```text
V11 Summary
→ V12 Member
→ V07 Results (S1) hoặc V09 Exception khi có đường truy hợp lệ
→ Outcome basis
→ Claim
→ V10 Raw
→ Reverse usage
→ Return
```

| Kiểm | Observed requirement |
|---|---|
| S1 | Một claim có nhiều target_attr |
| S2 | Một RAW có nhiều input_attr |
| S3 | Step và outcome_code tách riêng |
| S4 | Outcome_code và basis tách riêng |
| S5 | Value, coverage, publication tách riêng |
| S6 | Claim dùng ở hai snapshot giữ usage riêng |
| S7 | I06 đủ năm thành phần |
| S8 | I13 giữ edge_no và reverse input |

Đối chứng EV-013:

- `g.2` xác nhận danh tính gốc.
- `l.2` xác nhận nguyên vẹn sáu literal.
- Cùng EV ID vẫn có item, nội dung và purpose khác nhau.

**Negative:** Không dùng locator EV ID đơn thuần thay item và claim. Không tự điền issuer thiếu.

**Recovery:** Thiếu selector hoặc gãy usage cấu trúc thì chặn TX4. Thiếu căn cứ đã được ghi nhận hợp lệ thì áp restriction tương ứng.

**Return:** Khôi phục đúng K/s và context danh sách.

**AC:** 09,11,12,13.
**UAT:** U10, U14.
**Result:** PASS.

<a id="dw22"></a>

### DW-22 — Export restriction và rerun

**Role:** NV/CV
**Scenario:** W, SC-15b và SC-16b/c
**Class:** A/B/C
**Source:** A L141–143,181, C §§20–23.

1. V06 chọn W.
2. Filter chỉ còn X1.
3. Mở V09 rồi V10.
4. Quay lại V06.
5. Refresh.
6. Mở V14 preview.
7. Kiểm selection và official population.
8. Xác nhận phần được phép.
9. Đối chứng đổi version trước khi xác nhận.

| Kiểm | Kết quả thiết kế |
|---|---|
| Filter còn X1 | Selection 1, population I vẫn 8 |
| Official KPI-05 | 1/8, không thành 1/1 |
| Refresh | Không tạo run |
| SC-15b | Không xuất số liệu toàn kỳ bị chặn |
| SC-16b/c | Không xuất bản hợp chưa đủ proof |
| Stale version | Từ chối, yêu cầu resolve lại |
| Draft | Không được xuất |

**Negative:** Không xuất quantity withheld thành số 0. Không bỏ coverage, reason, metadata hoặc locator.

**Recovery:** Chọn lại snapshot và xác nhận lại selection.

**Return:** Không thay filter ở snapshot cũ nếu chưa thực hiện chuyển context hợp lệ.

**AC:** 12,13,14.
**UAT:** U15.
**Result:** PASS — chưa tạo file export.

<a id="dw23"></a>

### DW-23 — Signed/absolute amount

**Role:** NV
**Scenario:** SC-06,07a/b/c
**Class:** A/B
**Source:** PACK L347–350, C WT06/08.

1. V06 chọn hai cặp SC-06.
2. Đọc Δ từng cặp tại V07M.
3. Mở KPI-09 tại V12.
4. Chuyển sang từng biến thể SC-07.
5. Kiểm missing, outside và coverage.

| Scenario | Observed contract |
|---|---|
| SC-06 | +1 và −1 đều X/A_DIFF |
| SC-07a | Δ thiếu, 0 đủ/1 thiếu/0 ngoài |
| SC-07b | Δ outside, residual thiếu |
| SC-07c | 100 USD và 100 VND, Δ VND outside |

```text
ΣΔ = (+1) + (−1) = 0 VND

Σabs(Δ) = 1 + 1 = 2 VND
```

**Negative:** Tổng có dấu bằng 0 không chứng minh các giao dịch khớp.

**Recovery:** Thiếu M hoặc chứng từ thì giữ câu hỏi, không điền monetary value.

**Return:** V12 → V07 giữ Unit.

**Publication:** WF-12A phân biệt empty domain và all missing.

**AC:** 07,09,10,12.
**UAT:** U02, U12.
**Result:** PASS.

<a id="dw24"></a>

### DW-24 — Scope Unit và eligibility

**Role:** CV
**Scenario:** W/Q1,O1, SC-19b/c
**Class:** A/B/C
**Source:** PACK L257–258,270–271,387–397, B W4, C WT13/16.

1. Mở V06 với scope Q.
2. Mở Q1 tại V07.
3. V10 kiểm raw I/10 và EV-070.
4. Trở về V06, bỏ lọc Q tại 06F, giữ K/s, bỏ detail Q1 và mở O1 từ 06T → 07O. O1 không thuộc Review Population.
5. Từ 07T truy 10P/A/L/U theo evidence, đối P/10 và EV-071, tổng lô 300000 VND trình riêng.
6. Kiểm V11 population.
7. Kiểm đối chứng lỗi ledger.

| Thuộc tính | Q1 | O1 |
|---|---|---|
| Raw | I/10 | P/10 |
| Candidate set | ∅ | ∅ |
| Proof | EV-070 | EV-071 |
| Scope | Q | O |
| Outcome | INCONCLUSIVE | OUT_OF_SCOPE |
| DT | 01 scope | 02 |
| Amount | Literal invalid | Tổng lô 300000 |
| Reason | A_VALUE có căn cứ | Không tạo Reason giả |

Đối chứng SC-19b:

- Expected locator P/2 và P/3.
- Mutation P/2 hai lần, P/3 mất.
- Tổng số dòng giữ nguyên.
- Phép đối multiset phát hiện sai.

Đối chứng SC-19c:

- P/2 xuất hiện đồng thời trong G và U.
- Missing opaque region `[172,175)`.
- TX3 phải chặn.

**Negative:** Không tạo Candidate để làm đầy Scope Unit. Không bỏ qua lỗi ledger do tổng số record phù hợp.

**Recovery:** Đối lại membership và source ledger trước khi chốt.

**Return:** V10 → V07 → V06.

**Publication:** Q và O giữ tư cách riêng trên từng population.

**AC:** 07,08,10,11,12.
**UAT:** U03.
**Result:** PASS.

### Điều kiện vào và tiêu chí loại trừ theo từng DW

| DW | Mục tiêu, nguồn và precondition | Điều kiện không đạt và giới hạn |
| --- | --- | --- |
| DW-01 | Nhập đủ I/P. HU-01, A L601–619, C WT01. Có hai bản và declaration phù hợp | Báo nhận trước completion hoặc mất literal. A/B, chưa chạy import |
| DW-02 | CSV lỗi. SC-18a–e, WT14, SS §3 | Tự bỏ dòng hoặc suy số record vùng lỗi. B, 0 byte kiểm riêng Class C |
| DW-03 | Replay, rerun, lost response, payload conflict. A L655–657, WT20 | Tạo receipt mới vì refresh. A/C, chưa kiểm concurrency |
| DW-04 | Retry và incomplete generation. WT21–22, B W9 | Cho chốt khi writer chưa an toàn hoặc lộ draft. A/C |
| DW-05 | Direct reconciliation. HU-01/S1, B W1, WT01 | Nhầm ID, thiếu basis hoặc sai vị trí. A/B |
| DW-06 | Duplicate và cạnh tranh. SC-02b/c/d, 03a/b, 04a/b, WT03–04 | Gộp sai gốc, mất occurrence, ép 1:1. A/B |
| DW-07 | Fee, adjustment và J0. F1/F2, SC-08a, WT07, B W2/W12 | Cộng trùng hoặc suy EXPLAINED chỉ từ r=0. A/B |
| DW-08 | Independent exception. SC-08b/c/d, WT08–09 | Conflict che X độc lập, lấy residual giả thiết làm số chính thức. A/B |
| DW-09 | Status và precedence. SC-12a–f, WT11 | Dùng raw giống nhau để suy compatible, thêm SLA. A/B |
| DW-10 | Timing. SC-10a–d, SC-11a–e, WT10 | Làm tròn trước so, tự gán zone. A/B và phần lẻ Class C |
| DW-11 | Unit, Reason, site. X1, SC-13, SC-14a/b, WT12 | Đếm citation thành site, ép primary giả. A/B, mutation ở phạm vi đã mô tả |
| DW-12 | Raw hold. SC-19a, PACK L403–407, B W5 | Tạo Unit cho I/2, cộng I gross chưa đủ. A/B |
| DW-13 | Missing source và header-only. SC-15b, SC-01a/v1, WT02/14 | Tạo raw giả hoặc nâng S02 thành verified. A/B, giữ PARTIAL lịch sử |
| DW-14 | Empty confirmed scope. SC-15a, WT14 | Hiển thị B=0% hoặc tạo tổng tiền 0 không căn cứ. A/B |
| DW-15 | Kiểm đủ 13 KPI. W, PACK L311–327, WT15 | Tổng đúng nhưng sai tập, sai grain hoặc thiếu đường truy. A/B |
| DW-16 | KPI-08 và representation. C L1194–1209, B §17.4 | Chọn đại diện thiếu proof hoặc dùng distinct amount. A/B/C |
| DW-17 | Scope overlap. SC-16a/b/c, WT15 | Hợp theo nhãn hoặc cộng chéo version. A/B |
| DW-18 | Rounding và zero. SC-17a/b, WT15, C §20 | Ép tổng hoặc tự đặt quy tắc midpoint. A/B |
| DW-19 | Historical assessment. SC-05, SC-09, SC-12b, WT05/09/11 | Ghi đè hoặc dùng evidence tương lai cho t0. A/B |
| DW-20 | Historical projection. WT17, B L1573–1575 | Truy bằng r và locator khi chưa xác định j. A/C |
| DW-21 | Field-level evidence và return. WT18–19, B §23.4 | Trộn claim, field hoặc snapshot, mất đường quay lại. A/B/C |
| DW-22 | Export restriction và rerun. A L141–143,181, C §§20–23 | Xuất draft, bypass L1–L3 hoặc export nhầm bản. A/C và expected business liên quan |
| DW-23 | Signed/absolute amount. SC-06, SC-07a/b/c, WT06 | Bù trừ che sai lệch hoặc đổi thiếu thành 0. A/B |
| DW-24 | Scope Unit và eligibility. Q1/O1, B W4, WT13/16 | Ép Candidate, tạo Reason giả hoặc dùng dữ liệu mất integrity. A/B/C |

### Đối chứng kế thừa và kiểm giao nhau giữa các revision

### D.1 CASE-R01–R08

| Case | Đối chứng | Observed design behavior | Class | Result |
|---|---|---|---|---|
| R01 | Original có, Candidate có | Hai liên kết độc lập, truy Unit | A/B | PASS |
| R02 | Original chưa rõ, Candidate có | 25.o thiếu, 25.k vẫn truy được | A/C | PASS |
| R03 | Original có, Candidate chưa gán | Giữ Original và ledger | A/B | PASS |
| R04 | Cả hai chưa có | Giữ raw, locator, lý do, owner | A/C | PASS |
| R05 | Nhiều occurrence cùng gốc | SC-03a giữ nhiều locator | A/B | PASS |
| R06 | SC-19a | I/2 chưa gán, UP duy nhất | A/B | PASS |
| R07 | Q1/O1 | Scope Unit có proof riêng | A/B | PASS |
| R08 | SC-05 v1/v2/v1 | 3→2→3 Candidate | A/B | PASS |

### D.2 CASE-D2-R01–R18

| Case | Scenario | Điều kiện đã kiểm | Class | Result |
|---|---|---|---|---|
| R01 | SC-19a | I/2 HELD, owner, impact, không tạo Unit | A/B | PASS |
| R02 | Q1 | Scope Q, raw chưa gán, không suy disposition | A/B | PASS |
| R03 | O1 | Scope O có proof riêng | A/B | PASS |
| R04 | OUTSIDE | Nhãn ngoài tập ứng viên, không tự sinh outcome | A/C | PASS |
| R05 | SC-16a | Có proof, B hợp 1/3 | A/B | PASS |
| R06 | SC-16b | Không đủ proof, giữ riêng | A/B | PASS |
| R07 | SC-16c | Ghim v1, giữ a/v1 và b/v2 riêng | A/B | PASS |
| R08 | SC-07c | Miền Δ trực tiếp rỗng | A/B | PASS |
| R09 | SC-07b | Một member residual thiếu, coverage 0/1 | A/B + suy từ contract | PASS |
| R10 | Confirmed zero | M2 0 có chứng từ | A/C | PASS |
| R11 | W F1/F2 | J0 đủ proof, không item giả | A/B | PASS |
| R12 | +200/−200 | Hai khoản, tổng signed 0 | A/C | PASS |
| R13 | W | Fee/J/r phần đủ 2/3 | A/B | PASS |
| R14 | `0012` | Giữ bốn ký tự | A/B | PASS |
| R15 | I/7 và P/2 | Sáu ký tự, hai khoảng trắng | A/B | PASS |
| R16 | `6204` bare | Khác chuỗi có khoảng trắng | A/B/C | PASS |
| R17 | I/10 | `10O000` chứa O | A/B | PASS |
| R18 | Empty/NULL/zero/invalid | Giữ bốn trạng thái riêng | A/C | PASS |

### Literal recheck

Đọc lại trực tiếp từ hai CSV.

| Locator | Biểu diễn quan sát | Length | UTF-8 hex |
|---|---|---:|---|
| I/2.reference_id | `0012` | 4 | `30 30 31 32` |
| P/5.reference_id | `0012` | 4 | `30 30 31 32` |
| I/7.reference_id | `␠6204␠` | 6 | `20 36 32 30 34 20` |
| P/2.reference_id | `␠6204␠` | 6 | `20 36 32 30 34 20` |
| I/10.amount | `10O000` | 6 | `31 30 4F 30 30 30` |

Phép so với chuỗi trim làm thay đổi giá trị và đã bị phát hiện.

### Cross-revision regression

| Dependency | Nguy cơ | Kết quả |
|---|---|---|
| TR-02 × RV01 | Bắt buộc có Original trước Candidate | Không phát hiện |
| RV01 × RV05 | Hold tạo thêm member trong hợp scope | Không phát hiện |
| RV03 × RV06 | Zero và J0 bị đồng nhất | Không phát hiện |
| RV04 × RV07 | Export bỏ restriction khi đổi version | Không phát hiện |
| RV05 × RV07 | v2 thay đổi báo cáo v1 | Không phát hiện |
| RV08 × TR-02 | Locator đúng nhưng literal bị chuẩn hóa | Không phát hiện |
| RV08 × DD1-C11 | Search làm mất leading zero | Không phát hiện |
| RV02–07 × DD1-C09 | KPI card che thiếu coverage | Không phát hiện |

**Regression result: 26/26 cases PASS AT DESIGN LEVEL.**

### N01–N30 · các giả định sai phải loại trừ

| ID | Mutation / giả định sai | Invariant và expected rejection | Control / Locator | Result |
|---|---|---|---|---|
| N01 | Thay U1 bằng Q1 trong mẫu 8 | So đúng tập, từ chối dù cùng count | PACK311,12M | PASS |
| N02 | IT-027 hai lần thay IT-084 | Kiểm identity, không chỉ tổng tiền | PACK324, AP09 | PASS |
| N03 | Thay A009 bằng B011 trong R | Phát hiện field khác dù đủ 18 | DD208 | PASS |
| N04 | X1 có ba Reason nên tính ba Unit | Distinct u | PACK281–283 | PASS |
| N05 | SC-13 gộp hai site thành một | V phải bằng 2 | PACK371 | PASS |
| N06 | Hai claim IT-027 cộng 10000 | Một item 5000 | PACK198,351 | PASS |
| N07 | Cùng r,L dùng chung raw | Phải phân biệt j0/j1 | B1575 | PASS |
| N08 | Claim chỉ giữ một target | Bảo toàn nhiều selector | C1676 | PASS |
| N09 | Dùng cùng usage cho hai snapshot | Khóa theo s | C1681 | PASS |
| N10 | Lọc thành công và đổi B thành 6/6 | Official B giữ 6/8 | C1163 | PASS |
| N11 | Refresh tạo một request ghi | Số intent mới phải bằng 0 | A181 | PASS |
| N12 | View s0 chứa dữ liệu s1 | Từ chối mixed-version | RC18 | PASS |
| N13 | Missing thành 0 VND | Chưa xác định | C1301 | PASS |
| N14 | Draft thành committed | TX3/TX4 phải đủ | C1451–1452 | PASS |
| N15 | Export observed thành full | Giữ L3 | C1321 | PASS |
| N16 | FULLY_EXPLAINED tự tạo EXPLAINED khi còn X | DT03 trước DT05 | C1006,1026 | PASS |
| N17 | Hợp SC-16b thiếu proof | B hợp chưa xác định | PACK377 | PASS |
| N18 | Trim I/7.reference_id | Sáu ký tự phải giữ | CSV I/7 | PASS |
| N19 | Xóa field và viện dẫn V6 | Thiếu key bắt buộc | DD208–211 | PASS |
| N20 | Chuyển D004 từ R sang T | Phát hiện wrong output | C1344,1375 | PASS |
| N21 | D005 lấy outcome_code | Basis selector riêng | B1529 | PASS |
| N22 | Publication dùng selector value | Selector publication riêng | B1530 | PASS |
| N23 | M_MULTI thành SLA | Tier chỉ dùng display | DT98 | PASS |
| N24 | 0/0 hiển thị 0% | Undefined | PACK374 | PASS |
| N25 | Lặp P/2 thay P/3 | Phát hiện multiset sai | PACK396 | PASS |
| N26 | ΣΔ=0 làm mất Σabs=2 | Giữ hai measure | PACK347 | PASS |

### N27 — WITHHELD LOST AFTER TAB CHANGE

| Thuộc tính | Nội dung |
|---|---|
| Class | A/C |
| Source | A181, C1287–1324,1590–1593, RC18–21 |
| Precondition | Committed s có measure đang bị withheld |
| Mutation | Chuyển tab, drill-down, return hoặc rerun làm mất restriction |
| Expected rejection | Resolve lại đúng K/s và measure, giữ withholding và permission |
| Control | 11W,12M,12W,14C/W/D/A |
| States | ST18,19,22,23 |
| Limitation | Chưa kiểm cache/session runtime |

Đã đối bốn đường chuyển trạng thái:

| Tác động | Mutation bị loại |
|---|---|
| Đổi tab | Mất nhãn withheld |
| Drill-down | Hiện full value không có quyền |
| Return | Thay unknown bằng zero |
| Rerun | Dùng cache khác K/s |

C3 giữ L1, C5 cung cấp L2/L3, C4 resolve authority và C6 giữ restriction trên các view.

EX-B kiểm lại permission trước khi xuất.

**Result: PASS — design rejection demonstrated.**


### N28 — COLOR-ONLY STATE COMMUNICATION

| Thuộc tính | Nội dung |
|---|---|
| Class | A/C |
| Source | VIS-B, DD1-C10/15, annotation tại §11–17 và §25 |
| Precondition | Có nhiều trạng thái phải phân biệt |
| Mutation | Bỏ màu và bỏ toàn bộ nhãn có nghĩa |
| Expected rejection | Người dùng vẫn phải phân biệt được trạng thái bằng thông tin có nghĩa |
| Control | 01W,02W,04W,05W,07O,11W,12W,14W |
| States | ST07–11,13,15,17–19 |
| Limitation | Chưa kiểm WCAG, contrast và screen reader runtime |

Đối chứng sau khi loại bỏ màu:

| State nghiệp vụ | Nội dung phân biệt phải còn |
|---|---|
| Confirmed | Nhãn xác nhận và căn cứ |
| Inconclusive | Chưa kết luận và nguyên nhân |
| Partial | Phần đủ, tử/mẫu và phạm vi |
| Withheld | Hoãn công bố, nguyên nhân, điều kiện mở lại |
| Missing | Nội dung thiếu, nguồn hoặc member liên quan |

Đối chứng bỏ cả chữ và tín hiệu có nghĩa không giữ được khả năng phân biệt năm trạng thái. Mutation vi phạm DD1-C10.

**Result: PASS AT DESIGN LEVEL.**


### N29 — VERSION WITHOUT PREVIOUS UNIT

| Thuộc tính | Nội dung |
|---|---|
| Class | A/C |
| Source | A L133, C1435–1437,1590–1592, DD1-C11/13 |
| Precondition | Unit u0 đang được chọn tại s0 |
| Mutation | Chuyển sang s1 không chứa u0 nhưng giữ detail cũ |
| Expected rejection | Resolve identity theo s1, vô hiệu selected row cũ |
| Control | 13T/D/A,06K/T/D,07K,10K |
| States | ST15,16,22 |
| Limitation | Chưa thực hiện chuyển version trên phần mềm |

Đối chứng:

```text
Old selection = (s0,u0)
New context   = s1

u0 không thuộc membership của s1.
```

Expected:

- Không giữ detail theo row index.
- Không lấy claim hoặc membership của s0.
- Thông báo Unit không tồn tại tại bản đang chọn.
- Không tạo Unit rỗng.
- Không trình giá trị 0.
- Có đường trả về s0 khi người dùng chủ động chọn lại.

**Result: PASS AT DESIGN LEVEL.**


### N30 — RECEIPT WITHOUT ASSESSMENT

| Thuộc tính | Nội dung |
|---|---|
| Class | A/C |
| Source | C RL01–10, TX1–4, IR14 L1567, JR03 revised |
| Precondition | Receipt đã xác nhận, chưa có committed assessment |
| Mutation | Từ receipt tự mở Results hoặc tạo kết luận |
| Expected rejection | Chỉ đọc intake có thực, không sinh assessment |
| Control | 03R/L,04C/T/A,10P, J06/J13 |
| States | ST05, có thể đồng thời ST08/09 |
| Limitation | Chưa kiểm runtime command routing |

Tập identity conceptual:

```text
{q, binding, r, j, v}
```

Không có g, t hoặc s được chứng minh.

Do đó không đủ điều kiện để trả Unit hoặc KPI của committed snapshot.

**Result: PASS AT DESIGN LEVEL.**

### Đối chiếu 11 nhóm phản ví dụ của PLAN §18.4

| Nhóm | Negative requirement | N-ID | Control / Evidence | Result |
|---:|---|---|---|---|
| 01 | Thay FLD giữ số lượng | N03,19,20 | DD208–211, 78 keys | PASS |
| 02 | Thay member cùng số tiền | N02 | IT-027/084, KPI10 | PASS |
| 03 | Nhân dòng do Reason hoặc claim | N04,05,06 | P/A/V, U28 | PASS |
| 04 | Cùng locator khác projection | N07 | AP01, B1575 | PASS |
| 05 | Evidence v2 dùng cho v1 | N09,12,29 | AP08, RC18 | PASS |
| 06 | Lọc bỏ member thiếu rồi trình toàn kỳ | N01,10,15,27 | Official population, L2/L3 | PASS |
| 07 | Đổi tab mất withheld | N27 | ST18/19/22/23 | PASS |
| 08 | Zero thay unknown | N13,24,27 | C1297–1305 | PASS |
| 09 | Export draft | N14,15,30 | TX3/TX4, EX-B | PASS |
| 10 | Bản mới thiếu Unit cũ | N29 | DD1-C11/13 | PASS |
| 11 | Mất màu và thiếu nhãn | N28 | VIS-B, DD1-C10 | PASS |

### Kiểm các negative case bổ sung ngoài 11 nhóm

| ID | Nghĩa vụ kế thừa |
|---|---|
| N08 | Một claim nhiều target |
| N11 | Refresh tạo intent trái phép |
| N16 | Classification bị hiểu thành outcome |
| N17 | Hợp scope thiếu proof |
| N18 | Trim literal |
| N21 | Basis bị thay bằng outcome_code |
| N22 | Publication sai selector |
| N23 | Display tier thành SLA |
| N25 | Locator bị thay nhưng giữ count |
| N26 | Signed sum che mất absolute discrepancy |

### NC01–07 · regression riêng của hai đính chính cuối

**Phương pháp:** Đối chứng tĩnh trên thiết kế. NC01–02 có thêm kiểm tra tập hợp trong bộ nhớ.

| ID | Counterexample | Kết quả kiểm chứng thực tế | AI result |
|---|---|---|---|
| NC01 | Khai báo 40 mappings khi chỉ có 39 distinct ID | Tổng từng nhóm bằng 39, phát hiện sai lệch 1 | PASS |
| NC02 | Thêm M004 lần thứ hai | 40 phần tử nhưng vẫn chỉ 39 distinct ID, phát hiện duplicate | PASS |
| NC03 | Tìm O1 trong Review Population W | O1 không thuộc `{X1,U1,Q1}`, sử dụng V06 | PASS |
| NC04 | Bắt SC-03a đã khớp qua Exception List | Không có căn cứ bắt buộc Unit S thuộc Review Population, sử dụng V06 | PASS |
| NC05 | Giữ filter scope Q khi chuyển sang O1 | Filter không tương thích, yêu cầu resolve lại trước khi mở O1 | PASS |
| NC06 | Thêm O1 vào Review Population | Mâu thuẫn PACK L277, giữ nguyên population đã duyệt | PASS |
| NC07 | Mở Unit, credential hoặc evidence không tồn tại trong snapshot | Kiểm K/s, identity và quyền truy cập, từ chối dữ liệu không hợp lệ theo RC18 | PASS |

**Targeted negative verification: 7/7 PASS ở cấp thiết kế.**

Hai tập N và NC độc lập, có thể kiểm cùng một rủi ro. Không cộng với CASE-R hoặc CASE-D2-R như các test phần mềm. Tổng DW theo thiết kế là 23 PASS và 1 PARTIAL tại DW13.

<a id="s28"></a>

## 28. AI Verification and Acceptance Criteria

**AI Verification · D.4 v1.0.** Lượt 1 đối chiếu cấu trúc, ID, khóa, cardinality, liên kết và phạm vi tệp. Lượt 2 đọc ngữ nghĩa, lần theo fixture, thử phản ví dụ trên giấy và kiểm tập trong bộ nhớ. N01–30 và NC01–07 ở §27 ghi những giả định cần loại trừ. Không dùng kết quả chạy phần mềm làm bằng chứng. Git, ZIP và các tập ID được kiểm trực tiếp. Quyết định PO và kết quả lịch sử được kế thừa.

| ID | Tiêu chí | Phương pháp | Nguồn | Locator D.4 | Quan sát | Kết luận | Giới hạn |
| --- | --- | --- | --- | --- | --- | --- | --- |
| V-D01 | Authorization và baseline | Đối governance, hash và file scope | G-D4, CHG, CK | §01–03 | ZIP và 8 digest khớp, chỉ một đích D.4 | PASS | Quyền theo PO |
| V-D02 | 2 role × 4 output | Kiểm từng route và mục tiêu nghiệp vụ | MVP, A, CK437 | §05–07, matrix A | 8 khóa NV/CV × R/E/T/B có đường đọc | PASS | Chưa Human |
| V-D03 | Journey và navigation | Kiểm entry, action, exit, return và recovery | D.1 JF, D3-RV08/14 | §06–10,20,29 | 10 JF, JR03 tách hai intent, JR05 qua Results và resolve lại filter | PASS | Session chưa chạy |
| V-D04 | 4 output contracts | So producer, consumer, grain, availability và export | DD208–211, B17, C20 | §10,14–17,21,23 | Unit, review, selector và measure giữ grain, permission, đường về | PASS | EX-B trên giấy |
| V-D05 | 78 references và 66 FLD | Set comparison hai chiều, kiểm từng output | DD, FM, RTM, B, C | §23–24 | 78 khóa đúng output, 66 FLD, S1–9 có 39 mapping, 33 FLD. N03, NC01–02 | PASS | Không đo layout |
| V-D06 | Báo cáo 13 KPI | Đối từng measure và member với W | KPI, PACK311–327 | §17–18, matrix B | W có Ω=10, I=8. Card 6/8, 1/8, 1/8. Contribution và giới hạn theo measure | PASS | Expected W |
| V-D07 | KPI-08 | Đối K08-01–12, alias và eligibility | B17, C1194–1211 | §18 K08, DW16 | 12 đối chứng. Chặn đếm alias và không chọn representative tranh chấp | PASS | A/B/C |
| V-D08 | KPI-10/J0 | Đối K10-01–10, item và UNIT coverage | C1213–1224, PACK324 | §17–18 K10, DW07 | 10 đối chứng. Hai khoản verified, Fee 2000, J0 có proof, coverage UNIT 2/3 | PASS | Không dựng claim |
| V-D09 | Status và decision | Đối 16/5/25, 6 DT/7 bước, 5 outcome | DT, C16–17 | §14, DW09 | 16 MAP-D, 5 trạng thái, 25 tổ hợp, 6 DT qua 7 bước, 5 outcome | PASS | Không chạy engine |
| V-D10 | Reason và exception | Đối 21 code, 8 tier, P/A/V và basis | C18, PACK281–292 | §15,18, DW11 | 21 Reason, 8 tier. W 1/3/3 và 3/5/5 theo population | PASS | Tier không là SLA |
| V-D11 | Amount và Timing | Exact money, T1 và các biên | DEC-003–005, C13–15 | §14–15, DW08/10/23 | 0 VND, ±172800 trong, ±172801 ngoài. Thiếu event/zone/precision giữ mở | PASS | Phần lẻ class C |
| V-D12 | Intake và DQ | RL01–10, hợp đồng TX1, 11 DQ/16 subcheck | SS, DQ, C6–9 | §12–13, DW01/02/12/13 | 10 RL, TX1, 11 DQ/16 subcheck. Phân biệt hold, thiếu nguồn và header-only | PASS | Không nâng SC-01a |
| V-D13 | UI state | Đối từng ST với trạng thái nguồn và quyền thao tác | D.2, D.3 ST | §19, N27–30 | 23 × 13, từng mã guard theo ST, giải thích và phục hồi theo owner | PASS | Đồng thời trên giấy |
| V-D14 | Snapshot và publication | TX2–4, L1–L3, historical read | B16, C20–22 | §19,21–22, DW19 | TX2–4, L1–L3, không thay membership khi đổi version hoặc lọc | PASS | Chưa thử cache |
| V-D15 | Retry và recovery | ID-1–7, IR01–14, RC01–21 | C23, B W9 | §13,22, DW03/04 | 7 ID, 14 IR, 21 RC. Lookup và kiểm writer trước retry | PASS | Chưa fault injection |
| V-D16 | AP01/AP08 | Projection, selector, item, version và usage | TR-02, B20, C24 | §16, DW20/21 | AP01 ghim j, I06/I13 đúng chiều, item, selector, version. N07/09 | PASS | Restore chưa chạy |
| V-D17 | Export | Đối dữ liệu, metadata và permission với view nguồn | A, C20, EX-B | §21 WF-14 và WF-14A, DW22 | Selection có K/s, restriction, permission và metadata. Từ chối draft | PASS | Không xuất file |
| V-D18 | UX và accessibility | Nhãn, typography, color independence, hierarchy | DD1-C10/15/16 | §11–17,25, N28 | Nhãn chữ, VIS-B, wireframe và đường 11W → 12M → 12C/W → 12A → 10P/U | PASS | Chưa render hoặc đo WCAG |
| V-D19 | Walkthrough regression | Đối 24 DW, expected, evidence class và GAP | PLAN §17, PACK, VR117 | §27 DW01–24 | 23 PASS. DW13 PARTIAL, SC-01a/v1 thiếu proof receipt lịch sử | PARTIAL | REV-003E-09 OPEN |
| V-D20 | Exceptions và OQ | Đối 4 finding, 13 OQ và approved limitations | CHG-030, VR, HU | §26,30 | 4 REV, 13 OQ mở, 0/59 độc lập, 52 + 154 = 206 | PASS | Kế thừa |
| V-D21 | UAT và D-AC | Đối phiếu, nguồn, PASS/FAIL và trách nhiệm PO | PLAN §§19–21 | §28–29 | 16 D-AC, 15 phiếu, 38 liên kết phủ 24 DW, trường PO trống | PASS | Chưa nghiệm thu |
| V-D22 | Handoff và repository integrity | Đối downstream obligation, digest, diff và scope | G-D4, AGENTS, CK | §01,03,30 | Một file D.4, giữ tracked diff, hash A/B/C và governance, có receiver | PASS | Kiểm tại thời điểm báo cáo |

Tổng hợp AI Verification ở cấp thiết kế · 21 PASS, 1 PARTIAL tại V-D19. Không thay thế đánh giá của Reviewer.

### D-AC-01–16 · điều kiện theo Final PLAN §20

### D-AC-01–04 — Roles, journeys và design coverage

| ID | Objective, source và scope | Verification method và evidence | Measurable PASS | FAIL | Dependency |
|---|---|---|---|---|---|
| D-AC-01 | Đúng scope Demo MVP. DEC-001, MVP §§4–11, A §5 | Đối roles, nguồn, hành động và exclusions với requirements register | Đúng hai vai trò, hai nguồn, bốn output và không phát sinh trách nhiệm nghiệp vụ mới | Thêm role, workflow hoặc hành động ngoài approval | Approved MVP và governance |
| D-AC-02 | Bao phủ hành trình. P4-AC-04, A L77–80, C §29.2 | Lần từng JR-01–08 qua journey, wireframe, DW và UAT | 8/8 route có mục tiêu, entry, context, action, expected understanding, drill-down và return phù hợp | Chỉ liệt kê role/output hoặc người dùng không hoàn thành được mục tiêu | D.1, D.2 |
| D-AC-03 | IA và navigation có căn cứ. A §§5–10, B §26, C §30 | Đối IA options, screen inventory, flow và action matrix | 11 khu vực chức năng được phân bổ hoặc có lý do rõ, không có đường quan trọng bị cụt, giữ đúng context | Mất version, thao tác mơ hồ hoặc thiếu recovery | D.1 và quyết định IA của PO |
| D-AC-04 | Wireframe có thể review trực quan. CK L437 | Kiểm wireframe chính, biến thể, chú thích và liên kết trạng thái | Mọi route bắt buộc có bằng chứng trực quan đủ đọc và nhận biết action, state, limit | Wireframe chỉ có tên vùng, thiếu nội dung hoặc không phân biệt restriction | D.2 và phương thức wireframe được PO chọn |

### D-AC-05–08 — Output, intake và semantics

| ID | Objective, source và scope | Verification method và evidence | Measurable PASS | FAIL | Dependency |
|---|---|---|---|---|---|
| D-AC-05 | Bảo toàn bốn output contracts. DD §5, B §17, C §20.2 | Đối contract register, screen, field và walkthrough của từng output | 4/4 output giữ đúng grain, context, eligibility, detail, filter, return, empty/error và export | Thay grain, mất member hoặc không truy được input | Accepted B/C |
| D-AC-06 | Intake, DQ và source controls. SS §3, A L146–148, C §§6–9 | Đối RL01–10, các loại input TX1 và 11 DQ/16 subcheck ở mức tác động UI | Phân biệt preview, receipt, invalid, missing, header-only, zero byte, raw hold và hướng xử lý có căn cứ | Xác nhận sai receipt, xóa raw hoặc suy kỳ rỗng | C §§6–9 và DQ |
| D-AC-07 | Đúng assessment và monetary/time semantics. DEC-002–006, C §§10–16 | DW-05–10,23–24 và đối sáu chiều | 6/6 chiều có disposition và trace. ID nguyên văn, M2 chính xác, T1 đúng hai biên và trường hợp thiếu | Gán kết quả cấp cặp không hợp lệ, mất dấu, đổi ngưỡng hoặc dùng dữ kiện thiếu | A/B/C, BR |
| D-AC-08 | Đúng exception classification. DEC-010, DT, C §§16–18 | Đối tập ID, thứ tự, trigger, exclusion, P/A/V và phản ví dụ | 16 MAP-D, 5 status, 25 tổ hợp, 5 outcome, 21 Reason, 8 tier, 6 DT/7 bước có đường diễn giải đúng. Phân biệt FULLY_EXPLAINED và EXPLAINED | Sai precedence, ép primary, mất site hoặc đánh đồng basis với Reason | D-AC-07 và CF-004C-02/03 |

### D-AC-09–12 — Mapping, KPI, trace và publication

| ID | Objective, source và scope | Verification method và evidence | Measurable PASS | FAIL | Dependency |
|---|---|---|---|---|---|
| D-AC-09 | Field mapping đầy đủ. DD L208–211, B §§17,22–23, C §§20,25 | So tập theo output và truy xuôi/ngược tới screen, state, field usage | 18/12/26/22 bằng 78 quan hệ, 66 FLD phân biệt, không thiếu hoặc thừa semantic, mỗi quan hệ có đường sử dụng | Đủ tổng nhưng sai field, sai output, grain hoặc selector | D.1–D.2 và accepted model |
| D-AC-10 | KPI reporting. DEC-007, KPI Dictionary, B §17, C §§19–20 | Đối từng measure với member, W, coverage và restriction. Kiểm K08-01–12, K10-01–10 | 13/13 nhóm truy được population, contribution, coverage, version và điều kiện công bố. Đúng Option B, J0, signed/absolute và member_kind | Sai member, alias, công thức, mô hình coverage hoặc tạo khoản giả | D-AC-05,09 |
| D-AC-11 | Traceability hai chiều. B AP01–16, C §24 | Lần cả hai hướng, gồm AP08 S1–S8, projection history và raw hold | Mọi đường bắt buộc tới đúng source hoặc căn cứ thiếu, đúng j, đúng selector, s, item và purpose | Truy bằng receipt và locator thiếu j, nhầm claim hoặc tạo raw giả | D-AC-09, R-A và B3-DOC-01/02 |
| D-AC-12 | UI state và publication. A §10, C §§18–23 | Đối state/action matrix và thử các nhánh L1–L3, technical block, export | 23 tình huống ST được đối chiếu hoặc phân rã tương đương có căn cứ. Mọi transition giữ quyền công bố, version và phạm vi | Bypass restriction, lộ draft, đổi unknown thành zero, filter tạo KPI sai | D-AC-05–11 |

### D-AC-13–16 — Recovery, UX, verification và handoff

| ID | Objective, source và scope | Verification method và evidence | Measurable PASS | FAIL | Dependency |
|---|---|---|---|---|---|
| D-AC-13 | Retry, history và export integrity. A §18, B W9, C §§21–23 | Đối ID-1–7, IR01–14, RC01–21, payload conflict và export round-trip trên giấy | Mọi ca có visibility, action, recovery và limitation phù hợp. Đọc lại bản cũ, không nhân request do rerun | Ghi lặp, ghi đè, retry thiếu proof, mixed version hoặc export sai K | Approved recovery model |
| D-AC-14 | UX rõ ràng và khả thi. AGENTS, DEC-009, A §§13–14 | Đối phương án, nhãn, typography, context, accessibility và feasibility checklist | Hai vai trò có thể phân biệt trạng thái bằng chữ, đọc ID/tiền/thời gian, tìm limitation và quay lại đúng context trên thiết kế | Dựa duy nhất vào màu, che cảnh báo hoặc phụ thuộc công nghệ chưa được duyệt | PO lựa chọn phương án D.2 |
| D-AC-15 | Walkthrough và HUMAN UAT readiness. P4-AC-04, A/B/C và PACK | Đối từng DW, UAT, role/output coverage và source locator | 24/24 nhóm DW được xử lý với expected có căn cứ hoặc GAP minh bạch. 15/15 phiếu đủ trường, 8 route và 13 KPI có đường kiểm. HUMAN UAT do PO xác nhận riêng | Thiếu route, tự điền UAT, nâng evidence, thiếu điều kiện PASS/FAIL | D.3 và D.4 |
| D-AC-16 | Handoff, preservation và repository integrity. CK, A/B/C, VR và HU | Đối digest, file scope, 4 finding, 13 OQ, historical counts và receiver | Đúng một deliverable, giữ mọi baseline và ngoại lệ, có owner/receiver cho GAP, đủ thông tin tái kiểm phiên bản | Tạo file trái quyền, thay nguồn, tự đóng finding hoặc không xác định được mức bằng chứng | Toàn bộ D-AC trước và quyền D.4 |

### AC-to-Evidence · chỉ đánh giá mức sẵn sàng

| AC | Chủ đề | Locator | Readiness | Giới hạn |
| --- | --- | --- | --- | --- |
| D-AC-01 | Scope | §02–05, UI01–26 | Có căn cứ review | Chưa nghiệm thu |
| D-AC-02 | Journey | §06–07, JR01–08, matrix A | Có căn cứ review | Chưa Human UAT |
| D-AC-03 | IA | §08–10, §19, §25 | Có căn cứ review | Chưa triển khai |
| D-AC-04 | Wireframe | §11, WF-01–14 và 8 biến thể | Có căn cứ review | Chưa render |
| D-AC-05 | Output | §14–17, §20–23 | Có căn cứ review | Chưa có implementation |
| D-AC-06 | Intake/DQ | §12–13, DW01–04/12–13 | Có giới hạn | SC-01a historical |
| D-AC-07 | Assessment | §14, DW05–10/23–24 | Có căn cứ review | Runtime deferred |
| D-AC-08 | Exception | §14–15, DW08/09/11 | Có căn cứ review | Human observation |
| D-AC-09 | Field mapping | §23–24, M001–078 | Có căn cứ review | Chưa kiểm UI chạy |
| D-AC-10 | KPI | §17–18, matrix B, K08/K10 | Có căn cứ review | OQ07/09 OPEN |
| D-AC-11 | Traceability | §16,24, DW20–21 | Có căn cứ review | Restore/runtime |
| D-AC-12 | State/publication | §19–22, N27 | Có căn cứ review | Runtime cache |
| D-AC-13 | Recovery/export | §13,21–22, DW03/04/19/22 | Có căn cứ review | Chưa fault injection |
| D-AC-14 | UX feasibility | §11–17,25, N28 | Có căn cứ review | Accessibility thực đo |
| D-AC-15 | Walkthrough/UAT | §27,29, U01–15 | Có giới hạn | DW13 PARTIAL |
| D-AC-16 | Handoff/integrity | §01,03,26,30, V-D22 | Có căn cứ review | Kiểm dấu vết tại thời điểm lập báo cáo |

### P4-AC-04 · PENDING

> Hai vai trò walkthrough đủ bốn đầu ra. 13/13 nhóm KPI truy được population, contribution, coverage, version và điều kiện công bố. Bằng chứng ở wireframe và phiếu UAT.

### MATRIX A — Role × Output

| JR | Role | Output | Wireframe và evidence | DW | UAT | Limitation |
|---|---|---|---|---|---|---|
| 01 | NV | R | 06T/D,07O/S/M | 05,07,10,23 | 02,04,06 | Chưa Human |
| 02 | NV | E | 04T,08R,09Q,10L | 12,13 | 08 | SC01a |
| 03 | NV | T | 03R/L,04A,10P hoặc 06→07T→10 | 01,05,20,21 | 01,02,14 | Intake/committed tách riêng |
| 04 | NV | B | 11C/W/B/R,V12 | 14,15,18,23 | 09,10,12 | OQ09 |
| 05 | CV | R | 06F/T → 07I/P/S/O/T → 10 theo evidence. V08 conditional, V09 khi applicable | 06,08,09,24 | 03,05 | Chưa Human |
| 06 | CV | E | 08P/T/D,09O/R/E | 06,08,11,12 | 03,05,07,08 | Chưa Human |
| 07 | CV | T | 09T,10K/P/U/B | 07,11,20,21 | 04,07,14 | Selector runtime |
| 08 | CV | B | 11R,V12,13D,WF11A–C | 11,15,16,17,19 | 11,13 | OQ07/09 |

Đường thiết kế bổ sung NV tại DW17 và DW19 được giữ tại §27. Không thay đổi phân bổ JR/UAT đã duyệt.

### MATRIX B — KPI × Evidence

W/v1 ở bảng dưới là DS-01/SC-00/v1. Mỗi measure resolve theo K/s tương ứng.

| KPI | Population | Contribution | Coverage W | Version | Publication | WF / Detail | DW / UAT | GAP |
|---|---|---|---|---|---|---|---|---|
| 01 | Ω | Distinct Unit | 10/10 | W/v1 | Phân bố đủ | 11P→V12 | 15/10 | Human |
| 02 | I | S | 8/8 | W/v1 | Bổ sung | 11S→V12 | 15/10 | Human |
| 03 | I | S+F | 8/8 | W/v1 | Chính, đủ scope | 11B→V12 | 15/10 | Human |
| 04 | S/F/X | S+F | 7/7 | W/v1 | So sánh | 11S→V12 | 15/10 | Human |
| 05 | I | X distinct | 8/8 | W/v1 | Chính | 11B→08P | 15/10 | Human |
| 06 | I,Ω | Uᵢ, Uᵢ+Q | 8/8,10/10 | W/v1 | Chính/bổ sung | 11B/S→V12 | 15/10 | Human |
| 07 | Confirmed/Review | P/A/V | 1/1,3/3 primary | W/v1 | Đúng code/site | 11R→08P/09R | 11,15/11 | Human |
| 08 | Source/basis | ORIGINAL/RAW hợp lệ | 8/8,5/5,3/3 | W/v1 | Observed/verified | 11T/R→10O/P | 15,16/11 | Runtime alias |
| 09 | D | ΣΔ,Σabs | 5/5 | W/v1 | Quantity đủ | 11T/R→07S | 15,23/12 | Human |
| 10 | Item và N | Fee, signed J | 2/3 riêng | W/v1 | Phần đủ | 12F/T/C/W | 07,15/12 | U1 thiếu |
| 11 | N | r, classification | 2/3 | W/v1 | Phần đủ | 11T/R→07M | 07,15/12 | U1 thiếu |
| 12 | L | Duration, H | 8/8 | W/v1 | Event/precision đủ | 11T/R→07S | 10,15/12 | T1 runtime |
| 13 | Từng measure | Đủ/thiếu/ngoài | 2/2,5/5,2/3,8/8 | W/v1 | Theo measure | 11C/T/R→V12 | 15/12 | Human |

Các giá trị coverage `2/3` áp dụng độc lập cho Fee, J và residual.

Điều kiện publication được đọc tại 11W, 12M/W và kiểm lại tại 14C/W/A.

P4-AC-01–07 PENDING. Matrix A liên kết JR với phiếu theo hành trình. Matrix B cho ví dụ kiểm từng chỉ tiêu, không mở rộng tập UAT–DW. Chưa có quan sát của người dùng.

### Chỉ mục bằng chứng cho ChatGPT Independent Review

Dùng 24 chủ đề của PLAN §22 cho G-D4. Phạm vi thẩm quyền hiện tại là tạo D.4 và kiểm thiết kế. Kết luận thuộc Reviewer.

| Reviewer ID | Chủ đề | Phép kiểm độc lập | Bằng chứng D.4 |
| --- | --- | --- | --- |
| REV-004D-01 | Authorization, AGENTS, CHG-035 | Đối quyền, file scope, trạng thái và hash | §01–03,30 |
| REV-004D-02 | Source inventory, CK, A/B/C | Tái tìm locator, phân biệt nguồn trực tiếp và kế thừa | §03,26 |
| REV-004D-03 | MVP roles và scope | Đối MVP §§4–11, A §5 với role register | §02,05 |
| REV-004D-04 | Role × Output | Chọn từng JR và lần xuyên hành trình | §07, matrix A |
| REV-004D-05 | IA và navigation | So các phương án, entry, drill-down và return | §08–10,20,25 |
| REV-004D-06 | Wireframe và visual evidence | Kiểm trực quan wireframe với annotation và trạng thái | §11–17,21–22 |
| REV-004D-07 | Intake và receipt | Đối SS, A L148, C RL01–10 và TX1 | §12–13, DW01 |
| REV-004D-08 | DQ, missing, invalid, raw hold | Kiểm SC-18,19a,15b,01a và owner | §13, DW02/12–14 |
| REV-004D-09 | Bốn output contracts | Đối độc lập B §17 và C §20.2 | §14–17,23 |
| REV-004D-10 | 78 references và 66 FLD | Tái lập tập từ DD/B/C, thử thay field giữ tổng | §23–24, NC01/02 |
| REV-004D-11 | Matching và duplicate | Kiểm literal, cạnh tranh, SC-03a/b,04 | §14,16, DW06 |
| REV-004D-12 | Assessment, status và decision | Đối 6 chiều, 16 MAP-D, 25 tổ hợp, 6 DT/7 bước và CF-03 | §14, DW09 |
| REV-004D-13 | Exception và P/A/V | Đối 21 Reason, 8 tier, SC-13 và SC-14a | §15, DW11 |
| REV-004D-14 | VND và Timing | Kiểm M2/T1, ±1 VND, ±172800, thiếu zone | §14, DW10/23 |
| REV-004D-15 | KPI-01–13 và DEC-007 | Tái lập member của W, đổi một member giữ tổng | §17–18, matrix B |
| REV-004D-16 | KPI-08 | Đối K08-01–12, RAW/ORIGINAL và pair measure | §18 K08, DW16 |
| REV-004D-17 | KPI-10/J0 | Đối K10-01–10, C §§8,14,19 | §18 K10, DW07 |
| REV-004D-18 | Summary và publication | Kiểm SC-15–17, exact ratio, L1–L3 | §17–18,21, DW14/17/18 |
| REV-004D-19 | AP01/AP08 và lineage | Đổi projection, input_attr, target_attr và s | §16, DW20/21 |
| REV-004D-20 | Retry, history và export | Đối ID-1–7, IR/RC, thao tác refresh, đổi version và xuất | §13,21–22, DW22 |
| REV-004D-21 | UX và Streamlit feasibility | So task-based usability, mất màu, ID dài, trạng thái lỗi | §25, N28 |
| REV-004D-22 | Walkthrough và historical preservation | Đối DW với PACK, VR, HU và limitations C | §26–27, DW13 |
| REV-004D-23 | D-AC, HUMAN UAT và P4-AC-04 | Lần từng AC về phương pháp, wireframe, UAT và owner | §28–29 |
| REV-004D-24 | Deliverable, handoff và closure boundaries | Đối file, digest, cross-reference, OQ, GAP và receiver | §01,03,26,30 |

<a id="s29"></a>

## 29. HUMAN UAT Preparation

**HUMAN UAT NOT PERFORMED.** Đọc trên tài liệu D.4 v1.0. Người đánh giá đi theo các bước tại vùng WF mang cùng số view, nêu căn cứ, kiểm đường quay lại và đối chiếu điều kiện đạt/trượt. Mỗi scenario dùng context riêng. Ký hiệu mũi tên bao gồm các bước trung gian của §09. Chỉ mở V09 khi có đường hợp lệ. Các trường cuối mỗi phiếu dành riêng cho PO.

<a id="u01"></a>

### U01 · Dữ liệu đã được nhận đến bước nào?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV |
| Fixture và điều kiện vào | W, SC-18a–e/v1, request recovery |
| Bước đọc trên wireframe | 02I/E/T/W→03D/A/R/L→04C/T→05R/S/A |
| Expected | Preview, byte, receipt, contract error, lookup và retry độc lập |
| Điều kiện PASS | Chỉ đúng trạng thái và cách phục hồi, giữ delivery |
| Điều kiện FAIL | Báo thành công sớm, tạo giao lặp hoặc tự lập assessment |
| Nguồn · Class | PACK18–19,381–385, C405–433,1551–1567 · A/B/C |
| Journey | JR-03 |
| DW | 01–04 |
| D-AC | 02,06,13 |
| Giới hạn | Design ready, recovery runtime deferred. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u02"></a>

### U02 · Cặp trực tiếp có khớp không?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV |
| Fixture và điều kiện vào | W/S1, `0012`, SC-06/v1 |
| Bước đọc trên wireframe | 06F/T→07I/P/S/O→07T→10P |
| Expected | S1 1:1, I/2 và P/5, 100000/100000, Δ=0, Δt=0, DT06 |
| Điều kiện PASS | Giữ `0012`, đúng chiều, chỉ được basis |
| Điều kiện FAIL | Mất leading zero, sai chiều, thiếu basis hoặc bỏ sai lệch ±1 |
| Nguồn · Class | PACK249,262,347 · A/B |
| Journey | JR-01, JR-03 |
| DW | 05,23 |
| D-AC | 05,07,09 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u03"></a>

### U03 · Đây là nhập lại, cạnh tranh hay Scope Unit?

| Trường | Nội dung |
| --- | --- |
| Vai trò | CV |
| Fixture và điều kiện vào | SC-02b/v1, SC-03a/v1, SC-03b/v1, W/Q1 và W/O1 |
| Bước đọc trên wireframe | Đi từ 06F/T vào V07 và V10 như năm nhánh dưới đây. V08 chỉ khi thuộc population, không đi trực tiếp từ 08D sang V07. |
| Expected | Phân biệt competition, repeated occurrence, changed duplicate và Scope Unit |
| Điều kiện PASS | Thực hiện đúng năm scenario, đúng population, membership, assessment, locator và evidence trong cùng K/s |
| Điều kiện FAIL | Ép Unit qua V08 sai population, giữ filter Q khi mở O1, mất occurrence, chọn đại diện tùy ý, tạo Candidate/Reason giả hoặc hiển thị sai snapshot |
| Nguồn · Class | PACK257–258,270–271,277,296,338,342–343 · A/B |
| Journey | JR-05, JR-06 |
| DW | 06,24 |
| D-AC | 07,08,11 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

#### U03-A — SC-02b/v1 · Competition

**Entry:** V06 Results. V08 Review được phép khi Unit thuộc population hợp lệ.

**Action**

```text
06T hoặc 08T/D theo điều kiện
→ V07 membership và assessment
→ V10 Original/Candidate/usage
```

**Expected**

- Một nhóm 1I:2P.
- Outcome U, primary M_MULTI.
- Không tự chọn representative.
- Quantity cấp cặp giữ NA khi ngoài miền đánh giá.
- Mỗi Candidate chỉ thuộc một Unit trong snapshot.

**Evidence:** PACK L338.

#### U03-B — SC-03a/v1 · Repeated occurrence resolved

**Entry:** V06 Results.

**Action**

```text
06T → 07I/P/O/T → 10P/O/A/U
```

**Expected**

- Hai occurrence I.
- Một Candidate I và một Candidate P.
- Một cặp S.
- Truy được cả hai locator.
- Không yêu cầu Unit xuất hiện trong Exception List.

**Evidence:** PACK L342.

#### U03-C — SC-03b/v1 · Changed duplicate

**Entry:** V06 Results hoặc V08 Review theo population hợp lệ.

**Action**

```text
V07 membership và assessment
→ V09 Reason khi applicable
→ V10 identity, evidence và raw
```

**Expected**

- Một nhóm 1:2, outcome U.
- Primary M_MULTI.
- Additional DUP_CHANGED.
- Bảo toàn các occurrence và cả hai giá trị khác nhau.
- Không tự chọn representative hoặc công bố tổng đại diện thiếu căn cứ.

**Evidence:** PACK L343.

#### U03-D — W/Q1 · Scope chưa xác định

**Entry:** V06 Results hoặc V08 vì Q1 thuộc Review Population của W.

**Action**

```text
06T hoặc 08T/D theo điều kiện
→ 07O
→ 07T → 10P/A/L/U theo evidence thực có
```

**Expected**

- Scope Q.
- Candidate set rỗng.
- Outcome INCONCLUSIVE.
- Truy đúng I/10 và EV-070.
- A_VALUE theo căn cứ hiện hữu.
- Không tạo Candidate giả hoặc cặp giả.

**Evidence:** PACK L257, L270, L277, L296.

#### U03-E — W/O1 · Out of scope

**Entry:** V06 Results.

**Action**

```text
06F/T → 07O → 07T → 10P/A/L/U
```

Chỉ mở các region có evidence thực sự tồn tại.

**Expected**

- Scope O.
- Candidate set rỗng.
- Outcome OUT_OF_SCOPE.
- Truy đúng P/10 và EV-071.
- Trình riêng tổng lô **300000 VND**.
- Không tạo Reason giả.
- Không yêu cầu O1 xuất hiện trong Review Population.

**Evidence:** PACK L258, L271, L277, L296.

#### Chuyển từ Q1 sang O1

| Bước | Hành vi bắt buộc |
|---|---|
| 1 | Trở về V06 và giữ đúng K/s |
| 2 | Resolve lại 06F, bỏ điều kiện chỉ chọn scope Q |
| 3 | Xác định O1 trong Results bằng identity hợp lệ |
| 4 | Mở lại V07 cho O1, không giữ detail Q1 |
| 5 | Truy P/10 và EV-071 trong cùng snapshot |
| 6 | Từ chối hiển thị nếu context hoặc identity không hợp lệ |

<a id="u04"></a>

### U04 · Phí, điều chỉnh và J0 được chứng minh thế nào?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV/CV |
| Fixture và điều kiện vào | W/F1,F2, SC-08a/d, U1 |
| Bước đọc trên wireframe | 07M → 07T → 10U → 12F/T/C. Chỉ xem 09E/M khi có Reason hoặc evidence được liên kết. |
| Expected | Item khác claim, J0 khác J thiếu, classification khác outcome |
| Điều kiện PASS | W Fee=2000 phần đủ, SC08a một khoản 5000, SC08d J mở |
| Điều kiện FAIL | Nhân Fee theo claim, mặc định J=0 hoặc cộng hai claim mâu thuẫn |
| Nguồn · Class | PACK47–48,198,201,324,351,354 · A/B |
| Journey | JR-01, JR-07 |
| DW | 07,08 |
| D-AC | 07,10,11 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u05"></a>

### U05 · Tại sao còn X khi claim tranh chấp?

| Trường | Nội dung |
| --- | --- |
| Vai trò | CV |
| Fixture và điều kiện vào | SC-08c, SC-12a–f |
| Bước đọc trên wireframe | 08P/T→09O/R/E→07S→10U |
| Expected | X do Timing độc lập, E_CONFLICT primary, T_OUT additional |
| Điều kiện PASS | Chỉ đúng basis và status tại T |
| Điều kiện FAIL | Conflict che X, primary thay basis hoặc dùng mapping sai |
| Nguồn · Class | PACK200,212–217,353,365–370 · A/B |
| Journey | JR-05, JR-06 |
| DW | 08,09 |
| D-AC | 07,08 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u06"></a>

### U06 · Khi nào hai mốc được so?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV/CV |
| Fixture và điều kiện vào | SC-10a–d,11a–e và phần lẻ Class C |
| Bước đọc trên wireframe | 07S→07T→10P/U→11T |
| Expected | ±172800 trong, ±172801 ngoài, thiếu căn cứ giữ mở |
| Điều kiện PASS | Giải thích được zone, event, precision và hai biên |
| Điều kiện FAIL | Làm tròn trước, tự gán timezone hoặc coi thiếu là ngoài |
| Nguồn · Class | PACK356–364, C919–931 · A/B/C |
| Journey | JR-01 |
| DW | 10 |
| D-AC | 07,09,10 |
| Giới hạn | Phần lẻ conceptual. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u07"></a>

### U07 · Có bao nhiêu Unit, Reason và site?

| Trường | Nội dung |
| --- | --- |
| Vai trò | CV |
| Fixture và điều kiện vào | W/X1, SC-13,14a |
| Bước đọc trên wireframe | 11R→08P/T→09R/T→10U |
| Expected | X1 có ba code, SC13 A_VALUE=0/1/2, alias một site |
| Điều kiện PASS | Truy đúng code, Unit, site và citation |
| Điều kiện FAIL | Nhân Unit, Reason hoặc site theo số citation |
| Nguồn · Class | PACK281–292,371–372,394 · A/B |
| Journey | JR-06, JR-07 |
| DW | 11 |
| D-AC | 08,10,11 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u08"></a>

### U08 · Raw hold, nguồn thiếu và header-only khác nhau thế nào?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV/CV |
| Fixture và điều kiện vào | SC-19a,15b,01a/v1 |
| Bước đọc trên wireframe | 04C/T/D → 08R → 10L/P nếu có raw, kiểm 11W theo trạng thái. Khi thiếu nguồn, đọc slot và giới hạn, không tạo raw thay thế. |
| Expected | SC19a receipt 2/2, assignment 1/2, UP duy nhất |
| Điều kiện PASS | Phân biệt hold, owner, missing P và header-only, biết S02 partial |
| Điều kiện FAIL | Tạo raw/Unit giả, bỏ giới hạn S02 hoặc công bố toàn kỳ |
| Nguồn · Class | PACK335,375,403–407, VR117 · A/B |
| Journey | JR-02, JR-06 |
| DW | 12,13 |
| D-AC | 06,08,12,15 |
| Giới hạn | Conditional, SC-01a PARTIAL. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u09"></a>

### U09 · Khi nào KPI bằng 0 hoặc chưa xác định?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV |
| Fixture và điều kiện vào | SC-15a/b,17a/b,05/v1 |
| Bước đọc trên wireframe | 11C/W/B/S→12M/W |
| Expected | 0/1 khác 0/0, missing khác withheld |
| Điều kiện PASS | Giữ 33,33% ×3, tổng 99,99%, midpoint 1/32 |
| Điều kiện FAIL | Ép zero, điều chỉnh rounded total hoặc tự chọn midpoint |
| Nguồn · Class | PACK346,374–375,379–380,395 · A/B |
| Journey | JR-04 |
| DW | 13,14,18 |
| D-AC | 10,12 |
| Giới hạn | OQ09 giữ mở. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u10"></a>

### U10 · Ai nằm trong tử và mẫu các KPI chính?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV |
| Fixture và điều kiện vào | W/KPI01–06 |
| Bước đọc trên wireframe | 11P/B/S→11R→12M/A→06T→10U |
| Expected | Ω=10, I/Q/O=8/1/1, B=6/8, X=1/8, Uᵢ=1/8 |
| Điều kiện PASS | Truy đủ member và mẫu đúng |
| Điều kiện FAIL | Sai mẫu hoặc loại Unit chưa kết luận khỏi I |
| Nguồn · Class | PACK311–321, C1161–1166 · A/B |
| Journey | JR-04 |
| DW | 15,21 |
| D-AC | 09,10,11 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u11"></a>

### U11 · Tổng Reason hoặc tiền có bị nhân trùng?

| Trường | Nội dung |
| --- | --- |
| Vai trò | CV |
| Fixture và điều kiện vào | W, SC-13,03a/b |
| Bước đọc trên wireframe | 11R/T → 08P/09R cho member KPI-07 thuộc population rà có đường hợp lệ. KPI-08 qua 11T/R → 12A → 10O/P/U. |
| Expected | P/A/V theo population, observed/verified và alias khác nhau |
| Điều kiện PASS | W 1/3/3 và 3/5/5, một representative hợp lệ |
| Điều kiện FAIL | Cộng trùng RAW/ORIGINAL hoặc chọn bản tranh chấp |
| Nguồn · Class | PACK281–292,322,342–343,371 · A/B/C |
| Journey | JR-08 |
| DW | 11,15,16 |
| D-AC | 08,10,11 |
| Giới hạn | Alias conceptual bổ sung. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u12"></a>

### U12 · Tổng tiền và Timing được chứng minh đến đâu?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV |
| Fixture và điều kiện vào | W, SC-06/v1 |
| Bước đọc trên wireframe | 11T/R→12M/F/T/C/W→07S/M |
| Expected | Signed/absolute, Fee/J/r, H và coverage riêng |
| Điều kiện PASS | SC06 0/2, W tiền 2/3, Timing H=8 và 172801 giây |
| Điều kiện FAIL | Sai grain, mất dấu, thay thiếu bằng zero |
| Nguồn · Class | PACK323–327,347 · A/B |
| Journey | JR-04 |
| DW | 07,10,15,23 |
| D-AC | 07,10,12 |
| Giới hạn | Design ready. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u13"></a>

### U13 · Khi nào được hợp scope và đọc lại bản cũ?

| Trường | Nội dung |
| --- | --- |
| Vai trò | CV |
| Fixture và điều kiện vào | SC-16a/b/c,17a/b,05 v1/v2 |
| Bước đọc trên wireframe | WF11A–C→13T/D/A→WF13A→WF14A |
| Expected | Chỉ hợp khi đủ proof, history immutable |
| Điều kiện PASS | 16a=1/3,16b/c giữ riêng, SC05 0/1→1/1→0/1 |
| Điều kiện FAIL | Cộng chéo version hoặc ghi đè lịch sử |
| Nguồn · Class | PACK346,376–380, C2188–2189 · A/B |
| Journey | JR-08 |
| DW | 17–19 |
| D-AC | 10,12,13 |
| Giới hạn | Conditional, OQ07/09. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u14"></a>

### U14 · Có truy đúng raw và chứng từ đã sử dụng không?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV/CV |
| Fixture và điều kiện vào | S1, EV-013, hai projection và selector |
| Bước đọc trên wireframe | 11R → 12A → 07T → 10K/P/U/B cho S1. Chỉ dùng 09T nếu có context hợp lệ. |
| Expected | Ghim đúng projection, item, selector và purpose |
| Điều kiện PASS | Truy đủ hai chiều và quay lại đúng K/s |
| Điều kiện FAIL | Sai item, usage, projection, version hoặc mất context |
| Nguồn · Class | PACK39–40, B1526–1533,1575 · A/B/C |
| Journey | JR-03, JR-07 |
| DW | 20,21 |
| D-AC | 09,11,13 |
| Giới hạn | Projection conceptual. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

<a id="u15"></a>

### U15 · Refresh và export có vượt quyền không?

| Trường | Nội dung |
| --- | --- |
| Vai trò | NV/CV |
| Fixture và điều kiện vào | W, draft, restricted measure, SC-15b, selection |
| Bước đọc trên wireframe | 05R/S→13D/A→14K/C/W/S/D/A |
| Expected | Lookup không tạo intent, export tuân EX-B |
| Điều kiện PASS | Đúng K/s, selection, permission và restriction |
| Điều kiện FAIL | Xuất draft, công bố sai, mất withheld hoặc tạo intent mới |
| Nguồn · Class | A181, C1430–1437,1590–1593 · A/B/C |
| Journey | Xuyên suốt JF-04/09/10, không có JR riêng trong Matrix A |
| DW | 03,04,13,19,22 |
| D-AC | 12,13,14 |
| Giới hạn | Export runtime deferred. Chỉ đọc thiết kế. |
| Ngày và người thực hiện, vai trò |  |
| Version và SHA-256 đã xem |  |
| Wireframe và locator đã xem |  |
| Phần đã kiểm |  |
| Phần chưa kiểm |  |
| PO Result |  |
| PO Comment |  |
| Yêu cầu làm lại |  |

### Chỉ mục ngược từ phiếu

| Phiếu | Role | JR | DW | D-AC |
| --- | --- | --- | --- | --- |
| U01 | NV | 03 | 01–04 | 02,06,13 |
| U02 | NV | 01,03 | 05,23 | 05,07,09 |
| U03 | CV | 05,06 | 06,24 | 07,08,11 |
| U04 | NV/CV | 01,07 | 07,08 | 07,10,11 |
| U05 | CV | 05,06 | 08,09 | 07,08 |
| U06 | NV/CV | 01 | 10 | 07,09,10 |
| U07 | CV | 06,07 | 11 | 08,10,11 |
| U08 | NV/CV | 02,06 | 12,13 | 06,08,12,15 |
| U09 | NV | 04 | 13,14,18 | 10,12 |
| U10 | NV | 04 | 15,21 | 09,10,11 |
| U11 | CV | 08 | 11,15,16 | 08,10,11 |
| U12 | NV | 04 | 07,10,15,23 | 07,10,12 |
| U13 | CV | 08 | 17–19 | 10,12,13 |
| U14 | NV/CV | 03,07 | 20,21 | 09,11,13 |
| U15 | NV/CV | Xuyên suốt | 03,04,13,19,22 | 12,13,14 |

15 phiếu, 38 liên kết đến 24 DW. U03-A–E thuộc cùng một phiếu. U13 chỉ dành cho CV dù DW17 và DW19 có cả hai góc nhìn. Chiều DW → UAT ở §27, JR → UAT ở §28.

<a id="s30"></a>

## 30. Handoff and Deferred Decisions

### Bàn giao theo Final PLAN §24

| Receiver | Bằng chứng và nghĩa vụ được bàn giao |
|---|---|
| TASK-004E | State/action matrix, DQ visibility, adverse cases, rerun, export, accessibility, precision và runtime GAP |
| TASK-004F | Role × output coverage, KPI matrix, wireframe locator, D-AC evidence, PO decision, digest và limitations |
| Phase 5 | Design specification, component responsibility, view contracts, interaction và implementation constraints |
| Phase 6 | Expected behavior, negative cases, cross-component paths và test obligations |
| Phase 7 | Design UAT evidence, nghiệp vụ cần kiểm lại trên phần mềm thực tế |
| Phase 8 | Reporting scope, documentation dependencies và các hạn chế còn hiệu lực |

Nội dung bàn giao chỉ xác định đầu vào và nghĩa vụ liên quan đến D. Không lập PLAN cho các task hoặc phase nhận bàn giao.

### Nghĩa vụ cần bảo toàn

| ID | Receiver | Vị trí và phạm vi |
| --- | --- | --- |
| D3-H01 | E/F | §08–11 · IA-C, 7 page, 14 view, 11 area, 10 JF |
| D3-H02 | E/F | §03–05 · DD1-C01–16, xem bảng quyết định bên dưới |
| D3-H03 | E/F | §23–24 · 78 khóa và 66 FLD |
| D3-H04 | E/F | §23 · S1–S9, 39 mapping, 33 field |
| D3-H05 | E/F | §18 · grain, coverage và permission |
| D3-H06 | E/F | §18 · K08-01–12 và K10-01–10 |
| D3-H07 | E/F | §19 · 299 guard |
| D3-H08 | E/F | §07,27 · JR03 tách intake, JR05 qua V06, V08 có điều kiện. DW06/24, NV/CV ở DW17/19 |
| D3-H09 | E/F | §16 · AP01–04, cardinality độc lập |
| D3-H10 | E/F | §16 · AP08, I06 và I13 |
| D3-H11 | E/F | §13–16 · ledger, raw hold và Scope Unit |
| D3-H12 | E/F | §17,21–22 · WF11A–C,12A–C,13A,14A, đúng hậu tố vùng |
| D3-H13 | E/F | §12,16 · literal có biên |
| D3-H14 | E/F | §27 · CASE 8 và 18, N01–30, NC01–07 riêng |
| D3-H15 | E/F | §28–29 · 16 AC, 15 phiếu, U03-A–E, V09 có điều kiện ở U04/11/14 |
| D3-H16 | E/F | §26 · 4 REV, 13 OQ, hạn chế lịch sử |
| D3-H17 | TASK-004E | §13,19–22,25 · kiểm runtime tab, receipt-only, context stale, accessibility, retry và export |
| D3-H18 | TASK-004F | §28 · Matrix A với JR05 đã sửa, Matrix B, U03 nối DW06/24 |

### Quyết định UI/UX đã duyệt

| Decision | Quyết định PO đã duyệt | Điểm kiểm kế thừa |
|---|---|---|
| DD1-C01 | IA-C Hybrid | JR01–08 |
| DD1-C02 | Shared header | K/s, DW19–22 |
| DD1-C03 | Intake bốn bước | DW01–04 |
| DD1-C04 | Results list và detail | DW05–10 |
| DD1-C05 | Unit → Reason → Site → Citation | DW11,21 |
| DD1-C06 | So sánh các claim | DW07–08 |
| DD1-C07 | Trace riêng, liên kết trực tiếp | DW20–21 |
| DD1-C08 | REP-B kết hợp REP-C | DW14–18 |
| DD1-C09 | Ba KPI card, bảng và biểu đồ bổ sung | KPI03/05/06 |
| DD1-C10 | Icon, chữ, lý do và phân số | ST07–11,17–20 |
| DD1-C11 | Giữ trạng thái danh sách | DW21–22 |
| DD1-C12 | Recovery theo request | DW03–04 |
| DD1-C13 | Preview lịch sử | DW17,19 |
| DD1-C14 | EX-B | DW22 |
| DD1-C15 | VIS-B | V-D18 |
| DD1-C16 | Annotated wireframes | V-D03–05,18–19 |

### Mandatory carry-forward

| Carry-forward | Trạng thái |
|---|---|
| CF-004D-01 | SC-19a, receipt 2/2, assignment 1/2, UP duy nhất, B=0/1 phần đã rà |
| CF-004D-02 | SC-08c, IT-027 conflict, J0 độc lập, X do Timing |
| CF-004D-03 | 0/1,0/0,missing,withheld,midpoint và history |
| CF-004C-01 | Population, exact fractions, overlap |
| CF-004C-02 | P/A/V, alias, primary và additional |
| CF-004C-03 | Assessment và outcome basis |

Hai điều kiện chặn closure bắt buộc tiếp tục được giữ:

1. Trình observed/partial thành toàn kỳ đã xác nhận.
2. Chuyển display tier thành priority, deadline hoặc SLA chưa được phê duyệt.

Mọi thay đổi về Business Rules, giải quyết OQ, quyền công bố, mở rộng MVP hoặc ngoại lệ lịch sử đều cần quyết định riêng của Human PO. Chờ ChatGPT Independent Final Deliverable Review trước gate tiếp theo. Chưa triển khai TASK-004E/F, chưa HUMAN UAT và chưa đóng TASK-004D.
