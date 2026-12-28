# pbi_08 — Business Storytelling

**Skill:** Power BI for Business Intelligence · **Level:** Professional

## 1. Learning objectives
- Mô tả và giải thích: A decision story separates observed evidence, interpretation, implication and proposed action. Comparisons need like-for-like scope and caveats.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
A decision story separates observed evidence, interpretation, implication and proposed action. Comparisons need like-for-like scope and caveats.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. Phân biệt Power Query M với DAX; tính năng Service có thể phụ thuộc license/tenant.

## 4. Ví dụ thực tế
**Business scenario:** Revenue is below plan in one region

**Input:** Revenue is below plan in one region

**Solution minh họa:**

    Show actual vs target, trend and contribution; state time period, source freshness and main caveat.

**Expected output:** A concise message with evidence, implication, recommendation and owner/next measure.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** Revenue is below plan in one region Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Headline claims cause without evidence; aggregate hides segment mix; recommendation lacks success metric.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Lead with decision-relevant finding and include a route to supporting detail.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Write an insight from a hypothetical 8% variance.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Call it observed variance; compare prior periods and segment mix before assigning cause; recommend targeted investigation with owner and due date.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
