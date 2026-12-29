# BTM Data Analytics Training — Curriculum Map

This is a compact routing index for broad questions about the full training program. The canonical module definitions, objectives, prerequisites, and lesson material remain in each domain's `curriculum/module_catalog.yaml`, `curriculum/learning_roadmap.md`, and `concepts/modules/` files. Load those sources when answering a specific topic or giving a lesson.

## SQL

| Module | Coverage | Important functions, syntax, or concepts |
|---|---|---|
| `sql_01` SQL Fundamentals | Relational tables, keys, grain, selecting rows | `SELECT`, `WHERE`, `ORDER BY`, `DISTINCT`, `LIMIT` |
| `sql_02` Data Manipulation | Types, NULL, controlled data changes | `INSERT`, `UPDATE`, `DELETE`, `CASE WHEN`, `CAST` |
| `sql_03` Aggregation | Grouped metrics and filtering order | `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `GROUP BY`, `HAVING` |
| `sql_04` Joins | Table relationships, cardinality, unmatched rows | `INNER`, `LEFT`, `RIGHT`, `FULL OUTER`, `CROSS`, self join |
| `sql_05` Subqueries and CTEs | Multi-step query structure | Scalar/correlated subqueries, `EXISTS`, `NOT EXISTS`, CTEs, recursive CTE concepts |
| `sql_06` Window Functions | Ranking, comparison, and calculations that preserve row grain | `OVER`, `PARTITION BY`, `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`, running totals, moving averages |
| `sql_07` Analytical SQL | Business metrics and time-based analysis | Segmentation, cohorts, retention, funnels, revenue, YoY/MoM, rolling metrics |
| `sql_08` Data Quality | Completeness, consistency, integrity, and grain | Duplicate, missing-value, validation, and referential-integrity checks |
| `sql_09` SQL Optimization | Query plans and evidence-based performance work | Indexes, scans, filters, join optimization, execution plans |
| `sql_10` SQL Analytics Projects | End-to-end business analysis and handoff | E-commerce, retention, revenue, product performance, customer lifetime value |

## Python for Data Analytics

| Module | Coverage | Important functions, syntax, or concepts |
|---|---|---|
| `py_01` Python Fundamentals | Values, control flow, reusable logic | Variables, types, operators, conditions, loops, functions, modules, exceptions |
| `py_02` Data Structures | Choosing data representations | Lists, tuples, dictionaries, sets, comprehensions |
| `py_03` NumPy | Numeric arrays and vectorized work | Arrays, indexing, slicing, broadcasting; lesson examples use `np.array()`, `np.mean()`, `np.nanmean()` |
| `py_04` Pandas Fundamentals | Tabular data inspection and aggregation | Series, DataFrame, file reading, selection, filtering, sorting, `.groupby()`, `.sum()` |
| `py_05` Data Cleaning | Missing, duplicated, invalid, and unusual data | Types, strings, dates, outliers, validation; lesson examples use `pd.to_numeric()`, `.mask()`, `.notna()` |
| `py_06` Data Transformation | Combining and reshaping data | Merge/join, concat, pivot, melt, `apply`, `transform`, aggregation; lesson example uses `.merge()` with cardinality checks |
| `py_07` Exploratory Data Analysis | Distributions, patterns, and caveats | Descriptive statistics, correlation, segmentation, trends, outliers; lesson examples use `.agg()` and `.nunique()` |
| `py_08` Data Visualization | Visual choices and communication | Matplotlib, Seaborn, chart selection, labels, visual principles |
| `py_09` Reusable Analytics Workflows | Reproducible analysis | Functions, files, modular code, pipelines, logging, basic testing |
| `py_10` Python Analytics Projects | End-to-end analytics and reporting | Sales, customer behavior, marketing, products, segmentation, automated reporting |

## Power BI

| Module | Coverage | Important functions, syntax, or concepts |
|---|---|---|
| `pbi_01` BI Fundamentals | Questions, KPIs, reports, and dashboards | KPI definition, report vs dashboard, data storytelling |
| `pbi_02` Data Connection | Sources and load modes | Excel, CSV, databases, Import, DirectQuery concepts |
| `pbi_03` Power Query | Profiling and transformation | Types, filtering, merge, append, custom columns, M, query folding |
| `pbi_04` Data Modeling | Grain and relationships | Fact/dimension, Star/Snowflake schema, cardinality, filter direction, date table |
| `pbi_05` DAX Fundamentals | Measures and calculated columns | `SUM`, `SUMX`, `COUNTROWS`, `DISTINCTCOUNT`, `CALCULATE`, `FILTER`, `ALL`, `REMOVEFILTERS`, `DIVIDE` |
| `pbi_06` DAX Advanced | Context and advanced calculations | Row/filter context, context transition, iterators, variables, time intelligence (lesson example: `DATEADD()`), ranking, dynamic measures |
| `pbi_07` Dashboard Design | Layout and interaction | Visual choice, KPI cards, charts, slicers, drill-through, tooltips, navigation, accessibility |
| `pbi_08` Business Storytelling | Evidence and recommendations for stakeholders | Observation, interpretation, caveat, recommendation, insight communication |
| `pbi_09` Performance and Governance | Operational quality and controls | Model/DAX performance, refresh, RLS, workspaces, deployment, governance |
| `pbi_10` Power BI Projects | End-to-end BI delivery | Question → model → measure → visual → handoff and acceptance criteria |

## Terms and scope

- When a learner asks for **functions**, distinguish actual functions from SQL clauses (`WHERE`, `GROUP BY`, `HAVING`), expressions (`CASE WHEN`), casts (`CAST`), language features, and Power Query operations.
- A request for “important functions in the program” is broad by default: cover SQL, Python, and Power BI, or state a clearly labeled narrower interpretation before answering.
- This map is an index, not permission to invent methods that are absent from the curriculum. For exact syntax, examples, caveats, and dialect behavior, read the linked domain lesson and its source material.

## Canonical sources

- SQL: `../skills/sql/curriculum/module_catalog.yaml` and `../skills/sql/curriculum/learning_roadmap.md`
- Python: `../skills/python/curriculum/module_catalog.yaml` and `../skills/python/curriculum/learning_roadmap.md`
- Power BI: `../skills/power_bi/curriculum/module_catalog.yaml` and `../skills/power_bi/curriculum/learning_roadmap.md`
- Shared teaching method: `../agent/teaching_method.md`
