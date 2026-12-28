# sql_03 — Aggregation

**Skill:** SQL for Data Analytics · **Level:** Nền tảng

## 1. Learning objectives
- Mô tả và giải thích: Aggregates operate on filtered rows. GROUP BY changes result grain; HAVING filters groups. COUNT(*) counts rows, COUNT(x) excludes NULL. AVG is not generally an average of subgroup averages.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Aggregates operate on filtered rows. GROUP BY changes result grain; HAVING filters groups. COUNT(*) counts rows, COUNT(x) excludes NULL. AVG is not generally an average of subgroup averages.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** order_items(order_id, product_id, quantity, unit_price)

**Input:** order_items(order_id, product_id, quantity, unit_price)

**Solution minh họa:**

    SELECT product_id, SUM(quantity*unit_price) revenue, COUNT(*) lines, COUNT(DISTINCT order_id) orders FROM order_items GROUP BY product_id;

**Expected output:** One row/product; revenue sums line value, line count differs from order count.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** order_items(order_id, product_id, quantity, unit_price) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Join fanout inflates sums; averaging averages weights groups incorrectly; denominator implicit.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Write metric grain and denominator next to query; use conditional aggregation for related KPIs.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Compute paid revenue per month and explain zero/NULL handling.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Join/filter paid orders at order grain, aggregate line revenue by month, count distinct orders, and validate against total paid revenue.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
