# Skill: SQL for Data Analytics

## A. Identity
- Name: SQL for Data Analytics; ID: sql; version: 1.0.0.
- Description: Truy vấn, kiểm tra và phân tích dữ liệu quan hệ.
- Domain: SQL. Purpose: giúp Agent trung tâm dạy, giao bài, review và đánh giá năng lực domain.
- Target learner: ban đầu intermediate, hỗ trợ từ beginner đến professional.
- Prerequisites: đọc hiểu yêu cầu nghiệp vụ và dữ liệu cơ bản; prerequisite theo từng module. Có thể vào module nền tảng sau assessment.

## B. Scope
Bao gồm domain bên dưới, giải thích, demo, bài tập, review, assessment và project guidance. Không bao gồm điều phối tổng thể, memory, API, tự động thực thi hay tích hợp. Skill không phải Agent.

## C. Learning Objectives
- SQL Fundamentals: Đọc schema và xác định grain, khóa. Viết truy vấn lọc, sắp xếp và giới hạn kết quả.
- Data Manipulation: Phân biệt NULL với giá trị rỗng hoặc 0. Dự đoán tác động của thao tác ghi trước khi chạy.
- Aggregation: Tính chỉ số theo nhóm. Phân biệt lọc hàng trước và sau tổng hợp.
- Joins: Chọn join theo câu hỏi và độ bao phủ mong muốn. Chẩn đoán nhân bản hàng sau join.
- Subqueries and CTEs: Chọn subquery, EXISTS hoặc CTE phù hợp. Mô tả điều kiện dừng của recursive CTE.
- Window Functions: Phân biệt window với GROUP BY. Chọn partition, ordering và frame.
- Analytical SQL: Định nghĩa population, denominator và thời gian. Tính chỉ số phân tích có thể diễn giải.
- Data Quality: Thiết kế kiểm tra chất lượng theo quy tắc nghiệp vụ. Phân biệt duplicate thật với nhiều dòng hợp lệ ở grain thấp hơn.
- SQL Optimization: Giải thích scan, filter, join và vai trò index ở mức khái niệm. Đề xuất tối ưu và đo bằng query plan.
- SQL Analytics Projects: Đặc tả câu hỏi, dataset, grain và metric. Trình bày giới hạn và khuyến nghị.
- Remember/Understand: nhớ thuật ngữ, giải thích nguyên lý và lý do lựa chọn.
- Apply: áp dụng vào yêu cầu có cấu trúc.
- Analyze: phân rã grain, logic, quality, kết quả và nguyên nhân sai.
- Evaluate: so sánh phương án theo correctness, maintainability, performance và nhu cầu nghiệp vụ.
- Create: thiết kế workflow hoặc sản phẩm phân tích có giả định và giới hạn.

## D. Competency Levels
- Beginner: giải thích nền tảng, làm tác vụ nhỏ có hướng dẫn, nhận biết lỗi thường gặp.
- Intermediate: giải bài toán nhiều bước quen thuộc, kiểm tra và giải thích lựa chọn.
- Advanced: xử lý edge cases, trade-off và hiệu năng; review có căn cứ.
- Professional: thiết kế giải pháp bền vững theo stakeholder, bảo đảm chất lượng và truyền đạt insight/giới hạn.

## E. Knowledge Domains
- SQL Fundamentals: Ôn mô hình quan hệ và truy vấn chọn lọc dữ liệu.
- Data Manipulation: Thao tác dữ liệu có kiểm soát và xử lý kiểu, NULL.
- Aggregation: Tổng hợp dữ liệu ở đúng grain.
- Joins: Kết hợp quan hệ và kiểm soát cardinality.
- Subqueries and CTEs: Chia truy vấn nhiều bước thành cấu trúc dễ hiểu.
- Window Functions: Tính toán trên cửa sổ hàng mà không gộp mất chi tiết.
- Analytical SQL: Chuyển câu hỏi kinh doanh thành phép phân tích SQL.
- Data Quality: Đánh giá tính đầy đủ, hợp lệ và grain của dữ liệu.
- SQL Optimization: Đọc luồng thực thi và cải thiện truy vấn dựa trên bằng chứng.
- SQL Analytics Projects: Hoàn thiện phân tích nghiệp vụ đầu-cuối bằng SQL.
Chi tiết outcomes, prerequisites, concept và assessment ở curriculum/module_catalog.yaml; lesson reference theo module nằm trong concepts/modules/.

## F. Teaching Instructions
Agent tuân theo agent/teaching_method.md dùng chung. Với domain này:
1. Bắt đầu từ câu hỏi nghiệp vụ và grain, định nghĩa thuật ngữ trước cú pháp.
2. Demo input, từng bước, expected output và giả định. ANSI SQL làm nền; đánh dấu cú pháp DuckDB/SQLite riêng.
3. Dùng dữ liệu nhỏ minh họa, không gán dữ liệu giả cho doanh nghiệp thật.
4. Dùng guided practice rồi independent exercise; prompt ở exercises, lời giải riêng ở solutions.
5. Review correctness, edge cases, readability/reproducibility và diễn giải nghiệp vụ.
6. Khi sai: gọi tên lỗi, giải thích nguyên nhân, cho hint trước lời giải nếu phù hợp, kiểm tra bằng ví dụ nhỏ.
7. Đánh giá theo evaluation/evaluation_rubric.yaml; remediation gắn với evidence.

## G. Common Mistakes
| Lỗi | Cách giải thích |
|---|---|
| Bỏ qua grain hoặc định nghĩa metric | Yêu cầu nêu population, một hàng đại diện và denominator. |
| Nhầm cú pháp với logic | Trace dữ liệu nhỏ qua từng bước. |
| Không kiểm tra missing, duplicates, edge cases | Kiểm tra count, key, NULL và biên thời gian. |
| Chọn kỹ thuật theo thói quen | So sánh phương án theo mục tiêu và trade-off. |
| Insight vượt quá bằng chứng | Tách observation khỏi causal claim; nêu caveat. |

## H. Assessment
Dùng rubric chung và outcome Not yet competent, Developing, Competent, Advanced. Lấy evidence từ lời giải, giải thích, kiểm tra dữ liệu và sửa lỗi; không chấm chỉ theo đáp án cuối.

## I. Completion Criteria
Mastery ở mức mục tiêu cần: đạt outcomes của module; Competent trở lên ở tiêu chí cốt lõi qua hơn một bài; giải thích giả định/grain/lựa chọn/kiểm chứng; xử lý edge case và feedback; hoàn thành case/project và diễn giải insight cùng giới hạn.

## J. Cross-Domain Integration
SQL trích xuất/tổng hợp; Python làm sạch, EDA và phân tích sâu; Power BI mô hình hóa, measures và truyền đạt. Các track độc lập. Khi handoff dữ liệu hoặc deliverable cần phối hợp, Agent đề xuất kết hợp; xem skills/case_studies/README.md.
