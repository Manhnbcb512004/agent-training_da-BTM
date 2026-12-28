# pbi_10 — Power BI Projects

**Skill:** Power BI for Business Intelligence · **Level:** Professional

## 1. Learning objectives
- Mô tả và giải thích: A BI project is accepted when source, model, measures, interactions, refresh and owner meet stated decision requirements. Prototype and production service readiness are distinct.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
A BI project is accepted when source, model, measures, interactions, refresh and owner meet stated decision requirements. Prototype and production service readiness are distinct.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. Phân biệt Power Query M với DAX; tính năng Service có thể phụ thuộc license/tenant.

## 4. Ví dụ thực tế
**Business scenario:** Deliver a sales performance dashboard

**Input:** Deliver a sales performance dashboard

**Solution minh họa:**

    Trace requirement → data contract → star model → DAX measures → visuals → acceptance checks → release notes.

**Expected output:** Report, data dictionary, measure definitions, validation/reconciliation and refresh/governance notes.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** Deliver a sales performance dashboard Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Visuals built before KPI agreement; no reconciliation; unclear refresh responsibility.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Review totals at detail and aggregate, test filter paths, annotate assumptions and record release constraints.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Prepare acceptance criteria for customer analytics dashboard.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Require agreed cohort definition, denominator, model grain, measure tests, filter behavior, accessibility, refresh and stakeholder sign-off.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
