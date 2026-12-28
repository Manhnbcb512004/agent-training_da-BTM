# sql_04 — Joins

**Skill:** SQL for Data Analytics · **Level:** Trung cấp

## 1. Learning objectives
- Mô tả và giải thích: Join combines row pairs satisfying a predicate. A one-to-many join preserves left rows only if every left key has matching right rows; duplicate dimension keys create fanout. Outer join unmatched columns become NULL.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Join combines row pairs satisfying a predicate. A one-to-many join preserves left rows only if every left key has matching right rows; duplicate dimension keys create fanout. Outer join unmatched columns become NULL.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** orders(order_id, customer_id); customers(customer_id, region)

**Input:** orders(order_id, customer_id); customers(customer_id, region)

**Solution minh họa:**

    SELECT o.order_id, c.region FROM orders o LEFT JOIN customers c ON c.customer_id=o.customer_id;

**Expected output:** One output row/order only when customer_id is unique in customers.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** orders(order_id, customer_id); customers(customer_id, region) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Moving right-side filter into WHERE can turn LEFT JOIN into effective INNER JOIN; joining on non-unique name.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Count keys/rows on both sides, define expected cardinality, test unmatched keys before aggregate.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Find orders whose customer key is absent.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Use LEFT JOIN then WHERE c.customer_id IS NULL, or NOT EXISTS; compare count and ensure right key uniqueness.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
