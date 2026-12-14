# TASK-003E.4 · Traceability Matrix

**Bản trình Reviewer và PO · 11/12/2026 · Demo MVP A (KH8).** Ma trận mô tả quan hệ nghiệp vụ tại baseline CHG-022–027. 003E.2 dừng tại v3, PARTIAL DELIVERY. 003E.3 là NOT_PERFORMED theo quyết định PO. [Kết quả kiểm tra, custody và ngoại lệ](phase_3_validation_report.md).

## Cách tra cứu và đọc coverage

Bắt đầu từ REQ ở §1. Qua BR/BDR ở §2 để tìm nhóm logic, field và mapping ở §3. Chỉ mục §4 nối DQ, DT, Reason và KPI tới các ca lịch sử. Tra các ca ở §6 và snapshot ở §7. Chiều ngược bắt đầu ở snapshot hoặc đầu ra rồi tìm Mapping ID, Field ID, input và tuple T/G. Chỉ các tuple §2 có nghĩa T/G chính thức. Dẫn chiếu cùng chức năng ở các mục sau không thêm một tuple.

**Tài liệu** = có định nghĩa hoặc quan hệ có nguồn. **Fixture/expected** = có ví dụ hoặc oracle đóng băng, với phạm vi nêu tại dòng. **PARTIAL** = có artifact của một công đoạn. **NOT_RUN** = chưa hoàn thành lượt nghiệp vụ trên snapshot. **NOT_PERFORMED** = PO dừng phép so expected/actual. Dấu “—” là không có liên kết trực tiếp được nguồn viện dẫn. Locator của raw/checkpoint chỉ dùng cho lớp đã bàn giao.

**Đầu mối nguồn.** Các mục §1–7 dùng Phase 2 Validation Report, Business Rules, Business UAT, Business-to-Data Handoff, Decision Table, KPI Dictionary và các deliverable 003A–D. Mục/case/ID trong bảng là khóa tra cứu trong tài liệu tương ứng. Ràng buộc Demo MVP A và hai vai trò ở [Business Analysis](phase_1_business_analysis.md).

## 1. Hai mươi yêu cầu nghiệp vụ

RTM đã duyệt giữ ngữ cảnh vai trò, đầu ra, DEC/BR, UAT và phê duyệt của từng yêu cầu. Các cột số rút gọn giữ tiền tố ở tiêu đề. [RTM Phase 2](phase_2_validation_report.md) · [Business Rules](phase_2_business_rules.md) · [MVP Scope](phase_1_mvp_scope.md).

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
| REQ-C-04 | BA/PO cần dữ kiện ngày, kỳ và phạm vi rà · Business Summary, đầu vào E · DEC-005, BR-C-04; kỳ KPI sau đó được duyệt theo DEC-007 · C15–17, C22 | 01–06 · 01/12/13 | 18/19/23 | CHG-015/016 |
| REQ-D-01 | Nhân viên · Reconciliation Results · DEC-002–006, DEC-010 → 01/03 → 01–06 · D01/02/28/34/40–46/52–56/58/59/61. Raw, trạng thái tại T, căn cứ outcome. | 01–06 · 01–06 | 01–19 | CHG-018/019 |
| REQ-D-02 | Chuyên viên · Exception List · DEC-010, REV-P2-03 → 02/04/05 → 01/03/04 · D08/20/28/30–32/37/40/41/50/57/61. Bậc, toàn bộ vị trí, chứng cứ còn hiệu lực hoặc tranh chấp. | 01/03/04 · 05/07 | 05–08/12/14/16/20 | CHG-018/019 |
| REQ-D-03 | Hai vai trò · Source Traceability · DEC-001–006, REV-B-05, DEC-010 → 01–05 → 01–06 · D01–61. Liên kết lần xuất hiện, ghi nhận, ứng viên, phạm vi, chứng từ, DT và lần đánh giá. | 01–06 · 01/07 | 06/07/10/11/19/20 | CHG-018/019 |
| REQ-D-04 | BA/PO · Business Summary · DEC-001/010 → 02–05 → 01–06. Quyết định KPI thuộc DEC-007 · D02/19–21/29–32/38/47–50/52/57/60. Đơn vị, cấp reason, phạm vi kỳ và tiền nguồn. | 01–06 · 01–07 | 19–25 | CHG-018/019 |
| REQ-E-01 | Reconciliation Results và Business Summary · Nhân viên kiểm đủ đơn vị, tỷ lệ và phiên bản. DEC-002/006/010 → DEC-007 · BR-E-01/02/06/07 → KPI-01–06/13 · E01–15,29–37,40,43–44 | 01–06 · 01–06/13 | 01–04/17/19/23–25 | CHG-020/021 |
| REQ-E-02 | Exception List và Business Summary · Chuyên viên muốn biết số đơn vị từng mã và vị trí để rà. DEC-010 → DEC-007 · BR-E-03 → KPI-05/07 · E05/06/16–18/39/40/49 | 01/03/04 · 05/07 | 05/06/20/25 | CHG-020/021 |
| REQ-E-03 | Source Traceability và Business Summary · Hai vai trò cần đối chiếu tiền, chứng từ tranh chấp và thời gian. DEC-003–005/010 → DEC-007 · BR-E-04/05/07 → KPI-08–13 · E19–32/38/40–43/45–48 | 03–06 · 08–13 | 02/03/15/18/21/22/25 | CHG-020/021 |
| REQ-E-04 | Bốn đầu ra · PO cần tái lập kỳ chốt, phần chưa đủ căn cứ và thay đổi phân hoạch. DEC-001/010 → DEC-007 · BR-E-01/06/07 → toàn bộ Dictionary · E11/33–36/38/40/43–49 | 01–06 · 01–13 | 07/17–19/23–25 | CHG-020/021 |

## 2. Hai chiều của 79 tuple CHG-022

T = BR dùng, yêu cầu hoặc tạo dữ kiện. G = phụ thuộc qua kết quả của BR khác. Hai bảng được lập từ hai chiều riêng biệt trong [Business-to-Data Handoff](phase_2_business_to_data_handoff.md), rồi so cả số lần xuất hiện. Định nghĩa và đầu ra R/E/T/B của từng BDR nằm ngay trong bảng ngược.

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

## 3. Nhóm logic, field và dependency

Grain áp dụng trong cùng scope/snapshot. Định nghĩa cardinality ở cột quan hệ đi kèm nhóm và nhóm trường ở 003B. [Source Specification, §5](phase_3_source_specification.md).

| Nhóm logic | Grain và nhận diện | Quan hệ có điều kiện | Field đại diện |
| --- | --- | --- | --- |
| Source Export | Một bản xuất của một phía, nhận diện theo phía, bản/version và khai báo. | 1 bản có 0..n occurrence. Bản không có dữ liệu cần chứng cứ để xác nhận kỳ trống. | FLD-SRC-001 |
| Raw Occurrence | Một lần thấy bản ghi tại vị trí logic của một bản xuất. | Thuộc đúng 1 export, liên hệ 0..1 gốc đã chứng minh. Nhiều giả thuyết vẫn mở. | FLD-SRC-003, FLD-SRC-002, FLD-A-008, FLD-A-012 |
| Source Original | Một ghi nhận gốc có căn cứ nhận diện của nguồn. | Một gốc quan sát được dẫn về 1..n occurrence. Cùng gốc có thể có bản thay đổi. | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 |
| Candidate | Một ứng viên của một phía trong lần rà, nhận diện từ các occurrence giữ lại theo DEC-006. | Có ít nhất 1 occurrence. Khi gốc chưa rõ vẫn giữ ứng viên. Chỉ nhiều lần xuất cùng gốc nguyên vẹn mới được tính chung. | FLD-A-007, FLD-A-008 |
| Reconciliation Unit | Một phần tử của phân hoạch tại scope/T, nhận diện theo các ứng viên hoặc đối tượng được đánh giá. | Mỗi ứng viên vào đúng 1 đơn vị. Cặp có 1 I và 1 P đủ căn cứ. Nhóm giữ mọi ứng viên cạnh tranh. Đơn lẻ giữ phía đã thấy. | FLD-A-009, FLD-A-011, FLD-A-010 |
| Supporting Evidence | Một bản phiếu với lời xác nhận và đối tượng xác định. | Một phiếu có thể phục vụ nhiều quan sát. Một kết luận có thể cần nhiều phiếu. Kiểm hiệu lực riêng cho từng mục đích. | FLD-EV-001, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-EV-012 |
| Fee / Adjustment Item | Một khoản phí hoặc điều chỉnh của một giao dịch, nhận diện theo khoản, chiều, mô hình và chứng từ. | Một khoản có thể có nhiều xác nhận. Khi thiếu chứng từ, số khoản thực còn thiếu có thể chưa biết. | FLD-B-003, FLD-B-004 |
| Assessment Snapshot | Một lần đánh giá có scope, T, bản nguồn, bản chứng cứ và tập thành viên xác định. | 0..n đơn vị. Bản sau liên kết bản trước, chứng cứ mới và thành viên thay đổi. | FLD-A-002, FLD-EV-014, FLD-EV-015 |
| Outcome và Basis | Một kết luận và một căn cứ quyết định của đơn vị trong snapshot, nhận diện theo đơn vị/lần rà. | Đúng 1 outcome và 1 basis cho mỗi đơn vị. Lần về các chiều, kể cả chiều còn mở. | FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005 |
| Reason | Một mã quan sát trên một đơn vị, grain **đơn vị × mã** trong snapshot. | 0..n mã/đơn vị, tối đa 1 primary. Có thể cần rà dù chưa có mã. | FLD-D-007, FLD-D-008, FLD-D-009 |
| Reason Occurrence | Một vị trí phát sinh phân biệt của một mã, grain **đơn vị × mã × vị trí** trong snapshot. | Một Reason có thể dẫn tới nhiều vị trí. Hai lần đọc cùng vị trí chỉ cho một vị trí phân biệt. | FLD-D-006 |
| Reporting Scope | Một phạm vi đối soát khai báo cùng kỳ C, nguồn phải nhận và căn cứ thành viên. | Một phạm vi có nhiều lần chốt. Chưa rõ tư cách vào Q. Chồng lấn chưa chứng minh thì trình riêng. | FLD-EV-013, FLD-A-001, FLD-E-005 |
| Business Summary | Một báo cáo theo kỳ × phạm vi × version tại T, nhận diện qua tập thành viên và căn cứ chốt. | Một bản có nhiều chỉ tiêu. Bản cập nhật dẫn về bản chốt. | FLD-E-001, FLD-E-004 |
| KPI Contribution | Một đóng góp, thiếu hoặc ngoài miền của một đại lượng trên một bản báo cáo. | Grain theo chỉ tiêu. P(c) đếm đơn vị có primary c, A(c) đếm đơn vị có c, V(c) đếm vị trí phân biệt của c trên từng đơn vị. | FLD-E-003, FLD-KPI-013 |

### BDR đến field và mapping

| BDR và khái niệm | Field | Mapping |
| --- | --- | --- |
| BDR-01 · Danh tính nguồn | FLD-I-001, FLD-P-001, FLD-SRC-001, FLD-SRC-002, FLD-A-003, FLD-A-004, FLD-A-007, FLD-A-008, FLD-A-012 | FM-A-01, FM-A-03, FM-A-05, FM-A-06, FM-A-22, FM-A-23, FM-A-26, FM-A-27, FM-A-31 |
| BDR-02 · Lần xuất hiện | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-EV-003, FLD-A-003, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012 | FM-A-05, FM-A-06, FM-A-07, FM-A-10, FM-A-22, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-A-31 |
| BDR-03 · Reference | FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-009, FLD-A-011 | FM-A-02, FM-A-04, FM-A-09, FM-A-28, FM-A-30 |
| BDR-04 · Sự kiện | FLD-EV-004, FLD-EV-005, FLD-B-002, FLD-B-005, FLD-C-001, FLD-C-003, FLD-D-001 | FM-A-11, FM-A-12, FM-B-06, FM-B-09, FM-C-03, FM-C-05, FM-D-03 |
| BDR-05 · Số tiền | FLD-I-003, FLD-I-004, FLD-P-003, FLD-P-004, FLD-EV-005, FLD-B-001, FLD-B-002, FLD-B-003, FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-E-003, FLD-KPI-008, FLD-KPI-009, FLD-KPI-011 | FM-B-01, FM-B-02, FM-B-03, FM-B-04, FM-A-12, FM-B-05, FM-B-06, FM-B-07, FM-B-09, FM-B-10, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-E-03, FM-E-12, FM-E-13, FM-E-15 |
| BDR-06 · Phí | FLD-EV-006, FLD-B-003, FLD-B-009, FLD-B-010, FLD-B-012, FLD-E-003, FLD-KPI-010, FLD-KPI-011 | FM-A-13, FM-B-07, FM-B-13, FM-B-14, FM-B-16, FM-E-03, FM-E-14, FM-E-15 |
| BDR-07 · Điều chỉnh | FLD-EV-007, FLD-B-004, FLD-B-009, FLD-B-010, FLD-B-012, FLD-E-003, FLD-KPI-010, FLD-KPI-011 | FM-A-14, FM-B-08, FM-B-13, FM-B-14, FM-B-16, FM-E-03, FM-E-14, FM-E-15 |
| BDR-08 · Thời gian | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-C-001, FLD-C-002, FLD-C-003, FLD-C-004, FLD-E-003, FLD-KPI-012 | FM-C-01, FM-C-02, FM-A-12, FM-C-03, FM-C-04, FM-C-05, FM-C-06, FM-E-03, FM-E-16 |
| BDR-09 · Trạng thái nguồn | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-D-001, FLD-D-002, FLD-D-003 | FM-D-01, FM-D-02, FM-A-15, FM-A-16, FM-A-17, FM-D-03, FM-D-04, FM-D-05 |
| BDR-10 · Phạm vi | FLD-EV-011, FLD-A-001, FLD-A-008, FLD-A-009, FLD-A-010, FLD-A-011, FLD-D-003, FLD-E-001, FLD-E-004, FLD-KPI-001, FLD-KPI-006, FLD-E-005 | FM-A-18, FM-A-20, FM-A-27, FM-A-28, FM-A-29, FM-A-30, FM-D-05, FM-E-01, FM-E-04, FM-E-05, FM-E-10, FM-E-21 |
| BDR-11 · Quan hệ ghép | FLD-A-008, FLD-A-009, FLD-A-011, FLD-B-005, FLD-C-003, FLD-KPI-001, FLD-A-012 | FM-A-27, FM-A-28, FM-A-30, FM-B-09, FM-C-05, FM-E-05, FM-A-31 |
| BDR-12 · Phân loại lặp | FLD-EV-003, FLD-EV-004, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007 | FM-A-10, FM-A-11, FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-A-26 |
| BDR-13 · Bằng chứng | FLD-SRC-003, FLD-EV-001, FLD-EV-003, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-012, FLD-A-003, FLD-A-005, FLD-B-003, FLD-B-004, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-012, FLD-C-001, FLD-D-001, FLD-D-002, FLD-D-006, FLD-D-010, FLD-E-003, FLD-KPI-008, FLD-KPI-010, FLD-KPI-011 | FM-A-07, FM-A-08, FM-A-10, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-19, FM-A-22, FM-A-24, FM-B-07, FM-B-08, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-B-16, FM-C-03, FM-D-03, FM-D-04, FM-D-08, FM-D-12, FM-E-03, FM-E-12, FM-E-14, FM-E-15 |
| BDR-14 · Lần đánh giá | FLD-A-002, FLD-B-005, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-002, FLD-D-003, FLD-D-005, FLD-D-007, FLD-E-001, FLD-E-003, FLD-E-004, FLD-KPI-012, FLD-EV-014, FLD-EV-015, FLD-A-012 | FM-A-21, FM-B-09, FM-B-16, FM-C-05, FM-C-06, FM-D-04, FM-D-05, FM-D-07, FM-D-09, FM-E-01, FM-E-03, FM-E-04, FM-E-16, FM-E-19, FM-E-20, FM-A-31 |
| BDR-15 · Đơn vị và kết quả | FLD-A-009, FLD-A-010, FLD-D-003, FLD-D-004, FLD-D-005, FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-E-001, FLD-E-002, FLD-E-003, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007 | FM-A-28, FM-A-29, FM-D-05, FM-D-06, FM-D-07, FM-D-08, FM-D-09, FM-D-10, FM-D-11, FM-D-12, FM-E-01, FM-E-02, FM-E-03, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11 |
| BDR-16 · Lý do ngoại lệ | FLD-EV-012, FLD-D-002, FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-E-002, FLD-E-003, FLD-KPI-005, FLD-KPI-007 | FM-A-19, FM-D-04, FM-D-08, FM-D-09, FM-D-10, FM-D-11, FM-D-12, FM-E-02, FM-E-03, FM-E-09, FM-E-11 |
| BDR-17 · Báo cáo | FLD-EV-011, FLD-A-001, FLD-A-002, FLD-C-002, FLD-E-001, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-013, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005, FLD-A-012 | FM-A-18, FM-A-20, FM-A-21, FM-C-04, FM-E-01, FM-E-03, FM-E-04, FM-E-05, FM-E-17, FM-E-18, FM-E-19, FM-E-20, FM-E-21, FM-A-31 |
| BDR-18 · Chỉ tiêu | FLD-B-011, FLD-D-007, FLD-D-008, FLD-E-001, FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 | FM-B-15, FM-D-09, FM-D-10, FM-E-01, FM-E-02, FM-E-03, FM-E-04, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 |

### Input → mapping → target field

Mỗi phần tử trong cột input là một cạnh riêng đến FM cùng dòng. Có thể tra ngược từ target, hoặc tìm mọi dòng có cùng input. Dấu chấm trong SRC/EV định danh thuộc tính bên ngoài. Cột cuối là ngữ cảnh nghiệp vụ và phạm vi đầu ra của mapping. Chi tiết loại dữ liệu, nhánh thiếu, owner, grain và phiên bản ở [Data Dictionary](phase_3_data_dictionary.md) và [Field Mapping](phase_3_field_mapping.md).

| Mapping | Target Field · tên | Tập input trực tiếp | Cặp chức năng BR→BDR đã viện dẫn (tiền tố rút gọn) | Case · đầu ra · owner/OQ |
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

## 4. DQ, trạng thái, Reason, DT và KPI

### 11 DQ và 16 phép kiểm con

Mỗi dòng dẫn tới trường, phép sinh, fixture đối chứng đạt/lỗi hoặc giới hạn tại 003C. Các lượt V thuộc hồ sơ lịch sử. [Data Quality & Lineage](phase_3_data_quality_and_lineage.md).

| Phép kiểm | Tên | Mapping ↔ Field | Ca tại 003C | Căn cứ BR/DEC/DT/BDR/KPI |
| --- | --- | --- | --- | --- |
| DQ-01.1 | Đủ nguồn và khai báo | FM-A-18 → FLD-EV-011 · FM-A-20 → FLD-A-001 · FM-A-30 → FLD-A-011 · FM-E-21 → FLD-E-005. | V01 · F23/E11, V02 · E43 | BR-D-05, BR-E-06, BR-E-07 · DEC-001, DEC-007 · DT-D-04 · BDR-01, BDR-10, BDR-17 · KPI-03, KPI-13 |
| DQ-01.2 | Đủ phiếu cho phép so | FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-B-14 → FLD-B-010. | V03 · F02, V04 · F15 bộ 2 | BR-B-04, BR-B-05, BR-E-07 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-05, BDR-06, BDR-07, BDR-13 · KPI-10, KPI-11, KPI-13 |
| DQ-02.1 | Hợp đồng cấu trúc bản xuất | FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-31 → FLD-A-012. | V05 · 003C · contract, V06 · 003C · lỗi header, V07 · 003C · lỗi cấu trúc | BR-D-05, BR-E-06 · DEC-001, DEC-010 · DT-D-01, DT-D-04 · BDR-01, BDR-02, BDR-13 · KPI-08, KPI-13 |
| DQ-02.2 | Hợp lệ của giá trị gốc và mã dùng ở đích | FM-A-01 → FLD-I-001 · FM-A-02 → FLD-I-002 · FM-A-03 → FLD-P-001 · FM-A-04 → FLD-P-002 · FM-B-05 → FLD-B-001 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001 · FM-D-08 → FLD-D-006. | V08 · B01, V09 · B12, V10 · C13, V43 · 003C · lỗi miền trên F20 | BR-B-01, BR-C-02, BR-D-01, BR-D-04 · DEC-002, DEC-003, DEC-005, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-01, BDR-03, BDR-05, BDR-08, BDR-09, BDR-16 · KPI-07, KPI-09, KPI-12, KPI-13 |
| DQ-03.1 | Nhất quán từng lời xác nhận | FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-13 → FLD-B-009 · FM-B-14 → FLD-B-010 · FM-D-04 → FLD-D-002 · FM-D-05 → FLD-D-003 · FM-D-07 → FLD-D-005. | V11 · F02, V12 · B26, V13 · F06/D28 | BR-B-04, BR-D-03 · DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04 · BDR-06, BDR-07, BDR-13, BDR-14, BDR-15 · KPI-10, KPI-11 |
| DQ-04.1 | Danh tính, nguyên vẹn và loại sự kiện | FM-A-10 → FLD-EV-003 · FM-A-11 → FLD-EV-004 · FM-A-22 → FLD-A-003 · FM-A-23 → FLD-A-004 · FM-A-24 → FLD-A-005 · FM-A-25 → FLD-A-006 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009. | V14 · F10/D19, V15 · F11, V16 · F12 và F13 (riêng) | BR-A-03, BR-A-04, BR-A-05 · DEC-002, DEC-006, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-12 · KPI-01, KPI-08 |
| DQ-04.2 | Một khoản đóng góp một lần | FM-A-13 → FLD-EV-006 · FM-A-14 → FLD-EV-007 · FM-B-07 → FLD-B-003 · FM-B-08 → FLD-B-004 · FM-E-03 → FLD-E-003 · FM-E-14 → FLD-KPI-010. | V17 · B21/W04, V18 · 003C · lỗi trên B21 | BR-B-04, BR-E-04 · DEC-004, DEC-007 · DT-D-04, DT-D-05 · BDR-06, BDR-07, BDR-13, BDR-18 · KPI-10, KPI-11 |
| DQ-05.1 | H và partition Candidate | FM-A-02 → FLD-I-002 · FM-A-04 → FLD-P-002 · FM-A-09 → FLD-EV-002 · FM-A-26 → FLD-A-007 · FM-A-28 → FLD-A-009 · FM-A-30 → FLD-A-011. | V19 · A13, V20 · A16, V21 · F09 | BR-A-01, BR-A-02 · DEC-002, DEC-006 · DT-D-04, DT-D-06 · BDR-03, BDR-10, BDR-11 · KPI-01, KPI-03 |
| DQ-06.1 | Miền số tiền, thời gian và status | FM-A-12 → FLD-EV-005 · FM-B-06 → FLD-B-002 · FM-B-09 → FLD-B-005 · FM-B-14 → FLD-B-010 · FM-C-03 → FLD-C-001 · FM-D-03 → FLD-D-001. | V22 · F01, V23 · F15/E50, V24 · C14, V46 · F03/W03 | BR-B-01, BR-B-04, BR-C-01, BR-D-01 · DEC-003, DEC-004, DEC-005, DEC-010 · DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-04, BDR-05, BDR-08, BDR-09 · KPI-09, KPI-11, KPI-12, KPI-13 |
| DQ-07.1 | Hiệu lực theo mục đích | FM-A-08 → FLD-EV-001 · FM-A-12 → FLD-EV-005 · FM-A-15 → FLD-EV-008 · FM-A-16 → FLD-EV-009 · FM-A-17 → FLD-EV-010 · FM-A-21 → FLD-A-002 · FM-D-03 → FLD-D-001. | V25 · D59.a/b, V26 · D41, V27 · 003C · lỗi trên D59 | BR-B-04, BR-D-02, BR-E-04 · DEC-004, DEC-010 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-09, BDR-13, BDR-14 · KPI-08, KPI-10, KPI-11 |
| DQ-08.1 | Zone, precision, ngày địa phương và cửa sổ | FM-C-01 → FLD-I-006 · FM-C-02 → FLD-P-006 · FM-C-03 → FLD-C-001 · FM-C-04 → FLD-C-002 · FM-C-05 → FLD-C-003 · FM-C-06 → FLD-C-004 · FM-E-16 → FLD-KPI-012. | V28 · C05/C06/C07/C25 (riêng), V29 · C09/C17 (riêng), V30 · F18 | BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 · DEC-005, DEC-007 · DT-D-03, DT-D-04, DT-D-06 · BDR-04, BDR-08, BDR-17 · KPI-12, KPI-13 |
| DQ-09.1 | Quần thể và công bố kỳ C | FM-A-18 → FLD-EV-011 · FM-A-29 → FLD-A-010 · FM-A-30 → FLD-A-011 · FM-E-01 → FLD-E-001 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-21 → FLD-E-005. | V31 · F17, V32 · F23/E43, V33 · E37 | BR-D-03, BR-E-01, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-02, DT-D-04 · BDR-10, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-06, KPI-13 |
| DQ-10.1 | Tái lập một bản đánh giá | FM-A-21 → FLD-A-002 · FM-A-26 → FLD-A-007 · FM-A-27 → FLD-A-008 · FM-A-28 → FLD-A-009 · FM-E-01 → FLD-E-001 · FM-E-07 → FLD-KPI-003 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015. | V34 · F19/D60, V35 · 003C · lỗi trên F19 | BR-D-05, BR-E-06 · DEC-006, DEC-007, DEC-010 · DT-D-04, DT-D-06 · BDR-11, BDR-13, BDR-14, BDR-15, BDR-17 · KPI-01, KPI-03, KPI-13 |
| DQ-10.2 | Hợp báo cáo có chồng phạm vi | FM-A-18 → FLD-EV-011 · FM-E-01 → FLD-E-001 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-18 → FLD-EV-013 · FM-E-19 → FLD-EV-014 · FM-E-20 → FLD-EV-015. | V36 · F24/E44, V37 · F24/E44 biến thể gốc | BR-E-01, BR-E-06 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-06 · BDR-10, BDR-14, BDR-15, BDR-17, BDR-18 · KPI-01, KPI-03, KPI-13 |
| DQ-11.1 | Đủ đường truy và bảo toàn vị trí | FM-A-05 → FLD-SRC-001 · FM-A-06 → FLD-SRC-002 · FM-A-07 → FLD-SRC-003 · FM-A-27 → FLD-A-008 · FM-A-30 → FLD-A-011 · FM-A-31 → FLD-A-012 · FM-D-06 → FLD-D-004 · FM-D-07 → FLD-D-005 · FM-E-03 → FLD-E-003 · FM-E-04 → FLD-E-004 · FM-E-14 → FLD-KPI-010 · FM-E-16 → FLD-KPI-012. | V38 · F08, V39 · 003C · lỗi trên F20, V44 · 003C · partition theo contract, V45 · 003C · lỗi partition, V47 · W/E40, F25 | BR-D-05, BR-E-03, BR-E-07 · DEC-001, DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04, DT-D-05, DT-D-06 · BDR-01, BDR-02, BDR-11, BDR-13, BDR-14, BDR-17, BDR-18 · KPI-07, KPI-10, KPI-12, KPI-13 |
| DQ-11.2 | Grain Reason và kiểm primary | FM-D-08 → FLD-D-006 · FM-D-09 → FLD-D-007 · FM-D-10 → FLD-D-008 · FM-D-11 → FLD-D-009 · FM-E-02 → FLD-E-002 · FM-E-11 → FLD-KPI-007. | V40 · F20/D57, V41 · E49, V42 · E51 | BR-D-02, BR-D-04, BR-D-05, BR-E-03 · DEC-007, DEC-010 · DT-D-01, DT-D-03, DT-D-04 · BDR-13, BDR-15, BDR-16, BDR-18 · KPI-07, KPI-13 |

### DQ đến fixture theo ca được viện dẫn

Lấy các UAT xuất hiện tường minh ở cột fixture của từng phép kiểm con 003C rồi tra ngược §6. Đây là liên hệ theo cùng ca; không suy rộng rằng mọi thuộc tính DQ đều được thử trong mỗi view. Các SC-18/19 dẫn trực tiếp tới lượt V ở §7.

| DQ con | UAT dẫn đích danh tại 003C | View dùng chung UAT |
| --- | --- | --- |
| DQ-01.1 | E11, E43, F23 | SC-15a, SC-15b |
| DQ-01.2 | F02, F15 | SC-07a, SC-07b |
| DQ-02.1 | — | — |
| DQ-02.2 | B01, B12, C13, F20 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e, SC-13 |
| DQ-03.1 | B26, D28, F02, F06 | SC-08b, SC-08c |
| DQ-04.1 | D19, F10, F11, F12, F13 | SC-03a, SC-03b, SC-04a, SC-04b |
| DQ-04.2 | B21 | SC-08a |
| DQ-05.1 | A13, A16, F09 | SC-01b, SC-02a, SC-02b, SC-02c, SC-02d |
| DQ-06.1 | C14, E50, F01, F03, F15 | SC-06, SC-07a, SC-07b, SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| DQ-07.1 | D41, D59 | SC-09, SC-12b |
| DQ-08.1 | C05, C06, C07, C09, C17, C25, F18 | SC-10a, SC-10b, SC-10c, SC-10d, SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| DQ-09.1 | E37, E43, F17, F23 | SC-15a, SC-15b, SC-17a, SC-17b |
| DQ-10.1 | D60, F19 | SC-05 |
| DQ-10.2 | E44, F24 | SC-16a, SC-16b, SC-16c |
| DQ-11.1 | E40, F08, F20, F25 | SC-00, SC-01a, SC-13 |
| DQ-11.2 | D57, E49, E51, F20 | SC-13, SC-14a, SC-14b |

### 16 MAP-D · trạng thái theo nguồn và thời điểm

MAP-D đi qua FM-D-03 / FLD-D-001. Kết quả theo từng chiều đi qua FM-D-04 / FLD-D-002. Cặp trạng thái chỉ được giải thích với phiếu đúng sự kiện và hiệu lực tại T. [Decision Table](phase_2_decision_table.md).

| ID | Phía | Literal | Sự kiện | Chuẩn | Hiệu lực | Phiếu | UAT-D |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MAP-D-01 | I | paid | Thanh toán | SUCCESS | V tại T | S-I | 01,09,54 |
| MAP-D-02 | I | completed | Thanh toán | SUCCESS | V tại T | S-I | 10 |
| MAP-D-03 | P | settled | Thanh toán | SUCCESS | V tại T | S-P | 01,10 |
| MAP-D-04 | P | success | Thanh toán | SUCCESS | V tại T | S-P | 55 |
| MAP-D-05 | I | failed | Thanh toán | FAILED | V tại T | S-I | 34,44 |
| MAP-D-06 | P | failed | Thanh toán | FAILED | V tại T | S-P | 09,34,44 |
| MAP-D-07 | I | pending | Thanh toán | PENDING | V tại T | S-I | 45 |
| MAP-D-08 | P | pending | Thanh toán | PENDING | V tại T | S-P | 36,45 |
| MAP-D-09 | I | done | Thanh toán | SUCCESS | V tại T | S-I | 11,51 |
| MAP-D-10 | P | done | Thanh toán, bước tiếp nhận | PENDING | V tại T | S-P | 11,51 |
| MAP-D-11 | I | cancelled | Thanh toán | CANCELLED | V tại T | S-I | 53 |
| MAP-D-12 | P | cancelled | Thanh toán | CANCELLED | V tại T | S-P | 53 |
| MAP-D-13 | I | refunded | Có thể là hoàn tiền | UNKNOWN | V tại T | S-I | 46 |
| MAP-D-14 | P | refunded | Có thể là hoàn tiền | UNKNOWN | V tại T | S-P | 43,46,54 |
| MAP-D-15 | I | ∅ / raw khác | Chưa xác định | UNKNOWN | V tại T | S-I | 33 |
| MAP-D-16 | P | ∅ / raw khác | Chưa xác định | UNKNOWN | V tại T | S-P | 12,33 |

### 21 Reason Code

Đường tới Exception List và KPI-07 đi qua FLD-D-006 (vị trí), FLD-D-007 (mã), FLD-D-008/009 (primary/additional). Mỗi vị trí giữ khóa unit × mã × vị trí trong cùng snapshot.

| Mã | Nghĩa | Chiều | Grain | Bậc | UAT-D |
| --- | --- | --- | --- | --- | --- |
| M_REF | Ghi nhận không có mã cần ghép | Matching | dòng | 1 | D15, D47, D48 |
| M_NO_P | Chỉ thấy nội bộ cho mã đủ tin cậy trong phạm vi đã rà | Matching | đơn lẻ | 1 | D13 |
| M_NO_I | Chỉ thấy đối tác trong phạm vi đã rà | Matching | đơn lẻ | 1 | D14 |
| M_KEY | Chưa có căn cứ chung dù mã giống | Matching | ứng viên/nhóm | 1 | D33 |
| M_MULTI | Nhiều ứng viên chưa giải quyết ở một/hai phía | Matching | nhóm | 1 | D16, D17, D18, D20, D21, D22, D23, D30, D32, D57, D60 |
| DUP_TRUE | Đủ chứng từ cùng sự kiện và ghi thừa | Duplicate | nhóm | 2 | D20 |
| DUP_SUSPECT | Có dấu hiệu nhưng thiếu chứng từ phân biệt | Duplicate | nhóm | 2 | D22 |
| DUP_CHANGED | Có căn cứ về lần gửi lại và nội dung đổi | Duplicate | lần nhận/nhóm | 2 | D23 |
| A_DIFF | Cặp hợp lệ, so được và d>0 | Amount | cặp | 5 | D07, D08, D31, D40, D50 |
| A_BASIS | Khác tiền tệ, chiều hoặc chưa xác nhận gross/net | Amount | cặp | 7 | D24 |
| A_VALUE | Một dòng đang rà có raw thiếu/sai | Amount | dòng | 7 | D25, D30, D32, D33, D37, D42, D57 |
| F_PART | B ghi PARTIALLY_EXPLAINED | Fees | cặp | 5 | D03 |
| F_UNEXP | B ghi UNEXPLAINED trên bộ hồ sơ đủ | Fees | cặp | 5 | D04 |
| F_MISSING | Thiếu chứng từ bắt buộc để giải thích | Fees | cặp | 7 | D05, D58 |
| E_CONFLICT | Hai bằng chứng về cùng sự kiện/khoản/mốc không thống nhất | Evidence | dòng/nhóm/cặp | 3 | D20, D27, D28, D41 |
| T_OUT | Cặp đủ điều kiện và d_t>172800 s | Timing | cặp | 6 | D06, D08, D28, D31, D50 |
| T_DATA | Mốc thiếu/sai, sai loại sự kiện, thiếu zone hoặc độ chính xác | Timing | dòng/cặp | 7 | D26, D30, D32, D33, D37, D39 |
| S_DIFF | Cặp hợp lệ có hai trạng thái đã ánh xạ khác nghĩa tại mốc rà | Status | cặp | 4 | D09, D11, D31, D50, D56, D59 |
| S_NONFINAL | Cặp trong phạm vi, cùng nghĩa FAILED, PENDING hoặc CANCELLED tại T | Status | cặp | 4 | D34, D44, D45, D53 |
| S_UNKNOWN | Thiếu raw, căn cứ ánh xạ hoặc mốc hiệu lực | Status | dòng/cặp | 7 | D12, D33, D36, D46, D51, D54, D56 |
| MODEL_GAP | Đầu vào tự phủ định hoặc tổ hợp chưa mô hình hóa | Mô hình | đơn vị | 8 | D35, D40, D61 |

### Sáu DT, bảy bước theo thứ tự

FM-D-05 → FLD-D-003 chọn nhánh. FM-D-06/07 giữ outcome và basis. DT-D-01 xuất hiện hai lần với điều kiện khác nhau.

| Bước và DT | Điều kiện | Outcome/basis | Căn cứ BR/DEC/UAT |
| --- | --- | --- | --- |
| 1 · DT-D-02 | Ngoài đã xác nhận; chưa rõ phạm vi không vào đây | OUT_OF_SCOPE (O) · chứng từ xác nhận đối tượng ngoài DEC-001 | BR-D-01–05 · DEC-001–006, DEC-010 · D38, D43 |
| 2 · DT-D-01 (phạm vi) | Phạm vi UNKNOWN, kể cả có dấu hiệu quan sát độc lập | INCONCLUSIVE (U) · chưa xác minh phạm vi | BR-D-01–05 · DEC-001–006, DEC-010 · D42, D46 |
| 3 · DT-D-03 | Trong phạm vi, ≥1 ngoại lệ độc lập còn hiệu lực, kể cả khi chiều khác tự mâu thuẫn | EXCEPTION (X) · nêu từng căn cứ còn hiệu lực | BR-D-01–05 · DEC-001–006, DEC-010 · D03, D04, D06, D07, D08, D09, D11, D20, D28, D31, D34, D40, D44, D50, D56, D59 |
| 4 · DT-D-01 (fallback) | Trong phạm vi, không còn ngoại lệ xác nhận và đầu vào logic bất nhất/chưa mô hình hóa hoặc không có nhánh đủ điều kiện | U · khoảng trống mô hình, loại trừ thiếu căn cứ đã có nhánh 04 | BR-D-01–05 · DEC-001–006, DEC-010 · D35, D61 |
| 5 · DT-D-04 | Trong phạm vi, có tình huống thiếu/nghi vấn đã được mô hình hóa; không có X còn hiệu lực | U · chỉ ra phần không đủ/đang chờ | BR-D-01–05 · DEC-001–006, DEC-010 · D05, D12, D13, D14, D15, D16, D17, D18, D21, D22, D23, D24, D25, D26, D27, D30, D32, D33, D36, D37, D39, D41, D45, D47, D48, D51, D53, D54, D56–58, D60 |
| 6 · DT-D-05 | Trong phạm vi, sạch và cầu nối bắt buộc | EXPLAINED (F) · phiếu phí/điều chỉnh đủ, kể cả G=N nếu F và J bù nhau | BR-D-01–05 · DEC-001–006, DEC-010 · D02, D52 |
| 7 · DT-D-06 | Trong phạm vi, sạch và so trực tiếp, không cần cầu nối | RECONCILED (S) · tiền cùng cơ sở, hai trạng thái và giờ đủ căn cứ | BR-D-01–05 · DEC-001–006, DEC-010 · D01, D10, D19, D29, D48, D49, D52, D55, D59, D60 |

### Bốn đầu ra và 13 KPI

R = Reconciliation Results, E = Exception List, T = Source Traceability, B = Business Summary. Bốn bảng W ở SC-00/v1 là expected. Business actual đầy đủ của từng đầu ra và từng KPI đều NOT_RUN. [KPI Dictionary](phase_2_kpi_dictionary.md).

| Đầu ra | Mapping dùng trực tiếp |
| --- | --- |
| Reconciliation Results | FM-A-28, FM-A-29, FM-A-30, FM-A-21, FM-D-04, FM-B-09, FM-B-10, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-B-16, FM-C-05, FM-C-06, FM-D-03, FM-D-05, FM-D-06, FM-D-07 |
| Exception List | FM-E-02, FM-A-28, FM-A-21, FM-D-10, FM-D-11, FM-D-08, FM-D-09, FM-D-07, FM-A-08, FM-A-30, FM-D-12, FM-A-31 |
| Source Traceability | FM-A-05, FM-A-06, FM-A-07, FM-A-09, FM-A-10, FM-A-11, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-18, FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-A-31, FM-A-28, FM-A-21, FM-D-04, FM-D-05, FM-D-07, FM-A-08 |
| Business Summary | FM-E-18, FM-A-20, FM-E-19, FM-E-20, FM-E-21, FM-E-01, FM-E-03, FM-E-04, FM-E-02, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 |

| KPI và vai trò | Mapping ← Field |
| --- | --- |
| KPI-01 Phân bố | FM-E-05 ← FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 |
| KPI-02 Direct Rate A — bổ sung | FM-E-06 ← FLD-KPI-001, FLD-E-003, FLD-E-004 |
| KPI-03 Successful Rate B — chính | FM-E-07 ← FLD-KPI-001, FLD-E-003, FLD-E-004 |
| KPI-04 Resolved Rate C — chỉ dùng để so sánh | FM-E-08 ← FLD-KPI-001, FLD-E-003, FLD-E-004 |
| KPI-05 Exception Rate — chính | FM-E-09 ← FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 |
| KPI-06 Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | FM-E-10 ← FLD-KPI-001, FLD-E-003, FLD-E-004 |
| KPI-07 Phân bố mã | FM-E-11 ← FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 |
| KPI-08 Tổng tiền quan sát và nghiệp vụ | FM-E-12 ← FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 |
| KPI-09 Chênh trực tiếp | FM-E-13 ← FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 |
| KPI-10 Phí và điều chỉnh | FM-E-14 ← FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 |
| KPI-11 Residual và mức giải thích | FM-E-15 ← FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 |
| KPI-12 Timing | FM-E-16 ← FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 |
| KPI-13 Coverage từng đại lượng | FM-E-17 ← FLD-E-003, FLD-E-004, FLD-E-001 |

### Chỉ mục từ KPI về quy tắc và ca UAT

Điều kiện áp dụng và miền thành viên đọc ở KPI Dictionary §2; dùng FM tại bảng liền trước để lần tới từng field. SC-00 có đủ 13 nhóm expected.

| KPI | BR theo Dictionary | Ca Phase 2 | Fixture/đầu ra |
| --- | --- | --- | --- |
| KPI-01 | BR-E 01/06 | UAT-E 01–03,07–08,11–15,34–36,40, 44,49 | SC-00/v1 · Business Summary |
| KPI-02 | BR-E 01/02 | UAT-E 02–04,09–10,37, 40 | SC-00/v1 · Business Summary |
| KPI-03 | BR-E 01/02 | UAT-E 01–04,07–11,37,40, 40,43–44 | SC-00/v1 · Business Summary |
| KPI-04 | BR-E 01/02 | UAT-E 03–04,09–10, 40 | SC-00/v1 · Business Summary |
| KPI-05 | BR-E 02/03 | UAT-E 04–08,17–18,39–40, 49 | SC-00/v1 · Business Summary |
| KPI-06 | BR-E 01/02 | UAT-E 01,06,08–11,40, 49 | SC-00/v1 · Business Summary |
| KPI-07 | BR-E 03 | UAT-E 05–06,16–18,39–40, 49 | SC-00/v1 · Business Summary |
| KPI-08 | BR-E 04 | UAT-E 12–14,21,26–28,38, 45–46,48 | SC-00/v1 · Business Summary |
| KPI-09 | BR-E 04 | UAT-E 19–21,26–28,38,40, 46–48 | SC-00/v1 · Business Summary |
| KPI-10 | BR-E 04 | UAT-E 21–25,40, 40–41,48 | SC-00/v1 · Business Summary |
| KPI-11 | BR-E 04 | UAT-E 21–25,27–28,38,40, 40–41,46 | SC-00/v1 · Business Summary |
| KPI-12 | BR-E 05 | UAT-E 29–32,38,40, 42,47 | SC-00/v1 · Business Summary |
| KPI-13 | BR-E 01/07 | UAT-E 07–11,24–28,33,37–40, 41–49 | SC-00/v1 · Business Summary |

## 5. Bốn đường truy đại diện của PLAN

Mỗi dòng cho phép tra xuôi và quay ngược trong hồ sơ. Các đường này có fixture và expected, kết quả so nghiệp vụ độc lập đều NOT_PERFORMED.

| Điểm đầu và cạnh nghiệp vụ | Field, mapping và evidence | DQ/DT/KPI & case → fixture → đầu ra |
| --- | --- | --- |
| REQ-A-03 → BR-A-03 → BDR-01/02/12 | FM-A-10 → FLD-EV-003 (L/G), FM-A-22–28 → tình trạng lần xuất, Source Original, Candidate và Unit. Lần ngược theo bản xuất và vị trí để kiểm cả danh tính và nguyên vẹn. | DQ-04 · F10/F11 → SC-03a/03b. Results và Source Traceability giữ mọi occurrence, cả bản đổi. |
| REQ-B-03 → BR-B-04 → BDR-06/13 | Từ M và từng F/J có hiệu lực đến FLD-B-003/004, residual FLD-B-010 và contribution FLD-E-003. FM-E-14/15 dựng KPI-10/11. | DQ-03/07 · F06/F07 → SC-08c/SC-09 v1,v2. Truy Business Summary về khoản, Results về basis. DT-D-03 của F06 dựa trên Timing độc lập. |
| REQ-D-02 → BR-D-04 → BDR-15/16 | FM-D-08/09/10/11 → FLD-D-006/007/008/009 → FM-E-11. Gỡ ngược mã A_VALUE về hai vị trí nguồn, phân biệt đếm unit và vị trí. | DQ-11 · F20 → SC-13 · DT-D-04/KPI-07 → Exception List, Business Summary và Source Traceability. |
| REQ-E-04 → BR-E-06/07 → BDR-17/18 theo từng tuple §2 | FM-A-21 → snapshot, FM-E-18–21 → scope/version/coverage, FM-E-03/04 → contribution và công bố. Kiểm cùng C, T, member, khoản và bản kế tiếp. | DQ-09/10/11 · F23–25 → SC-15a/b, SC-16a/b/c, W SC-00. Từ Summary lần lại Results, Exception List và Source Traceability. OQ-F-07/08 chặn tổng khi chưa hòa giải. |

## 6. Chỉ mục 206 UAT lịch sử

Mỗi ID có một dòng. Locator là số dòng trong [Business UAT Phase 2](phase_2_business_uat.md) tại baseline. Dùng ID để tìm thêm bản hiệu chỉnh và hồ sơ nghiệm thu, đặc biệt D60/D62, E28/E50, E49/E51. Cột fixture ghi những liên hệ nêu ở catalog oracle hoặc W/E40/F25; các nhóm ca trong §1 và các ca DQ ở §4 là đường truy bổ sung. 206/206 UAT ID có truy vết tài liệu. Trong cùng tập này, 52/206 có dẫn chiếu fixture trực tiếp và 154/206 không có dẫn chiếu fixture trực tiếp. Dùng cột REQ để rà đường gián tiếp của các ca còn lại. 206 lượt AI paper verification giữ nguyên lịch sử.

| UAT ID | Nội dung ca / tên tại nguồn | Dòng nguồn | REQ theo RTM chính thức | Fixture tham chiếu trực tiếp |
| --- | --- | --- | --- | --- |
| UAT-A01 | Một ứng viên hợp lệ mỗi phía | 11 | REQ-A-01, REQ-A-03 | — |
| UAT-A02 | Chỉ có phía nội bộ | 12 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A03 | Chỉ có phía đối tác | 13 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A04 | Thiếu mã nhận diện | 14 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A05 | Một nội bộ, nhiều đối tác | 15 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A06 | Nhiều nội bộ, một đối tác | 16 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A07 | Nhiều ứng viên hai phía | 17 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A08 | Một ghi nhận xuất hiện lại | 18 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-A09 | Transaction ID lặp trong một nguồn | 19 | REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-A10 | Trùng thực sự có chứng từ | 20 | REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-A11 | Nhiều giao dịch hợp lệ dùng chung mã | 21 | REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-A12 | Không phân biệt được ba loại lặp | 22 | REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-A13 | Bảo toàn mã dạng chuỗi | 23 | REQ-A-01, REQ-A-03 | SC-01b |
| UAT-A14 | Cùng tiền không đủ ghép | 24 | REQ-A-01, REQ-A-02, REQ-A-03 | — |
| UAT-A15 | Ranh giới liên kết và kết quả cuối | 25 | REQ-A-01, REQ-A-03 | — |
| UAT-A16 | Mã trùng văn bản nhưng hệ mã chưa xác minh | 26 | REQ-A-01, REQ-A-02, REQ-A-03 | SC-02a |
| UAT-A17 | Lần nhận sau có thay đổi | 27 | REQ-A-02, REQ-A-03, REQ-A-04 | — |
| UAT-B01 | Bằng nhau trên cùng cơ sở | 294 | REQ-B-01, REQ-B-02, REQ-B-04 | — |
| UAT-B02 | Nội bộ lớn hơn | 295 | REQ-B-01, REQ-B-02, REQ-B-04 | — |
| UAT-B03 | Nội bộ nhỏ hơn | 296 | REQ-B-01, REQ-B-02, REQ-B-04 | — |
| UAT-B04 | Phí giải thích đủ | 297 | REQ-B-03, REQ-B-04 | — |
| UAT-B05 | Thiếu chứng từ phí | 298 | REQ-B-03, REQ-B-04 | — |
| UAT-B06 | Phí giải thích một phần | 299 | REQ-B-03, REQ-B-04 | — |
| UAT-B07 | Chứng từ mâu thuẫn | 300 | REQ-B-03, REQ-B-04 | — |
| UAT-B08 | Chưa rõ gross/net | 301 | REQ-B-01, REQ-B-04 | — |
| UAT-B09 | Bằng số, chưa rõ cơ sở | 302 | REQ-B-01, REQ-B-04 | — |
| UAT-B10 | Khác tiền tệ | 303 | REQ-B-01, REQ-B-04 | — |
| UAT-B11 | Thiếu tiền | 304 | REQ-B-01, REQ-B-04 | — |
| UAT-B12 | Giá trị không hợp lệ | 305 | REQ-B-01, REQ-B-04 | — |
| UAT-B13 | Giá trị 0 có căn cứ | 306 | REQ-B-01, REQ-B-02, REQ-B-04 | — |
| UAT-B14 | Trái chiều | 307 | REQ-B-01, REQ-B-04 | — |
| UAT-B15 | Lệch 99 VND | 308 | REQ-B-02, REQ-B-04 | — |
| UAT-B16 | Lệch 100 VND | 309 | REQ-B-02, REQ-B-04 | — |
| UAT-B17 | Lệch 101 VND | 310 | REQ-B-02, REQ-B-04 | — |
| UAT-B18 | Cặp còn cạnh tranh | 311 | REQ-B-01, REQ-B-04 | — |
| UAT-B19 | Điều chỉnh tăng có chứng từ | 312 | REQ-B-03, REQ-B-04 | — |
| UAT-B20 | Điều chỉnh thiếu chứng từ | 313 | REQ-B-03, REQ-B-04 | — |
| UAT-B21 | Hai chứng từ dẫn cùng phí | 314 | REQ-B-03, REQ-B-04 | SC-08a |
| UAT-B22 | Không có khoản giải thích | 315 | REQ-B-03, REQ-B-04 | — |
| UAT-B23 | Hai số âm cùng chiều có căn cứ | 316 | REQ-B-01, REQ-B-04 | — |
| UAT-B24 | Biên +1 VND | 317 | REQ-B-02, REQ-B-04 | — |
| UAT-B25 | Biên −1 VND | 318 | REQ-B-02, REQ-B-04 | — |
| UAT-B26 | Xem lại phí đã xác nhận | 320 | REQ-B-03, REQ-B-04 | SC-08b |
| UAT-C01 | Cùng mốc | 355 | REQ-C-01, REQ-C-03 | — |
| UAT-C02 | Đối tác muộn | 356 | REQ-C-02, REQ-C-03 | — |
| UAT-C03 | Đối tác sớm | 357 | REQ-C-02, REQ-C-03 | — |
| UAT-C04 | Dưới biên | 358 | REQ-C-02, REQ-C-03 | — |
| UAT-C05 | Đúng biên dương | 359 | REQ-C-02, REQ-C-03 | SC-10a, SC-10b, SC-10c, SC-10d |
| UAT-C06 | Trên biên | 360 | REQ-C-02, REQ-C-03 | SC-10a, SC-10b, SC-10c, SC-10d |
| UAT-C07 | Đúng biên âm | 361 | REQ-C-02, REQ-C-03 | SC-10a, SC-10b, SC-10c, SC-10d |
| UAT-C08 | Khác múi giờ | 362 | REQ-C-01, REQ-C-03 | — |
| UAT-C09 | Thiếu múi giờ | 363 | REQ-C-01, REQ-C-03 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| UAT-C10 | Thiếu giờ nội bộ | 364 | REQ-C-01, REQ-C-03 | — |
| UAT-C11 | Thiếu giờ đối tác | 365 | REQ-C-01, REQ-C-03 | — |
| UAT-C12 | Thiếu cả hai | 366 | REQ-C-01, REQ-C-03 | — |
| UAT-C13 | Giá trị sai | 367 | REQ-C-01, REQ-C-03 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| UAT-C14 | Khác sự kiện | 368 | REQ-C-01, REQ-C-03 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| UAT-C15 | Qua nửa đêm | 369 | REQ-C-03, REQ-C-04 | — |
| UAT-C16 | Qua tháng | 370 | REQ-C-03, REQ-C-04 | — |
| UAT-C17 | Chỉ có ngày | 371 | REQ-C-01, REQ-C-03, REQ-C-04 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| UAT-C18 | Cặp chưa ghép | 372 | REQ-C-01, REQ-C-03 | — |
| UAT-C19 | Chứng từ mâu thuẫn | 373 | REQ-C-01, REQ-C-03 | — |
| UAT-C20 | Khớp tiền, lệch giờ | 374 | REQ-C-02, REQ-C-03 | — |
| UAT-C21 | Khớp giờ, lệch tiền | 375 | REQ-C-02, REQ-C-03 | — |
| UAT-C22 | Chưa thấy phía đối tác trong kỳ | 376 | REQ-C-03, REQ-C-04 | — |
| UAT-C23 | Chưa rõ sự kiện | 377 | REQ-C-01, REQ-C-03 | — |
| UAT-C24 | -172799 giây | 378 | REQ-C-02, REQ-C-03 | — |
| UAT-C25 | -172801 giây | 379 | REQ-C-02, REQ-C-03 | SC-10a, SC-10b, SC-10c, SC-10d |
| UAT-D01 | Cặp sạch | 447 | REQ-D-01, REQ-D-03 | — |
| UAT-D02 | Phí giải thích đủ | 448 | REQ-D-01, REQ-D-03, REQ-D-04 | — |
| UAT-D03 | Phí một phần | 449 | REQ-D-03 | — |
| UAT-D04 | Chưa giải thích | 450 | REQ-D-03 | — |
| UAT-D05 | Thiếu chứng từ phí | 451 | REQ-D-03 | — |
| UAT-D06 | Tiền đạt, giờ ngoài | 452 | REQ-D-03 | — |
| UAT-D07 | Giờ đạt, tiền lệch | 453 | REQ-D-03 | — |
| UAT-D08 | Tiền và giờ lệch | 454 | REQ-D-02, REQ-D-03 | — |
| UAT-D09 | Thành công/thất bại | 455 | REQ-D-03 | — |
| UAT-D10 | Khác tên cùng nghĩa | 456 | REQ-D-03 | — |
| UAT-D11 | Cùng tên khác nghĩa | 457 | REQ-D-03 | — |
| UAT-D12 | Thiếu trạng thái | 458 | REQ-D-03 | — |
| UAT-D13 | Thiếu đối tác | 459 | REQ-D-03 | — |
| UAT-D14 | Thiếu nội bộ | 460 | REQ-D-03 | — |
| UAT-D15 | Thiếu tham chiếu | 461 | REQ-D-03 | — |
| UAT-D16 | Một–nhiều | 462 | REQ-D-03 | — |
| UAT-D17 | Nhiều–một | 463 | REQ-D-03 | — |
| UAT-D18 | Nhiều–nhiều | 464 | REQ-D-03 | — |
| UAT-D19 | Nhập lại nguyên vẹn | 465 | REQ-D-03, REQ-D-04 | — |
| UAT-D20 | Trùng thực sự | 466 | REQ-D-02, REQ-D-03, REQ-D-04 | SC-04a |
| UAT-D21 | Giao dịch riêng cùng mã | 467 | REQ-D-03, REQ-D-04 | — |
| UAT-D22 | Nghi vấn trùng | 468 | REQ-D-03 | — |
| UAT-D23 | Nhập lại thay đổi | 469 | REQ-D-03 | — |
| UAT-D24 | Khác cơ sở tiền | 470 | REQ-D-03 | — |
| UAT-D25 | Tiền lỗi | 471 | REQ-D-03 | — |
| UAT-D26 | Mốc thời gian thiếu | 472 | REQ-D-03 | — |
| UAT-D27 | Hai phiếu phí xung đột | 473 | REQ-D-03 | — |
| UAT-D28 | Phí xung đột và giờ ngoài | 474 | REQ-D-01, REQ-D-02, REQ-D-03 | SC-08c |
| UAT-D29 | Qua tháng | 475 | REQ-D-03, REQ-D-04 | — |
| UAT-D30 | Thiếu dữ kiện cấp dòng | 476 | REQ-D-02, REQ-D-03, REQ-D-04 | — |
| UAT-D31 | Ba ngoại lệ | 477 | REQ-D-02, REQ-D-03, REQ-D-04 | — |
| UAT-D32 | Đảo thứ tự | 478 | REQ-D-02, REQ-D-03, REQ-D-04 | — |
| UAT-D33 | Mọi chiều thiếu căn cứ · I1 | 479 | REQ-D-03 | — |
| UAT-D34 | Cả hai thất bại | 481 | REQ-D-01, REQ-D-03 | — |
| UAT-D35 | Tổ hợp chưa mô hình hóa | 482 | REQ-D-03 | — |
| UAT-D36 | Trạng thái đổi theo thời gian | 483 | REQ-D-03 | — |
| UAT-D37 | Cùng bậc ưu tiên | 484 | REQ-D-02, REQ-D-03 | — |
| UAT-D38 | Ngoài phạm vi có chứng cứ | 485 | REQ-D-03, REQ-D-04 | — |
| UAT-D39 | Chưa thể so Timing do sự kiện | 486 | REQ-D-03 | — |
| UAT-D40 | Ngoại lệ độc lập + logic lỗi | 487 | REQ-D-01, REQ-D-02, REQ-D-03 | — |
| UAT-D41 | Mất căn cứ của ngoại lệ | 488 | REQ-D-01, REQ-D-02, REQ-D-03 | SC-09 |
| UAT-D42 | Phạm vi chưa rõ | 489 | REQ-D-01, REQ-D-03 | — |
| UAT-D43 | Ngoài phạm vi có xác nhận | 490 | REQ-D-01, REQ-D-03 | — |
| UAT-D44 | Hai thất bại đã đối chiếu | 491 | REQ-D-01, REQ-D-03 | SC-12c, SC-12d, SC-12e, SC-12f |
| UAT-D45 | Hai đang xử lý | 492 | REQ-D-01, REQ-D-03 | SC-12c, SC-12d, SC-12e, SC-12f |
| UAT-D46 | Hai raw refunded | 493 | REQ-D-01, REQ-D-03 | — |
| UAT-D47 | Hai mã rỗng · I1 | 494 | REQ-D-03, REQ-D-04 | — |
| UAT-D48 | Tranh chấp tư cách thành viên · I1/P1 | 496 | REQ-D-03, REQ-D-04 | — |
| UAT-D49 | Ba lần nhận nguyên vẹn | 498 | REQ-D-03, REQ-D-04 | — |
| UAT-D50 | Một đơn vị ba dấu hiệu | 499 | REQ-D-02, REQ-D-03, REQ-D-04 | — |
| UAT-D51 | Cùng raw khác thời hiệu | 500 | REQ-D-03 | SC-12a |
| UAT-D52 | Hai trị số bằng nhau có phiếu phí · cầu nối | 501 | REQ-D-01, REQ-D-03, REQ-D-04 | — |
| UAT-D53 | Cùng hủy có phạm vi | 503 | REQ-D-01, REQ-D-03 | — |
| UAT-D54 | Thành công và raw hoàn tiền | 504 | REQ-D-01, REQ-D-03 | — |
| UAT-D55 | Raw success có căn cứ | 505 | REQ-D-01, REQ-D-03 | — |
| UAT-D56 | SUCCESS / CANCELLED | 506 | REQ-D-01, REQ-D-03 | SC-12c, SC-12d, SC-12e, SC-12f |
| UAT-D57 | Cùng mã ở hai dòng trong một nhóm | 524 | REQ-D-02, REQ-D-03, REQ-D-04 | SC-13 |
| UAT-D58 | Dư giả định bằng 0 nhưng thiếu phiếu | 525 | REQ-D-01, REQ-D-03 | — |
| UAT-D59 | Hai phiên bản · t0 | 526 | REQ-D-01, REQ-D-03 | SC-12b |
| UAT-D60 | Phân hoạch trước khi có chứng từ | 528 | REQ-D-03, REQ-D-04 | SC-05 |
| UAT-D61 | Thiếu chính sách so sự kiện hủy | 530 | REQ-D-01, REQ-D-02, REQ-D-03 | SC-12c, SC-12d, SC-12e, SC-12f |
| UAT-D62 | Cùng gốc, literal tiền thay đổi | 429 | REQ-D-03 | SC-03b |
| UAT-E01 | Phân bố năm outcome | 884 | REQ-E-01 | — |
| UAT-E02 | Chỉ khớp trực tiếp | 885 | REQ-E-01 | — |
| UAT-E03 | Giữ S/F riêng | 886 | REQ-E-01 | — |
| UAT-E04 | So A/B/C | 887 | REQ-E-01 | — |
| UAT-E05 | KPI 05/07 | 861 | REQ-E-01, REQ-E-02 | — |
| UAT-E06 | KPI 05/06/07 | 862 | REQ-E-01, REQ-E-02 | — |
| UAT-E07 | Ngoài phạm vi có phiếu | 890 | REQ-E-01 | — |
| UAT-E08 | Chưa rõ phạm vi | 891 | REQ-E-01 | — |
| UAT-E09 | Mẫu số rỗng | 892 | REQ-E-01 | — |
| UAT-E10 | Tử số không | 893 | REQ-E-01 | — |
| UAT-E11 | Kỳ đã xác minh không có dữ liệu | 894 | REQ-E-01, REQ-E-04 | SC-15a |
| UAT-E12 | Nhập lại nguyên vẹn | 895 | REQ-E-01 | — |
| UAT-E13 | Trùng thực sự còn cạnh tranh | 896 | REQ-E-01 | — |
| UAT-E14 | Nhóm cạnh tranh | 897 | REQ-E-01 | — |
| UAT-E15 | Thành viên duy nhất | 898 | REQ-E-01 | — |
| UAT-E16 | KPI 07 | 863 | REQ-E-02 | — |
| UAT-E17 | KPI 07 | 864 | REQ-E-02 | — |
| UAT-E18 | KPI 05/07 | 865 | REQ-E-02 | — |
| UAT-E19 | cặp hợp lệ, cùng cơ sở | 841 | REQ-E-03 | — |
| UAT-E20 | Tổng độ lớn | 903 | REQ-E-03 | — |
| UAT-E21 | Gross và Net khác cơ sở | 904 | REQ-E-03 | — |
| UAT-E22 | Phí và điều chỉnh xác nhận | 905 | REQ-E-03 | — |
| UAT-E23 | Hai phiếu cho cùng khoản | 906 | REQ-E-03 | — |
| UAT-E24 | Hai chứng từ phí mâu thuẫn | 907 | REQ-E-03 | — |
| UAT-E25 | KPI 11/13 | 866 | REQ-E-03 | — |
| UAT-E26 | cùng cơ sở, raw sai/thiếu | 840 | REQ-E-03 | — |
| UAT-E27 | KPI 08/09 | 868 | REQ-E-03 | — |
| UAT-E28 | USD/VND | 837 | REQ-E-03 | SC-07c |
| UAT-E29 | Qua nửa đêm | 912 | REQ-E-01, REQ-E-03 | — |
| UAT-E30 | Qua cuối tháng | 913 | REQ-E-01, REQ-E-03 | — |
| UAT-E31 | Chỉ nội bộ | 914 | REQ-E-01, REQ-E-03 | — |
| UAT-E32 | Chỉ đối tác | 915 | REQ-E-01, REQ-E-03 | — |
| UAT-E33 | Kỳ chưa xác định | 916 | REQ-E-01, REQ-E-04 | — |
| UAT-E34 | Outcome thay đổi theo T | 917 | REQ-E-01, REQ-E-04 | — |
| UAT-E35 | Thay phân hoạch | 918 | REQ-E-01, REQ-E-04 | — |
| UAT-E36 | Không cộng hai phiên bản | 919 | REQ-E-01, REQ-E-04 | — |
| UAT-E37 | Làm tròn khi công bố | 920 | REQ-E-01 | SC-17a, SC-17b |
| UAT-E38 | KPI 09/12/13 | 870 | REQ-E-03, REQ-E-04 | — |
| UAT-E39 | KPI 05/07 | 871 | REQ-E-02 | — |
| UAT-E40 | KPI 01–07/09–13 | 872 | REQ-E-01, REQ-E-02, REQ-E-03, REQ-E-04 | SC-00 |
| UAT-E41 | Phần dư trái dấu và phần đã giải thích | 924 | REQ-E-03 | — |
| UAT-E42 | Biên và tập hợp Timing | 925 | REQ-E-03 | — |
| UAT-E43 | Chưa đủ nguồn ở mốc chốt | 926 | REQ-E-01, REQ-E-03, REQ-E-04 | SC-15b |
| UAT-E44 | Báo cáo chồng phạm vi | 927 | REQ-E-01, REQ-E-04 | SC-16a, SC-16b, SC-16c |
| UAT-E45 | Cùng gốc, hai raw tiền khác | 928 | REQ-E-03, REQ-E-04 | — |
| UAT-E46 | KPI 09/11/13 | 873 | REQ-E-03, REQ-E-04 | — |
| UAT-E47 | Timing khi hết mẫu đủ | 930 | REQ-E-03, REQ-E-04 | — |
| UAT-E48 | Hai khoản bằng 0 có bằng chứng | 931 | REQ-E-03, REQ-E-04 | — |
| UAT-E49 | Confirmed / Review | 851 | REQ-E-02, REQ-E-04 | SC-14a |
| UAT-E50 | B09 · I1/P1 liên kết, 100000/100000 VND, M chưa xác định gross/net | 839 | REQ-E-03 | SC-07a |
| UAT-E51 | bản nhận thiếu primary x và u | 852 | REQ-E-02 | SC-14b |
| UAT-F01 | Cặp trực tiếp | 757 | REQ-A-01, REQ-A-03, REQ-D-01, REQ-E-01 | — |
| UAT-F02 | Cầu nối có điều chỉnh | 758 | REQ-B-01, REQ-B-03, REQ-B-04, REQ-D-01, REQ-E-01, REQ-E-03 | — |
| UAT-F03 | Biên tiền hai dấu | 759 | REQ-B-01, REQ-B-02, REQ-D-01, REQ-E-01, REQ-E-03 | SC-06 |
| UAT-F04 | Ngoài biên giờ | 760 | REQ-C-01, REQ-C-02, REQ-C-03, REQ-D-01, REQ-E-01 | SC-10a, SC-10b, SC-10c, SC-10d |
| UAT-F05 | Ba chiều sai | 761 | REQ-B-02, REQ-C-02, REQ-D-01, REQ-D-02, REQ-E-02 | — |
| UAT-F06 | Ngoại lệ còn hiệu lực | 762 | REQ-B-03, REQ-B-04, REQ-C-02, REQ-C-03, REQ-D-01, REQ-D-02, REQ-D-03, REQ-E-02 | SC-08c |
| UAT-F07 | Xem lại bằng chứng | 763 | REQ-B-03, REQ-D-01, REQ-D-02, REQ-D-03, REQ-E-04 | SC-09 |
| UAT-F08 | Thiếu P | 764 | REQ-A-01, REQ-A-02, REQ-D-01, REQ-D-02 | SC-01a |
| UAT-F09 | Nhóm cạnh tranh | 765 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01 | SC-02b, SC-02c, SC-02d |
| UAT-F10 | Nhập lại nguyên vẹn | 766 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01, REQ-D-03 | SC-03a |
| UAT-F11 | Bản sau thay đổi | 767 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-B-04, REQ-D-01, REQ-D-03 | SC-03b |
| UAT-F12 | Ghi thừa có chứng cứ | 768 | REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01, REQ-D-02 | SC-04a |
| UAT-F13 | Sự kiện độc lập chung mã | 769 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-A-04, REQ-D-01 | SC-04b |
| UAT-F14 | Thiếu định danh | 770 | REQ-A-01, REQ-A-02, REQ-A-03, REQ-D-01, REQ-D-02 | SC-02a, SC-02e |
| UAT-F15 | Cơ sở tiền | 771 | REQ-B-01, REQ-B-04, REQ-D-01, REQ-E-03 | SC-07a, SC-07b |
| UAT-F16 | Trạng thái chưa thành công | 772 | REQ-D-01, REQ-D-02 | SC-12c, SC-12d, SC-12e, SC-12f |
| UAT-F17 | Phạm vi Q và O | 773 | REQ-D-01, REQ-E-01, REQ-E-04 | — |
| UAT-F18 | Qua tháng | 774 | REQ-C-01, REQ-C-03, REQ-C-04, REQ-D-01, REQ-E-03, REQ-E-04 | SC-11a, SC-11b, SC-11c, SC-11d, SC-11e |
| UAT-F19 | Phân hoạch thay đổi | 775 | REQ-A-03, REQ-A-04, REQ-C-04, REQ-D-01, REQ-D-03, REQ-D-04, REQ-E-01, REQ-E-04 | SC-05 |
| UAT-F20 | Reason và vị trí | 776 | REQ-D-02, REQ-D-03, REQ-D-04, REQ-E-02 | SC-13 |
| UAT-F21 | Triệt tiêu chênh có dấu | 777 | REQ-B-02, REQ-B-04, REQ-D-04, REQ-E-03 | — |
| UAT-F22 | Residual một phần | 778 | REQ-B-03, REQ-B-04, REQ-D-04, REQ-E-03 | — |
| UAT-F23 | Rỗng và thiếu nguồn | 779 | REQ-C-04, REQ-D-04, REQ-E-01, REQ-E-04 | SC-15a, SC-15b |
| UAT-F24 | Chồng phạm vi và phiên bản | 780 | REQ-D-04, REQ-E-01, REQ-E-04 | SC-16a, SC-16b, SC-16c |
| UAT-F25 | Tái lập toàn kỳ | 781 | REQ-C-03, REQ-D-04, REQ-E-01, REQ-E-02, REQ-E-03, REQ-E-04 | SC-00 |

## 7. Coverage theo scenario và snapshot

SC-00/v1 là bộ chuẩn. Catalog có thêm 54 biến thể, 58 snapshot biến thể do bốn view có v2. Tổng cộng 59 snapshot khi tính cả chuẩn. Expected của từng biến thể có phạm vi ghi riêng ở [Frozen pack](phase_3_synthetic_verification_pack.md) §6. Cột locator chỉ đến file trong actual_delivery_v1.zip hoặc trạng thái ABSENT trong inventory. V3 ghi trạng thái từng snapshot tại coverage.json. SC-16a/b/c còn thiếu subreport; các stimulus hậu khóa còn PENDING_STIMULUS. 59/59 snapshot có raw projection checkpoint. 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình. Đối chiếu expected/actual ở 003E.3 giữ trạng thái NOT_PERFORMED.

| Snapshot | Đối chứng fixture | Giới hạn, điều kiện tại oracle | Locator raw v1 / phía vắng | Raw checkpoint · nghiệp vụ |
| --- | --- | --- | --- | --- |
| SC-00/v1 | W / E40 / F25 | Bốn đầu ra và 13 nhóm KPI W trong §6 frozen pack | raw/SC-00/v1/I.csv, raw/SC-00/v1/P.csv | PARTIAL · NOT_RUN |
| SC-01a/v1 | F08 | Chưa có dòng P đối ứng; có biên nhận P. | raw/SC-01a/v1/I.csv, raw/SC-01a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-01b/v1 | A13 | P/3 không có I mang mã 12. | raw/SC-01b/v1/I.csv, raw/SC-01b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-02a/v1 | A16, F14b | H bị rút. | raw/SC-02a/v1/I.csv, raw/SC-02a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-02b/v1 | F09 | Thiếu căn cứ phân bổ hai P. | raw/SC-02b/v1/I.csv, raw/SC-02b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-02c/v1 | F09 | Thiếu căn cứ phân bổ hai I. | raw/SC-02c/v1/I.csv, raw/SC-02c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-02d/v1 | F09 | Thiếu căn cứ phân bổ hai I và hai P. | raw/SC-02d/v1/I.csv, raw/SC-02d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-02e/v1 | F14a | I/2.reference_id rỗng; H vẫn có. | raw/SC-02e/v1/I.csv, raw/SC-02e/v1/P.csv | PARTIAL · NOT_RUN |
| SC-03a/v1 | F10 | Đủ L, nguyên vẹn và X. | raw/SC-03a/v1/I.csv, raw/SC-03a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-03b/v1 | F11, D62 | Thiếu bản đại diện được phân xử; raw khác nhau. | raw/SC-03b/v1/I.csv, raw/SC-03b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-04a/v1 | F12, D20 | Hai lời S-I còn tranh chấp; X xác nhận ghi thừa độc lập. | raw/SC-04a/v1/I.csv, raw/SC-04a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-04b/v1 | F13 | Thiếu phân bổ P về một trong hai sự kiện. | raw/SC-04b/v1/I.csv, raw/SC-04b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-05/v1 | F19, D60.a/b | t0 thiếu L/X; t1 có chứng nhận đúng gốc và đủ sáu ô. | raw/SC-05/v1/I.csv, raw/SC-05/v1/P.csv | PARTIAL · NOT_RUN |
| SC-05/v2 | F19, D60.a/b | t0 thiếu L/X; t1 có chứng nhận đúng gốc và đủ sáu ô. | raw/SC-05/v2/I.csv, raw/SC-05/v2/P.csv | PARTIAL · NOT_RUN |
| SC-06/v1 | F03 | Đủ, hai sai lệch độc lập. | raw/SC-06/v1/I.csv, raw/SC-06/v1/P.csv | PARTIAL · NOT_RUN |
| SC-07a/v1 | F15, E50 | Thiếu M về cơ sở gross/net. | raw/SC-07a/v1/I.csv, raw/SC-07a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-07b/v1 | F15 | Thiếu F và J của 0397. | raw/SC-07b/v1/I.csv, raw/SC-07b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-07c/v1 | E28a | Chưa có cơ sở so chung hai currency. | raw/SC-07c/v1/I.csv, raw/SC-07c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-08a/v1 | B21 | Đủ hai phiếu cho cùng khoản, J0 đủ. | raw/SC-08a/v1/I.csv, raw/SC-08a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-08b/v1 | B26 | Thiếu phân xử F, không thiếu J0. | raw/SC-08b/v1/I.csv, raw/SC-08b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-08c/v1 | F06, D28 | Thiếu phân xử F; mốc độc lập đầy đủ. | raw/SC-08c/v1/I.csv, raw/SC-08c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-08d/v1 | 003D theo DQ-03/07, DEC-004 | Thiếu phân xử hai lời về cùng JT-201. | raw/SC-08d/v1/I.csv, raw/SC-08d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-09/v1 | F07, D41 | t1 thiếu phân xử hai nghĩa M cho cùng P/2. | raw/SC-09/v1/I.csv, raw/SC-09/v1/P.csv | PARTIAL · NOT_RUN |
| SC-09/v2 | F07, D41 | t1 thiếu phân xử hai nghĩa M cho cùng P/2. | raw/SC-09/v2/I.csv, raw/SC-09/v2/P.csv | PARTIAL · NOT_RUN |
| SC-10a/v1 | C05/C06/C07/C25, F04 | Đủ hai mốc. | raw/SC-10a/v1/I.csv, raw/SC-10a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-10b/v1 | C05/C06/C07/C25, F04 | Đủ hai mốc. | raw/SC-10b/v1/I.csv, raw/SC-10b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-10c/v1 | C05/C06/C07/C25, F04 | Đủ hai mốc. | raw/SC-10c/v1/I.csv, raw/SC-10c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-10d/v1 | C05/C06/C07/C25, F04 | Đủ hai mốc. | raw/SC-10d/v1/I.csv, raw/SC-10d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-11a/v1 | C09/C17/C13/C14, F18 | Thiếu offset và quy ước zone. | raw/SC-11a/v1/I.csv, raw/SC-11a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-11b/v1 | C09/C17/C13/C14, F18 | Thiếu giờ/precision giây. | raw/SC-11b/v1/I.csv, raw/SC-11b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-11c/v1 | C09/C17/C13/C14, F18 | Ngày 30/02 không tồn tại, chưa có đính chính. | raw/SC-11c/v1/I.csv, raw/SC-11c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-11d/v1 | C09/C17/C13/C14, F18 | Thiếu hai mốc cùng sự kiện. | raw/SC-11d/v1/I.csv, raw/SC-11d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-11e/v1 | C09/C17/C13/C14, F18 | Đủ phiếu C và hai mốc. | raw/SC-11e/v1/I.csv, raw/SC-11e/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12a/v1 | D51 | Thiếu S-P đúng sự kiện tại T. | raw/SC-12a/v1/I.csv, raw/SC-12a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12b/v1 | D59.a/b | Không thiếu ở T tương ứng; S-P v2 và B t0 có hạn riêng. | raw/SC-12b/v1/I.csv, raw/SC-12b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12b/v2 | D59.a/b | Không thiếu ở T tương ứng; S-P v2 và B t0 có hạn riêng. | raw/SC-12b/v2/I.csv, raw/SC-12b/v2/P.csv | PARTIAL · NOT_RUN |
| SC-12c/v1 | D56.PS, F16/D44/D45/D61 | Đủ B và hai nghĩa. | raw/SC-12c/v1/I.csv, raw/SC-12c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12d/v1 | D56.PS, F16/D44/D45/D61 | Đủ nghĩa cuối cùng hai phía. | raw/SC-12d/v1/I.csv, raw/SC-12d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12e/v1 | D56.PS, F16/D44/D45/D61 | Chưa có trạng thái cuối cùng tại T. | raw/SC-12e/v1/I.csv, raw/SC-12e/v1/P.csv | PARTIAL · NOT_RUN |
| SC-12f/v1 | D56.PS, F16/D44/D45/D61 | Thiếu chính sách/B theo D61. | raw/SC-12f/v1/I.csv, raw/SC-12f/v1/P.csv | PARTIAL · NOT_RUN |
| SC-13/v1 | D57, F20 | Hai giá trị P không hợp lệ và thiếu phân bổ. | raw/SC-13/v1/I.csv, raw/SC-13/v1/P.csv | PARTIAL · NOT_RUN |
| SC-14a/v1 | E49 | q thiếu lời phân loại, không còn lỗi tiền; u thiếu F/J. | raw/SC-14a/v1/I.csv, raw/SC-14a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-14b/v1 | E51 | Như 14a, u thiếu thêm mốc P. Lỗi primary ở output riêng. | raw/SC-14b/v1/I.csv, raw/SC-14b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-15a/v1 | E11, F23 | Đủ hai phiếu xác nhận trống. | raw/SC-15a/v1/I.csv, raw/SC-15a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-15b/v1 | E43, F23 | Thiếu toàn bộ bản P. | raw/SC-15b/v1/I.csv, P ABSENT (raw_inventory.json) | PARTIAL · NOT_RUN |
| SC-16a/v1 | F24/E44 | Đủ bằng chứng giao giữa hai scope. | raw/SC-16a/v1/I.csv, raw/SC-16a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-16b/v1 | F24/E44 | Thiếu căn cứ nhận diện phần giao. | raw/SC-16b/v1/I.csv, raw/SC-16b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-16c/v1 | F24/E44 | Thiếu hòa giải hai version. | raw/SC-16c/v1/I.csv, raw/SC-16c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-16c/v2 | F24/E44 | Thiếu hòa giải hai version. | raw/SC-16c/v2/I.csv, raw/SC-16c/v2/P.csv | PARTIAL · NOT_RUN |
| SC-17a/v1 | E37 | Đủ tập; chênh tổng hiển thị do làm tròn. | raw/SC-17a/v1/I.csv, raw/SC-17a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-17b/v1 | 003D theo E37 | OQ-F-09 chưa chốt điểm giữa. | I ABSENT (raw_inventory.json), P ABSENT (raw_inventory.json) | PARTIAL · NOT_RUN |
| SC-18a/v1 | 003C V05–V07 | Thiếu header currency. | raw/SC-18a/v1/I.csv, raw/SC-18a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-18b/v1 | 003C V05–V07 | Tên amount lặp, thiếu currency. | raw/SC-18b/v1/I.csv, raw/SC-18b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-18c/v1 | 003C V05–V07 | Thiếu một ô. | raw/SC-18c/v1/I.csv, raw/SC-18c/v1/P.csv | PARTIAL · NOT_RUN |
| SC-18d/v1 | 003C V05–V07 | Thừa một ô. | raw/SC-18d/v1/I.csv, raw/SC-18d/v1/P.csv | PARTIAL · NOT_RUN |
| SC-18e/v1 | 003C V05–V07 | Thiếu quote đóng. | raw/SC-18e/v1/I.csv, raw/SC-18e/v1/P.csv | PARTIAL · NOT_RUN |
| SC-19a/v1 | 003C V44, FM-A-28/31 | Chủ I chưa ký phân bổ lô; chưa có phiếu nhận diện đối tượng phạm vi riêng ở I/2. | raw/SC-19a/v1/I.csv, raw/SC-19a/v1/P.csv | PARTIAL · NOT_RUN |
| SC-19b/v1 | 003C V39 | Hai literal tiền lỗi; mất locator chỉ ở output bị tiêm lỗi. | raw/SC-19b/v1/I.csv, raw/SC-19b/v1/P.csv | PARTIAL · NOT_RUN |
| SC-19c/v1 | 003C V44/V45 | Vùng P chưa đóng quote; mất vùng và trùng membership chỉ ở output bị tiêm lỗi. | raw/SC-19c/v1/I.csv, raw/SC-19c/v1/P.csv | PARTIAL · NOT_RUN |

Đối với hậu kiểm sửa locator, membership hoặc đối soát lineage, mô tả stimulus trong oracle là kịch bản. Chưa có output nghiệp vụ đã khóa để tiêm lỗi và kiểm kết quả. [Handoff OQ, finding và phạm vi dừng](phase_3_validation_report.md).
