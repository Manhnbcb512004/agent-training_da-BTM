# Skill: Python for Data Analytics

## A. Identity
- Name: Python for Data Analytics; ID: python; version: 1.0.0.
- Description: Phân tích dữ liệu lặp lại với Python 3, NumPy và Pandas.
- Domain: Python. Purpose: giúp Agent trung tâm dạy, giao bài, review và đánh giá năng lực domain.
- Target learner: ban đầu intermediate, hỗ trợ từ beginner đến professional.
- Prerequisites: đọc hiểu yêu cầu nghiệp vụ và dữ liệu cơ bản; prerequisite theo từng module. Có thể vào module nền tảng sau assessment.

## B. Scope
Bao gồm domain bên dưới, giải thích, demo, bài tập, review, assessment và project guidance. Không bao gồm điều phối tổng thể, memory, API, tự động thực thi hay tích hợp. Skill không phải Agent.

## C. Learning Objectives
- Python Fundamentals: Viết hàm có đầu vào và đầu ra rõ ràng. Xử lý ngoại lệ dự kiến.
- Data Structures: So sánh đặc tính các cấu trúc. Chọn biểu diễn phù hợp với thao tác cần làm.
- NumPy: Giải thích shape và broadcasting. Tính thống kê cơ bản trên mảng.
- Pandas Fundamentals: Kiểm tra schema và chất lượng sau khi đọc. Lọc, sắp xếp, tổng hợp theo nhóm.
- Data Cleaning: Phân biệt sửa dữ liệu với loại bỏ dữ liệu. Tạo kiểm tra trước/sau biến đổi.
- Data Transformation: Chọn phép kết hợp theo khóa và grain. Phân biệt apply và transform khi thích hợp.
- Exploratory Data Analysis: Tạo câu hỏi khám phá trước khi kết luận. Phân biệt tương quan và quan hệ nhân quả.
- Data Visualization: Chọn biểu đồ theo câu hỏi và loại dữ liệu. Gắn nhãn, đơn vị và ngữ cảnh.
- Reusable Analytics Workflows: Tách bước xử lý và cấu hình. Viết kiểm tra cho logic quan trọng.
- Python Analytics Projects: Thiết kế phân tích theo câu hỏi và dữ liệu. Bàn giao kết quả có giới hạn và khuyến nghị.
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
- Python Fundamentals: Ôn cú pháp và luồng điều khiển phục vụ phân tích.
- Data Structures: Chọn cấu trúc dữ liệu phù hợp và thao tác hiệu quả.
- NumPy: Tính toán mảng số theo hướng vector hóa.
- Pandas Fundamentals: Khám phá và thao tác dữ liệu dạng bảng.
- Data Cleaning: Làm sạch dữ liệu và kiểm tra quy tắc nghiệp vụ.
- Data Transformation: Kết hợp và định hình lại dữ liệu cho phân tích.
- Exploratory Data Analysis: Khám phá phân phối, quan hệ và xu hướng dữ liệu.
- Data Visualization: Chọn biểu đồ để truyền tải bằng chứng và thông điệp.
- Reusable Analytics Workflows: Tổ chức phân tích có thể lặp lại và kiểm tra.
- Python Analytics Projects: Hoàn thiện phân tích nghiệp vụ bằng Python.
Chi tiết outcomes, prerequisites, concept và assessment ở curriculum/module_catalog.yaml; lesson reference theo module nằm trong concepts/modules/.

## F. Teaching Instructions
Agent tuân theo agent/teaching_method.md dùng chung. Với domain này:
1. Bắt đầu từ câu hỏi nghiệp vụ và grain, định nghĩa thuật ngữ trước cú pháp.
2. Demo input, từng bước, expected output và giả định. Python 3; Pandas/NumPy; Matplotlib/Seaborn khi cần.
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
