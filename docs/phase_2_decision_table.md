# TASK-002D — Exception Classification & Decision Table

**APPROVED trong Demo MVP · DEC-010 · CHG-018 · 09/12/2026.** Product Owner phê duyệt tại «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT», mục 1, 3–12. Reviewer ghi FINAL DRAFT REVIEW PASS. HUMAN UAT của task còn PENDING. [Đặc tả](phase_2_business_rules.md) · [UAT](phase_2_business_uat.md)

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

### Tương thích giữa nội bộ I và đối tác P · REV-D-07/08

Năm nghĩa đã duyệt trong demo là SUCCESS (thành công), FAILED (thất bại), PENDING (đang xử lý), CANCELLED (đã hủy), UNKNOWN (chưa đủ căn cứ). So tại **một cặp đủ điều kiện, cùng lần thanh toán, cùng T** theo BR-D-01/03 và DEC-010 §4, §6–7 của chỉ dẫn PO. K là điều kiện nguồn và hiệu lực ở bảng mapping. **B** là chứng cứ nghiệp vụ xác nhận hai nghĩa đã ánh xạ thực sự không tương thích cho chính sự kiện ở T. Hai nhãn khác nhau chưa đủ cho S_DIFF. Ma trận ghi kết quả minh họa khi trong phạm vi và mọi chiều khác sạch, so tiền trực tiếp. Với hai SUCCESS, cầu nối đủ theo DEC-004 cho EXPLAINED.

| I | P | Điều kiện | Tương thích | S_DIFF | S_NONFINAL | Chưa kết luận | Outcome · reason · UAT |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SUCCESS | SUCCESS | K hai phía | Tương thích | Không | Không | Thiếu K → giữ mở | S · — · D01 |
| SUCCESS | FAILED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D09 |
| SUCCESS | PENDING | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D11 |
| SUCCESS | CANCELLED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.SC |
| SUCCESS | UNKNOWN | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D12 |
| FAILED | SUCCESS | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.FS |
| FAILED | FAILED | K hai phía | Tương thích | Không | Có, cuối cùng → X | Thiếu K → giữ mở | X · S_NONFINAL · D44 |
| FAILED | PENDING | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.FP |
| FAILED | CANCELLED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.FC |
| FAILED | UNKNOWN | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.FU |
| PENDING | SUCCESS | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.PS |
| PENDING | FAILED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.PF |
| PENDING | PENDING | K hai phía | Tương thích | Không | Có, theo dõi → U | Thiếu K → giữ mở | U · S_NONFINAL · D45 |
| PENDING | CANCELLED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.PC |
| PENDING | UNKNOWN | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.PU |
| CANCELLED | SUCCESS | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.CS |
| CANCELLED | FAILED | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.CF |
| CANCELLED | PENDING | K hai phía + B | Khác nghĩa nếu B xác nhận | Có với B | Không | Thiếu B → giữ mở | X · S_DIFF · D56.CP |
| CANCELLED | CANCELLED | K hai phía | Tương thích | Không | Có, theo dõi → U | Thiếu K → giữ mở | U · S_NONFINAL · D53 |
| CANCELLED | UNKNOWN | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.CU |
| UNKNOWN | SUCCESS | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.US |
| UNKNOWN | FAILED | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.UF |
| UNKNOWN | PENDING | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.UP |
| UNKNOWN | CANCELLED | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.UC |
| UNKNOWN | UNKNOWN | K thiếu tại phía UNKNOWN | Chưa biết | Không | Không | Thiếu nghĩa/hiệu lực | U · S_UNKNOWN · D56.UU |

Với tổ hợp khác nghĩa, kết quả X ở bảng dùng đúng điều kiện B của S_DIFF đã duyệt. Nếu thiếu bằng chứng về sự kiện/T thì đánh giá lại theo chứng cứ thực có. Nếu hai nghĩa đã rõ nhưng tổ hợp cần chính sách đặc thù chưa được quyết định, ghi **OPEN QUESTION** và MODEL_GAP theo DT-D-01, trừ khi có ngoại lệ độc lập đủ căn cứ trong phạm vi (D61). Trạng thái nguồn PENDING/CANCELLED không tự xác lập ngoại lệ. FAILED/FAILED chỉ làm căn cứ X khi thất bại cuối cùng đã xác nhận. Không tự đặt thời hạn hay chính sách hủy.

Raw refunded chưa xác định được sự kiện hoặc phạm vi giữ mở (D46). Phiếu xác nhận nghiệp vụ hoàn ngoài DEC-001 cho O (D43). Giao dịch gốc trong phạm vi nhưng thiếu trạng thái ở T cho U khi các chiều khác sạch (D54).

### Đơn vị và phân hoạch · REV-D-05

Trong phạm vi và mốc đánh giá cố định: **lần xuất hiện** là mỗi lần nhận; **ghi nhận nguồn** là dòng gốc; **ứng viên** là ghi nhận nghiệp vụ xác định theo DEC-006; **nhóm** là các ứng viên cạnh tranh có căn cứ liên hệ; **cặp** là 1:1 đã giải quyết theo DEC-002; **đơn vị rà** là cặp, nhóm còn mở hoặc ứng viên đơn lẻ; **reason** là dấu hiệu ở một trong các cấp đó. Hai dòng thiếu mã ở riêng nếu không có căn cứ liên hệ. Quy về cùng ứng viên chỉ khi chứng minh nhập lại nguyên vẹn. Giữ riêng các giao dịch độc lập; giữ mọi ứng viên của nhóm trùng thật.

Lập tập ứng viên từ toàn bộ nguồn, xác minh mọi cạnh tranh trước khi lập cặp; dành mỗi ứng viên của cặp cho đúng cặp đó. Phần còn lại nhóm theo bằng chứng cạnh tranh, gộp các nhóm mở có chung ứng viên thành một nhóm rà, còn lại là đơn lẻ. Không gộp theo raw rỗng hoặc tiền. Đối chiếu hai chiều danh sách thành viên: hợp các đơn vị bằng tập ứng viên, giao từng đôi rỗng, mọi lần nhận lần được về dòng và đơn vị. Nếu không chứng minh được phân hoạch thì giữ mở và rà nguồn. Một nhóm rà không xác nhận số giao dịch thực. Trong lần rà sau, dẫn lại nhóm cũ, chứng cứ mới và các cặp/nhóm thay thế; giữ lịch sử, chưa có cơ chế ID kỹ thuật. D31/D50: một cặp, một outcome, ba reason. D49: bốn lần xuất hiện nhưng chỉ hai ứng viên và một cặp. KPI thuộc DEC-007.

### Từ điển Reason và bậc hiển thị · REV-D-02

21 mã giữ nguyên. Mỗi dòng ghi tên, định nghĩa qua điều kiện kích hoạt và loại trừ. Mọi mã theo BR-D-02/04 cùng BR nền. **Độc lập** nghĩa là được cùng tồn tại khi có chứng cứ riêng, kể cả ở cấp khác; không ghi hai mã cho cùng một thiếu sót (vd. khi hai phiếu xung đột dùng E_CONFLICT, không thêm F_MISSING cho chính hai phiếu). Các nhãn phí loại trừ nhau tại cùng căn cứ. TRUE/FALSE là điều kiện được xác nhận/bác bỏ; UNKNOWN là có áp dụng nhưng thiếu căn cứ; NOT_APPLICABLE là không có cơ sở áp dụng tại cấp này. Dấu * là chiều không quyết định dòng, vẫn phải giữ mọi quan sát có hiệu lực.

| Mã | Tên | Định nghĩa và kích hoạt | Nhóm | Loại trừ | Mức xác nhận | Cấp | Bậc | BR nền | Bằng chứng | Hành động | Đồng thời | UAT | Approval |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| M_REF | Thiếu mã | Ghi nhận không có mã cần ghép | Matching | Có mã nhưng thiếu quy ước → M_KEY | Thiếu căn cứ | dòng | 1 | A-02 | Mã gốc | hỏi mã nào liên kết được | Độc lập | D15, D47, D48 | APPROVED |
| M_NO_P | Thiếu phía đối tác | Chỉ thấy nội bộ cho mã đủ tin cậy trong phạm vi đã rà | Matching | Có dòng P nhưng thiếu một trường | Thiếu phía trong phạm vi | đơn lẻ | 1 | A-02 | I1, phạm vi P | kiểm tra chứng từ P | Độc lập | D13 | APPROVED |
| M_NO_I | Thiếu phía nội bộ | Chỉ thấy đối tác trong phạm vi đã rà | Matching | Thiếu trường của dòng I hiện có | Thiếu phía trong phạm vi | đơn lẻ | 1 | A-02 | P1, phạm vi I | kiểm tra nguồn I | Độc lập | D14 | APPROVED |
| M_KEY | Hệ mã chưa xác minh | Chưa có căn cứ chung dù mã giống | Matching | Không dùng chỉ vì có hai dòng | Thiếu căn cứ | ứng viên/nhóm | 1 | A-01/02 | Hai raw và H còn thiếu | xác minh hệ mã | Độc lập | D33 | APPROVED |
| M_MULTI | Cạnh tranh ứng viên | Nhiều ứng viên chưa giải quyết ở một/hai phía | Matching | Nhập lại nguyên vẹn đã chứng minh chỉ một ứng viên | Thiếu căn cứ liên kết | nhóm | 1 | A-01/02/03 | Danh sách mọi ứng viên | hỏi căn cứ chọn cặp | Độc lập | D16, D17, D18, D20, D21, D22, D23, D30, D32, D57, D60 | APPROVED |
| DUP_TRUE | Ghi thừa cùng sự kiện | Đủ chứng từ cùng sự kiện và ghi thừa | Duplicate | Cùng mã hay cùng số tiền | Xác nhận | nhóm | 2 | A-04 | X10 và mọi dòng | tra nguồn phát sinh thừa | Độc lập | D20 | APPROVED |
| DUP_SUSPECT | Nghi vấn lặp | Có dấu hiệu nhưng thiếu chứng từ phân biệt | Duplicate | Chỉ dùng khi có dấu hiệu; sự kiện độc lập không phải trùng | Nghi vấn | nhóm | 2 | A-05 | Mã dòng, nguồn và chứng từ thiếu | giữ cả nhóm | Độc lập | D22 | APPROVED |
| DUP_CHANGED | Gửi lại thay đổi | Có căn cứ về lần gửi lại và nội dung đổi | Duplicate | Bản gửi lại nguyên vẹn | Nghi vấn về danh tính | lần nhận/nhóm | 2 | A-03/05 | Hai lần xuất hiện và L17 | xác minh bản thay đổi | Độc lập | D23 | APPROVED |
| A_DIFF | Lệch tiền cùng cơ sở | Cặp hợp lệ, so được và d>0 | Amount | Cầu nối gross/net hoặc chưa có cặp | Xác nhận | cặp | 5 | B-01/02/03 | I/P, M và Δ/d | rà chênh gốc | Độc lập | D07, D08, D31, D40, D50 | APPROVED |
| A_BASIS | Chưa có cơ sở tiền | Khác tiền tệ, chiều hoặc chưa xác nhận gross/net | Amount | Có mô hình gross/net hợp lệ thì rà phí | Thiếu căn cứ | cặp | 7 | B-01 | M và đơn vị/chiều | xác minh cơ sở | Độc lập | D24 | APPROVED |
| A_VALUE | Thiếu hoặc sai tiền nguồn | Một dòng đang rà có raw thiếu/sai | Amount | Không quy thành A_DIFF; thiếu cả dòng dùng M_NO_I/P | Thiếu dữ kiện cấp dòng | dòng | 7 | B-01 | Raw và vị trí dòng | yêu cầu thông tin gốc | Độc lập | D25, D30, D32, D33, D37, D42, D57 | APPROVED |
| F_PART | Giải thích một phần | B ghi PARTIALLY_EXPLAINED | Fees | Phần được giải thích đã mất hiệu lực | Xác nhận còn dư | cặp | 5 | B-04/05 | Chứng từ phần đáng tin và dư | rà phần còn lại | Độc lập | D03 | APPROVED |
| F_UNEXP | Chênh chưa giải thích | B ghi UNEXPLAINED trên bộ hồ sơ đủ | Fees | Thiếu chứng từ | Xác nhận còn dư | cặp | 5 | B-04/05 | Hồ sơ đủ và dư | truy nguyên nhân | Độc lập | D04 | APPROVED |
| F_MISSING | Thiếu căn cứ phí/điều chỉnh | Thiếu chứng từ bắt buộc để giải thích | Fees | Không áp dụng khi cùng cơ sở và không cần xét phí | Thiếu căn cứ | cặp | 7 | B-04/05 | Phiếu còn thiếu và số gốc | yêu cầu bổ sung | Độc lập | D05, D58 | APPROVED |
| E_CONFLICT | Chứng cứ mâu thuẫn | Hai bằng chứng về cùng sự kiện/khoản/mốc không thống nhất | Evidence | Khác thời điểm có diễn biến hợp lệ không tự thành mâu thuẫn | Xác nhận xung đột, kết luận liên quan còn mở | dòng/nhóm/cặp | 3 | A-05/B-04/05/C-02 | Hai phiếu và phần độc lập còn hiệu lực | rà đúng phần bị tranh chấp | Độc lập | D20, D27, D28, D41 | APPROVED |
| T_OUT | Ngoài 48 giờ | Cặp đủ điều kiện và d_t>172800 s | Timing | Đúng ±48h, khác ngày/tháng hoặc thiếu căn cứ | Xác nhận | cặp | 6 | C-01/02/03 | Mốc, zone và Δt/d_t | rà mốc hai phía | Độc lập | D06, D08, D28, D31, D50 | APPROVED |
| T_DATA | Thiếu căn cứ thời gian | Mốc thiếu/sai, sai loại sự kiện, thiếu zone hoặc độ chính xác | Timing | Không có cặp thì chỉ ghi lỗi cấp dòng độc lập; không gắn T_OUT | Thiếu căn cứ | dòng/cặp | 7 | C-01/02/04 | Mốc và M | yêu cầu sự kiện, zone hoặc chứng từ | Độc lập | D26, D30, D32, D33, D37, D39 | APPROVED |
| S_DIFF | Khác nghĩa trạng thái | Cặp hợp lệ có hai trạng thái đã ánh xạ khác nghĩa tại mốc rà | Status | Raw khác nhưng cùng nghĩa, hoặc chưa biết nghĩa | Xác nhận | cặp | 4 | D-01 | Hai raw, phiên bản và S-I/S-P | đối chiếu sự kiện | Độc lập | D09, D11, D31, D50, D56, D59 | APPROVED |
| S_NONFINAL | Cùng trạng thái chưa đủ điều kiện thành công | Cặp trong phạm vi, cùng nghĩa FAILED, PENDING hoặc CANCELLED tại T | Status | Khác nghĩa dùng S_DIFF; unknown dùng S_UNKNOWN | Xác nhận điều kiện nguồn, chỉ FAILED cuối đã xác nhận trong phạm vi làm căn cứ X | cặp | 4 | D-01 | S-I/S-P và T | xác minh kết thúc hay còn theo dõi | Độc lập | D34, D44, D45, D53 | APPROVED |
| S_UNKNOWN | Chưa chuẩn hóa được | Thiếu raw, căn cứ ánh xạ hoặc mốc hiệu lực | Status | Không tự suy từ tên, xung đột chứng cứ cụ thể ghi E_CONFLICT | Thiếu căn cứ | dòng/cặp | 7 | D-01 | Giữ raw/phiên bản và mốc | xác minh với chủ nguồn | Độc lập | D12, D33, D36, D46, D51, D54, D56 | APPROVED |
| MODEL_GAP | Tổ hợp chưa mô hình hóa | Đầu vào tự phủ định hoặc tổ hợp chưa mô hình hóa | Mô hình | Không sinh chỉ vì phạm vi chưa rõ hay thiếu dữ kiện đã có mã | Thiếu quy tắc | đơn vị | 8 | D-03 | Lưu tập điều kiện và trình PO bổ sung | Kiểm tra căn cứ và bổ sung chứng từ | Độc lập | D35, D40, D61 | APPROVED |

**Thứ tự hiển thị.** Bậc 1 Matching, 2 Duplicate, 3 Conflicting Evidence, 4 Source Status, 5 Amount & Fees, 6 Timing ngoài ngưỡng, 7 Missing Information. Trong bậc so mã ASCII tăng dần, giữ mọi tham chiếu nếu cùng mã. Bậc 8 là MODEL_GAP, có thể làm primary nếu đứng một mình. Nếu chưa rõ phạm vi mà chưa có reason độc lập, ghi câu hỏi phạm vi làm outcome basis, để trống primary. Đây không phải độ nghiêm trọng, thứ tự đánh giá hoặc ưu tiên tác nghiệp.

### Năm outcome đã duyệt

| Outcome | Điều kiện đủ | Điều kiện loại trừ |
|---|---|---|
| RECONCILED | Thuộc demo, cặp hợp lệ, duplicate đã giải quyết, hai nguồn xác nhận cùng thanh toán thành công tại T, so tiền trực tiếp cùng cơ sở d=0 và Timing trong ngưỡng | Cần cầu nối phí/điều chỉnh, thiếu căn cứ hoặc có vấn đề ảnh hưởng |
| EXPLAINED | Cùng điều kiện cặp, nguồn và Timing; mô hình thu yêu cầu cầu nối, chứng từ đầy đủ và hợp lệ cho toàn bộ khoản, dư bằng 0 | Phép so trực tiếp đã đủ, hồ sơ thiếu/tranh chấp, còn dư hoặc chiều bắt buộc chưa đạt |
| EXCEPTION | Đã xác nhận thuộc phạm vi và còn ít nhất một ngoại lệ độc lập với căn cứ hợp lệ | Chỉ còn nghi vấn, chưa rõ phạm vi hoặc chính căn cứ ngoại lệ mất hiệu lực |
| INCONCLUSIVE | Phạm vi chưa rõ, hoặc trong phạm vi nhưng chỉ còn nghi vấn, thiếu bằng chứng, mâu thuẫn hay khoảng trống quy tắc | Có chứng cứ ngoài phạm vi, hoặc trong phạm vi có ngoại lệ độc lập còn hiệu lực hay đủ điều kiện S/F |
| OUT_OF_SCOPE | Có chứng cứ xác định đối tượng ngoài phạm vi DEC-001 cho chính đơn vị tại lần rà | Chỉ thấy raw refunded/settled, khác ngày, hay thiếu thông tin không đủ chứng minh phạm vi |

### Bảng quyết định hiện hành · REV-D-03/04 · toàn bộ APPROVED

Trước khi chọn dòng, kiểm tra hiệu lực phạm vi và từng dấu hiệu. Nếu chứng từ mới làm mất căn cứ của một reason, ngừng dùng reason đó để kết luận, giữ mọi nguồn và chứng cứ độc lập. OUTCOME BASIS là bằng chứng kích hoạt dòng tổng hợp; PRIMARY là mã hiển thị theo bậc; ADDITIONAL là toàn bộ mã còn lại kèm mức xác nhận/vị trí. Ví dụ D28: X do T_OUT (Δt=+172801 s); primary E_CONFLICT do F1/F2; additional T_OUT. Không dùng phí tranh chấp để tính dư.

| Thứ tự · DT | Phạm vi và điều kiện sau rà bằng chứng | Matching / Duplicate | Status | Amount / Fees | Timing | Outcome và basis | Chính / phụ | Rà | BR, Decision, UAT | Approval |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 · DT-D-02 | Ngoài đã xác nhận; chưa rõ phạm vi không vào đây | NA/NA | NA | NA/NA | NA | OUT_OF_SCOPE (O) · chứng từ xác nhận đối tượng ngoài DEC-001 | — / giữ quan sát gốc | Lưu căn cứ phạm vi | BR-D-01–05 · DEC-001–006, DEC-010 · D38, D43 | APPROVED |
| 2 · DT-D-01 (phạm vi) | Phạm vi UNKNOWN, kể cả có dấu hiệu quan sát độc lập | * | * | * | * | INCONCLUSIVE (U) · chưa xác minh phạm vi | Theo bậc / toàn bộ còn lại | Xin chứng từ xác định phạm vi | BR-D-01–05 · DEC-001–006, DEC-010 · D42, D46 | APPROVED |
| 3 · DT-D-03 | Trong phạm vi, ≥1 ngoại lệ độc lập còn hiệu lực, kể cả khi chiều khác tự mâu thuẫn | * | * | * | * | EXCEPTION (X) · nêu từng căn cứ còn hiệu lực | Theo bậc / toàn bộ còn lại | Rà cả phần xác nhận và phần còn mở | BR-D-01–05 · DEC-001–006, DEC-010 · D03, D04, D06, D07, D08, D09, D11, D20, D28, D31, D34, D40, D44, D50, D56, D59 | APPROVED |
| 4 · DT-D-01 (fallback) | Trong phạm vi, không còn ngoại lệ xác nhận và đầu vào logic bất nhất/chưa mô hình hóa hoặc không có nhánh đủ điều kiện | * | * | * | * | U · khoảng trống mô hình, loại trừ thiếu căn cứ đã có nhánh 04 | Theo bậc, dùng MODEL_GAP / giữ phần còn lại | Trình PO | BR-D-01–05 · DEC-001–006, DEC-010 · D35, D61 | APPROVED |
| 5 · DT-D-04 | Trong phạm vi, có tình huống thiếu/nghi vấn đã được mô hình hóa; không có X còn hiệu lực | 0 hoặc 1/* | * | * | * | U · chỉ ra phần không đủ/đang chờ | Theo bậc / toàn bộ còn lại | Tra đúng chứng từ | BR-D-01–05 · DEC-001–006, DEC-010 · D05, D12, D13, D14, D15, D16, D17, D18, D21, D22, D23, D24, D25, D26, D27, D30, D32, D33, D36, D37, D39, D41, D45, D47, D48, D51, D53, D54, D56–58, D60 | APPROVED |
| 6 · DT-D-05 | Trong phạm vi, sạch và cầu nối bắt buộc | 1/rõ | SUCCESS/SUCCESS tại T | gross/net · FULLY_EXPLAINED, r=0 | Trong | EXPLAINED (F) · phiếu phí/điều chỉnh đủ, kể cả G=N nếu F và J bù nhau | — / — | Giữ phiếu | BR-D-01–05 · DEC-001–006, DEC-010 · D02, D52 | APPROVED |
| 7 · DT-D-06 | Trong phạm vi, sạch và so trực tiếp, không cần cầu nối | 1/rõ | SUCCESS/SUCCESS tại T | cùng cơ sở d=0 · phí NA đối với phép so | Trong | RECONCILED (S) · tiền cùng cơ sở, hai trạng thái và giờ đủ căn cứ | — / — | Giữ nguồn | BR-D-01–05 · DEC-001–006, DEC-010 · D01, D10, D19, D29, D48, D49, D52, D55, D59, D60 | APPROVED |

**Giải thích điều kiện.** “Sạch” đòi đủ cặp, duplicate đã giải quyết, hai SUCCESS tương thích tại cùng sự kiện/T, Timing trong, bằng chứng đầy đủ và hết vấn đề ảnh hưởng. Chọn cơ sở tiền theo M, tuyệt đối không chọn theo kết quả số. Nếu chỉ cùng trị số nhưng chưa chứng minh cùng cơ sở thì 04, không phải 05/06. Hóa đơn phí không thuộc phép so trực tiếp không tự biến phí NA thành phí UNKNOWN. Khi bắt buộc phải xét phí mà thiếu phiếu thì 04 hoặc 03 nếu có ngoại lệ độc lập. Mã có thể làm căn cứ X gồm DUP_TRUE, S_DIFF, A_DIFF, F_PART, F_UNEXP, T_OUT, và **S_NONFINAL chỉ cho FAILED cuối cùng đã xác nhận trong phạm vi**. Cùng PENDING/CANCELLED giữ U khi hết ngoại lệ độc lập.

### Kiểm tra coverage và conflict

Phân lớp theo phạm vi, hiệu lực ngoại lệ độc lập, loại thiếu căn cứ, rồi theo phép so tiền thực sự cần dùng. Hai lần xét DT-D-01 là hai điều kiện của cùng một ID. Chỉ xét fallback trong phạm vi sau 03; thiếu đã mô hình hóa đi 04. Nếu không khớp nhánh sạch thì giữ mở, dùng 01 khi không có cách giải thích đã mô hình hóa.

| Lớp | Dòng, kết quả | Đối chứng |
|---|---|---|
| Cặp sạch trực tiếp / sạch qua cầu nối | 06 S / 05 F | D01/02, D52 và biến thể |
| Trong + ngoại lệ đã xác nhận | 03 X | D03/08/31 |
| Trong + ngoại lệ độc lập + thiếu hoặc logic bất nhất ở chiều khác | 03 X, giữ cả reason phụ | D28/40 |
| Chính bằng chứng của ngoại lệ mất hiệu lực | Rút reason bị ảnh hưởng, 04 U nếu chỉ còn tranh chấp | D41 |
| Chỉ nghi vấn, đang chờ | 04 U | D22/45/53 |
| Chưa rõ phạm vi, có quan sát độc lập | 01 U | D42/46 |
| Ngoài phạm vi có bằng chứng | 02 O | D38/43 |
| Logic bất nhất, không còn ngoại lệ hợp lệ | 01 U | D35 |
| Cầu nối và trực tiếp có vẻ cùng đúng | Xét M, một cơ sở duy nhất; nếu M tranh chấp giữ mở | D24/52 |

Bất khả thi về nghiệp vụ: tính Δ hay Δt cấp cặp trước liên kết; dùng UNKNOWN làm FALSE; cùng một phép so vừa cùng gross vừa bắt buộc quy gross→net; đồng thời xác nhận hai giá trị phí đang tranh chấp. Giữ nguyên bằng chứng đầu vào nếu gặp diễn giải như vậy. Độ phủ là các lớp điều kiện và ca đại diện trong demo, chưa xác minh mọi raw, nguồn thực hay chính sách KPI.
