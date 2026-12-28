# sql_09 — SQL Optimization

**Skill:** SQL for Data Analytics · **Level:** Nâng cao

## 1. Learning objectives
- Mô tả và giải thích: Optimization is evidence-based: inspect estimated/actual plan where available, identify scans, row estimates, joins and expensive operators, then change one factor and compare. Index usefulness depends on engine, workload and selectivity.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Optimization is evidence-based: inspect estimated/actual plan where available, identify scans, row estimates, joins and expensive operators, then change one factor and compare. Index usefulness depends on engine, workload and selectivity.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. SQL ANSI được ưu tiên; cú pháp/lập kế hoạch phụ thuộc engine.

## 4. Ví dụ thực tế
**Business scenario:** large_events(event_date, customer_id, amount)

**Input:** large_events(event_date, customer_id, amount)

**Solution minh họa:**

    Compare plan for SELECT ... WHERE event_date >= ... AND event_date < ... with function-wrapped date predicate.

**Expected output:** A sargable range may enable index/partition pruning; actual outcome depends on optimizer/stats/storage.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** large_events(event_date, customer_id, amount) Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Assuming index guarantees speed; optimizing tiny samples; changing semantics while tuning.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Keep predicates type-compatible, project needed columns, refresh stats where applicable, benchmark representative data.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Explain why a query got slower after joining a dimension.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Check key uniqueness, plan row estimates and actual row growth first; fix fanout/late filtering before micro-optimizing syntax.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
