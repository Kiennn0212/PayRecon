# TASK-003E.4 · Validation Report

**Trình ChatGPT Reviewer và PO · 11/12/2026.** Đã xác minh các quan hệ tài liệu. **E-AC chỉ đáp ứng phần traceability; P3-AC-05 NOT_VERIFIED.** PO dừng phần kiểm chứng độc lập để tập trung hoàn thành dự án. 003E.2 dừng tại actual v3 (PARTIAL DELIVERY); 003E.3 NOT_PERFORMED. [Traceability Matrix](phase_3_traceability_matrix.md).

## 1. Baseline và freeze

Kiennn0212/PayRecon · main · HEAD = origin/main cục bộ = 0f61552efa0cb53e51a191e6d32b8428e77e4ce3. Trước 003E.4 có 3 modified và 7 untracked, staging trống. Phase 0–2 DONE, Phase 3 IN_PROGRESS. 003A–D DONE theo CHG-024–027, 4/6 task, 0/7 Phase AC accepted. Governance hiện ghi 003E/F NOT_STARTED. Quyết định PO 11/12/2026 cấp riêng phạm vi 003E.4; lượt này không ghi trạng thái mới. [Phase Status](../project-management/phase_status.md) · [Phase Checklist](../project-management/phase_checklist.md) · [Change Log](../project-management/change_log.md).

### Mười file baseline

Đối chiếu SHA-256 từ byte trên đĩa trước và sau. Ba file governance modified và bảy deliverable A–D untracked.

| File | SHA-256 trước = sau |
| --- | --- |
| data/sample/phase_3/internal_transactions.csv | 833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92 |
| data/sample/phase_3/provider_settlements.csv | 283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e |
| docs/phase_3_data_dictionary.md | 3f35ac184423c10a22b839c48c5b98ecbccbd256a0b69a8d729299222a3e48ca |
| docs/phase_3_data_quality_and_lineage.md | a21da25816680959534b604297b2e2b80da9b7deb106725ecb0a1b4d0954cc52 |
| docs/phase_3_field_mapping.md | 81b6d6c9694f1769c5f7268b9456ed38d043d2f70262388177d9ff6f0d01d82a |
| docs/phase_3_source_specification.md | 5f2065274a47d2ff58fb347da678e9aace4b38b267033fd75307382d745fc94f |
| docs/phase_3_synthetic_verification_pack.md | 0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270 |
| project-management/change_log.md | 0edbd5e0c61c51a1b2c5b315d7813ca20799e6770fe8e1f4250f06f0ea1b7cf9 |
| project-management/phase_checklist.md | 5c3b7f84c7945e39675c896dea788ed849261e740a8c0aee974292ffd21c8e5d |
| project-management/phase_status.md | c7f29d9c943de34ecdbaa637904262c0362b1f0fd38bfa7c66da63ce67f54a0c |

### Đối chiếu 11 digest CHG-027

Freeze DS-01/SC-00/v1, A-12, kỳ 12/2026, T = 2026-12-31T23:59:59+07:00. Tách từng body bằng marker nguyên dòng, giữ LF cuối. clean = MANIFEST + RAW + EVIDENCE + SCENARIOS; delivery = CSV I + CSV P + clean. Tính lại chỉ mục từ frozen input trong bộ nhớ theo dòng cha, literal trước/sau, sáu thao tác byte và bốn version kế tiếp; null khi nguồn vắng. Hash JSON sort keys, không khoảng trắng và LF cuối. Phép này xác định byte fixture, độc lập với các ZIP actual.

| Mục | Byte | SHA-256 tính lại = freeze |
| --- | --- | --- |
| CSV I | 556 | 833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92 |
| CSV P | 579 | 283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e |
| Markdown | 96134 | 0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270 |
| MANIFEST | 1373 | bb8ee34b80191fecf0091fcbafbfa88338536e57b54149eb11a4f279094f677a |
| RAW | 717 | 448cb415d5191e48ba46ae697c33e93e5114533e9ce41987f38982a6b0c26ecf |
| EVIDENCE | 6222 | 8fd6e9246eea72f94f64bb0b09832f4f4684427de677802c787abb1af4a6b0c5 |
| SCENARIOS | 37812 | f76717c392ccf715befbbf0214a2ed29c732b9dc68e7752f38bc8fbfebcd9f8f |
| ORACLE | 28519 | 157ade3fef2881770d0120a0606dfd5a832b049404edef61b1cb50baff85b8a2 |
| clean | 46124 | 8f4d67a8a781279112228c7b471afa336ea96233c2bb4a7bf63df7a0eb540ab3 |
| delivery | 47259 | 118ea8c19475c59a916368cfecb986d2c0e6afe82adcfe10d54115928a3ab060 |
| Raw scenario index | 8583 | f852fef68311362716d0f210016caafe691ccd3de872faa7241766118612529b |

## 2. Lịch sử và chứng từ giao nhận

Kiểm trực tiếp gồm đọc hồ sơ, kiểm danh mục, cấu trúc, liên kết và hash. Các tuyên bố về cách executor chạy, tính độc lập hay self-check được ghi theo người lập manifest. SHA-256 chứng minh tính đồng nhất của nội dung được kiểm.

| Mốc | Bằng chứng | Giới hạn |
| --- | --- | --- |
| Phase 2 · CHG-022 | 206 AI paper verification. F25/E40 đi từ chi tiết W đã phân loại. [Validation Report Phase 2](phase_2_validation_report.md) và [Business UAT](phase_2_business_uat.md). | Lịch sử trên giấy. HUMAN UAT và closure của PO là quyết định riêng. |
| 003C và 003D | 47 lượt verification ở [003C](phase_3_data_quality_and_lineage.md); 17 lượt AI Verification tại register DV-01–17 của [003D](phase_3_synthetic_verification_pack.md). | 206/47/17 giữ nguyên lịch sử, không tính thành lượt mới tại 003E. |
| 003E.1 · clean v1 → v2 | Giữ cả hai ZIP và hồ sơ custodian. V2 sửa đoạn BR-B-02 bị cắt; REV-003E-06 SATISFIED theo hồ sơ rework/Reviewer. Kiểm trực tiếp abs(Δ) trong excerpt, hai CSV và bốn body nguyên byte. | PO chấp nhận phần chuẩn bị. Chứng thực runner là điều kiện khác. |
| Codex CLI + MXC | Isolation BLOCKED. Run 7196e6764a7d4e26877977d9fd530f56 ghi 12/14 host và 12/14 agent probe PASS, ISO-12/13 PENDING, launcher FAIL (unexpected_surface_reported). | GATE 1 không được thông qua cho launcher. Chưa chứng thực đủ tool, context và quyền truy cập mạng. |
| Temporary Chat Unpersonalized | Theo xác nhận của PO tại Final Review, PO phê duyệt thay đổi phương pháp, chấp nhận mức độc lập có giới hạn và phê duyệt GATE 1 cho Temporary Chat Unpersonalized. Manifest v1–v3 ghi nhận giới hạn độc lập của executor. | GATE 1 cho phép dùng phương pháp này để dựng actual. Các checkpoint v1–v3 sau đó đều là PARTIAL DELIVERY. |
| 003E.2 · actual v1 | Raw projection và raw_inventory.json cho 59 snapshot, gồm bản vắng. Kiểm danh mục, trạng thái các phía và hash. | PARTIAL DELIVERY. Chưa có ledger nghiệp vụ, Candidate/Unit hoặc bốn đầu ra và KPI đầy đủ. |
| 003E.2 · actual v2 | SC-00 có evidence_ledger.json, candidates_units.json, preliminary_assessments.json và preliminary_kpi.json. | PARTIAL DELIVERY. README ghi kết quả sơ bộ; thiếu sáu chiều chính xác, Reason/vị trí, tập contribution, bốn đầu ra, KPI và biến thể. |
| 003E.2 · actual v3 | evidence_checkpoint.json, disposition_issues.json, coverage.json; có cả hai ZIP predecessor. | PARTIAL DELIVERY. README nêu thiếu diễn giải mục evidence, issuer/owner, hiệu lực, receipt, subreport SC-16 và kết quả nghiệp vụ. 0/59 snapshot hoàn tất. |
| Quyết định PO sau actual v3 · 003E.3 | Sau ba lần PARTIAL DELIVERY, PO dừng kiểm chứng độc lập và dừng đối chiếu expected/actual. 003E.3 giữ trạng thái NOT_PERFORMED theo ngoại lệ phạm vi PO đã duyệt. | Chưa xác minh bốn đầu ra và 13 nhóm KPI theo đầy đủ specification. Chưa xác định được sai khác nghiệp vụ giữa expected và actual. |

### Định vị custody ngoài repository

Các ZIP clean dưới %TEMP%, tra theo thư mục dưới đây. Hai thư mục custodian_records cạnh ZIP đều có rule_extraction_register.md, expected_scope_register.md, actual_lock_protocol.md, isolation_check_report.md, preparation_verification.md. Clean v2 trong Downloads cùng hash với bản custody.

| Đường dẫn từ %TEMP% | SHA-256 ZIP |
| --- | --- |
| PayRecon-E-Staging-cmszx218/clean_delivery.zip | 5682e38c6f4805881dc86d7040ff11b0cca6c92f3ed29e725b19795f1ad753be |
| PayRecon-E-003E1-v2-ir4ead1s/clean_delivery_v2.zip | 0974c15f9997717635de0ace661634d0cf053e03f1b6b3e239fe737ba3fe29ac |

Các actual ZIP ở %USERPROFILE%/Downloads. Đã đọc lại toàn bộ member do từng manifest liệt kê và so kích thước/hash; actual_manifest.sha256 khớp byte manifest. V2 dẫn đúng ZIP v1; v3 dẫn đúng ZIP v2 và cả hai ZIP nhúng khớp bản rời. Thời điểm là thông tin do executor ghi trong manifest, không chứng thực isolation hoặc khóa đủ business actual.

| Actual ZIP | SHA-256 ZIP | SHA-256 manifest | Mốc checkpoint được ghi (+07:00) | Member trong manifest |
| --- | --- | --- | --- | --- |
| actual_delivery_v1.zip | 474ccf691fd39620a9dbf97bc8a37adab60551b9523e1b0889d976545cdcd6c5 | a453c65ea0f88243d180582ff0a41ab420194c73c49c2f780aab04518c943556 | 2026-12-11T13:04:27.402426+07:00 | 121 |
| actual_delivery_v2.zip | d6a13cc99b84abdf7e9eebad9282306844f71dee19c52d770582a066f8b5aa83 | 7e5218422e779f9bd81167209690e3c0fb0da8d9d6d42a3011be9f8444972802 | 2026-12-11T13:09:31.798649+07:00 | 7 |
| actual_delivery_v3.zip | 271de50d802985a8878f741f661d9f62ca3b58a44723c37756b80e84a58985aa | da29923f33f5621f84fbea223831c4adff5deb1af7a6f35c105f51575c14e5ea | 2026-12-11T13:14:30.152841+07:00 | 8 |

PO cần lưu riêng ba ZIP, hai bộ custody và hồ sơ Full Review ngoài Temp khi handover. Đã định vị protocol khóa; chưa có biên nhận xác nhận khóa đủ actual nghiệp vụ. Mục 4 ghi nội dung bốn finding theo Final Review được PO chuyển giao cùng bằng chứng đọc lại từ các ZIP đã lưu.

### Kiểm soát của PLAN

REV-P3-01 có bằng chứng grain/owner/cardinality tại 003A/B. REV-P3-02 có hai CSV, bốn body input và oracle đã freeze riêng. REV-P3-03 yêu cầu so thành viên/khoản/vị trí/version trước tổng, chưa thực hiện. REV-P3-04 được giữ bằng cách tách evidence lịch sử, lần kiểm tài liệu này, Reviewer, HUMAN UAT và quyết định PO.

REV-003E-01/04 có Rule Extraction Register và bốn đường truy mẫu; REV-003E-02 có hồ sơ rà leakage ở clean delivery. REV-003E-03 có Actual Lock Protocol và ba checkpoint partial. REV-003E-11 ghi lịch sử REV-003E-05/GATE 1 theo từng phương án tại §2. Launcher giữ kết luận BLOCKED. PO đã phê duyệt GATE 1 riêng cho Temporary Chat Unpersonalized với mức độc lập có giới hạn.

## 3. AI Verification thực hiện tại 003E.4

Các phép kiểm tài liệu dùng script tạm trong bộ nhớ. So số lần từng khóa xuất hiện để phát hiện trường hợp tập hợp giống nhau nhưng có hàng lặp.

| Đối tượng | Phương pháp | Kết quả |
| --- | --- | --- |
| BR → BDR và BDR → BR | Tách T/G độc lập ở hai bảng CHG-022, kiểm chéo cột P2-AC-07 của 26 BR trong Validation Report Phase 2; chuẩn hóa tuple theo vai trò cột, so Counter ở nguồn và hai bảng thành phẩm. | Mỗi chiều 79 tuple, 77 T + 2 G; thiếu 0, thừa 0, trùng 0, sai loại 0, sai chiều 0. Hai G: BR-E-02 → BDR-17, BR-E-07 → BDR-13. BR-B-02 → BDR-14 và BR-E-06 → BDR-18 đều vắng mặt. |
| REQ, BR, BDR và nhóm logic | Đếm khóa riêng tại RTM, handoff và hai chỉ mục mô hình/field. | 20 REQ, 26 BR, 18 BDR, 14 nhóm logic. Toàn bộ BDR có field/mapping. |
| Field và mapping | Đối chiếu target với Data Dictionary, tìm producer của từng field, so cạnh từ chi tiết mapping với chỉ mục input và chỉ mục target. Duyệt đồ thị theo thứ tự dependency. | 86 FLD ↔ 86 FM, mỗi target một producer. Cùng 410 cạnh phân biệt ở cả ba Counter, thiếu/thừa/trùng 0. Không có field trung gian treo hoặc vòng lặp. 27 input ngoài có chỉ mục. |
| Liên hệ BR–BDR dưới từng mapping | Mở dải mã ở từng dòng viện dẫn T/G của 86 mapping, đối chiếu tuple chính thức. | 293 lượt viện dẫn hợp lệ, phủ đúng 79 tuple. |
| DQ, DT, KPI, đầu ra | Đối chiếu ID của catalog gốc, định nghĩa field, bảng mapping, rule và ca liên quan. | 11 DQ/16 phép kiểm, 16 MAP-D, 21 Reason, 6 DT/7 bước, 13 nhóm KPI, 4 đầu ra. DT-D-01 được dùng tại hai bước. |
| UAT lịch sử | Trích ca từ Business UAT, gồm B26 ở heading và D62 ở đối chứng CHG-019; bỏ lần tham chiếu lại và nối RTM theo nhóm/dải ca. | 206 khóa, một dòng/ID; A17+B26+C25+D62+E51+F25. Cả 206 có locator và REQ. 52/206 có dẫn chiếu fixture trực tiếp và 154/206 không có dẫn chiếu fixture trực tiếp theo quy ước §6 của ma trận. |
| Scenario, snapshot và partial locator | So khóa catalog raw, catalog oracle, raw_inventory v1 và coverage v3; kiểm tồn tại file trong ZIP cho mỗi phía RECEIVED. | 54 biến thể/58 snapshot + SC-00/v1 = 59. Đủ trạng thái hai phía cho mỗi snapshot. 59/59 business NOT_RUN. |
| Phạm vi và bảo toàn bằng chứng | Kiểm đường dẫn tương đối, các khóa FLD/FM, REQ, BR/BDR, UAT, scenario; đối chiếu hash trước/sau và OQ. | 4/4 đầu ra và 13/13 nhóm KPI có đặc tả và W expected; 0/59 snapshot hoàn tất nghiệp vụ, so sánh NOT_PERFORMED. 13 OQ OPEN; 10 baseline và 11 digest freeze giữ nguyên. |

Cardinality được kiểm ở mức đặc tả: gốc có thể chưa xác minh, Candidate theo phía và snapshot, Unit theo phân hoạch, đủ đường về occurrence. FLD-D-002 là unit × chiều × snapshot; FLD-D-006 là unit × mã × vị trí trong snapshot; FLD-D-007 là unit × mã × snapshot. Chưa có kiểm độc lập các phân hoạch thực tế trên toàn bộ snapshot.

| Lớp coverage | Phạm vi có bằng chứng | Giới hạn |
| --- | --- | --- |
| Tài liệu | 20 REQ, 26 BR, 18 BDR, 79 tuple, 14 nhóm logic, 86 FLD, 86 FM, 410 cạnh; 11 DQ/16 kiểm con, 16 MAP-D, 21 Reason, 6 DT/7 bước, 13 KPI, 4 đầu ra, 206 UAT. | 206/206 UAT ID có truy vết tài liệu. 52/206 có dẫn chiếu fixture trực tiếp. 154/206 không có dẫn chiếu fixture trực tiếp. |
| Fixture và expected | SC-00/v1 có bốn đầu ra và 13 KPI W. 54 biến thể có catalog expected, trong đó 4 có v2 (58 snapshot biến thể). | Expected ở biến thể theo từng phạm vi áp dụng; điều kiện thiếu, chặn công bố và stimulus vẫn giữ nguyên. |
| Thực thi có artifact | 59/59 snapshot có raw projection checkpoint ở v1 (115 bản nhận, 3 bản vắng). V2: checkpoint sơ bộ SC-00. V3: evidence checkpoint và coverage 59 snapshot. | PARTIAL DELIVERY; nguồn ở §2. |
| Chưa kiểm chứng | 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình. Bốn đầu ra và 13 nhóm KPI chưa hoàn tất theo specification. | Business NOT_RUN; 003E.3 NOT_PERFORMED; không có business actual locator đã nghiệm thu. |

## 4. Finding và scope exception

Ngày 11/12/2026 PO giữ clean delivery v2, dừng 003E.2 ở actual v3 và dừng 003E.3. REV-003E-12 khôi phục bốn finding theo ChatGPT Reviewer. Bằng chứng dưới đây được kiểm bằng cách đọc checkpoint hiện có. Cả bốn finding vẫn OPEN. Điều kiện kiểm lại chỉ áp dụng nếu PO mở lại phạm vi.

| Finding | Trạng thái | Phát hiện và căn cứ | Tác động và rủi ro tồn dư | Điều kiện kiểm lại |
| --- | --- | --- | --- | --- |
| REV-003E-07 | OPEN | 171 record evidence g lấy nhầm lời của l. Trong actual v3, evidence_engine.py lập chỉ mục theo số EV ID nên dòng sau ghi đè dòng trước. Trong evidence_checkpoint.json, SC-00/v1/EV/I2.g/3 và I2.l/4 có cùng lời của thủ kho xác nhận sáu literal nguyên vẹn. Đếm được 171 record KEEP có khóa kết thúc bằng .g mang lời này. | Mất căn cứ nhận diện Source Original ở mục g. Việc quy các occurrence về cùng gốc hoặc cùng Candidate có thể sai dù bản xuất nguyên vẹn. | Đối chiếu riêng từng mục g và l theo EV ID, item, dòng nguồn và snapshot. Kiểm lại đủ 171 record bị ảnh hưởng, cả hai mục khi dùng chung EV ID và các liên kết Source Original/Candidate phụ thuộc. |
| REV-003E-08 | OPEN | 88 record thiếu issuer riêng. Trong evidence_checkpoint.json của v3, issuer_literal là null ở 22 ADD, 61 REPLACE và 5 CONFLICT. Một ví dụ là SC-08a/v1/EV/P2.fa/31. | Không xác định được người phát hành ở cấp record qua trường issuer. Dùng issuer kế thừa có thể gán sai thẩm quyền cho lời mới, thay thế hoặc tranh chấp. | Đối chiếu cả 88 record với phiếu và vị trí của từng lời. Kiểm issuer riêng, phạm vi và hiệu lực theo từng thao tác. Nếu phiếu chưa xác định được issuer, ghi rõ thiếu căn cứ và giữ các kết luận phụ thuộc ở trạng thái mở. |
| REV-003E-09 | OPEN | Một số source receipt kế thừa sai scope, version hoặc số dòng từ bộ chuẩn. Ví dụ, SC-01a/v1/EV/I.rc/1 ở v3 còn ghi scope A-12 và 9 lần ghi. Raw inventory v1 xác nhận SC-01a/v1/I thuộc A-12/SC-01a và có 2 dòng vật lý gồm header và 1 dòng dữ liệu. | Receipt có thể xác nhận nhầm bản hoặc nhầm độ đầy đủ của nguồn. Coverage và quyết định công bố theo kỳ có thể sai. Ví dụ này xác minh lỗi scope và số dòng; tổng số receipt bị ảnh hưởng chưa được chốt. | Rà toàn bộ receipt theo phía, scope, kỳ, T và version của từng snapshot. Đối chiếu digest, số dòng và bản nhận với raw inventory, phân biệt header-only, nguồn vắng và vùng chưa parse. Kiểm riêng cả bốn biến thể có v2. |
| REV-003E-10 | OPEN | Chưa hoàn thành kiểm chứng nghiệp vụ toàn trình, bốn đầu ra và 13 nhóm KPI. Tệp coverage.json của v3 ghi business = NOT_RUN cho 59/59 snapshot. V2 chỉ có assessment và KPI sơ bộ cho SC-00. | Tính đúng của membership, khoản, vị trí, outcome, KPI và trạng thái công bố còn chưa được kiểm chứng. P3-AC-05 vẫn NOT_VERIFIED. | Sau khi PO cấp quyền, hoàn tất business actual trong phạm vi từng snapshot, gồm bốn đầu ra và 13 nhóm KPI của bộ chuẩn. Khóa actual trước khi đối chiếu expected theo cùng scope/C/T/version, từ từng thành phần đến tổng và trạng thái công bố. |

Rủi ro tồn dư là sai membership, khoản, vị trí, basis, version hoặc trạng thái công bố dù số tổng trùng. Khi mở lại, PO cấp phạm vi và phương pháp độc lập; Reviewer đối chiếu bốn finding trên với checkpoint, kiểm custody và chốt quy cách. Executor cần hoàn thiện evidence theo mục, các subreport, bốn output và 13 KPI; chốt digest actual trước khi custodian mở oracle. So scope/C/T/version, từng thành viên, khoản, vị trí trước tổng và coverage/publication. Ghi locator, tác động, owner và kết quả xử lý mỗi sai khác.

## 5. Acceptance Criteria và đề xuất ngoại lệ

Nguyên văn E-AC và bảy Phase AC theo [Phase Checklist](../project-management/phase_checklist.md).

> E-AC — So đúng 79 cặp và loại T/G ở cả hai chiều. Từ cùng raw/evidence, dựng độc lập bốn đầu ra, tính lại 13 nhóm KPI và so actual/expected đến thành viên, khoản, vị trí, version. Mỗi sai khác có bằng chứng, tác động và kết quả xử lý.

**E-AC = PARTIAL.** Phần 79 tuple và T/G có căn cứ kiểm tra. Independent actual chưa hoàn tất; so chi tiết expected/actual và kết quả xử lý sai khác NOT_PERFORMED. Chưa thể xác định có hay không có sai lệch nghiệp vụ.

| ID | Nguyên văn | Đánh giá bằng chứng | Căn cứ và phần chờ |
| --- | --- | --- | --- |
| P3-AC-01 | Hai vai trò dùng được hai hợp đồng nguồn để kiểm bốn đầu ra. BA phân biệt grain của lần xuất, gốc, ứng viên, đơn vị, khoản và báo cáo. | PARTIAL · chờ 003F | Hai hợp đồng và grain có căn cứ tại 003A. Walkthrough của hai vai trò ở HUMAN UAT cấp phase còn thiếu. |
| P3-AC-02 | Đủ 18 BDR. Mọi trường nguồn/đích có định nghĩa, điều kiện sử dụng và đường truy. Mọi derived field có quy tắc được duyệt hoặc nhánh giữ mở. | ĐỦ BẰNG CHỨNG TÀI LIỆU | 003B và ma trận đối chiếu 18 BDR, field, mapping, điều kiện sử dụng và nhánh mở. Chờ PO đánh giá cấp phase. |
| P3-AC-03 | Đủ 11 DQ có ca đạt/lỗi. Bảo toàn mã nguyên văn, VND chính xác, ngữ nghĩa thời gian, lần xuất, chứng từ và phiên bản. | PARTIAL · tài liệu và fixture | 003C có 16 kiểm con, ca đạt/lỗi; 003D có fixture raw/evidence/version. Chưa kiểm chứng thực thi DQ đầy đủ trên 59 snapshot. |
| P3-AC-04 | Đủ 20 REQ, 26 BR và 79 cặp BR–BDR đúng loại ở hai chiều. Từ DQ/DT/KPI/UAT lần được tới field, scenario và đầu ra tương ứng. | ĐỦ TRUY VẾT TÀI LIỆU · trình Reviewer | Ma trận §1–7 đối chiếu hai chiều, nối DQ/DT/KPI/UAT về field, fixture và đầu ra. UAT thiếu fixture đích danh có đường gián tiếp qua RTM, được ghi riêng. Chưa nghiệm thu. |
| P3-AC-05 | Cùng một bộ raw/evidence tại một scope, kỳ, T và version tái lập đủ bốn đầu ra và 13 nhóm KPI. Actual khớp expected theo thành viên, khoản, vị trí, giá trị, coverage và trạng thái công bố. | NOT_VERIFIED · raw-to-summary | Có bốn nhóm bảng W expected. Chưa dựng đủ bốn output và 13 KPI độc lập hoặc so member, khoản, vị trí, giá trị, coverage và publication. |
| P3-AC-06 | Đủ 13 OQ với owner, điều kiện và phần chặn cụ thể. Ca OQ-F-07–09 thể hiện đúng điều kiện chặn công bố. Ca OQ-F-11–13 dùng chứng từ/mô hình demo đã duyệt. | ĐỦ HỒ SƠ ĐIỀU KIỆN · thực thi còn thiếu | 13 OQ có owner/điểm chặn ở §6. Giữ điều kiện scope/version/rounding và bộ phiếu demo. Chưa xác minh hành vi công bố của actual. |
| P3-AC-07 | PO tự rà một cặp trực tiếp, một cầu nối, một ca thiếu/tranh chấp, một thay đổi phiên bản và một Summary. Có kết quả từng AC, quyết định nghiệm thu task và quyết định đóng phase riêng. | NOT_RUN · HUMAN UAT cấp phase | PO chưa thực hiện 003F, quyết định từng Phase AC hoặc phase closure trong lượt này. |

**PROPOSED — ngoại lệ trình PO sau Reviewer.** Đề nghị PO quyết định riêng về việc nghiệm thu hai tài liệu 003E.4 và ghi nhận phần traceability của E-AC. Nếu cho phép bàn giao tiếp, ghi rõ independent actual còn thiếu, 003E.3 NOT_PERFORMED, P3-AC-05 NOT_VERIFIED và bốn finding OPEN; ghi người giữ hồ sơ, rủi ro và điều kiện mở lại. Quyết định chấp nhận ngoại lệ, task acceptance và phase closure cần được ghi riêng.

## 6. Handoff cho 003F

13 OQ theo [Business-to-Data Handoff CHG-022](phase_2_business_to_data_handoff.md); tiếp tục OPEN với phạm vi demo và điểm chặn đã duyệt. DEC-001–007 và DEC-010 APPROVED; DEC-008/009 PROPOSED. [Decision Log](../project-management/decision_log.md).

| ID | Trạng thái | Vấn đề | Owner và điều kiện giải quyết | Phần tiếp tục / điểm chặn |
| --- | --- | --- | --- | --- |
| OQ-F-01 | OPEN | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. |
| OQ-F-02 | OPEN | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. |
| OQ-F-03 | OPEN | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. |
| OQ-F-04 | OPEN | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. |
| OQ-F-05 | OPEN | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. |
| OQ-F-06 | OPEN | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. |
| OQ-F-07 | OPEN | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. |
| OQ-F-08 | OPEN | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. |
| OQ-F-09 | OPEN | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. |
| OQ-F-10 | OPEN | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. |
| OQ-F-11 | OPEN | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. |
| OQ-F-12 | OPEN | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. |
| OQ-F-13 | OPEN | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. |

Khi 003F được cấp quyền, PO dùng hai hợp đồng nguồn, ma trận §5, raw/evidence và expected đã freeze để rà một cặp trực tiếp, một cầu nối SC-00, một ca thiếu/tranh chấp SC-08b/c, một ca đổi version SC-05 hoặc SC-09 và một Business Summary. Ghi locator, người rà, thời điểm, kết quả và giới hạn theo từng AC. Walkthrough chỉ kiểm khả năng diễn giải từ tài liệu. Reviewer review, HUMAN UAT, quyết định từng AC, nghiệm thu task và đóng Phase 3 là các bước riêng.
