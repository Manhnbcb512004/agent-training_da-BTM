# E-commerce Sales Analytics

## Business scenario and objectives
Giả lập retailer muốn biết doanh thu/lợi nhuận theo tháng, kênh và category, đồng thời tìm nơi cần điều tra. Mục tiêu là một metric definition có thể reconcile và dashboard giúp quyết định.

## Dataset/data dictionary
Dùng fixture và dictionary tại ../data_dictionary/ecommerce_data_dictionary.md: customers, products, orders, order_items, marketing_spend. Grain và formula được định nghĩa ở đó. Paid-only; cancelled excluded; không có returns/tax/FX.

## Business questions
1. Net sales, gross profit và margin theo tháng/category/channel?
2. Mix sản phẩm/kênh thay đổi ra sao?
3. Spend và sales cùng chiều ở cấp channel-month không? Đây là quan sát, không phải causal ROI.

## Method
Kiểm PK/FK, status và row count; tính line net sales/COGS; lọc Paid; aggregate ở grain cần; reconcile 494 net sales và 226 gross profit. Với spend join, aggregate sales trước về month/channel để tránh fanout.

## SQL workflow
Join orders to order_items, derive line net sales, filter Paid and group by month/channel/product category. Tạo query checks for unmatched keys, duplicate line keys, negative quantity and total reconciliation. Use ANSI expressions; date truncation varies by engine.

## Python workflow
Read CSV, validate dtypes/keys, merge with validate many-to-one where appropriate; derive line metrics, group and compare totals. Plot monthly sales vs profit and channel contribution; report fixture limits.

## Power BI workflow
Star model with FactOrderLine, DimDate, DimProduct, DimCustomer and order/channel attributes at appropriate grain. Build Net Sales, COGS, Gross Profit, Margin measures; report page with trend, category/channel breakdown, explicit filters and glossary tooltip.

## Expected analytical outputs and insight
Fixture net sales = 494, gross profit = 226, implied gross margin ≈45.7%. Web net sales=257, Store=165, Marketplace=72. Product/category drivers should reconcile. These are arithmetic fixture summaries; no business causality is implied.

## Recommendation
Use the result to prioritize validation and follow-up on product/channel mix, discount, costs and returns data. Do not recommend marketing reallocation based on the tiny fixture or observational spend relationship.
