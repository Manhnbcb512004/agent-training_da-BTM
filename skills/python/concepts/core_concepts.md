# Khái niệm cốt lõi — Python Analytics

## DataFrame, Series và index
DataFrame là bảng có nhãn, Series là một chiều; phép toán Pandas thường căn theo index. Sau merge/filter, kiểm tra shape, index và dtypes để tránh alignment ngoài ý muốn.

## Missing values và types
Missing không đồng nghĩa 0 hay chuỗi rỗng. Kiểm tra tỷ lệ thiếu và ý nghĩa nghiệp vụ trước khi drop/impute. Chuyển kiểu ngày, số và category tường minh; xác minh parse failures.

## Vectorization và broadcasting
NumPy thực hiện phép toán theo shape; broadcasting áp dụng khi chiều tương thích theo quy tắc NumPy. Kiểm tra shape trước phép tính để tránh kết quả hợp lệ về cú pháp nhưng sai ý nghĩa.

## Merge và grain
Chọn key, xác định cardinality và unmatched rows trước merge. Dùng validate khi phù hợp, kiểm số hàng và duplicate keys; merge không phải lúc nào cũng one-to-one.

## GroupBy, transform, pivot và melt
Aggregation đổi grain; transform trả kết quả căn theo hàng gốc; pivot đổi dạng wide, melt chuyển sang long. Chọn thao tác theo câu hỏi và document grain đầu ra.

## EDA và thống kê
Mô tả phân phối, missing, outlier và segment trước kết luận. Correlation không chứng minh causality; outlier có thể là lỗi hoặc tín hiệu. So sánh nhóm cần xem sample size và bias.

## Reproducibility
Tách load, validate, transform, analyze và output thành hàm/bước có tên. Ghi dependency, input assumptions và logging phù hợp; test logic với input nhỏ và edge cases. Matplotlib/Seaborn là lựa chọn trực quan hóa, không thay cho định nghĩa metric.
