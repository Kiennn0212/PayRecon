# TASK-003A · Đặc tả nguồn và mô hình dữ liệu logic

## 1. Phạm vi và căn cứ

**Demo MVP A theo KH8 · 10/12/2026 · DRAFT trình HUMAN UAT.** PO đã duyệt PLAN 003A và REV-003A-01–03. Nhân viên đối soát đi từ ghi nhận nội bộ I và đối tác P đến **Reconciliation Results** và thành viên của **Business Summary**. Chuyên viên đi từ **Exception List** qua **Source Traceability** đến vị trí, chứng từ còn hiệu lực, phía thiếu và câu hỏi cần rà.

**Dữ kiện synthetic** là raw và phiếu của từng ca, chỉ dùng trong phạm vi ca. **Quy ước demo đã duyệt** gồm DEC-001 về phạm vi, DEC-002/006 về liên kết và lặp, DEC-003/004 về tiền và phí, DEC-005 về Timing, DEC-010 về đơn vị và phân loại, DEC-007 về báo cáo. **Thông tin thực địa chưa xác minh** gồm danh tính owner thật, từ điển nguồn thật, mô hình thu, SLA, kỳ kế toán và bàn giao tại doanh nghiệp. Các chi tiết trao đổi CSV dưới đây đặc tả hai nguồn demo. ĐH16 là bối cảnh Pilot. DEC-008/009 còn PROPOSED.

Căn cứ quản trị là [PLAN và A-AC](../project-management/phase_checklist.md), [quyết định PO](../project-management/decision_log.md), [phân tích hai định hướng](phase_1_business_analysis.md), [phạm vi đã nghiệm thu](phase_1_mvp_scope.md) và [handoff CHG-022](phase_2_business_to_data_handoff.md). Các chữ số BDR, DQ và OQ trong bảng lần lượt dùng tiền tố BDR-, DQ- và OQ-F-.

## 2. Source Inventory

| Nguồn, bên cung cấp và Data Owner mô phỏng | Người sử dụng, mục đích | Grain, phạm vi và giới hạn | BDR · OQ |
|---|---|---|---|
| I · Internal Transactions. Chủ nguồn nội bộ cung cấp bản xuất và chịu trách nhiệm về nghĩa tại I. | Nhân viên xác định ứng viên và các giá trị I. Chuyên viên tra đúng bản/dòng khi thiếu hoặc sai. | Một lần xuất hiện của một ghi nhận nội bộ trong một bản xuất. Thấy hai dòng cùng mã chưa đủ xác lập cùng gốc. | 01–05/08–12 · 01/08/11–13 |
| P · Provider Settlements. Chủ nguồn đối tác cung cấp bản xuất và chịu trách nhiệm về nghĩa tại P. | Nhân viên so ghi nhận đối tác ở cấp giao dịch. Chuyên viên tra raw trạng thái, cơ sở tiền và loại mốc. | Một lần xuất hiện trong một bản xuất P. Dòng nghi là tổng lô cần chứng từ phạm vi. Nhãn settled tự nó chưa xác định sự kiện thanh toán. | 01–12 · 01/02/08/11–13 |
| Chứng từ nhận diện, tiền, thời gian và trạng thái. Chủ nguồn/người xác nhận theo từng phiếu ở §4 cung cấp và chịu trách nhiệm về nội dung. | Nhân viên xác lập phép so. Chuyên viên đánh giá hiệu lực, mâu thuẫn và phần cần tra. | Một bản chứng từ cho đối tượng và lời xác nhận xác định. Các phiếu F/J chỉ hỗ trợ khoản mà phiếu dẫn tới. | 03–09/11–13 · 01–03/08/11–13 |
| Chứng từ phạm vi, kỳ và độ đủ nguồn. Chủ nguồn khai báo phần đã xuất, BA mô phỏng xác minh phạm vi rà. | Hai vai trò kiểm phía vắng, tư cách thành viên và giới hạn công bố. | Một xác nhận theo phạm vi/đối tượng, kỳ và lần chốt. Kỳ trống cần xác nhận riêng. | 10/13/14/17/18 · 04/05/07/10 |

## 3. Source Data Contract

**Quy ước trao đổi chung của hai CSV demo.** Đọc UTF-8, chấp nhận BOM UTF-8 tại đầu bản xuất và bỏ dấu này khi nhận diện tên header đầu tiên. Giữ bản gốc. Header là bản ghi logic thứ nhất. Phân cột bằng dấu phẩy. Giá trị chứa dấu phẩy, xuống dòng hoặc dấu ngoặc kép phải được bao bằng ngoặc kép; dấu ngoặc kép bên trong được viết hai lần. Nhận diện sáu header theo tên nguyên văn, mỗi tên đúng một lần, cho phép đổi thứ tự. Ghi lại cột bổ sung ở raw, chờ mapping trước khi sử dụng.

Mỗi bản xuất khai báo phía, tên/bản do nguồn cung cấp, version, phạm vi và lần nhận. Vị trí truy vết gồm bản xuất/version và số thứ tự bản ghi logic trong bản đó, tính header là 1. Ghi thêm dòng văn bản đầu/cuối khi ô có xuống dòng. Khi đọc lại theo thứ tự khác, giữ vị trí gốc. Một header thiếu/trùng, UTF-8 lỗi hoặc quote hỏng khiến ranh giới không xác định phải được ghi kèm bản/vùng lỗi. Giữ raw và tạm dừng diễn giải phần bị ảnh hưởng. Dòng thừa/thiếu cột được giữ tại vị trí lỗi, không tự dịch cột, đệm giá trị hoặc bỏ dòng. Chỉ xác nhận đủ nguồn sau khi đối chiếu khai báo và lỗi cấu trúc.

Ô rỗng, kể cả trường CSV được quote rỗng, biểu thị thiếu giá trị trong hợp đồng demo. Giữ cách viết ở bản gốc. Khoảng trắng, chuỗi NULL, số 0 và dòng thiếu hẳn một phía có nghĩa khác nhau. Giữ mã dạng chuỗi nguyên văn sau giải mã CSV, cả số 0 đầu, khoảng trắng và hoa/thường. Bảo toàn chuỗi amount, currency, status, transaction_time ở từng phía. VND hợp lệ được diễn giải chính xác đến đồng, không dùng số thực nhị phân hoặc tự làm tròn raw sai. Giữ offset, độ chính xác và loại mốc; xác định ngày nghiệp vụ từng bên tại Asia/Ho_Chi_Minh khi đủ căn cứ.

| Hợp đồng | Internal Transactions · I | Provider Settlements · P |
|---|---|---|
| Bản xuất và grain | internal_transactions.csv, một occurrence trên một bản I. Owner I xác nhận phạm vi, version và nghĩa nội bộ. | provider_settlements.csv, một occurrence trên một bản P. Owner P xác nhận đây là chi tiết giao dịch hoặc cung cấp căn cứ phạm vi riêng. |
| transaction_id / reference_id | Mã ghi nhận do I nêu và tham chiếu nguyên văn I. Truy bằng bản/vị trí I. | Mã ghi nhận do P nêu và tham chiếu nguyên văn P. Truy bằng bản/vị trí P. H phải xác nhận hệ mã chung trước khi liên kết. |
| amount / currency | Số tiền và tiền tệ I ghi nhận. M xác nhận sự kiện, đơn vị, chiều và cơ sở gross/net cần cho phép so. | Số tiền và tiền tệ P ghi nhận. M xác nhận gross hoặc actual net. Phí và J cần chứng từ đúng khoản. |
| status / transaction_time | Trạng thái và mốc I nguyên văn. S-I xác nhận nghĩa/hiệu lực. M xác nhận ý nghĩa mốc khi cần so giờ. | Trạng thái và mốc P nguyên văn. S-P phân biệt thanh toán với quyết toán tại T. Chỉ so giờ giữa hai mốc thanh toán cùng sự kiện đủ độ chính xác. |
| Phần thiếu cần lưu | Có I nhưng vắng P thì giữ dòng I, phạm vi P đã rà, mức đầy đủ, kỳ và T. | Có P nhưng vắng I thì giữ dòng P và căn cứ rà phía I. Raw P lỗi vẫn có vị trí để rà dù chưa so được tiền. |

**Ranh giới dữ liệu.** Sáu trường của mỗi phía là source data. Phiếu và khai báo đi kèm là evidence. Candidate, cặp/nhóm, trạng thái chuẩn hóa, Δ, residual, Δt, outcome, reason và KPI là derived data. Expected của W thuộc hồ sơ đối chứng. Khi tham chiếu Excel, ghi workbook/version, sheet, ô, giá trị hiển thị và giá trị gốc nếu còn. Mã đã mất số 0 đầu, số bị giảm độ chính xác hoặc thời gian bị đổi theo locale cần chủ nguồn xác minh. Hai CSV trên là hợp đồng cho demo, chưa tạo tệp mẫu.

## 4. Evidence Inventory

Mỗi lần viện dẫn ghi **ca/phạm vi, phía cung cấp, loại và vị trí phiếu hoặc mục trong phiếu, bản/version, người xác nhận, đối tượng, hiệu lực tại T và vị trí raw liên quan**. Với fixture chỉ mô tả phiếu bằng lời, dùng vị trí mục trong ca và hiệu lực được ca khai báo. Chi tiết chưa nêu ghi “chưa xác minh”. Giữ tất cả bản tranh chấp và các bằng chứng độc lập còn dùng được.

| Phiếu · bên cung cấp/owner mô phỏng | Đối tượng, grain và điều được xác nhận | Vị trí, version/hiệu lực và giới hạn |
|---|---|---|
| H · hai chủ nguồn, quy ước demo do PO duyệt | Một quy ước hệ mã chung của I/P cho một phạm vi. | Dẫn tới H của ca và hai phía trong phạm vi/bản được xác nhận. H chưa chứng minh hết cạnh tranh. |
| L và G · chủ phía xuất | Một xác nhận về các lần xuất và ghi nhận gốc G đích danh. Kiểm riêng danh tính gốc và nguyên vẹn nội dung. | L8 → các lần xuất và G/7 ở F10. L/D62 → P/7 và hai bản tiền ở F11. Chỉ gộp ứng viên khi cả hai điều kiện đạt và hết mâu thuẫn. |
| X · chủ nguồn liên quan | Một xác nhận về sự kiện của các ghi nhận được chỉ ra. X10 xác nhận ghi thừa cùng sự kiện. X11a/b xác nhận hai sự kiện riêng. | Dẫn phiếu X và từng raw trong ca, theo bản có hiệu lực. Việc xác nhận ghi thừa chưa cho phép chọn dòng đại diện. |
| M · chủ nguồn/người xác nhận ngữ nghĩa ghi trong ca | Một xác nhận về đối tượng và phép so cụ thể. Có thể xác nhận cơ sở tiền, mô hình thu hoặc loại mốc, offset và precision. | Dẫn M của ca, trường/sự kiện hai phía và version ở T. Chỉ dùng các thuộc tính M thực sự xác nhận. |
| F / J · chủ nguồn phí/điều chỉnh | Mỗi phiếu xác nhận một khoản hoặc phần khoản được chỉ rõ, giá trị, tiền tệ, chiều/tác động net và giao dịch. Mỗi khoản có thể có nhiều phiếu. | Dẫn khoản → từng F/J và version tại T. Một khoản đủ bằng chứng chỉ cộng một lần. J0 có xác nhận khác J thiếu. Khi F1/F2 tranh chấp giữ hai phiếu, rút giá trị phụ thuộc. |
| S-I / S-P · chủ I / chủ P | Một định nghĩa raw trạng thái theo phía, sự kiện và khoảng hiệu lực. | Dẫn S-I/P của đúng bản, MAP-D tương ứng và T. Thiếu điều kiện ánh xạ thì giữ raw và ghi UNKNOWN. |
| B · người xác nhận nghiệp vụ của ca | Một xác nhận hai nghĩa trạng thái đã ánh xạ không tương thích cho đúng cặp, sự kiện và T. | Dẫn B của ca và cả hai S-I/S-P còn hiệu lực. Hai nhãn khác nhau chưa đủ xác nhận S_DIFF. |
| Phạm vi, kỳ, độ đủ · chủ nguồn cung cấp, BA xác minh | Một xác nhận cho đối tượng hoặc phạm vi, kỳ C, tập nguồn dự kiến/đã nhận và mốc chốt. | Dẫn bản khai, danh sách nguồn và thành viên tại T. Thiếu nguồn chỉ báo phần nhận. Chứng cứ ngoài phạm vi mới cho phép xếp O. |

## 5. Logical Data Model

Quan hệ được hiểu trong cùng phạm vi và snapshot nếu có đánh giá. “0..1 gốc đã chứng minh” cho phép ghi nhận một occurrence ngay cả khi chưa đủ căn cứ xác lập danh tính. Mọi tham chiếu nghi vấn được giữ để rà, tách với liên kết đã xác nhận.

| Thực thể | Định nghĩa, grain và căn cứ nhận diện | Nguồn / owner mô phỏng | Quan hệ có điều kiện và giới hạn | BDR · OQ |
|---|---|---|---|---|
| Source Export | Một bản xuất của một phía, nhận diện theo phía, bản/version và khai báo. | I/P · chủ phía xuất | 1 bản có 0..n occurrence. Bản không có dữ liệu cần chứng cứ để xác nhận kỳ trống. | 01/02/10/17 · 07/08/10 |
| Raw Occurrence | Một lần thấy bản ghi tại vị trí logic của một bản xuất. | Raw I/P · chủ phía xuất | Thuộc đúng 1 export, liên hệ 0..1 gốc đã chứng minh. Nhiều giả thuyết vẫn mở. | 01/02/03/05/08/09 · 08/11–13 |
| Source Original | Một ghi nhận gốc có căn cứ nhận diện của nguồn. | G, raw, L · chủ phía xuất | Một gốc quan sát được dẫn về 1..n occurrence. Cùng gốc có thể có bản thay đổi. | 01/02/12/13 · 08/11 |
| Candidate | Một ứng viên của một phía trong lần rà, nhận diện từ các occurrence giữ lại theo DEC-006. | I/P, H/L/X · nhân viên đối soát | Có ít nhất 1 occurrence. Khi gốc chưa rõ vẫn giữ ứng viên. Chỉ nhiều lần xuất cùng gốc nguyên vẹn mới được tính chung. | 02/03/11/12 · 11 |
| Reconciliation Unit | Một phần tử của phân hoạch tại scope/T, nhận diện theo các ứng viên hoặc đối tượng được đánh giá. | Ứng viên, chứng từ phạm vi · nhân viên đối soát | Mỗi ứng viên vào đúng 1 đơn vị. Cặp có 1 I và 1 P đủ căn cứ. Nhóm giữ mọi ứng viên cạnh tranh. Đơn lẻ giữ phía đã thấy. | 10/11/14/15 · 07/11 |
| Supporting Evidence | Một bản phiếu với lời xác nhận và đối tượng xác định. | §4 · owner của từng phiếu | Một phiếu có thể phục vụ nhiều quan sát. Một kết luận có thể cần nhiều phiếu. Kiểm hiệu lực riêng cho từng mục đích. | 04/09/10/12/13 · 01–03/08/11–13 |
| Fee / Adjustment Item | Một khoản phí hoặc điều chỉnh của một giao dịch, nhận diện theo khoản, chiều, mô hình và chứng từ. | M/F/J · chủ nguồn thu | Một khoản có thể có nhiều xác nhận. Khi thiếu chứng từ, số khoản thực còn thiếu có thể chưa biết. | 06/07/13/18 · 08/12 |
| Assessment Snapshot | Một lần đánh giá có scope, T, bản nguồn, bản chứng cứ và tập thành viên xác định. | Khai báo và dữ kiện tại T · nhân viên lập, BA rà | 0..n đơn vị. Bản sau liên kết bản trước, chứng cứ mới và thành viên thay đổi. | 10/14/15/17 · 07/08/10 |
| Outcome và Basis | Một kết luận và một căn cứ quyết định của đơn vị trong snapshot, nhận diện theo đơn vị/lần rà. | Đánh giá từng chiều và DT · nhân viên lập, chuyên viên rà | Đúng 1 outcome và 1 basis cho mỗi đơn vị. Lần về các chiều, kể cả chiều còn mở. | 13–16 · 01–03/08 |
| Reason | Một mã quan sát trên một đơn vị, grain **đơn vị × mã** trong snapshot. | Danh mục D và quan sát · nhân viên ghi, chuyên viên rà | 0..n mã/đơn vị, tối đa 1 primary. Có thể cần rà dù chưa có mã. | 15/16/18 · 04–06 |
| Reason Occurrence | Một vị trí phát sinh phân biệt của một mã, grain **đơn vị × mã × vị trí** trong snapshot. | Vị trí phát sinh, raw/phiếu · chuyên viên rà | Một Reason có thể dẫn tới nhiều vị trí. Hai lần đọc cùng vị trí chỉ cho một vị trí phân biệt. | 13/16/18 · 05/06 |
| Reporting Scope | Một phạm vi đối soát khai báo cùng kỳ C, nguồn phải nhận và căn cứ thành viên. | Khai báo nguồn/kỳ · BA xác minh cùng chủ nguồn | Một phạm vi có nhiều lần chốt. Chưa rõ tư cách vào Q. Chồng lấn chưa chứng minh thì trình riêng. | 10/14/17 · 07/10 |
| Business Summary | Một báo cáo theo kỳ × phạm vi × version tại T, nhận diện qua tập thành viên và căn cứ chốt. | Results, Exception List, nguồn nhận · nhân viên tổng hợp, BA rà | Một bản có nhiều chỉ tiêu. Bản cập nhật dẫn về bản chốt. | 14/17/18 · 04/07–10 |
| KPI Contribution | Một đóng góp, thiếu hoặc ngoài miền của một đại lượng trên một bản báo cáo. | Chi tiết đơn vị, khoản, vị trí và phiếu · người lập Summary | Grain theo chỉ tiêu. P(c) đếm đơn vị có primary c, A(c) đếm đơn vị có c, V(c) đếm vị trí phân biệt của c trên từng đơn vị. | 05–08/15–18 · 07–10/12/13 |

**Đường từ từng chiều tới quyết định (REV-003A-02).** Trong snapshot, với mỗi đơn vị và chiều dưới đây, lưu quan sát, vị trí/bản raw hoặc phía thiếu, phiếu và hiệu lực, kết quả chiều, BR, cùng vai trò của chiều trong basis hoặc reason. Có thể ghi “thiếu căn cứ” hoặc “ngoài miền” và dẫn về điều kiện gây ra. Từ Outcome/Basis phải lần ngược được toàn bộ đánh giá đó.

| Chiều | Căn cứ → kết quả chiều → sử dụng khi phân loại |
|---|---|
| Matching | Reference nguyên văn, H, tập I/P, phạm vi đã rà → cặp/nhóm/dòng theo BR-A-01/02 → cơ sở cho phép so cấp cặp hoặc reason thiếu/cạnh tranh. |
| Duplicate | Occurrence, G, L, X → cùng gốc nguyên vẹn, có thay đổi, ghi thừa, sự kiện độc lập hoặc còn nghi theo BR-A-03–05 → số ứng viên, reason và ngoại lệ nếu đủ căn cứ. |
| Source Status | Hai raw, MAP-D, S-I/P, B khi cần, cùng sự kiện/T → nghĩa từng phía và quan hệ hai nghĩa theo BR-D-01 → căn cứ trạng thái hoặc phần còn mở. |
| Amount | Cặp, raw I/P và M → Δ = I − P khi cùng cơ sở và đủ điều kiện, ngưỡng 0 VND theo BR-B-01–03 → khớp, sai lệch hoặc chưa thể so. |
| Fees/Adjustments | M và từng khoản F/J → expected net = gross − fee + J, residual = expected net − actual net khi đủ căn cứ theo BR-B-04/05 → mức giải thích hoặc thiếu chứng từ. |
| Timing | Hai mốc thanh toán, M, offset và precision → Δt = P − I theo giây, trong ngưỡng khi độ lớn ≤ 172800, theo BR-C-01–04 → chứng cứ giờ độc lập. |

Sau kiểm hiệu lực, áp DEC-010 theo thứ tự DT-D-02 (O), 01 (Q), 03 (ngoại lệ độc lập), 01 (khoảng trống), 04 (thiếu/nghi vấn), 05 (cầu nối đủ), 06 (so trực tiếp đạt). BR-D-02–05 giữ basis, primary, additional, vị trí và câu hỏi riêng. Ví dụ F06: F1/F2 tranh chấp làm r thiếu và E_CONFLICT là primary; Timing có chứng cứ +172801 giây tạo T_OUT, quyết định EXCEPTION qua DT-D-03. Trạng thái xử lý công việc được ghi riêng với outcome. [Decision Table](phase_2_decision_table.md) · [Business Rules](phase_2_business_rules.md).

## 6. Walkthrough và kết quả kiểm chứng tài liệu

AI đã dựng lại số ứng viên, đơn vị, vị trí và nhánh DT từ dữ kiện của từng fixture, rồi đối chiếu với expected Phase 2. Mỗi ca có phạm vi riêng; mặc định F dùng kỳ C tháng 12, v1 và T sau sự kiện, trừ điều kiện riêng trên dòng. Mã vị trí dưới đây có nghĩa trong ca tương ứng. D là đối chứng nhánh. [Dữ kiện và expected F](phase_2_business_uat.md) · [đối chứng D và validation](phase_2_validation_report.md).

| Ca · input và đường đi xuôi | Actual dựng lại và giới hạn | Đường truy ngược | Expected và đối chiếu |
|---|---|---|---|
| F01 · I1(i,0012) paid, P1(p,0012) settled, H, M, S-I/P. Hai occurrence có mã nguyên văn bằng nhau, mỗi phía một ứng viên. | 1:1 → 1 cặp. Không có bằng chứng lặp cản ghép. Cùng gross 100000 VND nên Δ=0, hai mốc trùng nên Δt=0, hai SUCCESS tại T. So trực tiếp đủ căn cứ. | RECONCILED → DT-D-06 → cặp → I1/P1, H cho ghép, M cho tiền/giờ, S-I/P cho status. D01 chỉ đối chứng nhánh, F01 dùng 0 giây. | 06 S, 0 reason, 1/1 thành công. **PASS**. |
| F09 · Biến thể 1:2 của D16. I1, P1, P2 cùng R, H đủ phạm vi. | 1+2 ứng viên → 1 nhóm; H chứng minh cùng hệ mã. Thiếu căn cứ chọn một P hoặc gộp hai P. Tiền, giờ và status cấp cặp ngoài miền. | INCONCLUSIVE → DT-D-04 → M_MULTI → cả I1/P1/P2 và H, giữ nghi vấn đã nêu. | 04 U, M_MULTI, một đơn vị trong phạm vi, 0 cặp. **PASS**. |
| F08 · I1 có R, H và căn cứ đã rà tập P trong phạm vi D13. | 1:0 → 1 đơn vị đơn lẻ I, 0 occurrence P tương ứng. Đã chứng minh vắng P trong phần đã rà. Nguyên nhân vắng chưa biết. | INCONCLUSIVE → DT-D-04 → M_NO_P → I1, H, phạm vi P đã rà, kỳ/T. Các chiều cấp cặp ngoài miền. | 04 U, M_NO_P, một đơn vị trong phạm vi. **PASS**. |
| F10 · Hai lần xuất I1/I2, L8 dẫn cả hai về G/7 nguyên vẹn, P1 duy nhất. | 2 occurrence I → 1 gốc xác nhận → 1 ứng viên I. Với 1 P tạo 1 cặp. Δ=0, trong ngưỡng giờ, hai SUCCESS. Cả hai vị trí I còn truy được. | RECONCILED → DT-D-06 → cặp → P1 và G/7 → I1/I2, L8, H, M, S-I/P của fixture. | 06 S, không reason, một đơn vị. **PASS**. |
| F11 · I1, P1/P2; L/D62 dẫn hai P về P/7, raw lần lượt 100000 và 100001. | Cùng gốc có căn cứ, nguyên vẹn bị bác bởi chênh raw 1 VND. Giữ 2 ứng viên P → 1 nhóm 1:2. Khoảng chênh giữa hai bản P chỉ là bằng chứng đổi bản. Giá trị đại diện P/7 chưa xác định. | INCONCLUSIVE → DT-D-04 → M_MULTI chính, DUP_CHANGED phụ → I1, cả P1/P2, L và hai raw của P/7. | 04 U với hai mã trên, 0 cặp, 1 nhóm. **PASS**. |
| F20 · D57 có I1 và hai P cùng R, H. P/7 thiếu amount, P/8 raw 1O (chữ O). | 1 nhóm 1:2. Matching tạo M_MULTI bậc 1; hai lỗi raw tạo một Reason A_VALUE bậc 7 tại hai vị trí. A_VALUE không là primary nên P(c)=0; một đơn vị có mã nên A(c)=1; tập vị trí {P/7, P/8} cho V(c)=2. Đảo thứ tự đọc vẫn ra cùng tập. | INCONCLUSIVE → DT-D-04 → M_MULTI về I1 và hai P; A_VALUE về đúng hai raw lỗi. Không tính Δ cấp cặp. | 04 U, M_MULTI chính, A_VALUE phụ. Riêng A_VALUE: **P=0, A=1, V=2**. **PASS**. |

## 7. Traceability, Open Questions và bàn giao

Dùng bảng thực thể §5 để đi từ nguồn đến BDR, rồi tra cặp BR–BDR trong [ma trận REV-F-06 chính thức](phase_2_business_to_data_handoff.md). Các đường dưới đây là đối chứng có chọn lọc. T là trực tiếp, G là qua BR khác. Tập chuẩn gồm 77 T và 2 G. R/E/T/B trong cột đầu ra lần lượt là Results, Exception List, Source Traceability và Business Summary.

| Nguồn/thực thể · đường BR → BDR | DEC · DQ | Ca · đầu ra · OQ |
|---|---|---|
| Export/Occurrence/Original/Candidate, H/L/X · BR-A-03 → 01/02/12 (T), A-01 → 03/11 (T), A-04 → 04/12 (T). | 002/006 · 04/05/11 | F01/09–13 · R/E/T · 08/11 |
| Evidence, khoản và chiều tiền/giờ · BR-B-04 → 05/06/07/13 (T), C-02 → 08/13 (T), D-01 → 04/09/13 (T). | 003/004/005/010 · 02/03/06/07/08 | B26/F01/06/11/16 · R/E/T/B · 01–03/08/12/13 |
| Scope/Snapshot/Unit/Outcome và Basis · BR-D-03 → 09/10/14/15 (T), D-05 → 01/11/13/14/15/16 (T). | 001/010 · 01/09/10/11 | F08/09/17/19 · R/E/T/B · 02/03/07/10/11 |
| Reason, vị trí và đóng góp · BR-D-04 → 15/16 (T), E-03 → 15/16/18 (T). | 010/007 · 02/11 | F20/E49/E51 · E/T/B · 04–06 |
| Scope/Summary/KPI Contribution · BR-E-06 → 10/14/17 (T). E-02 → 15/18 (T), **17 (G)** qua E-01/06. E-07 → 17/18 (T), **13 (G)** qua đánh giá như E-04/05. | 007/010 · 01/09/10/11 | E37/F19/23–25 · R/T/B · 07–10 |

**13 OQ đều OPEN, PO cho carry-forward có điều kiện tại CHG-022.**

| OQ-F | Owner và điều kiện | Phần bị chặn |
|---|---|---|
| 01 | Chủ nguồn cung cấp từ điển trạng thái và hiệu lực, BA kiểm, PO duyệt. Demo dùng MAP-D. | Mapping nguồn thật khi thiếu từ điển. |
| 02 | PO đối chiếu sự kiện hủy/thất bại hai nguồn. Giữ MODEL_GAP khi áp dụng. | Kết luận cần chính sách hủy chưa duyệt. |
| 03 | Chủ nguồn xác nhận, PO duyệt hạn nếu có. Theo dõi PENDING tại T. | Gắn quá hạn theo SLA mới. |
| 04 | BA xác minh người nhận, PO chốt trách nhiệm. Demo dùng hai vai trò. | Chỉ định người nhận cuối kỳ thực địa. |
| 05 | BA ghi quy trình, PO duyệt cách giao và bằng chứng nhận. | Khẳng định đã bàn giao tại doanh nghiệp thật. |
| 06 | Chuyên viên đề xuất, PO quyết định thứ tự xử lý. Bậc reason phục vụ hiển thị. | Suy ra SLA/thứ tự tác nghiệp thật. |
| 07 | BA đối chiếu thành viên và version, PO quyết định quy ước mới nếu cần. | Tổng hợp các phạm vi chưa chứng minh quan hệ thành viên. |
| 08 | Chủ nguồn xác nhận bản/khoản hiệu lực, PO duyệt quy ước mới. Giữ raw và phần xác nhận. | Tổng đại diện hoặc residual phụ thuộc chứng từ tranh chấp. |
| 09 | PO quyết định quy ước điểm giữa khi có ca phụ thuộc. Giữ tử/mẫu chính xác. | Giá trị hiển thị tại điểm giữa chưa chốt. |
| 10 | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung. Demo dùng kỳ C. | Quy đổi sang kỳ doanh thu hoặc hồi tố thực địa. |
| 11 | Hai chủ nguồn cung cấp H/L/X, BA kiểm, PO duyệt. Thiếu chứng từ giữ nhóm/dòng. | Tự chọn ứng viên hoặc gộp gốc chưa chứng minh. |
| 12 | Chủ nguồn cung cấp M/F/J đúng khoản và hiệu lực, PO duyệt mô hình thật. | Δ/r thiếu căn cứ, chỉ báo phần đủ chứng từ. |
| 13 | Chủ nguồn xác minh sự kiện, zone và precision, PO duyệt SLA nếu mở rộng. | Gán ngữ nghĩa mốc hoặc SLA cho đối tác thật. |

**A-AC chính thức (nguyên văn)**

> Hai hợp đồng nguồn, chứng từ, owner, grain và cardinality có điều kiện. BA lần một cặp 1:1, một nhóm cạnh tranh và một dòng thiếu phía từ bản xuất qua gốc/lần xuất, ứng viên đến đơn vị đối soát.

**Đối chiếu AI ở cấp tài liệu.** A-AC có hai hợp đồng (§3), danh mục phiếu (§4), owner/grain/cardinality (§§2–5) và ba đường truy bắt buộc (§6). REV-P3-01 được đối chứng thêm bằng F10/F11 và F20. REV-003A-01 được kiểm qua liên hệ 0..1 gốc đã chứng minh; REV-003A-02 qua sáu chiều và ví dụ F06; REV-003A-03 qua nguyên văn A-AC trên. Đây là bằng chứng để PO thực hiện HUMAN UAT. Reviewer và PO ghi kết quả riêng. Phần kiểm đủ bốn đầu ra để nghiệm thu P3-AC-01 còn cần walkthrough 003F.

**Bàn giao.** 003B nhận hai hợp đồng, header, grain, owner và nghĩa raw/evidence/derived để lập dictionary và mapping từng trường. 003C nhận các vị trí, điều kiện nhận diện, hiệu lực, version và quan hệ còn mở để đặc tả từng DQ và đường truy. F25/E40 mới kiểm Summary từ thành viên W; việc kiểm raw-to-summary trên một bộ synthetic thống nhất thuộc 003D/E. [KPI Dictionary](phase_2_kpi_dictionary.md) · [giới hạn tại closure](phase_2_validation_report.md).
