# TASK-003F · Phiếu HUMAN UAT và bàn giao Phase 3

## 1. Bản bàn giao và thẩm quyền

**Bản trình ChatGPT Reviewer · 15/12/2026 · chờ review.** PO đã phê duyệt PLAN TASK-003F, năm walkthrough, hai vai trò và REV-003F-01–03 sau PLAN Review PASS WITH CONDITIONS. PO giao lập hồ sơ F, kiểm tài liệu và bàn giao Reviewer. Kết quả HUMAN UAT của F và các quyết định cấp phase còn chờ PO.

**F-AC hiện hành**

> F-AC — Reviewer có thể tái kiểm. PO có dữ kiện, hướng dẫn và phiếu để rà trong hai vai trò, ghi kết quả từng P3-AC và quyết định cấp task/cấp phase. Handoff nhận diện đúng bản nghiệm thu và điều kiện còn mở.

Baseline là main của Kiennn0212/PayRecon, HEAD và origin/main cục bộ cùng ở `0f61552efa0cb53e51a191e6d32b8428e77e4ce3`. Trạng thái tại CHG-028 là Phase 3 IN_PROGRESS, A–D DONE, E DONE WITH APPROVED EXCEPTION, F NOT_STARTED trong governance. Đã đóng 5/6 task (83,3%), 0/7 Phase AC accepted. PO cấp quyền soạn bản F này ngày 15/12/2026. Closure task, phase và quyền Git được quyết định tại các mốc riêng ở mục 7. [Checklist và F-AC](../project-management/phase_checklist.md) · [Trạng thái phase](../project-management/phase_status.md) · [CHG-001–028](../project-management/change_log.md)

## 2. Hướng dẫn PO thực hiện HUMAN UAT

1. **Nhân viên đối soát** đọc Reconciliation Results và Business Summary. **Chuyên viên rà ngoại lệ** đọc Exception List và lần ngược qua Source Traceability. PO thực hiện cả hai vai trò. Ở mỗi phiếu, ghi rõ role đã dùng, locator tự mở và lý do kết luận. Với P3-AC-01, BA/PO chỉ lần lượt bản xuất, gốc, ứng viên, đơn vị, khoản và báo cáo ngay trên các ca.
2. Mở [CSV nội bộ I](../data/sample/phase_3/internal_transactions.csv), [CSV đối tác P](../data/sample/phase_3/provider_settlements.csv) và [frozen pack DS-01](phase_3_synthetic_verification_pack.md). Xem CSV ở chế độ văn bản để giữ nguyên mã và khoảng trắng. Dòng 1 là header, I/2 và P/2 là dòng dữ liệu đầu của **từng** phía. Hai CSV là bản chuẩn SC-00. Với một view, mở §5 của pack, tìm đúng hàng SC để đọc danh sách dòng cha và literal thay đổi. Sau đó tìm các dòng ED theo hậu tố scenario và version để biết lời nào được giữ, rút, thay hoặc tranh chấp.
3. Trong pack, §2 xác định scope/C/T, §4 cho biết issuer và từng mục evidence, §6 chứa **expected frozen**. Mỗi lượt đọc dữ kiện trước, ghi nhận đường truy rồi đối chiếu cách diễn giải với §6. Dùng tìm kiếm theo đúng mã trong [Data Dictionary](phase_3_data_dictionary.md), [Field Mapping](phase_3_field_mapping.md), [DQ/Lineage](phase_3_data_quality_and_lineage.md) và [Traceability Matrix](phase_3_traceability_matrix.md). Không cần chạy công cụ hoặc tạo output.
4. **Cách kết luận.** Đạt bước rà tài liệu khi PO tự lần được cả hai chiều và giải thích điều kiện áp dụng. Ghi *chưa đạt* kèm điểm đứt và yêu cầu rework nếu dữ kiện, version, nhánh thiếu hoặc chỉ dẫn không đủ. Nếu chưa rà, giữ kết quả trống. Expected ở §6, checkpoint actual của E và nhận xét do PO ghi là ba nguồn chứng cứ riêng. Ghi phiếu vào biên bản riêng gắn SHA-256 bản đang rà. Quyền cập nhật tệp repository sau HUMAN UAT theo mục 7.

## 3. Năm phiếu walkthrough và hai kiểm tra bổ sung

### HU-01 · Đối soát trực tiếp S1

**Nhân viên đối soát.** Kiểm từ hai occurrence đến một unit và lần ngược về số tiền cùng cơ sở. DS-01/SC-00/v1, scope A-12, C tháng 12/2026, T = 2026-12-31T23:59:59+07:00.

1. Mở I/2 (I-0417) và P/5 (P-0151), đối chiếu reference nguyên văn `0012`. Ở §4, mở EV-012/hệ, EV-013/g.2 và l.2, EV-014/g.5 và l.5, EV-015/x.2 và EV-016/x.5. Phân biệt lời xác nhận hệ mã, danh tính gốc, sáu literal nguyên vẹn và sự kiện.
2. Đọc EV-020/m.2, EV-021/m.5 về gross; EV-030/s.2, EV-031/s.5 về status; EV-022/t.2, EV-023/t.5 về cùng sự kiện thanh toán, offset và precision. Theo BR-A-01, BR-B-01/02, DEC-002/003/006/010 và DQ-04/05, lần theo FM-A-28 → FLD-A-009, FM-D-06 → FLD-D-004 đến Reconciliation Results rồi về hai vị trí nguồn.
3. **Expected §6, dòng S1.** {CI2, CP5}, hai phía SUCCESS, gross 100000/100000 VND, Δ = 0, Δt = 0 giây. DT-D-06 → RECONCILED. S1 thuộc tử số của KPI-02. **PO xác nhận:** Bỏ phiếu H hoặc căn cứ sự kiện thì phép kết luận nào thiếu cơ sở? Đạt khi PO chỉ đúng membership, điều kiện so trực tiếp và raw của mỗi phía. Chưa đạt nếu chỉ dựa vào bằng tiền. OQ-F-11 và OQ-F-13 giới hạn H/L/X và nghĩa mốc của nguồn thật.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### HU-02 · Cầu nối gross/net của F1

**Nhân viên đối soát.** Rà khoản phí, điều chỉnh và residual của đúng giao dịch. DS-01/SC-00/v1, scope A-12, C tháng 12/2026, T = 2026-12-31T23:59:59+07:00.

1. Tìm I/3 và P/8 cho reference `5738`. Mở EV-020/m.3 và EV-021/m.8 để xác nhận chiều, VND, gross và actual net. EV-040/f.1 ghi IT-027 thuộc P/8; EV-042/j.1 xác nhận đã rà sổ điều chỉnh của giao dịch tại T.
2. Theo BR-B-04/05, DEC-004/010 và DQ-03/07: FM-B-07 → FLD-B-003 (phí), FM-B-08 → FLD-B-004 (điều chỉnh), FM-B-14 → FLD-B-010 (residual). Từ KPI-10/11 quay về đúng từng phiếu.
3. **Expected §6, dòng F1.** Gross 100000 − phí 1000 + J đã xác nhận 0 = net 99000 VND; residual 0, DT-D-05 → EXPLAINED. **PO xác nhận:** Ai xác nhận 1000 và J0, ở đâu, cho giao dịch nào? Đạt khi PO giải thích được dấu, hiệu lực và phân biệt J0 với chưa có phiếu J. Chưa đạt nếu suy phí từ hiệu hai số. Đây là mô hình demo của OQ-F-12.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### HU-03 · Hai lời xác nhận phí tranh chấp

**Chuyên viên rà ngoại lệ.** Tìm điều kiện giữ mở residual và ảnh hưởng đến Summary. DS-01/SC-08b/v1, scope A-12/SC-08b, C tháng 12/2026, T = 2026-12-31T23:59:59+07:00.

1. Tại §5 tìm SC-08b. I/2 của view lấy từ I/3 cha, P/2 lấy từ P/8 cha. View đổi tiền thành 500000 và 495000 VND. Xem các dòng ED cho 08b: rút P2.fee, thêm lời f.a (5000), tiếp nhận lời f.b (3000) tranh chấp cùng IT-027 tại T. Giữ J0. Không dùng giá trị phí cơ sở đã rút.
2. Theo BR-B-04/05, BR-D-03/04, DEC-004/010 và DQ-03.1/07.1. FM-B-14 → FLD-B-010 giữ điều kiện xác nhận residual. FM-D-09 → FLD-D-007 giữ mã theo unit × mã × snapshot. Rà Exception List và coverage của KPI-10/11/13.
3. **Expected §6, SC-08b/B26.** Hai giả thiết cho residual 0 hoặc 2000 VND. Chưa xác nhận residual. Khi các chiều khác sạch, DT-D-04 → INCONCLUSIVE với E_CONFLICT. **PO xác nhận:** Trường hợp nào còn được công bố và khoản nào phải hoãn? Đạt khi PO thấy đủ hai lời và không chọn một khoản đại diện. Chưa đạt nếu ghi phí đã chốt hay bỏ J0. OQ-F-08/12 còn mở; issuer trống ở checkpoint v3 thuộc giới hạn REV-003E-08.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### HU-04 · Hai lần nhận qua hai version

**Chuyên viên rà ngoại lệ.** So phân hoạch tại hai T và quay lại lịch sử. DS-01/SC-05, scope A-12/SC-05, C tháng 12/2026. V1 tại 2026-12-29T23:59:59+07:00, v2 tại 2026-12-31T23:59:59+07:00.

1. Mở hàng SC-05 ở §5. I/2 của view lấy từ I/2 cha. P/2 và P/3 của view đều lấy từ P/5 cha. ED 05 ở v1 rút các mục g, l, x của hai lượt nhận; v2 có ba lời xác nhận riêng về danh tính, nguyên vẹn và sự kiện. P/7 trong lời v2 là **vị trí trong sổ gốc của chủ P**. Đọc nguyên văn rồi tra lại từng vị trí P/2, P/3 của view.
2. Theo BR-A-03/05, DEC-006/010/007, DQ-04/10, FM-A-26 → FLD-A-007 (Candidate), FM-A-28 → FLD-A-009 (Unit), FM-E-07 → FLD-KPI-003. Đọc đồng thời §6 dòng SC-05 và sổ ED theo version.
3. **Expected F19/D60.** V1 có ba Candidate, một nhóm U/M_MULTI, DT-D-04, Successful Rate B = 0/1. V2 giữ hai occurrence P trong một Candidate P, cặp S theo DT-D-06, B = 1/1. **PO xác nhận:** Chứng từ nào chỉ có từ v2; trở về v1 còn thấy ba Candidate không? Đạt khi phân biệt được occurrence, gốc, Candidate, Unit và phiên bản. Chưa đạt nếu hồi tố L/X hoặc mất một occurrence. REV-003E-07 còn mở đối với nội dung g trong actual. OQ-F-11/13 yêu cầu xác minh riêng chứng cứ và mốc thực địa.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### HU-05 · Từ Business Summary W về thành viên và khoản

**Cả hai vai trò.** Nhân viên đọc KPI và mẫu số; chuyên viên lần ngược ngoại lệ và phần thiếu. DS-01/SC-00/v1, scope A-12, C tháng 12/2026, T = 2026-12-31T23:59:59+07:00.

1. Kiểm EV-010/nhận và EV-011/nhận, raw I/2–10 và P/2–10. Tại §6 mở lần lượt các bảng Results, Exception List, Source Traceability và Business Summary. Tìm S1–S4, F1/F2, X1, U1, Q1, O1. Với Q1 và O1 tra EV-070/tiếp và EV-071/kê; với khoản thiếu của U1 tra EV-081/r.1 ở I/6, P/4.
2. Theo BR-E-01/02/06/07, DEC-007/010, DQ-09/10/11. Đọc DT-D-01–06 theo basis từng unit, FM-E-07 → FLD-KPI-003 và FM-E-17 → FLD-KPI-013. FLD-E-003/004 dẫn contribution/điều kiện công bố. Chọn KPI-03, KPI-05, KPI-06 và KPI-11, sau đó tra chỉ mục đủ 13 nhóm ở mục 5.
3. **Expected §6, W.** Ω = 10, trong phạm vi 8, Q = 1, O = 1. Successful Rate B = (4 S + 2 F)/8 = 6/8 = 75%. Exception Rate = 1/8, Inconclusive Rate trong phạm vi = 1/8. Residual ở phần đủ là 0 VND cho F1/F2; coverage KPI-11 là 2/3 cặp, còn U1. **PO xác nhận:** Sáu thành viên của tử số là ai? Vì sao có ba unit cần rà nhưng chỉ X1 là ngoại lệ xác nhận? Đạt khi PO truy được unit, khoản và vị trí tới raw trong cùng T/version. Chưa đạt nếu cộng Q/O vào mẫu 8 hoặc biến khoản thiếu thành 0. W là expected frozen; kết quả walkthrough không cung cấp independent actual cho P3-AC-05.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### Kiểm bổ sung A · DQ và bảo toàn raw (P3-AC-03)

Chuyên viên mở §5–6 của [frozen pack](phase_3_synthetic_verification_pack.md), tìm từng ID dưới đây, đối chiếu với DQ-02 và DQ-11 trong [quy tắc DQ](phase_3_data_quality_and_lineage.md). Dùng scope A-12 của từng view, C tháng 12/2026, v1 tại T của manifest. Rà mô tả và locator trên tài liệu. Với stimulus hậu khóa, chỉ đọc lỗi giả định và cách phát hiện.

| View | Việc PO kiểm trong hồ sơ | Điều kiện xử lý và giới hạn |
|---|---|---|
| SC-18a, SC-18b | Header I thiếu currency; ở 18b còn lặp amount. Tra thao tác byte tại dòng header. | Giữ byte gốc, chỉ rõ cột/bản bị chặn diễn giải. |
| SC-18c, SC-18d | I/2 lần lượt có 5 và 7 ô thay vì 6. | Giữ locator của dòng lỗi, hoãn phép so cần các trường vi phạm. |
| SC-18e | Quote chưa đóng từ dòng vật lý 2 của I tới EOF, vùng byte [68,123). | Giữ cả vùng, số occurrence trong vùng chưa xác định. |
| SC-19a | I/2 có phiếu hold, chưa được ký phân bổ. Sổ raw có R={I/2,P/2}, G={P/2}, U={I/2}. P/2 → CP2 → UP. | Kiểm G∩U rỗng và G∪U=R. Ghi owner chủ I, điểm chờ phân bổ. Ω quan sát chỉ có UP. Coverage kiểm kê 2/2 không cấp căn cứ công bố số toàn kỳ. |
| SC-19b, SC-19c | 19b dùng ví dụ mất locator P/3 và lặp P/2. 19c có P/2 ở cả G và U cùng vùng P dòng 4 đến EOF [172,175) bị bỏ trên bản sao output giả định. | Rà số lần xuất hiện, giao, hợp và vùng lỗi; tổng dòng bằng nhau vẫn có thể thiếu nguồn. Giữ phần thiếu/chưa tách trong sổ. Hai stimulus chưa được thực thi lên business actual đã khóa. |

**PO xác nhận:** Có phát hiện được lỗi, tìm lại raw/vùng byte, thấy owner hoặc nhánh chưa xử lý và giới hạn công bố không? Ghi view và locator cần bổ sung nếu chưa đủ.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

### Kiểm bổ sung B · Publication và điểm chặn (P3-AC-06)

Nhân viên đối soát và chuyên viên cùng mở §5–6, các dòng SC-16a/b/c và SC-17a/b. Đối chiếu OQ-F-07/08/09 với sổ ở mục 6 và điều kiện công bố của [KPI Dictionary](phase_2_kpi_dictionary.md).

| View | Dữ kiện PO cần tìm | Expected frozen và điểm chặn |
|---|---|---|
| SC-16a | Scope a/b cùng kỳ và version. BA xác minh giao qua I/3,P/3 của view, tương ứng I/4,P/3 cha. | Đủ bằng chứng để hợp {S1,X1,U1} và giữ B=1/3, mỗi thành viên một lần. |
| SC-16b | Cùng kiểu khai báo nhưng đã rút xác nhận của BA về phần giao. | Giữ hai báo cáo riêng. OQ-F-07 chặn B hợp nhất. |
| SC-16c | Chỉ b có cập nhật ở t1, P/3 thay failed thành settled. Hai bản chưa hòa giải. | Cùng ID thành viên vẫn giữ báo cáo riêng theo version. Rà điều kiện scope và bản có hiệu lực của OQ-F-07/08. |
| SC-17a | S/X/U mỗi lớp 1/3. | Tổng phân số bằng 1. Ba giá trị 33,33% hiển thị cộng 99,99%; giữ nguyên tử/mẫu. |
| SC-17b | Fixture presentation đưa vào tử 1 và mẫu 32, không có bản xuất nguồn của view. | Giữ 1/32 = 3,125%; hoãn giá trị hiển thị ở midpoint theo OQ-F-09. Không giả lập giao dịch để giải thích tỷ lệ này. |

**PO xác nhận:** Khi nào đủ căn cứ hợp hai scope, khi nào phải giữ riêng, và đại lượng nào còn được báo khi điểm giữa chưa có quyết định? Ghi nhận thêm căn cứ H/L/X ở HU-01/04, M/F/J ở HU-02/03, sự kiện/zone/precision ở HU-01 để rà OQ-F-11/12/13.

| Kết quả PO | Người rà / vai trò | Ngày | Locator đã mở / nhận xét | Yêu cầu rework |
|---|---|---|---|---|
| | | | | |

## 4. Phase Acceptance Matrix

Bảy tiêu chí dưới đây chép từ checklist tại CHG-028. Cột đánh giá mô tả bằng chứng hiện tại. PO ghi quyết định theo từng dòng và dẫn biên bản, ngày, điều kiện carry-forward. Trạng thái ban đầu là **0/7 Phase AC accepted**.

| ID | Nguyên văn tiêu chí | Bằng chứng và phần có căn cứ | Đánh giá đề xuất, phần còn thiếu và carry-forward | Quyết định PO / ngày / biên bản |
|---|---|---|---|---|
| P3-AC-01 | Hai vai trò dùng được hai hợp đồng nguồn để kiểm bốn đầu ra. BA phân biệt grain của lần xuất, gốc, ứng viên, đơn vị, khoản và báo cáo. | Hai hợp đồng và grain của A. HU-01/02/04/05 cho đường đi hai chiều trên bốn đầu ra. | PARTIAL. Cần hai vai trò thực hiện, BA chỉ rõ grain và điểm chuyển grain. Quy tắc demo chỉ áp dụng cho hai nguồn đã đặc tả. | |
| P3-AC-02 | Đủ 18 BDR. Mọi trường nguồn/đích có định nghĩa, điều kiện sử dụng và đường truy. Mọi derived field có quy tắc được duyệt hoặc nhánh giữ mở. | 18 BDR, 86 cặp field/mapping và 410 cạnh ở B/E. HU-01 tra literal, HU-02 tra ngược residual. | Đủ phần tài liệu. PO xác nhận điều kiện dùng, quy tắc suy dẫn và nhánh giữ mở khi thiếu phiếu. Schema nguồn thật còn chờ chủ nguồn. | |
| P3-AC-03 | Đủ 11 DQ có ca đạt/lỗi. Bảo toàn mã nguyên văn, VND chính xác, ngữ nghĩa thời gian, lần xuất, chứng từ và phiên bản. | 11 DQ/16 phép kiểm con có fixture đạt/lỗi ở C/D. HU-01, HU-04 và kiểm bổ sung A rà literal, VND, mốc, version và biên raw. | PARTIAL. Chờ PO xác nhận cách dùng nhánh lỗi. Chưa xác minh DQ thực thi đầy đủ trên 59 snapshot. | |
| P3-AC-04 | Đủ 20 REQ, 26 BR và 79 cặp BR–BDR đúng loại ở hai chiều. Từ DQ/DT/KPI/UAT lần được tới field, scenario và đầu ra tương ứng. | Ma trận E §1–7 có 20 REQ, 26 BR, 79 tuple đúng loại ở hai chiều. Tra ví dụ đường G, UAT, field, fixture và đầu ra. | Đủ phần truy vết tài liệu. Reviewer và PO rà đường qua RTM khi thiếu fixture đích danh; 154/206 UAT thuộc nhóm này. | |
| P3-AC-05 | Cùng một bộ raw/evidence tại một scope, kỳ, T và version tái lập đủ bốn đầu ra và 13 nhóm KPI. Actual khớp expected theo thành viên, khoản, vị trí, giá trị, coverage và trạng thái công bố. | W có bốn đầu ra và 13 KPI expected. HU-05 cho phép lần từ tỷ lệ tới member và evidence. | NOT_VERIFIED. CHG-028 chấp nhận ngoại lệ cấp task E. Independent actual chưa hoàn tất, so expected/actual NOT_PERFORMED; chuyển nguyên rủi ro vào quyết định phase. | |
| P3-AC-06 | Đủ 13 OQ với owner, điều kiện và phần chặn cụ thể. Ca OQ-F-07–09 thể hiện đúng điều kiện chặn công bố. Ca OQ-F-11–13 dùng chứng từ/mô hình demo đã duyệt. | Mục 6 ghi 13 OQ, owner và điểm chặn. Kiểm bổ sung B rà 07–09; HU-01–04 rà H/L/X, M/F/J và mốc demo cho 11–13. | Đủ hồ sơ điều kiện. Chờ PO xác nhận việc giữ riêng scope/version, chặn midpoint và giới hạn chứng từ demo. Hành vi công bố của actual còn thiếu bằng chứng. | |
| P3-AC-07 | PO tự rà một cặp trực tiếp, một cầu nối, một ca thiếu/tranh chấp, một thay đổi phiên bản và một Summary. Có kết quả từng AC, quyết định nghiệm thu task và quyết định đóng phase riêng. | Có phiếu HU-01–05, ma trận và các phần quyết định riêng ở mục 7. | PENDING. PO chưa ghi kết quả walkthrough và các quyết định. Nếu F đã đóng mà quyết định phase chưa diễn ra, phần quyết định phase tiếp tục PENDING. | |

**Gate của P3-AC-07 (REV-003F-01).** Khi đã rà năm phiếu nhưng chưa có quyết định đóng Phase 3, ghi phần walkthrough đã thực hiện theo biên bản, phần quyết định phase **PENDING**. PO có thể nghiệm thu F-AC và đóng task F trong khi phần này còn PENDING. Ở Final Review, trình riêng phần việc còn chờ của P3-AC-07 cho PO quyết định về phase. Chỉ ghi kết quả cuối của AC sau khi đã có cả quyết định task, quyết định phase và bằng chứng từng phần. P3-AC-07 được hoàn tất hồ sơ theo quyết định đó, không phải điều kiện tiên quyết buộc PO chấp nhận AC trước khi ra quyết định phase.

## 5. Chỉ mục bàn giao cho Phase 4

Phạm vi là Demo MVP A theo KH8. **Đặc tả đã duyệt** dùng đúng scope và decision nêu trong hồ sơ. **Giả định demo** nhận diện bằng dataset, scenario, phiếu và version. **Dữ kiện thực địa chưa xác minh** có owner ở sổ OQ. **Điểm chặn** phải đi cùng dữ kiện khi người nhận sử dụng, đặc biệt với membership, khoản và công bố toàn kỳ. Nguồn thật, Pilot ĐH16 và lựa chọn giải pháp thuộc phạm vi khác.

| Hạng mục / trạng thái kế thừa | Hồ sơ và cách người nhận tái kiểm |
|---|---|
| 003A DONE · A-AC ACCEPTED | [Source Specification](phase_3_source_specification.md) §2–5. Hai hợp đồng I/P, owner, 6 header, grain, version và cardinality có điều kiện. Tra Source Export, Raw Occurrence, Source Original, Candidate, Reconciliation Unit, Supporting Evidence, Fee / Adjustment Item, Assessment Snapshot, Outcome và Basis, Reason, Reason Occurrence, Reporting Scope, Business Summary, KPI Contribution (14 nhóm). Một lần xuất còn giữ được khi chưa chứng minh gốc. |
| 003B DONE · B-AC ACCEPTED | [Data Dictionary](phase_3_data_dictionary.md) và [Field Mapping](phase_3_field_mapping.md) §2–6. 86 Field ID, 86 Mapping ID và 410 cạnh input → mapping. Bắt đầu từ header/evidence để đi xuôi hoặc từ target về input, grain, điều kiện thiếu/sai. |
| 003C DONE · C-AC ACCEPTED | [Data Quality & Lineage](phase_3_data_quality_and_lineage.md) §2–8. 11 DQ, 16 phép kiểm con. Đọc ca đạt/lỗi, ledger occurrence, lineage, version và nhánh hoãn publication. 47 lượt kiểm của C thuộc lịch sử tài liệu. |
| 003D DONE & FROZEN · D-AC ACCEPTED | Hai CSV ở mục 2, [verification pack](phase_3_synthetic_verification_pack.md) §2–7. 18 occurrence và 21 Evidence ID cơ sở; SC-00/v1 và 54 biến thể/58 snapshot biến thể; 17 lượt AI Verification lịch sử. Không cộng các scope hoặc version khác nhau. |
| 003E DONE WITH APPROVED EXCEPTION · E-AC PARTIAL | [Traceability Matrix](phase_3_traceability_matrix.md) §1–7 và [Validation Report](phase_3_validation_report.md) §1–6. Đối chiếu 20 REQ, 26 BR, 18 BDR và 79 tuple ở cả hai chiều (77 T, 2 G). Hai cạnh G là BR-E-02 → BDR-17 và BR-E-07 → BDR-13. 206/206 UAT ID lịch sử có đường tài liệu, 52/206 có và 154/206 không có fixture dẫn chiếu trực tiếp. 206 lượt AI paper verification của Phase 2 giữ phạm vi trên giấy. |
| Decision, status và Reason | [Business Rules](phase_2_business_rules.md), [BR–BDR và giới hạn dữ liệu](phase_2_business_to_data_handoff.md), [Decision Table](phase_2_decision_table.md). Tra 16 MAP-D và 21 Reason Code, giữ grain unit × mã × vị trí trong snapshot. Có 6 DT ID, thứ tự 7 bước là 02 → 01 (scope) → 03 → 01 (fallback) → 04 → 05 → 06. DEC-001–007 và DEC-010 APPROVED. DEC-008/009 PROPOSED. [Decision Log](../project-management/decision_log.md) |
| Bốn đầu ra và 13 KPI | Reconciliation Results giữ membership, outcome và basis; Exception List giữ primary/additional cùng vị trí; Source Traceability nối từng kết quả về raw và phiếu; Business Summary giữ contribution, quần thể, mẫu số, version và coverage. Tìm từng KPI-01–13 tại [KPI Dictionary](phase_2_kpi_dictionary.md), chỉ mục FM tại ma trận E §4, expected W tại pack §6. |

## 6. Ngoại lệ, 13 OQ và custody

**CHG-028.** Actual v1–v3 đều PARTIAL DELIVERY. 59/59 snapshot có raw projection checkpoint, 0/59 snapshot hoàn thành kiểm chứng nghiệp vụ toàn trình. 003E.3 expected/actual: NOT_PERFORMED. E-AC: PARTIAL. P3-AC-05: NOT_VERIFIED. REV-003E-11/12 SATISFIED. GATE 1 của Codex CLI + MXC bị chặn. PO duyệt GATE 1 riêng cho Temporary Chat Unpersonalized với mức độc lập có giới hạn, rồi dừng kiểm chứng sau actual v3. Các checkpoint chỉ chứng minh phần việc mà manifest ghi nhận.

### Finding chuyển tiếp cho người nhận

Bốn finding dưới đây giữ OPEN. PO giữ custody và quyền mở lại; người trực tiếp khắc phục chưa được phân công. Vai trò chuyên môn ghi dưới đây là đầu mối cần huy động nếu PO cấp lại phạm vi. Xem locator đầy đủ và rủi ro tại [Validation Report §4](phase_3_validation_report.md).

| Finding | Bằng chứng, tác động tới Phase 4 | Điều kiện mở lại / người cần tham gia |
|---|---|---|
| REV-003E-07 · OPEN | 171 record g trong checkpoint v3 lấy nhầm lời l khi các mục cùng EV ID bị ghi đè. Có thể quy sai gốc/Candidate dù byte nguyên vẹn. | Chủ nguồn và executor đối chiếu EV ID, item, dòng, snapshot cho cả 171 record và các liên kết phụ thuộc. Reviewer kiểm riêng danh tính và nguyên vẹn. |
| REV-003E-08 · OPEN | 22 ADD + 61 REPLACE + 5 CONFLICT có issuer_literal trống (88 record). Có thể gán sai thẩm quyền cho lời thay đổi/tranh chấp. | Chủ phiếu xác nhận issuer, scope và hiệu lực từng mục. Executor và Reviewer kiểm đủ 88 record; giữ mở mọi kết luận thiếu căn cứ. |
| REV-003E-09 · OPEN | Receipt I của SC-01a/v1 còn ghi scope A-12 và 9 lần ghi, trong khi view có scope riêng và 1 dòng dữ liệu. Số receipt ảnh hưởng chưa chốt; coverage/publication có thể sai. | Chủ nguồn và custodian rà mọi receipt theo phía, scope/C/T/version, digest, số dòng; tách header-only, vắng bản, vùng lỗi và bốn biến thể có v2. |
| REV-003E-10 · OPEN | coverage.json v3 ghi nghiệp vụ NOT_RUN trên 59 snapshot; v2 có kết quả sơ bộ của SC-00. Membership, khoản, vị trí, bốn đầu ra, 13 KPI và công bố còn chưa xác minh toàn trình. | PO cấp phương pháp và quyền riêng; executor hoàn tất business actual và khóa digest trước khi custodian mở oracle. Reviewer đối chiếu theo cùng scope/C/T/version, thành phần trước tổng. |

### Sổ OQ còn mở

Giữ quyết định, owner và điều kiện chặn từ CHG-022 đến CHG-028. PO ghi nhận điều kiện ảnh hưởng tới lựa chọn ở Phase 4. Việc dùng hội đủ chứng từ trong một ca demo chỉ áp dụng cho ca đó.

| ID | Trạng thái | Vấn đề | Owner và điều kiện giải quyết | Giới hạn / phần chặn |
|---|---|---|---|---|
| OQ-F-01 | OPEN | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. |
| OQ-F-02 | OPEN | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. |
| OQ-F-03 | OPEN | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. |
| OQ-F-04 | OPEN | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. |
| OQ-F-05 | OPEN | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. |
| OQ-F-06 | OPEN | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. |
| OQ-F-07 | OPEN | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. |
| OQ-F-08 | OPEN | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. |
| OQ-F-09 | OPEN | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. |
| OQ-F-10 | OPEN | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. |
| OQ-F-11 | OPEN | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. |
| OQ-F-12 | OPEN | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. |
| OQ-F-13 | OPEN | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. |

### Danh mục cho bộ handover tích lũy

**Trong repository.** Dùng các đường dẫn ở mục 1–5, bốn hồ sơ governance, [hướng dẫn dự án](../AGENTS.md), [Business UAT Phase 2](phase_2_business_uat.md) và [hồ sơ validation Phase 2](phase_2_validation_report.md). Danh mục A–E có 9 file ở working tree; nhận diện bằng hash trong Validation Report §1 và checklist CHG-028. Danh mục đưa thêm F theo đúng bản được PO nghiệm thu sau này. HEAD riêng lẻ chưa nhận diện được các file untracked.

**Freeze CHG-027.** Bộ 11 digest chính thức nằm tại [checklist CHG-027](../project-management/phase_checklist.md) và [Validation Report §1](phase_3_validation_report.md). Đối chiếu hai CSV I/P, toàn văn pack, các body MANIFEST, RAW, EVIDENCE, SCENARIOS, chuỗi clean, chuỗi delivery, body ORACLE và chỉ mục raw scenario. Giữ LF cuối body, thứ tự ghép và trạng thái nguồn vắng như quy định §7 của pack. Digest delivery frozen là `118ea8c19475c59a916368cfecb986d2c0e6afe82adcfe10d54115928a3ab060`.

**Ngoài repository — PO chịu trách nhiệm lưu custody.** Bảng dưới là danh mục ZIP đã có. Tên thư mục con và hash manifest chi tiết có ở Validation Report §2. PO lưu bản bền vững, quyền đọc, byte length, digest, predecessor và biên nhận. Clean v1 và v2 mỗi bản có năm hồ sơ riêng ở custodian_records: rule_extraction_register.md, expected_scope_register.md, actual_lock_protocol.md, isolation_check_report.md, preparation_verification.md. Giữ biên bản Reviewer, finding gốc, chỉ dẫn PO, phiếu HUMAN UAT và các quyết định có ngày, người ký, phạm vi. Ghi “chờ nhận” nếu thiếu bản gốc. Actual Lock Protocol mô tả cách khóa; chưa có biên nhận khóa đủ business actual.

| Artifact / locator ngoài repository | SHA-256 ZIP |
|---|---|
| Thư mục tạm của PO · PayRecon-E-Staging-cmszx218/clean_delivery.zip | `5682e38c6f4805881dc86d7040ff11b0cca6c92f3ed29e725b19795f1ad753be` |
| Thư mục tạm của PO · PayRecon-E-003E1-v2-ir4ead1s/clean_delivery_v2.zip | `0974c15f9997717635de0ace661634d0cf053e03f1b6b3e239fe737ba3fe29ac` |
| Downloads của PO · actual_delivery_v1.zip | `474ccf691fd39620a9dbf97bc8a37adab60551b9523e1b0889d976545cdcd6c5` |
| Downloads của PO · actual_delivery_v2.zip | `d6a13cc99b84abdf7e9eebad9282306844f71dee19c52d770582a066f8b5aa83` |
| Downloads của PO · actual_delivery_v3.zip | `271de50d802985a8878f741f661d9f62ca3b58a44723c37756b80e84a58985aa` |

PO giữ oracle và hồ sơ custodian riêng khi chuyển giao theo quyền đọc. Chỉ cập nhật handover ZIP sau khi xác minh closure và được cấp quyền ở checkpoint 14.

## 7. Hồ sơ quyết định, phiên bản và quyền cập nhật

**REV-003F-03.** Nhận diện bản bằng tên file, loại bản, ngày phát hành, SHA-256 của toàn bộ byte và quyết định liên quan. Digest của chính F được công bố ngoài tệp trong biên bản bàn giao để có thể tái kiểm byte. Ba mốc sau có danh tính riêng kể cả khi PO chấp nhận nguyên byte bản trình.

| Mốc | Ai xác nhận và giữ chứng từ | Điều kiện cập nhật |
|---|---|---|
| F · bản trình Reviewer (lần 1) | Codex giao digest ở báo cáo implementation; Reviewer ghi digest thực đọc, kết quả và finding ở biên bản riêng. | Rework chỉ sau khi PO cấp phạm vi, giữ digest tiền nhiệm và ghi delta. |
| F · bản PO nghiệm thu | PO ký kết quả HUMAN UAT, quyết định F-AC, chỉ rõ SHA-256 bản chấp nhận. PO giữ bản byte bất biến và biên bản/sổ quyết định ngoài tệp. | Nếu cần đưa kết quả vào tài liệu sau HUMAN UAT, PO cấp quyền riêng cho bản kế tiếp, ghi hash trước/sau và quyết định áp dụng. |
| F · bản cập nhật quyết định cuối Phase 3 | Sau Final Review, PO quyết định phase, các ngoại lệ, kết quả cuối của AC và quyền cập nhật; custodian đối chiếu predecessor với bản PO đã nhận. | Giữ bản nghiệm thu cũ. Chỉ xuất bản version mới hoặc phụ lục theo đúng quyền PO cấp, ghi thay đổi, ngày, SHA-256 và biên nhận. |

### Trình tự và điểm dừng

| # | Checkpoint | Chứng từ hoặc điều kiện chuyển bước |
|---|---|---|
| 1 | PLAN Review | ChatGPT Reviewer đã ghi PASS WITH CONDITIONS cho PLAN. |
| 2 | PO phê duyệt PLAN và cấp implementation | Chỉ dẫn 15/12/2026 duyệt PLAN và REV-003F-01–03. |
| 3 | Tạo deliverable F | Duy nhất tệp này, bản trình review. |
| 4 | AI Verification | Báo cáo V01–V14 cấp tài liệu và hash bản giao. |
| 5 | ChatGPT Reviewer | Reviewer tái kiểm đúng bản và ghi kết luận riêng. |
| 6 | HUMAN UAT của PO | PO ghi năm phiếu và hai nhóm rà bổ sung, gắn người, ngày, locator, digest và rework. |
| 7 | Quyết định từng Phase AC | Ghi theo từng dòng mục 4. Phần P3-AC-07 cần quyết định phase giữ PENDING tới bước 11. |
| 8 | Nghiệm thu TASK-003F | PO quyết định riêng F-AC, phạm vi và SHA-256 bản nhận. |
| 9 | Governance closure TASK-003F | Chỉ cập nhật theo chỉ dẫn closure riêng của PO. |
| 10 | Final Review Phase 3 | Reviewer rà A–F, evidence, từng AC và ngoại lệ còn mở. |
| 11 | PO quyết định Phase 3 | PO ghi đóng, đóng với ngoại lệ hoặc giữ mở; dẫn quyết định task và hoàn tất phần tương ứng của P3-AC-07 khi đủ chứng từ. |
| 12 | Governance closure Phase 3 | Ghi đúng quyết định bước 11, lịch sử và trạng thái cuối theo quyền riêng. |
| 13 | Quyền Git | PO cấp riêng quyền commit và/hoặc push. |
| 14 | Handover ZIP | Theo quyền PO, xác minh closure, nhận diện đúng version, đối chiếu manifest rồi mới đóng gói. |

### Phiếu quyết định để ghi trong biên bản gắn với bản đang rà

| Nội dung cần ghi | Người quyết định | Ngày | Kết quả / phạm vi / ngoại lệ | Digest bản được rà và tham chiếu quyết định |
|---|---|---|---|---|
| ChatGPT Review bản F | | | | |
| HUMAN UAT của PO | | | | |
| PO nghiệm thu F-AC và TASK-003F | | | | |
| Final Review Phase 3 | | | | |
| PO quyết định đóng hoặc giữ mở Phase 3 | | | | |

Tại bản trình này, trạng thái hồ sơ là chờ ChatGPT Reviewer. Kết quả HUMAN UAT, nghiệm thu F-AC và quyết định đóng Phase 3 được ghi bởi đúng người có thẩm quyền tại checkpoint tương ứng.
