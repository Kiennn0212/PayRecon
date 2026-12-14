# TASK-003B · Data Dictionary của Demo MVP A

## 1. Phạm vi và quy ước Field ID

Bản trình HUMAN UAT · 10/12/2026. Dùng cho hai CSV synthetic và chứng từ theo [đặc tả 003A](phase_3_source_specification.md). Các Field ID là định danh tài liệu nghiệp vụ, dùng chung giữa bốn đầu ra. Mỗi ID có một định nghĩa tại một grain. Một giá trị có cấu trúc như locator hoặc báo cáo tỷ lệ giữ các thành phần được nêu trong miền giá trị. I/P trong tên trường chỉ phía nguồn; tập I của KPI chỉ đơn vị đã xác định trong phạm vi. R/E/T/B viết tắt cho Results, Exception List, Source Traceability, Business Summary. T trong snapshot là thời điểm chốt.

Phạm vi theo [Business Analysis](phase_1_business_analysis.md), [MVP Scope](phase_1_mvp_scope.md), [CHG-024](../project-management/change_log.md) và [Checklist Phase 3](../project-management/phase_checklist.md). Áp dụng DEC-001–007/010. DEC-008/009 còn PROPOSED. [Field Mapping](phase_3_field_mapping.md) chứa các phép xác định giá trị và đường truy theo phiên bản.

## 2. Mẫu định nghĩa và ngữ nghĩa giá trị

Các bảng trường ghi đủ (1) Field ID, (2) tên nghiệp vụ, (3) header, (4) thực thể, (5) định nghĩa, (6) grain, (7) kiểu logic, (8) đơn vị/miền, (9) điều kiện bắt buộc, (10) nghĩa khi thiếu/sai, (11) ví dụ theo fixture, (12) raw/evidence/derived, (13) BDR và DQ, (14) Data Owner. Header ∅ nghĩa là trường thuộc metadata, phiếu hoặc phép suy dẫn nên không có cột trong I/P. Kiểu chuỗi, tập, tham chiếu, ngày và nhãn không có đơn vị đo vật lý. Ví dụ dưới đây thuộc ca riêng, chỉ dùng trong phạm vi ca.

| Trạng thái giá trị | Cách biểu diễn và đối chứng |
|---|---|
| Raw quan sát | Giữ literal, bản, vị trí và lỗi cấu trúc nếu có. Ví dụ P/8 của F20 có chữ 1O. |
| Đã xác nhận | Lưu giá trị cùng grain, phiếu, hiệu lực và bản T. Số tiền quan sát chưa xác định được gross/net vẫn giữ riêng. |
| Thiếu | Có đối tượng cần phép so nhưng thiếu ô, phiếu hoặc ngữ nghĩa. Ghi phía/điều cần tra. Thiếu một dòng đối tác lưu phạm vi P đã rà. |
| Sai | Giữ literal và lý do sai; tạm dừng phép diễn giải ở trường bị ảnh hưởng. Sai raw khác với không có khoản. |
| Tranh chấp | Giữ tất cả phiên bản, người xác nhận và logic rút giá trị phụ thuộc; tiếp tục các chiều độc lập. |
| Ngoài miền | Ghi vì sao đại lượng không áp dụng. Với gross/net đã rõ, Δ trực tiếp ngoài miền; cầu nối vẫn có thể thiếu. |
| 0 có căn cứ | Giữ 0 đã chứng minh như J0 hay Δ=0 trên cặp đủ căn cứ. Mẫu số 0 chưa xác định tỷ lệ. Tập rỗng không mặc định tổng nghiệp vụ 0 VND. |

## 3. Hai nguồn và metadata

Hai hợp đồng có cùng sáu tên header, mỗi phía có sáu Field ID và owner riêng. Bảo toàn raw theo quy ước UTF-8, BOM, quoting, dòng logic của 003A. Đọc token sau giải mã CSV và lưu dẫn chiếu về bản nguyên văn. Lỗi header thiếu/trùng, quote hỏng, sai độ dài dòng phải có vị trí/vùng để rà.

### Internal Transactions

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-I-001 · Mã giao dịch nguồn I | `transaction_id` / Raw Occurrence · bản xuất × vị trí của I | Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu. **chuỗi Unicode nguyên văn** | Bắt buộc có header; lưu trạng thái ô ở mọi occurrence. Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A13 i1 | raw · 01 / 04/11 · Chủ nguồn I |
| FLD-I-002 · Mã tham chiếu I | `reference_id` / Raw Occurrence · bản xuất × vị trí của I | Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự. **chuỗi Unicode nguyên văn** | Bắt buộc có header; có giá trị mới xét ghép. Thiếu mã giữ dòng; mã bằng nhau còn cần H và hết cạnh tranh | A13 0012 | raw · 03 / 05/11 · Chủ nguồn I |
| FLD-I-003 · Số tiền raw I | `amount` / Raw Occurrence · bản xuất × vị trí của I | Đọc token tiền từ đúng dòng; giữ cả token sai. **chuỗi nguyên văn, đơn vị theo nguồn** | Bắt buộc có header; cần cho tiền quan sát. Giữ trống hoặc lỗi tại vị trí; chưa tính đại lượng phụ thuộc | F02 100000 | raw · 05 / 02/06 · Chủ nguồn I |
| FLD-I-004 · Tiền tệ raw I | `currency` / Raw Occurrence · bản xuất × vị trí của I | Giữ nguyên ký hiệu tiền tệ của số tiền. **chuỗi mã tiền tệ của nguồn** | Bắt buộc có header; cần để so/cộng tiền. Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | F01 VND | raw · 05 / 02/06 · Chủ nguồn I |
| FLD-I-005 · Trạng thái raw I | `status` / Raw Occurrence · bản xuất × vị trí của I | Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận. **chuỗi theo từng nguồn** | Bắt buộc có header; lưu cả ô rỗng. Giữ raw; không đủ điều kiện MAP-D thì UNKNOWN | F01 paid | raw · 09 / 06/07 · Chủ nguồn I |
| FLD-I-006 · Mốc giờ raw I | `transaction_time` / Raw Occurrence · bản xuất × vị trí của I | Giữ biểu diễn mốc, offset và precision như nguồn khai. **chuỗi thời gian nguyên văn** | Bắt buộc có header; cần cho Timing. Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C05 2026-12-04T10:00:00+07:00 | raw · 08 / 02/08 · Chủ nguồn I |

### Provider Settlements

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-P-001 · Mã giao dịch nguồn P | `transaction_id` / Raw Occurrence · bản xuất × vị trí của P | Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu. **chuỗi Unicode nguyên văn** | Bắt buộc có header; lưu trạng thái ô ở mọi occurrence. Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A13 p1 | raw · 01 / 04/11 · Chủ nguồn P |
| FLD-P-002 · Mã tham chiếu P | `reference_id` / Raw Occurrence · bản xuất × vị trí của P | Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự. **chuỗi Unicode nguyên văn** | Bắt buộc có header; có giá trị mới xét ghép. Thiếu mã giữ dòng; mã bằng nhau còn cần H và hết cạnh tranh | A13 0012 | raw · 03 / 05/11 · Chủ nguồn P |
| FLD-P-003 · Số tiền raw P | `amount` / Raw Occurrence · bản xuất × vị trí của P | Đọc token tiền từ đúng dòng; giữ cả token sai. **chuỗi nguyên văn, đơn vị theo nguồn** | Bắt buộc có header; cần cho tiền quan sát. Giữ trống hoặc lỗi tại vị trí; chưa tính đại lượng phụ thuộc | F20 1O | raw · 05 / 02/06 · Chủ nguồn P |
| FLD-P-004 · Tiền tệ raw P | `currency` / Raw Occurrence · bản xuất × vị trí của P | Giữ nguyên ký hiệu tiền tệ của số tiền. **chuỗi mã tiền tệ của nguồn** | Bắt buộc có header; cần để so/cộng tiền. Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | F01 VND | raw · 05 / 02/06 · Chủ nguồn P |
| FLD-P-005 · Trạng thái raw P | `status` / Raw Occurrence · bản xuất × vị trí của P | Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận. **chuỗi theo từng nguồn** | Bắt buộc có header; lưu cả ô rỗng. Giữ raw; không đủ điều kiện MAP-D thì UNKNOWN | F01 settled | raw · 09 / 06/07 · Chủ nguồn P |
| FLD-P-006 · Mốc giờ raw P | `transaction_time` / Raw Occurrence · bản xuất × vị trí của P | Giữ biểu diễn mốc, offset và precision như nguồn khai. **chuỗi thời gian nguyên văn** | Bắt buộc có header; cần cho Timing. Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C05 2026-12-06T10:00:00+07:00 | raw · 08 / 02/08 · Chủ nguồn P |

### Bản xuất, vị trí và nội dung

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-SRC-001 · Bản xuất | ∅ / Source Export / Raw Occurrence · mỗi phía × bản xuất/lần nhận | Đọc phía, tên/bản và lần xuất hiện đúng khai báo; giữ riêng các lần nhận. **tham chiếu (phía, tên/bản, version, lần nhận)** | Mỗi lần nhận. Thiếu version giữ bản riêng, chưa hợp nhất | F10 hai lần xuất | raw · 01/02 / 04/10 · Chủ nguồn I/P |
| FLD-SRC-002 · Vị trí gốc | ∅ / Source Export / Raw Occurrence · bản xuất × vị trí logic | Đọc số bản ghi gốc (header=1) và dòng đầu/cuối đối với ô nhiều dòng; tái sắp xếp giữ locator. **tham chiếu bản xuất × thứ tự logic, dải dòng khi cần** | Mỗi occurrence hoặc vùng lỗi chưa tách được. Giữ vùng raw chưa diễn giải, tạm dừng phần không xác định | F20 P/7, P/8 | raw · 01/02 / 02/11 · Chủ nguồn I/P |
| FLD-SRC-003 · Nội dung nguyên văn | ∅ / Source Export / Raw Occurrence · bản xuất × vị trí/vùng raw | Dẫn đúng bản, vị trí và nội dung kể cả record thừa/thiếu cột, quote hỏng; giữ nội dung để kiểm nguyên vẹn. **chuỗi/bản raw, có thể là vùng lỗi** | Mọi vị trí nhận được. Dấu vết lỗi giữ riêng, chưa tự điền hoặc sửa | F11 hai bản 100000/100001 | raw · 02/13 / 02/04/11 · Chủ nguồn I/P |

## 4. Chứng từ và thuộc tính mô hình logic

Các trường là thuộc tính nghiệp vụ của 14 thực thể hoặc nhóm khái niệm, có thể được dùng lại dưới nhiều góc nhìn. Vị trí phiếu có dạng ca / phía / mục, phiên bản hoặc hiệu lực được khai báo trong fixture. Khi nguồn chưa cho biết một thành phần, ghi rõ điểm chưa xác minh.

### Chứng từ

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-EV-001 · Dẫn chiếu chứng từ | ∅ / Supporting Evidence · bản phiếu × mục xác nhận | Đọc danh tính phiếu và người xác nhận; giữ mọi bản, kể cả bản mâu thuẫn. **tham chiếu có loại, bên cấp, đối tượng, vị trí mục, version, khoảng hiệu lực** | Mỗi phiếu đã nhận. Chưa rõ hiệu lực: giữ phiếu, không tự lấy bản mới nhất | F06 F1/F2 | evidence · 13 / 07/10/11 · Người xác nhận của phiếu; BA rà hiệu lực |
| FLD-EV-002 · Hệ mã chung | ∅ / Supporting Evidence · mục phiếu H × phạm vi | Lấy hệ mã và phạm vi H có hiệu lực cho hai phía. **xác nhận hai phía và phạm vi** | Khi so reference. Thiếu H giữ dòng/nhóm mở | A13 H | evidence · 03 / 05/07 · Hai chủ nguồn I/P |
| FLD-EV-003 · Nhận diện gốc và lần xuất | ∅ / Supporting Evidence · mục L × gốc/lần xuất được dẫn | Lấy đúng đối tượng G và lời xác nhận của L; đối chiếu riêng nội dung các bản. **quan hệ gốc G, các vị trí, xác nhận nguyên vẹn** | Khi chứng minh cùng gốc/gộp. Thiếu L giữ nghi vấn; raw đổi không được gộp | F10 L8 → G/7 | evidence · 02/12/13 / 03/04 · Chủ phía xuất |
| FLD-EV-004 · Chứng cứ sự kiện lặp | ∅ / Supporting Evidence · mục X × sự kiện được dẫn | Đọc X chỉ đúng sự kiện độc lập hoặc ghi thừa. **tập tham chiếu raw/sự kiện và xác nhận** | Khi phân biệt lặp. Chưa rõ giữ ứng viên riêng | F12 X10 ghi thừa | evidence · 04/12 / 03/04 · Chủ nguồn sự kiện |
| FLD-EV-005 · Ngữ nghĩa phép so | ∅ / Supporting Evidence · mục M × đối tượng/phép so | Ghi đúng phạm vi từng thuộc tính được M xác nhận cho I/P và giao dịch. **xác nhận sự kiện, đơn vị, chiều, gross/net/mô hình thu, mốc/zone/precision** | Khi dùng một phép so phụ thuộc M. Không suy từ tên nguồn, giữ phần chưa rõ | F02 I gross, P net; C05 mốc thanh toán | evidence · 04/05/08/13 / 06/07/08 · Chủ nguồn xác nhận phép so |
| FLD-EV-006 · Xác nhận phí | ∅ / Supporting Evidence · mục F × khoản được xác nhận | Đọc đúng từng phiếu phí theo khoản tại T. **tham chiếu khoản, giao dịch, giá trị, đơn vị/chiều** | Khi cần phí làm cầu nối. Tranh chấp giữ mọi phiếu, rút khoản phụ thuộc | B21 hai dẫn chiếu một phí 5000 | evidence · 06/13 / 03/04/07 · Chủ nguồn phí |
| FLD-EV-007 · Xác nhận điều chỉnh | ∅ / Supporting Evidence · mục J × khoản được xác nhận | Đọc tác động tăng/giảm net theo chứng từ J. **tham chiếu khoản, giao dịch, giá trị có dấu, đơn vị/chiều** | Khi cần J làm cầu nối. Thiếu khác J0 có xác nhận | F02 J +500 | evidence · 07/13 / 03/07 · Chủ nguồn điều chỉnh |
| FLD-EV-008 · Nghĩa trạng thái I | ∅ / Supporting Evidence · S-I × raw × sự kiện × version | Đọc S-I cho đúng nguồn nội bộ. **từ điển theo raw, sự kiện, version, hiệu lực** | Khi ánh xạ trạng thái I. Thiếu/xung đột → UNKNOWN | D59 paid | evidence · 09/13 / 06/07 · Chủ nguồn I |
| FLD-EV-009 · Nghĩa trạng thái P | ∅ / Supporting Evidence · S-P × raw × sự kiện × version | Đọc S-P cho đúng nguồn đối tác. **từ điển theo raw, sự kiện, version, hiệu lực** | Khi ánh xạ trạng thái P. Thiếu/xung đột → UNKNOWN | D59 pending rồi settled | evidence · 09/13 / 06/07 · Chủ nguồn P |
| FLD-EV-010 · Chứng cứ về trạng thái tại T | ∅ / Supporting Evidence · phiếu B × sự kiện/cặp tại T | Đọc chứng cứ xác nhận hai nghĩa không tương thích cho chính sự kiện tại T. **xác nhận nghiệp vụ cho sự kiện và cặp** | Khi nhánh trạng thái cần xác nhận bổ sung. Hai nhãn khác chữ chưa đủ kết luận S_DIFF | D59.a chứng minh khác nghĩa | evidence · 09/13 / 03/07 · Người xác nhận nghiệp vụ của ca |
| FLD-EV-011 · Khai báo phạm vi và chốt | ∅ / Supporting Evidence · bản khai × đối tượng/phạm vi | Đọc từng xác nhận thực có về phạm vi, độ đủ, kỳ và bản chốt/cập nhật. **phạm vi, kỳ C, nguồn dự kiến/đã nhận, thành viên, T/version** | Mọi báo cáo/lần đánh giá. Thiếu nguồn chỉ báo phần nhận; thiếu kỳ giữ chưa phân kỳ | F23 nhận 1/2; F19 T0/T1 | evidence · 10/17 / 01/09/10 · Chủ nguồn và BA |
| FLD-EV-012 · Ghi nhận của người rà | ∅ / Supporting Evidence · mục phiếu rà × đơn vị | Giữ quan sát nghiệp vụ và câu hỏi theo phiếu rà. **phiếu công việc, vị trí, câu hỏi, người rà, căn cứ xử lý** | Khi có việc cần rà. Chưa có kết quả xử lý thì giữ mở | D57 hỏi lại giá trị P/7, P/8 | evidence · 13/16 / 11 · Chuyên viên rà |

### Phạm vi và lần rà

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-A-001 · Phạm vi rà | ∅ / Reporting Scope / Assessment Snapshot · phạm vi × bản đánh giá tại T | Lập biên rà và liệt kê nguồn dự kiến/đã nhận, kỳ trống chỉ khi có chứng cứ. **tập nguồn và đối tượng khai báo** | Mỗi lần rà. Thiếu nguồn chặn số toàn kỳ, giữ phạm vi quan sát | F23 1/2 | derived · 10/17 / 01/09 · BA cùng chủ nguồn |
| FLD-A-002 · Bản đánh giá | ∅ / Reporting Scope / Assessment Snapshot · phạm vi × bản đánh giá tại T | Cố định dữ kiện hiệu lực tại T; dẫn bản trước và bằng chứng mới khi có. **tham chiếu scope, T, version, tập bản nguồn/phiếu, bản trước và lý do đổi** | Mọi đơn vị và phép tính. Giữ từng bản nếu không chứng minh được quan hệ thành viên | F19 T0 và T1 | derived · 14/17 / 07/10 · BA cùng chủ nguồn |

### Danh tính gốc

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-A-003 · Tình trạng danh tính gốc | ∅ / Source Original · occurrence × snapshot | Đánh giá L/G, chứng cứ sự kiện và raw tại T; hai xác nhận xung đột giữ tranh chấp. **đã xác minh / chưa xác minh / tranh chấp** | Mỗi occurrence được rà. Thiếu gốc không tự loại ứng viên | F11 danh tính đã xác minh | derived · 01/02/12/13 / 03/04/07 · Chủ nguồn xác minh; nhân viên đối soát ghi |
| FLD-A-004 · Gốc được chứng minh | ∅ / Source Original · mỗi occurrence tại snapshot | Chỉ dẫn gốc mà bằng chứng xác nhận ở T. **0..1 tham chiếu gốc** | Khi identity đã xác minh. Để trống liên kết xác nhận khi chưa rõ hoặc còn tranh chấp | F11 P/7 | derived · 01/12 / 04/11 · Chủ nguồn xác minh; nhân viên đối soát ghi |
| FLD-A-005 · Gốc nghi vấn và căn cứ | ∅ / Source Original · occurrence × snapshot | Lưu riêng tất cả giả thuyết/phiếu xung đột, so lần rà trước trong snapshot. **tập tham chiếu có phiếu, vị trí, hiệu lực, lý do rà lại** | Khi danh tính còn mở/đổi. Không có gốc giả định thì lưu câu hỏi, vị trí và thiếu gì | F19 T0 thiếu L | derived · 02/12/13 / 03/07/11 · Chủ nguồn xác minh; nhân viên đối soát ghi |
| FLD-A-006 · Tính nguyên vẹn | ∅ / Source Original · các lần xuất đối chiếu theo gốc tại T | Đối chiếu toàn bộ nội dung nghiệp vụ các lần xuất và L; chỉ kết luận nguyên vẹn khi có xác nhận. **đã xác nhận / có thay đổi / chưa đủ căn cứ** | Khi xét gộp. Dù cùng gốc vẫn giữ các bản thay đổi hoặc chưa phân giải | F11 100000 khác 100001 | derived · 02/12 / 03/04 · Chủ nguồn xác minh; nhân viên đối soát ghi |

### Ứng viên

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-A-007 · Thành viên ứng viên | ∅ / Candidate · ứng viên một phía trong scope/snapshot | Chỉ gộp khi cùng gốc đã xác minh, nguyên vẹn và hết cạnh tranh về danh tính; nếu chưa rõ giữ ứng viên riêng. **tập 1..n locator cùng phía** | Occurrence thuộc tập ứng viên. Ghi rõ căn cứ chưa gán cho phần còn lại; không gộp theo mã, tiền hay thứ tự | F10 I1/I2 → một I; F11 hai P | derived · 01/02/12 / 04/05/11 · Nhân viên đối soát |
| FLD-A-008 · Quy thuộc occurrence | ∅ / Candidate · occurrence × snapshot | Đối chiếu mọi occurrence với danh sách candidate trong cùng snapshot. Nhánh 0 lưu lỗi/phạm vi/chưa gán và evidence đã rà. **0..1 candidate, lý do, locator và lần rà** | Mọi occurrence kể cả chưa gán. Không rõ gốc vẫn giữ riêng nếu đã là ứng viên; thiếu lý do nhánh 0 là lỗi completeness | F11 mỗi P thuộc một candidate; F17 đối tượng phạm vi cần rà | derived · 01/02/10/11 / 01/09/11 · Nhân viên đối soát |

### Đơn vị đối soát

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-A-009 · Phân hoạch và loại đơn vị | ∅ / Reconciliation Unit · đơn vị trong scope/snapshot | Trong cùng phạm vi, T và version, nhận diện một unit bằng loại và tập thành viên phân biệt (phía I/P, Candidate). Với đối tượng phạm vi riêng, dẫn danh tính đối tượng trên chứng từ phạm vi và bản/vị trí nguồn. Mỗi Candidate thuộc đúng một unit; các tập thành viên rời nhau và hợp lại đủ tập Candidate của snapshot. Cặp = 1 I + 1 P khi H áp dụng, reference nguyên văn không rỗng khớp và đã hết cạnh tranh theo DEC-006. Nhóm = toàn bộ ≥2 Candidate còn cạnh tranh có căn cứ liên hệ, hợp các nhóm mở có chung thành viên và giữ phía của từng Candidate. Đơn lẻ = 1 I hoặc 1 P. Đối tượng phạm vi riêng = 1 đối tượng được đánh giá theo chứng từ, ghi mọi Candidate liên quan theo phía hoặc tập rỗng khi chưa xác lập Candidate. **loại, tập (phía, Candidate), tham chiếu đối tượng và chứng từ khi áp dụng** | Từ từng thành viên tra FLD-A-007 để lấy đủ occurrence cùng phía, đối kiểm chiều ngược bằng FLD-A-008. Theo từng locator về bản xuất, vị trí và raw nguyên văn (FLD-SRC-001/FLD-SRC-002/FLD-SRC-003). Với đối tượng riêng, theo chứng từ về mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán. Thiếu H giữ các phía chưa nối. | F10 1 I + 1 P, I giữ hai occurrence; F11 nhóm 1 I + 2 P; F19 T0 nhóm → T1 cặp theo L. | derived · 03/10/11/15 / 05/09/11 · Nhân viên đối soát |
| FLD-A-010 · Tư cách phạm vi | ∅ / Reconciliation Unit · đơn vị trong scope/snapshot | Đối chiếu chứng từ cho đối tượng ở T; Q vẫn thuộc Ω, O cần chứng minh. **I trong, Q chưa rõ, O ngoài** | Mọi đối tượng trong phạm vi rà. Chưa rõ vào Q, tiếp tục quan sát độc lập | F17 Q và O | derived · 10/15 / 09 · Nhân viên đối soát |
| FLD-A-011 · Phía thiếu và giới hạn rà | ∅ / Reconciliation Unit · đơn vị trong scope/snapshot | Đối chiếu thành viên với H, khai báo phạm vi và độ đủ; phân biệt thiếu ghi nhận và thiếu cả nguồn. **I hoặc P, phạm vi đã rà, kỳ và nguồn nhận** | Khi chỉ thấy một phía. Chưa đủ dữ liệu chỉ mô tả đã quan sát, chưa quy nguyên nhân | F08 thiếu P trong phần đã rà | derived · 03/10/11 / 01/09/11 · Nhân viên đối soát |

### Tiền nguồn

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-B-001 · Tiền VND hợp lệ từng phía | ∅ / Raw Occurrence / giá trị diễn giải · occurrence mỗi phía tại T | Diễn giải nguyên văn theo đơn vị, tiền tệ, chiều. Chỉ công nhận số đúng ngữ nghĩa; không làm tròn raw sai. **số nguyên VND chính xác, có thể âm hoặc 0 có căn cứ** | Mỗi raw amount trong miền tiền VND. Trống là thiếu; 1O là sai, USD ngoài miền VND; lưu từng raw | F01 100000; F20 P/8 sai | derived · 05 / 02/06 · Chủ I/P xác nhận, nhân viên đối soát sử dụng |
| FLD-B-002 · Cơ sở tiền và chiều | ∅ / Raw Occurrence / giá trị diễn giải · phía × ghi nhận/giao dịch tại T | Gắn nội dung M vào đúng phía, giao dịch và T. **bộ sự kiện, gross/net, đơn vị, chiều, tiền tệ** | Khi so/cộng giá trị tiền. Cơ sở chưa rõ là thiếu; khác cơ sở đã chứng minh tách miền trực tiếp | F02 I gross/P net | derived · 04/05 / 03/06/07 · Chủ I/P xác nhận, nhân viên đối soát sử dụng |

### Khoản phí và điều chỉnh

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-B-003 · Phí xác nhận | ∅ / Fee / Adjustment Item · khoản của giao dịch tại T | Tập hợp F của đúng khoản/sự kiện, loại dẫn chiếu lặp khỏi phép cộng, giữ tất cả phiếu. **VND theo khoản, danh tính và mọi phiếu** | Khi có khoản phí xác nhận hoặc chứng cứ phí bằng 0. Mâu thuẫn rút khoản phụ thuộc, cộng phần độc lập đủ chứng từ | B21 5000 một khoản | derived · 05/06/13 / 03/04/07 · Chủ nguồn thu/điều chỉnh |
| FLD-B-004 · Điều chỉnh xác nhận | ∅ / Fee / Adjustment Item · khoản của giao dịch tại T | Áp dấu tác động net được J/M xác nhận; giữ danh tính khoản khi cộng. **VND có dấu theo khoản, mọi phiếu** | Khi có điều chỉnh hoặc xác nhận J0. J thiếu không phải J0; tranh chấp giữ mọi bản | F02 +500; B26 J0 | derived · 07/13 / 03/04/07 · Chủ nguồn thu/điều chỉnh |

### Chiều tiền cấp cặp

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-B-005 · Chênh tiền có dấu | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Δ = VND I − VND P; giữ dấu, chỉ đạt so trực tiếp khi Δ=0. **VND chính xác** | Có cặp, cùng sự kiện, cơ sở, đơn vị/chiều, tiền tệ và hai số hợp lệ. Không cặp/đã rõ khác cơ sở → ngoài; chưa rõ hoặc raw sai → thiếu phép so | F03 +1 và −1 | derived · 04/05/11/14 / 02/06 · Nhân viên đối soát |
| FLD-B-006 · Độ lớn chênh tiền | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Giá trị tuyệt đối của Δ trên đúng cặp. **VND không âm** | Δ xác định. Kế thừa lý do Δ chưa xác định | F03 1 | derived · 05 / 06 · Nhân viên đối soát |
| FLD-B-007 · Gross của cầu nối | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Chọn giá trị gross xác nhận đúng cặp/mô hình thu. **VND chính xác** | Áp dụng cầu nối. Thiếu hoặc tranh chấp cơ sở thì chưa dùng | F02 100000 | derived · 05/13 / 06/07 · Nhân viên đối soát |
| FLD-B-008 · Actual Net | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Chọn số net thực ghi tại phía P theo M trong demo. **VND chính xác** | Áp dụng cầu nối. Không dùng khoảng cách nguồn làm phí | F02 98500 | derived · 05/13 / 06/07 · Nhân viên đối soát |
| FLD-B-009 · Expected Net | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Gross − tổng phí đúng khoản + tổng J có dấu trong cặp. **VND chính xác** | Mô hình hợp lệ, đủ các khoản kể cả zero có chứng cứ. Chưa biết số hoặc giá trị khoản → chưa xác định | F02 98500 | derived · 05/06/07/13 / 01/04/07 · Nhân viên đối soát |
| FLD-B-010 · Residual | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | r = Expected Net − Actual Net tại cùng cặp/bản. **VND có dấu** | Cầu nối và hai số đủ căn cứ. Rút khi tranh chấp phụ thuộc, giữ đại lượng độc lập | F02 0; F06 chưa xác định | derived · 05/06/07/13 / 01/03 · Nhân viên đối soát |
| FLD-B-011 · Độ lớn residual | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Lấy độ lớn r theo cặp. **VND không âm** | r xác định. Kế thừa thiếu/ngoài của r | F02 0 | derived · 18 / 06 · Nhân viên đối soát |
| FLD-B-012 · Mức giải thích | ∅ / Outcome và Basis / chiều tiền · cặp trong snapshot | Theo BR-B-05: hồ sơ đủ và r=0; giải thích được phần có chứng từ còn dư; hồ sơ đủ nhưng không giải thích; hoặc thiếu/mâu thuẫn. **FULLY_EXPLAINED / PARTIALLY_EXPLAINED / UNEXPLAINED / INSUFFICIENT_EVIDENCE** | Khi đánh giá Amount & Fees của cầu nối. Thiếu chứng từ giữ INSUFFICIENT_EVIDENCE dù một giả thiết ra 0 | F02 FULLY_EXPLAINED; B26 thiếu căn cứ | derived · 06/07/13/14 / 01/03/07 · Nhân viên đối soát |

### Mốc nguồn

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-C-001 · Mốc so được, offset và độ chính xác | ∅ / Raw Occurrence / chiều Timing · mốc của một phía ở T | Giữ raw hai nguồn riêng; đặt từng mốc lên trục thời gian theo offset raw hoặc quy ước nguồn có chứng cứ, kiểm loại sự kiện và precision. **mốc kèm sự kiện, zone/offset, độ chính xác thực** | Khi diễn giải mốc đã nhận. Thiếu zone/sai lịch/khác sự kiện thì giữ raw và lý do, không điền giờ | C05 hai mốc +07:00 chính xác giây | derived · 04/08/13 / 02/06/08 · Chủ nguồn I/P |
| FLD-C-002 · Ngày nghiệp vụ từng phía | ∅ / Raw Occurrence / chiều Timing · mốc của một phía ở T | Rút ngày tại UTC+7 từ mốc đã diễn giải đúng phía; giữ cả hai ngày. **ngày lịch Asia/Ho_Chi_Minh** | Khi mốc đủ căn cứ xác định ngày. Chưa rõ thì giữ ngày nguồn quan sát; không tự xếp kỳ C | F18 I 30/11, P 01/12 | derived · 08/17 / 08 · Chủ nguồn I/P |

### Timing

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-C-003 · Chênh thời gian | ∅ / Outcome và Basis / chiều Timing · cặp × snapshot | T_P − T_I trên cùng trục; giữ hướng sớm/muộn. **giây có dấu** | Cặp được liên kết, cùng thanh toán, đủ zone và precision để xét biên. Ngoài miền khi chưa có cặp; thiếu căn cứ giữ mở | C07 −172800 | derived · 04/08/11/14 / 06/08 · Nhân viên đối soát |
| FLD-C-004 · Đánh giá ngưỡng giờ | ∅ / Outcome và Basis / chiều Timing · cặp × snapshot | So độ lớn Δt ≤172800 giây liên tục ở cả hai dấu. **trong / ngoài / thiếu; độ lớn giây** | Cặp cần đánh giá Timing. Thiếu không gắn T_OUT; độ lớn >172800 mới ngoài | C25 −172801 ngoài | derived · 08/14 / 08 · Nhân viên đối soát |

### Trạng thái, sáu chiều và kết luận

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-D-001 · Mapping và nghĩa trạng thái từng phía | ∅ / Outcome và Basis · phía × ghi nhận × T | Áp bảng MAP-D đúng nguồn, raw, sự kiện và version chứa T; lưu Mapping ID và nghĩa từng phía. **MAP-D-01–16, SUCCESS/FAILED/PENDING/CANCELLED/UNKNOWN** | Khi diễn giải trạng thái. Thiếu điều kiện hoặc xung đột → UNKNOWN; raw refunded tự nó chưa chứng minh O | D59 P pending rồi settled | derived · 04/09/13 / 06/07 · Nhân viên lập, chuyên viên rà |
| FLD-D-002 · Bằng chứng và kết quả từng chiều | ∅ / Outcome và Basis · đơn vị × chiều × snapshot | Tại một đơn vị × một chiều × một snapshot, ghi **một đánh giá** gồm tên chiều, kết quả/điều kiện, BR, raw/phiếu, vị trí và hiệu lực. Matching từ unit/phía thiếu, Duplicate từ X/L và tính nguyên vẹn, Source Status từ so sánh có hướng tại T với B khi cần, Amount từ raw/VND/Δ, Fees từ F/J/r và mức giải thích, Timing từ mốc/Δt. | Mỗi đơn vị có đủ sáu đánh giá thuộc sáu chiều khác nhau trong cùng snapshot. Với chiều thiếu căn cứ hoặc ngoài miền áp dụng, ghi tình trạng và căn cứ tương ứng. Khi chưa có cặp, giữ quan sát độc lập cấp dòng. | F06 r thiếu nhưng +172801 s độc lập | derived · 09/13/14/16 / 03/06/07/11 · Nhân viên lập, chuyên viên rà |
| FLD-D-003 · Nhánh DT áp dụng | ∅ / Outcome và Basis · đơn vị × snapshot (status riêng theo phía) | Sau kiểm hiệu lực chọn theo bảy bước 02 O → 01 Q → 03 X độc lập → 01 khoảng trống → 04 U → 05 F → 06 S; hai nhánh thành công yêu cầu các chiều khác đạt. **một DT và bước tại T** | Mỗi đơn vị đánh giá. Thiếu/chưa có quy ước theo nhánh giữ mở; giữ nguyên dấu hiệu độc lập | F06 DT-D-03 | derived · 09/10/14/15 / 03/09 · Nhân viên lập, chuyên viên rà |
| FLD-D-004 · Outcome | ∅ / Outcome và Basis · đơn vị × snapshot (status riêng theo phía) | Đọc kết quả duy nhất của bước DT đã chọn cho unit tại T. **RECONCILED/EXPLAINED/EXCEPTION/INCONCLUSIVE/OUT_OF_SCOPE** | Mỗi đơn vị. Giữ U/Q hoặc O theo DT; không suy từ primary | F06 EXCEPTION | derived · 15 / 09/11 · Nhân viên lập, chuyên viên rà |
| FLD-D-005 · Basis của outcome | ∅ / Outcome và Basis · đơn vị × snapshot (status riêng theo phía) | Truy đúng điều kiện quyết định tại T, giữ mọi chiều khác để rà. **tham chiếu chiều quyết định, dữ kiện/phiếu, BR và DT** | Mỗi outcome. Thiếu dữ kiện là basis giữ mở khi DT yêu cầu | F06 Timing quyết định X dù primary E_CONFLICT | derived · 14/15 / 07/11 · Nhân viên lập, chuyên viên rà |

### Vị trí reason

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-D-006 · Vị trí phát sinh reason | ∅ / Reason Occurrence · đơn vị × mã × vị trí trong snapshot | Áp điều kiện từng mã của danh mục D cho quan sát, giữ mọi vị trí phát sinh phân biệt và mức xác nhận tại T. **mã từ danh mục D, bậc, mức xác nhận, locator/phiếu/phía thiếu** | Khi có mã đủ điều kiện. Giữ câu hỏi và unit kể cả khi không có mã; lỗi dòng không chứng minh sai tiền cấp cặp | F20 A_VALUE ở P/7 và P/8 | derived · 13/15/16 / 02/11 · Chuyên viên rà |

### Reason và công việc rà

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-D-007 · Mã và mức xác nhận | ∅ / Reason · đơn vị × mã trong snapshot | Mỗi (đơn vị, mã, snapshot) ghi **một mã**, bậc, mức xác nhận và tập vị trí phân biệt của chính mã đó, kèm phiếu liên quan. Tập mã của đơn vị hình thành khi gom các giá trị này theo đơn vị và snapshot. | Khi có reason đủ điều kiện. Không suy mã từ thiếu primary | F20 có một giá trị A_VALUE dẫn về {P/7, P/8}; M_MULTI là một giá trị riêng của cùng đơn vị. | derived · 14/15/16/18 / 11 · Nhân viên ghi, chuyên viên rà |
| FLD-D-008 · Primary Reason | ∅ / Reason · mỗi đơn vị tại T | Bậc nhỏ nhất rồi thứ tự ASCII tăng khi cùng bậc. **0..1 mã theo đơn vị** | Khi có ít nhất một mã đủ điều kiện. 0 mã có thể hợp lệ; có mã mà thiếu primary là lỗi chi tiết cần rà | F20 M_MULTI | derived · 15/16/18 / 11 · Nhân viên ghi, chuyên viên rà |
| FLD-D-009 · Additional Reason | ∅ / Reason · mỗi đơn vị tại T | Giữ các mã còn lại sau primary, bảo toàn mức và nguồn. **tập mã và mọi vị trí** | Khi có mã bổ sung. Tập rỗng khi không có mã phụ; thiếu primary vẫn giữ tập quan sát | F06 T_OUT phụ | derived · 15/16 / 11 · Nhân viên ghi, chuyên viên rà |
| FLD-D-010 · Tình trạng công việc và câu hỏi | ∅ / Reason · phiếu rà × đơn vị tại T | Dẫn về đúng đơn vị, phía thiếu, vị trí và lời ghi của chuyên viên; chỉ ghi đã giải quyết khi có căn cứ. **phiếu rà gồm trạng thái ghi nhận, câu hỏi, chứng cứ còn cần** | Khi có việc rà hoặc thiếu căn cứ. Chưa có phiếu thì chờ rà; không tự gán người nhận, SLA hay xác nhận xử lý xong | F20 hỏi lại hai raw lỗi; D57 | derived · 13/15/16 / 11 · Nhân viên ghi, chuyên viên rà |

### Bản báo cáo

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-E-001 · Bản báo cáo và thành viên | ∅ / Business Summary · kỳ C × phạm vi × version tại T | Cố định tập unit theo chứng cứ kỳ, scope và snapshot; giữ Q/O và danh sách chưa phân kỳ riêng; liên kết bản trước và lý do thay đổi. **kỳ C, phạm vi, version, T, thành viên và nguồn nhận** | Mỗi báo cáo. Nguồn thiếu chỉ báo phần nhận. Phạm vi chồng lấn chưa chứng minh thành viên/version thì giữ riêng | F19 T0/T1; F24 báo riêng | derived · 10/14/15/17/18 / 01/09/10 · Nhân viên tổng hợp, BA rà |
| FLD-E-002 · Quần thể rà và ngoại lệ xác nhận | ∅ / Business Summary · kỳ C × phạm vi × version tại T | Confirmed Exceptions gồm X; Review Population gồm X và U trong I/Q; giữ đơn vị khi chưa có primary. **hai tập đơn vị có version** | Cùng bản/phạm vi. Giữ đơn vị thiếu primary trong đúng quần thể và công bố hạn chế phân bố | E40 Confirmed X1; Review X1/U1/Q1 | derived · 15/16/18 / 09/11 · Nhân viên tổng hợp, BA rà |
| FLD-E-005 · Độ đầy đủ nguồn | ∅ / Business Summary · phạm vi × version | Đối chiếu hai nguồn đã nhận với khai báo trong scope; kiểm cả bản/vị trí lỗi trước khi công bố. **tập dự kiến/đã nhận và xác nhận kỳ rỗng** | Mọi scope được báo cáo. Thiếu P chỉ công bố phần nhận; kỳ trống cần xác nhận riêng | F23 một nguồn trong hai | derived · 10/17 / 01/09 · Nhân viên tổng hợp, BA rà |

### Đóng góp chỉ tiêu

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-E-003 · Đóng góp hoặc loại khỏi đại lượng | ∅ / KPI Contribution · bản × đại lượng × thành viên đúng grain | Chọn miền theo định nghĩa KPI, kiểm tư cách và grain trước khi cộng. Truy cả thành viên bị loại, raw và phiếu. Đếm tập vị trí, khoản hoặc unit đúng chỉ tiêu. **tham chiếu đơn vị/gốc/khoản/cặp/vị trí, đủ/thiếu/ngoài, lý do và đại lượng chính xác** | Mỗi đại lượng ở từng version. Không suy số khoản thiếu từ số cặp thiếu; chưa xác minh tư cách chỉ ghi phần quan sát | F15 Δ: một thiếu, một ngoài; E40 U1 thiếu r | derived · 05/06/07/08/13/14/15/16/17/18 / 01/04/06/09/10/11 · Người lập Summary |
| FLD-E-004 · Điều kiện công bố | ∅ / KPI Contribution · bản × đại lượng | Xét nguồn nhận, kỳ, version, tập đủ/thiếu/ngoài và lý do theo đại lượng. Cất tử/mẫu chính xác, trình tỷ lệ đến hai chữ số; chặn hiển thị điểm giữa chưa chốt. **đầy đủ, một phần, chưa xác định, ngoài miền; giới hạn công bố** | Mỗi đại lượng/bản. Mẫu 0 chưa tính; có đối tượng nhưng toàn bộ thiếu thì tổng chưa xác định; tập áp dụng rỗng ghi tập rỗng, không mặc định 0 VND | E37/E43; W không phụ thuộc điểm giữa | derived · 10/14/17/18 / 01/09/10/11 · Người lập Summary |

### Thuộc tính bản khai

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-EV-013 · Kỳ đối soát C | ∅ / Assessment Snapshot / Reporting Scope · phạm vi × kỳ khai báo | Đọc định danh kỳ đối soát từ bản khai cho phạm vi; giữ danh sách chưa phân kỳ. **kỳ do BA/chủ nguồn khai** | Khi phân kỳ báo cáo. Thiếu kỳ giữ riêng; không tự lấy ngày I/P | F18 C tháng 12 | evidence · 17 / 09/10 · BA và chủ nguồn khai báo |
| FLD-EV-014 · Thời điểm chốt T | ∅ / Assessment Snapshot / Reporting Scope · lần rà × mốc chốt | Lấy T của lần rà từ khai báo; dùng so hiệu lực từng phiếu. **mốc nghiệp vụ có nghĩa tại scope** | Mọi snapshot. Thiếu T thì chưa hợp nhất hoặc chọn bản trạng thái | D59.a T=09:30 | evidence · 14/17 / 07/10 · BA và chủ nguồn khai báo |
| FLD-EV-015 · Phiên bản và bản tiền nhiệm | ∅ / Assessment Snapshot / Reporting Scope · lần rà × version | Đọc bản hiện hành và tham chiếu bản trước khi có từ hồ sơ đánh giá. **tham chiếu phiên bản chốt/cập nhật** | Mọi snapshot/version. Thiếu liên hệ thì giữ hai bản riêng | F19 T0/T1 | evidence · 14/17 / 10 · BA và chủ nguồn khai báo |

### Kiểm đủ occurrence

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-A-012 · Sổ rà raw và nhánh chưa gán | ∅ / Raw Occurrence / Source Traceability · vị trí raw nhận × snapshot | Phân hoạch toàn bộ raw nhận: đã gán đúng một candidate hoặc chưa gán với lý do (ranh giới lỗi, ngoài tập ứng viên có chứng từ, đang chờ quyết định gán). Vùng chưa tách được giữ tọa độ riêng; không đoán số occurrence. **locator, trạng thái gán, lý do, owner, phiếu, ảnh hưởng đầu ra** | Mọi export, kể cả lỗi hoặc còn tranh chấp. Thiếu lý do/vị trí → finding DQ-11. Chuyển rà phần nguồn; chưa xác nhận độ đủ hoặc KPI toàn kỳ bị ảnh hưởng | F11 hai P vẫn thuộc hai candidate; F23 thiếu nguồn chưa thể tuyên bố đủ | derived · 01/02/11/14/17 / 01/09/11 · Chủ nguồn và nhân viên đối soát |

## 5. Trường của bốn đầu ra

| Đầu ra · người sử dụng | Field ID dùng trực tiếp | Cách đọc |
|---|---|---|
| Reconciliation Results · Nhân viên đối soát | FLD-A-009, FLD-A-010, FLD-A-011, FLD-A-002, FLD-D-002, FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-001, FLD-D-003, FLD-D-004, FLD-D-005 | Một dòng nghiệp vụ theo unit trong snapshot. Từng chiều dẫn về vị trí; trường cấp cặp chỉ có giá trị khi lập được cặp. |
| Exception List · Chuyên viên rà | FLD-E-002, FLD-A-009, FLD-A-002, FLD-D-008, FLD-D-009, FLD-D-006, FLD-D-007, FLD-D-005, FLD-EV-001, FLD-A-011, FLD-D-010, FLD-A-012 | Đơn vị cần rà, các mã và vị trí là tập con có grain riêng. Mục raw chưa gán có phiếu rà nguồn riêng, chưa có outcome cấp unit. |
| Source Traceability · Cả hai vai trò | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012, FLD-A-009, FLD-A-002, FLD-D-002, FLD-D-003, FLD-D-005, FLD-EV-001 | Từ kết luận về tất cả vị trí, bản, phiếu hoặc phía thiếu. Truy cả đường không được gán candidate. |
| Business Summary · Nhân viên tổng hợp, BA/PO | FLD-EV-013, FLD-A-001, FLD-EV-014, FLD-EV-015, FLD-E-005, FLD-E-001, FLD-E-003, FLD-E-004, FLD-E-002, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 | Mỗi chỉ tiêu của một bản giữ danh sách thành viên đủ/thiếu/ngoài, điều kiện công bố và giới hạn. |

## 6. Trường và thành viên của 13 KPI

Đọc từng giá trị tại cùng kỳ C, scope, T và version. Trường KPI chứa cả kết quả và thành phần ghi trong miền giá trị. FLD-E-003 lưu tư cách và đường về từng thành viên; FLD-E-004 ghi mức công bố. Đối chiếu theo [KPI Dictionary đã duyệt](phase_2_kpi_dictionary.md). S/F/X lần lượt là RECONCILED/EXPLAINED/EXCEPTION; Uᵢ/Uq là INCONCLUSIVE trong I/Q, O ngoài phạm vi. Các tỷ lệ dưới đây dùng phần trăm khi công bố.

| Field ID · tên nghiệp vụ | Header / thực thể · grain | Định nghĩa · kiểu logic, đơn vị/miền | Khi bắt buộc · thiếu/sai | Ví dụ synthetic | Loại · BDR / DQ · owner |
|---|---|---|---|---|---|
| FLD-KPI-001 · KPI-01 Phân bố | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Đếm Ω, I/Q/O, cặp/nhóm/đơn lẻ và mỗi outcome. NΩ=S+F+X+Uᵢ+Uq+O; Nᵢ=S+F+X+Uᵢ. **số đếm đơn vị và danh sách thành viên** | Cùng bản, tập unit rời nhau. Kỳ trống xác nhận đếm 0; thiếu nguồn chỉ quan sát | E40 Ω=10, I=8, Q=1, O=1 | derived · 10/11/15/17/18 / 09/10 · Người lập Summary; BA kiểm |
| FLD-KPI-002 · KPI-02 Direct Rate A — bổ sung | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × S/Nᵢ, chỉ S ở tử. **tử, mẫu, %** | Mẫu dương và cùng tập I. Mẫu 0 không tính | E40 4/8=50,00% | derived · 15/18 / 09/10 · Người lập Summary; BA kiểm |
| FLD-KPI-003 · KPI-03 Successful Rate B — chính | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × (S+F)/Nᵢ. **tử, mẫu, %** | Mẫu dương và cùng tập I. Thiếu nguồn hoãn công bố toàn kỳ | E40 6/8=75,00% | derived · 15/18 / 01/09 · Người lập Summary; BA kiểm |
| FLD-KPI-004 · KPI-04 Resolved Rate C — chỉ dùng để so sánh | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × (S+F)/(S+F+X); ghi tập loại U và O. **tử, mẫu, %** | Có tập xác định, mẫu dương. Mẫu 0 chưa xác định | E40 6/7≈85,71% | derived · 15/18 / 09 · Người lập Summary; BA kiểm |
| FLD-KPI-005 · KPI-05 Exception Rate — chính | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × X/Nᵢ; nhiều reason vẫn một đơn vị X. **tử, mẫu, %** | Cùng tập I, mẫu dương. Mẫu 0 chưa xác định | E40 1/8=12,50% | derived · 15/16/18 / 09/11 · Người lập Summary; BA kiểm |
| FLD-KPI-006 · KPI-06 Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × Uᵢ/Nᵢ và khi nêu rõ toàn tập: 100 × (Uᵢ+Uq)/NΩ. Kiểm B+X/I+Uᵢ/I=100% trước làm tròn. **đếm Uᵢ/Uq, hai phân số và %** | Từng mẫu dương đúng quần thể. Q vẫn trong Ω; mẫu 0 chưa tính | E40 1/8 trong phạm vi, 2/10 toàn tập | derived · 10/15/18 / 09/10 · Người lập Summary; BA kiểm |
| FLD-KPI-007 · KPI-07 Phân bố mã | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Trong cùng version và quần thể đã chọn, P(c) đếm các đơn vị phân biệt có primary c; A(c) đếm các đơn vị phân biệt có c ở bất kỳ vai trò nào; V(c) đếm các bộ phân biệt (đơn vị, c, vị trí) của c. Báo riêng số đơn vị thiếu primary. **số đơn vị P(c), A(c), số vị trí V(c)** | Cố định Confirmed Exceptions hoặc Review Population. Có mã thiếu primary giữ lỗi; không mã vẫn có thể phải rà | F20 A_VALUE P=0/A=1/V=2 | derived · 15/16/18 / 04/11 · Người lập Summary; BA kiểm |
| FLD-KPI-008 · KPI-08 Tổng tiền quan sát và nghiệp vụ | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Cộng từng ghi nhận nguồn nhận diện được một lần vào tổng quan sát; tổng nghiệp vụ chỉ cộng ghi nhận có tư cách đã xác minh. Ghi hai danh sách riêng. **VND theo phía, chiều, gross/net và tiền tệ** | Tiền hợp lệ đúng miền; riêng từng cơ sở. Bản tranh chấp giữ các số quan sát riêng; chưa chọn số đại diện. Không cộng gross với net | E40 tám cặp: I gross 800005; P gross 500000; P net 297500 | derived · 05/13/18 / 02/04/06/07 · Người lập Summary; BA kiểm |
| FLD-KPI-009 · KPI-09 Chênh trực tiếp | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | ΣΔ và Σabs(Δ) trên cùng các cặp đủ điều kiện; cộng độ lớn từng cặp. **hai tổng VND, tập cặp** | So trực tiếp đủ. Cơ sở chưa biết: thiếu; khác cơ sở xác nhận: ngoài miền | F03 ΣΔ=0, Σabs(Δ)=2 | derived · 05/18 / 02/06 · Người lập Summary; BA kiểm |
| FLD-KPI-010 · KPI-10 Phí và điều chỉnh | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Cộng từng khoản xác nhận một lần, tách Fee/J và từng miền giao dịch, chiều, currency. Ghi độ phủ theo cặp nếu báo coverage cầu nối. **ΣFee, ΣJ VND, danh sách khoản** | Chỉ phần có chứng cứ. Chưa biết số khoản thiếu thì không đặt mẫu khoản. J=0 phải có căn cứ | E40 phí 2000, J=0 trên F1/F2 | derived · 06/07/13/18 / 04/07 · Người lập Summary; BA kiểm |
| FLD-KPI-011 · KPI-11 Residual và mức giải thích | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Cộng r và độ lớn riêng trên cặp cầu nối đủ; ghi cặp thiếu và bốn mức giải thích. **Σr, Σabs(r) VND; đếm cặp theo mức/coverage** | Theo tập cầu nối tại T. Giữ r thiếu ngoài tổng phần đủ, nêu số cặp chịu ảnh hưởng | E40 Σr=Σabs(r)=0 trên 2/3 | derived · 05/06/07/13/18 / 01/07 · Người lập Summary; BA kiểm |
| FLD-KPI-012 · KPI-12 Timing | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | Trên L (các cặp liên kết hợp lệ trong phạm vi KPI), ba số đếm chính là trong cửa sổ (abs(Δt) ≤ 172800 giây), ngoài cửa sổ và thiếu căn cứ so sánh. Δt = T_P − T_I. H = số trong + số ngoài. Hai bình quân và max là chỉ tiêu bổ sung. Trên cùng H thành viên trong cùng snapshot, xuất tổng có dấu ΣΔt, tổng độ lớn Σabs(Δt), trung bình có dấu ΣΔt/H, trung bình độ lớn Σabs(Δt)/H và max abs(Δt), đều tính bằng giây. Lấy độ lớn trên từng cặp trước khi cộng. **các số đếm, H, hai tổng, hai trung bình, max độ lớn và độ phủ** | Hai mốc so được để vào H. H=0 thì không có trung bình hoặc cực đại; còn đếm phần thiếu | W/E40 có 7 trong/1 ngoài/0 thiếu, H=8; hai tổng cùng 172801 giây, hai trung bình cùng 21600,125 giây, max độ lớn 172801 giây. | derived · 08/14/18 / 06/08 · Người lập Summary; BA kiểm |
| FLD-KPI-013 · KPI-13 Coverage từng đại lượng | ∅ / Business Summary / KPI Contribution · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) | 100 × n_đủ/(n_đủ+n_thiếu); ghi danh sách và lý do từng thành viên, cùng grain tử/mẫu. **n_đủ, n_thiếu, n_ngoài; tử/mẫu, %** | Theo từng miền và bản. Mẫu 0 không thể tính; không dùng số quan sát để lấp số thiếu | F15 Δ: 0/1/1 → 0/1; E40 r: 2/3 | derived · 17/18 / 01/06/09/11 · Người lập Summary; BA kiểm |

## 7. Chỉ mục BDR, owner, Mapping ID và OQ

Mỗi Field ID có đúng một mapping tạo trường. Một trường có thể là input của nhiều mapping tiếp theo. Cột OQ chỉ số mục cần tra nếu dữ kiện liên quan vướng giới hạn. Owner/điều kiện gỡ chặn nghiệp vụ nằm ở §7 [Field Mapping](phase_3_field_mapping.md).

| BDR | Field ID liên quan |
|---|---|
| BDR-01 · Danh tính nguồn | FLD-I-001, FLD-P-001, FLD-SRC-001, FLD-SRC-002, FLD-A-003, FLD-A-004, FLD-A-007, FLD-A-008, FLD-A-012 |
| BDR-02 · Lần xuất hiện | FLD-SRC-001, FLD-SRC-002, FLD-SRC-003, FLD-EV-003, FLD-A-003, FLD-A-005, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-012 |
| BDR-03 · Reference | FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-009, FLD-A-011 |
| BDR-04 · Sự kiện | FLD-EV-004, FLD-EV-005, FLD-B-002, FLD-B-005, FLD-C-001, FLD-C-003, FLD-D-001 |
| BDR-05 · Số tiền | FLD-I-003, FLD-I-004, FLD-P-003, FLD-P-004, FLD-EV-005, FLD-B-001, FLD-B-002, FLD-B-003, FLD-B-005, FLD-B-006, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-E-003, FLD-KPI-008, FLD-KPI-009, FLD-KPI-011 |
| BDR-06 · Phí | FLD-EV-006, FLD-B-003, FLD-B-009, FLD-B-010, FLD-B-012, FLD-E-003, FLD-KPI-010, FLD-KPI-011 |
| BDR-07 · Điều chỉnh | FLD-EV-007, FLD-B-004, FLD-B-009, FLD-B-010, FLD-B-012, FLD-E-003, FLD-KPI-010, FLD-KPI-011 |
| BDR-08 · Thời gian | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-C-001, FLD-C-002, FLD-C-003, FLD-C-004, FLD-E-003, FLD-KPI-012 |
| BDR-09 · Trạng thái nguồn | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-D-001, FLD-D-002, FLD-D-003 |
| BDR-10 · Phạm vi | FLD-EV-011, FLD-A-001, FLD-A-008, FLD-A-009, FLD-A-010, FLD-A-011, FLD-D-003, FLD-E-001, FLD-E-004, FLD-KPI-001, FLD-KPI-006, FLD-E-005 |
| BDR-11 · Quan hệ ghép | FLD-A-008, FLD-A-009, FLD-A-011, FLD-B-005, FLD-C-003, FLD-KPI-001, FLD-A-012 |
| BDR-12 · Phân loại lặp | FLD-EV-003, FLD-EV-004, FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006, FLD-A-007 |
| BDR-13 · Bằng chứng | FLD-SRC-003, FLD-EV-001, FLD-EV-003, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-012, FLD-A-003, FLD-A-005, FLD-B-003, FLD-B-004, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-B-012, FLD-C-001, FLD-D-001, FLD-D-002, FLD-D-006, FLD-D-010, FLD-E-003, FLD-KPI-008, FLD-KPI-010, FLD-KPI-011 |
| BDR-14 · Lần đánh giá | FLD-A-002, FLD-B-005, FLD-B-012, FLD-C-003, FLD-C-004, FLD-D-002, FLD-D-003, FLD-D-005, FLD-D-007, FLD-E-001, FLD-E-003, FLD-E-004, FLD-KPI-012, FLD-EV-014, FLD-EV-015, FLD-A-012 |
| BDR-15 · Đơn vị và kết quả | FLD-A-009, FLD-A-010, FLD-D-003, FLD-D-004, FLD-D-005, FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-E-001, FLD-E-002, FLD-E-003, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007 |
| BDR-16 · Lý do ngoại lệ | FLD-EV-012, FLD-D-002, FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-D-010, FLD-E-002, FLD-E-003, FLD-KPI-005, FLD-KPI-007 |
| BDR-17 · Báo cáo | FLD-EV-011, FLD-A-001, FLD-A-002, FLD-C-002, FLD-E-001, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-013, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005, FLD-A-012 |
| BDR-18 · Chỉ tiêu | FLD-B-011, FLD-D-007, FLD-D-008, FLD-E-001, FLD-E-002, FLD-E-003, FLD-E-004, FLD-KPI-001, FLD-KPI-002, FLD-KPI-003, FLD-KPI-004, FLD-KPI-005, FLD-KPI-006, FLD-KPI-007, FLD-KPI-008, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013 |

| Field ID | Owner | Mapping tạo trường | OQ liên quan theo phạm vi |
|---|---|---|---|
| FLD-I-001 | Chủ nguồn I | FM-A-01 | 08/11–13 |
| FLD-I-002 | Chủ nguồn I | FM-A-02 | 08/11–13 |
| FLD-I-003 | Chủ nguồn I | FM-B-01 | 08/11–13 |
| FLD-I-004 | Chủ nguồn I | FM-B-02 | 08/11–13 |
| FLD-I-005 | Chủ nguồn I | FM-D-01 | 08/11–13 |
| FLD-I-006 | Chủ nguồn I | FM-C-01 | 08/11–13 |
| FLD-P-001 | Chủ nguồn P | FM-A-03 | 08/11–13 |
| FLD-P-002 | Chủ nguồn P | FM-A-04 | 08/11–13 |
| FLD-P-003 | Chủ nguồn P | FM-B-03 | 08/11–13 |
| FLD-P-004 | Chủ nguồn P | FM-B-04 | 08/11–13 |
| FLD-P-005 | Chủ nguồn P | FM-D-02 | 08/11–13 |
| FLD-P-006 | Chủ nguồn P | FM-C-02 | 08/11–13 |
| FLD-SRC-001 | Chủ nguồn I/P | FM-A-05 | 08/11 |
| FLD-SRC-002 | Chủ nguồn I/P | FM-A-06 | 08/11 |
| FLD-SRC-003 | Chủ nguồn I/P | FM-A-07 | 08/11 |
| FLD-EV-001 | Người xác nhận của phiếu; BA rà hiệu lực | FM-A-08 | 01–03/07/08/10–13 |
| FLD-EV-002 | Hai chủ nguồn I/P | FM-A-09 | 01–03/07/08/10–13 |
| FLD-EV-003 | Chủ phía xuất | FM-A-10 | 01–03/07/08/10–13 |
| FLD-EV-004 | Chủ nguồn sự kiện | FM-A-11 | 01–03/07/08/10–13 |
| FLD-EV-005 | Chủ nguồn xác nhận phép so | FM-A-12 | 01–03/07/08/10–13 |
| FLD-EV-006 | Chủ nguồn phí | FM-A-13 | 01–03/07/08/10–13 |
| FLD-EV-007 | Chủ nguồn điều chỉnh | FM-A-14 | 01–03/07/08/10–13 |
| FLD-EV-008 | Chủ nguồn I | FM-A-15 | 01–03/07/08/10–13 |
| FLD-EV-009 | Chủ nguồn P | FM-A-16 | 01–03/07/08/10–13 |
| FLD-EV-010 | Người xác nhận nghiệp vụ của ca | FM-A-17 | 01–03/07/08/10–13 |
| FLD-EV-011 | Chủ nguồn và BA | FM-A-18 | 01–03/07/08/10–13 |
| FLD-EV-012 | Chuyên viên rà | FM-A-19 | 01–03/07/08/10–13 |
| FLD-A-001 | BA cùng chủ nguồn | FM-A-20 | 07/08/10 |
| FLD-A-002 | BA cùng chủ nguồn | FM-A-21 | 07/08/10 |
| FLD-A-003 | Chủ nguồn xác minh; nhân viên đối soát ghi | FM-A-22 | 08/11 |
| FLD-A-004 | Chủ nguồn xác minh; nhân viên đối soát ghi | FM-A-23 | 08/11 |
| FLD-A-005 | Chủ nguồn xác minh; nhân viên đối soát ghi | FM-A-24 | 08/11 |
| FLD-A-006 | Chủ nguồn xác minh; nhân viên đối soát ghi | FM-A-25 | 08/11 |
| FLD-A-007 | Nhân viên đối soát | FM-A-26 | 08/11 |
| FLD-A-008 | Nhân viên đối soát | FM-A-27 | 08/11 |
| FLD-A-009 | Nhân viên đối soát | FM-A-28 | 07/11 |
| FLD-A-010 | Nhân viên đối soát | FM-A-29 | 07/11 |
| FLD-A-011 | Nhân viên đối soát | FM-A-30 | 07/11 |
| FLD-B-001 | Chủ I/P xác nhận, nhân viên đối soát sử dụng | FM-B-05 | 08/12 |
| FLD-B-002 | Chủ I/P xác nhận, nhân viên đối soát sử dụng | FM-B-06 | 08/12 |
| FLD-B-003 | Chủ nguồn thu/điều chỉnh | FM-B-07 | 08/12 |
| FLD-B-004 | Chủ nguồn thu/điều chỉnh | FM-B-08 | 08/12 |
| FLD-B-005 | Nhân viên đối soát | FM-B-09 | 08/12 |
| FLD-B-006 | Nhân viên đối soát | FM-B-10 | 08/12 |
| FLD-B-007 | Nhân viên đối soát | FM-B-11 | 08/12 |
| FLD-B-008 | Nhân viên đối soát | FM-B-12 | 08/12 |
| FLD-B-009 | Nhân viên đối soát | FM-B-13 | 08/12 |
| FLD-B-010 | Nhân viên đối soát | FM-B-14 | 08/12 |
| FLD-B-011 | Nhân viên đối soát | FM-B-15 | 08/12 |
| FLD-B-012 | Nhân viên đối soát | FM-B-16 | 08/12 |
| FLD-C-001 | Chủ nguồn I/P | FM-C-03 | 10/13 |
| FLD-C-002 | Chủ nguồn I/P | FM-C-04 | 10/13 |
| FLD-C-003 | Nhân viên đối soát | FM-C-05 | 13 |
| FLD-C-004 | Nhân viên đối soát | FM-C-06 | 13 |
| FLD-D-001 | Nhân viên lập, chuyên viên rà | FM-D-03 | 01–03/08 |
| FLD-D-002 | Nhân viên lập, chuyên viên rà | FM-D-04 | 01–03/08 |
| FLD-D-003 | Nhân viên lập, chuyên viên rà | FM-D-05 | 01–03/08 |
| FLD-D-004 | Nhân viên lập, chuyên viên rà | FM-D-06 | 01–03/08 |
| FLD-D-005 | Nhân viên lập, chuyên viên rà | FM-D-07 | 01–03/08 |
| FLD-D-006 | Chuyên viên rà | FM-D-08 | 04–06/08 |
| FLD-D-007 | Nhân viên ghi, chuyên viên rà | FM-D-09 | 04–06 |
| FLD-D-008 | Nhân viên ghi, chuyên viên rà | FM-D-10 | 04–06 |
| FLD-D-009 | Nhân viên ghi, chuyên viên rà | FM-D-11 | 04–06 |
| FLD-D-010 | Nhân viên ghi, chuyên viên rà | FM-D-12 | 04–06 |
| FLD-E-001 | Nhân viên tổng hợp, BA rà | FM-E-01 | 07–10 |
| FLD-E-002 | Nhân viên tổng hợp, BA rà | FM-E-02 | 07–10 |
| FLD-E-003 | Người lập Summary | FM-E-03 | 07–10/12/13 |
| FLD-E-004 | Người lập Summary | FM-E-04 | 07–10/12/13 |
| FLD-KPI-001 | Người lập Summary; BA kiểm | FM-E-05 | 07–10 |
| FLD-KPI-002 | Người lập Summary; BA kiểm | FM-E-06 | 07–10 |
| FLD-KPI-003 | Người lập Summary; BA kiểm | FM-E-07 | 07–10 |
| FLD-KPI-004 | Người lập Summary; BA kiểm | FM-E-08 | 07–10 |
| FLD-KPI-005 | Người lập Summary; BA kiểm | FM-E-09 | 07–10 |
| FLD-KPI-006 | Người lập Summary; BA kiểm | FM-E-10 | 07–10 |
| FLD-KPI-007 | Người lập Summary; BA kiểm | FM-E-11 | 07–10 |
| FLD-KPI-008 | Người lập Summary; BA kiểm | FM-E-12 | 07–10 |
| FLD-KPI-009 | Người lập Summary; BA kiểm | FM-E-13 | 07–10 |
| FLD-KPI-010 | Người lập Summary; BA kiểm | FM-E-14 | 07–10 |
| FLD-KPI-011 | Người lập Summary; BA kiểm | FM-E-15 | 07–10 |
| FLD-KPI-012 | Người lập Summary; BA kiểm | FM-E-16 | 07–10 |
| FLD-KPI-013 | Người lập Summary; BA kiểm | FM-E-17 | 07–10 |
| FLD-EV-013 | BA và chủ nguồn khai báo | FM-E-18 | 07/10 |
| FLD-EV-014 | BA và chủ nguồn khai báo | FM-E-19 | 07/10 |
| FLD-EV-015 | BA và chủ nguồn khai báo | FM-E-20 | 07/10 |
| FLD-E-005 | Nhân viên tổng hợp, BA rà | FM-E-21 | 07–10 |
| FLD-A-012 | Chủ nguồn và nhân viên đối soát | FM-A-31 | 07/08/11 |
