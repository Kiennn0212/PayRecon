# PayRecon · F-D2 — Design HUMAN UAT and Handoff

**TASK-004F · Phase 4 · F.4 v1.0 · CHG-037 · 29/12/2026**

> Bản trình ChatGPT Independent Final Deliverable Review. Human PO chưa nghiệm thu TASK-004F. HUMAN UAT cần quyết định riêng.

**Dành cho người rà** · [Kiểm phiên bản](#fd2-03) · [Điều kiện bắt đầu](#fd2-06) · [Chọn vai trò](#fd2-07) · [Tìm phiếu](#fd2-10) · [Điểm đang mở](#fd2-14) · [Quyền quyết định](#fd2-19)

<a id="muc-luc"></a>

**Mục lục**

| Mục | Nội dung |
| --- | --- |
| 01 | [Document Control](#fd2-01) |
| 02 | [Purpose and HUMAN UAT Authority](#fd2-02) |
| 03 | [Accepted Baseline and F-D1 Reference](#fd2-03) |
| 04 | [Business Roles and Responsibilities](#fd2-04) |
| 05 | [Business Outputs and Reading Guide](#fd2-05) |
| 06 | [Walkthrough Entry Criteria](#fd2-06) |
| 07 | [Role-to-Output Coverage](#fd2-07) |
| 08 | [Six Mandatory Walkthrough Groups](#fd2-08) |
| 09 | [HUMAN UAT Procedure](#fd2-09) |
| 10 | [Proposed HUMAN UAT Forms](#fd2-10) |
| 11 | [Expected Observations and Negative Cases](#fd2-11) |
| 12 | [KPI and Publication Review Guide](#fd2-12) |
| 13 | [Evidence Limitations and Historical Exceptions](#fd2-13) |
| 14 | [Findings, Open Questions and Carry-forward](#fd2-14) |
| 15 | [Task Acceptance Decision Record](#fd2-15) |
| 16 | [Phase AC Decision References](#fd2-16) |
| 17 | [Rework and Regression Procedure](#fd2-17) |
| 18 | [Phase 5–8 Handoff Register](#fd2-18) |
| 19 | [Task Closure and Phase Closure Gates](#fd2-19) |
| 20 | [Residual Risks and PO Decision Areas](#fd2-20) |

<a id="fd2-01"></a>

## 01. Document Control

**F-D2 · Sổ hướng dẫn PO/BA rà thiết kế**. Codex chuẩn bị 12 phiếu chưa sử dụng. Tất cả vùng trả lời để trống. Trạng thái bản trình không thay đổi hồ sơ governance. Xem [F-D1 §01](phase_4_design_traceability_and_validation.md#fd1-01) cho định nghĩa và [F-D2 §03](#fd2-03) để nhận đúng bản.

Đọc nhanh theo vai trò ở [F-D2 §07](#fd2-07). Mở phiếu, đi đến snapshot trong F-D1, đọc đúng dòng W rồi quay về điều kiện trên phiếu. Các con số là mốc của tình huống thiết kế. Kết quả người rà chỉ được ghi riêng theo quyền sau này, không viết vào bản khóa.

[Về mục lục](#muc-luc)

<a id="fd2-02"></a>

## 02. Purpose and HUMAN UAT Authority

Mục tiêu là xác định người dùng có thể giải thích một kết quả, lần về bằng chứng và nhận ra khi nào phải hoãn công bố hay không. Chỉ đọc tài liệu và wireframe. Chưa có quyền mở dữ liệu niêm phong, thực thi sản phẩm, lập actual, đối oracle, diễn tập kích thích lỗi hay chạy HUMAN UAT.

Codex kiểm tài liệu. ChatGPT Reviewer rà độc lập. Human PO cấp quyền, quyết định phạm vi, xử lý vướng mắc và nghiệm thu. Không lấy kết quả UAT A–E thay cho FU01–12.

[Về mục lục](#muc-luc)

<a id="fd2-03"></a>

## 03. Accepted Baseline and F-D1 Reference

**F-D1 · F.4 v1.0 · CHG-037** · [Mở bản tích hợp](phase_4_design_traceability_and_validation.md) · 441102 byte UTF-8 LF. SHA-256 raw bytes của F-D1 là `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679`.

Đối F-D2 F.4 v1.0 bằng digest trong báo cáo khóa ngoài tài liệu. Khi thu kết quả trên bản ghi được phép, đối cả hai digest trước khi điền, giữ nguyên hai tệp đã khóa. Sai một byte thì tạm dừng và xác định phiên bản. Đối 29 nguồn và quyền tại [F-D1 §04](phase_4_design_traceability_and_validation.md#fd1-04) và [F-D1 §03](phase_4_design_traceability_and_validation.md#fd1-03).

Human PO đã nhận F.3 cùng giới hạn, duyệt CF-004F-03. CK L413–440 giữ Phase 4 IN_PROGRESS, A–E DONE, F NOT_STARTED, 7 P4-AC PENDING. DEC-008 R1, DEC-009 S2, R-A/M2/T1, C, DD1 và ED theo F-D1 §03. Không có quyết định đóng F hoặc phase.

| Mã | Thiết kế | Khóa byte A–E tại CHG-037 |
| --- | --- | --- |
| A | [phase_4_solution_architecture.md](phase_4_solution_architecture.md) | 471c5e204656649ddf17c8a1acd1eb049a951098b37c169705627f68599b4565 |
| B | [phase_4_data_model_design.md](phase_4_data_model_design.md) | 984ccb048a625fc4a0dd4c19757b7ed59c373a1619f8dd91246f42b2ce381f38 |
| C | [phase_4_pipeline_and_reconciliation_design.md](phase_4_pipeline_and_reconciliation_design.md) | b3ac090defd5f725faf37d10a921e604ca251093e2f4bc35ce3dedf6bf603445 |
| D | [phase_4_ui_and_reporting_design.md](phase_4_ui_and_reporting_design.md) | 8bd23fc2a133084423f806962a14702aa4d760d9813adf3f39549394cd7ec825 |
| E | [phase_4_verification_strategy.md](phase_4_verification_strategy.md) | 0e85c5eb550b714b485e441c3e942d88de5179c72099fb3b64ae3ab72a14c50e |

[Về mục lục](#muc-luc)

<a id="fd2-04"></a>

## 04. Business Roles and Responsibilities

**NV · Nhân viên đối soát** xác định kỳ, nguồn thực nhận, trường hợp bất thường và việc cần bổ sung. NV phải chỉ ra chỗ dừng khi không đủ căn cứ.

**CV · Chuyên viên phân tích** kiểm lại claim, issuer, basis, cạnh tranh, member, contribution và điều kiện công bố. CV cần chỉ ra đường ngược đến từng vị trí.

Hai vai trò mô phỏng không tự cấp quyền sửa giao dịch hay phê duyệt. Giữ bộ lọc, snapshot và quyền hiện có khi quay lại từ chi tiết. Xem [F-D1 §06](phase_4_design_traceability_and_validation.md#fd1-06) và [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16).

[Về mục lục](#muc-luc)

<a id="fd2-05"></a>

## 05. Business Outputs and Reading Guide

Giữ mã giao dịch là chuỗi kể cả số 0 đầu. Tiền theo VND chính xác. Ghi rõ timezone của dữ liệu trước khi đọc Timing. Bộ lọc chỉ thay đổi khung xem.

| Đầu ra | Câu hỏi mở đầu | Đường kiểm tiếp |
| --- | --- | --- |
| R · Reconciliation Results | Tại sao Unit có outcome này? | [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) → [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) → basis và member |
| E · Exception List | Đang nhìn một Unit, một code hay một site? | [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) → [P/A/V, claim và site](phase_4_design_traceability_and_validation.md#members) |
| T · Source Traceability | Literal nào, ở bản nào, chứng từ nào? | [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → AP01 và AP08 → [F-D1 §09](phase_4_design_traceability_and_validation.md#fd1-09) |
| B · Business Summary | Tử, mẫu và phần chưa xác minh là gì? | [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) → [MEAS](phase_4_design_traceability_and_validation.md#meas) → [F-D2 §12](#fd2-12) |

Tra yêu cầu theo [F-D1 §08](phase_4_design_traceability_and_validation.md#fd1-08) rồi đi ngược theo [F-D1 §21](phase_4_design_traceability_and_validation.md#fd1-21). Nếu Summary cho thấy số quan sát, phải tìm được cả điều kiện để cấp hoặc hoãn số đủ kỳ.

[Về mục lục](#muc-luc)

<a id="fd2-06"></a>

## 06. Walkthrough Entry Criteria

**Chưa mở HUMAN UAT.** Theo Z04 L2385–2396, chỉ bắt đầu khi đủ toàn bộ điều kiện dưới đây.

- Hai bản F đã được xác định phiên bản.
- AI Verification đã thực hiện trên đúng bản.
- ChatGPT Independent Review đã hoàn tất và các revision cần thiết được xử lý.
- PO đã được cung cấp đầy đủ limitation.
- Không còn blocker khiến người dùng không thể thực hiện walkthrough có ý nghĩa.
- Human PO cấp quyền HUMAN UAT.

Khi có thể bắt đầu, cần hai bản đúng digest, nguồn truy cập được, phạm vi synthetic, quyền đọc đúng vai trò và chỗ lưu kết quả ngoài bản khóa được PO chỉ định. Nếu thiếu nguồn hoặc có mâu thuẫn, nêu ID, hai locator và tác động, tạm dừng phần liên quan.

[Về mục lục](#muc-luc)

<a id="fd2-07"></a>

## 07. Role-to-Output Coverage

Đối D L7099–7106 và [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16). Mỗi ô vai trò × đầu ra có ít nhất một phiếu. WF trỏ đến wireframe D. Đọc theo nhánh có điều kiện, không coi danh sách màn hình là một chuỗi click bắt buộc. W là [frozen pack](phase_3_synthetic_verification_pack.md), KP là [KPI Dictionary](phase_2_kpi_dictionary.md).

| JR | Vai trò và đầu ra | Vùng theo D | Điểm mở wireframe | DW | Nguồn | Trace F-D1 | Phiếu |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JR01 | NV / Results | 06T/D,07O/S/M | [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07) | 05,07,10,23 | W249,253,352–353 | [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) | [FU01](#fu01), [FU03](#fu03), [FU11](#fu11) |
| JR02 | NV / Exception | 04T,08R,09Q,10L | [WF04](phase_4_ui_and_reporting_design.md#wf04), [WF08](phase_4_ui_and_reporting_design.md#wf08), [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) | 12,13 | W335,374–375,381–386 | [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) | [FU09](#fu09) |
| JR03 | NV / Trace | 03R/L,04A,10P hoặc 06→07T→10 | [WF03](phase_4_ui_and_reporting_design.md#wf03), [WF04](phase_4_ui_and_reporting_design.md#wf04), [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), [WF10](phase_4_ui_and_reporting_design.md#wf10) | 01,05,20,21 | W193,346,371 | [F-D1 §12](phase_4_design_traceability_and_validation.md#fd1-12) | [FU05](#fu05), [FU11](#fu11) |
| JR04 | NV / Summary | 11C/W/B/R,V12 | [WF11](phase_4_ui_and_reporting_design.md#wf11), [WF12](phase_4_ui_and_reporting_design.md#wf12) | 14,15,18,23 | W315–327 | [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) | [FU07](#fu07) |
| JR05 | CV / Results | 06F/T → 07I/P/S/O/T → 10 theo evidence. V08 conditional, V09 khi applicable | [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), [WF10](phase_4_ui_and_reporting_design.md#wf10) | 06,08,09,24 | W193,346 | [F-D1 §12](phase_4_design_traceability_and_validation.md#fd1-12) | [FU06](#fu06) |
| JR06 | CV / Exception | 08P/T/D,09O/R/E | [WF08](phase_4_ui_and_reporting_design.md#wf08), [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) | 06,08,11,12 | W352–354,381–386 | [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) | [FU04](#fu04), [FU10](#fu10) |
| JR07 | CV / Trace | 09T,10K/P/U/B | [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) | 07,11,20,21 | W46–51,249,253,371–372 | [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) | [FU02](#fu02), [FU10](#fu10), [FU12](#fu12) |
| JR08 | CV / Summary | 11R,V12,13D,WF11A–C | [WF11](phase_4_ui_and_reporting_design.md#wf11), [WF12](phase_4_ui_and_reporting_design.md#wf12), [WF13](phase_4_ui_and_reporting_design.md#wf13) | 11,15,16,17,19 | KP424–449, W315–327,376–380 | [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) | [FU08](#fu08), [FU12](#fu12) |

JR05 bắt đầu tại V06. V08 chỉ khi thuộc population (W chỉ X1,U1,Q1). Không đi thẳng 08D → V07. Dùng V09/V10 khi có liên kết, 09T khi phù hợp hoặc tìm lại ở V06. U03-A–C theo DW06, D/E theo DW24. DW17/19 có NV và CV, U13 chỉ CV. Đối D L606,7233 thay cho đọc tắt. EX-B chỉ xuất phần được phép, kèm context, coverage, version và restriction. Kiểm quyền hiện hành cả khi đọc lịch sử. Không đổi binding đã ghim.

[Về mục lục](#muc-luc)

<a id="fd2-08"></a>

## 08. Six Mandatory Walkthrough Groups

Mỗi nhóm có một phiếu NV và một phiếu CV. Các câu hỏi sau dùng để lần bằng chứng tại [F-D1 §22](phase_4_design_traceability_and_validation.md#fd1-22). Xem [F-D2 §11](#fd2-11) để phân biệt điều mong đợi, phản ví dụ và phần chưa kiểm.

<a id="group-01"></a>

### F-W01 · Direct S1 và bridge F1

[F-W01](phase_4_design_traceability_and_validation.md#f-w01) · [FU01](#fu01) và [FU02](#fu02)

[S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1 · W L249,253 và §6, C §§11–20, D §§14–18

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Vì sao một cặp khớp trực tiếp, một cặp được giải thích bằng cầu nối? |
| Người rà phải chỉ ra | Hai nguồn, Candidate, Unit, basis, M/F/J, residual và contribution |
| Phản ví dụ | Đổi basis, thiếu Fee, nhầm item hoặc cộng hai lần |
| Điều kiện PASS đề xuất | Lần đúng đường và giải thích được điều kiện kết luận |
| FAIL đề xuất | Chỉ nhìn số cuối hoặc dùng amount khác basis |
| Chưa kiểm | Phép tính trên phần mềm thực tế |

S1 dùng Δ trực tiếp. F1 phải truy ngược phần giải thích qua IT-027 và EV-042.

<a id="group-02"></a>

### F-W02 · Fee và Adjustment tranh chấp

[F-W02](phase_4_design_traceability_and_validation.md#f-w02) · [FU03](#fu03) và [FU04](#fu04)

[S20](phase_4_design_traceability_and_validation.md#s20) SC-08b/v1, [S21](phase_4_design_traceability_and_validation.md#s21) SC-08c/v1, [S22](phase_4_design_traceability_and_validation.md#s22) SC-08d/v1 · W L352–354, SC-08b/c/d, C §§14–18

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Vì sao phí còn tranh chấp mà giao dịch có thể có ngoại lệ độc lập? |
| Người rà phải chỉ ra | Claim, issuer, hiệu lực, phần tiền mở, Timing và outcome basis |
| Phản ví dụ | Tự chọn một phiếu hoặc xóa ngoại lệ Timing |
| PASS đề xuất | Phân biệt được từng căn cứ và phần bị chặn |
| FAIL đề xuất | Ghép claim thiếu authority hoặc tự chốt residual |
| Chưa kiểm | Phân xử chứng từ thực địa |

Tách conflict Fee ở S20–21 và conflict J ở S22. Xem Timing độc lập trước khi đọc outcome.

<a id="group-03"></a>

### F-W03 · Hai lần nhận và lịch sử SC-05

[F-W03](phase_4_design_traceability_and_validation.md#f-w03) · [FU05](#fu05) và [FU06](#fu06)

[S13](phase_4_design_traceability_and_validation.md#s13) SC-05/v1, [S14](phase_4_design_traceability_and_validation.md#s14) SC-05/v2 · SC-05, W L193,346, B §§13,16, C §§21–24

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Khi nào hai occurrence được tính chung một Candidate? |
| Người rà phải chỉ ra | Receipt, locator, G/L/X, membership t0/t1 và predecessor |
| Phản ví dụ | Cùng digest nên gộp ngay hoặc ghi đè bản cũ |
| PASS đề xuất | Đọc lại đúng hai phiên bản và chỉ ra chứng cứ thay đổi |
| FAIL đề xuất | Tự deduplicate hoặc mất historical membership |
| Chưa kiểm | Concurrent delivery và historical read runtime |

CF-004F-02 · S13 B=0/1 → S14 B=1/1 → đọc lại S13 B=0/1. Hai occurrence P vẫn còn. Không hồi tố quyền.

<a id="group-04"></a>

### F-W04 · Business Summary, KPI và publication

[F-W04](phase_4_design_traceability_and_validation.md#f-w04) · [FU07](#fu07) và [FU08](#fu08)

[S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S46](phase_4_design_traceability_and_validation.md#s46) SC-16a/v1, [S47](phase_4_design_traceability_and_validation.md#s47) SC-16b/v1, [S48](phase_4_design_traceability_and_validation.md#s48) SC-16c/v1, [S49](phase_4_design_traceability_and_validation.md#s49) SC-16c/v2, [S51](phase_4_design_traceability_and_validation.md#s51) SC-17b/v1 · KP L424–449, W L315–327, E §19

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Từ một KPI có thể truy được toàn bộ tập thành viên và từng khoản không? |
| Người rà phải chỉ ra | Tử/mẫu, population, contribution, đủ/thiếu/ngoài, permission |
| Phản ví dụ | Tổng đúng nhưng member sai, chồng phạm vi hoặc làm tròn cưỡng bức |
| PASS đề xuất | Giải thích đúng membership và quyền công bố |
| FAIL đề xuất | Chỉ dựa số aggregate hoặc công bố vượt scope |
| Chưa kiểm | Dashboard và export thực tế |

Dùng 13 dòng tại [F-D2 §12](#fd2-12) với [membership](phase_4_design_traceability_and_validation.md#meas). Phân biệt FU08 và EU08.

<a id="group-05"></a>

### F-W05 · Empty, missing, opaque và raw hold

[F-W05](phase_4_design_traceability_and_validation.md#f-w05) · [FU09](#fu09) và [FU10](#fu10)

[S02](phase_4_design_traceability_and_validation.md#s02) SC-01a/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S52](phase_4_design_traceability_and_validation.md#s52) SC-18a/v1, [S53](phase_4_design_traceability_and_validation.md#s53) SC-18b/v1, [S54](phase_4_design_traceability_and_validation.md#s54) SC-18c/v1, [S55](phase_4_design_traceability_and_validation.md#s55) SC-18d/v1, [S56](phase_4_design_traceability_and_validation.md#s56) SC-18e/v1, [S57](phase_4_design_traceability_and_validation.md#s57) SC-19a/v1, [S59](phase_4_design_traceability_and_validation.md#s59) SC-19c/v1 · SC-01a, SC-15a/b, SC-18, SC-19a, D §§13,19–21 · W228–229,381–382,413–414 và W403–407

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Nguồn vắng, nguồn rỗng, vùng lỗi và raw chưa gán khác nhau thế nào? |
| Người rà phải chỉ ra | Receipt, inventory, locator, ledger, phần quan sát và blocker |
| Phản ví dụ | Gán 0 cho nguồn thiếu, tạo Unit giả hoặc công bố toàn kỳ |
| PASS đề xuất | Phân biệt đúng từng trạng thái và quyền công bố |
| FAIL đề xuất | Làm mất raw hoặc biến partial thành complete |
| Chưa kiểm | Historical receipt SC-01a vẫn PARTIAL |

**CF-004F-03 · Hai lỗi header cần phân biệt**

- S52 / SC-18a thiếu cột currency. Giữ header gốc và locator, không tự suy diễn cột. Đoạn byte [34,43) → [34,34), 6 OUT. W L228,381,413 ↔ E L2278,2364,2433.
- S53 / SC-18b thiếu currency đồng thời có hai cột amount. Giữ cả hai vị trí và raw, không tự chọn cột. Đoạn byte [35,43) → [35,41), 8 OUT. W L229,382,414 ↔ E L2279,2365,2434.

Chặn diễn giải và công bố đại lượng phụ thuộc cột lỗi. Chỉ trình phần độc lập đủ căn cứ và đúng quyền. Hai ca không cấp quyền sửa nguồn hay thay fixture DQ-02.1.

<a id="group-06"></a>

### F-W06 · Historical evidence có và thiếu fixture

[F-W06](phase_4_design_traceability_and_validation.md#f-w06) · [FU11](#fu11) và [FU12](#fu12)

[S41](phase_4_design_traceability_and_validation.md#s41) SC-13/v1, [S42](phase_4_design_traceability_and_validation.md#s42) SC-14a/v1 · BU, R L405–613, E §§09–11 và F-D1 dự kiến · [F20](phase_4_design_traceability_and_validation.md#uat-f20) và [A01](phase_4_design_traceability_and_validation.md#uat-a01) BU776/11, R608/408, W371–372, E2382–2418

| Đối tượng | Nội dung cần rà |
| --- | --- |
| Câu hỏi | Từ một UAT có fixture, một UAT thiếu fixture và một snapshot, có thể xác định kiểm được gì? |
| Người rà phải chỉ ra | Fixture locator, test dự kiến, assertion frozen, GAP và phần cần PO |
| Phản ví dụ | Gán fixture từ ca tương tự hoặc coi thiếu expected là PASS |
| PASS đề xuất | Giải thích được authority và giới hạn từng phép kiểm |
| FAIL đề xuất | Đồng nhất coverage tài liệu với thực thi |
| Chưa kiểm | Independent business verification, actual và oracle comparison |

F20 DIRECT gắn S41, A01 NO_DIRECT không mượn W. S42 có phần thiếu V của x. Xem [quyền nối primary](phase_4_design_traceability_and_validation.md#p63) và [EC-G01](phase_4_design_traceability_and_validation.md#gaps).

[Về mục lục](#muc-luc)

<a id="fd2-09"></a>

## 09. HUMAN UAT Procedure

**Quy trình khi đã có quyền riêng**

1. Ghi ID, vai trò, người rà, thời điểm, hai digest và phạm vi vào hồ sơ quan sát được PO cho phép.
2. Chọn JR tại §07. Mở F-W, kiểm scenario, version và locator. Giải thích xuôi rồi truy ngược từ output tới raw hoặc chứng từ.
3. Đọc phản ví dụ và nói rõ phần được dùng, cần hoãn hoặc cần PO. Chỉ ra đúng locus thay vì nhắc lại tổng số.
4. Ghi điều thực sự quan sát, phần chưa kiểm và tác động. Nếu thiếu căn cứ, ghi vướng mắc, không quy thành đạt. Chuyển PO quyết định kết quả, nhận xét, xác nhận hoặc rework.

Không diễn giải điều kiện PASS/FAIL thành kết quả. Mọi thay đổi bản khóa cần xử lý theo [F-D2 §17](#fd2-17).

[Về mục lục](#muc-luc)

<a id="fd2-10"></a>

## 10. Proposed HUMAN UAT Forms

Phiếu dùng riêng theo Z04 L2334–2383. Mỗi phiếu có 20 trường. Trường 6 chỉ điền trước thông tin F-D1 và version F-D2. Ô digest F-D2 để trống chờ đối chiếu báo cáo khóa. Trước khi đọc phải đủ điều kiện §06. Không ghi kết quả vào bản khóa.

| Phiếu | Nhóm | Vai trò | Đầu ra | Trọng tâm |
| --- | --- | --- | --- | --- |
| [FU01](#fu01) | [F-W01](phase_4_design_traceability_and_validation.md#f-w01) | NV | Results | Cặp trực tiếp S1 và cầu nối F1 |
| [FU02](#fu02) | [F-W01](phase_4_design_traceability_and_validation.md#f-w01) | CV | Traceability | Kiểm M/F/J và evidence |
| [FU03](#fu03) | [F-W02](phase_4_design_traceability_and_validation.md#f-w02) | NV | Results | Fee tranh chấp và kết quả hiển thị |
| [FU04](#fu04) | [F-W02](phase_4_design_traceability_and_validation.md#f-w02) | CV | Exception List | Claim, issuer, basis và Timing |
| [FU05](#fu05) | [F-W03](phase_4_design_traceability_and_validation.md#f-w03) | NV | Traceability | Hai lần nhận, receipt và locator |
| [FU06](#fu06) | [F-W03](phase_4_design_traceability_and_validation.md#f-w03) | CV | Results | Membership, competition và historical version |
| [FU07](#fu07) | [F-W04](phase_4_design_traceability_and_validation.md#f-w04) | NV | Business Summary | 13 KPI, coverage và publication |
| [FU08](#fu08) | [F-W04](phase_4_design_traceability_and_validation.md#f-w04) | CV | Business Summary | Member, overlap, Reason và rounding |
| [FU09](#fu09) | [F-W05](phase_4_design_traceability_and_validation.md#f-w05) | NV | Exception List | Nguồn vắng, header-only, raw hold |
| [FU10](#fu10) | [F-W05](phase_4_design_traceability_and_validation.md#f-w05) | CV | Exception List/Traceability | DQ, publication restriction và export |
| [FU11](#fu11) | [F-W06](phase_4_design_traceability_and_validation.md#f-w06) | NV | Traceability/Results | UAT có fixture và thiếu fixture |
| [FU12](#fu12) | [F-W06](phase_4_design_traceability_and_validation.md#f-w06) | CV | Traceability/Summary | Assertion, GAP, custody và giới hạn bàn giao |

<a id="fu01"></a>

### FU01 · NV · Cặp trực tiếp S1 và cầu nối F1

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU01 |  |
| 2 | Walkthrough group | [F-W01](phase_4_design_traceability_and_validation.md#f-w01) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Results |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1 · W L249,253 và §6, C §§11–20, D §§14–18 |  |
| 8 | Mục tiêu nghiệp vụ | Cặp trực tiếp S1 và cầu nối F1. So S1 với F1 trên Results, lần ngược hai membership. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-01) → JR01 [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07) → [F-D1 §12](phase_4_design_traceability_and_validation.md#fd1-12) → [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) → [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) → [F-W01](phase_4_design_traceability_and_validation.md#f-w01) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Vì sao cùng 100.000 VND ở I lại có hai cách kết luận? |  |
| 12 | Điều cần chỉ ra trên thiết kế | I2/P5, gross/gross, Δ=0. I3/P8, gross/net, Fee=1.000, J0, r=0. Đối cùng sự kiện và Timing. |  |
| 13 | Phản ví dụ | Lấy 100.000 − 99.000 làm lỗi trực tiếp. |  |
| 14 | Điều kiện PASS | Phân biệt RECONCILED và EXPLAINED bằng basis và proof. |  |
| 15 | Điều kiện FAIL | Đổi basis hoặc bỏ qua chứng từ. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu02"></a>

### FU02 · CV · Kiểm M/F/J và evidence

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU02 |  |
| 2 | Walkthrough group | [F-W01](phase_4_design_traceability_and_validation.md#f-w01) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Traceability |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1 · W L249,253 và §6, C §§11–20, D §§14–18 |  |
| 8 | Mục tiêu nghiệp vụ | Kiểm M/F/J và evidence. Từ contribution F1 đi ngược tới từng item. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-01) → JR07 [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) → [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) → [F-W01](phase_4_design_traceability_and_validation.md#f-w01) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Ai xác nhận M, F, J và giao dịch nào nhận khoản này? |  |
| 12 | Điều cần chỉ ra trên thiết kế | AP08, P8.fee, IT-027, J0 EV-042, issuer và hiệu lực. Kiểm chỉ một contribution. |  |
| 13 | Phản ví dụ | Nhầm IT-084 của P7 hoặc nhân theo số lần dẫn. |  |
| 14 | Điều kiện PASS | Nêu đúng selector hai đầu và bằng chứng J0. |  |
| 15 | Điều kiện FAIL | Gán item sai hoặc mặc định J bằng 0. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu03"></a>

### FU03 · NV · Fee tranh chấp và kết quả hiển thị

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU03 |  |
| 2 | Walkthrough group | [F-W02](phase_4_design_traceability_and_validation.md#f-w02) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Results |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S20](phase_4_design_traceability_and_validation.md#s20) SC-08b/v1, [S21](phase_4_design_traceability_and_validation.md#s21) SC-08c/v1, [S22](phase_4_design_traceability_and_validation.md#s22) SC-08d/v1 · W L352–354, SC-08b/c/d, C §§14–18 |  |
| 8 | Mục tiêu nghiệp vụ | Fee tranh chấp và kết quả hiển thị. Đọc ngoại lệ độc lập trên S20, S21 và S22. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-02) → JR01 [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07) → [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) → [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) → [F-W02](phase_4_design_traceability_and_validation.md#f-w02) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Khi nào tranh chấp tiền chưa cho phép chốt r nhưng vẫn có kết luận khác? |  |
| 12 | Điều cần chỉ ra trên thiết kế | S20 Fee mở. S21 +172801 giây, X theo Timing, primary E_CONFLICT. S22 Fee đủ, J mở. |  |
| 13 | Phản ví dụ | Ẩn T_OUT vì Fee chưa phân xử. |  |
| 14 | Điều kiện PASS | Tách điều kiện U của S20/S22 và basis độc lập của S21. |  |
| 15 | Điều kiện FAIL | Chọn Fee thuận lợi hoặc bỏ Timing. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu04"></a>

### FU04 · CV · Claim, issuer, basis và Timing

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU04 |  |
| 2 | Walkthrough group | [F-W02](phase_4_design_traceability_and_validation.md#f-w02) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Exception List |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S20](phase_4_design_traceability_and_validation.md#s20) SC-08b/v1, [S21](phase_4_design_traceability_and_validation.md#s21) SC-08c/v1, [S22](phase_4_design_traceability_and_validation.md#s22) SC-08d/v1 · W L352–354, SC-08b/c/d, C §§14–18 |  |
| 8 | Mục tiêu nghiệp vụ | Claim, issuer, basis và Timing. Mở Exception, đối hai claim cạnh tranh và đường ngược. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-02) → JR06 [WF08](phase_4_ui_and_reporting_design.md#wf08), [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → [F-D1 §13](phase_4_design_traceability_and_validation.md#fd1-13) → [F-D1 §14](phase_4_design_traceability_and_validation.md#fd1-14) → [F-W02](phase_4_design_traceability_and_validation.md#f-w02) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Vì sao cùng issuer chưa đủ chọn đại diện? |  |
| 12 | Điều cần chỉ ra trên thiết kế | P2.fa và /2, IT-027 ở S20–21. S22 JT-201 có +200/−200. Đối scope, hiệu lực, selector, primary và additional. |  |
| 13 | Phản ví dụ | Gộp hai lời làm một adjustment bằng 0. |  |
| 14 | Điều kiện PASS | Chỉ đúng khoản bị chặn và claim còn hiệu lực độc lập. |  |
| 15 | Điều kiện FAIL | Chốt residual từ một giả thiết. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu05"></a>

### FU05 · NV · Hai lần nhận, receipt và locator

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU05 |  |
| 2 | Walkthrough group | [F-W03](phase_4_design_traceability_and_validation.md#f-w03) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Traceability |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S13](phase_4_design_traceability_and_validation.md#s13) SC-05/v1, [S14](phase_4_design_traceability_and_validation.md#s14) SC-05/v2 · SC-05, W L193,346, B §§13,16, C §§21–24 |  |
| 8 | Mục tiêu nghiệp vụ | Hai lần nhận, receipt và locator. Truy hai lần nhận P và trở về bản đầu. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-03) → JR03 [WF03](phase_4_ui_and_reporting_design.md#wf03), [WF04](phase_4_ui_and_reporting_design.md#wf04), [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → [F-D1 §12](phase_4_design_traceability_and_validation.md#fd1-12) → [F-W03](phase_4_design_traceability_and_validation.md#f-w03) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Chứng cứ nào cho phép một Candidate chứa hai occurrence? |  |
| 12 | Điều cần chỉ ra trên thiết kế | Receipt đúng version, P2/P3 cùng cha 5, G/L/X t0 và t1, AP01 và hai locator còn nguyên. |  |
| 13 | Phản ví dụ | Coi cùng digest là đủ gộp. |  |
| 14 | Điều kiện PASS | Chỉ ra hai vị trí và thời điểm proof đủ. |  |
| 15 | Điều kiện FAIL | Xóa occurrence hoặc áp chứng từ mới về t0. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu06"></a>

### FU06 · CV · Membership, competition và historical version

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU06 |  |
| 2 | Walkthrough group | [F-W03](phase_4_design_traceability_and_validation.md#f-w03) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Results |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S13](phase_4_design_traceability_and_validation.md#s13) SC-05/v1, [S14](phase_4_design_traceability_and_validation.md#s14) SC-05/v2 · SC-05, W L193,346, B §§13,16, C §§21–24 |  |
| 8 | Mục tiêu nghiệp vụ | Membership, competition và historical version. So phân hoạch rồi đọc lại B lịch sử tại JR05. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-03) → JR05 [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §12](phase_4_design_traceability_and_validation.md#fd1-12) → [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16) → [F-D1 §17](phase_4_design_traceability_and_validation.md#fd1-17) → [F-W03](phase_4_design_traceability_and_validation.md#f-w03) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Tại t0 và t1 có bao nhiêu Candidate và Unit? |  |
| 12 | Điều cần chỉ ra trên thiết kế | S13 một nhóm 1:2, U/M_MULTI, B=0/1. S14 một cặp S, B=1/1, predecessor S13, old.B=0/1. |  |
| 13 | Phản ví dụ | Nhảy 08D sang V07 hoặc trả membership mới khi đọc v1. |  |
| 14 | Điều kiện PASS | Phân biệt version, quyền đọc và đúng ba selector B.n/d/r. |  |
| 15 | Điều kiện FAIL | Sai lịch sử, cạnh tranh hoặc quyền điều hướng. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu07"></a>

### FU07 · NV · 13 KPI, coverage và publication

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU07 |  |
| 2 | Walkthrough group | [F-W04](phase_4_design_traceability_and_validation.md#f-w04) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Business Summary |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S46](phase_4_design_traceability_and_validation.md#s46) SC-16a/v1, [S47](phase_4_design_traceability_and_validation.md#s47) SC-16b/v1, [S48](phase_4_design_traceability_and_validation.md#s48) SC-16c/v1, [S49](phase_4_design_traceability_and_validation.md#s49) SC-16c/v2, [S51](phase_4_design_traceability_and_validation.md#s51) SC-17b/v1 · KP L424–449, W L315–327, E §19 |  |
| 8 | Mục tiêu nghiệp vụ | 13 KPI, coverage và publication. Rà cả 13 nhóm trên Summary theo bảng §12. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-04) → JR04 [WF11](phase_4_ui_and_reporting_design.md#wf11), [WF12](phase_4_ui_and_reporting_design.md#wf12) → [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) → [F-D1 §19](phase_4_design_traceability_and_validation.md#fd1-19) → [F-W04](phase_4_design_traceability_and_validation.md#f-w04) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Những KPI nào được công bố và mẫu số nào còn thiếu? |  |
| 12 | Điều cần chỉ ra trên thiết kế | Tử, mẫu, population, member, đủ/thiếu/ngoài từng dòng. K03=6/8, K04=6/7. Fee/J tách 2/3. |  |
| 13 | Phản ví dụ | Dùng 0/0 ở S44 như 0% hoặc biến S45 thành đủ kỳ. |  |
| 14 | Điều kiện PASS | Giải thích đủ 13 nhóm, coverage và L1–3. |  |
| 15 | Điều kiện FAIL | Chỉ đọc số aggregate hoặc hợp nhất sai basis. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu08"></a>

### FU08 · CV · Member, overlap, Reason và rounding

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU08 |  |
| 2 | Walkthrough group | [F-W04](phase_4_design_traceability_and_validation.md#f-w04) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Business Summary |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S01](phase_4_design_traceability_and_validation.md#s01) SC-00/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S46](phase_4_design_traceability_and_validation.md#s46) SC-16a/v1, [S47](phase_4_design_traceability_and_validation.md#s47) SC-16b/v1, [S48](phase_4_design_traceability_and_validation.md#s48) SC-16c/v1, [S49](phase_4_design_traceability_and_validation.md#s49) SC-16c/v2, [S51](phase_4_design_traceability_and_validation.md#s51) SC-17b/v1 · KP L424–449, W L315–327, E §19 |  |
| 8 | Mục tiêu nghiệp vụ | Member, overlap, Reason và rounding. Truy member, Reason, contribution, overlap và rounding. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-04) → JR08 [WF11](phase_4_ui_and_reporting_design.md#wf11), [WF12](phase_4_ui_and_reporting_design.md#wf12), [WF13](phase_4_ui_and_reporting_design.md#wf13) → [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15) → [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16) → [F-D1 §19](phase_4_design_traceability_and_validation.md#fd1-19) → [F-W04](phase_4_design_traceability_and_validation.md#f-w04) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Khi nào được hợp báo cáo và công bố số đã làm tròn? |  |
| 12 | Điều cần chỉ ra trên thiết kế | K7 P/A/V, K8 IG/PG/PN, hai item K10. S46 có cross proof, S47 thiếu, S48–49 tách version. S51 giữ exact. |  |
| 13 | Phản ví dụ | Cộng X1 hai lần hoặc chọn midpoint khi policy OPEN. |  |
| 14 | Điều kiện PASS | Đảo được từng tập, scope và restriction, giữ separate subreport. |  |
| 15 | Điều kiện FAIL | Nhân khoản, đổi site, làm tròn hoặc xuất vượt quyền. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu09"></a>

### FU09 · NV · Nguồn vắng, header-only, raw hold

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU09 |  |
| 2 | Walkthrough group | [F-W05](phase_4_design_traceability_and_validation.md#f-w05) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Exception List |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S02](phase_4_design_traceability_and_validation.md#s02) SC-01a/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S52](phase_4_design_traceability_and_validation.md#s52) SC-18a/v1, [S53](phase_4_design_traceability_and_validation.md#s53) SC-18b/v1, [S54](phase_4_design_traceability_and_validation.md#s54) SC-18c/v1, [S55](phase_4_design_traceability_and_validation.md#s55) SC-18d/v1, [S56](phase_4_design_traceability_and_validation.md#s56) SC-18e/v1, [S57](phase_4_design_traceability_and_validation.md#s57) SC-19a/v1, [S59](phase_4_design_traceability_and_validation.md#s59) SC-19c/v1 · SC-01a, SC-15a/b, SC-18, SC-19a, D §§13,19–21 · W228–229,381–382,413–414 và W403–407 |  |
| 8 | Mục tiêu nghiệp vụ | Nguồn vắng, header-only, raw hold. Phân biệt nguồn chỉ header, vắng, hỏng và raw chưa gán. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-05) → JR02 [WF04](phase_4_ui_and_reporting_design.md#wf04), [WF08](phase_4_ui_and_reporting_design.md#wf08), [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16) → [F-W05](phase_4_design_traceability_and_validation.md#f-w05) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Có receipt có đồng nghĩa đã phân bổ đủ không? |  |
| 12 | Điều cần chỉ ra trên thiết kế | S02 PARTIAL, S44 hai header, S45 P vắng. S52 thiếu currency. S53 thiếu currency đồng thời có hai cột amount. S57 I2 hold. |  |
| 13 | Phản ví dụ | Tự chọn một cột amount hoặc tạo Unit cho I2. |  |
| 14 | Điều kiện PASS | Chỉ đúng locator, giữ hai vị trí và raw, phân biệt 2/2 với 1/2. |  |
| 15 | Điều kiện FAIL | Làm mất raw hoặc biến phần đã rà thành toàn kỳ. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu10"></a>

### FU10 · CV · DQ, publication restriction và export

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU10 |  |
| 2 | Walkthrough group | [F-W05](phase_4_design_traceability_and_validation.md#f-w05) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Exception List/Traceability |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S02](phase_4_design_traceability_and_validation.md#s02) SC-01a/v1, [S44](phase_4_design_traceability_and_validation.md#s44) SC-15a/v1, [S45](phase_4_design_traceability_and_validation.md#s45) SC-15b/v1, [S52](phase_4_design_traceability_and_validation.md#s52) SC-18a/v1, [S53](phase_4_design_traceability_and_validation.md#s53) SC-18b/v1, [S54](phase_4_design_traceability_and_validation.md#s54) SC-18c/v1, [S55](phase_4_design_traceability_and_validation.md#s55) SC-18d/v1, [S56](phase_4_design_traceability_and_validation.md#s56) SC-18e/v1, [S57](phase_4_design_traceability_and_validation.md#s57) SC-19a/v1, [S59](phase_4_design_traceability_and_validation.md#s59) SC-19c/v1 · SC-01a, SC-15a/b, SC-18, SC-19a, D §§13,19–21 · W228–229,381–382,413–414 và W403–407 |  |
| 8 | Mục tiêu nghiệp vụ | DQ, publication restriction và export. Từ Exception đảo AP01 đến byte, rồi kiểm quyền EX-B. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-05) → JR06 [WF08](phase_4_ui_and_reporting_design.md#wf08), [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10), JR07 [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §11](phase_4_design_traceability_and_validation.md#fd1-11) → [F-D1 §16](phase_4_design_traceability_and_validation.md#fd1-16) → [F-D1 §23](phase_4_design_traceability_and_validation.md#fd1-23) → [F-W05](phase_4_design_traceability_and_validation.md#f-w05) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Vùng nào đọc được và quyền nào phải hoãn? |  |
| 12 | Điều cần chỉ ra trên thiết kế | S52 thiếu currency, 6 OUT. S53 thiếu currency đồng thời có hai cột amount, 8 OUT. S54–55 sai số ô, S56 opaque, S57 hold. S59 sau lock. |  |
| 13 | Phản ví dụ | Đoán record bên trong opaque hoặc xuất tổng đủ kỳ. |  |
| 14 | Điều kiện PASS | Giữ cả hai vị trí và raw, chỉ ra guard, byte range và phần bị chặn. |  |
| 15 | Điều kiện FAIL | Tự chọn cột, cấp quyền xuất hoặc diễn tập stimulus. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu11"></a>

### FU11 · NV · UAT có fixture và thiếu fixture

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU11 |  |
| 2 | Walkthrough group | [F-W06](phase_4_design_traceability_and_validation.md#f-w06) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | NV · Traceability/Results |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S41](phase_4_design_traceability_and_validation.md#s41) SC-13/v1, [S42](phase_4_design_traceability_and_validation.md#s42) SC-14a/v1 · BU, R L405–613, E §§09–11 và F-D1 dự kiến · [F20](phase_4_design_traceability_and_validation.md#uat-f20) và [A01](phase_4_design_traceability_and_validation.md#uat-a01) BU776/11, R608/408, W371–372, E2382–2418 |  |
| 8 | Mục tiêu nghiệp vụ | UAT có fixture và thiếu fixture. Lần từ hai parent có mức bằng chứng khác nhau. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo NV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-06) → JR01 [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), JR03 [WF03](phase_4_ui_and_reporting_design.md#wf03), [WF04](phase_4_ui_and_reporting_design.md#wf04), [WF06](phase_4_ui_and_reporting_design.md#wf06), [WF07](phase_4_ui_and_reporting_design.md#wf07), [WF10](phase_4_ui_and_reporting_design.md#wf10) → [F-D1 §18](phase_4_design_traceability_and_validation.md#fd1-18) → [F-D1 §19](phase_4_design_traceability_and_validation.md#fd1-19) → [F-D1 §20](phase_4_design_traceability_and_validation.md#fd1-20) → [F-W06](phase_4_design_traceability_and_validation.md#f-w06) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | F20 kiểm được gì mà A01 chưa có fixture để kiểm? |  |
| 12 | Điều cần chỉ ra trên thiết kế | F20 → S41 có 13 OUT, hai site A_VALUE 0/1/2. A01 cần H và I1/P1 theo BU11. S42 có GAP V. |  |
| 13 | Phản ví dụ | Gán S1 cho A01 vì cùng có một cặp. |  |
| 14 | Điều kiện PASS | Phân biệt DIRECT, NO_DIRECT và chỉ mục thiết kế, chỉ đúng receiver. |  |
| 15 | Điều kiện FAIL | Tự tạo fixture hoặc nâng thành kết quả thực thi. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

<a id="fu12"></a>

### FU12 · CV · Assertion, GAP, custody và giới hạn bàn giao

| STT | Trường | Nội dung | Ô digest F-D2 tại dòng 6 |
| --- | --- | --- | --- |
| 1 | HUMAN UAT ID | FU12 |  |
| 2 | Walkthrough group | [F-W06](phase_4_design_traceability_and_validation.md#f-w06) |  |
| 3 | Người rà |  |  |
| 4 | Vai trò mô phỏng | CV · Traceability/Summary |  |
| 5 | Ngày rà |  |  |
| 6 | Version/digest hai deliverable | [F-D2 §03](#fd2-03) · F-D1 v1.0 `9a3a4214959551bad5f6b5d58b88abe37d2afd1de2bc8b4f25b186988d9f7679` · F-D2 v1.0 · SHA-256 F-D2 |  |
| 7 | Scenario và locator nguồn | [S41](phase_4_design_traceability_and_validation.md#s41) SC-13/v1, [S42](phase_4_design_traceability_and_validation.md#s42) SC-14a/v1 · BU, R L405–613, E §§09–11 và F-D1 dự kiến · [F20](phase_4_design_traceability_and_validation.md#uat-f20) và [A01](phase_4_design_traceability_and_validation.md#uat-a01) BU776/11, R608/408, W371–372, E2382–2418 |  |
| 8 | Mục tiêu nghiệp vụ | Assertion, GAP, custody và giới hạn bàn giao. Đối selector và quyết định quyền bàn giao. |  |
| 9 | Điều kiện trước | [F-D2 §06](#fd2-06) · Quyền riêng, nguồn đúng digest, chỉ đọc theo CV, không chạy sản phẩm. |  |
| 10 | Trình tự đọc tài liệu | [Phạm vi và giới hạn](#group-06) → JR07 [WF09](phase_4_ui_and_reporting_design.md#wf09), [WF10](phase_4_ui_and_reporting_design.md#wf10), JR08 [WF11](phase_4_ui_and_reporting_design.md#wf11), [WF12](phase_4_ui_and_reporting_design.md#wf12), [WF13](phase_4_ui_and_reporting_design.md#wf13) → [F-D1 §18](phase_4_design_traceability_and_validation.md#fd1-18) → [F-D1 §19](phase_4_design_traceability_and_validation.md#fd1-19) → [F-D1 §20](phase_4_design_traceability_and_validation.md#fd1-20) → [F-D1 §23](phase_4_design_traceability_and_validation.md#fd1-23) → [F-W06](phase_4_design_traceability_and_validation.md#f-w06) → đảo tới locator nguồn ở trường 7. |  |
| 11 | Câu hỏi cần trả lời | Từ một verification-key có xác nhận toàn bộ expected được không? |  |
| 12 | Điều cần chỉ ra trên thiết kế | S41 truy đúng primary. S42 u.7.V, hai citation, 24 tọa độ V của x chưa đủ. A01 thiếu direct. EC-G01, GAP-E1-005, OC12→13→14. |  |
| 13 | Phản ví dụ | Gán 0 cho site chưa rõ hoặc giao cho phiên đã thấy oracle. |  |
| 14 | Điều kiện PASS | Nêu được đường ngược, mẫu số chưa biết và gate custody. |  |
| 15 | Điều kiện FAIL | Coi 3.120 OUT là 100% hoặc suy quyền mở oracle. |  |
| 16 | Quan sát thực tế |  |  |
| 17 | Vấn đề và phần chưa kiểm |  |  |
| 18 | Kết quả PO |  |  |
| 19 | Nhận xét PO |  |  |
| 20 | Ngày xác nhận PO |  |  |

[Về mục lục](#muc-luc)

<a id="fd2-11"></a>

## 11. Expected Observations and Negative Cases

Đối từng điều cần chỉ ra với điều kiện trái. Nếu không xác định được đường về đúng nguồn, ghi rõ thiếu gì, phần kết luận bị ảnh hưởng và ai có thể giải quyết. Việc nhận ra giới hạn đúng là một đối tượng của walkthrough.

| Nhóm | Điểm phân biệt | Cách bác bỏ kết luận vượt căn cứ |
| --- | --- | --- |
| [F-W01](phase_4_design_traceability_and_validation.md#f-w01) | Gross cùng basis khác bridge | Bỏ proof J0 thì r không còn căn cứ đầy đủ. |
| [F-W02](phase_4_design_traceability_and_validation.md#f-w02) | Conflict và Timing độc lập | Đổi từ +172800 sang +172801 phải xét vượt ngưỡng khi event đủ proof. |
| [F-W03](phase_4_design_traceability_and_validation.md#f-w03) | Hai receipt và hai version | Đọc t0 sau t1 vẫn phải có hai Candidate P. |
| [F-W04](phase_4_design_traceability_and_validation.md#f-w04) | Coverage khác tổng số tiền | Tìm lại từng member và từng item ngay cả khi tổng trùng. |
| [F-W05](phase_4_design_traceability_and_validation.md#f-w05) | Vắng, chỉ header, opaque, hold | Đếm receipt không thay kiểm assignment. S57 có 2/2 nhưng phân bổ 1/2. |
| [F-W06](phase_4_design_traceability_and_validation.md#f-w06) | Có khóa khác đủ expected | Một GAP không thể được lấp bằng ca gần giống. S43, S58, S59 chờ sau lock. |

[Về mục lục](#muc-luc)

<a id="fd2-12"></a>

## 12. KPI and Publication Review Guide

Từ Summary tại [FU07](#fu07) và [FU08](#fu08) mở [danh sách member và site](phase_4_design_traceability_and_validation.md#members), [MEAS](phase_4_design_traceability_and_validation.md#meas) và [F-D1 §15](phase_4_design_traceability_and_validation.md#fd1-15). Mỗi dòng sau là mốc W theo F3 L1770–1782, không phải quan sát PO. Chỉ rõ denominator, member, contribution, eligibility và phần ngoài miền.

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

Confirmed chỉ X1, Review có X1/U1/Q1. P và A theo Unit, V theo site. K08 cần tách observed và verified theo từng basis. K10 truy IT-027 và IT-084, không đếm J0 như item tiền. S44 B=0/0 chưa xác định, S45 không đủ nguồn. S46 B=1/3 khi có cross proof. S47 thiếu bằng chứng giao. S48–49 không trộn lịch sử. S51 giữ 1/32 = 3,125% theo W380, chưa có quyết định về midpoint.

| Mức | Owner | Điều kiện |
| --- | --- | --- |
| L1 | C3 | Giữ mở conclusion, dimension hoặc item chưa đủ proof |
| L2 | C5 | Hoãn kết quả đầy đủ của measure |
| L3 | C5 | Hoãn công bố toàn kỳ |
| Technical blocking | C4 | Chặn stale, uncommitted hoặc inconsistent view |
| UI/export | C6 | Trình đúng restriction, coverage và cause |

L1 giữ mở phần kết luận, L2 giới hạn đại lượng, L3 giữ công bố toàn kỳ. C6 không tự cộng lại, mở khóa hay nâng quyền khi xuất. Chặn đóng khi trình observed hoặc partial như số toàn kỳ đã xác nhận, hoặc biến display tier thành priority, deadline hay SLA chưa được PO duyệt (D L7779–7782).

[Về mục lục](#muc-luc)

<a id="fd2-13"></a>

## 13. Evidence Limitations and Historical Exceptions

Phase 3 DONE WITH APPROVED EXCEPTIONS. TASK-003E DONE WITH APPROVED EXCEPTION. E-AC lịch sử của TASK-003E và P3-AC-03 PARTIAL, P3-AC-05 NOT_VERIFIED. P3-AC-01/02/04/06/07 ACCEPTED. REV-003E-07–10 và OQ-F-01–13 OPEN. REV-003E-11/12 và REV-003F-01–03 SATISFIED theo CK L769–773.

DS-01/SC-00/v1 FROZEN AT CHG-027. Raw projection lịch sử 59/59, independent business verification 0/59, expected/actual NOT_PERFORMED, actual v1–v3 PARTIAL DELIVERY. KNOWN ORACLE EXPOSURE. Phiên đã thấy oracle không đủ tư cách clean executor. Global Expected Coverage UNKNOWN DENOMINATOR.

SC-01a/v1 và WT02/S02/DW13/V-D19 PARTIAL. DQ-02.1 DIRECT FIXTURE GAP. S18 khác currency. S20/S22/S29–32 có expected có điều kiện. S42–43 thiếu enumeration 24 tọa độ V của x. S43/S58/S59 chỉ được xét stimulus sau actual lock và quyền riêng. S46–49 giữ historical subreport limitation. S51 midpoint OPEN. S52–56 giữ ranh giới raw, S56/S59 có vùng opaque. S57 giữ I2 ở raw hold và hoãn chỉ tiêu toàn kỳ phụ thuộc phân bổ.

Đối [OC01–18 chưa kích hoạt](phase_4_design_traceability_and_validation.md#custody) và [EC-G01–12](phase_4_design_traceability_and_validation.md#gaps). Không sử dụng phiên đã thấy oracle làm clean executor. OC12 khóa actual, OC13 release và OC14 comparison cần đủ quyền riêng theo thứ tự. Không suy độc lập từ hai digest khớp.

[Về mục lục](#muc-luc)

<a id="fd2-14"></a>

## 14. Findings, Open Questions and Carry-forward

Theo [bảng nghĩa vụ E](phase_4_design_traceability_and_validation.md#obligations) truy receiver cho từng O. Trong bảng OQ, 01–13 là hậu tố OQ-F-01–13. Đọc theo ID, phần có thể tiếp tục và bằng chứng tháo chặn. Receiver nêu chức năng cần nhận, Human PO quyết định người thực hiện. Giữ OPEN đến quyết định riêng. Đối [finding/OQ](phase_4_design_traceability_and_validation.md#findings), [14 CF và CF-004F-03](phase_4_design_traceability_and_validation.md#carry), [OBS](phase_4_design_traceability_and_validation.md#obs) và [GAP](phase_4_design_traceability_and_validation.md#gaps).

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

| Sổ | Receiver và điểm chặn | Chứng cứ cần nhận |
| --- | --- | --- |
| [G01–27, H01–18, D3-H01–18](phase_4_design_traceability_and_validation.md#handoff) | Theo từng O/receiver, PO phân công trước khi xử lý | Bằng chứng đúng obligation, 23 cặp SRC–O với 63 dòng, C/D và E |
| [GAP-E1-001–014, EC-G01–12](phase_4_design_traceability_and_validation.md#gaps) | BA/PO, Reviewer và custodian theo dòng. Chặn phần thiếu authority | 41 liên kết GAP–O, input, selector hoặc quyết định bổ sung đúng version |
| [B01–06, C01–03, D01–03, F01–02](phase_4_design_traceability_and_validation.md#carry) | Receiver theo từng CF, không tự gỡ ngoại lệ | AP01/AP08, quyền, raw, bốn T và history đúng snapshot |
| [F-W05](phase_4_design_traceability_and_validation.md#f-w05) · CF-004F-03 | Reviewer và FU09/10, dừng nếu nhầm hai ca | W228–229,381–382,413–414. S52 thiếu currency. S53 thiếu currency và có hai cột amount, giữ cả hai vị trí và raw. |
| [P80 và F3-OBS](phase_4_design_traceability_and_validation.md#obs) | Dừng nếu sai relation type, selector hoặc quyền. Chuyển PO nếu cần đổi thiết kế | Đối ngược 17/9 cạnh, phiên bản và locator, không sửa oracle |

[Về mục lục](#muc-luc)

<a id="fd2-15"></a>

## 15. Task Acceptance Decision Record

Đối từng Task AC với [F-D1 §25](phase_4_design_traceability_and_validation.md#fd1-25). Mọi ô từ cột quan sát dành cho PO và để trống. Lưu bằng chứng tương lai theo quyền riêng.

F-AC-17 chỉ ở mức chuẩn bị. F-AC-18 mô tả điều kiện bàn giao và đóng. Thiếu review, UAT hoặc quyết định thì chưa thể đóng F.

| AC | Nội dung hoặc nguồn | Quan sát HUMAN UAT | Quyết định PO | Nhận xét | Ngày và xác nhận | Locator governance |
| --- | --- | --- | --- | --- | --- | --- |
| [F-AC-01](phase_4_design_traceability_and_validation.md#f-ac-01) | Baseline và authority |  |  |  |  |  |
| [F-AC-02](phase_4_design_traceability_and_validation.md#f-ac-02) | Architecture và interfaces |  |  |  |  |  |
| [F-AC-03](phase_4_design_traceability_and_validation.md#f-ac-03) | REQ–BR–BDR |  |  |  |  |  |
| [F-AC-04](phase_4_design_traceability_and_validation.md#f-ac-04) | Logical và field traceability |  |  |  |  |  |
| [F-AC-05](phase_4_design_traceability_and_validation.md#f-ac-05) | Model integrity |  |  |  |  |  |
| [F-AC-06](phase_4_design_traceability_and_validation.md#f-ac-06) | Source, DQ và evidence |  |  |  |  |  |
| [F-AC-07](phase_4_design_traceability_and_validation.md#f-ac-07) | Identity và Matching |  |  |  |  |  |
| [F-AC-08](phase_4_design_traceability_and_validation.md#f-ac-08) | Financial và Timing |  |  |  |  |  |
| [F-AC-09](phase_4_design_traceability_and_validation.md#f-ac-09) | Outcome và Reason |  |  |  |  |  |
| [F-AC-10](phase_4_design_traceability_and_validation.md#f-ac-10) | KPI và publication |  |  |  |  |  |
| [F-AC-11](phase_4_design_traceability_and_validation.md#f-ac-11) | UI, export và journeys |  |  |  |  |  |
| [F-AC-12](phase_4_design_traceability_and_validation.md#f-ac-12) | Transaction, recovery và NFR |  |  |  |  |  |
| [F-AC-13](phase_4_design_traceability_and_validation.md#f-ac-13) | Historical UAT |  |  |  |  |  |
| [F-AC-14](phase_4_design_traceability_and_validation.md#f-ac-14) | Expected scope |  |  |  |  |  |
| [F-AC-15](phase_4_design_traceability_and_validation.md#f-ac-15) | Integrated validation |  |  |  |  |  |
| [F-AC-16](phase_4_design_traceability_and_validation.md#f-ac-16) | Historical preservation và custody |  |  |  |  |  |
| [F-AC-17](phase_4_design_traceability_and_validation.md#f-ac-17) | HUMAN UAT thiết kế |  |  |  |  |  |
| [F-AC-18](phase_4_design_traceability_and_validation.md#f-ac-18) | Handoff, integrity và closure |  |  |  |  |  |

[Về mục lục](#muc-luc)

<a id="fd2-16"></a>

## 16. Phase AC Decision References

Đối từng Phase AC với [F-D1 §24](phase_4_design_traceability_and_validation.md#fd1-24). Mọi ô từ cột quan sát dành cho PO và để trống. Lưu bằng chứng tương lai theo quyền riêng.

P4-AC-01–07 PENDING. P4-AC-07 vẫn chờ quyết định Phase Closure riêng kể cả sau Task Closure. Căn cứ nguyên văn và version CK ở F-D1.

| AC | Nội dung hoặc nguồn | Quan sát HUMAN UAT | Quyết định PO | Nhận xét | Ngày và xác nhận | Locator governance |
| --- | --- | --- | --- | --- | --- | --- |
| [P4-AC-01](phase_4_design_traceability_and_validation.md#p4-ac-01) | CK L434 · CHG-037 |  |  |  |  |  |
| [P4-AC-02](phase_4_design_traceability_and_validation.md#p4-ac-02) | CK L435 · CHG-037 |  |  |  |  |  |
| [P4-AC-03](phase_4_design_traceability_and_validation.md#p4-ac-03) | CK L436 · CHG-037 |  |  |  |  |  |
| [P4-AC-04](phase_4_design_traceability_and_validation.md#p4-ac-04) | CK L437 · CHG-037 |  |  |  |  |  |
| [P4-AC-05](phase_4_design_traceability_and_validation.md#p4-ac-05) | CK L438 · CHG-037 |  |  |  |  |  |
| [P4-AC-06](phase_4_design_traceability_and_validation.md#p4-ac-06) | CK L439 · CHG-037 |  |  |  |  |  |
| [P4-AC-07](phase_4_design_traceability_and_validation.md#p4-ac-07) | CK L440 · CHG-037 |  |  |  |  |  |

[Về mục lục](#muc-luc)

<a id="fd2-17"></a>

## 17. Rework and Regression Procedure

Khi có sai khác, ghi F-ISS, cả hai phiên bản, locator, tuple và điều kiện. Mô tả tác động tới tiền, KPI, quyền, AC và người nhận. Giữ nguyên bằng chứng cũ. Cô lập phần phụ thuộc, chuyển đúng authority theo bảng. PO quyết định phạm vi rework.

| Loại | Dấu hiệu | Tác động | Quyền xử lý |
| --- | --- | --- | --- |
| DOC | Sai locator, thiếu diễn giải, lỗi bảng | Khả năng đọc và tái kiểm | Codex sửa trong F theo quyền |
| TRACE | Missing, extra, orphan, sai relation | Coverage và provenance | Codex phân tích, Reviewer kiểm |
| DESIGN | Hai hợp đồng thiết kế không tương thích | Khả năng triển khai | PO quyết định phạm vi rework |
| BUSINESS | Thiếu hoặc mâu thuẫn Business Rule | Kết luận nghiệp vụ | BA/PO |
| AUTHORITY | Thiếu quyết định hoặc source thẩm quyền | Phần phụ thuộc | Human PO |
| FIXTURE | Thiếu fixture hợp lệ | Testability | PO cấp quyền bổ sung riêng |
| EXPECTED | Thiếu assertion frozen | Khả năng so sánh | PO quyết định riêng |
| HISTORICAL | Ngoại lệ lịch sử đã ghi nhận | Phạm vi bằng chứng | Giữ disposition đã duyệt |
| RUNTIME | Cần phần mềm hoặc môi trường thật | Verification tương lai | Phase được cấp quyền |
| CUSTODY | Thiếu isolation, receipt hoặc lock | Independent verification | PO và custodian được giao |

Với thay đổi được phép, rà lại cạnh xuôi và ngược, nhánh đạt/lỗi, quyền, snapshot và reference cũ. Đổi S52/S53 cần đối V-F09/20/21/23. Đổi selector cần V-F19/20 và kiểm lại P63. Đổi quyền cần kiểm 299 guard, tám JR và EX-B. Chốt F-D1 trước, cập nhật F-D2 nếu digest thay đổi, kiểm cả hai chiều và làm mới toàn bộ V-F trên bản cuối. Review và HUMAN UAT chịu ảnh hưởng cần quyết định riêng.

[Về mục lục](#muc-luc)

<a id="fd2-18"></a>

## 18. Phase 5–8 Handoff Register

Chỉ chuẩn bị bàn giao. Truy từng obligation và receiver ở [63 dòng handoff](phase_4_design_traceability_and_validation.md#handoff). Đối scope với [F-D1 §26](phase_4_design_traceability_and_validation.md#fd1-26). Không tự giao người hoặc mở phase.

| Receiver | Đầu vào dự kiến | Bằng chứng tương lai cần thu | Giới hạn |
| --- | --- | --- | --- |
| Phase 5 — MVP | Kiến trúc, model, pipeline, UI, rule và verification obligations | Build, implementation, module tests, constraint, exact representation và trace | Chưa được triển khai |
| Phase 6 — Integration | Test obligations, 206/59, DQ, recovery, NFR và custody | Integration results, actual, lock, coverage, failure và restore evidence | Independent verification cần gate riêng |
| Phase 7 — Business UAT | Business journeys, 4 output, KPI, adverse cases | UAT thực tế trên phần mềm và quyết định PO | HUMAN UAT thiết kế không thay thế UAT phần mềm |
| Phase 8 — MVP completion | Version, inventory, known limitation, evidence và residual risk | Reproducibility, documentation và handoff record | Không tự suy production readiness |
| Human PO/BA | Finding, OQ, GAP, policy và scope decisions | Quyết định có authority | Không tự phân công người thực thi |
| Custodian tương lai | Isolation protocol, expected scope, manifest và receipt | Clean-input receipt, actual lock, release và comparison authorization | Chưa có quyền thực hiện |

**Điều kiện xem xét chuyển tiếp theo Z04 L2950–2957**

1. TASK-004A–F có hồ sơ nghiệm thu và closure hợp lệ.
2. Bảy deliverable được PO xem xét theo đúng version.
3. P4-AC có bằng chứng và quyết định theo thẩm quyền.
4. Phase Final Review hoàn thành.
5. PO quyết định Phase Closure hoặc xác nhận rõ phạm vi được chuyển tiếp.
6. Các limitation và approved exceptions có owner hoặc authority phân công.
7. Có quyết định riêng đối với phần việc bị chặn.
8. PO cấp quyền kích hoạt Phase 5 và lập PLAN tiếp theo theo quy trình.

[Về mục lục](#muc-luc)

<a id="fd2-19"></a>

## 19. Task Closure and Phase Closure Gates

G-F6/7 là phạm vi tạo và kiểm tài liệu. Cổng kế là G-F8. Các ký hiệu theo PLAN, không phải trạng thái governance. G-F9 trở đi chờ quyết định liên quan. Không có quyền Git kèm theo.

| Gate | Nội dung | Thẩm quyền |
| --- | --- | --- |
| G-F6 | Cấp quyền F.4 và tạo hai deliverable | Human PO |
| G-F7 | AI Verification cuối | Codex báo cáo |
| G-F8 | Independent Final Deliverable Review | ChatGPT Reviewer |
| G-F9 | Cấp quyền HUMAN UAT | Human PO |
| G-F10 | HUMAN UAT hai vai trò | PO/BA và người dùng mô phỏng |
| G-F11 | Nghiệm thu hoặc yêu cầu rework TASK-004F | Human PO |
| G-F12 | Cấp quyền và ghi Task Closure | Human PO và Codex Executor |
| G-P4-1 | Phase Final Review | ChatGPT Reviewer |
| G-P4-2 | Quyết định nghiệm thu và đóng Phase 4 | Human PO |
| G-P4-3 | Ghi governance cấp phase | Theo quyền riêng |
| G-P5 | Kích hoạt Phase 5 | Human PO cấp riêng |
| G-GIT | Stage, commit, push | Từng quyền Git riêng |

| Nội dung | TASK-004F Closure | Phase 4 Closure |
| --- | --- | --- |
| Đối tượng | Hai deliverable F và Task AC | Toàn bộ Solution Design |
| Điều kiện review | Independent Review F | Phase Final Review |
| HUMAN UAT | Cấp TASK-004F | PO sử dụng hồ sơ theo phạm vi phase |
| Quyết định | PO nghiệm thu F | PO quyết định cấp Phase 4 |
| F-AC | PO quyết định | Kế thừa kết quả task |
| P4-AC | Cung cấp bằng chứng | PO quyết định từng AC |
| P4-AC-07 closure | Tiếp tục PENDING | Chờ quyết định cấp phase |
| Governance | Quyền closure task riêng | Quyền closure phase riêng |
| Phase 5 | Chưa kích hoạt | Vẫn cần quyền activation riêng |

Chỉ xem xét DONE sau khi đủ các điều kiện sau.

- Đã hoàn thành phạm vi triển khai được duyệt.
- Hai deliverable có version và digest xác định.
- AI Verification đã hoàn tất trên bản phù hợp.
- Independent Review và revision cần thiết đã được xử lý.
- HUMAN UAT cấp thiết kế đã được PO xác nhận.
- PO quyết định từng Task AC và các limitation.
- PO nghiệm thu TASK-004F và cấp quyền đóng task.
- Governance closure được ghi đúng thẩm quyền.

P4-AC-07 tiếp tục PENDING sau Task Closure. Phase Final Review, quyết định từng P4-AC, quyền ghi phase và quyền kích hoạt Phase 5 là các bước riêng.

[Về mục lục](#muc-luc)

<a id="fd2-20"></a>

## 20. Residual Risks and PO Decision Areas

Rủi ro chính là dùng nhầm phiên bản, suy mẫu số từ chỉ mục, nhầm quan sát với xác nhận đủ kỳ và vi phạm custody. Khi còn nghi vấn, ghi phạm vi không thể kết luận và giữ chặn theo §§13–14. Chỉ sử dụng bản ghi quyết định riêng sau khi có quyền.

| Chủ đề | Phạm vi và căn cứ PO | Quyết định | Nhận xét | Người và ngày xác nhận |
| --- | --- | --- | --- | --- |
| Xử lý giới hạn và giao receiver |  |  |  |  |
| Phạm vi HUMAN UAT |  |  |  |  |
| Rework hoặc nghiệm thu F |  |  |  |  |
| Quyền đóng TASK-004F |  |  |  |  |
| Nghiệm thu và đóng Phase 4 |  |  |  |  |
| Điều kiện chuyển tiếp |  |  |  |  |
| Quyền Phase 5 |  |  |  |  |
| Quyền Git từng thao tác |  |  |  |  |

[Về mục lục](#muc-luc)
