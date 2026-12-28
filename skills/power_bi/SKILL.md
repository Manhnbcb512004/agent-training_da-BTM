# Skill: Power BI for Business Intelligence

## A. Identity
- Name: Power BI for Business Intelligence; ID: power_bi; version: 1.0.0.
- Description: Mô hình hóa, tính toán và truyền đạt insight bằng Power BI Desktop.
- Domain: Power BI. Purpose: giúp Agent trung tâm dạy, giao bài, review và đánh giá năng lực domain.
- Target learner: ban đầu intermediate, hỗ trợ từ beginner đến professional.
- Prerequisites: đọc hiểu yêu cầu nghiệp vụ và dữ liệu cơ bản; prerequisite theo từng module. Có thể vào module nền tảng sau assessment.

## B. Scope
Bao gồm domain bên dưới, giải thích, demo, bài tập, review, assessment và project guidance. Không bao gồm điều phối tổng thể, memory, API, tự động thực thi hay tích hợp. Skill không phải Agent.

## C. Learning Objectives
- BI Fundamentals: Phân biệt chỉ số, mục tiêu và chiều phân tích. Chọn hình thức báo cáo theo quyết định cần hỗ trợ.
- Data Connection: Mô tả trade-off cơ bản giữa Import và DirectQuery. Kiểm tra kiểu và chất lượng khi kết nối.
- Power Query: Phân biệt merge với append. Giải thích query folding ở mức khái niệm.
- Data Modeling: Xác định grain trước khi nối bảng. Chọn quan hệ và giải thích filter direction.
- DAX Fundamentals: Phân biệt measure với calculated column. Dùng CALCULATE và DIVIDE cho metric cơ bản.
- DAX Advanced: Giải thích context transition. Xây time comparison trên date table phù hợp.
- Dashboard Design: Chọn visual theo tác vụ. Thiết kế luồng đọc và interaction có chủ đích.
- Business Storytelling: Phân biệt observation, interpretation và recommendation. Nêu bằng chứng, caveat và hành động.
- Performance and Governance: Nhận diện yếu tố ảnh hưởng model size/performance. Giải thích RLS và phụ thuộc service/licensing.
- Power BI Projects: Kết nối câu hỏi, model, measure và visual. Bàn giao caveat, refresh và governance notes.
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
- BI Fundamentals: Định nghĩa câu hỏi, KPI và hình thức báo cáo.
- Data Connection: Chọn nguồn và chế độ kết nối theo nhu cầu.
- Power Query: Nạp, profile và biến đổi dữ liệu bằng M/Power Query.
- Data Modeling: Thiết kế quan hệ, grain và hướng lọc.
- DAX Fundamentals: Tạo measure và calculated column đúng ngữ cảnh.
- DAX Advanced: Phân tích row/filter context và phép tính nâng cao.
- Dashboard Design: Thiết kế tương tác, bố cục và khả năng tiếp cận.
- Business Storytelling: Kể câu chuyện dựa trên dữ liệu cho quyết định.
- Performance and Governance: Tối ưu, làm mới và quản trị nội dung BI.
- Power BI Projects: Tạo báo cáo BI đầu-cuối có thể trình bày và duy trì.
Chi tiết outcomes, prerequisites, concept và assessment ở curriculum/module_catalog.yaml; lesson reference theo module nằm trong concepts/modules/.

## F. Teaching Instructions
Agent tuân theo agent/teaching_method.md dùng chung. Với domain này:
1. Bắt đầu từ câu hỏi nghiệp vụ và grain, định nghĩa thuật ngữ trước cú pháp.
2. Demo input, từng bước, expected output và giả định. Phân biệt Power Query M và DAX. Service, refresh, sharing phụ thuộc tenant/license.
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
