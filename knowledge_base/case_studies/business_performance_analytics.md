# Business Performance Analytics

## Business scenario and objectives
Giả lập leadership cần monthly business review kết hợp sales actual/target, margin, marketing spend và data-quality status. Mục tiêu là định nghĩa KPI, giải thích biến động và giao action có owner.

## Dataset/data dictionary
Dùng orders, order_items, products, customers và marketing_spend fixture. Data dictionary ở ../data_dictionary/ecommerce_data_dictionary.md. Bổ sung target table chỉ khi có approved target, version, region and period grain; fixture hiện không có target nên không tạo target variance giả.

## Business questions
1. Sales/profit theo tháng và category/channel?
2. Spend/sales pattern nào đáng điều tra?
3. KPI coverage/reconciliation có đạt tiêu chuẩn trước leadership view?

## Method
Chốt metric contract; validate source freshness/key/grain; aggregate sales and spend independently at month/channel; reconcile totals; build evidence and caveat table. Distinguish actual trend from causal explanation.

## SQL workflow
Tạo monthly paid sales/profit CTE từ order-line facts; aggregate spend to month/channel separately; join aggregates on month/channel. Produce quality flags and output schema with metric definitions.

## Python workflow
Load aggregate tables, reconcile source totals, compute margin and contribution, inspect trends/outliers and generate a concise evidence table. No significance/causal claims from nine spend rows.

## Power BI workflow
Star model; measures for net sales, gross profit, margin, spend; no target variance until governed targets arrive. Use overview with time trend and segment breakdown, drill-through, freshness and definitions; validate filters and access.

## Expected analytical outputs and insight
Fixture outputs include 494 paid net sales and 226 gross profit. A target variance cannot be calculated because target input is absent. Monthly changes can be described, but not attributed to campaign or operational cause.

## Recommendation
Obtain governed target/version and cost/returns coverage, agree owners and refresh SLA, then use variance decomposition and controlled follow-up to select actions.
