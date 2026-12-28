# pbi_04 — Data Modeling

**Skill:** Power BI for Business Intelligence · **Level:** Trung cấp

## 1. Learning objectives
- Mô tả và giải thích: Star schema separates events (fact) from descriptive entities (dimensions). Relationship cardinality and filter direction control propagation; grain and key uniqueness are prerequisites. Date dimension supports consistent time logic.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Star schema separates events (fact) from descriptive entities (dimensions). Relationship cardinality and filter direction control propagation; grain and key uniqueness are prerequisites. Date dimension supports consistent time logic.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. Phân biệt Power Query M với DAX; tính năng Service có thể phụ thuộc license/tenant.

## 4. Ví dụ thực tế
**Business scenario:** Model sales line fact with product, date and customer dimensions

**Input:** Model sales line fact with product, date and customer dimensions

**Solution minh họa:**

    Declare fact grain as one order line; dimensions have one row/key; create one-to-many single direction relationships.

**Expected output:** Model diagram with explicit grain and no unintended ambiguous paths.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** Model sales line fact with product, date and customer dimensions Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Fact table has mixed grain; bidirectional filters added to mask bad model; duplicate dimension keys.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Prefer star schema; test relationship keys; add role-playing date strategy intentionally.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Choose model for orders and order lines.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Use order-line fact for item metrics and order header for order-level fields; avoid duplicating order totals across line rows without allocation.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
