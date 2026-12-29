# PayRecon · TASK-004A — Kiến trúc giải pháp và công nghệ

## 1. Document Control

**TASK-004A · Phase 4 — Solution Design · A.3 v1.0 · 15/12/2026.** AI Software Engineer (Codex) lập bản trình ChatGPT Deliverable Review và Product Owner. Governance CHG-032, Git baseline `868a0443b3ae15a3775588964853f075aa949a5a`. Đây là phiên bản để rà thiết kế. Reviewer chưa đánh giá A.3, PO chưa HUMAN UAT, nghiệm thu hoặc đóng task.

| Mốc | Căn cứ và quyền |
|---|---|
| A.1 · 15/12/2026 | Architecture & Options Proposal §§1–28 và Targeted Revision §§1–10 trong hội thoại PayRecon. Final Review PASS, PO công nhận REV-004A-A1-01/02/03 SATISFIED. Các hợp đồng nhập, Scope Unit và rerun đã hợp nhất bên dưới. |
| A.2 · 15/12/2026 | Hai phiếu quyết định riêng. PO duyệt R1 và S2 theo [DEC-008](../project-management/decision_log.md#dec-008) và [DEC-009](../project-management/decision_log.md#dec-009). [CHG-032](../project-management/change_log.md) ghi quyền ghi sổ. Decision Recording Review PASS dựa trên báo cáo, PO chấp nhận giới hạn đó. |
| A.3 · 15/12/2026 | Chỉ dẫn «PO AUTHORIZATION — TASK-004A / A.3 ARCHITECTURE FINALIZATION ONLY» §§1–5,26–32 cấp quyền tạo tài liệu này và kiểm trên tài liệu. Final Revised PLAN Phase 4 §9A và Final TASK-004A PLAN §§16–19 cùng bản sửa DEC-005 là căn cứ cấu trúc, AC và UAT. |

APPROVED áp dụng cho các DEC và BR đã được PO duyệt. OPEN chỉ finding/OQ chưa giải quyết. PROPOSED hoặc DEFERRED chỉ chi tiết chưa chốt. NOT_VERIFIED chỉ thiếu bằng chứng ở cấp được nêu.

## 2. Purpose & Scope

Theo DEC-001, Demo MVP A theo KH8 hỗ trợ đối soát bằng VND, ngày nghiệp vụ Asia/Ho_Chi_Minh. Nhân viên cần biết khoản nào có thể kết luận và phần nào của kỳ được công bố. Chuyên viên cần truy từ dấu hiệu đến đúng dòng và chứng từ tại lần chốt.

Đầu vào là hai CSV Unicode synthetic cấp giao dịch, khai báo scope/kỳ, receipt và chứng từ synthetic đi kèm. Hai vai trò dùng UI tiếng Việt. Đầu ra kết thúc ở kết quả đối soát, danh sách cần rà, truy vết và tổng hợp nghiệp vụ. Chủ nguồn chịu trách nhiệm xác nhận **nghĩa** của dữ liệu. PayRecon ghi nhận, kiểm điều kiện áp dụng và chỉ kết luận trong giới hạn DEC đã duyệt.

Ngoài ranh giới gồm nguồn tài chính cá nhân thật, ngân hàng/cổng thật, chuyển tiền, thanh toán, hoàn tiền, Pilot và Order–Payment Reconciliation. Hai vai trò mô phỏng chưa xác lập yêu cầu đăng nhập từ xa, thao tác đồng thời, SLA hoặc quy trình giao việc thực địa. Quy trình xử lý toàn bộ vòng đời ngoại lệ thực tế nằm ngoài phạm vi.

## 3. Source Baseline

Nguồn trạng thái hiện hành là chỉ dẫn PO và bốn hồ sơ governance tại CHG-032. README và phiếu trình cũ cung cấp bối cảnh lịch sử. Đã đối chiếu trực tiếp hai dòng summary DEC, hai mục chi tiết và CHG-032 với quyết định PO. Các locator nguồn trong các bảng là ID/heading của chính tài liệu tương ứng.

| Nhóm nguồn kiểm trực tiếp | Tài liệu và cách sử dụng |
|---|---|
| Governance, quy trình và điều hướng | [AGENTS.md](../AGENTS.md) · [README.md](../README.md) · [README.md](README.md) · [change_log.md](../project-management/change_log.md) · [decision_log.md](../project-management/decision_log.md) · [phase_checklist.md](../project-management/phase_checklist.md) · [phase_status.md](../project-management/phase_status.md) |
| Phase 1 · mục tiêu, scope | [phase_1_business_analysis.md](phase_1_business_analysis.md) · [phase_1_mvp_scope.md](phase_1_mvp_scope.md) |
| Phase 2 · REQ/BR/DT/KPI, UAT và BDR đã duyệt | [phase_2_business_rules.md](phase_2_business_rules.md) · [phase_2_business_to_data_handoff.md](phase_2_business_to_data_handoff.md) · [phase_2_business_uat.md](phase_2_business_uat.md) · [phase_2_decision_table.md](phase_2_decision_table.md) · [phase_2_kpi_dictionary.md](phase_2_kpi_dictionary.md) · [phase_2_task_002d_review_package.md](phase_2_task_002d_review_package.md) · [phase_2_validation_report.md](phase_2_validation_report.md) |
| Phase 3 · grain, field/mapping, RTM và điều kiện DQ | [phase_3_data_dictionary.md](phase_3_data_dictionary.md) · [phase_3_data_quality_and_lineage.md](phase_3_data_quality_and_lineage.md) · [phase_3_field_mapping.md](phase_3_field_mapping.md) · [phase_3_source_specification.md](phase_3_source_specification.md) · [phase_3_traceability_matrix.md](phase_3_traceability_matrix.md) |
| Phase 3 · oracle, evidence, giới hạn, raw I/P | [internal_transactions.csv](../data/sample/phase_3/internal_transactions.csv) · [provider_settlements.csv](../data/sample/phase_3/provider_settlements.csv) · [phase_3_human_uat_and_handoff.md](phase_3_human_uat_and_handoff.md) · [phase_3_synthetic_verification_pack.md](phase_3_synthetic_verification_pack.md) · [phase_3_validation_report.md](phase_3_validation_report.md) |

Hồ sơ hội thoại cùng ngày tại §1 gồm Final Revised PLAN 22 phần, PLAN task 23 phần, bản khôi phục dòng Timing §7, A.1 §§4–25, Targeted Revision §§2–6, phiếu PO A.2 §§4–8 và kết quả review được PO xác nhận trong chỉ dẫn A.3 §1. KH8/ĐH16 là bối cảnh lịch sử. Trong inventory 27 tệp tracked, 23 tệp khớp HEAD, bốn tệp governance có diff kế thừa.

## 4. Architecture Drivers

Các mã `C` và `J` bên dưới là locator của **thành phần** và **giao tiếp logic** trong tài liệu này. Mục 7–8 định nghĩa đầy đủ hai đầu và trách nhiệm.

| Driver | Nguồn | Yêu cầu và rủi ro | Loại | Cách kiểm và nơi chịu trách nhiệm |
|---|---|---|---|---|
| AD-01 | DEC-001, REQ-A-03, BDR-01/02, DQ-02 | Giữ byte, literal ID, bản xuất/version và locator. Ép `0012` thành `12` làm đổi đối tượng | Bắt buộc | C1/C4, J01–04/J16/J07. Lần lại literal, BOM/header và vùng lỗi |
| AD-02 | DEC-002/006, BR-A-01–05, DQ-04/05 | Chứng minh hệ mã H, giữ riêng identity và integrity, competing candidate, membership theo snapshot. Ghép bằng tiền, giờ hoặc vị trí có thể tạo cặp sai | Bắt buộc | C2, J08/J09. Rà một cặp, nhóm cạnh tranh và occurrence chưa gán |
| AD-03 | DEC-003/004, BR-B-01–05, BDR-05/06/07/13 | VND chính xác, tolerance 0 khi đủ điều kiện. Từng F/J phải truy về đúng khoản. Tự điền phí có thể tạo residual giả | Bắt buộc | C3/C5, J09–12. Kiểm riêng missing, invalid, N/A, confirmed zero và hai claim cho một khoản |
| AD-04 | DEC-005, BR-C-01–04 | So đúng mốc thanh toán, thời gian trôi qua và hai biên 48 giờ. Thiếu zone hoặc sai sự kiện có thể làm sai kết luận | Bắt buộc | C3, J09/J10. Kiểm quy tắc đầy đủ ngay dưới bảng |
| AD-05 | DEC-010, BR-D-01–05, DQ-11 | Một outcome và basis cho mỗi Unit tại snapshot; giữ reason và vị trí. Đếm vị trí như đếm Unit làm sai Exception List/KPI-07 | Bắt buộc | C3/C5, J10–12. Lần một mã về nhiều vị trí |
| AD-06 | DEC-007, BR-E-01–07, DQ-09/10 | Giữ scope, kỳ C, T, version, population, contribution và coverage. Thiếu P hoặc trộn version có thể làm sai số toàn kỳ | Bắt buộc | C4/C5/C6, J11–15. Đi theo SC-15b và nhánh hai scope chưa hòa giải |
| AD-07 | BDR-13/14, DQ-03/07, REV-003E-07/08 | Giữ từng lời xác nhận, issuer, authority, effectivity và tiền nhiệm. EV ID lặp có thể ghi đè nội dung | Bắt buộc | C1–C4, J03/J07–10. Kiểm hai item chung EV ID và nhánh thiếu issuer |
| AD-08 | CHG-027/030, DQ-10/11, REV-003E-09/10 | Tái lập bản cũ, kiểm kê receipt và giữ custody. Byte đúng chưa chứng minh đủ nguồn nghiệp vụ | Bắt buộc | C4/C5, J07/J11–13. Kiểm lịch sử, điểm khóa và chặn publication |
| AD-09 | DEC-001, mục tiêu BA/DA Phase 1 | Demo dễ dựng lại và giải thích bằng tiếng Việt. Công cụ khó vận hành làm giảm khả năng bàn giao | Ưu tiên sau các điều kiện bắt buộc | C6, J13–15 và hai phiếu DEC. Thử đường từ Summary về raw trên giấy |

**DEC-005 áp dụng trong cả hai stack.** Chỉ xét Timing trên cặp 1:1 đã liên kết hợp lệ theo DEC-002/006. Hai mốc I/P phải cùng biểu thị một sự kiện thanh toán có chứng cứ, có offset rõ ràng hoặc quy ước timezone nguồn được PO duyệt, precision đủ phân biệt biên. Quy về cùng trục UTC, tính `Δt = P − I` theo giây và xét `abs(P − I)` trước khi làm tròn. Trong ngưỡng khi độ lệch tuyệt đối ≤ 172800 giây, kể cả −48h và +48h liên tục. Ngoài ngưỡng khi lớn hơn 172800 giây. Khi chưa đủ căn cứ, C3 giữ raw locator, mốc, phiếu và lý do, để trống phép tính rồi chuyển rà. Giữ ngày nghiệp vụ riêng từng phía tại `Asia/Ho_Chi_Minh`. Khác ngày/kỳ tự nó chưa quyết định Timing; Timing riêng lẻ cũng chưa quyết định outcome cuối hoặc nguyên nhân. [DEC-005](../project-management/decision_log.md#L65) · [BR-C-01–04](phase_2_business_rules.md#L309)

Locator nguyên tắc nghiệp vụ là từng ID trong [Business Rules](phase_2_business_rules.md), [Business-to-Data Handoff](phase_2_business_to_data_handoff.md), [DQ catalog](phase_3_data_quality_and_lineage.md) và [Decision Log](../project-management/decision_log.md). AD-01/02/04 được minh họa ở §18.1, AD-05/06 ở §§18.2–18.3, AD-07/08 ở §15 và AD-09 ở §19.

## 5. System Context

**System context.** J01–J03 thể hiện xuất xứ và trách nhiệm cung cấp dữ liệu. Khi nhân viên chuyển chính gói đó qua UI, J04/J16 là đường thao tác. Hai cách nhìn cùng dẫn về một lần giao đã định danh.

```mermaid
flowchart LR
    I[Chủ Internal Transactions] -->|J01 · bản I và khai báo| A[PayRecon local · C1–C6]
    P[Chủ Provider Settlements] -->|J02 · bản P và khai báo| A
    E[Chủ chứng từ và BA] -->|J03 · evidence và căn cứ phạm vi| A
    N[Nhân viên đối soát] -->|J04 · nhập, xác nhận, yêu cầu đánh giá| A
    V[Chuyên viên rà soát ngoại lệ] -->|J05 · chọn mục và truy vết| A
    A -->|J14 · receipt, lỗi, độ đủ và bốn đầu ra| N
    A -->|J15 · kết quả rà, raw và evidence| V
```

| Actor/source | Cung cấp hoặc nhận | Mục đích, điều kiện | Căn cứ → nơi phục vụ |
|---|---|---|---|
| Chủ Internal | CSV I, khai báo export, version và receipt I | Xác nhận phần nguồn đã giao, nghĩa trường và vị trí riêng của I | BDR-01/02/10 → C1, J01 |
| Chủ Provider | CSV P, khai báo và receipt P | Phân biệt chi tiết giao dịch, nghi tổng lô, thiếu bản hoặc kỳ trống có chứng từ | BDR-01/02/10 → C1, J02 |
| Chủ phiếu theo phía/mục đích và BA xác minh scope | H/L/X, M/F/J, phiếu mốc/status, lời xác nhận scope/hiệu lực | Chỉ dùng mục phù hợp đối tượng, issuer, thời điểm và mục đích | BDR-04/10/13 → C1, J03 |
| Nhân viên đối soát | Xem trước, nhập nguồn qua J16 và chọn context, xem **Reconciliation Results**, **Business Summary**, mở **Source Traceability** | Biết khoản nào đã xác định, tổng nào công bố được, quay về nguồn của cùng bản | REQ-A-01, D-01, E-01/04 → C6, J04/J14 |
| Chuyên viên rà ngoại lệ | Chọn Unit/reason, xem **Exception List**, **Source Traceability**, chi tiết Results hoặc KPI liên quan | Phân biệt observed/confirmed/open, xem claim, primary/additional và vị trí | REQ-A-02/03, D-02/03, E-02/03 → C6, J05/J15 |

Coverage theo luồng thiết kế: **2/2 nguồn, 2/2 vai trò, 4/4 đầu ra**. BA/PO có thể đóng vai hai người dùng khi nghiệm thu.

## 6. Logical Architecture

Một ứng dụng local sử dụng SQLite ở C4. C1–C6 là sáu trách nhiệm trong cùng ranh giới ứng dụng. Các cạnh biểu diễn chuyển giao logic hoặc lời gọi nội bộ.

Mũi tên biểu thị chiều khởi phát hoặc chuyển giao đã ghi trong inventory. Phản hồi đồng bộ thuộc hợp đồng của cùng giao tiếp. J13 là đường đọc lại trạng thái bền vững khi phản hồi ban đầu bị mất.

```mermaid
flowchart LR
    I[Chủ I] -->|J01| C1
    P[Chủ P] -->|J02| C1
    E[Chủ chứng từ và BA] -->|J03| C1
    N[Nhân viên đối soát] -->|J04| C6
    V[Chuyên viên rà ngoại lệ] -->|J05| C6
    subgraph Local[Ứng dụng PayRecon local]
      C6[C6 · UI và xuất] -->|J16 · gói nhập đã xác nhận| C1[C1 · tiếp nhận]
      C6 -->|J06 · lệnh hoặc truy vấn| C4[C4 · lưu trữ và điều phối]
      C1 -->|J07 · ghi gói nhận| C4
      C4 -->|J08 · input cố định| C2[C2 · DQ, Candidate, Unit]
      C2 -->|J09 · Unit và căn cứ phạm vi| C3[C3 · đánh giá]
      C3 -->|J10 · outcome, basis, reason| C4
      C4 -->|J11 · nguồn và quần thể| C5[C5 · KPI và công bố]
      C5 -->|J12 · contribution và giới hạn| C4
      C4 -->|J13 · trạng thái hoặc bản được xem| C6
    end
    C6 -->|J14| N
    C6 -->|J15| V
```

C1 gộp receipt và raw vì mỗi lần nhận phải giữ được byte gắn với bản khai. C2 tách khỏi C3 vì phải biết **đơn vị nào đủ điều kiện đánh giá** trước khi so cấp cặp. C5 tách khỏi C3 vì grain của báo cáo, khoản và lý do khác grain của Unit. C4 giữ snapshot, audit và lineage cho mọi bước. C6 đọc kết quả đã quyết định mức công bố. Các ranh giới này dùng được bằng lời gọi trong cùng tiến trình.

## 7. Component Responsibilities

| ID | Sở hữu và trách nhiệm | Đọc, quyết định được phép và nhánh lỗi | Trước/sau, nguồn và bàn giao |
|---|---|---|---|
| **C1 · Tiếp nhận** | Sở hữu nội dung gói nhận, receipt thực nhận, byte gốc và bản ghi nhận phiếu. C4 lưu bền. Đối chiếu phía, bản xuất/version, khai báo và lần giao. Giữ nguyên byte CSV, header, thứ tự, ô nguyên văn và vùng lỗi. Định vị record logic, dải vật lý khi cần và trường bị ảnh hưởng. Mỗi mục evidence mang bản, locator, đối tượng, phía, người xác nhận và hiệu lực tại T theo thông tin thực có. Gửi gói sang C4 qua J07. | Đọc khai báo và dữ liệu từ owner. Xác định đã nhận gì, digest gì. Bản vắng vẫn là vắng; byte lỗi được bảo toàn | J01–03/J16 → J07. BDR-01/02/13, DQ-01/02. B đặc tả lưu, C đặc tả ingestion |
| **C2 · DQ và nhận diện** | Sở hữu kết quả đọc contract, sổ occurrence/vùng lỗi, đối chiếu receipt, Source Original, Candidate, Unit và membership. Từ input đã cố định, đối chiếu sổ raw đã gán/chưa gán. Mỗi Candidate thuộc đúng một Unit. Với đối tượng phạm vi riêng, lập Unit từ danh tính đối tượng trên chứng từ và các vị trí nguồn được dẫn. Membership ghi đúng các Candidate thực có, kể cả tập rỗng. | Đọc bundle versioned từ C4. Kiểm H, gốc, nguyên vẹn, cạnh tranh. Giữ người cung cấp, locator, lý do chưa gán. Vùng chưa tách được record giữ biên byte | J08 → J09. BR-A-01–05, DQ-02/04/05. B/C/E |
| **C3 · Đánh giá** | Sở hữu sáu đánh giá, khoản và giả thiết còn mở, outcome, basis, reason và từng vị trí. Nhận cả Unit theo Candidate và Unit theo đối tượng phạm vi. Ghi kết quả từng chiều theo miền áp dụng, sau đó chọn một outcome và một basis theo BR-D-03 và thứ tự DT. Reason có căn cứ giữ đúng vị trí phát sinh. | Đọc Unit, quan sát độc lập, raw/evidence tại T. Áp DEC-003/004/005/010. Lưu chiều thiếu hoặc ngoài miền và căn cứ của chiều độc lập | J09 → J10. BR-B/C/D, DQ-03/06/07/08/11. B/C/D/E |
| **C4 · Kho phiên bản và điều phối lần chạy** | Sở hữu định danh lần nhận/lần chạy/snapshot, predecessor, manifest, trạng thái hoàn tất, lưu bền raw/derived và các cạnh lineage do producer cung cấp. Là đầu mối ghi bền vững receipt, raw/evidence, source inventory, request/run/attempt, manifest và snapshot. Giữ quan hệ hai chiều từ receipt tới bản xuất/vị trí, Unit, đánh giá và contribution. Trả kết quả theo đúng request và version. | Đọc yêu cầu run/lookup, giữ version input/config/rule. Kiểm tham chiếu, tính đầy đủ kỹ thuật, quyền hiển thị do C5 trả về. Lỗi giữa chừng giữ raw, attempt và bản hoàn tất trước | J06/07/10/12 vào, J08/11/13 ra. BDR-01/02/13/14/17, DQ-10/11. B/C/E/F |
| **C5 · KPI và publication** | Sở hữu membership báo cáo, contribution theo đại lượng, coverage, Summary và quyết định công bố theo chỉ tiêu/phạm vi. Nhận đủ sổ nguồn và quần thể Unit, kể cả đối tượng phạm vi riêng. Ghi thành viên đóng góp, thiếu hoặc ngoài miền theo **từng đại lượng**, cùng tử/mẫu, coverage và điều kiện công bố. | Đọc assessment, receipt/inventory và căn cứ scope. Áp DEC-007. Xuất rõ phần đủ/thiếu/ngoài và nguyên nhân hoãn toàn kỳ | J11 → J12. BR-E-01–07, DQ-01/04/09/10/11. B/C/D/E |
| **C6 · UI và export tiếng Việt** | Sở hữu lựa chọn ngữ cảnh, cách trình bày và bản xuất có chỉ dẫn nguồn. Cho nhân viên xem trước, xác nhận giao, tra lại receipt sau mất phản hồi và xem nguồn còn thiếu. Hiển thị riêng trạng thái tiếp nhận, lỗi cấu trúc, độ đủ nguồn và phần báo cáo được công bố. Truy vấn hoặc tải lại màn hình chỉ đọc trạng thái đã ghi ở C4. | Đọc đúng version/view, giữ unit/claim/position locator và nhãn công bố. Sai version thì yêu cầu chọn lại. Giá trị bị chặn không được xuất như giá trị chính thức | J04/05/13 vào, J06/14/15/16 ra. REQ-A-03, D-01–04, E-01–04. D/E/F |

## 8. Logical Interfaces

**Quy ước chung cho cả 16 hợp đồng.** K = scope/kỳ C/T/version. Trước đánh giá, dùng khai báo nguồn, giữ rõ phần chưa biết. R = raw byte, literal và locator bất biến tại C4 theo lần nhận. E = bản chứng từ, item, claim, issuer và hiệu lực tại C4. L = cạnh input → output tại C4 kèm producer, rule, K và locator. J01–04/J16 dẫn R/E đến J07 khi có bản giao. Giao tiếp đọc chỉ tham chiếu R/E/L. Coverage và cờ publication do C5 tính tại J11/J12 được C4 và C6 bảo toàn khi đọc/xuất. Mỗi ID định vị cùng cạnh ở §6 và các cạnh qua biên ở §5. B/C/D/E/F trong cột cuối chỉ task Phase 4 nhận hợp đồng.

| ID · producer → consumer | Input → output, grain | Tiền điều kiện, nhánh lỗi và truy vết | Phản hồi và tác động nghiệp vụ | Ngữ cảnh, lưu giữ · bàn giao |
|---|---|---|---|---|
| J01 · Chủ I → C1 | CSV, khai báo, receipt I → một lần nhận của một export I trong K | Lưu byte dù contract lỗi. Gắn R, receipt E, L. Thiếu I ghi ở inventory dự kiến | Bản CSV I, định danh bản/version, khai báo và lần giao phía I. Receipt dẫn về đúng bản I. | K/R/E/L · B,C |
| J02 · Chủ P → C1 | CSV, khai báo, receipt P → một lần nhận của một export P trong K | Tách vắng bản với header-only. Receipt chỉ tạo cho bản thực nhận; thiếu P đi đến J11/J12 | Bản CSV P và khai báo tương ứng. Inventory giữ riêng trường hợp P vắng. | K/R/E/L · B,C |
| J03 · Chủ chứng từ/BA → C1 | Phiếu, khai báo phạm vi và hiệu lực → version phiếu × item × lời | Giữ issuer, locator, authority, thời điểm sẵn có. Thiếu/tranh chấp vẫn giữ trong E/L | Khai báo scope/C, tập nguồn dự kiến, chứng từ theo đối tượng/mục, issuer và hiệu lực. Giữ riêng từng bản và phần chưa xác minh. | K/R/E/L · B,C,E |
| J04 · Nhân viên → C6 | CSV/khai báo/evidence hoặc lựa chọn phiên bản → gói xem trước, xác nhận nhập, yêu cầu lập hoặc xem theo từng request | Không đủ context thì hiển thị phần cần chọn/xác minh. Giữ tham chiếu lựa chọn ở J06 | Mở gói nhập, chọn phía và ngữ cảnh, đính CSV/khai báo/evidence, xem trước, xác nhận giao. Chọn bản đã nhận hoặc yêu cầu đánh giá mới là thao tác riêng. | K/R/E/L · C,D |
| J05 · Chuyên viên → C6 | Chọn bản, Unit, reason, vị trí → yêu cầu xem chi tiết | Chỉ tra đúng K. Unit không tồn tại ở bản đang chọn thì trả trạng thái đó | Chọn scope/C/T/version, Unit, reason hoặc vị trí nguồn để rà. | K/R/E/L · D,F |
| J06 · C6 → C4 | Yêu cầu lập, đọc lại hoặc drill-down → run/lookup có K và input manifest | Tra bản đã khóa hoặc mở attempt mới có định danh. Thiếu version/locator trả lý do qua J13. Retry không sinh thêm lần nhận nguồn | Tra inventory, request, receipt, snapshot hoặc drill-down. Lệnh đánh giá mang request đã xác nhận và manifest được chọn. | K/R/E/L · B,C,D,E |
| J07 · C1 → C4 | Gói nhận và phiếu → R/E, receipt và inventory theo phía/export/lần nhận | Lưu nguyên phiên bản trước diễn giải. Sai digest hoặc phạm vi ghi lỗi. Cùng byte trong hai lần giao vẫn có hai receipt/locator khi có hai lần giao thực | Ghi nguyên gói nhận và kết quả kiểm tiếp nhận theo request/lần giao. Trả receipt đã ghi, lỗi có locator hoặc trạng thái cần tra lại. | K/R/E/L · B,C,E |
| J08 · C4 → C2 | Input manifest đã chọn → bộ R/E và nguồn dự kiến/thực nhận của K | Phải nhận diện input version. Bản P vắng được truyền như tình trạng thiếu. Audit lưu locator từng input | Manifest đã cố định, bản/lần nhận, raw, evidence, inventory và ngữ cảnh của run. Nguồn thiếu đi cùng khai báo nguồn dự kiến. | K/R/E/L · B,C |
| J09 · C2 → C3 | Ledger DQ, gốc, Candidate, Unit, item refs → membership, điều kiện so, raw chưa gán, vùng lỗi của K | Cạnh gán cần chứng cứ. Giữ Candidate cạnh tranh, ledger chưa gán và claim thiếu. Đủ một phần thì tiếp tục đúng phần | Sổ raw, Candidate, Unit/membership và căn cứ. Với Scope Unit, truyền danh tính đối tượng, tập Candidate thực có, locator raw, mục chứng từ và tình trạng phạm vi. | K/R/E/L · B,C,E |
| J10 · C3 → C4 | Unit/ledger × chiều, khoản, outcome/basis, reason × vị trí → assessment version có L | Unit đã đánh giá có đúng một outcome/basis. Raw chưa gán không tự tạo Unit. Tham chiếu gãy giữ attempt chưa hoàn tất | Đánh giá từng chiều, outcome/basis, DT, reason/vị trí và evidence theo Unit/snapshot. Phân biệt lỗi raw quan sát được với phép so ngoài miền. | K/R/E/L · B,C,E |
| J11 · C4 → C5 | Assessment, inventory, receipt, phiếu scope và tiền nhiệm → tập đầu vào báo cáo cùng K | Chỉ đọc bộ assessment nhất quán. Thiếu nguồn nghiệp vụ hoặc scope tranh chấp đi kèm, dù bộ assessment đã hoàn tất kỹ thuật | Sổ nguồn, sổ raw, toàn bộ Ω với I/Q/O, tập reason, phần thiếu/ngoài và scope/C/T/version của cùng lần đánh giá. | K/R/E/L · B,C |
| J12 · C5 → C4 | Contribution và lý do đủ/thiếu/ngoài → Summary, coverage, quyết định publication theo bản × đại lượng | Đối chiếu grain/membership trước tổng. C4 chốt view khi đủ thành phần kỹ thuật. Chỉ tiêu hoặc toàn kỳ có thể vẫn bị chặn | Trả contribution theo grain của từng đại lượng, coverage và quyết định công bố. Retry cùng run giữ một bộ contribution trong snapshot chốt. | K/R/E/L · B,C,D,E |
| J13 · C4 → C6 | Run/lookup, view đã chốt và quyền publication → kết quả, lý do, trace R/E/L tại K | Chỉ trả bản rõ version, hoặc trạng thái dở/lỗi. Query phần quan sát mang nhãn và lý do chặn đi cùng | Trạng thái bền vững của request/attempt, receipt, lỗi, inventory hoặc bản kết quả được phép xem cùng giới hạn công bố. | K/R/E/L · C,D,F |
| J14 · C6 → Nhân viên | View theo K → Results, Summary và trace theo khoản/Unit/chỉ tiêu, gồm bản export phù hợp | Giữ nhãn, version, coverage và locator trong bản xuất. Toàn kỳ bị chặn thì chỉ hiển thị phần đã nhận | Xác nhận/lỗi theo request, nguồn đã nhận/còn thiếu, kết quả và bốn đầu ra theo đúng version. | K/R/E/L · D,F |
| J15 · C6 → Chuyên viên | View theo K → Exception List, vị trí, basis, phiếu và trace | Cho phân biệt lý do chính/phụ, dữ kiện còn thiếu, hướng rà. Giữ phần bị chặn khi xuất chi tiết | Danh sách rà, outcome/basis, reason, vị trí raw/phiếu và đường quay về snapshot. | K/R/E/L · D,F |
| J16 · C6 → C1 | Một gói được nhân viên xác nhận → một yêu cầu tiếp nhận ràng buộc payload và định danh lần giao | Kiểm được phía, căn cứ lần giao và K. Thiếu định danh thì giữ trạng thái cần xác minh. Nhận byte lỗi vẫn bảo toàn bản tại J07, trả vị trí và giới hạn. | Gửi gói đã xác nhận cùng request ID, tham chiếu lần giao, phía, CSV nguyên gốc, khai báo, evidence và ngữ cảnh. Trả kết quả J07 cho đúng request, gồm lỗi tiếp nhận hoặc receipt và trạng thái DQ. | K/R/E/L · B,C,D,E |

**Tiếp nhận qua UI.** Chủ I/P chịu trách nhiệm về bản xuất, khai báo và nghĩa dữ liệu của phía mình. Chủ chứng từ chịu trách nhiệm về từng lời xác nhận. BA xác minh phạm vi theo tài liệu nguồn. **Nhân viên đối soát** là người thao tác nhập trên C6. Nhân viên chọn phía I/P, chỉ rõ scope, kỳ C, mốc T và ngữ cảnh phiên bản, đính kèm CSV Unicode nguyên gốc, khai báo bản xuất/lần giao và các mục evidence thực có. C6 hiển thị lại gói trước khi nhân viên xác nhận gửi. **Chuyên viên rà soát ngoại lệ** sử dụng receipt, lỗi, vị trí raw và evidence để rà qua J05/J15. Chủ nguồn và BA là bên cung cấp căn cứ cho hai vai trò MVP.

C6 chỉ báo “đã nhận” khi C4 đã ghi nhất quán receipt của lần giao, bản raw nguyên vẹn, liên kết khai báo/evidence thực nhận và mục inventory tương ứng. Nếu CSV đã được giữ nhưng hỏng header, encoding hoặc biên record, phản hồi là **đã nhận bản, có lỗi cấu trúc**, kèm locator và phần phải dừng diễn giải. Khi chưa xác định được phía/lần giao để ghi nhận, hoặc thao tác ghi thất bại, UI trả trạng thái yêu cầu và lý do, chưa xác nhận receipt. Khi dự kiến I và P nhưng chỉ nhận I, inventory ghi **1/2, thiếu P**, dẫn receipt I, scope/C/T/version và chủ nguồn cần bổ sung. Kỳ trống cần chứng từ xác nhận riêng. [Source Specification §§2–4](phase_3_source_specification.md#L11) · [DQ-01.1](phase_3_data_quality_and_lineage.md#L45) Bản header-only có receipt và header thực nhưng thiếu chứng từ xác nhận kỳ rỗng thì chỉ báo những gì đã nhận. J06/J13 cho tra trạng thái bền vững sau mất phản hồi, J14 đưa kết quả về người gửi.

## 9. Data & Evidence Flow

Mỗi bước dưới đây giữ K và version ở §8. Các mũi tên chỉ đường lineage cần đọc được theo cả hai chiều. Bản xuất/receipt và phiên bản chứng từ giữ danh tính riêng khi được tái sử dụng trong snapshot mới.

| Bước | Component · interface | Input → output và grain | Điều kiện chuyển, locator và phần giữ khi dừng |
|---|---|---|---|
| 1. Nhận nguồn | C6/C1 · J01/J02/J04/J16 | CSV + khai báo → gói của một lần giao | Đã xác nhận phía và ý định. Thiếu bên giao thì giữ trạng thái và danh sách nguồn dự kiến. |
| 2. Bảo toàn | C1/C4 · J07 | Gói → receipt và raw byte theo bản/lần nhận | Xác nhận sau ghi bền. Digest, header, literal, record logic và vùng lỗi dẫn về bản gốc. |
| 3. Nhận chứng từ | C1/C4 · J03/J07 | Phiếu → các item, từng claim/issuer | Giữ phía, mục đích, thẩm quyền, thời hiệu, locator, version và cả lời xung đột. |
| 4. Source contract/DQ | C4/C2 · J08/J09 | Manifest → sổ cấu trúc, sổ occurrence và vùng | UTF-8, BOM, quote, sáu header đúng tên, kiểm số ô. Giữ thứ tự và biên vùng chưa tách, dừng diễn giải phần lỗi. |
| 5. Source Original | C2 · J08/J09 | Occurrence và G/L/X → gốc xác minh hoặc giả thuyết mở | Kiểm danh tính gốc độc lập với tính nguyên vẹn. Giữ mọi lần xuất, chứng từ và lý do nghi vấn. |
| 6. Candidate | C2 · J09 | Occurrence → 0..1 Candidate trong K | Mỗi Candidate có 1..n occurrence cùng phía. Chỉ gộp các lần nhận khi đủ căn cứ theo DEC-006. Phân hoạch đã gán/chưa gán rời nhau, hợp phủ đủ vị trí. Lưu riêng vùng chưa rõ số record. |
| 7. Unit | C2 · J09 | Candidate hoặc đối tượng trên chứng từ phạm vi → Unit và membership | Mỗi Candidate thuộc đúng một Unit. Cặp 1:1 cần H, reference nguyên văn không rỗng và hết cạnh tranh. Giữ cả nhóm còn cạnh tranh. Tập rỗng được phép với đối tượng riêng có chứng từ FM-A-28. Raw chưa gán theo FM-A-31 tự nó chưa sinh Unit. |
| 8. Đánh giá | C3 · J09/J10 | Unit → Unit × chiều × snapshot | Matching, Duplicate, Source Status, Amount, Fee/Adjustment, Timing. Lưu raw/mục phiếu, điều kiện đủ, thiếu, ngoài miền hoặc độc lập của từng chiều. |
| 9. Decision Table | C3 · J10 | Sáu chiều → nhánh DT theo Unit | Xét theo thứ tự §10. Giữ mọi quan sát, kể cả phần chưa thể so sánh. |
| 10. Kết luận | C3/C4 · J10 | Unit → một outcome/basis, reason theo Unit × mã, vị trí theo Unit × mã × vị trí | Từ basis lần lại DT và cả sáu chiều. Giữ nguyên phiếu, phần còn mở và lý do. |
| 11. Assessment Snapshot | C4 · J06/J10/J11 | Manifest, membership và assessment → tập làm việc của run/version | Cố định input, rule/config và predecessor. Attempt lỗi có lịch sử riêng. Chốt bộ kết quả sau khi có contribution và mức công bố cùng version ở bước 13. |
| 12. Lập đầu ra | C4/C5 · J10/J11/J12 | Assessment/inventory → Results theo Unit, Exception List theo quần thể rà, Trace theo locator, Summary theo K | Từng đại lượng truy về member, khoản, reason hoặc vị trí đúng grain. Giữ tập đủ, thiếu và ngoài miền riêng. |
| 13. Công bố | C5/C4 · J12 | Contribution → coverage, tử/mẫu và quyền công bố theo đại lượng/bản | Đối chiếu membership và nguồn dự kiến/đã nhận. Giữ cả lý do hoãn chỉ tiêu hoặc toàn kỳ. |
| 14. Hiển thị và xuất | C4/C6 · J05/J06/J13–15 | View của K → màn hình, drill-down hoặc bản xuất | Chỉ đọc đúng version, giữ literal, coverage, basis và locator khi lọc/xuất. |
| 15. Đọc lại hoặc đánh giá mới | C6/C4 · J04/J06/J13 | Request → view cũ, attempt retry hoặc run mới có tiền nhiệm | So input/rule/config; giữ mọi snapshot cũ và phần membership thay đổi. §9.1 quy định hành vi ghi. |

### 9.1. Danh tính, retry và điều kiện chốt

**Danh tính do C4 quản lý.** `request ID` nhận diện một ý định ghi đã xác nhận và được giữ ổn định qua retry. `receipt ID` nhận diện một lần giao nguồn thực có, kèm phía, bản xuất/version, tham chiếu lần giao và khai báo. `run ID` nhận diện một yêu cầu đánh giá có chủ đích. `attempt ID` nhận diện từng lần thực hiện của cùng yêu cầu. Snapshot chốt có danh tính theo **scope/C/T/version**, dẫn về run, manifest và tiền nhiệm nếu có. Hai lần giao thật có thể có cùng digest. Digest kiểm toàn vẹn byte, còn căn cứ lần giao xác định lịch sử tiếp nhận.

**Manifest đầu vào** cố định danh sách nguồn dự kiến/thực nhận, receipt, bản xuất/version và digest, mục evidence/version/hiệu lực, scope/C/T, version cấu hình và bản quy tắc/mapping dùng để đánh giá và tiền nhiệm nếu có. Nguồn vắng và chứng từ đang thiếu được ghi rõ. Receipt nguồn, version của bản xuất và version của snapshot là ba định danh riêng. Một receipt có thể được tham chiếu từ nhiều lần đánh giá. [Hợp đồng snapshot đã duyệt](phase_3_data_quality_and_lineage.md#L359)

| Tình huống kiểm ở cấp thiết kế | Xử lý yêu cầu | Kết quả bền vững kỳ vọng |
|---|---|---|
| **Giao nguồn thực sự mới**, kể cả CSV trùng byte một lần trước | Nhân viên xác nhận lần giao mới với căn cứ phân biệt. C1 kiểm khai báo, C4 ghi một lần theo J07. Nếu hai thao tác cùng dẫn một lần giao đã ghi, trả về receipt hiện có. Nếu chưa phân biệt được hai lần giao, giữ mục cần xác minh. | Mỗi lần giao đã xác định có một receipt và locator riêng. Số Candidate và số giao dịch vẫn do C2 xác định theo bằng chứng gốc/nguyên vẹn. |
| **Refresh, Streamlit rerun, mở lại tab hoặc đổi bộ lọc** | C6 đọc trạng thái qua J06/J13. Khi UI phát lại sự kiện gửi đã xác nhận, nó dùng đúng request cũ. Lịch sử được tra từ C4 kể cả sau khi mất UI session. | Không phát sinh receipt, run, version hoặc contribution do hiển thị lại. |
| **Retry cùng yêu cầu**, kể cả mất phản hồi sau khi ghi | C4 tra request và đối chiếu nội dung đã ràng buộc. Đã chốt thì trả đúng receipt/snapshot cũ. Đang chạy thì trả trạng thái. Đã lỗi trước chốt thì chỉ mở attempt kế tiếp khi writer cũ đã kết thúc hoặc được phục hồi an toàn. Cùng request nhưng khác gói/manifest trả lỗi xung đột. | Cùng ý định chỉ có một kết quả chốt. Mỗi attempt lỗi có danh tính, lý do và điểm dừng riêng để rà. |
| **Đánh giá mới có chủ đích**, kể cả dùng lại cùng input | Nhân viên xác nhận “đánh giá mới”, chọn manifest, T, tiền nhiệm/lý do phù hợp. C4 tạo request và run mới, dành version riêng. | Snapshot mới truy được về input đã chọn. Snapshot cũ tái lập được. Receipt đã có được tham chiếu lại. Contribution của hai version được trình riêng. |
| **Hai thao tác đồng thời hoặc lỗi giữa J10 và J12** | Chỉ một writer có quyền ghi tại một thời điểm. Writer kiểm lại request, quyền ghi và trạng thái ngay khi chốt. Attempt dở dang không được đưa vào bản đọc đã chốt. | Không thể thấy snapshot có Results mới nhưng contribution cũ. Retry chỉ hoàn tất một bộ kết quả cho run đó. |

**Điều kiện chốt.** C4 chỉ xác nhận snapshot sau khi manifest đã cố định, sổ raw/membership đối chiếu được, mỗi Unit có outcome/basis, và contribution cùng quyết định công bố đã gắn đúng snapshot. C4 ghi dấu chốt cùng liên kết đến bộ kết quả hoàn chỉnh. Một snapshot có thể chốt với phần quan sát và giới hạn công bố đã ghi rõ. Việc chốt kỹ thuật tự nó không cấp quyền công bố KPI toàn kỳ. Để chống đếm lặp, mỗi contribution được nhận diện trong bản báo cáo theo **đại lượng và thành viên đúng grain**. Hai reason ở hai vị trí hợp lệ vẫn được bảo toàn.

**Phân công sau A.** A xác định nghĩa các danh tính, một writer, ranh giới xác nhận và điều kiện chốt. B sẽ thiết kế khóa, liên kết và biểu diễn manifest/version. C sẽ thiết kế trình tự ghi, retry và phục hồi. E sẽ đặc tả phép thử double-submit, mất phản hồi sau chốt, mất session, hai writer, attempt lỗi giữa chừng và hai lần giao cùng digest. Bảng trên là phép kiểm logic trên giấy, chưa có software test hoặc independent actual.

Raw và evidence là đầu vào. Derived gồm membership, đánh giá và contribution. Bốn view là reporting output. Business actual chỉ có khi chạy có kiểm soát. Frozen expected ở §15 chỉ phục vụ kiểm chứng.

## 10. Data Quality and Publication Controls

Ở mọi dòng, R/E/L tại §8 tiếp tục được bảo toàn. **B** chi tiết hóa lưu giữ/grain, **C** chi tiết hóa nhánh xử lý, **D** hiển thị tác động, **E** thiết kế phép kiểm, **F** kiểm trace. Locator nguồn của từng subcheck là chính heading tương ứng trong [DQ Catalog](phase_3_data_quality_and_lineage.md#L19).

| Rule/subcheck | Điểm kiểm và dữ liệu | Điều kiện tiếp tục hoặc giới hạn, dữ liệu giữ và đầu ra chịu ảnh hưởng |
|---|---|---|
| DQ-01.1 | C1/C2 J07–09, C5 J11–12 · nguồn dự kiến/đã giao | Đối chiếu receipt, scope và inventory. Thiếu phía giữ raw đã nhận, báo phần quan sát, hoãn KPI chính thức toàn kỳ |
| DQ-01.2 | C3 J09–10 · chứng từ từng phép so | Đủ phiếu cho chiều nào thì xét chiều đó. Thiếu F/J giữ vị trí và căn cứ mở, ảnh hưởng Results/Exception/Summary |
| DQ-02.1 | C1/C2 J07–09 · encoding, header, quote, số ô | Header đổi thứ tự hợp lệ theo tên; header thiếu/trùng hoặc quote hỏng giữ byte/vùng, dừng diễn giải phần ảnh hưởng. Trace và coverage còn thấy lỗi |
| DQ-02.2 | C2/C3 J09–10 · giá trị và miền mã đích | Giữ literal sai cùng locator, chỉ bỏ phép suy dẫn không đủ điều kiện. Kiểm miền reason trước xuất |
| DQ-03.1 | C3 J09–10 · nhiều claim cùng đối tượng/mục đích | Kiểm nhất quán và hiệu lực. Tranh chấp giữ cả hai lời, chặn khoản/kết luận phụ thuộc; vẫn xét chiều độc lập |
| DQ-04.1 | C2 J08–09 · gốc, nội dung và sự kiện | Chỉ tính chung Candidate khi đủ căn cứ cùng gốc nguyên vẹn. Giữ mọi occurrence và đường về từng lần xuất |
| DQ-04.2 | C3/C5 J10–12 · khoản và membership | Kiểm cùng một khoản có nhiều phiếu. Chỉ contribution một lần khi được chứng minh, giữ cả phiếu trong Trace |
| DQ-05.1 | C2 J08–09 · H, reference literal, phân hoạch | Ghép khi đủ hệ mã, cặp và điều kiện nhận diện. Nhóm cạnh tranh giữ mở, chưa so cấp cặp |
| DQ-06.1 | C3 J09–10 · currency, chiều, gross/net, sự kiện và status | Chỉ so trong miền được chứng minh. Giữ trạng thái N/A, chưa rõ hoặc sai riêng; tránh Δ và chuẩn hóa giả |
| DQ-07.1 | C2/C3 J08–10 · issuer, authority, item, thời hiệu | Dùng claim đúng mục đích tại T. Không tự lấy bản mới nhất. Bản thay/rút và cạnh đến phiếu trước vẫn tra được |
| DQ-08.1 | C3 J09–10 · mốc, zone, precision và ngày mỗi phía | Áp đủ AD-04. Giữ ngày/literal và để trống Δt khi thiếu căn cứ. Ảnh hưởng Timing và KPI-12 |
| DQ-09.1 | C5 J11–12 · I/Q/O, nguồn, kỳ C | Tách ngoài phạm vi, chưa rõ, kỳ rỗng xác nhận và thiếu bản. Không biến thiếu nguồn thành confirmed zero |
| DQ-10.1 | C4 J06/08/10–13 · manifest và predecessor | Phải đọc lại được cùng tập và bằng chứng. Lỗi tham chiếu giữ attempt/digest, chặn phát hành bản kỹ thuật không tái lập được |
| DQ-10.2 | C5 J11–12 · chồng scope/version | Chỉ hợp khi đã chứng minh quan hệ thành viên và version. Chưa hòa giải thì giữ báo cáo riêng |
| DQ-11.1 | C2–C5 J09–12 · completeness và locator | Đối chiếu membership, vùng lỗi và đường output → R/E. Thiếu đường truy ghi GAP, giới hạn kết luận hoặc chỉ tiêu phụ thuộc |
| DQ-11.2 | C3/C5 J10–12 · reason, primary và vị trí | Tối đa một primary theo quy tắc, giữ additional và vị trí riêng. Kiểm tập đơn vị và tập vị trí độc lập, giữ câu hỏi rà nếu thiếu primary |

**Ba mức chặn:** C3 có thể giữ mở *một kết luận* như residual; C5 có thể hoãn *một chỉ tiêu* thiếu mẫu số/căn cứ; C5 có thể hoãn *công bố toàn kỳ* khi thiếu nguồn bắt buộc. C4/C6 phải bảo toàn từng mức khi lưu, hiển thị và xuất. Receipt đúng digest chỉ chứng minh byte đã nhận.

### 10.1. Trạng thái, outcome và reason

C3 áp dụng các bản ghi APPROVED của [Decision Table](phase_2_decision_table.md). Với mỗi phía, đối chiếu đúng sự kiện, issuer, version mapping và hiệu lực tại T. Khi thiếu căn cứ thì giữ raw và UNKNOWN. Năm trạng thái chuẩn hóa là SUCCESS, FAILED, PENDING, CANCELLED và UNKNOWN.

| Mapping | Phía và raw | Ngữ nghĩa của nguồn | Trạng thái chuẩn khi đủ điều kiện |
|---|---|---|---|
| MAP-D-01 | I · paid | Thanh toán · Đã trả | SUCCESS |
| MAP-D-02 | I · completed | Thanh toán · Hoàn tất trả | SUCCESS |
| MAP-D-03 | P · settled | Thanh toán · Xác nhận trả thành công | SUCCESS |
| MAP-D-04 | P · success | Thanh toán · Hoàn tất | SUCCESS |
| MAP-D-05 | I · failed | Thanh toán · Thất bại | FAILED |
| MAP-D-06 | P · failed | Thanh toán · Thất bại | FAILED |
| MAP-D-07 | I · pending | Thanh toán · Đang xử lý | PENDING |
| MAP-D-08 | P · pending | Thanh toán · Đang xử lý | PENDING |
| MAP-D-09 | I · done | Thanh toán · Đã trả | SUCCESS |
| MAP-D-10 | P · done | Thanh toán, bước tiếp nhận · Đã tiếp nhận, còn xử lý | PENDING |
| MAP-D-11 | I · cancelled | Thanh toán · Hủy | CANCELLED |
| MAP-D-12 | P · cancelled | Thanh toán · Hủy | CANCELLED |
| MAP-D-13 | I · refunded | Có thể là hoàn tiền · Chưa xác minh cho sự kiện trả | UNKNOWN |
| MAP-D-14 | P · refunded | Có thể là hoàn tiền · Chưa xác minh cho sự kiện trả | UNKNOWN |
| MAP-D-15 | I · ∅ / raw khác | Chưa xác định · Chưa xác định | UNKNOWN |
| MAP-D-16 | P · ∅ / raw khác | Chưa xác định · Chưa xác định | UNKNOWN |

| Thứ tự · ID tại C3/J10 | Điều kiện phân nhánh trong cùng snapshot | Outcome và basis |
|---|---|---|
| 1 · DT-D-02 | Ngoài đã xác nhận; chưa rõ phạm vi không vào đây | OUT_OF_SCOPE (O) · chứng từ xác nhận đối tượng ngoài DEC-001 |
| 2 · DT-D-01 (phạm vi) | Phạm vi UNKNOWN, kể cả có dấu hiệu quan sát độc lập | INCONCLUSIVE (U) · chưa xác minh phạm vi |
| 3 · DT-D-03 | Trong phạm vi, ≥1 ngoại lệ độc lập còn hiệu lực, kể cả khi chiều khác tự mâu thuẫn | EXCEPTION (X) · nêu từng căn cứ còn hiệu lực |
| 4 · DT-D-01 (fallback) | Trong phạm vi, không còn ngoại lệ xác nhận và đầu vào logic bất nhất/chưa mô hình hóa hoặc không có nhánh đủ điều kiện | U · khoảng trống mô hình, loại trừ thiếu căn cứ đã có nhánh 04 |
| 5 · DT-D-04 | Trong phạm vi, có tình huống thiếu/nghi vấn đã được mô hình hóa; không có X còn hiệu lực | U · chỉ ra phần không đủ/đang chờ |
| 6 · DT-D-05 | Trong phạm vi, sạch và cầu nối bắt buộc | EXPLAINED (F) · phiếu phí/điều chỉnh đủ, kể cả G=N nếu F và J bù nhau |
| 7 · DT-D-06 | Trong phạm vi, sạch và so trực tiếp, không cần cầu nối | RECONCILED (S) · tiền cùng cơ sở, hai trạng thái và giờ đủ căn cứ |

RECONCILED biểu thị khớp trực tiếp. EXPLAINED giữ riêng cặp được giải thích bằng cầu nối có chứng từ. EXCEPTION cần căn cứ xác nhận trong phạm vi, INCONCLUSIVE giữ kết luận mở, OUT_OF_SCOPE cần chứng từ xác nhận ngoài phạm vi. Các ô điều kiện chi tiết và loại trừ của từng DT tại bảng nguồn vẫn chi phối. Giữ tất cả reason độc lập, một primary tối đa, cùng mã có thể có nhiều vị trí. Bậc dùng để trình bày, trong cùng bậc xếp mã ASCII tăng dần. SLA và thứ tự tác nghiệp thực địa còn mở.

| Bậc hiển thị | Mã theo từ điển đã duyệt |
|---|---|
| 1 | M_KEY, M_MULTI, M_NO_I, M_NO_P, M_REF |
| 2 | DUP_CHANGED, DUP_SUSPECT, DUP_TRUE |
| 3 | E_CONFLICT |
| 4 | S_DIFF, S_NONFINAL |
| 5 | A_DIFF, F_PART, F_UNEXP |
| 6 | T_OUT |
| 7 | A_BASIS, A_VALUE, F_MISSING, S_UNKNOWN, T_DATA |
| 8 | MODEL_GAP |

## 11. Traceability & Audit

Các bảng sau là ma trận **trách nhiệm kiến trúc**. Mỗi ID giữ locator nguồn; hàng gộp dùng chung owner, interface và bàn giao cho tất cả ID được liệt kê. `B–F` là mã task downstream ở §17.

**20 REQ.** Trong mỗi hàng, các mục `01`, `02`, `03`, `04` tương ứng đúng bốn REQ riêng của nhóm. [RTM 20 REQ](phase_3_traceability_matrix.md#L13)

| Nhóm | 01 | 02 | 03 | 04 | Bàn giao |
|---|---|---|---|---|---|
| REQ-A | REQ-A-01 · C2/J09 nhận diện cặp | REQ-A-02 · C2–3/J09–10 phía thiếu, nhóm, lặp | REQ-A-03 · C2/C4/J09,J13 truy từng vị trí | REQ-A-04 · C5/J11–12 số occurrence và Candidate | B,C,D,F |
| REQ-B | REQ-B-01 · C3/J10 miền so tiền | REQ-B-02 · C3/J10 Δ và biên | REQ-B-03 · C3/J09–10 chứng cứ F/J | REQ-B-04 · C3/C5/J10–12 tính lại từ khoản/phiếu | B,C,D,E |
| REQ-C | REQ-C-01 · C3/J09 cặp và hai mốc | REQ-C-02 · C3/J10 hướng và biên | REQ-C-03 · C3/C4/J10,J13 mốc gốc hoặc lý do mở | REQ-C-04 · C3/C5/J10–12 ngày/kỳ | B,C,D,E |
| REQ-D | REQ-D-01 · C3/J10 outcome/basis | REQ-D-02 · C3/J10 reason và vị trí | REQ-D-03 · C4/J10,J13 từ DT tới snapshot/raw | REQ-D-04 · C5/J11–12 đơn vị, scope và tiền nguồn | B,C,D,F |
| REQ-E | REQ-E-01 · C5/J11–12 phân hoạch/tỷ lệ | REQ-E-02 · C5/J11–12 đếm Unit và vị trí mỗi mã | REQ-E-03 · C5/C4/J11–13 contribution về khoản/mốc | REQ-E-04 · C4/C5/J06,J11–13 phiên bản, coverage, publication bốn output | B,C,D,E,F |

**26 BR và 79 cạnh BR–BDR.** Mỗi số trong cột T hoặc G là một ID `BDR-xx` đầy đủ, theo đúng BR ở đầu hàng. T = trực tiếp. G = gián tiếp. Cột cuối áp dụng cho từng cạnh của dòng. [Ma trận chính thức CHG-022](phase_2_business_to_data_handoff.md#L30) · [Hai chiều BR–BDR](phase_3_traceability_matrix.md#L40)

| BR | BDR trực tiếp T | BDR gián tiếp G | Trách nhiệm / giao tiếp / bàn giao |
|---|---|---|---|
| BR-A-01 | 03,11 | — | C2/J09/B,C |
| BR-A-02 | 03,10,11 | — | C2/J09/B,C,D |
| BR-A-03 | 01,02,12 | — | C2/J08–09/B,C |
| BR-A-04 | 04,12 | — | C2/J09/B,C |
| BR-A-05 | 02,12,13 | — | C2/J09/B,C,D |
| BR-B-01 | 04,05,11 | — | C3/J09–10/B,C |
| BR-B-02 | 05 | — | C3/J10/C,E |
| BR-B-03 | 05,14 | — | C3/J10/C,E |
| BR-B-04 | 05,06,07,13 | — | C3/J09–10/B,C |
| BR-B-05 | 06,07,13,14 | — | C3/J10/C,D |
| BR-C-01 | 04,08,11 | — | C3/J09–10/C,E |
| BR-C-02 | 08,13 | — | C3/J09–10/B,C |
| BR-C-03 | 08,14 | — | C3/J10/C,E |
| BR-C-04 | 08,17 | — | C3/C5/J10–11/C,D |
| BR-D-01 | 04,09,13 | — | C3/J09–10/C,D |
| BR-D-02 | 13,14,16 | — | C3/J10/B,C,D |
| BR-D-03 | 09,10,14,15 | — | C3/J10/C,E |
| BR-D-04 | 15,16 | — | C3/J10/C,D |
| BR-D-05 | 01,11,13,14,15,16 | — | C3/C4/J10,J13/B,C,D |
| BR-E-01 | 10,11,15,17,18 | — | C5/J11–12/B,C |
| BR-E-02 | 15,18 | **17** | C5/J11–12/C,D |
| BR-E-03 | 15,16,18 | — | C5/J11–12/C,D |
| BR-E-04 | 05,06,07,13,18 | — | C5/J11–12/B,C,D |
| BR-E-05 | 08,14,18 | — | C5/J11–12/C,D |
| BR-E-06 | 10,14,17 | — | C4/C5/J11–12/B,C |
| BR-E-07 | 17,18 | **13** | C5/J11–12/C,D,E |

Đã đối chiếu trực tiếp tập tuple `(BR, BDR, loại)` đọc độc lập từ hai bảng xuôi/ngược của RTM: **79 = 77 T + 2 G**, hai tập bằng nhau. Hai cạnh `BR-B-02 → BDR-14` và `BR-E-06 → BDR-18` vắng mặt. F có thể kiểm ngược bằng cách lọc **từng cột T/G riêng** theo số BDR rồi tra producer và giao tiếp trên cùng dòng.

**18 BDR và 14 nhóm logic.** Số trong cột BDR là ID nguồn. Gán dưới đây xác định điểm chịu trách nhiệm hoặc lưu giữ; các quan hệ BR dùng dữ kiện nằm ở bảng trên. [BDR và nhóm logic](phase_3_traceability_matrix.md#L73)

| BDR được phục vụ | Nhóm thực thể logic và trách nhiệm | Giao tiếp / bàn giao |
|---|---|---|
| 01 danh tính, 02 occurrence | **Source Export, Raw Occurrence** tại C1/C4; **Source Original** do C2 xác lập có điều kiện | J07–09 → B,C |
| 03 reference, 04 sự kiện, 11 quan hệ ghép, 12 phân loại lặp | **Candidate, Reconciliation Unit** tại C2 | J08–10 → B,C,E |
| 05 tiền, 06 phí, 07 chỉnh, 13 bằng chứng | **Supporting Evidence** tại C1/C4; **Fee / Adjustment Item** tại C3, đóng góp tại C5 | J03,J07,J09–12 → B,C,D |
| 08 thời gian, 09 trạng thái, 14 lần đánh giá | **Assessment Snapshot** tại C4; C3 giữ đánh giá thời gian/trạng thái và mọi căn cứ | J09–11 → B,C,E |
| 15 đơn vị/kết quả, 16 lý do | **Outcome và Basis, Reason, Reason Occurrence** tại C3 | J10,J13 → B,C,D |
| 10 phạm vi, 17 báo cáo, 18 chỉ tiêu | **Reporting Scope**, đầu vào từ C1/C4; **Business Summary, KPI Contribution** tại C5 | J03,J07,J11–13 → B,C,D,F |

**13 KPI.** C5 chịu trách nhiệm cho tất cả tại J11/J12, C6 trình bày ở J13–15. B/C giữ member và phép tính, D giữ nghĩa hiển thị, E/F kiểm từng locator theo [KPI Dictionary](phase_2_kpi_dictionary.md#L23).

| ID | Đại lượng theo dictionary | Đường ngược bắt buộc |
|---|---|---|
| KPI-01, KPI-02, KPI-03, KPI-04 | Phân bố Unit/scope, tỷ lệ trực tiếp A, thành công B, tỷ lệ trên tập đã xác định C | Contribution → population/mẫu số → Unit/outcome trong K |
| KPI-05, KPI-06 | Tỷ lệ ngoại lệ xác nhận, chưa kết luận/chưa rõ scope | Phân biệt confirmed, U trong phạm vi và Q |
| KPI-07 | Phân bố lý do | Từ primary, tất cả mã và vị trí về đúng grain của từng phép đếm |
| KPI-08, KPI-09 | Tổng tiền nguồn/cơ sở thu, chênh so trực tiếp | Từng khoản hoặc cặp đủ điều kiện, currency, dấu, căn cứ và phần bị loại |
| KPI-10, KPI-11 | Phí/điều chỉnh, residual/độ phủ cầu nối | Item → tất cả lời xác nhận → transaction và version |
| KPI-12, KPI-13 | Độ phủ/phân bố Timing, độ phủ theo từng chỉ tiêu | Cặp đủ/thiếu/ngoài miền, mốc gốc, tử/mẫu và quyền publication |

**Các danh mục còn lại:** §10 liệt kê **11/11 DQ và 16/16 subcheck**; §15–16 liệt kê **4/4 finding và 13/13 OQ** với interface và người nhận. Kiểm ngược từ C1 về hợp đồng nguồn, C2 về BR-A, C3 về BR-B/C/D, C4 về BDR-14/DQ-10/11, C5 về BR-E và C6 về REQ theo vai trò. Mỗi thành phần có căn cứ riêng. Các số trên đo **coverage trách nhiệm kiến trúc**. Thiết kế vật lý, code và executable coverage còn ở các phase sau.

| Điểm kiểm | DQ và giao tiếp | Đường truy để Reviewer đối chiếu |
|---|---|---|
| Bản thực nhận, cấu trúc và nguồn còn thiếu | DQ-01.1/.2, DQ-02.1, DQ-07.1, DQ-11.1 · J04/J16/J07/J08/J13/J14 | REQ-A-03, REQ-D-03, REQ-E-04 → khai báo dự kiến → receipt từng phía → bản xuất/version → header, record hoặc vùng lỗi → coverage và giới hạn công bố. FM-A-05–07, FM-A-18, FM-A-30, FM-E-21. |
| Raw chưa gán và đối tượng phạm vi riêng | DQ-02.2, DQ-05.1, DQ-09.1, DQ-11.1/.2 · J08–J12 | REQ-D-01–04, REQ-E-01/02 → sổ raw và chứng từ → membership → sáu chiều → DT, outcome/basis, reason theo vị trí → quần thể và từng contribution. FM-A-27/28/31, FM-D-04–09, FM-E-01–04. |
| Tái lập và công bố một phiên bản | DQ-09.1, DQ-10.1/.2, DQ-11.1 · J06–J13 | REQ-E-01/04 → snapshot và tiền nhiệm → manifest đúng T → đánh giá, tập thành viên, contribution và quyết định công bố. Cùng receipt hoặc cùng Unit vẫn truy được riêng ở từng snapshot sử dụng nó. |

Căn cứ đối chiếu mã là [RTM cấp REQ](phase_3_traceability_matrix.md#L19), [Field Mapping](phase_3_field_mapping.md#L150) và [DQ, lineage, version và publication](phase_3_data_quality_and_lineage.md#L319).

**Sổ ngược.** Trong cùng K, lấy BDR ở cột đầu để tìm BR, rồi tra đúng hàng BR ở bảng xuôi để lấy component, interface và task nhận. Cột cuối là đầu ra Phase 3 (R Results, E Exception List, T Source Traceability, B Business Summary).

| BDR | Khái niệm | BR · T | BR · G | Đầu ra |
| --- | --- | --- | --- | --- |
| BDR-01 | Danh tính nguồn | BR-A-03, BR-D-05 | — | RTB |
| BDR-02 | Lần xuất hiện | BR-A-03, BR-A-05 | — | RETB |
| BDR-03 | Reference | BR-A-01, BR-A-02 | — | RET |
| BDR-04 | Sự kiện | BR-A-04, BR-B-01, BR-C-01, BR-D-01 | — | RET |
| BDR-05 | Số tiền | BR-B-01, BR-B-02, BR-B-03, BR-B-04, BR-E-04 | — | RETB |
| BDR-06 | Phí | BR-B-04, BR-B-05, BR-E-04 | — | RETB |
| BDR-07 | Điều chỉnh | BR-B-04, BR-B-05, BR-E-04 | — | RETB |
| BDR-08 | Thời gian | BR-C-01, BR-C-02, BR-C-03, BR-C-04, BR-E-05 | — | RETB |
| BDR-09 | Trạng thái nguồn | BR-D-01, BR-D-03 | — | RET |
| BDR-10 | Phạm vi | BR-A-02, BR-D-03, BR-E-01, BR-E-06 | — | RETB |
| BDR-11 | Quan hệ ghép | BR-A-01, BR-A-02, BR-B-01, BR-C-01, BR-D-05, BR-E-01 | — | RETB |
| BDR-12 | Phân loại lặp | BR-A-03, BR-A-04, BR-A-05 | — | RETB |
| BDR-13 | Bằng chứng | BR-A-05, BR-B-04, BR-B-05, BR-C-02, BR-D-01, BR-D-02, BR-D-05, BR-E-04 | BR-E-07 | RETB |
| BDR-14 | Lần đánh giá | BR-B-03, BR-B-05, BR-C-03, BR-D-02, BR-D-03, BR-D-05, BR-E-05, BR-E-06 | — | RETB |
| BDR-15 | Đơn vị và kết quả | BR-D-03, BR-D-04, BR-D-05, BR-E-01, BR-E-02, BR-E-03 | — | RETB |
| BDR-16 | Lý do ngoại lệ | BR-D-02, BR-D-04, BR-D-05, BR-E-03 | — | RETB |
| BDR-17 | Báo cáo | BR-C-04, BR-E-01, BR-E-06, BR-E-07 | BR-E-02 | TB |
| BDR-18 | Chỉ tiêu | BR-E-01, BR-E-02, BR-E-03, BR-E-04, BR-E-05, BR-E-07 | — | TB |

**Grain và locator theo nhóm logic.** Mỗi hàng liên hệ với bảng 18 BDR/14 nhóm ở trên theo tên thực thể. Các edge là quan hệ ở cùng snapshot, nếu có đánh giá.

| Nhóm logic | Grain và nhận diện | Quan hệ có điều kiện | Field đại diện |
| --- | --- | --- | --- |
| Source Export | Một bản xuất của một phía, nhận diện theo phía, bản/version và khai báo. | 1 bản có 0..n occurrence. Bản không có dữ liệu cần chứng cứ để xác nhận kỳ trống. | FLD-SRC-001 |
| Raw Occurrence | Một lần thấy bản ghi tại vị trí logic của một bản xuất. | Thuộc đúng 1 export, liên hệ 0..1 gốc đã chứng minh. Nhiều giả thuyết vẫn mở. | FLD-SRC-003, FLD-SRC-002, FLD-A-008, FLD-A-012 |
| Source Original | Một ghi nhận gốc có căn cứ nhận diện của nguồn. | Một gốc quan sát được dẫn về 1..n occurrence. Cùng gốc có thể có bản thay đổi. | FLD-A-003, FLD-A-004, FLD-A-005, FLD-A-006 |
| Candidate | Một ứng viên của một phía trong lần rà, nhận diện từ các occurrence giữ lại theo DEC-006. | Có ít nhất 1 occurrence. Khi gốc chưa rõ vẫn giữ ứng viên. Chỉ nhiều lần xuất cùng gốc nguyên vẹn mới được tính chung. | FLD-A-007, FLD-A-008 |
| Reconciliation Unit | Một phần tử của phân hoạch tại scope/T, nhận diện theo các ứng viên hoặc đối tượng được đánh giá. | Mỗi ứng viên vào đúng 1 đơn vị. Cặp có 1 I và 1 P đủ căn cứ. Nhóm giữ mọi ứng viên cạnh tranh. Đơn lẻ giữ phía đã thấy. | FLD-A-009, FLD-A-011, FLD-A-010 |
| Supporting Evidence | Một bản phiếu với lời xác nhận và đối tượng xác định. | Một phiếu có thể phục vụ nhiều quan sát. Một kết luận có thể cần nhiều phiếu. Kiểm hiệu lực riêng cho từng mục đích. | FLD-EV-001, FLD-EV-002, FLD-EV-003, FLD-EV-004, FLD-EV-005, FLD-EV-006, FLD-EV-007, FLD-EV-008, FLD-EV-009, FLD-EV-010, FLD-EV-011, FLD-EV-012 |
| Fee / Adjustment Item | Một khoản phí hoặc điều chỉnh của một giao dịch, nhận diện theo khoản, chiều, mô hình và chứng từ. | Một khoản có thể có nhiều xác nhận. Khi thiếu chứng từ, số khoản thực còn thiếu có thể chưa biết. | FLD-B-003, FLD-B-004 |
| Assessment Snapshot | Một lần đánh giá có scope, T, bản nguồn, bản chứng cứ và tập thành viên xác định. | 0..n đơn vị. Bản sau liên kết bản trước, chứng cứ mới và thành viên thay đổi. | FLD-A-002, FLD-EV-014, FLD-EV-015 |
| Outcome và Basis | Một kết luận và một căn cứ quyết định của đơn vị trong snapshot, nhận diện theo đơn vị/lần rà. | Đúng 1 outcome và 1 basis cho mỗi đơn vị. Lần về các chiều, kể cả chiều còn mở. | FLD-D-002, FLD-D-003, FLD-D-004, FLD-D-005 |
| Reason | Một mã quan sát trên một đơn vị, grain **đơn vị × mã** trong snapshot. | 0..n mã/đơn vị, tối đa 1 primary. Có thể cần rà dù chưa có mã. | FLD-D-007, FLD-D-008, FLD-D-009 |
| Reason Occurrence | Một vị trí phát sinh phân biệt của một mã, grain **đơn vị × mã × vị trí** trong snapshot. | Một Reason có thể dẫn tới nhiều vị trí. Hai lần đọc cùng vị trí chỉ cho một vị trí phân biệt. | FLD-D-006 |
| Reporting Scope | Một phạm vi đối soát khai báo cùng kỳ C, nguồn phải nhận và căn cứ thành viên. | Một phạm vi có nhiều lần chốt. Chưa rõ tư cách vào Q. Chồng lấn chưa chứng minh thì trình riêng. | FLD-EV-013, FLD-A-001, FLD-E-005 |
| Business Summary | Một báo cáo theo kỳ × phạm vi × version tại T, nhận diện qua tập thành viên và căn cứ chốt. | Một bản có nhiều chỉ tiêu. Bản cập nhật dẫn về bản chốt. | FLD-E-001, FLD-E-004 |
| KPI Contribution | Một đóng góp, thiếu hoặc ngoài miền của một đại lượng trên một bản báo cáo. | Grain theo chỉ tiêu. P(c) đếm đơn vị có primary c, A(c) đếm đơn vị có c, V(c) đếm vị trí phân biệt của c trên từng đơn vị. | FLD-E-003, FLD-KPI-013 |

Đường truy chi tiết nằm tại FM-A-26/27/28/31, FM-D-03–12, FM-E-01–21. Các số lịch sử 86 field, 86 mapping, 410 dependency edges và 66 output fields thuộc RTM Phase 3. B/F sẽ đối chiếu mapping vật lý và kiểm hai chiều sau khi có thiết kế tương ứng. Coverage ở A chỉ đo trách nhiệm kiến trúc.

Đối với từng tuple BR–BDR, grain đầu vào theo BDR và nhóm thực thể trong bảng ngược. Grain đánh giá của BR-A là Candidate/Unit, BR-B là cặp hoặc khoản có chứng từ, BR-C là mốc theo phía/cặp, BR-D là Unit/chiều, mã và vị trí, BR-E là member/đại lượng của một bản báo cáo. Tất cả giữ K. Điểm kiểm cho từng ID là phép kiểm cùng nhóm ở §§4,9–10 và điều kiện chi tiết trong BR nguồn. J16 phục vụ bảo toàn literal, evidence và lần giao theo REQ-A-03/D-03, DQ-01/02/11.

## 12. Repository Structure Decision

**DEC-008 APPROVED — R1 · Product Owner · 15/12/2026.** Câu hỏi là cấu trúc nào phục vụ Demo MVP và giữ được lịch sử nghiệm thu. PO chọn R1 vì phù hợp repo hiện hành, giữ các locator Phase 0–3 và bảy đường dẫn Phase 4, giảm công tổ chức lại và phù hợp tiến trình portfolio BA/DA. Bằng chứng là [DEC-008](../project-management/decision_log.md#dec-008), CHG-032 và phiếu DEC-008 của A.1. Bảng mandatory gate và chín tiêu chí dùng chung với DEC-009 ở §13.1. R2 được lưu như phương án lịch sử. PO xem xét lại nếu ownership theo chức năng hoặc phạm vi thay đổi.

**R1 · Giữ bộ hồ sơ theo phase, thêm một ứng dụng local.** Tất cả tài liệu Phase 4 tại đường dẫn CHG-031. Người mới bắt đầu từ `docs/README.md`, tìm theo phase và mã BR, sau đó theo RTM đến code/test.

```text
PayRecon/
  AGENTS.md, README.md, .gitignore, project-management/      hiện có
  docs/phase_1_*, phase_2_*, phase_3_*                     hiện có, gồm pack frozen
  data/sample/phase_3/                                     hiện có
  docs/phase_4_*                                           đăng ký bảy đường dẫn: A.3 lập tài liệu A, sáu tệp còn lại chờ quyền
  src/payrecon/   app/   tests/   sql/migrations/           vị trí dự kiến, tạo khi có quyền
  data/sample/fixtures/   docs/reproduce.md                 vị trí dự kiến, tạo khi có quyền
  pyproject.toml   dependency lock   .env.example           vị trí dự kiến, tạo khi có quyền
  private/runs/   private/logs/   exports/   .env           local, ngoài Git
```

**R2 · Tổ chức phần phát triển mới theo chức năng.** Giữ hồ sơ lịch sử và bảy đường dẫn Phase 4 như R1; tài liệu, ứng dụng và test bổ sung sau đó có khu vực và chỉ mục theo chức năng. BA có thể đi từ mục nghiệp vụ đến miền kiểm thử mà ít cần biết thứ tự phase.

```text
PayRecon/
  AGENTS.md, README.md, .gitignore, project-management/      hiện có
  docs/phase_1_*, phase_2_*, phase_3_*; data/sample/phase_3/ hiện có
  docs/phase_4_*                                           đăng ký bảy đường dẫn: A.3 lập tài liệu A, sáu tệp còn lại chờ quyền
  docs/ba/   docs/data/   docs/portfolio/   environment/    vị trí dự kiến, tạo khi có quyền
  application/payrecon/   application/ui/   data_model/migrations/
  verification/tests/   data/sample/fixtures/              vị trí dự kiến, tạo khi có quyền
  pyproject.toml   dependency lock   .env.example           vị trí dự kiến, tạo khi có quyền
  private/runs/   private/logs/   exports/   .env           local, ngoài Git
```

**Quy ước cho cả hai cây:** tất cả vị trí mới chỉ được tạo ở task/phase có quyền. Thư mục migration chỉ có khi stack được duyệt cần nó. Custody riêng của PO nằm **ngoài cả hai cây**. Bản pack frozen trong `docs/` vẫn ở đúng vị trí hiện có.

| Hiện vật và vị trí hiện tại | R1 / R2 đề xuất | Owner, quyền, version, Git và tác động |
|---|---|---|
| Governance tại `project-management/`, `AGENTS.md` | Cùng vị trí | PO quyết định, chỉ ghi theo quyền cụ thể. Git giữ lịch sử. B–F dẫn ID và locator |
| BA/DA và portfolio tại `docs/`, README | R1 tiếp theo phase, README dẫn đường; R2 giữ tài liệu gốc, thêm chỉ mục BA/data/portfolio | BA/PO duyệt, AI soạn theo task. Git lưu tài liệu synthetic được duyệt. Chỉ mục trỏ bản gốc, tránh bản sao lệch version |
| Mã ứng dụng/UI, hiện chưa có | `src/payrecon`, `app` / `application/payrecon`, `application/ui` | Phase 5 mới có quyền phát triển. Git theo version release. C/D bàn giao cùng interface ID |
| Schema/migration, hiện chưa có | `sql/migrations` / `data_model/migrations` | B thiết kế, Phase 5 mới tạo; migration theo thứ tự/version. File-stack dùng version của hợp đồng serialization thay thế |
| Synthetic frozen tại `data/sample/phase_3/`; pack tại `docs/phase_3_synthetic_verification_pack.md` | Cả hai giữ đường dẫn/digest | PO giữ freeze; đọc theo quyền, không ghi đè. B/E/F dẫn locator lịch sử. Các link Phase 0–3 được bảo toàn |
| Test fixture và automated test mới | Cả hai dùng `data/sample/fixtures` cho synthetic được duyệt; `tests` / `verification/tests` cho test | E thiết kế, Phase 5–6 thực hiện. Git chỉ nhận fixture đã rà. Expected độc lập thuộc custody riêng; không chép vào business input |
| Output, database/run bundle và logs | Cả hai dùng `private/runs`, `private/logs`, `exports` | Runtime ghi local theo run/version, người rà đọc theo phạm vi. Ngoài Git. Log dùng ID/locator, không nhân bản nội dung nguồn |
| Config, secrets, setup và hướng dẫn tái lập | Cả hai giữ project manifest/lock và mẫu config ở root; `docs/reproduce.md` / `environment/` cho hướng dẫn | Phase 5 pin môi trường và rule version. Git chỉ chứa cấu hình mẫu an toàn; secret, `.env`, config local ngoài Git |
| Clean delivery, sealed actual, oracle riêng, receipt custody | PO lưu ngoài repository ở cả hai phương án | PO/custodian cấp đọc theo gate. Version, digest, predecessor và receipt riêng. E/F nhận chỉ mục bằng chứng phù hợp |

**Tự rà hai đường sử dụng.** Với R1, người mới đi từ BR-B-04 trong `docs/phase_2_business_rules.md` → trace A §11 → thiết kế C → `tests` theo BR. Với R2, chỉ mục `docs/ba` dẫn cùng BR gốc → thiết kế C → `verification/tests`. Ở cả hai, BA trình diễn Summary → contribution → Unit/khoản → locator I/P ngay trong ứng dụng; chỉ mục portfolio dẫn lại cùng version. R1 ít đường dẫn mới hơn. R2 hữu ích nếu BA, data và application có người bảo trì tách biệt, nhưng cần kiểm định kỳ các chỉ mục chéo. [.gitignore hiện hành](../.gitignore) · [DEC-008](../project-management/decision_log.md#L21)

## 13. Technology Stack Decision

**DEC-009 APPROVED — S2 · Product Owner · 15/12/2026.** Câu hỏi là stack nào đủ cho local demo, phần nào để sau. Python thực hiện ingestion, DQ, reconciliation, BR/DT và KPI. SQLite/SQL lưu raw/evidence, version, quan hệ, lineage và contribution với transaction. Streamlit cung cấp UI tiếng Việt và export. CLI dùng chung engine. Automated testing sẽ theo thiết kế có quyền sau. PO chọn S2 vì workload local, truy vấn quan hệ và transaction hỗ trợ truy KPI về member và giảm kiểm nhất quán nhiều file. [DEC-009 và điều kiện áp dụng](../project-management/decision_log.md#dec-009)

Chi tiết cơ chế vật lý trong so sánh lịch sử dưới đây minh họa tính khả thi. B/C/E còn phải xác định kiểu lưu, khóa, connection, migration, backup và recovery. Phê duyệt stack chỉ xác định trách nhiệm và các điều kiện kiến trúc.

**Giả định workload dùng khi so sánh.** một demo local theo lô, hai phía synthetic, hai vai trò mô phỏng có thể dùng lần lượt, một writer tại một thời điểm. Nhiều snapshot lịch sử phải đọc lại được. Hai stack dùng cùng giao diện, engine và hợp đồng J01–16 để so công bằng. Quy mô production, đa tenant, truy cập từ xa và benchmark chưa có requirement đã duyệt.

| Thành phần / một lần chạy | **S1 · Python + file có version + Streamlit local** | **S2 · Python + SQLite + Streamlit local** |
|---|---|---|
| Ingestion | Python đọc bytes trước, lưu raw theo lần nhận, parse CSV thành chuỗi, giữ digest/receipt | Cùng parser, lưu byte nguyên vẹn và receipt theo lần nhận trong kho local |
| BR và evidence | Python thực thi C2/C3 theo rule version. Tập claim dạng bản ghi tường minh, gồm EV ID, item, issuer, hiệu lực, locator, version và lời song song | Cùng engine Python. SQL phục vụ lưu và tra cứu quan hệ claim; logic chọn căn cứ vẫn ở C2/C3 |
| Raw, identity, amounts | Raw byte bất biến. ID dùng chuỗi. VND lưu canonical string hoặc literal kèm trạng thái; tính bằng số nguyên chính xác. Mức thiếu và confirmed zero là các giá trị phân biệt | Raw byte/BLOB, ID và canonical value dưới dạng text được kiểm kiểu ở biên. Tính tiền/tổng và tử/mẫu chính xác trong Python; tránh chuyển sang REAL hoặc tự ép chuỗi sang số trong SQL |
| Lưu snapshot | Một bundle mới cho mỗi version, gồm manifest, ledger, membership, claim, assessment, contribution, coverage. Chỉ mục theo ID trỏ bản ghi/lần nhận, giữ predecessor | Kho local dùng transaction, quan hệ có context và tham chiếu giữa occurrence, Candidate, Unit, claim, contribution. Snapshot chỉ thêm mới, có predecessor và manifest input/rule/config |
| KPI, UI và export | Python C5 đọc ledger đã khóa, tính KPI và publication một lần. C6 đọc view theo version và xuất UTF-8 có locator, trạng thái và coverage | Python C5 duyệt tập thành viên lấy qua truy vấn SQL rồi dùng cùng phép tính. Streamlit đọc cùng view đã chốt; UI/CSV dùng cùng payload |
| Chạy dở/retry | Một writer giữ quyền tạo run. Ghi vào vùng tạm trên cùng filesystem, đóng và đồng bộ nội dung, kiểm đủ manifest/digest, đưa bản hoàn tất ra bằng thao tác đổi tên phù hợp. Reader chỉ đọc bản đã công bố kỹ thuật. Sau lỗi kiểm lại manifest và giữ attempt chưa chốt tách biệt | Commit raw/receipt trước. Tạo kết quả dưới attempt riêng, transaction chốt snapshot và view sau validation. Rollback phần dở; retry dùng cùng input manifest và mã yêu cầu, không xóa receipt hoặc ghi đè snapshot trước |
| Run, cấu hình và vận hành | CLI local và UI gọi chung mã ứng dụng. Python environment cô lập, dependency lock, version Python/Streamlit, rule/config digest. Một máy, không cần DB server | CLI/UI như S1, thêm adapter SQLite và ghi runtime SQLite/thiết lập kết nối vào manifest. Không cần DB server hay tài khoản dịch vụ |
| Kiểm thử dự kiến | Unit cho rule; DQ với fixture sạch; integration kiểm bundle và index; E2E kiểm đọc lại, crash trước/sau publish và export | Cùng unit/DQ/E2E. Integration thêm kiểm FK, rollback, đọc version cũ, join không nhân khoản và restore backup |
| Chi phí, học tập, bảo trì | Ít hạ tầng; đọc JSON/manifest thuận tiện. Công phát triển cao hơn ở index, kiểm ràng buộc, publish an toàn, recovery và di trú format | Thêm kỹ năng SQL, transaction, migration và kiểm type affinity. Giảm phần index/quan hệ phải tự viết. Dễ trình diễn lineage và phân tích BA/DA bằng truy vấn có version |
| Giới hạn và tác động | B mô tả manifest/serialization, C quản lý referential checks, D dùng view, E/F ưu tiên crash và completeness. Phase 5–6 cần thực chứng atomicity/durability trên môi trường đích | B thiết kế grain và khóa, C quản lý adapter/transaction, D ưu tiên trace query, E/F kiểm integrity và version. Phase 5–6 cần thực chứng typing, FK, recovery và backup |

**Năng lực có nguồn.** Python CSV reader hỗ trợ đọc trường thành chuỗi; vẫn phải giữ byte nguồn riêng để bảo toàn literal vật lý và vùng parse lỗi. SQLite phù hợp lưu local, có transaction; FK cần được bật và kiểm theo kết nối. Type affinity khiến việc ràng buộc ID/amount tại biên trở thành điều kiện thiết kế thực sự. Streamlit hỗ trợ tải bản xuất từ giao diện. Đây là căn cứ khả thi của công nghệ; các cơ chế riêng của PayRecon trong bảng là đề xuất chưa được chạy thử. [Python CSV](https://docs.python.org/3/library/csv.html) · [SQLite transactions](https://www.sqlite.org/transactional.html) · [SQLite foreign keys](https://www.sqlite.org/foreignkeys.html) · [SQLite datatypes](https://www.sqlite.org/datatype3.html) · [Streamlit download](https://docs.streamlit.io/develop/api-reference/widgets/st.download_button)

| Câu hỏi quyết định | Kết luận cấp A.1 |
|---|---|
| Demo có cần database? | File-stack đáp ứng được nếu C4 có manifest bất biến, kiểm quan hệ, một writer, commit bundle và recovery rõ ràng. SQLite đáng chọn nếu muốn các quan hệ và ranh giới chốt có cơ chế kiểm ngay trong lớp lưu trữ |
| Quan hệ/truy vấn nào có giá trị? | Cần tra hai chiều occurrence ↔ Candidate, Candidate → Unit trong K, item ↔ nhiều lời xác nhận, Unit × reason × vị trí và KPI → contribution → khoản/Unit. Cần xuất bản đồng bộ membership, assessment và coverage của cùng bản |
| Local hay external? | DEC-001 và Phase 1 chưa xác lập nhiều người ghi đồng thời, truy cập từ xa hay dịch vụ luôn hoạt động. Với workload chung, SQLite local giảm vận hành. PostgreSQL local khả thi nếu cần tính năng client/server, nhưng thêm server, cấu hình, backup và quản lý kết nối. External còn thêm tài khoản, mạng, chi phí và ranh giới custody |
| Backup, restore và đọc lại | S1 sao lưu bundle đã chốt cùng raw/evidence phụ thuộc, kiểm từng digest rồi mở theo ID. S2 dùng backup nhất quán của SQLite, giữ manifest và digest, khôi phục bản sao riêng rồi kiểm predecessor, row membership và input refs trước khi đọc. Không copy tùy ý một DB đang ghi |
| Tránh ghi đè EV ID và mất tiền/ID như thế nào? | Cả hai phân biệt version phiếu, item, claim, phía, đối tượng, locator và scope. Hai claim có cùng EV ID vẫn giữ hai lời. Ràng buộc identity kỹ thuật chỉ áp đúng grain. Giữ ID nguyên văn và raw; giá trị VND được tính bằng số nguyên chính xác sau kiểm miền |
| Năng lực triển khai hiện tại | Hồ sơ đủ để phân tích lựa chọn. Chưa có bằng chứng đội đã vận hành một trong hai stack cho workload này. S2 giảm phần quan hệ phải tự bảo trì; S1 giảm yêu cầu học SQL nhưng tăng trách nhiệm kiểm consistency ở ứng dụng |

PostgreSQL được xem xét theo nhu cầu triển khai, chưa có căn cứ thêm external DB vào demo. Tương tự, chưa xác lập consumer cần REST API riêng, nhu cầu Docker/cloud, hoặc chỉ tiêu bắt buộc cần BI ngoài. CLI và UI local có thể dùng chung engine; export và drill-down đã thuộc C6. [SQLite deployment guidance](https://www.sqlite.org/whentouse.html) · [PostgreSQL client/server](https://www.postgresql.org/docs/current/tutorial-arch.html) · [Python SQLite backup](https://docs.python.org/3/library/sqlite3.html#sqlite3.Connection.backup) · [Python filesystem operations](https://docs.python.org/3/library/os.html#os.replace)

### 13.1. Kết quả hai lượt đánh giá của A.1

Trong bảng, **Đ** = *Đáp ứng có căn cứ ở cấp phương án kiến trúc*. Mỗi ô chỉ rõ căn cứ. Với R1/R2, điều được đánh giá là **cấu trúc có chỗ và ranh giới thích hợp để triển khai cơ chế**. Với S1/S2, điều được đánh giá là **cơ chế của stack có khả năng đáp ứng hợp đồng**. Thực thi, benchmark, khả năng restore và verification nghiệp vụ còn phải kiểm ở phase sau.

| Điều kiện bắt buộc | R1 | R2 | S1 | S2 |
|---|---|---|---|---|
| Scope demo | Đ · một app, hồ sơ phase | Đ · một app, chỉ mục chức năng | Đ · CLI/UI local | Đ · CLI/UI + DB local |
| Business Rules | Đ · một package BR nguồn | Đ · một engine trong application | Đ · C2/C3/C5 dùng chung | Đ · cùng engine, SQL tra quan hệ |
| Raw preservation | Đ · frozen tách run riêng | Đ · frozen tách verification | Đ · byte + manifest bất biến | Đ · byte + receipt versioned |
| Literal ID | Đ · hợp đồng/test dẫn B/C | Đ · contract/test có owner | Đ · chuỗi từ CSV tới export | Đ · text có kiểm kiểu, cùng export |
| VND chính xác | Đ · BR và test cùng locator | Đ · data guide dẫn engine | Đ · literal + integer | Đ · canonical text + integer |
| Evidence integrity | Đ · runtime private, nguồn và test riêng | Đ · data/verification giới hạn rõ | Đ · record từng claim, kiểm ID và digest | Đ · liên kết claim theo grain, không upsert theo EV ID |
| Snapshot/version | Đ · run theo version | Đ · runtime tách chỉ mục tài liệu | Đ · chốt bundle, giữ predecessor | Đ · transaction và predecessor |
| Lineage | Đ · BR → thiết kế → test | Đ · chỉ mục chéo về bản chuẩn | Đ · ledger và index hai chiều | Đ · quan hệ và query theo K |
| Publication blocking | Đ · C5 dùng chung cho app/export | Đ · application dùng chung view | Đ · reader chỉ đọc view có quyết định | Đ · reader dùng view phiên bản đã chốt |
| Hỗ trợ kiểm chứng | Đ · fixtures/test tách runner sạch | Đ · verification tách application | Đ · digest, replay, fault-injection tương lai | Đ · backup/restore, rollback, replay tương lai |

**Kết quả:** hai phương án cho mỗi DEC đủ căn cứ để **so sánh thiết kế** với các cơ chế nêu ở §8–14. Nếu bỏ một điều kiện như single-writer và commit protocol của S1, hoặc kiểm type/FK từng kết nối của S2, kết luận đủ điều kiện phải được xét lại. Bằng chứng software PASS, phí vận hành thực tế và SLA hiện đều **chưa đủ** để khẳng định kết quả vận hành.

| Tiêu chí | DEC-008 · R1 so với R2 | DEC-009 · S1 so với S2 |
|---|---|---|
| 1. Phù hợp Demo MVP | R1 nối trực tiếp bảy đường dẫn đã duyệt. R2 có lợi khi nhiều bộ môn cùng duy trì tài liệu | Cả hai chạy local. S1 thiên về demo bằng hiện vật, S2 thiên về truy vấn qua nhiều grain |
| 2. Đáp ứng BR | Cả hai giữ một bản BR chuẩn; R2 cần chỉ mục dẫn về bản gốc | Cùng engine. S1 tự kiểm ràng buộc membership; S2 bổ trợ bằng khóa/tham chiếu và transaction |
| 3. Lưu trữ/truy vết | R1 gần mạch phase→handoff. R2 thuận tìm theo chức năng | S1 mở bundle dễ, truy ngược cần index. S2 thuận join theo snapshot, cần phòng join nhân khoản |
| 4. Tái lập | R1 một hướng dẫn ở `docs`; R2 một vùng environment, thêm đường nối tài liệu | S1 khóa format/manifest/filesystem. S2 khóa môi trường, DB format/migration và đường restore |
| 5. Kiểm thử | R1 dễ tìm `tests`; R2 quy tụ bằng chứng dưới verification, phải tách test sạch khỏi oracle | S1 kiểm ghi dở/index. S2 kiểm transaction, FK, type và backup. Cả hai cần test publication |
| 6. Chi phí | R1 ít chỉ mục phải duy trì; R2 tăng công quản lý link | Cả hai không đòi dịch vụ hosted. S1 tốn công consistency/recovery; S2 tốn công mô hình SQL/migration |
| 7. Độ phức tạp triển khai | R1 ít thay đổi so với repo hiện hành; R2 thêm quy ước phân loại tài liệu | S1 ít công cụ hơn nhưng ứng dụng phải chốt nhiều file. S2 thêm DB local nhưng có transaction |
| 8. Bảo trì | R1 hợp khi một nhóm làm tuần tự. R2 hợp hơn nếu ownership BA/data/app ổn định riêng | S1 kiểm tốt khi format ít đổi. S2 thuận tra quan hệ và mở rộng truy vấn, cần quản lý migration |
| 9. Portfolio BA/DA | R1 kể được tiến trình từ scope tới UAT. R2 thuận trình riêng sản phẩm BA/data nhưng phụ thuộc điều hướng | S1 minh họa được bundle và custody. S2 minh họa thêm truy vấn contribution → member → raw với dữ liệu có version |

Đánh giá định tính, **không trọng số và không điểm tổng**. Khuyến nghị R1/S2 phụ thuộc workload local và giá trị của drill-down quan hệ. Nếu mục tiêu chủ yếu là phân phối bộ kết quả tự chứa để mở từng file, S1 có ưu thế đáng xem lại.

| Tổ hợp | Điều chỉnh cần có | Tái lập, custody và test | Tác động đường dẫn/rủi ro |
|---|---|---|---|
| **R1 + S1** | Adapter bundle trong `src/payrecon`, run tại `private/runs` | Khóa format và manifest; test publish/recovery. Runner độc lập nhận clean input ngoài repo | Giữ đường dẫn A–F. Người xem portfolio cần index để đi ngược nhiều file |
| **R1 + S2** | Adapter SQLite cùng package, migration tương lai tại `sql/migrations` | Một hướng dẫn local, backup DB test riêng, export sạch theo allowlist. Test rollback/FK và join có K | Giữ đường dẫn A–F. Cần B chốt grain/type trước migration. **Tổ hợp được PO duyệt** |
| **R2 + S1** | Adapter file dưới application, hợp đồng format trong `docs/data`, test dưới verification | Manifest và locator phải dùng được từ hai khu vực. Không chuyển frozen pack sang verification | Giữ A–F. Chi phí cao nhất ở index và tài liệu nối các miền |
| **R2 + S2** | Data model/migration và application adapter có owner phối hợp | Pin version schema cùng runtime. Test DB/restore và chuyển clean input tách biệt | Giữ A–F. Có lợi khi có data owner kỹ thuật riêng; rủi ro tài liệu data và adapter lệch version |

## 14. Non-functional Considerations

Workload giả định là demo synthetic chạy local, hai vai trò sử dụng tuần tự và một writer. Các kiểm tra sau là đầu vào cho E, cần bằng chứng thực thi ở phase được PO cấp quyền.

| Thuộc tính | Ràng buộc và rủi ro | Bằng chứng cần thiết kế tại E |
|---|---|---|
| Integrity | C1/C4 giữ byte, ID nguyên văn, VND chính xác, R/E/L và snapshot chốt trọn bộ. | Đối chiếu round-trip byte/literal, độ chính xác số tiền, quan hệ FK và join theo đúng grain. |
| Audit, tái lập | C4 giữ input manifest, predecessor, phiên bản phần mềm/rule/config và từng attempt. | Mở lại bản cũ sau thay đổi evidence và so từng member, phiên bản, locator. |
| Bảo trì và phụ thuộc | CLI và UI gọi chung BR. Quản lý dependency lock, version runtime, mapping và migration theo quyền triển khai. | Đối chiếu hai entry point trên cùng manifest và tái dựng môi trường sạch. |
| Vận hành local, bí mật dữ liệu | SQLite local, synthetic, runtime ngoài Git, log chỉ chứa định danh cần thiết. Kiểm phạm vi export tại C6. | Rà config mẫu, quyền đọc, nội dung log, package chuyển giao và nhãn công bố trên export. |
| Backup/restore và recovery | B/C đặc tả bản sao nhất quán, khóa phiên bản, một writer và phục hồi attempt. | Restore sang vùng riêng, kiểm digest, lineage, version cũ, crash trước/sau chốt và mất phản hồi. |
| Isolation | PO quản custody ngoài repository. Runner có thể đã đọc W qua Git/history/context. | Kiểm phạm vi clean transfer, exposure disclosure, receipt và actual lock trước mở oracle. |
| Hiệu năng | Theo dõi thời gian ingest, chốt và truy ngược, kích thước file/snapshot, chi phí lưu nhiều version. | E đề xuất cách đo theo workload thực được duyệt. NFR định lượng, SLA và ngưỡng tải còn mở. |

## 15. Carry-forward Exceptions

**Trạng thái kế thừa CHG-030:** Phase 3 `DONE WITH APPROVED EXCEPTIONS`, TASK-003E `DONE WITH APPROVED EXCEPTION`, E-AC `PARTIAL`. P3-AC-03 `PARTIAL`, P3-AC-05 `NOT_VERIFIED`, P3-AC-01/02/04/06/07 `ACCEPTED`. REV-003E-11/12 và REV-003F-01–03 `SATISFIED`. [Quyết định closure](../project-management/phase_checklist.md#L346)

| Finding | Rủi ro và kiểm soát kiến trúc | Bàn giao, bằng chứng cần có và quyết định |
|---|---|---|
| **REV-003E-07 · OPEN** | 171 record `g` bị lấy nhầm lời `l` khi trùng EV ID. C1/C4 J03/J07 giữ từng claim; C2 J08/J09 kiểm gốc và nguyên vẹn riêng. Mỗi kết luận trỏ đúng item/dòng/snapshot | B giữ identity, C kiểm claim, D hiển thị cả hai, E/F kiểm locator. Muốn kết luận khắc phục cần chủ nguồn/executor đối chiếu đủ 171 record và liên kết phụ thuộc, Reviewer tái kiểm theo quyền PO |
| **REV-003E-08 · OPEN** | 88 record thiếu `issuer_literal` gồm 22 ADD, 61 REPLACE, 5 CONFLICT. C1/C3 J03/J09/J10 giữ issuer ở cấp lời, phạm vi và hiệu lực; claim thiếu không cấp căn cứ thay thế | B/C giữ history, D hiện căn cứ thiếu, E/F kiểm ba loại thao tác. Cần xác nhận chủ phiếu và bằng chứng đủ 88 record nếu PO giao |
| **REV-003E-09 · OPEN** | Receipt I của SC-01a/v1 mang sai scope và 9 occurrence trong khi view có một dòng. C1/C2 J07–09 đối chiếu từng bản; C5 J11–12 mang sai khác đến publication | B thiết kế receipt, C kiểm inventory, D hiện coverage, E/F rà bản vắng/header-only/vùng lỗi/bốn biến thể v2. Phạm vi ảnh hưởng chưa biết đủ; PO phân công chủ nguồn/custodian |
| **REV-003E-10 · OPEN** | Business verification toàn trình 0/59. C4/C5 J10–13 giữ actual/version và bằng chứng đến thành viên, khoản, vị trí. Custody §15.1 tách oracle khỏi xử lý | B/C cung cấp dữ liệu, D giữ nhãn, E thiết kế isolation/actual lock, F đối chiếu bằng chứng. Mọi lần kiểm độc lập tương lai cần PO duyệt phương pháp, phạm vi, executor và residual exposure |

Các kiểm soát ở đây có bằng chứng **chỉ ở cấp thiết kế**. Bốn finding chưa có bằng chứng thực thi mới. [Finding và điều kiện mở lại](phase_3_human_uat_and_handoff.md#L152)

PO quyết định việc mở lại độc lập sau khi có ủy quyền, owner, phạm vi, điều kiện tránh exposure và bằng chứng thực thi tương ứng từng finding. Điều kiện này áp dụng cho cả bốn dòng. TASK-003E đang đóng theo ngoại lệ.

### 15.1. Frozen oracle và custody

Freeze **DS-01/SC-00/v1** tại CHG-027 gồm 18 occurrence cơ sở, 54 biến thể, tổng 59 snapshot. Raw projection 59/59. Business verification toàn trình 0/59. Actual v1–v3 `PARTIAL DELIVERY`. Expected/actual `NOT_PERFORMED`. Trong 206 UAT ID lịch sử, 52 có fixture dẫn trực tiếp, 154 đi theo RTM. [Giới hạn bàn giao](phase_3_human_uat_and_handoff.md#L142)

| Hiện vật | Ranh giới đề xuất |
|---|---|
| Business input | CSV, khai báo, receipt và chứng từ thực sự được cấp cho ca. C1 giữ nguyên bản, C2–C5 chỉ dùng input/rule được phép |
| Clean input | Custodian chọn đúng raw, evidence và rule excerpt cần cho phạm vi đã chốt. Manifest ghi nguồn, version, digest, byte length và receipt. Giao qua môi trường riêng |
| Frozen expected | Thuộc oracle. Pack hiện có chứa oracle trong repository; clone repo, đọc lịch sử hoặc dùng lại context đã thấy W đều có nguy cơ exposure. Đổi tên thư mục hoặc `.gitignore` không tạo isolation |
| Business actual tương lai | Executor chỉ dùng clean input. Khóa manifest actual, phạm vi hoàn tất/thiếu, version, digest, byte length và receipt trước khi mở oracle |
| Verification artifacts | Custodian/Reviewer giữ riêng scope register, isolation record, predecessor, biên nhận actual lock, phép so và sai khác. Chỉ mở oracle sau actual lock và theo quyền PO |

GAP thiếu expected được ghi theo **từng assertion của từng scenario/version**. Nếu oracle quy định “chưa xác định”, đó là expected có thể kiểm. Nếu oracle không định nghĩa giá trị, cần ghi GAP. Bổ sung expected/fixture cần quyết định riêng và không được mở rộng scope sau khi xem actual. A.3 chỉ ghi thiết kế. Không tạo actual v4. E đối chiếu từng assertion của 59 snapshot với catalog frozen theo scenario/version, kể cả v2 riêng của SC-05/09/12b/16c. Khoảng trống ở 154 UAT ID thiếu fixture trực tiếp vẫn là khoảng trống. [RTM §6–7](phase_3_traceability_matrix.md) · [Oracle từng biến thể](phase_3_synthetic_verification_pack.md).

Chỉ mục từng scenario/snapshot, phạm vi expected và phần chưa kiểm nằm ở [RTM §7](phase_3_traceability_matrix.md) và [Validation Report](phase_3_validation_report.md). Replay byte, projection, walkthrough tài liệu và independent business verification là các loại bằng chứng riêng.

## 16. Open Questions

Bảng giữ nguyên tên câu hỏi, trạng thái, thẩm quyền và giới hạn từ [Handoff Phase 3, bảng OQ-F](phase_3_human_uat_and_handoff.md). Các locator thiết kế bổ sung dùng cùng K của §8. Việc đổi policy, scope hoặc xác nhận thực địa cần đúng chủ nguồn và quyết định PO.

| ID | Trạng thái | Nội dung nguồn | Owner và quyết định cần PO | Giới hạn và điểm chặn đã bàn giao | Component/interface · task nhận |
|---|---|---|---|---|---|
| OQ-F-01 | OPEN | Từ điển trạng thái nguồn thật | Chủ nguồn cung cấp raw/phiên bản/hiệu lực, BA xác minh, PO duyệt | Chỉ dùng MAP-D demo. Chặn ánh xạ nguồn thật thiếu từ điển. | C3/J09–10 dùng MAP-D demo; chặn mapping nguồn thật. C/D |
| OQ-F-02 | OPEN | Chính sách hủy | PO sau đối chiếu sự kiện hủy/thất bại của hai nguồn | Giữ MODEL_GAP khi cần. Chặn kết luận điểm chưa có chính sách. | C3/J10 giữ `MODEL_GAP` khi cần; chặn kết luận thiếu policy. C/D |
| OQ-F-03 | OPEN | Thời hạn PENDING | PO duyệt hạn nếu có chủ nguồn xác nhận | Theo dõi tại T. Chặn gắn quá hạn theo SLA mới. | C3/C6 J10/J13 chỉ quan sát tại T; chặn SLA quá hạn mới. C/D |
| OQ-F-04 | OPEN | Người nhận cuối kỳ | BA xác minh người dùng, PO chốt trách nhiệm | Demo có hai vai trò. Chặn quy trình giao chính thức thực địa. | C6/J14–15 phục vụ hai vai trò; chưa gán trách nhiệm giao thực địa. D/F |
| OQ-F-05 | OPEN | Phương thức bàn giao thực địa | BA ghi quy trình, PO duyệt phương thức và bằng chứng nhận | Truy phiếu demo được. Chặn khẳng định đã giao tại đơn vị thực. | C6/J14–15 xuất bản demo có locator; chặn tuyên bố bàn giao thực địa. D/F |
| OQ-F-06 | OPEN | Ưu tiên xử lý của chuyên viên | Chuyên viên đề xuất, PO quyết định thứ tự tác nghiệp | Bậc hiển thị chỉ để trình bày. Chặn kết luận SLA/thứ tự xử lý thật. | C3/C6 J10/J15 giữ bậc hiển thị; chặn suy thứ tự xử lý/SLA thật. D |
| OQ-F-07 | OPEN | Chưa chứng minh phạm vi chồng lấn | BA đối chiếu thành viên và phiên bản, PO quyết định nếu cần quy ước mới | Chặn số hợp nhất thiếu căn cứ. Từng báo cáo riêng đủ để demo. | C5/J11–12 giữ scope riêng khi giao chưa chứng minh; chặn số hợp nhất. B/C/D |
| OQ-F-08 | OPEN | Phiên bản nguồn tranh chấp | Chủ nguồn xác nhận bản/khoản có hiệu lực, PO duyệt quy ước mới | Chặn tổng đại diện hoặc residual tranh chấp. Giữ raw và tổng phần đã xác nhận. | C3/C5 J10–12 giữ raw và tổng phần có chứng cứ; chặn residual/đại diện tranh chấp. B/C/D |
| OQ-F-09 | OPEN | Điểm giữa khi làm tròn | PO quyết định khi có ca phụ thuộc quy ước | Giữ tử/mẫu chính xác. Chặn giá trị hiển thị tại điểm giữa chưa chốt, W không phụ thuộc. | C5/C6 J12–14 giữ tử/mẫu, hoãn giá trị hiển thị ở điểm giữa chưa chốt. C/D |
| OQ-F-10 | OPEN | Kỳ kế toán và hồi tố thực địa | Đơn vị nghiệp vụ cung cấp kỳ, PO duyệt phạm vi bổ sung | Dùng kỳ đối soát C. Chặn chuyển kết quả demo sang kỳ ghi nhận doanh thu. | C5/J11–12 dùng kỳ đối soát C; chặn quy kết sang kỳ doanh thu. B/C/D |
| OQ-F-11 | OPEN | Danh tính gốc, hệ mã và chứng cứ trùng thật | Chủ hai nguồn cung cấp H/L/X, BA kiểm, PO duyệt phạm vi | Thiếu chứng từ giữ nhóm/dòng. Chặn tự chọn ứng viên hoặc gộp gốc. | C2/J08–09 giữ nhóm/dòng nếu thiếu chứng từ; chặn tự gộp gốc hoặc chọn Candidate. B/C |
| OQ-F-12 | OPEN | Cơ sở thu, nguồn phí và điều chỉnh thực | Chủ nguồn cung cấp M/F/J theo khoản và hiệu lực, PO duyệt mô hình thật | Chặn Δ/r chưa được chứng minh. Tiếp tục báo phần có chứng cứ. | C3/C5 J09–12 chỉ báo phần chứng minh được; chặn Δ/residual thiếu căn cứ. B/C/D |
| OQ-F-13 | OPEN | Sự kiện, zone, độ chính xác và SLA đối tác thật | Chủ nguồn xác minh nghĩa mốc, PO duyệt SLA nếu mở rộng | Demo dùng DEC-005. Chặn gán SLA hoặc ngữ nghĩa mốc thật. | C3/J09–10 áp DEC-005 demo; chặn tự gán nghĩa mốc, zone và SLA thật. B/C/D |

## 17. Dependencies & Handoff to TASK-004B–F

| Task nhận | Hợp đồng đầu vào của A.3 | Phần phải thiết kế hoặc kiểm sau khi có quyền |
|---|---|---|
| TASK-004B · Database & Data Model Design | §§7–11,13. C4 lưu R/E/L và năm định danh request/receipt/run/attempt/snapshot. Bảng §11 chứa grain, cardinality, field và owner của 14 nhóm. | Ánh xạ field/mapping đến storage SQLite, khóa, FK, type và version, bao gồm tập Candidate rỗng và membership lịch sử. |
| TASK-004C · Data Pipeline & Reconciliation Engine Design | §§7–11. J01–J16, hợp đồng tiếp nhận, BR/DQ/DT, sáu chiều, contribution và ba mức chặn. | Đặc tả đường xử lý, điều phối một writer, lỗi/retry/recovery, tính lại và chốt nhất quán. |
| TASK-004D · UI/UX & Reporting Design | §§5–10,18. Hai vai trò, bốn đầu ra, chọn context, UI ingestion, receipt, cảnh báo lỗi và thiếu. | Thiết kế nhập/xem trước, reopen theo version, drill-down và export giữ coverage/publication; xử lý rerun. |
| TASK-004E · Verification & Non-functional Design | §§9–11,14–16,18. Điểm kiểm integrity, oracle custody, 59 snapshot theo assertion, 206 UAT ID (52/154), 4 finding, 13 OQ và NFR mở. | Đặc tả kiểm backup/restore, rollback/crash, idempotency, reproducibility, isolation và evidence gaps. PO quyết định mọi lần kiểm độc lập mới. |
| TASK-004F · Design Validation & HUMAN UAT | §§1,11–20. DEC, locator, trace hai chiều, scope bằng chứng, handoff và giới hạn. | Kiểm version A–E và đối chiếu yêu cầu/quan hệ. HUMAN UAT và phase closure cần quyết định riêng của PO. |

B chỉ có thể bắt đầu sau khi PO nghiệm thu A, đóng task hợp lệ và cấp quyền riêng. Phase 5/6 nhận thiết kế đã nghiệm thu và kế hoạch kiểm đã duyệt. P4-AC-07 còn phần quyết định cấp phase sau task F.

## 18. Acceptance Criteria Verification

Phép rà dưới đây áp dụng cho **A.3 v1.0** và các sơ đồ, hợp đồng, bảng truy vết trong chính bản này. Kết quả là bằng chứng thiết kế cho Reviewer. Quyết định nghiệm thu từng AC thuộc PO.

| Điều kiện AC | Phép kiểm và bằng chứng thực tế | Kết quả AI · GAP | Phần Reviewer / PO |
|---|---|---|---|
| A-AC-01 · scope | §5–8. Lần từng nguồn và hai vai trò qua C1/C6 tới bốn đầu ra. 2/2 nguồn, 2/2 vai trò, 4/4 output. | Đủ đường ở cấp thiết kế. Chưa có UI chạy. | Reviewer kiểm actor/owner. PO dùng U1–U5. |
| A-AC-02 · giao tiếp | §5–8. Đối chiếu ID, hướng từng cạnh với hợp đồng và nhánh lỗi, K/R/E/L. 16/16 cả hai chiều, 7 ngoài và 9 trong. | Đủ hợp đồng tĩnh. Chưa có integration test. | Reviewer kiểm nghĩa và lỗi. PO lần qua receipt và output. |
| A-AC-03 · phương án | §§12–13,17. So R1/R2 và S1/S2 qua mandatory gate rồi chín tiêu chí, tổ hợp và bàn giao. | Bảo toàn căn cứ A.1. Chi phí vận hành/benchmark chưa đo. | Reviewer đối chiếu trade-off. PO kiểm U6. |
| A-AC-04 · quyết định | §§1,12–13. Đọc hai dòng summary, hai mục DEC chi tiết và CHG-032. R1/S2 dùng thống nhất trong một deliverable. | Khớp lựa chọn, phạm vi và quyền A.3. | Reviewer đối chiếu ghi nhận. PO xác nhận giới hạn tại U6. |
| A-AC-05 · truy vết và ngoại lệ | §§10–11,15–16. Đối tập ID, tuple cả xuôi/ngược, loại T/G, trạng thái 4 finding/13 OQ với nguồn. | Coverage kiến trúc đạt. B/F còn mapping vật lý, 0/59 business actual. | Reviewer kiểm locator/grain. PO xem giới hạn U7. |
| A-AC-06 · walkthrough | §§18.1–18.4. Tra S1 và SC-15b theo đúng bản, thử đường Q1/O1/I2 và các ý định ghi. | Tự kiểm thiết kế đạt; cần Reviewer tự lần cả hai ca bắt buộc trên A.3. | Reviewer ghi version, vị trí và kết quả. PO kiểm ý nghĩa qua U1–U5. |
| A-AC-07 · HUMAN UAT | §19. Kiểm đủ bảy dòng có vai trò, tình huống, thao tác, locator, bằng chứng và ô PO trống. | Phiếu sẵn sàng. HUMAN UAT chưa thực hiện, kết quả AC chờ PO. | Reviewer kiểm tính sử dụng. PO thực hiện và quyết định ở gate riêng. |

### 18.1. HU-01/S1 — truy ngược một cặp đủ căn cứ

**Đối chiếu A.3 §§4,7–11 với W trên giấy.** Locator cố định cho mọi bước là `DS-01/SC-00/v1`, scope `A-12`, kỳ 12/2026, `T = 2026-12-31T23:59:59+07:00`. Cột kết quả dưới đây là **đối chứng S1 đã freeze**, chưa phải kết quả chạy của S1 file-stack hoặc S2 SQLite-stack. [HU-01](phase_3_human_uat_and_handoff.md#L22) · [W membership và Results](phase_3_synthetic_verification_pack.md#L243)

| Bước · component/interface | Input và điều kiện | Điều lần được trên phương án |
|---|---|---|
| 1. Receipt · C1/C4 J01/J02/J07 | EV-010/nhận, EV-011/nhận đúng bản và K | Hai lần nhận theo phía, digest và bản khai riêng. [Manifest](phase_3_synthetic_verification_pack.md#L11) |
| 2. Raw · C1/C4 J07/J08 | I/2 `I-0417`, P/5 `P-0151`; giữ nguyên reference `0012` | Tra ngược về record logic của đúng bản, giữ byte/literal của cả hai |
| 3. Evidence · C1/C2 J03/J07/J08 | EV-012/hệ, EV-013/g.2 và l.2, EV-014/g.5 và l.5, EV-015/x.2 và EV-016/x.5 | Chỉ ra riêng căn cứ hệ mã, danh tính, sáu literal nguyên vẹn và sự kiện |
| 4. Identity/Candidate · C2 J08/J09 | Đủ H, các chứng cứ gốc/nguyên vẹn/sự kiện cho từng phía | W ghi I/2 → G-I-0417 → CI2, P/5 → G-P-0151 → CP5 |
| 5. Unit · C2 J09 | Đúng tập Candidate của snapshot | Unit S1 có `{CI2, CP5}`, cặp 1:1 trong phạm vi. Có đường ngược về cả hai |
| 6. Sáu chiều · C3 J09/J10 | EV-020/m.2, EV-021/m.5 cho gross; EV-030/s.2, EV-031/s.5 cho status; EV-022/t.2, EV-023/t.5 cho mốc | W ghi SUCCESS/SUCCESS, gross 100000/100000 VND, Δ=0, ngoài cầu nối, Δt=0 giây trong ngưỡng. Bằng tiền riêng lẻ chưa đủ để kết luận |
| 7. Outcome/basis/reason · C3 J10 | Phải đủ các chiều cho nhánh trực tiếp | DT-D-06 → `RECONCILED`, basis trực tiếp. Đối chiếu Exception List W không thêm reason cho S1 |
| 8. Snapshot · C4 J10/J11 | Assessment dẫn về cùng source/evidence versions và K | Bản chốt đầu đọc lại được với member/locator trên. W là đối chứng, không được truyền vào J08 |
| 9. Contribution · C5 J11/J12 | S1 có tư cách contribution theo DEC-007 | S1 thuộc tử số KPI-02 theo HU-01. Chưa suy rộng sang việc tính lại toàn Summary |
| 10. Results/Summary · C4/C6 J13/J14 | Nhân viên yêu cầu đúng K | Results dẫn outcome/basis; Summary cho mở contribution của S1 |
| 11. Drill-down · C6/C4 J04/J06/J13/J14 | Chọn contribution/Unit rồi phiếu | Quay lại hai occurrence và từng item ở bước 2–3. Nếu bỏ H hoặc bằng chứng sự kiện, đường giải thích chỉ ra phép so phụ thuộc bị giữ mở |

Ở bước 6, Matching ghi một cặp, Duplicate giữ hai gốc theo phía và các occurrence đã chứng minh nguyên vẹn. Source Status, Amount, Fee/Adjustment và Timing dùng các mục chứng từ ghi trong bảng. C6 cho xem cùng K khi quay từ Summary về Results rồi mở Source Traceability.

### 18.2. SC-15b/v1 — thiếu cả nguồn P

**Đã tự rà nhánh thiếu nguồn.** Scope `A-12/SC-15b`, kỳ 12/2026 và T theo manifest của view. Catalog ghi chọn dòng cha I/2; bản I đã nhận, **toàn bộ bản P vắng**, chưa có phiếu xác nhận kỳ rỗng. Dòng oracle cho SC-15b chỉ xác định **1/2 nguồn, công bố phần đã nhận, B toàn kỳ chưa đủ căn cứ**. [Input SC-15b](phase_3_synthetic_verification_pack.md#L222) · [Expected SC-15b](phase_3_synthetic_verification_pack.md#L375)

| Bước · component/interface | Quan sát trên hợp đồng thiết kế |
|---|---|
| Nhập · C1 J01/J03/J07 | Lưu raw và receipt I của view. Khai báo nguồn dự kiến gồm I/P. J02 không có bản giao, không tạo receipt P |
| Kiểm kê · C4/C2 J08/J09 | DQ-01.1 so hai phía dự kiến với bản thực nhận. Giữ locator I của view và đường về dòng cha. P mang trạng thái thiếu nguồn, khác với header-only hoặc kỳ trống đã xác minh |
| Đánh giá · C2/C3 J09/J10 | Không tạo P/record/mốc giả. Những phép so cần cặp và chứng từ P phải giữ mở hoặc ngoài miền theo điều kiện từng phép. Duy trì raw, ledger, lý do và phạm vi đã rà. Oracle của ca không cấp thêm expected outcome chi tiết |
| Tổng hợp · C4/C5 J11/J12 | Coverage nguồn quan sát được là **1/2**. Có thể hiển thị phần I đã nhận với nhãn scope/version. Business Summary giữ **B toàn kỳ chưa đủ căn cứ**; không thay B bằng 0 |
| Người dùng · C6 J13/J14/J15 | Người xem đi từ nhãn phần đã nhận hoặc lý do hoãn về inventory, khai báo cần P và receipt I của đúng K. Export phải giữ cùng nhãn/giới hạn. Không phát sinh số tiền, KPI hoặc số Unit mới dưới danh nghĩa expected của SC-15b |

### 18.3. Q1/O1 và đối chứng SC-19a/v1

Đối chứng dùng **DS-01/SC-00/v1**, scope `A-12`, kỳ tháng 12/2026, `T = 2026-12-31T23:59:59+07:00`. Theo FM-A-28, một đối tượng phạm vi riêng được nhận diện bằng chứng từ và những vị trí nguồn mà chứng từ dẫn tới. Theo BR-D-03, C3 xét **DT-D-02** khi đã xác nhận ngoài phạm vi, rồi **DT-D-01 nhánh phạm vi** khi tư cách còn mở. Nhánh DT-D-01 này khác nhánh fallback cho tổ hợp trong phạm vi. [Source Specification §5](phase_3_source_specification.md#L53) · [FM-A-27/28](phase_3_field_mapping.md#L151) · [BR-D-03](phase_2_business_rules.md#L482) · [DT-D-02/01](phase_2_decision_table.md#L116)

| Điểm truy | Q1 | O1 |
|---|---|---|
| **Raw và căn cứ → C2** | Receipt I `EV-010` → `I/10`, gốc `G-I-0311`. `EV-070/tiếp` đưa đích danh dòng này vào danh sách đánh giá phạm vi. Chủ I chưa xác định được đây là giao dịch chi tiết hay tổng lô. | Receipt P `EV-011` → `P/10`, gốc `G-P-0171`. `EV-071/kê` xác nhận đây là tổng lô ngày 02/12, trị giá 300000 VND. |
| **J09 → J10 · Reconciliation Results** | Đối tượng Q1, Candidate `∅`, scope Q. `DT-D-01` → `INCONCLUSIVE`. Basis là bản chất đối tượng còn mở. `I/10.amount` giữ literal `10O000`. Δ ngoài miền. | Đối tượng O1, Candidate `∅`, scope O. `DT-D-02` → `OUT_OF_SCOPE`. Basis là chứng từ xác nhận tổng lô ngoài phạm vi giao dịch chi tiết. Δ ngoài miền. |
| **Exception List** | Q1 thuộc Review Population. Một primary `A_VALUE` tại `I/10.amount`, dẫn `EV-013/g.10` và `EV-070/tiếp`. Q1 nằm ngoài Confirmed Exceptions. | O1 trình riêng theo scope O, ngoài cả Review Population và Confirmed Exceptions. Oracle không ghi reason cho O1. |
| **Source Traceability** | Từ Q1 trở về chứng từ phạm vi, phiếu gốc, ô amount, record và receipt I. Từ `I/10` đi qua chứng từ tới đúng Q1. | Từ O1 trở về `EV-071/kê`, record và receipt P. Từ `P/10` đi qua cùng mục chứng từ tới đúng O1. |
| **J11 → J12 · Business Summary** | Q1 đóng góp một Unit vào Q, Ω và `Uq`, ngoài mẫu I. Lỗi amount dẫn về đúng vị trí rà, không góp một số tiền giao dịch. | O1 đóng góp một Unit vào O và Ω, ngoài mẫu I. 300000 VND trình riêng là số tiền tổng lô quan sát được, ngoài tổng tiền giao dịch KPI-08. |

**Đối chiếu hai sổ.** Sổ raw có hai header riêng, 16 occurrence đã gán và hai occurrence chưa gán `{I/10, P/10}`. Hai tập rời nhau và phủ đủ 18 occurrence dữ liệu. Sổ Unit có **Ω = 10**, gồm tám cặp trong I, một đối tượng Q và một đối tượng O. Cả Q1 và O1 đều có căn cứ nhận diện riêng. Không tạo Candidate giao dịch hay reason phía thiếu cho hai đối tượng. Phép kiểm ngược trong frozen pack cũng cho trường hợp SC-19a/v1 với `I/2` chưa gán và thiếu chứng từ nhận diện đối tượng phạm vi riêng. Khi đó `I/2` chỉ ở sổ raw/DQ, chưa sinh Unit, outcome, reason hoặc contribution theo Unit. [Oracle Q1/O1 và sổ raw](phase_3_synthetic_verification_pack.md#L257) · [Đối chứng I/2](phase_3_synthetic_verification_pack.md#L404)

**Đối chiếu công bố.** Với SC-00/v1, hai receipt cho coverage nguồn 2/2. KPI-01 giữ `I/Q/O = 8/1/1`. KPI-03 có mẫu I và kết quả `6/8`. KPI-06 giữ riêng `Uᵢ/I = 1/8` và `(Uᵢ+Uq)/Ω = 2/10`. Confirmed Exceptions là `{X1}`, Review Population là `{X1,U1,Q1}`. Với SC-15b/v1, coverage chỉ 1/2. C5 ghi phần quan sát được và hoãn B toàn kỳ. Kiểm tra Q1/O1 là đối chiếu thiết kế với expected đã freeze. Hai walkthrough bắt buộc vẫn là **HU-01/S1** và **SC-15b/v1**. [Oracle và sổ contribution](phase_3_synthetic_verification_pack.md#L311) · [DQ về nguồn thiếu](phase_3_data_quality_and_lineage.md#L45)

Riêng **SC-19a/v1**, sổ raw có hai vị trí, G={P/2}, U={I/2}. Tại C2/J09, I/2 có phiếu hold nhưng thiếu căn cứ quy thuộc. C3/J10 chỉ đánh giá UP={CP2}. Trong Results, UP theo DT-D-04; Reason M_NO_I thuộc UP trong tập được ký phân bổ đã rà. Exception List giữ UP để rà và Source Traceability giữ I/2, G-I-0417, phiếu hold và chủ I. C4/C5 J11/J12 ghi coverage file 2/2, gán 1/2. I/2 chưa góp vào tổng I gross hoặc KPI theo Unit; Summary chỉ trình phần đã rà tại T và hoãn số toàn kỳ phụ thuộc phân bổ. C6 giữ cùng giới hạn trong export. Đối chứng này chỉ áp dụng cho SC-19a/v1.

### 18.4. Bảy kiểm tra idempotency ở cấp thiết kế

| Locator | Đường quan sát trên hợp đồng §8–9 | Kết quả đối chiếu trên giấy |
|---|---|---|
| ID-1 · Double-submit | C6/C1/C4 · J04/J16/J07. Gửi hai lần cùng request và cùng gói. | Một receipt hoặc trạng thái đang ghi. Payload khác với cùng request trả xung đột. |
| ID-2 · Streamlit rerun | C6/C4 · J06/J13/J14. Đổi bộ lọc hoặc mở lại tab; tra request. | Đọc lại trạng thái bền vững. Số receipt, run và contribution giữ nguyên. |
| ID-3 · Mất phản hồi sau chốt | C1/C4/C6 · J07/J06/J13. Tra request sau khi đã commit. | Trả cùng receipt hoặc snapshot đã chốt. |
| ID-4 · Retry sau lỗi | C4 · J06/J08/J10. So manifest và tình trạng writer trước khi cho thử lại. | Cùng request/run, attempt mới sau khi attempt cũ dừng an toàn; lịch sử lỗi còn đọc được. |
| ID-5 · Hai lần giao cùng digest | C1/C4 · J16/J07. Tra căn cứ phân biệt hai lần giao thực. | Hai receipt nếu có hai lần giao đã xác định, raw/locator mỗi lần còn truy được. |
| ID-6 · Đánh giá mới, input cũ | C6/C4 · J04/J06/J13. Xác nhận ý định mới và chọn manifest đã dùng. | Request/run và version riêng, có predecessor thích hợp; dùng lại receipt đã có. |
| ID-7 · Lỗi giữa assessment và contribution | C3/C4/C5 · J10/J11/J12/J13. Dừng ở sau J10 rồi đọc view. | Attempt dở được giữ riêng. Bản chốt trước còn nguyên, không thấy Results mới đi với contribution cũ. |

Cả bảy kết quả trên là đối chiếu hợp đồng. E còn phải thiết kế fault injection và kiểm thực thi sau khi có phần mềm. Các walkthrough không tạo business actual.

## 19. HUMAN UAT Evidence

Phiếu đọc thiết kế A.3 v1.0 sau ChatGPT Deliverable Review và quyền HUMAN UAT của PO. PO ghi kết quả quan sát, nhận xét và quyết định tại gate được cấp quyền.

| UAT | Vai trò | Mục tiêu · tình huống | Thao tác đọc và locator A.3 | Bằng chứng PO cần quan sát | Kết quả PO | Nhận xét PO |
|---|---|---|---|---|---|---|
| U1 | Nhân viên đối soát | Nhập hai nguồn cùng khai báo và evidence · HU-01 | Theo J04/J16/J07 rồi J06/J13/J14 ở §§5,8,18.1. Mở I/2 và P/5. | Receipt từng phía, byte, literal 0012, item/issuer và locator đúng bản. | | |
| U2 | Nhân viên đối soát | Xác định ai áp BR và lập Results cho S1 | Từ Unit ở §18.1 theo J09/J10 về sáu chiều và DT-D-06 tại §§9–10. | Hai Candidate, một Unit, một outcome/basis trực tiếp, evidence riêng theo chiều. | | |
| U3 | Nhân viên đối soát | Truy thành viên của KPI trong Summary | Chọn KPI-02 của S1; tra §11, §18.1, theo J11/J12 và quay về cùng K. | Tử, mẫu, member và phiên bản của đúng quần thể. | | |
| U4 | Chuyên viên rà ngoại lệ | Rà Q1 trong Exception List | Mở §18.3 rồi theo J15/J13/J10 đến EV-070/tiếp, EV-013/g.10 và I/10.amount. | Review Population, primary A_VALUE, đúng một vị trí, issuer, claim, hiệu lực và raw. | | |
| U5 | Cả hai vai trò | Thiếu P trong SC-15b hoặc thiếu phiếu cho một chiều | Theo §§10,18.2 từ J08 đến J12 rồi J14/J15; đối chiếu DQ-01.1 và DQ-01.2. | Coverage 1/2, giữ phần độc lập, B toàn kỳ bị hoãn, nhãn UI và export. | | |
| U6 | BA/PO | Kiểm căn cứ R1 và S2 | Mở hai mục quyết định §§12–13 và theo link đến hai quyết định PO. | Hai phương án mỗi DEC, gate và chín tiêu chí, lựa chọn, phạm vi, người/ngày duyệt. | | |
| U7 | BA/PO | Kiểm handoff và giới hạn | Theo §§15–17,20 từ REV-003E-09 và OQ-F-11 tới owner, task nhận và điều kiện mở lại. | 4 finding, 13 OQ, phần E/F cần kiểm, ngoại lệ Phase 3 và gate sang B. | | |

**Quyết định nghiệm thu của PO** ____________________

## 20. Limitations & Deferred Decisions

Thiết kế dùng DEC-001–010 và dữ liệu synthetic theo scope hiện hành. Bốn finding, mười ba OQ cùng giới hạn oracle ở §§15–16 tiếp tục ràng buộc B–F. Trạng thái phần mềm, backup/restore, crash recovery, round-trip vật lý, export và hiệu năng là NOT_VERIFIED. Bản trình chưa có kết quả HUMAN UAT hoặc nghiệm thu P4-AC-01.

**DEFERRED.** Phiên bản Python/Streamlit, package, schema/migration, kiểu vật lý cho ID/VND/timezone, cách cấu hình SQLite, giao thức backup, công cụ testing, thiết kế màn hình và NFR định lượng thuộc các task/phase tiếp theo. PostgreSQL/external database, REST API riêng, React/Next.js, Docker, cloud, BI ngoài (Power BI/Tableau) và microservices nằm ngoài Demo MVP hiện tại. Chỉ PO quyết định đổi scope hoặc stack.
