# PayRecon · F-D1 — Design Traceability and Integrated Validation

**TASK-004F · Phase 4 · F.4 v1.0 · CHG-037 · 29/12/2026**

> Bản trình ChatGPT Independent Final Deliverable Review. Human PO chưa nghiệm thu TASK-004F. HUMAN UAT cần quyết định riêng.

**Đọc nhanh** · [Yêu cầu](#fd1-08) · [206 ca lịch sử](#fd1-18) · [59 snapshot](#fd1-19) · [Đối ngược](#fd1-20) · [Sáu walkthrough](#fd1-22) · [Giới hạn](#fd1-23) · [Phase AC](#fd1-24) · [Task AC](#fd1-25)

<a id="muc-luc"></a>

**Mục lục**

| Mục | Nội dung |
| --- | --- |
| 01 | [Document Control](#fd1-01) |
| 02 | [Purpose, Scope and Evidence Levels](#fd1-02) |
| 03 | [Governance and Approved Decisions](#fd1-03) |
| 04 | [Source Inventory and Version Baseline](#fd1-04) |
| 05 | [Validation Method and Coverage Definitions](#fd1-05) |
| 06 | [Architecture and Responsibility Validation](#fd1-06) |
| 07 | [Interface and Processing Contract Validation](#fd1-07) |
| 08 | [REQ–BR–BDR Traceability](#fd1-08) |
| 09 | [Logical Group, Field and Mapping Traceability](#fd1-09) |
| 10 | [Data Model and Representation Validation](#fd1-10) |
| 11 | [Source, Raw, DQ and Evidence Validation](#fd1-11) |
| 12 | [Candidate, Matching and Unit Validation](#fd1-12) |
| 13 | [Assessment, Financial Integrity and Timing](#fd1-13) |
| 14 | [Decision Table, Outcome, Reason and Site](#fd1-14) |
| 15 | [KPI, Contribution and Publication Validation](#fd1-15) |
| 16 | [UI, Output, Export and Historical Read Validation](#fd1-16) |
| 17 | [Transaction, Recovery and Non-functional Validation](#fd1-17) |
| 18 | [Historical UAT Reconciliation — 206 IDs](#fd1-18) |
| 19 | [Snapshot and Assertion-level Expected Scope](#fd1-19) |
| 20 | [Reverse Reconciliation and Coverage Results](#fd1-20) |
| 21 | [Four Representative Trace Paths](#fd1-21) |
| 22 | [Integrated Design Walkthrough Evidence](#fd1-22) |
| 23 | [Discrepancies, Findings, GAP and Regression](#fd1-23) |
| 24 | [Phase Acceptance Criteria Evidence Index](#fd1-24) |
| 25 | [Task AC and Verification Evidence Index](#fd1-25) |
| 26 | [Limitations and Handoff to F-D2](#fd1-26) |

<a id="fd1-01"></a>

## 01. Document Control

**F-D1 · Bản thiết kế tích hợp để rà độc lập**. Codex tổng hợp và kiểm chứng ở cấp thiết kế. Human PO quyết định sau review và HUMAN UAT riêng. Bản khóa dùng byte UTF-8, LF. Digest nằm trong báo cáo khóa và [F-D2 §03](phase_4_human_uat_and_handoff.md#fd2-03). Đọc cùng [F-D2 §07](phase_4_human_uat_and_handoff.md#fd2-07) để đi theo vai trò.

Theo mã F-SRC tại [F-D1 §04](#fd1-04), L là dòng một gốc của đúng phiên bản. Từ REQ ở §08 tìm BR, BDR, FM, rồi tìm selector theo §09–17. Từ một UAT chọn snapshot ở §18, chỉ lấy assertion đủ điều kiện ở §19, kiểm ngược §20 và áp dụng §23 trước khi kết luận. Mã P của population F.1 khác P của bước xử lý C. L1–L3 công bố khác lớp lưu trữ và cấp kiểm chứng.

[Về mục lục](#muc-luc)

<a id="fd1-02"></a>

## 02. Purpose, Scope and Evidence Levels

Demo MVP đối soát hai CSV synthetic nội bộ I và nhà cung cấp P cho NV đối soát và CV phân tích. Chứng từ là căn cứ, không phải nguồn giao dịch thứ ba. Bốn đầu ra R kết quả, E ngoại lệ, T truy vết, B báo cáo. Dùng VND chính xác, ID chuỗi, tiếng Việt và Asia/Ho_Chi_Minh khi có căn cứ. Không suy quy tắc pilot, kết nối production hoặc hiệu lực xác nhận từ màn hình.

Đối trực tiếp là so hai phía theo đúng grain. Kế thừa là giữ kết luận có phạm vi từ hồ sơ PO đã nhận. Kiểm cấu trúc chỉ xác nhận khóa và đường dẫn. PARTIAL chỉ dùng trong tập được nêu. OPEN hoặc thiếu proof chặn riêng phần phụ thuộc. NOT_PERFORMED không hàm ý kết quả. Chưa có kiểm thử sản phẩm, đối actual, đánh giá hiệu năng hay HUMAN UAT F.

Phase 3 DONE WITH APPROVED EXCEPTIONS. TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử của TASK-003E và P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED theo CK L769–773.

DS-01/SC-00/v1 FROZEN AT CHG-027. Raw projection lịch sử 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Phiên đã thấy oracle không đủ tư cách clean executor. Global Expected Coverage UNKNOWN DENOMINATOR.

**Mã mức chứng cứ tại F3 L154–161 và lớp authority tại E L207–215**

| Mã | Mức kiểm |
| --- | --- |
| ĐL | Trích và đối độc lập từ những authority có thể tách riêng |
| CT | Kiểm cấu trúc và khai triển theo contract đã duyệt |
| NK | Kiểm ngữ nghĩa theo căn cứ nghiệp vụ hiện có |
| KT | Kế thừa có giới hạn kết quả đã được PO chấp nhận |
| MP | Kiểm một phần, phần còn lại gắn GAP cụ thể |
| CB | Phần phụ thuộc đang bị chặn |

| Class | Authority | Điều kiện sử dụng |
| --- | --- | --- |
| A | Approved rule, requirement, decision hoặc design contract | Xác định nghĩa vụ và invariant |
| B | Frozen expected | Chỉ đối với selector và version có expected được chỉ định |
| C | Paper analysis, counterexample, static reconciliation | Chứng minh khả năng phát hiện sai khác về thiết kế |
| D | Runtime evidence | Chưa tạo trong lượt này |
| GOV | Quyền, quyết định, trạng thái | Xác định gate và thẩm quyền |
| HIST | Hồ sơ lịch sử | Giữ kết quả và limitation nguyên trạng |
| REF | Bối cảnh | Không tự xác lập Business Rule |

[Về mục lục](#muc-luc)

<a id="fd1-03"></a>

## 03. Governance and Approved Decisions

PS L11, CK L413–440/769–773, CL L45 và DL L14–23 khóa working tree CHG-037. Phase 4 IN_PROGRESS, TASK-004A–E DONE, TASK-004F NOT_STARTED trong governance. P4-AC-01–07 PENDING. Git main tại 868a0443b3ae15a3775588964853f075aa949a5a có trước Phase 4. Quyền hiện tại chỉ lập hai hồ sơ F và AI Verification. Không suy quyền từ trạng thái cũ trong nguồn.

| Quyết định | Phạm vi PO | Trạng thái |
| --- | --- | --- |
| DEC-001 | A — Demo MVP theo KH8. | APPROVED |
| DEC-002 | Ghép 1:1 có kiểm soát theo reference_id nguyên văn trên tập ứng viên đã xác định theo DEC-006. | APPROVED |
| DEC-003 | Exact Amount Matching, Amount Tolerance = 0 VND. BR-B-01–03. | APPROVED |
| DEC-004 | Phí và điều chỉnh cấp giao dịch theo chứng từ và mô hình thu đã xác nhận. BR-B-04–05. | APPROVED |
| DEC-005 | Phương án B · cửa sổ đối xứng 48 giờ liên tục giữa hai mốc thanh toán cùng sự kiện. | APPROVED |
| DEC-006 | Giữ mọi ghi nhận nguồn, phân loại theo bằng chứng. Chỉ nhập lại nguyên vẹn có đủ căn cứ mới cho phép tính chung ứng viên Matching. | APPROVED |
| DEC-007 | Đơn vị DEC-010, ba KPI chính trên Nᵢ, 13 nhóm, kỳ đối soát C và một phiên bản tại T. | APPROVED |
| DEC-008 | R1 — giữ cấu trúc repository hiện hành, bổ sung theo tiến độ. | APPROVED |
| DEC-009 | S2 — Python + SQLite + Streamlit cho Demo MVP local, CLI dùng chung engine. | APPROVED |
| DEC-010 | Một outcome có basis và mọi reason trên một đơn vị theo bảng quyết định của Demo MVP. | APPROVED |

DEC-008 R1 và DEC-009 S2 theo A.3. B giữ R-A/M2/T1. R-A lưu byte gốc bằng BLOB. M2 dùng TEXT số nguyên chính tắc, bind và đọc chuỗi, tính và so bằng số nguyên chính xác. T1 lưu instant UTC cùng literal và dữ kiện diễn giải. Năm lựa chọn xử lý C L151–155, DD1-C01–16 tại D L7751–7766 và ED-01–05 B/B/B/PF-C/A tại E L72–76 chi phối cách đọc các cạnh bên dưới.

| Chủ đề | Lựa chọn | Lý do | Điều kiện |
| --- | --- | --- | --- |
| Recovery | Retry toàn attempt | Đơn giản hóa proof và isolation | Chỉ sau kiểm an toàn §23 |
| DQ | Kiểm tại điểm sử dụng và đối tập khi chốt | Phân rõ semantic owner và technical owner | P17 đối tập độc lập |
| Reassessment | Tính lại trong phạm vi cần thiết | Tránh tái dùng kết luận mất hiệu lực | Bảo toàn snapshot cũ |
| Audit | Field-level theo B.4 | Đủ AP08, member và publication trace | Cả input_attr và target_attr |
| Writer recovery | Exclusive authority và durable inspection | Ngăn stale writer và duplicate commit | Mất quyền thì dừng ghi |

| Decision | Quyết định PO đã duyệt | Điểm kiểm kế thừa |
| --- | --- | --- |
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

| Quyết định | Cách áp dụng | Giới hạn |
| --- | --- | --- |
| ED-01 B | Bảng chính cùng các bảng tham chiếu trong một tệp | Dùng khóa thay vì nhân số ca qua phép nối |
| ED-02 B | Mỗi snapshot có chỉ mục assertion theo đối tượng và thuộc tính | Chỉ áp dụng expected đúng nguồn, giữ GAP ngoài phạm vi |
| ED-03 B | Ứng viên tự động hóa kết hợp rà ngữ nghĩa bởi con người | Chưa chọn công cụ hoặc cấp quyền chạy |
| ED-04 PF-C | Thu nhu cầu người dùng và đo baseline để hiệu chỉnh | Chưa phê duyệt môi trường thực, target hay SLA mới |
| ED-05 A | Clean executor trong môi trường cô lập | PO/custodian xác nhận độc lập và cấp quyền theo từng bước |

[Về mục lục](#muc-luc)

<a id="fd1-04"></a>

## 04. Source Inventory and Version Baseline

Mã ngắn ở các bảng kế thừa F-SRC- cùng tên. Trong bảng trích theo tên nguồn, § không kèm tiền tố chỉ mục trong nguồn đó, số dòng theo L của cùng phiên bản. RTM = R, PACK = W. Tham chiếu lịch sử C1O/C2O trong cột locator là phụ, dùng các dòng C, B và R để đối trực tiếp. Dùng path + SHA-256 raw làm khóa phiên bản. Các locator của governance lịch sử trong A–E chỉ giải thích nguồn gốc. E SRC-29 là ngữ cảnh E.1, khác F-SRC-E. Bằng chứng HIST không mở rộng quyền hiện tại.

| ID | Path từ gốc | Version hoặc locus | Authority và phạm vi | SHA-256 |
| --- | --- | --- | --- | --- |
| F-SRC-AG | [AGENTS.md](../AGENTS.md) | L1–80 | Quy trình, thẩm quyền, Git, financial integrity · GOV | ad2bb11a3e415e0fee394636f5dd319cfbaa2eaf64f442d594253f17c42cc6ca |
| F-SRC-RR | [README.md](../README.md) | L1–33 | Bối cảnh repository · REF | a46c114c8fad786a3d07a9092f7845614f21fd0944f0d4c36926831f5d4d0c14 |
| F-SRC-BA | [docs/phase_1_business_analysis.md](phase_1_business_analysis.md) | CHG-008 L11–121 | KH8, As-Is, phân tích lựa chọn · A/REF | 9f1fa1cfd4cbfd4560e10bb13c035e315d947ee2d73c041022e84e421d4e628b |
| F-SRC-MVP | [docs/phase_1_mvp_scope.md](phase_1_mvp_scope.md) | CHG-008 §§4–16 | Scope, vai trò, đầu ra, ràng buộc · A | 9cce4fe61a222beab5b165fb21ed800b517fb8d1f3e6eee2084787f97555fa4c |
| F-SRC-BR | [docs/phase_2_business_rules.md](phase_2_business_rules.md) | CHG-011–022 | 26 BR đã duyệt · A | 42baf6a00263655b1db6a33cb6bb5afad5f32c0ed445519abab4ef813106df3a |
| F-SRC-BD | [docs/phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) | CHG-022 L11–61 | 18 BDR, T/G · A | 372d58f425716c3b83dcc08953f282036828829b0d891bf9af4bb3cc1e9d50a9 |
| F-SRC-BU | [docs/phase_2_business_uat.md](phase_2_business_uat.md) | CHG-011–022 | UAT A–F và hiệu chỉnh · A/HIST | f9e2e998b3808c255d5e0278ead0e78f12f5271a08317e08aca9c9ae53a1425f |
| F-SRC-DT | [docs/phase_2_decision_table.md](phase_2_decision_table.md) | CHG-018/019 L11–142 | MAP-D, status, outcome, Reason, DT · A | a4c578517183f559fcd080d79a8b390e543bf88945ba492fbb89811b3e8301ea |
| F-SRC-KP | [docs/phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) | CHG-020/021 | 13 KPI và Calculation Specification · A | 0726fa1a9ee4f6ae025e83081a94ba833233654f119651d34beb842eb318c3fb |
| F-SRC-VA | [docs/phase_2_validation_report.md](phase_2_validation_report.md) | CHG-022 L34–55 | REQ, linkage, historical validation · A/HIST | 7875f2fd2de0fb3ae9962aaa2f6fecee1da1acc0c8cb9b8fc2aca6f3a09938d4 |
| F-SRC-SS | [docs/phase_3_source_specification.md](phase_3_source_specification.md) | CHG-024 L59–72 | Hai nguồn, logical grain, contract · A | 5f2065274a47d2ff58fb347da678e9aace4b38b267033fd75307382d745fc94f |
| F-SRC-DD | [docs/phase_3_data_dictionary.md](phase_3_data_dictionary.md) | CHG-025 L31–231 | FLD, grain và output membership · A | 3f35ac184423c10a22b839c48c5b98ecbccbd256a0b69a8d729299222a3e48ca |
| F-SRC-FM | [docs/phase_3_field_mapping.md](phase_3_field_mapping.md) | CHG-025 L125–280 | FM, dependency, ordinal · A/C | 81b6d6c9694f1769c5f7268b9456ed38d043d2f70262388177d9ff6f0d01d82a |
| F-SRC-DQ | [docs/phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) | CHG-026 L27–300 | DQ, subcheck, V cases · A/C/HIST | a21da25816680959534b604297b2e2b80da9b7deb106725ecb0a1b4d0954cc52 |
| F-SRC-W | [docs/phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) | CHG-027 L11–420 | Frozen input và expected · B | 0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270 |
| F-SRC-I | [data/sample/phase_3/internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | DS-01/v1 L1–10 | Raw I, DS-01/v1 · Frozen input | 833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92 |
| F-SRC-P | [data/sample/phase_3/provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | DS-01/v1 L1–10 | Raw P, DS-01/v1 · Frozen input | 283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e |
| F-SRC-R | [docs/phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) | CHG-028 L19–679 | RTM, UAT, snapshot và historical scope · A/HIST | 39ca95d21c812fa9e9b81e30ce02ea8c9881659566bcc2b0fb6f147d27deadf8 |
| F-SRC-VR | [docs/phase_3_validation_report.md](phase_3_validation_report.md) | CHG-028 L26–162 | Freeze digest, actual history, findings · HIST | fd68f14ba14b9878d80a95028e587597f101f762fed7310fc607a29bdffca713 |
| F-SRC-HU | [docs/phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) | CHG-029/030 L118–181 | Handoff, exceptions, OQ · GOV/HIST | c6a370c78e601e6c2aed75c2f239a401863b0df20980232bf312e8567e10d2a8 |
| F-SRC-CK | [project-management/phase_checklist.md](../project-management/phase_checklist.md) | CHG-037 L413–440,769–773 | Closure, AC, handoff, exceptions · GOV/HIST | b365fe43262c258f636906b994e36fc537c264e017ddf499eb283da53162da75 |
| F-SRC-CL | [project-management/change_log.md](../project-management/change_log.md) | CHG-037 L45 | CHG-001–036 · GOV | b2f4556297792b349c1275d42ffe1e9e14fec39d70dbaafc67191212b4c3733e |
| F-SRC-PS | [project-management/phase_status.md](../project-management/phase_status.md) | CHG-037 L11 | Trạng thái dự án CHG-036 · GOV | e92e4f03859379518f53fc40792b698b841090e51aa26145ac801c8cf62d38d8 |
| F-SRC-DL | [project-management/decision_log.md](../project-management/decision_log.md) | CHG-037 L14–23 | DEC-001–010 · GOV/A | 09f0259045ae24f6f0576e55e2a6314ca4622430680bc92373fc6273aa2f3610 |
| F-SRC-A | [docs/phase_4_solution_architecture.md](phase_4_solution_architecture.md) | A.3 v1.0, CHG-033 | Architecture, component, interface, custody · A/C | 471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565 |
| F-SRC-B | [docs/phase_4_data_model_design.md](phase_4_data_model_design.md) | B.4 v1.0, CHG-034 | Model, constraints, TX, lineage · A/C | 984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38 |
| F-SRC-C | [docs/phase_4_pipeline_and_reconciliation_design.md](phase_4_pipeline_and_reconciliation_design.md) | C.4 v1.0, CHG-035 | Pipeline, assessment, KPI, recovery, G/H · A/B/C/HIST theo nội dung | b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445 |
| F-SRC-D | [docs/phase_4_ui_and_reporting_design.md](phase_4_ui_and_reporting_design.md) | D.4 v1.0, CHG-036 | UI, reporting, guards, handoff · A/B/C/HIST theo nội dung | 8bd23fc2a133084423f806962a14702aa4d760d9813adf3f39549394cd7ec825 |
| F-SRC-E | [docs/phase_4_verification_strategy.md](phase_4_verification_strategy.md) | E.4 v1.0 CHG-037 | Verification, custody, phạm vi chỉ mục. Không xác nhận oracle | 0e85c5eb550b714b485e441c3e942d88de5179c72099fb3b64ae3ab72a14c50e |

PayRecon_F4_CHG-037.zip · 41e02c095b5b59402ae9095e2d9fa27ac23988c6a4df865d3e917ec80c2c5c43. Chỉ mục ngoài repository dùng tên entry nguyên vẹn. Z02–05 là số trong sources/. F1 = O + REV1, F2 = bản gốc + REV2. F3 đọc kèm CF-004F-03 đã duyệt. Bản đọc chỉ đối chiếu. Mục control và manifest không cấp thêm quyền. Các số dòng của F1/F2 chỉ về gốc trừ khi ghi rõ replacement.

| F-SRC | Entry | Vai trò | SHA-256 |
| --- | --- | --- | --- |
| ZP00 | 00_F4_ONLY.md | Phạm vi F.4 | 53f19d09431e2c5754f8d20651fdf32fa0ad51da368d5c59032ee6b9a78caaed |
| ZP01 | 01_READ_FIRST.md | Bản đồ và digest | 1c5ee6bbb848de27d16591fc1917cecbeb3073f169165aa998a22a7bdd671183 |
| ZP02 | 02_F1_ORIGINAL.md | O · F1 | 832bf94483d19b0fc75f8b443fc8573f023a3a95672d963f974cdc16afbcc950 |
| ZP03 | 03_F1_TARGETED_REVISION.md | REV1 R01–13 | 9d61db783790955263406843bd4c48f7086172acc3eaf8e5103a13637b068437 |
| ZP04 | 04_F1_READING_COPY.md | Bản đọc | 1af05f4c791e123b75afe0b9a78b986447a4c517defc5f0df2c22ca6999a0478 |
| ZP05 | 05_F2_ORIGINAL.md | F2 | f915cd7b874baa2eeeb6cefe85caa62248ec6c7779a321824920337b354af989 |
| ZP06 | 06_F2_TARGETED_REVISION.md | REV2 P80 | 1cfec56ce6066f6b8f6a7b8289830cf4ddcc9a1598ec8edfa61ec7e9a3c10c28 |
| ZP07 | 07_F2_READING_COPY.md | Bản đọc | 1c8562847a15beff25a0a50a50d1c352d04956a86bb193a1e9b25f540f8fbdf1 |
| ZP08 | 08_F3_ORIGINAL.md | F3 · evidence có giới hạn | b62111b00689c3655a9680323b2e292e909add9c33f5178f5c3fac3746c91fc8 |
| ZP09 | 09_F4_PLAN_EXTRACTS.md | Trích PLAN | 94b9db7a05899f62abd2c77c1f42867ac3d87ad4df4439ddae2eb5e33557187f |
| ZP10 | SHA256SUMS.txt | Manifest gốc | ce0a011bfe2b2b6cae99e8ce0e07bee5e8e251af8b7624479bff3e6c31007079 |
| ZP11 | sources/00_F1_ONLY.md | Lịch sử | b3d024492bc83056aa3e5446e3796c3aa0da06ba9e245c4f24dbc91ff0853a84 |
| ZP12 | sources/01_CAN_CU_VA_LOCATOR.md | Locator | c41580b04a4fa0f317c3dc0671a5a6f83fbb075979e8a574564e9528da609572 |
| ZP13 | sources/02_FINAL_REVISED_PLAN_PHASE_4.md | Z02 Phase PLAN | ad1fd615ffc5e67ed04591ae31990db22670123147ca9f835856dc8af3ff9004 |
| ZP14 | sources/03_CHG-037_CLOSURE_REPORT.md | Z03 closure E | 6c7c8117e4d90d98ee4adc5d8de4753547847ddbc151791063f0ddfadb0fdcce |
| ZP15 | sources/04_FINAL_PLAN_TASK-004F.md | Z04 Final PLAN F | f6227090125fd31e90f826984e092772de57d3d45b62273af88a733eaa3b4434 |
| ZP16 | sources/05_PO_CF-004F-01_02.md | Z05 CF01/02 | 9077e343a24d5009d3b9f3061ba6ea3f410550b666551ac6506e04fc7c686876 |
| ZP17 | sources/A-E/phase_4_data_model_design.md | Đối byte A–E | 984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38 |
| ZP18 | sources/A-E/phase_4_pipeline_and_reconciliation_design.md | Đối byte A–E | b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445 |
| ZP19 | sources/A-E/phase_4_solution_architecture.md | Đối byte A–E | 471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565 |
| ZP20 | sources/A-E/phase_4_ui_and_reporting_design.md | Đối byte A–E | 8bd23fc2a133084423f806962a14702aa4d760d9813adf3f39549394cd7ec825 |
| ZP21 | sources/A-E/phase_4_verification_strategy.md | Đối byte A–E | 0e85c5eb550b714b485e441c3e942d88de5179c72099fb3b64ae3ab72a14c50e |
| ZP22 | sources/SHA256SUMS.txt | Manifest con | 71315804e8cd189205d3e428f062010ed64108ac8b6f50eb6fed98763f1bb8e4 |
| ZP23 | sources/historical/Z00_PLAN_ONLY.md | Lịch sử | 44b071698e6b4660bd034000ad0abe271ce386bde634bed4e076c52b422e2928 |

Mục 01 L40–42,50–62 khóa vị trí thay và chèn. Hai cột bên phải là dòng revision và dòng bản đọc.

| Key | Bản gốc | Revision | Bản đọc |
| --- | --- | --- | --- |
| R01 | Thay L828 | L206–206 | L828–828 |
| R02 | Chèn sau L1833 | L221–295 | L1877–1951 |
| R03 | Chèn sau L1856 | L308–337 | L1976–2005 |
| R04 | Thay L832 | L364–364 | L832–832 |
| R05 | Chèn sau L904 | L377–396 | L906–925 |
| R06 | Thay L1883–1893 | L411–591 | L2032–2212 |
| R07 | Thay L848 | L640–640 | L848–848 |
| R08 | Chèn sau L1010 | L655–674 | L1033–1052 |
| R09 | Chèn sau L2029 | L687–707 | L2350–2370 |
| R10 | Chèn sau L2370 | L720–730 | L2713–2723 |
| R11 | Thay L2374–2385 | L743–819 | L2727–2803 |
| R12 | Chèn sau L2405 | L834–865 | L2825–2856 |
| R13 | Chèn sau L2473 | L878–898 | L2926–2946 |
| P80-R01 | 2046–2052 | 290–296 | 5 OBS và chiều xuôi |
| P80-R02 | 2235–2254 | 315–334 | Đủ 18 F-AC và chiều ngược |
| P80-R03 | 2262–2270 | 361–369 | Đủ 7 P4-AC và chiều ngược |

Giới hạn của Independent F.3 Review tiếp tục có hiệu lực. Reviewer đã tái lập các kiểm tra trọng yếu trên nguồn khả dụng, gồm 3.120 OUT và 888 liên kết, chưa xác minh trực tiếp Git Windows và toàn bộ BU, VA, RTM đúng hash chính thức. Một số quy ước chỉ có E làm authority. Không suy kiểm độc lập phần mềm, oracle hoặc actual từ PASS cấp thiết kế. Codex kiểm lại nguồn gốc trên máy trong phạm vi F.4.

[Về mục lục](#muc-luc)

<a id="fd1-05"></a>

## 05. Validation Method and Coverage Definitions

Theo O L908–948, VC-M01 ghim nguồn và quyền. VC-M02 trích S nghĩa vụ và D thể hiện riêng. VC-M03 khai triển alias, giữ locator, hoa thường và số 0. VC-M04 so đa tập từng khóa k, thiếu = max(S(k) − D(k),0), thừa = max(D(k) − S(k),0), sau đó mới đếm distinct. VC-M05 đối điều kiện, nghĩa, owner và quyền. VC-M06 đảo từ endpoint về từng căn cứ. Khi E định nghĩa cả catalog và selector, chỉ kiểm tính nhất quán và đối nghiệp vụ trong phạm vi W/A–D.

80 population F1 hiệu chỉnh. H là mốc kế thừa, D là cấu trúc đã kiểm ở F1, VAR tùy predicate và UNK chưa rõ mẫu số. P76 và P80 chỉ cập nhật nơi tra F.4, giữ nguyên grain. Cột cuối chỉ định nơi tra kết quả và giới hạn. Mã số sau dấu / của dependency theo quy ước F1.

| ID | Grain | Mốc | Căn cứ | Phụ thuộc | Đối chiếu |
| --- | --- | --- | --- | --- | --- |
| P01 | Business source `(side)` | H:2 I/P, chứng từ quản lý riêng | MVP, SS → A, C | DEC-001 / 2 | [F-D1 §06](#fd1-06) |
| P02 | Component `(component-id)` | H:6 C1–C6 | A §7 → C §5, B, D, E | P01 / 2 | [F-D1 §06](#fd1-06) |
| P03 | Interface `(J-id,producer,consumer)` | H:16, giữ hướng và ngữ cảnh | A §8 → C §5, D, E | P02 / 2 | [F-D1 §07](#fd1-07) |
| P04 | Requirement `(REQ-id)` | H:20 approved | VA L34–55 → BR, R §1 | MVP / 2 | [F-D1 §08](#fd1-08) |
| P05 | REQ–BR `(REQ,BR)` | H:59 cạnh, không phải snapshot | VA, BR → R, C, E | P04,P06 / 2 | [F-D1 §08](#fd1-08) |
| P06 | Rule `(BR-id)` | H:26, gồm nhánh giữ mở | BR → VA, C | DEC / 2 | [F-D1 §08](#fd1-08) |
| P07 | Business data `(BDR-id)` | H:18 | BD L11–28 → R, DD | P06 / 2 | [F-D1 §08](#fd1-08) |
| P08 | Typed edge `(BR,BDR,T/G)` | H:79 = 77 T + 2 G, không gồm cạnh bị loại | BD L34–61 → R §2, VA, A, C, E | P06–07 / 2 | [F-D1 §08](#fd1-08) |
| P09 | Logical group `(group-id)` | H:14 | SS L59–72 → R, A, B | P07 / 2 | [F-D1 §09](#fd1-09) |
| P10 | Field `(FLD-id)` | H:86 | DD → FM, B, C | P09 / 2 | [F-D1 §09](#fd1-09) |
| P11 | Membership `(group,FLD)` | H:150, giữ nhóm chồng lấn | B L1068 và crosswalk → SS, DD, R, C | P09–10 / 2 | [F-D1 §09](#fd1-09) |
| P12 | Mapping `(FM-id,target)` | H:86 | FM §3 → B §§22–23, C | P10 / 2 | [F-D1 §09](#fd1-09) |
| P13 | Dependency `(FM,target,input,ordinal)` | H:410, giữ conditional input và alias | FM → B, C, E | P12 / 2 | [F-D1 §09](#fd1-09) |
| P14 | Primary output reference `(output,FLD,role/position)` | H:78 reference, chiếu 66 FLD distinct | DD L208–211 → B, D §23, E §20 | P10–13 / 2 | [F-D1 §09](#fd1-09) |
| P15 | Secondary UI reference `(view,selector,FLD,role)` | H:39 reference, 33 FLD distinct | D §23 → DD, B, C, E | P14 / 2 | [F-D1 §09](#fd1-09) |
| P16 | Table, column `(table,column)` | H:45 bảng, 355 cột | B L368–412 → B §22.8, C, E §14 | P09–13 / 2 | [F-D1 §10](#fd1-10) |
| P17 | PK/FK `(constraint,ordered-columns,target)` | H:45 PK, 110 FK | B §§9,11,18 → ERD, C, E | P16 / 2 | [F-D1 §10](#fd1-10) |
| P18 | UNIQUE/CHECK `(constraint,columns,predicate)` | H:20 UNIQUE, 41 CHECK | B §§11,18 → E §14, C | P16 / 2 | [F-D1 §10](#fd1-10) |
| P19 | Index/AP `(index/AP-id,ordered-path)` | H:14 non-unique index, 16 AP | B §20 → C §24, D §16, E | P16–18 / 2 | [F-D1 §10](#fd1-10) |
| P20 | Lifecycle `(relationship,state,boundary)` | VAR theo ERD và invariant áp dụng | B §§8,16,21 → C §§11,22, E | P16–19 / 2 | [F-D1 §10](#fd1-10) |
| P21 | Export/delivery/receipt `(side,x,d,r)` | VAR theo lần giao, không khử theo digest | SS, W → A, B, C, D | P01 / 2 | [F-D1 §11](#fd1-11) |
| P22 | Projection/position `(r,j,locator)` | VAR, giữ từng parser/contract version | SS, B AP01 → C, D, E | P21 / 2 | [F-D1 §11](#fd1-11) |
| P23 | Raw ledger `(s,v,locator,disposition)` | H:18 raw cơ sở, biến thể VAR, opaque count UNK | W, I/P, DQ → B, C, D | P22 / 2–3 | [F-D1 §11](#fd1-11) |
| P24 | Original/Candidate `(s,side,o,k,v)` | VAR theo proof G/L/X và occurrence | BR, SS → B, C | P23 / 2 | [F-D1 §12](#fd1-12) |
| P25 | Unit membership `(s,u,k,role)` | VAR theo loại Unit, kể cả Scope Unit hợp lệ rỗng | DEC-010, SS → B, C, D | P24 / 2 | [F-D1 §12](#fd1-12) |
| P26 | Evidence/claim `(document,version,item,claim,side)` | VAR, giữ g/l và issuer riêng | W, DQ, BD → B, C, D | P21–25 / 2–3 | [F-D1 §11](#fd1-11) |
| P27 | Lineage usage `(s,input,input_attr,target,target_attr,purpose,edge)` | VAR thiết kế, runtime UNK | B AP08 → C §24, D, E | P26 / 2–3 | [F-D1 §11](#fd1-11) |
| P28 | DQ group/subcheck `(DQ,subcheck)` | H:11 nhóm, 16 subcheck | DQ → R, C L593–608, E | P10,P23 / 2 | [F-D1 §11](#fd1-11) |
| P29 | DQ branch/case `(subcheck,branch,V-id)` | H:32 nhánh, 47 ca lịch sử, giữ direct gap | DQ → R L239–254, C, E §13 | P28 / 2–3 | [F-D1 §11](#fd1-11) |
| P30 | Assessment `(s,u,dimension)` | H:6 chiều, số instance VAR | BR, DEC → C L753–758, B, D | P25–29 / 2 | [F-D1 §14](#fd1-14) |
| P31 | MAP/status `(side,raw,event,effectivity,map)` | H:16 MAP-D, 5 status | DT L9–30 → C §16, B, D | P26,P30 / 2 | [F-D1 §14](#fd1-14) |
| P32 | DT precedence `(step,DT,predicate)` | H:6 DT, 7 bước | DT, DEC-010 → C L1004–1010 | P30–31 / 2 | [F-D1 §14](#fd1-14) |
| P33 | Outcome/basis `(s,u,outcome,basis)` | H:5 loại, một outcome mỗi Unit committed | DEC-010, DT → B, C, D | P32 / 2 | [F-D1 §14](#fd1-14) |
| P34 | Reason/site `(s,u,code,role,site)` | H:21 code, số vị trí VAR | DT, DD, W → C, D, E | P30–33 / 2–3 | [F-D1 §14](#fd1-14) |
| P35 | Direct money `(s,pair,basis,currency,direction)` | VAR cặp đủ tư cách | BR-B, KP → B, C §13, D | P24–26 / 2 | [F-D1 §13](#fd1-13) |
| P36 | Bridge/item `(s,pair,item,kind,proof)` | VAR theo Fee/J và J0, không tạo item giả | DEC-004, W → B, C §14, E | P26,P35 / 2 | [F-D1 §13](#fd1-13) |
| P37 | Timing `(s,pair,event,instant-I,instant-P)` | VAR theo eligibility, biên ±172800 | DEC-005, BR-C → B, C §15, KP | P25–26 / 2 | [F-D1 §13](#fd1-13) |
| P38 | KPI group `(KPI-id)` | H:13 | KP → B §17, C §19, D §18, E | P30–37 / 2 | [F-D1 §15](#fd1-15) |
| P39 | Member/contribution `(s,measure,member,role,item)` | VAR theo measure, không nhân theo claim | KP, W → B, C, D | P38 / 2–3 | [F-D1 §15](#fd1-15) |
| P40 | Reason metrics `(population,code,P/A/V,member/site)` | VAR từng tập X hoặc X và U | KP L205–234 → C, D, E | P34,P38 / 2 | [F-D1 §15](#fd1-15) |
| P41 | KPI-08 case `(case,mode,endpoint,basis)` | H:12 K08 cases | KP, DD → C, D, E L3326–3337 | P23–26,P39 / 2 | [F-D1 §15](#fd1-15) |
| P42 | KPI-10 case `(case,item,claim,coverage)` | H:10 K10 cases | KP, BR, W → C, D, E L3343–3352 | P36,P39 / 2 | [F-D1 §15](#fd1-15) |
| P43 | Publication `(s,measure,population,restriction,cause)` | H:3 mức L1–L3, instance VAR | KP, DEC-007 → C §§19–20, D, E | P38–42 / 2–3 | [F-D1 §15](#fd1-15) |
| P44 | Role/output `(role,output,JR)` | H:2×4 = 8 journey | MVP, D L584–591 → A, C, E | P38–43 / 2 | [F-D1 §16](#fd1-16) |
| P45 | IA, wireframe `(page,view,area,flow,region)` | H:7 page, 14 view, 11 area, 10 JF | D §§06–11 → journey, C, E | P44 / 2 | [F-D1 §16](#fd1-16) |
| P46 | Guard `(state,action)` | H:23×13 = 299 tọa độ | D §19 → E L3583–3609, C | P45 / 2 | [F-D1 §16](#fd1-16) |
| P47 | Applicable guard `(state,action,predicate)` | H:178 gồm available, conditional, confirmation | D §19 → state contract, E | P46 / 2 | [F-D1 §16](#fd1-16) |
| P48 | Export/history `(s,selection,permission,output)` | VAR, EX-B đúng phạm vi | D §§20–22 → A, C, E | P43–47 / 2 | [F-D1 §16](#fd1-16) |
| P49 | TX `(TX-id,invariant,boundary)` | H:4 TX, chốt TX3/TX4 cùng snapshot | B §21 → C §22, E §23 | P16–27 / 2 | [F-D1 §17](#fd1-17) |
| P50 | Idempotency/recovery `(ID-case,intent,binding,state)` | H:7 ID cases, IR/RC theo register | C §23 → A, B, D, E | P49 / 2 | [F-D1 §17](#fd1-17) |
| P51 | NFR `(domain,NFR-id)` | H:28 NFR, 9 miền | E §21 → A §14, B, C, D | P02–03,P49–50 / 2 | [F-D1 §17](#fd1-17) |
| P52 | Performance `(metric,workload,role)` | H:22 quan hệ, runtime result UNK | E §22 → workload definition và operation A–D | P51 / 2 | [F-D1 §17](#fd1-17) |
| P53 | Verification level `(VL-id)` | H:15 | E §06.2 → nghĩa vụ thực từ A–D, nguồn nghiệp vụ | P01–52 / 2 | [F-D1 §23](#fd1-23) |
| P54 | Source obligation `(SRC,O)` | H:29 SRC, 18 O, 114 cặp | Nguồn SRC và O → E §§04.1,06.1 | P53 / 2 | [F-D1 §23](#fd1-23) |
| P55 | Handoff `(source,handoff-id,O)` | H:63 record, chiếu 23 cặp `(SRC,O)` | C G/H, D3-H → E §27.1 | P54 / 2–3 | [F-D1 §23](#fd1-23) |
| P56 | GAP obligation `(GAP-E1,O)` | H:14 GAP, 41 liên kết | E §27.2 và nghĩa vụ nguồn → E §06, receiver | P54–55 / 2–3 | [F-D1 §23](#fd1-23) |
| P57 | Historical parent `(family,parent-id)` | H:206, A–F lần lượt 17/26/25/62/51/25 | BU → VA, R, E §09 | P04 / 3 | [F-D1 §18](#fd1-18) |
| P58 | Subcase `(parent,branch,predicate)` | VAR theo BU, không nhân parent | BU → E L802–822, W | P57 / 3 | [F-D1 §18](#fd1-18) |
| P59 | Fixture class `(parent,class,locator)` | H:52 DIRECT, 154 NO_DIRECT | R §6, W → BU, E | P57–58 / 3 | [F-D1 §18](#fd1-18) |
| P60 | UAT–REQ `(parent,REQ)` | H:462 | VA → R → E, tách ba tập | P04,P57 / 3 | [F-D1 §18](#fd1-18) |
| P61 | UAT–scenario `(parent,scenario)` | H:112, bỏ version sau khi giữ nguồn | R, W → E | P59 / 3 | [F-D1 §18](#fd1-18) |
| P62 | UAT–snapshot `(parent,snapshot,role)` | H:119 gồm 71 primary, 48 group | BU, R, W → E §10.7 | P58,P61 / 3 | [F-D1 §18](#fd1-18) |
| P63 | UAT–key `(parent,snapshot,verification-key)` | H:888, chỉ primary hợp lệ | BU, W → E L2501–2578 | P62,P73 / 3 | [F-D1 §20](#fd1-20) |
| P64 | Snapshot `(dataset,scenario,version,scope,C,T)` | H:59 = 1 W + 54 v1 + 4 v2 | W → R §7, C §27, E §10.2 | P21–23 / 3 | [F-D1 §19](#fd1-19) |
| P65 | Predecessor `(current-s,previous-s)` | H:4, cùng scenario | W → R, C, E L2440–2475 | P64 / 3 | [F-D1 §19](#fd1-19) |
| P66 | Active EV `(s,evidence-key)` | H:2.237 | W L65–176 → E §10.2 | P26,P64 / 3 | [F-D1 §19](#fd1-19) |
| P67 | EV locator `(s,evidence-key,locator)` | H:2.282, một item có thể nhiều locator | W → E L1401–1479 | P66 / 3 | [F-D1 §19](#fd1-19) |
| P68 | Claim part `(s,evidence-key,part)` | H:1.006 | W, claim specification → E L1519–1521 | P66 / 3 | [F-D1 §19](#fd1-19) |
| P69 | IN `(s,kind,input-selector)` | H:6.614, gồm tám loại tại AS-C04, đã tính part của P68 | W manifest, projection, operation và claim → E L1401–1415,1519–1530 | P64–P68 / 3 | [F-D1 §19](#fd1-19) |
| P70 | META `(s,evidence-key,field)` | H:24.607, 11 metadata fields mỗi EV | W và source metadata → E L1519 | P66 / 3 | [F-D1 §19](#fd1-19) |
| P71 | USE `(s,evidence-key,part,purpose)` | H:3.068 nghĩa vụ, usage runtime UNK | W, B §23 → C, E L1521 | P68–70 / 3 | [F-D1 §19](#fd1-19) |
| P72 | MEAS `(s,measure,object,attribute)` | H:824 cặp, 2.472 thuộc tính | KP, W → E L1987–2007 | P38–42,P64 / 3 | [F-D1 §19](#fd1-19) |
| P73 | OUT theo hai nhánh của AS-C07, `S01.<group>.<object>.<attribute>` hoặc `Snn.<token>` cho S02–S59 | H:3.120 distinct, gồm 2.334 W và 786 variant | W theo snapshot và bảng chi tiết → E §§10.3–10.7 | P64–P72 / 3 | [F-D1 §19](#fd1-19) |
| P74 | Global expected denominator | UNK, chưa xác định toàn bộ assertion nghiệp vụ | Authority nghiệp vụ, W, GAP → E §10.6 | P66–73 / 3 | [F-D1 §20](#fd1-20) |
| P75 | Representative path `(F-RT-id,step,edge)` | H:4 tuyến | Z02 §12, R §5 → Z04 §13, A–E | P04–43 / 2 | [F-D1 §21](#fd1-21) |
| P76 | Walkthrough/UAT `(F-W,role,FU,output)` | H:6 nhóm, D:12 FU theo PLAN, phiếu trống ở F-D2 §10 | Z02 §16, Z04 §19 → D, E, F-D1 §22 | P44–48,P75 / 3–4 | [F-D1 §22](#fd1-22) |
| P77 | Historical finding/OQ `(ID,status,authority)` | H:4 finding OPEN, 13 OQ OPEN | HU, CHG-030 → A–E | P55–56 / 3 | [F-D1 §23](#fd1-23) |
| P78 | Carry-forward `(namespace,id,obligation)` | H:B6, C3, D3, EC-G12, D:2 CF-F | B, C, D, PO → E, Z05 | P55–56,P77 / 2–3 | [F-D1 §23](#fd1-23) |
| P79 | Custody `(OC-id,entry,evidence,permission)` | H:18 control, chưa kích hoạt | A §15, Z02 §15.3 → E §11 | P64–74 / 3 | [F-D1 §23](#fd1-23) |
| P80 | Acceptance evidence `(level,AC-id,version)` | D:18 F-AC và 7 P4-AC. Cấu trúc D:24 V-F, 24 REV | Z04, CK, PO và căn cứ thiết kế → hồ sơ F.3d, F-D1 §§24–25 và F-D2 §§15–16 | P01–P79 theo AC / 3d căn cứ P4-AC, 4 chỉ mục và AI Verification. Review và quyết định riêng | [F-D1 §25](#fd1-25) |

Các contract F-CT-VC theo O, lấy tuple cả hai chiều. Phản ví dụ là điều phải phát hiện. Khi chạm điều kiện dừng, cô lập cạnh, ghi F-ISS cùng phiên bản và chuyển PO.

| F-CT | Contract | O L | Khóa | Phản ví dụ | Dừng |
| --- | --- | --- | --- | --- | --- |
| VC01 | Architecture | 1012 | `(need,REQ,role,source,component,responsibility,output)`. | Đủ sáu component nhưng C6 tự quyết eligibility thuộc C5. | Boundary mâu thuẫn có thể làm thay đổi Business Rule. |
| VC02 | Interfaces | 1029 | `(J,producer,consumer,intent,input,output,grain,context,response)`. | Đủ 16 J nhưng J13 trả draft như committed snapshot. | Response có khả năng công bố dữ liệu chưa chốt. |
| VC03 | Logical Model | 1046 | `(group,FLD,FM,target,input,ordinal,role,predicate)`. | Giữ 410 cạnh nhưng hoán đổi hai input hoặc bỏ một conditional predicate. | Mapping tạo semantics hoặc eligibility mới. |
| VC04 | Physical Model | 1063 | `(table,column,type,nullable,key,ordered-target,constraint,state)`. | Đủ 110 FK nhưng một FK bỏ `s`, làm cho phép nối vượt snapshot. | Cần thay đổi structural model để đáp ứng contract hiện hành. |
| VC05 | Ingestion và Raw Preservation | 1096 | `(side,export,delivery,receipt,projection,locator,version)`. | Tổng occurrence giữ nguyên nhưng mất P/3 và lặp P/2. | Không thể xác định inventory tương ứng hoặc thiết kế thay đổi raw. |
| VC06 | Data Quality | 1124 | `(subcheck,branch,trigger,object,disposition,verification-case)`. | Đủ 32 nhánh nhưng một nhánh phát hiện lỗi lại tự sửa dữ liệu nguồn. | Giải pháp yêu cầu tạo fixture hoặc tự sửa dữ liệu chưa được duyệt. |
| VC07 | Evidence, Claim và Lineage | 1143 | `(s,document-version,item,claim,input,input_attr,purpose,target,target_attr,edge_no)`. | Số evidence đúng nhưng `g` bị thay bằng nội dung `l` khi cùng EV ID. | Thiếu issuer hoặc authority làm thay đổi kết luận phụ thuộc. |
| VC08 | Matching và Unit | 1167 | `(s,side,occurrence,original,candidate,unit,proof)`. | Hai occurrence giống literal bị gộp vì cùng reference dù thiếu L/X. | Thiếu proof cần thiết để phân xử hoặc nhánh thiết kế tự deduplicate. |
| VC09 | Financial Integrity | 1184 | `(s,pair,basis,currency,direction,item,claim,value,eligibility)`. | Hai item +100 và −100 bị loại vì tổng bằng 0. | Business Rule hoặc proof chưa đủ cho kết luận tiền. |
| VC10 | Timing | 1212 | `(s,pair,event,semantic-I,semantic-P,instant-I,instant-P,precision,authority)`. | Hai cặp có cùng độ lớn nhưng đảo dấu Δt, hoặc so payment time với settlement time thiếu xác nhận semantics. | Thiếu event, timezone/offset hoặc precision đủ để xét ngưỡng. |
| VC11 | Assessment, Classification và Reason | 1238 | `(s,u,dimension,assessment,applicability,DT-step,outcome,basis,reason,site)`. | Một Unit giữ đủ Reason nhưng dùng primary Reason thay outcome basis. | Thiếu quyết định nghiệp vụ hoặc thiết kế xóa ngoại lệ độc lập. |
| VC12 | KPI, Contribution và Publication | 1283 | `(s,report,measure,population,member,role,eligibility,contribution,restriction)`. | Tỷ lệ đúng 6/8 nhưng thiếu một member đủ tư cách và thêm một member khác. | Population, authority hoặc publication policy chưa đủ. |
| VC13 | UI, Export và Historical Read | 1329 | `(role,output,journey,view,region,field,state,action,predicate,K,s)`. | 178 action vẫn khớp tổng nhưng Preview được đổi thành Confirm ở ST08. | UI mở quyền công bố vượt thiết kế hoặc làm mất provenance. |
| VC14 | Transaction, Idempotency và Recovery | 1370 | `(intent,q,payload-binding,d,r,m,g,t,s,previous-s,state)`. | Hai lần giao hợp lệ cùng digest bị nhập thành một receipt hoặc retry chốt snapshot lần hai. | Không chứng minh được atomicity hoặc retry safety ở cấp thiết kế. |
| VC15 | Non-functional Requirements | 1411 | `(NFR,domain,authority,environment,operation,metric,workload,measurement-role)`. | Đủ 22 liên kết nhưng đổi workload reporting thành ingestion, hoặc coi profile bổ sung là target bắt buộc. | Cần target mới chưa được PO duyệt hoặc thiếu điều kiện runtime để đưa ra kết luận. |
| VC16 | Verification, Historical Scope và Handoff | 1432 | `(source,obligation,object,scope,verification-key,receiver,limitation)`. | 3.120 identity khớp digest nhưng đổi `DEFINED_INCONCLUSIVE` thành số 0. | Thiếu nguồn thẩm quyền để xác định expected hoặc mở rộng scope frozen. |

**Đường từ contract đến population** · F2 L2169–2184. Các giới hạn ở cột cuối phản ánh lúc đối F2. Đối tiếp phần lịch sử tại §§18–20, ngoại lệ và custody ở §23, P80 tại §§24–25. F.4 chưa thực hiện phần cần runtime, review cuối hay quyết định PO.

| VC | Population | Kết quả kiểm thực tế | Giới hạn |
| --- | --- | --- | --- |
| VC01 | P01–02,04–08 | Đối nguồn, owner, requirement, decision | P80 chỉ chuyển tiếp |
| VC02 | P03 | Đủ 16 hướng J, 20 step | OBS-01 còn mở |
| VC03 | P09–15 | Đối groups, FLD, FM, dependency, output | OBS-02/03/05 |
| VC04 | P16–20 | Catalog, key, AP, lifecycle | Chưa có runtime constraint enforcement |
| VC05 | P21–23 | Intake và raw access path | Variant inventory để F.3 |
| VC06 | P28–29 | 11/16/32/47 | Direct fixture gap |
| VC07 | P26–27 | Claim, issuer, usage và AP08 | Actual findings còn OPEN |
| VC08 | P24–25 | Identity, competition, Unit | Membership instance VAR |
| VC09 | P35–36 | VND, Fee/J, residual, item | Chưa kiểm numeric driver |
| VC10 | P37 | DEC-005, signed exact và biên | Chưa chạy comparator |
| VC11 | P30–34 | Sáu chiều, MAP, DT, outcome, Reason | Policy OPEN giữ nguyên |
| VC12 | P38–43 | 13 KPI, K08/K10, publication | Assertion reconciliation để F.3 |
| VC13 | P44–48 | JR, IA, 299 guard, EX-B | OBS-04/05, chưa walkthrough |
| VC14 | P49–50 | TX, ID, IR, RC, recovery | Chưa có fault execution |
| VC15 | P51–52 | NFR, workload và PF-C | Runtime và target UNK |
| VC16 | P53–56,75 | VL, SRC–O, handoff, GAP, bốn tuyến | Historical, custody và final gate chưa thực hiện |

[Về mục lục](#muc-luc)

<a id="fd1-06"></a>

## 06. Architecture and Responsibility Validation

A L116–121 ↔ F2 L268–273. Theo receipt đi từ C1 đến C4, theo nội dung đánh giá đi C2→C3, tổng hợp qua C5 rồi hiển thị C6. C4 là writer bền duy nhất. C6 không phán eligibility. Tám đường NV/CV × R/E/T/B xem [F-D1 §16](#fd1-16).

| Thành phần | Trách nhiệm | Đầu vào hoặc giới hạn | Giao tiếp | Ranh giới kiểm |
| --- | --- | --- | --- | --- |
| **C1 · Tiếp nhận** | Sở hữu nội dung gói nhận, receipt thực nhận, byte gốc và bản ghi nhận phiếu. C4 lưu bền. Đối chiếu phía, bản xuất/version, khai báo và lần giao. Giữ nguyên byte CSV, header, thứ tự, ô nguyên văn và vùng lỗi. Định vị record logic, dải vật lý khi cần và trường bị ảnh hưởng. Mỗi mục evidence mang bản, locator, đối tượng, phía, người xác nhận và hiệu lực tại T theo thông tin thực có. Gửi gói sang C4 qua J07. | Đọc khai báo và dữ liệu từ owner. Xác định đã nhận gì, digest gì. Bản vắng vẫn là vắng; byte lỗi được bảo toàn | J01–03/J16 → J07. BDR-01/02/13, DQ-01/02. B đặc tả lưu, C đặc tả ingestion | Không tự xác nhận đủ nghiệp vụ |
| **C2 · DQ và nhận diện** | Sở hữu kết quả đọc contract, sổ occurrence/vùng lỗi, đối chiếu receipt, Source Original, Candidate, Unit và membership. Từ input đã cố định, đối chiếu sổ raw đã gán/chưa gán. Mỗi Candidate thuộc đúng một Unit. Với đối tượng phạm vi riêng, lập Unit từ danh tính đối tượng trên chứng từ và các vị trí nguồn được dẫn. Membership ghi đúng các Candidate thực có, kể cả tập rỗng. | Đọc bundle versioned từ C4. Kiểm H, gốc, nguyên vẹn, cạnh tranh. Giữ người cung cấp, locator, lý do chưa gán. Vùng chưa tách được record giữ biên byte | J08 → J09. BR-A-01–05, DQ-02/04/05. B/C/E | Không tự loại occurrence hoặc ép ghép |
| **C3 · Đánh giá** | Sở hữu sáu đánh giá, khoản và giả thiết còn mở, outcome, basis, reason và từng vị trí. Nhận cả Unit theo Candidate và Unit theo đối tượng phạm vi. Ghi kết quả từng chiều theo miền áp dụng, sau đó chọn một outcome và một basis theo BR-D-03 và thứ tự DT. Reason có căn cứ giữ đúng vị trí phát sinh. | Đọc Unit, quan sát độc lập, raw/evidence tại T. Áp DEC-003/004/005/010. Lưu chiều thiếu hoặc ngoài miền và căn cứ của chiều độc lập | J09 → J10. BR-B/C/D, DQ-03/06/07/08/11. B/C/D/E | Không quyết publication toàn kỳ |
| **C4 · Kho phiên bản và điều phối lần chạy** | Sở hữu định danh lần nhận/lần chạy/snapshot, predecessor, manifest, trạng thái hoàn tất, lưu bền raw/derived và các cạnh lineage do producer cung cấp. Là đầu mối ghi bền vững receipt, raw/evidence, source inventory, request/run/attempt, manifest và snapshot. Giữ quan hệ hai chiều từ receipt tới bản xuất/vị trí, Unit, đánh giá và contribution. Trả kết quả theo đúng request và version. | Đọc yêu cầu run/lookup, giữ version input/config/rule. Kiểm tham chiếu, tính đầy đủ kỹ thuật, quyền hiển thị do C5 trả về. Lỗi giữa chừng giữ raw, attempt và bản hoàn tất trước | J06/07/10/12 vào, J08/11/13 ra. BDR-01/02/13/14/17, DQ-10/11. B/C/E/F | Không thay C3/C5 quyết nghiệp vụ |
| **C5 · KPI và publication** | Sở hữu membership báo cáo, contribution theo đại lượng, coverage, Summary và quyết định công bố theo chỉ tiêu/phạm vi. Nhận đủ sổ nguồn và quần thể Unit, kể cả đối tượng phạm vi riêng. Ghi thành viên đóng góp, thiếu hoặc ngoài miền theo **từng đại lượng**, cùng tử/mẫu, coverage và điều kiện công bố. | Đọc assessment, receipt/inventory và căn cứ scope. Áp DEC-007. Xuất rõ phần đủ/thiếu/ngoài và nguyên nhân hoãn toàn kỳ | J11 → J12. BR-E-01–07, DQ-01/04/09/10/11. B/C/D/E | Không phục hồi dữ kiện L1 còn thiếu |
| **C6 · UI và export tiếng Việt** | Sở hữu lựa chọn ngữ cảnh, cách trình bày và bản xuất có chỉ dẫn nguồn. Cho nhân viên xem trước, xác nhận giao, tra lại receipt sau mất phản hồi và xem nguồn còn thiếu. Hiển thị riêng trạng thái tiếp nhận, lỗi cấu trúc, độ đủ nguồn và phần báo cáo được công bố. Truy vấn hoặc tải lại màn hình chỉ đọc trạng thái đã ghi ở C4. | Đọc đúng version/view, giữ unit/claim/position locator và nhãn công bố. Sai version thì yêu cầu chọn lại. Giá trị bị chặn không được xuất như giá trị chính thức | J04/05/13 vào, J06/14/15/16 ra. REQ-A-03, D-01–04, E-01–04. D/E/F | Không tự tính lại eligibility hoặc mở quyền |

[Về mục lục](#muc-luc)

<a id="fd1-07"></a>

## 07. Interface and Processing Contract Validation

F-CT-Jnn theo A L129–144 và C L310–325. Xác nhận contract trước khi đi từ trigger sang kết quả. Cột P là bước khai báo trên giao diện. K là context. Giữ scope, C, T, version manifest và quyền của người đọc suốt lượt. Sai binding không công bố.

| J | Hướng | Trigger | Điều kiện | Phản hồi | P | A · payload và grain | A · xác nhận |
| --- | --- | --- | --- | --- | --- | --- | --- |
| J01 | Chủ I → C1 | CSV I, khai báo từng export/delivery | Side I, x, version, proof | Giữ byte, báo thiếu khai báo, giao lại cần đối d | 02–03 | CSV, khai báo, receipt I → một lần nhận của một export I trong K | Bản CSV I, định danh bản/version, khai báo và lần giao phía I. Receipt dẫn về đúng bản I. |
| J02 | Chủ P → C1 | CSV P, khai báo từng export/delivery | Side P, x, version, proof | Phân biệt missing và header-only, tra lại receipt | 02–03 | CSV, khai báo, receipt P → một lần nhận của một export P trong K | Bản CSV P và khai báo tương ứng. Inventory giữ riêng trường hợp P vắng. |
| J03 | Chủ phiếu/BA → C1 | Khai báo, document/version/item/claim | Issuer, purpose, effective, available | Nhận từng lời, giữ phần thiếu, bổ sung bằng version riêng | 04 | Phiếu, khai báo phạm vi và hiệu lực → version phiếu × item × lời | Khai báo scope/C, tập nguồn dự kiến, chứng từ theo đối tượng/mục, issuer và hiệu lực. Giữ riêng từng bản và phần chưa xác minh. |
| J04 | Nhân viên → C6 | Preview, xác nhận nhập/lập/xem | Scope, lựa chọn input, intent | Yêu cầu bổ sung context hoặc xác nhận q, refresh chỉ tra | 01,18 | CSV/khai báo/evidence hoặc lựa chọn phiên bản → gói xem trước, xác nhận nhập, yêu cầu lập hoặc xem theo từng request | Mở gói nhập, chọn phía và ngữ cảnh, đính CSV/khai báo/evidence, xem trước, xác nhận giao. Chọn bản đã nhận hoặc yêu cầu đánh giá mới là thao tác riêng. |
| J05 | Chuyên viên → C6 | Chọn Unit, Reason, site, phiên bản | K, s, locator | Trả chi tiết đúng bản hoặc trạng thái không tồn tại | 18–19 | Chọn bản, Unit, reason, vị trí → yêu cầu xem chi tiết | Chọn scope/C/T/version, Unit, reason hoặc vị trí nguồn để rà. |
| J06 | C6 → C4 | Lookup hoặc assessment command | Intake dùng q khi có, assessment dùng binding, K và manifest tương ứng | Trả trạng thái, mở attempt hợp lệ hoặc conflict, không tự giao lại | 01,05,18,20 | Yêu cầu lập, đọc lại hoặc drill-down → run/lookup có K và input manifest | Tra inventory, request, receipt, snapshot hoặc drill-down. Lệnh đánh giá mang request đã xác nhận và manifest được chọn. |
| J07 | C1 → C4 | Gói raw/evidence và inventory | q/e, proof, artifact, d nếu đủ | Receipt hoặc tình trạng chờ, replay đối byte và proof | 02–04 | Gói nhận và phiếu → R/E, receipt và inventory theo phía/export/lần nhận | Ghi nguyên gói nhận và kết quả kiểm tiếp nhận theo request/lần giao. Trả receipt đã ghi, lỗi có locator hoặc trạng thái cần tra lại. |
| J08 | C4 → C2 | Manifest input cùng generation | m,g,t,s, membership 15–17/42/44 | Bộ input hoặc dừng khi binding gãy, m giữ nguyên qua retry | 05–07 | Input manifest đã chọn → bộ R/E và nguồn dự kiến/thực nhận của K | Manifest đã cố định, bản/lần nhận, raw, evidence, inventory và ngữ cảnh của run. Nguồn thiếu đi cùng khai báo nguồn dự kiến. |
| J09 | C2 → C3 | Ledger, Candidate, Unit, raw hold | s, v,o,k,u, scope, proof | Chuyển cả phần thiếu và cạnh tranh, không mất vị trí | 08–11 | Ledger DQ, gốc, Candidate, Unit, item refs → membership, điều kiện so, raw chưa gán, vùng lỗi của K | Sổ raw, Candidate, Unit/membership và căn cứ. Với Scope Unit, truyền danh tính đối tượng, tập Candidate thực có, locator raw, mục chứng từ và tình trạng phạm vi. |
| J10 | C3 → C4 | Gói assessment và ledger cùng s | Đúng generation, đủ dependency tương ứng | Draft có thể đối chiếu hoặc attempt lỗi, chưa publish | 11–13 | Unit/ledger × chiều, khoản, outcome/basis, reason × vị trí → assessment version có L | Đánh giá từng chiều, outcome/basis, DT, reason/vị trí và evidence theo Unit/snapshot. Phân biệt lỗi raw quan sát được với phép so ngoài miền. |
| J11 | C4 → C5 | Assessment, scope, source coverage, predecessor | K,s,m, dữ kiện J10 nhất quán | Bộ input báo cáo hoặc dừng nếu generation thiếu kỹ thuật | 14 | Assessment, inventory, receipt, phiếu scope và tiền nhiệm → tập đầu vào báo cáo cùng K | Sổ nguồn, sổ raw, toàn bộ Ω với I/Q/O, tập reason, phần thiếu/ngoài và scope/C/T/version của cùng lần đánh giá. |
| J12 | C5 → C4 | Member, cause, measure, restriction | Đúng s và grain | Gói metric đủ để TX4 hoặc lỗi, không chốt riêng | 15–17 | Contribution và lý do đủ/thiếu/ngoài → Summary, coverage, quyết định publication theo bản × đại lượng | Trả contribution theo grain của từng đại lượng, coverage và quyết định công bố. Retry cùng run giữ một bộ contribution trong snapshot chốt. |
| J13 | C4 → C6 | Status hoặc view | Tra intake bằng identity có thực, tra K/s committed và permission cho kết quả | Trả bản được phép, trạng thái lỗi hoặc withheld, replay read-only | 17–18,20 | Run/lookup, view đã chốt và quyền publication → kết quả, lý do, trace R/E/L tại K | Trạng thái bền vững của request/attempt, receipt, lỗi, inventory hoặc bản kết quả được phép xem cùng giới hạn công bố. |
| J14 | C6 → Nhân viên | Results, Summary, Trace và export | View cùng s, quyền công bố | Giữ nhãn, coverage và version, chặn export sai bản | 19 | View theo K → Results, Summary và trace theo khoản/Unit/chỉ tiêu, gồm bản export phù hợp | Xác nhận/lỗi theo request, nguồn đã nhận/còn thiếu, kết quả và bốn đầu ra theo đúng version. |
| J15 | C6 → Chuyên viên | Exception List, basis, vị trí, phiếu, Trace | K,s,u,site | Giữ primary/additional, câu hỏi và hạn chế khi xuất | 19 | View theo K → Exception List, vị trí, basis, phiếu và trace | Danh sách rà, outcome/basis, reason, vị trí raw/phiếu và đường quay về snapshot. |
| J16 | C6 → C1 | Gói nhập đã xác nhận | q, binding, identity lần giao | Chuyển đúng payload, thiếu căn cứ giữ chờ, không tạo d mới vì rerun | 01–02 | Một gói được nhân viên xác nhận → một yêu cầu tiếp nhận ràng buộc payload và định danh lần giao | Gửi gói đã xác nhận cùng request ID, tham chiếu lần giao, phía, CSV nguyên gốc, khai báo, evidence và ngữ cảnh. Trả kết quả J07 cho đúng request, gồm lỗi tiếp nhận hoặc receipt và trạng thái DQ. |

Chiều ngược theo C L270–289. Bước Pnn có thể đọc lại hoặc tham chiếu contract mà không gọi mới.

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

F2-OBS-01 · 37 cặp theo J, 46 theo bước, giao 32. Không đối xứng ở 19 cặp dưới đây. Phải đọc theo loại quan hệ, không thêm lời gọi để ép bằng nhau.

| Phía riêng | J | Bước | Diễn giải tại bước |
| --- | --- | --- | --- |
| J khai báo | J01 | P03 | CSV có technical r, byte và revision |
| J khai báo | J02 | P03 | CSV có technical r, byte và revision |
| J khai báo | J04 | P18 | Lookup hoặc committed response đúng K/s |
| J khai báo | J05 | P18 | Lookup hoặc committed response đúng K/s |
| J khai báo | J05 | P19 | Người dùng xem/xuất view đã cấp quyền |
| Bước dùng hoặc tham chiếu | J03 | P02 | Gói đã xác nhận, từng payload/part |
| Bước dùng hoặc tham chiếu | J05 | P01 | Người dùng chọn nhập/lập/xem, một intent có context |
| Bước dùng hoặc tham chiếu | J07 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J08 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J09 | P07 | Record biết biên, G/L/X/H và proof theo phía |
| Bước dùng hoặc tham chiếu | J09 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J10 | P10 | Raw/claim đã ghim, từng trường, event hoặc khoản |
| Bước dùng hoặc tham chiếu | J10 | P17 | J10–12 đầy đủ trong cùng generation |
| Bước dùng hoặc tham chiếu | J10 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J11 | P15 | Population xác định và từng member có grain |
| Bước dùng hoặc tham chiếu | J11 | P17 | J10–12 đầy đủ trong cùng generation |
| Bước dùng hoặc tham chiếu | J11 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J12 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |
| Bước dùng hoặc tham chiếu | J16 | P20 | Replay, lỗi, evidence mới hoặc assessment mới |

[Về mục lục](#muc-luc)

<a id="fd1-08"></a>

## 08. REQ–BR–BDR Traceability

Mỗi danh sách là bảng cạnh nén, không nối chéo những danh sách độc lập. F-TR-(loại,nguồn,đích,ordinal) định hướng trái sang phải. Mỗi phần tử một lần mỗi vị trí, ordinal từ 1 cho input, còn lại không thứ tự. Tra ngược bằng ID đích + loại, giữ mọi nguồn. Locus mặc định là dòng đầu dải + thứ tự dòng − 1, phiên bản theo §04. ID rút gọn kế thừa prefix của cột, range gồm hai đầu. T/G trên BR–BDR khác mã T đầu ra.

Context theo snapshot §19, predicate và grain tại dòng FM hoặc contract. Authority từ R/BR/BD và quyết định §03, owner tại §07/09. Đối V-F06–08 và §18–22 theo tuple. Cạnh hiện diện chỉ xác nhận thiết kế, nhánh thiếu và chênh lệch ở §23 giữ giới hạn. Ví dụ REQ-A-01 → BR-A-03 → BDR-01 → FM-A-01 → FLD-I-001. Đảo từ 08.literal qua mapping và đúng vị trí đầu vào, tránh suy từ nhãn.

R L19–38 ↔ C L1697–1716. REQ → BR và output. Đảo qua cột REQ ở bảng BR.

| REQ | Nhu cầu | BR | Output | Nguồn |
| --- | --- | --- | --- | --- |
| REQ-A-01 | Nhận diện cặp đủ căn cứ | A01–03 | R | RTM 19 · C1O 376 |
| REQ-A-02 | Xác minh phía thiếu, nhóm và lặp | A02–05 | E | RTM 20 · C1O 377 |
| REQ-A-03 | Truy từng lần xuất và vị trí | A01–05 | T | RTM 21 · C1O 378 |
| REQ-A-04 | Đếm số lần xuất và ứng viên riêng | A03–05 | B | RTM 22 · C1O 379 |
| REQ-B-01 | Xác định tiền có thể so | B01–02 | R | RTM 23 · C1O 380 |
| REQ-B-02 | Chênh lệch và điều kiện biên | B02–03 | RB | RTM 24 · C1O 381 |
| REQ-B-03 | Phân biệt phí, điều chỉnh và phần mở | B04–05 | E | RTM 25 · C1O 382 |
| REQ-B-04 | Tái lập phép tính từ tiền gốc | B01–05 | TB | RTM 26 · C1O 383 |
| REQ-C-01 | Xác định cặp và hai mốc hợp lệ | C01–02 | R | RTM 27 · C1O 384 |
| REQ-C-02 | Rà hướng, độ trễ và biên | C03 | E | RTM 28 · C1O 385 |
| REQ-C-03 | Truy mốc gốc và lý do giữ mở | C01–04 | T | RTM 29 · C1O 386 |
| REQ-C-04 | Ngày nghiệp vụ và kỳ đối soát | C04 | B | RTM 30 · C1O 387 |
| REQ-D-01 | Raw status, trạng thái tại T và basis | D01,D03 | R | RTM 31 · C1O 388 |
| REQ-D-02 | Reason, tier, vị trí và tranh chấp | D02,D04,D05 | E | RTM 32 · C1O 389 |
| REQ-D-03 | Truy Unit, chứng từ, DT và assessment | D01–05 | T | RTM 33 · C1O 390 |
| REQ-D-04 | Phạm vi, outcome và Reason cho tổng hợp | D02–05 | B | RTM 34 · C1O 391 |
| REQ-E-01 | Phân bố, tỷ lệ, phiên bản và quần thể | E01,E02,E06,E07 | RB | RTM 35 · C1O 392 |
| REQ-E-02 | Số Unit và vị trí từng Reason | E03 | EB | RTM 36 · C1O 393 |
| REQ-E-03 | Tổng tiền, chứng từ, Timing và coverage | E04,E05,E07 | TB | RTM 37 · C1O 394 |
| REQ-E-04 | Tái lập kỳ và thay đổi phân hoạch | E01,E06,E07 | RETB | RTM 38 · C1O 395 |

R L46–71 ↔ C L1720–1745. 59 REQ–BR. Đọc riêng 77 T và 2 G. BR-B-04 giữ T đến BDR-05/06/07/13 theo CF-004F-01.

| BR | REQ | T | G | FM và bước | Xử lý | Nhánh loại trừ hay giữ mở |
| --- | --- | --- | --- | --- | --- | --- |
| BR-A-01 | REQ-A-01, REQ-A-03 | 03/11 | — | A02/04/09/28, P09 | H và reference → liên kết đủ điều kiện | Thiếu H hay cạnh tranh, không ghép |
| BR-A-02 | REQ-A-01, REQ-A-02, REQ-A-03 | 03/10/11 | — | A27/28/30, P08–09 | Candidate inventory → nhóm hoặc phía thiếu | Không kết luận thiếu đối tác nếu chưa xác minh phạm vi |
| BR-A-03 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04 | 01/02/12 | — | A01/03/05/06/10/22–27, P03/07–08 | G/L và raw → nhập lại nguyên vẹn | Thiếu G/L giữ từng lần, chưa tính chung |
| BR-A-04 | REQ-A-02, REQ-A-03, REQ-A-04 | 04/12 | — | A11/26, P07–08 | X → trùng thật hoặc độc lập | Thiếu X giữ nghi vấn, không xóa |
| BR-A-05 | REQ-A-02, REQ-A-03, REQ-A-04 | 02/12/13 | — | A07/10/22–26,D04, P07–11 | Giả thuyết chưa phân xử → giữ mở | Nhiều giả thuyết giữ bản và chặn đại diện |
| BR-B-01 | REQ-B-01, REQ-B-04 | 04/05/11 | — | B01–06/09, P10–11 | Validated amount và M → eligibility | Thiếu M hoặc sai trường giữ mở theo vị trí |
| BR-B-02 | REQ-B-01, REQ-B-02, REQ-B-04 | 05 | — | B09/10, P11 | I/P → Δ,d | Không sinh Δ,d khi thiếu cặp hoặc miền |
| BR-B-03 | REQ-B-02, REQ-B-04 | 05/14 | — | B09, P11 | Δ,d → exact threshold | Không so ngưỡng trên số chưa xác nhận |
| BR-B-04 | REQ-B-03, REQ-B-04 | 05/06/07/13 | — | A13/14,B07/08/11–14, P10–11 | Item và M/F/J → bridge | Thiếu khoản giữ phần đủ, mở r |
| BR-B-05 | REQ-B-03, REQ-B-04 | 06/07/13/14 | — | B13/14/16,D04, P11 | Evidence và residual → classification | Conflict rút căn cứ phụ thuộc, xét lại classification |
| BR-C-01 | REQ-C-01, REQ-C-03 | 04/08/11 | — | C03/05, P10–11 | Cặp và event → eligibility | Khác event không so cửa sổ |
| BR-C-02 | REQ-C-01, REQ-C-03 | 08/13 | — | A12,C01–03/05, P10–11 | Raw và zone → instant | Thiếu offset/quy ước không tạo instant |
| BR-C-03 | REQ-C-02, REQ-C-03 | 08/14 | — | C05/06,D04, P11 | Δt → threshold | Thiếu precision không kết luận T_OUT |
| BR-C-04 | REQ-C-03, REQ-C-04 | 08/17 | — | C04,E18, P10/14 | Instant và declaration → ngày riêng và C | Không ép hai ngày trùng hay đổi kỳ |
| BR-D-01 | REQ-D-01, REQ-D-03 | 04/09/13 | — | A15–17,D01–04, P10–11 | Status evidence → mapping và compatibility | Thiếu phiên bản nghĩa giữ UNKNOWN |
| BR-D-02 | REQ-D-02, REQ-D-03, REQ-D-04 | 13/14/16 | — | A08/17,D04/08/09, P11–13 | Assessment signals → Reason candidates | Chưa đủ trigger không tạo mã |
| BR-D-03 | REQ-D-01, REQ-D-03, REQ-D-04 | 09/10/14/15 | — | A29,D05–07, P12 | Scope và sáu chiều → DT/outcome/basis | Scope chưa rõ giữ Uq, gap theo fallback |
| BR-D-04 | REQ-D-02, REQ-D-03, REQ-D-04 | 15/16 | — | D08–11, P13 | Code/site → primary/additional | Không có mã thì không ép primary, thiếu site giữ V mở |
| BR-D-05 | REQ-D-02, REQ-D-03, REQ-D-04 | 01/11/13/14/15/16 | — | A06/19/21/27–31,D07–12, P06–19 | Ledger và căn cứ → trace/review | Thiếu evidence ghi câu hỏi, đứt lineage bắt buộc chặn seal |
| BR-E-01 | REQ-E-01, REQ-E-04 | 10/11/15/17/18 | — | A29,E01/03/05/10, P14 | Unit và scope → population | Thiếu phân hoạch giữ mở toàn kỳ |
| BR-E-02 | REQ-E-01 | 15/18 | 17 | E02/06–10, P14–16 | Outcome → tỷ lệ đúng mẫu | Mẫu 0 để tỷ lệ chưa xác định |
| BR-E-03 | REQ-E-02 | 15/16/18 | — | D09/10,E02/03/09/11, P13–15 | Reason/site → P/A/V | Alias chưa rõ hạn chế V, giữ cả citation |
| BR-E-04 | REQ-E-03 | 05/06/07/13/18 | — | B05/07/08/15,E03/12–15, P15 | Member và money → tổng đúng grain | Không cộng khoản hoặc bản chưa phân xử |
| BR-E-05 | REQ-E-03 | 08/14/18 | — | E03/16, P15 | Cặp Timing → count và thống kê | H rỗng không tính thống kê |
| BR-E-06 | REQ-E-01, REQ-E-04 | 10/14/17 | — | A18/20/21/31,E01/04/18–21, P05/14–18 | K và version → báo cáo, predecessor | Thiếu nguồn hoặc scope chồng chưa rõ giữ báo cáo riêng |
| BR-E-07 | REQ-E-01, REQ-E-03, REQ-E-04 | 17/18 | 13 | E03/04/17, P15–19 | Member và DQ → coverage, restriction | Chưa biết cardinality không suy coverage, hoãn chỉ tiêu |

R L75–92,119–136 ↔ C L1749–1766. BDR → FM là allocation.

| BDR | Nghiệp vụ | T ngược | G ngược | Output | FM theo RTM | Locator |
| --- | --- | --- | --- | --- | --- | --- |
| BDR-01 | Danh tính nguồn | BR-A-03, BR-D-05 | — | RTB | FM-A-01, FM-A-03, FM-A-05, FM-A-06, FM-A-22, FM-A-23, FM-A-26, FM-A-27, FM-A-31 | HAND 11 · RTM 75,119 |
| BDR-02 | Lần xuất hiện | BR-A-03, BR-A-05 | — | RETB | FM-A-05, FM-A-06, FM-A-07, FM-A-10, FM-A-22, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-A-31 | HAND 12 · RTM 76,120 |
| BDR-03 | Reference | BR-A-01, BR-A-02 | — | RET | FM-A-02, FM-A-04, FM-A-09, FM-A-28, FM-A-30 | HAND 13 · RTM 77,121 |
| BDR-04 | Sự kiện | BR-A-04, BR-B-01, BR-C-01, BR-D-01 | — | RET | FM-A-11, FM-A-12, FM-B-06, FM-B-09, FM-C-03, FM-C-05, FM-D-03 | HAND 14 · RTM 78,122 |
| BDR-05 | Số tiền | BR-B-01, BR-B-02, BR-B-03, BR-B-04, BR-E-04 | — | RETB | FM-B-01, FM-B-02, FM-B-03, FM-B-04, FM-A-12, FM-B-05, FM-B-06, FM-B-07, FM-B-09, FM-B-10, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-E-03, FM-E-12, FM-E-13, FM-E-15 | HAND 15 · RTM 79,123 |
| BDR-06 | Phí | BR-B-04, BR-B-05, BR-E-04 | — | RETB | FM-A-13, FM-B-07, FM-B-13, FM-B-14, FM-B-16, FM-E-03, FM-E-14, FM-E-15 | HAND 16 · RTM 80,124 |
| BDR-07 | Điều chỉnh | BR-B-04, BR-B-05, BR-E-04 | — | RETB | FM-A-14, FM-B-08, FM-B-13, FM-B-14, FM-B-16, FM-E-03, FM-E-14, FM-E-15 | HAND 17 · RTM 81,125 |
| BDR-08 | Thời gian | BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 | — | RETB | FM-C-01, FM-C-02, FM-A-12, FM-C-03, FM-C-04, FM-C-05, FM-C-06, FM-E-03, FM-E-16 | HAND 18 · RTM 82,126 |
| BDR-09 | Trạng thái nguồn | BR-D-01, BR-D-03 | — | RET | FM-D-01, FM-D-02, FM-A-15, FM-A-16, FM-A-17, FM-D-03, FM-D-04, FM-D-05 | HAND 19 · RTM 83,127 |
| BDR-10 | Phạm vi | BR-A-02, BR-D-03, BR-E-01, BR-E-06 | — | RETB | FM-A-18, FM-A-20, FM-A-27, FM-A-28, FM-A-29, FM-A-30, FM-D-05, FM-E-01, FM-E-04, FM-E-05, FM-E-10, FM-E-21 | HAND 20 · RTM 84,128 |
| BDR-11 | Quan hệ ghép | BR-A-01, BR-A-02, BR-B-01, BR-C-01, BR-D-05, BR-E-01 | — | RETB | FM-A-27, FM-A-28, FM-A-30, FM-B-09, FM-C-05, FM-E-05, FM-A-31 | HAND 21 · RTM 85,129 |
| BDR-12 | Phân loại lặp | BR-A-03, BR-A-04, BR-A-05 | — | RETB | FM-A-10, FM-A-11, FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-A-26 | HAND 22 · RTM 86,130 |
| BDR-13 | Bằng chứng | BR-A-05, BR-B-04, BR-B-05, BR-C-02, BR-D-01, BR-D-02, BR-D-05, BR-E-04 | BR-E-07 | RETB | FM-A-07, FM-A-08, FM-A-10, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-19, FM-A-22, FM-A-24, FM-B-07, FM-B-08, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-B-16, FM-C-03, FM-D-03, FM-D-04, FM-D-08, FM-D-12, FM-E-03, FM-E-12, FM-E-14, FM-E-15 | HAND 23 · RTM 87,131 |
| BDR-14 | Lần đánh giá | BR-B-03, BR-B-05, BR-C-03, BR-D-02, BR-D-03, BR-D-05, BR-E-05, BR-E-06 | — | RETB | FM-A-21, FM-B-09, FM-B-16, FM-C-05, FM-C-06, FM-D-04, FM-D-05, FM-D-07, FM-D-09, FM-E-01, FM-E-03, FM-E-04, FM-E-16, FM-E-19, FM-E-20, FM-A-31 | HAND 24 · RTM 88,132 |
| BDR-15 | Đơn vị và kết quả | BR-D-03, BR-D-04, BR-D-05, BR-E-01, BR-E-02, BR-E-03 | — | RETB | FM-A-28, FM-A-29, FM-D-05, FM-D-06, FM-D-07, FM-D-08, FM-D-09, FM-D-10, FM-D-11, FM-D-12, FM-E-01, FM-E-02, FM-E-03, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11 | HAND 25 · RTM 89,133 |
| BDR-16 | Lý do ngoại lệ | BR-D-02, BR-D-04, BR-D-05, BR-E-03 | — | RETB | FM-A-19, FM-D-04, FM-D-08, FM-D-09, FM-D-10, FM-D-11, FM-D-12, FM-E-02, FM-E-03, FM-E-09, FM-E-11 | HAND 26 · RTM 90,134 |
| BDR-17 | Báo cáo | BR-C-04, BR-E-01, BR-E-06, BR-E-07 | BR-E-02 | TB | FM-A-18, FM-A-20, FM-A-21, FM-C-04, FM-E-01, FM-E-03, FM-E-04, FM-E-05, FM-E-17, FM-E-18, FM-E-19, FM-E-20, FM-E-21, FM-A-31 | HAND 27 · RTM 91,135 |
| BDR-18 | Chỉ tiêu | BR-E-01, BR-E-02, BR-E-03, BR-E-04, BR-E-05, BR-E-07 | — | TB | FM-B-15, FM-D-09, FM-D-10, FM-E-01, FM-E-02, FM-E-03, FM-E-04, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 | HAND 28 · RTM 92,136 |

[Về mục lục](#muc-luc)

<a id="fd1-09"></a>

## 09. Logical Group, Field and Mapping Traceability

R L100–113 chỉ dẫn trường đại diện. B L1072–1085 ↔ C L1774–1787 xác định 150 cạnh thuộc nhóm của 86 field. Một field có thể ở nhiều nhóm. Đảo FLD → nhóm để xác định grain rồi mới xét bằng chứng.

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

86 mapping tại C L1795–1880 ↔ R L144–229. Cột input tách theo dấu phẩy đúng thứ tự để có 410 cạnh input → FM, kể cả dependency nhiều bước. Cột cuối là citation BR → BDR cho từng FM, không thay thế allocation hoặc processing use. Lặp ngược trên từng FLD tới source, evidence hoặc input context được khai báo. Loại G giữ riêng.

| FM | Target | Input theo ordinal | Grain đích và điều kiện | Phép sinh · bước và owner | Thiếu hoặc lỗi | Cột chính theo B | Locator dòng | Functional · R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FM-A-01 | FLD-I-001 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · lưu trạng thái ô ở mọi occurrence | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | 08.literal | FM 125 · DD 31 · RTM 144 · B 1127 · C2O 907 | A-03→01 (T) |
| FM-A-02 | FLD-I-002 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · có giá trị mới xét ghép | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | 08.literal | FM 126 · DD 32 · RTM 145 · B 1128 · C2O 907 | A-01→03 (T) |
| FM-A-03 | FLD-P-001 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · lưu trạng thái ô ở mọi occurrence | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | 08.literal | FM 127 · DD 42 · RTM 146 · B 1129 · C2O 907 | A-03→01 (T) |
| FM-A-04 | FLD-P-002 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · có giá trị mới xét ghép | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | 08.literal | FM 128 · DD 43 · RTM 147 · B 1130 · C2O 907 | A-01→03 (T) |
| FM-A-05 | FLD-SRC-001 | SRC-EXPORT.label | mỗi phía × bản xuất/lần nhận · 1:1 · Mỗi lần nhận | Export, position, record và byte lineage · 02–06 C1/C2 | Thiếu version giữ bản riêng, chưa hợp nhất | 03.x, 04.d, 07.r, 44.r | FM 129 · DD 53 · RTM 148 · B 1131 · C2O 908 | A-03→01/02 (T), A-05→02 (T) |
| FM-A-06 | FLD-SRC-002 | FLD-SRC-001, SRC-EXPORT.position | bản xuất × vị trí logic · 1:1 mỗi vị trí · Mỗi occurrence hoặc vùng lỗi chưa tách được | Export, position, record và byte lineage · 02–06 C1/C2 | Giữ vùng raw chưa diễn giải, tạm dừng phần không xác định | 08.locator, 43.j | FM 130 · DD 54 · RTM 149 · B 1132 · C2O 908 | A-03→01/02 (T), D-05→01 (T) |
| FM-A-07 | FLD-SRC-003 | FLD-SRC-002, SRC-EXPORT.record | bản xuất × vị trí/vùng raw · 1:1 mỗi vị trí · Mọi vị trí nhận được | Export, position, record và byte lineage · 02–06 C1/C2 | Dấu vết lỗi giữ riêng, chưa tự điền hoặc sửa | 01.bytes, 08.v | FM 131 · DD 55 · RTM 150 · B 1133 · C2O 908 | A-05→02/13 (T) |
| FM-A-08 | FLD-EV-001 | EV-DOC.locator | bản phiếu × mục xác nhận · 1 mục nguồn:1 mục chứng từ · 1:1 mỗi bản/mục khi dùng · Mỗi phiếu đã nhận | Document/version và locator · 04 C1 | Chưa rõ hiệu lực: giữ phiếu, không tự lấy bản mới nhất | 10.ev, 11.ei, 12.c | FM 132 · DD 65 · RTM 151 · B 1134 · C2O 909 | D-02→13 (T) |
| FM-A-09 | FLD-EV-002 | FLD-EV-001, EV-H.system_scope | mục phiếu H × phạm vi · 1 mục nguồn:1 mục chứng từ · 1:n ứng viên trong phạm vi khi dùng · Khi so reference | H, L/G và X theo từng item · 04,07–09 C1/C2 | Thiếu H giữ dòng/nhóm mở | 12.c, 34.input_attr (H) | FM 133 · DD 66 · RTM 152 · B 1135 · C2O 910 | A-01→03 (T) |
| FM-A-10 | FLD-EV-003 | FLD-EV-001, EV-L.original_occurrences | mục L × gốc/lần xuất được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n lần xuất khi dùng · Khi chứng minh cùng gốc/gộp | H, L/G và X theo từng item · 04,07–09 C1/C2 | Thiếu L giữ nghi vấn · raw đổi không được gộp | 12.c, 34.input_attr (L/G) | FM 134 · DD 67 · RTM 153 · B 1136 · C2O 910 | A-03→02/12 (T), A-05→02/12/13 (T) |
| FM-A-11 | FLD-EV-004 | FLD-EV-001, EV-X.event_finding | mục X × sự kiện được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n ghi nhận khi dùng · Khi phân biệt lặp | H, L/G và X theo từng item · 04,07–09 C1/C2 | Chưa rõ giữ ứng viên riêng | 12.c, 34.input_attr (X) | FM 135 · DD 68 · RTM 154 · B 1137 · C2O 910 | A-04→04/12 (T) |
| FM-A-12 | FLD-EV-005 | FLD-EV-001, EV-M.semantics | mục M × đối tượng/phép so · 1 mục nguồn:1 mục chứng từ · 1:n mục/phép so khi dùng · Khi dùng một phép so phụ thuộc M | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Không suy từ tên nguồn, giữ phần chưa rõ | 12.c, 34.input_attr (M) | FM 136 · DD 69 · RTM 155 · B 1138 · C2O 911 | B-01→04/05 (T), C-02→08/13 (T) |
| FM-A-13 | FLD-EV-006 | FLD-EV-001, EV-F.item_amount | mục F × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng · Khi cần phí làm cầu nối | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Tranh chấp giữ mọi phiếu, rút khoản phụ thuộc | 12.c, 28.f, 34.input_attr (F) | FM 137 · DD 70 · RTM 156 · B 1139 · C2O 911 | B-04→06/13 (T) |
| FM-A-14 | FLD-EV-007 | FLD-EV-001, EV-J.item_signed | mục J × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng · Khi cần J làm cầu nối | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Thiếu khác J0 có xác nhận | 12.c, 28.f, 34.input_attr (J) | FM 138 · DD 71 · RTM 157 · B 1140 · C2O 911 | B-04→07/13 (T) |
| FM-A-15 | FLD-EV-008 | FLD-EV-001, EV-SI.meaning_validity | S-I × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence I khi dùng · Khi ánh xạ trạng thái I | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Thiếu/xung đột → UNKNOWN | 12.c, 17.c, 34.input_attr (S-I) | FM 139 · DD 72 · RTM 158 · B 1141 · C2O 912 | D-01→09/13 (T) |
| FM-A-16 | FLD-EV-009 | FLD-EV-001, EV-SP.meaning_validity | S-P × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence P khi dùng · Khi ánh xạ trạng thái P | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Thiếu/xung đột → UNKNOWN | 12.c, 17.c, 34.input_attr (S-P) | FM 140 · DD 73 · RTM 159 · B 1142 · C2O 912 | D-01→09/13 (T) |
| FM-A-17 | FLD-EV-010 | FLD-EV-001, EV-B.event_at_T | phiếu B × sự kiện/cặp tại T · 1 mục nguồn:1 mục chứng từ · n:1 cặp/T khi dùng · Khi nhánh trạng thái cần xác nhận bổ sung | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Hai nhãn khác chữ chưa đủ kết luận S_DIFF | 12.c, 17.c, 34.input_attr (B) | FM 141 · DD 74 · RTM 160 · B 1143 · C2O 912 | D-01→09/13 (T), D-02→13 (T) |
| FM-A-18 | FLD-EV-011 | FLD-EV-001, EV-SCOPE.declaration | bản khai × đối tượng/phạm vi · 1 mục nguồn:1 mục chứng từ · n:1 scope/bản khi dùng · Mọi báo cáo/lần đánh giá | Scope và observation review · 04–05,13 C1/C3 | Thiếu nguồn chỉ báo phần nhận · thiếu kỳ giữ chưa phân kỳ | 02.p, 40.expectation, 12.c | FM 142 · DD 75 · RTM 161 · B 1144 · C2O 913 | E-06→10/17 (T) |
| FM-A-19 | FLD-EV-012 | FLD-EV-001, EV-REVIEW.observation | mục phiếu rà × đơn vị · 1 mục nguồn:1 mục chứng từ · n:1 đơn vị/lần rà khi dùng · Khi có việc cần rà | Scope và observation review · 04–05,13 C1/C3 | Chưa có kết quả xử lý thì giữ mở | 12.c, 41.n | FM 143 · DD 76 · RTM 162 · B 1145 · C2O 913 | D-05→13/16 (T) |
| FM-A-20 | FLD-A-001 | FLD-EV-011, FLD-SRC-001 | phạm vi × bản đánh giá tại T · n:1 · Mỗi lần rà | Context và assessment version · 05 C4 | Thiếu nguồn chặn số toàn kỳ, giữ phạm vi quan sát | 02.p, 02.scope_root, 15.slot | FM 144 · DD 82 · RTM 163 · B 1146 · C2O 914 | E-06→10/17 (T) |
| FM-A-21 | FLD-A-002 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | phạm vi × bản đánh giá tại T · n:1 mỗi lần đánh giá · Mọi đơn vị và phép tính | Cố định A-002 sau khi ghim input thứ tám FLD-E-005 · 05/TX2 C4 | Giữ từng bản nếu không chứng minh được quan hệ thành viên | 20.s, 14.m, 18.g | FM 145 · DD 83 · RTM 164 · B 1147 · C2O 914 | E-06→14/17 (T), D-05→14 (T) |
| FM-A-22 | FLD-A-003 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 | occurrence × snapshot · n:1 kết luận/vị trí · Mỗi occurrence được rà | Identity, gốc, giả thuyết, integrity · 07 C2 | Thiếu gốc không tự loại ứng viên | 25.identity_state | FM 146 · DD 89 · RTM 165 · B 1148 · C2O 915 | A-03→01/02/12 (T), A-05→02/12/13 (T) |
| FM-A-23 | FLD-A-004 | FLD-A-003, FLD-EV-003, FLD-SRC-003 | mỗi occurrence tại snapshot · 0..1 gốc/occurrence · Khi identity đã xác minh | Identity, gốc, giả thuyết, integrity · 07 C2 | Để trống liên kết xác nhận khi chưa rõ hoặc còn tranh chấp | 25.o, 21.o | FM 147 · DD 90 · RTM 166 · B 1149 · C2O 915 | A-03→01/12 (T) |
| FM-A-24 | FLD-A-005 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 | occurrence × snapshot · 0..n giả thuyết/occurrence · Khi danh tính còn mở/đổi | Identity, gốc, giả thuyết, integrity · 07 C2 | Không có gốc giả định thì lưu câu hỏi, vị trí và thiếu gì | 25.duplicate_state, 12.c, 34.state, 35.issue | FM 148 · DD 91 · RTM 167 · B 1150 · C2O 915 | A-05→02/12/13 (T) |
| FM-A-25 | FLD-A-006 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 | các lần xuất đối chiếu theo gốc tại T · n:1 đánh giá theo nhóm gốc · Khi xét gộp | Identity, gốc, giả thuyết, integrity · 07 C2 | Dù cùng gốc vẫn giữ các bản thay đổi hoặc chưa phân giải | 25.integrity_state | FM 149 · DD 92 · RTM 168 · B 1151 · C2O 915 | A-03→02/12 (T), A-05→02/12 (T) |
| FM-A-26 | FLD-A-007 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 | ứng viên một phía trong scope/snapshot · n:1 hoặc 1:1 · Occurrence thuộc tập ứng viên | Candidate, assignment, Unit · 08–09 C2 | Ghi rõ căn cứ chưa gán cho phần còn lại · không gộp theo mã, tiền hay thứ tự | 24.k, 25.k | FM 150 · DD 98 · RTM 169 · B 1152 · C2O 916 | A-03→01/02/12 (T), A-04→12 (T), A-05→02/12 (T) |
| FM-A-27 | FLD-A-008 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 | occurrence × snapshot · 1:0..1 tại T · Mọi occurrence kể cả chưa gán | Candidate, assignment, Unit · 08–09 C2 | Không rõ gốc vẫn giữ riêng nếu đã là ứng viên · thiếu lý do nhánh 0 là lỗi completeness | 25.k, 45.disposition | FM 151 · DD 99 · RTM 170 · B 1153 · C2O 916 | A-02→10/11 (T), A-03→01/02 (T), D-05→01/11 (T) |
| FM-A-28 | FLD-A-009 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 | đúng 1 unit · Trong cùng phạm vi, T và version, nhận diện một unit bằng loại và tập thành viên phân biệt (phía I/P, Candidate) | Candidate, assignment, Unit · 08–09 C2 | Từ từng thành viên tra FLD-A-007 để lấy đủ occurrence cùng phía, đối kiểm chiều ngược bằng FLD-A-008. Theo từng locator về bản xuất, vị trí và raw nguyên văn (FLD-SRC-001/FLD-SRC-002/FLD-SRC-003). Với đối tượng riêng, theo chứng từ về mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán. Thiếu H không tự nối. Khi thay đổi chứng cứ, lập lại membership cho snapshot mới và giữ bản cũ. | 23.kind, 24.u, 22.z | FM 152 · DD 105 · RTM 171 · B 1154 · C2O 916 | A-01→03/11 (T), A-02→03/10/11 (T), D-05→11/15 (T), E-01→10/11/15 (T) |
| FM-A-29 | FLD-A-010 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 | đơn vị trong scope/snapshot · 1:1 · Mọi đối tượng trong phạm vi rà | Scope, limit và ledger · 06,09,13 C2/C3 | Chưa rõ vào Q, tiếp tục quan sát độc lập | 23.scope_state | FM 153 · DD 106 · RTM 172 · B 1155 · C2O 917 | D-03→10/15 (T), E-01→10/15 (T) |
| FM-A-30 | FLD-A-011 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 | đơn vị trong scope/snapshot · 0..1 mô tả/phía thiếu · Khi chỉ thấy một phía | Scope, limit và ledger · 06,09,13 C2/C3 | Chưa đủ dữ liệu chỉ mô tả đã quan sát, chưa quy nguyên nhân | 23.limit_note, 15.slot, 26.state | FM 154 · DD 107 · RTM 173 · B 1156 · C2O 917 | A-02→03/10/11 (T), D-05→11 (T) |
| FM-A-31 | FLD-A-012 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 | vị trí raw nhận × snapshot · 1:1/vị trí nhận · Mọi export, kể cả lỗi hoặc còn tranh chấp | Scope, limit và ledger · 06,09,13 C2/C3 | Thiếu lý do/vị trí → finding DQ-11. Chuyển rà phần nguồn · chưa xác nhận độ đủ hoặc KPI toàn kỳ bị ảnh hưởng | 45.disposition, 25.k, 08.v, 43.j, 44.j | FM 155 · DD 202 · RTM 174 · B 1157 · C2O 917 | D-05→01/11/14 (T), E-06→14/17 (T) |
| FM-B-01 | FLD-I-003 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần cho tiền quan sát | Literal amount/currency · 03,10 C1/C3 | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | 08.literal amount I | FM 161 · DD 33 · RTM 175 · B 1199 · C2O 918 | B-01→05 (T) |
| FM-B-02 | FLD-I-004 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần để so/cộng tiền | Literal amount/currency · 03,10 C1/C3 | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | 08.literal currency I | FM 162 · DD 34 · RTM 176 · B 1200 · C2O 918 | B-01→05 (T) |
| FM-B-03 | FLD-P-003 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần cho tiền quan sát | Literal amount/currency · 03,10 C1/C3 | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | 08.literal amount P | FM 163 · DD 44 · RTM 177 · B 1201 · C2O 918 | B-01→05 (T) |
| FM-B-04 | FLD-P-004 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần để so/cộng tiền | Literal amount/currency · 03,10 C1/C3 | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | 08.literal currency P | FM 164 · DD 45 · RTM 178 · B 1202 · C2O 918 | B-01→05 (T) |
| FM-B-05 | FLD-B-001 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 | occurrence mỗi phía tại T · 1:0..1 từng occurrence · Mỗi raw amount trong miền tiền VND | Validate tiền, cơ sở, chiều · 10 C3 | Trống là thiếu · 1O là sai, USD ngoài miền VND · lưu từng raw | 25.amount, 25.money_state | FM 165 · DD 113 · RTM 179 · B 1203 · C2O 919 | B-01→05 (T), E-04→05 (T) |
| FM-B-06 | FLD-B-002 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 | phía × ghi nhận/giao dịch tại T · n:1/phía, giao dịch · Khi so/cộng giá trị tiền | Validate tiền, cơ sở, chiều · 10 C3 | Cơ sở chưa rõ là thiếu · khác cơ sở đã chứng minh tách miền trực tiếp | 25.basis, 25.currency, 25.direction | FM 166 · DD 114 · RTM 180 · B 1204 · C2O 919 | B-01→04/05 (T) |
| FM-B-07 | FLD-B-003 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | khoản của giao dịch tại T · n phiếu:1 khoản · Khi có khoản phí xác nhận hoặc chứng cứ phí bằng 0 | Resolve Fee và signed J theo item · 10–11 C3 | Mâu thuẫn rút khoản phụ thuộc, cộng phần độc lập đủ chứng từ | 28.money, 28.f, 34.input_attr (F) | FM 167 · DD 120 · RTM 181 · B 1205 · C2O 920 | B-04→05/06/13 (T), E-04→05/06/13 (T) |
| FM-B-08 | FLD-B-004 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | khoản của giao dịch tại T · n phiếu:1 khoản · Khi có điều chỉnh hoặc xác nhận J0 | Resolve Fee và signed J theo item · 10–11 C3 | J thiếu không phải J0 · tranh chấp giữ mọi bản | 28.money, 26.result, 34.input_attr (J hoặc J0) | FM 168 · DD 121 · RTM 182 · B 1206 · C2O 920 | B-04→07/13 (T), E-04→07/13 (T) |
| FM-B-09 | FLD-B-005 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 | cặp trong snapshot · 2 phía:1 Δ · Có cặp, cùng sự kiện, cơ sở, đơn vị/chiều, tiền tệ và hai số hợp lệ | Direct Δ và abs(Δ) · 11 C3 | Không cặp/đã rõ khác cơ sở → ngoài · chưa rõ hoặc raw sai → thiếu phép so | 27.money signed_delta | FM 169 · DD 127 · RTM 183 · B 1207 · C2O 921 | B-01→04/05/11 (T), B-02→05 (T), B-03→05/14 (T) |
| FM-B-10 | FLD-B-006 | FLD-B-005 | cặp trong snapshot · 1:1 · Δ xác định | Direct Δ và abs(Δ) · 11 C3 | Kế thừa lý do Δ chưa xác định | 27.money abs_delta | FM 170 · DD 128 · RTM 184 · B 1208 · C2O 921 | B-02→05 (T) |
| FM-B-11 | FLD-B-007 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | cặp trong snapshot · n:1 · Áp dụng cầu nối | Gross và Actual Net có căn cứ · 11 C3 | Thiếu hoặc tranh chấp cơ sở thì chưa dùng | 27.money gross | FM 171 · DD 129 · RTM 185 · B 1209 · C2O 922 | B-04→05/13 (T) |
| FM-B-12 | FLD-B-008 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | cặp trong snapshot · n:1 · Áp dụng cầu nối | Gross và Actual Net có căn cứ · 11 C3 | Không dùng khoảng cách nguồn làm phí | 27.money actual_net | FM 172 · DD 130 · RTM 186 · B 1210 · C2O 922 | B-04→05/13 (T) |
| FM-B-13 | FLD-B-009 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 | cặp trong snapshot · n khoản:1 cặp · Mô hình hợp lệ, đủ các khoản kể cả zero có chứng cứ | Expected Net, r, abs(r), classification · 11 C3 | Chưa biết số hoặc giá trị khoản → chưa xác định | 27.money expected_net | FM 173 · DD 131 · RTM 187 · B 1211 · C2O 923 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) |
| FM-B-14 | FLD-B-010 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 | cặp trong snapshot · 1:1/cặp · Cầu nối và hai số đủ căn cứ | Expected Net, r, abs(r), classification · 11 C3 | Rút khi tranh chấp phụ thuộc, giữ đại lượng độc lập | 27.money residual | FM 174 · DD 132 · RTM 188 · B 1212 · C2O 923 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) |
| FM-B-15 | FLD-B-011 | FLD-B-010 | cặp trong snapshot · 1:1 · r xác định | Expected Net, r, abs(r), classification · 11 C3 | Kế thừa thiếu/ngoài của r | 27.money abs_residual | FM 175 · DD 133 · RTM 189 · B 1213 · C2O 923 | E-04→18 (T) |
| FM-B-16 | FLD-B-012 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 | cặp trong snapshot · n:1 · Khi đánh giá Amount & Fees của cầu nối | Expected Net, r, abs(r), classification · 11 C3 | Thiếu chứng từ giữ INSUFFICIENT_EVIDENCE dù một giả thiết ra 0 | 26.result, 27.explanation | FM 176 · DD 134 · RTM 190 · B 1214 · C2O 923 | B-05→06/07/13/14 (T) |
| FM-C-01 | FLD-I-006 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần cho Timing | Literal timestamp mỗi phía · 03,10 C1/C3 | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | 08.literal time I | FM 182 · DD 36 · RTM 191 · B 1241 · C2O 924 | C-02→08 (T) |
| FM-C-02 | FLD-P-006 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần cho Timing | Literal timestamp mỗi phía · 03,10 C1/C3 | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | 08.literal time P | FM 183 · DD 47 · RTM 192 · B 1242 · C2O 924 | C-02→08 (T) |
| FM-C-03 | FLD-C-001 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 | mốc của một phía ở T · 1:0..1/mốc · Khi diễn giải mốc đã nhận | Event instant, precision, ngày nghiệp vụ · 10 C3 | Thiếu zone/sai lịch/khác sự kiện thì giữ raw và lý do, không điền giờ | 25.instant, 25.event, 25.zone, 25.offset_literal, 25.precision_literal, 25.time_state | FM 184 · DD 140 · RTM 193 · B 1243 · C2O 925 | C-01→04/08 (T), C-02→08/13 (T) |
| FM-C-04 | FLD-C-002 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 | mốc của một phía ở T · 1:1/mốc · Khi mốc đủ căn cứ xác định ngày | Event instant, precision, ngày nghiệp vụ · 10 C3 | Chưa rõ thì giữ ngày nguồn quan sát · không tự xếp kỳ C | 25.business_date | FM 185 · DD 141 · RTM 194 · B 1244 · C2O 925 | C-04→08/17 (T) |
| FM-C-05 | FLD-C-003 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 | cặp × snapshot · 2 mốc:1 · Cặp được liên kết, cùng thanh toán, đủ zone và precision để xét biên | Δt và độ lớn · 11 C3 | Ngoài miền khi chưa có cặp · thiếu căn cứ giữ mở | 27.elapsed signed/absolute | FM 186 · DD 147 · RTM 195 · B 1245 · C2O 926 | C-01→04/08/11 (T), C-02→08 (T), C-03→08/14 (T) |
| FM-C-06 | FLD-C-004 | FLD-C-003, FLD-C-001, FLD-A-009 | cặp × snapshot · 1:1 · Cặp cần đánh giá Timing | Δt và độ lớn · 11 C3 | Thiếu không gắn T_OUT · độ lớn >172800 mới ngoài | 26.result, 27.state | FM 187 · DD 148 · RTM 196 · B 1246 · C2O 926 | C-03→08/14 (T) |
| FM-D-01 | FLD-I-005 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · lưu cả ô rỗng | Raw status · 03,10 C1/C3 | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | 08.literal status I | FM 193 · DD 35 · RTM 197 · B 1263 · C2O 927 | D-01→09 (T) |
| FM-D-02 | FLD-P-005 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · lưu cả ô rỗng | Raw status · 03,10 C1/C3 | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | 08.literal status P | FM 194 · DD 46 · RTM 198 · B 1264 · C2O 927 | D-01→09 (T) |
| FM-D-03 | FLD-D-001 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 | phía × ghi nhận × T · n:1/phía/T · Khi diễn giải trạng thái | MAP-D theo T và evidence · 10 C3 | Thiếu điều kiện hoặc xung đột → UNKNOWN · raw refunded tự nó chưa chứng minh O | 25.status_norm, 25.status_map, 25.status_state | FM 195 · DD 154 · RTM 199 · B 1265 · C2O 928 | D-01→04/09/13 (T) |
| FM-D-04 | FLD-D-002 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 | 1 đánh giá cho một chiều · 6 đánh giá phân biệt/đơn vị · Chọn dữ kiện cùng đơn vị, chiều và snapshot | Từng chiều theo dependency thích hợp · 11 C3 | Chứng cứ tranh chấp chỉ rút phần phụ thuộc. NA cấp cặp vẫn giữ lỗi độc lập tại dòng | 26.result, 34.target_attr | FM 196 · DD 155 · RTM 200 · B 1266 · C2O 929 | A-05→13 (T), B-05→13/14 (T), C-03→14 (T), D-01→09/13 (T), D-02→13/14/16 (T) |
| FM-D-05 | FLD-D-003 | FLD-D-002, FLD-A-010, FLD-A-002 | đơn vị × snapshot (status riêng theo phía) · n:1 · Gom đủ sáu đánh giá khác chiều của cùng một unit trong cùng snapshot trước khi chọn nhánh | DT step, outcome, basis · 12 C3 | Thiếu/chưa có quy ước theo nhánh giữ mở · giữ nguyên dấu hiệu độc lập | 29.dt, 29.step | FM 197 · DD 156 · RTM 201 · B 1267 · C2O 930 | D-03→09/10/14/15 (T) |
| FM-D-06 | FLD-D-004 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 | 1 giá trị · Đọc bước DT đã chọn trên bộ sáu đánh giá của cùng unit tại T để xuất đúng một outcome. | DT step, outcome, basis · 12 C3 | Giữ U/Q hoặc O theo DT · không suy từ primary | 29.outcome_code | FM 198 · DD 157 · RTM 202 · B 1268 · C2O 930 | D-03→15 (T) |
| FM-D-07 | FLD-D-005 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 | 1 giá trị · Dẫn từ outcome về đánh giá của chiều quyết định trong bộ sáu của chính unit và snapshot đó | DT step, outcome, basis · 12 C3 | Thiếu dữ kiện là basis giữ mở khi DT yêu cầu | 29.basis, 34.target_attr | FM 199 · DD 158 · RTM 203 · B 1269 · C2O 930 | D-03→14/15 (T), D-05→14/15 (T) |
| FM-D-08 | FLD-D-006 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 | đơn vị × mã × vị trí trong snapshot · n:1 từng vị trí phân biệt · Khi có mã đủ điều kiện | Site, code, primary, additional · 13 C3 | Giữ câu hỏi và unit kể cả khi không có mã · lỗi dòng không chứng minh sai tiền cấp cặp | 31.l, 32.l | FM 200 · DD 164 · RTM 204 · B 1270 · C2O 931 | D-02→13/16 (T), D-04→15/16 (T), D-05→13/15/16 (T) |
| FM-D-09 | FLD-D-007 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 | đơn vị × mã trong snapshot · n vị trí:1 mã/unit · Nhóm các vị trí đủ điều kiện theo đúng (đơn vị, mã, snapshot) | Site, code, primary, additional · 13 C3 | Không suy mã từ thiếu primary | 30.code, 30.certainty | FM 201 · DD 170 · RTM 205 · B 1271 · C2O 931 | D-02→14/16 (T), D-04→15/16 (T), E-03→15/16/18 (T) |
| FM-D-10 | FLD-D-008 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 | mỗi đơn vị tại T · n:0..1/unit · Tập hợp các mã của cùng đơn vị và snapshot · khi có mã đủ điều kiện, chọn một primary theo bậc nhỏ nhất rồi thứ tự ASCII tăng khi cùng bậc. | Site, code, primary, additional · 13 C3 | 0 mã có thể hợp lệ · có mã mà thiếu primary là lỗi chi tiết cần rà | 30.role primary | FM 202 · DD 171 · RTM 206 · B 1272 · C2O 931 | D-04→15/16 (T), E-03→15/16/18 (T) |
| FM-D-11 | FLD-D-009 | FLD-D-007, FLD-D-008, FLD-D-006 | 1 tập mã bổ sung/đơn vị · Trên tập mã của chính đơn vị và snapshot, lấy các mã còn lại sau primary · giữ mức xác nhận và các vị trí tương ứng của từng mã. | Site, code, primary, additional · 13 C3 | Tập rỗng khi không có mã phụ · thiếu primary vẫn giữ tập quan sát | 30.role additional | FM 203 · DD 172 · RTM 207 · B 1273 · C2O 931 | D-04→15/16 (T) |
| FM-D-12 | FLD-D-010 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 | phiếu rà × đơn vị tại T · n:1 phiếu/unit/lần · Khi có việc rà hoặc thiếu căn cứ | Hướng rà và câu hỏi · 13 C3 | Chưa có phiếu thì chờ rà · không tự gán người nhận, SLA hay xác nhận xử lý xong | 41.state, 41.question, 41.owner | FM 204 · DD 173 · RTM 208 · B 1274 · C2O 932 | D-05→13/15/16 (T) |
| FM-E-01 | FLD-E-001 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | kỳ C × phạm vi × version tại T · n:1/bản · Mỗi báo cáo | Population và review members · 14 C5 | Nguồn thiếu chỉ báo phần nhận. Phạm vi chồng lấn chưa chứng minh thành viên/version thì giữ riêng | 20.s, 36.kpi, 37.h, 38.n | FM 210 · DD 179 · RTM 209 · B 1297 · C2O 933 | E-01→10/15/17/18 (T), E-06→10/14/17 (T) |
| FM-E-02 | FLD-E-002 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 | kỳ C × phạm vi × version tại T · n:2 tập/bản · Cùng bản/phạm vi | Population và review members · 14 C5 | Giữ đơn vị thiếu primary trong đúng quần thể và công bố hạn chế phân bố | 23.scope_state, 29.outcome_code, 36.population, 37.eligibility | FM 211 · DD 180 · RTM 210 · B 1298 · C2O 933 | E-02→15/18 (T), E-03→15/16/18 (T) |
| FM-E-03 | FLD-E-003 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 | bản × đại lượng × thành viên đúng grain · n:1 mỗi đối tượng/đại lượng · Mỗi đại lượng ở từng version | Membership và contribution từng measure · 15 C5 | Không suy số khoản thiếu từ số cặp thiếu · chưa xác minh tư cách chỉ ghi phần quan sát | 37.h, 38.n, 33.h | FM 212 · DD 187 · RTM 211 · B 1299 · C2O 934 | E-01→15/17/18 (T), E-03→15/16/18 (T), E-04→05/06/07/13/18 (T), E-05→08/14/18 (T), E-07→17/18 (T), E-07→13 (G) |
| FM-E-04 | FLD-E-004 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 | bản × đại lượng · n:1/đại lượng · Mỗi đại lượng/bản | Coverage và permission · 16 C5 | Mẫu 0 chưa tính · có đối tượng nhưng toàn bộ thiếu thì tổng chưa xác định · tập áp dụng rỗng ghi tập rỗng, không mặc định 0 VND | 36.publication, 36.withholding | FM 213 · DD 188 · RTM 212 · B 1300 · C2O 935 | E-06→10/14/17 (T), E-07→17/18 (T), E-07→13 (G) |
| FM-E-05 | FLD-KPI-001 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 phân bố · Cùng bản, tập unit rời nhau | Aggregate theo §19 · 15–16 C5 | Kỳ trống xác nhận đếm 0 · thiếu nguồn chỉ quan sát | 36.measure, 37.h phân bố | FM 214 · DD 219 · RTM 213 · B 1301 · C2O 936 | E-01→10/11/15/17/18 (T) |
| FM-E-06 | FLD-KPI-002 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Direct Rate A — bổ sung | Aggregate theo §19 · 15–16 C5 | Mẫu 0 không tính | 36.measure, 37.h direct A | FM 215 · DD 220 · RTM 214 · B 1302 · C2O 936 | E-02→15/18 (T), E-02→17 (G) |
| FM-E-07 | FLD-KPI-003 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Successful Rate B — chính | Aggregate theo §19 · 15–16 C5 | Thiếu nguồn hoãn công bố toàn kỳ | 36.measure, 37.h successful B | FM 216 · DD 221 · RTM 215 · B 1303 · C2O 936 | E-02→15/18 (T) |
| FM-E-08 | FLD-KPI-004 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Resolved Rate C — chỉ dùng để so sánh | Aggregate theo §19 · 15–16 C5 | Mẫu 0 chưa xác định | 36.measure, 37.h resolved C | FM 217 · DD 222 · RTM 216 · B 1304 · C2O 936 | E-02→15/18 (T) |
| FM-E-09 | FLD-KPI-005 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Exception Rate — chính | Aggregate theo §19 · 15–16 C5 | Mẫu 0 chưa xác định | 36.measure, 37.h exception | FM 218 · DD 223 · RTM 217 · B 1305 · C2O 936 | E-02→15/18 (T), E-03→15/16/18 (T) |
| FM-E-10 | FLD-KPI-006 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 bộ tỷ lệ · Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | Aggregate theo §19 · 15–16 C5 | Q vẫn trong Ω · mẫu 0 chưa tính | 36.measure, 37.h inconclusive | FM 219 · DD 224 · RTM 218 · B 1306 · C2O 936 | E-01→10/15/18 (T), E-02→15/18 (T) |
| FM-E-11 | FLD-KPI-007 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n vị trí/unit:1 bộ đếm/mã · Cố định Confirmed Exceptions hoặc Review Population | Aggregate theo §19 · 15–16 C5 | Có mã thiếu primary giữ lỗi · không mã vẫn có thể phải rà | 36.measure, 37.h, 30.code, 32.l (P,A,V) | FM 220 · DD 225 · RTM 219 · B 1307 · C2O 936 | E-03→15/16/18 (T) |
| FM-E-12 | FLD-KPI-008 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n ghi nhận:1 tổng/miền · Tiền hợp lệ đúng miền · riêng từng cơ sở | Aggregate theo §19 · 15–16 C5 | Bản tranh chấp giữ các số quan sát riêng · chưa chọn số đại diện. Không cộng gross với net | 36.money, 37.money, 21.o, 25.amount | FM 221 · DD 226 · RTM 220 · B 1308 · C2O 936 | E-04→05/13/18 (T) |
| FM-E-13 | FLD-KPI-009 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:2 tổng · So trực tiếp đủ | Aggregate theo §19 · 15–16 C5 | Cơ sở chưa biết: thiếu · khác cơ sở xác nhận: ngoài miền | 36.money, 37.money, 27.money | FM 222 · DD 227 · RTM 221 · B 1309 · C2O 936 | E-04→05/18 (T) |
| FM-E-14 | FLD-KPI-010 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n khoản:1 tổng/loại · Chỉ phần có chứng cứ | Aggregate theo §19 · 15–16 C5 | Chưa biết số khoản thiếu thì không đặt mẫu khoản. J=0 phải có căn cứ | 36.money, 37.money, 28.f, 34.target_attr | FM 223 · DD 228 · RTM 222 · B 1310 · C2O 936 | E-04→06/07/13/18 (T) |
| FM-E-15 | FLD-KPI-011 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 bộ chỉ tiêu · Theo tập cầu nối tại T | Aggregate theo §19 · 15–16 C5 | Giữ r thiếu ngoài tổng phần đủ, nêu số cặp chịu ảnh hưởng | 36.money, 37.money, 27.money, 28.f | FM 224 · DD 229 · RTM 223 · B 1311 · C2O 936 | E-04→05/06/07/13/18 (T) |
| FM-E-16 | FLD-KPI-012 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 phân bố · Trên L (các cặp liên kết hợp lệ trong phạm vi KPI), ba số đếm chính là trong cửa sổ (abs(Δt) ≤ 172800 giây), ngoài cửa sổ và thiếu căn cứ so sánh | Aggregate theo §19 · 15–16 C5 | H=0 thì không có trung bình hoặc cực đại · còn đếm phần thiếu | 36.elapsed, 37.elapsed, 27.elapsed | FM 225 · DD 230 · RTM 224 · B 1312 · C2O 936 | E-05→08/14/18 (T) |
| FM-E-17 | FLD-KPI-013 | FLD-E-003, FLD-E-004, FLD-E-001 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n thành viên:1 tỷ lệ/đại lượng · Theo từng miền và bản | Aggregate theo §19 · 15–16 C5 | Mẫu 0 không thể tính · không dùng số quan sát để lấp số thiếu | 36.enough, 36.missing, 36.outside, 37.h, 38.n | FM 226 · DD 231 · RTM 225 · B 1313 · C2O 936 | E-07→17/18 (T) |
| FM-E-18 | FLD-EV-013 | FLD-EV-011 | phạm vi × kỳ khai báo · 1:1 · Khi phân kỳ báo cáo | C, T, version từ declaration · 05 C4 | Thiếu kỳ giữ riêng · không tự lấy ngày I/P | 02.period_c | FM 227 · DD 194 · RTM 226 · B 1314 · C2O 937 | C-04→17 (T), E-06→17 (T) |
| FM-E-19 | FLD-EV-014 | FLD-EV-011 | lần rà × mốc chốt · 1:1 · Mọi snapshot | C, T, version từ declaration · 05 C4 | Thiếu T thì chưa hợp nhất hoặc chọn bản trạng thái | 14.cutoff | FM 228 · DD 195 · RTM 227 · B 1315 · C2O 937 | E-06→14/17 (T) |
| FM-E-20 | FLD-EV-015 | FLD-EV-011 | lần rà × version · 1:1/bản · Mọi snapshot/version | C, T, version từ declaration · 05 C4 | Thiếu liên hệ thì giữ hai bản riêng | 18.version_label, 18.previous_s | FM 229 · DD 196 · RTM 228 · B 1316 · C2O 937 | E-06→14/17 (T) |
| FM-E-21 | FLD-E-005 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 | phạm vi × version · n:1 · Mọi scope được báo cáo | Inventory FLD-E-005 ghim trước A-002. 36.enough sau khi đối coverage · 04 C1, 05/TX2 C4, 06 C2, 14–16 C5, 17 C4 | Thiếu P chỉ công bố phần nhận · kỳ trống cần xác nhận riêng | 15.slot, 16.r, 40.expectation, 44.j, 36.enough | FM 230 · DD 181 · RTM 229 · B 1317 · C2O 938 | E-06→10/17 (T) |

Đọc tiếp theo D L4839–4959. Mỗi M là một tham chiếu chính, 78 tham chiếu đến 66 FLD khác nhau. Không khử trùng giữa các đầu ra. S1–9 là secondary tại D L4971–4979, giữ cột vai trò và điểm truy cập, không chuyển kết quả lịch sử sang F.

| ID | FLD | FM | Nhãn và nghĩa | Model và selector | Mức | Vùng và hành vi | Phụ | DW | C/RT | DD/FM/B | D L |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| M001 | FLD-A-009 | FM-A-28 | Đơn vị và thành viên | 23.kind,24.u,22.z, Unit | V1 | 06T D→07O | — | 06 | 1822/171 | 105/152/1154 | 4839 |
| M002 | FLD-A-010 | FM-A-29 | Tư cách I/Q/O | 23.scope_state | V1 | 06T N→07O D | — | 24 | 1823/172 | 106/153/1155 | 4840 |
| M003 | FLD-A-011 | FM-A-30 | Phía thiếu, phạm vi đã rà | 23.limit_note,15.slot,26.state | V5 | 07I/P/S C | — | 12 | 1824/173 | 107/154/1156 | 4841 |
| M004 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | 06K D/N | S1 | 19 | 1815/164 | 83/145/1147 | 4842 |
| M005 | FLD-D-002 | FM-D-04 | Kết quả từng chiều | 26.result,34.target_attr | V2 | 07S D→07T N | — | 05 | 1851/200 | 155/196/1266 | 4843 |
| M006 | FLD-B-005 | FM-B-09 | Chênh tiền I−P | 27.money signed_delta | V2 | 07S C→07T N | S4 | 23 | 1834/183 | 127/169/1207 | 4844 |
| M007 | FLD-B-006 | FM-B-10 | Độ lớn chênh tiền | 27.money abs_delta | V2 | 07S C→07T N | S4 | 23 | 1835/184 | 128/170/1208 | 4845 |
| M008 | FLD-B-007 | FM-B-11 | Tổng tiền trước phí | 27.money gross | V2 | 07M C | S4 | 07 | 1836/185 | 129/171/1209 | 4846 |
| M009 | FLD-B-008 | FM-B-12 | Thực nhận | 27.money actual_net | V2 | 07M C | S4 | 07 | 1837/186 | 130/172/1210 | 4847 |
| M010 | FLD-B-009 | FM-B-13 | Thực nhận kỳ vọng | 27.money expected_net | V2 | 07M C | S4 | 07 | 1838/187 | 131/173/1211 | 4848 |
| M011 | FLD-B-010 | FM-B-14 | Phần dư có dấu | 27.money residual | V2 | 07M C | S4 | 07 | 1839/188 | 132/174/1212 | 4849 |
| M012 | FLD-B-012 | FM-B-16 | Mức giải thích | 26.result,27.explanation | V2 | 07S/M C | S4 | 07 | 1841/190 | 134/176/1214 | 4850 |
| M013 | FLD-C-003 | FM-C-05 | Chênh thời gian P−I | 27.elapsed signed/absolute | V2 | 07S C→07T N | S5 | 10 | 1846/195 | 147/186/1245 | 4851 |
| M014 | FLD-C-004 | FM-C-06 | Trong/ngoài ngưỡng giờ | 26.result,27.state | V2 | 07S C | S5 | 10 | 1847/196 | 148/187/1246 | 4852 |
| M015 | FLD-D-001 | FM-D-03 | Trạng thái từng phía tại T | 25.status_norm/map/state | V2 | 07I/P→07S D | — | 09 | 1850/199 | 154/195/1265 | 4853 |
| M016 | FLD-D-003 | FM-D-05 | Nhánh quyết định | 29.dt,29.step | V2 | 07O D | — | 05 | 1852/201 | 156/197/1267 | 4854 |
| M017 | FLD-D-004 | FM-D-06 | Kết quả đối soát | 29.outcome_code | V1 | 06T D→07O D | — | 05 | 1853/202 | 157/198/1268 | 4855 |
| M018 | FLD-D-005 | FM-D-07 | Căn cứ kết quả | 29.basis,34.target_attr | V1 | 06D N→07O D→07T/10U N | S2 | 08 | 1854/203 | 158/199/1269 | 4856 |
| M019 | FLD-E-002 | FM-E-02 | Quần thể đang rà | 23,29,36.population,37.eligibility | V1 | 08P D | — | 11 | 1861/210 | 180/211/1298 | 4862 |
| M020 | FLD-A-009 | FM-A-28 | Đơn vị cần rà | 23.kind,24.u,22.z | V1 | 08T D | — | 06 | 1822/171 | 105/152/1154 | 4863 |
| M021 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | Shared header N→13D/10K | S1 | 19 | 1815/164 | 83/145/1147 | 4864 |
| M022 | FLD-D-008 | FM-D-10 | Lý do chính | 30.role primary | V1 | 08D N→09R D | S3 | 11 | 1857/206 | 171/202/1272 | 4865 |
| M023 | FLD-D-009 | FM-D-11 | Lý do bổ sung | 30.role additional | V1 | 08T D count→09R D codes | S3 | 11 | 1858/207 | 172/203/1273 | 4866 |
| M024 | FLD-D-006 | FM-D-08 | Vị trí phát sinh | 31.l,32.l | V4 | 09R→09T N→10U | — | 11 | 1855/204 | 164/200/1270 | 4867 |
| M025 | FLD-D-007 | FM-D-09 | Mã và mức xác nhận | 30.code,30.certainty | V2 | 09R D code và certainty→09T/10U N | — | 11 | 1856/205 | 170/201/1271 | 4868 |
| M026 | FLD-D-005 | FM-D-07 | Căn cứ outcome | 29.basis,34.target_attr | V1 | 09O D→09T/10U N | S2 | 08 | 1854/203 | 158/199/1269 | 4869 |
| M027 | FLD-EV-001 | FM-A-08 | Chứng từ và lời xác nhận | 10.ev,11.ei,12.c | V4 | 09E→09T/10U N | S9 | 08 | 1802/151 | 65/132/1134 | 4870 |
| M028 | FLD-A-011 | FM-A-30 | Phía thiếu và giới hạn | 23.limit_note,15.slot,26.state | V5 | 09Q C→09T/07S | — | 12 | 1824/173 | 107/154/1156 | 4871 |
| M029 | FLD-D-010 | FM-D-12 | Việc cần rà, người phụ trách | 41.state/question/owner | V2 | 09Q D | — | 12 | 1859/208 | 173/204/1274 | 4872 |
| M030 | FLD-A-012 | FM-A-31 | Sổ raw chưa gán | 45,25.k,08.v,43.j,44.j | V5 | 08R C→10L/10P | S7 | 12 | 1825/174 | 202/155/1157 | 4873 |
| M031 | FLD-SRC-001 | FM-A-05 | Bản xuất và lần giao | 03.x,04.d,07.r,44.r | V3 | 10F N→10P | S8 | 20 | 1799/148 | 53/129/1131 | 4879 |
| M032 | FLD-SRC-002 | FM-A-06 | Vị trí gốc | 08.locator,43.j | V1 | 10P D | S8 | 20 | 1800/149 | 54/130/1132 | 4880 |
| M033 | FLD-SRC-003 | FM-A-07 | Nội dung nguyên văn | 01.bytes,08.v | V2 | 10P D→10B T | S8 | 01 | 1801/150 | 55/131/1133 | 4881 |
| M034 | FLD-EV-002 | FM-A-09 | Hệ mã chung | 12.c,34.input_attr H | V4 | 10U N | S9 | 05 | 1803/152 | 66/133/1135 | 4882 |
| M035 | FLD-EV-003 | FM-A-10 | Xác minh gốc và lần xuất | 12.c,34.input_attr L/G | V4 | 10U N | S9 | 06 | 1804/153 | 67/134/1136 | 4883 |
| M036 | FLD-EV-004 | FM-A-11 | Chứng cứ sự kiện lặp | 12.c,34.input_attr X | V4 | 10U N | S9 | 06 | 1805/154 | 68/135/1137 | 4884 |
| M037 | FLD-EV-005 | FM-A-12 | Cơ sở phép so | 12.c,34.input_attr M | V4 | 10U N | S9 | 23 | 1806/155 | 69/136/1138 | 4885 |
| M038 | FLD-EV-006 | FM-A-13 | Xác nhận phí | 12.c,28.f,34.input_attr F | V4 | 10U N | S9 | 07 | 1807/156 | 70/137/1139 | 4886 |
| M039 | FLD-EV-007 | FM-A-14 | Xác nhận điều chỉnh/J0 | 12.c,28.f nếu có item,34 | V4 | 10U N | S9 | 07 | 1808/157 | 71/138/1140 | 4887 |
| M040 | FLD-EV-008 | FM-A-15 | Nghĩa trạng thái I | 12.c,17.c,34 S-I | V4 | 10U N | S9 | 09 | 1809/158 | 72/139/1141 | 4888 |
| M041 | FLD-EV-009 | FM-A-16 | Nghĩa trạng thái P | 12.c,17.c,34 S-P | V4 | 10U N | S9 | 09 | 1810/159 | 73/140/1142 | 4889 |
| M042 | FLD-EV-010 | FM-A-17 | Xác nhận trạng thái tại T | 12.c,17.c,34 B | V4 | 10U N | S9 | 09 | 1811/160 | 74/141/1143 | 4890 |
| M043 | FLD-EV-011 | FM-A-18 | Khai báo phạm vi | 02.p,40.expectation,12.c | V4 | 10K→10U N | S9 | 24 | 1812/161 | 75/142/1144 | 4891 |
| M044 | FLD-A-003 | FM-A-22 | Tình trạng danh tính | 25.identity_state | V1 | 10O D | — | 12 | 1816/165 | 89/146/1148 | 4892 |
| M045 | FLD-A-004 | FM-A-23 | Gốc đã chứng minh | 25.o,21.o | V2 | 10O C | — | 12 | 1817/166 | 90/147/1149 | 4893 |
| M046 | FLD-A-005 | FM-A-24 | Gốc nghi vấn | 25.duplicate_state,12,34,35 | V5 | 10O C→10U | — | 06 | 1818/167 | 91/148/1150 | 4894 |
| M047 | FLD-A-006 | FM-A-25 | Tính nguyên vẹn | 25.integrity_state | V2 | 10O→10U N | — | 06 | 1819/168 | 92/149/1151 | 4895 |
| M048 | FLD-A-007 | FM-A-26 | Thành viên ứng viên | 24.k,25.k | V2 | 10A N | — | 06 | 1820/169 | 98/150/1152 | 4896 |
| M049 | FLD-A-008 | FM-A-27 | Quy thuộc occurrence | 25.k,45.disposition | V1 | 10A D | — | 12 | 1821/170 | 99/151/1153 | 4897 |
| M050 | FLD-A-012 | FM-A-31 | Sổ rà raw | 45,25.k,08.v,43.j,44.j | V1 | 10L D→10P | S7 | 12 | 1825/174 | 202/155/1157 | 4898 |
| M051 | FLD-A-009 | FM-A-28 | Đơn vị liên quan | 23.kind,24.u,22.z | V2 | 10A N→07O | — | 05 | 1822/171 | 105/152/1154 | 4899 |
| M052 | FLD-A-002 | FM-A-21 | Bản đánh giá | 20.s,14.m,18.g | V3 | 10K D/N | S1 | 20 | 1815/164 | 83/145/1147 | 4900 |
| M053 | FLD-D-002 | FM-D-04 | Assessment được sử dụng | 26.result,34.target_attr | V2 | 10U N→07S | — | 21 | 1851/200 | 155/196/1266 | 4901 |
| M054 | FLD-D-003 | FM-D-05 | Bước DT | 29.dt,29.step | V2 | 10U N→07O | — | 21 | 1852/201 | 156/197/1267 | 4902 |
| M055 | FLD-D-005 | FM-D-07 | Căn cứ kết luận | 29.basis,34.target_attr | V4 | 10U N→basis 07O/09O | S2 | 21 | 1854/203 | 158/199/1269 | 4903 |
| M056 | FLD-EV-001 | FM-A-08 | Document, item và claim | 10.ev,11.ei,12.c | V4 | 10F N→10U | S9 | 21 | 1802/151 | 65/132/1134 | 4904 |
| M057 | FLD-EV-013 | FM-E-18 | Kỳ đối soát C | 02.period_c | V3 | 11K D/N | S1 | 17 | 1877/226 | 194/227/1314 | 4910 |
| M058 | FLD-A-001 | FM-A-20 | Phạm vi rà | 02.p,02.scope_root,15.slot | V3 | 11K D/N | — | 17 | 1814/163 | 82/144/1146 | 4911 |
| M059 | FLD-EV-014 | FM-E-19 | Thời điểm chốt T | 14.cutoff | V3 | 11K D/N | S1 | 19 | 1878/227 | 195/228/1315 | 4912 |
| M060 | FLD-EV-015 | FM-E-20 | Phiên bản và tiền nhiệm | 18.version_label,previous_s | V3 | 11K→13D N | S1 | 19 | 1879/228 | 196/229/1316 | 4913 |
| M061 | FLD-E-005 | FM-E-21 | Độ đầy đủ nguồn | 15.slot,16.r,40,44,36.enough | V1 | 11C D→04C N | S6 | 13 | 1880/229 | 181/230/1317 | 4914 |
| M062 | FLD-E-001 | FM-E-01 | Bản báo cáo và thành viên | 20.s,36.kpi,37.h,38.n | V2 | 11R N→12M/12A | — | 15 | 1860/209 | 179/210/1297 | 4915 |
| M063 | FLD-E-003 | FM-E-03 | Đóng góp và loại trừ | 37.h,38.n,33.h | V4 | 11R N→V12 theo grain | — | 21 | 1862/211 | 187/212/1299 | 4916 |
| M064 | FLD-E-004 | FM-E-04 | Điều kiện công bố | 36.publication/withholding | V1 | 11W D→12M/12W | S6 | 22 | 1863/212 | 188/213/1300 | 4917 |
| M065 | FLD-E-002 | FM-E-02 | Quần thể đo | 23,29,36.population,37 | V2 | 11R N→08P | — | 11 | 1861/210 | 180/211/1298 | 4918 |
| M066 | FLD-KPI-001 | FM-E-05 | Phân bố | 36.measure,37.h UNIT | V1 | 11P D | — | 15 | 1864/213 | 219/214/1301 | 4919 |
| M067 | FLD-KPI-002 | FM-E-06 | Tỷ lệ trực tiếp A | 36/37 Direct A | V2 | 11S D→V12 N | — | 15 | 1865/214 | 220/215/1302 | 4920 |
| M068 | FLD-KPI-003 | FM-E-07 | Tỷ lệ thành công B | 36/37 Successful B | V1 | 11B D→V12 N | — | 15 | 1866/215 | 221/216/1303 | 4921 |
| M069 | FLD-KPI-004 | FM-E-08 | Tỷ lệ đã xác định C | 36/37 Resolved C | V2 | 11S D→V12 N | — | 15 | 1867/216 | 222/217/1304 | 4922 |
| M070 | FLD-KPI-005 | FM-E-09 | Tỷ lệ ngoại lệ | 36/37 X/I | V1 | 11B D→08P | — | 15 | 1868/217 | 223/218/1305 | 4923 |
| M071 | FLD-KPI-006 | FM-E-10 | Tỷ lệ chưa kết luận | 36/37 Uᵢ/I, overall | V1 | 11B D và 11S bổ sung | — | 15 | 1869/218 | 224/219/1306 | 4924 |
| M072 | FLD-KPI-007 | FM-E-11 | Phân bố Reason | 36/37,30,32 P/A/V | V2 | 11R N→08P/09R | — | 11 | 1870/219 | 225/220/1307 | 4925 |
| M073 | FLD-KPI-008 | FM-E-12 | Tổng tiền nguồn | 36/37 money,21.o,25.amount | V2 | 11T D→11R/10O | — | 16 | 1871/220 | 226/221/1308 | 4926 |
| M074 | FLD-KPI-009 | FM-E-13 | Chênh tiền trực tiếp | 36/37 money,27.money | V2 | 11T D→11R/07S | — | 23 | 1872/221 | 227/222/1309 | 4927 |
| M075 | FLD-KPI-010 | FM-E-14 | Phí và điều chỉnh | 36/37 money,28.f,34 | V2 | 11T→12F/12T/12C | — | 07 | 1873/222 | 228/223/1310 | 4928 |
| M076 | FLD-KPI-011 | FM-E-15 | Phần dư và giải thích | 36/37 money,27,28 | V2 | 11T D→11R/07M | — | 07 | 1874/223 | 229/224/1311 | 4929 |
| M077 | FLD-KPI-012 | FM-E-16 | Phân bố thời gian | 36/37 elapsed,27.elapsed | V2 | 11T D→11R/07S | — | 10 | 1875/224 | 230/225/1312 | 4930 |
| M078 | FLD-KPI-013 | FM-E-17 | Độ bao phủ | 36.enough/missing/outside,37,38 | V1 | 11C/11T D→11R/V12 | — | 15 | 1876/225 | 231/226/1313 | 4931 |

| Group | FLD | Output và Mapping IDs | Expected secondary level | Entry → Target |
| --- | --- | --- | --- | --- |
| S1 | A002,EV013–015 | R004,E021,T052,B057/059/060 | V1,V3 | Shared header→13K/F/T/D |
| S2 | D005 | R018,E026,T055 | V4 | 07O/09O→07T/09T→10U |
| S3 | D008,D009 | E022,023 | V4 | 09R→09T→10U |
| S4 | B005–010,B012 | R006–012 | V4,V5 | 07S/M→07T→10U |
| S5 | C003–004 | R013,014 | V4 | 07S→07T→10P/U |
| S6 | E004,E005 | B064,061 | V4 | 11C/W→04C hoặc 12W/10U |
| S7 | A012 | E030,T050 | V4,V5 | 08R→10L/P |
| S8 | SRC001–003 | T031–033 | V6 | 10F/P→10B |
| S9 | EV001–011 | E027,T034–043/056 | V6 | 09E/10U→10B |

Đối phạm vi F2-OBS-02/03/05. Allocation 217 và citation 218 giao 216 cặp BDR–FM. Citation theo đầy đủ BR, BDR, FM, loại có 290 T và 3 G. BR–FM theo citation 134 và processing 137 giao 131. Tách từng phía như sau.

| BDR,FM | Chỉ phía | Locator | Diễn giải |
| --- | --- | --- | --- |
| 02,A31 | Field allocation | DD L202, FM L155, R L120,174, C L1750,1825 | Raw ledger ghi từng occurrence. Functional trace viện dẫn D05/E06 theo trách nhiệm sử dụng |
| 13,E04 | Functional | DD L188, FM L213, R L131,212, C L1863 | Publication tham chiếu evidence qua G của E07 |
| 17,E06 | Functional | DD L220, FM L215, R L135,214, C L1865 | Direct Rate A tham chiếu reporting qua G của E02 |

| Chỉ S | Locator R | Chỉ D | Locator C |
| --- | --- | --- | --- |
| A05–A05 | 148 | A03–A24 | 1722 |
| B01–A12 | 155 | A05–A23 | 1724 |
| E01–A28 | 171 | D05–A29 | 1738 |
| — | — | D05–D09 | 1738 |
| — | — | D05–D10 | 1738 |
| — | — | D05–D11 | 1738 |

8/83 tuple và đường BDR-18 → T cần context, chứng từ, drill-down hoặc quyết định publication. Giữ đường bổ sung, không gán producer trực tiếp.

| REQ | BR | Output |
| --- | --- | --- |
| D03 | D04 | T |
| E01 | E02 | R |
| E01 | E07 | R |
| E03 | E05 | T |
| E03 | E07 | T |
| E04 | E07 | R |
| E04 | E07 | E |
| E04 | E07 | T |

| Miền | Đường bổ sung đã có |
| --- | --- |
| D03–D04–T | Exception Reason/site → 09T/10U, AP07 và lineage |
| E01–E02/E07–R | Cùng K/s, population, liên kết tới member và trạng thái publication |
| E03–E05/E07–T | Summary/Timing measure → contribution → quantity và evidence |
| E04–E07–R/E/T | AP16 và restriction của bản báo cáo được giữ khi chuyển view |
| BDR-18–T | 36→37→33/34, 11R→12M→12A→10P/10U |

**Đảo selector phụ theo M-ID** · F2 L613–623 và E L3521–3529. S1–9 trong bảng này là nhóm phụ của D, khác S01–59. Thêm M trước từng số có ba chữ số, tìm về cột Phụ và FLD trên từng dòng chính. 39 tham chiếu, 33 field, gồm 29 field một lần, hai field hai lần và hai field ba lần. Hợp dependency bốn output chạm 86 field và 27 selector ngoài. Reachability không tự cấp quyền hiển thị.

| Selector | M-ID khai triển | Reference | Vai trò hiển thị |
| --- | --- | --- | --- |
| S1 | 004,021,052,057,059,060 | 6 | V1,V3 |
| S2 | 018,026,055 | 3 | V4 |
| S3 | 022,023 | 2 | V4 |
| S4 | 006–012 | 7 | V4,V5 |
| S5 | 013,014 | 2 | V4 |
| S6 | 064,061 | 2 | V4 |
| S7 | 030,050 | 2 | V4,V5 |
| S8 | 031–033 | 3 | V6 |
| S9 | 027,034–043,056 | 12 | V6 |

| Kiểm tra | Kết quả |
| --- | --- |
| REQ có output được định nghĩa | 20/20 |
| REQ–output có đường qua BR và mapping hướng tới output | 28/28 |
| Typed BR–BDR có mapping và đường tới ít nhất một output tương ứng | 79/79 |
| FM có trong processing register | 86/86 |
| FLD có trong hợp dependency của bốn output | 86/86 |
| BR có processing reference | 26/26 |
| BDR–output theo các bảng authoritative | 64=64 |

[Về mục lục](#muc-luc)

<a id="fd1-10"></a>

## 10. Data Model and Representation Validation

B L368–412. Mỗi mã bảng giữ grain, type, PK và unique của chính row. M2 không qua REAL, ép kiểu SQL hoặc sắp theo thứ tự từ điển. TEXT giữ số 0 đầu. Mỗi cột gắn ID bảng. Khóa ghép đọc theo thứ tự. Chọn bảng đích rồi lần FK ngược về mọi nguồn.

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

110 FK B L422–531, chiều và optionality theo từng cạnh. 41 CHECK nhóm theo ID và ví dụ biên. Không suy CHECK thay cho invariant nhiều hàng.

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
| TX1 | Xác nhận receipt sau khi có byte/proof và xác định lần giao. Kiểm length, byte, identity, revision và biên theo parent. Retry cùng ý định không tạo giao mới | Hai giao thật có hai receipt · retry cùng request không phát sinh receipt thứ hai |
| TX2 | C4 chốt manifest bất biến gồm source slots, expectation, receipt/projection, claims/changes, rule/map/config. Kiểm chuỗi root, predecessor, membership và đối inventory độc lập | T1 có claim mới · T0 vẫn ghim input cũ. Sai scope/view hoặc claim đến sau T chưa đủ tư cách |
| TX3 | C2/C4 đối tập và interval tại §13 · phân hoạch 45/25 · tại chốt mỗi Candidate có 1..n occurrence cùng phía và đúng 1 Unit · Unit không có Candidate phải có căn cứ riêng | Hai record + một vùng mờ được giải trình · một vị trí nằm cả nhánh gán và hold hoặc bị mất sẽ chặn chốt |
| TX4 | C3/C4/C5 đối sáu chiều, một outcome/basis, tối đa một primary, selector/lineage đủ, tập 37/38 đúng grain và số ở 36 khớp tư cách/giới hạn | Đủ sáu chiều, một outcome/basis, member và restriction. Thiếu nguồn có thể chốt bản quan sát · số toàn kỳ tiếp tục withheld |
| APP1 / APP2 | Authority, hiệu lực, availability, mục đích, phần thay/rút · kiểm typed key, namespace, alias, scope, membership và uniqueness khi resolve | Hai lời cùng khoản giữ riêng · alias có chứng cứ về cùng site. Thiếu issuer hoặc sai manifest giữ mở |
| VER1 | Round-trip, restore, enforcement từng connection, lỗi giữa chừng và tái đọc lịch sử là bằng chứng runtime còn cần | Chờ round-trip, FK từng connection, crash/retry, restore, UI/export |

14 index hỗ trợ 16 AP. Kiểm bằng đường truy và selector, chưa đo query plan.

| Index | Thứ tự cột | Index | Thứ tự cột |
| --- | --- | --- | --- |
| I01 | 04(x,d) | I08 | 14(p,cutoff,m) |
| I02 | 25(s,o,v) | I09 | 05(d,q) |
| I03 | 25(s,k,v) | I10 | 37(s,h,kpi,measure) |
| I04 | 24(s,u,k) | I11 | 35(s,l,check_code) |
| I05 | 32(s,l,u,code) | I12 | 36(s,publication,kpi,measure) |
| I06 | 34(s,input,input_attr,target,target_attr) | I13 | 34(s,target,target_attr,edge_no) |
| I07 | 18(m,version_label,g) | I14 | 45(v,s) |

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

R05/R06 B L200–201. Draft vẫn tuân PK/FK/UNIQUE/CHECK và typed shape của từng row. Tại TX3 mới bắt buộc hoàn chỉnh tập. Occurrence → Candidate luôn 0..1. Candidate → occurrence draft 0..n, committed 1..n cùng phía. Candidate → Unit draft 0..1, committed đúng 1. Scope Unit có thể không có Candidate nếu có proof nghiệp vụ độc lập.

**T1 · B L598 và các vai trò thời gian**

| Vai trò | Register hiện hành |
| --- | --- |
| Raw event time | I/P-006 ở 08.literal + byte/locator · `25.event,zone,offset_literal,precision_literal,time_state` bảo toàn cách hiểu |
| Business instant/date | `25.instant?` UTC chính tắc · `25.business_date?` theo phía, `02.period_c?` theo khai báo. Ngày địa phương và kỳ không thay cho elapsed |
| Evidence | `10.observed?/available?` · `12.effective_from?/effective_to?/observed?/available?`. APP1 kiểm cả hiệu lực và lúc evidence đã sẵn có |
| Intake/technical | `04.observed?`, `07.received`, `19.started/ended?`, `20.sealed?`, `34.verified_at?`, `39.seen` |
| Cutoff/version | `14.cutoff`, `18.version_label/previous_s`, 20.s, 17/42 ghim claim/change · predecessor là quan hệ version |
| Exact duration | `27/36/37.elapsed?`, giây thập phân chính tắc theo T1. Giữ dấu, tổng khoảng và H khi cần bình quân |

[Về mục lục](#muc-luc)

<a id="fd1-11"></a>

## 11. Source, Raw, DQ and Evidence Validation

Đối từng slot I/P dự kiến với export x, delivery d, receipt r và artifact. Chỉ receipt thật có byte. Vắng khác file chỉ header và khác file lỗi. Đảo AP01 từ 20 → 19 → 18 → 14 → 44(m,r,j), rồi 07 → 43(r,j) → 08(j,locator) bằng U08(j,locator). Một r có hai parser version phải đọc lại đúng j. Mọi vị trí có ledger 45 theo snapshot, chỉ occurrence đủ định danh mới đi 25. Giữ opaque theo đoạn, không tạo số record giả.

**CF-004F-03 · Hai lỗi header cần phân biệt**

- S52 / SC-18a thiếu cột currency. Giữ header gốc và locator, không tự suy diễn cột. Đoạn byte [34,43) → [34,34), 6 OUT. W L228,381,413 ↔ E L2278,2364,2433.
- S53 / SC-18b thiếu currency đồng thời có hai cột amount. Giữ cả hai vị trí và raw, không tự chọn cột. Đoạn byte [35,43) → [35,41), 8 OUT. W L229,382,414 ↔ E L2279,2365,2434.

Chặn diễn giải và công bố đại lượng phụ thuộc cột lỗi. Chỉ trình phần độc lập đủ căn cứ và đúng quyền. Hai ca không cấp quyền sửa nguồn hay thay fixture DQ-02.1.

11 nhóm, 16 subcheck. Đối riêng đạt và lỗi, 32 nhánh có 47 locator (+23, −24) của DQ, không tương đương 47 fixture runtime. DQ-02.1 DIRECT FIXTURE GAP theo R L264. DQ là phát hiện tại site, không tự chuyển thành outcome.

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

**C L388–397 · Nội dung · I — Internal Transactions**

| Nội dung | I — Internal Transactions | P — Provider Settlements |
| --- | --- | --- |
| Chủ nguồn | Chủ dữ liệu nội bộ | Chủ dữ liệu đối tác |
| Source file demo | `internal_transactions.csv` | `provider_settlements.csv` |
| Grain | Một occurrence của bản I | Một occurrence của bản P |
| Identity | Export I, version, lần giao, phạm vi | Export P, version, lần giao, phạm vi |
| Ý nghĩa tiền | Cần M xác nhận | Cần M, phân biệt gross/actual net |
| Trạng thái | S-I | S-P |
| Mốc thời gian | M xác nhận sự kiện I | M phân biệt thanh toán và quyết toán |
| Receipt | Riêng từng lần giao I | Riêng từng lần giao P |

**C L457–470 · Input · Raw preservation**

| Input | Raw preservation | Receipt disposition | Assessment và publication |
| --- | --- | --- | --- |
| File 0 byte | Lưu artifact length 0 | Có thể thành công khi đủ TX1, ghi contract state | Không xác nhận kỳ rỗng từ length 0 |
| Header-only | Giữ header và byte | Có thể thành công | 0 data record trong projection, coverage kỳ xét riêng |
| Header không hợp lệ | Giữ header, ordinal, lỗi | Có thể thành công khi locator lỗi đầy đủ | Hoãn diễn giải phần phụ thuộc |
| UTF-8 lỗi | Giữ nguyên byte, interval không decode được | Có thể thành công khi giải trình được vùng | Không tạo literal hợp lệ giả |
| CSV quote hỏng | Giữ vùng lỗi và interval | Có thể thành công | Record count bên trong vùng chưa xác định |
| Record đúng/lỗi xen kẽ | Lưu mọi record biết biên và vị trí lỗi | Có thể thành công | Tiếp tục phần độc lập đủ căn cứ |
| Vùng opaque | Giữ root interval, parse_error và vị trí xác định được | Có thể thành công khi inventory giải trình đủ byte | Không suy 0 record, không tạo Candidate từ vùng mờ |
| Thiếu proof | Giữ gói và raw đã nhận | Chưa xác nhận successful receipt | Chưa coi là nguồn đã xác nhận |
| Digest không khớp | Giữ byte thực nhận và discrepancy | Không xác nhận payload kỳ vọng đã giao đúng | Chờ phân xử proof và dữ liệu |
| Missing file | Giữ khai báo dự kiến khi có | Không tạo receipt | Giữ missing slot và restriction |
| Evidence-only | Bảo toàn artifact và locator chứng từ | Xác nhận đúng phạm vi evidence, không receipt CSV giả | APP1 vẫn xét authority riêng |
| Projection bổ sung về sau | Giữ r và artifact gốc | Không phát sinh receipt lần giao mới | j mới, snapshot cũ vẫn ghim j cũ |

**C L537–543 · Operation · Preconditions và linkage**

| Operation | Preconditions và linkage | Tác động tại T | Manifest và lịch sử |
| --- | --- | --- | --- |
| ADD | Claim mới có identity, item, purpose và căn cứ | Xét quyền dùng cho phần bổ sung | Ghim c/ch phù hợp, giữ bản trước |
| KEEP | Resolve được claim còn hiệu lực từ bản trước | Duy trì phần được xác nhận | Không sao đè nội dung gốc |
| REMOVE | Có căn cứ rút và đúng `predecessor_c`/part | Ngừng sử dụng phần bị rút từ lúc có hiệu lực | Giữ claim cũ và operation |
| REPLACE | Có claim thay, predecessor và phần bị tác động | Thay riêng phần được phép, kiểm lại authority | Ghim cả căn cứ thay đổi, không hồi tố |
| CONFLICT | Có lời liên quan cùng đích và nội dung trái nhau | Ngừng dùng phần tranh chấp để xác nhận | Giữ cả lời, trạng thái và resolution sau này |

**C L566–579 · Endpoint/relationship · Physical evidence**

| Endpoint/relationship | Physical evidence |
| --- | --- |
| CLAIM | F33.14 → 12.c |
| UNIT | F33.5 → 23(s,u) |
| DIMENSION | F33.6 → 26(s,u,dim) |
| FINANCIAL_ITEM | F33.10 → 28(s,f) khi có khoản thực |
| PAIR_QUANTITY | F33.15 → 27(s,u,quantity) |
| METRIC | F33.17 → 36(s,kpi,measure) |
| CONTRIBUTION | F33.18 → 37(s,kpi,measure,h) |
| Basis target | F34.1 → 33(s,h) |
| Basis input | F34.2 → 33(s,h) |
| Contribution → metric | F37.1 |
| Contribution → member | F37.2 |
| Cause → contribution/input/issue | F38.1–3 |

**C L690–697 · Loại vị trí · 08**

| Loại vị trí | 08 | 45 | 25 | Candidate |
| --- | --- | --- | --- | --- |
| Header | Có | Có ở root | Không | Không |
| Record hợp lệ | Có | Có | Đúng một tại chốt | Theo assignment |
| Record literal lỗi | Có | Có | Đúng một tại chốt | Có thể gán khi độc lập đủ căn cứ |
| Record chưa gán | Có | Có | Đúng một tại chốt | Không |
| Opaque region | Có | Có | Không | Không |
| Sub-position cần rà riêng | Có | Có theo contract | Kế thừa record | Không tạo thêm Candidate |

AP08 · Từ chứng từ qua 11 → 12 → 33 → 34, kiểm issuer, object, item, version, hiệu lực và khả dụng tại T. I06 34(s,input,input_attr,target,target_attr) giữ cả hai selector. I13 34(s,target,target_attr,edge_no) trả đúng từng cạnh về source. Đảo từ basis về phiếu, kể cả claim không được chọn. Cùng issuer không triệt tiêu hai lời mâu thuẫn. Giữ thứ tự, purpose, rule, mapping và restriction. Thiếu nguồn hoặc khác version chặn adoption. B L1484–1506,1526–1533 ↔ [F-D1 §19](#fd1-19).

[Về mục lục](#muc-luc)

<a id="fd1-12"></a>

## 12. Candidate, Matching and Unit Validation

P07–10. Không trim, ép số, bỏ duplicate hoặc ghép nhờ số tiền gần nhau. Ghim định danh hệ mã H và proof G/L/X. Giữ Original, occurrence, Candidate, Unit là bốn grain. Đối xuôi từ ledger, ngược từng member tới đúng raw. Ở S13 và S14 cùng hai occurrence P nhưng khác bằng chứng và phân hoạch. Kiểm lại t0 ở [F-W03](#f-w03). S57 chỉ giữ I2 ở raw hold. Không biến nó thành single để cân tổng.

**C L658–663 · Evidence · Nội dung xác nhận**

| Evidence | Nội dung xác nhận | Điều không được suy |
| --- | --- | --- |
| H | Hệ mã chung và phạm vi sử dụng reference | Cùng chuỗi tự động liên kết |
| G | Ghi nhận nguồn gốc được định danh | Cùng transaction_id ở mọi export |
| L | Quan hệ lần xuất hiện với gốc và integrity | Cùng G tự động nguyên vẹn |
| X | Sự kiện, ghi thừa hoặc sự kiện độc lập | Có X tự động giải quyết Matching |

**C L665–678 · Tình huống · Xử lý P07–08**

| Tình huống | Xử lý P07–08 | Tư cách Candidate | Phần giữ mở |
| --- | --- | --- | --- |
| Occurrence duy nhất có đủ căn cứ | Giữ v và gốc nếu xác minh được | Một Candidate khi đủ điều kiện gán | Không suy counterpart |
| Nhập lại nguyên vẹn | Đối G, L, thuộc tính nghiệp vụ và conflict | Nhiều occurrence cùng một Candidate | Giữ tất cả locator |
| Cùng gốc, nội dung thay đổi | Giữ các version và khác biệt | Không tự tính chung | `DUP_CHANGED`, phiên bản đại diện |
| Hai gốc cùng reference | Giữ Original riêng | Candidate riêng | Matching cạnh tranh nếu có |
| Trùng thật có X | Xác nhận cùng sự kiện và ghi thừa | Giữ tất cả Candidate | Không tự xóa hoặc chọn đại diện |
| Hai sự kiện độc lập | Ghi X riêng từng giao dịch | Candidate riêng | Phân bổ counterpart nếu còn thiếu |
| Nghi vấn | Giữ giả thuyết và mọi vị trí | Giữ riêng khi vẫn định vị được ứng viên | `DUP_SUSPECT` khi đủ dấu hiệu |
| Thiếu identity | Giữ raw và trạng thái gốc | Chỉ gán khi đủ căn cứ độc lập, nếu không raw hold | Chờ G hoặc bằng chứng tương ứng |
| Thiếu L | Không xác nhận nguyên vẹn | Không gộp các ứng viên chưa giải quyết | Cần L ở version sau |
| Có X nhưng còn cạnh tranh | Giữ kết luận Duplicate độc lập | Giữ nhóm cạnh tranh | Cần evidence phân bổ |
| Conflict | Rút kết luận phụ thuộc | Giữ mọi ứng viên chưa được giải quyết | E_CONFLICT khi đúng trigger |
| Evidence sau T | Lưu version chứng từ | Không thay membership cũ | Assessment mới |

**C L699–705 · Quan hệ · Draft**

| Quan hệ | Draft | Committed |
| --- | --- | --- |
| Occurrence → Candidate | 0..1 | 0..1 |
| Candidate → Occurrence | 0..n | 1..n cùng phía |
| Candidate → Unit | 0..1 | Đúng 1 |
| Unit → Candidate | 0..n | Theo loại Unit và bằng chứng membership |
| Scope Unit → Candidate | Có thể rỗng | Có thể rỗng khi đủ căn cứ riêng |

**C L722–737 · Tình huống · Disposition**

| Tình huống | Disposition | Kết quả và điều kiện chuyển rà |
| --- | --- | --- |
| 1:1 đủ căn cứ | Pair Unit | Chuyển sáu chiều |
| 1:N | Open group | M_MULTI khi đủ trigger |
| N:1 | Open group | M_MULTI |
| N:N | Open group | M_MULTI |
| Nhóm cạnh tranh liên thông | Một Unit cho thành phần cạnh tranh chưa giải quyết | Giữ tất cả Candidate và evidence |
| Một phía có mã tin cậy | Single Unit | M_NO_P hoặc M_NO_I nếu tập đối diện đã rà |
| Reference thiếu | Single hoặc group có căn cứ khác | M_REF |
| Hai reference rỗng | Không lập cạnh chỉ vì cùng rỗng | Giữ riêng khi không có evidence liên hệ |
| Reference bằng, thiếu H | Không lập cặp | Hai single nếu không có căn cứ nhóm khác, M_KEY |
| Khác hệ mã | Không suy M_REF hay cặp theo chuỗi | Rà identity và giới hạn H |
| Thiếu counterpart trong tập đã rà | Giữ Unit một phía | Ghi đúng phạm vi tìm |
| Thiếu toàn bộ nguồn | Giữ tình trạng thiếu nguồn | Không suy vắng giao dịch đối ứng trên toàn kỳ |
| Có chứng từ phân bổ | Đánh giá lại đúng cạnh được xác nhận | Pair chỉ sau khi hết cạnh tranh |
| Membership thay đổi | Ghi s mới, dẫn predecessor | Giữ tập cũ và chứng cứ thay đổi |

[Về mục lục](#muc-luc)

<a id="fd1-13"></a>

## 13. Assessment, Financial Integrity and Timing

Lần riêng sáu chiều từ endpoint, applicability và bằng chứng về assessment. Không gán bằng 0 khi thiếu, không bù chéo Fee và Adjustment. Cùng VND và cùng basis mới xét trực tiếp. Phân biệt signed với abs, tránh overflow và làm tròn trung gian. Bridge giữ từng economic item và proof J0, không cộng một item theo số claim. Đối Δ, r và Timing với đúng member và version.

| Chiều | Input cần kiểm | Failure cần phát hiện |
| --- | --- | --- |
| Matching | H, literal, candidate graph | Ghép khi thiếu H hoặc còn cạnh tranh |
| Duplicate | G/L/X, nguyên vẹn, event | Giảm occurrence không có proof |
| Source Status | S-I/P, hiệu lực tại T, B | So raw text thay cho nghĩa |
| Amount | Currency, direction, basis M và raw | Coercion hoặc so khác miền |
| Fees | Gross/net, Fee, J, item identity | Nhân claim hoặc suy J0 |
| Timing | Cặp, event, zone, precision | So sai instant hoặc làm tròn trước |

**C L751–758 · Chiều · 1. Applicability**

| Chiều | 1. Applicability | 2. Eligibility | 3. Evidence | 4. Input grain | 5. Xử lý | 6. Kết quả | 7. Thiếu, sai, conflict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Matching | Candidate-bearing Unit và phạm vi liên quan | H, tư cách và không cạnh tranh khi ghép | H, reference, G/L/X khi ảnh hưởng, tập Candidate | Candidate set trong s | Phân hoạch §11 | Pair hợp lệ, single, open group hoặc chưa đủ căn cứ | Không ép cặp, scope-only có thể NA |
| Duplicate | Occurrence và nhóm có thể liên quan | Đủ chứng minh theo loại nhận định | G,L,X, raw version, từng occurrence | Occurrence/gốc/sự kiện | Resolve G/L/X §10 | Nguyên vẹn, thay đổi, trùng thật, độc lập, nghi vấn | Giữ giả thuyết, thiếu identity |
| Source Status | Diễn giải từng phía và so trên cặp hợp lệ | Kmap tại T, B khi so | Raw, S-I/S-P, B khi cần, T, event | Field phía và cặp | MAP-D rồi ma trận §16 | Normalized status và compatibility | UNKNOWN, conflict, NA ở phép so không có cặp |
| Amount | Cặp hợp lệ, cùng sự kiện và miền trực tiếp | Đủ miền trực tiếp §13 | Hai amount, M, currency, unit, direction, basis | Hai trị số của cặp | I − P và độ lớn | Δ, d, bằng hoặc lệch | Missing, invalid, basis unresolved hoặc outside |
| Fee/Adjustment | Giao dịch có mô hình cần cầu nối | Đủ từng phần §14 | G,N,M,F,J, từng economic item và claim | Khoản và cặp | G − Fee + J rồi trừ N | Expected Net, r và classification | Thiếu, conflict, NA khi so trực tiếp |
| Timing | Cặp 1:1, cùng sự kiện thanh toán | Cùng event, zone và precision §15 | Timestamp, M, source convention, zone, precision | Mốc từng phía, cặp | UTC P − I | Δt và trong/ngoài ngưỡng | Thiếu dữ kiện, conflict hoặc NA |

**C L760–767 · Chiều · 8. Dependency**

| Chiều | 8. Dependency | 9. Reason và vị trí | 10. Outcome | 11. KPI | 12. Lineage | 13. Phương pháp |
| --- | --- | --- | --- | --- | --- | --- |
| Matching | P07–09 | M_REF, M_NO_I/P, M_KEY, M_MULTI, raw/group | Thiếu liên kết thường dẫn DT04, vẫn giữ X độc lập | KPI01–08, miền cặp | AP02–05 | Lần competition WT02–05 |
| Duplicate | Identity và relationship có căn cứ | DUP_TRUE/SUSPECT/CHANGED, occurrence/group | DUP_TRUE có thể làm basis X, nghi vấn giữ mở | KPI01/03/07/08 | G/L/X→25/26 | Đối cùng gốc và khác event WT04–05 |
| Source Status | Event và status proof | S_DIFF, S_NONFINAL, S_UNKNOWN, field/cặp | S_DIFF và FAILED cuối đủ căn cứ có thể tạo X | KPI01–07 | 25→26→29 | Lần hai phía theo T WT11 |
| Amount | Cặp và miền tiền | A_VALUE ở dòng, A_BASIS/A_DIFF ở cặp | A_DIFF đủ điều kiện tạo X | KPI08/09/13 | 08→25→27 | So signed và độ lớn WT06 |
| Fee/Adjustment | Mô hình và chứng từ từng khoản | F_PART, F_UNEXP, F_MISSING, E_CONFLICT | F_PART/F_UNEXP có thể tạo X, full cần xét DT05 | KPI08/10/11/13 | AP09 | So khoản, J0 và cause WT07–09 |
| Timing | Cặp, event và trục thời gian | T_DATA, T_OUT, mốc hoặc cặp | T_OUT đủ điều kiện tạo X | KPI12/13 | 25→27→26 | Lần hai biên UTC WT09–10 |

**C L793–801 · Điều kiện · Output**

| Điều kiện | Output |
| --- | --- |
| Đủ căn cứ và Δ = 0 | Exact match về chiều Amount |
| Đủ căn cứ và Δ ≠ 0 | A_DIFF, ghi signed và absolute |
| Hai số bằng nhau, thiếu basis | Chưa xác định phép so |
| Gross/Net cần cầu nối | Δ trực tiếp ngoài miền khi đã xác nhận mô hình |
| Amount sai hoặc thiếu | Giữ A_VALUE ở vị trí phù hợp, không tính Δ |
| Currency khác đã xác nhận | Ngoài miền Δ trực tiếp, giữ A_BASIS khi đúng điều kiện |
| Chưa có cặp | Phép so cấp cặp NA |

**C L805–815 · Giai đoạn · Representation**

| Giai đoạn | Representation | Kiểm soát |
| --- | --- | --- |
| Raw | 01.bytes,08.literal | Không sửa chuỗi gốc |
| Parsing | Chuỗi đã giải mã CSV | Không tự trim hay sửa ký tự |
| Validation | Giá trị nguyên khi đầy đủ miền | Bảo toàn ký hiệu và reason của lỗi |
| Canonicalization | TEXT số nguyên thập phân chính tắc | Một dạng zero, dấu âm khi hợp lệ |
| Arithmetic | Số nguyên exact | Không binary floating-point |
| Storage | 25.amount,27.money,28.money | Đúng grain và state |
| Contribution | 37.money | Một amount của member đủ tư cách |
| Aggregate | 36.money | Cộng chính xác theo miền |
| Display/export | Trị số chính xác và đơn vị VND | Formatting ở bước cuối, vẫn phục hồi trị số |

**C L831–842 · ID · Tình huống và trạng thái evidence**

| ID | Tình huống và trạng thái evidence | Phần kết luận được | Phần giữ mở | Classification / Reason | Không được suy diễn | Căn cứ và locator |
| --- | --- | --- | --- | --- | --- | --- |
| M01 | Mô hình hợp lệ, hồ sơ đầy đủ, hết conflict, r=0 | Cầu nối giải thích đủ | Outcome còn phụ thuộc các chiều khác | FULLY_EXPLAINED, không F_PART/F_UNEXP | Tự gán EXPLAINED từ r=0 | Frozen SC-08a L351, SC-00 L266–267, BR L242 |
| M02 | Khoản đã xác minh giải thích một phần, còn dư có căn cứ | Phần đã giải thích và phần còn phải rà | Nguyên nhân của phần dư | PARTIALLY_EXPLAINED, F_PART | Gán UNEXPLAINED chỉ vì còn dư | Historical UA-B06 L299, DT L87 |
| M03 | Hồ sơ đủ xác nhận không khoản nào giải thích khoảng cách | Phần chênh chưa có khoản giải thích | Nguyên nhân cần điều tra thêm | UNEXPLAINED, F_UNEXP | Đồng nhất với thiếu phiếu | Historical UA-B22 L315, BR L242, DT L88 |
| M04 | Thiếu phiếu Fee bắt buộc | Giữ Gross, Actual Net và chứng từ độc lập | Fee, Expected Net và r phụ thuộc | INSUFFICIENT_EVIDENCE, F_MISSING khi áp dụng | Suy Fee từ G−N hoặc gán Fee=0 | Historical UA-B05 L298, Frozen SC-07b L349 có thiếu F và J |
| M05 | Thiếu chứng từ Adjustment cần xác nhận | Giữ Fee và dữ kiện độc lập đã đủ | J và r phụ thuộc | INSUFFICIENT_EVIDENCE, F_MISSING khi áp dụng | Suy J=0 | Historical UA-B20 L313, DD L121, Frozen U1 L269 có thiếu F và J |
| M06 | Hai phiếu cùng khoản mâu thuẫn | Xác nhận conflict, giữ phần độc lập | Khoản tranh chấp và r liên quan | INSUFFICIENT_EVIDENCE, E_CONFLICT | Tự ưu tiên phiếu mới hoặc cộng hai lời | Frozen SC-08b/c/d L352–354, UA-B26 L325–327 |
| M07 | Hai phiếu chứng minh cùng một economic item | Một khoản đủ tư cách, giữ hai phiếu | Phụ thuộc khác nếu chưa đủ | Theo toàn bộ căn cứ. SC-08a là FULLY_EXPLAINED | Nhân khoản hoặc contribution | Frozen SC-08a L351, DQ V17/V18 L152–153, B L1515 |
| M08 | Hai economic items độc lập cùng giá trị | Giữ hai identity và xét riêng từng khoản | Khoản nào thiếu evidence vẫn giữ mở | Classification theo từng cặp đủ điều kiện | Gộp hai khoản chỉ vì bằng số tiền | Frozen W L324, Technical B L592, KPI L309 |
| M09 | Một giả thiết cho r=0 nhưng hồ sơ thiếu hoặc tranh chấp | Chỉ ghi giả thiết và chứng từ hiện có | Residual chính thức và kết luận phụ thuộc | INSUFFICIENT_EVIDENCE, F_MISSING hoặc E_CONFLICT theo thiếu sót thực | FULLY_EXPLAINED từ giả thiết thuận lợi | Frozen SC-08b L352, UA-B26 L327, BR L226 |
| M10 | Có chứng từ bổ sung hoặc căn cứ cũ mất hiệu lực | Giữ lịch sử, xác định phần còn đủ căn cứ | Khoản và kết luận bị ảnh hưởng | Xét lại theo BR-B-05. Conflict ảnh hưởng chưa giải quyết giữ INSUFFICIENT_EVIDENCE | Hồi tố trái snapshot hoặc mặc định bản mới có ưu tiên | Rule BR L226,244, Historical UA-B26 L325–327, Frozen SC-09 L355 minh họa thay đổi basis |

**C L854–862 · Evidence · Dữ kiện**

| Evidence | Dữ kiện | Kết quả kế thừa |
| --- | --- | --- |
| UAT-B06 | G=500000, N=495000, F=3000, J=0 | r=2000, PARTIALLY_EXPLAINED, F_PART |
| UAT-B22 | G=500000, N=495000, F=0, J=0 có xác nhận | r=5000, UNEXPLAINED, F_UNEXP |
| UAT-B26 | Hai lời xung đột cùng khoản | INSUFFICIENT_EVIDENCE dù một giả thiết cho r=0 |
| SC-08a | Hai phiếu cùng khoản Fee 5000, J0 có căn cứ | Một khoản, r=0, FULLY_EXPLAINED |
| SC-08b | Hai giả thiết residual 0/2000 | Chưa có r xác nhận |
| SC-08c | Fee tranh chấp, Timing ngoài ngưỡng | X do Timing, primary E_CONFLICT |
| SC-08d | Fee độc lập 1000, J tranh chấp | Giữ Fee, r giả thiết +200/−200, r chính thức mở |

**C L870–876 · Trường hợp · 28 financial_item**

| Trường hợp | 28 financial_item | 37 money member | 37 coverage member | Metric |
| --- | --- | --- | --- | --- |
| J0 có chứng từ đầy đủ | Không tạo item giả | Không tạo | UNIT đủ | 0 VND phần đã xác nhận |
| Có hai adjustment +200 và −200 | Hai khoản | Hai member | Theo cặp và proof | Tổng signed 0 |
| Chưa có item, thiếu chứng từ J0 | Chưa xác định khoản | Không tạo giá trị giả | UNIT thiếu nếu trong miền | Chưa xác định |
| Adjustment ngoài miền | Không suy khoản | Không tự tạo | Outside | N/A |
| Có claim conflict | Giữ claim và descriptor hợp lệ | Không cộng giá trị chưa xác nhận | Thiếu ở phần ảnh hưởng | Hạn chế |

**C L880–889 · Thuộc tính · F1**

| Thuộc tính | F1 | F2 | U1 |
| --- | --- | --- | --- |
| Raw pair | I/3,P/8 | I/8,P/7 | I/6,P/4 |
| Fee evidence | EV-040/f.1 | EV-041/f.1 | Thiếu |
| Economic Fee item | IT-027 | IT-084 | Chưa xác định |
| Fee | 1000 VND | 1000 VND | Chưa xác định |
| J0 evidence | EV-042/j.1 | EV-043/j.1 | Thiếu |
| Số khoản J xác nhận phát sinh | 0 | 0 | Chưa xác định |
| Tổng J đã xác nhận | 0 VND | 0 VND | Chưa xác định |
| Residual | 0 VND | 0 VND | Chưa xác định |

DEC-005 · Chỉ xét cùng sự kiện thanh toán, semantics, timezone, offset, precision và đủ căn cứ so sánh. Chuẩn hóa hai instant có authority, giữ dấu P − I. abs(P − I) ≤ 172800 giây (48 giờ liên tục, kể cả hai biên). Không mặc định zone cho dữ liệu không rõ. Nếu chưa đủ căn cứ C3 giữ mở, không cấp giá trị Timing so được cho C5. C6 hiển thị giới hạn.

**C L905–915 · Bước · Dữ liệu và xử lý**

| Bước | Dữ liệu và xử lý |
| --- | --- |
| Raw | Giữ 08.literal, byte, offset và số chữ số phần lẻ |
| Resolve semantics | Xác định sự kiện theo M và chứng từ nguồn |
| Validate | Kiểm ngày, giờ, zone, precision và authority |
| Normalize | Quy về UTC instant chính tắc |
| Preserve | Giữ `event,zone,offset_literal,precision_literal,instant,business_date,time_state` |
| Compare | Dùng comparator chính xác cho hai instant |
| Store duration | `27.elapsed` theo giây thập phân chính tắc |
| Aggregate | `37.elapsed`, `36.elapsed` và mẫu H khi áp dụng |
| Display | Giữ hướng, đơn vị, độ chính xác và ngày riêng từng phía |

**C L921–931 · Δt, giây · Classification**

| Δt, giây | Classification | Evidence class |
| --- | --- | --- |
| −172801 | Ngoài | B, SC-10d |
| −172800.001 | Ngoài | C |
| −172800 | Trong | B, SC-10c |
| −172799.999 | Trong | C |
| 0 | Trong | A/B khi có assertion tương ứng |
| +172799.999 | Trong | C |
| +172800 | Trong | B, SC-10a |
| +172800.001 | Ngoài | C |
| +172801 | Ngoài | B, SC-10b |

**C L933–942 · Điều kiện · Hành vi**

| Điều kiện | Hành vi |
| --- | --- |
| Thiếu zone và chưa có quy ước được duyệt | Giữ raw, không tạo instant đủ tư cách |
| Precision chưa đủ kết luận | Giữ precision thực và lý do |
| Mốc sai loại sự kiện | Không tính Δt cho phép so thanh toán |
| Hai mốc khác ngày | Giữ cả hai ngày, chỉ xét elapsed khi đủ |
| Khác tháng hoặc kỳ | Không tự tạo T_OUT |
| Ngày không tồn tại | Giữ literal và invalid state |
| Conflict về semantics | Giữ mọi claim, E_CONFLICT nếu đúng trigger |
| Evidence đến sau T | Hẹn assessment mới |

[Về mục lục](#muc-luc)

<a id="fd1-14"></a>

## 14. Decision Table, Outcome, Reason and Site

Đối MAP-D theo nguồn, sau đó tổ hợp trạng thái và thứ tự loại trừ DT. Chốt một outcome cho Unit đủ điều kiện. Đảo riêng basis quyết định và Reason theo site, không dùng tier hiển thị để thay precedence. S21 cho thấy primary có thể khác basis. DT L104–108 ↔ C L1002–1010.

| Outcome | Điều kiện |
| --- | --- |
| RECONCILED | Thuộc demo, cặp hợp lệ, duplicate đã giải quyết, hai nguồn xác nhận cùng thanh toán thành công tại T, so tiền trực tiếp cùng cơ sở d=0 và Timing trong ngưỡng |
| EXPLAINED | Cùng điều kiện cặp, nguồn và Timing; mô hình thu yêu cầu cầu nối, chứng từ đầy đủ và hợp lệ cho toàn bộ khoản, dư bằng 0 |
| EXCEPTION | Đã xác nhận thuộc phạm vi và còn ít nhất một ngoại lệ độc lập với căn cứ hợp lệ |
| INCONCLUSIVE | Phạm vi chưa rõ, hoặc trong phạm vi nhưng chỉ còn nghi vấn, thiếu bằng chứng, mâu thuẫn hay khoảng trống quy tắc |
| OUT_OF_SCOPE | Có chứng cứ xác định đối tượng ngoài phạm vi DEC-001 cho chính đơn vị tại lần rà |

**C L954–971 · ID · Phía**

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

**C L975–981 · I ↓ / P → · SUCCESS**

| I ↓ / P → | SUCCESS | FAILED | PENDING | CANCELLED | UNKNOWN |
| --- | --- | --- | --- | --- | --- |
| SUCCESS | SS | DB | DB | DB | UN |
| FAILED | DB | FF | DB | DB | UN |
| PENDING | DB | DB | PP | DB | UN |
| CANCELLED | DB | DB | DB | CC | UN |
| UNKNOWN | UN | UN | UN | UN | UN |

**C L1002–1010 · Step · DT**

| Step | DT | Trigger và precondition | Exclusion | Outcome / basis | Quan sát và tác động |
| --- | --- | --- | --- | --- | --- |
| 1 | DT-D-02 | Có chứng từ xác nhận ngoài DEC-001 | Scope chưa rõ | OUT_OF_SCOPE, chứng từ phạm vi | Giữ raw và căn cứ, tách O |
| 2 | DT-D-01 | Scope UNKNOWN | Đã xác nhận I hoặc O | INCONCLUSIVE, câu hỏi phạm vi | Giữ dấu hiệu độc lập, Uq |
| 3 | DT-D-03 | Trong phạm vi, có ít nhất một ngoại lệ đủ căn cứ còn hiệu lực | Chỉ có nghi vấn hoặc dấu hiệu đã bị rút | EXCEPTION, toàn bộ căn cứ X còn hiệu lực trong một basis | Giữ xung đột và thiếu khác, X |
| 4 | DT-D-01 | Trong phạm vi, không có X độc lập, logic tự phủ định hoặc model/policy thực sự chưa bao phủ, kể cả khi không còn nhánh đủ điều kiện | Thiếu dữ kiện đã có nhánh 04 | INCONCLUSIVE, model gap | Ghi MODEL_GAP khi đúng trigger, trình PO |
| 5 | DT-D-04 | Trong phạm vi, có thiếu, nghi vấn hoặc chờ đã mô hình hóa | Còn X hợp lệ hoặc gap cần step 4 | INCONCLUSIVE, dependency chưa đủ | Uᵢ, chuyển rà |
| 6 | DT-D-05 | Trong phạm vi, sạch, cần cầu nối hợp lệ và FULLY_EXPLAINED | Thiếu một điều kiện sạch hoặc không cần cầu nối | EXPLAINED, chứng từ gross/net, Fee/J và r | F, giữ proof |
| 7 | DT-D-06 | Trong phạm vi, sạch, so trực tiếp cùng cơ sở d=0 | Cần cầu nối hoặc thiếu điều kiện sạch | RECONCILED, cặp, tiền, status, timing | S |

**C L1052–1074 · Reason · Tier**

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

[Về mục lục](#muc-luc)

<a id="fd1-15"></a>

## 15. KPI, Contribution and Publication Validation

KPI-01–13 dùng tập member tại đúng scope/C/T và snapshot. Xem §19 để tra từng contribution, site, numerator, denominator và loại trừ. K07 giữ primary P, mọi mã A và occurrence tại site V tách population. K08 tách observed và verified theo basis. K10 cộng theo economic identity và giữ coverage Fee/J độc lập, J0 đòi proof. Không cộng số đã làm tròn hoặc gộp hai scope chồng lấn bằng phép cộng.

**C L1159–1173 · KPI · Population và grain**

| KPI | Population và grain | Measure, công thức | Eligibility và chống lặp | Publication và lineage | Đối chứng W từ PACK L311–327 |
| --- | --- | --- | --- | --- | --- |
| KPI-01 | Phân bố toàn bộ Unit, I/Q/O, Pair, group, single và outcome | Đếm distinct Unit từng tập, giữ NΩ/Nᵢ | Tách occurrence, Original, Candidate, transaction, Unit, code và site | 23/29→33→37→36, công bố theo scope | Ω=10, I/Q/O=8/1/1 |
| KPI-02 | Direct A, member Unit thuộc I | `100 × S/Nᵢ` | F/X/Uᵢ vẫn ở mẫu, Q/O ngoài | Mẫu 0 không xác định, KPI bổ sung | 4/8=50% |
| KPI-03 | Success B, member Unit thuộc I | `100 × (S+F)/Nᵢ` | X/Uᵢ giữ trong mẫu, không loại vì có lỗi | KPI chính DEC-007, hoãn toàn kỳ nếu thiếu nguồn | 6/8=75% |
| KPI-04 | Resolved C, member S/F/X | `100 × (S+F)/(S+F+X)` | Uᵢ/Q/O được chỉ rõ ngoài mẫu | Chỉ dùng so sánh, giữ version | 6/7≈85,71% |
| KPI-05 | Tỷ lệ ngoại lệ xác nhận | `100 × X/Nᵢ` | Một Unit X chỉ tính một lần dù nhiều Reason | 29→37, không lấy số code làm tử | 1/8=12,5% |
| KPI-06 | Unresolved và scope chưa rõ | `100 × Uᵢ/Nᵢ`, riêng `100 × (Uᵢ+Uq)/NΩ` | Giữ count Uᵢ/Uq, O thuộc mẫu overall | Hai measure riêng, không đổi mẫu | 1/8 và 2/10 |
| KPI-07 | Reason distribution trong Confirmed và Review | P(c), A(c), V(c) | Unit, Unit×code, Unit×code×site riêng, xử lý alias và thiếu primary | 30–32/34→37, công bố kèm population | Bảng P/A/V dưới đây |
| KPI-08 | Tổng tiền quan sát và nghiệp vụ đã xác minh | Tổng riêng I/P, gross/actual net, chiều, currency, unit | Một ghi nhận được chứng minh, hoặc cặp theo nhãn. Xem K08 | 21/25/34→37, giữ tranh chấp ở 38 | 800005,500000,297500 VND |
| KPI-09 | Direct discrepancy của cặp trong I | `ΣΔ`, `Σabs(Δ)` | Một cặp hợp lệ mỗi measure, thiếu trường trong miền là missing, khác miền là outside | 27→37, công bố phần đủ và coverage | +5 và 5 VND |
| KPI-10 | Verified Fee và signed adjustment | `ΣFee`, `ΣJ` riêng | Một economic item một lần, coverage theo cặp, J0 có proof | 28→33→37 và AP09, không tự tính khoản thiếu | 2000 và 0 VND phần đủ |
| KPI-11 | Residual và mức giải thích | `Σr`, `Σabs(r)`, counts đủ/thiếu và bốn classification | Cặp cầu nối, chỉ dùng r đã xác nhận | 26/27/28→37, loại giả thiết khỏi tổng | 0 và 0, hai FULL, một thiếu |
| KPI-12 | Timing coverage và phân bố | Trong/ngoài/thiếu, `ΣΔt/H`, `Σabs(Δt)/H`, `max abs(Δt)` | Cặp thuộc miền, một lần mỗi measure, H=0 giữ count | 25/26/27→37, T1 exact | 7/1/0, H=8 |
| KPI-13 | Coverage từng chỉ tiêu | `100 × n_đủ/(n_đủ+n_thiếu)` | Mỗi member thiếu một lần, nhiều cause giữ riêng, outside không vào mẫu | 37/38/35→36, mẫu 0 không xác định | Bảng coverage dưới đây |

**C L1196–1209 · Case · Điều kiện và evidence**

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

**C L1213–1224 · Case · Applicability và evidence**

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

**C L1289–1293 · Mức · Điều kiện**

| Mức | Điều kiện | Hành vi và điều kiện mở lại |
| --- | --- | --- |
| L1 · C3 | Thiếu M, J, hiệu lực hay event | Giữ mở kết luận phụ thuộc, tiếp tục phần đã đủ. Xét lại khi có căn cứ đúng T |
| L2 · C5 | Thiếu tập member, coverage hoặc quyền ở một measure | Giữ nhãn phần quan sát/đã xác minh, hoãn giá trị đầy đủ. Đối lại measure và cause |
| L3 · C5 | Thiếu nguồn hoặc không chứng minh đủ scope/kỳ | Hoãn công bố toàn kỳ. Kiểm lại inventory và phân hoạch đúng version trước khi công bố |

**C L1295–1305 · Trạng thái · Presentation contract**

| Trạng thái | Presentation contract |
| --- | --- |
| Tử 0, mẫu dương | 0,00% nếu đủ điều kiện công bố |
| Mẫu 0 | Không thể tính |
| Kỳ rỗng xác nhận | Count 0, tỷ lệ 0/0 không xác định |
| Miền tiền rỗng | Đếm 0 đối tượng, không tự gán tổng 0 VND |
| Mọi member áp dụng đều thiếu | Giữ count thiếu, tổng chưa xác định |
| Zero có chứng từ | 0 VND |
| Ngoài miền | Không áp dụng |
| Withheld | Ghi nguyên nhân và điều kiện mở lại |
| Observed partial | Hiển thị nhãn phần đã nhận và phạm vi |

**C L1307–1312 · Scenario · Hành vi bắt buộc**

| Scenario | Hành vi bắt buộc |
| --- | --- |
| SC-15a | Đủ xác nhận kỳ rỗng, Ω=0, B=0/0 không xác định |
| SC-15b | Thiếu P, chỉ quan sát dữ liệu phù hợp, chưa công bố B toàn kỳ |
| SC-17a | Ba tỷ lệ 1/3, tổng chính xác 100%, hiển thị 33,33% mỗi tỷ lệ và tổng hiển thị 99,99% |
| SC-17b | Giữ 1/32=3,125% chính xác, hoãn giá trị hiển thị cần quy ước midpoint |

Đối historical EU08 của E, không thay cho FU08. S13 B=0/1 → S14 B=1/1 → đọc lại S13 B=0/1. Không hồi tố quyền hay membership. S51 chỉ dùng exact 1/32 = 3,125% theo W380, chờ PO quyết định midpoint.

| Trường hợp | Kết quả thiết kế phải bảo toàn |
| --- | --- |
| SC-05/v1 | B=0/1 |
| SC-05/v2 | B=1/1 và reread v1=0/1 |
| SC-15a | B=0/0 chưa xác định |
| SC-15b | Thiếu P, hoãn KPI toàn kỳ |
| SC-16a | B=1/3 khi có cross proof |
| SC-16b | Tách báo cáo, B hợp chưa xác định |
| SC-16c | Khác version, giữ riêng context |
| SC-17a | Tổng exact 100%, tổng hiển thị 99,99% |
| SC-17b | Exact 1/32=3,125%, midpoint OPEN |

Chặn đóng khi trình observed hoặc partial như số toàn kỳ đã xác nhận, hoặc biến display tier thành priority, deadline hay SLA chưa được PO duyệt (D L7779–7782).

[Về mục lục](#muc-luc)

<a id="fd1-16"></a>

## 16. UI, Output, Export and Historical Read Validation

D L7099–7106 ↔ F3 L1954–1961. Bắt đầu ở vai trò, tìm JR, chọn wireframe và truy ngược đến M/FLD tại §09. Đối gói quyền trước hiển thị và trước xuất. Cột FU là phiếu cần chuẩn bị.

| Vai trò / đầu ra | Journey | Wireframe và đường truy | FU tương lai |
| --- | --- | --- | --- |
| NV / Results | JR01 | WF06→07, sáu chiều, Amount, Timing, outcome | 01,03,11 |
| NV / Exception | JR02 | WF04→08R→10L/P, V09 khi có Unit | 09 |
| NV / Trace | JR03 | Intake 03/04→10 hoặc committed 06→07T→10 | 05,11 |
| NV / Summary | JR04 | WF11→12, coverage và restriction | 07 |
| CV / Results | JR05 | V06→V07→V10 theo evidence, V08 có điều kiện | 06 |
| CV / Exception | JR06 | V08→V09, claim, basis và reason | 04,10 |
| CV / Trace | JR07 | 09T→10K/U/P/L/B, AP08 | 02,10,12 |
| CV / Summary | JR08 | WF11A–C→12→13D, overlap và version | 08,12 |

JR05 bắt đầu tại V06. V08 chỉ khi thuộc population (W chỉ X1,U1,Q1). Không đi thẳng 08D → V07. Dùng V09/V10 khi có liên kết, 09T khi phù hợp hoặc tìm lại ở V06. U03-A–C theo DW06, D/E theo DW24. DW17/19 có NV và CV, U13 chỉ CV. Đối D L606,7233 thay cho đọc tắt. EX-B chỉ xuất phần được phép, kèm context, coverage, version và restriction. Kiểm quyền hiện hành cả khi đọc lịch sử. Không đổi binding đã ghim.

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

D L4180–4202 ↔ E L3585–3607. 299 ô gồm + khả dụng 46, ? có điều kiện 114, ! xác nhận tường minh và predicate 18, − vô hiệu hoặc từ chối 67, · ngoài miền 54. 178 ô applicable (+, ?, !). Không diễn giải ? hoặc ! thành tự cho phép.

| State | Tên | Owner | L | F | Q | S | V | P | N | Y | A | H | D | B | X |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ST01 | Initial | C6 | + | · | · | · | ? | ? | − | · | − | + | · | ? | − |
| ST02 | Incomplete context | C4/6 | + | · | · | · | ? | ? | − | · | − | + | ? | ? | − |
| ST03 | Preview | C6 | + | · | · | · | · | ? | ! | · | − | + | ? | ? | − |
| ST04 | Intake | C1/4 | + | · | · | · | · | · | − | − | − | + | ? | ? | − |
| ST05 | Receipt confirmed | C1/4 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| ST06 | Pending evidence/recovery | C1/4 | + | · | · | · | · | ? | − | − | − | + | ? | ? | − |
| ST07 | Missing source | C1/2/5 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| ST08 | Header-only | C1/4 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| ST09 | Invalid raw | C1/2/3 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | − |
| ST10 | Chưa gán ứng viên | C2/4 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| ST11 | Missing/disputed evidence | C2/3 | + | ? | ? | ? | ? | ? | − | − | − | + | ? | ? | ! |
| ST12 | Processing/draft | C4 | + | · | · | · | · | · | − | − | − | + | ? | ? | − |
| ST13 | Failed attempt | C4 | + | · | · | · | ? | · | − | − | − | + | ? | ? | − |
| ST14 | Recovery/retry | C4 | + | · | · | · | · | · | − | ! | − | + | ? | ? | − |
| ST15 | Committed snapshot | C4 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST16 | Historical snapshot | C4 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST17 | Partial coverage | C5 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST18 | Withheld measure | C5 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST19 | Full-period restriction | C5 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST20 | Confirmed empty period | C5 | + | ? | ? | ? | ? | · | − | · | ! | + | ? | ? | ! |
| ST21 | Empty filtered result | C6 | + | ? | ? | ? | ? | · | − | · | − | + | ? | ? | − |
| ST22 | Stale context | C4/6 | + | − | − | − | ? | · | − | − | − | + | − | ? | − |
| ST23 | Export state | C4/6 | + | ? | ? | ? | ? | · | − | · | − | + | ? | ? | ! |

**D L4217–4221 · Action · Predicate**

| Action | Predicate |
| --- | --- |
| Filter | Có collection phù hợp, filter thuộc view, không thay population gốc |
| Search | Có searchable field, giữ Unicode và literal chính xác, không sửa source value |
| Sort | Có cột được sắp xếp, đúng semantic type và identity của bản đang xem |

**D L4234–4244 · Action · Guard**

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

**D L4331–4344 · Chuyển tiếp · Phải giữ**

| Chuyển tiếp | Phải giữ | Cần resolve lại |
| --- | --- | --- |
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

**D L4440–4448 · Scenario · Phần có thể xuất khi được cấp quyền**

| Scenario | Phần có thể xuất khi được cấp quyền | Phần không được xuất |
| --- | --- | --- |
| SC-16a/v1 | Báo cáo riêng hoặc view hợp đủ proof do C5 cung cấp | Tổng do UI tự cộng |
| SC-16b/v1 | Từng báo cáo riêng | B hợp được trình như số xác nhận |
| SC-16c/v1 | Bản đã ghim đúng t0 | Dữ kiện cập nhật của v2 dưới danh nghĩa v1 |
| SC-16c/v2 | a/v1 và b/v2 theo từng context riêng | Tổng chéo version chưa hòa giải |
| SC-07c/v1 | Count, exclusion và trạng thái phù hợp | Tổng Δ bằng 0 VND giả |
| SC-07b/v1 | Member thiếu, nguyên nhân và restriction | Residual hoặc Fee giả định |
| W KPI-10/11 | Giá trị phần đủ cùng coverage và cause | Tổng đã xác nhận cho toàn bộ phần còn thiếu |

**D L4454–4460 · Mức · Owner**

| Mức | Owner | Hành vi giao diện |
| --- | --- | --- |
| L1 | C3 | Kết luận, chiều, khoản hoặc J0 chưa đủ căn cứ |
| L2 | C5 | Một measure hoặc tập contribution chưa đủ điều kiện |
| L3 | C5 | Hoãn công bố toàn kỳ |
| Technical blocking | C4 | Chặn bản không nhất quán, stale hoặc chưa committed |
| Presentation | C6 | Hiển thị đúng nhãn, phạm vi và quyền |

**Giao diện D · phạm vi và điểm quay lại**. Đối IA-C, 7 page, 14 view và 11 vùng chức năng. Thứ tự ở JR05 luôn theo guard D L606/7233. DW và UAT trong D chỉ là locator của D.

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

| Functional area | View | IA-A | IA-B | IA-C |
| --- | --- | --- | --- | --- |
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

| View | Tên tiếng Việt | Role và mục tiêu | Entry/context | Grain và nguồn |
| --- | --- | --- | --- | --- |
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

| JR | Alternative/error path | Drill-down và evidence | Recovery/Return |
| --- | --- | --- | --- |
| 01 | Quantity thiếu hoặc outside | 07T → 10U, M/F/J/time | Quay lại đúng Unit và danh sách |
| 02 | Thiếu nguồn hoặc header-only | 08R → 10L, receipt/slot | 04A hoặc 05R, không tạo Unit giả |
| 03 | Projection khác version | AP01, 44(m,r,j) | Chọn lại s hoặc trở về context cũ |
| 04 | L2/L3, mẫu 0 | 12C/W → members/causes | Giữ nhãn hạn chế khi quay lại |
| 05 | Thiếu H/X/B | 07S → 07T → 10U | Giữ nhóm hoặc kết luận mở |
| 06 | Claim tranh chấp | 09E → từng item/claim | Giữ phiếu và yêu cầu bổ sung |
| 07 | Selector sai, thiếu issuer | 10U, 17/42, I06/I13 | Hạn chế kết luận phụ thuộc |
| 08 | Giao chưa rõ hoặc version lệch | WF11A–C, WF13A | Giữ bản riêng, không hợp cưỡng bức |

[Về mục lục](#muc-luc)

<a id="fd1-17"></a>

## 17. Transaction, Recovery and Non-functional Validation

Kiểm ở ranh giới bền. Thiếu ACK cần lookup đúng identity trước. Retry chỉ khi writer an toàn và điều kiện binding còn nguyên. Xung đột payload không ghi đè. Không nhìn draft như committed, không dùng bản mới để trả câu hỏi lịch sử.

| Boundary | Invariant |
| --- | --- |
| TX1 | Intake, receipt và proof bền vững |
| TX2 | Manifest, input, rule và predecessor đúng binding |
| TX3 | Inventory, ledger, Candidate và Unit membership |
| TX4 | Assessment, reason, usage, contribution và publication |

| Contract | Điều kiện phải bảo toàn |
| --- | --- |
| ID-1 | Double-submit không tạo giao dịch logic lặp |
| ID-2 | Rerun hoặc mất session phải resolve trạng thái bền vững |
| ID-3 | Mất phản hồi sau commit phải kiểm trạng thái trước retry |
| ID-4 | Attempt lỗi trước chốt chỉ retry khi đủ điều kiện |
| ID-5 | Hai delivery thực cùng digest giữ identity riêng |
| ID-6 | Đánh giá mới dùng lại input có provenance riêng |
| ID-7 | Không lộ kết quả giữa assessment và publication |

**C L1415–1425 · Sự kiện · Identity giữ nguyên**

| Sự kiện | Identity giữ nguyên | Identity mới được phép |
| --- | --- | --- |
| Refresh | q,d,r,m,g,t,s hiện có | Không cần identity nghiệp vụ mới |
| Replay cùng intent | q và binding | Request event e khi trình lại |
| Attempt lỗi được retry an toàn | q,m,g và business version | t mới, s mới khi bắt đầu generation |
| Giao thực sự mới | Có thể x và artifact cũ nếu có căn cứ | q,d,r riêng |
| Parser revision mới | r và byte cũ | j mới |
| Evidence version mới | Document khi cùng hồ sơ | ev,ei,c,ch phù hợp |
| Reassessment cùng input | Receipt/artifact, có thể m nếu hoàn toàn tương đương | q,g,t,s,business version mới |
| Đổi input/cutoff/rule/config | Dữ kiện lịch sử | m phù hợp và run/version mới |
| Đổi bản khai scope | Scope root khi cùng chuỗi có căn cứ | p mới và prior_p phù hợp |

**C L1454–1459 · Boundary · Input → Output**

| Boundary | Input → Output | Thành công | Failure visibility |
| --- | --- | --- | --- |
| 1 Intake | Confirmed request → custody và inventory theo loại | Xác nhận sau completion và durable commit | Không báo giao thành công khi thiếu bằng chứng |
| 2 Run/attempt | Assessment request → manifest/run/attempt | Bắt đầu generation có identity | Chỉ trạng thái kỹ thuật |
| 3 Committed snapshot | Draft và kết quả J10–12 → sealed s | TX3 và TX4 cùng đạt | Không thay committed view trước |
| 4 Read/export | Committed K/s → output | Cùng generation và quyền công bố | Không trả bản trộn hoặc draft |

**C L1549–1557 · IR · Điểm gián đoạn, dữ liệu giữ và lookup**

| IR | Điểm gián đoạn, dữ liệu giữ và lookup | Điều kiện kiểm, response | Recovery và identity | Audit / future runtime verification |
| --- | --- | --- | --- | --- |
| IR01 | Trước khi lưu byte. Có thể chỉ có q/05/39 hoặc chưa có durable record | Xác minh q và event, không báo đã nhận byte khi chưa có 01/06 | Trình lại cùng intent và payload nếu còn binding, cấp a khi thực nhận. Không tạo d/r trước proof | 05/39 nếu có, kiểm gián đoạn trước custody |
| IR02 | Sau khi lưu byte, chưa xác minh delivery. Có 01/05/06/39 | Đối byte, length, binding, proof còn thiếu. Chỉ báo đã giữ dữ liệu | Giữ q,e,a. Tiếp tục xác minh d sau khi writer an toàn. Không cấp r sớm | 06→01, kiểm recovery trước 04 |
| IR03 | Đã phân biệt delivery, chưa có bộ receipt đầy đủ. Có thể tồn tại d và 05.d | Tra 04 theo namespace/token và U07(d). Chưa đủ receipt thì trả pending | Tái dùng d đã bền vững. Chỉ cấp r khi cần và chưa có receipt hợp lệ cho d | Proof,04,05,07, kiểm không sinh d thứ hai |
| IR04 | Đã thiết lập technical r nhưng projection/inventory chưa hoàn tất | Phân biệt r trong giao dịch chưa commit với r bền vững. Chưa báo thành công | Nếu phần đang ghi chưa commit, dựng lại phần thiếu từ custody sau khi xác minh. Nếu r đã bền, giữ r và đối completeness, không cấp r thứ hai | 07/43/08 và status, kiểm fault giữa các FK |
| IR05 | Gián đoạn khi tạo locator | Đối projection revision, parent và expected intervals. Không dùng số locator hiện có làm bằng chứng đủ | Giữ byte và identity đã xác minh. Hoàn tất lại theo cùng contract hoặc dừng nếu không chứng minh được tính nhất quán | 01/07/43/08, kiểm gap, overlap và thiếu vùng lỗi |
| IR06 | Gián đoạn tại commit TX1, outcome chưa rõ | Read-only lookup q→d→r, đối binding và bộ TX1. Chưa rõ thì trả trạng thái cần kiểm tra | Chỉ retry ghi khi xác nhận chưa commit và writer cũ không thể hoàn tất muộn. Nếu đã commit, trả r hiện có | 05/39/06,04/07/43/08, kiểm lỗi ngay tại commit |
| IR07 | TX1 đã commit, phản hồi bị mất | Xác nhận bộ receipt đã bền vững và binding đúng | Trả cùng receipt, không tái tạo delivery, projection hoặc assessment | AP13 và J06/J13, kiểm lost acknowledgment sau commit |

**C L1559–1567 · IR · Điểm phát sinh, dữ liệu giữ và lookup**

| IR | Điểm phát sinh, dữ liệu giữ và lookup | Điều kiện kiểm, response | Recovery và identity | Audit / future runtime verification |
| --- | --- | --- | --- | --- |
| IR08 | Submit lại cùng q | Đối original binding với presented binding và từng part | Cùng payload thì trả trạng thái hoặc receipt đã hoàn tất. Có thể ghi event mới, giữ q/d/r | 05/39/06, kiểm submit lặp và đồng thời |
| IR09 | q khác nhưng cùng delivery đã được chứng minh | Tra U04 và U07, kiểm proof, x, byte và declaration | Giữ q mới nếu đúng intent riêng, liên kết tới d hiện hữu, trả cùng r khi TX1 hoàn tất | 05.d và AP13, kiểm nhiều request cùng lần giao |
| IR10 | Hai delivery hợp lệ cùng digest | Kiểm proof riêng cho từng giao và consistency byte | Cho phép d1/r1 và d2/r2. Có thể dùng cùng a khi đã xác minh byte | U04/U07, kiểm shared artifact và locator riêng |
| IR11 | Payload hoặc proof thay đổi khi dùng lại q | Đối `05.binding` với `39.presented_binding`. Trả conflict | Giữ original binding, giữ event và payload mới nếu bảo toàn được. Ý định thay đổi cần q phù hợp, không ghi đè r cũ | 39/06 và B L1630–1640, kiểm payload/proof conflict |
| IR12 | Writer cũ chưa được xác nhận dừng | Kiểm ownership, thao tác ghi đang hoạt động và durable state | Không mở writer cạnh tranh. Chỉ recovery ghi khi loại trừ được writer cũ | Kiểm writer chậm, late commit, timeout không đủ |
| IR13 | Streamlit rerun, refresh hoặc mất session | Tra request/inventory qua J06/J13 | Chỉ đọc trạng thái. Khi phát lại submit đã xác nhận, giữ q và binding tương ứng | AP13, kiểm số receipt/run không tăng vì refresh |
| IR14 | Intake chưa có run, attempt, snapshot | Tra các identity 01/03–08/39/43 có thực. Không yêu cầu g,t,s | Áp IR01–13 theo điểm dừng, hoàn tất intake nếu đủ căn cứ. Không tạo run để phục hồi receipt | Kiểm toàn bộ recovery trước assessment |

**C L1571–1593 · RC và L của C2O · Điểm lỗi**

| RC và L của C2O | Điểm lỗi | Kiểm identity và boundary | Phản ứng và visibility | Cần thử ở runtime |
| --- | --- | --- | --- | --- |
| RC01 /2326 | Cùng q, payload khác | Đối 05.binding,39.presented_binding,06. Không overwrite | F9, giữ evidence conflict, intent mới cần q mới. IR11 | Replay đổi byte/proof |
| RC02 /2327 | Cùng q, manifest khác | Đối m và member thực, không thay input run cũ | F9, giữ m cũ, reassessment riêng | Đổi member dưới cùng q |
| RC03 /2328 | Thiếu delivery identity | Kiểm namespace/token/proof. Chưa cấp d/r xác nhận | F1, giữ 01/05/06/39, pending. IR01–03 | Replay thiếu token |
| RC04 /2329 | Digest/length mismatch | Đối byte, nbytes và declaration tại TX1 | Giữ discrepancy, chưa xác nhận bộ kỳ vọng | Payload corruption |
| RC05 /2330 | Manifest thiếu member bắt buộc | Đối 15–17/42/44 với inventory độc lập | F6, dừng TX2, giữ input đã có | Thiếu receipt, projection hoặc claim |
| RC06 /2331 | Claim thiếu authority | APP1 kiểm issuer, purpose, effectivity và availability | F3, giữ c và selection reason, rút phần phụ thuộc | Missing issuer và sai purpose |
| RC07 /2332 | Writer cũ còn hoạt động | Kiểm ownership, active transaction và durable result | F9, giữ active/pending, chưa mở attempt cạnh tranh. IR12 | Late completion và process liveness |
| RC08 /2333 | Hai writer cạnh tranh | Một quyền ghi chung cho UI/CLI, recheck trước commit | Chỉ owner hợp lệ ghi. Yêu cầu còn lại nhận status/conflict | Concurrent UI/CLI |
| RC09 /2334 | Lỗi sau J10 | Assessment draft chưa đủ J11–12 và TX4 | Giữ 19.error, draft và bản chốt cũ. ID-7 | Fault sau assessment |
| RC10 /2335 | Lỗi giữa J11 và J12 | Kiểm measure, contribution và generation completeness | Không chốt một phần. Retry toàn attempt khi an toàn | Thiếu contribution của measure |
| RC11 /2336 | Lỗi trước commit | Đối durable state q/m/g/t/s, authority và seal | Chưa committed thì retry an toàn. Không báo thành công sớm | Fault trước atomic seal |
| RC12 /2337 | Lỗi sau commit | Read-back committed generation | Trả cùng s, không tạo attempt mới. ID-3 | Fault sau seal |
| RC13 /2338 | UI mất response | Lookup q và binding qua J06/J13 | Trả status, receipt hoặc committed s đúng loại. IR06–08/13 | Session loss, duplicate resend |
| RC14 /2339 | Generation thiếu thành phần | TX3/TX4 đối dependency, ledger, assessment và metric | F6, giữ stop point và input, previous s vẫn đọc được | Omit required dependency |
| RC15 /2340 | Predecessor sai | Kiểm previous_s committed, root, scope và rationale | F9, không liên kết lịch sử sai, xác minh lại | Draft hoặc scope sai |
| RC16 /2341 | Predecessor cycle | Kiểm prior_p, previous_s, self-reference và chuỗi | F6/F9, giữ chuỗi hợp lệ trước đó | Vòng một hoặc nhiều version |
| RC17 /2342 | Scope/C/T/version conflict | C4 kiểm business K dưới one writer. U20(g) chỉ bảo vệ run | Không ghi chồng K, đối intent và version | Hai run cùng K |
| RC18 /2343 | Mixed-version read | Kiểm s, K, committed state và permission | Từ chối view trộn, resolve lại một committed s | Drill-down khác generation |
| RC19 /2344 | Mixed-version export | Ghim cùng s xuyên suốt export và kiểm restriction | Chặn export sai bản, không tự lấy snapshot mới | Concurrent export/reassessment |
| RC20 /2345 | Evidence đến sau T | Kiểm available, effective, 17/42 và version | Giữ s cũ, ghi nhận ev/c/ch mới theo intent, reassessment riêng | Late evidence và historical replay |
| RC21 /2346 | Retry sau publication restriction | Đối committed permission và withholding theo s | Trả đúng restriction, chỉ reassess khi có căn cứ hoặc intent mới | Retry không bypass withholding |

28 NFR theo 9 miền tại E L3727–3754. Đọc ID rồi lần workload và ngược lại. 22 quan hệ có điều kiện, không suy SLA, benchmark hay kết quả vận hành. Cần môi trường, workload, protocol, correctness, quyền và quyết định mục tiêu trước khi đánh giá thực nghiệm.

**E L3725–3754 · ID · Objective, risk và authority**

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

**E L3932–3938 · NFR · Quan hệ WL đầy đủ**

| NFR | Quan hệ WL đầy đủ | Điểm đo |
| --- | --- | --- |
| F01 | WL-01 S, WL-02 P, WL-03 P, WL-04 P | Tiếp nhận đến xác nhận bền TX1, tách nguồn và phiếu |
| F02 | WL-01 S1, WL-02 P, WL-03 P, WL-04 P, WL-05 P | Run có manifest đến seal TX3/TX4, tách thời gian chờ |
| F03 | WL-01 S2, WL-02 S3, WL-04 P, WL-05 P, WL-06 P, WL-08 S | Query và drill-down đúng snapshot, tách engine và UI |
| F04 | WL-05 S4, WL-08 P | Lập báo cáo và xuất được phép đo riêng, S4 chỉ lập báo cáo |
| F05 | WL-02 P, WL-03 P, WL-04 P, WL-06 P, WL-08 S | Tài nguyên theo đường chạy, tăng trưởng bền tách đỉnh tạm |

**E L3942–3951 · Workload · Quan hệ F đầy đủ**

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

**E L3955–3960 · Điều kiện · Cặp**

| Điều kiện | Cặp | Điều kiện bổ sung |
| --- | --- | --- |
| S1 | F02 ↔ WL-01 | Có reconciliation run đúng phạm vi tham chiếu, được phép và đủ correctness prerequisites |
| S2 | F03 ↔ WL-01 | Có committed snapshot hợp lệ, query xác định và căn cứ kiểm kết quả |
| S3 | F03 ↔ WL-02 | Có baseline query mix, parameters, snapshot và cache policy xác định |
| S4 | F04 ↔ WL-05 | Có đường lập báo cáo ngoại lệ với membership và publication scope xác định |

**Miền đo** · E L3706. I/R/P/F/C/D/U/M/B theo thứ tự dưới đây. Trong 22 liên kết riêng của Performance, P là phép đo chính, S bổ trợ, S1–S4 bổ trợ có điều kiện. WL-07 rỗng trong ma trận này vẫn có nghĩa vụ concurrency riêng.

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

[Về mục lục](#muc-luc)

<a id="fd1-18"></a>

## 18. Historical UAT Reconciliation — 206 IDs

**Parent là khóa chính**. Chữ đầu là family, ví dụ UAT-D60 tra D60 trong bảng con. BU và R là locator gốc, predicate theo E L868–1108. N = NO_DIRECT, còn lại DIRECT với giới hạn của profile bên dưới. Đọc REQ qua [F-D1 §08](#fd1-08) tới BR, BDR và mapping. Lấy phương pháp, owner và dữ liệu cần theo family. Kết hợp profile, revision, subcase và §19 để xác định assertion có authority. Không thay fixture thiếu bằng ca giống nhau. Chỉ mục lịch sử không chứng minh thực thi.

206 parent, 462 UAT–REQ đối VA L34–55, R và E. D46 có REQ-D-01, E18 không có REQ-E-01, F04 có REQ-C-03. 52 DIRECT, 154 NO_DIRECT. 112 cạnh scenario, 119 cạnh version (71 primary, 48 group). Đảo từ cột primary/group của §19 về đây. Mỗi parent khớp theo danh tính và REQ trong phạm vi tài liệu. Thực thi tương lai theo profile, chưa có kết quả từ F.

| Parent | BU L | R L | Nhu cầu | REQ | Predicate | Scenario | Snapshot | Profile |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="uat-a01"></a>UAT-A01 | 11 | 408 | Một ứng viên hợp lệ mỗi phía | REQ-A-01, REQ-A-03 | Một ứng viên hợp lệ mỗi phía, kiểm H và liên kết | — | — | N |
| <a id="uat-a02"></a>UAT-A02 | 12 | 409 | Chỉ có phía nội bộ | REQ-A-01, REQ-A-02, REQ-A-03 | Chỉ nội bộ, giữ thiếu P sau rà | — | — | N |
| <a id="uat-a03"></a>UAT-A03 | 13 | 410 | Chỉ có phía đối tác | REQ-A-01, REQ-A-02, REQ-A-03 | Chỉ đối tác, giữ thiếu I | — | — | N |
| <a id="uat-a04"></a>UAT-A04 | 14 | 411 | Thiếu mã nhận diện | REQ-A-01, REQ-A-02, REQ-A-03 | Thiếu reference, không tự điền | — | — | N |
| <a id="uat-a05"></a>UAT-A05 | 15 | 412 | Một nội bộ, nhiều đối tác | REQ-A-01, REQ-A-02, REQ-A-03 | Nhóm 1:2, không chọn P tùy ý | — | — | N |
| <a id="uat-a06"></a>UAT-A06 | 16 | 413 | Nhiều nội bộ, một đối tác | REQ-A-01, REQ-A-02, REQ-A-03 | Nhóm 2:1, đảo thứ tự không đổi kết luận | — | — | N |
| <a id="uat-a07"></a>UAT-A07 | 17 | 414 | Nhiều ứng viên hai phía | REQ-A-01, REQ-A-02, REQ-A-03 | Nhóm 2:2, giữ đủ bốn ứng viên | — | — | N |
| <a id="uat-a08"></a>UAT-A08 | 18 | 415 | Một ghi nhận xuất hiện lại | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04 | Nhập lại nguyên vẹn, hai occurrence một Candidate | — | — | N |
| <a id="uat-a09"></a>UAT-A09 | 19 | 416 | Transaction ID lặp trong một nguồn | REQ-A-02, REQ-A-03, REQ-A-04 | Transaction ID lặp trong một nguồn | — | — | N |
| <a id="uat-a10"></a>UAT-A10 | 20 | 417 | Trùng thực sự có chứng từ | REQ-A-02, REQ-A-03, REQ-A-04 | Trùng thực sự có chứng từ | — | — | N |
| <a id="uat-a11"></a>UAT-A11 | 21 | 418 | Nhiều giao dịch hợp lệ dùng chung mã | REQ-A-02, REQ-A-03, REQ-A-04 | Nhiều giao dịch độc lập chung mã | — | — | N |
| <a id="uat-a12"></a>UAT-A12 | 22 | 419 | Không phân biệt được ba loại lặp | REQ-A-02, REQ-A-03, REQ-A-04 | Chưa phân biệt được các dạng lặp | — | — | N |
| <a id="uat-a13"></a>UAT-A13 | 23 | 420 | Bảo toàn mã dạng chuỗi | REQ-A-01, REQ-A-03 | Bảo toàn chuỗi 0012 khác 12 | SC-01b | [S03](#s03) | D |
| <a id="uat-a14"></a>UAT-A14 | 24 | 421 | Cùng tiền không đủ ghép | REQ-A-01, REQ-A-02, REQ-A-03 | Cùng tiền chưa đủ căn cứ ghép | — | — | N |
| <a id="uat-a15"></a>UAT-A15 | 25 | 422 | Ranh giới liên kết và kết quả cuối | REQ-A-01, REQ-A-03 | Tách liên kết khỏi kết quả cuối | — | — | N |
| <a id="uat-a16"></a>UAT-A16 | 26 | 423 | Mã trùng văn bản nhưng hệ mã chưa xác minh | REQ-A-01, REQ-A-02, REQ-A-03 | Literal trùng nhưng thiếu xác nhận hệ mã | SC-02a | [S04](#s04) | D |
| <a id="uat-a17"></a>UAT-A17 | 27 | 424 | Lần nhận sau có thay đổi | REQ-A-02, REQ-A-03, REQ-A-04 | Cùng gốc, bản nhận sau thay đổi | — | — | N |
| <a id="uat-b01"></a>UAT-B01 | 294 | 425 | Bằng nhau trên cùng cơ sở | REQ-B-01, REQ-B-02, REQ-B-04 | Cùng cơ sở, Δ và độ lớn bằng 0 | — | — | N |
| <a id="uat-b02"></a>UAT-B02 | 295 | 426 | Nội bộ lớn hơn | REQ-B-01, REQ-B-02, REQ-B-04 | Nội bộ lớn hơn, giữ dấu dương | — | — | N |
| <a id="uat-b03"></a>UAT-B03 | 296 | 427 | Nội bộ nhỏ hơn | REQ-B-01, REQ-B-02, REQ-B-04 | Nội bộ nhỏ hơn, giữ dấu âm | — | — | N |
| <a id="uat-b04"></a>UAT-B04 | 297 | 428 | Phí giải thích đủ | REQ-B-03, REQ-B-04 | Phí giải thích đủ cầu nối | — | — | N |
| <a id="uat-b05"></a>UAT-B05 | 298 | 429 | Thiếu chứng từ phí | REQ-B-03, REQ-B-04 | Thiếu chứng từ phí, chưa chốt residual | — | — | N |
| <a id="uat-b06"></a>UAT-B06 | 299 | 430 | Phí giải thích một phần | REQ-B-03, REQ-B-04 | Phí giải thích một phần | — | — | N |
| <a id="uat-b07"></a>UAT-B07 | 300 | 431 | Chứng từ mâu thuẫn | REQ-B-03, REQ-B-04 | Hai chứng từ phí mâu thuẫn | — | — | N |
| <a id="uat-b08"></a>UAT-B08 | 301 | 432 | Chưa rõ gross/net | REQ-B-01, REQ-B-04 | Chưa rõ gross/net | — | — | N |
| <a id="uat-b09"></a>UAT-B09 | 302 | 433 | Bằng số, chưa rõ cơ sở | REQ-B-01, REQ-B-04 | Bằng trị số nhưng basis chưa xác định | — | — | N |
| <a id="uat-b10"></a>UAT-B10 | 303 | 434 | Khác tiền tệ | REQ-B-01, REQ-B-04 | Khác currency, loại khỏi phép so trực tiếp | — | — | N |
| <a id="uat-b11"></a>UAT-B11 | 304 | 435 | Thiếu tiền | REQ-B-01, REQ-B-04 | Thiếu tiền nguồn, giữ missing | — | — | N |
| <a id="uat-b12"></a>UAT-B12 | 305 | 436 | Giá trị không hợp lệ | REQ-B-01, REQ-B-04 | Literal tiền không hợp lệ | — | — | N |
| <a id="uat-b13"></a>UAT-B13 | 306 | 437 | Giá trị 0 có căn cứ | REQ-B-01, REQ-B-02, REQ-B-04 | Zero hợp lệ có căn cứ | — | — | N |
| <a id="uat-b14"></a>UAT-B14 | 307 | 438 | Trái chiều | REQ-B-01, REQ-B-04 | Hai khoản trái chiều | — | — | N |
| <a id="uat-b15"></a>UAT-B15 | 308 | 439 | Lệch 99 VND | REQ-B-02, REQ-B-04 | Lệch 99 VND | — | — | N |
| <a id="uat-b16"></a>UAT-B16 | 309 | 440 | Lệch 100 VND | REQ-B-02, REQ-B-04 | Lệch 100 VND | — | — | N |
| <a id="uat-b17"></a>UAT-B17 | 310 | 441 | Lệch 101 VND | REQ-B-02, REQ-B-04 | Lệch 101 VND | — | — | N |
| <a id="uat-b18"></a>UAT-B18 | 311 | 442 | Cặp còn cạnh tranh | REQ-B-01, REQ-B-04 | Cặp còn cạnh tranh, không tính Δ cấp cặp | — | — | N |
| <a id="uat-b19"></a>UAT-B19 | 312 | 443 | Điều chỉnh tăng có chứng từ | REQ-B-03, REQ-B-04 | Adjustment tăng có chứng từ | — | — | N |
| <a id="uat-b20"></a>UAT-B20 | 313 | 444 | Điều chỉnh thiếu chứng từ | REQ-B-03, REQ-B-04 | Adjustment thiếu chứng từ | — | — | N |
| <a id="uat-b21"></a>UAT-B21 | 314 | 445 | Hai chứng từ dẫn cùng phí | REQ-B-03, REQ-B-04 | Hai phiếu dẫn cùng khoản phí | SC-08a | [S19](#s19) | D |
| <a id="uat-b22"></a>UAT-B22 | 315 | 446 | Không có khoản giải thích | REQ-B-03, REQ-B-04 | Đủ hồ sơ xác nhận không có khoản giải thích | — | — | N |
| <a id="uat-b23"></a>UAT-B23 | 316 | 447 | Hai số âm cùng chiều có căn cứ | REQ-B-01, REQ-B-04 | Hai số âm cùng chiều có căn cứ | — | — | N |
| <a id="uat-b24"></a>UAT-B24 | 317 | 448 | Biên +1 VND | REQ-B-02, REQ-B-04 | Biên +1 VND | — | — | N |
| <a id="uat-b25"></a>UAT-B25 | 318 | 449 | Biên −1 VND | REQ-B-02, REQ-B-04 | Biên −1 VND | — | — | N |
| <a id="uat-b26"></a>UAT-B26 | 320 | 450 | Xem lại phí đã xác nhận | REQ-B-03, REQ-B-04 | Rà lại phí khi xuất hiện claim tranh chấp | SC-08b | [S20](#s20) | D |
| <a id="uat-c01"></a>UAT-C01 | 355 | 451 | Cùng mốc | REQ-C-01, REQ-C-03 | Hai mốc cùng instant | — | — | N |
| <a id="uat-c02"></a>UAT-C02 | 356 | 452 | Đối tác muộn | REQ-C-02, REQ-C-03 | Đối tác muộn, Δt dương | — | — | N |
| <a id="uat-c03"></a>UAT-C03 | 357 | 453 | Đối tác sớm | REQ-C-02, REQ-C-03 | Đối tác sớm, Δt âm | — | — | N |
| <a id="uat-c04"></a>UAT-C04 | 358 | 454 | Dưới biên | REQ-C-02, REQ-C-03 | +172799 giây | — | — | N |
| <a id="uat-c05"></a>UAT-C05 | 359 | 455 | Đúng biên dương | REQ-C-02, REQ-C-03 | Đúng biên +172800 | SC-10a, SC-10b, SC-10c, SC-10d | [S25](#s25), [S26](#s26), [S27](#s27), [S28](#s28) | D |
| <a id="uat-c06"></a>UAT-C06 | 360 | 456 | Trên biên | REQ-C-02, REQ-C-03 | Ngoài biên +172801 | SC-10a, SC-10b, SC-10c, SC-10d | [S25](#s25), [S26](#s26), [S27](#s27), [S28](#s28) | D |
| <a id="uat-c07"></a>UAT-C07 | 361 | 457 | Đúng biên âm | REQ-C-02, REQ-C-03 | Đúng biên −172800 | SC-10a, SC-10b, SC-10c, SC-10d | [S25](#s25), [S26](#s26), [S27](#s27), [S28](#s28) | D |
| <a id="uat-c08"></a>UAT-C08 | 362 | 458 | Khác múi giờ | REQ-C-01, REQ-C-03 | Khác offset nhưng cùng instant | — | — | N |
| <a id="uat-c09"></a>UAT-C09 | 363 | 459 | Thiếu múi giờ | REQ-C-01, REQ-C-03 | Thiếu xác nhận timezone | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | [S29](#s29), [S30](#s30), [S31](#s31), [S32](#s32), [S33](#s33) | D |
| <a id="uat-c10"></a>UAT-C10 | 364 | 460 | Thiếu giờ nội bộ | REQ-C-01, REQ-C-03 | Thiếu giờ nội bộ | — | — | N |
| <a id="uat-c11"></a>UAT-C11 | 365 | 461 | Thiếu giờ đối tác | REQ-C-01, REQ-C-03 | Thiếu giờ đối tác | — | — | N |
| <a id="uat-c12"></a>UAT-C12 | 366 | 462 | Thiếu cả hai | REQ-C-01, REQ-C-03 | Thiếu cả hai mốc | — | — | N |
| <a id="uat-c13"></a>UAT-C13 | 367 | 463 | Giá trị sai | REQ-C-01, REQ-C-03 | Calendar không hợp lệ | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | [S29](#s29), [S30](#s30), [S31](#s31), [S32](#s32), [S33](#s33) | D |
| <a id="uat-c14"></a>UAT-C14 | 368 | 464 | Khác sự kiện | REQ-C-01, REQ-C-03 | Hai mốc khác sự kiện | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | [S29](#s29), [S30](#s30), [S31](#s31), [S32](#s32), [S33](#s33) | D |
| <a id="uat-c15"></a>UAT-C15 | 369 | 465 | Qua nửa đêm | REQ-C-03, REQ-C-04 | Qua nửa đêm, giữ ngày từng phía | — | — | N |
| <a id="uat-c16"></a>UAT-C16 | 370 | 466 | Qua tháng | REQ-C-03, REQ-C-04 | Qua tháng, giữ kỳ đối soát | — | — | N |
| <a id="uat-c17"></a>UAT-C17 | 371 | 467 | Chỉ có ngày | REQ-C-01, REQ-C-03, REQ-C-04 | Chỉ có ngày, thiếu precision | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | [S29](#s29), [S30](#s30), [S31](#s31), [S32](#s32), [S33](#s33) | D |
| <a id="uat-c18"></a>UAT-C18 | 372 | 468 | Cặp chưa ghép | REQ-C-01, REQ-C-03 | Chưa ghép cặp, Timing ngoài miền | — | — | N |
| <a id="uat-c19"></a>UAT-C19 | 373 | 469 | Chứng từ mâu thuẫn | REQ-C-01, REQ-C-03 | Chứng từ thời gian mâu thuẫn | — | — | N |
| <a id="uat-c20"></a>UAT-C20 | 374 | 470 | Khớp tiền, lệch giờ | REQ-C-02, REQ-C-03 | Khớp tiền nhưng lệch giờ | — | — | N |
| <a id="uat-c21"></a>UAT-C21 | 375 | 471 | Khớp giờ, lệch tiền | REQ-C-02, REQ-C-03 | Khớp giờ nhưng lệch tiền | — | — | N |
| <a id="uat-c22"></a>UAT-C22 | 376 | 472 | Chưa thấy phía đối tác trong kỳ | REQ-C-03, REQ-C-04 | Chưa thấy P trong kỳ | — | — | N |
| <a id="uat-c23"></a>UAT-C23 | 377 | 473 | Chưa rõ sự kiện | REQ-C-01, REQ-C-03 | Chưa rõ event semantics | — | — | N |
| <a id="uat-c24"></a>UAT-C24 | 378 | 474 | -172799 giây | REQ-C-02, REQ-C-03 | −172799 giây | — | — | N |
| <a id="uat-c25"></a>UAT-C25 | 379 | 475 | -172801 giây | REQ-C-02, REQ-C-03 | −172801 giây | SC-10a, SC-10b, SC-10c, SC-10d | [S25](#s25), [S26](#s26), [S27](#s27), [S28](#s28) | D |
| <a id="uat-d01"></a>UAT-D01 | 447 | 476 | Cặp sạch | REQ-D-01, REQ-D-03 | Cặp sạch, DT06 | — | — | N |
| <a id="uat-d02"></a>UAT-D02 | 448 | 477 | Phí giải thích đủ | REQ-D-01, REQ-D-03, REQ-D-04 | Phí giải thích đủ, DT05 | — | — | N |
| <a id="uat-d03"></a>UAT-D03 | 449 | 478 | Phí một phần | REQ-D-03 | Phí chỉ giải thích một phần | — | — | N |
| <a id="uat-d04"></a>UAT-D04 | 450 | 479 | Chưa giải thích | REQ-D-03 | Không có khoản giải thích hợp lệ | — | — | N |
| <a id="uat-d05"></a>UAT-D05 | 451 | 480 | Thiếu chứng từ phí | REQ-D-03 | Thiếu chứng từ phí | — | — | N |
| <a id="uat-d06"></a>UAT-D06 | 452 | 481 | Tiền đạt, giờ ngoài | REQ-D-03 | Tiền đạt, Timing ngoài | — | — | N |
| <a id="uat-d07"></a>UAT-D07 | 453 | 482 | Giờ đạt, tiền lệch | REQ-D-03 | Timing đạt, tiền lệch | — | — | N |
| <a id="uat-d08"></a>UAT-D08 | 454 | 483 | Tiền và giờ lệch | REQ-D-02, REQ-D-03 | Tiền và Timing cùng lệch | — | — | N |
| <a id="uat-d09"></a>UAT-D09 | 455 | 484 | Thành công/thất bại | REQ-D-03 | SUCCESS và FAILED | — | — | N |
| <a id="uat-d10"></a>UAT-D10 | 456 | 485 | Khác tên cùng nghĩa | REQ-D-03 | Khác tên nhưng cùng nghĩa | — | — | N |
| <a id="uat-d11"></a>UAT-D11 | 457 | 486 | Cùng tên khác nghĩa | REQ-D-03 | Cùng tên nhưng khác nghĩa | — | — | N |
| <a id="uat-d12"></a>UAT-D12 | 458 | 487 | Thiếu trạng thái | REQ-D-03 | Thiếu status | — | — | N |
| <a id="uat-d13"></a>UAT-D13 | 459 | 488 | Thiếu đối tác | REQ-D-03 | Thiếu phía P | — | — | N |
| <a id="uat-d14"></a>UAT-D14 | 460 | 489 | Thiếu nội bộ | REQ-D-03 | Thiếu phía I | — | — | N |
| <a id="uat-d15"></a>UAT-D15 | 461 | 490 | Thiếu tham chiếu | REQ-D-03 | Thiếu reference | — | — | N |
| <a id="uat-d16"></a>UAT-D16 | 462 | 491 | Một–nhiều | REQ-D-03 | Một–nhiều | — | — | N |
| <a id="uat-d17"></a>UAT-D17 | 463 | 492 | Nhiều–một | REQ-D-03 | Nhiều–một | — | — | N |
| <a id="uat-d18"></a>UAT-D18 | 464 | 493 | Nhiều–nhiều | REQ-D-03 | Nhiều–nhiều | — | — | N |
| <a id="uat-d19"></a>UAT-D19 | 465 | 494 | Nhập lại nguyên vẹn | REQ-D-03, REQ-D-04 | Nhập lại nguyên vẹn | — | — | N |
| <a id="uat-d20"></a>UAT-D20 | 466 | 495 | Trùng thực sự | REQ-D-02, REQ-D-03, REQ-D-04 | Ghi thừa có proof, giữ competition | SC-04a | [S11](#s11) | D |
| <a id="uat-d21"></a>UAT-D21 | 467 | 496 | Giao dịch riêng cùng mã | REQ-D-03, REQ-D-04 | Sự kiện riêng dùng chung mã | — | — | N |
| <a id="uat-d22"></a>UAT-D22 | 468 | 497 | Nghi vấn trùng | REQ-D-03 | Nghi vấn duplicate | — | — | N |
| <a id="uat-d23"></a>UAT-D23 | 469 | 498 | Nhập lại thay đổi | REQ-D-03 | Nhập lại thay đổi literal | — | — | N |
| <a id="uat-d24"></a>UAT-D24 | 470 | 499 | Khác cơ sở tiền | REQ-D-03 | Khác cơ sở tiền | — | — | N |
| <a id="uat-d25"></a>UAT-D25 | 471 | 500 | Tiền lỗi | REQ-D-03 | Literal tiền lỗi | — | — | N |
| <a id="uat-d26"></a>UAT-D26 | 472 | 501 | Mốc thời gian thiếu | REQ-D-03 | Thiếu mốc thời gian | — | — | N |
| <a id="uat-d27"></a>UAT-D27 | 473 | 502 | Hai phiếu phí xung đột | REQ-D-03 | Hai phiếu phí xung đột | — | — | N |
| <a id="uat-d28"></a>UAT-D28 | 474 | 503 | Phí xung đột và giờ ngoài | REQ-D-01, REQ-D-02, REQ-D-03 | Conflict phí và Timing ngoài độc lập | SC-08c | [S21](#s21) | D |
| <a id="uat-d29"></a>UAT-D29 | 475 | 504 | Qua tháng | REQ-D-03, REQ-D-04 | Qua tháng với cặp hợp lệ | — | — | N |
| <a id="uat-d30"></a>UAT-D30 | 476 | 505 | Thiếu dữ kiện cấp dòng | REQ-D-02, REQ-D-03, REQ-D-04 | Thiếu dữ kiện cấp dòng | — | — | N |
| <a id="uat-d31"></a>UAT-D31 | 477 | 506 | Ba ngoại lệ | REQ-D-02, REQ-D-03, REQ-D-04 | Ba dấu hiệu ngoại lệ | — | — | N |
| <a id="uat-d32"></a>UAT-D32 | 478 | 507 | Đảo thứ tự | REQ-D-02, REQ-D-03, REQ-D-04 | Đảo thứ tự, kiểm primary ổn định | — | — | N |
| <a id="uat-d33"></a>UAT-D33 | 479–480 | 508 | Mọi chiều thiếu căn cứ · I1 | REQ-D-03 | Hai dòng thiếu căn cứ nhiều chiều | — | — | N |
| <a id="uat-d34"></a>UAT-D34 | 481 | 509 | Cả hai thất bại | REQ-D-01, REQ-D-03 | Cả hai thất bại | — | — | N |
| <a id="uat-d35"></a>UAT-D35 | 482 | 510 | Tổ hợp chưa mô hình hóa | REQ-D-03 | Tổ hợp chưa mô hình hóa | — | — | N |
| <a id="uat-d36"></a>UAT-D36 | 483 | 511 | Trạng thái đổi theo thời gian | REQ-D-03 | Status thay đổi theo thời điểm | — | — | N |
| <a id="uat-d37"></a>UAT-D37 | 484 | 512 | Cùng bậc ưu tiên | REQ-D-02, REQ-D-03 | Hai reason cùng tier | — | — | N |
| <a id="uat-d38"></a>UAT-D38 | 485 | 513 | Ngoài phạm vi có chứng cứ | REQ-D-03, REQ-D-04 | Ngoài phạm vi có proof | — | — | N |
| <a id="uat-d39"></a>UAT-D39 | 486 | 514 | Chưa thể so Timing do sự kiện | REQ-D-03 | Khác sự kiện, chưa thể so Timing | — | — | N |
| <a id="uat-d40"></a>UAT-D40 | 487 | 515 | Ngoại lệ độc lập + logic lỗi | REQ-D-01, REQ-D-02, REQ-D-03 | Ngoại lệ độc lập cùng logic lỗi | — | — | N |
| <a id="uat-d41"></a>UAT-D41 | 488 | 516 | Mất căn cứ của ngoại lệ | REQ-D-01, REQ-D-02, REQ-D-03 | Mất căn cứ ngoại lệ ở lần đánh giá sau | SC-09 | [S23](#s23), [S24](#s24) | H |
| <a id="uat-d42"></a>UAT-D42 | 489 | 517 | Phạm vi chưa rõ | REQ-D-01, REQ-D-03 | Phạm vi chưa rõ, giữ lỗi độc lập | — | — | N |
| <a id="uat-d43"></a>UAT-D43 | 490 | 518 | Ngoài phạm vi có xác nhận | REQ-D-01, REQ-D-03 | Ngoài phạm vi có xác nhận | — | — | N |
| <a id="uat-d44"></a>UAT-D44 | 491 | 519 | Hai thất bại đã đối chiếu | REQ-D-01, REQ-D-03 | Hai FAILED cuối cùng | SC-12c, SC-12d, SC-12e, SC-12f | [S37](#s37), [S38](#s38), [S39](#s39), [S40](#s40) | D |
| <a id="uat-d45"></a>UAT-D45 | 492 | 520 | Hai đang xử lý | REQ-D-01, REQ-D-03 | Hai PENDING | SC-12c, SC-12d, SC-12e, SC-12f | [S37](#s37), [S38](#s38), [S39](#s39), [S40](#s40) | D |
| <a id="uat-d46"></a>UAT-D46 | 493 | 521 | Hai raw refunded | REQ-D-01, REQ-D-03 | Hai raw refunded thiếu authority | — | — | N |
| <a id="uat-d47"></a>UAT-D47 | 494–495 | 522 | Hai mã rỗng · I1 | REQ-D-03, REQ-D-04 | Hai mã rỗng, giữ hai dòng | — | — | N |
| <a id="uat-d48"></a>UAT-D48 | 496–497 | 523 | Tranh chấp tư cách thành viên · I1/P1 | REQ-D-03, REQ-D-04 | Tranh chấp tư cách thành viên | — | — | N |
| <a id="uat-d49"></a>UAT-D49 | 498 | 524 | Ba lần nhận nguyên vẹn | REQ-D-03, REQ-D-04 | Ba lần nhận nguyên vẹn | — | — | N |
| <a id="uat-d50"></a>UAT-D50 | 499 | 525 | Một đơn vị ba dấu hiệu | REQ-D-02, REQ-D-03, REQ-D-04 | Một Unit có ba dấu hiệu | — | — | N |
| <a id="uat-d51"></a>UAT-D51 | 500 | 526 | Cùng raw khác thời hiệu | REQ-D-03 | Cùng raw khác thời hiệu | SC-12a | [S34](#s34) | D |
| <a id="uat-d52"></a>UAT-D52 | 501–502 | 527 | Hai trị số bằng nhau có phiếu phí · cầu nối | REQ-D-01, REQ-D-03, REQ-D-04 | Hai trị số bằng nhau, kiểm hai basis | — | — | N |
| <a id="uat-d53"></a>UAT-D53 | 503 | 528 | Cùng hủy có phạm vi | REQ-D-01, REQ-D-03 | Cùng CANCELLED có phạm vi | — | — | N |
| <a id="uat-d54"></a>UAT-D54 | 504 | 529 | Thành công và raw hoàn tiền | REQ-D-01, REQ-D-03 | Success và raw hoàn tiền | — | — | N |
| <a id="uat-d55"></a>UAT-D55 | 505 | 530 | Raw success có căn cứ | REQ-D-01, REQ-D-03 | Raw success có authority phù hợp | — | — | N |
| <a id="uat-d56"></a>UAT-D56 | 506–523 | 531 | SUCCESS / CANCELLED | REQ-D-01, REQ-D-03 | 18 tổ hợp trạng thái bổ sung | SC-12c, SC-12d, SC-12e, SC-12f | [S37](#s37), [S38](#s38), [S39](#s39), [S40](#s40) | L |
| <a id="uat-d57"></a>UAT-D57 | 524 | 532 | Cùng mã ở hai dòng trong một nhóm | REQ-D-02, REQ-D-03, REQ-D-04 | Một mã tại hai vị trí cùng nhóm | SC-13 | [S41](#s41) | D |
| <a id="uat-d58"></a>UAT-D58 | 525 | 533 | Dư giả định bằng 0 nhưng thiếu phiếu | REQ-D-01, REQ-D-03 | Residual giả định zero, thiếu phiếu | — | — | N |
| <a id="uat-d59"></a>UAT-D59 | 526–527 | 534 | Hai phiên bản · t0 | REQ-D-01, REQ-D-03 | Hai phiên bản trạng thái tại T | SC-12b | [S35](#s35), [S36](#s36) | H |
| <a id="uat-d60"></a>UAT-D60 | 528–529 | 535 | Phân hoạch trước khi có chứng từ | REQ-D-03, REQ-D-04 | Phân hoạch trước và sau L | SC-05 | [S13](#s13), [S14](#s14) | H |
| <a id="uat-d61"></a>UAT-D61 | 530 | 536 | Thiếu chính sách so sự kiện hủy | REQ-D-01, REQ-D-02, REQ-D-03 | Thiếu chính sách đối chiếu hủy | SC-12c, SC-12d, SC-12e, SC-12f | [S37](#s37), [S38](#s38), [S39](#s39), [S40](#s40) | L |
| <a id="uat-d62"></a>UAT-D62 | 429 | 537 | Cùng gốc, literal tiền thay đổi | REQ-D-03 | Cùng gốc nhưng literal tiền thay đổi | SC-03b | [S10](#s10) | D |
| <a id="uat-e01"></a>UAT-E01 | 884 | 538 | Phân bố năm outcome | REQ-E-01 | Phân bố năm outcome | — | — | N |
| <a id="uat-e02"></a>UAT-E02 | 885 | 539 | Chỉ khớp trực tiếp | REQ-E-01 | Tỷ lệ khớp trực tiếp | — | — | N |
| <a id="uat-e03"></a>UAT-E03 | 886 | 540 | Giữ S/F riêng | REQ-E-01 | Giữ S và F riêng | — | — | N |
| <a id="uat-e04"></a>UAT-E04 | 887 | 541 | So A/B/C | REQ-E-01 | So ba định nghĩa A/B/C | — | — | N |
| <a id="uat-e05"></a>UAT-E05 | 861 | 542 | KPI 05/07 | REQ-E-01, REQ-E-02 | Một X có nhiều mã, tách primary | — | — | N |
| <a id="uat-e06"></a>UAT-E06 | 862 | 543 | KPI 05/06/07 | REQ-E-01, REQ-E-02 | Tỷ lệ X, U và tập rà | — | — | N |
| <a id="uat-e07"></a>UAT-E07 | 890 | 544 | Ngoài phạm vi có phiếu | REQ-E-01 | O có chứng từ, loại đúng mẫu | — | — | N |
| <a id="uat-e08"></a>UAT-E08 | 891 | 545 | Chưa rõ phạm vi | REQ-E-01 | Q và U trong I khác nhau | — | — | N |
| <a id="uat-e09"></a>UAT-E09 | 892 | 546 | Mẫu số rỗng | REQ-E-01 | Mẫu rỗng dù kỳ có dữ liệu | — | — | N |
| <a id="uat-e10"></a>UAT-E10 | 893 | 547 | Tử số không | REQ-E-01 | Tử bằng zero trên mẫu dương | — | — | N |
| <a id="uat-e11"></a>UAT-E11 | 894 | 548 | Kỳ đã xác minh không có dữ liệu | REQ-E-01, REQ-E-04 | Kỳ rỗng đã xác minh | SC-15a | [S44](#s44) | D |
| <a id="uat-e12"></a>UAT-E12 | 895 | 549 | Nhập lại nguyên vẹn | REQ-E-01 | Nhập lại nguyên vẹn và tổng nguồn | — | — | N |
| <a id="uat-e13"></a>UAT-E13 | 896 | 550 | Trùng thực sự còn cạnh tranh | REQ-E-01 | Trùng thực sự, còn competition | — | — | N |
| <a id="uat-e14"></a>UAT-E14 | 897 | 551 | Nhóm cạnh tranh | REQ-E-01 | Đếm nhóm cạnh tranh theo Unit | — | — | N |
| <a id="uat-e15"></a>UAT-E15 | 898 | 552 | Thành viên duy nhất | REQ-E-01 | Một thành viên thuộc đúng partition | — | — | N |
| <a id="uat-e16"></a>UAT-E16 | 863 | 553 | KPI 07 | REQ-E-02 | Một mã, hai vị trí | — | — | N |
| <a id="uat-e17"></a>UAT-E17 | 864 | 554 | KPI 07 | REQ-E-02 | Một Unit thuộc ba nhóm mã | — | — | N |
| <a id="uat-e18"></a>UAT-E18 | 865 | 555 | KPI 05/07 | REQ-E-02 | Primary khác outcome basis | — | — | N |
| <a id="uat-e19"></a>UAT-E19 | 841 | 556 | cặp hợp lệ, cùng cơ sở | REQ-E-03 | Tổng chênh có dấu | — | — | N |
| <a id="uat-e20"></a>UAT-E20 | 903 | 557 | Tổng độ lớn | REQ-E-03 | Tổng độ lớn từng chênh | — | — | N |
| <a id="uat-e21"></a>UAT-E21 | 904 | 558 | Gross và Net khác cơ sở | REQ-E-03 | Gross/net khác cơ sở | — | — | N |
| <a id="uat-e22"></a>UAT-E22 | 905 | 559 | Phí và điều chỉnh xác nhận | REQ-E-03 | Fee và signed adjustment có proof | — | — | N |
| <a id="uat-e23"></a>UAT-E23 | 906 | 560 | Hai phiếu cho cùng khoản | REQ-E-03 | Hai chứng từ cùng economic item | — | — | N |
| <a id="uat-e24"></a>UAT-E24 | 907 | 561 | Hai chứng từ phí mâu thuẫn | REQ-E-03 | Chứng từ phí mâu thuẫn | — | — | N |
| <a id="uat-e25"></a>UAT-E25 | 866 | 562 | KPI 11/13 | REQ-E-03 | Residual thiếu căn cứ | — | — | N |
| <a id="uat-e26"></a>UAT-E26 | 840 | 563 | cùng cơ sở, raw sai/thiếu | REQ-E-03 | Cùng miền, raw sai hoặc thiếu | — | — | N |
| <a id="uat-e27"></a>UAT-E27 | 868 | 564 | KPI 08/09 | REQ-E-03 | Hai trị số zero được xác nhận | — | — | N |
| <a id="uat-e28"></a>UAT-E28 | 837–838 | 565 | USD/VND | REQ-E-03 | Đã xác nhận khác currency hoặc basis | SC-07c | [S18](#s18) | L |
| <a id="uat-e29"></a>UAT-E29 | 912 | 566 | Qua nửa đêm | REQ-E-01, REQ-E-03 | Qua nửa đêm | — | — | N |
| <a id="uat-e30"></a>UAT-E30 | 913 | 567 | Qua cuối tháng | REQ-E-01, REQ-E-03 | Qua cuối tháng, giữ kỳ C | — | — | N |
| <a id="uat-e31"></a>UAT-E31 | 914 | 568 | Chỉ nội bộ | REQ-E-01, REQ-E-03 | Chỉ phía nội bộ, ngày riêng | — | — | N |
| <a id="uat-e32"></a>UAT-E32 | 915 | 569 | Chỉ đối tác | REQ-E-01, REQ-E-03 | Chỉ phía đối tác, ngày riêng | — | — | N |
| <a id="uat-e33"></a>UAT-E33 | 916 | 570 | Kỳ chưa xác định | REQ-E-01, REQ-E-04 | Kỳ chưa xác định | — | — | N |
| <a id="uat-e34"></a>UAT-E34 | 917 | 571 | Outcome thay đổi theo T | REQ-E-01, REQ-E-04 | Outcome thay đổi theo T | — | — | N |
| <a id="uat-e35"></a>UAT-E35 | 918 | 572 | Thay phân hoạch | REQ-E-01, REQ-E-04 | Membership thay đổi | — | — | N |
| <a id="uat-e36"></a>UAT-E36 | 919 | 573 | Không cộng hai phiên bản | REQ-E-01, REQ-E-04 | Không cộng hai phiên bản | — | — | N |
| <a id="uat-e37"></a>UAT-E37 | 920 | 574 | Làm tròn khi công bố | REQ-E-01 | Exact fraction và rounding | SC-17a, SC-17b | [S50](#s50), [S51](#s51) | P |
| <a id="uat-e38"></a>UAT-E38 | 870 | 575 | KPI 09/12/13 | REQ-E-03, REQ-E-04 | Tổng, độ lớn, mẫu và trung bình | — | — | N |
| <a id="uat-e39"></a>UAT-E39 | 871 | 576 | KPI 05/07 | REQ-E-02 | Reason coverage trong tập rà | — | — | N |
| <a id="uat-e40"></a>UAT-E40 | 872 | 577 | KPI 01–07/09–13 | REQ-E-01, REQ-E-02, REQ-E-03, REQ-E-04 | Tái lập Business Summary W | SC-00 | [S01](#s01) | D |
| <a id="uat-e41"></a>UAT-E41 | 924 | 578 | Phần dư trái dấu và phần đã giải thích | REQ-E-03 | Residual trái dấu, phần giải thích | — | — | N |
| <a id="uat-e42"></a>UAT-E42 | 925 | 579 | Biên và tập hợp Timing | REQ-E-03 | Timing đủ, thiếu và ngoài miền | — | — | N |
| <a id="uat-e43"></a>UAT-E43 | 926 | 580 | Chưa đủ nguồn ở mốc chốt | REQ-E-01, REQ-E-03, REQ-E-04 | Thiếu nguồn tại hạn chốt | SC-15b | [S45](#s45) | D |
| <a id="uat-e44"></a>UAT-E44 | 927 | 581 | Báo cáo chồng phạm vi | REQ-E-01, REQ-E-04 | Báo cáo chồng phạm vi và version | SC-16a, SC-16b, SC-16c | [S46](#s46), [S47](#s47), [S48](#s48), [S49](#s49) | L |
| <a id="uat-e45"></a>UAT-E45 | 928 | 582 | Cùng gốc, hai raw tiền khác | REQ-E-03, REQ-E-04 | Cùng gốc, tiền raw thay đổi | — | — | N |
| <a id="uat-e46"></a>UAT-E46 | 873 | 583 | KPI 09/11/13 | REQ-E-03, REQ-E-04 | Miền rỗng và toàn bộ thiếu tiền | — | — | N |
| <a id="uat-e47"></a>UAT-E47 | 930 | 584 | Timing khi hết mẫu đủ | REQ-E-03, REQ-E-04 | Timing hết mẫu đủ | — | — | N |
| <a id="uat-e48"></a>UAT-E48 | 931 | 585 | Hai khoản bằng 0 có bằng chứng | REQ-E-03, REQ-E-04 | Hai khoản zero có proof | — | — | N |
| <a id="uat-e49"></a>UAT-E49 | 851 | 586 | Confirmed / Review | REQ-E-02, REQ-E-04 | Thiếu reason hợp lệ, P/A/V và alias | SC-14a | [S42](#s42) | D |
| <a id="uat-e50"></a>UAT-E50 | 839 | 587 | B09 · I1/P1 liên kết, 100000/100000 VND, M chưa xác định gross/net | REQ-E-03 | Chưa có M xác nhận basis | SC-07a | [S16](#s16) | D |
| <a id="uat-e51"></a>UAT-E51 | 852–853 | 588 | bản nhận thiếu primary x và u | REQ-E-02 | Thiếu primary ở x,u và phân xử | SC-14b | [S43](#s43) | L |
| <a id="uat-f01"></a>UAT-F01 | 757 | 589 | Cặp trực tiếp | REQ-A-01, REQ-A-03, REQ-D-01, REQ-E-01 | Tích hợp cặp trực tiếp | — | — | N |
| <a id="uat-f02"></a>UAT-F02 | 758 | 590 | Cầu nối có điều chỉnh | REQ-B-01, REQ-B-03, REQ-B-04, REQ-D-01, REQ-E-01, REQ-E-03 | Cầu nối phí và điều chỉnh | — | — | N |
| <a id="uat-f03"></a>UAT-F03 | 759 | 591 | Biên tiền hai dấu | REQ-B-01, REQ-B-02, REQ-D-01, REQ-E-01, REQ-E-03 | Hai biên tiền trái dấu | SC-06 | [S15](#s15) | D |
| <a id="uat-f04"></a>UAT-F04 | 760 | 592 | Ngoài biên giờ | REQ-C-01, REQ-C-02, REQ-C-03, REQ-D-01, REQ-E-01 | Ngoài 48 giờ | SC-10a, SC-10b, SC-10c, SC-10d | [S25](#s25), [S26](#s26), [S27](#s27), [S28](#s28) | D |
| <a id="uat-f05"></a>UAT-F05 | 761 | 593 | Ba chiều sai | REQ-B-02, REQ-C-02, REQ-D-01, REQ-D-02, REQ-E-02 | Ba chiều sai độc lập | — | — | N |
| <a id="uat-f06"></a>UAT-F06 | 762 | 594 | Ngoại lệ còn hiệu lực | REQ-B-03, REQ-B-04, REQ-C-02, REQ-C-03, REQ-D-01, REQ-D-02, REQ-D-03, REQ-E-02 | Conflict không rút Timing độc lập | SC-08c | [S21](#s21) | D |
| <a id="uat-f07"></a>UAT-F07 | 763 | 595 | Xem lại bằng chứng | REQ-B-03, REQ-D-01, REQ-D-02, REQ-D-03, REQ-E-04 | Xem lại evidence và lịch sử | SC-09 | [S23](#s23), [S24](#s24) | H |
| <a id="uat-f08"></a>UAT-F08 | 764 | 596 | Thiếu P | REQ-A-01, REQ-A-02, REQ-D-01, REQ-D-02 | Thiếu P trong tập rà | SC-01a | [S02](#s02) | L |
| <a id="uat-f09"></a>UAT-F09 | 765 | 597 | Nhóm cạnh tranh | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01 | Ba nhóm competition | SC-02b, SC-02c, SC-02d | [S05](#s05), [S06](#s06), [S07](#s07) | D |
| <a id="uat-f10"></a>UAT-F10 | 766 | 598 | Nhập lại nguyên vẹn | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01, REQ-D-03 | Nhập lại nguyên vẹn | SC-03a | [S09](#s09) | D |
| <a id="uat-f11"></a>UAT-F11 | 767 | 599 | Bản sau thay đổi | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-B-04, REQ-D-01, REQ-D-03 | Bản nhận sau thay đổi | SC-03b | [S10](#s10) | D |
| <a id="uat-f12"></a>UAT-F12 | 768 | 600 | Ghi thừa có chứng cứ | REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01, REQ-D-02 | Ghi thừa có chứng cứ | SC-04a | [S11](#s11) | D |
| <a id="uat-f13"></a>UAT-F13 | 769 | 601 | Sự kiện độc lập chung mã | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01 | Sự kiện độc lập chung mã | SC-04b | [S12](#s12) | D |
| <a id="uat-f14"></a>UAT-F14 | 770 | 602 | Thiếu định danh | REQ-A-01, REQ-A-02, REQ-A-03, REQ-D-01, REQ-D-02 | Thiếu reference và thiếu H | SC-02a, SC-02e | [S04](#s04), [S08](#s08) | D |
| <a id="uat-f15"></a>UAT-F15 | 771 | 603 | Cơ sở tiền | REQ-B-01, REQ-B-04, REQ-D-01, REQ-E-03 | Hai loại thiếu căn cứ tiền | SC-07a, SC-07b | [S16](#s16), [S17](#s17) | D |
| <a id="uat-f16"></a>UAT-F16 | 772 | 604 | Trạng thái chưa thành công | REQ-D-01, REQ-D-02 | Status chưa thành công và policy gap | SC-12c, SC-12d, SC-12e, SC-12f | [S37](#s37), [S38](#s38), [S39](#s39), [S40](#s40) | D |
| <a id="uat-f17"></a>UAT-F17 | 773 | 605 | Phạm vi Q và O | REQ-D-01, REQ-E-01, REQ-E-04 | Phạm vi Q/O | — | — | N |
| <a id="uat-f18"></a>UAT-F18 | 774 | 606 | Qua tháng | REQ-C-01, REQ-C-03, REQ-C-04, REQ-D-01, REQ-E-03, REQ-E-04 | Cùng event qua tháng | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | [S29](#s29), [S30](#s30), [S31](#s31), [S32](#s32), [S33](#s33) | D |
| <a id="uat-f19"></a>UAT-F19 | 775 | 607 | Phân hoạch thay đổi | REQ-A-03, REQ-A-04, REQ-C-04, REQ-D-01, REQ-D-03, REQ-D-04, REQ-E-01, REQ-E-04 | Thay đổi phân hoạch theo chứng từ | SC-05 | [S13](#s13), [S14](#s14) | H |
| <a id="uat-f20"></a>UAT-F20 | 776 | 608 | Reason và vị trí | REQ-D-02, REQ-D-03, REQ-D-04, REQ-E-02 | Reason, site và cardinality | SC-13 | [S41](#s41) | D |
| <a id="uat-f21"></a>UAT-F21 | 777 | 609 | Triệt tiêu chênh có dấu | REQ-B-02, REQ-B-04, REQ-D-04, REQ-E-03 | Triệt tiêu signed discrepancy | — | — | N |
| <a id="uat-f22"></a>UAT-F22 | 778 | 610 | Residual một phần | REQ-B-03, REQ-B-04, REQ-D-04, REQ-E-03 | Residual phần đủ/thiếu | — | — | N |
| <a id="uat-f23"></a>UAT-F23 | 779 | 611 | Rỗng và thiếu nguồn | REQ-C-04, REQ-D-04, REQ-E-01, REQ-E-04 | Kỳ rỗng và thiếu nguồn | SC-15a, SC-15b | [S44](#s44), [S45](#s45) | D |
| <a id="uat-f24"></a>UAT-F24 | 780 | 612 | Chồng phạm vi và phiên bản | REQ-D-04, REQ-E-01, REQ-E-04 | Hợp giao và khác version | SC-16a, SC-16b, SC-16c | [S46](#s46), [S47](#s47), [S48](#s48), [S49](#s49) | L |
| <a id="uat-f25"></a>UAT-F25 | 781 | 613 | Tái lập toàn kỳ | REQ-C-03, REQ-D-04, REQ-E-01, REQ-E-02, REQ-E-03, REQ-E-04 | Tái lập W toàn kỳ | SC-00 | [S01](#s01) | D |

<a id="families"></a>

### Cách kiểm, evidence và hạn chế theo mã

| Profile | Fixture | Rule linkage | Scenario | Input | Expected | Decision | Execution | Evidence |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| N | NO_DIRECT | Theo BU/REQ | NONE | MISSING fixture trực tiếp | RULE_ONLY | Rule hiện hành, PO_REQUIRED nếu bổ sung fixture | NOT_RUN | A/HIST/C |
| D | DIRECT | Theo BU/REQ | Reference trực tiếp, kiểm EXACT theo selector | AVAILABLE theo manifest, trừ ngoại lệ | FROZEN trong giới hạn, PARTIAL ngoài phần hỗ trợ | AVAILABLE trong scope đã duyệt | NOT_RUN | A/B/HIST/C |
| H | DIRECT | Theo BU/REQ | Snapshot có history | Theo phiên bản | FROZEN theo từng version | AVAILABLE, giữ predecessor | NOT_RUN | A/B/HIST/C |
| L | DIRECT | Theo BU/REQ | Có giới hạn riêng | PARTIAL hoặc điều kiện đặc biệt | PARTIAL hoặc FROZEN có restriction | Theo bảng ngoại lệ | BLOCKED cho phần thiếu | A/B/HIST/C |
| P | DIRECT | Theo BU/REQ | Presentation | Chỉ input phục vụ presentation | FROZEN cho exact, PO_REQUIRED cho midpoint | OQ-F-09 OPEN | BLOCKED cho rounding chưa quyết | A/B/C |

| Family | Thiết kế và dữ liệu cần | Phép kiểm tương lai | Owner dự kiến | Phase / GAP |
| --- | --- | --- | --- | --- |
| A | C1/C2, B identity, C §§7–11, D Results/Trace. Raw I/P, ID, H, G/L/X, receipt | Occurrence, Original, Candidate, competition, partition và reverse locator | C1/C2, BA | P6, 003/011 |
| B | C3, C §§12–14, D Results/Trace/Summary. Money, currency, direction, M/F/J | Δ, bridge, item, signed contribution, thiếu proof | C3, BA | P6, 003/010 |
| C | C3, C §15, D Results/Trace. Raw event, zone, offset, precision, instant và C | Δt chính xác, boundary, thiếu căn cứ và rollover | C3, BA | P6, 003/010 |
| D | C2/C3, DT, C §§16–18, D Results/Exception. Sáu chiều, status, B, site | DT, primary/additional, outcome, basis, version | C2/C3 | P6, 003/013 |
| E | C5, C §§19–20, D Summary/Trace. Member, period, coverage, item và permission | Tử/mẫu, contribution, publication và history | C5, BA | P6–7, 003/005 |
| F | C1–C6, B/C/D/E. Manifest, context, assessment, bốn output và audit | Integration, trace hai chiều, historical read và exception | C1–C6 | P6–7, 003/005/007 |

Bảng tra fixture và giới hạn theo E L1120–1155. Ca còn lại đọc trực tiếp theo snapshot và predicate.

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

<a id="branches"></a>

### 19 nhóm nhánh và căn cứ hiệu chỉnh

Giữ predicate con. Không nâng nhánh thành parent. Đối thêm BU theo các locator mở rộng ở cuối bảng, gồm cả lịch sử điều chỉnh.

| Parent | BU | Branch/predicate giữ nguyên | Fixture và giới hạn |
| --- | --- | --- | --- |
| D33 | 479–480 | I1 và P1 đánh giá riêng | NO_DIRECT |
| D47 | 494–495 | I1, I2 thiếu mã riêng | NO_DIRECT |
| D48 | 496–497 | Cặp I1/P1 và ghi nhận I2 | NO_DIRECT |
| D52 | 501–502 | Bridge và direct | NO_DIRECT |
| D56 | 506–523 | SC, FS, FP, FC, FU, PS, PF, PC, PU, CS, CF, CP, CU, US, UF, UP, UC, UU | S37 chỉ D56.PS |
| D59 | 526–527 | a/t0, b/t1 | S35/S36 |
| D60 | 415–428,528–529 | a trước L, b sau L/X | S13/S14 |
| E28 | 837–838,869,911 | a khác currency, b khác basis đã xác nhận | S18 chỉ a |
| E37 | 920 | 2/3 và ba tỷ lệ 1/3 | S50 cho ba phần, S51 presentation |
| E46 | 873,929 | Ngoài miền, toàn bộ thiếu | NO_DIRECT |
| E47 | 930 | L rỗng, H rỗng | NO_DIRECT |
| E48 | 931 | Hai khoản zero có proof, biến thể mất proof | NO_DIRECT |
| E51 | 852–853 | Thiếu primary, sau phân xử | S43 post-lock |
| F09 | 765 | 1:2, 2:1, 2:2 | S05,06,07 |
| F14 | 770 | a thiếu ref, b thiếu H | S08,04 |
| F15 | 771 | Basis chưa biết, bridge thiếu chứng từ | S16,17 |
| F16 | 772 | FAILED/FAILED, PENDING/PENDING, thiếu policy | S38,39,40 |
| F23 | 779 | Kỳ rỗng, thiếu nguồn | S44,45 |
| F24 | 780 | Giao có proof, thiếu proof, khác version | S46,47,48–49 |

| Correction | Đối chiếu | Kết quả thiết kế |
| --- | --- | --- |
| D60 | BU415–428,528–529, W193,346 | Hai occurrence P trước L chưa đủ proof, sau L/X nguyên vẹn mới hợp một Candidate |
| D62 | BU429, W190,343 | 100000 và 100001 cùng gốc, không đủ nguyên vẹn, giữ DUP_CHANGED |
| E28 | BU833–838,869 | Hai nhánh khác miền có căn cứ, đủ/thiếu/ngoài = 0/0/2 |
| E50 | BU839, W348 | Chưa xác định basis, 0/1/0. Không loại khỏi tập cần chứng cứ |
| E49 | BU851,874, W372 | q thiếu mã hợp lệ. Không tự tạo reason |
| E51 | BU852–853, W373,394 | Cảnh báo missing primary, giữ membership, phân xử theo DEC-010 |

| ID | BU locator |
| --- | --- |
| E05,06 | 861,862 |
| E16,17,18 | 863,864,865 |
| E19 | 841 |
| E25,26,27 | 866,840,868 |
| E28 | 837–838,869,911 |
| E38,39,40 | 870,871,872 |
| E46 | 873,929 |
| E49 | 851,874,932 |
| E50 | 839 |
| E51 | 852–853 |

[Về mục lục](#muc-luc)

<a id="fd1-19"></a>

## 19. Snapshot and Assertion-level Expected Scope

**Khóa chung cho mọi dòng và selector**. DS-01 × scenario/version × scope × C/T × projection × S-ID. Đọc raw tại R L620+n, processing tại C L2140+n, assertion tại E L1274+n. Theo B AP01 và AP08 ở [F-D1 §11](#fd1-11), D theo output và JR §16, E theo VO-E-SNP-nnn. Nối tất cả gate áp dụng trước khi dùng expected. HIST PARTIAL · NOT_RUN theo R, 59/59 raw lịch sử, 0/59 independent business verification. Chưa có receipt runtime, actual hoặc quyền so sánh.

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
| Assertion key | `Snn.<selector>` theo E §10.3–10.7 |

I/P hiển thị projection theo W, pin compact dùng A = 10, mỗi ký tự là một dòng cha theo ordinal view từ 2. Dấu - của pin chỉ header có nhận, dấu . không có receipt (S51 chỉ trình bày). W/ED là dòng W, Base là SC-00. Ký hiệu R/E/T/B theo §02, K là KPI, W nền, V biến thể, H lịch sử, F sau lock, P presentation, R* hold. g giới hạn GAP, r hạn chế, p chờ PO, f chưa có quyền stimulus. Cột OUT chỉ đếm khóa thiết kế. Dấu — trong primary/group là tập rỗng.

| S | Scenario/version | T / predecessor | Input I/P | W input/expected | Loại | Assertion scope và limitation | Pin I/P | W catalog | ED | EV | IN | OUT | Primary | Group |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="s01"></a>S01 | SC-00/v1 | T/— | 2–10 / 2–10 | 14–52/238–327 | W | RETB, K01–13, W-index | 23456789A / 23456789A | 14–51 | Base | 222 | 583 | 2334 | E40,F25 | — |
| <a id="s02"></a>S02 | SC-01a/v1 | T/— | 2 / [] | 182/335 | V | R,E,T, receipt g | 2 / - | 182 | 86 | 15 | 48 | 12 | F08 | — |
| <a id="s03"></a>S03 | SC-01b/v1 | T/— | 2 / 5,5 | 183/336 | V | R,E,T, literal identity | 2 / 55 | 183 | 87 | 41 | 114 | 8 | A13 | — |
| <a id="s04"></a>S04 | SC-02a/v1 | T/— | 2 / 5 | 184/337 | V | R,E,T, thiếu H | 2 / 5 | 184 | 88 | 26 | 79 | 11 | A16,F14.b | — |
| <a id="s05"></a>S05 | SC-02b/v1 | T/— | 2 / 5,5 | 185/338 | V | R,E,T, 1:2 | 2 / 55 | 185 | 89 | 41 | 116 | 15 | F09 | — |
| <a id="s06"></a>S06 | SC-02c/v1 | T/— | 2,2 / 5 | 186/339 | V | R,E,T, 2:1 | 22 / 5 | 186 | 90 | 41 | 116 | 15 | F09 | — |
| <a id="s07"></a>S07 | SC-02d/v1 | T/— | 2,2 / 5,5 | 187/340 | V | R,E,T, 2:2 | 22 / 55 | 187 | 91 | 54 | 153 | 17 | F09 | — |
| <a id="s08"></a>S08 | SC-02e/v1 | T/— | 2 / [] | 188/341 | V | R,E,T, thiếu reference | 2 / - | 188 | 93 | 15 | 48 | 6 | F14.a | — |
| <a id="s09"></a>S09 | SC-03a/v1 | T/— | 2,2 / 5 | 189/342 | V | R,T, replay nguyên vẹn | 22 / 5 | 189 | 94 | 41 | 116 | 12 | F10 | — |
| <a id="s10"></a>S10 | SC-03b/v1 | T/— | 2 / 5,5 | 190/343 | V | R,E,T,B r, changed | 2 / 55 | 190 | 95–96 | 41 | 118 | 13 | D62,F11 | — |
| <a id="s11"></a>S11 | SC-04a/v1 | T/— | 2,2 / 5 | 191/344 | V | R,E,T, independent X | 22 / 5 | 191 | 97–98 | 42 | 119 | 18 | D20,F12 | — |
| <a id="s12"></a>S12 | SC-04b/v1 | T/— | 2,2 / 5 | 192/345 | V | R,E,T, hai sự kiện | 22 / 5 | 192 | 92 | 41 | 116 | 10 | F13 | — |
| <a id="s13"></a>S13 | SC-05/v1 | t0/— | 2 / 5,5 | 193/346 | H | R,E,T,K03 trước L | 2 / 55 | 193 | 99 | 35 | 100 | 15 | D60.a,F19 | — |
| <a id="s14"></a>S14 | SC-05/v2 | t1/S13 | 2 / 5,5 | 193/346 | H | R,T,K03 sau L/X | 2 / 55 | 193 | 100–102 | 41 | 124 | 20 | D60.b,F19 | — |
| <a id="s15"></a>S15 | SC-06/v1 | T/— | 2,5 / 5,9 | 194/347 | V | R,E,K09 | 25 / 59 | 194 | — | 54 | 145 | 12 | F03 | — |
| <a id="s16"></a>S16 | SC-07a/v1 | T/— | 2 / 5 | 195/348 | V | R,E,K09/13, thiếu M | 2 / 5 | 195 | 103 | 24 | 79 | 7 | E50,F15 | — |
| <a id="s17"></a>S17 | SC-07b/v1 | T/— | 6 / 4 | 196/349 | V | R,E, residual mở | 6 / 4 | 196 | — | 29 | 84 | 7 | F15 | — |
| <a id="s18"></a>S18 | SC-07c/v1 | T/— | 2 / 5 | 197/350 | V | R,E,B r, khác currency | 2 / 5 | 197 | 104 | 28 | 81 | 8 | E28.a | — |
| <a id="s19"></a>S19 | SC-08a/v1 | T/— | 3 / 8 | 198/351 | V | R,T, Fee/J/r | 3 / 8 | 198 | 105–107 | 31 | 89 | 12 | B21 | — |
| <a id="s20"></a>S20 | SC-08b/v1 | T/— | 3 / 8 | 199/352 | V | R,E,T, F conflict | 3 / 8 | 199 | 108–110 | 31 | 89 | 11 | B26 | — |
| <a id="s21"></a>S21 | SC-08c/v1 | T/— | 3 / 8 | 200/353 | V | R,E,T, Timing độc lập | 3 / 8 | 200 | 111–113 | 31 | 89 | 11 | D28,F06 | — |
| <a id="s22"></a>S22 | SC-08d/v1 | T/— | 3 / 8 | 201/354 | V | R,E,T, J conflict | 3 / 8 | 201 | 114–116 | 31 | 89 | 11 | — | — |
| <a id="s23"></a>S23 | SC-09/v1 | t0/— | 2 / 5 | 202/355 | H | R,E,T, M1 | 2 / 5 | 202 | — | 28 | 79 | 5 | D41,F07 | — |
| <a id="s24"></a>S24 | SC-09/v2 | t1/S23 | 2 / 5 | 202/355 | H | R,E,T, M1/M2 | 2 / 5 | 202 | 117 | 29 | 82 | 8 | D41,F07 | — |
| <a id="s25"></a>S25 | SC-10a/v1 | T/— | 2 / 5 | 203/356 | V | R, Timing +172800 | 2 / 5 | 203 | — | 28 | 79 | 5 | C05 | C06,C07,C25,F04 |
| <a id="s26"></a>S26 | SC-10b/v1 | T/— | 2 / 5 | 204/357 | V | R,E, Timing +172801 | 2 / 5 | 204 | — | 28 | 79 | 6 | C06,F04 | C05,C07,C25 |
| <a id="s27"></a>S27 | SC-10c/v1 | T/— | 2 / 5 | 205/358 | V | R, Timing −172800 | 2 / 5 | 205 | — | 28 | 79 | 5 | C07 | C05,C06,C25,F04 |
| <a id="s28"></a>S28 | SC-10d/v1 | T/— | 2 / 5 | 206/359 | V | R,E, Timing −172801 | 2 / 5 | 206 | — | 28 | 79 | 6 | C25 | C05,C06,C07,F04 |
| <a id="s29"></a>S29 | SC-11a/v1 | T/— | 2 / 5 | 207/360 | V | R,E,T,K12, thiếu zone | 2 / 5 | 207 | 118 | 26 | 79 | 8 | C09 | C13,C14,C17,F18 |
| <a id="s30"></a>S30 | SC-11b/v1 | T/— | 2 / 5 | 208/361 | V | R,E,T,K12, thiếu giờ | 2 / 5 | 208 | 119–120 | 26 | 83 | 10 | C17 | C09,C13,C14,F18 |
| <a id="s31"></a>S31 | SC-11c/v1 | T/— | 2 / 5 | 209/362 | V | R,E,T,K12, calendar | 2 / 5 | 209 | 121 | 29 | 82 | 8 | C13 | C09,C14,C17,F18 |
| <a id="s32"></a>S32 | SC-11d/v1 | T/— | 2 / 5 | 210/363 | V | R,E,T,K12, event | 2 / 5 | 210 | 122 | 28 | 81 | 8 | C14 | C09,C13,C17,F18 |
| <a id="s33"></a>S33 | SC-11e/v1 | T/— | 2 / 5 | 211/364 | V | R,T, ngày và kỳ | 2 / 5 | 211 | — | 28 | 79 | 5 | F18 | C09,C13,C14,C17 |
| <a id="s34"></a>S34 | SC-12a/v1 | T/— | 2 / 5 | 212/365 | V | R,E, P unknown | 2 / 5 | 212 | 123–125 | 28 | 84 | 5 | D51 | — |
| <a id="s35"></a>S35 | SC-12b/v1 | b0/— | 2 / 5 | 213/366 | H | R,E,T, pending | 2 / 5 | 213 | 126–127 | 29 | 85 | 4 | D59.a | — |
| <a id="s36"></a>S36 | SC-12b/v2 | b1/S35 | 2 / 5 | 213/366 | H | R,T, settled bản mới | 2 / 5 | 213 | 128 | 28 | 81 | 7 | D59.b | — |
| <a id="s37"></a>S37 | SC-12c/v1 | T/— | 2 / 5 | 214/367 | V | R,E, PS có proof B | 2 / 5 | 214 | 129–130 | 29 | 85 | 7 | D56.PS | D44,D45,D61,F16 |
| <a id="s38"></a>S38 | SC-12d/v1 | T/— | 2 / 5 | 215/368 | V | R,E, FF | 2 / 5 | 215 | 131 | 28 | 83 | 6 | D44,F16 | D45,D56,D61 |
| <a id="s39"></a>S39 | SC-12e/v1 | T/— | 2 / 5 | 216/369 | V | R,E, PP | 2 / 5 | 216 | 132 | 28 | 83 | 6 | D45,F16 | D44,D56,D61 |
| <a id="s40"></a>S40 | SC-12f/v1 | T/— | 2 / 5 | 217/370 | V | R,E, policy gap | 2 / 5 | 217 | 133–134 | 28 | 83 | 7 | D61,F16 | D44,D45,D56 |
| <a id="s41"></a>S41 | SC-13/v1 | T/— | 2 / 7,8 | 218/371 | V | R,E,T,K07 | 2 / 78 | 218 | 135–137 | 41 | 128 | 13 | D57,F20 | — |
| <a id="s42"></a>S42 | SC-14a/v1 | T/— | 4,6,10 / 3,4,10 | 219/372,394 | V | E,T,K07, alias | 46A / 34A | 219 | 144 | 63 | 185 | 33 | E49 | — |
| <a id="s43"></a>S43 | SC-14b/v1 | T/— | 4,6,10 / 3,4,10 | 220/373,394 | F | E,T,K07 f | 46A / 34A | 220 | 145–147 | 61 | 188 | 113 | E51 | — |
| <a id="s44"></a>S44 | SC-15a/v1 | T/— | [] / [] | 221/374 | V | B,K01/03, empty | - / - | 221 | 148 | 2 | 15 | 6 | E11,F23 | — |
| <a id="s45"></a>S45 | SC-15b/v1 | T/— | 2 / ABS | 222/375 | V | B,K03/13 r | 2 / . | 222 | 149 | 14 | 45 | 7 | E43,F23 | — |
| <a id="s46"></a>S46 | SC-16a/v1 | T/— | 2,4,6 / 5,3,4 | 223/376 | V | B,K03, overlap g | 246 / 534 | 223 | 150–151,156 | 85 | 235 | 21 | E44,F24 | — |
| <a id="s47"></a>S47 | SC-16b/v1 | T/— | 2,4,6 / 5,3,4 | 224/377 | V | B,K03 r,g | 246 / 534 | 224 | 152–153 | 84 | 231 | 16 | E44,F24 | — |
| <a id="s48"></a>S48 | SC-16c/v1 | t0/— | 2,4,6 / 5,3,4 | 225/378 | H | B,T, version g | 246 / 534 | 225 | 154–155 | 84 | 231 | 17 | E44,F24 | — |
| <a id="s49"></a>S49 | SC-16c/v2 | t1/S48 | 2,4,6 / 5,3,4 | 225/378 | H | B,T, bản b thay đổi g,r | 246 / 534 | 225 | 154–155,157–158 | 83 | 232 | 21 | E44,F24 | — |
| <a id="s50"></a>S50 | SC-17a/v1 | T/— | 2,4,6 / 5,3,4 | 226/379,395 | V | B, K03/05/06, display | 246 / 534 | 226 | — | 82 | 219 | 17 | E37, nhánh ba phần | — |
| <a id="s51"></a>S51 | SC-17b/v1 | T/— | ABS / ABS | 227/380,395 | P | B presentation p | . / . | 227 | — | 0 | 7 | 4 | E37, presentation | — |
| <a id="s52"></a>S52 | SC-18a/v1 | T/— | 2 / 5 | 228/381,413 | V | T, thiếu currency | 2 / 5 | 228 | 159–160 | 15 | 75 | 6 | — | — |
| <a id="s53"></a>S53 | SC-18b/v1 | T/— | 2 / 5 | 229/382,414 | V | T, thiếu currency và hai cột amount, giữ cả hai vị trí và raw | 2 / 5 | 229 | 161–162 | 15 | 75 | 8 | — | — |
| <a id="s54"></a>S54 | SC-18c/v1 | T/— | 2 / 5 | 230/383,415 | V | T, width 5 | 2 / 5 | 230 | 163–164 | 15 | 75 | 5 | — | — |
| <a id="s55"></a>S55 | SC-18d/v1 | T/— | 2 / 5 | 231/384,416 | V | T, width 7 | 2 / 5 | 231 | 165–166 | 15 | 75 | 5 | — | — |
| <a id="s56"></a>S56 | SC-18e/v1 | T/— | 2 / 5 | 232/385,417 | V | T, opaque | 2 / 5 | 232 | 167–168 | 15 | 75 | 6 | — | — |
| <a id="s57"></a>S57 | SC-19a/v1 | T/— | 2 / 5 | 233/386,399–407 | R\* | RETB, hold và partial | 2 / 5 | 233 | 169–175 | 22 | 105 | 102 | — | — |
| <a id="s58"></a>S58 | SC-19b/v1 | T/— | 2 / 7,8 | 234/387,396 | F | T membership f | 2 / 78 | 234 | 138–140 | 41 | 128 | 5 | — | — |
| <a id="s59"></a>S59 | SC-19c/v1 | T/— | 2 / 7,8 | 235/388,397,418 | F | T ledger/region f | 2 / 78 | 235 | 141–143,176 | 41 | 130 | 14 | — | — |

S14←S13, S24←S23, S36←S35, S49←S48 là bốn predecessor duy nhất. Giữ semantics b0/b1 khác t0/t1. S22 và S52–59 không có parent. S52 thiếu currency, S53 thiếu currency và có hai cột amount, chi tiết §11.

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

<a id="assertion"></a>

### Hợp đồng khai triển từng assertion

Mỗi khóa dưới đây ghép với dòng S, source locator của selector, predicate và owner tại §§07–17, gate G0–11, profile parent nếu có, EC-G và custody ở §23. Object là phần tử được chỉ danh, attribute giữ nguyên selector. Ví dụ S01.M.S1.type đọc W249 tại Unit S1, đối type theo X rồi kiểm membership tại hai locator bằng N. Giá trị do W quy định, E chỉ đặt tên và phép kiểm. Giữ cả trạng thái chưa biết, không biến absence thành số 0. Input readiness chỉ cho đọc thiết kế. So sánh thực thi bị chặn tới khi đủ quyền, đầu vào và proof. Đảo bằng S, object, member hoặc claim tới W và endpoint, không join chỉ bằng giá trị.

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

<a id="in-ev"></a>

### IN, EV, META và USE

Snn.IN.kind.selector có tám kind dưới đây. Mỗi pin gắn cha kể cả khi trùng, mỗi bên nhận có một rc. Ở dòng cha 2–9 khởi tạo riêng h g l x detail cur dir basis model clock zone prec s. Dòng 10 chỉ g l scope. Áp điều kiện fee/j theo P7/P8 cha. Tạo b khi cùng I4/P3, review khi cùng I6/P4 theo cha, chuyển tọa độ về view. W L33–51,65–80 cấp issuer và literal. Tham chiếu receipt, digest, literal và khoảng hiệu lực theo từng phía.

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

Áp W L86–176 theo thứ tự dòng ED ghi ở bảng S và đúng version, `*` cho cả hai. Khóa nguồn mới là scenario/version/EV-090/view-key. Tách từng view-key theo khoảng trắng. KEEP không nhân dòng, ADD chỉ khi chưa có, old lưu trước REMOVE và REPLACE, CONFLICT giữ hai claim thêm /2. Tách phần trước dấu chấm theo + cho từng loc nhưng giữ một item. 2.319 − 109 + 22 + 5 = 2.237 EV. S34 dùng 123–125, S37 dùng 129–130. Đối độ dài và từng selector theo bảng dưới.

| Operation | Số tác động theo snap/version/key |
| --- | --- |
| KEEP tường minh | 23 |
| ADD | 22 |
| REMOVE | 109 |
| REPLACE | 61 |
| CONFLICT | 5 |
| **Tổng** | **220** |

| S | Selector gốc | Selector song song | W |
| --- | --- | --- | --- |
| 11 | I2.s | I2.s/2 | 98 |
| 20 | P2.fa | P2.fa/2 | 110 |
| 21 | P2.fa | P2.fa/2 | 113 |
| 22 | P2.ja | P2.ja/2 | 116 |
| 24 | P2.basis | P2.basis/2 | 117 |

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

E L1519–1561. Snn.META.evidence-key.field trên mỗi EV với sourceKey, viewKey, side, issuer, owner, scope, version, validFrom, validTo, available, text. Thay claim phải đối issuer mới và thời điểm sẵn sàng riêng. Snn.USE.evidence-key.claim-part.purpose giữ /2 trong identity. l tách transaction_id, reference_id, amount, currency, status, transaction_time. review tách fee và J. alias tách ref1 và ref2. Còn lại dùng hậu tố loại sau dấu chấm bỏ /2 ở tên loại. Part của ba loại đầu đã tính một lần trong IN. Mỗi usage cần document/version, item, claim, input_h, input_attr, purpose, target_h, target_attr, edge_no, rule_key, mapping_key, applicability và state tại cùng snapshot. Endpoint runtime còn thiếu. Xem B L1484–1506 và §11.

| Phần khai triển | Số khóa |
| --- | --- |
| 164 selector l × 6 literal | 984 |
| 9 review × 2 phần | 18 |
| 2 alias × 2 lần dẫn | 4 |
| **Tổng** | **1.006** |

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

<a id="members"></a>

### Đường ngược đến member, basis, Reason, claim và contribution của S01

Dùng khóa Unit, locator hoặc item tại W. Các bảng E sau là đường nối, không nhân OUT khi một item có nhiều usage. Phân biệt role của từng Reason, proof J0 và site. Đọc chỉ tiêu có dấu trước khi đối trị tuyệt đối.

**E L1570–1594 · Group · W locator**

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

**E L1598–1609 · Unit · W**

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

**E L1613–1624 · Unit · W**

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

**E L1628–1634 · W · Unit**

| W | Unit | Code | Role | Source selector |
| --- | --- | --- | --- | --- |
| 281 | X1 | S_DIFF | Primary | Status I4/P3 và authority B |
| 282 | X1 | A_DIFF | Additional | Amount I4/P3 |
| 283 | X1 | T_OUT | Additional | Timestamp I4/P3 |
| 284 | U1 | F_MISSING | Primary | EV-081/r.1, I6/P4 |
| 285 | Q1 | A_VALUE | Primary | I10.amount |

**E L1658–1669 · Unit · I**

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

**E L1673–1680 · Object · Attribute độc lập**

| Object | Attribute độc lập | W | Số khóa |
| --- | --- | --- | --- |
| Ω | type, scope | 249–258 | 20 |
| Từng Unit × từng occurrence hiện diện | occ, original | 249–258 | 36 |
| Từng occurrence của L | `*candidate` | 245,249–256 | 16 |
| I10 và P10 | `-candidate` | 245,257–258 | 2 |
| Q1, O1 | `-otherSide`, `-member` | 257–258 | 4 |
| **Tổng** |  |  | **78** |

**E L1684–1692 · Object · Attribute**

| Object | Attribute | W | Số |
| --- | --- | --- | --- |
| Ω | match, dup, status, amount, fees, timing, dt, outcome, basis | 262–271 | 90 |
| L | H, gI, gP, Lcheck, Xcheck, statusI, statusP, basisI, basisP | 262–269 | 72 |
| Q1,O1 | rawStatus, pairStatus, delta, missingReason | 270–273 | 8 |
| X1 | B, basisStatus, basisAmount, basisTime | 268,273 | 4 |
| U1 | observedDiff, `!inferFee` | 273 | 2 |
| Q1 | invalidAmount, `?nature` | 270 | 2 |
| O1 | batchAmount, batchProof | 271 | 2 |

**E L1696–1705 · Object · Attribute**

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

**E L1709–1713 · Object · Attribute**

| Object | Attribute | Status | W |
| --- | --- | --- | --- |
| F1 | fee, J, net, residual | V,V,V,V | 266,273 |
| F2 | fee, J, net, residual | V,V,V,V | 267,273 |
| U1 | fee, J, net, residual | I,I,I,I | 269,273 |

**E L1717–1723 · W · Object**

| W | Object | Site | Role | Evidence path selectors |
| --- | --- | --- | --- | --- |
| 281 | X1.S_DIFF | check-status | Primary | I4.status, P3.status, I4.s, P3.s, I4+P3.b |
| 282 | X1.A_DIFF | check-amount | Additional | I4.amount, P3.amount, I4.m, P3.m |
| 283 | X1.T_OUT | check-time | Additional | I4.transaction_time, P3.transaction_time, I4.t, P3.t |
| 284 | U1.F_MISSING | EV-081/r.1 | Primary | I6, P4, I6.m, P4.m, I6+P4.review |
| 285 | Q1.A_VALUE | I10.amount | Primary | I10.amount, I10.g, I10.scope |

**E L1727–1749 · Reason code · Confirmed P/A/V**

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

**E L1753–1762 · Population · Code**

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

**E L1766–1776 · Object · Attribute**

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

**E L1780–1789 · Object · Attribute**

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

**E L1793–1809 · W · Tập input selector**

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

**E L1817–1832 · KPI · W**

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

**E L1836–1843 · Measure · Tử số member**

| Measure | Tử số member | Mẫu số member | Ngoài mẫu | W |
| --- | --- | --- | --- | --- |
| K2 | S1–S4 | L | Q1,O1 | 316 |
| K3 | S1–S4,F1,F2 | L | Q1,O1 | 317 |
| K4 | S1–S4,F1,F2 | S1–S4,F1,F2,X1 | U1,Q1,O1 | 318 |
| K5 | X1 | L | Q1,O1 | 319 |
| K6a | U1 | L | Q1,O1 | 320 |
| K6b | U1,Q1 | Ω | ∅ | 320 |

**E L1847–1864 · Member · Unit**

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

**E L1868–1878 · Measure · Member**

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

**E L1882–1889 · Measure · Member count**

| Measure | Member count | W322 reference |
| --- | --- | --- |
| OIG | 8 | 800005 VND |
| OPG | 5 | 500000 VND |
| OPN | 3 | 297500 VND |
| VIG | 8 | 800005 VND |
| VPG | 5 | 500000 VND |
| VPN | 3 | 297500 VND |

**E L1893–1899 · Member · Selector riêng**

| Member | Selector riêng |
| --- | --- |
| S1 | member, delta, abs, contribution |
| S2 | member, delta, abs, contribution |
| S3 | member, delta, abs, contribution |
| S4 | member, delta, abs, contribution |
| X1 | member, delta, abs, contribution |

**E L1903–1908 · Unit · Transaction**

| Unit | Transaction | Economic item | Fee proof | J proof | Disposition |
| --- | --- | --- | --- | --- | --- |
| F1 | 5738 | IT-027 | EV-040/f.1 | EV-042/j.1 | Fee đủ, J0 có proof |
| F2 | 7185 | IT-084 | EV-041/f.1 | EV-043/j.1 | Fee đủ, J0 có proof |
| U1 | 0397 | Chưa xác định | EV-081/r.1, phần Fee | EV-081/r.1, phần J | I đối với cả hai |
| S1–S4,X1,Q1,O1 | Theo từng Unit | — | — | — | O đối với measure này |

**E L1912–1920 · Object · Attribute riêng**

| Object | Attribute riêng | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| aggregate | total, unknownMissingCount | 2 |
| U1 | proof, infer | 2 |
| F1,F2 | source, proof, transaction, covered | 8 |
| IT-027, IT-084 | item, amount, unit, currency, deduction, contribution, multiplicity | 14 |
| **Tổng Fee** |  | **41** |

**E L1924–1933 · Object · Attribute riêng**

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

**E L1937–1950 · S · Transaction/item**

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

**E L1954–1962 · Object · Attribute**

| Object | Attribute | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| F1,F2,U1 | level | 3 |
| F1,F2 | member, gross, fee, J, net, residual, abs, contribution | 16 |
| U1 | `?residual` | 1 |
| aggregate | signed, abs, full, partial, unexplained, insufficient | 6 |
| **Tổng** |  | **41** |

**E L1966–1972 · Object · Attribute**

| Object | Attribute | Khóa |
| --- | --- | --- |
| Ω | eligibility | 10 |
| aggregate | enough, missing, outside, covN, covD | 5 |
| S1–S4,F1,F2,X1,U1 | member, signedEach, abs, inWindow, contribution | 40 |
| aggregate | in, out, H, signed, abs, mean, meanAbs, maxAbs, condition | 9 |
| **Tổng** |  | **64** |

**E L1976–1985 · Measure · Population kiểm**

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

<a id="meas"></a>

### MEAS · miền kiểm ở cấp member

S01.MEAS.measure.object.attribute. Với mỗi cặp ghi ba thuộc tính eligibility, role, value. Ω gồm đúng 10 Unit ở bảng W249–258. K7 theo 21 code, P và A tại Unit, V tại site. Confirmed X1 có ba site, Review X1/U1/Q1 có năm site, tạo 105 + 231 cặp. K8 hai mode × IG/PG/PN × chín vị trí phía tương ứng. K10 giữ 20 coverage và hai item. K13 năm measure trên Ω và hai receipt. Không áp trọn MEAS cho biến thể.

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

<a id="out-w"></a>

### OUT · SC-00/v1

Từng dòng lấy tích Object × Attribute trong chính dòng, tách danh sách theo khoảng trắng. S01.group.object.attribute giữ dấu chấm nội bộ. Lấy prefix đầu attribute làm trạng thái ở bảng comparator rồi bỏ đúng một prefix khi dựng identity. 187 dòng, 2.334 khóa. W là dòng nguồn.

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

<a id="out-v"></a>

### OUT · Biến thể

Mỗi token của đúng dòng là một selector nguyên vẹn, không tách theo dấu chấm. Snn.token sau khi lấy prefix trạng thái như trên. Không bỏ old., old.range, dấu của Timing, p./a. hoặc subreport. 88 dòng, 786 khóa. Có thể có nhiều dòng cho một S. Không mượn oracle của S01.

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

Giới hạn về V, subreport, byte và lịch sử. S52 là mất currency. S53 mất currency và có hai cột amount. old.range của S59 không tạo predecessor.

| Stage | Population | Unit | ΣP | Thiếu | ΣA |
| --- | --- | --- | --- | --- | --- |
| clean | C | 1 | 1 | 0 | 3 |
| clean | R | 3 | 2 | 1 | 5 |
| fault | C | 1 | 0 | 1 | 3 |
| fault | R | 3 | 0 | 3 | 5 |
| restore | C | 1 | 1 | 0 | 3 |
| restore | R | 3 | 2 | 1 | 5 |

| Population | Members | Tập A từng code |
| --- | --- | --- |
| C | x | S_DIFF,A_DIFF,T_OUT |
| R | x,u,q | S_DIFF,A_DIFF,T_OUT,F_MISSING,T_DATA |

| Phân loại | Số tọa độ |
| --- | --- |
| 4 trạng thái × 2 population × 21 code × 3 thuộc tính | 504 |
| P/A được định vị và V(F_MISSING) của S42 | 63 |
| Không có relation trong tập code đã xác định, cần kiểm absence | 411 |
| V với site u/7 hoặc u/8 có locator riêng | 6 |
| V của các code trên x chưa có enumeration site đầy đủ trong oracle variant | 24 |
| **Tổng** | **504** |

| S | Version a | Version b | Disposition |
| --- | --- | --- | --- |
| 46 | v1 | v1 | Có cross proof, X1 xuất hiện một lần trong tập hợp |
| 47 | v1 | v1 | Chưa chứng minh overlap |
| 48 | v1 | v1 | Giữ báo cáo theo bản đã ghim |
| 49 | v1 | v2 | Giữ riêng hai phiên bản |

| S | Side | Trước | Sau | Vùng cần kiểm |
| --- | --- | --- | --- | --- |
| 52 | I | [34,43) | [34,34) | Header [0,59), data [59,113) |
| 53 | I | [35,43) | [35,41) | Header [0,66), data [66,120) |
| 54 | I | [86,90) | [86,86) | I2 [68,118), 5 ô |
| 55 | I | [121,121) | [121,123) | I2 [68,124), 7 ô |
| 56 | I | [68,68) | [68,69) | [68,123), dòng 2 đến EOF |
| 59 | P | [172,172) | [172,175) | [172,175), dòng 4 đến EOF |

| Snapshot đọc | Nguồn lịch sử | Selector cần bảo toàn |
| --- | --- | --- |
| S14 | S13 | I2.ci, P2.cp2, P3.cp3, CIcount, CPcount, group, unitCount, B.n, B.d, B.r |
| S24 | S23 | d+1, M1, absence M2 |
| S36 | S35 | P2.pending, B |
| S49 | S48 | b.v1, b.P3 |
| S57 reread | S57/v1 | I1.header, P1.header, R.I2, R.P2, G.P2, U.I2, hold, g, absence overlap, absence opaque |

<a id="p63"></a>

### P63 · Quan hệ parent, S và verification-key

Với S02–59 chỉ nối primary tại đúng S tới từng OUT của S đó. Giữ .a, .b, .PS và nhánh E37 cho applicability, chiếu về parent khi đối BU. S01 chỉ thêm S01. trước đúng các khóa whitelist sau. 888 quan hệ, 648 khóa khác nhau. Không sinh từ group, không cấp expected cho cả ca.

| Parent | Selector được tham chiếu ở S01, bỏ tiền tố S01. |
| --- | --- |
| E40 | `K1.agg.omega K3.agg.ratio K5.agg.ratio K6a.agg.ratio VR.agg.sumA K9.agg.signed K9.agg.abs K11.agg.signed K11.agg.enough K11.agg.missing K12.agg.in K12.agg.out` |
| F25 | `K1.agg.s K1.agg.f K1.agg.x K1.agg.ui K1.agg.uq K1.agg.outside K3.agg.ratio K9.agg.signed K9.agg.abs K10Fee.agg.total K10J.agg.total K11.agg.signed K11.agg.covN K11.agg.covD K12.agg.in K12.agg.out K12.agg.missing K12.agg.maxAbs` |

[Về mục lục](#muc-luc)

<a id="fd1-20"></a>

## 20. Reverse Reconciliation and Coverage Results

AS-C08 · Đối đa tập cả hai chiều rồi mới đếm khóa. Kiểm riêng mismatch selector, version, scope, ordinal, role, restriction và orphan. Các mốc F3 L1519–1528 và L1534 trở đi dưới đây là bằng chứng thiết kế kế thừa. Xem phép đối trên bản khóa ở báo cáo V-F19/20. Không có cơ sở cộng các namespace thành mẫu số chung.

| Hướng | Evidence và kết quả | Giới hạn |
| --- | --- | --- |
| Source→Assertion | Catalog, operation, W object và selector có đường tới namespace tương ứng | Không bổ sung expected ngoài W |
| Assertion→Source | 3.120 OUT có S-ID và locator, đối ngược về W/contract | Tên selector riêng của E mang mức CT |
| Snapshot→Assertion | 59 snapshot có OUT, kể cả S51 chỉ presentation | Không nhân W cho variant |
| Assertion→Snapshot | 0 orphan, bốn predecessor đúng | `old.range` không được hiểu thành predecessor |
| UAT→Snapshot→Assertion | 888 tuple đúng primary, 48 group không sinh expected | 154 NO_DIRECT |
| Member→Assertion | 824 cặp MEAS và 2.472 thuộc tính | Không suy eligibility runtime |
| Claim→Assertion | 2.237 EV, 1.006 part, 3.068 USE | Issuer thiếu và endpoint runtime còn GAP |
| Contribution→Assertion | Hai item Fee, hai J0 proof, member và coverage riêng | U1 thiếu bằng chứng |
| Restriction→Assertion | 21 OUT mang prefix restriction và gate riêng của snapshot | Prefix không bao quát mọi restriction nghiệp vụ |
| Assertion→Design | B lineage, C owner/processing, D output, E method/receiver | Runtime và HUMAN UAT chưa thực hiện |

| Coverage | Tử / mẫu có căn cứ | Kết luận |
| --- | --- | --- |
| Historical parent index | 206/206 | Đối chỉ mục |
| Direct fixture | 52/206 | 154 thiếu trực tiếp |
| Snapshot index | 59/59 | Có dòng và đường truy |
| Predecessor | 4/4 | Đúng khóa |
| IN inventory | 6.614/6.614 | Đúng contract |
| META structure | 24.607/24.607 | Đúng trường |
| USE design identity | 3.068/3.068 | Chưa xác định runtime edge |
| MEAS pair | 824/824 | Đúng grain |
| MEAS attribute | 2.472/2.472 | Đúng khai triển |
| OUT identity | 3.120/3.120 | Khớp canonical |
| Primary assertion links | 888/888 | Đúng phạm vi |
| Historical raw projection | 59/59 | KT |
| Independent business verification | 0/59 | KT, chưa thực hiện |
| Expected/actual | NOT_PERFORMED | CB |
| Global Expected Coverage | UNKNOWN DENOMINATOR | Chưa đủ căn cứ |

OUT gồm 2.334 + 786 = 3.120 distinct. Sắp chuỗi identity đầy đủ tăng theo ký tự, UTF-8, LF sau từng khóa kể cả cuối. E L2578 ghi `d7eeb8f2cbd4d1f1687820c64b3aa23904f973285767c9c8c3af445793b3455b`. Hash không thể chứng minh status, locator hoặc authority. Phải đối lại riêng bảng selector và prefix. E là authority duy nhất cho một số tên kiểm. DS-01/SC-00/v1 FROZEN AT CHG-027. Raw projection lịch sử 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Phiên đã thấy oracle không đủ tư cách clean executor. Global Expected Coverage UNKNOWN DENOMINATOR.

[Về mục lục](#muc-luc)

<a id="fd1-21"></a>

## 21. Four Representative Trace Paths

R L397–400 ↔ F3 L1606–1609. Xuôi từ REQ theo đúng loại cạnh §§08–09 tới field và output, ngược từng selector theo §§11–20. Kiểm được đường thiết kế, chưa chứng minh phần mềm hay quyền xuất thực tế.

<a id="f-rt01"></a>

### F-RT01 · REQ-A-03 → BR-A-03 → BDR-01/02/12

REQ-A-03→BR-A-03→BDR-01/02/12→FM-A-10,22–28→Candidate/Unit

FM-A-10 → FLD-EV-003 (L/G), FM-A-22–28 → tình trạng lần xuất, Source Original, Candidate và Unit. Lần ngược theo bản xuất và vị trí để kiểm cả danh tính và nguyên vẹn.

DQ-04 · F10/F11 → SC-03a/03b. Results và Source Traceability giữ mọi occurrence, cả bản đổi.

S09/S10→occurrence→g/l→Original. Bắt trường hợp cùng gốc nhưng literal thay đổi. S09 hai lần nguyên vẹn giữ hai locator, một Candidate I. S10 cùng gốc nhưng khác literal, giữ 1:2, M_MULTI và DUP_CHANGED, hoãn tổng đại diện. Gộp theo ID sẽ làm mất occurrence. NV kiểm JR03.

<a id="f-rt02"></a>

### F-RT02 · REQ-B-03 → BR-B-04 → BDR-06/13

REQ-B-03→BR-B-04→BDR-06/13→M/F/J→residual

Từ M và từng F/J có hiệu lực đến FLD-B-003/004, residual FLD-B-010 và contribution FLD-E-003. FM-E-14/15 dựng KPI-10/11.

DQ-03/07 · F06/F07 → SC-08c/SC-09 v1,v2. Truy Business Summary về khoản, Results về basis. DT-D-03 của F06 dựa trên Timing độc lập.

S21,S23–24→basis, contribution, claim. Kiểm thêm BDR-05/07 theo CF-004F-01. CV kiểm JR07 → AP08. S21 không chọn một Fee dù Timing có kết luận độc lập. S23–24 phải đọc đúng T, không mang claim t1 về t0. CF-004F-01 giữ cả bốn T bên dưới.

| BR | Typed edge | Ý nghĩa |
| --- | --- | --- |
| BR-B-04 | T→BDR-05 | Amount, currency và basis |
| BR-B-04 | T→BDR-06 | Fee |
| BR-B-04 | T→BDR-07 | Adjustment |
| BR-B-04 | T→BDR-13 | Bằng chứng |

<a id="f-rt03"></a>

### F-RT03 · REQ-D-02 → BR-D-04 → BDR-15/16

REQ-D-02→BR-D-04→BDR-15/16→FM-D-08–11→FM-E-11

FM-D-08/09/10/11 → FLD-D-006/007/008/009 → FM-E-11. Gỡ ngược mã A_VALUE về hai vị trí nguồn, phân biệt đếm unit và vị trí.

DQ-11 · F20 → SC-13 · DT-D-04/KPI-07 → Exception List, Business Summary và Source Traceability.

S41→A_VALUE→hai site→P/2,P/3→cha P/7,P/8. CV kiểm JR06. A_VALUE có P/A/V = 0/1/2 trong S41. Nếu đếm hai Unit vì có hai vị trí, tổng sai. Đảo thứ tự đọc vẫn truy được cả hai site.

<a id="f-rt04"></a>

### F-RT04 · REQ-E-04 → BR-E-06/07 → BDR-17/18 theo từng tuple §2

REQ-E-04→BR-E-06/07→BDR-17/18→FM-A-21,E-18–21,E-03/04

FM-A-21 → snapshot, FM-E-18–21 → scope/version/coverage, FM-E-03/04 → contribution và công bố. Kiểm cùng C, T, member, khoản và bản kế tiếp.

DQ-09/10/11 · F23–25 → SC-15a/b, SC-16a/b/c, W SC-00. Từ Summary lần lại Results, Exception List và Source Traceability. OQ-F-07/08 chặn tổng khi chưa hòa giải.

S44–49,W→permission→member→contribution→receipt và version. NV kiểm JR04, CV kiểm JR08. S44 B=0/0 khác thiếu nguồn ở S45. S46–49 cấm cộng hai báo cáo chưa chứng minh tập giao và version. Chỉ đọc tổng do C5 cho phép.

[Về mục lục](#muc-luc)

<a id="fd1-22"></a>

## 22. Integrated Design Walkthrough Evidence

Đây là kiểm chứng tích hợp bằng cách đọc thiết kế. Mỗi tuyến giữ scope, C/T và snapshot khi đảo từ output. Điều kiện trái là phản ví dụ cần phát hiện, không phải kết quả HUMAN UAT. Tại cả sáu tuyến, hành vi sản phẩm và actual chưa được kiểm.

<a id="f-w01"></a>

### F-W01 · Direct S1 và bridge F1

S01 W L249,253,259–280 ↔ §19 M/R. Từ Results JR01 mở Trace JR07 về cặp, basis, cùng sự kiện, M và claim. So hai đường cùng giá trị I.

| Thành phần | S1 | F1 |
| --- | --- | --- |
| Internal | I/2, G-I-0417 | I/3, G-I-0159 |
| Provider | P/5, G-P-0151 | P/8, G-P-0226 |
| Candidate | CI2,CP5 | CI3,CP8 |
| Unit | S1 | F1 |
| Currency | VND | VND |
| Basis | Gross/gross | Gross/net |
| I | 100.000 | 100.000 |
| P | 100.000 | 99.000 |
| Fee | Ngoài bridge | IT-027, 1.000 |
| Adjustment | Ngoài bridge | J0, EV-042 |
| Δ | 0 | Ngoài miền direct |
| Residual | Ngoài bridge | 0 |
| Outcome | RECONCILED | EXPLAINED |

F1 có r=0 vì 100.000 − 1.000 + 0 − 99.000 = 0. Không gán Δ=1.000 như một lỗi direct. Đảo IT-027 và EV-042 theo locator P8. Thiếu chứng từ J0 không được mặc định 0.

Phiếu chuẩn bị · [FU01](phase_4_human_uat_and_handoff.md#fu01) và [FU02](phase_4_human_uat_and_handoff.md#fu02)

<a id="f-w02"></a>

### F-W02 · Fee và Adjustment tranh chấp

W L199–201,352–354. NV đọc JR01, CV theo JR06 về cả hai claim ở AP08. Đối riêng tính đầy đủ của Fee và J với Δt và basis.

| Snapshot | Evidence | Kết luận được phép | Phần giữ mở |
| --- | --- | --- | --- |
| S20 SC-08b | P2.fa và P2.fa/2, IT-027, 5.000/3.000 cùng issuer | Hai giả thiết r=0/2.000. U/E_CONFLICT khi các chiều khác sạch | Fee đại diện, r |
| S21 SC-08c | Cùng conflict Fee, J0 độc lập, Δt=+172801 | X với basis Timing, primary E_CONFLICT, additional T_OUT | Fee và r |
| S22 SC-08d | Fee 1.000 đủ, JT-201 có +200/−200 | Hai giả thiết r=+200/−200. U/E_CONFLICT khi các chiều khác sạch | J đại diện, r |

Chọn claim cho ra r nhỏ hơn sẽ che conflict. Giữ mở số phụ thuộc, không hoãn riêng kết luận có chứng cứ Timing độc lập. Đối thêm S25–28 với §13 để phân biệt bằng ngưỡng và vượt một giây.

Phiếu chuẩn bị · [FU03](phase_4_human_uat_and_handoff.md#fu03) và [FU04](phase_4_human_uat_and_handoff.md#fu04)

<a id="f-w03"></a>

### F-W03 · Hai lần nhận và lịch sử SC-05

CF-004F-02 · SC-05 W L193,346 và ED theo §19. NV JR03 từ hai lần nhận tới G/L/X. CV JR05 chọn từng manifest rồi quay về t0 với đúng quyền. Không gộp trước proof.

| Thuộc tính | S13/v1 | S14/v2 |
| --- | --- | --- |
| Raw | I2,P2,P3 | I2,P2,P3 |
| P cha | 5,5 | 5,5 |
| Hai lần nhận P | Bảo toàn | Bảo toàn |
| G/L/X giữa hai lần | Chưa đủ | Được cấp tại t1 |
| Candidate I | 1 | 1 |
| Candidate P | 2 | 1, chứa P2/P3 |
| Unit | Một nhóm 1:2 | Một cặp |
| Outcome | U/M_MULTI | S |
| B.n | 0 | 1 |
| B.d | 1 | 1 |
| B.r | 0/1 | 1/1 |
| Predecessor | — | S13 |

| Khóa | Căn cứ |
| --- | --- |
| `S13.B.n/d/r` | 0,1,0/1 tại t0 |
| `S14.B.n/d/r` | 1,1,1/1 tại t1 |
| `S14.old.B.n/d/r` | 0,1,0/1 của t0 |

Mỗi n/d/r là ba selector. Tại t0 S13 B=0/1, tại t1 S14 B=1/1, đọc S14.old và S13 vẫn B=0/1. Predecessor một chiều không chuyển ownership, claim hoặc membership ngược.

| Trường hợp | Cơ chế phát hiện ở thiết kế |
| --- | --- |
| S14 đúng 1/1 nhưng S13 bị ghi đè | So manifest, historical B và predecessor |
| S13 vẫn 0/1 nhưng dùng G/L/X t1 | Kiểm evidence availability và REMOVE W99 |
| Mất một occurrence sau hợp Candidate | Đối pin, hai receipt, membership và multiset |
| `S14.old.B.*` trỏ current | So identity historical và nguồn S13 |
| Đúng phân số nhưng sai member | So Candidate, Unit và role từng member |
| Historical read tự chọn phiên bản mới nhất | Yêu cầu explicit K/s, version |
| Permission t1 áp ngược cho t0 | Kiểm permission theo context và scope đã ghim |

Phiếu chuẩn bị · [FU05](phase_4_human_uat_and_handoff.md#fu05) và [FU06](phase_4_human_uat_and_handoff.md#fu06)

<a id="f-w04"></a>

### F-W04 · Business Summary, KPI và publication

S01 W L311–327 ↔ MEAS và contribution §19. NV JR04 đọc số, CV JR08 mở member, numerator và denominator, trở lại đúng scope. Kết quả dưới đây chỉ có hiệu lực với tập đã xác định.

| KPI | Tử/mẫu, member hoặc contribution | Coverage và giới hạn |
| --- | --- | --- |
| 01 | Ω=10, I/Q/O=8/1/1. S/F/X/Ui/Uq/O=4/2/1/1/1/1 | 10/10 |
| 02 | S/I=4/8=50% | 8/8 |
| 03 | (S+F)/I=6/8=75% | 8/8, hai receipt |
| 04 | (S+F)/(S+F+X)=6/7 | 7/7, ngoài U1,Q1,O1 |
| 05 | X/I=1/8 | 8/8 |
| 06 | Ui/I=1/8, (Ui+Q)/Ω=2/10 | 8/8 và 10/10 |
| 07 | Confirmed 1 Unit, Review 3 Unit. ΣA=3/5 | Primary 1/1,3/3 |
| 08 | IG=800.005, PG=500.000, PN=297.500 VND | 8/8,5/5,3/3 riêng |
| 09 | ΣΔ=+5, Σabs(Δ)=5 | Đủ 5, thiếu 0, ngoài 5 |
| 10 | IT-027+IT-084=2.000. J=0 trên hai giao dịch có proof | Fee/J riêng 2/3 cặp |
| 11 | Tổng r và abs(r)=0 trên F1,F2 | Đủ 2, thiếu 1, ngoài 7 |
| 12 | Trong/ngoài/thiếu=7/1/0. ΣΔt=172801, TB=21600,125 giây | 8/8, max abs=172801 |
| 13 | Δ 5/5, Fee 2/3, J 2/3, r 2/3, Timing 8/8, receipt 2/2 | Từng metric giữ grain riêng |

| Mức | Owner | Điều kiện |
| --- | --- | --- |
| L1 | C3 | Giữ mở conclusion, dimension hoặc item chưa đủ proof |
| L2 | C5 | Hoãn kết quả đầy đủ của measure |
| L3 | C5 | Hoãn công bố toàn kỳ |
| Technical blocking | C4 | Chặn stale, uncommitted hoặc inconsistent view |
| UI/export | C6 | Trình đúng restriction, coverage và cause |

IT-027 và IT-084 mỗi item một lần. Không cộng IG, PG, PN thành một tổng. Không lấy Fee/J 2/3 làm 3/3 hoặc cộng subreport overlap. Giữ fraction exact của S51, policy midpoint OPEN. Chặn đóng khi trình observed hoặc partial như số toàn kỳ đã xác nhận, hoặc biến display tier thành priority, deadline hay SLA chưa được PO duyệt (D L7779–7782).

Phiếu chuẩn bị · [FU07](phase_4_human_uat_and_handoff.md#fu07) và [FU08](phase_4_human_uat_and_handoff.md#fu08)

<a id="f-w05"></a>

### F-W05 · Empty, missing, opaque và raw hold

JR02/JR06/JR07. NV đọc trạng thái nhận trước outcome. CV mở ledger và byte trước khi xem khả năng công bố. Đảo từ vị trí về receipt theo AP01. Không biến hàng chưa gán thành transaction.

| Snapshot | Receipt/inventory | Kết luận thiết kế |
| --- | --- | --- |
| S02 | I có một dòng, P header-only, hai phía khai báo nhận | U/M_NO_P trong phần được rà, receipt lịch sử PARTIAL |
| S44 | Hai file chỉ header được xác nhận | Ω rỗng, B=0/0 |
| S45 | I nhận, P ABSENT | 1/2 nguồn, chỉ phần quan sát |
| S52 | SC-18a thiếu currency | Giữ raw, không suy currency |
| S53 | SC-18b thiếu currency và hai cột amount | Giữ cả hai vị trí và raw, không chọn cột |
| S54–55 | Record có 5 hoặc 7 ô | Giữ locator và raw contract error |
| S56 | Quote chưa đóng | Opaque region, số record chưa rõ |
| S57 | Hai phía nhận, một occurrence chưa được phân bổ | Một Unit UP, I2 giữ hold |
| S59 | Vùng P chưa đóng sau hai record | Kiểm đồng thời overlap và missing region sau lock |

| S | Phía | Trước | Sau | Inventory cần giữ |
| --- | --- | --- | --- | --- |
| 52 | I | `[34,43)` | `[34,34)` | Header `[0,59)`, data `[59,113)` |
| 53 | I | `[35,43)` | `[35,41)` | Header `[0,66)`, data `[66,120)` |
| 54 | I | `[86,90)` | `[86,86)` | I2 `[68,118)`, 5 ô |
| 55 | I | `[121,121)` | `[121,123)` | I2 `[68,124)`, 7 ô |
| 56 | I | `[68,68)` | `[68,69)` | `[68,123)`, dòng 2 tới EOF |
| 59 | P | `[172,172)` | `[172,175)` | `[172,175)`, dòng 4 tới EOF |

S57 W403–407 có R={I2,P2}, G={P2}, U={I2}, G ∩ U rỗng. Receipt và lineage 2/2, assignment 1/2. Chỉ có UP, INCONCLUSIVE DT-D-04, M_NO_I trong phần đã rà, B=0/1, Ui/I=1/1. I2 có hold, owner, reason, locator và điều kiện xét lại. Hoãn số toàn kỳ. S59 chỉ là nghĩa vụ sau lock.

Phiếu chuẩn bị · [FU09](phase_4_human_uat_and_handoff.md#fu09) và [FU10](phase_4_human_uat_and_handoff.md#fu10)

<a id="f-w06"></a>

### F-W06 · Historical evidence có và thiếu fixture

[F20](#uat-f20) DIRECT · BU776, R608, W218/371, C2181, E1103/1131/2547. Từ REQ-D-02/03/04 và E-02 qua F-RT03 về [S41](#s41) SC-13/v1. Đối 13 OUT theo §19, một nhóm, hai locator P2←7 và P3←8, A_VALUE 0/1/2. Đảo qua JR03 và JR07 tới đúng hai literal.

[A01](#uat-a01) NO_DIRECT · BU11, VA34/36, R408. Có thiết kế ghép và lineage cho I1/P1, mã R và H. Không lấy S1 của W thay predicate còn thiếu. BA/PO xử lý GAP-E1-003.

[S42](#s42) W372 ↔ E2382–2418. Kiểm primary, ΣA, alias, u.7.V và hai lần dẫn. Chưa đủ enumeration V của x. Không điền 24 tọa độ theo suy diễn. Chuyển EC-G01/GAP-E1-005 cho Reviewer/PO. Truy được phạm vi chỉ mục, chưa có so sánh độc lập.

Phiếu chuẩn bị · [FU11](phase_4_human_uat_and_handoff.md#fu11) và [FU12](phase_4_human_uat_and_handoff.md#fu12)

[Về mục lục](#muc-luc)

<a id="fd1-23"></a>

## 23. Discrepancies, Findings, GAP and Regression

Giữ từng authority và receiver. Các quan sát về phép trích không thay đổi nguồn, oracle hoặc quyết định. Khi sai khác mới có thể đổi outcome, tiền hay quyền, dừng nhánh liên quan, ghi F-ISS, cả hai locator, tuple, tác động và yêu cầu PO. Phase 3 DONE WITH APPROVED EXCEPTIONS. TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử của TASK-003E và P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED theo CK L769–773.

SC-01a/v1 và WT02/S02/DW13/V-D19 PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. S18 khác currency. S20/S22/S29–32 có expected có điều kiện. S42–43 thiếu enumeration 24 tọa độ V của x. S43/S58/S59 chỉ được xét stimulus sau actual lock và quyền riêng. S46–49 giữ historical subreport limitation. S51 midpoint OPEN. S52–56 giữ ranh giới raw, S56/S59 có vùng opaque. S57 giữ I2 ở raw hold và hoãn chỉ tiêu toàn kỳ phụ thuộc phân bổ.

<a id="obs"></a>

### P80-R01–03 · Quan sát và liên kết hai chiều

F2 L2027–2031 và REV2 L292–296,317–334,363–369. OBS-nn và F2-OBS-nn là một quan sát. Giữ 5 gốc với 17 cạnh F-AC và 9 cạnh P4-AC. Xem hướng ngược ở §§24–25. Các hành động dưới đây là điều cần giữ khi rà, chưa xác nhận inverse ngoài loại cạnh.

| ID | Nguồn và grain | Chênh lệch | Contract sau REV2 | Giới hạn | Receiver |
| --- | --- | --- | --- | --- | --- |
| F2-OBS-01 | C L310–325 ↔ L270–289, `(J,P)` | 37/46, common 32, chỉ S 5, chỉ D 14 | VC02→05/13/14, F-AC-02/15/18, P4-AC-01/06 | Không xác nhận J–step là inverse hoàn toàn | Reviewer đối 19 tuple chênh lệch, PO quyết định nếu cần sửa thiết kế |
| F2-OBS-02 | R L119–136 ↔ L144–229, `(BDR,FM)` | 217/218, common 216, 1/2 khác phía | VC03/07/12, F-AC-03/04/15, P4-AC-02/06 | Không đồng nhất allocation với citation | Đối ba tuple theo relation type, receiver B/C/F |
| F2-OBS-03 | R L144–229 ↔ C L1720–1745, `(BR,FM)` | 134/137, common 131, 3/6 khác phía | VC03/06–12, F-AC-03/04/09/15, P4-AC-02 | Không dùng riêng functional citation để phủ toàn processing | Rà 9 tuple và đường consumer, receiver C/E/F |
| F2-OBS-04 | D L7258–7259,7322–7323 ↔ L606,7233 | Ký pháp điều hướng rút gọn có thể gây hiểu sai JR05 | VC13, F-AC-11/15/17, P4-AC-04 | Không cho phép 08D→V07 | Đối JR05, U03, DW06/24, D3-H08/18, receiver D/E/F |
| F2-OBS-05 | BD/REQ–output ↔ DD/FM producer closure | 8/83 tổ hợp và BDR18→T cần trace ngoài producer | VC03/12/13/16, F-AC-04/10/11/15, P4-AC-02/04/06 | Chưa xác nhận mọi cạnh bằng producer-only closure | Đối các edge drill-down, AP, permission và historical context, receiver F |

Năm F3-OBS ở F3 §22.3 là nhóm riêng. Mọi chuẩn hóa sau đây chỉ dùng trong phép đối khóa. Giữ cả hai cách ghi khi đọc nguồn.

| ID | Hai căn cứ và khóa | Phát hiện, tác động | Cách xử lý và receiver |
| --- | --- | --- | --- |
| F3-OBS-01 | W285 ↔ E1723, K7 Review V | `I/10.amount` và `I10.amount` khác biểu diễn locator. Ban đầu tạo 21 khóa riêng mỗi phía | Áp quy ước W78, giữ raw và locator. Đối lại 824/824. Reviewer kiểm serialization, F giữ cross-reference |
| F3-OBS-02 | W358–359 ↔ E variant S27–28 | Dấu âm Unicode của giá trị và dấu ASCII trong tên token gây hai identity khác lúc dựng thử | Chuẩn hóa riêng tên selector signed Timing, giữ dấu và nghĩa giá trị gốc. Tái kiểm OUT và P63 |
| F3-OBS-03 | W404 ↔ E S57 | Lần khai triển nguồn đầu thiếu một nghĩa vụ absence, `-I2.reason` | Bổ sung vào phép trích trong bộ nhớ theo W404. Giữ đúng absence, tái kiểm 102 OUT S57 |
| F3-OBS-04 | W268 ↔ E dòng R.X1 | Lần khai triển chung cho cặp ban đầu thiếu B và ba basis riêng của X1 | Đối lại W268 và contract độc lập status/amount/time. Tái kiểm R=180, S01=2.334 |
| F3-OBS-05 | C2197 ↔ E1269,1331 | S57 dùng class R và ký hiệu R\* | E1269 giải thích rõ cùng raw-hold class. Giữ cả hai literal khi dẫn nguồn |

| Nhóm | Dependency đã tái kiểm | AC chịu ảnh hưởng nếu hồi quy |
| --- | --- | --- |
| Locator K7 | Site→P/A/V→K7→Summary | F-AC-10/11/14/15, P4-AC-04/06 |
| Signed Timing | W→OUT→C07/C25→P63 | F-AC-08/14/15, P4-AC-03/05/06 |
| S57 absence | Hold→Unit→outcome→publication | F-AC-06/09/10/11/14, P4-AC-03/04/05 |
| Basis X1 | B→assessment→Reason→KPI | F-AC-09/10/14, P4-AC-03/04 |
| CF-004F-01 | P08→VC01/03/07/09/12→F-RT02 | F-AC-03/04/06/08/10/15, P4-AC-02/03/06 |
| CF-004F-02 | Membership→history→B→publication | F-AC-07/10/11/12/14/15/17, P4-AC-04/05/06 |

<a id="findings"></a>

### Bốn finding và 13 OQ vẫn OPEN

| Finding | Kết quả kiểm thiết kế | Phần bị chặn | Owner/receiver và evidence mở lại |
| --- | --- | --- | --- |
| REV-003E-07 | Giữ g/l riêng, purpose original/integrity, selector và AP08 | 171 record g lịch sử chưa được xác minh lại | PO phân công source/executor. Cần inventory 171 record, item, locator, membership, digest. B/C/E/F |
| REV-003E-08 | Tách issuer, version, scope, validity và claim operation | 88 record thiếu issuer_literal | Chủ phiếu/BA, PO. Cần issuer từng claim, 22 ADD,61 REPLACE,5 CONFLICT. C/E/F |
| REV-003E-09 | Receipt phải bind đúng phía, projection, C/T/version và count | SC-01a/v1 PARTIAL | Source/custodian do PO phân công. Cần receipt, inventory và digest đúng view. C/D/E/F |
| REV-003E-10 | Tách clean input, actual lock và comparison | Independent verification 0/59 | PO/custodian/clean executor/Reviewer. Cần gate độc lập đầy đủ. E/F và runtime |

| OQ | Phần có thể tiếp tục | Điều kiện chặn và evidence cần | Thẩm quyền / receiver |
| --- | --- | --- | --- |
| 01 | MAP-D demo | Mapping nguồn thật cần dictionary, raw version, hiệu lực | Source→BA→PO, C/D |
| 02 | Logic demo và MODEL_GAP | Cancellation chưa có policy, cần quyết định dựa trên dữ kiện | PO, C/D |
| 03 | PENDING tại T | Không tự gán overdue hoặc SLA | Source/PO, C/D |
| 04 | Hai vai trò mô phỏng | Chưa gán người nhận cuối kỳ thực tế | BA/PO, D/F |
| 05 | Trace/export demo | Chưa xác nhận bàn giao thực địa, cần receipt nghiệp vụ | BA/PO, D/F |
| 06 | Display tier | Không suy priority hoặc deadline | CV đề xuất, PO quyết định, D |
| 07 | Báo cáo riêng | Hợp scope cần membership, cross proof và version | BA/PO, B/C/D |
| 08 | Raw và chiều độc lập | Không chọn đại diện hoặc residual tranh chấp | Chủ nguồn/PO, B/C/D |
| 09 | Exact fraction | Midpoint display chờ quy ước | PO, C/D |
| 10 | Kỳ C đối soát | Không tự suy doanh thu hoặc hồi tố | Nghiệp vụ/PO, B/C/D |
| 11 | Giữ occurrence và nhóm | Gộp Original cần H/L/X và integrity | I/P, BA, PO, B/C |
| 12 | Fee/J có chứng cứ | Không suy Δ hoặc residual thiếu proof | Source M/F/J và PO, B/C/D |
| 13 | DEC-005 demo | Chưa áp semantics, timezone, precision hoặc SLA nguồn thật chưa xác nhận | Source/PO, B/C/D |

<a id="carry"></a>

### Carry-forward có receiver

14 CF kế thừa từ F3 L2246–2259 (F01 nhận tại F-RT02, F02 tại F-W03, Reviewer và PO rà theo scope), cộng riêng CF-004F-03 do Human PO duyệt ở F.4. Receiver kiểm CF mới là F, Reviewer và người rà FU09–10. Dùng W và E tại §11, giữ byte và 6/8 selector. Hồi quy V-F09/20/21/23. Sửa cách diễn đạt F3 L1831 chỉ tại F.

| ID | Invariant | Evidence và receiver |
| --- | --- | --- |
| CF-004B-01 | Export, delivery, receipt, occurrence riêng | B1889, P64–69, C1/C4, E/F |
| CF-004B-02 | R-A trong S2 | B1890, raw artifact và projection, C1/E |
| CF-004B-03 | Evidence A/B/C/D | B1891, E209–215, E/F |
| CF-004B-04 | Functional dependency và membership grain | B1892, TX3/4, B/C/E |
| CF-004B-05 | Group↔field | B1893, F2§5, 150/86/410/78 |
| CF-004B-06 | Constraint theo lifecycle | B1894, draft và committed riêng |
| CF-004C-01 | Population, rational, overlap, version | C1324,2327, E4467, F-W04 |
| CF-004C-02 | P/A/V, alias, primary/additional | C1122,2327, E4468, S41–43 |
| CF-004C-03 | Sáu chiều và basis độc lập | C2133, E4469, S21 |
| CF-004D-01 | Raw hold và publication | D1638–1699, E4470, S57 |
| CF-004D-02 | Fee conflict, J0 và Timing | D2361–2406, E4471, S21 |
| CF-004D-03 | Zero, undefined, withheld, rounding | D3555, E4472, S13,44–45,50–51 |
| CF-004F-01 | Full BR-B-04 | Z05 L9–42, O§11.1, §§15–16 của F3 |
| CF-004F-02 | Dual-version SC-05 | Z05 L44–55, O§11.2, §16.3 của F3 |

<a id="handoff"></a>

### 63 nghĩa vụ chuyển tiếp và 23 cặp SRC–O

Theo E L4360–4461, SRC-27 là C và SRC-28 là D. L sau dấu / ở G,H là C, ở D3-H là D. Đảo qua nghĩa vụ O và giữ ID riêng, không gộp theo nhãn. Chuyển đúng receiver, chưa cấp quyền thực hiện.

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

<a id="gaps"></a>

### GAP và điều kiện mở lại

41 liên kết GAP–O. Đảo ID O về từng GAP. EC-G01–12 xử lý riêng theo selector.

| GAP | O | Disposition | Chặn | Bằng chứng hoặc gate | Receiver |
| --- | --- | --- | --- | --- | --- |
| GAP-E1-001 | 01,02,17 | Đã xác minh chín nguồn E §04. Tài liệu lịch sử ngoài danh mục giữ giới hạn kế thừa. | Đồng nhất byte ngoài manifest | Bản nguồn có provenance | PO/Reviewer |
| GAP-E1-002 | 06,07,10,11,16 | OQ-F-01–13 OPEN | Kết luận phụ thuộc OQ chưa quyết | Chứng cứ, policy theo từng OQ E §27 | Chủ nguồn/BA/PO · khi phát sinh |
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

<a id="custody"></a>

### Custody chưa kích hoạt

DS-01/SC-00/v1 FROZEN AT CHG-027. Raw projection lịch sử 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Phiên đã thấy oracle không đủ tư cách clean executor. Global Expected Coverage UNKNOWN DENOMINATOR.

OC01–18 chỉ là control thiết kế. OC12 → OC13 → OC14 theo thứ tự, từng bước cần quyền riêng. Không mở sealed actual. S43/S58/S59 còn đòi quyền riêng sau lock.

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

<a id="obligations"></a>

### Đảo nguồn và cấp kiểm chứng của E

P53–54 · SRC-01–28 đi theo thứ tự AG đến D của §04, SRC-29 là căn cứ E.1 lịch sử. Từ mỗi O lần về từng SRC rồi đối ngược, giữ riêng 114 cặp trên 29 mã, 18 obligation, 15 cấp kiểm. 23 cặp của handoff chỉ là một phép chiếu. Điều kiện exit theo E L481–495. Không suy evidence thực thi từ ID.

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

| VL | Evidence cần có và exit | Failure handling | Owner / phase |
| --- | --- | --- | --- |
| 01 | REQ trace đầy đủ | Ghi missing hoặc unsupported scope | BA/E/F, P4 |
| 02 | Rule/condition/outcome/basis | Dừng nhánh conflict, trình PO | E, BA/P6 |
| 03 | Byte, schema, FLD/FM tuple | Giữ raw, cô lập phần lỗi | C1/C2, P5–6 |
| 04 | Finding, trigger, impact, continuation | Giữ GAP hoặc FAIL theo hành vi | C1–5, P6 |
| 05 | Constraint observations, read-back | Chặn chốt cấu trúc sai | C4, P5–6 |
| 06 | Input, response, ownership trace | Gắn sai khác với component sở hữu | P5–6 |
| 07 | Request/response cùng identity | Reject, pending hoặc recovery đúng contract | Producer/consumer, P6 |
| 08 | Ledger, assessment, contribution, committed view | Không phát hành generation thiếu | C1–6, P6 |
| 09 | Locked actual và mismatch register | Dừng phần vi phạm custody | PO/custodian, quyền riêng |
| 10 | Assessment và outcome basis từng Unit | Phân biệt defect với thiếu evidence | C3, P6 |
| 11 | Member list, sums, permission | Hoãn measure phụ thuộc | C5, P6–7 |
| 12 | State transition, view/export evidence | Chặn thao tác ngoài quyền | C6, P6–7 |
| 13 | Metric, environment, raw observations | Chưa kết luận target khi chưa duyệt | P5–7/PO |
| 14 | Impact set và evidence mới | Đánh dấu evidence không còn áp dụng | E/F/P6 |
| 15 | Phiếu, bản được đánh giá, quyết định | PO yêu cầu rework hoặc giữ pending | Human PO |

[Về mục lục](#muc-luc)

<a id="fd1-24"></a>

## 24. Phase Acceptance Criteria Evidence Index

Nguyên văn CK L434–440 tại CHG-037, SHA-256 theo §04. Cột OBS theo REV2. Bảy hồ sơ sau tổng hợp F3d, cập nhật vị trí hiện tại. Human PO đã nhận F3 với giới hạn. Independent Review F.4, HUMAN UAT và quyết định chưa có. Các ô quyết định và locator governance thực tế để trống tại [F-D2 §16](phase_4_human_uat_and_handoff.md#fd2-16).

| AC | Tiêu chí theo CK | Trạng thái | OBS |
| --- | --- | --- | --- |
| **P4-AC-01** | 2/2 nguồn, 2/2 vai trò, 4/4 đầu ra có đường qua thành phần phụ trách. Mỗi lựa chọn được dùng có căn cứ, phạm vi và quyết định PO, gồm DEC-008/009. Kiểm sơ đồ A và hồ sơ hai quyết định | `PENDING` | OBS-01 |
| **P4-AC-02** | 14/14 nhóm logic, 86/86 field, 86/86 mapping, 410/410 cạnh input–mapping và 66/66 field đầu ra có đường truy, grain và cách bảo toàn. Kiểm B/F cả hai chiều | `PENDING` | OBS-02/03/05 |
| **P4-AC-03** | 26/26 BR có bước xử lý hoặc nhánh giữ mở. Đủ 16 MAP-D, 5 status, 5 outcome, 21 reason, 6 DT/7 bước. Truy outcome/basis về sáu chiều đánh giá | `PENDING` | — |
| **P4-AC-04** | Hai vai trò walkthrough đủ bốn đầu ra. 13/13 nhóm KPI truy được population, contribution, coverage, version và điều kiện công bố. Bằng chứng ở wireframe và phiếu UAT | `PENDING` | OBS-04/05 |
| **P4-AC-05** | 11/11 DQ, 16/16 subcheck có tình huống đạt/lỗi. Có cách kiểm VND, ID, thời gian, raw, retry, audit và rerun. Mỗi phép kiểm xác định phase, dữ liệu, expected có căn cứ và bằng chứng cần thu; phần thiếu được ghi GAP | `PENDING` | — |
| **P4-AC-06** | 20/20 REQ, 18/18 BDR, 79/79 quan hệ đúng loại, 206/206 UAT ID có đường truy và mức bằng chứng. E/F kiểm phân bố 52/154 và phạm vi oracle cho 59 snapshot. 4/4 finding và 13/13 OQ có owner hoặc thẩm quyền phân công, điểm chặn và trạng thái | `PENDING` | OBS-01/02/05 |
| **P4-AC-07** | Reviewer tái kiểm được đúng phiên bản. PO ghi kết quả từng AC sau walkthrough hai vai trò. Có quyết định nghiệm thu/đóng F và quyết định đóng phase riêng, cùng phạm vi bàn giao. **Sau khi F đóng, phần quyết định phase closure vẫn `PENDING`.** Trạng thái cuối chỉ ghi theo quyết định PO khi đủ bằng chứng | `PENDING` | — |

<a id="p4-ac-01"></a>

### P4-AC-01 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK434, Z04 L2683, A.3 v1.0, DL, MVP, CHG-032/033 |
| Locator/trace | A §§5–13, F2 §§4.1–4.2, tám journey tại F3 §17 |
| Phương pháp | Đối owner, source, interface, decision và role-output |
| Đã kiểm | Hai nguồn, hai vai trò, bốn output, tám đường thiết kế |
| Chưa kiểm | HUMAN UAT F và kết quả closure |
| Discrepancy/limitation | OBS-01, J–step semantics |
| Reviewer evidence | Kế thừa A closure, F.1/F.2 được PO chấp nhận trong phạm vi tương ứng |
| HUMAN UAT cần thu | FU01–12 theo hai vai trò, giải thích ownership và scope |
| Authority giải quyết | Human PO sau Review và walkthrough |
| Điểm tra và gate | F-D1 §§03–07, CK434 và governance closure được duyệt |

<a id="p4-ac-02"></a>

### P4-AC-02 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK435, Z04 L2684, SS, DD, FM, B.4 v1.0 |
| Locator/trace | B §§8–23, F2 §5, FM125–230, R144–229 |
| Phương pháp | Field, mapping, ordinal, reverse lineage và typed endpoint |
| Đã kiểm | Kế thừa 14/86/86/66, tái kiểm 410 cạnh và AP01/AP08 |
| Chưa kiểm | Runtime persistence, FK và actual dependency |
| Discrepancy/limitation | OBS-02/03/05, GAP-010/011/013 |
| Reviewer evidence | B closure và F.2 sau REV2, gồm cạnh OBS-03 |
| HUMAN UAT cần thu | FU02,05–06,08,10–12 về raw, claim, membership và source |
| Authority giải quyết | Reviewer xác minh relation type, PO quyết định rework nếu cần |
| Điểm tra và gate | F-D1 §§09–10, CK435 |

<a id="p4-ac-03"></a>

### P4-AC-03 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK436, Z04 L2685, BR, DT, C.4 v1.0 |
| Locator/trace | C §§9–18, DT76–96, F2 §6, F-W01–03 và F-W05 |
| Phương pháp | Rule→processing→assessment→DT→basis→reason |
| Đã kiểm | Kế thừa population F.2, tái kiểm 59 REQ–BR, 21 reason và các branch bắt buộc |
| Chưa kiểm | Runtime processing và policy thực địa chưa duyệt |
| Discrepancy/limitation | OQ01–03/08/11–13, S18 và conditional expected |
| Reviewer evidence | C closure, F.2 Final Review với limitations |
| HUMAN UAT cần thu | FU01–06,09–10,12 về nghĩa kết luận và branch giữ mở |
| Authority giải quyết | Source owner/BA cung cấp proof, PO quyết định policy |
| Điểm tra và gate | F-D1 §§11–14, CK436 |

<a id="p4-ac-04"></a>

### P4-AC-04 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK437, Z04 L2686, KP, D.4 v1.0, E.4 v1.0 |
| Locator/trace | D §§07–24, Matrix A/B, E §§19–20, §§16–17 của F3 |
| Phương pháp | Walkthrough design, member→contribution→coverage→publication, reverse |
| Đã kiểm | 6 nhóm, 8 role-output, 13 KPI, 299 guard, historical SC-05 |
| Chưa kiểm | HUMAN UAT của F và phiếu kết quả thực tế |
| Discrepancy/limitation | OBS-04/05, OQ07/09, EC-G01/05/06 |
| Reviewer evidence | D/E closure và F.2 sau REV2 |
| HUMAN UAT cần thu | FU01–12, đặc biệt FU07–08 và các nhánh history/permission |
| Authority giải quyết | NV/CV hoặc người được PO chỉ định rà, PO nghiệm thu |
| Điểm tra và gate | F-D1 §§15–16, F-D2 §§07–12, CK437 |

<a id="p4-ac-05"></a>

### P4-AC-05 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK438, Z04 L2687, DQ, B.4, C.4, E.4 |
| Locator/trace | E §§12–26, DQ cases V01–47, C WT17–22, §§19–21 của F3 |
| Phương pháp | Positive/negative, boundary, exact comparator, lineage, TX và recovery |
| Đã kiểm | 11/16, 47 historical locator, 18 custody controls, 28 NFR và 22 workload links |
| Chưa kiểm | Driver, actual execution, restore, concurrency và software behavior |
| Discrepancy/limitation | DQ-02.1 DIRECT FIXTURE GAP, REV-003E-07–10, GAP004/007–010/014 |
| Reviewer evidence | E closure và F.2 accepted scope, giữ giới hạn Phase 3 |
| HUMAN UAT cần thu | FU01–06,09–12 về DQ và khả năng nhận diện điều kiện chặn |
| Authority giải quyết | PO cấp riêng fixture, implementation, runtime và independent gate |
| Điểm tra và gate | F-D1 §§11–17, CK438 |

<a id="p4-ac-06"></a>

### P4-AC-06 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK439, Z04 L2688, BD, VA, BU, R, W, HU, E.4 |
| Locator/trace | E §§08–11,27, REV1 R01–06, §§4–14,18–22 của F3 |
| Phương pháp | Multiset hai chiều, parent→REQ→BR→BDR, snapshot và assertion |
| Đã kiểm | 20 REQ, 18 BDR, 79 typed, 206 parent, 52/154, 59 snapshot, 888 link, 4 finding, 13 OQ |
| Chưa kiểm | 154 direct fixture còn thiếu, global expected denominator, independent business execution |
| Discrepancy/limitation | OBS-01/02/05, EC-G01–12, historical limitations |
| Reviewer evidence | E closure và F.2 đã sửa đúng P80 |
| HUMAN UAT cần thu | FU05–12, đặc biệt FU11–12 về evidence và custody |
| Authority giải quyết | PO giữ quyền phân công, quyết định từng GAP và từng gate |
| Điểm tra và gate | F-D1 §§08,18–23, F-D2 §§13–14, CK439 |

<a id="p4-ac-07"></a>

### P4-AC-07 · PENDING

| Trường | Evidence và phần chờ |
| --- | --- |
| Authority | CK440, Z04 L2689, §§24.5,29, Z02 REV-P4-06, CL |
| Locator/trace | Integrity F3 §§2–3,27, REV1 R11 L766–816 |
| Phương pháp | Version, hash, change history, reviewer evidence và gate separation |
| Đã kiểm | Đúng CHG-037, A–E, F.1/F.2 và hai entry reading copy |
| Chưa kiểm | Independent Deliverable Review, HUMAN UAT, task acceptance và Phase Final Review. F.4 đối theo báo cáo khóa riêng. |
| Discrepancy/limitation | GAP001/012, custody và authorization boundary |
| Reviewer evidence | Review A–E và F.1–F.3 theo phạm vi PO đã chấp nhận. P4-AC-07 vẫn PENDING sau Task Closure. |
| HUMAN UAT cần thu | Kết quả thực tế FU01–12 và quyết định từng AC của PO |
| Authority giải quyết | Human PO, quyết định Task Closure và Phase Closure riêng biệt |
| Điểm tra và gate | F-D1 §§24–26, F-D2 §§15–20, CK440 và governance record tương lai |

[Về mục lục](#muc-luc)

<a id="fd1-25"></a>

## 25. Task AC and Verification Evidence Index

Theo Z04 §§23–26. Từng F-AC dẫn tới phương pháp V-F, giới hạn và phiếu chuẩn bị. V-F là phép đối của Codex trên bản khóa, REV thuộc Reviewer. Không thay quyết định PO. F-AC-17 chỉ tới mức chuẩn bị, F-AC-18 chỉ nêu điều kiện đóng. Xem [F-D2 §15](phase_4_human_uat_and_handoff.md#fd2-15).

| Task AC | Chủ đề | Điều kiện | Tra tại | Giới hạn hoặc lỗi | V-F | FU | Reviewer | OBS |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| <a id="f-ac-01"></a>F-AC-01 | Baseline và authority | Đúng CHG-037, 5/5 digest A–E, DEC-001–010 và nguồn có hiệu lực | [F-D1 §03](#fd1-03), [F-D1 §04](#fd1-04) | Sai version hoặc dùng nguồn lịch sử thay quyết định PO | V-F01, V-F02, V-F04 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU11](phase_4_human_uat_and_handoff.md#fu11) | REV-004F-01, REV-004F-02 | — |
| <a id="f-ac-02"></a>F-AC-02 | Architecture và interfaces | Đủ 6 components, 16 contracts, 2 nguồn, 2 vai trò và 4 đầu ra | [F-D1 §06](#fd1-06), [F-D1 §07](#fd1-07) | Thiếu owner, sai boundary hoặc response | V-F05 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU07](phase_4_human_uat_and_handoff.md#fu07), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-04 | OBS-01 |
| <a id="f-ac-03"></a>F-AC-03 | REQ–BR–BDR | 20 REQ, 59 REQ–BR, 26 BR, 18 BDR, 79 typed relations được đối hai chiều | [F-D1 §08](#fd1-08) | Thiếu/thừa, sai T/G hoặc mất nhánh | V-F06 | [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU04](phase_4_human_uat_and_handoff.md#fu04), [FU11](phase_4_human_uat_and_handoff.md#fu11) | REV-004F-05 | OBS-02/03 |
| <a id="f-ac-04"></a>F-AC-04 | Logical và field traceability | Đủ 14 nhóm, 86 FLD, 86 FM, 410 cạnh, 66 field đầu ra | [F-D1 §09](#fd1-09) | Sai grain, ordinal hoặc orphan | V-F07 | [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-06 | OBS-02/03/05 |
| <a id="f-ac-05"></a>F-AC-05 | Model integrity | Rà model 45 bảng, 355 cột, 110 FK, 41 CHECK, 14 index, 16 AP và vòng đời | [F-D1 §10](#fd1-10) | Constraint hoặc cardinality mâu thuẫn | V-F04, V-F08 | [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06) | REV-004F-07 | — |
| <a id="f-ac-06"></a>F-AC-06 | Source, DQ và evidence | Đủ 11 DQ, 16 subcheck, 32 nhánh, receipt/projection và claim trace | [F-D1 §11](#fd1-11) | Mất raw, sai authority hoặc lấp GAP | V-F09, V-F10 | [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU04](phase_4_human_uat_and_handoff.md#fu04), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU09](phase_4_human_uat_and_handoff.md#fu09), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-08, REV-004F-09, REV-004F-10 | — |
| <a id="f-ac-07"></a>F-AC-07 | Identity và Matching | Bảo toàn occurrence, Candidate, Unit, duplicate và R05/R06 | [F-D1 §12](#fd1-12) | Gộp thiếu proof, loại dòng hoặc nhầm draft | V-F08, V-F11 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06) | REV-004F-07, REV-004F-11 | — |
| <a id="f-ac-08"></a>F-AC-08 | Financial và Timing | Đủ sáu chiều, exact VND, Signed Δ/r/Δt, basis và biên DEC-005 | [F-D1 §13](#fd1-13) | Sai tiền, dấu, event, precision hoặc điều kiện | V-F10, V-F12 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU03](phase_4_human_uat_and_handoff.md#fu03), [FU04](phase_4_human_uat_and_handoff.md#fu04) | REV-004F-10, REV-004F-12 | — |
| <a id="f-ac-09"></a>F-AC-09 | Outcome và Reason | 16 MAP-D, 5 status, 5 outcome, 21 Reason, 6 DT/7 bước, site và basis | [F-D1 §14](#fd1-14) | Sai precedence hoặc mất căn cứ độc lập | V-F13 | [FU03](phase_4_human_uat_and_handoff.md#fu03), [FU04](phase_4_human_uat_and_handoff.md#fu04), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-13 | OBS-03 |
| <a id="f-ac-10"></a>F-AC-10 | KPI và publication | 13/13 nhóm, từng measure có member, contribution, coverage và permission | [F-D1 §15](#fd1-15), [F-D2 §12](phase_4_human_uat_and_handoff.md#fd2-12) | Aggregate đúng nhưng membership sai, publication vượt quyền | V-F14, V-F15 | [FU07](phase_4_human_uat_and_handoff.md#fu07), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-14, REV-004F-15 | OBS-05 |
| <a id="f-ac-11"></a>F-AC-11 | UI, export và journeys | Đủ 8 hành trình, 4 output, 299 guard, 178 applicable và EX-B | [F-D1 §16](#fd1-16), [F-D2 §07](phase_4_human_uat_and_handoff.md#fd2-07) | Sai context, permission hoặc navigation | V-F15, V-F16 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU03](phase_4_human_uat_and_handoff.md#fu03), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU07](phase_4_human_uat_and_handoff.md#fu07), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU09](phase_4_human_uat_and_handoff.md#fu09), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-16 | OBS-04/05 |
| <a id="f-ac-12"></a>F-AC-12 | Transaction, recovery và NFR | TX1–4, ID-1–7, 28 NFR, 9 domain, 22 workload links có đường kiểm và giới hạn | [F-D1 §17](#fd1-17) | Sai atomicity, retry hoặc tuyên bố runtime chưa có | V-F17, V-F18 | [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU10](phase_4_human_uat_and_handoff.md#fu10) | REV-004F-17, REV-004F-18 | — |
| <a id="f-ac-13"></a>F-AC-13 | Historical UAT | 206/206 ID, 52 DIRECT, 154 NO_DIRECT, đối đầy đủ quan hệ và locator | [F-D1 §18](#fd1-18) | Mất parent/subcase hoặc gán fixture thiếu căn cứ | V-F19 | [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-19 | — |
| <a id="f-ac-14"></a>F-AC-14 | Expected scope | 59/59 khóa, assertion và disposition đúng authority, reverse reconciliation đầy đủ trong từng population xác định | [F-D1 §19](#fd1-19), [F-D1 §20](#fd1-20) | Nhân W, tạo expected mới hoặc sai denominator | V-F20 | [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-20 | — |
| <a id="f-ac-15"></a>F-AC-15 | Integrated validation | 4/4 tuyến đại diện, 6/6 nhóm walkthrough và mọi bất nhất được giải trình | [F-D1 §21](#fd1-21), [F-D1 §22](#fd1-22), [F-D1 §23](#fd1-23) | Mất đường ngược hoặc kết luận không có source | V-F21 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU03](phase_4_human_uat_and_handoff.md#fu03), [FU04](phase_4_human_uat_and_handoff.md#fu04), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU07](phase_4_human_uat_and_handoff.md#fu07), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU09](phase_4_human_uat_and_handoff.md#fu09), [FU10](phase_4_human_uat_and_handoff.md#fu10), [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-21 | OBS-01/02/03/04/05 |
| <a id="f-ac-16"></a>F-AC-16 | Historical preservation và custody | 4 findings, 13 OQ, CF/G/H, EC-G01–12, OC12–14 đúng phạm vi | [F-D1 §23](#fd1-23), [F-D2 §13](phase_4_human_uat_and_handoff.md#fd2-13), [F-D2 §14](phase_4_human_uat_and_handoff.md#fd2-14) | Tự đóng finding hoặc nâng cấp bằng chứng | V-F22 | [FU09](phase_4_human_uat_and_handoff.md#fu09), [FU10](phase_4_human_uat_and_handoff.md#fu10), [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-22 | — |
| <a id="f-ac-17"></a>F-AC-17 | HUMAN UAT thiết kế | Đủ 12 phiếu đề xuất sau khi PO duyệt, bao phủ 2×4 và 6 nhóm, có quan sát và quyết định PO trước nghiệm thu F | [F-D2 §06](phase_4_human_uat_and_handoff.md#fd2-06), [F-D2 §10](phase_4_human_uat_and_handoff.md#fd2-10), [F-D2 §15](phase_4_human_uat_and_handoff.md#fd2-15) | Thiếu hành trình, không thể tái hiện hoặc thiếu quyết định PO | V-F23 | [FU01](phase_4_human_uat_and_handoff.md#fu01), [FU02](phase_4_human_uat_and_handoff.md#fu02), [FU03](phase_4_human_uat_and_handoff.md#fu03), [FU04](phase_4_human_uat_and_handoff.md#fu04), [FU05](phase_4_human_uat_and_handoff.md#fu05), [FU06](phase_4_human_uat_and_handoff.md#fu06), [FU07](phase_4_human_uat_and_handoff.md#fu07), [FU08](phase_4_human_uat_and_handoff.md#fu08), [FU09](phase_4_human_uat_and_handoff.md#fu09), [FU10](phase_4_human_uat_and_handoff.md#fu10), [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-23 | OBS-04 |
| <a id="f-ac-18"></a>F-AC-18 | Handoff, integrity và closure | Đủ hai deliverable, 7 P4-AC có evidence index, điều kiện bàn giao, version/digest và Git integrity | [F-D1 §24](#fd1-24), [F-D1 §25](#fd1-25), [F-D1 §26](#fd1-26), [F-D2 §16](phase_4_human_uat_and_handoff.md#fd2-16), [F-D2 §18](phase_4_human_uat_and_handoff.md#fd2-18), [F-D2 §19](phase_4_human_uat_and_handoff.md#fd2-19), [F-D2 §20](phase_4_human_uat_and_handoff.md#fd2-20) | Sai baseline, vòng phụ thuộc hoặc cấp quyền vượt phạm vi | V-F01, V-F03, V-F24 | [FU11](phase_4_human_uat_and_handoff.md#fu11), [FU12](phase_4_human_uat_and_handoff.md#fu12) | REV-004F-02, REV-004F-03, REV-004F-24 | OBS-01 |

| Phép đối | Đối tượng | Phương pháp | F-AC |
| --- | --- | --- | --- |
| V-F01 | Authorization | Đối quyền, baseline, scope và file inventory | 01,18 |
| V-F02 | Source integrity | Tính digest nguồn, đối version và authority | 01 |
| V-F03 | Document integrity | Kiểm mục lục, cấu trúc, bảng, anchor và link | 18 |
| V-F04 | Decisions | Đối DEC, R-A/M2/T1, C, DD1 và ED | 01,05 |
| V-F05 | Architecture | Đối 6 component và 16 J hai chiều | 02 |
| V-F06 | Requirements | Khai triển REQ–BR–BDR và T/G độc lập | 03 |
| V-F07 | Field mapping | Đối group, FLD, FM, 410 dependency edges | 04 |
| V-F08 | Model | Constraint, representation và cardinality lifecycle | 05,07 |
| V-F09 | Raw và DQ | Receipt, projection, AP01, DQ branches và ledger | 06 |
| V-F10 | Evidence | Claim, issuer, item, usage, AP08 và selector | 06,08 |
| V-F11 | Matching | Duplicate, Candidate, Unit và scope membership | 07 |
| V-F12 | Financial Integrity | Exact money, Fee/J/J0, residual và Timing boundary | 08 |
| V-F13 | Classification | MAP-D, DT, outcome, basis, Reason/site | 09 |
| V-F14 | KPI | Membership, contribution, denominator và 13 nhóm | 10 |
| V-F15 | Publication | L1–3, overlap, EU08 revised và rounding | 10,11 |
| V-F16 | UI | Journey, field, wireframe, guard, EX-B và history | 11 |
| V-F17 | Transaction | TX1–4, retry, recovery, predecessor và visibility | 12 |
| V-F18 | NFR | 28 NFR, 9 domain, 22 relations và target authority | 12 |
| V-F19 | Historical UAT | Tái lập 206, 52/154, 462/112/119 và 888 | 13 |
| V-F20 | Assertion scope | Tái lập 59 snapshot, namespace, OUT digest và reverse | 14 |
| V-F21 | Integrated validation | 4 representative traces và 6 walkthrough groups | 15 |
| V-F22 | Preservation | Finding, OQ, G/H, CF, EC-G và custody | 16 |
| V-F23 | HUMAN UAT readiness | 12 phiếu, 2×4, điều kiện PASS/FAIL, PO fields trống | 17 |
| V-F24 | Handoff và final integrity | P4-AC nguyên văn, gates, digest, Git, giới hạn | 18 |

| Reviewer | Phạm vi | Điểm cần phát hiện | F-AC |
| --- | --- | --- | --- |
| REV-004F-01 | Authority, PO decisions và baseline | Sai phạm vi hoặc version | 01 |
| REV-004F-02 | Digest và source precedence | Thay nguồn chính bằng tài liệu dẫn xuất | 01,18 |
| REV-004F-03 | Hai deliverable và tính tái kiểm | Thiếu bảng, khóa hoặc đường liên kết | 18 |
| REV-004F-04 | Architecture và J01–16 | Owner hoặc contract không khớp | 02 |
| REV-004F-05 | Typed requirements trace | Sai REQ, BR, BDR hoặc T/G | 03 |
| REV-004F-06 | FLD/FM và dependency | Khớp tổng nhưng sai ordinal, target hoặc input | 04 |
| REV-004F-07 | Model và lifecycle | Sai R05/R06, TX3 hoặc representation | 05,07 |
| REV-004F-08 | Raw identity và projection | Nhầm receipt, projection hoặc version | 06 |
| REV-004F-09 | DQ controls | Thiếu nhánh lỗi hoặc mất raw | 06 |
| REV-004F-10 | Evidence và provenance | Sai g/l, issuer, selector hoặc claim | 06,08 |
| REV-004F-11 | Candidate và Unit | Gộp thiếu proof hoặc mất membership | 07 |
| REV-004F-12 | Money và Timing | Lỗi exact, basis, J0 hoặc biên 172800 | 08 |
| REV-004F-13 | Outcome và Reason | Sai precedence, basis, P/A/V | 09 |
| REV-004F-14 | KPI population | Tổng đúng nhưng member/contribution sai | 10 |
| REV-004F-15 | Publication rights | Công bố partial thành toàn kỳ hoặc tự chọn rounding | 10 |
| REV-004F-16 | Role journeys và UI guard | Sai JR05, Preview, context hoặc EX-B | 11 |
| REV-004F-17 | Recovery và snapshot | Mất bản cũ, retry không an toàn, sai visibility | 12 |
| REV-004F-18 | NFR và verification design | Tự duyệt SLA hoặc suy runtime PASS | 12 |
| REV-004F-19 | Historical UAT independent extraction | Sai 206, 52/154, parent, fixture hoặc linkage | 13 |
| REV-004F-20 | Snapshot và assertion scope | Sai 59, nhân W, thiếu selector, dùng sai denominator | 14 |
| REV-004F-21 | Four traces và walkthrough | Thiếu đường ngược, phản ví dụ hoặc nhóm bắt buộc | 15 |
| REV-004F-22 | Exceptions, OQ và custody | Tự đóng finding hoặc sai điều kiện OC12–14 | 16 |
| REV-004F-23 | HUMAN UAT package | Thiếu bao phủ, câu hỏi không kiểm được hoặc điền sẵn kết quả | 17 |
| REV-004F-24 | Phase AC, handoff và gates | Sửa AC gốc, circular closure hoặc cấp quyền vượt scope | 18 |

[Về mục lục](#muc-luc)

<a id="fd1-26"></a>

## 26. Limitations and Handoff to F-D2

SC-01a/v1 và WT02/S02/DW13/V-D19 PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. S18 khác currency. S20/S22/S29–32 có expected có điều kiện. S42–43 thiếu enumeration 24 tọa độ V của x. S43/S58/S59 chỉ được xét stimulus sau actual lock và quyền riêng. S46–49 giữ historical subreport limitation. S51 midpoint OPEN. S52–56 giữ ranh giới raw, S56/S59 có vùng opaque. S57 giữ I2 ở raw hold và hoãn chỉ tiêu toàn kỳ phụ thuộc phân bổ.

DS-01/SC-00/v1 FROZEN AT CHG-027. Raw projection lịch sử 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Phiên đã thấy oracle không đủ tư cách clean executor. Global Expected Coverage UNKNOWN DENOMINATOR.

Chặn đóng khi trình observed hoặc partial như số toàn kỳ đã xác nhận, hoặc biến display tier thành priority, deadline hay SLA chưa được PO duyệt (D L7779–7782).

Đọc [F-D2 §06](phase_4_human_uat_and_handoff.md#fd2-06) trước khi dùng [F-D2 §10](phase_4_human_uat_and_handoff.md#fd2-10). Xem [F-D2 §18](phase_4_human_uat_and_handoff.md#fd2-18) cho receiver Phase 5–8 và [F-D2 §19](phase_4_human_uat_and_handoff.md#fd2-19) cho quyền. Task Closure và Phase Closure độc lập, P4-AC-07 tiếp tục PENDING sau khi F được đóng. Chưa có quyền ghi governance, chạy sản phẩm, nghiệm thu hoặc kích hoạt Phase 5.

[Về mục lục](#muc-luc)
