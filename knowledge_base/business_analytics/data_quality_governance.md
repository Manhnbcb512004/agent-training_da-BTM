# Data Quality và Data Governance

## Khái niệm
Governance xác định owner, steward, definition, access, lineage, retention và issue management. Quality dimensions gồm completeness, validity, uniqueness, consistency, timeliness.

## KPI/công thức
Rule: order_id unique at order grain; accepted status set; order line quantity positive unless return event. Report numerator, denominator and severity.

## Ví dụ minh họa
Tạo rule catalog, monitor failures, assign owner, preserve raw and document accepted exceptions.

## Cách phân tích
Prioritize by decision impact, not chỉ tỷ lệ lỗi; trend issues and confirm remediation.

## Diễn giải và sai lầm
Kết quả cần nêu scope, period, population, source freshness và caveat trước hành động. Tránh: Xóa lỗi âm thầm, không có owner, xem 100% completeness là 100% accuracy.

## Liên kết Skills
SQL tạo population/aggregate và quality checks; Python kiểm tra, khám phá và decomposition; Power BI quản lý model, measures và decision view. Chọn domain Skill theo câu hỏi, không cần dùng cả ba ở mọi lần.
