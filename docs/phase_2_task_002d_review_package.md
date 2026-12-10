# TASK-002D · Hồ sơ HUMAN UAT trên giấy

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

## Hồ sơ lịch sử tại lần trình HUMAN UAT

**READY FOR UAT · CHG-018 · 09/12/2026.** Reviewer xác nhận FINAL DRAFT REVIEW PASS. Product Owner duyệt DEC-010 cho Demo MVP. Phiếu này dùng để kiểm tra và ghi nhận nghiệm thu cấp task. Cả 61 ID hiện có HUMAN UAT PENDING.

## Phạm vi và bằng chứng

Branch main, HEAD b2851abf7a4cad8c0c32eedaf04345f2b7291a30, khớp ref cục bộ origin/main tại lúc kiểm tra. Đầu phiên có sáu tệp tracked đã sửa và bốn tệp untracked. Trạng thái trước ủy quyền là CHG-017, D01–D55 PASS ở mức DRAFT, DEC-010 PROPOSED. Căn cứ mới là chỉ dẫn «PAYRECON — FINALIZE TASK-002D & PREPARE HUMAN UAT», mục 1, 3–14.

Phase 0–1 DONE, Phase 2 IN_PROGRESS, Phase 3–8 NOT_STARTED. A–C DONE, D chờ HUMAN UAT, E–F NOT_STARTED. DEC-001–006 và DEC-010 APPROVED, DEC-007–009 PROPOSED. P2-AC-01–07 chờ kiểm chứng cấp Phase.

## Acceptance Criteria và REV-D-01–11

| Tiêu chí đối chiếu của task | Đối chứng và kết quả AI |
| --- | --- |
| REV-P2-03, REV-D-01/07/08 · Chuẩn hóa, so trạng thái có căn cứ | Đạt trên giấy. 16 mapping, 5 nghĩa, 25 tổ hợp có hướng; D09–12/34/36/43–46/51/53–56/59/61. Phân biệt lỗi nghiệp vụ, thiếu căn cứ và chính sách còn mở. |
| REV-D-02/09 · Reason, nhiều dấu hiệu, bậc và bằng chứng | Đạt trên giấy. 21 mã giữ nguyên; bậc 1–8 và ASCII; D08/20/28/31/32/37/50/57. D57 giữ P/7 và P/8 cho một mã. |
| REV-D-03/04/10 · Một outcome, precedence, fallback, thành công loại trừ | Đạt trên giấy. Sáu DT ID, bảy bước; D01/02/05/27/28/35/40–46/52/58/61. D28 giữ T_OUT dù E_CONFLICT đứng đầu; D41 rút A_DIFF. |
| REV-D-05 · Phân hoạch, truy nguồn và chuyển rà | Đạt trên giấy. D13/14 kiểm tra thiếu phía đối xứng; D47–50/57/60 kiểm tra hợp đủ, giao rỗng, vị trí nguồn và lịch sử. |
| REV-D-06/11 · Hồi quy, giới hạn, chuẩn bị HUMAN UAT | Đạt kiểm tra AI. D01–55 và D56–61 tái hiện trên giấy. 61 ID, 84 dòng, 0 FAIL. Phiếu trống dành cho PO. Không suy rộng ra đối tác thực hoặc mọi tổ hợp nhiều chiều. |
| BR, RTM, quản trị và bàn giao | Đủ 13 trường mỗi BR-D, chứng cứ PO, liên hệ bốn đầu ra, tài liệu E/F và OPEN QUESTION. A–C giữ nguyên. Nghiệm thu cấp task đang chờ PO. |

## Đặc tả được duyệt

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

## TASK-002D · READY FOR UAT · CHG-018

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

## Lịch sử DRAFT

CHG-016 có 39 ca. CHG-017 đã hồi quy 39 ca và bổ sung D40–D55. Các lựa chọn X/U cho FAILED, phương án khác cho PENDING/CANCELLED và bậc G là lịch sử trước phê duyệt. Bản UAT nghiệp vụ giữ nguyên cả hai bộ kỳ vọng. Phần sau chỉ phục vụ truy vết lựa chọn cũ.

### Bảng quyết định riêng trình Product Owner

Tất cả lựa chọn dưới đây thuộc Demo MVP theo DEC-001. “Định hướng” là đồng ý ngày 09/12/2026; toàn bộ nội dung chi tiết vẫn PROPOSED theo DEC-010. “Trước UAT” là việc PO cần chốt hoặc xác định rõ phần để sau để nghiệm thu D.

| Nội dung | Phương án → khuyến nghị và lý do | Điều kiện, giới hạn và rủi ro | BR-D / DT-D / Reason / UAT | KPI và dữ liệu Phase 3 | Trạng thái |
|---|---|---|---|---|---|
| 1. Danh mục nguồn | Giữ raw hoặc raw + 5 nghĩa → giữ cả hai để tái hiện từng phía | Chỉ các nguồn có chứng từ; rủi ro gán cùng nghĩa theo tên | 01/03–04/S_DIFF/D10–12 | Cần raw, nguồn và mã nghĩa; phân nhóm E chờ duyệt | Trước UAT |
| 2. Mapping | Theo tên hoặc theo sự kiện/V tại T → chọn chứng từ tại T | Thiếu V thì UNKNOWN; không chọn mới nhất | 01/04/S_UNKNOWN/D36,51 | Cần mốc hiệu lực và phiên bản cho Phase 3 | Trước UAT |
| 3. Outcome | Single Status hoặc 1 outcome + nhiều lý do → chọn phương án sau để giữ lớp đánh giá | Năm nhóm; rủi ro nhầm reason với outcome | 03/01–06/MODEL_GAP/D28,35 | E cần cả outcome, reason và đơn vị | Định hướng, chờ duyệt chi tiết |
| 4. Thành công | Chỉ ghép được hoặc tất cả chiều đạt → chọn tất cả | Cùng phạm vi, trạng thái tại T, không còn vấn đề ảnh hưởng | 03/06/S_DIFF/D01,09 | Cần đường truy tới từng đánh giá; tử số còn mở | Trước UAT |
| 5. Giải thích đủ | Gộp S/F hoặc giữ riêng → giữ F cho cầu nối cần chứng từ | r=0 chưa đủ nếu chứng từ xung đột; cùng trị số có thể vẫn cần cầu nối | 03/05–06/E_CONFLICT/D02,27,52 | E quyết định gộp hay tách khi tính; cần mô hình/cơ sở tiền | Định hướng, chờ duyệt điều kiện |
| 6. Từ điển | Nhóm chung hoặc 21 mã có loại trừ → giữ 21 để truy chứng cứ | Không tạo A_DIFF/T_OUT cho cặp chưa lập | 02/03–04/A_VALUE/D25,30 | Cần cấp từng dấu hiệu, tránh cộng lặp | Trước UAT |
| 7. Thiếu/xung đột | Một cờ chung hoặc tách theo hiệu lực → rút phần mất căn cứ, giữ phần độc lập | Xung đột có thể đổi basis chứ không chỉ thêm cờ | 02–03/03–04/E_CONFLICT/D28,40–41 | Cần chứng từ và phạm vi hiệu lực, giữ phần chưa xác định | Trước UAT |
| 8. Đồng hạng | Theo thứ tự nguồn hoặc mã cố định → mã ASCII tăng dần | Cùng mã giữ hết vị trí; rủi ro nhầm ưu tiên với tầm quan trọng | 04/03–04/A_VALUE,T_DATA/D32,37 | E giữ cả danh sách; Phase 3 cần dẫn chiếu theo dòng | Định hướng, chờ duyệt chi tiết |
| 9. Bậc hiển thị | Theo phụ thuộc, tác động hoặc dễ xử lý → 7 bậc đã thống nhất; MODEL_GAP sau cùng | Không đặt SLA hay độ khẩn | 04/01,03/E_CONFLICT,T_OUT/D28,40 | Primary không quyết định nhóm KPI; cần outcome basis riêng | Định hướng; ngoại lệ G chờ PO |
| 10. Nhiều lý do | Chỉ giữ chính hoặc giữ toàn bộ → giữ toàn bộ lý do độc lập | Không thêm mã đồng nghĩa cho cùng chứng cứ | 02/04,03/S_DIFF,A_DIFF,T_OUT/D31,50 | Một đơn vị nhiều lý do; E chốt đơn vị đếm | Định hướng, chờ duyệt chi tiết |
| 11. Phân hoạch | Theo dòng hoặc cặp/nhóm/đơn lẻ → chọn phân hoạch không giao | Không gộp mã rỗng, không tái sử dụng ứng viên. Rà lại nếu có chứng cứ mới | 02,05/04,06/M_REF,M_MULTI/D47–50 | Cần liên hệ lần nhận–gốc–ứng viên–đơn vị–lần rà | Trước UAT |
| 12. Non-success | X cho mọi trạng thái khác SUCCESS hoặc phân biệt cuối/đang chờ → X cho thất bại cuối, U cho pending và hủy đang chờ chính sách | Hai FAILED không tạo S_DIFF. refunded phụ thuộc sự kiện và phạm vi | 01,03/01–04/S_NONFINAL,S_UNKNOWN/D34,44–46,53–54 | Chưa xác định eligibility; cần chứng từ phạm vi, sự kiện và T | OPEN QUESTION trước UAT |
| 13. Phiếu rà | Chỉ có mã hoặc đầy đủ basis và chứng từ → dùng phiếu để tái hiện | Không mặc định đã xem là đã giải quyết; người nhận cuối kỳ chưa xác minh | 05/03–04/E_CONFLICT/D27–28 | Giữ lịch sử đánh giá, không dùng workflow thay outcome | Nội dung phiếu trước UAT; người nhận để sau |
| 14. Fallback | Ưu tiên lỗi mô hình hoặc giữ ngoại lệ độc lập → ưu tiên ngoại lệ trong phạm vi đã xác nhận | Phạm vi chưa rõ thì U; ngoài phạm vi cần G. Không mặc định thành công | 03/01–03/MODEL_GAP/D35,38,40–43 | Cần scope, chứng từ và mô tả khoảng trống; tránh gom U vào S | Trước UAT |
| 15. Quản trị | Ghi theo task hoặc DEC riêng → DEC-010 để kiểm soát thay đổi | Phê duyệt từng phạm vi, điều kiện và tham chiếu; chưa duyệt tự động | 01–05/01–06/toàn bộ/D01–55 | E/F cần phiên bản quyết định còn hiệu lực khi bàn giao | DEC-010 PROPOSED |
