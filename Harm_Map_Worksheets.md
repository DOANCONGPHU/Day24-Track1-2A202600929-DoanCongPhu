# Bước 4: Harm Map Worksheet

Dưới đây là 3 bảng Harm Map Worksheet phân tích sâu rủi ro của từng case study đã chọn.

---

## 1. Harm Map Worksheet: Epic Sepsis Model Failure

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Thuật toán dự báo sai khi bệnh nhân đang tiến triển bệnh | Bệnh nhân nội trú | Harmful advice | Model | Bệnh nhân không được cảnh báo để cấp cứu kịp thời (false negative). | Injury | Critical | High | High | High | Thuật toán bị lệch nhãn (label leakage), bỏ sót 33% số ca thật, có thể gây hại thể chất/tử vong diện rộng. |
| Hệ thống liên tục phát cảnh báo không chính xác | Bác sĩ, Y tá | Over-reliance (tin tưởng mù quáng) hoặc phớt lờ cảnh báo | UX / Model | Bác sĩ bị quá tải cảnh báo (alert fatigue), dẫn đến phớt lờ cả các cảnh báo đúng. | Injury | High | High | High | High | Phát cảnh báo giả cho 18% toàn bộ bệnh nhân, lặp lại hàng ngày trên quy mô hàng trăm bệnh viện. |

---

## 2. Harm Map Worksheet: Optum Algorithm Racial Bias

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Thuật toán tự động chấm điểm và lọc danh sách bệnh nhân ưu tiên | Bệnh nhân da đen | Bias / fairness | Model | Bệnh nhân da đen bệnh nặng bị đánh giá điểm rủi ro thấp hơn thực tế, không được vào chương trình chăm sóc. | Opportunity loss | High | High | High | High | Do thuật toán dùng "chi phí" làm biến đại diện, thiên kiến này mang tính hệ thống 100% với nhóm yếu thế trên quy mô 200 triệu người/năm. |
| Hệ thống từ chối quyền lợi dựa trên đầu ra của AI | Bệnh nhân da đen | Escalation failure | Safety / UX | Bệnh nhân không có cơ hội phản biện kết quả tự động của máy móc. | Dignity loss | High | High | Medium | High | Quá trình tự động hóa đã tước đi sự công bằng y tế, tổn hại uy tín và đối mặt với rủi ro pháp lý lớn. |

---

## 3. Harm Map Worksheet: Babylon Health (GP at Hand) Failures

| High-risk moment | Stakeholder bị ảnh hưởng | Failure mode | Layer bắt đầu lỗi | Harm xảy ra là gì? | Harm lens | Severity | Scale | Probability | Frequency | Vì sao? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Chatbot tiếp nhận triệu chứng đau ngực của bệnh nhân nữ | Bệnh nhân nữ | Bias / fairness, Harmful advice | Model | Bệnh nhân bị chẩn đoán sai thành cơn hoảng loạn và khuyên ở nhà thay vì đi cấp cứu. | Injury | Critical | Medium | High | Medium | Thuật toán học từ định kiến lịch sử (phụ nữ ít bị đau tim) và áp dụng sai lệch, có thể gây tử vong do chậm can thiệp. |
| Bệnh nhân đăng nhập vào hệ thống xem lại hồ sơ | Toàn bộ người dùng | Privacy leak | Safety | Bệnh nhân vô tình truy cập và xem được video khám bệnh riêng tư của người lạ. | Privacy loss | High | Medium | High | Low | Lỗ hổng kỹ thuật chí mạng (để mở cơ sở dữ liệu Firebase) dẫn đến rò rỉ dữ liệu y tế nhạy cảm (Critical risk). |
