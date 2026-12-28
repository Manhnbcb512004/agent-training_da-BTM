# pbi_07 — Dashboard Design

**Skill:** Power BI for Business Intelligence · **Level:** Trung cấp

## 1. Learning objectives
- Mô tả và giải thích: Layout should support a reading path from overview to diagnosis. Visual interactions, slicers and drill-through are part of task design. Accessibility includes contrast, labels, keyboard/navigation and non-color cues.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Layout should support a reading path from overview to diagnosis. Visual interactions, slicers and drill-through are part of task design. Accessibility includes contrast, labels, keyboard/navigation and non-color cues.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. Phân biệt Power Query M với DAX; tính năng Service có thể phụ thuộc license/tenant.

## 4. Ví dụ thực tế
**Business scenario:** Executive sales overview with detail page

**Input:** Executive sales overview with detail page

**Solution minh họa:**

    Place KPI cards and trend first, explain units/period, add focused slicer and drill-through to product detail.

**Expected output:** User can answer performance, trend and driver questions without ambiguous filter state.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** Executive sales overview with detail page Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Too many visuals, hidden filters, inconsistent colors, inaccessible tooltip-only meaning.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Prototype common tasks, label context, test interactions and keyboard/accessibility constraints.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Design a page for sales target variance.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Show actual/target/variance, time trend and one breakdown; provide explicit period and definitions, then test a user can find underperforming segments.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
