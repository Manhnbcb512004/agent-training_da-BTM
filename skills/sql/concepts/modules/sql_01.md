# sql_01 — SQL Fundamentals

**Skill:** SQL for Data Analytics · **Level:** Nền tảng

## 1. Learning objectives
- Mô tả và giải thích: Relational tables represent entities/events at declared grain; PK identifies a row and FK relates rows. Logical reasoning is FROM/JOIN → WHERE → GROUP → HAVING → SELECT → ORDER → LIMIT (optimizer may choose another physical plan).
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Relational tables represent entities/events at declared grain; PK identifies a row and FK relates rows. Logical reasoning is FROM/JOIN → WHERE → GROUP → HAVING → SELECT → ORDER → LIMIT (optimizer may choose another physical plan).

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** sales(order_id, customer_id, order_date, status)

**Input:** sales(order_id, customer_id, order_date, status)

**Solution minh họa:**

    SELECT order_id, order_date FROM sales WHERE status = 'paid' ORDER BY order_date DESC, order_id LIMIT 5;

**Expected output:** At most five paid rows, deterministically ordered by date then key. LIMIT support/syntax varies by engine.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** sales(order_id, customer_id, order_date, status) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- LIMIT without a total ORDER BY is not reproducible; SELECT * hides the contract.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Name columns, state grain, use stable tie-break ordering and inspect keys.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Return paid orders in January in newest-first order.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Filter a half-open date interval and status, select only required columns, add order_id as tie-breaker, then limit.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
