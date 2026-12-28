# pbi_09 — Performance and Governance

**Skill:** Power BI for Business Intelligence · **Level:** Nâng cao

## 1. Learning objectives
- Mô tả và giải thích: Performance diagnosis starts with model size, relationship design, visual query and DAX evaluation. RLS is a security boundary requiring role tests. Service refresh, gateway, workspaces, deployment and sharing depend on tenant/license/configuration.
- Áp dụng kỹ thuật vào scenario của module và dự đoán shape/grain của kết quả.
- Phân tích lỗi/edge case, kiểm tra output và nêu giới hạn.
- Đánh giá trade-off, chọn best practice phù hợp yêu cầu.

## 2. Kiến thức cốt lõi
Performance diagnosis starts with model size, relationship design, visual query and DAX evaluation. RLS is a security boundary requiring role tests. Service refresh, gateway, workspaces, deployment and sharing depend on tenant/license/configuration.

## 3. Bản chất
Tách ba câu hỏi: dữ liệu đầu vào đại diện cho gì; phép biến đổi làm đổi trạng thái/grain/context ra sao; output chứng minh được điều gì. Cú pháp chỉ là biểu diễn của logic. Phân biệt Power Query M với DAX; tính năng Service có thể phụ thuộc license/tenant.

## 4. Ví dụ thực tế
**Business scenario:** A report loads slowly and needs region-based access

**Input:** A report loads slowly and needs region-based access

**Solution minh họa:**

    Inspect model/cardinality, expensive measures, visual count and source refresh; test RLS identities and totals.

**Expected output:** Prioritized diagnostic log, access test matrix, refresh owner and deployment notes.

**Walkthrough:** Xác định grain/context, áp phép biến đổi và kiểm tra output với input nhỏ trước khi kết luận. Kết quả nêu ở đây là expected reasoning từ dữ liệu mô tả, không phải khẳng định đã chạy.

**Use cases:** A report loads slowly and needs region-based access Các biến thể thực tế cần xác nhận định nghĩa KPI, dữ liệu thiếu và điều kiện vận hành.

## 5. Lỗi thường gặp
- Treating hidden page filters as security; checking only author account; claiming service features universal.
- Bỏ qua grain, type, context hoặc population khi diễn giải metric.
- Kết luận nguyên nhân từ một output mô tả mà chưa kiểm tra dữ liệu và giả định.

## 6. Best practices
- Use least privilege, test representative roles including no-access, document environment-specific dependencies.
- Lưu assumptions, kiểm tra edge cases và đối chiếu kết quả với nguồn/metric contract.
- Ghi rõ engine, library, model hoặc environment dependency trước khi áp dụng cú pháp.

## 7. Bài tập ứng dụng
**Task:** Write RLS validation cases for region roles.
**Constraints:** nêu grain, loại missing, time scope và output cần bàn giao; không thêm field chưa có trong scenario.

## 8. Đáp án và giải thích
**Hướng giải:** Test each role against multiple regions, blank/unmapped user, total leakage and service identity; confirm with tenant admin.

Đáp án khác vẫn hợp lệ nếu giữ đúng định nghĩa, chứng minh correctness, xử lý edge cases và giải thích được trade-off. Khi chưa thực thi code, đánh giá reasoning tĩnh và ghi rõ điều cần chạy để xác nhận.
