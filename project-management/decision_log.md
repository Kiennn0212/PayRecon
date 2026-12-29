# Sổ quyết định PayRecon

**TASK-000B đã được PO nghiệm thu ngày 22/11/2026.** Tại mục 1 của chỉ dẫn «TASK-000B — ACCEPTANCE / TASK-000C — PLANNING», PO chấp nhận sổ này làm hồ sơ theo dõi. Tại thời điểm đó, DEC-001 đến DEC-009 đều ở trạng thái `PROPOSED`, bao gồm việc lựa chọn phạm vi demo 8 tuần hoặc pilot trong lộ trình 16 tuần.

## Tài liệu tham khảo

- **KH8** là `PayRecon_Implementation_Plan_2026.docx`, kế hoạch 8 tuần cho bản demo đối soát giao dịch nội bộ với dữ liệu đối tác.
- **ĐH16** là `PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx`, báo cáo định hướng sản phẩm với lộ trình 16 tuần cho đối soát đơn hàng và sao kê, gồm discovery, MVP và pilot.

## Trạng thái các quyết định

| ID | Câu hỏi cần quyết định | Phương án hoặc điểm BA/PO cần xác minh | Căn cứ tham khảo | Phạm vi ảnh hưởng | Trạng thái | Người duyệt | Ngày duyệt | Bằng chứng quyết định của PO |
|---|---|---|---|---|---|---|---|---|
| DEC-001 | Đầu ra ưu tiên là demo hay pilot? | A — Demo MVP theo KH8. | TASK-001A, TASK-001B và KH8 | Phạm vi và nghiệm thu demo, chi tiết bên dưới | APPROVED | PO | 08/12/2026 | [Quyết định của PO](#dec-001) |
| DEC-002 | Khi nào dùng được khóa chung và quan hệ 1:1? | Ghép 1:1 có kiểm soát theo reference_id nguyên văn trên tập ứng viên đã xác định theo DEC-006. | KH8 §1.3, §7.1–7.2 · ĐH16 §6.2–6.4 | Hợp đồng dữ liệu, khóa ghép, ngoại lệ và UAT | APPROVED | Product Owner | 09/12/2026 | [Quyết định PO](#dec-002) |
| DEC-003 | Số tiền nào có thể so sánh giữa hai nguồn? | Exact Amount Matching, Amount Tolerance = 0 VND. BR-B-01–03. | KH8 §7.1–7.2, §11 · ĐH16 §6.2–6.4, §8.4, phụ lục A | Chuẩn hóa số tiền, kiểm tra chênh lệch và tổng theo tiền tệ | APPROVED | Product Owner | 09/12/2026 | [Quyết định PO](#dec-003) |
| DEC-004 | Khi nào có đủ chứng từ để giải thích phí và điều chỉnh? | Phí và điều chỉnh cấp giao dịch theo chứng từ và mô hình thu đã xác nhận. BR-B-04–05. | KH8 §7.1, §11–12 · ĐH16 §4.2, §6.3–6.4 (BR-03, BR-04), §7 (FR-14) | Đối soát settlement, phân bổ phí, hoàn tiền và truy vết chứng từ | APPROVED | Product Owner | 09/12/2026 | [Quyết định PO](#dec-004) |
| DEC-005 | So sánh hai mốc thời gian nào và khi nào báo lệch? | Phương án B · cửa sổ đối xứng 48 giờ liên tục giữa hai mốc thanh toán cùng sự kiện. | KH8 §7.1–7.3 · ĐH16 §6.3–6.5 (BR-05, BR-07), phụ lục A | Nhãn lệch thời gian, khoản chờ tiền về và kỳ báo cáo | APPROVED | Product Owner | 09/12/2026 | [Quyết định PO](#dec-005) |
| DEC-006 | Thế nào là trùng và xử lý theo cấp nào? | Giữ mọi ghi nhận nguồn, phân loại theo bằng chứng. Chỉ nhập lại nguyên vẹn có đủ căn cứ mới cho phép tính chung ứng viên Matching. | KH8 §7.1–7.3, §10.1 · ĐH16 §5.2, §6.3–6.5, phụ lục B (UAT-03) | Nhập liệu, đối soát, số tiền và số lượng giao dịch | APPROVED | Product Owner | 09/12/2026 | [Quyết định PO](#dec-006) |
| DEC-007 | Đo KPI và lập Business Summary của Demo MVP thế nào? | Đơn vị DEC-010, ba KPI chính trên Nᵢ, 13 nhóm, kỳ đối soát C và một phiên bản tại T. | KH8 §7–8, Phase 1, DEC-001–006/010 | KPI Dictionary, Summary, BR-E-01–07, UAT-E01–49 | APPROVED | Product Owner | 09/12/2026 | [Chỉ dẫn PO và nội dung đã duyệt](#dec-007) |
| DEC-008 | Cây thư mục nào phù hợp với đầu ra đã chọn? | R1 — giữ cấu trúc repository hiện hành, bổ sung theo tiến độ. | KH8 §4–4.1, §5, §13 · ĐH16 §10.2, §16.3 | Vị trí tài liệu, mẫu dữ liệu và mã nguồn cho các task sau | APPROVED | Product Owner | 15/12/2026 | [Chỉ dẫn PO sau A.1 Final Review PASS](#dec-008) |
| DEC-009 | Công nghệ nào cần cho đầu ra đầu tiên và công nghệ nào để sau? | S2 — Python + SQLite + Streamlit cho Demo MVP local, CLI dùng chung engine. | KH8 §1.3, §3, §6, §12 · ĐH16 §8.1–8.2, §11.2 | Kiến trúc, phụ thuộc, môi trường và kiểm thử | APPROVED | Product Owner | 15/12/2026 | [Chỉ dẫn PO sau A.1 Final Review PASS](#dec-009) |
| DEC-010 | Phân loại kết quả, nhiều dấu hiệu và căn cứ rà soát như thế nào? | Một outcome có basis và mọi reason trên một đơn vị theo bảng quyết định của Demo MVP. | KH8 §7, Phase 1, DEC-001–006, TASK-002D | Results, Exception List, Traceability và Business Summary | APPROVED | Product Owner | 09/12/2026 | [Chỉ dẫn PO và phạm vi](#dec-010) |

## DEC-001

**APPROVED · PO · 08/12/2026 · A — Demo MVP theo KH8.** Căn cứ gồm TASK-001A, TASK-001B, KH8, mục tiêu năng lực và portfolio BA/DA, khả năng chủ động dữ liệu giả lập, kiểm thử và nghiệm thu độc lập.

Nhân viên đối soát và chuyên viên rà ngoại lệ trong bối cảnh mô phỏng dùng giao dịch nội bộ giả lập và dữ liệu đối tác thanh toán giả lập cấp từng giao dịch. Bốn đầu ra là kết quả đối soát, danh sách ngoại lệ, truy vết nguồn và tổng hợp kết quả nghiệp vụ. BA/PO rà trong vai người dùng mô phỏng, PO nghiệm thu bằng cách tái hiện tình huống và truy từ hai nguồn tới kết quả hoặc lý do cần rà thêm. Mức chi tiết của đối tác thật còn mở. Demo không bắt buộc xác định nguyên nhân gốc hoặc tự giải quyết mọi ngoại lệ.

Để sau đối soát đơn hàng–tiền về theo ĐH16, pilot cửa hàng, tích hợp ngân hàng/cổng thanh toán thật, quyết toán phức tạp, thực hiện thanh toán hoặc hoàn tiền và quản lý đầy đủ vòng đời tra soát. ĐH16 là định hướng chưa cam kết triển khai. Bằng chứng phê duyệt: chỉ dẫn PO «PAYRECON — TASK-001B ACCEPTANCE / DEC-001 APPROVAL / TASK-001C IMPLEMENTATION», mục 2.

## DEC-002

**APPROVED · Product Owner · 09/12/2026.** «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 3, 5–6. Tại CHG-010, PO mới đồng ý định hướng. CHG-011 ghi lựa chọn chính thức cho Demo MVP theo DEC-001. Để từng liên kết có thể tái hiện, chỉ nối khi quy ước nghiệp vụ của hai nguồn giả lập được PO duyệt xác nhận cùng hệ mã trong phạm vi rà, mã có giá trị và bằng nhau nguyên văn, tập ứng viên đã xác định theo DEC-006, đúng một ứng viên mỗi phía và mọi nghi vấn cạnh tranh hoặc mâu thuẫn đã được giải quyết.

Giữ mã dạng chuỗi, phân biệt `0012` với `12`. Khi thiếu mã hoặc chưa xác minh cùng hệ mã, chuyển rà. Nếu chỉ thấy một phía, chỉ rõ phía thiếu trong phạm vi dữ liệu đã rà. Với 1:N, N:1 hoặc N:N, giữ mọi ứng viên. Không ghép theo số tiền, thứ tự dòng hay suy đoán. Liên kết chỉ xác lập nhận diện. B–D xử lý kết luận đối soát cuối cùng. Áp dụng BR-A-01, BR-A-02 và tập ứng viên của BR-A-03.

## DEC-006

**APPROVED · Product Owner · 09/12/2026.** «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 4–6. Từ phương án tại CHG-010, PO chọn phân loại theo bằng chứng để tránh ghép sai và bảo toàn từng ghi nhận trong Demo MVP. BR-A-03–05 áp dụng chuẩn sau. BR-A-01–02 sử dụng tập ứng viên thu được.

| Bằng chứng được chấp nhận | Xử lý trong demo |
|---|---|
| Mọi lần xuất hiện cùng trỏ đúng một ghi nhận gốc, nội dung nghiệp vụ nguyên vẹn, không còn mâu thuẫn | Cho phép tính một ứng viên Matching, truy được mọi lần nhận, giữ nguyên nguồn. |
| Gửi lại có nội dung thay đổi | Giữ mọi ghi nhận và chuyển rà, ghi rõ thay đổi và chứng cứ thiếu. Không mặc định tính chung. |
| Chứng từ giả lập xác nhận cùng sự kiện và có ghi nhận hoặc giao dịch thừa | Phân loại trùng thực sự. Chỉ riêng phân loại này chưa cho phép xóa, chọn đại diện hay giảm số ứng viên. |
| Chứng từ giả lập xác nhận sự kiện độc lập cho từng ghi nhận | Giữ từng giao dịch cùng mã, không tự gộp. Quan hệ ghép còn mơ hồ thì tiếp tục rà. |
| Bằng chứng thiếu hoặc mâu thuẫn | Giữ nguyên nhóm và mọi ghi nhận, ghi khả năng còn mở và bằng chứng cần thêm. Không tự chọn cặp hoặc phân loại. |

Chuẩn chứng từ của cả hai quyết định chỉ áp dụng cho nguồn giả lập trong Demo MVP. Thẩm quyền của chứng từ thực tế chưa được xác minh. Tính hoặc loại giao dịch khỏi KPI thuộc DEC-007 và TASK-002E.

## DEC-003

**APPROVED · Product Owner · 09/12/2026.** «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 3, 5–6. PO chọn so đúng từng đồng để nhận biết mọi sai lệch trên cùng cơ sở trong Demo MVP. BR-B-01–03 yêu cầu cặp đã liên kết theo DEC-002/006, cùng sự kiện, cơ sở gross/net, tiền tệ, đơn vị, chiều, giá trị hợp lệ và không còn mâu thuẫn ảnh hưởng so sánh. Giữ nguồn. Δ = nội bộ − đối tác, d = giá trị tuyệt đối của Δ. Chỉ d=0 VND đạt điều kiện khớp tiền. Δ bằng +1 hoặc −1 đều không đạt. Cho phép số 0 hoặc số âm cùng chiều có căn cứ. Thiếu điều kiện thì chuyển rà. Dấu Δ chỉ so sánh đại số. Khớp tiền chưa xác định kết quả cuối. Ngưỡng cố định khác 0 và ngưỡng phần trăm chỉ lưu lịch sử DRAFT.

## DEC-004

**APPROVED · Product Owner · 09/12/2026.** «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 4–6. Để giải thích chênh lệch bằng chứng từ cấp giao dịch, BR-B-04–05 dùng Expected_net = Gross − Fee + Signed_adjustment và Residual = Expected_net − Actual_net cho giao dịch thu có mô hình đã xác nhận. Chứng từ giả lập phải chỉ đúng giao dịch, từng khoản, giá trị, tiền tệ, đơn vị, chiều và quan hệ gross/net. Giữ giá trị nguồn và dẫn chiếu, mỗi khoản chỉ tính một lần. Khoảng cách nguồn không chứng minh có phí, số 0 không chứng minh không phát sinh khoản.

FULLY_EXPLAINED cần đủ bằng chứng, mô hình hợp lệ và dư 0. PARTIALLY_EXPLAINED có chứng cứ giải thích một phần và còn dư. UNEXPLAINED có đủ hồ sơ đánh giá nhưng chênh lệch vẫn chưa được giải thích. INSUFFICIENT_EVIDENCE áp dụng khi thiếu, mâu thuẫn hoặc chưa xác nhận được mô hình. Phạm vi là đánh giá Amount & Fees của Demo MVP. Trạng thái đối soát cuối thuộc D.

**REV-B-05 · Làm rõ DEC-004.** Product Owner · 09/12/2026 · «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 3–5. Khi chứng từ mới mâu thuẫn với bằng chứng đã xác nhận, đánh giá lại phần bị ảnh hưởng và ngừng sử dụng khoản phí hoặc điều chỉnh đang tranh chấp. Giữ bằng chứng độc lập còn tin cậy, mọi ghi nhận nguồn và cả hai chứng từ. Không tự chọn theo thứ tự hay kết quả thuận lợi. Nếu mâu thuẫn chưa giải quyết ảnh hưởng kết luận, ghi INSUFFICIENT_EVIDENCE, kể cả khi một cách tính cho dư 0. Áp dụng cho BR-B-04/05 trong Demo MVP. Xem B26.

## DEC-005

**APPROVED · Product Owner · 09/12/2026.** «PAYRECON — FINALIZE TASK-002C & PREPARE HUMAN UAT», mục 3–6. Sau DRAFT REVIEW PASS, PO chọn phương án B theo phạm vi DEC-001. Cửa sổ đối xứng cho phép cùng một phép kiểm tra tái hiện được ở cả hai chiều. KH8 là nguồn ví dụ; căn cứ áp dụng là quyết định PO tại CHG-015.

BR-C-01/02 chỉ cho phép so hai mốc thanh toán của cùng giao dịch đã liên kết theo DEC-002/006. Quy ước nghiệp vụ hoặc chứng từ giả lập phải xác nhận loại sự kiện ở mỗi nguồn. Giữ mốc gốc và offset rõ ràng hoặc quy ước múi giờ nguồn được PO duyệt. Đưa lên cùng trục thời gian, lấy ngày nghiệp vụ tại Asia/Ho_Chi_Minh (UTC+7). Độ chính xác phải đủ để xét ngưỡng. Thiếu, sai, khác ngữ nghĩa, mâu thuẫn ảnh hưởng kết luận hoặc liên kết còn mở thì giữ nguồn, nêu lý do, chuyển rà. Không tự gán zone, điền giờ hoặc làm tròn đổi kết quả.

BR-C-03 ghi Δt = T_partner − T_internal, d_t = abs(Δt), theo giây. Dấu dương chỉ đối tác muộn, dấu âm chỉ đối tác sớm. Với d_t ≤ 172800, kết quả là trong ngưỡng; với d_t > 172800, ngoài ngưỡng. Khi chưa đủ căn cứ đánh giá, để trống phép tính. Đúng ±48 giờ liên tục đều trong ngưỡng. Phương án A và C chỉ còn giá trị lịch sử. Ngưỡng của demo chưa được xác minh là SLA thực tế.

BR-C-04 giữ ngày nghiệp vụ hai phía và phạm vi dữ liệu kỳ đang rà. Chỉ ghi khác kỳ nếu có căn cứ; khác ngày/tháng không tự xác định kết quả Timing. Phân bổ kỳ cho Business Summary/KPI chờ DEC-007. Kết quả Timing độc lập với tiền và chưa xác định trạng thái cuối của đối soát.

## DEC-010

**Exception Classification & Decision Table · APPROVED trong Demo MVP (DEC-001).** Product Owner phê duyệt ngày 09/12/2026 trong «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT», mục 1, 3–12 và 14. ChatGPT Reviewer xác nhận FINAL DRAFT REVIEW PASS.

| Nội dung đã duyệt | Phạm vi hiệu lực và kiểm chứng |
|---|---|
| Mô hình | Một outcome, một basis, 0 hoặc nhiều reason, tối đa một primary trên mỗi đơn vị/lần đánh giá. Giữ đánh giá từng chiều và trạng thái workflow riêng. |
| Source Status Normalization · REV-D-07/08 | MAP-D-01–16 cho hai nguồn giả lập. SUCCESS, FAILED, PENDING, CANCELLED, UNKNOWN. So 25 tổ hợp có hướng khi cùng sự kiện/T và có chứng cứ nguồn còn hiệu lực. S_NONFINAL cho hai FAILED cuối đã xác nhận trong phạm vi (X), hai PENDING hoặc hai CANCELLED giữ mở (U). S_DIFF cần chứng cứ khác nghĩa. Raw refunded không xác định phạm vi. |
| Outcome và precedence · REV-D-10 | Kiểm tra hiệu lực rồi áp 02 ngoài phạm vi (O), 01 chưa rõ phạm vi (U), 03 ngoại lệ độc lập (X), 01 khoảng trống (U), 04 thiếu/nghi vấn/chờ (U), 05 cần cầu nối hợp lệ và dư 0 (F), 06 trực tiếp cùng cơ sở d=0 (S). Hai nhánh thành công yêu cầu các chiều khác đạt. |
| Dictionary và hiển thị · REV-D-09 | 21 Reason Codes theo tám bậc Matching, Duplicate, Conflicting Evidence, Source Status, Amount & Fees, Timing, Missing Information, Model Gap. MODEL_GAP bậc 8. Đồng bậc theo mã ASCII tăng dần. Giữ mọi vị trí, xác nhận, primary/additional và basis độc lập (D28). |
| Đơn vị | Phân hoạch tất cả ứng viên của cùng phạm vi/lần rà vào các cặp, nhóm cạnh tranh, đơn lẻ rời nhau. Giữ lần xuất hiện và lịch sử khi chứng từ mới thay đổi nhóm (D47–50/57/60). |
| Review và bàn giao | Nhân viên đối soát ghi phiếu. Chuyên viên rà ngoại lệ truy nguồn, chứng cứ còn hiệu lực, xung đột, dữ kiện thiếu và câu hỏi. Đã xem chưa xác nhận đã giải quyết. |
| Đặc tả và kiểm tra · REV-D-11 | [BR-D-01–05 và RTM](../docs/phase_2_business_rules.md), [16 mapping, 21 mã và DT-D-01–06](../docs/phase_2_decision_table.md), [D01–61](../docs/phase_2_business_uat.md). PHẠM VI PHÊ DUYỆT là nghiệp vụ trên giấy trong demo. HUMAN UAT task còn PENDING. |

Chính sách hủy chi tiết, hạn PENDING, người nhận và cách bàn giao thực địa, thứ tự ưu tiên xử lý, từ điển thực tế và chính sách bổ sung cho tổ hợp chưa biết còn mở. Đơn vị đếm, tử/mẫu số, gộp S/F, U/O, tiền và kỳ KPI thuộc DEC-007. Giữ nguyên DEC-001–006 và REV-B-05.

### Lịch sử trình duyệt tại CHG-017

Nội dung dưới đây ghi phương án tại thời điểm trước phê duyệt.

**Exception Classification & Decision Table · PROPOSED.** Product Owner là người quyết định. Nhân viên đối soát cần biết vì sao một đơn vị có kết quả cụ thể. Chuyên viên cần thấy mọi dấu hiệu, mức xác nhận và vị trí nguồn để rà lại. Căn cứ gồm KH8 §7.1–3, Phase 1 Business Analysis và MVP Scope, DEC-001–006 và bản DRAFT TASK-002D. ĐH16 là tài liệu bối cảnh của pilot.

**Định hướng ngày 09/12/2026.** Trong chỉ dẫn «PAYRECON — REFINE TASK-002D DRAFT & PREPARE DEC-010 FOR PO APPROVAL», mục 1 và 3, PO đồng ý một outcome cho mỗi đơn vị, nhiều reason, năm outcome, giữ riêng EXPLAINED và bảy bậc hiển thị của Reviewer. Reviewer đưa verdict DRAFT REVIEW — CONDITIONAL PASS. CHG-017 ghi nhận việc hoàn thiện REV-D-01–06 và trình lại DRAFT.

**Phương án và khuyến nghị.** Đã xem xét một nhãn chung và phương án giữ từng chiều độc lập cùng một outcome, basis và mọi reason. Khuyến nghị phương án thứ hai. Chọn primary sau khi rà hiệu lực từng chứng cứ, dùng bậc Matching, Duplicate, Conflicting Evidence, Source Status, Amount & Fees, Timing ngoài ngưỡng, Missing Information. Đề xuất xếp MODEL_GAP sau bảy bậc. Năm outcome là RECONCILED, EXPLAINED, EXCEPTION, INCONCLUSIVE và OUT_OF_SCOPE. Các lựa chọn về trạng thái chưa thành công, căn cứ kết luận, tie-break, tính loại trừ của hai nhánh thành công và phân hoạch đơn vị nằm trong [bảng quyết định trình PO](../docs/phase_2_task_002d_review_package.md#bảng-quyết-định-riêng-trình-product-owner).

**Phạm vi.** Demo theo DEC-001, hai nguồn giả lập, nguyên tắc A–C đã duyệt, hai vai trò mô phỏng và bốn đầu ra. Từ điển nguồn thực địa, quy trình quyết toán/hoàn tiền mở rộng, người nhận bàn giao thực địa, công thức và kỳ KPI, thiết kế kỹ thuật thuộc phạm vi khác. DEC-007 dành cho KPI.

**Phụ thuộc và rủi ro.** Cần chứng cứ về nghĩa trạng thái, sự kiện và hiệu lực tại mốc đánh giá. Ghép sai chứng từ có thể tạo lệch giả, che ngoại lệ độc lập hoặc dùng một ứng viên hai lần. E cần đơn vị và mức đánh giá để trình DEC-007. F cần các trường hợp biên, kết quả trên giấy và bằng chứng phê duyệt. Phase 3 cần nghĩa dữ liệu, nguồn, mốc hiệu lực và khả năng truy vết.

**Đối tượng chờ duyệt.** [BR-D-01–05](../docs/phase_2_business_rules.md), [MAP-D-01–16, 21 mã Reason và DT-D-01–06](../docs/phase_2_decision_table.md), [UAT-D01–D55](../docs/phase_2_business_uat.md). Bao gồm các điều kiện kích hoạt và loại trừ, cách xử lý hồ sơ mâu thuẫn, nhóm chưa giải quyết và phiếu rà. Phương án xử lý FAILED/PENDING/CANCELLED, phạm vi đối tượng hoàn tiền và MODEL_GAP cần quyết định rõ.

**Điều kiện chuyển APPROVED.** Reviewer rà bản hoàn thiện. PO xác nhận rõ phương án, phạm vi, các ngoại lệ và bảng áp dụng, phần còn mở, BR/DT/Reason/UAT liên quan. Khi có chỉ dẫn phê duyệt chính thức mới ghi người duyệt, ngày duyệt và bằng chứng cho phạm vi được duyệt. HUMAN UAT và nghiệm thu task có căn cứ riêng.

## DEC-007

**KPI & Business Summary · APPROVED trong Demo MVP.** Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. ChatGPT Reviewer xác nhận DRAFT REVIEW PASS. Phê duyệt nghiệp vụ đo lường và việc hoàn thiện hồ sơ; TASK-002E chờ HUMAN UAT.

| Phạm vi phê duyệt | Quy tắc và bằng chứng kiểm tra |
|---|---|
| REV-E-01 · Quần thể, catalogue và tỷ lệ | Đơn vị theo DEC-010 trong cùng phạm vi, kỳ C, phiên bản và T. Ω=I⊎Q⊎O; Nᵢ=S+F+X+Uᵢ. Giữ 13 nhóm. B=(S+F)/Nᵢ, X/Nᵢ và Uᵢ/Nᵢ là ba KPI chính. A=S/Nᵢ và (Uᵢ+Uq)/NΩ bổ sung. Nhân 100 để trình %. C của tỷ lệ chỉ so mẫu (S+F)/(S+F+X). Công bố Q/O, so tổng ba tỷ lệ chính bằng 100% trước làm tròn nếu Nᵢ>0. |
| REV-E-02 · Exception Summary | Confirmed Exceptions gồm X, Review Population gồm X và toàn bộ U. P(c), A(c), V(c) đếm primary, đơn vị có mã, vị trí riêng. Giữ đơn vị thiếu primary. Đọc riêng basis và mã phụ, không cộng các nhóm chồng lấn. |
| REV-E-03 · Financial và Timing Summary | Dùng DEC-003–006 và REV-B-05. Tổng quan sát và tổng nghiệp vụ theo từng nguồn/cơ sở. Cùng gốc chưa rõ bản hiệu lực giữ mở. ΣΔ/Σabs(Δ) trên cặp cùng cơ sở. Fee/J theo khoản đủ chứng cứ, r=G−Fee+J−Actual_net; Σr/Σabs(r) và độ phủ. Timing gồm trong/ngoài/thiếu, biên ±172800 giây. Trên H>0 có thêm hai TB và max độ lớn. |
| REV-E-04 · Kỳ và phiên bản | Dùng kỳ đối soát C. Ngày I/P giữ riêng. Đơn vị chưa đủ kỳ vào danh sách chưa phân kỳ. Bản chốt và cập nhật có mốc và thành viên riêng. Chỉ hợp nhất phạm vi chồng lấn khi có căn cứ xác định tập và phiên bản. |
| REV-E-05 · Chất lượng, hiển thị | Thiếu nguồn bắt buộc chỉ báo số liệu tạm theo phạm vi nhận. Coverage theo cấp và miền áp dụng; công bố đủ/thiếu/ngoài cùng lý do. Tách mẫu 0, tử 0, rỗng, không áp dụng và giá trị chưa xác định. Làm tròn % hai chữ số sau khi tính. |
| REV-E-06 · Hồi quy và nghiệm thu | [BR-E-01–07, RTM](../docs/phase_2_business_rules.md), [KPI-01–13](../docs/phase_2_kpi_dictionary.md), [UAT-E01–49](../docs/phase_2_business_uat.md). Giữ lịch sử DRAFT, chờ PO nghiệm thu task. |

Giới hạn và câu hỏi còn mở về hiệu lực nguồn, hợp nhất khi thiếu căn cứ, chính sách kỳ thực địa và chi tiết làm tròn nằm trong KPI Dictionary. Không có phê duyệt mục tiêu KPI, SLA hoặc quyết định kỹ thuật ở đây.

### Lịch sử phương án E tại CHG-019

**PROPOSED · TASK-002E · CHG-019.** Chủ quyết định là Product Owner. KH8 §7–8 minh họa match rate theo reference trong một run. Phase 1 yêu cầu Business Summary có thể kiểm lại từ Results và nguồn. Theo đặc tả D đã duyệt, một nhóm mở, một cặp hoặc một ứng viên đơn lẻ đều có thể là một đơn vị rà. E đề xuất đếm các đơn vị rời nhau thay cho reference để đo outcome.

- A = số RECONCILED / số đơn vị xác nhận trong phạm vi. B = (RECONCILED + EXPLAINED) / cùng mẫu. C dùng cùng tử B và mẫu chỉ gồm RECONCILED, EXPLAINED, EXCEPTION. Khuyến nghị B chính, A bổ sung, luôn tách các outcome gốc và công bố phần thiếu.
- Tách phạm vi chưa rõ, OUT_OF_SCOPE, U trong phạm vi, U chưa rõ phạm vi, phân bố reason theo đơn vị và số vị trí. So ngày nội bộ, ngày đối tác và kỳ của lần rà; đề xuất kỳ lần rà với một snapshot có mốc rõ.
- Đề xuất tổng tiền/độ phủ theo từng cơ sở, từng khoản có chứng từ và từng cặp đủ căn cứ. Xử lý mẫu số 0, tiền thiếu, làm tròn và lịch sử xem [KPI Dictionary và 18 nội dung trình PO](../docs/phase_2_kpi_dictionary.md). Liên quan BR-E-01–07, UAT-E01–43. Chưa có bằng chứng phê duyệt cho phương án đo lường.

## DEC-008

**APPROVED · Product Owner · 15/12/2026 · R1 — Cấu trúc repository.** PO chọn R1 trên phiếu DEC-008 theo «PO AUTHORIZATION — TASK-004A / A.2 DECISION RECORDING ONLY», mục 1 và 4, sau A.1 Architecture & Options Proposal, A.1 Targeted Revision và ChatGPT A.1 Final Review PASS được PO chấp nhận. REV-004A-A1-01/02/03 SATISFIED.

Giữ governance tại `project-management/`, tài liệu Phase 0–4 tại các đường dẫn hiện hành và đã đăng ký, frozen dataset và verification pack Phase 3 cùng toàn bộ locator, lịch sử và bằng chứng nghiệm thu. R1 phù hợp repository hiện có, bảo toàn lịch sử Phase 0–3 và bảy đường dẫn Phase 4, giảm công tổ chức lại tài liệu, hỗ trợ phát triển tuần tự và portfolio BA/DA.

Các vị trí triển khai dự kiến gồm `src/payrecon/`, `app/`, `tests/`, `sql/migrations/`, `data/sample/fixtures/`, `docs/reproduce.md`, `pyproject.toml`, dependency lock và cấu hình mẫu an toàn. Runtime artifacts, database thực thi, logs, exports, secrets và cấu hình local nằm ngoài Git. Vị trí local dự kiến gồm `private/runs/`, `private/logs/`, `exports/` và `.env`.

PO quản lý custody của oracle độc lập, clean input, sealed actual và receipt kiểm chứng ngoài repository. Sự hiện diện của frozen pack trong repository chưa chứng minh môi trường isolation đã được thiết lập. Phê duyệt chỉ xác định cấu trúc. Việc tạo thư mục, tạo, di chuyển, đổi tên hoặc xóa tệp và sửa `.gitignore`, README hoặc AGENTS.md cần quyền riêng ở task/phase tương ứng.

## DEC-009

**APPROVED · Product Owner · 15/12/2026 · S2 — Python + SQLite + Streamlit.** PO chọn S2 trên phiếu DEC-009 theo «PO AUTHORIZATION — TASK-004A / A.2 DECISION RECORDING ONLY», mục 1 và 5, sau A.1 Architecture & Options Proposal, A.1 Targeted Revision và ChatGPT A.1 Final Review PASS được PO chấp nhận. REV-004A-A1-01/02/03 SATISFIED.

- **Python** đảm nhiệm tiếp nhận nguồn, xử lý dữ liệu, DQ, Matching và reconciliation, Business Rules, Decision Table và tính KPI.
- **SQLite và SQL** lưu raw/evidence local, quan hệ occurrence, Candidate, Unit và evidence, snapshot/version, lineage và KPI contribution. Transaction bảo đảm tính nhất quán khi chốt kết quả.
- **Streamlit** cung cấp UI tiếng Việt để nhập nguồn, xem Reconciliation Results, Exception List, Source Traceability và Business Summary, lập báo cáo và export. CLI hỗ trợ chạy local và tái lập bằng cùng Business Rules engine với UI.

Một ứng dụng local có sáu trách nhiệm C1–C6, 16 giao tiếp J01–J16 và một writer tại một thời điểm. Bảo toàn raw byte, ID nguyên văn gồm số 0 đầu, tính VND chính xác và loại trừ binary floating point khỏi phép tính tiền. Giữ từng evidence item, claim, issuer và effectivity, cùng scope/C/T/version, input manifest và predecessor. Phân biệt request, receipt, run, attempt và snapshot để rerun/retry không tạo receipt, snapshot hoặc contribution trùng. Hỗ trợ Scope Unit có tập Candidate rỗng khi đủ căn cứ phạm vi và bảo toàn điều kiện chặn công bố.

S2 phù hợp workload local và hai vai trò mô phỏng, vận hành không cần database server hoặc external database. Truy vấn quan hệ và transaction giảm phần kiểm nhất quán nhiều tệp phải tự xây dựng, hỗ trợ truy từ contribution về member, Unit, Candidate khi có, occurrence và evidence, phù hợp mục tiêu portfolio BA/DA.

Thiết kế tiếp theo phải kiểm soát kiểu dữ liệu, khóa, foreign keys, transaction, snapshot integrity, backup và restore của SQLite. Phiên bản Python/Streamlit, package, schema/migration, kiểu vật lý, cách lưu timezone, công cụ testing, NFR định lượng và cấu hình SQLite chi tiết còn để mở cho TASK-004B/C/E và phase triển khai được cấp quyền.

PostgreSQL và external database, REST API riêng, React/Next.js, Docker, cloud deployment, Power BI/Tableau hoặc BI ngoài và microservices được hoãn ngoài Demo MVP hiện tại. PO quyết định riêng nếu đổi stack hoặc mở rộng phạm vi.

Hai quyết định chỉ ghi nhận lựa chọn của PO. Reviewer PASS áp dụng cho bằng chứng thiết kế A.1. Chưa triển khai hoặc kiểm thử stack. A.3 cần quyền riêng, U1–U7 chưa thực hiện, A-AC-01–07, TASK-004A và P4-AC-01 chưa được nghiệm thu. Xem [CHG-032](change_log.md).

## Ghi nhận quyết định về sau

BA/PO xác nhận rõ mã quyết định, phương án, phạm vi và điều kiện áp dụng. Khi có xác nhận, cập nhật trạng thái, người duyệt, ngày duyệt và tham chiếu bằng chứng theo đúng nội dung PO đã duyệt. Phần còn mở tiếp tục mang nhãn `PROPOSED`. Nếu PO thay đổi một quyết định trước đó, giữ nguyên nội dung và bằng chứng cũ, thêm bản ghi có mã mới, dẫn lại mã bị thay thế và ghi rõ ngày bắt đầu áp dụng.

Ghi lần cập nhật vào [nhật ký thay đổi](change_log.md). Trước khi triển khai, đối chiếu quyết định với [trạng thái giai đoạn](phase_status.md), [điều kiện nghiệm thu](phase_checklist.md) và [quy tắc làm việc của dự án](../AGENTS.md).
