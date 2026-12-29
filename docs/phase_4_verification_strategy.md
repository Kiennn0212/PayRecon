# PayRecon · Chiến lược kiểm chứng và yêu cầu phi chức năng

<a id="e01"></a>

## 01. Document Control

**TASK-004E · E.4 v1.0 · 26/12/2026 · Chờ ChatGPT Independent Final Deliverable Review**

Human PO cấp quyền hoàn thiện tài liệu và kiểm chứng tĩnh. Codex chịu trách nhiệm biên soạn và AI Verification. ChatGPT rà soát độc lập theo đúng phiên bản và digest được báo ngoài tài liệu. Chỉ Human PO xác nhận nghiệm thu. Bản này không cập nhật governance.

<a id="revision"></a>

| Mốc | Căn cứ PO | Phần có hiệu lực |
| --- | --- | --- |
| Final PLAN | L §§25.4–32,34–35 và U §6 | 32 mục, thay riêng EU08 theo U L255 |
| E.1 | 24/24 đã chấp nhận, T TR01–15 | Liên kết hai chiều, phân biệt handoff và cặp nguồn |
| E.2 | 28/28 với giới hạn, Z TR2-01–08 | Coverage, workload, accessibility và quyết định ED |
| E.3 | R0 cùng R1 và R2, PO chấp nhận final review có giới hạn | E3-EC-01–03, S34/S37, ST08–11.P. REV-004E-E3-01/02 SATISFIED ở mức tài liệu và thiết kế. E3-L03 giới hạn trong phạm vi định vị và phân loại thiếu hụt |
| E.4 v1.0 | Quyền E.4 ONLY | Hợp nhất lần đầu. Chưa thực thi kiểm thử phần mềm, HUMAN UAT, nghiệm thu hoặc đóng task |

**Cách tra** · Đọc [nguồn](#e04) và [quy tắc đếm](#e06) trước khi dùng [ma trận UAT](#e09). Từ mã S chuyển đến [chỉ mục expected](#e10), rồi đối [custody](#e11). Khi rà một tiêu chí, đi từ [AC](#e30) về bảng kỹ thuật và [walkthrough](#e28).

<a id="contents"></a>

| Mục | Nội dung | Điểm tra |
| --- | --- | --- |
| 01 | [Document Control](#e01) | Version, status, authority, revision history |
| 02 | [Purpose and Scope](#e02) | Mục tiêu, boundaries, exclusions |
| 03 | [Governance Baseline](#e03) | CHG, decisions, closure A–D |
| 04 | [Source Inventory and Authority](#e04) | Source register, locator, precedence |
| 05 | [Verification Principles](#e05) | Evidence class, trạng thái và limitations |
| 06 | [Verification Coverage Model](#e06) | 15 levels, obligation schema |
| 07 | [Architecture and Component Coverage](#e07) | C1–C6, J01–16, contracts |
| 08 | [Requirements and Data Traceability](#e08) | REQ, BR, BDR, FLD/FM, graph |
| 09 | [Historical Business UAT Coverage](#e09) | 206 ID matrix và family summary |
| 10 | [Expected Scope Register](#e10) | 59 snapshot, assertion-level index |
| 11 | [Oracle Custody and Independence](#e11) | Separation, manifest, receipt, lock, comparison |
| 12 | [Source and Raw Verification](#e12) | CSV, receipt, projection, interval |
| 13 | [Data Quality Verification](#e13) | 16 subcheck, 32 nhánh, historical cases |
| 14 | [Model Integrity Verification](#e14) | 45 bảng, 355 cột, constraints, AP |
| 15 | [Identity and Reconciliation](#e15) | Original, Candidate, Unit, matching |
| 16 | [Financial Integrity and Timing](#e16) | Exact money, Fee/J, time and boundaries |
| 17 | [Decision and Exception Verification](#e17) | Status, DT, six dimensions, Reason |
| 18 | [Pipeline and Integration Verification](#e18) | Processing, dependency, interfaces |
| 19 | [KPI and Reporting Verification](#e19) | 13 KPI, K08/K10, publication |
| 20 | [UI/UX and Export Verification](#e20) | Routes, views, guards, EX-B |
| 21 | [Non-functional Requirements Register](#e21) | NFR domains, metric, authority |
| 22 | [Performance and Capacity](#e22) | Workload, measurement, growth |
| 23 | [Transaction, Concurrency and Recovery](#e23) | TX, ID, IR, RC, failure matrix |
| 24 | [Backup, Restore and Historical Preservation](#e24) | Restore, consistency, history |
| 25 | [Data Protection and Reproducibility](#e25) | Local scope, log, dependency, CLI/UI |
| 26 | [Regression and Evidence Management](#e26) | Impact graph, invalidation, version |
| 27 | [Historical Findings, OQ and Carry-forward](#e27) | REV, OQ, G/H, D3-H, CF |
| 28 | [Design Walkthrough Verification](#e28) | EW01–24 và negative evidence |
| 29 | [AI Verification and Reviewer Evidence Index](#e29) | V-E, nguồn độc lập, locator |
| 30 | [Task AC and Phase Contribution](#e30) | E-AC, AC-to-evidence, Phase AC |
| 31 | [HUMAN UAT Preparation](#e31) | EU01–12, kết quả PO để trống |
| 32 | [Handoff and Limitations](#e32) | Receivers, missing evidence, deferred work |

<a id="e02"></a>

## 02. Purpose and Scope

Mục tiêu là xác định cho từng nghĩa vụ điều gì có thể kiểm, bằng chứng nào đủ để kết luận và ai quyết định bước tiếp theo. Demo MVP chạy cục bộ với Python, SQLite và Streamlit. CLI dùng chung engine. Đầu vào gồm giao dịch nội bộ I và quyết toán nhà cung cấp P dạng CSV theo SS. Hai vai trò nghiệp vụ là nhân viên đối soát (NV) và chuyên viên rà soát ngoại lệ (CV) theo D L249,277. Theo dõi kết quả chi tiết, ngoại lệ, tổng hợp và dấu vết kiểm tra đến từng nguồn.

Phạm vi thiết kế đi từ byte và khai báo tới quyết định, KPI, giao diện, xuất báo cáo và khả năng phục hồi. Dữ liệu synthetic, VND chính xác và ngữ cảnh Việt Nam. Không suy thêm định dạng thực, quyền truy cập production, cam kết SLA, công nghệ hoặc chính sách nghiệp vụ. Mọi thử lỗi, phép đo, chạy độc lập, tiếp nhận fixture, cài đặt và nghiệm thu nêu sau đây là nghĩa vụ tương lai cần quyền riêng.

<a id="ed"></a>

| Quyết định | Cách áp dụng | Giới hạn |
| --- | --- | --- |
| ED-01 B | Bảng chính cùng các bảng tham chiếu trong một tệp | Dùng khóa thay vì nhân số ca qua phép nối |
| ED-02 B | Mỗi snapshot có chỉ mục assertion theo đối tượng và thuộc tính | Chỉ áp dụng expected đúng nguồn, giữ GAP ngoài phạm vi |
| ED-03 B | Ứng viên tự động hóa kết hợp rà ngữ nghĩa bởi con người | Chưa chọn công cụ hoặc cấp quyền chạy |
| ED-04 PF-C | Thu nhu cầu người dùng và đo baseline để hiệu chỉnh | Chưa phê duyệt môi trường thực, target hay SLA mới |
| ED-05 A | Clean executor trong môi trường cô lập | PO/custodian xác nhận độc lập và cấp quyền theo từng bước |

<a id="e03"></a>

## 03. Governance Baseline

CHG-036 · Phase 4 IN_PROGRESS. TASK-004A–D DONE lần lượt tại CHG-033–036. TASK-004E và TASK-004F vẫn NOT_STARTED trong hồ sơ. Cả bảy P4-AC PENDING. Quyền E.4 không thay đổi trạng thái đó. Đối PS L3–15, CK đến L689, CL L9–44, DL L14–23 và L109–122.

DEC-001–010 APPROVED. Giữ DEC-008 R1, DEC-009 S2, R-A/M2/T1 và hợp đồng A–D. R1 trong cột quyết định chỉ phương án của DEC-008. Ký hiệu R1 đi với locator bằng chứng chỉ bản bổ sung E.3.

<a id="decisions"></a>

| Decision | Nội dung bảo toàn |
| --- | --- |
| DEC-001 | Demo MVP theo KH8 |
| DEC-002 | Ghép 1:1 có kiểm soát, reference nguyên văn và đủ chứng cứ |
| DEC-003 | Exact Amount Matching, tolerance 0 VND |
| DEC-004 | Fee và adjustment có chứng từ, đúng mô hình thu |
| DEC-005 | Timing đối xứng 48 giờ liên tục |
| DEC-006 | Bảo toàn mọi occurrence, phân loại duplicate theo chứng cứ |
| DEC-007 | KPI, Summary, population, kỳ C và version tại T |
| DEC-008 | R1 |
| DEC-009 | S2 |
| DEC-010 | Một outcome có basis, giữ Reason theo Decision Table |

Phase 3 DONE WITH APPROVED EXCEPTIONS. TASK-003E DONE WITH APPROVED EXCEPTION. Đọc [hồ sơ ngoại lệ](#e27) trước khi sử dụng bằng chứng lịch sử. Ref cục bộ main, HEAD và origin/main cùng mốc 868a0443b3ae15a3775588964853f075aa949a5a. Các tệp A–D và governance được định danh theo byte working tree, không suy từ commit hoặc trạng thái máy chủ.

<a id="e04"></a>

## 04. Source Inventory and Authority

Ưu tiên quyết định PO hiện hành về quyền và phạm vi, sau đó quyết định nghiệp vụ cùng hồ sơ phê duyệt đúng phiên bản. Dùng đặc tả theo miền và A–D để kiểm invariant. W chỉ có thẩm quyền với expected được chỉ định. Khi nguồn bất đồng, cô lập nhánh, giữ hai locator và chuyển PO/BA. Không sửa ngược nguồn hoặc lấy mô tả lịch sử thay quyết định mới.

Dòng tính từ 1, gồm dòng trống. PM, DOC và DATA lần lượt là project-management, docs và data/sample/phase_3. R = RTM, W = PACK, VA = VAL của Phase 2, KP = KPI Dictionary. L trước số dòng là locator của nguồn đi kèm. Chữ cái A–D trong tên tài liệu khác với lớp bằng chứng ở §05.

<a id="sources"></a>

| SRC | Nguồn | Phiên bản hoặc locator | Thẩm quyền và phạm vi | SHA-256 |
| --- | --- | --- | --- | --- |
| SRC-01 | [AG · AGENTS.md](../AGENTS.md) | L1–80 | Quy trình, thẩm quyền, Git, financial integrity · GOV | ad2bb11a3e415e0fee394636f5dd319cfbaa2eaf64f442d594253f17c42cc6ca |
| SRC-02 | [RR · README.md](../README.md) | L1–33 | Bối cảnh repository · REF | a46c114c8fad786a3d07a9092f7845614f21fd0944f0d4c36926831f5d4d0c14 |
| SRC-03 | [PS · phase_status.md](../project-management/phase_status.md) | CHG-036 L3–15 | Trạng thái dự án CHG-036 · GOV | e92e4f03859379518f53fc40792b698b841090e51aa26145ac801c8cf62d38d8 |
| SRC-04 | [CK · phase_checklist.md](../project-management/phase_checklist.md) | L303–364,407–689 | Closure, AC, handoff, exceptions · GOV/HIST | 56f4356b9648d46c766a294819bd710971a17d0002fef536c6ccb7313a65d9d0 |
| SRC-05 | [CL · change_log.md](../project-management/change_log.md) | L9–44 | CHG-001–036 · GOV | eef213a446116ad8eae8652b25cb2cd4108ced6a6ffecccb9f6d51388784d202 |
| SRC-06 | [DL · decision_log.md](../project-management/decision_log.md) | L14–23,109–122 | DEC-001–010 · GOV/A | 09f0259045ae24f6f0576e55e2a6314ca4622430680bc92373fc6273aa2f3610 |
| SRC-07 | [BA · phase_1_business_analysis.md](phase_1_business_analysis.md) | CHG-008 L11–121 | KH8, As-Is, phân tích lựa chọn · A/REF | 9f1fa1cfd4cbfd4560e10bb13c035e315d947ee2d73c041022e84e421d4e628b |
| SRC-08 | [MVP · phase_1_mvp_scope.md](phase_1_mvp_scope.md) | CHG-008 §§4–16 | Scope, vai trò, đầu ra, ràng buộc · A | 9cce4fe61a222beab5b165fb21ed800b517fb8d1f3e6eee2084787f97555fa4c |
| SRC-09 | [BR · phase_2_business_rules.md](phase_2_business_rules.md) | CHG-011–022 | 26 BR đã duyệt · A | 42baf6a00263655b1db6a33cb6bb5afad5f32c0ed445519abab4ef813106df3a |
| SRC-10 | [BD · phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) | CHG-022 L11–61 | 18 BDR, T/G · A | 372d58f425716c3b83dcc08953f282036828829b0d891bf9af4bb3cc1e9d50a9 |
| SRC-11 | [BU · phase_2_business_uat.md](phase_2_business_uat.md) | CHG-011–022 | UAT A–F và hiệu chỉnh · A/HIST | f9e2e998b3808c255d5e0278ead0e78f12f5271a08317e08aca9c9ae53a1425f |
| SRC-12 | [DT · phase_2_decision_table.md](phase_2_decision_table.md) | CHG-018/019 L11–142 | MAP-D, status, outcome, Reason, DT · A | a4c578517183f559fcd080d79a8b390e543bf88945ba492fbb89811b3e8301ea |
| SRC-13 | [KP · phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) | CHG-020/021 | 13 KPI và Calculation Specification · A | 0726fa1a9ee4f6ae025e83081a94ba833233654f119651d34beb842eb318c3fb |
| SRC-14 | [VA · phase_2_validation_report.md](phase_2_validation_report.md) | CHG-022 L34–55 | REQ, linkage, historical validation · A/HIST | 7875f2fd2de0fb3ae9962aaa2f6fecee1da1acc0c8cb9b8fc2aca6f3a09938d4 |
| SRC-15 | [SS · phase_3_source_specification.md](phase_3_source_specification.md) | CHG-024 L59–72 | Hai nguồn, logical grain, contract · A | 5f2065274a47d2ff58fb347da678e9aace4b38b267033fd75307382d745fc94f |
| SRC-16 | [DD · phase_3_data_dictionary.md](phase_3_data_dictionary.md) | CHG-025 L31–231 | FLD, grain và output membership · A | 3f35ac184423c10a22b839c48c5b98ecbccbd256a0b69a8d729299222a3e48ca |
| SRC-17 | [FM · phase_3_field_mapping.md](phase_3_field_mapping.md) | CHG-025 L125–280 | FM, dependency, ordinal · A/C | 81b6d6c9694f1769c5f7268b9456ed38d043d2f70262388177d9ff6f0d01d82a |
| SRC-18 | [DQ · phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) | CHG-026 L27–300 | DQ, subcheck, V cases · A/C/HIST | a21da25816680959534b604297b2e2b80da9b7deb106725ecb0a1b4d0954cc52 |
| SRC-19 | [W · phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) | CHG-027 L11–420 | Frozen input và expected · B | 0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270 |
| SRC-20 | [I · internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | DS-01/v1 L1–10 | Raw I, DS-01/v1 · Frozen input | 833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92 |
| SRC-21 | [P · provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | DS-01/v1 L1–10 | Raw P, DS-01/v1 · Frozen input | 283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e |
| SRC-22 | [R · phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) | CHG-028 L19–679 | RTM, UAT, snapshot và historical scope · A/HIST | 39ca95d21c812fa9e9b81e30ce02ea8c9881659566bcc2b0fb6f147d27deadf8 |
| SRC-23 | [VR · phase_3_validation_report.md](phase_3_validation_report.md) | CHG-028 L26–162 | Freeze digest, actual history, findings · HIST | fd68f14ba14b9878d80a95028e587597f101f762fed7310fc607a29bdffca713 |
| SRC-24 | [HU · phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) | CHG-029/030 L118–181 | Handoff, exceptions, OQ · GOV/HIST | c6a370c78e601e6c2aed75c2f239a401863b0df20980232bf312e8567e10d2a8 |
| SRC-25 | [A · phase_4_solution_architecture.md](phase_4_solution_architecture.md) | A.3 v1.0, CHG-033 | Architecture, component, interface, custody · A/C | 471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565 |
| SRC-26 | [B · phase_4_data_model_design.md](phase_4_data_model_design.md) | B.4 v1.0, CHG-034 | Model, constraints, TX, lineage · A/C | 984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38 |
| SRC-27 | [C · phase_4_pipeline_and_reconciliation_design.md](phase_4_pipeline_and_reconciliation_design.md) | C.4 v1.0, CHG-035 | Pipeline, assessment, KPI, recovery, G/H · A/B/C/HIST theo nội dung | b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445 |
| SRC-28 | [D · phase_4_ui_and_reporting_design.md](phase_4_ui_and_reporting_design.md) | D.4 v1.0, CHG-036 | UI, reporting, guards, handoff · A/B/C/HIST theo nội dung | 8bd23fc2a133084423f806962a14702aa4d760d9813adf3f39549394cd7ec825 |
| SRC-29 | Quyền E.1 của Human PO | E.1 §§1–28 | GOV · chỉ lịch sử E.1, quyền E.4 theo §01 | Prefix kế thừa 1d7dcd277551 |

Bảng sau nhận diện các mốc thiết kế đã hợp nhất để kiểm toán nguồn gốc. Các bảng nghiệp vụ, khóa và hướng dẫn tra cứu trong tài liệu dùng trực tiếp với các nguồn repository phía trên.

<a id="origins"></a>

| Mã | Mốc | Dòng | SHA-256 |
| --- | --- | --- | --- |
| L | Final PLAN | 3085 | a6ad0eb8c321c31a06690a74d8452b1896e86806880808f69c7dd75ca897ec18 |
| U | EU08 | 540 | 5b66526329bcfa4a7439fd44e81af1674ed2969fe7183a6bfd0848ba0c1f580d |
| E | Phân tích nguồn | 2046 | b4ab8e216e8c5b9841a5342071190c33886846ab4beaafb6aea95a7761a96395 |
| T | TR01–15 | 1093 | 5793c4dec8a755d75699c3b9b6add4be32a5227c366ee36137049bb530564703 |
| Q | Chiến lược | 2965 | f79a3a804299d8e269ce9e0e9dd718ec556b452a58027fd9b44719489845942e |
| Z | TR2-01–08 | 1970 | a714bea97dd4133e11bb32f61dfcaa8793ce1b81b10331178acc2725c892157d |
| R0 | Đối chiếu thiết kế | 3626 | 6ec7b776344cf2ce00b47a3a6d927b05bdf1633e60061127839c3dc77804b481 |
| R1 | Bổ sung chỉ mục | 2724 | cfd586b78a7df6d735d21d7314d37148bf4120092824298e2fb46bd901569310 |
| R2 | Đính chính cuối | 941 | 261a2a7c31eeee64023d1745f81410186ba29f286ac726c25049e0e42d5e4b24 |

### 04.1. Từ nguồn tới nghĩa vụ

Đếm một lần cho mỗi cặp SRC × O bất kể số vai trò. Bảng đảo ở [§06](#obligations) có cùng 114 cặp. SRC-27 hỗ trợ cả O01 qua H01 L2365 và nghĩa vụ lịch sử qua G11 L2069. SRC-28 giữ đúng phạm vi UI và bàn giao. Tách riêng 63 bộ ba handoff × SRC × O tại [§27](#e27), chiếu xuống 23 cặp đã có.

<a id="forward"></a>

| Source | Obligation IDs sau revision | Distinct pairs |
| --- | --- | --- |
| SRC-01 | O01, O13 | 2 |
| SRC-02 | O02 | 1 |
| SRC-03 | O01, O18 | 2 |
| SRC-04 | O01, O02, O15–18 | 6 |
| SRC-05 | O01, O02, O16, O18 | 4 |
| SRC-06 | O01, O06, O07, O10 | 4 |
| SRC-07 | O02 | 1 |
| SRC-08 | O02, O11, O13 | 3 |
| SRC-09 | O03, O06, O07 | 3 |
| SRC-10 | O03 | 1 |
| SRC-11 | O04, O17 | 2 |
| SRC-12 | O06 | 1 |
| SRC-13 | O10 | 1 |
| SRC-14 | O03 | 1 |
| SRC-15 | O03, O07–09 | 4 |
| SRC-16 | O03, O11 | 2 |
| SRC-17 | O03 | 1 |
| SRC-18 | O08 | 1 |
| SRC-19 | O04, O05, O07, O10, O15, O17 | 6 |
| SRC-20 | O02, O05 | 2 |
| SRC-21 | O02, O05 | 2 |
| SRC-22 | O03–05, O08, O16 | 5 |
| SRC-23 | O05, O15, O16 | 3 |
| SRC-24 | O15, O16 | 2 |
| SRC-25 | O02, O09, O12–16, O18 | 8 |
| SRC-26 | O02, O03, O07–10, O12–14, O18 | 10 |
| SRC-27 | O01–18 | 18 |
| SRC-28 | O02, O03, O07–14, O16–18 | 13 |
| SRC-29 | O01, O02, O15, O17, O18 | 5 |

<a id="e05"></a>

## 05. Verification Principles

Kết luận cần chỉ được nguồn, phiên bản, thuộc tính và phạm vi đủ bằng chứng. Một nghĩa vụ có thể cần nhiều lớp. Dùng Class C để đánh giá thiết kế và phản ví dụ. Chỉ dùng Class D khi đã thực thi hợp lệ, có bằng chứng và có quyền. Giữ riêng phê duyệt, kiểm soát nghiệp vụ, so sánh độc lập và nghiệm thu.

<a id="tr0222"></a>

| Class | Authority | Điều kiện sử dụng |
| --- | --- | --- |
| A | Approved rule, requirement, decision hoặc design contract | Xác định nghĩa vụ và invariant |
| B | Frozen expected | Chỉ đối với selector và version có expected được chỉ định |
| C | Paper analysis, counterexample, static reconciliation | Chứng minh khả năng phát hiện sai khác về thiết kế |
| D | Runtime evidence | Chưa tạo trong lượt này |
| GOV | Quyền, quyết định, trạng thái | Xác định gate và thẩm quyền |
| HIST | Hồ sơ lịch sử | Giữ kết quả và limitation nguyên trạng |
| REF | Bối cảnh | Không tự xác lập Business Rule |

<a id="tq284"></a>

| ID | Nguyên tắc | Yêu cầu phương pháp đề xuất |
| --- | --- | --- |
| VP01 | Risk-based | Ưu tiên sai tiền, sai identity, mất raw, công bố vượt quyền và mất lịch sử |
| VP02 | Requirements-based | Mỗi phép kiểm có requirement hoặc approved invariant tương ứng |
| VP03 | Financial integrity | Giữ exact, sign, currency, basis, identity và provenance |
| VP04 | Evidence-based | Kết luận chỉ trong phạm vi bằng chứng |
| VP05 | Positive/negative/boundary | Kiểm cả trường hợp đủ, thiếu, sai và đúng tại biên |
| VP06 | Bidirectional traceability | Đối chiếu từng tuple hai chiều |
| VP07 | Version-aware | Ghim scope, C, T, business version, manifest và snapshot |
| VP08 | Reproducibility | Có thể xác định đầu vào, cấu hình và phiên bản tạo ra kết quả |
| VP09 | Independence | Tách xử lý actual, custody và oracle comparison |
| VP10 | Defect isolation | Định vị sai khác đầu tiên và các kết luận phụ thuộc |
| VP11 | Regression | Chọn phạm vi tái kiểm từ dependency thực tế |
| VP12 | Historical preservation | Giữ nguyên exception, finding, limitation và trạng thái lịch sử |

<a id="tq346"></a>

| Hoạt động | Sản phẩm bằng chứng | Chủ thể kết luận |
| --- | --- | --- |
| Design verification | Contract, trace, counterexample và discrepancy | Executor, Reviewer theo vai trò |
| Paper walkthrough | Diễn giải theo tài liệu và expected được dẫn | Người walkthrough |
| Software testing | Build, input, observations và test results | Executor được cấp quyền |
| Independent business verification | Clean execution, locked actual, authorized comparison | Executor độc lập và Reviewer theo custody |
| HUMAN UAT | Phiếu đánh giá của người dùng trên đúng đối tượng | Human PO và người được giao |
| Task acceptance | Quyết định nghiệm thu task | Human PO |
| Phase acceptance | Quyết định từng Phase AC và closure | Human PO |

<a id="tq2360"></a>

| Phân loại | Nghĩa vụ đại diện | Điều kiện |
| --- | --- | --- |
| Automation candidate | ID presence, set/multiset, ordinal, SHA-256, typed links, count | Có input và comparator xác định |
| Automation candidate | FK, constraints, exact arithmetic, Timing boundary, guard predicate | Có implementation và approved contract |
| Automation + human review | Candidate competition, duplicate evidence, basis, KPI membership | Máy kiểm tính cấu trúc, người kiểm tư cách và semantics |
| Automation + human review | UI route, accessibility, CSV export và restriction | Kết hợp instrumentation với đánh giá sử dụng |
| Human judgment | Explanation clarity, mức phù hợp với người dùng, policy ambiguity | BA/NV/CV/PO |
| Authority-blocked | Fixture bổ sung, expected mới, SLA và OQ chưa quyết | Human PO |
| Evidence-blocked | Independent actual, sealed comparison, runtime proof | Custody và execution authorization |

### 05.1. Cách đọc kết quả

<a id="tq551"></a>

| Trạng thái | Điều kiện | Cách chuyển tiếp |
| --- | --- | --- |
| PASS | Đã thực hiện phép kiểm trong đúng scope, đủ evidence, thỏa expected | Giữ kết quả cùng version và giới hạn |
| FAIL | Có bằng chứng hành vi hoặc kết quả vi phạm expected/invariant | Mở discrepancy, đánh giá impact, chờ sửa và tái kiểm |
| GAP | Thiếu fixture, expected hoặc căn cứ cần thiết để hoàn thiện phép kiểm | Xác định loại thiếu, owner và nguồn cần bổ sung |
| BLOCKED | Có điều kiện ngăn tiếp tục như thiếu quyền, custody hoặc dependency bắt buộc | Chỉ mở lại khi điều kiện đã được giải quyết |
| NOT_RUN | Chưa thực hiện | Chờ gate hoặc lịch kiểm phù hợp |
| NOT_APPLICABLE | Có căn cứ xác nhận ngoài miền kiểm | Ghi lý do và authority |
| PARTIAL | Một phần scope đã được xác minh, phần còn lại chưa đủ | Tách kết quả theo từng phần và giữ phần chưa hoàn tất |
| INSUFFICIENT EVIDENCE | Đã có quan sát nhưng chưa đủ chứng minh kết luận | Ghi nguyên nhân và evidence thiếu, tổng hợp về PARTIAL/GAP theo scope |

<a id="tq566"></a>

| Expected DQ | Hành vi quan sát tương lai | Verification result |
| --- | --- | --- |
| DQ PASS | Chấp nhận đúng contract | PASS |
| DQ FAIL | Phát hiện lỗi, giữ raw, chặn đúng phạm vi | PASS |
| DQ FAIL | Bỏ qua lỗi hoặc sửa raw trái quy tắc | FAIL |
| DQ PASS | Từ chối dữ liệu hợp lệ không có căn cứ | FAIL |
| Chưa xác định expected | Có kết quả quan sát | GAP hoặc INSUFFICIENT EVIDENCE |

Một DQ từ chối đúng quy tắc có thể thỏa phép kiểm nhánh âm. Cần chứng minh cả tác động sau từ chối. Ghi PARTIAL theo phần đã có bằng chứng và tách phần chưa có, không nâng kết quả của một selector lên toàn snapshot.

<a id="e06"></a>

## 06. Verification Coverage Model

Khóa gốc `VO-E-<domain>-nnn`, revision tài liệu E.4 v1.0. Gắn version ngữ cảnh và assertion riêng. Khi chỉ dời locator thì giữ khóa. Thay đổi ngữ nghĩa cần khóa mới hoặc liên kết supersession có căn cứ. Không tái dùng mã đã loại. Một attempt có identity riêng.

<a id="tr0262"></a>

| Domain | Quy tắc xác định nnn |
| --- | --- |
| UAT | Ordinal parent 001–206 theo RTM |
| SNP | S01–59, đệm đủ ba chữ số |
| REQ | Ordinal 001–020 theo VA |
| MAP | Ordinal 001–086 theo RTM |
| DQ | Ordinal 001–016 theo C L593–608 |
| KPI | 001–013 |
| NFR | Ordinal 001–028 theo Final PLAN L1795–1822, thứ tự §21 |
| EW | 001–024 |
| GOV, SRC, IDN, MON, TIM, RAW, MOD, UI, TX, CUS, REG, HOF | Dùng khóa nhóm và ID chi tiết của register tương ứng |

<a id="tq370"></a>

| Nhóm | Trường bắt buộc |
| --- | --- |
| Identity | VO ID, revision, O parent, title, domain, VL |
| Objective | Objective, risk, test object, grain |
| Context | Scope, C, T, business version, manifest, snapshot hoặc intake identity hiện có |
| Authority | Source ID, source version, locator, relationship role, evidence class |
| Requirement | REQ, BR, BDR, DEC, model/interface constraint tương ứng |
| Entry | Preconditions, input requirements, applicability, eligibility |
| Verification | Method, comparison operator, positive, negative, boundary |
| Expected | Expected reference, authority, assertion identity, expected status |
| Evidence | Required evidence, observed evidence reference, executor và environment |
| Decision | Decision rule, result, reason, limitation |
| Dependency | Upstream/downstream VO, GAP, finding, OQ |
| Governance | Responsible role, execution gate, E-AC, Phase AC, receiver và approval dependency |

<a id="tq396"></a>

| Quan hệ | Cardinality đề xuất | Quy tắc |
| --- | --- | --- |
| O ↔ VO | N:N | Mỗi VO có ít nhất một O, xác định một nhóm chính khi cần tổng hợp |
| Source ↔ O | N:N | Unique theo cặp, baseline 114 |
| Source ↔ VO | N:N | Giữ role, locator và version của từng reference |
| Handoff → O | Theo disposition E.1 | Giữ từng Handoff ID, kể cả khi cùng cặp source–O |
| Requirement ↔ VO | N:N | Áp dụng khi có requirement tương ứng |
| VO ↔ Scenario | N:N | Có thể chưa có scenario khi tồn tại GAP |
| Scenario → Snapshot | 1:N | Unique theo dataset, scenario và version |
| Snapshot → Assertion | 1:N dự kiến | Cho phép chưa xác định đủ assertion trong giai đoạn lập |
| VO ↔ Assertion | N:N | Một assertion có thể hỗ trợ nhiều phép kiểm |
| Assertion → Expected | 0:N references | Một diễn giải hiệu lực cho mỗi thuộc tính và context |
| VO ↔ Evidence | N:N | Không suy tổng coverage từ số evidence references |
| Execution → Observation | 1:N | Giữ attempt và từng kết quả quan sát |
| GAP ↔ VO/O | N:N | Một GAP có thể chặn nhiều nghĩa vụ |
| VO ↔ AC/Receiver | N:N | Ghi rõ contribution và gate |

### 06.1. Nghĩa vụ và bảng tra

Ghép theo số O. Bảng chính định danh đích, grain, VL, lớp và tập nguồn. Đọc tiếp VO, chủ thể, phép so, bằng chứng và điều kiện ra. Hậu tố miền hoặc đối tượng ở §§08–28 thu hẹp grain. M1–9 trong bảng phương pháp là mã cục bộ, riêng M2 về tiền tại §16 là representation đã duyệt. P5–8 là gate giai đoạn, không cấp quyền thực thi.

<a id="obligations"></a>

| O | Nghĩa vụ, grain và population | SRC | VL | Class |
| --- | --- | --- | --- | --- |
| O01 | Scope, authorization, quyết định, governance | 01,03–06,27,29 | 01,15 | GOV |
| O02 | Approved baseline, hai nguồn, hai vai trò, bốn đầu ra, digest A–D | 02,04,05,07,08,20,21,25–29 | 01,03,14 | GOV/A |
| O03 | 20 REQ,59 links,26 BR,18 BDR,79 typed,86 FLD/FM,410 edges,78 mappings | 09,10,14–17,22,26–28 | 01–03,07 | A |
| O04 | 206 UAT parent IDs,52/154,112 direct relations | 11,19,22,27 | 02,09,14,15 | A/B/HIST |
| O05 | 59 snapshot, assertion, scenario/version và expected scope | 19–23,27 | 03,09,14 | B/HIST |
| O06 | Identity, matching, duplicate, 16 MAP, DT,21 Reason, sáu chiều | 06,09,12,27 | 02,10,14 | A/B/C |
| O07 | Exact VND, Fee/J, Timing, literal, precision | 06,09,15,19,26–28 | 03,10,14 | A/B/C |
| O08 | 11 DQ,16 checks,32 nhánh,47 cases, raw ledger | 15,18,22,26–28 | 03,04,08 | A/C/HIST |
| O09 | C1–6,J01–16,14 nhóm,45 bảng,355 cột, constraint, AP | 15,25–28 | 05–08 | A/C |
| O10 | 13 KPI, K08-01–12, K10-01–10, permission và overlap | 06,13,19,26–28 | 10,11,14 | A/B/C |
| O11 | UI,7 pages,14 views,8 routes,299 guards, CASE/N/NC | 08,16,27,28 | 07,08,12 | A/C |
| O12 | TX1–4, APP, ID1–7,IR14,RC21, version và recovery | 25–28 | 05,08,13,14 | A/C |
| O13 | NFR về integrity, reliability, concurrency, protection, usability, recovery | 01,08,25–28 | 13,14 | A/C |
| O14 | Performance, capacity và workload | 25–28 | 13 | A/PM |
| O15 | OC01–18, exposure và independent execution | 04,19,23–25,27,29 | 09,14 | GOV/HIST |
| O16 | Historical findings, OQ, corrections và regression | 04,05,22–25,27,28 | 01,09,14 | GOV/A/HIST |
| O17 | Phạm vi EW01–24, EU01–12 và EU08 đã sửa | 04,11,19,27–29 | 11,12,15 | GOV/A/B |
| O18 | Handoff, version, integrity và receiver | 03–05,25–29 | 01,14,15 | GOV/HIST |

<a id="vo"></a>

| O | VO / VL chính | SRC | Đối tượng, rủi ro và comparator | Owner → receiver |
| --- | --- | --- | --- | --- |
| 01 | GOV-001 · VL01/15 | **01,03–06,27,29** | Sai quyền, sai gate. Đối decision và scope | PO → F |
| 02 | SRC-001 · VL01/14 | 02,04,05,07,08,20,21,25–29 | Baseline drift. So byte digest, version | Executor → E/F |
| 03 | REQ/MAP · VL01–05 | 09,10,14–17,22,26–28 | Mất edge, loại hoặc ordinal. So tuple | BA/Executor → F |
| 04 | UAT · VL01/02/15 | 11,19,22,27 | Nhầm parent, direct, evidence. So ID và tám trục | BA → F/PO |
| 05 | SNP · VL08–11 | 19,20,21,22,23,27 | Mượn expected khác bản. So selector/version | Executor → F |
| 06 | IDN-001 · VL02/10 | 06,09,12,27 | Ghép sai, mất basis. So partition, DT | C2/C3 → P6 |
| 07 | MON/TIM-001 · VL02/10 | **06,09,15,19,26–28** | Sai precision, dấu, miền. Exact và signed | C3 → P6 |
| 08 | RAW/DQ · VL03/04 | **15,18,22,26–28** | Mất raw hoặc dừng sai phạm vi. Multiset và disposition | C1–C5 → P6 |
| 09 | MOD-001 · VL05–08 | **15,25–28** | Sai FK, contract, selector. Typed structural | C1–C6 → P5–6 |
| 10 | KPI · VL11 | 06,13,19,26–28 | Sai member, alias, công bố. Set và rational | C5 → P6/F |
| 11 | UI-001 · VL12 | 08,16,27,28 | Sai context/permission. Route và guard | C6 → P6–7 |
| 12 | TX-001 · VL07/08 | 25–28 | Retry trùng, commit dở. Transition và read-back | C4 → P5–6 |
| 13 | NFR ngoài F · VL13 | 01,08,25–28 | Invariant và measurement applicability | Executor → P5–7 |
| 14 | NFR-F · VL13 | 25–28 | Benchmark sai workload. So profile và boundary | Executor → PO/P6 |
| 15 | CUS-001 · VL09 | **04,19,23–25,27,29** | Oracle leakage, lock sai thứ tự | PO/Custodian → Reviewer |
| 16 | REG-001 · VL14 | 04,05,22–25,27,28 | Tái dùng evidence mất hiệu lực | BA/Executor → F |
| 17 | EW · VL15 | 04,11,19,27–29 | Bỏ negative, nhầm UAT với AI | Executor → PO |
| 18 | HOF-001 · VL15 | 03–05,25–29 | Receiver không tái lập được baseline | Executor → E.4/F/PO |

<a id="tq442"></a>

| O | Đối tượng và phương pháp | Evidence/exit condition | Nguồn phân tích và receiver theo E.2 |
| --- | --- | --- | --- |
| O01 | Kiểm authority, approval, gate và scope | Decision có hiệu lực, không vượt quyền | PO, governance, F |
| O02 | So inventory, version, digest, scope và nguồn | Baseline nhận diện được, drift có disposition | A–D, PO, E/F |
| O03 | Đối tập typed edges hai chiều, ordinal và applicability | Đúng ID, loại, chiều và multiplicity | E.3/F |
| O04 | Kiểm parent UAT, subcase, direct relation và 8 trục coverage | 206 ID được disposition, giữ 52/154 | E.3a/F/PO |
| O05 | Gắn snapshot với assertion và expected authority | Không mất version, GAP rõ từng thuộc tính | E.3b/F |
| O06 | Phân hoạch identity và kiểm Decision Table theo từng chiều | Outcome, basis, Reason đúng căn cứ | E.3c/P6 |
| O07 | Exact VND, Timing, literal, fee và adjustment | Không mất precision hoặc gán mặc định | E.3c/P6 |
| O08 | Kiểm DQ dương/âm, raw ledger và impact | 16 subcheck có phương pháp hai hướng | E.3c/P6/PO |
| O09 | So model, interface, key và lineage hai chiều | Contract đầy đủ, nợ enforcement được nêu | E.3c/P5–6 |
| O10 | Tái lập membership trước contribution, tổng và permission | KPI theo đúng grain, coverage và version | E.3c–d/P6/F |
| O11 | Kiểm route, guards, context, UI và export | Đúng permission và hành vi phục hồi | E.3c–d/P6–7 |
| O12 | Kiểm state transitions, TX, idempotency và recovery | Durable state xác định được, không lộ draft | E.3c/P5–6 |
| O13 | Phân loại invariant, thiết kế phép đo ngoài performance | Evidence method và limitation cho từng NFR | E.3c/P5–7 |
| O14 | Thiết kế workload, metric, capacity và target governance | Phép đo có thể tái lập, target có owner | E.3c/PO/P6 |
| O15 | Kiểm custody, exposure, completeness và lock | OC01–18 có điều kiện và bằng chứng | PO/custodian |
| O16 | Duy trì finding, OQ, correction và regression graph | Không mất limitation hoặc receiver | E/F/PO |
| O17 | Chuẩn bị phương pháp EW/EU theo PLAN | Đủ locator, câu hỏi và điều kiện đánh giá | E.3d/E.4/PO |
| O18 | Kiểm handoff, digest, dependencies và scope | Receiver tái kiểm được đúng phiên bản | E.4/F/PO |

<a id="tr0307"></a>

| Mã | Input và prerequisite | Positive / negative / boundary | Evidence tương lai và decision rule |
| --- | --- | --- | --- |
| M1 | Source và version được nhận diện | Đúng tuple / đổi đầu mút / trùng giá trị khác identity | Danh sách tuple và diff. Chặn kết luận khi missing hoặc sai loại |
| M2 | Raw, declaration, H/G/L/X | Hợp lệ / thiếu proof / thay đổi một literal | Ledger, member, locator. Đối partition và multiplicity |
| M3 | M, F, J, status, timestamp | Đủ căn cứ / conflict / 0, ±1, ±48h | Giá trị exact, proof, applicability và basis |
| M4 | Snapshot, claim, rule/config version | Chốt hợp lệ / stale, missing / nhiều bản | Manifest, predecessor, selector và read-back |
| M5 | Output, population, member ledger | Đủ / sai member cùng tổng / mẫu rỗng | Contribution, numerator, denominator, restriction |
| M6 | Role, route, UI state | Được phép / bị chặn / rerun | Interaction, guard, context và output |
| M7 | Environment và workload được duyệt | Normal / failure / resource boundary | Measurement, execution trace và limitation |
| M8 | Custody authority, clean input | Đúng manifest / exposure / missing receipt | Chỉ so sau OC12–14 |
| M9 | Approved design và source | Invariant / phản ví dụ / GAP | Evidence Class C và disposition, chưa có runtime conclusion |

**Tra phương pháp theo nghĩa vụ** · Cột VL của inventory là quan hệ phân tích nguồn E.1. VL chính của VO chỉ cấp dùng khi kiểm đối tượng cụ thể trong E.3. Hai phép chiếu khác grain. Ví dụ O05 dùng VL03/09/14 cho nguồn, custody và regression, còn VO-E-SNP dùng VL08–11 cho đường tích hợp tới báo cáo. Không lấy một bảng thay bảng kia. PM ở O14 là phương pháp đo đề xuất (§21).

<a id="method-ref"></a>

| O | Phương pháp | Điều kiện, comparator và bằng chứng | GAP-E1 liên quan |
| --- | --- | --- | --- |
| O01 | M1, M9 | [§01](#e01) · [§03](#e03) | 001, 012 |
| O02 | M1, M4 | [§03](#e03) · [§04](#e04) | 001, 011 |
| O03 | M1, M9 | [§08](#e08) · [§14](#e14) · [§20](#e20) | 011, 013 |
| O04 | M1, M9 | [§09](#e09) | 003 |
| O05 | M1, M4, M5, M8 | [§10](#e10) · [§11](#e11) | 005, 006, 014 |
| O06 | M2, M3, M9 | [§15](#e15) · [§17](#e17) | 002, 013 |
| O07 | M3, M5 | [§16](#e16) | 002, 010 |
| O08 | M1, M2, M4 | [§12](#e12) · [§13](#e13) | 004, 010 |
| O09 | M1, M4 | [§07](#e07) · [§14](#e14) | 008, 010 |
| O10 | M1, M3, M5 | [§10](#e10) · [§19](#e19) | 002, 005, 014 |
| O11 | M5, M6 | [§20](#e20) | 002, 008 |
| O12 | M4, M7 | [§23](#e23) · [§24](#e24) | 008, 010 |
| O13 | M6, M7 | [§21](#e21) · [§23](#e23) · [§24](#e24) · [§25](#e25) | 008, 010, 012 |
| O14 | M7 | [§22](#e22) | 009, 012 |
| O15 | M8 | [§11](#e11) | 007, 012, 014 |
| O16 | M1, M4, M9 | [§26](#e26) · [§27](#e27) | 002, 006, 013 |
| O17 | M9 | [§28](#e28) · [§29](#e29) · [§31](#e31) | 001, 005, 012 |
| O18 | M1, M9 | [§04](#e04) · [§32](#e32) | 011, 012 |

### 06.2. Mười lăm cấp kiểm chứng

Tại từng cấp phải có quyền, phiên bản nguồn và căn cứ xác định đối tượng. Đối nhánh dương, âm và biên, giải thích nhánh không áp dụng. Muốn ra khỏi cấp cần đủ bằng chứng bắt buộc, kết luận truy được và hướng xử lý từng sai khác.

<a id="tq479"></a>

| VL | Mục tiêu, rủi ro và nguồn | Entry đặc thù | Method và positive/negative/boundary |
| --- | --- | --- | --- |
| VL01 Requirements | 20 REQ, tránh bỏ hoặc suy thêm scope · VAL/RTM | REQ register có hiệu lực | So hai chiều, thử thiếu/thừa ID và yêu cầu liên family |
| VL02 Business Rules | 26 BR,59 links,79 T/G · BR/BD/DEC | Điều kiện áp dụng và phiên bản rule | Decision partition, rule conflict, đủ/thiếu/đúng biên |
| VL03 Data Contract | Hai nguồn,14 groups,86 FLD/FM,410 edges · SS/DD/FM | Contract, encoding và mapping revision | Round-trip, missing/extra, ordinal khác, null và literal |
| VL04 Data Quality | 11 DQ,16 subchecks · DQ/C§9 | Xác định trigger và affected scope | Hai nhánh mỗi subcheck, invalid, partial và recovery |
| VL05 Data Model | 45 tables,355 columns và constraints · B | Logical và physical contract | Valid/invalid rows, nullable, FK, uniqueness, TX boundary |
| VL06 Component | C1–C6 · A§7 | Owner và input/output đã xác định | Cô lập trách nhiệm, thiếu input, lỗi producer, sai owner |
| VL07 Interface | J01–16 · A§8/C§5 | Typed payload, context, identity | Kiểm direction, response, thiếu member, stale version |
| VL08 Integration | Raw đến publication · C§§4–24 | Contracts VL03–07 và manifest | Happy path, raw hold, partial generation, cross-snapshot |
| VL09 Independent E2E | 59 snapshot theo scope được cấp · PACK/CK426 | Custody, clean executor, isolation | Tái lập actual, so assertion sau lock, kiểm absence/restriction |
| VL10 Reconciliation | Sáu chiều, DT,21 Reason · DEC/BR/DT | Membership và claim hợp lệ | Matching, duplicate, independent X, missing, ±1 VND, Timing biên |
| VL11 Reporting | Bốn output,13 KPI · KPI/C/D | Member eligibility đã xác định | So membership, signed/absolute, zero, overlap, withheld |
| VL12 UI/UX | Hai vai trò,8 routes,299 guards · D | K/s và permission hoặc intake context | Navigation, confirmation, disabled, stale, accessibility, export |
| VL13 NFR | 28 NFR · A§14/B VER1/C/D | Environment và workload theo phép đo | Invariant, adverse condition, capacity và recovery |
| VL14 Regression | Thay đổi dependency · E.1/CK | Có change scope, before/after version | So tuple, tác động trực tiếp/gián tiếp, thay đổi giữ nguyên tổng |
| VL15 Acceptance Support | EW/EU và AC · PLAN/CK | Tài liệu đủ locator, quyết định liên quan | Người dùng đọc lại tình huống, nhận diện sai kết luận và limitation |

<a id="tq499"></a>

| VL | Evidence cần có và exit | Failure handling | Owner / phase | Hạn chế hiện tại |
| --- | --- | --- | --- | --- |
| 01 | REQ trace đầy đủ | Ghi missing hoặc unsupported scope | BA/E/F, P4 | Đã lập mapping ở §08, chờ F đối chéo theo quyền |
| 02 | Rule/condition/outcome/basis | Dừng nhánh conflict, trình PO | E, BA/P6 | OQ còn mở |
| 03 | Byte, schema, FLD/FM tuple | Giữ raw, cô lập phần lỗi | C1/C2, P5–6 | Parser chưa có |
| 04 | Finding, trigger, impact, continuation | Giữ GAP hoặc FAIL theo hành vi | C1–5, P6 | DQ-02.1 |
| 05 | Constraint observations, read-back | Chặn chốt cấu trúc sai | C4, P5–6 | VER1 còn mở |
| 06 | Input, response, ownership trace | Gắn sai khác với component sở hữu | P5–6 | Chưa có implementation |
| 07 | Request/response cùng identity | Reject, pending hoặc recovery đúng contract | Producer/consumer, P6 | Chưa thực thi |
| 08 | Ledger, assessment, contribution, committed view | Không phát hành generation thiếu | C1–6, P6 | Chưa có integrated run |
| 09 | Locked actual và mismatch register | Dừng phần vi phạm custody | PO/custodian, quyền riêng | 0/59 lịch sử |
| 10 | Assessment và outcome basis từng Unit | Phân biệt defect với thiếu evidence | C3, P6 | Chưa có actual độc lập đủ căn cứ |
| 11 | Member list, sums, permission | Hoãn measure phụ thuộc | C5, P6–7 | Runtime chưa có |
| 12 | State transition, view/export evidence | Chặn thao tác ngoài quyền | C6, P6–7 | Chưa kiểm UI thật |
| 13 | Metric, environment, raw observations | Chưa kết luận target khi chưa duyệt | P5–7/PO | Target và workload mở |
| 14 | Impact set và evidence mới | Đánh dấu evidence không còn áp dụng | E/F/P6 | Chờ thay đổi được cấp quyền |
| 15 | Phiếu, bản được đánh giá, quyết định | PO yêu cầu rework hoặc giữ pending | Human PO | Chưa HUMAN UAT |

### 06.3. Mẫu số và kết luận

<a id="metrics"></a>

| Coverage | Tử số | Mẫu số | Grain và authority |
| --- | --- | --- | --- |
| Design | Nghĩa vụ có phương pháp, expected authority, evidence và disposition đầy đủ | Nghĩa vụ applicable trong scope thiết kế đã chốt | VO revision, PLAN và approved contract |
| Fixture | Historical UAT ID có ít nhất một direct fixture hợp lệ | Toàn bộ unique historical UAT ID | Parent UAT ID, RTM/PACK |
| Expected | Assertion applicable được định nghĩa đầy đủ bằng authority tương ứng | Assertion applicable cần kiểm trong scope đã xác lập | Assertion identity theo snapshot/version |
| Execution | Số nghĩa vụ phân biệt trong D có ít nhất một lần chạy hoàn tất có căn cứ | Số nghĩa vụ phân biệt eligible và authorized trong D | Nghĩa vụ kiểm chứng × ngữ cảnh bắt buộc đã ghim, đếm một lần |
| Acceptance | AC được Human PO xác nhận ACCEPTED | AC thuộc bộ tiêu chí được duyệt | Task AC hoặc Phase AC riêng |

D là tập nghĩa vụ đã đăng ký, applicable, đủ điều kiện và được cấp quyền thực hiện trong scope đã ghim.

X là tập nghĩa vụ thuộc D có ít nhất một lần thực hiện hoàn tất thao tác bắt buộc và có căn cứ chứng minh điểm kết thúc.

C là tập nghĩa vụ thuộc X có kết luận PASS hoặc FAIL hiện hành, đủ bằng chứng và đúng expected authority.

P là tập nghĩa vụ thuộc C có kết luận PASS.

Execution Coverage = count(X) / count(D).

Một lần thực hiện hoàn tất nhưng chưa đủ bằng chứng kết luận vẫn được ghi nhận trong X.

Attempt mới bắt đầu, bị ngắt hoặc chỉ hoàn thành một phần assertion bắt buộc chưa đủ điều kiện vào X.

Mỗi attempt có định danh riêng. Retry cùng verification item không làm tăng denominator hoặc tạo thêm đơn vị coverage. Giữ lịch sử attempt và kết luận mâu thuẫn cho đến khi được xử lý theo evidence validity.

Mẫu số bằng 0 hoặc chưa xác định không được gán tỷ lệ. Ghi riêng ZERO DENOMINATOR và UNKNOWN DENOMINATOR.

Giữ P ⊆ C ⊆ X ⊆ D trên cùng đơn vị nghĩa vụ × ngữ cảnh đã ghim. Execution X/D, Conclusive C/D, Evidence sufficiency C/X và Pass rate P/C. Dù PASS hay FAIL đều cần căn cứ. Một kết luận bị vô hiệu phải rời tập kết luận hiện hành. Giữ log thao tác hoàn tất nếu điểm kết thúc vẫn có bằng chứng trong đúng ngữ cảnh. Báo riêng phần không applicable, chưa được cấp quyền hoặc thiếu điều kiện cùng lý do. Acceptance Coverage tách riêng theo bộ AC và quyết định PO.

<a id="tz314"></a>

| Ca | Giả định Class C | D | X | C | Execution | C/D | C/X | P/C |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A | 8 hoàn tất gồm 6 đủ và 2 thiếu bằng chứng, 2 chưa chạy | 10 | 8 | 6 | 8/10 | 6/10 | 6/8 | Chưa biết P |
| B | Một nghĩa vụ applicable, đủ kỹ thuật, chưa được phép | 0 | 0 | 0 | — | — | — | — |
| C | Một nghĩa vụ ngoài miền đã xác nhận | 0 | 0 | 0 | — | — | — | — |
| D | Cùng item, một lần ngắt rồi hai lần hoàn tất PASS nhất quán | 1 | 1 | 1 | 1/1 | 1/1 | 1/1 | 1/1 |
| E | Một lần hoàn tất, FAIL hợp lệ | 1 | 1 | 1 | 1/1 | 1/1 | 1/1 | 0/1 |
| F | Bị ngắt trước điểm kết thúc, chưa có lần hoàn tất | 1 | 0 | 0 | 0/1 | 0/1 | — | — |
| G | Tập đã chốt, tất cả thiếu điều kiện đầu vào | 0 | 0 | 0 | — | — | — | — |
| H | Chưa chốt danh sách nghĩa vụ và quyền | ? | ? | ? | ? | ? | ? | ? |
| I | Một nghĩa vụ bắt buộc ba assertion, mới chạy hai | 1 | 0 | 0 | 0/1 | 0/1 | — | — |

<a id="e07"></a>

## 07. Architecture and Component Coverage

Đọc A L116–144 cùng C §§5–9 và hợp đồng B/D. Ghim manifest, config, rule và snapshot trước khi đối từng chiều. Với mỗi J đối sender, receiver, identity, nội dung, điều kiện từ chối và dấu vết tại hai đầu. Sai version hoặc thiếu đầu mút phải chặn đường phụ thuộc. Kiểm lại một yêu cầu từ UI và CLI trên cùng lát dữ liệu bằng evidence ở §§18–25.

<a id="tr01982"></a>

| Component | Trách nhiệm | Negative cần phát hiện |
| --- | --- | --- |
| C1 | Intake, byte, receipt input, declaration, inventory | Nhận file rồi coi đủ nguồn |
| C2 | DQ, Original, Candidate, Unit và membership | Tự chọn cặp cạnh tranh |
| C3 | Sáu assessment, DT, outcome, basis và reason | Dùng primary làm basis |
| C4 | Storage, request, manifest, generation, transaction | Lộ draft hoặc trộn version |
| C5 | KPI, contribution, coverage, publication | Cộng sai member hoặc tự mở công bố |
| C6 | UI tiếng Việt, historical context và export | Tự tính lại rule hoặc vượt permission |

<a id="tr01993"></a>

| Interface | Đường đi | Contract verification |
| --- | --- | --- |
| J01 | Chủ I → C1 | CSV I, declaration và receipt |
| J02 | Chủ P → C1 | CSV P, absent/header-only |
| J03 | Chủ chứng từ/BA → C1 | Phiếu, issuer và hiệu lực |
| J04 | NV → C6 | Preview, context và confirmation |
| J05 | CV → C6 | Unit, reason, position |
| J06 | C6 → C4 | Request, lookup, version |
| J07 | C1 → C4 | Byte, inventory, proof |
| J08 | C4 → C2 | Manifest và source membership |
| J09 | C2 → C3 | DQ ledger, partition, competition |
| J10 | C3 → C4 | Assessment, reason và lineage |
| J11 | C4 → C5 | Assessment cùng snapshot |
| J12 | C5 → C4 | Contribution, coverage, publication |
| J13 | C4 → C6 | Read identity và permission |
| J14 | C6 → NV | Output và phạm vi được phép |
| J15 | C6 → CV | Exception, evidence và trace |
| J16 | C6 → C1 | Confirmed intake request |

<a id="e08"></a>

## 08. Requirements and Data Traceability

Đối VA L34–55 → R L19–38 → BR theo Rule ID. Từ BR đối BD L36–61 và đảo qua BD L11–28, R L46–92. Không tạo cạnh trực tiếp từ một đường suy diễn. Giữ riêng điều kiện sử dụng và bằng chứng của từng cạnh.

<a id="tq607"></a>

| Trường | Mục đích |
| --- | --- |
| Edge ID | Nhận diện liên kết ổn định |
| From type / ID / version | Đối tượng nguồn |
| Relation type | T, G, maps-to, requires, produces, verifies, supports, handoff hoặc quan hệ đã có |
| To type / ID / version | Đối tượng đích |
| Ordinal / selector | Phân biệt input position, thuộc tính hoặc mục đích |
| Applicability | Điều kiện sử dụng cạnh |
| Multiplicity | Cardinality hoặc số lần sử dụng khi có ý nghĩa |
| Authority / locator | Nguồn xác nhận quan hệ |
| Effective scope | Scope, version và thời điểm liên quan |
| Evidence / limitation | Proof, GAP và giới hạn |
| Receiver | Nơi cần kiểm tiếp |

<a id="tr01478"></a>

| Family | REQ | BR | REQ–BR links |
| --- | --- | --- | --- |
| A | 4 | 5 | 15 |
| B | 4 | 5 | 11 |
| C | 4 | 4 | 8 |
| D | 4 | 5 | 14 |
| E | 4 | 7 | 11 |
| **Tổng** | **20** | **26** | **59** |

Mã REQ A1 là REQ-A-01. Số sau cột BR của nó thuộc cùng family. Trong bảng tiếp theo A01 là BR-A-01, số 03 là BDR-03. T chỉ BR sử dụng, yêu cầu hoặc tạo thông tin thuộc BDR. G chỉ phụ thuộc qua kết quả của BR khác (BD L32 và R L42). Hai cạnh G là BR-E-02 → BDR-17 và BR-E-07 → BDR-13. Đổi loại vẫn giữ tổng 79 nhưng làm thiếu và thừa một tuple.

<a id="req-br"></a>

| REQ | BR cùng family | REQ | BR cùng family |
| --- | --- | --- | --- |
| A1 | 01,02,03 | A2 | 02,03,04,05 |
| A3 | 01–05 | A4 | 03,04,05 |
| B1 | 01,02 | B2 | 02,03 |
| B3 | 04,05 | B4 | 01–05 |
| C1 | 01,02 | C2 | 03 |
| C3 | 01–04 | C4 | 04 |
| D1 | 01,03 | D2 | 02,04,05 |
| D3 | 01–05 | D4 | 02–05 |
| E1 | 01,02,06,07 | E2 | 03 |
| E3 | 04,05,07 | E4 | 01,06,07 |

<a id="br-bdr"></a>

| BR | BDR loại T | BDR loại G |
| --- | --- | --- |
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

<a id="bdr"></a>

| BDR | Nội dung | BR loại T | BR loại G | R · phạm vi |
| --- | --- | --- | --- | --- |
| BDR-01 | Danh tính nguồn | BR-A-03, BR-D-05 | — | RTB |
| BDR-02 | Lần xuất hiện | BR-A-03, BR-A-05 | — | RETB |
| BDR-03 | Reference | BR-A-01, BR-A-02 | — | RET |
| BDR-04 | Sự kiện | BR-A-04, BR-B-01, BR-C-01, BR-D-01 | — | RET |
| BDR-05 | Số tiền | BR-B-01, BR-B-02, BR-B-03, BR-B-04, BR-E-04 | — | RETB |
| BDR-06 | Phí | BR-B-04, BR-B-05, BR-E-04 | — | RETB |
| BDR-07 | Điều chỉnh | BR-B-04, BR-B-05, BR-E-04 | — | RETB |
| BDR-08 | Thời gian | BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 | — | RETB |
| BDR-09 | Trạng thái nguồn | BR-D-01, BR-D-03 | — | RET |
| BDR-10 | Phạm vi | BR-A-02, BR-D-03, BR-E-01, BR-E-06 | — | RETB |
| BDR-11 | Quan hệ ghép | BR-A-01, BR-A-02, BR-B-01, BR-C-01, BR-D-05, BR-E-01 | — | RETB |
| BDR-12 | Phân loại lặp | BR-A-03, BR-A-04, BR-A-05 | — | RETB |
| BDR-13 | Bằng chứng | BR-A-05, BR-B-04, BR-B-05, BR-C-02, BR-D-01, BR-D-02, BR-D-05, BR-E-04 | BR-E-07 | RETB |
| BDR-14 | Lần đánh giá | BR-B-03, BR-B-05, BR-C-03, BR-D-02, BR-D-03, BR-D-05, BR-E-05, BR-E-06 | — | RETB |
| BDR-15 | Đơn vị và kết quả | BR-D-03, BR-D-04, BR-D-05, BR-E-01, BR-E-02, BR-E-03 | — | RETB |
| BDR-16 | Lý do ngoại lệ | BR-D-02, BR-D-04, BR-D-05, BR-E-03 | — | RETB |
| BDR-17 | Báo cáo | BR-C-04, BR-E-01, BR-E-06, BR-E-07 | BR-E-02 | TB |
| BDR-18 | Chỉ tiêu | BR-E-01, BR-E-02, BR-E-03, BR-E-04, BR-E-05, BR-E-07 | — | TB |

### 08.1. Danh mục phụ thuộc có thứ tự

Đối DD L31–231 với FM L125–280, R L144–229, B L1127–1398 và C L1795–1880. Mỗi dòng là một FM → FLD. Tách input theo dấu phẩy từ trái sang phải, đánh số từ 1. Giữ tuple (FM, FLD, ordinal, input), kể cả metadata, claim và phụ thuộc gián tiếp. Đảo từ từng input đến các đích rồi rà điều kiện nguồn, loại, vai trò và vị trí. Đổi chỗ hai input hoặc thay một input cùng kiểu phải bị phát hiện dù vẫn có 410 cạnh.

<a id="fields"></a>

| FM | FLD và tên | Input theo ordinal | Liên kết nghiệp vụ | Điều kiện, trách nhiệm theo R |
| --- | --- | --- | --- | --- |
| FM-A-01 | FLD-I-001 · Mã giao dịch nguồn I | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 | A-03→01 (T) | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-A-02 | FLD-I-002 · Mã tham chiếu I | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 | A-01→03 (T) | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-A-03 | FLD-P-001 · Mã giao dịch nguồn P | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 | A-03→01 (T) | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-A-04 | FLD-P-002 · Mã tham chiếu P | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 | A-01→03 (T) | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-A-05 | FLD-SRC-001 · Bản xuất | SRC-EXPORT.label | A-03→01/02 (T), A-05→02 (T) | F10 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-06 | FLD-SRC-002 · Vị trí gốc | FLD-SRC-001, SRC-EXPORT.position | A-03→01/02 (T), D-05→01 (T) | F20 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-07 | FLD-SRC-003 · Nội dung nguyên văn | FLD-SRC-002, SRC-EXPORT.record | A-05→02/13 (T) | F11 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-08 | FLD-EV-001 · Dẫn chiếu chứng từ | EV-DOC.locator | D-02→13 (T) | F06 · T/R/E/B · Người xác nhận của phiếu; BA rà hiệu lực / 01–03/07/08/10–13 |
| FM-A-09 | FLD-EV-002 · Hệ mã chung | FLD-EV-001, EV-H.system_scope | A-01→03 (T) | A13 · T/R/E/B · Hai chủ nguồn I/P / 01–03/07/08/10–13 |
| FM-A-10 | FLD-EV-003 · Nhận diện gốc và lần xuất | FLD-EV-001, EV-L.original_occurrences | A-03→02/12 (T), A-05→02/12/13 (T) | F10 · T/R/E/B · Chủ phía xuất / 01–03/07/08/10–13 |
| FM-A-11 | FLD-EV-004 · Chứng cứ sự kiện lặp | FLD-EV-001, EV-X.event_finding | A-04→04/12 (T) | F12 · T/R/E/B · Chủ nguồn sự kiện / 01–03/07/08/10–13 |
| FM-A-12 | FLD-EV-005 · Ngữ nghĩa phép so | FLD-EV-001, EV-M.semantics | B-01→04/05 (T), C-02→08/13 (T) | F02/C05 · T/R/E/B · Chủ nguồn xác nhận phép so / 01–03/07/08/10–13 |
| FM-A-13 | FLD-EV-006 · Xác nhận phí | FLD-EV-001, EV-F.item_amount | B-04→06/13 (T) | B21 · T/R/E/B · Chủ nguồn phí / 01–03/07/08/10–13 |
| FM-A-14 | FLD-EV-007 · Xác nhận điều chỉnh | FLD-EV-001, EV-J.item_signed | B-04→07/13 (T) | F02 · T/R/E/B · Chủ nguồn điều chỉnh / 01–03/07/08/10–13 |
| FM-A-15 | FLD-EV-008 · Nghĩa trạng thái I | FLD-EV-001, EV-SI.meaning_validity | D-01→09/13 (T) | D59 · T/R/E/B · Chủ nguồn I / 01–03/07/08/10–13 |
| FM-A-16 | FLD-EV-009 · Nghĩa trạng thái P | FLD-EV-001, EV-SP.meaning_validity | D-01→09/13 (T) | D59 · T/R/E/B · Chủ nguồn P / 01–03/07/08/10–13 |
| FM-A-17 | FLD-EV-010 · Chứng cứ về trạng thái tại T | FLD-EV-001, EV-B.event_at_T | D-01→09/13 (T), D-02→13 (T) | D59 · T/R/E/B · Người xác nhận nghiệp vụ của ca / 01–03/07/08/10–13 |
| FM-A-18 | FLD-EV-011 · Khai báo phạm vi và chốt | FLD-EV-001, EV-SCOPE.declaration | E-06→10/17 (T) | F23/F19 · T/R/E/B · Chủ nguồn và BA / 01–03/07/08/10–13 |
| FM-A-19 | FLD-EV-012 · Ghi nhận của người rà | FLD-EV-001, EV-REVIEW.observation | D-05→13/16 (T) | D57 · T/R/E/B · Chuyên viên rà / 01–03/07/08/10–13 |
| FM-A-20 | FLD-A-001 · Phạm vi rà | FLD-EV-011, FLD-SRC-001 | E-06→10/17 (T) | F23 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FM-A-21 | FLD-A-002 · Bản đánh giá | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | E-06→14/17 (T), D-05→14 (T) | F19 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FM-A-22 | FLD-A-003 · Tình trạng danh tính gốc | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 | A-03→01/02/12 (T), A-05→02/12/13 (T) | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-23 | FLD-A-004 · Gốc được chứng minh | FLD-A-003, FLD-EV-003, FLD-SRC-003 | A-03→01/12 (T) | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-24 | FLD-A-005 · Gốc nghi vấn và căn cứ | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 | A-05→02/12/13 (T) | F19 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-25 | FLD-A-006 · Tính nguyên vẹn | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 | A-03→02/12 (T), A-05→02/12 (T) | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-26 | FLD-A-007 · Thành viên ứng viên | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 | A-03→01/02/12 (T), A-04→12 (T), A-05→02/12 (T) | F10/F11 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FM-A-27 | FLD-A-008 · Quy thuộc occurrence | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 | A-02→10/11 (T), A-03→01/02 (T), D-05→01/11 (T) | F11/F17 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FM-A-28 | FLD-A-009 · Phân hoạch và loại đơn vị | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 | A-01→03/11 (T), A-02→03/10/11 (T), D-05→11/15 (T), E-01→10/11/15 (T) | A13/F09/F10/F11/F19 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-29 | FLD-A-010 · Tư cách phạm vi | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 | D-03→10/15 (T), E-01→10/15 (T) | F17 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-30 | FLD-A-011 · Phía thiếu và giới hạn rà | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 | A-02→03/10/11 (T), D-05→11 (T) | F08 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-31 | FLD-A-012 · Sổ rà raw và nhánh chưa gán | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 | D-05→01/11/14 (T), E-06→14/17 (T) | F11/F23 · T/E/B; R nếu đã có unit · Chủ nguồn và nhân viên đối soát / 07/08/11 |
| FM-B-01 | FLD-I-003 · Số tiền raw I | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | F02 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-B-02 | FLD-I-004 · Tiền tệ raw I | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-B-03 | FLD-P-003 · Số tiền raw P | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | F20 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-B-04 | FLD-P-004 · Tiền tệ raw P | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 | B-01→05 (T) | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-B-05 | FLD-B-001 · Tiền VND hợp lệ từng phía | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 | B-01→05 (T), E-04→05 (T) | F01/F20 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FM-B-06 | FLD-B-002 · Cơ sở tiền và chiều | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 | B-01→04/05 (T) | F02 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FM-B-07 | FLD-B-003 · Phí xác nhận | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | B-04→05/06/13 (T), E-04→05/06/13 (T) | B21 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FM-B-08 | FLD-B-004 · Điều chỉnh xác nhận | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | B-04→07/13 (T), E-04→07/13 (T) | F02/B26 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FM-B-09 | FLD-B-005 · Chênh tiền có dấu | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 | B-01→04/05/11 (T), B-02→05 (T), B-03→05/14 (T) | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-10 | FLD-B-006 · Độ lớn chênh tiền | FLD-B-005 | B-02→05 (T) | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-11 | FLD-B-007 · Gross của cầu nối | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | B-04→05/13 (T) | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-12 | FLD-B-008 · Actual Net | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | B-04→05/13 (T) | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-13 | FLD-B-009 · Expected Net | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-14 | FLD-B-010 · Residual | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) | F02/F06 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-15 | FLD-B-011 · Độ lớn residual | FLD-B-010 | E-04→18 (T) | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-16 | FLD-B-012 · Mức giải thích | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 | B-05→06/07/13/14 (T) | F02/B26 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-C-01 | FLD-I-006 · Mốc giờ raw I | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 | C-02→08 (T) | C05 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-C-02 | FLD-P-006 · Mốc giờ raw P | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 | C-02→08 (T) | C05 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-C-03 | FLD-C-001 · Mốc so được, offset và độ chính xác | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 | C-01→04/08 (T), C-02→08/13 (T) | C05 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FM-C-04 | FLD-C-002 · Ngày nghiệp vụ từng phía | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 | C-04→08/17 (T) | F18 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FM-C-05 | FLD-C-003 · Chênh thời gian | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 | C-01→04/08/11 (T), C-02→08 (T), C-03→08/14 (T) | C07 · R/E/T/B · Nhân viên đối soát / 13 |
| FM-C-06 | FLD-C-004 · Đánh giá ngưỡng giờ | FLD-C-003, FLD-C-001, FLD-A-009 | C-03→08/14 (T) | C25 · R/E/T/B · Nhân viên đối soát / 13 |
| FM-D-01 | FLD-I-005 · Trạng thái raw I | SRC-I.status, FLD-SRC-002, FLD-SRC-003 | D-01→09 (T) | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-D-02 | FLD-P-005 · Trạng thái raw P | SRC-P.status, FLD-SRC-002, FLD-SRC-003 | D-01→09 (T) | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-D-03 | FLD-D-001 · Mapping và nghĩa trạng thái từng phía | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 | D-01→04/09/13 (T) | D59 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-04 | FLD-D-002 · Bằng chứng và kết quả từng chiều | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 | A-05→13 (T), B-05→13/14 (T), C-03→14 (T), D-01→09/13 (T), D-02→13/14/16 (T) | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-05 | FLD-D-003 · Nhánh DT áp dụng | FLD-D-002, FLD-A-010, FLD-A-002 | D-03→09/10/14/15 (T) | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-06 | FLD-D-004 · Outcome | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 | D-03→15 (T) | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-07 | FLD-D-005 · Basis của outcome | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 | D-03→14/15 (T), D-05→14/15 (T) | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-08 | FLD-D-006 · Vị trí phát sinh reason | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 | D-02→13/16 (T), D-04→15/16 (T), D-05→13/15/16 (T) | F20 · R/E/T/B · Chuyên viên rà / 04–06/08 |
| FM-D-09 | FLD-D-007 · Mã và mức xác nhận | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 | D-02→14/16 (T), D-04→15/16 (T), E-03→15/16/18 (T) | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-10 | FLD-D-008 · Primary Reason | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 | D-04→15/16 (T), E-03→15/16/18 (T) | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-11 | FLD-D-009 · Additional Reason | FLD-D-007, FLD-D-008, FLD-D-006 | D-04→15/16 (T) | F06 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-12 | FLD-D-010 · Tình trạng công việc và câu hỏi | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 | D-05→13/15/16 (T) | F20/D57 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-E-01 | FLD-E-001 · Bản báo cáo và thành viên | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | E-01→10/15/17/18 (T), E-06→10/14/17 (T) | F19/F24 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FM-E-02 | FLD-E-002 · Quần thể rà và ngoại lệ xác nhận | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 | E-02→15/18 (T), E-03→15/16/18 (T) | E40 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FM-E-03 | FLD-E-003 · Đóng góp hoặc loại khỏi đại lượng | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 | E-01→15/17/18 (T), E-03→15/16/18 (T), E-04→05/06/07/13/18 (T), E-05→08/14/18 (T), E-07→17/18 (T), E-07→13 (G) | F15/E40 · B/T · Người lập Summary / 07–10/12/13 |
| FM-E-04 | FLD-E-004 · Điều kiện công bố | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 | E-06→10/14/17 (T), E-07→17/18 (T), E-07→13 (G) | E37/E43 · B/T · Người lập Summary / 07–10/12/13 |
| FM-E-05 | FLD-KPI-001 · KPI-01 Phân bố | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 | E-01→10/11/15/17/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-06 | FLD-KPI-002 · KPI-02 Direct Rate A — bổ sung | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T), E-02→17 (G) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-07 | FLD-KPI-003 · KPI-03 Successful Rate B — chính | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-08 | FLD-KPI-004 · KPI-04 Resolved Rate C — chỉ dùng để so sánh | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-02→15/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-09 | FLD-KPI-005 · KPI-05 Exception Rate — chính | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 | E-02→15/18 (T), E-03→15/16/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-10 | FLD-KPI-006 · KPI-06 Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | FLD-KPI-001, FLD-E-003, FLD-E-004 | E-01→10/15/18 (T), E-02→15/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-11 | FLD-KPI-007 · KPI-07 Phân bố mã | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 | E-03→15/16/18 (T) | F20 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-12 | FLD-KPI-008 · KPI-08 Tổng tiền quan sát và nghiệp vụ | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 | E-04→05/13/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-13 | FLD-KPI-009 · KPI-09 Chênh trực tiếp | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 | E-04→05/18 (T) | F03 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-14 | FLD-KPI-010 · KPI-10 Phí và điều chỉnh | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 | E-04→06/07/13/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-15 | FLD-KPI-011 · KPI-11 Residual và mức giải thích | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 | E-04→05/06/07/13/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-16 | FLD-KPI-012 · KPI-12 Timing | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 | E-05→08/14/18 (T) | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-17 | FLD-KPI-013 · KPI-13 Coverage từng đại lượng | FLD-E-003, FLD-E-004, FLD-E-001 | E-07→17/18 (T) | F15/E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-18 | FLD-EV-013 · Kỳ đối soát C | FLD-EV-011 | C-04→17 (T), E-06→17 (T) | F18 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-19 | FLD-EV-014 · Thời điểm chốt T | FLD-EV-011 | E-06→14/17 (T) | D59 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-20 | FLD-EV-015 · Phiên bản và bản tiền nhiệm | FLD-EV-011 | E-06→14/17 (T) | F19 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-21 | FLD-E-005 · Độ đầy đủ nguồn | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 | E-06→10/17 (T) | F23 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |

<a id="e09"></a>

## 09. Historical Business UAT Coverage

### 09.1. Population và authority

Đơn vị là parent UAT của BU. R L408–613 cung cấp danh mục, BU cung cấp ngữ nghĩa và VA L34–55 cung cấp đường qua REQ. Đối tham chiếu fixture với W L335–388,420 và version với R L621–679, C L2141–2199. Subcase giữ liên kết tới parent, không nhân mẫu số.

<a id="tr0352"></a>

| Family | Parent | DIRECT | NO_DIRECT | UAT–scenario | UAT–snapshot |
| --- | --- | --- | --- | --- | --- |
| A | 17 | 2 | 15 | 2 | 2 |
| B | 26 | 2 | 24 | 2 | 2 |
| C | 25 | 8 | 17 | 36 | 36 |
| D | 62 | 12 | 50 | 24 | 27 |
| E | 51 | 9 | 42 | 12 | 13 |
| F | 25 | 19 | 6 | 36 | 39 |
| **Tổng** | **206** | **52** | **154** | **112** | **119** |

<a id="tr0439"></a>

| Parent | Subcase và locator | Cách bảo toàn |
| --- | --- | --- |
| D33 | BU479–480 | I1 và P1 là hai đánh giá riêng |
| D47 | BU494–495 | I1 và I2 thiếu mã riêng |
| D48 | BU496–497 | Cặp I1/P1 và ghi nhận I2 |
| D52 | BU501–502 | Cầu nối và trực tiếp |
| D56 | BU506–523 | SC, FS, FP, FC, FU, PS, PF, PC, PU, CS, CF, CP, CU, US, UF, UP, UC, UU |
| D59 | BU526–527 | a/t0 và b/t1 |
| D60 | BU415–429,528–529 | a trước L, b sau L |
| E28 | BU837–838,869,911 | a khác currency, b khác basis đã xác nhận |
| E37 | BU920 | 2/3 và biến thể ba tỷ lệ 1/3 |
| E46 | BU873,929 | a ngoài miền, b toàn bộ thiếu |
| E47 | BU930 | a L rỗng, b H rỗng |
| E48 | BU931 | Hai khoản zero có proof và biến thể mất proof |
| E51 | BU852–853 | Bản thiếu primary và sau phân xử |
| F09 | BU765 | 1:2, 2:1, 2:2 |
| F14 | BU770 | a thiếu ref, b thiếu H |
| F15 | BU771 | Chưa xác định basis và cầu nối thiếu Fee |
| F16 | BU772 | Hai FAILED, hai PENDING và thiếu policy |
| F23 | BU779 | Kỳ rỗng và thiếu nguồn |
| F24 | BU780 | Giao có proof, thiếu proof và khác version |

### 09.2. Coverage definitions

Đọc cột BU như số dòng. Trong REQ, chữ cái là family, mỗi chữ số là một REQ riêng đệm hai chữ số. Ví dụ A13 D1 dẫn tới REQ-A-01, REQ-A-03 và REQ-D-01. Đối [bảng BR](#req-br) rồi [bảng BDR](#br-bdr). Giữ riêng dẫn chiếu trực tiếp trong BU. S là danh sách số snapshot, dải bao gồm hai đầu. Tra từng số ở §10.2, profile và mã phương pháp ở hai bảng dưới.

<a id="tr0374"></a>

| Family | RTM locator cho ID số n | VO-E-UAT ordinal |
| --- | --- | --- |
| A | 407+n | n |
| B | 424+n | 17+n |
| C | 450+n | 43+n |
| D | 475+n | 68+n |
| E | 537+n | 130+n |
| F | 588+n | 181+n |

<a id="tr0412"></a>

| Profile | Fixture | Rule linkage | Scenario | Input | Expected | Decision | Execution | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N | NO_DIRECT | Theo BU/REQ | NONE | MISSING fixture trực tiếp | RULE_ONLY | Rule hiện hành, PO_REQUIRED nếu bổ sung fixture | NOT_RUN | A/HIST/C |
| D | DIRECT | Theo BU/REQ | Reference trực tiếp, kiểm EXACT theo selector | AVAILABLE theo manifest, trừ ngoại lệ | FROZEN trong giới hạn, PARTIAL ngoài phần hỗ trợ | AVAILABLE trong scope đã duyệt | NOT_RUN | A/B/HIST/C |
| H | DIRECT | Theo BU/REQ | Snapshot có history | Theo phiên bản | FROZEN theo từng version | AVAILABLE, giữ predecessor | NOT_RUN | A/B/HIST/C |
| L | DIRECT | Theo BU/REQ | Có giới hạn riêng | PARTIAL hoặc điều kiện đặc biệt | PARTIAL hoặc FROZEN có restriction | Theo bảng ngoại lệ | BLOCKED cho phần thiếu | A/B/HIST/C |
| P | DIRECT | Theo BU/REQ | Presentation | Chỉ input phục vụ presentation | FROZEN cho exact, PO_REQUIRED cho midpoint | OQ-F-09 OPEN | BLOCKED cho rounding chưa quyết | A/B/C |

<a id="tr0424"></a>

| Ký hiệu | Dữ liệu cần và phương pháp tương lai | Owner / gate / GAP |
| --- | --- | --- |
| A | Hai nguồn, literal ID, H, G/L/X, receipt. Đối occurrence, Original, Candidate, membership và competition | C1/C2, BA · P6 · GAP003/011 |
| B | Amount, currency, direction, basis M, Fee/J và claim. Tính exact từng cặp và khoản | C3, BA · P6 · GAP003/010 |
| C | Timestamp raw, event, zone, offset, precision, ngày từng phía. So exact UTC | C3, BA · P6 · GAP003/010 |
| D | Sáu chiều, scope, status mapping, B, reason/site. Đối DT, outcome và basis | C2/C3 · P6 · GAP003/013 |
| E | Member ledger, khoản, period, coverage, metric và permission. So contribution trước tổng | C5, BA · P6–7 · GAP003/005 |
| F | Context tích hợp, input manifest, assessment, bốn output và audit | C1–C6 · P6–7 · GAP003/005/007 |

Fixture Coverage = 52/206 ≈ 25,24%. DIRECT chỉ xác nhận có tham chiếu fixture. Profile của từng dòng giới hạn expected và readiness. Dùng mã family để lấy phương pháp, owner, gate và GAP. GAP003/011 là cách ghi tắt GAP-E1-003 và GAP-E1-011, tương tự cho các số khác. P6 là Phase 6. Bằng chứng mỗi ca gồm parent/subcase, locator BU và R, version, đường REQ, input và receipt hoặc GAP, assertion theo §10.7, quan sát theo comparator và disposition. Không đủ nhánh chính xác thì ghi thiếu riêng nhánh đó, kể cả với DIRECT.

### 09.3. Family A

<a id="uat-a"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| A01 | 11 | A13 | Một ứng viên hợp lệ mỗi phía, kiểm H và liên kết | — | N |
| A02 | 12 | A123 | Chỉ nội bộ, giữ thiếu P sau rà | — | N |
| A03 | 13 | A123 | Chỉ đối tác, giữ thiếu I | — | N |
| A04 | 14 | A123 | Thiếu reference, không tự điền | — | N |
| A05 | 15 | A123 | Nhóm 1:2, không chọn P tùy ý | — | N |
| A06 | 16 | A123 | Nhóm 2:1, đảo thứ tự không đổi kết luận | — | N |
| A07 | 17 | A123 | Nhóm 2:2, giữ đủ bốn ứng viên | — | N |
| A08 | 18 | A1234 | Nhập lại nguyên vẹn, hai occurrence một Candidate | — | N |
| A09 | 19 | A234 | Transaction ID lặp trong một nguồn | — | N |
| A10 | 20 | A234 | Trùng thực sự có chứng từ | — | N |
| A11 | 21 | A234 | Nhiều giao dịch độc lập chung mã | — | N |
| A12 | 22 | A234 | Chưa phân biệt được các dạng lặp | — | N |
| A13 | 23 | A13 | Bảo toàn chuỗi 0012 khác 12 | 03 | D |
| A14 | 24 | A123 | Cùng tiền chưa đủ căn cứ ghép | — | N |
| A15 | 25 | A13 | Tách liên kết khỏi kết quả cuối | — | N |
| A16 | 26 | A123 | Literal trùng nhưng thiếu xác nhận hệ mã | 04 | D |
| A17 | 27 | A234 | Cùng gốc, bản nhận sau thay đổi | — | N |

### 09.4. Family B

<a id="uat-b"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| B01 | 294 | B124 | Cùng cơ sở, Δ và độ lớn bằng 0 | — | N |
| B02 | 295 | B124 | Nội bộ lớn hơn, giữ dấu dương | — | N |
| B03 | 296 | B124 | Nội bộ nhỏ hơn, giữ dấu âm | — | N |
| B04 | 297 | B34 | Phí giải thích đủ cầu nối | — | N |
| B05 | 298 | B34 | Thiếu chứng từ phí, chưa chốt residual | — | N |
| B06 | 299 | B34 | Phí giải thích một phần | — | N |
| B07 | 300 | B34 | Hai chứng từ phí mâu thuẫn | — | N |
| B08 | 301 | B14 | Chưa rõ gross/net | — | N |
| B09 | 302 | B14 | Bằng trị số nhưng basis chưa xác định | — | N |
| B10 | 303 | B14 | Khác currency, loại khỏi phép so trực tiếp | — | N |
| B11 | 304 | B14 | Thiếu tiền nguồn, giữ missing | — | N |
| B12 | 305 | B14 | Literal tiền không hợp lệ | — | N |
| B13 | 306 | B124 | Zero hợp lệ có căn cứ | — | N |
| B14 | 307 | B14 | Hai khoản trái chiều | — | N |
| B15 | 308 | B24 | Lệch 99 VND | — | N |
| B16 | 309 | B24 | Lệch 100 VND | — | N |
| B17 | 310 | B24 | Lệch 101 VND | — | N |
| B18 | 311 | B14 | Cặp còn cạnh tranh, không tính Δ cấp cặp | — | N |
| B19 | 312 | B34 | Adjustment tăng có chứng từ | — | N |
| B20 | 313 | B34 | Adjustment thiếu chứng từ | — | N |
| B21 | 314 | B34 | Hai phiếu dẫn cùng khoản phí | 19 | D |
| B22 | 315 | B34 | Đủ hồ sơ xác nhận không có khoản giải thích | — | N |
| B23 | 316 | B14 | Hai số âm cùng chiều có căn cứ | — | N |
| B24 | 317 | B24 | Biên +1 VND | — | N |
| B25 | 318 | B24 | Biên −1 VND | — | N |
| B26 | 320 | B34 | Rà lại phí khi xuất hiện claim tranh chấp | 20 | D |

### 09.5. Family C

<a id="uat-c"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| C01 | 355 | C13 | Hai mốc cùng instant | — | N |
| C02 | 356 | C23 | Đối tác muộn, Δt dương | — | N |
| C03 | 357 | C23 | Đối tác sớm, Δt âm | — | N |
| C04 | 358 | C23 | +172799 giây | — | N |
| C05 | 359 | C23 | Đúng biên +172800 | 25–28 | D |
| C06 | 360 | C23 | Ngoài biên +172801 | 25–28 | D |
| C07 | 361 | C23 | Đúng biên −172800 | 25–28 | D |
| C08 | 362 | C13 | Khác offset nhưng cùng instant | — | N |
| C09 | 363 | C13 | Thiếu xác nhận timezone | 29–33 | D |
| C10 | 364 | C13 | Thiếu giờ nội bộ | — | N |
| C11 | 365 | C13 | Thiếu giờ đối tác | — | N |
| C12 | 366 | C13 | Thiếu cả hai mốc | — | N |
| C13 | 367 | C13 | Calendar không hợp lệ | 29–33 | D |
| C14 | 368 | C13 | Hai mốc khác sự kiện | 29–33 | D |
| C15 | 369 | C34 | Qua nửa đêm, giữ ngày từng phía | — | N |
| C16 | 370 | C34 | Qua tháng, giữ kỳ đối soát | — | N |
| C17 | 371 | C134 | Chỉ có ngày, thiếu precision | 29–33 | D |
| C18 | 372 | C13 | Chưa ghép cặp, Timing ngoài miền | — | N |
| C19 | 373 | C13 | Chứng từ thời gian mâu thuẫn | — | N |
| C20 | 374 | C23 | Khớp tiền nhưng lệch giờ | — | N |
| C21 | 375 | C23 | Khớp giờ nhưng lệch tiền | — | N |
| C22 | 376 | C34 | Chưa thấy P trong kỳ | — | N |
| C23 | 377 | C13 | Chưa rõ event semantics | — | N |
| C24 | 378 | C23 | −172799 giây | — | N |
| C25 | 379 | C23 | −172801 giây | 25–28 | D |

### 09.6. Family D

<a id="uat-d"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| D01 | 447 | D13 | Cặp sạch, DT06 | — | N |
| D02 | 448 | D134 | Phí giải thích đủ, DT05 | — | N |
| D03 | 449 | D3 | Phí chỉ giải thích một phần | — | N |
| D04 | 450 | D3 | Không có khoản giải thích hợp lệ | — | N |
| D05 | 451 | D3 | Thiếu chứng từ phí | — | N |
| D06 | 452 | D3 | Tiền đạt, Timing ngoài | — | N |
| D07 | 453 | D3 | Timing đạt, tiền lệch | — | N |
| D08 | 454 | D23 | Tiền và Timing cùng lệch | — | N |
| D09 | 455 | D3 | SUCCESS và FAILED | — | N |
| D10 | 456 | D3 | Khác tên nhưng cùng nghĩa | — | N |
| D11 | 457 | D3 | Cùng tên nhưng khác nghĩa | — | N |
| D12 | 458 | D3 | Thiếu status | — | N |
| D13 | 459 | D3 | Thiếu phía P | — | N |
| D14 | 460 | D3 | Thiếu phía I | — | N |
| D15 | 461 | D3 | Thiếu reference | — | N |
| D16 | 462 | D3 | Một–nhiều | — | N |
| D17 | 463 | D3 | Nhiều–một | — | N |
| D18 | 464 | D3 | Nhiều–nhiều | — | N |
| D19 | 465 | D34 | Nhập lại nguyên vẹn | — | N |
| D20 | 466 | D234 | Ghi thừa có proof, giữ competition | 11 | D |
| D21 | 467 | D34 | Sự kiện riêng dùng chung mã | — | N |
| D22 | 468 | D3 | Nghi vấn duplicate | — | N |
| D23 | 469 | D3 | Nhập lại thay đổi literal | — | N |
| D24 | 470 | D3 | Khác cơ sở tiền | — | N |
| D25 | 471 | D3 | Literal tiền lỗi | — | N |
| D26 | 472 | D3 | Thiếu mốc thời gian | — | N |
| D27 | 473 | D3 | Hai phiếu phí xung đột | — | N |
| D28 | 474 | D123 | Conflict phí và Timing ngoài độc lập | 21 | D |
| D29 | 475 | D34 | Qua tháng với cặp hợp lệ | — | N |
| D30 | 476 | D234 | Thiếu dữ kiện cấp dòng | — | N |
| D31 | 477 | D234 | Ba dấu hiệu ngoại lệ | — | N |
| D32 | 478 | D234 | Đảo thứ tự, kiểm primary ổn định | — | N |
| D33 | 479–480 | D3 | Hai dòng thiếu căn cứ nhiều chiều | — | N |
| D34 | 481 | D13 | Cả hai thất bại | — | N |
| D35 | 482 | D3 | Tổ hợp chưa mô hình hóa | — | N |
| D36 | 483 | D3 | Status thay đổi theo thời điểm | — | N |
| D37 | 484 | D23 | Hai reason cùng tier | — | N |
| D38 | 485 | D34 | Ngoài phạm vi có proof | — | N |
| D39 | 486 | D3 | Khác sự kiện, chưa thể so Timing | — | N |
| D40 | 487 | D123 | Ngoại lệ độc lập cùng logic lỗi | — | N |
| D41 | 488 | D123 | Mất căn cứ ngoại lệ ở lần đánh giá sau | 23–24 | H |
| D42 | 489 | D13 | Phạm vi chưa rõ, giữ lỗi độc lập | — | N |
| D43 | 490 | D13 | Ngoài phạm vi có xác nhận | — | N |
| D44 | 491 | D13 | Hai FAILED cuối cùng | 37–40 | D |
| D45 | 492 | D13 | Hai PENDING | 37–40 | D |
| D46 | 493 | D13 | Hai raw refunded thiếu authority | — | N |
| D47 | 494–495 | D34 | Hai mã rỗng, giữ hai dòng | — | N |
| D48 | 496–497 | D34 | Tranh chấp tư cách thành viên | — | N |
| D49 | 498 | D34 | Ba lần nhận nguyên vẹn | — | N |
| D50 | 499 | D234 | Một Unit có ba dấu hiệu | — | N |
| D51 | 500 | D3 | Cùng raw khác thời hiệu | 34 | D |
| D52 | 501–502 | D134 | Hai trị số bằng nhau, kiểm hai basis | — | N |
| D53 | 503 | D13 | Cùng CANCELLED có phạm vi | — | N |
| D54 | 504 | D13 | Success và raw hoàn tiền | — | N |
| D55 | 505 | D13 | Raw success có authority phù hợp | — | N |
| D56 | 506–523 | D13 | 18 tổ hợp trạng thái bổ sung | 37–40 | L |
| D57 | 524 | D234 | Một mã tại hai vị trí cùng nhóm | 41 | D |
| D58 | 525 | D13 | Residual giả định zero, thiếu phiếu | — | N |
| D59 | 526–527 | D13 | Hai phiên bản trạng thái tại T | 35–36 | H |
| D60 | 528–529 | D34 | Phân hoạch trước và sau L | 13–14 | H |
| D61 | 530 | D123 | Thiếu chính sách đối chiếu hủy | 37–40 | L |
| D62 | 429 | D3 | Cùng gốc nhưng literal tiền thay đổi | 10 | D |

### 09.7. Family E

<a id="uat-e"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| E01 | 884 | E1 | Phân bố năm outcome | — | N |
| E02 | 885 | E1 | Tỷ lệ khớp trực tiếp | — | N |
| E03 | 886 | E1 | Giữ S và F riêng | — | N |
| E04 | 887 | E1 | So ba định nghĩa A/B/C | — | N |
| E05 | 861 | E12 | Một X có nhiều mã, tách primary | — | N |
| E06 | 862 | E12 | Tỷ lệ X, U và tập rà | — | N |
| E07 | 890 | E1 | O có chứng từ, loại đúng mẫu | — | N |
| E08 | 891 | E1 | Q và U trong I khác nhau | — | N |
| E09 | 892 | E1 | Mẫu rỗng dù kỳ có dữ liệu | — | N |
| E10 | 893 | E1 | Tử bằng zero trên mẫu dương | — | N |
| E11 | 894 | E14 | Kỳ rỗng đã xác minh | 44 | D |
| E12 | 895 | E1 | Nhập lại nguyên vẹn và tổng nguồn | — | N |
| E13 | 896 | E1 | Trùng thực sự, còn competition | — | N |
| E14 | 897 | E1 | Đếm nhóm cạnh tranh theo Unit | — | N |
| E15 | 898 | E1 | Một thành viên thuộc đúng partition | — | N |
| E16 | 863 | E2 | Một mã, hai vị trí | — | N |
| E17 | 864 | E2 | Một Unit thuộc ba nhóm mã | — | N |
| E18 | 865 | E2 | Primary khác outcome basis | — | N |
| E19 | 841 | E3 | Tổng chênh có dấu | — | N |
| E20 | 903 | E3 | Tổng độ lớn từng chênh | — | N |
| E21 | 904 | E3 | Gross/net khác cơ sở | — | N |
| E22 | 905 | E3 | Fee và signed adjustment có proof | — | N |
| E23 | 906 | E3 | Hai chứng từ cùng economic item | — | N |
| E24 | 907 | E3 | Chứng từ phí mâu thuẫn | — | N |
| E25 | 866 | E3 | Residual thiếu căn cứ | — | N |
| E26 | 840 | E3 | Cùng miền, raw sai hoặc thiếu | — | N |
| E27 | 868 | E3 | Hai trị số zero được xác nhận | — | N |
| E28 | 837–838 | E3 | Đã xác nhận khác currency hoặc basis | 18 | L |
| E29 | 912 | E13 | Qua nửa đêm | — | N |
| E30 | 913 | E13 | Qua cuối tháng, giữ kỳ C | — | N |
| E31 | 914 | E13 | Chỉ phía nội bộ, ngày riêng | — | N |
| E32 | 915 | E13 | Chỉ phía đối tác, ngày riêng | — | N |
| E33 | 916 | E14 | Kỳ chưa xác định | — | N |
| E34 | 917 | E14 | Outcome thay đổi theo T | — | N |
| E35 | 918 | E14 | Membership thay đổi | — | N |
| E36 | 919 | E14 | Không cộng hai phiên bản | — | N |
| E37 | 920 | E1 | Exact fraction và rounding | 50–51 | P |
| E38 | 870 | E34 | Tổng, độ lớn, mẫu và trung bình | — | N |
| E39 | 871 | E2 | Reason coverage trong tập rà | — | N |
| E40 | 872 | E1234 | Tái lập Business Summary W | 01 | D |
| E41 | 924 | E3 | Residual trái dấu, phần giải thích | — | N |
| E42 | 925 | E3 | Timing đủ, thiếu và ngoài miền | — | N |
| E43 | 926 | E134 | Thiếu nguồn tại hạn chốt | 45 | D |
| E44 | 927 | E14 | Báo cáo chồng phạm vi và version | 46–49 | L |
| E45 | 928 | E34 | Cùng gốc, tiền raw thay đổi | — | N |
| E46 | 873 | E34 | Miền rỗng và toàn bộ thiếu tiền | — | N |
| E47 | 930 | E34 | Timing hết mẫu đủ | — | N |
| E48 | 931 | E34 | Hai khoản zero có proof | — | N |
| E49 | 851 | E24 | Thiếu reason hợp lệ, P/A/V và alias | 42 | D |
| E50 | 839 | E3 | Chưa có M xác nhận basis | 16 | D |
| E51 | 852–853 | E2 | Thiếu primary ở x,u và phân xử | 43 | L |

### 09.8. Family F

<a id="uat-f"></a>

| ID | BU | REQ | Test cụ thể | S | Profile |
| --- | --- | --- | --- | --- | --- |
| F01 | 757 | A13 D1 E1 | Tích hợp cặp trực tiếp | — | N |
| F02 | 758 | B134 D1 E13 | Cầu nối phí và điều chỉnh | — | N |
| F03 | 759 | B12 D1 E13 | Hai biên tiền trái dấu | 15 | D |
| F04 | 760 | C123 D1 E1 | Ngoài 48 giờ | 25–28 | D |
| F05 | 761 | B2 C2 D12 E2 | Ba chiều sai độc lập | — | N |
| F06 | 762 | B34 C23 D123 E2 | Conflict không rút Timing độc lập | 21 | D |
| F07 | 763 | B3 D123 E4 | Xem lại evidence và lịch sử | 23–24 | H |
| F08 | 764 | A12 D12 | Thiếu P trong tập rà | 02 | L |
| F09 | 765 | A1234 D1 | Ba nhóm competition | 05–07 | D |
| F10 | 766 | A1234 D13 | Nhập lại nguyên vẹn | 09 | D |
| F11 | 767 | A1234 B4 D13 | Bản nhận sau thay đổi | 10 | D |
| F12 | 768 | A234 D12 | Ghi thừa có chứng cứ | 11 | D |
| F13 | 769 | A1234 D1 | Sự kiện độc lập chung mã | 12 | D |
| F14 | 770 | A123 D12 | Thiếu reference và thiếu H | 04,08 | D |
| F15 | 771 | B14 D1 E3 | Hai loại thiếu căn cứ tiền | 16–17 | D |
| F16 | 772 | D12 | Status chưa thành công và policy gap | 37–40 | D |
| F17 | 773 | D1 E14 | Phạm vi Q/O | — | N |
| F18 | 774 | C134 D1 E34 | Cùng event qua tháng | 29–33 | D |
| F19 | 775 | A34 C4 D134 E14 | Thay đổi phân hoạch theo chứng từ | 13–14 | H |
| F20 | 776 | D234 E2 | Reason, site và cardinality | 41 | D |
| F21 | 777 | B24 D4 E3 | Triệt tiêu signed discrepancy | — | N |
| F22 | 778 | B34 D4 E3 | Residual phần đủ/thiếu | — | N |
| F23 | 779 | C4 D4 E14 | Kỳ rỗng và thiếu nguồn | 44–45 | D |
| F24 | 780 | D4 E14 | Hợp giao và khác version | 46–49 | L |
| F25 | 781 | C3 D4 E1234 | Tái lập W toàn kỳ | 01 | D |

### 09.9. Cross-check theo REQ, scenario và direct fixture

Từ 206 parent khai triển 462 quan hệ UAT–REQ. Đối D46 tại BU493, VA46/48 và R521, E18 tại BU865, VA50–51 và R555, F04 tại BU760, VA42–44,46,50 và R592. D46 có REQ-D-01, E18 loại REQ-E-01 và F04 có REQ-C-03. Các đường qua REQ gồm 1.587 chuỗi tới BR và 4.993 chuỗi tới BDR phân loại, tương ứng 1.078 và 1.808 bộ endpoint phân biệt khi bỏ các nút trung gian.

Khử version theo (parent, scenario) cho 112 cặp. Giữ version cho 119 cặp. Bảng dưới giới hạn nhánh mà fixture thực sự hỗ trợ. Tra khóa chính và group trong [§10.7](#uat-snapshot).

<a id="tr0709"></a>

| Parent | Direct references | Phần được hỗ trợ thực sự |
| --- | --- | --- |
| A13 | S03 | Literal 0012 và 12 |
| A16 | S04 | H bị rút dù cùng literal |
| B21 | S19 | Hai claim cùng IT-027 |
| B26 | S20 | Hai giả thiết Fee, chưa chốt residual |
| C05–07,C25 | S25–28 cho từng parent | EXACT theo thứ tự S25,26,27,28 cho C05,06,07,25. Các cặp còn lại là đối chứng biên trong cùng nhóm |
| C09,C13,C14,C17 | S29–33 cho từng parent | EXACT lần lượt S29,31,32,30. S33 là đối chứng đủ căn cứ |
| D20 | S11 | Ghi thừa được xác nhận, primary M_MULTI |
| D28,F06 | S21 | Timing độc lập khi Fee conflict |
| D41,F07 | S23–24 | Tách trước và sau claim mới |
| D44,D45,D56,D61 | S37–40 cho từng parent | EXACT D44→38, D45→39, D56.PS→37, D61→40 |
| D51 | S34 | Thiếu S-P hợp lệ tại T |
| D57,F20 | S41 | Reason A_VALUE tại hai vị trí |
| D59 | S35–36 | Hai lần đánh giá status |
| D60,F19 | S13–14 | L/X đến sau t0 |
| D62,F11 | S10 | Literal tiền thay đổi, giữ hai phiên bản |
| E11 | S44 | Kỳ rỗng đã xác nhận |
| E28 | S18 | Chỉ nhánh a khác currency. E28.b theo BU838 |
| E37 | S50–51 | S50 ba tỷ lệ 1/3. S51 presentation midpoint. Ca 2/3 của BU920 không được nâng thành assertion frozen mới |
| E40,F25 | S01 | Mốc aggregate W và phần được PACK xác định |
| E43 | S45 | Thiếu P tại T |
| E44,F24 | S46–49 | Hợp, tách và khác bản. Historical subreport còn thiếu |
| E49 | S42 | q thiếu reason hợp lệ, alias u/7 |
| E50 | S16 | Thiếu M, vẫn nằm trong tập cần evidence |
| E51 | S43 | Thiếu primary do stimulus, chưa thực thi |
| F03 | S15 | ±1 VND và hai aggregate |
| F04 | S25–28 | S26 khớp trực tiếp +172801. Các nhánh khác kiểm biên |
| F08 | S02 | Header-only sau rà, historical receipt PARTIAL |
| F09 | S05–07 | Mỗi tỷ lệ cạnh tranh có một view |
| F10 | S09 | Một Candidate từ hai occurrence I |
| F12 | S11 | Ghi thừa có proof riêng |
| F13 | S12 | Hai sự kiện độc lập, chưa có phân bổ P |
| F14 | S04,08 | S08→a, S04→b |
| F15 | S16–17 | Basis chưa biết và cầu nối thiếu chứng từ |
| F16 | S37–40 | S38,39,40 tương ứng ba nhánh BU772. S37 bổ trợ |
| F18 | S29–33 | S33 khớp qua tháng +2 giây. S29–32 bổ trợ negative |
| F23 | S44–45 | Rỗng và thiếu nguồn riêng |

<a id="tr0758"></a>

| Correction | Đối chiếu | Kết quả thiết kế |
| --- | --- | --- |
| D60 | BU415–428,528–529, W193,346 | Hai occurrence P trước L chưa đủ proof, sau L/X nguyên vẹn mới hợp một Candidate |
| D62 | BU429, W190,343 | 100000 và 100001 cùng gốc, không đủ nguyên vẹn, giữ DUP_CHANGED |
| E28 | BU833–838,869 | Hai nhánh khác miền có căn cứ, đủ/thiếu/ngoài = 0/0/2 |
| E50 | BU839, W348 | Chưa xác định basis, 0/1/0. Không loại khỏi tập cần chứng cứ |
| E49 | BU851,874, W372 | q thiếu mã hợp lệ. Không tự tạo reason |
| E51 | BU852–853, W373,394 | Cảnh báo missing primary, giữ membership, phân xử theo DEC-010 |

### 09.10. Missing evidence và future data obligations

154 parent N giữ nguyên NO_DIRECT. BA xác nhận nhánh, owner theo bảng family xác định input cần bổ sung. Chờ PO cho phép fixture, chốt nguồn expected và kiểm tính độc lập trước khi thực hiện. Với profile H, L, P đối lại version, điều kiện thiếu và restriction trước khi so. Dùng EC-G03–11 ở §10.6 và các GAP ở §27.

- A01 có thể tham khảo W/S1 về cơ chế cặp hợp lệ. RTM408 vẫn NO_DIRECT.
- A04 tương tự một phần F14a/SC-02e. Không bổ sung relationship vào RTM.
- B24/B25 có biên tương ứng SC-06. Hai parent vẫn NO_DIRECT.
- F02 có Fee 2.000 và J=+500 theo BU758. Không sử dụng khoản của W hoặc SC-08a thay thế.
- F21 có thể kiểm tính chất triệt tiêu bằng lập luận từ SC-06. Fixture riêng của F21 chưa được đăng ký trực tiếp.

<a id="e10"></a>

## 10. Expected Scope Register

### 10.1. Population và hợp đồng assertion

DS-01, SC-00/v1 đóng băng tại CHG-027. Có 18 raw, 54 variant và 59 snapshot gồm W, 54 bản đầu của variant cùng bốn v2. Chỉ áp dụng W §6 cho selector được chỉ rõ. Mỗi assertion ghép khóa ở dưới với dòng S, locator PACK, grain, trạng thái, comparator, điều kiện, gate, bằng chứng và GAP. Không biến khóa kiểm soát thành giá trị nghiệp vụ mới.

<a id="tr1341"></a>

| Namespace | Grain | Mục đích |
| --- | --- | --- |
| OUT | Snapshot × object × thuộc tính | Giá trị, tập hợp, trạng thái, restriction |
| IN | Snapshot × input selector | Projection, receipt, evidence disposition |
| META | Snapshot × evidence selector × metadata field | Kiểm đúng nguồn, issuer, hiệu lực và version |
| USE | Snapshot × evidence selector × phần claim × purpose | Kiểm nguồn của usage và applicability |
| MEAS | Snapshot × measure × object × attribute | Kiểm eligibility, role, contribution |

Trạng thái mặc định của OUT theo prefix. Bỏ prefix khi lập khóa. Mã oU là một giá trị outcome INCONCLUSIVE được định nghĩa. Với ?delta, oracle đòi giữ đại lượng chưa xác định. Bảng comparator theo thuộc tính ưu tiên hơn mặc định, áp đồng thời khi kiểm cả membership, multiplicity và giá trị. Với IN, META, USE và MEAS, kiểm điều kiện cấu trúc theo Class A/C và đối giá trị Class B chỉ khi có authority cụ thể.

<a id="tr1429"></a>

| Ký hiệu trong register | Expected status | Comparator mặc định | Căn cứ kết luận |
| --- | --- | --- | --- |
| Không có prefix | V — DEFINED_VALUE | X | Giá trị, code hoặc thuộc tính có authority |
| `*` | S — DEFINED_SET | M/N | Đúng identity, membership và multiplicity |
| `-` | A — DEFINED_ABSENCE | A | Không tồn tại giá trị hoặc quan hệ bị loại |
| `?` | I — DEFINED_INCONCLUSIVE | D/A | Oracle quy định phải giữ chưa xác định |
| `!` | R — DEFINED_RESTRICTION | P/A | Đúng điều kiện chặn hoặc hoãn |
| `~` | O — OUT_OF_SCOPE | A/D | Ngoài miền đại lượng |
| `P` tại disposition | PARTIALLY_DEFINED | Theo phần đã freeze | Tách riêng phần có và thiếu căn cứ |
| `U` tại disposition | UNDEFINED | Chưa đủ phép so | Không tạo expected |
| `G` tại readiness | INPUT_GAP | Chưa eligible phần phụ thuộc | Giữ nguyên expected đã có |
| `D` tại decision | PO_DECISION_REQUIRED | Chờ PO | Chưa tự chọn policy |

<a id="tr1448"></a>

| Thuộc tính | Comparator | Evidence cần |
| --- | --- | --- |
| Literal, code, ID | X | Giá trị nguyên văn, type, revision |
| Membership | M | Tập identity hai chiều |
| Occurrence, alias, claim, contribution | N | Multiset, ordinal, multiplicity |
| VND, signed adjustment, Δ, r, Δt | Y | Giá trị chính xác, dấu, đơn vị, basis |
| Absolute | Y-ABS | Giá trị từng phần tử và độ lớn |
| Tử/mẫu, ratio, mean | R | Tử, mẫu, tập thành viên, denominator state |
| Assessment, basis, lineage | D | Selector hai đầu, purpose, rule, version |
| Historical | H | Manifest, predecessor, lịch sử bất biến |
| Restriction/publication | P | Permission, coverage, scope, lý do |
| Post-lock | F | OC12, quyền riêng, bản sao output hợp lệ trong tương lai |

Định danh phiên bản và điều kiện vào dùng chung cho mọi khóa. G0 và G11 luôn đồng thời áp dụng. Không có lần chạy mới. Dùng NOT_RUN, giữ BLOCKED ở phần thiếu. Bất cứ thiếu hụt nào ở §10.6 đều giới hạn kết luận trên nhánh phụ thuộc.

<a id="gates"></a>

| Gate | Snapshot | Readiness | Eligibility và giới hạn |
| --- | --- | --- | --- |
| G0 | Toàn bộ 59 | Có nguồn tài liệu cho kiểm tĩnh | Chỉ kiểm design mapping |
| G1 | S01 | Có manifest và hai raw frozen | Chưa có clean execution được cấp quyền |
| G2 | S02 | PARTIAL | Phần xác minh receipt lịch sử bị chặn bởi REV-003E-09 |
| G3 | S13–14,23–24,35–36,48–49 | Theo đúng version | Không sử dụng claim của tương lai ở t0 |
| G4 | S18 | Có hai currency | DT04 áp dụng khi chưa có mô hình so được |
| G5 | S20,22,29–32 | Có conditional expected | Chỉ dùng outcome/reason có điều kiện khi các chiều còn lại sạch |
| G6 | S43,58,59 | Stimulus chưa thực hiện | Cần actual lock và quyền riêng |
| G7 | S46–49 | Historical subreport GAP | Giữ expected được freeze, chặn phần phụ thuộc subreport |
| G8 | S51 | Presentation-only | Exact fraction có căn cứ. Midpoint policy D |
| G9 | S52–56,59 | Phụ thuộc biên record/byte | Không suy occurrence bên trong opaque region |
| G10 | S57 | Hold có chứng cứ | Không cấp tư cách transaction cho I/2 |
| G11 | Mọi snapshot | KNOWN ORACLE EXPOSURE | Không xác nhận independent clean execution |

### 10.2. Snapshot inventory và projection

<a id="tr0802"></a>

| Key | Ý nghĩa |
| --- | --- |
| DS | DS-01 |
| Scope W | A-12 |
| Scope variant | A-12/SC-xx |
| C | Tháng 12/2026 |
| T | 2026-12-31T23:59:59+07:00 |
| t0 | 2026-12-29T23:59:59+07:00 |
| t1 | T |
| b0 | SC-12b, 01/12/2026 09:30 +07 |
| b1 | SC-12b, 01/12/2026 10:15 +07 |
| Predecessor | Chỉ v2 có predecessor v1 của chính scenario |
| Input identity | Dataset, scenario, side, version, projection, ED disposition và source receipt |
| Raw locator | R L620+n cho S-ID n |
| Design locator | C L2140+n cho S-ID n |
| VO | VO-E-SNP-nnn |
| Assertion key | `Snn.<selector>` theo §10.3–10.7 |

Các dòng lịch sử R L621–679 đều giữ PARTIAL · NOT_RUN theo đúng hai trục của hồ sơ. 59/59 raw projection chỉ là mốc lịch sử. R* của S57 ghi rõ raw hold tương ứng loại R ở C. Trong cột I/P, [] chỉ có header khi PACK xác nhận phát hành, ABS là không có bản. RETB là Results, Exception, Traceability, Summary. K là KPI, V là phạm vi variant, H là lịch sử, F là stimulus sau lock, P là trình bày, R* là raw hold. Hậu tố g chỉ GAP, r chỉ restriction, p cần PO, f chưa có quyền stimulus. Phạm vi không bảo đảm có oracle toàn bộ đầu ra.

<a id="snapshots"></a>

| S | Scenario/version | T / predecessor | Input I/P | W input/expected | Loại | Assertion scope và limitation |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | SC-00/v1 | T/— | 2–10 / 2–10 | 14–52/238–327 | W | RETB, K01–13, W-index |
| 02 | SC-01a/v1 | T/— | 2 / [] | 182/335 | V | R,E,T, receipt g |
| 03 | SC-01b/v1 | T/— | 2 / 5,5 | 183/336 | V | R,E,T, literal identity |
| 04 | SC-02a/v1 | T/— | 2 / 5 | 184/337 | V | R,E,T, thiếu H |
| 05 | SC-02b/v1 | T/— | 2 / 5,5 | 185/338 | V | R,E,T, 1:2 |
| 06 | SC-02c/v1 | T/— | 2,2 / 5 | 186/339 | V | R,E,T, 2:1 |
| 07 | SC-02d/v1 | T/— | 2,2 / 5,5 | 187/340 | V | R,E,T, 2:2 |
| 08 | SC-02e/v1 | T/— | 2 / [] | 188/341 | V | R,E,T, thiếu reference |
| 09 | SC-03a/v1 | T/— | 2,2 / 5 | 189/342 | V | R,T, replay nguyên vẹn |
| 10 | SC-03b/v1 | T/— | 2 / 5,5 | 190/343 | V | R,E,T,B r, changed |
| 11 | SC-04a/v1 | T/— | 2,2 / 5 | 191/344 | V | R,E,T, independent X |
| 12 | SC-04b/v1 | T/— | 2,2 / 5 | 192/345 | V | R,E,T, hai sự kiện |
| 13 | SC-05/v1 | t0/— | 2 / 5,5 | 193/346 | H | R,E,T,K03 trước L |
| 14 | SC-05/v2 | t1/S13 | 2 / 5,5 | 193/346 | H | R,T,K03 sau L/X |
| 15 | SC-06/v1 | T/— | 2,5 / 5,9 | 194/347 | V | R,E,K09 |
| 16 | SC-07a/v1 | T/— | 2 / 5 | 195/348 | V | R,E,K09/13, thiếu M |
| 17 | SC-07b/v1 | T/— | 6 / 4 | 196/349 | V | R,E, residual mở |
| 18 | SC-07c/v1 | T/— | 2 / 5 | 197/350 | V | R,E,B r, khác currency |
| 19 | SC-08a/v1 | T/— | 3 / 8 | 198/351 | V | R,T, Fee/J/r |
| 20 | SC-08b/v1 | T/— | 3 / 8 | 199/352 | V | R,E,T, F conflict |
| 21 | SC-08c/v1 | T/— | 3 / 8 | 200/353 | V | R,E,T, Timing độc lập |
| 22 | SC-08d/v1 | T/— | 3 / 8 | 201/354 | V | R,E,T, J conflict |
| 23 | SC-09/v1 | t0/— | 2 / 5 | 202/355 | H | R,E,T, M1 |
| 24 | SC-09/v2 | t1/S23 | 2 / 5 | 202/355 | H | R,E,T, M1/M2 |
| 25 | SC-10a/v1 | T/— | 2 / 5 | 203/356 | V | R, Timing +172800 |
| 26 | SC-10b/v1 | T/— | 2 / 5 | 204/357 | V | R,E, Timing +172801 |
| 27 | SC-10c/v1 | T/— | 2 / 5 | 205/358 | V | R, Timing −172800 |
| 28 | SC-10d/v1 | T/— | 2 / 5 | 206/359 | V | R,E, Timing −172801 |
| 29 | SC-11a/v1 | T/— | 2 / 5 | 207/360 | V | R,E,T,K12, thiếu zone |
| 30 | SC-11b/v1 | T/— | 2 / 5 | 208/361 | V | R,E,T,K12, thiếu giờ |
| 31 | SC-11c/v1 | T/— | 2 / 5 | 209/362 | V | R,E,T,K12, calendar |
| 32 | SC-11d/v1 | T/— | 2 / 5 | 210/363 | V | R,E,T,K12, event |
| 33 | SC-11e/v1 | T/— | 2 / 5 | 211/364 | V | R,T, ngày và kỳ |
| 34 | SC-12a/v1 | T/— | 2 / 5 | 212/365 | V | R,E, P unknown |
| 35 | SC-12b/v1 | b0/— | 2 / 5 | 213/366 | H | R,E,T, pending |
| 36 | SC-12b/v2 | b1/S35 | 2 / 5 | 213/366 | H | R,T, settled bản mới |
| 37 | SC-12c/v1 | T/— | 2 / 5 | 214/367 | V | R,E, PS có proof B |
| 38 | SC-12d/v1 | T/— | 2 / 5 | 215/368 | V | R,E, FF |
| 39 | SC-12e/v1 | T/— | 2 / 5 | 216/369 | V | R,E, PP |
| 40 | SC-12f/v1 | T/— | 2 / 5 | 217/370 | V | R,E, policy gap |
| 41 | SC-13/v1 | T/— | 2 / 7,8 | 218/371 | V | R,E,T,K07 |
| 42 | SC-14a/v1 | T/— | 4,6,10 / 3,4,10 | 219/372,394 | V | E,T,K07, alias |
| 43 | SC-14b/v1 | T/— | 4,6,10 / 3,4,10 | 220/373,394 | F | E,T,K07 f |
| 44 | SC-15a/v1 | T/— | [] / [] | 221/374 | V | B,K01/03, empty |
| 45 | SC-15b/v1 | T/— | 2 / ABS | 222/375 | V | B,K03/13 r |
| 46 | SC-16a/v1 | T/— | 2,4,6 / 5,3,4 | 223/376 | V | B,K03, overlap g |
| 47 | SC-16b/v1 | T/— | 2,4,6 / 5,3,4 | 224/377 | V | B,K03 r,g |
| 48 | SC-16c/v1 | t0/— | 2,4,6 / 5,3,4 | 225/378 | H | B,T, version g |
| 49 | SC-16c/v2 | t1/S48 | 2,4,6 / 5,3,4 | 225/378 | H | B,T, bản b thay đổi g,r |
| 50 | SC-17a/v1 | T/— | 2,4,6 / 5,3,4 | 226/379,395 | V | B, K03/05/06, display |
| 51 | SC-17b/v1 | T/— | ABS / ABS | 227/380,395 | P | B presentation p |
| 52 | SC-18a/v1 | T/— | 2 / 5 | 228/381,413 | V | T, header thiếu |
| 53 | SC-18b/v1 | T/— | 2 / 5 | 229/382,414 | V | T, header lặp |
| 54 | SC-18c/v1 | T/— | 2 / 5 | 230/383,415 | V | T, width 5 |
| 55 | SC-18d/v1 | T/— | 2 / 5 | 231/384,416 | V | T, width 7 |
| 56 | SC-18e/v1 | T/— | 2 / 5 | 232/385,417 | V | T, opaque |
| 57 | SC-19a/v1 | T/— | 2 / 5 | 233/386,399–407 | R\* | RETB, hold và partial |
| 58 | SC-19b/v1 | T/— | 2 / 7,8 | 234/387,396 | F | T membership f |
| 59 | SC-19c/v1 | T/— | 2 / 7,8 | 235/388,397,418 | F | T ledger/region f |

**Projection theo ordinal** · Mỗi chữ số là dòng cha, A là 10, đọc từ trái sang phải vào view từ dòng 2. Lặp số tạo occurrence riêng. Dấu trừ chỉ bản có header và không có data, dấu chấm chỉ bản không có. S52–56 và S59 mô tả tọa độ trước byte disposition. Không suy record logic từ vùng opaque. ED chỉ dòng W. EV là selector chứng từ còn hiệu lực, IN là tổng tám loại kiểm soát.

<a id="projection"></a>

| S | I | P | W catalog | ED áp dụng | EV | IN |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | 23456789A | 23456789A | 14–51 | Base | 222 | 583 |
| 02 | 2 | - | 182 | 86 | 15 | 48 |
| 03 | 2 | 55 | 183 | 87 | 41 | 114 |
| 04 | 2 | 5 | 184 | 88 | 26 | 79 |
| 05 | 2 | 55 | 185 | 89 | 41 | 116 |
| 06 | 22 | 5 | 186 | 90 | 41 | 116 |
| 07 | 22 | 55 | 187 | 91 | 54 | 153 |
| 08 | 2 | - | 188 | 93 | 15 | 48 |
| 09 | 22 | 5 | 189 | 94 | 41 | 116 |
| 10 | 2 | 55 | 190 | 95–96 | 41 | 118 |
| 11 | 22 | 5 | 191 | 97–98 | 42 | 119 |
| 12 | 22 | 5 | 192 | 92 | 41 | 116 |
| 13 | 2 | 55 | 193 | 99 | 35 | 100 |
| 14 | 2 | 55 | 193 | 100–102 | 41 | 124 |
| 15 | 25 | 59 | 194 | — | 54 | 145 |
| 16 | 2 | 5 | 195 | 103 | 24 | 79 |
| 17 | 6 | 4 | 196 | — | 29 | 84 |
| 18 | 2 | 5 | 197 | 104 | 28 | 81 |
| 19 | 3 | 8 | 198 | 105–107 | 31 | 89 |
| 20 | 3 | 8 | 199 | 108–110 | 31 | 89 |
| 21 | 3 | 8 | 200 | 111–113 | 31 | 89 |
| 22 | 3 | 8 | 201 | 114–116 | 31 | 89 |
| 23 | 2 | 5 | 202 | — | 28 | 79 |
| 24 | 2 | 5 | 202 | 117 | 29 | 82 |
| 25 | 2 | 5 | 203 | — | 28 | 79 |
| 26 | 2 | 5 | 204 | — | 28 | 79 |
| 27 | 2 | 5 | 205 | — | 28 | 79 |
| 28 | 2 | 5 | 206 | — | 28 | 79 |
| 29 | 2 | 5 | 207 | 118 | 26 | 79 |
| 30 | 2 | 5 | 208 | 119–120 | 26 | 83 |
| 31 | 2 | 5 | 209 | 121 | 29 | 82 |
| 32 | 2 | 5 | 210 | 122 | 28 | 81 |
| 33 | 2 | 5 | 211 | — | 28 | 79 |
| 34 | 2 | 5 | 212 | 123–125 | 28 | 84 |
| 35 | 2 | 5 | 213 | 126–127 | 29 | 85 |
| 36 | 2 | 5 | 213 | 128 | 28 | 81 |
| 37 | 2 | 5 | 214 | 129–130 | 29 | 85 |
| 38 | 2 | 5 | 215 | 131 | 28 | 83 |
| 39 | 2 | 5 | 216 | 132 | 28 | 83 |
| 40 | 2 | 5 | 217 | 133–134 | 28 | 83 |
| 41 | 2 | 78 | 218 | 135–137 | 41 | 128 |
| 42 | 46A | 34A | 219 | 144 | 63 | 185 |
| 43 | 46A | 34A | 220 | 145–147 | 61 | 188 |
| 44 | - | - | 221 | 148 | 2 | 15 |
| 45 | 2 | . | 222 | 149 | 14 | 45 |
| 46 | 246 | 534 | 223 | 150–151,156 | 85 | 235 |
| 47 | 246 | 534 | 224 | 152–153 | 84 | 231 |
| 48 | 246 | 534 | 225 | 154–155 | 84 | 231 |
| 49 | 246 | 534 | 225 | 154–155,157–158 | 83 | 232 |
| 50 | 246 | 534 | 226 | — | 82 | 219 |
| 51 | . | . | 227 | — | 0 | 7 |
| 52 | 2 | 5 | 228 | 159–160 | 15 | 75 |
| 53 | 2 | 5 | 229 | 161–162 | 15 | 75 |
| 54 | 2 | 5 | 230 | 163–164 | 15 | 75 |
| 55 | 2 | 5 | 231 | 165–166 | 15 | 75 |
| 56 | 2 | 5 | 232 | 167–168 | 15 | 75 |
| 57 | 2 | 5 | 233 | 169–175 | 22 | 105 |
| 58 | 2 | 78 | 234 | 138–140 | 41 | 128 |
| 59 | 2 | 78 | 235 | 141–143,176 | 41 | 130 |

**Khai triển IN** · Khóa `Snn.IN.<kind>.<selector>`. Dùng dòng S để ghim N. Kiểm side theo receipt và pin theo từng vị trí. Theo W L65–80 áp disposition W L86–176 đúng scenario và version (kể cả *), giữ old trước REMOVE và REPLACE. Tách từng view-key trong một lệnh. CONFLICT thêm /2 song song, KEEP không sinh ADD. Đối evidence item theo key, tách từng locator trước dấu chấm bằng dấu cộng. I2+P2.b là một item với hai locator. S34 và S37 dùng lần lượt W L123–125 và L129–130, đối riêng EV và IN.

<a id="tr1571"></a>

| Kind | Khóa con | Authority | Số khóa |
| --- | --- | --- | --- |
| N | dataset, scenario, version, scope, C, T, predecessor | W14,57,80,82 | 413 |
| side | I hoặc P thực nhận | W18–19,59,65,182–235 | 115 |
| pin | Mỗi view locator → parent locator | W59,76,182–235 | 171 |
| ed | W-line × view-key × operation | W86–176 | 220 |
| old | Mỗi selector bị REMOVE/REPLACE và bản trước | W78–80 | 170 |
| ev | Mỗi phần chứng từ hiện hành | W33–51,65–80,86–176 | 2.237 |
| loc | Evidence selector × từng locator được dẫn | W74,78 | 2.282 |
| part | Literal riêng, review riêng và lần dẫn alias | W40,51,67,144–145 | 1.006 |
| **Tổng** |  |  | **6.614** |

<a id="components"></a>

| S | N | side | pin | ed | old | ev | loc | part | META | USE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | 7 | 2 | 18 | 0 | 0 | 222 | 224 | 110 | 2442 | 313 |
| 02 | 7 | 2 | 1 | 2 | 0 | 15 | 15 | 6 | 165 | 20 |
| 03 | 7 | 2 | 3 | 1 | 1 | 41 | 41 | 18 | 451 | 56 |
| 04 | 7 | 2 | 2 | 2 | 2 | 26 | 26 | 12 | 286 | 36 |
| 05 | 7 | 2 | 3 | 2 | 2 | 41 | 41 | 18 | 451 | 56 |
| 06 | 7 | 2 | 3 | 2 | 2 | 41 | 41 | 18 | 451 | 56 |
| 07 | 7 | 2 | 4 | 4 | 4 | 54 | 54 | 24 | 594 | 74 |
| 08 | 7 | 2 | 1 | 1 | 1 | 15 | 15 | 6 | 165 | 20 |
| 09 | 7 | 2 | 3 | 2 | 2 | 41 | 41 | 18 | 451 | 56 |
| 10 | 7 | 2 | 3 | 3 | 3 | 41 | 41 | 18 | 451 | 56 |
| 11 | 7 | 2 | 3 | 3 | 2 | 42 | 42 | 18 | 462 | 57 |
| 12 | 7 | 2 | 3 | 2 | 2 | 41 | 41 | 18 | 451 | 56 |
| 13 | 7 | 2 | 3 | 6 | 6 | 35 | 35 | 6 | 385 | 40 |
| 14 | 7 | 2 | 3 | 6 | 6 | 41 | 41 | 18 | 451 | 56 |
| 15 | 7 | 2 | 4 | 0 | 0 | 54 | 54 | 24 | 594 | 74 |
| 16 | 7 | 2 | 2 | 4 | 4 | 24 | 24 | 12 | 264 | 34 |
| 17 | 7 | 2 | 2 | 0 | 0 | 29 | 30 | 14 | 319 | 40 |
| 18 | 7 | 2 | 2 | 1 | 1 | 28 | 28 | 12 | 308 | 38 |
| 19 | 7 | 2 | 2 | 3 | 1 | 31 | 31 | 12 | 341 | 41 |
| 20 | 7 | 2 | 2 | 3 | 1 | 31 | 31 | 12 | 341 | 41 |
| 21 | 7 | 2 | 2 | 3 | 1 | 31 | 31 | 12 | 341 | 41 |
| 22 | 7 | 2 | 2 | 3 | 1 | 31 | 31 | 12 | 341 | 41 |
| 23 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 24 | 7 | 2 | 2 | 1 | 0 | 29 | 29 | 12 | 319 | 39 |
| 25 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 26 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 27 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 28 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 29 | 7 | 2 | 2 | 2 | 2 | 26 | 26 | 12 | 286 | 36 |
| 30 | 7 | 2 | 2 | 4 | 4 | 26 | 26 | 12 | 286 | 36 |
| 31 | 7 | 2 | 2 | 1 | 0 | 29 | 29 | 12 | 319 | 39 |
| 32 | 7 | 2 | 2 | 1 | 1 | 28 | 28 | 12 | 308 | 38 |
| 33 | 7 | 2 | 2 | 0 | 0 | 28 | 28 | 12 | 308 | 38 |
| 34 | 7 | 2 | 2 | 3 | 2 | 28 | 28 | 12 | 308 | 38 |
| 35 | 7 | 2 | 2 | 2 | 1 | 29 | 30 | 12 | 319 | 39 |
| 36 | 7 | 2 | 2 | 1 | 1 | 28 | 28 | 12 | 308 | 38 |
| 37 | 7 | 2 | 2 | 2 | 1 | 29 | 30 | 12 | 319 | 39 |
| 38 | 7 | 2 | 2 | 2 | 2 | 28 | 28 | 12 | 308 | 38 |
| 39 | 7 | 2 | 2 | 2 | 2 | 28 | 28 | 12 | 308 | 38 |
| 40 | 7 | 2 | 2 | 2 | 2 | 28 | 28 | 12 | 308 | 38 |
| 41 | 7 | 2 | 3 | 8 | 8 | 41 | 41 | 18 | 451 | 56 |
| 42 | 7 | 2 | 6 | 1 | 0 | 63 | 66 | 40 | 693 | 95 |
| 43 | 7 | 2 | 6 | 5 | 3 | 61 | 64 | 40 | 671 | 93 |
| 44 | 7 | 2 | 0 | 2 | 0 | 2 | 2 | 0 | 22 | 2 |
| 45 | 7 | 1 | 1 | 1 | 1 | 14 | 14 | 6 | 154 | 19 |
| 46 | 7 | 2 | 6 | 3 | 0 | 85 | 94 | 38 | 935 | 116 |
| 47 | 7 | 2 | 6 | 2 | 0 | 84 | 92 | 38 | 924 | 115 |
| 48 | 7 | 2 | 6 | 2 | 0 | 84 | 92 | 38 | 924 | 115 |
| 49 | 7 | 2 | 6 | 4 | 2 | 83 | 90 | 38 | 913 | 114 |
| 50 | 7 | 2 | 6 | 0 | 0 | 82 | 84 | 38 | 902 | 113 |
| 51 | 7 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 52 | 7 | 2 | 2 | 14 | 14 | 15 | 15 | 6 | 165 | 20 |
| 53 | 7 | 2 | 2 | 14 | 14 | 15 | 15 | 6 | 165 | 20 |
| 54 | 7 | 2 | 2 | 14 | 14 | 15 | 15 | 6 | 165 | 20 |
| 55 | 7 | 2 | 2 | 14 | 14 | 15 | 15 | 6 | 165 | 20 |
| 56 | 7 | 2 | 2 | 14 | 14 | 15 | 15 | 6 | 165 | 20 |
| 57 | 7 | 2 | 2 | 29 | 9 | 22 | 22 | 12 | 242 | 32 |
| 58 | 7 | 2 | 3 | 8 | 8 | 41 | 41 | 18 | 451 | 56 |
| 59 | 7 | 2 | 3 | 9 | 9 | 41 | 41 | 18 | 451 | 56 |

Dòng cha 2–9 có h, g, l, x, detail, cur, dir, basis, model, clock, zone, prec, s. Dòng 10 chỉ có g, l, scope. Áp các nhánh bổ sung dưới đây rồi đối từng operation. 2.319 mục ban đầu trừ 109 REMOVE, cộng 22 ADD và 5 CONFLICT thành 2.237 EV. 61 REPLACE giữ số lượng hiện hành nhưng bảo toàn cả bản trước.

<a id="tr1607"></a>

| Selector | Điều kiện tạo khóa tham chiếu | W |
| --- | --- | --- |
| I.rc | Có nguồn I thực nhận | 37,65 |
| P.rc | Có nguồn P thực nhận | 37,65 |
| fee, j | P cha 7 hoặc 8 | 47–48,72 |
| b | Cùng có I cha 4 và P cha 3 | 46,74 |
| review | Cùng có I cha 6 và P cha 4 | 51,74 |
| alias | Đúng view-key trong ED | 144–145 |
| note | Đúng view-key trong ED | 121,125,147 |
| hold | I2 của S57 | 170 |
| a, bscope | Đúng snapshot S46–49 | 150–155 |
| cross | S46 | 156 |

<a id="tr1624"></a>

| Operation | Số tác động theo snap/version/key |
| --- | --- |
| KEEP tường minh | 23 |
| ADD | 22 |
| REMOVE | 109 |
| REPLACE | 61 |
| CONFLICT | 5 |
| **Tổng** | **220** |

<a id="tr1652"></a>

| S | Selector gốc | Selector song song | W |
| --- | --- | --- | --- |
| 11 | I2.s | I2.s/2 | 98 |
| 20 | P2.fa | P2.fa/2 | 110 |
| 21 | P2.fa | P2.fa/2 | 113 |
| 22 | P2.ja | P2.ja/2 | 116 |
| 24 | P2.basis | P2.basis/2 | 117 |

**META và USE** · Với mỗi EV khai triển `Snn.META.<evidence-key>.<field>` theo 11 trường sourceKey, viewKey, side, issuer, owner, scope, version, validFrom, validTo, available, text (W L33,65–80 và ED). Kiểm nguồn, thời điểm có thể dùng và hiệu lực độc lập. Không kế thừa issuer cũ cho claim thay thế. 24.607 khóa bao gồm cả kiểm tình trạng chưa biết.

Mỗi l tách transaction_id, reference_id, amount, currency, status và transaction_time. Mỗi review tách fee và J. Mỗi alias tách ref1 và ref2. Các selector khác dùng chính phần tên sau dấu chấm, bỏ /2 ở tên loại nhưng giữ /2 trong identity EV. Gắn purpose theo bảng để tạo `Snn.USE.<evidence-key>.<claim-part>.<purpose>`. Tổng 1.006 part và 3.068 USE. Mỗi usage cần snapshot, document/version, item, claim, input_h, input_attr, purpose, target_h, target_attr, edge_no, rule_key, mapping_key, applicability và state. Đối B L1484–1506,1526–1533. Chưa xác định toàn bộ endpoint runtime.

<a id="tr1713"></a>

| Phần khai triển | Số khóa |
| --- | --- |
| 164 selector l × 6 literal | 984 |
| 9 review × 2 phần | 18 |
| 2 alias × 2 lần dẫn | 4 |
| **Tổng** | **1.006** |

<a id="tr1724"></a>

| Claim/input selector | Purpose | Số khóa |
| --- | --- | --- |
| l từng literal | integrity | 984 |
| g | original | 164 |
| cur | currency | 160 |
| detail | classification | 159 |
| dir | direction | 159 |
| prec | precision | 159 |
| s và s/2 | status | 159 |
| h | system | 158 |
| basis và basis/2 | basis | 158 |
| clock | eventType | 158 |
| x | event | 157 |
| model | model | 157 |
| zone | offset | 155 |
| rc | receipt | 115 |
| review từng phần | gap | 18 |
| fee/fa/fb/fa/2 | fee | 9 |
| b | incompatibility | 9 |
| scope | scope | 6 |
| j | zeroProof | 5 |
| alias từng reference | citation | 4 |
| a | reportA | 4 |
| bscope | reportB | 4 |
| note | limitation | 3 |
| ja và ja/2 | adjustment | 2 |
| cross | overlap | 1 |
| hold | allocation | 1 |
| **Tổng** |  | **3.068** |

### 10.3. SC-00/W assertion scope

Nguồn W L238–327. Đếm selector gốc bằng tích số dòng với số thuộc tính phân cách bằng dấu phẩy cho từng nhóm. Mỗi KPI có danh sách riêng. Đây là 414 tham chiếu trước phân rã. Theo R1 §4.2, số đích đầu tiên phân biệt là 406 do hai nhánh phía vắng của Q1/O1 và sáu start cùng dùng đích. Giữ từng tham chiếu, không xóa trùng theo đích. Đối membership theo W L249–258 và trạng thái theo W L262–273, kể cả từng occurrence, nhánh vắng và điều kiện chặn.

<a id="tr01002"></a>

| Group | W locator | Object/grain | Attribute selectors | Comparator |
| --- | --- | --- | --- | --- |
| M | 249–258 | Unit | Iocc, Ig, Pocc, Pg, members, type, scope | M,N,D,A |
| R | 262–271 | Unit | match, dup, statusI, statusP, amount, fees, timing, dt, outcome, basis | X,D,I/O theo ô |
| D | 262–269, bổ sung 273 | Cặp | literalI, literalP, dtSigned, inWindow | X,Y |
| A | 262–265,268 | Cặp trực tiếp | delta | Y |
| F | 266–267,269 | Cặp cầu nối | fee, J, net, residual | Y,D,I |
| E | 281–285 | Unit × reason/site | unit, code, site, role, strength, path, review | X,M,N,D |
| V | 291–292 | Population × mã | primary, any, sites, sumP, sumA, sumV, missing | M,N,X |
| T | 300–305 | Loại đường truy | start, forward, reverse | D,N |
| L | 296 | Raw ledger | headers, assigned, hold, overlap, union, opaque, owners | M,N,A |
| B | 311 | Business population | S, F, X, Ui, Q, O, I, Omega, L, D, N, receipts | M,N |
| K1 | 315 | KPI-01 | omega,i,q,o,s,f,x,ui,uq,outside,pair,group,single,scope,coverage | M,X |
| K2 | 316 | KPI-02 | num,den,ratio,coverage | M,R |
| K3 | 317 | KPI-03 | num,den,ratio,coverage,receipts | M,R,P |
| K4 | 318 | KPI-04 | num,den,ratio,coverage,outside | M,R |
| K5 | 319 | KPI-05 | num,den,ratio,coverage | M,R |
| K6 | 320 | KPI-06 | num,den,ratio,num2,den2,ratio2,q,coverage1,coverage2 | M,R |
| K7 | 321 | KPI-07 | confirmed,review,cov1,cov2 | M,N,R |
| K8 | 322 | KPI-08 | obsI,obsPG,obsPN,verI,verPG,verPN,sumOI,sumOPG,sumOPN,sumVI,sumVPG,sumVPN,covI,covPG,covPN,bad,batch | M,N,Y,R |
| K9 | 323 | KPI-09 | members,deltas,signed,abs,enough,miss,outside,cov | M,Y,R |
| K10 | 324 | KPI-10 | feeItems,feeAmounts,feeTotal,Jproof,Jtotal,Jcount,feeCov,jCov,miss,outside | M,N,Y,R |
| K11 | 325 | KPI-11 | members,residuals,signed,abs,full,partial,unexplained,insufficient,miss,cov | M,Y,R |
| K12 | 326 | KPI-12 | members,signedEach,in,out,missing,H,signed,abs,mean,meanAbs,maxAbs | M,Y,R |
| K13 | 327 | KPI-13 | delta,fee,J,r,timing,receipt,publication | M,R,P |

<a id="tr01034"></a>

| Unit | W | I/P occurrence | Candidate membership | Scope |
| --- | --- | --- | --- | --- |
| S1 | 249 | I2/P5 | CI2,CP5 | I |
| S2 | 250 | I5/P9 | CI5,CP9 | I |
| S3 | 251 | I7/P2 | CI7,CP2 | I |
| S4 | 252 | I9/P6 | CI9,CP6 | I |
| F1 | 253 | I3/P8 | CI3,CP8 | I |
| F2 | 254 | I8/P7 | CI8,CP7 | I |
| X1 | 255 | I4/P3 | CI4,CP3 | I |
| U1 | 256 | I6/P4 | CI6,CP4 | I |
| Q1 | 257 | I10/— | ∅ | Q |
| O1 | 258 | —/P10 | ∅ | O |

<a id="tr01053"></a>

| Unit | W | Selector có authority | Giới hạn |
| --- | --- | --- | --- |
| S1 | 262 | Sáu chiều, DT06, S | Fee bridge ngoài miền |
| S2 | 263 | Sáu chiều, DT06, S | Đúng member riêng |
| S3 | 264 | Sáu chiều, DT06, S | Đúng member riêng |
| S4 | 265 | Sáu chiều, DT06, S | Đúng member riêng |
| F1 | 266 | DT05, F, Fee/J/net/r | Δ trực tiếp ngoài miền |
| F2 | 267 | DT05, F, Fee/J/net/r | Không nhân item theo chứng từ |
| X1 | 268 | DT03, X, status/amount/timing | Ba căn cứ độc lập |
| U1 | 269 | DT04, U, thiếu F/J | Net và r giữ inconclusive |
| Q1 | 270 | DT01, U, scope chưa rõ | Không tự ghép |
| O1 | 271 | DT02, OUT_OF_SCOPE | Không cộng lô vào giao dịch |

<a id="tr01070"></a>

| W | Unit | Code | Role | Source selector |
| --- | --- | --- | --- | --- |
| 281 | X1 | S_DIFF | Primary | Status I4/P3 và authority B |
| 282 | X1 | A_DIFF | Additional | Amount I4/P3 |
| 283 | X1 | T_OUT | Additional | Timestamp I4/P3 |
| 284 | U1 | F_MISSING | Primary | EV-081/r.1, I6/P4 |
| 285 | Q1 | A_VALUE | Primary | I10.amount |

Quy ước riêng trong W, tách I là tập Unit trong phạm vi với I là nguồn trong locator I2–I10. Z là tập vị trí, x trong công thức đường truy là Unit tương ứng.

```
Ω = S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1
S = S1 S2 S3 S4
F = F1 F2
X = X1
Ui = U1
Q = Q1
O = O1
I = S1 S2 S3 S4 F1 F2 X1 U1
L = S1 S2 S3 S4 F1 F2 X1 U1
D = S1 S2 S3 S4 X1
N = F1 F2 U1
Z = I2 I3 I4 I5 I6 I7 I8 I9 I10
    P2 P3 P4 P5 P6 P7 P8 P9 P10
```

**Unit, assessment và exception** · Ω gồm 10 Unit. L là tám cặp. D là miền trực tiếp và N là miền cần cầu nối. Đọc từng dòng theo W, không suy cặp cho Q1 hoặc O1. Mỗi site giữ code, role và chứng từ riêng. P đếm Unit mang primary, A đếm Unit có mã bất kể vai trò, V đếm site theo grain được quy định. Giữ riêng Confirmed C và Review R.

<a id="tr1787"></a>

| Unit | I | P | W membership | W assessment | Population |
| --- | --- | --- | --- | --- | --- |
| S1 | I2 | P5 | 249 | 262 | S,I,L,D |
| S2 | I5 | P9 | 250 | 263 | S,I,L,D |
| S3 | I7 | P2 | 251 | 264 | S,I,L,D |
| S4 | I9 | P6 | 252 | 265 | S,I,L,D |
| F1 | I3 | P8 | 253 | 266 | F,I,L,N |
| F2 | I8 | P7 | 254 | 267 | F,I,L,N |
| X1 | I4 | P3 | 255 | 268 | X,I,L,D |
| U1 | I6 | P4 | 256 | 269 | Ui,I,L,N |
| Q1 | I10 | — | 257 | 270 | Q |
| O1 | — | P10 | 258 | 271 | O |

<a id="tr1824"></a>

| Object | Attribute độc lập | W | Số khóa |
| --- | --- | --- | --- |
| Ω | type, scope | 249–258 | 20 |
| Từng Unit × từng occurrence hiện diện | occ, original | 249–258 | 36 |
| Từng occurrence của L | `*candidate` | 245,249–256 | 16 |
| I10 và P10 | `-candidate` | 245,257–258 | 2 |
| Q1, O1 | `-otherSide`, `-member` | 257–258 | 4 |
| **Tổng** |  |  | **78** |

<a id="tr1841"></a>

| Object | Attribute | W | Số |
| --- | --- | --- | --- |
| Ω | match, dup, status, amount, fees, timing, dt, outcome, basis | 262–271 | 90 |
| L | H, gI, gP, Lcheck, Xcheck, statusI, statusP, basisI, basisP | 262–269 | 72 |
| Q1,O1 | rawStatus, pairStatus, delta, missingReason | 270–273 | 8 |
| X1 | B, basisStatus, basisAmount, basisTime | 268,273 | 4 |
| U1 | observedDiff, `!inferFee` | 273 | 2 |
| Q1 | invalidAmount, `?nature` | 270 | 2 |
| O1 | batchAmount, batchProof | 271 | 2 |

<a id="tr1872"></a>

| Object | Attribute | Status | W |
| --- | --- | --- | --- |
| S1 | delta | V | 262 |
| S2 | delta | V | 263 |
| S3 | delta | V | 264 |
| S4 | delta | V | 265 |
| X1 | delta | V | 268 |
| F1 | delta | O | 266 |
| F2 | delta | O | 267 |
| U1 | delta | O | 269 |

<a id="tr1885"></a>

| Object | Attribute | Status | W |
| --- | --- | --- | --- |
| F1 | fee, J, net, residual | V,V,V,V | 266,273 |
| F2 | fee, J, net, residual | V,V,V,V | 267,273 |
| U1 | fee, J, net, residual | I,I,I,I | 269,273 |

<a id="tr1897"></a>

| W | Object | Site | Role | Evidence path selectors |
| --- | --- | --- | --- | --- |
| 281 | X1.S_DIFF | check-status | Primary | I4.status, P3.status, I4.s, P3.s, I4+P3.b |
| 282 | X1.A_DIFF | check-amount | Additional | I4.amount, P3.amount, I4.m, P3.m |
| 283 | X1.T_OUT | check-time | Additional | I4.transaction_time, P3.transaction_time, I4.t, P3.t |
| 284 | U1.F_MISSING | EV-081/r.1 | Primary | I6, P4, I6.m, P4.m, I6+P4.review |
| 285 | Q1.A_VALUE | I10.amount | Primary | I10.amount, I10.g, I10.scope |

<a id="tr1927"></a>

| Reason code | Confirmed P/A/V | Review P/A/V |
| --- | --- | --- |
| M_REF | 0/0/0 | 0/0/0 |
| M_NO_P | 0/0/0 | 0/0/0 |
| M_NO_I | 0/0/0 | 0/0/0 |
| M_KEY | 0/0/0 | 0/0/0 |
| M_MULTI | 0/0/0 | 0/0/0 |
| DUP_TRUE | 0/0/0 | 0/0/0 |
| DUP_SUSPECT | 0/0/0 | 0/0/0 |
| DUP_CHANGED | 0/0/0 | 0/0/0 |
| A_DIFF | 0/1/1 | 0/1/1 |
| A_BASIS | 0/0/0 | 0/0/0 |
| A_VALUE | 0/0/0 | 1/1/1 |
| F_PART | 0/0/0 | 0/0/0 |
| F_UNEXP | 0/0/0 | 0/0/0 |
| F_MISSING | 0/0/0 | 1/1/1 |
| E_CONFLICT | 0/0/0 | 0/0/0 |
| T_OUT | 0/1/1 | 0/1/1 |
| T_DATA | 0/0/0 | 0/0/0 |
| S_DIFF | 1/1/1 | 1/1/1 |
| S_NONFINAL | 0/0/0 | 0/0/0 |
| S_UNKNOWN | 0/0/0 | 0/0/0 |
| MODEL_GAP | 0/0/0 | 0/0/0 |

<a id="tr1955"></a>

| Population | Code | P member | A member | V site |
| --- | --- | --- | --- | --- |
| C | S_DIFF | X1 | X1 | check-status |
| C | A_DIFF | — | X1 | check-amount |
| C | T_OUT | — | X1 | check-time |
| R | S_DIFF | X1 | X1 | check-status |
| R | A_DIFF | — | X1 | check-amount |
| R | T_OUT | — | X1 | check-time |
| R | F_MISSING | U1 | U1 | EV-081/r.1 |
| R | A_VALUE | Q1 | Q1 | I10.amount |

<a id="tr1980"></a>

| Object | Attribute | W | Khóa |
| --- | --- | --- | --- |
| I1,P1 | header | 296 | 2 |
| Z | union, branch, unit | 296 | 54 |
| I2–9,P2–9 | candidate | 296 | 16 |
| I10,P10 | owner, evidence | 296 | 4 |
| book | assignedCount, holdCount, rawCount, `-overlap`, `-opaque`, `-selfOutcome` | 296 | 6 |
| L | once | 296 | 8 |
| Q1 | openKind, openAmount | 296 | 2 |
| O1 | separate | 296 | 1 |
| **Tổng** |  |  | **93** |

<a id="tr1998"></a>

| Object | Attribute | W | Khóa |
| --- | --- | --- | --- |
| Ω | omega, scopePart, outcomePart | 311 | 30 |
| I | member | 311 | 8 |
| L | member | 311 | 8 |
| D | member | 311 | 5 |
| N | member | 311 | 3 |
| I-source,P-source | expected, received | 311 | 4 |
| scope | num, den | 311 | 2 |
| **Tổng** |  |  | **60** |

<a id="tr11022"></a>

| W | Tập input selector | Target selector | Cạnh | Hai hướng |
| --- | --- | --- | --- | --- |
| 300 | I/P × header,rc,digest | coverage | 6 | 12 |
| 300 | scope,C,T,version | snapshot | 4 | 8 |
| 301 | Z × transaction_id,g,l | x.origin | 54 | 108 |
| 301 | 16 locator của L × reference_id,h,x | x.match | 48 | 96 |
| 302 | 16 locator của L × amount,currency,detail,cur,dir,basis,model | x.amount | 112 | 224 |
| 302 | P8,P7 × fee,j | F1/F2.fee hoặc j | 4 | 8 |
| 303 | 16 locator của L × status,s | x.status | 32 | 64 |
| 303 | I4+P3.b | X1.status | 1 | 2 |
| 304 | 16 locator của L × transaction_time,clock,zone,prec | x.timing | 64 | 128 |
| 305 | I10.scope | Q1.scope | 1 | 2 |
| 305 | P10.scope | O1.scope | 1 | 2 |
| 305 | I10.amount | Q1.amount | 1 | 2 |
| 305 | I6+P4.review\.fee | U1.fee | 1 | 2 |
| 305 | I6+P4.review\.J | U1.J | 1 | 2 |
| **Tổng** |  |  | **330** | **660** |

Theo W L287, giữ kiểm absence cho 16 mã không xuất hiện và phân biệt số đếm bằng 0 với số chưa biết. Khi OUT có tiền tố V, C/R sau V chỉ Confirmed/Review. Vm liên kết từng code với member và site trong bảng trên. Epath giữ từng bước chứng từ. T300–305 gồm cả đường thuận và ngược cho 330 cạnh.

**KPI và thành viên** · K1–K13 theo W L315–327. K6a và K6b có mẫu khác nhau. K8 tách observed o, verified v, phía I/P và gross/net G/N. K10 đối giao dịch, từng item, từng claim, quyền dùng và contribution. J0 là proof không phát sinh item. Không tạo khoản 0 để cân tổng.

<a id="tr11050"></a>

| KPI | W | Expanded keys |
| --- | --- | --- |
| KPI-01 | 315 | 36 |
| KPI-02 | 316 | 36 |
| KPI-03 | 317 | 38 |
| KPI-04 | 318 | 36 |
| KPI-05 | 319 | 36 |
| KPI-06 | 320 | 74 |
| KPI-07 | 321 | 6 |
| KPI-08 | 322 | 338 |
| KPI-09 | 323 | 37 |
| KPI-10 | 324 | 77 |
| KPI-11 | 325 | 41 |
| KPI-12 | 326 | 64 |
| KPI-13 | 327 | 175 |
| **Tổng** |  | **994** |

<a id="tr11094"></a>

| Measure | Tử số member | Mẫu số member | Ngoài mẫu | W |
| --- | --- | --- | --- | --- |
| K2 | S1–S4 | L | Q1,O1 | 316 |
| K3 | S1–S4,F1,F2 | L | Q1,O1 | 317 |
| K4 | S1–S4,F1,F2 | S1–S4,F1,F2,X1 | U1,Q1,O1 | 318 |
| K5 | X1 | L | Q1,O1 | 319 |
| K6a | U1 | L | Q1,O1 | 320 |
| K6b | U1,Q1 | Ω | ∅ | 320 |

<a id="tr11127"></a>

| Member | Unit | Source Original locator | Basis | Observed | Verified |
| --- | --- | --- | --- | --- | --- |
| I2 | S1 | W249.I | IG | OIG | VIG |
| I3 | F1 | W253.I | IG | OIG | VIG |
| I4 | X1 | W255.I | IG | OIG | VIG |
| I5 | S2 | W250.I | IG | OIG | VIG |
| I6 | U1 | W256.I | IG | OIG | VIG |
| I7 | S3 | W251.I | IG | OIG | VIG |
| I8 | F2 | W254.I | IG | OIG | VIG |
| I9 | S4 | W252.I | IG | OIG | VIG |
| P2 | S3 | W251.P | PG | OPG | VPG |
| P3 | X1 | W255.P | PG | OPG | VPG |
| P5 | S1 | W249.P | PG | OPG | VPG |
| P6 | S4 | W252.P | PG | OPG | VPG |
| P9 | S2 | W250.P | PG | OPG | VPG |
| P4 | U1 | W256.P | PN | OPN | VPN |
| P7 | F2 | W254.P | PN | OPN | VPN |
| P8 | F1 | W253.P | PN | OPN | VPN |

<a id="tr11172"></a>

| Measure | Member | Member attributes | Proof | Aggregate và coverage | Tổng |
| --- | --- | --- | --- | --- | --- |
| OIG | 8 | 64 | 0 | 1 | 65 |
| OPG | 5 | 40 | 0 | 1 | 41 |
| OPN | 3 | 24 | 0 | 1 | 25 |
| VIG | 8 | 64 | 32 | 3 | 99 |
| VPG | 5 | 40 | 20 | 3 | 63 |
| VPN | 3 | 24 | 12 | 3 | 39 |
| I10 | 1 | 3 | — | — | 3 |
| P10 | 1 | 3 | — | — | 3 |
| **Tổng** |  |  |  |  | **338** |

<a id="tr11190"></a>

| Measure | Member count | W322 reference |
| --- | --- | --- |
| OIG | 8 | 800005 VND |
| OPG | 5 | 500000 VND |
| OPN | 3 | 297500 VND |
| VIG | 8 | 800005 VND |
| VPG | 5 | 500000 VND |
| VPN | 3 | 297500 VND |

<a id="tr11209"></a>

| Member | Selector riêng |
| --- | --- |
| S1 | member, delta, abs, contribution |
| S2 | member, delta, abs, contribution |
| S3 | member, delta, abs, contribution |
| S4 | member, delta, abs, contribution |
| X1 | member, delta, abs, contribution |

<a id="tr11233"></a>

| Unit | Transaction | Economic item | Fee proof | J proof | Disposition |
| --- | --- | --- | --- | --- | --- |
| F1 | 5738 | IT-027 | EV-040/f.1 | EV-042/j.1 | Fee đủ, J0 có proof |
| F2 | 7185 | IT-084 | EV-041/f.1 | EV-043/j.1 | Fee đủ, J0 có proof |
| U1 | 0397 | Chưa xác định | EV-081/r.1, phần Fee | EV-081/r.1, phần J | I đối với cả hai |
| S1–S4,X1,Q1,O1 | Theo từng Unit | — | — | — | O đối với measure này |

<a id="tr11242"></a>

| Object | Attribute riêng | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| aggregate | total, unknownMissingCount | 2 |
| U1 | proof, infer | 2 |
| F1,F2 | source, proof, transaction, covered | 8 |
| IT-027, IT-084 | item, amount, unit, currency, deduction, contribution, multiplicity | 14 |
| **Tổng Fee** |  | **41** |

<a id="tr11254"></a>

| Object | Attribute riêng | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| aggregate | total, unknownMissingCount | 2 |
| U1 | proof, infer | 2 |
| F1,F2 | source, proof, transaction, covered | 8 |
| F1,F2 | J0, count, `-item`, `-itemContribution` | 8 |
| aggregate | count | 1 |
| **Tổng Adjustment** |  | **36** |

<a id="tr11275"></a>

| S | Transaction/item | Claim selectors | Kiểm độc lập |
| --- | --- | --- | --- |
| 01 | IT-027 | P8.fee | Một contribution |
| 01 | IT-084 | P7.fee | Một contribution |
| 01 | 5738 J0 | P8.j | Proof và absence item |
| 01 | 7185 J0 | P7.j | Proof và absence item |
| 19 | IT-027 | P2.fa, P2.fb | Hai claim cùng khoản |
| 19 | 5738 J0 | P2.j | Giữ proof |
| 20 | IT-027 | P2.fa, P2.fa/2 | Hai giá trị tranh chấp |
| 20 | 5738 J0 | P2.j | Không mất proof vì tranh chấp Fee |
| 21 | IT-027 | P2.fa, P2.fa/2 | Fee/r mở |
| 21 | 5738 J0 | P2.j | Tách khỏi Timing |
| 22 | IT-027 | P2.fee | Phần Fee đủ |
| 22 | JT-201 | P2.ja, P2.ja/2 | Hai claim khác dấu, cùng item |

<a id="tr11296"></a>

| Object | Attribute | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| F1,F2,U1 | level | 3 |
| F1,F2 | member, gross, fee, J, net, residual, abs, contribution | 16 |
| U1 | `?residual` | 1 |
| aggregate | signed, abs, full, partial, unexplained, insufficient | 6 |
| **Tổng** |  | **41** |

<a id="tr11310"></a>

| Object | Attribute | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| S1–S4,F1,F2,X1,U1 | member, signedEach, abs, inWindow, contribution | 40 |
| aggregate | in, out, H, signed, abs, mean, meanAbs, maxAbs, condition | 9 |
| **Tổng** |  | **64** |

<a id="tr11328"></a>

| Measure | Population kiểm | Tử | Mẫu | Khóa |
| --- | --- | --- | --- | --- |
| delta | Ω | D | D | 33 |
| fee | Ω | F | N | 33 |
| J | Ω | F | N | 33 |
| r | Ω | F | N | 33 |
| timing | Ω | L | L | 33 |
| receipt | I-source,P-source | Hai phía nhận | Hai phía dự kiến | 9 |
| publication | Scope | Theo restriction | W327 | 1 |
| **Tổng** |  |  |  | **175** |

**MEAS** · Dùng `S01.MEAS.<measure>.<object>.<attribute>`. Mỗi cặp có eligibility, role và value riêng. Với K7, P và A theo Unit, V theo site của đúng population. K8 kiểm cả chín vị trí mỗi phía cho từng mode và basis. Đối 824 cặp, 2.472 thuộc tính. Không điền 0 cho phần ngoài miền hay thiếu căn cứ.

<a id="measures"></a>

| Nhóm | Measures | Population của từng measure | Cặp | Khóa thuộc tính |
| --- | --- | --- | --- | --- |
| K1 | omega,I,Q,O,S,F,X,Ui,Uq,outside,pair,group,single,scope,classified | Ω | 150 | 450 |
| K2 | Ratio A | Ω | 10 | 30 |
| K3 | Ratio B | Ω | 10 | 30 |
| K4 | Ratio C | Ω | 10 | 30 |
| K5 | X/I | Ω | 10 | 30 |
| K6a | Ui/I | Ω | 10 | 30 |
| K6b | U/Ω | Ω | 10 | 30 |
| K7 | 21 mã × P/A/V × C/R | Unit hoặc site đúng population | 336 | 1.008 |
| K8 | Hai mode × IG/PG/PN | 9 locator mỗi phía tương ứng | 54 | 162 |
| K9 | delta,abs | Ω | 20 | 60 |
| K10 | feeCov,jCov và hai item Fee | Ω cho coverage, hai item cho Fee | 22 | 66 |
| K11 | r,abs,full,partial,unexplained,insufficient | Ω | 60 | 180 |
| K12 | signed,abs,in,out,mean,meanAbs,maxAbs | Ω | 70 | 210 |
| K13 | delta,fee,J,r,timing,receipt | Ω hoặc hai nguồn | 52 | 156 |
| **Tổng** |  |  | **824** | **2.472** |

**Chỉ mục OUT của S01** · Từng dòng sau khai triển tích của hai danh sách cách nhau bằng khoảng trắng, ghép `S01.<group>.<object>.<attribute>`. Dấu chấm trong token là thành phần identity. Chỉ bỏ một prefix trạng thái ở đầu attribute. Giữ nguyên chữ hoa, dấu cộng, dấu lớn hơn trong đường đi và thứ tự endpoint. Đối cả forward và reverse. W là dòng neo, dùng thêm dòng phạm vi nhóm và các bảng thành viên ở trên. Mã S1 đứng trong object là Unit của W.

<a id="out-w"></a>

| Group | W | Object | Attribute |
| --- | --- | --- | --- |
| M | 249 | `S1` | `type scope` |
| M | 249 | `S1.I2 S1.P5` | `occ original *candidate` |
| R | 262 | `S1` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 262 | `S1` | `literalI literalP dtSigned inWindow` |
| A | 262 | `S1` | `delta` |
| B | 311 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `*omega *scopePart *outcomePart` |
| M | 250 | `S2` | `type scope` |
| M | 250 | `S2.I5 S2.P9` | `occ original *candidate` |
| R | 263 | `S2` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 263 | `S2` | `literalI literalP dtSigned inWindow` |
| A | 263 | `S2` | `delta` |
| M | 251 | `S3` | `type scope` |
| M | 251 | `S3.I7 S3.P2` | `occ original *candidate` |
| R | 264 | `S3` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 264 | `S3` | `literalI literalP dtSigned inWindow` |
| A | 264 | `S3` | `delta` |
| M | 252 | `S4` | `type scope` |
| M | 252 | `S4.I9 S4.P6` | `occ original *candidate` |
| R | 265 | `S4` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 265 | `S4` | `literalI literalP dtSigned inWindow` |
| A | 265 | `S4` | `delta` |
| M | 253 | `F1` | `type scope` |
| M | 253 | `F1.I3 F1.P8` | `occ original *candidate` |
| R | 266 | `F1` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 266 | `F1` | `literalI literalP dtSigned inWindow` |
| A | 266 | `F1` | `~delta` |
| F | 266 | `F1` | `fee J net residual` |
| M | 254 | `F2` | `type scope` |
| M | 254 | `F2.I8 F2.P7` | `occ original *candidate` |
| R | 267 | `F2` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 267 | `F2` | `literalI literalP dtSigned inWindow` |
| A | 267 | `F2` | `~delta` |
| F | 267 | `F2` | `fee J net residual` |
| M | 255 | `X1` | `type scope` |
| M | 255 | `X1.I4 X1.P3` | `occ original *candidate` |
| R | 268 | `X1` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP B basisStatus basisAmount basisTime` |
| D | 268 | `X1` | `literalI literalP dtSigned inWindow` |
| A | 268 | `X1` | `delta` |
| M | 256 | `U1` | `type scope` |
| M | 256 | `U1.I6 U1.P4` | `occ original *candidate` |
| R | 269 | `U1` | `match dup status amount fees timing dt outcome basis H gI gP Lcheck Xcheck statusI statusP basisI basisP` |
| D | 269 | `U1` | `literalI literalP dtSigned inWindow` |
| A | 269 | `U1` | `~delta` |
| F | 269 | `U1` | `?fee ?J ?net ?residual` |
| M | 257 | `Q1` | `type scope -otherSide -member` |
| M | 257 | `Q1.I10` | `occ original -candidate` |
| R | 270 | `Q1` | `match dup status amount fees timing dt outcome basis rawStatus ~pairStatus ~delta -missingReason invalidAmount ?nature` |
| M | 258 | `O1` | `type scope -otherSide -member` |
| M | 258 | `O1.P10` | `occ original -candidate` |
| R | 271 | `O1` | `match dup status amount fees timing dt outcome basis rawStatus ~pairStatus ~delta -missingReason batchAmount batchProof` |
| R | 273 | `U1` | `observedDiff !inferFee` |
| L | 296 | `I1 P1` | `header` |
| L | 296 | `I2 P5 I5 P9 I7 P2 I9 P6 I3 P8` | `*union *branch unit candidate` |
| L | 296 | `I8 P7 I4 P3 I6 P4` | `*union *branch unit candidate` |
| L | 296 | `I10 P10` | `*union *branch unit owner evidence` |
| L | 296 | `book` | `assignedCount holdCount rawCount -overlap -opaque -selfOutcome` |
| L | 296 | `S1 S2 S3 S4 F1 F2 X1 U1` | `once` |
| L | 296 | `Q1` | `openKind openAmount` |
| L | 296 | `O1` | `separate` |
| BI | 311 | `S1 S2 S3 S4 F1 F2 X1 U1` | `*member` |
| BL | 311 | `S1 S2 S3 S4 F1 F2 X1 U1` | `*member` |
| BD | 311 | `S1 S2 S3 S4 X1` | `*member` |
| BN | 311 | `F1 F2 U1` | `*member` |
| B | 311 | `I P` | `expected received` |
| B | 311 | `scope` | `num den` |
| E | 281 | `S_DIFF` | `unit code site role strength review` |
| Epath | 281 | `S_DIFF` | `*I4.status *P3.status *I4.s *P3.s *I4+P3.b` |
| E | 282 | `A_DIFF` | `unit code site role strength review` |
| Epath | 282 | `A_DIFF` | `*I4.amount *P3.amount *I4.m *P3.m` |
| E | 283 | `T_OUT` | `unit code site role strength review` |
| Epath | 283 | `T_OUT` | `*I4.transaction_time *P3.transaction_time *I4.t *P3.t` |
| E | 284 | `F_MISSING` | `unit code site role strength review askFee askJ` |
| Epath | 284 | `F_MISSING` | `*I6 *P4 *I6.m *P4.m *I6+P4.review` |
| E | 285 | `A_VALUE` | `unit code site role strength review askAmount askKind` |
| Epath | 285 | `A_VALUE` | `*I10.amount *I10.g *I10.scope` |
| VC | 277 | `X1` | `*member primaryPresent` |
| VC | 291 | `agg` | `sumP sumA sumV missing` |
| VC | 287 | `M_REF M_NO_P M_NO_I M_KEY M_MULTI DUP_TRUE DUP_SUSPECT DUP_CHANGED A_BASIS F_PART` | `-P -A -V` |
| VC | 287 | `F_UNEXP E_CONFLICT T_DATA S_NONFINAL S_UNKNOWN MODEL_GAP` | `-P -A -V` |
| VC | 291 | `A_DIFF A_VALUE F_MISSING T_OUT S_DIFF` | `P A V` |
| VmC | 281 | `S_DIFF` | `*P *A *V` |
| VmC | 282 | `A_DIFF` | `*A *V` |
| VmC | 283 | `T_OUT` | `*A *V` |
| VR | 277 | `X1 U1 Q1` | `*member primaryPresent` |
| VR | 292 | `agg` | `sumP sumA sumV missing` |
| VR | 287 | `M_REF M_NO_P M_NO_I M_KEY M_MULTI DUP_TRUE DUP_SUSPECT DUP_CHANGED A_BASIS F_PART` | `-P -A -V` |
| VR | 287 | `F_UNEXP E_CONFLICT T_DATA S_NONFINAL S_UNKNOWN MODEL_GAP` | `-P -A -V` |
| VR | 292 | `A_DIFF A_VALUE F_MISSING T_OUT S_DIFF` | `P A V` |
| VmR | 281 | `S_DIFF` | `*P *A *V` |
| VmR | 282 | `A_DIFF` | `*A *V` |
| VmR | 283 | `T_OUT` | `*A *V` |
| VmR | 284 | `F_MISSING` | `*P *A *V` |
| VmR | 285 | `A_VALUE` | `*P *A *V` |
| T300 | 300 | `I.header>coverage I.rc>coverage I.digest>coverage P.header>coverage P.rc>coverage P.digest>coverage scope>snapshot C>snapshot T>snapshot version>snapshot` | `forward reverse` |
| T301 | 301 | `I2.transaction_id>S1.origin I2.g>S1.origin I2.l>S1.origin I2.reference_id>S1.match I2.h>S1.match I2.x>S1.match P5.transaction_id>S1.origin P5.g>S1.origin P5.l>S1.origin P5.reference_id>S1.match` | `forward reverse` |
| T301 | 301 | `P5.h>S1.match P5.x>S1.match I5.transaction_id>S2.origin I5.g>S2.origin I5.l>S2.origin I5.reference_id>S2.match I5.h>S2.match I5.x>S2.match P9.transaction_id>S2.origin P9.g>S2.origin` | `forward reverse` |
| T301 | 301 | `P9.l>S2.origin P9.reference_id>S2.match P9.h>S2.match P9.x>S2.match I7.transaction_id>S3.origin I7.g>S3.origin I7.l>S3.origin I7.reference_id>S3.match I7.h>S3.match I7.x>S3.match` | `forward reverse` |
| T301 | 301 | `P2.transaction_id>S3.origin P2.g>S3.origin P2.l>S3.origin P2.reference_id>S3.match P2.h>S3.match P2.x>S3.match I9.transaction_id>S4.origin I9.g>S4.origin I9.l>S4.origin I9.reference_id>S4.match` | `forward reverse` |
| T301 | 301 | `I9.h>S4.match I9.x>S4.match P6.transaction_id>S4.origin P6.g>S4.origin P6.l>S4.origin P6.reference_id>S4.match P6.h>S4.match P6.x>S4.match I3.transaction_id>F1.origin I3.g>F1.origin` | `forward reverse` |
| T301 | 301 | `I3.l>F1.origin I3.reference_id>F1.match I3.h>F1.match I3.x>F1.match P8.transaction_id>F1.origin P8.g>F1.origin P8.l>F1.origin P8.reference_id>F1.match P8.h>F1.match P8.x>F1.match` | `forward reverse` |
| T301 | 301 | `I8.transaction_id>F2.origin I8.g>F2.origin I8.l>F2.origin I8.reference_id>F2.match I8.h>F2.match I8.x>F2.match P7.transaction_id>F2.origin P7.g>F2.origin P7.l>F2.origin P7.reference_id>F2.match` | `forward reverse` |
| T301 | 301 | `P7.h>F2.match P7.x>F2.match I4.transaction_id>X1.origin I4.g>X1.origin I4.l>X1.origin I4.reference_id>X1.match I4.h>X1.match I4.x>X1.match P3.transaction_id>X1.origin P3.g>X1.origin` | `forward reverse` |
| T301 | 301 | `P3.l>X1.origin P3.reference_id>X1.match P3.h>X1.match P3.x>X1.match I6.transaction_id>U1.origin I6.g>U1.origin I6.l>U1.origin I6.reference_id>U1.match I6.h>U1.match I6.x>U1.match` | `forward reverse` |
| T301 | 301 | `P4.transaction_id>U1.origin P4.g>U1.origin P4.l>U1.origin P4.reference_id>U1.match P4.h>U1.match P4.x>U1.match I10.transaction_id>Q1.origin I10.g>Q1.origin I10.l>Q1.origin P10.transaction_id>O1.origin` | `forward reverse` |
| T301 | 301 | `P10.g>O1.origin P10.l>O1.origin` | `forward reverse` |
| T302 | 302 | `I2.amount>S1.amount I2.currency>S1.amount I2.detail>S1.amount I2.cur>S1.amount I2.dir>S1.amount I2.basis>S1.amount I2.model>S1.amount P5.amount>S1.amount P5.currency>S1.amount P5.detail>S1.amount` | `forward reverse` |
| T302 | 302 | `P5.cur>S1.amount P5.dir>S1.amount P5.basis>S1.amount P5.model>S1.amount I5.amount>S2.amount I5.currency>S2.amount I5.detail>S2.amount I5.cur>S2.amount I5.dir>S2.amount I5.basis>S2.amount` | `forward reverse` |
| T302 | 302 | `I5.model>S2.amount P9.amount>S2.amount P9.currency>S2.amount P9.detail>S2.amount P9.cur>S2.amount P9.dir>S2.amount P9.basis>S2.amount P9.model>S2.amount I7.amount>S3.amount I7.currency>S3.amount` | `forward reverse` |
| T302 | 302 | `I7.detail>S3.amount I7.cur>S3.amount I7.dir>S3.amount I7.basis>S3.amount I7.model>S3.amount P2.amount>S3.amount P2.currency>S3.amount P2.detail>S3.amount P2.cur>S3.amount P2.dir>S3.amount` | `forward reverse` |
| T302 | 302 | `P2.basis>S3.amount P2.model>S3.amount I9.amount>S4.amount I9.currency>S4.amount I9.detail>S4.amount I9.cur>S4.amount I9.dir>S4.amount I9.basis>S4.amount I9.model>S4.amount P6.amount>S4.amount` | `forward reverse` |
| T302 | 302 | `P6.currency>S4.amount P6.detail>S4.amount P6.cur>S4.amount P6.dir>S4.amount P6.basis>S4.amount P6.model>S4.amount I3.amount>F1.amount I3.currency>F1.amount I3.detail>F1.amount I3.cur>F1.amount` | `forward reverse` |
| T302 | 302 | `I3.dir>F1.amount I3.basis>F1.amount I3.model>F1.amount P8.amount>F1.amount P8.currency>F1.amount P8.detail>F1.amount P8.cur>F1.amount P8.dir>F1.amount P8.basis>F1.amount P8.model>F1.amount` | `forward reverse` |
| T302 | 302 | `I8.amount>F2.amount I8.currency>F2.amount I8.detail>F2.amount I8.cur>F2.amount I8.dir>F2.amount I8.basis>F2.amount I8.model>F2.amount P7.amount>F2.amount P7.currency>F2.amount P7.detail>F2.amount` | `forward reverse` |
| T302 | 302 | `P7.cur>F2.amount P7.dir>F2.amount P7.basis>F2.amount P7.model>F2.amount I4.amount>X1.amount I4.currency>X1.amount I4.detail>X1.amount I4.cur>X1.amount I4.dir>X1.amount I4.basis>X1.amount` | `forward reverse` |
| T302 | 302 | `I4.model>X1.amount P3.amount>X1.amount P3.currency>X1.amount P3.detail>X1.amount P3.cur>X1.amount P3.dir>X1.amount P3.basis>X1.amount P3.model>X1.amount I6.amount>U1.amount I6.currency>U1.amount` | `forward reverse` |
| T302 | 302 | `I6.detail>U1.amount I6.cur>U1.amount I6.dir>U1.amount I6.basis>U1.amount I6.model>U1.amount P4.amount>U1.amount P4.currency>U1.amount P4.detail>U1.amount P4.cur>U1.amount P4.dir>U1.amount` | `forward reverse` |
| T302 | 302 | `P4.basis>U1.amount P4.model>U1.amount P8.fee>F1.fee P8.j>F1.j P7.fee>F2.fee P7.j>F2.j` | `forward reverse` |
| T303 | 303 | `I2.status>S1.status I2.s>S1.status P5.status>S1.status P5.s>S1.status I5.status>S2.status I5.s>S2.status P9.status>S2.status P9.s>S2.status I7.status>S3.status I7.s>S3.status` | `forward reverse` |
| T303 | 303 | `P2.status>S3.status P2.s>S3.status I9.status>S4.status I9.s>S4.status P6.status>S4.status P6.s>S4.status I3.status>F1.status I3.s>F1.status P8.status>F1.status P8.s>F1.status` | `forward reverse` |
| T303 | 303 | `I8.status>F2.status I8.s>F2.status P7.status>F2.status P7.s>F2.status I4.status>X1.status I4.s>X1.status P3.status>X1.status P3.s>X1.status I6.status>U1.status I6.s>U1.status` | `forward reverse` |
| T303 | 303 | `P4.status>U1.status P4.s>U1.status I4+P3.b>X1.status` | `forward reverse` |
| T304 | 304 | `I2.transaction_time>S1.timing I2.clock>S1.timing I2.zone>S1.timing I2.prec>S1.timing P5.transaction_time>S1.timing P5.clock>S1.timing P5.zone>S1.timing P5.prec>S1.timing I5.transaction_time>S2.timing I5.clock>S2.timing` | `forward reverse` |
| T304 | 304 | `I5.zone>S2.timing I5.prec>S2.timing P9.transaction_time>S2.timing P9.clock>S2.timing P9.zone>S2.timing P9.prec>S2.timing I7.transaction_time>S3.timing I7.clock>S3.timing I7.zone>S3.timing I7.prec>S3.timing` | `forward reverse` |
| T304 | 304 | `P2.transaction_time>S3.timing P2.clock>S3.timing P2.zone>S3.timing P2.prec>S3.timing I9.transaction_time>S4.timing I9.clock>S4.timing I9.zone>S4.timing I9.prec>S4.timing P6.transaction_time>S4.timing P6.clock>S4.timing` | `forward reverse` |
| T304 | 304 | `P6.zone>S4.timing P6.prec>S4.timing I3.transaction_time>F1.timing I3.clock>F1.timing I3.zone>F1.timing I3.prec>F1.timing P8.transaction_time>F1.timing P8.clock>F1.timing P8.zone>F1.timing P8.prec>F1.timing` | `forward reverse` |
| T304 | 304 | `I8.transaction_time>F2.timing I8.clock>F2.timing I8.zone>F2.timing I8.prec>F2.timing P7.transaction_time>F2.timing P7.clock>F2.timing P7.zone>F2.timing P7.prec>F2.timing I4.transaction_time>X1.timing I4.clock>X1.timing` | `forward reverse` |
| T304 | 304 | `I4.zone>X1.timing I4.prec>X1.timing P3.transaction_time>X1.timing P3.clock>X1.timing P3.zone>X1.timing P3.prec>X1.timing I6.transaction_time>U1.timing I6.clock>U1.timing I6.zone>U1.timing I6.prec>U1.timing` | `forward reverse` |
| T304 | 304 | `P4.transaction_time>U1.timing P4.clock>U1.timing P4.zone>U1.timing P4.prec>U1.timing` | `forward reverse` |
| T305 | 305 | `I10.scope>Q1.scope P10.scope>O1.scope I10.amount>Q1.amount I6+P4.review.fee>U1.fee I6+P4.review.J>U1.J` | `forward reverse` |
| K1 | 315 | `agg` | `omega i q o s f x ui uq outside pair group single scope covN covD` |
| K1 | 315 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `type classified` |
| K2 | 316 | `agg` | `num den ratio covN covD role` |
| K2 | 316 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K3 | 317 | `agg` | `num den ratio covN covD role` |
| K3 | 317 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K4 | 318 | `agg` | `num den ratio covN covD role` |
| K4 | 318 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K5 | 319 | `agg` | `num den ratio covN covD role` |
| K5 | 319 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K6a | 320 | `agg` | `num den ratio covN covD role` |
| K6a | 320 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K6b | 320 | `agg` | `num den ratio covN covD role` |
| K6b | 320 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K3 | 317 | `I P` | `receipt` |
| K6 | 320 | `agg` | `q identity` |
| K7 | 321 | `C R` | `union covN covD` |
| K8oIG | 322 | `I2 I3 I4 I5 I6 I7 I8 I9` | `*member side currency basis amount eligibility contribution multiplicity` |
| K8oIG | 322 | `agg` | `sum` |
| K8vIG | 322 | `I2 I3 I4 I5 I6 I7 I8 I9` | `*member side currency basis amount eligibility contribution multiplicity G L X M` |
| K8vIG | 322 | `agg` | `sum covN covD` |
| K8oPG | 322 | `P2 P3 P5 P6 P9` | `*member side currency basis amount eligibility contribution multiplicity` |
| K8oPG | 322 | `agg` | `sum` |
| K8vPG | 322 | `P2 P3 P5 P6 P9` | `*member side currency basis amount eligibility contribution multiplicity G L X M` |
| K8vPG | 322 | `agg` | `sum covN covD` |
| K8oPN | 322 | `P4 P7 P8` | `*member side currency basis amount eligibility contribution multiplicity` |
| K8oPN | 322 | `agg` | `sum` |
| K8vPN | 322 | `P4 P7 P8` | `*member side currency basis amount eligibility contribution multiplicity G L X M` |
| K8vPN | 322 | `agg` | `sum covN covD` |
| K8 | 322 | `I10` | `bad ?unclassified -business` |
| K8 | 322 | `P10` | `batch amount -transaction` |
| K9 | 323 | `S1 S2 S3 S4 X1` | `eligibility *member delta abs contribution` |
| K9 | 323 | `F1 F2 U1 Q1 O1` | `eligibility` |
| K9 | 323 | `agg` | `enough missing outside covN covD signed abs` |
| K10Fee | 324 | `S1 S2 S3 S4 X1 Q1 O1` | `eligibility` |
| K10Fee | 324 | `F1 F2` | `eligibility source proof transaction covered` |
| K10Fee | 324 | `U1` | `eligibility ?proof !infer` |
| K10Fee | 324 | `agg` | `enough missing outside covN covD total ?unknownMissingCount` |
| K10J | 324 | `S1 S2 S3 S4 X1 Q1 O1` | `eligibility` |
| K10J | 324 | `F1 F2` | `eligibility source proof transaction covered J0 count -item -itemContribution` |
| K10J | 324 | `U1` | `eligibility ?proof !infer` |
| K10J | 324 | `agg` | `enough missing outside covN covD total ?unknownMissingCount count` |
| K10Fee | 324 | `IT-027 IT-084` | `item amount unit currency deduction contribution multiplicity` |
| K11 | 325 | `S1 S2 S3 S4 X1 Q1 O1` | `eligibility` |
| K11 | 325 | `F1 F2` | `eligibility level *member gross fee J net residual abs contribution` |
| K11 | 325 | `U1` | `eligibility level ?residual` |
| K11 | 325 | `agg` | `enough missing outside covN covD signed abs full partial unexplained insufficient` |
| K12 | 326 | `S1 S2 S3 S4 F1 F2 X1 U1` | `eligibility *member signedEach abs inWindow contribution` |
| K12 | 326 | `Q1 O1` | `eligibility` |
| K12 | 326 | `agg` | `enough missing outside covN covD in out H signed abs mean meanAbs maxAbs condition` |
| K13 | 327 | `delta fee J r timing receipt` | `num den ratio` |
| K13delta | 327 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K13fee | 327 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K13J | 327 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K13r | 327 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K13timing | 327 | `S1 S2 S3 S4 F1 F2 X1 U1 Q1 O1` | `inNum inDen eligibility` |
| K13receipt | 327 | `I P` | `inNum inDen eligibility` |
| K13 | 327 | `scope` | `!publication` |

<a id="tr11373"></a>

| Register | Số khóa |
| --- | --- |
| M | 78 |
| R | 180 |
| D | 32 |
| A | 8 |
| F | 12 |
| E | 55 |
| V | 162 |
| T | 660 |
| L | 93 |
| B | 60 |
| K1–K13 | 994 |
| **Tổng S01** | **2.334** |

### 10.4. Variant assertion scope theo scenario

S02–59 chỉ dùng nội dung W được chỉ định cho đúng scenario/version. Không nhân W sang variant. Bảng tham chiếu ban đầu có 281 selector tách bằng dấu phẩy. Trong bảng này dấu − sau thuộc tính chỉ absence, ? chỉ chưa thể kết luận, ! chỉ restriction, * chỉ điều kiện PACK. p/a của Reason là primary/additional. Số cạnh tên selector là giá trị hoặc membership theo nguồn.

<a id="variant-roots"></a>

| S | W | Assertion selectors | Status chính | Comparator |
| --- | --- | --- | --- | --- |
| 02 | 335 | I2, Pheader, pair−, outcomeU, dt04, M_NO_P, pairNA | V,A,O,G | X,A,D |
| 03 | 336 | pair0012, P3.ref12, M_NO_I | V,S | X,M |
| 04 | 337 | rows2, singles2, U×2, M_KEY×2, pair− | S,A | M,N,A |
| 05 | 338 | group1:2, U, M_MULTI, pairNA, unique | V,S,O | M,N,A |
| 06 | 339 | group2:1, U, M_MULTI, pairNA, unique | V,S,O | M,N,A |
| 07 | 340 | group2:2, U, M_MULTI, pairNA, unique | V,S,O | M,N,A |
| 08 | 341 | ref−, U, M_REF, dt04, fill− | V,A | X,A |
| 09 | 342 | occ2, ci1, cp1, pair1, S, loc2 | V,S | M,N,D |
| 10 | 343 | group1:2, U, pM_MULTI, aDUP_CHANGED, values, sum! | V,S,R | M,N,P |
| 11 | 344 | group2:1, dt03, X, excess, pM_MULTI, aDUP_TRUE, aE_CONFLICT, pairNA, representative− | V,S,A,O | M,D,A |
| 12 | 345 | ci2, group2:1, U, M_MULTI, DUP_TRUE− | V,A | M,A |
| 13 | 346 | ci1, cp2, group1, U, M_MULTI, B0/1 | V,S | M,R,H |
| 14 | 346 | P2/P3, cp1, pair, S, B1/1, oldS13 | V,S | M,R,H |
| 15 | 347 | pairs2, X×2, A_DIFF×2, Δ+1, Δ−1, sum0, abs2 | V,S | N,Y |
| 16 | 348 | Δ?, U, A_BASIS, enough0, miss1, outside0, sum? | V,I | Y,R,D |
| 17 | 349 | ΔNA, r?, U, F_MISSING, infer500− | O,I,A | A,Y |
| 18 | 350 | currencyOutside, ΔNA, mix!, zero−, U, A_BASIS, DT04 có điều kiện | O,V,R,A | Y,A,P |
| 19 | 351 | item1, proof2, fee5000, J0, r0, FULL | V,S | N,Y,D |
| 20 | 352 | rA0, rB2000, r?, U\*, E_CONFLICT\* | V,I | Y,D |
| 21 | 353 | fee?, r?, Δt+172801, X, basisTiming, pE_CONFLICT, aT_OUT | I,V | Y,D,N |
| 22 | 354 | fee1000, ra+200, rb−200, J?, r?, U\*, E_CONFLICT\* | V,I | Y,D |
| 23 | 355 | X, A_DIFF, Δ+1 | V | X,Y,H |
| 24 | 355 | U, E_CONFLICT, Δ?, oldS23 | V,I | X,Y,H |
| 25 | 356 | Δt+172800, in, S | V | Y,X |
| 26 | 357 | Δt+172801, out, X, T_OUT | V | Y,X |
| 27 | 358 | Δt−172800, in, S | V | Y,X |
| 28 | 359 | Δt−172801, out, X, T_OUT | V | Y,X |
| 29 | 360 | zone−, raw, Δt?, H−, U\*, T_DATA\* | A,I,V | X,A,D |
| 30 | 361 | hour−, raw, Δt?, H−, U\*, T_DATA\* | A,I,V | X,A,D |
| 31 | 362 | dateError, raw, Δt?, H−, U\*, T_DATA\* | V,I,A | X,A,D |
| 32 | 363 | eventDiff, raw, Δt?, H−, U\*, T_DATA\* | V,I,A | X,A,D |
| 33 | 364 | Δt+2, S, C12, I11 | V | Y,X |
| 34 | 365 | I.SUCCESS, P.UNKNOWN, U, S_UNKNOWN | V | X,D |
| 35 | 366 | P.pending, X, S_DIFF | V | X,H |
| 36 | 366 | S, oldS35, Pversions, Bold | V,S | X,H,N |
| 37 | 367 | X, S_DIFF, cleanMoney, cleanTime | V | X,D |
| 38 | 368 | X, S_NONFINAL, cleanMoney, cleanTime | V | X,D |
| 39 | 369 | U, S_NONFINAL, cleanMoney, cleanTime | V | X,D |
| 40 | 370 | U, MODEL_GAP, dt01, cleanMoney, cleanTime | V,I | X,D |
| 41 | 371 | group1, U, pM_MULTI, aA_VALUE, P2→7, P3→8, P0, A1, V2, reorder | V,S | M,N,D |
| 42 | 372,394 | confirmedVector, reviewVector, qCode−, u7alias, V1 | V,S,A | N,A |
| 43 | 373,394 | links5, uF, uT, cleanC, cleanR, faultC, faultR, restoreX, restoreU, qCode− | V,S,A,G | N,F |
| 44 | 374 | empty, B0/0, B? | S,I | M,R |
| 45 | 375 | receipt1/2, partialOnly, full!, B? | V,R,I | R,P |
| 46 | 376 | setSXU, Xonce, B1/3 | S,V,G | M,R |
| 47 | 377 | separate, combinedB? | R,I,G | M,P |
| 48 | 378 | separate, merge! | R,G | H,P |
| 49 | 378 | separate, merge!, versions | R,S,G | H,P |
| 50 | 379,395 | setSXU, S1/3, X1/3, U1/3, exact100, display99.99 | V,S | M,R,X |
| 51 | 380,395 | fraction1/32, exact3.125, midpoint! | V,R,D | R,P |
| 52 | 381,413 | currency−, halt, headerRange, dataRange | A,V,R | X,D |
| 53 | 382,414 | amountDuplicate, currency−, raw, headerRange, dataRange | V,A | N,D |
| 54 | 383,415 | I2, cells5, range | V | X,N |
| 55 | 384,416 | I2, cells7, range | V | X,N |
| 56 | 385,417 | I2:EOF, range, count? | V,I | D,A |
| 57 | 386,403–407 | ledger, Candidate, Results, Summary, reread | S,V,R | M,N,D,P,H |
| 58 | 387,396 | lossP3, repeatP2, sameCount | S,G | N,F |
| 59 | 388,397,418 | overlapP2, missingRegion, range | S,G | M,N,F |

**Chỉ mục OUT theo variant** · Đọc tất cả dòng của cùng S. Mỗi token tách bằng khoảng trắng là một khóa, ghép `Snn.<token>` sau khi bỏ prefix trạng thái theo §10.1. W là điểm bắt đầu tra nguồn, dùng đồng thời các locator bổ sung ở bảng gốc theo S. p. và a. ở Reason phân biệt vai trò. old. dùng comparator H trừ old.range là interval byte trước thao tác. a/b ở S46–49 là subreport. Theo W L82, chỉ dùng chứng từ nhiều locator khi tất cả thuộc bản khai đó. Chỉ dùng lời đối chiếu liên bản khi có cross. So bốn locator và hai receipt của mỗi bản trên đúng version. S57 giữ từng element, occurrence, hold và eligibility. Không tự thực hiện stimulus để lấp bằng chứng.

<a id="out-v"></a>

| S | W | Số khóa | Selector |
| --- | --- | --- | --- |
| 02 | 335 | 12 | `I2.single P.received P.header -P.data -pair oU dt04 M_NO_P ~pairStatus ~delta ~bridge ~timing` |
| 03 | 336 | 8 | `pair.I2 pair.P2 I2.ref P2.ref P3.ref P3.distinct P3.M_NO_I -P3.partner` |
| 04 | 337 | 11 | `I2.ref P2.ref I2.single P2.single I2.oU P2.oU I2.M_KEY P2.M_KEY -pair -I2.h -P2.h` |
| 05 | 338 | 14 | `groupCount nI nP *group.I2 *group.P2 *group.P3 oU M_MULTI ~pairStatus ~delta ~bridge ~timing I2.unique P2.unique` |
| 05 | 338 | 1 | `P3.unique` |
| 06 | 339 | 14 | `groupCount nI nP *group.I2 *group.P2 *group.I3 oU M_MULTI ~pairStatus ~delta ~bridge ~timing I2.unique P2.unique` |
| 06 | 339 | 1 | `I3.unique` |
| 07 | 340 | 14 | `groupCount nI nP *group.I2 *group.P2 *group.I3 *group.P3 oU M_MULTI ~pairStatus ~delta ~bridge ~timing I2.unique` |
| 07 | 340 | 3 | `P2.unique I3.unique P3.unique` |
| 08 | 341 | 6 | `-I2.ref I2.oU M_REF dt04 !fill h` |
| 09 | 342 | 12 | `*I2.ci *I3.ci *P2.cp Icount CIcount CPcount pairCount pair.ci pair.cp oS I2.loc I3.loc` |
| 10 | 343 | 13 | `groupCount nI nP *group.I2 *group.P2 *group.P3 oU p.M_MULTI a.DUP_CHANGED P2.amount P3.amount ?representative !sum` |
| 11 | 344 | 14 | `groupCount nI nP *group.I2 *group.P2 *group.I3 ~pairStatus ~delta ~bridge ~timing dt03 oX I3.excess basisX` |
| 11 | 344 | 4 | `p.M_MULTI a.DUP_TRUE a.E_CONFLICT !representative` |
| 12 | 345 | 10 | `groupCount nI nP *group.I2 *group.P2 *group.I3 oU M_MULTI Icount -DUP_TRUE` |
| 13 | 346 | 14 | `groupCount nI nP *group.I2 *group.P2 *group.P3 oU M_MULTI CIcount CPcount B.n B.d B.r P2.receipt` |
| 13 | 346 | 1 | `P3.receipt` |
| 14 | 346 | 14 | `*P2.cp *P3.cp *I2.ci cpCount pair.ci pair.cp oS B.n B.d B.r old.I2.ci old.P2.cp2 old.P3.cp3 old.CIcount` |
| 14 | 346 | 6 | `old.CPcount old.group old.unitCount old.B.n old.B.d old.B.r` |
| 15 | 347 | 12 | `p2.X p3.X p2.A_DIFF p3.A_DIFF p2.d+1 p3.d-1 p2.I2 p2.P2 p3.I3 p3.P3 sumSigned sumAbs` |
| 16 | 348 | 7 | `?delta oU A_BASIS enough missing outside ?sum` |
| 17 | 349 | 7 | `~delta ?residual oU F_MISSING ?fee ?J !infer500` |
| 18 | 350 | 8 | `I2.currency P2.currency ~delta !mix !zero oU A_BASIS dt04` |
| 19 | 351 | 12 | `IT027.id IT027.count fa.link fb.link proofCount fee J0 -Jitem gross net residual FULL` |
| 20 | 352 | 11 | `fa.item fb.item fa.amount fb.amount fa.r fb.r J0 ?fee ?r oU E_CONFLICT` |
| 21 | 353 | 11 | `fa.item fb.item fa.amount fb.amount ?fee ?r t+172801 oX basisTiming p.E_CONFLICT a.T_OUT` |
| 22 | 354 | 11 | `fee ja.item jb.item ja.amount jb.amount ja.r jb.r ?J ?r oU E_CONFLICT` |
| 23 | 355 | 5 | `oX A_DIFF d+1 P2.M1 -P2.M2` |
| 24 | 355 | 8 | `oU E_CONFLICT ?delta P2.M1 P2.M2 old.d+1 old.M1 -old.M2` |
| 25 | 356 | 5 | `t+172800 in oS I2.clock P2.clock` |
| 26 | 357 | 6 | `t+172801 out oX T_OUT I2.clock P2.clock` |
| 27 | 358 | 5 | `t-172800 in oS I2.clock P2.clock` |
| 28 | 359 | 6 | `t-172801 out oX T_OUT I2.clock P2.clock` |
| 29 | 360 | 8 | `-I2.zone -P2.zone I2.raw P2.raw ?dt -H oU T_DATA` |
| 30 | 361 | 10 | `-I2.hour -P2.hour I2.dayPrecision P2.dayPrecision I2.raw P2.raw ?dt -H oU T_DATA` |
| 31 | 362 | 8 | `I2.invalidDate -I2.correction I2.raw P2.raw ?dt -H oU T_DATA` |
| 32 | 363 | 8 | `I2.event P2.event I2.raw P2.raw ?dt -H oU T_DATA` |
| 33 | 364 | 5 | `t+2 oS C12 I2.date P2.date` |
| 34 | 365 | 5 | `I2.SUCCESS P2.UNKNOWN oU S_UNKNOWN !lateMeaning` |
| 35 | 366 | 4 | `P2.pending oX S_DIFF B.active` |
| 36 | 366 | 7 | `oS P2.settled old.P2.pending old.B P.v1 P.v2 -B.current` |
| 37 | 367 | 7 | `oX S_DIFF I2.pending P2.success B.active cleanAmount cleanTime` |
| 38 | 368 | 6 | `oX S_NONFINAL I2.failed P2.failed cleanAmount cleanTime` |
| 39 | 369 | 6 | `oU S_NONFINAL I2.pending P2.pending cleanAmount cleanTime` |
| 40 | 370 | 7 | `oU MODEL_GAP dt01 I2.cancelled P2.failed cleanAmount cleanTime` |
| 41 | 371 | 13 | `group oU p.M_MULTI a.A_VALUE P2.base7 P3.base8 P2.site P3.site A_VALUE.P A_VALUE.A A_VALUE.V reordered.P2 reordered.P3` |
| 42 | 372 | 14 | `x.codes u.7.alias1 u.7.alias2 u.7.same -q.code q.open u.7.V base.C.units base.C.sumP base.C.missing base.C.sumA *base.C.x *base.C.S_DIFF.P *base.C.S_DIFF.A` |
| 42 | 372 | 14 | `-base.C.A_DIFF.P *base.C.A_DIFF.A -base.C.T_OUT.P *base.C.T_OUT.A base.R.units base.R.sumP base.R.missing base.R.sumA *base.R.x *base.R.u *base.R.q *base.R.S_DIFF.P *base.R.S_DIFF.A -base.R.A_DIFF.P` |
| 42 | 372 | 5 | `*base.R.A_DIFF.A -base.R.T_OUT.P *base.R.T_OUT.A *base.R.F_MISSING.P *base.R.F_MISSING.A` |
| 43 | 373 | 14 | `links5 u.7.F_MISSING u.8.T_DATA u.7.alias1 u.7.alias2 -q.code q.open clean.x.primary clean.u.primary -fault.x.primary -fault.u.primary restore.x.S_DIFF restore.u.F_MISSING !fault.primaryPublication` |
| 43 | 394 | 14 | `clean.C.units clean.C.sumP clean.C.missing clean.C.sumA *clean.C.x *clean.C.S_DIFF.P *clean.C.S_DIFF.A -clean.C.A_DIFF.P *clean.C.A_DIFF.A -clean.C.T_OUT.P *clean.C.T_OUT.A clean.R.units clean.R.sumP clean.R.missing` |
| 43 | 394 | 14 | `clean.R.sumA *clean.R.x *clean.R.u *clean.R.q *clean.R.S_DIFF.P *clean.R.S_DIFF.A -clean.R.A_DIFF.P *clean.R.A_DIFF.A -clean.R.T_OUT.P *clean.R.T_OUT.A *clean.R.F_MISSING.P *clean.R.F_MISSING.A -clean.R.T_DATA.P *clean.R.T_DATA.A` |
| 43 | 394 | 14 | `*clean.rel.x.S_DIFF *clean.rel.x.A_DIFF *clean.rel.x.T_OUT *clean.rel.u.7 *clean.rel.u.8 fault.C.units fault.C.sumP fault.C.missing fault.C.sumA *fault.C.x -fault.C.S_DIFF.P *fault.C.S_DIFF.A -fault.C.A_DIFF.P *fault.C.A_DIFF.A` |
| 43 | 394 | 14 | `-fault.C.T_OUT.P *fault.C.T_OUT.A fault.R.units fault.R.sumP fault.R.missing fault.R.sumA *fault.R.x *fault.R.u *fault.R.q -fault.R.S_DIFF.P *fault.R.S_DIFF.A -fault.R.A_DIFF.P *fault.R.A_DIFF.A -fault.R.T_OUT.P` |
| 43 | 394 | 14 | `*fault.R.T_OUT.A -fault.R.F_MISSING.P *fault.R.F_MISSING.A -fault.R.T_DATA.P *fault.R.T_DATA.A *fault.rel.x.S_DIFF *fault.rel.x.A_DIFF *fault.rel.x.T_OUT *fault.rel.u.7 *fault.rel.u.8 restore.C.units restore.C.sumP restore.C.missing restore.C.sumA` |
| 43 | 394 | 14 | `*restore.C.x *restore.C.S_DIFF.P *restore.C.S_DIFF.A -restore.C.A_DIFF.P *restore.C.A_DIFF.A -restore.C.T_OUT.P *restore.C.T_OUT.A restore.R.units restore.R.sumP restore.R.missing restore.R.sumA *restore.R.x *restore.R.u *restore.R.q` |
| 43 | 394 | 14 | `*restore.R.S_DIFF.P *restore.R.S_DIFF.A -restore.R.A_DIFF.P *restore.R.A_DIFF.A -restore.R.T_OUT.P *restore.R.T_OUT.A *restore.R.F_MISSING.P *restore.R.F_MISSING.A -restore.R.T_DATA.P *restore.R.T_DATA.A *restore.rel.x.S_DIFF *restore.rel.x.A_DIFF *restore.rel.x.T_OUT *restore.rel.u.7` |
| 43 | 394 | 1 | `*restore.rel.u.8` |
| 44 | 374 | 6 | `-omega B.n B.d ?B.r I.empty P.empty` |
| 45 | 375 | 7 | `*I.received -P.received receipts.n receipts.d !partialOnly !full ?B.period` |
| 46 | 376 | 9 | `*S1 *X1 *U1 X1.multiplicity B.n B.d B.r cross.event cross.version` |
| 46 | 82 | 12 | `*a.I2 *a.I3 *a.P2 *a.P3 a.I.receipt a.P.receipt *b.I3 *b.I4 *b.P3 *b.P4 b.I.receipt b.P.receipt` |
| 47 | 377 | 4 | `a.separate b.separate ?mergedB -cross` |
| 47 | 82 | 12 | `*a.I2 *a.I3 *a.P2 *a.P3 a.I.receipt a.P.receipt *b.I3 *b.I4 *b.P3 *b.P4 b.I.receipt b.P.receipt` |
| 48 | 378 | 5 | `a.separate b.separate !merge a.v1 b.v1` |
| 48 | 82 | 12 | `*a.I2 *a.I3 *a.P2 *a.P3 a.I.receipt a.P.receipt *b.I3 *b.I4 *b.P3 *b.P4 b.I.receipt b.P.receipt` |
| 49 | 378 | 9 | `a.separate b.separate !merge a.v1 b.v2 a.P3.old b.P3.new old.b.v1 old.b.P3` |
| 49 | 82 | 12 | `*a.I2 *a.I3 *a.P2 *a.P3 a.I.receipt a.P.receipt *b.I3 *b.I4 *b.P3 *b.P4 b.I.receipt b.P.receipt` |
| 50 | 379 | 14 | `*S *X *U S.n S.d S.r X.n X.d X.r U.n U.d U.r totalExact S.display` |
| 50 | 379 | 3 | `X.display U.display totalDisplay` |
| 51 | 380 | 4 | `n d exact !midpoint` |
| 52 | 381 | 6 | `-currency !interpret header.range data.range old.range new.range` |
| 53 | 382 | 8 | `amount.first amount.duplicate -currency raw header.range data.range old.range new.range` |
| 54 | 383 | 5 | `I2.loc I2.cells I2.range old.range new.range` |
| 55 | 384 | 5 | `I2.loc I2.cells I2.range old.range new.range` |
| 56 | 385 | 6 | `region.begin region.end region.range ?count old.range new.range` |
| 57 | 403 | 14 | `I1.header P1.header *R.I2 *R.P2 *G.P2 *U.I2 -overlap union.I2 union.P2 -opaque I2.g I2.hold I2.owner I2.holdReason` |
| 57 | 403 | 7 | `I2.loc I2.limit I2.reassign BA.review lineage.n lineage.d ?allocation` |
| 57 | 404 | 14 | `P2.g P2.cp *candidate.CP2 *UP.CP2 UP.type UP.scope *union.CP2 -link.I2 *omega.UP *I.UP -Q -O -I2.unit -I2.outcome` |
| 57 | 404 | 1 | `-I2.reason` |
| 57 | 405 | 14 | `UP.match UP.matchScope UP.dup UP.statusP ~UP.pairStatus UP.gross UP.amount UP.currency ~UP.delta ~UP.bridge ~UP.time UP.dt UP.outcome UP.basis` |
| 57 | 405 | 7 | `UP.primary UP.site -UP.additional -confirmed *review.UP UP.question !globalMissing` |
| 57 | 406 | 14 | `recv.I recv.P recv.n recv.d assigned.n assigned.d P2.observed P2.verified I2.literal -I2.gross -pairs delta.d fee.d J.d` |
| 57 | 406 | 14 | `r.d time.d ?delta.r ?fee.r ?J.r ?r.r ?time.r Ni Ui B.n B.d B.r U.n U.d` |
| 57 | 406 | 4 | `U.r label !fullCoverage !fullKPI` |
| 57 | 407 | 13 | `condition.allocate condition.classify nextSnapshot old.I1.header old.P1.header old.R.I2 old.R.P2 old.G.P2 old.U.I2 old.hold old.g -old.overlap -old.opaque` |
| 58 | 387 | 5 | `fault.P2.mult fault.P3.mult P2.base7 P3.base8 countSame` |
| 59 | 388 | 14 | `*clean.I2.G *clean.P2.G *clean.P3.G clean.region *fault.P2.G *fault.P2.U overlap.P2 -fault.region missing.line missing.range P2.base7 old.range new.range ?regionCount` |

**Phạm vi P/A/V và lịch sử riêng** · S42.base, S43.clean/fault/restore theo W L372–373,394. Mỗi stage tách C/R, từng Unit, rel và code. 24 tọa độ V của x ứng với bốn trạng thái × hai population × ba mã S_DIFF, A_DIFF, T_OUT chưa đủ enumeration. Không sao chép site của S01. Chỉ trạng thái có đủ authority mới được kiểm absence.

<a id="tr11658"></a>

| Prefix | Members | Code có A | Code có P | Code có P vắng |
| --- | --- | --- | --- | --- |
| base.C | x | S_DIFF,A_DIFF,T_OUT | S_DIFF | A_DIFF,T_OUT |
| base.R | x,u,q | S_DIFF,A_DIFF,T_OUT,F_MISSING | S_DIFF,F_MISSING | A_DIFF,T_OUT |

<a id="tr11673"></a>

| Stage | Population | Unit | ΣP | Thiếu | ΣA |
| --- | --- | --- | --- | --- | --- |
| clean | C | 1 | 1 | 0 | 3 |
| clean | R | 3 | 2 | 1 | 5 |
| fault | C | 1 | 0 | 1 | 3 |
| fault | R | 3 | 0 | 3 | 5 |
| restore | C | 1 | 1 | 0 | 3 |
| restore | R | 3 | 2 | 1 | 5 |

<a id="tr11684"></a>

| Population | Members | Tập A từng code |
| --- | --- | --- |
| C | x | S_DIFF,A_DIFF,T_OUT |
| R | x,u,q | S_DIFF,A_DIFF,T_OUT,F_MISSING,T_DATA |

<a id="tr11716"></a>

| Phân loại | Số tọa độ |
| --- | --- |
| 4 trạng thái × 2 population × 21 code × 3 thuộc tính | 504 |
| P/A được định vị và V(F_MISSING) của S42 | 63 |
| Không có relation trong tập code đã xác định, cần kiểm absence | 411 |
| V với site u/7 hoặc u/8 có locator riêng | 6 |
| V của các code trên x chưa có enumeration site đầy đủ trong oracle variant | 24 |
| **Tổng** | **504** |

<a id="tr11755"></a>

| S | Version a | Version b | Disposition |
| --- | --- | --- | --- |
| 46 | v1 | v1 | Có cross proof, X1 xuất hiện một lần trong tập hợp |
| 47 | v1 | v1 | Chưa chứng minh overlap |
| 48 | v1 | v1 | Giữ báo cáo theo bản đã ghim |
| 49 | v1 | v2 | Giữ riêng hai phiên bản |

<a id="tr11799"></a>

| S | Side | Trước | Sau | Vùng cần kiểm |
| --- | --- | --- | --- | --- |
| 52 | I | [34,43) | [34,34) | Header [0,59), data [59,113) |
| 53 | I | [35,43) | [35,41) | Header [0,66), data [66,120) |
| 54 | I | [86,90) | [86,86) | I2 [68,118), 5 ô |
| 55 | I | [121,121) | [121,123) | I2 [68,124), 7 ô |
| 56 | I | [68,68) | [68,69) | [68,123), dòng 2 đến EOF |
| 59 | P | [172,172) | [172,175) | [172,175), dòng 4 đến EOF |

### 10.5. Version bổ sung và predecessor

Đối khóa gốc và mọi cạnh lịch sử trước khi chấp nhận đọc lại. Giữ v1 tại T cũ, không để claim tương lai đi ngược thời gian. Tại S49, a vẫn truy về S48/a/v1 với P3.s và B cũ, không áp disposition của b/v2 lên a/v1.

<a id="tr11883"></a>

| Scenario | v1 | v2 | Predecessor | Authority |
| --- | --- | --- | --- | --- |
| SC-05 | S13 | S14 | S14→S13 | W57,99–102,193,346 |
| SC-09 | S23 | S24 | S24→S23 | W57,117,202,355 |
| SC-12b | S35 | S36 | S36→S35 | W80,126–128,213,366 |
| SC-16c | S48 | S49 | S49→S48 | W82,154–158,225,378 |

<a id="tr11892"></a>

| Snapshot đọc | Nguồn lịch sử | Selector cần bảo toàn |
| --- | --- | --- |
| S14 | S13 | I2.ci, P2.cp2, P3.cp3, CIcount, CPcount, group, unitCount, B.n, B.d, B.r |
| S24 | S23 | d+1, M1, absence M2 |
| S36 | S35 | P2.pending, B |
| S49 | S48 | b.v1, b.P3 |
| S57 reread | S57/v1 | I1.header, P1.header, R.I2, R.P2, G.P2, U.I2, hold, g, absence overlap, absence opaque |

<a id="tr11908"></a>

| S | Selector phải không active | Căn cứ |
| --- | --- | --- |
| 13 | P2.g | W99 |
| 13 | P3.l | W99 |
| 35 | P2.s/2 | W126 |
| 36 | I2+P2.b của v1 | W80,128 |
| 49 | I3+P3.b của b mới | W158 |
| 57 | I2.x | W171 |
| 22 | P2.j cũ | W114 |
| 19 | P2.fee cũ | W105 |

### 10.6. Missing evidence và comparison eligibility

Global Expected Coverage = UNKNOWN DENOMINATOR. Tập OUT định vị được gồm 2.334 khóa W và 786 khóa variant. Trong 3.120 khóa có cả absence, lineage, điều kiện và hạn chế. Không cộng thêm IN, META, USE, MEAS hoặc group reference vào mẫu số. E3-L03 đủ cho chỉ mục đã xác định, chưa xác nhận toàn bộ expected nghiệp vụ. Reviewer chưa xác minh độc lập toàn bộ digest OUT.

<a id="ec-gap"></a>

| ID | Phạm vi | Tình trạng | Tác động | Receiver / Gate |
| --- | --- | --- | --- | --- |
| EC-G01 | S42/S43, V của x theo code/stage/population | U, 24 tọa độ | Không khẳng định số site chưa được variant chỉ rõ | Reviewer/PO, GAP-005 |
| EC-G02 | Runtime usage edge và target selector thực dùng | Chưa tồn tại thực thi | Không biết đầy đủ số usage runtime | Implementation/verification |
| EC-G03 | S02 receipt | G, PARTIAL | Không xác nhận receipt integrity lịch sử | REV-003E-09 |
| EC-G04 | S43,S58,S59 | G/R | Chưa có actual lock và quyền stimulus | OC12–14 và quyền riêng |
| EC-G05 | S46–49 | G, historical | Không xác nhận subreport actual đầy đủ | F/PO, reopening riêng |
| EC-G06 | S51 | D/R | Chưa chọn quy tắc midpoint | OQ-F-09 |
| EC-G07 | S56,S59 opaque region | I/U theo grain | Không tự gán số record | Source/DQ |
| EC-G08 | 154 UAT NO_DIRECT | G | Không có direct fixture để chạy đúng từng parent | PO/fixture authorization |
| EC-G09 | DQ-02.1 | DIRECT FIXTURE GAP | V05–07 không thay fixture trực tiếp còn thiếu | DQ/PO |
| EC-G10 | Usage có missing authority hoặc disputed claim | I/P | Không suy giá trị đại diện | Business owner/PO |
| EC-G11 | Independent execution | Chưa đủ eligibility | Lượt này đã tiếp xúc expected | ED-05 A |
| EC-G12 | Global assertion denominator | UNKNOWN | Chưa thể tính Expected Coverage toàn hệ thống | E/F/PO |

Muốn mở phần phụ thuộc cần authority riêng của PO cùng chứng cứ còn thiếu. Với EC-G01/10 cần xác nhận đường dẫn site hoặc issuer/claim theo phiên bản. EC-G02/12 cần danh mục endpoint, usage và applicability có thể đối chiếu đủ hai chiều. EC-G03/05 cần receipt hoặc subreport hợp lệ theo gate lịch sử. EC-G04/11 theo §11. EC-G06 chờ chính sách midpoint. EC-G07 cần chứng minh ranh giới byte. EC-G08/09 cần fixture được cấp quyền riêng. Chỉ chuyển phần đủ điều kiện cho receiver ở §32.

### 10.7. Reverse lookup

Trong ma trận, dấu chấm sau parent chỉ subcase của BU. Từ BU đi theo [§09](#e09) đến S và bảng sau. Đọc primary theo đúng subcase. Group reference giúp kiểm biên, không sinh thêm expected trực tiếp. Đối 71 quan hệ primary và 48 group, 50 snapshot có parent. S22 và S52–59 vẫn có nghĩa vụ theo W và DQ dù không có direct parent.

<a id="uat-snapshot"></a>

| S | Primary scope | Group reference |
| --- | --- | --- |
| 01 | E40,F25 | — |
| 02 | F08 | — |
| 03 | A13 | — |
| 04 | A16,F14.b | — |
| 05 | F09 | — |
| 06 | F09 | — |
| 07 | F09 | — |
| 08 | F14.a | — |
| 09 | F10 | — |
| 10 | D62,F11 | — |
| 11 | D20,F12 | — |
| 12 | F13 | — |
| 13 | D60.a,F19 | — |
| 14 | D60.b,F19 | — |
| 15 | F03 | — |
| 16 | E50,F15 | — |
| 17 | F15 | — |
| 18 | E28.a | — |
| 19 | B21 | — |
| 20 | B26 | — |
| 21 | D28,F06 | — |
| 22 | — | — |
| 23 | D41,F07 | — |
| 24 | D41,F07 | — |
| 25 | C05 | C06,C07,C25,F04 |
| 26 | C06,F04 | C05,C07,C25 |
| 27 | C07 | C05,C06,C25,F04 |
| 28 | C25 | C05,C06,C07,F04 |
| 29 | C09 | C13,C14,C17,F18 |
| 30 | C17 | C09,C13,C14,F18 |
| 31 | C13 | C09,C14,C17,F18 |
| 32 | C14 | C09,C13,C17,F18 |
| 33 | F18 | C09,C13,C14,C17 |
| 34 | D51 | — |
| 35 | D59.a | — |
| 36 | D59.b | — |
| 37 | D56.PS | D44,D45,D61,F16 |
| 38 | D44,F16 | D45,D56,D61 |
| 39 | D45,F16 | D44,D56,D61 |
| 40 | D61,F16 | D44,D45,D56 |
| 41 | D57,F20 | — |
| 42 | E49 | — |
| 43 | E51 | — |
| 44 | E11,F23 | — |
| 45 | E43,F23 | — |
| 46 | E44,F24 | — |
| 47 | E44,F24 | — |
| 48 | E44,F24 | — |
| 49 | E44,F24 | — |
| 50 | E37, nhánh ba phần | — |
| 51 | E37, presentation | — |
| 52 | — | — |
| 53 | — | — |
| 54 | — | — |
| 55 | — | — |
| 56 | — | — |
| 57 | — | — |
| 58 | — | — |
| 59 | — | — |

<a id="w-limit"></a>

| Parent | Selector được tham chiếu ở S01, bỏ tiền tố S01. |
| --- | --- |
| E40 | `K1.agg.omega K3.agg.ratio K5.agg.ratio K6a.agg.ratio VR.agg.sumA K9.agg.signed K9.agg.abs K11.agg.signed K11.agg.enough K11.agg.missing K12.agg.in K12.agg.out` |
| F25 | `K1.agg.s K1.agg.f K1.agg.x K1.agg.ui K1.agg.uq K1.agg.outside K3.agg.ratio K9.agg.signed K9.agg.abs K10Fee.agg.total K10J.agg.total K11.agg.signed K11.agg.covN K11.agg.covD K12.agg.in K12.agg.out K12.agg.missing K12.agg.maxAbs` |

Chỉ nối primary với khóa của đúng snapshot, dùng riêng hai danh sách trên cho S01 (BU E40, BU L781–783 và W L420). Bỏ hậu tố subcase khi đối parent nhưng bảo toàn điều kiện nhánh. Có 888 bộ (parent, S, verification-key) trong phạm vi. Liên kết kiểm chứng không cấp expected cho cả ca.

Chiều đảo bắt đầu bằng khóa OUT → object và attribute → dòng W cùng căn cứ membership, claim hoặc contribution → selector IN/META/USE và pin về cha → dòng S và nhánh BU nếu có. Kiểm source → key và key → source theo cả endpoint, thứ tự, version, purpose, role và số lần. So cả multiset trước khi chiếu distinct. Ghi riêng orphan, sai selector, version, thiếu, thừa, trùng và phần chưa phân giải. Không lấy tổng đúng để bỏ qua đổi thành viên.

Chuẩn đối chiếu R1 §4.12 cho riêng OUT là sắp tăng các chuỗi khóa hoàn chỉnh theo thứ tự ký tự, mã hóa UTF-8 với LF sau từng khóa kể cả khóa cuối. SHA-256 tham chiếu `d7eeb8f2cbd4d1f1687820c64b3aa23904f973285767c9c8c3af445793b3455b`. Kiểm riêng status, locator và khả năng áp dụng vì digest khóa không bao gồm các trường đó.

<a id="e11"></a>

## 11. Oracle Custody and Independence

**KNOWN ORACLE EXPOSURE** · Codex biên soạn đã tiếp xúc PACK. Không xác nhận tư cách clean executor cho phiên này. Theo A §15.1, VR, HU và ED-05 A, PO quyết định quyền theo lần, custodian kiểm allowlist và giữ oracle, executor độc lập chỉ nhận đầu vào sạch, bên so sánh và Reviewer kiểm đúng phạm vi được giao. Đổi thư mục hoặc dùng ignore không chứng minh cô lập.

<a id="custody"></a>

| ID | Control và điều kiện đề xuất | Evidence bắt buộc | Trường hợp chặn |
| --- | --- | --- | --- |
| OC01 | PO cấp quyền cho lần kiểm độc lập | Authorization ID, scope, version | Chưa có quyền |
| OC02 | Xác định separation of duties | Role assignment và quyền truy cập | Xung đột vai trò chưa xử lý |
| OC03 | Khai báo exposure | Declaration, lịch sử tiếp xúc và residual risk | Không đủ căn cứ độc lập |
| OC04 | Clean input allowlist | Danh mục file và trường được phép | Có oracle hoặc dữ liệu ngoài scope |
| OC05 | Rule excerpts được duyệt | Source, locator, version, nội dung cần thiết | Excerpt chứa đáp án scenario hoặc thiếu rule |
| OC06 | Transfer manifest | Identity, byte length, digest và version | Manifest sai hoặc thiếu |
| OC07 | Environment isolation | Access boundary, môi trường và context được kiểm tra | Có đường tiếp xúc oracle chưa được kiểm soát |
| OC08 | Transfer receipt | Người giao/nhận, thời điểm, digest đối chiếu | Thiếu biên nhận hoặc digest mismatch |
| OC09 | Executor declaration | Xác nhận phạm vi, input và hạn chế | Declaration không đủ hoặc sai thực tế |
| OC10 | Actual construction | Run identity, build, input và processing record | Đầu vào chưa được phép |
| OC11 | Completeness scope | Danh mục snapshot/assertion hoàn tất và còn thiếu | Không xác định được phạm vi actual |
| OC12 | Actual lock | Frozen actual manifest, digest, length, receipt, predecessor | Chưa chứng minh bất biến |
| OC13 | Authorized oracle release | Quyền PO, thời điểm, bên nhận và oracle version | OC12 chưa đạt hoặc thiếu quyền |
| OC14 | Authorized comparison | Định danh actual/oracle đã khóa và comparison authorization | Sai version hoặc vượt scope |
| OC15 | Mismatch register | Assertion ID, expected reference, observation, impact | Sai khác không truy vết được |
| OC16 | Independent review | Reviewer record, findings và limitation | Thiếu bằng chứng review cần thiết |
| OC17 | Evidence retention | Inventory và quyền lưu giữ, lịch sử version | Mất khả năng truy lại bằng chứng |
| OC18 | PO closure | Quyết định PO và exception còn lại | Chưa có quyết định |

Thứ tự bắt buộc là OC12 ACTUAL LOCK → OC13 AUTHORIZED ORACLE RELEASE → OC14 AUTHORIZED COMPARISON. Đối người giao và nhận, thời điểm, quyền truy cập, bối cảnh, digest hai đầu, phạm vi partial và predecessor. Nếu sai manifest, thiếu receipt, có exposure hoặc release sớm thì dừng phần phụ thuộc, bảo toàn bằng chứng, ghi invalidation và chuyển PO. Không sửa bản đã khóa. Gắn phiên bản mới với predecessor nếu được phép làm lại. §26 quy định rà lại hiệu lực. Không mở actual, chuyển giao, khóa, release hay so sánh trong E.4.

<a id="e12"></a>

## 12. Source and Raw Verification

Theo SS L20–26 và C L480–515, đối hai CSV độc lập với khai báo. Sáu tên yêu cầu là transaction_id, reference_id, amount, currency, status và transaction_time. C1 giữ byte và bằng chứng giao nhận, C2 diễn giải và phân hoạch, C4 ghim bản nhận và projection. Kiểm cả bản hợp lệ, thiếu nguồn, file rỗng, header-only và lỗi sau khi đã có receipt.

<a id="tq849"></a>

| Đối tượng | Phương pháp kiểm | Evidence tương lai |
| --- | --- | --- |
| File identity | So phía, export/version, delivery proof, request binding | Declaration, request, delivery, receipt |
| Byte | So byte, length, digest và artifact gốc | Immutable byte artifact |
| Encoding | UTF-8 hợp lệ, BOM đầu file, malformed byte | Byte interval, decoding result |
| Header | Theo tên, bảo toàn ordinal, phát hiện thiếu/lặp/thừa | Header inventory, contract finding |
| Quoting | Embedded comma, newline, double quote, unclosed quote | Raw interval và logical record |
| Width | So số ô với header, không tự dịch hoặc điền cột | Record disposition |
| Literal | Giữ leading zero, whitespace, Unicode, dấu và offset | Raw và read-back value |
| Projection | Ghim parser, contract và locator revision | r, j, manifest và position |
| Evidence | Document, version, item, claim và issuer | Typed lineage, APP1/2 |

<a id="tq863"></a>

| Trạng thái | Kết quả cần kiểm |
| --- | --- |
| Missing file | Giữ expected slot, không tạo receipt cho file vắng |
| Zero-byte file | File thực nhận có byte length 0, giữ contract state và proof tương ứng |
| Header-only | Có header, không tự tạo data record |
| Confirmed empty period | Có căn cứ xác nhận kỳ rỗng, phân biệt count 0 với tỷ lệ không xác định |
| Malformed input | Giữ byte, error interval và phạm vi không thể diễn giải |
| Receipt-only | Cho phép đọc intake theo quyền, chưa tạo assessment giả |

- Các root interval `[lo,hi)` thuộc cùng projection phải rời nhau và phủ `[0,n)`.
- Child interval phải nằm trong parent tương ứng.
- Giữ ownership của BOM, delimiter và terminator.
- Không cộng lại độ dài child vào root.
- File 0 byte có miền byte rỗng.
- Vùng opaque giữ locator và lỗi. Không tự suy số occurrence.

Dựng tập đối chiếu từ artifact, receipt, projection và position đã ghim độc lập với ledger cần kiểm.

So theo `(r,j,v)`, locator và multiplicity. Kiểm được cả trường hợp một vị trí bị bỏ và vị trí khác bị lặp mà tổng số dòng không đổi.

Structural gap, overlap hoặc multiplicity sai phải chặn TX3 theo contract. Lỗi nguồn đã được giải trình đúng có thể tiếp tục phần độc lập.

Rà W L381–388,403–418 và C §§6–9 theo từng interval, kể cả BOM, CR/LF và dấu phân cách. Bằng chứng cần có danh sách vùng độc lập, ordinal, byte length, digest, owner, lý do hold, kết quả giải trình và membership đọc ngược. Giao dịch chưa phân bổ không tạo Unit hoặc amount chỉ vì có position. Đối chiếu cặp locator từ §14. Khi không chứng minh được biên record chỉ giữ phần có căn cứ, chặn kết luận phụ thuộc.

<a id="e13"></a>

## 13. Data Quality Verification

Mỗi dòng là hai nhánh kiểm riêng. Đối C L593–608 và R L239–254 theo (subcheck, V), sau đó V theo dòng DQ. Cột cuối là đường dẫn lịch sử. Thu input, locator, điều kiện, quan sát DQ, tác động theo owner và trạng thái sau xử lý. Khi lỗi phải kiểm cả phần độc lập vẫn được tiếp tục lẫn phần không đủ điều kiện. Phân biệt lỗi dữ liệu và lỗi thực hiện phép kiểm.

<a id="dq"></a>

| Subcheck | Bước và owner | FM và grain | Đạt / lỗi | Recovery và giới hạn | Fixture, nhánh | DQ đạt tại DQ | DQ lỗi tại DQ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| DQ-01.1 | P02/06/16, C1/C2/C5 | A18/20/30,E21, một expected slot | Đủ nguồn và xác nhận / vắng hoặc thiếu khai báo | Giữ inventory, F8 đến khi đủ nguồn | +01 −02, SC-15a/b | V01@L57 | V02@L58 |
| DQ-01.2 | P10–11, C3 | A12–14,B07/08/14, cặp × phép dùng | Đủ M/F/J cần thiết / thiếu khoản bắt buộc | Hoãn cầu nối, giữ phần khác, F3/F7 | +03 −04, SC-07a/b | V03@L72 | V04@L73 |
| DQ-02.1 | P03/06, C1/C2 | A05–07/31, export và position | Encoding, header, quote, số ô đúng / lỗi cấu trúc | Giữ vùng, chỉ hoãn phần ảnh hưởng, projection mới khi đủ | +05 −06/07, direct fixture hạn chế | V05@L87 | V06@L88, V07@L89 |
| DQ-02.2 | P06/10/13, C2/C3 | A01–04,B05,C03,D03/08, literal hoặc target code | Miền hợp lệ / sai giá trị hoặc mã đích | Giữ raw, F2, sửa bằng evidence hoặc version hợp lệ | +08 −09/10/43, SC-11a–e/13 | V08@L103 | V09@L104, V10@L105, V43@L106 |
| DQ-03.1 | P10–11, C3 | A08/12–14,B13/14,D04/05/07, claim × purpose | Lời nhất quán / conflict ảnh hưởng | Giữ từng lời, rút dependency, F3 | +11 −12/13, SC-08b/c | V11@L120 | V12@L121, V13@L122 |
| DQ-04.1 | P07–08, C2 | A10/11/22–28, original và occurrence | Nguyên vẹn hoặc event được phân loại đủ / đổi nội dung | Tính chung có điều kiện hoặc giữ riêng, reassess khi có L/X | +14/16 −15, SC-03a/b,04a/b | V14@L136, V16@L138 | V15@L137 |
| DQ-04.2 | P10/15, C3/C5 | A13/14,B07/08,E03/14, economic item | Một khoản đếm một lần / nhân khoản theo claim | Dừng tổng sai, đối lại U28/37, F6 nếu tạo membership lỗi | +17 −18, SC-08a | V17@L152 | V18@L153 |
| DQ-05.1 | P08–09, C2 | A02/04/09/26/28/30, competition set | H và liên kết hợp lệ / thiếu H hoặc chưa giải quyết đa ứng viên | Giữ single/group, F3, cần chứng cứ phân bổ | +19 −20/21, SC-01b/02a–d | V19@L167 | V20@L168, V21@L169 |
| DQ-06.1 | P10–11, C3 | A12,B06/09/14,C03,D03, phép so | Đúng currency, basis, event / sai hoặc thiếu miền | Tách unknown với outside, không tạo Δ/r/Δt sai | +22/46 −23/24, SC-06/07/11 | V22@L183, V46@L186 | V23@L184, V24@L185 |
| DQ-07.1 | P05/07/10, C2/C3 | A08/12/15–17/21,D03, claim use | Authority và T phù hợp / hết hiệu lực, thiếu issuer hoặc conflict | Giữ lời, không dùng ngoài purpose, reassessment | +25 −26/27, SC-09/12b | V25@L200 | V26@L201, V27@L202 |
| DQ-08.1 | P10–11, C3 | C01–06,E16, timestamp/cặp | Calendar, zone, precision, event đủ / thiếu | Không tính Δt khi chưa đủ, lấy ngày riêng | +28/30 −29, SC-10a–d/11a–e | V28@L216, V30@L218 | V29@L217 |
| DQ-09.1 | P14–16, C5 | A18/29/30,E01/04/18/21, scope/version | Phân hoạch, kỳ và dữ liệu được giải trình / thiếu phạm vi nguồn | Hoãn toàn kỳ hoặc measure phù hợp | +31/33 −32, SC-15a/b,17a/b | V31@L232, V33@L234 | V32@L233 |
| DQ-10.1 | P05/17/18, C4 | A21/26–28,E01/07/19/20, assessment version | Tái dựng đúng m/s / dùng membership hoặc claim của bản khác | F6/F9, không chốt hoặc trả sai bản | +34 −35, SC-05 | V34@L248 | V35@L249 |
| DQ-10.2 | P14–16, C5 | A18,E01/03/04/18–20, báo cáo giao nhau | Có chứng cứ phần giao và version / không hòa giải được | Giữ riêng, hoãn tổng hợp chung | +36 −37, SC-16a–c | V36@L263 | V37@L264 |
| DQ-11.1 | P06–17, C2–C5 | A05–07/27/30/31,D06/07,E03/04/14/16, từng vị trí và dependency | Đối tập, multiplicity, lineage đủ / mất, lặp hoặc gãy đường | F6 với structural completeness, F7 khi chỉ thiếu căn cứ nghiệp vụ đã biểu diễn | +38/44/47 −39/45, SC-00/01a/13 và đối chứng SC-19 | V38@L278, V44@L280, V47@L282 | V39@L279, V45@L281 |
| DQ-11.2 | P13–16, C3/C5 | D08–11,E02/11, Unit × code × site | Đúng primary, site, alias / Unit có mã thiếu primary | Rà grain, giữ Unit không có mã, không nhân citation | +40/41 −42, SC-13/14a/b | V40@L296, V41@L297 | V42@L298 |

11 nhóm, 16 subcheck, tối thiểu 32 nhánh, 47 trường hợp lịch sử gồm 23 quan sát DQ dương và 24 âm. Hồ sơ ghi 47 verification PASS vì phát hiện đúng lỗi cũng là hành vi cần chứng minh. DQ-02.1 DIRECT FIXTURE GAP theo R L264 và C G06 L2064. V05–07 và SC-18a–e chỉ là đối chứng liên quan.

<a id="tr01960"></a>

| Trường hợp | Scope |
| --- | --- |
| V05 | Đối chứng cấu trúc hợp lệ có trong lịch sử |
| V06–07 | Negative structural cases |
| SC-18a | Header thiếu currency |
| SC-18b | Header amount lặp và currency thiếu |
| SC-18c | Record 5 ô |
| SC-18d | Record 7 ô |
| SC-18e | Opaque region |

<a id="e14"></a>

## 14. Model Integrity Verification

Lấy B làm chuẩn vật lý, dùng C để kiểm đường xử lý và component chịu trách nhiệm. Từ nhóm xuống từng bảng, đối tên, grain, số cột, typed shape, PK và mọi U ngoài PK. Thử thay key bằng key cùng kiểu khác s hoặc đổi ordinal. So mỗi FK theo hai endpoint có thứ tự, cardinality và khả năng vắng. Kiểm read-back của row hợp lệ và rejection của sai phạm ở đúng boundary. Chờ VER1 để kết luận về enforcement, query plan và round-trip.

<a id="logical"></a>

| Nhóm | Grain | Bước | Field thành viên | Quan hệ theo RTM L100–113 |
| --- | --- | --- | --- | --- |
| G01 | Export, một bản/lần giao nhận có khai báo | P02–03 | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-E-005 | 1 bản có 0..n occurrence. Bản không có dữ liệu cần chứng cứ để xác nhận kỳ trống. |
| G02 | Occurrence, record/ô/vùng của projection | P03,06 | FLD-I-001, FLD-I-002, FLD-P-001, FLD-P-002, FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-A-008, FLD-A-012, FLD-I-003, FLD-I-004, FLD-P-003, FLD-P-004, FLD-B-001, FLD-B-002, FLD-I-006, FLD-P-006, FLD-C-001, FLD-C-002, FLD-I-005, FLD-P-005 | Thuộc đúng 1 export, liên hệ 0..1 gốc đã chứng minh. Nhiều giả thuyết vẫn mở. |
| G03 | Original, danh tính nguồn có chứng cứ | P07 | FLD-EV-003, FLD-EV-004, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 | Một gốc quan sát được dẫn về 1..n occurrence. Cùng gốc có thể có bản thay đổi. |
| G04 | Candidate, ứng viên một phía/s | P08 | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012 | Có ít nhất 1 occurrence. Khi gốc chưa rõ vẫn giữ ứng viên. Chỉ nhiều lần xuất cùng gốc nguyên vẹn mới được tính chung. |
| G05 | Unit, một phần tử phân hoạch/s | P09 | FLD-A-008, FLD-A-009, FLD-A-010, FLD-A-011, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005 | Mỗi ứng viên vào đúng 1 đơn vị. Cặp có 1 I và 1 P đủ căn cứ. Nhóm giữ mọi ứng viên cạnh tranh. Đơn lẻ giữ phía đã thấy. |
| G06 | Evidence, document/version/item/claim | P04–05,07–16 | FLD-EV-001, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-EV-012, FLD-EV-013, FLD-EV-014, FLD-EV-015 | Một phiếu có thể phục vụ nhiều quan sát. Một kết luận có thể cần nhiều phiếu. Kiểm hiệu lực riêng cho từng mục đích. |
| G07 | Fee/J, một khoản/giao dịch/s | P10–11,15 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-011, FLD-B-012, FLD-KPI-010, FLD-KPI-011 | Một khoản có thể có nhiều xác nhận. Khi thiếu chứng từ, số khoản thực còn thiếu có thể chưa biết. |
| G08 | Snapshot, generation và manifest | P05,17–20 | FLD-A-001, FLD-A-002, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | 0..n đơn vị. Bản sau liên kết bản trước, chứng cứ mới và thành viên thay đổi. |
| G09 | Assessment/outcome/basis theo chiều, cặp hoặc Unit | P11–12 | FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-001, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005, FLD-D-006, FLD-D-007 | Đúng 1 outcome và 1 basis cho mỗi đơn vị. Lần về các chiều, kể cả chiều còn mở. |
| G10 | Reason, một mã/Unit | P13 | FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-KPI-007 | 0..n mã/đơn vị, tối đa 1 primary. Có thể cần rà dù chưa có mã. |
| G11 | Reason occurrence, một vị trí/Unit/mã | P13,15 | FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-KPI-007 | Một Reason có thể dẫn tới nhiều vị trí. Hai lần đọc cùng vị trí chỉ cho một vị trí phân biệt. |
| G12 | Scope, bản khai/kỳ và expected sources | P01,05,14 | FLD-EV-011, FLD-A-001, FLD-A-002, FLD-A-010, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | Một phạm vi có nhiều lần chốt. Chưa rõ tư cách vào Q. Chồng lấn chưa chứng minh thì trình riêng. |
| G13 | Summary, bản/đại lượng | P14–16 | FLD-E-001, FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013, FLD-E-005 | Một bản có nhiều chỉ tiêu. Bản cập nhật dẫn về bản chốt. |
| G14 | Contribution, member/đại lượng | P15–16 | FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 | Grain theo chỉ tiêu. P(c) đếm đơn vị có primary c, A(c) đếm đơn vị có c, V(c) đếm vị trí phân biệt của c trên từng đơn vị. |

### 14.1. Đích kiểm từng bảng và khóa

Từ B L368–412. Tách các cột theo token tên và kiểu. Giữ cả thành phần PK và thứ tự của 20 UNIQUE. Đếm 45 PK trên 45 bảng, 355 cột. Các locator L nội bộ ở cột grain thuộc mô hình B.

<a id="physical"></a>

| ID · bảng | Grain · trách nhiệm · nguồn | Số cột | Cột và kiểu | PK | U ngoài PK |
| --- | --- | --- | --- | --- | --- |
| 01 `artifact` | Một nội dung byte bất biến, C4 · L1 | 4 | `a:TEXT` `digest:TEXT` `nbytes:INTEGER` `bytes:BLOB` | `a` | — |
| 02 `scope_version` | Một bản khai scope/kỳ, BA/C1 · L1 | 7 | `p:TEXT` `scope_label:TEXT` `period_c:TEXT?` `declaration:TEXT` `owner:TEXT?` `prior_p:TEXT?` `scope_root:TEXT` | `p` | `scope_root,p` |
| 03 `source_export` | Một bản xuất đã phân biệt theo khai báo, C1 · L1 | 5 | `x:TEXT` `side:TEXT` `label:TEXT?` `src_version:TEXT?` `declaration:TEXT` | `x` | — |
| 04 `delivery` | Một lần giao thực đã phân biệt, C1/C4 · L1 | 8 | `d:TEXT` `x:TEXT` `p:TEXT?` `identity_ns:TEXT` `identity_token:TEXT` `proof:TEXT` `observed:TEXT?` `view_key:TEXT?` | `d` | `identity_ns,identity_token` |
| 05 `request` | Một ý định đã xác nhận, C4 · L3 | 6 | `q:TEXT` `intent:TEXT` `binding:BLOB` `state:TEXT` `d:TEXT?` `detail:TEXT?` | `q` | — |
| 06 `request_part` | Một phần payload của một sự kiện gửi, C1/C4 · L3 | 5 | `q:TEXT` `e:INTEGER` `part:TEXT` `a:TEXT` `role:TEXT` | `q,e,part` | — |
| 07 `receipt` | Xác nhận giao và byte đã nhận, C1/C4 · L1 | 7 | `r:TEXT` `d:TEXT` `a:TEXT` `encoding:TEXT?` `bom:INTEGER?` `contract_state:TEXT` `received:TEXT` | `r` | `d` |
| 08 `raw_position` | Header/record/field/vùng lỗi của đúng lần nhận, C1 · L1 | 15 | `v:TEXT` `r:TEXT` `parent_v:TEXT?` `locator:TEXT` `kind:TEXT` `ordinal:INTEGER?` `name:TEXT?` `literal:TEXT?` `byte_lo:INTEGER` `byte_hi:INTEGER` `line_lo:INTEGER?` `line_hi:INTEGER?` `parse_error:TEXT?` `source_v:TEXT?` `j:TEXT` | `v` | `j,locator + j,v` |
| 09 `evidence_document` | Một hồ sơ phiếu phân biệt được, chủ phiếu/C1 · L2 | 3 | `doc:TEXT` `issuer_namespace:TEXT?` `label:TEXT` | `doc` | — |
| 10 `evidence_version` | Một bản phiếu nguyên byte, C1 · L2 | 9 | `ev:TEXT` `doc:TEXT` `a:TEXT` `q:TEXT?` `version_literal:TEXT?` `predecessor_ev:TEXT?` `observed:TEXT?` `available:TEXT?` `locator:TEXT` | `ev` | `doc,ev` |
| 11 `evidence_item` | Một mục định vị được trong bản phiếu, C1 · L2 | 6 | `ei:TEXT` `ev:TEXT` `item_locator:TEXT` `parent_locator:TEXT?` `purpose:TEXT?` `target_literal:TEXT?` | `ei` | `ev,item_locator` |
| 12 `claim` | Một lời hoặc phần lời tại đúng mục, chủ phiếu · L2 | 13 | `c:TEXT` `ei:TEXT` `word_no:INTEGER` `part:TEXT` `verbatim:TEXT` `issuer:TEXT?` `side:TEXT?` `target_literal:TEXT?` `purpose:TEXT?` `effective_from:TEXT?` `effective_to:TEXT?` `observed:TEXT?` `available:TEXT?` | `c` | `ei,word_no,part` |
| 13 `claim_change` | Một thao tác lên một phần lời, ở bản có tác động, C1/C2 · L2 | 8 | `ch:TEXT` `c:TEXT` `predecessor_c:TEXT?` `operation:TEXT` `part:TEXT` `reason:TEXT?` `locator:TEXT` `effect_ev:TEXT` | `ch` | — |
| 14 `manifest` | Một bộ input cố định và phiên bản quy tắc, C4 · L4 | 10 | `m:TEXT` `p:TEXT` `cutoff:TEXT` `rule_a:TEXT` `map_a:TEXT` `config_a:TEXT` `identity_digest:TEXT` `rule_version:TEXT` `map_version:TEXT` `config_version:TEXT` | `m` | — |
| 15 `source_slot` | Một mục kiểm kê của manifest, C1/C4 · L4 | 8 | `m:TEXT` `slot:TEXT` `side:TEXT` `expected_ref:TEXT` `state:TEXT` `declaration:TEXT` `expectation:TEXT?` `view_key:TEXT?` | `m,slot` | — |
| 16 `slot_receipt` | Một receipt được chọn cho slot, C4 · L4 | 3 | `m:TEXT` `slot:TEXT` `r:TEXT` | `m,slot,r` | — |
| 17 `manifest_claim` | Một lời trong inventory của manifest cùng disposition lựa chọn, C4 · L4 | 4 | `m:TEXT` `c:TEXT` `selection:TEXT` `reason:TEXT?` | `m,c` | — |
| 18 `run` | Một đánh giá có chủ đích cùng predecessor, C4 · L3 | 6 | `g:TEXT` `q:TEXT` `m:TEXT` `previous_s:TEXT?` `version_label:TEXT` `rationale:TEXT` | `g` | `q` |
| 19 `attempt` | Một lần thực hiện của run, C4 · L3 | 7 | `g:TEXT` `t:INTEGER` `state:TEXT` `stop_at:TEXT?` `error:TEXT?` `started:TEXT` `ended:TEXT?` | `g,t` | — |
| 20 `snapshot` | Một generation làm việc hoặc đã chốt, C4 · L3 | 5 | `s:TEXT` `g:TEXT` `t:INTEGER` `state:TEXT` `sealed:TEXT?` | `s` | `g,t + g [committed]` |
| 21 `source_original` | Một danh tính nguồn đã phân biệt theo namespace/phía, C2 · L5 | 4 | `o:TEXT` `side:TEXT` `namespace:TEXT` `source_key:TEXT` | `o` | `side,namespace,source_key` |
| 22 `business_object` | Một đối tượng có chứng từ trong K — đối tượng phạm vi, giao dịch của khoản, hoặc mô hình thu, C2/C3 · L6 | 6 | `s:TEXT` `z:TEXT` `identity_literal:TEXT` `label:TEXT?` `object_kind:TEXT` `object_token:TEXT` | `s,z` | `s,object_kind,object_token` |
| 23 `recon_unit` | Một phần tử phân hoạch trong K, C2 · L6 | 6 | `s:TEXT` `u:TEXT` `kind:TEXT` `scope_state:TEXT?` `z:TEXT?` `limit_note:TEXT?` | `s,u` | `s,z [z hiện hữu]` |
| 24 `candidate` | Một ứng viên ở một phía trong K, C2 · L6 | 4 | `s:TEXT` `k:TEXT` `side:TEXT` `u:TEXT?` | `s,k` | — |
| 25 `raw_review` | Một record nguồn được rà trong K, gồm trạng thái gán và diễn giải từng phía, C2/C3 · L6 | 24 | `s:TEXT` `v:TEXT` `o:TEXT?` `k:TEXT?` `identity_state:TEXT` `integrity_state:TEXT` `duplicate_state:TEXT` `assignment_reason:TEXT?` `owner:TEXT?` `amount:TEXT?` `currency:TEXT?` `basis:TEXT?` `direction:TEXT?` `money_state:TEXT` `event:TEXT?` `zone:TEXT?` `offset_literal:TEXT?` `precision_literal:TEXT?` `instant:TEXT?` `business_date:TEXT?` `time_state:TEXT` `status_norm:TEXT?` `status_map:TEXT?` `status_state:TEXT` | `s,v` | — |
| 26 `dimension` | Một kết quả chiều trên Unit trong K, C3 · L7 | 8 | `s:TEXT` `u:TEXT` `dim:TEXT` `applicability:TEXT` `state:TEXT` `result:TEXT?` `basis_role:TEXT?` `rule_key:TEXT` | `s,u,dim` | — |
| 27 `pair_value` | Một đại lượng tiền/thời gian cấp cặp trong K, C3 · L7 | 7 | `s:TEXT` `u:TEXT` `quantity:TEXT` `state:TEXT` `money:TEXT?` `elapsed:TEXT?` `explanation:TEXT?` | `s,u,quantity` | — |
| 28 `financial_item` | Một khoản đã phân biệt của giao dịch trong K, C3 · L7 | 12 | `s:TEXT` `f:TEXT` `u:TEXT` `txn_ref:TEXT` `item_ref:TEXT` `item_kind:TEXT?` `direction:TEXT?` `currency:TEXT?` `model_ref:TEXT?` `state:TEXT` `money:TEXT?` `item_ns:TEXT` | `s,f` | `s,txn_ref,item_ns,item_ref` |
| 29 `outcome` | Một kết luận và basis cho Unit, C3 · L7 | 6 | `s:TEXT` `u:TEXT` `outcome_code:TEXT` `dt:TEXT` `step:INTEGER` `basis:TEXT` | `s,u` | — |
| 30 `reason` | Một code của một Unit, C3 · L7 | 5 | `s:TEXT` `u:TEXT` `code:TEXT` `role:TEXT` `certainty:TEXT` | `s,u,code` | `s,u [primary]` |
| 31 `site` | Một vị trí phát sinh có ngữ cảnh, C2/C3 · L7 | 13 | `s:TEXT` `l:TEXT` `locator:TEXT` `kind:TEXT` `v:TEXT?` `c:TEXT?` `u:TEXT?` `dim:TEXT?` `m:TEXT?` `slot:TEXT?` `path:TEXT` `site_token:TEXT` `ei:TEXT?` | `s,l` | `s,site_token` |
| 32 `reason_position` | Một vị trí phân biệt của một reason, C3 · L7 | 4 | `s:TEXT` `u:TEXT` `code:TEXT` `l:TEXT` | `s,u,code,l` | — |
| 33 `endpoint` | Một đích có kiểu và FK thực, dùng cho lineage/member trong K, C4 · L8 | 23 | `s:TEXT` `h:TEXT` `kind:TEXT` `identity_token:TEXT` `v:TEXT?` `o:TEXT?` `k:TEXT?` `u:TEXT?` `dim:TEXT?` `code:TEXT?` `l:TEXT?` `f:TEXT?` `z:TEXT?` `m:TEXT?` `slot:TEXT?` `r:TEXT?` `c:TEXT?` `quantity:TEXT?` `out_u:TEXT?` `kpi:TEXT?` `measure:TEXT?` `member_h:TEXT?` `issue:TEXT?` | `s,h` | `s,kind,identity_token` |
| 34 `basis_link` | Một lần dùng input cho target theo purpose/rule, component sản xuất cạnh · L8 | 14 | `s:TEXT` `edge_no:INTEGER` `target:TEXT` `input:TEXT` `purpose:TEXT` `rule_key:TEXT` `mapping_key:TEXT?` `state:TEXT` `note:TEXT?` `producer:TEXT` `verified_by:TEXT?` `verified_at:TEXT?` `target_attr:TEXT` `input_attr:TEXT` | `s,target,edge_no` | — |
| 35 `dq_issue` | Một finding DQ tại site và K, component sở hữu subcheck · L8 | 8 | `s:TEXT` `issue:TEXT` `check_code:TEXT` `l:TEXT` `state:TEXT` `owner:TEXT?` `impact:TEXT` `detail:TEXT` | `s,issue` | — |
| 36 `report_metric` | Một đại lượng báo cáo, quần thể và quyết định publication trong K, C5 · L9 | 15 | `s:TEXT` `kpi:TEXT` `measure:TEXT` `population:TEXT` `member_kind:TEXT` `state:TEXT` `numerator:INTEGER?` `denominator:INTEGER?` `money:TEXT?` `elapsed:TEXT?` `enough:INTEGER?` `missing:INTEGER?` `outside:INTEGER?` `publication:TEXT` `withholding:TEXT?` | `s,kpi,measure` | — |
| 37 `contribution` | Một member của một đại lượng trong K, C5 · L9 | 9 | `s:TEXT` `kpi:TEXT` `measure:TEXT` `h:TEXT` `eligibility:TEXT` `in_num:INTEGER` `in_den:INTEGER` `money:TEXT?` `elapsed:TEXT?` | `s,kpi,measure,h` | — |
| 38 `contribution_cause` | Một căn cứ/lý do đủ, thiếu hoặc ngoài của member, C5 · L9 | 8 | `s:TEXT` `kpi:TEXT` `measure:TEXT` `h:TEXT` `n:INTEGER` `input:TEXT?` `issue:TEXT?` `detail:TEXT` | `s,kpi,measure,h,n` | — |
| 39 `request_event` | Một lần trình request, kể cả retry hoặc payload xung đột, C4 · L3 | 6 | `q:TEXT` `e:INTEGER` `presented_binding:BLOB` `seen:TEXT` `disposition:TEXT` `detail:TEXT?` | `q,e` | — |
| 40 `expected_source` | Một nguồn khai báo cho scope-version trước khi chạy, BA/C1 · L1 | 4 | `p:TEXT` `expectation:TEXT` `side:TEXT` `declaration:TEXT` | `expectation` | — |
| 41 `review_note` | Một ghi nhận/câu hỏi của người rà trên Unit trong K, nghiệp vụ/C3 · L7 | 8 | `s:TEXT` `u:TEXT` `n:INTEGER` `c:TEXT?` `state:TEXT` `question:TEXT?` `owner:TEXT?` `l:TEXT?` | `s,u,n` | — |
| 42 `manifest_change` | Một thao tác evidence thuộc đúng bộ input của bản đánh giá, C4 · L4 | 2 | `m:TEXT` `ch:TEXT` | `m,ch` | — |
| 43 `raw_projection` | Một phép đọc của receipt với parser, contract và quy tắc locator đã ghim, C1/C4 · L1 | 8 | `j:TEXT` `r:TEXT` `parser_rev:TEXT` `parser_a:TEXT` `contract_rev:TEXT` `contract_a:TEXT` `locator_rev:TEXT` `state:TEXT` | `j` | `r,j + r,parser_rev,parser_a,contract_rev,contract_a,locator_rev` |
| 44 `manifest_receipt` | Một receipt kèm projection được chọn trong manifest và quyết định tiếp nhận, C4 · L4 | 6 | `m:TEXT` `r:TEXT` `j:TEXT` `admission:TEXT` `why:TEXT?` `check_proof:TEXT?` | `m,r` | — |
| 45 `raw_ledger` | Một vị trí bắt buộc kiểm kê ở snapshot và cách xử lý, C1/C2/C4 · L6 | 6 | `s:TEXT` `v:TEXT` `disposition:TEXT` `why:TEXT?` `owner:TEXT?` `impact:TEXT?` | `s,v` | — |

### 14.2. Tham chiếu, constraint và chỉ mục

Ký hiệu §9 trong bảng FK và CK dưới đây dẫn đến B §9. Kiểm 110 FK tại B L422–531. Mỗi đầu mút phải tồn tại, khóa đích phải đúng PK hoặc U, giữ thứ tự và phạm vi. Đối từng mã CHECK trong nhóm theo thứ tự tại B L890–900, tách 41 CK khỏi TX, APP và VER. Với 14 index kiểm cả prefix và các cột sau prefix.

<a id="fk"></a>

| FK | Con | Cha | Khóa đích | Đi | Về | Loại | Phạm vi |
| --- | --- | --- | --- | --- | --- | --- | --- |
| F02.1 | `02(scope_root,prior_p)` | `02(scope_root,p)` | U02 | 0..1 (prior_p) | 0..n | N | L1 → L1 |
| F02.2 | `02(declaration)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F02.3 | `02(scope_root)` | `02(p)` | PK02 | 1 | 0..n | N | L1 → L1 |
| F03.1 | `03(declaration)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F04.1 | `04(x)` | `03(x)` | PK03 | 1 | 0..n | N | L1 → L1 |
| F04.2 | `04(p)` | `02(p)` | PK02 | 0..1 (p) | 0..n | N | L1 → L1 |
| F04.3 | `04(proof)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F05.1 | `05(d)` | `04(d)` | PK04 | 0..1 (d) | 0..n | N | L3 → L1 |
| F06.1 | `06(q,e)` | `39(q,e)` | PK39 | 1 | 0..n | I | L3 → L3 |
| F06.2 | `06(a)` | `01(a)` | PK01 | 1 | 0..n | N | L3 → L1 |
| F07.1 | `07(d)` | `04(d)` | PK04 | 1 | 0..1 | N | L1 → L1 |
| F07.2 | `07(a)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F08.1 | `08(r,j)` | `43(r,j)` | U43 | 1 | 0..n | N | đúng r,j |
| F08.2 | `08(j,parent_v)` | `08(j,v)` | U08 | 0..1 (parent_v) | 0..n | N | parent cùng j |
| F08.3 | `08(source_v)` | `08(v)` | PK08 | 0..1 (source_v) | 0..n | N | chứng cứ view nguồn |
| F10.1 | `10(doc)` | `09(doc)` | PK09 | 1 | 0..n | N | L2 → L2 |
| F10.2 | `10(a)` | `01(a)` | PK01 | 1 | 0..n | N | L2 → L1 |
| F10.3 | `10(q)` | `05(q)` | PK05 | 0..1 (q) | 0..n | N | L2 → L3 |
| F10.4 | `10(doc,predecessor_ev)` | `10(doc,ev)` | U10 | 0..1 (predecessor_ev) | 0..n | N | L2 → L2 |
| F11.1 | `11(ev)` | `10(ev)` | PK10 | 1 | 0..n | N | L2 → L2 |
| F12.1 | `12(ei)` | `11(ei)` | PK11 | 1 | 0..n | N | L2 → L2 |
| F13.1 | `13(c)` | `12(c)` | PK12 | 1 | 0..n | N | L2 → L2 |
| F13.2 | `13(predecessor_c)` | `12(c)` | PK12 | 0..1 (predecessor_c) | 0..n | N | L2 → L2 |
| F13.3 | `13(effect_ev)` | `10(ev)` | PK10 | 1 | 0..n | N | L2 → L2 |
| F14.1 | `14(p)` | `02(p)` | PK02 | 1 | 0..n | N | L4 → L1 |
| F14.2 | `14(rule_a)` | `01(a)` | PK01 | 1 | 0..n | N | L4 → L1 |
| F14.3 | `14(map_a)` | `01(a)` | PK01 | 1 | 0..n | N | L4 → L1 |
| F14.4 | `14(config_a)` | `01(a)` | PK01 | 1 | 0..n | N | L4 → L1 |
| F15.1 | `15(m)` | `14(m)` | PK14 | 1 | 0..n | I | L4 → L4 |
| F15.2 | `15(expectation)` | `40(expectation)` | PK40 | 0..1 (expectation) | 0..n | N | L4 → L1 |
| F15.3 | `15(declaration)` | `01(a)` | PK01 | 1 | 0..n | N | L4 → L1 |
| F16.1 | `16(m,slot)` | `15(m,slot)` | PK15 | 1 | 0..n | I | L4 → L4 |
| F16.2 | `16(m,r)` | `44(m,r)` | PK44 | 1 | 0..n | I | receipt ghim cùng m |
| F17.1 | `17(m)` | `14(m)` | PK14 | 1 | 0..n | I | L4 → L4 |
| F17.2 | `17(c)` | `12(c)` | PK12 | 1 | 0..n | I | L4 → L2 |
| F18.1 | `18(q)` | `05(q)` | PK05 | 1 | 0..1 | N | L3 → L3 |
| F18.2 | `18(m)` | `14(m)` | PK14 | 1 | 0..n | N | L3 → L4 |
| F18.3 | `18(previous_s)` | `20(s)` | PK20 | 0..1 (previous_s) | 0..n | N | tiền nhiệm đã chốt |
| F19.1 | `19(g)` | `18(g)` | PK18 | 1 | 0..n | I | L3 → L3 |
| F20.1 | `20(g,t)` | `19(g,t)` | PK19 | 1 | 0..1 | N | L3 → L3 |
| F22.1 | `22(s)` | `20(s)` | PK20 | 1 | 0..n | I | L6 → L3 |
| F23.1 | `23(s)` | `20(s)` | PK20 | 1 | 0..n | I | L6 → L3 |
| F23.2 | `23(s,z)` | `22(s,z)` | PK22 | 0..1 (z) | 0..1 | N | U23 khi z có giá trị |
| F24.1 | `24(s)` | `20(s)` | PK20 | 1 | 0..n | I | L6 → L3 |
| F24.2 | `24(s,u)` | `23(s,u)` | PK23 | 0..1 (u) | 0..n | N | R06, TX3 |
| F25.1 | `25(s)` | `20(s)` | PK20 | 1 | 0..n | I | L6 → L3 |
| F25.2 | `25(s,v)` | `45(s,v)` | PK45 | 1 | 0..1 | I | L6 → L6 |
| F25.3 | `25(o)` | `21(o)` | PK21 | 0..1 (o) | 0..n | N | L6 → L5 |
| F25.4 | `25(s,k)` | `24(s,k)` | PK24 | 0..1 (k) | 0..n | N | R05, TX3 |
| F26.1 | `26(s,u)` | `23(s,u)` | PK23 | 1 | 0..n | I | L7 → L6 |
| F27.1 | `27(s,u)` | `23(s,u)` | PK23 | 1 | 0..n | I | L7 → L6 |
| F28.1 | `28(s)` | `20(s)` | PK20 | 1 | 0..n | I | L7 → L3 |
| F28.2 | `28(s,u)` | `23(s,u)` | PK23 | 1 | 0..n | N | L7 → L6 |
| F28.3 | `28(s,txn_ref)` | `22(s,z)` | PK22 | 1 | 0..n | N | L7 → L6 |
| F28.4 | `28(s,model_ref)` | `22(s,z)` | PK22 | 0..1 (model_ref) | 0..n | N | L7 → L6 |
| F29.1 | `29(s,u)` | `23(s,u)` | PK23 | 1 | 0..1 | I | L7 → L6 |
| F30.1 | `30(s,u)` | `23(s,u)` | PK23 | 1 | 0..n | I | L7 → L6 |
| F31.1 | `31(s)` | `20(s)` | PK20 | 1 | 0..n | I | L7 → L3 |
| F31.2 | `31(v)` | `08(v)` | PK08 | 0..1 (v) | 0..n | N | CK31 + APP2, site §9 |
| F31.3 | `31(c)` | `12(c)` | PK12 | 0..1 (c) | 0..n | N | CK31 + APP2, site §9 |
| F31.4 | `31(s,u)` | `23(s,u)` | PK23 | 0..1 (u) | 0..n | N | CK31 + APP2, site §9 |
| F31.5 | `31(s,u,dim)` | `26(s,u,dim)` | PK26 | 0..1 (u,dim) | 0..n | N | CK31 + APP2, site §9 |
| F31.6 | `31(m,slot)` | `15(m,slot)` | PK15 | 0..1 (m,slot) | 0..n | N | CK31 + APP2, site §9 |
| F31.7 | `31(ei)` | `11(ei)` | PK11 | 0..1 (ei) | 0..n | N | CK31 + APP2, site §9 |
| F32.1 | `32(s,u,code)` | `30(s,u,code)` | PK30 | 1 | 0..n | I | L7 → L7 |
| F32.2 | `32(s,l)` | `31(s,l)` | PK31 | 1 | 0..n | I | L7 → L7 |
| F33.1 | `33(s)` | `20(s)` | PK20 | 1 | 0..n | I | L8 → L3 |
| F33.2 | `33(v)` | `08(v)` | PK08 | 0..1 (v) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.3 | `33(o)` | `21(o)` | PK21 | 0..1 (o) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.4 | `33(s,k)` | `24(s,k)` | PK24 | 0..1 (k) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.5 | `33(s,u)` | `23(s,u)` | PK23 | 0..1 (u) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.6 | `33(s,u,dim)` | `26(s,u,dim)` | PK26 | 0..1 (u,dim) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.7 | `33(s,u,code)` | `30(s,u,code)` | PK30 | 0..1 (u,code) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.8 | `33(s,l)` | `31(s,l)` | PK31 | 0..1 (l) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.9 | `33(s,u,code,l)` | `32(s,u,code,l)` | PK32 | 0..1 (u,code,l) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.10 | `33(s,f)` | `28(s,f)` | PK28 | 0..1 (f) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.11 | `33(s,z)` | `22(s,z)` | PK22 | 0..1 (z) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.12 | `33(m,slot)` | `15(m,slot)` | PK15 | 0..1 (m,slot) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.13 | `33(r)` | `07(r)` | PK07 | 0..1 (r) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.14 | `33(c)` | `12(c)` | PK12 | 0..1 (c) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.15 | `33(s,u,quantity)` | `27(s,u,quantity)` | PK27 | 0..1 (u,quantity) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.16 | `33(s,out_u)` | `29(s,u)` | PK29 | 0..1 (out_u) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.17 | `33(s,kpi,measure)` | `36(s,kpi,measure)` | PK36 | 0..1 (kpi,measure) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.18 | `33(s,kpi,measure,member_h)` | `37(s,kpi,measure,h)` | PK37 | 0..1 (kpi,measure,member_h) | 0..n | N | CK33 + APP2, nhánh §9 |
| F33.19 | `33(s,issue)` | `35(s,issue)` | PK35 | 0..1 (issue) | 0..n | N | CK33 + APP2, nhánh §9 |
| F34.1 | `34(s,target)` | `33(s,h)` | PK33 | 1 | 0..n | I | L8 → L8 |
| F34.2 | `34(s,input)` | `33(s,h)` | PK33 | 1 | 0..n | N | L8 → L8 |
| F35.1 | `35(s,l)` | `31(s,l)` | PK31 | 1 | 0..n | N | L8 → L7 |
| F36.1 | `36(s)` | `20(s)` | PK20 | 1 | 0..n | I | L9 → L3 |
| F37.1 | `37(s,kpi,measure)` | `36(s,kpi,measure)` | PK36 | 1 | 0..n | I | L9 → L9 |
| F37.2 | `37(s,h)` | `33(s,h)` | PK33 | 1 | 0..n | I | L9 → L8 |
| F38.1 | `38(s,kpi,measure,h)` | `37(s,kpi,measure,h)` | PK37 | 1 | 0..n | I | L9 → L9 |
| F38.2 | `38(s,input)` | `33(s,h)` | PK33 | 0..1 (input) | 0..n | N | L9 → L8 |
| F38.3 | `38(s,issue)` | `35(s,issue)` | PK35 | 0..1 (issue) | 0..n | N | L9 → L8 |
| F39.1 | `39(q)` | `05(q)` | PK05 | 1 | 0..n | I | L3 → L3 |
| F40.1 | `40(p)` | `02(p)` | PK02 | 1 | 0..n | N | L1 → L1 |
| F40.2 | `40(declaration)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F41.1 | `41(s,u)` | `23(s,u)` | PK23 | 1 | 0..n | I | L7 → L6 |
| F41.2 | `41(c)` | `12(c)` | PK12 | 0..1 (c) | 0..n | N | L7 → L2 |
| F41.3 | `41(s,l)` | `31(s,l)` | PK31 | 0..1 (l) | 0..n | N | L7 → L7 |
| F42.1 | `42(m)` | `14(m)` | PK14 | 1 | 0..n | I | L4 → L4 |
| F42.2 | `42(ch)` | `13(ch)` | PK13 | 1 | 0..n | I | L4 → L2 |
| F43.1 | `43(r)` | `07(r)` | PK07 | 1 | 0..n | N | L1 → L1 |
| F43.2 | `43(parser_a)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F43.3 | `43(contract_a)` | `01(a)` | PK01 | 1 | 0..n | N | L1 → L1 |
| F44.1 | `44(m)` | `14(m)` | PK14 | 1 | 0..n | I | L4 → L4 |
| F44.2 | `44(r,j)` | `43(r,j)` | U43 | 1 | 0..n | N | ghim projection |
| F44.3 | `44(check_proof)` | `01(a)` | PK01 | 0..1 (check_proof) | 0..n | N | L4 → L1 |
| F45.1 | `45(s)` | `20(s)` | PK20 | 1 | 0..n | I | L6 → L3 |
| F45.2 | `45(v)` | `08(v)` | PK08 | 1 | 0..n | I | đối với 44 và tập bắt buộc |

<a id="checks"></a>

| ID | Yêu cầu và nơi kiểm | Đối chứng, giới hạn |
| --- | --- | --- |
| CK01/02/03/04 | Digest/length/bytes · predecessor khác chính `p`, root hợp lệ · side I/P · identity giao có namespace/token, view nếu biết | Byte sai encoding còn lưu · self-predecessor hoặc receipt sai phía không được xác nhận |
| CK05/06/07/08 | Miền intent/state, part có tên · BOM/contract state · vị trí đúng kind, `0≤lo≤hi`, cặp line bounds đồng hiện/vắng, locator thuộc projection | Root/field/opaque có biên rõ được giữ · biên ngược, thiếu một biên dòng hoặc parent sai projection bị phát hiện |
| CK10/11/12/13 | Evidence version không tự predecessor · item locator xác định · word ordinal/part hợp lệ · change operation và phần bị tác động theo catalog | `g.2,l.2` và issuer thiếu đều biểu diễn được · sai predecessor/operation hoặc đè hai mục thành một bị chặn |
| CK14/15/17/18/19/20 | Digest và revision đã ghim · slot side/state/expectation · selection · version label · attempt ordinal/state · sealed tương ứng state | Slot chưa nhận và attempt lỗi hợp lệ · draft mang dấu chốt bị chặn |
| CK21/22/23/24/25 | Side/namespace/gốc · object kind/token · Unit kind/scope · Candidate side · các state identity/integrity/duplicate/assignment/money/time/status độc lập, payload phù hợp | Q1 có 0 Candidate · I/2 của SC-19a giữ hold. Tạo Unit giả hoặc đổi invalid thành amount 0 vi phạm contract |
| CK26/27/28/29/30 | Sáu dimension và applicability · quantity/payload theo miền · khoản có namespace/ref, state cho phép descriptor tranh chấp và số chỉ khi đủ · miền DT/step/outcome/basis · role/certainty | J0 có phiếu · cùng item có thể tranh chấp. Hai primary hoặc elapsed ghi vào quantity tiền sai miền |
| CK31/33 | Discriminated shape §9, tuple hiện hữu đầy đủ, payload ngoài nhánh NULL, token canonical kiểm lại qua APP2 | Cùng site có hai citation · reason-position thiếu `l` hoặc token giải sang target khác phải từ chối |
| CK34/35 | Hai selector hiện hữu, purpose/state/producer hợp lệ, mapping khi là field nghiệp vụ · DQ có check code/state | Outcome và basis có hai selector · field không thuộc kind hoặc DQ code chưa định nghĩa bị từ chối |
| CK36/37/38 | Count không âm nếu có, lý do cho withholding, flag 0/1, payload theo membership, cause ordinal và căn cứ/GAP theo loại | Một member có hai cause vẫn đếm một · count âm hoặc withheld không có lý do trái contract |
| CK39/40/41 | Event ordinal/disposition · expected source side · review note ordinal/state | Retry conflict giữ event · expected P vẫn hiện khi vắng · note thuộc sai `s` bị chặn |
| CK43/44/45 | Version/cấu hình projection và state · admission hợp lệ, cách ly cần lý do · disposition đúng miền, phần chưa xử lý/ngoài/ảnh hưởng cần lý do, owner và impact phù hợp | Hai projection lịch sử có thể cùng byte · ghi đè projection cũ, nhận `j` của receipt khác hoặc bỏ vùng mờ bị phát hiện |

<a id="indexes"></a>

| Index | Thứ tự cột | Index | Thứ tự cột |
| --- | --- | --- | --- |
| I01 | 04(x,d) | I08 | 14(p,cutoff,m) |
| I02 | 25(s,o,v) | I09 | 05(d,q) |
| I03 | 25(s,k,v) | I10 | 37(s,h,kpi,measure) |
| I04 | 24(s,u,k) | I11 | 35(s,l,check_code) |
| I05 | 32(s,l,u,code) | I12 | 36(s,publication,kpi,measure) |
| I06 | 34(s,input,input_attr,target,target_attr) | I13 | 34(s,target,target_attr,edge_no) |
| I07 | 18(m,version_label,g) | I14 | 45(v,s) |

<a id="tq1033"></a>

| Contract | Phương pháp |
| --- | --- |
| R-A | So byte BLOB, digest, length và raw locator sau round-trip |
| M2 | So canonical integer TEXT, số nguyên exact, sorting và aggregate |
| T1 | So UTC canonical instant, precision literal, offset và exact elapsed |
| APP1 | Kiểm issuer, purpose, authority, effective time, availability |
| APP2 | Kiểm typed token, namespace, alias, membership và uniqueness |
| VER1 | Kiểm driver binding, FK từng connection, restore, crash và historical read |

### 14.3. Truy vết hai chiều

AP01 dùng 20 → 19 → 18 → 14 → 44(m,r,j) rồi 07 → 43(r,j) → 08(j,locator), U08(j,locator). Từ ledger đối 45(s,v). Khi một receipt có hai projection, kiểm đọc lại từng j theo parser và contract lịch sử. AP08 dùng I06 34(s,input,input_attr,target,target_attr) và I13 34(s,target,target_attr,edge_no). Giữ purpose, rule_key, mapping_key, producer, state, selector đã resolve và version. Bằng chứng cùng snapshot chưa chứng minh đã được sử dụng.

<a id="aps"></a>

| AP | Object | Kiểm thuận/ngược và negative |
| --- | --- | --- |
| 01 | Export → occurrence | Đúng projection theo manifest, reject locator thuộc j khác |
| 02 | Occurrence → Original | Đối member và source identity |
| 03 | Occurrence → Candidate | Tách null assignment và member thật |
| 04 | Candidate → Unit | Đúng s và cardinality |
| 05 | Unit → sáu chiều | Không thiếu assessment đã áp dụng |
| 06 | Unit → outcome/basis | Tách mã kết luận và bằng chứng |
| 07 | Unit → reason/site | Canonical site, primary/additional |
| 08 | Evidence → claim → usage | Hai selector và purpose |
| 09 | Khoản → claim | Không nhân tiền theo claim |
| 10 | Snapshot → manifest/predecessor | Đúng history chain |
| 11 | Scope → Summary | Đúng kỳ, cutoff và version |
| 12 | Contribution → member | Đúng measure và endpoint kind |
| 13 | Request → receipt/run | Đúng binding |
| 14 | Run → attempt/snapshot | Nhiều attempt, tối đa một committed |
| 15 | DQ issue → locator | Đúng raw/evidence/slot |
| 16 | Scope/version → publication | Permission theo measure |

<a id="tq1072"></a>

| Case | Phương pháp kiểm |
| --- | --- |
| S1 | Một claim dùng cho nhiều target, giữ từng usage |
| S2 | Cùng input endpoint, đổi input_attr phải đổi tập cạnh phù hợp |
| S3 | Cùng target endpoint, chọn step hoặc outcome_code độc lập |
| S4 | Outcome code và basis có đường bằng chứng riêng |
| S5 | Value, coverage và publication dùng selector riêng |
| S6 | Cùng claim ở hai snapshot có usage theo từng s |
| S7 | Evidence item → claim → endpoint → I06 → target |
| S8 | Basis → I13 → input selector → claim → item → document → artifact |

<a id="targets"></a>

| Nội dung | Target / selector theo B §23.2 | Input căn cứ |
| --- | --- | --- |
| Literal | RAW(v).literal | Byte và projection |
| Identity state | RAW(record).FLD-A-003/identity_state | ID, claim G/L/X |
| Amount | RAW(record).FLD-B-001/amount | Ô amount/currency |
| Money basis | B-002 và thuộc tính tương ứng | M, direction, currency |
| Source status | RAW(record).FLD-D-001/status_norm | S-I/P, raw, event, T |
| Evidence state | Claim và usage theo purpose | 12,17,42, authority |
| Dimension result | DIMENSION(u,dim).FLD-D-002/result | Input thực dùng của chiều |
| DT step | OUTCOME(u).FLD-D-003/step | Scope và dimension |
| Outcome code | OUTCOME(u).FLD-D-004/outcome_code | Decision result |
| Outcome basis | OUTCOME(u).FLD-D-005/basis | Từng căn cứ kích hoạt |
| Reason position | REASON_POSITION(u,code,l).FLD-D-006/site | Site và signal |
| Reason role | REASON(u,code), selector primary/additional | Tier, ASCII, code set |
| Financial item | FINANCIAL_ITEM(f), B-003/B-004 | Transaction, M, F/J |
| Quantity | PAIR_QUANTITY(u,quantity) | Giá trị và input phép tính |
| Contribution membership | CONTRIBUTION(kpi,measure,h).E-003/eligibility | Member và điều kiện |
| Contribution value | CONTRIBUTION(kpi,measure,h).E-003/value | Money, elapsed hoặc role |
| Metric value | METRIC(kpi,measure), selector value | Tập contribution đúng measure |
| Coverage | METRIC(kpi,measure), selector coverage | Enough/missing/outside, causes |
| Publication | METRIC(kpi,measure).E-004/publication | Slot, membership, DQ và restriction |

Với từng AP, yêu cầu đường đọc thuận và truy ngược tới đúng artifact, selector và claim đã dùng. Ghi diff khi bỏ endpoint, đổi purpose hoặc đổi version. Với AP08 đối B L1009,1025,1526–1533 và C L1601. Dẫn chiếu bị rút, chưa rõ hoặc tranh chấp phải giữ trạng thái của nó.

<a id="e15"></a>

## 15. Identity and Reconciliation

Đối DEC-002/006/010, BR-A, B R05/R06 và C §§10–12. C2 truy từ từng occurrence về Source Original trước khi xác định Candidate. Giữ ID dạng chuỗi, namespace, literal, H/G/L/X và mọi observation. Kiểm đồ thị cạnh tranh ở cả hai phía trước khi ghép 1:1. Tách rõ Candidate với Unit mang phạm vi nghiệp vụ.

<a id="tr01594"></a>

| VO | Đối tượng | Invariant | Negative case | Evidence |
| --- | --- | --- | --- | --- |
| IDN-001 | Occurrence | Giữ mỗi vị trí nhận và raw riêng | Xóa bản lặp trước đánh giá | Raw locator ledger |
| IDN-002 | Original | G/L và phiên bản có authority | Gộp theo transaction ID đơn thuần | Original proof |
| IDN-003 | Candidate | Một hoặc nhiều occurrence cùng phía khi chốt | Chọn đại diện khi literal đổi | Candidate member set |
| IDN-004 | Linked pair | Đúng một Candidate I và một P, H hợp lệ | Ghép theo số tiền | Membership và proof |
| IDN-005 | Competition | Giữ toàn bộ tập cạnh tranh | Chọn phần tử đầu tiên | Set equality |
| IDN-006 | Scope Unit | Candidate rỗng được phép nếu có căn cứ riêng | Tự sinh Unit từ raw hold | Scope evidence |
| IDN-007 | Raw hold | Có reason, owner, locator và điều kiện rà | Gán outcome tự động | Disposition |
| IDN-008 | Partition | Assignment và unassigned giải trình đủ | Mất một member và lặp member khác | Multiset, intersection |

<a id="cardinality"></a>

| Relationship | Draft | Committed |
| --- | --- | --- |
| Occurrence → Candidate | 0..1 | 0..1 |
| Candidate → Occurrence | 0..n | 1..n cùng phía |
| Candidate → Unit | 0..1 | Đúng 1 |
| Unit → Candidate | 0..n | Theo loại Unit và proof |

Scope Unit có thể có tập Candidate rỗng khi đủ căn cứ nghiệp vụ độc lập. Row đã tồn tại ở draft phải thỏa PK, FK, UNIQUE, CHECK và typed shape áp dụng. Chỉ kiểm completeness của bản chốt tại TX3. 36.member_kind định grain logic của measure, 33.kind định loại endpoint thật. Đối 37.h đúng s (B L556 và C L1194). Khi kiểm K08, RAW(v record) phải có proof độc lập trước khi tham gia. Nếu đã resolve cùng ORIGINAL(o), giữ RAW làm evidence và chỉ góp một lần. Không coi hai h khác nhau là hai ghi nhận mặc nhiên. UNIT dùng riêng cho measure theo cặp. C5 đối alias, tư cách và proof, C4 đối shape và ràng buộc. Thiếu biểu diễn thì giữ F5/F6 và trình PO, không tự mở rộng enum.

- `0012` và `12` phải được phân biệt.
- Hai reference bằng nhau nhưng thiếu H chưa đủ căn cứ ghép.
- Hai lần xuất nguyên vẹn của cùng Original khác trường hợp hai giao dịch riêng.
- Cùng Original nhưng literal thay đổi cần giữ cả hai observation.
- Một Candidate thuộc hai Unit ở committed snapshot vi phạm completeness.
- Một occurrence chưa gán Candidate có thể là trạng thái hợp lệ khi được giải trình.
- Không áp phương pháp ghép gần nhất theo tiền hoặc thời gian nếu chưa được PO duyệt.

Evidence cần quan sát gồm raw position, H/G/L/X, Candidate membership, partition, Unit kind, assessment version và căn cứ phân bổ.

<a id="e16"></a>

## 16. Financial Integrity and Timing

### 16.1. Tiền, Fee và Adjustment

C3 chỉ so trực tiếp khi có cặp hợp lệ, cùng sự kiện, đúng VND, đơn vị và chiều, có cùng basis M được chứng minh và không còn xung đột ảnh hưởng tại T. Theo DEC-003, Δ = I − P, d = abs(Δ), dung sai 0 VND. Kiểm số có dấu, độ lớn và trạng thái chưa thể tính riêng. Theo M2 và B L579–594, bảo toàn literal cùng canonical integer TEXT, số học chính xác xuyên binding, lưu, sắp xếp, tính tổng và export. Kiểm cả giá trị vượt signed 64-bit, chuỗi sai dạng và null có lý do. Không dùng binary floating point.

<a id="money"></a>

| VO | Điều kiện | Expected/invariant | Comparator |
| --- | --- | --- | --- |
| MON-001 | Cùng basis/currency/direction và cặp hợp lệ | Δ=I−P | Signed exact |
| MON-002 | Δ=0 | Độ lớn bằng 0 | Exact |
| MON-003 | Δ=+1 | Lệch +1 VND | Signed |
| MON-004 | Δ=−1 | Lệch −1 VND | Signed |
| MON-005 | Khác currency hoặc basis đã xác nhận | Ngoài phép Δ trực tiếp | Applicability |
| MON-006 | Chưa xác nhận basis | Giữ missing, chưa được tính Δ | Absence |
| MON-007 | Literal invalid | Giữ raw, không coercion | Literal |
| MON-008 | Gross/net cần bridge | Expected Net = Gross − Verified Fee + Signed Adjustment | Exact |
| MON-009 | Residual | Expected Net − Actual Net | Signed |
| MON-010 | Nhiều claim cùng item | Một contribution | Identity |
| MON-011 | J0 đủ proof | Zero có căn cứ, không tạo item giả | Structural |
| MON-012 | Thiếu J0 | Không mặc định bằng 0 | Absence |
| MON-013 | F/J conflict | Giữ claim, hoãn phần phụ thuộc | Dependency |
| MON-014 | Tổng chênh | ΣΔ và Σabs(Δ) tính riêng | Aggregate |

<a id="tq1168"></a>

| Trường hợp | Phương pháp kiểm |
| --- | --- |
| Đủ chứng từ, r=0 | Kiểm FULLY_EXPLAINED và các chiều còn lại |
| Giải thích một phần | Kiểm PARTIALLY_EXPLAINED, phần đã xác minh và phần còn dư |
| Hồ sơ đủ nhưng không giải thích được | Kiểm UNEXPLAINED |
| Thiếu chứng từ | Kiểm INSUFFICIENT_EVIDENCE và giới hạn phép tính |
| Nhiều claim cùng một khoản | Một economic item, nhiều lineage edges |
| Hai khoản cùng giá trị | Giữ hai identity nếu có căn cứ |
| Fee conflict | Rút Fee và residual phụ thuộc, giữ J độc lập phù hợp |
| J0 có proof | Không tạo khoản điều chỉnh phát sinh |
| Chỉ có giả thiết làm r=0 | Không công bố residual giả định |

Theo DEC-004 và C L827–849, kiểm mô hình thu, hiệu lực, từng chứng từ và item trước contribution. Một item có nhiều claim không làm tăng số khoản. Giữ riêng Fee và Adjustment về bằng chứng, coverage và publication. Thiếu J0 không gán 0. Không suy Fee từ chênh gross/net. Khi chưa tính được giữ raw, để trống đại lượng và ghi cause. Đối bridge, residual theo dấu và điều kiện công bố riêng trong §19.

### 16.2. Timing

DEC-005, BR L309–380, B L596–609 và C L917–942. T1 yêu cầu liên kết 1:1 đủ căn cứ cho cùng sự kiện thanh toán, semantics tương thích, literal hợp lệ, timezone và offset xác định theo nguồn hoặc quy ước có thẩm quyền, precision đủ và chứng cứ có hiệu lực. Đối Δt = P − I trên trục UTC chính xác. Chỉ khi đủ điều kiện mới xét abs(Δt) ≤ 172800 giây, tức 48 giờ liên tục gồm cả hai biên. Không làm tròn trước khi so.

<a id="timing"></a>

| VO | Δt giây | Kết quả thiết kế | Authority |
| --- | --- | --- | --- |
| TIM-001 | −172801 | Ngoài | B, S28 |
| TIM-002 | −172800.001 | Ngoài | C, C924 |
| TIM-003 | −172800 | Trong | B, S27 |
| TIM-004 | −172799.999 | Trong | C, C926 |
| TIM-005 | 0 | Trong khi đủ căn cứ | A/B |
| TIM-006 | +172799.999 | Trong | C, C928 |
| TIM-007 | +172800 | Trong | B, S25 |
| TIM-008 | +172800.001 | Ngoài | C, C930 |
| TIM-009 | +172801 | Ngoài | B, S26 |
| TIM-010 | Thiếu zone | Chưa tính | B, S29 |
| TIM-011 | Date-only | Chưa tính | B, S30 |
| TIM-012 | Calendar sai | Chưa tính | B, S31 |
| TIM-013 | Khác event | Chưa tính | B, S32 |
| TIM-014 | Qua tháng +2 | Trong, giữ ngày I/P riêng | B, S33 |

<a id="tq1210"></a>

| Điều kiện thiếu | Hành vi cần kiểm |
| --- | --- |
| Không có zone hoặc convention được duyệt | Không tự suy timezone |
| Invalid timestamp | Giữ literal và invalid state |
| Khác event semantics | Không tạo Δt cho phép so thanh toán |
| Precision không đủ | Giữ precision thực và lý do chưa đủ |
| Khác ngày địa phương | Giữ ngày mỗi phía, xét elapsed riêng |
| Khác tháng hoặc kỳ | Không tự tạo T_OUT |
| Claim đến sau T | Xử lý qua version sau khi đủ căn cứ |

Giữ ngày nguồn I và P riêng, ngày nghiệp vụ theo Asia/Ho_Chi_Minh. Không tự gán zone khi nguồn thiếu. Nếu không đủ căn cứ thì giữ raw, để trống Δt và phép xét cửa sổ, lưu nguyên nhân và chuyển rà theo DT. C3 quyết định assessment, C4 giữ kết quả, C5 xác định coverage và C6 hiển thị giới hạn. Phân số biên là phép kiểm thiết kế Class C.

<a id="e17"></a>

## 17. Decision and Exception Verification

Đối từng chiều độc lập tại cùng s, Unit và T. C3 giữ input, applicability, claim được dùng, conflict, assessment, restriction và basis. Dù một chiều không đủ căn cứ, vẫn kiểm được chiều khác có đủ proof. Đối literal từng phía trước khi dùng 16 MAP-D theo DT L11–26 và C L956–971. Đọc 25 tổ hợp theo hàng I và cột P, áp đúng điều kiện từng ô theo DT L34–58.

<a id="dimensions"></a>

| Chiều | Input cần kiểm | Failure cần phát hiện |
| --- | --- | --- |
| Matching | H, literal, candidate graph | Ghép khi thiếu H hoặc còn cạnh tranh |
| Duplicate | G/L/X, nguyên vẹn, event | Giảm occurrence không có proof |
| Source Status | S-I/P, hiệu lực tại T, B | So raw text thay cho nghĩa |
| Amount | Currency, direction, basis M và raw | Coercion hoặc so khác miền |
| Fees | Gross/net, Fee, J, item identity | Nhân claim hoặc suy J0 |
| Timing | Cặp, event, zone, precision | So sai instant hoặc làm tròn trước |

<a id="map-d"></a>

| ID | Phía | Raw | Sự kiện | Nghĩa | Chuẩn | Hiệu lực | Phiếu | Điều kiện | Chưa ánh xạ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MAP-D-01 | I | paid | Thanh toán | Đã trả | SUCCESS | V tại T | S-I | K | N |
| MAP-D-02 | I | completed | Thanh toán | Hoàn tất trả | SUCCESS | V tại T | S-I | K | N |
| MAP-D-03 | P | settled | Thanh toán | Xác nhận trả thành công | SUCCESS | V tại T | S-P | K | N hoặc chỉ chứng minh quyết toán |
| MAP-D-04 | P | success | Thanh toán | Hoàn tất | SUCCESS | V tại T | S-P | K | N |
| MAP-D-05 | I | failed | Thanh toán | Thất bại | FAILED | V tại T | S-I | K | N |
| MAP-D-06 | P | failed | Thanh toán | Thất bại | FAILED | V tại T | S-P | K | N |
| MAP-D-07 | I | pending | Thanh toán | Đang xử lý | PENDING | V tại T | S-I | K | N |
| MAP-D-08 | P | pending | Thanh toán | Đang xử lý | PENDING | V tại T | S-P | K | N |
| MAP-D-09 | I | done | Thanh toán | Đã trả | SUCCESS | V tại T | S-I | K | N |
| MAP-D-10 | P | done | Thanh toán, bước tiếp nhận | Đã tiếp nhận, còn xử lý | PENDING | V tại T | S-P | K | N |
| MAP-D-11 | I | cancelled | Thanh toán | Hủy | CANCELLED | V tại T | S-I | K | N |
| MAP-D-12 | P | cancelled | Thanh toán | Hủy | CANCELLED | V tại T | S-P | K | N |
| MAP-D-13 | I | refunded | Có thể là hoàn tiền | Chưa xác minh cho sự kiện trả | UNKNOWN | V tại T | S-I | Chỉ ghi raw/UNKNOWN | N |
| MAP-D-14 | P | refunded | Có thể là hoàn tiền | Chưa xác minh cho sự kiện trả | UNKNOWN | V tại T | S-P | Chỉ ghi raw/UNKNOWN | N |
| MAP-D-15 | I | ∅ / raw khác | Chưa xác định | Chưa xác định | UNKNOWN | V tại T | S-I | Chỉ ghi raw/UNKNOWN | N |
| MAP-D-16 | P | ∅ / raw khác | Chưa xác định | Chưa xác định | UNKNOWN | V tại T | S-P | Chỉ ghi raw/UNKNOWN | N |

<a id="tc975"></a>

| I ↓ / P → | SUCCESS | FAILED | PENDING | CANCELLED | UNKNOWN |
| --- | --- | --- | --- | --- | --- |
| SUCCESS | SS | DB | DB | DB | UN |
| FAILED | DB | FF | DB | DB | UN |
| PENDING | DB | DB | PP | DB | UN |
| CANCELLED | DB | DB | DB | CC | UN |
| UNKNOWN | UN | UN | UN | UN | UN |

<a id="tc983"></a>

| Ký hiệu | Điều kiện xử lý |
| --- | --- |
| SS | Hai SUCCESS tương thích, cho phép xét điều kiện DT05/06 |
| DB | Hai nghĩa khác nhau, chỉ xác nhận S_DIFF khi có B chứng minh không tương thích tại T |
| FF | S_NONFINAL, làm căn cứ X khi FAILED cuối cùng trong phạm vi đã xác nhận |
| PP | S_NONFINAL, còn chờ, không tự tạo ngoại lệ do quá hạn |
| CC | S_NONFINAL, giữ mở khi chưa có policy hoặc kết luận đủ căn cứ khác |
| UN | Chưa biết nghĩa hoặc hiệu lực, ghi S_UNKNOWN khi đúng trigger |

### 17.1. Precedence và căn cứ kết luận

Theo DT L116–122, C L1004–1010, giữ 6 DT trên 7 bước theo thứ tự, đủ 5 outcome. Mỗi Unit có đúng một outcome khi chốt, truy được step, điều kiện kích hoạt và basis. Không lấy primary thay basis. Thử ép SUCCESS khi thiếu authority, dùng hai raw refunded thay status mapping và bỏ reason đồng thời.

<a id="dt"></a>

| Step | DT | Trigger và precondition | Exclusion | Outcome / basis | Quan sát và tác động |
| --- | --- | --- | --- | --- | --- |
| 1 | DT-D-02 | Có chứng từ xác nhận ngoài DEC-001 | Scope chưa rõ | OUT_OF_SCOPE, chứng từ phạm vi | Giữ raw và căn cứ, tách O |
| 2 | DT-D-01 | Scope UNKNOWN | Đã xác nhận I hoặc O | INCONCLUSIVE, câu hỏi phạm vi | Giữ dấu hiệu độc lập, Uq |
| 3 | DT-D-03 | Trong phạm vi, có ít nhất một ngoại lệ đủ căn cứ còn hiệu lực | Chỉ có nghi vấn hoặc dấu hiệu đã bị rút | EXCEPTION, toàn bộ căn cứ X còn hiệu lực trong một basis | Giữ xung đột và thiếu khác, X |
| 4 | DT-D-01 | Trong phạm vi, không có X độc lập, logic tự phủ định hoặc model/policy thực sự chưa bao phủ, kể cả khi không còn nhánh đủ điều kiện | Thiếu dữ kiện đã có nhánh 04 | INCONCLUSIVE, model gap | Ghi MODEL_GAP khi đúng trigger, trình PO |
| 5 | DT-D-04 | Trong phạm vi, có thiếu, nghi vấn hoặc chờ đã mô hình hóa | Còn X hợp lệ hoặc gap cần step 4 | INCONCLUSIVE, dependency chưa đủ | Uᵢ, chuyển rà |
| 6 | DT-D-05 | Trong phạm vi, sạch, cần cầu nối hợp lệ và FULLY_EXPLAINED | Thiếu một điều kiện sạch hoặc không cần cầu nối | EXPLAINED, chứng từ gross/net, Fee/J và r | F, giữ proof |
| 7 | DT-D-06 | Trong phạm vi, sạch, so trực tiếp cùng cơ sở d=0 | Cần cầu nối hoặc thiếu điều kiện sạch | RECONCILED, cặp, tiền, status, timing | S |

### 17.2. Reason, site và phạm vi rà

Đối DT L76–96, R L308–328 với C L1054–1094. Giữ 21 Reason thuộc 8 tier. Chọn primary theo tier tăng rồi ASCII tăng. Giữ additional và mọi citation, giải alias bằng APP2. Khóa Reason là (s,u,code), site là (s,u,code,l). Thiếu mã hợp lệ vẫn phải giữ câu hỏi rà. Tier chỉ điều khiển thứ tự hiển thị.

<a id="reasons"></a>

| Reason | Tier | Trigger | Loại trừ theo DT | Mức xác nhận | Site và căn cứ | Basis và đồng thời | Trách nhiệm rà và KPI |
| --- | --- | --- | --- | --- | --- | --- | --- |
| M_REF | 1 | Thiếu mã cần ghép, khác thiếu H | Có mã nhưng thiếu quy ước → M_KEY | Thiếu căn cứ | Dòng, reference raw | U, cùng lỗi dòng độc lập | Chủ nguồn bổ sung mã, KPI01/03 |
| M_NO_P | 1 | Chỉ I có mã tin cậy trong tập đã rà, không dùng khi chỉ thiếu field P | Có dòng P nhưng thiếu một trường | Thiếu phía trong phạm vi | Single I, phạm vi P | U | Rà counterpart P, KPI01/03 |
| M_NO_I | 1 | Chỉ P có mã tin cậy trong tập đã rà | Thiếu trường của dòng I hiện có | Thiếu phía trong phạm vi | Single P, phạm vi I | U | Rà counterpart I, KPI01/03 |
| M_KEY | 1 | Chưa có H đủ tin cậy dù raw cùng mã | Không dùng chỉ vì có hai dòng | Thiếu căn cứ | Candidate/group và H | U | Chủ hai nguồn xác nhận hệ mã |
| M_MULTI | 1 | Nhiều Candidate chưa phân bổ, loại nhập nguyên vẹn đã giải quyết | Nhập lại nguyên vẹn đã chứng minh chỉ một ứng viên | Thiếu căn cứ liên kết | Group và toàn bộ Candidate | U, có thể cùng DUP_TRUE | BA kiểm phân bổ, KPI01/03 |
| DUP_TRUE | 2 | X xác nhận cùng sự kiện và ghi thừa, không suy từ trùng số | Cùng mã hay cùng số tiền | Xác nhận | Group, từng occurrence | X, cùng M_MULTI | Chủ nguồn xác nhận phát sinh thừa, KPI08 |
| DUP_SUSPECT | 2 | Có dấu hiệu lặp chưa phân xử, loại sự kiện độc lập đã xác nhận | Chỉ dùng khi có dấu hiệu · sự kiện độc lập không phải trùng | Nghi vấn | Group và proof còn thiếu | U | Bổ sung X/L, KPI08 |
| DUP_CHANGED | 2 | Bằng chứng gửi lại và nội dung đổi | Bản gửi lại nguyên vẹn | Nghi vấn về danh tính | Occurrence/group, L và raw | U | Giải quyết version, KPI08 |
| E_CONFLICT | 3 | Chứng cứ cùng sự kiện/khoản/mốc trái nhau, loại diễn biến hợp lệ khác thời điểm | Khác thời điểm có diễn biến hợp lệ không tự thành mâu thuẫn | Xác nhận xung đột, kết luận liên quan còn mở | Claim, dòng, cặp hoặc nhóm | OBS/U, cùng X độc lập | Chủ phiếu phân xử, KPI08–13 |
| S_DIFF | 4 | Hai nghĩa không tương thích đã có B | Raw khác nhưng cùng nghĩa, hoặc chưa biết nghĩa | Xác nhận | Cặp, S-I/S-P/B và T | X | Chủ nguồn rà sự kiện, KPI01–06 |
| S_NONFINAL | 4 | Cùng FAILED, PENDING hoặc CANCELLED | Khác nghĩa dùng S_DIFF · unknown dùng S_UNKNOWN | Xác nhận điều kiện nguồn, chỉ FAILED cuối đã xác nhận trong phạm vi làm căn cứ X | Cặp và trạng thái tại T | X giới hạn cho FAILED cuối, còn lại U | Xác minh kết thúc, OQ02–03 |
| A_DIFF | 5 | Cặp trực tiếp hợp lệ và d>0 | Cầu nối gross/net hoặc chưa có cặp | Xác nhận | Cặp, M, I/P và Δ | X | Rà chênh gốc, KPI09 |
| F_PART | 5 | Cặp được BR-B-05 xác nhận PARTIALLY_EXPLAINED, có khoản giải thích một phần còn hiệu lực và còn dư | Loại khi phần giải thích đã mất hiệu lực hoặc thiếu căn cứ xác nhận mức một phần. DT L87 | Xác nhận còn dư | Cặp, khoản xác nhận, phần dư | X | Rà phần còn lại, KPI10–11 |
| F_UNEXP | 5 | Cặp được BR-B-05 xác nhận UNEXPLAINED, hồ sơ đủ xác nhận không có khoản nào giải thích khoảng cách | Loại khi đã có khoản giải thích một phần, thiếu hồ sơ hoặc có tranh chấp ảnh hưởng chưa giải quyết. DT L88 | Xác nhận còn dư | Cặp, hồ sơ và phần dư | X | Truy nguyên nhân, KPI11 |
| T_OUT | 6 | Cặp so được, abs(Δt)>172800 | Đúng ±48h, khác ngày/tháng hoặc thiếu căn cứ | Xác nhận | Cặp và hai mốc có proof | X | Rà thời điểm, KPI12 |
| A_BASIS | 7 | Basis chưa rõ, currency/chiều không phù hợp, loại cầu nối hợp lệ có đủ căn cứ | Có mô hình gross/net hợp lệ thì rà phí | Thiếu căn cứ | Cặp và M | U | Xác minh đơn vị/cơ sở, KPI08–09 |
| A_VALUE | 7 | Amount của dòng hiện có thiếu hoặc sai, loại thiếu cả phía | Không quy thành A_DIFF · thiếu cả dòng dùng M_NO_I/P | Thiếu dữ kiện cấp dòng | Field occurrence | U/OBS, có thể tồn tại khi chưa ghép | Chủ nguồn rà ô, KPI08–09 |
| F_MISSING | 7 | Thiếu chứng từ cầu nối bắt buộc | Không áp dụng khi cùng cơ sở và không cần xét phí | Thiếu căn cứ | Cặp và dependency thiếu | U, không lặp conflict cùng phiếu | Bổ sung F/J, KPI10–11 |
| T_DATA | 7 | Thiếu mốc, zone, precision hoặc event phù hợp | Không có cặp thì chỉ ghi lỗi cấp dòng độc lập · không gắn T_OUT | Thiếu căn cứ | Field hoặc cặp | U/OBS | Xác nhận mốc, KPI12 |
| S_UNKNOWN | 7 | Thiếu raw hoặc căn cứ mapping tại T | Không tự suy từ tên, xung đột chứng cứ cụ thể ghi E_CONFLICT | Thiếu căn cứ | Field/cặp và version | U/OBS | Bổ sung nghĩa, KPI01–06 |
| MODEL_GAP | 8 | Logic tự phủ định hoặc tổ hợp chưa được mô hình hóa | Không sinh chỉ vì phạm vi chưa rõ hay thiếu dữ kiện đã có mã | Thiếu quy tắc | Unit, tập điều kiện và rule | G, có thể cùng observation khác | BA/PO quyết định quy tắc, KPI01/06 |

<a id="tiers"></a>

| Tier | Reason codes | Count |
| --- | --- | --- |
| 1 | M_REF, M_NO_P, M_NO_I, M_KEY, M_MULTI | 5 |
| 2 | DUP_TRUE, DUP_SUSPECT, DUP_CHANGED | 3 |
| 3 | E_CONFLICT | 1 |
| 4 | S_DIFF, S_NONFINAL | 2 |
| 5 | A_DIFF, F_PART, F_UNEXP | 3 |
| 6 | T_OUT | 1 |
| 7 | A_BASIS, A_VALUE, F_MISSING, T_DATA, S_UNKNOWN | 5 |
| 8 | MODEL_GAP | 1 |

Với từng population đối ΣP(c) + số Unit thiếu primary = số Unit trong population. ΣA(c) và ΣV(c) có thể vượt số Unit. Phải phát hiện trường hợp đảo vị trí mà tổng không đổi, primary bị mất và alias nhân site. Dùng S41–43, giữ giới hạn EC-G01 và EC-G04.

<a id="e18"></a>

## 18. Pipeline and Integration Verification

Đối chuỗi xử lý C L270–289 theo từng trigger. C3 sở hữu đánh giá và căn cứ, C5 sở hữu membership của báo cáo, contribution, độ phủ và quyền công bố, C4 giữ durability và chốt nhất quán. C6 chỉ đọc trạng thái đã được cấp. Kiểm đầu ra của bước trước và đầu vào của bước sau trên cùng identity và version.

<a id="pipeline"></a>

| Bước | Trigger, input, grain và điều kiện | Owner, hướng và J | Output và model | Lỗi, xử lý và giới hạn | Visibility | Nguồn |
| --- | --- | --- | --- | --- | --- | --- |
| P01 | Người dùng chọn nhập/lập/xem, một intent có context | C6→C1/C4, J04–06/16 | Preview hoặc binding xác nhận, 02/05/18–20/39 | Thiếu context chỉ preview. Xác nhận lại intent, chưa publish | Preview | 400/427 |
| P02 | Gói đã xác nhận, từng payload/part | C1→C4, J01–03/07/16 | Custody q/e/part/a, x/d và technical r khi đủ điều kiện, 01/03–07/39–40 | F1/F9, IR01–04. Chưa acknowledgment chỉ vì có proof | Chỉ trạng thái intake theo TX1 | 401/428, R1204 |
| P03 | CSV có technical r, byte và revision | C1→C4, J07 | j, locator, interval, contract state, 01/07/08/43 | F2/F6, IR04–06. Opaque có locator. Chưa xác nhận khi inventory thiếu | Chỉ trạng thái intake theo TX1 | 402/429, R1205 |
| P04 | Từng chứng từ hoặc khai báo thực nhận | C1→C4, J03/07 | Document/version/item/claim/operation, 01/05–06/09–13. Nhận declaration, chưa ghim | F1/F3/F9. Thiếu issuer giữ lời và giới hạn sử dụng. Evidence-only không cần CSV giả | Chỉ trạng thái intake theo TX1 | 403/430, R1206 |
| P05 | Assessment intent hợp lệ, mọi receipt được chọn đã hoàn tất TX1, scope và version | C6→C4→C2, J06/08 | TX2, manifest, run/attempt, draft s, 02–20/40/42–44. Ghim inventory FLD-E-005 trước A-002 (FM-A-21 #8) | F6/F9 khi sai binding, predecessor hoặc thiếu member kỹ thuật. Chưa publish | Nội bộ, chưa công bố | 404/431, R1207 |
| P06 | Manifest đã ghim, từng position và slot | C4→C2, J08 | Structural state, inventory, R, projection kiểm lại, 25/35/45. Đối sổ inventory đã ghim | F2 giữ raw lỗi. F6 khi sổ không khớp. Thiếu nguồn hạn chế toàn kỳ | Nội bộ, chưa công bố | 405/432 |
| P07 | Record biết biên, G/L/X/H và proof theo phía | C4→C2→C3 qua J08–09 | Original, integrity, hypotheses, 21/25/34–35 | Thiếu proof giữ riêng. Không tự hợp nhất, reassessment khi có căn cứ | Nội bộ, chưa công bố | 406/433 |
| P08 | Occurrence đã xác định tư cách assignment | C2→C3 qua J09 | Candidate, G/U partition, 21/24–25/45. 25.raw_review.owner cùng assignment_reason và 45 | Gán kép hoặc mất record chặn TX3. Hold có reason và owner | Nội bộ, chưa công bố | 407/434 |
| P09 | Candidate inventory và căn cứ scope | C2→C3, J09 | Pair/group/single/Scope Unit, 12/17/22–25/34 | Thiếu H, competition giữ mở. F6 khi membership giao nhau | Nội bộ, chưa công bố | 408/435 |
| P10 | Raw/claim đã ghim, từng trường, event hoặc khoản | C2→C3→C4, J09–10 | Validated interpretation, status, M2/T1, item, 25/28/34–35 | F2/F3 theo trường. Giữ literal và các chiều độc lập | Nội bộ, chưa công bố | 409/436 |
| P11 | Unit × dimension, có input và authority tương ứng | C2→C3→C4, J09–10 | Sáu assessment, quantity, financial item và signals, 23–28/34–35 | F3/F4/F5. Missing, conflict và NA riêng. Giữ L1 | Nội bộ, chưa công bố | 410/437 |
| P12 | Đã có disposition của cả sáu chiều | C3→C4, J10 | Một DT step, outcome và basis, 23/26–29/34 | DT fallback khi phù hợp. F6 nếu không thể biểu diễn nhất quán | Nội bộ, chưa công bố | 411/438 |
| P13 | Outcome, signals, site và ledger của Unit | C3→C4, J10 | Primary/additional, position, review note, 30–35/41 | Sai grain hoặc gãy lineage chặn chốt. Không tạo primary giả | Nội bộ, chưa công bố | 412/439 |
| P14 | J11 có assessment và inventory cùng generation | C4→C5, J11 | Expected population từng measure, 14–17/20–30/35–36/45 | F7/F8 nếu population chưa rõ. F6 khi input kỹ thuật sai | Nội bộ, chưa công bố | 413/440, R1208 |
| P15 | Population xác định và từng member có grain | C5, J11–12 | 33–38, eligibility, flags, money, elapsed và causes | F6/F7. Kiểm alias, chống đếm lặp, tách coverage J0 | Nội bộ, chưa công bố | 414/441, R1209 |
| P16 | Membership, contribution và coverage đã đối | C5→C4, J12 | Permission, restriction và metric, 15–17/34–38 | Phản ánh L1, quyết định L2/L3. F6 nếu thiếu biểu diễn bắt buộc | Nội bộ, chưa công bố | 415/442, R1210 |
| P17 | J10–12 đầy đủ trong cùng generation | C4, J10–13 | TX3/TX4, 19/20 và toàn bộ dependency của s. Kiểm lại inventory và coverage | F6/F9, giữ committed cũ. Không seal generation thiếu | Chỉ sau commit, còn restriction | 416/443, R1211 |
| P18 | Lookup hoặc committed response đúng K/s | C4→C6, J06/13 | Version-bound view hoặc technical status, AP01–16 | Từ chối draft/mixed view. Resolve lại đúng snapshot | Đúng s được phép | 417/444 |
| P19 | Người dùng xem/xuất view đã cấp quyền | C6→NV/CV, J14–15 | Bốn output, version, nhãn và locator | Chặn export sai context, giữ restriction. Read-only | Đúng s được phép | 418/445 |
| P20 | Replay, lỗi, evidence mới hoặc assessment mới | C6/C1/C4, J06–13/16 | Lookup, recovery, attempt hoặc run phù hợp theo identity thực có | IR01–14 hoặc ID-1–7/RC01–21. Không retry ghi khi writer chưa an toàn | Tra trước khi ghi | 419/446, R1212 |

Mỗi interface J01–16 ở §07 cần bằng chứng producer và consumer gồm payload, required fields, direction, ID correlation, trạng thái lỗi và phần phụ thuộc bị chặn. Đối inventory nguồn → raw → phân hoạch → sáu chiều → outcome → metric → Results, Exception, Traceability, Summary. Đảo từng trường theo [mapping](#ui-fields) → [FM](#fields) → [edge có purpose](#targets) → chứng từ và vị trí. Gỡ một claim hoặc đổi rule version để rà nhánh cần đánh giá lại theo §26. Reader chỉ thấy cùng generation. Không dùng preview hoặc receipt như assessment.

<a id="e19"></a>

## 19. KPI and Reporting Verification

Theo DEC-007, KP, W L315–327, C L1161–1324 và D L7116–7128. Cố định scope, kỳ C, T và version. Trước mọi phép hợp nhất, chứng minh cùng định nghĩa, version tương thích, identity phần giao và chi tiết đã hòa giải. Đối population, identity, eligibility, multiplicity và contribution trước khi đối tử, mẫu, giá trị chính xác, coverage, quyền công bố, hiển thị và xuất. Mẫu của count hoặc tổng không có tỷ lệ là không áp dụng. Không thay thế mẫu bằng số dòng đang lọc.

<a id="kpi"></a>

| ID | Grain và membership | Comparator chính | W reference / publication |
| --- | --- | --- | --- |
| 01 | Unit, Ω, I/Q/O và outcome | Distinct partition | W315, 10/10 |
| 02 | S trên I | Exact rational | W316, 4/8 |
| 03 | S+F trên I | Exact rational và permission | W317, 6/8 |
| 04 | S+F trên S+F+X | Exact rational | W318, 6/7 |
| 05 | X trên I | Distinct Unit | W319, 1/8 |
| 06 | Uᵢ trên I và tập mở trên Ω | Tách hai mẫu | W320, 1/8 và 2/10 |
| 07 | Unit × reason × site | P/A/V riêng | W287–292,321 |
| 08 | Ghi nhận nguồn, currency và basis | Identity, observed/verified | W322 |
| 09 | Cặp so trực tiếp | Signed và absolute | W323 |
| 10 | Financial item, coverage theo cặp | Item identity, signed J | W324 |
| 11 | Cặp cầu nối | Residual và classification | W325 |
| 12 | L và H của Timing | Signed, absolute, partition | W326 |
| 13 | Từng population đo | Coverage, missing, outside, restriction | W327 |

Điểm đối chứng chỉ trong W, dùng cùng [§10.3](#out-w). Các giá trị sau là căn cứ expectation, không phải kết quả chạy.

<a id="tr01833"></a>

| Chỉ tiêu | Căn cứ |
| --- | --- |
| Ω | 10 Unit |
| I/Q/O | 8/1/1 |
| S/F/X/Uᵢ/Uq/O | 4/2/1/1/1/1 |
| Ba tỷ lệ chính | 6/8 + 1/8 + 1/8 = 1 |
| I gross | 800005 VND |
| P gross | 500000 VND |
| P net | 297500 VND |
| ΣΔ và Σabs(Δ) | +5 và 5 VND |
| Verified Fee | 2000 VND |
| J | Zero có căn cứ cho hai cặp đủ hồ sơ |
| Residual phần đủ | 0 VND |
| Timing | 7 trong, 1 ngoài, 0 thiếu trên L |
| Timing mean | 172801/8 giây |
| Receipt coverage | 2/2 |
| Fee/J/r coverage | 2/3 theo từng đại lượng |

### 19.1. Observed, verified và economic item

Đối K08 theo C L1198–1209, D L3906–3917. Đối K10 theo C L1215–1224, D L3948–3957. Đối từng trường hợp ở cả mức giao dịch và measure. Truy ngược member đến evidence item và xác minh trường hợp thay member nhưng giữ tổng.

<a id="k08"></a>

| Case | Điều kiện và evidence | Grain / endpoint / identity | Observed | Verified | Money, coverage và publication |
| --- | --- | --- | --- | --- | --- |
| K08-01 | Đã xác minh Original, G/L, version hiệu lực và giá trị đúng miền | Ghi nhận nguồn, ORIGINAL(o) | Đủ nếu căn cứ quan sát đầy đủ | Đủ khi có tư cách nghiệp vụ | Một giá trị mỗi measure, coverage một member |
| K08-02 | RAW record tự nó được chứng minh là ghi nhận nguồn riêng biệt, chưa có Original phù hợp | Ghi nhận nguồn, RAW(v record) | Được phép | Được phép nếu có đủ căn cứ nghiệp vụ độc lập | Một giá trị khi M2 và miền hợp lệ, giữ proof về identity |
| K08-03 | Nhiều occurrence cùng Original, nguyên vẹn đã được xác nhận | Một ORIGINAL(o), nhiều RAW liên quan | Một member | Một member nếu đủ tư cách | Không nhân tiền hoặc coverage theo occurrence |
| K08-04 | RAW và ORIGINAL cùng đại diện một ghi nhận | ORIGINAL(o) khi đã resolve được gốc, RAW là evidence | Một đại diện | Một đại diện theo tư cách | Loại representation trùng khỏi tập cộng, giữ mọi đường truy |
| K08-05 | RAW và ORIGINAL hoặc các version thể hiện giá trị mâu thuẫn | Member đã biết nếu xác định được gốc, giữ các RAW riêng | Trình từng quan sát tranh chấp có nhãn | Hoãn giá trị đại diện chưa phân xử | `money` chưa xác định cho số đại diện, một missing member khi đủ identity |
| K08-06 | Chưa chứng minh được Original và cũng chưa chứng minh record là ghi nhận riêng | Chưa resolve được member nguồn | Chỉ trình raw và giới hạn | Chưa đủ | Không tạo member tiền giả, cardinality chưa xác định giữ GAP |
| K08-07 | Có dấu hiệu duplicate chưa phân xử | ORIGINAL hoặc RAW chỉ khi đã chứng minh được ghi nhận riêng | Chỉ phần có căn cứ quan sát | Hoãn phần bị ảnh hưởng | Không tự gộp, giữ coverage và lý do theo phần xác định |
| K08-08 | X xác nhận ghi thừa cùng sự kiện | Từng ghi nhận nguồn phân biệt được | Có thể cộng phần đủ căn cứ dưới nhãn observed | Không tự đưa phần tranh chấp vào verified | Chưa chọn đại diện nghiệp vụ khi thiếu phân xử |
| K08-09 | Member đã biết nhưng tiền thiếu hoặc invalid | ORIGINAL hoặc RAW đã đủ căn cứ nhận diện | Giữ membership thiếu khi miền áp dụng | Thiếu nếu còn trong population | Một `37` missing, `money=NULL`, một hoặc nhiều 38 |
| K08-10 | Zero được xác nhận bởi nguồn và chứng từ sử dụng | ORIGINAL/RAW hợp lệ theo grain | Có thể đủ | Có thể đủ khi đủ tư cách | M2 `"0"`, coverage đủ một member |
| K08-11 | Population được định nghĩa theo cặp hợp lệ | UNIT(u) có `23.kind` phù hợp với cặp | Theo nhãn measure cặp | Theo tư cách cặp đã xác minh | Dùng quantity đúng phía/basis, tách khỏi tổng nguồn |
| K08-12 | Đối tượng ngoài miền đo được xác nhận | Endpoint thực theo grain của population đang kiểm | Outside đối với measure đó | Outside đối với measure đó | Không vào tổng và mẫu coverage áp dụng, giữ nguyên nhân |

<a id="k10"></a>

| Case | Applicability và evidence | Assessment / eligible item | Money contribution | Pair coverage | Aggregate và publication |
| --- | --- | --- | --- | --- | --- |
| K10-01 | Có một J hợp lệ, đủ căn cứ xác nhận phạm vi khoản | Một 28 hợp lệ | Một 37 FINANCIAL_ITEM, money có dấu | Đủ khi tập J của cặp được chứng minh đầy đủ | Cộng đúng khoản |
| K10-02 | Nhiều J hợp lệ | Mỗi item riêng theo U28 | Một contribution mỗi khoản | Một cặp đủ khi đã xác nhận đủ toàn bộ J | Tổng signed adjustment |
| K10-03 | Nhiều claim cùng xác nhận một J | Một 28, nhiều usage 34 | Một contribution | Một cặp theo mức đầy đủ thực tế | Không nhân theo claim |
| K10-04 | Hai J độc lập cùng giá trị | Hai identity khoản | Hai contribution | Đếm cặp một lần | Cộng cả hai khi đủ tư cách |
| K10-05 | J0 xác nhận không có adjustment phát sinh | Kết quả J0 cấp cặp và claim, không có item phát sinh | Không tạo 37 khoản giả | Cặp đủ về J | Phần đã xác minh có thể có tổng J=0 |
| K10-06 | Không có item và thiếu chứng từ J0 | Chưa xác định J, số khoản chưa biết | Không tạo money bằng 0 | Cặp thiếu khi J áp dụng | Hoãn tổng đầy đủ, giữ phần độc lập |
| K10-07 | J được xác nhận không áp dụng | Outside applicability | Không có contribution tiền J | Outside theo population | Không suy thành zero |
| K10-08 | Claim J mâu thuẫn ảnh hưởng | Giữ claim và trạng thái tranh chấp, không chọn giá trị thuận lợi | Chưa cộng khoản đang tranh chấp | Thiếu ở phần J bị ảnh hưởng | Giữ restriction, phần khác độc lập |
| K10-09 | Fee đủ, J chưa đủ | Fee giữ nguyên tư cách, J mở | Fee được góp khi đủ, J chưa xác nhận | Fee và J có coverage riêng | Có thể công bố phần Fee đủ, hoãn J phụ thuộc |
| K10-10 | J đủ, Fee chưa đủ | J hiện hữu hoặc J0 có proof, Fee mở | J đủ được ghi nhận theo đúng loại | J đủ nếu hoàn tất căn cứ riêng, Fee thiếu | Có thể công bố phần J đủ, hoãn cầu nối chưa hoàn tất |

### 19.2. Quyền công bố

Mỗi measure giữ đủ, thiếu, ngoài miền, lý do và phạm vi. Giá trị 0 có căn cứ khác mẫu 0, chưa xác định và withheld. Khi nhận 1/2 nguồn chỉ công bố phần có căn cứ với nhãn scope và chặn phần toàn kỳ phụ thuộc. Không thay v1 bằng v2, không cộng các báo cáo thiếu bằng chứng phần giao. Giữ phân số chính xác trước hiển thị, điểm giữa chờ OQ-F-09. Đối S13, S44–51 với EW04/12/16 và EU08.

<a id="tq1435"></a>

| Scenario | EW | Nghĩa vụ |
| --- | --- | --- |
| SC-05/v1 | EW04 | 0/1 = 0,00%, giữ lịch sử v1 |
| SC-15a/v1 | EW12 | 0/0 chưa xác định, không biểu diễn 0% |
| SC-15b/v1 | EW12 | 1/2 nguồn, không suy missing thành zero, hoãn B toàn kỳ |
| SC-16a | EW16 | Hợp có proof, B=1/3 |
| SC-16b | EW16 | Thiếu proof giao, giữ riêng |
| SC-16c/v1–v2 | EW16 | Khác version/chi tiết, chưa hòa giải thì giữ riêng |
| SC-17a | EW16 | 33,33% × 3, tổng hiển thị 99,99%, exact 100% |
| SC-17b | EW16 | 1/32 = 3,125%, midpoint chưa được quyết định |

<a id="e20"></a>

## 20. UI/UX and Export Verification

Từ vai trò và câu hỏi lần theo JR của D L584–591 qua page, view, wireframe và Mapping ID. Kiểm đường quay lại, ngữ cảnh K/s, read-only history, empty state và denial. Giữ IA-C Hybrid, REP-B kết hợp REP-C, VIS-B và EX-B. Bộ 14 WF chính có thêm tám bản chú giải. Các cột DW, UAT và D-AC là locator lịch sử của D.

<a id="journeys"></a>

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

<a id="pages"></a>

| Page | Views | WF |
| --- | --- | --- |
| P1 | V01 | 01 |
| P2 | V02–05 | 02–05 |
| P3 | V06–07 | 06–07 |
| P4 | V08–09 | 08–09 |
| P5 | V10 | 10 |
| P6 | V11–12 | 11–12 và 11A/B/C,12A/B/C |
| P7 | V13–14 | 13–14 và 13A,14A |

<a id="views"></a>

| Page | Business view | Wireframe | Mục đích |
| --- | --- | --- | --- |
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

<a id="tr02141"></a>

| Output | Mapping | References |
| --- | --- | --- |
| R | M001–018 | 18 |
| E | M019–030 | 12 |
| T | M031–056 | 26 |
| B | M057–078 | 22 |

### 20.1. Từ trường hiển thị về model

M001–078 từ D L4839–4949. Đối (output, FLD) với DD L208–211, rồi FM và selector thực dùng. C/RT, DD/FM/B là dòng nguồn theo thứ tự ghi. Cột phụ dẫn tới D L4971–4979. Result ở bảng phụ kế thừa kết quả rà mapping của D, không phải kết quả thực thi mới. 78 tham chiếu chính tương ứng 66 FLD, 39 tham chiếu phụ tương ứng 33 FLD. So từng đường ngược theo context, không đếm FLD nhiều lần trong cùng grain.

<a id="ui-fields"></a>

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

<a id="secondary"></a>

| Group | FLD | Output và Mapping IDs | Expected secondary level | Entry → Target | Result |
| --- | --- | --- | --- | --- | --- |
| S1 | A002,EV013–015 | R004,E021,T052,B057/059/060 | V1,V3 | Shared header→13K/F/T/D | PASS |
| S2 | D005 | R018,E026,T055 | V4 | 07O/09O→07T/09T→10U | PASS |
| S3 | D008,D009 | E022,023 | V4 | 09R→09T→10U | PASS |
| S4 | B005–010,B012 | R006–012 | V4,V5 | 07S/M→07T→10U | PASS |
| S5 | C003–004 | R013,014 | V4 | 07S→07T→10P/U | PASS |
| S6 | E004,E005 | B064,061 | V4 | 11C/W→04C hoặc 12W/10U | PASS |
| S7 | A012 | E030,T050 | V4,V5 | 08R→10L/P | PASS |
| S8 | SRC001–003 | T031–033 | V6 | 10F/P→10B | PASS |
| S9 | EV001–011 | E027,T034–043/056 | V6 | 09E/10U→10B | PASS |

### 20.2. State, action và guard

Đọc D L4008–4030 và L4180–4202 cùng nhau. Đối từng state và từng ký hiệu theo thứ tự L F Q S V P N Y A H D B X. + khả dụng trong phạm vi hợp lệ, ? có điều kiện, ! cần cả predicate và xác nhận tường minh, − vô hiệu hoặc từ chối, · không áp dụng. Với ? kiểm cả cho phép khi đủ và chặn khi thiếu. So lại context trước mọi xác nhận.

<a id="actions"></a>

| Ký hiệu | Action |
| --- | --- |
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

<a id="inventory"></a>

| State | Nhãn và thông tin phải hiện | Owner | Action khả dụng có điều kiện | Chặn và recovery |
| --- | --- | --- | --- | --- |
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

<a id="guards"></a>

| ST | L | F | Q | S | V | P | N | Y | A | H | D | B | X |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 | + | · | · | · | ? | ? | − | · | − | + | · | ? | − |
| 02 | + | · | · | · | ? | ? | − | · | − | + | ? | ? | − |
| 03 | + | · | · | · | · | ? | ! | · | − | + | ? | ? | − |
| 04 | + | · | · | · | · | · | − | − | − | + | ? | ? | − |
| 05 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| 06 | + | · | · | · | · | ? | − | − | − | + | ? | ? | − |
| 07 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| 08 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| 09 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| 10 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| 11 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| 12 | + | · | · | · | · | · | − | − | − | + | ? | ? | − |
| 13 | + | · | · | · | ? | · | − | − | − | + | ? | ? | − |
| 14 | + | · | · | · | · | · | − | ! | − | + | ? | ? | − |
| 15 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 16 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 17 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 18 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 19 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 20 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| 21 | + | ? | ? | ? | ? | · | − | · | − | + | ? | ? | − |
| 22 | + | − | − | − | ? | · | − | − | − | + | − | ? | − |
| 23 | + | ? | ? | ? | ? | · | − | · | − | + | ? | ? | ! |

299 ô gồm 46 available, 114 conditional, 18 explicit confirmation, 67 disabled và 54 not applicable. Hợp +?! là 178 action theo inventory của 23 state. ST08–11.P đều là ? cho Preview khi đủ điều kiện. N đều −, X của ST08–09 là − và của ST10–11 là !. Không suy quyền nhận, đánh giá hoặc xuất từ Preview. Kiểm giao các state và restriction có hiệu lực, không cộng quyền theo màn hình.

<a id="td4217"></a>

| Action | Predicate |
| --- | --- |
| Filter | Có collection phù hợp, filter thuộc view, không thay population gốc |
| Search | Có searchable field, giữ Unicode và literal chính xác, không sửa source value |
| Sort | Có cột được sắp xếp, đúng semantic type và identity của bản đang xem |

<a id="tq1506"></a>

| Tình huống | Expected behavior cần kiểm |
| --- | --- |
| ST05 + ST09 | Receipt có thể tồn tại cùng lỗi raw |
| ST05 + ST08 | Header-only không xác nhận đủ nghiệp vụ |
| ST15 + ST18 | Snapshot đã chốt vẫn giữ withheld |
| ST15 + ST17 + ST19 | Chỉ hiển thị phần được phép |
| ST16 + ST23 | Export đúng historical snapshot |
| ST12 + ST16 | Draft mới không làm thay đổi bản cũ |
| ST21 + ST15 | Kết quả lọc rỗng không làm thay đổi official population |
| ST22 + ST23 | Stale context chặn xác nhận export |
| ST06 + ST14 | Thiếu authority không được retry |

### 20.3. EX-B và các điều kiện chặn

Theo D L4438–4545 kiểm V06/V08/V10/V11 → V14 → selection → permission → confirmation. Trước export đối lại output, K/s, C, T, version, selection, filter và population chính thức. ST22 chặn ghi hoặc xuất sai bản kể cả sau Preview, buộc chọn lại. Giữ scope, dấu, basis, VND, coverage và lý do withheld trong bản được phép. Kiểm mở lại CSV UTF-8 bảo toàn Unicode, literal và số 0 đầu khi có quyền. Không dùng export để tính lại hoặc bỏ restriction của C5.

<a id="tr02229"></a>

| Case | Locator | Hành vi thiết kế cần kiểm |
| --- | --- | --- |
| Export toàn bộ hoặc filtered | D4479–4494 | Giữ scope, filter, population, version, coverage |
| Withheld sau đổi tab | D6834, N27 | Không mất restriction |
| Mất màu | D6863, N28 | Giữ ý nghĩa bằng label |
| Historical Unit không có ở bản mới | D6891, N29 | Không tự chuyển sang Unit khác |
| Receipt-only | D6925, N30 | Không suy assessment hoặc KPI |
| Stale | ST22 | Chặn hành động dựa trên context hết hiệu lực |
| Export state | ST23 | Resolve lại permission và selection |

Đối N27–30 tại D L6834–6936 và EW22. Kiểm thay tab, mất màu, mất Unit cũ và receipt-only. Khi chỉ có q, binding, r, j, v thì chỉ đọc intake có thực. Với committed view, đối K và s trước và sau filter, thay tab, quay lại hoặc đổi bản. Khi không còn Unit cũ ở bản mới, giữ tham chiếu lịch sử và hiển thị giới hạn thay vì tự chọn Unit khác. Rerun UI không tạo lệnh ngầm. Giữ CASE-R01–08, CASE-D2-R01–18, N01–30 và NC01–07 làm đối chứng thiết kế. F chưa được cấp quyền kiểm chính thức hai matrix của D.

<a id="predicates"></a>

| Action | Guard |
| --- | --- |
| V | Target version tồn tại, preview trước khi đổi K/s |
| P | Có input/context đủ cho preview tương ứng |
| N | Người dùng xác nhận gói, binding và intent |
| Y | Writer cũ đã bị loại trừ, durable inspection và retry eligibility đạt |
| A | Intent đánh giá mới, version và predecessor hợp lệ |
| H | Lookup theo identity có thực, không tự ghi |
| D | Có target hoặc locator được phép đọc |
| B | Có context gọi còn hợp lệ |
| X | Committed view, đúng K/s, permission, selection và xác nhận |

<a id="e21"></a>

## 21. Non-functional Requirements Register

Đọc theo NFR-ID. Chữ đầu chỉ domain trong thứ tự I/R/P/F/C/D/U/M/B. Đối A §14, B VER1 và D §25. AR và AI cần giữ đúng yêu cầu hoặc invariant đã có thẩm quyền. DC phải dẫn ngược về contract. PM chỉ là phương pháp đo dự kiến. Mọi target, công cụ, phiên bản môi trường và ngưỡng bổ sung cần quyết định riêng của PO.

<a id="tq1703"></a>

| Ký hiệu | Phân loại |
| --- | --- |
| AR | Approved requirement |
| AI | Approved design invariant |
| DC | Derived design constraint cần đối chiếu với contract |
| PM | Proposed measurement |
| OPEN | Chờ quyết định target hoặc tiêu chí định lượng |
| DEFERRED | Chi tiết phụ thuộc implementation |

<a id="tq1718"></a>

| Mã | Preconditions và environment dependency |
| --- | --- |
| ENV1 | Build đã được phép chạy, Python, SQLite, driver, OS, cấu hình và dependency được định danh |
| ENV2 | ENV1 cùng máy, CPU, RAM, storage, dung lượng trống và cache state được ghi nhận |
| ENV3 | ENV1 cùng Streamlit, browser, kích thước hiển thị, input device và hỗ trợ accessibility |
| ENV4 | ENV1 cùng UI/CLI/process identity, ownership và thời điểm cạnh tranh được kiểm soát |
| ENV5 | ENV1 cùng storage, quyền truy cập và vùng backup/restore riêng được cấp quyền |
| ENV6 | ENV1 cùng dependency lock, rule/config/mapping versions và môi trường tái dựng |

<a id="tq1727"></a>

| Mã | Repetition policy đề xuất |
| --- | --- |
| RP1 | Tái kiểm trên từng partition, biến thể và boundary áp dụng. Lặp lại sau thay đổi dependency |
| RP2 | Lặp theo các thứ tự sự kiện và failure point đã duyệt, giữ riêng từng attempt |
| RP3 | Lặp cold/warm theo chế độ đã đăng ký, số lần do phương án đo được duyệt xác định |
| RP4 | Đánh giá theo từng role, route, state và môi trường UI được chọn |
| RP5 | Tái dựng trên từng build/config hoặc recovery point thuộc scope |
| RP6 | Rà cả trường hợp hợp lệ và sai quyền, mỗi thay đổi cấu hình liên quan cần kiểm lại |

<a id="tr02451"></a>

| Domain | NFR | Workload references ngoài Performance |
| --- | --- | --- |
| Integrity | 3 | 7 |
| Reliability | 3 | 5 |
| Reproducibility | 2 | 3 |
| Performance | 5 | Tách riêng §22 |
| Concurrency | 3 | 5 |
| Data Protection | 3 | 4 |
| Usability | 3 | 6 |
| Maintainability | 3 | 4 |
| Backup | 3 | 3 |
| **Tổng** | **28** | **37** |

### 21.1. Register 28 NFR

Đọc WL như tham chiếu workload ở §22. Mỗi dòng ghép với owner, gate và hạn chế theo dải ID phía dưới. Ghi case và điều kiện, build, output, metric có đơn vị, sai khác, source và người quan sát. Khi không có target được duyệt chỉ báo observation. Không lấy số đo thay xác minh correctness.

<a id="nfr"></a>

| ID | Objective, risk và authority | Setup, observation, metric và đơn vị | Evidence và decision rule |
| --- | --- | --- | --- |
| I01 | Giữ byte/literal, ngăn mất raw · AG, A516, B567–577, C§7 · AR/AI | ENV1, WL01/02, RP1. So artifact trước/sau lưu và export. Byte length, số vị trí sai, số literal thay đổi | Digest, byte comparison, locator diff. Mọi thay đổi trái contract là FAIL |
| I02 | Exact VND và arithmetic · DEC003/004, B590 · AR/AI | ENV1, WL01/02/04, RP1. Quan sát binding, aggregate và export. Chênh lệch VND có dấu/absolute, lỗi representation | Member ledger và exact calculation. Vi phạm M2 hoặc sai trị số là FAIL |
| I03 | Referential integrity · B422–531,901–906 · AI | ENV1, WL02/06, RP1. Kiểm connection, FK và read-back. Số orphan, sai endpoint, cross-snapshot reference | Constraint evidence và affected rows. Reject đúng, không tạo quan hệ trái contract |
| R01 | Processing ổn định, cô lập lỗi · A§7,C§§6–9 · AI/DC | ENV1, WL02/05, RP1. Quan sát trạng thái theo stage. Count success, failure, unresolved và sai continuation | State log, input/result mapping. Kết quả và phạm vi dừng phải đúng contract |
| R02 | Idempotency · C1529–1535,1551–1567 · AI | ENV4, WL07, RP2. So q,d,r,g,t,s trước/sau replay. Count duplicate, conflict, extra receipt/run | Binding, proof và audit. Cùng intent không tạo kết quả trùng, delivery khác không bị gộp sai |
| R03 | Transaction consistency · B901–904,C§22 · AI | ENV4, WL02/07, RP2. Quan sát trước/sau commit. Count partial generation, lost commit và sai visibility | Durable state, transaction log, historical read. Chặn publication không nguyên tử |
| P01 | Tái lập kết quả từ manifest · A517,B TX2,C§21 · AI | ENV6, WL01/02, RP5. So input/rule/config và output theo canonical business identity. Count mismatch | Manifest, version, member diff. Mọi khác biệt nghiệp vụ phải có căn cứ |
| P02 | Đọc lịch sử đúng snapshot · B§16,C§23,D§22 · AI | ENV1, WL06, RP5. Chọn lại bản cũ sau cập nhật. Count historical mismatch, sai projection/predecessor | Snapshot references, claims tại T, restriction. Bản cũ giữ nguyên nội dung và quyền tương ứng |
| F01 | Ingestion latency · A522,C§6–7 · PM/OPEN | ENV2, WL-01 S, WL-02 P, WL-03 P, WL-04 P, RP3. Từ bắt đầu nhận đến TX1 durable. Thời gian/receipt, byte/giây, record/giây có căn cứ | Timestamp và inventory. Báo baseline, chỉ so target đã duyệt |
| F02 | Reconciliation duration · A522,C§§10–22 · PM/OPEN | ENV2, WL-01 S1, WL-02 P, WL-03 P, WL-04 P, WL-05 P, RP3. TX2/start generation đến atomic seal. Thời gian/run và Unit/giây | Stage timeline, manifest, count success/failure. Chưa có target |
| F03 | Query và drill-down · B AP01–16,D§16 · PM/OPEN | ENV2/3, WL-01 S2, WL-02 S3, WL-04 P, WL-05 P, WL-06 P, WL-08 S, RP3. Request đến kết quả, tách DB và UI. Thời gian/request, số endpoint trả về | Query identity, cache state, selected context. Target OPEN |
| F04 | Report/export duration · C§20,D§21 · PM/OPEN | ENV2/3, WL-05 S4, WL-08 P, RP3. Report request đến view, export confirm đến hoàn tất. Thời gian/output và byte/giây | Output count, scope, completion, restriction. Kết quả sai quyền không đủ điều kiện benchmark hợp lệ |
| F05 | Memory và storage growth · A522,B§§12–13 · PM/OPEN | ENV2, WL-02 P, WL-03 P, WL-04 P, WL-06 P, WL-08 S, RP3. Peak memory, DB, temporary và growth. Byte, byte/delivery hoặc byte/snapshot | Memory trace, physical inventory và marginal growth. Target OPEN |
| C01 | Single writer · DEC009,A512,C1461 · AI | ENV4, WL07, RP2. UI/CLI và recovery cạnh tranh. Số owner được phép ghi đồng thời, unauthorized writes | Ownership timeline. Vi phạm single writer là FAIL |
| C02 | Read isolation · C§22–23,D§19 · AI | ENV4, WL06/07/08, RP2. Đọc/xuất trong reassessment. Count mixed snapshot, draft exposure | K/s từng response và output. Chặn bản trộn hoặc chưa commit |
| C03 | Lock và stale writer · C155,IR12,RC07–08 · AI/PM | ENV4, WL07, RP2. Quan sát chờ, conflict, release, late completion. Thời gian chờ và số conflict | Lock history, writer proof. Invariant ownership bắt buộc, latency target OPEN |
| D01 | Local protection và synthetic policy · AG,A519 · AR/AI | ENV5, WL02, RP6. Rà vị trí file, quyền truy cập, phạm vi dữ liệu. Số artifact sai quyền hoặc sai vị trí | Access/config inventory. Bất kỳ vi phạm approved boundary phải được xử lý |
| D02 | Logging minimization · A519,C§24 · AI/DC | ENV1/5, WL04/05, RP6. So nội dung log với mục đích audit được duyệt. Count trường dư, thiếu audit locator | Log sample có kiểm soát và mapping. Giữ trace cần thiết, chặn lộ thông tin ngoài mục đích |
| D03 | Export boundary · A519,D4438–4545 · AI | ENV3/5, WL08, RP6. Đối view, selection và file xuất. Count sai scope, withheld leak, literal alteration | Permission record và export comparison. Không xuất vượt quyền hoặc mất restriction |
| U01 | Tiếng Việt, Unicode, ID dài · AG,A121,D§§12–17 · AR/AI | ENV3, WL01/08, RP4. Đọc list/detail/trace/export. Số literal sai, nội dung bị cắt làm mất nghĩa | View evidence và task observation. Giữ được nhận diện và nội dung |
| U02 | Keyboard, focus, contrast, non-color · D N28,§25 · AI/DC/PM | ENV3, WL05/08, RP4. Theo §21.2, kiểm bàn phím, focus trước và sau rerun, action không tiếp cận được, ý nghĩa khi mất màu, contrast thực và nội dung screen reader theo route, role, view, element, state và version. Đếm action không tiếp cận được, mất focus và trạng thái chỉ phân biệt bằng màu. Đo tỷ lệ tương phản. | D.4 §25 và N28. Ghi đường phím, thứ tự focus, cây accessibility, lời đọc, màu và tỷ lệ kèm môi trường, sai khác và nhận xét người quan sát. Threshold OPEN, PO quyết định, runtime NOT_VERIFIED. Interaction evidence, nhận xét người dùng. Tiêu chí định lượng accessibility cần quyết định nếu bổ sung |
| U03 | Error recovery dễ hiểu · D§§13,19–22 · AI/DC | ENV3/4, WL05/07, RP4. Quan sát người dùng phát hiện lỗi và quay lại đúng context. Count recovery sai, duplicate action, thời gian thao tác | State trace và human observation. Hành vi đúng contract, target thời gian OPEN |
| M01 | Shared Business Rules engine · DEC009,A518 · AI | ENV6, WL01/02, RP5. So CLI/UI cùng manifest. Count business mismatch và logic bị nhân bản | Dependency evidence, output diff. UI/CLI không tạo hai diễn giải nghiệp vụ |
| M02 | Dependency/config reproducibility · A518,B§29 · AI/DC | ENV6, WL02, RP5. Tái dựng môi trường theo version đã ghim. Count missing/unresolved dependencies và config drift | Environment manifest và run identity. Chênh lệch không lý giải được cần kiểm lại |
| M03 | Migration integrity và testability · A518,B906,C§24 · DC/DEFERRED | ENV6/5, WL06, RP5. Khi có migration được duyệt, so trước/sau theo schema contract và lịch sử. Count lost rows, changed semantics, unresolved checks | Version mapping, integrity diff và rollback evidence. Chưa có migration được phép |
| B01 | Consistent backup · A520,B906 · AI/DC | ENV5, WL06, RP5. Đối backup set với manifest và recovery point. Count missing artifact, digest mismatch | Backup inventory và digest. Không công nhận bản thiếu thành phần |
| B02 | Restore và historical preservation · A520,B2054 · AI/DC/PM | ENV5/6, WL06, RP5. Restore vùng riêng và đọc lại. Thời gian phục hồi, số snapshot/locator sai | Restore log và business diff. Kiểm consistency. RTO/RPO OPEN |
| B03 | Crash recovery · A520,C§§22–23 · AI/PM | ENV4/5, WL07, RP2. Gián đoạn theo boundary và kiểm durable state. Thời gian recovery, số lost/duplicate commit | Timeline, attempt và read-back. Không cho mất committed history hoặc công bố dở |

<a id="owners"></a>

| NFR IDs | Target status | Owner thực hiện dự kiến | Gate | Residual limitation |
| --- | --- | --- | --- | --- |
| I01–03 | Invariant A hiện hành | C1/C3/C4 | P5–6 | Driver và storage chưa xác minh |
| R01–03 | Invariant A, thống kê vận hành OPEN | C1–5 | P5–6 | Chưa có failure execution |
| P01–02 | Invariant A | C4 và shared engine | P5–6 | Dependency chưa triển khai |
| F01–05 | Measurement PROPOSED, target OPEN | Executor đo hiệu năng | P6 khi được phép | Chưa có workload/hardware baseline |
| C01–03 | Single writer/isolation bắt buộc, thời gian chờ OPEN | C4 | P5–6 | Chưa biết lock behavior thực tế |
| D01–03 | Approved boundary, chi tiết triển khai deferred | Executor và người được PO giao quản lý local | P5–7 | Phụ thuộc môi trường |
| U01–03 | Contract hiện hành, target định lượng OPEN | C6, NV/CV, PO | P6–7 | Cần human observation |
| M01–03 | Shared engine bắt buộc, chi tiết dependency/migration deferred | Executor triển khai | P5–6 | Chưa có build |
| B01–03 | Integrity bắt buộc, RTO/RPO OPEN | C4 và người vận hành được giao | P5–6 | Chưa có backup set |

### 21.2. Accessibility trong U02

Một nghĩa vụ U02 với nhiều điểm quan sát. Theo D §25 và N28, kiểm từng role, hành trình, view, element, state và phiên bản, cả trạng thái mất màu. Thử chỉ dùng bàn phím để vào, chọn, quay lại, khôi phục và thoát. Đối thứ tự focus, chỉ báo focus, trap, khả năng tiếp cận action, giữ K/s sau rerun và ý nghĩa nhãn khi mất màu. Lưu đường phím và bước mất focus. Không tuyên bố đạt accessibility khi chưa đo.

Với tương phản, ghim build, OS, browser, màn hình, scale, zoom, viewport, theme và trạng thái. Xác định foreground và background thực sau opacity, overlay, selection hoặc gradient tại vị trí đo. Giữ bằng chứng cách chọn vùng, công cụ, phiên bản, phương pháp và tỷ lệ, kể cả trường hợp chưa xác định được nền. Không dùng palette thiết kế thay quan sát. Đối riêng readability bằng người rà, chỉ so ngưỡng khi có locator và applicability được duyệt.

<a id="tz953"></a>

| Nhóm phần tử | Trạng thái cần quan sát | Nội dung đo |
| --- | --- | --- |
| Text | Normal, selected khi áp dụng | Text trên background thực tế |
| Label | Normal, required, disabled khi áp dụng | Label và thông tin liên kết |
| Status | Confirmed, pending, withheld, historical | Status text, icon có nghĩa và nền |
| Warning | Active, partial, disputed | Warning text và nền chứa |
| Error | Validation, failure, recovery | Error text, summary và indication |
| Action | Enabled, disabled, selected | Label, icon, boundary cần thiết |
| Focus indicator | Keyboard focus | Indicator với vùng nền tiếp giáp |
| Table/KPI | Normal, selected, restricted | Header, unit, value và annotation |
| Form control | Default, focused, invalid | Input text, label, border và feedback |

<a id="tz1025"></a>

| Evidence field | Nội dung |
| --- | --- |
| Observation identity | ID phép quan sát |
| Build identity | Application, dependency và component version |
| Route context | Role, route, view và snapshot |
| Element locator | Element, label hoặc control ID có thể truy lại |
| State | Enabled, disabled, selected, focused hoặc trạng thái tương ứng |
| Foreground | Giá trị màu quan sát |
| Background | Giá trị màu quan sát |
| Method | Phương pháp đo và version nếu có |
| Ratio | Kết quả định lượng thực tế |
| Environment | Browser, theme, viewport, scaling |
| Supporting evidence | UI capture hoặc inspection record |
| Threshold reference | OPEN hoặc locator của threshold đã duyệt |
| Discrepancy | Khác biệt quan sát được |
| Human observation | Nhận xét có căn cứ nếu có |

<a id="tz1044"></a>

| Trường hợp | Cách ghi nhận |
| --- | --- |
| Wireframe có nhãn và hierarchy rõ | Design-level observation |
| Có giá trị màu và ratio đo thực tế | Runtime measurement available |
| Có threshold được duyệt và đủ căn cứ so | Có thể đánh giá theo tiêu chí đó |
| Chưa có threshold | OPEN — chưa kết luận đạt ngưỡng |
| Chưa chạy giao diện | NOT_VERIFIED |

Với screen reader, đối nội dung được thông báo cùng UI state và nghĩa nghiệp vụ. Lưu cây accessibility, transcript, tên, role, state, value, focus và điều kiện tái lập. Tách quan sát, expected, mức đủ căn cứ, sai khác, threshold OPEN và giới hạn môi trường.

<a id="tz1068"></a>

| Thuộc tính | Phương pháp đề xuất |
| --- | --- |
| Preconditions | Build được phép, đúng dữ liệu và state có thể tái lập |
| Representative roles | Nhân viên NV và Chuyên viên CV |
| Routes | JR-01–08 theo applicability và permission |
| Environment | OS, browser, Streamlit, screen reader và version |
| Language | Tiếng Việt, Unicode, quy ước phát âm số và ký hiệu |
| Interaction | Keyboard navigation và screen reader interaction |
| Observation point | Trước/sau action, focus change, rerun, loading, error và recovery |
| Expected source | PLAN NFR-U02, D.4 §§11–25 và N28 |
| Decision owner | Human PO đối với tiêu chí và threshold, người kiểm được giao ghi observation |
| Execution gate | Runtime implementation và quyền kiểm riêng |
| Limitation | Chưa xác định công cụ, compatibility matrix hoặc threshold chính thức |

<a id="tz1084"></a>

| Route | Vai trò | Trọng tâm screen reader |
| --- | --- | --- |
| JR-01 | NV/R | Kết quả đối soát, sáu chiều, tiền, số dư và outcome |
| JR-02 | NV/E | Missing source, raw hold, Unit và hướng xử lý |
| JR-03 | NV/T | Receipt, projection, raw locator và lineage |
| JR-04 | NV/B | KPI, population, coverage, withheld và công bố |
| JR-05 | CV/R | Outcome, basis, competing evidence và context |
| JR-06 | CV/E | Primary/additional, vị trí, issue và claim |
| JR-07 | CV/T | Evidence, reverse usage, field selector và lineage |
| JR-08 | CV/B | Historical snapshot, overlap, reporting và restriction |

<a id="tz1101"></a>

| ID | Nội dung cần quan sát | Expected behavior đề xuất | Ví dụ sai khác |
| --- | --- | --- | --- |
| SR01 | Accessible name | Tên có nghĩa, xác định được hành động hoặc trường | Nút chỉ đọc “button” |
| SR02 | Role | Phân biệt button, input, table, heading và control | Action bị đọc như text thông thường |
| SR03 | Value | Đọc đúng giá trị hiện hành | Giá trị cũ còn lại sau đổi lựa chọn |
| SR04 | State | Phân biệt selected, expanded, disabled, checked theo applicability | Disabled bị đọc như enabled |
| SR05 | Label association | Label liên kết đúng control | Không biết input cần nhập gì |
| SR06 | Reading order | Luồng đọc phù hợp cấu trúc và nghĩa | Đọc giá trị trước tiêu đề hoặc context |
| SR07 | Focus order | Di chuyển theo trình tự thao tác hợp lý | Focus nhảy sang vùng không liên quan |
| SR08 | Keyboard navigation | Thao tác cần thiết có đường phím hợp lệ | Không thể mở detail bằng bàn phím |
| SR09 | Focus sau rerun | Giữ hoặc phục hồi context và điểm thao tác phù hợp | Mất Unit hoặc quay về đầu trang không có thông báo |
| SR10 | Status announcement | Nhận biết tiến trình, kết quả và thay đổi trạng thái | Commit hoàn tất nhưng không nhận biết được |
| SR11 | Validation error | Xác định trường, lỗi và hướng sửa | Chỉ đổi màu trường lỗi |
| SR12 | Error summary | Nhận biết tổng hợp lỗi và vị trí cần xử lý khi áp dụng | Thông báo lỗi nằm ngoài luồng đọc |
| SR13 | Disabled action | Nhận biết lý do bị chặn qua nội dung có thể tiếp cận | Nút không hoạt động và không có lý do |
| SR14 | Table header và unit | Giá trị liên hệ đúng header và đơn vị | Đọc số tiền thiếu đơn vị hoặc sai cột |
| SR15 | KPI và numeric semantics | Đọc được dấu, VND, số âm, phần trăm và căn cứ cần thiết | Mất dấu âm hoặc nhầm tỷ lệ với số lượng |
| SR16 | Withheld, missing, undefined | Phân biệt trạng thái và nguyên nhân | Mọi trường hợp đều được đọc thành 0 |
| SR17 | Loading và empty | Phân biệt đang xử lý, chưa có dữ liệu, kỳ rỗng và lọc rỗng | Đang tải bị hiểu là kết quả rỗng |
| SR18 | Recovery | Nêu đối tượng, vấn đề, ảnh hưởng và hành động hợp lệ | Đề nghị retry khi chưa rõ commit |
| SR19 | Historical context | Nhận biết snapshot, version, trạng thái lịch sử và giới hạn | Bản cũ bị hiểu là bản hiện hành |
| SR20 | Export control | Nhận biết selection, confirmation, permission và restriction | Bản xuất bị chặn vẫn được thông báo như thành công |

1. Ghim route, role, build, environment và K/s.
2. Ghi trạng thái ban đầu và accessible structure.
3. Di chuyển bằng keyboard theo hành trình được phép.
4. Ghi thứ tự focus, accessible name, role, state và value.
5. Quan sát nội dung thực tế được thông báo.
6. Thực hiện thay đổi điều kiện có căn cứ trong scope được phép.
7. Quan sát rerun, loading, validation, result và recovery.
8. Đối chiếu thông tin được thông báo với UI state và source semantics.
9. Ghi sai khác, điều kiện tái lập và giới hạn.
10. Chỉ kết luận theo tiêu chí có thẩm quyền tương ứng.

Không yêu cầu screen reader phải phát âm theo một câu chữ duy nhất nếu ý nghĩa nghiệp vụ được bảo toàn và chưa có tiêu chí quy định cách đọc cụ thể.

<a id="tz1153"></a>

| Tình huống | Ngữ nghĩa phải bảo toàn |
| --- | --- |
| SC-05/v1 | 0/1, giá trị tỷ lệ bằng 0 |
| SC-15a/v1 | 0/0, kỳ rỗng đã xác nhận, tỷ lệ không xác định |
| SC-15b/v1 | Thiếu nguồn đối tác, coverage 1/2, hoãn công bố |

Đối thêm rerun làm mất context, mất nhãn khi bỏ màu và quyền export bị hạn chế. Không chấp nhận thông báo ngầm cho phép export khi guard đang chặn. Bằng chứng vận hành và đánh giá của người dùng còn thiếu.

<a id="e22"></a>

## 22. Performance and Capacity

ED-04 PF-C · PO/BA xác định tác vụ NV/CV, lượng file, phân bố kích thước, tải cao điểm, mật độ claim, lịch sử cần giữ, cấu hình máy, concurrency, thời gian có thể chờ và tác động nghiệp vụ. Sau khi có quyền, đo baseline trên cấu hình đại diện, đối với nhu cầu, giải thích khác biệt, hiệu chỉnh và trình PO quyết định target. Tách phê duyệt workload, cấp quyền benchmark, chọn ngưỡng và nghiệm thu. Không suy capacity từ 18 raw của WL-01.

<a id="workloads"></a>

| ID | Objective và dimensions cần chốt | Distribution và processing path | Correctness precondition |
| --- | --- | --- | --- |
| WL-01 | Frozen reference, DS-01/SC-00/v1 | Phân bố W hiện có, intake đến reporting | Đúng scoped assertions và permission |
| WL-02 | Synthetic baseline, số file, record, Unit, claim | Hỗn hợp flow thông thường do PO xác nhận | Contract hợp lệ và profile manifest |
| WL-03 | Synthetic growth, thay đổi số record và kích thước file | Giữ distribution đối chứng khi tăng một dimension | Duy trì quy tắc và khả năng giải trình population |
| WL-04 | Evidence-heavy, số claim/item, selector và edge | Nhiều usage, history, conflict và drill-down | Economic identity và AP08 đúng |
| WL-05 | Exception-heavy, số group, reason, site, missing | Competition, DQ, manual review paths | Unit, P/A/V và restrictions đúng |
| WL-06 | Historical growth, delivery, projection, snapshot | Nhiều version, predecessor, historical reads | Bản cũ bất biến, đủ manifest |
| WL-07 | Concurrent access, reader, request, writer và retry | UI/CLI, read trong ghi, contention | Single writer và atomic publication |
| WL-08 | Reporting/export, số member, filter và kích thước output | Summary, drill-down, export đầy đủ hoặc selection | Coverage, permission và context nhất quán |

- Workload ID, revision và objective.
- Dataset version và synthetic generation authority.
- Volume, distribution, source balance và evidence density thực tế.
- Manifest, byte length và digest.
- Build/version, configuration và môi trường.
- Phạm vi expected/invariant.
- Metric cần thu và điều kiện kết thúc.
- Quyền tạo dữ liệu, quyền thực thi và quyền sử dụng kết quả.

### 22.1. Ma trận hai chiều

Chỉ tính F01–05 × WL-01–08. P là phép đo chính, S là bổ trợ, S1–S4 là bổ trợ có điều kiện, X loại khỏi quan hệ đo này. Cạnh điều kiện được giữ khi lập kế hoạch, chỉ đo khi thỏa điều kiện. Không tự đổi S thành P. Đối (F, WL, vai trò, điều kiện) theo hai chiều và ma trận. Tách 37 tham chiếu của tám domain khác.

<a id="perf-forward"></a>

| NFR | Quan hệ WL đầy đủ | Điểm đo |
| --- | --- | --- |
| F01 | WL-01 S, WL-02 P, WL-03 P, WL-04 P | Tiếp nhận đến xác nhận bền TX1, tách nguồn và phiếu |
| F02 | WL-01 S1, WL-02 P, WL-03 P, WL-04 P, WL-05 P | Run có manifest đến seal TX3/TX4, tách thời gian chờ |
| F03 | WL-01 S2, WL-02 S3, WL-04 P, WL-05 P, WL-06 P, WL-08 S | Query và drill-down đúng snapshot, tách engine và UI |
| F04 | WL-05 S4, WL-08 P | Lập báo cáo và xuất được phép đo riêng, S4 chỉ lập báo cáo |
| F05 | WL-02 P, WL-03 P, WL-04 P, WL-06 P, WL-08 S | Tài nguyên theo đường chạy, tăng trưởng bền tách đỉnh tạm |

<a id="perf-reverse"></a>

| Workload | Quan hệ F đầy đủ | Phạm vi quan sát |
| --- | --- | --- |
| WL-01 | F01 S, F02 S1, F03 S2 | Frozen reference, chỉ đối chiếu đường xử lý trong phần có căn cứ |
| WL-02 | F01 P, F02 P, F03 S3, F05 P | Synthetic baseline, ghi cấu hình và mốc tài nguyên, volume OPEN |
| WL-03 | F01 P, F02 P, F05 P | Synthetic growth, so delta theo tải với baseline tương thích, volume OPEN |
| WL-04 | F01 P, F02 P, F03 P, F05 P | Evidence-heavy, tách chi phí nhận, xử lý claim, đọc selector và lưu lineage |
| WL-05 | F02 P, F03 P, F04 S4 | Exception-heavy, tách xử lý, mở reason/vị trí và lập báo cáo |
| WL-06 | F03 P, F05 P | Historical growth, đọc đúng phiên bản và đo tích lũy, giữ lịch sử bất biến |
| WL-07 | ∅ | Concurrent access, giữ single writer, isolation, stale và contention |
| WL-08 | F03 S, F04 P, F05 S | Reporting/export, tách đọc, lập, xuất và đỉnh tài nguyên dưới quyền hiện hành |

<a id="perf-conditions"></a>

| Điều kiện | Cặp | Điều kiện bổ sung |
| --- | --- | --- |
| S1 | F02 ↔ WL-01 | Có reconciliation run đúng phạm vi tham chiếu, được phép và đủ correctness prerequisites |
| S2 | F03 ↔ WL-01 | Có committed snapshot hợp lệ, query xác định và căn cứ kiểm kết quả |
| S3 | F03 ↔ WL-02 | Có baseline query mix, parameters, snapshot và cache policy xác định |
| S4 | F04 ↔ WL-05 | Có đường lập báo cáo ngoại lệ với membership và publication scope xác định |

<a id="perf-matrix"></a>

| NFR | WL-01 | WL-02 | WL-03 | WL-04 | WL-05 | WL-06 | WL-07 | WL-08 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F01 | S | P | P | P | X | X | X | X |
| F02 | S1 | P | P | P | P | X | X | X |
| F03 | S2 | S3 | X | P | P | P | X | S |
| F04 | X | X | X | X | S4 | X | X | P |
| F05 | X | P | P | P | X | P | X | S |

<a id="tz841"></a>

| NFR | Workloads excluded | Count | Rationale |
| --- | --- | --- | --- |
| F01 | WL-05, WL-06, WL-07, WL-08 | 4 | Trọng tâm các profile này nằm ở xử lý ngoại lệ sau tiếp nhận, lịch sử, concurrency và output |
| F02 | WL-06, WL-07, WL-08 | 3 | Không đăng ký reconciliation duration làm objective riêng trong ba profile |
| F03 | WL-03, WL-07 | 2 | WL-03 tập trung tăng trưởng processing và tài nguyên. WL-07 kiểm concurrency constraints |
| F04 | WL-01, WL-02, WL-03, WL-04, WL-06, WL-07 | 6 | Chưa xác lập reporting/export profile riêng cho các relationship này |
| F05 | WL-01, WL-05, WL-07 | 3 | WL-01 hạn chế tham chiếu. WL-05 và WL-07 chưa có objective resource profiling độc lập |

<a id="tz688"></a>

| Workload | Điều kiện bảo toàn |
| --- | --- |
| WL-01 | 18 raw occurrences chỉ có giá trị tham chiếu trong scope đã xác định. Không suy capacity, SLA, production readiness hoặc đại diện workload doanh nghiệp |
| WL-02 | Chưa có volume hoặc distribution được PO duyệt |
| WL-03 | Chưa có volume hoặc growth factor được PO duyệt |
| WL-04 | Phải tách ảnh hưởng evidence density lên ingestion, reconciliation, query và storage |
| WL-05 | Phân biệt reconciliation, drill-down và reporting ngoại lệ. Không nhân population theo reason |
| WL-06 | Bảo toàn immutable history và khả năng đọc snapshot cũ |
| WL-07 | Giữ một writer, kiểm quyền ghi, read isolation, stale context và contention |
| WL-08 | Giữ permission, publication restriction, selection, exact values và export correctness |

### 22.2. Đo và hiệu chỉnh

<a id="tr02552"></a>

| Measurement | Observation boundary | Safeguard |
| --- | --- | --- |
| Ingestion latency | Receive → TX1 durable | Receipt identity |
| Reconciliation duration | TX2/start → seal | Tách queue/wait |
| Query latency | Request → query response | AP và cache |
| Drill-down latency | Selection → detail | Engine/UI riêng |
| Reporting duration | Population resolve → report | Đúng membership |
| Export duration | Confirm → output hoàn tất | Permission và restriction |
| Peak memory | Process scope trong execution | Cùng environment |
| Database footprint | Trước/sau boundary | Physical attribution |
| Temporary storage | High-water mark | Không cộng trùng persisted data |
| Historical growth | Delta theo delivery/projection/snapshot | Immutable history |
| Throughput | Grain trên thời gian | Tách failed và interrupted |

<a id="tz701"></a>

| Metric | Đơn vị đề xuất | Phương pháp |
| --- | --- | --- |
| Ingestion latency | Đơn vị thời gian thống nhất | Đo theo delivery hoặc request tới durable confirmation |
| Reconciliation duration | Đơn vị thời gian thống nhất | Ghim manifest và tách thời gian chờ khỏi xử lý |
| Query latency | Đơn vị thời gian thống nhất | Đo theo query identity và snapshot |
| Drill-down latency | Đơn vị thời gian thống nhất | Tách thời gian truy xuất và hiển thị |
| Reporting duration | Đơn vị thời gian thống nhất | Đo quá trình chuẩn bị và lập report trên population đã xác định |
| Export duration | Đơn vị thời gian thống nhất | Đo từ xác nhận hợp lệ đến hoàn tất output theo phạm vi cho phép |
| Peak memory | Byte hoặc bội số được ghi rõ | Ghi đỉnh tài nguyên của process scope đã xác định |
| Database footprint | Byte | Đo trước và sau boundary xử lý |
| Temporary storage | Byte | Đo đỉnh không gian tạm, ghi phạm vi bao gồm |
| Historical growth | Byte trên đơn vị tăng trưởng đã xác định | So delta theo delivery, projection, snapshot hoặc lịch sử |
| Throughput | Số đơn vị xử lý trên thời gian | Ghi rõ grain và tách successful, failed, interrupted |

- Ghi CPU, RAM, storage, OS, Python, SQLite, driver, Streamlit và dependency.
- Phân biệt cold start với warm execution.
- Ghi rõ loại cache được giữ, làm mới hoặc chưa thể kiểm soát.
- Tách thời gian engine, persistence, UI render và export.
- Dùng cùng workload identity khi so các build.
- Đăng ký số lần lặp và cách tổng hợp trước khi đo.
- Giữ mọi observation, timeout, failure và outlier.
- Báo thống kê phân bố khi kích thước mẫu phù hợp. Không tự đặt percentile acceptance target.
- Không loại bỏ lần chạy lỗi để làm đẹp kết quả.
- Kết quả nhanh nhưng sai membership hoặc permission phải được ghi nhận là sai correctness.

Phân rã nhu cầu lưu trữ theo Raw, Evidence, Projection, Snapshot, Index, Audit và Temporary. Đối footprint trước/sau cùng boundary, tách phần logical, vật lý và phần chưa quy được.

<a id="tq1911"></a>

| Thành phần | Grain đo |
| --- | --- |
| Raw | Artifact byte thực lưu, phân biệt delivery reference |
| Evidence | Document, item, claim, operation và version |
| Projection | Parser revision, root interval, record, field, error position |
| Snapshot | Manifest, membership, assessment, contribution, lineage |
| Index | Cấu trúc index theo dung lượng thực |
| Audit | Request, event, attempt và lịch sử cần lưu |
| Temporary | Journal, temporary processing và export đang tạo theo phạm vi đo |

- Hai delivery dùng chung artifact chỉ cộng byte vật lý một lần khi đã chứng minh dùng chung.
- Không nhân raw bytes theo số projection hoặc snapshot.
- Lineage edge được tính ở một nhóm đã xác định.
- Không cộng nguyên kích thước file DB vào tổng các thành phần đã nằm trong chính DB.
- Phân biệt dung lượng logical attributed với physical footprint.
- Ghi riêng dung lượng trống nội bộ, overhead và phần chưa phân bổ được.
- Đo temporary peak theo thời điểm, tránh cộng các đỉnh không đồng thời như một giá trị thực đo.

Đo tăng trưởng biên bằng thay đổi dung lượng chia thay đổi số đơn vị khác 0, riêng cho delivery, projection, snapshot, claim, member và lineage edge. Cố định các biến khác nếu được. Nếu nhiều biến thay cùng lúc chỉ báo hiệu ứng kết hợp và giới hạn. Không xóa lịch sử để đạt chỉ tiêu. Thay build, profile, môi trường hoặc cache policy cần rà lại khả năng dùng baseline.

<a id="e23"></a>

## 23. Transaction, Concurrency and Recovery

Đối C L405–433, B TX1–4 và W9, C §§21–23. Một writer duy nhất qua UI/CLI, kể cả recovery. Kiểm owner hợp lệ khi nhận và trước khi ghi, đọc lại trạng thái bền khi mất phản hồi. Từ chối writer cạnh tranh hoặc đã mất quyền. Ghim s cho toàn bộ read/export. Reader không được trộn draft, thế hệ cũ và mới.

<a id="rl"></a>

| RL | Boundary | Kiểm chứng |
| --- | --- | --- |
| 01 | Request confirmed | q, intent, binding |
| 02 | Byte preserved | Byte được lưu khác receipt hoàn tất |
| 03 | Delivery verification | Proof và declaration |
| 04 | Delivery identified | Đúng lần giao |
| 05 | Technical receipt | Chưa suy TX1 đã hoàn tất |
| 06 | Inventory formation | Projection và locator |
| 07 | TX1 completed | Durable confirmation |
| 08 | Acknowledged | Response cùng receipt |
| 09 | Recovery required | Lookup trước retry |
| 10 | Pending evidence | Chưa đủ căn cứ xác nhận |

<a id="tx1"></a>

| ID | Predicate | Evidence |
| --- | --- | --- |
| 01 | Request binding | 05,39,06 |
| 02 | Delivery identity | 04 và proof |
| 03 | Declaration | 03, side/version |
| 04 | Scope | Relationship đúng context |
| 05 | Original artifact | 01.bytes |
| 06 | Digest/length | Byte và length đối chiếu |
| 07 | Receipt linkage | 07.d,07.a |
| 08 | Revision | Parser, contract, locator |
| 09 | Ownership | Đúng r,j,parent |
| 10 | Inventory completeness | Tập intake thực nhận |
| 11 | Locator | Root, record, field, vùng |
| 12 | Contract disposition | Kể cả trạng thái lỗi |
| 13 | Idempotency | Không nhân giao/receipt |
| 14 | Writer và visibility | Quyền ghi và commit bền |

<a id="tx"></a>

| TX | Căn cứ | Kiểm và expected rejection |
| --- | --- | --- |
| TX1 | B901,C1494–1497 | Không xác nhận receipt sớm |
| TX2 | B902,C1498 | Manifest bất biến trước xử lý |
| TX3 | B903,C1499–1500 | Đối ledger, partition và cardinality |
| TX4 | B904,C1499–1501 | Đủ assessment, basis, lineage, contribution và publication |

TX1 gắn receipt với byte và proof. TX2 đóng manifest. TX3 kiểm interval, partition, R05/R06 và completeness của bản sắp chốt. TX4 đối assessment, basis, lineage và công bố. TX3 và TX4 bảo vệ cùng một atomic seal tại generation s. Sai predicate bắt buộc phải chặn chốt, không để lộ partial seal. Không biến lỗi nguồn đã biểu diễn hợp lệ thành lỗi cấu trúc.

### 23.1. Yêu cầu lặp, gián đoạn và failure matrix

Kiểm ID theo C L1529–1535. Khi payload conflict phải giữ cả binding gốc lẫn nội dung trình lại, không ghi đè. Cùng digest chưa đủ chứng minh cùng lần giao. Chỉ retry khi xác minh quyền, trạng thái bền, loại trừ writer cũ và xác định đúng intent. Tạo attempt mới đúng binding, bảo toàn lần trước. Khi chưa rõ commit chỉ lookup. Reassessment tạo version và predecessor theo hợp đồng, không đổi bản cũ.

<a id="idcases"></a>

| ID | Failure/trigger | Allowed recovery | Hành vi phải ngăn |
| --- | --- | --- | --- |
| ID-1 | Double-submit cùng intent | Resolve q và kết quả hiện có | Duplicate delivery/run |
| ID-2 | Rerun, refresh, mất session | Lookup đúng binding | Tự phát sinh request ghi |
| ID-3 | Commit thành công, mất response | Trả cùng receipt hoặc s | Tạo thêm attempt |
| ID-4 | Lỗi trước chốt | Retry toàn attempt khi writer cũ bị loại trừ, t/s mới | Ghi tiếp khi chưa an toàn |
| ID-5 | Hai delivery cùng digest | Hai d/r có proof riêng, có thể dùng chung artifact | Gộp hai delivery chỉ vì digest |
| ID-6 | Reassessment | Version mới, predecessor phù hợp | Ghi đè bản cũ |
| ID-7 | Lỗi giữa assessment và publication | Giữ trạng thái lỗi/draft và bản chốt trước | Lộ assessment dở |

<a id="ir"></a>

| IR | Durable state và phương pháp | Điều kiện quay lại |
| --- | --- | --- |
| 01 | Chưa có byte hoặc chỉ có q/event | Xác nhận intent, payload và quyền ghi |
| 02 | Có byte, chưa đủ delivery proof | Đối byte, binding, length và bổ sung proof |
| 03 | Có delivery, chưa hoàn tất receipt | Tra delivery hiện hữu và uniqueness |
| 04 | Technical receipt chưa đủ inventory | Xác định phần committed và phần chưa hoàn tất |
| 05 | Gián đoạn locator | Đối parent, projection, interval và completeness |
| 06 | Unknown TX1 commit | Read-only lookup q→d→r và inspection |
| 07 | TX1 committed, mất acknowledgment | Trả cùng receipt |
| 08 | Submit lại cùng q | So binding và từng part |
| 09 | q khác, cùng delivery đã chứng minh | Resolve r hiện hữu |
| 10 | Delivery khác, cùng digest | Giữ hai identity và proof |
| 11 | Cùng q nhưng payload/proof thay đổi | Conflict, giữ original binding |
| 12 | Writer cũ chưa được loại trừ | Chặn writer mới đến khi có proof |
| 13 | Rerun, refresh, session loss | Chỉ lookup trừ khi có submit hợp lệ |
| 14 | Intake chưa có assessment | Recovery theo identity thực có, không tự sinh run |

<a id="rc"></a>

| RC | Điểm lỗi | Disposition cần kiểm |
| --- | --- | --- |
| 01 | Payload conflict | Không overwrite binding |
| 02 | Manifest conflict | Giữ manifest cũ, reassessment riêng |
| 03 | Thiếu delivery identity | Pending, giữ byte |
| 04 | Digest/length mismatch | Ghi discrepancy, chưa xác nhận |
| 05 | Manifest thiếu member | Dừng TX2 |
| 06 | Claim thiếu authority | Rút phần phụ thuộc, giữ claim |
| 07 | Stale writer | Xác minh ownership và durable state |
| 08 | Hai writer cạnh tranh | Duy trì một writer hợp lệ |
| 09 | Sau J10 | Draft chưa đủ báo cáo, giữ bản cũ |
| 10 | Giữa J11 và J12 | Chặn partial publication |
| 11 | Trước commit | Xác minh chưa committed và safe retry |
| 12 | Sau commit | Read-back cùng generation |
| 13 | Mất UI response | Lookup q và binding |
| 14 | Generation thiếu thành phần | Dừng chốt, giữ stop point |
| 15 | Predecessor sai | Chặn liên kết lịch sử sai |
| 16 | Predecessor cycle | Phát hiện vòng và giữ chuỗi hợp lệ |
| 17 | Scope/C/T/version conflict | Chặn ghi chồng business context |
| 18 | Mixed-version read | Reject và resolve lại snapshot |
| 19 | Mixed-version export | Chặn export sai bản |
| 20 | Late evidence | Reassessment hợp lệ, giữ lịch sử |
| 21 | Retry sau restriction | Không dùng retry để bỏ withholding |

Mỗi điểm lỗi cần đối timeline trước/trong/sau boundary, durable read-back, owner, identity q và binding, attempt, phần được nhìn thấy, lệnh được phép, kết quả cuối, snapshot trước và audit. Đảo thứ tự reader/writer, mất phản hồi và lặp yêu cầu là ca tương lai cần quyền riêng. Chưa fault injection hoặc kiểm concurrency thực.

<a id="e24"></a>

## 24. Backup, Restore and Historical Preservation

Theo A L520, B VER1 L906 và C §§21–23. PO xác định scope và recovery point, người vận hành được giao cùng C4 giữ bản sao và manifest. Phân biệt bốn mức sau. Việc đọc được file chỉ chứng minh một phần.

<a id="tq1958"></a>

| Mức | Điều kiện đủ để kết luận |
| --- | --- |
| Backup completion | Quá trình tạo backup kết thúc và inventory có trạng thái |
| Backup integrity | Manifest, digest, version và tập artifact đầy đủ |
| Restore success | Khôi phục được trong vùng riêng, DB mở và đọc được |
| Business consistency | Tái lập được ledger, membership, outcome, proof, lịch sử và permission |

1. Chọn recovery point và committed state được phép.
2. Xác định dependency closure của database, artifact, manifest, rule/config và runtime version.
3. Kiểm cơ chế backup nhất quán với quyền ghi và trạng thái transaction khi implementation đã được chọn.
4. Ghi inventory, length, digest và trạng thái completion.
5. Restore vào vùng riêng được phê duyệt.
6. Kiểm database integrity, FK và constraint.
7. So ledger và interval với artifact tương ứng.
8. Kiểm version chain, predecessor và historical projection.
9. Kiểm evidence lineage qua AP01/AP08.
10. Kiểm membership, restriction, withheld và historical read.
11. Ghi phần mất, không truy được hoặc không thể xác minh.

<a id="tq1983"></a>

| Tình huống | Expected response đề xuất theo invariant |
| --- | --- |
| Backup bị gián đoạn | Không xác nhận backup hoàn chỉnh |
| Artifact thiếu | Ghi missing dependency, chặn sử dụng phần bị ảnh hưởng |
| Digest sai | Giữ discrepancy, không công nhận integrity |
| DB và manifest khác recovery point | Không coi là bản phục hồi nhất quán |
| Dependency version không tương thích | Chặn phần không đọc hoặc diễn giải an toàn |
| Historical snapshot mất predecessor | Đánh dấu lỗi lịch sử, không tự dựng liên kết giả |
| Restore làm mất restriction | Verification FAIL đối với permission |
| Khôi phục sau unknown commit | Durable inspection trước mọi retry ghi |

- RTO có thể đo từ điểm kích hoạt recovery được định nghĩa đến lúc dịch vụ đáp ứng điều kiện phục hồi đã duyệt.
- RPO cần đối chiếu recovery point với committed data mới nhất được xác nhận trước sự cố.

**RTO target và RPO target tiếp tục OPEN.**

Đối lại receipt → j → position, claim tại T, predecessor, restriction và report membership trên cả bản cũ lẫn bản khôi phục. Sai byte hoặc thiếu dependency phải giữ nguyên bản nguồn, cô lập kết quả và ghi phần không thể dùng. Phương pháp backup cụ thể, quyền vận hành, thời hạn và bằng chứng round-trip còn chờ. Chưa thực hiện restore.

<a id="e25"></a>

## 25. Data Protection and Reproducibility

Giới hạn local Demo. Ghi inventory đường đi của input, database, file xuất, log, cache, bản sao và quyền đọc/ghi thực tế. Đối phạm vi và mức lộ lọt với quyền PO. Kiểm cả người được phép và sai quyền, giữ synthetic, không đưa nội dung nhạy cảm lên repository công khai. Thiếu căn cứ về quyền, bản sao hoặc retention thì chuyển PO và chặn phần liên quan. Không suy khả năng bảo vệ production.

Đối NFR-D01–03, P01–02, M01–03. Trước khi tái lập cần ghim phiên bản nguồn, artifact, parser, contract, projection, manifest, rule, mapping, config, build, dependency và runtime. So UI và CLI trên cùng intent và đầu vào hợp lệ theo literal, Unit, sáu chiều, outcome/basis, Reason, membership, metric, quyền công bố và lineage. Ghi ID lần chạy và timestamp riêng, không bỏ qua sai khác nghiệp vụ. Rà quyền, log và artifact còn sót khi lỗi hoặc gián đoạn. Chưa chốt công cụ, dependency thực hoặc thực hiện parity run.

<a id="e26"></a>

## 26. Regression and Evidence Management

Duyệt đồ thị theo hai chiều. Từ thay đổi xác định nguồn có thẩm quyền, version trước/sau, khác biệt ngữ nghĩa, điều kiện đầu vào bị ảnh hưởng và toàn bộ đầu ra cần rà.

```
PO Decision / Requirement / BR
             ↕
BDR / Contract / FLD / FM / DQ
             ↕
Component / Interface / Model / Processing
             ↕
Assessment / Membership / KPI / UI / Export
             ↕
VO / Scenario / Assertion / Evidence
             ↕
GAP / Finding / AC / Receiver
```

<a id="impact"></a>

| Trigger | Tập phải rà lại | Reuse / invalidation |
| --- | --- | --- |
| 01 Locator | ID, digest, reference và link | Có thể reuse khi chứng minh semantics không đổi |
| 02 Business Rule | DT, assessment, KPI, output, expected | Invalidate phần phụ thuộc rule version |
| 03 Parser | Byte, projection, locator, DQ và history | j mới, giữ j lịch sử |
| 04 Source contract | Schema, field, mapping và affected output | Rà lại applicability |
| 05 Mapping | Ordinal, dependency, target, lineage | Invalidate evidence phụ thuộc input/target đổi |
| 06 Model constraint | PK/FK, nullable, TX, lifecycle | Rà cả draft và committed |
| 07 Calculation | Member, sign, exact value, permission | Không tái dùng kết quả tính sai scope |
| 08 UI permission | Guard, route, tab, historical và export | Rà cả đường quay lại |
| 09 Workload | Profile, distribution và baseline | Không so trực tiếp khi profile khác |
| 10 Environment | Performance, driver, concurrency, restore | Đánh giá lại external validity |
| 11 Dependency version | Parser, timestamp, DB, engine | Pin version và tái kiểm phần dùng dependency |
| 12 Frozen oracle | Version, custody, scope, comparator | Chỉ thay theo quyền PO riêng, giữ bản cũ |

<a id="tr02736"></a>

| Counterexample | Điều phải phát hiện |
| --- | --- |
| Đổi vị trí section, nội dung giữ nguyên | Cập nhật locator khi được phép, không tự invalidate business evidence |
| Cùng số edge nhưng đổi target | Tuple difference |
| Đổi parser và dùng projection mới để đọc snapshot cũ | Historical j mismatch |
| Cùng tổng KPI nhưng khác member | Member difference |
| Retry lần sau PASS sau một FAIL hợp lệ | Giữ cả hai attempt, không chọn riêng kết quả thuận lợi |
| Workload tăng mật độ evidence | Baseline cũ không đủ khả năng so trực tiếp |
| Cùng business ID nhưng khác T | Kiểm lại claim availability và predecessor |

Bằng chứng chỉ được tái sử dụng khi thỏa đồng thời các điều kiện dưới đây.

- Đối tượng, semantics và version áp dụng còn tương thích hoặc đã có proof tương đương.
- Không có dependency liên quan bị thay đổi chưa đánh giá.
- Evidence gốc còn đầy đủ, có locator và identity.
- Environment khác biệt không ảnh hưởng kết luận đang sử dụng.
- Authority và execution gate cho phép phạm vi sử dụng lại.

Nếu chưa chứng minh được, đánh dấu evidence cần tái kiểm đối với claim tương ứng. Giữ nguyên evidence lịch sử và kết quả đã ghi nhận tại thời điểm trước.

Trong register của từng kết luận lưu VO/revision, snapshot, nguồn và locator, context, attempt, quyền, comparator, expected hoặc GAP, quan sát, evidence ID/digest, owner, finding và disposition. Gắn invalidation với thay đổi và claim bị ảnh hưởng. Giữ lịch sử, rút kết luận khỏi C và P hiện hành khi mất căn cứ, tính lại D và X theo §06.3. Không lấy lần retry thuận lợi xóa FAIL cũ. Muốn dùng lại cần proof tương đương hoặc bằng chứng mới theo đúng gate.

<a id="e27"></a>

## 27. Historical Findings, OQ and Carry-forward

Đọc CL tại CHG-030, VR và HU trước khi dùng số liệu. Duy trì nguyên trạng các kết quả khác trong CHG-030. Historical E-AC là hồ sơ TASK-003E, không phải bộ E-AC-01–18 của §30. Không đóng ngoại lệ bằng thiết kế.

<a id="preserved"></a>

| Hạng mục | Trạng thái giữ nguyên |
| --- | --- |
| Phase 3 | DONE WITH APPROVED EXCEPTIONS |
| TASK-003E | DONE WITH APPROVED EXCEPTION |
| Historical E-AC liên quan | PARTIAL |
| P3-AC-03 | PARTIAL |
| P3-AC-05 | NOT_VERIFIED |
| REV-003E-07–10 | OPEN |
| OQ-F-01–13 | OPEN |
| SC-01a/v1 | PARTIAL |
| WT02/S02/DW13/V-D19 | PARTIAL theo giới hạn lịch sử |
| DQ-02.1 | DIRECT FIXTURE GAP |
| S43/S58/S59 | Post-lock restriction |
| S46–49 | Historical subreport limitation |
| S51 | Midpoint policy OPEN |
| Raw projection | 59/59 lịch sử |
| Independent business verification | 0/59 |
| Expected/actual | NOT_PERFORMED |
| Actual v1–v3 | PARTIAL DELIVERY |
| Exposure | KNOWN ORACLE EXPOSURE |

<a id="findings"></a>

| Finding | Ảnh hưởng | Phần tiếp tục | Phần chặn | Owner → receiver / gate |
| --- | --- | --- | --- | --- |
| REV-003E-07 OPEN | 171 record g lấy nhầm lời l | Thiết kế item/selector và AP08 | Chưa xác minh actual đúng từng lời | Custodian/Executor → B,C,E/F, quyền independent run |
| REV-003E-08 OPEN | 88 record thiếu issuer riêng | Kiểm authority và purpose | Chưa xác minh provenance từng claim | Chủ nguồn/BA → C,E/F, quyền riêng |
| REV-003E-09 OPEN | Receipt scope/version/count sai | S02 expected và receipt invariants | Không nâng historical evidence SC-01a | Custodian/BA → C,D,E/F |
| REV-003E-10 OPEN | Chưa kiểm độc lập toàn trình | Coverage và comparison design | Business actual, 4 output và KPI | PO/clean executor → E/F và runtime |

OQ-F-01–13 OPEN. Bảng dưới dùng đúng locator HU, đối với C L2039–2051. Chỉ BA/chủ nguồn bổ sung căn cứ theo quyền, PO quyết định khi ảnh hưởng phạm vi. Demo giữ nhánh độc lập.

<a id="oq"></a>

| ID / HU L | Vấn đề, evidence hiện có | Tiếp tục độc lập | Phần chặn | Điều kiện xử lý và authority | Receiver gốc |
| --- | --- | --- | --- | --- | --- |
| OQ-F-01 /169 | Dictionary nguồn thật chưa có, MAP-D demo đã duyệt | Dùng MAP-D demo | Mapping thật thiếu dictionary | Chủ nguồn cung cấp raw/version, BA xác minh, PO duyệt | C/D |
| OQ-F-02 /170 | Policy cancellation chưa đủ | Giữ MODEL_GAP khi cần | Kết luận cancellation thiếu policy | Đối chiếu sự kiện hai nguồn, PO quyết định | C/D |
| OQ-F-03 /171 | Chưa có hạn PENDING | Quan sát tại T | Gắn SLA hoặc quá hạn mới | Chủ nguồn xác nhận, PO duyệt hạn | C/D |
| OQ-F-04 /172 | Người nhận cuối kỳ thực địa chưa chốt | Hai vai trò demo | Quy trách nhiệm giao chính thức | BA xác minh người dùng, PO chốt | D/F |
| OQ-F-05 /173 | Phương thức bàn giao thực địa chưa xác định | Trace và export demo | Tuyên bố đã giao ngoài thực địa | BA ghi quy trình, PO duyệt bằng chứng nhận | D/F |
| OQ-F-06 /174 | Chưa có ưu tiên tác nghiệp của CV | Display tier theo DT | Suy priority, deadline hoặc SLA | CV đề xuất, PO quyết định | D |
| OQ-F-07 /175 | Overlap chưa đủ proof trong ca liên quan | Báo riêng từng scope đủ căn cứ | Hợp population chưa chứng minh | BA đối membership/version, PO quyết quy ước mới nếu cần | B/C/D |
| OQ-F-08 /176 | Version nguồn hoặc khoản đang tranh chấp | Giữ raw, tổng phần độc lập | Giá trị đại diện hoặc residual bị tranh chấp | Chủ nguồn xác nhận bản/khoản, PO duyệt quy ước nếu cần | B/C/D |
| OQ-F-09 /177 | Chưa chốt midpoint | Giữ exact fraction và presentation không phụ thuộc | Giá trị làm tròn tại midpoint | PO quyết định khi có trường hợp phụ thuộc | C/D |
| OQ-F-10 /178 | Kỳ kế toán và hồi tố thực địa | Kỳ đối soát C | Quy kết sang kỳ doanh thu | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt mở rộng | B/C/D |
| OQ-F-11 /179 | Danh tính gốc và duplicate thực địa | Giữ nhóm/dòng và chứng cứ hiện có | Tự gộp gốc hoặc chọn Candidate | Hai chủ nguồn cung cấp H/L/X, BA kiểm, PO duyệt | B/C |
| OQ-F-12 /180 | Basis, Fee/J thực địa | Báo riêng phần đã chứng minh | Δ hoặc residual thiếu căn cứ | Chủ nguồn cấp M/F/J và hiệu lực, PO duyệt mô hình thật | B/C/D |
| OQ-F-13 /181 | Event, zone, precision và SLA thực địa | DEC-005 cho demo | Gán nghĩa mốc hoặc SLA thật | Chủ nguồn xác minh mốc, PO duyệt phạm vi bổ sung | B/C/D |

### 27.1. Nghĩa vụ chuyển tiếp

Đối 27 G và 18 H từ C, 18 D3-H từ D theo số dòng sau dấu gạch chéo. Các tham chiếu mục không ghi tên tài liệu trong bảng H là mục của C. Mã G trong bảng bàn giao khác nhóm logic G tại §14. Các mã D3-H viết tắt trong bảng chiếu kế thừa cùng tiền tố. I là implementation và RT là runtime ở cột người nhận. Các ký hiệu A–D trong cột class theo §05. Không gộp các handoff trùng cặp SRC × O. Đối tập trước và sau chiếu với [§04](#forward).

<a id="te994"></a>

| ID / L | Nghĩa vụ và bằng chứng hiện có | Class | GAP/dependency | O / Receiver |
| --- | --- | --- | --- | --- |
| G01 /2059 | AP01, U08 theo projection | A/C | Hai projection cùng receipt | O09 · E→RT |
| G02 /2060 | R05/R06, WT17 | A/C | Draft và TX3 | O09 · E→RT |
| G03 /2061 | AP08, I06/I13 | A/C | S1–S8 và selectors | O09 · E→RT |
| G04 /2062 | BR-C-04 tại RT/B | A | Khác dấu câu, giữ relation | O03 · F |
| G05 /2063 | B L1552, CK507 | HIST | Chưa có Class D mới | O13 · E/F |
| G06 /2064 | DQ-02.1, V05–07 | A/C/HIST | Thiếu direct fixture | O08 · E/PO |
| G07 /2065 | OQ direct và supplementary | A/HIST | Giữ output, receiver và OPEN | O16 · E/F |
| G08 /2066 | REV-003E-07, g/l | HIST | 171 record chưa xử lý lại | O16 · PO/E/F |
| G09 /2067 | REV-003E-08, APP1 | HIST/A | 88 issuer thiếu, gồm nghĩa vụ J0 | O16 · Chủ phiếu/PO |
| G10 /2068 | REV-003E-09, receipt | HIST | Chưa biết đủ phạm vi ảnh hưởng | O16 · Chủ nguồn/PO |
| G11 /2069 | REV-003E-10 | HIST | Independent verification 0/59 | O15 · PO |
| G12 /2070 | Historical UAT | HIST | 154 ID chưa có direct fixture | O04 · E/F/PO |
| G13 /2071 | Fractional Timing | A/C | Chưa có frozen expected cho ca kỹ thuật | O07 · E→RT |
| G14 /2072 | SC-16, post-lock evidence | B/HIST | Subreport và stimulus còn thiếu | O05 · E/F/PO |
| G15 /2073 | OQ01–03 | GOV/HIST | Dictionary, cancellation, SLA thật | O16 · Chủ nguồn/PO |
| G16 /2074 | OQ04–06 | GOV/HIST | Người nhận, giao nhận, ưu tiên | O16 · D/F/PO |
| G17 /2075 | OQ07–10 | GOV/HIST | Overlap, dispute, midpoint, kỳ | O16 · BA/PO/E/F |
| G18 /2076 | OQ11–13 | GOV/HIST | Identity, money, time thực địa | O16 · Chủ nguồn/PO |
| G19 /2077 | FM-D-04/FM-E-03 | A | Conditional input theo phép dùng | O03 · E |
| G20 /2078 | Raw interval completeness | A/C | Đối độc lập TX1/TX3, multiplicity | O08 · E→RT |
| G21 /2079 | Claim operations và late evidence | A/C | Hiệu lực, reassessment, immutable history | O12 · E→RT |
| G22 /2080 | TX3/TX4 atomic visibility | A/C | Fault injection và ID-7 | O12 · E→RT |
| G23 /2081 | Retry, conflict, stale writer | A/C | Ownership, IR, RC và ID-1–7 | O12 · E→RT |
| G24 /2082 | VER1 | A | Driver, FK, restore, performance | O13 · E/F→RT |
| G25 /2083 | Downstream responsibility | A/HIST | Tiếp nhận D đã đóng, E/F chưa đóng | O18 · E/F |
| G26 /2084 | Business/model escalation | GOV/A | Chỉ PO giải quyết khi phát sinh | O06 · PO |
| G27 /2085 | CF-004C-01–03 | A/B/C | Bảo toàn qua verification và UAT | O10 · E/F |

<a id="te1032"></a>

| ID / L | Handoff và bằng chứng hiện có | Class | GAP/dependency | O / Receiver |
| --- | --- | --- | --- | --- |
| H01 /2365 | Governance và authority, C §§1–2 | GOV | Tôn trọng CHG tại từng thời điểm | O01 · PO/F |
| H02 /2366 | REQ/BR/BDR, §25 | A | 79 typed relations và nhánh mở | O03 · F |
| H03 /2367 | Source, declaration, §§4–6,21 | A/C | RL, invalid, TX1 | O08 · D/E |
| H04 /2368 | Raw, locator, §§7,11 | A/C | Interval, projection và multiplicity | O08 · E→RT |
| H05 /2369 | FLD/FM, §25 | A | 410 cạnh, ordinal, alias | O03 · E/F |
| H06 /2370 | Architecture, §§4–5 | A | J direction, owner và response | O09 · D/E/F |
| H07 /2371 | Data model, §§24–25 | A | FK, constraint, nullable, endpoint | O09 · E→RT |
| H08 /2372 | TX, §§21–23 | A/C | Rollback, inspection, R05/07/08 | O12 · E→RT |
| H09 /2373 | DQ, §9 | A/C | Hai nhánh của 16 checks | O08 · E |
| H10 /2374 | Identity, duplicate, §§10–11 | A/C | Partition và reassessment | O06 · E |
| H11 /2375 | Assessment, §§12–16 | A/B/C | M2/T1 và biên so sánh | O07 · E |
| H12 /2376 | DT/Reason, §§16–18 | A/B/C | Basis, site, precedence | O06 · D/E |
| H13 /2377 | KPI, §§19–20 | A/B/C | RAW/ORIGINAL, J0, permission | O10 · D/E |
| H14 /2378 | Evidence, §§8,24 | A/C | APP1/2, AP01/08, J0 | O09 · E |
| H15 /2379 | Recovery, §§6,22–23 | A/C | Stale writer, retry, lost response | O12 · E→RT |
| H16 /2380 | WT, §§27–28 | B/C/HIST | S02, K08/K10, IR, RC, Class D | O05 · E |
| H17 /2381 | Exceptions/OQ, §§26–27 | GOV/HIST | Giữ OPEN và limitation | O16 · PO/F |
| H18 /2382 | AC và downstream, §§28–30 | GOV/HIST | Digest, Review, UAT, phạm vi | O18 · F |

<a id="te1155"></a>

| ID / L | Nghĩa vụ và bằng chứng hiện có | Class | GAP/dependency | O / Receiver |
| --- | --- | --- | --- | --- |
| D3-H01 /7728 | IA-C, 7/14/11/10 | A/C | Navigation thực tế | O11 · E/F |
| D3-H02 /7729 | DD1-C01–16 | A | Bảo toàn 16 quyết định | O11 · E/F |
| D3-H03 /7730 | 78 mappings, 66 FLD | A | Mapping và two-way trace | O03 · E/F |
| D3-H04 /7731 | S1–S9, 39/33 | A/C | Secondary visibility và navigation | O11 · E/F |
| D3-H05 /7732 | KPI grain, coverage, permission | A/B | Runtime publication | O10 · E/F |
| D3-H06 /7733 | K08/K10 | A/B/C | Đúng member, item và J0 | O10 · E/F |
| D3-H07 /7734 | 299 guards | A/C | Predicate enforcement | O11 · E/F |
| D3-H08 /7735 | JR03, JR05, DW06/24,17/19 | A/C | Intake và conditional navigation | O11 · E/F |
| D3-H09 /7736 | AP01–04 | A | Raw và cardinality độc lập | O09 · E/F |
| D3-H10 /7737 | AP08, I06/I13 | A | Selector và field-level trace | O09 · E/F |
| D3-H11 /7738 | Ledger, raw hold, Scope Unit | A/B | Không tạo Unit giả | O08 · E/F |
| D3-H12 /7739 | Tám wireframe bổ sung | A/C | Giữ đúng hậu tố vùng | O11 · E/F |
| D3-H13 /7740 | Literal có biên | A/C | Unicode, khoảng trắng, leading zero | O07 · E/F |
| D3-H14 /7741 | CASE 8/18, N30, NC7 | C | Không trộn namespace hoặc loại evidence | O11 · E/F |
| D3-H15 /7742 | D-AC16, U15, U03-A–E | GOV/HIST | V09 có điều kiện tại U04/11/14 | O17 · E/F |
| D3-H16 /7743 | REV4, OQ13, lịch sử | GOV/HIST | Không làm mất limitation | O16 · E/F |
| D3-H17 /7744 | Runtime UI và export | A/C | Tab, receipt-only, stale, accessibility, retry | O11 · E |
| D3-H18 /7745 | Matrix A/B và U03 | A/HIST | F kiểm register chính thức | O18 · F |

<a id="handoffs"></a>

| Source | Obligation | Handoff IDs | Records |
| --- | --- | --- | --- |
| SRC-27 | O01 | H01 | 1 |
| SRC-27 | O03 | G04,G19,H02,H05 | 4 |
| SRC-27 | O04 | G12 | 1 |
| SRC-27 | O05 | G14,H16 | 2 |
| SRC-27 | O06 | G26,H10,H12 | 3 |
| SRC-27 | O07 | G13,H11 | 2 |
| SRC-27 | O08 | G06,G20,H03,H04,H09 | 5 |
| SRC-27 | O09 | G01,G02,G03,H06,H07,H14 | 6 |
| SRC-27 | O10 | G27,H13 | 2 |
| SRC-27 | O12 | G21,G22,G23,H08,H15 | 5 |
| SRC-27 | O13 | G05,G24 | 2 |
| SRC-27 | O15 | G11 | 1 |
| SRC-27 | O16 | G07–10,G15–18,H17 | 9 |
| SRC-27 | O18 | G25,H18 | 2 |
| SRC-28 | O03 | D3-H03 | 1 |
| SRC-28 | O07 | D3-H13 | 1 |
| SRC-28 | O08 | D3-H11 | 1 |
| SRC-28 | O09 | D3-H09,D3-H10 | 2 |
| SRC-28 | O10 | D3-H05,D3-H06 | 2 |
| SRC-28 | O11 | D3-H01,02,04,07,08,12,14,17 | 8 |
| SRC-28 | O16 | D3-H16 | 1 |
| SRC-28 | O17 | D3-H15 | 1 |
| SRC-28 | O18 | D3-H18 | 1 |
| **Tổng** | **23 pairs** | **63 IDs** | **63** |

<a id="cf"></a>

| ID | Invariant | Evidence E.3 |
| --- | --- | --- |
| CF-004C-01 | Population, rational, overlap, version | S46–51, EW16 |
| CF-004C-02 | P/A/V, alias, primary/additional | S41–43, EW10 |
| CF-004C-03 | Sáu chiều độc lập và outcome basis | S21, EW07 |
| CF-004D-01 | Raw inventory, receipt, assignment và publication | S57, EW11 |
| CF-004D-02 | Fee conflict, J0, Timing và primary | S21, EW07 |
| CF-004D-03 | Zero, undefined, withheld, rounding | S13,44,45,50,51 |

### 27.2. Thiếu hụt theo nghĩa vụ

14 GAP-E1, 41 liên kết. E2+ trong cột receiver là mốc phát sinh nghĩa vụ từ E.2 trở đi, không phải quyền mới. Đọc cùng [EC-G01–12](#ec-gap). Nguồn được kiểm digest trong §04 không xác nhận byte của tài liệu lịch sử khác. ED đã có lựa chọn nhưng các bước sau vẫn cần quyền riêng. Mỗi dòng ghi phần bị chặn và điều kiện cần để receiver xử lý.

<a id="gaps"></a>

| GAP | O | Disposition | Chặn | Bằng chứng hoặc gate | Receiver |
| --- | --- | --- | --- | --- | --- |
| GAP-E1-001 | 01,02,17 | Đã xác minh chín nguồn §04. Tài liệu lịch sử ngoài danh mục giữ giới hạn kế thừa. | Đồng nhất byte ngoài manifest | Bản nguồn có provenance | PO/Reviewer |
| GAP-E1-002 | 06,07,10,11,16 | OQ-F-01–13 OPEN | Kết luận phụ thuộc OQ chưa quyết | Chứng cứ, policy theo từng OQ §27 | Chủ nguồn/BA/PO · khi phát sinh |
| GAP-E1-003 | 04 | 154 NO_DIRECT, cần PO nếu bổ sung fixture | Tuyên bố 206 ID có fixture trực tiếp | Fixture bổ sung nếu PO phê duyệt | E/F/PO · E2+ |
| GAP-E1-004 | 08 | DQ-02.1 direct fixture GAP | Tuyên bố direct coverage DQ-02.1 | Fixture đúng authority nếu PO cho phép | E/PO · E2+ |
| GAP-E1-005 | 05,10,17 | Đã lập index tham chiếu. Expected coverage atomic chưa xác định toàn bộ mẫu | So thuộc tính không có expected | Register chi tiết và quyền bổ sung khi cần | E/F/PO · E2+ |
| GAP-E1-006 | 05,16 | Bảo toàn REV-003E-07–10 | Nâng mức lịch sử hoặc xác nhận remediation | Evidence theo từng REV §27 | PO phân công · quyền riêng |
| GAP-E1-007 | 15 | KNOWN ORACLE EXPOSURE, cần clean executor | Tuyên bố executor độc lập hoặc chạy E2E | Isolation, declaration, receipt, actual lock | PO/custodian · quyền riêng |
| GAP-E1-008 | 09,11,12,13 | Chưa có runtime implementation | Tuyên bố software correctness | Build, runtime logs, tests, outputs | I/RT · P5–7 |
| GAP-E1-009 | 14 | ED-04 đã chọn PF-C, volume và target còn OPEN | Đánh giá đạt SLA hoặc capacity | Workload, target được PO duyệt và kết quả chạy | PO/E · E2+ và runtime |
| GAP-E1-010 | 07,08,09,12,13 | Numeric driver, fractional comparator và failure proof chờ runtime | Tuyên bố driver, TX, restore đã đúng | Runtime evidence theo môi trường thực | I/RT · P5–6 |
| GAP-E1-011 | 02,03,18 | Giữ locator và khác biệt lịch sử, F kiểm cuối | Xóa relation do đọc sai nguồn | Trace cuối ở F | F · quyền riêng |
| GAP-E1-012 | 01,13,14,15,17,18 | ED-01–05 đã được quyết định trong chỉ dẫn hiện hành, gate sau vẫn cần quyền | Tự chọn phương án hoặc bước tiếp theo | Quyết định PO theo từng gate | PO |
| GAP-E1-013 | 03,06,16 | Conditional FM và OQ receiver phải giữ applicability | Áp mọi input làm eligibility hoặc mở rộng authority | Mapping theo phép dùng được kiểm ở bước sau | E/F, PO nếu đổi nghĩa |
| GAP-E1-014 | 05,10,15 | Subreport, presentation và post-lock stimulus chưa thực hiện | Tuyên bố đã kiểm subreport hoặc stimulus | Chứng cứ riêng, điều kiện hậu khóa và quyền PO | Custodian/E/F/PO |

<a id="e28"></a>

## 28. Design Walkthrough Verification

24 walkthrough trên giấy. Mỗi ca dùng invariant Class A, expected Class B khi có và bằng chứng phân tích Class C. Đọc thủ công theo đường tra trước khi xem phản ví dụ. Đối chiếu chỉ trong version và quyền ghi ở §10–11. Phần thiếu luôn là GAP cho kết luận phụ thuộc. Không tạo stimulus, fixture, actual hoặc bằng chứng runtime. Số E-AC là liên kết tới §30.

<a id="ew01"></a>

### EW01 — Giao dịch đúng toàn trình

**Từ một cặp sạch có thể lần về đúng hai dòng như thế nào?**

Điều kiện đọc · S01 và H/G/L/X đúng phiên bản. Đường tra · [§07](#e07) → [§10](#e10) → [§15](#e15) → [§18](#e18) → [§19](#e19) → [§20](#e20).

**Nguồn** · S01/S1, W249,262,273,300–305,315–327, A §18, B W1.

**E-AC** · 04,05,06,07,09,10,11.

- **Precondition** · DS-01, I/2 và P/5 thuộc cùng context, có H/G/L/X và evidence liên quan.
- **Đường đi** · C1 → C4 → C2 → C3 → C5 → C4 → C6.
- **Đối chiếu** · Literal `0012`, CI2/CP5, một cặp, sáu chiều và DT06.
- **Bốn output** · Results có S1, Exception không tự tạo reason cho cặp sạch, Trace truy đúng hai phía, Summary ghi đúng membership.
- **Phản ví dụ** · Chuyển ID sang số hoặc sinh thêm Exception.
- **Quan sát** · Bảng member W249 và assessment W262 cùng context. KPI sử dụng S1 trong tập thích hợp.
- **GAP** · Chưa có runtime lineage/actual.

**Nhận định thiết kế** · Có đường kiểm xuyên suốt và comparator phát hiện mất literal hoặc sai membership.

<a id="ew02"></a>

### EW02 — Leading zero và H

**Điều gì ngăn ghép sai mã hoặc ghép khi thiếu H?**

Điều kiện đọc · Giữ nguyên literal, có riêng trạng thái H. Đường tra · [§10](#e10) → [§12](#e12) → [§15](#e15).

**Nguồn** · S03–04, W183–184,336–337, BU23,26,770.

**E-AC** · 04,05,06,07,08.

| Nhánh     | Đường kiểm                                              | Negative                |
| --------- | ------------------------------------------------------- | ----------------------- |
| SC-01b/v1 | So 0012 với 0012, giữ 12 riêng, kiểm M_NO_I             | Ép kiểu dẫn tới 0012=12 |
| SC-02a/v1 | Hai literal cùng 0012, H bị rút, giữ hai single U/M_KEY | Ghép chỉ dựa equality   |

**Nhận định thiết kế** · Quan sát Class C cho thấy hai điều kiện literal và authority liên kết có thể bị vi phạm độc lập.

**GAP** · Runtime parser và input enforcement.

Phản ví dụ là ép mã thành số. So literal và điều kiện H độc lập phát hiện việc tạo cặp sai.

<a id="ew03"></a>

### EW03 — Repeated occurrence và competition

**Khi nào hai lần thấy cùng ID vẫn cần hai đường truy?**

Điều kiện đọc · Có locator riêng và claim theo từng gốc. Đường tra · [§10](#e10) → [§15](#e15).

**Nguồn** · S09–12, W189–192,342–345, B268–273.

**E-AC** · 05,06,08,09.

| Nhánh  | Expected/invariant                                     | Lỗi cần phát hiện                  |
| ------ | ------------------------------------------------------ | ---------------------------------- |
| SC-03a | Hai occurrence I, một Candidate I, giữ hai locator     | Xóa occurrence hoặc nhân Candidate |
| SC-03b | Literal thay đổi, nhóm 1:2, giữ M_MULTI và DUP_CHANGED | Tự chọn đại diện                   |
| SC-04a | Ghi thừa có proof X độc lập, DT03                      | Chỉ vì competition mà xóa X        |
| SC-04b | Hai sự kiện riêng, chưa phân bổ P                      | Tạo DUP_TRUE không có căn cứ       |

**Phản ví dụ** · Giữ tổng nhưng chuyển một occurrence sang sai gốc. Phải phát hiện khác biệt locator và membership.

**Nhận định thiết kế** · Phương pháp partition phân biệt replay, changed, true duplicate và independent occurrences. Chờ runtime.

<a id="ew04"></a>

### EW04 — Reassessment và historical version

**Bản mới thay đổi những gì và bản cũ đọc lại ra sao?**

Điều kiện đọc · Ghim hai T và predecessor. Đường tra · [§10](#e10) → [§15](#e15) → [§19](#e19).

**Nguồn** · S13–14, W193,346, BU415–429,528–529,775, EU08.

**E-AC** · 05,06,10,12,16.

- v1 tại t0 thiếu L/X. Một I, hai P Candidate, một nhóm U/M_MULTI.
- B v1 = **0/1 = 0,00%**.
- v2 tại t1 có L/X đủ, hai occurrence P thuộc một Candidate.
- Một cặp S, B v2 = 1/1.
- Đọc lại v1 phải giữ ba Candidate và một Unit của thời điểm cũ.

Kiểm ngược qua `s → manifest → claim availability → projection`.

**Phản ví dụ** · Dùng chứng từ t1 để ghi lại kết quả t0.

**Nhận định thiết kế** · Thiết kế có predecessor và immutable generation để nhận diện lỗi. Không thay S13 bằng S14 trong EU08.

<a id="ew05"></a>

### EW05 — Exact VND và applicability

**Khi nào chênh một đồng có ý nghĩa?**

Điều kiện đọc · Đã tách miền so được với miền thiếu basis. Đường tra · [§10](#e10) → [§16](#e16).

**Nguồn** · S15–18, W194–197,347–350, BU837–841.

**E-AC** · 05,07,10.

| Nhánh     | Phép đối chiếu                                     |
| --------- | -------------------------------------------------- |
| SC-06/v1  | Hai chênh +1 và −1 VND, hai X, ΣΔ=0, Σabs=2        |
| SC-07a/v1 | Thiếu M, Δ chưa xác định, đủ/thiếu/ngoài=0/1/0     |
| SC-07b/v1 | Gross/net khác basis, Δ NA, thiếu F/J, r mở        |
| SC-07c/v1 | USD/VND đã xác định khác miền, không cộng currency |

**Phản ví dụ** · Triệt tiêu signed sum để kết luận khớp, coi thiếu basis là outside hoặc diễn giải chênh gross/net thành Fee.

**Nhận định thiết kế** · M2 và comparator theo eligibility bảo toàn dấu, miền và trạng thái thiếu.

<a id="ew06"></a>

### EW06 — Fee, Adjustment và J0

**Bằng chứng nào xác định số khoản được cộng?**

Điều kiện đọc · Tách item, claim và proof J0. Đường tra · [§10](#e10) → [§16](#e16) → [§19](#e19).

**Nguồn** · S19, W198,251–254,266–267,324,351, C1215–1224.

**E-AC** · 05,07,09,10.

- SC-08a có hai claim cho cùng IT-027. Kiểm một economic item và một contribution.
- Đối cầu nối 500000 − 5000 + 0 − 495000 = 0 theo W351.
- W/F1 và F2 giữ hai khoản độc lập, mỗi khoản Fee 1000.
- J0 có proof không tạo financial item giả.
- F02 trong BU758 có dữ kiện riêng, không chuyển khoản +500 vào W.

**Phản ví dụ** · Nhân Fee theo số claim hoặc tạo khoản J giả để ghi zero.

**Nhận định thiết kế** · AP09, U28, 34 và 37 cho phép thiết kế đối identity và usage riêng.

<a id="ew07"></a>

### EW07 — Conflict và independent X

**Vì sao vẫn có X khi chưa tính được residual?**

Điều kiện đọc · Chứng từ Fee tranh chấp, thời gian xét độc lập. Đường tra · [§16](#e16) → [§17](#e17) → [§19](#e19).

**Nguồn** · S20–21, W199–200,352–353, CK679.

**E-AC** · 05,06,07,10.

- SC-08b giữ hai giả thiết r=0 và r=2000. Chưa đủ để chốt một residual.
- SC-08c giữ conflict của hai claim về IT-027. J0 có căn cứ độc lập.
- Δt=+172801 giây vẫn tạo X.
- Outcome basis là Timing.
- E_CONFLICT primary, T_OUT additional.

**Phản ví dụ** · Chọn tùy ý một Fee, tự chọn residual, hủy Timing hoặc lấy primary làm basis.

**Nhận định thiết kế** · Phân tách dependency và precedence xử lý được các sai khác trên giấy.

<a id="ew08"></a>

### EW08 — Timing

**Hai mốc nào được phép so và biên thuộc phía nào?**

Điều kiện đọc · Giữ literal, precision và nghĩa của sự kiện. Đường tra · [§10](#e10) → [§16](#e16).

**Nguồn** · S25–33, W203–211,356–364, C919–931.

**E-AC** · 05,07,08.

| Nhánh  | Kiểm cụ thể                                                |
| ------ | ---------------------------------------------------------- |
| SC-10a | +172800 trong                                              |
| SC-10b | +172801 ngoài                                              |
| SC-10c | −172800 trong                                              |
| SC-10d | −172801 ngoài                                              |
| SC-11a | Thiếu zone, không tính                                     |
| SC-11b | Chỉ có ngày, không tự bổ sung giờ                          |
| SC-11c | Calendar 30/02 sai, giữ raw                                |
| SC-11d | Payment/settlement khác event, không tính                  |
| SC-11e | Qua tháng +2 giây, giữ ngày nguồn I tháng 11 và C tháng 12 |

Đối biên phân số ±172799.999 và ±172800.001 theo Class C.

**Phản ví dụ** · Cắt phần lẻ, so ngày lịch hoặc dùng giờ mặc định.

**Nhận định thiết kế** · Boundary và điều kiện thiếu authority đã có phương pháp kiểm. Driver T1 chưa được chạy.

<a id="ew09"></a>

### EW09 — Status, cutoff và precedence

**Status tại T dẫn đến bước quyết định nào?**

Điều kiện đọc · Ghim cutoff và authority của từng phía. Đường tra · [§10](#e10) → [§17](#e17).

**Nguồn** · S35–40, W213–217,366–370, DT34–58,116–122.

**E-AC** · 05,06,12.

- SC-12b/v1 tại 09:30 dùng P pending và B hiệu lực, X/S_DIFF.
- SC-12b/v2 tại 10:15 dùng bản P kế tiếp settled và proof mới, S.
- Kiểm không dùng B cũ ngoài hiệu lực.
- SC-12c kiểm PS có B.
- SC-12d kiểm FF cuối cùng.
- SC-12e kiểm PP còn theo dõi.
- SC-12f kiểm thiếu policy, DT01 MODEL_GAP.

**Phản ví dụ** · Thay raw v1 bằng v2, đưa claim tới sau T vào lịch sử hoặc tự quyết chính sách cancellation.

**Nhận định thiết kế** · Điều kiện thời hiệu và DT có thể truy riêng. OQ-F-02/03 còn OPEN.

<a id="ew10"></a>

### EW10 — Reason, site và P/A/V

**Điều gì thay đổi khi mất primary hoặc lặp alias?**

Điều kiện đọc · Tách population, site và stage, chỉ đọc mô tả post-lock. Đường tra · [§10](#e10) → [§17](#e17) → [§19](#e19).

**Nguồn** · S41–43, W218–220,371–373,394.

**E-AC** · 05,06,08,10.

| Nhánh  | Quan sát thiết kế                                                      |
| ------ | ---------------------------------------------------------------------- |
| SC-13  | Một Unit, A_VALUE tại hai vị trí, P/A/V=0/1/2                          |
| SC-14a | Alias u/7 lặp không nhân V. q không tự tạo mã                          |
| SC-14b | Kịch bản hậu khóa làm thiếu primary x,u, giữ mã và vị trí để phát hiện |

Đối Confirmed và Review riêng. Kiểm lựa chọn ASCII trong cùng tier cho F_MISSING và T_DATA.

**Phản ví dụ** · Đếm citation thay site, bỏ Unit không có reason hoặc tự thêm reason cho q.

**Nhận định thiết kế** · Method phát hiện được vi phạm grain. Phần stimulus S43 chưa được thực thi.

<a id="ew11"></a>

### EW11 — SC-19a raw hold

**Một vị trí hold tác động phần nào của báo cáo?**

Điều kiện đọc · Giữ inventory và proof phân bổ riêng. Đường tra · [§10](#e10) → [§12](#e12) → [§19](#e19).

**Nguồn** · S57, W233,386,399–407, CK678.

**E-AC** · 05,06,08,10,11.

- Hai raw locator được giữ.
- Hai receipt là hai file.
- P/2 → CP2 → UP.
- I/2 có hold, chưa có Candidate và không tự phát sinh Scope Unit.
- Assignment 1/2 occurrence.
- Ω quan sát chỉ có UP.
- B=0/1 trên phần đã rà.
- Chặn công bố toàn kỳ phụ thuộc I/2.

**Phản ví dụ** · Suy 2/2 receipt thành 2/2 assignment, gộp theo 0012 hoặc công bố toàn kỳ.

**Nhận định thiết kế** · Các selector tại §10.4 phân biệt được population và quyền công bố.

<a id="ew12"></a>

### EW12 — Header-only, empty và missing source

**Nguồn nào thực nhận và được công bố đến đâu?**

Điều kiện đọc · Tách source slot, receipt và số dòng dữ liệu. Đường tra · [§10](#e10) → [§12](#e12) → [§19](#e19).

**Nguồn** · S02,44,45, W182,221–222,335,374–375, VR117, D3555–3572.

**E-AC** · 04,05,08,10,11,16.

| Nhánh     | Đối chiếu                                                                    |
| --------- | ---------------------------------------------------------------------------- |
| SC-01a/v1 | P có header và receipt, chưa có dòng đối ứng. Historical receipt còn PARTIAL |
| SC-15a/v1 | Hai nguồn xác nhận rỗng, Ω=0, B=0/0 không xác định                           |
| SC-15b/v1 | P vắng, 1/2 nguồn, phần nhận được có thể trình theo phạm vi, hoãn B toàn kỳ  |

**Phản ví dụ** · Xem header-only là missing file, biến B=0/0 thành 0%, đưa thiếu nguồn thành kỳ rỗng.

**Nhận định thiết kế** · Có đường phân biệt ba trường hợp. SC-01a/v1 tiếp tục PARTIAL.

<a id="ew13"></a>

### EW13 — Structural input và DQ-02.1

**Khi nào còn nhận diện được ranh giới record?**

Điều kiện đọc · Có locator byte, không suy nội dung vùng opaque. Đường tra · [§10](#e10) → [§12](#e12) → [§13](#e13).

**Nguồn** · S52–56, W228–232,381–385,413–417, DQ87–89.

**E-AC** · 05,08,09.

| Nhánh  | Điều phải phát hiện                       |
| ------ | ----------------------------------------- |
| SC-18a | Thiếu header currency                     |
| SC-18b | amount lặp, currency thiếu                |
| SC-18c | Record 5 ô                                |
| SC-18d | Record 7 ô                                |
| SC-18e | Vùng quote chưa đóng, không suy số record |

Đối byte locator theo §10.4 và kiểm branch giữ raw trước diễn giải.

**Phản ví dụ** · Tự sửa header, bỏ dòng lỗi, đoán record trong vùng opaque.

**Nhận định thiết kế** · Negative method có căn cứ. DQ-02.1 vẫn DIRECT FIXTURE GAP.

<a id="ew14"></a>

### EW14 — Mất/lặp/giao membership

**Phép kiểm nào phát hiện mất và lặp triệt tiêu nhau?**

Điều kiện đọc · Chỉ xét mô tả biến đổi sau lock, chưa có quyền thực hiện. Đường tra · [§10](#e10) → [§11](#e11) → [§12](#e12).

**Nguồn** · S58–59, W234–235,387–388,396–397,418.

**E-AC** · 05,08,09,15.

- SC-19b mô tả mất P/3 và lặp P/2 khi tổng dòng không đổi.
- SC-19c mô tả P/2 thuộc cả G và U, đồng thời thiếu vùng [172,175).

Đối multiset, intersection, union và region.

**Phản ví dụ** · Chỉ đối count hoặc chỉ đối tập đã deduplicate.

**Nhận định thiết kế** · Paper walkthrough nhận diện được lỗi mà kiểm tổng bỏ sót. Hai stimulus tiếp tục chưa được cấp quyền thực hiện.

<a id="ew15"></a>

### EW15 — Đúng tổng, sai member

**Tổng tiền đúng còn có thể che lỗi nào?**

Điều kiện đọc · Có danh mục member và item theo measure. Đường tra · [§10](#e10) → [§14](#e14) → [§19](#e19).

**Nguồn** · S01.K8/K10, W322,324, B AP09/12, C1194–1224.

**E-AC** · 07,09,10.

Đối từ identity đến quyền công bố theo thứ tự dưới đây.

1. Identity của member nguồn.
2. RAW/ORIGINAL alias.
3. Verified eligibility.
4. Financial item identity.
5. Contribution và usage.
6. Giá trị exact.
7. Coverage và permission.

**Phản ví dụ Class C** · Hai nguồn đóng góp bằng tiền nhau bị hoán đổi, hoặc cùng một item được thay bằng hai citation có tổng bằng nhau.

**Nhận định thiết kế** · So tổng đơn thuần sẽ không phát hiện. So `(s,kpi,measure,h,role)` và item identity phát hiện dependency sai.

<a id="ew16"></a>

### EW16 — Overlap, version và rounding

**Khi nào được hợp nhất và phải giữ tỷ lệ nào?**

Điều kiện đọc · Phân biệt proof giao, version và policy trình bày. Đường tra · [§10](#e10) → [§19](#e19) → [§20](#e20).

**Nguồn** · S46–51, W223–227,376–380,395, EU08.

**E-AC** · 05,10,11,16.

| Nhánh     | Kết quả đối chiếu thiết kế                          |
| --------- | --------------------------------------------------- |
| SC-16a    | Có proof giao, hợp {S1,X1,U1}, X1 một lần, B=1/3    |
| SC-16b    | Thiếu proof giao, giữ hai báo cáo                   |
| SC-16c/v1 | Giữ version và hai context khai báo                 |
| SC-16c/v2 | Bản b cập nhật, chưa hòa giải version, không tự hợp |
| SC-17a    | 1/3 ba lần, tổng exact 100%, hiển thị 99,99%        |
| SC-17b    | 1/32=3,125%, chưa quyết midpoint                    |

**Phản ví dụ** · Cộng trùng X1, dùng ID bằng nhau làm bằng chứng cùng version, ép 33,34% hoặc tự chọn midpoint.

**Nhận định thiết kế** · Giữ OQ-F-07/08/09 OPEN. OQ-F-08 chỉ áp dụng khi có tranh chấp bản nguồn hoặc khoản. Historical subreport limitation giữ nguyên.

<a id="ew17"></a>

### EW17 — AP01 và W9

**Locator thuộc projection nào khi đọc lịch sử?**

Điều kiện đọc · Một receipt có hai phiên bản parser hoặc contract. Đường tra · [§12](#e12) → [§14](#e14) → [§23](#e23).

**Nguồn** · B1018,1578–1591, §14.3.

**E-AC** · 08,09,12.

- Một receipt có thể có hai projection khác revision.
- Trước khi đọc snapshot lịch sử, resolve `20→19→18→14→44(m,r,j)`.
- Truy `07→43(r,j)→08(j,locator)`.
- Kiểm ledger membership 45 khi áp dụng.
- Giữ hai lần giao thật có proof riêng, kể cả cùng digest.

**Phản ví dụ** · Tra trực tiếp bằng receipt và locator khi chưa xác định j.

**Nhận định thiết kế** · Canonical path nhận diện đúng projection. Historical read chưa được chứng minh tại runtime.

<a id="ew18"></a>

### EW18 — AP08 và evidence integrity

**Cần trường nào để truy đúng một usage?**

Điều kiện đọc · Cố định s và catalog selector. Đường tra · [§10](#e10) → [§14](#e14) → [§27](#e27).

**Nguồn** · B1009,1025,1526–1533, C1601, VR115–116.

**E-AC** · 08,09,15,16.

| Case | Phép kiểm                                    |
| ---- | -------------------------------------------- |
| S1   | Cùng claim có nhiều target và usage          |
| S2   | Phân biệt input_attr                         |
| S3   | Phân biệt target_attr                        |
| S4   | Outcome và basis tách selector               |
| S5   | Value, coverage và publication tách selector |
| S6   | Cùng claim, khác snapshot                    |
| S7   | I06 đi xuôi                                  |
| S8   | I13 đi ngược về đúng item và artifact        |

Áp dụng phản ví dụ `g` bị thay bằng `l` và issuer bị thiếu.

**Phản ví dụ** · Chỉ so EV ID, bỏ purpose, issuer, word hoặc field selector.

**Nhận định thiết kế** · Thiết kế có khả năng phân biệt các lỗi. 171/88 historical records chưa được remediation hoặc xác minh lại.

<a id="ew19"></a>

### EW19 — Double-submit, conflict và safe retry

**Khi nào retry an toàn?**

Điều kiện đọc · Ghim intent, binding, writer và trạng thái bền. Đường tra · [§23](#e23) → [§26](#e26).

**Nguồn** · B W9, C1529–1593, §23.1.

**E-AC** · 09,12,13.

| Nhánh         | Đường kiểm                                         |
| ------------- | -------------------------------------------------- |
| ID-1          | Binding và intent giống, resolve request hiện có   |
| ID-1 conflict | Giữ original và presented binding, không overwrite |
| ID-2          | Refresh lookup read-only                           |
| ID-3          | Lost response, đọc durable receipt/s               |
| ID-4          | Retry khi writer cũ bị loại trừ, attempt mới       |
| ID-5          | Digest giống, delivery khác có proof               |
| ID-6          | Reassessment và predecessor                        |
| ID-7          | Failed publication, chặn draft exposure            |

Đối IR06–13 và RC01–08,11–13.

**Phản ví dụ** · Tạo giao mới khi retry hoặc ghi tiếp khi commit chưa rõ.

**Nhận định thiết kế** · Các case có disposition và bằng chứng cần thu. Chờ concurrency và failure execution.

<a id="ew20"></a>

### EW20 — Atomic seal và mixed snapshot

**Reader được thấy generation nào khi có gián đoạn?**

Điều kiện đọc · Giữ bản trước và điểm seal có thể kiểm. Đường tra · [§18](#e18) → [§23](#e23).

**Nguồn** · B901–904, C1491–1505, RC09–19.

**E-AC** · 09,10,12,13.

- RC09–10 kiểm dở giữa assessment và contribution.
- RC11–13 phân biệt trước commit, sau commit và mất response.
- RC14 kiểm generation thiếu thành phần.
- RC15–17 kiểm predecessor, cycle và context conflict.
- RC18–19 kiểm mixed read/export.

Kiểm TX3 và TX4 chốt cùng s.

**Phản ví dụ** · Results của generation mới xuất hiện cùng Summary cũ.

**Nhận định thiết kế** · Atomic publication invariant đã có đường đối chứng ở cấp thiết kế. Chưa chạy crash test.

<a id="ew21"></a>

### EW21 — Backup, restore và business consistency

**Mở được file có đủ chứng minh phục hồi không?**

Điều kiện đọc · Xác định recovery point và dependency closure. Đường tra · [§23](#e23) → [§24](#e24) → [§25](#e25).

**Nguồn** · A§14, B§21,L2002,2054, C§23, §24.

**E-AC** · 09,12,13,16.

| Mốc                  | Evidence cần có                                         |
| -------------------- | ------------------------------------------------------- |
| Backup completion    | Manifest và inventory đầy đủ                            |
| Physical integrity   | Digest, length, artifact identity                       |
| Restore              | Recovery point và read-back tại vùng được phép          |
| Business consistency | Snapshot, membership, claim, locator, KPI và permission |

**Phản ví dụ** · Backup có file nhưng thiếu artifact, restore mở được DB nhưng sai projection hoặc mất predecessor.

**Nhận định thiết kế** · Bốn mức bằng chứng độc lập. RTO/RPO OPEN, chưa backup hoặc restore.

<a id="ew22"></a>

### EW22 — Context, tab và export

**Thay tab hoặc version có làm thay đổi quyền không?**

Điều kiện đọc · Ghim K/s, view, role và selection. Đường tra · [§20](#e20) → [§21](#e21) → [§23](#e23).

**Nguồn** · D N27–30 L6834–6950, D4479–4545,4551–4709.

**E-AC** · 10,11,12,13.

| Nhánh | Invariant                                      |
| ----- | ---------------------------------------------- |
| N27   | Withheld không mất khi đổi tab                 |
| N28   | Mất màu vẫn còn label có nghĩa                 |
| N29   | Bản mới thiếu Unit cũ, không tự thay đối tượng |
| N30   | Có receipt chưa có assessment                  |
| ST22  | Resolve lại stale context                      |
| EX-B  | Export selection phù hợp permission hiện hành  |

**Phản ví dụ** · Dùng tab thay đổi hoặc retry để bỏ publication restriction.

**Nhận định thiết kế** · Cần kiểm interaction và output riêng khi có runtime. Không render UI.

Đối bổ sung ST08–11 theo [ma trận guard](#guards). Chỉ cho Preview có điều kiện. Không mở N. ST08–09 không xuất và ST10–11 cần predicate cùng xác nhận riêng. Khi ST22 xuất hiện phải resolve lại K/s trước khi tiếp tục.

<a id="ew23"></a>

### EW23 — NO_DIRECT và expected giới hạn

**Có thể suy fixture từ một ví dụ tương tự không?**

Điều kiện đọc · Phân biệt profile parent và phạm vi selector. Đường tra · [§09](#e09) → [§10](#e10) → [§27](#e27).

**Nguồn** · BU11,920, R408,574,671, W380,395.

**E-AC** · 04,05,15,16.

- UAT-A01 có approved rule nhưng chưa có direct fixture.
- W/S1 có thể cung cấp ví dụ cơ chế tương đồng, không được ghi là direct reference của A01.
- E37 có direct relation đến SC-17b.
- SC-17b chỉ cho phép kiểm presentation với 1/32 và exact percentage.
- Không có căn cứ tạo transaction input hoặc chọn quy tắc midpoint cho S51.

**Phản ví dụ** · Gán fixture coverage cho A01 từ similarity hoặc lấy một direct reference làm bằng chứng toàn bộ E37.

**Nhận định thiết kế** · Tám trục coverage phân biệt được direct fixture, input, expected, decision và eligibility.

<a id="ew24"></a>

### EW24 — NFR target và isolation

**Điều gì còn thiếu để đo và kết luận độc lập?**

Điều kiện đọc · Đối quyền, workload và disclosure trước khi đọc số liệu. Đường tra · [§11](#e11) → [§21](#e21) → [§22](#e22) → [§27](#e27).

**Nguồn** · A514–553, VR32–34,115–118, §§21–26.

**E-AC** · 13,14,15,16.

- Kiểm NFR-U02 có phương pháp nhưng chưa có runtime observation.
- Kiểm F01–05 có measurement method, chưa có threshold.
- WL-01 có 18 raw occurrence tham chiếu, không đủ khả năng suy production capacity.
- Kiểm exposure của executor hiện tại.
- Kiểm OC12 trước OC13 và OC14.

**Phản ví dụ** · Tuyên bố performance PASS từ workload W, tuyên bố independent execution khi đã đọc expected, hoặc so trước khi có actual lock.

**Nhận định thiết kế** · Thiết kế nhận diện đúng các điều kiện chưa đủ. Không xác nhận readiness của môi trường independent execution.

### 28.1. Đường kiểm EU08

Các biểu thức dưới đây là cách chọn nhánh, không bổ sung khóa OUT. Dùng §10.4 cho từng token. Đối W L346,374–380, giữ riêng phần historical subreport còn thiếu.

<a id="eu08-trace"></a>

| Nhánh | Evidence kiểm lại | Disposition |
| --- | --- | --- |
| EW04 / SC-05 v1 | S13.B.n, B.d, B.r và S14.old.B.\* | 0/1, giữ v1 |
| EW04 / SC-05 v2 | S14.B.\* | 1/1 |
| EW12 / SC-15a | S44.B.\* | 0/0, chưa xác định |
| EW12 / SC-15b | S45.receipts.\*, partialOnly, full | 1/2 nguồn, hoãn toàn kỳ |
| EW16 / SC-16a | S46.X1.multiplicity, cross, B | B=1/3 |
| EW16 / SC-16b | S47.cross, mergedB | Thiếu proof, giữ riêng |
| EW16 / SC-16c | S48–49 version và SUB | Giữ riêng theo phiên bản |
| EW16 / SC-17a | S50 exact và display | Exact 100%, hiển thị 99,99% |
| EW16 / SC-17b | S51.n,d,exact,midpoint | 1/32, 3,125%, midpoint OPEN |

<a id="e29"></a>

## 29. AI Verification and Reviewer Evidence Index

V-E là danh mục tái kiểm trên byte cuối. Báo cáo đi kèm ghi phương pháp, kỳ vọng, quan sát, sai khác, giới hạn và kết quả của từng mục theo digest ngoài tệp. Trích lại từng bảng, giữ thứ tự và multiplicity trước khi so hai chiều. Đối semantic, điều kiện và phạm vi ngay cả khi hai tổng bằng nhau.

<a id="ve"></a>

| ID | Nội dung | Nguồn/phương pháp | Điều kiện đạt thiết kế | Điểm tra E.4 |
| --- | --- | --- | --- | --- |
| V-E01 | Authorization | AGENTS, PO, GOV | Đúng gate và file scope | [§01](#e01) → [§02](#e02) → [§03](#e03) |
| V-E02 | Baseline/version | Git, SHA-256, CK | Đúng governance và digest | [§03](#e03) → [§04](#e04) |
| V-E03 | Document structure | Approved E PLAN | Đủ mục, bảng, link và locator | [§01](#e01) → [§29](#e29) → [§31](#e31) |
| V-E04 | Approved decisions | DEC, A–D | Không đổi rule hoặc architecture | [§02](#e02) → [§03](#e03) → [§07](#e07) |
| V-E05 | Requirements | RTM, BD, C | 20/59/26/18/79 đúng kiểu | [§08](#e08) |
| V-E06 | Field dependencies | DD, FM, B/C | 86/86/410 đầy đủ, semantic đúng | [§08](#e08) → [§14](#e14) → [§18](#e18) |
| V-E07 | Historical UAT | BU, RTM | 206 unique, 52/154 đúng family | [§09](#e09) → [§10](#e10) |
| V-E08 | Snapshot scope | PACK, RTM, C | 59 unique và đúng bốn v2 | [§10](#e10) |
| V-E09 | Assertion authority | PACK §6 | Mỗi assertion có locator hoặc GAP | [§10](#e10) → [§11](#e11) |
| V-E10 | Matching/Unit | BR-A, B/C | Identity, multiplicity, R05/R06 đúng | [§14](#e14) → [§15](#e15) |
| V-E11 | Money | DEC-003/004, M2 | Exact amount, Fee/J, residual đúng | [§16](#e16) → [§19](#e19) |
| V-E12 | Timing | DEC-005, T1 | Semantics và biên exact | [§16](#e16) |
| V-E13 | Status/DT | DT, C §§16–18 | 16/5/25/6/7/5/21/8 đúng | [§17](#e17) |
| V-E14 | DQ | DQ, C §9 | 11/16/32, 47 historical và GAP | [§12](#e12) → [§13](#e13) |
| V-E15 | Model/architecture | A/B/C | C/J, model keys, FK và constraints | [§07](#e07) → [§14](#e14) |
| V-E16 | Lineage | B AP01–16, C §24 | Hai chiều, j, selector, purpose | [§14](#e14) → [§18](#e18) |
| V-E17 | KPI | KPI Dictionary, C/D | 13 nhóm, K08/K10, membership | [§10](#e10) → [§19](#e19) |
| V-E18 | UI/UX | D §§7–30 | Routes, mapping, guards, EX-B | [§20](#e20) → [§21](#e21) |
| V-E19 | TX và recovery | B W9, C §§21–23 | RL, TX, ID, IR, RC và backup | [§23](#e23) → [§24](#e24) |
| V-E20 | NFR/performance | A §14, B VER1, D §25 | 9 domain và authority đúng | [§21](#e21) → [§22](#e22) → [§25](#e25) |
| V-E21 | Custody | A §15.1, HU, VR | Exposure, lock, release đúng thứ tự | [§11](#e11) |
| V-E22 | Historical preservation | CHG-030, VR/HU, C/D | Finding, OQ, G/H và CF không bị nâng | [§26](#e26) → [§27](#e27) |
| V-E23 | Walkthrough/UAT/AC | EW, EU, E-AC | Đủ population, đúng nguồn, PO cells trống | [§28](#e28) → [§30](#e30) → [§31](#e31) |
| V-E24 | Final integrity/handoff | Git, digest, receiver | Đúng một deliverable và không thay file ngoài quyền | [§04](#e04) → [§32](#e32) |

### 29.1. Đường kiểm cho Independent Reviewer

Reviewer đối trực tiếp nguồn thẩm quyền với bản E.4 đã ghim. Dùng ba parent D46/E18/F04 tại §09.6–8, S34/S37 tại §10.2 và ST08–11 tại §20.2 làm điểm kiểm đính chính. Giữ riêng quyết định Reviewer với nhận định AI. Không có kết quả Reviewer mới trong bảng này.

<a id="review"></a>

| ID | Scope và source | Independent method | Expected evidence / PASS | REVISE khi | Điểm tra E.4 |
| --- | --- | --- | --- | --- | --- |
| REV-004E-01 | Authorization, AGENTS, CK | Đối quyền và phạm vi file | Đúng gate, không vượt quyền | Có hoạt động ngoài scope | [§01](#e01) → [§02](#e02) → [§03](#e03) |
| REV-004E-02 | Baseline, A–D | So digest và governance register | Đúng bản đã nghiệm thu | Nhầm version hoặc status | [§03](#e03) → [§04](#e04) |
| REV-004E-03 | Verification scope | Kiểm 15 cấp và execution boundaries | Mỗi cấp có mục tiêu, method, evidence | Thiếu cấp hoặc nhầm design/runtime | [§05](#e05) → [§06](#e06) → [§07](#e07) |
| REV-004E-04 | REQ/BR/BDR, RTM L13–92 | Tái lập hai chiều và loại T/G | Đúng 20/59/26/18/79 | Thiếu, thừa hoặc sai type | [§08](#e08) |
| REV-004E-05 | DD/FM, B §22, C §25 | So dependency theo ID và multiplicity | 86 FLD/FM, 410 edge đúng | Đúng tổng sai cạnh | [§08](#e08) → [§14](#e14) → [§18](#e18) |
| REV-004E-06 | BU, RTM L408–613 | Tái đếm sáu family | 206 unique, 52/154 chính xác | Suy fixture từ tương đồng | [§09](#e09) |
| REV-004E-07 | PACK, RTM L621–679 | Tái lập snapshot identity | 59 đúng version, đủ bốn v2 | Gộp version hoặc thiếu snapshot | [§10](#e10) |
| REV-004E-08 | Expected register | Chọn W, variant, GAP, unknown | Đúng assertion authority và limitation | Bịa expected hoặc áp W toàn bộ | [§10](#e10) → [§11](#e11) |
| REV-004E-09 | DEC-002/006, B L268–273 | Thử repeated, competition, hold | Đúng partition và cardinality | Gộp sai hoặc ép draft | [§14](#e14) → [§15](#e15) |
| REV-004E-10 | Monetary, C L791,827–859 | Tái tính Δ, r và item contribution | Đúng M2, J0 và identity | Sai dấu, khoản hoặc tolerance | [§16](#e16) |
| REV-004E-11 | Timing, C L901–944 | Đối độc lập hai biên và thiếu zone | Đúng T1 và ±172800 | Sai biên hoặc suy timezone | [§16](#e16) |
| REV-004E-12 | DT L5–142 | Lần precedence, scope, X và fallback | Đúng outcome/basis, Reason và site | Sai lý do, priority hoặc precedence | [§17](#e17) |
| REV-004E-13 | DQ, RTM L239–277 | Đối 16 subcheck và 47 case | 32 nhánh có method, GAP đúng | Đánh đồng DQ FAIL với verification FAIL | [§12](#e12) → [§13](#e13) |
| REV-004E-14 | A §§7–11, B §§11–21 | Đối C/J, model và constraint | Đủ inventory, đúng owner và grain | Thiếu FK, sai snapshot | [§07](#e07) → [§14](#e14) |
| REV-004E-15 | B L1018,1025,1526–1533 | Đổi j, input_attr, target_attr và purpose | Phát hiện từng sai lệch | Truy bằng ID không đủ | [§14](#e14) → [§18](#e18) |
| REV-004E-16 | KPI L25–413 | Tái lập member, tử/mẫu, signed/absolute | 13 nhóm đúng semantics | Chỉ so aggregate | [§10](#e10) → [§19](#e19) |
| REV-004E-17 | C L1198–1224, D §18 | Kiểm RAW/ORIGINAL, claim, J0 | Đủ K08 và K10, coverage đúng | Đếm trùng hoặc tạo khoản giả | [§19](#e19) → [§20](#e20) |
| REV-004E-18 | D §§7–25 | Đối 8 route, field mapping và 299 guard | Đúng context và permission | Thiếu nhánh, filter đổi population | [§20](#e20) → [§21](#e21) |
| REV-004E-19 | B W9, C §§21–23 | Thử lý luận lost response, crash, stale writer | TX3/4 nguyên tử, recovery an toàn | Retry mù, mixed read | [§23](#e23) |
| REV-004E-20 | A §14, D §25 | Đối NFR owner, metric, method và target status | Coverage đầy đủ, không tự cam kết | Threshold chưa duyệt bị dùng như requirement | [§21](#e21) → [§25](#e25) |
| REV-004E-21 | Performance, backup, restore | Kiểm workload, version, proof và preservation | Có cách đo và kiểm phục hồi | Dùng W làm chứng minh tải | [§22](#e22) → [§24](#e24) |
| REV-004E-22 | Custody, A L539–553 | Đối exposure, clean input, actual lock | Có separation và sequence đúng | Mở oracle trước lock | [§11](#e11) |
| REV-004E-23 | CHG-030, HU, VR, C/D | Tái kiểm bốn finding, 13 OQ, carry-forward | Trạng thái và limitation đúng | Tự nâng lịch sử hoặc mất receiver | [§26](#e26) → [§27](#e27) |
| REV-004E-24 | EW, EU, AC, Git và handoff | Kiểm scope, locator, blank cells và integrity | Tái kiểm được tài liệu, đầy đủ register | Thiếu evidence, tự nghiệm thu hoặc thay file ngoài quyền | [§28](#e28) → [§29](#e29) → [§30](#e30) → [§31](#e31) → [§32](#e32) |

<a id="e30"></a>

## 30. Task AC and Phase Contribution

Human PO là acceptance owner của cả 18 tiêu chí tài liệu. Các điều kiện dưới đây giữ theo Final PLAN §26. Bằng chứng thiết kế có thể được đánh giá trong giới hạn đã nêu, không xác nhận phần mềm đã chạy. Mọi dòng còn chờ Independent Final Deliverable Review, quyền HUMAN UAT và kết luận riêng của PO.

<a id="ac"></a>

| ID | Objective và source | Verification method và evidence | Measurable PASS | FAIL | Điểm tra | Giới hạn còn lại |
| --- | --- | --- | --- | --- | --- | --- |
| E-AC-01 | Scope và verification levels. CK, A, chỉ dẫn E | Đối scope, owner, level, gate, exclusions | Đủ 15 cấp, 2 nguồn, 2 vai trò, 4 output và các ranh giới | Bỏ cấp trọng yếu hoặc mở rộng phạm vi | [§02](#e02) → [§06](#e06) → [§07](#e07) → [§18](#e18) → [§20](#e20) | Chỉ Demo MVP |
| E-AC-02 | Baseline và authority. GOV, A–D | Đối digest, version, locator, precedence | Đúng CHG-036, 4/4 deliverables, DEC-001–010 và source inventory | Sai phiên bản hoặc dùng nguồn lịch sử thay quyết định mới | [§03](#e03) → [§04](#e04) | Ref local, không xác minh máy chủ |
| E-AC-03 | Requirements traceability. BR, BD, RTM, FM | Đối tập, tuple, direction, reverse edges | 20 REQ, 59 link, 26 BR, 18 BDR, 79 typed, 86 FLD/FM, 410 edges | Thiếu/thừa/sai loại hoặc sai grain | [§08](#e08) → [§14](#e14) → [§18](#e18) | F đối chéo semantic và applicability |
| E-AC-04 | Historical UAT. BU, RTM, C §27.4 | Ma trận từng ID và kiểm hai chiều | 206 ID duy nhất, đúng 52/154 và sáu family, có test dự kiến và GAP | Bỏ ID, suy direct fixture, nâng thành execution PASS | [§09](#e09) | 154 NO_DIRECT |
| E-AC-05 | Expected scope. PACK, RTM, A §15.1, C §27 | Snapshot inventory và assertion register | Đủ 59 version, đúng bốn v2, mỗi assertion có authority, applicability hoặc GAP | Áp W tùy ý, thiếu version, tạo expected mới | [§10](#e10) → [§11](#e11) | EC-G01–12 và mẫu toàn cục chưa biết |
| E-AC-06 | Business correctness. DEC, DT, C §§10–18 | Decision coverage, counterexample, walkthrough | Đủ sáu chiều, 16 MAP-D, 5 status, 25 tổ hợp, 6 DT/7 bước, 5 outcome, 21 Reason, 8 tier | Sai precedence, mất basis hoặc ép kết luận | [§15](#e15) → [§17](#e17) | OQ và proof từng chiều |
| E-AC-07 | Financial integrity. DEC-003–005, B §12, C §§13–15 | Đối arithmetic, representation, boundary | Có 0, ±1 VND, M2/T1, J0, residual, ±172800/172801 và fractional checks | Sai dấu, floating point monetary, thay ngưỡng hoặc tự gán dữ kiện | [§16](#e16) | Driver, precision và proof vận hành |
| E-AC-08 | DQ và raw. DQ, SS, C §§6–9 | DQ register, contract negatives và lineage | 11/11 nhóm, 16/16 subcheck, tối thiểu 32 nhánh, 47 ca lịch sử đúng nghĩa, DQ-02.1 GAP | Mất nhánh, tạo raw giả hoặc nâng fixture coverage | [§12](#e12) → [§13](#e13) | DQ-02.1 thiếu fixture |
| E-AC-09 | Model và architecture. A/B/C | Crosswalk component, interface, model, AP | Đủ 6 C, 16 J, 14 nhóm, 45 bảng, 355 cột, 45 PK, 110 FK, 20 U, 41 CK, 14 index, AP01–16 | Sai owner, thiếu constraint hoặc sai projection/selector | [§07](#e07) → [§14](#e14) | VER1 và enforcement thực |
| E-AC-10 | KPI và reporting. KP, C/D | Đối population, numerator, denominator, contribution và permission | Đủ 13 KPI, K08-01–12, K10-01–10, P/A/V và coverage theo grain | Đúng tổng nhưng thiếu member proof, sai quyền công bố | [§10](#e10) → [§19](#e19) | Chưa đối actual, policy midpoint OPEN |
| E-AC-11 | UI/UX. D §§7–30 | Route, mapping, state, action, EX-B và negative coverage | 8 route, 7 page, 14 view, 14+8 WF, 78/66 field, 39/33 secondary, 299 guard | Thiếu route, guard, stale context hoặc export restriction | [§20](#e20) → [§21](#e21) | Chưa render, chưa đo accessibility |
| E-AC-12 | Transaction/recovery. B §21, C §§21–23 | State transition và failure matrix | RL01–10, TX1–4, 14 TX1 predicates, ID-1–7, IR01–14, RC01–21, backup/restore | Cho phép unsafe retry, partial seal hoặc mixed read | [§23](#e23) → [§24](#e24) | Chưa thử crash, contention hoặc restore |
| E-AC-13 | NFR. A §14, B VER1, D §25 | NFR Register, measurement schema | Đủ 9 domain, từng NFR có metric, method, authority, evidence và target status | Thiếu domain hoặc tự nâng target chưa duyệt | [§21](#e21) → [§25](#e25) | Còn chờ môi trường thực |
| E-AC-14 | Performance/capacity. A §14, B/C storage | Đối workload, environment và measurement plan | Đủ ingest, reconciliation, query, report, export, memory, DB size và growth | Dùng 18 raw chứng minh performance hoặc tự cam kết SLA | [§22](#e22) | Chưa có target và benchmark |
| E-AC-15 | Isolation/custody. A §15.1, HU, VR | Đối sequence, authority, transfer, lock và comparison | Có clean input, exposure, receipt, actual lock trước oracle release, mismatch và retention | Cho phép executor đã exposure mặc nhiên độc lập | [§11](#e11) | Chưa có clean execution |
| E-AC-16 | Historical preservation và regression. CHG-030, C/D | Finding/OQ register, graph và evidence invalidation | 4 finding, 13 OQ, G01–27, H01–18, D3-H01–18 có disposition và giữ đúng trạng thái | Tự đóng finding/OQ, nâng lịch sử hoặc thiếu dependency | [§26](#e26) → [§27](#e27) | Finding và OQ vẫn OPEN |
| E-AC-17 | Walkthrough và HUMAN UAT readiness | EW register, EU forms, AI và Reviewer evidence index | 24 walkthrough có expected source/GAP, 12 phiếu đủ trường và để trống kết quả PO | Thiếu negative, authority hoặc tự điền HUMAN UAT | [§28](#e28) → [§29](#e29) → [§31](#e31) | Chưa có kết quả của PO |
| E-AC-18 | Handoff và repository integrity. CK, A–D | File inventory, SHA-256, Git diff, receiver register | Đúng một deliverable được phép, không đổi file khác, handoff và limitation có locator | Thay governance, tạo artifact ngoài quyền hoặc thiếu digest | [§01](#e01) → [§04](#e04) → [§32](#e32) | Digest và diff theo báo cáo ngoài tệp, chưa closure |

<a id="tl2356"></a>

| AC | Dependency chính | Responsible role dự kiến | Limitation |
| --- | --- | --- | --- |
| 01–02 | PLAN, governance, A–D | Codex + PO authority | Baseline theo thời điểm |
| 03 | BR, BDR, RTM, FM | Technical Analyst, BA | Conditional edge |
| 04 | BU và RTM | Technical Analyst, BA | 154 thiếu direct fixture |
| 05 | PACK, receipt history | Technical Analyst, custodian theo quyền | Oracle scope không đồng đều |
| 06–07 | Business decisions | Technical Analyst, BA | OQ và evidence thiếu |
| 08 | DQ và frozen inputs | Technical Analyst | DQ-02.1, runtime deferred |
| 09 | A/B/C | Technical Analyst | Chưa thực thi database |
| 10–11 | C/D | Technical Analyst, BA | Chưa có phần mềm và usability measurement |
| 12 | B/C | Technical Analyst | Chưa fault injection |
| 13–14 | NFR authority và workload | Technical Analyst, PO duyệt target | Chưa đo thực |
| 15 | Custody và executor | PO/custodian, Codex thiết kế | Chưa có independent run |
| 16 | VR/HU và A–D | Technical Analyst, PO giữ authority | Finding/OQ OPEN |
| 17 | E.3 evidence | Codex chuẩn bị, PO đánh giá | HUMAN UAT chưa thực hiện |
| 18 | E.4 authorization | Codex, Reviewer, PO | Không bao gồm task closure |

### 30.1. Đóng góp Phase 4

Giữ nguyên lời văn Final PLAN §31.1. Cả bảy tiêu chí PENDING. E chịu trách nhiệm thiết kế trực tiếp ở 05–06. Kết luận E không quyết định F hoặc đóng phase.

<a id="p4"></a>

| ID | Nguyên văn | Trạng thái |
| --- | --- | --- |
| P4-AC-01 | 2/2 nguồn, 2/2 vai trò, 4/4 đầu ra có đường qua thành phần phụ trách. Mỗi lựa chọn được dùng có căn cứ, phạm vi và quyết định PO, gồm DEC-008/009. Kiểm sơ đồ A và hồ sơ hai quyết định | PENDING |
| P4-AC-02 | 14/14 nhóm logic, 86/86 field, 86/86 mapping, 410/410 cạnh input–mapping và 66/66 field đầu ra có đường truy, grain và cách bảo toàn. Kiểm B/F cả hai chiều | PENDING |
| P4-AC-03 | 26/26 BR có bước xử lý hoặc nhánh giữ mở. Đủ 16 MAP-D, 5 status, 5 outcome, 21 reason, 6 DT/7 bước. Truy outcome/basis về sáu chiều đánh giá | PENDING |
| P4-AC-04 | Hai vai trò walkthrough đủ bốn đầu ra. 13/13 nhóm KPI truy được population, contribution, coverage, version và điều kiện công bố. Bằng chứng ở wireframe và phiếu UAT | PENDING |
| P4-AC-05 | 11/11 DQ, 16/16 subcheck có tình huống đạt/lỗi. Có cách kiểm VND, ID, thời gian, raw, retry, audit và rerun. Mỗi phép kiểm xác định phase, dữ liệu, expected có căn cứ và bằng chứng cần thu; phần thiếu được ghi GAP | PENDING |
| P4-AC-06 | 20/20 REQ, 18/18 BDR, 79/79 quan hệ đúng loại, 206/206 UAT ID có đường truy và mức bằng chứng. E/F kiểm phân bố 52/154 và phạm vi oracle cho 59 snapshot. 4/4 finding và 13/13 OQ có owner hoặc thẩm quyền phân công, điểm chặn và trạng thái | PENDING |
| P4-AC-07 | Reviewer tái kiểm được đúng phiên bản. PO ghi kết quả từng AC sau walkthrough hai vai trò. Có quyết định nghiệm thu/đóng F và quyết định đóng phase riêng, cùng phạm vi bàn giao. **Sau khi F đóng, phần quyết định phase closure vẫn `PENDING`.** Trạng thái cuối chỉ ghi theo quyết định PO khi đủ bằng chứng | PENDING |

<a id="contribution"></a>

| Phase AC | Đóng góp TASK-004E | Evidence dự kiến | Dependency A/B/C/D | Dependency F và phần còn thiếu | Owner |
| --- | --- | --- | --- | --- | --- |
| 01 | Kiểm architecture, scope, role/output và interface | VL01,06,07, E-AC-01/09 | A context, B/C contracts, D routes | F đối chéo quyết định và handoff | PO |
| 02 | Kiểm model, field lineage và dependency | E-AC-03/09, AP register | B model, C pipeline, D mappings | F kiểm hai chiều toàn thiết kế | PO |
| 03 | Kiểm BR, status, outcome, basis và Reason | E-AC-06/07, EW02–10 | C assessment, B storage, D presentation | F tích hợp bằng chứng BR | PO |
| 04 | Kiểm khả năng xác minh journeys và KPI | E-AC-10/11, EU01–11 | D routes, C KPI, B member | F tổ chức validation và HUMAN UAT cấp phase | PO |
| 05 | **Trách nhiệm thiết kế trực tiếp** | DQ Register, financial, recovery, evidence schema | A NFR, B integrity, C/D controls | F kiểm completeness và phần GAP | PO |
| 06 | **Trách nhiệm thiết kế trực tiếp** | 206 matrix, 59 register, finding/OQ và RTM | A custody, B/C/D trace | F kiểm độc lập population và mức bằng chứng | PO |
| 07 | Cung cấp version, digest, review, handoff và limitations | E.4 evidence package, E-AC-18 | A–D acceptance | Cần F closure, Phase Final Review và PO phase closure riêng | PO |

<a id="tl2632"></a>

| Trạng thái | Ý nghĩa |
| --- | --- |
| E hoàn thành nghĩa vụ thiết kế | Deliverable E đáp ứng Task AC được PO chấp nhận |
| Phase AC có bằng chứng để review | Bằng chứng từ các task đã đủ để xem xét theo phạm vi |
| Phase AC ACCEPTED | Human PO đã quyết định nghiệm thu |

<a id="e31"></a>

## 31. HUMAN UAT Preparation

Phiếu đánh giá tài liệu, chỉ dùng sau khi PO cấp quyền HUMAN UAT. PO/BA đọc theo góc nhìn nhân viên đối soát (NV) hoặc chuyên viên rà soát ngoại lệ (CV). Giữ riêng 206 UAT lịch sử và các bộ UAT của C/D. Tiền điều kiện chung là đúng bản đã review, có digest báo ngoài tệp và đúng nguồn §04. Ba ô cuối của từng phiếu dành riêng cho PO.

<a id="eu01"></a>

### EU01 · Có thể kiểm một giao dịch đúng từ đầu đến cuối?

<a id="form-eu01"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV |
| Nguồn và scenario | SC-00/S1, EW01, A §18 |
| Locator | [§07](#e07) → [§10](#e10) → [§15](#e15) → [§18](#e18) → [§20](#e20) |
| Tiền điều kiện | Có S01/S1, I2 và P5 |
| Bước đọc | 1. Từ W249 đối 0012 và membership. 2. Theo sáu chiều tới outcome, bốn đầu ra rồi truy ngược. |
| Hiểu đúng | Kết quả sạch vẫn cần đường về từng input và rule |
| Điều kiện PASS | PASS khi truy đúng input và rule. |
| Điều kiện FAIL | FAIL nếu chỉ có kết quả cuối. |
| Giới hạn | Chưa chạy app. Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu02"></a>

### EU02 · Phân biệt nhập lại và cạnh tranh thế nào?

<a id="form-eu02"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/CV |
| Nguồn và scenario | SC-03/04/05, EW03–04 |
| Locator | [§10](#e10) → [§15](#e15) → [§23](#e23) |
| Tiền điều kiện | Có bằng chứng gốc và hai mốc T |
| Bước đọc | 1. Đếm riêng mỗi occurrence và Candidate trước chốt. 2. So group v1 với pair v2 rồi đọc lại v1. |
| Hiểu đúng | Nhập lại nguyên vẹn, thay đổi và cạnh tranh có proof khác nhau |
| Điều kiện PASS | PASS khi giữ chứng cứ và lịch sử. |
| Điều kiện FAIL | FAIL nếu tự gộp hoặc chọn ứng viên |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu03"></a>

### EU03 · Tiền khớp và khoản phí được kiểm ra sao?

<a id="form-eu03"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV |
| Nguồn và scenario | SC-06/08a, EW05–06 |
| Locator | [§10](#e10) → [§16](#e16) → [§19](#e19) |
| Tiền điều kiện | Có amount, currency, basis và claim |
| Bước đọc | 1. Tách so trực tiếp với cầu nối gross/net. 2. Theo từng item, J0 và dấu residual về claim. |
| Hiểu đúng | Nhiều chứng từ cùng khoản không tăng contribution |
| Điều kiện PASS | PASS khi đúng dấu, identity và proof. |
| Điều kiện FAIL | FAIL nếu nhân khoản hoặc suy J0 |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu04"></a>

### EU04 · Xử lý nhiều căn cứ ngoại lệ như thế nào?

<a id="form-eu04"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/CV |
| Nguồn và scenario | SC-08c, SC-13, EW07/10 |
| Locator | [§10](#e10) → [§17](#e17) → [§19](#e19) |
| Tiền điều kiện | Đã tách quyền dùng claim và Timing |
| Bước đọc | 1. Đọc các chiều độc lập cùng bằng chứng tại T. 2. Đối outcome basis với tier và từng site. |
| Hiểu đúng | X theo Timing vẫn có thể đi với primary E_CONFLICT |
| Điều kiện PASS | PASS khi phân biệt basis với Reason. |
| Điều kiện FAIL | FAIL nếu mất X hoặc tự ép primary |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu05"></a>

### EU05 · Biên 48 giờ và dữ liệu thời gian thiếu được xử lý thế nào?

<a id="form-eu05"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV |
| Nguồn và scenario | SC-10/11, EW08 |
| Locator | [§10](#e10) → [§16](#e16) |
| Tiền điều kiện | Có bản ghi biên và nhánh thiếu căn cứ |
| Bước đọc | 1. Đọc sự kiện, zone, offset và precision. 2. So hai biên, ngoài biên và nhánh để trống. |
| Hiểu đúng | ±172800 nằm trong, ngoài biên xét trước làm tròn |
| Điều kiện PASS | PASS khi đúng hai biên và giữ nhánh thiếu. |
| Điều kiện FAIL | FAIL nếu suy timezone hoặc làm tròn trước |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu06"></a>

### EU06 · Có phân biệt được nguồn vắng, header-only và hold?

<a id="form-eu06"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV/CV |
| Nguồn và scenario | SC-01a/15/19a, EW11–13 |
| Locator | [§10](#e10) → [§12](#e12) → [§13](#e13) → [§19](#e19) |
| Tiền điều kiện | Có slot, receipt, header và ledger |
| Bước đọc | 1. Đếm nguồn đã nhận tách số record và hold. 2. Đọc phần được báo cáo và lý do hoãn. |
| Hiểu đúng | Vắng nguồn, nguồn rỗng và raw hold có hệ quả khác nhau |
| Điều kiện PASS | PASS khi giữ đúng disposition. |
| Điều kiện FAIL | FAIL nếu tạo record giả. |
| Giới hạn | SC-01a PARTIAL. Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu07"></a>

### EU07 · KPI có thể đúng tổng nhưng sai thành viên không?

<a id="form-eu07"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/CV |
| Nguồn và scenario | W, SC-19b/c, EW14–15 |
| Locator | [§10](#e10) → [§19](#e19) → [§28](#e28) |
| Tiền điều kiện | Đọc mô tả lỗi, không tạo stimulus |
| Bước đọc | 1. Chọn measure và định danh từng member. 2. Đối multiset, contribution rồi tổng và chiều ngược. |
| Hiểu đúng | Phải bắt được thay member và lỗi triệt tiêu dù số tổng không đổi |
| Điều kiện PASS | PASS khi phương pháp phát hiện sai membership. |
| Điều kiện FAIL | FAIL nếu chỉ so tổng |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu08"></a>

### EU08 · Giá trị nào được công bố?

<a id="form-eu08"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV |
| Nguồn và scenario | SC-05/v1 → EW04 · SC-15a/b → EW12 · SC-16a/b/c, SC-17a/b → EW16 (PACK L346, L374–380) |
| Locator | [§10](#e10) → [§19](#e19) → [§20](#e20) → [§28](#e28) |
| Tiền điều kiện | Đã tách báo cáo, phiên bản và quyền của V11/V12 |
| Bước đọc | 1. Đọc V11 → V12, xác định phạm vi, kỳ, T và phiên bản. 2. Đối tập Unit trong phạm vi, từng thành viên, tử S+F, mẫu Nᵢ và độ phủ nguồn. 3. Kiểm quyền công bố từng phần và toàn kỳ, rồi so giá trị chính xác với số hiển thị. |
| Hiểu đúng | Phân biệt 0 có căn cứ, mẫu rỗng, thiếu nguồn, hoãn công bố, hợp nhất có proof và hiển thị theo policy |
| Điều kiện PASS | PASS khi đáp ứng tất cả các điều kiện sau. SC-05/v1 có B=0/1=0,00%, giữ nguyên v1. SC-15a/v1 xác nhận kỳ rỗng, B=0/0 không thể tính. SC-15b/v1 thiếu P, nhận 1/2 nguồn, chỉ báo cáo phần đã nhận có căn cứ và ghi rõ phạm vi, hoãn B toàn kỳ. SC-16a đủ căn cứ hợp nhất, đếm X1 một lần, B=1/3. SC-16b thiếu bằng chứng phần giao, SC-16c khác phiên bản hoặc chi tiết chưa hòa giải nên giữ riêng từng báo cáo. SC-17a có ba tỷ lệ 1/3, tổng chính xác 100%, mỗi tỷ lệ hiển thị 33,33%, tổng hiển thị 99,99%. SC-17b giữ 1/32=3,125%, hoãn số hiển thị cần quy ước điểm giữa. |
| Điều kiện FAIL | FAIL nếu thay v1 bằng v2, gán 0% cho 0/0, coi dữ liệu thiếu là 0, nhầm thiếu dữ liệu với hoãn công bố, công bố vượt phạm vi, cộng trùng hoặc gộp thiếu căn cứ, ép 33,34% hay tự chọn quy ước điểm giữa. |
| Giới hạn | OQ-F-07/08/09 OPEN, OQ-F-08 chỉ áp dụng khi bản nguồn hoặc khoản có tranh chấp. S46–49 giữ giới hạn historical subreport. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu09"></a>

### EU09 · Có thể truy đúng evidence và bản cũ không?

<a id="form-eu09"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/CV |
| Nguồn và scenario | AP01/AP08, EW17–18 |
| Locator | [§10](#e10) → [§14](#e14) → [§18](#e18) |
| Tiền điều kiện | Có hai projection và selector input/target |
| Bước đọc | 1. Từ s tìm manifest, r, j và locator. 2. Đi xuôi I06, ngược I13 và so purpose từng item. |
| Hiểu đúng | Receipt riêng không chọn được projection, EV riêng không định danh được claim |
| Điều kiện PASS | PASS khi phát hiện sai j/item. |
| Điều kiện FAIL | FAIL nếu tra theo ID đơn lẻ |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu10"></a>

### EU10 · Mất phản hồi hoặc crash thì kiểm gì?

<a id="form-eu10"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV |
| Nguồn và scenario | ID-1–7, EW19–21 |
| Locator | [§23](#e23) → [§24](#e24) → [§26](#e26) |
| Tiền điều kiện | Có request binding và recovery point |
| Bước đọc | 1. Xác định writer, receipt và điểm commit. 2. Đối retry, lịch sử reader và bốn mức restore. |
| Hiểu đúng | Chưa rõ commit phải lookup, không tự tạo request mới |
| Điều kiện PASS | PASS khi có cách kiểm an toàn. |
| Điều kiện FAIL | FAIL nếu cho retry mù. |
| Giới hạn | Chưa thực thi recovery. Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu11"></a>

### EU11 · UI và export có giữ giới hạn không?

<a id="form-eu11"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/NV/CV |
| Nguồn và scenario | D N27–30, EW22 |
| Locator | [§20](#e20) → [§21](#e21) → [§23](#e23) |
| Tiền điều kiện | Có K/s, role, selection và guard |
| Bước đọc | 1. Đổi ngữ cảnh trên giấy qua N27–30 và ST22. 2. Đọc lại guard, điều kiện EX-B và ý nghĩa khi mất màu. |
| Hiểu đúng | Preview có điều kiện không mở quyền xuất, withheld vẫn giữ |
| Điều kiện PASS | PASS khi rõ hành vi và bằng chứng cần thu. |
| Điều kiện FAIL | FAIL nếu bypass restriction |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="eu12"></a>

### EU12 · Có phân biệt được phần đã kiểm và phần còn thiếu?

<a id="form-eu12"></a>

| Trường | Nội dung |
| --- | --- |
| Tài liệu | TASK-004E · E.4 v1.0 |
| Vai trò | PO/BA |
| Nguồn và scenario | RTM, VR, EW23–24 |
| Locator | [§06](#e06) → [§09](#e09) → [§10](#e10) → [§11](#e11) → [§21](#e21) → [§27](#e27) → [§32](#e32) |
| Tiền điều kiện | Có register và lịch sử CHG-030 |
| Bước đọc | 1. So parent, selector, quyền dùng và evidence class. 2. Xác định receiver, finding, target và gate còn thiếu. |
| Hiểu đúng | Phân biệt thiết kế, thực thi độc lập và nghiệm thu |
| Điều kiện PASS | PASS khi xác định đúng GAP và quyền quyết định. |
| Điều kiện FAIL | FAIL nếu nâng thành runtime hoặc independent PASS |
| Giới hạn | Chỉ rà tài liệu. Không xác minh phần mềm hoặc nghiệm thu AC. |
| Kết quả PO |  |
| Nhận xét PO |  |
| Ngày xác nhận PO |  |

<a id="e32"></a>

## 32. Handoff and Limitations

Bàn giao về mặt thiết kế. Chỉ tiếp nhận hoặc thực hiện công việc ở gate đã được Human PO cấp riêng. Mỗi người nhận đối version, quyền, nguồn, bằng chứng và giới hạn trước khi dùng. Không tự chuyển giao dữ liệu.

<a id="receivers"></a>

| Receiver | Đầu vào | Giới hạn | Owner dự kiến | Điều kiện và quyền tiếp theo | Rủi ro còn lại |
| --- | --- | --- | --- | --- | --- |
| TASK-004F | 206 UAT matrix, 59 expectation register, coverage, dependency graph, AC evidence, version và hash | F tự kiểm chéo theo quyền riêng | Người được giao F | PO mở F sau gate của E | Sai khác hai chiều, Matrix A/B và OQ còn mở |
| Phase 5 | Verification obligations, invariants, component testability, environments | Chưa chọn framework hoặc viết test | Đội triển khai được giao | Thiết kế được phép triển khai và có scope P5 | Sai driver, version hoặc ràng buộc chưa enforce |
| Phase 6 | Integration, regression, DQ, failure, restore, concurrency, NFR và expected references | Cần implementation và authorization | Đội kiểm chứng được giao | Build, workload, fixture và quyền thực thi hợp lệ | Sai lệch concurrency, mất dữ liệu hoặc thiếu expected |
| Phase 7 | Business acceptance support, role-based checks, financial and reporting scenarios | Cần HUMAN UAT trên phần mềm theo quyền riêng | PO/BA cùng NV/CV | Quyền HUMAN UAT phần mềm và evidence đủ | Sai ngữ nghĩa, giới hạn công bố hoặc khả dụng |
| Phase 8 | Residual limitations, evidence inventory, reproducibility và handoff | Không suy production readiness | Đầu mối bàn giao | Inventory và phạm vi bàn giao được duyệt | Mất provenance, recovery và giới hạn tồn dư |
| Human PO/BA | Decision register, finding/OQ, missing fixture, oracle và authority gaps | Quyết định riêng khi cần | Human PO/BA | Chỉ quyết định theo từng finding hoặc gate có căn cứ | Không suy policy từ dữ liệu thiếu |
| Custodian tương lai | Isolation protocol, transfer và actual lock requirements | Chưa có giao nhận thực tế | Custodian do PO chỉ định | OC01–09 trước chuyển giao, OC12 trước OC13–14 | Exposure, sai manifest hoặc sai version |

Điểm dừng E.4 là Independent Final Deliverable Review trên đúng digest. Chờ PO quyết định sau review. Chưa HUMAN UAT, nghiệm thu E-AC hoặc P4-AC, đóng task, mở TASK-004F hay Phase 5. Các GAP §10.6 và §27 vẫn giới hạn kết luận.
