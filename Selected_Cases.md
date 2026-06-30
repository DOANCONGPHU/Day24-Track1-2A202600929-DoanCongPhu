# Bước 2: Danh sách 3 Case Study Y tế được chọn để phân tích Harm Map

Sau khi đọc tài liệu phân tích chuyên sâu (`deepsearch.md`) gồm 7 sự cố AI trong y tế, tôi đã chọn ra **3 case study mạnh nhất**, có đầy đủ số liệu thực chứng, đúng tiêu chí ngành (Y tế / Chẩn đoán / Symptom Checker) và thể hiện rõ các failure mode khác nhau để bạn thực hiện Bước 3 và Bước 4.

---

## Case 1: Thuật toán dự báo nhiễm trùng huyết Epic Sepsis Model (ESM)
* **AI được dùng để làm gì?** Tích hợp vào hệ thống bệnh án điện tử (EHR) để dự đoán sớm nguy cơ nhiễm trùng huyết (sepsis) ở bệnh nhân nội trú.
* **Chuyện gì đã xảy ra?** Mô hình sinh ra quá nhiều cảnh báo giả (alert fatigue) và bỏ sót nhiều ca bệnh thật. Nguyên nhân cốt lõi là do mô hình được huấn luyện trên "mã hóa hóa đơn thanh toán" (billing codes) thay vì tiêu chí lâm sàng. Thuật toán đã học cách dự đoán "ai sẽ được bệnh viện thanh toán bảo hiểm" chứ không phải "ai đang thực sự mắc bệnh".
* **Ai bị ảnh hưởng?** Bệnh nhân (bị bỏ sót bệnh, chậm can thiệp), Bác sĩ/Y tá (mệt mỏi và phớt lờ cảnh báo do có quá nhiều cảnh báo giả).
* **Số liệu chính:** Bỏ sót **33%** số ca nhiễm trùng huyết thực tế (109 bệnh nhân), nhưng lại phát cảnh báo cho **18%** tổng số bệnh nhân nội trú. 
* **Gợi ý sơ bộ cho Harm Map:**
  * **Harm lens:** Injury (chấn thương/tử vong do chậm can thiệp).
  * **Failure mode:** Hallucination / Harmful advice (bỏ lọt bệnh, cảnh báo sai).
  * **Layer bắt đầu lỗi:** Model (dữ liệu huấn luyện bị sai lệch do dùng proxy variable).
* **Fact cần tự verify:** Mở nghiên cứu của Wong et al. (2021) trên tạp chí *JAMA Internal Medicine* để kiểm chứng tỷ lệ bỏ sót 33%.

---

## Case 2: Thuật toán phân loại ưu tiên chăm sóc sức khỏe của Optum
* **AI được dùng để làm gì?** Chấm điểm rủi ro sức khỏe cho hàng chục triệu người để tự động chọn bệnh nhân vào các chương trình chăm sóc y tế đặc biệt (high-risk care management).
* **Chuyện gì đã xảy ra?** Thuật toán có thiên kiến chủng tộc (racial bias) hệ thống cực kỳ nặng. Do dùng "chi phí y tế" làm biến đại diện (proxy) cho "nhu cầu sức khỏe", thuật toán đã đánh giá bệnh nhân da đen ít bệnh hơn bệnh nhân da trắng. Thực tế là trong lịch sử, người da đen chi tiêu y tế ít hơn do rào cản kinh tế xã hội chứ không phải vì họ khỏe hơn.
* **Ai bị ảnh hưởng?** Bệnh nhân da đen (bị tước đi cơ hội được chăm sóc đặc biệt dù tình trạng bệnh rất nặng).
* **Số liệu chính:** Ở cùng một mức điểm rủi ro do AI chấm, bệnh nhân da đen thực tế có thêm **28,18%** số lượng bệnh mãn tính so với người da trắng. Chi tiêu trung bình hàng năm của họ thấp hơn **1.801 USD**. Nếu sửa lỗi, tỷ lệ bệnh nhân da đen được hỗ trợ sẽ tăng mạnh từ **17,7% lên 46,5%**.
* **Gợi ý sơ bộ cho Harm Map:**
  * **Harm lens:** Opportunity loss (mất cơ hội chăm sóc), Dignity loss (phân biệt đối xử chủng tộc).
  * **Failure mode:** Bias / Fairness.
  * **Layer bắt đầu lỗi:** Model (sai lầm trong thiết kế - chọn sai biến mục tiêu).
* **Fact cần tự verify:** Xem nghiên cứu của Obermeyer et al. trên tạp chí *Science* (2019) về sự chênh lệch bệnh mãn tính ở cùng mức điểm rủi ro.

---

## Case 3: Chatbot chẩn đoán triệu chứng Babylon Health (GP at Hand)
* **AI được dùng để làm gì?** Trợ lý sức khỏe ảo (symptom checker) tích hợp với Dịch vụ Y tế Quốc gia Anh (NHS), cho phép người dùng nhập triệu chứng để nhận chẩn đoán và hướng dẫn y tế ban đầu.
* **Chuyện gì đã xảy ra?** 
  1. *Lỗi thiên vị giới tính:* Cùng một bộ triệu chứng đau ngực và buồn nôn, chatbot khuyên bệnh nhân nam đi cấp cứu khẩn cấp (nghi nhồi máu cơ tim) nhưng lại khuyên bệnh nhân nữ đi khám bác sĩ gia đình bình thường (chẩn đoán cơn hoảng loạn).
  2. *Lỗi bảo mật:* Hệ thống để mở cơ sở dữ liệu khiến người dùng có thể xem được video tư vấn y tế riêng tư của những bệnh nhân khác.
* **Ai bị ảnh hưởng?** Bệnh nhân nữ (nguy cơ tử vong do chẩn đoán sai), người dùng ứng dụng nói chung (bị xâm phạm quyền riêng tư nghiêm trọng).
* **Số liệu chính:** Ứng dụng đạt điểm an ninh mạng cực kỳ tồi tệ **9.8/10 (Critical risk)** do để mở cơ sở dữ liệu Firebase. Có **3** bệnh nhân báo cáo xem được video của người lạ, rò rỉ kéo dài trong **2** giờ. Tỷ lệ nữ giới bị chẩn đoán sót nhồi máu cơ tim thực tế cao hơn nam giới **50%**, và thuật toán đã lặp lại y hệt định kiến này.
* **Gợi ý sơ bộ cho Harm Map:**
  * **Harm lens:** Injury (chẩn đoán sai gây chậm trễ cấp cứu), Privacy loss (lộ video bệnh án).
  * **Failure mode:** Bias/fairness (thiên vị giới tính), Privacy leak, Harmful advice.
  * **Layer bắt đầu lỗi:** Model (chẩn đoán bias), Safety (bảo mật hạ tầng).
* **Fact cần tự verify:** Bài điều tra trên *The Sunday Times* (2019) về bài test đau ngực khác biệt giữa nam và nữ, và báo cáo sự cố rò rỉ video năm 2020.
