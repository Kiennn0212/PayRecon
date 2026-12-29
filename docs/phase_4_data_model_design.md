# PayRecon · TASK-004B — Thiết kế cơ sở dữ liệu và mô hình dữ liệu

<a id="s01"></a>

## 1. Document Control

| Thuộc tính | Giá trị |
| --- | --- |
| Hồ sơ | PayRecon • Phase 4 — Solution Design • TASK-004B • Database & Data Model Design |
| Phiên bản | **B.4 v1.0 · DRAFT** · 16/12/2026 · chờ ChatGPT Deliverable Review và quyết định riêng của PO về HUMAN UAT |
| Trách nhiệm | Human PO/BA quyết định phạm vi và nghiệm thu. ChatGPT rà độc lập. Codex hợp nhất thiết kế và kiểm chứng tĩnh. |
| Căn cứ | CHG-033 · main · `868a0443b3ae15a3775588964853f075aa949a5a` · A.3 v1.0 đã nghiệm thu |
| Trạng thái hồ sơ quản trị | Phase 4 IN_PROGRESS · A DONE · B–F NOT_STARTED · P4-AC 0/7 ACCEPTED. Quyền thực hiện B.4 được PO cấp trong hội thoại. |
| Định danh bản kiểm | Báo cáo AI Verification đi kèm ghi SHA-256, byte, số dòng của file cuối. Các số dòng nguồn chỉ có nghĩa với baseline ở §3. |

**Đường đọc nhanh.** BA có thể bắt đầu từ [§24](#s24) rồi tra [§22](#s22) để đi từ ví dụ tới field. Người kiểm tra mô hình dùng [§7](#s07), [§11](#s11) và [§18](#s18). Các nghĩa vụ còn mở nằm tại [§25](#s25)–[§29](#s29).

| Mục | Mục | Mục |
| --- | --- | --- |
| [1. Document Control](#s01) | [11. Table and Column Specification](#s11) | [21. Transaction and Storage Boundaries](#s21) |
| [2. Purpose & Scope](#s02) | [12. Data Types and Representation](#s12) | [22. Field-to-Column Mapping](#s22) |
| [3. Source and Architecture Baseline](#s03) | [13. Raw Data and Source Storage](#s13) | [23. Bidirectional Traceability](#s23) |
| [4. Design Principles](#s04) | [14. Evidence and Claim Model](#s14) | [24. Design Walkthrough Verification](#s24) |
| [5. Conceptual Data Model](#s05) | [15. Reconciliation Model](#s15) | [25. Carry-forward Findings and Open Questions](#s25) |
| [6. Logical Entity Inventory](#s06) | [16. Snapshot, Manifest and Run Model](#s16) | [26. Dependencies and Handoff](#s26) |
| [7. Logical ERD](#s07) | [17. KPI and Reporting Model](#s17) | [27. Acceptance Criteria Verification](#s27) |
| [8. Cardinality and Optionality](#s08) | [18. Constraints and Data Quality](#s18) | [28. HUMAN UAT Evidence](#s28) |
| [9. Identity and Key Strategy](#s09) | [19. Normalization and Integrity](#s19) | [29. Limitations and Deferred Decisions](#s29) |
| [10. Physical Data Model Overview](#s10) | [20. Index and Access Pattern Design](#s20) | — |

<a id="s02"></a>

## 2. Purpose & Scope

Thiết kế này cho phép nhân viên đối soát và chuyên viên rà ngoại lệ trả lời ba câu hỏi. Một con số đến từ lần giao và vị trí nào? Tại thời điểm đánh giá, chứng từ nào cho phép dùng giá trị đó? Khi dữ liệu thay đổi, có thể đọc lại đúng kết luận cũ hay không?

Phạm vi là Demo MVP A chạy local với hai nguồn synthetic I (nội bộ) và P (đối tác), tiếng Việt, Unicode, VND, ngày nghiệp vụ theo Asia/Ho_Chi_Minh khi có căn cứ. Bốn đầu ra là Reconciliation Results (R), Exception List (E), Source Traceability (T) và Business Summary (B). T trong ngữ cảnh thời gian là cutoff.

B.4 đặc tả cấu trúc, ràng buộc, đường đọc và điều kiện chốt trên giấy. DDL, database, migration, thuật toán thực thi, UI, benchmark, kiểm chứng nghiệp vụ độc lập và HUMAN UAT nằm ngoài lượt này.

<a id="s03"></a>

## 3. Source and Architecture Baseline

Tại thời điểm lập B.4, quyết định của PO về mô hình có hiệu lực trong thiết kế. Việc nghiệm thu tài liệu và thay đổi hồ sơ quản trị có quy trình riêng.

### 3.1. Quyết định và nguồn kiểm tra

CHG-030 giữ ngoại lệ Phase 3. CHG-031 mở Phase 4, CHG-032 ghi R1/S2, CHG-033 đóng A. Hồ sơ cũ được đọc tại thời điểm ban hành. Bảng dưới nhắc lại phạm vi quyết định có hiệu lực trong [Decision Log](../project-management/decision_log.md), dòng 14–23.

| ID | Nội dung PO đã duyệt |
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

Final Revised PLAN Phase 4 §9 xác định nhiệm vụ B. Final TASK-004B PLAN §§27–33 xác định bốn bước, cấu trúc, AC, walkthrough, UAT và bàn giao. B.1 xác định grain. B.2 revised §§5–10 ngày 16/12 thay phần tương ứng của B.2 ban đầu. PO duyệt R-A, M2 và T1. B.3 kiểm chứng thiết kế, bản sửa §4 và §5 thay phần W9 và OQ trước đó. PO chấp nhận kết quả Reviewer 18/18 PASS WITH DISCLOSED LIMITATIONS và REV-004B-B3-15/17 SATISFIED AT DESIGN LEVEL. PO xác nhận diễn giải AP01/AP08 ở §25 và điều kiện R05/R06 tại TX3 ở §8.

| Tài liệu hội thoại | SHA-256 do PO hoặc Reviewer cung cấp, dùng để nhận diện phiên bản |
| --- | --- |
| Final TASK-004B PLAN | `fd43328648a7cf07e8713696f78cbf5ac395785365a61c053455cbca418722a9` |
| B.1 | `4d9b82e76335d46cb29c4ea05a19dc567b2c01bcff18a50966198c5cd5361e6c` |
| B.2 initial | `387b444b8f269333b97dae941f837daf768992da29794aeff0d91ee17daff2cf` |
| B.2 revised | `469ea7e07da6f4c31bad47ffcc2192de9de71ae7d03a0d092703dc1b57c01ec3` |
| B.3 original | `0810426d788fbca890fee9e5a05a8c6b98a8013c19d3f9dac6ee9679a45630b3` |
| B.3 targeted revision | `4770e905f1de4a71f063c11ebaf5d7b8eafe94ef2c2ec5a07916da769456dd60` |

### 3.2. Chỉ mục nguồn trong repository

Các ký hiệu DD, FM, DQ, RTM và SS lần lượt chỉ từ điển, mapping, chất lượng, truy vết và đặc tả nguồn. Locator dạng FM 125 là số dòng. FM-A-01 là mã mapping. A.3 có 115453 byte, SHA-256 `471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565`.

| Mã | Đường dẫn tương đối | Số dòng |
| --- | --- | --- |
| AGENTS | [AGENTS.md](../AGENTS.md) | 80 |
| README | [README.md](../README.md) | 33 |
| CSVI | [data/sample/phase_3/internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | 10 |
| CSVP | [data/sample/phase_3/provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | 10 |
| READMED | [docs/README.md](README.md) | 36 |
| BA | [docs/phase_1_business_analysis.md](phase_1_business_analysis.md) | 121 |
| MVP | [docs/phase_1_mvp_scope.md](phase_1_mvp_scope.md) | 79 |
| BR | [docs/phase_2_business_rules.md](phase_2_business_rules.md) | 738 |
| HAND | [docs/phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) | 124 |
| UAT | [docs/phase_2_business_uat.md](phase_2_business_uat.md) | 1028 |
| DT | [docs/phase_2_decision_table.md](phase_2_decision_table.md) | 142 |
| KPI | [docs/phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) | 465 |
| VR2 | [docs/phase_2_validation_report.md](phase_2_validation_report.md) | 520 |
| DD | [docs/phase_3_data_dictionary.md](phase_3_data_dictionary.md) | 345 |
| DQ | [docs/phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) | 470 |
| FM | [docs/phase_3_field_mapping.md](phase_3_field_mapping.md) | 740 |
| HU | [docs/phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) | 240 |
| SS | [docs/phase_3_source_specification.md](phase_3_source_specification.md) | 136 |
| PACK | [docs/phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) | 517 |
| RTM | [docs/phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) | 681 |
| VR | [docs/phase_3_validation_report.md](phase_3_validation_report.md) | 162 |
| CHG | [project-management/change_log.md](../project-management/change_log.md) | 47 |
| DEC | [project-management/decision_log.md](../project-management/decision_log.md) | 164 |
| CHECKLIST | [project-management/phase_checklist.md](../project-management/phase_checklist.md) | 502 |
| PHASE | [project-management/phase_status.md](../project-management/phase_status.md) | 47 |
| A3 | [docs/phase_4_solution_architecture.md](phase_4_solution_architecture.md) | 685 |

### 3.3. Phân công kiến trúc

A.3 §§7–11, 13, 17. C1 nhận và kiểm kê. C2 xác lập danh tính và phân hoạch. C3 đánh giá sáu chiều. C4 giữ lịch sử, ghim đầu vào và điều phối một writer. C5 lập chỉ tiêu, coverage và quyền công bố. C6 cho hai vai trò đọc và xuất đúng bản. Hợp đồng J01–J16 ở §26.

<a id="s04"></a>

## 4. Design Principles

**Bảo toàn trước khi diễn giải.** Mỗi literal, kể cả mã có số 0 đầu, giá trị lỗi hoặc chuỗi rỗng, có vị trí hoặc vùng byte. Giữ cả hai bản nếu chưa đủ chứng cứ chọn bản đại diện.

**Mỗi kết luận có ngữ cảnh.** Dùng K cho scope phiên bản p, kỳ C, cutoff T và version nghiệp vụ. Kèm s để xác định chính xác generation vật lý. Một K có thể có lịch sử attempt lỗi. C4 chỉ cho phép một bản chốt của K. Chỉ dùng evidence có thẩm quyền, hiệu lực và sẵn có tại T cho đúng mục đích.

**Tách lớp kiểm tra.** PK/FK bảo vệ cấu trúc. APP1/2 bảo vệ tư cách sử dụng dữ liệu. TX1–4 kiểm bộ dữ liệu tại ranh giới thích hợp. Nghĩa vụ thực chứng VER1 được bàn giao. Giá trị không biết, sai, ngoài miền, chưa được công bố và số 0 có chứng từ là những trường hợp riêng.

<a id="s05"></a>

## 5. Conceptual Data Model

Mỗi bản xuất có thể được giao nhiều lần. Một lần nhận có thể được đọc theo nhiều phiên bản parser. Manifest chọn cách đọc cho từng receipt. Chỉ sau khi gắn các vị trí vào phạm vi và thời điểm đánh giá mới diễn giải chúng thành đối tượng nghiệp vụ.

1. **Nguồn và chứng từ.** Theo G01–03 và G06 từ bản xuất, vị trí đến gốc có căn cứ. Lần theo từng lời trong phiếu khi xác minh quan hệ.
2. **Phân hoạch.** G04–05 gom ứng viên theo phía và đặt vào Unit. G12 xác định phạm vi. Vị trí chưa gán có lý do riêng. Một đối tượng phạm vi độc lập có thể tạo Unit không có Candidate.
3. **Đánh giá.** G07 giữ khoản. G08 cố định phiên bản. G09–11 giữ kết luận, căn cứ, mã và vị trí.
4. **Báo cáo.** G14 ghi đúng member của từng đại lượng. G13 tổng hợp có coverage và giới hạn công bố. Việc mở chi tiết không thay đổi số đếm.

Ví dụ tại SC-08a, hai lời xác nhận cùng khoản IT-027 cho hai đường về chứng từ và một member phí 5000 VND. Bắt đầu ở khoản khi cộng tiền, bắt đầu ở lời khi kiểm chứng cứ.

<a id="s06"></a>

## 6. Logical Entity Inventory

Mỗi dòng mô tả một loại đối tượng nghiệp vụ. Giao tiếp, lưu trữ và nguồn có thể có grain khác nhau. Xem RTM 100–113 và ma trận hai chiều ở §22.

| Nhóm · định nghĩa | Chủ thể và vòng đời | Liên kết chính | Rủi ro khi gộp sai |
| --- | --- | --- | --- |
| G01 Source Export · một bản của một phía theo khai báo/version | Chủ I/P cấp, C1 nhận. Có thể nhận lại cùng bản | Export 03, delivery 04, receipt 07, byte 01, projection 43 và lựa chọn 44. SS §3/5, FM-A-05 | Dùng digest làm danh tính giao sẽ mất một receipt khi giao thật hai lần |
| G02 Raw Occurrence · lần thấy record tại vị trí của bản nhận | C1 giữ raw, C2 diễn giải. Raw bất biến, gán theo K | Position 08 loại record, ô và vùng con. Projection 43, ledger 45 và review 25 cho record. FM-A-06/07/31 | Dùng số dòng đơn thuần sẽ trộn `I/2` giữa hai bản hoặc hai lần giao |
| G03 Source Original · gốc có căn cứ trong namespace của phía nguồn | Chủ nguồn xác nhận, C2 đánh giá tại T. Một gốc có nhiều lần thấy | Original 21, trạng thái gốc/nguyên vẹn ở 25, claim usage 34. FM-A-22–25 | Dùng original làm nội dung duy nhất xóa mất amount đổi của SC-03b |
| G04 Candidate · ứng viên một phía trong K | C2 lập từ occurrence đủ điều kiện. Membership có thể đổi ở bản sau | Candidate 24, membership 25. FM-A-26/27 | Đếm lần xuất thay Candidate làm SC-03a có thừa ứng viên I |
| G05 Reconciliation Unit · phần tử phân hoạch trong K | C2 lập từ Candidate hoặc đối tượng phạm vi. C3 đánh giá | Unit 23, business object 22, Candidate 24, scope proof 34. FM-A-28–30 | Một nhóm 1:2 bị biến thành hai cặp, hoặc Q1 bị mất |
| G06 Supporting Evidence · document/version/item/claim | Chủ phiếu cấp, C1 giữ, C2/C3/C5 xác minh theo mục đích/T | 09–13, manifest 17/42, usage 34. SS §4, FM-A-08–19 | EV-013/g.2 và l.2 bị ghi đè nếu chỉ giữ số phiếu |
| G07 Fee / Adjustment Item · một khoản của một giao dịch, có mô hình và chiều | Chủ M/F/J cung cấp, C3 xác minh, C5 tổng hợp | Economic object 22, item 28, nhiều lời qua 34. FM-B-07/08 | Hai phiếu của IT-027 làm 5000 thành 10000 |
| G08 Assessment Snapshot · bộ đánh giá có input cố định trong K | C4 điều phối. Attempt lỗi và bản chốt trước cùng tồn tại | Manifest 14–17/42/44, run 18, attempt 19, snapshot 20. A.3 §9.1 | Attempt lỗi xuất hiện như snapshot hoàn tất |
| G09 Outcome và Basis · một kết luận và căn cứ trên Unit × snapshot | C3 lập sau sáu chiều. Giữ cả chiều thiếu hoặc ngoài miền | 26/27/29 + usage 34. FM-D-04–07 | Nối với ba reason của X1 nhân số outcome |
| G10 Reason · một mã trên Unit × snapshot | C3 ghi role/mức xác nhận. Chuyên viên rà | Reason 30, review note 41. FM-D-09–12 | Ba mã X1 bị tính thành ba Unit ngoại lệ |
| G11 Reason Occurrence · một vị trí phân biệt của mã trên Unit × snapshot | C3/C6 lần về record, field, phiếu hoặc bước đánh giá | Site 31, quan hệ vị trí 32. FM-D-08 | Hai dẫn chiếu `u/7` nhân V(c) |
| G12 Reporting Scope · phạm vi/kỳ và nguồn phải nhận theo bản khai | Chủ nguồn/BA xác minh. Scope có thể nhiều lần chốt, có overlap | 02/40 và ảnh chụp inventory 14–16/44. FM-A-20, E18/E21 | Hai scope chồng lấn bị cộng cả giao |
| G13 Business Summary · một báo cáo của K đã chốt | C5 lập, C4 lưu, C6 trình. Bản sau có predecessor | Thực thể logic Summary đọc qua 20/36–38. FM-E-01/02/04 | Cộng bản trước và sau làm lẫn hai lần chốt |
| G14 KPI Contribution · tư cách/giá trị của một member đối với một đại lượng trong bản | C5 lập. Một member có thể đủ ở chỉ tiêu này, thiếu ở chỉ tiêu khác | Endpoint 33, metric 36, contribution 37, cause 38. FM-E-03/05–17 | Lấy số phiếu phí làm mẫu coverage thay cho số cặp |

**Đối chiếu nhóm.** G01 export `01/03/04/07/43`, G02 occurrence `08/25/43–45`, G03 Original `21/25`, G04 Candidate `24/25`, G05 Unit `22–24`, G06 evidence `09–13/17/42`, G07 fee/J `22/28/34`, G08 snapshot `05/06/14–20/39/42/44`, G09 assessment/outcome `25–29/34`, G10 reason `30/41`, G11 vị trí reason `31/32`, G12 scope `02/14–16/40/44`, G13 Summary `35/36/38`, G14 contribution `33/34/37/38`. Đây là các điểm vào của 14 nhóm, một bảng có thể phục vụ nhiều nhóm.

<a id="s07"></a>

## 7. Logical ERD

Sơ đồ dưới đây là bản đồ đường truy nghiệp vụ. Mũi tên trong bản đồ thể hiện hướng lần dữ liệu. Chiều FK và bội số chính xác nằm trong sổ cạnh và sơ đồ kề.

### 7.1. ERD nghiệp vụ theo trạng thái

Đọc từ trái sang phải. Một nhánh có thể dừng tại raw, tại claim hoặc tại Unit. Quan hệ nhiều bước có FK thành phần ở §11. Bảng §7.2 ghi hai chiều cho từng cạnh.

```text
03 Export → 04 Delivery → 07 Receipt → 43 Projection → 08 Position
                         14 Manifest → 44 Pin ↗           ↓
09 Document → 10 Version → 11 Item → 12 Claim         45 Ledger
                                     ↓                     ↓ record
                       17 / 42 → 33 / 34 ↔ 21 Original ← 25 Review
                                                           ↓ R05
                                                        24 Candidate
                                                           ↓ R06
                                  22 Scope object → 23 Unit
                                  26 Dimension ←─────┤  └→ 30 Reason ↔ 32 ↔ 31 Site
                          27 Quantity / 28 Item ←────┤
                                     29 Outcome ←────┘
14 Manifest ← 18 Run ← 19 Attempt ← 20 Snapshot → 36 Metric → 37 Member → 38 Cause
                                     ↓               ↕           ↕
                                    35 DQ ←──── 33 Endpoint ↔ 34 Usage
```

R05 giữ occurrence → Candidate ở 0..1 cả hai trạng thái. Chiều Candidate → occurrence từ 0..n ở draft thành 1..n cùng phía tại TX3. R06 cho phép Candidate → Unit từ 0..1 ở draft và đúng 1 khi committed. Scope Unit có thể rỗng khi có căn cứ độc lập. Các row hiện hữu vẫn phải đúng khóa, CHECK và typed shape.

### 7.2. Relationship Edge Register

R01–18 kế thừa B.1. R19–24 bổ sung đường kiểm kê, phiên bản và phụ thuộc giá trị. Hai chiều đọc theo A→B / B→A. I là cạnh tham gia định danh, N là cạnh không cấp định danh. Dấu * chỉ điều kiện theo subtype hoặc căn cứ. U trong cột giới hạn là chưa xác định từ nguồn.

| Cạnh · A → B | Hai chiều và loại | Phiên bản, điều kiện và đường vật lý | Căn cứ |
| --- | --- | --- | --- |
| R01 Export → occurrence | `0..n / 1`, N, nhiều FK | 03–04–07–43–08, lọc record của projection được ghim. Header-only có 0 record | SS §5 · FM-A-05–07 |
| R02 Delivery → receipt | `0..1 → 1* / 1`, N | F07.1 + U07(d). Một receipt khi C1 xác nhận lần giao · request chưa xác minh có thể còn ở 05/39 | A.3 J07/16 · TX1 |
| R03 Receipt → export | `1 / 0..n`, N | 07–04–03. Số lần giao thật khi khai báo mơ hồ **U** · digest không phân xử | A.3 §9.1 |
| R04 Occurrence → Original đã chứng minh | `0..1 / 1..n*`, N | 25.o/F25.3, 34. Trong `s` có thể để trống · Original được gọi là đã quan sát khi có vị trí và chứng cứ | FM-A-22–25 · DEC-006 |
| R05 Occurrence → Candidate | Draft 0..1 / 0..n. Committed 0..1 / 1..n cùng phía, N | F25.4. Khi chốt mỗi Candidate có member cùng phía · record giữ chờ vẫn có 45/25 | FM-A-26/27/31 · TX3 |
| R06 Candidate → Unit | Draft 0..1 / 0..n. Committed 1 / 0..n*, N | F24.2 trong `s`. Cặp đủ điều kiện có 1I+1P, nhóm giữ tập cạnh tranh, Unit đối tượng phạm vi có thể có 0 | FM-A-28 · A.3 §18.3 |
| R07 Scope Unit → đối tượng và căn cứ | `1* / 0..1` cho đối tượng · `0..n / 0..n` cho usage, N | F23.2 + partial U23, 33/34→08/12/31. Khi chốt cần đối tượng và căn cứ định danh thật. Số claim/site cần trong mọi tình huống **U** | A.3 §18.3 · FM-A-28–30 |
| R08 Snapshot → Unit | `0..n / 1`, I | F23.1 · mọi Unit thuộc đúng `s`, kể cả khi dùng lại label ở version khác | SS §5 · DEC-010 |
| R09 Unit → outcome/basis | `0..1 → 1 / 1`, I | F29.1, PK29. Sáu chiều, DT, step, kết luận và basis cùng `s` khi chốt | FM-D-04–07 · TX4 |
| R10 Unit → reason | `0..n / 1`, I | F30.1, partial U30. Có thể thiếu primary · giữ được Unit và tình trạng đó | FM-D-09–11 |
| R11 Reason ↔ site | `0..n* / 0..n`, I qua 32 | F32.1/.2 · một association đúng một reason và một canonical site. Min chung cho mọi reason **U** | FM-D-08/09 · RTM nhóm 11 |
| R12 Khoản ↔ claim | `0..n* / 0..n*`, N qua usage | 28–33–34–33–12. Số lời/đối tượng một lời có thể chứng minh **U** theo nội dung · phải đủ authority trước khi nhận giá trị | BR-B-04/05 · FM-B-07/08 |
| R13 Claim ↔ assessment | `0..n / 0..n`, N qua usage | 17/42 ghim evidence · 33/34 ghi đích, input, purpose, authority tại T · dependency thiếu có site/GAP | DQ §3 · FM-D-04 |
| R14 Snapshot → manifest / predecessor | `1 / 0..n` · `0..1 / 0..n`, N | 20–19–18–14 và F18.3. Predecessor đã chốt, có lý do, không vòng · cùng chuỗi được chứng minh. Có thể phân nhánh | A.3 §9.1 |
| R15 Snapshot → membership | `0..n / 1`, I | 23/24/25/37/45 mang `s`. Snapshot kế tiếp có tập mới · lịch sử từng tập bất biến | SC-05/v1–v2 · TX2/3 |
| R16 Scope-version → Summary | `0..n / 1`, N | 02–14–18–19–20–36. Chọn đúng `p,C,T,s` · scope chồng lấn giữ tập riêng tới khi có căn cứ | BR-E-06 · OQ-F-07 |
| R17 Metric → contribution | `0..n / 1`, I | F37.1/.2, member đúng grain, mỗi member một lần/measure. Có metric mẫu rỗng | FM-E-01/03/04 |
| R18 Run → attempt → generation | `0..n / 1` · `0..1 / 1`, I rồi N | F19.1/F20.1 + U20. Có thể lỗi giữa chừng · tối đa một generation chốt/run | A.3 §9.1 |
| R19 Receipt → projection → vị trí | `0..n / 1` · `0..n / 1`, N | 07–43–08. Một projection đã ghim có tập vị trí đầy đủ theo contract hoặc một vùng có biên và GAP | SS §5 · FM-A-06/07/31 |
| R20 Expected source → slot ↔ receipt | `0..n / 0..1` toàn lịch sử · `0..n / 0..n` qua 16 | F15.2/F16.1/.2, 40.p=14.p. Khi chốt mỗi expectation có đúng một slot kiểm kê trong `m` · slot observed-only có thể thiếu expectation | DQ-01 · SC-01a/15b |
| R21 Manifest ↔ receipt được ghim | `0..n / 0..n`, I qua 44 | PK44(m,r), F44.1/.2. Mỗi membership chọn đúng một `j` của `r` · gồm cả nguồn cách ly có lý do | A.3 §§9–10 · TX2 |
| R22 Snapshot ↔ vị trí cần rà | `0..n / 0..n`, I qua 45 | F45.1/.2, F25.2. Đúng một `(s,v)` cho mỗi vị trí trong tập bắt buộc §13 · không có entry ngoài manifest | FLD-A-012 · FM-A-31 · TX3 |
| R23 Giá trị đích ↔ input cụ thể | `0..n / 0..n`, N qua 34 | F34.1/.2 + selector §23. Giá trị chốt có input thực hoặc trạng thái thiếu/ngoài có căn cứ · raw nguyên cấp lần về cấu trúc 08/43/07 | FM từng field · DQ lineage |
| R24 Scope-version → root / predecessor | `1 / 1..n*` · `0..1 / 0..n`, N | F02.3/.1. Root tự neo · predecessor khác chính nó, cùng root, không vòng. Căn cứ tương đương scope **U** nếu chủ nguồn chưa xác nhận | FM-A-20/E-01/18/20 · OQ-F-07 |

### 7.3. Sơ đồ kề vật lý

Ở mỗi bảng con, thứ tự cha khớp số thứ tự n trong Fxx.n ở §11. Mỗi token là một FK riêng. Ví dụ 25 → 45!i¹ dùng khóa của ledger và cho tối đa một raw_review trên mỗi entry.

| Ký hiệu | Ý nghĩa |
|---|---|
| `!` / `?` | Từ một row con tới cha tương ứng là `1..1` / `0..1`. Nhánh subtype được chọn phải có **đủ** tuple dù ký hiệu toàn bảng là `?` |
| Không có `¹` / có `¹` | Từ cha tới các row con là `0..n` / `0..1` theo FK và PK/U ở mức bảng. Min tại chốt hoặc max hẹp hơn cho một subtype xem R/TX bên dưới |
| `i` / không có `i` | Identifying / non-identifying ở register vật lý. `i` khi toàn bộ cột nối của con nằm trong PK con |
| Draft | PK/U/FK, miền và shape áp dụng cho từng row đã ghi. Các tập kết quả có thể đang thiếu row |
| Chốt | Các ràng buộc trên tiếp tục áp dụng, cộng TX1–TX4 và các invariant tại §§8, 13, 18, 21. Một GAP được ghi đúng cho phép chốt có giới hạn công bố |
| Version | `s` cùng generation · `m` cùng manifest · `p` đúng khai báo · `j` đúng projection của `r`. Cạnh tới đối tượng toàn cục phải chứng minh membership/usage khi dùng trong `s` |
| Locator | 01–13/39/40/43 — SS §§2–5, FM-A-05–19, A.3 J01–08/16. 14–20/42/44 — A.3 §9.1, DQ-01. 21–32/41/45 — FM-A-22–31/B/C/D, A.3 §§9–10,18.3. 33–38 — FM-D-07–11/E, DQ lineage, A.3 J10–13 |

```text
01  —
02  02? 01! 02!                         03  01!
04  03! 02? 01!                         05  04?
06  39!i 01!                            07  04!¹ 01!
08  43! 08? 08?                         09  —
10  09! 01! 05? 10?                     11  10!
12  11!                                 13  12! 12? 10!
14  02! 01! 01! 01!                     15  14!i 40? 01!
16  15!i 44!i                           17  14!i 12!i
18  05!¹ 14! 20?                        19  18!i
20  19!¹                                21  —
22  20!i                                23  20!i 22?¹
24  20!i 23?                            25  20!i 45!i¹ 21? 24?
26  23!i                                27  23!i
28  20!i 23! 22! 22?                    29  23!i¹
30  23!i                                31  20!i 08? 12? 23? 26? 15? 11?
32  30!i 31!i
33  20!i 08? 21? 24? 23? 26? 30? 31? 32? 28? 22? 15? 07? 12? 27? 29? 36? 37? 35?
34  33!i 33!                            35  31!
36  20!i                                37  36!i 33!i
38  37!i 33? 35?                        39  05!i
40  02! 01!                             41  23!i 12? 31?
42  14!i 13!i                           43  07! 01! 01!
44  14!i 43! 01?                        45  20!i 08!i
```

<a id="s08"></a>

## 8. Cardinality and Optionality

| Quan hệ trong s | Draft | Committed | Cơ chế và giới hạn |
| --- | --- | --- | --- |
| Occurrence → Candidate | 0..1 | 0..1 | PK25(s,v), F25.4(s,k). Record giữ chờ có k trống, lý do và ledger. |
| Candidate → Occurrence | 0..n | 1..n cùng phía | Đối tập 25 theo (s,k) với 24, rồi xác minh phía từ 08→43→07→04→03 tại TX3. |
| Candidate → Unit | 0..1 | 1 | F24.2(s,u). u có thể NULL trước TX3. Tại chốt cần đúng một Unit trong s. |
| Unit → Candidate | 0..n | Theo loại Unit | Cặp đủ căn cứ 1I + 1P, nhóm giữ tập cạnh tranh, đơn lẻ giữ phía thấy được, Scope Unit có thể rỗng khi có đối tượng và chứng cứ độc lập. |

Bộ ba trên thuộc R05/R06, B.2 revised §5.2 và TX3. Ở draft, một Candidate chưa có member hoặc chưa gắn Unit vẫn có thể tồn tại. Một FK có giá trị sai hoặc một typed shape thiếu thành phần bắt buộc vẫn bị từ chối. C4 kiểm PK, FK, UNIQUE, CHECK, NOT NULL và shape áp dụng cho từng row từ lúc ghi. Completeness của tập được xét tại TX tương ứng. Attempt lỗi giữ điểm dừng, không được coi là dữ liệu đã chốt.

Khi chưa có bằng chứng lập Unit, giữ 45 và 25 đối với record đã định vị. Q1/O1 có 22 và chứng từ riêng, khác I/2 của SC-19a. Xem §15 và W4/W5.

<a id="s09"></a>

## 9. Identity and Key Strategy

| Cách chọn | Áp dụng | Collision hoặc giới hạn |
|---|---|---|
| Natural key | Mã catalog được phê duyệt như KPI, dimension, DT, reason trong version quy tắc đã ghim | Một reason code hoặc KPI ID đứng riêng chưa xác định bản ghi kết quả |
| Surrogate | Byte artifact, export, receipt, phiếu, claim, original, run, snapshot | Surrogate giúp giữ được bản chưa rõ nghĩa. Các điều kiện nhận diện giao, khoản và member vẫn phải kiểm |
| Composite | `(s,v)`, `(s,u,dim)`, `(s,u,code,l)`, `(s,kpi,measure,h)` | Bỏ `s` trộn lịch sử. Bỏ `l` mất vị trí. Bỏ `measure` trộn eligibility |
| Hybrid | `delivery.d` + U(namespace,token), `financial_item.f` trong s + U theo khoản giao dịch, `endpoint.h` trong s + typed uniqueness | Tránh ép raw ID hoặc digest thành business identity. C4 phải xác minh token theo đúng đích trước khi ghi |

`0012` và `12` giữ literal riêng. Reference lặp không tạo uniqueness. EV ID không unique theo claim. Digest không unique theo delivery. Cùng Unit label ở hai snapshot, cùng code ở hai Unit, cùng vị trí số 2 ở hai receipt và cùng KPI ở hai bản đều phân biệt bằng các khóa trong §11. Cùng request khác payload đi vào `request_event` với kết quả conflict, không đổi binding gốc.

### 9.1. Namespace, vị trí và đối tượng

| Đối tượng | Identity và uniqueness | Phản ví dụ, xử lý |
|---|---|---|
| Raw site | Trong `s` — loại RAW, `v` của đúng `(r,j)` và vị trí con thực. Nếu `v` đã là ô thì dùng chính ô đó. Đường biểu diễn tương đương qua record/ordinal phải resolve về cùng ô | I/2 ở `r1` và I/2 ở `r2` khác nhau. `amount` ở hai record khác nhau cũng khác. Hai nhãn của cùng ô resolve về một site |
| Evidence site | ITEM `(ei,subpath)` với `ei→11(ev,item_locator)` · CLAIM `(c,part/subpath)` khi chính phần lời là nơi phát sinh. Subpath chuẩn có giá trị root rõ ràng | Cùng EV ID, khác item hoặc claim vẫn phân biệt. Nếu hai lời chỉ **dẫn** cùng nơi phát sinh thì xếp theo site của nơi được dẫn |
| Dimension, context, dependency thiếu | DIM `(u,dim,path)` · SLOT `(m,slot,path)` · thiếu riêng cho một Unit dùng `(u,dim,m,slot,path)` khi có đủ những đối tượng đó · thiếu ở mức snapshot dùng `(s,path)` với path typed chỉ đúng dependency | Không tạo raw giả phía P. Một nguồn thiếu toàn kỳ có một slot site · hai Unit có hai dependency theo ngữ cảnh nếu thực sự khác. Context và alias resolver phải có căn cứ |
| `31.site`, `32.reason_position` | `PK31(s,l)`, `U31(s,site_token)` · `locator` là nhãn hiển thị. `site_token` mã hóa loại site và tuple trên. CK31 bắt buộc đúng payload theo loại, path có kiểm soát · các cột không thuộc nhánh để NULL. PK32 `(s,u,code,l)` | SC-14a/v1 — hai dẫn `u/7` cùng mục `EV-081/r.1` của ref `0397`, gắn I/3,P/3. Một ITEM site, một 32 cho `u,F_MISSING`, dù 34 có hai citation. `V(F_MISSING)=1` |
| `28.financial_item` | `PK(s,f)`, `U(s,txn_ref,item_ns,item_ref)`. `txn_ref` là 22 loại giao dịch · `item_ns` là hệ định danh khoản có căn cứ. `item_ref` nguyên chuỗi. Claim chỉ rõ khoản và namespace dùng được trong `s` | SC-08a — `f.a`, `f.b` cùng IT-027 của giao dịch 5738 ⇒ một khoản, fee 5000 VND một lần. Hai IT khác nhau cùng 5000 vẫn có hai `f`. Cùng token IT ở hai namespace đã chứng minh khác nhau cũng có hai `f` |
| Claim mâu thuẫn về khoản | `item_kind`, direction, currency, model là mô tả có thể tranh chấp. Nếu issuer thực sự tái dùng mã theo một danh mục định danh, danh mục đó phải được chứng minh trong `item_ns`. Không tự lấy từng giá trị claim làm namespace | Cùng IT/txn, claim lệch chiều/model/currency hoặc 5000/3000 ⇒ một khoản tranh chấp, từng lời còn ở 12/34, các trường chưa phân xử có thể NULL, chưa cộng. Nếu chính danh tính còn mơ hồ, giữ claim/GAP cho tới khi phân được đối tượng |
| `02.scope_version` | `p` định danh một bản khai bất biến · `scope_root` định danh chuỗi phạm vi có căn cứ, root tự neo · `prior_p` cùng root, có bằng chứng và không vòng. 14 ghim `p,T` · 02 giữ kỳ C · 18/20 xác định bản chạy và `s`. Label là thuộc tính hiển thị | Hai scope cùng label hoặc có member chồng lấn có thể có hai root. Sửa expected sources ⇒ tạo `p2` với bộ 40 mới, giữ `p1`. So sánh theo hai `p,m,s` và member. Khi chưa rõ hai scope cùng loại, giữ khai báo riêng và ghi câu hỏi. OQ-F-07 `OPEN` |

### 9.2. Typed Endpoint Register

Mỗi row 33 có `s,h,kind,identity_token` bắt buộc. Trong bảng, **chỉ các cột payload được liệt kê được phép có giá trị, tất cả payload còn lại bắt buộc NULL**. Các target có `s` dùng chính `33.s`. Token là `Enc(s,kind,đầy đủ khóa đích)`, uniqueness `U33(s,kind,identity_token)`. Hàng có `(s,member_h)` trong nhánh contribution tham chiếu đúng member của đúng metric qua khóa 37 bốn phần.

| Kind | Relation, target key | Payload bắt buộc / FK33 | Membership và grain · trường hợp phân biệt |
|---|---|---|---|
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

**Canonicalization do C4 kiểm.** Input là `s`, kind trong catalog, khóa target typed và locator/proof khi cần resolve. Encoding thiết kế có version, mã loại, số thành phần, rồi với mỗi thành phần có type, độ dài byte và dữ liệu. TEXT dùng UTF-8 chính xác với so sánh BINARY, ID `0012` còn nguyên. Integer dùng một dạng chính tắc. Thứ tự tuple cố định. Lưu chuỗi hex của encoding nếu dùng cột TEXT. Ví dụ `("ab","c")` và `("a","bc")` có độ dài thành phần khác nhau.

C4 resolve target thật, tính token, kiểm cùng tuple và membership, rồi tái dùng `h` đã có hoặc cấp `h` dưới uniqueness. Từ chối token sai khi giải mã, shape thiếu, payload thừa, target khác `s/m`, alias chưa phân xử hoặc token đã dùng với typed key khác. Với FK ghép nullable, **kiểm hiện hữu từng thành phần của nhánh đã chọn trước kiểm FK**. Link contribution tạo theo thứ tự member nghiệp vụ → 37 → endpoint của chính contribution, METRIC/CONTRIBUTION/DQ dùng làm đích lineage, không tự trở thành member tiền hoặc Unit. C5 kiểm grain trước khi chốt.

Bảng 33 định vị đối tượng. Bảng 34 xác định chính xác thuộc tính mà phép tính dùng. Xem selector ở §23 và đường truy AP08 ở §20.

<a id="s10"></a>

## 10. Physical Data Model Overview

SQLite là kho bền vững theo DEC-009 S2. Đặc tả 45 bảng trong §11 xác định cách biểu diễn và kiểm tra. Các bảng con lặp giữ từng thành viên, còn BLOB bảo toàn luồng byte. Cột kỹ thuật thừa hưởng căn cứ và vòng đời L của bảng. Mỗi tham chiếu chi tiết tra được qua Fxx.n.

| L | Căn cứ, nguồn có thẩm quyền | Vòng đời và kiểm tra |
| --- | --- | --- |
| L1 | SS §§2–5, FM-A-01–07/31, J01/02/07/16. Chủ nguồn khai, C1 lập vị trí, C4 giữ bằng chứng. | TX1 giữ bản nhận và gốc bất biến. Cách đọc mới thêm projection. Đối inventory tại TX2/3. |
| L2 | SS §4, FM-A-08–19, DQ-07. Chủ phiếu cấp, C1 giữ từng lời. | Phiên bản mới và thay đổi có hiệu lực riêng. APP1 xét khi dùng, bảo toàn lịch sử. |
| L3 | A.3 §9.1, J04/06–08/10–13/16. Request và event do C4 quản. | Ghi intent, sự kiện, attempt, lỗi hoặc generation. Chỉ state hợp lệ được chuyển. TX1–4. |
| L4 | A.3 §§9–10, FM-A-20/21, E18–21, DQ-01. Inventory từ scope và nguồn thực nhận. | C4 ghim tập trước run tại TX2. Thay đổi tạo phiên bản khác. |
| L5 | DEC-006, FM-A-22–25 và claim gốc. | C2 xác minh theo phía và namespace. Tư cách trong từng s ở 25/34. |
| L6 | FM-A-26–31, SS §5, J09. C2 dựa vào ledger và chứng cứ. | Xây theo s. TX3 kiểm phân hoạch. Giữ cả vùng chờ và cách ly. |
| L7 | DEC-003–006/010, FM-B/C/D, DT, J10. C3 và nghiệp vụ. | Theo s, kiểm tại TX4. Note giữ câu hỏi riêng. Không đổi kết luận lịch sử. |
| L8 | DQ §3 và DQ-11, J09–13. Producer của từng giá trị, C4 quản khóa. | APP2 xác định đúng đối tượng. TX3/4 kiểm lineage và thiếu hụt. |
| L9 | DEC-007, KPI Dictionary, FM-E-01–17, J11/12. C5 lập từ member. | TX4 đối tập trong s và quyết định công bố từng measure. |

Sáu named projections kế thừa gồm Reconciliation Results, Exception List, Source Traceability, Business Summary, intake inventory trước run và lịch sử request/run/attempt. `43.raw_projection` là relation vật lý lưu một lần diễn giải có version.

Ba lớp tách biệt trong phép đọc gồm dữ liệu tiếp nhận chưa thành kết luận, lịch sử kỹ thuật của từng attempt và các view nghiệp vụ cùng bản chốt. I01–14 ở §20 hỗ trợ truy vấn. Chưa đo chi phí.

<a id="s11"></a>

## 11. Table and Column Specification

Để đọc một thuộc tính, chọn mã bảng ở §11.1, tra các FK có cùng tiền tố tại §11.2 rồi kiểm điều kiện áp dụng ở §11.3 và §18. Ví dụ 25.k là liên kết tùy chọn của record với Candidate theo F25.4.

### 11.1. Danh mục cột và khóa

Mỗi mục là `tên:kiểu`. Dấu ? sau kiểu cho phép NULL. Mọi cột còn lại có NOT NULL tường minh, kể cả thành phần PK ghép. PKxx và Uxx dùng ID bảng xx. Dấu + tách các khóa U độc lập. Điều kiện trong ngoặc vuông giới hạn miền duy nhất. ID và khóa TEXT dùng BINARY. Tên, thứ tự và phạm vi theo B.2 revised §10.1. Mỗi cột tra được kiểu và miền tại §12, nguồn L tại §10, CHECK tại §18 và phép sinh tại §22 hoặc J tại §26.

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

**24 và 25 trong lúc xử lý.** 25.k và 24.u nullable. Mỗi occurrence có 0..1 Candidate ở cả hai trạng thái. Candidate có 0..n occurrence và 0..1 Unit khi draft. Khi committed phải có 1..n occurrence cùng phía và đúng 1 Unit. TX3 kiểm tập, không thay nullability của cột. Scope Unit rỗng cần căn cứ độc lập.

### 11.2. FK và chiều tham chiếu

Đọc đúng thứ tự tuple. Cột đi ghi số cha trên một con, phần trong ngoặc chỉ cột con có thể NULL. Cột về ghi số con trên một cha tại lớp cấu trúc. I dùng toàn bộ cột nối trong PK con, N là các trường hợp còn lại. Các chiều có điều kiện phải đọc cùng §§7–9. Chính sách chung cho 110 FK là RESTRICT khi xóa cha hoặc cập nhật khóa đang được tham chiếu. Mọi ID đã phát hành bất biến. Không cascade làm mất lịch sử.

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

Với từng cạnh, kiểm đủ thành phần, thứ tự, kiểu, BINARY và PK hoặc U vô điều kiện của cha. Khi có NULL, kiểm riêng shape và điều kiện nghiệp vụ. Cột s không tự bảo đảm claim nằm trong 17 hoặc receipt nằm trong 44. Xem APP1/2 và TX2–4.

### 11.3. Các cột cần đọc cùng nhau

| Cột | Nghĩa, miền, nguồn và xử lý thiếu |
|---|---|
| `04.identity_ns/identity_token/proof` | Namespace và danh tính lần giao **đã phân biệt**, có artifact làm căn cứ. Nếu chưa phân biệt được, giữ 05/06/39 ở trạng thái chờ. A.3 §9.1 |
| `08.parent_v/source_v` | `parent_v` là record/header cha của vị trí trong **cùng projection j của receipt**. `source_v` là vị trí nguồn của một view dẫn xuất khi có căn cứ cho liên hệ đó. Không tự nối theo số dòng |
| `08.locator/ordinal/name/literal` | Locator phân biệt vị trí trong projection j. Ordinal theo vị trí thực, tên header có thể trùng hoặc vắng. Literal rỗng có thể là chuỗi rỗng · không decode được dùng NULL và giữ dải byte/lỗi |
| `08.byte_lo/hi`, `line_lo/hi` | Khoảng byte `[lo,hi)`. Dòng vật lý đầu/cuối khi xác lập được. Record logic có header là 1. Vùng quote hỏng không được gán số record suy đoán |
| `11.parent_locator`, `12.part/word_no`, `13.part/effect_ev` | Locator cha của mục, thứ tự lời trong mục, phần lời bị tác động và version phát sinh thao tác. Giữ được thay/rút một phần |
| `12.issuer`, `34.verified_by/verified_at/state` | Issuer nguyên văn khác với người/thời điểm xác minh và trạng thái dùng lời cho mục đích cụ thể. Thiếu issuer được phép lưu |
| `14.rule_a/map_a/config_a` và ba `*_version` | Vừa ghim đúng byte vừa giữ tên phiên bản đã công bố. Hai bản cùng byte vẫn có thể mang version label khác |
| `15.expected_ref/expectation` | Nhãn khai báo/đối tượng nguồn ở manifest và FK tới mục dự kiến trước run nếu có. Nguồn nhận ngoài inventory phải hiện trạng thái tương ứng |
| `22.object_token/identity_literal` | Token kỹ thuật của đối tượng đã phân biệt và danh tính nguyên văn trên căn cứ. Thuộc `s` và `object_kind`. Khi căn cứ chưa đủ, giữ claim hoặc giả thuyết |
| `23.z` | Chỉ đường nhận diện Scope Unit qua đối tượng phạm vi. Đích `txn_ref/model_ref` của 28 dùng vai trò đối tượng khác |
| `25.o/k` và ba `*_state` về nhận diện | Liên kết đã chứng minh có thể vắng. Trạng thái gốc, nguyên vẹn và duplicate độc lập. `assignment_reason/owner` ghi lý do chờ và nơi rà |
| `25.basis/direction/currency`, `status_map` | Cơ sở gross/net, chiều, currency và MAP-D áp dụng cho **một phía ở K**. Nghĩa được hỗ trợ bởi M/S/B và raw qua 34 |
| `26.applicability/state/result/basis_role` | Có thuộc miền không, mức đủ căn cứ, kết quả chiều và vai trò trong basis. Các chiều giữ giá trị miền riêng |
| `27.quantity`, `28.item_ref` | Đại lượng cấp cặp lấy từ FM-B/C. `item_ref` là căn cước khoản đã phân biệt trong phạm vi giao dịch và item_ns, không dùng số tiền làm danh tính |
| `29.dt/step/basis` | DT ID, bước thực tế trong bảy bước và căn cứ lựa chọn. Hai bước DT-D-01 phân biệt được |
| `31.path/locator`, `33.identity_token` | Path chi tiết trên đích, locator hiển thị và site_token định danh site, token chính tắc từ **bộ khóa đích có kiểu**. Không chấp nhận token tùy ý thay cho FK |
| `34.purpose/rule_key/mapping_key` | Lần dùng có mục đích, rule và mapping trong version của manifest. Mapping có thể vắng ở một cạnh kỹ thuật thuần túy |
| `36.measure/population/member_kind` | Thành phần định nghĩa của KPI, bao gồm tập, đơn vị, phía/cơ sở/chiều/currency hoặc code khi có. Một measure có một grain member xác định |
| `36.enough/missing/outside` | Số member theo đại lượng. NULL khi chưa xác định được số lượng. Ví dụ số khoản phí còn thiếu không suy được từ số cặp thiếu |
| `37.in_num/in_den`, `38.n` | Một member có thể đồng thời có mặt ở tử và mẫu. Nhiều lý do thiếu nằm ở các dòng 38, cùng một membership 37 |
| `41.state/question/owner` | Trạng thái công việc và câu hỏi của người rà, độc lập với outcome và reason code. FM-D-12 |

Các tham chiếu bổ sung của 43 gồm parser_a và contract_a tới artifact 01. 44.admission ghi quyết định nhận hoặc cách ly, check_proof trỏ artifact nếu có. 45.disposition theo §13. Không dùng 08.r độc lập thay cho 08.j. 34.input_attr và 34.target_attr là hai selector bắt buộc, xem §23.

<a id="s12"></a>

## 12. Data Types and Representation

R-A bảo toàn byte, M2 giữ số tiền VND chính xác và T1 giữ mốc UTC kèm thông tin cần thiết để diễn giải. Đây là ba lựa chọn PO đã duyệt cho S2.

### 12.1. Kiểu lưu và trạng thái

- `?` là nullable. Các cột còn lại yêu cầu `NOT NULL` tường minh, kể cả thành phần PK ghép. **Không có default nghiệp vụ**. Không có default 0, issuer, timezone, status hoặc identity.
- ID kỹ thuật và label nguồn dùng `TEXT` so sánh BINARY, giữ namespace. ID kỹ thuật do ứng dụng cấp. Các ordinal/count sau dùng `INTEGER` gồm `e`, `t`, `n`, `word_no`, `edge_no`, `ordinal`, `step`, `nbytes`, `byte_lo/hi`, `line_lo/hi`, `numerator`, `denominator`, `enough`, `missing`, `outside`. `bom`, `in_num`, `in_den` là `INTEGER` miền 0/1 khi hiện hữu. `issue`, `slot`, `part`, `measure`, `quantity`, `code` là token `TEXT`.
- `01.bytes` là `BLOB` theo R-A. `binding`, `presented_binding` là `BLOB` của biểu diễn payload đã chuẩn hóa để đối chiếu ý định, cùng các phần nguyên byte ở 06. `digest`, `identity_digest` là SHA-256 dạng hex `TEXT`. `declaration` ở 02/03/15/40 và `04.proof` là **ID artifact có FK**.

- Những cột còn lại dùng `TEXT`. `literal`, `verbatim`, `issuer`, các label/locator nguyên văn là raw/evidence. Cột state/result/basis/eligibility/publication là kết quả diễn giải của owner ở §11. ID, ordinal, digest, binding, byte range và lịch sử request/attempt là metadata kỹ thuật. Một `NULL` ở cột giá trị cần đọc cùng state, issue hoặc điều kiện applicability. Dữ liệu không giải mã được vẫn còn ở 01/08.

BLOB giữ nguyên byte theo R-A. TEXT dùng Unicode, so định danh bằng BINARY. Giữ cả literal có số 0 đầu, lỗi ký tự, dấu, khoảng trắng, cách viết offset và độ chính xác. State, kind và role có miền theo từng bảng. Không suy trạng thái từ NULL. Kiểu trên FK kế thừa khóa cha.

### 12.2. M2 · exact VND

| Vị trí | Field, grain và representation | Owner, điều kiện và lineage |
|---|---|---|
| 01.bytes / 08.literal | I/P-003 raw amount, I/P-004 currency, từng ô · byte và TEXT nguyên văn | C1 giữ `10O000`, khoảng trắng, dấu. C3 chỉ diễn giải khi miền và currency có căn cứ |
| `25.amount?` | B-001 mỗi record/phía/s · TEXT số nguyên chính tắc. B-002 giữ basis/direction/currency | C3 xác thực và so. `money_state` phân biệt hợp lệ, invalid, thiếu, ngoài · ngược về ô raw và M |
| `28.money?` | B-003 phí, B-004 J theo khoản/giao dịch/namespace/s | C3 xác nhận bằng F/J/M, giữ dấu J theo tác động net. Hai phiếu không nhân khoản. J0 có chứng cứ riêng |
| `27.money?` | B-005–011 mỗi `(s,u,quantity)` · Δ có dấu, độ lớn không âm, gross, actual net, expected net, residual và độ lớn | C3 tính exact qua member nguồn/khoản. B-012 là mức giải thích ở 26/27 |
| `37.money?` | E-003/KPI-08–11, một member của đúng measure | C5 gắn amount đã xác minh đúng phía/cơ sở/currency. Missing có cause · outside giữ riêng |
| `36.money?` | Tổng theo `(s,kpi,measure)` | C5 cộng số nguyên exact, ngược về từng 37. Không cộng chéo gross/net, currency hoặc chiều |

M2 dùng canonical integer TEXT, bind/đọc như chuỗi và tính/so/sắp thứ tự số bằng số nguyên exact. Không dùng REAL, SQL coercion, lexical money sort hay trần signed 64-bit làm trần nghiệp vụ. So trực tiếp dùng `Δ = I − P`, tolerance DEC-003 **0 VND**. Cầu nối dùng `expected net = gross − phí + J có dấu`, `residual = expected net − actual net`. Phí phải có chứng từ.

Đối chứng tĩnh gồm zero có chứng cứ, unknown, ngoài miền, `10O000`, J âm có căn cứ, hai khoản bằng tiền nhưng khác identity, một khoản có hai lời, residual có dấu và hai phiên bản tiền chưa có đại diện. Ví dụ về tổng lớn là `9223372036854775808 + 9223372036854775809 = 18446744073709551617`. Đây là hai toán hạng vượt signed 64-bit và tổng exact có biểu diễn M2, round-trip qua driver còn chờ. [DD tiền và cầu nối · dòng 120](phase_3_data_dictionary.md)

M2 giữ số nguyên chính tắc dưới dạng TEXT. Sau khi xác minh miền, ghi chữ số thập phân, dấu âm cho số âm và một dạng 0. Đối chiếu chuỗi ghi và đọc lại cùng trị số. Không biến token lỗi thành số hoặc bỏ literal. M1 phụ thuộc biên số nguyên có dấu 64 bit. M2 phân công cộng, so sánh và kiểm canonical sang Python.

### 12.3. T1 · mốc và khoảng thời gian

| Vai trò | Register hiện hành |
|---|---|
| Raw event time | I/P-006 ở 08.literal + byte/locator · `25.event,zone,offset_literal,precision_literal,time_state` bảo toàn cách hiểu |
| Business instant/date | `25.instant?` UTC chính tắc · `25.business_date?` theo phía, `02.period_c?` theo khai báo. Ngày địa phương và kỳ không thay cho elapsed |
| Evidence | `10.observed?/available?` · `12.effective_from?/effective_to?/observed?/available?`. APP1 kiểm cả hiệu lực và lúc evidence đã sẵn có |
| Intake/technical | `04.observed?`, `07.received`, `19.started/ended?`, `20.sealed?`, `34.verified_at?`, `39.seen` |
| Cutoff/version | `14.cutoff`, `18.version_label/previous_s`, 20.s, 17/42 ghim claim/change · predecessor là quan hệ version |
| Exact duration | `27/36/37.elapsed?`, giây thập phân chính tắc theo T1. Giữ dấu, tổng khoảng và H khi cần bình quân |

Đếm lại **15 cột instant và 3 cột elapsed**. C3 so `Δt=P−I` khi hai mốc cùng sự kiện thanh toán, semantics, timezone/offset và precision đủ căn cứ. `abs(Δt) ≤ 172800` giây là trong ngưỡng. `−172800`, `+172800`, `±172799.999` trong, `±172800.001` và `±172801` ngoài. `09:00+07:00` và `02:00Z` cùng ngày là cùng instant khi semantics phù hợp. Thiếu offset, zone xung đột, chỉ có ngày, event chưa biết hoặc precision không đủ giữ raw và trạng thái chưa so được. Evidence đến sau T không dùng ngược. Comparator exact so trước làm tròn, không dùng sort chữ tổng quát cho phần lẻ khác độ dài. [DEC-005](../project-management/decision_log.md) · [DQ-08.1 · dòng 204](phase_3_data_quality_and_lineage.md)

DEC-005 dùng cửa sổ liên tục 48 giờ, kể cả hai biên. C1 bảo toàn literal, C3 xác định cặp và điều kiện so. C4 lưu trạng thái và căn cứ. C5 tách coverage chưa so được. T1 tránh giả định precision cố định của epoch ticks. Cần kiểm việc chuyển UTC khứ hồi, phần lẻ, offset và biểu diễn elapsed có dấu trong phần mềm.

<a id="s13"></a>

## 13. Raw Data and Source Storage

Câu hỏi cần trả lời cho mỗi vị trí là bản xuất nào đã đến, qua lần giao nào và dưới phiên bản parser nào. Gốc đối chiếu cuối cùng là khoảng byte thuộc artifact của lần nhận.

### 13.1. R-A và AP01

Giữ byte luồng gốc bất biến trong 01.bytes cùng length và digest. 03 là bản xuất, 04 là lần giao có proof, 07 xác nhận đã nhận. Hai lần giao đã phân biệt có thể dùng chung 01. C4 phải giữ cả hai receipt. R-A tập trung custody và phục hồi trong SQLite. Chi phí dung lượng, thời gian backup và phục hồi khi có writer cần đo. Phương án tham chiếu kho byte ngoài chưa được chọn.

Chọn snapshot theo 20 → 19 → 18 → 14 → 44(m,r,j). Từ receipt đọc 07 → 43(r,j) → 08(j,locator) bằng U08(j,locator). Kiểm 08.v với 45 theo s cho vị trí bắt buộc. Đường ngược 08 → 43 → 07 → 01 trả byte gốc. Khi hai parser cùng đọc r, locator chỉ có nghĩa sau khi chọn j.

### 13.2. Tập cần kiểm và phân hoạch

Với `s`, đi qua 20→19→18→14 lấy `m`. C1 lập danh sách các lần giao trong phạm vi kiểm kê tại T từ intake và khai báo, **độc lập với 16/44**. C4 đối danh sách này với các expected slot, các receipt đã ghim và phần bị loại/cách ly có lý do. Với từng `(m,r,j)` ở 44, universe cần entry 45 gồm:

1. Mọi vị trí gốc của projection `j` gồm header nếu có, từng record biết ranh giới, từng khoảng byte chưa tách hoặc phần kỹ thuật còn lại cần giải trình.
2. Mọi sub-position phải xử lý riêng theo contract/DQ đã ghim gồm ô sai, tranh chấp, bị giữ, hoặc vị trí có quyết định/ảnh hưởng độc lập. Các ô bình thường đọc được disposition qua parent. Danh sách ô phải rà suy từ 08, contract, lỗi và quyết định nguồn, rồi mới đối với 45.
3. Tại chốt, so **hai chiều** tập và multiplicity, theo `(r,j,v)` và biên byte. Các khoảng gốc phủ `[0,nbytes)` đúng một lần, contract quy định BOM, dấu phân cách và ký tự xuống dòng thuộc khoảng nào. Sub-position nằm trong parent và không cộng lại byte. File 0 byte giữ length 0 và trạng thái contract riêng. Header-only giữ header thật. Cả hai có thể có 0 record.
4. Tập record biết biên `R` phân hoạch thành `G` đã gán và `U` chưa gán, `G∩U=∅`, `G∪U=R`. `25.k` hiện hữu đúng ở nhánh đã gán. Từng record có đúng một 25 tại chốt. Header/vùng mờ không có 25. Nếu còn vùng chưa tách, chỉ số **record biết biên** có thể báo riêng, số occurrence của toàn file còn chưa xác định.

Trong bảng dưới, mọi vị trí có `08.v → (r,j) → 07/04/03/01`, byte `[lo,hi)`, slot qua 44/16 khi có, ledger `(s,v)`. `why/owner/impact` trên 45, claim/site/DQ qua 31/34/35. Nếu còn thiếu căn cứ, phải ghi GAP, chủ thể cần xử lý và đầu ra bị hạn chế.

| Loại | Grain, parent và disposition | Count, Original/Candidate, DQ và output |
|---|---|---|
| Header | Một vị trí cấu trúc gốc của `j` · `STRUCTURE`. Header lỗi giữ byte, lỗi tên/ordinal và owner C1/chủ nguồn | 0 occurrence · chưa cấp Original/Candidate. Giới hạn diễn giải cột, đưa vào Trace/DQ |
| Record đã định vị | Một record gốc, con là các ô. 45 + một 25 · C2 ghi trạng thái identity và assignment | 1 occurrence biết biên. Original cần chứng cứ. Candidate theo rule và quyết định gán |
| Field/sub-position | Con `(j,parent_v)`, locator dùng ordinal/byte, có thể cùng tên cột. Kế thừa parent hoặc có 45 riêng nếu phải rà độc lập | 0 occurrence bổ sung. Lỗi ở ô chỉ tác động phép dùng ô đó và downstream có phụ thuộc |
| Record có literal invalid | Record giữ một 25. Ô cụ thể giữ literal, site và DQ · giá trị validated có state invalid | 1 nếu biên rõ. Gốc/gán xét theo chứng cứ độc lập · giữ raw, không mặc định số tiền |
| Khoảng byte chưa tách | Root `OPAQUE`, interval xác định, `parse_error`, 45 giữ `UNRESOLVED_REGION`, chủ nguồn/C1 | Số bên trong chưa biết. Không có 25, Original hay Candidate. Trace/DQ và giới hạn coverage |
| Record chưa gán | 45 `HELD` hoặc `OUTSIDE`, 25.k rỗng, lý do/owner/phiếu và điều kiện rà lại | 1 record nhận · 0 assignment. Có thể biết Original. Unit riêng đòi căn cứ định danh độc lập |
| Record đã gán | 45 `ASSIGNED`, 25.k trỏ đúng một 24 cùng `s` và phía | 1 record, 1 assignment. Nhiều record nguyên vẹn có thể về một Candidate theo DEC-006 |
| Raw ngoài tập/cách ly | 44 ghi admission · 45 ghi phần nào ngoài/giữ và ảnh hưởng. C4 giữ cả receipt và projection | Count intake theo grain thật, chỉ ghi coverage/assignment nghiệp vụ trong miền được chứng minh. C5 trình phần bị giữ |

**Inventory hai chiều.** `02.p → 40.expectation → 15(m,slot) ↔ 16(m,slot,r) → 44(m,r,j) → 07.r → 04.d → 03.x`, từ 07 mở `01.a`, từ 44 mở `43.j → 08.v ↔ 45(s,v) → 20.s`. Chiều ngược dùng chính các tuple này. Chốt phải đối `20→19→18.m = 44.m`, vị trí phải thuộc đồng thời `08.r=44.r` và `08.j=44.j`.

| Kiểm liên bảng | Chủ trách nhiệm và hệ quả |
|---|---|
| Đúng phía/scope/view | C1 ghi khai báo của 03/04, `04.p`, `04.view_key`, `15.declaration/view_key`, source version của 03, phiếu và kỳ. C2 đối sự tương ứng đã được xác nhận, hiệu lực tại T và view cụ thể. C4 kiểm lại `40.p=14.p`, phía, khai báo actual/expected và evidence trước khi công nhận slot fulfilled. Chưa xác minh được thì giữ pending/quarantine |
| Nguồn dự kiến vắng hoặc nguồn ngoài inventory | Mỗi 40 của `p` xuất hiện một lần ở 15 trong `m`, kể cả khi không có 16. Receipt bất ngờ có 44 và slot observed-only hoặc disposition cách ly, kèm lý do. Không dùng receipt đó để lấp nguồn dự kiến khác |
| Giao trùng và coverage | Một `(m,r)` chỉ ghim một `j`. 16 ghi vai trò slot. Cùng receipt mang nhiều vai trò cần căn cứ riêng · không tự tạo thêm lượt giao, occurrence hay hai nguồn độc lập. File coverage đếm **expected slot được đáp ứng**. Assignment coverage đếm **record đã gán / record thuộc miền đã định vị** · vùng chưa biết và ảnh hưởng phải trình riêng |
| Lịch sử parser | 43 ghim receipt, parser revision + artifact cấu hình chính xác, contract revision + artifact, locator revision và state. 08 dùng `U(j,locator)`. Thay parser, contract hoặc quy ước locator thì tạo `j` khác. Cấu hình xác định cả cách phân biên và xử lý syntax. 43/08 đã ghim bất biến. `08.source_v` chỉ là liên hệ provenance có chứng cứ của view/nguồn |
| Tín hiệu chốt | C1 cung cấp byte và inventory · C2 cấp disposition và căn cứ gán · C4 kiểm tập, biên, membership và đóng băng · C5 ghi hạn chế trên 36/38. Gặp vùng không đọc được có thể ghim projection một vùng mờ với GAP. Mất byte, mất entry bắt buộc hoặc sai membership thì giữ draft/lỗi |

### 13.3. Bảy đối chứng về nguồn và vị trí

Chữ cái ở đầu từng dòng dưới đây là thứ tự ví dụ. Mức bằng chứng xác định theo chữ frozen hoặc Class C.

| Ca và lớp | Minh họa, đường truy, disposition và điều kiện đủ | Bằng chứng runtime còn cần |
|---|---|---|
| A · frozen SC-19c, đối chiếu SC-18e | P/2 và P/3 biết biên, sau đó vùng dòng 4 `[172,175)` tới EOF. 44→43→08→45 giữ hai record và một vùng · 25 chỉ giữ record. So cả tập, multiplicity và khoảng. Bắt được P/2 vừa gán vừa chưa gán và vùng bị bỏ. SC-18e từ dòng 2 tới EOF cũng giữ vùng chưa biết số record | Đối byte, interval và phản hồi khi sổ thiếu/đúp |
| B · frozen SC-15b/v1 | Có expected I/P, chỉ receipt I. P còn ở 40→15, không có 16. Nguồn 1/2 · thiếu xác nhận kỳ rỗng · 35/38→36 hoãn B toàn kỳ | Tái lập inventory và quyết định công bố |
| C · Class C, bám SS/DQ-01 | Một receipt đúng byte chỉ có header. 07→43→08(header)→45 · record count 0 trong file. Muốn xác nhận **kỳ trống** cần chứng cứ riêng về phạm vi và đầy đủ | Receipt/proof độc lập và kiểm nhánh header-only |
| D · frozen SC-01a/v1 | View có **một** occurrence thực I/2 và P đã giao header-only. Đối 04/15.view_key, `r,j`, 08/45 với view này. I đơn phía, DT-D-04/U, `M_NO_P` trong tập đã rà. Con số 9 của view cơ sở không dùng cho receipt của ca | Kiểm receipt lịch sử theo đúng view · REV-003E-09 còn mở |
| E · frozen SC-19a/v1 | Hai header · `R={I/2,P/2}`, `G={P/2}`, `U={I/2}`. I/2 có G-I-0417 và phiếu hold, chủ I rà phân bổ. Chỉ P/2→CP2→UP, `M_NO_I` áp vào UP trong tập đã ký. File 2/2, gán 1/2 · I/2 chưa có Unit/contribution theo Unit | Đối phiếu, hai sổ và hạn chế Summary |
| F · Class C, cùng nguyên tắc SC-05 | `d1/r1/j1/v1` và `d2/r2/j2/v2` cùng `01.a`. Cả hai lần giao có 44/45 và locator của chính nó. Hai raw occurrence có thể về một Candidate chỉ khi đủ DEC-006 | Xác nhận danh tính giao, retry và hai locator sau restore |
| G · Class C | Cùng `r,a`, contract/parser cũ cho một vùng mờ `j0`, bản mới cho hai record `j1`. `m0` ghim `j0`, `m1` ghim `j1` · đọc lại `s0` vẫn thấy vùng mờ, không cộng hai projection vào cùng receipt của một manifest | Chứng minh parser/config tái lập và sử dụng đúng projection đã ghim |

SC-18a/b giữ header thiếu/lặp và ngừng diễn giải phần bị ảnh hưởng. SC-18c/d giữ record 5/7 ô tại I/2 nếu biết biên. SC-19b chứng minh đếm số dòng bằng nhau vẫn bỏ sót `P/2 ×2, P/3 ×0`. [Frozen Pack, cấu trúc và ledger · dòng 381](phase_3_synthetic_verification_pack.md) · [A.3, SC-19a · dòng 645](phase_4_solution_architecture.md)

<a id="s14"></a>

## 14. Evidence and Claim Model

Minh họa định danh dưới đây là record trên giấy. Hai dòng cùng dùng bản phiếu EV-013 và cùng dẫn I/2 của view cơ sở.

| Document/version | Item | Claim và mục đích | Đích dùng |
|---|---|---|---|
| 09 EV-013 → 10 bản tại T0 | 11 `g.2` | 12 `c-g` — chủ nguồn tra sổ xác nhận danh tính gốc theo transaction ID nguyên văn | 34 nối tới đánh giá original identity |
| Cùng document và version | 11 `l.2` | 12 `c-l` — đối chiếu riêng sáu literal và thứ tự ô với bản gốc đã dẫn | 34 nối tới đánh giá content integrity |

`(ev,item_locator)` khác nhau, mỗi item còn có thể có nhiều lời/phần. `12.issuer` có thể thiếu. Authority và availability được xét cho lần sử dụng cụ thể ở 17/34 tại K. `target_literal`, `purpose`, `side`, raw phiếu và các liên kết tới business object/assessment giữ được cả mục tiêu được khai lẫn đối tượng đã xác minh.

`13` ghi ADD/KEEP/REMOVE/REPLACE/CONFLICT, phần bị tác động, claim trước nếu có và `effect_ev`. `42` ghim **đúng tập thao tác** trong manifest. Vì thế thêm một withdrawal ở T1 không làm cách đọc v1 tự áp withdrawal đó. Khi thay một phần, liên kết tới phần cũ vẫn còn, phần không bị tác động giữ hiệu lực theo nguồn. Với CONFLICT, có thể giữ hai lời và hai usage ở trạng thái tranh chấp. Không tự chọn lời mới nhất.

REV-003E-07/08 vẫn OPEN. Thiết kế này cung cấp chỗ lưu và điều kiện rà, chưa kiểm lại 171 hoặc 88 record lịch sử.

**Đường kiểm AP08.** Tra item 11 theo (ev,item_locator), lấy từng 12 theo ei, đối với tập 17/42 tại m, xác định endpoint CLAIM ở 33. Dùng I06 34(s,input,input_attr,target,target_attr) để biết thuộc tính nào đã được dùng. Từ kết quả dùng I13 34(s,target,target_attr,edge_no) rồi lấy input và từng lời. Cùng EV ID không cấp quyền dùng chung issuer hoặc thay thế mục. Sai locator giữ artifact, issue và nhánh chưa xác minh. Kiểm chứng selector tại §23.

Authority gắn với chủ thể, mục đích, sự kiện, thời gian hiệu lực và thời điểm claim có sẵn. Nếu thiếu hoặc xung đột, giữ từng phiên bản và chỉ hoãn phần kết luận phụ thuộc. Đối với khoản, tách identity của giao dịch, namespace, item_ref và nội dung claim theo §9.

<a id="s15"></a>

## 15. Reconciliation Model

Mô hình tách việc tạo ứng viên khỏi việc đánh giá Unit. Đối với từng kết luận, cần đọc được cả dữ kiện đã dùng lẫn phần thiếu hoặc tranh chấp.

### 15.1. Từ record đến Unit

C2 xác minh H (hệ tham chiếu), reference nguyên văn, gốc và nguyên vẹn qua G/L, sự kiện qua X cùng phạm vi được rà. Chỉ ghép cặp đủ căn cứ và hết cạnh tranh. Một ID trùng không chứng minh cùng gốc. Mỗi phiên bản ghi membership riêng. Các ví dụ sau mô tả tập khi kiểm TX3.

| Đối chứng | Minh họa quan hệ tại cùng `s` | Điều chặn |
|---|---|---|
| HU-01/S1 | I/2 và P/5, raw reference `0012`. 25 → CI2/CP5 → S1 qua 24.u | C2 kiểm H, gốc/nguyên vẹn, sự kiện và cạnh tranh trước khi xác nhận cặp |
| SC-03a/v1 | Hai `25(s,vI)` khác nhau cùng trỏ một Candidate I | Cả hai raw locator tồn tại. Chốt chỉ khi đủ chứng cứ nguyên vẹn |
| SC-03b/v1 | Hai `25(s,vP)` có amount khác, hai Candidate P, cùng nhóm với một Candidate I | Không ép unique theo original hoặc reference trong 25 |
| Q1 | I/10 có 25.k trống. 22 xác định đối tượng trên EV-070/tiếp, 23.z trỏ đối tượng, scope Q | 34 giữ cả chứng từ và raw locator. Outcome/reason không phụ thuộc việc tạo Candidate giả |
| O1 | P/10 có 25.k trống. EV-071/kê xác nhận scope object tổng lô, scope O | Số 300000 VND quan sát trình riêng. Không sinh reason phía thiếu |
| SC-19a/v1 | I/2 hold, không có chứng từ tạo 22 scope object. Riêng P/2 → CP2 → UP | Một Unit UP ở scope I. `M_NO_I` chỉ áp trong tập được ký phân bổ. File 2/2, gán 1/2 |

PK 25(s,v) và FK `F25.4(s,k)` ngăn một occurrence thuộc hai Candidate trong cùng s. PK 24(s,k) và FK `F24.2(s,u)` ngăn một Candidate thuộc hai Unit. C2 và C4 kiểm **cùng phía**, tập member không rỗng của Candidate, đúng loại Unit, quyền dùng claim và bao phủ ledger ở điểm chốt. Dữ kiện gốc nghi vấn lưu qua các claim/usage riêng, `25.o` chỉ dành cho gốc đã chứng minh.

### 15.2. Sáu chiều, kết luận và vị trí

| Chiều ở 26 | Đường về input/claim và kết quả |
|---|---|
| Matching | 23←24←25→08, H và giới hạn tập đã rà qua 34. Giữ cặp/nhóm/đơn lẻ và cạnh tranh |
| Duplicate | 25.o, trạng thái gốc/nguyên vẹn, L/G/X và mọi occurrence. Giữ giả thuyết cạnh tranh |
| Source Status | Raw từng phía→25.status_map/status_norm, S-I/S-P/B và hiệu lực tại T |
| Amount | 25.amount/basis/currency/direction, M và 27. Giữ lỗi raw độc lập với miền phép so cấp cặp |
| Fee/Adjustment | 28, M/F/J, claim xung đột, zero xác nhận, 27 và mức giải thích |
| Timing | 25.event/instant/zone/offset/precision, hai raw locator, M và 27.elapsed |

Ở bản chốt 26 giữ đủ sáu chiều, kể cả không áp dụng hoặc thiếu căn cứ. 29 giữ một outcome và một basis. 30 giữ toàn bộ reason và vai trò. 32 giữ từng cặp reason và site đã phân biệt. Tối đa một primary theo U30, C3 đối thứ tự đã duyệt. Ghi nhận thiếu primary nếu có. Bậc hiển thị không phải SLA.

MAP-D gồm 16 dòng có phía, raw và nghĩa đã ghim. Năm nghĩa là `SUCCESS, FAILED, PENDING, CANCELLED, UNKNOWN`. Với cùng `done`, phía I có thể `SUCCESS`, phía P ở bước tiếp nhận là `PENDING` khi có chứng cứ tương ứng. Năm outcome là `RECONCILED, EXPLAINED, EXCEPTION, INCONCLUSIVE, OUT_OF_SCOPE`.

21 reason là `M_REF, M_NO_P, M_NO_I, M_KEY, M_MULTI, DUP_TRUE, DUP_SUSPECT, DUP_CHANGED, A_DIFF, A_BASIS, A_VALUE, F_PART, F_UNEXP, F_MISSING, E_CONFLICT, T_OUT, T_DATA, S_DIFF, S_NONFINAL, S_UNKNOWN, MODEL_GAP`. Sáu chiều là Matching, Duplicate, Source Status, Amount, Fee/Adjustment, Timing. Tám bậc hiển thị theo nguồn, từ Matching tới MODEL_GAP, trong bậc dùng thứ tự ASCII. Bảy bước DT theo thứ tự **02, 01/phạm vi, 03, 01/fallback, 04, 05, 06**, `29.dt` và `29.step` giữ được cả sáu ID và bảy bước. [Decision Table · dòng 76](phase_2_decision_table.md) · [DQ subchecks · dòng 45](phase_3_data_quality_and_lineage.md)

### 15.3. Khoản và số tiền cấp cặp

**SC-08a/v1, minh họa quan hệ trong tài liệu**

| Thành phần | Giá trị/quan hệ |
|---|---|
| 22 · business object | Giao dịch của khoản và mô hình gross→net được M xác nhận |
| 28 · economic item | Một dòng `(s,f027)`, `item_ref=IT-027`, fee 5000 VND, thuộc đúng giao dịch/mô hình/Unit |
| 12 · claim | Hai dòng khác nhau cho `f.a`, `f.b` · J0 có chứng từ riêng |
| 33/34 · usage | Hai cạnh từ endpoint của `f027` tới hai claim. Căn cứ J0 nối vào chiều Fee/J và đại lượng tương ứng |
| 27 · cặp | Gross 500000, Actual Net 495000. `Expected Net=500000−5000+0=495000`. `r=0`, `FULLY_EXPLAINED` |
| 37 · contribution | Đại lượng fee có một member khoản `f027`. Độ phủ theo cặp dùng member cặp riêng |

`Δ=I−P` chỉ dùng ở phép so trực tiếp đúng cơ sở. `Expected Net=Gross−Fee+Signed Adjustment`, `r=Expected Net−Actual Net`. Không suy phí từ hiệu hai số. J0 được chứng minh có thể biểu diễn bằng kết quả chiều/cặp và claim zero **mà không tạo một khoản J phát sinh giả**. Nếu chưa biết có bao nhiêu khoản thiếu, giữ thiếu ở cặp và lý do, số khoản thiếu vẫn chưa xác định. Hai khoản riêng có thể cùng 1000 VND, nên khử trùng theo **giá trị tiền** sẽ cho sai tổng.

<a id="s16"></a>

## 16. Snapshot, Manifest and Run Model

Một lần nhận có thể phục vụ nhiều lần đánh giá. Một ý định đánh giá có thể trải qua nhiều attempt, với tối đa một generation đã chốt cho run đó.

### 16.1. Định danh và lịch sử

| Identity | Khóa hoặc ràng buộc | Ý nghĩa |
|---|---|---|
| Artifact `a` | PK01(a) | Nội dung byte bất biến |
| Delivery `d` | PK04(d), U04(identity_ns,identity_token) | Một lần giao thực được xác nhận |
| Receipt `r` | PK07(r), U07(d) | Biên nhận của lần giao |
| Request `q` | PK05(q), binding | Một ý định ghi đã xác nhận |
| Request event `e` | PK39(q,e) | Một lần trình request |
| Request part | PK06(q,e,part) | Thành phần payload của event |
| Manifest `m` | PK14(m) | Bộ input đã ghim |
| Run `g` | PK18(g), U18(q) | Một yêu cầu đánh giá có chủ đích |
| Attempt `t` | PK19(g,t) | Một lần thực hiện run |
| Snapshot `s` | PK20(s), U20(g,t) | Generation của attempt |
| Committed snapshot | Partial U20(g) | Tối đa một generation chốt/run |
| Contribution | PK37(s,kpi,measure,h) | Một member của một đại lượng tại snapshot |

Một request intake và một request assessment có thể là hai ý định độc lập. Cùng một receipt có thể phục vụ nhiều assessment.

Trước khi run dùng manifest, C4 cố định 14 và các member 15–17/42/44. Manifest ghim `p`, C qua scope-version, cutoff T, nguồn dự kiến/đã nhận/vắng, receipt→export/digest, claim/item/version, disposition có hiệu lực, byte và version của rule/mapping/config. `18.previous_s` dẫn tới bản chốt trước khi có tiền nhiệm. C4 kiểm predecessor hợp lệ, không tự tham chiếu/vòng và kiểm duy nhất của **scope/C/T/version nghiệp vụ** dưới một writer. U theo `g` ở 20 chỉ giải quyết tính duy nhất của kết quả chốt cho run, không thay phép kiểm K.

**SC-05** dùng hai bộ kết luận. Tại v1, ba Candidate, nhóm U, B=0/1. Tại v2, P/2 và P/3 cùng một Candidate P sau khi L/X đủ căn cứ, một Candidate I, cặp S và B=1/1. Hai tập 25/24/23/37 mang `s` riêng. Khi mở v1, đường `20→19→18→14→17/42` chỉ lấy input đã ghim ở T0. Không đọc “phiếu mới nhất” của document để tái tạo một bản cũ.

### 16.2. Vòng đời và quyền đọc

| Trạng thái | Required và allowed missing | Invariant/chuyển trạng thái | Lỗi, visibility, owner |
|---|---|---|---|
| Intake chờ xác minh | 05 + 39, binding và phần đã nhận ở 06/01. Có thể thiếu side, version, delivery proof, issuer | C1 giữ byte trước. Chỉ ghi receipt khi xác định được lần giao và bộ tiếp nhận nhất quán | Hiện trạng thái request, chưa báo nhận hoàn tất. C1/C4 |
| Đã nhận, contract có thể lỗi | 04/07/01 và inventory tương ứng. Cho phép raw hỏng, header-only và vùng chưa parse | Receipt chứng minh đã nhận byte. 08 ghi phần định vị được và lỗi. Nguồn vắng chỉ xuất hiện trong inventory | UI có thể trả “đã nhận, có lỗi cấu trúc”. C1/C4 |
| Run/attempt draft | 18/19 có manifest. Có thể chưa có 20, membership hoặc outcome | Bắt đầu generation có `s` riêng. PK/FK/shape đúng cho các row hiện có · chưa áp invariant hoàn tất | Ghi lỗi, điểm dừng, byte và attempt. Chỉ xem trạng thái kỹ thuật. C4 |
| Attempt lỗi | 19.state/error/điểm dừng. Snapshot draft nếu đã bắt đầu vẫn gắn đúng attempt | Retry khi writer trước đã dừng an toàn. Mỗi attempt mới có `t` mới | Không đưa row draft vào view chốt. Giữ bản chốt trước. C4 |
| Generation đủ điều kiện chốt | Đủ manifest, sổ raw, phân hoạch, sáu chiều theo miền, outcome/basis, metric/contribution/publication | Đối mỗi raw · mỗi Candidate nonempty cùng phía, thuộc một Unit · mỗi Unit một outcome/basis · đủ trace và các hạn chế được ghi. Đối 36 với 37/38 | Một writer kiểm và chốt trọn bộ. Sai thì còn draft/lỗi. C2/C3/C5 cấp dữ kiện, C4 chốt |
| Committed, công bố một phần/hoãn | 20 đã chốt. 36 có publication và lý do cho phần bị chặn | Kỹ thuật có thể hoàn tất với nguồn thiếu hoặc dữ kiện chưa phân bổ | C6 chỉ xuất phần được phép cùng nhãn. C5 quyết nghiệp vụ |
| Committed, công bố theo chỉ tiêu | K, quần thể và điều kiện chỉ tiêu đủ | Đọc cùng một `s`. Khi có căn cứ mới tạo run/version mới, giữ predecessor | Truy rõ version đã xuất. C4/C5/C6 |

Mỗi generation thuộc đúng attempt. Khi draft, cho phép Candidate có 0..n occurrence và 0..1 Unit. Khi committed, TX3 đòi 1..n occurrence cùng phía và đúng 1 Unit. Một occurrence vẫn có 0..1 Candidate. Căn cứ riêng cho Scope Unit rỗng phải nằm trong cùng manifest. Áp dụng mọi constraint của row đã có. TX4 kiểm đầy đủ kết luận và contribution do C3 và C5 cung cấp. Xem §21 và W9.

<a id="s17"></a>

## 17. KPI and Reporting Model

Mở đúng generation đã chốt, chọn quần thể và đại lượng trước khi xem giá trị. Mọi số tổng hợp phải lần được về thành viên đủ điều kiện và phần bị giữ lại.

### 17.1. Hợp đồng bốn đầu ra

| Đầu ra · người sử dụng | Field ID dùng trực tiếp | Cách đọc |
|---|---|---|
| Reconciliation Results · Nhân viên đối soát | FLD-A-009, FLD-A-010, FLD-A-011, FLD-A-002, FLD-D-002, FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-001, FLD-D-003, FLD-D-004, FLD-D-005 | Một dòng nghiệp vụ theo unit trong snapshot. Từng chiều dẫn về vị trí · trường cấp cặp chỉ có giá trị khi lập được cặp. |
| Exception List · Chuyên viên rà | FLD-E-002, FLD-A-009, FLD-A-002, FLD-D-008, FLD-D-009, FLD-D-006, FLD-D-007, FLD-D-005, FLD-EV-001, FLD-A-011, FLD-D-010, FLD-A-012 | Đơn vị cần rà, các mã và vị trí là tập con có grain riêng. Mục raw chưa gán có phiếu rà nguồn riêng, chưa có outcome cấp unit. |
| Source Traceability · Cả hai vai trò | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012, FLD-A-009, FLD-A-002, FLD-D-002, FLD-D-003, FLD-D-005, FLD-EV-001 | Từ kết luận về tất cả vị trí, bản, phiếu hoặc phía thiếu. Truy cả đường không được gán candidate. |
| Business Summary · Nhân viên tổng hợp, BA/PO | FLD-EV-013, FLD-A-001, FLD-EV-014, FLD-EV-015, FLD-E-005, FLD-E-001, FLD-E-003, FLD-E-004, FLD-E-002, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 | Mỗi chỉ tiêu của một bản giữ danh sách thành viên đủ/thiếu/ngoài, điều kiện công bố và giới hạn. |

R/E/T/B có 18/12/26/22 quan hệ trực tiếp. Một field xuất hiện trong nhiều output vẫn giữ từng đường truy. Các field trung gian ở §22 vẫn có phép sinh. Bốn projection theo s đã chốt, drill-down luôn giữ K. Một số chỉ tiêu có thể bị hoãn dù bản chốt đã tồn tại.

### 17.2. KPI và membership

Ω là quần thể được rà. I, Q và O là các tập trong phạm vi KPI chính, chưa rõ phạm vi và ngoài phạm vi. I/P trong raw vẫn là ký hiệu hai nguồn. S, F, X và Uᵢ tương ứng các Unit trực tiếp, đã giải thích, ngoại lệ và chưa kết luận trong I. Uq theo dõi riêng nhóm Q.

Điều kiện chung cho 13 dòng là cùng `p,C,T,s`, đúng nguồn, population và rule version. `36→37→33` dẫn tới member thật, 34/38 dẫn đến căn cứ hoặc GAP, I06/I10 cho chiều ngược. C5 đối tập member trước tổng, C4 ghim, C6 hiển thị quyền publication. Mẫu 0 là chưa tính, tử 0 trên mẫu dương có thể hiển thị 0%. Số tiền 0 cần căn cứ riêng.

| KPI | Population, member và phép tính | Điều kiện chống nhân hoặc hạn chế |
|---|---|---|
| 01 | Distinct Unit theo Ω, I/Q/O, loại và outcome | PK23 · các số occurrence/Candidate chỉ trình ở đúng grain |
| 02 | Direct A = S/Nᵢ · Unit I ở mẫu, S ở tử | Một Unit nhiều reason vẫn một member |
| 03 | **Option B** = (S+F)/Nᵢ · Nᵢ=S+F+X+Uᵢ | Thiếu nguồn có thể hoãn B toàn kỳ · Q/O tách riêng |
| 04 | Resolved C = (S+F)/(S+F+X), chỉ so trên tập xác định | Giữ phần loại Uᵢ/Q/O |
| 05 | Exception = X/Nᵢ | Distinct Unit X, không đếm từng reason |
| 06 | Uᵢ/Nᵢ và (Uᵢ+Uq)/NΩ ở hai measure | Mẫu riêng cho từng population |
| 07 | P(c) theo Unit primary, A(c) theo Unit có mã, V(c) theo vị trí `(s,u,code,l)` phân biệt | Confirmed X và Review X∪Uᵢ∪Uq tách riêng. Citation lặp không tăng V |
| 08 | Tổng observed theo ghi nhận nguồn phân biệt đủ căn cứ · verified theo member có tư cách. Tách phía, chiều, currency, gross/actual net | Cùng gốc nguyên vẹn đủ chứng cứ tính một lần. Cùng gốc 100000/120000 chưa phân xử giữ hai quan sát · verified đại diện NULL, không cộng 220000, không mặc định zero. Có thể trình phần đã xác minh riêng |
| 09 | Theo cặp trong I so trực tiếp được · ΣΔ và Σabs(Δ) | Member cặp/quantity, thiếu tiền khác ngoài miền khác cơ sở |
| 10 | ΣFee và ΣJ có dấu theo từng khoản · coverage theo cặp | Hai claim cùng khoản đếm một · hai khoản cùng tiền giữ hai. J0 và chưa biết số khoản khác nhau |
| 11 | Cặp cần cầu nối · Σr, Σabs(r), số đủ/thiếu và mức giải thích | Chỉ cộng residual có căn cứ · thiếu fee không suy từ chênh nguồn |
| 12 | Cặp Timing, số trong/ngoài/thiếu · trên H cặp so được có mean signed, mean absolute và max theo nguồn | H=0 giữ count, thống kê trên H chưa xác định · elapsed exact |
| 13 | Mỗi đại lượng có `n_đủ/(n_đủ+n_thiếu)` ở đúng grain · outside riêng | Một member nhiều cause vẫn thiếu một lần. File coverage, assignment coverage và coverage đại lượng có mẫu khác nhau |

Mô hình giữ tử/mẫu trước làm tròn, khi Nᵢ>0, ba tỷ lệ chính dùng cùng tập để đối tổng trước làm tròn. [KPI Dictionary · dòng 7](phase_2_kpi_dictionary.md) · [KPI-08 · dòng 235](phase_2_kpi_dictionary.md)

### 17.3. KPI-08 · tư cách và tiền đại diện

KPI-08 đo tổng tiền nguồn và cơ sở thu, có danh sách **quan sát** và **nghiệp vụ đã xác minh** riêng. Từng đại lượng ghim `s,p,C,T`, phía I/P, chiều, tiền tệ, đơn vị, gross/actual net hoặc cơ sở được phép, population/role. Chỉ cộng trong cùng miền có căn cứ. Tổng tiền không có tử/mẫu, coverage của đại lượng theo KPI-13 có member và mẫu riêng. [KPI-08, các hàng 7–19 · dòng 235](phase_2_kpi_dictionary.md) · [FLD-KPI-008 · dòng 226](phase_3_data_dictionary.md) · [FM-E-12 · dòng 221](phase_3_field_mapping.md)

Quy ước dưới đây áp dụng cho **hai danh sách đang có của KPI-08**. 36 xác lập measure, 37 giữ `(s,kpi,measure,h)` duy nhất, 38 giữ nhiều nguyên nhân, 34 giữ giá trị, proof và trạng thái theo đúng member. Thành viên nguồn được định danh bằng ORIGINAL khi đã phân biệt gốc, hoặc RAW record khi chính record là ghi nhận nguồn phân biệt được theo chứng cứ. C5 kiểm hai cách biểu diễn không cùng đại diện cho một member của một measure. Khi nguồn quy định population cặp hợp lệ theo nhãn, dùng UNIT đã xác minh là cặp và quantity đúng phía/cơ sở. Không lấy cặp thay cho ghi nhận nguồn trong tổng mang nhãn nguồn.

| Dữ kiện hoặc tư cách | Grain, eligibility và amount | Membership, lineage và quyền công bố |
|---|---|---|
| Raw đã thấy | Từng `(r,j,v.field)` có literal, kể cả sai hoặc trùng. 08→43→07→01 | Drill-down đầy đủ. Riêng sự hiện diện của literal chưa cấp một 37 có số tiền |
| Quan sát nhận diện được | Một ghi nhận nguồn phân biệt được trong miền · `25.amount/money_state`, currency/direction/basis đủ căn cứ cho nhãn đang xét | Danh sách observed ở 37, mỗi member đủ điều kiện một lần · 34→25/raw/claim. Có thể gồm ghi nhận thừa đã nhận diện, trình nhãn và giới hạn |
| Cùng gốc nguyên vẹn | Nhiều occurrence, cùng Original, đủ L/G/X, nguyên vẹn và không còn mâu thuẫn theo DEC-006 | Một giá trị nguồn gốc sau xác minh · nhiều đường về raw. Tư cách nghiệp vụ kiểm riêng theo DEC-007 |
| Cùng gốc, nội dung hoặc version khác | Một gốc · nhiều giá trị thấy được qua từng occurrence và claim | Các bản quan sát trình riêng. Khi chưa đủ hiệu lực để chọn, member đại diện ở trạng thái tranh chấp, số đại diện NULL |
| Trùng thật còn tranh chấp | Giữ tất cả member có thể phân biệt và phiếu X · chỉ phân loại trùng chưa cho phép chọn/xóa bản | Có thể đưa vào observed **chỉ** trong phần thực sự đủ căn cứ. Phần tranh chấp ngoài tổng nghiệp vụ, ghi ở 38 và publication |
| Có căn cứ đại diện | Một gốc và một giá trị có hiệu lực trong đúng `s,T,purpose` · claim chỉ rõ bản nào, issuer và phần có hiệu lực | 34 nối member→bản được chọn và căn cứ. Bản cũ, bản loại và lý do vẫn đọc được |
| Verified business value | Một member có tư cách nghiệp vụ **và** tiền hợp lệ đúng miền · mỗi member một lần | 37 của measure verified có money · 36 cộng các member đủ. Hiện phần đã xác nhận, phần thiếu/tranh chấp và restriction riêng |
| Thiếu/invalid | Member nhận diện được nhưng amount hoặc điều kiện bắt buộc thiếu · nếu chưa xác định nổi member thì giữ raw/DQ và giới hạn cardinality | 37 missing nếu có member, `money=NULL` · nhiều 38 cho cùng member · coverage thiếu một lần. Số chưa rõ không đổi thành 0 |
| Ngoài miền | Có căn cứ ngoài population/cơ sở hoặc không áp dụng | Disposition outside và lý do tách riêng, không đi vào tổng hoặc mẫu coverage trong miền. Zero chỉ khi có căn cứ cho zero trong đúng miền |

Đầu vào trực tiếp của FM-E-12 là FLD-E-003, B-001, B-002, SRC-003, A-004, A-006, A-003, EV-004, A-002 và E-004. Đường sử dụng phải giữ membership, giá trị nguồn, tư cách, trạng thái gốc/nguyên vẹn, evidence X, snapshot và điều kiện công bố. OQ-F-08 chặn chọn bản tranh chấp, OQ-F-11 chặn tự gộp gốc. [FM-E-12 · dòng 221](phase_3_field_mapping.md) · [OQ-F-08/11 · dòng 731 và 734](phase_3_field_mapping.md)

### 17.4. Các ca phân biệt khoản và quan sát

Mỗi dòng ngầm có cùng `(K,s) với K=(p,C,T,version)` trừ khi chỉ rõ đổi version. Đường đọc ngược của member là `36←37→33→21/25/08` hoặc `28`, rồi `34→claim/item/raw`, chiều thuận từ input tra 34 và 37. Kết quả dưới đây là expected theo nguồn hoặc minh họa giấy, không có actual mới.

| Ca | Identity, observed và verified evidence | Amount disposition, contribution, coverage và publication |
|---|---|---|
| Bắt buộc · Class C | `vA.amount=100000`, `vB.amount=120000` VND · cùng `o` theo phiếu gốc, raw khác nhau, chưa có phiếu chọn bản. Hai `08→43→07` riêng · 25 ở cả hai record → cùng 21 · 34 ghi từng giá trị và claim | Trình cả hai số theo bản ở phần quan sát/tranh chấp. Phần đại diện của gốc chưa xác định, chưa cộng A, B hoặc 220000 vào tổng đại diện/nghiệp vụ. `37(verified,o)` missing/disputed, `money=NULL`, nhiều nguyên nhân qua 38 nếu có. Phần khác đã xác minh vẫn trình riêng · tổng toàn miền bị hạn chế. Không ghi zero |
| A · SC-03a/v1 | I/2 và I/3, G-I-0417, sáu literal nguyên vẹn, L/X đúng sự kiện. Hai raw, một member gốc | Một giá trị sau xác minh và một Candidate I. Tư cách nghiệp vụ theo DEC-007 · không nhân coverage vì hai locator |
| B · Class C, đối chiếu grain SC-08a | Hai ghi nhận/đối tượng có chứng cứ độc lập, cùng số tiền là hai member · với khoản, hai `(txn,ns,item_ref)` phân biệt | Nếu cả hai đủ cùng miền thì cả hai góp · không dùng distinct(amount). Với KPI-10 đếm theo khoản, với KPI-08 chỉ áp khi là hai ghi nhận nguồn đủ tư cách |
| C · Class C, đối chiếu SC-03b/SC-05 | T0 một `o`, hai nội dung, chưa có đại diện. T1 phiếu có authority xác nhận bản B và hiệu lực · tạo `m1,s1`, ghim claim ở 17 | T0 còn tranh chấp. T1 dùng đúng B khi đủ tư cách, 34 chỉ rõ lý do · coverage/publication đổi ở `s1`. SC-05 minh họa hiệu lực theo T, riêng hai literal trong SC-05 nguyên vẹn |
| D · Class C, bám SC-08a | I gross 500000, P actual net 495000, hai phía/cơ sở được xác nhận bằng M · F/J phục vụ cầu nối | Mỗi giá trị vào đúng measure nguồn và cơ sở. Không cộng thành một tổng 995000. Coverage và restriction đọc theo từng miền |
| E · DEC-006/007, BR-E-04 | Ghi nhận thừa đã nhận diện, amount và miền quan sát có căn cứ, tư cách nghiệp vụ còn mở | Một member observed đủ · verified chưa được cộng. 38 dẫn lý do/claim X. Công bố phần quan sát có nhãn và phần verified có căn cứ |
| F · Class C | Một member thiếu tiền dùng được, đồng thời thiếu xác nhận cơ sở. Hai dependency và hai site có locator | Một `37(missing,h)`, hai `38(n)`, coverage thiếu một member · money chưa xác định. Nếu chưa biết miền không tự gán gross/net · trình bucket chưa phân loại/giới hạn |

Đối chứng frozen gần ca bắt buộc nhất là **SC-03b/v1** với `P/2=100000`, `P/3=100001`, cùng G-P-0151, chưa chọn bản, U, `M_MULTI`, `DUP_CHANGED`. Số `120000` chỉ thuộc phản ví dụ Reviewer. [Frozen Pack SC-03a/b và SC-05 · dòng 342](phase_3_synthetic_verification_pack.md)

### 17.5. Tránh nhân dòng khi tổng hợp

| Ca | Grain và nguy cơ | Hướng đọc và đối chứng |
|---|---|---|
| A · một Unit, ba reason | 29(s,u) nối 30 có ba dòng | Đếm Unit ở quần thể 23/29/37 trước. Mở ba code sau. X1 vẫn một Unit ngoại lệ, giữ S_DIFF/A_DIFF/T_OUT |
| B · một khoản, hai claim | 28(s,f) nối 34 có hai lần dùng | Tổng trên member khoản 37. Drill-down từ khoản tới cả hai phiếu. SC-08a — 5000 một lần |
| C · một Candidate, hai occurrence | 24(s,k) nối 25 có hai vị trí | Đếm Candidate theo 24, occurrence theo 25. SC-03a giữ hai locator và một Candidate I |
| D · một reason, nhiều vị trí/citation | Citation có thể lặp cùng site | Đếm theo PK 32(s,u,code,l), rồi mở các usage. SC-14a dẫn `u/7` hai lần, một vị trí |
| E · cùng đối tượng qua hai snapshot | Join bằng nhãn Unit/item sẽ nối v1 với v2 | Chọn một bản chốt trước mọi join. So hai phiên bản bằng hai tập có nhãn riêng. SC-05 giữ B=0/1 và 1/1 |
| F · hai scope chồng member | Cộng hai Summary có thể đếm đôi phần giao | Đọc membership và version của từng scope. Chỉ lập tập hợp theo chính sách và chứng cứ đã duyệt. Nếu thiếu, trình riêng. Đây là counterexample thiết kế theo BR-E/OQ-F-07 |

Không dùng `SUM(DISTINCT amount)` để chữa join sai. Hai khoản khác nhau có thể bằng tiền, giá trị đã cộng không cho biết đã tính đủ hai khoản hay chưa.

<a id="s18"></a>

## 18. Constraints and Data Quality

Kiểm tra cấu trúc tại lúc ghi từng row và đối tập khi chốt. DQ phân biệt trường hợp dữ liệu nghiệp vụ chưa đủ căn cứ với lỗi cấu trúc khiến bản đánh giá không thể chốt.

### 18.1. Constraint Register

PK, U và NN xác định tại §11.1. Mỗi thành phần PK là NN. UNIQUE có điều kiện ở 20 (committed), 23 (z hiện hữu), 30 (primary). FK theo §11.2. Mọi row, kể cả draft và attempt lỗi, phải đúng PK, FK, UNIQUE, CHECK, NOT NULL và typed shape áp dụng cho row đó. Không dùng CHECK một row để bảo đảm đủ cả tập. Các CK là yêu cầu theo bảng, số sau CK là ID bảng. Bảng không có CK riêng vẫn tuân thủ khóa, shape và quy tắc ứng dụng liên quan.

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

PK ghép dùng NN cho mọi thành phần. Nullable composite gồm liên hệ có điều kiện với context chung luôn có `s/j/doc/scope_root` và phần ID tùy chọn, hoặc tuple subtype bắt buộc đồng hiện khi nhánh được chọn. Bản chốt còn kiểm các cặp như 31.`m,slot`, 33.`kpi,measure,member_h`. Lịch sử đã ghim dùng nguyên tắc hạn chế xóa/thay tham chiếu của B.2.

**TX3 · R05/R06.** PK25 và F25.4 cho occurrence → Candidate 0..1 từ draft đến committed. Ở draft, Candidate → occurrence 0..n và Candidate → Unit 0..1. Tại TX3 đối 24 với 25 theo s,k, kiểm 1..n occurrence cùng phía và đúng 1 Unit qua F24.2. Giữ Scope Unit rỗng nếu có đối tượng và căn cứ độc lập. Không lấy việc đã thỏa FK làm bằng chứng đủ member.

### 18.2. DQ và phân công kiểm tra

Mỗi dòng đọc theo s và grain của FM ở §22. Đối chiếu RTM 239–254, 262–277 và DQ theo ID. Cột ví dụ là phép phân biệt cần kiểm. V và fixture dẫn đến bằng chứng nguồn theo đúng phạm vi assertion. E nhận phần còn thiếu hoặc cần thực chứng. Dữ liệu gốc vẫn phải được giữ khi DQ chặn suy dẫn.

| Subcheck | Mapping và field | Đủ căn cứ / sai hoặc giới hạn | Mẫu và phép kiểm nguồn | Quy tắc áp dụng |
| --- | --- | --- | --- | --- |
| DQ-01.1 · Đủ nguồn và khai báo | FM-A-18 → FLD-EV-011 · FM-A-20 → FLD-A-001 · FM-A-30 → FLD-A-011 · FM-E-21 → FLD-E-005. | Đủ slot có căn cứ / P vắng, chặn toàn kỳ | V01 · F23/E11, V02 · E43 · SC-15a, SC-15b | BR-D-05, BR-E-06, BR-E-07 · DEC-001, DEC-007 · DT-D-04 · BDR-01, BDR-10, BDR-17 · KPI-03, KPI-13 |
| DQ-01.2 · Đủ phiếu cho phép so | FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-B-14 → FLD-B-010. | Đủ phiếu khoản / thiếu F, hoãn cầu nối | V03 · F02, V04 · F15 bộ 2 · SC-07a, SC-07b | BR-B-04, BR-B-05, BR-E-07 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-05, BDR-06, BDR-07, BDR-13 · KPI-10, KPI-11, KPI-13 |
| DQ-02.1 · Hợp đồng cấu trúc bản xuất | FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-31 → FLD-A-012. | Biên và header hợp lệ / opaque, giữ vùng | V05 · 003C · contract, V06 · 003C · lỗi header, V07 · 003C · lỗi cấu trúc · — | BR-D-05, BR-E-06 · DEC-001, DEC-010 · DT-D-01, DT-D-04 · BDR-01, BDR-02, BDR-13 · KPI-08, KPI-13 |
| DQ-02.2 · Hợp lệ của giá trị gốc và mã dùng ở đích | FM-A-01 → FLD-I-001 · FM-A-02 → FLD-I-002 · FM-A-03 → FLD-P-001 · FM-A-04 → FLD-P-002 · FM-B-05 → FLD-B-001 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001 · FM-D-08 → FLD-D-006. | Literal hợp lệ / 10O000, giữ lỗi tại ô | V08 · B01, V09 · B12, V10 · C13, V43 · 003C · lỗi miền trên F20 · SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, SC-13 | BR-B-01, BR-C-02, BR-D-01, BR-D-04 · DEC-002, DEC-003, DEC-005, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-01, BDR-03, BDR-05, BDR-08, BDR-09, BDR-16 · KPI-07, KPI-09, KPI-12, KPI-13 |
| DQ-03.1 · Nhất quán từng lời xác nhận | FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-13 → FLD-B-009 · FM-B-14 → FLD-B-010 · FM-D-04 → FLD-D-002 · FM-D-05 → FLD-D-003 · FM-D-07 → FLD-D-005. | Lời phù hợp / tranh chấp, giữ lời và hoãn phần phụ thuộc | V11 · F02, V12 · B26, V13 · F06/D28 · SC-08b, SC-08c | BR-B-04, BR-D-03 · DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04 · BDR-06, BDR-07, BDR-13, BDR-14, BDR-15 · KPI-10, KPI-11 |
| DQ-04.1 · Danh tính, nguyên vẹn và loại sự kiện | FM-A-10 → FLD-EV-003 · FM-A-11 → FLD-EV-004 · FM-A-22 → FLD-A-003 · FM-A-23 → FLD-A-004 · FM-A-24 → FLD-A-005 · FM-A-25 → FLD-A-006 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009. | Gốc nguyên vẹn / khác nội dung, giữ cả hai | V14 · F10/D19, V15 · F11, V16 · F12 và F13 (riêng) · SC-03a, SC-03b, SC-04a, SC-04b | BR-A-03, BR-A-04, BR-A-05 · DEC-002, DEC-006, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-12 · KPI-01, KPI-08 |
| DQ-04.2 · Một khoản đóng góp một lần | FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-E-03 → FLD-E-003 · FM-E-14 → FLD-KPI-010. | Hai claim một khoản / hai khoản riêng, đối grain trước tổng | V17 · B21/W04, V18 · 003C · lỗi trên B21 · SC-08a | BR-B-04, BR-E-04 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-06, BDR-07, BDR-13, BDR-18 · KPI-10, KPI-11 |
| DQ-05.1 · H và partition Candidate | FM-A-02 → FLD-I-002 · FM-A-04 → FLD-P-002 · FM-A-09 → FLD-EV-002 · FM-A-26 → FLD-A-007 · FM-A-28 → FLD-A-009 · FM-A-30 → FLD-A-011. | H và cặp duy nhất / cạnh tranh, giữ nhóm | V19 · A13, V20 · A16, V21 · F09 · SC-01b, SC-02a, SC-02b, SC-02c, SC-02d | BR-A-01, BR-A-02 · DEC-002, DEC-006 · DT-D-04, DT-D-06 · BDR-03, BDR-10, BDR-11 · KPI-01, KPI-03 |
| DQ-06.1 · Miền số tiền, thời gian và status | FM-A-12 → FLD-EV-005 · FM-B-06 → FLD-B-002 · FM-B-09 → FLD-B-005 · FM-B-14 → FLD-B-010 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001. | Cùng miền / sai cơ sở, không so trực tiếp | V22 · F01, V23 · F15/E50, V24 · C14, V46 · F03/W03 · SC-06, SC-07a, SC-07b, SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | BR-B-01, BR-B-04, BR-C-01, BR-D-01 · DEC-003, DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-04, BDR-05, BDR-08, BDR-09 · KPI-09, KPI-11, KPI-12, KPI-13 |
| DQ-07.1 · Hiệu lực theo mục đích | FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-15 → FLD-EV-008 · FM-A-16 → FLD-EV-009 · FM-A-17 → FLD-EV-010 · FM-A-21 → FLD-A-002 · FM-D-03 → FLD-D-001. | Đủ thẩm quyền / issuer thiếu, giữ mở | V25 · D59.a/b, V26 · D41, V27 · 003C · lỗi trên D59 · SC-09, SC-12b | BR-B-04, BR-D-02, BR-E-04 · DEC-004, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-09, BDR-13, BDR-14 · KPI-08, KPI-10, KPI-11 |
| DQ-08.1 · Zone, precision, ngày địa phương và cửa sổ | FM-C-01 → FLD-I-006 · FM-C-02 → FLD-P-006 · FM-C-03 → FLD-C-001 · FM-C-04 → FLD-C-002 · FM-C-05 → FLD-C-003 · FM-C-06 → FLD-C-004 · FM-E-16 → FLD-KPI-012. | Đủ event và zone / thiếu mốc, chưa tính | V28 · C05/C06/C07/C25 (riêng), V29 · C09/C17 (riêng), V30 · F18 · SC-10a, SC-10b, SC-10c, SC-10d, SC-11a, SC-11b, SC-11c, SC-11d, SC-11e | BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 · DEC-005, DEC-007 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-08, BDR-17 · KPI-12, KPI-13 |
| DQ-09.1 · Quần thể và công bố kỳ C | FM-A-18 → FLD-EV-011 · FM-A-29 → FLD-A-010 · FM-A-30 → FLD-A-011 · FM-E-01 → FLD-E-001 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-21 → FLD-E-005. | Tập đầy đủ / thiếu nguồn, hoãn kỳ | V31 · F17, V32 · F23/E43, V33 · E37 · SC-15a, SC-15b, SC-17a, SC-17b | BR-D-03, BR-E-01, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-02, DT-D-04 · BDR-10, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-06, KPI-13 |
| DQ-10.1 · Tái lập một bản đánh giá | FM-A-21 → FLD-A-002 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009 · FM-E-01 → FLD-E-001 · FM-E-07 → FLD-KPI-003 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015. | Mở lại đúng bản / manifest sai, dừng chốt | V34 · F19/D60, V35 · 003C · lỗi trên F19 · SC-05 | BR-D-05, BR-E-06 · DEC-006, DEC-007, DEC-010 · DT-D-04, DT-D-06 · BDR-11, BDR-13, BDR-14, BDR-15, BDR-17 · KPI-01, KPI-03, KPI-13 |
| DQ-10.2 · Hợp báo cáo có chồng phạm vi | FM-A-18 → FLD-EV-011 · FM-E-01 → FLD-E-001 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015. | Tập đã hòa giải / scope chồng, giữ riêng | V36 · F24/E44, V37 · F24/E44 biến thể gốc · SC-16a, SC-16b, SC-16c | BR-E-01, BR-E-06 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-06 · BDR-10, BDR-14, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-13 |
| DQ-11.1 · Đủ đường truy và bảo toàn vị trí | FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-27 → FLD-A-008 · FM-A-30 → FLD-A-011 · FM-A-31 → FLD-A-012 · FM-D-06 → FLD-D-004 · FM-D-07 → FLD-D-005 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-14 → FLD-KPI-010 · FM-E-16 → FLD-KPI-012. | Đủ ledger / thiếu vị trí, ghi GAP và chặn phần liên quan | V38 · F08, V39 · 003C · lỗi trên F20, V44 · 003C · partition theo contract, V45 · 003C · lỗi partition, V47 · W/E40, F25 · SC-00, SC-01a, SC-13 | BR-D-05, BR-E-03, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-13, BDR-14, BDR-17, BDR-18 · KPI-07, KPI-10, KPI-12, KPI-13 |
| DQ-11.2 · Grain Reason và kiểm primary | FM-D-08 → FLD-D-006 · FM-D-09 → FLD-D-007 · FM-D-10 → FLD-D-008 · FM-D-11 → FLD-D-009 · FM-E-02 → FLD-E-002 · FM-E-11 → FLD-KPI-007. | Site phân biệt / citation lặp hoặc thiếu primary, rà lại grain | V40 · F20/D57, V41 · E49, V42 · E51 · SC-13, SC-14a, SC-14b | BR-D-02, BR-D-04, BR-D-05, BR-E-03 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-13, BDR-15, BDR-16, BDR-18 · KPI-07, KPI-13 |

| DQ | Owner và kiểm tra theo model | Grain và đầu vào | Khi thiếu hoặc sai |
| --- | --- | --- | --- |
| DQ-01 | C1/C2 đối 40/15/44 với receipt · C3 kiểm đủ phiếu 17/34. Thiếu nguồn/phiếu giới hạn chỉ tiêu tương ứng | Nguồn dự kiến–receipt theo scope/kỳ/phía · chứng từ theo phép so/khoản | Thiếu nguồn hoãn toàn kỳ phụ thuộc. Thiếu phiếu chỉ giữ mở phần phụ thuộc. |
| DQ-02 | C1/C2 kiểm header, quote, biên, ô và mã ở 08/43/45 · C3 giữ invalid ở 25/35, dừng phép tính phụ thuộc | Byte/header, record hoặc vùng · literal và trạng thái hợp lệ theo field | Giữ vùng lỗi, raw invalid và locator. Chặn suy dẫn bị ảnh hưởng. |
| DQ-03 | C3 so claim cùng khoản/event/purpose ở 12/17/34 · giữ conflict, rút phần phụ thuộc | Hai lời về cùng khoản/sự kiện/mục đích tại T | Giữ cả hai claim và phần độc lập còn hiệu lực. |
| DQ-04 | C2 kiểm gốc/nguyên vẹn ở 21/25 · C3/C5 đối 28/37, một khoản đóng góp một lần | Occurrence/gốc/nguyên vẹn/sự kiện · khoản × member | Giữ Candidate cạnh tranh. Một khoản nhiều phiếu vẫn có một contribution thích hợp. |
| DQ-05 | C2 kiểm H, reference literal và partition 24/25. Thiếu căn cứ giữ nhóm mở | H, reference literal, membership và snapshot | Nhóm chưa giải quyết giữ mọi thành viên, chưa so cặp. |
| DQ-06 | C3 kiểm currency, basis, direction, event và status ở 25–27/34 trước so | Currency/chiều/cơ sở, nghĩa trạng thái và sự kiện của mốc | Tách ngoài miền, thiếu căn cứ và giá trị sai. |
| DQ-07 | C2/C3 kiểm issuer, effectivity, availability và scope của 10–13/17/42. Claim thiếu vẫn lưu | Claim × mục đích, issuer, authority, availability và hiệu lực | Giữ lịch sử thay/rút và lý do chưa dùng claim. |
| DQ-08 | C3 kiểm zone/offset/precision, hai mốc và business date qua 08/25/27 | Hai mốc, offset/zone, precision, ngày mỗi phía | Thiếu căn cứ giữ raw, chưa tính Δt, ghi coverage Timing. |
| DQ-09 | C5 kiểm I/Q/O, kỳ và nguồn ở 02/15/23/36–38 · chặn số toàn kỳ nếu thiếu | Ω, I/Q/O và độ đủ nguồn theo kỳ | Phân biệt phần quan sát, kỳ rỗng đã xác nhận, phần ngoài scope. |
| DQ-10 | C4 tái lập manifest và predecessor · C5 chỉ hợp scope chồng lấn khi có căn cứ tập/version | Manifest/predecessor · quan hệ scope và version của báo cáo | Bản cũ phải đọc lại được. Giữ riêng báo cáo chưa hòa giải membership. |
| DQ-11 | C2–C5 đối 08/45/25 và 31–38, kiểm đủ đường trace, site, primary và member | Partition raw, lineage · Unit × reason × vị trí và primary | Giữ GAP locator, vị trí chưa gán, reason additional, Unit chưa có mã · hoãn đại lượng thiếu căn cứ. |

35 ghi vị trí, trạng thái, owner nếu xác định và ảnh hưởng. C3 giữ kết luận mở khi chưa đủ chứng cứ. C5 hoãn measure hoặc quyết định công bố toàn kỳ theo mức thiếu. C4 ngăn chốt nếu chính partition, membership hay lineage bắt buộc bị hỏng. C6 chỉ đọc nhãn cho phép.

<a id="s19"></a>

## 19. Normalization and Integrity

Phụ thuộc hàm được đánh giá trong phạm vi của từng khóa và phiên bản. Dữ liệu lưu lặp vì truy vết cần có cách đối chiếu với nguồn có thẩm quyền.

### 19.1. Functional Dependency Register

Đọc các FD nghiệp vụ khi có đủ căn cứ và đúng version. Với phụ thuộc vào một tập, khóa cha định danh tập. Khóa của từng membership còn bao gồm thành viên. Tập được đánh giá tại ranh giới chốt, chưa đòi đủ trong draft.

| FD | Phụ thuộc theo grain | Căn cứ và rủi ro | Bảng kiểm tra |
| --- | --- | --- | --- |
| FD01 | Bản xuất đã phân biệt + phía/version/khai báo → metadata bản nguồn. Lần giao đã phân biệt → receipt đã chốt | Nghiệp vụ có điều kiện và hợp đồng A.3 J07. Digest không xác định receipt | 03/04/07 |
| FD02 | Lần thấy trong đúng bản nhận + vị trí/field → literal và byte locator | Hợp đồng SS §3. Bỏ lần nhận làm hai vị trí cùng số trỏ nhầm raw | 07/43/08 |
| FD03 | Occurrence + chứng cứ gốc hữu hiệu ở K → 0..1 gốc đã chứng minh | Có điều kiện, DEC-006. Chiều `gốc → một nội dung qua mọi version` bị SC-03b bác bỏ | 21/25/34 |
| FD04 | K + Candidate → phía và tập occurrence thành viên | Trong snapshot, FM-A-26/27. Bỏ K làm evidence T1 đổi membership T0 | 24/25 |
| FD05 | K + Unit → phần tử phân hoạch, loại, tập Candidate hoặc căn cứ scope object | Trong snapshot, FM-A-28/29. Reference có thể tái sử dụng, tập Candidate rỗng chưa nhận diện được đối tượng | 22/23/24 |
| FD06 | Đúng document/version/item/lời → nội dung được ký, locator, metadata thực có | Phụ thuộc provenance theo SS §4/DQ §3. EV ID không xác định nội dung. Hiệu lực còn phụ thuộc T, mục đích và authority | 09–13/17/34/42 |
| FD07 | Khoản đã xác minh + giao dịch/mô hình/chiều/currency + K → giá trị khoản đủ căn cứ | Có điều kiện, BR-B-04/05. Claim count không xác định tiền. Xung đột có thể làm giá trị chưa xác định | 22/28/34 |
| FD08 | Snapshot chốt → manifest, T, rule/mapping/config, history và member tại bản | Hợp đồng A.3 §9.1. Attempt hoặc digest đơn lẻ không xác định snapshot | 14–17/42/44 |
| FD09 | K + Unit đã hoàn tất → một outcome và một basis | Nghiệp vụ trong snapshot, BR-D-03. Bỏ Unit hoặc version làm kết luận không đơn trị | 23/26/29 |
| FD10 | K + Unit + code → role/mức quan sát của code ở bản đó | Trong snapshot, BR-D-04. Code đơn lẻ không xác định Unit, primary hoặc vị trí | 30 |
| FD11 | K + Unit + code + vị trí phân biệt → một lần phát sinh được đếm | Nghiệp vụ, BR-E-03. Số lần mở hoặc dẫn cùng locator không quyết định V(c) | 31/32 |
| FD12 | Khai báo scope đúng version và C → nguồn dự kiến, căn cứ phạm vi đã ghi | Có điều kiện, BDR-10/17. C đơn lẻ không xác định tập nguồn hoặc phần giao | 02/40/15 |
| FD13 | Scope/C/T/version báo cáo → tập member, kết quả và điều kiện công bố của bản chốt | Trong bản, BR-E-06/07. Chỉ KPI ID hoặc C không xác định một giá trị báo cáo | 20/36 |
| FD14 | Bản × đại lượng × member đúng grain → tư cách, giá trị hoặc lý do thiếu/ngoài | Theo định nghĩa KPI và FM-E-03. Bỏ đại lượng làm đồng nhất các eligibility khác nhau | 33/37/38 |

### 19.2. Kiểm chuẩn hóa và dư thừa có kiểm soát

Các tập có relation/khóa riêng ở 06, 15–17, 24–25, 32, 34, 37–39, 42, 44–45. Một ô giữ một giá trị theo grain, BLOB là một byte stream nguyên bản. Các khóa ghép ở §11 phân biệt đúng thành viên. Việc một parent có một tập child tự nó không chứng minh 3NF.

| Dữ liệu materialized/dư có chủ đích | Authority, consistency, ranh giới và owner |
|---|---|
| 01 digest/length · 08 literal, range, `r` | Byte 01 và projection 43 là căn cứ. Đặc biệt `j→r`, nên với khóa thay thế `(j,locator)` thì `08.r` phụ thuộc riêng `j`. F08.1 buộc đúng cặp `(r,j)`. C1/C4 kiểm khi ghim · rủi ro là diễn giải sai phiên bản |
| 05/19/20 trạng thái · 14 digest · 15/44 admission | Authority là request event, attempt, bộ member và khai báo. C4 đối khi chuyển trạng thái/chốt · rủi ro là success sớm hoặc hiện bản dở |
| 25/26/27/29 trạng thái, đại lượng, outcome/basis | Raw, claim, rule/map đúng T là nguồn. C2/C3 lập, C4 chốt cả generation. Thay căn cứ tạo version mới |
| 28 item value · 31/33 token | Claim/typed target là authority. C3 kiểm một khoản theo namespace · C4 đối token với tuple thực. Rủi ro là nhân khoản hoặc va chạm alias |
| 36 metric/counters và 37 contribution | 37 là danh sách member · 38 là nguyên nhân. C5 tổng theo member và đối 36 trước seal · rủi ro là nhân khi join hai nhánh 1:n |

Không phát hiện repeating group cần tách thêm để thực hiện 12 walkthrough. Có các cache và phụ thuộc dẫn xuất đã chỉ rõ ở trên, chưa có căn cứ kết luận toàn database đạt 3NF tuyệt đối.

1NF được xét theo giá trị nguyên tử của grain. 2NF cần lưu ý 08.r phụ thuộc j. Khi xét 3NF, không dùng chuỗi nhãn làm nguồn thứ hai cho claim hoặc số tiền. Khi thêm member, kiểm duy nhất theo khóa. Đổi căn cứ tạo version khác. Cấm xóa parent đã ghim. Khi cần tái dựng, dùng đúng artifact, contract, claim và mapping của manifest rồi đối member, số đếm và digest với bản cũ. Chưa có phép thử restore thực tế.

<a id="s20"></a>

## 20. Index and Access Pattern Design

Tra chỉ mục theo hướng đọc. Với raw, cần xác định projection trước locator. Với chứng từ, cần xác định thuộc tính dùng làm căn cứ trước khi lần tới từng đích.

### 20.1. Index Register

| Index | Thứ tự cột | Index | Thứ tự cột |
|---|---|---|---|
| I01 | 04(x,d) | I08 | 14(p,cutoff,m) |
| I02 | 25(s,o,v) | I09 | 05(d,q) |
| I03 | 25(s,k,v) | I10 | 37(s,h,kpi,measure) |
| I04 | 24(s,u,k) | I11 | 35(s,l,check_code) |
| I05 | 32(s,l,u,code) | I12 | 36(s,publication,kpi,measure) |
| I06 | 34(s,input,input_attr,target,target_attr) | I13 | 34(s,target,target_attr,edge_no) |
| I07 | 18(m,version_label,g) | I14 | 45(v,s) |

14 index non-unique nằm ngoài PK và U. Thứ tự trái sang phải xác định prefix. I06 hỗ trợ tra từ input, I13 đi từ giá trị đích. I14 hỗ trợ tra lịch sử vị trí. Ba partial unique đã nằm trong 20 U.

### 20.2. Access Pattern Register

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

Mỗi index tăng dung lượng và chi phí ghi khi thêm row. Tránh tạo thêm index trùng prefix khi đã đủ khóa. So sánh hướng đọc thuận/ngược, selectivity theo s và chi phí sắp xếp bằng query plan ở giai đoạn có quyền. Chưa kết luận về tốc độ, SLA hoặc kế hoạch thực thi.

<a id="s21"></a>

## 21. Transaction and Storage Boundaries

C4 điều phối quyền ghi. C1, C2, C3 và C5 cung cấp bằng chứng cần thiết để C4 có thể xác nhận từng ranh giới.

### 21.1. Bốn ranh giới quan sát

| Boundary | Trước → sau và dữ kiện nhất quán | Khi lỗi, visibility và nơi nhận |
|---|---|---|
| 1 · Receipt | Request/event/gói → byte, khai báo, delivery, receipt, inventory và locator nhất quán. Contract lỗi có thể là kết quả tiếp nhận hợp lệ về byte | Không báo receipt thành công nếu chưa đủ bộ. Giữ sự kiện/gói đã bảo toàn theo trạng thái. C1/C4 · C/E kiểm mất phản hồi |
| 2 · Run/attempt | Ý định đánh giá → manifest cố định, run, attempt và dấu trạng thái | Lỗi giữ attempt, điểm dừng, input. Chưa có quyền công bố. C4 · C/E kiểm retry |
| 3 · Committed snapshot | Draft → một generation có partition, assessment, outcome/reason, contribution, coverage và publication cùng `s` | Dừng giữa J10/J12 không thay bản chốt cũ. C2/C3/C5 cấp dữ kiện, C4 chốt · E kiểm fault |
| 4 · Read/export | Chọn committed K → một bộ view/locator/nhãn đúng version và quyền publication | Sai version, dở dang hoặc withheld trả trạng thái phù hợp. Export phần quan sát giữ nhãn. C4/C6 · D/E/F kiểm |

Bốn ranh giới trên là các thao tác có thể quan sát. Invariant TX1 thuộc tiếp nhận, TX2 thuộc ghim manifest, TX3 và TX4 cùng bảo vệ việc chốt. Đọc hoặc xuất chỉ dùng generation đã chốt. C4 giữ một writer. Journal mode, trình tự recovery, cấu hình connection và đo độ bền chờ kiểm chứng.

### 21.2. Tính đầy đủ và cô lập

R05/R06 cho phép mỗi occurrence có 0..1 Candidate. Ở draft, Candidate có 0..n occurrence và 0..1 Unit. Mọi row đã ghi phải đúng ràng buộc và shape. Tại TX3 cần 1..n occurrence cùng phía và đúng 1 Unit cho mỗi Candidate. Scope Unit không có Candidate phải có căn cứ riêng. TX4 giữ assessment và contribution cùng s, kiểm lineage và quyền công bố. Khi lỗi giữa J10 và J12, giữ trạng thái kỹ thuật của attempt mới, tiếp tục đọc được bản cũ.

Khi retry, xác minh request, binding, manifest và trạng thái dừng an toàn của writer trước khi tạo attempt mới. Sau mất phản hồi, tra kết quả bền vững trước. Thay input hoặc chủ ý đánh giá mới cần định danh thích hợp, không đổi payload đã gắn vào q. Xem W9 tại §24.

<a id="s22"></a>

## 22. Field-to-Column Mapping

Tra theo nhóm ở §22.1 hoặc theo mã FM ở §§22.3–22.7. Mỗi nhóm A–E có hai bảng cùng thứ tự. Bảng thứ nhất ghi input, target và địa chỉ lưu. Bảng thứ hai ghi phép sinh, điều kiện và xử lý khi thiếu căn cứ.

### 22.1. Group → field

Ma trận 150 quan hệ. Tra chiều ngược ở cột G của mỗi mapping. Một field có thể thuộc nhiều nhóm. RTM 100–113 xác định nhóm, B.1 và B.3 §15 bổ sung phân bổ nhiều chiều.

| G | Đối tượng và grain | Field |
| --- | --- | --- |
| G01 | Export, một bản/lần giao nhận có khai báo | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-E-005 |
| G02 | Occurrence, record/ô/vùng của projection | FLD-I-001, FLD-I-002, FLD-P-001, FLD-P-002, FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-A-008, FLD-A-012, FLD-I-003, FLD-I-004, FLD-P-003, FLD-P-004, FLD-B-001, FLD-B-002, FLD-I-006, FLD-P-006, FLD-C-001, FLD-C-002, FLD-I-005, FLD-P-005 |
| G03 | Original, danh tính nguồn có chứng cứ | FLD-EV-003, FLD-EV-004, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 |
| G04 | Candidate, ứng viên một phía/s | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012 |
| G05 | Unit, một phần tử phân hoạch/s | FLD-A-008, FLD-A-009, FLD-A-010, FLD-A-011, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005 |
| G06 | Evidence, document/version/item/claim | FLD-EV-001, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-EV-012, FLD-EV-013, FLD-EV-014, FLD-EV-015 |
| G07 | Fee/J, một khoản/giao dịch/s | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-011, FLD-B-012, FLD-KPI-010, FLD-KPI-011 |
| G08 | Snapshot, generation và manifest | FLD-A-001, FLD-A-002, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| G09 | Assessment/outcome/basis theo chiều, cặp hoặc Unit | FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-001, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005, FLD-D-006, FLD-D-007 |
| G10 | Reason, một mã/Unit | FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-KPI-007 |
| G11 | Reason occurrence, một vị trí/Unit/mã | FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-KPI-007 |
| G12 | Scope, bản khai/kỳ và expected sources | FLD-EV-011, FLD-A-001, FLD-A-002, FLD-A-010, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| G13 | Summary, bản/đại lượng | FLD-E-001, FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013, FLD-E-005 |
| G14 | Contribution, member/đại lượng | FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 |

### 22.2. Đầu vào ngoài và ký hiệu

| Source/Evidence ID ngoài tài liệu | Nguồn/bản/vị trí cần truy | Mapping dùng trực tiếp |
|---|---|---|
| SRC-I.transaction_id | I / bản xuất & version / vị trí logic / transaction_id | FM-A-01 |
| SRC-I.reference_id | I / bản xuất & version / vị trí logic / reference_id | FM-A-02 |
| SRC-I.amount | I / bản xuất & version / vị trí logic / amount | FM-B-01 |
| SRC-I.currency | I / bản xuất & version / vị trí logic / currency | FM-B-02 |
| SRC-I.status | I / bản xuất & version / vị trí logic / status | FM-D-01 |
| SRC-I.transaction_time | I / bản xuất & version / vị trí logic / transaction_time | FM-C-01 |
| SRC-P.transaction_id | P / bản xuất & version / vị trí logic / transaction_id | FM-A-03 |
| SRC-P.reference_id | P / bản xuất & version / vị trí logic / reference_id | FM-A-04 |
| SRC-P.amount | P / bản xuất & version / vị trí logic / amount | FM-B-03 |
| SRC-P.currency | P / bản xuất & version / vị trí logic / currency | FM-B-04 |
| SRC-P.status | P / bản xuất & version / vị trí logic / status | FM-D-02 |
| SRC-P.transaction_time | P / bản xuất & version / vị trí logic / transaction_time | FM-C-02 |
| SRC-EXPORT.label | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính label | FM-A-05 |
| SRC-EXPORT.position | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính position | FM-A-06 |
| SRC-EXPORT.record | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính record | FM-A-07 |
| EV-DOC.locator | Phiếu DOC / ca, phía cấp, bản và mục locator / hiệu lực theo T | FM-A-08 |
| EV-H.system_scope | Phiếu H / ca, phía cấp, bản và mục system_scope / hiệu lực theo T | FM-A-09 |
| EV-L.original_occurrences | Phiếu L / ca, phía cấp, bản và mục original_occurrences / hiệu lực theo T | FM-A-10 |
| EV-X.event_finding | Phiếu X / ca, phía cấp, bản và mục event_finding / hiệu lực theo T | FM-A-11 |
| EV-M.semantics | Phiếu M / ca, phía cấp, bản và mục semantics / hiệu lực theo T | FM-A-12 |
| EV-F.item_amount | Phiếu F / ca, phía cấp, bản và mục item_amount / hiệu lực theo T | FM-A-13 |
| EV-J.item_signed | Phiếu J / ca, phía cấp, bản và mục item_signed / hiệu lực theo T | FM-A-14 |
| EV-SI.meaning_validity | Phiếu SI / ca, phía cấp, bản và mục meaning_validity / hiệu lực theo T | FM-A-15 |
| EV-SP.meaning_validity | Phiếu SP / ca, phía cấp, bản và mục meaning_validity / hiệu lực theo T | FM-A-16 |
| EV-B.event_at_T | Phiếu B / ca, phía cấp, bản và mục event_at_T / hiệu lực theo T | FM-A-17 |
| EV-SCOPE.declaration | Phiếu SCOPE / ca, phía cấp, bản và mục declaration / hiệu lực theo T | FM-A-18 |
| EV-REVIEW.observation | Phiếu REVIEW / ca, phía cấp, bản và mục observation / hiệu lực theo T | FM-A-19 |

Mỗi dòng trong các bảng A–E ghi một producer và đúng một target. Trong cột input, mỗi phần tử phân tách bởi dấu phẩy tạo một cạnh có khóa (FM, thứ tự từ 1). Giữ bội số. Ngoài 27 locator trên, input là FLD có producer trong cùng sổ. Đường ngược từ cột đích về raw/evidence đi qua khóa và selector §§9, 11, 23. Nhóm được ghi bằng số, ví dụ 2/4 nghĩa là G02 và G04.

Với từng FLD, cột đích tra ngược §11 theo TableID.column để lấy type, NULL, PK, U và FK, rồi tra CK theo ID bảng ở §18. Vị trí raw thừa hưởng 08→43→07→01. Evidence dùng 09–13, 17/42 và usage 34. Tất cả phép suy dẫn giữ K,s và rule, map, config của 14. Derived chỉ có giá trị khi thỏa điều kiện, có state và locator tương ứng. Đầu ra trực tiếp R/E/T/B theo DD 208–211. Dấu — chỉ vai trò trung gian. DD và FM kèm số là dòng nguồn. Mã BDR/DQ viết gọn theo tiêu đề bảng FM.

### 22.3. A · Nhận diện, nguồn và membership

| Producer → target | G | Đích chính và vai trò | Đầu ra trực tiếp | Locator | Input theo thứ tự |
| --- | --- | --- | --- | --- | --- |
| FM-A-01 → FLD-I-001 | 2 | 08.literal | — | FM 125 · DD 31 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 |
| FM-A-02 → FLD-I-002 | 2 | 08.literal | — | FM 126 · DD 32 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 |
| FM-A-03 → FLD-P-001 | 2 | 08.literal | — | FM 127 · DD 42 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 |
| FM-A-04 → FLD-P-002 | 2 | 08.literal | — | FM 128 · DD 43 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 |
| FM-A-05 → FLD-SRC-001 | 1/2 | 03.x, 04.d, 07.r, 44.r | T | FM 129 · DD 53 | SRC-EXPORT.label |
| FM-A-06 → FLD-SRC-002 | 1/2 | 08.locator, 43.j | T | FM 130 · DD 54 | FLD-SRC-001, SRC-EXPORT.position |
| FM-A-07 → FLD-SRC-003 | 1/2 | 01.bytes, 08.v | T | FM 131 · DD 55 | FLD-SRC-002, SRC-EXPORT.record |
| FM-A-08 → FLD-EV-001 | 6 | 10.ev, 11.ei, 12.c | ET | FM 132 · DD 65 | EV-DOC.locator |
| FM-A-09 → FLD-EV-002 | 6 | 12.c, 34.input_attr (H) | T | FM 133 · DD 66 | FLD-EV-001, EV-H.system_scope |
| FM-A-10 → FLD-EV-003 | 3/6 | 12.c, 34.input_attr (L/G) | T | FM 134 · DD 67 | FLD-EV-001, EV-L.original_occurrences |
| FM-A-11 → FLD-EV-004 | 3/6 | 12.c, 34.input_attr (X) | T | FM 135 · DD 68 | FLD-EV-001, EV-X.event_finding |
| FM-A-12 → FLD-EV-005 | 6/7 | 12.c, 34.input_attr (M) | T | FM 136 · DD 69 | FLD-EV-001, EV-M.semantics |
| FM-A-13 → FLD-EV-006 | 6/7 | 12.c, 28.f, 34.input_attr (F) | T | FM 137 · DD 70 | FLD-EV-001, EV-F.item_amount |
| FM-A-14 → FLD-EV-007 | 6/7 | 12.c, 28.f, 34.input_attr (J) | T | FM 138 · DD 71 | FLD-EV-001, EV-J.item_signed |
| FM-A-15 → FLD-EV-008 | 6 | 12.c, 17.c, 34.input_attr (S-I) | T | FM 139 · DD 72 | FLD-EV-001, EV-SI.meaning_validity |
| FM-A-16 → FLD-EV-009 | 6 | 12.c, 17.c, 34.input_attr (S-P) | T | FM 140 · DD 73 | FLD-EV-001, EV-SP.meaning_validity |
| FM-A-17 → FLD-EV-010 | 6 | 12.c, 17.c, 34.input_attr (B) | T | FM 141 · DD 74 | FLD-EV-001, EV-B.event_at_T |
| FM-A-18 → FLD-EV-011 | 6/12 | 02.p, 40.expectation, 12.c | T | FM 142 · DD 75 | FLD-EV-001, EV-SCOPE.declaration |
| FM-A-19 → FLD-EV-012 | 6 | 12.c, 41.n | — | FM 143 · DD 76 | FLD-EV-001, EV-REVIEW.observation |
| FM-A-20 → FLD-A-001 | 8/12 | 02.p, 02.scope_root, 15.slot | B | FM 144 · DD 82 | FLD-EV-011, FLD-SRC-001 |
| FM-A-21 → FLD-A-002 | 8/12 | 20.s, 14.m, 18.g | RET | FM 145 · DD 83 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| FM-A-22 → FLD-A-003 | 3/4 | 25.identity_state | T | FM 146 · DD 89 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 |
| FM-A-23 → FLD-A-004 | 3/4 | 25.o, 21.o | T | FM 147 · DD 90 | FLD-A-003, FLD-EV-003, FLD-SRC-003 |
| FM-A-24 → FLD-A-005 | 3/4 | 25.duplicate_state, 12.c, 34.state, 35.issue | T | FM 148 · DD 91 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 |
| FM-A-25 → FLD-A-006 | 3/4 | 25.integrity_state | T | FM 149 · DD 92 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 |
| FM-A-26 → FLD-A-007 | 4 | 24.k, 25.k | T | FM 150 · DD 98 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 |
| FM-A-27 → FLD-A-008 | 2/4/5 | 25.k, 45.disposition | T | FM 151 · DD 99 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 |
| FM-A-28 → FLD-A-009 | 5 | 23.kind, 24.u, 22.z | RET | FM 152 · DD 105 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 |
| FM-A-29 → FLD-A-010 | 5/12 | 23.scope_state | R | FM 153 · DD 106 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 |
| FM-A-30 → FLD-A-011 | 5 | 23.limit_note, 15.slot, 26.state | RE | FM 154 · DD 107 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 |
| FM-A-31 → FLD-A-012 | 2/4 | 45.disposition, 25.k, 08.v, 43.j, 44.j | ET | FM 155 · DD 202 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 |

**Điều kiện sử dụng và kiểm tra ngược · A**

| FLD · tên | Loại · grain và cardinality | Phép sinh | Thiếu, sai hoặc tranh chấp | BR · DEC · DT, BDR / DQ | Case, consumer và owner |
| --- | --- | --- | --- | --- | --- |
| FLD-I-001 · Mã giao dịch nguồn I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · lưu trạng thái ô ở mọi occurrence. Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A-03 · 001/002/003/005/010 · — (đầu vào trước DT) · 01 / 04/11 | A13 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-I-002 · Mã tham chiếu I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · có giá trị mới xét ghép. Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | A-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 03 / 05/11 | A13 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-P-001 · Mã giao dịch nguồn P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · lưu trạng thái ô ở mọi occurrence. Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A-03 · 001/002/003/005/010 · — (đầu vào trước DT) · 01 / 04/11 | A13 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-P-002 · Mã tham chiếu P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · có giá trị mới xét ghép. Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự | Thiếu mã giữ dòng · mã bằng nhau còn cần H và hết cạnh tranh | A-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 03 / 05/11 | A13 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-SRC-001 · Bản xuất | raw trực tiếp · vị trí nguồn hoặc khai báo → mỗi phía × bản xuất/lần nhận · 1:1 | Mỗi lần nhận. Đọc phía, tên/bản và lần xuất hiện đúng khai báo · giữ riêng các lần nhận | Thiếu version giữ bản riêng, chưa hợp nhất | A-03/A-05 · 001/006 · — (đầu vào trước DT) · 01/02 / 04/10 | F10 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FLD-SRC-002 · Vị trí gốc | raw trực tiếp, nhiều input · mỗi phía × bản xuất/lần nhận + vị trí nguồn hoặc khai báo → bản xuất × vị trí logic · 1:1 mỗi vị trí | Mỗi occurrence hoặc vùng lỗi chưa tách được. Đọc số bản ghi gốc (header=1) và dòng đầu/cuối đối với ô nhiều dòng · tái sắp xếp giữ locator | Giữ vùng raw chưa diễn giải, tạm dừng phần không xác định | A-03/D-05 · 001/006 · — (đầu vào trước DT) · 01/02 / 02/11 | F20 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FLD-SRC-003 · Nội dung nguyên văn | raw trực tiếp, nhiều input · bản xuất × vị trí logic + vị trí nguồn hoặc khai báo → bản xuất × vị trí/vùng raw · 1:1 mỗi vị trí | Mọi vị trí nhận được. Dẫn đúng bản, vị trí và nội dung kể cả record thừa/thiếu cột, quote hỏng · giữ nội dung để kiểm nguyên vẹn | Dấu vết lỗi giữ riêng, chưa tự điền hoặc sửa | A-05 · 001/006 · — (đầu vào trước DT) · 02/13 / 02/04/11 | F11 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FLD-EV-001 · Dẫn chiếu chứng từ | evidence theo hiệu lực · mục phiếu → bản phiếu × mục xác nhận · 1 mục nguồn:1 mục chứng từ · 1:1 mỗi bản/mục khi dùng | Mỗi phiếu đã nhận. Đọc danh tính phiếu và người xác nhận · giữ mọi bản, kể cả bản mâu thuẫn | Chưa rõ hiệu lực — giữ phiếu, không tự lấy bản mới nhất | D-02 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 13 / 07/10/11 | F06 · T/R/E/B · Người xác nhận của phiếu · BA rà hiệu lực / 01–03/07/08/10–13 |
| FLD-EV-002 · Hệ mã chung | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục phiếu H × phạm vi · 1 mục nguồn:1 mục chứng từ · 1:n ứng viên trong phạm vi khi dùng | Khi so reference. Lấy hệ mã và phạm vi H có hiệu lực cho hai phía | Thiếu H giữ dòng/nhóm mở | A-01 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 03 / 05/07 | A13 · T/R/E/B · Hai chủ nguồn I/P / 01–03/07/08/10–13 |
| FLD-EV-003 · Nhận diện gốc và lần xuất | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục L × gốc/lần xuất được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n lần xuất khi dùng | Khi chứng minh cùng gốc/gộp. Lấy đúng đối tượng G và lời xác nhận của L · đối chiếu riêng nội dung các bản | Thiếu L giữ nghi vấn · raw đổi không được gộp | A-03/A-05 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 02/12/13 / 03/04 | F10 · T/R/E/B · Chủ phía xuất / 01–03/07/08/10–13 |
| FLD-EV-004 · Chứng cứ sự kiện lặp | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục X × sự kiện được dẫn · 1 mục nguồn:1 mục chứng từ · 1:n ghi nhận khi dùng | Khi phân biệt lặp. Đọc X chỉ đúng sự kiện độc lập hoặc ghi thừa | Chưa rõ giữ ứng viên riêng | A-04 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 04/12 / 03/04 | F12 · T/R/E/B · Chủ nguồn sự kiện / 01–03/07/08/10–13 |
| FLD-EV-005 · Ngữ nghĩa phép so | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục M × đối tượng/phép so · 1 mục nguồn:1 mục chứng từ · 1:n mục/phép so khi dùng | Khi dùng một phép so phụ thuộc M. Ghi đúng phạm vi từng thuộc tính được M xác nhận cho I/P và giao dịch | Không suy từ tên nguồn, giữ phần chưa rõ | B-01/C-02 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 04/05/08/13 / 06/07/08 | F02/C05 · T/R/E/B · Chủ nguồn xác nhận phép so / 01–03/07/08/10–13 |
| FLD-EV-006 · Xác nhận phí | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục F × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng | Khi cần phí làm cầu nối. Đọc đúng từng phiếu phí theo khoản tại T | Tranh chấp giữ mọi phiếu, rút khoản phụ thuộc | B-04 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 06/13 / 03/04/07 | B21 · T/R/E/B · Chủ nguồn phí / 01–03/07/08/10–13 |
| FLD-EV-007 · Xác nhận điều chỉnh | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục J × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ · n:1 khoản khi đủ căn cứ khi dùng | Khi cần J làm cầu nối. Đọc tác động tăng/giảm net theo chứng từ J | Thiếu khác J0 có xác nhận | B-04 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 07/13 / 03/07 | F02 · T/R/E/B · Chủ nguồn điều chỉnh / 01–03/07/08/10–13 |
| FLD-EV-008 · Nghĩa trạng thái I | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → S-I × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence I khi dùng | Khi ánh xạ trạng thái I. Đọc S-I cho đúng nguồn nội bộ | Thiếu/xung đột → UNKNOWN | D-01 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 09/13 / 06/07 | D59 · T/R/E/B · Chủ nguồn I / 01–03/07/08/10–13 |
| FLD-EV-009 · Nghĩa trạng thái P | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → S-P × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ · 1:n occurrence P khi dùng | Khi ánh xạ trạng thái P. Đọc S-P cho đúng nguồn đối tác | Thiếu/xung đột → UNKNOWN | D-01 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 09/13 / 06/07 | D59 · T/R/E/B · Chủ nguồn P / 01–03/07/08/10–13 |
| FLD-EV-010 · Chứng cứ về trạng thái tại T | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → phiếu B × sự kiện/cặp tại T · 1 mục nguồn:1 mục chứng từ · n:1 cặp/T khi dùng | Khi nhánh trạng thái cần xác nhận bổ sung. Đọc chứng cứ xác nhận hai nghĩa không tương thích cho chính sự kiện tại T | Hai nhãn khác chữ chưa đủ kết luận S_DIFF | D-01/D-02 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 09/13 / 03/07 | D59 · T/R/E/B · Người xác nhận nghiệp vụ của ca / 01–03/07/08/10–13 |
| FLD-EV-011 · Khai báo phạm vi và chốt | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → bản khai × đối tượng/phạm vi · 1 mục nguồn:1 mục chứng từ · n:1 scope/bản khi dùng | Mọi báo cáo/lần đánh giá. Đọc từng xác nhận thực có về phạm vi, độ đủ, kỳ và bản chốt/cập nhật | Thiếu nguồn chỉ báo phần nhận · thiếu kỳ giữ chưa phân kỳ | E-06 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 10/17 / 01/09/10 | F23/F19 · T/R/E/B · Chủ nguồn và BA / 01–03/07/08/10–13 |
| FLD-EV-012 · Ghi nhận của người rà | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục phiếu rà × đơn vị · 1 mục nguồn:1 mục chứng từ · n:1 đơn vị/lần rà khi dùng | Khi có việc cần rà. Giữ quan sát nghiệp vụ và câu hỏi theo phiếu rà | Chưa có kết quả xử lý thì giữ mở | D-05 · 001/002/004/005/006/010 · — (đầu vào trước DT) · 13/16 / 11 | D57 · T/R/E/B · Chuyên viên rà / 01–03/07/08/10–13 |
| FLD-A-001 · Phạm vi rà | derived có điều kiện, nhiều input · bản khai × đối tượng/phạm vi + mỗi phía × bản xuất/lần nhận → phạm vi × bản đánh giá tại T · n:1 | Mỗi lần rà. Lập biên rà và liệt kê nguồn dự kiến/đã nhận, kỳ trống chỉ khi có chứng cứ | Thiếu nguồn chặn số toàn kỳ, giữ phạm vi quan sát | E-06 · 001/007/010 · 01/02 khi xét phạm vi · 10/17 / 01/09 | F23 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FLD-A-002 · Bản đánh giá | derived có điều kiện, nhiều input · phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận + mỗi phía × bản xuất/lần nhận + phạm vi × kỳ khai báo + lần rà × mốc chốt + lần rà × version + phạm vi × version → phạm vi × bản đánh giá tại T · n:1 mỗi lần đánh giá | Mọi đơn vị và phép tính. Cố định dữ kiện hiệu lực tại T · dẫn bản trước và bằng chứng mới khi có | Giữ từng bản nếu không chứng minh được quan hệ thành viên | E-06/D-05 · 001/007/010 · 01/02 khi xét phạm vi · 14/17 / 07/10 | F19 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FLD-A-003 · Tình trạng danh tính gốc | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + bản xuất × vị trí của I + bản xuất × vị trí của P + mục L × gốc/lần xuất được dẫn + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T → occurrence × snapshot · n:1 kết luận/vị trí | Mỗi occurrence được rà. Đánh giá L/G, chứng cứ sự kiện và raw tại T · hai xác nhận xung đột giữ tranh chấp | Thiếu gốc không tự loại ứng viên | A-03/A-05 · 002/006 · 04 nếu còn nghi · 01/02/12/13 / 03/04/07 | F11 · R/E/T/B · Chủ nguồn xác minh · nhân viên đối soát ghi / 08/11 |
| FLD-A-004 · Gốc được chứng minh | derived có điều kiện, nhiều input · occurrence × snapshot + mục L × gốc/lần xuất được dẫn + bản xuất × vị trí/vùng raw → mỗi occurrence tại snapshot · 0..1 gốc/occurrence | Khi identity đã xác minh. Chỉ dẫn gốc mà bằng chứng xác nhận ở T | Để trống liên kết xác nhận khi chưa rõ hoặc còn tranh chấp | A-03 · 002/006 · 04 nếu còn nghi · 01/12 / 04/11 | F11 · R/E/T/B · Chủ nguồn xác minh · nhân viên đối soát ghi / 08/11 |
| FLD-A-005 · Gốc nghi vấn và căn cứ | derived có điều kiện, nhiều input · occurrence × snapshot + mục L × gốc/lần xuất được dẫn + mục X × sự kiện được dẫn + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + bản xuất × vị trí/vùng raw → occurrence × snapshot · 0..n giả thuyết/occurrence | Khi danh tính còn mở/đổi. Lưu riêng tất cả giả thuyết/phiếu xung đột, so lần rà trước trong snapshot | Không có gốc giả định thì lưu câu hỏi, vị trí và thiếu gì | A-05 · 002/006 · 04 nếu còn nghi · 02/12/13 / 03/07/11 | F19 · R/E/T/B · Chủ nguồn xác minh · nhân viên đối soát ghi / 08/11 |
| FLD-A-006 · Tính nguyên vẹn | derived có điều kiện, nhiều input · mỗi occurrence tại snapshot + occurrence × snapshot + bản xuất × vị trí/vùng raw + mục L × gốc/lần xuất được dẫn + phạm vi × bản đánh giá tại T → các lần xuất đối chiếu theo gốc tại T · n:1 đánh giá theo nhóm gốc | Khi xét gộp. Đối chiếu toàn bộ nội dung nghiệp vụ các lần xuất và L · chỉ kết luận nguyên vẹn khi có xác nhận | Dù cùng gốc vẫn giữ các bản thay đổi hoặc chưa phân giải | A-03/A-05 · 002/006 · 04 nếu còn nghi · 02/12 / 03/04 | F11 · R/E/T/B · Chủ nguồn xác minh · nhân viên đối soát ghi / 08/11 |
| FLD-A-007 · Thành viên ứng viên | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + mỗi occurrence tại snapshot + occurrence × snapshot + các lần xuất đối chiếu theo gốc tại T + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T → ứng viên một phía trong scope/snapshot · n:1 hoặc 1:1 | Occurrence thuộc tập ứng viên. Chỉ gộp khi cùng gốc đã xác minh, nguyên vẹn và hết cạnh tranh về danh tính · nếu chưa rõ giữ ứng viên riêng | Ghi rõ căn cứ chưa gán cho phần còn lại · không gộp theo mã, tiền hay thứ tự | A-03/A-04/A-05 · 002/006/010 · 04/06 · 01/02/12 / 04/05/11 | F10/F11 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FLD-A-008 · Quy thuộc occurrence | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + ứng viên một phía trong scope/snapshot + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận → occurrence × snapshot · 1:0..1 tại T | Mọi occurrence kể cả chưa gán. Đối chiếu mọi occurrence với danh sách candidate trong cùng snapshot. Nhánh 0 lưu lỗi/phạm vi/chưa gán và evidence đã rà | Không rõ gốc vẫn giữ riêng nếu đã là ứng viên · thiếu lý do nhánh 0 là lỗi completeness | A-02/A-03/D-05 · 002/006/010 · 04/06 · 01/02/10/11 / 01/09/11 | F11/F17 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FLD-A-009 · Phân hoạch và loại đơn vị | derived có điều kiện, nhiều input · ứng viên một phía trong scope/snapshot + occurrence × snapshot + bản xuất × vị trí của I + bản xuất × vị trí của P + mục phiếu H × phạm vi + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi → đơn vị trong scope/snapshot · mỗi candidate → đúng 1 unit | Trong cùng phạm vi, T và version, nhận diện một unit bằng loại và tập thành viên phân biệt (phía I/P, Candidate). Với đối tượng phạm vi riêng, dẫn danh tính đối tượng trên chứng từ phạm vi và bản/vị trí nguồn. Mỗi Candidate thuộc đúng một unit · các tập thành viên rời nhau và hợp lại đủ tập Candidate của snapshot. Cặp = 1 I + 1 P khi H áp dụng, reference nguyên văn không rỗng khớp và đã hết cạnh tranh theo DEC-006. Nhóm = toàn bộ ≥2 Candidate còn cạnh tranh có căn cứ liên hệ, hợp các nhóm mở có chung thành viên và giữ phía của từng Candidate. Đơn lẻ = 1 I hoặc 1 P. Đối tượng phạm vi riêng = 1 đối tượng được đánh giá theo chứng từ, ghi mọi Candidate liên quan theo phía hoặc tập rỗng khi chưa xác lập Candidate. | Từ từng thành viên tra FLD-A-007 để lấy đủ occurrence cùng phía, đối kiểm chiều ngược bằng FLD-A-008. Theo từng locator về bản xuất, vị trí và raw nguyên văn (FLD-SRC-001/FLD-SRC-002/FLD-SRC-003). Với đối tượng riêng, theo chứng từ về mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán. Thiếu H không tự nối. Khi thay đổi chứng cứ, lập lại membership cho snapshot mới và giữ bản cũ. | A-01/A-02/D-05/E-01 · 001/002/006/010 · 01/02/04/06 · 03/10/11/15 / 05/09/11 | A13/F09/F10/F11/F19 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FLD-A-010 · Tư cách phạm vi | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + bản khai × đối tượng/phạm vi + phạm vi × bản đánh giá tại T → đơn vị trong scope/snapshot · 1:1 | Mọi đối tượng trong phạm vi rà. Đối chiếu chứng từ cho đối tượng ở T · Q vẫn thuộc Ω, O cần chứng minh | Chưa rõ vào Q, tiếp tục quan sát độc lập | D-03/E-01 · 001/002/006/010 · 01/02/04/06 · 10/15 / 09 | F17 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FLD-A-011 · Phía thiếu và giới hạn rà | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + bản xuất × vị trí của I + bản xuất × vị trí của P + mục phiếu H × phạm vi + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi → đơn vị trong scope/snapshot · 0..1 mô tả/phía thiếu | Khi chỉ thấy một phía. Đối chiếu thành viên với H, khai báo phạm vi và độ đủ · phân biệt thiếu ghi nhận và thiếu cả nguồn | Chưa đủ dữ liệu chỉ mô tả đã quan sát, chưa quy nguyên nhân | A-02/D-05 · 001/002/006/010 · 01/02/04/06 · 03/10/11 / 01/09/11 | F08 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FLD-A-012 · Sổ rà raw và nhánh chưa gán | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + bản xuất × vị trí logic + mỗi phía × bản xuất/lần nhận + occurrence × snapshot + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận → vị trí raw nhận × snapshot · 1:1/vị trí nhận | Mọi export, kể cả lỗi hoặc còn tranh chấp. Phân hoạch toàn bộ raw nhận — đã gán đúng một candidate hoặc chưa gán với lý do (ranh giới lỗi, ngoài tập ứng viên có chứng từ, đang chờ quyết định gán). Vùng chưa tách được giữ tọa độ riêng · không đoán số occurrence | Thiếu lý do/vị trí → finding DQ-11. Chuyển rà phần nguồn · chưa xác nhận độ đủ hoặc KPI toàn kỳ bị ảnh hưởng | D-05/E-06 · 001/006/010 · — · 01/02/11/14/17 / 01/09/11 | F11/F23 · T/E/B · R nếu đã có unit · Chủ nguồn và nhân viên đối soát / 07/08/11 |

### 22.4. B · Tiền, khoản và cầu nối

| Producer → target | G | Đích chính và vai trò | Đầu ra trực tiếp | Locator | Input theo thứ tự |
| --- | --- | --- | --- | --- | --- |
| FM-B-01 → FLD-I-003 | 2 | 08.literal amount I | — | FM 161 · DD 33 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 |
| FM-B-02 → FLD-I-004 | 2 | 08.literal currency I | — | FM 162 · DD 34 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 |
| FM-B-03 → FLD-P-003 | 2 | 08.literal amount P | — | FM 163 · DD 44 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 |
| FM-B-04 → FLD-P-004 | 2 | 08.literal currency P | — | FM 164 · DD 45 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 |
| FM-B-05 → FLD-B-001 | 2 | 25.amount, 25.money_state | — | FM 165 · DD 113 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 |
| FM-B-06 → FLD-B-002 | 2 | 25.basis, 25.currency, 25.direction | — | FM 166 · DD 114 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 |
| FM-B-07 → FLD-B-003 | 7 | 28.money, 28.f, 34.input_attr (F) | — | FM 167 · DD 120 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 |
| FM-B-08 → FLD-B-004 | 7 | 28.money, 26.result, 34.input_attr (J hoặc J0) | — | FM 168 · DD 121 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 |
| FM-B-09 → FLD-B-005 | 9 | 27.money signed_delta | R | FM 169 · DD 127 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 |
| FM-B-10 → FLD-B-006 | 9 | 27.money abs_delta | R | FM 170 · DD 128 | FLD-B-005 |
| FM-B-11 → FLD-B-007 | 7/9 | 27.money gross | R | FM 171 · DD 129 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 |
| FM-B-12 → FLD-B-008 | 7/9 | 27.money actual_net | R | FM 172 · DD 130 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 |
| FM-B-13 → FLD-B-009 | 7/9 | 27.money expected_net | R | FM 173 · DD 131 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 |
| FM-B-14 → FLD-B-010 | 7/9 | 27.money residual | R | FM 174 · DD 132 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 |
| FM-B-15 → FLD-B-011 | 7/9 | 27.money abs_residual | — | FM 175 · DD 133 | FLD-B-010 |
| FM-B-16 → FLD-B-012 | 7/9 | 26.result, 27.explanation | R | FM 176 · DD 134 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 |

**Điều kiện sử dụng và kiểm tra ngược · B**

| FLD · tên | Loại · grain và cardinality | Phép sinh | Thiếu, sai hoặc tranh chấp | BR · DEC · DT, BDR / DQ | Case, consumer và owner |
| --- | --- | --- | --- | --- | --- |
| FLD-I-003 · Số tiền raw I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · cần cho tiền quan sát. Đọc token tiền từ đúng dòng · giữ cả token sai | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | B-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 05 / 02/06 | F02 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-I-004 · Tiền tệ raw I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · cần để so/cộng tiền. Giữ nguyên ký hiệu tiền tệ của số tiền | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | B-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 05 / 02/06 | F01 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-P-003 · Số tiền raw P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · cần cho tiền quan sát. Đọc token tiền từ đúng dòng · giữ cả token sai | Giữ trống hoặc lỗi tại vị trí · chưa tính đại lượng phụ thuộc | B-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 05 / 02/06 | F20 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-P-004 · Tiền tệ raw P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · cần để so/cộng tiền. Giữ nguyên ký hiệu tiền tệ của số tiền | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | B-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 05 / 02/06 | F01 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-B-001 · Tiền VND hợp lệ từng phía | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so + bản xuất × vị trí logic + phạm vi × bản đánh giá tại T → occurrence mỗi phía tại T · 1:0..1 từng occurrence | Mỗi raw amount trong miền tiền VND. Diễn giải nguyên văn theo đơn vị, tiền tệ, chiều. Chỉ công nhận số đúng ngữ nghĩa · không làm tròn raw sai | Trống là thiếu · 1O là sai, USD ngoài miền VND · lưu từng raw | B-01/E-04 · 003/004/007 · 03/04/05/06 · 05 / 02/06 | F01/F20 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FLD-B-002 · Cơ sở tiền và chiều | derived có điều kiện, nhiều input · mục M × đối tượng/phép so + bản xuất × vị trí của I + bản xuất × vị trí của P + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → phía × ghi nhận/giao dịch tại T · n:1/phía, giao dịch | Khi so/cộng giá trị tiền. Gắn nội dung M vào đúng phía, giao dịch và T | Cơ sở chưa rõ là thiếu · khác cơ sở đã chứng minh tách miền trực tiếp | B-01 · 003/004/007 · 03/04/05/06 · 04/05 / 03/06/07 | F02 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FLD-B-003 · Phí xác nhận | derived có điều kiện, nhiều input · mục F × khoản được xác nhận + mục M × đối tượng/phép so + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + phía × ghi nhận/giao dịch tại T + đơn vị trong scope/snapshot → khoản của giao dịch tại T · n phiếu:1 khoản | Khi có khoản phí xác nhận hoặc chứng cứ phí bằng 0. Tập hợp F của đúng khoản/sự kiện, loại dẫn chiếu lặp khỏi phép cộng, giữ tất cả phiếu | Mâu thuẫn rút khoản phụ thuộc, cộng phần độc lập đủ chứng từ | B-04/E-04 · 004/007 · 03/04/05 · 05/06/13 / 03/04/07 | B21 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FLD-B-004 · Điều chỉnh xác nhận | derived có điều kiện, nhiều input · mục J × khoản được xác nhận + mục M × đối tượng/phép so + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + phía × ghi nhận/giao dịch tại T + đơn vị trong scope/snapshot → khoản của giao dịch tại T · n phiếu:1 khoản | Khi có điều chỉnh hoặc xác nhận J0. Áp dấu tác động net được J/M xác nhận · giữ danh tính khoản khi cộng | J thiếu không phải J0 · tranh chấp giữ mọi bản | B-04/E-04 · 004/007 · 03/04/05 · 07/13 / 03/04/07 | F02/B26 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FLD-B-005 · Chênh tiền có dấu | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + phạm vi × bản đánh giá tại T → cặp trong snapshot · 2 phía:1 Δ | Có cặp, cùng sự kiện, cơ sở, đơn vị/chiều, tiền tệ và hai số hợp lệ. Δ = VND I − VND P · giữ dấu, chỉ đạt so trực tiếp khi Δ=0 | Không cặp/đã rõ khác cơ sở → ngoài · chưa rõ hoặc raw sai → thiếu phép so | B-01/B-02/B-03 · 002/003/004/007 · 03/04/05/06 · 04/05/11/14 / 02/06 | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-006 · Độ lớn chênh tiền | derived có điều kiện · cặp trong snapshot → cặp trong snapshot · 1:1 | Δ xác định. Giá trị tuyệt đối của Δ trên đúng cặp | Kế thừa lý do Δ chưa xác định | B-02 · 002/003/004/007 · 03/04/05/06 · 05 / 06 | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-007 · Gross của cầu nối | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + mục M × đối tượng/phép so → cặp trong snapshot · n:1 | Áp dụng cầu nối. Chọn giá trị gross xác nhận đúng cặp/mô hình thu | Thiếu hoặc tranh chấp cơ sở thì chưa dùng | B-04 · 002/003/004/007 · 03/04/05/06 · 05/13 / 06/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-008 · Actual Net | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + mục M × đối tượng/phép so → cặp trong snapshot · n:1 | Áp dụng cầu nối. Chọn số net thực ghi tại phía P theo M trong demo | Không dùng khoảng cách nguồn làm phí | B-04 · 002/003/004/007 · 03/04/05/06 · 05/13 / 06/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-009 · Expected Net | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + cặp trong snapshot + khoản của giao dịch tại T + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T → cặp trong snapshot · n khoản:1 cặp | Mô hình hợp lệ, đủ các khoản kể cả zero có chứng cứ. Gross − tổng phí đúng khoản + tổng J có dấu trong cặp | Chưa biết số hoặc giá trị khoản → chưa xác định | B-04/B-05 · 002/003/004/007 · 03/04/05/06 · 05/06/07/13 / 01/04/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-010 · Residual | derived có điều kiện, nhiều input · cặp trong snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → cặp trong snapshot · 1:1/cặp | Cầu nối và hai số đủ căn cứ. r = Expected Net − Actual Net tại cùng cặp/bản | Rút khi tranh chấp phụ thuộc, giữ đại lượng độc lập | B-04/B-05 · 002/003/004/007 · 03/04/05/06 · 05/06/07/13 / 01/03 | F02/F06 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-011 · Độ lớn residual | derived có điều kiện · cặp trong snapshot → cặp trong snapshot · 1:1 | r xác định. Lấy độ lớn r theo cặp | Kế thừa thiếu/ngoài của r | E-04 · 002/003/004/007 · 03/04/05/06 · 18 / 06 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FLD-B-012 · Mức giải thích | derived có điều kiện, nhiều input · mục M × đối tượng/phép so + mục F × khoản được xác nhận + mục J × khoản được xác nhận + khoản của giao dịch tại T + cặp trong snapshot + phía × ghi nhận/giao dịch tại T + bản phiếu × mục xác nhận → cặp trong snapshot · n:1 | Khi đánh giá Amount & Fees của cầu nối. Theo BR-B-05 — hồ sơ đủ và r=0 · giải thích được phần có chứng từ còn dư · hồ sơ đủ nhưng không giải thích · hoặc thiếu/mâu thuẫn | Thiếu chứng từ giữ INSUFFICIENT_EVIDENCE dù một giả thiết ra 0 | B-05 · 002/003/004/007 · 03/04/05/06 · 06/07/13/14 / 01/03/07 | F02/B26 · R/E/T/B · Nhân viên đối soát / 08/12 |

### 22.5. C · Thời gian

| Producer → target | G | Đích chính và vai trò | Đầu ra trực tiếp | Locator | Input theo thứ tự |
| --- | --- | --- | --- | --- | --- |
| FM-C-01 → FLD-I-006 | 2 | 08.literal time I | — | FM 182 · DD 36 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 |
| FM-C-02 → FLD-P-006 | 2 | 08.literal time P | — | FM 183 · DD 47 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 |
| FM-C-03 → FLD-C-001 | 2 | 25.instant, 25.event, 25.zone, 25.offset_literal, 25.precision_literal, 25.time_state | — | FM 184 · DD 140 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 |
| FM-C-04 → FLD-C-002 | 2 | 25.business_date | — | FM 185 · DD 141 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 |
| FM-C-05 → FLD-C-003 | 9 | 27.elapsed signed/absolute | R | FM 186 · DD 147 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 |
| FM-C-06 → FLD-C-004 | 9 | 26.result, 27.state | R | FM 187 · DD 148 | FLD-C-003, FLD-C-001, FLD-A-009 |

**Điều kiện sử dụng và kiểm tra ngược · C**

| FLD · tên | Loại · grain và cardinality | Phép sinh | Thiếu, sai hoặc tranh chấp | BR · DEC · DT, BDR / DQ | Case, consumer và owner |
| --- | --- | --- | --- | --- | --- |
| FLD-I-006 · Mốc giờ raw I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · cần cho Timing. Giữ biểu diễn mốc, offset và precision như nguồn khai | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C-02 · 001/002/003/005/010 · — (đầu vào trước DT) · 08 / 02/08 | C05 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-P-006 · Mốc giờ raw P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · cần cho Timing. Giữ biểu diễn mốc, offset và precision như nguồn khai | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C-02 · 001/002/003/005/010 · — (đầu vào trước DT) · 08 / 02/08 | C05 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-C-001 · Mốc so được, offset và độ chính xác | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so + bản xuất × vị trí logic + phạm vi × bản đánh giá tại T → mốc của một phía ở T · 1:0..1/mốc | Khi diễn giải mốc đã nhận. Giữ raw hai nguồn riêng · đặt từng mốc lên trục thời gian theo offset raw hoặc quy ước nguồn có chứng cứ, kiểm loại sự kiện và precision | Thiếu zone/sai lịch/khác sự kiện thì giữ raw và lý do, không điền giờ | C-01/C-02 · 005 · 03/04/06 · 04/08/13 / 02/06/08 | C05 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FLD-C-002 · Ngày nghiệp vụ từng phía | derived có điều kiện, nhiều input · mốc của một phía ở T + bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so → mốc của một phía ở T · 1:1/mốc | Khi mốc đủ căn cứ xác định ngày. Rút ngày tại UTC+7 từ mốc đã diễn giải đúng phía · giữ cả hai ngày | Chưa rõ thì giữ ngày nguồn quan sát · không tự xếp kỳ C | C-04 · 005 · 03/04/06 · 08/17 / 08 | F18 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FLD-C-003 · Chênh thời gian | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + mốc của một phía ở T + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T → cặp × snapshot · 2 mốc:1 | Cặp được liên kết, cùng thanh toán, đủ zone và precision để xét biên. T_P − T_I trên cùng trục · giữ hướng sớm/muộn | Ngoài miền khi chưa có cặp · thiếu căn cứ giữ mở | C-01/C-02/C-03 · 002/005/007 · 03/04/06 · 04/08/11/14 / 06/08 | C07 · R/E/T/B · Nhân viên đối soát / 13 |
| FLD-C-004 · Đánh giá ngưỡng giờ | derived có điều kiện, nhiều input · cặp × snapshot + mốc của một phía ở T + đơn vị trong scope/snapshot → cặp × snapshot · 1:1 | Cặp cần đánh giá Timing. So độ lớn Δt ≤172800 giây liên tục ở cả hai dấu | Thiếu không gắn T_OUT · độ lớn >172800 mới ngoài | C-03 · 002/005/007 · 03/04/06 · 08/14 / 08 | C25 · R/E/T/B · Nhân viên đối soát / 13 |

### 22.6. D · Trạng thái và kết luận

| Producer → target | G | Đích chính và vai trò | Đầu ra trực tiếp | Locator | Input theo thứ tự |
| --- | --- | --- | --- | --- | --- |
| FM-D-01 → FLD-I-005 | 2 | 08.literal status I | — | FM 193 · DD 35 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 |
| FM-D-02 → FLD-P-005 | 2 | 08.literal status P | — | FM 194 · DD 46 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 |
| FM-D-03 → FLD-D-001 | 9 | 25.status_norm, 25.status_map, 25.status_state | R | FM 195 · DD 154 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 |
| FM-D-04 → FLD-D-002 | 5/9 | 26.result, 34.target_attr | RT | FM 196 · DD 155 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 |
| FM-D-05 → FLD-D-003 | 5/9 | 29.dt, 29.step | RT | FM 197 · DD 156 | FLD-D-002, FLD-A-010, FLD-A-002 |
| FM-D-06 → FLD-D-004 | 5/9 | 29.outcome_code | R | FM 198 · DD 157 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 |
| FM-D-07 → FLD-D-005 | 5/9 | 29.basis, 34.target_attr | RET | FM 199 · DD 158 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 |
| FM-D-08 → FLD-D-006 | 9/10/11 | 31.l, 32.l | E | FM 200 · DD 164 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 |
| FM-D-09 → FLD-D-007 | 9/10/11 | 30.code, 30.certainty | E | FM 201 · DD 170 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 |
| FM-D-10 → FLD-D-008 | 10/11 | 30.role primary | E | FM 202 · DD 171 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 |
| FM-D-11 → FLD-D-009 | 10/11 | 30.role additional | E | FM 203 · DD 172 | FLD-D-007, FLD-D-008, FLD-D-006 |
| FM-D-12 → FLD-D-010 | 10 | 41.state, 41.question, 41.owner | E | FM 204 · DD 173 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 |

**Điều kiện sử dụng và kiểm tra ngược · D**

| FLD · tên | Loại · grain và cardinality | Phép sinh | Thiếu, sai hoặc tranh chấp | BR · DEC · DT, BDR / DQ | Case, consumer và owner |
| --- | --- | --- | --- | --- | --- |
| FLD-I-005 · Trạng thái raw I | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header · lưu cả ô rỗng. Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | D-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 09 / 06/07 | F01 · T · R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FLD-P-005 · Trạng thái raw P | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header · lưu cả ô rỗng. Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận | Giữ raw · không đủ điều kiện MAP-D thì UNKNOWN | D-01 · 001/002/003/005/010 · — (đầu vào trước DT) · 09 / 06/07 | F01 · T · R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FLD-D-001 · Mapping và nghĩa trạng thái từng phía | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + S-I × raw × sự kiện × version + S-P × raw × sự kiện × version + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T + bản xuất × vị trí logic + lần rà × mốc chốt + đơn vị trong scope/snapshot → phía × ghi nhận × T · n:1/phía/T | Khi diễn giải trạng thái. Áp bảng MAP-D đúng nguồn, raw, sự kiện và version chứa T · lưu Mapping ID và nghĩa từng phía | Thiếu điều kiện hoặc xung đột → UNKNOWN · raw refunded tự nó chưa chứng minh O | D-01 · 002/003/004/005/006/010 · 01–06 · 04/09/13 / 06/07 | D59 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FLD-D-002 · Bằng chứng và kết quả từng chiều | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + các lần xuất đối chiếu theo gốc tại T + mục X × sự kiện được dẫn + mục L × gốc/lần xuất được dẫn + occurrence × snapshot + phía × ghi nhận × T + S-I × raw × sự kiện × version + S-P × raw × sự kiện × version + phiếu B × sự kiện/cặp tại T + mục M × đối tượng/phép so + bản xuất × vị trí/vùng raw + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + cặp trong snapshot + khoản của giao dịch tại T + cặp × snapshot + mốc của một phía ở T + phạm vi × bản đánh giá tại T + bản phiếu × mục xác nhận + bản xuất × vị trí của I + bản xuất × vị trí của P → đơn vị × chiều × snapshot · n đầu vào → 1 đánh giá cho một chiều · 6 đánh giá phân biệt/đơn vị | Chọn dữ kiện cùng đơn vị, chiều và snapshot. Matching từ unit/phía thiếu, Duplicate từ X/L và tính nguyên vẹn, Source Status từ so sánh có hướng tại T với B khi cần, Amount từ raw/VND/Δ, Fees từ F/J/r và mức giải thích, Timing từ mốc/Δt. Xuất một đánh giá kèm căn cứ cho chiều đang xét. Kiểm đủ sáu chiều phân biệt trên mỗi đơn vị, kể cả chiều thiếu dữ kiện hoặc ngoài miền. | Chứng cứ tranh chấp chỉ rút phần phụ thuộc. NA cấp cặp vẫn giữ lỗi độc lập tại dòng | A-05/B-05/C-03/D-01/D-02 · 002/003/004/005/006/010 · 01–06 · 09/13/14/16 / 03/06/07/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FLD-D-003 · Nhánh DT áp dụng | derived có điều kiện, nhiều input · đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · n:1 | Gom đủ sáu đánh giá khác chiều của cùng một unit trong cùng snapshot trước khi chọn nhánh. Sau kiểm hiệu lực chọn theo bảy bước 02 O → 01 Q → 03 X độc lập → 01 khoảng trống → 04 U → 05 F → 06 S · hai nhánh thành công yêu cầu các chiều khác đạt | Thiếu/chưa có quy ước theo nhánh giữ mở · giữ nguyên dấu hiệu độc lập | D-03 · 002/003/004/005/006/010 · 01–06 · 09/10/14/15 / 03/09 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FLD-D-004 · Outcome | derived có điều kiện, nhiều input · đơn vị × snapshot (status riêng theo phía) + đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · 1 nhánh + 6 đánh giá/đơn vị → 1 giá trị | Đọc bước DT đã chọn trên bộ sáu đánh giá của cùng unit tại T để xuất đúng một outcome. | Giữ U/Q hoặc O theo DT · không suy từ primary | D-03 · 002/003/004/005/006/010 · 01–06 · 15 / 09/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FLD-D-005 · Basis của outcome | derived có điều kiện, nhiều input · đơn vị × snapshot (status riêng theo phía) + đơn vị × chiều × snapshot + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · 1 nhánh + 6 đánh giá/đơn vị → 1 giá trị | Dẫn từ outcome về đánh giá của chiều quyết định trong bộ sáu của chính unit và snapshot đó. Mỗi outcome. Truy đúng điều kiện quyết định tại T, giữ mọi chiều khác để rà | Thiếu dữ kiện là basis giữ mở khi DT yêu cầu | D-03/D-05 · 002/003/004/005/006/010 · 01–06 · 14/15 / 07/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FLD-D-006 · Vị trí phát sinh reason | derived có điều kiện, nhiều input · đơn vị × chiều × snapshot + bản xuất × vị trí/vùng raw + bản xuất × vị trí logic + bản phiếu × mục xác nhận + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + phạm vi × bản đánh giá tại T → đơn vị × mã × vị trí trong snapshot · n:1 từng vị trí phân biệt | Khi có mã đủ điều kiện. Áp điều kiện từng mã của danh mục D cho quan sát, giữ mọi vị trí phát sinh phân biệt và mức xác nhận tại T | Giữ câu hỏi và unit kể cả khi không có mã · lỗi dòng không chứng minh sai tiền cấp cặp | D-02/D-04/D-05 · 010/007 · 01–06 · 13/15/16 / 02/11 | F20 · R/E/T/B · Chuyên viên rà / 04–06/08 |
| FLD-D-007 · Mã và mức xác nhận | derived có điều kiện, nhiều input · đơn vị × mã × vị trí trong snapshot + đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × mã trong snapshot · n vị trí:1 mã/unit | Nhóm các vị trí đủ điều kiện theo đúng (đơn vị, mã, snapshot). Mỗi nhóm xuất một mã cùng bậc, mức xác nhận và tập vị trí/phiếu liên quan của mã. F20 cho một A_VALUE với hai vị trí P/7, P/8. | Không suy mã từ thiếu primary | D-02/D-04/E-03 · 010/007 · 01–06 · 14/15/16/18 / 11 | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FLD-D-008 · Primary Reason | derived có điều kiện, nhiều input · đơn vị × mã trong snapshot + đơn vị × mã × vị trí trong snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → mỗi đơn vị tại T · n:0..1/unit | Tập hợp các mã của cùng đơn vị và snapshot · khi có mã đủ điều kiện, chọn một primary theo bậc nhỏ nhất rồi thứ tự ASCII tăng khi cùng bậc. | 0 mã có thể hợp lệ · có mã mà thiếu primary là lỗi chi tiết cần rà | D-04/E-03 · 010/007 · 01–06 · 15/16/18 / 11 | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FLD-D-009 · Additional Reason | derived có điều kiện, nhiều input · đơn vị × mã trong snapshot + mỗi đơn vị tại T + đơn vị × mã × vị trí trong snapshot → mỗi đơn vị tại T · n mã → 1 tập mã bổ sung/đơn vị | Trên tập mã của chính đơn vị và snapshot, lấy các mã còn lại sau primary · giữ mức xác nhận và các vị trí tương ứng của từng mã. | Tập rỗng khi không có mã phụ · thiếu primary vẫn giữ tập quan sát | D-04 · 010/007 · 01–06 · 15/16 / 11 | F06 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FLD-D-010 · Tình trạng công việc và câu hỏi | derived có điều kiện, nhiều input · mục phiếu rà × đơn vị + đơn vị trong scope/snapshot + đơn vị × mã × vị trí trong snapshot + đơn vị × snapshot (status riêng theo phía) + occurrence × snapshot → phiếu rà × đơn vị tại T · n:1 phiếu/unit/lần | Khi có việc rà hoặc thiếu căn cứ. Dẫn về đúng đơn vị, phía thiếu, vị trí và lời ghi của chuyên viên · chỉ ghi đã giải quyết khi có căn cứ | Chưa có phiếu thì chờ rà · không tự gán người nhận, SLA hay xác nhận xử lý xong | D-05 · 010/007 · 01–06 · 13/15/16 / 11 | F20/D57 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |

### 22.7. E · Báo cáo và chỉ tiêu

| Producer → target | G | Đích chính và vai trò | Đầu ra trực tiếp | Locator | Input theo thứ tự |
| --- | --- | --- | --- | --- | --- |
| FM-E-01 → FLD-E-001 | 13 | 20.s, 36.kpi, 37.h, 38.n | B | FM 210 · DD 179 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| FM-E-02 → FLD-E-002 | 13/14 | 23.scope_state, 29.outcome_code, 36.population, 37.eligibility | EB | FM 211 · DD 180 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 |
| FM-E-03 → FLD-E-003 | 13/14 | 37.h, 38.n, 33.h | B | FM 212 · DD 187 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 |
| FM-E-04 → FLD-E-004 | 13/14 | 36.publication, 36.withholding | B | FM 213 · DD 188 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 |
| FM-E-05 → FLD-KPI-001 | 13/14 | 36.measure, 37.h phân bố | B | FM 214 · DD 219 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 |
| FM-E-06 → FLD-KPI-002 | 13/14 | 36.measure, 37.h direct A | B | FM 215 · DD 220 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FM-E-07 → FLD-KPI-003 | 13/14 | 36.measure, 37.h successful B | B | FM 216 · DD 221 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FM-E-08 → FLD-KPI-004 | 13/14 | 36.measure, 37.h resolved C | B | FM 217 · DD 222 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FM-E-09 → FLD-KPI-005 | 13/14 | 36.measure, 37.h exception | B | FM 218 · DD 223 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 |
| FM-E-10 → FLD-KPI-006 | 13/14 | 36.measure, 37.h inconclusive | B | FM 219 · DD 224 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FM-E-11 → FLD-KPI-007 | 10/11/13/14 | 36.measure, 37.h, 30.code, 32.l (P,A,V) | B | FM 220 · DD 225 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 |
| FM-E-12 → FLD-KPI-008 | 13/14 | 36.money, 37.money, 21.o, 25.amount | B | FM 221 · DD 226 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 |
| FM-E-13 → FLD-KPI-009 | 13/14 | 36.money, 37.money, 27.money | B | FM 222 · DD 227 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 |
| FM-E-14 → FLD-KPI-010 | 7/13/14 | 36.money, 37.money, 28.f, 34.target_attr | B | FM 223 · DD 228 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 |
| FM-E-15 → FLD-KPI-011 | 7/13/14 | 36.money, 37.money, 27.money, 28.f | B | FM 224 · DD 229 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 |
| FM-E-16 → FLD-KPI-012 | 13/14 | 36.elapsed, 37.elapsed, 27.elapsed | B | FM 225 · DD 230 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 |
| FM-E-17 → FLD-KPI-013 | 13/14 | 36.enough, 36.missing, 36.outside, 37.h, 38.n | B | FM 226 · DD 231 | FLD-E-003, FLD-E-004, FLD-E-001 |
| FM-E-18 → FLD-EV-013 | 6/8/12 | 02.period_c | B | FM 227 · DD 194 | FLD-EV-011 |
| FM-E-19 → FLD-EV-014 | 6/8/12 | 14.cutoff | B | FM 228 · DD 195 | FLD-EV-011 |
| FM-E-20 → FLD-EV-015 | 6/8/12 | 18.version_label, 18.previous_s | B | FM 229 · DD 196 | FLD-EV-011 |
| FM-E-21 → FLD-E-005 | 1/8/12/13 | 15.slot, 16.r, 40.expectation, 44.j, 36.enough | B | FM 230 · DD 181 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 |

**Điều kiện sử dụng và kiểm tra ngược · E**

| FLD · tên | Loại · grain và cardinality | Phép sinh | Thiếu, sai hoặc tranh chấp | BR · DEC · DT, BDR / DQ | Case, consumer và owner |
| --- | --- | --- | --- | --- | --- |
| FLD-E-001 · Bản báo cáo và thành viên | derived có điều kiện, nhiều input · phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + đơn vị trong scope/snapshot + mốc của một phía ở T + occurrence × snapshot + vị trí raw nhận × snapshot + phạm vi × kỳ khai báo + lần rà × mốc chốt + lần rà × version + phạm vi × version → kỳ C × phạm vi × version tại T · n:1/bản | Mỗi báo cáo. Cố định tập unit theo chứng cứ kỳ, scope và snapshot · giữ Q/O và danh sách chưa phân kỳ riêng · liên kết bản trước và lý do thay đổi | Nguồn thiếu chỉ báo phần nhận. Phạm vi chồng lấn chưa chứng minh thành viên/version thì giữ riêng | E-01/E-06 · 007/010 · 01–06 theo đơn vị · 10/14/15/17/18 / 01/09/10 | F19/F24 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FLD-E-002 · Quần thể rà và ngoại lệ xác nhận | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + đơn vị × snapshot (status riêng theo phía) + đơn vị trong scope/snapshot + mỗi đơn vị tại T → kỳ C × phạm vi × version tại T · n:2 tập/bản | Cùng bản/phạm vi. Confirmed Exceptions gồm X · Review Population gồm X và U trong I/Q · giữ đơn vị khi chưa có primary | Giữ đơn vị thiếu primary trong đúng quần thể và công bố hạn chế phân bố | E-02/E-03 · 007/010 · 01–06 theo đơn vị · 15/16/18 / 09/11 | E40 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FLD-E-003 · Đóng góp hoặc loại khỏi đại lượng | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + mỗi occurrence tại snapshot + các lần xuất đối chiếu theo gốc tại T + occurrence × snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + cặp trong snapshot + khoản của giao dịch tại T + cặp × snapshot + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + đơn vị × mã × vị trí trong snapshot + mỗi đơn vị tại T + đơn vị × mã trong snapshot + đơn vị × chiều × snapshot + bản phiếu × mục xác nhận + vị trí raw nhận × snapshot → bản × đại lượng × thành viên đúng grain · n:1 mỗi đối tượng/đại lượng | Mỗi đại lượng ở từng version. Chọn miền theo định nghĩa KPI, kiểm tư cách và grain trước khi cộng. Truy cả thành viên bị loại, raw và phiếu. Đếm tập vị trí, khoản hoặc unit đúng chỉ tiêu | Không suy số khoản thiếu từ số cặp thiếu · chưa xác minh tư cách chỉ ghi phần quan sát | E-01/E-03/E-04/E-05/E-07 · 007 · 01–06 theo đơn vị · 05/06/07/08/13/14/15/16/17/18 / 01/04/06/09/10/11 | F15/E40 · B/T · Người lập Summary / 07–10/12/13 |
| FLD-E-004 · Điều kiện công bố | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + kỳ C × phạm vi × version tại T + bản khai × đối tượng/phạm vi + phạm vi × bản đánh giá tại T + vị trí raw nhận × snapshot + phạm vi × version → bản × đại lượng · n:1/đại lượng | Mỗi đại lượng/bản. Xét nguồn nhận, kỳ, version, tập đủ/thiếu/ngoài và lý do theo đại lượng. Cất tử/mẫu chính xác, trình tỷ lệ đến hai chữ số · chặn hiển thị điểm giữa chưa chốt | Mẫu 0 chưa tính · có đối tượng nhưng toàn bộ thiếu thì tổng chưa xác định · tập áp dụng rỗng ghi tập rỗng, không mặc định 0 VND | E-06/E-07 · 007 · 01–06 theo đơn vị · 10/14/17/18 / 01/09/10/11 | E37/E43 · B/T · Người lập Summary / 07–10/12/13 |
| FLD-KPI-001 · KPI-01 Phân bố | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 phân bố | Cùng bản, tập unit rời nhau. Đếm Ω, I/Q/O, cặp/nhóm/đơn lẻ và mỗi outcome. NΩ=S+F+X+Uᵢ+Uq+O · Nᵢ=S+F+X+Uᵢ | Kỳ trống xác nhận đếm 0 · thiếu nguồn chỉ quan sát | E-01 · 007 · 01–06 theo thành viên · 10/11/15/17/18 / 09/10 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-002 · KPI-02 Direct Rate A — bổ sung | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Direct Rate A — bổ sung. Mẫu dương và cùng tập I. 100 × S/Nᵢ, chỉ S ở tử | Mẫu 0 không tính | E-02 · 007 · 01–06 theo thành viên · 15/18 / 09/10 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-003 · KPI-03 Successful Rate B — chính | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Successful Rate B — chính. Mẫu dương và cùng tập I. 100 × (S+F)/Nᵢ | Thiếu nguồn hoãn công bố toàn kỳ | E-02 · 007 · 01–06 theo thành viên · 15/18 / 01/09 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-004 · KPI-04 Resolved Rate C — chỉ dùng để so sánh | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Resolved Rate C — chỉ dùng để so sánh. Có tập xác định, mẫu dương. 100 × (S+F)/(S+F+X) · ghi tập loại U và O | Mẫu 0 chưa xác định | E-02 · 007 · 01–06 theo thành viên · 15/18 / 09 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-005 · KPI-05 Exception Rate — chính | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + kỳ C × phạm vi × version tại T + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Exception Rate — chính. Cùng tập I, mẫu dương. 100 × X/Nᵢ · nhiều reason vẫn một đơn vị X | Mẫu 0 chưa xác định | E-02/E-03 · 007 · 01–06 theo thành viên · 15/16/18 / 09/11 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-006 · KPI-06 Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 bộ tỷ lệ | Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung. Từng mẫu dương đúng quần thể. 100 × Uᵢ/Nᵢ và khi nêu rõ toàn tập — 100 × (Uᵢ+Uq)/NΩ. Kiểm B+X/I+Uᵢ/I=100% trước làm tròn | Q vẫn trong Ω · mẫu 0 chưa tính | E-01/E-02 · 007 · 01–06 theo thành viên · 10/15/18 / 09/10 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-007 · KPI-07 Phân bố mã | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + mỗi đơn vị tại T + đơn vị × mã trong snapshot + đơn vị × mã × vị trí trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n vị trí/unit:1 bộ đếm/mã | Cố định Confirmed Exceptions hoặc Review Population. Trong cùng version và quần thể đã chọn, P(c) đếm các đơn vị phân biệt có primary c · A(c) đếm các đơn vị phân biệt có c ở bất kỳ vai trò nào · V(c) đếm các bộ phân biệt (đơn vị, c, vị trí) của c. Báo riêng số đơn vị thiếu primary. | Có mã thiếu primary giữ lỗi · không mã vẫn có thể phải rà | E-03 · 007 · 01–06 theo thành viên · 15/16/18 / 04/11 | F20 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-008 · KPI-08 Tổng tiền quan sát và nghiệp vụ | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + bản xuất × vị trí/vùng raw + mỗi occurrence tại snapshot + các lần xuất đối chiếu theo gốc tại T + occurrence × snapshot + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n ghi nhận:1 tổng/miền | Tiền hợp lệ đúng miền · riêng từng cơ sở. Cộng từng ghi nhận nguồn nhận diện được một lần vào tổng quan sát · tổng nghiệp vụ chỉ cộng ghi nhận có tư cách đã xác minh. Ghi hai danh sách riêng | Bản tranh chấp giữ các số quan sát riêng · chưa chọn số đại diện. Không cộng gross với net | E-04 · 007 · 01–06 theo thành viên · 05/13/18 / 02/04/06/07 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-009 · KPI-09 Chênh trực tiếp | derived có điều kiện, nhiều input · cặp trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:2 tổng | So trực tiếp đủ. ΣΔ và Σabs(Δ) trên cùng các cặp đủ điều kiện · cộng độ lớn từng cặp | Cơ sở chưa biết — thiếu · khác cơ sở xác nhận — ngoài miền | E-04 · 007 · 01–06 theo thành viên · 05/18 / 02/06 | F03 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-010 · KPI-10 Phí và điều chỉnh | derived có điều kiện, nhiều input · khoản của giao dịch tại T + phía × ghi nhận/giao dịch tại T + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n khoản:1 tổng/loại | Chỉ phần có chứng cứ. Cộng từng khoản xác nhận một lần, tách Fee/J và từng miền giao dịch, chiều, currency. Ghi độ phủ theo cặp nếu báo coverage cầu nối | Chưa biết số khoản thiếu thì không đặt mẫu khoản. J=0 phải có căn cứ | E-04 · 007 · 01–06 theo thành viên · 06/07/13/18 / 04/07 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-011 · KPI-11 Residual và mức giải thích | derived có điều kiện, nhiều input · cặp trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 bộ chỉ tiêu | Theo tập cầu nối tại T. Cộng r và độ lớn riêng trên cặp cầu nối đủ · ghi cặp thiếu và bốn mức giải thích | Giữ r thiếu ngoài tổng phần đủ, nêu số cặp chịu ảnh hưởng | E-04 · 007 · 01–06 theo thành viên · 05/06/07/13/18 / 01/07 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-012 · KPI-12 Timing | derived có điều kiện, nhiều input · cặp × snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 phân bố | Trên L (các cặp liên kết hợp lệ trong phạm vi KPI), ba số đếm chính là trong cửa sổ (abs(Δt) ≤ 172800 giây), ngoài cửa sổ và thiếu căn cứ so sánh. Δt = T_P − T_I. H = số trong + số ngoài. Hai bình quân và max là chỉ tiêu bổ sung. Trên cùng H thành viên trong cùng snapshot, xuất tổng có dấu ΣΔt, tổng độ lớn Σabs(Δt), trung bình có dấu ΣΔt/H, trung bình độ lớn Σabs(Δt)/H và max abs(Δt), đều tính bằng giây. Lấy độ lớn trên từng cặp trước khi cộng. | H=0 thì không có trung bình hoặc cực đại · còn đếm phần thiếu | E-05 · 007 · 01–06 theo thành viên · 08/14/18 / 06/08 | E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-KPI-013 · KPI-13 Coverage từng đại lượng | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + bản × đại lượng + kỳ C × phạm vi × version tại T → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n thành viên:1 tỷ lệ/đại lượng | Theo từng miền và bản. 100 × n_đủ/(n_đủ+n_thiếu) · ghi danh sách và lý do từng thành viên, cùng grain tử/mẫu | Mẫu 0 không thể tính · không dùng số quan sát để lấp số thiếu | E-07 · 007 · 01–06 theo thành viên · 17/18 / 01/06/09/11 | F15/E40 · B/T · Người lập Summary · BA kiểm / 07–10 |
| FLD-EV-013 · Kỳ đối soát C | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → phạm vi × kỳ khai báo · 1:1 | Khi phân kỳ báo cáo. Đọc định danh kỳ đối soát từ bản khai cho phạm vi · giữ danh sách chưa phân kỳ | Thiếu kỳ giữ riêng · không tự lấy ngày I/P | C-04/E-06 · 001/007 · — (đầu vào trước DT) · 17 / 09/10 | F18 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FLD-EV-014 · Thời điểm chốt T | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → lần rà × mốc chốt · 1:1 | Mọi snapshot. Lấy T của lần rà từ khai báo · dùng so hiệu lực từng phiếu | Thiếu T thì chưa hợp nhất hoặc chọn bản trạng thái | E-06 · 001/007 · — (đầu vào trước DT) · 14/17 / 07/10 | D59 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FLD-EV-015 · Phiên bản và bản tiền nhiệm | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → lần rà × version · 1:1/bản | Mọi snapshot/version. Đọc bản hiện hành và tham chiếu bản trước khi có từ hồ sơ đánh giá | Thiếu liên hệ thì giữ hai bản riêng | E-06 · 001/007 · — (đầu vào trước DT) · 14/17 / 10 | F19 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FLD-E-005 · Độ đầy đủ nguồn | derived có điều kiện, nhiều input · bản khai × đối tượng/phạm vi + mỗi phía × bản xuất/lần nhận + bản xuất × vị trí/vùng raw → phạm vi × version · n:1 | Mọi scope được báo cáo. Đối chiếu hai nguồn đã nhận với khai báo trong scope · kiểm cả bản/vị trí lỗi trước khi công bố | Thiếu P chỉ công bố phần nhận · kỳ trống cần xác nhận riêng | E-06 · 007/010 · 01–06 theo đơn vị · 10/17 / 01/09 | F23 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |

### 22.8. Chỉ mục ngược từ 355 cột

Tra mã Txx theo bảng xx tại §11. Mỗi tên cột xuất hiện đúng một lần trong hai cột giữa. Đích chính dùng cùng liên kết với bảng producer ở trên. Những cột còn lại tham gia qua khóa, dữ kiện nguồn, trạng thái, dẫn xuất, kiểm soát hoặc audit. Đọc chúng theo hợp đồng J của dòng và các FK ở §11.2. Dấu — ở cột đích chính cho biết bảng không được liệt kê trực tiếp làm đích chính của FM. Không tạo FLD giả cho cột kỹ thuật. Mỗi FM trong cột thứ hai quay về đúng FLD và input ở §§22.3–22.7.

| Bảng | Cột đích chính và FM tại §§22.3–22.7 | Các cột cùng tham gia | Căn cứ cho toàn hàng theo A.3 §8 và §10 của tài liệu này |
| --- | --- | --- | --- |
| T01 | `bytes` → FM-A-07 | `a`, `digest`, `nbytes` | J07 · Kiểm byte và độ dài, tách ID artifact khỏi digest và lần giao |
| T02 | `p` → FM-A-18, FM-A-20<br>`scope_root` → FM-A-20<br>`period_c` → FM-E-18 | `scope_label`, `declaration`, `owner`, `prior_p` | J03/J08 · Bản khai, chủ thể và liên hệ tiền nhiệm trong cùng scope_root |
| T03 | `x` → FM-A-05 | `side`, `label`, `src_version`, `declaration` | J01/J02 · Phía, nhãn và version xuất theo khai báo gốc |
| T04 | `d` → FM-A-05 | `x`, `p`, `identity_ns`, `identity_token`, `proof`, `observed`, `view_key` | J07/J16 · Namespace, proof, view giao và liên hệ scope khi có căn cứ |
| T05 | — | `q`, `intent`, `binding`, `state`, `d`, `detail` | J06/J16 · Intent, binding bất biến, thao tác và trạng thái xác nhận |
| T06 | — | `q`, `e`, `part`, `a`, `role` | J07/J16 · Một phần nguyên byte của đúng event, không bỏ event xung đột |
| T07 | `r` → FM-A-05 | `d`, `a`, `encoding`, `bom`, `contract_state`, `received` | J07 · Mã hóa, BOM, tình trạng contract và thời điểm nhận có chứng cứ |
| T08 | `literal` → FM-A-01, FM-A-02, FM-A-03, FM-A-04, FM-B-01, FM-B-02, FM-B-03, FM-B-04, FM-C-01, FM-C-02, FM-D-01, FM-D-02<br>`locator` → FM-A-06<br>`v` → FM-A-07, FM-A-31 | `r`, `parent_v`, `kind`, `ordinal`, `name`, `byte_lo`, `byte_hi`, `line_lo`, `line_hi`, `parse_error`, `source_v`, `j` | J07/J08 · Cây vị trí theo projection, ordinal và khoảng byte để đọc lại, kể cả lỗi |
| T09 | — | `doc`, `issuer_namespace`, `label` | J03 · Phân biệt hồ sơ theo nơi cấp, trước khi chọn version |
| T10 | `ev` → FM-A-08 | `doc`, `a`, `q`, `version_literal`, `predecessor_ev`, `observed`, `available`, `locator` | J03/J08 · Ghim item vào đúng byte phiếu, version và thời điểm có thể sử dụng |
| T11 | `ei` → FM-A-08 | `ev`, `item_locator`, `parent_locator`, `purpose`, `target_literal` | J03 · Mục trong phiếu, locator cha và mục đích được khai |
| T12 | `c` → FM-A-08, FM-A-09, FM-A-10, FM-A-11, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-18, FM-A-19, FM-A-24 | `ei`, `word_no`, `part`, `verbatim`, `issuer`, `side`, `target_literal`, `purpose`, `effective_from`, `effective_to`, `observed`, `available` | J03/J09 · Lời nguyên văn, phần, issuer, đối tượng và thời gian dùng theo APP1 |
| T13 | — | `ch`, `c`, `predecessor_c`, `operation`, `part`, `reason`, `locator`, `effect_ev` | J03/J08 · Dấu vết thay đổi từng phần lời và version tạo thay đổi |
| T14 | `m` → FM-A-21<br>`cutoff` → FM-E-19 | `p`, `rule_a`, `map_a`, `config_a`, `identity_digest`, `rule_version`, `map_version`, `config_version` | J08 · Danh sách phiên bản rule, map, cấu hình và digest nhận diện bộ đầu vào |
| T15 | `slot` → FM-A-20, FM-A-30, FM-E-21 | `m`, `side`, `expected_ref`, `state`, `declaration`, `expectation`, `view_key` | J08 · So kỳ vọng với tình trạng nhận theo phía và view của slot |
| T16 | `r` → FM-E-21 | `m`, `slot` | J08 · Membership của receipt trong slot, đối với 44 trong cùng m |
| T17 | `c` → FM-A-15, FM-A-16, FM-A-17 | `m`, `selection`, `reason` | J08 · Lý do và quyết định chọn claim riêng ở mỗi m |
| T18 | `g` → FM-A-21<br>`version_label` → FM-E-20<br>`previous_s` → FM-E-20 | `q`, `m`, `rationale` | J06/J08 · Liên hệ ý định, manifest, version và lý do đánh giá lại |
| T19 | — | `g`, `t`, `state`, `stop_at`, `error`, `started`, `ended` | J06/J13 · Trình tự một lần thử, giờ bắt đầu, kết thúc, lỗi và điểm dừng |
| T20 | `s` → FM-A-21, FM-E-01 | `g`, `t`, `state`, `sealed` | J10/J12/J13 · Dấu chốt và ràng buộc duy nhất theo attempt và run |
| T21 | `o` → FM-A-23, FM-E-12 | `side`, `namespace`, `source_key` | J09 · Namespace của định danh gốc, chưa đủ để xác nhận nội dung nguyên vẹn |
| T22 | `z` → FM-A-28 | `s`, `identity_literal`, `label`, `object_kind`, `object_token` | J09 · Loại và token đối tượng có chứng từ trong s, tách label và lời khai |
| T23 | `kind` → FM-A-28<br>`scope_state` → FM-A-29, FM-E-02<br>`limit_note` → FM-A-30 | `s`, `u`, `z` | J09 · Grain Unit trong s, liên hệ đối tượng và lý do giới hạn |
| T24 | `k` → FM-A-26<br>`u` → FM-A-28 | `s`, `side` | J09 · Phía và membership theo s, điều kiện R05/R06 ở TX3 |
| T25 | `identity_state` → FM-A-22<br>`o` → FM-A-23<br>`duplicate_state` → FM-A-24<br>`integrity_state` → FM-A-25<br>`k` → FM-A-26, FM-A-27, FM-A-31<br>`amount` → FM-B-05, FM-E-12<br>`money_state` → FM-B-05<br>`basis` → FM-B-06<br>`currency` → FM-B-06<br>`direction` → FM-B-06<br>`instant` → FM-C-03<br>`event` → FM-C-03<br>`zone` → FM-C-03<br>`offset_literal` → FM-C-03<br>`precision_literal` → FM-C-03<br>`time_state` → FM-C-03<br>`business_date` → FM-C-04<br>`status_norm` → FM-D-03<br>`status_map` → FM-D-03<br>`status_state` → FM-D-03 | `s`, `v`, `assignment_reason`, `owner` | J09/J10 · Lý do chưa gán, chủ thể, trạng thái tiền, thời gian và status theo record |
| T26 | `state` → FM-A-30<br>`result` → FM-B-08, FM-B-16, FM-C-06, FM-D-04 | `s`, `u`, `dim`, `applicability`, `basis_role`, `rule_key` | J10 · Applicability, căn cứ và rule version cho từng chiều |
| T27 | `money` → FM-B-09, FM-B-10, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-B-15, FM-E-13, FM-E-15<br>`explanation` → FM-B-16<br>`elapsed` → FM-C-05, FM-E-16<br>`state` → FM-C-06 | `s`, `u`, `quantity` | J10 · Định danh đại lượng, dấu và trạng thái so sánh tại cặp |
| T28 | `f` → FM-A-13, FM-A-14, FM-B-07, FM-E-14, FM-E-15<br>`money` → FM-B-07, FM-B-08 | `s`, `u`, `txn_ref`, `item_ref`, `item_kind`, `direction`, `currency`, `model_ref`, `state`, `item_ns` | J10 · Khoản trong namespace giao dịch, cơ sở tiền và descriptor có thể tranh chấp |
| T29 | `dt` → FM-D-05<br>`step` → FM-D-05<br>`outcome_code` → FM-D-06, FM-E-02<br>`basis` → FM-D-07 | `s`, `u` | J10 · Cùng Unit và generation cho một kết luận, DT, bước và basis |
| T30 | `code` → FM-D-09, FM-E-11<br>`certainty` → FM-D-09<br>`role` → FM-D-10, FM-D-11 | `s`, `u` | J10 · Mã, vai trò và độ chắc chắn trong cùng Unit |
| T31 | `l` → FM-D-08 | `s`, `locator`, `kind`, `v`, `c`, `u`, `dim`, `m`, `slot`, `path`, `site_token`, `ei` | J10 · Định vị bằng typed key, path, token và nhãn vị trí |
| T32 | `l` → FM-D-08, FM-E-11 | `s`, `u`, `code` | J10 · Cặp mã và vị trí phân biệt theo Unit, tách citation |
| T33 | `h` → FM-E-03 | `s`, `kind`, `identity_token`, `v`, `o`, `k`, `u`, `dim`, `code`, `l`, `f`, `z`, `m`, `slot`, `r`, `c`, `quantity`, `out_u`, `kpi`, `measure`, `member_h`, `issue` | J10/J12 · Chọn duy nhất payload đúng loại, cùng s và membership theo APP2 |
| T34 | `input_attr` → FM-A-09, FM-A-10, FM-A-11, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-B-07, FM-B-08<br>`state` → FM-A-24<br>`target_attr` → FM-D-04, FM-D-07, FM-E-14 | `s`, `edge_no`, `target`, `input`, `purpose`, `rule_key`, `mapping_key`, `note`, `producer`, `verified_by`, `verified_at` | J10/J12 · Định danh từng lần dùng, hướng cạnh, mục đích, căn cứ và người kiểm |
| T35 | `issue` → FM-A-24 | `s`, `check_code`, `l`, `state`, `owner`, `impact`, `detail` | J10/J11 · Phép DQ, trạng thái, ảnh hưởng và owner theo vị trí |
| T36 | `kpi` → FM-E-01<br>`population` → FM-E-02<br>`publication` → FM-E-04<br>`withholding` → FM-E-04<br>`measure` → FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11<br>`money` → FM-E-12, FM-E-13, FM-E-14, FM-E-15<br>`elapsed` → FM-E-16<br>`enough` → FM-E-17, FM-E-21<br>`missing` → FM-E-17<br>`outside` → FM-E-17 | `s`, `member_kind`, `state`, `numerator`, `denominator` | J12 · Grain chỉ tiêu và quần thể, tử mẫu, số tiền, thời gian và lý do hoãn |
| T37 | `h` → FM-E-01, FM-E-03, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-17<br>`eligibility` → FM-E-02<br>`money` → FM-E-12, FM-E-13, FM-E-14, FM-E-15<br>`elapsed` → FM-E-16 | `s`, `kpi`, `measure`, `in_num`, `in_den` | J12 · Member theo measure và quyền vào tử, mẫu, từng trị số |
| T38 | `n` → FM-E-01, FM-E-03, FM-E-17 | `s`, `kpi`, `measure`, `h`, `input`, `issue`, `detail` | J12 · Thứ tự nguyên nhân và liên hệ DQ hoặc dependency thiếu của member |
| T39 | — | `q`, `e`, `presented_binding`, `seen`, `disposition`, `detail` | J06/J07 · Binding được trình, thời điểm và cách xử lý từng event |
| T40 | `expectation` → FM-A-18, FM-E-21 | `p`, `side`, `declaration` | J03/J08 · Kỳ vọng trước khi nhận, có thể tồn tại khi cả nguồn vắng |
| T41 | `n` → FM-A-19<br>`state` → FM-D-12<br>`question` → FM-D-12<br>`owner` → FM-D-12 | `s`, `u`, `c`, `l` | J10/J15 · Phiếu rà từng Unit, câu hỏi, claim và nơi phát sinh nếu có |
| T42 | — | `m`, `ch` | J08 · Thao tác claim đã ghim, không hồi tố thay đổi đến sau T |
| T43 | `j` → FM-A-06, FM-A-31 | `r`, `parser_rev`, `parser_a`, `contract_rev`, `contract_a`, `locator_rev`, `state` | J07/J08 · Parser, contract và phiên bản locator xác định cách diễn giải byte |
| T44 | `r` → FM-A-05<br>`j` → FM-A-31, FM-E-21 | `m`, `admission`, `why`, `check_proof` | J08 · Chọn projection cho từng receipt, ghi admission, lý do và proof |
| T45 | `disposition` → FM-A-27, FM-A-31 | `s`, `v`, `why`, `owner`, `impact` | J09/J11 · Giải trình từng vị trí bắt buộc, phần giữ chờ và ảnh hưởng |

<a id="s23"></a>

## 23. Bidirectional Traceability

Ba cấp truy vết đi từ yêu cầu đến dữ kiện, từ giá trị đầu ra đến từng lần sử dụng dữ kiện và từ một thay đổi nguồn đến phạm vi kết quả bị ảnh hưởng.

### 23.1. REQ, BR và BDR

Đi xuôi từ REQ đến các BR trên cùng dòng, chọn BDR theo đúng loại rồi tra FM, target, G và đích tại §22. Mã cùng xuất hiện trong ví dụ không tự tạo quan hệ. Đường ngược dùng chỉ mục BDR bên dưới và đối lại BR. Cột UAT ghi tham chiếu lịch sử Phase 2.

| REQ | Vai trò, đầu ra, DEC/BR và UAT nguồn | DT-D · KPI | UAT-F | Quyết định |
| --- | --- | --- | --- | --- |
| REQ-A-01 | Nhân viên nhận diện cặp · Reconciliation Results · DEC-002, DEC-006 khi có nhập lại · BR-A-01, BR-A-02, BR-A-03 · A01–A08, A13–A16 | 04/06 · 01 | 01/08–11/13/14 | CHG-011/012 |
| REQ-A-02 | Chuyên viên xác minh phía thiếu, nhóm và lặp · Exception List · DEC-002, DEC-006 · BR-A-02, BR-A-03, BR-A-04, BR-A-05 · A02–A12, A14, A16–A17 | 03/04 · 07 | 08–14 | CHG-011/012 |
| REQ-A-03 | Hai vai trò lần từng vị trí · Source Traceability · DEC-002, DEC-006 · BR-A-01 đến BR-A-05 · A01–A17, gồm cả hai lần nhận tại A08 | 01–06 · 01/08 | 01/09–14/19 | CHG-011/012 |
| REQ-A-04 | BA/PO kiểm số lần xuất và số ứng viên · Business Summary · DEC-006, phụ thuộc DEC-007 · BR-A-03, BR-A-04, BR-A-05 · A08–A12, A17, chỉ bàn giao căn cứ và số lần xuất hiện | 03/04/06 · 01/08 | 09–13/19 | CHG-011/012 |
| REQ-B-01 | Biết có thể so hai số tiền hay chưa · Nhân viên đối soát · Reconciliation Results · DEC-003 dựa trên DEC-002/006 · BR-B-01/02 · B01–03, B08–14, B18, B23 | 04/06 · 09/13 | 02/03/15 | CHG-013/014 |
| REQ-B-02 | Biết số chênh và điều kiện biên · Nhân viên · Reconciliation Results, chi tiết cho Business Summary · DEC-003 · BR-B-02/03 · B01–03, B13, B15–17, B24–25 | 03/06 · 09 | 03/05/21 | CHG-013/014 |
| REQ-B-03 | Phân biệt bằng chứng phí, điều chỉnh và phần chưa giải thích · Chuyên viên · Exception List · DEC-004 · BR-B-04/05 · B04–07, B19–22, B26 | 03–05 · 10/11 | 02/06/07/22 | CHG-013/014 |
| REQ-B-04 | Tính lại từ tiền gốc, truy từng phía, chứng từ và phần còn mở · BA/PO và chuyên viên · Source Traceability, đầu vào Business Summary · DEC-003/004 · BR-B-01 đến BR-B-05 · B01–26 | 03–06 · 08–11 | 02/06/11/15/21/22 | CHG-013/014 |
| REQ-C-01 | Nhân viên xác định cặp và hai mốc đủ căn cứ · Reconciliation Results · DEC-005, BR-C-01/02, phụ thuộc DEC-002/006 · C01, C08–14, C17–19, C23 | 03/04/06 · 12 | 04/18 | CHG-015/016 |
| REQ-C-02 | Chuyên viên rà hướng, độ trễ và biên · Exception List · DEC-005, BR-C-03 · C02–07, C20–21, C24–25 | 03/04 · 12 | 04–06 | CHG-015/016 |
| REQ-C-03 | Cả hai vai trò truy từ kết quả về mốc gốc và lý do giữ mở · Source Traceability · DEC-005, BR-C-01–04 · C01–25 | 03/04 · 12/13 | 04/06/18/25 | CHG-015/016 |
| REQ-C-04 | BA/PO cần dữ kiện ngày, kỳ và phạm vi rà · Business Summary, đầu vào E · DEC-005, BR-C-04 · kỳ KPI sau đó được duyệt theo DEC-007 · C15–17, C22 | 01–06 · 01/12/13 | 18/19/23 | CHG-015/016 |
| REQ-D-01 | Nhân viên · Reconciliation Results · DEC-002–006, DEC-010 → 01/03 → 01–06 · D01/02/28/34/40–46/52–56/58/59/61. Raw, trạng thái tại T, căn cứ outcome. | 01–06 · 01–06 | 01–19 | CHG-018/019 |
| REQ-D-02 | Chuyên viên · Exception List · DEC-010, REV-P2-03 → 02/04/05 → 01/03/04 · D08/20/28/30–32/37/40/41/50/57/61. Bậc, toàn bộ vị trí, chứng cứ còn hiệu lực hoặc tranh chấp. | 01/03/04 · 05/07 | 05–08/12/14/16/20 | CHG-018/019 |
| REQ-D-03 | Hai vai trò · Source Traceability · DEC-001–006, REV-B-05, DEC-010 → 01–05 → 01–06 · D01–61. Liên kết lần xuất hiện, ghi nhận, ứng viên, phạm vi, chứng từ, DT và lần đánh giá. | 01–06 · 01/07 | 06/07/10/11/19/20 | CHG-018/019 |
| REQ-D-04 | BA/PO · Business Summary · DEC-001/010 → 02–05 → 01–06. Quyết định KPI thuộc DEC-007 · D02/19–21/29–32/38/47–50/52/57/60. Đơn vị, cấp reason, phạm vi kỳ và tiền nguồn. | 01–06 · 01–07 | 19–25 | CHG-018/019 |
| REQ-E-01 | Reconciliation Results và Business Summary · Nhân viên kiểm đủ đơn vị, tỷ lệ và phiên bản. DEC-002/006/010 → DEC-007 · BR-E-01/02/06/07 → KPI-01–06/13 · E01–15,29–37,40,43–44 | 01–06 · 01–06/13 | 01–04/17/19/23–25 | CHG-020/021 |
| REQ-E-02 | Exception List và Business Summary · Chuyên viên muốn biết số đơn vị từng mã và vị trí để rà. DEC-010 → DEC-007 · BR-E-03 → KPI-05/07 · E05/06/16–18/39/40/49 | 01/03/04 · 05/07 | 05/06/20/25 | CHG-020/021 |
| REQ-E-03 | Source Traceability và Business Summary · Hai vai trò cần đối chiếu tiền, chứng từ tranh chấp và thời gian. DEC-003–005/010 → DEC-007 · BR-E-04/05/07 → KPI-08–13 · E19–32/38/40–43/45–48 | 03–06 · 08–13 | 02/03/15/18/21/22/25 | CHG-020/021 |
| REQ-E-04 | Bốn đầu ra · PO cần tái lập kỳ chốt, phần chưa đủ căn cứ và thay đổi phân hoạch. DEC-001/010 → DEC-007 · BR-E-01/06/07 → toàn bộ Dictionary · E11/33–36/38/40/43–49 | 01–06 · 01–13 | 07/17–19/23–25 | CHG-020/021 |

**T** là quan hệ trực tiếp. **G** đi qua kết quả của BR khác. Có 77 T và 2 G. Hai G nối BR-E-02 với BDR-17 và BR-E-07 với BDR-13. Không nối BR-B-02 với BDR-14 hoặc BR-E-06 với BDR-18.

| BR | BDR · T | BDR · G |
| --- | --- | --- |
| BR-A-01 | BDR-03, BDR-11 | — |
| BR-A-02 | BDR-03, BDR-10, BDR-11 | — |
| BR-A-03 | BDR-01, BDR-02, BDR-12 | — |
| BR-A-04 | BDR-04, BDR-12 | — |
| BR-A-05 | BDR-02, BDR-12, BDR-13 | — |
| BR-B-01 | BDR-04, BDR-05, BDR-11 | — |
| BR-B-02 | BDR-05 | — |
| BR-B-03 | BDR-05, BDR-14 | — |
| BR-B-04 | BDR-05, BDR-06, BDR-07, BDR-13 | — |
| BR-B-05 | BDR-06, BDR-07, BDR-13, BDR-14 | — |
| BR-C-01 | BDR-04, BDR-08, BDR-11 | — |
| BR-C-02 | BDR-08, BDR-13 | — |
| BR-C-03 | BDR-08, BDR-14 | — |
| BR-C-04 | BDR-08, BDR-17 | — |
| BR-D-01 | BDR-04, BDR-09, BDR-13 | — |
| BR-D-02 | BDR-13, BDR-14, BDR-16 | — |
| BR-D-03 | BDR-09, BDR-10, BDR-14, BDR-15 | — |
| BR-D-04 | BDR-15, BDR-16 | — |
| BR-D-05 | BDR-01, BDR-11, BDR-13, BDR-14, BDR-15, BDR-16 | — |
| BR-E-01 | BDR-10, BDR-11, BDR-15, BDR-17, BDR-18 | — |
| BR-E-02 | BDR-15, BDR-18 | BDR-17 |
| BR-E-03 | BDR-15, BDR-16, BDR-18 | — |
| BR-E-04 | BDR-05, BDR-06, BDR-07, BDR-13, BDR-18 | — |
| BR-E-05 | BDR-08, BDR-14, BDR-18 | — |
| BR-E-06 | BDR-10, BDR-14, BDR-17 | — |
| BR-E-07 | BDR-17, BDR-18 | BDR-13 |

| BDR | Khái niệm | BR · T | BR · G | Đầu ra |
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

### 23.2. Lineage Target Register

Khóa một đích giá trị là **`(s,h,target_attr)`**. Một input là **`(s,input_h,input_attr)`**. `34(s,target,edge_no)` định danh lần sử dụng. `target_attr/input_attr` lấy từ catalog selector ghim theo `14.map_a/map_version` theo kind endpoint, FLD hoặc quantity có hiệu lực, vai trò, thuộc tính cụ thể và subkey typed khi grain con yêu cầu. C4 kiểm selector có giải được đúng row/cột hoặc dependency được khai báo. Cùng row 29 có selector cho step, outcome và basis riêng. Cùng row 36 có selector cho value, coverage state và publication riêng.

**Metadata chung cho mọi dòng register:** lấy `p,C,T,version,s` qua 20/19/18/14/02, `34.rule_key` phải giải được trong `14.rule_a/rule_version`, mapping nghiệp vụ phải có `mapping_key` thuộc `14.map_a/map_version`, cạnh kỹ thuật dùng vai trò kỹ thuật được catalog cho phép. `producer`, purpose, applicability, state và GAP chỉ đúng đối tượng đang xét, evidence là `12.c→11.ei→10.ev→01.a` với item_locator/part, membership tại 17/42. Raw là `08.v→43→07→01`. Dependency thiếu dùng endpoint site/slot/context và 35/38, kể cả khi chưa có claim. `verified_by/at` có thể để trống khi chưa xác minh. C4 từ chối field/role không hợp target, input ngoài K, và cạnh tự viện dẫn làm căn cứ cho chính giá trị. **Chiều ngược chung** lấy `(s,input,input_attr)`→34→`(target,target_attr)`→consumer, chiều thuận từ output về dữ kiện dùng hướng ngược lại.

| Target · khóa/selector | Field, role và input cụ thể | Producer → consumer, state/GAP |
|---|---|---|
| Raw field `RAW(v).literal` | FLD-I/P-001–006, FM raw tương ứng, 08(parent, ordinal, byte range), projection/receipt/artifact. Nguồn ngoại sinh là byte cụ thể | C1→C2/C3/Trace. Literal invalid hoặc rỗng giữ nguyên |
| Derived field `typed target.FLD/attribute` | Ví dụ `RAW(record).FLD-A-003/identity_state`, FM-A-22 · raw ID + claim L/X. Field cấp snapshot dùng SNAPSHOT và subkey có định nghĩa | C2→Trace/assessment. Chỉ selector được phân bổ, có state và bằng chứng cho giá trị chốt |
| Validated amount `RAW(record).FLD-B-001/amount` | FM-B-05, ô amount/currency đúng record · B-002 dùng selector khác cho basis/direction | C3→cặp/KPI. Invalid còn literal/site, amount chưa xác định |
| Normalized status `RAW(record).FLD-D-001/status_norm` | FM-D-03, ô status và claim S-I/S-P/M đúng event/version/T · selector riêng cho mapping/state | C3→dimension. Thiếu authority → UNKNOWN |
| Assessment `DIMENSION(u,dim).FLD-D-002/result` | FM-D-04 · chỉ input của chiều, gồm field/claim/pair quantity cụ thể | C3→Results/outcome. Applicability, independent error và GAP giữ theo chiều |
| Outcome `OUTCOME(u).FLD-D-004/outcome_code` | FM-D-06 · D-003 DT/step và D-002 là đích/input riêng | C3→Results/KPI. Một row/Unit ở bản chốt |
| Outcome basis `OUTCOME(u).FLD-D-005/basis` | FM-D-07 · dimension, DT và claim thực dùng qua 34 purpose giải thích | C3→Results/Trace/Summary. Truy được căn cứ cho basis cụ thể |
| Reason code `REASON(u,code).FLD-D-007/code` | FM-D-09, từ positions và dimension. D-008 primary, D-009 additional có selector role riêng | C3→Exception/KPI-07. Thiếu primary còn hiển thị |
| Reason occurrence `REASON_POSITION(u,code,l).FLD-D-006/site` | FM-D-08 · SITE(l), raw/item/claim hoặc dependency thiếu | C3→Exception/Trace/V(c). Citation lặp về cùng site |
| Financial item value `FINANCIAL_ITEM(f).B-003/fee` hoặc `B-004/adjustment` | FM-B-07/08 · transaction, item namespace, F/J và M thực dùng. Giá trị/chiều/authority là selector riêng | C3→bridge/KPI-10. Hai claim mâu thuẫn có hai usage, một khoản tranh chấp |
| Pair quantity `PAIR_QUANTITY(u,q).field/value` | FM-B-09–16/C-05–06 theo `q` · ví dụ residual có gross, từng F/J hợp lệ, actual net | C3→Results/Summary. `q` phân biệt signed/absolute và basis |
| Report metric `METRIC(kpi,measure).FLD-KPI-n/value` | FM-E-05–17 · lấy CONTRIBUTION của đúng measure và selector amount/count/eligibility thực dùng | C5→Summary. Phần đủ, thiếu, ngoài và đơn vị đi cùng kết quả |
| Contribution `CONTRIBUTION(kpi,measure,h).E-003/{eligibility,value,role}` | FM-E-03 và mapping KPI · về đúng member 33, giá trị/authority của member và từng 38 | C5→36/Trace. Một member có thể có nhiều nguyên nhân |
| Publication `METRIC(kpi,measure).E-004/publication` | FM-E-04 · source coverage E-005, member coverage, DQ/GAP và dấu chốt. `withholding` là selector lý do | C5→C6. Phân biệt công bố phần quan sát với toàn kỳ |
| DQ/GAP `DQ(issue).{state,impact,dependency}` | F35.1→SITE · subcheck version ở config/rule ghim · input cụ thể RAW, SLOT, CLAIM hoặc context site | Component sở hữu subcheck→C4/C5. DQ không tạo occurrence/Unit |

Phân cấp byte/receipt/parent tái dựng bằng FK. 34 dành cho phụ thuộc giá trị, sử dụng evidence, giải thích outcome/basis, căn cứ contribution hoặc hạn chế publication theo selector. 37/38 giữ member và nguyên nhân ở grain riêng. **410** là quan hệ input→FM trong đặc tả, runtime ghi các dependency đã dùng hoặc GAP thực tế của trường hợp.

### 23.3. Đi từ đầu ra về dữ liệu và từ thay đổi tới đầu ra

Dấu `↔` nghĩa là có thể lần từ output về từng input và từ input lên các output thực sự dùng nó. `m.rule_version/map_version` áp cho mọi bước ở `s` được nêu.

| Trường hợp | Trace kiểm được trên mô hình |
|---|---|
| HU-01/S1 · DS-01/SC-00/v1 | A-12, C=12/2026, `T=2026-12-31T23:59:59+07:00`. EV-010/nhận và EV-011/nhận ↔ I/2 và P/5, hai ô reference `0012` (FM-A-02/04) ↔ G-I-0417/G-P-0151, CI2/CP5 qua H `EV-012/hệ`, G/L `EV-013/g.2,l.2`, `EV-014/g.5,l.5`, X `EV-015/x.2`, `EV-016/x.5` ↔ UNIT S1. 26 đọc M/status/time đúng mục ↔ 29 `D-004/outcome=RECONCILED`, `D-005/basis=trực tiếp`, DT-D-06 ↔ `37(s,KPI-02,direct-A,hS1)` thuộc tử và mẫu I → 36. DEC-007, FM-D-04–07/E-06. [A.3 HU-01 · dòng 603](phase_4_solution_architecture.md) |
| SC-08a/v1 | `P2.fa`, `P2.fb` của chủ phí, ED 105–107 ↔ hai CLAIM ↔ `FINANCIAL_ITEM(f=IT-027 của txn 5738).B-003/fee=5000` ↔ một member khoản của measure Fee, FM-B-07/E-14, DEC-004/007. Claim J0 độc lập. Oracle ghi `500000−5000+0−495000=0` · contribution minh họa đúng grain, không thêm số tổng kỳ vào oracle. [Frozen B21 · dòng 351](phase_3_synthetic_verification_pack.md) |
| Q1 · SC-00/v1 | `I/10.amount=10O000`, raw field ↔ DQ(site I/10.amount), B-001 invalid ↔ Amount dimension · `EV-013/g.10`, `EV-070/tiếp` ↔ scope object Q1 ↔ DT-D-01/U, primary `A_VALUE` tại đúng ô ↔ `37(Review,hQ1)`. Q1 thuộc Review, ngoài Confirmed · giữ raw chưa gán Candidate. FM-A-28/31, D-04/08–10, E-02. [A.3 Q1 · dòng 639](phase_4_solution_architecture.md) |
| SC-14a/v1 | Hai citation I/3,P/3 ↔ `EV-081/r.1` alias `u/7` ↔ một ITEM site `l` ↔ `32(s,u,F_MISSING,l)` ↔ `37(KPI-07,V(F_MISSING),hPosition)` đúng một lần. FM-D-08/09, FM-E-11, DEC-007/010. [Frozen E49 · dòng 372](phase_3_synthetic_verification_pack.md) |
| SC-15b/v1 | Thiếu P ↔ SLOT(m,P) với expectation và thiếu 16 ↔ DQ nguồn thiếu ↔ E-005 coverage `1/2` ↔ `METRIC(KPI-03,B-toàn-kỳ).E-004/publication` giữ chờ. Số phần đã nhận có nhãn riêng. FM-E-04/07/21, BR-E-06. [Frozen F23 · dòng 375](phase_3_synthetic_verification_pack.md) |
| Conflict Reviewer · Class C | Hai `RAW(vA/vB).amount` và hai receipt/locator ↔ B-001 từng record · phiếu cùng gốc ↔ ORIGINAL(o) · dependency “bản có hiệu lực” tại context site ↔ DQ ↔ `37(KPI-08,verified,hO).eligibility=disputed`, value NULL ↔ metric publication. FM-A-22–25/B-05/E-03/04/12. Truy ngược ra cả 100000 và 120000 |
| SC-05/v1→v2 | T0 có hai lần nhận P-0151, cùng sáu literal nhưng chưa L/X ↔ ba Candidate, một Unit U/M_MULTI ↔ KPI-03 B=0/1. T1 có L dẫn P/7 và X đúng hiệu lực trong `m1` ↔ hai occurrence P vào một Candidate ↔ cặp S ↔ B=1/1. F18.3 dẫn về `s0` · đọc 17/42, 44/45, 24/25 và 37 bằng `s0` vẫn ra membership/claim tại T0. DEC-006/007, FM-A-22–28/E-07. [Frozen F19 · dòng 346](phase_3_synthetic_verification_pack.md) |

### 23.4. Kiểm AP08 theo selector

| Ca | Điểm bắt đầu và phép dò | Đối chiếu trên mô hình |
| --- | --- | --- |
| S1 | Một 12.c được dùng cho nhiều thuộc tính đích | I06 giữ cùng input và liệt kê mọi cặp target, target_attr. Giữ từng lần dùng bằng edge_no. |
| S2 | Cùng endpoint RAW, chọn amount hoặc trạng thái diễn giải | Đổi input_attr phải trả đúng cạnh phụ thuộc trường đã chọn, kể cả khi input không đổi. |
| S3 | Cùng hàng 29, chọn step hoặc outcome_code | Hai target_attr khác nhau trong cùng 33 OUTCOME. I13 lọc theo thuộc tính trước khi đọc edge_no. |
| S4 | FLD-D-004 và FLD-D-005 của S1 | FM-D-06 đi tới outcome_code, FM-D-07 đi tới basis. Không suy bằng chứng cho basis từ việc chỉ biết mã kết luận. |
| S5 | Cùng 36, tra value, coverage và publication | Ba selector độc lập. Dấu chặn công bố lần về SLOT hoặc DQ, không dùng mặc định mọi input số tiền. |
| S6 | Cùng claim ở hai s | Dùng 17/42 của m tương ứng, 33 và 34 của chính s. Hai usage khác nhau không thay lịch sử. |
| S7 | Từ evidence cụ thể theo AP08 | 11.ei → 12.c → 33.h → I06 34(s,input,input_attr,target,target_attr) → thuộc tính target đúng K. |
| S8 | Từ một basis đã chọn | I13 34(s,target,target_attr,edge_no) → 34.input và 34.input_attr → 33 → 12 → 11 → 10 → 01. |

Các ca trên là phép dò tĩnh về khả năng phân biệt. C4 phải kiểm selector theo đúng version và đối tượng, không dùng một index để chứng minh authority. Các tham chiếu ngược từ trường kỹ thuật theo L tại §10, CK tại §18 và J tại §26.

<a id="s24"></a>

## 24. Design Walkthrough Verification

Mười hai walkthrough dùng đúng scenario và giới hạn của từng assertion. §24.2 kiểm thêm điều kiện ở giai đoạn xây dựng snapshot. §24.3 trình bày đầy đủ W9.

### 24.1. Điều kiện và đường kiểm

Codex kiểm trên giấy cho B.4 v1.0 theo PLAN §30. Dùng scope, C, T và version của nguồn ghi trong từng ca. Khi nguồn chỉ cho phép một assertion, không suy thêm expected. Tuple viết gọn chỉ nêu cột cần quan sát. Mở mã bảng ở §11, đọc chiều ngược §23, đối lại phép sinh tại §22. PASS dưới đây chỉ xác nhận thiết kế biểu diễn được điều kiện nêu ra.

| Class | Dữ liệu được dùng trong kiểm tra thiết kế | Giới hạn kết luận |
|---|---|---|
| A · Approved requirements | REQ, BR, BDR, DEC, DQ, định nghĩa DD/FM, PLAN và hợp đồng A.3 đã duyệt | Xác định nghĩa, điều kiện và trách nhiệm thiết kế |
| B · Frozen business expected | Assertion của SC-00 hoặc đúng scenario/version như SC-08a, SC-19a | Chỉ dùng đúng assertion và quần thể đã freeze. Nơi oracle chưa định nghĩa là GAP |
| C · Technical counterexamples | Tổng vượt miền INTEGER, nullable identity gộp/cho lọt bản trùng, ép kiểu mất `0012`, tham chiếu chéo snapshot, retry khác payload, join nhân khoản, xóa liên đới làm mất lịch sử | Phản ví dụ phân tích trên giấy. Chưa bổ sung vào oracle hoặc sổ business expected |
| D · Future implementation evidence | Bằng chứng cần thu từ driver, DB, truy vấn, restore, retry, fault injection và workload | **Chưa có bằng chứng Class D mới trong B.1** |

| ID · lớp | Scenario và locator | Điều kiện cần thấy | Khóa và kiểm soát | Đường lần và quan sát tĩnh | AI · nghĩa vụ runtime |
| --- | --- | --- | --- | --- | --- |
| W1 · B · HU-01/S1 | SC-00/v1 · A.3 603 | Giữ 0012, đúng cặp, basis trực tiếp và KPI-02, không phát sinh reason. | F25.4, F24.2, TX3/4 | EV-010/011 → I/2 `I-0417`, P/5 `P-0151`, hai ô `0012` · EV-012/hệ, EV-013/g.2,l.2, EV-014/g.5,l.5, X của EV-015/016 → 21/25→CI2/CP5→S1. M/status/time từng phía → sáu 26, 100000/100000, Δ=0, Δt=0, SUCCESS/SUCCESS. 29 DT-D-06, RECONCILED, basis trực tiếp → `37(KPI-02,A,hS1)` → Results/Summary. Không sinh reason | PASS · Round-trip `0012`, hai field và drill-down thật. [HU-01 · dòng 603](phase_4_solution_architecture.md) |
| W2 · B · SC-08a/v1 | SC-08a/v1 · PACK 351 | Hai claim, một khoản phí 5000. Residual 0 với J0 có căn cứ. | U28, F37.2 | 12[f.a],12[f.b] cùng IT-027 của txn 5738 → hai 34, một 28(s,f). 500000−5000+J0−495000=0, FULLY_EXPLAINED. C5 lấy một `37(...,hf)` · hai khoản riêng cùng tiền vẫn có hai member | PASS · Exact arithmetic và join trên store. [B21 · dòng 351](phase_3_synthetic_verification_pack.md) |
| W3 · B · SC-03a/b | SC-03a/b v1 · PACK 342–343 | a giữ hai locator và một Candidate I. b giữ hai giá trị P và hoãn đại diện. | PK25, TX3, APP1 | a — I/2,I/3 → G-I-0417, sáu literal nguyên vẹn và L/X ⇒ hai 45/25, một Candidate I. b — P/2=100000, P/3=100001, cùng G-P-0151 ⇒ giữ hai bản, nhóm 1:2, U, primary M_MULTI, DUP_CHANGED. KPI-08 giữ hai quan sát và hoãn đại diện | PASS · Persistence, uniqueness và chọn evidence đúng T. [F10/F11 · dòng 342](phase_3_synthetic_verification_pack.md) |
| W4 · B · Q1/O1 | SC-00/v1 · PACK 270–271 | Q1 được rà, O1 ngoài tập. Không ép Candidate hoặc reason phía thiếu. | F23.2, U23, APP1 | I/10 `10O000`, EV-070/tiếp → scope object Q1, Candidate rỗng, DT-D-01 INCONCLUSIVE, basis chưa rõ bản chất đối tượng, A_VALUE tại I/10.amount → Review. P/10, EV-071/kê → O1 tổng lô 300000, DT-D-02 OUT_OF_SCOPE, basis chứng từ tổng lô. O trình riêng · không thêm reason phía thiếu | PASS · Outer joins và bốn output. [Q1/O1 · dòng 270](phase_3_synthetic_verification_pack.md) |
| W5 · B · SC-19a | SC-19a/v1 · PACK 403 | I/2 giữ raw, không ép Unit, coverage giao khác coverage gán. | F25.2, F25.4, TX3 | 44 ghim hai receipt · `R={I/2,P/2}`, `G={P/2}`, `U={I/2}`. I/2 có G-I-0417 và phiếu hold, 45/25 ghi owner, không có Unit/outcome/contribution theo Unit. P/2→CP2→UP thuộc I · DT-D-04, M_NO_I chỉ trong tập được ký. File 2/2, assignment 1/2, P gross 100000 đủ trên phần rà. Literal I/2 chưa vào I gross nghiệp vụ. Hoãn số toàn kỳ phụ thuộc phân bổ | PASS · Phép đối tập, giữ raw và restriction khi export. [Expected SC-19a · dòng 403](phase_3_synthetic_verification_pack.md) |
| W6 · B · SC-15b | SC-15b/v1 · PACK 375 | Nguồn 1/2, không có receipt P, hoãn B toàn kỳ. | F16.2, CK36, TX2 | 40(I/P)→15, chỉ I có 16/44. P vắng, chưa có phiếu kỳ rỗng. SLOT(P)→DQ-01.1→38/34→36.publication. Nguồn 1/2 · B toàn kỳ withheld, chưa có số 0 thay thế | PASS · Inventory và cờ chặn trên giao diện/export. [F23 · dòng 375](phase_3_synthetic_verification_pack.md) |
| W7 · B · SC-05/v1→v2 | SC-05/v1→v2 · PACK 346 | Ba Candidate ở v1 vẫn đọc được sau khi v2 đổi membership. | F18.3, F44.2, TX2–4 | T0 hai receipt P, literal giống, thiếu L/X — 3 Candidate, 1 nhóm U, B=0/1. T1 L dẫn P/7 và X có authority — hai occurrence về một Candidate P, cặp S, B=1/1. `18.previous_s`, 17/42/44, 24/25/37 cho phép quay lại đúng T0 và cả hai receipt | PASS · Isolation, restore và đọc lại claim/membership. [F19 · dòng 346](phase_3_synthetic_verification_pack.md) |
| W8 · B · X1/SC-14a | SC-00/v1, SC-14a/v1 · PACK 281–283, 372 | Một Unit có ba mã ở X1. Hai citation cùng u/7 chỉ tạo một vị trí. | U30, U31, PK32 | X1 có S_DIFF tại check-status, A_DIFF tại check-amount, T_OUT tại check-time. PK23 cho một Unit, 30 cho ba reason với S_DIFF primary, 32 cho ba position. Riêng SC-14a, hai citation `u/7` cùng EV-081/r.1 → một SITE, một `(s,u,F_MISSING,l)`, `V=1` | PASS · Join nhiều nhánh, resolve alias. [X1 · dòng 281](phase_3_synthetic_verification_pack.md) · [E49 · dòng 372](phase_3_synthetic_verification_pack.md) |
| W9 · A/C · A.3 §9.1/18.4 | A.3 655–661 và B.2 §25 | Bảy ID và nhánh conflict ở §24.3, không rò generation. | U07/18/20, TX1–4 | Xem từng transition ở §24.3. 05/06/39 giữ event, 14/18–20 giữ run và generation. C4 không trộn s1 với s0. | PASS · Crash, concurrent writer, atomicity và lost-response recovery |
| W10 · A/B · EV-013 và finding 07/08 | SC-00/v1 · VR 115–116 | Giữ hai lời khác nhau và trạng thái thiếu issuer. | U11/12, APP1 | Cùng EV ID nhưng 11(g.2) và 11(l.2) khác item, claim và purpose. 12.issuer nullable · 13 ADD/REPLACE/CONFLICT và 42 ghim phần hiệu lực. Locator sai/thiếu giữ artifact và DQ/GAP, không xác nhận gốc/khoản khi chưa resolve. Không điền issuer kế thừa mặc định | PASS · Đối intake và record lịch sử nếu PO cấp quyền · 171/88 chưa tái kiểm. [Finding gốc · dòng 115](phase_3_validation_report.md) |
| W11 · A/B/C · SC-10a–d, 11a/b, S1/Q1 | SC-10a–d, SC-11a/b v1 · DEC-003–005 | Giữ dấu tiền và precision, hai biên 48 giờ trong ngưỡng, thiếu căn cứ chưa so. | CK25/27, APP1 | 25/27/28/36/37 biểu diễn exact VND và dấu. Biên ±172800 trong, ±172801 ngoài · fraction, offset tương đương, thiếu zone/precision hoặc khác event theo §12.3. `0012`, `10O000`, zero có phiếu, unknown và NA đều giữ phân biệt. Không thấy thiếu representation | PASS · Binding, coercion, exact parser/comparator, driver round-trip |
| W12 · B · SC-00/v1/KPI-10 | SC-00/v1 · PACK 324 | KPI-10 có hai khoản 1000, tổng 2000, coverage 2/3 cặp. | U28, PK37, TX4 | `36(KPI-10,Fee)`→hai 37→IT-027/IT-084→EV-040/041→P/8,P/7 — 1000+1000=2000. EV-042/043 xác nhận J0 riêng · coverage Fee/J **2/3 cặp**, số khoản thiếu ở U1 chưa biết. Cùng đường phân biệt Unit nhiều reason, khoản nhiều claim, site nhiều citation, Original tranh chấp và slot thiếu. Mỗi 37 mang `s` | PASS · Recompute theo danh sách member và đối output trên bản chốt. [Expected KPI-10 · dòng 324](phase_3_synthetic_verification_pack.md) |

### 24.2. Thử điều kiện chốt và truy nguyên

| Đối chứng lớp C | Quan sát qua catalog | Kết quả tĩnh |
| --- | --- | --- |
| R05/R06 · tạo Candidate k trong draft | 24(s,k,I,NULL) chưa có occurrence và chưa có liên kết Unit. Draft cho 0..n occurrence, 0..1 Unit. PK/FK/UNIQUE/CHECK và typed shape của từng row vẫn có hiệu lực. | Cho phép tiến hành từng bước. TX3 chặn chốt khi thiếu member hoặc Unit. |
| R05/R06 · gắn tập | 25(s,v) có 0..1 Candidate. Khi committed, mỗi k có 1..n occurrence cùng phía và đúng 1 Unit. So F25.4 với tập phía qua 03. Kiểm F24.2 theo s. | Không chốt tập rỗng, trộn phía hay gắn nhầm version. Q1/O1 có căn cứ riêng cho Scope Unit rỗng. |
| AP01 · cùng r và locator L | 43(j0,r) và 43(j1,r) khác parser hoặc contract. 44(m0,r,j0) và 44(m1,r,j1) chọn riêng. U08(j0,L) trả v0, U08(j1,L) trả v1. Lần ngược s0→20→19→18→14→44 vẫn chọn j0. | Đường lịch sử phân biệt được hai cách đọc, kể cả cùng literal L. Runtime cần thử lưu, mở lại và restore. |
| AP08 · selector và snapshot | Theo tám ca §23.4. Cùng lời không đồng nghĩa mọi thuộc tính trên một row đều phụ thuộc lời đó. Thử khác input_attr, target_attr và s. | I06/I13 bảo toàn hai chiều. APP2 chặn selector hoặc membership sai. Chưa kiểm query plan. |

### 24.3. W9 · Request, receipt, retry và snapshot isolation

Các tuple theo ngữ cảnh riêng của từng ca, chỉ ghi thuộc tính liên quan theo vai trò. Binding định danh nội dung và ý định, không dùng digest làm danh tính giao.

| ID | Nội dung | Bằng chứng | Static result | Runtime |
|---|---|---|---|---|
| ID-1 | Double-submit | 05/06/39, U07/U18 | PASS | NOT_VERIFIED |
| ID-1 bổ sung | Payload/manifest conflict | Binding gốc và presented binding | PASS | NOT_VERIFIED |
| ID-2 | Rerun/refresh | Lookup theo q/K | PASS | NOT_VERIFIED |
| ID-3 | Lost response | Receipt/snapshot read-back | PASS | NOT_VERIFIED |
| ID-4 | Safe retry | 19/20, one writer, TX2–4 | PASS | NOT_VERIFIED |
| ID-5 | Hai giao cùng digest | 04/07/43/08/44/45 | PASS | NOT_VERIFIED |
| ID-6 | New assessment và predecessor | 14/18/20/37 | PASS | NOT_VERIFIED |
| ID-7 | Failure và snapshot isolation | 19/20/26/29/34/36–38 | PASS | NOT_VERIFIED |

#### W9-ID-1 — Double-submit

**Nguồn** · A.3 dòng 655, B.2 §25 đối chứng 1 và 8.
**Bằng chứng** · Class A/C.

Illustrative records:

```text
05(qI, intent=INTAKE, binding=B0)

39(qI,1,presented_binding=B0)
06(qI,1,CSV,a0)

04(d0,identity_ns=N,identity_token=D0)
07(r0,d0,a0)

39(qI,2,presented_binding=B0)
06(qI,2,CSV,a0)
```

| Điều kiện | Expected design behavior | Actual static finding |
|---|---|---|
| Cùng q, cùng binding, đã nhận | Trả r0 | 05.d→04.d→07.d xác định được receipt cũ |
| Cùng q, cùng binding, đang ghi | Trả trạng thái | 05.state và 39.disposition biểu diễn được |
| Hai event của cùng request | Có lịch sử riêng | PK39 và PK06 phân biệt theo e |
| Gửi lặp cùng delivery | Một receipt | U07(d) ngăn hai receipt cùng delivery |

**Payload conflict bắt buộc kiểm riêng**

```text
05(qI,binding=B0)
39(qI,3,presented_binding=B1,disposition=CONFLICT)
06(qI,3,CSV,a1)

B1 khác B0
```

C4 đối binding gốc với payload được trình, gồm các thành phần của request và context đã ràng buộc.

Kết quả cần có:

- Binding gốc B0 giữ nguyên.
- Event xung đột và payload B1 truy được.
- Không ghi đè receipt r0.
- Không dùng B1 để tiếp tục ý định đã ràng buộc với B0.
- Với assessment, cùng q nhưng khác manifest cũng đi vào nhánh conflict.

**Đối chiếu** · 05.binding, 39.presented_binding/disposition và 06(q,e,part) biểu diễn đủ hai payload và lịch sử xung đột.

**Kết quả tĩnh** · `PASS — STATIC DESIGN`.

Runtime còn cần kiểm cạnh tranh giữa hai lần submit và thời điểm ghi event.

#### W9-ID-2 — Streamlit rerun, refresh và mất UI session

**Nguồn** · A.3 dòng 181, 656.

```text
qI → d0 → r0
qA → g0 → (g0,1) → s0
```

C6 thực hiện lookup qua J06/J13. Người dùng đổi bộ lọc, mở lại tab hoặc khôi phục session sẽ đọc trạng thái được C4 lưu.

| Đối tượng | Thay đổi do thao tác đọc |
|---|---:|
| Delivery | 0 |
| Receipt | 0 |
| Run | 0 |
| Assessment version | 0 |
| Committed snapshot | 0 |
| Contribution | 0 |

Đây là expected delta của hợp đồng lookup thuần đọc.

Nếu UI phát lại event ghi đã xác nhận, C4 sử dụng request cũ và đối binding theo ID-1.

**Đối chiếu** · Model có đường lookup bền vững bằng 05/07/18–20/39 và bộ khóa snapshot. Việc hiển thị lại không đòi tạo thêm business entity.

**Kết quả tĩnh** · `PASS — STATIC DESIGN`.

Runtime còn cần kiểm Streamlit rerun và khôi phục sau mất session.

#### W9-ID-3 — Lost response after commit

**Nguồn** · A.3 dòng 657, B.2 §32.

Hai nhánh cần phân biệt:

| Tình huống | Đường truy phục hồi | Kết quả dự kiến |
|---|---|---|
| Receipt đã commit, phản hồi bị mất | qI→05.d→07.r | Trả đúng r0 |
| Snapshot đã commit, phản hồi bị mất | qA→18.g→19(g,t)→20.s | Trả đúng s0 đã chốt |
| Commit chưa xác định được kết quả | Tra lại trạng thái bền vững | Giữ chờ xác minh trước khi tạo attempt mới |

C4 kiểm lại binding, trạng thái và kết quả đã ghi. Cùng request đã hoàn thành dẫn về kết quả chốt hiện hữu.

**Đối chiếu** · U07(d), U18(q), U20(g,t) và partial U20(g) hỗ trợ phân biệt record gốc, attempt và kết quả cuối.

**Kết quả tĩnh** · `PASS — STATIC DESIGN`.

Cần runtime fault injection tại thời điểm commit thành công nhưng trước khi client nhận response.

#### W9-ID-4 — Safe retry after failure

**Nguồn** · A.3 dòng 182, 184, 658.

```text
18(g1,q1,m1,version_label=v1)

19(g1,1,state=FAILED,stop_at=J10,error=E1)
20(s1a,g1,1,state=DRAFT)

19(g1,2,state=RUNNING)
20(s1b,g1,2,state=DRAFT)
```

Trình tự trên chỉ hợp lệ sau khi writer của attempt 1 đã kết thúc hoặc được phục hồi an toàn.

| Trạng thái kiểm tra | Hành vi bắt buộc |
|---|---|
| Writer cũ còn hoạt động | Trả trạng thái đang chạy |
| Chưa xác định writer đã dừng an toàn | Giữ trạng thái cần recovery |
| Request hoặc manifest khác binding gốc | Ghi conflict |
| Attempt lỗi đã kết thúc an toàn, input hợp lệ | Cho phép attempt mới cùng q/g/m |
| Run đã có committed snapshot | Trả kết quả đã chốt |
| Hai yêu cầu retry đồng thời | Một writer kiểm lại trạng thái và quyền ghi |

Điều kiện khi attempt thứ hai thành công:

```text
19(g1,1) = lịch sử lỗi
19(g1,2) = attempt hoàn tất

20(s1a,g1,1) = generation chưa chốt
20(s1b,g1,2) = generation đã chốt

Số committed snapshot của g1 = 1
```

**Đối chiếu** · PK19(g,t) giữ hai attempt phân biệt. U20(g,t) bảo vệ một generation trên mỗi attempt. Partial U20(g) giới hạn một generation chốt/run. `19.error`, `stop_at`, `started`, `ended` giữ được lịch sử lỗi.

Điều kiện writer an toàn thuộc transaction protocol của C4. Các cột trạng thái và unique key chưa tự chứng minh writer cũ thực sự đã dừng.

**Kết quả tĩnh** · `PASS — STATIC DESIGN WITH RUNTIME OBLIGATION`.

TASK-004C đặc tả recovery protocol. TASK-004E đặc tả crash/retry/concurrency verification.

#### W9-ID-5 — Hai lần giao thật cùng digest

**Nguồn** · A.3 dòng 180, 659.

```text
01(a0,digest=H)

04(d1,N,D1,proof=P1)
04(d2,N,D2,proof=P2)

07(r1,d1,a0)
07(r2,d2,a0)

43(j1,r1)
43(j2,r2)

08(v1,r1,j1,locator=L)
08(v2,r2,j2,locator=L)

44(m0,r1,j1)
44(m0,r2,j2)

45(s0,v1)
45(s0,v2)
```

| Đối tượng | Giá trị minh họa |
|---|---:|
| Artifact nguyên byte | 1 |
| Delivery có proof độc lập | 2 |
| Receipt | 2 |
| Projection theo receipt | 2 |
| Raw position cùng nhãn hiển thị | 2 |
| Ledger member | 2 |

Điều kiện để công nhận hai lần giao là identity và proof phân biệt được. Khi chưa đủ căn cứ, giữ trạng thái cần xác minh.

Số Source Original, Candidate và business contribution tiếp tục phụ thuộc DEC-006/007.

**Đối chiếu** · U04 theo identity giao, U07 theo d, `U08(j,locator)` và PK44/45 giữ được đúng grain.

**Kết quả tĩnh** · `PASS — STATIC DESIGN`.

#### W9-ID-6 — New assessment cùng input

**Nguồn** · A.3 dòng 183, 660. B.2 initial §26.

```text
14(m0,p0,cutoff=T0)

18(g0,q0,m0,previous_s=NULL,version_label=v1)
20(s0,g0,1,COMMITTED)

18(g1,q1,m0,previous_s=s0,version_label=v2)
20(s1,g1,1,COMMITTED)
```

Ca minh họa sử dụng cùng bộ input đã ghim, cùng T và một ý định đánh giá mới được xác nhận. Khi cutoff hoặc tập input thay đổi, phải chọn manifest tương ứng.

| Đặc tính | v1 | v2 |
|---|---|---|
| Request | q0 | q1 |
| Run | g0 | g1 |
| Manifest | m0 | m0 khi còn phù hợp |
| Snapshot | s0 | s1 |
| Predecessor | Không có | s0 |
| Receipt đã nhận | Tái sử dụng | Tái sử dụng |
| Contribution | `(s0,kpi,measure,h)` | `(s1,kpi,measure,h)` |

**Predecessor verification**

- F18.3 dẫn về snapshot thực sự tồn tại.
- Predecessor được chọn phải là snapshot đã chốt, có quan hệ version phù hợp và rationale.
- C4 kiểm self-reference, vòng predecessor và phạm vi/version trước chốt.
- Uniqueness nghiệp vụ của scope/C/T/version được kiểm ở application/transaction layer theo B.2 §26.
- Partial U20(g) chỉ giới hạn kết quả chốt của từng run.
- Mỗi version có tập membership và contribution riêng để đọc lại.

**Đối chiếu** · 18.previous_s, 18.version_label, 18.rationale và 20.s hỗ trợ lịch sử này. Các bảng kết quả có khóa mang s.

**Kết quả tĩnh** · `PASS — STATIC DESIGN`.

W7/SC-05 tiếp tục là đối chứng Class B cho tình huống membership và evidence thực sự đổi giữa hai phiên bản.

#### W9-ID-7 — Failure giữa assessment và publication

**Nguồn** · A.3 dòng 184–186, 661.

Giả sử s0 là bản đã chốt. Assessment mới đang ghi vào s1.

```text
20(s0,COMMITTED)
29(s0,u0)
36(s0,KPI-03,B)
37(s0,KPI-03,B,h0)

20(s1,DRAFT)
26(s1,u1,dim)
29(s1,u1)

Dừng sau J10, trước hoàn tất J12.
```

| Thời điểm | Dữ liệu có thể tồn tại | Visibility hợp lệ |
|---|---|---|
| Trước J10 | s0 chốt, s1 draft | View nghiệp vụ s0 |
| Sau J10 | s1 đã có assessment | s0 và trạng thái kỹ thuật của s1 |
| J11/J12 chưa hoàn tất | Contribution s1 có thể thiếu | Chỉ s0 là bản chốt |
| Attempt s1 lỗi | Lịch sử error và draft | s0 tiếp tục đọc được |
| Retry hoàn tất TX3/TX4 | Generation mới đủ bộ | Chỉ đọc từng snapshot đã chốt độc lập |

Các phép ghép sai phải bị ngăn:

```text
29(s1,u1) + 37(s0,kpi,measure,h)
36(s1,kpi,measure) + 37(s0,kpi,measure,h)
34(s1,target) + 33(s0,input)
```

F34, F37, F38 sử dụng khóa ghép có s. Đối với những phép đọc xuyên nhiều relation, C4/C5 tiếp tục chịu trách nhiệm chọn đúng generation và trạng thái chốt.

**Publication isolation**

Một snapshot có thể hoàn thành kỹ thuật trong khi một số KPI còn withheld. C6 chỉ đọc hoặc xuất theo quyền publication của chính snapshot đó.

**Kết quả tĩnh** · `PASS — STATIC DESIGN WITH RUNTIME OBLIGATION`.

Chưa kiểm transaction isolation, crash recovery hoặc visibility qua SQLite connection thực.

<a id="s25"></a>

## 25. Carry-forward Findings and Open Questions

Hai sai khác về tham chiếu có cách đọc chuẩn đã được Reviewer xác nhận. Bốn finding Phase 3 và 13 câu hỏi nghiệp vụ vẫn mở, với thẩm quyền xử lý riêng.

### 25.1. Documentation Resolution Register

PO chấp nhận hai cách hiểu chuẩn của Reviewer. Hai mục dưới đây chỉ sửa tham chiếu tài liệu. Mô hình, khóa, số index và Business Rules giữ nguyên. Cột lịch sử không được dùng làm hướng dẫn tra cứu.

| ID · phân loại | Lịch sử đã thay thế | Định nghĩa hiện hành và căn cứ | Mục đã đồng bộ | AI và phần cần kiểm tiếp |
| --- | --- | --- | --- | --- |
| B3-DOC-01 · documentation discrepancy · LOW | B.2 initial §31 AP01 dòng 736, `U08(r,locator)` (superseded) | U08(j,locator). 07 → 43(r,j) → 08(j,locator), ghim theo 20 → 19 → 18 → 14 → 44(m,r,j). B.2 revised §§5–6, 10 và B.3 §27. | §§7–8, 11, 13, 16, 20, 22–24. FM-A-06/07/31, W1/5/7/9. | AI kiểm tĩnh §24.2. Hai projection cùng receipt vẫn phân biệt được. C/E kiểm đọc lại lịch sử. |
| B3-DOC-02 · documentation discrepancy · LOW | B.2 initial §31 AP08 dòng 743, `I06 34(s,input,target)` (superseded) | I06 34(s,input,input_attr,target,target_attr). Giữ I13 34(s,target,target_attr,edge_no). B.2 revised §§8.3, 10.3 dòng 462 và B.3 §9 dòng 237–238. | §§9, 11, 14, 20, 22–24. AP08, hai selector, basis và publication. | AI kiểm tĩnh S1–S8 tại §23.4. C/E kiểm đúng thuộc tính, cùng s và truy vấn khi có phần mềm. |

### 25.2. CF-004B-01–06

| ID | Yêu cầu | Bằng chứng mô hình và locator | AI tĩnh và bàn giao |
| --- | --- | --- | --- |
| CF-004B-01 | Tách export, delivery, receipt, occurrence | 03/04/07/43/08, W3/W7/W9 phân biệt export, giao, nhận, occurrence · §§7, 13, 24 | `PASS` · C/E kiểm retry và hai giao thật |
| CF-004B-02 | R-A trong ranh giới S2 | 01.bytes, R-A, 43–45 và 11 digest · §§12–13, 25 | `PASS` · C4/E kiểm lưu/restore đúng S2 |
| CF-004B-03 | Tách bằng chứng A/B/C/D | Tách A quy tắc, B expected, C phản ví dụ, D runtime · §§24–25, 29 | `PASS` · không có Class D mới |
| CF-004B-04 | FD và grain membership | 14 FD, associative PK, trường hợp `j→r`, controlled materialization §19 · §§8, 19 | `PASS` · E kiểm consistency và anti-join multiplication |
| CF-004B-05 | Group ↔ field hai chiều | 150 group–field, 86/86 FM/FLD, 410 cạnh, 78 output tuple · §§22–23 | `PASS` · giữ locator và hai chiều khi lập tài liệu sau |
| CF-004B-06 | Ràng buộc theo vòng đời | TX1–4, draft/failed/committed/withheld, W6/W9 · §§16, 18, 21 | `PASS` · E kiểm crash/isolation · PO kiểm trải nghiệm qua UAT |

### 25.3. Ngoại lệ kế thừa từ CHG-030

Phase 3 `DONE WITH APPROVED EXCEPTIONS`, TASK-003E `DONE WITH APPROVED EXCEPTION`, E-AC và P3-AC-03 `PARTIAL`, P3-AC-05 `NOT_VERIFIED`, P3-AC-01/02/04/06/07 `ACCEPTED`. REV-003E-11/12 và REV-003F-01–03 giữ `SATISFIED`. **OQ-F-01–13 đều OPEN.**

| Finding | Bằng chứng và phạm vi chưa xác minh | Thẩm quyền và điều kiện kiểm tiếp |
| --- | --- | --- |
| REV-003E-07 | 171 record g lấy lời của l do lập chỉ mục theo EV ID. Thiết kế phân biệt item/claim · actual lịch sử còn `OPEN` | Chủ phiếu và BA đối chiếu g/l, E giữ 171 record và dependency trong phạm vi cần kiểm. |
| REV-003E-08 | 88 record thiếu issuer riêng gồm 22 ADD, 61 REPLACE, 5 CONFLICT. Authority của từng lời cần kiểm riêng · `OPEN` | Chủ phiếu xác nhận issuer từng phần, E đối 22/61/5. Chưa xác nhận authority. |
| REV-003E-09 | SC-01a/v1/I.rc còn scope cơ sở và 9 lần ghi · view thực A-12/SC-01a có một header và một occurrence. Tổng số receipt ảnh hưởng chưa xác định · `OPEN` | Chủ nguồn và BA đối từng view, receipt và scope, E xác định phần ảnh hưởng. |
| REV-003E-10 | 59/59 snapshot của actual v3 ghi business `NOT_RUN` · chưa kiểm toàn trình membership, bốn output, KPI và publication · `OPEN` | PO cấp quyền kiểm độc lập riêng. E giữ điều kiện custody, khóa actual trước oracle. |

Các con số lịch sử là evidence kế thừa từ validation, không phải số record actual được chạy lại trong B.4. [Nguyên văn bốn finding và điều kiện mở lại · dòng 115](phase_3_validation_report.md) · [Quyết định Phase 3 · dòng 362](../project-management/phase_checklist.md)

### 25.4. OQ-F-01–13

Với mã có số thứ tự n, đối dòng 107+n của HAND, 723+n của FM, 455+n của DQ, 500+n của PACK, 147+n của VR, 168+n của HU và 560+n của A.3. Giữ owner, thẩm quyền và trạng thái nguồn. Cột Task nhận liên quan đến task thiết kế tiếp nhận, không cấp quyền thực hiện.

| OQ | Vấn đề | Thẩm quyền | Đích và constraint | Giới hạn và ảnh hưởng | Task nhận | Trạng thái |
| --- | --- | --- | --- | --- | --- | --- |
| OQ-F-01 | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | 08.literal, 12.issuer/effective_from/available, 25.status_map/status_norm/status_state, 34.rule_key. CK25, APP1 | Chỉ dùng MAP-D demo. Mapping nguồn thật thiếu dictionary bị chặn. R/T | C/D | OPEN |
| OQ-F-02 | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | 25.status_norm, 26.state, 29.dt/step/basis, 30.code. CK26/29/30, TX4 | Giữ MODEL_GAP khi áp dụng. Chặn kết luận cần cancellation policy chưa duyệt. R/E | C/D | OPEN |
| OQ-F-03 | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | 14.cutoff, 25.status_norm, 26.result, 29.basis. APP1 | Theo dõi tại T. Chặn suy quá hạn hoặc SLA mới. R/E | C/D | OPEN |
| OQ-F-04 | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | 18.version_label, 20.s, 36.publication, C6/J14–15. TX4 | Hai vai trò demo được phục vụ. Trách nhiệm bàn giao thực địa chưa xác lập. E/B | D/F | OPEN |
| OQ-F-05 | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | 01.a, 10.ev/locator, 11.item_locator, 12.c/issuer, 34.input. APP1 | Truy được phiếu demo và output. Chưa có cơ sở khẳng định bàn giao thực địa. E/T | D/F | OPEN |
| OQ-F-06 | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | 30.code/role, 32.l, 41.state/question/owner. CK30/41 | Bậc hiển thị theo catalog. Chặn suy thứ tự tác nghiệp hoặc SLA thực. E | D | OPEN |
| OQ-F-07 | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | 02.p/scope_root, 14.cutoff, 18.version_label, 20.s, 36.measure, 37.h. TX2/TX4, APP2 | Giữ từng báo cáo riêng khi chưa đủ bằng chứng hợp nhất. T/B | B/C/D | OPEN |
| OQ-F-08 | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | 03.src_version, 08.v, 12.c, 25.o/integrity_state, 28.f/state, 34.target_attr, 37.money/eligibility. APP1/TX4 | Giữ mọi bản và phần đã xác nhận. Chặn số đại diện hoặc residual phụ thuộc tranh chấp. R/T/B | B/C/D | OPEN |
| OQ-F-09 | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | 36.numerator/denominator/publication/withholding. CK36/TX4 | Giữ tỷ lệ chính xác. Hoãn riêng giá trị hiển thị phụ thuộc midpoint. B | C/D | OPEN |
| OQ-F-10 | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | 02.period_c, 14.cutoff, 18.previous_s, 25.business_date. TX2 | Dùng kỳ đối soát C. Chặn quy kết sang kỳ doanh thu hoặc hồi tố chưa duyệt. T/B | B/C/D | OPEN |
| OQ-F-11 | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | 08.literal, 12.c, 21.o, 25.o/k/integrity_state, 24.k, 34.input. APP1/APP2/TX3 | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn Candidate, gộp gốc hoặc suy trùng thật. R/E/T | B/C | OPEN |
| OQ-F-12 | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | 22.z, 26.result, 27.quantity/money, 28.txn_ref/item_ns/item_ref/money, 34.input. CK27/28, APP1 | Giữ phần độc lập có chứng cứ. Chặn Δ/r thiếu căn cứ và suy phí từ khoảng chênh. R/E/T/B | B/C/D | OPEN |
| OQ-F-13 | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | 08.literal, 12.c, 25.instant/zone/offset_literal/precision_literal/event/time_state, 27.elapsed. CK25/27, APP1 | Demo dùng DEC-005. Chặn tự gán loại sự kiện, timezone, precision và SLA thật. R/E/T/B | B/C/D | OPEN |

**Liên hệ với quy tắc và phép rà.** Số rút gọn dùng tiền tố cột. Các ca mang SC chỉ dùng đúng assertion của version đã freeze. F-04 và F-05 là phản ví dụ kỹ thuật.

| Mã | BR | DT-D | KPI | Ca nguồn | Đối chứng | Quan sát thiết kế |
| --- | --- | --- | --- | --- | --- | --- |
| F-01 | D-01 | 01/04 | 01 | D51/F16 | SC-12a thiếu S-P đúng sự kiện tại T | Giữ P UNKNOWN và U/S_UNKNOWN |
| F-02 | D-01/03 | 01/03 | 05/06 | D53/61/F16 | SC-12f thiếu policy/B | Biểu diễn được U/MODEL_GAP theo DT-D-01 |
| F-03 | D-01/03 | 04 | 06 | D45/59/F16 | SC-12e và SC-12b/T0 | Giữ PENDING theo tình trạng có hiệu lực tại T |
| F-04 | D-05/E-06 | 03/04 | 07 | D50/F20 | Người dùng mở báo cáo cuối kỳ | Đọc được bản chốt đúng K. Trách nhiệm nhận chính thức vẫn do BA/PO xác minh |
| F-05 | D-05 | 04 | 07 | D57/F20 | Có output demo nhưng chưa có chứng cứ nhận thực địa | Giữ locator và giới hạn bàn giao |
| F-06 | D-04/05 | 03/04 | 07 | D28/F06 | SC-08c có E_CONFLICT và T_OUT | Primary theo bậc hiển thị. Chưa cấp SLA xử lý |
| F-07 | E-01/06 | 01–06 | 01–07/13 | E44/F24 | SC-16c có scope chồng lấn và version khác nhau | Hai báo cáo riêng, không tự cộng member |
| F-08 | A-05/B-04/E-04 | 04 | 08–11 | E45/F07/11 | SC-03b và SC-08b | Giữ các phiên bản tiền, hai giả thiết residual và tình trạng tranh chấp |
| F-09 | E-07 | 01–06 | 02–06/13 | E37/F25 | SC-17b, `1/32 = 3,125%` | Giữ tử/mẫu chính xác, hoãn giá trị midpoint |
| F-10 | C-04/E-06 | 01–06 | 01–13 | E30/36/F18/19 | SC-11e, ngày I tháng 11, kỳ C tháng 12 | Giữ ngày mỗi phía và kỳ khai báo riêng |
| F-11 | A-01–05 | 03/04 | 01/08 | A08–17/F09–14 | SC-02a thiếu H, SC-03a có L/X | Phân biệt thiếu căn cứ ghép với trường hợp cùng gốc nguyên vẹn đủ chứng cứ |
| F-12 | B-01–05/E-04 | 03–05 | 08–11 | B26/E50/F15 | SC-08a và SC-08b | Một khoản được xác minh có thể tính · khoản mâu thuẫn giữ mở |
| F-13 | C-01–04 | 03/04 | 12/13 | C09/14/19/F04/18 | SC-11a thiếu zone | Giữ literal, Δt chưa đủ căn cứ, ngoài H |

### 25.5. Freeze và custody

DS-01/SC-00/v1 tại CHG-027, A-12, kỳ 12/2026, T = 2026-12-31T23:59:59+07:00. Có 18 occurrence cơ sở, 54 biến thể, 59 snapshot. Raw projection 59/59. Kiểm chứng nghiệp vụ độc lập 0/59. Expected/actual NOT_PERFORMED. Actual v1–v3 PARTIAL DELIVERY. Không có actual v4. Trong 206 UAT ID lịch sử, 52 có fixture trực tiếp và 154 chưa có fixture trực tiếp. Không nâng mức bằng chứng khi lập thiết kế.

Bảng nhận diện dưới đây kế thừa VR 28–42 và B.3 §26. Phép đối chiếu byte và fixture không thay kiểm chứng nghiệp vụ. Các walkthrough có đọc oracle. Việc kiểm độc lập sau này cần quyền riêng, clean input, isolation, manifest, receipt, khóa actual và quyền mở oracle.

| Thành phần | Byte | SHA-256 frozen |
| --- | --- | --- |
| CSV I | 556 | `833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92` |
| CSV P | 579 | `283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e` |
| Markdown | 96134 | `0b3bf235a38cc41a1411c53d69b54fd968de795204369094151316a1bc176270` |
| MANIFEST | 1373 | `bb8ee34b80191fecf0091fcbafbfa88338536e57b54149eb11a4f279094f677a` |
| RAW | 717 | `448cb415d5191e48ba46ae697c33e93e5114533e9ce41987f38982a6b0c26ecf` |
| EVIDENCE | 6222 | `8fd6e9246eea72f94f64bb0b09832f4f4684427de677802c787abb1af4a6b0c5` |
| SCENARIOS | 37812 | `f76717c392ccf715befbbf0214a2ed29c732b9dc68e7752f38bc8fbfebcd9f8f` |
| ORACLE | 28519 | `157ade3fef2881770d0120a0606dfd5a832b049404edef61b1cb50baff85b8a2` |
| clean | 46124 | `8f4d67a8a781279112228c7b471afa336ea96233c2bb4a7bf63df7a0eb540ab3` |
| delivery | 47259 | `118ea8c19475c59a916368cfecb986d2c0e6afe82adcfe10d54115928a3ab060` |
| Raw scenario index | 8583 | `f852fef68311362716d0f210016caafe691ccd3de872faa7241766118612529b` |

<a id="s26"></a>

## 26. Dependencies and Handoff

Các hợp đồng này giải thích cách các thành phần của A.3 sử dụng mô hình. Bàn giao chỉ xác định đầu vào của các task sau.

### 26.1. Interface-to-Model Matrix

A.3 §8 giữ hợp đồng thiết kế. Với dữ kiện của snapshot, producer và consumer dùng cùng K,s và manifest ghim. Tiếp nhận dùng định danh giao và request trước khi có s. C4 giữ lịch sử và trả trạng thái kỹ thuật khi thiếu ngữ cảnh đọc.

| Giao tiếp · producer → consumer | Grain, dữ liệu, locator và nhánh thiếu |
| --- | --- |
| J01 Chủ I→C1 | CSV/khai báo I mỗi export/giao, 01/03/04/07/43 · thiếu I ghi expected slot |
| J02 Chủ P→C1 | Tương tự phía P · receipt chỉ cho file thực nhận, header-only khác vắng |
| J03 Chủ chứng từ/BA→C1 | Document/version/item/claim 09–13, scope 02/40 · issuer thiếu hoặc conflict vẫn giữ bản |
| J04 Nhân viên→C6 | Gói/chọn version theo request 05/06/39 · thiếu context giữ preview/yêu cầu xác minh |
| J05 Chuyên viên→C6 | Chọn `s,u,code,l` ở 23/30–32 · lookup sai version trả không có đối tượng |
| J06 C6→C4 | Intent/binding, manifest, run/lookup ở 05/14/18/39 · retry không thêm giao |
| J07 C1→C4 | Byte, evidence, receipt/inventory theo lần giao, 01–13/43–44 · sai digest/scope có lỗi và locator |
| J08 C4→C2 | Manifest, raw, claim, expected/received ở 14–17/40/42–44 · P vắng là trạng thái đầu vào |
| J09 C2→C3 | 21–25/45, object/Unit/Candidate, raw hold và căn cứ · giữ nhóm cạnh tranh/phần ngoài |
| J10 C3→C4 | 26–35/41 theo Unit×chiều/cặp/site · orphan hoặc thiếu invariant chốt giữ attempt dở |
| J11 C4→C5 | `s` nhất quán, I/Q/O, receipt, ledger, predecessor · thiếu nghiệp vụ đi cùng assessment |
| J12 C5→C4 | 36–38 và 34 theo measure/member · đối membership trước chốt, giữ lý do withheld |
| J13 C4→C6 | Lookup đúng `s`, view được phép, receipt/error/trace · bản dở chỉ hiện trạng thái kỹ thuật |
| J14 C6→Nhân viên | Results/Summary/Trace và export cùng K · giữ nhãn phần quan sát/cờ chặn |
| J15 C6→Chuyên viên | Exception List, primary/additional, site, note và basis theo `s` · giữ câu hỏi mở |
| J16 C6→C1 | Request xác nhận gói, payload và căn cứ giao ở 05/06/39→04/07 · thiếu identity giữ pending |

### 26.2. Hợp đồng bàn giao khi có quyền

| Task | Bàn giao theo thiết kế và giới hạn |
|---|---|
| TASK-004C | Table/column contracts, input BR/DQ và phép chuyển, grain/khóa, đơn vị nhất quán, retry state, manifest, snapshot, contribution. C sở hữu trình tự xử lý và recovery chi tiết. |
| TASK-004D | Hợp đồng view/access cho bốn output, display fields, drill-down tới raw/claim, chọn scope/version, lỗi/missing/invalid/zero, publication và export lineage. |
| TASK-004E | Ca kiểm FK, NULL, exact VND, leading zero, khứ hồi thời gian/byte, join correctness, snapshot isolation, backup/restore, retry/crash, custody, finding và phần chưa có fixture. |
| TASK-004F | Hai chiều crosswalk của 86 FLD/86 FM/410 cạnh/66 output fields, tuple T/G, evidence P4-AC-02, version thiết kế, 4 finding/13 OQ, giới hạn và điều kiện gate. |

Các task nhận dùng B.4 v1.0 kèm định danh trong báo cáo. C/E nhận thêm AP01 với hai j và AP08 với hai selector, kiểm quyền sử dụng của member, đọc lịch sử sau lỗi và snapshot cô lập. F kiểm lại coverage P4-AC-02 trên cùng phiên bản, không kế thừa kết quả nghiệm thu.

<a id="s27"></a>

## 27. Acceptance Criteria Verification

**AC của task theo Final Revised PLAN Phase 4 §9, áp dụng cho tập đã chốt.** Bao phủ 14/14 nhóm, 86/86 field, 86/86 mapping và 66 trường đầu ra. Trong một snapshot, một occurrence thuộc 0..1 Candidate, mỗi Candidate có 1..n occurrence cùng phía và thuộc đúng một Unit. BA/PO lần cả hai chiều, gồm occurrence chưa gán, hai lần nhận cùng gốc, hai claim chung EV ID và membership đổi giữa hai snapshot. Chặn đóng khi khóa có thể ghi đè claim, làm mất locator hoặc khiến bản cũ không đọc lại được. PO quyết định cách lưu tiền và thời gian trên nền tảng đã duyệt.

Điều kiện tối thiểu của tập Candidate trong AC áp dụng cho bản committed theo xác nhận PO. Draft áp dụng §8. Kết quả AI dưới đây giới hạn ở khả năng biểu diễn và kiểm tra tài liệu. Các vế nghiệm thu của PO chưa thực hiện.

| AC · căn cứ | Phương pháp | Điều kiện kiểm | Locator, người rà và nghĩa vụ | Kết quả AI và giới hạn | PO |
| --- | --- | --- | --- | --- | --- |
| B-AC-01 · “14/14 nhóm” | So inventory nhóm với nguồn, ERD, grain, owner, PK/FK và optionality hai đầu. | 14 nhóm có disposition và đường quan hệ nhất quán. FAIL nếu thiếu nhóm/cạnh hoặc định nghĩa grain mâu thuẫn. | §§5–11 · Reviewer đối cạnh. PO rà nghĩa đối tượng. | PASS · G01–14, R01–24 và 110 FK có chiều đọc, nguồn và grain. R05/R06 tại TX3 giữ occurrence → Candidate 0..1. Candidate có 0..n occurrence và 0..1 Unit ở draft, 1..n occurrence cùng phía và đúng 1 Unit khi committed. Kiểm row ngay cả ở draft, Scope Unit rỗng cần căn cứ riêng. | PENDING |
| B-AC-02 · cardinality và “occurrence chưa gán, hai lần nhận cùng gốc” | Rà raw/receipt/Original/Candidate/Unit theo W1, W3–W5. | Bảo toàn literal/byte/locator, 0..1, 1..n cùng phía, đúng một Unit/Candidate và Scope Unit rỗng có căn cứ. FAIL nếu mất occurrence hoặc tạo Unit giả. | §§7–9,13,15,24 · Reviewer chọn hai chiều. PO thực hiện U1/U2. | PASS · W1/3/4/5/7/9, 43–45 và §24.2 phân biệt hai lần giao, projection, chưa gán và Scope Unit. | PENDING |
| B-AC-03 · “hai claim chung EV ID” và chặn ghi đè | Rà version/item/claim/issuer, authority, effectivity, nhiều phiếu trên một khoản. | Hai lời vẫn đọc riêng, issuer thiếu vẫn hiện, fee không nhân. FAIL nếu ghi đè, tự chọn phiếu mới hoặc nhân tiền. | §§14–15,18,24 · Reviewer W2/W10. PO U4/U7. | PASS · W2/W10 và §23.4 giữ hai lời cùng EV, trạng thái issuer và số lần tính khoản. | PENDING |
| B-AC-04 · “PO quyết định cách lưu tiền và thời gian” | So representation trên SQLite, precision, range, NULL, coercion và round-trip theo W11. | Có quyết định PO ghi rõ phương án, phạm vi, giới hạn. FAIL nếu thiếu một quyết định, sai VND, mất literal, sai sự kiện hoặc sai biên giây. | §§10–13,24 · Reviewer kiểm trade-off. PO U3 đối hai quyết định đã duyệt. | PASS · R-A/M2/T1 đã được PO quyết định. W11 giữ biên, literal và precision. Khứ hồi thực chưa kiểm. | PENDING |
| B-AC-05 · “membership đổi giữa hai snapshot”, “bản cũ … đọc lại được” | Lần manifest, predecessor, request/receipt/run/attempt và trạng thái chốt, W7/W9. | Đọc riêng cả hai bản và trace input khi retry. FAIL nếu trộn version, nhân receipt/contribution, hoặc công bố bản dở. | §§16,21,24 · Reviewer rà nhận dạng và lỗi. PO U5. | PASS · W7/W9, predecessor, binding, một writer và chốt cùng s. Chưa thử crash. | PENDING |
| B-AC-06 · coverage field/mapping/output và P4-AC-02 | So 86 FLD, 86 FM, 410 cạnh, 66 field trực tiếp, 4 output · kiểm tuple T/G và truy ngược mọi cấu phần vật lý. | Có tập nguồn/đích, sai khác thiếu/thừa/trùng/sai loại bằng 0 ở phạm vi bắt buộc. FAIL cả khi đủ tổng nhưng nhầm tuple hoặc bỏ field dẫn xuất. | §§22–23,27 · Reviewer tái đối tập. PO U8, F kiểm cấp phase sau. | PASS · §§22–23 bảo toàn 86 producer/target, 410 cạnh, 78 tuple cho 66 field và cả loại T/G. F còn kiểm cấp phase. | PENDING |
| B-AC-07 · “BA/PO lần cả hai chiều”, A.3 DQ/KPI | Dùng W1–W12 kiểm 11 DQ/16 subcheck, 13 KPI, sáu chiều, reason/vị trí, coverage và publication. | Mỗi phép rà có grain, locator, căn cứ và giới hạn. FAIL nếu join nhân Unit/khoản, không truy được basis, thiếu nguồn thành zero hoặc mất cờ chặn. | §§15–18,23–24 · Reviewer tự lần. PO U3/U6/U7. | PASS · §§15–18, W1–12 giữ 16 subcheck và 13 KPI, chỉ ra grain và publication. UI/export chưa thực chứng. | PENDING |
| B-AC-08 · “verification và UAT”, gate handoff | Đối 4 finding/13 OQ với thiết kế, kiểm phiếu UAT và handoff C–F trên cùng version. | Sẵn sàng trình khi đủ phiếu/locator. Nghiệm thu cần kết quả HUMAN UAT và quyết định PO. FAIL nếu nâng trạng thái bằng chứng, thiếu owner hoặc chưa có quyết định task. | §§25–29 · Reviewer kiểm mức bằng chứng. PO thực hiện U1–U8 và ACCEPT/REWORK. | PARTIAL · Đủ bốn finding, 13 OQ, handoff và tám phiếu. Thiếu HUMAN UAT và quyết định của PO. | PENDING |

P4-AC-02 tiếp tục PENDING. B-AC accepted 0/8. Xem báo cáo AI Verification của phiên bản này để đối tập, số dòng và SHA-256 thực tế.

<a id="s28"></a>

## 28. HUMAN UAT Evidence

**Chưa thực hiện HUMAN UAT.** Tám phiếu của B.4 v1.0 dành cho BA/PO sau ChatGPT Deliverable Review và quyền riêng của PO. Các cột kết quả và nhận xét do PO ghi. Mở đúng file có SHA-256 trong báo cáo AI. Các W ở §24 và S ở §23.4 là locator trong tài liệu này.

| Phiếu · vai trò | Mục tiêu và thao tác | Nguồn cần mở | PASS khi thấy | FAIL khi | Kết quả PO | Nhận xét PO |
| --- | --- | --- | --- | --- | --- | --- |
| U1 · Nhân viên đối soát/BA | W1, W3, B §§8–9,13. Lần từ I/2 đến raw, export và receipt. | SC-00, SC-03a, AP01 và §24.2 | Phân biệt hai lần giao, giữ `0012`, byte và locator gốc. | Mất byte, 00, receipt hoặc chọn sai j. |  |  |
| U2 · BA/chuyên viên | W3–W5, B §§7–9,15. Đi hai chiều giữa occurrence, Candidate, Unit và chứng từ. | SC-03a/b, Q1/O1, SC-19a, TX3 | Nhìn rõ cardinality, nhóm cạnh tranh, Q1/O1 và I/2 chưa gán. | Ép Unit cho raw hold, bắt đủ member quá sớm hoặc để Candidate rỗng khi chốt. |  |  |
| U3 · BA/PO | W2/W11, B §§12,15,24. Rà quyết định cách lưu tiền/time cùng các biên. | DEC-003–005, SC-08a, SC-10/11 | Exact VND, dấu, zero/unknown, UTC/precision và hai quyết định PO có căn cứ. | Ép float, làm tròn trước so, sai biên hoặc coi thiếu bằng 0. |  |  |
| U4 · Chuyên viên rà ngoại lệ | W10, B §14. Mở document, item, claim, issuer và hiệu lực tại T. | EV-013, VR 115–116, AP08 S1–S8 | Tìm lại cả g và l, giữ issuer thiếu và phần kết luận còn mở. | Ghi đè g/l, điền issuer hoặc lẫn selector giải thích. |  |  |
| U5 · Nhân viên/BA | W7/W9, B §§16,21. Chọn v2, quay về v1 rồi tra retry. | SC-05 và A.3 655–661 | Phân biệt request/receipt/run/attempt, manifest, predecessor và bản chốt. | Tạo giao khi rerun, mất v1 hoặc hiển thị bản dở. |  |  |
| U6 · Chuyên viên | W4/W8, B §§15,18,23. Đi từ Exception List qua reason/position đến basis và raw. | X1, SC-14a, FM-D-07–11 | Giữ một Unit, đủ mã/vị trí, issuer và chiều độc lập. | Nhân Unit, mất vị trí hoặc không tìm được basis. |  |  |
| U7 · Nhân viên/BA | W2/W6/W12, B §17. Mở tử/mẫu, member thiếu và contribution. | KPI-10, SC-08a, SC-15b | Không nhân khoản/Unit, coverage có căn cứ, UI/export giữ giới hạn công bố. | Nhân claim, mất coverage hoặc đọc withheld thành 0. |  |  |
| U8 · BA/PO | B §§22–29, RTM và handoff Phase 3. Chọn một FLD, một thành phần vật lý, một finding và OQ để lần ngược. | RTM 40–92 và 144–229, HU 152–181 | Có nguồn, đích, điều kiện còn mở, owner và task nhận. Chỉ ra phần chưa thực chứng. | Không có cạnh ngược, locator, chủ thể hoặc ranh giới bằng chứng. |  |  |

<a id="s29"></a>

## 29. Limitations and Deferred Decisions

B.4 ghi thiết kế đã hợp nhất và kết quả AI ở cấp tài liệu. Các mã nhận diện báo cáo hội thoại do PO/Reviewer cung cấp, không có căn cứ xác minh byte gốc của các bản xuất đó. Kết luận Reviewer về B.3 áp dụng cho B.3. B.4 còn chờ rà độc lập.

| Phần còn thiếu | Rủi ro và bằng chứng cần có | Chủ thể nhận |
| --- | --- | --- |
| Thực thi trên SQLite/Python | Kiểm FK từng connection, composite NULL, encode/decode, giới hạn driver, exact VND, số âm và UTC có phần lẻ. | C/E và giai đoạn triển khai có quyền |
| Tính bền vững | Kiểm writer, lỗi giữa J10 và J12, restart, rollback, retry, đọc lịch sử và backup/restore byte, projection và manifest. | C/E |
| Hiệu năng, vận hành | Cần workload để đánh giá index, lưu trữ BLOB, quy mô lịch sử, retention, journal và cơ chế khóa. Không đặt SLA mới. | E và PO |
| Consumer | Thử drill-down cả hai chiều, file xuất đúng phiên bản, coverage, giới hạn công bố và bảo toàn ID. | D/E |
| Các câu hỏi nguồn thật | Dùng §25 làm ranh giới. Mở rộng model, quy tắc, fixture hoặc kiểm độc lập cần quyết định riêng. | BA, chủ nguồn và PO |
| Nghiệm thu | Đối cùng bản thiết kế, thực hiện U1–U8 khi được phép và ghi quyết định riêng cho từng AC. | ChatGPT Reviewer, sau đó Human PO/BA |

Không có kết quả runtime, evidence Class D mới hoặc nghiệm thu HUMAN UAT trong tài liệu này. Việc ghi sổ quyết định, đóng TASK-004B và mở task kế tiếp thuộc quyền PO.
