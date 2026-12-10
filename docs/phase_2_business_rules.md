# TASK-002A — Nhận diện, liên kết và phân loại ghi nhận trùng

**Đặc tả Phase 2 đang xây dựng · TASK-002A DONE.** PO HUMAN UAT ACCEPT TASK-002A, ngày 09/12/2026, tại «PAYRECON — CLOSE TASK-002A & IMPLEMENT TASK-002B (DRAFT)», mục 1–3. ChatGPT Reviewer xác nhận FINAL REVIEW PASS. BR-A-01–05 có hiệu lực theo DEC-002/006.

## Phạm vi và Business Requirements

| ID | Người dùng và yêu cầu trong Demo MVP | Đầu ra MVP được hỗ trợ |
|---|---|---|
| REQ-A-01 | Nhân viên đối soát cần biết hai ghi nhận có đủ căn cứ liên kết trong phạm vi một lần rà hai nguồn giả lập hay chưa. | Reconciliation Results, ở bước nhận diện cặp |
| REQ-A-02 | Chuyên viên cần biết phía thiếu, nhóm ứng viên, dấu hiệu lặp, điều quan sát được và chứng từ cần bổ sung. | Exception List |
| REQ-A-03 | Cả hai vai trò cần quay lại từng ghi nhận ở từng nguồn, kể cả mọi lần nhận lại, và biết căn cứ đã dùng. | Source Traceability |
| REQ-A-04 | BA/PO cần phân biệt số lần xuất hiện, số ứng viên và các phân loại còn mở khi bàn giao cho người tổng hợp. | Business Summary, đầu vào cho TASK-002E, chưa có công thức KPI |

Đầu vào là giao dịch nội bộ và dữ liệu đối tác thanh toán giả lập cấp giao dịch. “Lần xuất hiện” chỉ một lần nhìn thấy ghi nhận trong nguồn đang rà. “Ứng viên” chỉ một ghi nhận nghiệp vụ có khả năng liên kết. Mọi lần xuất hiện đều phải tìm lại được, kể cả khi tính chung một ứng viên. Chuỗi bằng chứng cho từng kết quả gồm phạm vi rà, phía nguồn, vị trí của từng ghi nhận/lần xuất hiện, mã nguyên văn, căn cứ, BR và điều còn mở. Hai phía của một cặp được giữ riêng. Đặc tả chỉ xác định căn cứ liên kết. Kết luận đối soát cuối cùng thuộc B–D.

Nguồn tham chiếu gồm [phạm vi DEC-001, mục 9–16](phase_1_mvp_scope.md), [nhu cầu và As-Is KH8](phase_1_business_analysis.md), [sổ quyết định](../project-management/decision_log.md), [PLAN và các bổ sung Reviewer](../project-management/phase_checklist.md#giai-đoạn-2), [KH8 §7.1–7.3](../PayRecon_Implementation_Plan_2026.docx) và [ĐH16 §6, phụ lục B](../PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx). Cách KH8 gắn nhãn duplicate và ví dụ nhập lặp của ĐH16 chỉ là căn cứ tham khảo.

## Quy tắc đã duyệt trong Demo MVP

### BR-A-01 · Liên kết có căn cứ · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-A-01 |
| 2. Business objective | Nhân viên nhận diện cặp ghi nhận để chuyển rà tiền, thời gian và ngoại lệ. |
| 3. Source / Decision ID | DEC-002 · KH8 §1.3, §7.1–7.2 · phạm vi §9–11. |
| 4. Preconditions | Hai nguồn cùng phạm vi. Có quy ước nghiệp vụ của hai nguồn giả lập được PO duyệt xác nhận hệ mã chung trong phạm vi rà, mã được giữ nguyên, và đã rà dấu hiệu lặp. |
| 5. Input | Các ghi nhận hai phía, mã gốc dạng chuỗi, bằng chứng về hệ mã và danh sách ứng viên. |
| 6. Business logic | Chỉ liên kết khi hai mã có giá trị, bằng nhau nguyên văn, còn đúng một ứng viên nghiệp vụ mỗi phía và mọi nghi vấn cạnh tranh đã giải quyết. Tập ứng viên được xác định theo DEC-006. Mọi mâu thuẫn bằng chứng phải được giải quyết trước khi liên kết. |
| 7. Expected result | Ghi cặp liên kết, ghi nhận nguồn, căn cứ và BR. Chuyển B–D để xét kết quả cuối. |
| 8. Exceptions | Ca một phía, thiếu mã hoặc nhiều ứng viên chuyển BR-A-02. Không ghép theo số tiền. |
| 9. Edge cases | `0012` khác `12`. Không đổi kiểu số, cắt khoảng trắng hay đổi hoa/thường để tạo cặp. |
| 10. UAT scenarios / UAT ID | UAT-A01, UAT-A08, UAT-A13, UAT-A15, UAT-A16 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 3, 5–6 · DEC-002. Chỉ áp dụng Demo MVP cấp giao dịch. |
| 12. Applicability | Trong phạm vi hai nguồn giả lập cấp giao dịch. Ngoài phạm vi là ghép theo tổng lô. |
| 13. Non-conclusion conditions | Thiếu căn cứ về hệ mã, có mâu thuẫn nguồn hoặc còn ứng viên cạnh tranh thì để mở liên kết. Một liên kết chưa chứng minh tiền, phí, trạng thái hay thời điểm phù hợp. |

### BR-A-02 · Giữ mở liên kết · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-A-02 |
| 2. Business objective | Chuyên viên xác định lý do và phía cần kiểm tra tiếp. |
| 3. Source / Decision ID | DEC-002 · phạm vi §10–11, §16 · KH8 §7.2. |
| 4. Preconditions | Đã giới hạn hai nguồn và liệt kê các ghi nhận hiện có. |
| 5. Input | Ghi nhận, mã hoặc dấu hiệu thiếu mã, phạm vi rà, số ứng viên mỗi phía, căn cứ về hệ mã. |
| 6. Business logic | Với mã tin cậy chỉ xuất hiện một phía, ghi đúng phía chưa thấy trong phạm vi rà. Với mã thiếu hoặc chưa tin cậy, ghi thiếu căn cứ nhận diện. Với 1:N, N:1, N:N, liệt kê tất cả ứng viên, để mở mọi cặp chưa giải quyết. |
| 7. Expected result | Lý do cần rà và dẫn chiếu từng ghi nhận hiện có. Không chọn dòng đầu/cuối hoặc ghép theo tiền. |
| 8. Exceptions | Nếu có bằng chứng nhập lại, xét BR-A-03 trước khi kết luận số ứng viên nghiệp vụ. |
| 9. Edge cases | Phía thiếu trong lần rà khác với giao dịch không tồn tại ngoài phạm vi. Cùng số tiền có thể thuộc nhiều sự kiện. |
| 10. UAT scenarios / UAT ID | UAT-A02, UAT-A03, UAT-A04, UAT-A05, UAT-A06, UAT-A07, UAT-A09, UAT-A10, UAT-A11, UAT-A12, UAT-A13, UAT-A14, UAT-A16, UAT-A17 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 3, 5–6 · DEC-002. Chỉ áp dụng Demo MVP cấp giao dịch. |
| 12. Applicability | Áp dụng khi xem khả năng liên kết trong demo. Ghép phân bổ nhiều phía nằm ngoài phạm vi. |
| 13. Non-conclusion conditions | Không suy ra nguyên nhân, thất thoát hay trạng thái thanh toán từ thiếu phía, thiếu mã hoặc nhiều ứng viên. |

### BR-A-03 · Nhận diện một lần nhập lại · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-A-03 |
| 2. Business objective | Giữ được từng lần xuất hiện mà vẫn giải thích được số ứng viên dùng để ghép. |
| 3. Source / Decision ID | DEC-006 và DEC-002 · REV-P2-01 · ĐH16 §6.3–6.5 (tham khảo). |
| 4. Preconditions | Có nhiều lần xuất hiện và bằng chứng về nguồn gốc của từng lần. |
| 5. Input | Dẫn chiếu từng lần nhận, chứng từ trỏ về cùng bản gốc và cùng dòng, nội dung nghiệp vụ gốc. |
| 6. Business logic | Cho phép tính một ứng viên Matching khi mọi lần xuất hiện cùng trỏ đúng một ghi nhận gốc, nội dung nghiệp vụ nguyên vẹn và không có mâu thuẫn chưa giải quyết. Giữ và truy được từng lần xuất hiện. |
| 7. Expected result | Phân loại nhập lặp, nêu số lần xuất hiện và số ứng viên riêng biệt, dẫn ngược từ cặp về tất cả lần nhận. |
| 8. Exceptions | Nếu lần gửi lại thay đổi, giữ tất cả ghi nhận, ghi chi tiết thay đổi và chứng cứ thiếu rồi chuyển rà theo BR-A-05. Nếu chưa xác minh được bản gốc, giữ nguyên nhóm. Không loại dòng khỏi nguồn hay mặc định loại khỏi KPI. |
| 9. Edge cases | Cùng mã giao dịch hoặc cùng nội dung nhưng khác nguồn gốc chưa chứng minh nhập lại. |
| 10. UAT scenarios / UAT ID | UAT-A08, UAT-A09, UAT-A12, UAT-A17 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 3, 4.1–4.2, 5–6 · DEC-006/002. Chỉ áp dụng Demo MVP cấp giao dịch. |
| 12. Applicability | Chỉ tính chung khi đếm ứng viên Matching trong cùng phạm vi. Cách tính KPI thuộc DEC-007. |
| 13. Non-conclusion conditions | Thiếu dẫn chiếu về cùng ghi nhận nguyên vẹn hoặc còn mâu thuẫn thì chưa được giảm số ứng viên. |

### BR-A-04 · Phân biệt giao dịch trùng với giao dịch riêng · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-A-04 |
| 2. Business objective | Chuyên viên giải thích vì sao nhiều ghi nhận gốc cùng mã được phân loại khác nhau. |
| 3. Source / Decision ID | DEC-006 · REV-P2-01 · nhu cầu truy nguồn ở phạm vi §16. |
| 4. Preconditions | Có nhiều ghi nhận gốc, đã kiểm tra khả năng nhập lặp. |
| 5. Input | Từng dòng nguồn, chứng từ về sự kiện kinh tế và căn cứ xác nhận ghi nhận thừa hoặc xác nhận các sự kiện độc lập. |
| 6. Business logic | Phân loại trùng thực sự khi chứng từ quy từng ghi nhận về cùng một sự kiện và xác nhận ghi nhận thừa. Phân loại giao dịch riêng hợp lệ khi từng ghi nhận có chứng từ xác nhận sự kiện độc lập. Lưu dẫn chiếu bằng chứng theo từng dòng. |
| 7. Expected result | Nêu phân loại và căn cứ, giữ nguyên toàn bộ nguồn. Nếu còn nhiều ứng viên chưa xác định cặp thì tiếp tục rà. |
| 8. Exceptions | Phân loại trùng thực sự chưa cho phép tự động xóa, chọn dòng đại diện hay giảm số ứng viên Matching. Giữ riêng từng giao dịch độc lập dù cùng mã. Thiếu hoặc mâu thuẫn chứng từ chuyển BR-A-05. |
| 9. Edge cases | Nhiều giao dịch hợp lệ có thể cùng mã tham chiếu và số tiền. Phân loại được các dòng ở một phía chưa xác định cặp tương ứng phía kia. |
| 10. UAT scenarios / UAT ID | UAT-A10, UAT-A11 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 4.3–4.6, 5–6 · DEC-006. Chỉ áp dụng Demo MVP cấp giao dịch. |
| 12. Applicability | Phân loại nghiệp vụ cấp giao dịch trong demo. Không quyết định bút toán, hoàn tiền hoặc KPI. |
| 13. Non-conclusion conditions | Cùng reference_id, Transaction ID hoặc số tiền tự nó không chứng minh cùng sự kiện hay ghi nhận thừa. |

### BR-A-05 · Chưa đủ căn cứ phân loại · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-A-05 |
| 2. Business objective | Bảo toàn các khả năng và chỉ ra chứng từ còn thiếu. |
| 3. Source / Decision ID | DEC-006 · REV-P2-01 · phạm vi §11. |
| 4. Preconditions | Có dấu hiệu lặp nhưng các căn cứ của BR-A-03 hoặc BR-A-04 còn thiếu hoặc xung đột. |
| 5. Input | Mọi lần xuất hiện, dấu hiệu quan sát, chứng từ hiện có và điểm mâu thuẫn. |
| 6. Business logic | Ghi rõ các khả năng còn mở, dẫn về từng dòng và nêu chứng từ cần thêm. Giữ nguyên số ứng viên chưa giải quyết, chuyển rà. |
| 7. Expected result | Chưa phân loại, chưa tự chọn cặp. Bàn giao dấu hiệu và phần chứng cứ thiếu. |
| 8. Exceptions | Có bằng chứng mới thì rà lại BR-A-03 hoặc BR-A-04 và giữ dấu vết của lần rà. |
| 9. Edge cases | Mã giao dịch lặp trong cùng nguồn có thể do nhiều nguyên nhân. Không tự từ chối nguồn hoặc xóa dòng. |
| 10. UAT scenarios / UAT ID | UAT-A09, UAT-A12, UAT-A17 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002A & PREPARE HUMAN UAT», mục 4.2, 4.5–4.6, 5–6 · DEC-006. Chỉ áp dụng Demo MVP cấp giao dịch. |
| 12. Applicability | Áp dụng cho nghi vấn lặp trong hai nguồn demo, gồm cả dữ kiện mâu thuẫn. |
| 13. Non-conclusion conditions | Chưa thể kết luận nhập lặp, trùng thực sự hoặc nhiều giao dịch hợp lệ, chưa đủ căn cứ điều chỉnh tổng hay KPI. |

## Requirements Traceability Matrix

Mỗi dòng bắt đầu từ DEC-001, vai trò và nhu cầu tại phạm vi §16. Các mã UAT dẫn tới [tình huống và dẫn chiếu nguồn](phase_2_business_uat.md). Tất cả các dòng dẫn tới [quyết định PO ngày 09/12/2026](../project-management/decision_log.md#dec-002) và trường Approval evidence của BR tương ứng. DEC-007 còn mở.

| Nhu cầu → đầu ra | Decision chi tiết | BR | UAT theo đường truy |
|---|---|---|---|
| REQ-A-01 → Reconciliation Results | DEC-002, DEC-006 khi có nhập lại | BR-A-01, BR-A-02, BR-A-03 | A01–A08, A13–A16 |
| REQ-A-02 → Exception List | DEC-002, DEC-006 | BR-A-02, BR-A-03, BR-A-04, BR-A-05 | A02–A12, A14, A16–A17 |
| REQ-A-03 → Source Traceability | DEC-002, DEC-006 | BR-A-01 đến BR-A-05 | A01–A17, gồm cả hai lần nhận tại A08 |
| REQ-A-04 → Business Summary | DEC-006, phụ thuộc DEC-007 | BR-A-03, BR-A-04, BR-A-05 | A08–A12, A17, chỉ bàn giao căn cứ và số lần xuất hiện |

## Giả định, rủi ro và phụ thuộc

**ASSUMPTION.** Chứng từ mô phỏng trong từng ca có nội dung đúng như mô tả, đủ để BA/PO kiểm tra thủ công. Tính tin cậy của mã được giới hạn theo từng ca, không suy rộng sang đối tác thật. Nếu giả định thiếu căn cứ, chuyển rà theo BR-A-02 hoặc BR-A-05.

**Rủi ro.** Mất số 0 đầu có thể tạo ghép sai. Nhập lại có thể tạo 1:N giả. Cùng mã có thể che nhiều giao dịch hợp lệ. Việc phân loại trùng hoặc liên kết cặp có thể bị đọc thành kết quả thanh toán cuối cùng. Đối chiếu chứng từ, giữ nguyên mã, giữ từng lần xuất hiện và ghi riêng kết luận còn mở trong từng ca UAT.

**Phụ thuộc B–F.** B chỉ xét tiền/phí của cặp đủ căn cứ, C xác định khả năng so thời điểm. D quyết định nhãn chính thức và ưu tiên nhiều dấu hiệu. E quyết định đơn vị đếm, mẫu số và tác động của các loại trùng. F kiểm tra lại từ nguồn tới BR/UAT và bàn giao dữ liệu ở mức nghiệp vụ. B được giao tại CHG-012, C–F chờ giao.

## Lịch sử các phương án đã trình ở bản DRAFT

Tại CHG-010, bốn câu hỏi dưới đây còn mở. PO đã chọn phương án (a) ở cả bốn câu tại CHG-011, với các giới hạn và chuẩn chứng từ ghi tại DEC-002/006. Bảng lưu lại lựa chọn, rủi ro và phương án thay thế của lần trình DRAFT.

| Câu hỏi | Lựa chọn và khuyến nghị | Lợi ích, hạn chế và rủi ro | Ảnh hưởng |
|---|---|---|---|
| DEC-002. Khi nào dùng mã chung? | Chọn (a) xác nhận cùng hệ mã trong phạm vi, so nguyên văn, đúng 1:1, không còn nghi vấn hoặc (b) rà tay mọi cặp. Đề xuất (a) vì tái hiện được từ hai nguồn. | Giữ được số 0 đầu. Cần chứng cứ về hệ mã. So nguyên văn có thể để mở một cặp thực sự khi cách ghi khác nhau. | BR-A-01/02, A01–A07, A13–A16. B/C nhận cặp, D nhận lý do rà, E/F cần truy lại được căn cứ. |
| DEC-002. Thiếu mã, thiếu phía hoặc quan hệ nhiều thì bàn giao gì? | (a) Ghi lý do riêng, toàn bộ ứng viên/phía thiếu và giữ mở cặp hoặc (b) chỉ trình nhóm chờ rà chung. Đề xuất (a) để người rà biết cần tra ở đâu. | Dễ truy nguồn, tốn công mô tả khi nhiều ứng viên. Không có căn cứ để khôi phục liên kết chỉ bằng số tiền. | BR-A-02/05, A02–A07, A09, A11–A12, A14, A16–A17. B/C thiếu cặp, D nhận dấu hiệu, E/F cần biết phạm vi chưa kết luận. |
| DEC-006. Nhập lại có làm tăng số ứng viên? | (a) Chỉ tính một ứng viên khi cùng ghi nhận nguyên vẹn được chứng minh, lưu mọi lần xuất hiện hoặc (b) giữ cả nhóm chờ rà thủ công. Đề xuất (a) riêng cho Matching. | Tránh nhiều ứng viên giả. Nếu không truy được cả hai lần về đúng bản gốc, (a) có thể che mất sửa đổi và phải để mở. | BR-A-01/03/05, A08–A09, A12, A17. B/C nhận cặp có căn cứ, D nhận nghi vấn, E tự quyết KPI, F rà cả hai lần xuất hiện. |
| DEC-006. Chứng từ nào phân biệt giao dịch trùng thật, giao dịch riêng và chưa rõ? | (a) Yêu cầu chứng từ quy về sự kiện và xác nhận ghi thừa hoặc chứng từ sự kiện độc lập cho từng dòng hoặc (b) giữ mọi nhóm chờ PO phân loại từng ca. Đề xuất (a) khi đủ chứng từ, còn lại giữ mở. | Giải thích được kết luận. Cần PO xác nhận chứng từ nào có thẩm quyền trong demo. Nhầm chứng từ sẽ làm sai số ứng viên. | BR-A-02/04/05, A09–A12. B/C không nhận cặp tùy ý, D/E cần phân loại còn mở, F kiểm tra chứng cứ theo dòng. |

## Bàn giao dự kiến cho TASK-002B

Bàn giao cặp 1:1 đã đủ căn cứ theo DEC-002/006 cùng đơn vị ứng viên, mã nguyên văn, giá trị tiền gốc và đường truy về từng phía, kể cả mọi lần xuất hiện. Kèm các nhóm chưa ghép, nhóm trùng hoặc nghi vấn còn mở, lý do và bằng chứng thiếu. Số tiền, phí, thời gian, trạng thái, kết quả đối soát cuối cùng và KPI chưa được TASK-002A kết luận. Quyết định liên quan thuộc B–E. PO nhận bàn giao khi đóng A và giao B dạng DRAFT tại CHG-012.

## TASK-002B · Amount & Fees · DONE

**CHG-013 · 09/12/2026.** Sau DRAFT REVIEW PASS, Product Owner phê duyệt DEC-003/004 và REV-B-01–04 tại «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT». BR-B-01–05 đã duyệt cho Demo MVP. Tại CHG-013, B chờ HUMAN UAT. Đã đóng theo CHG-014. Nguồn bàn giao từ A giữ nguyên.

### Business Requirements và Requirements Traceability Matrix

Từ DEC-001 và nhu cầu tại phạm vi Phase 1 §16, ma trận dưới đây dẫn tới quyết định chi tiết, BR và các ca trong [hồ sơ UAT](phase_2_business_uat.md). Trường 10 của mỗi BR liệt kê đường truy ngược.

| Yêu cầu | Người dùng và đầu ra | Decision | BR | Ca tiêu biểu |
|---|---|---|---|---|
| REQ-B-01 · Biết có thể so hai số tiền hay chưa | Nhân viên đối soát · Reconciliation Results | DEC-003 dựa trên DEC-002/006 | BR-B-01/02 | B01–03, B08–14, B18, B23 |
| REQ-B-02 · Biết số chênh và điều kiện biên | Nhân viên · Reconciliation Results, chi tiết cho Business Summary | DEC-003 | BR-B-02/03 | B01–03, B13, B15–17, B24–25 |
| REQ-B-03 · Phân biệt bằng chứng phí, điều chỉnh và phần chưa giải thích | Chuyên viên · Exception List | DEC-004 | BR-B-04/05 | B04–07, B19–22, B26 |
| REQ-B-04 · Tính lại từ tiền gốc, truy từng phía, chứng từ và phần còn mở | BA/PO và chuyên viên · Source Traceability, đầu vào Business Summary | DEC-003/004 | BR-B-01 đến BR-B-05 | B01–26 |

### Quy tắc đã duyệt

#### BR-B-01 · Cổng so sánh tiền · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-B-01 |
| 2. Business objective | Xác định có thể so sánh hai giá trị trên cùng cơ sở. |
| 3. Source / Decision ID | DEC-003, DEC-002/006 · PLAN Phase 2, KH8 §7.1–7.2, §11. |
| 4. Preconditions | Nhận cặp liên kết hợp lệ theo A, đã rà các lần xuất hiện và chứng từ ngữ nghĩa. |
| 5. Input | Bản ghi gốc hai phía, phạm vi/sự kiện, gross/net, đơn vị, tiền tệ, chiều và quy ước dấu. |
| 6. Business logic | Kiểm tra lần lượt cặp, giá trị hợp lệ, cùng sự kiện, VND cùng đơn vị, chiều và cùng cơ sở gross/net có chứng từ, hết mâu thuẫn ảnh hưởng so sánh. Với gross/net khác cơ sở, chỉ rà cầu nối tại BR-B-04. |
| 7. Expected result | Ghi cơ sở so hoặc lý do giữ mở và các vị trí nguồn. |
| 8. Exceptions | Thiếu/không hợp lệ, khác tiền tệ hoặc trái chiều chưa giải thích thì chuyển rà. |
| 9. Edge cases | 0 hợp lệ nếu chứng từ xác nhận. Số âm cùng chiều chỉ so khi quy ước dấu rõ. Tiền bằng nhau không thay cho liên kết. |
| 10. UAT scenarios / UAT ID | UAT-B01, UAT-B02, UAT-B03, UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B08, UAT-B09, UAT-B10, UAT-B11, UAT-B12, UAT-B13, UAT-B14, UAT-B15, UAT-B16, UAT-B17, UAT-B18, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B23, UAT-B24, UAT-B25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 3, 5–6 · DEC-003, trong Demo MVP. |
| 12. Applicability | Hai nguồn giả lập theo DEC-001. Không quy đổi ngoại tệ hay xử lý hoàn tiền. |
| 13. Non-conclusion conditions | Thiếu bất kỳ căn cứ nào thì chưa xác lập chênh lệch nghiệp vụ. Với nhóm chưa ghép, không tính chênh giữa các ứng viên. |

#### BR-B-02 · Chênh lệch có dấu · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-B-02 |
| 2. Business objective | Để người rà tính lại chênh lệch trên cùng cơ sở. |
| 3. Source / Decision ID | DEC-003 · PLAN Phase 2, KH8 §7.1–7.2, §11. |
| 4. Preconditions | Đã qua BR-B-01 trên cùng cơ sở so sánh. |
| 5. Input | I và P là giá trị nội bộ và đối tác bằng số đồng VND chính xác. |
| 6. Business logic | Δ = I − P, độ lớn d = \|Δ\|. Δ dương nghĩa là I lớn hơn P theo đại số, âm nghĩa là I nhỏ hơn P, 0 là bằng nhau trên cơ sở đang xét. |
| 7. Expected result | Giữ nguyên cả hai giá trị, ghi Δ, d, chiều so và dẫn chiếu. Dấu chỉ thứ tự đại số, chưa chứng minh thiếu/thừa tiền thực tế. |
| 8. Exceptions | Gross và net khác cơ sở chỉ cho phép mô tả khoảng cách quan sát khi cùng đơn vị, chiều và đã liên kết. Chưa đánh giá Δ bằng tolerance. |
| 9. Edge cases | Với hai số âm, so giá trị đại số, không tự bỏ dấu. |
| 10. UAT scenarios / UAT ID | UAT-B01, UAT-B02, UAT-B03, UAT-B13, UAT-B15, UAT-B16, UAT-B17, UAT-B23, UAT-B24, UAT-B25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 3, 5–6 · DEC-003, trong Demo MVP. |
| 12. Applicability | So tiền ở cấp giao dịch, tính chính xác từng đồng. |
| 13. Non-conclusion conditions | Bằng nhau chưa xác nhận thanh toán thành công. Δ tự nó không chứng minh có phí. |

#### BR-B-03 · Đánh giá ngưỡng · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-B-03 |
| 2. Business objective | Phân biệt độ lớn số học và biên nghiệp vụ. |
| 3. Source / Decision ID | DEC-003 · PLAN Phase 2, KH8 §7.1–7.2, §11. |
| 4. Preconditions | Có d của BR-B-02. Cùng cơ sở nghiệp vụ và có đủ bằng chứng. |
| 5. Input | d tính bằng số nguyên VND và dẫn chiếu về I, P. |
| 6. Business logic | Amount Tolerance = 0 VND. Chỉ đạt điều kiện khớp tiền khi d=0. Mọi d>0 đều còn chênh lệch. |
| 7. Expected result | Ghi kết quả khớp tiền hoặc còn chênh lệch cùng Δ và d. |
| 8. Exceptions | Nếu đầu vào không qua BR-B-01, giữ mở và ghi lý do. |
| 9. Edge cases | Δ=0 đạt, Δ=+1 và −1 đều có d=1, không đạt. |
| 10. UAT scenarios / UAT ID | UAT-B01, UAT-B02, UAT-B03, UAT-B13, UAT-B15, UAT-B16, UAT-B17, UAT-B23, UAT-B24, UAT-B25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 3, 5–6 · DEC-003, trong Demo MVP. |
| 12. Applicability | Áp dụng cho Δ theo DEC-003 trên cặp đủ căn cứ. |
| 13. Non-conclusion conditions | Khớp tiền hay còn lệch đều chưa xác định trạng thái đối soát cuối cùng. |

#### BR-B-04 · Giải thích gross/net bằng chứng từ · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-B-04 |
| 2. Business objective | Xác định phần phí hoặc điều chỉnh có thể quy về giao dịch. |
| 3. Source / Decision ID | DEC-004 · PLAN Phase 2, KH8 §7.1–7.2, §11. |
| 4. Preconditions | Cặp hợp lệ, cùng sự kiện, đơn vị VND, chiều và vai trò gross/net đã rõ. |
| 5. Input | G là gross trước phí, N là net thực nhận, F là phí khấu trừ không âm, J là điều chỉnh có dấu (tăng +, giảm −). |
| 6. Business logic | Riêng chiều thu khi chứng từ xác nhận mô hình: N dự kiến = G − F + J. Tính mỗi khoản đúng một lần. Chỉ dùng 0 cho khoản được xác nhận không phát sinh. Cần chứng từ chỉ được giao dịch, số tiền, đơn vị, đồng tiền, ý nghĩa, chiều và quan hệ với gross/net. |
| 7. Expected result | Giữ G,N và từng chứng từ. Giá trị 0 tự nó chưa chứng minh không có phí hay điều chỉnh. Với phần đã chứng minh, tính dư r = G − F + J − N. Khi bộ chứng từ mới xác nhận một phần, ghi r là phần còn phải giải thích. |
| 8. Exceptions | Phí/điều chỉnh chưa có hoặc xung đột bằng chứng thì ghi điều thiếu, không tự điền phí bằng G−N. Khi chứng từ mới mâu thuẫn với bằng chứng đã xác nhận, đánh giá lại phần bị ảnh hưởng và ngừng sử dụng khoản phí hoặc điều chỉnh đang tranh chấp. Giữ bằng chứng độc lập còn tin cậy, mọi ghi nhận nguồn và cả hai chứng từ. Không tự chọn theo thứ tự hay kết quả thuận lợi. Nếu mâu thuẫn chưa giải quyết ảnh hưởng kết luận, ghi INSUFFICIENT_EVIDENCE, kể cả khi một cách tính cho dư 0. |
| 9. Edge cases | Hai chứng từ cùng sự kiện phí tính một lần khi có căn cứ. N đã chứa phí thì không khấu trừ lần nữa. |
| 10. UAT scenarios / UAT ID | UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B26 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 4–6 · DEC-004, trong Demo MVP. Bổ sung REV-B-05: Product Owner · 09/12/2026 · «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 3–5. |
| 12. Applicability | Chỉ phí hoặc điều chỉnh có chứng từ cấp giao dịch trong mô phỏng. |
| 13. Non-conclusion conditions | Nếu cấu trúc phí, chiều, nguồn gốc hoặc danh tính khoản còn mâu thuẫn thì chưa kết luận nguyên nhân. |

#### BR-B-05 · Phân loại mức giải thích · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-B-05 |
| 2. Business objective | Cho chuyên viên biết phần đã xác nhận và phần cần rà. |
| 3. Source / Decision ID | DEC-004 · PLAN Phase 2, KH8 §7.1–7.2, §11. |
| 4. Preconditions | Đã xác định cặp và rà phạm vi chứng từ theo BR-B-04. |
| 5. Input | Khoảng cách quan sát, chứng từ độc lập, phần đã xác nhận, phần dư. |
| 6. Business logic | FULLY_EXPLAINED khi mô hình hợp lệ, hết mâu thuẫn, r=0 và chứng từ bao phủ đầy đủ. PARTIALLY_EXPLAINED khi có khoản giải thích được một phần khoảng cách và còn dư. UNEXPLAINED khi hồ sơ đủ để xác nhận không có khoản nào giải thích khoảng cách. INSUFFICIENT_EVIDENCE khi thiếu bằng chứng cần để xác nhận nguyên nhân hoặc mô hình, hồ sơ thiếu căn cứ cho khoản đang xét, mâu thuẫn hoặc chưa xác nhận cơ sở. |
| 7. Expected result | Ghi ngữ nghĩa đánh giá tiền, phần dư có thể kiểm chứng, phần chưa biết và từng chứng từ. Danh mục trạng thái cuối thuộc D. |
| 8. Exceptions | Khoản giải thích vượt khoảng cách hoặc trái chiều chưa chứng minh thì chuyển rà, ghi rõ điểm mâu thuẫn. Áp dụng REV-B-05 của BR-B-04: loại khoản tranh chấp khỏi phần đã xác nhận, giữ phần độc lập, kết luận INSUFFICIENT_EVIDENCE khi mâu thuẫn ảnh hưởng đánh giá. |
| 9. Edge cases | Cùng khoảng cách quan sát có thể có phân loại khác nhau tùy chứng từ. |
| 10. UAT scenarios / UAT ID | UAT-B04, UAT-B05, UAT-B06, UAT-B07, UAT-B19, UAT-B20, UAT-B21, UAT-B22, UAT-B26 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002B & PREPARE HUMAN UAT», mục 4–6 · DEC-004, trong Demo MVP. Bổ sung REV-B-05: Product Owner · 09/12/2026 · «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 3–5. |
| 12. Applicability | Phục vụ rà nguyên nhân về tiền. Không sửa tiền gốc, không thực hiện điều chỉnh tài chính. |
| 13. Non-conclusion conditions | Giải thích đủ về tiền chưa xác nhận Timing, trạng thái, kết quả cuối hay KPI. |

### Truy vết các đại lượng và bàn giao

| Đại lượng | Khi nào được ghi | Đường truy bắt buộc |
|---|---|---|
| Khoảng cách quan sát I−P | Hai ghi nhận liên kết, giá trị hợp lệ cùng sự kiện, đơn vị và chiều, ý nghĩa từng số đã rõ, phép trừ có ý nghĩa mô tả. Có thể là gross so với net. | I1/P1 → tiền gốc, chứng từ M → phép trừ. Chưa suy ra phí. |
| Δ và d nghiệp vụ | Cùng cơ sở theo BR-B-01. Áp DEC-003 và biên 0. | I1/P1, M → Δ=I−P → d=giá trị tuyệt đối của Δ → khớp tiền hoặc còn lệch. |
| Residual | Mô hình giao dịch thu và các khoản đưa vào phép tính đã có bằng chứng theo DEC-004. | Gross, phí, điều chỉnh có dấu, Actual_net và từng phiếu → Expected_net=Gross−Fee+Signed_adjustment → Residual=Expected_net−Actual_net. Ghi rõ phần còn thiếu nếu chỉ giải thích được một phần. |

Nếu chưa có liên kết hoặc căn cứ cho phép tính tương ứng, giữ giá trị gốc, ghi lý do và để trống kết quả tính. **Giả định** chỉ sử dụng chứng từ giả lập đúng phạm vi từng ca. **Rủi ro** gồm suy diễn phí từ khoảng cách quan sát, tính hai lần và xem phần dư 0 như bằng chứng hoàn tất. Câu hỏi mở tại CHG-013 đã được PO giải quyết bằng REV-B-05, thể hiện ở BR-B-04/05 và B26.

**Bàn giao dự kiến.** C nhận cặp hợp lệ, nhóm liên kết còn mở, kết quả tiền và bằng chứng gốc, chưa có quyết định ngưỡng thời gian. D nhận Δ/d, điều kiện d=0, lý do chưa so được, bốn ngữ nghĩa giải thích, phần dư và dấu hiệu cần rà. E nhận giá trị gốc, giá trị đủ căn cứ, điều kiện áp dụng và dẫn chiếu từng khoản để xem xét tổng hợp. Quy tắc thời gian, trạng thái cuối và công thức KPI chờ task tương ứng.

### Lịch sử phân tích trước CHG-013

Các phương án và câu hỏi dưới đây lưu hồ sơ DRAFT. PO đã chọn so khớp chính xác và chuẩn chứng từ tại DEC-003/004. Ngưỡng VND cố định và ngưỡng phần trăm chỉ thuộc lịch sử.

### DEC-003 · Ba lựa chọn tolerance

| Phương án và mục đích | Căn cứ, biên và phép thử | Ưu điểm, hạn chế và tác động D/E |
|---|---|---|
| A · So đúng từng đồng. Khuyến nghị cho demo vì chưa có chứng cứ về sai số chấp nhận. | d=0 đạt, d>0 lệch. B01 và B02 kiểm tra 0 và dương. | Dễ tái hiện, ít nguy cơ che lệch nhỏ, có thể tăng số khoản cần rà. E còn phải chốt cách đếm. |
| B · Sai số cố định khi PO có căn cứ số đồng cho phép. | Trong biên khi d≤T. Minh họa riêng B15–17 với T giả lập 100 VND và d=99/100/101. | Dễ giải thích nhưng cùng ngưỡng có ảnh hưởng tương đối lớn ở khoản nhỏ. D có thể giảm số cờ, E phải giữ d thực tế. |
| C · Sai số tỷ lệ nếu PO xác nhận mức sai số và cơ sở mẫu số. | Trong biên khi 100d≤p×giá trị tuyệt đối của I. Minh họa I=10.000, p giả lập 1%, d=99/100/101. I=0 để mở. | Thay đổi theo quy mô, có thể che lệch tiền lớn ở giao dịch lớn. D/E cần thêm mẫu số và xử lý ca 0. |

Các tham số này thuộc lần kiểm tra DRAFT trước CHG-013.

### Các phương án đã trình trước quyết định ngày 09/12/2026

Phạm vi chung của từng lựa chọn là một giao dịch demo. Mã ca của từng BR ở trường 10. C tiếp nhận căn cứ nhận diện và kết quả tiền riêng với thời gian. D tiếp nhận lý do chưa so được, kết quả biên và phần dư để xét ngoại lệ. E tiếp nhận tiền gốc và phần giải thích để tự xác định KPI. Tại thời điểm bàn giao B, cả ba task chưa bắt đầu.

| Câu hỏi | Phương án, khuyến nghị và đánh đổi | BR / UAT |
|---|---|---|
| DEC-003 · Cơ sở và dữ kiện lỗi | Khuyến nghị yêu cầu cùng cơ sở có chứng từ và giữ riêng lý do chưa so được. Phương án khác là rà tay mọi cặp. Cổng rõ giúp tái hiện nhưng phụ thuộc bằng chứng ngữ nghĩa. | 01 · B08–14, B18, B23 |
| DEC-003 · Chiều chênh | I−P hoặc P−I. Khuyến nghị I−P để đọc từ sổ nội bộ. Đổi chiều sẽ đảo dấu ở D/E. | 02 · B01–03, B23 |
| DEC-003 · Ngưỡng và biên | Chọn A/B/C theo bảng trên. Với B/C đề xuất bao gồm điểm bằng ngưỡng thay vì biên nghiêm ngặt. Cần chốt mẫu số, ca 0 và tham số trước khi sử dụng. | 03 · B13, B15–17 |
| DEC-004 · Phí và chứng từ | Chọn cầu nối có chứng từ theo BR-B-04 hoặc chỉ so cùng gross/gross, net/net và chuyển toàn bộ ca khác sang rà. Khuyến nghị cầu nối trong phạm vi chứng minh được, đổi lại phải kiểm tra căn cứ từng khoản. | 04 · B04–07, B21 |
| DEC-004 · Điều chỉnh | Chỉ nhận khoản cấp giao dịch có dấu và chứng từ hoặc hoãn mọi điều chỉnh. Khuyến nghị lựa chọn đầu, giữ nguyên tiền gốc, tránh phân bổ theo lô hoặc đếm hai lần. | 04 · B19–21 |
| DEC-004 · Phần dư, thiếu hoặc mâu thuẫn | Chọn bốn mức tại BR-B-05 hoặc chỉ dùng hai nhóm đủ/chờ rà. Khuyến nghị bốn mức để D phân biệt hồ sơ thiếu với hồ sơ đầy đủ nhưng còn lệch. Chi phí là phải xác nhận độ bao phủ của hồ sơ. | 05 · B04–07, B19–22 |

**ASSUMPTION.** Chứng từ giả lập trong mỗi ca chỉ xác nhận đúng các dữ kiện nêu trong ca. **OPEN QUESTION.** PO cần chốt các lựa chọn trên, đặc biệt thẩm quyền chứng từ phí, chiều dùng công thức, ngưỡng và phạm vi điều chỉnh. **Rủi ro.** Nhầm số tiền sau phí với trước phí, suy ngược phí từ chênh hoặc cộng trùng hai chứng từ sẽ làm sai số dư và việc phân loại ở D/E. F cần kiểm tra lại mỗi BR sau khi có quyết định.

## TASK-002C · Timing · DONE

**CHG-015 · 09/12/2026.** Sau DRAFT REVIEW PASS, Product Owner duyệt DEC-005, phương án B, chuẩn bằng chứng và REV-C-01–04 cho Demo MVP. PO nghiệm thu C tại CHG-016. Đầu vào từ A là cặp và các nhóm chưa liên kết; từ B là kết quả tiền và bằng chứng gốc, kể cả khoản tranh chấp. Không dùng thời gian để giải quyết Matching hoặc suy Timing từ kết quả tiền.

### Business Requirements và Requirements Traceability Matrix

Từ DEC-001, [nhu cầu tại phạm vi §16](phase_1_mvp_scope.md), [KH8 §7.1–7.3](../PayRecon_Implementation_Plan_2026.docx) và [DEC-005 đã duyệt](../project-management/decision_log.md#dec-005), mỗi yêu cầu dẫn tới ca tái hiện trong [UAT](phase_2_business_uat.md). KH8 minh họa báo lệch khi độ lệch tuyệt đối **lớn hơn 48 giờ**.

| Yêu cầu và người dùng | Đầu ra | Decision và BR | Ca tiêu biểu |
|---|---|---|---|
| REQ-C-01 · Nhân viên xác định cặp và hai mốc đủ căn cứ | Reconciliation Results | DEC-005, BR-C-01/02, phụ thuộc DEC-002/006 | C01, C08–14, C17–19, C23 |
| REQ-C-02 · Chuyên viên rà hướng, độ trễ và biên | Exception List | DEC-005, BR-C-03 | C02–07, C20–21, C24–25 |
| REQ-C-03 · Cả hai vai trò truy từ kết quả về mốc gốc và lý do giữ mở | Source Traceability | DEC-005, BR-C-01–04 | C01–25 |
| REQ-C-04 · BA/PO cần dữ kiện ngày, kỳ và phạm vi rà | Business Summary, đầu vào E | DEC-005, BR-C-04; kỳ KPI chờ DEC-007 | C15–17, C22 |

**Từ vựng nghiệp vụ.** Phát sinh là thời điểm tạo giao dịch; thanh toán là sự kiện trả tiền; ghi nhận là lúc đối tác ghi sổ; quyết toán là lúc kết toán với đối tác; nhận dữ liệu là lúc hệ thống nhận bản ghi. Để so hai dấu thời gian, cần chứng từ xác nhận sự kiện được biểu diễn ở từng phía. Ngày nghiệp vụ là ngày theo múi giờ nghiệp vụ. Kỳ báo cáo cần thêm quy ước chốt kỳ.

#### BR-C-01 · Cặp và sự kiện so được · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-C-01 |
| 2. Business objective | Biết vì sao hai mốc thuộc cùng cơ sở nghiệp vụ. |
| 3. Source / Decision ID | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. |
| 4. Preconditions | Cặp 1:1 đã qua DEC-002/006. Rà M cho từng nguồn. |
| 5. Input | I1/P1, mã sự kiện và chứng từ giải thích mốc. |
| 6. Business logic | Chỉ so thời điểm thanh toán do nội bộ ghi với thời điểm thanh toán do đối tác ghi cho cùng sự kiện. Quy ước nghiệp vụ hoặc chứng từ giả lập phải xác nhận loại sự kiện ở từng phía. Cần biết phạm vi, múi giờ và độ chính xác, đồng thời giải quyết mâu thuẫn ảnh hưởng phép so. Tiền hoặc giờ giống nhau không xác lập cặp. |
| 7. Expected result | Ghi cặp, loại mốc, căn cứ và khả năng so hoặc lý do giữ mở. |
| 8. Exceptions | Nhận bảng, ghi sổ đối tác, phát sinh đơn và quyết toán cần chứng cứ riêng; không mặc định cùng nghĩa với thanh toán. |
| 9. Edge cases | Hai giá trị giống từng ký tự vẫn có thể khác sự kiện. |
| 10. UAT scenarios / UAT ID | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C09, UAT-C10, UAT-C11, UAT-C12, UAT-C13, UAT-C14, UAT-C15, UAT-C16, UAT-C17, UAT-C18, UAT-C19, UAT-C20, UAT-C21, UAT-C22, UAT-C23, UAT-C24, UAT-C25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002C & PREPARE HUMAN UAT», mục 3.1, 4–5, DEC-005 · chỉ trong Demo MVP theo DEC-001. |
| 12. Applicability | Hai nguồn demo cấp giao dịch; kết quả Amount & Fees là thông tin độc lập. |
| 13. Non-conclusion conditions | Thiếu cặp, một phía chưa xuất hiện, chưa rõ ngữ nghĩa hay có mâu thuẫn ảnh hưởng kết luận thì chưa tính. |

#### BR-C-02 · Trục thời gian và độ chính xác · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-C-02 |
| 2. Business objective | Đưa hai biểu diễn về cùng thời điểm có thể kiểm chứng. |
| 3. Source / Decision ID | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. |
| 4. Preconditions | Có dữ liệu gốc và căn cứ để kiểm tra ý nghĩa, múi giờ, độ chính xác. |
| 5. Input | Chuỗi gốc, offset rõ ràng hoặc quy ước múi giờ nguồn được PO duyệt, mức chính xác. |
| 6. Business logic | Đọc đúng offset, quy về cùng trục UTC để so, biểu diễn ngày nghiệp vụ tại Asia/Ho_Chi_Minh (UTC+7). Lưu riêng giá trị gốc, zone nguồn, biểu diễn quy chiếu và chứng từ. Không làm tròn trước khi xét ngưỡng. |
| 7. Expected result | Có thời điểm so được hoặc chỉ rõ thông tin thiếu. |
| 8. Exceptions | Thiếu mốc, ngày sai, múi giờ chưa rõ hay chứng từ trái nhau thì giữ nguyên và chuyển rà. |
| 9. Edge cases | Ngày đơn lẻ không tự nhận giờ 00:00. Khi độ chính xác không đủ phân biệt hai phía của biên, giữ mở. |
| 10. UAT scenarios / UAT ID | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C09, UAT-C10, UAT-C11, UAT-C12, UAT-C13, UAT-C15, UAT-C16, UAT-C17, UAT-C19, UAT-C20, UAT-C21, UAT-C24, UAT-C25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002C & PREPARE HUMAN UAT», mục 3.2, 4–5, DEC-005 · chỉ trong Demo MVP theo DEC-001. |
| 12. Applicability | Chỉ dùng quy đổi khi offset hoặc zone nguồn có căn cứ. |
| 13. Non-conclusion conditions | Múi giờ nghiệp vụ không chứng minh múi giờ của nguồn. Thời gian thiếu không bằng 0. |

#### BR-C-03 · Chênh lệch và toán tử biên · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-C-03 |
| 2. Business objective | Để BA/PO tái hiện hướng và độ lớn chênh lệch. |
| 3. Source / Decision ID | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. |
| 4. Preconditions | Đã qua cổng cặp, sự kiện, zone và độ chính xác. |
| 5. Input | Hai thời điểm trên cùng trục, độ chính xác nguồn. |
| 6. Business logic | Δt = T_partner − T_internal, d_t = abs(Δt). Δt dương là mốc đối tác muộn hơn, âm là sớm hơn. Bằng 0 là cùng thời điểm theo độ chính xác được xác nhận. Ngưỡng đối xứng 48 giờ liên tục = 172800 giây. Trong ngưỡng khi d_t ≤ 172800; ngoài ngưỡng khi d_t > 172800. Đúng biên ở cả hai chiều đều trong ngưỡng. |
| 7. Expected result | Ghi một trong ba kết quả: trong ngưỡng, ngoài ngưỡng, chưa đủ căn cứ đánh giá. Khi tính được, ghi cả Δt và d_t theo giây, dẫn đến I1/P1/M. Khi thiếu căn cứ, giữ nguồn và ghi thông tin cần rà. |
| 8. Exceptions | Khi chưa đủ căn cứ, để trống kết quả tính và ghi lý do. |
| 9. Edge cases | Giữ nguyên 1 giây ở sát biên; +48h và −48h cùng độ lớn nhưng khác hướng. |
| 10. UAT scenarios / UAT ID | UAT-C01, UAT-C02, UAT-C03, UAT-C04, UAT-C05, UAT-C06, UAT-C07, UAT-C08, UAT-C15, UAT-C16, UAT-C20, UAT-C21, UAT-C24, UAT-C25 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002C & PREPARE HUMAN UAT», mục 3.3–3.5, 6, DEC-005 · chỉ trong Demo MVP theo DEC-001. |
| 12. Applicability | Đánh giá Timing trong mô phỏng; tách riêng kết quả tiền. |
| 13. Non-conclusion conditions | Dấu không chứng minh chậm thanh toán, lỗi đồng hồ hay nguyên nhân. Timing chưa xác lập kết quả đối soát cuối. |

#### BR-C-04 · Ngày và kỳ nghiệp vụ · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-C-04 |
| 2. Business objective | Giúp chuyên viên phân biệt độ trễ liên tục với ranh giới kỳ. |
| 3. Source / Decision ID | DEC-005 · KH8 §7.1–7.3 · phạm vi DEC-001. |
| 4. Preconditions | Biết phạm vi dữ liệu và có căn cứ cho ngày địa phương nào được ghi. |
| 5. Input | Ngày mỗi phía theo Asia/Ho_Chi_Minh, mốc gốc, phạm vi kỳ và thông tin phía còn thiếu. |
| 6. Business logic | Ghi ngày địa phương từng nguồn, đánh dấu khác ngày/tháng hoặc khác kỳ khi lịch chốt được xác nhận. Xét thời gian trôi qua độc lập với ngày/kỳ. Phân biệt phạm vi kỳ dữ liệu đang rà, ngày nghiệp vụ mỗi phía và kỳ phân bổ Business Summary/KPI. Nếu thiếu căn cứ về kỳ, ghi phần còn mở; DEC-007 sẽ quyết định kỳ KPI. |
| 7. Expected result | Dẫn chiếu hai ngày và phạm vi đã rà; nêu rõ phần chưa xác định về kỳ. |
| 8. Exceptions | Nếu chỉ thấy một phía trong kỳ, ghi phía còn thiếu trong phạm vi ấy, không tạo mốc cho phía kia. |
| 9. Edge cases | 23:59:59 đến 00:00:01 có thể chỉ cách hai giây dù qua tháng. |
| 10. UAT scenarios / UAT ID | UAT-C15, UAT-C16, UAT-C17, UAT-C22 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002C & PREPARE HUMAN UAT», mục 3.2, 5.1, DEC-005 · chỉ trong Demo MVP theo DEC-001. |
| 12. Applicability | Bàn giao dấu hiệu qua kỳ cho D/E. Kỳ KPI thuộc DEC-007. |
| 13. Non-conclusion conditions | Chưa có lịch chốt hoặc nguồn ngoài kỳ thì không suy ra phân bổ KPI hay giao dịch không tồn tại. |

### Lịch sử phân tích DEC-005 tại CHG-014

Bảng dưới lưu các phương án và câu hỏi trước phê duyệt. Theo CHG-015 chỉ phương án B có hiệu lực. A và C chỉ dùng đối chiếu lịch sử.

Phạm vi của mọi lựa chọn là hai nguồn giả lập cấp giao dịch. Các ca ở trường 10 là đường truy chi tiết. Mỗi phương án dưới đây chỉ có thể dùng khi cả hai mốc đủ căn cứ.

| Phương án tolerance | Căn cứ, ngưỡng và toán tử | Ưu điểm, hạn chế, rủi ro và ảnh hưởng D/E |
|---|---|---|
| A · Cùng thời điểm | Đạt nếu d_t=0 giây, lệch nếu >0. Phù hợp khi hai nguồn chứng thực cùng thời điểm với độ chính xác tương thích. | Dễ kiểm tra, nhạy cả sai khác nhỏ. Có thể làm tăng cờ ngoại lệ ở D và số khoản cần rà ở E. |
| B · Cửa sổ đối xứng | Đạt nếu d_t≤172800 giây; báo lệch khi >172800. Khuyến nghị PO xem xét trước vì sát ví dụ KH8 và tái hiện được cả hai phía biên. | Đơn giản; có thể bỏ sót khoản đối tác sớm bất thường. Giữ dấu và độ lớn để D/E rà lại. |
| C · Cửa sổ có hướng | Minh họa đạt nếu 0≤Δt≤172800 giây. Δt<0 hoặc >172800 chuyển rà. Phù hợp nếu PO chứng minh được thứ tự sự kiện. | Phát hiện mọi mốc đối tác sớm nhưng có thể tăng cờ sai. D cần biết hướng, E cần phân biệt cờ theo phương án. |

48 giờ liên tục là 172800 giây. Hai ngày lịch chỉ dựa trên nhãn ngày, ví dụ C06 vẫn cách hai ngày lịch nhưng vượt 48 giờ một giây. Hai ngày làm việc phụ thuộc lịch nghỉ và giờ làm, không có lịch đó trong demo.

| Câu hỏi PO cần chốt | Khuyến nghị PROPOSED, lựa chọn khác và đánh đổi | BR / UAT |
|---|---|---|
| Cặp sự kiện nào? | So thanh toán nội bộ với mốc thanh toán phía đối tác. So thanh toán với ghi sổ chỉ khi PO định nghĩa mục tiêu đo độ trễ khác. Giới hạn hẹp giảm nhầm nghĩa nhưng nhiều ca có thể để mở. | 01 · C01, C14, C23 |
| Bằng chứng ngữ nghĩa? | Yêu cầu M chỉ ra từng mốc và sự kiện thay vì suy từ tên cột. Dễ truy vết, phụ thuộc chất lượng chứng từ. | 01 · C14, C19 |
| Múi giờ? | Cùng trục UTC và ngày nghiệp vụ Việt Nam; có thể so trực tiếp nếu cả hai offset đã được xác nhận giống nhau. Giữ bản gốc để tránh đổi ngày sai. | 02/04 · C08–09, C15–16 |
| Chiều công thức? | Đề xuất P−I để dấu dương biểu thị muộn; I−P khả thi nhưng đảo dấu bàn giao. Giữ d_t cho cửa sổ đối xứng. | 03 · C02–03 |
| Ngưỡng? | So sánh A/B/C ở trên; ưu tiên B cho demo, chờ chuẩn nghiệp vụ của PO. | 03 · C04–07 |
| Toán tử biên? | Đề xuất báo khi > thay vì ≥48h, bám KH8. Đổi toán tử làm đổi đúng các ca tại biên. | 03 · C05, C07 |
| Mốc sớm? | B vẫn giữ dấu âm và xét độ lớn; C chuyển rà mọi mốc sớm nếu có căn cứ thứ tự. Không suy diễn nguyên nhân. | 03 · C03, C07 |
| Qua ngày/kỳ? | Giữ cả hai ngày, chỉ đánh dấu khác kỳ khi có lịch chốt; phương án gán ngay một kỳ đòi hỏi quyết định riêng. Có thể phải để mở kỳ báo cáo. | 04 · C15–17, C22 |
| Dữ kiện thiếu, sai, mâu thuẫn? | Đề xuất giữ nguyên và yêu cầu chứng từ; có thể rà tay bổ sung trước khi tính. Tốn công nhưng tránh tạo kết quả từ mốc tự điền. | 01/02 · C09–14, C17–19, C23 |

### Giới hạn và bàn giao sau CHG-015

**ASSUMPTION.** Các phiếu M giả lập có độ tin cậy trong đúng phạm vi từng ca. **OPEN QUESTION.** Cách phân bổ kỳ vào Business Summary/KPI chờ DEC-007. Ngưỡng 48 giờ chỉ áp dụng cho Demo MVP, chưa xác minh SLA của đối tác thực tế. **Rủi ro.** Nhầm mốc nhận file với lúc thanh toán, tự điền giờ 0, làm tròn tại biên hoặc dùng ngày lịch thay giây liên tục sẽ đổi kết quả.

**Bàn giao dự kiến.** D nhận điều kiện liên kết, nhóm nhiều ứng viên và dấu hiệu trùng từ A; kết quả so tiền chính xác, phí, điều chỉnh, phần dư và chứng từ mâu thuẫn từ B; ba kết quả Timing, Δt, d_t và lý do thiếu căn cứ từ C. Giữ các dấu hiệu đồng thời để D xem xét phân loại, chuẩn hóa và ưu tiên. E nhận các đại lượng truy nguồn, điều kiện đủ/chưa đủ để tính, ngày nghiệp vụ mỗi phía và câu hỏi phân bổ kỳ. F nhận bốn BR, ma trận, UAT, bằng chứng DEC-005 và giới hạn. Khi rà Business-to-Data Handoff, cần đối chiếu hai mốc gốc, sự kiện, liên kết, offset/zone nguồn, độ chính xác, phạm vi kỳ và chứng từ với từng kết quả hoặc lý do chưa tính. D–F chưa bắt đầu.

## TASK-002D · Exception Classification & Decision Table · DONE

**CHG-019.** PO nghiệm thu cấp task sau khi xác minh D60. Phần dưới ghi bằng chứng phê duyệt BR và mốc trình trước nghiệm thu.

**CHG-018 · 09/12/2026.** Reviewer xác nhận FINAL DRAFT REVIEW PASS. Product Owner phê duyệt [DEC-010](../project-management/decision_log.md#dec-010) cho Demo MVP. HUMAN UAT cấp task còn PENDING.

Giữ riêng tám lớp: trạng thái giao dịch từng nguồn, Matching, Duplicate, Amount & Fees, Timing, outcome đối soát, các reason và trạng thái công việc rà soát. Một đơn vị trong cùng phạm vi/lần rà có một outcome và outcome basis, tối đa một primary cùng mọi additional có chứng cứ. Nhân viên đối soát ghi phiếu. Chuyên viên rà lại từng chứng cứ và phần còn thiếu. Chỉ ghi nhận đã giải quyết khi có căn cứ. [Mapping, ma trận và DT](phase_2_decision_table.md) · [Bảng HUMAN UAT](phase_2_business_uat.md)

### Bảng chuẩn hóa trạng thái · REV-D-01

KH8 §7.1–3 nêu ví dụ và nhóm trạng thái, không cung cấp từ điển đầy đủ theo nguồn, phiên bản hoặc mốc hiệu lực. Phase 1 xác nhận nhu cầu đối chiếu, chưa xác minh từ điển thực địa. Mỗi dòng áp dụng riêng cho nguồn giả lập đã nêu. **T** là thời điểm nghiệp vụ cần đánh giá. **V** là phiên bản raw có khoảng hiệu lực chứa T. **S-I/S-P** là phiếu giả lập của đúng nguồn, ghi sự kiện, định nghĩa, phạm vi và hiệu lực. **K** yêu cầu cả raw, nguồn, sự kiện, nghĩa và V khớp. **N** là thiếu một điều kiện K, xung đột chứng từ hoặc không biết chọn phiên bản nào ở T: giữ raw và mọi phiên bản, chưa chuẩn hóa (UNKNOWN); không tự lấy mới nhất. Hàng UNKNOWN lưu trạng thái chưa ánh xạ, không chứng minh thất bại. Với settled của sự kiện quyết toán, K không thỏa. Danh mục tối thiểu: SUCCESS, FAILED, PENDING, CANCELLED và UNKNOWN.

| Mapping ID | Nguồn | Raw nguyên văn | Sự kiện | Nghĩa | Chuẩn hóa | Hiệu lực | Bằng chứng | Điều kiện ánh xạ | Chưa ánh xạ | Tham chiếu | UAT-D | Approval |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| MAP-D-01 | I | paid | Thanh toán | Đã trả | SUCCESS | V tại T | S-I | K | N | KH8 §7.3 | 01,09,54 | APPROVED |
| MAP-D-02 | I | completed | Thanh toán | Hoàn tất trả | SUCCESS | V tại T | S-I | K | N | KH8 §7.2–3 | 10 | APPROVED |
| MAP-D-03 | P | settled | Thanh toán | Xác nhận trả thành công | SUCCESS | V tại T | S-P | K | N hoặc chỉ chứng minh quyết toán | KH8 §7.2–3 | 01,10 | APPROVED |
| MAP-D-04 | P | success | Thanh toán | Hoàn tất | SUCCESS | V tại T | S-P | K | N | KH8 §7.2; phía P giả lập | 55 | APPROVED |
| MAP-D-05 | I | failed | Thanh toán | Thất bại | FAILED | V tại T | S-I | K | N | KH8 §7.1; phía I giả lập | 34,44 | APPROVED |
| MAP-D-06 | P | failed | Thanh toán | Thất bại | FAILED | V tại T | S-P | K | N | KH8 §7.3 | 09,34,44 | APPROVED |
| MAP-D-07 | I | pending | Thanh toán | Đang xử lý | PENDING | V tại T | S-I | K | N | KH8 §7.1; phía I giả lập | 45 | APPROVED |
| MAP-D-08 | P | pending | Thanh toán | Đang xử lý | PENDING | V tại T | S-P | K | N | KH8 §7.1; phía P giả lập | 36,45 | APPROVED |
| MAP-D-09 | I | done | Thanh toán | Đã trả | SUCCESS | V tại T | S-I | K | N | Giả lập | 11,51 | APPROVED |
| MAP-D-10 | P | done | Thanh toán, bước tiếp nhận | Đã tiếp nhận, còn xử lý | PENDING | V tại T | S-P | K | N | Giả lập | 11,51 | APPROVED |
| MAP-D-11 | I | cancelled | Thanh toán | Hủy | CANCELLED | V tại T | S-I | K | N | Giả lập | 53 | APPROVED |
| MAP-D-12 | P | cancelled | Thanh toán | Hủy | CANCELLED | V tại T | S-P | K | N | Giả lập | 53 | APPROVED |
| MAP-D-13 | I | refunded | Có thể là hoàn tiền | Chưa xác minh cho sự kiện trả | UNKNOWN | V tại T | S-I | Chỉ ghi raw/UNKNOWN | N | KH8 §7.1 nêu nhóm; raw I giả lập | 46 | APPROVED |
| MAP-D-14 | P | refunded | Có thể là hoàn tiền | Chưa xác minh cho sự kiện trả | UNKNOWN | V tại T | S-P | Chỉ ghi raw/UNKNOWN | N | KH8 §7.1 nêu nhóm; raw P giả lập | 43,46,54 | APPROVED |
| MAP-D-15 | I | ∅ / raw khác | Chưa xác định | Chưa xác định | UNKNOWN | V tại T | S-I | Chỉ ghi raw/UNKNOWN | N | Giả lập | 33 | APPROVED |
| MAP-D-16 | P | ∅ / raw khác | Chưa xác định | Chưa xác định | UNKNOWN | V tại T | S-P | Chỉ ghi raw/UNKNOWN | N | Giả lập | 12,33 | APPROVED |

### Business Rules

#### BR-D-01 · Chuẩn hóa trạng thái nguồn · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-D-01 |
| 2. Business objective | Giữ được nghĩa trạng thái tại từng phía trước khi so. |
| 3. Source / Decision ID | KH8 §7.1–7.3, Phase 1 §16, DEC-001; căn cứ nhận diện từ DEC-002. Căn cứ hiện hành DEC-010. |
| 4. Preconditions | Biết nguồn, đối tượng và mốc hiệu lực của giá trị. |
| 5. Input | Raw nguyên văn, nguồn, phiên bản và phiếu S-I/S-P. |
| 6. Business logic | Áp bảng theo nguồn, nghĩa có chứng từ và thời điểm. Chỉ so hai trạng thái cấp cặp khi A cho phép. Hai SUCCESS có nghĩa tương thích; hai nghĩa có chứng cứ xác nhận không tương thích cho cùng sự kiện và T sinh S_DIFF; cùng FAILED cuối hoặc cùng PENDING/CANCELLED đã xác nhận sinh S_NONFINAL theo bảng tương thích. Chỉ FAILED cuối đã xác nhận trong phạm vi làm căn cứ X; PENDING/CANCELLED giữ U nếu không có ngoại lệ độc lập. |
| 7. Expected result | Giữ riêng raw và chuẩn hóa hai phía, căn cứ và thời điểm. |
| 8. Exceptions | Thiếu giá trị hoặc chưa có ánh xạ → S_UNKNOWN. Chứng từ xung đột → E_CONFLICT. |
| 9. Edge cases | Không tự chọn trạng thái mới nhất. Hai FAILED không chứng minh đối soát thành công. |
| 10. UAT scenarios / UAT ID | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. |
| 11. Approval evidence | Product Owner · 09/12/2026 · DEC-010, mục 1 và 3–12 của «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT» · CHG-018. |
| 12. Applicability | Cấp ghi nhận và cặp tại mốc rà mô phỏng. |
| 13. Non-conclusion conditions | Tên raw giống nhau hoặc khác nhau chưa đủ kết luận tương thích. |

#### BR-D-02 · Ghi nhận các chiều và lý do · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-D-02 |
| 2. Business objective | Nhân viên và chuyên viên có thể kiểm chứng từng dấu hiệu độc lập. |
| 3. Source / Decision ID | DEC-001, DEC-002–006 và REV-B-05; 21 mã đã duyệt tại DEC-010. |
| 4. Preconditions | Biết phạm vi rà, từng ghi nhận và tập ứng viên. |
| 5. Input | Đầu ra A–C, raw hai phía, BR và chứng từ từng đánh giá. |
| 6. Business logic | Áp điều kiện kích hoạt/loại trừ tại từ điển. Khi chưa có cặp, giữ chất lượng dòng và nhóm; tiền, phí, Timing cấp cặp là NA. Giữ tất cả dấu hiệu có chứng cứ. Phân hoạch mỗi ứng viên vào đúng một cặp/nhóm/đơn lẻ trong lần rà. Mã rỗng không là căn cứ gộp. Đối chiếu hợp và giao các đơn vị; ghi lịch sử khi chứng cứ mới làm thay đổi nhóm. |
| 7. Expected result | Tập lý do có cấp độ, giá trị nguồn, chứng cứ và phần còn thiếu. |
| 8. Exceptions | Nhập lại nguyên vẹn tự nó không sinh lý do. Khoản tranh chấp không dùng như đã xác nhận. |
| 9. Edge cases | Thiếu dữ kiện ở dòng có thể đi cùng nhóm nhiều ứng viên. |
| 10. UAT scenarios / UAT ID | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. |
| 11. Approval evidence | Product Owner · 09/12/2026 · DEC-010, mục 1 và 3–12 của «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT» · CHG-018. |
| 12. Applicability | Lần xuất hiện, dòng, ứng viên, nhóm hoặc cặp trong demo. |
| 13. Non-conclusion conditions | NA không chứng minh khớp; UNKNOWN không chứng minh sai khác. |

#### BR-D-03 · Tổng hợp kết quả đối soát · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-D-03 |
| 2. Business objective | Đưa ra đúng một kết quả cho đơn vị rà và giải thích điều kiện đủ. |
| 3. Source / Decision ID | DEC-001–006 là đầu vào; DEC-010 xác lập phạm vi, hiệu lực và thứ tự bảy bước. |
| 4. Preconditions | Đã thu thập mọi chiều đủ điều kiện và lý do. |
| 5. Input | Đối tượng/cấp độ, các chiều, trạng thái bằng chứng và phạm vi. |
| 6. Business logic | Áp DT-D-01–06. Chỉ dùng S cho cặp sạch, thành công hai nguồn, d=0, trong ngưỡng và đủ chứng cứ; F riêng cho cặp sạch với cầu nối chứng minh dư 0. |
| 7. Expected result | Một outcome, các chiều và mọi dấu hiệu. |
| 8. Exceptions | Chốt phạm vi trước; ngoài có chứng cứ cho O, phạm vi chưa rõ cho U. Trong phạm vi, rà hiệu lực rồi ưu tiên ngoại lệ độc lập cho X kể cả khi chiều khác bất nhất. Rút căn cứ mất hiệu lực, nếu chỉ còn tranh chấp thì U. Ghi riêng outcome basis. |
| 9. Edge cases | Phí đã giải thích cùng Timing ngoài ngưỡng cho X, không cho F. |
| 10. UAT scenarios / UAT ID | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. |
| 11. Approval evidence | Product Owner · 09/12/2026 · DEC-010, mục 1 và 3–12 của «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT» · CHG-018. |
| 12. Applicability | Kết quả của cặp đã liên kết, nhóm chưa giải quyết hoặc ứng viên đơn lẻ tại cùng lần rà. |
| 13. Non-conclusion conditions | Tổ hợp chưa mô hình hóa dùng DT-D-01 để mở và trình PO. |

#### BR-D-04 · Chọn lý do chính và giữ dấu hiệu phụ · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-D-04 |
| 2. Business objective | Người rà nhìn thấy điểm cần tra đầu tiên và mọi chứng cứ liên quan. |
| 3. Source / Decision ID | REV-P2-03, KH8 §7.2; DEC-001–006 cho các chiều. Căn cứ hiện hành DEC-010. |
| 4. Preconditions | Đã có tập dấu hiệu đủ căn cứ tại từng cấp. |
| 5. Input | Mã lý do, cấp phát sinh và tham chiếu nguồn. |
| 6. Business logic | Chọn bậc và mã theo Decision Table, giữ phần còn lại là phụ. Cùng mã trên nhiều dòng giữ tất cả tham chiếu. |
| 7. Expected result | Một mã chính nếu cần, danh sách mã phụ và nơi phát sinh. |
| 8. Exceptions | MODEL_GAP ở bậc 8. Trong cùng bậc, chọn mã theo thứ tự ASCII tăng dần. Với S/F/O ghi không có lý do ngoại lệ nếu đủ điều kiện. |
| 9. Edge cases | Đảo thứ tự các dòng hoặc bảng kê không thay đổi kết quả. |
| 10. UAT scenarios / UAT ID | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. |
| 11. Approval evidence | Product Owner · 09/12/2026 · DEC-010, mục 1 và 3–12 của «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT» · CHG-018. |
| 12. Applicability | Ưu tiên hiển thị, chưa quyết định thứ tự xử lý thực tế. |
| 13. Non-conclusion conditions | Không suy ra mức thiệt hại hoặc số giao dịch từ số lý do. |

#### BR-D-05 · Phiếu rà, truy vết và bàn giao · APPROVED

| Trường | Nội dung |
|---|---|
| 1. Rule ID | BR-D-05 |
| 2. Business objective | Chuyên viên có thể tái hiện rồi xác định chứng từ cần bổ sung. |
| 3. Source / Decision ID | Phase 1 mục 9–11,16; DEC-001 và quy tắc nguồn A–C. Căn cứ hiện hành DEC-010. |
| 4. Preconditions | Đã có kết quả hoặc nhóm cần rà. |
| 5. Input | Dẫn chiếu nguồn, toàn bộ chiều, DT ID, BR ID, lý do, chứng cứ và phần còn mở. |
| 6. Business logic | Nhân viên ghi đối tượng, phạm vi, lần xuất hiện, giá trị gốc, phép tính và kỳ dữ liệu. Ghi tách outcome basis, primary, additional, mức xác nhận, Matching, Duplicate, hai status, Amount, Fees, Timing, chứng từ còn hiệu lực, bị tranh chấp và phần thiếu. Chuyên viên ghi câu hỏi, chứng cứ bổ sung và kết quả rà nếu xác định được. |
| 7. Expected result | Phiếu ngoại lệ cho X/U; S/F/O giữ dấu vết và căn cứ cho Results/Summary. |
| 8. Exceptions | Mở lại đánh giá bị ảnh hưởng khi chứng cứ thay đổi; giữ phần độc lập và lịch sử. |
| 9. Edge cases | Đã xem hoặc nhận phiếu mới chưa xác nhận xử lý xong. |
| 10. UAT scenarios / UAT ID | D01–D61 theo DT-D-01–06. Xem các ca trọng tâm trong RTM và phiếu kiểm tra. |
| 11. Approval evidence | Product Owner · 09/12/2026 · DEC-010, mục 1 và 3–12 của «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT» · CHG-018. |
| 12. Applicability | Chỉ minh họa hai vai trò và dấu vết trong demo. |
| 13. Non-conclusion conditions | Người nhận cuối kỳ, quyền duyệt và công thức KPI chưa có quyết định. |

### Requirements Traceability Matrix

| Yêu cầu, vai trò, đầu ra DEC-001 | Decision → BR-D → DT-D | UAT và bằng chứng |
| --- | --- | --- |
| REQ-D-01 · Nhân viên · Reconciliation Results | DEC-002–006, DEC-010 → 01/03 → 01–06 | D01/02/28/34/40–46/52–56/58/59/61. Raw, trạng thái tại T, căn cứ outcome. |
| REQ-D-02 · Chuyên viên · Exception List | DEC-010, REV-P2-03 → 02/04/05 → 01/03/04 | D08/20/28/30–32/37/40/41/50/57/61. Bậc, toàn bộ vị trí, chứng cứ còn hiệu lực hoặc tranh chấp. |
| REQ-D-03 · Hai vai trò · Source Traceability | DEC-001–006, REV-B-05, DEC-010 → 01–05 → 01–06 | D01–61. Liên kết lần xuất hiện, ghi nhận, ứng viên, phạm vi, chứng từ, DT và lần đánh giá. |
| REQ-D-04 · BA/PO · Business Summary | DEC-001/010 → 02–05 → 01–06. Quyết định KPI thuộc DEC-007 | D02/19–21/29–32/38/47–50/52/57/60. Đơn vị, cấp reason, phạm vi kỳ và tiền nguồn. |

### OPEN QUESTION và bàn giao

| Nội dung · người quyết định | BR-D · UAT · đầu ra | Ảnh hưởng Phase 3 | Điều kiện giải quyết |
| --- | --- | --- | --- |
| Thời hạn PENDING · PO | 01/03/05 · D45/59 · Results, Exception List | Cần nghĩa trạng thái và mốc T | Chính sách thời hạn có căn cứ và được PO duyệt. Hiện giữ theo dõi. |
| Chính sách hủy và quan hệ sự kiện đặc thù · PO | 01/03 · D53/56/61 · Results, Traceability | Cần chứng từ sự kiện và hiệu lực | PO chốt khi nào có thể kết luận ngoài chính sách giữ mở hiện tại. |
| Người nhận cuối kỳ, phương thức bàn giao, ưu tiên xử lý thực địa · BA xác minh, PO quyết định | 04/05 · D28/50/57 · Exception List | Cần vai trò và chứng cứ tiếp nhận thực địa | Xác minh người dùng, trách nhiệm và quy trình trước khi mở rộng demo. |
| Từ điển nguồn thực tế · BA và chủ nguồn xác minh, PO duyệt phạm vi | 01 · D10/11/36/51/56/59 · Results, Traceability | Cần raw, phiên bản, khoảng hiệu lực và nguồn của nghĩa | Chỉ dùng mapping demo cho đến khi có từ điển được xác thực. |
| Đơn vị đếm, tử/mẫu, S/F, U/O, nhiều reason, kỳ và tổng tiền chênh lệch · PO tại DEC-007 | 02–05 · D02/29/47–50/52/60 · Summary | Cần cấp đơn vị, tiền có cơ sở so, ngày nghiệp vụ và phạm vi kỳ | Bàn giao E để trình DEC-007; giữ các nhóm và đại lượng nguồn riêng. |

**E nhận** đơn vị rà, năm outcome, S/F tách riêng, primary/additional, mức xác nhận, cấp phát sinh, các khoản tiền có thể truy nguồn, ngày nghiệp vụ và phạm vi kỳ. Chỉ chuyển đại lượng kèm điều kiện đủ căn cứ. Cộng theo từng reason có thể nhân số đơn vị và số tiền. Nhóm mở chưa xác nhận số giao dịch thực.

**F nhận** năm BR-D, mapping, từ điển, bảng quyết định, UAT, RTM, bằng chứng PO và các câu hỏi trên. Đầu vào Business-to-Data Handoff gồm nghĩa nghiệp vụ, nguồn/vị trí, phạm vi, hiệu lực, chất lượng và liên hệ giữa các lần đánh giá. E/F chưa bắt đầu.

### Lịch sử CHG-016 · Mười bốn nội dung đã trình

Mọi lựa chọn thuộc Demo MVP theo DEC-001. Nguồn trạng thái và minh họa result/issues từ KH8 §7; căn cứ người dùng từ phạm vi Phase 1 §9–11, §16; căn cứ từng chiều từ DEC-002–006. Các nhóm UAT và dòng DT dưới đây cho thấy nơi lựa chọn làm đổi kết quả. E nhận đơn vị, loại và lý do, F cần bằng chứng quyết định và ca tái hiện cho từng lựa chọn.

| Câu hỏi | Lựa chọn và khuyến nghị | Lợi ích, giới hạn hoặc rủi ro | BR-D / DT-D / UAT |
|---|---|---|---|
| 1. Danh mục chuẩn | Giữ raw hoặc dùng nhóm có nghĩa và giữ raw; chọn cách sau | Dễ so giữa hai nguồn nhưng không bao quát mọi raw | 01 / 03–04 / D09–12,34 |
| 2. Căn cứ mapping | Theo tên hoặc theo nguồn, nghĩa và phiên bản; chọn cách sau | Tránh nhầm done, tốn công xác nhận phiếu | 01 / 03–04 / D10–12,36 |
| 3. Outcome | Một nhãn hoặc B nhiều lý do; chọn B | Truy ngược được dù phiếu dài hơn | 03–04 / 01–06 / D08,31 |
| 4. Thành công | Chỉ cần liên kết hoặc đủ mọi chiều; chọn đủ mọi chiều | Giảm ghép nhãn quá sớm, có thể nhiều khoản chờ | 03 / 06 / D01,34 |
| 5. Phí giải thích đủ | Nhập S hoặc giữ F; chọn F cho cặp sạch | Phân biệt tiền khớp trực tiếp với cầu nối, cần E chốt cách tính | 03 / 05–06 / D01–02 |
| 6. Từ điển lý do | Nhóm chung hoặc mã có điều kiện; chọn mã kèm bằng chứng | Hỗ trợ chuyên viên, cần bảo trì phạm vi | 02 / 03–04 / D03–09 |
| 7. Thiếu và mâu thuẫn | Dùng một cờ chung hoặc tách thiếu/xung đột; chọn tách | Không dùng phí tranh chấp, giữ phần độc lập | 02 / 03–04 / D05,27–28 |
| 8. Chọn mã chính | Theo dòng đầu hoặc theo bậc/mã cố định; chọn bậc/mã | Ổn định, đồng hạng theo chữ cái chỉ là quy ước | 04 / 03–04 / D30–32,37 |
| 9. Bậc ưu tiên | Theo phụ thuộc, tác động hoặc khả năng xử lý; chọn bậc hiển thị tại bảng, chưa xếp hàng xử lý | Không cần giả định tổn thất, đôi khi mã phụ cấp thiết hơn | 04 / 03–04 / D20,28,31 |
| 10. Nhiều dấu hiệu | Chỉ giữ chính hoặc giữ toàn bộ có căn cứ; chọn toàn bộ | Tránh mất lý do, rủi ro đếm nhầm nếu cộng mã | 02/04 / 03 / D08,28,31 |
| 11. Đơn vị rà | Theo dòng hoặc theo cặp/nhóm kèm mọi dòng; chọn cách sau | Tránh tăng đơn vị do nhập lặp, cần truy mọi lần xuất hiện | 02/05 / 03–06 / D16–23 |
| 12. Bàn giao | Chỉ có nhãn hoặc phiếu có bằng chứng và câu hỏi; chọn phiếu | Dễ kiểm lại, chưa xác định người nhận cuối kỳ | 05 / 03–04 / D27–32 |
| 13. Tổ hợp mới | Mặc định thành công hoặc giữ mở và trình PO; chọn giữ mở | Bảo toàn dữ kiện, có thể tăng yêu cầu rà | 03 / 01 / D35 |
| 14. Căn cứ quản trị D | Ghi chỉ dẫn PO có phạm vi rõ hoặc dành một Decision ID mới sau khi PO xác nhận; khuyến nghị ID riêng | Dễ theo dõi thay đổi, cần PO chốt mã và phạm vi | 01–05 / 01–06 / D01–55 |

CHG-017 bổ sung REV-D-01–06. Bảng kỳ vọng D01–D55 và phương án trước phê duyệt được lưu trong phần lịch sử của tài liệu UAT. Căn cứ hiện hành là CHG-018.

## TASK-002E · KPI & Business Summary · DONE · CHG-021

**DEC-007 APPROVED trong Demo MVP.** Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. Nhân viên đối soát tái lập Business Summary từ Results; chuyên viên rà ngoại lệ truy từng nhóm về nguồn và chứng từ. [KPI Dictionary và đặc tả Business Summary](phase_2_kpi_dictionary.md) · [Phiếu HUMAN UAT](phase_2_business_uat.md).

#### BR-E-01 · Đơn vị, phạm vi và quần thể · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-01 |
| 2. Business objective | Phân bố đủ các đơn vị người dùng cần rà. |
| 3. Source / Decision ID | DEC-001/002/006/010; KH8 theo reference trong run. DEC-007 APPROVED. |
| 4. Preconditions | Xác định phạm vi dữ liệu, kỳ và một phiên bản đánh giá. |
| 5. Input | Ứng viên, cặp/nhóm/đơn lẻ, scope và outcome từng đơn vị. |
| 6. Business logic | Trên cùng kỳ C, phạm vi nguồn, T và phiên bản, phân hoạch Ω=I⊎Q⊎O. Đếm S/F/X/Uᵢ/Uq/O theo DEC-010. NΩ=S+F+X+Uᵢ+Uq+card(O), Nᵢ=S+F+X+Uᵢ. Tách số lần xuất, ghi nhận, ứng viên, cặp, nhóm, đơn vị, giao dịch xác định, mã và vị trí. |
| 7. Expected result | Có tổng kiểm Ω và phân bố năm outcome cùng danh sách thành viên. |
| 8. Exceptions | Loại Q/O khỏi mẫu I với lý do nhưng giữ ở Ω. |
| 9. Edge cases | Nhập lại nguyên vẹn, trùng thật, nhiều đơn vị cùng reference và nhóm đổi qua lần rà. |
| 10. UAT scenarios / UAT ID | UAT-E01,07–08,12–15,35–36,40,44,49 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Số lượng đơn vị của một snapshot trong demo. |
| 13. Non-conclusion conditions | Thiếu căn cứ phân hoạch hoặc phiên bản thì chưa công bố tổng xác định. |

#### BR-E-02 · Tỷ lệ theo outcome · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-02 |
| 2. Business objective | Giúp nhân viên giải thích vì sao cùng một tập cho nhiều tỷ lệ. |
| 3. Source / Decision ID | DEC-010; KH8 §7–8; DEC-007 APPROVED. |
| 4. Preconditions | Có quần thể BR-E-01 và outcome hợp lệ. |
| 5. Input | S,F,X,Uᵢ,Uq,O cùng danh sách thành viên. |
| 6. Business logic | KPI chính: B=100×(S+F)/Nᵢ, X%=100×X/Nᵢ, Uᵢ%=100×Uᵢ/Nᵢ. Bổ sung A=100×S/Nᵢ, Overall U%=100×(Uᵢ+Uq)/NΩ. C=100×(S+F)/(S+F+X) chỉ so sánh. Giữ S/F riêng. Nếu Nᵢ>0, kiểm tổng ba KPI chính bằng 100% trên số chưa làm tròn. |
| 7. Expected result | Có tỷ lệ, tử, mẫu, nhóm loại và tỷ lệ U riêng phạm vi. |
| 8. Exceptions | Mẫu 0 theo BR-E-07. |
| 9. Edge cases | Không che Uᵢ hoặc gộp hai outcome gốc. |
| 10. UAT scenarios / UAT ID | UAT-E02–11,37,39–40,49 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Tỷ lệ trên đơn vị và cùng snapshot. |
| 13. Non-conclusion conditions | Không dùng số dòng nguồn, tổng reason hoặc mẫu chưa xác minh. |

#### BR-E-03 · Tổng hợp nhiều Reason · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-03 |
| 2. Business objective | Cho chuyên viên thấy số đơn vị cần rà và vị trí phát sinh. |
| 3. Source / Decision ID | DEC-010; REV-P2-03. DEC-007 APPROVED. |
| 4. Preconditions | Tách tập X và tập cần rà; đã xác minh bậc, mã, vị trí. |
| 5. Input | Outcome, basis, primary, additional, cấp và tham chiếu từng dấu hiệu. |
| 6. Business logic | Ghi rõ Confirmed Exceptions={các đơn vị X} hoặc Review Population={các đơn vị X,Uᵢ,Uq}. P(c) đếm đơn vị có primary c, A(c) đếm đơn vị có c ở bất kỳ vai trò, V(c) đếm vị trí riêng. ΣP cộng số thiếu primary bằng số đơn vị của tập; giữ nguyên đơn vị thiếu primary, không sinh mã mới. Đối chiếu outcome basis độc lập. |
| 7. Expected result | Tổng theo mã có thể chồng lấn, mỗi số truy được đơn vị và nguồn. |
| 8. Exceptions | U có thể có reason, Q chưa rõ phạm vi phải ghi rõ trong quần thể. |
| 9. Edge cases | D28 primary khác basis; D57 một mã ở hai vị trí. |
| 10. UAT scenarios / UAT ID | UAT-E05–06,16–18,39–40,49 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Exception List và Business Summary tại cùng phạm vi. |
| 13. Non-conclusion conditions | Số mã không chứng minh số ngoại lệ, thiệt hại hoặc mức ưu tiên. |

#### BR-E-04 · Tổng tiền, khoản giải thích và phần dư · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-04 |
| 2. Business objective | Tách tiền quan sát, tiền có căn cứ và độ phủ. |
| 3. Source / Decision ID | DEC-003/004/006, REV-B-05. DEC-007 APPROVED. |
| 4. Preconditions | Xác định tập ghi nhận/cặp/khoản đủ điều kiện cho từng đại lượng. |
| 5. Input | Tiền, tiền tệ, chiều, gross/net, F,J,N, liên kết, chứng từ và hiệu lực. |
| 6. Business logic | Theo từng nguồn, ý nghĩa, tiền tệ, đơn vị, chiều và cơ sở: tách tổng quan sát và tổng nghiệp vụ. Cùng gốc còn đổi giá trị giữ mọi bản, chưa rõ bản hiệu lực thì chưa có số đại diện. Trùng thật chưa giải quyết trình riêng. Trên cặp so trực tiếp tính ΣΔ, Σabs(Δ). Cầu nối dùng G−Fee+J−Actual_net cho r, Σr, Σabs(r). Cộng từng khoản có phiếu hợp lệ một lần theo DEC-004/REV-B-05. Phân biệt residual giả định, phần giải thích được, phần đủ căn cứ và phần chưa biết. Mỗi tổng kèm số đủ/thiếu/ngoài tập và lý do. |
| 7. Expected result | Tổng phần xác nhận có thể kiểm bằng chứng từ và phân loại giải thích. |
| 8. Exceptions | Phí tranh chấp rút khỏi phần xác nhận. Có thể giữ J độc lập. Tổng tập rỗng chưa có giá trị xác nhận. |
| 9. Edge cases | Tổng ròng 0 có thể gồm hai độ lệch trái dấu. 0 có phiếu phải giữ. |
| 10. UAT scenarios / UAT ID | UAT-E12–13,19–28,38,40–41,45–46,48 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Đại lượng riêng theo tiền tệ, đơn vị, cơ sở và lần đánh giá. |
| 13. Non-conclusion conditions | Không suy ra phí hoặc thiệt hại từ khoảng cách nguồn. |

#### BR-E-05 · Tổng hợp Timing · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-05 |
| 2. Business objective | Cho biết những cặp đã kiểm được thời gian. |
| 3. Source / Decision ID | DEC-005/010, KH8 §7. DEC-007 APPROVED. |
| 4. Preconditions | Có tập cặp hợp lệ L và hai mốc so được mới tính Δt. |
| 5. Input | Mốc thanh toán, zone, ngày nghiệp vụ, độ chính xác, trạng thái hiệu lực. |
| 6. Business logic | Trên L cặp hợp lệ thuộc phạm vi KPI, phân trong/ngoài/thiếu; trên H cặp đủ căn cứ dùng Δt=P−I, d_t=abs(Δt), biên bao gồm ±172800 giây. Chỉ số bổ sung là ΣΔt/H, Σd_t/H, max d_t. H=0 thì cả ba chưa tính được. |
| 7. Expected result | Số từng nhóm và H/L, cấp đơn vị là cặp. |
| 8. Exceptions | Nhóm chưa ghép ngoài L. H=0 chưa có bình quân/cực đại. |
| 9. Edge cases | Lệch hai giây qua tháng vẫn trong ngưỡng; trung bình có dấu có thể triệt tiêu. |
| 10. UAT scenarios / UAT ID | UAT-E29–32,38,40,42,47 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Demo theo DEC-005, Asia/Ho_Chi_Minh. |
| 13. Non-conclusion conditions | Chưa có căn cứ coi ngưỡng này là SLA đối tác. |

#### BR-E-06 · Kỳ báo cáo và phiên bản · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-06 |
| 2. Business objective | Tái hiện báo cáo chốt và kết quả khi có chứng cứ muộn. |
| 3. Source / Decision ID | KH8 theo run; DEC-005/010. DEC-007 APPROVED. |
| 4. Preconditions | Phạm vi nguồn được nhận diện và có mốc đánh giá. |
| 5. Input | Ngày I/P, kỳ scope, T, liên hệ đơn vị cũ–mới và chứng từ thay đổi. |
| 6. Business logic | Phân bổ chính thức theo C: kỳ đối soát đã khai báo, phạm vi, nguồn và tình trạng đủ nguồn, mốc chốt, phiên bản. Giữ ngày riêng của hai nguồn. Thiếu kỳ ghi danh sách chưa phân kỳ. Giữ bản chốt; bản cập nhật dẫn thành viên, outcome và chứng cứ chuyển đổi. Chỉ hợp nhất các phạm vi chồng lấn khi xác minh được tập đơn vị và phiên bản phù hợp. |
| 7. Expected result | Đọc được cả hai ngày nghiệp vụ, kỳ dùng và snapshot báo cáo. |
| 8. Exceptions | Thiếu căn cứ phân kỳ ghi riêng với lý do, không tự chuyển nguồn. |
| 9. Edge cases | Chỉ có một phía, qua tháng, thay outcome hoặc thay thành viên. |
| 10. UAT scenarios / UAT ID | UAT-E29–36,40,43,44 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Kỳ báo cáo mô phỏng; tách khỏi kỳ kế toán. |
| 13. Non-conclusion conditions | Chưa căn cứ đặt lịch chốt hay hồi tố thực tế. |

#### BR-E-07 · Chất lượng, độ phủ và trình bày · APPROVED

| Trường | Nội dung |
| --- | --- |
| 1. Rule ID | BR-E-07 |
| 2. Business objective | Giúp người đọc tái tính và nhận ra tổng chưa đầy đủ. |
| 3. Source / Decision ID | DEC-001/003/004/005/010; DEC-007 APPROVED. |
| 4. Preconditions | Biết tập áp dụng và tình trạng nhận nguồn. |
| 5. Input | N đủ, thiếu, ngoài tập, lý do và danh sách thành viên; tử/mẫu gốc. |
| 6. Business logic | Coverage=100×n_đủ/(n_đủ+n_thiếu) theo từng KPI/cấp. Một đối tượng thiếu nhiều điều kiện chỉ đếm một lần, ngoài tập trình riêng. Mẫu 0 ghi — không thể tính; tử 0 với mẫu dương ghi 0,00%. Không công bố KPI toàn kỳ khi thiếu nguồn. Tách kỳ rỗng xác minh, tập rỗng, tất cả đều thiếu, ngoài miền và số 0 có chứng cứ. Giữ số gốc; làm tròn % tới hai chữ số ở bước cuối, không sửa số hiển thị để ép tổng. |
| 7. Expected result | Giá trị kèm đơn vị, độ phủ và dẫn nguồn. Dữ liệu tạm có nhãn phạm vi. |
| 8. Exceptions | Không thay tiền/mốc thiếu bằng 0. Giữ tử 0/mẫu dương là 0%. |
| 9. Edge cases | Hai coverage 2/3 có thể từ hai tập cặp khác nhau; kỳ rỗng khác thiếu nguồn. |
| 10. UAT scenarios / UAT ID | UAT-E07–11,23–28,33,37–43,44–49 |
| 11. Approval evidence | Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. |
| 12. Applicability | Chất lượng tất cả chỉ tiêu trong demo. |
| 13. Non-conclusion conditions | Chưa có mục tiêu, ngưỡng cảnh báo hay benchmark. |

### Requirements Traceability Matrix

| Yêu cầu / đầu ra DEC-001 | Nhu cầu / Decision | Truy vết | Kiểm chứng |
| --- | --- | --- | --- |
| REQ-E-01 · Reconciliation Results và Business Summary | Nhân viên kiểm đủ đơn vị, tỷ lệ và phiên bản. DEC-002/006/010 → DEC-007 | BR-E-01/02/06/07 → KPI-01–06/13 | E01–15,29–37,40,43–44 |
| REQ-E-02 · Exception List và Business Summary | Chuyên viên muốn biết số đơn vị từng mã và vị trí để rà. DEC-010 → DEC-007 | BR-E-03 → KPI-05/07 | E05/06/16–18/39/40/49 |
| REQ-E-03 · Source Traceability và Business Summary | Hai vai trò cần đối chiếu tiền, chứng từ tranh chấp và thời gian. DEC-003–005/010 → DEC-007 | BR-E-04/05/07 → KPI-08–13 | E19–32/38/40–43/45–48 |
| REQ-E-04 · Bốn đầu ra | PO cần tái lập kỳ chốt, phần chưa đủ căn cứ và thay đổi phân hoạch. DEC-001/010 → DEC-007 | BR-E-01/06/07 → toàn bộ Dictionary | E11/33–36/38/40/43–49 |

### Đầu vào dự kiến cho TASK-002F và câu hỏi còn mở

F nhận 26 BR A–E, yêu cầu nghiệp vụ và RTM, 16 mapping trạng thái, 21 reason, sáu DT ID, KPI Dictionary, đặc tả Summary, UAT A–E, Decision Log, bằng chứng nghiệm thu A–D và phê duyệt DEC-007. Mỗi số tổng cần truy về nguồn cung cấp, đơn vị/cấp phát sinh, khóa nghiệp vụ theo quy ước đã duyệt, ý nghĩa tiền/sự kiện, kỳ, mốc chốt, phiên bản, chứng từ còn hiệu lực và lý do từng thành viên được tính hoặc bị loại. Phải tái lập được điều kiện tính và điều kiện giữ mở. P2-AC-07, kiểm chứng tổng thể và bàn giao chính thức thuộc F.

| OPEN QUESTION · người quyết định | KPI / BR / UAT / đầu ra | Ảnh hưởng Phase 3 | Điều kiện giải quyết | Chặn HUMAN UAT E? |
|---|---|---|---|---|
| Cách hòa giải các phạm vi chưa chứng minh được quan hệ thành viên · BA xác minh, PO quyết định | 01–07/13, BR-E-01/06, E44, Results/Summary | Cần nguồn định danh nghiệp vụ, lịch sử và quan hệ giữa phạm vi | Có chứng cứ và phiên bản thống nhất trước khi công bố số hợp nhất; hiện báo riêng | Không |
| Tổng nguồn cần chọn bản hiệu lực hoặc tư cách khoản còn tranh chấp · chủ nguồn cung cấp chứng từ, PO duyệt quy ước bổ sung | 08–11/13, BR-E-04/07, E24/45/46, Summary/Traceability | Cần hiệu lực, nghĩa từng khoản và vị trí chứng từ | Có căn cứ độc lập; trong lúc chờ báo phần xác nhận và mọi phiên bản | Không |
| Xử lý đúng điểm giữa hai mức làm tròn nếu ảnh hưởng cách trình bày · PO | KPI tỷ lệ/13, BR-E-07, E37, Summary | Cần tử/mẫu gốc để tái hiện | PO xác nhận quy ước chi tiết khi phát sinh; các ca hiện hành không phụ thuộc quy ước này | Không |
| Kỳ kế toán hoặc chính sách hồi tố thực địa · PO và đơn vị nghiệp vụ | 01–13, BR-E-06, E30/34–36, Summary | Cần tách ngày nguồn, kỳ đánh giá và thời điểm chốt | Chỉ xác định nếu có phạm vi mới và quyết định riêng; demo dùng kỳ C | Không |

Giả định của UAT là các bộ nhỏ ghi rõ phạm vi và chứng từ giả lập của từng ca. Rủi ro trọng yếu là trộn hai phiên bản, đếm nhiều reason như nhiều đơn vị, dùng tổng tiền có chứng cứ một phần cho toàn kỳ, hoặc coi kỳ thiếu nguồn là rỗng.

## TASK-002F · Kiểm chứng tích hợp và RTM đã đối chiếu

CHG-021 · 09/12/2026. Đã kiểm 20 REQ, 26 BR đủ 13 trường, tám quyết định đã duyệt, hai nguồn, hai vai trò và bốn đầu ra. [RTM hai chiều, bảng kiểm theo từng BR, Decision Table, KPI, findings và P2-AC-01–07](phase_2_validation_report.md). Đường từ BR tới BDR dẫn tới nguồn dự kiến, grain, điều kiện chất lượng, giữ mở và truy vết. [Handoff, ma trận đầu ra và các vấn đề mở](phase_2_business_to_data_handoff.md).

Tại CHG-021, hồi quy A–E đạt 181/181 ID, kiểm chứng tích hợp F đạt 25/25 ID trên giấy. Tại CHG-022 ngày 10/12/2026, PO nghiệm thu F và đóng Phase 2 sau khi đối chiếu hai chiều BR–BDR đạt REV-F-06. [Ca F và hai phiếu quyết định của PO](phase_2_business_uat.md).
