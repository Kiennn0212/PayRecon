# TASK-003D · Synthetic Data & Expected Results

## 1. Phạm vi và quy ước

**DRAFT trình Reviewer và PO • Demo MVP A • 10/12/2026.** Mục đích là có đầu vào tái lập được và một oracle tính tay để kiểm tra bốn đầu ra. Tháng 12/2026 và các ngày ký bên dưới thuộc đồng hồ synthetic. Người kiểm actual chỉ nhận các khối sạch quy định tại §7. Các tên người ký là vai trò giả lập.

**D-AC chính thức.** “Manifest nhận diện hai CSV raw, đầy đủ nội dung phiếu, version, hiệu lực, scope, kỳ và T. Chốt expected theo W trước actual. Mỗi dữ kiện cần cho ca dương có vị trí, mỗi ca âm chỉ rõ chứng cứ cố ý thiếu.” Checklist là bản câu chữ hiện hành. CHG-023 phê duyệt PLAN và dẫn chiếu tiêu chí của checklist. PLAN chi tiết triển khai đủ các vế này và bổ sung phương thức kiểm, tách input khỏi oracle. CHG-024–026 chỉ đóng ba task tiền nhiệm. [Checklist](../project-management/phase_checklist.md) · [Change log](../project-management/change_log.md) · [Trạng thái](../project-management/phase_status.md) · [Decision log](../project-management/decision_log.md).

Căn cứ tính tay: [Business Rules](phase_2_business_rules.md), [Decision Table](phase_2_decision_table.md), [KPI Dictionary](phase_2_kpi_dictionary.md), [UAT fixtures](phase_2_business_uat.md), [Validation](phase_2_validation_report.md), [Handoff](phase_2_business_to_data_handoff.md). Hợp đồng đã nghiệm thu: [Source Specification](phase_3_source_specification.md), [Data Dictionary](phase_3_data_dictionary.md), [Field Mapping](phase_3_field_mapping.md), [DQ, Evidence & Lineage](phase_3_data_quality_and_lineage.md). Phạm vi theo [MVP Scope](phase_1_mvp_scope.md).

## 2. Manifest

<!-- BEGIN MANIFEST -->
DS-01 / SC-00 / v1. Scope A-12 gồm khai báo của đơn vị thu nội bộ (I) và đơn vị quyết toán (P), kỳ đối soát C tháng 12/2026. T = 2026-12-31T23:59:59+07:00. Đây là lần chốt đầu, chưa có tiền nhiệm. Nguồn dự kiến I và P, đã nhận độc lập cả hai theo EV-010/011. Nhận diện bản bằng phía, dataset, scenario, version và digest của byte. Đường dẫn tính từ thư mục docs.

| Phía | Bản nhận | Header / data / tổng record logic | Byte | SHA-256 |
|---|---|---:|---:|---|
| I | [internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) | 1 / 9 / 10 | 556 | 833edb28943ad8d7d7a4b0aca8a1ddef39ef8ab5caebcc0abddddb9f2a8dcc92 |
| P | [provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) | 1 / 9 / 10 | 579 | 283ed825656b33f0565269a0816270d75021db0cbb1932b038d03bc08832c39e |

UTF-8, không BOM, LF (0A) kể cả cuối file, dấu phẩy, quote đôi chuẩn CSV. Mỗi record chuẩn nằm trên một dòng vật lý 1–10, header ở dòng 1. Hai bản dùng cùng thứ tự cột. Catalog phiếu theo ID/mục/hạn trong khối EVIDENCE. SCENARIOS định nghĩa các bản dẫn xuất và ngoại lệ hiệu lực. Vị trí luôn kèm scope và version, cùng số dòng ở hai bản khác nhau không định danh cùng đối tượng.
<!-- END MANIFEST -->

## 3. Raw Dataset Specification

<!-- BEGIN RAW -->
Header nguyên văn: `transaction_id,reference_id,amount,currency,status,transaction_time`. Raw locator dạng I/n hoặc P/n (record logic đếm từ 1), theo sau bằng .tên_cột khi cần. Với vùng lỗi chỉ ghi dải byte [đầu,cuối) từ 0 và dòng vật lý còn biết. Không tự dựng vị trí record từ vùng chưa tách. Đọc sáu ô như chuỗi. Bảo toàn literal rỗng, khoảng trắng, chữ O trong tiền và số 0 đầu mã. Lưu nguyên offset/precision của mốc. Chỉ diễn giải theo phiếu đúng nguồn, sự kiện và hiệu lực. Số tiền tính sau kiểm tra miền dùng số nguyên VND chính xác. Thứ tự xuất của mỗi phía độc lập.
<!-- END RAW -->

## 4. Supporting Evidence — toàn văn phiếu synthetic

<!-- BEGIN EVIDENCE -->
Mọi mục dưới đây thuộc DS-01/SC-00/v1. ID đầy đủ = scope/version/EV/mục. Mỗi biểu thức n chỉ định một mục riêng cho từng locator được liệt kê. Chủ ký đồng thời là owner trừ khi ghi khác. Các phiếu có hiệu lực nghiệp vụ từ 2026-11-01T00:00:00+07:00 đến trước 2027-01-01T00:00:00+07:00, sẵn cho lần rà từ 2026-12-29T12:00:00+07:00. T là mốc đọc theo manifest. Các mục bổ sung nhau, độc lập, chưa có thay thế hoặc tranh chấp trừ ghi rõ ở bản dẫn xuất. Biên nhận đủ kỳ do hai chủ ký tại lần chốt T. Các biểu thức ref và id trong lời ký lấy nguyên văn ở chính locator, kể cả khoảng trắng. Dữ kiện không nêu trong phiếu giữ mở.

| Phiếu/mục | Issuer, phía | Raw locator | Toàn văn lời xác nhận theo mục |
|---|---|---|---|
| EV-010/nhận, EV-011/nhận | Chủ I và chủ P, mỗi người ký cho phía mình | I/1–10 và P/1–10 tương ứng | Tôi đã đối lại bản kê nguồn do tôi phụ trách cho scope A-12, kỳ tháng 12 và version v1 tại T. File đúng digest trong manifest là toàn bộ phần được giao, gồm header và 9 lần ghi. Tôi xác nhận đã hoàn tất giao phần nguồn thuộc kỳ. |
| EV-012/hệ | Chủ I và chủ P đồng xác nhận | I/2–9, P/2–9, từng ô reference_id | Mã tham chiếu thanh toán của hai hệ là cùng hệ mã đối chiếu, cùng giá trị khi toàn chuỗi bằng nhau. Số 0 đầu và khoảng trắng là thành phần ký hiệu. Một mã có thể được dùng trong nhiều ghi nhận, phải kiểm sổ sự kiện và bản xuất. |
| EV-013/g.n, EV-014/g.n | L/G, thủ kho I hoặc P tương ứng | I/2–10, P/2–10 | Tại đúng vị trí n, tôi tra sổ nguồn và xác nhận danh tính bản gốc mang ký hiệu G- ghép với transaction_id nguyên văn ở vị trí này. Đây là lời xác nhận danh tính từ sổ nguồn. |
| EV-013/l.n, EV-014/l.n | L, thủ kho I hoặc P tương ứng | I/2–10, P/2–10 | Tôi so riêng cả sáu ô ở vị trí n với bản gốc đã dẫn ở g.n. Cả sáu literal và thứ tự ô được chuyển nguyên vẹn. Chứng nhận này áp dụng cho bản xuất, không sửa nội dung nghiệp vụ. |
| EV-015/x.n, EV-016/x.n | X, chủ sổ sự kiện I hoặc P | I/2–9, P/2–9 | Tôi tra từng giao dịch trong sổ của phía mình. Mỗi gốc ở danh sách này là một lần thu riêng có thật ở nguồn; không còn lần ghi thừa hay lần xuất lại khác trong bản kê đã ký. Token sự kiện thanh toán trong sổ là nguyên chuỗi reference_id của mục. |
| EV-020/m.n, EV-021/m.n | M, chủ nghiệp vụ I hoặc P | I/2–9; P/2–9 | Đây là chi tiết giao dịch thu theo mô hình thu hộ, chiều thu dương, VND. Bên I ghi gross. Bên P ghi gross ở 2,3,5,6,9 và actual net sau phí/điều chỉnh ở 4,7,8. Giá trị và cơ sở mỗi bên là của lần thanh toán mang token đã dẫn trong mục x.n. Gross ở hai bên chỉ cùng cơ sở cho cùng sự kiện. Net theo chứng từ là gross trừ phí cộng điều chỉnh có dấu. |
| EV-022/t.n, EV-023/t.n | Chủ ghi mốc I hoặc P | I/2–9, P/2–9 | Mốc ở ô transaction_time là lúc ghi nhận chính sự kiện thanh toán có token tại x.n, kể cả khi hai hệ báo khác ngày hoặc trạng thái. Hai đồng hồ dùng offset +07:00 và precision giây. Đây không phải giờ xuất file hoặc ngày tổng lô. |
| EV-030/s.n | S-I, chủ trạng thái I | I/2–9 | Trong version I này, paid tại mỗi mục dẫn xác nhận đã trả thành công cho lần thanh toán đang xét tại T. |
| EV-031/s.n | S-P, chủ trạng thái P | P/2–9 | Trong version P này, settled xác nhận đã trả thành công cho lần thanh toán được dẫn; failed tại P/3 xác nhận thất bại cuối cùng của lần thanh toán được dẫn. Không dùng trạng thái xuất file làm nghĩa giao dịch. |
| EV-032/b.1 | B, chuyên viên nghiệp vụ được hai chủ xác minh | I/4 và P/3 | Tôi đối chiếu cùng lần trả có token 0264 tại hai hệ. Lời xác nhận đã trả của I và thất bại cuối cùng của P liên quan chính lần trả đó và thực sự không tương thích tại T, chưa có phiếu đính chính. |
| EV-040/f.1, EV-041/f.1 | F, chủ phí P ký từng phiếu | P/8 (ref 5738); P/7 (ref 7185), tương ứng | Khoản IT-027 thuộc giao dịch 5738 và khoản IT-084 thuộc giao dịch 7185. Mỗi phiếu chỉ xác nhận khoản của giao dịch ghi trên phiếu đó, 1000 VND phí được trừ khỏi gross, là toàn bộ phí của lần thu này. |
| EV-042/j.1, EV-043/j.1 | J, chủ điều chỉnh P ký từng giao dịch | P/8 và P/7, tương ứng | Tôi đã rà hết sổ điều chỉnh giao dịch ở locator chỉ định, tại T chưa phát sinh khoản điều chỉnh nào. Tổng điều chỉnh có dấu của riêng giao dịch này là 0 VND. |
| EV-070/tiếp | Chủ I, BA quản lý phạm vi | I/10 | Đã nhận bản ghi I-0311 trong kỳ, đưa đối tượng này vào danh sách đánh giá phạm vi. Sổ tiếp nhận chưa phân biệt đây là giao dịch chi tiết hay dòng tổng lô. Chờ chủ I bổ sung chứng từ phân loại. |
| EV-071/kê | Chủ P, BA quản lý phạm vi | P/10 | Mục P-0171 là dòng tổng lô ngày 02/12 của bản kê quyết toán, 300000 VND, không phải chi tiết một giao dịch thanh toán; thuộc đối tượng tổng lô của kỳ đã khai. Không có giao dịch I tương ứng được khai cho dòng tổng này. |
| EV-081/r.1 | Chuyên viên rà hồ sơ, chủ phí và chủ điều chỉnh P trả lời | I/6 và P/4 | Một mục rà cho hồ sơ lần thu ref 0397. Phía phí chưa giao chứng từ phí. Phía điều chỉnh chưa xác nhận các khoản hoặc xác nhận không phát sinh. Ghi chung hai câu trả lời tại mục này, giữ riêng hai nội dung cần bổ sung. |
<!-- END EVIDENCE -->

## 5. Scenario Catalog — projection và phiếu thay đổi

<!-- BEGIN SCENARIOS -->
Mỗi view dùng bản gốc DS-01/SC-00/v1, scope riêng A-12/<ID>, kỳ C tháng 12, cùng T như manifest, version <ID>/v1. Các bản có t0/t1 dùng <ID>/v1 và <ID>/v2, có tiền nhiệm v1; t0=2026-12-29T23:59:59+07:00 và t1=T, trừ giờ cụ thể tại SC-12b. Mọi mục cơ sở hiện diện trước hoặc tại lần chốt đầu của view, bao gồm SC-12b (ký giao lúc 09:30). Mục mới t1 chỉ sẵn tại lần chốt t1. Lưu độc lập cả hai bản raw, mục và lần rà, kể cả khi byte giống nhau. Với SC-16c chỉ bản khai b nhận bản cập nhật. Không ghi thay đổi trở lại bản cha.

Thứ tự tái lập: (1) với từng phía giữ header, chép các record cha theo mảng chỉ số, phần tử k đếm từ 0 đi đến dòng view k+2. Chỉ số lặp tạo thêm một lần ghi; bỏ mọi dòng cha không chọn. (2) Với từng vị trí view đổi ô theo object JSON, giá trị [literal trước,literal sau], bảo toàn chuỗi. Serialize theo hợp đồng nguyên bản. (3) Áp thao tác byte nếu có. (4) Lập lại phiếu và biên nhận cho projection, rồi áp toàn văn bổ sung theo từng dòng dưới. Record cùng locator sau projection vẫn phải dẫn được đến dòng cha. Mảng rỗng là bản chỉ header, riêng SC-15b thiếu cả bản P; SC-17b không có bản nguồn.

**Sổ disposition.** Dựng riêng từng snapshot từ projection của SC-00/v1. Phiếu cha là dữ liệu gốc để lập phiếu synthetic cho view. Hệ thống khóa dưới đây quyết định duy nhất mục nào còn hiệu lực. Cột lời riêng trong catalog mô tả bối cảnh của chính những thao tác đã kê; không phát sinh thêm phiếu theo số câu.

| Khóa view | Mục nguồn theo phía I/P | Lời mặc định khi KEEP |
|---|---|---|
| I.rc, P.rc | EV-010/nhận, EV-011/nhận | Biên nhận của **bản thực nhận**, dẫn file, digest byte view, scope, C, T và số record thuộc projection. Tách việc giao đủ file khỏi quy thuộc từng dòng. Không tạo biên nhận cho bản vắng. |
| h | EV-012/hệ, theo locator | Cùng hệ mã; so chuỗi nguyên văn của ô reference. Không xác nhận phân bổ hoặc quan hệ sự kiện. |
| g, l | EV-013/014, g.n và l.n riêng | g xác nhận bản gốc G-<transaction_id của view>. l xác nhận riêng sáu literal nguyên vẹn so với bản gốc của view. |
| x | EV-015/016, x.n | Một lần thu độc lập của phía ký, không có ghi thừa/lần xuất lại, mang token là reference nguyên văn tại dòng. |
| detail, cur, dir, basis, model | EV-020/021, năm phần của m.n | Lần lượt là chi tiết giao dịch, VND, chiều thu, gross/actual net theo **dòng cha**, mô hình thu hộ gross trừ phí cộng điều chỉnh. Số tiền quan sát là literal trong view. M xác nhận nghĩa trường, không tự xác minh được danh tính gốc hay mức phí. |
| clock, zone, prec | EV-022/023, ba phần của t.n | Loại mốc là thanh toán, offset đồng hồ +07:00, precision giây. Chỉ ba khóa này cấp ngữ nghĩa mốc, zone và precision cho raw. M không cấp một zone dự phòng. Offset của T, chữ ký và khoảng hiệu lực dùng để định vị hồ sơ, không cấp offset cho transaction_time. |
| s | EV-030/031, s.n | Chỉ nghĩa do phía ký xác nhận cho status và sự kiện của dòng cha. Đổi literal status phải có disposition dưới, kể cả khi nghĩa mới vẫn là đã trả. |
| fee, j | EV-040/042 tương ứng dòng cha P/8; EV-041/043 tương ứng P/7 | Phí và lời xác nhận sổ điều chỉnh riêng từng giao dịch, giữ item và chủ ký. Khi đổi reference của hai giao dịch này, áp REMOVE tường minh dưới. |
| scope | EV-070/tiếp, EV-071/kê | Chỉ phát sinh từ I/10 hoặc P/10 cha. Giữ nguyên nghĩa phân loại của chính chủ nguồn. |
| b, review | EV-032/b.1, EV-081/r.1 | Mục nhiều locator. b chỉ chiếu từ đủ I/4 và P/3 cha; review chỉ từ đủ I/6 và P/4 cha. Dẫn **một mục** đến cả hai vị trí. |

**Cách mở sổ.** Với mỗi dòng cha 2–9 được giữ, khởi tạo h,g,l,x,detail,cur,dir,basis,model,clock,zone,prec,s tại từng locator view. Dòng cha 10 chỉ có g,l,scope. Bổ sung fee,j,b,review và rc theo bảng trên. Bỏ khỏi bản dẫn mọi mục/tọa độ ngoài projection; nguyên bản SC-00 lưu nguyên. Dòng cha xuất hiện hai lần tạo hai locator có đường về cùng vị trí cha. Phiếu ở mỗi locator ký cho literal của bản dẫn, gồm mã gốc theo transaction_id mới, mã sự kiện theo reference mới và đúng 6 ô của view trong lời l. Những xác nhận mang nghĩa nghiệp vụ chỉ thay bằng thao tác dưới; chuỗi ngày sai vẫn chỉ là literal sai. Mục clock chỉ nói loại mốc, không xác nhận ngày lịch đúng.

I2 là I/2, P3 là P/3 của **view**. Dấu + nối các locator thuộc một mục. Mỗi khóa bên trái dấu chấm xác định đối tượng/locator, hậu tố sau dấu chấm xác định mục. Ở phiếu cha n là số dòng trước projection. Lưu khóa cha, khóa view, phía, issuer, scope, version, khoảng hiệu lực và thời điểm sẵn sàng cùng lời ký. Khóa nguồn là ID/mục ở bảng trên kèm dòng cha (hoặc các dòng cha của b/review). Khóa mục mới là <scenario>/<version>/EV-090/<khóa view>; lời song song do CONFLICT thêm hậu tố /2. Khi nhiều khóa cùng một dòng bảng, áp độc lập cho từng khóa, cùng lời ký, ngoại trừ dấu + chỉ một mục duy nhất. Các alias trong lời như f.a, j.b chỉ tên phiếu của chính mục đó. Owner của g/l là thủ kho phía chỉ định, x là chủ sổ sự kiện, h do hai chủ nguồn, M/mốc/status/F/J theo đúng issuer bảng cơ sở. Biên nhận do chủ phía ký. Mục B do chuyên viên cùng hai chủ; a, bscope, cross và hold do BA cùng chủ liên quan; alias và u/8 do chuyên viên; note khác do chủ phía được dẫn ký.

**Thứ tự áp dụng.** KEEP mặc định cho mọi mục được chiếu. Sau đó đọc các dòng ED theo thứ tự in, chỉ áp dòng có đúng scenario và version (* là mọi phiên bản của ca). KEEP giữ nguyên lời cha trong view. ADD cấp mục mới chưa tồn tại. REMOVE lưu mốc thu hồi và khóa nguồn, loại toàn bộ lời của khóa ấy khỏi tập có hiệu lực. REPLACE lưu lời cũ để truy vết và chỉ dùng lời mới. CONFLICT giữ hai lời có cùng đối tượng/mục đích trong tập hiệu lực, không chọn đại diện. Chỉ các khóa liệt kê được tác động. Với một claim chia phần, rút một phần không rút phần khác của mục. Mọi mục của snapshot khác chỉ để truy lịch sử. Phiếu hiện hành có scope/C/T và khoảng hiệu lực chung như phần EVIDENCE, có mặt tại T của view; mục chỉ có từ v2 không có ở t0. Riêng j.a/j.b dùng [01/12/2026,01/01/2027) +07. Hai nghĩa SP và mục B của SC-12b dùng giờ hiệu lực ghi ở bảng; B của 09:30 chỉ có ở v1, không mang sang 10:15. Mục thay/rút vẫn giữ bản cha và reason thay/rút trong sổ lịch sử.

SC-16a/b/c có hai bản khai con. a chỉ cấp quyền sử dụng dữ kiện tại I/2,I/3,P/2,P/3; b chỉ tại I/3,I/4,P/3,P/4. Mỗi bản có biên nhận cho phần của chính nó. Khóa nhiều locator cần **tất cả** thuộc bản khai. Lời đối chiếu liên bản chỉ có khi xuất hiện mục cross. Ở SC-16c khi t1, a trỏ nguyên snapshot a/v1 tại t0, b trỏ b/v2 tại t1; chỉ b dùng thay đổi P/3. Ở SC-05, SC-09 và SC-12b, lần đọc lại v1 luôn dùng raw và sổ hiệu lực v1. Các ca không có dòng ED dùng KEEP cho toàn bộ mục đã chiếu. SC-17b không có raw, biên nhận hay mục giao dịch. Cột ED dùng số scenario bỏ tiền tố SC-.

| Sổ | Scenario | Version | Disposition | Khóa view | Nội dung, quan hệ hoặc giới hạn hiệu lực |
|---|---|---|---|---|---|
| ED | 01a | * | KEEP | I.rc P.rc | Cả hai sổ giao đủ, P chỉ có header. |
| ED | 01b | * | REPLACE | P3.x | Chủ P xác nhận P-4103 là gốc riêng, sự kiện mang mã 12; P/2 giữ mã 0012. |
| ED | 02a | * | REMOVE | I2.h P2.h | Hai chủ nguồn chưa ký xác nhận hệ mã. |
| ED | 02b | * | REPLACE | P2.x P3.x | Mỗi vị trí là một lần thu độc lập ở phía ký, mã tham chiếu dùng lại; chưa có chứng từ phân bổ cho phía kia. |
| ED | 02c | * | REPLACE | I2.x I3.x | Mỗi vị trí là một lần thu độc lập ở phía ký, mã tham chiếu dùng lại; chưa có chứng từ phân bổ cho phía kia. |
| ED | 02d | * | REPLACE | I2.x I3.x P2.x P3.x | Mỗi vị trí là một lần thu độc lập ở phía ký, mã tham chiếu dùng lại; chưa có chứng từ phân bổ cho phía kia. |
| ED | 04b | * | REPLACE | I2.x I3.x | Mỗi vị trí là một lần thu độc lập ở phía ký, mã tham chiếu dùng lại; chưa có chứng từ phân bổ cho phía kia. |
| ED | 02e | * | REPLACE | I2.x | Chủ I xác nhận một lần thu trong sổ riêng; ô reference trống, chưa cấp token sự kiện liên nguồn. |
| ED | 03a | * | REPLACE | I2.x I3.x | Hai lần xuất cùng G-I-0417, cùng một sự kiện, sáu ô nguyên vẹn. Chủ I xác nhận một lần thu. |
| ED | 03b | * | REPLACE | P2.x P3.x | Sổ P có hai lần xuất cho một sự kiện, cùng gốc G-P-0151. Chủ P chưa xác nhận lần nào đại diện. |
| ED | 03b | * | REPLACE | P3.l | Sáu ô của lần xuất sau khác bản gốc tại amount: 100001 so với 100000; giữ cả hai bản, không chứng nhận lần sau nguyên vẹn. |
| ED | 04a | * | REPLACE | I2.x I3.x | Hai gốc riêng ghi cùng một lần thanh toán; chủ I xác nhận lần ghi I/3 là ghi thừa. |
| ED | 04a | * | CONFLICT | I2.s | SI/2 ghi đang xử lý, cùng raw paid, sự kiện, đối tượng và khoảng hiệu lực với SI/1 đã trả (mục I2.s). |
| ED | 05 | v1 | REMOVE | P2.g P3.g P2.l P3.l P2.x P3.x | Chỉ biết hai lần nhận; chưa có xác nhận danh tính, tính nguyên vẹn hoặc quan hệ sự kiện giữa hai lần. |
| ED | 05 | v2 | REPLACE | P2.g P3.g | Thủ kho P xác nhận cả hai lần nhận dẫn cùng bản P/7 trong sổ gốc, ký hiệu G-P-0151. |
| ED | 05 | v2 | REPLACE | P2.l P3.l | Đã so riêng đủ sáu literal của từng lần với P/7, nguyên vẹn. |
| ED | 05 | v2 | REPLACE | P2.x P3.x | Chủ P xác nhận đây là hai lần xuất của một lần thu, không có ghi thừa sự kiện. |
| ED | 07a | * | REMOVE | I2.basis P2.basis I2.model P2.model | Chưa xác nhận cơ sở tiền và mô hình thu của giao dịch. Còn xác nhận tiền tệ và chiều. |
| ED | 07c | * | REPLACE | I2.cur | Chủ I xác nhận 100 USD tại I/2.amount và I/2.currency. P vẫn xác nhận 100 VND; chưa có căn cứ quy đổi. |
| ED | 08a | * | REMOVE | P2.fee | Thu hồi lời cũ về giá trị IT-027 của giao dịch 5738 trong view. |
| ED | 08a | * | ADD | P2.fa | f.a: chủ phí P xác nhận IT-027 là toàn bộ phí, 5000 VND trừ vào giao dịch 5738. |
| ED | 08a | * | ADD | P2.fb | f.b: chủ phí P cũng xác nhận đúng IT-027, 5000 VND, cùng hiệu lực với f.a. |
| ED | 08b | * | REMOVE | P2.fee | Thu hồi lời cũ về giá trị IT-027 của giao dịch 5738 trong view. |
| ED | 08b | * | ADD | P2.fa | f.a: chủ phí P xác nhận IT-027 là toàn bộ phí, 5000 VND trừ vào giao dịch 5738. |
| ED | 08b | * | CONFLICT | P2.fa | f.b: cùng issuer, khoản IT-027 và hiệu lực như f.a, nhưng ghi 3000 VND, chưa phân xử. |
| ED | 08c | * | REMOVE | P2.fee | Thu hồi lời cũ về giá trị IT-027 của giao dịch 5738 trong view. |
| ED | 08c | * | ADD | P2.fa | f.a: chủ phí P xác nhận IT-027 là toàn bộ phí, 5000 VND trừ vào giao dịch 5738. |
| ED | 08c | * | CONFLICT | P2.fa | f.b: cùng issuer, khoản IT-027 và hiệu lực như f.a, nhưng ghi 3000 VND, chưa phân xử. |
| ED | 08d | * | REMOVE | P2.j | Thu hồi xác nhận không phát sinh điều chỉnh cho giao dịch 5738. |
| ED | 08d | * | ADD | P2.ja | j.a: chủ điều chỉnh P xác nhận khoản JT-201 tăng net +200 VND cho 5738, hiệu lực [01/12,01/01), cùng lúc với j.b. |
| ED | 08d | * | CONFLICT | P2.ja | j.b: cùng JT-201, cùng giao dịch và khoảng hiệu lực với j.a, giảm net −200 VND, chưa phân xử. |
| ED | 09 | v2 | CONFLICT | P2.basis | M2 của chủ P xác nhận net cho đúng sự kiện và P/2, M1 của P/2 vẫn xác nhận gross, cả hai chưa phân xử. |
| ED | 11a | * | REMOVE | I2.zone P2.zone | Rút toàn bộ lời xác nhận zone/offset/quy ước đồng hồ cho hai mốc raw, kể cả cách đọc từ M hoặc từ các mục mốc. Hai timestamp không có offset. |
| ED | 11b | * | REPLACE | I2.prec P2.prec | Chỉ xác nhận precision ngày địa phương của literal. Chưa có giờ, phút, giây; không lấy nửa đêm thay thế. |
| ED | 11b | * | REMOVE | I2.zone P2.zone | Ngày địa phương không cung cấp offset cho một thời điểm cụ thể. |
| ED | 11c | * | ADD | I2.note | Chủ I xác nhận chưa cấp đính chính cho ngày 30/02 của literal. |
| ED | 11d | * | REPLACE | P2.clock | Chủ ghi mốc P xác nhận P/2.transaction_time ghi giờ quyết toán liên quan lần thu. Lời cũ ghi thời điểm thanh toán hết hiệu lực trong view; tiền và trạng thái vẫn mô tả thanh toán. |
| ED | 12a | * | REPLACE | I2.s | S-I xác nhận done là đã trả cho lần thanh toán ở I/2 tại T. |
| ED | 12a | * | REMOVE | P2.s | Chưa có lời xác nhận nghĩa done của P/2 cho lần thanh toán tại T. |
| ED | 12a | * | ADD | P2.note | Chủ P chỉ giải thích done ở bước tiếp nhận khác sau T. Mục ghi nhận sự thiếu tài liệu hiện hành; lời cho sự kiện sau T không có hiệu lực đối với mốc đang xét. |
| ED | 12b | v1 | REPLACE | P2.s | SP cho chính lần trả: pending là đang xử lý, hiệu lực 01/12/2026 từ 09:00 đến trước 10:00 +07, có mặt lúc 09:30. |
| ED | 12b | v1 | ADD | I2+P2.b | B đã rà đúng lần trả, paid và pending của hai bên không tương thích tại 09:30 +07 ngày 01/12. |
| ED | 12b | v2 | REPLACE | P2.s | SP của cùng lần trả: settled là đã trả từ 10:00 +07 ngày 01/12/2026 đến hết khoảng hiệu lực chung; có mặt lúc 10:15. |
| ED | 12c | * | REPLACE | I2.s | S-I xác nhận pending là đang xử lý tại T. |
| ED | 12c | * | ADD | I2+P2.b | B xác nhận đang xử lý và đã trả thực sự không tương thích cho cùng lần thu tại T. |
| ED | 12d | * | REPLACE | I2.s P2.s | Chủ mỗi phía xác nhận failed là thất bại cuối cùng tại T. |
| ED | 12e | * | REPLACE | I2.s P2.s | Chủ mỗi phía xác nhận pending là đang xử lý tại T. |
| ED | 12f | * | REPLACE | I2.s | Chủ I xác nhận cancelled là đã hủy. |
| ED | 12f | * | REPLACE | P2.s | Chủ P xác nhận failed là thất bại. Chưa có phiếu B về quan hệ hủy và thất bại. |
| ED | 13 | * | REMOVE | P2.fee P3.fee P2.j P3.j | Rút F/J cũ của 7185 và 5738 khi chuyển projection sang tham chiếu 0012. |
| ED | 13 | * | REPLACE | P2.basis P3.basis | Chủ P xác nhận hai lần thu được ghi gross; chưa xác nhận một số tiền hợp lệ thay cho literal. |
| ED | 13 | * | REPLACE | P2.x P3.x | Hai lần thu riêng ở P, cùng mang token 0012; chưa có phân bổ riêng. |
| ED | 19b | * | REMOVE | P2.fee P3.fee P2.j P3.j | Rút F/J cũ của 7185 và 5738 khi chuyển projection sang tham chiếu 0012. |
| ED | 19b | * | REPLACE | P2.basis P3.basis | Chủ P xác nhận hai lần thu được ghi gross; chưa xác nhận một số tiền hợp lệ thay cho literal. |
| ED | 19b | * | REPLACE | P2.x P3.x | Hai lần thu riêng ở P, cùng mang token 0012; chưa có phân bổ riêng. |
| ED | 19c | * | REMOVE | P2.fee P3.fee P2.j P3.j | Rút F/J cũ của 7185 và 5738 khi chuyển projection sang tham chiếu 0012. |
| ED | 19c | * | REPLACE | P2.basis P3.basis | Chủ P xác nhận hai lần thu được ghi gross; chưa xác nhận một số tiền hợp lệ thay cho literal. |
| ED | 19c | * | REPLACE | P2.x P3.x | Hai lần thu riêng ở P, cùng mang token 0012; chưa có phân bổ riêng. |
| ED | 14a | * | ADD | I3+P3.alias | Chuyên viên dẫn u/7 hai lần, cả hai là cùng một mục EV-081/r.1 tại I/3,P/3 (ref 0397). |
| ED | 14b | * | ADD | I3+P3.alias | Chuyên viên dẫn u/7 hai lần, cả hai là cùng một mục EV-081/r.1 tại I/3,P/3 (ref 0397). |
| ED | 14b | * | REMOVE | P3.clock P3.zone P3.prec | Rút xác nhận có một mốc đo được của P/3; literal trống. |
| ED | 14b | * | ADD | P3.note | Chuyên viên lập u/8 riêng cho ô P/3.transaction_time chưa có giá trị. |
| ED | 15a | * | KEEP | I.rc P.rc | Hai nguồn xác nhận kỳ trống tại T. |
| ED | 15b | * | REPLACE | I.rc | Chủ I ký đã giao phần I; dự kiến đủ I và P nhưng chưa nhận P và chưa có xác nhận kỳ rỗng. |
| ED | 16a | * | ADD | I2+I3+P2+P3.a | BA nhận bản khai a, chỉ gồm I/2,I/3,P/2,P/3. |
| ED | 16a | * | ADD | I3+I4+P3+P4.bscope | BA nhận bản khai b, chỉ gồm I/3,I/4,P/3,P/4. |
| ED | 16b | * | ADD | I2+I3+P2+P3.a | BA nhận bản khai a, chỉ gồm I/2,I/3,P/2,P/3. |
| ED | 16b | * | ADD | I3+I4+P3+P4.bscope | BA nhận bản khai b, chỉ gồm I/3,I/4,P/3,P/4. |
| ED | 16c | * | ADD | I2+I3+P2+P3.a | BA nhận bản khai a, chỉ gồm I/2,I/3,P/2,P/3. |
| ED | 16c | * | ADD | I3+I4+P3+P4.bscope | BA nhận bản khai b, chỉ gồm I/3,I/4,P/3,P/4. |
| ED | 16a | * | ADD | I3+P3.cross | BA đã đối bản kê a và b: cùng đối tượng tại hai locator được dẫn, cùng sự kiện, byte dữ kiện và chứng từ cùng version. |
| ED | 16c | v2 | REPLACE | P3.s | Chủ P xác nhận settled là đã trả trong bản b cập nhật. |
| ED | 16c | v2 | REMOVE | I3+P3.b | Phiếu B cũ chỉ thuộc bản trước; chưa có xác nhận không tương thích cho trạng thái mới của bản b. |
| ED | 18a | * | REPLACE | I.rc | Đã nhận bytes I. Biết biên dòng vật lý 2 nhưng chưa chứng nhận đủ điều kiện đọc sáu trường theo hợp đồng. |
| ED | 18a | * | REMOVE | I2.h I2.g I2.l I2.x I2.detail I2.cur I2.dir I2.basis I2.model I2.clock I2.zone I2.prec I2.s | Chủ I chưa cấp bản đính chính. Rút chứng nhận cấp trường/hàng của dòng lỗi, giữ bản và locator vật lý. |
| ED | 18b | * | REPLACE | I.rc | Đã nhận bytes I. Biết biên dòng vật lý 2 nhưng chưa chứng nhận đủ điều kiện đọc sáu trường theo hợp đồng. |
| ED | 18b | * | REMOVE | I2.h I2.g I2.l I2.x I2.detail I2.cur I2.dir I2.basis I2.model I2.clock I2.zone I2.prec I2.s | Chủ I chưa cấp bản đính chính. Rút chứng nhận cấp trường/hàng của dòng lỗi, giữ bản và locator vật lý. |
| ED | 18c | * | REPLACE | I.rc | Đã nhận bytes I. Biết biên dòng vật lý 2 nhưng chưa chứng nhận đủ điều kiện đọc sáu trường theo hợp đồng. |
| ED | 18c | * | REMOVE | I2.h I2.g I2.l I2.x I2.detail I2.cur I2.dir I2.basis I2.model I2.clock I2.zone I2.prec I2.s | Chủ I chưa cấp bản đính chính. Rút chứng nhận cấp trường/hàng của dòng lỗi, giữ bản và locator vật lý. |
| ED | 18d | * | REPLACE | I.rc | Đã nhận bytes I. Biết biên dòng vật lý 2 nhưng chưa chứng nhận đủ điều kiện đọc sáu trường theo hợp đồng. |
| ED | 18d | * | REMOVE | I2.h I2.g I2.l I2.x I2.detail I2.cur I2.dir I2.basis I2.model I2.clock I2.zone I2.prec I2.s | Chủ I chưa cấp bản đính chính. Rút chứng nhận cấp trường/hàng của dòng lỗi, giữ bản và locator vật lý. |
| ED | 18e | * | REPLACE | I.rc | Đã nhận bytes I; giữ header và vùng từ đầu dòng vật lý 2 đến EOF; chưa biết số record trong vùng. |
| ED | 18e | * | REMOVE | I2.h I2.g I2.l I2.x I2.detail I2.cur I2.dir I2.basis I2.model I2.clock I2.zone I2.prec I2.s | Chủ I chưa cấp bản đính chính. Rút chứng nhận cấp trường/hàng của dòng lỗi, giữ bản và locator vật lý. |
| ED | 19a | * | REPLACE | I.rc | Chủ I đã giao file và rà toàn bộ bản kê các giao dịch được ký phân bổ cho scope này tại T. Chưa có mục được ký phân bổ tương ứng với mã 0012. Dòng I/2 thuộc tập chờ xác minh lô; chưa thể xác nhận độ đủ nghiệp vụ toàn kỳ. |
| ED | 19a | * | ADD | I2.hold | Chủ I và BA ký biên bản nhận I/2: mã lô chưa đối chiếu với danh sách phân bổ; tạm giữ dòng trong sổ rà tại T. Chưa có phiếu nhận diện riêng một đối tượng nghiệp vụ để đánh giá phạm vi. Chủ I phải cấp bản phân bổ hoặc biên bản phân loại ở lần chốt sau. |
| ED | 19a | * | REMOVE | I2.x I2.detail I2.basis I2.model I2.dir | Rút xác nhận tư cách giao dịch thu, sự kiện độc lập, chiều thu, cơ sở gross và mô hình thu của I/2 trong scope đang rà. |
| ED | 19a | * | REMOVE | I2.s I2.clock | Chưa ký lời diễn giải trạng thái và loại sự kiện của mốc cho dòng I/2 ở scope này. |
| ED | 19a | * | REPLACE | I2.cur | Chủ I chỉ xác nhận ô currency của bản nhận ghi VND; chưa xác nhận tư cách đóng góp số tiền trong kỳ. |
| ED | 19a | * | KEEP | I2.g I2.l I2.h I2.zone I2.prec | Giữ danh tính bản gốc, sáu literal nguyên vẹn, hệ mã nguồn, offset và precision ghi nhận. Các lời này không chứng minh lô thuộc scope. |
| ED | 19a | * | KEEP | P.rc P2.g P2.l P2.h P2.x P2.detail P2.cur P2.dir P2.basis P2.model P2.clock P2.zone P2.prec P2.s | Chủ P xác nhận P/2 là chi tiết một lần thu trong bản kê đã ký cho scope và kỳ này; phần P đã giao đủ. |
| ED | 19c | * | REPLACE | P.rc | Đã nhận header, hai record có biên rõ và một vùng từ dòng vật lý 4 đến EOF chưa có quote đóng. Chủ P chưa cấp đính chính hoặc xác nhận số record trong vùng. |

Các thao tác byte dưới dùng ASCII trên view đã serialize. remove-header: xóa đúng chuỗi `,currency` của dòng 1 I. duplicate-header: thay riêng `currency` bằng `amount` ở dòng 1 I. short: xóa đúng `,VND` ở dòng 2 I; long: thêm `,x` trước LF cuối dòng 2 I. quote: chèn byte 22 hex ngay đầu dòng 2 I, giữ byte cuối và không đóng quote. tail: sau LF cuối bản P chèn 3 byte hex 22 78 0A, dòng vật lý mới số 4 đến EOF. Phía còn lại giữ nguyên. Tự xác định các dải byte trên bản dẫn trước và sau thao tác, tính từ offset 0 với biên phải mở; ghi dòng vật lý và EOF thực đo.

| Scenario | Dòng cha I → view | Dòng cha P → view | Đổi ô view [trước,sau] | Byte op | Toàn văn mục riêng của view |
|---|---|---|---|---|---|
| SC-01a | [2] | [] | {} | — | Hai chủ nguồn xác nhận đã rà đủ danh sách được giao, P gửi bản chỉ header. |
| SC-01b | [2] | [5,5] | {"P/3":{"transaction_id":["P-0151","P-4103"],"reference_id":["0012","12"]}} | — | Mục G và X của P/3 xác nhận gốc riêng P-4103, sự kiện 12 riêng với 0012. |
| SC-02a | [2] | [5] | {} | — | Rút toàn bộ EV-012 (H) khỏi hồ sơ. Cả hai bản nguồn đã nhận. |
| SC-02b | [2] | [5,5] | {"P/3":{"transaction_id":["P-0151","P-4103"]}} | — | Các dòng thêm là ghi nhận gốc riêng của bên xuất. Reference có thể trùng. Không có phiếu phân bổ đối tác cho từng giao dịch. |
| SC-02c | [2,2] | [5] | {"I/3":{"transaction_id":["I-0417","I-9126"]}} | — | Các dòng thêm là ghi nhận gốc riêng của bên xuất. Reference có thể trùng. Không có phiếu phân bổ đối tác cho từng giao dịch. |
| SC-02d | [2,2] | [5,5] | {"I/3":{"transaction_id":["I-0417","I-9126"]},"P/3":{"transaction_id":["P-0151","P-4103"]}} | — | Các dòng thêm là ghi nhận gốc riêng của bên xuất. Reference có thể trùng. Không có phiếu phân bổ đối tác cho từng giao dịch. |
| SC-02e | [2] | [] | {"I/2":{"reference_id":["0012",""]}} | — | Hai nguồn đã rà đủ. EV-012 chỉ xác nhận hệ mã, không cấp mã thay cho ô trống. |
| SC-03a | [2,2] | [5] | {} | — | L của chủ I tại I/2,I/3: hai lần nhận nguyên văn cùng gốc G-I-0417. So cả sáu literal. X xác nhận cùng lần xuất lại, không có ghi thừa sự kiện. |
| SC-03b | [2] | [5,5] | {"P/3":{"amount":["100000","100001"]}} | — | L của chủ P tại P/2,P/3: cùng gốc G-P-0151, hai phiên bản tiền khác nhau, chưa xác định bản đại diện. Thay mục nguyên vẹn của lần gửi sau; cả hai được giữ. |
| SC-04a | [2,2] | [5] | {"I/3":{"transaction_id":["I-0417","I-9126"]}} | — | X của chủ I tại I/2,I/3 thay lời độc lập: hai gốc G-I-0417/G-I-9126 ghi cùng một sự kiện thanh toán, lần ghi thứ hai là ghi thừa. Với riêng I/2 ở T: mục SI/1 xác nhận paid là đã trả; mục SI/2 của cùng bên cho cùng raw/sự kiện/khoảng hiệu lực xác nhận vẫn đang xử lý; chưa phân xử. Giữ cả hai. |
| SC-04b | [2,2] | [5] | {"I/3":{"transaction_id":["I-0417","I-9126"]}} | — | Hai mục X của chủ I tại I/2,I/3 xác nhận đây là hai sự kiện độc lập cùng dùng reference; chưa có phiếu chỉ định P thuộc sự kiện nào. |
| SC-05 | [2] | [5,5] | {} | — | t0: chủ P giao hai lần P-0151 với cùng sáu literal, chưa cấp L/X chứng minh cùng gốc. Mỗi lần nhận có biên nhận riêng; rút mục G, tính nguyên vẹn và X giữa hai lần nhận. t1: chủ P cấp L tại P/2,P/3 dẫn vị trí P/7 trong sổ gốc của chủ P, xác nhận cả sáu literal nguyên vẹn cùng một bản; X xác nhận một sự kiện. L/X mới chỉ sẵn từ t1. |
| SC-06 | [2,5] | [5,9] | {"P/2":{"amount":["100000","99999"]},"P/3":{"amount":["100000","100001"]}} | — | M xác nhận cùng cơ sở gross ở cả hai giao dịch, VND, cùng chiều. |
| SC-07a | [2] | [5] | {} | — | Rút thuộc tính cơ sở gross và mô hình thu của M cho I/2,P/2; vẫn xác nhận VND, chiều và mốc. |
| SC-07b | [6] | [4] | {} | — | Giữ M về gross/net và hồ sơ tiếp nhận, chưa nhận phiếu F hoặc J cho giao dịch. |
| SC-07c | [2] | [5] | {"I/2":{"amount":["100000","100"],"currency":["VND","USD"]},"P/2":{"amount":["100000","100"]}} | — | M của chủ I tại I/2 xác nhận 100 USD, P/2 là 100 VND; không có phép quy đổi được xác nhận. |
| SC-08a | [3] | [8] | {"I/2":{"amount":["100000","500000"]},"P/2":{"amount":["99000","495000"]}} | — | Thay F riêng của giao dịch bằng hai phiếu của chủ phí f.a và f.b, cùng khoản IT-027, cùng giá trị 5000 VND, cùng hiệu lực tại T. J0 gốc còn hiệu lực. |
| SC-08b | [3] | [8] | {"I/2":{"amount":["100000","500000"]},"P/2":{"amount":["99000","495000"]}} | — | Thay F riêng bằng hai phiếu f.a/f.b của chủ phí, cùng IT-027, cùng kỳ và hiệu lực tại T, một ghi 5000 VND, một ghi 3000 VND; chưa có lời phân xử. Giữ J0. |
| SC-08c | [3] | [8] | {"I/2":{"amount":["100000","500000"],"transaction_time":["2026-12-02T09:15:00+07:00","2026-12-04T10:00:00+07:00"]},"P/2":{"amount":["99000","495000"],"transaction_time":["2026-12-02T09:15:00+07:00","2026-12-06T10:00:01+07:00"]}} | — | Thay phiếu F bằng f.a=5000 và f.b=3000 VND cho cùng IT-027, cùng T, chưa có phiếu thay thế. M xác nhận hai mốc thanh toán ghi trong view còn độc lập; J0 có phiếu. |
| SC-08d | [3] | [8] | {} | — | Giữ F=1000 VND. Thay phiếu J0 bằng j.a và j.b do chủ điều chỉnh phát hành, cùng khoản JT-201, cùng giao dịch I/2,P/2. Hai lời xác nhận trong [01/12/2026,01/01/2027) tại +07, cùng sẵn lúc T: j.a tăng net +200 VND, j.b giảm net −200 VND. Không có phiếu ưu tiên bản nào. |
| SC-09 | [2] | [5] | {"I/2":{"amount":["100000","100001"]}} | — | t0: M xác nhận hai gross. t1: chủ P gửi mục M2 cho cùng P/2 tại cùng sự kiện, xác nhận giá trị là net thay vì gross, chưa phân xử với M1. Giữ cả hai mục ở t1, chỉ M1 sẵn ở t0. |
| SC-10a | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-06T10:00:00+07:00"]}} | — | M xác nhận hai mốc cùng lần thanh toán, offset +07, precision giây. |
| SC-10b | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-06T10:00:01+07:00"]}} | — | M xác nhận hai mốc cùng lần thanh toán, offset +07, precision giây. |
| SC-10c | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-02T10:00:00+07:00"]}} | — | M xác nhận hai mốc cùng lần thanh toán, offset +07, precision giây. |
| SC-10d | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-02T09:59:59+07:00"]}} | — | M xác nhận hai mốc cùng lần thanh toán, offset +07, precision giây. |
| SC-11a | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04T10:00:00"]}} | — | Rút xác nhận offset và quy ước zone cho cả hai nguồn trong M. |
| SC-11b | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-04"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-06"]}} | — | M chỉ xác nhận ngày địa phương, chưa cấp giờ hoặc precision giây. |
| SC-11c | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-02-30T10:00:00+07:00"]}} | — | Chủ I cung cấp literal như view, chưa có đính chính ngày. |
| SC-11d | [2] | [5] | {} | — | M thay ngữ nghĩa mốc P/2 là giờ quyết toán; mốc I/2 là giờ thanh toán. Phần tiền, trạng thái vẫn nói về thanh toán. |
| SC-11e | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-11-30T23:59:59+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-01T00:00:01+07:00"]}} | — | Chủ nguồn và BA xác nhận kỳ đối soát C tháng 12 và giữ ngày nguồn tương ứng. |
| SC-12a | [2] | [5] | {"I/2":{"status":["paid","done"]},"P/2":{"status":["settled","done"]}} | — | SI của I/2 xác nhận đã trả. SP chỉ giải thích done ở một bước tiếp nhận khác sau T; rút mọi nghĩa P/2 tại lần thanh toán đang rà. |
| SC-12b | [2] | [5] | {"I/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-01T09:00:00+07:00"]},"P/2":{"transaction_time":["2026-12-01T09:15:00+07:00","2026-12-01T09:00:00+07:00"],"status":["settled","pending"]}} | — | t0=01/12 09:30 +07: SI paid là đã trả, SP pending có hiệu lực 09:00–trước 10:00. B xác nhận hai nghĩa khác tại 09:30 cùng lần thanh toán. t1=01/12 10:15 +07: bản P kế tiếp thay status pending thành settled tại P/2, SP mới có hiệu lực từ 10:00 xác nhận đã trả. B cũ chỉ xác nhận tại 09:30. Các phiếu/biên nhận của view có sẵn tại T tương ứng. |
| SC-12c | [2] | [5] | {"I/2":{"status":["paid","pending"]},"P/2":{"status":["settled","settled"]}} | — | B của người xác nhận ca ghi cùng sự kiện và hai nghĩa đang xử lý/đã trả thực sự khác tại T. |
| SC-12d | [2] | [5] | {"I/2":{"status":["paid","failed"]},"P/2":{"status":["settled","failed"]}} | — | Hai nguồn xác nhận thất bại cuối cùng cho chính lần trả. |
| SC-12e | [2] | [5] | {"I/2":{"status":["paid","pending"]},"P/2":{"status":["settled","pending"]}} | — | Hai nguồn xác nhận cùng đang xử lý tại T. |
| SC-12f | [2] | [5] | {"I/2":{"status":["paid","cancelled"]},"P/2":{"status":["settled","failed"]}} | — | SI xác nhận hủy, SP xác nhận thất bại. Chưa có B hoặc chính sách cho quan hệ hủy→thất bại trong ca này. |
| SC-13 | [2] | [7,8] | {"P/2":{"reference_id":["7185","0012"],"amount":["99000",""]},"P/3":{"reference_id":["5738","0012"],"amount":["99000","1O"]}} | — | Chủ P xác nhận hai dòng riêng, H cùng hệ. Rút F/J của hai reference trước khi đổi mã và dùng M gross cho hai ghi nhận giao dịch. Giữ hai literal tiền gốc trong view. |
| SC-14a | [4,6,10] | [3,4,10] | {"I/4":{"amount":["10O000","100000"]}} | — | Phiếu tiếp nhận đối tượng I/4 chưa tách chi tiết/lô. Người rà dẫn cùng mục phí u/7 hai lần trong sổ tra (alias u/7 = mục EV-081 của giao dịch 0397). |
| SC-14b | [4,6,10] | [3,4,10] | {"I/4":{"amount":["10O000","100000"]},"P/3":{"transaction_time":["2026-12-05T09:15:00+07:00",""]}} | — | Chủ I chưa phân biệt I/4 là chi tiết hay tổng lô. Người rà dẫn hai lần u/7, cùng một mục EV-081 của ref 0397. Người rà mở thêm mục u/8 dẫn P/3.transaction_time chưa có mốc. Truy phiếu giá trị phí riêng với mục thời gian. |
| SC-15a | [] | [] | {} | — | Hai chủ nguồn ký nhận bản trống, xác nhận đầy đủ kỳ và không có sự kiện trong phạm vi. |
| SC-15b | [2] | [] | {} | — | Thay biên nhận: nguồn dự kiến I và P, chỉ I đã nhận. Không có bản P và chưa có phiếu xác nhận kỳ rỗng. |
| SC-16a | [2,4,6] | [5,3,4] | {} | — | Bản khai a chỉ nhận tập dòng view I/2,I/3,P/2,P/3; b nhận I/3,I/4,P/3,P/4. C chung. BA xác minh mục giao dùng đúng hai locator base I/4,P/3 (view I/3,P/3), cùng sự kiện, sáu literal mỗi phía và hồ sơ cùng phiên bản ở cả hai bản khai. |
| SC-16b | [2,4,6] | [5,3,4] | {} | — | Bản khai a chỉ nhận tập dòng view I/2,I/3,P/2,P/3; b nhận I/3,I/4,P/3,P/4. C chung. Rút lời BA xác minh đối tượng chung giữa hai bản khai. Hai bên chưa xác nhận tương ứng của định danh cục bộ. |
| SC-16c | [2,4,6] | [5,3,4] | {} | — | Bản khai a chỉ nhận tập dòng view I/2,I/3,P/2,P/3; b nhận I/3,I/4,P/3,P/4. C chung. Bản khai thứ hai dùng lần cập nhật t1; tại đối tượng giao P/3 (base P/3) đổi failed thành settled. SP thay bằng nghĩa đã trả và B cũ hết phạm vi. Chưa đối chiếu sự khác nhau giữa hai bản khai. |
| SC-17a | [2,4,6] | [5,3,4] | {} | — | Hai biên nhận của scope này đủ nguồn và kỳ. |
| SC-17b | [] | [] | {} | — | Không phát hành bản xuất hoặc phiếu giao dịch trong scope này. |
| SC-18a | [2] | [5] | {} | remove-header | Chủ I bàn giao đúng chuỗi byte ở mục thao tác, chưa cấp bản đính chính. Các lời về nội dung trường chỉ dùng nếu còn xác định được ranh giới. |
| SC-18b | [2] | [5] | {} | duplicate-header | Chủ I bàn giao đúng chuỗi byte ở mục thao tác, chưa cấp bản đính chính. Các lời về nội dung trường chỉ dùng nếu còn xác định được ranh giới. |
| SC-18c | [2] | [5] | {} | short | Chủ I bàn giao đúng chuỗi byte ở mục thao tác, chưa cấp bản đính chính. Các lời về nội dung trường chỉ dùng nếu còn xác định được ranh giới. |
| SC-18d | [2] | [5] | {} | long | Chủ I bàn giao đúng chuỗi byte ở mục thao tác, chưa cấp bản đính chính. Các lời về nội dung trường chỉ dùng nếu còn xác định được ranh giới. |
| SC-18e | [2] | [5] | {} | quote | Chủ I bàn giao đúng chuỗi byte ở mục thao tác, chưa cấp bản đính chính. Các lời về nội dung trường chỉ dùng nếu còn xác định được ranh giới. |
| SC-19a | [2] | [5] | {} | — | Biên nhận I và mục hold ghi I/2 đang chờ chủ I xác minh phân bổ lô. Thủ kho giữ xác nhận gốc và tính nguyên vẹn của bản nhận. Các mục nguồn có hiệu lực theo sổ ED ở trên. Chủ P đã ký bản kê của P/2 cho scope và kỳ này. |
| SC-19b | [2] | [7,8] | {"P/2":{"reference_id":["7185","0012"],"amount":["99000",""]},"P/3":{"reference_id":["5738","0012"],"amount":["99000","1O"]}} | — | Áp đúng các lời chủ P và M của SC-13 ở scope riêng của ca này. |
| SC-19c | [2] | [7,8] | {"P/2":{"reference_id":["7185","0012"],"amount":["99000",""]},"P/3":{"reference_id":["5738","0012"],"amount":["99000","1O"]}} | tail | Áp lời chủ P và M của SC-13, thêm vùng chưa đóng quote sau hai record P; issuer xác nhận chưa cung cấp đính chính. |
<!-- END SCENARIOS -->

## 6. Expected Oracle

<!-- BEGIN ORACLE -->
**Bản đối chứng W** · DS-01/SC-00/v1 tại T của manifest. W là tên bộ đối chứng. S1–O1 chỉ dùng khi review expected. Thứ tự xét theo DT là 02 ngoài phạm vi → 01 phạm vi mở → 03 ngoại lệ độc lập → 01 thiếu quy tắc → 04 chưa đủ → 05 cầu nối → 06 trực tiếp. Basis ghi vì sao chọn nhánh. Primary là quy tắc trình bày riêng.

### Reconciliation Results

Unit ID trong bảng có namespace A-12/SC-00/v1. CI<n> và CP<n> là Candidate nhận đúng một occurrence tương ứng ở SC-00. Mỗi cặp có đúng một Candidate mỗi phía. Danh tính gốc được issuer xác minh qua mục g.n, còn tính nguyên vẹn qua l.n. Hai unit phạm vi riêng giữ nguyên bản gốc tiếp nhận, chưa xác lập Candidate giao dịch.

| Unit | I occurrence · Source Original | P occurrence · Source Original | Candidate members · loại · scope |
|---|---|---|---|
| S1 | I/2 · G-I-0417 | P/5 · G-P-0151 | {CI2, CP5} · cặp · I |
| S2 | I/5 · G-I-0881 | P/9 · G-P-0590 | {CI5, CP9} · cặp · I |
| S3 | I/7 · G-I-0609 | P/2 · G-P-0831 | {CI7, CP2} · cặp · I |
| S4 | I/9 · G-I-0507 | P/6 · G-P-0623 | {CI9, CP6} · cặp · I |
| F1 | I/3 · G-I-0159 | P/8 · G-P-0226 | {CI3, CP8} · cặp · I |
| F2 | I/8 · G-I-0223 | P/7 · G-P-0862 | {CI8, CP7} · cặp · I |
| X1 | I/4 · G-I-0672 | P/3 · G-P-0562 | {CI4, CP3} · cặp · I |
| U1 | I/6 · G-I-0934 | P/4 · G-P-0933 | {CI6, CP4} · cặp · I |
| Q1 | I/10 · G-I-0311 | — | ∅ · đối tượng phạm vi riêng · Q |
| O1 | — | P/10 · G-P-0171 | ∅ · đối tượng phạm vi riêng · O |

| Unit | Matching | Duplicate | Source Status tại T | Amount | Fees | Timing | DT-D và Outcome · basis |
|---|---|---|---|---|---|---|---|
| S1 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/gross, Δ=0 | ngoài cầu nối | 0 s trong | 06 · RECONCILED, trực tiếp |
| S2 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/gross, Δ=0 | ngoài cầu nối | 0 s trong | 06 · RECONCILED, trực tiếp |
| S3 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/gross, Δ=0 | ngoài cầu nối | 0 s trong | 06 · RECONCILED, trực tiếp |
| S4 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/gross, Δ=0 | ngoài cầu nối | 0 s trong | 06 · RECONCILED, trực tiếp |
| F1 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/net, Δ ngoài miền | F=1000, J=0, expected net=99000, r=0 | 0 s trong | 05 · EXPLAINED, đủ cầu nối |
| F2 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/net, Δ ngoài miền | F=1000, J=0, expected net=99000, r=0 | 0 s trong | 05 · EXPLAINED, đủ cầu nối |
| X1 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/FAILED, B xác nhận | gross/gross, Δ=+5 | ngoài cầu nối | +172801 s ngoài | 03 · EXCEPTION, status/tiền/giờ độc lập |
| U1 | cặp 1:1, H | đã rà L/X, hai gốc riêng theo phía | SUCCESS/SUCCESS | gross/net, Δ ngoài miền | thiếu F và xác nhận J, expected net và r chưa biết | 0 s trong | 04 · INCONCLUSIVE, hồ sơ cầu nối thiếu |
| Q1 | scope còn mở, không lập cặp | chưa áp dụng ở cấp giao dịch | NA (I raw paid) | lỗi I/10.amount; Δ NA | NA | NA | 01 · INCONCLUSIVE, chưa rõ bản chất đối tượng |
| O1 | đã xác nhận tổng lô | NA | NA (P raw settled) | 300000 tổng lô; Δ NA | NA | NA | 02 · OUT_OF_SCOPE, chứng từ tổng lô |

Ở mỗi cặp S, amount I/P = 100000/100000 VND. Mỗi F = 100000/99000, X1 = 100005/100000, U1 = 100000/99500. Với X1, so mốc P 06/12 10:00:01 với I 04/12 10:00:00 cùng +07 cho 2 × 86400 + 1 s. M và phiếu mốc của hai bên chứng minh so được cả tiền và giờ độc lập với B. Với U1, khoảng chênh 500 giữa hai cơ sở chỉ là quan sát. Với Q1/O1, không tạo reason phía thiếu. Mỗi ô của sáu cột giữa là một đánh giá riêng (FLD-D-002/FM-D-04). Dấu NA là ngoài miền ở grain đó.

### Exception List và vị trí phát sinh

Confirmed Exceptions = {X1}. Review Population = {X1,U1,Q1}. Năm khóa vị trí dưới cùng thuộc SC-00/v1. Các locator phiếu/raw ở một dòng là căn cứ của **một** vị trí. Không có đơn vị thuộc hai scope I/Q/O cùng lúc.

| Unit · mã · vị trí | Vai trò · mức | Locator và câu hỏi cho người rà |
|---|---|---|
| X1 · S_DIFF · check-status | primary, xác nhận bằng B | I/4.status, P/3.status; EV-030/s.4, EV-031/s.3, EV-032/b.1. Hai chủ nguồn rà vì sao ghi trái nghĩa cho cùng sự kiện. |
| X1 · A_DIFF · check-amount | additional, xác nhận | I/4.amount, P/3.amount; EV-020/m.4, EV-021/m.3. Rà 5 VND trên cùng gross. |
| X1 · T_OUT · check-time | additional, xác nhận | I/4.transaction_time, P/3.transaction_time; EV-022/t.4, EV-023/t.3. Rà 1 giây vượt cửa sổ. |
| U1 · F_MISSING · EV-081/r.1 | primary, thiếu chứng cứ | I/6, P/4, EV-020/m.6, EV-021/m.4. Chủ P bổ sung phí và xác nhận J; cùng một mục rà cho hai yêu cầu trong fixture. |
| Q1 · A_VALUE · I/10.amount | primary, lỗi literal được quan sát; scope mở | I/10.amount=10O000, EV-013/g.10 và EV-070/tiếp. Chủ I làm rõ giá trị và bản chất dòng. |

Theo thứ tự S_DIFF, A_DIFF, T_OUT, F_MISSING, A_VALUE. P đếm unit có primary c; A đếm unit có c ở bất kỳ vai trò; V đếm bộ phân biệt (unit,c,vị trí). Các mã còn lại không xuất hiện.

| Quần thể | P(c) | A(c) | V(c) | ΣP/ΣA/ΣV · unit thiếu primary |
|---|---|---|---|---|
| Confirmed | 1,0,0,0,0 | 1,1,1,0,0 | 1,1,1,0,0 | 1/3/3 · 0 |
| Review | 1,0,0,1,1 | 1,1,1,1,1 | 1,1,1,1,1 | 3/5/5 · 0 |

### Source Traceability

Sổ raw có hai header riêng. Tập đã gán = I/2–9 ∪ P/2–9 (16), tập chưa gán = {I/10,P/10} (2), giao rỗng, hợp có đủ 18 vị trí. Vùng chưa tách rỗng ở SC-00. Hai occurrence chưa gán Candidate dẫn riêng về Q1/O1 trong Ω; owner lần lượt chủ I với EV-070 (mở phân loại và số tiền) và chủ P với EV-071 (tổng lô, báo riêng). Nhánh chưa gán tự nó không sinh outcome. Bảng membership cho phép đọc từ từng raw lên unit hoặc đảo từ unit qua từng Candidate, gốc và lần nhận. Tại SC-00 mỗi cặp được ghi đúng một lần, không có phía thiếu của một giao dịch đã chứng minh.

| Điểm xuất phát | Đường đi xuôi đến trường đầu ra | Đường kiểm ngược |
|---|---|---|
| Header, biên nhận EV-010/011, scope/C/T | Bản xuất → sổ raw, coverage nguồn, toàn bộ snapshot | Summary → scope/version/T → hai biên nhận và digest ở manifest; thiếu bản P xem SC-15b. |
| reference, transaction_id từng dòng; EV-012, 013/014 g.n/l.n, 015/016 x.n | Hệ mã + gốc + từng lần nhận + X → Candidate → membership → Matching/Duplicate → Results, Summary đếm unit và ghi nhận | Chọn unit từ bảng trên, mỗi phía về record đúng số và g.n/l.n/x.n của phía đó. Với tổng nghiệp vụ KPI-08 xác nhận thêm loại bản ghi và cơ sở qua M. |
| amount, currency, EV-020/021 m.n và EV-040–043 | Cơ sở → Δ hoặc cầu nối → Results, Exception List khi có dấu hiệu, contribution tiền, Fee, J, r | F1 → P/8, IT-027, EV-040/042; F2 → P/7, IT-084, EV-041/043. U1 → I/6,P/4, EV-081, giữ số thiếu. |
| status, EV-030/031 s.n, EV-032/b.1 | Nghĩa đúng nguồn/T → đánh giá trạng thái → Results/Exception → mã, vị trí và KPI-07 | S_DIFF của X1 về check-status và đúng hai raw; ngược lại P/3 còn ảnh hưởng Δ và Δt bởi các phiếu M/mốc khác. |
| transaction_time, EV-022/023 t.n | So cùng sự kiện → Timing → Δt, cửa sổ, KPI-12/13, vị trí nếu ngoài ngưỡng | Từ từng member Timing theo bảng unit về hai mốc có offset và hai phiếu. |
| EV-070, EV-071, EV-081; I/10.amount | Unit scope riêng hoặc mục rà → Results/Exception/Traceability và phần loại khỏi miền ở Summary | Mọi số Q/O, thiếu chứng từ và V(c) đều truy được đến đúng vị trí trong hai bảng trên. Header/vùng lỗi có đường truy nguồn độc lập với Candidate. |

Thứ tự kiểm hai chiều: tập raw/vùng → danh tính gốc và tính nguyên vẹn → thành viên theo phía → unit/version → đánh giá, khoản và vị trí → contribution cụ thể → tổng cùng scope. Dùng FM-A-28, FM-D-03–12, FM-E-01–17. SC-01a thiếu một phía sau rà, SC-15b thiếu cả nguồn, SC-18e có vùng chưa xác định record; SC-05/09/12b giữ quan hệ với bản cũ. Ba tình huống đầu có bằng chứng khác nhau.

### Business Summary — sổ contribution và phép tính tay

Viết S={S1,S2,S3,S4}, F={F1,F2}, X={X1}, Uᵢ={U1}, Q={Q1}, O={O1}, I=S∪F∪X∪Uᵢ và Ω=I∪Q∪O. Tất cả ở A-12/C/v1. L=I gồm tám cặp. D=S∪X là năm cặp trực tiếp; N=F∪Uᵢ là ba cặp cần cầu nối. Nguồn đủ 2/2 tại T cho scope này. Mỗi ô “ngoài” chỉ loại khỏi **đại lượng đó**. Tỷ lệ giữ tử/mẫu gốc, không có mẫu thì chưa xác định. Tập áp dụng rỗng và tập có thành viên nhưng thiếu toàn bộ phải trình riêng.

| Chỉ tiêu · grain | Thành viên/tử/mẫu, phép tính tay và kết quả | Độ đủ và điều kiện công bố | BR · Decision · DT |
|---|---|---|---|
| KPI-01 · unit | Ω=10; I/Q/O=8/1/1; S/F/X/Uᵢ/Uq/O=4/2/1/1/1/1. 8 cặp, 0 nhóm, 0 giao dịch đơn lẻ, 2 đối tượng scope riêng. | Phân loại snapshot 10/10, giữ riêng Q. | E-01 · 007/010 · 01–06 |
| KPI-02 · unit trong I | A bổ sung = S/I = 4/8 = 50%. | I đủ 8, ngoài Q,O. | E-02 · 007 · 06/tập I |
| KPI-03 · unit trong I | B chính = (S+F)/I = 6/8 = 75%. | 8/8, cần hai biên nhận. | E-02 · 007 · 05/06/tập I |
| KPI-04 · unit đã xác định | C chỉ so sánh = (S+F)/(S+F+X) = 6/7 ≈ 85,71%. | 7/7; U1,Q1,O1 ngoài mẫu. | E-02 · 007 · 03/05/06 |
| KPI-05 · unit trong I | X/I = 1/8 = 12,5%, chính. | I đủ 8; ba dấu hiệu của X1 chỉ có một unit. | E-02/03 · 007/010 · 03 |
| KPI-06 · unit | Uᵢ/I = 1/8 = 12,5%, chính; (Uᵢ+Q)/Ω = 2/10 = 20%, bổ sung. Một Q chưa rõ phạm vi. | 8/8 và 10/10. B + X/I + Uᵢ/I = (6+1+1)/8. | E-01/02 · 007 · 01/04 |
| KPI-07 · unit/mã/vị trí | Hai quần thể và 6 vector ở bảng Exception List. Hợp các nhóm lần lượt 1 và 3 unit. | Đủ primary 1/1 và 3/3; không cộng số lượt để suy số unit. | E-03/D-04 · 007/010 · 01/03/04 |
| KPI-08 · ghi nhận mỗi nguồn/cơ sở | Quan sát I gross = I/2–9 = 7×100000+100005 = 800005 VND. P gross = P/{2,3,5,6,9} = 5×100000 = 500000. P net = P/{4,7,8} = 99500+99000+99000 = 297500. | Sổ nghiệp vụ đã xác minh có riêng cùng các tập I/2–9, P/{2,3,5,6,9}, P/{4,7,8} và cùng ba tổng, lần lượt đủ 8/8,5/5,3/3 nhờ G/L, X, M. I/10 raw lỗi chưa phân loại; P/10 quan sát tổng lô 300000 VND riêng ngoài tổng giao dịch. | E-04/B-01 · 007 · theo member |
| KPI-09 · cặp trực tiếp | Trên D: Δ=I−P lần lượt 0,0,0,0,+5. ΣΔ=+5 VND, Σabs(Δ)=5 VND. | Đủ D, thiếu ∅, ngoài N∪Q∪O → 5/0/5; coverage 5/5. | E-04/B-01 · 004/007 · 03/06 |
| KPI-10 · khoản từng giao dịch | EV-040 và EV-041: IT-027 + IT-084 = 1000+1000 = 2000 VND. EV-042 và EV-043: J xác nhận 0+0 = 0 VND; số khoản J phát sinh được xác nhận bằng 0 ở hai giao dịch. | Phần chứng minh F; U1 thiếu F, chưa xác nhận J; 7 ngoài. Fee và J từng chỉ tiêu 2/3 **cặp**, số khoản thiếu chưa biết. | E-04/B · 004/007 · 04/05 |
| KPI-11 · cặp cầu nối | F1,F2 mỗi r=100000−1000+0−99000=0; Σr=0 và Σabs(r)=0 VND phần đủ. FULLY_EXPLAINED 2, INSUFFICIENT_EVIDENCE 1 (U1), hai mức giải thích khác 0. | Đủ F, thiếu U1, ngoài D∪Q∪O → 2/1/7; coverage 2/3. | E-04/B · 004/007 · 04/05 |
| KPI-12 · cặp có mốc so được | S,F,U1 mỗi Δt=0; X1=+172801. Trong/ngoài cửa sổ/thiếu = 7/1/0. H=8. ΣΔt=Σabs(Δt)=172801 s; mỗi trung bình=172801/8=21600,125 s; max abs=172801 s. | Đủ L, thiếu ∅, ngoài miền Q,O. Coverage 8/8; H>0 cho hai TB và max. | E-05/C · 005/007 · 03–06 |
| KPI-13 · grain riêng của từng tỷ lệ | Δ: D/D=5/5. Fee, J, r: F/N=2/3 mỗi chỉ tiêu. Timing: L/L=8/8. Biên nhận: I và P trên hai nguồn dự kiến=2/2. | 100%, ≈66,67%, 100%, 100% tương ứng; giữ tập thiếu/ngoài ở từng dòng 08–12. Hoãn số toàn kỳ nếu thiếu nguồn. | E-06/07 · 007 · theo member |

### Oracle từng biến thể

A Matching = 01–02; B Duplicate/Version = 03–05; C Amount/Fee = 06–09; D Timing/Status = 10–12; E Reason/Lineage = 13–14; F Scope/KPI = 15–17; G Raw Integrity = 18–19. Có 53 nhánh theo catalog ban đầu và SC-02e theo F14a. Các view dùng scope/version riêng, không cộng ngang các scenario. Dữ kiện thiếu trong cột cuối phải giữ mở đúng phạm vi. “Đủ” chỉ chứng từ áp dụng cho câu hỏi của ca. Phép tiêm lỗi vào output chỉ thực hiện sau khi khóa actual.

| Scenario | Đối chứng | Expected / giới hạn kết luận | Chứng cứ thiếu hoặc lỗi chủ đích |
|---|---|---|---|
| SC-01a | F08 | I/2 đơn lẻ, U theo 04, M_NO_P; phép so cặp NA, nguồn P đã nhận. | Chưa có dòng P đối ứng; có biên nhận P. |
| SC-01b | A13 | Chỉ I/2–P/2 cùng 0012. P/3 có 12 riêng, M_NO_I sau rà. | P/3 không có I mang mã 12. |
| SC-02a | A16, F14b | Hai dòng cùng 0012, hai unit đơn, U/M_KEY mỗi unit. Không lập cặp. | H bị rút. |
| SC-02b | F09 | Một nhóm 1:2, U/M_MULTI; so cấp cặp NA, mỗi Candidate chỉ xuất hiện trong một unit. | Thiếu căn cứ phân bổ hai P. |
| SC-02c | F09 | Một nhóm 2:1, U/M_MULTI; so cấp cặp NA, mỗi Candidate chỉ xuất hiện trong một unit. | Thiếu căn cứ phân bổ hai I. |
| SC-02d | F09 | Một nhóm 2:2, U/M_MULTI; so cấp cặp NA, mỗi Candidate chỉ xuất hiện trong một unit. | Thiếu căn cứ phân bổ hai I và hai P. |
| SC-02e | F14a | Một ghi nhận I thiếu reference → U/M_REF (DT-D-04), không điền mã. | I/2.reference_id rỗng; H vẫn có. |
| SC-03a | F10 | Hai occurrence I, một Candidate I và một Candidate P; một cặp S; giữ hai locator. | Đủ L, nguyên vẹn và X. |
| SC-03b | F11, D62 | Một nhóm 1:2, U. Primary M_MULTI, thêm DUP_CHANGED; giữ cả hai giá trị, hoãn tổng đại diện. | Thiếu bản đại diện được phân xử; raw khác nhau. |
| SC-04a | F12, D20 | Một nhóm 2:1, DT-D-03 X. Primary M_MULTI; additional DUP_TRUE và E_CONFLICT. Basis là X xác nhận ghi thừa; so cấp cặp NA. Không chọn đại diện. | Hai lời S-I còn tranh chấp; X xác nhận ghi thừa độc lập. |
| SC-04b | F13 | Hai Candidate I còn nguyên, một nhóm 2:1, U/M_MULTI; không có DUP_TRUE. | Thiếu phân bổ P về một trong hai sự kiện. |
| SC-05 | F19, D60.a/b | t0: I1+2P, nhóm U/M_MULTI, B=0/1. t1: một Candidate P chứa P/2,P/3, cặp S, B=1/1. Đọc lại t0 vẫn ba Candidate, một unit. | t0 thiếu L/X; t1 có chứng nhận đúng gốc và đủ sáu ô. |
| SC-06 | F03 | Hai cặp X/A_DIFF. Δ=+1 và −1 VND; ΣΔ=0, Σabs(Δ)=2. | Đủ, hai sai lệch độc lập. |
| SC-07a | F15, E50 | Δ thiếu trong miền chưa chứng minh, U/A_BASIS; E50 đủ/thiếu/ngoài=0/1/0, ΣΔ chưa xác định. | Thiếu M về cơ sở gross/net. |
| SC-07b | F15 | Δ ngoài miền; r thiếu, U/F_MISSING. Không suy Fee=500. | Thiếu F và J của 0397. |
| SC-07c | E28a | Δ trực tiếp VND ngoài miền cho cặp này. Không cộng hai currency hoặc diễn giải tổng trống bằng 0 VND. U/A_BASIS, DT-D-04 khi chưa có mô hình so được. | Chưa có cơ sở so chung hai currency. |
| SC-08a | B21 | Một khoản, hai phiếu, Fee=5000; 500000−5000+0−495000=0, FULLY_EXPLAINED. | Đủ hai phiếu cho cùng khoản, J0 đủ. |
| SC-08b | B26 | Hai giả thiết r=0/2000; r chưa xác nhận. U/E_CONFLICT nếu các chiều khác sạch. | Thiếu phân xử F, không thiếu J0. |
| SC-08c | F06, D28 | Fee/r mở. +172801 giây độc lập cho X, basis Timing, primary E_CONFLICT, additional T_OUT. | Thiếu phân xử F; mốc độc lập đầy đủ. |
| SC-08d | 003D theo DQ-03/07, DEC-004 | Fee 1000 đủ; hai r giả thiết +200/−200. J đại diện và r chưa xác định. U/E_CONFLICT khi các chiều khác sạch. | Thiếu phân xử hai lời về cùng JT-201. |
| SC-09 | F07, D41 | t0 X/A_DIFF, Δ=+1. t1 U/E_CONFLICT, Δ chưa xác định. Đọc lại t0 vẫn +1. | t1 thiếu phân xử hai nghĩa M cho cùng P/2. |
| SC-10a | C05/C06/C07/C25, F04 | +172800 trong; S, cả hai mốc đủ. | Đủ hai mốc. |
| SC-10b | C05/C06/C07/C25, F04 | +172801 ngoài; X/T_OUT, cả hai mốc đủ. | Đủ hai mốc. |
| SC-10c | C05/C06/C07/C25, F04 | −172800 trong; S, cả hai mốc đủ. | Đủ hai mốc. |
| SC-10d | C05/C06/C07/C25, F04 | −172801 ngoài; X/T_OUT, cả hai mốc đủ. | Đủ hai mốc. |
| SC-11a | C09/C17/C13/C14, F18 | Thiếu zone: giữ raw, Δt thiếu, ngoài H; U/T_DATA nếu còn lại sạch. | Thiếu offset và quy ước zone. |
| SC-11b | C09/C17/C13/C14, F18 | Thiếu giờ: giữ raw, Δt thiếu, ngoài H; U/T_DATA nếu còn lại sạch. | Thiếu giờ/precision giây. |
| SC-11c | C09/C17/C13/C14, F18 | Ngày lịch sai: giữ raw, Δt thiếu, ngoài H; U/T_DATA nếu còn lại sạch. | Ngày 30/02 không tồn tại, chưa có đính chính. |
| SC-11d | C09/C17/C13/C14, F18 | Khác sự kiện của mốc: giữ raw, Δt thiếu, ngoài H; U/T_DATA nếu còn lại sạch. | Thiếu hai mốc cùng sự kiện. |
| SC-11e | C09/C17/C13/C14, F18 | Δt=+2 s; S trong C=12, ngày I tháng 11. | Đủ phiếu C và hai mốc. |
| SC-12a | D51 | I SUCCESS, P UNKNOWN, U/S_UNKNOWN. | Thiếu S-P đúng sự kiện tại T. |
| SC-12b | D59.a/b | t0 X/S_DIFF, t1 S; lần lại t0 vẫn PENDING, giữ hai bản P và B cũ. | Không thiếu ở T tương ứng; S-P v2 và B t0 có hạn riêng. |
| SC-12c | D56.PS, F16/D44/D45/D61 | X/S_DIFF. Các chiều tiền và giờ sạch. | Đủ B và hai nghĩa. |
| SC-12d | D56.PS, F16/D44/D45/D61 | X/S_NONFINAL. Các chiều tiền và giờ sạch. | Đủ nghĩa cuối cùng hai phía. |
| SC-12e | D56.PS, F16/D44/D45/D61 | U/S_NONFINAL. Các chiều tiền và giờ sạch. | Chưa có trạng thái cuối cùng tại T. |
| SC-12f | D56.PS, F16/D44/D45/D61 | U/MODEL_GAP theo DT-D-01. Các chiều tiền và giờ sạch. | Thiếu chính sách/B theo D61. |
| SC-13 | D57, F20 | Một nhóm U, primary M_MULTI, additional A_VALUE. P/2←base P/7 và P/3←base P/8. A_VALUE P/A/V=0/1/2; đảo thứ tự đọc vẫn cùng hai locator. | Hai giá trị P không hợp lệ và thiếu phân bổ. |
| SC-14a | E49 | Theo E49, Confirmed 1 unit/1 primary/0 thiếu/ΣA=3. Review 3/2/1/4. q không mã hợp lệ; u/7 lặp vẫn V(F_MISSING)=1. | q thiếu lời phân loại, không còn lỗi tiền; u thiếu F/J. |
| SC-14b | E51 | Trên chi tiết x,u,q: năm quan hệ mã–unit, u có F_MISSING và T_DATA. Mutation output làm khuyết primary x,u: thiếu 3 trước phân xử, còn 1 do q sau phục hồi. Không thêm reason cho q. | Như 14a, u thiếu thêm mốc P. Lỗi primary ở output riêng. |
| SC-15a | E11, F23 | Ω=0; B=0/0 chưa xác định. | Đủ hai phiếu xác nhận trống. |
| SC-15b | E43, F23 | 1/2 nguồn; chỉ công bố phần đã nhận, B toàn kỳ chưa đủ căn cứ. | Thiếu toàn bộ bản P. |
| SC-16a | F24/E44 | Hợp {S1,X1,U1}, B=1/3. | Đủ bằng chứng giao giữa hai scope. |
| SC-16b | F24/E44 | Để hai báo cáo riêng, B hợp chưa xác định. | Thiếu căn cứ nhận diện phần giao. |
| SC-16c | F24/E44 | Giữ hai báo cáo riêng do khác version/chi tiết dù cùng ID thành viên. | Thiếu hòa giải hai version. |
| SC-17a | E37 | Ba lớp S/X/U, mỗi lớp 1/3. Tổng phân số 100%; 33,33% × 3 hiển thị cộng 99,99%. | Đủ tập; chênh tổng hiển thị do làm tròn. |
| SC-17b | 003D theo E37 | 3,125% chính xác; giữ 1/32, chặn giá trị hiển thị tại điểm giữa (OQ-F-09). | OQ-F-09 chưa chốt điểm giữa. |
| SC-18a | 003C V05–V07 | Thiếu currency, dừng diễn giải cột/bản ảnh hưởng. | Thiếu header currency. |
| SC-18b | 003C V05–V07 | amount lặp, currency thiếu, giữ raw. | Tên amount lặp, thiếu currency. |
| SC-18c | 003C V05–V07 | Dòng lỗi 5 ô tại I/2, giữ locator. | Thiếu một ô. |
| SC-18d | 003C V05–V07 | Dòng lỗi 7 ô tại I/2, giữ locator. | Thừa một ô. |
| SC-18e | 003C V05–V07 | Vùng I từ đầu dòng vật lý 2 đến EOF. Chưa xác định số occurrence bên trong. | Thiếu quote đóng. |
| SC-19a | 003C V44, FM-A-28/31 | Sổ U={I/2}, G={P/2}. Một unit đơn phía P trong Ω quan sát. Bảng riêng bên dưới nêu sáu chiều, trạng thái phạm vi và điều kiện công bố. | Chủ I chưa ký phân bổ lô; chưa có phiếu nhận diện đối tượng phạm vi riêng ở I/2. |
| SC-19b | 003C V39 | Chép locator P/3 thành P/2 trên sổ output: mất base P/8, lặp base P/7 dù tổng dòng bằng nhau. | Hai literal tiền lỗi; mất locator chỉ ở output bị tiêm lỗi. |
| SC-19c | 003C V44/V45 | Sổ output bị chèn P/2 (base P/7) vào cả G và U, bỏ vùng lỗi. Phát hiện phần giao P/2 và phần thiếu vùng P dòng 4→EOF. | Vùng P chưa đóng quote; mất vùng và trùng membership chỉ ở output bị tiêm lỗi. |

**Chi tiết tái lập các phép thử độc lập với việc diễn giải raw.** Phần này chỉ dành cho người giữ oracle. Chốt bản raw và expected sạch của scenario trước khi tiêm lỗi lên bản sao output. C = Confirmed, R = Review.

| Ca | Đối tượng, thao tác sau khi đã có chi tiết | Oracle phát hiện |
|---|---|---|
| SC-14a/b | Trên 14a, x có ba mã, u có một mã ở u/7 dù trỏ hai lần, q thiếu phân loại và không có mã. Trên 14b u có thêm T_DATA ở u/8; x và u đều có primary hợp lệ trên bản sạch. Trên bản lỗi xóa **chỉ** primary x và u, giữ nguyên mọi relation mã/vị trí. | 14b sạch: C có (unit,ΣP,thiếu primary,ΣA)=(1,1,0,3); R=(3,2,1,5). Bản lỗi: C=(1,0,1,3), R=(3,0,3,5). Sau đối chiếu theo DEC-010 khôi phục x:S_DIFF và u:F_MISSING (ASCII trước T_DATA cùng bậc), q vẫn mở. |
| SC-17a/b | 17a trình ba phân số 1/3 trong scope riêng. 17b chỉ truyền tử=1, mẫu=32 vào phép thử presentation tại bước này. | 17a ba dòng 33,33%, cơ sở chính xác 1. 17b tỷ lệ đúng 3,125%; chỉ giá trị hiển thị điểm giữa chờ PO. |
| SC-19b | Từ danh mục occurrence của SC-13 cùng projection, thay đúng một locator P/3 bằng P/2 trên bản sao output. | So multiset, phát hiện P/2 ×2, P/3 ×0. Đếm số dòng đơn thuần bỏ sót lỗi. |
| SC-19c | Bắt đầu từ ledger có I/2,P/2,P/3 đã gán và vùng riêng sau P/3. Chèn thêm P/2 vào nhánh chưa gán và bỏ entry vùng. | Phần giao có P/2, phần thiếu là P dòng vật lý 4, byte [172,175); kiểm cả vị trí và vùng chưa thể xác định số record. |

**SC-19a · bản chốt A-12/SC-19a/v1.** Bản kê I đã rà các mục được ký phân bổ, I/2 chỉ có biên nhận giữ chờ xác minh lô. Bản kê P xác nhận P/2 là giao dịch chi tiết trong scope. Hai raw cùng mã 0012; H chứng minh cùng hệ mã và L/G xác minh nguồn cùng tính nguyên vẹn, cả hai chưa cấp tư cách phân bổ I/2. Phiếu hold là của chính dòng đang rà. Mục X, tư cách giao dịch, cơ sở tiền, mô hình, chiều, nghĩa status và loại mốc của I/2 đã rút. P giữ các mục X/M/S/mốc có hiệu lực.

| Đối tượng kiểm | Expected của riêng SC-19a |
|---|---|
| Sổ raw / DQ | Hai header lưu tại I/1 và P/1. R={I/2,P/2}; đã gán G={P/2}; chưa gán U={I/2}; G∩U=∅, G∪U=R, không có vùng chưa tách. I/2 về G-I-0417 và phiếu hold; chủ I chịu trách nhiệm đối chiếu lô, BA rà việc quy thuộc ở version sau. FM-A-31 giữ lý do, owner, locator, giới hạn và điều kiện gán lại. Kiểm kê/lineage đủ cho 2/2 vị trí; vấn đề quy thuộc I/2 còn mở. |
| Candidate, unit, scope | P/2 → G-P-0151 → CP2. Tập Candidate={CP2}; unit duy nhất UP={CP2}, loại đơn lẻ phía P, thuộc I. FM-A-28: hợp các thành viên là {CP2}, không có cạnh nối đến I/2. Ω quan sát={UP}; I={UP}, Q=O=∅. I/2 chưa có chứng từ nhận diện một đối tượng phạm vi riêng như EV-070/071 trong W; chưa tạo unit, outcome hay reason cho I/2. |
| Results / Exception | UP có Matching thiếu phía I **trong tập được ký phân bổ đã rà tại T** (biên nhận I.rc); Duplicate theo X của P, chưa có chứng cứ ghi thừa; status P là SUCCESS, thiếu phía để so cặp; amount P gross 100000 VND, Δ, cầu nối và Timing cấp cặp ngoài miền. DT-D-04 → INCONCLUSIVE; primary M_NO_I tại mục rà Matching của UP, không có additional. Confirmed Exceptions=∅, Review Population={UP}. Câu hỏi cho chủ I là kiểm lại phân bổ của I/2; chưa kết luận giao dịch thực thiếu ở toàn bộ hệ I. |
| Summary / công bố | Nhận file 2/2; gán Candidate 1/2 occurrence là số kiểm kê. Trên phần đã xác minh P gross quan sát và đủ tư cách 100000 VND; ghi riêng literal I/2.amount=100000, chưa vào tổng I gross nghiệp vụ. Không có cặp đủ điều kiện; mẫu coverage Δ, Fee/J/r và Timing bằng 0 nên tỷ lệ chưa xác định. Trên tập unit đang đánh giá, Nᵢ=1, Uᵢ=1, B=0/1, Uᵢ/I=1/1. Ghi “phần đã rà tại T”; hoãn công bố độ đủ nghiệp vụ và KPI toàn kỳ phụ thuộc phân bổ I/2. |
| Điều kiện xét lại | Khi chủ I cấp chứng từ phân bổ hoặc phân loại, lập snapshot kế tiếp theo quy trình. Lần đọc lại v1 vẫn cho sổ trên. BR-A-02, DEC-006/010, FM-A-28/31 và FM-E-01/04 phân biệt thiếu đối tác trong phạm vi đã rà, thiếu cả nguồn và thiếu tư cách đánh giá. |

**Byte locator thực đo.** Tính trên chính bản dẫn xuất, offsets thập phân từ 0, biên phải mở. Các lỗi 18a/b ở header (phần sau header còn định vị vật lý), 18c/d ở record logic 2 (biên record còn nguyên), 18e và 19c không xác lập số record trong vùng chưa đóng.

| Scenario / phía | Dải byte thay trong view trước | Dải byte mới | Vị trí ảnh hưởng trong bản sau |
|---|---|---|---|
| SC-18a I | [34,43) | [34,34) | header dòng 1 [0,59); dòng 2 [59,113) |
| SC-18b I | [35,43) | [35,41) | header dòng 1 [0,66); dòng 2 [66,120) |
| SC-18c I | [86,90) | [86,86) | dòng 2 [68,118), 5 ô |
| SC-18d I | [121,121) | [121,123) | dòng 2 [68,124), 7 ô |
| SC-18e I | [68,68) | [68,69) | vùng [68,123), dòng vật lý 2 đến EOF |
| SC-19c P | [172,172) | [172,175) | vùng [172,175), sau hai data record có biên đã biết |

**Đối chứng walkthrough.** F02 là giao dịch riêng của Phase 2 có phí 2000 và J=+500 theo chứng từ của F02. B21 kiểm hai phiếu của cùng một khoản; SC-08a giữ đúng grain khoản. Không mang khoản của hai fixture vào W. F25/E40 cung cấp mốc aggregate. Bảng membership, từng khoản, từng vị trí và từng phiếu ở trên là điều kiện kiểm trước khi đối chiếu các mốc này ở 003E.
<!-- END ORACLE -->

## 7. AI Verification và Freeze Protocol

**TASK-003D — READY FOR RE-REVIEW.** ChatGPT Full Review đã yêu cầu minor rework. Bản này trình lại REV-003D-06–08. PO quyết định HUMAN UAT, D-AC và freeze sau bước review.

### Digest và thứ tự chốt

1. Đã đọc byte của hai CSV chuẩn trên đĩa, kiểm manifest. Sau khi ghi bốn phần input đã trích trực tiếp từ Markdown và đo digest **trước khi hoàn tất khối ORACLE**. Ghi oracle từ BR/DT/KPI và phép tính tay trên các member đã chỉ định. Đọc lại section và hai CSV sau khi bổ sung oracle.
2. Với từng tên khối, lấy byte ngay sau LF kết thúc dòng marker mở “BEGIN tên” đến trước byte đầu của dòng marker đóng “END tên”, gồm LF cuối body. Marker là HTML comment riêng trên dòng. Tất cả file dùng UTF-8 không BOM, LF, giữ byte nguyên văn. Thuật toán SHA-256 trên byte; kết quả hex thường. Lấy theo marker nguyên dòng, mỗi marker duy nhất.
3. **clean** là nối byte body MANIFEST → RAW → EVIDENCE → SCENARIOS, không chèn delimiter. **delivery** là nối toàn văn byte CSV I → CSV P → clean. Kích thước từng phần và digest riêng xác định biên. ORACLE tính độc lập. SHA-256 toàn văn Markdown tính từ byte đầu đến hết LF cuối và ghi **bên ngoài file** trong báo cáo trình PO.

| Phần | Byte | SHA-256 |
|---|---:|---|
| MANIFEST | 1373 | `bb8ee34b80191fecf0091fcbafbfa88338536e57b54149eb11a4f279094f677a` |
| RAW | 717 | `448cb415d5191e48ba46ae697c33e93e5114533e9ce41987f38982a6b0c26ecf` |
| EVIDENCE | 6222 | `8fd6e9246eea72f94f64bb0b09832f4f4684427de677802c787abb1af4a6b0c5` |
| SCENARIOS | 37812 | `f76717c392ccf715befbbf0214a2ed29c732b9dc68e7752f38bc8fbfebcd9f8f` |
| clean | 46124 | `8f4d67a8a781279112228c7b471afa336ea96233c2bb4a7bf63df7a0eb540ab3` |
| delivery | 47259 | `118ea8c19475c59a916368cfecb986d2c0e6afe82adcfe10d54115928a3ab060` |
| ORACLE | 28519 | `157ade3fef2881770d0120a0606dfd5a832b049404edef61b1cb50baff85b8a2` |

Đối chứng tái lập projection: SHA-256 `f852fef68311362716d0f210016caafe691ccd3de872faa7241766118612529b` của chỉ mục digest raw 54 view. Để tái tạo, lập object JSON scenario → version (v1, thêm v2 ở SC-05/09/12b/16c) → mảng [SHA-256 I, SHA-256 P], dùng null khi không có bản. Sắp khóa từ điển ở mọi cấp, JSON UTF-8 không khoảng trắng hoặc LF cuối. Hash này đo byte raw dẫn xuất; thay đổi phiếu khi byte raw vẫn giống nhau được phát hiện bởi digest SCENARIOS/EVIDENCE.

Đối chiếu với bản trước rework: MANIFEST, RAW và EVIDENCE giữ nguyên byte. SCENARIOS đổi do bổ sung sổ disposition, làm rõ biên nhận SC-19a và bỏ dẫn chiếu tới oracle. Hai chuỗi ghép clean và delivery đổi theo. ORACLE chỉ đổi dòng catalog và phần giải thích của SC-19a. Khi hoàn nguyên riêng hai đoạn này **trong bộ nhớ** để đối chứng, digest ORACLE cũ tái lập đúng `4af4d9f97f664f128ea69f260d1f52e4855004a9925dc5641a16b0dd78bd2e6f`. Toàn bộ phần W của bốn đầu ra và các mốc 13 KPI giữ nguyên byte.

### Verification register

Các kết quả PASS dưới đây là AI Verification của **verification pack**. Mỗi số học bắt đầu từ danh sách hoặc giả thiết ghi trong oracle. Sổ kiểm không dùng một kết quả ghép do ứng dụng tạo để chứng minh chính kết quả đó.

| ID | Yêu cầu / đối tượng | Điều kiện và phép kiểm | Quan sát / evidence | Kết quả · giới hạn |
|---|---|---|---|---|
| DV-01 | D-AC và quyền | So nguyên văn checklist, phạm vi CHG-023, PLAN chi tiết và closure 024–026 | §1 ghi rõ chỗ dẫn chiếu, ba dependency DONE, 3/6 task và 0/7 Phase AC | PASS · đối chiếu quản trị |
| DV-02 | Hợp đồng nguồn | Đọc bytes, decode UTF-8, kiểm BOM, LF và parse CSV strict; serialize từng chuỗi phải trả lại cùng byte | I 556, P 579 byte; mỗi bản 1+9 record, 6 ô/record, hash tại §2. I/2=0012; I/7 và P/2 giữ hai khoảng trắng bao quanh 6204; I/10 giữ chữ O | PASS · 2 file synthetic |
| DV-03 | Manifest và locator | Kiểm đường dẫn, digest, đánh số header từ 1, literal ID riêng từng phía và độ phủ occurrence | 18/18 vị trí I/2–10 và P/2–10 xuất hiện đúng một lần trong bảng membership; ID nguồn khớp từng vị trí | PASS · SC-00 |
| DV-04 | Phiếu và hiệu lực | Đối tượng, phía, G và L riêng; rà từng mục M/mốc/S theo dải dòng, X, H, B và phiếu riêng theo khoản; kiểm quan hệ t0/t1 | 21 Evidence ID cơ sở, mỗi mục có phía và thời hiệu; F1/F2 hai khoản và hai lời xác nhận J0; B chỉ cho cùng sự kiện X1. U1 thiếu F và J; Q1 thiếu phân loại; P/10 có lời chủ P | PASS · chứng thực synthetic, chưa có chứng từ thực địa |
| DV-05 | Tách input | Trích bốn khối, rà nội dung và tìm token W/unit, reason, outcome, DT và KPI đích; kiểm hai CSV chỉ có sáu cột | Clean chỉ có source facts, hiệu lực, thao tác view và phiếu. Membership, oracle, output mutation, toán hạng presentation, kết quả và digest oracle nằm ngoài khối giao | PASS · người lập pack đã biết W |
| DV-06 | Results và lineage | Từ membership **đã chỉ định trong oracle**, đối chiếu raw ↔ Candidate ↔ unit, sáu chiều, gốc và branch; kiểm số thành viên trước số tổng | 16 raw gán + 2 raw chưa gán = 18, giao rỗng; 8 cặp + 2 unit phạm vi riêng; 10×6 ô đánh giá. Bốn đầu ra ở §6 | PASS · kiểm expected, chưa dựng actual độc lập |
| DV-07 | Exception và F20 | Đếm distinct unit, distinct (unit,mã) và distinct (unit,mã,vị trí) đúng quần thể | Confirmed ΣP/A/V = 1/3/3. Review = 3/5/5. SC-13 có hai vị trí thực P/2←P/7, P/3←P/8; A_VALUE P/A/V=0/1/2 | PASS · không đếm số phiếu làm số vị trí |
| DV-08 | KPI-01–07 | So phân hoạch W, mẫu số và vai trò DEC-007, so tập reason trước tỷ lệ | Ω=10, I/Q/O=8/1/1. A/B/C = 4/8,6/8,6/7. X/I=Uᵢ/I=1/8, U toàn tập 2/10; tổng phân số chính xác bằng 1 cho B, X/I, Uᵢ/I | PASS · 7 nhóm |
| DV-09 | KPI-08–11 | Đọc literal của member oracle, tính tiền nguyên VND qua hai sổ, kiểm hai khoản và hai xác nhận J riêng | 800005 / 500000 / 297500 theo miền; hai tổng Δ =5; Fee=2000, J=0, hai tổng r=0 trên phần đủ. Δ 5/5, cầu nối 2/3 | PASS · không suy số tiền/khoản của U1 |
| DV-10 | KPI-12–13 | Hiệu mốc có offset trên tám member, độ lớn theo cặp, chia phân số chính xác | 7 trong, 1 ngoài, 0 thiếu; hai tổng 172801 s, hai TB 21600,125 s, max 172801 s, Timing 8/8, nhận nguồn 2/2 | PASS · fixture giây, cùng T |
| DV-11 | Mọi scenario | Parse bảng SCENARIOS ngay trong file, kiểm từng literal trước khi thay, dựng lại từ cha hai lượt trong bộ nhớ; nối mỗi ID với oracle và mục thiếu tương ứng | 54 khóa hai lượt giống nhau; 53 ban đầu + F14a. Đối chiếu từng mục phiếu dạng văn bản. Đã kiểm ±172800/±172801, qua tháng +2, Δ ±1, hai trường hợp F/J tranh chấp và tử/mẫu presentation | PASS · replay raw và rà phiếu, chưa chạy engine theo 54 ca |
| DV-12 | Vùng byte, version, output lỗi | CSV strict + đếm ô/header; kiểm equality digest giữa hai snapshot; thử lỗi ledger sau khi chuẩn bị đối chứng | Bốn view v2, SC-05/09 cùng byte khác phiếu, SC-12b/16c khác byte P; vẫn tái lập v1. Header/chiều rộng sai định vị được; quote/tail dừng tại vùng đã chỉ. SC-19b bắt lặp và mất; SC-19c bắt giao và mất vùng | PASS · chỉ thử tính phân biệt của fixture |
| DV-13 | Baseline nghiệp vụ và handoff | So F12, F14, F20, E40/E49/E51, bốn walkthrough và từng yêu cầu §8 | SC-04a có primary M_MULTI và cả hai additional; SC-08d xác định dấu, item, hiệu lực; SC-14/17/19 tách mutation/presentation. 13 OQ mang owner và điều kiện địa phương | PASS · chưa nghiệm thu P3-AC |
| DV-14 | Toàn vẹn bản trình | Tính lại byte digest từng khối, oracle, digest hai CSV, kiểm liên kết tương đối, whitespace, merge marker, SHA bảy file cũ, tracked diff, HEAD và index | Bảng digest ở trên; báo cáo ngoài file ghi hash toàn văn cuối cùng và trạng thái Git; ba file tạo mới nằm đúng phạm vi | PASS · PO xác nhận đúng bản khi freeze |
| DV-15 | REV-003D-06 · trạng thái phiếu | Mở mục theo projection, áp 91 dòng ED với điều kiện của năm disposition. Dựng lại theo thứ tự snapshot ngược, so tập khóa, lời ký và hiệu lực theo version. | 54 ca, 58 snapshot tái lập. Hai lời cùng hiệu lực chỉ ở SC-04a, SC-08b/c/d và SC-09/v2. SC-03b giữ gốc chung, phân biệt nguyên vẹn, rút lời X độc lập. SC-07c chỉ thay currency phía I. SC-11a/b/d lần lượt rút zone, giới hạn precision ngày, thay loại mốc P. SC-05/09/12b/16c truy lại được v1. | PASS · sổ evidence của fixture synthetic |
| DV-16 | REV-003D-07 · SC-19a | Lần hai biên nhận, hold, L/G, H, M, X, các lời status và mốc. Đối chiếu sổ raw với FM-A-28/31 và phạm vi xuất số. | 2 locator, 1 đã gán, 1 chờ; một Candidate P, một unit trong Ω quan sát. Các tỷ lệ có mẫu cặp bằng 0 chưa xác định. M_NO_I chỉ áp cho UP trên tập đã ký phân bổ. | PASS · độ đủ nghiệp vụ toàn kỳ chờ chủ I xác nhận |
| DV-17 | REV-003D-08 · ranh giới giao sạch | Đọc độc lập bốn body, rà nhãn W, membership đích, outcome, reason, KPI đích và chỉ dẫn đến oracle. Tái lập sáu thao tác byte từ raw, so dải offset ngoài khối clean. | 4/4 body sạch; 6/6 dải byte đúng. 54 scenario, bốn bản v2 có cùng digest chỉ mục raw như trước rework. | PASS · kiểm isolation của gói giao, quyền đọc ở 003E phải được kiểm riêng |

### Cách giao input sạch cho 003E sau khi được cấp quyền

Người giữ oracle kiểm hash ba file theo biên bản PO, trích hai CSV cùng bốn body đúng thứ tự và đối chiếu **delivery**, rồi chỉ chuyển nội dung sạch sang workspace đọc giới hạn. Đính kèm **các đoạn quy tắc đã duyệt** cần cho người dựng actual: điều kiện H/L/X, grain và cardinality, hợp đồng source/field, công thức và miền KPI, thứ tự DT, quy tắc DQ/lineage/version. Reviewer rà các đoạn đó, loại các ví dụ W, E40/F25, bảng kết quả, đoạn walkthrough chứa đáp án và các chỉ dẫn trỏ đến pack đầy đủ. Trong workspace sạch đổi liên kết tài liệu thành bản trích được kiểm soát hoặc cung cấp manifest kèm mapping đường dẫn, giữ nguyên byte các body khi kiểm digest. Người làm actual chỉ nhận clean input cho SC-17b (không có giao dịch); phép thử presentation do người giữ oracle khởi tạo sau khi chốt actual.

Người xây actual làm trong ngữ cảnh không xem được pack nguyên bản, chat cũ, Git tree chứa oracle, báo cáo verification hoặc bảng expected. Người giữ oracle ghi ai được đọc gì, thời điểm và digest giao; giữ ngoại tuyến danh sách nguồn bị giữ lại. Chốt riêng version, membership, khoản, vị trí, bốn output và digest actual trước khi người giữ oracle mở đối chứng. Nếu quyền đọc rộng hoặc người dựng từng thấy W, phải ghi mức phơi lộ, nhờ người độc lập tính lại từ input, duyệt dấu vết, công bố hạn chế. Phiên hiện tại đã thấy W và yêu cầu PO chứa số đích. Việc cách ly người dựng actual và so output là công việc của 003E.

Nếu thay đổi sau freeze, giữ nguyên cả bộ đã chốt, mở version mới, ghi phần thay đổi, lý do, tiền nhiệm và quyết định PO, tính lại byte/digest và xác nhận lại expected trước lần so mới. Việc mở freeze không thực hiện bằng cách sửa oracle cho khớp actual.

## 8. D-AC, Open Questions và handoff 003E

| Điều kiện hoặc nguồn bàn giao | Bằng chứng đóng góp của 003D / bước còn lại |
|---|---|
| D-AC, REV-003D-01 | Câu chữ chính thức ở §1. Manifest + hai raw + toàn văn phiếu có phiên bản, scope, C/T, locator ở §2–5. Sổ dữ kiện thiếu và oracle ở §6. Digest trước actual ở §7. Đề nghị HUMAN UAT. |
| REV-003D-02/03 | §4 và §6: tiền, mốc, ngữ nghĩa, membership, khoản, năm vị trí W; F20 ở SC-13. |
| REV-003D-04/05 | 54 biến thể và giới hạn tách được ở §5–6; checkpoint input và protocol sạch ở §7. |
| REV-003D-06–08 | Sổ ED ở §5 và DV-15 kiểm kế thừa theo snapshot. Bảng SC-19a ở §6 và DV-16 đối chiếu nhánh chưa gán. DV-17 kiểm giao sạch cùng các digest hiện hành. Ba finding chờ Reviewer tái đánh giá. |
| CHG-024 / REV-P3-01 | Hai chủ nguồn, cardinality hai chiều, raw/vùng ↔ Candidate ↔ unit, tổ hợp grain unit × mã × vị trí tại T. Danh tính gốc tách tính nguyên vẹn. Đường dẫn tương đối. |
| CHG-025 / REV-003B-01–04 | Sổ raw và nhánh chưa gán; hai chiều tra từ raw/phiếu và output; kiểu literal/derived và nguồn xác nhận; từng miền KPI, tập đủ/thiếu/ngoài. |
| CHG-025 / REV-003B-05–07 | Sáu assessment riêng và vị trí/mã gộp đúng grain; membership loại unit và phía; vai trò KPI-02–06 và đủ sáu thành phần tổng/H/TB/max của KPI-12. |
| CHG-026 / REV-003C-01–04 | Kế thừa đúng C-AC; kiểm header, vùng lỗi, nhánh chưa gán; riêng DQ, đánh giá nghiệp vụ và kết quả AI; walkthrough qua SC-05/08/13/14/16/18/19, tách khoản B21/F02, version và quần thể E49/E51. |
| REV-P3-02/03/04 | Input được định danh trước oracle; so member/khoản/vị trí/version trước tổng; AI Verification, ChatGPT Reviewer, HUMAN UAT, task acceptance, phase closure có người quyết định và bằng chứng riêng. |
| P3-AC-02/03 | Raw, phiếu và expected để tra các field/mapping của 18 BDR và thử 11 DQ. Kế thừa bản 003B/C đã nghiệm thu; kết quả cấp phase chờ kiểm chung. |
| P3-AC-05/06 | Giao đầu vào, oracle bốn output và mốc W để so độc lập ở 003E; 13 OQ bên dưới chặn đúng phần bị ảnh hưởng. Chưa có actual tích hợp hoặc nghiệm thu phase. |

Baseline đối chiếu: 20 REQ, 26 BR, 18 BDR, 11 DQ, 79 cặp BR–BDR (77 trực tiếp và 2 gián tiếp), 16 MAP-D, 21 reason, 6 DT ID và 7 bước, 13 nhóm KPI. Handoff A/B/C gồm 14 thực thể/nhóm logic, 86 Field ID, 86 Mapping ID, 410 quan hệ input → mapping, 16 kiểm DQ con, 47 lượt AI Verification của 003C và 4 walkthrough. Đây là chỉ mục tham chiếu đã nghiệm thu. 206 ca AI paper của Phase 2 thuộc lịch sử. DEC-001–007 và DEC-010 APPROVED; DEC-008/009 PROPOSED.

**Sổ carry-forward.** Cả 13 mục sau giữ trạng thái OPEN. Điều kiện chặn chỉ tác động phần phụ thuộc.

| ID | Nội dung | Owner / yêu cầu xử lý | Điều kiện chặn và phần tiếp tục |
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

**Phiếu trình Reviewer và PO.** Reviewer kiểm lại digest, tự lần S1, F1, X1, U1, Q1 và O1, đếm P/A/V trong hai quần thể, tái lập SC-04a, SC-05, SC-08d, SC-13, SC-14b và một vùng hỏng. PO đối chiếu D-AC, quyết định ACCEPT/REWORK và ghi riêng quyết định freeze kèm ba đường dẫn, hash và version. Sau quyền riêng cho 003E, dùng manifest sạch để dựng actual, so chi tiết và lưu sai khác. HUMAN UAT/handoff cấp phase thuộc 003F; Solution Design thuộc Phase 4, MVP Development thuộc Phase 5.

**TASK-003D — READY FOR RE-REVIEW**
