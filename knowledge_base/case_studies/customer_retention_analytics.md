# Customer Retention Analytics

## Business scenario and objectives
Giả lập commerce team muốn đo repeat purchase và so sánh customer cohorts bằng paid order event. Mục tiêu là retention definition minh bạch và tránh coi chưa quan sát là churn.

## Dataset/data dictionary
Dùng customers.csv và orders.csv như ../data_dictionary/ecommerce_data_dictionary.md. Cohort = month of first Paid order; retained at month age k = distinct customers with at least one Paid order in that calendar month / cohort size at age zero. Cancelled orders không tạo activity.

## Business questions
1. Cohort size và retention ở age 0, 1, 2?
2. Cohorts có đủ thời gian quan sát để so sánh không?
3. Customer/region segments cần thêm sample hay investigation?

## Method
Filter Paid, get first paid month per customer, map each paid order to cohort month and integer month age, distinct count customer/cohort-age, divide by cohort size. Censor future/incomplete periods instead of coding as zero. Fixture cohorts: Jan C01/C02; Feb C03; Mar C04.

## SQL workflow
CTE first_paid_month → customer activity by month → cohort-age aggregate → join cohort-size denominator. Validate age 0 count equals cohort size and each customer contributes at most once/cohort-age.

## Python workflow
Parse dates, drop/flag invalid dates under explicit rule, derive monthly period, group first paid month and distinct activity. Create cohort matrix and annotate not-yet-observed cells as missing. Check one customer with repeated same-month orders counts once.

## Power BI workflow
Model customer/order/date; define first paid cohort via prepared table or supported model logic. Measures need explicit cohort denominator and selected cohort-age context. Use matrix/heatmap with tooltip containing cohort size and coverage; avoid presenting incomplete future ages as zero.

## Expected analytical outputs and insight
Illustrative fixture: Jan cohort size 2; age 1 has 2 (100%). Through the partial March 12 cutoff, one Jan customer has an observed age-2 purchase (1/2), but age 2 is right-censored and must not be presented as a completed-month retention rate. Feb and Mar cohorts each have one age-0 customer. This sample is too small for a performance conclusion.

## Recommendation
Agree business activity definition and observation window, extend history, segment only with adequate sample and test definitions before using retention to evaluate initiatives.
