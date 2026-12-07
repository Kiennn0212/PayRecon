# PayRecon — Phạm vi Demo MVP theo KH8

**PO đã nghiệm thu tài liệu TASK-001C · Giai đoạn 1 `APPROVED / DONE` · 08/12/2026.** Phạm vi nghiệm thu là bản phạm vi Demo MVP theo DEC-001. Việc kiểm chứng sản phẩm và nghiệp vụ thực địa thuộc các bước sau.

## 1. Bối cảnh nghiệp vụ

Trong demo, đơn vị vận hành có hai cách ghi nhận cùng hoạt động thanh toán: giao dịch nội bộ và giao dịch phía đối tác. Cả hai nguồn đều giả lập. PO chọn bối cảnh này để có thể kiểm thử độc lập và xây dựng portfolio BA/DA.

## 2. Vấn đề nghiệp vụ

Nhân viên đối soát cần nhận ra khoản nào có đủ căn cứ để báo kết quả và khoản nào còn cần rà soát. Khi hai phía ghi nhận khác nhau hoặc một phía thiếu ghi nhận, chuyên viên cần thấy bằng chứng hiện có trước khi giải thích chênh lệch.

## 3. Mục tiêu nghiệp vụ

PO có thể tái hiện một tình huống và lần từ hai nguồn đến kết quả hoặc lý do cần rà thêm. Bản demo cho thấy cách phân tích vấn đề, kiểm tra bằng chứng và trình bày kết quả phục vụ mục tiêu học tập BA/DA.

## 4. Người dùng và các bên liên quan

Nhân viên đối soát xem kết quả từng khoản. Chuyên viên rà soát ngoại lệ xem khoản cần tra và căn cứ đi kèm. Cả hai là vai trò mô phỏng. BA/PO đóng vai người dùng để rà nghiệp vụ. PO quyết định nghiệm thu.

## 5. Nhu cầu nghiệp vụ

Theo phần KH8 của TASK-001A, người dùng cần nhìn được ghi nhận ở mỗi phía, nhận diện khoản còn treo và biết căn cứ nào cần tra lại. Bước bàn giao cuối kỳ trong 001A là giả thuyết. DEC-001 duyệt nhu cầu tổng hợp kết quả cho demo, còn cách bàn giao ở đơn vị thực tế vẫn mở.

## 6. Phạm vi MVP

Một tình huống đối soát giao dịch nội bộ với đối tác thanh toán, dùng nguồn đối tác giả lập ở cấp từng giao dịch. Phạm vi kết thúc ở kết quả đối soát, ngoại lệ cần rà, bằng chứng nguồn và bản tổng hợp.

## 7. Trong phạm vi

Sử dụng cặp nguồn giả lập đã duyệt, đối chiếu ở mức giao dịch và trình bày bốn đầu ra tại mục 10 để BA/PO kiểm tra lại.

## 8. Ngoài phạm vi

Để sau việc đối soát đơn hàng–tiền về theo ĐH16, pilot tại cửa hàng, tích hợp ngân hàng hoặc cổng thanh toán thực tế, xử lý quyết toán phức tạp, thực hiện thanh toán hoặc hoàn tiền và quản lý đầy đủ vòng đời tra soát ngoại lệ. ĐH16 là định hướng phát triển chưa có cam kết triển khai.

## 9. Năng lực nghiệp vụ

Nhân viên xem kết quả của một khoản và đối chiếu lại với nguồn. Chuyên viên nhận diện khoản cần tra, xem căn cứ hiện có và chỉ ra điều còn thiếu. BA/PO xem kết quả tổng hợp rồi quay lại các khoản liên quan để kiểm tra.

## 10. Đầu ra nghiệp vụ

Bốn đầu ra của demo gồm kết quả đối soát, danh sách ngoại lệ, khả năng truy vết về nguồn và tổng hợp kết quả nghiệp vụ. Mục 16 ghi người sử dụng, nhu cầu và căn cứ phê duyệt cho từng đầu ra.

## 11. Điều kiện thành công và tiêu chí nghiệm thu cấp phạm vi

Điều kiện PO đã duyệt là tái hiện được tình huống và truy từ hai nguồn tới kết quả hoặc lý do cần rà thêm. Khi review phạm vi, PO kiểm tra đủ hai vai trò mô phỏng, hai nguồn, bốn đầu ra và sáu nội dung để sau. Khi nghiệm thu demo về sau, BA/PO có thể lần theo một kết quả, kiểm tra bằng chứng của một ngoại lệ và đối chiếu bản tổng hợp với các khoản liên quan. Trường hợp thiếu ghi nhận ở một phía, bằng chứng cần cho thấy phía nào còn thiếu. Việc xác định nguyên nhân gốc và giải quyết mọi ngoại lệ nằm ngoài điều kiện thành công.

## 12. Giả định và ràng buộc

Cấp từng giao dịch của nguồn đối tác là giới hạn do PO chọn cho demo. Mức chi tiết của chứng từ thực tế vẫn chưa xác minh. Chỉ dùng dữ liệu giả lập, bảo toàn mã giao dịch dạng chuỗi, giá trị VND chính xác và căn cứ truy vết theo quy ước dự án.

## 13. Phụ thuộc

TASK-001C dựa trên phân tích tài liệu của 001A, so sánh phương án của 001B và quyết định DEC-001. Cách xử lý và tính toán chi tiết còn phụ thuộc DEC-002–DEC-007. Cấu trúc và công nghệ còn chờ DEC-008–DEC-009.

## 14. Câu hỏi mở

BA/PO cần làm rõ ở các bước sau: bằng chứng nào đủ cho từng kết quả, thông tin nào giúp chuyên viên tiếp tục rà và bản tổng hợp cần trình bày điều gì. Sáu nhóm câu hỏi gốc tại 001A vẫn lưu để tra cứu. Phạm vi demo đã xác định cấp nguồn và người rà mô phỏng. Vai trò, chứng từ và cách bàn giao tại đơn vị thực tế vẫn là câu hỏi mở.

## 15. Rủi ro

Một ngoại lệ có thể bị hiểu thành kết luận về nguyên nhân. Khi review, PO kiểm tra người dùng phân biệt được điều quan sát thấy với điều cần xác minh. Người xem portfolio cũng có thể suy rộng kết quả demo sang đối tác thật. Bối cảnh mô phỏng và giới hạn nguồn cần xuất hiện cùng kết quả trình diễn.

## 16. Truy vết yêu cầu

| Đầu ra theo DEC-001 | Người dùng và nhu cầu tại TASK-001A, phần KH8 | Căn cứ tại DEC-001 ngày 08/12 |
|---|---|---|
| Kết quả đối soát | Nhân viên cần nhìn hai phía để biết khoản nào còn phải tra. Xem As-Is bước 1–2. | Đầu ra “kết quả đối soát”, trên cặp nguồn nội bộ–đối tác giả lập. |
| Danh sách ngoại lệ | Chuyên viên cần tìm lại khoản chưa giải thích được. Xem bước 2–3 và câu hỏi 2. | Đầu ra “danh sách ngoại lệ”, cho phép nêu lý do cần rà thêm. |
| Truy vết về nguồn | Chuyên viên cần xem ghi nhận mỗi phía trước khi tìm nguyên nhân. Xem bước 3 và mục Điểm vướng. | Đầu ra “khả năng truy vết về dữ liệu nguồn” và điều kiện PO tái hiện tình huống. |
| Tổng hợp kết quả nghiệp vụ | Nhân viên cần bàn giao phần đã giải thích và khoản còn treo theo giả thuyết ở bước 4, câu hỏi 3. BA/PO rà trong vai mô phỏng. | Đầu ra “tổng hợp kết quả nghiệp vụ”. Hình thức và phép tính chi tiết còn mở. |

## 17. Nguồn tham chiếu

- Chỉ dẫn PO «PAYRECON — TASK-001B ACCEPTANCE / DEC-001 APPROVAL / TASK-001C IMPLEMENTATION», mục 1–5, ngày 08/12/2026. [Sổ quyết định, DEC-001](../project-management/decision_log.md#dec-001)
- Nhu cầu, giả thuyết KH8 tại 001A và so sánh phương án A tại 001B. [Bản phân tích nghiệp vụ](phase_1_business_analysis.md)
- Bối cảnh demo, mục tiêu và đầu ra tham khảo ở §1.1–1.3 và §2. [Kế hoạch KH8, bản local](../PayRecon_Implementation_Plan_2026.docx)
- Trạng thái, quyền nghiệm thu và quy ước dữ liệu. [Bảng trạng thái](../project-management/phase_status.md) · [Quy tắc dự án](../AGENTS.md)
