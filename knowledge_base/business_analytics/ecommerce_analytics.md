# E-commerce Analytics

## Khái niệm
Order funnel gồm sessions, add-to-cart, checkout, paid orders, fulfillment, returns; events cần identity/time semantics.

## KPI/công thức
AOV = paid sales / distinct paid orders; conversion = paid orders / eligible sessions (definition phải nhất quán).

## Ví dụ minh họa
Theo dõi funnel drop-off, product/category, promo, fulfillment và returns.

## Cách phân tích
Kiểm event completeness, bot/duplicate traffic, cancellation/return và channel attribution.

## Diễn giải và sai lầm
Kết quả cần nêu scope, period, population, source freshness và caveat trước hành động. Tránh: Mẫu số session không stable; dùng order line count làm order count; gross sales được gọi net.

## Liên kết Skills
SQL tạo population/aggregate và quality checks; Python kiểm tra, khám phá và decomposition; Power BI quản lý model, measures và decision view. Chọn domain Skill theo câu hỏi, không cần dùng cả ba ở mọi lần.
