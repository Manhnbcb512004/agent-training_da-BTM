# Knowledge Audit — trước Phase 3

## Phạm vi và cách đọc

Đã kiểm kê README, Agent methodology, cả 3 Skill packages (SKILL, catalog, roadmap, concepts, example, exercises, solutions, rubric, case study) và `knowledge_base/`. Phase 2 có curriculum và gói dạy có cấu trúc nhưng kiến thức module-level còn mỏng; các bài tập/solutions hiện dùng prompt mẫu chung và chưa cung cấp lời giải kỹ thuật hoàn chỉnh theo domain. `knowledge_base/` chưa có nội dung. Đây là audit tài liệu tĩnh; chưa chạy code hoặc xác thực YAML do chưa có parser YAML trong môi trường.

## Kết quả theo SQL Skill

| Module | Hiện có | Còn thiếu/cần bổ sung |
|---|---|---|
| sql_01 SQL Fundamentals | Catalog nêu relational model, keys, SELECT/WHERE/ORDER/DISTINCT/LIMIT. | Chưa có logical query processing, predicate logic, deterministic ordering, primary/foreign-key constraints, ví dụ có dataset/output. Cần phân biệt LIMIT với cú pháp engine-specific. |
| sql_02 Data Manipulation | Có DML, CASE, type, NULL trong catalog. | Chưa có transaction/rollback safety, three-valued logic, NULLIF/COALESCE policy, implicit conversion, guarding UPDATE/DELETE. Ví dụ chưa có before/after. |
| sql_03 Aggregation | Có aggregate, GROUP BY/HAVING. | Chưa giải thích grain, COUNT(*) vs COUNT(col), NULL trong aggregate, weighted average, conditional aggregation và denominator. |
| sql_04 Joins | Có join types/cardinality/NULL. | Thiếu cụ thể fanout diagnosis, semi/anti join bằng EXISTS, unmatched key checks và engine support (RIGHT/FULL). Ví dụ chưa chứng minh output. |
| sql_05 Subqueries and CTEs | Liệt kê scalar/correlated/EXISTS/CTE/recursive. | Thiếu semantics NULL với NOT IN, CTE materialization caveat, recursion anchor/termination, so sánh cách viết. |
| sql_06 Window Functions | Liệt kê window functions. | Thiếu row/frame semantics, tie-breaking, LAST_VALUE frame, rolling metric và dataset/output cụ thể. |
| sql_07 Analytical SQL | Có segmentation, cohort, retention, funnel, growth. | Thiếu metric contract, cohort denominator, event ordering, incomplete periods, zero baseline và worked case. |
| sql_08 Data Quality | Có duplicate/missing/consistency/referential integrity/grain. | Chưa phân biệt duplicate với valid repeated grain; thiếu assertion/query checks, tolerances, severity và remediation. |
| sql_09 SQL Optimization | Có plans/index/filter/join. | Thiếu plan-reading walkthrough, sargability, stats, selectivity, measurement protocol và dialect caveat. |
| sql_10 SQL Analytics Projects | Liệt kê case themes. | Chưa có end-to-end SQL deliverable, acceptance checks, assumptions, reconciliation và decision narrative. |

## Kết quả theo Python Skill

| Module | Hiện có | Còn thiếu/cần bổ sung |
|---|---|---|
| py_01 Python Fundamentals | Catalog liệt kê syntax, functions, modules, exceptions. | Thiếu input/output code walkthrough, mutability, scope, exception boundaries và testable examples. |
| py_02 Data Structures | Liệt kê list/tuple/dict/set/comprehension. | Thiếu trade-off lookup/order/mutability, hashability và lựa chọn cấu trúc qua tình huống. |
| py_03 NumPy | Có array, shape, slicing, broadcasting, stats. | Thiếu dtype, view/copy, broadcasting rules, NaN semantics và shape-checked expected output. |
| py_04 Pandas Fundamentals | Có Series/DataFrame/read/filter/sort/GroupBy. | Thiếu index alignment, dtype inspection, chained assignment pitfalls, stable aggregation example. |
| py_05 Data Cleaning | Có missing/duplicates/types/strings/date/outliers. | Thiếu decision log, parse errors, timezone, outlier policy và validation before/after. |
| py_06 Data Transformation | Có merge/concat/pivot/melt/apply/transform. | Thiếu cardinality validation, unmatched records, grain shifts, vectorization vs apply. |
| py_07 EDA | Có descriptive/distribution/correlation/segmentation/trend. | Thiếu analyst question flow, sample-size/bias caveats, hypotheses và interpretation example. |
| py_08 Visualization | Có Matplotlib/Seaborn/selection/accessibility. | Thiếu chart-choice walkthrough, units/axes/uncertainty, annotation và misleading-scale checks. |
| py_09 Reusable Workflows | Có modularity/logging/reproducibility/testing. | Thiếu folder/function contract, deterministic inputs, validation checkpoints, minimal test example. |
| py_10 Projects | Liệt kê project topics. | Chưa có deliverable specification, quality gates, reproducible report và stakeholder recommendation example. |

## Kết quả theo Power BI Skill

| Module | Hiện có | Còn thiếu/cần bổ sung |
|---|---|---|
| pbi_01 BI Fundamentals | Có KPI/report/dashboard/storytelling. | Thiếu KPI contract, audience/decision framing, leading/lagging indicators, requirement walkthrough. |
| pbi_02 Data Connection | Có Excel/CSV/database/Import/DirectQuery. | Thiếu lựa chọn theo latency/volume/security, credentials/privacy, refresh/licensing caveat và expected outcome. |
| pbi_03 Power Query | Có profile/types/filter/merge/append/M/folding. | Thiếu step order, error handling, M example, query folding limits and source-dependent behavior. |
| pbi_04 Data Modeling | Có fact/dim/star/snowflake/relationships/date/grain. | Thiếu key uniqueness, role-playing dates, relationship ambiguity, fact table grain example. |
| pbi_05 DAX Fundamentals | Có columns/measures/SUMX/CALCULATE etc. | Thiếu context walkthrough, measures vs columns worked comparison, DIVIDE/zero behavior. |
| pbi_06 DAX Advanced | Có row/filter/context transition/time intelligence/ranking. | Thiếu traced evaluation, iterator examples, date-table assumptions, incomplete period caveat. |
| pbi_07 Dashboard Design | Có visual/layout/slicer/drillthrough/accessibility. | Thiếu task-first layout, interaction tests, visual hierarchy and accessibility acceptance checks. |
| pbi_08 Storytelling | Có executive/sales/customer/operations. | Thiếu evidence-to-insight structure, variance decomposition, recommendation and caveat example. |
| pbi_09 Performance/Governance | Có optimization/refresh/RLS/workspaces. | Thiếu performance diagnostic sequence, model size tradeoffs, RLS test cases, service/license boundary. |
| pbi_10 Projects | Có dashboard themes. | Chưa có project acceptance, data lineage/refresh notes, model/DAX review and decision handoff. |

## Nội dung hiện có tốt

- Giữ đúng kiến trúc Single Agent – Multiple Skills; methodology tập trung tại Agent.
- Mỗi Skill có 10 module, prerequisites, outcome, ba mức exercise, evaluation rubric.
- Core concepts đã chỉ ra grain, NULL, Pandas index/alignment và DAX context; case studies hiện diện ở cả ba góc nhìn.

## Nội dung cần sửa/chuẩn hóa

- Ví dụ hiện tại rất nhỏ và chỉ minh họa một metric; output chưa đủ cho review thực tế.
- Solutions/exercises Phase 2 nói ở mức phương pháp chung, chưa có đáp án thực thi cụ thể cho từng domain.
- Case study hiện tại lặp theo từng Skill và chỉ mô tả workflow, chưa có data dictionary chung, dataset contract hay end-to-end handoff.
- README vẫn mô tả Phase 2 là giai đoạn hiện tại và roadmap có nội dung trùng; cập nhật sau audit.
- Chưa có Knowledge Base index, glossary, business metric definitions, datasets/data dictionary hoặc best-practice reference.

## Kế hoạch Phase 3

1. Tạo một lesson reference cho từng module (30 tài liệu), với objective, concept, ví dụ/output, lỗi, practice và explained answer.
2. Thêm knowledge dùng chung về metrics, business domains, data fundamentals, glossary và best practices.
3. Tạo data dictionary nhất quán và ba case study end-to-end, giả lập, không gán nguồn công ty thật.
4. Tạo `knowledge_index.yaml` liên kết chủ đề, Skill, module, level và related docs; không cài RAG/vector DB.
5. Rà liên kết, module coverage, skill boundaries, README và completion report; báo YAML parser limitations minh bạch.
