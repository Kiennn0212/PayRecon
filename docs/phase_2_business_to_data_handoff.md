# Bàn giao yêu cầu dữ liệu nghiệp vụ · TASK-002F

**CHG-022 · 10/12/2026 · PO chấp nhận bàn giao Demo MVP.** Mục tiêu Demo MVP theo KH8 là để nhân viên đối soát so từng giao dịch nội bộ I với nguồn giao dịch/quyết toán đối tác P, và để chuyên viên rà ngoại lệ truy về chứng từ. DEC-001–007 và DEC-010 cùng 26 BR có hiệu lực trong phạm vi này. ĐH16 là định hướng Pilot. DEC-008/009 còn PROPOSED. Phase 3 NOT_STARTED.

## Thông tin nghiệp vụ cần đặc tả

R, E, T, B trong bảng lần lượt chỉ Reconciliation Results, Exception List, Source Traceability, Business Summary. Cột căn cứ dùng mã BR, DEC, DT-D, KPI, UAT theo thứ tự. KH8 xác nhận bối cảnh và ví dụ. Phiếu minh họa xác nhận dữ kiện trong từng ca demo. Các thông tin suy ra là yêu cầu đầu ra. Chủ nguồn phải xác minh danh tính, khả năng cung cấp, ý nghĩa và hiệu lực thực tế trước khi dùng với nguồn thật.

| ID | Khái niệm | Định nghĩa và mục đích | Nhà cung cấp và căn cứ | Cấp, điều kiện cần và đơn vị | Chất lượng và xử lý khi thiếu/sai | Đường truy | BR · DEC · DT · KPI · UAT | Đầu ra | Giới hạn cần xác minh |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| BDR-01 | Danh tính nguồn | Phía, bản nguồn và vị trí ghi nhận, để lần về đúng giao dịch | I/P · KH8 §7 mô tả hai nguồn, danh tính/vị trí cụ thể giả lập | Mỗi ghi nhận, bắt buộc kể cả dòng lỗi | Đủ nguồn và vị trí. Thiếu định danh giữ raw, chưa hợp nhất | Dòng I/P → bản nguồn → người xác nhận | T BR-A-03, BR-D-05 / G — · 006/010 · 04 · 01/08 · D49/F10 | RTB | Xác minh dấu nhận diện gốc |
| BDR-02 | Lần xuất hiện | Một lần thấy ghi nhận trong một bản xuất, phục vụ đếm/truy vết | I/P và phiếu L · giả lập | Mỗi lần nhận, bắt buộc khi rà lặp | Cùng gốc và nguyên vẹn mới giảm ứng viên. Bản thay đổi giữ riêng | Lần xuất → L → gốc và phiên bản | T BR-A-03, BR-A-05 / G — · 006 · 04/06 · 01/08 · D60/62/F11 | RETB | Nguồn thực phải chứng minh nguyên vẹn |
| BDR-03 | Reference | Chuỗi mã nhận diện theo hệ chung đã kiểm chứng | I/P và H · KH8 có ví dụ, H của demo giả lập | Từng ghi nhận, bắt buộc nếu ghép | Giữ nguyên 0012, kiểm H, mã thiếu hoặc cạnh tranh thì mở | Raw hai phía → H → ứng viên | T BR-A-01, BR-A-02 / G — · 002 · 04 · 01 · A13/16/F14 | RET | Độ bao phủ H ở nguồn thực |
| BDR-04 | Sự kiện | Loại và chiều giao dịch, xác định hai ghi nhận có thể so | Hai chủ nguồn, M/S và chứng từ phạm vi · giả lập | Theo ghi nhận, bắt buộc cho so thời gian/trạng thái | Cùng sự kiện có hiệu lực tại T. Thiếu bằng chứng giữ mở chiều liên quan | M và S → bản raw → sự kiện | T BR-A-04, BR-B-01, BR-C-01, BR-D-01 / G — · 003/005/010 · 01/04 · 08/12 · C14/F16 | RET | Loại mốc thực cần xác minh |
| BDR-05 | Số tiền | Raw, đơn vị, tiền tệ, cơ sở gross/net, chiều thu và số chính xác | I/P · KH8 nêu tiền nguồn, M của demo xác nhận cơ sở | Mỗi dòng, mỗi phía, cần cho phép so hoặc tổng VND | Số nguyên VND đúng ngữ nghĩa, cùng chiều/cơ sở. Lỗi giữ raw, khác miền tách riêng | Δ → cặp → hai số và M | T BR-B-01, BR-B-02, BR-B-03, BR-B-04, BR-E-04 / G — · 003/007 · 03/04/06 · 08/09/13 · B24/E50/F15 | RETB | Nguồn thực có thể thiếu cơ sở |
| BDR-06 | Phí | Khoản phí thực thu có chứng từ cấp giao dịch để giải thích gross/net | Chủ nguồn thu, chứng từ F · giả lập | Mỗi khoản duy nhất, có điều kiện khi cần cầu nối | Hai phiếu một khoản chỉ cộng một lần. Rút khoản tranh chấp, giữ phần độc lập | ΣFee → khoản → giao dịch → từng phiếu | T BR-B-04, BR-B-05, BR-E-04 / G — · 004/007 · 03–05 · 10/11 · B21/26/F06 | RETB | Quy ước thu thực tế |
| BDR-07 | Điều chỉnh | Khoản tăng/giảm có dấu tác động net của đúng giao dịch | Chứng từ J và M phía cung cấp · giả lập | Mỗi khoản, khi áp mô hình thu; VND có dấu | Kiểm chiều, hiệu lực, phân biệt J0 có phiếu và J thiếu. Giữ r mở nếu cần | ΣJ/r → J → cặp và M | T BR-B-04, BR-B-05, BR-E-04 / G — · 004/007 · 03–05 · 10/11 · B19/20/F02 | RETB | Xác minh J theo mô hình thật |
| BDR-08 | Thời gian | Mốc sự kiện, zone, độ chính xác, ngày nghiệp vụ và Δt | I/P + M · ví dụ KH8, mốc/offset demo giả lập | Mỗi mốc mỗi phía, có điều kiện khi có cặp | Cùng sự kiện, offset và độ chính xác đủ xét biên. Thiếu giữ raw, chưa tính Δt | Δt → hai mốc gốc → M, ngày từng nguồn | T BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 / G — · 005/007 · 03/04/06 · 12/13 · C05/25/F18 | RETB | SLA thật chưa xác minh |
| BDR-09 | Trạng thái nguồn | Nghĩa raw theo nguồn, sự kiện, phiên bản và hiệu lực tại T | I/P, S-I/S-P và B khi cần · mapping giả lập | Từng dòng tại T, cần cho hợp nhất kết quả | Cùng chữ chưa đủ, thiếu mapping → UNKNOWN, thiếu chính sách giữ mở | Raw → MAP-D → phiên bản → tổ hợp có hướng | T BR-D-01, BR-D-03 / G — · 010 · 01/03–06 · 01/05 · D51/56/61/F16 | RET | Từ điển thực địa |
| BDR-10 | Phạm vi | Chứng từ xác định I, Q, O trong lần rà và kỳ | Chủ nguồn/BA xác nhận đối tượng, hai nguồn và mốc · giả lập | Mỗi đối tượng, bắt buộc trước phân loại | Chưa rõ vào Q, chứng minh ngoài mới vào O. Giữ quan sát độc lập | Q/O → phiếu phạm vi → vị trí gốc | T BR-A-02, BR-D-03, BR-E-01, BR-E-06 / G — · 001/010/007 · 01/02 · 01/06 · D38/42/F17 | RETB | Biên kỳ và mức đầy đủ thực tế |
| BDR-11 | Quan hệ ghép | Tập ứng viên, nhóm cạnh tranh và cặp liên kết | Suy ra từ hai nguồn, H và L theo A | Mỗi ứng viên trong phạm vi và lần đánh giá | 1:1 đủ H, mã và hết cạnh tranh. Giữ nhóm nếu chưa chọn được cặp | Cặp/nhóm → mọi ứng viên → mọi ghi nhận | T BR-A-01, BR-A-02, BR-B-01, BR-C-01, BR-D-05, BR-E-01 / G — · 002/006 · 04/06 · 01 · A05–07/F09 | RETB | Không suy số giao dịch từ nhóm |
| BDR-12 | Phân loại lặp | Cùng gốc nguyên vẹn, ghi thừa thật, riêng cùng mã hoặc chưa phân biệt | L, X, sự kiện nguồn · chứng từ giả lập, phân loại suy ra | Từng gốc/lần xuất/sự kiện, khi có dấu hiệu | Kiểm danh tính lẫn nội dung. Thiếu một điều kiện bảo toàn mọi bản | Phân loại → phiếu → gốc → các lần xuất | T BR-A-03, BR-A-04, BR-A-05 / G — · 006 · 03/04/06 · 01/08 · D20/21/62/F10–13 | RETB | Quyền xác nhận nguồn thực |
| BDR-13 | Bằng chứng | Phiếu xác nhận nhận diện, mô hình thu, mốc, trạng thái và phạm vi | Chủ nguồn hoặc người xác nhận ghi trên H/L/M/F/J/S · giả lập | Mỗi phiếu, hiệu lực tại T, bắt buộc cho căn cứ tương ứng | Xung đột cùng sự kiện/khoản → rút phần phụ thuộc, giữ chứng cứ độc lập | Kết luận cũ/mới → hai phiếu, đối tượng và vị trí | T BR-A-05, BR-B-04, BR-B-05, BR-C-02, BR-D-01, BR-D-02, BR-D-05, BR-E-04 / G BR-E-07 · 004/005/006/010 · 03/04 · 10/11 · B26/D41/F07 | RETB | Phiên bản tranh chấp |
| BDR-14 | Lần đánh giá | Ảnh chụp nghiệp vụ gồm phạm vi, T, chứng cứ, phân hoạch và các chiều | Suy ra theo A–D từ dữ kiện tại T | Một lần rà, bắt buộc tách các lần | Hợp đủ, rời nhau. Phiếu mới → đánh giá lại có lý do, tách hai phiên bản | Mới → cũ → phần chứng cứ thay đổi | T BR-B-03, BR-B-05, BR-C-03, BR-D-02, BR-D-03, BR-D-05, BR-E-05, BR-E-06 / G — · 010/007 · 01–06 · 01/13 · D59/60/F19 | RETB | Thiếu hiệu lực giữ bản riêng |
| BDR-15 | Đơn vị và kết quả | Cặp, nhóm, dòng hoặc đối tượng có đúng một outcome và basis | Suy từ phạm vi, sáu chiều và Decision Table | Mỗi đơn vị trong một lần rà, bắt buộc | X độc lập còn hiệu lực đi trước fallback, đủ điều kiện mới S/F | Outcome → DT → basis → đánh giá và raw | T BR-D-03, BR-D-04, BR-D-05, BR-E-01, BR-E-02, BR-E-03 / G — · 010/007 · 01–06 · 01–06 · D28/40/F05–07 | RETB | Trường hợp thiếu chính sách |
| BDR-16 | Lý do ngoại lệ | Mọi mã, bậc, mức xác nhận, vị trí và câu hỏi cần rà | Từ quan sát của chuyên viên hoặc đánh giá theo DEC-010 | Theo đơn vị × mã × vị trí, có điều kiện | Chọn primary theo bậc và ASCII khi có mã; giữ mã phụ, phân biệt 0 mã với thiếu primary | P/A/V → đơn vị và từng vị trí → bằng chứng | T BR-D-02, BR-D-04, BR-D-05, BR-E-03 / G — · 010/007 · 01/03/04 · 05/07 · D37/57/E51/F20 | RETB | Ưu tiên tác nghiệp thực địa |
| BDR-17 | Báo cáo | Phạm vi, tình trạng nhận nguồn, kỳ C, T, phiên bản và thành viên | Xác nhận phạm vi từ BA/chủ nguồn, số liệu suy ra | Mỗi kỳ × phạm vi × bản, bắt buộc | Kiểm đủ nguồn, chỉ hợp nhất nếu chứng minh thành viên cùng bản, chưa phân kỳ trình riêng | Bản → các đơn vị tại T → nguồn và căn cứ kỳ | T BR-C-04, BR-E-01, BR-E-06, BR-E-07 / G BR-E-02 · 005/007 · 01–06 · 01/03/13 · E33/36/44/F23–24 | TB | Kỳ kế toán, người nhận |
| BDR-18 | Chỉ tiêu | Tập tính, tử/mẫu, khoản đủ/thiếu/ngoài, đơn vị và điều kiện công bố | Suy từ chi tiết D/E, kỳ đã xác nhận | Theo KPI, cùng quần thể và grain của từng đại lượng | Mẫu 0 chưa xác định, thiếu không điền 0, tách Δ/r và tiền quan sát/đủ căn cứ | Số → tử/mẫu hoặc khoản → thành viên → raw và BR | T BR-E-01, BR-E-02, BR-E-03, BR-E-04, BR-E-05, BR-E-07 / G — · 007/010 · 01–06 · 01–13 · E38/40/F21–25 | TB | Điểm giữa làm tròn |

## Ma trận BR–BDR chính thức · REV-F-06

**CHG-022 · 10/12/2026.** Đây là nguồn chính thức cho bàn giao Demo MVP. T nghĩa là BR sử dụng, yêu cầu hoặc tạo ra thông tin thuộc BDR. G là phụ thuộc qua kết quả của một BR khác. Mã số trong hai cột có tiền tố BDR. Bảng 18 BDR phía trên là chiều tra ngược, với cùng ký hiệu T/G. Căn cứ của mỗi quan hệ T là dữ kiện, điều kiện hoặc kết quả nêu trong quy tắc tương ứng (trường 4–7), đối chiếu với định nghĩa và cấp phát sinh của BDR. Các cặp G và các thay đổi so với CHG-021 có giải thích riêng trong [biên bản REV-F-06](phase_2_validation_report.md#rev-f-06).

| BR | BDR trực tiếp (T) | BDR gián tiếp (G) |
| --- | --- | --- |
| BR-A-01 | 03/11 | — |
| BR-A-02 | 03/10/11 | — |
| BR-A-03 | 01/02/12 | — |
| BR-A-04 | 04/12 | — |
| BR-A-05 | 02/12/13 | — |
| BR-B-01 | 04/05/11 | — |
| BR-B-02 | 05 | — |
| BR-B-03 | 05/14 | — |
| BR-B-04 | 05/06/07/13 | — |
| BR-B-05 | 06/07/13/14 | — |
| BR-C-01 | 04/08/11 | — |
| BR-C-02 | 08/13 | — |
| BR-C-03 | 08/14 | — |
| BR-C-04 | 08/17 | — |
| BR-D-01 | 04/09/13 | — |
| BR-D-02 | 13/14/16 | — |
| BR-D-03 | 09/10/14/15 | — |
| BR-D-04 | 15/16 | — |
| BR-D-05 | 01/11/13/14/15/16 | — |
| BR-E-01 | 10/11/15/17/18 | — |
| BR-E-02 | 15/18 | 17 |
| BR-E-03 | 15/16/18 | — |
| BR-E-04 | 05/06/07/13/18 | — |
| BR-E-05 | 08/14/18 | — |
| BR-E-06 | 10/14/17 | — |
| BR-E-07 | 17/18 | 13 |

Bản chốt có 77 quan hệ trực tiếp và 2 phụ thuộc gián tiếp. BR-E-02 nhận quần thể cùng bản báo cáo qua BR-E-01/06. BR-E-07 nhận tư cách đủ hoặc thiếu căn cứ qua BR đánh giá đại lượng như BR-E-04/05. Hai đường gián tiếp này phục vụ truy vết về BDR-17 và BDR-13 tương ứng.

## Cấp phát sinh và quan hệ

1. Một **ghi nhận gốc** có nhiều **lần xuất hiện**. Bằng chứng cùng danh tính và nguyên vẹn cho phép dùng một **ứng viên** khi ghép. Lưu từng lần xuất.
2. Các ứng viên cạnh tranh tạo **nhóm ứng viên**. **Cặp liên kết** cần H và đúng một ứng viên mỗi phía sau khi giải quyết cạnh tranh. Nhóm mở chưa xác định số giao dịch thực.
3. Trong cùng phạm vi và **lần đánh giá**, mỗi ứng viên thuộc đúng một **đơn vị đối soát**. Mỗi đơn vị có một outcome, một basis giải thích và có thể mang nhiều **Reason**. Một mã có thể xuất hiện ở nhiều **vị trí phát sinh**. P/A đếm theo đơn vị, V theo vị trí phân biệt.
4. Một **khoản phí hoặc điều chỉnh** có thể có nhiều phiếu xác nhận. Chỉ cộng một lần cho đúng khoản đủ bằng chứng, lưu tất cả phiếu. Tổng theo khoản có thể khác độ phủ theo cặp.
5. **Kỳ báo cáo** là kỳ đối soát C. Mỗi **phiên bản báo cáo** giữ phạm vi, thành viên, mốc chốt T và căn cứ. Ở lần rà sau, nhóm có thể thành cặp; liên kết cả hai bản và chứng từ làm thay đổi. Giữ ngày nghiệp vụ ở từng nguồn.

## Chất lượng dữ liệu

Mỗi dòng quy định phép kiểm và điều kiện đạt. Khi không đạt, tiếp tục các chiều độc lập theo DEC-010. Chỉ công bố KPI trên miền và mức đầy đủ của chính đại lượng đó.

| ID | Yêu cầu | Dữ kiện và điều kiện đạt | Khi không đạt, khả năng tiếp tục và outcome | Căn cứ BR · KPI · UAT |
| --- | --- | --- | --- | --- |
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

## Bốn đầu ra

| Đầu ra | Thông tin bắt buộc | Đối chứng và đường truy | Khi thiếu |
| --- | --- | --- | --- |
| Reconciliation Results | Đơn vị/phân hoạch, phạm vi, T, các chiều, giá trị đủ căn cứ, outcome và basis | F06: 1 X vì +172801 s dù r mở. Truy cặp → hai mốc và M → phiếu phí tranh chấp. | Thiếu căn cứ giữ chiều mở, giữ X độc lập. |
| Exception List | Tập rà, primary, additional, vị trí, mức xác nhận, phiếu, câu hỏi và phía thiếu | F20: M_MULTI chính, A_VALUE tại P/7 và P/8. Từ mã về đúng raw rồi hỏi chủ nguồn. | E49 q không có mã. E51 có mã mà thiếu primary phải ghi lỗi chi tiết. |
| Source Traceability | Raw I/P, gốc, lần xuất hiện, ứng viên/cặp/nhóm, H/L/M, bản và hiệu lực, căn cứ đổi kết quả | F19: cặp tại t1 → P/7 và hai lần xuất → L → nhóm 1:2 tại t0. | F11 thay đổi raw phải giữ cả hai bản. Nếu một phía vắng ghi phạm vi đã rà. |
| Business Summary | Kỳ, T, phiên bản, độ đủ nguồn, Ω/I/Q/O, phân bố, tử/mẫu, tập đủ/thiếu/ngoài cho tiền và giờ | F25: ΣΔ=5 trên S1–4/X1, phí 2000 từ F1/F2, U1 thiếu r, Timing 8/8. Mỗi thành viên truy Results. | F23–24: thiếu nguồn chỉ báo phần nhận; phạm vi chưa chứng minh giữ riêng. |

## Vấn đề mở và điều kiện chuyển tiếp

**OQ-F-01–13 · OPEN · PO APPROVED CARRY-FORWARD · 10/12/2026.** PO chấp nhận chuyển tiếp từng dòng với đúng người chịu trách nhiệm, phần bị ảnh hưởng và điều kiện dưới đây. Trong Demo MVP, OQ-F-07 tiếp tục chặn tổng hợp chưa chứng minh quan hệ thành viên, OQ-F-08 chặn xác nhận giá trị tranh chấp, OQ-F-09 chặn công bố tại điểm giữa chưa chốt. OQ-F-11–13 chỉ cho phép tiến hành với chứng từ và mô hình giả lập đã duyệt. Phương án xử lý cho nguồn thật hoặc Pilot vẫn cần bằng chứng và quyết định PO.

Nguồn của từng dòng là BR và ca kiểm tra được dẫn. Chỉ số DT, KPI ghi ảnh hưởng downstream. Từng vấn đề dưới đây **không chặn hồ sơ demo hiện tại** vì có điều kiện giữ mở cụ thể. Cột cuối xác định phần nghiệp vụ **bị chặn** nếu cần áp dụng cho tình huống đó. Quyết định vượt demo thuộc PO.

| ID | Vấn đề và phạm vi | Nguồn, BR · DT · KPI · UAT · đầu ra | Chủ quyết định, hành động và điều kiện giải quyết | Ảnh hưởng Phase 2 và điều kiện trước phần Phase 3 liên quan |
| --- | --- | --- | --- | --- |
| OQ-F-01 | Từ điển trạng thái nguồn thật | BR-D-01 · DT01/04 · KPI01 · D51/F16 · RT | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. |
| OQ-F-02 | Chính sách hủy | D-01/03 · DT01/03 · KPI05/06 · D53/61/F16 · RE | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. |
| OQ-F-03 | Thời hạn PENDING | D-01/03 · DT04 · KPI06 · D45/59/F16 · RE | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. |
| OQ-F-04 | Người nhận cuối kỳ | D-05/E-06 · DT03/04 · KPI07 · D50/F20 · EB | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. |
| OQ-F-05 | Phương thức bàn giao thực địa | D-05 · DT04 · KPI07 · D57/F20 · ET | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. |
| OQ-F-06 | Ưu tiên xử lý của chuyên viên | D-04/05 · DT03/04 · KPI07 · D28/F06 · E | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. |
| OQ-F-07 | Chưa chứng minh phạm vi chồng lấn | E-01/06 · DT01–06 · KPI01–07/13 · E44/F24 · TB | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. |
| OQ-F-08 | Phiên bản nguồn tranh chấp | A-05/B-04/E-04 · DT04 · KPI08–11 · E45/F07/11 · RTB | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. |
| OQ-F-09 | Điểm giữa khi làm tròn | E-07 · DT01–06 · KPI02–06/13 · E37/F25 · B | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. |
| OQ-F-10 | Kỳ kế toán và hồi tố thực địa | C-04/E-06 · DT01–06 · KPI01–13 · E30/36/F18/19 · TB | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. |
| OQ-F-11 | Danh tính gốc, hệ mã và chứng cứ trùng thật | A-01–05 · DT03/04 · KPI01/08 · A08–17/F09–14 · RET | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. |
| OQ-F-12 | Cơ sở thu, nguồn phí và điều chỉnh thực | B-01–05/E-04 · DT03–05 · KPI08–11 · B26/E50/F15 · RETB | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. |
| OQ-F-13 | Sự kiện, zone, độ chính xác và SLA đối tác thật | C-01–04 · DT03/04 · KPI12/13 · C09/14/19/F04/18 · RETB | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. |

**Giả định và rủi ro.** Mỗi phiếu giả lập chỉ có hiệu lực trong phạm vi ca đã nêu. Trộn hai phiên bản, cộng các nhóm reason, cộng gross với net hoặc điền 0 cho dữ kiện thiếu đều làm sai số công bố. F06, F11, F19–25 kiểm từng rủi ro. Các câu hỏi lịch sử về KPI và phân kỳ tại B/C/D đã có DEC-007, về xung đột phí đã có REV-B-05. Chỉ phần thực địa hoặc trường hợp chứng cứ cụ thể chưa đủ mới tiếp tục giữ mở.

**Bàn giao được PO chấp nhận tại CHG-022.** Khi được PO giao riêng, Phase 3 có thể dùng định nghĩa, cấp phát sinh, điều kiện đủ/thiếu và đường truy trong bảng để đặc tả dữ liệu demo. Chủ nguồn cần xác minh các mục thực địa trước bất kỳ khẳng định nào về nguồn thật. Những mục chặn cục bộ ở trên chỉ được giải quyết khi có bằng chứng hoặc quyết định đã nêu. Việc giao hoặc kích hoạt Phase 3 cần quyết định riêng của PO. [Đối chiếu theo từng BR và P2-AC-07](phase_2_validation_report.md).
