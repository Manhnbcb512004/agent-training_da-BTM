# Lộ trình — SQL for Data Analytics

Lộ trình gợi ý theo prerequisite, không bắt buộc tuyến tính. Người học có thể chứng minh trước năng lực.

## sql_01 — SQL Fundamentals

Ôn mô hình quan hệ và truy vấn chọn lọc dữ liệu. Độ khó: intermediate. Prerequisites: không bắt buộc.

Có thể làm được: Truy vấn đúng tập hàng và giải thích khóa, grain. Thực hành/assessment: Thực hành truy vấn trên schema bán hàng nhỏ.

## sql_02 — Data Manipulation

Thao tác dữ liệu có kiểm soát và xử lý kiểu, NULL. Độ khó: intermediate. Prerequisites: sql_01.

Có thể làm được: Chọn chuyển đổi kiểu và điều kiện NULL đúng; nhận diện rủi ro DML. Thực hành/assessment: Review truy vấn làm sạch và thao tác dữ liệu.

## sql_03 — Aggregation

Tổng hợp dữ liệu ở đúng grain. Độ khó: intermediate. Prerequisites: sql_01.

Có thể làm được: Tạo metric có grain và mẫu số rõ ràng. Thực hành/assessment: Giải bài toán doanh thu theo tháng và danh mục.

## sql_04 — Joins

Kết hợp quan hệ và kiểm soát cardinality. Độ khó: intermediate. Prerequisites: sql_01, sql_03.

Có thể làm được: Giải thích cardinality, unmatched rows và tác động lên aggregate. Thực hành/assessment: Kiểm tra join bằng count và khóa duy nhất.

## sql_05 — Subqueries and CTEs

Chia truy vấn nhiều bước thành cấu trúc dễ hiểu. Độ khó: intermediate. Prerequisites: sql_03, sql_04.

Có thể làm được: Tạo pipeline truy vấn nhiều bước với grain rõ ràng. Thực hành/assessment: Tìm khách hàng có/không có giao dịch và phân tầng doanh thu.

## sql_06 — Window Functions

Tính toán trên cửa sổ hàng mà không gộp mất chi tiết. Độ khó: advanced. Prerequisites: sql_03, sql_04.

Có thể làm được: Tạo ranking, so sánh kỳ trước và metric lũy kế đúng. Thực hành/assessment: Review tie handling và frame mặc định.

## sql_07 — Analytical SQL

Chuyển câu hỏi kinh doanh thành phép phân tích SQL. Độ khó: advanced. Prerequisites: sql_05, sql_06.

Có thể làm được: Tạo phân tích nhất quán, kiểm tra được và nêu giả định. Thực hành/assessment: Xây truy vấn cohort hoặc funnel từ bảng giao dịch.

## sql_08 — Data Quality

Đánh giá tính đầy đủ, hợp lệ và grain của dữ liệu. Độ khó: advanced. Prerequisites: sql_02, sql_03, sql_04.

Có thể làm được: Báo cáo lỗi dữ liệu cùng tác động và cách xử lý. Thực hành/assessment: Viết bộ truy vấn kiểm tra dữ liệu bán hàng.

## sql_09 — SQL Optimization

Đọc luồng thực thi và cải thiện truy vấn dựa trên bằng chứng. Độ khó: advanced. Prerequisites: sql_04, sql_05, sql_06.

Có thể làm được: Biện minh thay đổi bằng kế hoạch/đo lường, không đoán. Thực hành/assessment: So sánh hai cách viết tương đương.

## sql_10 — SQL Analytics Projects

Hoàn thiện phân tích nghiệp vụ đầu-cuối bằng SQL. Độ khó: professional. Prerequisites: sql_07, sql_08.

Có thể làm được: Bàn giao truy vấn tái lập được và kết luận nghiệp vụ. Thực hành/assessment: Project review theo rubric chung.
