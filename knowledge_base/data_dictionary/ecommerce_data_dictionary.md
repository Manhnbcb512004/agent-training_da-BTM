# Synthetic commerce dataset — data dictionary

All records are fabricated instructional fixtures, not external or company data. Currency is illustrative units; dates are calendar dates in one assumed timezone. Data cutoff is 2025-03-12; March is a partial month.

| File/table | Grain / key | Fields and meaning |
|---|---|---|
| customers.csv | one row/customer; PK customer_id | signup_date, region, segment are descriptive attributes. |
| products.csv | one row/product; PK product_id | product_name and category. |
| orders.csv | one row/order; PK order_id; FK customer_id | order_date, channel, status (Paid/Cancelled). |
| order_items.csv | one row/order line; PK (order_id,line_id); FK order_id/product_id | quantity, unit_price, discount_per_unit, unit_cost. |
| marketing_spend.csv | one row/month/channel; PK (month,channel) | spend in illustrative currency units. |

Line net sales = quantity × (unit_price − discount_per_unit). Line COGS = quantity × unit_cost. Gross profit = line net sales − line COGS. For paid sales, filter orders.status = Paid. Cancelled O104 is excluded. No returns, taxes, shipping, FX or payment fees are modeled. Order lines have one row per order here, but learners must not assume that in general.

## Safe joins
orders → order_items is one-to-many; products → order_items is one-to-many; customers → orders is one-to-many. Aggregate order-level values before joining to lines, or allocate explicitly. marketing_spend joins at month/channel grain after sales are aggregated to that same grain.

## Files
CSV fixtures in ../datasets. Expected checks: 8 orders, 8 order lines, 4 customers, 2 products, 9 spend rows; paid net sales total is 494; gross profit total is 226 under the above formula. These totals are arithmetic from this fixture, not execution claims.
