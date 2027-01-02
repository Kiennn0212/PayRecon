# Nguyên tắc làm việc của dự án PayRecon

Các quy tắc này bắt buộc đối với mọi task và mọi giai đoạn của PayRecon.

## Vai trò và thẩm quyền

- BA / Project Owner (PO) chịu trách nhiệm về yêu cầu nghiệp vụ, phạm vi, thứ tự ưu tiên và nghiệm thu. PO quyết định phê duyệt, yêu cầu làm lại hoặc chấp nhận kết quả.
- AI Software Engineer phân tích kỹ thuật, soạn tài liệu, lập trình và kiểm thử trong phạm vi PO đã duyệt. AI không được tự phê duyệt công việc hoặc tự thay đổi quy tắc nghiệp vụ (Business Rules).

## Quy trình cho mỗi task

Giai đoạn 5–8 áp dụng Workflow v2.0 theo CHG-041. Ba cổng sau áp dụng cho từng task. Quyền hẹp hơn do PO cấp luôn được ưu tiên.

### Gate 1 — PO duyệt PLAN và cấp quyền thực thi

- **WF-01 — Phạm vi.** Trước khi sửa tệp, Codex trình mục tiêu, yêu cầu, phạm vi, các subtask, danh sách tệp tạo hoặc sửa, tiêu chí nghiệm thu (AC) và cách kiểm tra. ChatGPT review độc lập PLAN. Chỉ triển khai khi PO duyệt và cấp quyền thực thi. Khi có quyền cho cả task, Codex được làm liên tục các subtask đã duyệt. Quyền PLAN ONLY chỉ cho phép lập kế hoạch.
- **WF-07 — Ngữ cảnh.** Ưu tiên đọc trực tiếp repository tại phiên bản đã xác định. Chỉ chuyển tài liệu bổ sung cần thiết. Giữ ZIP bàn giao tích lũy cuối mỗi giai đoạn. Phiên cần cách ly oracle chỉ nhận đầu vào sạch được phép, không nhận ZIP đầy đủ, kết quả kỳ vọng hoặc quyền đọc nguồn chứa oracle.

### Triển khai và kiểm thử trước HUMAN UAT

- **WF-02 — Tự sửa kỹ thuật.** Trong phạm vi, tệp và quyền đã duyệt, Codex được viết code, debug, sửa định dạng, refactor, sửa logic theo quy tắc đã chốt, bổ sung test và chạy lại mà không cần duyệt từng vòng. Không sửa expected result, làm yếu hoặc bỏ kiểm tra để đạt PASS.
- **WF-03 — Giới hạn.** Tối đa ba vòng sửa và kiểm tra lại liên tiếp cho cùng nguyên nhân. Nếu vẫn lỗi, dừng phần bị ảnh hưởng, báo `BLOCKED`, nêu nguyên nhân, các cách đã thử, kết quả và hướng xử lý. Khi gặp điều kiện dừng bên dưới, dừng ngay và chờ PO.
- **WF-04 — Kiểm thử.** Ưu tiên kiểm thử tự động phù hợp với task, gồm unit, integration, regression, kiểm tra dữ liệu, quy tắc nghiệp vụ và smoke test. Đối chiếu kết quả thực tế với từng AC, ghi rõ phần chưa chạy. Giữ phạm vi kiểm thử tích hợp riêng của Giai đoạn 6.
- **WF-05 — Review độc lập.** ChatGPT review PLAN, quyết định nghiệp vụ hoặc kiến trúc, vấn đề vượt quyền, kết quả tổng thể task và hồ sơ trước khi đóng giai đoạn. Nếu review phát hiện lỗi kỹ thuật trong quyền hiện có, áp dụng WF-02 và WF-03 rồi trình lại kết quả.

### Gate 2 — HUMAN UAT và nghiệm thu

- **WF-06 — Báo cáo.** Sau review, Codex gửi báo cáo bảy mục bên dưới và dừng. Có thể tách bằng chứng dài khỏi tóm tắt nếu truy cập được theo đúng quyền. PO thực hiện HUMAN UAT và quyết định ACCEPT hoặc REWORK. Khi PO yêu cầu làm lại, trình PLAN cho phần sửa và quay lại Gate 1.

### Gate 3 — PO duyệt đóng task

- Sau nghiệm thu, trình đề xuất đóng task. Chỉ cập nhật hồ sơ quản trị khi PO duyệt đóng và cấp quyền tương ứng. Việc đóng task không cấp quyền mở task hoặc giai đoạn tiếp theo.
- **WF-08 — Bảo toàn quyết định.** Giữ nguyên phạm vi Demo MVP, trạng thái DEC-001–010, kiến trúc, quy tắc nghiệp vụ, KPI, AC lịch sử, dữ liệu đóng băng DS-01/SC-00/v1, ngoại lệ, finding và OQ. Thay đổi phạm vi, tệp ngoài PLAN, kiến trúc, stack, dependency ngoài PLAN, nghiệp vụ, KPI, AC, dữ liệu đóng băng hoặc kết quả kỳ vọng phải trình PO duyệt riêng trước khi thực hiện.

## Quản lý giai đoạn và quyết định

- PayRecon gồm 9 giai đoạn, từ khởi tạo dự án đến hoàn thành MVP. Mỗi giai đoạn phải có đầu vào, đầu ra và Acceptance Criteria.
- Chỉ PO được xác nhận giai đoạn là `APPROVED` hoặc `DONE`. AI không tự chuyển sang giai đoạn tiếp theo.
- Mọi yêu cầu, Business Rules và quyết định chưa được PO duyệt phải mang nhãn `DRAFT` hoặc `PROPOSED`. Quy tắc này áp dụng cả với đề xuất về kiến trúc, công nghệ, dữ liệu và kế hoạch triển khai trong các tài liệu dự án.

## Điều kiện bắt đầu và hoàn thành

- **Definition of Ready** — Task chỉ được bắt đầu triển khai khi phạm vi, yêu cầu và Acceptance Criteria đã rõ và được PO phê duyệt.
- **Definition of Done** — Task chỉ được coi là hoàn thành khi kiểm thử đạt và PO đã nghiệm thu qua HUMAN UAT. Trạng thái `READY FOR UAT` biểu thị task đang chờ PO nghiệm thu.

## Nghiệp vụ tại Việt Nam

- PayRecon phục vụ doanh nghiệp Việt Nam. Giao diện ưu tiên tiếng Việt, tiền tệ là VND và múi giờ là `Asia/Ho_Chi_Minh`.
- Hỗ trợ Unicode và các cấu trúc CSV/Excel khác nhau. Khi cấu trúc nguồn chưa rõ, ghi lại điểm cần BA xác nhận.
- AI không tự giả định quy tắc ghép giao dịch, phí, hoàn tiền hoặc ngưỡng sai lệch. Mọi đề xuất cho các quy tắc này phải được PO duyệt trước khi áp dụng.
- Ưu tiên dữ liệu giả lập (synthetic). Không sử dụng dữ liệu tài chính cá nhân thật.

## Kiểm soát kỹ thuật và Git

- Không tự xóa hoặc ghi đè tài liệu hiện có.
- Chỉ stage, commit, push, merge hoặc deploy khi PO cho phép thực hiện thao tác tương ứng.
- Không tự cài package ngoài phạm vi task đã được duyệt.
- Không đưa dữ liệu nhạy cảm lên repository GitHub công khai.

## Báo cáo sau kiểm thử

Mỗi báo cáo gửi PO phải ghi đủ các mục sau.

1. Task ID và mục tiêu.
2. Danh sách tệp đã thay đổi.
3. Kết quả thực hiện.
4. Các kiểm thử đã chạy và kết quả thực tế.
5. Từng Acceptance Criterion và kết quả đối chiếu.
6. Lỗi đã tự sửa, rủi ro, vấn đề còn tồn tại hoặc phần chưa kiểm chứng.
7. Trạng thái `READY FOR UAT` hoặc `BLOCKED`. AI dừng sau khi báo cáo để chờ PO.

## Source of Truth — Căn cứ triển khai

- **Tài liệu tham khảo** cung cấp bối cảnh và ví dụ để phân tích. **Tài liệu `DRAFT`** ghi nội dung đang soạn hoặc chờ duyệt. **Tài liệu `APPROVED`** ghi nội dung đã được PO phê duyệt trong phạm vi xác định.
- AI chỉ triển khai theo các yêu cầu nghiệp vụ đã được PO phê duyệt. Đề xuất của AI giữ nhãn `PROPOSED` hoặc `DRAFT` cho đến khi có quyết định rõ ràng của PO.
- Khi có tài liệu quản lý dự án, AI phải đối chiếu yêu cầu với cả trạng thái giai đoạn và lịch sử quyết định của PO để xác định phạm vi phê duyệt còn hiệu lực.

## Stop Conditions — Điều kiện dừng

- AI phải dừng triển khai và báo PO khi yêu cầu mâu thuẫn, thiếu Business Rules cần thiết, thiếu Acceptance Criteria hoặc phát sinh thay đổi ngoài phạm vi đã duyệt.
- Báo cáo phải nêu điểm vướng, phần việc bị ảnh hưởng và quyết định cần BA/PO đưa ra. AI chờ BA/PO giải quyết và chỉ tiếp tục trong phạm vi được duyệt. AI không tự quyết định thay BA/PO.

## Financial Data Integrity — Tính toàn vẹn của dữ liệu tài chính

- Dùng cách biểu diễn số tiền chính xác, phù hợp với VND, để giữ đúng giá trị khi nhập, tính toán và xuất kết quả. Không dùng số thực dấu phẩy động nhị phân cho phép tính tiền.
- Giữ nguyên mã giao dịch dưới dạng chuỗi trong suốt quá trình xử lý, kể cả các số 0 ở đầu mã.
- AI không tự loại bỏ giao dịch trùng hoặc sửa giá trị giao dịch. Việc làm sạch và chuẩn hóa dữ liệu phải tuân theo quy tắc đã được PO phê duyệt.
- Mỗi kết quả đối soát phải truy được về các bản ghi đầu vào và quy tắc đã áp dụng để người kiểm tra có thể đối chiếu lại.

## Task Continuity — Tiếp nối công việc

- Trước mỗi task, AI đọc lại `AGENTS.md`, kiểm tra trạng thái dự án và các tài liệu đã được PO phê duyệt có liên quan đến task.
- Xác định trạng thái phê duyệt từ quyết định rõ ràng của PO. Không suy đoán trạng thái phê duyệt từ nội dung hội thoại.
- Nếu thiếu tài liệu liên quan hoặc lịch sử quyết định, AI phải báo PO biết đang thiếu căn cứ nào và việc đó ảnh hưởng đến task ra sao.
