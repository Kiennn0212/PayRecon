# TASK-002E · KPI Dictionary & Business Summary · APPROVED

Product Owner · 09/12/2026 · «PAYRECON — FINALIZE TASK-002E & PREPARE HUMAN UAT», mục 1, 3–11 và 15 · CHG-020. Reviewer xác nhận DRAFT REVIEW PASS. Bảng này áp dụng cho Demo MVP, hai nguồn giả lập và hai vai trò của DEC-001. PO nghiệm thu có điều kiện tại CHG-021. E28/E49 đạt, E DONE. [Bằng chứng E28, E49 và đối chứng E50–51](phase_2_business_uat.md). 13 nhóm dưới đây dẫn tới các ca và BR hiện hành. KH8 đưa ví dụ theo reference; PO chọn đơn vị đối soát của DEC-010.

## Điều kiện công bố chung cho cả 13 nhóm

- Ω là tập đơn vị của báo cáo; I, Q, O là các tập rời nhau tương ứng trong, chưa rõ và ngoài phạm vi. NΩ=card(Ω), Nᵢ=card(I). Trong biểu thức đếm, O biểu thị card(O). S/F/X đếm các outcome RECONCILED/EXPLAINED/EXCEPTION; Uᵢ/Uq đếm INCONCLUSIVE trong I/Q. NΩ=S+F+X+Uᵢ+Uq+O; Nᵢ=S+F+X+Uᵢ. Mỗi ứng viên thuộc một đơn vị, mỗi đơn vị có một outcome trong cùng lần đánh giá.
- Trước khi cộng, cố định phạm vi và nguồn nhận được, tình trạng đủ nguồn, kỳ đối soát C đã khai báo, phiên bản, mốc chốt, cấp nghiệp vụ và đơn vị đo. Giữ riêng ngày I/P theo Asia/Ho_Chi_Minh. Thiếu kỳ: lập danh sách chưa phân kỳ trong kiểm soát chung. Không tự lấy ngày một phía để xếp kỳ. Khi báo cáo chồng phạm vi, chỉ hợp nhất nếu xác định được tập thành viên và một phiên bản phù hợp; nếu chưa đủ bằng chứng, giữ báo cáo riêng.
- Bản chốt giữ nguyên phạm vi, T, thành viên và outcome. Bản cập nhật dẫn lại bản chốt, nguồn mới, T mới, thành viên cũ–mới và căn cứ đổi kết luận. Không cộng hai bản. Khi chưa đủ nguồn bắt buộc, chỉ công bố số liệu quan sát với nhãn phần đã nhận. KPI chính thức toàn kỳ chờ đủ dữ liệu.
- Khi Nᵢ>0 và cùng tập, kiểm tra **B + Exception Rate + In-scope Inconclusive Rate = 100%** bằng tử/mẫu gốc. Không bù vào một số hiển thị để ép tổng các số đã làm tròn. Giữ số tiền, thời gian, tử và mẫu nguyên độ chính xác. Tỷ lệ làm tròn đến hai chữ số ở bước trình bày. Không đặt benchmark hay SLA.
- Với mỗi tổng tiền ghi nguồn, ý nghĩa, gross/net, tiền tệ, đơn vị, chiều, điều kiện đủ/thiếu/ngoài tập và danh sách thành viên truy được tới chứng từ. Phạm vi chưa được định nghĩa đầy đủ giữ OPEN QUESTION. Mẫu số độ phủ dùng một cấp thống nhất. Cần chứng cứ riêng mới xác nhận giá trị tiền bằng 0.

| Tình huống | Hiển thị và hành động |
|---|---|
| Tử 0, mẫu dương / mẫu 0 | 0,00% / — Không thể tính |
| Kỳ rỗng đã xác minh / thiếu nguồn bắt buộc | Đếm 0 / Chưa đủ dữ liệu cho KPI toàn kỳ |
| Tập áp dụng tiền đã xác nhận rỗng | Đếm 0 đối tượng, ghi tập rỗng. Không mặc định tổng nghiệp vụ 0 VND |
| Có đối tượng áp dụng nhưng tất cả thiếu căn cứ | Đếm số thiếu, tổng tiền chưa xác định |
| Đối tượng ngoài miền / giá trị 0 có chứng từ | Không áp dụng / 0 VND |
| Kỳ hoặc giá trị còn thiếu căn cứ | Chưa xác định, lưu đối tượng và lý do |
| Mẫu số coverage bằng 0 | — Không thể tính, kèm số ngoài tập; không gán 0% hay 100% |

## Đặc tả 13 nhóm chỉ số

### KPI-01 · Phân bố đơn vị và phạm vi

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-01 |
| 2. Tên | Phân bố đơn vị và phạm vi |
| 3. Định nghĩa nghiệp vụ | Số đơn vị ở từng phạm vi, loại đơn vị và outcome của Ω. Đây là số liệu kiểm soát. |
| 4. Mục tiêu | Kiểm soát toàn bộ khối lượng đã rà |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | đơn vị, cặp, nhóm |
| 7. Quần thể | Ω, theo phạm vi và loại đơn vị |
| 8. Tử số | Không áp dụng cho số đếm |
| 9. Mẫu số | Không áp dụng cho số đếm |
| 10. Công thức | Đếm riêng Ω, I, Q, O, cặp L, nhóm G, đơn lẻ và mỗi outcome. NΩ = S+F+X+Uᵢ+Uq+O; Nᵢ = S+F+X+Uᵢ. |
| 11. Bao gồm | Phân hoạch Ω theo DEC-010 hoàn chỉnh tại T. Đếm riêng lần xuất hiện, ghi nhận nguồn, ứng viên, cặp, nhóm mở, đơn vị, giao dịch thực đã xác định, số mã và số vị trí. Một nhóm chưa giải quyết chỉ là một đơn vị rà. |
| 12. Loại trừ | Q/O ngoài mẫu I; giữ trong Ω |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Thành viên, tư cách nguồn, scope, outcome, loại đơn vị |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Một thành viên phân hoạch góp một lần vào một outcome tại T. |
| 20. Hiển thị / làm tròn | đơn vị, cặp, nhóm; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/06 |
| 23. UAT liên quan | UAT-E 01–03,07–08,11–15,34–36,40, 44,49 |
| 24. Diễn giải / giới hạn | Đọc số đơn vị theo loại. Một nhóm mở chưa chứng minh có đúng một giao dịch thật. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-02 · Tỷ lệ khớp trực tiếp A

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-02 |
| 2. Tên | Tỷ lệ khớp trực tiếp A |
| 3. Định nghĩa nghiệp vụ | KPI bổ sung. Đo phần so trực tiếp thành công trên tập I. |
| 4. Mục tiêu | Đo phần so trực tiếp thành công |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | % |
| 7. Quần thể | I |
| 8. Tử số | S |
| 9. Mẫu số | Nᵢ |
| 10. Công thức | 100 × S / Nᵢ |
| 11. Bao gồm | Giữ F/X/Uᵢ trong mẫu và công bố Q/O bị loại. |
| 12. Loại trừ | Q, O |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Scope, outcome và từng đơn vị S trong I |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Mỗi đơn vị S một lần trong tử; mỗi đơn vị I một lần trong mẫu. |
| 20. Hiển thị / làm tròn | %; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/02 |
| 23. UAT liên quan | UAT-E 02–04,09–10,37, 40 |
| 24. Diễn giải / giới hạn | A chỉ nói về khớp trực tiếp, vì vậy đọc cùng số F. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-03 · Tỷ lệ thành công B

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-03 |
| 2. Tên | Tỷ lệ thành công B |
| 3. Định nghĩa nghiệp vụ | KPI chính. Đo phần đủ căn cứ hoàn tất trực tiếp hoặc qua cầu nối trên tập I. |
| 4. Mục tiêu | Đo phần đủ căn cứ hoàn tất trực tiếp hoặc qua cầu nối |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | % |
| 7. Quần thể | I |
| 8. Tử số | S+F |
| 9. Mẫu số | Nᵢ |
| 10. Công thức | 100 × (S+F) / Nᵢ |
| 11. Bao gồm | Giữ riêng S và F. X và Uᵢ thuộc mẫu, Q/O bị loại nhưng vẫn công bố. |
| 12. Loại trừ | Q, O |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Scope, outcome S/F tách riêng và danh sách I |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Mỗi đơn vị thuộc một trong hai nhóm S/F chỉ góp một lần vào tử. |
| 20. Hiển thị / làm tròn | %; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/02 |
| 23. UAT liên quan | UAT-E 01–04,07–11,37,40, 40,43–44 |
| 24. Diễn giải / giới hạn | B bao gồm kết quả đã giải thích đủ. Phải đọc cùng số Uᵢ, Q, O và tình trạng nguồn. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-04 · Tỷ lệ trên tập đã xác định C

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-04 |
| 2. Tên | Tỷ lệ trên tập đã xác định C |
| 3. Định nghĩa nghiệp vụ | Phân tích so sánh. So tác động của việc thu hẹp mẫu trên tập I có outcome xác định. |
| 4. Mục tiêu | So tác động của việc thu hẹp mẫu |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | % |
| 7. Quần thể | I có outcome xác định |
| 8. Tử số | S+F |
| 9. Mẫu số | S+F+X |
| 10. Công thức | 100 × (S+F) / (S+F+X) |
| 11. Bao gồm | Chỉ so tác động khi loại thêm Uᵢ. X là kết quả xác định. Lưu công thức C trong lịch sử so sánh; không dùng làm mặc định. |
| 12. Loại trừ | Uᵢ, Q, O |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Đơn vị S/F/X trong I |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Tử và mẫu phải thuộc cùng phiên bản; mỗi S/F/X chỉ đếm một lần trong mẫu. |
| 20. Hiển thị / làm tròn | %; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/02 |
| 23. UAT liên quan | UAT-E 03–04,09–10, 40 |
| 24. Diễn giải / giới hạn | Khi nhiều đơn vị còn mở, C có thể tăng mà không có thêm đơn vị thành công. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-05 · Tỷ lệ đơn vị có ngoại lệ xác nhận

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-05 |
| 2. Tên | Tỷ lệ đơn vị có ngoại lệ xác nhận |
| 3. Định nghĩa nghiệp vụ | KPI chính. Đo đơn vị EXCEPTION trên tập I. |
| 4. Mục tiêu | Đo đơn vị EXCEPTION |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | % |
| 7. Quần thể | I |
| 8. Tử số | X |
| 9. Mẫu số | Nᵢ |
| 10. Công thức | 100 × X / Nᵢ |
| 11. Bao gồm | Chỉ X vào tử, kể cả khi một U có nhiều reason. Q/O ngoài Nᵢ. |
| 12. Loại trừ | Q, O; reason ngoài X không vào tử |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Scope và outcome X có basis xác nhận |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Mỗi đơn vị X đếm một lần dù có nhiều reason. |
| 20. Hiển thị / làm tròn | %; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 02/03 |
| 23. UAT liên quan | UAT-E 04–08,17–18,39–40, 49 |
| 24. Diễn giải / giới hạn | X/I phản ánh kết luận xác nhận ở đơn vị, không đo tần suất xuất hiện reason. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-06 · Tỷ lệ chưa kết luận và số chưa rõ phạm vi

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-06 |
| 2. Tên | Tỷ lệ chưa kết luận và số chưa rõ phạm vi |
| 3. Định nghĩa nghiệp vụ | Trong I: KPI chính. Toàn Ω: KPI bổ sung. Đo mức thiếu căn cứ trong mẫu trên tập I; Q báo riêng. |
| 4. Mục tiêu | Đo mức thiếu căn cứ trong mẫu |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | %, đơn vị |
| 7. Quần thể | I; Q báo riêng |
| 8. Tử số | Uᵢ cho I; Uᵢ+Uq cho Ω |
| 9. Mẫu số | Nᵢ và NΩ tương ứng |
| 10. Công thức | 100 × Uᵢ / Nᵢ; báo số Uᵢ và Uq. Overall Inconclusive Rate: (Uᵢ+Uq) / NΩ × 100 nếu nêu rõ toàn tập. |
| 11. Bao gồm | Báo số Uᵢ/Uq và ghi mẫu đúng cho từng tỷ lệ. O có trong NΩ. |
| 12. Loại trừ | Q/O ngoài mẫu I; giữ trong mẫu Ω |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Scope I/Q, outcome U, danh sách Ω |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Mỗi U thuộc đúng một trong Uᵢ/Uq; chọn đúng mẫu trước khi cộng. |
| 20. Hiển thị / làm tròn | %, đơn vị; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/02 |
| 23. UAT liên quan | UAT-E 01,06,08–11,40, 49 |
| 24. Diễn giải / giới hạn | Hai tỷ lệ giải đáp hai câu hỏi khác nhau do mẫu I và Ω khác nhau. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-07 · Phân bố lý do rà

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-07 |
| 2. Tên | Phân bố lý do rà |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ. Chỉ ra dấu hiệu cần truy chứng từ trên tập Tập X hoặc tập X∪Uᵢ∪Uq được ghi tên. |
| 4. Mục tiêu | Chỉ ra dấu hiệu cần truy chứng từ |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | đơn vị và vị trí |
| 7. Quần thể | Tập X hoặc tập X∪Uᵢ∪Uq được ghi tên |
| 8. Tử số | Không áp dụng cho ba số đếm |
| 9. Mẫu số | Không áp dụng cho số đếm |
| 10. Công thức | Với mã c: P(c)=số đơn vị có primary=c; A(c)=số đơn vị có c ở bất kỳ vai trò; V(c)=số vị trí phát sinh riêng của c trên từng đơn vị. |
| 11. Bao gồm | Confirmed Exceptions chỉ gồm X; Review Population gồm X, Uᵢ, Uq. Mỗi bảng ghi tên tập. Đối chiếu ΣP(c) cộng số đơn vị thiếu primary bằng quy mô tập. Giữ đơn vị thiếu primary, không tạo mã mới. Các A(c) chồng lấn; V(c) giữ cấp và vị trí riêng, loại dẫn chiếu lặp. Primary có thể khác basis. |
| 12. Loại trừ | O, S, F ngoài hai tập phân tích |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Outcome, basis, primary/additional, cấp phát sinh, vị trí và chứng từ |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Giữ duy nhất đơn vị theo mã cho A(c) và duy nhất vị trí phát sinh của mã cho V(c). |
| 20. Hiển thị / làm tròn | đơn vị và vị trí; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 03 |
| 23. UAT liên quan | UAT-E 05–06,16–18,39–40, 49 |
| 24. Diễn giải / giới hạn | Tổng A(c) có thể vượt số đơn vị. Primary là thứ tự hiển thị. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-08 · Tổng tiền nguồn và cơ sở thu

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-08 |
| 2. Tên | Tổng tiền nguồn và cơ sở thu |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ. Đối chiếu lượng tiền quan sát và lượng đủ căn cứ trên tập Ghi nhận của từng nguồn hoặc cặp hợp lệ tùy nhãn. |
| 4. Mục tiêu | Đối chiếu lượng tiền quan sát và lượng đủ căn cứ |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | VND, theo nguồn/cơ sở |
| 7. Quần thể | Ghi nhận của từng nguồn hoặc cặp hợp lệ tùy nhãn |
| 8. Tử số | Không áp dụng cho tổng tiền |
| 9. Mẫu số | Không áp dụng cho tổng tiền |
| 10. Công thức | Tổng riêng I, P, Gross và Actual Net theo từng nguồn/chiều/tiền tệ/cơ sở. Tổng quan sát đếm từng ghi nhận nguồn nhận diện được một lần; tổng nghiệp vụ chỉ cộng ghi nhận có tư cách đã xác minh. |
| 11. Bao gồm | Phân biệt tổng quan sát được theo ghi nhận gốc với tổng nghiệp vụ đủ căn cứ. Giữ mọi lần xuất. Cùng gốc nguyên vẹn đã chứng minh chỉ tính một lần. Cùng gốc đổi nội dung: giữ các bản, nếu chưa rõ hiệu lực thì để giá trị chưa xác định. Trùng thật chưa giải quyết trình riêng, chỉ dùng vào tổng quan sát có căn cứ. Không cộng Gross/Net hoặc tiền khác chiều, cơ sở, đơn vị, tiền tệ. |
| 12. Loại trừ | Phần tranh chấp/chưa xác minh ngoài tổng nghiệp vụ |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Ghi nhận gốc, tất cả lần xuất, giá trị và phiên bản, nguồn/chiều/cơ sở/tiền tệ |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Nhập lại nguyên vẹn chỉ tính một giá trị nguồn gốc sau xác minh. Không cộng hai bản đang tranh chấp. |
| 20. Hiển thị / làm tròn | VND, theo nguồn/cơ sở; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 04 |
| 23. UAT liên quan | UAT-E 12–14,21,26–28,38, 45–46,48 |
| 24. Diễn giải / giới hạn | Tổng quan sát có thể chứa ghi nhận thừa; chỉ công bố theo nhãn nguồn và cơ sở tương ứng. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-09 · Chênh tiền so trực tiếp

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-09 |
| 2. Tên | Chênh tiền so trực tiếp |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ. Phân biệt lệch ròng và quy mô lệch trên tập Cặp hợp lệ so được cùng cơ sở. |
| 4. Mục tiêu | Phân biệt lệch ròng và quy mô lệch |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | VND |
| 7. Quần thể | Cặp hợp lệ so được cùng cơ sở |
| 8. Tử số | Không áp dụng cho tổng có dấu và độ lớn |
| 9. Mẫu số | Không áp dụng cho tổng tiền |
| 10. Công thức | Tổng Δ = Σ(I−P); tổng d = Σabs(I−P). |
| 11. Bao gồm | Trên cặp thuộc I cùng cơ sở đã xác minh. Giá trị thiếu/lỗi loại khỏi tổng và ghi vào thiếu khi phép so áp dụng. Cặp đã biết khác tiền tệ/cần cầu nối, nhóm chưa ghép ở ngoài miền phép so trực tiếp. Tách thiếu căn cứ xác định cơ sở với đã xác nhận khác cơ sở. |
| 12. Loại trừ | Khác tiền tệ/cơ sở, thiếu tiền, chưa có cặp |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | DEC-002 liên kết, hai số tiền cùng cơ sở và chứng từ DEC-003 |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Mỗi cặp hợp lệ đóng góp một Δ và một độ lớn. Tách theo cơ sở tiền. |
| 20. Hiển thị / làm tròn | VND; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 04 |
| 23. UAT liên quan | UAT-E 19–21,26–28,38,40, 46–48 |
| 24. Diễn giải / giới hạn | Tổng có dấu bằng 0 vẫn có thể có các cặp lệch. Δ không đo thiệt hại. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-10 · Phí và điều chỉnh có chứng từ

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-10 |
| 2. Tên | Phí và điều chỉnh có chứng từ |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ. Tách khoản giải thích được trên tập Khoản cấp giao dịch đủ chứng từ theo DEC-004. |
| 4. Mục tiêu | Tách khoản giải thích được |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | VND |
| 7. Quần thể | Khoản cấp giao dịch đủ chứng từ theo DEC-004 |
| 8. Tử số | Không áp dụng cho tổng theo khoản |
| 9. Mẫu số | Không áp dụng cho tổng tiền |
| 10. Công thức | ΣFee và ΣSigned_adjustment riêng theo giao dịch, ý nghĩa, tiền tệ, chiều. Trong từng cặp: Expected_net = Gross − Fee + Signed_adjustment. |
| 11. Bao gồm | Đúng khoản và giao dịch, tiền tệ, đơn vị, chiều, chứng từ còn hiệu lực. Hai phiếu chỉ xác nhận cùng một khoản thì cộng một lần. Áp REV-B-05 để rút phần tranh chấp, giữ phần độc lập. Không suy phí từ chênh gross/net. |
| 12. Loại trừ | Khoản thiếu chứng từ, trùng lượt tính hoặc đang tranh chấp |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Định danh nghiệp vụ khoản, tiền tệ, chiều, giao dịch, mọi chứng từ và hiệu lực |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Một khoản nghiệp vụ đủ bằng chứng chỉ đóng góp một lần dù nhiều phiếu. |
| 20. Hiển thị / làm tròn | VND; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 04 |
| 23. UAT liên quan | UAT-E 21–25,40, 40–41,48 |
| 24. Diễn giải / giới hạn | Một khoản tranh chấp làm giảm độ phủ cho phí mà vẫn có thể xác nhận J riêng. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-11 · Residual và độ phủ cầu nối

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-11 |
| 2. Tên | Residual và độ phủ cầu nối |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ. Tách số dư có căn cứ khỏi phần chưa thể tính trên tập Cặp cần cầu nối gross/net hoặc điều chỉnh. |
| 4. Mục tiêu | Tách số dư có căn cứ khỏi phần chưa thể tính |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | VND, cặp |
| 7. Quần thể | Cặp cần cầu nối gross/net hoặc điều chỉnh |
| 8. Tử số | Không áp dụng cho tổng r và số cặp |
| 9. Mẫu số | Không áp dụng cho tổng tiền/số đếm |
| 10. Công thức | r=Expected_net−Actual_net; Σr, Σabs(r), số cặp tính được, số cặp chưa tính được. Tách FULLY_EXPLAINED, PARTIALLY_EXPLAINED, UNEXPLAINED và thiếu căn cứ theo B. |
| 11. Bao gồm | Chỉ cộng r đã xác nhận theo DEC-004/REV-B-05. Giữ phân loại FULLY_EXPLAINED, PARTIALLY_EXPLAINED, UNEXPLAINED, INSUFFICIENT_EVIDENCE theo BR-B-05. Khoản giải thích một phần phải có phiếu hợp lệ và đủ căn cứ riêng cho phần dư được báo. Không cộng residual giả định, Δ và residual thành thiệt hại. |
| 12. Loại trừ | Cặp trực tiếp ngoài miền; cặp cầu nối thiếu chứng từ ngoài tổng xác nhận |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | G,F,J,N, trạng thái chứng từ, nhóm giải thích BR-B-05 |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Không áp dụng cho phép đếm/tổng. Độ phủ đi kèm theo KPI-13. |
| 19. Tổng hợp / khử lặp | Mỗi cặp cầu nối đã xác nhận đóng góp một r và một độ lớn. |
| 20. Hiển thị / làm tròn | VND, cặp; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 04 |
| 23. UAT liên quan | UAT-E 21–25,27–28,38,40, 40–41,46 |
| 24. Diễn giải / giới hạn | Tổng r bằng 0 không xác nhận mọi cầu nối đã giải thích đủ. Đọc cùng Σabs(r), mức giải thích và số thiếu. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-12 · Độ phủ và phân bố Timing

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-12 |
| 2. Tên | Độ phủ và phân bố Timing |
| 3. Định nghĩa nghiệp vụ | Tổng hợp nghiệp vụ: ba số đếm chính thức; TB và max bổ sung. Xác định cặp cần rà thời gian trên tập L là toàn bộ cặp liên kết hợp lệ. |
| 4. Mục tiêu | Xác định cặp cần rà thời gian |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | cặp, giây |
| 7. Quần thể | L là cặp liên kết hợp lệ thuộc phạm vi KPI |
| 8. Tử số | ΣΔt và Σabs(Δt) cho hai bình quân; số đếm/max không dùng tử |
| 9. Mẫu số | H cho hai bình quân; max cần H>0 |
| 10. Công thức | Đếm cặp trong (abs(Δt)≤172800), ngoài (>172800), thiếu căn cứ. Δt=T_P−T_I. Bổ sung trên H cặp so được: ΣΔt/H, Σabs(Δt)/H và max abs(Δt). |
| 11. Bao gồm | Chỉ cặp hợp lệ thuộc phạm vi KPI. Đúng ±172800 giây vẫn trong. Cặp thiếu chứng cứ ở nhóm thiếu; đơn vị chưa ghép ở ngoài L. H=0: hai bình quân và max không thể tính. Giữ bộ đếm trong/ngoài/thiếu ngay cả khi H=0. |
| 12. Loại trừ | Ngoài I hoặc chưa có cặp; thiếu mốc ngoài H |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Cặp thuộc phạm vi, hai mốc cùng sự kiện, múi giờ, độ chính xác DEC-005 |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Mỗi cặp đủ chứng cứ cho một Δt và một d_t, dù qua ngày/tháng. |
| 20. Hiển thị / làm tròn | cặp, giây; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 05 |
| 23. UAT liên quan | UAT-E 29–32,38,40, 42,47 |
| 24. Diễn giải / giới hạn | TB có dấu có thể triệt tiêu. 48 giờ là ngưỡng đối soát trong Demo MVP. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

### KPI-13 · Độ phủ theo từng chỉ tiêu

| Trường | Đặc tả |
| --- | --- |
| 1. KPI ID | KPI-13 |
| 2. Tên | Độ phủ theo từng chỉ tiêu |
| 3. Định nghĩa nghiệp vụ | Chất lượng. Cho biết phần báo cáo có thể kiểm chứng trên tập Tập áp dụng của từng chỉ tiêu k. |
| 4. Mục tiêu | Cho biết phần báo cáo có thể kiểm chứng |
| 5. Người dùng | Nhân viên đối soát và chuyên viên rà ngoại lệ |
| 6. Đơn vị đo | số lượng, % |
| 7. Quần thể | Tập áp dụng của từng chỉ tiêu k |
| 8. Tử số | n_đủ |
| 9. Mẫu số | n_đủ+n_thiếu tại cùng cấp |
| 10. Công thức | Báo n_đủ, n_thiếu, n_không_áp_dụng và nguyên nhân. Trong tập áp dụng: coverage = 100 × n_đủ / (n_đủ+n_thiếu). |
| 11. Bao gồm | Đếm mỗi đối tượng thiếu đúng một lần cho cùng KPI; giữ mọi lý do, ngoài miền báo riêng. Cùng tỷ lệ chưa chứng minh cùng thành viên. |
| 12. Loại trừ | Ngoài miền không vào mẫu |
| 13. Kỳ báo cáo | Kỳ C theo điều kiện công bố chung |
| 14. Phiên bản / mốc chốt | Một phiên bản và một T theo điều kiện công bố chung |
| 15. Đầu vào nghiệp vụ | Miền áp dụng, tập đủ/thiếu/ngoài và lý do, vị trí nguồn cho từng chỉ số |
| 16. Điều kiện chất lượng | Đối chiếu thành viên và hiệu lực theo điều kiện công bố chung và điều kiện bao gồm của nhóm. |
| 17. Dữ kiện thiếu | Áp bảng hiển thị chung; công bố phần thiếu và phần đủ theo đúng miền. |
| 18. Mẫu số 0 | Mẫu rỗng: —, không thể tính. Luôn giữ số đếm và mẫu gốc. |
| 19. Tổng hợp / khử lặp | Phân rời đủ, thiếu, ngoài miền; nhiều lỗi của cùng đối tượng chỉ đếm một thiếu. |
| 20. Hiển thị / làm tròn | số lượng, %; số đếm nguyên, % hiển thị hai chữ số sau khi tính. Tiền và thời gian giữ độ chính xác nghiệp vụ. |
| 21. Nguồn / Decision | DEC-007, DEC-001–006/010; KH8 §7–8, Phase 1 MVP Scope §9–11/16. |
| 22. BR liên quan | BR-E 01/07 |
| 23. UAT liên quan | UAT-E 07–11,24–28,33,37–40, 41–49 |
| 24. Diễn giải / giới hạn | Hai tỷ lệ bằng nhau có thể ứng với hai tập thành viên khác nhau. |
| 25. Approval | APPROVED · Product Owner · 09/12/2026 · CHG-020 |

## Business Summary Specification

1. Nêu nguồn, tình trạng đầy đủ, phạm vi dữ liệu, kỳ C, ngày nghiệp vụ I/P, T và bản chốt hay bản cập nhật. Trình riêng đơn vị chưa phân kỳ và giới hạn hợp nhất phạm vi.
2. Công bố NΩ, Nᵢ, Q/O, phân bố năm outcome, cặp/nhóm/đơn lẻ và hai phép đối chiếu quần thể.
3. Trình ba KPI chính và hai KPI bổ sung cùng tử/mẫu, phần loại, chứng cứ và kiểm soát 100% trước làm tròn. Tỷ lệ C chỉ phục vụ phân tích so sánh.
4. Ghi rõ từng tập Confirmed Exceptions hoặc Review Population, P(c), A(c), V(c), số đơn vị thiếu primary, cấp/vị trí và outcome basis. Từ mỗi nhóm truy tới Exception List.
5. Trình tổng tiền quan sát và nghiệp vụ theo từng cơ sở, Δ, phí/J, residual cùng mức giải thích và độ phủ. Ghi số cặp Timing trong/ngoài/thiếu, H và các đại lượng bổ sung có căn cứ.
6. Nêu các tổng chỉ áp dụng cho một phần quần thể. Từ mỗi chỉ tiêu truy được danh sách thành viên, phép tính, Reconciliation Results, vị trí nguồn và phiên bản.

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

### Đầu vào dự kiến cho TASK-002F và câu hỏi còn mở

F nhận 26 BR A–E, yêu cầu nghiệp vụ và RTM, 16 mapping trạng thái, 21 reason, sáu DT ID, KPI Dictionary, đặc tả Summary, UAT A–E, Decision Log, bằng chứng nghiệm thu A–D và phê duyệt DEC-007. Mỗi số tổng cần truy về nguồn cung cấp, đơn vị/cấp phát sinh, khóa nghiệp vụ theo quy ước đã duyệt, ý nghĩa tiền/sự kiện, kỳ, mốc chốt, phiên bản, chứng từ còn hiệu lực và lý do từng thành viên được tính hoặc bị loại. Phải tái lập được điều kiện tính và điều kiện giữ mở. P2-AC-07, kiểm chứng tổng thể và bàn giao chính thức thuộc F.

| OPEN QUESTION · người quyết định | KPI / BR / UAT / đầu ra | Ảnh hưởng Phase 3 | Điều kiện giải quyết | Chặn HUMAN UAT E? |
|---|---|---|---|---|
| Cách hòa giải các phạm vi chưa chứng minh được quan hệ thành viên · BA xác minh, PO quyết định | 01–07/13, BR-E-01/06, E44, Results/Summary | Cần nguồn định danh nghiệp vụ, lịch sử và quan hệ giữa phạm vi | Có chứng cứ và phiên bản thống nhất trước khi công bố số hợp nhất; hiện báo riêng | Không |
| Tổng nguồn cần chọn bản hiệu lực hoặc tư cách khoản còn tranh chấp · chủ nguồn cung cấp chứng từ, PO duyệt quy ước bổ sung | 08–11/13, BR-E-04/07, E24/45/46, Summary/Traceability | Cần hiệu lực, nghĩa từng khoản và vị trí chứng từ | Có căn cứ độc lập; trong lúc chờ báo phần xác nhận và mọi phiên bản | Không |
| Xử lý đúng điểm giữa hai mức làm tròn nếu ảnh hưởng cách trình bày · PO | KPI tỷ lệ/13, BR-E-07, E37, Summary | Cần tử/mẫu gốc để tái hiện | PO xác nhận quy ước chi tiết khi phát sinh; các ca hiện hành không phụ thuộc quy ước này | Không |
| Kỳ kế toán hoặc chính sách hồi tố thực địa · PO và đơn vị nghiệp vụ | 01–13, BR-E-06, E30/34–36, Summary | Cần tách ngày nguồn, kỳ đánh giá và thời điểm chốt | Chỉ xác định nếu có phạm vi mới và quyết định riêng; demo dùng kỳ C | Không |

Giả định của UAT là các bộ nhỏ ghi rõ phạm vi và chứng từ giả lập của từng ca. Rủi ro trọng yếu là trộn hai phiên bản, đếm nhiều reason như nhiều đơn vị, dùng tổng tiền có chứng cứ một phần cho toàn kỳ, hoặc coi kỳ thiếu nguồn là rỗng.

## Lịch sử phân tích tại CHG-019

Tỷ lệ C=100×(S+F)/(S+F+X) loại Uᵢ, chỉ dùng so mẫu. Trên W, kết quả 85,71% so với B chính thức 75,00%. Hai phương án kỳ A theo ngày nội bộ và B theo ngày đối tác là lịch sử phân tích. Ví dụ qua tháng trong E30 có A=11/B=12; kỳ vận hành là C=12. Bảng kỳ vọng DRAFT còn nguyên trong [hồ sơ UAT](phase_2_business_uat.md). [BR và RTM](phase_2_business_rules.md) · [Quyết định PO](../project-management/decision_log.md#dec-007).
