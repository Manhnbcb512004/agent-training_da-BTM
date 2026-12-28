# sql_07 — Analytical SQL

**Skill:** SQL for Data Analytics · **Level:** Trung cấp

## 1. Learning objectives
- Mô tả và giải thích: Analytical metrics require a population, event definition, time window, grain and denominator. Cohort retention commonly divides active cohort members at age n by cohort size at age zero; incomplete periods are right-censored.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Analytical metrics require a population, event definition, time window, grain and denominator. Cohort retention commonly divides active cohort members at age n by cohort size at age zero; incomplete periods are right-censored.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** orders(customer_id, order_date, status)

**Input:** orders(customer_id, order_date, status)

**Solution minh họa:**

    Build first_paid_month per customer, then distinct active customers by cohort_month and age_month.

**Expected output:** Cohort table with one count per cohort-age; retention rate is count / cohort_size.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** orders(customer_id, order_date, status) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Treating missing future periods as zero; mixing order and customer counts; causal claims from descriptive trend.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Validate cohort size at age 0, use calendar boundaries, annotate incomplete cohorts.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Calculate month-over-month growth with a window lag.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Aggregate monthly sales first, LAG monthly revenue, divide delta by prior value only when prior > 0; report undefined baseline separately.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
