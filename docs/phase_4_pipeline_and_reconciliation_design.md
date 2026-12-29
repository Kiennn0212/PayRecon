# PayRecon · TASK-004C · Data Pipeline & Reconciliation Engine Design

<a id="s01"></a>

## 1. Document Control

**PayRecon · Phase 4 · TASK-004C · C.4 v1.0 · DRAFT**

Chủ thể quyết định là Human PO/BA. Codex thực hiện và kiểm tĩnh. Tài liệu chờ ChatGPT Independent Final Deliverable Review và quyết định riêng của PO. Không có kết quả HUMAN UAT hay nghiệm thu C trong bản này.

**Điểm neo quản trị.** CH L42 CHG-034, PH L10–11, CK L509–513 và DE L14–23. Phase 4 IN_PROGRESS, TASK-004A/B DONE, TASK-004C–F NOT_STARTED, P4-AC-01–07 PENDING. Phiên bản làm việc kế thừa HEAD 868a0443b3ae15a3775588964853f075aa949a5a trên main của Kiennn0212/PayRecon. Trước C.4 có 27 tracked gồm bốn file governance thay đổi (+146/−5), A và B untracked, hai DOCX ignored chỉ kiểm tên, index không có thay đổi staged. SHA-256 của binary tracked diff là `69cfeb5915fdbc7e771f92034168c2d21a67827780f2a99439a30accd381fc2a`. C là file mới duy nhất của bước này.

### 1.1. Chỉ mục đọc

| Mục | Nội dung | C-AC liên quan |
| --- | --- | --- |
| 1 | [Document Control](#s01) | 12,14 |
| 2 | [Purpose and Scope](#s02) | 01,10 |
| 3 | [Processing Context and Terminology](#s03) | 01,10 |
| 4 | [End-to-End Processing Overview](#s04) | 01 |
| 5 | [Component and Interface Contracts](#s05) | 01,10 |
| 6 | [Source Ingestion and Receipt](#s06) | 02,08 |
| 7 | [Raw Preservation and Parsing](#s07) | 02,03 |
| 8 | [Evidence and Claim Processing](#s08) | 02,05 |
| 9 | [DQ and Normalization](#s09) | 03 |
| 10 | [Original Identity and Duplicate](#s10) | 04 |
| 11 | [Candidate, Matching and Unit](#s11) | 04 |
| 12 | [Six-Dimension Assessment](#s12) | 05 |
| 13 | [Exact Amount Assessment](#s13) | 05 |
| 14 | [Fee and Adjustment Assessment](#s14) | 05 |
| 15 | [Timing Assessment](#s15) | 05 |
| 16 | [Source Status Assessment](#s16) | 05,06 |
| 17 | [Decision Table and Outcome](#s17) | 06 |
| 18 | [Exception and Review Processing](#s18) | 06,07 |
| 19 | [KPI and Contribution](#s19) | 07 |
| 20 | [Coverage, Publication and Outputs](#s20) | 01,07 |
| 21 | [Request, Manifest and Snapshot](#s21) | 08,09 |
| 22 | [Transaction and Commit Consistency](#s22) | 08,10 |
| 23 | [Retry, Rerun and Recovery](#s23) | 09 |
| 24 | [Lineage and Audit](#s24) | 10,11 |
| 25 | [Source-to-Engine Traceability](#s25) | 11 |
| 26 | [Carry-forward Findings and OQ](#s26) | 12,14 |
| 27 | [Design Walkthrough Verification](#s27) | 12 |
| 28 | [AI Verification and Task AC](#s28) | 01–12,14 |
| 29 | [HUMAN UAT Preparation](#s29) | 13 |
| 30 | [Handoff and Limitations](#s30) | 14 |

### 1.2. Biên bản nguồn và phiên bản

Các mã dưới đây xác định byte của bản làm việc dùng khi thiết kế. L là dòng 1-based trong bản có digest tương ứng. Số mục không có tiền tố trỏ trong C. Số bảng hai chữ số dùng ID của B. Dấu gạch nối khoảng số trong các register được khai triển cùng tiền tố. Đọc thuật ngữ theo miền của từng bảng.

| Mã | Nguồn làm việc | SHA-256 |
| --- | --- | --- |
| AG | [AGENTS.md](../AGENTS.md) | `ad2bb11a3e415e0fee394636f5dd319cfbaa2eaf64f442d594253f17c42cc6ca` |
| ROOT | [README.md](../README.md) | `a46c114c8fad786a3d07a9092f7845614f21fd0944f0d4c36926831f5d4d0c14` |
| DOC | [docs/README.md](README.md) | `e04dfa23f0114771b2baa229f19e9567304da857c696b912133fa09ccfc6c958` |
| PH | [project-management/phase_status.md](../project-management/phase_status.md) | `e92e4f03859379518f53fc40792b698b841090e51aa26145ac801c8cf62d38d8` |
| CK | [project-management/phase_checklist.md](../project-management/phase_checklist.md) | `5d07e7751161790e7c602b82e7c0d4575983feefe9fb8aa88f2ae63aa6af7b21` |
| DE | [project-management/decision_log.md](../project-management/decision_log.md) | `09f0259045ae24f6f0576e55e2a6314ca4622430680bc92373fc6273aa2f3610` |
| CH | [project-management/change_log.md](../project-management/change_log.md) | `a2ddf11c2854e5551467a530a5fef5d3adecf35b252d2ddcedc0b98b96e5eba9` |
| BA | [docs/phase_1_business_analysis.md](phase_1_business_analysis.md) | `9f1fa1cfd4cbfd4560e10bb13c035e315d947ee2d73c041022e84e421d4e628b` |
| MVP | [docs/phase_1_mvp_scope.md](phase_1_mvp_scope.md) | `9cce4fe61a222beab5b165fb21ed800b517fb8d1f3e6eee2084787f97555fa4c` |
| BR | [docs/phase_2_business_rules.md](phase_2_business_rules.md) | `42baf6a00263655b1db6a33cb6bb5afad5f32c0ed445519abab4ef813106df3a` |
| DT | [docs/phase_2_decision_table.md](phase_2_decision_table.md) | `a4c578517183f559fcd080d79a8b390e543bf88945ba492fbb89811b3e8301ea` |
| KPI | [docs/phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) | `0726fa1a9ee4f6ae025e83081a94ba833233654f119651d34beb842eb318c3fb` |
| HAND | [docs/phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) | `372d58f425716c3b83dcc08953f282036828829b0d891bf9af4bb3cc1e9d50a9` |
| UAT | [docs/phase_2_business_uat.md](phase_2_business_uat.md) | `f9e2e998b3808c255d5e0278ead0e78f12f5271a08317e08aca9c9ae53a1425f` |
| VAL2 | [docs/phase_2_validation_report.md](phase_2_validation_report.md) | `7875f2fd2de0fb3ae9962aaa2f6fecee1da1acc0c8cb9b8fc2aca6f3a09938d4` |
| HIST2 | [docs/phase_2_task_002d_review_package.md](phase_2_task_002d_review_package.md) | `6984056f0eaa24e43b3d79899e6a72c0cfc21f5030cc82dafa0fd8f9ccb49c63` |
| SS | [docs/phase_3_source_specification.md](phase_3_source_specification.md) | `5f2065274a47d2ff58fb347da678e9aace4b38b267033fd75307382d745fc94f` |
| DD | [docs/phase_3_data_dictionary.md](phase_3_data_dictionary.md) | `3f35ac184423c10a22b839c48c5b98ecbccbd256a0b69a8d729299222a3e48ca` |
| FM | [docs/phase_3_field_mapping.md](phase_3_field_mapping.md) | `81b6d6c9694f1769c5f7268b9456ed38d043d2f70262388177d9ff6f0d01d82a` |
| DQ | [docs/phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) | `a21da25816680959534b604297b2e2b80da9b7deb106725ecb0a1b4d0954cc52` |
| PACK | [docs/phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) | `0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270` |
| RTM | [docs/phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) | `39ca95d21c812fa9e9b81e30ce02ea8c9881659566bcc2b0fb6f147d27deadf8` |
| VR | [docs/phase_3_validation_report.md](phase_3_validation_report.md) | `fd68f14ba14b9878d80a95028e587597f101f762fed7310fc607a29bdffca713` |
| HU | [docs/phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) | `c6a370c78e601e6c2aed75c2f239a401863b0df20980232bf312e8567e10d2a8` |
| A | [docs/phase_4_solution_architecture.md](phase_4_solution_architecture.md) | `471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565` |
| B | [docs/phase_4_data_model_design.md](phase_4_data_model_design.md) | `984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38` |
| I | [data/sample/phase_3/internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | `833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92` |
| P | [data/sample/phase_3/provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | `283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e` |

| Mã | Hồ sơ do PO cấp ngoài repo | SHA-256 |
| --- | --- | --- |
| PL | TASK-004C-Final-PLAN.md | `80f8e6d9723e4d99165610f5d3355f225857a73a86e613b970b704c751d00ca0` |
| C1O | TASK-004C-C1-original.md | `2dac879992ff0e3facb6a4abf080173d8ba7cd2daa906943538af0dc3586571b` |
| C1R | TASK-004C-C1-R01-R06.md | `7092f01bd87ce89ebb826d3ac71522394e888f9b60ce889cdc6ef854d5274818` |
| C2O | TASK-004C-C2-original.md | `e7cc6b1a110da2fdf3a30df11d5fb3eacc8e362a14ab1874eb70c24be08009bb` |
| C2R | TASK-004C-C2-R01-R09.md | `c162a4ba0fac31b7ce7ddc5be63c38492007ebc85c3b4c0a17c4611328a36cd4` |
| C3R | TASK-004C-C3-recheck.md | `8986967a2cfb3021390bd4dcb74cbdf0ad693b4f31a4c384696a048d73027d3f` |
| C3T | TASK-004C-C3-targeted-evidence.md | `058feed60eba5d2cf9487fb2cc90be6294aa80419df0ae5b78320afe44db9c63` |

### 1.3. Thứ tự áp dụng và cổng quyết định

PO xác lập quyền C.4. PLAN-P4 được kế thừa qua CHG-031, CK và PL L275–277. Không có digest Git riêng đã xác minh cho PLAN-P4 hội thoại. PL §§6,20–29 xác lập phạm vi. Quy tắc đến từ DE và Phase 1–2. Phase 3 quy định hợp đồng dữ liệu và giới hạn bằng chứng. A.3 v1.0 và B.4 v1.0 đã nghiệm thu xác định ranh giới kiến trúc, giao diện và lưu trữ. Chỉ thay phần được chỉ ra trong hai bảng sau. Giữ điều khoản gốc ngoài các phần đó.

| C1R | Phạm vi trong C1O | Áp vào C |
| --- | --- | --- |
| R01 | §1.1 — DQ population summary | §9 |
| R02 | §16.1 và §16.3 — Population terminology | §9 |
| R03 | §16.2 — DQ-04.1 | §9 |
| R04 | §16.2 — DQ-11.2 | §9 |
| R05 | §19.4 — Fee/Adjustment classification | §14 |
| R06 | §21.1 — F_PART và F_UNEXP | §18 |

| C2R | Phạm vi trong C2O | Nội dung | Căn cứ C2R | Áp vào C |
| --- | --- | --- | --- | --- |
| R01 | §§25.3,25.4,25.6,25.8 | KPI-08 canonical membership | §6 | §19 |
| R02 | §§19.1–2,25.3–4,25.7,25.9 | KPI-10 và J0 representation | §7 | §§14,19 |
| R03 | §§25.2,25.8,26,27.5 | Coverage, publication, responsibility | §8 | §§19–20 |
| R04 | §§8.3,10.2,10.4,28.3 | Receipt lifecycle | §9 | §§4–6,21 |
| R05 | §§11.1,29.1–2,29.6 | TX1 completion predicate | §10 | §§6,22 |
| R06 | §§10.3,11.2–3,12.1 | Invalid, opaque và evidence-only input | §11 | §§6–7 |
| R07 | §30.3 | Intake recovery IR01–14 | §12 | §23 |
| R08 | §§28.2,29.6,30.1–4 | Intake và assessment recovery | §13 | §§21–23 |
| R09 | §§6–9,31–32,34–37 | Processing register, interface, diagrams và handoff | §14 | §§4–5,17,20,22–24,30 |

C.1 chuyển hợp đồng nguồn sang C.2. C.2 chuyển thiết kế và năm lựa chọn đã duyệt sang C.3. C3T §§06,19–24 bổ sung C3R. PO chấp nhận C.3 Independent Final Review 22/22 PASS WITH DISCLOSED LIMITATIONS. C3-F-01 và C3-F-02 SATISFIED về bằng chứng, C3-F-03 SATISFIED ở cấp diễn giải, đồng bộ tại §§4–5,8,11,14,19–22,25,28. C.4 dừng ở kiểm chứng tài liệu. Nếu có xung đột cấu trúc, giữ nguyên baseline, nêu hai locator, tác động và chuyển PO trước khi áp dụng thay đổi.

<a id="s02"></a>

## 2. Purpose and Scope

Nhân viên đối soát (NV) xác nhận nguồn, lập và tra kết quả theo kỳ. Chuyên viên (CV) lần ngoại lệ đến đúng bản ghi và bằng chứng. Cả hai đọc Reconciliation Results, Exception List, Source Traceability và Business Summary theo giới hạn §20. Hai CSV I/P là nguồn giao dịch duy nhất. Khai báo và phiếu bổ sung căn cứ. BA/PO quyết định nội dung chưa được duyệt. Đối chiếu MVP §§7–11, A §§7–10 và §29.

| Quyết định | Ràng buộc xử lý |
| --- | --- |
| DEC-001 | Demo MVP đúng hai nguồn, hai vai trò, bốn đầu ra |
| DEC-002 | Matching 1:1, reference nguyên văn và đủ căn cứ |
| DEC-003 | Exact Amount Matching, tolerance 0 VND |
| DEC-004 | Gross/Net/Fee/Adjustment theo chứng từ |
| DEC-005 | Timing đối xứng 48 giờ liên tục |
| DEC-006 | Phân biệt nguyên vẹn, thay đổi, trùng thật, độc lập, nghi vấn |
| DEC-007 | KPI Option B và population đã duyệt |
| DEC-008 | R1, cấu trúc repository hiện hành |
| DEC-009 | S2, Python + SQLite + Streamlit, một writer |
| DEC-010 | Normalization, DT, Reason, precedence và outcome |

| Representation | Contract |
| --- | --- |
| R-A | Original bytes bất biến trong BLOB, giữ digest, length, locator |
| M2 | Canonical integer TEXT, số nguyên VND chính xác |
| T1 | Canonical UTC TEXT, offset, actual precision và comparator chính xác |

Demo chạy cục bộ theo R1/S2 với Python, SQLite và Streamlit. CLI dùng chung engine và hợp đồng ghi của C4. C.4 đặc tả hành vi, chưa xây database, DDL, migration, mã chạy, giao diện hay kế hoạch triển khai chi tiết. Không thay đổi nghiệp vụ, oracle hoặc nguồn đã đóng băng.

### 2.1. Năm lựa chọn của PO theo C2O §40.1

| Chủ đề | Lựa chọn | Lý do | Điều kiện |
| --- | --- | --- | --- |
| Recovery | Retry toàn attempt | Đơn giản hóa proof và isolation | Chỉ sau kiểm an toàn §23 |
| DQ | Kiểm tại điểm sử dụng và đối tập khi chốt | Phân rõ semantic owner và technical owner | P17 đối tập độc lập |
| Reassessment | Tính lại trong phạm vi cần thiết | Tránh tái dùng kết luận mất hiệu lực | Bảo toàn snapshot cũ |
| Audit | Field-level theo B.4 | Đủ AP08, member và publication trace | Cả input_attr và target_attr |
| Writer recovery | Exclusive authority và durable inspection | Ngăn stale writer và duplicate commit | Mất quyền thì dừng ghi |

<a id="s03"></a>

## 3. Processing Context and Terminology

**K = (p, C, T, business version)** theo B §16. p là bản khai báo phạm vi, C là kỳ, T là cutoff, business version là 18.version_label. m ghim input. s xác định generation kỹ thuật của một attempt. Chỉ so hoặc cộng trong cùng ngữ cảnh được phép. Intake dùng danh tính thực có. C.1–C.4 chỉ các bước thiết kế, C1–C6 chỉ component. Ký hiệu G của bằng chứng gốc khác tập G các occurrence đã gán trong ledger.

| Identity | Grain và căn cứ | Tạo hoặc tái sử dụng | Điều kiện giữ riêng / lịch sử | Owner / model |
| --- | --- | --- | --- | --- |
| Source | Nguồn I hoặc P theo declaration | Theo nguồn đã khai báo | Không gộp hai phía | C1, 03.side,40 |
| Export | Một bản nguồn/version có căn cứ | Tái dùng x khi chứng minh cùng bản | Cùng label chưa đủ | C1, 03.x |
| Delivery | Một lần giao thực | U04 namespace/token và proof | Hai lần giao thật giữ riêng dù byte bằng nhau | C1/C4,04.d |
| Receipt | Xác nhận một delivery | Tái dùng theo U07(d) | Một d không sinh hai receipt | C4,07.r |
| Artifact | Một nội dung byte bất biến | Có thể dùng lại khi đối byte và length phù hợp | Digest riêng chưa chứng minh identity giao | C4,01.a |
| Projection | Một diễn giải của r theo ba revision | Tái dùng khi cùng bộ parser/contract/locator | Revision khác → j khác | C1/C4,43.j |
| Raw position | Một vị trí trong j | U08(j,locator) | Cùng locator khác j vẫn riêng | C1,08.v |
| Raw occurrence | Record biết ranh giới trong projection | Một v loại record | Nhiều lần nhận vẫn truy từng occurrence | C1/C2,08,25 |
| Source Original | Gốc theo side, namespace, source_key có G | U21 khi chứng minh cùng gốc | Nội dung thay đổi vẫn giữ các occurrence | C2,21.o |
| Candidate | Ứng viên một phía trong s | Tính chung khi đủ DEC-006 | Không tái dùng membership khác s | C2,24.k |
| Unit | Một phần tử phân hoạch trong s | Lập từ tập Candidate hoặc chứng từ riêng | Không đồng nhất Unit hai version vì cùng label | C2,23.u |
| Scope Unit | Một đối tượng có căn cứ phạm vi riêng | Đủ proof xác định 22 và scope | Raw hold đơn thuần không tạo Unit | C2,22.z,23 |
| Evidence document | Hồ sơ theo issuer namespace và căn cứ hồ sơ | Tái dùng khi cùng hồ sơ | EV number không đủ phân biệt item | C1,09.doc |
| Document version | Một bản chứng từ | Bản mới có ev và predecessor khi phù hợp | Bảo toàn byte phiên bản cũ | C1,10.ev |
| Evidence item | Một mục của ev | U11(ev,item_locator) | g.2 và l.2 riêng | C1,11.ei |
| Claim | Một lời/phần lời tại item | U12(ei,word_no,part) | Issuer/purpose/time khác phải giữ căn cứ riêng | C1,12.c |
| Economic item | Khoản của giao dịch theo namespace/ref | U28(s,txn_ref,item_ns,item_ref) | Không gộp theo amount | C3,28.f |
| Request | Một ý định ghi được xác nhận | q ổn định qua replay/retry | Payload thay đổi không sử dụng lại binding | C4,05.q |
| Request event | Một lần trình request | Mỗi lần trình có e | Giữ cả lần xung đột | C4,39(q,e) |
| Run | Một chủ đích đánh giá | U18(q) | Đánh giá mới có g mới | C4,18.g |
| Attempt | Một lần thực hiện run | Tăng t khi retry an toàn | Không ghi lại kết quả của attempt lỗi | C4,19(g,t) |
| Manifest | Bộ input và disposition đã ghim | Tái sử dụng khi chứng minh toàn bộ binding giống | Bất kỳ thay đổi member/version đều cần đối lại | C4,14.m |
| Snapshot | Một generation của attempt | U20(g,t) | Tối đa một committed s trên g | C4,20.s |
| Business version | Một bản đánh giá nghiệp vụ trong K | C4 dành riêng khi đánh giá mới | Không lấy t làm business version | C4,18.version_label |
| Outcome | Một kết luận cho Unit trong s | PK29(s,u) | Kết luận lại ở s mới | C3,29 |
| Reason | Một mã trên Unit trong s | PK30(s,u,code) | Nhiều site không nhân mã | C3,30 |
| Site | Một nơi phát sinh đã resolve | U31(s,site_token) | Hai alias chỉ gộp khi chứng minh cùng site | C2/C3/C4,31 |
| Contribution | Member của một measure | PK37(s,kpi,measure,h) | Đổi measure hoặc s tạo membership riêng | C5,37 |

Receipt ở bảng trên mang nghĩa đã xác nhận. C4 có thể cấp r kỹ thuật trước xác nhận để lập projection. Chỉ RL và TX1 tại §6 cho phép trả acknowledgment. Trạng thái intake, disposition nghiệp vụ, commit kỹ thuật và permission công bố là bốn trục riêng.

| Tầng | Trách nhiệm | Ví dụ |
| --- | --- | --- |
| Database constraint | Tính hợp lệ cấu trúc từng row | PK, FK, UNIQUE, CHECK, typed shape |
| Application invariant | Tính đúng của identity và phép resolve | APP1, APP2, token, membership |
| Transaction invariant | Tính đầy đủ và nhất quán tại boundary | TX1–TX4 |
| Business Rule | Tư cách và kết luận nghiệp vụ | DEC-002–007, DEC-010 |
| Evidence authority | Quyền xác nhận và hiệu lực | Issuer, purpose, event, availability |
| Runtime verification | Bằng chứng thực thi sau này | Crash, retry, restore, round-trip, concurrency |

<a id="s04"></a>

## 4. End-to-End Processing Overview

### 4.1. DG01 · Toàn trình

```text
NV/CV → P01 ý định → P02 giữ I/P và proof ┬ thiếu proof → pending → P20
                                        ├ CSV → r kỹ thuật → P03 j + locator
                                        └ phiếu / declaration → P04 inventory
C1 → C4 TX1 theo loại → thiếu / commit chưa rõ → P20 inspection
  └ confirmed + yêu cầu lập → P05 TX2 ghim inventory FLD-E-005 trước A-002
    → P06 đối sổ → P07 gốc → P08 gán → P09 Unit → P10 diễn giải
    → P11 sáu chiều (C3 giữ L1) → P12 DT → P13 rà → J10
    → J11 P14 tập → P15 member → P16 C5 phản ánh L1, xét L2/L3 → J12
    → P17 C4 TX3/TX4 → P18 tra s → P19 C6 Results / Exception / Trace / Summary
```

Luồng xem tại P01 có thể đi thẳng đến P18. P04 nhận declaration. P05 cố định inventory nguồn FLD-E-005 gồm cả slot vắng trước khi dùng đầu vào thứ tám FM-A-21. Xem §21 và C2R §14.4. Đường lỗi của từng bước đi theo DG02 và register dưới đây.

### 4.2. DG02 · Hoạt động khi thiếu căn cứ

```text
P02 chưa giữ được byte → chưa nhận | thiếu proof → bảo toàn gói, chờ
P03/P04 có lỗi hợp đồng nhưng đủ locator → ghi lỗi | opaque → chưa biết số record
  thiếu inventory bắt buộc → pending / F6 | TX1 chưa rõ → tra bền vững
  TX1 đủ → xác nhận theo loại → P05 binding sai → F9, giữ nguyên q
P06–09 thiếu căn cứ → ledger hold / nhóm tranh chấp | mất vị trí → F6
P10–13 thiếu trường → C3 giữ chiều phụ thuộc, tiếp tục phần độc lập → DT, rà
P14–16 population chưa đủ → C5 hoãn measure / toàn kỳ, ghi restriction
P17 sai generation / lineage / tập → C4 từ chối seal → P20
P18–19 thiếu quyền → trả giới hạn đúng bản, chặn xuất trái phép
```

F1–F9 xác định phản ứng tại §18. C2R §§14.4–5 và C3T §16 xác định điều kiện chuyển. Mỗi lần P20 cần sự kiện mới, không tự lặp.

### 4.3. Mười tám nhóm trách nhiệm

| Nhóm | P | Hợp đồng | Owner và J | Bảng | BR | Lỗi và phục hồi | Mục C | Giới hạn |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 Ingestion | P01–04 | Slot, declaration, delivery, proof | C1/C4/C6, J01–04,07,16 | 01–07,39–40 | A03,D05,E06 | F1/F9, xác minh giao | §6 | G10 |
| 02 Raw | P02–03,06 | R-A, projection, interval | C1/C2/C4, J07–09 | 01,07–08,43–45 | A03,D05 | F2/F6, đối inventory | §7 | G01,G20 |
| 03 Parsing | P03,06 | CSV, header, lỗi cục bộ | C1/C2, J07–09 | 07–08,43,45 | A05,D05 | F2, giữ opaque | §7 | G06 |
| 04 DQ | P03–17 | 16 subchecks, kết luận theo grain | C1–C5, J07–12 | 25,31,34–35,45 | A–E | F2/F3/F6 | §9 | G06,G12 |
| 05 Normalization | P06,10 | Literal, M2, T1, Status | C2/C2→C3→C4, J09–10 | 08,25,27–28 | B01,C02,D01 | F2/F3 | §9 | G13 |
| 06 Identity/Dup | P07–08 | H/G/L/X, original | C2, J08–09 | 21,24–25,34 | A03–05 | F3/F4 | §10 | G08,G09 |
| 07 Candidate | P08 | Assignment partition | C2/C4, J09–10 | 24–25,45 | A02–05 | F2/F6 | §11 | G02 |
| 08 Matching | P09 | 1:1, competition, Scope Unit | C2/C3, J09 | 22–26 | A01–05 | F3/F4 | §11 | G17–18 |
| 09 Assessment | P10–11 | Sáu chiều độc lập có điều kiện | C2→C3→C4, J09–10 | 25–28,34 | A–D | F2–F5 | §12–16 | G19 |
| 10 Decision | P12 | Bảy bước precedence | C3, J10 | 26,29,34 | D01–05 | F3–F5 | §17 | G26 |
| 11 Exception | P13 | Reason, position, review | C3, J10 | 30–32,41 | D02–05 | F2/F4/F5 | §18 | G27 |
| 12 Contribution | P14–15 | Member, eligibility, exact aggregation | C4→C5→C4, J11–12 | 33–38 | E01–05 | F6/F7 | §19 | G19 |
| 13 Publication | P16,18–19 | Coverage, permission, four views | C3 L1, C5 L2/L3, C4/C6 J10–15 | 20,36–38 | E06–07 | F7/F8 | §20 | G15–18 |
| 14 Snapshot | P05,17–18 | K, s, predecessor | C4, J06,08,13 | 02,14–20,42,44 | D05,E06 | F6/F9 | §21 | G21 |
| 15 Transaction | P02–05,17–19 | TX1–4, visibility | C4, J07–13 | 01–45 | D05,E06–07 | F6 | §22 | G22 |
| 16 Recovery | P20 | Retry, conflict, writer authority | C4/C6, J06–13,16 | 05–07,18–20,39 | D05,E06 | F6/F9 | §23 | G23–24 |
| 17 Lineage | P02–19 | Raw/evidence/field/member selectors | C1–C5, J07–15 | 08,31–35,37–38 | D05,E03,E07 | F6/F7 | §24 | G03 |
| 18 Handoff | P18–20 | View restrictions, verification obligations | C4/C6, J13–15 | 20,34–41 | D05,E06–07 | F5–F9 | §30 | G25–27 |

### 4.4. Processing Step Register

Đọc theo từng dòng với đầu gửi và nhận tại §5. Cột cuối dùng L của C2O và R chỉ L của C2R. Chỉ C4 ghi. Lỗi kỹ thuật luôn ưu tiên bảo vệ bản đã chốt. Khi lỗi nghiệp vụ, tiếp tục phần độc lập theo §18.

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

<a id="s05"></a>

## 5. Component and Interface Contracts

### 5.1. Model and Interface Alignment

Theo A §§7–8, L215, B §26 và C3T §19.5, C3 sở hữu Unit ở khâu kết luận, từng dimension, khoản và J0. C2 lập membership. C3 giữ mở L1. C5 phản ánh L1, quyết định eligibility contribution, aggregation, L2/L3. C4 kiểm kỹ thuật. C6 giữ nguyên nhãn khi xuất.

| Component | Quyền và trách nhiệm |
| --- | --- |
| C1 — Intake | Tiếp nhận gói, custody byte, declaration, proof, projection và inventory ban đầu |
| C2 — Identity, DQ and Membership | Đối hợp đồng nguồn, xác minh gốc, ledger, Candidate và Unit |
| C3 — Assessment | Diễn giải trường nghiệp vụ, sáu chiều, khoản, DT, outcome, Reason |
| C4 — Durable Storage | Identity kỹ thuật, writer duy nhất, manifest, attempt, TX1–4, committed read |
| C5 — KPI and Publication | Population, member, contribution, coverage, aggregation và quyền công bố |
| C6 — Interaction | Xác nhận ý định, chọn context, tra cứu, hiển thị và export |

| J | Producer → Consumer | Trigger, payload và grain | Identity, precondition | Expected response / incomplete / retry | P |
| --- | --- | --- | --- | --- | --- |
| J01 | Chủ I → C1 | CSV I, khai báo từng export/delivery | Side I, x, version, proof | Giữ byte, báo thiếu khai báo, giao lại cần đối d | 02–03 |
| J02 | Chủ P → C1 | CSV P, khai báo từng export/delivery | Side P, x, version, proof | Phân biệt missing và header-only, tra lại receipt | 02–03 |
| J03 | Chủ phiếu/BA → C1 | Khai báo, document/version/item/claim | Issuer, purpose, effective, available | Nhận từng lời, giữ phần thiếu, bổ sung bằng version riêng | 04 |
| J04 | Nhân viên → C6 | Preview, xác nhận nhập/lập/xem | Scope, lựa chọn input, intent | Yêu cầu bổ sung context hoặc xác nhận q, refresh chỉ tra | 01,18 |
| J05 | Chuyên viên → C6 | Chọn Unit, Reason, site, phiên bản | K, s, locator | Trả chi tiết đúng bản hoặc trạng thái không tồn tại | 18–19 |
| J06 | C6 → C4 | Lookup hoặc assessment command | Intake dùng q khi có, assessment dùng binding, K và manifest tương ứng | Trả trạng thái, mở attempt hợp lệ hoặc conflict, không tự giao lại | 01,05,18,20 |
| J07 | C1 → C4 | Gói raw/evidence và inventory | q/e, proof, artifact, d nếu đủ | Receipt hoặc tình trạng chờ, replay đối byte và proof | 02–04 |
| J08 | C4 → C2 | Manifest input cùng generation | m,g,t,s, membership 15–17/42/44 | Bộ input hoặc dừng khi binding gãy, m giữ nguyên qua retry | 05–07 |
| J09 | C2 → C3 | Ledger, Candidate, Unit, raw hold | s, v,o,k,u, scope, proof | Chuyển cả phần thiếu và cạnh tranh, không mất vị trí | 08–11 |
| J10 | C3 → C4 | Gói assessment và ledger cùng s | Đúng generation, đủ dependency tương ứng | Draft có thể đối chiếu hoặc attempt lỗi, chưa publish | 11–13 |
| J11 | C4 → C5 | Assessment, scope, source coverage, predecessor | K,s,m, dữ kiện J10 nhất quán | Bộ input báo cáo hoặc dừng nếu generation thiếu kỹ thuật | 14 |
| J12 | C5 → C4 | Member, cause, measure, restriction | Đúng s và grain | Gói metric đủ để TX4 hoặc lỗi, không chốt riêng | 15–17 |
| J13 | C4 → C6 | Status hoặc view | Tra intake bằng identity có thực, tra K/s committed và permission cho kết quả | Trả bản được phép, trạng thái lỗi hoặc withheld, replay read-only | 17–18,20 |
| J14 | C6 → Nhân viên | Results, Summary, Trace và export | View cùng s, quyền công bố | Giữ nhãn, coverage và version, chặn export sai bản | 19 |
| J15 | C6 → Chuyên viên | Exception List, basis, vị trí, phiếu, Trace | K,s,u,site | Giữ primary/additional, câu hỏi và hạn chế khi xuất | 19 |
| J16 | C6 → C1 | Gói nhập đã xác nhận | q, binding, identity lần giao | Chuyển đúng payload, thiếu căn cứ giữ chờ, không tạo d mới vì rerun | 01–02 |

| Interface | Nội dung đồng bộ |
| --- | --- |
| J01/J02 | Chủ nguồn cung cấp bản xuất và declaration. Receipt chỉ được xác nhận sau TX1 |
| J03 | Evidence được giữ theo document/version/item/claim, không ép CSV projection |
| J04/J16 | Xác nhận ý định và payload, giữ q qua replay phù hợp |
| J06 | Hỗ trợ lookup intake khi chưa tồn tại assessment |
| J07 | C1 chuyển bộ intake cho C4, kết quả là confirmed receipt, lỗi có locator hoặc trạng thái chờ |
| J08 | C4 chuyển manifest với receipt/projection đã được xác nhận và slot thiếu có căn cứ |
| J09/J10 | C2/C3 cung cấp identity, member eligibility evidence, trạng thái khoản và J0 |
| J11 | C4 chuyển assessment cùng căn cứ để C5 resolve membership từng measure |
| J12 | C5 trả contribution, coverage và publication, giữ đường zero xác nhận |
| J13 | C4 trả intake state/receipt đã xác minh hoặc committed view đúng generation |
| J14/J15 | C6 trình đúng trạng thái, nhãn observation, coverage và restriction |

### 5.2. DG03 · Trình tự giao diện

```text
Chủ I         ── J01 ──→ C1
Chủ P         ── J02 ──→ C1
Chủ phiếu/BA  ── J03 ──→ C1
Nhân viên     ── J04 ──→ C6
Chuyên viên   ── J05 ──→ C6
C6 ── J16 ──→ C1   Confirmed package, q và binding
C1 ── J07 ──→ C4   Byte, declaration, proof, inventory
                     │
                     ├─ Custody chưa đủ → Pending
                     ├─ Delivery chưa rõ → Giữ gói
                     ├─ CSV
                     │    └─ Technical r
                     │        → projection
                     │        → locator và contract state
                     └─ Evidence
                          → document/item/claim theo phạm vi
                     │
                  TX1 completion
                     ├─ Chưa chứng minh → Recovery
                     └─ Confirmed receipt/intake sau commit bền vững
C6 ── J06 ──→ C4   Lookup intake hoặc assessment command
                     ├─ Intake lookup → Không cần g,t,s
                     ├─ Conflict → Không ghi đè
                     └─ Assessment → TX2 ghim inventory FLD-E-005 trước A-002 và khóa manifest
C4 ── J08 ──→ C2   Manifest và input
C2 ── J09 ──→ C3   Identity, membership, raw hold
C3 ── J10 ──→ C4   Assessment, item, J0 và evidence
C4 ── J11 ──→ C5   Population input cùng generation
C5 ── J12 ──→ C4   Contribution, coverage, publication
                     ├─ Incomplete → Không seal
                     └─ TX3 + TX4 → Committed
C4 ── J13 ──→ C6   Intake status / receipt / committed view
C6 ── J14 ──→ Nhân viên
C6 ── J15 ──→ Chuyên viên
```

DG03 theo C2R §14.6. Nhánh chưa rõ TX1 đi J06/J13 tra trạng thái. Evidence-only, declaration-only và gói hỗn hợp theo §6. Khi J10–12 thiếu dữ liệu kỹ thuật, J13 chỉ được trả trạng thái hoặc bản cũ được chọn rõ. Liên kết từng bảng và constraint tại §25.

<a id="s06"></a>

## 6. Source Ingestion and Receipt

### 6.1. Expected và received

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

C1 đối từng slot dự kiến theo side, scope, kỳ và export với các lần giao thực tế. Một lần trình q/e có nhiều part. Mỗi part giữ artifact và locator thích hợp. Khác biệt giữa tập phải có và tập thực có luôn theo manifest. Chỉ ghi 04/07 khi tồn tại delivery/receipt tương ứng. Evidence-only và declaration-only đi theo identity đã nhận. Không phát sinh 04, 07 hay 43 giả. Không lấy số file làm bằng chứng đủ kỳ.

### 6.2. Vòng đời theo C2R §9

| Mốc | Trigger, precondition | Owner và identity | Dữ liệu có thể đã bền vững | Phần chưa hoàn tất / visibility | Chuyển tiếp và recovery |
| --- | --- | --- | --- | --- | --- |
| RL01 Request confirmed | Người dùng xác nhận ý định | C6/C4, q và binding | 05,39 khi ghi thành công | Chưa có bằng chứng nhận byte | Nhận gói hoặc tra q |
| RL02 Byte preserved | Nhận được phần payload | C1/C4, q,e,part,a | 01,05,06,39 | Chỉ thông báo đã giữ phần thực nhận | Đối byte, length và proof |
| RL03 Delivery verification | Có raw và khai báo cần đối | C1/C4 | Gói, declaration, proof thực nhận | Delivery chưa xác nhận | Đối namespace/token hoặc RL10 |
| RL04 Delivery identified | Proof đủ, phân biệt được lần giao | C1/C4, x,d | Có thể có 03/04 và liên kết 05.d hợp lệ | Chưa được xác nhận receipt hoàn tất | Resolve receipt cũ hoặc chuẩn bị bộ TX1 |
| RL05 Technical receipt established | Có d và a hợp lệ, đủ dữ kiện row 07 | C4, r | Các phần intake trước đã bền vững, 07 có thể đang trong giao dịch TX1 | Chưa công bố receipt | Tạo dependency 43/08 phù hợp |
| RL06 Inventory/locator formation | Có r kỹ thuật và input cần projection | C1/C4, r,j,v | Custody đã có, phần hoàn tất TX1 còn trong giao dịch | Chỉ trạng thái đang xác minh | Đối đầy đủ inventory và locator |
| RL07 TX1 completed | Đủ predicate R05 và commit được chứng minh | C4 | 04/07/01 và inventory, projection/locator bắt buộc, request linkage | Có quyền tra receipt hoàn tất | Chuyển RL08 hoặc recovery phản hồi |
| RL08 Acknowledged | Response đọc từ kết quả TX1 đã xác nhận | C4→C6 | Cùng receipt và dữ kiện RL07 | Được thông báo thành công kèm contract state | Kết thúc intake hoặc chọn assessment |
| RL09 Recovery required | Gián đoạn hoặc chưa phân xử commit | C4/C6 | Tập durable thực tế còn lại | Chỉ trạng thái đã xác minh được | IR01–14, không tự suy rollback |
| RL10 Pending evidence | Thiếu proof/declaration/identity hoặc discrepancy | C1/C4 | Gói, byte và event đã bảo toàn | Chưa xác nhận receipt | Bổ sung chứng cứ đúng binding hoặc request mới |

### 6.3. TX1 theo C2R §§10–11

| Điều kiện | Owner | Bằng chứng |
| --- | --- | --- |
| 01 Request binding | C4 | 05.binding, 39.presented_binding và 06 đúng gói |
| 02 Delivery identity | C1/C4 | 04.identity_ns, identity_token và proof |
| 03 Declaration | C1 | 03.declaration, phía, export/version và phần khai báo cần thiết |
| 04 Scope liên quan | C1/C4 | Quan hệ đúng với scope/view đã xác nhận khi áp dụng |
| 05 Original artifact | C4 | 01.bytes bất biến |
| 06 Digest và length | C4 | Giá trị tính từ byte nhất quán với thông tin đã xác nhận |
| 07 Receipt linkage | C4 | 07.d,07.a đúng với giao và artifact |
| 08 Revision | C1/C4 | Parser, contract và locator revision khi áp dụng |
| 09 Ownership | C4 | Vị trí thuộc đúng r,j, parent thuộc đúng projection |
| 10 Inventory completeness | C1/C4 | Danh mục intake thực nhận được giải trình đầy đủ |
| 11 Locator | C1/C4 | Root interval, record, field và vùng lỗi bắt buộc có locator phù hợp |
| 12 Contract disposition | C1 | Có trạng thái contract đúng với kết quả đọc, bao gồm lỗi |
| 13 Idempotency | C4 | Không tạo delivery hoặc receipt trùng cho cùng lần giao |
| 14 Writer và durable visibility | C4 | Quyền ghi hợp lệ, commit thành công hoặc được xác nhận lại bằng durable inspection |

| Loại input | Bộ dữ liệu phải hoàn tất | Projection CSV | Kết quả được phép xác nhận |
| --- | --- | --- | --- |
| CSV I hoặc P thực nhận | Request, byte, export, delivery, proof, receipt và inventory | Có projection ban đầu với locator hoặc trạng thái lỗi phù hợp | Receipt của lần giao thực |
| CSV lỗi, có vùng opaque | Như CSV, gồm interval vùng chưa xác định | Có, cho phép projection ghi nhận lỗi | Receipt nhận byte kèm lỗi |
| CSV 0 byte | Có raw artifact length 0, proof, contract state và inventory file | Projection tương ứng không có record giả | Receipt của file 0 byte khi đủ predicate |
| Evidence-only | Request/event, artifact, document/version và locator cần thiết của phần evidence đã nhận | Không bắt buộc | Xác nhận phần evidence thực nhận |
| Scope declaration-only | Gói khai báo và identity/locator của khai báo phù hợp | Không bắt buộc | Xác nhận tiếp nhận khai báo |
| Gói CSV kèm chứng từ | Bộ điều kiện theo từng phần đã ràng buộc | Chỉ áp dụng cho phần CSV | Xác nhận đúng phần hoàn tất, không tuyên bố toàn gói nếu thiếu thành phần bắt buộc |
| Missing file | Expected source và trạng thái thiếu khi có khai báo | Không | Không có receipt cho file vắng |

| Điều kiện | Response được phép |
| --- | --- |
| Có request nhưng chưa xác nhận custody | Đã ghi nhận yêu cầu, đang kiểm tra |
| Byte đã bền vững, thiếu proof | Đã giữ dữ liệu nhận được, chưa xác minh lần giao |
| Đã xác định delivery | Đã xác minh thông tin giao, đang hoàn tất kiểm kê |
| Có technical r, đang tạo locator | Đang hoàn tất tiếp nhận |
| Chưa phân xử commit | Cần tra lại trạng thái tiếp nhận |
| TX1 đầy đủ, CSV hợp lệ | Xác nhận receipt và kết quả kiểm cấu trúc |
| TX1 đầy đủ, CSV có lỗi | Xác nhận nhận byte kèm lỗi, locator và giới hạn |
| Evidence-only đã hoàn tất custody | Xác nhận tiếp nhận chứng từ và tình trạng xác minh |
| Thiếu bằng chứng để nhận thành công | Chỉ trả trạng thái chưa hoàn tất |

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

Các điều kiện bắt buộc được xét theo loại input. Với gói hỗn hợp, xác nhận phạm vi đã chứng minh, không dùng phần đã đủ để xác nhận thay phần thiếu. Phân biệt custody, completion, commit và response. Timeout sau commit đi IR tại §23, giữ nguyên danh tính trước khi phân xử.

<a id="s07"></a>

## 7. Raw Preservation and Parsing

### 7.1. R-A và hợp đồng CSV

C1 lưu 01.bytes bất biến dạng BLOB cùng length, digest và nguồn giao. Đối byte trước khi dùng lại nội dung. I và P mỗi bên phải có đúng một header theo từng tên **transaction_id, reference_id, amount, currency, status, transaction_time**. Đối theo tên sau giải mã, giữ cả ordinal và cột thêm. SS L22–26, B §§12–13.

| Điều kiện | Processing semantics |
| --- | --- |
| UTF-8 hợp lệ | Giải mã, giữ đồng thời byte gốc và literal |
| BOM UTF-8 đầu file | Bỏ ảnh hưởng khi nhận diện header đầu tiên, giữ nguyên byte |
| Header reorder | Resolve theo tên nguyên văn, giữ ordinal gốc |
| Missing header | Ghi tên thiếu, hoãn diễn giải phụ thuộc |
| Duplicate header | Phân biệt từng ordinal, không tự chọn cột đầu/cuối |
| Unexpected header | Giữ raw theo SS, chờ mapping trước khi sử dụng |
| Quote hợp lệ | Giải mã theo CSV contract |
| Embedded comma | Thuộc nội dung ô đã quote |
| Embedded newline | Một logical record có thể trải nhiều physical line |
| Quote bên trong | Giải mã cặp quote theo contract, giữ raw representation |
| Sai số ô | Giữ record và vị trí lỗi, không đệm hoặc dịch cột |
| Quote không đóng | Giữ vùng chưa xác định record tới biên xác minh được |
| Không xác định được số record | Không tự tạo occurrence trong vùng |
| UTF-8 hỏng | Giữ byte, interval và lỗi, hoãn phần không giải mã được |

Dấu phẩy phân cột. Quote bao trường chứa phẩy, xuống dòng hoặc quote, quote nội bộ viết đôi. BOM chỉ bỏ khi nhận diện tên đầu. Header là record logic 1. Ô nhiều dòng giữ cả dòng đầu/cuối. Không tự dịch, đệm, trim, sửa hay bỏ bản ghi sai.

### 7.2. Đối sổ tại P06 và P17

| Tập | Nguồn lập | Trách nhiệm |
| --- | --- | --- |
| Intake inventory | Request parts, artifact, declaration, delivery và receipt | C1 |
| Expected position inventory | Byte gốc, projection, contract, revision và yêu cầu sub-position | C1/C2 |
| Processing ledger | Các disposition phát sinh trong s | C2, lưu tại 45 |

Với n byte, các root interval [lo,hi) ghép liên tiếp từ 0 đến n, rời nhau và phủ hết [0,n). Quyền sở hữu BOM, delimiter và terminator theo contract. Miền byte của file 0 byte rỗng. Vùng opaque có root và lỗi, số record chưa biết. Child cùng j nằm trong parent, giữ ordinal, không cộng lại vào độ dài. Chỉ vị trí con cần quyết định hay lỗi riêng có entry 45 theo B L625–630.

Từ 01/07/43/08 và revision đã ghim, dựng expected độc lập với 45. So hai chiều theo (r,j,v), locator và multiplicity. Gap, overlap, thiếu hay thừa một locator, kể cả bù tổng bằng lặp locator khác, chặn TX3. Vùng lỗi đã giải trình đầy đủ giữ F2, phần độc lập tiếp tục. Không tạo raw_review cho record tưởng tượng.

### 7.3. AP01

C4 khóa ngữ cảnh theo 20 → 19 → 18 → 14 → 44(m,r,j). Đọc **07 receipt → 43 raw_projection(r,j) → 08 raw_position(j,locator)** qua U08(j,locator). Một r có thể có j1 và j2 khi đổi parser, contract hoặc locator revision. Cùng locator trên hai j không định danh một vị trí. Bản cũ ghim j1 vẫn đọc j1, kể cả sau khi sinh j2. Kiểm AP01 và S1–S8 tại §24.

<a id="s08"></a>

## 8. Evidence and Claim Processing

### 8.1. Bảo toàn lời và kiểm quyền sử dụng

C1 nhận chứng từ và vị trí kể cả lời chưa đủ căn cứ. Tách hồ sơ theo namespace/issuer, phiên bản, item_locator, word_no và part. Hai mục g.2 và l.2 cùng số phiếu vẫn riêng. C2/C3/C5 chỉ dùng phần đã xác minh theo mục đích. C4 bảo toàn version và manifest. APP1 kiểm từng phép dùng theo SS §4, B §14 và C2O §24.

| Điều kiện | Nếu chưa xác nhận |
| --- | --- |
| Đúng issuer và authority | Giữ claim, chưa dùng làm căn cứ xác nhận |
| Đúng document/version/item | Không lấy lời cùng EV number để thay |
| Đúng purpose và thuộc tính | Chặn riêng phép dùng sai purpose |
| Đúng transaction/economic item | Hoãn resolve khoản |
| Đúng scope và event | Giữ phần chưa xác minh |
| Effective time phù hợp T | Không dùng ngoài hiệu lực |
| Available tại T | Không dùng evidence đến sau T |
| Operation hợp lệ | Giữ version và GAP về quan hệ thay đổi |
| Không còn conflict ảnh hưởng | Giữ các giả thuyết, rút phần phụ thuộc |

| Operation | Preconditions và linkage | Tác động tại T | Manifest và lịch sử |
| --- | --- | --- | --- |
| ADD | Claim mới có identity, item, purpose và căn cứ | Xét quyền dùng cho phần bổ sung | Ghim c/ch phù hợp, giữ bản trước |
| KEEP | Resolve được claim còn hiệu lực từ bản trước | Duy trì phần được xác nhận | Không sao đè nội dung gốc |
| REMOVE | Có căn cứ rút và đúng `predecessor_c`/part | Ngừng sử dụng phần bị rút từ lúc có hiệu lực | Giữ claim cũ và operation |
| REPLACE | Có claim thay, predecessor và phần bị tác động | Thay riêng phần được phép, kiểm lại authority | Ghim cả căn cứ thay đổi, không hồi tố |
| CONFLICT | Có lời liên quan cùng đích và nội dung trái nhau | Ngừng dùng phần tranh chấp để xác nhận | Giữ cả lời, trạng thái và resolution sau này |

Khi nhận muộn, giữ cả thời điểm có hiệu lực lẫn available. Nếu available sau T, chỉ xét ở assessment mới đủ điều kiện. Không hồi tố. Tính lại dependency bị thay đổi gồm cả membership, trạng thái từng chiều, basis, site, contribution và publication. Ghim phần giữ nguyên có proof. Một claim có thể được chọn dù không phát sinh change mới.

### 8.2. FK vật lý theo hướng child → parent

| FK | Child → parent | Vai trò |
| --- | --- | --- |
| F10.1 | 10.doc → 09.doc | Phiên bản thuộc hồ sơ |
| F10.2 | 10.a → 01.a | Phiên bản giữ artifact |
| F11.1 | 11.ev → 10.ev | Item thuộc phiên bản |
| F12.1 | 12.ei → 11.ei | Claim thuộc item |

| Quan hệ | FK | Nghĩa |
| --- | --- | --- |
| 13 → 12 | F13.1 | Claim chịu tác động |
| 13 → 12 | F13.2 | Predecessor claim khi áp dụng |
| 13 → 10 | F13.3 | Evidence version tạo hiệu lực |
| 17 → 14 | F17.1 | Manifest tương ứng |
| 17 → 12 | F17.2 | Claim được chọn hoặc có disposition |
| 42 → 14 | F42.1 | Manifest tương ứng |
| 42 → 13 | F42.2 | Claim change được ghim |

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

B L437–445,455–456,488–515,522–523 và C3T §20 là locator vật lý. Đường diễn giải J0 tại §14 đi qua endpoint và usage. Chiều sử dụng nghiệp vụ không khai báo thêm FK.

<a id="s09"></a>

## 9. DQ and Normalization

### 9.1. DQ Processing Register

Mỗi dòng có điều kiện đạt và lỗi theo thứ tự. Khi đạt, owner chuyển đúng grain cho bước kế tiếp sau khi kiểm các dependency còn lại. Khi lỗi, giữ 35 cùng locator, tác động, owner và hành động của dòng. Không có thang severity chung được duyệt cho 16 subcheck. Giữ ảnh hưởng theo DQ L27–37 và PL L859, tách tác động lên trường, Unit, chỉ tiêu, kỳ và integrity. P17 đối tập bắt buộc. Mã F ở đây theo §18. Dấu +/− áp vào phán định DQ lịch sử theo C1R L463–478.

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

Có 16 nghĩa vụ nhánh đạt và 16 nghĩa vụ nhánh lỗi tối thiểu trên 11 nhóm, 16 subcheck. Đối DQ với RTM L239–254 và B L918–933. Trong 47 ca lịch sử, cột DQ có 23 PASS và 24 FAIL, cột Verification có 47 PASS. DQ FAIL trong ca âm vẫn có thể là Verification PASS. V16 (DQ L138) đạt vì phân biệt ghi thừa F12 DUP_TRUE với F13 hai sự kiện còn M_MULTI. V40 có hai vị trí. V41 đạt khi alias u/7 xác nhận cùng site, q không có mã vẫn thuộc Review. V42 lỗi ở x,u có mã mà thiếu primary, không tạo mã cho q. Xem DQ L296–298 và §18.

| Nhóm | Site/endpoint truy vết | Điều kiện đánh giá lại |
| --- | --- | --- |
| DQ01 | SLOT, RECEIPT, CLAIM | Thay declaration, receipt hoặc claim |
| DQ02 | RAW và projection | Thay parser/contract hoặc bản giao |
| DQ03 | CLAIM, FINANCIAL_ITEM, DIMENSION | Thay lời hoặc hiệu lực theo purpose |
| DQ04 | ORIGINAL, CANDIDATE, FINANCIAL_ITEM | Thay G/L/X hoặc item identity |
| DQ05 | CANDIDATE, UNIT | Thay H, membership hoặc phân bổ |
| DQ06 | RAW, DIMENSION, PAIR_QUANTITY | Thay M hoặc trường diễn giải |
| DQ07 | CLAIM và selector sử dụng | Thay authority, operation, T |
| DQ08 | RAW, DIMENSION, PAIR_QUANTITY | Thay event, zone, precision |
| DQ09 | SNAPSHOT, SLOT, METRIC | Thay coverage, scope hoặc kỳ |
| DQ10 | SNAPSHOT, UNIT, CONTRIBUTION | Thay version, predecessor hoặc overlap proof |
| DQ11 | SITE, REASON_POSITION, endpoint từng kết quả | Thay dependency, ledger hoặc alias proof |

### 9.2. Diễn giải từng trường

| Trạng thái | Cách nhận diện | Hành vi |
| --- | --- | --- |
| Present and valid | Literal và bằng chứng đúng miền | Tạo normalized value tương ứng |
| Missing | Thiếu giá trị hoặc dữ kiện cần thiết | Giữ trạng thái thiếu và căn cứ |
| Empty literal | Ô CSV rỗng hoặc quote rỗng | Giữ cách viết, áp nghĩa thiếu của demo |
| Whitespace | Chuỗi chứa khoảng trắng | Giữ nguyên, xét miền theo trường |
| Literal NULL | Chuỗi ký tự `NULL` | Giữ literal, không tự chuyển thành missing |
| Invalid | Hiện hữu nhưng sai miền | Không tạo giá trị validated cho phép dùng đó |
| Unknown | Nghĩa hoặc hiệu lực chưa xác định | Giữ câu hỏi và dữ liệu gốc |
| Conflicting | Có evidence tác động trái nhau | Giữ mọi lời, rút phần phụ thuộc |
| Outside applicability | Đã đủ căn cứ xác định ngoài phép dùng | Không đưa vào mẫu áp dụng |
| Verified zero | Zero có đủ chứng từ | Giá trị 0 hợp lệ trong đúng miền |

| Field | Raw / FM | Điều kiện diễn giải | Normalized representation / model | Khi thiếu, sai hoặc conflict |
| --- | --- | --- | --- | --- |
| transaction_id I/P | I/P-001, A01/A03 | Literal và chứng từ G phù hợp | 08.literal,21.source_key,25.o | Không tự xác nhận Original |
| reference_id I/P | I/P-002, A02/A04 | Có giá trị, H đúng, so nguyên văn | 08.literal,25/24/34 | M_REF hoặc M_KEY khi đủ trigger |
| amount I/P | I/P-003, B01/B03 | Đúng miền VND và giá trị | 25.amount M2 | Giữ raw, money_state, A_VALUE khi đúng trigger thiếu hoặc sai |
| currency I/P | I/P-004, B02/B04 | Currency và đơn vị được xác minh | 25.currency, basis, direction | Hoãn phép so hoặc xác định ngoài miền |
| status I/P | I/P-005, D01/D02 | Mapping theo nguồn/event/version/T | 25.status_norm/status_map/status_state | UNKNOWN, giữ evidence |
| transaction_time I/P | I/P-006, C01/C02 | Lịch, semantics, offset, precision | 25.instant, business_date, time_state | Không tạo Δt chưa đủ căn cứ |

Ô trống kể cả quote rỗng là missing. Khoảng trắng, chuỗi NULL, số 0, ô thiếu do cấu trúc và vắng cả nguồn được giữ riêng. So mã nguyên văn Unicode bằng BINARY, giữ 0012 khác 12 và không tự case-fold. Chỉ tạo giá trị normalized đã chứng minh. Khi thất bại giữ raw, state và nguyên nhân, không điền thay.

<a id="s10"></a>

## 10. Original Identity and Duplicate

P07 xử lý theo phía, namespace và source_key trong K. P08 dùng bằng chứng DEC-006 để quyết định tư cách tính chung. Một lần API trình lại, một lần giao thật và một giao dịch kinh tế là ba grain khác nhau. C2O §14, BR-A-03–05, B §§8–9.

| Evidence | Nội dung xác nhận | Điều không được suy |
| --- | --- | --- |
| H | Hệ mã chung và phạm vi sử dụng reference | Cùng chuỗi tự động liên kết |
| G | Ghi nhận nguồn gốc được định danh | Cùng transaction_id ở mọi export |
| L | Quan hệ lần xuất hiện với gốc và integrity | Cùng G tự động nguyên vẹn |
| X | Sự kiện, ghi thừa hoặc sự kiện độc lập | Có X tự động giải quyết Matching |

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

Chỉ tính chung Candidate khi đã xác nhận cùng gốc, nguyên vẹn và hết tranh chấp danh tính. Tại DQ-04.1, V14 xác nhận nguyên vẹn, V15 đổi nội dung nên giữ nhóm và hoãn tổng đại diện, V16 kiểm X cho từng sự kiện (C1R L296). Hai export giống byte vẫn có thể là hai lần giao. Giữ toàn bộ occurrence, chỉ tái sử dụng revision đúng binding. Cùng gốc đã chứng minh nhưng đổi nội dung thì giữ các bản, ghi khác biệt và giữ mở giá trị bị tranh chấp. Không chọn đầu, cuối, thuận lợi hay trung bình. Claim đến muộn áp §8, phát sinh assessment riêng khi được yêu cầu.

<a id="s11"></a>

## 11. Candidate, Matching and Unit

### 11.1. Phân hoạch và R05/R06

R gồm mọi record biết biên thuộc các projection đã ghim. G gồm record đã gán Candidate, U gồm record chưa gán. Tại TX3, R = G ⊔ U, G ∩ U = ∅ và mỗi v trong R có đúng một 25(s,v). C2 kiểm hướng ngược từ Candidate về occurrence. C4 đối ledger độc lập theo §7.

| Loại vị trí | 08 | 45 | 25 | Candidate |
| --- | --- | --- | --- | --- |
| Header | Có | Có ở root | Không | Không |
| Record hợp lệ | Có | Có | Đúng một tại chốt | Theo assignment |
| Record literal lỗi | Có | Có | Đúng một tại chốt | Có thể gán khi độc lập đủ căn cứ |
| Record chưa gán | Có | Có | Đúng một tại chốt | Không |
| Opaque region | Có | Có | Không | Không |
| Sub-position cần rà riêng | Có | Có theo contract | Kế thừa record | Không tạo thêm Candidate |

| Quan hệ | Draft | Committed |
| --- | --- | --- |
| Occurrence → Candidate | 0..1 | 0..1 |
| Candidate → Occurrence | 0..n | 1..n cùng phía |
| Candidate → Unit | 0..1 | Đúng 1 |
| Unit → Candidate | 0..n | Theo loại Unit và bằng chứng membership |
| Scope Unit → Candidate | Có thể rỗng | Có thể rỗng khi đủ căn cứ riêng |

Mọi row draft đã tồn tại đều chịu PK, FK, UNIQUE, CHECK, NOT NULL và typed shape áp dụng. C4 kiểm completeness khi chốt. Với raw hold, giữ 25.k chưa gán, **25.raw_review.owner** cạnh **assignment_reason** theo điều kiện B. Bảng 45 giữ disposition, locator, reason, impact và owner cho từng vị trí cần giải trình. Định nghĩa vật lý và nullability theo B, không thêm cột. Hold không tự sinh Unit.

### 11.2. P09 theo DEC-002

1. Lấy toàn bộ Candidate thuộc K và s.
2. Kiểm phạm vi và H. Hai reference_id phải có giá trị và bằng nhau nguyên văn theo hệ mã chung đã xác minh.
3. Giữ các quan hệ cạnh tranh có căn cứ về reference, gốc, sự kiện hoặc phân bổ.
4. Xác minh các bằng chứng làm giảm hoặc giải quyết cạnh tranh.
5. Chỉ lập cặp sau khi xử lý identity và Duplicate theo DEC-006, còn đúng một Candidate đủ tư cách mỗi phía, không còn cạnh tranh hoặc mâu thuẫn ảnh hưởng liên kết.
6. Dành riêng hai Candidate đó cho cặp đã xác nhận.
7. Trên phần còn lại, hợp các nhóm thực sự cạnh tranh có chung Candidate thành nhóm liên thông.
8. Candidate chưa có quan hệ cạnh tranh thuộc Unit đơn lẻ.
9. Tạo Scope Unit riêng khi có `22.business_object` và căn cứ độc lập.
10. Đối phân hoạch hai chiều.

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

Đối hợp rời tập member của mọi Unit với toàn bộ Candidate. Không ghép theo amount, thời gian gần, thứ tự dòng, so khớp gần đúng hay chỉ vì transaction_id trùng. Scope Unit có 22 và claim độc lập có thể không có Candidate. Một record chưa rõ phân bổ không đủ để tạo scope object.

**SC-19a/v1** theo PACK L399–407 có R={I/2,P/2}, G={P/2}, U={I/2}. P/2 → CP2 → UP. I/2 do chủ I rà lô và BA xét lại khi có bằng chứng. Chỉ UP có DT04, M_NO_I trong phần đã rà. Có 2/2 file và 1/2 occurrence đã gán. P gross 100000 VND quan sát đủ, literal I/2 giữ riêng. Không có cặp, tỷ lệ coverage cặp chưa xác định. B=0/1 trên phần đã rà, hoãn toàn kỳ.

<a id="s12"></a>

## 12. Six-Dimension Assessment

### 12.1. Assessment Register

P10 diễn giải giá trị tại nguồn. P11 do C3 xác nhận từng chiều của Unit theo cùng K/s. Cần disposition của sáu chiều kể cả chưa đủ căn cứ hoặc ngoài miền trước P12. Dùng hai bảng nối bằng tên chiều, số cột tương ứng PL §15.1.

| Chiều | 1. Applicability | 2. Eligibility | 3. Evidence | 4. Input grain | 5. Xử lý | 6. Kết quả | 7. Thiếu, sai, conflict |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Matching | Candidate-bearing Unit và phạm vi liên quan | H, tư cách và không cạnh tranh khi ghép | H, reference, G/L/X khi ảnh hưởng, tập Candidate | Candidate set trong s | Phân hoạch §11 | Pair hợp lệ, single, open group hoặc chưa đủ căn cứ | Không ép cặp, scope-only có thể NA |
| Duplicate | Occurrence và nhóm có thể liên quan | Đủ chứng minh theo loại nhận định | G,L,X, raw version, từng occurrence | Occurrence/gốc/sự kiện | Resolve G/L/X §10 | Nguyên vẹn, thay đổi, trùng thật, độc lập, nghi vấn | Giữ giả thuyết, thiếu identity |
| Source Status | Diễn giải từng phía và so trên cặp hợp lệ | Kmap tại T, B khi so | Raw, S-I/S-P, B khi cần, T, event | Field phía và cặp | MAP-D rồi ma trận §16 | Normalized status và compatibility | UNKNOWN, conflict, NA ở phép so không có cặp |
| Amount | Cặp hợp lệ, cùng sự kiện và miền trực tiếp | Đủ miền trực tiếp §13 | Hai amount, M, currency, unit, direction, basis | Hai trị số của cặp | I − P và độ lớn | Δ, d, bằng hoặc lệch | Missing, invalid, basis unresolved hoặc outside |
| Fee/Adjustment | Giao dịch có mô hình cần cầu nối | Đủ từng phần §14 | G,N,M,F,J, từng economic item và claim | Khoản và cặp | G − Fee + J rồi trừ N | Expected Net, r và classification | Thiếu, conflict, NA khi so trực tiếp |
| Timing | Cặp 1:1, cùng sự kiện thanh toán | Cùng event, zone và precision §15 | Timestamp, M, source convention, zone, precision | Mốc từng phía, cặp | UTC P − I | Δt và trong/ngoài ngưỡng | Thiếu dữ kiện, conflict hoặc NA |

| Chiều | 8. Dependency | 9. Reason và vị trí | 10. Outcome | 11. KPI | 12. Lineage | 13. Phương pháp |
| --- | --- | --- | --- | --- | --- | --- |
| Matching | P07–09 | M_REF, M_NO_I/P, M_KEY, M_MULTI, raw/group | Thiếu liên kết thường dẫn DT04, vẫn giữ X độc lập | KPI01–08, miền cặp | AP02–05 | Lần competition WT02–05 |
| Duplicate | Identity và relationship có căn cứ | DUP_TRUE/SUSPECT/CHANGED, occurrence/group | DUP_TRUE có thể làm basis X, nghi vấn giữ mở | KPI01/03/07/08 | G/L/X→25/26 | Đối cùng gốc và khác event WT04–05 |
| Source Status | Event và status proof | S_DIFF, S_NONFINAL, S_UNKNOWN, field/cặp | S_DIFF và FAILED cuối đủ căn cứ có thể tạo X | KPI01–07 | 25→26→29 | Lần hai phía theo T WT11 |
| Amount | Cặp và miền tiền | A_VALUE ở dòng, A_BASIS/A_DIFF ở cặp | A_DIFF đủ điều kiện tạo X | KPI08/09/13 | 08→25→27 | So signed và độ lớn WT06 |
| Fee/Adjustment | Mô hình và chứng từ từng khoản | F_PART, F_UNEXP, F_MISSING, E_CONFLICT | F_PART/F_UNEXP có thể tạo X, full cần xét DT05 | KPI08/10/11/13 | AP09 | So khoản, J0 và cause WT07–09 |
| Timing | Cặp, event và trục thời gian | T_DATA, T_OUT, mốc hoặc cặp | T_OUT đủ điều kiện tạo X | KPI12/13 | 25→27→26 | Lần hai biên UTC WT09–10 |

### 12.2. Độc lập của từng kết luận

26 giữ applicability, state, result, basis_role và rule_key. 34 chỉ ghi input thực dùng cho từng thuộc tính. Không lấy cả 37 input FM-D-04 làm điều kiện đồng thời. Scope chưa rõ vẫn giữ observation. Status chưa xác nhận vẫn cho phép kết luận Duplicate đủ căn cứ. Thiếu cặp vẫn giữ raw, trạng thái một phía, DQ và Duplicate đã xác minh. Thiếu F không làm mất J, thiếu zone không xóa sai lệch tiền. Conflict chỉ rút kết luận dùng phần bị tranh chấp. Kiểm chiều ngược từ 26,27 về selector của 25/28 và claim trên 34. Khi chạy lại bỏ một căn cứ, xác định lại phần phụ thuộc, kể cả DT, Reason và KPI. Giới hạn đó thuộc L1 của C3.

<a id="s13"></a>

## 13. Exact Amount Assessment

### 13.1. Điều kiện so trực tiếp

BR-B-01 L170–172 và DEC-003 yêu cầu đồng thời các điều kiện sau.

1. Cặp 1:1 hợp lệ.
2. Cùng sự kiện giao dịch.
3. Giá trị tiền hợp lệ.
4. Cùng tiền tệ VND trong miền đo.
5. Cùng đơn vị.
6. Cùng chiều được xác nhận.
7. Cùng cơ sở gross hoặc net có chứng từ.
8. Authority và hiệu lực phù hợp.
9. Không còn conflict ảnh hưởng.

C3 lưu **Δ = I − P**, d = abs(Δ), tolerance 0 VND. Phép so chỉ đạt khi d = 0.

| Điều kiện | Output |
| --- | --- |
| Đủ căn cứ và Δ = 0 | Exact match về chiều Amount |
| Đủ căn cứ và Δ ≠ 0 | A_DIFF, ghi signed và absolute |
| Hai số bằng nhau, thiếu basis | Chưa xác định phép so |
| Gross/Net cần cầu nối | Δ trực tiếp ngoài miền khi đã xác nhận mô hình |
| Amount sai hoặc thiếu | Giữ A_VALUE ở vị trí phù hợp, không tính Δ |
| Currency khác đã xác nhận | Ngoài miền Δ trực tiếp, giữ A_BASIS khi đúng điều kiện |
| Chưa có cặp | Phép so cấp cặp NA |

### 13.2. Chuỗi xử lý M2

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

Theo B L581–594, dùng canonical integer TEXT, bind và đọc bằng chuỗi, cộng/so/sắp theo số nguyên chính xác. Tránh REAL, ép kiểu, so từ điển và trần 64 bit. Đối chứng C có 9223372036854775808 + 9223372036854775809 = 18446744073709551617. Literal 10O000 invalid, không đổi O thành 0. Chứng minh round-trip thuộc runtime.

PACK L347 SC-06 có +1 và −1 VND. Tổng signed 0, tổng absolute 2 và vẫn có hai lệch. KPI-09 không được triệt tiêu ngoại lệ.

<a id="s14"></a>

## 14. Fee and Adjustment Assessment

### 14.1. Cầu nối theo DEC-004

Áp dụng riêng cho chiều thu có mô hình được chứng từ xác nhận (BR L222–227,240–244 và C1R L616–650). M xác nhận cùng sự kiện, giao dịch, đơn vị VND, chiều thu, Gross (G) trước phí và Actual Net (N) thực nhận. Verified Fee là khoản phí khấu trừ không âm có chứng từ F. J có dấu dương khi tăng net và âm khi giảm net. Mỗi khoản cần chứng từ chỉ rõ giao dịch, số tiền, đơn vị, đồng tiền, ý nghĩa, chiều và quan hệ với gross/net. Không khấu trừ lại phí đã phản ánh trong N. F0 và J0 đều cần xác nhận không phát sinh ở đúng grain. C3 đối từng khoản theo U28(s,txn_ref,item_ns,item_ref), purpose, hiệu lực, availability và toàn bộ claim hợp lệ ở T. Hai lời cùng khoản dùng một identity. Hai khoản bằng nhau vẫn giữ riêng. Chỉ xác nhận phép tính trên cặp hợp lệ với đủ căn cứ cho phần đang xét và không còn conflict ảnh hưởng phần đó.

**Expected Net = Gross − Verified Fee + Signed Adjustment**. **residual = Expected Net − Actual Net**. Lưu r có dấu và abs(r) riêng theo M2. Không suy Fee từ G−N. Không mặc định J=0. Fee và adjustment giữ tính độc lập về bằng chứng, coverage và publication.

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

Phần giải thích vượt khoảng cách hoặc trái chiều chưa được chứng minh phải chuyển rà và ghi điểm mâu thuẫn. Khi chứng từ thay đổi, rút phần tranh chấp khỏi số đã xác nhận, giữ phần độc lập và đánh giá lại trong phiên bản được phép. Không tự đặt thứ tự ưu tiên giữa bốn mức giải thích.

| Trạng thái | Nghĩa vụ xử lý |
| --- | --- |
| Residual đã xác nhận | Có đủ căn cứ cho các thành phần và số dư được báo, giữ dấu và lineage |
| Phần dư sau khi giải thích một phần | Ghi rõ phần đã chứng minh và phần còn phải giải thích. Chỉ cộng phần dư có đủ căn cứ riêng |
| Residual giả thiết | Giữ như thông tin phục vụ rà soát, không đưa vào tổng residual đã xác nhận |
| Residual chưa đủ điều kiện tính | Giữ trạng thái thiếu hoặc tranh chấp và nguyên nhân. Không gán 0 |
| Phép cầu nối ngoài miền | Ghi outside theo applicability, không phát sinh residual giả |

| Evidence | Dữ kiện | Kết quả kế thừa |
| --- | --- | --- |
| UAT-B06 | G=500000, N=495000, F=3000, J=0 | r=2000, PARTIALLY_EXPLAINED, F_PART |
| UAT-B22 | G=500000, N=495000, F=0, J=0 có xác nhận | r=5000, UNEXPLAINED, F_UNEXP |
| UAT-B26 | Hai lời xung đột cùng khoản | INSUFFICIENT_EVIDENCE dù một giả thiết cho r=0 |
| SC-08a | Hai phiếu cùng khoản Fee 5000, J0 có căn cứ | Một khoản, r=0, FULLY_EXPLAINED |
| SC-08b | Hai giả thiết residual 0/2000 | Chưa có r xác nhận |
| SC-08c | Fee tranh chấp, Timing ngoài ngưỡng | X do Timing, primary E_CONFLICT |
| SC-08d | Fee độc lập 1000, J tranh chấp | Giữ Fee, r giả thiết +200/−200, r chính thức mở |

UAT-B06, UAT-B22 và UAT-B26 ở bảng trên dẫn ca lịch sử tại UAT L299,315,325–327. Chỉ các dòng SC có đối chứng frozen đúng phạm vi tại PACK L351–354. Trường hợp cùng cơ sở và không cần cầu nối nằm ngoài miền của phép đánh giá này.

### 14.2. Đường chứng minh J0

Theo C3T §§20.4–8, lấy claim có thẩm quyền cho đúng transaction, phần lời, purpose và T từ 17 thuộc 14, đối operations 13 đã ghim tại 42 nếu có. FK vật lý tại §8.2. Trong cùng s, 33 CLAIM → 34 usage có input_attr, target_attr, purpose → 33 DIMENSION → 26 Fee/Adjustment. Khi đủ, dẫn tới 27 pair quantity và 36 METRIC bằng 34. Coverage dùng 33 UNIT → 37, giữ 38 cho cause khi cần. F37.1 cho phép metric có 0..n contribution.

| Trường hợp | 28 financial_item | 37 money member | 37 coverage member | Metric |
| --- | --- | --- | --- | --- |
| J0 có chứng từ đầy đủ | Không tạo item giả | Không tạo | UNIT đủ | 0 VND phần đã xác nhận |
| Có hai adjustment +200 và −200 | Hai khoản | Hai member | Theo cặp và proof | Tổng signed 0 |
| Chưa có item, thiếu chứng từ J0 | Chưa xác định khoản | Không tạo giá trị giả | UNIT thiếu nếu trong miền | Chưa xác định |
| Adjustment ngoài miền | Không suy khoản | Không tự tạo | Outside | N/A |
| Có claim conflict | Giữ claim và descriptor hợp lệ | Không cộng giá trị chưa xác nhận | Thiếu ở phần ảnh hưởng | Hạn chế |

J0 xác nhận không phát sinh khoản trong phần đủ bằng chứng. Không tạo 28 financial_item hoặc 37 money member giả. Hai khoản triệt tiêu có hai identity. F1/F2 có tổng Fee 2000 VND và J xác nhận 0 VND. U1 còn thiếu. Coverage Fee và J mỗi loại 2/3 cặp. Không suy tổng J toàn population. Đối K10-01–10 tại §19.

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

<a id="s15"></a>

## 15. Timing Assessment

C3 kiểm DEC-005 theo từng cặp 1:1 hợp lệ tại T (BR-C-01–04, DD L140–141, CK L506). Điều kiện phải cùng thỏa mãn gồm

- Cặp 1:1 đủ điều kiện.
- Hai mốc cùng biểu thị một sự kiện thanh toán.
- Chứng từ xác nhận semantics của mốc.
- Timestamp hợp lệ theo lịch.
- Offset rõ ràng hoặc quy ước timezone nguồn được PO phê duyệt.
- Precision đủ xét cửa sổ.
- Không còn conflict ảnh hưởng.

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

T1 dùng UTC TEXT chính tắc và comparator chính xác theo thời điểm, kể cả khi số chữ số thập phân khác nhau. Không gán Asia/Ho_Chi_Minh cho mốc thiếu zone. Dùng múi giờ này lấy ngày nghiệp vụ riêng từng phía khi đủ căn cứ. Không lấy ngày trùng, giao tháng hoặc mốc quyết toán thay thời điểm thanh toán.

**Δt = P − I** trên UTC. Trong cửa sổ khi **abs(Δt) ≤ 172800 giây** tức 48 giờ liên tục, bao gồm cả hai biên, trước mọi phép làm tròn.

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

Khi chưa đủ, giữ literal, state và lý do, để trống phép tính. T_DATA gắn đúng nơi thiếu hoặc sai. T_OUT cần phép so hợp lệ đã vượt biên. KPI-12 giữ H là số cặp đủ, không biến thiếu thành elapsed 0. Đối B §12.3 và PACK SC-10/11.

<a id="s16"></a>

## 16. Source Status Assessment

Kmap gồm phía, raw nguyên văn, event, nghĩa, version hiệu lực và S-I/S-P sẵn có tại T. Áp đúng DT L7–26 cho demo. Với settled, phải có chứng từ về thanh toán, riêng quyết toán chưa đủ. Không dùng từ điển demo cho nguồn thật. Không dùng lời tại T0 thay cho trạng thái ở T1.

K trong bảng MAP-D của DT là Kmap ở đây. V có khoảng hiệu lực chứa T. N là thiếu điều kiện, conflict hoặc chưa chọn được V. Giữ raw và các phiên bản với UNKNOWN, không suy thất bại hay chọn bản mới nhất.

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

Trên cặp đủ điều kiện cùng sự kiện tại T, đọc I theo hàng và P theo cột.

| I ↓ / P → | SUCCESS | FAILED | PENDING | CANCELLED | UNKNOWN |
| --- | --- | --- | --- | --- | --- |
| SUCCESS | SS | DB | DB | DB | UN |
| FAILED | DB | FF | DB | DB | UN |
| PENDING | DB | DB | PP | DB | UN |
| CANCELLED | DB | DB | DB | CC | UN |
| UNKNOWN | UN | UN | UN | UN | UN |

| Ký hiệu | Điều kiện xử lý |
| --- | --- |
| SS | Hai SUCCESS tương thích, cho phép xét điều kiện DT05/06 |
| DB | Hai nghĩa khác nhau, chỉ xác nhận S_DIFF khi có B chứng minh không tương thích tại T |
| FF | S_NONFINAL, làm căn cứ X khi FAILED cuối cùng trong phạm vi đã xác nhận |
| PP | S_NONFINAL, còn chờ, không tự tạo ngoại lệ do quá hạn |
| CC | S_NONFINAL, giữ mở khi chưa có policy hoặc kết luận đủ căn cứ khác |
| UN | Chưa biết nghĩa hoặc hiệu lực, ghi S_UNKNOWN khi đúng trigger |

Một SS, mười hai DB, một FF, một PP, một CC và chín UN. done có thể khác nghĩa theo phía. Với DB, thiếu B do dữ kiện thì giữ mở theo DT04, thiếu chính sách thực sự xét fallback DT01 và OQ. Giữ mọi ngoại lệ độc lập. Hai raw giống nhau không tự xác nhận tương thích.

<a id="s17"></a>

## 17. Decision Table and Outcome

### 17.1. Decision Coverage Register

P12 đọc disposition của đủ sáu chiều. Trong cùng s,u, chọn bước đầu thỏa theo thứ tự **DT02 → DT01(scope) → DT03 → DT01(fallback) → DT04 → DT05 → DT06**. Một 29 lưu outcome và basis với đủ input trên 34. Không rút gọn basis thành primary.

| Step | DT | Trigger và precondition | Exclusion | Outcome / basis | Quan sát và tác động |
| --- | --- | --- | --- | --- | --- |
| 1 | DT-D-02 | Có chứng từ xác nhận ngoài DEC-001 | Scope chưa rõ | OUT_OF_SCOPE, chứng từ phạm vi | Giữ raw và căn cứ, tách O |
| 2 | DT-D-01 | Scope UNKNOWN | Đã xác nhận I hoặc O | INCONCLUSIVE, câu hỏi phạm vi | Giữ dấu hiệu độc lập, Uq |
| 3 | DT-D-03 | Trong phạm vi, có ít nhất một ngoại lệ đủ căn cứ còn hiệu lực | Chỉ có nghi vấn hoặc dấu hiệu đã bị rút | EXCEPTION, toàn bộ căn cứ X còn hiệu lực trong một basis | Giữ xung đột và thiếu khác, X |
| 4 | DT-D-01 | Trong phạm vi, không có X độc lập, logic tự phủ định hoặc model/policy thực sự chưa bao phủ, kể cả khi không còn nhánh đủ điều kiện | Thiếu dữ kiện đã có nhánh 04 | INCONCLUSIVE, model gap | Ghi MODEL_GAP khi đúng trigger, trình PO |
| 5 | DT-D-04 | Trong phạm vi, có thiếu, nghi vấn hoặc chờ đã mô hình hóa | Còn X hợp lệ hoặc gap cần step 4 | INCONCLUSIVE, dependency chưa đủ | Uᵢ, chuyển rà |
| 6 | DT-D-05 | Trong phạm vi, sạch, cần cầu nối hợp lệ và FULLY_EXPLAINED | Thiếu một điều kiện sạch hoặc không cần cầu nối | EXPLAINED, chứng từ gross/net, Fee/J và r | F, giữ proof |
| 7 | DT-D-06 | Trong phạm vi, sạch, so trực tiếp cùng cơ sở d=0 | Cần cầu nối hoặc thiếu điều kiện sạch | RECONCILED, cặp, tiền, status, timing | S |

Điều kiện sạch của hai bước cuối theo DT và C2O §22.3 gồm

- Pair hợp lệ.
- Duplicate đã giải quyết.
- Hai SUCCESS tương thích cho cùng sự kiện tại T.
- Timing đủ căn cứ và trong ngưỡng.
- Evidence đầy đủ theo applicability.
- Không còn vấn đề ảnh hưởng kết luận.

| DT | Điều kiện |
| --- | --- |
| DT-D-05 | Cần cầu nối, gross/net đúng mô hình, FULLY_EXPLAINED và r=0, gồm cả trường hợp Fee và J bù nhau |
| DT-D-06 | So trực tiếp cùng cơ sở, d=0, Fee không áp dụng cho phép so |

FULLY_EXPLAINED chỉ xác nhận một chiều. EXPLAINED đòi đủ điều kiện toàn Unit của DT05. Hai khoản bù nhau vẫn cần cầu nối theo mô hình. Khi không thể biểu diễn đầy đủ và nhất quán một quyết định thì chặn seal. Model gap thực sự chuyển BA/PO.

### 17.2. DG04 · Từ identity tới kết luận

```text
P07 G/L/X/H → chưa đủ gán → raw hold, locator, owner và 45
  └ đủ gán → P08 partition → P09 H và competition → pair / single / group / scope
  ├ lỗi phân hoạch → F6
  └ P10–11 → Matching, Duplicate, Source Status, Amount, Fee/Adjustment, Timing
       P12 xét đủ sáu disposition kể cả NA và mở
       ngoài → 02 O | scope chưa rõ → 01 Uq
       trong → 03 X nếu đủ → nếu không, xét 01 gap rồi 04 chờ
       sạch → 05 F khi cầu nối đủ | 06 S khi so trực tiếp đạt
P13 → mọi signal hợp lệ → mã và site → câu hỏi rà → J10 hoặc F6 nếu generation sai
```

DG04 theo C2O L2821–2864, giữ eligibility §§10–16. Không lấy nghi vấn làm X. Khi conflict làm mất một căn cứ, kiểm lại toàn bộ X còn độc lập trước khi chuyển fallback.

<a id="s18"></a>

## 18. Exception and Review Processing

### 18.1. Reason và review

P13 theo BR-D-04, DT L76–98. X chỉ có thể là basis DT03 khi trigger còn hiệu lực trong scope. U giải thích phần thiếu/chờ, G chỉ gap logic, OBS giữ quan sát. Mỗi mã áp dụng đều vào xếp hạng và KPI-07 theo đúng population. Cột cuối cho biết ai cần làm rõ căn cứ nào.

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

| Tier | Nhóm |
| --- | --- |
| 1 | Matching |
| 2 | Duplicate |
| 3 | Conflicting Evidence |
| 4 | Source Status |
| 5 | Amount & Fees |
| 6 | Timing ngoài ngưỡng |
| 7 | Missing Information |
| 8 | MODEL_GAP |

1. Đưa mỗi signal hợp lệ về đúng Unit và đúng site.
2. Resolve token canonical của site qua APP2.
3. Giữ mọi citation hợp lệ trong các cạnh lineage.
4. Dùng một `30` cho mỗi `(s,u,code)`.
5. Dùng một `32` cho mỗi `(s,u,code,l)`.
6. Chọn primary theo tier tăng dần, sau đó ASCII tăng dần.
7. Các mã còn lại là additional.
8. Giữ câu hỏi rà riêng nếu không có Reason hợp lệ.

| Đối tượng | Canonical identity theo B §9 |
| --- | --- |
| Raw site | RAW(v) của projection đúng |
| Evidence item site | ITEM(ei,subpath) |
| Claim site | CLAIM(c,part/subpath) |
| Assessment site | DIM(u,dim,path) |
| Missing source | SLOT(m,slot,path) |
| Context dependency | Tuple typed phù hợp của Unit, dimension, slot hoặc snapshot |

S/F/O giữ trace và basis. Phiếu rà raw chưa gán không tạo thêm Unit. Tier không đại diện severity. 31 giữ site_token. C4 chỉ resolve alias khi chứng minh cùng vị trí typed. Giữ mọi citation trên 34. Nếu chưa thể xác nhận tập site thì hạn chế V(c). Khi Unit không có mã, giữ trong tập rà với câu hỏi ở 41. Khi đã có mã hợp lệ mà draft thiếu primary, chặn chốt. Phân biệt Confirmed Exceptions với Review Population tại §19.

### 18.2. Đối chứng basis, mã và site

SC-08c theo PACK L353 và DT L112

| Thuộc tính | Kết quả thiết kế phải bảo toàn |
| --- | --- |
| Fee | Chưa phân xử conflict |
| Residual | Chưa xác nhận |
| Timing | +172801 giây, đủ căn cứ độc lập |
| Outcome | EXCEPTION |
| DT | DT-D-03 |
| Outcome basis | Timing |
| Primary | E_CONFLICT |
| Additional | T_OUT |

SC-13 theo PACK và CF-004C-02

| Đại lượng | Giá trị kế thừa |
| --- | --- |
| Unit | 1 |
| Primary | M_MULTI |
| Additional | A_VALUE |
| A_VALUE code | 1 |
| A_VALUE sites | P/2, P/3 |
| P(A_VALUE) | 0 |
| A(A_VALUE) | 1 |
| V(A_VALUE) | 2 |

SC-14a (PACK L372) có Confirmed 1 Unit/1 primary/0 thiếu/ΣA=3 và Review 3/2/1/4. u/7 lặp là cùng site nên V(F_MISSING)=1. SC-14b (L373) có năm quan hệ mã–Unit, u có F_MISSING và T_DATA. Mutation sau khóa làm thiếu primary ở x,u. Thiếu 3 trước rà, còn 1 do q sau phục hồi, không thêm mã cho q. Không áp mutation vào expected gốc.

### 18.3. Exception and Failure Matrix

| Mã | Loại | Giới hạn | Owner và điều kiện tiếp tục |
| --- | --- | --- | --- |
| F1 | Intake chưa xác minh | Giữ gói và byte đã nhận, chưa xác nhận receipt | C1/C4 tra IR và proof |
| F2 | DQ issue | Giữ locator, giới hạn phần diễn giải bị ảnh hưởng | C1/C2/C3 kiểm lại theo revision hoặc lời mới |
| F3 | Evidence gap/conflict | Giữ từng claim, hoãn kết luận phụ thuộc | C2/C3 xác minh lại từng claim |
| F4 | Business exception | Áp DT và chuyển rà, giữ kết luận độc lập | C3 và CV rà basis, lập version mới nếu cần |
| F5 | Model/authority gap | Giữ mở và trình PO khi cần quy tắc mới | BA/PO quyết định trước khi mở rộng |
| F6 | Technical integrity failure | C4 chặn chốt, giữ attempt và bản committed trước | C4 phục hồi theo §23 và đối TX lại |
| F7 | Measure restriction | Hoãn chỉ tiêu hoặc phần giá trị không đủ căn cứ | C5 đối member và căn cứ còn thiếu |
| F8 | Period restriction | Chỉ trình phần quan sát phù hợp | C5 kiểm lại scope, kỳ và coverage |
| F9 | Binding/recovery conflict | Từ chối ghi tiếp đến khi chứng minh được quyền và identity | C4 kiểm binding, writer và durable state |

<a id="s19"></a>

## 19. KPI and Contribution

### 19.1. Contribution Register

C5 tại P14–16 theo DEC-007 Option B, BR-E, KPI, B §17, C2R §§6–8. Trong K/s, Ω phân rời thành I trong scope, Q chưa rõ, O ngoài. Ở đây I là tập Unit. Nᵢ=S+F+X+Uᵢ, NΩ=Nᵢ+Uq+O khi dùng số đếm. S, F, X, U chỉ RECONCILED, EXPLAINED, EXCEPTION, INCONCLUSIVE. Confirmed=X, Review=X∪Uᵢ∪Uq. Không lấy số raw hay số cặp thay số Unit.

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

| Measure | Member endpoint | Đối tập |
| --- | --- | --- |
| KPI01–06 | UNIT hoặc OUTCOME phù hợp định nghĩa | Distinct u trong s |
| KPI07 primary | REASON có role primary hoặc UNIT theo phép đếm | Mỗi Unit tối đa một primary |
| KPI07 any | REASON | PK30 theo u,code |
| KPI07 site | REASON_POSITION | PK32 theo u,code,l |
| KPI08 observed | ORIGINAL hoặc RAW đủ proof, UNIT cho measure cặp | Một đại diện mỗi ghi nhận nguồn hoặc mỗi cặp theo nhãn |
| KPI08 verified | Cùng grain đã định và đủ tư cách verified | Không dùng occurrence chưa đủ đại diện |
| KPI09 | UNIT loại pair hoặc PAIR_QUANTITY theo measure | Một cặp cho đúng quantity |
| KPI10 money | FINANCIAL_ITEM | U28 và PK37 |
| KPI10 coverage | UNIT loại pair áp dụng | Một cặp mỗi measure coverage |
| KPI11 | Cặp/PAIR_QUANTITY | Không nhân theo claim |
| KPI12 | Cặp/PAIR_QUANTITY | Không nhân theo số mốc evidence |
| KPI13 | Member của population đo cụ thể | Không gộp các grain khác nhau |

Trên 37, in_num và in_den lưu tư cách theo đúng tử và mẫu, một member có thể có cả hai. Với KPI-12, L là tập cặp liên kết hợp lệ trong phạm vi đo. Phân hoạch L theo trong, ngoài ngưỡng và thiếu. H chỉ gồm hai nhóm so được. Với KPI-11, giữ riêng FULLY_EXPLAINED, PARTIALLY_EXPLAINED, UNEXPLAINED và INSUFFICIENT_EVIDENCE. Ba tỷ lệ chính là B, X/Nᵢ và Uᵢ/Nᵢ biểu thị theo phần trăm. Kiểm tổng ba tỷ lệ bằng 100% trên phân số gốc khi mẫu dương và đủ điều kiện. Giữ phần trăm hiển thị từng tỷ lệ, không ép tổng sau làm tròn. Mỗi measure định nghĩa trước tập phải giải trình từ manifest, ledger, kết luận và căn cứ áp dụng. Phân biệt đủ, thiếu, ngoài miền và chưa xác định được population. Lần từ 36 về PK37(s,kpi,measure,h), 33 và 34 rồi đối ngược. Đòi đúng tập, đúng grain và multiplicity trước khi tính. Mỗi member thiếu chỉ một lần dù có nhiều cause 38. Không tạo member thay cho cardinality chưa biết. Hai member cùng trị số vẫn cần hai identity. Tổng đúng không cứu được membership sai. Nếu biểu diễn bắt buộc bị gãy C4 chặn chốt. Nếu căn cứ còn thiếu đã biểu diễn đúng, C5 hạn chế công bố theo §20.

### 19.2. K08 và K10

36.member_kind xác định grain logic của measure. 33.kind định loại endpoint thật. 37.h tham chiếu đúng member của s. ORIGINAL(o) hoặc RAW(v record) là hai cách đại diện có điều kiện cho một ghi nhận. Chứng minh RAW độc lập trước khi dùng. Nếu đã resolve cùng gốc, giữ RAW làm evidence và chỉ góp một lần. UNIT dùng riêng cho measure theo cặp. PK37 ngăn lặp cùng h trên (s,kpi,measure). Hai h khác nhau vẫn có thể đại diện cùng một ghi nhận qua hai loại endpoint. C5 đối alias, proof và điều kiện nghiệp vụ trước khi cộng. C4 kiểm shape và ràng buộc. Không tự mở rộng enum. Nếu miền vật lý về sau chỉ cho một kind, đối các measure thành phần đồng nhất được catalog cho phép và kiểm lại tập đại diện trước tổng hợp. Nếu thiếu biểu diễn, giữ F5/F6 và trình PO.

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

Cùng gốc có hai quan sát 100000/120000 chưa phân xử thì trình cả hai với locator. Không cộng 220000 hay chọn một giá trị verified. Theo §14, J0 được truy từ claim và assessment, giữ tách khỏi endpoint của khoản thật.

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

| Measure | Grain | Enough | Missing | Outside |
| --- | --- | --- | --- | --- |
| KPI08 observed | Ghi nhận nguồn hoặc cặp theo nhãn | Đủ căn cứ quan sát | Member đã biết thiếu điều kiện đo | Ngoài population |
| KPI08 verified | Ghi nhận nguồn hoặc cặp theo nhãn | Đủ tư cách nghiệp vụ và giá trị | Thiếu authority/value/resolution | Ngoài population |
| KPI10 Fee money | Economic Fee item | Khoản xác minh | Chỉ đếm khoản thiếu khi biết identity | Khoản ngoài miền |
| KPI10 J money | Economic J item | Khoản thực xác minh | Không suy số khoản từ số cặp | Khoản ngoài miền |
| Fee coverage | Cặp áp dụng | Đủ chứng từ Fee | Thiếu Fee | Ngoài miền Fee |
| J coverage | Cặp áp dụng | Đủ chứng từ J hoặc J0 | Thiếu xác nhận J | Ngoài miền J |
| Residual coverage | Cặp cần cầu nối | Đủ các dependency của r | Thiếu thành phần cần tính r | Ngoài miền cầu nối |

### 19.3. Đối membership trước tổng trên W

| Unit | I/P | Amount/Fees | Status/Timing | DT |
| --- | --- | --- | --- | --- |
| S1 | 2/5 | Δ=0 | SUCCESS/SUCCESS,0s | 06/S |
| S2 | 5/9 | Δ=0 | SUCCESS/SUCCESS,0s | 06/S |
| S3 | 7/2 | Δ=0 | SUCCESS/SUCCESS,0s | 06/S |
| S4 | 9/6 | Δ=0 | SUCCESS/SUCCESS,0s | 06/S |
| F1 | 3/8 | F1000,J0,r0 | SUCCESS/SUCCESS,0s | 05/F |
| F2 | 8/7 | F1000,J0,r0 | SUCCESS/SUCCESS,0s | 05/F |
| X1 | 4/3 | Δ=+5 | SUCCESS/FAILED,+172801s | 03/X |
| U1 | 6/4 | F/J/r thiếu | SUCCESS/SUCCESS,0s | 04/U |
| Q1 | 10/— | Literal invalid | Scope chưa rõ | 01/U |
| O1 | —/10 | Tổng lô | Ngoài scope | 02/O |

Theo thứ tự S_DIFF, A_DIFF, T_OUT, F_MISSING, A_VALUE, P đếm Unit mang primary, A đếm Unit có mã ở bất kỳ vai trò nào, V đếm vị trí (s,u,code,l) phân biệt. X1 có S_DIFF primary, A_DIFF và T_OUT additional. U1 có F_MISSING và Q1 có A_VALUE.

| Population | P | A | V | Tổng P/A/V |
| --- | --- | --- | --- | --- |
| Confirmed | 1,0,0,0,0 | 1,1,1,0,0 | 1,1,1,0,0 | 1/3/3 |
| Review | 1,0,0,1,1 | 1,1,1,1,1 | 1,1,1,1,1 | 3/5/5 |

| Measure | Đủ | Thiếu | Ngoài | Coverage |
| --- | --- | --- | --- | --- |
| Δ | 5 | 0 | 5 | 5/5 |
| Fee | 2 | 1 | 7 | 2/3 |
| Adjustment | 2 | 1 | 7 | 2/3 |
| Residual | 2 | 1 | 7 | 2/3 |
| Timing | 8 | 0 | 2 | 8/8 |
| Expected source receipt | 2 | 0 | 0 | 2/2 |

I gross 8/8 đạt 800005 VND, P gross 5/5 đạt 500000 VND, P actual net 3/3 đạt 297500 VND. Giữ từng miền và nhãn observed/verified. Không cộng Δ và r thành tổn thất. Timing có ΣΔt = Σabs(Δt) = 172801 giây, H=8, mean 21600,125 giây, max abs 172801 giây. H=0 giữ count, chưa tính mean và max. File coverage, assignment coverage và coverage theo measure có mẫu riêng.

<a id="s20"></a>

## 20. Coverage, Publication and Outputs

### 20.1. DG08 · Kiểm soát công bố

```text
C3 P11–13 L1 giữ kết luận còn thiếu → J10 → C4 → J11 cùng generation
C5 P14 đối expected / received và population, phản ánh L1
  ├ K08 ORIGINAL hoặc RAW duy nhất, UNIT cho measure cặp
  └ K10 FINANCIAL_ITEM thật | J0 qua claim | coverage UNIT
P15 eligibility và contribution → P16 coverage
  ├ L2 hoãn measure phụ thuộc | L3 hoãn toàn kỳ
  └ Ghi phần cho phép, reason và version → J12
C4 P17 TX3/TX4 → lỗi kỹ thuật giữ s trước | commit đúng s
C6 P18–19 theo J13–15 → Results / Exception / Trace / Summary kèm restriction
```

Theo A L215, C3T §19.5 và C2R §14.9, C3 giữ mở từng kết luận L1 của Unit, chiều, khoản, J0. C5 phản ánh L1 và quyết định eligibility contribution, coverage, aggregation, L2/L3. C4 là writer duy nhất, chặn commit khi sai binding hoặc generation. C6 chỉ trình/xuất đúng bản. Một snapshot hợp lệ kỹ thuật vẫn có thể bị hạn chế công bố.

| Mức | Điều kiện | Hành vi và điều kiện mở lại |
| --- | --- | --- |
| L1 · C3 | Thiếu M, J, hiệu lực hay event | Giữ mở kết luận phụ thuộc, tiếp tục phần đã đủ. Xét lại khi có căn cứ đúng T |
| L2 · C5 | Thiếu tập member, coverage hoặc quyền ở một measure | Giữ nhãn phần quan sát/đã xác minh, hoãn giá trị đầy đủ. Đối lại measure và cause |
| L3 · C5 | Thiếu nguồn hoặc không chứng minh đủ scope/kỳ | Hoãn công bố toàn kỳ. Kiểm lại inventory và phân hoạch đúng version trước khi công bố |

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

| Scenario | Hành vi bắt buộc |
| --- | --- |
| SC-15a | Đủ xác nhận kỳ rỗng, Ω=0, B=0/0 không xác định |
| SC-15b | Thiếu P, chỉ quan sát dữ liệu phù hợp, chưa công bố B toàn kỳ |
| SC-17a | Ba tỷ lệ 1/3, tổng chính xác 100%, hiển thị 33,33% mỗi tỷ lệ và tổng hiển thị 99,99% |
| SC-17b | Giữ 1/32=3,125% chính xác, hoãn giá trị hiển thị cần quy ước midpoint |

| Tình huống | C3 | C5 | C4/C6 |
| --- | --- | --- | --- |
| RAW có identity và proof đủ | Giữ interpretation thích hợp | Cho phép membership theo R01 | Kiểm typed endpoint, trình đúng nhãn |
| RAW chưa chứng minh identity | Giữ phần chưa xác nhận | Hạn chế coverage/aggregate phụ thuộc | Hiện raw và lý do |
| Fee đủ, J thiếu | Giữ Fee, r chưa đủ | Fee có thể công bố phần đủ, J và r hạn chế | Không làm mất phần độc lập |
| J0 đủ, Fee thiếu | Giữ J0, r chưa đủ | Có thể trình J0 đúng phạm vi, Fee/r hạn chế | Giữ claim J0 trong Trace |
| J tranh chấp | Rút phần J liên quan | Chỉ cộng phần đủ, giữ restriction | Không được hiển thị giả thiết như số xác nhận |
| Thiếu nguồn bắt buộc | Giữ assessment đủ điều kiện trên phần nhận | Hạn chế toàn kỳ | Chỉ xuất phần quan sát phù hợp |
| Alias RAW/ORIGINAL bị cộng kép | Không tự thay classification | Membership chưa hoàn tất | C4 chặn TX4 |

CF-004C-01 giữ phân số chính xác và OQ-F-09 OPEN. SC-16a cho phép hợp {S1,X1,U1} khi nhận diện được phần giao và version tương thích. SC-16b không chứng minh giao, SC-16c khác version hoặc chưa hòa giải chi tiết thì giữ riêng. Không cộng chéo version. Chi tiết có cùng nhãn chưa đủ proof.

### 20.2. Bốn output đồng nhất K/s

Cột consumer nêu người dùng chính. Ma trận hai vai trò tại §29. C6 hiển thị tiếng Việt, giữ nguyên văn ID, đơn vị, mốc, timezone, precision và restriction. Chọn hoặc xuất phải kiểm lại K/s, rule/config, T, phiên bản và quyền. Không dựng kết quả từ draft. Mỗi danh sách sau là tập tham chiếu theo thứ tự của output đó, dùng ở §25.

#### 20.2.1. Reconciliation Results

| Thuộc tính | Contract |
| --- | --- |
| Producer | C3 cung cấp assessment, C4 resolve view |
| Consumer | Nhân viên đối soát qua C6 |
| Grain | Một Unit trên s |
| Input | 23–29,34, scope và giới hạn |
| Availability | Committed snapshot đúng K |
| Nội dung | Unit, scope, membership, sáu chiều, tiền, Timing, status, outcome và basis |
| Unavailable | Quantity không đủ điều kiện phải giữ trạng thái tương ứng |
| Trace | AP04–06, AP08 |
| Export | Giữ các điều kiện thiếu/NA và hạn chế |

R · FLD-A-009, FLD-A-010, FLD-A-011, FLD-A-002, FLD-D-002, FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-001, FLD-D-003, FLD-D-004, FLD-D-005.

#### 20.2.2. Exception List

| Thuộc tính | Contract |
| --- | --- |
| Producer | C3 và review population của C5 |
| Consumer | Chuyên viên rà |
| Grain | Unit cần rà, có các tập Reason và site riêng |
| Input | 23,29–32,34–35,41,45 |
| Nội dung | Primary, additional, certainty, location, basis, evidence và hướng rà |
| Unavailable | Primary có thể trống khi chưa có mã hợp lệ |
| Raw hold | Phiếu rà nguồn riêng, không tạo outcome Unit giả |
| Trace | AP07,08,15 |
| Export | Giữ đúng Unit, code, site, limit và question |

E · FLD-E-002, FLD-A-009, FLD-A-002, FLD-D-008, FLD-D-009, FLD-D-006, FLD-D-007, FLD-D-005, FLD-EV-001, FLD-A-011, FLD-D-010, FLD-A-012.

#### 20.2.3. Source Traceability

| Thuộc tính | Contract |
| --- | --- |
| Producer | C1–C5 tạo căn cứ, C4 resolve |
| Consumer | Cả hai vai trò |
| Grain | Một đường truy theo nguồn, vị trí, evidence hoặc thuộc tính |
| Input | 01–17,21–35,42–45 phù hợp |
| Nội dung | Export, receipt, projection, position, Original, Candidate, Unit, claim và usage |
| Unavailable | Phía vắng dùng slot và căn cứ thiếu, không sinh raw giả |
| Trace | AP01–10,12,15 |
| Export | Giữ cả chiều xuôi/ngược, locator, selector và version |

T · FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012, FLD-A-009, FLD-A-002, FLD-D-002, FLD-D-003, FLD-D-005, FLD-EV-001.

#### 20.2.4. Business Summary

| Thuộc tính | Contract |
| --- | --- |
| Producer | C5, C4 chốt và cung cấp view |
| Consumer | Nhân viên tổng hợp, BA/PO |
| Grain | Một measure của K/s |
| Input | Scope, receipt coverage, member, contribution, cause và publication |
| Nội dung | 13 KPI, population, numerator, denominator, exact values, coverage, giới hạn |
| Unavailable | Hoãn theo từng measure hoặc toàn kỳ |
| Trace | AP10–12,16, AP08 |
| Export | Giữ phân số gốc, đơn vị, member và withholding reason |

B · FLD-EV-013, FLD-A-001, FLD-EV-014, FLD-EV-015, FLD-E-005, FLD-E-001, FLD-E-003, FLD-E-004, FLD-E-002, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013.

<a id="s21"></a>

## 21. Request, Manifest and Snapshot

### 21.1. Hai lớp binding

C4 giữ loại intent, payload hoặc input references, lựa chọn có ảnh hưởng, context và proof giao thực theo 05/06. Mỗi lần trình có event 39 và presented_binding. Cùng q khác payload đi RC01. Refresh chỉ đọc. Assessment theo B §16 cần ghim các thành phần sau.

- Scope/version và C.
- Cutoff T.
- Expected và received slots.
- Export/delivery/receipt thực có.
- Artifact, digest và projection được chọn.
- Admission hoặc lý do loại/cách ly.
- Evidence item và claim inventory.
- Claim selection, operation và phần bị tác động.
- Rule, mapping, config artifact và revision.
- Predecessor và rationale của lần đánh giá khi áp dụng.

Đối cả identity lẫn tập member thực. P04 nhận declaration. P05/TX2 xác định và ghim trước **inventory nguồn FLD-E-005**, đầu vào thứ tám của FM-A-21, rồi mới cố định FLD-A-002. Tách slot expected/received ở 40/15, receipt thực và projection được chọn ở 44(m,r,j), disposition thiếu nguồn và admission. Slot vắng không có receipt/projection giả. FM-E-21 cung cấp dữ kiện tình trạng nguồn từ khai báo và inventory có trước. P06 đối sổ. P14–16 tính coverage và publication. P17 đối lại trước seal. Không cần kết quả KPI để tạo version.

### 21.2. Danh tính và chuyển trạng thái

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

| From | Event, precondition | Authority và invariant | To / durable evidence | Visibility / failure / recovery |
| --- | --- | --- | --- | --- |
| Chưa có run | Xác nhận assessment | C4, TX2, unique K | 14–18 | Manifest sai thì chưa mở xử lý |
| Run có manifest | Bắt đầu attempt | C4 kiểm writer và t | 19, có thể 20 draft | Chỉ trạng thái kỹ thuật |
| Attempt active | C2/C3/C5 cung cấp kết quả | C4 ghi row đúng shape | Generation draft | Không công bố |
| Draft | J10–12 hoàn tất | C4 kiểm TX3/4 và quyền ghi | 20 committed cùng dấu chốt | Có thể có publication restriction |
| Draft | Lỗi kỹ thuật | C4 giữ lỗi và điểm dừng | 19 failed, draft nếu tồn tại | Bản cũ vẫn đọc được |
| Failed | Retry có bằng chứng an toàn | C4 recheck q,m,g,writer | Attempt mới | Không sửa lịch sử attempt cũ |
| Committed | Lost response/replay | C4 resolve committed theo q,g | Trả cùng s | Không tạo bản mới |
| Committed | Chứng từ hoặc phiên bản mới | C4 kiểm xác nhận và predecessor | Run/version mới | Bản lịch sử bất biến |
| Committed | Export | C4/C6 kiểm K,s,permission | Read-only result | Sai version thì từ chối |

RL01–10 ở §6 điều khiển phần intake. Các trạng thái assessment trên áp khi đã có yêu cầu lập. 02.prior_p cùng scope_root, có căn cứ, không tự tham chiếu hay tạo chu trình. 18.previous_s chỉ trỏ snapshot tiền nhiệm committed đúng mục đích và context có thể so sánh, có rationale, không đi vào draft, không tự trỏ hay tạo vòng. Giữ lịch sử membership và thao tác trên từng phần. Thay T, manifest, rule hoặc config cần assessment/version phù hợp. Không coi số attempt là business version.

<a id="s22"></a>

## 22. Transaction and Commit Consistency

### 22.1. Invariant và boundary

| Invariant | Boundary liên quan | Điều kiện phải chứng minh | Khi không đạt |
| --- | --- | --- | --- |
| TX1 — Intake | Theo loại §6 | Đủ predicate §6.3 áp dụng cho từng loại, gồm proof giao và projection khi cần, đúng authority và commit bền vững | Không báo receipt hoàn tất, giữ trạng thái/gói đã bảo toàn |
| TX2 — Manifest | Run/attempt | Scope/C/T, slot, receipt/projection, claim/change, revision, predecessor và immutable binding | Không dùng manifest lỗi cho assessment |
| TX3 — Ledger and membership | Committed snapshot | Inventory, interval, multiplicity, G/U, Candidate side, R05/R06, Unit và Scope Unit | Chặn commit |
| TX4 — Assessment and contribution | Committed snapshot | Đủ sáu chiều, một outcome/basis, Reason/site, usage, member, coverage và publication cùng s | Chặn commit |

| Boundary | Input → Output | Thành công | Failure visibility |
| --- | --- | --- | --- |
| 1 Intake | Confirmed request → custody và inventory theo loại | Xác nhận sau completion và durable commit | Không báo giao thành công khi thiếu bằng chứng |
| 2 Run/attempt | Assessment request → manifest/run/attempt | Bắt đầu generation có identity | Chỉ trạng thái kỹ thuật |
| 3 Committed snapshot | Draft và kết quả J10–12 → sealed s | TX3 và TX4 cùng đạt | Không thay committed view trước |
| 4 Read/export | Committed K/s → output | Cùng generation và quyền công bố | Không trả bản trộn hoặc draft |

C4 giữ độc quyền chung cho UI, CLI, intake và recovery. Trước mỗi ghi, kiểm authority và identity thực có. Riêng generation phải đúng (g,t,s), attempt còn active. Không chuyển quyền khi thao tác cũ còn khả năng hoàn tất. Trước seal, kiểm lại q, binding, m, ownership, attempt, unique K và kết quả committed hiện có của run trong cùng phạm vi nguyên tử. Mất quyền thì dừng. Không yêu cầu g,t,s cho intake.

### 22.2. Thứ tự dependency và tính đầy đủ

- Có snapshot generation trước các row mang s.
- Có object/Unit phù hợp trước FK đã gán.
- Có assessment, item hoặc reason trước endpoint trỏ tới đối tượng đó.
- Có site hợp lệ trước reason_position và DQ issue.
- Có `36` trước `37`.
- Có member endpoint `33` trước contribution sử dụng member đó.
- Có `37` trước endpoint loại CONTRIBUTION và cause phụ thuộc.
- Có endpoint input/target trước khi lưu 34.
- Đối đủ membership và selector tại TX3/TX4.

Draft đã ghi phải hợp lệ từng row, kể cả PK/FK/UNIQUE/CHECK và typed shape. Theo R05/R06, occurrence → Candidate 0..1 cả hai trạng thái, Candidate → occurrence từ 0..n sang 1..n cùng phía, Candidate → Unit từ 0..1 sang đúng 1. Scope Unit có thể rỗng nếu đủ căn cứ riêng. TX3 kiểm R, ledger, tập và authority. TX4 kiểm sáu chiều, DT, primary/site, J0, lineage, member không trùng representation, coverage và permission. Cả hai trên cùng generation. Không chốt riêng phần assessment hay Summary.

### 22.3. DG05 · State transition

```text
q assessment đã xác nhận → P05 TX2 → run g, manifest m → attempt t → s draft (chỉ nội bộ)
  ├ lỗi → lưu stop_at/error, không đổi committed view
  │        └ P20 an toàn → cùng g,m → t khác và s mới
  ├ chưa rõ commit → inspect trước khi retry
  └ P17 TX3 + TX4 → atomic seal → s committed, còn chịu restriction
       ├ tra / mất phản hồi → trả cùng s
       └ reassessment → run và version khác, giữ previous_s hợp lệ
```

Theo §21 và C2O L2866–2899, mỗi g có tối đa một committed s. Attempt sau phải qua lại P17, tiếp tục giữ lỗi nếu chưa chốt. Nếu t trước đã committed, không mở t khác để retry cùng run. Tồn tại kết quả cũ không cấp quyền đọc draft mới.

### 22.4. DG06 · Ranh giới nguyên tử theo C2R §14.7

```text
1 INTAKE   P02 giữ 05/39/06/01 khi có → thiếu proof → pending
           CSV có delivery → r kỹ thuật → P03 j, locator, inventory
           Phiếu / khai báo → P04 inventory đúng loại, không ép CSV
           C4 TX1 → thiếu thì chờ | chưa rõ → P20 | durable → xác nhận đúng loại
2 RUN      P05 TX2 ghim inventory FLD-E-005 trước A-002 → m,g,t,s draft
3 SNAPSHOT J08 → J09 → J10 → J11 → J12 → C4 kiểm lại quyền
           TX3 ledger + TX4 assessment và KPI cùng s → atomic seal
           lỗi → giữ s trước | thành công → committed generation
4 READ     P18 J13 → P19 J14/J15 chỉ đúng s và publication
```

Boundary đọc kiểm permission độc lập với commit. Trạng thái nhận tạm thời có thể được tra nhưng không thay xác nhận TX1. Trường hợp chưa rõ commit đi §23 trước mọi thao tác ghi tiếp.

<a id="s23"></a>

## 23. Retry, Rerun and Recovery

### 23.1. DG07 · Phân nhánh theo identity

```text
P20 → refresh ID-2 chỉ tra | double-submit ID-1 đối q và payload
  ├ intake → q/e/part/a, x/d/r/j nếu có → conflict giữ event và từ chối
  │    ├ TX1 đã commit ID-3 → trả cùng xác nhận
  │    ├ writer chưa an toàn → giữ chờ | chưa commit và đủ điều kiện → hoàn tất
  │    └ giao thật khác ID-5 → proof và d/r mới
  └ assessment → q/m/g/t/s → conflict hoặc stale → chặn ghi
       ├ đã commit ID-3 → trả đúng s, giữ restriction
       ├ lỗi giữa chừng ID-7 → giữ bản cũ → inspect → an toàn ID-4 mới retry
       └ yêu cầu đánh giá mới ID-6 → run/version mới, kiểm predecessor
```

C4 kiểm bền vững cả binding gốc, lần trình, byte/proof, delivery và kết quả hiện hữu trước khi cấp identity tiếp theo. Khi chưa biết commit, không suy thất bại từ timeout hay mất session. Chỉ retry toàn attempt khi chứng minh chưa committed, attempt cũ kết thúc an toàn, writer cũ không thể ghi và q/m/g còn phù hợp. P20 không tự đổi input hay tự retry vô hạn. A §18.4, B §24.3, C2R §§12–14.

| ID | Trigger | Binding | Chuyển và identity | Quyền đọc | Audit và nợ runtime | Bổ sung C2R |
| --- | --- | --- | --- | --- | --- | --- |
| ID-1 | Double-submit cùng thao tác | Cùng q, intent, payload, proof | Resolve request/receipt/run hiện có, giữ event | Đọc đúng trạng thái, không tạo giao thứ hai | 05/39/06, kiểm submit đồng thời | IR08/09/11, đối cả proof và delivery |
| ID-2 | Streamlit rerun, refresh, mất session | Tra binding và lịch sử bền vững | Lookup qua J06/J13, không tự tạo q ghi | Đọc status hoặc committed s | Kiểm refresh và session loss | IR13/14, cho phép tra khi chưa có run |
| ID-3 | Commit thành công, mất phản hồi | Theo loại, q và identity đã có. d/r nếu có hoặc g,t,s khi assessment | Trả cùng xác nhận intake hoặc s committed | Đọc bản đã chốt, không attempt mới | AP13/14, kiểm lost acknowledgment | IR06/07 cho receipt, AP14 cho snapshot |
| ID-4 | Attempt lỗi trước chốt | q,m,g, input và error cũ | Khi writer cũ bị loại trừ, t mới và s mới | Chỉ đọc trạng thái lỗi và committed trước | 19.stop_at/error, kiểm retry an toàn | Intake dùng IR01–06, không tự tạo t |
| ID-5 | Hai delivery hợp lệ cùng digest | Byte có thể dùng lại, proof d riêng | d1/r1 và d2/r2 | Truy cả hai receipt | Kiểm digest collision về identity giao | IR10, bắt buộc proof riêng |
| ID-6 | Đánh giá mới dùng lại input | Receipt và m nếu được chứng minh tương đương | q,g,t,s và version riêng, previous_s phù hợp | Đọc cả hai bản độc lập | Kiểm predecessor và immutable history | Tái dùng receipt đã xác nhận, không giao lại |
| ID-7 | Lỗi giữa assessment và publication | Giữ J10 draft, ledger, error và input | Failed attempt hoặc cần recovery, chưa chốt | Không đọc assessment dở như kết quả | Fault tại J10/J11/J12/commit | Giữ nguyên TX3/TX4 và previous committed snapshot |

| ID | Recovery behavior được bảo toàn | Liên hệ |
| --- | --- | --- |
| ID-1 | Double-submit không nhân giao hoặc run | RC01–04, IR08–11 |
| ID-2 | Refresh/session loss chỉ lookup | RC13, IR13–14 |
| ID-3 | Commit thành công mất response trả cùng kết quả | RC11–13, IR06–07 |
| ID-4 | Safe retry giữ q/m/g, t/s mới khi đủ authority | RC07–11,14, IR12 |
| ID-5 | Hai delivery thật cùng digest vẫn riêng | RC03–04, IR09–10 |
| ID-6 | Reassessment có q/run/version phù hợp và giữ predecessor | RC02,15–17,20–21 |
| ID-7 | Lỗi J10–12 không phát hành generation thiếu | RC09–14,18–19 |

### 23.2. Intake recovery

| IR | Điểm gián đoạn, dữ liệu giữ và lookup | Điều kiện kiểm, response | Recovery và identity | Audit / future runtime verification |
| --- | --- | --- | --- | --- |
| IR01 | Trước khi lưu byte. Có thể chỉ có q/05/39 hoặc chưa có durable record | Xác minh q và event, không báo đã nhận byte khi chưa có 01/06 | Trình lại cùng intent và payload nếu còn binding, cấp a khi thực nhận. Không tạo d/r trước proof | 05/39 nếu có, kiểm gián đoạn trước custody |
| IR02 | Sau khi lưu byte, chưa xác minh delivery. Có 01/05/06/39 | Đối byte, length, binding, proof còn thiếu. Chỉ báo đã giữ dữ liệu | Giữ q,e,a. Tiếp tục xác minh d sau khi writer an toàn. Không cấp r sớm | 06→01, kiểm recovery trước 04 |
| IR03 | Đã phân biệt delivery, chưa có bộ receipt đầy đủ. Có thể tồn tại d và 05.d | Tra 04 theo namespace/token và U07(d). Chưa đủ receipt thì trả pending | Tái dùng d đã bền vững. Chỉ cấp r khi cần và chưa có receipt hợp lệ cho d | Proof,04,05,07, kiểm không sinh d thứ hai |
| IR04 | Đã thiết lập technical r nhưng projection/inventory chưa hoàn tất | Phân biệt r trong giao dịch chưa commit với r bền vững. Chưa báo thành công | Nếu phần đang ghi chưa commit, dựng lại phần thiếu từ custody sau khi xác minh. Nếu r đã bền, giữ r và đối completeness, không cấp r thứ hai | 07/43/08 và status, kiểm fault giữa các FK |
| IR05 | Gián đoạn khi tạo locator | Đối projection revision, parent và expected intervals. Không dùng số locator hiện có làm bằng chứng đủ | Giữ byte và identity đã xác minh. Hoàn tất lại theo cùng contract hoặc dừng nếu không chứng minh được tính nhất quán | 01/07/43/08, kiểm gap, overlap và thiếu vùng lỗi |
| IR06 | Gián đoạn tại commit TX1, outcome chưa rõ | Read-only lookup q→d→r, đối binding và bộ TX1. Chưa rõ thì trả trạng thái cần kiểm tra | Chỉ retry ghi khi xác nhận chưa commit và writer cũ không thể hoàn tất muộn. Nếu đã commit, trả r hiện có | 05/39/06,04/07/43/08, kiểm lỗi ngay tại commit |
| IR07 | TX1 đã commit, phản hồi bị mất | Xác nhận bộ receipt đã bền vững và binding đúng | Trả cùng receipt, không tái tạo delivery, projection hoặc assessment | AP13 và J06/J13, kiểm lost acknowledgment sau commit |

| IR | Điểm phát sinh, dữ liệu giữ và lookup | Điều kiện kiểm, response | Recovery và identity | Audit / future runtime verification |
| --- | --- | --- | --- | --- |
| IR08 | Submit lại cùng q | Đối original binding với presented binding và từng part | Cùng payload thì trả trạng thái hoặc receipt đã hoàn tất. Có thể ghi event mới, giữ q/d/r | 05/39/06, kiểm submit lặp và đồng thời |
| IR09 | q khác nhưng cùng delivery đã được chứng minh | Tra U04 và U07, kiểm proof, x, byte và declaration | Giữ q mới nếu đúng intent riêng, liên kết tới d hiện hữu, trả cùng r khi TX1 hoàn tất | 05.d và AP13, kiểm nhiều request cùng lần giao |
| IR10 | Hai delivery hợp lệ cùng digest | Kiểm proof riêng cho từng giao và consistency byte | Cho phép d1/r1 và d2/r2. Có thể dùng cùng a khi đã xác minh byte | U04/U07, kiểm shared artifact và locator riêng |
| IR11 | Payload hoặc proof thay đổi khi dùng lại q | Đối `05.binding` với `39.presented_binding`. Trả conflict | Giữ original binding, giữ event và payload mới nếu bảo toàn được. Ý định thay đổi cần q phù hợp, không ghi đè r cũ | 39/06 và B L1630–1640, kiểm payload/proof conflict |
| IR12 | Writer cũ chưa được xác nhận dừng | Kiểm ownership, thao tác ghi đang hoạt động và durable state | Không mở writer cạnh tranh. Chỉ recovery ghi khi loại trừ được writer cũ | Kiểm writer chậm, late commit, timeout không đủ |
| IR13 | Streamlit rerun, refresh hoặc mất session | Tra request/inventory qua J06/J13 | Chỉ đọc trạng thái. Khi phát lại submit đã xác nhận, giữ q và binding tương ứng | AP13, kiểm số receipt/run không tăng vì refresh |
| IR14 | Intake chưa có run, attempt, snapshot | Tra các identity 01/03–08/39/43 có thực. Không yêu cầu g,t,s | Áp IR01–13 theo điểm dừng, hoàn tất intake nếu đủ căn cứ. Không tạo run để phục hồi receipt | Kiểm toàn bộ recovery trước assessment |

### 23.3. Đối chứng phục hồi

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

<a id="s24"></a>

## 24. Lineage and Audit

### 24.1. Selector và usage

Theo B §§20,23, mỗi 33 có typed shape phù hợp và token APP2 đã resolve trong s. Trên 34 giữ cả input, input_attr, target, target_attr, edge_no, purpose, rule_key, mapping_key, producer, state và thông tin xác minh. Chỉ dùng selector của catalog đã ghim. Một input có thể phục vụ nhiều field. Phân biệt căn cứ xác nhận, tranh chấp, rút và thiếu. Vắng file dùng slot. Không suy từ việc cùng xuất hiện trong snapshot.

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

**Endpoint của 33 theo B L308–326.** Đối identity và FK đích theo từng kind trong s. Chỉ dùng membership phù hợp rồi mới kiểm selector.

| Kind | Relation, target key | Payload bắt buộc / FK33 | Membership và grain · trường hợp phân biệt |
| --- | --- | --- | --- |
| RAW | 08(v) | `v` / .2 | 44 ghim đúng `r,j` · đối chiếu 45 hoặc parent đối với ô kế thừa. Một record, ô hoặc vùng theo kind của 08 · cùng nhãn ở hai receipt khác nhau |
| ORIGINAL | 21(o) | `o` / .3 | Có usage 25/34 trong `s` với raw/evidence đã ghim. Một gốc của một phía/namespace · token I và P trùng chữ vẫn khác |
| CANDIDATE | 24(s,k) | `k` / .4 | Đúng `s` · xét raw member khi chốt. `k` tái dùng ở bản sau khác endpoint |
| UNIT | 23(s,u) | `u` / .5 | Đúng `s`, đúng loại khi measure đòi cặp. Q1 và cặp cùng label kỹ thuật không đồng nhất |
| DIMENSION | 26(s,u,dim) | `u,dim` / .6 | Một chiều · Amount và Timing cùng Unit khác nhau |
| REASON | 30(s,u,code) | `u,code` / .7 | Một mã/Unit · cùng mã ở hai Unit khác nhau |
| SITE | 31(s,l) | `l` / .8 | Một nơi phát sinh đã canonicalize · alias `u/7` không nhân site |
| REASON_POSITION | 32(s,u,code,l) | `u,code,l` / .9 | Một occurrence của reason · cùng site cho hai mã khác nhau vẫn phân biệt |
| FINANCIAL_ITEM | 28(s,f) | `f` / .10 | Một khoản trong `s`, resolve theo U28 · cùng số tiền chưa xác lập cùng item |
| BUSINESS_OBJECT | 22(s,z) | `z` / .11 | Đúng loại transaction/scope/model và proof · label trùng khác object vẫn riêng |
| SLOT | 15(m,slot) | `m,slot` / .12 | `m` đúng manifest của `s` · slot P có thể vắng receipt |
| RECEIPT | 07(r) | `r` / .13 | Bắt buộc có 44(m,r) · receipt cùng byte thuộc lần giao khác vẫn riêng |
| CLAIM | 12(c) | `c` / .14 | Có 17, kiểm selection/effect 42 và authority theo purpose · hai phần lời khác nhau vẫn riêng |
| PAIR_QUANTITY | 27(s,u,quantity) | `u,quantity` / .15 | Đúng cặp/miền · signed delta và residual có hai đích |
| OUTCOME | 29(s,u) | `out_u` / .16 | Đúng row kết luận · selector outcome, basis, DT phân biệt trong cùng row |
| METRIC | 36(s,kpi,measure) | `kpi,measure` / .17 | Một population/đại lượng/miền · gross và actual net khác measure |
| CONTRIBUTION | 37(s,kpi,measure,h) | `kpi,measure,member_h` / .18 | Một member cho một measure · cùng member ở hai KPI có hai contribution |
| DQ | 35(s,issue) | `issue` / .19 | Một finding/subcheck thực tại site · nhiều nguyên nhân không nhân member |
| SNAPSHOT | 20(s) | Không có payload riêng / .1 | Một generation · cho scope/manifest/publication-level dependency có selector · draft và committed khác `s` khi khác generation |

### 24.2. Access pattern

| AP theo B L1018–1033 | Bước xử lý | Điều kiện và đường đọc | Key và thứ tự |
| --- | --- | --- | --- |
| AP01 Export→occurrence | P03/P06/P18, export và projection tới raw | Theo x qua 03 → 04 → 07. Từ 20 → 19 → 18 → 14 → 44(m,r,j) lấy j. Đọc 07 → 43(r,j) → 08(j,locator). Đối đúng 45(s,v) khi thuộc ledger. | I01 04(x,d), U07(d), PK44(m,r), U43(r,j), U08(j,locator). Một r có thể có nhiều j. I14 45(v,s) cho chiều ngược. Sắp theo byte hoặc ordinal trong j. |
| AP02 Occurrence→original | P07, occurrence tới Original | `s,v` bằng →25.o→21 · chiều ngược theo `s,o` | PK25 cho 0..1, **I02 25(s,o,v)** cho 1..n, thứ tự v |
| AP03 Occurrence→Candidate | P08, occurrence tới Candidate | `s,v` bằng →25.k · ngược theo `s,k` | PK25 và **I03 25(s,k,v)**. Nhánh chưa gán đọc trong K |
| AP04 Candidate→Unit | P09, Candidate tới Unit | `s,k` bằng →24.u→23 · ngược theo Unit | PK24/23, **I04 24(s,u,k)** cho danh sách Candidate |
| AP05 Unit→sáu chiều | P11, Unit tới sáu chiều | `s,u` bằng →26 | Prefix PK26, tối đa sáu mã chiều ở bản chốt. Thứ tự hiển thị theo catalog |
| AP06 Unit→outcome/basis | P12, outcome và basis | `s,u` bằng →29, mở usage khi cần | PK29 một row, PK34 theo target. Trì hoãn mở nhánh 1:n cho tới drill-down |
| AP07 Unit→reason/vị trí | P13, Reason và vị trí | `s,u[,code]` →30→32→31 | Prefix PK30/32. **I05 32(s,l,u,code)** cho chiều site→reason. Sắp tier qua catalog |
| AP08 Evidence item→claim→assessment | P10–16/P18, evidence tới thuộc tính | Theo ei qua 11 → 12 → 33 CLAIM. Xác nhận membership 17/42. Từ input và input_attr qua 34 tới target và target_attr trong cùng s. | U12 theo ei, U33 theo token. I06 34(s,input,input_attr,target,target_attr) cho mọi nơi dùng lời. I13 34(s,target,target_attr,edge_no) lần từ một thuộc tính về mọi input. Một lời có thể có nhiều đích. |
| AP09 Khoản→tất cả claim | P10–11/P15, khoản tới mọi claim | Theo s,f qua 28 → 33 → 34.target với selector khoản → 33 input → 12. Mở từng claim tại đúng s. | PK28, U33, prefix PK34. Sort theo mục khi xem. Aggregate item trước để không nhân khoản |
| AP10 Snapshot→manifest/predecessor | P05/P18/P20, snapshot tới manifest và predecessor | `s` bằng →20→19→18→14 và previous_s | Các PK. **I07 18(m,version_label,g)** chỉ phục vụ chiều ngược manifest→lịch sử |
| AP11 Scope→Summary | P14/P18, scope tới Summary | `p` bằng, cutoff hoặc version range →14→18→20→36 | **I08 14(p,cutoff,m)** hỗ trợ equality/prefix. Với T1 phần lẻ biến độ dài, thứ tự thời gian cuối do comparator exact xác minh |
| AP12 Contribution→member | P15/P18, contribution tới member | `s,kpi,measure,h` bằng →37→33→typed FK · ngược theo member | PK37/33. **I10 37(s,h,kpi,measure)** phục vụ nhiều measure của member |
| AP13 Request→receipt/run | P02/P05/P20, request tới receipt/run | `q` bằng →05.d→07 hoặc U18(q) | PK05/U07/U18. **I09 05(d,q)** cho tra ngược các request về cùng giao |
| AP14 Run→attempt/snapshot chốt | P17/P20, run tới attempt/snapshot | `g` bằng →19/20, đọc `t` theo thứ tự | Prefix PK19 và U20(g,t), partial U20(g) cho committed. 0..n attempts, tối đa một bản chốt |
| AP15 DQ issue→raw locator | P06–17/P18, DQ tới locator | `s,issue` bằng →35→31→08/12/slot | PK35/31. **I11 35(s,l,check_code)** cho tra ngược theo vị trí |
| AP16 Scope/version→publication | P16/P18–19, publication theo K | `p,K` chọn một 20 đã chốt →36, lọc publication | Prefix PK36 theo `s` · **I12 36(s,publication,kpi,measure)** cho tập bị chặn/được xuất |

### 24.3. AP08 · Kiểm hồi quy hai chiều

Từ item 11 tới mỗi 12.c, đối 17/42, 33 CLAIM và I06 34(s,input,input_attr,target,target_attr). Từ basis đi I13 34(s,target,target_attr,edge_no) tới từng input_attr rồi về 33,12,11,10,01. C4 giới hạn s trước khi tìm usage. Ở KPI, đi từ publication tới coverage, member/eligibility hoặc cause theo đúng selector rồi về slot, Unit, khoản, field và claim. Chiều đi từ raw phải đến cả member bị giữ ngoài tổng và nguyên nhân.

| Ca | Điểm bắt đầu | Kết quả cần giữ theo B | Đối chiếu trong C |
| --- | --- | --- | --- |
| S1 | Một 12.c được dùng cho nhiều thuộc tính đích | I06 giữ cùng input và liệt kê mọi cặp target, target_attr. Giữ từng lần dùng bằng edge_no. | I13 giữ từng usage, không ghi đè dependency |
| S2 | Cùng endpoint RAW, chọn amount hoặc trạng thái diễn giải | Đổi input_attr phải trả đúng cạnh phụ thuộc trường đã chọn, kể cả khi input không đổi. | Phân biệt input_attr, không lẫn field |
| S3 | Cùng hàng 29, chọn step hoặc outcome_code | Hai target_attr khác nhau trong cùng 33 OUTCOME. I13 lọc theo thuộc tính trước khi đọc edge_no. | I13 lọc target_attr trước edge_no |
| S4 | FLD-D-004 và FLD-D-005 của S1 | FM-D-06 đi tới outcome_code, FM-D-07 đi tới basis. Không suy bằng chứng cho basis từ việc chỉ biết mã kết luận. | Không lấy code thay basis |
| S5 | Cùng 36, tra value, coverage và publication | Ba selector độc lập. Dấu chặn công bố lần về SLOT hoặc DQ, không dùng mặc định mọi input số tiền. | Mỗi selector có dependency riêng, gồm SLOT/DQ |
| S6 | Cùng claim ở hai s | Dùng 17/42 của m tương ứng, 33 và 34 của chính s. Hai usage khác nhau không thay lịch sử. | Kiểm 17/42 của đúng m, giữ lịch sử |
| S7 | Từ evidence cụ thể theo AP08 | 11.ei → 12.c → 33.h → I06 34(s,input,input_attr,target,target_attr) → thuộc tính target đúng K. | Đúng đích và mapping trong s |
| S8 | Từ một basis đã chọn | I13 34(s,target,target_attr,edge_no) → 34.input và 34.input_attr → 33 → 12 → 11 → 10 → 01. | 33→12→11→10→01 đúng item và artifact |

Nếu thiếu selector bắt buộc, ghép khác bản hoặc mất usage, chặn TX4. Lỗi căn cứ đã ghi đầy đủ đi theo L1–L3. Độ chọn lọc và hiệu năng truy vấn còn phải kiểm ở runtime.

<a id="s25"></a>

## 25. Source-to-Engine Traceability

### 25.1. Rule-to-Engine Matrix

Mỗi đường đi được theo cả hai chiều. REQ trỏ BR, BR trỏ BDR với loại T hoặc G theo HAND. T là liên hệ trực tiếp, G là liên hệ gián tiếp. Các cột T/G dùng hậu tố BDR. Đối lại qua bảng BDR rồi theo FM lấy target, input, grain và bước. R/E/T/B ở cột đầu ra lần lượt là Results, Exception, Trace, Summary. Mã viết tắt A01 tương ứng A-01 trong họ ID của cột, số tiếp theo kế thừa chữ cái. Quan hệ giữa REQ và BR không cộng vào số tuple BR–BDR.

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

### 25.2. Nhóm logic và truy ngược

G01–G14 ở đây là nhóm logic B L1072–1085. Mã G ở §26 thuộc sổ GAP riêng. Một field có thể có nhiều vai trò. Không nhân contribution theo số quan hệ.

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

### 25.3. Field-to-Processing Matrix

Mỗi dòng là một producer. Cột input đọc từ trái sang phải, ordinal bắt đầu bằng 1, không bỏ lặp. Một cạnh được nhận diện bởi (FM, target, ordinal, input). Đọc ngược bằng cách chọn từng vị trí xuất hiện của input, tìm mọi target và phép dùng kế tiếp. Với giá trị cụ thể thêm s, 33/34 và selectors tại §24. Điều kiện kích hoạt đặt ngay sau grain. Bắt buộc trong miền ghi rõ, khi có điều kiện chỉ sử dụng phần áp dụng, ngoài miền giữ N/A có lý do. Điều kiện đầy đủ ở dòng FM ghi trong cột cuối. Consumer là bước dùng output theo quan hệ input và §4.4 hoặc view đích §20.2. Đọc impact và owner theo BR, BDR và DQ đã dẫn ở cùng mapping. Các số trong cột bước dùng tiền tố P. Đích trực tiếp của từng output tại §20.2 đối với RTM L350–353 và cột mapping của B.

| FM | Target | Input theo ordinal | Grain đích và điều kiện | Phép sinh · bước và owner | Thiếu hoặc lỗi | Cột chính theo B | Locator dòng |
| --- | --- | --- | --- | --- | --- | --- | --- |
| FM-A-01 | FLD-I-001 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · lưu trạng thái ô ở mọi occurrence | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | 08.literal | FM 125 · DD 31 · RTM 144 · B 1127 · C2O 907 |
| FM-A-02 | FLD-I-002 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · có giá trị mới xét ghép | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | 08.literal | FM 126 · DD 32 · RTM 145 · B 1128 · C2O 907 |
| FM-A-03 | FLD-P-001 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · lưu trạng thái ô ở mọi occurrence | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | 08.literal | FM 127 · DD 42 · RTM 146 · B 1129 · C2O 907 |
| FM-A-04 | FLD-P-002 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · có giá trị mới xét ghép | Extract ID/reference nguyên văn theo position · 03,06–09 C1/C2 | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | 08.literal | FM 128 · DD 43 · RTM 147 · B 1130 · C2O 907 |
| FM-A-05 | FLD-SRC-001 | SRC-EXPORT.label | mỗi phía × bản xuất/lần nhận · 1:1 · Mỗi lần nhận | Export, position, record và byte lineage · 02–06 C1/C2 | Thiếu version giữ bản riêng, chưa hợp nhất | 03.x, 04.d, 07.r, 44.r | FM 129 · DD 53 · RTM 148 · B 1131 · C2O 908 |
| FM-A-06 | FLD-SRC-002 | FLD-SRC-001, SRC-EXPORT.position | bản xuất × vị trí logic · 1:1 mỗi vị trí · Mỗi occurrence hoặc vùng lỗi chưa tách được | Export, position, record và byte lineage · 02–06 C1/C2 | Giữ vùng raw chưa diễn giải, tạm dừng phần không xác định | 08.locator, 43.j | FM 130 · DD 54 · RTM 149 · B 1132 · C2O 908 |
| FM-A-07 | FLD-SRC-003 | FLD-SRC-002, SRC-EXPORT.record | bản xuất × vị trí/vùng raw · 1:1 mỗi vị trí · Mọi vị trí nhận được | Export, position, record và byte lineage · 02–06 C1/C2 | Dấu vết lỗi giữ riêng, chưa tự điền hoặc sửa | 01.bytes, 08.v | FM 131 · DD 55 · RTM 150 · B 1133 · C2O 908 |
| FM-A-08 | FLD-EV-001 | EV-DOC.locator | bản phiếu × mục xác nhận · 1 mục nguồn:1 mục chứng từ · 1:1 mỗi bản/mục khi dùng · Mỗi phiếu đã nhận | Document/version và locator · 04 C1 | Chưa rõ hiệu lực: giữ phiếu, không tự lấy bản mới nhất | 10.ev, 11.ei, 12.c | FM 132 · DD 65 · RTM 151 · B 1134 · C2O 909 |
| FM-A-09 | FLD-EV-002 | FLD-EV-001, EV-H.system_scope | mục phiếu H × phạm vi · 1 mục nguồn:1 mục chứng từ · 1:n ứng viên trong phạm vi khi dùng · Khi so reference | H, L/G và X theo từng item · 04,07–09 C1/C2 | Thiếu H giữ dòng/nhóm mở | 12.c, 34.input_attr (H) | FM 133 · DD 66 · RTM 152 · B 1135 · C2O 910 |
| FM-A-10 | FLD-EV-003 | FLD-EV-001, EV-L.original_occurrences | mục L × gốc/lần xuất được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n lần xuất khi dùng · Khi chứng minh cùng gốc/gộp | H, L/G và X theo từng item · 04,07–09 C1/C2 | Thiếu L giữ nghi vấn · raw đổi không được gộp | 12.c, 34.input_attr (L/G) | FM 134 · DD 67 · RTM 153 · B 1136 · C2O 910 |
| FM-A-11 | FLD-EV-004 | FLD-EV-001, EV-X.event_finding | mục X × sự kiện được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n ghi nhận khi dùng · Khi phân biệt lặp | H, L/G và X theo từng item · 04,07–09 C1/C2 | Chưa rõ giữ ứng viên riêng | 12.c, 34.input_attr (X) | FM 135 · DD 68 · RTM 154 · B 1137 · C2O 910 |
| FM-A-12 | FLD-EV-005 | FLD-EV-001, EV-M.semantics | mục M × đối tượng/phép so · 1 mục nguồn:1 mục chứng từ · 1:n mục/phép so khi dùng · Khi dùng một phép so phụ thuộc M | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Không suy từ tên nguồn, giữ phần chưa rõ | 12.c, 34.input_attr (M) | FM 136 · DD 69 · RTM 155 · B 1138 · C2O 911 |
| FM-A-13 | FLD-EV-006 | FLD-EV-001, EV-F.item_amount | mục F × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng · Khi cần phí làm cầu nối | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Tranh chấp giữ mọi phiếu, rút khoản phụ thuộc | 12.c, 28.f, 34.input_attr (F) | FM 137 · DD 70 · RTM 156 · B 1139 · C2O 911 |
| FM-A-14 | FLD-EV-007 | FLD-EV-001, EV-J.item_signed | mục J × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng · Khi cần J làm cầu nối | M, F, J theo transaction và purpose · 04,10–11 C1/C3 | Thiếu khác J0 có xác nhận | 12.c, 28.f, 34.input_attr (J) | FM 138 · DD 71 · RTM 157 · B 1140 · C2O 911 |
| FM-A-15 | FLD-EV-008 | FLD-EV-001, EV-SI.meaning_validity | S-I × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence I khi dùng · Khi ánh xạ trạng thái I | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Thiếu/xung đột → UNKNOWN | 12.c, 17.c, 34.input_attr (S-I) | FM 139 · DD 72 · RTM 158 · B 1141 · C2O 912 |
| FM-A-16 | FLD-EV-009 | FLD-EV-001, EV-SP.meaning_validity | S-P × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence P khi dùng · Khi ánh xạ trạng thái P | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Thiếu/xung đột → UNKNOWN | 12.c, 17.c, 34.input_attr (S-P) | FM 140 · DD 73 · RTM 159 · B 1142 · C2O 912 |
| FM-A-17 | FLD-EV-010 | FLD-EV-001, EV-B.event_at_T | phiếu B × sự kiện/cặp tại T · 1 mục nguồn:1 mục chứng từ · n:1 cặp/T khi dùng · Khi nhánh trạng thái cần xác nhận bổ sung | S-I, S-P, B và hiệu lực · 04,10–11 C3 | Hai nhãn khác chữ chưa đủ kết luận S_DIFF | 12.c, 17.c, 34.input_attr (B) | FM 141 · DD 74 · RTM 160 · B 1143 · C2O 912 |
| FM-A-18 | FLD-EV-011 | FLD-EV-001, EV-SCOPE.declaration | bản khai × đối tượng/phạm vi · 1 mục nguồn:1 mục chứng từ · n:1 scope/bản khi dùng · Mọi báo cáo/lần đánh giá | Scope và observation review · 04–05,13 C1/C3 | Thiếu nguồn chỉ báo phần nhận · thiếu kỳ giữ chưa phân kỳ | 02.p, 40.expectation, 12.c | FM 142 · DD 75 · RTM 161 · B 1144 · C2O 913 |
| FM-A-19 | FLD-EV-012 | FLD-EV-001, EV-REVIEW.observation | mục phiếu rà × đơn vị · 1 mục nguồn:1 mục chứng từ · n:1 đơn vị/lần rà khi dùng · Khi có việc cần rà | Scope và observation review · 04–05,13 C1/C3 | Chưa có kết quả xử lý thì giữ mở | 12.c, 41.n | FM 143 · DD 76 · RTM 162 · B 1145 · C2O 913 |
| FM-A-20 | FLD-A-001 | FLD-EV-011, FLD-SRC-001 | phạm vi × bản đánh giá tại T · n:1 · Mỗi lần rà | Context và assessment version · 05 C4 | Thiếu nguồn chặn số toàn kỳ, giữ phạm vi quan sát | 02.p, 02.scope_root, 15.slot | FM 144 · DD 82 · RTM 163 · B 1146 · C2O 914 |
| FM-A-21 | FLD-A-002 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | phạm vi × bản đánh giá tại T · n:1 mỗi lần đánh giá · Mọi đơn vị và phép tính | Cố định A-002 sau khi ghim input thứ tám FLD-E-005 · 05/TX2 C4 | Giữ từng bản nếu không chứng minh được quan hệ thành viên | 20.s, 14.m, 18.g | FM 145 · DD 83 · RTM 164 · B 1147 · C2O 914 |
| FM-A-22 | FLD-A-003 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 | occurrence × snapshot · n:1 kết luận/vị trí · Mỗi occurrence được rà | Identity, gốc, giả thuyết, integrity · 07 C2 | Thiếu gốc không tự loại ứng viên | 25.identity_state | FM 146 · DD 89 · RTM 165 · B 1148 · C2O 915 |
| FM-A-23 | FLD-A-004 | FLD-A-003, FLD-EV-003, FLD-SRC-003 | mỗi occurrence tại snapshot · 0..1 gốc/occurrence · Khi identity đã xác minh | Identity, gốc, giả thuyết, integrity · 07 C2 | Để trống liên kết xác nhận khi chưa rõ hoặc còn tranh chấp | 25.o, 21.o | FM 147 · DD 90 · RTM 166 · B 1149 · C2O 915 |
| FM-A-24 | FLD-A-005 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 | occurrence × snapshot · 0..n giả thuyết/occurrence · Khi danh tính còn mở/đổi | Identity, gốc, giả thuyết, integrity · 07 C2 | Không có gốc giả định thì lưu câu hỏi, vị trí và thiếu gì | 25.duplicate_state, 12.c, 34.state, 35.issue | FM 148 · DD 91 · RTM 167 · B 1150 · C2O 915 |
| FM-A-25 | FLD-A-006 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 | các lần xuất đối chiếu theo gốc tại T · n:1 đánh giá theo nhóm gốc · Khi xét gộp | Identity, gốc, giả thuyết, integrity · 07 C2 | Dù cùng gốc vẫn giữ các bản thay đổi hoặc chưa phân giải | 25.integrity_state | FM 149 · DD 92 · RTM 168 · B 1151 · C2O 915 |
| FM-A-26 | FLD-A-007 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 | ứng viên một phía trong scope/snapshot · n:1 hoặc 1:1 · Occurrence thuộc tập ứng viên | Candidate, assignment, Unit · 08–09 C2 | Ghi rõ căn cứ chưa gán cho phần còn lại · không gộp theo mã, tiền hay thứ tự | 24.k, 25.k | FM 150 · DD 98 · RTM 169 · B 1152 · C2O 916 |
| FM-A-27 | FLD-A-008 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 | occurrence × snapshot · 1:0..1 tại T · Mọi occurrence kể cả chưa gán | Candidate, assignment, Unit · 08–09 C2 | Không rõ gốc vẫn giữ riêng nếu đã là ứng viên · thiếu lý do nhánh 0 là lỗi completeness | 25.k, 45.disposition | FM 151 · DD 99 · RTM 170 · B 1153 · C2O 916 |
| FM-A-28 | FLD-A-009 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 | đúng 1 unit · Trong cùng phạm vi, T và version, nhận diện một unit bằng loại và tập thành viên phân biệt (phía I/P, Candidate) | Candidate, assignment, Unit · 08–09 C2 | Từ từng thành viên tra FLD-A-007 để lấy đủ occurrence cùng phía, đối kiểm chiều ngược bằng FLD-A-008. Theo từng locator về bản xuất, vị trí và raw nguyên văn (FLD-SRC-001/FLD-SRC-002/FLD-SRC-003). Với đối tượng riêng, theo chứng từ về mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán. Thiếu H không tự nối. Khi thay đổi chứng cứ, lập lại membership cho snapshot mới và giữ bản cũ. | 23.kind, 24.u, 22.z | FM 152 · DD 105 · RTM 171 · B 1154 · C2O 916 |
| FM-A-29 | FLD-A-010 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 | đơn vị trong scope/snapshot · 1:1 · Mọi đối tượng trong phạm vi rà | Scope, limit và ledger · 06,09,13 C2/C3 | Chưa rõ vào Q, tiếp tục quan sát độc lập | 23.scope_state | FM 153 · DD 106 · RTM 172 · B 1155 · C2O 917 |
| FM-A-30 | FLD-A-011 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 | đơn vị trong scope/snapshot · 0..1 mô tả/phía thiếu · Khi chỉ thấy một phía | Scope, limit và ledger · 06,09,13 C2/C3 | Chưa đủ dữ liệu chỉ mô tả đã quan sát, chưa quy nguyên nhân | 23.limit_note, 15.slot, 26.state | FM 154 · DD 107 · RTM 173 · B 1156 · C2O 917 |
| FM-A-31 | FLD-A-012 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 | vị trí raw nhận × snapshot · 1:1/vị trí nhận · Mọi export, kể cả lỗi hoặc còn tranh chấp | Scope, limit và ledger · 06,09,13 C2/C3 | Thiếu lý do/vị trí → finding DQ-11. Chuyển rà phần nguồn · chưa xác nhận độ đủ hoặc KPI toàn kỳ bị ảnh hưởng | 45.disposition, 25.k, 08.v, 43.j, 44.j | FM 155 · DD 202 · RTM 174 · B 1157 · C2O 917 |
| FM-B-01 | FLD-I-003 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần cho tiền quan sát | Literal amount/currency · 03,10 C1/C3 | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | 08.literal amount I | FM 161 · DD 33 · RTM 175 · B 1199 · C2O 918 |
| FM-B-02 | FLD-I-004 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần để so/cộng tiền | Literal amount/currency · 03,10 C1/C3 | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | 08.literal currency I | FM 162 · DD 34 · RTM 176 · B 1200 · C2O 918 |
| FM-B-03 | FLD-P-003 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần cho tiền quan sát | Literal amount/currency · 03,10 C1/C3 | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | 08.literal amount P | FM 163 · DD 44 · RTM 177 · B 1201 · C2O 918 |
| FM-B-04 | FLD-P-004 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần để so/cộng tiền | Literal amount/currency · 03,10 C1/C3 | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | 08.literal currency P | FM 164 · DD 45 · RTM 178 · B 1202 · C2O 918 |
| FM-B-05 | FLD-B-001 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 | occurrence mỗi phía tại T · 1:0..1 từng occurrence · Mỗi raw amount trong miền tiền VND | Validate tiền, cơ sở, chiều · 10 C3 | Trống là thiếu · 1O là sai, USD ngoài miền VND · lưu từng raw | 25.amount, 25.money_state | FM 165 · DD 113 · RTM 179 · B 1203 · C2O 919 |
| FM-B-06 | FLD-B-002 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 | phía × ghi nhận/giao dịch tại T · n:1/phía, giao dịch · Khi so/cộng giá trị tiền | Validate tiền, cơ sở, chiều · 10 C3 | Cơ sở chưa rõ là thiếu · khác cơ sở đã chứng minh tách miền trực tiếp | 25.basis, 25.currency, 25.direction | FM 166 · DD 114 · RTM 180 · B 1204 · C2O 919 |
| FM-B-07 | FLD-B-003 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | khoản của giao dịch tại T · n phiếu:1 khoản · Khi có khoản phí xác nhận hoặc chứng cứ phí bằng 0 | Resolve Fee và signed J theo item · 10–11 C3 | Mâu thuẫn rút khoản phụ thuộc, cộng phần độc lập đủ chứng từ | 28.money, 28.f, 34.input_attr (F) | FM 167 · DD 120 · RTM 181 · B 1205 · C2O 920 |
| FM-B-08 | FLD-B-004 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | khoản của giao dịch tại T · n phiếu:1 khoản · Khi có điều chỉnh hoặc xác nhận J0 | Resolve Fee và signed J theo item · 10–11 C3 | J thiếu không phải J0 · tranh chấp giữ mọi bản | 28.money, 26.result, 34.input_attr (J hoặc J0) | FM 168 · DD 121 · RTM 182 · B 1206 · C2O 920 |
| FM-B-09 | FLD-B-005 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 | cặp trong snapshot · 2 phía:1 Δ · Có cặp, cùng sự kiện, cơ sở, đơn vị/chiều, tiền tệ và hai số hợp lệ | Direct Δ và abs(Δ) · 11 C3 | Không cặp/đã rõ khác cơ sở → ngoài · chưa rõ hoặc raw sai → thiếu phép so | 27.money signed_delta | FM 169 · DD 127 · RTM 183 · B 1207 · C2O 921 |
| FM-B-10 | FLD-B-006 | FLD-B-005 | cặp trong snapshot · 1:1 · Δ xác định | Direct Δ và abs(Δ) · 11 C3 | Kế thừa lý do Δ chưa xác định | 27.money abs_delta | FM 170 · DD 128 · RTM 184 · B 1208 · C2O 921 |
| FM-B-11 | FLD-B-007 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | cặp trong snapshot · n:1 · Áp dụng cầu nối | Gross và Actual Net có căn cứ · 11 C3 | Thiếu hoặc tranh chấp cơ sở thì chưa dùng | 27.money gross | FM 171 · DD 129 · RTM 185 · B 1209 · C2O 922 |
| FM-B-12 | FLD-B-008 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | cặp trong snapshot · n:1 · Áp dụng cầu nối | Gross và Actual Net có căn cứ · 11 C3 | Không dùng khoảng cách nguồn làm phí | 27.money actual_net | FM 172 · DD 130 · RTM 186 · B 1210 · C2O 922 |
| FM-B-13 | FLD-B-009 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 | cặp trong snapshot · n khoản:1 cặp · Mô hình hợp lệ, đủ các khoản kể cả zero có chứng cứ | Expected Net, r, abs(r), classification · 11 C3 | Chưa biết số hoặc giá trị khoản → chưa xác định | 27.money expected_net | FM 173 · DD 131 · RTM 187 · B 1211 · C2O 923 |
| FM-B-14 | FLD-B-010 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 | cặp trong snapshot · 1:1/cặp · Cầu nối và hai số đủ căn cứ | Expected Net, r, abs(r), classification · 11 C3 | Rút khi tranh chấp phụ thuộc, giữ đại lượng độc lập | 27.money residual | FM 174 · DD 132 · RTM 188 · B 1212 · C2O 923 |
| FM-B-15 | FLD-B-011 | FLD-B-010 | cặp trong snapshot · 1:1 · r xác định | Expected Net, r, abs(r), classification · 11 C3 | Kế thừa thiếu/ngoài của r | 27.money abs_residual | FM 175 · DD 133 · RTM 189 · B 1213 · C2O 923 |
| FM-B-16 | FLD-B-012 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 | cặp trong snapshot · n:1 · Khi đánh giá Amount & Fees của cầu nối | Expected Net, r, abs(r), classification · 11 C3 | Thiếu chứng từ giữ INSUFFICIENT_EVIDENCE dù một giả thiết ra 0 | 26.result, 27.explanation | FM 176 · DD 134 · RTM 190 · B 1214 · C2O 923 |
| FM-C-01 | FLD-I-006 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · cần cho Timing | Literal timestamp mỗi phía · 03,10 C1/C3 | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | 08.literal time I | FM 182 · DD 36 · RTM 191 · B 1241 · C2O 924 |
| FM-C-02 | FLD-P-006 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · cần cho Timing | Literal timestamp mỗi phía · 03,10 C1/C3 | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | 08.literal time P | FM 183 · DD 47 · RTM 192 · B 1242 · C2O 924 |
| FM-C-03 | FLD-C-001 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 | mốc của một phía ở T · 1:0..1/mốc · Khi diễn giải mốc đã nhận | Event instant, precision, ngày nghiệp vụ · 10 C3 | Thiếu zone/sai lịch/khác sự kiện thì giữ raw và lý do, không điền giờ | 25.instant, 25.event, 25.zone, 25.offset_literal, 25.precision_literal, 25.time_state | FM 184 · DD 140 · RTM 193 · B 1243 · C2O 925 |
| FM-C-04 | FLD-C-002 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 | mốc của một phía ở T · 1:1/mốc · Khi mốc đủ căn cứ xác định ngày | Event instant, precision, ngày nghiệp vụ · 10 C3 | Chưa rõ thì giữ ngày nguồn quan sát · không tự xếp kỳ C | 25.business_date | FM 185 · DD 141 · RTM 194 · B 1244 · C2O 925 |
| FM-C-05 | FLD-C-003 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 | cặp × snapshot · 2 mốc:1 · Cặp được liên kết, cùng thanh toán, đủ zone và precision để xét biên | Δt và độ lớn · 11 C3 | Ngoài miền khi chưa có cặp · thiếu căn cứ giữ mở | 27.elapsed signed/absolute | FM 186 · DD 147 · RTM 195 · B 1245 · C2O 926 |
| FM-C-06 | FLD-C-004 | FLD-C-003, FLD-C-001, FLD-A-009 | cặp × snapshot · 1:1 · Cặp cần đánh giá Timing | Δt và độ lớn · 11 C3 | Thiếu không gắn T_OUT · độ lớn >172800 mới ngoài | 26.result, 27.state | FM 187 · DD 148 · RTM 196 · B 1246 · C2O 926 |
| FM-D-01 | FLD-I-005 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của I · 1:1 · Bắt buộc có header · lưu cả ô rỗng | Raw status · 03,10 C1/C3 | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | 08.literal status I | FM 193 · DD 35 · RTM 197 · B 1263 · C2O 927 |
| FM-D-02 | FLD-P-005 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 | bản xuất × vị trí của P · 1:1 · Bắt buộc có header · lưu cả ô rỗng | Raw status · 03,10 C1/C3 | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | 08.literal status P | FM 194 · DD 46 · RTM 198 · B 1264 · C2O 927 |
| FM-D-03 | FLD-D-001 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 | phía × ghi nhận × T · n:1/phía/T · Khi diễn giải trạng thái | MAP-D theo T và evidence · 10 C3 | Thiếu điều kiện hoặc xung đột → UNKNOWN · raw refunded tự nó chưa chứng minh O | 25.status_norm, 25.status_map, 25.status_state | FM 195 · DD 154 · RTM 199 · B 1265 · C2O 928 |
| FM-D-04 | FLD-D-002 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 | 1 đánh giá cho một chiều · 6 đánh giá phân biệt/đơn vị · Chọn dữ kiện cùng đơn vị, chiều và snapshot | Từng chiều theo dependency thích hợp · 11 C3 | Chứng cứ tranh chấp chỉ rút phần phụ thuộc. NA cấp cặp vẫn giữ lỗi độc lập tại dòng | 26.result, 34.target_attr | FM 196 · DD 155 · RTM 200 · B 1266 · C2O 929 |
| FM-D-05 | FLD-D-003 | FLD-D-002, FLD-A-010, FLD-A-002 | đơn vị × snapshot (status riêng theo phía) · n:1 · Gom đủ sáu đánh giá khác chiều của cùng một unit trong cùng snapshot trước khi chọn nhánh | DT step, outcome, basis · 12 C3 | Thiếu/chưa có quy ước theo nhánh giữ mở · giữ nguyên dấu hiệu độc lập | 29.dt, 29.step | FM 197 · DD 156 · RTM 201 · B 1267 · C2O 930 |
| FM-D-06 | FLD-D-004 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 | 1 giá trị · Đọc bước DT đã chọn trên bộ sáu đánh giá của cùng unit tại T để xuất đúng một outcome. | DT step, outcome, basis · 12 C3 | Giữ U/Q hoặc O theo DT · không suy từ primary | 29.outcome_code | FM 198 · DD 157 · RTM 202 · B 1268 · C2O 930 |
| FM-D-07 | FLD-D-005 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 | 1 giá trị · Dẫn từ outcome về đánh giá của chiều quyết định trong bộ sáu của chính unit và snapshot đó | DT step, outcome, basis · 12 C3 | Thiếu dữ kiện là basis giữ mở khi DT yêu cầu | 29.basis, 34.target_attr | FM 199 · DD 158 · RTM 203 · B 1269 · C2O 930 |
| FM-D-08 | FLD-D-006 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 | đơn vị × mã × vị trí trong snapshot · n:1 từng vị trí phân biệt · Khi có mã đủ điều kiện | Site, code, primary, additional · 13 C3 | Giữ câu hỏi và unit kể cả khi không có mã · lỗi dòng không chứng minh sai tiền cấp cặp | 31.l, 32.l | FM 200 · DD 164 · RTM 204 · B 1270 · C2O 931 |
| FM-D-09 | FLD-D-007 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 | đơn vị × mã trong snapshot · n vị trí:1 mã/unit · Nhóm các vị trí đủ điều kiện theo đúng (đơn vị, mã, snapshot) | Site, code, primary, additional · 13 C3 | Không suy mã từ thiếu primary | 30.code, 30.certainty | FM 201 · DD 170 · RTM 205 · B 1271 · C2O 931 |
| FM-D-10 | FLD-D-008 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 | mỗi đơn vị tại T · n:0..1/unit · Tập hợp các mã của cùng đơn vị và snapshot · khi có mã đủ điều kiện, chọn một primary theo bậc nhỏ nhất rồi thứ tự ASCII tăng khi cùng bậc. | Site, code, primary, additional · 13 C3 | 0 mã có thể hợp lệ · có mã mà thiếu primary là lỗi chi tiết cần rà | 30.role primary | FM 202 · DD 171 · RTM 206 · B 1272 · C2O 931 |
| FM-D-11 | FLD-D-009 | FLD-D-007, FLD-D-008, FLD-D-006 | 1 tập mã bổ sung/đơn vị · Trên tập mã của chính đơn vị và snapshot, lấy các mã còn lại sau primary · giữ mức xác nhận và các vị trí tương ứng của từng mã. | Site, code, primary, additional · 13 C3 | Tập rỗng khi không có mã phụ · thiếu primary vẫn giữ tập quan sát | 30.role additional | FM 203 · DD 172 · RTM 207 · B 1273 · C2O 931 |
| FM-D-12 | FLD-D-010 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 | phiếu rà × đơn vị tại T · n:1 phiếu/unit/lần · Khi có việc rà hoặc thiếu căn cứ | Hướng rà và câu hỏi · 13 C3 | Chưa có phiếu thì chờ rà · không tự gán người nhận, SLA hay xác nhận xử lý xong | 41.state, 41.question, 41.owner | FM 204 · DD 173 · RTM 208 · B 1274 · C2O 932 |
| FM-E-01 | FLD-E-001 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | kỳ C × phạm vi × version tại T · n:1/bản · Mỗi báo cáo | Population và review members · 14 C5 | Nguồn thiếu chỉ báo phần nhận. Phạm vi chồng lấn chưa chứng minh thành viên/version thì giữ riêng | 20.s, 36.kpi, 37.h, 38.n | FM 210 · DD 179 · RTM 209 · B 1297 · C2O 933 |
| FM-E-02 | FLD-E-002 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 | kỳ C × phạm vi × version tại T · n:2 tập/bản · Cùng bản/phạm vi | Population và review members · 14 C5 | Giữ đơn vị thiếu primary trong đúng quần thể và công bố hạn chế phân bố | 23.scope_state, 29.outcome_code, 36.population, 37.eligibility | FM 211 · DD 180 · RTM 210 · B 1298 · C2O 933 |
| FM-E-03 | FLD-E-003 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 | bản × đại lượng × thành viên đúng grain · n:1 mỗi đối tượng/đại lượng · Mỗi đại lượng ở từng version | Membership và contribution từng measure · 15 C5 | Không suy số khoản thiếu từ số cặp thiếu · chưa xác minh tư cách chỉ ghi phần quan sát | 37.h, 38.n, 33.h | FM 212 · DD 187 · RTM 211 · B 1299 · C2O 934 |
| FM-E-04 | FLD-E-004 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 | bản × đại lượng · n:1/đại lượng · Mỗi đại lượng/bản | Coverage và permission · 16 C5 | Mẫu 0 chưa tính · có đối tượng nhưng toàn bộ thiếu thì tổng chưa xác định · tập áp dụng rỗng ghi tập rỗng, không mặc định 0 VND | 36.publication, 36.withholding | FM 213 · DD 188 · RTM 212 · B 1300 · C2O 935 |
| FM-E-05 | FLD-KPI-001 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 phân bố · Cùng bản, tập unit rời nhau | Aggregate theo §19 · 15–16 C5 | Kỳ trống xác nhận đếm 0 · thiếu nguồn chỉ quan sát | 36.measure, 37.h phân bố | FM 214 · DD 219 · RTM 213 · B 1301 · C2O 936 |
| FM-E-06 | FLD-KPI-002 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Direct Rate A — bổ sung | Aggregate theo §19 · 15–16 C5 | Mẫu 0 không tính | 36.measure, 37.h direct A | FM 215 · DD 220 · RTM 214 · B 1302 · C2O 936 |
| FM-E-07 | FLD-KPI-003 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Successful Rate B — chính | Aggregate theo §19 · 15–16 C5 | Thiếu nguồn hoãn công bố toàn kỳ | 36.measure, 37.h successful B | FM 216 · DD 221 · RTM 215 · B 1303 · C2O 936 |
| FM-E-08 | FLD-KPI-004 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Resolved Rate C — chỉ dùng để so sánh | Aggregate theo §19 · 15–16 C5 | Mẫu 0 chưa xác định | 36.measure, 37.h resolved C | FM 217 · DD 222 · RTM 216 · B 1304 · C2O 936 |
| FM-E-09 | FLD-KPI-005 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ · Exception Rate — chính | Aggregate theo §19 · 15–16 C5 | Mẫu 0 chưa xác định | 36.measure, 37.h exception | FM 218 · DD 223 · RTM 217 · B 1305 · C2O 936 |
| FM-E-10 | FLD-KPI-006 | FLD-KPI-001, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 bộ tỷ lệ · Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | Aggregate theo §19 · 15–16 C5 | Q vẫn trong Ω · mẫu 0 chưa tính | 36.measure, 37.h inconclusive | FM 219 · DD 224 · RTM 218 · B 1306 · C2O 936 |
| FM-E-11 | FLD-KPI-007 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n vị trí/unit:1 bộ đếm/mã · Cố định Confirmed Exceptions hoặc Review Population | Aggregate theo §19 · 15–16 C5 | Có mã thiếu primary giữ lỗi · không mã vẫn có thể phải rà | 36.measure, 37.h, 30.code, 32.l (P,A,V) | FM 220 · DD 225 · RTM 219 · B 1307 · C2O 936 |
| FM-E-12 | FLD-KPI-008 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n ghi nhận:1 tổng/miền · Tiền hợp lệ đúng miền · riêng từng cơ sở | Aggregate theo §19 · 15–16 C5 | Bản tranh chấp giữ các số quan sát riêng · chưa chọn số đại diện. Không cộng gross với net | 36.money, 37.money, 21.o, 25.amount | FM 221 · DD 226 · RTM 220 · B 1308 · C2O 936 |
| FM-E-13 | FLD-KPI-009 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:2 tổng · So trực tiếp đủ | Aggregate theo §19 · 15–16 C5 | Cơ sở chưa biết: thiếu · khác cơ sở xác nhận: ngoài miền | 36.money, 37.money, 27.money | FM 222 · DD 227 · RTM 221 · B 1309 · C2O 936 |
| FM-E-14 | FLD-KPI-010 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n khoản:1 tổng/loại · Chỉ phần có chứng cứ | Aggregate theo §19 · 15–16 C5 | Chưa biết số khoản thiếu thì không đặt mẫu khoản. J=0 phải có căn cứ | 36.money, 37.money, 28.f, 34.target_attr | FM 223 · DD 228 · RTM 222 · B 1310 · C2O 936 |
| FM-E-15 | FLD-KPI-011 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 bộ chỉ tiêu · Theo tập cầu nối tại T | Aggregate theo §19 · 15–16 C5 | Giữ r thiếu ngoài tổng phần đủ, nêu số cặp chịu ảnh hưởng | 36.money, 37.money, 27.money, 28.f | FM 224 · DD 229 · RTM 223 · B 1311 · C2O 936 |
| FM-E-16 | FLD-KPI-012 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 phân bố · Trên L (các cặp liên kết hợp lệ trong phạm vi KPI), ba số đếm chính là trong cửa sổ (abs(Δt) ≤ 172800 giây), ngoài cửa sổ và thiếu căn cứ so sánh | Aggregate theo §19 · 15–16 C5 | H=0 thì không có trung bình hoặc cực đại · còn đếm phần thiếu | 36.elapsed, 37.elapsed, 27.elapsed | FM 225 · DD 230 · RTM 224 · B 1312 · C2O 936 |
| FM-E-17 | FLD-KPI-013 | FLD-E-003, FLD-E-004, FLD-E-001 | kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n thành viên:1 tỷ lệ/đại lượng · Theo từng miền và bản | Aggregate theo §19 · 15–16 C5 | Mẫu 0 không thể tính · không dùng số quan sát để lấp số thiếu | 36.enough, 36.missing, 36.outside, 37.h, 38.n | FM 226 · DD 231 · RTM 225 · B 1313 · C2O 936 |
| FM-E-18 | FLD-EV-013 | FLD-EV-011 | phạm vi × kỳ khai báo · 1:1 · Khi phân kỳ báo cáo | C, T, version từ declaration · 05 C4 | Thiếu kỳ giữ riêng · không tự lấy ngày I/P | 02.period_c | FM 227 · DD 194 · RTM 226 · B 1314 · C2O 937 |
| FM-E-19 | FLD-EV-014 | FLD-EV-011 | lần rà × mốc chốt · 1:1 · Mọi snapshot | C, T, version từ declaration · 05 C4 | Thiếu T thì chưa hợp nhất hoặc chọn bản trạng thái | 14.cutoff | FM 228 · DD 195 · RTM 227 · B 1315 · C2O 937 |
| FM-E-20 | FLD-EV-015 | FLD-EV-011 | lần rà × version · 1:1/bản · Mọi snapshot/version | C, T, version từ declaration · 05 C4 | Thiếu liên hệ thì giữ hai bản riêng | 18.version_label, 18.previous_s | FM 229 · DD 196 · RTM 228 · B 1316 · C2O 937 |
| FM-E-21 | FLD-E-005 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 | phạm vi × version · n:1 · Mọi scope được báo cáo | Inventory FLD-E-005 ghim trước A-002. 36.enough sau khi đối coverage · 04 C1, 05/TX2 C4, 06 C2, 14–16 C5, 17 C4 | Thiếu P chỉ công bố phần nhận · kỳ trống cần xác nhận riêng | 15.slot, 16.r, 40.expectation, 44.j, 36.enough | FM 230 · DD 181 · RTM 229 · B 1317 · C2O 938 |

**Kiểm chống vòng.** FM-E-21 dùng khai báo, bản xuất và inventory raw thực có theo SS, không cần có file cho slot vắng. Xác định và ghim inventory FLD-E-005 tại P05/TX2 trước khi dùng ở ordinal 8 của FM-A-21. Phép đếm đủ và quyền công bố thuộc downstream. 36.enough không là điều kiện đầu vào của A-002. Đối C3T §14 và §21.

**Kiểm dependency có điều kiện.** FM-D-04 có 37 vị trí, FM-E-03 có 26. Các bảng dưới nhóm theo công dụng, không thay đổi thứ tự ở bảng chính. A009 viết tắt FLD-A-009. Dùng đúng tập áp dụng cho từng chiều hoặc measure. Cặp thiếu Timing vẫn có Δ hợp lệ. Group không có phép so cấp cặp vẫn giữ lỗi amount cấp dòng. Member thiếu căn cứ vào coverage theo eligibility, không tự tạo amount.

| FM-D-04 tại P11 · 26/34 | Field theo công dụng |
| --- | --- |
| Membership, scope và integrity | A009,A011,A010,A006,EV004,EV003,A005,A003 |
| Status | D001,EV008,EV009,EV010 |
| Money và evidence | EV005,SRC003,B001,B002,B005,B006,B003,B004,B012,B010 |
| Timing | C004,C001 |
| Context | A002,EV001 |
| Raw fields | I005,P005,I003,P003,I004,P004,I006,P006,I002,P002 |
| Assignment | A008 |

| FM-E-03 tại P15 · 33–38 | Field theo công dụng |
| --- | --- |
| Population | E001,E002 |
| Identity và assignment | A004,A006,A008 |
| Money và residual | B001,B002,B005,B006,B003,B004,B010,B011,B012 |
| Timing | C003,C004 |
| Scope, outcome, Reason | A010,D004,D006,D008,D007,D002 |
| Evidence và limitations | EV001,A012,A011,A005 |

### 25.4. Model and Interface Alignment · Phần vật lý

Mỗi dòng gom trách nhiệm xử lý, không thay thế catalog B. Theo C1O L1049–1093, I đọc đầu vào, D dẫn xuất, M membership, A audit, H lịch sử, S lưu kỹ thuật. Số cột là tổng theo bảng. Tách cột chính đã dẫn ở §25.3 khỏi cột hỗ trợ dưới đây. PK theo ID bảng, dấu cộng trong UNIQUE phân tách các khóa. Danh sách F dẫn chính xác từng FK child → parent tại B L422–531, gồm cả FK composite. IN, EV, OP, MF, DR/CM chỉ tiếp nhận, evidence, thao tác, manifest và draft/committed. Mọi ghi bền vững đi qua C4.

| Bảng | Loại · số cột | Bước và owner | Liên kết J và mục đích | Cột hỗ trợ còn lại | PK | UNIQUE | FK child | Điều kiện |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 01 `artifact` | S · 4 | 02–06, C1→C4/C2 | J07 · Kiểm byte và độ dài, tách ID artifact khỏi digest và lần giao | `a`, `digest`, `nbytes` | `a` | — | — | IN/EV, CK01, TX1. Bất biến |
| 02 `scope_version` | H · 7 | 01–05,14, BA/C1→C4/C5 | J03/J08 · Bản khai, chủ thể và liên hệ tiền nhiệm trong cùng scope_root | `scope_label`, `declaration`, `owner`, `prior_p` | `p` | `scope_root,p` | F02.1, F02.2, F02.3 | IN, CK02. Cùng root khi có predecessor |
| 03 `source_export` | I · 5 | 02,06, C1→C2 | J01/J02 · Phía, nhãn và version xuất theo khai báo gốc | `side`, `label`, `src_version`, `declaration` | `x` | — | F03.1 | IN, CK03. Phân biệt bản |
| 04 `delivery` | A · 8 | 02,20, C1→C4 | J07/J16 · Namespace, proof, view giao và liên hệ scope khi có căn cứ | `x`, `p`, `identity_ns`, `identity_token`, `proof`, `observed`, `view_key` | `d` | `identity_ns,identity_token` | F04.1, F04.2, F04.3 | IN, U04, CK04. Cần proof |
| 05 `request` | S · 6 | 01–05,20, C4→C6 | J06/J16 · Intent, binding bất biến, thao tác và trạng thái xác nhận | `q`, `intent`, `binding`, `state`, `d`, `detail` | `q` | — | F05.1 | OP, CK05. Binding bất biến |
| 06 `request_part` | S · 5 | 02,04,20, C1→C4 | J07/J16 · Một phần nguyên byte của đúng event, không bỏ event xung đột | `q`, `e`, `part`, `a`, `role` | `q,e,part` | — | F06.1, F06.2 | OP, PK06, CK06. Giữ từng payload |
| 07 `receipt` | A · 7 | 02–06, C1→C4/C2 | J07 · Mã hóa, BOM, tình trạng contract và thời điểm nhận có chứng cứ | `d`, `a`, `encoding`, `bom`, `contract_state`, `received` | `r` | `d` | F07.1, F07.2 | IN, U07, CK07, TX1 |
| 08 `raw_position` | I · 15 | 03,06–11, C1→C2/C3 | J07/J08 · Cây vị trí theo projection, ordinal và khoảng byte để đọc lại, kể cả lỗi | `r`, `parent_v`, `kind`, `ordinal`, `name`, `byte_lo`, `byte_hi`, `line_lo`, `line_hi`, `parse_error`, `source_v`, `j` | `v` | `j,locator + j,v` | F08.1, F08.2, F08.3 | IN, U08, CK08. AP01 |
| 09 `evidence_document` | I · 3 | 04, C1→C4 | J03 · Phân biệt hồ sơ theo nơi cấp, trước khi chọn version | `doc`, `issuer_namespace`, `label` | `doc` | — | — | EV, PK09. Không gộp theo EV label |
| 10 `evidence_version` | I · 9 | 04–05, C1→C4 | J03/J08 · Ghim item vào đúng byte phiếu, version và thời điểm có thể sử dụng | `doc`, `a`, `q`, `version_literal`, `predecessor_ev`, `observed`, `available`, `locator` | `ev` | `doc,ev` | F10.1, F10.2, F10.3, F10.4 | EV, CK10. Giữ bản cũ |
| 11 `evidence_item` | I · 6 | 04–11, C1→C2/C3 | J03 · Mục trong phiếu, locator cha và mục đích được khai | `ev`, `item_locator`, `parent_locator`, `purpose`, `target_literal` | `ei` | `ev,item_locator` | F11.1 | EV, U11, CK11. Item riêng |
| 12 `claim` | I · 13 | 04–16, C1→C2/C3/C5 | J03/J09 · Lời nguyên văn, phần, issuer, đối tượng và thời gian dùng theo APP1 | `ei`, `word_no`, `part`, `verbatim`, `issuer`, `side`, `target_literal`, `purpose`, `effective_from`, `effective_to`, `observed`, `available` | `c` | `ei,word_no,part` | F12.1 | EV, U12, CK12, APP1 |
| 13 `claim_change` | A · 8 | 04–05, C1/C2→C4 | J03/J08 · Dấu vết thay đổi từng phần lời và version tạo thay đổi | `ch`, `c`, `predecessor_c`, `operation`, `part`, `reason`, `locator`, `effect_ev` | `ch` | — | F13.1, F13.2, F13.3 | EV, CK13. Operation theo phần |
| 14 `manifest` | H · 10 | 05–18, C4→C2–C5 | J08 · Danh sách phiên bản rule, map, cấu hình và digest nhận diện bộ đầu vào | `p`, `rule_a`, `map_a`, `config_a`, `identity_digest`, `rule_version`, `map_version`, `config_version` | `m` | — | F14.1, F14.2, F14.3, F14.4 | MF, CK14, TX2. Bất biến |
| 15 `source_slot` | M · 8 | 05–06,14–16, C1/C4→C2/C5 | J08 · So kỳ vọng với tình trạng nhận theo phía và view của slot | `m`, `side`, `expected_ref`, `state`, `declaration`, `expectation`, `view_key` | `m,slot` | — | F15.1, F15.2, F15.3 | MF, CK15. Giữ slot vắng |
| 16 `slot_receipt` | M · 3 | 05–06, C4→C2/C5 | J08 · Membership của receipt trong slot, đối với 44 trong cùng m | `m`, `slot` | `m,slot,r` | — | F16.1, F16.2 | MF, PK16. Đối inventory |
| 17 `manifest_claim` | M · 4 | 05–16, C4→C2/C3/C5 | J08 · Lý do và quyết định chọn claim riêng ở mỗi m | `m`, `selection`, `reason` | `m,c` | — | F17.1, F17.2 | MF, CK17, APP1. Giữ disposition |
| 18 `run` | H · 6 | 05,17–20, C4→C6 | J06/J08 · Liên hệ ý định, manifest, version và lý do đánh giá lại | `q`, `m`, `rationale` | `g` | `q` | F18.1, F18.2, F18.3 | OP, U18, CK18. Kiểm K |
| 19 `attempt` | S · 7 | 05–20, C4→C6 | J06/J13 · Trình tự một lần thử, giờ bắt đầu, kết thúc, lỗi và điểm dừng | `g`, `t`, `state`, `stop_at`, `error`, `started`, `ended` | `g,t` | — | F19.1 | OP, PK19, CK19. Lỗi giữ lịch sử |
| 20 `snapshot` | H · 5 | 05–20, C4→C2–C6 | J10/J12/J13 · Dấu chốt và ràng buộc duy nhất theo attempt và run | `g`, `t`, `state`, `sealed` | `s` | `g,t + g [committed]` | F20.1 | DR/CM, U20, CK20. Chốt nguyên tử |
| 21 `source_original` | D · 4 | 07–15, C2→C3/C5 | J09 · Namespace của định danh gốc, chưa đủ để xác nhận nội dung nguyên vẹn | `side`, `namespace`, `source_key` | `o` | `side,namespace,source_key` | — | Identity, U21, CK21. Cần G |
| 22 `business_object` | D · 6 | 09–15, C2/C3→C5 | J09 · Loại và token đối tượng có chứng từ trong s, tách label và lời khai | `s`, `identity_literal`, `label`, `object_kind`, `object_token` | `s,z` | `s,object_kind,object_token` | F22.1 | DR/CM, U22, CK22, APP2 |
| 23 `recon_unit` | D · 6 | 09–19, C2→C3/C5 | J09 · Grain Unit trong s, liên hệ đối tượng và lý do giới hạn | `s`, `u`, `z` | `s,u` | `s,z [z hiện hữu]` | F23.1, F23.2 | DR/CM, CK23, U23 có điều kiện |
| 24 `candidate` | M · 4 | 08–14, C2→C3 | J09 · Phía và membership theo s, điều kiện R05/R06 ở TX3 | `s`, `side` | `s,k` | — | F24.1, F24.2 | DR/CM, CK24. R05/R06, TX3 |
| 25 `raw_review` | D · 24 | 06–15, C2/C3→C5 | J09/J10 · Lý do chưa gán, chủ thể, trạng thái tiền, thời gian và status theo record | `s`, `v`, `assignment_reason`, `owner` | `s,v` | — | F25.1, F25.2, F25.3, F25.4 | DR/CM, PK25, CK25. Một record một review tại chốt. Khi hold, giữ assignment_reason và 25.raw_review.owner cùng 45 |
| 26 `dimension` | D · 8 | 11–15, C3→C5 | J10 · Applicability, căn cứ và rule version cho từng chiều | `s`, `u`, `dim`, `applicability`, `basis_role`, `rule_key` | `s,u,dim` | — | F26.1 | DR/CM, CK26. Chính xác sáu chiều |
| 27 `pair_value` | D · 7 | 11–15, C3→C5 | J10 · Định danh đại lượng, dấu và trạng thái so sánh tại cặp | `s`, `u`, `quantity` | `s,u,quantity` | — | F27.1 | DR/CM, CK27. Payload đúng miền |
| 28 `financial_item` | D · 12 | 10–15, C3→C5 | J10 · Khoản trong namespace giao dịch, cơ sở tiền và descriptor có thể tranh chấp | `s`, `u`, `txn_ref`, `item_ref`, `item_kind`, `direction`, `currency`, `model_ref`, `state`, `item_ns` | `s,f` | `s,txn_ref,item_ns,item_ref` | F28.1, F28.2, F28.3, F28.4 | DR/CM, U28, CK28. Khoản riêng |
| 29 `outcome` | D · 6 | 12–19, C3→C5/C6 | J10 · Cùng Unit và generation cho một kết luận, DT, bước và basis | `s`, `u` | `s,u` | — | F29.1 | DR/CM, PK29, CK29. Một outcome/basis |
| 30 `reason` | D · 5 | 13–19, C3→C5/C6 | J10 · Mã, vai trò và độ chắc chắn trong cùng Unit | `s`, `u` | `s,u,code` | `s,u [primary]` | F30.1 | DR/CM, U30 primary, CK30 |
| 31 `site` | A · 13 | 06–19, C2/C3→C4/C5 | J10 · Định vị bằng typed key, path, token và nhãn vị trí | `s`, `locator`, `kind`, `v`, `c`, `u`, `dim`, `m`, `slot`, `path`, `site_token`, `ei` | `s,l` | `s,site_token` | F31.1, F31.2, F31.3, F31.4, F31.5, F31.6, F31.7 | DR/CM, U31, CK31, APP2 |
| 32 `reason_position` | M · 4 | 13–19, C3→C5/C6 | J10 · Cặp mã và vị trí phân biệt theo Unit, tách citation | `s`, `u`, `code` | `s,u,code,l` | — | F32.1, F32.2 | DR/CM, PK32. Distinct site |
| 33 `endpoint` | A · 23 | 06–19, C4→producer/C5 | J10/J12 · Chọn duy nhất payload đúng loại, cùng s và membership theo APP2 | `s`, `kind`, `identity_token`, `v`, `o`, `k`, `u`, `dim`, `code`, `l`, `f`, `z`, `m`, `slot`, `r`, `c`, `quantity`, `out_u`, `kpi`, `measure`, `member_h`, `issue` | `s,h` | `s,kind,identity_token` | F33.1, F33.2, F33.3, F33.4, F33.5, F33.6, F33.7, F33.8, F33.9, F33.10, F33.11, F33.12, F33.13, F33.14, F33.15, F33.16, F33.17, F33.18, F33.19 | DR/CM, U33, CK33, APP2 |
| 34 `basis_link` | A · 14 | 06–19, C2–C5→C4 | J10/J12 · Định danh từng lần dùng, hướng cạnh, mục đích, căn cứ và người kiểm | `s`, `edge_no`, `target`, `input`, `purpose`, `rule_key`, `mapping_key`, `note`, `producer`, `verified_by`, `verified_at` | `s,target,edge_no` | — | F34.1, F34.2 | DR/CM, CK34. I06/I13 |
| 35 `dq_issue` | A · 8 | 06–17, owner DQ→C4/C5 | J10/J11 · Phép DQ, trạng thái, ảnh hưởng và owner theo vị trí | `s`, `check_code`, `l`, `state`, `owner`, `impact`, `detail` | `s,issue` | — | F35.1 | DR/CM, CK35. AP15 |
| 36 `report_metric` | D · 15 | 14–19, C5→C4/C6 | J12 · Grain chỉ tiêu và quần thể, tử mẫu, số tiền, thời gian và lý do hoãn | `s`, `member_kind`, `state`, `numerator`, `denominator` | `s,kpi,measure` | — | F36.1 | DR/CM, CK36, TX4 |
| 37 `contribution` | M · 9 | 15–19, C5→C4/C6 | J12 · Member theo measure và quyền vào tử, mẫu, từng trị số | `s`, `kpi`, `measure`, `in_num`, `in_den` | `s,kpi,measure,h` | — | F37.1, F37.2 | DR/CM, PK37, CK37 |
| 38 `contribution_cause` | A · 8 | 15–19, C5→C4/C6 | J12 · Thứ tự nguyên nhân và liên hệ DQ hoặc dependency thiếu của member | `s`, `kpi`, `measure`, `h`, `input`, `issue`, `detail` | `s,kpi,measure,h,n` | — | F38.1, F38.2, F38.3 | DR/CM, CK38. Nhiều cause |
| 39 `request_event` | A · 6 | 01–05,20, C4→C6 | J06/J07 · Binding được trình, thời điểm và cách xử lý từng event | `q`, `e`, `presented_binding`, `seen`, `disposition`, `detail` | `q,e` | — | F39.1 | OP, PK39, CK39. Replay/conflict |
| 40 `expected_source` | I · 4 | 01–06,14, BA/C1→C4/C5 | J03/J08 · Kỳ vọng trước khi nhận, có thể tồn tại khi cả nguồn vắng | `p`, `side`, `declaration` | `expectation` | — | F40.1, F40.2 | IN, CK40. Inventory dự kiến |
| 41 `review_note` | A · 8 | 13,18–19, C3→C6 | J10/J15 · Phiếu rà từng Unit, câu hỏi, claim và nơi phát sinh nếu có | `s`, `u`, `c`, `l` | `s,u,n` | — | F41.1, F41.2, F41.3 | DR/CM, CK41. Câu hỏi có locator |
| 42 `manifest_change` | M · 2 | 05–16, C4→C2–C5 | J08 · Thao tác claim đã ghim, không hồi tố thay đổi đến sau T | `m`, `ch` | `m,ch` | — | F42.1, F42.2 | MF, PK42. Đúng operation của m |
| 43 `raw_projection` | H · 8 | 03–06, C1→C4/C2 | J07/J08 · Parser, contract và phiên bản locator xác định cách diễn giải byte | `r`, `parser_rev`, `parser_a`, `contract_rev`, `contract_a`, `locator_rev`, `state` | `j` | `r,j + r,parser_rev,parser_a,contract_rev,contract_a,locator_rev` | F43.1, F43.2, F43.3 | IN, U43, CK43. Revision riêng |
| 44 `manifest_receipt` | M · 6 | 05–16, C4→C2/C5 | J08 · Chọn projection cho từng receipt, ghi admission, lý do và proof | `m`, `admission`, `why`, `check_proof` | `m,r` | — | F44.1, F44.2, F44.3 | MF, PK44, CK44, TX2 |
| 45 `raw_ledger` | M · 6 | 06–17, C2→C4/C5 | J09/J11 · Giải trình từng vị trí bắt buộc, phần giữ chờ và ảnh hưởng | `s`, `v`, `why`, `owner`, `impact` | `s,v` | — | F45.1, F45.2 | DR/CM, PK45, CK45, TX3 |

Đối C2O L590–634 với B L368–412,1351–1395, đủ 335 cột nêu trực tiếp + 19 cột typed payload của 33.endpoint + 25.owner = 355. 25.raw_review.owner nullable cạnh assignment_reason theo B L392. Khi raw hold, bảo toàn locator, reason, owner và impact ở 45. Trách nhiệm chính I/D/M/A/H/S tương ứng 55/93/46/103/36/22. Phân loại độc lập có 95 cột chính với 191 quan hệ FM và 260 cột hỗ trợ. Có 187 cột distinct tham gia PK, UNIQUE hoặc FK child và 168 cột còn lại.

| ID | Yêu cầu và nơi kiểm | Đối chứng, giới hạn |
| --- | --- | --- |
| CK01/02/03/04 | Digest/length/bytes · predecessor khác chính `p`, root hợp lệ · side I/P · identity giao có namespace/token, view nếu biết | Byte sai encoding còn lưu · self-predecessor hoặc receipt sai phía không được xác nhận |
| CK05/06/07/08 | Miền intent/state, part có tên · BOM/contract state · vị trí đúng kind, `0≤lo≤hi`, cặp line bounds đồng hiện/vắng, locator thuộc projection | Root/field/opaque có biên rõ được giữ · biên ngược, thiếu một biên dòng hoặc parent sai projection bị phát hiện |
| CK10/11/12/13 | Evidence version không tự predecessor · item locator xác định · word ordinal/part hợp lệ · change operation và phần bị tác động theo catalog | `g.2,l.2` và issuer thiếu đều biểu diễn được · sai predecessor/operation hoặc đè hai mục thành một bị chặn |
| CK14/15/17/18/19/20 | Digest và revision đã ghim · slot side/state/expectation · selection · version label · attempt ordinal/state · sealed tương ứng state | Slot chưa nhận và attempt lỗi hợp lệ · draft mang dấu chốt bị chặn |
| CK21/22/23/24/25 | Side/namespace/gốc · object kind/token · Unit kind/scope · Candidate side · các state identity/integrity/duplicate/assignment/money/time/status độc lập, payload phù hợp | Q1 có 0 Candidate · I/2 của SC-19a giữ hold. Tạo Unit giả hoặc đổi invalid thành amount 0 vi phạm contract |
| CK26/27/28/29/30 | Sáu dimension và applicability · quantity/payload theo miền · khoản có namespace/ref, state cho phép descriptor tranh chấp và số chỉ khi đủ · miền DT/step/outcome/basis · role/certainty | J0 có phiếu · cùng item có thể tranh chấp. Hai primary hoặc elapsed ghi vào quantity tiền sai miền |
| CK31/33 | Discriminated shape B §9, tuple hiện hữu đầy đủ, payload ngoài nhánh NULL, token canonical kiểm lại qua APP2 | Cùng site có hai citation · reason-position thiếu `l` hoặc token giải sang target khác phải từ chối |
| CK34/35 | Hai selector hiện hữu, purpose/state/producer hợp lệ, mapping khi là field nghiệp vụ · DQ có check code/state | Outcome và basis có hai selector · field không thuộc kind hoặc DQ code chưa định nghĩa bị từ chối |
| CK36/37/38 | Count không âm nếu có, lý do cho withholding, flag 0/1, payload theo membership, cause ordinal và căn cứ/GAP theo loại | Một member có hai cause vẫn đếm một · count âm hoặc withheld không có lý do trái contract |
| CK39/40/41 | Event ordinal/disposition · expected source side · review note ordinal/state | Retry conflict giữ event · expected P vẫn hiện khi vắng · note thuộc sai `s` bị chặn |
| CK43/44/45 | Version/cấu hình projection và state · admission hợp lệ, cách ly cần lý do · disposition đúng miền, phần chưa xử lý/ngoài/ảnh hưởng cần lý do, owner và impact phù hợp | Hai projection lịch sử có thể cùng byte · ghi đè projection cũ, nhận `j` của receipt khác hoặc bỏ vùng mờ bị phát hiện |

| Index | Thứ tự cột | Index | Thứ tự cột |
| --- | --- | --- | --- |
| I01 | 04(x,d) | I08 | 14(p,cutoff,m) |
| I02 | 25(s,o,v) | I09 | 05(d,q) |
| I03 | 25(s,k,v) | I10 | 37(s,h,kpi,measure) |
| I04 | 24(s,u,k) | I11 | 35(s,l,check_code) |
| I05 | 32(s,l,u,code) | I12 | 36(s,publication,kpi,measure) |
| I06 | 34(s,input,input_attr,target,target_attr) | I13 | 34(s,target,target_attr,edge_no) |
| I07 | 18(m,version_label,g) | I14 | 45(v,s) |

C4 kiểm shape của 33 theo kind trước khi dùng, chỉ payload và FK phù hợp B. Kiểm CK không thay thế APP1, APP2 hay TX. Đối đủ 16 AP ở §24 trước khi chấp nhận một đường truy.

### 25.5. Bốn tuyến đối chiếu PL §12.7

| Tuyến | Từ yêu cầu đến xử lý | Từ kết quả về nguồn |
| --- | --- | --- |
| REQ-A-03 / BR-A-03 | BDR-01/02/12 → FM-A-01/03/05–07/10/22–27 → P03/07–08 → 21,25,24 | WT04, truy Candidate về mọi occurrence bằng 25/45, G/L và AP01. Kiểm replay khác giao mới, không cộng lặp |
| REQ-B-03 / BR-B-04 | BDR-05/06/07/13 → FM-A-13/14, B-07/08/11–14 → P10–11 → 28/27/26 | WT09, từ X tại 29 qua 34 về Timing. Từ r còn mở về claim Fee conflict bằng AP08, tránh quy X cho Fee |
| REQ-D-02 / BR-D-04 | BDR-15/16 → FM-D-08–11 → P13 → 30/31/32 → FM-E-11 | WT12, từ P/A/V và 37 lần hai vị trí A_VALUE qua 34 tới hai ô P. Alias có proof chỉ một site |
| REQ-E-04 / BR-E-06–07 | BDR-10/14/17/18 và 13 G → FM-A-20/21, E-18–21/03/04/17 → P05/14–18 | WT15, từ restriction 36 qua 37/38, slot và version về manifest, K, C, T và previous_s. Không hợp nếu thiếu proof giao |

### 25.6. Technical Resolution Register

T01–T17 theo C2O §32 và C2R §15.2. T12 áp diễn giải C3T §19.5 và A L215. Các ID này độc lập với prefix T chỉ bảng vật lý của B.

| ID | Cơ chế áp dụng | Bước, owner và model | Tác động cần kiểm |
| --- | --- | --- | --- |
| T01 | Tách received bytes, confirmed delivery, receipt, coverage, eligibility, publication. Xác nhận receipt chỉ sau TX1 durable completion | P01–06 C1/C4,01–07,39–40,J07 | Nhiều trạng thái cần trình nhưng tránh receipt giả |
| T02 | Lập intake inventory và expected positions trước khi đối 45, kiểm coverage byte và multiplicity | P03/06/17 C1/C2/C4,08/43–45,J08–10 | Tốn thêm lượt đọc, cần runtime proof |
| T03 | Giữ literal, state và applicability riêng, verified zero phải có evidence. Verified zero, unknown và outside phải phân biệt tại assessment, membership và metric | P06/10–16 C2/C3/C5,25–28/36–38 | Cần trình nhiều trạng thái rõ ràng |
| T04 | Truyền identity, authority, integrity và event theo grain tại J01–16 | P01–19 C1–C6,04/12/25/34 | Payload chi tiết hơn, giảm suy diễn |
| T05 | Lập tập cạnh tranh đầy đủ và phân hoạch riêng cho mỗi s | P07–09 C2,24–25,J09 | Reassessment phải tính lại tập liên quan |
| T06 | Dùng dependency theo từng dimension và từng conclusion | P10–12 C3,26–27,J10 | Nhiều nhánh hơn điều kiện chung |
| T07 | M2 integer TEXT và T1 UTC TEXT xuyên suốt, giữ payload cùng state | P10–19 C3–C6,25/27/28/36/37 | Comparator và round-trip cần kiểm |
| T08 | Resolve economic item trước khi tổng, giữ claims và member riêng. Economic item khác claim, J0 khác khoản phát sinh và khác membership coverage | P10–15 C3/C5,28/34/37,J10–12 | Cần namespace và transaction proof |
| T09 | Lưu independent finding và basis riêng với primary | P11–13 C3,26/29–32,J10 | Phải hiển thị hai quan hệ khác nhau |
| T10 | Resolve site typed và alias bằng proof trước dedup citation | P13/15 C3/C4/C5,31–34 | Alias chưa đủ proof giữ GAP |
| T11 | Tạo expected member từ bảng nghiệp vụ, đối hai chiều 37/38. Đối member nghiệp vụ giữa RAW/ORIGINAL, kiểm riêng coverage theo cặp | P14–17 C5/C4,33/36–38,J11–12 | Tốn đối tập nhưng phát hiện bỏ/nhân |
| T12 | C3 giữ mở L1 cho Unit, dimension, khoản và J0. C5 phản ánh L1, quyết định eligibility contribution, coverage, aggregation và L2/L3. C4 kiểm binding, generation và chặn commit kỹ thuật. C6 giữ đúng snapshot và restriction | P11–19 C3/C5/C4/C6, J10–15 | Cần UI truyền nguyên nhân đầy đủ |
| T13 | APP1 theo purpose, T, issuer, effectivity và operations đã ghim | P04–16 C1–C5,09–17/42,J03–12 | Cần version lineage đầy đủ |
| T14 | AP08 dùng I06/I13 và selector hai đầu, xác nhận m/s | P10–18 C3/C4/C5,33–34 | Nhiều cạnh, kiểm membership bắt buộc |
| T15 | C4 giữ q và immutable binding, chỉ retry sau khi loại trừ writer cũ. Intake recovery dùng identity thực có trước khi assessment tồn tại | P01/05/20 C4,05/19/20/39,J06/07 | Availability giảm khi thiếu proof |
| T16 | J10–12 cùng generation, C4 chỉ seal sau TX3/TX4 | P13–17 C3/C4/C5,20/26–38 | Draft lớn hơn, cần fault verification |
| T17 | C6 ghim view một s cho cả phiên đọc/export, giữ locator và restriction | P18–19 C4/C6,J13–15 | Phải kiểm bản chọn và cache/version |

<a id="s26"></a>

## 26. Carry-forward Findings and OQ

### 26.1. Ngoại lệ giữ nguyên

CHG-030 và CHG-034 giữ **Phase 3 DONE WITH APPROVED EXCEPTIONS**, **TASK-003E DONE WITH APPROVED EXCEPTION**, E-AC và P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. DS-01/SC-00/v1 frozen CHG-027. Có 18 raw, 54 biến thể và 59 snapshot. Raw projection 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. Không mở sealed actual. Các con số và mô tả dưới đây là bằng chứng lịch sử của VR L115–118 và HU, chưa tái xử lý.

| Finding | Trạng thái | Phạm vi theo VR | Tác động | Nghĩa vụ còn lại | Owner và điều kiện |
| --- | --- | --- | --- | --- | --- |
| REV-003E-07 | OPEN | 171 record evidence g lấy nhầm lời của l. Trong actual v3, evidence_engine.py lập chỉ mục theo số EV ID nên dòng sau ghi đè dòng trước. Trong evidence_checkpoint.json, SC-00/v1/EV/I2.g/3 và I2.l/4 có cùng lời của thủ kho xác nhận sáu literal nguyên vẹn. Đếm được 171 record KEEP có khóa kết thúc bằng .g mang lời này. | Mất căn cứ nhận diện Source Original ở mục g. Việc quy các occurrence về cùng gốc hoặc cùng Candidate có thể sai dù bản xuất nguyên vẹn. | Đối chiếu riêng từng mục g và l theo EV ID, item, dòng nguồn và snapshot. Kiểm lại đủ 171 record bị ảnh hưởng, cả hai mục khi dùng chung EV ID và các liên kết Source Original/Candidate phụ thuộc. | Chủ phiếu, C1 và E kiểm item g/l khi PO cấp quyền |
| REV-003E-08 | OPEN | 88 record thiếu issuer riêng. Trong evidence_checkpoint.json của v3, issuer_literal là null ở 22 ADD, 61 REPLACE và 5 CONFLICT. Một ví dụ là SC-08a/v1/EV/P2.fa/31. | Không xác định được người phát hành ở cấp record qua trường issuer. Dùng issuer kế thừa có thể gán sai thẩm quyền cho lời mới, thay thế hoặc tranh chấp. | Đối chiếu cả 88 record với phiếu và vị trí của từng lời. Kiểm issuer riêng, phạm vi và hiệu lực theo từng thao tác. Nếu phiếu chưa xác định được issuer, ghi rõ thiếu căn cứ và giữ các kết luận phụ thuộc ở trạng thái mở. | Chủ phiếu và BA xác minh issuer, E kiểm APP1 |
| REV-003E-09 | OPEN | Một số source receipt kế thừa sai scope, version hoặc số dòng từ bộ chuẩn. Ví dụ, SC-01a/v1/EV/I.rc/1 ở v3 còn ghi scope A-12 và 9 lần ghi. Raw inventory v1 xác nhận SC-01a/v1/I thuộc A-12/SC-01a và có 2 dòng vật lý gồm header và 1 dòng dữ liệu. | Receipt có thể xác nhận nhầm bản hoặc nhầm độ đầy đủ của nguồn. Coverage và quyết định công bố theo kỳ có thể sai. Ví dụ này xác minh lỗi scope và số dòng · tổng số receipt bị ảnh hưởng chưa được chốt. | Rà toàn bộ receipt theo phía, scope, kỳ, T và version của từng snapshot. Đối chiếu digest, số dòng và bản nhận với raw inventory, phân biệt header-only, nguồn vắng và vùng chưa parse. Kiểm riêng cả bốn biến thể có v2. | Chủ nguồn và custodian kiểm receipt từng s. PO quyết phạm vi |
| REV-003E-10 | OPEN | Chưa hoàn thành kiểm chứng nghiệp vụ toàn trình, bốn đầu ra và 13 nhóm KPI. Tệp coverage.json của v3 ghi business = NOT_RUN cho 59/59 snapshot. V2 chỉ có assessment và KPI sơ bộ cho SC-00. | Tính đúng của membership, khoản, vị trí, outcome, KPI và trạng thái công bố còn chưa được kiểm chứng. P3-AC-05 vẫn NOT_VERIFIED. | Sau khi PO cấp quyền, hoàn tất business actual trong phạm vi từng snapshot, gồm bốn đầu ra và 13 nhóm KPI của bộ chuẩn. Khóa actual trước khi đối chiếu expected theo cùng scope/C/T/version, từ từng thành phần đến tổng và trạng thái công bố. | PO quyết custody, bên kiểm độc lập đối actual đã khóa với oracle |

### 26.2. OQ chưa quyết định

Theo HU L169–181 và C2O §34, giữ nguyên output trực tiếp và bên nhận từ nguồn. Tác động bổ sung chỉ để thiết kế bảo toàn đường đọc. Các ký tự output theo §25.1. Quyết định mở rộng hoặc thay đổi thuộc PO.

| OQ | Trạng thái | Phạm vi | Chủ thể và thẩm quyền | Hạn chế | Output gốc | Receiver gốc | Ảnh hưởng và receiver bổ sung |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OQ-F-01 | OPEN | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. | RT | C/D | RET, C/D/E |
| OQ-F-02 | OPEN | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. | RE | C/D | RE, C/D/E |
| OQ-F-03 | OPEN | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. | RE | C/D | RE, C/D |
| OQ-F-04 | OPEN | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. | EB | D/F | B và bàn giao E, D/F |
| OQ-F-05 | OPEN | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. | ET | D/F | ETB, D/F |
| OQ-F-06 | OPEN | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. | E | D | E, C/D |
| OQ-F-07 | OPEN | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. | TB | B/C/D | BT, C/D/E |
| OQ-F-08 | OPEN | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. | RTB | B/C/D | RTB, C/D/E |
| OQ-F-09 | OPEN | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. | B | C/D | B, C/D/E |
| OQ-F-10 | OPEN | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. | TB | B/C/D | B và trace T, C/D/F |
| OQ-F-11 | OPEN | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. | RET | B/C | RET, C/E |
| OQ-F-12 | OPEN | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. | RETB | B/C/D | RETB, C/D/E |
| OQ-F-13 | OPEN | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. | RETB | B/C/D | RETB, C/D/E |

### 26.3. GAP và nghĩa vụ còn lại

Các đáp ứng thiết kế định vị nơi phòng ngừa lỗi. Chúng không đóng finding hay thay đổi quyền. C2R §15.3 bổ sung điều kiện kiểm. Nếu cần thay đổi business semantics hoặc model, dừng phần đó và trình PO.

| GAP | Nội dung | Đáp ứng tại C | Hạn chế và rủi ro | Bên nhận, thẩm quyền và việc còn lại |
| --- | --- | --- | --- | --- |
| G01 | AP01, canonical đã xác nhận | §7 P03/06/18, U08(j,locator). Giữ AP01 theo j, kể cả projection bổ sung | Không lookup chỉ bằng r | E, hai projection, không cần PO mới |
| G02 | Cardinality B R05/R06 | §11 P08–09/17, draft khác chốt | Completeness chỉ tại TX3 | E, WT17 |
| G03 | AP08, canonical đã xác nhận | §24 P10–18, I06/I13 | Không bỏ selector | E, S1–S8 |
| G04 | Discrepancy tài liệu | RTM L30 và B L1420, giữ BR-C-04 | Không ảnh hưởng nghĩa BR-C-04 | F, bảo toàn căn cứ hiện hành |
| G05 | Reference lịch sử Class D | B L1552, CK507 và B §29 | Không có Class D mới | E/F, runtime pending |
| G06 | DQ-02.1 fixture limitation | §§7,9 P03/06 | V05–07 lịch sử, SC-18 chỉ bổ trợ âm | E, PO nếu bổ sung fixture |
| G07 | OQ source interpretation | §26.2 tách direct và bổ sung | Không loại output/receiver có căn cứ | C/D/E/F, OQ vẫn mở |
| G08 | REV-003E-07 OPEN | §8 P04/07 phân giải g/l | 171 record chưa được xử lý lại | PO cấp quyền riêng, E/F kiểm sau |
| G09 | REV-003E-08 OPEN | §8 P04/05/10 kiểm APP1. Issuer xác nhận J0 thuộc APP1, vẫn giữ finding lịch sử | 88 record thiếu issuer | Chủ phiếu/PO, E/F |
| G10 | REV-003E-09 OPEN | §6 P02/05/06 đối theo scope. Receipt không suy nguyên coverage hoặc scope | Population bị ảnh hưởng chưa biết | Chủ nguồn/custodian/PO |
| G11 | REV-003E-10 OPEN | §27 giữ độc lập evidence | Independent business verification 0/59 | PO cấp quyền riêng |
| G12 | Historical evidence gap | §27 không mở rộng fixture | 154 UAT không có direct fixture | E/F, PO nếu mở rộng |
| G13 | Fractional timing evidence | §15 P10/11 comparator exact | Fractional cases Class C | E, không tự tạo expected |
| G14 | SC-16 và post-lock evidence | §§20,27 P14–16 đối overlap | Chi tiết subreport và stimuli cần kiểm đúng nguồn | E/F, PO nếu bổ sung chứng cứ |
| G15 | OQ01–03 OPEN | §§16–17 P10–12 | Chưa có dictionary/SLA/cancellation policy thật | Chủ nguồn/PO, C/D |
| G16 | OQ04–06 OPEN | §§18,20 P13/18–19 | Chưa quyết người nhận, phương thức, ưu tiên thật | D/F và PO |
| G17 | OQ07–10 OPEN | §§20–21 P05/14–16/18 | Chặn hợp không đủ proof, midpoint và hồi tố | BA/PO, C/D/E/F |
| G18 | OQ11–13 OPEN | §§10–15 P07–11 | Không suy quy ước thực địa | Chủ nguồn/PO |
| G19 | Conditional dependency | §25.3 P11/15 theo phép dùng. FM-E-03 và FM-D-04 tiếp tục conditional | Không biến tất cả input thành eligibility | E, đối dependency |
| G20 | Raw interval completeness | §7 P03/06/17 đối tập. TX1 inventory và TX3 ledger đối theo nguồn độc lập | Chưa có runtime proof | E, gap/overlap/multiplicity |
| G21 | Claim operation và late evidence | §8 P04/05/20 bảo toàn bản | Hiệu lực sai có thể hồi tố | E, kiểm version |
| G22 | TX3/TX4 và visibility | §22 P13–18 TX3/4. Chốt generation giữ cùng TX3/TX4 | Cần fault injection runtime | E, ID-7 |
| G23 | Retry, conflict, stale writer | §23 P20 ID và RC. Recovery bổ sung IR01–14 | Không tiếp tục khi thiếu ownership proof | E, ID-1–7 và RC01–21 |
| G24 | VER1 runtime | B L906 và §30. Writer recovery và durability chờ runtime proof | Driver, FK, restore, performance chưa kiểm | E lập kiểm chứng, F đối giới hạn, phase triển khai cung cấp kết quả |
| G25 | Downstream responsibility | §30 P18–20 | D/E/F chưa được triển khai | D/E/F kiểm luồng, nợ runtime và bàn giao |
| G26 | Business/model escalation có điều kiện | §18 P11–16 F5 | Giữ mở phần vượt authority | PO khi thực sự phát sinh |
| G27 | Ba clarification đã được PO chấp nhận | §§17–20,27–29 CF-004C-01–03 | Phải bảo toàn qua các bước sau | D/E/F kiểm U6, U8 và WT07,09–13 |

<a id="s27"></a>

## 27. Design Walkthrough Verification

### 27.1. Biên chứng cứ

| Class | Nội dung | Có thể chứng minh | Giới hạn |
| --- | --- | --- | --- |
| A | Approved requirements | Quy tắc, hợp đồng và điều kiện đã được PO duyệt | Chưa chứng minh runtime |
| B | Frozen business expected | Expected cụ thể tại đúng scenario/version và thuộc tính | Không suy rộng sang thuộc tính khác |
| C | Technical counterexamples | Khả năng phát hiện hoặc ngăn sai lệch ở cấp thiết kế | Chưa chứng minh phần mềm xử lý đúng |
| D | Future implementation evidence | Kết quả chạy thực tế trên input, version và môi trường xác định | Chỉ tồn tại khi được phép triển khai và thu chứng cứ |

Mỗi mệnh đề quy tắc dùng A. Mệnh đề expected chỉ dùng B theo bảng snapshot bên dưới. Phản ví dụ và cơ chế phát hiện lỗi dùng C. Các kết quả PASS dưới đây là đối chiếu thiết kế của Codex. Không có kiểm chứng D. Không mở rộng W sang biến thể. Câu hỏi sau triển khai chuyển TASK-004E và phase thực thi khi PO cho phép.

**Lịch sử C.3** theo C3R và C3T gồm 297 PASS giữ nguyên, 68 PARTIAL và 16 NOT_VERIFIED đã chuyển PASS. Tổng 381 PASS và 1 PARTIAL trên 382 assertion. WT02 và S02 cùng trỏ **một** giới hạn receipt SC-01a/v1 do REV-003E-09, không cộng hai lần. Việc xác minh cơ chế phát hiện ở C.4 không khôi phục chứng cứ lịch sử đó.

### 27.2. Verification Register · WT01–WT22

Đơn vị ở bảng này là nhóm WT. Mỗi dòng ghi điều kiện, expected có nguồn, quan sát trên hợp đồng và công việc còn lại. Đối PL L1920–1935,1941–1946 và C3R L1721–1856. Dùng ký hiệu ngắn cho BR và số bảng B. Đối AC tại §28.2. Sai bất cứ thuộc tính bắt buộc nào trong phạm vi kiểm là lỗi của nhóm.

| WT | Input và nguồn | Rule và model | Expected trong giới hạn nguồn | Lần trên C và quan sát | Class | AI thiết kế | Nợ thực thi cho E |
| --- | --- | --- | --- | --- | --- | --- | --- |
| WT01 | Happy path, SC-00/v1 S1. I/2 và P/5 có `0012`, H/G/L/X/M đầy đủ. PACK 249,262 | A01–03, B01–03, C01–03, D01–03, DQ04–08. B08,23–29,37 | Giữ ID, cặp 1:1, sáu chiều sạch, DT06 S, truy đến contribution. Intake đến KPI | §§6–13,16–19,24 · `0012`, 1:1, sáu chiều, DT06/S và một contribution Unit | A+B | PASS | Runtime cần ingestion và end-to-end |
| WT02 | SC-01a/b, 02a/e v1. Header-only, mã `0012`/`12`, thiếu H hoặc mã. PACK 335–337,341 | A01/02, DQ01/05, DT04. B15,23–25,29–32 | Tách thiếu đối ứng, thiếu hệ mã và thiếu reference tại C2/C3 | §§6–7,10–11,18 · Header-only, `0012`/`12`, thiếu H, thiếu reference phân biệt đúng. Theo ca có M_NO_P, M_NO_I, M_KEY hoặc M_REF | A+B | PARTIAL · S02 | Runtime kiểm literal và missing counterpart |
| WT03 | SC-02b/c/d, 04a/b v1. Nhóm cạnh tranh, cùng reference và sự kiện khác nhau. PACK 338–340,344–345 | A01–05, DQ04/05, DT03/04. B21–26,29–32 | Giữ 1:2, 2:1, 2:2. SC-04a X độc lập do ghi thừa, SC-04b U | §§10–11,17–18 · Không chọn 1:N, giữ ghi thừa và sự kiện độc lập | A+B | PASS | Runtime kiểm permutation và partition |
| WT04 | SC-03a/b v1. Nhập lại nguyên vẹn và thay đổi nội dung. PACK 342–343 | A03/05, DQ04.1, DT06/04. B08,21,24–25,45 | a có hai occurrence I và một Candidate I. b giữ nhóm 1:2, M_MULTI và DUP_CHANGED, hoãn đại diện | §§10–11,19 · Redelivery nguyên vẹn một Candidate, đổi nội dung giữ các bản | A+B | PASS | Runtime kiểm redelivery và identity |
| WT05 | SC-05/v1→v2. L/X mới chỉ sẵn tại t1. PACK 193,346 | A03, D05, E06, DQ07/10, DT04/06. B14–25,37,42–45 | v1 nhóm U, ba Candidate, B=0/1. v2 một cặp S, B=1/1. Đọc lại v1 giữ nguyên | §§10–11,21,23 · Membership thay đổi khi L/X mới, lịch sử giữ nguyên | A+B | PASS | Runtime cần reassessment và isolation |
| WT06 | SC-06, 07a/c v1. ±1 VND, thiếu M, khác currency. PACK 347–348,350 | B01–03, E04, DQ02/06, DT03/04. B25–27,36–38 | ΣΔ=0, Σabs(Δ)=2 ở SC-06. Giữ thiếu/ngoài miền tại 07a/c | §§13,19 · ±1 đều sai, signed sum 0, absolute sum 2, phân biệt missing/outside | A+B | PASS | Runtime kiểm arithmetic, sort và aggregation |
| WT07 | SC-00 F1/F2 và SC-08a/v1. Hai khoản riêng, một khoản nhiều phiếu. PACK 253–254,266–267,324,351 | B04/05, E04, DQ04.2, DT05. B12,27–28,34,37 | W có hai khoản 1000. SC-08a có một khoản 5000, hai claim, J0, residual 0 | §§14,17,19 · Fee đúng identity, J0 và classification, W có DT05 | A+B | PASS | Runtime kiểm joins và deduplication |
| WT08 | SC-07b, 08b/d v1. Thiếu F/J, fee tranh chấp, adjustment tranh chấp. PACK 349,352,354 | B04/05, D02/03, DQ01/03/07, DT04. B12–13,26–28,34 | Không suy Fee=500. Không xác nhận r giữa các giả thiết 0/2000 hoặc +200/−200 | §§14,18–19 · Không suy Fee, không chọn r thuận lợi, tách F/J | A+B | PASS | Runtime kiểm conflict và authority |
| WT09 | SC-08c/v1 và SC-09/v1→v2. PACK 353,355 | B01/04, C03, D03, DQ03/07, DT03/04. B26–34 | SC-08c X do +172801 giây, primary E_CONFLICT, additional T_OUT. SC-09 rút Δ khi M tranh chấp | §§12–18,21 · X do Timing độc lập và rút Δ khi M conflict | A+B | PASS | Runtime kiểm dependency và reassessment |
| WT10 | SC-10a–d, SC-11a–e v1. PACK 356–364. B§12.3 cho phần lẻ | C01–04, E05, DQ08, DT03/04/06. B08,25–27,36 | Hai biên trong, hai phía ±172801 ngoài, thiếu zone/giờ/lịch/event giữ mở, SC-11e +2 giây và ngày riêng | §§15,19 · Biên ±172800, lỗi zone/event và ngày riêng | A+B+C | PASS | Runtime kiểm UTC round-trip và precision |
| WT11 | SC-12a–f, trong đó 12b v1/v2. PACK 365–370 | D01–03, DQ06/07, DT01/03/04/06. B12,17,25–26,29 | UNKNOWN, S_DIFF, S_NONFINAL, MODEL_GAP và thay đổi theo hiệu lực đúng từng ca | §§16–18,21 · Mapping theo thời điểm, UNKNOWN, B, MODEL_GAP | A+B | PASS | Runtime kiểm 16 mapping và 25 tổ hợp |
| WT12 | SC-00 X1, SC-13, 14a/b v1. PACK 268,281–283,371–373,394 | D02/04/05, E03, DQ11.2, DT03/04/01. B29–34,37,41 | X1 có ba Reason. A_VALUE ở hai vị trí. Alias u/7 chỉ một site. q có thể thiếu primary. Phát hiện primary bị mất ở bản lỗi | §§17–19,24 · Role, site alias, P/A/V và thiếu primary | A+B | PASS | Runtime kiểm drill-down và lỗi trên bản sao sau actual lock |
| WT13 | SC-00 Q1/O1 và SC-19a/v1. PACK 257–258,270–271,399–407 | A02, D03, E01/07, DQ09/11, DT01/02/04. B22–25,45 | Q1/O1 có Scope Unit rỗng theo chứng từ. I/2 tại 19a giữ chờ, không có Unit. P/2 thành UP, B=0/1 trên phần rà | §§11,17–20 · Scope Unit rỗng khác raw hold không Unit | A+B | PASS | Runtime kiểm ledger và publication |
| WT14 | SC-15a/b, SC-18a–e v1. PACK 374–375,381–385,409–417 | E06/07, DQ01/02/09. B01,07–08,15,35,40,43–45 | Kỳ rỗng có xác nhận khác thiếu P. Header lỗi, 5/7 ô, quote hỏng giữ đúng byte/vùng. Không suy số occurrence vùng mờ | §§6–7,20 · Kỳ rỗng, nguồn thiếu, header/record/opaque khác nhau | A+B | PASS | Runtime kiểm parser, BOM, encoding, file 0 byte bằng ca được cấp riêng |
| WT15 | SC-00/W, SC-16a/b/c và 17a/b. PACK 311–327,376–380,395 | E01–07, DQ09/10/11. B14–20,23,33–38 | Đối 13 KPI ở W. Chỉ hợp scope khi chứng minh member/version. Giữ 1/3 chính xác và 1/32 khi midpoint mở | §§19–21,24 · Overlap, version, exact ratio và midpoint mở | A+B | PASS | Runtime kiểm aggregate và presentation |
| WT16 | SC-19b/c v1. PACK 387–388,396–397,418 | D05, E07, DQ11.1, TX3. B08,25,31,35,45 | Thiết kế phát hiện locator bị thay, member trùng và vùng byte thiếu dù tổng dòng không đổi | §§7,11,22 · Multiset và interval phát hiện thiếu/lặp | A+B | PASS | Runtime cần fault injection trên bản sao sau actual lock |
| WT17 | AP01 và R05/R06. Một receipt, hai projection, cùng locator. B§24.2 dòng 1573–1575 | A03, D05, DQ10/11, B07–08,24–25,43–45 | Đọc đúng `j` đã ghim, draft cho phép membership chưa đủ, TX3 kiểm completeness | §§7,11,22,24 · j0/j1 theo 44. R05/R06 ở draft cho phép Candidate 0 occurrence và chưa gán Unit. TX3 đòi 1..n cùng phía và đúng 1 Unit, occurrence vẫn 0..1. Scope có proof được rỗng | A+C | PASS | Runtime kiểm parser revision, FK và TX3 |
| WT18 | Evidence integrity. EV-013/g.n và l.n, thiếu issuer, claim đến muộn. PACK 39–40, B§14, VR115–116 | A03, B04, DQ03/07, B09–13,17,34,42 | Giữ riêng item, claim và purpose. Chặn kết luận phụ thuộc khi thiếu authority, giữ lịch sử cutoff | §§8,14,21 · ADD/KEEP/REMOVE/REPLACE/CONFLICT theo part. APP1 loại claim thiếu issuer và available sau T. 11 tách g/l | A+B+C | PASS | Runtime kiểm evidence import và history |
| WT19 | AP08 regression S1–S8. B§23.4 dòng 1526–1533 | D05, E03/07, DQ11, B11–12,17,29–38,42 | Truy field-level hai chiều theo I06/I13, đúng selector và snapshot | §§24–25 · S1–S8 phân biệt input_attr, target_attr, edge_no theo s. Kiểm I06 → I13 và ngược lại | A+C | PASS | Runtime kiểm query và join correctness |
| WT20 | ID-1/2/3 và payload conflict. A655–657, B1584–1587, 1593–1695 | D05, DQ10, TX1/2, B05–07,18–20,39 | Double-submit không tạo lặp. Refresh và mất session chỉ đọc lại. Mất phản hồi trả kết quả bền vững. Binding khác bị từ chối | §§6,21–23 · 05/06/39 giữ payload conflict. ID-1/2/3 tra trạng thái bền vững, IR06/07 trả cùng xác nhận, không yêu cầu s khi intake | A+C | PASS | Runtime kiểm UI/CLI, lost response và concurrent submit |
| WT21 | ID-4/5/6. A658–660, B1696–1824 | A03, E06, DQ04/10, TX1–4, B04–07,14–20,37 | Safe retry dùng attempt phù hợp. Hai giao thật cùng digest giữ hai receipt. New assessment cùng input có version mới | §§21–23 · ID-4 thay t,s sau safe stop. ID-5 hai d/r. ID-6 đổi version, kiểm previous_s và đọc bản cũ | A+C | PASS | Runtime kiểm writer, retry và reassessment |
| WT22 | ID-7, stale attempt, incomplete generation và mixed-version risk. A661, B1825–1871 | D05, E06/07, DQ10/11, TX3/4, B19–20,26,29,34–38 | Dừng giữa J10–J12 không phát hành bộ dở. J13 chỉ thấy bản được phép. Writer cũ không được chốt thay attempt hợp lệ | §§20–23 · ID-7 dừng giữa J10–12 hoặc stale writer thì C4 cấm seal, không ghép view khác s. Chỉ status hoặc bản committed được phép | A+C | PASS | Runtime cần crash, concurrency, atomicity và isolation tests |

WT02 bảo toàn phân biệt header-only với missing, literal 0012 với 12, thiếu H với thiếu reference. Với S02, PACK L86,182,335 và RTM L622 cho biết đã giao P chỉ có header, I/2 là single, DT04 INCONCLUSIVE, M_NO_P và phép so cấp cặp NA khi receipt hợp lệ. Cơ chế và frozen expected có căn cứ. Không thể xác nhận receipt lịch sử S02 từ projection, do VR L117 lệch scope và số dòng. WT14 phân biệt riêng đối chứng kỹ thuật file 0 byte với biến thể frozen. WT21 kiểm cơ chế A/C, chứng cứ B chỉ nằm ở phiên bản được dẫn. CF-004C-03 nối C-AC-06 với WT07 (DT05), WT09–13 (basis độc lập, biên thời gian, status, Reason và scope).

### 27.3. Register theo snapshot

L của PACK/RTM ở mỗi dòng định giới hạn kiểm. Đọc các số WT theo bảng trên để lấy locator của cơ chế và nghĩa vụ E. W cho bốn output và 13 KPI. V giới hạn ở thuộc tính nêu rõ. H giữ các bản lịch sử. R có bảng riêng. P chỉ kiểm trình bày. F cho phép đánh giá khả năng phát hiện, chỉ được tiêm lỗi trên bản sao output sau actual lock khi được cấp quyền riêng. SC-14b, SC-19b/c chưa được tiêm lỗi. SC-17b không định quy ước midpoint.

| ID | Snapshot | WT | PACK/RTM | Assertion giới hạn | Loại | Class của đối chứng | AI đối chiếu |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01 | SC-00/v1 | 01,07,12,13,15 | 238–327/621 | 18 raw,10 Unit,4 output,13 KPI | W | B đúng thuộc tính | PASS |
| S02 | SC-01a/v1 | 02 | 335/622 | Header-only, U/M_NO_P khi đủ receipt | V | B đúng thuộc tính | PARTIAL · receipt |
| S03 | SC-01b/v1 | 02 | 336/623 | 0012 khác 12, M_NO_I | V | B đúng thuộc tính | PASS |
| S04 | SC-02a/v1 | 02 | 337/624 | Thiếu H, hai U/M_KEY | V | B đúng thuộc tính | PASS |
| S05 | SC-02b/v1 | 03 | 338/625 | 1:2 U/M_MULTI | V | B đúng thuộc tính | PASS |
| S06 | SC-02c/v1 | 03 | 339/626 | 2:1 U/M_MULTI | V | B đúng thuộc tính | PASS |
| S07 | SC-02d/v1 | 03 | 340/627 | 2:2 U/M_MULTI | V | B đúng thuộc tính | PASS |
| S08 | SC-02e/v1 | 02 | 341/628 | Thiếu reference, U/M_REF | V | B đúng thuộc tính | PASS |
| S09 | SC-03a/v1 | 04 | 342/629 | Hai occurrence I, một Candidate I | V | B đúng thuộc tính | PASS |
| S10 | SC-03b/v1 | 04 | 343/630 | M_MULTI, DUP_CHANGED | V | B đúng thuộc tính | PASS |
| S11 | SC-04a/v1 | 03 | 344/631 | X do ghi thừa độc lập | V | B đúng thuộc tính | PASS |
| S12 | SC-04b/v1 | 03 | 345/632 | Hai sự kiện, không DUP_TRUE | V | B đúng thuộc tính | PASS |
| S13 | SC-05/v1 | 05 | 346/633 | Ba Candidate, B=0/1 | H | B đúng thuộc tính | PASS |
| S14 | SC-05/v2 | 05 | 346/634 | L/X mới, B=1/1, giữ v1 | H | B đúng thuộc tính | PASS |
| S15 | SC-06/v1 | 06 | 347/635 | ±1,ΣΔ=0,Σabs=2 | V | B đúng thuộc tính | PASS |
| S16 | SC-07a/v1 | 06 | 348/636 | Thiếu M, 0/1/0 | V | B đúng thuộc tính | PASS |
| S17 | SC-07b/v1 | 08 | 349/637 | Thiếu F/J, U/F_MISSING | V | B đúng thuộc tính | PASS |
| S18 | SC-07c/v1 | 06 | 350/638 | Khác currency, Δ ngoài miền | V | B đúng thuộc tính | PASS |
| S19 | SC-08a/v1 | 07 | 351/639 | Hai phiếu một Fee, r=0 | V | B đúng thuộc tính | PASS |
| S20 | SC-08b/v1 | 08 | 352/640 | F conflict, r=0/2000 giả thiết | V | B đúng thuộc tính | PASS |
| S21 | SC-08c/v1 | 09 | 353/641 | X do Timing, E_CONFLICT/T_OUT | V | B đúng thuộc tính | PASS |
| S22 | SC-08d/v1 | 08 | 354/642 | F đủ, J conflict | V | B đúng thuộc tính | PASS |
| S23 | SC-09/v1 | 09 | 355/643 | X/A_DIFF,+1 | H | B đúng thuộc tính | PASS |
| S24 | SC-09/v2 | 09 | 355/644 | Rút Δ, U/E_CONFLICT | H | B đúng thuộc tính | PASS |
| S25 | SC-10a/v1 | 10 | 356/645 | +172800 trong | V | B đúng thuộc tính | PASS |
| S26 | SC-10b/v1 | 10 | 357/646 | +172801 ngoài | V | B đúng thuộc tính | PASS |
| S27 | SC-10c/v1 | 10 | 358/647 | −172800 trong | V | B đúng thuộc tính | PASS |
| S28 | SC-10d/v1 | 10 | 359/648 | −172801 ngoài | V | B đúng thuộc tính | PASS |
| S29 | SC-11a/v1 | 10 | 360/649 | Thiếu zone | V | B đúng thuộc tính | PASS |
| S30 | SC-11b/v1 | 10 | 361/650 | Thiếu giờ | V | B đúng thuộc tính | PASS |
| S31 | SC-11c/v1 | 10 | 362/651 | 30/02 invalid | V | B đúng thuộc tính | PASS |
| S32 | SC-11d/v1 | 10 | 363/652 | Khác event | V | B đúng thuộc tính | PASS |
| S33 | SC-11e/v1 | 10 | 364/653 | +2s, ngày I tháng 11 | V | B đúng thuộc tính | PASS |
| S34 | SC-12a/v1 | 11 | 365/654 | P UNKNOWN | V | B đúng thuộc tính | PASS |
| S35 | SC-12b/v1 | 11 | 366/655 | B tại 09:30, X/S_DIFF | H | B đúng thuộc tính | PASS |
| S36 | SC-12b/v2 | 11 | 366/656 | SP mới, S, giữ v1 | H | B đúng thuộc tính | PASS |
| S37 | SC-12c/v1 | 11 | 367/657 | B xác nhận khác nghĩa | V | B đúng thuộc tính | PASS |
| S38 | SC-12d/v1 | 11 | 368/658 | FAILED cuối cùng | V | B đúng thuộc tính | PASS |
| S39 | SC-12e/v1 | 11 | 369/659 | PENDING, U/S_NONFINAL | V | B đúng thuộc tính | PASS |
| S40 | SC-12f/v1 | 11 | 370/660 | Thiếu policy, MODEL_GAP | V | B đúng thuộc tính | PASS |
| S41 | SC-13/v1 | 12 | 371/661 | A_VALUE P/A/V=0/1/2 | V | B đúng thuộc tính | PASS |
| S42 | SC-14a/v1 | 12 | 372,394/662 | Review 3/2/1/4 | V | B đúng thuộc tính | PASS |
| S43 | SC-14b/v1 | 12 | 373,394/663 | Mất primary, giữ relation | F | B stimulus, C phát hiện | PASS |
| S44 | SC-15a/v1 | 14 | 374/664 | Ω=0, B=0/0 | V | B đúng thuộc tính | PASS |
| S45 | SC-15b/v1 | 14 | 375/665 | Nguồn 1/2, hoãn toàn kỳ | V | B đúng thuộc tính | PASS |
| S46 | SC-16a/v1 | 15 | 376/666 | Union, B=1/3 | V | B đúng thuộc tính | PASS |
| S47 | SC-16b/v1 | 15 | 377/667 | Thiếu proof overlap | V | B đúng thuộc tính | PASS |
| S48 | SC-16c/v1 | 15 | 378/668 | Báo cáo theo bản đã ghim | H | B đúng thuộc tính | PASS |
| S49 | SC-16c/v2 | 15 | 378/669 | Khác version, giữ riêng | H | B đúng thuộc tính | PASS |
| S50 | SC-17a/v1 | 15 | 379,395/670 | 1/3 mỗi lớp, display 99,99% | V | B đúng thuộc tính | PASS |
| S51 | SC-17b/v1 | 15 | 380,395/671 | 1/32=3,125%, midpoint mở | P | B trình bày | PASS |
| S52 | SC-18a/v1 | 14 | 381,413/672 | Thiếu currency | V | B đúng thuộc tính | PASS |
| S53 | SC-18b/v1 | 14 | 382,414/673 | Header amount lặp | V | B đúng thuộc tính | PASS |
| S54 | SC-18c/v1 | 14 | 383,415/674 | 5 ô, giữ I/2 | V | B đúng thuộc tính | PASS |
| S55 | SC-18d/v1 | 14 | 384,416/675 | 7 ô, giữ I/2 | V | B đúng thuộc tính | PASS |
| S56 | SC-18e/v1 | 14 | 385,417/676 | Opaque đến EOF | V | B đúng thuộc tính | PASS |
| S57 | SC-19a/v1 | 13 | 386,399–407/677 | I hold, UP duy nhất, B phần rà 0/1 | R | B đúng thuộc tính | PASS |
| S58 | SC-19b/v1 | 16 | 387,396/678 | P/2 lặp, P/3 mất | F | B stimulus, C phát hiện | PASS |
| S59 | SC-19c/v1 | 16 | 388,397,418/679 | Giao P/2, mất [172,175) | F | B stimulus, C phát hiện | PASS |

### 27.4. Lịch sử UAT và phạm vi fixture

| Họ | Dải ID tại RTM L408–613 | Tổng | Trực tiếp | Không trực tiếp | ID có fixture và scenario |
| --- | --- | --- | --- | --- | --- |
| A | UAT-A01–UAT-A17 | 17 | 2 | 15 | A13 → SC-01b, A16 → SC-02a |
| B | UAT-B01–UAT-B26 | 26 | 2 | 24 | B21 → SC-08a, B26 → SC-08b |
| C | UAT-C01–UAT-C25 | 25 | 8 | 17 | C05 → SC-10a, SC-10b, SC-10c, SC-10d, C06 → SC-10a, SC-10b, SC-10c, SC-10d, C07 → SC-10a, SC-10b, SC-10c, SC-10d, C09 → SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, C13 → SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, C14 → SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, C17 → SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, C25 → SC-10a, SC-10b, SC-10c, SC-10d |
| D | UAT-D01–UAT-D62 | 62 | 12 | 50 | D20 → SC-04a, D28 → SC-08c, D41 → SC-09, D44 → SC-12c, SC-12d, SC-12e, SC-12f, D45 → SC-12c, SC-12d, SC-12e, SC-12f, D51 → SC-12a, D56 → SC-12c, SC-12d, SC-12e, SC-12f, D57 → SC-13, D59 → SC-12b, D60 → SC-05, D61 → SC-12c, SC-12d, SC-12e, SC-12f, D62 → SC-03b |
| E | UAT-E01–UAT-E51 | 51 | 9 | 42 | E11 → SC-15a, E28 → SC-07c, E37 → SC-17a, SC-17b, E40 → SC-00, E43 → SC-15b, E44 → SC-16a, SC-16b, SC-16c, E49 → SC-14a, E50 → SC-07a, E51 → SC-14b |
| F | UAT-F01–UAT-F25 | 25 | 19 | 6 | F03 → SC-06, F04 → SC-10a, SC-10b, SC-10c, SC-10d, F06 → SC-08c, F07 → SC-09, F08 → SC-01a, F09 → SC-02b, SC-02c, SC-02d, F10 → SC-03a, F11 → SC-03b, F12 → SC-04a, F13 → SC-04b, F14 → SC-02a, SC-02e, F15 → SC-07a, SC-07b, F16 → SC-12c, SC-12d, SC-12e, SC-12f, F18 → SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, F19 → SC-05, F20 → SC-13, F23 → SC-15a, SC-15b, F24 → SC-16a, SC-16b, SC-16c, F25 → SC-00 |

Giữ 206 ID lịch sử, 52 có fixture trực tiếp, 154 chưa có. Dấu trống về fixture không loại bỏ nghĩa vụ BA. UAT-F20 tại RTM L608 dẫn SC-13. UAT-A01 tại L408 chưa có liên kết trực tiếp dù có thể kiểm quy tắc bằng ví dụ khác. Không nâng cấp bằng chứng bằng tương đồng. TASK-004E nhận danh sách đầy đủ từng dòng, các thuộc tính ngoài oracle và ca kỹ thuật cần cấp riêng.

<a id="s28"></a>

## 28. AI Verification and Task AC

### 28.1. Verification Register · Hai lượt kiểm tĩnh

Đơn vị dưới đây là một phép đối chiếu tổng hợp V-C theo phạm vi xác định. V-C01–08 kiểm cấu trúc và population. V-C09–19 kiểm ngữ nghĩa và hồi quy. Các bảng con WT và snapshot tại §27 giữ kết quả riêng, không cộng vào tổng lịch sử. PASS của phép kiểm giữ giới hạn có nghĩa là giới hạn được ghi đúng. Không thay trạng thái PARTIAL của S02. Đối chính văn bản UTF-8, cấu trúc bảng, đường dẫn, anchor và logic sơ đồ dạng text. Chưa render. Không có kết quả phần mềm.

| ID | C-AC | Căn cứ theo §1 | Thiết kế | Assertion | Expected | Quan sát | Class | AI | Finding hoặc giới hạn và nơi nhận |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| V-C01 | 01,10,14 | PL §21, A §§7–8 | §§1–5,25,30 | Đối thứ tự và đầu mối | 30 mục, 8 hình, 18 nhóm và 20 bước riêng | Đủ 30, DG01–08, P01–20, C1–6 và J01–16 | A | PASS | D/E đối trình bày và tích hợp |
| V-C02 | 11 | HAND 11–28, RTM 19–136 | §25.1–2 | So BR–BDR đúng loại và truy ngược | 20 REQ, 26 BR, 18 BDR, T/G và 14 nhóm | 77 T + 2 G. Mỗi BR có nhánh giữ mở và bước, 14 nhóm có grain | A | PASS | F kiểm lại quan hệ sau thay đổi |
| V-C03 | 11 | FM §§2–4, RTM 144–229,350–353, B §22 | §§20.2,25.3 | So target, thứ tự và multiplicity | 86 producer duy nhất, 410 cạnh, 78 tham chiếu | 86 FM ↔ 86 FLD, 27 cạnh ngoài và 383 nội bộ. 66 field output distinct | A | PASS | E kiểm join và selector khi chạy |
| V-C04 | 10,11 | B 368–531,888–900,1004–1033,1351–1395 | §§5,24,25.4 | Phân giải cột, endpoint và constraint | 45 bảng, 355 cột, khóa và AP theo B | 45 PK, 110 FK, 20 U, 41 CK, 14 index, 16 AP. Đã đối 25.owner và 19 typed payload | A | PASS | E kiểm enforcement và restore |
| V-C05 | 03 | DQ §2, C1R 463–478 | §9 | So branch và V với nguồn | 11 nhóm, 16 subcheck, 47 V không lặp | Đủ 32 nhánh, 23 DQ PASS và 24 DQ FAIL, Verification lịch sử 47 PASS | A | PASS | E giữ G06 và thêm fixture khi được phép |
| V-C06 | 05,06 | DT 11–26,76–96, RTM 285–342 | §§12,16–18 | So ma trận và thứ tự | 6 chiều × 13, 16 MAP-D, 25 ô, 7 bước | 5 status, 6 DT, 5 outcome, 21 Reason, 8 tier. Đủ cả hai DT01 | A | PASS | E kiểm 25 tổ hợp với evidence |
| V-C07 | 07,09 | KPI, B §17, C2R §§6–8,12–14 | §§19,23 | Đối grain và danh mục case | 13 KPI, 12 K08, 10 K10 và 7 ID | Đủ từng case, 14 IR, 21 RC có ngữ cảnh và response | A | PASS | E thử từng measure và fault |
| V-C08 | 12,13,14 | PL §§19,21–25,28–29 | §§26–30 | Kiểm ID, liên kết và ô PO | 27 G, 18 H, 14 AC, 22 REV, 10 phiếu | Đủ register và link mục, ô PO trống. Kiểm Markdown dạng text | A | PASS | D/F kiểm hiển thị, PO kiểm sau |
| V-C09 | 02,08 | SS 22–26, C2R §§9–11, C3T §14 | §§4–7,21–22,25 | Thử thiếu file, lỗi byte, lost ack và chu trình | Không có receipt giả hoặc dùng coverage tương lai | TX1 chỉ sau completion đúng loại, inventory E-005 có trước A-002, P17 đối lại | A+C | PASS | E thử durability và parser |
| V-C10 | 02,04 | B 392,625–630,709,1575, PACK 399–407 | §§7,10–11,22 | Đối hai projection, hold, draft, TX3 | Không chọn sai j hay ép gán sớm | 44 chọn j, I/2 ở U có owner, 45 giữ impact, CP2 đúng phía. Scope rỗng cần proof | A+B+C | PASS | E thử ledger bị lặp và thiếu |
| V-C11 | 05,07 | B 437–445, C3T §20, PACK 266–269 | §§8,14,19 | Theo J0 từ claim đến permission | Không tạo khoản hay contribution tiền giả | FK đúng hướng, usage có selector. Hai Fee 2000 tổng, J phần đủ 0, U1 mở, coverage 2/3 | A+B+C | PASS | E kiểm join và cause |
| V-C12 | 05 | B §§12.2–3, PACK 347,356–364 | §§12–15 | Xét dấu, precision, biên và thiếu evidence | Δ=I−P, Δt=P−I, không làm tròn | +1/−1 còn hai lỗi. Phí không âm, J có dấu, không trừ phí hai lần. ±172800 trong, ±172800.001 ngoài. Thiếu event, zone hoặc precision giữ mở | A+B+C | PASS | E thử bind, comparator và export |
| V-C13 | 06 | DT L112, PACK 351–355,371–373 | §§16–18,27 | Xét WT07, WT09–13 | Basis độc lập và không nhân site | SC-08c X do Timing, primary E_CONFLICT. SC-13 0/1/2. SC-14a alias, 14b phát hiện thiếu primary | A+B+C | PASS | E chỉ thử mutation sau lock |
| V-C14 | 07 | A 215, B §17, C3T §19.5 | §§19–20,25.6 | Đối set trước tổng, đổi representation và permission | Không đếm đôi, không bỏ restriction | RAW/ORIGINAL cùng gốc chỉ một. C3 giữ L1, C5 phản ánh L1 và xét L2/L3, C4 chặn seal kỹ thuật, C6 giữ s | A+C | PASS | D/E kiểm nhãn và export |
| V-C15 | 07,12 | PACK 311–327,374–380 | §§19–20,27,29 | Lần W, kỳ trống, thiếu P, scope chồng | Không dùng mẫu 0 hay cộng bản khác | B=6/8, X=1/8, Uᵢ=1/8. SC-15a 0/0, 15b hoãn kỳ, 17b giữ 1/32 | A+B | PASS | PO quyết OQ-F-09 nếu cần |
| V-C16 | 08,09 | A §18.4, B §24.3, C2R §§12–13 | §§21–23 | Thử stale, conflict, crash J10–12 và đọc lại | Không thay payload hoặc cấp trùng kết quả | Tra đúng identity. Safe retry thay t,s. TX3/4 cùng generation. Không trộn version | A+C | PASS | E thử concurrency và recovery |
| V-C17 | 10,11 | B 1018,1025,1526–1533, PL §12.7 | §§24–25 | Lần bốn tuyến và S1–S8 cả hai chiều | Không lẫn thuộc tính hoặc generation | I06 năm thành phần, I13 lọc target_attr. Phân biệt basis, result, coverage và publication | A+C | PASS | E đo truy vấn hai chiều |
| V-C18 | 12 | RTM 408–679, PACK, VR 115–118, HU 169–181 | §§26–27 | So scope, hạn chế và phiên bản | 206 ID và 59 snapshot, không nới oracle | 52/154, 4 v2 riêng, 22 WT đã lần. 4 finding, 13 OQ OPEN. Receipt S02 còn PARTIAL | A+B+C | PASS | E/F giữ giới hạn và nghĩa vụ custody |
| V-C19 | 13,14 | PL §§24,29, AG, CHG-034 | §§1,28–30 | Kiểm hành trình và quyền | Đủ 2 × 4 đường đọc, 4 nhóm nhận | U6, U8 và CF-004C-03 có locator. Chỉ tệp C mới, chưa có kết quả PO | A | PASS | PO và F xử lý gate riêng |

Chưa phát hiện xung đột model hoặc quyết định PO còn thiếu làm chặn C.4 trong phạm vi đối chiếu. Mọi giới hạn chức năng và tác động theo G01–27 tại §26, nợ runtime theo từng WT và H01–18. Không cấp Class D. Digest bản cuối, thống kê byte, dòng và pre/post Git được báo riêng để không tự tham chiếu.

### 28.2. Đối chiếu từng thuộc tính C-AC

Theo PL §22.2, Codex kiểm thiết kế, ChatGPT Reviewer kiểm độc lập, chỉ PO quyết định nghiệm thu từng AC. Sai grain, nghĩa, version hay thiếu khả năng tái kiểm đều là FAIL dù đủ số lượng. C-AC-13 chỉ kiểm readiness. C-AC-14 giới hạn ở phạm vi bàn giao được phép. PLAN-P4 trong bảng là căn cứ kế thừa qua PL và CK. Mã C§ trỏ đến tài liệu này.

| AC | Mục tiêu và phạm vi | Nguồn PL | Cách kiểm | Locator bằng chứng | Điều kiện đạt | Điều kiện lỗi | Phụ thuộc | AI và quan sát |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C-AC-01 | Bao phủ toàn trình nghiệp vụ và xử lý · 18 nhóm xử lý, hai nguồn, hai vai trò, bốn output | MVP §§7–11, A§§7–10, P4-AC-01/03 | Lần từng hành trình và đối processing register | C§§4–5,20, DG01–03 | 18/18 nhóm, 2/2 nguồn, 2/2 vai trò, 4/4 output có owner, input/output và nhánh hạn chế | Thiếu nhiệm vụ, đứt đường xử lý hoặc có output không rõ nguồn | A/B và scope MVP | PASS thiết kế · P01–20 bao phủ 18 nhóm, cả I/P và hai vai trò qua bốn view, có nhánh hạn chế |
| C-AC-02 | Bảo toàn bản nhận và từng căn cứ chứng từ · I/P, delivery, receipt, raw, projection, claims | SS §§2–4, DQ §§3–4, B§§12–14 | Kiểm trường hợp vắng, 0 byte, header-only, lỗi, nhiều projection, thiếu issuer và late evidence | C§§6–8, WT14, WT16–18 | Hai contract đủ sáu header, mọi loại raw có locator và disposition, AP01 canonical, claim theo đúng item/version | Mất raw, chọn sai projection, tự suy issuer hoặc đánh đồng thiếu nguồn với rỗng | R-A và A§8 | PASS thiết kế · RL01–10 giữ riêng receipt, projection và authority. Không thay chứng cứ lịch sử S02 |
| C-AC-03 | Đặc tả DQ đủ coverage và tác động · 11 DQ, 16 subcheck và normalization | DQ§2, DD, FM, A§10, P4-AC-05 | Đối từng trigger, nhánh đạt/lỗi, owner, recovery và impact | C§9, DQ Processing Register | 11/11 DQ, 16/16 subcheck, ít nhất 32 nghĩa vụ kiểm đạt/lỗi có nguồn hoặc GAP dữ liệu được ghi rõ | Thiếu subcheck, tự thêm severity hoặc sửa literal trái quy tắc | C-AC-02 | PASS thiết kế · 32 nhánh, 47 ca lịch sử đúng loại, giữ GAP fixture DQ-02.1 |
| C-AC-04 | Đúng danh tính, membership và điều kiện ghép · Original, occurrence, Candidate, Unit, Scope Unit và raw hold | DEC-002/006, BR-A-01–05, B§§8,13,15 | Đối chứng 1:1, cạnh tranh, replay, changed content, missing H và reassessment | C§§10–11, WT01–05, WT13 | Đúng R05/R06, phân hoạch rời và đủ, không chọn đại diện, chỉ ghép cặp đủ điều kiện | Gộp thiếu căn cứ, mất occurrence, ghép theo tiền hoặc gán sai snapshot | C-AC-02/03 | PASS thiết kế · H và reference nguyên văn, R=G⊔U và hợp rời membership. R05/R06 kiểm đầy đủ tại TX3 |
| C-AC-05 | Giữ đủ sáu chiều đánh giá và phép tính đúng · Matching, Duplicate, Status, Amount, Fee/Adjustment, Timing | DEC-002–006/010, BR-A–D, B§§12,15 | Kiểm predicate, boundary, evidence conflict và independence | C§§12–16, WT06–11 | 6/6 chiều có đủ 13 thuộc tính, VND chính xác, tolerance 0, residual đúng căn cứ, Timing đúng hai biên và nhánh thiếu | Sai dấu, làm tròn trước, tự điền 0, timezone hoặc làm mất chiều độc lập | C-AC-03/04 | PASS thiết kế · 6 × 13 thuộc tính. Fee không âm chỉ trừ một lần, ±1 VND, J0, hai biên 172800 và nhánh thiếu tách riêng |
| C-AC-06 | Tái hiện đúng DEC-010 · Status mapping, compatibility, outcome, Reason và basis | DT dòng 11–142, BR-D-01–05, P4-AC-03 | So tập ID, thứ tự, trigger/exclusion, site và priority | C§§16–18, DG04, WT07, WT09–13 | Đủ 16 MAP-D, 5 status, 25 tổ hợp, 5 outcome, 21 Reason, 8 tier, 6 DT/7 bước. Một outcome/basis trên Unit đã chốt | Sai precedence, đánh đồng basis/primary, ép primary giả hoặc mất vị trí | C-AC-05 | PASS thiết kế · DT05 qua WT07, WT09–13 kiểm basis, tier, alias và scope. Một outcome mỗi Unit |
| C-AC-07 | Bảo toàn DEC-007 và khả năng giải thích báo cáo · 13 nhóm KPI, contribution và bốn output | KPI, BR-E-01–07, B§17, P4-AC-04 | Đối member, tử/mẫu, coverage, signed/absolute, missing/outside và publication | C§§19–20, WT07–15 | 13/13 KPI có population, grain, contribution, coverage, version và điều kiện công bố. Ba mức chặn được phân biệt | Cộng lặp, sai mẫu, biến unknown thành zero, cộng hai snapshot hoặc công bố quá phạm vi | C-AC-05/06 | PASS thiết kế · K08 và K10 đối eligibility/coverage riêng. C3 L1, C5 L2/L3, C4 kiểm seal |
| C-AC-08 | Bảo đảm tính nhất quán thiết kế của bản chốt · Request, manifest, run, attempt, generation, snapshot và TX | A§9, B§§16,18,21 | Đối lifecycle, điều kiện trước/sau chốt, failed attempt và historical read | C§§21–22, DG05–06, WT05, WT22 | TX1–TX4 đủ điều kiện, một writer, đúng K/s, draft và committed phân biệt, bản cũ đọc lại được | Áp sai completeness, cho phép chốt thiếu thành phần bắt buộc hoặc trộn version | B§21, C-AC-04/07 | PASS thiết kế · TX1 theo loại, TX2 ghim trước, TX3/4 cùng s. Giữ hai chuỗi predecessor |
| C-AC-09 | Ngăn lặp và bảo toàn khả năng phục hồi · ID-1–7, conflict, stale writer và incomplete generation | A§§9.1,18.4, B§24.3 | Lần từng tình huống qua request, binding, attempt và kết quả bền vững | C§23, DG07, WT20–22 | 7/7 trường hợp và payload mismatch có expected design behavior, điều kiện retry và visibility rõ ràng | Tạo receipt hoặc contribution lặp, retry không an toàn, mất predecessor hoặc mixed read | C-AC-08 | PASS thiết kế · ID-1–7, IR01–14, RC01–21 có điểm giữ và đường đọc sau lỗi |
| C-AC-10 | Thiết kế C tương thích với A/B đã nghiệm thu · C1–C6, J01–16, physical model, constraint, access pattern | A§§7–13, B§§7–23,26 | So owner, grain, field usage, typed endpoint và boundary | C§§3,5,21–25, Model and Interface Alignment | Đủ 6 component, 16 interface, 45 bảng, 355 cột được phân loại. Không mâu thuẫn với 45 PK, 110 FK, 20 U, 41 CK, 14 index và TX1–4 | Thay đổi thẩm quyền, dùng cột sai nghĩa hoặc cần model mới mà chưa được PO xử lý | A.3, B.4 | PASS thiết kế · 6 C, 16 J, 45 bảng, 355 cột và AP01–16 có đường xử lý, giữ nullable |
| C-AC-11 | Truy được từ yêu cầu đến kết quả và ngược lại · Business, field, processing, assessment, physical model, output và KPI | HAND, FM, RTM, B§§22–23, P4-AC-02/03/06 | So tập, multiplicity, T/G, reverse lookup và selector | C§§24–25, WT16–19 | Đủ 20 REQ, 26 BR, 18 BDR, 79 tuple đúng loại, 14 nhóm, 86 FLD, 86 FM, 410 cạnh và 66 output fields. AP08 S1–S8 được kiểm | Sai quan hệ, thiếu BR, mất căn cứ hoặc locator không thể tái kiểm | C-AC-01–10 | PASS thiết kế · 77 T + 2 G, 410 cạnh đủ thứ tự, 78/66 tại output, đủ hai selector |
| C-AC-12 | Đảm bảo kiểm chứng đúng mức bằng chứng và phạm vi · Walkthrough, regression, 206 UAT, 59 snapshot, 4 finding và 13 OQ | PLAN-P4 §§14–16, PACK, HU, VR, B§§24–25,29 | Kiểm từng assertion, source locator, evidence class, expected scope và limitation | C§§26–28 | 22/22 nhóm walkthrough được xử lý ở cấp thiết kế theo PLAN được duyệt, giữ phân bố 52/154, 59 snapshot, 4 finding và 13 OQ đúng trạng thái | Nhận định vượt bằng chứng, thiếu coverage thiết kế, tự đóng finding hoặc tạo expected mới | các AC kỹ thuật và nghiệp vụ | PASS thiết kế · 22 nhóm đã xét, S02 PARTIAL đúng phạm vi, 52/154, 59 snapshot, 4+13 OPEN |
| C-AC-13 | Cho phép PO kiểm tra thiết kế bằng hai vai trò · U1–U10 và bốn output | AGENTS.md, MVP§11, PLAN-P4 §§9,16 | Kiểm nội dung phiếu, đường đọc và khả năng lần chứng cứ | C§29 · biên bản PO chờ quyền riêng | 10/10 phiếu có trường bắt buộc, hai vai trò đi được đủ bốn đầu ra. PO thực hiện và xác nhận kết quả theo quyền riêng | Thiếu hành trình, thiếu expected, không truy được chứng cứ hoặc AI tự điền kết quả PO | C-AC-01–12 | PASS readiness · 10 phiếu có locator, đủ 2 × 4. Kết quả người dùng trống |
| C-AC-14 | Bàn giao thiết kế đủ căn cứ cho công việc sau · D/E/F, implementation obligations, limitations | A§17, B§26, PLAN-P4 và governance | Đối dependency, owner, locator, risk và phạm vi file | C§§26,30 cùng báo cáo repository integrity | Đủ bốn nhóm nhận bàn giao, mọi GAP có trách nhiệm hoặc thẩm quyền chỉ định, chỉ một deliverable được tạo trong phạm vi được phép | Thiếu đầu vào downstream, che giấu hạn chế hoặc thực hiện vượt quyền | C-AC-10–12 và baseline còn hiệu lực | PASS phạm vi hiện tại · H01–18 cho D/E/F và triển khai. Chỉ C được tạo. Digest và delta trong báo cáo ngoài |

### 28.3. Đối chiếu REV-004C

PL L2277–2298 là danh mục kiểm. Ở REV-004C-01 và 02, dùng quyền C.4 hiện tại và so preflight với delta một file. Cột AI là kết quả tự kiểm của Executor, không phải quyết định độc lập của Reviewer.

| Check | Chủ đề | Yêu cầu đối chiếu | Locator C | Quan sát | AI |
| --- | --- | --- | --- | --- | --- |
| REV-004C-01 | Authorization and baseline | Đúng CHG-034, C.4 ONLY, PL đã duyệt, vai trò và quyền | §1 | Quyền tạo C duy nhất, lịch sử giữ nguyên | PASS |
| REV-004C-02 | Inventory clarification | Tái lập 27 + 2 + 2, không xử lý sai file ignored | §1, §28.1 | 27+2+2 trước, thêm C mới, ignored chỉ tên | PASS |
| REV-004C-03 | Source completeness | Đủ governance, Phase 1–3, accepted A/B và giới hạn lịch sử | §§1,26–27 | Nguồn được định phiên bản ở §1 | PASS |
| REV-004C-04 | Scope and objectives | Hai nguồn, hai vai trò, bốn output, không lấn D/E/F | §§2,20,29–30 | I/P và 4 output, có exclusions | PASS |
| REV-004C-05 | Internal steps and gates | C.1–C.4 có input, output, dependency, quyền và stop condition | §§1,28–30 | Từng bước có PO gate, dừng sau báo cáo | PASS |
| REV-004C-06 | Architecture compatibility | C1–C6, J01–J16, one writer và S2 | §§2,5,22 | J01–16 dùng chung C4 writer | PASS |
| REV-004C-07 | Model compatibility | 45 bảng, 355 cột, keys, constraint, typed endpoint và lifecycle | §§11,22,24–25 | PK/FK/U/CK/index và 19 kind | PASS |
| REV-004C-08 | Ingestion and AP01 | File missing, empty, header-only, invalid, raw byte và hai projection | §§6–7, WT14/17 | R-A, U08 theo j, 2 revision, S02 giới hạn | PASS |
| REV-004C-09 | Evidence and claim | Item, g/l, issuer, conflict, effectivity, late evidence và cutoff | §§8,14, WT18 | APP1, g/l, claim và cutoff | PASS |
| REV-004C-10 | DQ and normalization | 11 DQ, 16 subcheck, nhánh đạt/lỗi và severity đúng nguồn | §9 | 16 × 2, V16 và V41 đạt, V42 lỗi | PASS |
| REV-004C-11 | Duplicate and Matching | DEC-002/006, competition, R05/R06, scope object và hold | §§10–11, WT02–05/13 | Scope có proof khác raw hold | PASS |
| REV-004C-12 | Exact financial correctness | DEC-003/004, M2, sign, residual, verified zero và khoản | §§13–14,19 | Tách M2, J0 và khoản triệt tiêu | PASS |
| REV-004C-13 | Temporal correctness | DEC-005, precision, offset/quy ước nguồn và hai biên 172800 | §15, WT10 | Giữ offset, ngày riêng và so trước làm tròn | PASS |
| REV-004C-14 | Status and Decision Table | 16 MAP-D, 25 tổ hợp, 5 status, 5 outcome, 6 DT/7 bước | §§16–17 | MAP-D, 25 ô và hai nhánh DT01 | PASS |
| REV-004C-15 | Exception integrity | 21 Reason, 8 tier, site, primary/additional và basis | §18, WT09/12 | Primary khác basis, site khác citation | PASS |
| REV-004C-16 | KPI and publication | 13 nhóm, Option B, contribution, population và ba mức chặn | §§19–20,25.6 | Option B, K08/K10, L1 thuộc C3 | PASS |
| REV-004C-17 | Snapshot and transaction | TX1–TX4, predecessor, draft, commit và historical read | §§21–22 | TX1 theo loại, TX2 không vòng, seal chung | PASS |
| REV-004C-18 | Retry and recovery | 7 ID, conflict, stale attempt, one writer và mixed generation | §23, WT20–22 | Tra durable, stale bị chặn, không trộn bản | PASS |
| REV-004C-19 | Traceability and AP08 | 20 REQ, 26 BR, 18 BDR, 79 tuple, FLD/FM/410 cạnh, S1–S8 | §§24–25 | Đối hai chiều và S1–S8 | PASS |
| REV-004C-20 | Walkthrough and evidence | WT01–22, assertion theo locator, Class A–D, 52/154 và 59 snapshot | §27 | S02 giữ PARTIAL, không suy Class D | PASS |
| REV-004C-21 | Phase 3 preservation | 4 finding, 13 OQ, custody, business verification 0/59 | §§26–27 | 0/59 nghiệp vụ, không mở actual | PASS |
| REV-004C-22 | AC, UAT and handoff | 14 AC, 10 UAT, 30 mục deliverable, trách nhiệm downstream và giới hạn quyền | §§28–30 | Readiness, chưa HUMAN UAT | PASS |

### 28.4. Đóng góp cho Phase 4

| Phase AC | Bằng chứng chuyển tiếp | Governance |
| --- | --- | --- |
| P4-AC-01 | §§2,4–5,20,29 · scope và người dùng | PENDING |
| P4-AC-02 | §§24–25 · grain và mapping | PENDING |
| P4-AC-03 | §§9–20,25 · trọng tâm xử lý BR, DT và KPI | PENDING |
| P4-AC-04 | §§19–20,29 · hai vai trò và bốn đầu ra | PENDING |
| P4-AC-05 | §§6–9,21–24,27 · DQ và kiểm soát | PENDING |
| P4-AC-06 | §§25–27 · hai chiều và giới hạn UAT | PENDING |
| P4-AC-07 | §§1,28–30 · review, PO và gate riêng | PENDING |

<a id="s29"></a>

## 29. HUMAN UAT Preparation

**Chưa thực hiện HUMAN UAT.** Human PO/BA đọc với vai NV hoặc CV và tự xác nhận khi có quyền riêng. Mỗi phiếu gồm một dòng nội dung và một dòng ghi nhận cùng ID. Các mã S, SC, WT tra tại §27. Locator C trỏ theo số mục cố định. Chỉ kiểm thiết kế. Tình huống ngoài fixture hoặc thiếu chứng cứ lịch sử phải ghi rõ phần chưa thể kiểm.

| Phiếu | Vai trò và câu hỏi | Scenario và locator | Thao tác | Expected | Tiêu chí PASS / FAIL | Giới hạn |
| --- | --- | --- | --- | --- | --- | --- |
| U1 | NV — Vì sao giao dịch này được khớp trực tiếp? | S1, WT01, C§§6–13,17,24 | Lần I/2 và P/5 qua `0012`, H, Candidate, tiền, status, giờ và basis | I/2 và P/5, `0012`, H, cặp 1:1, sáu chiều và DT06/S | PASS khi giải thích đủ cặp và S. FAIL khi thiếu căn cứ hoặc sai mã | Chỉ đọc S1 |
| U2 | NV — Vì sao chênh lệch gross/net được giải thích? | F1, SC-08a, WT07, C§§14,19 | Truy gross, actual net, từng khoản, hai phiếu cùng khoản, J0 và residual | Truy gross, actual net, Fee, J0, residual và hai claim cùng khoản | PASS khi giải thích đúng F và contribution. FAIL khi cộng lặp hoặc suy phí | Không xác minh chứng từ thực địa |
| U3 | CV — Vì sao không chọn một dòng để ghép? | SC-02b, 03a/b, 04b, WT03–04, C§§10–11 | So gốc, nguyên vẹn, cạnh tranh và membership | Phân biệt nhập lại, changed content, competition và group mở | PASS khi nhận diện đúng nhập lại và nhóm mở. FAIL khi chọn đại diện tùy ý | Không thử nhập lại thật |
| U4 | CV — Tại sao phí tranh chấp nhưng vẫn có ngoại lệ xác nhận? | SC-08c, WT09, C§§14–18 | Lần hai claim, Timing +172801, basis và primary | X do Timing +172801, primary E_CONFLICT, additional T_OUT | PASS khi nhận ra X do Timing, E_CONFLICT là primary. FAIL khi đánh đồng hai căn cứ | Không phân xử Fee |
| U5 | NV/CV — Khi nào vượt 48 giờ và khi nào chưa thể tính? | SC-10a–d, 11a/e, WT10, C§15 | Kiểm dấu, hai biên, zone thiếu và ngày nghiệp vụ | Đúng hướng P−I, hai biên, zone thiếu và ngày từng phía | PASS khi đúng ngưỡng và nhánh thiếu. FAIL khi điền zone hoặc quy kết theo ngày | Chưa kiểm driver |
| U6 | CV — Vì sao cùng Unit có nhiều dấu hiệu và nhiều vị trí? | X1, SC-13, 14a, WT12, C§§17–18,24 | Lần primary, additional, hai A_VALUE, citation alias và q thiếu primary. Tách Unit, code, site và P/A/V theo từng population | Phân biệt Unit, Reason, site, alias và trường hợp thiếu primary. SC-13 A_VALUE 0/1/2, u/7 cùng site | PASS khi giải thích đúng basis, số Unit và số vị trí. FAIL khi nhân Reason hoặc tạo mã giả | Không tiêm mutation |
| U7 | NV/CV — File vắng, dòng chưa gán và Scope Unit khác nhau thế nào? | Q1, O1, SC-19a, SC-15b, WT13–14, C§§6–11,20 | Tìm inventory, receipt, raw hold, căn cứ đối tượng và giới hạn công bố | Phân biệt raw hold, nguồn vắng và Scope Unit có proof | PASS khi phân biệt đủ ba tình trạng. FAIL khi sinh giao dịch hoặc công bố toàn kỳ thiếu căn cứ | Giữ giới hạn receipt lịch sử |
| U8 | NV/BA — Business Summary có thể kiểm lại từ chi tiết không? | W, SC-16b/c, 17a/b, WT15, C§§19–20,24, SC-15a/b, 16a, WT14 | Lần B=6/8, X=1/8, Uᵢ=1/8, fee 2000 và coverage 2/3. Xem mẫu 0, midpoint và scope chồng. So SC-15a kỳ rỗng, SC-15b thiếu P và membership tại SC-16a–c | B=6/8, X=1/8, Uᵢ=1/8, Fee 2000, coverage 2/3, mẫu 0 và midpoint. SC-15a 0/0 chưa xác định, SC-15b hoãn toàn kỳ, 1/32 giữ 3,125%, không hợp khi thiếu proof | PASS khi xác định đúng member, mẫu và giới hạn. FAIL khi chỉ khớp tổng hoặc cộng version | Midpoint còn OPEN |
| U9 | NV — Khi giao lại, refresh hoặc có chứng từ mới, bản cũ còn không? | SC-05, WT05, WT20–22, C§§21–23 | Lần request, receipt, attempt, predecessor và kết quả t0/t1. Xem tình huống lỗi trước chốt | Phân biệt refresh, replay, retry, redelivery, reassessment và lịch sử | PASS khi phân biệt retry, redelivery, reassessment và đọc lại. FAIL khi tạo kết quả lặp hoặc mất bản cũ | Chưa thử crash/restore |
| U10 | PO/BA — Thiết kế đã chứng minh được gì và còn thiếu gì? | WT17–19, RTM§§6–7, C§§24–30 | Truy UAT-F20 và UAT-A01, một assertion frozen, một GAP, finding g/l, OQ và nghĩa vụ runtime | Truy UAT-F20/A01, frozen assertion, GAP, g/l, OQ và Class A–D | PASS khi phân biệt được Class A–D và phần chưa kiểm. FAIL khi tài liệu ngụ ý đã kiểm chứng phần mềm | Không mở sealed actual |

CF-004C-01 áp cho U8 gồm cả nguồn thiếu, mẫu 0, scope chồng và giới hạn trình bày. CF-004C-02 áp cho U6. A(c) tính cả Unit có c là primary. Một Unit có mã tại hai site vẫn chỉ một quan hệ Unit–code.

### 29.1. Phiếu ghi nhận của PO

| ID | Ngày | Người thực hiện | Version | SHA-256 deliverable | Phần chưa kiểm | PO result | PO comments |
| --- | --- | --- | --- | --- | --- | --- | --- |
| U1 |  |  |  |  |  |  |  |
| U2 |  |  |  |  |  |  |  |
| U3 |  |  |  |  |  |  |  |
| U4 |  |  |  |  |  |  |  |
| U5 |  |  |  |  |  |  |  |
| U6 |  |  |  |  |  |  |  |
| U7 |  |  |  |  |  |  |  |
| U8 |  |  |  |  |  |  |  |
| U9 |  |  |  |  |  |  |  |
| U10 |  |  |  |  |  |  |  |

### 29.2. Đường kiểm theo hai vai trò và bốn đầu ra

| Output | NV | CV | BA/PO |
| --- | --- | --- | --- |
| Reconciliation Results | U1, U2, U5 | U3, U4, U5 | U10 |
| Exception List | U5, U7 | U3, U4, U6, U7 | U10 |
| Source Traceability | U1, U2, U9 | U3–U7 | U10 |
| Business Summary | U2, U8, U9 | U4, U6, U7 | U8, U10 |

Đối U10 với §1, §§26–28 và §30. Ngay cả khi mọi hành trình có locator, kết quả kiểm, quyết định nghiệm thu và quyền đóng task vẫn thuộc PO.

<a id="s30"></a>

## 30. Handoff and Limitations

### 30.1. Handoff Register

Theo C2O L2667–2684 và C2R L1537–1548, cột cuối ghi nghĩa vụ còn lại. Mã R trong cột này thuộc C2R. Các bên nhận chỉ bắt đầu sau quyền riêng của PO.

| ID | Nội dung chuyển tiếp | Mục C | Receiver và kiểm soát còn lại |
| --- | --- | --- | --- |
| H01 | Governance và authorization | §§1–2 | PO/F giữ CHG-034 và quyền riêng |
| H02 | REQ/BR/BDR | §§25 | F đối hai chiều 79 tuple và nhánh mở |
| H03 | Source và declaration | §§4–6,21 | D/E kiểm RL, declaration, invalid và TX1 theo R04–06 |
| H04 | Raw, locator, partition | §§7,11 | E kiểm interval, projection và multiplicity theo R04–06 |
| H05 | FLD/FM dependency | §§25 | E/F kiểm 410 cạnh, ordinal, alias và dependency |
| H06 | Architecture | §§4–5 | D/E/F đối J, owner và response |
| H07 | Data model | §§24–25 | E xác minh constraint, FK, nullable và endpoint |
| H08 | Constraint/TX | §§21–23 | E thử boundary, rollback và durable inspection R05/07/08 |
| H09 | DQ | §§9 | E kiểm hai nhánh 16 subcheck và khoảng trống fixture |
| H10 | Identity/Duplicate/Matching | §§10–11 | E đối partition và reassessment theo version |
| H11 | Assessment | §§12–16 | E kiểm M2/T1, độc lập và hai biên |
| H12 | DT/Reason | §§16–18 | D/E rà basis, site và precedence |
| H13 | KPI | §§19–20 | D/E kiểm RAW/ORIGINAL, J0 và permission R01–03 |
| H14 | Evidence/lineage | §§8,24 | E kiểm APP1/2, AP01/AP08 và claim J0 R01–03 |
| H15 | Recovery | §§6,22–23 | E thử stale writer, retry, lost response R05/07/08 |
| H16 | WT obligations | §§27–28 | E nhận WT, S02, K08/K10, IR, RC và Class D còn thiếu |
| H17 | Exceptions/OQ | §§26–27 | PO và chủ nguồn giữ OPEN, F bảo toàn giới hạn |
| H18 | AC và downstream | §§28–30 | F nhận AC, digest, giới hạn, Review và UAT khi có |

### 30.2. Bốn nhóm nhận theo PL §29

- **TASK-004D** nhận §§4–8,12–24,29 để thiết kế hành trình NV/CV, trạng thái tạm, retry, chọn bản, xem sáu chiều, basis, Reason, site, coverage và xuất giữ restriction. Wireframe và trình bày thuộc D.
- **TASK-004E** nhận §§4–28 để lập ma trận 206 UAT và expected scope 59 snapshot, xác minh DQ, join, R05/R06, TX, AP, M2/T1, phục hồi, dung lượng và hiệu năng. Giữ S02 cùng điều kiện custody. Runtime cần thử driver, bind/đọc, FK, Unicode, lỗi byte, crash, cạnh tranh UI/CLI, restore và read isolation.
- **TASK-004F** nhận phiên bản và SHA-256 trong báo cáo ngoài tệp, AC, nguồn, audit, mapping, WT, nghĩa vụ G/H, giới hạn Phase 3, Reviewer decision và bằng chứng HUMAN UAT khi có. Đối thiết kế chéo và phần đóng góp P4-AC-01–07. PO quyết định gate riêng.
- **Các phase triển khai** nhận theo phân công dưới đây. Thiết kế không cấp quyền chạy phần mềm hoặc thu actual.

| Phase | Đầu vào dự kiến nhận từ C |
| --- | --- |
| Phase 5 | Processing contracts, precondition, failure behavior, implementation boundaries và acceptance-test inputs |
| Phase 6 | Integration scenarios, transaction consistency, DQ, recovery, lineage và end-to-end assertions |
| Phase 7 | Hành trình nghiệp vụ, kết quả cần giải thích, ngoại lệ và giới hạn công bố |
| Phase 8 | Hồ sơ thiết kế, bằng chứng triển khai tương ứng và các giới hạn còn tồn tại |

C.4 kết thúc tại AI Verification trên tài liệu. Chờ ChatGPT Independent Final Deliverable Review trên đúng digest rồi chờ Human PO cấp quyền riêng. Chưa nghiệm thu AC, chưa đóng TASK-004C, chưa mở TASK-004D–F.
