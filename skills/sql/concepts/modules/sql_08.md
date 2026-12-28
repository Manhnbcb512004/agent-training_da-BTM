# sql_08 — Data Quality

**Skill:** SQL for Data Analytics · **Level:** Nâng cao

## 1. Learning objectives
- Mô tả và giải thích: Quality checks are executable business rules: uniqueness, completeness, validity, consistency and referential integrity. Duplicate means repeated key at declared grain, not merely repeated values.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Quality checks are executable business rules: uniqueness, completeness, validity, consistency and referential integrity. Duplicate means repeated key at declared grain, not merely repeated values.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** orders(order_id, customer_id, order_date); customers(customer_id)

**Input:** orders(order_id, customer_id, order_date); customers(customer_id)

**Solution minh họa:**

    SELECT order_id, COUNT(*) n FROM orders GROUP BY order_id HAVING COUNT(*)>1;

**Expected output:** Keys returned are duplicate order IDs under the assumed order grain.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** orders(order_id, customer_id, order_date); customers(customer_id) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Deleting duplicates before identifying source cause; treating NULL as valid key; no severity/owner.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Quantify affected rows, preserve raw source, assign rule/owner/remediation and rerun checks.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Check orphan orders and impossible negative quantities.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Left anti-join orders to customers; query order_items where quantity < 0. Document whether returns use separate event type.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
