# Customer Retention và Churn

## Khái niệm
Retention/churn cần unit (customer/account), event, eligible population, start/end, censoring và observation window.

## KPI/công thức
Cohort retention at age k = active cohort members at k / cohort members at age 0. Churn definition có thể inactivity window hoặc cancellation event.

## Ví dụ minh họa
Dùng cohort, survival-style observation awareness, segment and sensitivity of definition.

## Cách phân tích
Kiểm completeness theo cohort age; tách voluntary/involuntary churn nếu có field; báo cáo sample sizes.

## Diễn giải và sai lầm
Kết quả cần nêu scope, period, population, source freshness và caveat trước hành động. Tránh: Coi chưa quan sát là churn; đổi inactivity threshold; denominator/period không nhất quán.

## Liên kết Skills
SQL tạo population/aggregate và quality checks; Python kiểm tra, khám phá và decomposition; Power BI quản lý model, measures và decision view. Chọn domain Skill theo câu hỏi, không cần dùng cả ba ở mọi lần.
