# TASK-002A — Kịch bản UAT nghiệp vụ

**TASK-002A · DONE.** PO HUMAN UAT ACCEPT TASK-002A, ngày 09/12/2026, tại «PAYRECON — CLOSE TASK-002A & IMPLEMENT TASK-002B (DRAFT)», mục 1–3. ChatGPT Reviewer xác nhận FINAL REVIEW PASS. AI Verification 17/17 PASS. PO nghiệm thu cấp task. Các ô PENDING trong phần A lưu trạng thái từng ca tại lần trình UAT. Chưa có bằng chứng PO chấm từng ca riêng.

## Bảng HUMAN UAT dành cho PO

Ưu tiên rà A01, A06, A08, A10, A11, A13, A15, A16 và A17. Bảng bao phủ cả 17 ca. Mỗi vị trí nguồn thuộc riêng ca ghi ở đầu dòng. PASS ghi nhận quan sát của AI khớp kỳ vọng khi đối chiếu đầu vào và chứng cứ. PO ghi kết quả riêng sau khi tái hiện.

| Ca và tình huống | Đầu vào và chứng cứ giả lập | Kỳ vọng theo quyết định PO | AI kiểm tra trên giấy và quan sát | Vị trí nguồn, chứng từ | HUMAN UAT |
|---|---|---|---|---|---|
| A01 · Một ứng viên hợp lệ mỗi phía | I1(i1,R) · P1(p1,R). Chứng từ hệ mã chung H. | Liên kết I1–P1, giữ căn cứ H. Kết quả thanh toán chờ B–D. | PASS · H xác nhận mã R chung, mỗi bên một ứng viên, không có mâu thuẫn. Liên kết I1–P1. | I1, P1 | PENDING |
| A02 · Chỉ có phía nội bộ | I1(i1,R) · P trống. H. Đã rà toàn bộ nguồn P của ca. | I1 còn mở. Chưa thấy đối tác cho R trong phạm vi rà. | PASS · Kiểm tra hết P của ca, không thấy R của I1. | I1, P trống | PENDING |
| A03 · Chỉ có phía đối tác | I trống · P1(p1,R). H. Đã rà toàn bộ nguồn I của ca. | P1 còn mở. Chưa thấy nội bộ cho R trong phạm vi rà. | PASS · Kiểm tra hết I của ca, không thấy R của P1. | I trống, P1 | PENDING |
| A04 · Thiếu mã nhận diện | I1(i1,∅) · P1(p1,R). H chỉ xác nhận ý nghĩa mã có giá trị. | Thiếu mã I1. Chưa xác lập cặp hoặc kết luận hai dòng không liên quan. | PASS · I1 thiếu mã. H không cung cấp khóa để nối P1. | I1, P1 | PENDING |
| A05 · Một nội bộ, nhiều đối tác | I1(i1,R) · P1(p1,R), P2(p2,R). H. Chưa có bằng chứng giải quyết cạnh tranh. | 1:2, giữ mở cả nhóm. Không chọn P1 hay P2. | PASS · I1 có hai lựa chọn P1/P2, giữ cả hai. | I1, P1, P2 | PENDING |
| A06 · Nhiều nội bộ, một đối tác | I1(i1,R), I2(i2,R) · P1(p1,R). H. Cả hai dòng nội bộ là ứng viên. | 2:1, chưa chọn cặp, thứ tự đọc không đổi kết quả. | PASS · Đảo I1 và I2 vẫn có hai lựa chọn cho P1. | I1, I2, P1 | PENDING |
| A07 · Nhiều ứng viên hai phía | I1(i1,R), I2(i2,R) · P1(p1,R), P2(p2,R). H. Chưa có căn cứ tách nhóm. | 2:2, giữ cả bốn ghi nhận để rà, không ghép theo vị trí. | PASS · Bốn ghi nhận tạo nhóm 2:2, chưa xác định được cặp. | I1, I2, P1, P2 | PENDING |
| A08 · Một ghi nhận xuất hiện lại | I1(i1,R), I2(i1,R) · P1(p1,R). H. Phiếu L8 xác nhận hai lần nhận cùng bản gốc G, dòng 7 nguyên vẹn. | Nội bộ có hai lần xuất hiện và một ứng viên theo DEC-006. Liên kết G/7 với P1, giữ I1 và I2. | PASS · L8 xác nhận I1 và I2 cùng G/7 nguyên vẹn, không có dữ kiện đối nghịch. Một ứng viên I liên kết P1, hai lần nhận còn truy được. | I1, I2, P1, G/7, L8 | PENDING |
| A09 · Transaction ID lặp trong một nguồn | I1(i7,R), I2(i7,R) · P1(p1,R). H. Hai dòng có cùng Transaction ID, không có chứng từ nguồn gốc hoặc sự kiện. | Nêu lặp Transaction ID. Chưa phân loại hoặc giảm số ứng viên, còn cạnh tranh 2:1. | PASS · i7 xuất hiện hai lần, thiếu chứng từ gốc và sự kiện. Giữ cạnh tranh 2:1. | I1, I2, P1 | PENDING |
| A10 · Trùng thực sự có chứng từ | I1(i1,R), I2(i2,R) · P1(p1,R). H. Hai dòng gốc khác nhau. Phiếu X10 dẫn cả hai đến sự kiện S10 và xác nhận đơn vị ghi thừa một lần. | Phân loại trùng thực sự. Giữ cả hai ứng viên nội bộ và X10, chưa chọn dòng liên kết P1 hoặc quyết định KPI. | PASS · X10 xác nhận cùng S10 và ghi thừa. Nhóm trùng vẫn còn hai ứng viên I, không chọn đại diện cho P1. | I1, I2, P1, X10 | PENDING |
| A11 · Nhiều giao dịch hợp lệ dùng chung mã | I1(i1,R), I2(i2,R) · P1(p1,R). H. Phiếu X11a và X11b xác nhận hai sự kiện độc lập tương ứng I1 và I2. | Hai giao dịch riêng dù cùng R. P1 còn hai ứng viên, chưa chọn cặp. | PASS · X11a và X11b xác nhận hai sự kiện. Hai ứng viên I được giữ riêng, P1 chưa ghép. | I1, I2, P1, X11a, X11b | PENDING |
| A12 · Không phân biệt được ba loại lặp | I1(i1,R), I2(i1,R) · P1(p1,R), mỗi dòng 500 VND. H. Chỉ có mã và tiền, thiếu nguồn gốc lần nhận và chứng từ sự kiện. | Cả ba khả năng để mở. Giữ hai ứng viên, chưa chọn cặp hoặc xử lý KPI. | PASS · Cùng mã và 500 VND chưa phân biệt được ba khả năng, hai ứng viên I còn mở. | I1, I2, P1 | PENDING |
| A13 · Bảo toàn mã dạng chuỗi | I1(i1,0012) · P1(p1,0012), P2(p2,12). H. Mã có ý nghĩa nguyên văn. Các dòng trong ca độc lập. | Chỉ liên kết I1–P1. P2 mang mã 12 chưa thấy nội bộ tương ứng. Mọi số 0 đầu còn nguyên. | PASS · So nguyên văn cho đúng một cặp 0012. Với 12 chỉ có P2. | I1, P1, P2 | PENDING |
| A14 · Cùng tiền không đủ ghép | I1(i1,R), 500 VND · P1(p1,S), 500 VND. H. Không có chứng từ chung khác. | Không xác lập cặp. R chỉ thấy nội bộ, S chỉ thấy đối tác trong ca. | PASS · R khác S dù cùng 500 VND. Từng mã chỉ xuất hiện ở một phía. | I1, P1 | PENDING |
| A15 · Ranh giới liên kết và kết quả cuối | I1(i1,R), 500 VND · P1(p1,R), 490 VND. H. Một ứng viên mỗi phía, chưa có quyết định so tiền, phí hay thời gian. | Liên kết I1–P1. Chưa kết luận thành công, nguyên nhân phí hoặc phân loại cuối. | PASS · I1–P1 đủ điều kiện nhận diện. Giá trị gốc 500/490 VND vẫn cần B–D xem xét. | I1, P1 | PENDING |
| A16 · Mã trùng văn bản nhưng hệ mã chưa xác minh | I1(i1,R) · P1(p1,R). Thiếu H. Hai bên có thể đặt mã độc lập. | Một dòng mỗi phía nhưng chưa đủ căn cứ ghép, cần xác minh hệ mã. | PASS · Đếm được 1:1 nhưng thiếu H, giữ mở liên kết. | I1, P1 | PENDING |
| A17 · Lần nhận sau có thay đổi | I1(i1,R), 500 VND · I2(i1,R), 510 VND · P1(p1,R). H. Phiếu L17 chỉ xác nhận hai lần gửi, không xác nhận bản sau nguyên vẹn. | Ghi nhận thay đổi 500 thành 510 VND và thiếu căn cứ về nội dung nguyên vẹn. Giữ cả hai lần xuất hiện để rà, chưa chọn cặp. | PASS · I2 ghi 510 VND thay cho 500 VND ở I1. L17 chỉ chứng minh hai lần gửi, thiếu chứng cứ về cùng ghi nhận nguyên vẹn và căn cứ giải thích thay đổi. Giữ cả hai để rà. | I1, I2, P1, L17 | PENDING |

## Cách tái hiện

Mỗi ca là một phạm vi đối chiếu riêng. I và P lần lượt là nguồn nội bộ và nguồn đối tác. I1, I2, P1, P2 chỉ vị trí ghi nhận trong ca, ví dụ A08/I2 là lần xuất hiện thứ hai ở nguồn nội bộ của A08. Trong ngoặc là (Transaction ID, reference_id) nguyên văn dưới dạng chuỗi. ∅ là thiếu mã. R và S là hai mã khác nhau. H biểu thị quy ước nghiệp vụ của hai nguồn giả lập được PO duyệt xác nhận hệ mã chung trong phạm vi ca. Các điều kiện nêu trong ca là toàn bộ bằng chứng giả lập dùng khi kiểm tra. Khi thiếu H, ca ghi rõ. Các phiếu L, X và bản gốc G chỉ có giá trị theo nội dung mô tả tại ca.

Cho từng ca, đọc dữ kiện và điều kiện tiên quyết, áp dụng bước kiểm tra, đối chiếu kết quả và lần ngược về tất cả vị trí nguồn được liệt kê. Kiểm tra riêng phần chưa thể kết luận, việc giữ lại dòng và căn cứ chọn hoặc giữ mở cặp. Bảng nghiệm thu ghi quan sát của lần kiểm tra lại và kết quả so với kỳ vọng. PO thực hiện lại trong HUMAN UAT.

### UAT-A01 · Một ứng viên hợp lệ mỗi phía

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Một ứng viên hợp lệ mỗi phía. |
| BR và Decision | BR-A-01 · DEC-002 |
| Đầu vào giả lập | I1(i1,R) · P1(p1,R) |
| Điều kiện tiên quyết | Chứng từ hệ mã chung H. |
| Bước kiểm tra | Đếm ứng viên từng phía, so mã và kiểm tra nghi vấn. |
| Kỳ vọng theo BR đã duyệt | Liên kết I1–P1, giữ căn cứ H. Kết quả thanh toán chờ B–D. |
| Truy vết trong ca | I1, P1 |
| HUMAN UAT | PENDING |

### UAT-A02 · Chỉ có phía nội bộ

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Chỉ có phía nội bộ. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R) · P trống |
| Điều kiện tiên quyết | H. Đã rà toàn bộ nguồn P của ca. |
| Bước kiểm tra | Kiểm tra R ở cả hai nguồn và giới hạn lần rà. |
| Kỳ vọng theo BR đã duyệt | I1 còn mở. Chưa thấy đối tác cho R trong phạm vi rà. |
| Truy vết trong ca | I1, P trống |
| HUMAN UAT | PENDING |

### UAT-A03 · Chỉ có phía đối tác

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Chỉ có phía đối tác. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I trống · P1(p1,R) |
| Điều kiện tiên quyết | H. Đã rà toàn bộ nguồn I của ca. |
| Bước kiểm tra | Kiểm tra R ở cả hai nguồn, xác định phía thiếu. |
| Kỳ vọng theo BR đã duyệt | P1 còn mở. Chưa thấy nội bộ cho R trong phạm vi rà. |
| Truy vết trong ca | I trống, P1 |
| HUMAN UAT | PENDING |

### UAT-A04 · Thiếu mã nhận diện

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Thiếu mã nhận diện. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,∅) · P1(p1,R) |
| Điều kiện tiên quyết | H chỉ xác nhận ý nghĩa mã có giá trị. |
| Bước kiểm tra | Đọc nguyên văn hai mã, kiểm tra căn cứ nối I1. |
| Kỳ vọng theo BR đã duyệt | Thiếu mã I1. Chưa xác lập cặp hoặc kết luận hai dòng không liên quan. |
| Truy vết trong ca | I1, P1 |
| HUMAN UAT | PENDING |

### UAT-A05 · Một nội bộ, nhiều đối tác

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Một nội bộ, nhiều đối tác. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R) · P1(p1,R), P2(p2,R) |
| Điều kiện tiên quyết | H. Chưa có bằng chứng giải quyết cạnh tranh. |
| Bước kiểm tra | Liệt kê hai khả năng của I1, kiểm tra bằng chứng chọn cặp. |
| Kỳ vọng theo BR đã duyệt | 1:2, giữ mở cả nhóm. Không chọn P1 hay P2. |
| Truy vết trong ca | I1, P1, P2 |
| HUMAN UAT | PENDING |

### UAT-A06 · Nhiều nội bộ, một đối tác

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Nhiều nội bộ, một đối tác. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R), I2(i2,R) · P1(p1,R) |
| Điều kiện tiên quyết | H. Cả hai dòng nội bộ là ứng viên. |
| Bước kiểm tra | Liệt kê các khả năng của P1, đảo thứ tự đọc I1/I2. |
| Kỳ vọng theo BR đã duyệt | 2:1, chưa chọn cặp, thứ tự đọc không đổi kết quả. |
| Truy vết trong ca | I1, I2, P1 |
| HUMAN UAT | PENDING |

### UAT-A07 · Nhiều ứng viên hai phía

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Nhiều ứng viên hai phía. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R), I2(i2,R) · P1(p1,R), P2(p2,R) |
| Điều kiện tiên quyết | H. Chưa có căn cứ tách nhóm. |
| Bước kiểm tra | Đếm theo từng phía và thử giải thích việc ghép theo thứ tự. |
| Kỳ vọng theo BR đã duyệt | 2:2, giữ cả bốn ghi nhận để rà, không ghép theo vị trí. |
| Truy vết trong ca | I1, I2, P1, P2 |
| HUMAN UAT | PENDING |

### UAT-A08 · Một ghi nhận xuất hiện lại

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Một ghi nhận xuất hiện lại. |
| BR và Decision | BR-A-01, BR-A-03 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i1,R), I2(i1,R) · P1(p1,R) |
| Điều kiện tiên quyết | H. Phiếu L8 xác nhận hai lần nhận cùng bản gốc G, dòng 7 nguyên vẹn. |
| Bước kiểm tra | Lần I1 và I2 về G/7, so bằng chứng L8, đếm lần xuất hiện rồi đếm ứng viên. |
| Kỳ vọng theo BR đã duyệt | Nội bộ có hai lần xuất hiện và một ứng viên theo DEC-006. Liên kết G/7 với P1, giữ I1 và I2. |
| Truy vết trong ca | I1, I2, P1, G/7, L8 |
| HUMAN UAT | PENDING |

### UAT-A09 · Transaction ID lặp trong một nguồn

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Transaction ID lặp trong một nguồn. |
| BR và Decision | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i7,R), I2(i7,R) · P1(p1,R) |
| Điều kiện tiên quyết | H. Hai dòng có cùng Transaction ID, không có chứng từ nguồn gốc hoặc sự kiện. |
| Bước kiểm tra | Kiểm tra dấu hiệu lặp i7, tìm căn cứ về bản gốc hoặc sự kiện. |
| Kỳ vọng theo BR đã duyệt | Nêu lặp Transaction ID. Chưa phân loại hoặc giảm số ứng viên, còn cạnh tranh 2:1. |
| Truy vết trong ca | I1, I2, P1 |
| HUMAN UAT | PENDING |

### UAT-A10 · Trùng thực sự có chứng từ

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Trùng thực sự có chứng từ. |
| BR và Decision | BR-A-02, BR-A-04 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i1,R), I2(i2,R) · P1(p1,R) |
| Điều kiện tiên quyết | H. Hai dòng gốc khác nhau. Phiếu X10 dẫn cả hai đến sự kiện S10 và xác nhận đơn vị ghi thừa một lần. |
| Bước kiểm tra | Đối chiếu X10 với từng dòng và kiểm tra có căn cứ chọn dòng liên kết hay không. |
| Kỳ vọng theo BR đã duyệt | Phân loại trùng thực sự. Giữ cả hai ứng viên nội bộ và X10, chưa chọn dòng liên kết P1 hoặc quyết định KPI. |
| Truy vết trong ca | I1, I2, P1, X10 |
| HUMAN UAT | PENDING |

### UAT-A11 · Nhiều giao dịch hợp lệ dùng chung mã

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Nhiều giao dịch hợp lệ dùng chung mã. |
| BR và Decision | BR-A-02, BR-A-04 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i1,R), I2(i2,R) · P1(p1,R) |
| Điều kiện tiên quyết | H. Phiếu X11a và X11b xác nhận hai sự kiện độc lập tương ứng I1 và I2. |
| Bước kiểm tra | Đối chiếu từng chứng từ, rồi rà ứng viên của P1. |
| Kỳ vọng theo BR đã duyệt | Hai giao dịch riêng dù cùng R. P1 còn hai ứng viên, chưa chọn cặp. |
| Truy vết trong ca | I1, I2, P1, X11a, X11b |
| HUMAN UAT | PENDING |

### UAT-A12 · Không phân biệt được ba loại lặp

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Không phân biệt được ba loại lặp. |
| BR và Decision | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i1,R), I2(i1,R) · P1(p1,R), mỗi dòng 500 VND |
| Điều kiện tiên quyết | H. Chỉ có mã và tiền, thiếu nguồn gốc lần nhận và chứng từ sự kiện. |
| Bước kiểm tra | Thử lần lượt tiêu chí nhập lại, ghi thừa, sự kiện độc lập. Ghi bằng chứng còn thiếu. |
| Kỳ vọng theo BR đã duyệt | Cả ba khả năng để mở. Giữ hai ứng viên, chưa chọn cặp hoặc xử lý KPI. |
| Truy vết trong ca | I1, I2, P1 |
| HUMAN UAT | PENDING |

### UAT-A13 · Bảo toàn mã dạng chuỗi

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Bảo toàn mã dạng chuỗi. |
| BR và Decision | BR-A-01, BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,0012) · P1(p1,0012), P2(p2,12) |
| Điều kiện tiên quyết | H. Mã có ý nghĩa nguyên văn. Các dòng trong ca độc lập. |
| Bước kiểm tra | So chuỗi nguyên văn, kiểm tra cả P2 sau khi nhận diện cặp. |
| Kỳ vọng theo BR đã duyệt | Chỉ liên kết I1–P1. P2 mang mã 12 chưa thấy nội bộ tương ứng. Mọi số 0 đầu còn nguyên. |
| Truy vết trong ca | I1, P1, P2 |
| HUMAN UAT | PENDING |

### UAT-A14 · Cùng tiền không đủ ghép

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Cùng tiền không đủ ghép. |
| BR và Decision | BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R), 500 VND · P1(p1,S), 500 VND |
| Điều kiện tiên quyết | H. Không có chứng từ chung khác. |
| Bước kiểm tra | So mã, sau đó xét liệu số tiền có cung cấp căn cứ nhận diện đã đề xuất hay không. |
| Kỳ vọng theo BR đã duyệt | Không xác lập cặp. R chỉ thấy nội bộ, S chỉ thấy đối tác trong ca. |
| Truy vết trong ca | I1, P1 |
| HUMAN UAT | PENDING |

### UAT-A15 · Ranh giới liên kết và kết quả cuối

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Ranh giới liên kết và kết quả cuối. |
| BR và Decision | BR-A-01 · DEC-002 |
| Đầu vào giả lập | I1(i1,R), 500 VND · P1(p1,R), 490 VND |
| Điều kiện tiên quyết | H. Một ứng viên mỗi phía, chưa có quyết định so tiền, phí hay thời gian. |
| Bước kiểm tra | Xác định cặp, nêu dữ kiện khác biệt và phần chờ B–D. |
| Kỳ vọng theo BR đã duyệt | Liên kết I1–P1. Chưa kết luận thành công, nguyên nhân phí hoặc phân loại cuối. |
| Truy vết trong ca | I1, P1 |
| HUMAN UAT | PENDING |

### UAT-A16 · Mã trùng văn bản nhưng hệ mã chưa xác minh

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Mã trùng văn bản nhưng hệ mã chưa xác minh. |
| BR và Decision | BR-A-01, BR-A-02 · DEC-002 |
| Đầu vào giả lập | I1(i1,R) · P1(p1,R) |
| Điều kiện tiên quyết | Thiếu H. Hai bên có thể đặt mã độc lập. |
| Bước kiểm tra | Kiểm tra nguồn chứng minh ý nghĩa chung trước khi dùng số ứng viên. |
| Kỳ vọng theo BR đã duyệt | Một dòng mỗi phía nhưng chưa đủ căn cứ ghép, cần xác minh hệ mã. |
| Truy vết trong ca | I1, P1 |
| HUMAN UAT | PENDING |

### UAT-A17 · Lần nhận sau có thay đổi

| Thuộc tính | Nội dung |
|---|---|
| Mục tiêu | Lần nhận sau có thay đổi. |
| BR và Decision | BR-A-02, BR-A-03, BR-A-05 · DEC-002, DEC-006 |
| Đầu vào giả lập | I1(i1,R), 500 VND · I2(i1,R), 510 VND · P1(p1,R) |
| Điều kiện tiên quyết | H. Phiếu L17 chỉ xác nhận hai lần gửi, không xác nhận bản sau nguyên vẹn. |
| Bước kiểm tra | So hai nội dung và phạm vi xác nhận của L17, kiểm tra khả năng giảm số ứng viên. |
| Kỳ vọng theo BR đã duyệt | Ghi nhận thay đổi 500 thành 510 VND và thiếu căn cứ về nội dung nguyên vẹn. Giữ cả hai lần xuất hiện để rà, chưa chọn cặp. |
| Truy vết trong ca | I1, I2, P1, L17 |
| HUMAN UAT | PENDING |

## Lịch sử trước khi PO duyệt quy tắc · Kiểm tra DRAFT của AI · 09/12/2026

Đã rà trên giấy từng ca theo các BR đề xuất, kiểm tra các vị trí nguồn và liên kết BR/UAT trên hai tệp. Mọi dòng giả lập đều có dẫn chiếu. Kết quả dưới đây thuộc bước TEST của AI. HUMAN UAT từng ca chờ PO.

| UAT | Quan sát khi áp dụng DRAFT |
|---|---|
| UAT-A01 | H và hai dòng duy nhất cho một cặp I1–P1. |
| UAT-A02 | Từ I1 chỉ được phía P chưa thấy trong ca. |
| UAT-A03 | Từ P1 chỉ được phía I chưa thấy trong ca. |
| UAT-A04 | I1 thiếu mã, P1 vẫn được giữ để rà. |
| UAT-A05 | Một mã dẫn đến hai lựa chọn P, không có chứng từ chọn một. |
| UAT-A06 | Đổi thứ tự hai dòng I vẫn giữ hai ứng viên. |
| UAT-A07 | Đếm lại được 2:2, không dựng hai cặp theo vị trí. |
| UAT-A08 | L8 quy I1 và I2 về G/7. Hai lần nhận, một ứng viên I đối với P1. |
| UAT-A09 | i7 lặp, không có bằng chứng phân loại, vẫn thấy cả I1/I2. |
| UAT-A10 | X10 xác nhận cùng S10 và ghi thừa. Cả hai dòng còn truy được, chưa xác định cặp. |
| UAT-A11 | X11a/b chứng minh hai sự kiện, P1 vẫn có hai ứng viên. |
| UAT-A12 | Cả ba cách giải thích còn mở dù mã và tiền trùng. |
| UAT-A13 | Đọc nguyên văn tạo cặp 0012 duy nhất. P2 mang mã 12 vẫn còn. |
| UAT-A14 | Hai khoản 500 VND có mã R/S, không thiết lập cặp. |
| UAT-A15 | Có liên kết qua R nhưng 500/490 VND chưa xác định kết quả cuối. |
| UAT-A16 | Thiếu H nên số dòng 1:1 chưa cho phép nối hai mã R. |
| UAT-A17 | Hai số tiền khác nhau, L17 chưa xác nhận nguyên vẹn, không giảm số ứng viên. |

## TASK-002B · Amount & Fees · DONE

**CHG-014 · TASK-002B DONE · 09/12/2026.** PO HUMAN UAT ACCEPT TASK-002B có điều kiện theo «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 1–5. Reviewer: REVIEW PASS WITH CLARIFICATION. REV-B-05 đã ghi vào DEC-004 và BR-B-04/05. Kiểm tra hồi quy B01–B25 đạt 25/25, B26 đạt, đủ điều kiện đóng theo chỉ dẫn PO. Kết quả từng ca là kiểm tra AI, PO nghiệm thu cấp task. Bàn giao kết quả tiền, phần dư, nhóm còn mở và chứng từ cho C–E. Các ô PENDING của bảng CHG-013 lưu trạng thái từng ca khi trình nghiệm thu.

**CHG-013 · 09/12/2026.** Sau DRAFT REVIEW PASS, PO duyệt DEC-003/004. AI đã tái hiện 23 ca cũ và hai ca biên mới trên giấy. Bảng dưới ghi kỳ vọng theo quyết định, quan sát của AI và ô HUMAN UAT riêng. PO có thể bắt đầu từ B01, B24–25, B04–07, B09, B18–19, B21–22.

**Cách đọc và tái hiện từng ca.** Cặp số trong cột nguồn là tiền gốc ở Bxx/I1 và Bxx/P1, tính bằng đồng VND trừ khi nêu rõ. B18 có thêm B18/P2 bằng 100000. Mỗi ca độc lập. Ngoài B18, giả định A đã xác lập cặp hợp lệ, còn đủ truy vết. Phiếu giả lập Bxx/M xác nhận cùng sự kiện, đơn vị, ý nghĩa và chiều, hai bên cùng gross khi ghi M. M ở B13 xác nhận 0 thực, B23 xác nhận hai khoản âm cùng chiều. Dấu ? biểu thị M thiếu căn cứ gross/net. USD nghĩa là P ghi USD. “Trái chiều” nghĩa là M xác nhận I/P khác chiều.

Với F hoặc J, M xác nhận I là gross, P là net, cùng giao dịch thu, cùng đơn vị, chiều và mô hình N=G−F+J. Phiếu Bxx/F hoặc Bxx/J nếu có xác nhận đúng sự kiện, giá trị và dấu theo cột chứng cứ. Khoản còn lại được M xác nhận bằng 0. B06 chỉ xác nhận phần phí đã biết, chưa đủ hồ sơ cho phần còn lại. F:? và J:? là thiếu phiếu tương ứng. B07 có F1/F2 xung đột. B21 có hai dẫn chiếu đến cùng F1. B22 có bộ chứng từ đầy đủ xác nhận phí và điều chỉnh đều bằng 0.

**Bảng HUMAN UAT.** Với từng ca, tra Bxx/I1, Bxx/P1 (và P2 nếu có), chứng từ Bxx/M và phiếu F/J tương ứng. Kiểm tra căn cứ liên kết và cơ sở so, thực hiện phép tính bằng số nguyên VND, đối chiếu kỳ vọng với quan sát. Nếu căn cứ thiếu hoặc mâu thuẫn, dừng ở phép tính hợp lệ cuối cùng. Trong nhóm gross/net, “quan sát” chỉ G−P; ký hiệu r chỉ Residual. PASS thuộc lần kiểm tra AI, tất cả ca chờ PO.

| ID và mục tiêu | BR / Decision | Nguồn I1 / P1 | Chứng từ | Công thức áp dụng | Kỳ vọng đã duyệt | Quan sát của AI | AI | HUMAN UAT |
|---|---|---|---|---|---|---|---|---|
| UAT-B01 · Bằng nhau trên cùng cơ sở | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 100000 | M | Δ=I−P, d=abs(Δ) | Δ/d=0/0 VND, đạt | 100000−(100000)=0, d=0. Đạt. | PASS | PENDING |
| UAT-B02 · Nội bộ lớn hơn | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 99000 | M | Δ=I−P, d=abs(Δ) | Δ/d=1000/1000 VND, không đạt | 100000−(99000)=1000, d=1000. Không đạt. | PASS | PENDING |
| UAT-B03 · Nội bộ nhỏ hơn | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 99000 / 100000 | M | Δ=I−P, d=abs(Δ) | Δ/d=-1000/1000 VND, không đạt | 99000−(100000)=-1000, d=1000. Không đạt. | PASS | PENDING |
| UAT-B04 · Phí giải thích đủ | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:5000 | G−F+J=N dự kiến, r=N dự kiến−P | FULLY_EXPLAINED:0 | Quan sát 5000, 500000−5000+(0)=495000, dư 0 VND. Chứng từ xác nhận đúng khoản. | PASS | PENDING |
| UAT-B05 · Thiếu chứng từ phí | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:? | G−P quan sát, dừng trước r | INSUFFICIENT_EVIDENCE | Quan sát 5000 VND. Thiếu phiếu phí. Chưa tính dư. | PASS | PENDING |
| UAT-B06 · Phí giải thích một phần | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:3000 | G−F+J=N dự kiến, r=N dự kiến−P | PARTIALLY_EXPLAINED:2000 | Quan sát 5000, 500000−3000+(0)=497000, dư 2000 VND. Phí đã chứng minh chỉ giải thích 3000 VND. | PASS | PENDING |
| UAT-B07 · Chứng từ mâu thuẫn | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:3000/5000 | G−P quan sát, dừng trước r | INSUFFICIENT_EVIDENCE | Quan sát 5000 VND. Hai phiếu ghi 3000 và 5000 cho cùng phí. Chưa tính dư. | PASS | PENDING |
| UAT-B08 · Chưa rõ gross/net | BR-B-01 · DEC-003 | 100000 / 99000 | ? | Dừng ở BR-B-01 | Giữ mở · gross/net | Giữ nguyên I/P. Thiếu căn cứ so sánh: gross/net. | PASS | PENDING |
| UAT-B09 · Bằng số, chưa rõ cơ sở | BR-B-01 · DEC-003 | 100000 / 100000 | ? | Dừng ở BR-B-01 | Giữ mở · gross/net | Giữ nguyên I/P. Thiếu căn cứ so sánh: gross/net. | PASS | PENDING |
| UAT-B10 · Khác tiền tệ | BR-B-01 · DEC-003 | 100000 / 100000 | USD | Dừng ở BR-B-01 | Giữ mở · tiền tệ | Giữ nguyên I/P. Thiếu căn cứ so sánh: tiền tệ. | PASS | PENDING |
| UAT-B11 · Thiếu tiền | BR-B-01 · DEC-003 | ∅ / 100000 | M | Dừng ở BR-B-01 | Giữ mở · thiếu I | Giữ nguyên I/P. Thiếu căn cứ so sánh: thiếu I. | PASS | PENDING |
| UAT-B12 · Giá trị không hợp lệ | BR-B-01 · DEC-003 | 10O000 / 100000 | M | Dừng ở BR-B-01 | Giữ mở · I không hợp lệ | Giữ nguyên I/P. Thiếu căn cứ so sánh: I không hợp lệ. | PASS | PENDING |
| UAT-B13 · Giá trị 0 có căn cứ | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 0 / 0 | M | Δ=I−P, d=abs(Δ) | Δ/d=0/0 VND, đạt | 0−(0)=0, d=0. Đạt. | PASS | PENDING |
| UAT-B14 · Trái chiều | BR-B-01 · DEC-003 | -100000 / 100000 | trái chiều | Dừng ở BR-B-01 | Giữ mở · trái chiều | Giữ nguyên I/P. Thiếu căn cứ so sánh: trái chiều. | PASS | PENDING |
| UAT-B15 · Lệch 99 VND | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9901 | M | Δ=I−P, d=abs(Δ) | Δ/d=99/99 VND, không đạt | 10000−(9901)=99, d=99. Không đạt. | PASS | PENDING |
| UAT-B16 · Lệch 100 VND | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9900 | M | Δ=I−P, d=abs(Δ) | Δ/d=100/100 VND, không đạt | 10000−(9900)=100, d=100. Không đạt. | PASS | PENDING |
| UAT-B17 · Lệch 101 VND | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9899 | M | Δ=I−P, d=abs(Δ) | Δ/d=101/101 VND, không đạt | 10000−(9899)=101, d=101. Không đạt. | PASS | PENDING |
| UAT-B18 · Cặp còn cạnh tranh | BR-B-01 · DEC-003 | 100000 / 100000 | 1:N | Dừng ở BR-B-01 | Giữ mở · chưa liên kết | Giữ nguyên I/P. Thiếu căn cứ so sánh: chưa liên kết. | PASS | PENDING |
| UAT-B19 · Điều chỉnh tăng có chứng từ | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 501000 | J:+1000 | G−F+J=N dự kiến, r=N dự kiến−P | FULLY_EXPLAINED:0 | Quan sát -1000, 500000−0+(1000)=501000, dư 0 VND. Chứng từ xác nhận đúng khoản. | PASS | PENDING |
| UAT-B20 · Điều chỉnh thiếu chứng từ | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 501000 | J:? | G−P quan sát, dừng trước r | INSUFFICIENT_EVIDENCE | Quan sát -1000 VND. Thiếu phiếu điều chỉnh. Chưa tính dư. | PASS | PENDING |
| UAT-B21 · Hai chứng từ dẫn cùng phí | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:5000×1 | G−F+J=N dự kiến, r=N dự kiến−P | FULLY_EXPLAINED:0 | Quan sát 5000, 500000−5000+(0)=495000, dư 0 VND. Hai phiếu cùng F1, tính một lần. | PASS | PENDING |
| UAT-B22 · Không có khoản giải thích | BR-B-01, BR-B-04, BR-B-05 · DEC-003/004 | 500000 / 495000 | F:0 | G−F+J=N dự kiến, r=N dự kiến−P | UNEXPLAINED:5000 | Quan sát 5000, 500000−0+(0)=500000, dư 5000 VND. M xác nhận F=J=0. | PASS | PENDING |
| UAT-B23 · Hai số âm cùng chiều có căn cứ | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | -100000 / -99000 | M | Δ=I−P, d=abs(Δ) | Δ/d=-1000/1000 VND, không đạt | -100000−(-99000)=-1000, d=1000. Không đạt. | PASS | PENDING |
| UAT-B24 · Biên +1 VND | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 99999 | M | Δ=I−P, d=abs(Δ) | Δ/d=1/1 VND, không đạt | 100000−(99999)=1, d=1. Không đạt. | PASS | PENDING |
| UAT-B25 · Biên −1 VND | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 100000 / 100001 | M | Δ=I−P, d=abs(Δ) | Δ/d=-1/1 VND, không đạt | 100000−(100001)=-1, d=1. Không đạt. | PASS | PENDING |

### UAT-B26 · Xem lại phí đã xác nhận

| Mục | Ghi nhận |
|---|---|
| Quy tắc và phê duyệt | BR-B-04, BR-B-05 · DEC-004 · REV-B-05 · Product Owner · 09/12/2026 · «PAYRECON — FINALIZE REV-B-05, CLOSE TASK-002B & IMPLEMENT TASK-002C (DRAFT)», mục 3–5. |
| Nguồn và bằng chứng | B26/I1 gross 500000 VND, B26/P1 net 495000 VND, cặp đã liên kết. M xác nhận mô hình thu. F1 ban đầu xác nhận phí 5000. F2 ghi 3000 cho cùng khoản. Không có căn cứ ưu tiên. J0 độc lập xác nhận điều chỉnh bằng 0. |
| Kỳ vọng | Xem lại F1, không dùng F1 hay F2 như phí đã xác nhận. Giữ J0, I1, P1, M, F1, F2. INSUFFICIENT_EVIDENCE. |
| Quan sát trên giấy | Thử giả thiết F1 cho dư 0 và F2 cho dư 2000 VND. Đây là hai kết quả giả định. Không có Residual được xác nhận. Mâu thuẫn chỉ ở phí, J0 vẫn có căn cứ. Không chọn chứng từ mới nhất hoặc phương án dư 0. |
| AI Verification | PASS · bảo toàn phần độc lập và truy được cả hai phiếu tranh chấp. |
| HUMAN UAT | Chỉ có quyết định nghiệm thu có điều kiện cấp task của PO. Chưa có kết quả PO riêng cho B26. |

### Lịch sử DRAFT · B15–B17

Trước CHG-013, AI thử A (đúng từng đồng), B (100 VND) và C (1% trên 10000 VND). Các kết quả dưới đây thuộc lần so sánh phương án. Kỳ vọng vận hành thay đổi theo quyết định PO chọn A tại DEC-003. B15–B17 đều còn chênh lệch theo ngưỡng 0 VND.

| Ca lịch sử | BR / Decision | I/P | Chứng từ | Kỳ vọng khi thử phương án | Quan sát DRAFT |
|---|---|---|---|---|---|
| UAT-B15 · Dưới biên | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9901 | M | A ngoài, B/C trong biên. | d=99 <100, 100d=9900 <10000. |
| UAT-B16 · Đúng biên | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9900 | M | A ngoài, B/C trong biên kể cả tại điểm bằng. | d=100 =100, 100d=10000 đúng biên. |
| UAT-B17 · Trên biên | BR-B-01, BR-B-02, BR-B-03 · DEC-003 | 10000 / 9899 | M | A/B/C ngoài biên. | d=101 >100, 100d=10100 >10000. |

## TASK-002C · Timing · DONE

**CHG-016 · TASK-002C DONE.** PO HUMAN UAT ACCEPT TASK-002C — 09/12/2026, mục 1 và 3 của «PAYRECON — CLOSE TASK-002C & IMPLEMENT TASK-002D (DRAFT)». ChatGPT Reviewer xác nhận FINAL REVIEW PASS. PO nghiệm thu cấp task. AI Verification C01–C25 đạt 25/25. Bảng kiểm từng ca lưu trạng thái tại lần trình, chưa có kết quả PO riêng từng ca.

**CHG-015 · 09/12/2026.** PO phê duyệt DEC-005, phương án B. AI đã kiểm tra lại C01–C23 và thử C24–C25. Kỳ vọng hiện hành áp dụng biên đối xứng 172800 giây. Bảng DRAFT cuối mục lưu kết quả thử A/B/C trước quyết định.

### Bảng HUMAN UAT trên giấy

Mỗi ca là một phạm vi giả lập. I1, P1 và phiếu M thuộc cùng ID. Trừ ngoại lệ ghi ở từng dòng, DEC-002/006 xác lập cặp; M xác nhận cùng sự kiện thanh toán, offset nguồn và độ chính xác giây. Truy nguồn theo cột cuối. Kiểm tra sự kiện, múi giờ và độ chính xác trước khi tính. Khi đủ căn cứ, đưa về cùng trục, tính P−I và so trị tuyệt đối với 172800, giữ nguyên giá trị nguồn. Khi thiếu căn cứ, giữ mở và ghi lý do cần rà. PASS chỉ biểu thị quan sát AI khớp kỳ vọng. PO ghi kết quả HUMAN UAT sau khi tái hiện.

Ưu tiên dãy biên C25, C07, C24, C01, C04, C05, C06; sau đó rà C08, C14, C16–17, C19–23 về múi giờ, ngữ nghĩa, độ chính xác, kỳ và quan hệ với Amount & Fees.

| Ca và tình huống | BR · DEC-005 | I1 nguồn | P1 nguồn | Chứng từ / điều kiện | Kỳ vọng đã duyệt | Quan sát thực tế | AI | Nguồn cần đối chiếu | HUMAN UAT |
|---|---|---|---|---|---|---|---|---|---|
| UAT-C01 · Cùng mốc | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=0 s, d_t=0 s ≤ 172800. | PASS | C01/I1, P1, M | PENDING |
| UAT-C02 · Đối tác muộn | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T11:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=3600 s, d_t=3600 s ≤ 172800. | PASS | C02/I1, P1, M | PENDING |
| UAT-C03 · Đối tác sớm | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T09:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=-3600 s, d_t=3600 s ≤ 172800. | PASS | C03/I1, P1, M | PENDING |
| UAT-C04 · Dưới biên | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T09:59:59+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=172799 s, d_t=172799 s ≤ 172800. | PASS | C04/I1, P1, M | PENDING |
| UAT-C05 · Đúng biên dương | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=172800 s, d_t=172800 s ≤ 172800. | PASS | C05/I1, P1, M | PENDING |
| UAT-C06 · Trên biên | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Ngoài ngưỡng | Δt=172801 s, d_t=172801 s > 172800. | PASS | C06/I1, P1, M | PENDING |
| UAT-C07 · Đúng biên âm | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-02T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=-172800 s, d_t=172800 s ≤ 172800. | PASS | C07/I1, P1, M | PENDING |
| UAT-C08 · Khác múi giờ | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T03:00:00Z | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=0 s, d_t=0 s ≤ 172800. Hai biểu diễn cùng 03:00:00Z. | PASS | C08/I1, P1, M | PENDING |
| UAT-C09 · Thiếu múi giờ | BR-C-01, BR-C-02 | 2026-12-04T10:00:00 | 2026-12-04T10:00:00 | Không có chứng từ múi giờ của hai nguồn. | Chưa đủ căn cứ đánh giá | Không có chứng từ múi giờ của hai nguồn. Giữ nguồn, để trống Δt và d_t. | PASS | C09/I1, P1, M | PENDING |
| UAT-C10 · Thiếu giờ nội bộ | BR-C-01, BR-C-02 | ∅ | 2026-12-04T10:00:00+07:00 | Dòng I1 thiếu thời điểm. | Chưa đủ căn cứ đánh giá | Dòng I1 thiếu thời điểm. Giữ nguồn, để trống Δt và d_t. | PASS | C10/I1, P1, M | PENDING |
| UAT-C11 · Thiếu giờ đối tác | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 | ∅ | Thiếu thời điểm P1 dù có dòng P1. | Chưa đủ căn cứ đánh giá | Thiếu thời điểm P1 dù có dòng P1. Giữ nguồn, để trống Δt và d_t. | PASS | C11/I1, P1, M | PENDING |
| UAT-C12 · Thiếu cả hai | BR-C-01, BR-C-02 | ∅ | ∅ | Không có thời điểm ở cả hai dòng. | Chưa đủ căn cứ đánh giá | Không có thời điểm ở cả hai dòng. Giữ nguồn, để trống Δt và d_t. | PASS | C12/I1, P1, M | PENDING |
| UAT-C13 · Giá trị sai | BR-C-01, BR-C-02 | 2026-02-30T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | Ngày 30/02 không hợp lệ. | Chưa đủ căn cứ đánh giá | Ngày 30/02 không hợp lệ. Giữ nguồn, để trống Δt và d_t. | PASS | C13/I1, P1, M | PENDING |
| UAT-C14 · Khác sự kiện | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M xác nhận I là thanh toán, P là quyết toán. | Chưa đủ căn cứ đánh giá | M xác nhận I là thanh toán, P là quyết toán. Giữ nguồn, để trống Δt và d_t. | PASS | C14/I1, P1, M | PENDING |
| UAT-C15 · Qua nửa đêm | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-12-04T23:59:59+07:00 | 2026-12-05T00:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=2 s, d_t=2 s ≤ 172800. Qua ngày nghiệp vụ. | PASS | C15/I1, P1, M | PENDING |
| UAT-C16 · Qua tháng | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-11-30T23:59:59+07:00 | 2026-12-01T00:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=2 s, d_t=2 s ≤ 172800. Từ 30/11 sang 01/12 theo UTC+7; kỳ KPI chưa xác định. | PASS | C16/I1, P1, M | PENDING |
| UAT-C17 · Chỉ có ngày | BR-C-01, BR-C-02, BR-C-04 | 2026-12-04 | 2026-12-06 | M chỉ xác nhận ngày địa phương, thiếu giờ để xét biên. | Chưa đủ căn cứ đánh giá | M chỉ xác nhận ngày địa phương, thiếu giờ để xét biên. Giữ nguồn, để trống Δt và d_t. | PASS | C17/I1, P1, M | PENDING |
| UAT-C18 · Cặp chưa ghép | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | Nhóm 1:2 có P1/P2 cùng giờ, chưa xác lập cặp. | Chưa đủ căn cứ đánh giá | Nhóm 1:2 có P1/P2 cùng giờ, chưa xác lập cặp. Giữ nguồn, để trống Δt và d_t. | PASS | C18/I1, P1, M, P2 | PENDING |
| UAT-C19 · Chứng từ mâu thuẫn | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M1 xác nhận giờ P là +07, M2 xác nhận UTC cho cùng trị số đồng hồ P. Chưa xác định chứng từ hiệu lực. | Chưa đủ căn cứ đánh giá | M1 xác nhận giờ P là +07, M2 xác nhận UTC cho cùng trị số đồng hồ P. Chưa xác định chứng từ hiệu lực. Giữ nguồn, để trống Δt và d_t. | PASS | C19/I1, P1, M, M1/M2 | PENDING |
| UAT-C20 · Khớp tiền, lệch giờ | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:01+07:00 | B xác nhận d tiền = 0. | Ngoài ngưỡng | Δt=172801 s, d_t=172801 s > 172800. Giữ riêng kết quả tiền. | PASS | C20/I1, P1, M | PENDING |
| UAT-C21 · Khớp giờ, lệch tiền | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | B xác nhận d tiền = 1 VND. | Trong ngưỡng | Δt=0 s, d_t=0 s ≤ 172800. Giữ riêng kết quả tiền. | PASS | C21/I1, P1, M | PENDING |
| UAT-C22 · Chưa thấy phía đối tác trong kỳ | BR-C-01, BR-C-04 | 2026-12-04T10:00:00+07:00 | ∅ | Chỉ có I1 trong kỳ, thiếu cả dòng đối tác. Phạm vi rà chưa bao phủ kỳ sau. | Chưa đủ căn cứ đánh giá | Chỉ có I1 trong kỳ, thiếu cả dòng đối tác. Phạm vi rà chưa bao phủ kỳ sau. Giữ nguồn, để trống Δt và d_t. | PASS | C22/I1, phạm vi kỳ; thiếu dòng P | PENDING |
| UAT-C23 · Chưa rõ sự kiện | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M không xác nhận ý nghĩa mốc P1. | Chưa đủ căn cứ đánh giá | M không xác nhận ý nghĩa mốc P1. Giữ nguồn, để trống Δt và d_t. | PASS | C23/I1, P1, M | PENDING |
| UAT-C24 · -172799 giây | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-02T10:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Trong ngưỡng | Δt=-172799 s, d_t=172799 s ≤ 172800. | PASS | C24/I1, P1, M | PENDING |
| UAT-C25 · -172801 giây | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-02T09:59:59+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | Ngoài ngưỡng | Δt=-172801 s, d_t=172801 s > 172800. | PASS | C25/I1, P1, M | PENDING |

### Lịch sử CHG-014 · Kết quả DRAFT trước khi duyệt DEC-005

**09/12/2026 · Kiểm tra tính nhất quán trên giấy.** Tại thời điểm kiểm tra DRAFT, DEC-005 còn PROPOSED. Trong bảng, Đ là trong ngưỡng phương án, L là ngoài ngưỡng phương án. Thứ tự luôn là A chính xác, B đối xứng ≤48h, C có hướng từ 0 đến +48h. PASS là kết quả kiểm tra DRAFT của AI; HUMAN UAT chờ PO.

**Đầu vào và bước tái hiện từng dòng.** Mỗi ID là một phạm vi riêng. Hai cột I1/P1 giữ chuỗi nguồn giả lập nguyên văn, phiếu M cùng ID mô tả ngữ nghĩa và zone. Trừ ngoại lệ ghi tại dòng, A xác nhận cặp hợp lệ, M xác nhận hai mốc thanh toán, offset nguồn và độ chính xác giây. Truy Cxx/I1, Cxx/P1 và Cxx/M; C18 còn P2, C19 còn M1/M2, C22 chỉ có I1. (1) Kiểm tra cặp, bằng chứng và giá trị. (2) Khi đủ căn cứ, đưa lên cùng trục, lấy P−I bằng giây và so ba toán tử. (3) Đối chiếu ngày địa phương và kết quả tiền riêng nếu có. (4) Ghi quan sát, kiểm lại kỳ vọng. Với ca thiếu căn cứ, để trống phép tính.

| UAT và mục tiêu | BR · DEC-005 | I1 | P1 | Chứng từ/điều kiện | Kỳ vọng PROPOSED · Δt, A/B/C | Quan sát thực tế trên giấy | AI | HUMAN UAT |
|---|---|---|---|---|---|---|---|---|
| UAT-C01 · Cùng mốc | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 0 s · Đ/Đ/Đ | Δt=0 s, d_t=0 s · Đ/Đ/Đ | PASS | PENDING |
| UAT-C02 · Đối tác muộn | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T11:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 3600 s · L/Đ/Đ | Δt=3600 s, d_t=3600 s · L/Đ/Đ | PASS | PENDING |
| UAT-C03 · Đối tác sớm | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T09:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | -3600 s · L/Đ/L | Δt=-3600 s, d_t=3600 s · L/Đ/L | PASS | PENDING |
| UAT-C04 · Dưới biên | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T09:59:59+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172799 s · L/Đ/Đ | Δt=172799 s, d_t=172799 s · L/Đ/Đ | PASS | PENDING |
| UAT-C05 · Đúng biên dương | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172800 s · L/Đ/Đ | Δt=172800 s, d_t=172800 s · L/Đ/Đ | PASS | PENDING |
| UAT-C06 · Trên biên | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 172801 s · L/L/L | Δt=172801 s, d_t=172801 s · L/L/L | PASS | PENDING |
| UAT-C07 · Đúng biên âm | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-02T10:00:00+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | -172800 s · L/Đ/L | Δt=-172800 s, d_t=172800 s · L/Đ/L | PASS | PENDING |
| UAT-C08 · Khác múi giờ | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T03:00:00Z | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 0 s · Đ/Đ/Đ | Δt=0 s, d_t=0 s · Đ/Đ/Đ. Cả hai là 03:00:00Z. | PASS | PENDING |
| UAT-C09 · Thiếu múi giờ | BR-C-01, BR-C-02 | 2026-12-04T10:00:00 | 2026-12-04T10:00:00 | Không có chứng từ múi giờ của hai nguồn. | A/B/C giữ mở; không tính Δt. | Không có chứng từ múi giờ của hai nguồn. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C10 · Thiếu giờ nội bộ | BR-C-01, BR-C-02 | ∅ | 2026-12-04T10:00:00+07:00 | Thiếu I1. | A/B/C giữ mở; không tính Δt. | Thiếu I1. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C11 · Thiếu giờ đối tác | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 | ∅ | Thiếu thời điểm P1 dù có dòng P1. | A/B/C giữ mở; không tính Δt. | Thiếu thời điểm P1 dù có dòng P1. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C12 · Thiếu cả hai | BR-C-01, BR-C-02 | ∅ | ∅ | Không có thời điểm ở cả hai dòng. | A/B/C giữ mở; không tính Δt. | Không có thời điểm ở cả hai dòng. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C13 · Giá trị sai | BR-C-01, BR-C-02 | 2026-02-30T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | Ngày 30/02 không hợp lệ. | A/B/C giữ mở; không tính Δt. | Ngày 30/02 không hợp lệ. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C14 · Khác sự kiện | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M xác nhận I là thanh toán, P là quyết toán. | A/B/C giữ mở; không tính Δt. | M xác nhận I là thanh toán, P là quyết toán. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C15 · Qua nửa đêm | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-12-04T23:59:59+07:00 | 2026-12-05T00:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 2 s · L/Đ/Đ | Δt=2 s, d_t=2 s · L/Đ/Đ. Khác ngày, chưa phân bổ kỳ KPI. | PASS | PENDING |
| UAT-C16 · Qua tháng | BR-C-01, BR-C-02, BR-C-03, BR-C-04 | 2026-11-30T23:59:59+07:00 | 2026-12-01T00:00:01+07:00 | M xác nhận mốc thanh toán, offset và độ chính xác giây. | 2 s · L/Đ/Đ | Δt=2 s, d_t=2 s · L/Đ/Đ. Khác tháng, chưa phân bổ kỳ KPI. | PASS | PENDING |
| UAT-C17 · Chỉ có ngày | BR-C-01, BR-C-02, BR-C-04 | 2026-12-04 | 2026-12-06 | M chỉ xác nhận ngày địa phương, thiếu giờ để xét biên. | A/B/C giữ mở; không tính Δt. | M chỉ xác nhận ngày địa phương, thiếu giờ để xét biên. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C18 · Cặp chưa ghép | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | Nhóm 1:2 có P1/P2 cùng giờ, chưa xác lập cặp. | A/B/C giữ mở; không tính Δt. | Nhóm 1:2 có P1/P2 cùng giờ, chưa xác lập cặp. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C19 · Chứng từ mâu thuẫn | BR-C-01, BR-C-02 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M1 xác nhận giờ P là +07, M2 xác nhận UTC cho cùng trị số đồng hồ P. Chưa xác định chứng từ hiệu lực. | A/B/C giữ mở; không tính Δt. | M1 xác nhận giờ P là +07, M2 xác nhận UTC cho cùng trị số đồng hồ P. Chưa xác định chứng từ hiệu lực. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C20 · Khớp tiền, lệch giờ | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-06T10:00:01+07:00 | B xác nhận d tiền = 0. | 172801 s · L/L/L | Δt=172801 s, d_t=172801 s · L/L/L. Giữ riêng kết quả tiền. | PASS | PENDING |
| UAT-C21 · Khớp giờ, lệch tiền | BR-C-01, BR-C-02, BR-C-03 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | B xác nhận d tiền = 1 VND. | 0 s · Đ/Đ/Đ | Δt=0 s, d_t=0 s · Đ/Đ/Đ. Giữ riêng kết quả tiền. | PASS | PENDING |
| UAT-C22 · Chưa thấy phía đối tác trong kỳ | BR-C-01, BR-C-04 | 2026-12-04T10:00:00+07:00 | ∅ | Chỉ có I1 trong kỳ, thiếu cả dòng đối tác. Phạm vi rà chưa bao phủ kỳ sau. | A/B/C giữ mở; không tính Δt. | Chỉ có I1 trong kỳ, thiếu cả dòng đối tác. Phạm vi rà chưa bao phủ kỳ sau. Giữ nguồn, không tính. | PASS | PENDING |
| UAT-C23 · Chưa rõ sự kiện | BR-C-01 | 2026-12-04T10:00:00+07:00 | 2026-12-04T10:00:00+07:00 | M không xác nhận ý nghĩa mốc P1. | A/B/C giữ mở; không tính Δt. | M không xác nhận ý nghĩa mốc P1. Giữ nguồn, không tính. | PASS | PENDING |

## TASK-002D · DONE · CHG-019

### Xác minh D60 và đối chứng D62 · CHG-019 · 09/12/2026

**PO HUMAN UAT ACCEPT TASK-002D có điều kiện — 09/12/2026.** Căn cứ mục 1, 3 và 4 của «PAYRECON — VERIFY D60, CLOSE TASK-002D & IMPLEMENT TASK-002E (DRAFT)». Reviewer xác nhận FINAL REVIEW PASS với điều kiện kiểm D60. Kết quả bên dưới do AI đối chiếu trên giấy. PO nghiệm thu cấp task; bảng PENDING tại CHG-018 là phiếu lịch sử từng ca tại thời điểm trình.

Ở CHG-018, phiếu L được mô tả là xác nhận hai lần xuất nguyên vẹn từ P/7. Hồ sơ chưa trình bày cạnh nhau các giá trị nghiệp vụ để kiểm độc lập điều kiện nguyên vẹn. **Chứng từ giả lập bổ sung ở CHG-019**, dựng để tái hiện D60 trong demo. Các giá trị sau không được quy về làm bằng chứng đã có ở CHG-018.

| Dẫn chiếu trong phiếu L bổ sung | Ghi nhận gốc | Mã giao dịch / reference | Sự kiện / chiều | Raw tiền / đơn vị / cơ sở | Raw status | Mốc thanh toán có hiệu lực |
|---|---|---|---|---|---|---|
| Gốc P, dòng 7 | P/7 | p1 / R | Thanh toán / thu | 100000 / VND / gross | settled | 04/12/2026 10:00:00 +07 |
| Lần xuất P1, bảng kê L dòng 1 | P/7 | p1 / R | Thanh toán / thu | 100000 / VND / gross | settled | 04/12/2026 10:00:00 +07 |
| Lần xuất P2, bảng kê L dòng 2 | P/7 | p1 / R | Thanh toán / thu | 100000 / VND / gross | settled | 04/12/2026 10:00:00 +07 |

**Hai phép kiểm độc lập.** Bảng kê L lần từ từng lần xuất đến P/7. So bản gốc với cả hai bản xuất trên toàn bộ nội dung nghiệp vụ của phiếu cho kết quả bằng nhau. P1/P2 là ký hiệu lần xuất. Giữ nguyên cả hai vị trí. Không có chứng cứ mâu thuẫn. Ở lần rà 1 chưa có L, ba ứng viên I1/P1/P2 thuộc một nhóm 1:2: DT-D-04, INCONCLUSIVE, M_MULTI. Ở lần rà 2, DEC-006 cho hai ứng viên I1 và P/7. H xác nhận cùng hệ mã, R bằng nhau nguyên văn, chỉ còn một ứng viên mỗi phía, hết cạnh tranh theo DEC-002. Trong phạm vi DEC-001, S-I/S-P chứng minh paid/settled cùng SUCCESS tại T; M chứng minh cùng gross/chiều, 100000 − 100000 = 0 VND, phí không áp dụng; hai mốc cùng sự kiện cho 0 giây. Theo DEC-010, DT-D-06 cho RECONCILED. Từ cặp lần 2 truy được I1, P/7, P1/P2, phiếu L và nhóm lần 1.

**UAT-D62 · Đối chứng mới tại CHG-019.** Giữ mọi điều kiện D60 và bảng kê cùng P/7, chỉ thay raw tiền ở P2 thành 100001 VND so với 100000 ở gốc/P1. Danh tính đạt, tính nguyên vẹn không đạt. Giữ I1, P1, P2, cả hai phiên bản và nhóm 1:2. Chưa so tiền cấp cặp; primary M_MULTI, additional DUP_CHANGED. DT-D-04 → INCONCLUSIVE. AI quan sát khớp kỳ vọng, PASS. Chưa có kết quả PO riêng cho D62.

**Hồi quy trên giấy.** D16–18 giữ nhóm 1:N, N:1, N:N. D19/D49 chỉ gom bản nguyên vẹn có chứng cứ. D20 giữ DUP_TRUE cùng các ứng viên. D21 giữ giao dịch độc lập cùng mã. D22/23 bảo toàn nghi vấn và bản thay đổi. D32 đảo thứ tự vẫn giữ nhóm/lý do. D47/48 giữ đơn vị rời nhau. Toàn bộ 12 ID hồi quy đạt, D60.a/b đạt riêng, D62 đạt. Phụ lục này bổ sung một ID cho 61 ID D trước đó. Điều kiện nghiệm thu D đã thỏa, TASK-002D DONE theo ủy quyền có điều kiện của PO.

### Hồ sơ đã trình tại CHG-018 · READY FOR UAT

**Căn cứ hiện hành.** DEC-010 APPROVED, Product Owner ngày 09/12/2026, FINAL DRAFT REVIEW PASS. 55 ID hồi quy và 6 ID bổ sung, tổng 61/61 AI PASS, 0 FAIL trên giấy. 84 dòng đối chiếu theo đơn vị hoặc biến thể. Mọi ô HUMAN UAT đang PENDING.

**Bộ dữ kiện mặc định của từng ca.** I1(i1,R,paid) và P1(p1,R,settled), H xác nhận cùng hệ mã, một ứng viên mỗi phía; không có nghi vấn lặp. I/P cùng gross 100000 VND, chứng từ M xác nhận cùng chiều/sự kiện/đơn vị. Hai mốc thanh toán giả lập mặc định 04/12/2026 10:00:00 UTC+7. Phiếu S-I/S-P chứng minh hai raw biểu thị thanh toán thành công tại cùng mốc rà. Thay đổi ở dòng ca ghi đè mặc định trong đúng chiều đó; tham chiếu A/B/C nhập lại dữ kiện và chứng từ của ca dẫn, không mang theo outcome giả định. Δt ghi tại dòng nghĩa là mốc P lệch so với I từng ấy giây, cùng quy ước M. Không diễn giải căn cứ S như chứng từ phí/thời gian.

**Cách tái hiện.** Lần từ từng nguồn và phiếu của Dxx, xét A rồi đối chiếu B/C với nguyên văn nguồn. Ghi các chiều theo thứ tự *liên kết / trùng / so status / tiền / phí / thời gian*, áp bảng tổng hợp và tra bậc ưu tiên; so cả lý do chính/phụ và đối tượng còn cần rà. Trong cột chiều: 1 là cặp hợp lệ, 0 là chưa ghép; — là không có dấu hiệu trùng; NA là không áp dụng, unknown là thiếu căn cứ. OK là SUCCESS/SUCCESS; S:F, S:P, F:F lần lượt là thành công/thất bại, thành công/đang xử lý và thất bại/thất bại. Tiền số là Δ theo VND; bridge là gross/net khác cơ sở. full/partial/unexpl/unknown/conflict dẫn tới ngữ nghĩa BR-B-05, in/out dẫn tới BR-C-03. S/F/X/U/O giải nghĩa ở [bảng quyết định](phase_2_decision_table.md). Mã phụ không có nghĩa là “0 giao dịch”. Với ca thiếu phía, chỉ truy các ghi nhận hiện có.

Mỗi dòng áp dụng DEC-010, BR-D-01 (raw, thời điểm), 02 (các chiều và đơn vị), 03 (DT và basis), 04 (bậc, mã và mọi vị trí), 05 (phiếu nguồn). Mỗi ca dùng chứng từ giả lập riêng ở cột nguồn, mặc định thuộc phạm vi và cùng sự kiện trừ khi dòng ca ghi khác. D15 chỉ xét ghi nhận I1 thiếu mã. D24 chưa xác định cơ sở tiền nên chưa kích hoạt phép xét phí. D56 giữ nguyên chứng từ mặc định ở các chiều ngoài trạng thái; B là chứng cứ cùng sự kiện/T và xác nhận hai nghĩa không tương thích. S/F/P/C/U trong cột **chiều trạng thái** lần lượt là SUCCESS/FAILED/PENDING/CANCELLED/UNKNOWN. Trong **cột outcome**, S/F/X/U/O là RECONCILED/EXPLAINED/EXCEPTION/INCONCLUSIVE/OUT_OF_SCOPE.

Để kiểm tra, đọc từng nguồn và hiệu lực tại T, phân hoạch trước khi so cặp, ghi mức xác nhận/cấp, so các điều kiện DT, rồi xếp tất cả reason theo bậc và ASCII. Cột quan sát ghi việc đối chiếu thực tế trên giấy. Cột kế tiếp so outcome quan sát với kỳ vọng. Vị trí chứng cứ của từng reason nằm trong dữ kiện ca và phiếu được dẫn. Đối với ca có nhiều dòng, chỉ tính PASS cấp ID khi tất cả các dòng khớp.

| UAT / tình huống | Nguồn và chứng từ giả lập | Đơn vị | Matching/Duplicate/Status/Amount/Fees/Timing | Dòng DT | Kỳ vọng | Outcome basis | Primary | Additional | Mức xác nhận và cấp từng reason | Quan sát trên giấy | Quan sát / đối chiếu | AI | HUMAN UAT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UAT-D01 · Cặp sạch | Mặc định, Δt=+172800. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | d=0, hai SUCCESS, đúng +48h | — | — | — | Đúng biên +48h, đủ sáu chiều. | S · khớp | PASS | PENDING |
| UAT-D02 · Phí giải thích đủ | B04: 500000/495000, F1=5000, J0. | 1 cặp | 1/—/OK/bridge/full/in | DT-D-05 | F | F1=5000 đủ, r=0 | — | — | — | Dư 0 có chứng từ, giữ kết quả riêng. | F · khớp | PASS | PENDING |
| UAT-D03 · Phí một phần | B06: 500000/495000, F1=3000. | 1 cặp | 1/—/OK/bridge/partial/in | DT-D-03 | X | r=2000 đã giải thích một phần | F_PART | — | F_PART · Xác nhận còn dư · cặp | Dư 2000 chưa giải thích. | X · khớp | PASS | PENDING |
| UAT-D04 · Chưa giải thích | B22: hồ sơ đủ F=J=0, 500000/495000. | 1 cặp | 1/—/OK/bridge/unexpl/in | DT-D-03 | X | hồ sơ đủ, r=5000 | F_UNEXP | — | F_UNEXP · Xác nhận còn dư · cặp | Dư 5000 với hồ sơ đầy đủ. | X · khớp | PASS | PENDING |
| UAT-D05 · Thiếu chứng từ phí | B05: cùng 500000/495000, thiếu F1. | 1 cặp | 1/—/OK/bridge/unknown/in | DT-D-04 | U | thiếu F1 | F_MISSING | — | F_MISSING · Thiếu căn cứ · cặp | Khoảng cách 5000 chưa chứng minh phí. | U · khớp | PASS | PENDING |
| UAT-D06 · Tiền đạt, giờ ngoài | C06: +172801 s. | 1 cặp | 1/—/OK/0/NA/out | DT-D-03 | X | Δt=+172801 | T_OUT | — | T_OUT · Xác nhận · cặp | Δ tiền 0, vượt biên 1 giây. | X · khớp | PASS | PENDING |
| UAT-D07 · Giờ đạt, tiền lệch | I=99999, P=100000. Δt=−172800. | 1 cặp | 1/—/OK/−1/NA/in | DT-D-03 | X | Δ=−1 | A_DIFF | — | A_DIFF · Xác nhận · cặp | −1 VND còn lệch; đúng biên âm đạt. | X · khớp | PASS | PENDING |
| UAT-D08 · Tiền và giờ lệch | I=100001, P=100000; Δt=−172801. | 1 cặp | 1/—/OK/+1/NA/out | DT-D-03 | X | Δ=+1 và Δt=−172801 | A_DIFF | T_OUT | A_DIFF · Xác nhận · cặp / T_OUT · Xác nhận · cặp | Còn +1 VND và ngoài biên âm một giây. | X · khớp | PASS | PENDING |
| UAT-D09 · Thành công/thất bại | P1 raw failed, phiếu S-P xác nhận thanh toán thất bại. | 1 cặp | 1/—/S:F/0/NA/in | DT-D-03 | X | S-I/S-P khác nghĩa tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Khác nghĩa đã được chứng minh. | X · khớp | PASS | PENDING |
| UAT-D10 · Khác tên cùng nghĩa | I1 completed, P1 settled; S-I và S-P xác nhận cùng thanh toán thành công. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | completed/settled cùng nghĩa và sạch | — | — | — | Hai raw khác nhau vẫn truy được. | S · khớp | PASS | PENDING |
| UAT-D11 · Cùng tên khác nghĩa | I1/P1 raw done; S-I: trả tiền thành công; S-P: chỉ tiếp nhận, đang xử lý. Hai phiếu cùng xác định tình trạng của chính lần thanh toán tại T. | 1 cặp | 1/—/S:P/0/NA/in | DT-D-03 | X | done khác nghĩa tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Hai trạng thái khác nghĩa tại cùng mốc rà. | X · khớp | PASS | PENDING |
| UAT-D12 · Thiếu trạng thái | P1 raw ∅ hoặc unmapped; không có căn cứ ánh xạ. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | thiếu căn cứ P | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Không suy ra thất bại. | U · khớp | PASS | PENDING |
| UAT-D13 · Thiếu đối tác | A02: chỉ có I1 trong phạm vi. | 1 đơn lẻ | 0/—/NA/NA/NA/NA | DT-D-04 | U | chưa thấy P | M_NO_P | — | M_NO_P · Thiếu phía trong phạm vi · đơn lẻ | Chỉ kết luận thiếu trong lần rà. | U · khớp | PASS | PENDING |
| UAT-D14 · Thiếu nội bộ | A03: chỉ có P1. | 1 đơn lẻ | 0/—/NA/NA/NA/NA | DT-D-04 | U | chưa thấy I | M_NO_I | — | M_NO_I · Thiếu phía trong phạm vi · đơn lẻ | P1 còn nguyên, chưa tính cho cặp. | U · khớp | PASS | PENDING |
| UAT-D15 · Thiếu tham chiếu | A04: I1 thiếu mã, P1 có R. | I1 thiếu mã; P1 rà riêng | 0/—/NA/NA/NA/NA | DT-D-04 | U | mã thiếu | M_REF | — | M_REF · Thiếu căn cứ · dòng | Tiền/giờ giống nhau chưa lập cặp. | U · khớp | PASS | PENDING |
| UAT-D16 · Một–nhiều | A05: I1 và P1/P2 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 1:2 mở | M_MULTI | — | M_MULTI · Thiếu căn cứ liên kết · nhóm | Giữ đủ hai ứng viên P. | U · khớp | PASS | PENDING |
| UAT-D17 · Nhiều–một | A06: I1/I2 và P1 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 2:1 mở | M_MULTI | — | M_MULTI · Thiếu căn cứ liên kết · nhóm | Giữ đủ hai ứng viên I. | U · khớp | PASS | PENDING |
| UAT-D18 · Nhiều–nhiều | A07: I1/I2 và P1/P2 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 2:2 mở | M_MULTI | — | M_MULTI · Thiếu căn cứ liên kết · nhóm | Không ghép theo vị trí. | U · khớp | PASS | PENDING |
| UAT-D19 · Nhập lại nguyên vẹn | A08: L8 dẫn I1/I2 về G/7 nguyên vẹn; P1 duy nhất. | 1 cặp | 1/replay/OK/0/NA/in | DT-D-06 | S | L8 xác nhận nhập lại, cặp sạch | — | — | — | Hai lần xuất hiện, một ứng viên, không tạo lý do trùng. | S · khớp | PASS | PENDING |
| UAT-D20 · Trùng thực sự | A10: X10 xác nhận I1/I2 cùng sự kiện và có ghi thừa; P1 chưa ghép. I1 có hai phiếu trạng thái mâu thuẫn tại cùng mốc. | nhóm mở | 0/dup/NA/NA/NA/NA | DT-D-03 | X | X10 xác nhận ghi thừa | M_MULTI | DUP_TRUE, E_CONFLICT | M_MULTI · Thiếu căn cứ liên kết · nhóm / DUP_TRUE · Xác nhận · nhóm / E_CONFLICT · Xác nhận xung đột, kết luận liên quan còn mở · dòng/nhóm/cặp | Trùng đã xác nhận ở nhóm; trạng thái I1 tranh chấp, chưa so cặp. | X · khớp | PASS | PENDING |
| UAT-D21 · Giao dịch riêng cùng mã | A11: X11a/b chứng minh I1/I2 độc lập, P1 chưa xác định. | nhóm mở | 0/independent/NA/NA/NA/NA | DT-D-04 | U | X11a/b riêng, còn 2:1 | M_MULTI | — | M_MULTI · Thiếu căn cứ liên kết · nhóm | Giữ hai giao dịch riêng, không gắn DUP_TRUE. | U · khớp | PASS | PENDING |
| UAT-D22 · Nghi vấn trùng | A12: I1/I2 cùng mã và tiền, thiếu chứng từ sự kiện. | nhóm mở | 0/suspect/NA/NA/NA/NA | DT-D-04 | U | chưa chứng minh nguồn gốc | M_MULTI | DUP_SUSPECT | M_MULTI · Thiếu căn cứ liên kết · nhóm / DUP_SUSPECT · Nghi vấn · nhóm | Chưa phân biệt nhập lại với hai sự kiện. | U · khớp | PASS | PENDING |
| UAT-D23 · Nhập lại thay đổi | A17: L17, I1=500, I2=510 VND. | nhóm mở | 0/changed/NA/NA/NA/NA | DT-D-04 | U | L17 không xác nhận nguyên vẹn | M_MULTI | DUP_CHANGED | M_MULTI · Thiếu căn cứ liên kết · nhóm / DUP_CHANGED · Nghi vấn về danh tính · lần nhận/nhóm | Giữ cả hai, thay đổi quan sát được nhưng danh tính chưa giải quyết. | U · khớp | PASS | PENDING |
| UAT-D24 · Khác cơ sở tiền | I1/P1 đều 100000, M chưa xác định gross/net. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | chưa có cùng cơ sở | A_BASIS | — | A_BASIS · Thiếu căn cứ · cặp | Chưa tính Δ dù hai trị số bằng nhau. | U · khớp | PASS | PENDING |
| UAT-D25 · Tiền lỗi | B12: I1 raw 10O000, P1=100000. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | raw 10O000 lỗi | A_VALUE | — | A_VALUE · Thiếu dữ kiện cấp dòng · dòng | Chữ O còn nguyên, không gắn lệch tiền. | U · khớp | PASS | PENDING |
| UAT-D26 · Mốc thời gian thiếu | C11: P1 có dòng nhưng thiếu giờ. | 1 cặp | 1/—/OK/0/NA/unknown | DT-D-04 | U | thiếu giờ P | T_DATA | — | T_DATA · Thiếu căn cứ · dòng/cặp | Chưa kết luận trong/ngoài biên. | U · khớp | PASS | PENDING |
| UAT-D27 · Hai phiếu phí xung đột | B26: F1=5000, F2=3000 cho cùng phí; J0 độc lập. | 1 cặp | 1/—/OK/bridge/conflict/in | DT-D-04 | U | F1/F2 tranh chấp | E_CONFLICT | — | E_CONFLICT · Xác nhận xung đột, kết luận liên quan còn mở · dòng/nhóm/cặp | Giả thiết dư 0 không xác nhận phí, giữ J0. | U · khớp | PASS | PENDING |
| UAT-D28 · Phí xung đột và giờ ngoài | B26 và C06, Δt=+172801. | 1 cặp | 1/—/OK/bridge/conflict/out | DT-D-03 | X | T_OUT độc lập +172801 | E_CONFLICT | T_OUT | E_CONFLICT · Xác nhận xung đột, kết luận liên quan còn mở · dòng/nhóm/cặp / T_OUT · Xác nhận · cặp | Có ngoại lệ giờ xác nhận, phí vẫn chưa đủ căn cứ. | X · khớp | PASS | PENDING |
| UAT-D29 · Qua tháng | C16: 30/11 23:59:59 đến 01/12 00:00:01 tại UTC+7. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | cặp sạch dù qua tháng | — | — | — | Chỉ +2 s, không tự phân bổ kỳ. | S · khớp | PASS | PENDING |
| UAT-D30 · Thiếu dữ kiện cấp dòng | A05: I1, P1/P2 chưa ghép; P2 thiếu tiền và thời điểm. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | nhóm cạnh tranh chưa giải quyết | M_MULTI | A_VALUE, T_DATA | M_MULTI · Thiếu căn cứ liên kết · nhóm / A_VALUE · Thiếu dữ kiện cấp dòng · dòng / T_DATA · Thiếu căn cứ · dòng/cặp | Giữ hai dấu hiệu độc lập ở P2; không tính cho cặp. | U · khớp | PASS | PENDING |
| UAT-D31 · Ba ngoại lệ | P1 failed có chứng từ; I=100001, P=100000; Δt=+172801. | 1 cặp | 1/—/S:F/+1/NA/out | DT-D-03 | X | S_DIFF, Δ=+1, T_OUT | S_DIFF | A_DIFF, T_OUT | S_DIFF · Xác nhận · cặp / A_DIFF · Xác nhận · cặp / T_OUT · Xác nhận · cặp | Giữ cả ba lý do của một cặp. | X · khớp | PASS | PENDING |
| UAT-D32 · Đảo thứ tự | D30 đọc P2 trước P1, rồi đọc P1 trước P2. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | như D30 sau đảo thứ tự | M_MULTI | A_VALUE, T_DATA | M_MULTI · Thiếu căn cứ liên kết · nhóm / A_VALUE · Thiếu dữ kiện cấp dòng · dòng / T_DATA · Thiếu căn cứ · dòng/cặp | Hai lượt cho cùng nhóm và cùng hai lý do phụ. | U · khớp | PASS | PENDING |
| UAT-D33 · Mọi chiều thiếu căn cứ · I1 | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | đơn lẻ I1 | 0/unknown/NA/NA/NA/NA | DT-D-04 | U | thiếu H và dữ kiện | M_KEY | A_VALUE, S_UNKNOWN, T_DATA | M_KEY · Thiếu căn cứ · ứng viên/nhóm / A_VALUE · Thiếu dữ kiện cấp dòng · dòng / S_UNKNOWN · Thiếu căn cứ · dòng/cặp / T_DATA · Thiếu căn cứ · dòng/cặp | I1 giữ M_KEY và ba thiếu sót ngay tại dòng này. | U · khớp | PASS | PENDING |
| UAT-D33 · Mọi chiều thiếu căn cứ · P1 | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | đơn lẻ P1 | 0/unknown/NA/NA/NA/NA | DT-D-04 | U | thiếu H và dữ kiện | M_KEY | A_VALUE, S_UNKNOWN, T_DATA | M_KEY · Thiếu căn cứ · ứng viên/nhóm / A_VALUE · Thiếu dữ kiện cấp dòng · dòng / S_UNKNOWN · Thiếu căn cứ · dòng/cặp / T_DATA · Thiếu căn cứ · dòng/cặp | P1 giữ M_KEY và ba thiếu sót ngay tại dòng này. | U · khớp | PASS | PENDING |
| UAT-D34 · Cả hai thất bại | S-I/S-P xác nhận raw failed cùng chỉ thanh toán thất bại. | 1 cặp | 1/—/F:F/0/NA/in | DT-D-03 | X | Hai phiếu cùng sự kiện/T xác nhận thất bại cuối cùng trong phạm vi. | S_NONFINAL | — | S_NONFINAL · thất bại cuối xác nhận · cặp | Hai trạng thái tương thích. S_NONFINAL là căn cứ cho X. | X · khớp | PASS | PENDING |
| UAT-D35 · Tổ hợp chưa mô hình hóa | Cặp có hai đánh giá Timing đối nghịch cho cùng mốc, không thể xác định bộ đầu vào hợp lệ. | 1 cặp | 1/—/OK/0/NA/invalid | DT-D-01 | U | logic Timing mâu thuẫn | MODEL_GAP | — | MODEL_GAP · Thiếu quy tắc · đơn vị | Chặn đầu ra, giữ hai đánh giá và chuyển PO. | U · khớp | PASS | PENDING |
| UAT-D36 · Trạng thái đổi theo thời gian | P1 có pending tại t0, settled tại t1; thiếu căn cứ chọn ảnh chụp cho kỳ rà. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | không chọn được phiên bản tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ cả hai phiên bản, không tự chọn mới nhất. | U · khớp | PASS | PENDING |
| UAT-D37 · Cùng bậc ưu tiên | I1 thiếu tiền và P1 thiếu timezone; cặp hợp lệ. | 1 cặp | 1/—/OK/unknown/NA/unknown | DT-D-04 | U | thiếu tiền và zone | A_VALUE | T_DATA | A_VALUE · Thiếu dữ kiện cấp dòng · dòng / T_DATA · Thiếu căn cứ · dòng/cặp | Cùng bậc dữ kiện thiếu; thứ tự mã A trước T. | U · khớp | PASS | PENDING |
| UAT-D38 · Ngoài phạm vi có chứng cứ | Phiếu M xác nhận bản ghi là tổng lô, không phải giao dịch cấp dòng. | đối tượng ngoài | NA/NA/NA/NA/NA/NA | DT-D-02 | O | M xác nhận tổng lô | — | — | — | Dẫn chứng phạm vi; không ép đánh giá cặp. | O · khớp | PASS | PENDING |
| UAT-D39 · Chưa thể so Timing do sự kiện | C14: I là thanh toán, P là quyết toán. | 1 cặp | 1/—/OK/0/NA/unknown | DT-D-04 | U | loại mốc khác nhau | T_DATA | — | T_DATA · Thiếu căn cứ · dòng/cặp | Để mở, nêu loại mốc cần xác minh. | U · khớp | PASS | PENDING |
| UAT-D40 · Ngoại lệ độc lập + logic lỗi | I=100001/P=100000 cùng gross; hai kết luận Timing trái nhau trên cùng mốc. | 1 cặp | 1/—/OK/+1/NA/invalid | DT-D-03 | X | Δ=+1 độc lập với lỗi logic giờ | A_DIFF | MODEL_GAP | A_DIFF · Xác nhận · cặp / MODEL_GAP · Thiếu quy tắc · đơn vị | Δ=+1 vẫn hợp lệ; cách đánh giá giờ cần trình PO. | X · khớp | PASS | PENDING |
| UAT-D41 · Mất căn cứ của ngoại lệ | P1 ban đầu 100000, I1=100001; phiếu mới tranh chấp chính cơ sở gross của P1. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | bằng chứng d>0 mất hiệu lực | E_CONFLICT | — | E_CONFLICT · Xác nhận xung đột, kết luận liên quan còn mở · dòng/nhóm/cặp | Rút A_DIFF, giữ phiếu cũ và mới; chưa tính Δ nghiệp vụ. | U · khớp | PASS | PENDING |
| UAT-D42 · Phạm vi chưa rõ | I1 có mã R, raw tiền có chữ O. Phiếu phạm vi chưa cho biết đây là một dòng hay tổng lô. | đối tượng chờ xác minh | ?/—/NA/NA/NA/NA | DT-D-01 | U | không xác định phạm vi | A_VALUE | — | A_VALUE · Thiếu dữ kiện cấp dòng · dòng | Chưa biết phạm vi nên không kết luận X; vẫn giữ lỗi raw và hỏi chứng từ phạm vi. | U · khớp | PASS | PENDING |
| UAT-D43 · Ngoài phạm vi có xác nhận | Raw refunded; phiếu G chứng minh đối tượng yêu cầu thực hiện hoàn tiền ngoài DEC-001. | đối tượng ngoài | NA/NA/NA/NA/NA/NA | DT-D-02 | O | G xác nhận yêu cầu thực hiện hoàn | — | — | — | G xác lập O, raw tự nó chưa đủ. Không ghi thanh toán thất bại. | O · khớp | PASS | PENDING |
| UAT-D44 · Hai thất bại đã đối chiếu | D34, đảo thứ tự hai phiếu; cùng thời điểm và sự kiện thất bại trong phạm vi. | 1 cặp | 1/—/F:F/0/NA/in | DT-D-03 | X | Thất bại cuối cùng trong phạm vi, phiếu thứ hai được đọc trước. | S_NONFINAL | — | S_NONFINAL · thất bại cuối xác nhận · cặp | Đảo phiếu vẫn cho X/03. Căn cứ là S_NONFINAL. | X · khớp | PASS | PENDING |
| UAT-D45 · Hai đang xử lý | S-I, S-P xác nhận pending tại t0, chưa có trạng thái cuối. | 1 cặp | 1/—/P:P/0/NA/in | DT-D-04 | U | Hai PENDING tương thích tại T. | S_NONFINAL | — | S_NONFINAL · trạng thái đã biết, kết luận chờ · cặp | Giữ U theo dõi, chỉ có S_NONFINAL. Chưa có thời hạn xử lý. | U · khớp | PASS | PENDING |
| UAT-D46 · Hai raw refunded | I1/P1 cùng raw refunded, không có phiếu phạm vi hay xác nhận sự kiện hoàn. | đối tượng chờ xác minh | ?/—/unknown/NA/NA/NA | DT-D-01 | U | phạm vi đối tượng chưa rõ | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Phạm vi mở; lưu cả raw, không gán O hoặc S_DIFF. | U · khớp | PASS | PENDING |
| UAT-D47 · Hai mã rỗng · I1 | I1(i1,∅) và I2(i2,∅), không có bằng chứng chung; P không cung cấp ứng viên. | đơn lẻ I1 | 0/—/NA/NA/NA/NA | DT-D-04 | U | hai mã thiếu, hai đơn vị | M_REF | — | M_REF · Thiếu căn cứ · dòng | I1 có M_REF riêng, đối chiếu tập thành viên chỉ có I1. | U · khớp | PASS | PENDING |
| UAT-D47 · Hai mã rỗng · I2 | I1(i1,∅) và I2(i2,∅), không có bằng chứng chung; P không cung cấp ứng viên. | đơn lẻ I2 | 0/—/NA/NA/NA/NA | DT-D-04 | U | hai mã thiếu, hai đơn vị | M_REF | — | M_REF · Thiếu căn cứ · dòng | I2 có M_REF riêng, đối chiếu tập thành viên chỉ có I2. | U · khớp | PASS | PENDING |
| UAT-D48 · Tranh chấp tư cách thành viên · I1/P1 | H xác nhận cặp I1/P1 đủ điều kiện A; danh sách rà tay còn chép I1 vào nhóm với I2 thiếu mã, không có chứng cứ cạnh tranh. | cặp I1/P1 | 1/—/OK/0/NA/in | DT-D-06 | S | cặp sạch | — | — | — | Cặp sạch, mỗi ứng viên xuất hiện đúng một lần. | S · khớp | PASS | PENDING |
| UAT-D48 · Tranh chấp tư cách thành viên · I2 | H xác nhận cặp I1/P1 đủ điều kiện A; danh sách rà tay còn chép I1 vào nhóm với I2 thiếu mã, không có chứng cứ cạnh tranh. | đơn lẻ I2 | 0/—/NA/NA/NA/NA | DT-D-04 | U | dòng I2 thiếu mã | M_REF | — | M_REF · Thiếu căn cứ · dòng | I2 ở riêng, thiếu mã. Tổng hợp hai tập có đủ ba ứng viên. | U · khớp | PASS | PENDING |
| UAT-D49 · Ba lần nhận nguyên vẹn | L dẫn I1a/I1b/I1c về cùng G/7; P1 duy nhất, ba bản không đổi. | 1 cặp | 1/replay/OK/0/NA/in | DT-D-06 | S | L và G/7 chứng minh cùng dòng gốc | — | — | — | 4 lần xuất hiện hai phía → 2 ghi nhận gốc → 2 ứng viên → 1 cặp. Không có mã trùng. | S · khớp | PASS | PENDING |
| UAT-D50 · Một đơn vị ba dấu hiệu | Như D31; phiếu rà liệt kê lý do theo thứ tự đảo T_OUT, A_DIFF, S_DIFF. | 1 cặp | 1/—/S:F/+1/NA/out | DT-D-03 | X | ba sai khác cùng xác nhận | S_DIFF | A_DIFF, T_OUT | S_DIFF · Xác nhận · cặp / A_DIFF · Xác nhận · cặp / T_OUT · Xác nhận · cặp | Một cặp, một X, ba reason. Căn cứ X gồm cả ba dấu hiệu độc lập. | X · khớp | PASS | PENDING |
| UAT-D51 · Cùng raw khác thời hiệu | I1 và P1 raw done; S-I hiệu lực t0, S-P chỉ mô tả sự kiện khác tại t1; không có ánh xạ P tại t0. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | thiếu ánh xạ P tại t0 | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Chưa so được tại t0; không tạo S_DIFF chỉ từ tên hoặc ngày mới nhất. | U · khớp | PASS | PENDING |
| UAT-D52 · Hai trị số bằng nhau có phiếu phí · cầu nối | G=100000, N=100000, F=500 và J=+500 được chứng minh, M yêu cầu cầu nối. Biến thể: I/P cùng gross, d=0, phiếu phí của kỳ khác không liên quan. | cặp I1/P1 | 1/—/OK/bridge/full/in | DT-D-05 | F | M xác nhận cầu nối | — | — | — | 100000 − 500 + 500 = 100000, chứng từ đủ, chỉ DT-D-05. | F · khớp | PASS | PENDING |
| UAT-D52 · Hai trị số bằng nhau có phiếu phí · trực tiếp | G=100000, N=100000, F=500 và J=+500 được chứng minh, M yêu cầu cầu nối. Biến thể: I/P cùng gross, d=0, phiếu phí của kỳ khác không liên quan. | cặp I1/P1 | 1/—/OK/0/NA/in | DT-D-06 | S | M biến thể xác nhận cùng gross | — | — | — | Cùng gross, chênh 0, phiếu kỳ khác không áp dụng, chỉ DT-D-06. | S · khớp | PASS | PENDING |
| UAT-D53 · Cùng hủy có phạm vi | I/P cancelled tại t0; S-I/P xác nhận cùng hủy giao dịch trong phạm vi; PO chưa quyết định cách coi hủy là ngoại lệ. | 1 cặp | 1/—/C:C/0/NA/in | DT-D-04 | U | Hai CANCELLED tương thích tại T trong phạm vi. | S_NONFINAL | — | S_NONFINAL · trạng thái đã biết, kết luận chờ · cặp | Giữ U với S_NONFINAL, chờ chính sách hủy. | U · khớp | PASS | PENDING |
| UAT-D54 · Thành công và raw hoàn tiền | I paid, P refunded của sự kiện sau đó; G xác nhận giao dịch gốc trong phạm vi, thiếu P tại thời điểm so. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | khác sự kiện, thiếu nghĩa P tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Không dùng trạng thái hoàn ở sự kiện sau để kết luận lệch cho thanh toán ban đầu. | U · khớp | PASS | PENDING |
| UAT-D55 · Raw success có căn cứ | P1 success thay cho settled; S-P xác nhận cùng thanh toán thành công tại t0. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | S-P xác nhận success, cặp sạch | — | — | — | Cặp sạch d=0, trong ngưỡng; raw success được giữ riêng. | S · khớp | PASS | PENDING |
| UAT-D56.SC · SUCCESS / CANCELLED | I1 paid, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/S:C/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.FS · FAILED / SUCCESS | I1 failed, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/F:S/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.FP · FAILED / PENDING | I1 failed, P1 pending. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/F:P/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.FC · FAILED / CANCELLED | I1 failed, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/F:C/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.FU · FAILED / UNKNOWN | I1 failed, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/F:U/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.PS · PENDING / SUCCESS | I1 pending, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/P:S/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.PF · PENDING / FAILED | I1 pending, P1 failed. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/P:F/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.PC · PENDING / CANCELLED | I1 pending, P1 cancelled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/P:C/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.PU · PENDING / UNKNOWN | I1 pending, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/P:U/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.CS · CANCELLED / SUCCESS | I1 cancelled, P1 settled. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/C:S/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.CF · CANCELLED / FAILED | I1 cancelled, P1 failed. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/C:F/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.CP · CANCELLED / PENDING | I1 cancelled, P1 pending. Hai phiếu và B xác nhận khác nghĩa cho cùng thanh toán tại T. | cặp I1/P1 | 1/—/C:P/0/NA/in | DT-D-03 | X | B xác nhận bất tương thích tại T | S_DIFF | — | S_DIFF · Xác nhận · cặp | Tra hai mapping, so cùng T, xác lập một sai khác trạng thái. | X · khớp | PASS | PENDING |
| UAT-D56.CU · CANCELLED / UNKNOWN | I1 cancelled, P1 ∅. Thiếu raw tại P1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/C:U/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.US · UNKNOWN / SUCCESS | I1 ∅, P1 settled. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/U:S/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.UF · UNKNOWN / FAILED | I1 ∅, P1 failed. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/U:F/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.UP · UNKNOWN / PENDING | I1 ∅, P1 pending. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/U:P/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.UC · UNKNOWN / CANCELLED | I1 ∅, P1 cancelled. Thiếu raw tại I1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/U:C/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D56.UU · UNKNOWN / UNKNOWN | I1 ∅, P1 ∅. Thiếu raw tại I1 và P1. Giữ phiếu phía có giá trị. | cặp I1/P1 | 1/—/U:U/0/NA/in | DT-D-04 | U | Không thể so hai nghĩa tại T | S_UNKNOWN | — | S_UNKNOWN · Thiếu căn cứ · dòng/cặp | Giữ vị trí từng nguồn thiếu, không xác nhận sai khác. | U · khớp | PASS | PENDING |
| UAT-D57 · Cùng mã ở hai dòng trong một nhóm | H xác nhận I1, P1/P2 cùng R. P1 thiếu tiền ở tệp P dòng 7, P2 raw 1O ở dòng 8. Đảo hai dòng để rà lại. | nhóm I1/P1/P2 | 0/—/NA/NA/NA/NA | DT-D-04 | U | Còn cạnh tranh 1:2 | M_MULTI | A_VALUE | M_MULTI · Thiếu căn cứ liên kết · nhóm / A_VALUE · Thiếu dữ kiện cấp dòng · dòng | Một A_VALUE phụ có hai vị trí P/7 và P/8, cả hai còn sau khi đảo dòng. | U · khớp | PASS | PENDING |
| UAT-D58 · Dư giả định bằng 0 nhưng thiếu phiếu | G=100000, N=99500, mô hình cần phí. Bảng nháp ghi F=500, J0 có chứng từ, không có phiếu xác nhận F. | cặp I1/P1 | 1/—/OK/bridge/unknown/in | DT-D-04 | U | 100000−500−99500=0 chỉ theo khoản phí chưa xác minh | F_MISSING | — | F_MISSING · Thiếu căn cứ · cặp | Không xác nhận residual hoặc FULLY_EXPLAINED. Phí ở đây cần chứng từ. | U · khớp | PASS | PENDING |
| UAT-D59.a · Hai phiên bản · t0 | I1 paid suốt kỳ. P1 pending hiệu lực 09:00–trước 10:00, settled từ 10:00. Hai phiếu cùng lần trả, B xác nhận khác nghĩa tại T=09:30, hai mốc thanh toán đều 09:00. | cặp I1/P1 tại t0 | 1/—/S:P/0/NA/in | DT-D-03 | X | PENDING đang hiệu lực, I đã trả | S_DIFF | — | S_DIFF · Xác nhận · cặp | Chọn phiên bản pending dù settled đã có trong hồ sơ. | X · khớp | PASS | PENDING |
| UAT-D59.b · Hai phiên bản · t1 | Cùng hai phiên bản D59.a và phạm vi, T=10:15. Phiếu P xác nhận settled là thanh toán thành công. | cặp I1/P1 tại t1 | 1/—/OK/0/NA/in | DT-D-06 | S | Phiên bản SUCCESS tại t1, cặp sạch | — | — | — | Giữ lịch sử kết quả t0 và hai raw, so trực tiếp d=0. | S · khớp | PASS | PENDING |
| UAT-D60.a · Phân hoạch trước khi có chứng từ | I1 và P1/P2 cùng R, danh tính hai dòng P chưa được liên hệ. Các dòng P có mã ghi nhận nguồn khác nhau theo hồ sơ đang có, chưa có dấu hiệu lặp độc lập ngoài việc cùng R. | nhóm I1/P1/P2 tại lần 1 | 0/—/NA/NA/NA/NA | DT-D-04 | U | Cạnh tranh 1:2 ở lần 1 | M_MULTI | — | M_MULTI · Thiếu căn cứ liên kết · nhóm | Mọi ứng viên của lần 1 thuộc đúng một nhóm. | U · khớp | PASS | PENDING |
| UAT-D60.b · Phân hoạch sau khi có chứng từ | Bổ sung phiếu L chứng minh P1/P2 là hai lần xuất nguyên vẹn của một dòng gốc P/7, hai mã ở lần 1 là ký hiệu lần xuất. Các chiều còn lại như mặc định. | cặp I1/P gốc tại lần 2 | 1/replay/OK/0/NA/in | DT-D-06 | S | Phiếu L giải quyết danh tính, cặp sạch | — | — | — | Hai ứng viên ở lần 2 tạo một cặp. Cả hai lần nhận P, nhóm cũ và phiếu L đều truy được. | S · khớp | PASS | PENDING |
| UAT-D61 · Thiếu chính sách so sự kiện hủy | I1 cancelled, P1 failed. Hai raw có nghĩa và hiệu lực tại T. Phiếu riêng của hai nguồn thiếu quy ước xác định hủy dẫn tới thất bại có được coi là cùng kết cục nghiệp vụ. Không có B, cũng không có quy tắc đặc thù hay ngoại lệ độc lập. | cặp I1/P1 | 1/—/C:F mở/0/NA/in | DT-D-01 | U | Chưa có quy tắc phân xử tổ hợp đã biết nghĩa | MODEL_GAP | — | MODEL_GAP · Thiếu quy tắc · đơn vị | Lưu cả hai nghĩa và hỏi PO. Không suy S_DIFF từ hai mã; không áp S_NONFINAL cho hai nghĩa khác nhau. | U · khớp | PASS | PENDING |

### Phiếu HUMAN UAT dành cho PO

Ưu tiên D01/02/08/10/11/19/20/28/34/40–50/52–54 và các ca D56–61. Dùng bảng chi tiết để kiểm tra riêng từng dòng của D33/47/48/52/56/59/60. PO ghi quan sát, chứng cứ và ACCEPT/REWORK khi thực hiện trên giấy. Khi một biến thể sai, ghi đúng đơn vị, điều kiện DT và reason bị ảnh hưởng. Lịch sử AI Verification không thay cho kết quả PO.

| UAT | Đối tượng PO cần tái hiện | DT-D → outcome kỳ vọng (theo thứ tự dòng chi tiết) | PO quan sát / chứng cứ | HUMAN UAT |
| --- | --- | --- | --- | --- |
| D01 | Cặp sạch | 06 → S | — | PENDING |
| D02 | Phí giải thích đủ | 05 → F | — | PENDING |
| D03 | Phí một phần | 03 → X | — | PENDING |
| D04 | Chưa giải thích | 03 → X | — | PENDING |
| D05 | Thiếu chứng từ phí | 04 → U | — | PENDING |
| D06 | Tiền đạt, giờ ngoài | 03 → X | — | PENDING |
| D07 | Giờ đạt, tiền lệch | 03 → X | — | PENDING |
| D08 | Tiền và giờ lệch | 03 → X | — | PENDING |
| D09 | Thành công/thất bại | 03 → X | — | PENDING |
| D10 | Khác tên cùng nghĩa | 06 → S | — | PENDING |
| D11 | Cùng tên khác nghĩa | 03 → X | — | PENDING |
| D12 | Thiếu trạng thái | 04 → U | — | PENDING |
| D13 | Thiếu đối tác | 04 → U | — | PENDING |
| D14 | Thiếu nội bộ | 04 → U | — | PENDING |
| D15 | Thiếu tham chiếu | 04 → U | — | PENDING |
| D16 | Một–nhiều | 04 → U | — | PENDING |
| D17 | Nhiều–một | 04 → U | — | PENDING |
| D18 | Nhiều–nhiều | 04 → U | — | PENDING |
| D19 | Nhập lại nguyên vẹn | 06 → S | — | PENDING |
| D20 | Trùng thực sự | 03 → X | — | PENDING |
| D21 | Giao dịch riêng cùng mã | 04 → U | — | PENDING |
| D22 | Nghi vấn trùng | 04 → U | — | PENDING |
| D23 | Nhập lại thay đổi | 04 → U | — | PENDING |
| D24 | Khác cơ sở tiền | 04 → U | — | PENDING |
| D25 | Tiền lỗi | 04 → U | — | PENDING |
| D26 | Mốc thời gian thiếu | 04 → U | — | PENDING |
| D27 | Hai phiếu phí xung đột | 04 → U | — | PENDING |
| D28 | Phí xung đột và giờ ngoài | 03 → X | — | PENDING |
| D29 | Qua tháng | 06 → S | — | PENDING |
| D30 | Thiếu dữ kiện cấp dòng | 04 → U | — | PENDING |
| D31 | Ba ngoại lệ | 03 → X | — | PENDING |
| D32 | Đảo thứ tự | 04 → U | — | PENDING |
| D33 | Mọi chiều thiếu căn cứ | 04 → U, 04 → U | — | PENDING |
| D34 | Cả hai thất bại | 03 → X | — | PENDING |
| D35 | Tổ hợp chưa mô hình hóa | 01 → U | — | PENDING |
| D36 | Trạng thái đổi theo thời gian | 04 → U | — | PENDING |
| D37 | Cùng bậc ưu tiên | 04 → U | — | PENDING |
| D38 | Ngoài phạm vi có chứng cứ | 02 → O | — | PENDING |
| D39 | Chưa thể so Timing do sự kiện | 04 → U | — | PENDING |
| D40 | Ngoại lệ độc lập + logic lỗi | 03 → X | — | PENDING |
| D41 | Mất căn cứ của ngoại lệ | 04 → U | — | PENDING |
| D42 | Phạm vi chưa rõ | 01 → U | — | PENDING |
| D43 | Ngoài phạm vi có xác nhận | 02 → O | — | PENDING |
| D44 | Hai thất bại đã đối chiếu | 03 → X | — | PENDING |
| D45 | Hai đang xử lý | 04 → U | — | PENDING |
| D46 | Hai raw refunded | 01 → U | — | PENDING |
| D47 | Hai mã rỗng | 04 → U, 04 → U | — | PENDING |
| D48 | Tranh chấp tư cách thành viên | 06 → S, 04 → U | — | PENDING |
| D49 | Ba lần nhận nguyên vẹn | 06 → S | — | PENDING |
| D50 | Một đơn vị ba dấu hiệu | 03 → X | — | PENDING |
| D51 | Cùng raw khác thời hiệu | 04 → U | — | PENDING |
| D52 | Hai trị số bằng nhau có phiếu phí | 05 → F, 06 → S | — | PENDING |
| D53 | Cùng hủy có phạm vi | 04 → U | — | PENDING |
| D54 | Thành công và raw hoàn tiền | 04 → U | — | PENDING |
| D55 | Raw success có căn cứ | 06 → S | — | PENDING |
| D56 | SUCCESS / CANCELLED · đối chiếu từng ô trong 18 biến thể | Các ô có B: 03 → X. Các ô UNKNOWN: 04 → U. Ghi riêng khi có sai khác. | — | PENDING |
| D57 | Cùng mã ở hai dòng trong một nhóm | 04 → U | — | PENDING |
| D58 | Dư giả định bằng 0 nhưng thiếu phiếu | 04 → U | — | PENDING |
| D59 | Hai phiên bản | 03 → X, 06 → S | — | PENDING |
| D60 | Phân hoạch trước khi có chứng từ | 04 → U, 06 → S | — | PENDING |
| D61 | Thiếu chính sách so sự kiện hủy | 01 → U | — | PENDING |

## Lịch sử TASK-002D trước phê duyệt DEC-010

Phần sau giữ nguyên dữ kiện, lựa chọn và kỳ vọng đã trình ở CHG-017 và CHG-016.

### Bản DRAFT · CHG-017

**Hồi quy theo DEC-010 PROPOSED.** D01–D39 kiểm lại, D40–D52 và D53–D55 bổ sung để thử hủy, sự kiện hoàn và mapping success. Mỗi đơn vị đánh giá trong phạm vi Demo MVP trừ khi ghi khác. Cả năm BR-D phụ trách các bước chuẩn hóa, quan sát, tổng hợp, hiển thị và truy vết theo dòng DT được dẫn. Các điều kiện, kỳ vọng, kết quả dưới đây đều thuộc phương án trình duyệt. Với outcome còn mở, quan sát ghi cả lựa chọn thay thế.

**Bộ dữ kiện mặc định của từng ca.** I1(i1,R,paid) và P1(p1,R,settled), H xác nhận cùng hệ mã, một ứng viên mỗi phía; không có nghi vấn lặp. I/P cùng gross 100000 VND, chứng từ M xác nhận cùng chiều/sự kiện/đơn vị. Hai mốc thanh toán giả lập mặc định 04/12/2026 10:00:00 UTC+7. Phiếu S-I/S-P chứng minh hai raw biểu thị thanh toán thành công tại cùng mốc rà. Thay đổi ở dòng ca ghi đè mặc định trong đúng chiều đó; tham chiếu A/B/C nhập lại dữ kiện và chứng từ của ca dẫn, không mang theo outcome giả định. Δt ghi tại dòng nghĩa là mốc P lệch so với I từng ấy giây, cùng quy ước M. Không diễn giải căn cứ S như chứng từ phí/thời gian.

**Cách tái hiện.** Lần từ từng nguồn và phiếu của Dxx, xét A rồi đối chiếu B/C với nguyên văn nguồn. Ghi các chiều theo thứ tự *liên kết / trùng / so status / tiền / phí / thời gian*, áp bảng tổng hợp và tra bậc ưu tiên; so cả lý do chính/phụ và đối tượng còn cần rà. Trong cột chiều: 1 là cặp hợp lệ, 0 là chưa ghép; — là không có dấu hiệu trùng; NA là không áp dụng, unknown là thiếu căn cứ. OK là SUCCESS/SUCCESS; S:F, S:P, F:F lần lượt là thành công/thất bại, thành công/đang xử lý và thất bại/thất bại. Tiền số là Δ theo VND; bridge là gross/net khác cơ sở. full/partial/unexpl/unknown/conflict dẫn tới ngữ nghĩa BR-B-05, in/out dẫn tới BR-C-03. S/F/X/U/O giải nghĩa ở [bảng quyết định](phase_2_decision_table.md). Mã phụ không có nghĩa là “0 giao dịch”. Với ca thiếu phía, chỉ truy các ghi nhận hiện có.


**Cách đọc bổ sung.** Định nghĩa chiều lần lượt Matching/Duplicate/Status/Amount/Fees/Timing; dấu ? đầu tiên báo phạm vi chưa rõ. Dấu chấm phẩy phân biệt hai đơn vị hoặc hai biến thể. Mỗi reason dùng mức xác nhận, hành động và bằng chứng trong từ điển; src là dữ kiện và chứng từ của chính ca, được bảo toàn cả khi mất hiệu lực. D15 chỉ chấm I1 thiếu mã, P1 chưa được giải quyết riêng. Với D33, việc gom hai dòng vào một nhóm chỉ hợp lệ nếu có chứng cứ cạnh tranh: ở đây chưa có H, mỗi dòng là một đơn vị mở, có cùng loại thiếu căn cứ; không suy chúng là một giao dịch.

| UAT / tình huống | Nguồn và chứng từ riêng | Đơn vị | Các chiều | DT | Outcome kỳ vọng | Outcome basis | Primary | Additional | Quan sát trên giấy | AI | HUMAN UAT |
|---|---|---|---|---|---|---|---|---|---|---|---|
| UAT-D01 · Cặp sạch | Mặc định, Δt=+172800. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | d=0, hai SUCCESS, đúng +48h | — | — | Đúng biên +48h, đủ sáu chiều. | PASS | PENDING |
| UAT-D02 · Phí giải thích đủ | B04: 500000/495000, F1=5000, J0. | 1 cặp | 1/—/OK/bridge/full/in | DT-D-05 | F | F1=5000 đủ, r=0 | — | — | Dư 0 có chứng từ, giữ kết quả riêng. | PASS | PENDING |
| UAT-D03 · Phí một phần | B06: 500000/495000, F1=3000. | 1 cặp | 1/—/OK/bridge/partial/in | DT-D-03 | X | r=2000 đã giải thích một phần | F_PART | — | Dư 2000 chưa giải thích. | PASS | PENDING |
| UAT-D04 · Chưa giải thích | B22: hồ sơ đủ F=J=0, 500000/495000. | 1 cặp | 1/—/OK/bridge/unexpl/in | DT-D-03 | X | hồ sơ đủ, r=5000 | F_UNEXP | — | Dư 5000 với hồ sơ đầy đủ. | PASS | PENDING |
| UAT-D05 · Thiếu chứng từ phí | B05: cùng 500000/495000, thiếu F1. | 1 cặp | 1/—/OK/bridge/unknown/in | DT-D-04 | U | thiếu F1 | F_MISSING | — | Khoảng cách 5000 chưa chứng minh phí. | PASS | PENDING |
| UAT-D06 · Tiền đạt, giờ ngoài | C06: +172801 s. | 1 cặp | 1/—/OK/0/NA/out | DT-D-03 | X | Δt=+172801 | T_OUT | — | Δ tiền 0, vượt biên 1 giây. | PASS | PENDING |
| UAT-D07 · Giờ đạt, tiền lệch | I=99999, P=100000. Δt=−172800. | 1 cặp | 1/—/OK/−1/NA/in | DT-D-03 | X | Δ=−1 | A_DIFF | — | −1 VND còn lệch; đúng biên âm đạt. | PASS | PENDING |
| UAT-D08 · Tiền và giờ lệch | I=100001, P=100000; Δt=−172801. | 1 cặp | 1/—/OK/+1/NA/out | DT-D-03 | X | Δ=+1 và Δt=−172801 | A_DIFF | T_OUT | Còn +1 VND và ngoài biên âm một giây. | PASS | PENDING |
| UAT-D09 · Thành công/thất bại | P1 raw failed, phiếu S-P xác nhận thanh toán thất bại. | 1 cặp | 1/—/S:F/0/NA/in | DT-D-03 | X | S-I/S-P khác nghĩa tại T | S_DIFF | — | Khác nghĩa đã được chứng minh. | PASS | PENDING |
| UAT-D10 · Khác tên cùng nghĩa | I1 completed, P1 settled; S-I và S-P xác nhận cùng thanh toán thành công. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | completed/settled cùng nghĩa và sạch | — | — | Hai raw khác nhau vẫn truy được. | PASS | PENDING |
| UAT-D11 · Cùng tên khác nghĩa | I1/P1 raw done; S-I: trả tiền thành công; S-P: chỉ tiếp nhận, đang xử lý. Hai phiếu cùng xác định tình trạng của chính lần thanh toán tại T. | 1 cặp | 1/—/S:P/0/NA/in | DT-D-03 | X | done khác nghĩa tại T | S_DIFF | — | Hai trạng thái khác nghĩa tại cùng mốc rà. | PASS | PENDING |
| UAT-D12 · Thiếu trạng thái | P1 raw ∅ hoặc unmapped; không có căn cứ ánh xạ. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | thiếu căn cứ P | S_UNKNOWN | — | Không suy ra thất bại. | PASS | PENDING |
| UAT-D13 · Thiếu đối tác | A02: chỉ có I1 trong phạm vi. | 1 đơn lẻ | 0/—/NA/NA/NA/NA | DT-D-04 | U | chưa thấy P | M_NO_P | — | Chỉ kết luận thiếu trong lần rà. | PASS | PENDING |
| UAT-D14 · Thiếu nội bộ | A03: chỉ có P1. | 1 đơn lẻ | 0/—/NA/NA/NA/NA | DT-D-04 | U | chưa thấy I | M_NO_I | — | P1 còn nguyên, chưa tính cho cặp. | PASS | PENDING |
| UAT-D15 · Thiếu tham chiếu | A04: I1 thiếu mã, P1 có R. | I1 thiếu mã; P1 rà riêng | 0/—/NA/NA/NA/NA | DT-D-04 | U | mã thiếu | M_REF | — | Tiền/giờ giống nhau chưa lập cặp. | PASS | PENDING |
| UAT-D16 · Một–nhiều | A05: I1 và P1/P2 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 1:2 mở | M_MULTI | — | Giữ đủ hai ứng viên P. | PASS | PENDING |
| UAT-D17 · Nhiều–một | A06: I1/I2 và P1 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 2:1 mở | M_MULTI | — | Giữ đủ hai ứng viên I. | PASS | PENDING |
| UAT-D18 · Nhiều–nhiều | A07: I1/I2 và P1/P2 có R. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | 2:2 mở | M_MULTI | — | Không ghép theo vị trí. | PASS | PENDING |
| UAT-D19 · Nhập lại nguyên vẹn | A08: L8 dẫn I1/I2 về G/7 nguyên vẹn; P1 duy nhất. | 1 cặp | 1/replay/OK/0/NA/in | DT-D-06 | S | L8 xác nhận nhập lại, cặp sạch | — | — | Hai lần xuất hiện, một ứng viên, không tạo lý do trùng. | PASS | PENDING |
| UAT-D20 · Trùng thực sự | A10: X10 xác nhận I1/I2 cùng sự kiện và có ghi thừa; P1 chưa ghép. I1 có hai phiếu trạng thái mâu thuẫn tại cùng mốc. | nhóm mở | 0/dup/NA/NA/NA/NA | DT-D-03 | X | X10 xác nhận ghi thừa | M_MULTI | DUP_TRUE, E_CONFLICT | Trùng đã xác nhận ở nhóm; trạng thái I1 tranh chấp, chưa so cặp. | PASS | PENDING |
| UAT-D21 · Giao dịch riêng cùng mã | A11: X11a/b chứng minh I1/I2 độc lập, P1 chưa xác định. | nhóm mở | 0/independent/NA/NA/NA/NA | DT-D-04 | U | X11a/b riêng, còn 2:1 | M_MULTI | — | Giữ hai giao dịch riêng, không gắn DUP_TRUE. | PASS | PENDING |
| UAT-D22 · Nghi vấn trùng | A12: I1/I2 cùng mã và tiền, thiếu chứng từ sự kiện. | nhóm mở | 0/suspect/NA/NA/NA/NA | DT-D-04 | U | chưa chứng minh nguồn gốc | M_MULTI | DUP_SUSPECT | Chưa phân biệt nhập lại với hai sự kiện. | PASS | PENDING |
| UAT-D23 · Nhập lại thay đổi | A17: L17, I1=500, I2=510 VND. | nhóm mở | 0/changed/NA/NA/NA/NA | DT-D-04 | U | L17 không xác nhận nguyên vẹn | M_MULTI | DUP_CHANGED | Giữ cả hai, thay đổi quan sát được nhưng danh tính chưa giải quyết. | PASS | PENDING |
| UAT-D24 · Khác cơ sở tiền | I1/P1 đều 100000, M chưa xác định gross/net. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | chưa có cùng cơ sở | A_BASIS | — | Chưa tính Δ dù hai trị số bằng nhau. | PASS | PENDING |
| UAT-D25 · Tiền lỗi | B12: I1 raw 10O000, P1=100000. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | raw 10O000 lỗi | A_VALUE | — | Chữ O còn nguyên, không gắn lệch tiền. | PASS | PENDING |
| UAT-D26 · Mốc thời gian thiếu | C11: P1 có dòng nhưng thiếu giờ. | 1 cặp | 1/—/OK/0/NA/unknown | DT-D-04 | U | thiếu giờ P | T_DATA | — | Chưa kết luận trong/ngoài biên. | PASS | PENDING |
| UAT-D27 · Hai phiếu phí xung đột | B26: F1=5000, F2=3000 cho cùng phí; J0 độc lập. | 1 cặp | 1/—/OK/bridge/conflict/in | DT-D-04 | U | F1/F2 tranh chấp | E_CONFLICT | — | Giả thiết dư 0 không xác nhận phí, giữ J0. | PASS | PENDING |
| UAT-D28 · Phí xung đột và giờ ngoài | B26 và C06, Δt=+172801. | 1 cặp | 1/—/OK/bridge/conflict/out | DT-D-03 | X | T_OUT độc lập +172801 | E_CONFLICT | T_OUT | Có ngoại lệ giờ xác nhận, phí vẫn chưa đủ căn cứ. | PASS | PENDING |
| UAT-D29 · Qua tháng | C16: 30/11 23:59:59 đến 01/12 00:00:01 tại UTC+7. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | cặp sạch dù qua tháng | — | — | Chỉ +2 s, không tự phân bổ kỳ. | PASS | PENDING |
| UAT-D30 · Thiếu dữ kiện cấp dòng | A05: I1, P1/P2 chưa ghép; P2 thiếu tiền và thời điểm. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | nhóm cạnh tranh chưa giải quyết | M_MULTI | A_VALUE, T_DATA | Giữ hai dấu hiệu độc lập ở P2; không tính cho cặp. | PASS | PENDING |
| UAT-D31 · Ba ngoại lệ | P1 failed có chứng từ; I=100001, P=100000; Δt=+172801. | 1 cặp | 1/—/S:F/+1/NA/out | DT-D-03 | X | S_DIFF, Δ=+1, T_OUT | S_DIFF | A_DIFF, T_OUT | Giữ cả ba lý do của một cặp. | PASS | PENDING |
| UAT-D32 · Đảo thứ tự | D30 đọc P2 trước P1, rồi đọc P1 trước P2. | nhóm mở | 0/—/NA/NA/NA/NA | DT-D-04 | U | như D30 sau đảo thứ tự | M_MULTI | A_VALUE, T_DATA | Hai lượt cho cùng nhóm và cùng hai lý do phụ. | PASS | PENDING |
| UAT-D33 · Mọi chiều thiếu căn cứ | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | 2 đơn lẻ | 0/unknown/NA/NA/NA/NA | DT-D-04 | U | thiếu H và dữ kiện | M_KEY | A_VALUE, S_UNKNOWN, T_DATA | Chỉ giữ thiếu dữ liệu quan sát được ở dòng; chưa phát sinh kết luận trùng. | PASS | PENDING |
| UAT-D34 · Cả hai thất bại | S-I/S-P xác nhận raw failed cùng chỉ thanh toán thất bại. | 1 cặp | 1/—/F:F/0/NA/in | DT-D-03 | X | thất bại cuối đã xác nhận, theo lựa chọn X | S_NONFINAL | — | Theo phương án thất bại cuối là ngoại lệ, X/03; theo phương án theo dõi, U/04. Cả hai giữ S_NONFINAL. | PASS | PENDING |
| UAT-D35 · Tổ hợp chưa mô hình hóa | Cặp có hai đánh giá Timing đối nghịch cho cùng mốc, không thể xác định bộ đầu vào hợp lệ. | 1 cặp | 1/—/OK/0/NA/invalid | DT-D-01 | U | logic Timing mâu thuẫn | MODEL_GAP | — | Chặn đầu ra, giữ hai đánh giá và chuyển PO. | PASS | PENDING |
| UAT-D36 · Trạng thái đổi theo thời gian | P1 có pending tại t0, settled tại t1; thiếu căn cứ chọn ảnh chụp cho kỳ rà. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | không chọn được phiên bản tại T | S_UNKNOWN | — | Giữ cả hai phiên bản, không tự chọn mới nhất. | PASS | PENDING |
| UAT-D37 · Cùng bậc ưu tiên | I1 thiếu tiền và P1 thiếu timezone; cặp hợp lệ. | 1 cặp | 1/—/OK/unknown/NA/unknown | DT-D-04 | U | thiếu tiền và zone | A_VALUE | T_DATA | Cùng bậc dữ kiện thiếu; thứ tự mã A trước T. | PASS | PENDING |
| UAT-D38 · Ngoài phạm vi có chứng cứ | Phiếu M xác nhận bản ghi là tổng lô, không phải giao dịch cấp dòng. | đối tượng ngoài | NA/NA/NA/NA/NA/NA | DT-D-02 | O | M xác nhận tổng lô | — | — | Dẫn chứng phạm vi; không ép đánh giá cặp. | PASS | PENDING |
| UAT-D39 · Chưa thể so Timing do sự kiện | C14: I là thanh toán, P là quyết toán. | 1 cặp | 1/—/OK/0/NA/unknown | DT-D-04 | U | loại mốc khác nhau | T_DATA | — | Để mở, nêu loại mốc cần xác minh. | PASS | PENDING |
| UAT-D40 · Ngoại lệ độc lập + logic lỗi | I=100001/P=100000 cùng gross; hai kết luận Timing trái nhau trên cùng mốc. | 1 cặp | 1/—/OK/+1/NA/invalid | DT-D-03 | X | Δ=+1 độc lập với lỗi logic giờ | A_DIFF | MODEL_GAP | Δ=+1 vẫn hợp lệ; cách đánh giá giờ cần trình PO. | PASS | PENDING |
| UAT-D41 · Mất căn cứ của ngoại lệ | P1 ban đầu 100000, I1=100001; phiếu mới tranh chấp chính cơ sở gross của P1. | 1 cặp | 1/—/OK/unknown/NA/in | DT-D-04 | U | bằng chứng d>0 mất hiệu lực | E_CONFLICT | — | Rút A_DIFF, giữ phiếu cũ và mới; chưa tính Δ nghiệp vụ. | PASS | PENDING |
| UAT-D42 · Phạm vi chưa rõ | I1 có mã R, raw tiền có chữ O. Phiếu phạm vi chưa cho biết đây là một dòng hay tổng lô. | đối tượng chờ xác minh | ?/—/NA/NA/NA/NA | DT-D-01 | U | không xác định phạm vi | A_VALUE | — | Chưa biết phạm vi nên không kết luận X; vẫn giữ lỗi raw và hỏi chứng từ phạm vi. | PASS | PENDING |
| UAT-D43 · Ngoài phạm vi có xác nhận | Raw refunded; phiếu G chứng minh đối tượng yêu cầu thực hiện hoàn tiền ngoài DEC-001. | đối tượng ngoài | NA/NA/NA/NA/NA/NA | DT-D-02 | O | G xác nhận yêu cầu thực hiện hoàn | — | — | G xác lập O, raw tự nó chưa đủ. Không ghi thanh toán thất bại. | PASS | PENDING |
| UAT-D44 · Hai thất bại đã đối chiếu | D34, đảo thứ tự hai phiếu; cùng thời điểm và sự kiện thất bại trong phạm vi. | 1 cặp | 1/—/F:F/0/NA/in | DT-D-03 | X | FAILED cuối xác nhận, lựa chọn X | S_NONFINAL | — | Theo đề xuất coi FAILED cuối cùng là ngoại lệ điều kiện thành công, không có S_DIFF. Nếu PO chọn chỉ theo dõi: U/04. | PASS | PENDING |
| UAT-D45 · Hai đang xử lý | S-I, S-P xác nhận pending tại t0, chưa có trạng thái cuối. | 1 cặp | 1/—/P:P/0/NA/in | DT-D-04 | U | pending tại t0 chưa đủ kết luận | S_NONFINAL | — | Hai nghĩa tương thích. Chờ mốc đủ kết luận; nếu PO coi mọi non-success là X: 03. | PASS | PENDING |
| UAT-D46 · Hai raw refunded | I1/P1 cùng raw refunded, không có phiếu phạm vi hay xác nhận sự kiện hoàn. | đối tượng chờ xác minh | ?/—/unknown/NA/NA/NA | DT-D-01 | U | phạm vi đối tượng chưa rõ | S_UNKNOWN | — | Phạm vi mở; lưu cả raw, không gán O hoặc S_DIFF. | PASS | PENDING |
| UAT-D47 · Hai mã rỗng | I1(i1,∅) và I2(i2,∅), không có bằng chứng chung; P không cung cấp ứng viên. | 2 đơn lẻ | 0/—/NA/NA/NA/NA | DT-D-04 | U | hai mã thiếu, hai đơn vị | M_REF | — | Hai đơn vị đơn lẻ; mỗi đơn vị U, một M_REF; không gộp theo ∅. | PASS | PENDING |
| UAT-D48 · Tranh chấp tư cách thành viên | H xác nhận cặp I1/P1 đủ điều kiện A; danh sách rà tay còn chép I1 vào nhóm với I2 thiếu mã, không có chứng cứ cạnh tranh. | 1 cặp + 1 đơn lẻ | 1/—/OK/0/NA/in; 0/—/NA/NA/NA/NA | DT-D-06 + DT-D-04 | S+U | cặp sạch; dòng I2 thiếu mã | —; M_REF | — | Một cặp S và một đơn vị đơn lẻ U; đối chiếu danh sách ứng viên, I1 chỉ ở cặp. Nếu có cạnh tranh thực thì rà lại A trước. | PASS | PENDING |
| UAT-D49 · Ba lần nhận nguyên vẹn | L dẫn I1a/I1b/I1c về cùng G/7; P1 duy nhất, ba bản không đổi. | 1 cặp | 1/replay/OK/0/NA/in | DT-D-06 | S | L và G/7 chứng minh cùng dòng gốc | — | — | 4 lần xuất hiện hai phía → 2 ghi nhận gốc → 2 ứng viên → 1 cặp. Không có mã trùng. | PASS | PENDING |
| UAT-D50 · Một đơn vị ba dấu hiệu | Như D31; phiếu rà liệt kê lý do theo thứ tự đảo T_OUT, A_DIFF, S_DIFF. | 1 cặp | 1/—/S:F/+1/NA/out | DT-D-03 | X | ba sai khác cùng xác nhận | S_DIFF | A_DIFF, T_OUT | Một cặp, một X, ba reason. Căn cứ X gồm cả ba dấu hiệu độc lập. | PASS | PENDING |
| UAT-D51 · Cùng raw khác thời hiệu | I1 và P1 raw done; S-I hiệu lực t0, S-P chỉ mô tả sự kiện khác tại t1; không có ánh xạ P tại t0. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | thiếu ánh xạ P tại t0 | S_UNKNOWN | — | Chưa so được tại t0; không tạo S_DIFF chỉ từ tên hoặc ngày mới nhất. | PASS | PENDING |
| UAT-D52 · Hai trị số bằng nhau có phiếu phí | G=100000, N=100000, F=500 và J=+500 được chứng minh, M yêu cầu cầu nối. Biến thể: I/P cùng gross, d=0, phiếu phí của kỳ khác không liên quan. | 1 cặp | 1/—/OK/bridge/full/in; 1/—/OK/0/NA/in | DT-D-05 + DT-D-06 | F/S | M xác nhận cầu nối; M biến thể xác nhận cùng gross | — | — | Cầu nối bắt buộc cho dư 0 → F; biến thể cùng cơ sở → S. Không chọn cả hai cho một lần đánh giá. | PASS | PENDING |
| UAT-D53 · Cùng hủy có phạm vi | I/P cancelled tại t0; S-I/P xác nhận cùng hủy giao dịch trong phạm vi; PO chưa quyết định cách coi hủy là ngoại lệ. | 1 cặp | 1/—/C:C/0/NA/in | DT-D-04 | U | chính sách hủy chưa chốt | S_NONFINAL | — | Đề xuất giữ U chờ chính sách hủy; nếu PO coi hủy cuối cùng như thất bại: X/03. Không có S_DIFF. | PASS | PENDING |
| UAT-D54 · Thành công và raw hoàn tiền | I paid, P refunded của sự kiện sau đó; G xác nhận giao dịch gốc trong phạm vi, thiếu P tại thời điểm so. | 1 cặp | 1/—/unknown/0/NA/in | DT-D-04 | U | khác sự kiện, thiếu nghĩa P tại T | S_UNKNOWN | — | Không dùng trạng thái hoàn ở sự kiện sau để kết luận lệch cho thanh toán ban đầu. | PASS | PENDING |
| UAT-D55 · Raw success có căn cứ | P1 success thay cho settled; S-P xác nhận cùng thanh toán thành công tại t0. | 1 cặp | 1/—/OK/0/NA/in | DT-D-06 | S | S-P xác nhận success, cặp sạch | — | — | Cặp sạch d=0, trong ngưỡng; raw success được giữ riêng. | PASS | PENDING |

### Lịch sử DRAFT tại CHG-016

Giữ nguyên kỳ vọng và quan sát của lần trình trước để truy thay đổi. Bảng hiện hành ở trên dùng REV-D-01–06.

| UAT / mục tiêu | Đầu vào riêng, chứng từ và nguồn cần truy ngoài mặc định Dxx/I1,P1,H,M,S-I,S-P | Đánh giá từng chiều | DT | Kỳ vọng PROPOSED | Chính | Bổ sung | Quan sát trên giấy | AI | HUMAN UAT |
|---|---|---|---|---|---|---|---|---|---|
| UAT-D01 · Cặp sạch | Mặc định, Δt=+172800. | 1/—/OK/0/NA/in | DT-D-06 | S | — | — | Đúng biên +48h, đủ sáu chiều. Kết quả S. | PASS | PENDING |
| UAT-D02 · Phí giải thích đủ | B04: 500000/495000, F1=5000, J0. | 1/—/OK/bridge/full/in | DT-D-05 | F | — | — | Dư 0 có chứng từ, giữ kết quả riêng. Kết quả F. | PASS | PENDING |
| UAT-D03 · Phí một phần | B06: 500000/495000, F1=3000. | 1/—/OK/bridge/partial/in | DT-D-03 | X | F_PART | — | Dư 2000 chưa giải thích. Kết quả X. | PASS | PENDING |
| UAT-D04 · Chưa giải thích | B22: hồ sơ đủ F=J=0, 500000/495000. | 1/—/OK/bridge/unexpl/in | DT-D-03 | X | F_UNEXP | — | Dư 5000 với hồ sơ đầy đủ. Kết quả X. | PASS | PENDING |
| UAT-D05 · Thiếu chứng từ phí | B05: cùng 500000/495000, thiếu F1. | 1/—/OK/bridge/unknown/in | DT-D-04 | U | F_MISSING | — | Khoảng cách 5000 chưa chứng minh phí. Kết quả U. | PASS | PENDING |
| UAT-D06 · Tiền đạt, giờ ngoài | C06: +172801 s. | 1/—/OK/0/NA/out | DT-D-03 | X | T_OUT | — | Δ tiền 0, vượt biên 1 giây. Kết quả X. | PASS | PENDING |
| UAT-D07 · Giờ đạt, tiền lệch | I=99999, P=100000. Δt=−172800. | 1/—/OK/−1/NA/in | DT-D-03 | X | A_DIFF | — | −1 VND còn lệch; đúng biên âm đạt. Kết quả X. | PASS | PENDING |
| UAT-D08 · Tiền và giờ lệch | I=100001, P=100000; Δt=−172801. | 1/—/OK/+1/NA/out | DT-D-03 | X | A_DIFF | T_OUT | Còn +1 VND và ngoài biên âm một giây. Kết quả X. | PASS | PENDING |
| UAT-D09 · Thành công/thất bại | P1 raw failed, phiếu S-P xác nhận thanh toán thất bại. | 1/—/S:F/0/NA/in | DT-D-03 | X | S_DIFF | — | Khác nghĩa đã được chứng minh. Kết quả X. | PASS | PENDING |
| UAT-D10 · Khác tên cùng nghĩa | I1 completed, P1 settled; S-I và S-P xác nhận cùng thanh toán thành công. | 1/—/OK/0/NA/in | DT-D-06 | S | — | — | Hai raw khác nhau vẫn truy được. Kết quả S. | PASS | PENDING |
| UAT-D11 · Cùng tên khác nghĩa | I1/P1 raw done; S-I: trả tiền thành công; S-P: chỉ tiếp nhận, đang xử lý. | 1/—/S:P/0/NA/in | DT-D-03 | X | S_DIFF | — | Hai trạng thái khác nghĩa tại cùng mốc rà. Kết quả X. | PASS | PENDING |
| UAT-D12 · Thiếu trạng thái | P1 raw ∅ hoặc unmapped; không có căn cứ ánh xạ. | 1/—/unknown/0/NA/in | DT-D-04 | U | S_UNKNOWN | — | Không suy ra thất bại. Kết quả U. | PASS | PENDING |
| UAT-D13 · Thiếu đối tác | A02: chỉ có I1 trong phạm vi. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_NO_P | — | Chỉ kết luận thiếu trong lần rà. Kết quả U. | PASS | PENDING |
| UAT-D14 · Thiếu nội bộ | A03: chỉ có P1. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_NO_I | — | P1 còn nguyên, chưa tính cho cặp. Kết quả U. | PASS | PENDING |
| UAT-D15 · Thiếu tham chiếu | A04: I1 thiếu mã, P1 có R. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_REF | — | Tiền/giờ giống nhau chưa lập cặp. Kết quả U. | PASS | PENDING |
| UAT-D16 · Một–nhiều | A05: I1 và P1/P2 có R. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | — | Giữ đủ hai ứng viên P. Kết quả U. | PASS | PENDING |
| UAT-D17 · Nhiều–một | A06: I1/I2 và P1 có R. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | — | Giữ đủ hai ứng viên I. Kết quả U. | PASS | PENDING |
| UAT-D18 · Nhiều–nhiều | A07: I1/I2 và P1/P2 có R. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | — | Không ghép theo vị trí. Kết quả U. | PASS | PENDING |
| UAT-D19 · Nhập lại nguyên vẹn | A08: L8 dẫn I1/I2 về G/7 nguyên vẹn; P1 duy nhất. | 1/replay/OK/0/NA/in | DT-D-06 | S | — | — | Hai lần xuất hiện, một ứng viên, không tạo lý do trùng. Kết quả S. | PASS | PENDING |
| UAT-D20 · Trùng thực sự | A10: X10 xác nhận I1/I2 cùng sự kiện và có ghi thừa; P1 chưa ghép. I1 có hai phiếu trạng thái mâu thuẫn tại cùng mốc. | 0/dup/NA/NA/NA/NA | DT-D-03 | X | M_MULTI | DUP_TRUE, E_CONFLICT | Trùng đã xác nhận ở nhóm; trạng thái I1 tranh chấp, chưa so cặp. Kết quả X. | PASS | PENDING |
| UAT-D21 · Giao dịch riêng cùng mã | A11: X11a/b chứng minh I1/I2 độc lập, P1 chưa xác định. | 0/independent/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | — | Giữ hai giao dịch riêng, không gắn DUP_TRUE. Kết quả U. | PASS | PENDING |
| UAT-D22 · Nghi vấn trùng | A12: I1/I2 cùng mã và tiền, thiếu chứng từ sự kiện. | 0/suspect/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | DUP_SUSPECT | Chưa phân biệt nhập lại với hai sự kiện. Kết quả U. | PASS | PENDING |
| UAT-D23 · Nhập lại thay đổi | A17: L17, I1=500, I2=510 VND. | 0/changed/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | DUP_CHANGED | Giữ cả hai, thay đổi quan sát được nhưng danh tính chưa giải quyết. Kết quả U. | PASS | PENDING |
| UAT-D24 · Khác cơ sở tiền | I1/P1 đều 100000, M chưa xác định gross/net. | 1/—/OK/unknown/NA/in | DT-D-04 | U | A_BASIS | — | Chưa tính Δ dù hai trị số bằng nhau. Kết quả U. | PASS | PENDING |
| UAT-D25 · Tiền lỗi | B12: I1 raw 10O000, P1=100000. | 1/—/OK/unknown/NA/in | DT-D-04 | U | A_VALUE | — | Chữ O còn nguyên, không gắn lệch tiền. Kết quả U. | PASS | PENDING |
| UAT-D26 · Mốc thời gian thiếu | C11: P1 có dòng nhưng thiếu giờ. | 1/—/OK/0/NA/unknown | DT-D-04 | U | T_DATA | — | Chưa kết luận trong/ngoài biên. Kết quả U. | PASS | PENDING |
| UAT-D27 · Hai phiếu phí xung đột | B26: F1=5000, F2=3000 cho cùng phí; J0 độc lập. | 1/—/OK/bridge/conflict/in | DT-D-04 | U | E_CONFLICT | — | Giả thiết dư 0 không xác nhận phí, giữ J0. Kết quả U. | PASS | PENDING |
| UAT-D28 · Phí xung đột và giờ ngoài | B26 và C06, Δt=+172801. | 1/—/OK/bridge/conflict/out | DT-D-03 | X | E_CONFLICT | T_OUT | Có ngoại lệ giờ xác nhận, phí vẫn chưa đủ căn cứ. Kết quả X. | PASS | PENDING |
| UAT-D29 · Qua tháng | C16: 30/11 23:59:59 đến 01/12 00:00:01 tại UTC+7. | 1/—/OK/0/NA/in | DT-D-06 | S | — | — | Chỉ +2 s, không tự phân bổ kỳ. Kết quả S. | PASS | PENDING |
| UAT-D30 · Thiếu dữ kiện cấp dòng | A05: I1, P1/P2 chưa ghép; P2 thiếu tiền và thời điểm. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | A_VALUE, T_DATA | Giữ hai dấu hiệu độc lập ở P2; không tính cho cặp. Kết quả U. | PASS | PENDING |
| UAT-D31 · Ba ngoại lệ | P1 failed có chứng từ; I=100001, P=100000; Δt=+172801. | 1/—/S:F/+1/NA/out | DT-D-03 | X | S_DIFF | A_DIFF, T_OUT | Giữ cả ba lý do của một cặp. Kết quả X. | PASS | PENDING |
| UAT-D32 · Đảo thứ tự | D30 đọc P2 trước P1, rồi đọc P1 trước P2. | 0/—/NA/NA/NA/NA | DT-D-04 | U | M_MULTI | A_VALUE, T_DATA | Hai lượt cho cùng nhóm và cùng hai lý do phụ. Kết quả U. | PASS | PENDING |
| UAT-D33 · Mọi chiều thiếu căn cứ | I1/P1 cùng R; thiếu H, raw trạng thái thiếu ở cả hai, không có tiền hoặc mốc ở cả hai dòng. | 0/unknown/NA/NA/NA/NA | DT-D-04 | U | M_KEY | A_VALUE, S_UNKNOWN, T_DATA | Chỉ giữ thiếu dữ liệu quan sát được ở dòng; chưa phát sinh kết luận trùng. Kết quả U. | PASS | PENDING |
| UAT-D34 · Cả hai thất bại | S-I/S-P xác nhận raw failed cùng chỉ thanh toán thất bại. | 1/—/F:F/0/NA/in | DT-D-03 | X | S_NONFINAL | — | Cùng nghĩa nhưng không đủ điều kiện thành công. Kết quả X. | PASS | PENDING |
| UAT-D35 · Tổ hợp chưa mô hình hóa | Cặp có hai đánh giá Timing đối nghịch cho cùng mốc, không thể xác định bộ đầu vào hợp lệ. | 1/—/OK/0/NA/invalid | DT-D-01 | U | MODEL_GAP | — | Chặn đầu ra, giữ hai đánh giá và chuyển PO. Kết quả U. | PASS | PENDING |
| UAT-D36 · Trạng thái đổi theo thời gian | P1 có pending tại t0, settled tại t1; thiếu căn cứ chọn ảnh chụp cho kỳ rà. | 1/—/unknown/0/NA/in | DT-D-04 | U | S_UNKNOWN | — | Giữ cả hai phiên bản, không tự chọn mới nhất. Kết quả U. | PASS | PENDING |
| UAT-D37 · Cùng bậc ưu tiên | I1 thiếu tiền và P1 thiếu timezone; cặp hợp lệ. | 1/—/OK/unknown/NA/unknown | DT-D-04 | U | A_VALUE | T_DATA | Cùng bậc dữ kiện thiếu; thứ tự mã A trước T. Kết quả U. | PASS | PENDING |
| UAT-D38 · Ngoài phạm vi có chứng cứ | M xác nhận bản ghi là tổng lô, không phải giao dịch cấp dòng. | NA/NA/NA/NA/NA/NA | DT-D-02 | O | — | — | Dẫn chứng phạm vi; không ép đánh giá cặp. Kết quả O. | PASS | PENDING |
| UAT-D39 · Chưa thể so Timing do sự kiện | C14: I là thanh toán, P là quyết toán. | 1/—/OK/0/NA/unknown | DT-D-04 | U | T_DATA | — | Để mở, nêu loại mốc cần xác minh. Kết quả U. | PASS | PENDING |

<a id="nghiem-thu-phase-2"></a>

## TASK-002F và Phase 2 · DONE · CHG-022

| Quyết định của Product Owner | Căn cứ và điều kiện | Kết quả ngày 10/12/2026 |
| --- | --- | --- |
| PO HUMAN UAT ACCEPT TASK-002F có điều kiện REV-F-06 | «PAYRECON — FINALIZE REV-F-06, CLOSE PHASE 2 & COMMIT/PUSH» §§1, 3–8. Reviewer FINAL REVIEW PASS WITH CONDITIONS. Đã so hai chiều và hai loại quan hệ, không còn cặp lệch, có đủ 26 BR/18 BDR. | Điều kiện đạt, TASK-002F DONE. PO chấp nhận kiểm chứng nghiệp vụ trên giấy cùng giới hạn F25/E40 và 13 OQ chuyển tiếp. |
| PO APPROVE PHASE 2 CLOSURE khi đủ các điều kiện nghiệm thu | «PAYRECON — FINALIZE REV-F-06, CLOSE PHASE 2 & COMMIT/PUSH» §§8–11. TASK-002A–002F DONE, P2-AC-01–07 ACCEPTED, đủ hồ sơ bàn giao, OQ có điều kiện, hồ sơ quản trị đồng nhất. | Phase 2 DONE. Phase 3–8 NOT_STARTED. PO cho phép stage đúng phạm vi, commit và push main sau khi kiểm Git. |

Bằng chứng nghiệm thu cấp task và cấp Phase là chỉ dẫn PO ngày 10/12/2026. Các ô PENDING từng ca và phiếu tại CHG-021 ghi lịch sử. Kết quả 206/206 là AI Verification trên giấy tại CHG-021. F25 tái lập từ tập W, còn kiểm thử raw-to-summary trên cùng bộ dữ liệu hoàn chỉnh thuộc giai đoạn triển khai sau. [Kết quả REV-F-06 và bảng nghiệm thu bảy AC](phase_2_validation_report.md) · [13 OQ OPEN đã được chấp nhận chuyển tiếp](phase_2_business_to_data_handoff.md).

## TASK-002F · Integrated Validation · READY FOR UAT tại CHG-021

**CHG-021 · 09/12/2026.** E DONE theo điều kiện PO. F đã kiểm chứng trên giấy. HUMAN UAT F PENDING, nghiệm thu Phase 2 PENDING. [Báo cáo hồi quy theo từng ca, RTM, BR, DT, KPI, findings](phase_2_validation_report.md) · [Hồ sơ Business-to-Data Handoff](phase_2_business_to_data_handoff.md).

### Phạm vi PO nghiệm thu

Demo MVP theo KH8, DEC-001, hai nguồn giao dịch giả lập I/P. Nhân viên đối soát xem kết quả và tổng kỳ. Chuyên viên rà ngoại lệ lần về nguồn và chứng từ. Bốn đầu ra cần kiểm là Reconciliation Results, Exception List, Source Traceability và Business Summary. Để sau đối soát đơn hàng–tiền về theo ĐH16, Pilot cửa hàng, kết nối thật, quyết toán phức tạp, thực hiện thanh toán/hoàn tiền và quản lý trọn vòng đời tra soát. DEC-001–007/010 APPROVED, DEC-008/009 PROPOSED. Nghiệm thu cấp task A–E lần lượt tại CHG-012/014/016/019/021. 26 BR, DT và KPI Dictionary đã có phê duyệt nghiệp vụ.

### Hồi quy A–E

| Nhóm | ID có trước CHG-021 | Ca bổ sung | AI PASS / FAIL / NOT_VERIFIED | Kiểm lại |
| --- | --- | --- | --- | --- |
| A | 17 | 0 | 17 / 0 / 0 | Đếm ứng viên từ raw/H/L/X |
| B | 26 | 0 | 26 / 0 / 0 | Cơ sở tiền, Δ, phí, J, r và hiệu lực phiếu |
| C | 25 | 0 | 25 / 0 / 0 | Mốc/zone, P−I theo giây, biên hai dấu |
| D | 62 | 0 | 62 / 0 / 0 | Phân hoạch, điều kiện DT và primary/additional |
| E | 49 | E50, E51 | 51 / 0 / 0 | Tập thành viên, giá trị/kỳ/phiên bản, phần thiếu |
| Tổng | 179 | 2 | 181 / 0 / 0 | Hồi quy theo ID gốc |

### UAT tích hợp F01–F25

Mỗi ca là một phạm vi giả lập độc lập. Nếu bảng không chỉ định khác, hai nguồn I/P ở cấp giao dịch, kỳ C tháng 12, phạm vi đã xác nhận, một bản v1 và một mốc chốt T sau các sự kiện. Phiếu H xác nhận hệ mã chung, M xác nhận cùng gross/chiều thu VND, mốc thanh toán cùng sự kiện có offset +07 và chính xác đến giây. Raw mặc định là 100000 VND mỗi phía, paid/settled có S-I/S-P hiệu lực và hai mốc trùng nhau. Ưu tiên dữ kiện nêu riêng trên dòng F, rồi tới dữ kiện nguồn được dòng đó dẫn lại. Các ca D trong cột đối chứng dùng để so nhánh quyết định. Ví dụ F01 dùng Δt=0, còn D01 kiểm cùng nhánh ở biên +172800 s. Ca dẫn W hoặc bộ báo cáo giữ đúng dữ kiện của nguồn đó, không bổ sung raw còn thiếu.

Đọc từ trái sang phải: I/P và chứng từ → ứng viên, phân hoạch, đánh giá các chiều → Results có DT/outcome và basis → Exception List giữ primary/additional và mức xác nhận của mã → Traceability giữ vị trí, nguồn, chứng cứ và lần đánh giá → Summary đếm đơn vị tại T. ID chứng từ không mang tên riêng dùng vị trí **Fxx / phía / dòng và chứng từ của fixture**. Trong cột quan sát, mỗi cụm mã đi theo thứ tự primary rồi additional, dấu “/” tách đơn vị, lần rà hoặc biến thể theo mô tả. NA là ngoài miền, UNKNOWN là thiếu căn cứ. Trường hợp không có reason không phát sinh phiếu ngoại lệ chỉ vì mục đích đếm. Với U cần rà, giữ đơn vị kể cả khi chưa có reason. Mã và mức xác nhận tra đúng danh mục D. S/F/X/U/O là RECONCILED/EXPLAINED/EXCEPTION/INCONCLUSIVE/OUT_OF_SCOPE.

| UAT | Mục tiêu | I/P, chứng từ và phạm vi đặc thù | Ứng viên, phân hoạch, so tiền/phí, giờ và trạng thái | Đường truy, đối chứng | DT/outcome hoặc yêu cầu tổng hợp kỳ vọng | Quan sát trên giấy, mã theo thứ tự | Basis, Exception List và đóng góp Summary cần đối chiếu | AI | HUMAN |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F01 | Cặp trực tiếp | I1(i,0012) paid, P1(p,0012) settled. H, M, S-I/P. | 1:1 → cặp. 100000−100000=0, Δt=0, SUCCESS/SUCCESS | D01 | 06 S | 06 S · — | Không reason. B=1/1, Δ=0. | PASS | PENDING |
| F02 | Cầu nối có điều chỉnh | I1 gross 100000, P1 net 98500, phiếu Fee 2000, J +500 cùng giao dịch. | 1:1. G−F+J−N=0, Δ trực tiếp NA, giờ 0, hai SUCCESS | D02 | 05 F | 05 F · — | Không reason. B=1/1, A=0/1, ΣFee=2000, ΣJ=500, r=0 trên 1/1. | PASS | PENDING |
| F03 | Biên tiền hai dấu | Hai reference riêng. I=100000 mỗi cặp, P=99999 và 100001. M cùng gross. | Hai cặp độc lập, Δ=+1/−1, giờ 0, trạng thái tương thích | D07 D07 | 03 X / 03 X | 03 X / 03 X · A_DIFF / A_DIFF | A_DIFF mỗi cặp. X=2/2, ΣΔ=0, Σd=2. | PASS | PENDING |
| F04 | Ngoài biên giờ | P1 thanh toán sau I1 đúng 172801 giây. M xác nhận offset, cùng sự kiện. | 1:1, tiền bằng, SUCCESS/SUCCESS, dₜ=172801 | D06 | 03 X | 03 X · T_OUT | T_OUT. X=1/1, ngoài 1/1 mặc dù d=0. | PASS | PENDING |
| F05 | Ba chiều sai | D31/I1=100001, P1=100000 failed. B xác nhận khác nghĩa tại T. P muộn 172801 s. | 1:1, +1 VND, +172801 s, SUCCESS/FAILED | D31 | 03 X | 03 X · S_DIFF + A_DIFF + T_OUT | S_DIFF chính, thêm A_DIFF, T_OUT. Một X, ba A(c), không nhân tiền. | PASS | PENDING |
| F06 | Ngoại lệ còn hiệu lực | D28: F1/F2 mâu thuẫn cùng phí, phiếu giờ độc lập chứng minh +172801 s. | 1:1, r UNKNOWN, ngoài 48h, hai SUCCESS | D28 | 03 X | 03 X · E_CONFLICT + T_OUT | E_CONFLICT chính, thêm T_OUT. Basis là Timing. X=1, r thiếu 1. | PASS | PENDING |
| F07 | Xem lại bằng chứng | D41 ở T1. T0 có M xác nhận Δ=+1. T1 có phiếu mâu thuẫn cùng cơ sở tiền, giữ cả hai. | Một cặp ở mỗi lần, giờ đạt, trạng thái sạch, Δ từ +1 thành chưa xác nhận | D07 D41 | 03 X / 04 U | 03 X / 04 U · A_DIFF / E_CONFLICT | A_DIFF ở T0, E_CONFLICT tại T1. Tách hai bản, X/I=1/1 rồi 0/1. | PASS | PENDING |
| F08 | Thiếu P | D13, I1 tham chiếu R, đã rà tập P trong phạm vi. | 1:0 → dòng I. Tiền/giờ/so trạng thái cấp cặp NA | D13 | 04 U | 04 U · M_NO_P | M_NO_P. I=1, Uᵢ=1. Ghi rõ phía thiếu, kỳ và phạm vi đã rà. | PASS | PENDING |
| F09 | Nhóm cạnh tranh | D16–18. Ba bộ độc lập, H cùng hệ, cùng R trong từng bộ. | 1:2, 2:1, 2:2 → một nhóm mỗi bộ. Chưa có cặp, các phép so cấp cặp NA | D16 D17 D18 | 04 U / 04 U / 04 U | 04 U / 04 U / 04 U · M_MULTI / M_MULTI / M_MULTI | M_MULTI trên từng nhóm. Mỗi bộ Uᵢ=1. Giữ ba/bốn vị trí theo bộ. | PASS | PENDING |
| F10 | Nhập lại nguyên vẹn | D19. L8 lần hai xuất đúng bản G/7 nguyên vẹn. | Hai lần xuất I, một ứng viên I, một ứng viên P → một cặp. 0 VND, trong ngưỡng, hai SUCCESS | D19 | 06 S | 06 S · — | Không reason. Nᵢ=1, S=1. Giữ G/7, hai lần xuất và L8. | PASS | PENDING |
| F11 | Bản sau thay đổi | D62. L dẫn P1 và P2 tới P/7, raw 100000 so 100001. | I1/P1/P2 → một nhóm 1:2. Danh tính đạt, nguyên vẹn không đạt. So cặp NA | D62 | 04 U | 04 U · M_MULTI + DUP_CHANGED | M_MULTI chính, DUP_CHANGED bổ sung. Uᵢ=1, tổng đại diện của P/7 chưa xác định. | PASS | PENDING |
| F12 | Ghi thừa có chứng cứ | D20, X10 xác nhận ghi thừa, giữ chứng từ mâu thuẫn khác như fixture. | Hai I cạnh tranh một P → một nhóm, không chọn ứng viên. Các phép so cặp NA | D20 | 03 X | 03 X · M_MULTI + DUP_TRUE + E_CONFLICT | M_MULTI chính, DUP_TRUE và E_CONFLICT bổ sung. Basis là X10. Một X, giữ hai gốc. | PASS | PENDING |
| F13 | Sự kiện độc lập chung mã | D21, X11a/b chứng minh hai sự kiện khác nhau có cùng R. | Hai I hợp lệ, một P. Nhóm 2:1, phép so cặp NA | D21 | 04 U | 04 U · M_MULTI | M_MULTI, Uᵢ=1. Không giảm hai ứng viên I. | PASS | PENDING |
| F14 | Thiếu định danh | Hai phạm vi độc lập. a: chỉ I1 thiếu mã. b: I1/P1 cùng R nhưng thiếu H, mỗi dòng có raw còn lại hợp lệ. Cả hai bộ nguồn đã rà. Đối chứng A04/A16, D15/D33. | a: 1 dòng I chưa nhận diện. b: 2 dòng đơn, chưa nối. Các phép so cấp cặp NA. | A04/A16, D15/D33 | 04 U / 04 U / 04 U | 04 U / 04 U / 04 U · M_REF / M_KEY / M_KEY | a: M_REF, Uᵢ=1. b: M_KEY từng dòng, Uᵢ=2. Giữ dấu hỏi về hệ mã và mã gốc. | PASS | PENDING |
| F15 | Cơ sở tiền | E50/B09: I/P 100000 thiếu xác minh cơ sở. Bộ thứ hai D58: G100000/N99500, F500 chưa xác minh. | Hai cặp, cùng giờ và trạng thái sạch. Cặp 1 Δ UNKNOWN. Cặp 2 Δ NA, r UNKNOWN | D24 D58 | 04 U / 04 U | 04 U / 04 U · A_BASIS / F_MISSING | A_BASIS rồi F_MISSING. Δ đủ/thiếu/ngoài 0/1/1, r 0/1 trên tập cần cầu nối. | PASS | PENDING |
| F16 | Trạng thái chưa thành công | D44/D45/D61 tại T. Hai FAILED cuối cùng, hai PENDING, rồi tổ hợp thiếu chính sách theo D61. | Từng cặp đủ H, tiền/giờ sạch. Kiểm S-I/P và hiệu lực theo từng bộ | D44 D45 D61 | 03 X / 04 U / 01 U | 03 X / 04 U / 01 U · S_NONFINAL / S_NONFINAL / MODEL_GAP | S_NONFINAL, S_NONFINAL, MODEL_GAP. Một X vì thất bại cuối cùng, hai U, không gắn S_DIFF. | PASS | PENDING |
| F17 | Phạm vi Q và O | D42: ghi nhận chưa rõ là dòng hay tổng lô, raw lỗi. D38: M xác nhận tổng lô. | Hai đối tượng Q/O, phép so cấp cặp NA. Giữ raw và chứng từ xác định phạm vi. | D42 D38 | 01 U / 02 O | 01 U / 02 O · A_VALUE / — | A_VALUE ở Q, O trình riêng. NΩ=2, Nᵢ=0, B chưa xác định. | PASS | PENDING |
| F18 | Qua tháng | D29/E30. 30/11 23:59:59 và 01/12 00:00:01 +07. Kỳ C=12. | 1:1, cùng gross và SUCCESS. Δt=+2 s dù ngày/tháng khác | D29 | 06 S | 06 S · — | Không reason. S=1 trong C=12, vẫn truy ngày nguồn I tháng 11. | PASS | PENDING |
| F19 | Phân hoạch thay đổi | D60, T0 thiếu L, T1 L chứng minh P1/P2 nguyên vẹn tại P/7. | T0 1:2 → nhóm. T1 1:1 → cặp, tiền/giờ bằng, hai SUCCESS | D60.a D60.b | 04 U / 06 S | 04 U / 06 S · M_MULTI / — | M_MULTI tại T0, không reason T1. B=0/1 rồi 1/1. N mỗi bản 1. | PASS | PENDING |
| F20 | Reason và vị trí | D57: P/7 thiếu tiền, P/8 raw 1O, H cùng R với I1; đổi thứ tự đọc dòng. | Một nhóm 1:2, so cặp NA. Ghi A_VALUE cấp dòng, giữ cả hai vị trí. | D57 | 04 U | 04 U · M_MULTI + A_VALUE | M_MULTI chính, A_VALUE bổ sung. Uᵢ=1, A(A_VALUE)=1, V(A_VALUE)=2. | PASS | PENDING |
| F21 | Triệt tiêu chênh có dấu | Hai cặp riêng. I1=I2=100000, P1=95000, P2=105000 cùng gross. | Hai cặp, giờ 0, hai SUCCESS. Δ=+5000/−5000. | D07 D07 | 03 X / 03 X | 03 X / 03 X · A_DIFF / A_DIFF | Hai X do A_DIFF. ΣΔ=0, Σd=10000, độ phủ 2/2. | PASS | PENDING |
| F22 | Residual một phần | Tập W chỉ lấy F1,F2,U1. G/N, Fee và J như E40. | Ba cặp cầu nối với giờ trong ngưỡng. Hai hồ sơ đủ, U1 thiếu căn cứ phí và J. | D02 D02 D58 | 05 F / 05 F / 04 U | 05 F / 05 F / 04 U · — / — / F_MISSING | F_MISSING ở U1, B=2/3. Σr=0 và Σabs(r)=0 trên 2/3. U1 chưa có r. | PASS | PENDING |
| F23 | Rỗng và thiếu nguồn | E11 và E43, kỳ C rỗng có xác nhận của hai nguồn so với kỳ mới nhận một phần. | Rỗng xác nhận → không ứng viên/đơn vị, các chiều NA. Thiếu nguồn → chỉ các quan sát đã nhận. | E11 E43 | Rỗng ≠ thiếu | 0 đơn vị ở kỳ rỗng, 0/0 chưa xác định. Kỳ thiếu chỉ nhận 1/2 nguồn. | Kỳ rỗng NΩ=0 và B chưa xác định. Kỳ thiếu ghi nguồn vắng, chỉ phần quan sát, hoãn KPI toàn kỳ. | PASS | PENDING |
| F24 | Chồng phạm vi và phiên bản | E44: a={S1,X1}, b={X1,U1}. Phiếu nhận diện X1 cùng bản tại T. Biến thể thiếu phiếu. | Cùng bản → ba đơn vị; khác bản/chưa chứng minh thành viên → giữ báo cáo riêng. Giữ đánh giá chi tiết. | E44 E36 | Hợp 3 hoặc giữ riêng | 3 đơn vị phân biệt, B=1/3, thiếu chứng cứ → báo riêng | S1 sạch, X1 và U1 nằm trong tập rà. B hợp=1/3. Mỗi số truy đơn vị và phiên bản. | PASS | PENDING |
| F25 | Tái lập toàn kỳ | W nguyên văn E01/E40 tại cùng T, v1/C. Chỉ dùng các thành viên có trong hồ sơ. | 10 đơn vị, 8 cặp trong I. S1–4/F1–2/X1/U1/Q1/O1. Phân hoạch, tiền, giờ và reason như bảng dưới. | E40 | W | S/F/X/Uᵢ/Uq/O=4/2/1/1/1/1. B=6/8. Δ=+5, Σd=5, Fee=2000, J=0, r=0 trên 2/3. Timing 7/1/0, max 172801 s. | ΣΔ=5, Σd=5, phí=2000, J=0 trên phần xác nhận, r=0 trên 2/3, Timing 8/8. Review X1/U1/Q1. | PASS | PENDING |

**Đối chứng W cho F25.** Hai nguồn đã được quy về thành viên E40. S1–4 mỗi cặp 100000/100000; X1 là 100005/100000, +172801 s, S_DIFF chính, A_DIFF và T_OUT bổ sung. F1/F2 mỗi cặp G100000, Fee1000, J0, N99000, r=0. U1 là G100000/N99500 thiếu phiếu phí, J chưa xác nhận. Q1 có A_VALUE; O1 có chứng cứ ngoài phạm vi. Bảy cặp còn lại trong tập Timing có Δt=0. Từ đây tính được Ω=10, I=8, Q=1, O=1. B/A/X/Uᵢ/U toàn tập/C so sánh lần lượt là 75,00% / 50,00% / 12,50% / 12,50% / 20,00% / 85,71%. Phần tiền trực tiếp đủ 5/5, r đủ 2/3, Timing đủ 8/8, trung bình có dấu và độ lớn đều 21600,125 s. Confirmed có X1, Review có X1/U1/Q1 với 5 quan hệ mã–đơn vị. Chỉ tính tổng J=0 trên hai cặp có chứng cứ. Chi tiết tập loại và phép tính ở báo cáo F.

Theo KPI-08, trên tám cặp I đã nhận ở W, tổng quan sát I gross = 800005 VND. Phía P gross = 500000 VND trên S1–4/X1 và P net = 297500 VND trên F1/F2/U1. U1 có giá trị raw G/N hợp lệ cho hai tổng theo cơ sở, nhưng thiếu chứng từ để tính r. Q1/O1 không cung cấp khoản tiền so được cho tập này. Giữ ba tổng nguồn riêng.

### Findings và giới hạn

| ID | Phát hiện | Ảnh hưởng | Điều kiện xử lý |
| --- | --- | --- | --- |
| FIND-F-01 | E28 đổi phân loại trong lịch sử, raw giống từng ký tự | DEC-003/007, B-01/E-04/07, DT04, KPI09/13, E28/50, TB | Đã đối chiếu. Hai ngoài miền khác trường hợp thiếu cơ sở. Không cần quyết định mới. |
| FIND-F-02 | E49 có q chưa rõ phạm vi và không có mã đủ điều kiện. E51 phân biệt lỗi thiếu primary có thể tính được | DEC-010/007, D-02/04/E-03, DT01/03/04, KPI07, E49/51, EB | Đã đối chiếu. Nếu nguồn thực thiếu primary dù có mã, giữ quần thể và rà chi tiết trước khi công bố phân bố đầy đủ. |
| FIND-F-03 | Các bản UAT cũ và đề xuất trước phê duyệt vẫn ghi PENDING/DRAFT hoặc kết quả ở mốc cũ | DEC-002–007/010, A–E, DT/KPI, các ca hồi quy, RETB | Phân biệt theo mốc CHG và phạm vi quyết định. Giữ bằng chứng từng ca và nghiệm thu cấp task riêng. |
| FIND-F-04 | Chưa có quyết định HUMAN cho F và cho Phase 2 | P2-AC-06, mọi đầu ra | Cổng PO bắt buộc để nghiệm thu/đóng Phase. Không chặn việc trình hồ sơ F. |

25/25 ID F đạt AI Verification. Tổng cộng 206 ID, 206 AI PASS, 0 FAIL, 0 NOT_VERIFIED cấp ca trên giấy. Tính cả biến thể trong từng ID, chưa kiểm nghiệp vụ nguồn thật hoặc toàn bộ tổ hợp ngoài demo. Phần nghiệm thu của P2-AC-06 chờ người có thẩm quyền.

### Bảng kiểm tiêu chí Phase 2

| ID | Nguyên văn PLAN | Cách kiểm | Bằng chứng cần | Bằng chứng thực tế | AI Verification | Reviewer | HUMAN | Finding mở | Điều kiện đóng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P2-AC-01 | Ma trận bao phủ hai vai trò, hai nguồn và bốn đầu ra. Mỗi đầu ra có nhu cầu người dùng và ít nhất một ca UAT. | Lần hai chiều theo vai trò | 20 REQ, I/P, bốn đầu ra và UAT | RTM A-01–E-04, F08/F20/F25 và ma trận đầu ra | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Không có khoảng trống demo | PO lần một kết quả, một phiếu và một số tổng |
| P2-AC-02 | DEC-002–007 đều có kết quả xử lý rõ. Mỗi BR dùng để triển khai có đủ 13 trường và bằng chứng quyết định PO đúng phạm vi. Phần để sau có quyết định cùng ảnh hưởng đến bàn giao. | Kiểm trường và thẩm quyền | 26 BR, 13 trường, quyết định và bằng chứng | Bảng BR, Decision Log và CHG-011/013–015/018/020. DEC-008/009 tách riêng | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Câu hỏi thực địa ghi ở handoff | PO xác nhận đúng phạm vi từng quyết định |
| P2-AC-03 | BA/PO tái hiện được ví dụ đầu vào, kết quả kỳ vọng và cách nhận biết ngoại lệ của từng BR. Bảng quyết định giải thích được ca thiếu một phía, thiếu chứng từ, biên và nhiều dấu hiệu thuộc phạm vi đã duyệt. | Tái chạy theo nguồn và nhánh | Dữ kiện, kỳ vọng, biên và nhiều dấu hiệu | Hồi quy A–E, F03/06/08/09/15/16/20, ma trận D và bảy bước | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Độ phủ theo lớp, chưa thử dữ liệu thật | PO tự tái hiện ca đã chọn |
| P2-AC-04 | Từ kết quả hoặc ngoại lệ, truy được từng ghi nhận nguồn hiện có, phía thiếu và BR áp dụng. Ví dụ bảo toàn mã dạng chuỗi, giá trị VND chính xác và ngữ nghĩa thời gian theo quy ước `Asia/Ho_Chi_Minh`. | Truy ngược và so raw | Vị trí I/P hoặc phía thiếu, chuỗi, VND, thời gian | A13, B23–25, C15–16, D60/62, F08/11/18/19 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | H/L/M của từng ca chỉ hiệu lực trong demo | PO đối chiếu raw với kết quả |
| P2-AC-05 | BA/PO tính lại từng KPI đã chọn từ chi tiết, khớp kỳ vọng và giải thích từng khoản tính vào hoặc loại ra. | Tính lại từ thành viên | 13 KPI, tử/mẫu, tập tiền/giờ và phần loại | E01–51, W/E40 và F21–25, ΣΔ=5, r=0 trên 2/3, Timing 8/8 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Điểm giữa khi làm tròn còn mở, W không phụ thuộc | PO tính lại W từ 10 thành viên |
| P2-AC-06 | Báo cáo F đối chiếu từng AC với bằng chứng thực tế và nêu phần chưa kiểm chứng. PO ghi kết quả HUMAN UAT và quyết định nghiệm thu hoặc làm lại. | Đối chiếu từng AC và hai quyết định HUMAN | Báo cáo bảy AC, giới hạn, phiếu F và phiếu Phase | Bảng này và hai phiếu HUMAN UAT. AI đã lập báo cáo, PO chưa ghi kết quả F/Phase | NOT_VERIFIED toàn tiêu chí · phần báo cáo AI đạt | Chờ ChatGPT Reviewer | PENDING | Phần HUMAN chưa thể kiểm chứng | PO ghi hai quyết định riêng, điều kiện hoặc yêu cầu làm lại |
| P2-AC-07 | **Business-to-Data Handoff.** Với từng BR dự kiến bàn giao, F kiểm tra đặc tả và ma trận có đủ căn cứ để xác định yêu cầu dữ liệu, thông tin cần từ từng nguồn, ý nghĩa nghiệp vụ, quy tắc chất lượng và yêu cầu truy vết về từng ghi nhận nguồn. Mỗi nội dung có căn cứ hoặc được ghi rõ là vấn đề mở. | Lần từng BR sang yêu cầu dữ liệu và nguồn | 26 đường BR→BDR, grain, chất lượng, truy vết và OQ | Bảng BR, BDR-01–18, DQ-01–11, bốn đầu ra, OQ-F-01–13 | PASS trên giấy | Chờ ChatGPT Reviewer | PENDING | Phần chặn cục bộ ghi tại từng OQ | Reviewer và PO kiểm handoff trước khi giao Phase 3 |

### Phiếu HUMAN UAT tổng thể

| Phần | Việc Reviewer và PO tái hiện | Minh chứng |
| --- | --- | --- |
| Phạm vi | Chọn một kết quả nhân viên cần và một ngoại lệ chuyên viên cần, lần về I/P và phần thiếu. | DEC-001, RTM, F08/20 |
| Quy tắc | Rà 26 BR, tám quyết định, căn cứ PO, nghiệm thu A–E. Kiểm E28/E49 và hai đối chứng. | Báo cáo F, CHG-011–021, E50/51 |
| Tích hợp | Tái hiện X độc lập khi có tranh chấp phí, đối chiếu bản trước/sau và tái tính W từ 10 đơn vị. | F06/07/19/25, bảng D và KPI |
| Tiêu chí giai đoạn | Ghi kết quả từng AC, ID có sai khác, giá trị kỳ vọng/thực tế, bằng chứng và điều kiện nếu có. | Bảng P2-AC-01–07 trên, findings |
| Bàn giao | Từ một BR bất kỳ tới BDR, DQ, nguồn, output, OQ và phần Phase 3 cần giữ mở. | BDR-01–18, DQ-01–11, OQ-F-01–13 |

| Quyết định độc lập | Trạng thái | PO chọn khi nghiệm thu | Người/ngày/bằng chứng | Điều kiện, chủ xử lý và tiêu chí kiểm lại |
| --- | --- | --- | --- | --- |
| Nghiệm thu TASK-002F | PENDING | ACCEPT / ACCEPT WITH CONDITIONS / REWORK REQUIRED | Chờ PO ghi riêng cho F | Chờ PO ghi ID và kết quả |
| Nghiệm thu và quyết định đóng Phase 2 | PENDING · Phase 2 IN_PROGRESS | ACCEPT / ACCEPT WITH CONDITIONS / REWORK REQUIRED | Chờ PO ghi riêng cho Phase | Chờ PO ghi AC, điều kiện và quyết định trạng thái |

Reviewer F chờ quyết định. PO có thể ghi hai quyết định trong cùng phiên với bằng chứng riêng. Phase 3 NOT_STARTED.

## TASK-002E · DONE · CHG-021

**PO HUMAN UAT ACCEPT TASK-002E có điều kiện — 09/12/2026.** Reviewer FINAL REVIEW PASS. Tại «CLOSE TASK-002E & EXECUTE TASK-002F», §§1–5, PO cho phép đóng E khi hai điều kiện đạt và giao F sau đó. Dưới đây là bằng chứng AI kiểm tra điều kiện. Các ô HUMAN từng ca ghi nhận lịch sử riêng.

### E28 và đối chứng E50

So từng ký tự ở cột dữ kiện CHG-019 và CHG-020 được cùng chuỗi `a: I=100 USD, P=100 VND; b: 100000 gross/100000 net chưa có M xác nhận cơ sở so trực tiếp`. Bản DRAFT đếm 0 đủ / 2 thiếu. Bản duyệt phân loại 0 đủ / 0 thiếu / 2 ngoài miền. Hai giá trị b đã có nhãn gross và net. M chưa xác nhận phép so trực tiếp. Chỉ phân loại và mẫu số đổi. Giữ raw I/P, nhãn cơ sở và dấu vết M ở cả hai bản. DEC-003, DEC-007, BR-B-01–03, BR-E-04/07, KPI-09/13.

| Ca và chứng cứ | Miền Δ | Điều kiện | ΣΔ / Σabs(Δ) | Đóng góp đủ/mẫu Coverage |
| --- | --- | --- | --- | --- |
| E28.a · USD/VND | Ngoài | Hai tiền tệ đã xác định | Loại cả hai giá trị | 0/0 |
| E28.b · gross/net | Ngoài | Hai cơ sở khác nhau đã xác định | Loại khỏi Δ trực tiếp | 0/0 |
| UAT-E50 · B09 · I1/P1 liên kết, 100000/100000 VND, M chưa xác định gross/net | Chưa thể xác định đủ điều kiện so, giữ trong tập cần chứng cứ | Thiếu ngữ nghĩa tiền | Chưa xác định cả hai tổng | 0/1 = 0% |
| E26 · cùng cơ sở, raw sai/thiếu | Thuộc miền | Thiếu giá trị hợp lệ | Chưa xác định cho cặp thiếu | 0/1 cho cặp thiếu |
| E19 · cặp hợp lệ, cùng cơ sở | Thuộc miền | Hai giá trị đúng VND | Cộng I−P và abs(I−P) theo từng cặp | 1/1 mỗi cặp đủ |

Khi chạy riêng E28, mẫu số bằng 0, tỷ lệ chưa xác định. E50 độc lập với E28, đối chiếu B09 cho 0 đủ, 1 thiếu, 0 ngoài. **AI E50 PASS**, HUMAN từng ca PENDING.

### E49 và đối chứng E51

x có basis ngoại lệ độc lập, S_DIFF bậc 4, A_DIFF bậc 5, T_OUT bậc 6. u thiếu chứng từ phí, F_MISSING tại u/7 được dẫn hai lần ở cùng vị trí. q có basis phạm vi chưa xác minh của DT-D-01, không có reason độc lập. o ngoài tập rà. P đếm đơn vị có mã chính, A đếm đơn vị mang mã ở bất cứ vai trò nào, V đếm vị trí phân biệt theo mã. Trong Confirmed, P(S_DIFF)=1, A(S_DIFF/A_DIFF/T_OUT)=1 từng mã. Trong Review thêm P(F_MISSING)=1, A(F_MISSING)=1, V(F_MISSING)=1. Các mã khác bằng 0 trên tập đã xác định. q vẫn trong Review.

| Đầu vào | Tập | Đơn vị | ΣP | Thiếu chính | ΣA | Kiểm tra |
| --- | --- | --- | --- | --- | --- | --- |
| E49 | Confirmed / Review | 1 / 3 | 1 / 2 | 0 / 1 | 3 / 4 | q thiếu hợp lệ, không tạo mã |
| UAT-E51 · bản nhận thiếu primary x và u | Confirmed / Review | 1 / 3 | 0 / 0 | 1 / 3 | 3 / 5 | Gắn cảnh báo phân bố primary chưa đầy đủ, giữ mọi mã và mẫu số |
| E51 · đối chiếu chi tiết DEC-010 | Confirmed / Review | 1 / 3 | 1 / 2 | 0 / 1 | 3 / 5 | x chọn S_DIFF, u chọn F_MISSING trước T_DATA theo ASCII cùng bậc 7 |

E51 là ca giả lập riêng. Giữ dữ kiện E49, thêm phiếu thiếu mốc tại u/8 cho T_DATA, giữ phiếu phí tại u/7 dẫn hai lần. Bản tiếp nhận cố ý khuyết hai primary đủ điều kiện. Kiểm tra bảo toàn năm quan hệ mã–đơn vị và các vị trí, so từng primary với danh mục D, ghi lỗi chi tiết rồi đối chiếu bản đã phân xử. q không có ứng viên mã chính ở cả hai lần. Không suy primary từ outcome basis. **AI E51 PASS**, HUMAN PENDING.

### Hồi quy điều kiện đóng

| Ca | Căn cứ | Kết quả tính lại | AI |
| --- | --- | --- | --- |
| E05 | KPI 05/07 · BR-E 03 | 1 ; 1 ; 2 ; 3 · đếm đơn vị, primary, additional, mã | PASS |
| E06 | KPI 05/06/07 · BR-E 02/03 | 50 ; 50 ; 2 · X/I; Uᵢ/I; số đơn vị cần rà | PASS |
| E16 | KPI 07 · BR-E 03 | 1 ; 2 · A(A_VALUE); V(A_VALUE) | PASS |
| E17 | KPI 07 · BR-E 03 | 3 ; 1 ; 1 · tổng A(c); hợp đơn vị; primary S_DIFF | PASS |
| E18 | KPI 05/07 · BR-E 03 | 1 ; 1 ; 1 · P(E_CONFLICT); A(T_OUT); số X do Timing | PASS |
| E25 | KPI 11/13 · BR-E 04/07 | 0 ; 1 ; — · n_đủ/n_thiếu; Σr | PASS |
| E26 | KPI 08/09/13 · BR-E 04/07 | 0 ; 1 ; — · n_đủ/n_thiếu cho Δ; ΣΔ | PASS |
| E27 | KPI 08/09 · BR-E 04/07 | 1 ; 0 · n_đủ; Δ=0−0 | PASS |
| E28 | KPI 08/09/13 · BR-E 04 | 0 ; 0 ; 2 ; — · đủ/thiếu trong miền/ngoài miền; ΣΔ | PASS |
| E38 | KPI 09/12/13 · BR-E 04/05/07 | 0 ; 10 ; 2 ; 3 ; 0 ; 60 ; 60 · ΣΔ/Σd; H/L; TB có dấu/TB độ lớn/max | PASS |
| E39 | KPI 05/07 · BR-E 02/03 | 4 ; 2 ; 1 · ΣA(c) ở tập rà; số đơn vị rà; số X | PASS |
| E40 | KPI 01–07/09–13 · BR-E 01–07 | 10 ; 75 ; 12,5 ; 12,5 ; 5 ; 5 ; 5 ; 0 ; 2 ; 1 ; 7 ; 1 · NΩ; B; X/I; Uᵢ/I; ΣA(c) ở tập rà; ΣΔ/Σd; Σr (đủ/thiếu); Timing trong/ngoài; đối chiếu độc lập tất cả tỷ lệ, tổng phí/J/r và Timing trong bảng E40 ngay dưới. | PASS |
| E46 | KPI 09/11/13 · BR-E 04/07 | 0 ; 0 ; 1 ; — ; 0 ; 2 ; 0 ; 0 ; — · đủ/thiếu/ngoài, coverage, tổng Δ theo từng biến thể | PASS |
| E49 | KPI 05/07 · BR-E 02/03 | 1 ; 1 ; 0 ; 3 ; 3 ; 2 ; 1 ; 4 ; 1 · mỗi tập: đơn vị, ΣP, thiếu primary, ΣA; V(F_MISSING) ở Review | PASS |

Đối chứng B09 (bằng số chưa rõ cơ sở), D31 (S_DIFF trước A_DIFF/T_OUT), D37 (A_VALUE trước T_DATA cùng bậc) và D42 (giữ A_VALUE độc lập trên đối tượng chưa rõ phạm vi) khớp đầu vào gốc. Bảy BR-E đủ 13 trường, 13 nhóm KPI đủ 25 trường. Hai điều kiện đạt, KPI Dictionary đủ căn cứ đóng E theo ủy quyền của PO. TASK-002F được giao thực hiện.

### Hồ sơ E khi trình tại CHG-020 · READY FOR UAT

**CHG-020 · DEC-007 APPROVED.** Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. HUMAN UAT trên giấy. Trừ khi ca chỉ định khác, mỗi ca có một phạm vi demo hai nguồn, kỳ C đã khai báo và một bản v1 tại mốc chốt của ca. Các đơn vị/phiếu là giả lập độc lập giữa các ca. Kết quả số theo thứ tự công thức, dấu — kèm nguyên nhân ở cột kỳ vọng. Hai lượt đối chiếu dùng cùng thành viên: tính theo từng dòng chứng từ/đơn vị rồi kiểm tổng bằng tập, đẳng thức và phân số. Ca nhiều biến thể chỉ đạt khi mọi kết quả khớp.

| UAT ID · mục tiêu | KPI / BR · DEC-007 | Dữ kiện và vị trí nguồn | Tập tính, loại và lý do | Công thức / tử mẫu | Kỳ vọng được duyệt theo quy tắc | Quan sát trên giấy / đối chiếu | AI | HUMAN UAT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UAT-E01 · Phân bố năm outcome | KPI 01 · BR-E 01 | Mười đơn vị mẫu W: S1–4,F1–2,X1,U1,Q1,O1 | Ω=W; không loại trên phân bố | đếm S,F,X,Uᵢ+Uq,O; tổng | 4,2,1,2,1; 10 | 4 ; 2 ; 1 ; 2 ; 1 ; 10 · khớp | PASS | PENDING |
| UAT-E02 · Chỉ khớp trực tiếp | KPI 02/03 · BR-E 02 | Hai đơn vị S1,S2 trong I | cả hai, không loại | A=B=2/2 | 100%,100% | 100 ; 100 · khớp | PASS | PENDING |
| UAT-E03 · Giữ S/F riêng | KPI 02/03/04 · BR-E 02 | S1 và F1 trong I | I={S1,F1}; A chỉ lấy S vào tử | A=1/2; B=C=2/2 | 50%,100%,100% | 50 ; 100 ; 100 · khớp | PASS | PENDING |
| UAT-E04 · So A/B/C | KPI 02/03/04/05/06 · BR-E 02 | W như E01 | A/B/X/Uᵢ: 8 đơn vị I; C loại thêm U1. Q1/O1 chỉ báo riêng | 4/8; 6/8; 6/7; 1/8; 1/8 | 50,00%;75,00%;85,71%;12,50%;12,50% | 50 ; 75 ; 85,71 ; 12,5 ; 12,5 · khớp | PASS | PENDING |
| UAT-E05 · Một X có ba mã | KPI 05/07 · BR-E 03 | X1 có S_DIFF,A_DIFF,T_OUT đều được xác nhận như D31 | chỉ X1; giữ cả ba mã | đếm đơn vị, primary, additional, mã | 1,1,2,3 | 1 ; 1 ; 2 ; 3 · khớp | PASS | PENDING |
| UAT-E06 · U cũng có reason | KPI 05/06/07 · BR-E 02/03 | U1 trong I có F_MISSING; X1 có T_OUT | I=2; U1 không vào tử X | X/I; Uᵢ/I; số đơn vị cần rà | 50%,50%,2 | 50 ; 50 ; 2 · khớp | PASS | PENDING |
| UAT-E07 · Ngoài phạm vi có phiếu | KPI 01/03/13 · BR-E 01 | S1 và O1 với phiếu xác nhận tổng lô như D38 | Ω=2; loại O1 khỏi I | NΩ,NI,O và B | 2,1,1,100% | 2 ; 1 ; 1 ; 100 · khớp | PASS | PENDING |
| UAT-E08 · Chưa rõ phạm vi | KPI 01/06 · BR-E 01 | U1 trong I; Q1 có A_VALUE chưa rõ phạm vi; S1 trong I | I={U1,S1}; Q1 báo riêng | Uᵢ/I; Uq; (Uᵢ+Uq)/NΩ | 50%,1,66,67% | 50 ; 1 ; 66,67 · khớp | PASS | PENDING |
| UAT-E09 · Mẫu số rỗng | KPI 02/03/04/05/06 · BR-E 02/07 | Q1 và O1, có dữ liệu kỳ | I rỗng; loại Q1/O1 khỏi mẫu | NΩ=2; S/NI=0/0 | 2; không thể tính | 2 ; — · khớp | PASS | PENDING |
| UAT-E10 · Tử số không | KPI 02/03/05 · BR-E 02/07 | X1 là đơn vị duy nhất trong I | I={X1}; tử thành công rỗng | B=0/1; X/I=1/1 | 0,00%;100,00% | 0 ; 100 · khớp | PASS | PENDING |
| UAT-E11 · Kỳ đã xác minh không có dữ liệu | KPI 01/03/13 · BR-E 01/07 | Hai nguồn xác nhận kỳ C rỗng | Ω rỗng, không có dòng thiếu chưa nhận | đếm Ω; B=0/0 | 0; không thể tính | 0 ; — · khớp | PASS | PENDING |
| UAT-E12 · Nhập lại nguyên vẹn | KPI 01/08 · BR-E 01/04 | D49: I1a/b/c đều 100000 cùng gốc; P1=100000 cùng gross | 4 lần xuất, 2 gốc; I tính một ghi nhận gốc | cặp; đơn vị; tổng I xác minh | 1,1,100000 | 1 ; 1 ; 100000 · khớp | PASS | PENDING |
| UAT-E13 · Trùng thực sự còn cạnh tranh | KPI 01/08 · BR-E 01/04 | D20: I1/I2 cùng 100000 có chứng từ ghi thừa; đối tác P1 | 3 ứng viên giữ nguyên; loại hai dòng I khỏi tổng nghiệp vụ chưa biết đại diện | số nhóm X; tổng I quan sát; tổng I nghiệp vụ | 1;200000;chưa xác định | 1 ; 200000 ; — · khớp | PASS | PENDING |
| UAT-E14 · Nhóm cạnh tranh | KPI 01 · BR-E 01 | D16 I1:P1/P2 và nhóm R2 độc lập I2/I3:P3/P4 | hai nhóm rời nhau, không có cặp | ứng viên=3+4; đơn vị=1+1 | 7,2; số giao dịch thực chưa xác định | 7 ; 2 ; — · khớp | PASS | PENDING |
| UAT-E15 · Thành viên duy nhất | KPI 01 · BR-E 01 | D48: cặp I1/P1 và I2 thiếu R, bản danh sách nháp lặp I1 | chỉ phân hoạch hợp lệ, loại mục chép lại | hợp=3, giao=0, đơn vị=2 | 3,0,2 | 3 ; 0 ; 2 · khớp | PASS | PENDING |
| UAT-E16 · Một mã ở hai vị trí | KPI 07 · BR-E 03 | D57 nhóm G có A_VALUE tại P/7,P/8; primary M_MULTI | G tính một lần cho A_VALUE, giữ hai vị trí | A(A_VALUE); V(A_VALUE) | 1,2 | 1 ; 2 · khớp | PASS | PENDING |
| UAT-E17 · Một đơn vị ở ba nhóm mã | KPI 07 · BR-E 03 | D50 X1 có S_DIFF,A_DIFF,T_OUT | từng mã {X1}, toàn bộ chỉ {X1} | tổng A(c); hợp đơn vị; primary S_DIFF | 3,1,1 | 3 ; 1 ; 1 · khớp | PASS | PENDING |
| UAT-E18 · Primary khác basis | KPI 05/07 · BR-E 03 | D28 X1 có E_CONFLICT (phiếu phí), T_OUT độc lập | cùng một X1; lệch tiền chưa xác nhận bị loại | P(E_CONFLICT); A(T_OUT); số X do Timing | 1,1,1 | 1 ; 1 ; 1 · khớp | PASS | PENDING |
| UAT-E19 · Tổng chênh có dấu | KPI 09 · BR-E 04 | Cặp a:105000/100000; b:95000/100000; cùng gross VND | {a,b} đủ DEC-003 | ΣΔ=(+5000)+(−5000) | 0 VND | 0 · khớp | PASS | PENDING |
| UAT-E20 · Tổng độ lớn | KPI 09 · BR-E 04 | Hai cặp E19 | {a,b}; không loại | Σd=5000+5000; số cặp lệch | 10000 VND;2 | 10000 ; 2 · khớp | PASS | PENDING |
| UAT-E21 · Gross và Net khác cơ sở | KPI 08/10/11 · BR-E 04 | a có G=100000, N=98000, phiếu phí=2000 và J=0 xác nhận | a vào tập cầu nối; loại khỏi Δ cùng cơ sở | G và N báo riêng; r=100000−2000−98000 | 100000;98000;0 VND | 100000 ; 98000 ; 0 · khớp | PASS | PENDING |
| UAT-E22 · Phí và điều chỉnh xác nhận | KPI 10/11 · BR-E 04 | a G=100000,N=98500; phiếu F=2000,J=+500 | cả hai khoản đúng giao dịch/chiều và hiệu lực | Expected_net=100000−2000+500; r=Expected_net−98500 | 98500;0 VND | 98500 ; 0 · khớp | PASS | PENDING |
| UAT-E23 · Hai phiếu cho cùng khoản | KPI 10 · BR-E 04 | F1 và F2 đều chứng minh phí 2000 của cùng khoản a/k1 | một khoản; lưu cả hai phiếu, loại lần tính lặp | ΣFee=2000×1; vị trí chứng từ | 2000 VND;2 | 2000 ; 2 · khớp | PASS | PENDING |
| UAT-E24 · Hai chứng từ phí mâu thuẫn | KPI 10/11/13 · BR-E 04/07 | B26: phiếu 5000 và 3000 cho cùng khoản chưa phân xử, J=+500 có phiếu riêng trong biến thể | F và r loại khỏi tổng xác nhận; J độc lập còn hiệu lực | đếm phí đủ; ΣJ; số cặp thiếu r | 0;500 VND;1 | 0 ; 500 ; 1 · khớp | PASS | PENDING |
| UAT-E25 · Residual thiếu căn cứ | KPI 11/13 · BR-E 04/07 | D58: G=100000,N=99500,F=500 chỉ ghi nháp, J0 có chứng từ | a cần cầu nối, không vào tập r đủ; không coi nguồn chênh 500 là phí | n_đủ/n_thiếu; Σr | 0/1;chưa xác định | 0 ; 1 ; — · khớp | PASS | PENDING |
| UAT-E26 · Raw tiền lỗi | KPI 08/09/13 · BR-E 04/07 | I1 raw 10O000, P1 100000, cặp liên kết hợp lệ | P1 đọc được; I1 lỗi nên loại khỏi Δ | n_đủ/n_thiếu cho Δ; ΣΔ | 0/1; tiền chưa xác định vì raw không hợp lệ | 0 ; 1 ; — · khớp | PASS | PENDING |
| UAT-E27 · Giá trị tiền bằng 0 có chứng từ | KPI 08/09 · BR-E 04/07 | I1=0, P1=0 VND cùng gross, có phiếu M xác nhận cả hai raw hợp lệ | cặp a đủ; không có loại | n_đủ; Δ=0−0 | 1;0 VND | 1 ; 0 · khớp | PASS | PENDING |
| UAT-E28 · Tiền tệ hoặc cơ sở khác | KPI 08/09/13 · BR-E 04 | a: I=100 USD, P=100 VND; b: 100000 gross/100000 net chưa có M xác nhận cơ sở so trực tiếp | a có hai tiền tệ khác nhau; b ghi rõ gross/net, M không xác lập cùng cơ sở. Cả hai ngoài miền Δ trực tiếp; giữ lý do từng cặp. | đủ/thiếu trong miền/ngoài miền; ΣΔ | 0/0/2; không áp dụng cho hai cặp, tổng tập rỗng chưa có căn cứ ghi 0 VND | 0 ; 0 ; 2 ; — · khớp | PASS | PENDING |
| UAT-E29 · Qua nửa đêm | KPI 12/01 · BR-E 05/06 | a: I 02/12 23:59:59, P 03/12 00:00:01 +07; cặp đủ | a vào L, cùng sự kiện; giữ ngày I/P riêng | Δt=+2; trong ngưỡng | 2 giây;1 | 2 ; 1 · khớp | PASS | PENDING |
| UAT-E30 · Qua cuối tháng | KPI 12/01 · BR-E 05/06 | D29: I 30/11 23:59:59; P 01/12 00:00:01 +07; scope C tháng 12 | Giữ hai ngày I/P, chỉ phân kỳ theo C=12. | tháng ngày I; tháng ngày P; kỳ C; d_t | 11,12,12;2 giây | 11 ; 12 ; 12 ; 2 · khớp | PASS | PENDING |
| UAT-E31 · Chỉ nội bộ | KPI 01/12 · BR-E 01/05/06 | i1 đơn lẻ I ngày 30/11, scope C tháng 12; thiếu P | I có ngày tháng 11, không có ngày P; kỳ C=12 đã khai báo. Không thuộc L. | đơn vị; số cặp Timing; tháng ngày I / ngày P / kỳ C | 1;0;11/chưa rõ/12 | 1 ; 0 ; 11 ; — ; 12 · khớp | PASS | PENDING |
| UAT-E32 · Chỉ đối tác | KPI 01/12 · BR-E 01/05/06 | p1 đơn lẻ P ngày 01/12, scope C tháng 12; thiếu I | P có ngày tháng 12, không có ngày I; kỳ C=12 đã khai báo. Không thuộc L. | đơn vị; số cặp Timing; tháng ngày I / ngày P / kỳ C | 1;0;chưa rõ/12/12 | 1 ; 0 ; — ; 12 ; 12 · khớp | PASS | PENDING |
| UAT-E33 · Kỳ chưa xác định | KPI 01/13 · BR-E 06/07 | Một nhóm g thiếu ngày chứng minh và thiếu kỳ scope | g ở danh sách chưa phân kỳ, không vào tháng 12 | đếm tháng 12 đóng góp bởi g; số chưa phân kỳ | 0;1 | 0 ; 1 · khớp | PASS | PENDING |
| UAT-E34 · Outcome thay đổi theo T | KPI 01/03 · BR-E 06 | D59: u tại t0=X, cùng u tại t1=S theo chứng cứ tại hai mốc | mỗi báo cáo chỉ dùng đúng phiên bản; giữ lịch sử | B(t0)=0/1; B(t1)=1/1 | 0%;100% | 0 ; 100 · khớp | PASS | PENDING |
| UAT-E35 · Thay phân hoạch | KPI 01/03 · BR-E 01/06 | D60.a nhóm 1:2 mở tại t0; D60.b có L + bằng chứng nguyên vẹn tạo cặp sạch tại t1 | t0={nhóm cũ}; t1={cặp mới}; loại nhóm cũ khỏi t1 | số đơn vị từng lần; Uᵢ trước; S sau | 1,1;1,1 | 1 ; 1 ; 1 ; 1 · khớp | PASS | PENDING |
| UAT-E36 · Không cộng hai phiên bản | KPI 01/03 · BR-E 06 | E35: báo cáo chốt trước L, sau đó lập bản cập nhật cùng phạm vi | tại bản cập nhật chỉ có cặp mới. Báo cáo ban đầu giữ nguyên | NΩ cho bản chốt/cập nhật; B cập nhật | 1/1;100% | 1 ; 1 ; 100 · khớp | PASS | PENDING |
| UAT-E37 · Làm tròn khi công bố | KPI 02/03/13 · BR-E 02/07 | S1,S2,U1 trong I Biến thể bổ sung CHG-020: trong I có 1 S, 1 X, 1 Uᵢ. | I=3; giữ phân số 2/3 | 100×2/3 hiển thị 2 số thập phân; biến thể: B+X/I+Uᵢ/I tính trên (1+1+1)/3 | 66,67%; 100% trước làm tròn, 33,33% × 3 hiển thị tổng 99,99% | 66,67 · khớp; biến thể 3/3 = 100%, hiển thị 99,99% · khớp | PASS | PENDING |
| UAT-E38 · Coverage tiền khác Timing | KPI 09/12/13 · BR-E 04/05/07 | 3 cặp: a Δ=+5 và Δt=+60s; b Δ=−5 thiếu mốc P; c thiếu tiền I và Δt=−60s | tiền a,b loại c; Timing a,c loại b; giữ lý do riêng | ΣΔ/Σd; H/L; TB có dấu/TB độ lớn/max | 0/10 VND;2/3;0/60/60 giây | 0 ; 10 ; 2 ; 3 ; 0 ; 60 ; 60 · khớp | PASS | PENDING |
| UAT-E39 · Nhiều reason và U cùng cần rà | KPI 05/07 · BR-E 02/03 | X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING | tập cần rà {X1,U1}; tập X chỉ {X1} | ΣA(c) ở tập rà; số đơn vị rà; số X | 4,2,1 | 4 ; 2 ; 1 · khớp | PASS | PENDING |
| UAT-E40 · Tái lập Business Summary | KPI 01–07/09–13 · BR-E 01–07 | W như E01 ở snapshot v1. X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING; Q1 có A_VALUE. Kiểm lại hội viên và lý do từ phiếu chi tiết. S1–4 cùng gross 100000/100000; F1–2 có G=100000, phí=1000, J0, N=99000 đủ phiếu; X1 cùng gross 100005/100000 và Δt=172801s, hai status khác nghĩa; U1 G=100000,N=99500 thiếu phiếu phí. Cả tám cặp có mốc cùng sự kiện, ngoài X1 đều lệch 0s. | 10 đơn vị vào phân bố; I=8 vào B; Q1/O1 loại khỏi mẫu; tiền/T chỉ tổng khi có phiếu | NΩ; B; X/I; Uᵢ/I; ΣA(c) ở tập rà; ΣΔ/Σd; Σr (đủ/thiếu); Timing trong/ngoài; đối chiếu độc lập tất cả tỷ lệ, tổng phí/J/r và Timing trong bảng E40 ngay dưới. | 10;75%;12,5%;12,5%;5;5/5 VND;0 VND (2/1);7/1; Fee=2000, J=0, Σabs(r)=0 VND trên phần xác nhận. Xem từng mẫu và thành viên. | 10 ; 75 ; 12,5 ; 12,5 ; 5 ; 5 ; 5 ; 0 ; 2 ; 1 ; 7 ; 1 · khớp; Fee 2000, J 0, Σabs(r) 0, số thiếu Timing 0 · khớp | PASS | PENDING |
| UAT-E41 · Phần dư trái dấu và phần đã giải thích | KPI 10/11/13 · BR-E 04 | a: G=100000,N=97000,F=2000,J0; b: G=100000,N=101000,F=J=0. Đủ phiếu và mô hình cả hai. | a,b đủ r. Phí giải thích 2000 ở a, r dương 1000; b không có khoản giải thích, r âm 1000. | r(a),r(b); Σr; Σabs(r); đủ/thiếu | 1000,−1000;0;2000 VND;2/0 | 1000 ; -1000 ; 0 ; 2000 ; 2 ; 0 · khớp | PASS | PENDING |
| UAT-E42 · Biên và tập hợp Timing | KPI 12/13 · BR-E 05 | a Δt=−172800s, b=+172801s, c thiếu timezone, g là nhóm chưa ghép | L={a,b,c}, H={a,b}; g không áp dụng | trong/ngoài/thiếu; TB có dấu, TB độ lớn, max d_t | 1/1/1;0,5/172800,5/172801 giây | 1 ; 1 ; 1 ; 0,5 ; 172800,5 ; 172801 · khớp | PASS | PENDING |
| UAT-E43 · Chưa đủ nguồn ở mốc chốt | KPI 01/03/13 · BR-E 06/07 | Kỳ C có phiếu tiếp nhận I, chưa nhận P; chưa xác minh tập đánh giá hoàn chỉnh. | Công bố số nguồn đã nhận; chưa đủ căn cứ công bố B đại diện toàn kỳ. Chỉ báo số liệu quan sát nếu ghi rõ phạm vi tạm. | nguồn đã nhận/dự kiến; B toàn kỳ; số liệu tạm có thể công bố | 1/2;chưa đủ dữ liệu; chỉ công bố đã nhận 1 nguồn trong phạm vi tạm | 1 ; 2 ; — · khớp; 1 nguồn có phiếu tiếp nhận, không có tỷ lệ chính thức toàn kỳ | PASS | PENDING |
| UAT-E44 · Báo cáo chồng phạm vi | KPI 01/03/13 · BR-E 01/06 | Cùng kỳ C, cùng T: báo cáo a={S1,X1}, b={X1,U1}. Hai phiếu xác nhận X1 là cùng đơn vị/cùng kết quả. Biến thể: chưa xác minh X1 hay hai phiên bản không tương thích. | Hợp đủ {S1,X1,U1}; giữ riêng hai báo cáo ở biến thể thiếu căn cứ. | N hợp, B; biến thể N hợp | 3; 1/3=33,33%; chưa xác định | 3 ; 33,33 ; — · khớp | PASS | PENDING |
| UAT-E45 · Cùng gốc, hai raw tiền khác | KPI 08/13 · BR-E 04/07 | D62: P/7 ở P1=100000, P2=100001 VND; tại T chưa có phiếu chọn giá trị có hiệu lực. | Giữ 2 lần xuất và 1 gốc có giá trị tranh chấp. Không có số đại diện để cộng. | số lần, gốc, số tiền đủ; tổng gốc có hiệu lực | 2;1;0;chưa xác định | 2 ; 1 ; 0 ; — · khớp | PASS | PENDING |
| UAT-E46 · Miền tiền rỗng và toàn bộ thiếu | KPI 09/11/13 · BR-E 04/07 | Hai biến thể tách biệt. a: chỉ một nhóm chưa ghép. b: hai cặp trực tiếp gross VND, mỗi cặp thiếu một giá trị nguồn. | a: 1 ngoài miền, 0 áp dụng. b: 2 áp dụng thiếu, 0 ngoài miền. | đủ/thiếu/ngoài, coverage, tổng Δ theo từng biến thể | a: 0/0/1, —, không áp dụng; b: 0/2/0, 0,00%, chưa xác định | a: 0/0/1, —, không áp dụng; b: 0/2/0, 0,00%, chưa xác định · khớp | PASS | PENDING |
| UAT-E47 · Timing khi hết mẫu đủ | KPI 12/13 · BR-E 05/07 | a: chỉ có một đơn vị đơn lẻ. b: hai cặp liên kết đều thiếu mốc P, không có đối tượng khác. | a: L rỗng. b: L=2, H rỗng. Hai biến thể giữ riêng. | trong/ngoài/thiếu, coverage; TB có dấu, TB độ lớn, max | a: 0/0/0, —; b: 0/0/2, 0,00%; cả hai không tính được cả hai TB và max | 0 ; 0 ; 0 ; — ; 0 ; 0 ; 2 ; 0 ; — ; — ; — · khớp | PASS | PENDING |
| UAT-E48 · Hai khoản bằng 0 có bằng chứng | KPI 10/13 · BR-E 04/07 | Hai cặp a,b thuộc cùng phạm vi có hai khoản phí khác nhau, mỗi phiếu xác nhận 0 VND, cùng chiều. Biến thể mất cả hai phiếu. | Hai khoản riêng đủ hoặc hai khoản cần xác minh. | đủ/thiếu; ΣFee, coverage ở từng biến thể | 2/0;0 VND;100,00% và 0/2;chưa xác định;0,00% | 2 ; 0 ; 0 ; 100 ; 0 ; 2 ; — ; 0 · khớp | PASS | PENDING |
| UAT-E49 · Hai tập lý do và đơn vị thiếu primary | KPI 05/07 · BR-E 02/03 | x: X, primary S_DIFF, thêm A_DIFF và T_OUT. u: Uᵢ, primary F_MISSING; cùng phiếu dòng u/7 được dẫn hai lần. q: Uq chưa có reason độc lập, basis là phạm vi chưa rõ. o ngoài phạm vi. | Confirmed={x}; Review={x,u,q}; o trình riêng. Không sinh mã mới cho q. | mỗi tập: đơn vị, ΣP, thiếu primary, ΣA; V(F_MISSING) ở Review | 1/1/0/3; 3/2/1/4; 1 vị trí | 1 ; 1 ; 0 ; 3 ; 3 ; 2 ; 1 ; 4 ; 1 · khớp | PASS | PENDING |

**Thay đổi so với CHG-019.** E26 tách tình trạng nguồn thiếu với giá trị tiền chưa xác định. E28 trước đây gọi cả hai cặp là “thiếu”. Đã biết USD/VND khác loại và gross/net khác cơ sở; cả hai nằm ngoài phép Δ trực tiếp. Kết quả nghiệp vụ vẫn chưa có tổng Δ được xác nhận. E30–32 chỉ phân kỳ C, hai tháng I/P là dữ kiện nguồn; E37/E40/E43 mở rộng đối chứng. Tái dùng E43 cho nguồn thiếu, E34–36 cho phiên bản cũ/mới. Sáu ID E44–49 bao phủ khoảng trống còn lại. 43 ID hồi quy và 6 ID mới đạt trên giấy; **49 PASS, 0 FAIL**. Số ID khác số phép tính hoặc số đơn vị của báo cáo.

### Đối chiếu tích hợp E40 · W tại một kỳ C và bản v1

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

### Phiếu HUMAN UAT cấp task

**TASK-002E · READY FOR UAT.** PO chọn các dòng dưới đây để rà trước, sau đó đối chiếu toàn bộ bảng. Mỗi dòng chi tiết có dữ kiện, vị trí nguồn, tập tính, phần loại, công thức, kỳ vọng, quan sát và ô PO. Tên đơn vị/phiếu và ca A–D được dẫn là vị trí truy vết trên giấy. Ô PENDING giữ riêng cho PO. Khi cần làm lại, ghi ID, thành viên, phép tính và giá trị quan sát.

| Ưu tiên | UAT | Bằng chứng cần tái lập | Quan sát / quyết định PO |
| --- | --- | --- | --- |
| KPI và quần thể | E01–11/37/40 | Mẫu gồm Uᵢ; kiểm soát 100% trên phân số; Q/O công bố riêng; so giữa kỳ rỗng và tỷ lệ 0. | PENDING |
| Reason | E05/06/16–18/39/49 | So hai tập, kiểm basis, primary, mã và từng vị trí, giữ đơn vị thiếu primary. | PENDING |
| Tiền | E12/13/19–28/40/41/45/46/48 | Giữ bản thay đổi, phiếu trùng/xung đột, đủ/thiếu/ngoài tập, residual có căn cứ và giá trị 0 thật. | PENDING |
| Kỳ, phiên bản và Timing | E29–36/38/40/42/44/47 | Kỳ C, phạm vi chồng lấn, tập H rỗng, chênh qua tháng và nguồn để tái hiện bản chốt/cập nhật. | PENDING |
| Chất lượng và tích hợp | E09–11/37/38/40/43/46–48 | Đối chiếu độ phủ từng cấp, danh sách loại và KPI toàn kỳ với nguồn đã nhận. | PENDING |

PO ghi người nghiệm thu, ngày, phiên bản, bằng chứng, kết quả ACCEPT/REWORK và ca cần rà khi thực hiện. Trạng thái nghiệm thu task: **PENDING**.

## Lịch sử TASK-002E · CHG-019

### Bảng kỳ vọng đã trình DRAFT

**DEC-007 PROPOSED.** AI Verification trên giấy dùng nguồn giả lập, các tập và phép tính sau. Mỗi hàng là một UAT ID. Thành viên, vị trí, chứng từ hoặc ca A–D ở cột dữ kiện là đường truy vết. Cột quan sát ghi kết quả theo đúng thứ tự đại lượng của công thức, cùng đơn vị với kỳ vọng. Dấu — giữ lý do ở cột tập/loại và kỳ vọng. 0 được giữ riêng. Khi không nêu khác, dùng cùng phạm vi xác nhận, kỳ đánh giá C và một phiên bản v1. Tham chiếu chính là DEC-007 PROPOSED, DEC-001–006 và DEC-010. Chỉ PO nghiệm thu. W được định nghĩa ở E01, E40 trình dữ kiện tiền, Timing và reason của W.

| UAT ID · mục tiêu | KPI và BR | Dữ kiện / truy vết nguồn | Tập tính, tập loại và lý do | Phương án, phép tính | Kỳ vọng | Quan sát độc lập theo thứ tự đại lượng | AI | HUMAN UAT |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| UAT-E01 · Phân bố năm outcome | KPI 01 · BR-E 01 | Mười đơn vị mẫu W: S1–4,F1–2,X1,U1,Q1,O1 | Ω=W; không loại trên phân bố | đếm S,F,X,Uᵢ+Uq,O; tổng | 4,2,1,2,1; 10 | 4 ; 2 ; 1 ; 2 ; 1 ; 10 | PASS | PENDING |
| UAT-E02 · Chỉ khớp trực tiếp | KPI 02/03 · BR-E 02 | Hai đơn vị S1,S2 trong I | cả hai, không loại | A=B=2/2 | 100%,100% | 100 ; 100 | PASS | PENDING |
| UAT-E03 · Giữ S/F riêng | KPI 02/03/04 · BR-E 02 | S1 và F1 trong I | I={S1,F1}; A chỉ lấy S vào tử | A=1/2; B=C=2/2 | 50%,100%,100% | 50 ; 100 ; 100 | PASS | PENDING |
| UAT-E04 · So A/B/C | KPI 02/03/04/05/06 · BR-E 02 | W như E01 | A/B/X/Uᵢ: 8 đơn vị I; C loại thêm U1. Q1/O1 chỉ báo riêng | 4/8; 6/8; 6/7; 1/8; 1/8 | 50,00%;75,00%;85,71%;12,50%;12,50% | 50 ; 75 ; 85,71 ; 12,5 ; 12,5 | PASS | PENDING |
| UAT-E05 · Một X có ba mã | KPI 05/07 · BR-E 03 | X1 có S_DIFF,A_DIFF,T_OUT đều được xác nhận như D31 | chỉ X1; giữ cả ba mã | đếm đơn vị, primary, additional, mã | 1,1,2,3 | 1 ; 1 ; 2 ; 3 | PASS | PENDING |
| UAT-E06 · U cũng có reason | KPI 05/06/07 · BR-E 02/03 | U1 trong I có F_MISSING; X1 có T_OUT | I=2; U1 không vào tử X | X/I; Uᵢ/I; số đơn vị cần rà | 50%,50%,2 | 50 ; 50 ; 2 | PASS | PENDING |
| UAT-E07 · Ngoài phạm vi có phiếu | KPI 01/03/13 · BR-E 01 | S1 và O1 với phiếu xác nhận tổng lô như D38 | Ω=2; loại O1 khỏi I | NΩ,NI,O và B | 2,1,1,100% | 2 ; 1 ; 1 ; 100 | PASS | PENDING |
| UAT-E08 · Chưa rõ phạm vi | KPI 01/06 · BR-E 01 | U1 trong I; Q1 có A_VALUE chưa rõ phạm vi; S1 trong I | I={U1,S1}; Q1 báo riêng | Uᵢ/I; Uq; (Uᵢ+Uq)/NΩ | 50%,1,66,67% | 50 ; 1 ; 66,67 | PASS | PENDING |
| UAT-E09 · Mẫu số rỗng | KPI 02/03/04/05/06 · BR-E 02/07 | Q1 và O1, có dữ liệu kỳ | I rỗng; loại Q1/O1 khỏi mẫu | NΩ=2; S/NI=0/0 | 2; không thể tính | 2 ; — | PASS | PENDING |
| UAT-E10 · Tử số không | KPI 02/03/05 · BR-E 02/07 | X1 là đơn vị duy nhất trong I | I={X1}; tử thành công rỗng | B=0/1; X/I=1/1 | 0,00%;100,00% | 0 ; 100 | PASS | PENDING |
| UAT-E11 · Kỳ đã xác minh không có dữ liệu | KPI 01/03/13 · BR-E 01/07 | Hai nguồn xác nhận kỳ C rỗng | Ω rỗng, không có dòng thiếu chưa nhận | đếm Ω; B=0/0 | 0; không thể tính | 0 ; — | PASS | PENDING |
| UAT-E12 · Nhập lại nguyên vẹn | KPI 01/08 · BR-E 01/04 | D49: I1a/b/c đều 100000 cùng gốc; P1=100000 cùng gross | 4 lần xuất, 2 gốc; I tính một ghi nhận gốc | cặp; đơn vị; tổng I xác minh | 1,1,100000 | 1 ; 1 ; 100000 | PASS | PENDING |
| UAT-E13 · Trùng thực sự còn cạnh tranh | KPI 01/08 · BR-E 01/04 | D20: I1/I2 cùng 100000 có chứng từ ghi thừa; đối tác P1 | 3 ứng viên giữ nguyên; loại hai dòng I khỏi tổng nghiệp vụ chưa biết đại diện | số nhóm X; tổng I quan sát; tổng I nghiệp vụ | 1;200000;chưa xác định | 1 ; 200000 ; — | PASS | PENDING |
| UAT-E14 · Nhóm cạnh tranh | KPI 01 · BR-E 01 | D16 I1:P1/P2 và nhóm R2 độc lập I2/I3:P3/P4 | hai nhóm rời nhau, không có cặp | ứng viên=3+4; đơn vị=1+1 | 7,2; số giao dịch thực chưa xác định | 7 ; 2 ; — | PASS | PENDING |
| UAT-E15 · Thành viên duy nhất | KPI 01 · BR-E 01 | D48: cặp I1/P1 và I2 thiếu R, bản danh sách nháp lặp I1 | chỉ phân hoạch hợp lệ, loại mục chép lại | hợp=3, giao=0, đơn vị=2 | 3,0,2 | 3 ; 0 ; 2 | PASS | PENDING |
| UAT-E16 · Một mã ở hai vị trí | KPI 07 · BR-E 03 | D57 nhóm G có A_VALUE tại P/7,P/8; primary M_MULTI | G tính một lần cho A_VALUE, giữ hai vị trí | A(A_VALUE); V(A_VALUE) | 1,2 | 1 ; 2 | PASS | PENDING |
| UAT-E17 · Một đơn vị ở ba nhóm mã | KPI 07 · BR-E 03 | D50 X1 có S_DIFF,A_DIFF,T_OUT | từng mã {X1}, toàn bộ chỉ {X1} | tổng A(c); hợp đơn vị; primary S_DIFF | 3,1,1 | 3 ; 1 ; 1 | PASS | PENDING |
| UAT-E18 · Primary khác basis | KPI 05/07 · BR-E 03 | D28 X1 có E_CONFLICT (phiếu phí), T_OUT độc lập | cùng một X1; lệch tiền chưa xác nhận bị loại | P(E_CONFLICT); A(T_OUT); số X do Timing | 1,1,1 | 1 ; 1 ; 1 | PASS | PENDING |
| UAT-E19 · Tổng chênh có dấu | KPI 09 · BR-E 04 | Cặp a:105000/100000; b:95000/100000; cùng gross VND | {a,b} đủ DEC-003 | ΣΔ=(+5000)+(−5000) | 0 VND | 0 | PASS | PENDING |
| UAT-E20 · Tổng độ lớn | KPI 09 · BR-E 04 | Hai cặp E19 | {a,b}; không loại | Σd=5000+5000; số cặp lệch | 10000 VND;2 | 10000 ; 2 | PASS | PENDING |
| UAT-E21 · Gross và Net khác cơ sở | KPI 08/10/11 · BR-E 04 | a có G=100000, N=98000, phiếu phí=2000 và J=0 xác nhận | a vào tập cầu nối; loại khỏi Δ cùng cơ sở | G và N báo riêng; r=100000−2000−98000 | 100000;98000;0 VND | 100000 ; 98000 ; 0 | PASS | PENDING |
| UAT-E22 · Phí và điều chỉnh xác nhận | KPI 10/11 · BR-E 04 | a G=100000,N=98500; phiếu F=2000,J=+500 | cả hai khoản đúng giao dịch/chiều và hiệu lực | Expected_net=100000−2000+500; r=Expected_net−98500 | 98500;0 VND | 98500 ; 0 | PASS | PENDING |
| UAT-E23 · Hai phiếu cho cùng khoản | KPI 10 · BR-E 04 | F1 và F2 đều chứng minh phí 2000 của cùng khoản a/k1 | một khoản; lưu cả hai phiếu, loại lần tính lặp | ΣFee=2000×1; vị trí chứng từ | 2000 VND;2 | 2000 ; 2 | PASS | PENDING |
| UAT-E24 · Hai chứng từ phí mâu thuẫn | KPI 10/11/13 · BR-E 04/07 | B26: phiếu 5000 và 3000 cho cùng khoản chưa phân xử, J=+500 có phiếu riêng trong biến thể | F và r loại khỏi tổng xác nhận; J độc lập còn hiệu lực | đếm phí đủ; ΣJ; số cặp thiếu r | 0;500 VND;1 | 0 ; 500 ; 1 | PASS | PENDING |
| UAT-E25 · Residual thiếu căn cứ | KPI 11/13 · BR-E 04/07 | D58: G=100000,N=99500,F=500 chỉ ghi nháp, J0 có chứng từ | a cần cầu nối, không vào tập r đủ; không coi nguồn chênh 500 là phí | n_đủ/n_thiếu; Σr | 0/1;chưa xác định | 0 ; 1 ; — | PASS | PENDING |
| UAT-E26 · Raw tiền lỗi | KPI 08/09/13 · BR-E 04/07 | I1 raw 10O000, P1 100000, cặp liên kết hợp lệ | P1 đọc được; I1 lỗi nên loại khỏi Δ | n_đủ/n_thiếu cho Δ; ΣΔ | 0/1;chưa đủ dữ liệu | 0 ; 1 ; — | PASS | PENDING |
| UAT-E27 · Giá trị tiền bằng 0 có chứng từ | KPI 08/09 · BR-E 04/07 | I1=0, P1=0 VND cùng gross, có phiếu M xác nhận cả hai raw hợp lệ | cặp a đủ; không có loại | n_đủ; Δ=0−0 | 1;0 VND | 1 ; 0 | PASS | PENDING |
| UAT-E28 · Tiền tệ hoặc cơ sở khác | KPI 08/09/13 · BR-E 04 | a: I=100 USD, P=100 VND; b: 100000 gross/100000 net chưa có M xác nhận cơ sở so trực tiếp | giữ các giá trị nguồn riêng; cả hai loại khỏi Δ | số cặp đủ/thiếu; ΣΔ | 0/2;chưa xác định | 0 ; 2 ; — | PASS | PENDING |
| UAT-E29 · Qua nửa đêm | KPI 12/01 · BR-E 05/06 | a: I 02/12 23:59:59, P 03/12 00:00:01 +07; cặp đủ | a vào L, cùng sự kiện; giữ ngày I/P riêng | Δt=+2; trong ngưỡng | 2 giây;1 | 2 ; 1 | PASS | PENDING |
| UAT-E30 · Qua cuối tháng | KPI 12/01 · BR-E 05/06 | D29: I 30/11 23:59:59; P 01/12 00:00:01 +07; scope C tháng 12 | a đủ, chọn riêng một phương án A/B/C | A=11; B=12; C=12; d_t=2 | 11,12,12;2 giây | 11 ; 12 ; 12 ; 2 | PASS | PENDING |
| UAT-E31 · Chỉ nội bộ | KPI 01/12 · BR-E 01/05/06 | i1 đơn lẻ I ngày 30/11, scope C tháng 12; thiếu P | A vào tháng 11, B chưa phân kỳ, C vào 12; không thuộc L | đơn vị; số cặp timing; kỳ A/B/C | 1;0;11/chưa rõ/12 | 1 ; 0 ; 11 ; — ; 12 | PASS | PENDING |
| UAT-E32 · Chỉ đối tác | KPI 01/12 · BR-E 01/05/06 | p1 đơn lẻ P ngày 01/12, scope C tháng 12; thiếu I | B vào 12, A chưa phân kỳ, C vào 12; không thuộc L | đơn vị; số cặp timing; kỳ A/B/C | 1;0;chưa rõ/12/12 | 1 ; 0 ; — ; 12 ; 12 | PASS | PENDING |
| UAT-E33 · Kỳ chưa xác định | KPI 01/13 · BR-E 06/07 | Một nhóm g thiếu ngày chứng minh và thiếu kỳ scope | g ở danh sách chưa phân kỳ, không vào tháng 12 | đếm tháng 12 đóng góp bởi g; số chưa phân kỳ | 0;1 | 0 ; 1 | PASS | PENDING |
| UAT-E34 · Outcome thay đổi theo T | KPI 01/03 · BR-E 06 | D59: u tại t0=X, cùng u tại t1=S theo chứng cứ tại hai mốc | mỗi báo cáo chỉ dùng đúng phiên bản; giữ lịch sử | B(t0)=0/1; B(t1)=1/1 | 0%;100% | 0 ; 100 | PASS | PENDING |
| UAT-E35 · Thay phân hoạch | KPI 01/03 · BR-E 01/06 | D60.a nhóm 1:2 mở tại t0; D60.b có L + bằng chứng nguyên vẹn tạo cặp sạch tại t1 | t0={nhóm cũ}; t1={cặp mới}; loại nhóm cũ khỏi t1 | số đơn vị từng lần; Uᵢ trước; S sau | 1,1;1,1 | 1 ; 1 ; 1 ; 1 | PASS | PENDING |
| UAT-E36 · Không cộng hai phiên bản | KPI 01/03 · BR-E 06 | E35: báo cáo chốt trước L, sau đó lập bản cập nhật cùng phạm vi | tại bản cập nhật chỉ có cặp mới. Báo cáo ban đầu giữ nguyên | NΩ cho bản chốt/cập nhật; B cập nhật | 1/1;100% | 1 ; 1 ; 100 | PASS | PENDING |
| UAT-E37 · Làm tròn khi công bố | KPI 02/03/13 · BR-E 02/07 | S1,S2,U1 trong I | I=3; giữ phân số 2/3 | 100×2/3 hiển thị 2 số thập phân | 66,67% | 66,67 | PASS | PENDING |
| UAT-E38 · Coverage tiền khác Timing | KPI 09/12/13 · BR-E 04/05/07 | 3 cặp: a Δ=+5 và Δt=+60s; b Δ=−5 thiếu mốc P; c thiếu tiền I và Δt=−60s | tiền a,b loại c; Timing a,c loại b; giữ lý do riêng | ΣΔ/Σd; H/L; TB có dấu/TB độ lớn/max | 0/10 VND;2/3;0/60/60 giây | 0 ; 10 ; 2 ; 3 ; 0 ; 60 ; 60 | PASS | PENDING |
| UAT-E39 · Nhiều reason và U cùng cần rà | KPI 05/07 · BR-E 02/03 | X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING | tập cần rà {X1,U1}; tập X chỉ {X1} | ΣA(c) ở tập rà; số đơn vị rà; số X | 4,2,1 | 4 ; 2 ; 1 | PASS | PENDING |
| UAT-E40 · Tái lập Business Summary | KPI 01/03/05/06/07/09/11/12/13 · BR-E 01–07 | W như E01 ở snapshot v1. X1 có S_DIFF,A_DIFF,T_OUT; U1 có F_MISSING; Q1 có A_VALUE. Kiểm lại hội viên và lý do từ phiếu chi tiết. S1–4 cùng gross 100000/100000; F1–2 có G=100000, phí=1000, J0, N=99000 đủ phiếu; X1 cùng gross 100005/100000 và Δt=172801s, hai status khác nghĩa; U1 G=100000,N=99500 thiếu phiếu phí. Cả tám cặp có mốc cùng sự kiện, ngoài X1 đều lệch 0s. | 10 đơn vị vào phân bố; I=8 vào B; Q1/O1 loại khỏi mẫu; tiền/T chỉ tổng khi có phiếu | NΩ; B; X/I; Uᵢ/I; ΣA(c) ở tập rà; ΣΔ/Σd; Σr (đủ/thiếu); Timing trong/ngoài | 10;75%;12,5%;12,5%;5;5/5 VND;0 VND (2/1);7/1 | 10 ; 75 ; 12,5 ; 12,5 ; 5 ; 5 ; 5 ; 0 ; 2 ; 1 ; 7 ; 1 | PASS | PENDING |
| UAT-E41 · Phần dư trái dấu và phần đã giải thích | KPI 10/11/13 · BR-E 04 | a: G=100000,N=97000,F=2000,J0; b: G=100000,N=101000,F=J=0. Đủ phiếu và mô hình cả hai. | a,b đủ r. Phí giải thích 2000 ở a, r dương 1000; b không có khoản giải thích, r âm 1000. | r(a),r(b); Σr; Σabs(r); đủ/thiếu | 1000,−1000;0;2000 VND;2/0 | 1000 ; -1000 ; 0 ; 2000 ; 2 ; 0 | PASS | PENDING |
| UAT-E42 · Biên và tập hợp Timing | KPI 12/13 · BR-E 05 | a Δt=−172800s, b=+172801s, c thiếu timezone, g là nhóm chưa ghép | L={a,b,c}, H={a,b}; g không áp dụng | trong/ngoài/thiếu; TB có dấu, TB độ lớn, max d_t | 1/1/1;0,5/172800,5/172801 giây | 1 ; 1 ; 1 ; 0,5 ; 172800,5 ; 172801 | PASS | PENDING |
| UAT-E43 · Chưa đủ nguồn ở mốc chốt | KPI 01/03/13 · BR-E 06/07 | Kỳ C có phiếu tiếp nhận I, chưa nhận P; chưa xác minh tập đánh giá hoàn chỉnh. | Công bố số nguồn đã nhận; chưa đủ căn cứ công bố B đại diện toàn kỳ. Chỉ báo số liệu quan sát nếu ghi rõ phạm vi tạm. | nguồn đã nhận/dự kiến; B toàn kỳ | 1/2;chưa đủ dữ liệu | 1 ; 2 ; — | PASS | PENDING |

E01–40 bám từng tình huống Reviewer đề xuất. E41 bổ sung phần dư trái dấu và phân loại mức giải thích. E42 kiểm tra biên Timing, bình quân có dấu/độ lớn và cặp chưa đủ điều kiện. E43 phân biệt thiếu nguồn với một kỳ rỗng đã xác minh. **43/43 PASS ở mức DRAFT; HUMAN UAT 43/43 PENDING.**
