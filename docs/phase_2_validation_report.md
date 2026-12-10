# TASK-002F · Hồ sơ kiểm chứng tích hợp Phase 2

**CHG-022 · 10/12/2026 · Phase 2 DONE.** Product Owner đã nghiệm thu TASK-002F và phê duyệt đóng Phase 2 sau khi đạt REV-F-06. [Điều kiện và hai quyết định riêng của PO](phase_2_business_uat.md#nghiem-thu-phase-2). Hồ sơ CHG-021 dưới đây ghi lại thời điểm trình Reviewer và PO ngày 09/12/2026.

**09/12/2026 · CHG-021 · READY FOR UAT.** Tất cả kết quả PASS ở báo cáo này là AI Verification trên giấy. Hồ sơ trình ChatGPT Reviewer và PO. [Ca tích hợp và phiếu nghiệm thu](phase_2_business_uat.md) · [Bàn giao nghiệp vụ](phase_2_business_to_data_handoff.md).

## Baseline và thẩm quyền

Kiennn0212/PayRecon, main tại b2851abf7a4cad8c0c32eedaf04345f2b7291a30, origin trỏ đến repository này. Đầu phiên có sáu tệp tracked sửa và năm tài liệu Markdown untracked. Đối chiếu AGENTS, hai README, hai tài liệu Phase 1, PLAN CHG-009, Decision Log, Change Log, BR, DT, KPI, UAT và gói review D với KH8 và ĐH16 local. Đến CHG-020, A–D DONE, E READY FOR UAT, F chưa bắt đầu. PH0–1 DONE, PH2 IN_PROGRESS, PH3–8 NOT_STARTED. Working tree là nơi chứa phần đặc tả nối tiếp baseline commit.

**PO HUMAN UAT ACCEPT TASK-002E có điều kiện — 09/12/2026.** Reviewer FINAL REVIEW PASS với điều kiện E28/E49. Tại «CLOSE TASK-002E & EXECUTE TASK-002F», PO cho đóng E sau kiểm tra rồi giao F. E28 xác minh raw, E49 xác minh hai quần thể, hai ca đối chứng E50/E51 và hồi quy liên quan đều đạt. E DONE ở CHG-021. [Raw, kỳ vọng trước/sau và bằng chứng từng điều kiện](phase_2_business_uat.md).

| Decision | Quyết định hoặc phần để sau | Trạng thái | Người quyết định và ngày |
| --- | --- | --- | --- |
| DEC-001 | A — Demo MVP theo KH8. | APPROVED | PO · 08/12/2026 |
| DEC-002 | Ghép 1:1 có kiểm soát theo reference_id nguyên văn trên tập ứng viên đã xác định theo DEC-006. | APPROVED | Product Owner · 09/12/2026 |
| DEC-003 | Exact Amount Matching, Amount Tolerance = 0 VND. BR-B-01–03. | APPROVED | Product Owner · 09/12/2026 |
| DEC-004 | Phí và điều chỉnh cấp giao dịch theo chứng từ và mô hình thu đã xác nhận. BR-B-04–05. | APPROVED | Product Owner · 09/12/2026 |
| DEC-005 | Phương án B · cửa sổ đối xứng 48 giờ liên tục giữa hai mốc thanh toán cùng sự kiện. | APPROVED | Product Owner · 09/12/2026 |
| DEC-006 | Giữ mọi ghi nhận nguồn, phân loại theo bằng chứng. Chỉ nhập lại nguyên vẹn có đủ căn cứ mới cho phép tính chung ứng viên Matching. | APPROVED | Product Owner · 09/12/2026 |
| DEC-007 | Đơn vị DEC-010, ba KPI chính trên Nᵢ, 13 nhóm, kỳ đối soát C và một phiên bản tại T. | APPROVED | Product Owner · 09/12/2026 |
| DEC-008 | Phương án cần PO quyết định ở giai đoạn liên quan. | PROPOSED | — · — |
| DEC-009 | Phương án cần PO quyết định ở giai đoạn liên quan. | PROPOSED | — · — |
| DEC-010 | Một outcome có basis và mọi reason trên một đơn vị theo bảng quyết định của Demo MVP. | APPROVED | Product Owner · 09/12/2026 |

Nghiệm thu phạm vi DEC-001 theo Phase 1. Duyệt/đóng theo nhóm A CHG-011/012, B CHG-013/014 (REV-B-05 ở 014), C CHG-015/016, D CHG-018/019 và E CHG-020/021. Các quyết định còn đề xuất chỉ liên quan tổ chức repository/công nghệ. [Lịch sử quyết định](../project-management/decision_log.md) · [Bằng chứng PO](../project-management/change_log.md).

## Hai mươi yêu cầu và đường truy hai chiều

DEC-001 và nhu cầu tại Phase 1 §9–11/16 đặt giới hạn cho mọi dòng. Hai nguồn là giao dịch I và bảng giao dịch/quyết toán P ở cấp giao dịch. Nhân viên đối soát đọc Results/Summary. Chuyên viên rà ngoại lệ đọc Exception List và quay về từng vị trí qua Source Traceability. F ở cột UAT là ca tích hợp. Ký hiệu số trong từng nhóm kế thừa tiền tố BR, DT-D hoặc KPI tương ứng.

| REQ | Nhu cầu, đầu ra, DEC/BR và UAT trong RTM nghiệp vụ | DT-D · KPI downstream | UAT-F | PO duyệt / nghiệm thu nhóm |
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

**Rà chiều ngược.** A01–17 → REQ-A-03, B01–26 → B-04, C01–25 → C-03, D01–62 → D-03 (D62 mở rộng truy nguồn P/7), E01–49 → các REQ-E trong bảng, E50 → E-03 và E51 → E-02. F01–25 đều có REQ ở cột tích hợp. F25 → KPI-09 → X1 → I 100005/P 100000 → M → BR-B-01–03 và E-04 → DEC-003/007. F20 → KPI-07 → một nhóm → A_VALUE ở P/7, P/8 → D-02/04 → DEC-010. F08 → thiếu P → phạm vi đã rà → A-02. Mọi DT có BR-D-01–05 và quyết định phạm vi/chi tiết ở bảng D; mỗi KPI có BR, ca UAT và phê duyệt ở thẻ 21–25. Không phát hiện REQ, BR, DT, KPI hoặc ID UAT trong phạm vi bị mất đường truy.

## 26 BR và P2-AC-07 theo từng quy tắc

Đã so từng mẫu với 13 trường PLAN, kiểm ID duy nhất, bằng chứng PO, giới hạn áp dụng, điều kiện giữ mở và ca tái hiện. Cột BDR dẫn đến nguồn, grain, chất lượng, trace và giới hạn của từng mục bàn giao. Mỗi BR bàn giao được **trong demo** theo các điều kiện đó. Phần chưa đủ dữ kiện tại một ca phải giữ mở theo cột kế cuối và OQ tương ứng trong handoff.

| BR | Mục tiêu kiểm | Source / Decision | UAT làm chứng | BDR trực tiếp (T) / gián tiếp (G) | Khi chưa đủ căn cứ | AI |
| --- | --- | --- | --- | --- | --- | --- |
| BR-A-01 | Liên kết có căn cứ | DEC-002 · KH8 §1.3, §7.1–7.2 · phạm vi §9–11. | UAT-A01, UAT-A08, UAT-A13, UAT-A15, UAT-A16 | T 03/11 · G — | Thiếu căn cứ về hệ mã, có mâu thuẫn nguồn hoặc còn ứng viên cạnh tranh thì để mở liên kết. Một liên kết chưa chứng minh tiền, phí, trạng thái hay thời điểm phù hợp. | 13/13 · PASS |
| BR-A-02 | Giữ mở liên kết | DEC-002 · phạm vi §10–11, §16 · KH8 §7.2. | UAT-A02, UAT-A03, UAT-A04, UAT-A05, UAT-A06, UAT-A07, UAT-A09, UAT-A10, UAT-A11, UAT-A12, UAT-A13, UAT-A14, UAT-A16, UAT-A17 | T 03/10/11 · G — | Không suy ra nguyên nhân, thất thoát hay trạng thái thanh toán từ thiếu phía, thiếu mã hoặc nhiều ứng viên. | 13/13 · PASS |
| BR-A-03 | Nhận diện một lần nhập lại | DEC-006 và DEC-002 · REV-P2-01 · ĐH16 §6.3–6.5 (tham khảo). | UAT-A08, UAT-A09, UAT-A12, UAT-A17 | T 01/02/12 · G — | Thiếu dẫn chiếu về cùng ghi nhận nguyên vẹn hoặc còn mâu thuẫn thì chưa được giảm số ứng viên. | 13/13 · PASS |
| BR-A-04 | Phân biệt giao dịch trùng với giao dịch riêng | DEC-006 · REV-P2-01 · nhu cầu truy nguồn ở phạm vi §16. | UAT-A10, UAT-A11 | T 04/12 · G — | Cùng reference_id, Transaction ID hoặc số tiền tự nó không chứng minh cùng sự kiện hay ghi nhận thừa. | 13/13 · PASS |
| BR-A-05 | Chưa đủ căn cứ phân loại | DEC-006 · REV-P2-01 · phạm vi §11. | UAT-A09, UAT-A12, UAT-A17 | T 02/12/13 · G — | Chưa thể kết luận nhập lặp, trùng thực sự hoặc nhiều giao dịch hợp lệ, chưa đủ căn cứ điều chỉnh tổng hay KPI. | 13/13 · PASS |
| BR-B-01 | Cổng so sánh tiền | DEC-003, DEC-002/006 · PLAN Phase 2, KH8 §7.1–7.2, §11. | UAT-B01, UAT-B02, UAT-B03, UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B08, UAT-B09, UAT-B10, UAT-B11, UAT-B12, UAT-B13, UAT-B14, UAT-B15, UAT-B16, UAT-B17, UAT-B18, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B23, UAT-B24, UAT-B25 | T 04/05/11 · G — | Thiếu bất kỳ căn cứ nào thì chưa xác lập chênh lệch nghiệp vụ. Với nhóm chưa ghép, không tính chênh giữa các ứng viên. | 13/13 · PASS |
| BR-B-02 | Chênh lệch có dấu | DEC-003 · PLAN Phase 2, KH8 §7.1–7.2, §11. | UAT-B01, UAT-B02, UAT-B03, UAT-B13, UAT-B15, UAT-B16, UAT-B17, UAT-B23, UAT-B24, UAT-B25 | T 05 · G — | Bằng nhau chưa xác nhận thanh toán thành công. Δ tự nó không chứng minh có phí. | 13/13 · PASS |
| BR-B-03 | Đánh giá ngưỡng | DEC-003 · PLAN Phase 2, KH8 §7.1–7.2, §11. | UAT-B01, UAT-B02, UAT-B03, UAT-B13, UAT-B15, UAT-B16, UAT-B17, UAT-B23, UAT-B24, UAT-B25 | T 05/14 · G — | Khớp tiền hay còn lệch đều chưa xác định trạng thái đối soát cuối cùng. | 13/13 · PASS |
| BR-B-04 | Giải thích gross/net bằng chứng từ | DEC-004 · PLAN Phase 2, KH8 §7.1–7.2, §11. | UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B26 | T 05/06/07/13 · G — | Nếu cấu trúc phí, chiều, nguồn gốc hoặc danh tính khoản còn mâu thuẫn thì chưa kết luận nguyên nhân. | 13/13 · PASS |
| BR-B-05 | Phân loại mức giải thích | DEC-004 · PLAN Phase 2, KH8 §7.1–7.2, §11. | UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B26 | T 06/07/13/14 · G — | Giải thích đủ về tiền chưa xác nhận Timing, trạng thái, kết quả cuối hay KPI. | 13/13 · PASS |
| BR-C-01 | Cặp và sự kiện so được | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C09, UAT-C10, UAT-C11, UAT-C12, UAT-C13, UAT-C14, UAT-C15, UAT-C16, UAT-C17, UAT-C18, UAT-C19, UAT-C20, UAT-C21, UAT-C22, UAT-C23, UAT-C24, UAT-C25 | T 04/08/11 · G — | Thiếu cặp, một phía chưa xuất hiện, chưa rõ ngữ nghĩa hay có mâu thuẫn ảnh hưởng kết luận thì chưa tính. | 13/13 · PASS |
| BR-C-02 | Trục thời gian và độ chính xác | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C09, UAT-C10, UAT-C11, UAT-C12, UAT-C13, UAT-C15, UAT-C16, UAT-C17, UAT-C19, UAT-C20, UAT-C21, UAT-C24, UAT-C25 | T 08/13 · G — | Múi giờ nghiệp vụ không chứng minh múi giờ của nguồn. Thời gian thiếu không bằng 0. | 13/13 · PASS |
| BR-C-03 | Chênh lệch và toán tử biên | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C15, UAT-C16, UAT-C20, UAT-C21, UAT-C24, UAT-C25 | T 08/14 · G — | Dấu không chứng minh chậm thanh toán, lỗi đồng hồ hay nguyên nhân. Timing chưa xác lập kết quả đối soát cuối. | 13/13 · PASS |
| BR-C-04 | Ngày và kỳ nghiệp vụ | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. | UAT-C15, UAT-C16, UAT-C17, UAT-C22 | T 08/17 · G — | Chưa có lịch chốt hoặc nguồn ngoài kỳ thì không suy ra phân bổ KPI hay giao dịch không tồn tại. | 13/13 · PASS |
| BR-D-01 | Chuẩn hóa trạng thái nguồn | KH8 §7.1–7.3, Phase 1 §16, DEC-001; căn cứ nhận diện từ DEC-002. Căn cứ hiện hành DEC-010. | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. | T 04/09/13 · G — | Tên raw giống nhau hoặc khác nhau chưa đủ kết luận tương thích. | 13/13 · PASS |
| BR-D-02 | Ghi nhận các chiều và lý do | DEC-001, DEC-002–006 và REV-B-05; 21 mã đã duyệt tại DEC-010. | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. | T 13/14/16 · G — | NA không chứng minh khớp; UNKNOWN không chứng minh sai khác. | 13/13 · PASS |
| BR-D-03 | Tổng hợp kết quả đối soát | DEC-001–006 là đầu vào; DEC-010 xác lập phạm vi, hiệu lực và thứ tự bảy bước. | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. | T 09/10/14/15 · G — | Tổ hợp chưa mô hình hóa dùng DT-D-01 để mở và trình PO. | 13/13 · PASS |
| BR-D-04 | Chọn lý do chính và giữ dấu hiệu phụ | REV-P2-03, KH8 §7.2; DEC-001–006 cho các chiều. Căn cứ hiện hành DEC-010. | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. | T 15/16 · G — | Không suy ra mức thiệt hại hoặc số giao dịch từ số lý do. | 13/13 · PASS |
| BR-D-05 | Phiếu rà, truy vết và bàn giao | Phase 1 mục 9–11,16; DEC-001 và quy tắc nguồn A–C. Căn cứ hiện hành DEC-010. | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. | T 01/11/13/14/15/16 · G — | Tại TASK-002D, công thức KPI chờ quyết định. Hiện DEC-007 đã APPROVED cho Demo MVP. Người nhận cuối kỳ và thẩm quyền tác nghiệp thực địa còn cần xác minh với BA/PO (OQ-F-04–06). | 13/13 · PASS |
| BR-E-01 | Đơn vị, phạm vi và quần thể | DEC-001/002/006/010; KH8 theo reference trong run. DEC-007 APPROVED. | UAT-E01,07–08,12–15,35–36,40,44,49 | T 10/11/15/17/18 · G — | Thiếu căn cứ phân hoạch hoặc phiên bản thì chưa công bố tổng xác định. | 13/13 · PASS |
| BR-E-02 | Tỷ lệ theo outcome | DEC-010; KH8 §7–8; DEC-007 APPROVED. | UAT-E02–11,37,39–40,49 | T 15/18 · G 17 | Không dùng số dòng nguồn, tổng reason hoặc mẫu chưa xác minh. | 13/13 · PASS |
| BR-E-03 | Tổng hợp nhiều Reason | DEC-010; REV-P2-03. DEC-007 APPROVED. | UAT-E05–06,16–18,39–40,49 | T 15/16/18 · G — | Số mã không chứng minh số ngoại lệ, thiệt hại hoặc mức ưu tiên. | 13/13 · PASS |
| BR-E-04 | Tổng tiền, khoản giải thích và phần dư | DEC-003/004/006, REV-B-05. DEC-007 APPROVED. | UAT-E12–13,19–28,38,40–41,45–46,48 | T 05/06/07/13/18 · G — | Không suy ra phí hoặc thiệt hại từ khoảng cách nguồn. | 13/13 · PASS |
| BR-E-05 | Tổng hợp Timing | DEC-005/010, KH8 §7. DEC-007 APPROVED. | UAT-E29–32,38,40,42,47 | T 08/14/18 · G — | Chưa có căn cứ coi ngưỡng này là SLA đối tác. | 13/13 · PASS |
| BR-E-06 | Kỳ báo cáo và phiên bản | KH8 theo run; DEC-005/010. DEC-007 APPROVED. | UAT-E29–36,40,43,44 | T 10/14/17 · G — | Chưa căn cứ đặt lịch chốt hay hồi tố thực tế. | 13/13 · PASS |
| BR-E-07 | Chất lượng, độ phủ và trình bày | DEC-001/003/004/005/010; DEC-007 APPROVED. | UAT-E07–11,23–28,33,37–43,44–49 | T 17/18 · G 13 | Chưa có mục tiêu, ngưỡng cảnh báo hay benchmark. | 13/13 · PASS |

A xác lập cặp/nhóm, B và C xét riêng các cặp đủ điều kiện. D tổng hợp các chiều với một outcome. E chọn đúng tập cho từng đại lượng. F06 cho thấy r mở cùng với X đã xác nhận. F09 giữ nhóm cạnh tranh. F15 loại gross/net khỏi miền Δ, giữ cơ sở chưa rõ trong số thiếu. F22 giữ coverage riêng của r.

<a id="rev-f-06"></a>

## REV-F-06 · Đối chiếu quan hệ hai chiều

Nguồn chính thức là [ma trận BR–BDR của Handoff](phase_2_business_to_data_handoff.md). Bảng kiểm 26 BR ở trên chiếu cùng hai tập T và G. Đã khai triển tiền tố theo từng nhóm, dấu “/” thành các ID riêng và khoảng số thành mọi ID giữa hai đầu. So tập cặp có hướng (BR, BDR), đồng thời so cả số lần xuất hiện để phát hiện trùng.

| Mốc | V | H | Chung | Chỉ V | Chỉ H | Hợp | BR / BDR có đường truy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CHG-021 trước hiệu chỉnh | 76 | 59 | 54 | 22 | 5 | 81 | 26 / 18 |
| CHG-022 sau hiệu chỉnh | 79 | 79 | 79 | 0 | 0 | 79 | 26 / 18 |

Trong 54 cặp chung, hai tài liệu ghi cùng thông tin đầu vào, điều kiện hoặc đầu ra của BR, giữ T. Trong 27 cặp lệch, giữ 23 trực tiếp và 2 gián tiếp, bỏ 2 dẫn chiếu sang đối tượng chỉ sử dụng kết quả ở bước sau. Không phát hiện ID sai, cặp lặp, BR hoặc BDR mất liên kết. Đối chiếu riêng theo loại cho cùng 77 T và 2 G ở mỗi chiều.

| BR | BDR | Chỉ có tại CHG-021 | Phân loại | Căn cứ trong BR đã duyệt | Xử lý trong ma trận |
| --- | --- | --- | --- | --- | --- |
| BR-A-02 | BDR-10 | V | Trực tiếp | Phạm vi đã rà là đầu vào để kết luận phía chưa thấy, theo A-02 §5–6. | Ghi T ở cả hai chiều |
| BR-A-04 | BDR-04 | V | Trực tiếp | X10/X11 phân biệt cùng sự kiện ghi thừa với hai sự kiện độc lập, theo A-04 §5–6. | Ghi T ở cả hai chiều |
| BR-B-01 | BDR-11 | V | Trực tiếp | B-01 kiểm cặp đã xác lập trước khi so tiền. BDR-11 cung cấp kết quả liên kết. | Ghi T ở cả hai chiều |
| BR-B-02 | BDR-14 | V | Không phù hợp | B-02 §5–7 tính Δ và d từ I/P. Ảnh chụp lần đánh giá do D sử dụng kết quả này ở bước sau, B-02 không yêu cầu ảnh chụp để tính. Đường nguồn của Δ đã có BDR-05. | Bỏ khỏi quan hệ BR → yêu cầu dữ liệu |
| BR-B-03 | BDR-14 | V | Trực tiếp | B-03 §6–7 tạo kết luận chiều Amount đạt hoặc lệch cho lần đánh giá. | Ghi T ở cả hai chiều |
| BR-B-04 | BDR-05 | V | Trực tiếp | B-04 §5–6 cần G và N để tính G−F+J−N, bên cạnh các khoản phí và điều chỉnh. | Ghi T ở cả hai chiều |
| BR-B-05 | BDR-13 | V | Trực tiếp | B-05 §5–6 xét chứng từ độc lập và phần dư để phân loại mức giải thích. | Ghi T ở cả hai chiều |
| BR-B-05 | BDR-14 | V | Trực tiếp | B-05 tạo kết quả đánh giá Fees, gồm cả mức chưa đủ căn cứ. | Ghi T ở cả hai chiều |
| BR-C-01 | BDR-11 | V | Trực tiếp | C-01 yêu cầu cặp I/P đã liên kết trước khi so hai mốc cùng sự kiện. | Ghi T ở cả hai chiều |
| BR-C-03 | BDR-14 | V | Trực tiếp | C-03 §6–7 tạo kết luận chiều Timing theo biên bao gồm ±172800 giây. | Ghi T ở cả hai chiều |
| BR-D-01 | BDR-13 | V | Trực tiếp | D-01 dùng phiếu S-I/S-P và bằng chứng tại T để xác nhận nghĩa trạng thái. | Ghi T ở cả hai chiều |
| BR-D-04 | BDR-15 | V | Trực tiếp | D-04 chọn primary trên đúng đơn vị và giữ các vị trí còn lại của đơn vị đó. Outcome basis được lưu riêng. | Ghi T ở cả hai chiều |
| BR-D-05 | BDR-13 | V | Trực tiếp | D-05 ghi cả chứng cứ hiệu lực, tranh chấp và phần thiếu trên phiếu rà. | Ghi T ở cả hai chiều |
| BR-E-01 | BDR-11 | V | Trực tiếp | E-01 §5–6 phân biệt số ứng viên, nhóm mở, cặp và đơn vị khi lập quần thể. | Ghi T ở cả hai chiều |
| BR-E-02 | BDR-15 | V | Trực tiếp | E-02 lấy outcome từng đơn vị để đếm S/F/X/U và kiểm thành viên của mẫu số. | Ghi T ở cả hai chiều |
| BR-E-02 | BDR-17 | V | Gián tiếp | E-02 dùng quần thể cùng kỳ/T/bản đã được E-01 cố định theo E-06. Nguồn cung cấp kỳ và phiên bản được đặc tả tại BDR-17. | Ghi G ở cả hai chiều |
| BR-E-03 | BDR-15 | V | Trực tiếp | E-03 dùng outcome và basis để xác lập tập X hoặc X∪Uᵢ∪Uq trước khi đếm mã. | Ghi T ở cả hai chiều |
| BR-E-04 | BDR-13 | V | Trực tiếp | E-04 §5–6 kiểm hiệu lực chứng từ từng khoản và loại phần tranh chấp khỏi tổng xác nhận. | Ghi T ở cả hai chiều |
| BR-E-05 | BDR-14 | V | Trực tiếp | E-05 dùng kết quả Timing còn hiệu lực của mỗi cặp tại lần đánh giá để lập tập L và H. | Ghi T ở cả hai chiều |
| BR-E-06 | BDR-10 | V | Trực tiếp | E-06 §5–6 kiểm phạm vi khai báo và quan hệ thành viên trước khi hợp nhất báo cáo. | Ghi T ở cả hai chiều |
| BR-E-07 | BDR-13 | V | Gián tiếp | E-07 dùng số đủ/thiếu và lý do đã được xác định khi xét giá trị, ví dụ E-04 và E-05. Truy phiếu qua các BR này khi kiểm coverage. | Ghi G ở cả hai chiều |
| BR-E-07 | BDR-17 | V | Trực tiếp | E-07 xét tình trạng đủ nguồn và kỳ rỗng để xác định mức được công bố. | Ghi T ở cả hai chiều |
| BR-D-03 | BDR-09 | H | Trực tiếp | D-03 xét hai trạng thái chuẩn tại T để áp S/F hoặc xét ngoại lệ độc lập. | Ghi T ở cả hai chiều |
| BR-D-05 | BDR-11 | H | Trực tiếp | D-05 ghi Matching và liên hệ giữa ứng viên, nhóm, cặp để truy phiếu rà. | Ghi T ở cả hai chiều |
| BR-D-05 | BDR-15 | H | Trực tiếp | D-05 ghi trực tiếp đơn vị, outcome và basis trên phiếu. | Ghi T ở cả hai chiều |
| BR-E-01 | BDR-18 | H | Trực tiếp | E-01 trực tiếp tạo số đơn vị và phân bố theo phạm vi/outcome của KPI-01. | Ghi T ở cả hai chiều |
| BR-E-06 | BDR-18 | H | Không phù hợp | E-06 §5–7 xác lập kỳ và phiên bản (BDR-17). Các KPI sử dụng kết quả này ở bước sau. E-06 không cần giá trị KPI để phân kỳ, cũng không tính chỉ số. | Bỏ khỏi quan hệ BR → yêu cầu dữ liệu |

## Kiểm chứng yêu cầu Reviewer

Nguyên văn các mục liên quan trong [PLAN](../project-management/phase_checklist.md), kể cả yêu cầu áp dụng tại D:

> Sau A–C. PO quyết định điều kiện chuyển rà, tập kết quả và bằng chứng cần hiển thị. Theo REV-P2-03, chuẩn hóa trạng thái, thứ tự ưu tiên và xử lý nhiều dấu hiệu đồng thời đều cần quyết định PO trước khi thành quy tắc chính thức. Đối chiếu từng dòng điều kiện với kết quả, bằng chứng, phần còn thiếu và UAT ID. Kiểm tra khoảng trống, chồng lấn, hai ca thiếu phía đối xứng và ca có ít nhất hai dấu hiệu.

> **REV-P2-01 · Bằng chứng tại TASK-002A.** Với cùng một nguồn được nhập lại, BA/PO phải lần từng lần xuất hiện về ghi nhận gốc và chỉ ra bằng chứng nhập lặp. Với giao dịch trùng thực sự, phải truy từng ghi nhận và dẫn tiêu chí trùng được PO chọn. Với nhiều giao dịch hợp lệ cùng `reference_id`, phải truy riêng từng giao dịch và nêu căn cứ phân biệt. Khi bằng chứng chưa đủ, chỉ ra kết luận còn mở, bằng chứng thiếu và mọi ghi nhận cần rà. Không mặc định xóa dòng hoặc chọn ứng viên trước quyết định PO. Cơ chế ingest và deduplication kỹ thuật nằm ngoài task.

> **REV-P2-02 · Kiểm tra hai trường bổ sung.** Với Applicability, ghi đối tượng, nguồn, tình huống áp dụng và giới hạn. BA/PO thử một tình huống trong phạm vi và một tình huống ngoài phạm vi. Với Non-conclusion conditions, ghi bằng chứng thiếu, mâu thuẫn hoặc chưa phân biệt được các khả năng trong phạm vi, kết luận phải để mở và ghi nhận cần truy lại. UAT phải cho thấy người rà xác định được căn cứ còn thiếu.

> Theo REV-P2-04, mỗi vấn đề mở khi bàn giao phải ghi đủ (1) nội dung chưa quyết định, (2) người có thẩm quyền quyết định, (3) BR, UAT và đầu ra bị ảnh hưởng, (4) ảnh hưởng với Phase 3, kể cả yêu cầu dữ liệu chưa thể xác định hoặc kiểm chứng, (5) điều kiện cần xử lý trước khi bàn giao phần liên quan. Handoff dừng ở nghiệp vụ. Schema, database và thực hiện Phase 3 nằm ngoài phạm vi.

| Mục Reviewer | Phép thử và chứng cứ | Kết quả AI |
| --- | --- | --- |
| REV-P2-01 | A08–12/17, D60/62, F10–13: cùng gốc nguyên vẹn, bản đổi, ghi thừa, sự kiện độc lập và nghi vấn. Giữ lần xuất. | PASS |
| REV-P2-02 | 26×13 trường. So A08 với A17, E28 với E50 và F15, xét đúng giới hạn và điều kiện không thể kết luận. | PASS |
| REV-P2-03 | DEC-010, bảng mapping/tổ hợp, thứ tự DT và bậc Reason. D28/40/41/57/61, F05–07/16/20. | PASS |
| REV-P2-04 | BDR-01–18, DQ-01–11, 26 đường BR→BDR, OQ kèm chủ quyết định, phạm vi bị chặn và điều kiện giải quyết. | PASS |
| REV-B-01/02/03/04/05 | 0 VND, kiểm ±1 tại B24/25, tính lại dấu và dẫn I/P/M ở B01–03/23, hồi quy B01–26, xung đột phí ở B26/F06. | PASS |
| REV-C-01/02/03/04 | ±172800 s, biên âm C24/25, so cùng sự kiện tại C09/14/19 và giữ chiều độc lập C20/21. Tái kiểm C01–25. | PASS |
| REV-D-01/07/08 | 16 mapping và ma trận 25 tổ hợp, hiệu lực tại T, FAILED/FAILED D44, thiếu chính sách D61. | PASS |
| REV-D-02/09 | 21 mã, bậc, ASCII, cấp phát sinh và vị trí D31/37/57, E49/51. | PASS |
| REV-D-03/04/10 | Một outcome/basis, bảy bước, fallback sau X độc lập, S/F loại trừ. D28/35/40/41/52/61. | PASS |
| REV-D-05/06/11 | Phân hoạch D47/48/60/62, chuyển rà D57. Hồi quy và giới hạn, phiếu HUMAN riêng. | PASS |
| REV-E-01/02/03/04/05/06 | 13 nhóm KPI; hai tập reason E49/51; tiền/phí/r E24–28; kỳ-bản E30–36/44; chất lượng E38/43/46–50; hồi quy E01–51. | PASS |

## Decision Table

Đã kiểm đủ MAP-D-01–16 theo nguồn, raw, sự kiện, chứng từ, mốc hiệu lực, 5 nghĩa và ca tham chiếu. Bảng dưới là lần đối chiếu 25 tổ hợp có hướng, khi các chiều khác sạch. Các ô khác nghĩa dẫn X yêu cầu chứng cứ B hợp lệ đúng sự kiện/T. Thiếu B thì trở về chứng cứ thực có. Ô FAILED/FAILED cần xác nhận thất bại cuối cùng. Raw refunded không đủ chứng minh ngoài phạm vi.

| I / P | SUCCESS | FAILED | PENDING | CANCELLED | UNKNOWN |
| --- | --- | --- | --- | --- | --- |
| SUCCESS | S · — · D01 | X · S_DIFF · D09 | X · S_DIFF · D11 | X · S_DIFF · D56.SC | U · S_UNKNOWN · D12 |
| FAILED | X · S_DIFF · D56.FS | X · S_NONFINAL · D44 | X · S_DIFF · D56.FP | X · S_DIFF · D56.FC | U · S_UNKNOWN · D56.FU |
| PENDING | X · S_DIFF · D56.PS | X · S_DIFF · D56.PF | U · S_NONFINAL · D45 | X · S_DIFF · D56.PC | U · S_UNKNOWN · D56.PU |
| CANCELLED | X · S_DIFF · D56.CS | X · S_DIFF · D56.CF | X · S_DIFF · D56.CP | U · S_NONFINAL · D53 | U · S_UNKNOWN · D56.CU |
| UNKNOWN | U · S_UNKNOWN · D56.US | U · S_UNKNOWN · D56.UF | U · S_UNKNOWN · D56.UP | U · S_UNKNOWN · D56.UC | U · S_UNKNOWN · D56.UU |

| Bậc | Reason theo thứ tự ASCII khi đồng bậc |
| --- | --- |
| 1 | M_KEY, M_MULTI, M_NO_I, M_NO_P, M_REF |
| 2 | DUP_CHANGED, DUP_SUSPECT, DUP_TRUE |
| 3 | E_CONFLICT |
| 4 | S_DIFF, S_NONFINAL |
| 5 | A_DIFF, F_PART, F_UNEXP |
| 6 | T_OUT |
| 7 | A_BASIS, A_VALUE, F_MISSING, S_UNKNOWN, T_DATA |
| 8 | MODEL_GAP |

**Sáu ID, bảy bước** theo thứ tự 02 (O có chứng cứ), 01 (Q → U), 03 (X độc lập), 01 (fallback → U), 04 (thiếu/nghi vấn → U), 05 (cầu nối đầy đủ → F), 06 (so trực tiếp → S). Mỗi đơn vị đúng một outcome và basis tại T. Primary hiển thị không quyết định outcome. D28 có E_CONFLICT chính nhưng X dựa T_OUT. D41 rút căn cứ sai lệch. D52 kiểm tính loại trừ ngay cả khi hai số gốc bằng nhau. Khi nhiều dấu hiệu hoặc vị trí, số đơn vị giữ theo phân hoạch. Bảng chi tiết lịch sử D được giữ ở gói review D. [Decision Table](phase_2_decision_table.md).

## KPI Dictionary và tái lập W

| KPI | Tên nhóm | Phép tính hiện hành | UAT | Kiểm trường và bằng chứng |
| --- | --- | --- | --- | --- |
| KPI-01 | Phân bố đơn vị và phạm vi | Đếm riêng Ω, I, Q, O, cặp L, nhóm G, đơn lẻ và mỗi outcome. NΩ = S+F+X+Uᵢ+Uq+O; Nᵢ = S+F+X+Uᵢ. | UAT-E 01–03,07–08,11–15,34–36,40, 44,49 | 25/25 · PASS |
| KPI-02 | Tỷ lệ khớp trực tiếp A | 100 × S / Nᵢ | UAT-E 02–04,09–10,37, 40 | 25/25 · PASS |
| KPI-03 | Tỷ lệ thành công B | 100 × (S+F) / Nᵢ | UAT-E 01–04,07–11,37,40, 40,43–44 | 25/25 · PASS |
| KPI-04 | Tỷ lệ trên tập đã xác định C | 100 × (S+F) / (S+F+X) | UAT-E 03–04,09–10, 40 | 25/25 · PASS |
| KPI-05 | Tỷ lệ đơn vị có ngoại lệ xác nhận | 100 × X / Nᵢ | UAT-E 04–08,17–18,39–40, 49 | 25/25 · PASS |
| KPI-06 | Tỷ lệ chưa kết luận và số chưa rõ phạm vi | 100 × Uᵢ / Nᵢ; báo số Uᵢ và Uq. Overall Inconclusive Rate: (Uᵢ+Uq) / NΩ × 100 nếu nêu rõ toàn tập. | UAT-E 01,06,08–11,40, 49 | 25/25 · PASS |
| KPI-07 | Phân bố lý do rà | Với mã c: P(c)=số đơn vị có primary=c; A(c)=số đơn vị có c ở bất kỳ vai trò; V(c)=số vị trí phát sinh riêng của c trên từng đơn vị. | UAT-E 05–06,16–18,39–40, 49 | 25/25 · PASS |
| KPI-08 | Tổng tiền nguồn và cơ sở thu | Tổng riêng I, P, Gross và Actual Net theo từng nguồn/chiều/tiền tệ/cơ sở. Tổng quan sát đếm từng ghi nhận nguồn nhận diện được một lần; tổng nghiệp vụ chỉ cộng ghi nhận có tư cách đã xác minh. | UAT-E 12–14,21,26–28,38, 45–46,48 | 25/25 · PASS |
| KPI-09 | Chênh tiền so trực tiếp | Tổng Δ = Σ(I−P); tổng d = Σabs(I−P). | UAT-E 19–21,26–28,38,40, 46–48 | 25/25 · PASS |
| KPI-10 | Phí và điều chỉnh có chứng từ | ΣFee và ΣSigned_adjustment riêng theo giao dịch, ý nghĩa, tiền tệ, chiều. Trong từng cặp: Expected_net = Gross − Fee + Signed_adjustment. | UAT-E 21–25,40, 40–41,48 | 25/25 · PASS |
| KPI-11 | Residual và độ phủ cầu nối | r=Expected_net−Actual_net; Σr, Σabs(r), số cặp tính được, số cặp chưa tính được. Tách FULLY_EXPLAINED, PARTIALLY_EXPLAINED, UNEXPLAINED và thiếu căn cứ theo B. | UAT-E 21–25,27–28,38,40, 40–41,46 | 25/25 · PASS |
| KPI-12 | Độ phủ và phân bố Timing | Đếm cặp trong (abs(Δt)≤172800), ngoài (>172800), thiếu căn cứ. Δt=T_P−T_I. Bổ sung trên H cặp so được: ΣΔt/H, Σabs(Δt)/H và max abs(Δt). | UAT-E 29–32,38,40, 42,47 | 25/25 · PASS |
| KPI-13 | Độ phủ theo từng chỉ tiêu | Báo n_đủ, n_thiếu, n_không_áp_dụng và nguyên nhân. Trong tập áp dụng: coverage = 100 × n_đủ / (n_đủ+n_thiếu). | UAT-E 07–11,24–28,33,37–40, 41–49 | 25/25 · PASS |

Nguồn là nguyên văn E01/E40 tại CHG-019. Các số dưới đây được tái lập theo DEC-007. Không bổ sung giả định rằng U1 có phí hoặc điều chỉnh bằng 0.

| Thành viên | Phạm vi và outcome | Phép so / chứng cứ VND | Timing | Vai trò trong tổng |
|---|---|---|---|---|
| S1, S2, S3, S4 | I, bốn RECONCILED | Mỗi cặp gross 100000/100000 | Mỗi cặp 0 giây | Bốn cặp trực tiếp, mỗi Δ bằng 0 |
| F1, F2 | I, hai EXPLAINED | Mỗi cặp G=100000, Fee=1000, J=0 có phiếu, Actual Net=99000 | Cả hai 0 giây | Hai cầu nối đủ chứng cứ, mỗi residual bằng 0 |
| X1 | I, EXCEPTION | Cùng gross 100005/100000, Δ=+5; S_DIFF, A_DIFF, T_OUT | +172801 giây | Một đơn vị trong ba nhóm lý do; primary S_DIFF |
| U1 | I, INCONCLUSIVE | G=100000, Actual Net=99500, thiếu phiếu phí. Dữ kiện E40 không xác nhận J của U1 | 0 giây | Cần cầu nối, r chưa xác định; F_MISSING |
| Q1 | Q, INCONCLUSIVE | A_VALUE; phạm vi chưa rõ | Ngoài tập cặp đã xác nhận của KPI | Có trong Ω và Review Population |
| O1 | O, OUT_OF_SCOPE | Đối tượng ngoài phạm vi | Ngoài tập | Có trong Ω, trình riêng |

**Đối chiếu tập.** Ω=10, I=8, Q=1, O=1. Phân bố S/F/X/U/O là 4/2/1/2/1. B=6/8=75,00%, A=4/8=50,00%, X/I=1/8=12,50%, Uᵢ/I=1/8=12,50%, U toàn tập=2/10=20,00%. Tỷ lệ C so sánh=6/7≈85,71%. Trước làm tròn: (6+1+1)/8=1. Confirmed Exceptions={X1}, Review Population={X1,U1,Q1}. Tổng số nhóm A(c) đóng góp lần lượt 3 và 5, hợp các nhóm có 1 và 3 đơn vị.

| Đại lượng | Thành viên đủ căn cứ | Thiếu trong miền áp dụng | Ngoài miền ở W | Giá trị / độ phủ |
|---|---|---|---|---|
| ΣΔ, Σabs(Δ) | S1–4, X1 | 0 | 5: F1,F2,U1 cần cầu nối; Q1,O1 ngoài tập I | +5 VND, 5 VND; 5/5 = 100% |
| ΣFee đã xác nhận | F1,F2, mỗi cặp một khoản 1000 | U1 thiếu phiếu | 5 cặp trực tiếp, Q1,O1 | 2000 VND trên phần có chứng từ; 2/3 cặp cầu nối xác nhận được giá trị phí |
| ΣSigned_adjustment đã xác nhận | F1,F2, mỗi cặp J0 có căn cứ | U1 chưa có căn cứ về J trong E40 | Như dòng phí | 0 VND trên hai cặp có chứng cứ; 2/3 cặp có căn cứ J |
| Σr, Σabs(r) | F1,F2, mỗi r=100000−1000+0−99000=0 | U1; khoảng cách 500 VND chưa xác nhận nguyên nhân | 5 cặp trực tiếp, Q1,O1 | 0 VND và 0 VND trên phần xác nhận; 2/3 = 66,67% |
| Δt | S1–4,F1,F2,U1 trong ngưỡng; X1 ngoài | 0 | Q1,O1 | Trong/ngoài/thiếu = 7/1/0; 8/8 = 100% |
| TB có dấu, TB độ lớn, max độ lớn | Cùng tám cặp | 0 | Q1,O1 | 172801/8 = 21600,125 giây cho cả hai TB; max = 172801 giây |

Hai tỷ lệ 2/3 về Fee/J ở đây đo **cấp cặp cần cầu nối**. ΣFee/ΣJ cộng ở **cấp khoản đủ chứng cứ**. Số khoản thực tế còn thiếu của U1 chưa xác định được từ E40, nên không gán một mẫu số khoản giả định. Các tổng cũ của E40 khớp với dữ kiện. Các phép so về Fee/J, độ lớn residual, quần thể và độ phủ được mở rộng ở CHG-020.

**KPI-08 theo cơ sở tiền ở W.** I gross ở tám cặp = 4×100000 + 2×100000 + 100005 + 100000 = 800005 VND. P gross ở S1–4/X1 = 500000 VND. P net ở F1/F2/U1 = 99000 + 99000 + 99500 = 297500 VND. U1 góp vào tổng raw có cơ sở, còn r thiếu. Không gộp P gross/net hoặc dùng tổng raw này như chênh lệch nghiệp vụ.

## Hồi quy từ dữ kiện gốc

179 ID có trước CHG-021 + E50/E51 = **181 ID hồi quy**, 181 PASS, 0 FAIL, 0 NOT_VERIFIED. Thêm 25 F cho **206 ID**. Các biến thể D56, lần đánh giá D59/60 và các dòng theo đơn vị cùng một ID được kiểm riêng và chỉ đếm ID gốc một lần. Nhóm D có 84 dòng D01–61 tại CHG-018 và D62 bổ sung. UAT-E40 và F25 dùng cùng tập W với hai mục tiêu kiểm khác nhau. Từng dòng bên dưới là kết quả kiểm lại của AI, không ghi HUMAN PASS.

Đầu vào, precondition và trace là vị trí của ca tương ứng trong hồ sơ UAT. Với A đếm ứng viên sau khi đối chiếu H/L/X. Với B thực hiện số học VND chính xác và kiểm M/F/J trước khi tính. Với C đối chiếu ý nghĩa/zone/độ chính xác rồi lấy P−I theo giây, so dₜ ≤ 172800. Với D dựng lại tập dấu hiệu từ raw/chứng từ của từng ca, sắp bậc và ASCII, xét phạm vi và ngoại lệ độc lập trước fallback. Với E lập lại tập thành viên và tính từng chỉ tiêu, kể cả khi mẫu số rỗng. Truy vết qua ID sang từng phía và các phiếu trong UAT. Cột kỳ vọng của hồi quy là đối chứng theo BR đã duyệt. [Hồ sơ nguồn của từng ca](phase_2_business_uat.md).

### A · Matching và Duplicate

| ID | BR/DEC | Raw và precondition | Quan sát khi kiểm lại | Kỳ vọng theo BR | AI |
| --- | --- | --- | --- | --- | --- |
| A01 | BR-A-01 · DEC-002 | I1(i1,R) · P1(p1,R) Chứng từ hệ mã chung H. | I1↔P1 theo H | Liên kết I1–P1, giữ căn cứ H. Kết quả thanh toán chờ B–D. | PASS |
| A02 | BR-A-02 · DEC-002 | I1(i1,R) · P trống H. Đã rà toàn bộ nguồn P của ca. | I1 mở, P vắng trong lần rà | I1 còn mở. Chưa thấy đối tác cho R trong phạm vi rà. | PASS |
| A03 | BR-A-02 · DEC-002 | I trống · P1(p1,R) H. Đã rà toàn bộ nguồn I của ca. | P1 mở, I vắng trong lần rà | P1 còn mở. Chưa thấy nội bộ cho R trong phạm vi rà. | PASS |
| A04 | BR-A-02 · DEC-002 | I1(i1,∅) · P1(p1,R) H chỉ xác nhận ý nghĩa mã có giá trị. | I1 thiếu reference, giữ mở | Thiếu mã I1. Chưa xác lập cặp hoặc kết luận hai dòng không liên quan. | PASS |
| A05 | BR-A-02 · DEC-002 | I1(i1,R) · P1(p1,R), P2(p2,R) H. Chưa có bằng chứng giải quyết cạnh tranh. | 1:2 chưa chọn | 1:2, giữ mở cả nhóm. Không chọn P1 hay P2. | PASS |
| A06 | BR-A-02 · DEC-002 | I1(i1,R), I2(i2,R) · P1(p1,R) H. Cả hai dòng nội bộ là ứng viên. | 2:1 chưa chọn | 2:1, chưa chọn cặp, thứ tự đọc không đổi kết quả. | PASS |
| A07 | BR-A-02 · DEC-002 | I1(i1,R), I2(i2,R) · P1(p1,R), P2(p2,R) H. Chưa có căn cứ tách nhóm. | 2:2 giữ bốn ghi nhận | 2:2, giữ cả bốn ghi nhận để rà, không ghép theo vị trí. | PASS |
| A08 | BR-A-01, BR-A-03 · DEC-002, DEC-006 | I1(i1,R), I2(i1,R) · P1(p1,R) H. Phiếu L8 xác nhận hai lần nhận cùng bản gốc G, dòng 7 nguyên vẹn. | L8 → G/7 một ứng viên I, giữ I1/I2, nối P1 | Nội bộ có hai lần xuất hiện và một ứng viên theo DEC-006. Liên kết G/7 với P1, giữ I1 và I2. | PASS |
| A09 | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 | I1(i7,R), I2(i7,R) · P1(p1,R) H. Hai dòng có cùng Transaction ID, không có chứng từ nguồn gốc hoặc sự kiện. | ID i7 lặp, không chứng từ, 2:1 | Nêu lặp Transaction ID. Chưa phân loại hoặc giảm số ứng viên, còn cạnh tranh 2:1. | PASS |
| A10 | BR-A-02, BR-A-04 · DEC-002, DEC-006 | I1(i1,R), I2(i2,R) · P1(p1,R) H. Hai dòng gốc khác nhau. Phiếu X10 dẫn cả hai đến sự kiện S10 và xác nhận đơn vị ghi thừa một lần. | X10 xác nhận ghi thừa, vẫn hai ứng viên I | Phân loại trùng thực sự. Giữ cả hai ứng viên nội bộ và X10, chưa chọn dòng liên kết P1 hoặc quyết định KPI. | PASS |
| A11 | BR-A-02, BR-A-04 · DEC-002, DEC-006 | I1(i1,R), I2(i2,R) · P1(p1,R) H. Phiếu X11a và X11b xác nhận hai sự kiện độc lập tương ứng I1 và I2. | X11a/b độc lập, R vẫn 2:1 | Hai giao dịch riêng dù cùng R. P1 còn hai ứng viên, chưa chọn cặp. | PASS |
| A12 | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 | I1(i1,R), I2(i1,R) · P1(p1,R), mỗi dòng 500 VND H. Chỉ có mã và tiền, thiếu nguồn gốc lần nhận và chứng từ sự kiện. | Mã và 500 VND không phân biệt ba khả năng | Cả ba khả năng để mở. Giữ hai ứng viên, chưa chọn cặp hoặc xử lý KPI. | PASS |
| A13 | BR-A-01, BR-A-02 · DEC-002 | I1(i1,0012) · P1(p1,0012), P2(p2,12) H. Mã có ý nghĩa nguyên văn. Các dòng trong ca độc lập. | 0012 chỉ nối 0012, 12 đứng riêng | Chỉ liên kết I1–P1. P2 mang mã 12 chưa thấy nội bộ tương ứng. Mọi số 0 đầu còn nguyên. | PASS |
| A14 | BR-A-02 · DEC-002 | I1(i1,R), 500 VND · P1(p1,S), 500 VND H. Không có chứng từ chung khác. | R khác S, hai dòng đơn dù cùng 500 | Không xác lập cặp. R chỉ thấy nội bộ, S chỉ thấy đối tác trong ca. | PASS |
| A15 | BR-A-01 · DEC-002 | I1(i1,R), 500 VND · P1(p1,R), 490 VND H. Một ứng viên mỗi phía, chưa có quyết định so tiền, phí hay thời gian. | H đủ nối, 500/490 không xác lập outcome | Liên kết I1–P1. Chưa kết luận thành công, nguyên nhân phí hoặc phân loại cuối. | PASS |
| A16 | BR-A-01, BR-A-02 · DEC-002 | I1(i1,R) · P1(p1,R) Thiếu H. Hai bên có thể đặt mã độc lập. | Thiếu H, chưa xác nhận cùng hệ mã | Một dòng mỗi phía nhưng chưa đủ căn cứ ghép, cần xác minh hệ mã. | PASS |
| A17 | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 | I1(i1,R), 500 VND · I2(i1,R), 510 VND · P1(p1,R) H. Phiếu L17 chỉ xác nhận hai lần gửi, không xác nhận bản sau nguyên vẹn. | L17 không chứng minh 500→510 nguyên vẹn, giữ cả hai | Ghi nhận thay đổi 500 thành 510 VND và thiếu căn cứ về nội dung nguyên vẹn. Giữ cả hai lần xuất hiện để rà, chưa chọn cặp. | PASS |

### B · Amount và Fees

| ID | BR/DEC | Raw I/P và chứng từ | Tính lại | Kỳ vọng | AI |
| --- | --- | --- | --- | --- | --- |
| B01 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 100000 · M | Δ/d=0/0 VND, đạt | Δ/d=0/0 VND, đạt | PASS |
| B02 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 99000 · M | Δ/d=1000/1000 VND, không đạt | Δ/d=1000/1000 VND, không đạt | PASS |
| B03 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 99000 / 100000 · M | Δ/d=-1000/1000 VND, không đạt | Δ/d=-1000/1000 VND, không đạt | PASS |
| B04 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:5000 | FULLY_EXPLAINED:0 | FULLY_EXPLAINED:0 | PASS |
| B05 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:? | INSUFFICIENT_EVIDENCE | INSUFFICIENT_EVIDENCE | PASS |
| B06 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:3000 | PARTIALLY_EXPLAINED:2000 | PARTIALLY_EXPLAINED:2000 | PASS |
| B07 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:3000/5000 | INSUFFICIENT_EVIDENCE | INSUFFICIENT_EVIDENCE | PASS |
| B08 | BR-B-01 · DEC-003 | 100000 / 99000 · ? | Giữ mở · gross/net | Giữ mở · gross/net | PASS |
| B09 | BR-B-01 · DEC-003 | 100000 / 100000 · ? | Giữ mở · gross/net | Giữ mở · gross/net | PASS |
| B10 | BR-B-01 · DEC-003 | 100000 / 100000 · USD | Giữ mở · tiền tệ | Giữ mở · tiền tệ | PASS |
| B11 | BR-B-01 · DEC-003 | ∅ / 100000 · M | Giữ mở · thiếu I | Giữ mở · thiếu I | PASS |
| B12 | BR-B-01 · DEC-003 | 10O000 / 100000 · M | Giữ mở · I không hợp lệ | Giữ mở · I không hợp lệ | PASS |
| B13 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 0 / 0 · M | Δ/d=0/0 VND, đạt | Δ/d=0/0 VND, đạt | PASS |
| B14 | BR-B-01 · DEC-003 | -100000 / 100000 · trái chiều | Giữ mở · trái chiều | Giữ mở · trái chiều | PASS |
| B15 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9901 · M | Δ/d=99/99 VND, không đạt | Δ/d=99/99 VND, không đạt | PASS |
| B16 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9900 · M | Δ/d=100/100 VND, không đạt | Δ/d=100/100 VND, không đạt | PASS |
| B17 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9899 · M | Δ/d=101/101 VND, không đạt | Δ/d=101/101 VND, không đạt | PASS |
| B18 | BR-B-01 · DEC-003 | 100000 / 100000 · 1:N | Giữ mở · chưa liên kết | Giữ mở · chưa liên kết | PASS |
| B19 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 501000 · J:+1000 | FULLY_EXPLAINED:0 | FULLY_EXPLAINED:0 | PASS |
| B20 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 501000 · J:? | INSUFFICIENT_EVIDENCE | INSUFFICIENT_EVIDENCE | PASS |
| B21 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:5000×1 | FULLY_EXPLAINED:0 | FULLY_EXPLAINED:0 | PASS |
| B22 | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 · F:0 | UNEXPLAINED:5000 | UNEXPLAINED:5000 | PASS |
| B23 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | -100000 / -99000 · M | Δ/d=-1000/1000 VND, không đạt | Δ/d=-1000/1000 VND, không đạt | PASS |
| B24 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 99999 · M | Δ/d=1/1 VND, không đạt | Δ/d=1/1 VND, không đạt | PASS |
| B25 | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 100001 · M | Δ/d=-1/1 VND, không đạt | Δ/d=-1/1 VND, không đạt | PASS |
| B26 | DEC-004 · B-04/05 | G500000/N495000. F1=5000 so F2=3000 cùng khoản, J0 | Hai giả thiết 0/2000. Không xác nhận r, giữ J0 | INSUFFICIENT_EVIDENCE | PASS |

### C · Timing

| ID | BR · DEC-005 | Raw I/P và điều kiện | Tính lại | Kỳ vọng | AI |
| --- | --- | --- | --- | --- | --- |
| C01 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 0 s, dₜ=0 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C02 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-04T11:00:00+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 3600 s, dₜ=3600 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C03 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-04T09:00:00+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | -3600 s, dₜ=3600 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C04 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-06T09:59:59+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172799 s, dₜ=172799 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C05 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-06T10:00:00+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172800 s, dₜ=172800 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C06 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-06T10:00:01+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172801 s, dₜ=172801 s · Ngoài ngưỡng | Ngoài ngưỡng | PASS |
| C07 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-02T10:00:00+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | -172800 s, dₜ=172800 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C08 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-04T03:00:00Z · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 0 s, dₜ=0 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C09 | BR-C-01, BR-C-02 | 2026-12-04T10:00:00 / 2026-12-04T10:00:00 · Không có chứng từ múi giờ của hai nguồn. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C10 | BR-C-01, BR-C-02 | ∅ / 2026-12-04T10:00:00+07:00 · Dòng I1 thiếu thời điểm. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C11 | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 / ∅ · Thiếu thời điểm P1 dù có dòng P1. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C12 | BR-C-01, BR-C-02 | ∅ / ∅ · Không có thời điểm ở cả hai dòng. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C13 | BR-C-01, BR-C-02 | 2026-02-30T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · Ngày 30/02 không hợp lệ. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C14 | BR-C-01 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · M xác nhận I là thanh toán, P là quyết toán. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C15 | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-12-04T23:59:59+07:00 / 2026-12-05T00:00:01+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 2 s, dₜ=2 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C16 | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-11-30T23:59:59+07:00 / 2026-12-01T00:00:01+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | 2 s, dₜ=2 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C17 | BR-C-01, BR-C-02, BR-C-04 | 2026-12-04 / 2026-12-06 · M chỉ xác nhận ngày địa phương, thiếu giờ để xét biên. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C18 | BR-C-01 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · Nhóm 1:2 có P1/P2 cùng giờ, chưa xác lập cặp. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C19 | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · M1 xác nhận giờ P là +07, M2 xác nhận UTC cho cùng trị số đồng hồ P. Chưa xác định chứng từ hiệu lực. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C20 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-06T10:00:01+07:00 · B xác nhận d tiền = 0. | 172801 s, dₜ=172801 s · Ngoài ngưỡng | Ngoài ngưỡng | PASS |
| C21 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · B xác nhận d tiền = 1 VND. | 0 s, dₜ=0 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C22 | BR-C-01, BR-C-04 | 2026-12-04T10:00:00+07:00 / ∅ · Chỉ có I1 trong kỳ, thiếu cả dòng đối tác. Phạm vi rà chưa bao phủ kỳ sau. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C23 | BR-C-01 | 2026-12-04T10:00:00+07:00 / 2026-12-04T10:00:00+07:00 · M không xác nhận ý nghĩa mốc P1. | Chưa đủ căn cứ đánh giá | Chưa đủ căn cứ đánh giá | PASS |
| C24 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-02T10:00:01+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | -172799 s, dₜ=172799 s · Trong ngưỡng | Trong ngưỡng | PASS |
| C25 | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 / 2026-12-02T09:59:59+07:00 · M xác nhận mốc thanh toán, offset và độ chính xác giây. | -172801 s, dₜ=172801 s · Ngoài ngưỡng | Ngoài ngưỡng | PASS |

### D · Phân loại và phân hoạch

| ID/biến thể | Đơn vị/vị trí | Dữ kiện và chứng từ | Tính lại DT, outcome, primary rồi additional | Kỳ vọng | AI |
| --- | --- | --- | --- | --- | --- |
| D01 | 1 cặp | Mặc định, Δt=+172800. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D02 | 1 cặp | B04: 500000/495000, F1=5000, J0. | DT-D-05 F · — | DT-D-05 F · — | PASS |
| D03 | 1 cặp | B06: 500000/495000, F1=3000. | DT-D-03 X · F_PART | DT-D-03 X · F_PART | PASS |
| D04 | 1 cặp | B22: hồ sơ đủ F=J=0, 500000/495000. | DT-D-03 X · F_UNEXP | DT-D-03 X · F_UNEXP | PASS |
| D05 | 1 cặp | B05: cùng 500000/495000, thiếu F1. | DT-D-04 U · F_MISSING | DT-D-04 U · F_MISSING | PASS |
| D06 | 1 cặp | C06: +172801 s. | DT-D-03 X · T_OUT | DT-D-03 X · T_OUT | PASS |
| D07 | 1 cặp | I=99999, P=100000. Δt=−172800. | DT-D-03 X · A_DIFF | DT-D-03 X · A_DIFF | PASS |
| D08 | 1 cặp | I=100001, P=100000; Δt=−172801. | DT-D-03 X · A_DIFF, T_OUT | DT-D-03 X · A_DIFF, T_OUT | PASS |
| D09 | 1 cặp | P1 raw failed, phiếu S-P xác nhận thanh toán thất bại. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D10 | 1 cặp | I1 completed, P1 settled; S-I và S-P xác nhận cùng thanh toán thành công. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D11 | 1 cặp | I1/P1 raw done; S-I: trả tiền thành công; S-P: chỉ tiếp nhận, đang xử lý. Hai phiếu cùng xác định tình trạng của chính lần thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D12 | 1 cặp | P1 raw ∅ hoặc unmapped; không có căn cứ ánh xạ. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D13 | 1 đơn lẻ | A02: chỉ có I1 trong phạm vi. | DT-D-04 U · M_NO_P | DT-D-04 U · M_NO_P | PASS |
| D14 | 1 đơn lẻ | A03: chỉ có P1. | DT-D-04 U · M_NO_I | DT-D-04 U · M_NO_I | PASS |
| D15 | I1 thiếu mã; P1 rà riêng | A04: I1 thiếu mã, P1 có R. | DT-D-04 U · M_REF | DT-D-04 U · M_REF | PASS |
| D16 | nhóm mở | A05: I1 và P1/P2 có R. | DT-D-04 U · M_MULTI | DT-D-04 U · M_MULTI | PASS |
| D17 | nhóm mở | A06: I1/I2 và P1 có R. | DT-D-04 U · M_MULTI | DT-D-04 U · M_MULTI | PASS |
| D18 | nhóm mở | A07: I1/I2 và P1/P2 có R. | DT-D-04 U · M_MULTI | DT-D-04 U · M_MULTI | PASS |
| D19 | 1 cặp | A08: L8 dẫn I1/I2 về G/7 nguyên vẹn; P1 duy nhất. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D20 | nhóm mở | A10: X10 xác nhận I1/I2 cùng sự kiện và có ghi thừa; P1 chưa ghép. I1 có hai phiếu trạng thái mâu thuẫn tại cùng mốc. | DT-D-03 X · M_MULTI, DUP_TRUE, E_CONFLICT | DT-D-03 X · M_MULTI, DUP_TRUE, E_CONFLICT | PASS |
| D21 | nhóm mở | A11: X11a/b chứng minh I1/I2 độc lập, P1 chưa xác định. | DT-D-04 U · M_MULTI | DT-D-04 U · M_MULTI | PASS |
| D22 | nhóm mở | A12: I1/I2 cùng mã và tiền, thiếu chứng từ sự kiện. | DT-D-04 U · M_MULTI, DUP_SUSPECT | DT-D-04 U · M_MULTI, DUP_SUSPECT | PASS |
| D23 | nhóm mở | A17: L17, I1=500, I2=510 VND. | DT-D-04 U · M_MULTI, DUP_CHANGED | DT-D-04 U · M_MULTI, DUP_CHANGED | PASS |
| D24 | 1 cặp | I1/P1 đều 100000, M chưa xác định gross/net. | DT-D-04 U · A_BASIS | DT-D-04 U · A_BASIS | PASS |
| D25 | 1 cặp | B12: I1 raw 10O000, P1=100000. | DT-D-04 U · A_VALUE | DT-D-04 U · A_VALUE | PASS |
| D26 | 1 cặp | C11: P1 có dòng nhưng thiếu giờ. | DT-D-04 U · T_DATA | DT-D-04 U · T_DATA | PASS |
| D27 | 1 cặp | B26: F1=5000, F2=3000 cho cùng phí; J0 độc lập. | DT-D-04 U · E_CONFLICT | DT-D-04 U · E_CONFLICT | PASS |
| D28 | 1 cặp | B26 và C06, Δt=+172801. | DT-D-03 X · E_CONFLICT, T_OUT | DT-D-03 X · E_CONFLICT, T_OUT | PASS |
| D29 | 1 cặp | C16: 30/11 23:59:59 đến 01/12 00:00:01 tại UTC+7. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D30 | nhóm mở | A05: I1, P1/P2 chưa ghép; P2 thiếu tiền và thời điểm. | DT-D-04 U · M_MULTI, A_VALUE, T_DATA | DT-D-04 U · M_MULTI, A_VALUE, T_DATA | PASS |
| D31 | 1 cặp | P1 failed có chứng từ; I=100001, P=100000; Δt=+172801. | DT-D-03 X · S_DIFF, A_DIFF, T_OUT | DT-D-03 X · S_DIFF, A_DIFF, T_OUT | PASS |
| D32 | nhóm mở | D30 đọc P2 trước P1, rồi đọc P1 trước P2. | DT-D-04 U · M_MULTI, A_VALUE, T_DATA | DT-D-04 U · M_MULTI, A_VALUE, T_DATA | PASS |
| D33 | đơn lẻ I1 | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | DT-D-04 U · M_KEY, A_VALUE, S_UNKNOWN, T_DATA | DT-D-04 U · M_KEY, A_VALUE, S_UNKNOWN, T_DATA | PASS |
| D33 | đơn lẻ P1 | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | DT-D-04 U · M_KEY, A_VALUE, S_UNKNOWN, T_DATA | DT-D-04 U · M_KEY, A_VALUE, S_UNKNOWN, T_DATA | PASS |
| D34 | 1 cặp | S-I/S-P xác nhận raw failed cùng chỉ thanh toán thất bại. | DT-D-03 X · S_NONFINAL | DT-D-03 X · S_NONFINAL | PASS |
| D35 | 1 cặp | Cặp có hai đánh giá Timing đối nghịch cho cùng mốc, không thể xác định bộ đầu vào hợp lệ. | DT-D-01 U · MODEL_GAP | DT-D-01 U · MODEL_GAP | PASS |
| D36 | 1 cặp | P1 có pending tại t0, settled tại t1; thiếu căn cứ chọn ảnh chụp cho kỳ rà. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D37 | 1 cặp | I1 thiếu tiền và P1 thiếu timezone; cặp hợp lệ. | DT-D-04 U · A_VALUE, T_DATA | DT-D-04 U · A_VALUE, T_DATA | PASS |
| D38 | đối tượng ngoài | Phiếu M xác nhận bản ghi là tổng lô, không phải giao dịch cấp dòng. | DT-D-02 O · — | DT-D-02 O · — | PASS |
| D39 | 1 cặp | C14: I là thanh toán, P là quyết toán. | DT-D-04 U · T_DATA | DT-D-04 U · T_DATA | PASS |
| D40 | 1 cặp | I=100001/P=100000 cùng gross; hai kết luận Timing trái nhau trên cùng mốc. | DT-D-03 X · A_DIFF, MODEL_GAP | DT-D-03 X · A_DIFF, MODEL_GAP | PASS |
| D41 | 1 cặp | P1 ban đầu 100000, I1=100001; phiếu mới tranh chấp chính cơ sở gross của P1. | DT-D-04 U · E_CONFLICT | DT-D-04 U · E_CONFLICT | PASS |
| D42 | đối tượng chờ xác minh | I1 có mã R, raw tiền có chữ O. Phiếu phạm vi chưa cho biết đây là một dòng hay tổng lô. | DT-D-01 U · A_VALUE | DT-D-01 U · A_VALUE | PASS |
| D43 | đối tượng ngoài | Raw refunded; phiếu G chứng minh đối tượng yêu cầu thực hiện hoàn tiền ngoài DEC-001. | DT-D-02 O · — | DT-D-02 O · — | PASS |
| D44 | 1 cặp | D34, đảo thứ tự hai phiếu; cùng thời điểm và sự kiện thất bại trong phạm vi. | DT-D-03 X · S_NONFINAL | DT-D-03 X · S_NONFINAL | PASS |
| D45 | 1 cặp | S-I, S-P xác nhận pending tại t0, chưa có trạng thái cuối. | DT-D-04 U · S_NONFINAL | DT-D-04 U · S_NONFINAL | PASS |
| D46 | đối tượng chờ xác minh | I1/P1 cùng raw refunded, không có phiếu phạm vi hay xác nhận sự kiện hoàn. | DT-D-01 U · S_UNKNOWN | DT-D-01 U · S_UNKNOWN | PASS |
| D47 | đơn lẻ I1 | I1(i1,∅) và I2(i2,∅), không có bằng chứng chung; P không cung cấp ứng viên. | DT-D-04 U · M_REF | DT-D-04 U · M_REF | PASS |
| D47 | đơn lẻ I2 | I1(i1,∅) và I2(i2,∅), không có bằng chứng chung; P không cung cấp ứng viên. | DT-D-04 U · M_REF | DT-D-04 U · M_REF | PASS |
| D48 | cặp I1/P1 | H xác nhận cặp I1/P1 đủ điều kiện A; danh sách rà tay còn chép I1 vào nhóm với I2 thiếu mã, không có chứng cứ cạnh tranh. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D48 | đơn lẻ I2 | H xác nhận cặp I1/P1 đủ điều kiện A; danh sách rà tay còn chép I1 vào nhóm với I2 thiếu mã, không có chứng cứ cạnh tranh. | DT-D-04 U · M_REF | DT-D-04 U · M_REF | PASS |
| D49 | 1 cặp | L dẫn I1a/I1b/I1c về cùng G/7; P1 duy nhất, ba bản không đổi. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D50 | 1 cặp | Như D31; phiếu rà liệt kê lý do theo thứ tự đảo T_OUT, A_DIFF, S_DIFF. | DT-D-03 X · S_DIFF, A_DIFF, T_OUT | DT-D-03 X · S_DIFF, A_DIFF, T_OUT | PASS |
| D51 | 1 cặp | I1 và P1 raw done; S-I hiệu lực t0, S-P chỉ mô tả sự kiện khác tại t1; không có ánh xạ P tại t0. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D52 | cặp I1/P1 | G=100000, N=100000, F=500 và J=+500 được chứng minh, M yêu cầu cầu nối. Biến thể: I/P cùng gross, d=0, phiếu phí của kỳ khác không liên quan. | DT-D-05 F · — | DT-D-05 F · — | PASS |
| D52 | cặp I1/P1 | G=100000, N=100000, F=500 và J=+500 được chứng minh, M yêu cầu cầu nối. Biến thể: I/P cùng gross, d=0, phiếu phí của kỳ khác không liên quan. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D53 | 1 cặp | I/P cancelled tại t0; S-I/P xác nhận cùng hủy giao dịch trong phạm vi; PO chưa quyết định cách coi hủy là ngoại lệ. | DT-D-04 U · S_NONFINAL | DT-D-04 U · S_NONFINAL | PASS |
| D54 | 1 cặp | I paid, P refunded của sự kiện sau đó; G xác nhận giao dịch gốc trong phạm vi, thiếu P tại thời điểm so. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D55 | 1 cặp | P1 success thay cho settled; S-P xác nhận cùng thanh toán thành công tại t0. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D56.SC | cặp I1/P1 | I1 paid, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.FS | cặp I1/P1 | I1 failed, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.FP | cặp I1/P1 | I1 failed, P1 pending. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.FC | cặp I1/P1 | I1 failed, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.FU | cặp I1/P1 | I1 failed, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.PS | cặp I1/P1 | I1 pending, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.PF | cặp I1/P1 | I1 pending, P1 failed. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.PC | cặp I1/P1 | I1 pending, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.PU | cặp I1/P1 | I1 pending, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.CS | cặp I1/P1 | I1 cancelled, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.CF | cặp I1/P1 | I1 cancelled, P1 failed. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.CP | cặp I1/P1 | I1 cancelled, P1 pending. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D56.CU | cặp I1/P1 | I1 cancelled, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.US | cặp I1/P1 | I1 ∅, P1 settled. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.UF | cặp I1/P1 | I1 ∅, P1 failed. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.UP | cặp I1/P1 | I1 ∅, P1 pending. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.UC | cặp I1/P1 | I1 ∅, P1 cancelled. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D56.UU | cặp I1/P1 | I1 ∅, P1 ∅. Thiếu raw tại I1 và P1. Giữ phiếu phía có giá trị. | DT-D-04 U · S_UNKNOWN | DT-D-04 U · S_UNKNOWN | PASS |
| D57 | nhóm I1/P1/P2 | H xác nhận I1, P1/P2 cùng R. P1 thiếu tiền ở tệp P dòng 7, P2 raw 1O ở dòng 8. Đảo hai dòng để rà lại. | DT-D-04 U · M_MULTI, A_VALUE | DT-D-04 U · M_MULTI, A_VALUE | PASS |
| D58 | cặp I1/P1 | G=100000, N=99500, mô hình cần phí. Bảng nháp ghi F=500, J0 có chứng từ, không có phiếu xác nhận F. | DT-D-04 U · F_MISSING | DT-D-04 U · F_MISSING | PASS |
| D59.a | cặp I1/P1 tại t0 | I1 paid suốt kỳ. P1 pending hiệu lực 09:00–trước 10:00, settled từ 10:00. Hai phiếu cùng lần trả, B xác nhận khác nghĩa tại T=09:30, hai mốc thanh toán đều 09:00. | DT-D-03 X · S_DIFF | DT-D-03 X · S_DIFF | PASS |
| D59.b | cặp I1/P1 tại t1 | Cùng hai phiên bản D59.a và phạm vi, T=10:15. Phiếu P xác nhận settled là thanh toán thành công. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D60.a | nhóm I1/P1/P2 tại lần 1 | I1 và P1/P2 cùng R, danh tính hai dòng P chưa được liên hệ. Các dòng P có mã ghi nhận nguồn khác nhau theo hồ sơ đang có, chưa có dấu hiệu lặp độc lập ngoài việc cùng R. | DT-D-04 U · M_MULTI | DT-D-04 U · M_MULTI | PASS |
| D60.b | cặp I1/P gốc tại lần 2 | Bổ sung phiếu L chứng minh P1/P2 là hai lần xuất nguyên vẹn của một dòng gốc P/7, hai mã ở lần 1 là ký hiệu lần xuất. Các chiều còn lại như mặc định. | DT-D-06 S · — | DT-D-06 S · — | PASS |
| D61 | cặp I1/P1 | I1 cancelled, P1 failed. Hai raw có nghĩa và hiệu lực tại T. Phiếu riêng của hai nguồn thiếu quy ước xác định hủy dẫn tới thất bại có được coi là cùng kết cục nghiệp vụ. Không có B, cũng không có quy tắc đặc thù hay ngoại lệ độc lập. | DT-D-01 U · MODEL_GAP | DT-D-01 U · MODEL_GAP | PASS |
| D62 | Nhóm 1:2 · L/D62, P/7 | P/7 và P2 khác raw tiền, L chỉ chứng minh nguồn gốc. | DT-D-04 U · M_MULTI, DUP_CHANGED | DT-D-04 U · M_MULTI, DUP_CHANGED | PASS |

### E · KPI và Business Summary

| ID | Quy tắc và chỉ tiêu | Tập/nguồn giả lập | Quan sát khi tính lại | Kỳ vọng | AI |
| --- | --- | --- | --- | --- | --- |
| E01 | KPI 01 · BR-E 01 | Mười đơn vị mẫu W: S1–4,F1–2,X1,U1,Q1,O1 | 4 ; 2 ; 1 ; 2 ; 1 ; 10 · đếm S,F,X,Uᵢ+Uq,O; tổng | 4,2,1,2,1; 10 | PASS |
| E02 | KPI 02/03 · BR-E 02 | Hai đơn vị S1,S2 trong I | 100 ; 100 · A=B=2/2 | 100%,100% | PASS |
| E03 | KPI 02/03/04 · BR-E 02 | S1 và F1 trong I | 50 ; 100 ; 100 · A=1/2; B=C=2/2 | 50%,100%,100% | PASS |
| E04 | KPI 02/03/04/05/06 · BR-E 02 | W như E01 | 50 ; 75 ; 85,71 ; 12,5 ; 12,5 · 4/8; 6/8; 6/7; 1/8; 1/8 | 50,00%;75,00%;85,71%;12,50%;12,50% | PASS |
| E05 | KPI 05/07 · BR-E 03 | X1 có S_DIFF,A_DIFF,T_OUT đều được xác nhận như D31 | 1 ; 1 ; 2 ; 3 · đếm đơn vị, primary, additional, mã | 1,1,2,3 | PASS |
| E06 | KPI 05/06/07 · BR-E 02/03 | U1 trong I có F_MISSING; X1 có T_OUT | 50 ; 50 ; 2 · X/I; Uᵢ/I; số đơn vị cần rà | 50%,50%,2 | PASS |
| E07 | KPI 01/03/13 · BR-E 01 | S1 và O1 với phiếu xác nhận tổng lô như D38 | 2 ; 1 ; 1 ; 100 · NΩ,NI,O và B | 2,1,1,100% | PASS |
| E08 | KPI 01/06 · BR-E 01 | U1 trong I; Q1 có A_VALUE chưa rõ phạm vi; S1 trong I | 50 ; 1 ; 66,67 · Uᵢ/I; Uq; (Uᵢ+Uq)/NΩ | 50%,1,66,67% | PASS |
| E09 | KPI 02/03/04/05/06 · BR-E 02/07 | Q1 và O1, có dữ liệu kỳ | 2 ; — · NΩ=2; S/NI=0/0 | 2; không thể tính | PASS |
| E10 | KPI 02/03/05 · BR-E 02/07 | X1 là đơn vị duy nhất trong I | 0 ; 100 · B=0/1; X/I=1/1 | 0,00%;100,00% | PASS |
| E11 | KPI 01/03/13 · BR-E 01/07 | Hai nguồn xác nhận kỳ C rỗng | 0 ; — · đếm Ω; B=0/0 | 0; không thể tính | PASS |
| E12 | KPI 01/08 · BR-E 01/04 | D49: I1a/b/c đều 100000 cùng gốc; P1=100000 cùng gross | 1 ; 1 ; 100000 · cặp; đơn vị; tổng I xác minh | 1,1,100000 | PASS |
| E13 | KPI 01/08 · BR-E 01/04 | D20: I1/I2 cùng 100000 có chứng từ ghi thừa; đối tác P1 | 1 ; 200000 ; — · số nhóm X; tổng I quan sát; tổng I nghiệp vụ | 1;200000;chưa xác định | PASS |
| E14 | KPI 01 · BR-E 01 | D16 I1:P1/P2 và nhóm R2 độc lập I2/I3:P3/P4 | 7 ; 2 ; — · ứng viên=3+4; đơn vị=1+1 | 7,2; số giao dịch thực chưa xác định | PASS |
| E15 | KPI 01 · BR-E 01 | D48: cặp I1/P1 và I2 thiếu R, bản danh sách nháp lặp I1 | 3 ; 0 ; 2 · hợp=3, giao=0, đơn vị=2 | 3,0,2 | PASS |
| E16 | KPI 07 · BR-E 03 | D57 nhóm G có A_VALUE tại P/7,P/8; primary M_MULTI | 1 ; 2 · A(A_VALUE); V(A_VALUE) | 1,2 | PASS |
| E17 | KPI 07 · BR-E 03 | D50 X1 có S_DIFF,A_DIFF,T_OUT | 3 ; 1 ; 1 · tổng A(c); hợp đơn vị; primary S_DIFF | 3,1,1 | PASS |
| E18 | KPI 05/07 · BR-E 03 | D28 X1 có E_CONFLICT (phiếu phí), T_OUT độc lập | 1 ; 1 ; 1 · P(E_CONFLICT); A(T_OUT); số X do Timing | 1,1,1 | PASS |
| E19 | KPI 09 · BR-E 04 | Cặp a:105000/100000; b:95000/100000; cùng gross VND | 0 · ΣΔ=(+5000)+(−5000) | 0 VND | PASS |
| E20 | KPI 09 · BR-E 04 | Hai cặp E19 | 10000 ; 2 · Σd=5000+5000; số cặp lệch | 10000 VND;2 | PASS |
| E21 | KPI 08/10/11 · BR-E 04 | a có G=100000, N=98000, phiếu phí=2000 và J=0 xác nhận | 100000 ; 98000 ; 0 · G và N báo riêng; r=100000−2000−98000 | 100000;98000;0 VND | PASS |
| E22 | KPI 10/11 · BR-E 04 | a G=100000,N=98500; phiếu F=2000,J=+500 | 98500 ; 0 · Expected_net=100000−2000+500; r=Expected_net−98500 | 98500;0 VND | PASS |
| E23 | KPI 10 · BR-E 04 | F1 và F2 đều chứng minh phí 2000 của cùng khoản a/k1 | 2000 ; 2 · ΣFee=2000×1; vị trí chứng từ | 2000 VND;2 | PASS |
| E24 | KPI 10/11/13 · BR-E 04/07 | B26: phiếu 5000 và 3000 cho cùng khoản chưa phân xử, J=+500 có phiếu riêng trong biến thể | 0 ; 500 ; 1 · đếm phí đủ; ΣJ; số cặp thiếu r | 0;500 VND;1 | PASS |
| E25 | KPI 11/13 · BR-E 04/07 | D58: G=100000,N=99500,F=500 chỉ ghi nháp, J0 có chứng từ | 0 ; 1 ; — · n_đủ/n_thiếu; Σr | 0/1;chưa xác định | PASS |
| E26 | KPI 08/09/13 · BR-E 04/07 | I1 raw 10O000, P1 100000, cặp liên kết hợp lệ | 0 ; 1 ; — · n_đủ/n_thiếu cho Δ; ΣΔ | 0/1; tiền chưa xác định vì raw không hợp lệ | PASS |
| E27 | KPI 08/09 · BR-E 04/07 | I1=0, P1=0 VND cùng gross, có phiếu M xác nhận cả hai raw hợp lệ | 1 ; 0 · n_đủ; Δ=0−0 | 1;0 VND | PASS |
| E28 | KPI 08/09/13 · BR-E 04 | a: I=100 USD, P=100 VND; b: 100000 gross/100000 net chưa có M xác nhận cơ sở so trực tiếp | 0 ; 0 ; 2 ; — · đủ/thiếu trong miền/ngoài miền; ΣΔ | 0/0/2; không áp dụng cho hai cặp, tổng tập rỗng chưa có căn cứ ghi 0 VND | PASS |
| E29 | KPI 12/01 · BR-E 05/06 | a: I 02/12 23:59:59, P 03/12 00:00:01 +07; cặp đủ | 2 ; 1 · Δt=+2; trong ngưỡng | 2 giây;1 | PASS |
| E30 | KPI 12/01 · BR-E 05/06 | D29: I 30/11 23:59:59; P 01/12 00:00:01 +07; scope C tháng 12 | 11 ; 12 ; 12 ; 2 · tháng ngày I; tháng ngày P; kỳ C; d_t | 11,12,12;2 giây | PASS |
| E31 | KPI 01/12 · BR-E 01/05/06 | i1 đơn lẻ I ngày 30/11, scope C tháng 12; thiếu P | 1 ; 0 ; 11 ; — ; 12 · đơn vị; số cặp Timing; tháng ngày I / ngày P / kỳ C | 1;0;11/chưa rõ/12 | PASS |
| E32 | KPI 01/12 · BR-E 01/05/06 | p1 đơn lẻ P ngày 01/12, scope C tháng 12; thiếu I | 1 ; 0 ; — ; 12 ; 12 · đơn vị; số cặp Timing; tháng ngày I / ngày P / kỳ C | 1;0;chưa rõ/12/12 | PASS |
| E33 | KPI 01/13 · BR-E 06/07 | Một nhóm g thiếu ngày chứng minh và thiếu kỳ scope | 0 ; 1 · đếm tháng 12 đóng góp bởi g; số chưa phân kỳ | 0;1 | PASS |
| E34 | KPI 01/03 · BR-E 06 | D59: u tại t0=X, cùng u tại t1=S theo chứng cứ tại hai mốc | 0 ; 100 · B(t0)=0/1; B(t1)=1/1 | 0%;100% | PASS |
| E35 | KPI 01/03 · BR-E 01/06 | D60.a nhóm 1:2 mở tại t0; D60.b có L + bằng chứng nguyên vẹn tạo cặp sạch tại t1 | 1 ; 1 ; 1 ; 1 · số đơn vị từng lần; Uᵢ trước; S sau | 1,1;1,1 | PASS |
| E36 | KPI 01/03 · BR-E 06 | E35: báo cáo chốt trước L, sau đó lập bản cập nhật cùng phạm vi | 1 ; 1 ; 100 · NΩ cho bản chốt/cập nhật; B cập nhật | 1/1;100% | PASS |
| E37 | KPI 02/03/13 · BR-E 02/07 | S1,S2,U1 trong I Biến thể bổ sung CHG-020: trong I có 1 S, 1 X, 1 Uᵢ. | 66,67 · 100×2/3 hiển thị 2 số thập phân; biến thể: B+X/I+Uᵢ/I tính trên (1+1+1)/3 | 66,67%; 100% trước làm tròn, 33,33% × 3 hiển thị tổng 99,99% | PASS |
| E38 | KPI 09/12/13 · BR-E 04/05/07 | 3 cặp: a Δ=+5 và Δt=+60s; b Δ=−5 thiếu mốc P; c thiếu tiền I và Δt=−60s | 0 ; 10 ; 2 ; 3 ; 0 ; 60 ; 60 · ΣΔ/Σd; H/L; TB có dấu/TB độ lớn/max | 0/10 VND;2/3;0/60/60 giây | PASS |
| E39 | KPI 05/07 · BR-E 02/03 | X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING | 4 ; 2 ; 1 · ΣA(c) ở tập rà; số đơn vị rà; số X | 4,2,1 | PASS |
| E40 | KPI 01–07/09–13 · BR-E 01–07 | W như E01 ở snapshot v1. X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING; Q1 có A_VALUE. Kiểm lại hội viên và lý do từ phiếu chi tiết. S1–4 cùng gross 100000/100000; F1–2 có G=100000, phí=1000, J0, N=99000 đủ phiếu; X1 cùng gross 100005/100000 và Δt=172801s, hai status khác nghĩa; U1 G=100000,N=99500 thiếu phiếu phí. Cả tám cặp có mốc cùng sự kiện, ngoài X1 đều lệch 0s. | 10 ; 75 ; 12,5 ; 12,5 ; 5 ; 5 ; 5 ; 0 ; 2 ; 1 ; 7 ; 1 · NΩ; B; X/I; Uᵢ/I; ΣA(c) ở tập rà; ΣΔ/Σd; Σr (đủ/thiếu); Timing trong/ngoài; đối chiếu độc lập tất cả tỷ lệ, tổng phí/J/r và Timing trong bảng E40 ngay dưới. | 10;75%;12,5%;12,5%;5;5/5 VND;0 VND (2/1);7/1; Fee=2000, J=0, Σabs(r)=0 VND trên phần xác nhận. Xem từng mẫu và thành viên. | PASS |
| E41 | KPI 10/11/13 · BR-E 04 | a: G=100000,N=97000,F=2000,J0; b: G=100000,N=101000,F=J=0. Đủ phiếu và mô hình cả hai. | 1000 ; -1000 ; 0 ; 2000 ; 2 ; 0 · r(a),r(b); Σr; Σabs(r); đủ/thiếu | 1000,−1000;0;2000 VND;2/0 | PASS |
| E42 | KPI 12/13 · BR-E 05 | a Δt=−172800s, b=+172801s, c thiếu timezone, g là nhóm chưa ghép | 1 ; 1 ; 1 ; 0,5 ; 172800,5 ; 172801 · trong/ngoài/thiếu; TB có dấu, TB độ lớn, max d_t | 1/1/1;0,5/172800,5/172801 giây | PASS |
| E43 | KPI 01/03/13 · BR-E 06/07 | Kỳ C có phiếu tiếp nhận I, chưa nhận P; chưa xác minh tập đánh giá hoàn chỉnh. | 1 ; 2 ; — · nguồn đã nhận/dự kiến; B toàn kỳ; số liệu tạm có thể công bố | 1/2;chưa đủ dữ liệu; chỉ công bố đã nhận 1 nguồn trong phạm vi tạm | PASS |
| E44 | KPI 01/03/13 · BR-E 01/06 | Cùng kỳ C, cùng T: báo cáo a={S1,X1}, b={X1,U1}. Hai phiếu xác nhận X1 là cùng đơn vị/cùng kết quả. Biến thể: chưa xác minh X1 hay hai phiên bản không tương thích. | 3 ; 33,33 ; — · N hợp, B; biến thể N hợp | 3; 1/3=33,33%; chưa xác định | PASS |
| E45 | KPI 08/13 · BR-E 04/07 | D62: P/7 ở P1=100000, P2=100001 VND; tại T chưa có phiếu chọn giá trị có hiệu lực. | 2 ; 1 ; 0 ; — · số lần, gốc, số tiền đủ; tổng gốc có hiệu lực | 2;1;0;chưa xác định | PASS |
| E46 | KPI 09/11/13 · BR-E 04/07 | Hai biến thể tách biệt. a: chỉ một nhóm chưa ghép. b: hai cặp trực tiếp gross VND, mỗi cặp thiếu một giá trị nguồn. | 0 ; 0 ; 1 ; — ; 0 ; 2 ; 0 ; 0 ; — · đủ/thiếu/ngoài, coverage, tổng Δ theo từng biến thể | a: 0/0/1, —, không áp dụng; b: 0/2/0, 0,00%, chưa xác định | PASS |
| E47 | KPI 12/13 · BR-E 05/07 | a: chỉ có một đơn vị đơn lẻ. b: hai cặp liên kết đều thiếu mốc P, không có đối tượng khác. | 0 ; 0 ; 0 ; — ; 0 ; 0 ; 2 ; 0 ; — ; — ; — · trong/ngoài/thiếu, coverage; TB có dấu, TB độ lớn, max | a: 0/0/0, —; b: 0/0/2, 0,00%; cả hai không tính được cả hai TB và max | PASS |
| E48 | KPI 10/13 · BR-E 04/07 | Hai cặp a,b thuộc cùng phạm vi có hai khoản phí khác nhau, mỗi phiếu xác nhận 0 VND, cùng chiều. Biến thể mất cả hai phiếu. | 2 ; 0 ; 0 ; 100 ; 0 ; 2 ; — ; 0 · đủ/thiếu; ΣFee, coverage ở từng biến thể | 2/0;0 VND;100,00% và 0/2;chưa xác định;0,00% | PASS |
| E49 | KPI 05/07 · BR-E 02/03 | x: X, primary S_DIFF, thêm A_DIFF và T_OUT. u: Uᵢ, primary F_MISSING; cùng phiếu dòng u/7 được dẫn hai lần. q: Uq chưa có reason độc lập, basis là phạm vi chưa rõ. o ngoài phạm vi. | 1 ; 1 ; 0 ; 3 ; 3 ; 2 ; 1 ; 4 ; 1 · mỗi tập: đơn vị, ΣP, thiếu primary, ΣA; V(F_MISSING) ở Review | 1/1/0/3; 3/2/1/4; 1 vị trí | PASS |
| E50 | E-04/07 · KPI-09/13 | B09, chuỗi số bằng nhau, M chưa xác định cơ sở | 0 đủ/1 thiếu/0 ngoài, 0%, ΣΔ và Σd chưa xác định | Thiếu căn cứ, còn trong mẫu | PASS |
| E51 | D-02/04, E-03 · KPI-07 | x và u thiếu primary ở bản nhận, q không có mã, u/7 lặp, u/8 bổ sung | Confirmed và Review trước 1/3 đơn vị và 1/3 thiếu chính, sau 0/1 thiếu. Review ΣA=5 | Tách lỗi nguồn chi tiết và thiếu mã hợp lệ | PASS |

## Findings, giới hạn và cổng nghiệm thu

| ID | Phát hiện | Phạm vi ảnh hưởng | Xử lý, mức chặn và thẩm quyền |
| --- | --- | --- | --- |
| FIND-F-01 | E28 đổi phân loại trong lịch sử, raw giống từng ký tự | DEC-003/007, B-01/E-04/07, DT04, KPI09/13, E28/50, TB | Đã đối chiếu. Hai ngoài miền khác trường hợp thiếu cơ sở. Không cần quyết định mới. |
| FIND-F-02 | E49 có q chưa rõ phạm vi và không có mã đủ điều kiện. E51 phân biệt lỗi thiếu primary có thể tính được | DEC-010/007, D-02/04/E-03, DT01/03/04, KPI07, E49/51, EB | Đã đối chiếu. Nếu nguồn thực thiếu primary dù có mã, giữ quần thể và rà chi tiết trước khi công bố phân bố đầy đủ. |
| FIND-F-03 | Các bản UAT cũ và đề xuất trước phê duyệt vẫn ghi PENDING/DRAFT hoặc kết quả ở mốc cũ | DEC-002–007/010, A–E, DT/KPI, các ca hồi quy, RETB | Phân biệt theo mốc CHG và phạm vi quyết định. Giữ bằng chứng từng ca và nghiệm thu cấp task riêng. |
| FIND-F-04 | Chưa có quyết định HUMAN cho F và cho Phase 2 | P2-AC-06, mọi đầu ra | Cổng PO bắt buộc để nghiệm thu/đóng Phase. Không chặn việc trình hồ sơ F. |

Độ phủ giới hạn ở hai nguồn và chứng từ giả lập, các lớp có/thiếu/mâu thuẫn bằng chứng, biên tiền/giờ, phân hoạch, phạm vi và phiên bản đã mô tả. W cung cấp dữ liệu chi tiết cho phần tổng hợp nhưng không cung cấp toàn bộ raw trạng thái và chứng từ vật lý từng dòng. F25 xác minh các tổng từ chi tiết W; F01–22 kiểm đường từ raw đến outcome theo fixture riêng. Chất lượng nguồn thật, chính sách Pilot, UAT do người sử dụng thực hiện và nghiệm thu Phase 2 chưa được xác minh. [Handoff và các điều kiện chặn cục bộ](phase_2_business_to_data_handoff.md).

## Bảng kiểm P2-AC-01–07

| ID | Nguyên văn PLAN | Cách kiểm | Bằng chứng cần | Bằng chứng thực tế | AI Verification | Reviewer | HUMAN | Finding mở | Điều kiện đóng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P2-AC-01 | Ma trận bao phủ hai vai trò, hai nguồn và bốn đầu ra. Mỗi đầu ra có nhu cầu người dùng và ít nhất một ca UAT. | Lần hai chiều theo vai trò | 20 REQ, I/P, bốn đầu ra và UAT | RTM A-01–E-04, F08/F20/F25 và ma trận đầu ra | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Không có khoảng trống demo | PO lần một kết quả, một phiếu và một số tổng |
| P2-AC-02 | DEC-002–007 đều có kết quả xử lý rõ. Mỗi BR dùng để triển khai có đủ 13 trường và bằng chứng quyết định PO đúng phạm vi. Phần để sau có quyết định cùng ảnh hưởng đến bàn giao. | Kiểm trường và thẩm quyền | 26 BR, 13 trường, quyết định và bằng chứng | Bảng BR, Decision Log và CHG-011/013–015/018/020. DEC-008/009 tách riêng | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Câu hỏi thực địa ghi ở handoff | PO xác nhận đúng phạm vi từng quyết định |
| P2-AC-03 | BA/PO tái hiện được ví dụ đầu vào, kết quả kỳ vọng và cách nhận biết ngoại lệ của từng BR. Bảng quyết định giải thích được ca thiếu một phía, thiếu chứng từ, biên và nhiều dấu hiệu thuộc phạm vi đã duyệt. | Tái chạy theo nguồn và nhánh | Dữ kiện, kỳ vọng, biên và nhiều dấu hiệu | Hồi quy A–E, F03/06/08/09/15/16/20, ma trận D và bảy bước | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Độ phủ theo lớp, chưa thử dữ liệu thật | PO tự tái hiện ca đã chọn |
| P2-AC-04 | Từ kết quả hoặc ngoại lệ, truy được từng ghi nhận nguồn hiện có, phía thiếu và BR áp dụng. Ví dụ bảo toàn mã dạng chuỗi, giá trị VND chính xác và ngữ nghĩa thời gian theo quy ước `Asia/Ho_Chi_Minh`. | Truy ngược và so raw | Vị trí I/P hoặc phía thiếu, chuỗi, VND, thời gian | A13, B23–25, C15–16, D60/62, F08/11/18/19 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | H/L/M của từng ca chỉ hiệu lực trong demo | PO đối chiếu raw với kết quả |
| P2-AC-05 | BA/PO tính lại từng KPI đã chọn từ chi tiết, khớp kỳ vọng và giải thích từng khoản tính vào hoặc loại ra. | Tính lại từ thành viên | 13 KPI, tử/mẫu, tập tiền/giờ và phần loại | E01–51, W/E40 và F21–25, ΣΔ=5, r=0 trên 2/3, Timing 8/8 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Điểm giữa khi làm tròn còn mở, W không phụ thuộc | PO tính lại W từ 10 thành viên |
| P2-AC-06 | Báo cáo F đối chiếu từng AC với bằng chứng thực tế và nêu phần chưa kiểm chứng. PO ghi kết quả HUMAN UAT và quyết định nghiệm thu hoặc làm lại. | Đối chiếu từng AC và hai quyết định HUMAN | Báo cáo bảy AC, giới hạn, phiếu F và phiếu Phase | Bảng này và hai phiếu HUMAN UAT. AI đã lập báo cáo, PO chưa ghi kết quả F/Phase | NOT_VERIFIED toàn tiêu chí · phần báo cáo AI đạt | Chờ ChatGPT Reviewer | PENDING | Phần HUMAN chưa thể kiểm chứng | PO ghi hai quyết định riêng, điều kiện hoặc yêu cầu làm lại |
| P2-AC-07 | **Business-to-Data Handoff.** Với từng BR dự kiến bàn giao, F kiểm tra đặc tả và ma trận có đủ căn cứ để xác định yêu cầu dữ liệu, thông tin cần từ từng nguồn, ý nghĩa nghiệp vụ, quy tắc chất lượng và yêu cầu truy vết về từng ghi nhận nguồn. Mỗi nội dung có căn cứ hoặc được ghi rõ là vấn đề mở. | Lần từng BR sang yêu cầu dữ liệu và nguồn | 26 đường BR→BDR, grain, chất lượng, truy vết và OQ | Bảng BR, BDR-01–18, DQ-01–11, bốn đầu ra, OQ-F-01–13 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Phần chặn cục bộ ghi tại từng OQ | Reviewer và PO kiểm handoff trước khi giao Phase 3 |

**Cổng tại CHG-021:** TASK-002F READY FOR UAT. Reviewer và PO xem [ca tích hợp F và hai phiếu quyết định](phase_2_business_uat.md). Phase 2 IN_PROGRESS, Phase 3 NOT_STARTED.

## Nghiệm thu cuối Phase 2 · CHG-022

ChatGPT Reviewer đã đọc Validation Report, Handoff và Business UAT từ bản local. REV-F-01 đạt RTM 20 REQ, REV-F-02 đạt sau khi đồng bộ BR–BDR, REV-F-03 đạt về 13 OQ, REV-F-04 đạt trong phạm vi trên giấy, REV-F-05 đạt phần hồ sơ. PO đã cung cấp quyết định HUMAN UAT. REV-F-06 được PO duyệt thực hiện và đã đạt các điều kiện trong mục 4.7 của chỉ dẫn đóng giai đoạn. E28/E50 và E49/E51 đã được Reviewer xác nhận.

**Kiểm tra tại phiên 10/12.** Kiểm tập ID liên tục A17/B26/C25/D62/E51/F25 và kết quả được ghi ở CHG-021: 206 ID phân biệt, 206 AI PASS. Phiên đóng kiểm tra tính toàn vẹn của toàn bộ ID, đối chiếu lại các ca sau với dữ kiện, kết quả và đường truy BDR, kiểm 20 REQ, 26 thẻ BR, 18 dòng BDR, 11 DQ và bốn đầu ra. Bảng 181 ca hồi quy và 25 ca F trước đó ghi lịch sử kiểm chứng nghiệp vụ trên giấy. Các ca F dùng chứng từ riêng. F25 tái lập từ W và không chứng minh trọn luồng raw-to-summary trên một bộ raw hoàn chỉnh. PO chấp nhận giới hạn này. Kiểm thử hệ thống đầu cuối thuộc các giai đoạn triển khai sau.

| Ca kiểm lại | Đối chiếu kết quả với dữ kiện gốc | BDR đã lần theo | AI ngày 10/12 |
| --- | --- | --- | --- |
| F06 | E_CONFLICT chính, thêm T_OUT. Basis là Timing. X=1, r thiếu 1. | 06/08/13/14/15 | PASS |
| F08 | M_NO_P. I=1, Uᵢ=1. Ghi rõ phía thiếu, kỳ và phạm vi đã rà. | 01/03/10/11 | PASS |
| F10 | Không reason. Nᵢ=1, S=1. Giữ G/7, hai lần xuất và L8. | 01/02/11/12/15 | PASS |
| F11 | M_MULTI chính, DUP_CHANGED bổ sung. Uᵢ=1, tổng đại diện của P/7 chưa xác định. | 02/11/12/13 | PASS |
| F12 | M_MULTI chính, DUP_TRUE và E_CONFLICT bổ sung. Basis là X10. Một X, giữ hai gốc. | 04/12/15/16 | PASS |
| F13 | M_MULTI, Uᵢ=1. Không giảm hai ứng viên I. | 03/04/11/12 | PASS |
| F14 | a: M_REF, Uᵢ=1. b: M_KEY từng dòng, Uᵢ=2. Giữ dấu hỏi về hệ mã và mã gốc. | 03/11/16 | PASS |
| F15 | A_BASIS rồi F_MISSING. Δ đủ/thiếu/ngoài 0/1/1, r 0/1 trên tập cần cầu nối. | 05/06/13/18 | PASS |
| F19 | M_MULTI tại T0, không reason T1. B=0/1 rồi 1/1. N mỗi bản 1. | 02/12/14/17 | PASS |
| F20 | M_MULTI chính, A_VALUE bổ sung. Uᵢ=1, A(A_VALUE)=1, V(A_VALUE)=2. | 14/15/16/18 | PASS |
| F25 | ΣΔ=5, Σd=5, phí=2000, J=0 trên phần xác nhận, r=0 trên 2/3, Timing 8/8. Review X1/U1/Q1. | 05/06/08/15/17/18 | PASS |

| ID | Nguyên văn PLAN | Bằng chứng nghiệm thu | Kết quả PO · 10/12/2026 |
| --- | --- | --- | --- |
| P2-AC-01 | Ma trận bao phủ hai vai trò, hai nguồn và bốn đầu ra. Mỗi đầu ra có nhu cầu người dùng và ít nhất một ca UAT. | RTM REQ-A-01–E-04, hai vai trò, I/P, bốn đầu ra và F08/20/25. | ACCEPTED |
| P2-AC-02 | DEC-002–007 đều có kết quả xử lý rõ. Mỗi BR dùng để triển khai có đủ 13 trường và bằng chứng quyết định PO đúng phạm vi. Phần để sau có quyết định cùng ảnh hưởng đến bàn giao. | 26 BR × 13 trường có căn cứ PO. DEC-002–007 và DEC-010 APPROVED, DEC-008/009 còn PROPOSED. | ACCEPTED |
| P2-AC-03 | BA/PO tái hiện được ví dụ đầu vào, kết quả kỳ vọng và cách nhận biết ngoại lệ của từng BR. Bảng quyết định giải thích được ca thiếu một phía, thiếu chứng từ, biên và nhiều dấu hiệu thuộc phạm vi đã duyệt. | Tái hiện trên giấy A–F tại CHG-021, đối chứng 11 ca liên quan tại CHG-022, gồm các nhánh thiếu, biên và nhiều dấu hiệu. | ACCEPTED |
| P2-AC-04 | Từ kết quả hoặc ngoại lệ, truy được từng ghi nhận nguồn hiện có, phía thiếu và BR áp dụng. Ví dụ bảo toàn mã dạng chuỗi, giá trị VND chính xác và ngữ nghĩa thời gian theo quy ước `Asia/Ho_Chi_Minh`. | A13, B23–25, C15–16, F08/10/11/19: giữ raw, phía thiếu, chuỗi có số 0 đầu, VND và mốc nguồn. | ACCEPTED |
| P2-AC-05 | BA/PO tính lại từng KPI đã chọn từ chi tiết, khớp kỳ vọng và giải thích từng khoản tính vào hoặc loại ra. | 13 nhóm KPI, W/E40 và F25: B=6/8, ΣΔ=+5, Σr=0 trên 2/3, Timing 8/8. | ACCEPTED |
| P2-AC-06 | Báo cáo F đối chiếu từng AC với bằng chứng thực tế và nêu phần chưa kiểm chứng. PO ghi kết quả HUMAN UAT và quyết định nghiệm thu hoặc làm lại. | Báo cáo F, giới hạn AI và hai quyết định riêng của PO ngày 10/12/2026 trong hồ sơ HUMAN UAT. | ACCEPTED |
| P2-AC-07 | **Business-to-Data Handoff.** Với từng BR dự kiến bàn giao, F kiểm tra đặc tả và ma trận có đủ căn cứ để xác định yêu cầu dữ liệu, thông tin cần từ từng nguồn, ý nghĩa nghiệp vụ, quy tắc chất lượng và yêu cầu truy vết về từng ghi nhận nguồn. Mỗi nội dung có căn cứ hoặc được ghi rõ là vấn đề mở. | REV-F-06 và REV-P2-04: 26 BR ↔ 18 BDR, 77 T + 2 G, 11 DQ, bốn đầu ra và 13 OQ OPEN có chủ xử lý/điều kiện. | ACCEPTED |

FIND-F-04 đã đủ hai bằng chứng PO. OQ-F-01–13 vẫn OPEN với PO APPROVED CARRY-FORWARD theo điều kiện trong Handoff. Phase 2 DONE, Phase 3 NOT_STARTED. [Quyết định PO](phase_2_business_uat.md#nghiem-thu-phase-2) · [Quản trị](../project-management/change_log.md).
