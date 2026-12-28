# sql_10 — SQL Analytics Projects

**Skill:** SQL for Data Analytics · **Level:** Professional

## 1. Learning objectives
- Mô tả và giải thích: Project SQL is a documented transformation contract: source grain, inclusion rules, metric definitions, validation queries and output schema. Reconcile totals from detail to aggregate.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Project SQL is a documented transformation contract: source grain, inclusion rules, metric definitions, validation queries and output schema. Reconcile totals from detail to aggregate.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** orders, order_items, customers, products

**Input:** orders, order_items, customers, products

**Solution minh họa:**

    Create monthly paid net sales by category and region with a separate quality-check query.

**Expected output:** Deliverable: month/category/region table plus row/key checks and metric notes.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** orders, order_items, customers, products Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Undocumented filters, mixed currencies, duplicated joins, conclusions detached from metric definition.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Version query, record assumptions, keep validation alongside output, distinguish gross/net and revenue/profit.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Investigate category revenue decline and recommend next analysis.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** First validate volume, price/discount, mix, returns/status and missingness; only then describe observed drivers and propose follow-up, not unsupported cause.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
