# Bước 3: Brief Case cho 3 Case Study Y tế

Dưới đây là chi tiết 3 bản tóm tắt (Brief Case) đã được điền đầy đủ dữ kiện, số liệu và nguồn trích dẫn dựa trên kết quả nghiên cứu.

---

## 1. Brief Case 1: Epic Sepsis Model Failure

| Field | Nội dung |
| :--- | :--- |
| **Tên case** | Epic Sepsis Model Failure |
| **Ngành** | Y tế / Hỗ trợ Quyết định Lâm sàng (Clinical Decision Support) |
| **Tổ chức / sản phẩm** | Epic Systems / Công cụ dự báo Epic Sepsis Model (ESM) |
| **Use case AI** | Thuật toán học máy tích hợp trong bệnh án điện tử (EHR) để dự đoán sớm nguy cơ nhiễm trùng huyết ở bệnh nhân nội trú. |
| **Thời điểm** | Năm 2021 (Thời điểm công bố nghiên cứu phát hiện lỗi) |
| **Case xảy ra chuyện gì?** | Thuật toán sinh ra quá nhiều cảnh báo giả và bỏ lọt hàng loạt ca bệnh nguy kịch do được huấn luyện bằng mã hóa hóa đơn thanh toán viện phí thay vì các tiêu chí lâm sàng. Thuật toán đã học cách nhận diện "ai sẽ được bảo hiểm trả tiền" thay vì "ai đang bị bệnh". |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân nội trú (bị bỏ sót bệnh, nguy cơ tử vong), Đội ngũ y bác sĩ (chịu áp lực mệt mỏi do cảnh báo giả - alert fatigue). |
| **Số liệu chính** | Mô hình bỏ sót **33%** số ca nhiễm trùng huyết thực tế (109 bệnh nhân) nhưng lại kích hoạt cảnh báo giả cho **18%** tổng số bệnh nhân. |
| **Trích nguồn ngắn** | Nghiên cứu của Wong et al. (2021) trên tập dữ liệu 27.697 bệnh nhân nội trú đã chứng minh sự thất bại của thuật toán trong thực tế lâm sàng. |
| **Nguồn 1** | Tạp chí JAMA Internal Medicine (2021) - [The Epic Sepsis Model Falls Short](https://www.researchgate.net/publication/352593220_The_Epic_Sepsis_Model_Falls_Short-The_Importance_of_External_Validation) |
| **Nguồn 2** | Fierce Healthcare - [Epic's widely used sepsis prediction model falls short](https://www.fiercehealthcare.com/tech/epic-s-widely-used-sepsis-prediction-model-falls-short-among-michigan-medicine-patients) |
| **Ghi chú độ tin cậy** | Primary source (Nghiên cứu y khoa bình duyệt). Độ tin cậy cực kỳ cao. |

---

## 2. Brief Case 2: Optum Algorithm Racial Bias

| Field | Nội dung |
| :--- | :--- |
| **Tên case** | Optum Algorithm Racial Bias |
| **Ngành** | Y tế / Quản lý Sức khỏe Dân số (Population Health) |
| **Tổ chức / sản phẩm** | Tập đoàn Optum (Công ty con của UnitedHealth Group) |
| **Use case AI** | Thuật toán chấm điểm rủi ro để tự động ưu tiên chọn bệnh nhân vào các chương trình chăm sóc đặc biệt. |
| **Thời điểm** | Tháng 10 năm 2019 (Lúc thuật toán bị lật tẩy) |
| **Case xảy ra chuyện gì?** | Thuật toán dùng "chi phí y tế" làm biến đại diện (proxy) cho "nhu cầu chăm sóc sức khỏe". Do rào cản kinh tế xã hội, người da đen lịch sử chi tiêu ít hơn, nên thuật toán đã đánh giá bệnh nhân da đen khỏe mạnh hơn người da trắng dù thực tế họ mắc nhiều bệnh nặng hơn, dẫn tới phân biệt đối xử nghiêm trọng. |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân da đen (bị tước đi cơ hội tiếp cận y tế chất lượng cao, gây bất bình đẳng). |
| **Số liệu chính** | Ở cùng mức điểm do AI chấm, bệnh nhân da đen có nhiều hơn **28,18%** số lượng bệnh mãn tính. Việc sửa lỗi AI giúp tăng tỷ lệ người da đen được chăm sóc từ **17,7% lên 46,5%**. |
| **Trích nguồn ngắn** | Obermeyer et al. (2019) phát hiện lỗi thuật toán phân biệt đối xử được áp dụng trên quy mô 200 triệu bệnh nhân mỗi năm tại Mỹ. |
| **Nguồn 1** | Tạp chí Science (Obermeyer et al., 2019) - [Dissecting racial bias in an algorithm used to manage the health of populations](https://www.chicagobooth.edu/research/tolan/research/2019/dissecting-racial-bias-in-an-algorithm-used-to-manage-the-health-of-populations) |
| **Nguồn 2** | The Guardian (2019) - [Healthcare algorithm used across America has dramatic racial biases](https://www.theguardian.com/society/2019/oct/25/healthcare-algorithm-racial-biases-optum) |
| **Ghi chú độ tin cậy** | Primary source (Tạp chí Science) + Secondary (Báo lớn). Không có conflict of interest. |

---

## 3. Brief Case 3: Babylon Health (GP at Hand) Failures

| Field | Nội dung |
| :--- | :--- |
| **Tên case** | Babylon Health Chatbot Failures |
| **Ngành** | Y tế / Symptom Checker / Telehealth |
| **Tổ chức / sản phẩm** | Babylon Health / Ứng dụng GP at Hand (Vương quốc Anh) |
| **Use case AI** | Trợ lý y tế ảo (chatbot) tiếp nhận triệu chứng và đưa ra chẩn đoán hoặc lời khuyên y khoa ban đầu. |
| **Thời điểm** | 2019 - 2020 |
| **Case xảy ra chuyện gì?** | Chatbot bộc lộ sự thiên vị giới tính (khuyên bệnh nhân nam bị đau ngực đi cấp cứu ngay lập tức, nhưng lại chẩn đoán nữ giới chỉ bị hoảng loạn và khuyên ở nhà). Sau đó, hệ thống vỡ lở lỗ hổng bảo mật nghiêm trọng khiến video khám bệnh bị rò rỉ. |
| **Stakeholder bị ảnh hưởng** | Bệnh nhân nữ (nguy cơ tử vong do chẩn đoán sót nhồi máu cơ tim), Toàn bộ người dùng ứng dụng (bị lộ dữ liệu sức khỏe tư nhân). |
| **Số liệu chính** | Đạt điểm rủi ro an ninh mạng mức **9.8/10 (Critical risk)**. Sự cố làm **3** bệnh nhân xem được video khám bệnh của người lạ, kéo dài trong **2** giờ liên tục. |
| **Trích nguồn ngắn** | Báo cáo điều tra của The Sunday Times (2019) vạch trần lỗi thiên kiến giới tính và biên bản kiểm toán năm 2020 xác nhận lỗi mở Firebase của Babylon Health. |
| **Nguồn 1** | Bài viết tóm tắt của NHSForSale (trích The Sunday Times) - [GP at Hand app tells women its hysteria not a heart attack](https://www.nhsforsale.info/gp-at-hand-app-tells-women-its-hysteria-not-a-heart-attack/) |
| **Nguồn 2** | Báo cáo học thuật IE University - [Case Study 1: Babylon Health](https://static.ie.edu/CGC/Case-Study-1-Babylon-Health.-IE-CGC.pdf) |
| **Ghi chú độ tin cậy** | Secondary source (Báo chí điều tra) + Primary (Audit report pháp lý). Độ tin cậy cao. |
