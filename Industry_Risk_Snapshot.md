# Industry Risk Snapshot — Ngành Y tế / Symptom Checker / Health Assistant

## 1. Bảng Đánh Giá Rủi Ro Ngành (Industry Risk Snapshot)

| Câu hỏi | Mức độ (Low / Medium / High / Critical) | Vì sao? |
| :--- | :--- | :--- |
| **Nếu AI sai, có thể gây hại thể chất không?** | **Critical** | Nếu AI chẩn đoán sai triệu chứng (ví dụ nhầm nhồi máu cơ tim thành khó tiêu) hoặc đề xuất phác đồ tự điều trị nguy hiểm, bệnh nhân có thể trì hoãn cấp cứu dẫn đến tử vong hoặc biến chứng nặng. |
| **AI có ảnh hưởng đến quyết định hệ trọng không?** | **High** | AI hỗ trợ quyết định người bệnh có cần đi cấp cứu/bệnh viện hay không, có tự mua thuốc điều trị được không. Đây là các quyết định ảnh hưởng trực tiếp đến sức khỏe và tính mạng. |
| **Hệ thống có động tới dữ liệu nhạy cảm không?** | **Critical** | Ứng dụng y tế bắt buộc thu thập thông tin lịch sử bệnh lý, triệu chứng sinh học hiện tại, chẩn đoán hình ảnh và thông tin cá nhân (Protected Health Information - PHI) có độ nhạy cảm cực kỳ cao. |
| **Nếu sai, hậu quả có khó đảo ngược không?** | **Critical** | Tổn thương thể chất vĩnh viễn, tàn tật hoặc tử vong do trì hoãn can thiệp y tế hoặc điều trị sai hướng là những hậu quả hoàn toàn không thể đảo ngược. |
| **Nếu triển khai rộng, blast radius có lớn không?** | **High** | Nếu một ứng dụng symptom checker phổ biến gặp lỗi hệ thống (ví dụ hallucination hoặc bias trong mô hình), hàng vạn người dùng có thể nhận được lời khuyên y tế sai lệch cùng lúc, gây ra khủng hoảng sức khỏe cộng đồng hoặc làm quá tải hệ thống y tế thực tế. |
| **Có cần human review hoặc escalation không?** | **Critical** | Bắt buộc phải có cơ chế cảnh báo giới hạn của AI, đồng thời tự động đề xuất chuyển tuyến (escalation) gặp bác sĩ hoặc gọi cấp cứu ngay lập tức khi phát hiện các dấu hiệu nguy hiểm (red flags). |
| **Risk profile tổng thể của ngành** | **Critical** | Ngành Y tế có mức độ rủi ro tổng thể thuộc nhóm **Critical** do tác động trực tiếp và không thể đảo ngược tới tính mạng con người, kết hợp với độ nhạy cảm tối đa của dữ liệu sức khỏe. |

---

## 2. Đoạn Tổng Hợp Về Pattern Rủi Ro Của Ngành (Industry Risk Pattern Summary)

Mô hình rủi ro của nhóm ngành **Y tế (Symptom Checker / Health Assistant)** tập trung vào 3 pattern chính:
1. **Lạm dụng và quá tin tưởng (Over-reliance):** Người dùng có xu hướng coi AI như một bác sĩ thực thụ, bỏ qua các khuyến cáo y tế chính thống, dẫn đến trì hoãn việc tiếp cận dịch vụ y tế chuyên nghiệp (delayed intervention).
2. **Sai sót từ phía mô hình (Model Failures):** Sự cố thông tin sai lệch (`misinformation`), câu trả lời giả lập hoặc chẩn đoán không chính xác (`hallucination`), và việc thiếu dữ liệu ngữ cảnh bệnh nhân toàn diện dễ dẫn đến các lời khuyên y khoa gây hại (`harmful advice`).
3. **Rò rỉ dữ liệu nhạy cảm (Privacy Leak):** Do phải xử lý lượng lớn dữ liệu sức khỏe cá nhân nhạy cảm, bất kỳ sự cố rò rỉ dữ liệu nào cũng dẫn đến rủi ro pháp lý cực kỳ nghiêm trọng (vi phạm HIPAA, GDPR) và tổn hại uy tín nặng nề.

Do đó, bất kỳ giải pháp AI y tế nào cũng cần thiết lập cơ chế **Human-in-the-loop** ở mức cao nhất, có rào cản kiểm duyệt y khoa nghiêm ngặt trước khi trả kết quả cho người dùng.
