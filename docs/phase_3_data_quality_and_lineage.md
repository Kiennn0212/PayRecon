# TASK-003C · Data Quality, Evidence, Lineage & Version Control

**DRAFT · Demo MVP A · 10/12/2026 · Trình HUMAN UAT.** Nhân viên đối soát dùng tài liệu để tìm đoạn dữ liệu chưa đủ căn cứ. Chuyên viên rà ngoại lệ lần ngược về đúng vị trí, phiếu và phiên bản. Các kết quả dưới đây là AI Verification cấp tài liệu.

## 1. Phạm vi, căn cứ và nguyên tắc DQ

**REV-003C-01, đối chiếu trước triển khai.** PLAN Phase 3 đã duyệt được ghi trong bảng task của [phase_checklist.md](../project-management/phase_checklist.md). CHG-023 phê duyệt AC cấp task bằng dẫn chiếu đến chính bảng này. Dòng activation trong [change_log.md](../project-management/change_log.md) tóm tắt phạm vi và quyền, không chép lại câu C-AC. Câu trong PLAN chi tiết 003C do PO duyệt và dòng TASK-003C hiện hành khớp nguyên văn:

> C-AC — Mỗi DQ-01–11 có điều kiện đạt, ca đạt/lỗi, cách kiểm, ảnh hưởng và xử lý tiếp. Truy một số tổng, một Reason nhiều vị trí, một phía thiếu và một kết quả đổi giữa T0/T1.

CHG-024 và CHG-025 xác nhận A/B DONE, A-AC/B-AC ACCEPTED. Phase 3 IN_PROGRESS, 2/6 task và 0/7 Phase AC tại baseline. Quyền triển khai ngày 10/12/2026 bao gồm REV-003C-01–04 và file này. [Phase status](../project-management/phase_status.md) · [Quy trình PO](../AGENTS.md).

Phạm vi dựa trên [Business Analysis](phase_1_business_analysis.md) và [MVP Scope](phase_1_mvp_scope.md). Handoff có 20 REQ, 26 BR, 18 BDR, 11 DQ và 79 cặp BR–BDR (77 trực tiếp, 2 gián tiếp). Dùng 16 MAP-D, 21 reason, sáu DT ID qua bảy bước và 13 nhóm KPI theo [Business Rules](phase_2_business_rules.md), [Decision Table](phase_2_decision_table.md) và [KPI Dictionary](phase_2_kpi_dictionary.md). DEC-001–007 và DEC-010 APPROVED trong demo. DEC-008/009 PROPOSED. [Decision Log](../project-management/decision_log.md).

**Cách đọc một kết quả.** (1) DQ kiểm một tiền đề cụ thể như ngày lịch hợp lệ, độ đủ phiếu hay membership. (2) Nghiệp vụ xác định đủ/thiếu/ngoài miền của đại lượng, rồi áp DEC-010 ở grain unit. (3) AI Verification so actual dựng từ dữ kiện với expected đã chốt. Dữ liệu sai vẫn có thể cho verification PASS. Bảy bước DT lần lượt xét O đã xác nhận, Q, ngoại lệ độc lập trong phạm vi, khoảng trống mô hình, thiếu căn cứ đã mô hình hóa, cầu nối sạch, khớp trực tiếp sạch. Áp đúng phạm vi trước khi xét chiều độc lập. Trọng số hiển thị reason không quy định ưu tiên tác nghiệp.

**Quy ước đối chứng.** Khóa mỗi lượt bằng scope, kỳ C, thời điểm T và version của chính fixture. Đối với F, mặc định là một phạm vi độc lập, C tháng 12, v1, T sau các sự kiện, hai nguồn cấp giao dịch, H cho hệ mã và M cho phép so VND, mốc thanh toán +07 chính xác đến giây. Ưu tiên điều kiện riêng trên dòng, sau đó là dữ kiện ca được dẫn. W và bộ báo cáo chỉ dùng thành viên đã ghi. [Quy ước Business UAT](phase_2_business_uat.md). A–E dùng riêng dữ kiện và giả thiết được ghi ở ca trong [Validation Report](phase_2_validation_report.md). Nếu hồ sơ chỉ nêu tên logic như I1, giữ tên đó và ghi giới hạn; không suy số dòng vật lý, ngày chốt, issuer hay version thực. “I” tại nguồn là Internal; “trong I” ở KPI là quần thể trong phạm vi. U trong công thức kiểm kê §4 là tập chưa gán.

## 2. Data Quality Rule Catalog

### Tiêu chí gốc tại CHG-022

Các dòng sau giữ nguyên nội dung của [Business-to-Data Handoff](phase_2_business_to_data_handoff.md). ID thập phân bên dưới chỉ định phép kiểm của 003C.

| DQ | Tên | Điều kiện | Ảnh hưởng và xử lý | Căn cứ gốc |
|---|---|---|---|---|
| DQ-01 | Đầy đủ | Đủ I/P và phiếu cần thiết cho từng phép so | Kỳ thiếu P: chỉ số quan sát, chưa công bố toàn kỳ. Cặp thiếu F giữ U nếu không có X độc lập | E-06/07 · KPI-03/11/13 · E43/F23 |
| DQ-02 | Hợp lệ | Kiểm raw số VND, ngày lịch, miền mã reason | 10O000 hoặc 30/02: giữ gốc, bỏ phép tính liên quan, A_VALUE/T_DATA khi áp dụng | B-01/C-02 · 09/12/13 · B12/C13/F20 |
| DQ-03 | Nhất quán | Hai chứng từ cùng khoản/sự kiện thống nhất hoặc có bản hiệu lực | Phiếu tranh chấp: rút căn cứ, vẫn xét ngoại lệ giờ độc lập | B-04/D-03 · 10/11 · D28/F06 |
| DQ-04 | Duy nhất | Cùng gốc và nguyên vẹn có phiếu L, khoản phí chỉ xác nhận một lần | Giữ cả lần xuất, nghi vấn vẫn là ứng viên. Cộng phí đã xác nhận đúng một lần | A-03/B-04 · 01/08/10 · B21/D62/F10–11 |
| DQ-05 | So sánh hệ mã | H đúng phạm vi, chuỗi bằng nguyên văn, hết cạnh tranh | Thiếu H hoặc 1:N: giữ dòng/nhóm mở, chưa so cấp cặp | A-01/02 · 01/03 · A13/16/F09/14 |
| DQ-06 | Tương thích ngữ nghĩa | Cùng tiền tệ/chiều/cơ sở cho Δ, cùng sự kiện để so giờ/trạng thái | Khác cơ sở xác nhận: Δ NA; cơ sở chưa rõ: thiếu. Tách trạng thái tại T | B-01/C-01/D-01 · 09/12/13 · E28/50/F15 |
| DQ-07 | Hiệu lực chứng từ | Sự kiện, khoản và thời điểm trên phiếu khớp đối tượng; xét lại khi có bằng chứng mới | Không chọn bản mới nhất theo mặc định, giữ mọi phiên bản. Kết quả độc lập vẫn có hiệu lực | B-04/D-02/E-04 · 08/10/11 · B26/D41/F07 |
| DQ-08 | Múi giờ và độ chính xác | Có ý nghĩa mốc, offset và độ chính xác đủ xét biên giây | Giữ ngày nguồn. Thiếu giờ/zone giữ mở Timing, không tự điền nửa đêm | C-01–04 · 12/13 · C09/17/25/F18 |
| DQ-09 | Đầy đủ phạm vi | Đủ nguồn theo khai báo, phân biệt I/Q/O và kỳ trống xác nhận | Q giữ trong Ω, chưa có chứng cứ đủ nguồn chỉ báo phần nhận, ngoài phạm vi trình riêng | D-03/E-01/07 · 01–06/13 · D42/E43/F17/23 |
| DQ-10 | Nhất quán phiên bản | Cùng T, phiên bản và thành viên trước hợp nhất | Thiếu chứng cứ giữ từng báo cáo, không cộng bản chốt với bản cập nhật | D-05/E-06 · 01/03/13 · E35/44/F19/24 |
| DQ-11 | Truy vết | Lần ngược mỗi số, outcome, reason đến vị trí nguồn và phiếu, cả phía thiếu | Thiếu đường dẫn giữ dấu hỏi, không công bố số như đã đủ. Còn mã mà thiếu primary thì yêu cầu rà chi tiết | D-04/05/E-03/07 · 07/13 · D57/E49/51/F20/25 |

### Quy cách kiểm và sổ đối chứng

Mỗi phép kiểm dưới đây có một dòng tham chiếu mapping → field đích trong [Field Mapping](phase_3_field_mapping.md). Dùng chỉ mục xuôi/ngược tại đó để truy tiếp các input của từng mapping. Trong bảng lượt kiểm, đường xuôi bắt đầu từ input/evidence ghi tại dòng, đi qua các cặp mapping/field của phép kiểm tới đối tượng ở cột tác động. Đường ngược xuất phát từ đúng đối tượng và scope của dòng, quay về cùng member, locator hoặc phiếu. §5 và §8 khai triển các bước của bốn đầu ra. Mọi phép kiểm bảo toàn bản raw, locator và toàn bộ bản/mục evidence đã rà; tái kiểm ở bản mới nếu owner bổ sung căn cứ. §7 quy định phần độc lập được tiếp tục và điều kiện công bố theo DQ cha.

Expected lấy từ fixture trước khi dựng actual. Ca ghi “003C” là phép thử lỗi hoặc thao tác logic trên giấy theo contract/BR, không phải sửa fixture. ID V01–V47 là lượt verification của 003C. Khi một dòng có nhiều bước, cột DQ chỉ tiền đề đang kiểm: V23 kiểm độ tương thích để so Δ trực tiếp, V44 kiểm completeness của sổ chứ không xác nhận vùng quote là dữ liệu hợp lệ. Cột actual ghi kết quả dựng lại; ở mỗi dòng, PASS cuối là kết quả so expected và actual của **verification**. Các ca có nhiều fixture ghi rõ cách dùng riêng, chỉ so thuộc tính được nêu. Không có CSV hoặc chứng từ gốc đầy đủ để kiểm byte thực tế trong lượt này.

#### DQ-01.1 · Đủ nguồn và khai báo

**Đối tượng và grain.** Scope × C × nguồn, hai phía I/P và một khai báo độ đủ tại T. Bản xuất trống cần xác nhận rỗng. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So danh sách dự kiến với biên nhận từng phía và hợp đồng header. PASS nếu có đủ đúng nguồn, kể cả hai bản rỗng xác nhận. FAIL khi xác định thiếu nguồn hoặc header bắt buộc. Chưa có bản khai thì chưa biết mẫu nguồn; bản ngoài scope trình riêng.

**Đường truy hai chiều.** FM-A-18 → FLD-EV-011 · FM-A-20 → FLD-A-001 · FM-A-30 → FLD-A-011 · FM-E-21 → FLD-E-005.

**Căn cứ theo chức năng.** BR-D-05, BR-E-06, BR-E-07 · DEC-001, DEC-007 · DT-D-04 · BDR-01, BDR-10, BDR-17 · KPI-03, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ I/P xác nhận bản nguồn; chủ phí/điều chỉnh cung cấp F/J, nhân viên đối soát lập danh sách còn thiếu.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V01 · F23/E11 | Hai nguồn xác nhận kỳ rỗng | So tập nguồn nhận/dự kiến; đếm unit | 2/2; NΩ=0; B=— | 2/2; NΩ=0; B=— | PASS | PASS | Được báo kỳ rỗng. Truy hai chiều qua FM-E-21 ↔ FLD-E-005. Biên nhận ở mức kỳ. |
| V02 · E43 | Chỉ có phiếu tiếp nhận I | Lấy hiệu {I,P} với tập nhận | 1/2; thiếu P | 1/2; thiếu P | FAIL | PASS | Hoãn B toàn kỳ. Truy hai chiều qua FM-E-21 ↔ FLD-E-005. Chỉ có bản khai đã nhận I. |

#### DQ-01.2 · Đủ phiếu cho phép so

**Đối tượng và grain.** Cặp × phép so, khoản F/J khi mô hình yêu cầu; một khoản có thể có nhiều phiếu. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Liệt kê tập phiếu bắt buộc theo M rồi tìm từng phần tử trong sổ evidence. PASS khi đủ phiếu và giá trị 0 được chứng minh. FAIL kiểm độ đủ nếu thiếu phiếu bắt buộc. Chưa rõ mô hình thì chờ M; ngoài mô hình cầu nối thì residual ngoài miền.

**Đường truy hai chiều.** FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-B-14 → FLD-B-010.

**Căn cứ theo chức năng.** BR-B-04, BR-B-05, BR-E-07 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-05, BDR-06, BDR-07, BDR-13 · KPI-10, KPI-11, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ I/P xác nhận bản nguồn; chủ phí/điều chỉnh cung cấp F/J, nhân viên đối soát lập danh sách còn thiếu.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V03 · F02 | G100000, N98500, F2000, J+500 cùng giao dịch | Đối chiếu đủ F và J; so G−F+J với N | 98500; r=0 | 98500; r=0 | PASS | PASS | Cầu nối đủ. Truy hai chiều qua FM-B-14 ↔ FLD-B-010. Phiếu theo ca, chưa có bytes. |
| V04 · F15 bộ 2 | M xác nhận gross/net; F500 chưa xác minh | Rà chứng từ cần cho residual | F thiếu; r=— | F thiếu; r=— | FAIL | PASS | Báo thiếu ở tập cần cầu nối. Truy hai chiều qua FM-B-14 ↔ FLD-B-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-02.1 · Hợp đồng cấu trúc bản xuất

**Đối tượng và grain.** Một bản I hoặc P × header/record/vùng. Một header logic thứ nhất và sáu tên bắt buộc, mỗi tên một lần. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Đọc UTF-8, BOM đầu bản chỉ bỏ khi nhận diện tên. So tập tên và bội số, chấp nhận đổi thứ tự; cột thêm giữ raw và chờ mapping. Đối chiếu độ rộng record với header thực tế, phân cách phẩy, quote bao ô và quote kép bên trong. PASS khi tách được đúng cấu trúc. FAIL đoạn sai mã hóa, header, bề rộng hoặc quote. Chưa rõ ranh giới thì giữ vùng, chưa kết luận số dòng bên trong. Header ngoài miền giao dịch.

**Đường truy hai chiều.** FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-31 → FLD-A-012.

**Căn cứ theo chức năng.** BR-D-05, BR-E-06 · DEC-001, DEC-010 · DT-D-01, DT-D-04 · BDR-01, BDR-02, BDR-13 · KPI-08, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ phía xuất xác minh bản và trường lỗi; chuyên viên so literal, cấu trúc và danh mục trước khi dùng lại.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V05 · 003C · contract | Sáu tên header của 003A đảo thứ tự | So tập tên và bội số của từng tên | 6/6; trùng=0 | 6/6; trùng=0 | PASS | PASS | Đọc theo tên. Truy hai chiều qua FM-A-05 ↔ FLD-SRC-001. Chỉ kiểm logic header. |
| V06 · 003C · lỗi header | Thay header currency bằng amount lần thứ hai | So tên thiếu và tên trùng với contract | thiếu currency; trùng amount | thiếu currency; trùng amount | FAIL | PASS | Khoanh vùng diễn giải. Truy hai chiều qua FM-A-05 ↔ FLD-SRC-001. Biến thể giấy. |
| V07 · 003C · lỗi cấu trúc | Dòng có 5 hoặc 7 ô so với header 6; vùng quote mở chưa đóng | So độ dài; xét có xác định được ranh giới hay chưa | thiếu 1; thừa 1; vùng chưa tách | thiếu 1; thừa 1; vùng chưa tách | FAIL | PASS | Giữ locator lỗi. Truy hai chiều qua FM-A-07 ↔ FLD-SRC-003. Chỉ biết locator vùng, chưa biết số record. |

#### DQ-02.2 · Hợp lệ của giá trị gốc và mã dùng ở đích

**Đối tượng và grain.** Một ô I/P theo locator hoặc một mã tại unit trong snapshot. Định danh được đọc dưới dạng chuỗi; trạng thái theo phía. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So literal với miền của trường. VND nguyên chính xác đến đồng, ngày tồn tại trên lịch, status giữ raw rồi mới xét MAP-D đúng phía, reason phải thuộc danh mục D. PASS khi hợp lệ cho mục đích. FAIL khi literal sai/đưa mã ngoài danh mục vào đích. Status chưa biết nghĩa hoặc ID thiếu giữ dấu hỏi; reason không áp dụng khi không có dấu hiệu. Giữ raw rỗng, khoảng trắng, NULL và số 0 riêng.

**Đường truy hai chiều.** FM-A-01 → FLD-I-001 · FM-A-02 → FLD-I-002 · FM-A-03 → FLD-P-001 · FM-A-04 → FLD-P-002 · FM-B-05 → FLD-B-001 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001 · FM-D-08 → FLD-D-006.

**Căn cứ theo chức năng.** BR-B-01, BR-C-02, BR-D-01, BR-D-04 · DEC-002, DEC-003, DEC-005, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-01, BDR-03, BDR-05, BDR-08, BDR-09, BDR-16 · KPI-07, KPI-09, KPI-12, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ phía xuất xác minh bản và trường lỗi; chuyên viên so literal, cấu trúc và danh mục trước khi dùng lại.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V08 · B01 | Hai raw 100000 với M | Kiểm chữ số và lấy hiệu VND | hợp lệ; Δ=0 | hợp lệ; Δ=0 | PASS | PASS | So tiền được. Truy hai chiều qua FM-B-05 ↔ FLD-B-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V09 · B12 | Raw I có chữ O trong 10O000 | Đối chiếu từng ký tự với miền VND | sai ở I; Δ=— | sai ở I; Δ=— | FAIL | PASS | Giữ literal. Truy hai chiều qua FM-B-05 ↔ FLD-B-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V10 · C13 | Ngày 30/02/2026 có offset | So ngày với số ngày của tháng | 30>28; Δt=— | 30>28; Δt=— | FAIL | PASS | Thiếu Timing. Truy hai chiều qua FM-C-03 ↔ FLD-C-001. Không suy outcome toàn cặp. |
| V43 · 003C · lỗi miền trên F20 | Đề nghị xuất mã A_VALUE hai vị trí và dùng literal 1O làm mã thứ hai | Tra hai token vào đúng danh mục 21 reason; giữ literal tiền ở raw | A_VALUE hợp lệ; 1O ngoài danh mục | A_VALUE hợp lệ; 1O ngoài danh mục | FAIL | PASS | Chặn reason không có định nghĩa. Truy hai chiều qua FM-D-09 ↔ FLD-D-007. Token sai là biến thể 003C. |

#### DQ-03.1 · Nhất quán từng lời xác nhận

**Đối tượng và grain.** Cùng khoản, sự kiện hoặc mốc × T. So mọi phiếu liên quan, kể cả hai bản mâu thuẫn. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Đối chiếu nghĩa, đối tượng và hiệu lực trước giá trị. PASS nếu các lời còn áp dụng thống nhất hoặc đã chứng minh bản nào có hiệu lực. FAIL khi cùng đối tượng/T có hai lời loại trừ nhau. Thiếu phiếu là thiếu căn cứ; hai khoản độc lập ngoài phép so mâu thuẫn này. Rút chính giá trị phụ thuộc rồi xét lại tất cả chiều độc lập.

**Đường truy hai chiều.** FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-13 → FLD-B-009 · FM-B-14 → FLD-B-010 · FM-D-04 → FLD-D-002 · FM-D-05 → FLD-D-003 · FM-D-07 → FLD-D-005.

**Căn cứ theo chức năng.** BR-B-04, BR-D-03 · DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04 · BDR-06, BDR-07, BDR-13, BDR-14, BDR-15 · KPI-10, KPI-11. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ khoản hoặc bên phát hành xác nhận mục/version hiệu lực; chuyên viên đánh giá lại các chiều phụ thuộc.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V11 · F02 | Một lời xác nhận Fee 2000 và J+500 | Gom giá trị riêng từng khoản trước tính net | 1 giá trị Fee; r=0 | 1 giá trị Fee; r=0 | PASS | PASS | Giữ cầu nối. Truy hai chiều qua FM-B-14 ↔ FLD-B-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V12 · B26 | F1=5000, F2=3000 cùng khoản; J0 | Tính hai giả thiết rồi rà phiếu quyết định hiệu lực | 0/2000; r=—; J=0 | 0/2000; r=—; J=0 | FAIL | PASS | Rút Fee và r. Truy hai chiều qua FM-B-14 ↔ FLD-B-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V13 · F06/D28 | F1/F2 mâu thuẫn; Δt độc lập +172801 | Rút phụ thuộc Fee; so độ lớn với 172800 rồi áp DT | X; Timing; E_CONFLICT; T_OUT | X; Timing; E_CONFLICT; T_OUT | FAIL | PASS | Giữ ngoại lệ và missing r. Truy hai chiều qua FM-D-07 ↔ FLD-D-005. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-04.1 · Danh tính, nguyên vẹn và loại sự kiện

**Đối tượng và grain.** Mỗi occurrence một phía × snapshot; nhiều lần nhận có thể về một gốc G. X áp cho đúng sự kiện được dẫn. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Lần L về G, so nội dung từng lần xuất, rà cạnh tranh và X độc lập. PASS điều kiện gộp nếu cùng gốc, nguyên vẹn, hết cạnh tranh về danh tính. FAIL nếu bản đã đổi; thiếu L thì danh tính mở. X chỉ xác nhận ghi thừa/độc lập, không cấp quyền xóa hoặc chọn đại diện. Khác gốc ngoài phép gộp theo L.

**Đường truy hai chiều.** FM-A-10 → FLD-EV-003 · FM-A-11 → FLD-EV-004 · FM-A-22 → FLD-A-003 · FM-A-23 → FLD-A-004 · FM-A-24 → FLD-A-005 · FM-A-25 → FLD-A-006 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009.

**Căn cứ theo chức năng.** BR-A-03, BR-A-04, BR-A-05 · DEC-002, DEC-006, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-12 · KPI-01, KPI-08. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ nguồn cung cấp L/G/X; chủ khoản xác nhận danh tính khoản. Nhân viên đối soát giữ mọi lần nhận và chứng từ.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V14 · F10/D19 | L8 dẫn I1/I2 cùng G/7 nguyên vẹn; P1 | Nhóm occurrence cùng phía có đủ cả hai điều kiện | I1,I2→1 I; 1:1 | I1,I2→1 I; 1:1 | PASS | PASS | Giữ hai lần xuất. Truy hai chiều qua FM-A-26 ↔ FLD-A-007. G/7 là locator gốc trong fixture. |
| V15 · F11 | L dẫn P1/P2 cùng P/7, raw 100000/100001 | So literal sau khi xác minh gốc | khác 1 VND; 1:2 | khác 1 VND; 1:2 | FAIL | PASS | Giữ nhóm, hoãn tổng đại diện. Truy hai chiều qua FM-A-25 ↔ FLD-A-006. P/7 là gốc chung, hai lần xuất khác raw. |
| V16 · F12 và F13 (riêng) | X10 ghi thừa; X11a/b xác minh hai sự kiện | Rà nội dung X cho từng ca, giữ các ứng viên cạnh tranh | F12 DUP_TRUE; F13 M_MULTI | F12 DUP_TRUE; F13 M_MULTI | PASS | PASS | F12 X, F13 U. Truy hai chiều qua FM-A-11 ↔ FLD-EV-004. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-04.2 · Một khoản đóng góp một lần

**Đối tượng và grain.** Một khoản phí hoặc J có dấu của đúng giao dịch × T; n phiếu có thể dẫn một khoản. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Lập tập khoản đã xác minh, đối lại danh sách tất cả phiếu mỗi khoản rồi cộng theo loại/chiều/currency. PASS nếu mỗi khoản đúng một đóng góp. FAIL khi một khoản lặp hoặc mất một phiếu khỏi trace. Danh tính khoản chưa rõ thì giữ riêng, chặn tổng liên quan; khoản ngoài scope báo riêng.

**Đường truy hai chiều.** FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-E-03 → FLD-E-003 · FM-E-14 → FLD-KPI-010.

**Căn cứ theo chức năng.** BR-B-04, BR-E-04 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-06, BDR-07, BDR-13, BDR-18 · KPI-10, KPI-11. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ nguồn cung cấp L/G/X; chủ khoản xác nhận danh tính khoản. Nhân viên đối soát giữ mọi lần nhận và chứng từ.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V17 · B21/W04 | Hai phiếu cùng khoản F1=5000, G500000/N495000, J0 | Khử lặp dẫn chiếu theo danh tính khoản rồi tính r | 1 khoản; Fee=5000; r=0 | 1 khoản; Fee=5000; r=0 | PASS | PASS | Giữ cả hai phiếu. Truy hai chiều qua FM-E-14 ↔ FLD-KPI-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V18 · 003C · lỗi trên B21 | Cách cộng sai dùng hai phiếu như hai khoản | Thử cộng hai lần rồi đối chiếu danh tính và residual | thừa 5000; r giả=-5000 | thừa 5000; r giả=-5000 | FAIL | PASS | Loại tổng lặp. Truy hai chiều qua FM-E-14 ↔ FLD-KPI-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-05.1 · H và partition Candidate

**Đối tượng và grain.** Reference từng phía × scope, Candidate × unit trong snapshot. Cặp cần 1 I và 1 P. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Kiểm H có hiệu lực cho cả hai phía rồi so chuỗi nguyên văn không rỗng. Gom toàn bộ ứng viên cạnh tranh cùng căn cứ. PASS điều kiện ghép khi đúng 1:1 và hết cạnh tranh. FAIL điều kiện khi 1:N, N:1, N:N hoặc không có H bắt buộc; kết luận ghép vẫn mở. Thiếu phía thì so cấp cặp ngoài miền.

**Đường truy hai chiều.** FM-A-02 → FLD-I-002 · FM-A-04 → FLD-P-002 · FM-A-09 → FLD-EV-002 · FM-A-26 → FLD-A-007 · FM-A-28 → FLD-A-009 · FM-A-30 → FLD-A-011.

**Căn cứ theo chức năng.** BR-A-01, BR-A-02 · DEC-002, DEC-006 · DT-D-04, DT-D-06 · BDR-03, BDR-10, BDR-11 · KPI-01, KPI-03. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Hai chủ nguồn xác nhận H; nhân viên đối soát rà lại toàn bộ cạnh tranh trước khi lập cặp.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V19 · A13 | I1 có 0012; P1 có 0012, P2 có 12; H | So nguyên văn từng reference, kiểm cạnh tranh | P1 khớp; P2 riêng | P1 khớp; P2 riêng | PASS | PASS | Chỉ cặp I1/P1. Truy hai chiều qua FM-A-28 ↔ FLD-A-009. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V20 · A16 | I1/P1 cùng R, thiếu H | Rà chứng cứ hệ mã trước khi nối | 0 cặp xác nhận | 0 cặp xác nhận | FAIL | PASS | Giữ mở. Truy hai chiều qua FM-A-09 ↔ FLD-EV-002. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V21 · F09 | Ba bộ độc lập 1:2, 2:1, 2:2 có H | Đếm hai phía riêng trong từng bộ | 0/0/0 cặp chọn; 3 nhóm | 0/0/0 cặp chọn; 3 nhóm | FAIL | PASS | M_MULTI mỗi bộ. Truy hai chiều qua FM-A-28 ↔ FLD-A-009. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-06.1 · Miền số tiền, thời gian và status

**Đối tượng và grain.** Cặp × phép so hoặc một phía × sự kiện × T. Một M chỉ xác nhận thuộc tính được ghi. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So currency, chiều, cơ sở để dùng Δ; gross/net dùng mô hình M và khoản F/J để tính residual. Với thời gian kiểm cùng sự kiện; với status xác minh nghĩa từng phía tại T, B khi cần. PASS khi điều kiện của phép so mục tiêu đủ. FAIL tiền đề khi sự kiện khác hoặc thiếu nghĩa bắt buộc. Chưa rõ cơ sở → thiếu Δ; khác cơ sở đã xác nhận → Δ ngoài miền. Không suy khoản từ chênh tiền.

**Đường truy hai chiều.** FM-A-12 → FLD-EV-005 · FM-B-06 → FLD-B-002 · FM-B-09 → FLD-B-005 · FM-B-14 → FLD-B-010 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001.

**Căn cứ theo chức năng.** BR-B-01, BR-B-04, BR-C-01, BR-D-01 · DEC-003, DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-04, BDR-05, BDR-08, BDR-09 · KPI-09, KPI-11, KPI-12, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ I/P xác nhận M và S theo sự kiện; chủ khoản xác nhận F/J khi cầu nối áp dụng.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V22 · F01 | M cùng gross, hai số 100000 | Kiểm miền và trừ theo phía | Δ=0 | Δ=0 | PASS | PASS | Đủ Δ trực tiếp. Truy hai chiều qua FM-B-09 ↔ FLD-B-005. Chỉ phép so trực tiếp của F01. |
| V23 · F15/E50 | Bộ 1 hai số bằng nhau thiếu cơ sở; bộ 2 gross/net có F chưa xác minh | Chia đủ/thiếu/ngoài cho Δ; xét r riêng ở bộ 2 | Δ 0/1/1; r bộ 2 thiếu | Δ 0/1/1; r bộ 2 thiếu | FAIL | PASS | E50 riêng 0/1/0. Truy hai chiều qua FM-B-09 ↔ FLD-B-005. Hai miền của F15; E50 riêng chỉ có cặp thứ nhất tương ứng. |
| V24 · C14 | M xác nhận I thanh toán, P quyết toán | So loại sự kiện trước khi dùng mốc cùng giờ | khác sự kiện; Δt=— | khác sự kiện; Δt=— | FAIL | PASS | Giữ mốc nguồn. Truy hai chiều qua FM-C-03 ↔ FLD-C-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V46 · F03/W03 | Hai cặp I=100000, P=99999 hoặc 100001, M cùng gross | Tính Δ và độ lớn từng cặp trước tổng | Δ=+1,-1; tổng=0; tổng độ lớn=2 | Δ=+1,-1; tổng=0; tổng độ lớn=2 | PASS | PASS | Hai sai lệch cùng tồn tại. Truy hai chiều qua FM-B-10 ↔ FLD-B-006. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-07.1 · Hiệu lực theo mục đích

**Đối tượng và grain.** Mỗi bản phiếu × mục xác nhận × đối tượng/nguồn/khoản/sự kiện × T. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So issuer, vị trí, version, hiệu lực và quan hệ thay thế. PASS nếu mục đúng đối tượng và còn hiệu lực cho phép dùng. FAIL khi dùng sai sự kiện, hết hạn, bị thay thế hoặc không thể dùng vì tranh chấp. Thiếu issuer/hiệu lực giữ chưa đủ căn cứ; phiếu đúng cho đối tượng khác ngoài miền hiện tại.

**Đường truy hai chiều.** FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-15 → FLD-EV-008 · FM-A-16 → FLD-EV-009 · FM-A-17 → FLD-EV-010 · FM-A-21 → FLD-A-002 · FM-D-03 → FLD-D-001.

**Căn cứ theo chức năng.** BR-B-04, BR-D-02, BR-E-04 · DEC-004, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-09, BDR-13, BDR-14 · KPI-08, KPI-10, KPI-11. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Issuer xác nhận đối tượng, khoảng hiệu lực và quan hệ giữa các bản; chuyên viên rà lại ở đúng T.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V25 · D59.a/b | P pending trước 10:00, settled từ 10:00; B cho 09:30 | Chọn phiên bản theo T, so với I paid | 09:30 X; 10:15 S | 09:30 X; 10:15 S | PASS | PASS | B chỉ có hiệu lực cho ca đầu. Truy hai chiều qua FM-D-03 ↔ FLD-D-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V26 · D41 | I=100001; P=100000, phiếu mới tranh chấp cơ sở gross của P | Rút M đang tranh chấp và xét lại phép trừ | Δ=—; U; E_CONFLICT | Δ=—; U; E_CONFLICT | FAIL | PASS | Giữ hai raw. Truy hai chiều qua FM-B-06 ↔ FLD-B-002. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V27 · 003C · lỗi trên D59 | Dùng lời B lúc 09:30 để xác nhận S_DIFF lúc 10:15 | So T của B với hiệu lực và nghĩa P tại T1 | B cũ bị loại | B cũ bị loại | FAIL | PASS | Duyệt trạng thái đúng tại T1. Truy hai chiều qua FM-A-17 ↔ FLD-EV-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-08.1 · Zone, precision, ngày địa phương và cửa sổ

**Đối tượng và grain.** Một mốc mỗi phía; hai mốc thanh toán của một cặp mới cho một Δt. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Xác minh lịch, loại mốc, offset raw hoặc quy ước nguồn có phiếu và precision đủ xét giây. PASS khi so được, kể cả ngoài ngưỡng. FAIL tiền đề khi thiếu giờ/zone bắt buộc hoặc mốc sai. Chưa đủ căn cứ thì thiếu Δt trong tập cặp; unit chưa thành cặp ngoài miền. Khi đủ, tính P−I, xét độ lớn ≤172800 và giữ ngày mỗi phía tại Asia/Ho_Chi_Minh.

**Đường truy hai chiều.** FM-C-01 → FLD-I-006 · FM-C-02 → FLD-P-006 · FM-C-03 → FLD-C-001 · FM-C-04 → FLD-C-002 · FM-C-05 → FLD-C-003 · FM-C-06 → FLD-C-004 · FM-E-16 → FLD-KPI-012.

**Căn cứ theo chức năng.** BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 · DEC-005, DEC-007 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-08, BDR-17 · KPI-12, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Chủ nguồn xác minh mốc, zone và precision; nhân viên đối soát tính lại Δt khi đủ hai mốc.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V28 · C05/C06/C07/C25 (riêng) | Hai mốc ISO của từng ca; M xác nhận sự kiện, offset, giây | Trừ P−I trên cùng trục giây, so độ lớn | +172800 trong; +172801 ngoài; -172800 trong; -172801 ngoài | +172800 trong; +172801 ngoài; -172800 trong; -172801 ngoài | PASS | PASS | Bốn cặp đều đủ mốc. Truy hai chiều qua FM-C-06 ↔ FLD-C-004. Mỗi phép trừ trong một ca riêng. |
| V29 · C09/C17 (riêng) | C09 thiếu zone; C17 chỉ có ngày | Rà offset/quy ước nguồn và precision trước khi trừ | C09 thiếu zone; C17 thiếu giờ | C09 thiếu zone; C17 thiếu giờ | FAIL | PASS | Cả hai ngoài H, giữ mục thiếu. Truy hai chiều qua FM-C-03 ↔ FLD-C-001. Mỗi ca giữ riêng raw của mình. |
| V30 · F18 | 30/11 23:59:59 và 01/12 00:00:01 +07; C=12 | Trừ qua nửa đêm, truy ngày từng phía | +2 s; I tháng 11; C=12 | +2 s; I tháng 11; C=12 | PASS | PASS | Giữ kỳ đối soát. Truy hai chiều qua FM-C-04 ↔ FLD-C-002. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-09.1 · Quần thể và công bố kỳ C

**Đối tượng và grain.** Đối tượng, kỳ C × scope × bản; một unit thuộc một lớp I/Q/O trong Ω. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So danh sách nguồn, kỳ, đối tượng chưa phân kỳ và bản khai đủ. PASS nếu kiểm kê đủ từng thành viên, giữ Q trong Ω và O riêng. FAIL tiền đề công bố toàn kỳ khi thiếu nguồn hoặc bỏ Q. Thiếu căn cứ phạm vi giữ Q; ngoài I không vào mẫu KPI trong phạm vi. Mẫu rỗng giữ số đếm, tỷ lệ chưa xác định.

**Đường truy hai chiều.** FM-A-18 → FLD-EV-011 · FM-A-29 → FLD-A-010 · FM-A-30 → FLD-A-011 · FM-E-01 → FLD-E-001 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-21 → FLD-E-005.

**Căn cứ theo chức năng.** BR-D-03, BR-E-01, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-02, DT-D-04 · BDR-10, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-06, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** BA và chủ nguồn xác nhận kỳ, phạm vi, độ đủ và đối tượng chưa phân kỳ trước khi lập Summary.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V31 · F17 | Đối tượng chưa rõ là dòng hay lô và một tổng lô có M | Đếm Q và O riêng rồi lập Ω | Q=1; O=1; Ω=2; I=0 | Q=1; O=1; Ω=2; I=0 | PASS | PASS | B=—, trình O riêng. Truy hai chiều qua FM-A-29 ↔ FLD-A-010. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V32 · F23/E43 | Chỉ I đã nhận trong kỳ chưa đủ | So với hai xác nhận cần cho kỳ rỗng | thiếu P; chưa chứng minh rỗng | thiếu P; chưa chứng minh rỗng | FAIL | PASS | Chỉ phạm vi quan sát. Truy hai chiều qua FM-E-21 ↔ FLD-E-005. Không có tập P để rà toàn kỳ. |
| V33 · E37 | Biến thể 1 S, 1 X, 1 U trong I | Cộng phân số chính xác rồi so tổng ba số hiển thị | 100%; hiển thị cộng 99,99% | 100%; hiển thị cộng 99,99% | PASS | PASS | Giữ mẫu, không quyết định midpoint. Truy hai chiều qua FM-E-07 ↔ FLD-KPI-003. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-10.1 · Tái lập một bản đánh giá

**Đối tượng và grain.** Cùng scope/C, mỗi version có T, raw/evidence, membership riêng và dẫn tiền nhiệm khi cập nhật. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Khóa tập dữ kiện về mặt logic, tái dựng mỗi bản từ dữ kiện có hiệu lực ở T đó. PASS khi khác biệt member/chứng từ giải thích được và đọc lại bản cũ ra đúng tập cũ. FAIL nếu áp ngược chứng từ mới hoặc thay bản cũ. Thiếu liên hệ tiền nhiệm giữ nghi vấn; lần rà độc lập ngoài chuỗi cập nhật.

**Đường truy hai chiều.** FM-A-21 → FLD-A-002 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009 · FM-E-01 → FLD-E-001 · FM-E-07 → FLD-KPI-003 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015.

**Căn cứ theo chức năng.** BR-D-05, BR-E-06 · DEC-006, DEC-007, DEC-010 · DT-D-04, DT-D-06 · BDR-11, BDR-13, BDR-14, BDR-15, BDR-17 · KPI-01, KPI-03, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** BA đối chiếu member/tiền nhiệm; người lập Summary giữ các bản riêng cho đến khi đủ căn cứ hợp.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V34 · F19/D60 | T0 thiếu L, T1 có L chứng minh P1/P2 nguyên vẹn | Lập lại membership và B cho từng bản, đọc lại T0 | T0 1:2 B=0/1; T1 1:1 B=1/1 | T0 1:2 B=0/1; T1 1:1 B=1/1 | PASS | PASS | Mỗi bản 1 unit. Truy hai chiều qua FM-A-28 ↔ FLD-A-009. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V35 · 003C · lỗi trên F19 | Đem membership T1 áp ngược vào T0 | Kiểm chứng từ hiện có ở T0 và so tập member | T0 thiếu L; mất 1 Candidate P | T0 thiếu L; mất 1 Candidate P | FAIL | PASS | Loại hồi tố. Truy hai chiều qua FM-A-21 ↔ FLD-A-002. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-10.2 · Hợp báo cáo có chồng phạm vi

**Đối tượng và grain.** Hai báo cáo × tập member × cùng C/T/version tương thích. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** So phần giao từng unit, danh tính, kết quả và hiệu lực rồi mới lấy hợp. PASS khi có đủ quan hệ tương thích, mỗi unit chung chỉ một lần. FAIL điều kiện hợp khi thiếu phiếu hoặc bản mâu thuẫn. Nếu chưa chứng minh được thì tổng hợp chưa xác định; kỳ khác nằm ngoài phép hợp này.

**Đường truy hai chiều.** FM-A-18 → FLD-EV-011 · FM-E-01 → FLD-E-001 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015.

**Căn cứ theo chức năng.** BR-E-01, BR-E-06 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-06 · BDR-10, BDR-14, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** BA đối chiếu member/tiền nhiệm; người lập Summary giữ các bản riêng cho đến khi đủ căn cứ hợp.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V36 · F24/E44 | a={S1,X1}, b={X1,U1}, phiếu xác minh X1 cùng bản | So từng member/version rồi lấy hợp | S1,X1,U1; B=1/3 | S1,X1,U1; B=1/3 | PASS | PASS | Công bố hợp có chứng cứ. Truy hai chiều qua FM-E-01 ↔ FLD-E-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V37 · F24/E44 biến thể gốc | Thiếu phiếu nhận diện X1 hoặc phiên bản không tương thích | Thử chứng minh X1 là cùng đơn vị tại cùng T/version | 2 báo cáo riêng; B hợp=— | 2 báo cáo riêng; B hợp=— | FAIL | PASS | Chặn hợp nhất. Truy hai chiều qua FM-E-01 ↔ FLD-E-001. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

#### DQ-11.1 · Đủ đường truy và bảo toàn vị trí

**Đối tượng và grain.** Mỗi bản × locator/vùng; từng unit/phía thiếu; mỗi đại lượng × thành viên trên bản báo cáo. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Lần xuôi và ngược theo §4–5. PASS khi raw inventory khớp từng phần tử và mọi đoạn có căn cứ hoặc ghi được giới hạn đã rà. FAIL khi mất/lặp locator, nhánh 0 thiếu lý do hoặc số công bố vượt đường truy. Thiếu đối tác giữ phạm vi đã tìm. Header ngoài miền Candidate. Với W chỉ xét đoạn chi tiết→Summary.

**Đường truy hai chiều.** FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-27 → FLD-A-008 · FM-A-30 → FLD-A-011 · FM-A-31 → FLD-A-012 · FM-D-06 → FLD-D-004 · FM-D-07 → FLD-D-005 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-14 → FLD-KPI-010 · FM-E-16 → FLD-KPI-012.

**Căn cứ theo chức năng.** BR-D-05, BR-E-03, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-13, BDR-14, BDR-17, BDR-18 · KPI-07, KPI-10, KPI-12, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Nhân viên đối soát phục hồi đường truy theo bản nguồn; chuyên viên rà primary và người lập Summary rà contribution.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V38 · F08 | I1 mang R; phạm vi P đã rà, không có đối tác | Lần qua phạm vi đến phía I và tìm member P | 1:0; U; M_NO_P | 1:0; U; M_NO_P | PASS | PASS | Giữ I1 và phạm vi P. Truy hai chiều qua FM-A-30 ↔ FLD-A-011. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V39 · 003C · lỗi trên F20 | Trong sổ kê hai vị trí P/7,P/8, bản chép nhầm P/8 thành P/7 | So tập locator từng phần tử sau khi rà bội số | thiếu P/8; lặp P/7 | thiếu P/8; lặp P/7 | FAIL | PASS | Số dòng bằng nhau vẫn thiếu trace. Truy hai chiều qua FM-A-31 ↔ FLD-A-012. Không thay đổi vị trí fixture gốc. |
| V44 · 003C · partition theo contract | Giữ hai vị trí phân biệt của F20; trong phép thử kiểm kê thêm một vùng quote hỏng chưa gán, header theo sổ bản xuất | Đặt hai vị trí vào G, vùng vào U; kiểm giao, hợp và so từng locator, tuyệt đối không đếm giao dịch trong vùng | giao=0; hợp=R; header ngoài R | giao=0; hợp=R; header ngoài R | PASS | PASS | Đủ kiểm kê, vùng lỗi vẫn chờ xử lý. Truy hai chiều qua FM-A-31 ↔ FLD-A-012. Vùng bổ sung là giả thiết kiểm kê, không thuộc F20 gốc. |
| V45 · 003C · lỗi partition | Cùng phép kiểm trên nhưng sổ gán đặt P/7 vào cả G và U và bỏ vùng lỗi | Tìm phần tử giao và hiệu R trừ hợp; so sổ với bản nguồn | giao=P/7; thiếu vùng lỗi | giao=P/7; thiếu vùng lỗi | FAIL | PASS | Giữ raw, trả sổ cho người rà. Truy hai chiều qua FM-A-31 ↔ FLD-A-012. Đối chứng sổ logic, không tạo tệp raw. |
| V47 · W/E40, F25 | S1–4, F1/F2, X1, U1 trong I; Q1/O1 ngoài tập cặp; X1 có +172801 giây | So thành viên, rồi tính hai tổng, trung bình, max trên cùng H; cộng hai khoản F đã xác nhận | H=8; hai tổng=172801; hai TB=21600,125; max=172801; Fee=2000 | H=8; hai tổng=172801; hai TB=21600,125; max=172801; Fee=2000 | PASS | PASS | Chỉ xác nhận từ chi tiết W. Truy hai chiều qua FM-E-16 ↔ FLD-KPI-012. Từ chi tiết W, chưa có raw toàn luồng. |

#### DQ-11.2 · Grain Reason và kiểm primary

**Đối tượng và grain.** Một mã trên unit, nhiều vị trí phân biệt trên mã; 0..1 primary trên unit tại T. Áp dụng tại scope/C/T/version của lượt kiểm.

**Phép kiểm.** Từ từng vị trí gom theo unit/mã, xếp bậc và ASCII theo DEC-010. PASS khi mọi mã/locator còn truy được, primary đúng khi đủ mã; unit không có mã hợp lệ có thể vẫn phải rà. FAIL dữ liệu chi tiết khi đã có mã mà thiếu primary. Chưa có căn cứ mã thì giữ câu hỏi; unit ngoài quần thể KPI được trình riêng.

**Đường truy hai chiều.** FM-D-08 → FLD-D-006 · FM-D-09 → FLD-D-007 · FM-D-10 → FLD-D-008 · FM-D-11 → FLD-D-009 · FM-E-02 → FLD-E-002 · FM-E-11 → FLD-KPI-007.

**Căn cứ theo chức năng.** BR-D-02, BR-D-04, BR-D-05, BR-E-03 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-13, BDR-15, BDR-16, BDR-18 · KPI-07, KPI-13. Các ID chỉ phạm vi áp dụng của phép kiểm, không bổ sung cặp BR–BDR. **Owner và điều kiện rà lại.** Nhân viên đối soát phục hồi đường truy theo bản nguồn; chuyên viên rà primary và người lập Summary rà contribution.

| Lượt · fixture | Input và evidence | Cách dựng actual | Expected | Actual | DQ của đối tượng kiểm | Verification | Tác động / điểm cuối đường truy |
|---|---|---|---|---|---|---|---|
| V40 · F20/D57 | Một nhóm; P/7 thiếu amount, P/8 raw 1O | Xếp bậc reason rồi đếm unit và vị trí của A_VALUE | M_MULTI; A_VALUE; P/A/V=0/1/2 | M_MULTI; A_VALUE; P/A/V=0/1/2 | PASS | PASS | Giữ cả P/7 và P/8. Truy hai chiều qua FM-E-11 ↔ FLD-KPI-007. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V41 · E49 | x có ba mã, u có F_MISSING và u/7 lặp, q không có mã | Tách quần thể Review x,u,q; đếm primary hợp lệ và vị trí u/7 | Review 3; primary 2; q 0 mã; V=1 | Review 3; primary 2; q 0 mã; V=1 | PASS | PASS | q được giữ không tạo mã. Truy hai chiều qua FM-E-11 ↔ FLD-KPI-007. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |
| V42 · E51 | x,u có mã thiếu primary; q không có mã; u/7 lặp, u/8 bổ sung | Tách lỗi x,u khỏi q; kiểm thiếu primary trước/sau rà | Review thiếu 3→1; lỗi chi tiết x,u | Review thiếu 3→1; lỗi chi tiết x,u | FAIL | PASS | Rà chi tiết và báo thiếu primary. Truy hai chiều qua FM-D-10 ↔ FLD-D-008. Giới hạn ở lời xác nhận và vị trí nêu trong ca. |

## 3. Evidence Control

Một mục trong FLD-EV-001 (FM-A-08) dẫn đến **bản phiếu và vị trí của lời xác nhận**. Người rà ghi cho từng mục: ID/bản phiếu, issuer và vai trò có thẩm quyền, owner xử lý, đối tượng/phía/khoản/sự kiện, vị trí nội dung, scope, khoảng hiệu lực, T, version nguồn và bản tiền nhiệm hoặc quan hệ bổ sung, thay thế, tranh chấp. Kiểm riêng từng thuộc tính mà phiếu thực sự xác nhận. Tại T, hai phiếu có thể có hiệu lực cho hai mục đích khác nhau. Mẫu evidence logic và nguồn cung cấp kế thừa [đặc tả 003A, §4](phase_3_source_specification.md).

| Nhóm · điểm truy | Ai xác nhận, đối tượng, vị trí cần mở | Phép đánh giá được phép và giới hạn |
|---|---|---|
| H · FM-A-09 → FLD-EV-002 | Hai chủ nguồn, quy ước demo PO duyệt. Mở mục chỉ rõ hai hệ reference, phạm vi và bản nguồn có hiệu lực. | Cho phép so chuỗi nguyên văn giữa hai phía. H chưa chứng minh tính duy nhất của đối tác. A13/A16. |
| L/G · FM-A-10 → FLD-EV-003 | Chủ phía xuất chỉ rõ từng occurrence, gốc G, version và nội dung gốc để so nguyên vẹn. | F10 cùng G/7 và nguyên vẹn. F11 cùng P/7 nhưng raw đã đổi. L xác minh danh tính và phép so nội dung cung cấp hai kết quả riêng. |
| X · FM-A-11 → FLD-EV-004 | Chủ nguồn liên quan dẫn từng vị trí tới cùng sự kiện ghi thừa hoặc tới hai sự kiện độc lập. | X10 của F12 cho phép DUP_TRUE. X11a/b của F13 giữ hai sự kiện dù cùng mã. Cả hai ca còn cạnh tranh về ghép. |
| M · FM-A-12 → FLD-EV-005 | Chủ nguồn/người xác nhận chỉ ra sự kiện, phía, currency, chiều, cơ sở gross/net hoặc loại mốc, offset, precision ở mục phiếu. | Xét riêng miền Δ, mô hình cầu nối và miền Δt. Chứng minh cùng giờ chưa chứng minh cùng sự kiện (C14). |
| F · FM-A-13 → FLD-EV-006 | Chủ phí xác nhận danh tính khoản, giao dịch, VND, phạm vi/phần khoản và hiệu lực. Lần đến mọi phiếu của khoản. | Cộng khoản xác nhận một lần, kể cả nhiều phiếu như B21. Khi chưa xác nhận được hai lời nói về cùng một khoản thì giữ mở việc hợp nhất. |
| J · FM-A-14 → FLD-EV-007 | Chủ điều chỉnh xác nhận khoản, dấu tác động lên net, số tiền, giao dịch, version và vị trí lời xác nhận. | F02 có J+500. B26 vẫn có J0 dù phí tranh chấp. J thiếu làm mở residual cần J. |
| S-I và S-P · FM-A-15 → FLD-EV-008, FM-A-16 → FLD-EV-009 | Chủ I và chủ P xác nhận riêng raw, nghĩa, sự kiện, chiều và khoảng hiệu lực. Lần mỗi phía về đúng dòng MAP-D và mục phiếu tại T. | D59.a/b cho hai nghĩa P tại hai T. Lưu literal và UNKNOWN khi không xác lập được nghĩa. |
| B · FM-A-17 → FLD-EV-010 | Người xác nhận nghiệp vụ của ca chỉ đúng cặp, hai nghĩa trạng thái, cùng sự kiện và T mà chúng khác nghĩa. | Có B phù hợp mới dùng khác nghĩa xác nhận cho S_DIFF. B ở T0 không xác nhận cho T1. |
| Phạm vi, kỳ, độ đủ và bản | Chủ nguồn cấp, BA xác minh từng khai báo: FM-A-18 → FLD-EV-011, FM-E-18 → FLD-EV-013, FM-E-19 → FLD-EV-014, FM-E-20 → FLD-EV-015. | Chứng minh nguồn đã rà, danh sách kỳ C và đối tượng, thời điểm T, version/tiền nhiệm. Kiểm trước khi khẳng định rỗng, thiếu phía hoặc hợp báo cáo. |
| Phiếu rà · FM-A-19 → FLD-EV-012 | Người rà ký nhận đối tượng, locator, bằng chứng đã mở, câu hỏi, owner xử lý và phạm vi/lần rà lại. | Ghi tình trạng công việc, nhánh chưa gán và giới hạn. Phiếu rà chỉ xác nhận nội dung thuộc thẩm quyền người lập. |

**Disposition theo từng lời xác nhận.** Thiếu phiếu: ghi chính mục cần tìm, owner, phép so tạm dừng. Sai đối tượng hoặc sai nội dung: giữ nguyên phiếu và chỉ ra thuộc tính không khớp. Hết hiệu lực: vẫn dùng khi tái lập T cũ nằm trong khoảng. Bị thay thế: giữ cả hai bản, dẫn quan hệ thay thế và thời điểm hiệu lực thực sự. Tranh chấp: giữ tất cả lời còn cạnh tranh, rút giá trị phụ thuộc đến khi issuer xác nhận. Bổ sung mới chỉ mở một lần rà mới. Không tự chọn bản có ngày phát hành gần nhất.

## 4. Raw Data Integrity và Occurrence Completeness

**Bản xuất** bảo toàn nguyên gốc, nhận diện bằng phía, tên/bản, version và lần nhận (FM-A-05 → FLD-SRC-001). **Header** là record logic 1 của bản, dùng kiểm cấu trúc và truy về bản nguồn. **Bản ghi nghiệp vụ** là nội dung giao dịch được diễn giải theo contract. **Raw Occurrence** là lần xuất hiện định vị được của một record trong bản; cùng một nội dung có thể xuất hiện nhiều lần. Một occurrence đã định vị vẫn có thể sai số cột, sai giá trị hoặc chưa được gán Candidate. **Vùng raw lỗi** có dải vật lý quan sát được nhưng chưa biết ranh giới record là một đơn vị kiểm kê vùng, chưa có số occurrence nghiệp vụ xác định.

FM-A-06 → FLD-SRC-002 lưu số thứ tự logic gốc khi xác định được, dải dòng đầu/cuối cho ô nhiều dòng hoặc locator vùng lỗi. FM-A-07 → FLD-SRC-003 dẫn nội dung nguyên văn. Khi đọc lại hoặc sắp xếp để rà, đối chiếu bản gốc, từng locator, dải dòng, thứ tự, nội dung, BOM nếu có, khoảng trắng, số 0 đầu và ký tự lỗi. So bản trước/sau theo nội dung nguyên gốc và đối chiếu danh sách cặp (locator, nội dung), gồm cả header và vùng lỗi. Dấu kiểm toàn vẹn toàn bản có thể hỗ trợ phát hiện thay đổi; so từng cặp để tìm phần sai. Không ghi đè raw bằng token giải mã, giá trị VND hoặc mốc đổi zone. V39 cho thấy cùng số dòng vẫn mất P/8. Các ca giấy xác nhận logic; phép so byte trên CSV thật thuộc gói kiểm sau.

Sáu header của mỗi nguồn có đường truy riêng tới trường raw. Các cặp dưới đây cho phép mở lại đúng cột trong bản xuất tương ứng.

| Header | Internal I | Provider P |
|---|---|---|
| transaction_id | FM-A-01 → FLD-I-001 | FM-A-03 → FLD-P-001 |
| reference_id | FM-A-02 → FLD-I-002 | FM-A-04 → FLD-P-002 |
| amount | FM-B-01 → FLD-I-003 | FM-B-03 → FLD-P-003 |
| currency | FM-B-02 → FLD-I-004 | FM-B-04 → FLD-P-004 |
| status | FM-D-01 → FLD-I-005 | FM-D-02 → FLD-P-005 |
| transaction_time | FM-C-01 → FLD-I-006 | FM-C-02 → FLD-P-006 |

**Kiểm kê từng snapshot.** R gồm locator của từng record sau header hoặc vùng chưa tách ở phần dữ liệu của các bản nhận trong phạm vi kiểm kê. G gồm vị trí đã gán Candidate, U gồm các vị trí/vùng còn lại. Header hợp lệ theo sổ cấu trúc riêng, ngoài R và ngoài tập ứng viên. Nếu header hỏng đến mức chưa tách được ranh giới header/dữ liệu, ghi một locator vùng chưa phân định và đánh dấu chưa diễn giải; tránh đếm thêm header hoặc giả định số giao dịch bên trong. Tệp rỗng có chứng từ vẫn có bản khai và tình trạng header riêng.

| Phép đối chiếu | Điều kiện và hành động khi sai |
|---|---|
| Inventory → sổ → inventory | Với từng bản, G ∩ U = ∅ và G ∪ U = R. Đối lại từng locator, nội dung và version, tìm phần giao, phần thiếu, phần thừa và bội số lặp. Một vùng chưa tách nằm ở U như đúng một **vùng**. V44/V45 thử cả partition đúng và lỗi. |
| Gốc và nguyên vẹn | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 lưu tình trạng danh tính, gốc xác minh, nghi vấn và tính nguyên vẹn qua FM-A-22, FM-A-23, FM-A-24, FM-A-25. Có L và gốc đích danh mới xác nhận danh tính. Chỉ gộp occurrence có căn cứ nguyên vẹn và hết cạnh tranh danh tính. |
| Occurrence ↔ Candidate ↔ Unit | FM-A-26 → FLD-A-007 và FM-A-27 → FLD-A-008. Candidate có 1..n occurrence cùng phía. Một occurrence có 0..1 Candidate tại T; đã vào tập ứng viên phải thuộc đúng một Candidate. FM-A-28 → FLD-A-009 phân hoạch Candidate vào đúng một unit. Kiểm hai chiều, so hợp và giao tập thành viên của các unit. |
| Nhánh chưa gán | FM-A-31 → FLD-A-012 lưu locator, bản, scope/T, lý do, owner, phiếu hoặc evidence còn thiếu, phần ảnh hưởng và điều kiện gán lại. Theo dõi lỗi cấu trúc, ngoài tập ứng viên có căn cứ hoặc chờ xác minh. Thiếu H hoặc chưa rõ gốc tự nó chưa đủ loại occurrence. Giữ nhánh này ở Source Traceability/DQ và độ đủ Summary. Outcome chỉ sinh từ unit đủ tư cách đánh giá theo DEC-010. |
| Loại unit | Cặp đủ căn cứ là 1 I + 1 P; nhóm giữ tất cả Candidate cạnh tranh; đơn lẻ có một Candidate một phía. Đối tượng đánh giá phạm vi riêng dẫn bản khai và mọi vị trí liên quan, ghi thành viên thực có. Đối tượng Q/O đã đánh giá có thể có unit và outcome dù ngoài miền phép so cấp cặp. |

## 5. Data Lineage

Dùng [chỉ mục 003B](phase_3_field_mapping.md) và [định nghĩa từng field](phase_3_data_dictionary.md). Đối chiếu định nghĩa và hai chỉ mục cho 86 Field ID, 86 Mapping ID và cùng 410 cạnh input → mapping. Có 66 field trực tiếp ở bốn đầu ra. Kiểm lại 293 lượt viện dẫn BR–BDR thấy 77 cặp trực tiếp và 2 gián tiếp phân biệt. Các đường chọn kiểm ở C dùng 74 Field ID và 74 Mapping ID trong tập đã nghiệm thu. Với từng bước dưới đây, scope/C/T/version và thành viên **giữ đúng ca ghi tại dòng**; bản nào chưa được fixture định danh đến byte được đánh dấu giới hạn ở §1 và §8. Mở mapping để thấy tất cả input song song. Không suy cạnh trực tiếp chỉ vì hai field cùng xuất hiện trong một walkthrough.

| Đầu ra và khóa của lượt | Đường xuôi qua các điểm đổi grain | Đường ngược, điều kiện và giới hạn |
|---|---|---|
| **Reconciliation Results** · F08, một unit trong phạm vi tại T của F08 | I1 và bản khai phạm vi đã rà P → FLD-A-007 qua FM-A-26 (occurrence → Candidate), FLD-A-009 qua FM-A-28 (Candidate một phía → unit), FLD-A-011 qua FM-A-30 (unit × phía thiếu). FM-D-04 → FLD-D-002 cho một đánh giá/chiều. FM-D-05 → FLD-D-003, FM-D-06 → FLD-D-004 và FM-D-07 → FLD-D-005 cho một nhánh, outcome và basis ở unit. | Theo BR-A-02, BR-D-03, BR-D-05, DEC-002/010 và DT-D-04, lần từ U qua basis thiếu P về unit I1, reference R, bản khai và tập P được rà. F08 không có locator P đối ứng. |
| **Exception List** · F20, Review Population của chính ca | BR-D-02/04, DEC-010. Hai vị trí raw P của một nhóm → đánh giá dòng và FM-D-08 → FLD-D-006 (unit × mã × vị trí). FM-D-09 → FLD-D-007 (unit × mã), FM-D-10 → FLD-D-008 và FM-D-11 → FLD-D-009 (unit). | Từ nhóm U theo DT-D-04 và M_MULTI lần lại primary; từ additional A_VALUE trở về cả P/7 và P/8. Lỗi amount cấp dòng còn quan sát được dù nhóm chưa có phép so tiền cấp cặp. |
| **Source Traceability** · F10/F11, hai case độc lập tại T từng ca | BR-A-03/05, BR-D-05, DEC-006/010. FLD-SRC-003 tại FLD-SRC-002 trong FLD-SRC-001 + L/G qua FM-A-10 → FLD-EV-003. FM-A-22, FM-A-23, FM-A-24, FM-A-25 xác định tình trạng, gốc, nghi vấn và nguyên vẹn. FM-A-26, FM-A-27, FM-A-28 cho tập Candidate, quy thuộc và unit. | Từ cặp F10 (DT-D-06) tìm lại cả hai occurrence I dù một Candidate. Từ nhóm F11 (DT-D-04) tìm cả P1/P2, L và hai raw khác nhau. Với vị trí ngoài G dùng FM-A-31 và FLD-A-012 để quay lại vùng/lý do theo §4. |
| **Business Summary** · F02, một cặp và khoản đã xác nhận trong snapshot của F02 | BR-B-04/05, BR-E-04, DEC-004/007, DT-D-05. I1/P1 + M và phiếu theo khoản → FM-B-07 → FLD-B-003, FM-B-08 → FLD-B-004. FM-E-03 → FLD-E-003 (đại lượng × thành viên), FM-E-04 → FLD-E-004 (điều kiện công bố), FM-E-14 → FLD-KPI-010 (bản × đại lượng). | Từ Fee trở về tập khoản và từng F. Dùng danh tính và phía giao dịch để mở cặp, raw gross/net và căn cứ M. Dẫn riêng J và coverage của cầu nối. F02 cho phép lần tới I1/P1 ở mức fixture; không có bản CSV đầy đủ để xác minh vị trí vật lý. |

**Fan-out và fan-in.** Một phiếu có thể đi vào nhiều mapping, một unit có sáu FLD-D-002 khác chiều; không nhân unit hoặc tiền theo số chiều/phiếu. Một mã trên unit có nhiều vị trí. FM-E-11 → FLD-KPI-007 lần từ quần thể và P(c), A(c), V(c) về tập primary, tập mã và tập vị trí **trên đúng snapshot**. Với Fee/J lấy tập khoản trước tổng, với Timing lấy tập cặp H, với tỷ lệ lấy unit đúng tử/mẫu. Kiểm scope, member, khoản, vị trí và version trước khi so số. V18, V39 và V45 bắt lỗi dù số phiếu hoặc số dòng giữ nguyên.

## 6. Assessment Snapshot và Version Control

Một snapshot nhận diện scope, C, T, version và bản tiền nhiệm (nếu là bản cập nhật). Cố định danh sách bản xuất/lần nhận và locator, mục evidence cùng hiệu lực, tập Candidate mỗi phía, unit hoặc đối tượng phạm vi riêng. Khi dữ kiện mới đến, lập lần rà mới, dẫn bản trước và lý do. So lần lượt phần thêm/rút/thay về raw, evidence, membership, từng đánh giá, outcome/basis/reason và contribution. Kết quả lịch sử phải tái lập từ tập đã chốt tại T cũ dù người rà hiện đã biết phiếu mới. Đối chiếu C, T, version với FLD-EV-013, FLD-EV-014, FLD-EV-015; membership và bản báo cáo với FLD-A-002, FLD-A-009, FLD-E-001. Khi thiếu căn cứ về tiền nhiệm, lưu câu hỏi thay vì hợp bản.

| So trước/sau | Dữ kiện và kết quả dựng lại | Kiểm hồi quy hoặc điều kiện chặn |
|---|---|---|
| F19 · cùng phạm vi, T0 → T1 | T0 có raw I1/P1/P2, chưa có L. Candidate I1, P1, P2 trong một nhóm. T1 bổ sung L dẫn P1/P2 về **một gốc P/7 nguyên vẹn**. Cũng ba occurrence đó, hai Candidate trong một cặp. Xem walkthrough D. | Thay đổi quan hệ, bằng chứng, đánh giá Matching, outcome, reason và B theo từng snapshot. Quay lại T0 vẫn tìm đủ P1, P2 là hai Candidate. V35 bắt việc dùng ngược L. Khi tách lại Candidate ở bản sau, đối ngược từng occurrence về gốc, giữ các quan hệ lịch sử. |
| F24/E44 · hai phạm vi chồng tại cùng C/T | a={S1,X1}, b={X1,U1}. Hai phiếu xác nhận X1 là cùng unit, cùng kết quả và bản tương thích. Giao={X1}, hợp={S1,X1,U1}; Successful Rate B = 1/3. | Ở biến thể thiếu xác minh X1 hoặc bản không tương thích, hai tập báo cáo vẫn riêng, tổng hợp chưa xác định. So theo từng member kể cả khi hai tổng riêng trùng số. F24 không phải vòng cập nhật T0/T1 của F19. |

## 7. Impact Analysis và Publication Control

Người lập Summary dùng FM-E-03 → FLD-E-003 để lưu thành viên đóng góp, thiếu hoặc ngoài miền theo **đại lượng**. FM-E-04 → FLD-E-004 quyết định có thể công bố phần nào của bản. Luôn lưu tử/mẫu, đơn vị và phạm vi thực có. Trong bảng, reason/outcome là kết quả theo DEC-010 khi đủ điều kiện của fixture; DQ chỉ rõ tiền đề nào đạt hoặc lỗi.

| DQ | Input / phép so / chiều phụ thuộc | Đánh giá độc lập, outcome hoặc reason | Contribution, giới hạn công bố và điều kiện xử lý |
|---|---|---|---|
| 01 | Nguồn thiếu hoặc thiếu phiếu cho Matching/Fees. | E43 chỉ xác nhận đã nhận I. F08 đủ phạm vi rà mới có M_NO_P. F15 bộ 2 U, F_MISSING khi F thiếu. | KPI-03 toàn kỳ chờ P; KPI-11 giữ cặp thiếu r trong coverage. Chủ nguồn gửi bản, chủ khoản xác nhận F/J. |
| 02 | B12 sai VND, C13 sai lịch, F20 hai lỗi amount ở vị trí khác nhau. Dữ kiện hợp lệ của chiều khác vẫn dùng. | C13 FAIL ngày lịch, Timing thiếu căn cứ. Chỉ gán T_DATA/A_VALUE khi đủ điều kiện danh mục; D57/F20 giữ A_VALUE ở dòng dù cấp cặp ngoài miền. | KPI-09/12/13 công bố phần so được cùng số thiếu/ngoài. Giữ raw sai, owner xác minh ô/vùng. Không suy A_DIFF/T_OUT từ lỗi nhập. |
| 03 | F06 Fee mâu thuẫn nên Expected Net và r phụ thuộc thiếu. | Timing +172801 s độc lập. Trong phạm vi, DT-D-03 cho X, basis Timing, primary E_CONFLICT và additional T_OUT. | KPI-05 có một X; KPI-11 giữ một cặp thiếu r; KPI-12 có cặp ngoài ngưỡng đủ mốc. Chủ phí xác định mục hiệu lực. |
| 04 | F11 gốc xác minh nhưng nguyên vẹn FAIL. B21 hai phiếu cho một khoản. | F11 nhóm 1:2, DT-D-04 U, M_MULTI và DUP_CHANGED; giữ raw quan sát từng bản. X10 ở F12 cung cấp ngoại lệ độc lập. | KPI-08 hoãn số đại diện tranh chấp. KPI-10 chỉ cộng khoản xác nhận một lần. Chủ nguồn/owner khoản cung cấp L/G/X hoặc danh tính khoản. |
| 05 | A16 thiếu H hoặc F09 còn nhiều ứng viên, Matching chưa xác lập cặp. | Unit đơn lẻ hoặc nhóm theo căn cứ mỗi ca; F09 U/M_MULTI. Quan sát raw từng phía vẫn giữ. | KPI-01/03 dùng unit đúng snapshot; tiền/giờ cấp cặp ngoài miền. Chủ I/P xác nhận H và rà cạnh tranh. |
| 06 | E50 tiền bằng nhau nhưng thiếu M, Δ đủ/thiếu/ngoài = 0/1/0. F15 tổng hai cặp = 0/1/1, r thiếu ở bộ 2. | F15 U với A_BASIS hoặc F_MISSING theo từng cặp. Status/Timing độc lập tiếp tục; đổi currency/chiều/cơ sở làm thay miền so. | KPI-09/11/13 giữ tử/mẫu riêng. Tổng Δ chưa xác định khi thiếu căn cứ; gross/net đã xác nhận nằm ngoài Δ trực tiếp. Chủ ngữ nghĩa cấp M hoặc F/J. |
| 07 | D41 phiếu mới tranh chấp chính cơ sở gross của P. D59 B và S có hiệu lực theo T. | D41 rút phép trừ, U/E_CONFLICT khi không còn X độc lập. D59.a là X/S_DIFF, D59.b là S không reason khi các chiều khác đạt. | Số quan sát có thể truy. Hoãn tổng đại diện hoặc kết luận phụ thuộc lời tranh chấp; owner chứng từ xử lý. |
| 08 | C06 PASS tiền đề mốc nhưng +172801 giây ngoài ngưỡng; C09/C17 thiếu điều kiện so. | Khi đủ cặp và điều kiện DT có thể dùng T_OUT cho ngoài ngưỡng. Với riêng fixture C chưa suy outcome toàn unit. Status/Amount độc lập. | KPI-12 tính trong/ngoài/thiếu trên cặp liên kết; H chỉ gồm cặp so được. Giữ offset và precision, owner xác minh phần thiếu. |
| 09 | F17 Q và O; F23 so kỳ rỗng đã xác nhận với thiếu P. | Q giữ trong Ω dù chưa rõ phạm vi; O có bằng chứng ngoài. Mẫu I rỗng làm B chưa xác định. | E43/F23 thiếu nguồn chỉ công bố phần đã nhận, còn kỳ rỗng xác nhận báo NΩ=0 và B=—. Chủ nguồn/BA xác nhận nguồn và kỳ, giữ đối tượng chưa phân kỳ để rà. |
| 10 | F19 membership thay đổi; F24 chưa chắc phần giao hoặc version. | Giữ outcome từng bản; trên F24 thiếu chứng cứ vẫn xem được thành viên từng báo cáo. | KPI-01/03/13 và các tổng chỉ hợp khi đủ scope, C, T, version và chứng minh member. BA/người lập Summary xác minh phần giao, giữ riêng phần chặn OQ-F-07. |
| 11 | E51 thiếu primary ở x,u; E49 q không có mã hợp lệ. Đếm mã, vị trí, unit đúng grain. | Basis phạm vi của q vẫn hợp lệ; E51 cần rà chi tiết, không phát sinh outcome mới. F08 phía P vắng vẫn có trace về phạm vi đã rà. | KPI-07 ghi quần thể, số thiếu primary và phần lỗi chi tiết. Hoãn số công bố như đầy đủ khi mất locator/contribution. Người rà truy vị trí và người lập Summary đối lại từng member. |

**Bảo toàn ngữ nghĩa KPI.** KPI-02 Direct Rate A bổ sung, KPI-03 Successful Rate B chính, KPI-04 Resolved Rate C chỉ để so sánh, KPI-05 Exception Rate chính, KPI-06 Inconclusive Rate trong phạm vi chính và toàn tập bổ sung. Công bố đúng phân số trên cùng bản theo DEC-007. E37 kiểm 100% trên (1+1+1)/3 dù ba số đã hiển thị cộng thành 99,99%. OQ-F-09 chặn riêng giá trị hiển thị phụ thuộc quy ước điểm giữa. Mẫu 0 hoặc giá trị chưa xác định giữ nguyên ý nghĩa. Dấu 0 cần căn cứ ở đúng grain.

## 8. Walkthrough, acceptance, Open Questions và handoff

### A. Một tổng phí trong Business Summary · F02

**Expected đã chốt:** Fee 2000 VND, J +500 VND, Expected Net = Actual Net = 98500 VND, r=0. **Actual:** rà tập thành viên chỉ có cặp I1/P1 của F02 và cùng snapshot, một khoản phí có phiếu và một điều chỉnh dương riêng. Đọc raw gross 100000 I và actual net 98500 P. Áp đúng M của mô hình demo: 100000 − 2000 + 500 = 98500, trừ 98500 còn 0. Quyết định DT-D-05 cho cặp sạch cần cầu nối. **PASS cấp tài liệu.**

Kiểm ngược theo BR-B-04, BR-B-05, BR-E-04, DEC-004/007: FLD-KPI-010 qua FM-E-14 mở từng contribution FLD-E-003 (FM-E-03), điều kiện FLD-E-004 (FM-E-04), khoản phí FLD-B-003 (FM-B-07) và điều chỉnh FLD-B-004 (FM-B-08). Từ từng khoản mở FLD-EV-006 (FM-A-13) hoặc FLD-EV-007 (FM-A-14), lời M qua FLD-EV-005 (FM-A-12), từng mục phiếu FLD-EV-001 (FM-A-08) và cặp FLD-A-009 (FM-A-28). Truy qua Candidate về raw I1/P1 và cơ sở gross/net. Đường xuôi qua FM-B-11 → FLD-B-007, FM-B-12 → FLD-B-008, FM-B-13 → FLD-B-009 và FM-B-14 → FLD-B-010 tái lập expected net, actual net và residual ở grain cặp. Dữ liệu hiện có chỉ nêu I1/P1 và nội dung nghiệp vụ, chưa định danh byte, số dòng CSV hoặc tên tệp phiếu thật.

**B21 là đối chứng độc lập.** Hai dẫn chiếu cùng F1 tạo tập khoản {F1}; 500000 − 5000 + 0 − 495000 = 0. Lấy hai phiếu làm hai khoản tạo residual giả −5000. B21 có bộ số riêng, không đưa 5000 vào tổng F02.

### B. Một Reason có nhiều vị trí · F20

**Expected:** một nhóm, primary M_MULTI, additional A_VALUE, P(c)/A(c)/V(c)=0/1/2 cho A_VALUE. **Actual:** unit gồm I1, P1 và P2. Qua nhóm cạnh tranh và DT-D-04 có U. P/7 thiếu amount, P/8 chứa literal 1O. Tập vị trí của A_VALUE là {P/7,P/8}, sau khi đảo thứ tự đọc vẫn đúng hai phần tử đó. Theo bậc 1 và 7, M_MULTI đứng trước A_VALUE; trong quần thể rà, tập primary A_VALUE rỗng, tập unit có A_VALUE chỉ có nhóm này. **PASS cấp tài liệu.**

Đường truy BR-D-02/04, BR-E-03, DEC-010/007: raw P/7, P/8 → FM-D-08 → FLD-D-006 (hai vị trí trên cùng mã/unit) → FM-D-09 → FLD-D-007 (một mã trên unit) → FM-D-10/FLD-D-008 và FM-D-11/FLD-D-009 (vai trò trên unit) → FM-E-11/FLD-KPI-007. Truy ngược từ V đến cả hai vị trí tương ứng, từ A đến unit và từ P về primary. Với F20, không suy A_DIFF cấp cặp từ literal lỗi.

**Đối chứng primary.** Ở E49, Review={x,u,q}; x và u có primary, q không có mã độc lập, giữ q trong Review và báo một thiếu primary. Dẫn lại u/7 hai lần chỉ là một vị trí. Ở E51 trước rà, Review thiếu primary 3 (x,u,q), trong đó hai lỗi chi tiết x,u đã có mã. Sau xử lý chi tiết thiếu còn 1 là q; Confirmed thiếu 1→0. u/7 lặp được rút về một vị trí, u/8 là vị trí phân biệt của T_DATA. Rà lại ba quan hệ mã–unit của x và hai của u cho ΣA=5 trong Review. Không tạo reason cho q để giảm số thiếu.

### C. Một phía thiếu · F08

**Expected:** unit 1:0, DT-D-04, INCONCLUSIVE trong phạm vi, M_NO_P. **Actual:** I1 mang R, chỉ thấy một Candidate I sau khi đã rà tập P trong phạm vi của ca. Unit đơn lẻ, phép so tiền, giờ và status cấp cặp ngoài miền. Sáu đánh giá theo chiều dẫn tới nhánh thiếu đã mô hình hóa, basis là phía P không có ghi nhận tương ứng trong phạm vi đã rà. I=1, Uᵢ=1. **PASS cấp tài liệu.**

Truy ngược qua FM-D-06/FLD-D-004 → nhánh DT và basis FM-D-07/FLD-D-005 → bằng chứng Matching ở FM-D-04/FLD-D-002 → FM-A-30/FLD-A-011 → unit I1, reference, khai báo scope và độ đầy đủ. Quay lại được I1 và điều kiện tìm ở P; điểm dừng phía P chính là tập đã rà. Không có bản ghi P để viện dẫn. Theo BR-A-02, BR-D-05, DEC-002/010. F23/E43 là ca riêng chỉ mới nhận nguồn I; ở đó chưa chứng minh rà đủ nguồn P, hoãn KPI toàn kỳ.

### D. Một kết quả qua hai snapshot · F19

**Expected:** T0 nhóm U, Successful Rate B=0/1; T1 cặp S, B=1/1. **Actual:** tại T0 lập tập Candidate {I1,P1,P2}; membership một nhóm 1:2, P1 và P2 chưa chứng minh cùng gốc, M_MULTI, DT-D-04. Tại T1 L xác minh hai lần xuất P1/P2 cùng gốc P/7 và nguyên vẹn; Candidate P có đúng hai occurrence, cùng Candidate I tạo một cặp. Các chiều còn lại đủ, DT-D-06, RECONCILED, không reason. Trong cả hai snapshot, một unit ở mẫu. Đọc ngược T0 trả lại hai Candidate P riêng và cả hai vị trí. **PASS cấp tài liệu.**

Cùng scope, ghi riêng bản chốt tại T0 và bản cập nhật tại T1 theo nhãn của F19. BR-A-03, BR-D-05, BR-E-02, DEC-006/010/007. L → FM-A-10/FLD-EV-003 → FM-A-23/FLD-A-004 và FM-A-25/FLD-A-006 → FM-A-26/FLD-A-007, FM-A-27/FLD-A-008 → FM-A-28/FLD-A-009 → đánh giá và outcome FM-D-06/FLD-D-004 → contribution FM-E-03/FLD-E-003 → B qua FM-E-07/FLD-KPI-003. Truy ngược B từng bản về đúng unit, đúng danh sách Candidate, từng occurrence và các phiếu hiện có lúc đó.

### Đối chứng W và giới hạn bằng chứng

Trên chi tiết W/E40 tại cùng C/T/version, I={S1,S2,S3,S4,F1,F2,X1,U1}; Q1 và O1 thuộc Ω, ngoài tập cặp so được. Các phân số KPI-02, 03, 04, 05, 06 trong phạm vi và 06 toàn tập lần lượt 4/8, 6/8, 6/7, 1/8, 1/8 và 2/10. Tập phí xác nhận chỉ gồm khoản 1000 của F1 và khoản 1000 của F2; ΣFee=2000 VND, J=0 trên phần xác nhận, r=0 trên 2/3, U1 thiếu. Bảy Δt bằng 0 và X1 có +172801 giây → 7 trong, 1 ngoài, 0 thiếu, H=8; ΣΔt và tổng độ lớn đều 172801 giây, hai bình quân cùng 21600,125 giây, max độ lớn 172801 giây. W01–W10 lần lượt được đối chiếu qua A13, F10/F11, F01/F03, F02/B21, F06/F15, bốn biên C, D59, F20, F15/E50/W và F19. F25/E40 chỉ tái lập được từ chi tiết W. Xác nhận toàn bộ raw-to-summary cần bộ source/evidence thống nhất của 003D/E.

### Báo cáo AI Verification và checklist bàn giao

| Mục nghiệm thu | Bằng chứng và kết quả ở phạm vi tài liệu |
|---|---|
| C-AC, REV-003C-01 | Đối chiếu tại §1. 11 DQ, 16 phép kiểm con, 47 lượt ở §2, bốn walkthrough A–D. Actual đúng expected cho 47/47 lượt; đủ cả ca DQ đạt và DQ lỗi ở mỗi DQ gốc. |
| REV-003C-02 | §4, V05–V07, V39, V44–V45. Header, occurrence định vị, vùng lỗi và nhánh chưa gán có giới hạn và trách nhiệm riêng; bất biến kiểm theo phần tử. |
| REV-003C-03 | §2, §7. V10, V28, V13, V23 và V02/V32 đối chiếu lần lượt fixture C13, C06, F06, F15/E50 và F23/E43. Ba lớp DQ, nghiệp vụ và AI Verification đã tách. |
| REV-003C-04 | A–D, B21 độc lập với F02, E49 so E51, F24/E44 và V47. So đúng thành viên, khoản, vị trí và version. |
| P3-AC-03 / P3-AC-06 | Đạt phần đặc tả ca đạt/lỗi, raw, evidence, version và danh sách OQ của C. Hai tiêu chí cấp phase chờ kiểm chứng và quyết định của PO. |
| REV-P3-01 / REV-P3-02 | §2–5 nêu owner, nguồn, grain, cardinality; expected fixture được cố định trước actual. W là đối chứng, không phải raw input. |
| REV-P3-03 / REV-P3-04 | §5–8 so tập phần tử trước số tổng. Kết quả AI ở đây thuộc cấp tài liệu; ChatGPT Reviewer, HUMAN UAT, nghiệm thu task và phase closure là các mốc riêng. |

| Nội dung CHG-024/025 | Điểm tái kiểm |
|---|---|
| 1 · Cardinality hai chiều | §4, F10/F11 và walkthrough D. |
| 2 · Source Original và nguyên vẹn | V14–V16. Danh tính P/7 xác minh vẫn có thể có hai raw khác nhau. |
| 3 · Occurrence chưa gán | §4 và V44/V45. Rà đủ nhánh 0, locator, owner và giới hạn công bố. |
| 4 · Đủ phiếu và hiệu lực | §3, V02–V04 và V25–V27. |
| 5 · Tranh chấp Fee/Adjustment | V12/V13 và DQ-04.2. Rút khoản phụ thuộc, giữ J0 và Timing khi có căn cứ độc lập. Áp cùng nguyên tắc khi tranh chấp chính J. |
| 6 · Reason, vị trí, primary | Walkthrough B, V40–V42; E49/E51 tách không có mã hợp lệ với lỗi thiếu primary. |
| 7 · Membership giữa các bản | §6, V34–V37. |
| 8 · Grain và nhân bản | §5, V17/V18 và V39/V40. |
| 9 · KPI Contribution đến raw/evidence | A và B, §5; giới hạn raw vật lý nêu tại từng ca. |
| 10 · Giới hạn công bố | §7, E37/E43/E44/E50, W. |
| 11 · Đường dẫn tương đối | Các liên kết tài liệu dùng đường dẫn tương đối tính từ docs. |

REV-003B-01–07 được kế thừa lần lượt ở sổ raw §4, hai chỉ mục §5, ngữ nghĩa giá trị §2/7, miền KPI §7/8, grain chiều/mã/vị trí §5, membership §4/6 và KPI semantics §7/8. Bằng chứng của 003C chưa phát hiện thay đổi cần áp cho deliverable đã nghiệm thu. C-AC chờ ChatGPT Reviewer và HUMAN UAT của PO.

### Open Questions và bàn giao 003D/E/F

13 mục sau tiếp tục **OPEN** đúng điều kiện carry-forward của CHG-022. Owner và phạm vi chặn lấy từ [Business-to-Data Handoff](phase_2_business_to_data_handoff.md).

| OQ | Nội dung | Owner và điều kiện tiếp tục | Giới hạn và phần demo tiếp tục được |
|---|---|---|---|
| OQ-F-01 | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. |
| OQ-F-02 | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. |
| OQ-F-03 | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. |
| OQ-F-04 | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. |
| OQ-F-05 | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. |
| OQ-F-06 | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. |
| OQ-F-07 | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. |
| OQ-F-08 | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. |
| OQ-F-09 | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. |
| OQ-F-10 | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. |
| OQ-F-11 | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. |
| OQ-F-12 | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. |
| OQ-F-13 | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. |

**003D** chuẩn bị manifest cho đúng scope/C/T/version, hai nguồn raw và evidence synthetic, vị trí/ranh giới, ca thiếu chủ đích, quan hệ tiền nhiệm và expected chốt độc lập. Lưu oracle riêng, không đưa outcome kỳ vọng, reason hay KPI đích vào header hoặc lời xác nhận đầu vào. **003E** dựng actual độc lập trên cùng bộ raw/evidence, đối lại tập member, khoản, vị trí, version rồi mới so giá trị; lập ma trận toàn phase và ghi từng sai khác/đoạn đứt. **003F** cung cấp HUMAN UAT hai vai trò và handoff cấp phase. Việc nghiệm thu C, giao task tiếp theo và quyết định Phase AC thuộc PO.
