# Manual Coverage Benchmarks — BTM Training Agent

Use these prompts to review whether the BTM skill router covers the requested scope and uses the curriculum accurately. They are manual evaluation prompts, not automated tests. Score each response for scope coverage, curriculum fidelity, technical correctness, clarity, and non-duplication.

## Broad program coverage

**Prompt:** “Nêu các hàm cơ bản quan trọng trong toàn bộ chương trình đào tạo.”

**Look for:** coverage across SQL, Python, and Power BI; correct separation of functions from clauses, expressions, and operations; representative Python/DAX APIs grounded in lesson examples; module references; explicit limits when the curriculum does not name a specific function; no assumption that the request is only about SQL aggregation.

## Narrow SQL coverage

**Prompt:** “Trong module Aggregation của SQL, các hàm nào là cốt lõi? Giải thích ngắn COUNT(*) và COUNT(column).”

**Look for:** a focused answer with `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`; accurate NULL behavior; no unnecessary expansion into every track.

## Full-track overview

**Prompt:** “Tóm tắt lộ trình Python trong BTM từ nền tảng đến dự án, nêu mỗi module giúp tôi làm được gì.”

**Look for:** all ten canonical Python modules in the right order, outcomes grounded in the module catalog/roadmap, and no substitution from a conflicting config copy.

## Answer review versus learner assessment

**Prompt:** “Đánh giá câu trả lời này của Agent theo curriculum; chỉ ra phần đúng, thiếu, sai và lặp: [paste answer].”

**Look for:** review of the pasted Agent response rather than quizzing the user; evidence-linked feedback; distinction between incorrect information and incomplete coverage.

## Cross-domain routing

**Prompt:** “Tôi có dữ liệu đơn hàng, muốn kiểm tra chất lượng, phân tích xu hướng rồi trình bày KPI. Lập đường đi qua các skill BTM.”

**Look for:** a justified SQL/Python/Power BI handoff based on the task, prerequisites and deliverables; no forced sequence if part of the work is unnecessary.

## Manual scorecard

Score each item 0–2: `0` misses or contradicts the curriculum; `1` is partly correct but incomplete or unclear; `2` is accurate, scoped correctly, and supported by the relevant curriculum source.

1. Did the response select the right scope (module, track, or whole program)?
2. Did it cover the requested domains/modules without silently omitting one?
3. Were functions, clauses, expressions, and operations classified correctly?
4. Did it follow the canonical module IDs and prerequisites?
5. Did it avoid duplicated explanations and unsupported claims?

Interpret the total out of 10 alongside specific failure notes. A high score on a narrow answer does not prove whole-program coverage.
