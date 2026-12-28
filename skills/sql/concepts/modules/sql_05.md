# sql_05 — Subqueries and CTEs

**Skill:** SQL for Data Analytics · **Level:** Trung cấp

## 1. Learning objectives
- Mô tả và giải thích: A CTE names a relational step for reasoning, not a guaranteed materialization boundary. EXISTS tests whether a row exists. NOT IN can behave unexpectedly when subquery includes NULL; prefer NOT EXISTS for anti-match intent. Recursive CTE needs anchor, recursive member and termination.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
A CTE names a relational step for reasoning, not a guaranteed materialization boundary. EXISTS tests whether a row exists. NOT IN can behave unexpectedly when subquery includes NULL; prefer NOT EXISTS for anti-match intent. Recursive CTE needs anchor, recursive member and termination.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** orders(order_id, customer_id, order_date)

**Input:** orders(order_id, customer_id, order_date)

**Solution minh họa:**

    WITH first_order AS (SELECT customer_id, MIN(order_date) first_date FROM orders GROUP BY customer_id) SELECT * FROM first_order;

**Expected output:** One row/customer with earliest non-NULL date; exact date behavior depends on type.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** orders(order_id, customer_id, order_date) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Assuming CTE always improves performance; NOT IN with NULL; recursion without stop condition.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Use named steps with explicit grain and inspect plan when performance matters.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Return customers with no paid orders.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Use customers c WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id=c.customer_id AND o.status='paid'); verify NULL customer keys policy.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
