# PayRecon — Người dùng và hiện trạng đối soát

**PO đã nghiệm thu tài liệu · Giai đoạn 1 `APPROVED / DONE` · 08/12/2026.** Các nhãn `DRAFT` và DEC-001 `PROPOSED` bên dưới ghi thời điểm trình duyệt. [DEC-001 hiện hành](../project-management/decision_log.md#dec-001) phê duyệt phương án A. Các giả thuyết thực địa vẫn mở.

Tài liệu mô tả công việc của người đối soát trong hai bối cảnh để BA/PO kiểm tra từng luồng từ nguồn dữ liệu đến kết quả bàn giao. Mỗi luồng có câu hỏi về những bước chưa có bằng chứng thực tế.

**PO đã xác nhận.** Checklist Giai đoạn 0 ghi nhận kết quả TASK-000 đã nhận diện hai phạm vi 8 tuần và 16 tuần. Ngày 07/12/2026, PO duyệt kế hoạch Phase 1 và giao riêng TASK-001A. DEC-001 đến DEC-009 đang ở trạng thái `PROPOSED`. [Checklist, Giai đoạn 0](../project-management/phase_checklist.md#giai-đoạn-0) · [CHG-004](../project-management/change_log.md) · [Sổ quyết định](../project-management/decision_log.md)

**Cách đọc bằng chứng.** “Theo tài liệu” chỉ nội dung có thể tra tại mục được dẫn. “Giả thuyết” chỉ mô tả cần kiểm chứng, kể cả khi chính tác giả DOCX đưa ra mô tả đó. Các câu hỏi mở dành cho BA/PO. Hồ sơ đầu vào của task chưa có biên bản quan sát, phỏng vấn hay kết quả đối soát của một đơn vị cụ thể.

## KH8 — Giao dịch nội bộ và bảng đối tác thanh toán

**Bối cảnh và vấn đề.** Theo KH8 §1.1–1.3, đơn vị bán hàng hoặc vận hành có danh sách giao dịch của mình và bảng giao dịch hoặc bảng quyết toán do nhà cung cấp thanh toán lập. Người đối soát cần nhận ra giao dịch xuất hiện ở một phía, ghi nhận nhiều lần, hoặc có thông tin số tiền, trạng thái hay thời điểm khác nhau giữa hai bên. Hai CSV có cấu trúc biết trước là đầu vào mà KH8 đề xuất cho bản demo. Định dạng và mức chi tiết của chứng từ tại đơn vị thực tế còn mở.

**Người dùng và các bên liên quan.** KH8 §1.1 nêu người đối soát trực tiếp và chuyên viên kiểm tra ngoại lệ. Họ cần nhìn được ghi nhận của từng phía và biết khoản nào còn phải tra lại. Đơn vị bán hàng/vận hành giữ danh sách nội bộ, nhà cung cấp thanh toán là nguồn của bảng đối tác. Việc một người kiêm cả đối chiếu và tra soát, người có quyền yêu cầu chứng từ và người nhận kết quả cuối kỳ là các giả thuyết về phân công cần BA làm rõ.

### Luồng As-Is và kết quả hiện tại

KH8 §1.1 nêu bài toán, còn kế hoạch công việc tuần 1 yêu cầu vẽ quy trình thủ công. Bảng dưới đây dùng các vai trò và nguồn đó để dựng một luồng cần xác minh.

| Bước | Ai dùng thông tin nào và để làm gì | Kết quả tại bước và mức bằng chứng |
|---|---|---|
| 1. Nhận hai nguồn | Người đối soát nhận danh sách giao dịch nội bộ và bảng đối tác. | Có hai góc nhìn về giao dịch theo KH8 §1.1. Ai gửi, gửi theo kỳ nào và bảng đối tác chi tiết tới đâu là câu hỏi mở. |
| 2. Đối chiếu | Người đối soát tra ghi nhận ở mỗi phía, xem khoản nào cần kiểm tra tiếp vì thiếu dòng tương ứng hoặc thông tin khác nhau. | KH8 §1.1 nêu nhu cầu nhận diện các trường hợp này. Cách đánh dấu từng khoản trong công việc thủ công là giả thuyết. |
| 3. Rà soát ngoại lệ | Giả thuyết: người đối soát hoặc chuyên viên quay về hai bản ghi, hỏi bên giữ chứng từ khi chưa giải thích được chênh lệch. | Có thể giải thích được một khoản hoặc phải để lại chờ trả lời. KH8 §1.1 nêu nhu cầu rà soát tiếp. Kênh trao đổi và thẩm quyền kết luận cần xác minh. |
| 4. Bàn giao | Giả thuyết: người rà soát chuyển phần đã giải thích và các khoản còn treo cho người chịu trách nhiệm cuối kỳ. | Đầu ra hiện tại cần kiểm chứng là dấu vết bàn giao từng khoản và tình trạng xử lý. Mẫu bàn giao, người nhận và điều kiện kết thúc kỳ chưa có bằng chứng. |

**Điểm vướng.** KH8 §1.1 cho thấy một chênh lệch có thể liên quan đến số tiền, trạng thái hoặc thời điểm. Người rà soát cần biết thông tin nào khác giữa hai bản ghi trước khi tìm nguyên nhân. Khả năng bảng đối tác chỉ thể hiện số tổng và việc phải chờ chứng từ là giả thuyết. KH8 §2 mô tả danh sách kết quả và ngoại lệ như đầu ra dự kiến của demo. Hiện chưa có mẫu đầu ra thủ công hoặc số đo thời gian của người dùng.

### Câu hỏi mở cho BA/PO

1. Ai nhận từng nguồn và ai trực tiếp đối chiếu? Bảng đối tác thể hiện từng giao dịch hay tổng của một lần quyết toán?
2. Với một tình huống minh họa giả lập mà hai phía ghi khác nhau, người rà soát sẽ xem chứng từ nào, hỏi ai và ghi câu trả lời ở đâu?
3. Cuối kỳ, ai nhận phần đã giải thích và phần còn treo? BA có thể mô tả hình thức bàn giao và dấu hiệu người nhận coi công việc đã xong không?

**Nguồn KH8.** §1.1 về bài toán và người rà soát, §1.2–1.3 về mục tiêu và dữ liệu demo, §2 về đầu ra dự kiến, §6 về công việc mô tả As-Is trong tuần 1. [Kế hoạch triển khai 8 tuần, bản local](../PayRecon_Implementation_Plan_2026.docx)

## ĐH16 — Đơn hàng và tiền về qua chuyển khoản hoặc QR

**Bối cảnh và vấn đề.** ĐH16 §1.1 và §3.1–3.3 đặt giả thuyết về cửa hàng nhận tiền qua chuyển khoản hoặc QR, quản lý đơn qua POS hoặc bảng tính. Người vận hành muốn biết đơn nào đã thu được tiền, khoản tiền về nào chưa gắn được với đơn và chỗ nào còn chênh giữa phải thu và thực nhận. Đây là bài toán mẫu cho hoạt động khảo sát.

**Người dùng và các bên liên quan.** Trong luồng giả định ở ĐH16 §5.1, nhân viên bán hàng xuất danh sách đơn và kế toán tải sao kê để đối chiếu. Theo các chân dung ở §3.2, chủ shop cần biết đơn nào còn phải kiểm tra trước khi nhắc khách, kế toán cần chứng từ và lý do để lập báo cáo, quản lý chuỗi nhỏ quan tâm đến ngoại lệ còn mở theo cửa hàng. Ngân hàng là nguồn sao kê. Vai trò thực tế của chủ shop khi rà soát hoặc chốt kết quả cần BA xác nhận cho từng cửa hàng.

### Luồng As-Is và kết quả hiện tại

**Toàn bộ luồng dưới đây là giả thuyết khảo sát của ĐH16 §5.1.** Tài liệu yêu cầu vẽ lại theo cách làm của từng cửa hàng.

| Bước | Ai dùng thông tin nào và để làm gì | Kết quả tại bước cần kiểm chứng |
|---|---|---|
| 1. Tập hợp nguồn | Nhân viên bán hàng xuất danh sách đơn. Kế toán tải sao kê ngân hàng và đưa dữ liệu vào Excel. | Người đối chiếu có danh sách khoản phải thu và các dòng tiền về để tra. Nguồn xuất đơn cụ thể và quyền xem sao kê còn mở. |
| 2. Tra và đánh dấu | Kế toán dò thủ công mã, nội dung chuyển khoản hoặc số tiền rồi đánh dấu các dòng đã kiểm tra. | Có ghi chú hoặc dấu trên bảng làm việc. Ý nghĩa của dấu và căn cứ để coi một đơn đã thu đủ cần BA xác nhận. |
| 3. Làm rõ ngoại lệ | Theo §5.1, người xử lý trao đổi thủ công khi chưa rõ một khoản tiền thuộc đơn nào. Giả thuyết bổ sung: kế toán hỏi lại nhân viên bán hàng hoặc chủ shop. | Có thông tin bổ sung hoặc còn khoản chờ làm rõ. Ai trả lời và ai được quyết định trường hợp mơ hồ vẫn là câu hỏi mở. |
| 4. Tổng hợp | Kế toán tổng hợp kết quả sau khi tra cứu và trao đổi. | §5.1 kết thúc ở bước tổng hợp. Hình thức bảng tổng hợp, người nhận, cách giữ khoản còn treo và dấu hiệu chốt kỳ thực tế cần xác minh. |

**Điểm vướng và nhu cầu.** Theo problem statement mẫu ở §3.3, việc tìm thủ công một khoản thiếu, nhầm hoặc trùng có thể tốn thời gian. Khi nội dung chuyển khoản chưa giúp nhận ra đơn, người xử lý cần thêm chứng cứ trước khi báo chủ shop. Việc bước này xảy ra thường xuyên hay chiếm nhiều thời gian nhất vẫn là giả thuyết (§2.2, §3.4). Kết quả hiện tại được tài liệu hình dung là bảng đã đánh dấu và phần tổng hợp thủ công. Chưa có mẫu báo cáo, số liệu đo hoặc xác nhận của cửa hàng.

### Câu hỏi mở cho BA/PO

1. Tại cửa hàng đang mô tả, ai xuất danh sách đơn, ai được xem sao kê và ai trực tiếp đánh dấu kết quả? Các vai trò có do cùng một người đảm nhiệm không?
2. Với tình huống giả lập có tiền về nhưng nội dung chưa chỉ ra đơn, người đối chiếu tra tiếp ở đâu, hỏi ai và lưu câu trả lời như thế nào?
3. Khi kết thúc một kỳ, chủ shop hoặc kế toán dùng kết quả nào để quyết định nhắc khách? Ai có thể xác nhận một khoản đã xử lý và các khoản còn mở được bàn giao ra sao?

**Nguồn ĐH16.** §1.1 về khách hàng và nguồn, §2.2 về giả thuyết cần kiểm chứng, §3.1–3.4 về vai trò và nhu cầu, §5.1 về As-Is giả định, phụ lục C về câu hỏi khảo sát. [Báo cáo định hướng 16 tuần, bản local](../PayRecon_Bao_cao_dinh_huong_phat_trien_2026.docx)

## TASK-001B — Đề xuất phạm vi tại DEC-001

**DRAFT · DEC-001 PROPOSED · Chờ HUMAN UAT.** PO cần chọn đầu ra đầu tiên, người sử dụng và bằng chứng đủ để nghiệm thu. KH8 lấy một lần đối chiếu nội bộ–đối tác làm đơn vị trình diễn. ĐH16 lấy công việc kiểm tra đơn và tiền về của cửa hàng làm đối tượng kiểm chứng. Các mốc 8 và 16 tuần thuộc tài liệu tham khảo.

### Căn cứ và cách đọc

- **Theo KH8** (§1.1–1.3, §2, §6), demo dùng hai nguồn giả lập để trình diễn việc đối chiếu, nhận diện ngoại lệ và giải thích kết quả. Portfolio hướng đến người có thể xem lại tình huống và kiểm tra kết quả.
- **Theo ĐH16** (§1.1, §3.2, §4.2, §5.1, §11, §12.2), chủ shop và kế toán là người dùng dự kiến. Lộ trình đi từ tìm hiểu hiện trạng đến MVP rồi thử với người dùng. Phản hồi và quan sát khi người dùng tự thực hiện công việc là bằng chứng cần thu trong tương lai.
- **PO đã xác nhận** chất lượng phân tích tài liệu của 001A. **Giả thuyết còn mở** gồm mức chi tiết bảng đối tác, người dùng thực sự ở cửa hàng, quyền tiếp cận nguồn và cách bàn giao khoản treo. Sáu nhóm câu hỏi gốc ở phần 001A vẫn mở.
- **Nhận định mới, PROPOSED.** Bảng dưới đây diễn giải tác động của từng lựa chọn. Mức phức tạp là đánh giá định tính dựa trên số bối cảnh và phụ thuộc vào người dùng. Tất cả điều kiện thành công là đề xuất để PO cân nhắc.

### Bảng so sánh các phương án

| Tiêu chí | A · Demo theo KH8 | B · Hướng Pilot theo ĐH16 | C · Nối tiếp, đề xuất A trước B |
|---|---|---|---|
| Vấn đề nghiệp vụ | Hai bên ghi nhận giao dịch khác nhau, người đối soát cần tìm khoản phải tra lại. | Cửa hàng cần biết đơn nào đã thu tiền và khoản tiền về nào còn chưa rõ thuộc đơn nào. | Chặng 1 giải bài toán nội bộ–đối tác. Chặng 2 xem xét riêng bài toán đơn hàng–tiền về. |
| Người dùng và nhu cầu | Chuyên viên đối soát cần nhìn hai phía và giải thích khoản còn treo. | Kế toán cần căn cứ rà soát. Chủ shop cần biết đơn nào có thể nhắc khách. | Chặng 1 phục vụ chuyên viên. Chặng 2 cần xác minh người trực tiếp đối soát và người dùng kết quả tại shop. |
| Hai nguồn nghiệp vụ | Danh sách giao dịch nội bộ và bảng giao dịch/quyết toán đối tác, mô phỏng bằng hai CSV. | Danh sách đơn hàng và sao kê tiền về chuyển khoản/QR, mô phỏng bằng dữ liệu giả lập. | Dùng cặp nguồn A cho chặng 1. Chỉ xét cặp nguồn B khi PO mở chặng 2. |
| Đầu ra và phạm vi đề xuất | Một lần đối chiếu minh họa, có kết quả từng khoản và danh sách ngoại lệ truy được về hai nguồn. | MVP minh họa đơn đã thu, khoản chưa rõ và chứng cứ cần xem. Pilot sau đó thu nhận phản hồi về việc dùng kết quả trong công việc. | Bàn giao demo A độc lập. Nếu mở chặng 2, lập phạm vi và nghiệm thu đầu ra cửa hàng riêng. |
| Giá trị nghiệp vụ | Người xem kiểm tra được vì sao một khoản cần tra tiếp. | Có cơ hội kiểm chứng liệu kết quả có giúp người dùng quyết định kiểm tra lại đơn hoặc liên hệ khách. | Có đầu ra trình diễn sớm và một thời điểm rõ ràng để đánh giá giá trị của việc đầu tư tiếp. |
| Để sau | Kiểm chứng tại cửa hàng và xử lý quyết toán phức tạp. | Đối chiếu quyết toán đối tác, mở rộng nhiều cửa hàng và tích hợp ngân hàng. | Hoãn toàn bộ B trong chặng 1. Khả năng dùng lại kết quả A cần đánh giá theo nguồn B. |
| Phụ thuộc và độ phức tạp | Thấp hơn B nếu PO chấp nhận nguồn giả lập đủ chi tiết và chỉ định người rà kết quả. | Cao hơn A do phải xác nhận vai trò, khả năng mô tả hai nguồn, người tham gia và cách lấy phản hồi. | Cao nhất nếu thực hiện cả hai chặng vì cần hai cặp nguồn, hai lần xác định phạm vi và hai lần nghiệm thu. |
| Kiểm chứng và điều kiện thành công | PO lần theo một ca minh họa từ hai bản ghi tới kết luận hoặc lý do còn treo. Chỉ chứng minh được tình huống đã mô phỏng. | Người dùng được chỉ định tự rà một tình huống giả lập và giải thích quyết định xử lý. PO xem phản hồi cùng căn cứ đầu vào để nghiệm thu. | PO nghiệm thu A riêng. Trước B cần người dùng sẵn sàng tham gia, cặp nguồn có thể mô phỏng và chỉ dẫn rõ của PO cho chặng 2. |
| Giá trị học tập và portfolio BA/DA | Tình huống có thể tái hiện, từ vấn đề, dữ liệu đến kiểm tra ngoại lệ. | Bằng chứng về khảo sát, As-Is và UAT với người dùng nếu thực hiện được pilot. | Hai tình huống cho thấy cách điều chỉnh phạm vi và kiểm tra lại giả thuyết khi đổi nguồn. |
| Rủi ro và hạn chế | Demo dễ khiến người xem suy rộng sang hiệu quả thực địa. Bảng tổng theo lô có thể thiếu bằng chứng cho từng khoản. | Thiếu người dùng hoặc phản hồi khiến giá trị sử dụng vẫn là giả thuyết. | Dễ gộp hai phạm vi hoặc mặc định demo đủ dùng cho shop. Chặng 2 có thể cần làm lại phần phân tích. |
| Người nghiệm thu đề xuất | PO nghiệm thu demo, chuyên viên hoặc BA do PO chỉ định rà tình huống. | Kế toán hoặc chủ shop được chỉ định xác nhận trải nghiệm, PO quyết định nghiệm thu. | PO nghiệm thu từng chặng, chỉ định người rà demo ở A và đại diện cửa hàng ở B. |
| Câu hỏi còn mở | Bảng đối tác ở cấp nào? Ai nhận ngoại lệ và xác nhận demo đủ bằng chứng? | Ai có thể tham gia, xem nguồn và xác nhận một kết quả giúp họ xử lý đơn? | Đầu ra nào kết thúc chặng 1? Ai cung cấp căn cứ mở chặng 2 và khi nào PO xem xét lại? |

### Sáu nhóm câu hỏi của TASK-001A ảnh hưởng đến đâu?

Số thứ tự dưới đây dẫn đến từng mục trong hai danh sách câu hỏi gốc. Cột giữa nêu phần có thể làm thay đổi DEC-001. Cột cuối chỉ ra chi tiết có thể làm rõ sau khi chọn phạm vi.

| Nhóm gốc | Ảnh hưởng đến DEC-001 | Chi tiết cho giai đoạn sau |
|---|---|---|
| KH8 · 1 | Người đối chiếu và cấp chi tiết của bảng đối tác quyết định demo có giải thích được từng khoản hay chỉ mô tả được một lô. | Đặc tả trường và cấu trúc nguồn ở Phase 3. |
| KH8 · 2 | Nếu đầu ra cần kết luận nguyên nhân, PO cần biết có loại chứng từ nào. Nếu thiếu, cân nhắc đầu ra là danh sách cần tra soát. | Làm rõ cách xử lý ngoại lệ ở Phase 2 và liên kết chứng từ ở Phase 3. |
| KH8 · 3 | Người nhận khoản treo và dấu hiệu đủ để bàn giao xác định đầu ra, người nghiệm thu A hoặc chặng 1 của C. | Chi tiết mẫu bàn giao và tình huống UAT sau khi có phạm vi. |
| ĐH16 · 1 | Vai trò thực tế, quyền xem sao kê và khả năng mô tả cả hai nguồn ảnh hưởng tính khả thi của B hoặc chặng 2 của C. | Xác minh định dạng nguồn và yêu cầu quyền truy cập ở các bước đặc tả, thiết kế. |
| ĐH16 · 2 | Chủ yếu ảnh hưởng bước sau. Chỉ cần PO phân định ở DEC-001 liệu đầu ra có bao gồm việc theo dõi khoản chưa rõ tới khi có trả lời. | Đặc tả luồng ngoại lệ, chứng cứ và cách ghi nhận phản hồi. |
| ĐH16 · 3 | Ai dùng kết quả để nhắc khách và ai xác nhận khoản đã xử lý quyết định người dùng, đầu ra và người rà pilot. | Làm rõ bàn giao cuối kỳ và xây dựng tình huống nghiệm thu chi tiết. |

### Đề xuất trình PO

**Ưu tiên A nếu mục tiêu đầu tiên là một demo có thể kiểm tra độc lập.** KH8 đã mô tả cặp nguồn và đầu ra trình diễn. Hồ sơ hiện có chưa xác nhận người tham gia pilot. A giúp PO đánh giá sớm khả năng giải thích ngoại lệ, đổi lại giá trị tại cửa hàng vẫn cần kiểm chứng. Nếu mục tiêu ưu tiên là bằng chứng sử dụng tại shop và có người tham gia phù hợp, B có lợi thế hơn. C phù hợp khi PO muốn giữ cả hai mục tiêu, chấp nhận chi phí phân tích lại và quy định rõ điều kiện mở chặng 2.

**Điểm cần PO xác nhận trước TASK-001C.** Chọn A, B hoặc C, nêu lý do, người dùng, cặp nguồn, đầu ra đầu tiên, phần hoãn và người nghiệm thu. Nếu chọn C, ghi thứ tự và điều kiện xem xét chặng sau. Nếu thiếu bằng chứng có thể đổi lựa chọn, ghi câu hỏi cần trả lời, người cung cấp và thời điểm xem xét lại. Việc nghiệm thu 001B và quyết định DEC-001 có thể diễn ra ở hai thời điểm riêng.

### Mẫu ghi nhận DEC-001 để PO điền

| Trường | Nội dung chờ PO |
|---|---|
| Quyết định / ngày / người duyệt | DEC-001 · [quyết định của PO] · [ngày] · [người duyệt] |
| Phương án và căn cứ | [A/B/C hoặc hoãn] · [lý do, bằng chứng, đánh đổi được chấp nhận] |
| Phạm vi áp dụng | [người dùng] · [cặp nguồn] · [đầu ra đầu tiên] · [phần để sau] |
| Nghiệm thu | [ai rà nghiệp vụ] · [ai nghiệm thu đầu ra] · [dấu hiệu đủ để nghiệm thu] |
| Điều kiện và phần còn mở | [giả thuyết, ảnh hưởng, người xác minh] · [thứ tự và điều kiện mở chặng sau nếu chọn C] |
| Bằng chứng quyết định | [tham chiếu chỉ dẫn chính thức của PO] · [mốc xem xét lại nếu hoãn] |
