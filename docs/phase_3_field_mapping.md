# TASK-003B · Field Mapping và biên bản kiểm chứng

## 1. Quy ước đọc mapping

Bản trình HUMAN UAT · 10/12/2026. Mapping ID chỉ một phép xác định một Target Field ID trong [Data Dictionary](phase_3_data_dictionary.md). Source/Evidence ID bên ngoài gọi tên thuộc tính đầu vào được neo ở §2. Mỗi Field ID có thể dùng lại ở nhiều đích. Hai chỉ mục đọc cùng tập Mapping ID. R/E/T/B lần lượt là Results, Exception List, Source Traceability và Business Summary. Đối với field raw, metadata hoặc chỉ tiêu báo cáo, DT chỉ nhánh downstream nếu đã có đơn vị; dấu — nghĩa là chưa phân loại ở bước đó.

Điều kiện và chi tiết ghi ở §3 luôn đi cùng địa chỉ gốc ở §2. Với mọi input đã dẫn qua một Field ID, đi ngược tiếp đến bản, vị trí và phiếu gốc bằng §4. Ký hiệu BR trong cột quy tắc lược tiền tố BR-, DEC và DT tương tự. BR tham gia đánh giá cả dòng; cặp BR–BDR cụ thể được đối chiếu trong §6, không suy tích Descartes giữa hai danh sách.

## 2. Chỉ mục xuôi theo header, evidence và trường trung gian

Tra đúng phía/phiếu trước, sau đó lấy đầu ra của mapping làm đầu vào tra tiếp tại bảng trường trung gian. Theo cách này một source có thể lần ra mọi đích sử dụng nó. Không nhập chung hai header giống tên ở I và P. Bản raw không có khóa được giữ bằng locator; với phiếu mô tả bằng lời, vị trí là ca và mục trên hồ sơ cùng version/hiệu lực được khai báo, không bịa định danh vật lý.

| Source/Evidence ID ngoài tài liệu | Nguồn/bản/vị trí cần truy | Mapping dùng trực tiếp |
|---|---|---|
| SRC-I.transaction_id | I / bản xuất & version / vị trí logic / transaction_id | FM-A-01 |
| SRC-I.reference_id | I / bản xuất & version / vị trí logic / reference_id | FM-A-02 |
| SRC-I.amount | I / bản xuất & version / vị trí logic / amount | FM-B-01 |
| SRC-I.currency | I / bản xuất & version / vị trí logic / currency | FM-B-02 |
| SRC-I.status | I / bản xuất & version / vị trí logic / status | FM-D-01 |
| SRC-I.transaction_time | I / bản xuất & version / vị trí logic / transaction_time | FM-C-01 |
| SRC-P.transaction_id | P / bản xuất & version / vị trí logic / transaction_id | FM-A-03 |
| SRC-P.reference_id | P / bản xuất & version / vị trí logic / reference_id | FM-A-04 |
| SRC-P.amount | P / bản xuất & version / vị trí logic / amount | FM-B-03 |
| SRC-P.currency | P / bản xuất & version / vị trí logic / currency | FM-B-04 |
| SRC-P.status | P / bản xuất & version / vị trí logic / status | FM-D-02 |
| SRC-P.transaction_time | P / bản xuất & version / vị trí logic / transaction_time | FM-C-02 |
| SRC-EXPORT.label | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính label | FM-A-05 |
| SRC-EXPORT.position | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính position | FM-A-06 |
| SRC-EXPORT.record | Bản xuất I/P, phiên nhận và vị trí/vùng raw theo thuộc tính record | FM-A-07 |
| EV-DOC.locator | Phiếu DOC / ca, phía cấp, bản và mục locator / hiệu lực theo T | FM-A-08 |
| EV-H.system_scope | Phiếu H / ca, phía cấp, bản và mục system_scope / hiệu lực theo T | FM-A-09 |
| EV-L.original_occurrences | Phiếu L / ca, phía cấp, bản và mục original_occurrences / hiệu lực theo T | FM-A-10 |
| EV-X.event_finding | Phiếu X / ca, phía cấp, bản và mục event_finding / hiệu lực theo T | FM-A-11 |
| EV-M.semantics | Phiếu M / ca, phía cấp, bản và mục semantics / hiệu lực theo T | FM-A-12 |
| EV-F.item_amount | Phiếu F / ca, phía cấp, bản và mục item_amount / hiệu lực theo T | FM-A-13 |
| EV-J.item_signed | Phiếu J / ca, phía cấp, bản và mục item_signed / hiệu lực theo T | FM-A-14 |
| EV-SI.meaning_validity | Phiếu SI / ca, phía cấp, bản và mục meaning_validity / hiệu lực theo T | FM-A-15 |
| EV-SP.meaning_validity | Phiếu SP / ca, phía cấp, bản và mục meaning_validity / hiệu lực theo T | FM-A-16 |
| EV-B.event_at_T | Phiếu B / ca, phía cấp, bản và mục event_at_T / hiệu lực theo T | FM-A-17 |
| EV-SCOPE.declaration | Phiếu SCOPE / ca, phía cấp, bản và mục declaration / hiệu lực theo T | FM-A-18 |
| EV-REVIEW.observation | Phiếu REVIEW / ca, phía cấp, bản và mục observation / hiệu lực theo T | FM-A-19 |

| Source Field ID trung gian | Mapping tiếp theo dùng trường |
|---|---|
| FLD-I-001 | FM-A-22 |
| FLD-I-002 | FM-A-28, FM-A-30, FM-D-04 |
| FLD-I-003 | FM-B-05, FM-D-04 |
| FLD-I-004 | FM-B-05, FM-B-06, FM-D-04 |
| FLD-I-005 | FM-D-03, FM-D-04 |
| FLD-I-006 | FM-C-03, FM-C-04, FM-D-04 |
| FLD-P-001 | FM-A-22 |
| FLD-P-002 | FM-A-28, FM-A-30, FM-D-04 |
| FLD-P-003 | FM-B-05, FM-D-04 |
| FLD-P-004 | FM-B-05, FM-B-06, FM-D-04 |
| FLD-P-005 | FM-D-03, FM-D-04 |
| FLD-P-006 | FM-C-03, FM-C-04, FM-D-04 |
| FLD-SRC-001 | FM-A-06, FM-A-20, FM-A-21, FM-E-21, FM-A-31 |
| FLD-SRC-002 | FM-A-01, FM-A-02, FM-B-01, FM-B-02, FM-D-01, FM-C-01, FM-A-03, FM-A-04, FM-B-03, FM-B-04, FM-D-02, FM-C-02, FM-A-07, FM-B-05, FM-C-03, FM-D-03, FM-D-08, FM-A-31 |
| FLD-SRC-003 | FM-A-01, FM-A-02, FM-B-01, FM-B-02, FM-D-01, FM-C-01, FM-A-03, FM-A-04, FM-B-03, FM-B-04, FM-D-02, FM-C-02, FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-D-04, FM-D-08, FM-E-12, FM-E-21, FM-A-31 |
| FLD-EV-001 | FM-A-09, FM-A-10, FM-A-11, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-18, FM-A-19, FM-A-21, FM-A-24, FM-A-27, FM-B-07, FM-B-08, FM-B-16, FM-D-04, FM-D-07, FM-D-08, FM-E-03, FM-A-31 |
| FLD-EV-002 | FM-A-28, FM-A-30 |
| FLD-EV-003 | FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-D-04 |
| FLD-EV-004 | FM-A-22, FM-A-24, FM-A-26, FM-A-28, FM-D-04, FM-E-12 |
| FLD-EV-005 | FM-B-05, FM-B-06, FM-B-07, FM-B-08, FM-B-11, FM-B-12, FM-B-13, FM-B-16, FM-C-03, FM-C-04, FM-C-05, FM-D-03, FM-D-04 |
| FLD-EV-006 | FM-B-07, FM-B-16 |
| FLD-EV-007 | FM-B-08, FM-B-16 |
| FLD-EV-008 | FM-D-03, FM-D-04 |
| FLD-EV-009 | FM-D-03, FM-D-04 |
| FLD-EV-010 | FM-D-04 |
| FLD-EV-011 | FM-A-20, FM-A-21, FM-A-27, FM-A-28, FM-A-29, FM-A-30, FM-E-01, FM-E-04, FM-E-18, FM-E-19, FM-E-20, FM-E-21, FM-A-31 |
| FLD-EV-012 | FM-D-12 |
| FLD-A-001 | FM-A-21, FM-A-26, FM-A-27, FM-A-28, FM-A-29, FM-A-30, FM-E-01, FM-A-31 |
| FLD-A-002 | FM-A-22, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-A-28, FM-A-29, FM-B-05, FM-B-06, FM-B-07, FM-B-08, FM-B-09, FM-B-13, FM-B-14, FM-C-03, FM-C-05, FM-D-03, FM-D-04, FM-D-05, FM-D-06, FM-D-07, FM-D-08, FM-D-09, FM-D-10, FM-E-01, FM-E-04, FM-E-12, FM-A-31 |
| FLD-A-003 | FM-A-23, FM-A-24, FM-A-26, FM-D-04, FM-E-12 |
| FLD-A-004 | FM-A-25, FM-A-26, FM-E-03, FM-E-12 |
| FLD-A-005 | FM-A-25, FM-A-26, FM-A-28, FM-D-04, FM-D-12, FM-E-03, FM-A-31 |
| FLD-A-006 | FM-A-26, FM-D-04, FM-E-03, FM-E-12 |
| FLD-A-007 | FM-A-27, FM-A-28 |
| FLD-A-008 | FM-A-28, FM-D-04, FM-E-01, FM-E-03, FM-A-31 |
| FLD-A-009 | FM-A-29, FM-A-30, FM-B-06, FM-B-07, FM-B-08, FM-B-09, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-C-05, FM-C-06, FM-D-04, FM-D-06, FM-D-08, FM-D-09, FM-D-10, FM-D-12, FM-E-01, FM-E-05 |
| FLD-A-010 | FM-D-03, FM-D-04, FM-D-05, FM-D-06, FM-D-08, FM-E-01, FM-E-02, FM-E-03, FM-E-05 |
| FLD-A-011 | FM-D-04, FM-D-08, FM-D-12, FM-E-03 |
| FLD-B-001 | FM-B-09, FM-B-11, FM-B-12, FM-D-04, FM-E-03, FM-E-12 |
| FLD-B-002 | FM-B-07, FM-B-08, FM-B-09, FM-B-11, FM-B-12, FM-B-16, FM-D-04, FM-E-03, FM-E-12, FM-E-14 |
| FLD-B-003 | FM-B-13, FM-B-16, FM-D-04, FM-E-03, FM-E-14 |
| FLD-B-004 | FM-B-13, FM-B-16, FM-D-04, FM-E-03, FM-E-14 |
| FLD-B-005 | FM-B-10, FM-D-04, FM-E-03, FM-E-13 |
| FLD-B-006 | FM-D-04, FM-E-03, FM-E-13 |
| FLD-B-007 | FM-B-13, FM-B-16 |
| FLD-B-008 | FM-B-14, FM-B-16 |
| FLD-B-009 | FM-B-14 |
| FLD-B-010 | FM-B-15, FM-B-16, FM-D-04, FM-E-03, FM-E-15 |
| FLD-B-011 | FM-E-03, FM-E-15 |
| FLD-B-012 | FM-D-04, FM-E-03, FM-E-15 |
| FLD-C-001 | FM-C-04, FM-C-05, FM-C-06, FM-D-04 |
| FLD-C-002 | FM-E-01 |
| FLD-C-003 | FM-C-06, FM-E-03, FM-E-16 |
| FLD-C-004 | FM-D-04, FM-E-03, FM-E-16 |
| FLD-D-001 | FM-D-04 |
| FLD-D-002 | FM-D-05, FM-D-06, FM-D-07, FM-D-08, FM-D-09, FM-E-03 |
| FLD-D-003 | FM-D-06, FM-D-07 |
| FLD-D-004 | FM-D-07, FM-E-02, FM-E-03, FM-E-05 |
| FLD-D-005 | FM-D-08, FM-D-12 |
| FLD-D-006 | FM-D-09, FM-D-10, FM-D-11, FM-D-12, FM-E-03, FM-E-11 |
| FLD-D-007 | FM-D-10, FM-D-11, FM-E-03, FM-E-11 |
| FLD-D-008 | FM-D-11, FM-E-02, FM-E-03, FM-E-11 |
| FLD-D-009 | FM-E-11 |
| FLD-E-001 | FM-E-02, FM-E-03, FM-E-04, FM-E-05, FM-E-17 |
| FLD-E-002 | FM-E-03, FM-E-09, FM-E-11 |
| FLD-E-003 | FM-E-04, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 |
| FLD-E-004 | FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 |
| FLD-KPI-001 | FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10 |
| FLD-EV-013 | FM-A-21, FM-E-01 |
| FLD-EV-014 | FM-A-21, FM-D-03, FM-E-01 |
| FLD-EV-015 | FM-A-21, FM-E-01 |
| FLD-E-005 | FM-A-21, FM-E-01, FM-E-04 |
| FLD-A-012 | FM-E-01, FM-E-03, FM-E-04 |

## 3. Mapping chi tiết theo năm nhóm

### A · Nhận diện nguồn và Matching

| Mapping ID → Target Field ID | Source Field / Evidence ID | Loại · grain nguồn → grain đích · cardinality | Điều kiện và phép xác định | Nhánh thiếu/sai/tranh chấp/ngoài | BR · DEC · DT; BDR / DQ | Case · đầu ra · owner/OQ |
|---|---|---|---|---|---|---|
| FM-A-01 → FLD-I-001 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; lưu trạng thái ô ở mọi occurrence. Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A-03 · 001/002/003/005/010 · — (đầu vào trước DT); 01 / 04/11 | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-A-02 → FLD-I-002 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; có giá trị mới xét ghép. Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự | Thiếu mã giữ dòng; mã bằng nhau còn cần H và hết cạnh tranh | A-01 · 001/002/003/005/010 · — (đầu vào trước DT); 03 / 05/11 | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-A-03 → FLD-P-001 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; lưu trạng thái ô ở mọi occurrence. Xác định mã do chính phía nguồn khai, giữ cả khoảng trắng và số 0 đầu | Thiếu ID vẫn giữ vị trí, chưa chứng minh gốc | A-03 · 001/002/003/005/010 · — (đầu vào trước DT); 01 / 04/11 | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-A-04 → FLD-P-002 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; có giá trị mới xét ghép. Giữ token sau giải mã CSV và vị trí raw. So đúng từng ký tự | Thiếu mã giữ dòng; mã bằng nhau còn cần H và hết cạnh tranh | A-01 · 001/002/003/005/010 · — (đầu vào trước DT); 03 / 05/11 | A13 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-A-05 → FLD-SRC-001 | SRC-EXPORT.label | raw trực tiếp · vị trí nguồn hoặc khai báo → mỗi phía × bản xuất/lần nhận · 1:1 | Mỗi lần nhận. Đọc phía, tên/bản và lần xuất hiện đúng khai báo; giữ riêng các lần nhận | Thiếu version giữ bản riêng, chưa hợp nhất | A-03/A-05 · 001/006 · — (đầu vào trước DT); 01/02 / 04/10 | F10 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-06 → FLD-SRC-002 | FLD-SRC-001, SRC-EXPORT.position | raw trực tiếp, nhiều input · mỗi phía × bản xuất/lần nhận + vị trí nguồn hoặc khai báo → bản xuất × vị trí logic · 1:1 mỗi vị trí | Mỗi occurrence hoặc vùng lỗi chưa tách được. Đọc số bản ghi gốc (header=1) và dòng đầu/cuối đối với ô nhiều dòng; tái sắp xếp giữ locator | Giữ vùng raw chưa diễn giải, tạm dừng phần không xác định | A-03/D-05 · 001/006 · — (đầu vào trước DT); 01/02 / 02/11 | F20 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-07 → FLD-SRC-003 | FLD-SRC-002, SRC-EXPORT.record | raw trực tiếp, nhiều input · bản xuất × vị trí logic + vị trí nguồn hoặc khai báo → bản xuất × vị trí/vùng raw · 1:1 mỗi vị trí | Mọi vị trí nhận được. Dẫn đúng bản, vị trí và nội dung kể cả record thừa/thiếu cột, quote hỏng; giữ nội dung để kiểm nguyên vẹn | Dấu vết lỗi giữ riêng, chưa tự điền hoặc sửa | A-05 · 001/006 · — (đầu vào trước DT); 02/13 / 02/04/11 | F11 · T/R/E/B · Chủ nguồn I/P / 08/11 |
| FM-A-08 → FLD-EV-001 | EV-DOC.locator | evidence theo hiệu lực · mục phiếu → bản phiếu × mục xác nhận · 1 mục nguồn:1 mục chứng từ; 1:1 mỗi bản/mục khi dùng | Mỗi phiếu đã nhận. Đọc danh tính phiếu và người xác nhận; giữ mọi bản, kể cả bản mâu thuẫn | Chưa rõ hiệu lực: giữ phiếu, không tự lấy bản mới nhất | D-02 · 001/002/004/005/006/010 · — (đầu vào trước DT); 13 / 07/10/11 | F06 · T/R/E/B · Người xác nhận của phiếu; BA rà hiệu lực / 01–03/07/08/10–13 |
| FM-A-09 → FLD-EV-002 | FLD-EV-001, EV-H.system_scope | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục phiếu H × phạm vi · 1 mục nguồn:1 mục chứng từ; 1:n ứng viên trong phạm vi khi dùng | Khi so reference. Lấy hệ mã và phạm vi H có hiệu lực cho hai phía | Thiếu H giữ dòng/nhóm mở | A-01 · 001/002/004/005/006/010 · — (đầu vào trước DT); 03 / 05/07 | A13 · T/R/E/B · Hai chủ nguồn I/P / 01–03/07/08/10–13 |
| FM-A-10 → FLD-EV-003 | FLD-EV-001, EV-L.original_occurrences | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục L × gốc/lần xuất được dẫn · 1 mục nguồn:1 mục chứng từ; 1:n lần xuất khi dùng | Khi chứng minh cùng gốc/gộp. Lấy đúng đối tượng G và lời xác nhận của L; đối chiếu riêng nội dung các bản | Thiếu L giữ nghi vấn; raw đổi không được gộp | A-03/A-05 · 001/002/004/005/006/010 · — (đầu vào trước DT); 02/12/13 / 03/04 | F10 · T/R/E/B · Chủ phía xuất / 01–03/07/08/10–13 |
| FM-A-11 → FLD-EV-004 | FLD-EV-001, EV-X.event_finding | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục X × sự kiện được dẫn · 1 mục nguồn:1 mục chứng từ; 1:n ghi nhận khi dùng | Khi phân biệt lặp. Đọc X chỉ đúng sự kiện độc lập hoặc ghi thừa | Chưa rõ giữ ứng viên riêng | A-04 · 001/002/004/005/006/010 · — (đầu vào trước DT); 04/12 / 03/04 | F12 · T/R/E/B · Chủ nguồn sự kiện / 01–03/07/08/10–13 |
| FM-A-12 → FLD-EV-005 | FLD-EV-001, EV-M.semantics | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục M × đối tượng/phép so · 1 mục nguồn:1 mục chứng từ; 1:n mục/phép so khi dùng | Khi dùng một phép so phụ thuộc M. Ghi đúng phạm vi từng thuộc tính được M xác nhận cho I/P và giao dịch | Không suy từ tên nguồn, giữ phần chưa rõ | B-01/C-02 · 001/002/004/005/006/010 · — (đầu vào trước DT); 04/05/08/13 / 06/07/08 | F02/C05 · T/R/E/B · Chủ nguồn xác nhận phép so / 01–03/07/08/10–13 |
| FM-A-13 → FLD-EV-006 | FLD-EV-001, EV-F.item_amount | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục F × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ; n:1 khoản khi đủ căn cứ khi dùng | Khi cần phí làm cầu nối. Đọc đúng từng phiếu phí theo khoản tại T | Tranh chấp giữ mọi phiếu, rút khoản phụ thuộc | B-04 · 001/002/004/005/006/010 · — (đầu vào trước DT); 06/13 / 03/04/07 | B21 · T/R/E/B · Chủ nguồn phí / 01–03/07/08/10–13 |
| FM-A-14 → FLD-EV-007 | FLD-EV-001, EV-J.item_signed | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục J × khoản được xác nhận · 1 mục nguồn:1 mục chứng từ; n:1 khoản khi đủ căn cứ khi dùng | Khi cần J làm cầu nối. Đọc tác động tăng/giảm net theo chứng từ J | Thiếu khác J0 có xác nhận | B-04 · 001/002/004/005/006/010 · — (đầu vào trước DT); 07/13 / 03/07 | F02 · T/R/E/B · Chủ nguồn điều chỉnh / 01–03/07/08/10–13 |
| FM-A-15 → FLD-EV-008 | FLD-EV-001, EV-SI.meaning_validity | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → S-I × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ; 1:n occurrence I khi dùng | Khi ánh xạ trạng thái I. Đọc S-I cho đúng nguồn nội bộ | Thiếu/xung đột → UNKNOWN | D-01 · 001/002/004/005/006/010 · — (đầu vào trước DT); 09/13 / 06/07 | D59 · T/R/E/B · Chủ nguồn I / 01–03/07/08/10–13 |
| FM-A-16 → FLD-EV-009 | FLD-EV-001, EV-SP.meaning_validity | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → S-P × raw × sự kiện × version · 1 mục nguồn:1 mục chứng từ; 1:n occurrence P khi dùng | Khi ánh xạ trạng thái P. Đọc S-P cho đúng nguồn đối tác | Thiếu/xung đột → UNKNOWN | D-01 · 001/002/004/005/006/010 · — (đầu vào trước DT); 09/13 / 06/07 | D59 · T/R/E/B · Chủ nguồn P / 01–03/07/08/10–13 |
| FM-A-17 → FLD-EV-010 | FLD-EV-001, EV-B.event_at_T | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → phiếu B × sự kiện/cặp tại T · 1 mục nguồn:1 mục chứng từ; n:1 cặp/T khi dùng | Khi nhánh trạng thái cần xác nhận bổ sung. Đọc chứng cứ xác nhận hai nghĩa không tương thích cho chính sự kiện tại T | Hai nhãn khác chữ chưa đủ kết luận S_DIFF | D-01/D-02 · 001/002/004/005/006/010 · — (đầu vào trước DT); 09/13 / 03/07 | D59 · T/R/E/B · Người xác nhận nghiệp vụ của ca / 01–03/07/08/10–13 |
| FM-A-18 → FLD-EV-011 | FLD-EV-001, EV-SCOPE.declaration | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → bản khai × đối tượng/phạm vi · 1 mục nguồn:1 mục chứng từ; n:1 scope/bản khi dùng | Mọi báo cáo/lần đánh giá. Đọc từng xác nhận thực có về phạm vi, độ đủ, kỳ và bản chốt/cập nhật | Thiếu nguồn chỉ báo phần nhận; thiếu kỳ giữ chưa phân kỳ | E-06 · 001/002/004/005/006/010 · — (đầu vào trước DT); 10/17 / 01/09/10 | F23/F19 · T/R/E/B · Chủ nguồn và BA / 01–03/07/08/10–13 |
| FM-A-19 → FLD-EV-012 | FLD-EV-001, EV-REVIEW.observation | evidence theo hiệu lực, nhiều input · bản phiếu × mục xác nhận + mục phiếu → mục phiếu rà × đơn vị · 1 mục nguồn:1 mục chứng từ; n:1 đơn vị/lần rà khi dùng | Khi có việc cần rà. Giữ quan sát nghiệp vụ và câu hỏi theo phiếu rà | Chưa có kết quả xử lý thì giữ mở | D-05 · 001/002/004/005/006/010 · — (đầu vào trước DT); 13/16 / 11 | D57 · T/R/E/B · Chuyên viên rà / 01–03/07/08/10–13 |
| FM-A-20 → FLD-A-001 | FLD-EV-011, FLD-SRC-001 | derived có điều kiện, nhiều input · bản khai × đối tượng/phạm vi + mỗi phía × bản xuất/lần nhận → phạm vi × bản đánh giá tại T · n:1 | Mỗi lần rà. Lập biên rà và liệt kê nguồn dự kiến/đã nhận, kỳ trống chỉ khi có chứng cứ | Thiếu nguồn chặn số toàn kỳ, giữ phạm vi quan sát | E-06 · 001/007/010 · 01/02 khi xét phạm vi; 10/17 / 01/09 | F23 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FM-A-21 → FLD-A-002 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | derived có điều kiện, nhiều input · phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận + mỗi phía × bản xuất/lần nhận + phạm vi × kỳ khai báo + lần rà × mốc chốt + lần rà × version + phạm vi × version → phạm vi × bản đánh giá tại T · n:1 mỗi lần đánh giá | Mọi đơn vị và phép tính. Cố định dữ kiện hiệu lực tại T; dẫn bản trước và bằng chứng mới khi có | Giữ từng bản nếu không chứng minh được quan hệ thành viên | E-06/D-05 · 001/007/010 · 01/02 khi xét phạm vi; 14/17 / 07/10 | F19 · R/E/T/B · BA cùng chủ nguồn / 07/08/10 |
| FM-A-22 → FLD-A-003 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + bản xuất × vị trí của I + bản xuất × vị trí của P + mục L × gốc/lần xuất được dẫn + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T → occurrence × snapshot · n:1 kết luận/vị trí | Mỗi occurrence được rà. Đánh giá L/G, chứng cứ sự kiện và raw tại T; hai xác nhận xung đột giữ tranh chấp | Thiếu gốc không tự loại ứng viên | A-03/A-05 · 002/006 · 04 nếu còn nghi; 01/02/12/13 / 03/04/07 | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-23 → FLD-A-004 | FLD-A-003, FLD-EV-003, FLD-SRC-003 | derived có điều kiện, nhiều input · occurrence × snapshot + mục L × gốc/lần xuất được dẫn + bản xuất × vị trí/vùng raw → mỗi occurrence tại snapshot · 0..1 gốc/occurrence | Khi identity đã xác minh. Chỉ dẫn gốc mà bằng chứng xác nhận ở T | Để trống liên kết xác nhận khi chưa rõ hoặc còn tranh chấp | A-03 · 002/006 · 04 nếu còn nghi; 01/12 / 04/11 | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-24 → FLD-A-005 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 | derived có điều kiện, nhiều input · occurrence × snapshot + mục L × gốc/lần xuất được dẫn + mục X × sự kiện được dẫn + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + bản xuất × vị trí/vùng raw → occurrence × snapshot · 0..n giả thuyết/occurrence | Khi danh tính còn mở/đổi. Lưu riêng tất cả giả thuyết/phiếu xung đột, so lần rà trước trong snapshot | Không có gốc giả định thì lưu câu hỏi, vị trí và thiếu gì | A-05 · 002/006 · 04 nếu còn nghi; 02/12/13 / 03/07/11 | F19 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-25 → FLD-A-006 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 | derived có điều kiện, nhiều input · mỗi occurrence tại snapshot + occurrence × snapshot + bản xuất × vị trí/vùng raw + mục L × gốc/lần xuất được dẫn + phạm vi × bản đánh giá tại T → các lần xuất đối chiếu theo gốc tại T · n:1 đánh giá theo nhóm gốc | Khi xét gộp. Đối chiếu toàn bộ nội dung nghiệp vụ các lần xuất và L; chỉ kết luận nguyên vẹn khi có xác nhận | Dù cùng gốc vẫn giữ các bản thay đổi hoặc chưa phân giải | A-03/A-05 · 002/006 · 04 nếu còn nghi; 02/12 / 03/04 | F11 · R/E/T/B · Chủ nguồn xác minh; nhân viên đối soát ghi / 08/11 |
| FM-A-26 → FLD-A-007 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + mỗi occurrence tại snapshot + occurrence × snapshot + các lần xuất đối chiếu theo gốc tại T + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T → ứng viên một phía trong scope/snapshot · n:1 hoặc 1:1 | Occurrence thuộc tập ứng viên. Chỉ gộp khi cùng gốc đã xác minh, nguyên vẹn và hết cạnh tranh về danh tính; nếu chưa rõ giữ ứng viên riêng | Ghi rõ căn cứ chưa gán cho phần còn lại; không gộp theo mã, tiền hay thứ tự | A-03/A-04/A-05 · 002/006/010 · 04/06; 01/02/12 / 04/05/11 | F10/F11 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FM-A-27 → FLD-A-008 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + ứng viên một phía trong scope/snapshot + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận → occurrence × snapshot · 1:0..1 tại T | Mọi occurrence kể cả chưa gán. Đối chiếu mọi occurrence với danh sách candidate trong cùng snapshot. Nhánh 0 lưu lỗi/phạm vi/chưa gán và evidence đã rà | Không rõ gốc vẫn giữ riêng nếu đã là ứng viên; thiếu lý do nhánh 0 là lỗi completeness | A-02/A-03/D-05 · 002/006/010 · 04/06; 01/02/10/11 / 01/09/11 | F11/F17 · R/E/T/B · Nhân viên đối soát / 08/11 |
| FM-A-28 → FLD-A-009 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 | derived có điều kiện, nhiều input · ứng viên một phía trong scope/snapshot + occurrence × snapshot + bản xuất × vị trí của I + bản xuất × vị trí của P + mục phiếu H × phạm vi + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi → đơn vị trong scope/snapshot · mỗi candidate → đúng 1 unit | Trong cùng phạm vi, T và version, nhận diện một unit bằng loại và tập thành viên phân biệt (phía I/P, Candidate). Với đối tượng phạm vi riêng, dẫn danh tính đối tượng trên chứng từ phạm vi và bản/vị trí nguồn. Mỗi Candidate thuộc đúng một unit; các tập thành viên rời nhau và hợp lại đủ tập Candidate của snapshot. Cặp = 1 I + 1 P khi H áp dụng, reference nguyên văn không rỗng khớp và đã hết cạnh tranh theo DEC-006. Nhóm = toàn bộ ≥2 Candidate còn cạnh tranh có căn cứ liên hệ, hợp các nhóm mở có chung thành viên và giữ phía của từng Candidate. Đơn lẻ = 1 I hoặc 1 P. Đối tượng phạm vi riêng = 1 đối tượng được đánh giá theo chứng từ, ghi mọi Candidate liên quan theo phía hoặc tập rỗng khi chưa xác lập Candidate. | Từ từng thành viên tra FLD-A-007 để lấy đủ occurrence cùng phía, đối kiểm chiều ngược bằng FLD-A-008. Theo từng locator về bản xuất, vị trí và raw nguyên văn (FLD-SRC-001/FLD-SRC-002/FLD-SRC-003). Với đối tượng riêng, theo chứng từ về mọi vị trí nguồn được dẫn, kể cả occurrence chưa gán. Thiếu H không tự nối. Khi thay đổi chứng cứ, lập lại membership cho snapshot mới và giữ bản cũ. | A-01/A-02/D-05/E-01 · 001/002/006/010 · 01/02/04/06; 03/10/11/15 / 05/09/11 | A13/F09/F10/F11/F19 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-29 → FLD-A-010 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + bản khai × đối tượng/phạm vi + phạm vi × bản đánh giá tại T → đơn vị trong scope/snapshot · 1:1 | Mọi đối tượng trong phạm vi rà. Đối chiếu chứng từ cho đối tượng ở T; Q vẫn thuộc Ω, O cần chứng minh | Chưa rõ vào Q, tiếp tục quan sát độc lập | D-03/E-01 · 001/002/006/010 · 01/02/04/06; 10/15 / 09 | F17 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-30 → FLD-A-011 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + bản xuất × vị trí của I + bản xuất × vị trí của P + mục phiếu H × phạm vi + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi → đơn vị trong scope/snapshot · 0..1 mô tả/phía thiếu | Khi chỉ thấy một phía. Đối chiếu thành viên với H, khai báo phạm vi và độ đủ; phân biệt thiếu ghi nhận và thiếu cả nguồn | Chưa đủ dữ liệu chỉ mô tả đã quan sát, chưa quy nguyên nhân | A-02/D-05 · 001/002/006/010 · 01/02/04/06; 03/10/11 / 01/09/11 | F08 · R/E/T/B · Nhân viên đối soát / 07/11 |
| FM-A-31 → FLD-A-012 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 | derived có điều kiện, nhiều input · bản xuất × vị trí/vùng raw + bản xuất × vị trí logic + mỗi phía × bản xuất/lần nhận + occurrence × snapshot + phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + bản phiếu × mục xác nhận → vị trí raw nhận × snapshot · 1:1/vị trí nhận | Mọi export, kể cả lỗi hoặc còn tranh chấp. Phân hoạch toàn bộ raw nhận: đã gán đúng một candidate hoặc chưa gán với lý do (ranh giới lỗi, ngoài tập ứng viên có chứng từ, đang chờ quyết định gán). Vùng chưa tách được giữ tọa độ riêng; không đoán số occurrence | Thiếu lý do/vị trí → finding DQ-11. Chuyển rà phần nguồn; chưa xác nhận độ đủ hoặc KPI toàn kỳ bị ảnh hưởng | D-05/E-06 · 001/006/010 · —; 01/02/11/14/17 / 01/09/11 | F11/F23 · T/E/B; R nếu đã có unit · Chủ nguồn và nhân viên đối soát / 07/08/11 |

### B · Tiền, phí và điều chỉnh

| Mapping ID → Target Field ID | Source Field / Evidence ID | Loại · grain nguồn → grain đích · cardinality | Điều kiện và phép xác định | Nhánh thiếu/sai/tranh chấp/ngoài | BR · DEC · DT; BDR / DQ | Case · đầu ra · owner/OQ |
|---|---|---|---|---|---|---|
| FM-B-01 → FLD-I-003 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; cần cho tiền quan sát. Đọc token tiền từ đúng dòng; giữ cả token sai | Giữ trống hoặc lỗi tại vị trí; chưa tính đại lượng phụ thuộc | B-01 · 001/002/003/005/010 · — (đầu vào trước DT); 05 / 02/06 | F02 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-B-02 → FLD-I-004 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; cần để so/cộng tiền. Giữ nguyên ký hiệu tiền tệ của số tiền | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | B-01 · 001/002/003/005/010 · — (đầu vào trước DT); 05 / 02/06 | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-B-03 → FLD-P-003 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; cần cho tiền quan sát. Đọc token tiền từ đúng dòng; giữ cả token sai | Giữ trống hoặc lỗi tại vị trí; chưa tính đại lượng phụ thuộc | B-01 · 001/002/003/005/010 · — (đầu vào trước DT); 05 / 02/06 | F20 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-B-04 → FLD-P-004 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; cần để so/cộng tiền. Giữ nguyên ký hiệu tiền tệ của số tiền | Thiếu hoặc khác tiền tệ thì tách miền, chưa xác nhận phép so | B-01 · 001/002/003/005/010 · — (đầu vào trước DT); 05 / 02/06 | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-B-05 → FLD-B-001 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so + bản xuất × vị trí logic + phạm vi × bản đánh giá tại T → occurrence mỗi phía tại T · 1:0..1 từng occurrence | Mỗi raw amount trong miền tiền VND. Diễn giải nguyên văn theo đơn vị, tiền tệ, chiều. Chỉ công nhận số đúng ngữ nghĩa; không làm tròn raw sai | Trống là thiếu; 1O là sai, USD ngoài miền VND; lưu từng raw | B-01/E-04 · 003/004/007 · 03/04/05/06; 05 / 02/06 | F01/F20 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FM-B-06 → FLD-B-002 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 | derived có điều kiện, nhiều input · mục M × đối tượng/phép so + bản xuất × vị trí của I + bản xuất × vị trí của P + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → phía × ghi nhận/giao dịch tại T · n:1/phía, giao dịch | Khi so/cộng giá trị tiền. Gắn nội dung M vào đúng phía, giao dịch và T | Cơ sở chưa rõ là thiếu; khác cơ sở đã chứng minh tách miền trực tiếp | B-01 · 003/004/007 · 03/04/05/06; 04/05 / 03/06/07 | F02 · R/E/T/B · Chủ I/P xác nhận, nhân viên đối soát sử dụng / 08/12 |
| FM-B-07 → FLD-B-003 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | derived có điều kiện, nhiều input · mục F × khoản được xác nhận + mục M × đối tượng/phép so + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + phía × ghi nhận/giao dịch tại T + đơn vị trong scope/snapshot → khoản của giao dịch tại T · n phiếu:1 khoản | Khi có khoản phí xác nhận hoặc chứng cứ phí bằng 0. Tập hợp F của đúng khoản/sự kiện, loại dẫn chiếu lặp khỏi phép cộng, giữ tất cả phiếu | Mâu thuẫn rút khoản phụ thuộc, cộng phần độc lập đủ chứng từ | B-04/E-04 · 004/007 · 03/04/05; 05/06/13 / 03/04/07 | B21 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FM-B-08 → FLD-B-004 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 | derived có điều kiện, nhiều input · mục J × khoản được xác nhận + mục M × đối tượng/phép so + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T + phía × ghi nhận/giao dịch tại T + đơn vị trong scope/snapshot → khoản của giao dịch tại T · n phiếu:1 khoản | Khi có điều chỉnh hoặc xác nhận J0. Áp dấu tác động net được J/M xác nhận; giữ danh tính khoản khi cộng | J thiếu không phải J0; tranh chấp giữ mọi bản | B-04/E-04 · 004/007 · 03/04/05; 07/13 / 03/04/07 | F02/B26 · R/E/T/B · Chủ nguồn thu/điều chỉnh / 08/12 |
| FM-B-09 → FLD-B-005 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + phạm vi × bản đánh giá tại T → cặp trong snapshot · 2 phía:1 Δ | Có cặp, cùng sự kiện, cơ sở, đơn vị/chiều, tiền tệ và hai số hợp lệ. Δ = VND I − VND P; giữ dấu, chỉ đạt so trực tiếp khi Δ=0 | Không cặp/đã rõ khác cơ sở → ngoài; chưa rõ hoặc raw sai → thiếu phép so | B-01/B-02/B-03 · 002/003/004/007 · 03/04/05/06; 04/05/11/14 / 02/06 | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-10 → FLD-B-006 | FLD-B-005 | derived có điều kiện · cặp trong snapshot → cặp trong snapshot · 1:1 | Δ xác định. Giá trị tuyệt đối của Δ trên đúng cặp | Kế thừa lý do Δ chưa xác định | B-02 · 002/003/004/007 · 03/04/05/06; 05 / 06 | F03 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-11 → FLD-B-007 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + mục M × đối tượng/phép so → cặp trong snapshot · n:1 | Áp dụng cầu nối. Chọn giá trị gross xác nhận đúng cặp/mô hình thu | Thiếu hoặc tranh chấp cơ sở thì chưa dùng | B-04 · 002/003/004/007 · 03/04/05/06; 05/13 / 06/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-12 → FLD-B-008 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + mục M × đối tượng/phép so → cặp trong snapshot · n:1 | Áp dụng cầu nối. Chọn số net thực ghi tại phía P theo M trong demo | Không dùng khoảng cách nguồn làm phí | B-04 · 002/003/004/007 · 03/04/05/06; 05/13 / 06/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-13 → FLD-B-009 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + cặp trong snapshot + khoản của giao dịch tại T + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T → cặp trong snapshot · n khoản:1 cặp | Mô hình hợp lệ, đủ các khoản kể cả zero có chứng cứ. Gross − tổng phí đúng khoản + tổng J có dấu trong cặp | Chưa biết số hoặc giá trị khoản → chưa xác định | B-04/B-05 · 002/003/004/007 · 03/04/05/06; 05/06/07/13 / 01/04/07 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-14 → FLD-B-010 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 | derived có điều kiện, nhiều input · cặp trong snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → cặp trong snapshot · 1:1/cặp | Cầu nối và hai số đủ căn cứ. r = Expected Net − Actual Net tại cùng cặp/bản | Rút khi tranh chấp phụ thuộc, giữ đại lượng độc lập | B-04/B-05 · 002/003/004/007 · 03/04/05/06; 05/06/07/13 / 01/03 | F02/F06 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-15 → FLD-B-011 | FLD-B-010 | derived có điều kiện · cặp trong snapshot → cặp trong snapshot · 1:1 | r xác định. Lấy độ lớn r theo cặp | Kế thừa thiếu/ngoài của r | E-04 · 002/003/004/007 · 03/04/05/06; 18 / 06 | F02 · R/E/T/B · Nhân viên đối soát / 08/12 |
| FM-B-16 → FLD-B-012 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 | derived có điều kiện, nhiều input · mục M × đối tượng/phép so + mục F × khoản được xác nhận + mục J × khoản được xác nhận + khoản của giao dịch tại T + cặp trong snapshot + phía × ghi nhận/giao dịch tại T + bản phiếu × mục xác nhận → cặp trong snapshot · n:1 | Khi đánh giá Amount & Fees của cầu nối. Theo BR-B-05: hồ sơ đủ và r=0; giải thích được phần có chứng từ còn dư; hồ sơ đủ nhưng không giải thích; hoặc thiếu/mâu thuẫn | Thiếu chứng từ giữ INSUFFICIENT_EVIDENCE dù một giả thiết ra 0 | B-05 · 002/003/004/007 · 03/04/05/06; 06/07/13/14 / 01/03/07 | F02/B26 · R/E/T/B · Nhân viên đối soát / 08/12 |

### C · Timing

| Mapping ID → Target Field ID | Source Field / Evidence ID | Loại · grain nguồn → grain đích · cardinality | Điều kiện và phép xác định | Nhánh thiếu/sai/tranh chấp/ngoài | BR · DEC · DT; BDR / DQ | Case · đầu ra · owner/OQ |
|---|---|---|---|---|---|---|
| FM-C-01 → FLD-I-006 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; cần cho Timing. Giữ biểu diễn mốc, offset và precision như nguồn khai | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C-02 · 001/002/003/005/010 · — (đầu vào trước DT); 08 / 02/08 | C05 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-C-02 → FLD-P-006 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; cần cho Timing. Giữ biểu diễn mốc, offset và precision như nguồn khai | Thiếu zone/ngữ nghĩa thì chặn phép so, giữ literal | C-02 · 001/002/003/005/010 · — (đầu vào trước DT); 08 / 02/08 | C05 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-C-03 → FLD-C-001 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so + bản xuất × vị trí logic + phạm vi × bản đánh giá tại T → mốc của một phía ở T · 1:0..1/mốc | Khi diễn giải mốc đã nhận. Giữ raw hai nguồn riêng; đặt từng mốc lên trục thời gian theo offset raw hoặc quy ước nguồn có chứng cứ, kiểm loại sự kiện và precision | Thiếu zone/sai lịch/khác sự kiện thì giữ raw và lý do, không điền giờ | C-01/C-02 · 005 · 03/04/06; 04/08/13 / 02/06/08 | C05 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FM-C-04 → FLD-C-002 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 | derived có điều kiện, nhiều input · mốc của một phía ở T + bản xuất × vị trí của I + bản xuất × vị trí của P + mục M × đối tượng/phép so → mốc của một phía ở T · 1:1/mốc | Khi mốc đủ căn cứ xác định ngày. Rút ngày tại UTC+7 từ mốc đã diễn giải đúng phía; giữ cả hai ngày | Chưa rõ thì giữ ngày nguồn quan sát; không tự xếp kỳ C | C-04 · 005 · 03/04/06; 08/17 / 08 | F18 · R/E/T/B · Chủ nguồn I/P / 10/13 |
| FM-C-05 → FLD-C-003 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + mốc của một phía ở T + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T → cặp × snapshot · 2 mốc:1 | Cặp được liên kết, cùng thanh toán, đủ zone và precision để xét biên. T_P − T_I trên cùng trục; giữ hướng sớm/muộn | Ngoài miền khi chưa có cặp; thiếu căn cứ giữ mở | C-01/C-02/C-03 · 002/005/007 · 03/04/06; 04/08/11/14 / 06/08 | C07 · R/E/T/B · Nhân viên đối soát / 13 |
| FM-C-06 → FLD-C-004 | FLD-C-003, FLD-C-001, FLD-A-009 | derived có điều kiện, nhiều input · cặp × snapshot + mốc của một phía ở T + đơn vị trong scope/snapshot → cặp × snapshot · 1:1 | Cặp cần đánh giá Timing. So độ lớn Δt ≤172800 giây liên tục ở cả hai dấu | Thiếu không gắn T_OUT; độ lớn >172800 mới ngoài | C-03 · 002/005/007 · 03/04/06; 08/14 / 08 | C25 · R/E/T/B · Nhân viên đối soát / 13 |

### D · Trạng thái, quyết định và Reason

| Mapping ID → Target Field ID | Source Field / Evidence ID | Loại · grain nguồn → grain đích · cardinality | Điều kiện và phép xác định | Nhánh thiếu/sai/tranh chấp/ngoài | BR · DEC · DT; BDR / DQ | Case · đầu ra · owner/OQ |
|---|---|---|---|---|---|---|
| FM-D-01 → FLD-I-005 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của I · 1:1 | Bắt buộc có header; lưu cả ô rỗng. Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận | Giữ raw; không đủ điều kiện MAP-D thì UNKNOWN | D-01 · 001/002/003/005/010 · — (đầu vào trước DT); 09 / 06/07 | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn I / 08/11–13 |
| FM-D-02 → FLD-P-005 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 | raw trực tiếp, nhiều input · vị trí nguồn hoặc khai báo + bản xuất × vị trí logic + bản xuất × vị trí/vùng raw → bản xuất × vị trí của P · 1:1 | Bắt buộc có header; lưu cả ô rỗng. Đọc token trạng thái của phiên bản nguồn tại vị trí đã nhận | Giữ raw; không đủ điều kiện MAP-D thì UNKNOWN | D-01 · 001/002/003/005/010 · — (đầu vào trước DT); 09 / 06/07 | F01 · T; R/E/B qua đích sử dụng · Chủ nguồn P / 08/11–13 |
| FM-D-03 → FLD-D-001 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 | derived có điều kiện, nhiều input · bản xuất × vị trí của I + bản xuất × vị trí của P + S-I × raw × sự kiện × version + S-P × raw × sự kiện × version + mục M × đối tượng/phép so + phạm vi × bản đánh giá tại T + bản xuất × vị trí logic + lần rà × mốc chốt + đơn vị trong scope/snapshot → phía × ghi nhận × T · n:1/phía/T | Khi diễn giải trạng thái. Áp bảng MAP-D đúng nguồn, raw, sự kiện và version chứa T; lưu Mapping ID và nghĩa từng phía | Thiếu điều kiện hoặc xung đột → UNKNOWN; raw refunded tự nó chưa chứng minh O | D-01 · 002/003/004/005/006/010 · 01–06; 04/09/13 / 06/07 | D59 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-04 → FLD-D-002 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 | derived có điều kiện, nhiều input · đơn vị trong scope/snapshot + các lần xuất đối chiếu theo gốc tại T + mục X × sự kiện được dẫn + mục L × gốc/lần xuất được dẫn + occurrence × snapshot + phía × ghi nhận × T + S-I × raw × sự kiện × version + S-P × raw × sự kiện × version + phiếu B × sự kiện/cặp tại T + mục M × đối tượng/phép so + bản xuất × vị trí/vùng raw + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + cặp trong snapshot + khoản của giao dịch tại T + cặp × snapshot + mốc của một phía ở T + phạm vi × bản đánh giá tại T + bản phiếu × mục xác nhận + bản xuất × vị trí của I + bản xuất × vị trí của P → đơn vị × chiều × snapshot · n đầu vào → 1 đánh giá cho một chiều; 6 đánh giá phân biệt/đơn vị | Chọn dữ kiện cùng đơn vị, chiều và snapshot. Matching từ unit/phía thiếu, Duplicate từ X/L và tính nguyên vẹn, Source Status từ so sánh có hướng tại T với B khi cần, Amount từ raw/VND/Δ, Fees từ F/J/r và mức giải thích, Timing từ mốc/Δt. Xuất một đánh giá kèm căn cứ cho chiều đang xét. Kiểm đủ sáu chiều phân biệt trên mỗi đơn vị, kể cả chiều thiếu dữ kiện hoặc ngoài miền. | Chứng cứ tranh chấp chỉ rút phần phụ thuộc. NA cấp cặp vẫn giữ lỗi độc lập tại dòng | A-05/B-05/C-03/D-01/D-02 · 002/003/004/005/006/010 · 01–06; 09/13/14/16 / 03/06/07/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-05 → FLD-D-003 | FLD-D-002, FLD-A-010, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · n:1 | Gom đủ sáu đánh giá khác chiều của cùng một unit trong cùng snapshot trước khi chọn nhánh. Sau kiểm hiệu lực chọn theo bảy bước 02 O → 01 Q → 03 X độc lập → 01 khoảng trống → 04 U → 05 F → 06 S; hai nhánh thành công yêu cầu các chiều khác đạt | Thiếu/chưa có quy ước theo nhánh giữ mở; giữ nguyên dấu hiệu độc lập | D-03 · 002/003/004/005/006/010 · 01–06; 09/10/14/15 / 03/09 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-06 → FLD-D-004 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × snapshot (status riêng theo phía) + đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · 1 nhánh + 6 đánh giá/đơn vị → 1 giá trị | Đọc bước DT đã chọn trên bộ sáu đánh giá của cùng unit tại T để xuất đúng một outcome. | Giữ U/Q hoặc O theo DT; không suy từ primary | D-03 · 002/003/004/005/006/010 · 01–06; 15 / 09/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-07 → FLD-D-005 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × snapshot (status riêng theo phía) + đơn vị × chiều × snapshot + bản phiếu × mục xác nhận + phạm vi × bản đánh giá tại T → đơn vị × snapshot (status riêng theo phía) · 1 nhánh + 6 đánh giá/đơn vị → 1 giá trị | Dẫn từ outcome về đánh giá của chiều quyết định trong bộ sáu của chính unit và snapshot đó. Mỗi outcome. Truy đúng điều kiện quyết định tại T, giữ mọi chiều khác để rà | Thiếu dữ kiện là basis giữ mở khi DT yêu cầu | D-03/D-05 · 002/003/004/005/006/010 · 01–06; 14/15 / 07/11 | F06 · R/E/T/B · Nhân viên lập, chuyên viên rà / 01–03/08 |
| FM-D-08 → FLD-D-006 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × chiều × snapshot + bản xuất × vị trí/vùng raw + bản xuất × vị trí logic + bản phiếu × mục xác nhận + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + phạm vi × bản đánh giá tại T → đơn vị × mã × vị trí trong snapshot · n:1 từng vị trí phân biệt | Khi có mã đủ điều kiện. Áp điều kiện từng mã của danh mục D cho quan sát, giữ mọi vị trí phát sinh phân biệt và mức xác nhận tại T | Giữ câu hỏi và unit kể cả khi không có mã; lỗi dòng không chứng minh sai tiền cấp cặp | D-02/D-04/D-05 · 010/007 · 01–06; 13/15/16 / 02/11 | F20 · R/E/T/B · Chuyên viên rà / 04–06/08 |
| FM-D-09 → FLD-D-007 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × mã × vị trí trong snapshot + đơn vị × chiều × snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → đơn vị × mã trong snapshot · n vị trí:1 mã/unit | Nhóm các vị trí đủ điều kiện theo đúng (đơn vị, mã, snapshot). Mỗi nhóm xuất một mã cùng bậc, mức xác nhận và tập vị trí/phiếu liên quan của mã. F20 cho một A_VALUE với hai vị trí P/7, P/8. | Không suy mã từ thiếu primary | D-02/D-04/E-03 · 010/007 · 01–06; 14/15/16/18 / 11 | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-10 → FLD-D-008 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 | derived có điều kiện, nhiều input · đơn vị × mã trong snapshot + đơn vị × mã × vị trí trong snapshot + đơn vị trong scope/snapshot + phạm vi × bản đánh giá tại T → mỗi đơn vị tại T · n:0..1/unit | Tập hợp các mã của cùng đơn vị và snapshot; khi có mã đủ điều kiện, chọn một primary theo bậc nhỏ nhất rồi thứ tự ASCII tăng khi cùng bậc. | 0 mã có thể hợp lệ; có mã mà thiếu primary là lỗi chi tiết cần rà | D-04/E-03 · 010/007 · 01–06; 15/16/18 / 11 | F20 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-11 → FLD-D-009 | FLD-D-007, FLD-D-008, FLD-D-006 | derived có điều kiện, nhiều input · đơn vị × mã trong snapshot + mỗi đơn vị tại T + đơn vị × mã × vị trí trong snapshot → mỗi đơn vị tại T · n mã → 1 tập mã bổ sung/đơn vị | Trên tập mã của chính đơn vị và snapshot, lấy các mã còn lại sau primary; giữ mức xác nhận và các vị trí tương ứng của từng mã. | Tập rỗng khi không có mã phụ; thiếu primary vẫn giữ tập quan sát | D-04 · 010/007 · 01–06; 15/16 / 11 | F06 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |
| FM-D-12 → FLD-D-010 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 | derived có điều kiện, nhiều input · mục phiếu rà × đơn vị + đơn vị trong scope/snapshot + đơn vị × mã × vị trí trong snapshot + đơn vị × snapshot (status riêng theo phía) + occurrence × snapshot → phiếu rà × đơn vị tại T · n:1 phiếu/unit/lần | Khi có việc rà hoặc thiếu căn cứ. Dẫn về đúng đơn vị, phía thiếu, vị trí và lời ghi của chuyên viên; chỉ ghi đã giải quyết khi có căn cứ | Chưa có phiếu thì chờ rà; không tự gán người nhận, SLA hay xác nhận xử lý xong | D-05 · 010/007 · 01–06; 13/15/16 / 11 | F20/D57 · R/E/T/B · Nhân viên ghi, chuyên viên rà / 04–06 |

### E · Báo cáo và KPI

| Mapping ID → Target Field ID | Source Field / Evidence ID | Loại · grain nguồn → grain đích · cardinality | Điều kiện và phép xác định | Nhánh thiếu/sai/tranh chấp/ngoài | BR · DEC · DT; BDR / DQ | Case · đầu ra · owner/OQ |
|---|---|---|---|---|---|---|
| FM-E-01 → FLD-E-001 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 | derived có điều kiện, nhiều input · phạm vi × bản đánh giá tại T + bản khai × đối tượng/phạm vi + đơn vị trong scope/snapshot + mốc của một phía ở T + occurrence × snapshot + vị trí raw nhận × snapshot + phạm vi × kỳ khai báo + lần rà × mốc chốt + lần rà × version + phạm vi × version → kỳ C × phạm vi × version tại T · n:1/bản | Mỗi báo cáo. Cố định tập unit theo chứng cứ kỳ, scope và snapshot; giữ Q/O và danh sách chưa phân kỳ riêng; liên kết bản trước và lý do thay đổi | Nguồn thiếu chỉ báo phần nhận. Phạm vi chồng lấn chưa chứng minh thành viên/version thì giữ riêng | E-01/E-06 · 007/010 · 01–06 theo đơn vị; 10/14/15/17/18 / 01/09/10 | F19/F24 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FM-E-02 → FLD-E-002 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + đơn vị × snapshot (status riêng theo phía) + đơn vị trong scope/snapshot + mỗi đơn vị tại T → kỳ C × phạm vi × version tại T · n:2 tập/bản | Cùng bản/phạm vi. Confirmed Exceptions gồm X; Review Population gồm X và U trong I/Q; giữ đơn vị khi chưa có primary | Giữ đơn vị thiếu primary trong đúng quần thể và công bố hạn chế phân bố | E-02/E-03 · 007/010 · 01–06 theo đơn vị; 15/16/18 / 09/11 | E40 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |
| FM-E-03 → FLD-E-003 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + mỗi occurrence tại snapshot + các lần xuất đối chiếu theo gốc tại T + occurrence × snapshot + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + cặp trong snapshot + khoản của giao dịch tại T + cặp × snapshot + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + đơn vị × mã × vị trí trong snapshot + mỗi đơn vị tại T + đơn vị × mã trong snapshot + đơn vị × chiều × snapshot + bản phiếu × mục xác nhận + vị trí raw nhận × snapshot → bản × đại lượng × thành viên đúng grain · n:1 mỗi đối tượng/đại lượng | Mỗi đại lượng ở từng version. Chọn miền theo định nghĩa KPI, kiểm tư cách và grain trước khi cộng. Truy cả thành viên bị loại, raw và phiếu. Đếm tập vị trí, khoản hoặc unit đúng chỉ tiêu | Không suy số khoản thiếu từ số cặp thiếu; chưa xác minh tư cách chỉ ghi phần quan sát | E-01/E-03/E-04/E-05/E-07 · 007 · 01–06 theo đơn vị; 05/06/07/08/13/14/15/16/17/18 / 01/04/06/09/10/11 | F15/E40 · B/T · Người lập Summary / 07–10/12/13 |
| FM-E-04 → FLD-E-004 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + kỳ C × phạm vi × version tại T + bản khai × đối tượng/phạm vi + phạm vi × bản đánh giá tại T + vị trí raw nhận × snapshot + phạm vi × version → bản × đại lượng · n:1/đại lượng | Mỗi đại lượng/bản. Xét nguồn nhận, kỳ, version, tập đủ/thiếu/ngoài và lý do theo đại lượng. Cất tử/mẫu chính xác, trình tỷ lệ đến hai chữ số; chặn hiển thị điểm giữa chưa chốt | Mẫu 0 chưa tính; có đối tượng nhưng toàn bộ thiếu thì tổng chưa xác định; tập áp dụng rỗng ghi tập rỗng, không mặc định 0 VND | E-06/E-07 · 007 · 01–06 theo đơn vị; 10/14/17/18 / 01/09/10/11 | E37/E43 · B/T · Người lập Summary / 07–10/12/13 |
| FM-E-05 → FLD-KPI-001 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + đơn vị trong scope/snapshot + đơn vị × snapshot (status riêng theo phía) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 phân bố | Cùng bản, tập unit rời nhau. Đếm Ω, I/Q/O, cặp/nhóm/đơn lẻ và mỗi outcome. NΩ=S+F+X+Uᵢ+Uq+O; Nᵢ=S+F+X+Uᵢ | Kỳ trống xác nhận đếm 0; thiếu nguồn chỉ quan sát | E-01 · 007 · 01–06 theo thành viên; 10/11/15/17/18 / 09/10 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-06 → FLD-KPI-002 | FLD-KPI-001, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Direct Rate A — bổ sung. Mẫu dương và cùng tập I. 100 × S/Nᵢ, chỉ S ở tử | Mẫu 0 không tính | E-02 · 007 · 01–06 theo thành viên; 15/18 / 09/10 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-07 → FLD-KPI-003 | FLD-KPI-001, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Successful Rate B — chính. Mẫu dương và cùng tập I. 100 × (S+F)/Nᵢ | Thiếu nguồn hoãn công bố toàn kỳ | E-02 · 007 · 01–06 theo thành viên; 15/18 / 01/09 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-08 → FLD-KPI-004 | FLD-KPI-001, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Resolved Rate C — chỉ dùng để so sánh. Có tập xác định, mẫu dương. 100 × (S+F)/(S+F+X); ghi tập loại U và O | Mẫu 0 chưa xác định | E-02 · 007 · 01–06 theo thành viên; 15/18 / 09 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-09 → FLD-KPI-005 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + kỳ C × phạm vi × version tại T + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 tỷ lệ | Exception Rate — chính. Cùng tập I, mẫu dương. 100 × X/Nᵢ; nhiều reason vẫn một đơn vị X | Mẫu 0 chưa xác định | E-02/E-03 · 007 · 01–06 theo thành viên; 15/16/18 / 09/11 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-10 → FLD-KPI-006 | FLD-KPI-001, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n unit:1 bộ tỷ lệ | Inconclusive Rate — trong phạm vi là chính, toàn tập là bổ sung. Từng mẫu dương đúng quần thể. 100 × Uᵢ/Nᵢ và khi nêu rõ toàn tập: 100 × (Uᵢ+Uq)/NΩ. Kiểm B+X/I+Uᵢ/I=100% trước làm tròn | Q vẫn trong Ω; mẫu 0 chưa tính | E-01/E-02 · 007 · 01–06 theo thành viên; 10/15/18 / 09/10 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-11 → FLD-KPI-007 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · kỳ C × phạm vi × version tại T + mỗi đơn vị tại T + đơn vị × mã trong snapshot + đơn vị × mã × vị trí trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n vị trí/unit:1 bộ đếm/mã | Cố định Confirmed Exceptions hoặc Review Population. Trong cùng version và quần thể đã chọn, P(c) đếm các đơn vị phân biệt có primary c; A(c) đếm các đơn vị phân biệt có c ở bất kỳ vai trò nào; V(c) đếm các bộ phân biệt (đơn vị, c, vị trí) của c. Báo riêng số đơn vị thiếu primary. | Có mã thiếu primary giữ lỗi; không mã vẫn có thể phải rà | E-03 · 007 · 01–06 theo thành viên; 15/16/18 / 04/11 | F20 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-12 → FLD-KPI-008 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + occurrence mỗi phía tại T + phía × ghi nhận/giao dịch tại T + bản xuất × vị trí/vùng raw + mỗi occurrence tại snapshot + các lần xuất đối chiếu theo gốc tại T + occurrence × snapshot + mục X × sự kiện được dẫn + phạm vi × bản đánh giá tại T + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n ghi nhận:1 tổng/miền | Tiền hợp lệ đúng miền; riêng từng cơ sở. Cộng từng ghi nhận nguồn nhận diện được một lần vào tổng quan sát; tổng nghiệp vụ chỉ cộng ghi nhận có tư cách đã xác minh. Ghi hai danh sách riêng | Bản tranh chấp giữ các số quan sát riêng; chưa chọn số đại diện. Không cộng gross với net | E-04 · 007 · 01–06 theo thành viên; 05/13/18 / 02/04/06/07 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-13 → FLD-KPI-009 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · cặp trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:2 tổng | So trực tiếp đủ. ΣΔ và Σabs(Δ) trên cùng các cặp đủ điều kiện; cộng độ lớn từng cặp | Cơ sở chưa biết: thiếu; khác cơ sở xác nhận: ngoài miền | E-04 · 007 · 01–06 theo thành viên; 05/18 / 02/06 | F03 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-14 → FLD-KPI-010 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · khoản của giao dịch tại T + phía × ghi nhận/giao dịch tại T + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n khoản:1 tổng/loại | Chỉ phần có chứng cứ. Cộng từng khoản xác nhận một lần, tách Fee/J và từng miền giao dịch, chiều, currency. Ghi độ phủ theo cặp nếu báo coverage cầu nối | Chưa biết số khoản thiếu thì không đặt mẫu khoản. J=0 phải có căn cứ | E-04 · 007 · 01–06 theo thành viên; 06/07/13/18 / 04/07 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-15 → FLD-KPI-011 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · cặp trong snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 bộ chỉ tiêu | Theo tập cầu nối tại T. Cộng r và độ lớn riêng trên cặp cầu nối đủ; ghi cặp thiếu và bốn mức giải thích | Giữ r thiếu ngoài tổng phần đủ, nêu số cặp chịu ảnh hưởng | E-04 · 007 · 01–06 theo thành viên; 05/06/07/13/18 / 01/07 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-16 → FLD-KPI-012 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 | derived có điều kiện, nhiều input · cặp × snapshot + bản × đại lượng × thành viên đúng grain + bản × đại lượng → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n cặp:1 phân bố | Trên L (các cặp liên kết hợp lệ trong phạm vi KPI), ba số đếm chính là trong cửa sổ (abs(Δt) ≤ 172800 giây), ngoài cửa sổ và thiếu căn cứ so sánh. Δt = T_P − T_I. H = số trong + số ngoài. Hai bình quân và max là chỉ tiêu bổ sung. Trên cùng H thành viên trong cùng snapshot, xuất tổng có dấu ΣΔt, tổng độ lớn Σabs(Δt), trung bình có dấu ΣΔt/H, trung bình độ lớn Σabs(Δt)/H và max abs(Δt), đều tính bằng giây. Lấy độ lớn trên từng cặp trước khi cộng. | H=0 thì không có trung bình hoặc cực đại; còn đếm phần thiếu | E-05 · 007 · 01–06 theo thành viên; 08/14/18 / 06/08 | E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-17 → FLD-KPI-013 | FLD-E-003, FLD-E-004, FLD-E-001 | derived có điều kiện, nhiều input · bản × đại lượng × thành viên đúng grain + bản × đại lượng + kỳ C × phạm vi × version tại T → kỳ × phạm vi × version × chỉ tiêu (grain thành viên ghi trong phép tính) · n thành viên:1 tỷ lệ/đại lượng | Theo từng miền và bản. 100 × n_đủ/(n_đủ+n_thiếu); ghi danh sách và lý do từng thành viên, cùng grain tử/mẫu | Mẫu 0 không thể tính; không dùng số quan sát để lấp số thiếu | E-07 · 007 · 01–06 theo thành viên; 17/18 / 01/06/09/11 | F15/E40 · B/T · Người lập Summary; BA kiểm / 07–10 |
| FM-E-18 → FLD-EV-013 | FLD-EV-011 | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → phạm vi × kỳ khai báo · 1:1 | Khi phân kỳ báo cáo. Đọc định danh kỳ đối soát từ bản khai cho phạm vi; giữ danh sách chưa phân kỳ | Thiếu kỳ giữ riêng; không tự lấy ngày I/P | C-04/E-06 · 001/007 · — (đầu vào trước DT); 17 / 09/10 | F18 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-19 → FLD-EV-014 | FLD-EV-011 | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → lần rà × mốc chốt · 1:1 | Mọi snapshot. Lấy T của lần rà từ khai báo; dùng so hiệu lực từng phiếu | Thiếu T thì chưa hợp nhất hoặc chọn bản trạng thái | E-06 · 001/007 · — (đầu vào trước DT); 14/17 / 07/10 | D59 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-20 → FLD-EV-015 | FLD-EV-011 | evidence theo hiệu lực · bản khai × đối tượng/phạm vi → lần rà × version · 1:1/bản | Mọi snapshot/version. Đọc bản hiện hành và tham chiếu bản trước khi có từ hồ sơ đánh giá | Thiếu liên hệ thì giữ hai bản riêng | E-06 · 001/007 · — (đầu vào trước DT); 14/17 / 10 | F19 · R/E/T/B · BA và chủ nguồn khai báo / 07/10 |
| FM-E-21 → FLD-E-005 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 | derived có điều kiện, nhiều input · bản khai × đối tượng/phạm vi + mỗi phía × bản xuất/lần nhận + bản xuất × vị trí/vùng raw → phạm vi × version · n:1 | Mọi scope được báo cáo. Đối chiếu hai nguồn đã nhận với khai báo trong scope; kiểm cả bản/vị trí lỗi trước khi công bố | Thiếu P chỉ công bố phần nhận; kỳ trống cần xác nhận riêng | E-06 · 007/010 · 01–06 theo đơn vị; 10/17 / 01/09 | F23 · B/T · Nhân viên tổng hợp, BA rà / 07–10 |

### Miền kiểm soát của nhóm D

Áp điều kiện K đúng nguồn, raw, sự kiện, phiên bản có hiệu lực tại T và S-I/S-P. N hoặc chứng cứ tranh chấp giữ raw, lưu UNKNOWN. So trạng thái theo ma trận 25 tổ hợp có hướng của [Decision Table](phase_2_decision_table.md) khi cặp/cùng sự kiện/T đủ căn cứ. Hai nghĩa khác nhau cần B hợp lệ mới xác nhận S_DIFF. Hai FAILED cuối cùng đã xác nhận trong phạm vi có thể tạo X; hai PENDING hoặc hai CANCELLED giữ U. Trường hợp chưa có chính sách xét đúng nhánh khoảng trống.

| MAP-D | Phía · raw | Sự kiện | Nghĩa chuẩn tại T |
|---|---|---|---|
| MAP-D-01 | I · paid | Thanh toán | SUCCESS |
| MAP-D-02 | I · completed | Thanh toán | SUCCESS |
| MAP-D-03 | P · settled | Thanh toán | SUCCESS |
| MAP-D-04 | P · success | Thanh toán | SUCCESS |
| MAP-D-05 | I · failed | Thanh toán | FAILED |
| MAP-D-06 | P · failed | Thanh toán | FAILED |
| MAP-D-07 | I · pending | Thanh toán | PENDING |
| MAP-D-08 | P · pending | Thanh toán | PENDING |
| MAP-D-09 | I · done | Thanh toán | SUCCESS |
| MAP-D-10 | P · done | Thanh toán, bước tiếp nhận | PENDING |
| MAP-D-11 | I · cancelled | Thanh toán | CANCELLED |
| MAP-D-12 | P · cancelled | Thanh toán | CANCELLED |
| MAP-D-13 | I · refunded | Có thể là hoàn tiền | UNKNOWN |
| MAP-D-14 | P · refunded | Có thể là hoàn tiền | UNKNOWN |
| MAP-D-15 | I · ∅ / raw khác | Chưa xác định | UNKNOWN |
| MAP-D-16 | P · ∅ / raw khác | Chưa xác định | UNKNOWN |

| Mã reason | Dữ kiện kích hoạt | Mức · cấp | Bậc |
|---|---|---|---|
| M_REF | Ghi nhận không có mã cần ghép | Thiếu căn cứ · dòng | 1 |
| M_NO_P | Chỉ thấy nội bộ cho mã đủ tin cậy trong phạm vi đã rà | Thiếu phía trong phạm vi · đơn lẻ | 1 |
| M_NO_I | Chỉ thấy đối tác trong phạm vi đã rà | Thiếu phía trong phạm vi · đơn lẻ | 1 |
| M_KEY | Chưa có căn cứ chung dù mã giống | Thiếu căn cứ · ứng viên/nhóm | 1 |
| M_MULTI | Nhiều ứng viên chưa giải quyết ở một/hai phía | Thiếu căn cứ liên kết · nhóm | 1 |
| DUP_TRUE | Đủ chứng từ cùng sự kiện và ghi thừa | Xác nhận · nhóm | 2 |
| DUP_SUSPECT | Có dấu hiệu nhưng thiếu chứng từ phân biệt | Nghi vấn · nhóm | 2 |
| DUP_CHANGED | Có căn cứ về lần gửi lại và nội dung đổi | Nghi vấn về danh tính · lần nhận/nhóm | 2 |
| A_DIFF | Cặp hợp lệ, so được và d>0 | Xác nhận · cặp | 5 |
| A_BASIS | Khác tiền tệ, chiều hoặc chưa xác nhận gross/net | Thiếu căn cứ · cặp | 7 |
| A_VALUE | Một dòng đang rà có raw thiếu/sai | Thiếu dữ kiện cấp dòng · dòng | 7 |
| F_PART | B ghi PARTIALLY_EXPLAINED | Xác nhận còn dư · cặp | 5 |
| F_UNEXP | B ghi UNEXPLAINED trên bộ hồ sơ đủ | Xác nhận còn dư · cặp | 5 |
| F_MISSING | Thiếu chứng từ bắt buộc để giải thích | Thiếu căn cứ · cặp | 7 |
| E_CONFLICT | Hai bằng chứng về cùng sự kiện/khoản/mốc không thống nhất | Xác nhận xung đột, kết luận liên quan còn mở · dòng/nhóm/cặp | 3 |
| T_OUT | Cặp đủ điều kiện và d_t>172800 s | Xác nhận · cặp | 6 |
| T_DATA | Mốc thiếu/sai, sai loại sự kiện, thiếu zone hoặc độ chính xác | Thiếu căn cứ · dòng/cặp | 7 |
| S_DIFF | Cặp hợp lệ có hai trạng thái đã ánh xạ khác nghĩa tại mốc rà | Xác nhận · cặp | 4 |
| S_NONFINAL | Cặp trong phạm vi, cùng nghĩa FAILED, PENDING hoặc CANCELLED tại T | Xác nhận điều kiện nguồn, chỉ FAILED cuối đã xác nhận trong phạm vi làm căn cứ X · cặp | 4 |
| S_UNKNOWN | Thiếu raw, căn cứ ánh xạ hoặc mốc hiệu lực | Thiếu căn cứ · dòng/cặp | 7 |
| MODEL_GAP | Đầu vào tự phủ định hoặc tổ hợp chưa mô hình hóa | Thiếu quy tắc · đơn vị | 8 |

DT-D-02 (ngoài phạm vi có chứng cứ) → DT-D-01 (Q → U) → DT-D-03 (X có ngoại lệ độc lập) → DT-D-01 (fallback → U) → DT-D-04 (thiếu/nghi vấn → U) → DT-D-05 (cầu nối đủ → F) → DT-D-06 (trực tiếp đạt → S). Sau phân hoạch giữ một outcome, một basis, tất cả reason theo vị trí và workflow riêng. Bậc primary hiển thị rồi ASCII trong cùng bậc. Không diễn giải thành ưu tiên tác nghiệp.

## 4. Chỉ mục ngược theo Target Field ID

Từ Target Field ID ở đầu ra chọn mapping tạo trường, kiểm toàn bộ đầu vào ngay tại dòng dưới, lần tiếp với mỗi Field ID cho tới source/evidence của §2. Vị trí của raw lỗi và phiếu bị rút căn cứ cũng là một phần của đường truy.

| Target Field ID | Mapping tạo trường | Tập input trực tiếp đầy đủ |
|---|---|---|
| FLD-I-001 | FM-A-01 | SRC-I.transaction_id, FLD-SRC-002, FLD-SRC-003 |
| FLD-I-002 | FM-A-02 | SRC-I.reference_id, FLD-SRC-002, FLD-SRC-003 |
| FLD-I-003 | FM-B-01 | SRC-I.amount, FLD-SRC-002, FLD-SRC-003 |
| FLD-I-004 | FM-B-02 | SRC-I.currency, FLD-SRC-002, FLD-SRC-003 |
| FLD-I-005 | FM-D-01 | SRC-I.status, FLD-SRC-002, FLD-SRC-003 |
| FLD-I-006 | FM-C-01 | SRC-I.transaction_time, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-001 | FM-A-03 | SRC-P.transaction_id, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-002 | FM-A-04 | SRC-P.reference_id, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-003 | FM-B-03 | SRC-P.amount, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-004 | FM-B-04 | SRC-P.currency, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-005 | FM-D-02 | SRC-P.status, FLD-SRC-002, FLD-SRC-003 |
| FLD-P-006 | FM-C-02 | SRC-P.transaction_time, FLD-SRC-002, FLD-SRC-003 |
| FLD-SRC-001 | FM-A-05 | SRC-EXPORT.label |
| FLD-SRC-002 | FM-A-06 | FLD-SRC-001, SRC-EXPORT.position |
| FLD-SRC-003 | FM-A-07 | FLD-SRC-002, SRC-EXPORT.record |
| FLD-EV-001 | FM-A-08 | EV-DOC.locator |
| FLD-EV-002 | FM-A-09 | FLD-EV-001, EV-H.system_scope |
| FLD-EV-003 | FM-A-10 | FLD-EV-001, EV-L.original_occurrences |
| FLD-EV-004 | FM-A-11 | FLD-EV-001, EV-X.event_finding |
| FLD-EV-005 | FM-A-12 | FLD-EV-001, EV-M.semantics |
| FLD-EV-006 | FM-A-13 | FLD-EV-001, EV-F.item_amount |
| FLD-EV-007 | FM-A-14 | FLD-EV-001, EV-J.item_signed |
| FLD-EV-008 | FM-A-15 | FLD-EV-001, EV-SI.meaning_validity |
| FLD-EV-009 | FM-A-16 | FLD-EV-001, EV-SP.meaning_validity |
| FLD-EV-010 | FM-A-17 | FLD-EV-001, EV-B.event_at_T |
| FLD-EV-011 | FM-A-18 | FLD-EV-001, EV-SCOPE.declaration |
| FLD-EV-012 | FM-A-19 | FLD-EV-001, EV-REVIEW.observation |
| FLD-A-001 | FM-A-20 | FLD-EV-011, FLD-SRC-001 |
| FLD-A-002 | FM-A-21 | FLD-A-001, FLD-EV-011, FLD-EV-001, FLD-SRC-001, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| FLD-A-003 | FM-A-22 | FLD-SRC-003, FLD-I-001, FLD-P-001, FLD-EV-003, FLD-EV-004, FLD-A-002 |
| FLD-A-004 | FM-A-23 | FLD-A-003, FLD-EV-003, FLD-SRC-003 |
| FLD-A-005 | FM-A-24 | FLD-A-003, FLD-EV-003, FLD-EV-004, FLD-EV-001, FLD-A-002, FLD-SRC-003 |
| FLD-A-006 | FM-A-25 | FLD-A-004, FLD-A-005, FLD-SRC-003, FLD-EV-003, FLD-A-002 |
| FLD-A-007 | FM-A-26 | FLD-SRC-003, FLD-A-004, FLD-A-003, FLD-A-005, FLD-A-006, FLD-EV-004, FLD-A-001, FLD-A-002 |
| FLD-A-008 | FM-A-27 | FLD-SRC-003, FLD-A-007, FLD-A-001, FLD-EV-011, FLD-A-002, FLD-EV-001 |
| FLD-A-009 | FM-A-28 | FLD-A-007, FLD-A-008, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-EV-004, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005 |
| FLD-A-010 | FM-A-29 | FLD-A-009, FLD-EV-011, FLD-A-001, FLD-A-002 |
| FLD-A-011 | FM-A-30 | FLD-A-009, FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-001, FLD-EV-011 |
| FLD-B-001 | FM-B-05 | FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-SRC-002, FLD-A-002 |
| FLD-B-002 | FM-B-06 | FLD-EV-005, FLD-I-004, FLD-P-004, FLD-A-009, FLD-A-002 |
| FLD-B-003 | FM-B-07 | FLD-EV-006, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 |
| FLD-B-004 | FM-B-08 | FLD-EV-007, FLD-EV-005, FLD-EV-001, FLD-A-002, FLD-B-002, FLD-A-009 |
| FLD-B-005 | FM-B-09 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-A-002 |
| FLD-B-006 | FM-B-10 | FLD-B-005 |
| FLD-B-007 | FM-B-11 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 |
| FLD-B-008 | FM-B-12 | FLD-A-009, FLD-B-001, FLD-B-002, FLD-EV-005 |
| FLD-B-009 | FM-B-13 | FLD-A-009, FLD-B-007, FLD-B-003, FLD-B-004, FLD-EV-005, FLD-A-002 |
| FLD-B-010 | FM-B-14 | FLD-B-009, FLD-B-008, FLD-A-009, FLD-A-002 |
| FLD-B-011 | FM-B-15 | FLD-B-010 |
| FLD-B-012 | FM-B-16 | FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-007, FLD-B-008, FLD-B-002, FLD-EV-001 |
| FLD-C-001 | FM-C-03 | FLD-I-006, FLD-P-006, FLD-EV-005, FLD-SRC-002, FLD-A-002 |
| FLD-C-002 | FM-C-04 | FLD-C-001, FLD-I-006, FLD-P-006, FLD-EV-005 |
| FLD-C-003 | FM-C-05 | FLD-A-009, FLD-C-001, FLD-EV-005, FLD-A-002 |
| FLD-C-004 | FM-C-06 | FLD-C-003, FLD-C-001, FLD-A-009 |
| FLD-D-001 | FM-D-03 | FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-005, FLD-A-002, FLD-SRC-002, FLD-EV-014, FLD-A-010 |
| FLD-D-002 | FM-D-04 | FLD-A-009, FLD-A-011, FLD-A-010, FLD-A-006, FLD-EV-004, FLD-EV-003, FLD-A-005, FLD-A-003, FLD-D-001, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-005, FLD-SRC-003, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-012, FLD-B-010, FLD-C-004, FLD-C-001, FLD-A-002, FLD-EV-001, FLD-I-005, FLD-P-005, FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-I-006, FLD-P-006, FLD-I-002, FLD-P-002, FLD-A-008 |
| FLD-D-003 | FM-D-05 | FLD-D-002, FLD-A-010, FLD-A-002 |
| FLD-D-004 | FM-D-06 | FLD-D-003, FLD-D-002, FLD-A-010, FLD-A-009, FLD-A-002 |
| FLD-D-005 | FM-D-07 | FLD-D-003, FLD-D-004, FLD-D-002, FLD-EV-001, FLD-A-002 |
| FLD-D-006 | FM-D-08 | FLD-D-002, FLD-SRC-003, FLD-SRC-002, FLD-EV-001, FLD-A-011, FLD-A-009, FLD-A-010, FLD-D-005, FLD-A-002 |
| FLD-D-007 | FM-D-09 | FLD-D-006, FLD-D-002, FLD-A-009, FLD-A-002 |
| FLD-D-008 | FM-D-10 | FLD-D-007, FLD-D-006, FLD-A-009, FLD-A-002 |
| FLD-D-009 | FM-D-11 | FLD-D-007, FLD-D-008, FLD-D-006 |
| FLD-D-010 | FM-D-12 | FLD-EV-012, FLD-A-011, FLD-D-006, FLD-D-005, FLD-A-005, FLD-A-009 |
| FLD-E-001 | FM-E-01 | FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-009, FLD-A-010, FLD-C-002, FLD-A-008, FLD-A-012, FLD-EV-013, FLD-EV-014, FLD-EV-015, FLD-E-005 |
| FLD-E-002 | FM-E-02 | FLD-E-001, FLD-D-004, FLD-A-010, FLD-D-008 |
| FLD-E-003 | FM-E-03 | FLD-E-001, FLD-E-002, FLD-A-004, FLD-A-006, FLD-A-008, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-B-003, FLD-B-004, FLD-B-010, FLD-B-011, FLD-B-012, FLD-C-003, FLD-C-004, FLD-A-010, FLD-D-004, FLD-D-006, FLD-D-008, FLD-D-007, FLD-D-002, FLD-EV-001, FLD-A-012, FLD-A-011, FLD-A-005 |
| FLD-E-004 | FM-E-04 | FLD-E-003, FLD-E-001, FLD-EV-011, FLD-A-002, FLD-A-012, FLD-E-005 |
| FLD-KPI-001 | FM-E-05 | FLD-E-001, FLD-A-010, FLD-A-009, FLD-D-004, FLD-E-003, FLD-E-004 |
| FLD-KPI-002 | FM-E-06 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FLD-KPI-003 | FM-E-07 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FLD-KPI-004 | FM-E-08 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FLD-KPI-005 | FM-E-09 | FLD-KPI-001, FLD-E-002, FLD-E-003, FLD-E-004 |
| FLD-KPI-006 | FM-E-10 | FLD-KPI-001, FLD-E-003, FLD-E-004 |
| FLD-KPI-007 | FM-E-11 | FLD-E-002, FLD-D-008, FLD-D-009, FLD-D-007, FLD-D-006, FLD-E-003, FLD-E-004 |
| FLD-KPI-008 | FM-E-12 | FLD-E-003, FLD-B-001, FLD-B-002, FLD-SRC-003, FLD-A-004, FLD-A-006, FLD-A-003, FLD-EV-004, FLD-A-002, FLD-E-004 |
| FLD-KPI-009 | FM-E-13 | FLD-B-005, FLD-B-006, FLD-E-003, FLD-E-004 |
| FLD-KPI-010 | FM-E-14 | FLD-B-003, FLD-B-004, FLD-B-002, FLD-E-003, FLD-E-004 |
| FLD-KPI-011 | FM-E-15 | FLD-B-010, FLD-B-011, FLD-B-012, FLD-E-003, FLD-E-004 |
| FLD-KPI-012 | FM-E-16 | FLD-C-003, FLD-C-004, FLD-E-003, FLD-E-004 |
| FLD-KPI-013 | FM-E-17 | FLD-E-003, FLD-E-004, FLD-E-001 |
| FLD-EV-013 | FM-E-18 | FLD-EV-011 |
| FLD-EV-014 | FM-E-19 | FLD-EV-011 |
| FLD-EV-015 | FM-E-20 | FLD-EV-011 |
| FLD-E-005 | FM-E-21 | FLD-EV-011, FLD-SRC-001, FLD-SRC-003 |
| FLD-A-012 | FM-A-31 | FLD-SRC-003, FLD-SRC-002, FLD-SRC-001, FLD-A-008, FLD-A-001, FLD-A-002, FLD-EV-011, FLD-A-005, FLD-EV-001 |

## 5. Cardinality, danh tính gốc và version

Theo [CHG-024](../project-management/change_log.md), trong cùng scope/snapshot, một candidate có 1..n occurrence cùng phía. Mỗi occurrence gán 0..1 candidate; mọi occurrence trong tập ứng viên phải gán đúng 1. Mỗi candidate vào đúng một Reconciliation Unit. Khi cùng gốc, có bằng chứng nguyên vẹn và hết mâu thuẫn mới dùng chung một candidate. X xác nhận sự kiện ghi thừa hoặc độc lập vẫn giữ mọi ứng viên. Giá trị tham chiếu và raw tiền bằng nhau không chứng minh gốc.

**Kiểm completeness (REV-003B-01).** Lấy toàn bộ vị trí từ từng bản xuất, so hai tập rời nhau đã gán và chưa gán. Hợp hai tập phải đúng tập vị trí quan sát được; vùng quote hỏng chưa xác định số bản ghi là một vùng lỗi riêng, không đoán số dòng nghiệp vụ. Với nhánh 0 ghi scope/T, version, locator, lý do, phiếu, owner và giới hạn đầu ra trong FLD-A-012. Chỉ cho nhánh 0 khi chưa thể gán bản lỗi, đối tượng có căn cứ ngoài tập ứng viên của lần rà, hoặc đang chờ xác minh việc gán. Giữ trong Source Traceability và danh sách rà/DQ, nêu tác động độ đủ ở Summary; chưa phát sinh outcome hay KPI theo unit chỉ vì có locator. Đối tượng Q/O đã được đánh giá theo DEC-010 vẫn có đơn vị và outcome thích hợp. Thiếu H, thiếu gốc hoặc có tranh chấp tự nó không đủ loại occurrence. F11 giữ cả hai ứng viên P. Finding nếu giao hai tập khác rỗng, hợp thiếu vị trí hoặc nhánh 0 không có lý do.

**Đối chứng nhánh 0 ở cấp logic.** Theo hợp đồng 003A §3, xét vị trí có bản ghi thiếu cột đến mức không thể gán. Từ bản xuất vẫn đi được tới FLD-SRC-002 và FLD-SRC-003. Tại T, FLD-A-008 có tập candidate rỗng và lý do cấu trúc; FLD-A-012 phải chứa chính vị trí đó, owner và phiếu cần bổ sung. Lần ngược từ DQ về đúng bản/vị trí. Không tăng số unit theo outcome cho vị trí chưa gán; nêu ảnh hưởng độ đủ trong FLD-E-005/FLD-E-004. Nếu vẫn nhận diện được ứng viên thì nhánh 0 không áp dụng chỉ vì có một trường lỗi (F20). Với vùng quote hỏng chưa tách được bản ghi, đối chiếu theo vùng và giữ số lượng occurrence chưa biết.

**Danh tính và nguyên vẹn.** FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 lần lượt lưu tình trạng (đã xác minh/chưa xác minh/tranh chấp), gốc đã chứng minh 0..1, tập nghi vấn kèm phiếu/hiệu lực và kết quả nguyên vẹn. Chỉ có phiếu hiệu lực mới cho sửa kết luận trong snapshot mới. F19 dẫn T1 về T0, L, hai vị trí P và quan hệ cũ–mới. Giữ bản cũ để tái lập. Đây là nhãn dữ liệu danh tính, không thêm mã reason/outcome.

## 6. Ma trận độ phủ và walkthrough thực tế

B-AC theo [checklist đã duyệt](../project-management/phase_checklist.md):

> Đủ 18 BDR. Mỗi trường input và trường của bốn đầu ra có định nghĩa, grain, đơn vị, nguồn/phiếu hoặc phép suy dẫn, điều kiện dùng và nhánh thiếu/sai. BA kiểm hai chiều từ header nguồn đến trường đích.

| BDR | Field ID thực tế | Mapping ID có xử lý thông tin này |
|---|---|---|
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

| Thực thể 003A | Field ID để tái kiểm |
|---|---|
| Source Export | FLD-SRC-001 |
| Raw Occurrence | FLD-SRC-003, FLD-SRC-002, FLD-A-008, FLD-A-012 |
| Source Original | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 |
| Candidate | FLD-A-007, FLD-A-008 |
| Reconciliation Unit | FLD-A-009, FLD-A-011, FLD-A-010 |
| Supporting Evidence | FLD-EV-001, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-EV-012 |
| Fee / Adjustment Item | FLD-B-003, FLD-B-004 |
| Assessment Snapshot | FLD-A-002, FLD-EV-014, FLD-EV-015 |
| Outcome và Basis | FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005 |
| Reason | FLD-D-007, FLD-D-008, FLD-D-009 |
| Reason Occurrence | FLD-D-006 |
| Reporting Scope | FLD-EV-013, FLD-A-001, FLD-E-005 |
| Business Summary | FLD-E-001, FLD-E-004 |
| KPI Contribution | FLD-E-003, FLD-KPI-013 |

| Đầu ra hoặc KPI | Mapping tạo giá trị/thuộc tính dùng ở đầu ra |
|---|---|
| Reconciliation Results | FM-A-28, FM-A-29, FM-A-30, FM-A-21, FM-D-04, FM-B-09, FM-B-10, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-B-16, FM-C-05, FM-C-06, FM-D-03, FM-D-05, FM-D-06, FM-D-07 |
| Exception List | FM-E-02, FM-A-28, FM-A-21, FM-D-10, FM-D-11, FM-D-08, FM-D-09, FM-D-07, FM-A-08, FM-A-30, FM-D-12, FM-A-31 |
| Source Traceability | FM-A-05, FM-A-06, FM-A-07, FM-A-09, FM-A-10, FM-A-11, FM-A-12, FM-A-13, FM-A-14, FM-A-15, FM-A-16, FM-A-17, FM-A-18, FM-A-22, FM-A-23, FM-A-24, FM-A-25, FM-A-26, FM-A-27, FM-A-31, FM-A-28, FM-A-21, FM-D-04, FM-D-05, FM-D-07, FM-A-08 |
| Business Summary | FM-E-18, FM-A-20, FM-E-19, FM-E-20, FM-E-21, FM-E-01, FM-E-03, FM-E-04, FM-E-02, FM-E-05, FM-E-06, FM-E-07, FM-E-08, FM-E-09, FM-E-10, FM-E-11, FM-E-12, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17 |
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

**Căn cứ các liên kết.** Từng cặp dưới đây được đọc từ [REV-F-06](phase_2_business_to_data_handoff.md); T trực tiếp, G gián tiếp. Đường G của E-02→17 đi qua E-01/06, đường G của E-07→13 đi qua BR đánh giá như E-04/05. Bảng này làm chuẩn so tập; 003E thực hiện verification tích hợp cấp phase.

| BR | BDR trực tiếp (T) | BDR gián tiếp (G) |
|---|---|---|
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

Các cặp được dùng trực tiếp trong từng mapping được ghi dưới đây, tính cả quan hệ G khi dẫn quần thể hoặc chứng cứ qua quy tắc khác. Các BR khác trong cột điều kiện §3 là căn cứ xử lý upstream/downstream.

| Mapping ID | Cặp BR→BDR có loại quan hệ |
|---|---|
| FM-A-01 | A-03→01 (T) |
| FM-A-02 | A-01→03 (T) |
| FM-B-01 | B-01→05 (T) |
| FM-B-02 | B-01→05 (T) |
| FM-D-01 | D-01→09 (T) |
| FM-C-01 | C-02→08 (T) |
| FM-A-03 | A-03→01 (T) |
| FM-A-04 | A-01→03 (T) |
| FM-B-03 | B-01→05 (T) |
| FM-B-04 | B-01→05 (T) |
| FM-D-02 | D-01→09 (T) |
| FM-C-02 | C-02→08 (T) |
| FM-A-05 | A-03→01/02 (T), A-05→02 (T) |
| FM-A-06 | A-03→01/02 (T), D-05→01 (T) |
| FM-A-07 | A-05→02/13 (T) |
| FM-A-08 | D-02→13 (T) |
| FM-A-09 | A-01→03 (T) |
| FM-A-10 | A-03→02/12 (T), A-05→02/12/13 (T) |
| FM-A-11 | A-04→04/12 (T) |
| FM-A-12 | B-01→04/05 (T), C-02→08/13 (T) |
| FM-A-13 | B-04→06/13 (T) |
| FM-A-14 | B-04→07/13 (T) |
| FM-A-15 | D-01→09/13 (T) |
| FM-A-16 | D-01→09/13 (T) |
| FM-A-17 | D-01→09/13 (T), D-02→13 (T) |
| FM-A-18 | E-06→10/17 (T) |
| FM-A-19 | D-05→13/16 (T) |
| FM-A-20 | E-06→10/17 (T) |
| FM-A-21 | E-06→14/17 (T), D-05→14 (T) |
| FM-A-22 | A-03→01/02/12 (T), A-05→02/12/13 (T) |
| FM-A-23 | A-03→01/12 (T) |
| FM-A-24 | A-05→02/12/13 (T) |
| FM-A-25 | A-03→02/12 (T), A-05→02/12 (T) |
| FM-A-26 | A-03→01/02/12 (T), A-04→12 (T), A-05→02/12 (T) |
| FM-A-27 | A-02→10/11 (T), A-03→01/02 (T), D-05→01/11 (T) |
| FM-A-28 | A-01→03/11 (T), A-02→03/10/11 (T), D-05→11/15 (T), E-01→10/11/15 (T) |
| FM-A-29 | D-03→10/15 (T), E-01→10/15 (T) |
| FM-A-30 | A-02→03/10/11 (T), D-05→11 (T) |
| FM-B-05 | B-01→05 (T), E-04→05 (T) |
| FM-B-06 | B-01→04/05 (T) |
| FM-B-07 | B-04→05/06/13 (T), E-04→05/06/13 (T) |
| FM-B-08 | B-04→07/13 (T), E-04→07/13 (T) |
| FM-B-09 | B-01→04/05/11 (T), B-02→05 (T), B-03→05/14 (T) |
| FM-B-10 | B-02→05 (T) |
| FM-B-11 | B-04→05/13 (T) |
| FM-B-12 | B-04→05/13 (T) |
| FM-B-13 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) |
| FM-B-14 | B-04→05/06/07/13 (T), B-05→06/07/13 (T) |
| FM-B-15 | E-04→18 (T) |
| FM-B-16 | B-05→06/07/13/14 (T) |
| FM-C-03 | C-01→04/08 (T), C-02→08/13 (T) |
| FM-C-04 | C-04→08/17 (T) |
| FM-C-05 | C-01→04/08/11 (T), C-02→08 (T), C-03→08/14 (T) |
| FM-C-06 | C-03→08/14 (T) |
| FM-D-03 | D-01→04/09/13 (T) |
| FM-D-04 | A-05→13 (T), B-05→13/14 (T), C-03→14 (T), D-01→09/13 (T), D-02→13/14/16 (T) |
| FM-D-05 | D-03→09/10/14/15 (T) |
| FM-D-06 | D-03→15 (T) |
| FM-D-07 | D-03→14/15 (T), D-05→14/15 (T) |
| FM-D-08 | D-02→13/16 (T), D-04→15/16 (T), D-05→13/15/16 (T) |
| FM-D-09 | D-02→14/16 (T), D-04→15/16 (T), E-03→15/16/18 (T) |
| FM-D-10 | D-04→15/16 (T), E-03→15/16/18 (T) |
| FM-D-11 | D-04→15/16 (T) |
| FM-D-12 | D-05→13/15/16 (T) |
| FM-E-01 | E-01→10/15/17/18 (T), E-06→10/14/17 (T) |
| FM-E-02 | E-02→15/18 (T), E-03→15/16/18 (T) |
| FM-E-03 | E-01→15/17/18 (T), E-03→15/16/18 (T), E-04→05/06/07/13/18 (T), E-05→08/14/18 (T), E-07→17/18 (T), E-07→13 (G) |
| FM-E-04 | E-06→10/14/17 (T), E-07→17/18 (T), E-07→13 (G) |
| FM-E-05 | E-01→10/11/15/17/18 (T) |
| FM-E-06 | E-02→15/18 (T), E-02→17 (G) |
| FM-E-07 | E-02→15/18 (T) |
| FM-E-08 | E-02→15/18 (T) |
| FM-E-09 | E-02→15/18 (T), E-03→15/16/18 (T) |
| FM-E-10 | E-01→10/15/18 (T), E-02→15/18 (T) |
| FM-E-11 | E-03→15/16/18 (T) |
| FM-E-12 | E-04→05/13/18 (T) |
| FM-E-13 | E-04→05/18 (T) |
| FM-E-14 | E-04→06/07/13/18 (T) |
| FM-E-15 | E-04→05/06/07/13/18 (T) |
| FM-E-16 | E-05→08/14/18 (T) |
| FM-E-17 | E-07→17/18 (T) |
| FM-E-18 | C-04→17 (T), E-06→17 (T) |
| FM-E-19 | E-06→14/17 (T) |
| FM-E-20 | E-06→14/17 (T) |
| FM-E-21 | E-06→10/17 (T) |
| FM-A-31 | D-05→01/11/14 (T), E-06→14/17 (T) |

### Đối chiếu tập ID trên hai tài liệu

Đã so tập định danh và từng quan hệ, kể cả các nguồn/thuộc tính chứng từ bên ngoài. Kết quả có **86 Field ID, 86 Mapping ID, 410 cạnh input → mapping**. Các nhóm mapping A/B/C/D/E lần lượt có **31/16/6/12/21** ID. Mỗi mapping có một đích. Hai chỉ mục tái hiện cùng tập cạnh với bảng chi tiết. Có 66 Field ID dùng trực tiếp ở bốn đầu ra; mỗi trường đều truy tới mapping tạo trường. Các trường còn lại phục vụ đường truy, diễn giải nguồn hoặc tính trung gian.

Đối chiếu ID trả về 0 định danh trùng, 0 tham chiếu treo, 0 chênh lệch giữa tập cạnh xuôi và ngược. Mọi chuỗi phụ thuộc kết thúc ở header/vị trí hoặc thuộc tính phiếu đã khai báo. Đã lần riêng các input bắt buộc cho Δ, candidate, Δt, residual, outcome, P/A/V và điều kiện công bố. Đối chiếu bảng BR–BDR ở cả hai chiều cho 77 T và 2 G; các cặp được dẫn ở từng mapping giữ đúng loại. B-AC đang chờ HUMAN UAT.

### Đối chứng W01–W10

AI tái lập từng fixture riêng ở cấp field mapping theo [Business UAT](phase_2_business_uat.md), [Decision Table](phase_2_decision_table.md), [KPI Dictionary](phase_2_kpi_dictionary.md) và [Validation Report](phase_2_validation_report.md). PASS cần đúng member, khoản, vị trí, grain, version và giá trị. Một chuỗi Field ID bên dưới nêu các điểm kiểm chính; §4 liệt kê đầy đủ đầu vào của từng điểm.

#### W01 · A13

**Field ID** FLD-I-002, FLD-P-002, FLD-EV-002, FLD-A-009.

**Mapping ID** FM-A-02, FM-A-04, FM-A-09, FM-A-28.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | I1(i1,0012), P1(p1,0012), P2(p2,12), H cùng hệ mã hiệu lực trong ca. |
| Expected đã duyệt | Một cặp I1–P1; P2 mang 12 còn riêng. |
| Actual tái lập | So nguyên văn 0012 với từng token P cho đúng một đối tác P1. P2 còn nguyên 12 và không có I tương ứng. Hai phía đều giữ locator. |
| Đường xuôi và ngược | Từ hai header qua H tới thành viên của cặp; từ cặp về chính I1/P1 và H, rồi rà danh sách dòng P còn lại. |
| Đối chiếu | PASS ở cấp tài liệu. Chỉ chứng minh nhận diện trong phạm vi H của A13. |

#### W02 · F10 và F11

**Field ID** FLD-SRC-003, FLD-EV-003, FLD-A-003, FLD-A-004, FLD-A-006, FLD-A-007, FLD-A-008, FLD-A-009, FLD-A-012.

**Mapping ID** FM-A-07, FM-A-10, FM-A-22, FM-A-23, FM-A-25, FM-A-26, FM-A-27, FM-A-28, FM-A-31.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | F10: I1/I2 và L8 xác nhận G/7 nguyên vẹn, P duy nhất. F11: L dẫn P1/P2 về P/7, tiền lần lượt 100000/100001. |
| Expected đã duyệt | F10 một candidate I; F11 hai candidate P dù cùng gốc, rút tổng đại diện. |
| Actual tái lập | F10 gom đúng hai vị trí vào một candidate, tạo một cặp. F11 so hai raw thấy chênh 1 VND giữa bản P, giữ nhóm 1:2 với M_MULTI và DUP_CHANGED. Mỗi vị trí vẫn có đúng một gán tại T của ca. |
| Đường xuôi và ngược | Occurrence → L/gốc → integrity → candidate → unit. Đi ngược từng unit đến tất cả locator và hai giá trị raw của F11. |
| Đối chiếu | PASS ở cấp tài liệu. Hai ca độc lập. Khoảng chênh giữa hai phiên bản P không phải Δ giữa I/P. |

#### W03 · F01 và F03

**Field ID** FLD-I-003, FLD-P-003, FLD-I-004, FLD-P-004, FLD-EV-005, FLD-A-009, FLD-B-001, FLD-B-002, FLD-B-005, FLD-B-006, FLD-KPI-009.

**Mapping ID** FM-B-01, FM-B-03, FM-B-02, FM-B-04, FM-A-12, FM-A-28, FM-B-05, FM-B-06, FM-B-09, FM-B-10, FM-E-13.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | F01 hai bên 100000. F03 hai cặp với I=100000, P=99999 và 100001. H, M xác nhận cặp, cùng chiều/cơ sở gross VND. |
| Expected đã duyệt | Δ=0/+1/−1, d=0/1/1. Chỉ 0 đạt Exact Amount Matching. |
| Actual tái lập | Trừ trên từng cặp: 100000−100000=0; 100000−99999=+1; 100000−100001=−1. Riêng F03 có ΣΔ=0 và Σd=2 VND, hai sai lệch. |
| Đường xuôi và ngược | Hai amount/currency và M → VND/cơ sở → Δ/d → KPI-09. Truy ngược từng cặp trước khi so tổng. |
| Đối chiếu | PASS ở cấp tài liệu. Tổng F03 không hợp nhất hai fixture F01 và F03. |

#### W04 · F02 và B21

**Field ID** FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-A-009, FLD-B-003, FLD-B-004, FLD-B-007, FLD-B-008, FLD-B-009, FLD-B-010, FLD-KPI-010.

**Mapping ID** FM-A-12, FM-A-13, FM-A-14, FM-A-28, FM-B-07, FM-B-08, FM-B-11, FM-B-12, FM-B-13, FM-B-14, FM-E-14.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | F02 G=100000, Fee=2000, J=+500, N=98500. B21 G=500000, N=495000; hai phiếu cùng F1=5000, J=0 có căn cứ. |
| Expected đã duyệt | F02 N dự kiến=98500, r=0. B21 một khoản phí, r=0. |
| Actual tái lập | 100000−2000+500=98500, trừ 98500 còn 0. B21 tập khoản {F1} có cardinality 1; 500000−5000+0−495000=0. Hai phiếu cùng truy được. |
| Đường xuôi và ngược | F/J/M → danh sách khoản → N dự kiến → r. Ngược từ r về gross, actual net, mọi phiếu và danh tính F1. |
| Đối chiếu | PASS ở cấp tài liệu. Chỉ áp mô hình thu đã xác nhận; Δ trực tiếp ngoài miền cho cặp gross/net. |

#### W05 · F06 và F15

**Field ID** FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-001, FLD-B-005, FLD-B-009, FLD-B-010, FLD-C-004, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005, FLD-D-008.

**Mapping ID** FM-A-12, FM-A-13, FM-A-14, FM-A-08, FM-B-09, FM-B-13, FM-B-14, FM-C-06, FM-D-04, FM-D-05, FM-D-06, FM-D-07, FM-D-10.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | F06 F1/F2 mâu thuẫn cùng phí, mốc độc lập +172801 s. F15 cặp 1 tiền hai bên 100000 chưa xác nhận cơ sở; cặp 2 gross 100000, net 99500, phí 500 chưa xác minh. |
| Expected đã duyệt | F06 r thiếu, X dựa Timing. F15 Δ thiếu ở cặp 1, ngoài miền ở cặp 2; r cặp 2 thiếu. |
| Actual tái lập | Rút F tranh chấp làm expected net/r không xác định. 172801>172800 giữ T_OUT, DT-D-03 → X, basis Timing, E_CONFLICT primary. F15 cặp 1 A_BASIS; cặp 2 F_MISSING, không suy phí bằng 500 từ khoảng cách. |
| Đường xuôi và ngược | Phiếu tranh chấp → chiều phí mở; phiếu giờ → Timing → basis → X. Ngược từ r thiếu đến từng phiếu; từ X trở về hai mốc. |
| Đối chiếu | PASS ở cấp tài liệu. Thiếu, sai, tranh chấp và ngoài miền giữ nghĩa riêng; không công bố r giả định. |

#### W06 · C05/C06/C07/C25

**Field ID** FLD-I-006, FLD-P-006, FLD-EV-005, FLD-A-009, FLD-C-001, FLD-C-002, FLD-C-003, FLD-C-004.

**Mapping ID** FM-C-01, FM-C-02, FM-A-12, FM-A-28, FM-C-03, FM-C-04, FM-C-05, FM-C-06.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | I=04/12/2026 10:00:00+07:00. P lần lượt 06/12 10:00:00, 06/12 10:00:01, 02/12 10:00:00, 02/12 09:59:59, cùng +07:00. M xác nhận sự kiện/precision giây. |
| Expected đã duyệt | C05/C07 trong ngưỡng, C06/C25 ngoài. |
| Actual tái lập | Đổi các mốc về cùng trục, lấy P−I theo giây: +172800 trong, +172801 ngoài, −172800 trong, −172801 ngoài. Giữ dấu trước khi lấy độ lớn. |
| Đường xuôi và ngược | Hai raw và M → mốc từng bên → Δt → window. Ngược về đúng phía, offset, loại mốc và precision. |
| Đối chiếu | PASS ở cấp tài liệu. Bốn biên này có zone rõ; thiếu zone/ý nghĩa mốc chặn phép so. |

#### W07 · D59.a/b

**Field ID** FLD-I-005, FLD-P-005, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-014, FLD-D-001, FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005.

**Mapping ID** FM-D-01, FM-D-02, FM-A-15, FM-A-16, FM-A-17, FM-E-19, FM-D-03, FM-D-04, FM-D-05, FM-D-06, FM-D-07.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | I paid cùng sự kiện. P pending hiệu lực 09:00–trước 10:00, settled từ 10:00. B xác nhận khác nghĩa ở 09:30. T1=10:15; tiền/giờ đạt. |
| Expected đã duyệt | T0 03 X/S_DIFF; T1 06 S. |
| Actual tái lập | T0 chọn MAP-D-01/08 → SUCCESS/PENDING; với B tại T0 tạo X. T1 chọn MAP-D-01/03 → SUCCESS/SUCCESS; cặp so trực tiếp đạt tạo S. B cũ không áp vào T1. |
| Đường xuôi và ngược | Raw + phiếu theo phía/version → MAP-D tại T → sáu chiều → DT/outcome. Ngược từ mỗi outcome về khoảng hiệu lực và raw của chính lần đó. |
| Đối chiếu | PASS ở cấp tài liệu. Nguồn demo; SLA PENDING và từ điển thật vẫn mở. |

#### W08 · F20

**Field ID** FLD-A-009, FLD-D-006, FLD-D-007, FLD-D-008, FLD-D-009, FLD-E-002, FLD-KPI-007.

**Mapping ID** FM-A-28, FM-D-08, FM-D-09, FM-D-10, FM-D-11, FM-E-02, FM-E-11.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | H, nhóm I1 và hai P cùng R. P/7 thiếu amount; P/8 raw 1O. M_MULTI bậc 1; A_VALUE bậc 7. |
| Expected đã duyệt | A_VALUE: P=0, A=1, V=2 trong tập rà của ca. |
| Actual tái lập | Primary M_MULTI nên 0 unit có primary A_VALUE. Tập unit chứa A_VALUE có 1 phần tử; hai bộ (unit,A_VALUE,P/7), (unit,A_VALUE,P/8) cho 2. Đếm lại sau đảo thứ tự được 0/1/2. |
| Đường xuôi và ngược | Mã tại raw → Reason Occurrence → Reason/unit → contribution. Từ V về cả hai vị trí; từ A về một unit; từ P về primary. |
| Đối chiếu | PASS ở cấp tài liệu. Số vị trí không nhân số unit hoặc tiền. |

#### W09 · F15/E50 và W/E40

**Field ID** FLD-E-003, FLD-E-004, FLD-B-005, FLD-B-010, FLD-B-003, FLD-B-004, FLD-KPI-002 đến FLD-KPI-006, FLD-KPI-009, FLD-KPI-010, FLD-KPI-011, FLD-KPI-012, FLD-KPI-013.

**Mapping ID** FM-E-03, FM-E-04, FM-B-09, FM-B-14, FM-B-07, FM-B-08, FM-E-06 đến FM-E-10, FM-E-13, FM-E-14, FM-E-15, FM-E-16, FM-E-17.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | F15 như W05; E50 hai số bằng nhau nhưng M thiếu cơ sở. W có S1–4, X1 ở miền trực tiếp; F1,F2,U1 cần cầu nối; Q1/O1 ngoài tập I. |
| Expected đã duyệt | F15 Δ đủ/thiếu/ngoài 0/1/1. E50 0/1/0. W Δ 5/5, phí 2000, J=0 trên phần xác nhận, r đủ 2/3. KPI-12 trên W theo PLAN: H=8; hai tổng cùng 172801 giây, hai trung bình cùng 21600,125 giây, max độ lớn 172801 giây. |
| Actual tái lập | F15 mẫu áp dụng Δ bằng 1, coverage 0%; E50 0/1=0%, ΣΔ chưa xác định. W: {S1,S2,S3,S4,X1} đủ Δ, 0 thiếu, 5 ngoài, ΣΔ=+5 và Σd=5. {F1,F2} mỗi cặp một khoản 1000 và J0 có chứng cứ → 2000 và 0 VND, r=0 trên 2/3, U1 thiếu, 7 ngoài miền r. Timing 7 trong/1 ngoài/0 thiếu trên 8 cặp. H gồm S1–S4, F1, F2 và U1 (bảy Δt bằng 0), cùng X1 (+172801 giây). Q1 và O1 ngoài tập cặp. ΣΔt = Σabs(Δt) = 172801 giây; H = 8; hai trung bình bằng 172801/8 = 21600,125 giây; max abs(Δt) = 172801 giây. Trên W, các phân số của A, B, C, Exception, Inconclusive trong phạm vi và toàn tập lần lượt là 4/8, 6/8, 6/7, 1/8, 1/8 và 2/10. |
| Đường xuôi và ngược | Dữ kiện từng thành viên → miền → danh sách đủ/thiếu/ngoài → tử/mẫu và tổng. Ngược từ 2000 đến hai khoản F1/F2; từ 2/3 về ba cặp, không giả định bao nhiêu khoản U1 thiếu. |
| Đối chiếu | PASS ở cấp tài liệu. E40/F25 bắt đầu từ chi tiết W; chưa có cùng bộ raw/evidence đầy đủ để chứng minh raw-to-summary. P3-AC-05 chờ 003D/E. |

#### W10 · F19/D60

**Field ID** FLD-EV-003, FLD-A-004, FLD-A-006, FLD-A-002, FLD-A-007, FLD-A-008, FLD-A-009, FLD-D-004, FLD-E-001, FLD-KPI-003.

**Mapping ID** FM-A-10, FM-A-23, FM-A-25, FM-A-21, FM-A-26, FM-A-27, FM-A-28, FM-D-06, FM-E-01, FM-E-07.

| Phần kiểm | Bằng chứng |
|---|---|
| Input và điều kiện | T0 I1/P1/P2, thiếu L. T1 bổ sung L xác nhận P1/P2 là hai lần xuất nguyên vẹn của P/7; các chiều khác đạt. |
| Expected đã duyệt | T0 1 nhóm U, B=0/1. T1 1 cặp S, B=1/1. Mỗi bản một unit. |
| Actual tái lập | Dựng riêng membership: T0 một I và hai P → M_MULTI, DT-D-04. T1 một I và một candidate P mang cả P1/P2 → DT-D-06. Quay về T0 vẫn thấy ba candidate, một nhóm. Không cộng hai mẫu số. |
| Đường xuôi và ngược | Bản → tập unit → candidate → occurrence → L hiện có tại T. Theo chiều xuôi cùng occurrence có thể mang liên kết khác ở bản sau. |
| Đối chiếu | PASS ở cấp tài liệu. Bản sau chỉ thay đổi quan hệ theo hiệu lực; cả hai occurrence được bảo toàn. |

## 7. Finding, phần bị chặn và bàn giao

| OQ (OPEN) | Phạm vi | Owner và bằng chứng để tiếp tục | Mapping bị chặn / phần demo được phép |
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

**Kết quả và giới hạn.** Đã đối chiếu B-AC ở cấp AI Verification, REV-P3-01 và ba lưu ý CHG-024. REV-003B-01 được kiểm qua sổ rà, điều kiện nhánh 0 và bảo toàn vị trí. Các fixture W02/W10 minh họa nhánh đã gán; nhánh 0 do lỗi cấu trúc là kiểm chứng quy tắc tài liệu, chưa có tệp CSV chạy thực tế. REV-003B-02 kiểm tập định danh, hai chiều và căn cứ của đích. REV-003B-03 kiểm bảy ngữ nghĩa giá trị ở Dictionary §2, đặc biệt W04/W05/W09. REV-003B-04 kiểm cả 13 miền KPI, thành viên, công bố và điểm giữa còn chặn. Chưa thấy mâu thuẫn cần sửa 003A. Không có kết luận HUMAN UAT hoặc nghiệm thu B-AC/P3-AC-02 tại lần trình này.

**Bàn giao 003C khi PO giao riêng.** Dùng locator, sổ raw đã/chưa gán, nguyên nhân loại/thiếu, evidence có version và tập input/target để lập phép kiểm chi tiết DQ-01–11. Ưu tiên trace vùng raw không tách được, tranh chấp F/J, E49 (0 mã)/E51 (có mã thiếu primary), membership giữa các bản và OQ-07–09. 003D chuẩn bị synthetic pack, 003E tái dựng toàn luồng và đối chiếu độc lập theo REV-P3-02/03. 13 OQ giữ OPEN theo [handoff CHG-022](phase_2_business_to_data_handoff.md).
