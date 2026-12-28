# Khái niệm cốt lõi — Power BI

## Power Query M và DAX
Power Query/M biến đổi dữ liệu lúc nạp/refresh; DAX tính calculated columns, tables và measures trong model. Không dùng hai ngôn ngữ thay thế lẫn nhau; query folding phụ thuộc connector và bước biến đổi.

## Star schema và grain
Fact table lưu sự kiện/chỉ số ở grain xác định; dimension mô tả thực thể để filter/group. Ưu tiên quan hệ dimension-to-fact rõ ràng; kiểm uniqueness dimension key và tránh many-to-many nếu chưa có lý do.

## Measure và calculated column
Calculated column tính theo hàng và lưu trong model; measure tính khi query theo filter context. Chọn measure cho KPI tương tác; calculated column khi cần thuộc tính hàng/relationship/slicer và chấp nhận footprint.

## Row context và filter context
Row context duyệt hàng; filter context là tập lọc của visual, slicer và DAX. CALCULATE thay đổi filter context và có thể tạo context transition. Iterator như SUMX tạo row context; cần trace từng context.

## Time intelligence
Dùng Date dimension liên tục, quan hệ ngày phù hợp và định nghĩa fiscal/calendar rõ. So sánh kỳ cần xác định incomplete periods, timezone và baseline; hàm cụ thể phụ thuộc model và phiên bản.

## Visual semantics và accessibility
Chọn visual theo câu hỏi, hiển thị đơn vị, thời gian và filter; dùng màu có ý nghĩa, không chỉ màu sắc để truyền thông tin. Slicer, drill-through và tooltip cần hỗ trợ tác vụ, không gây rối.

## Performance và governance
Model nhỏ, quan hệ gọn và measure có chủ đích thường dễ duy trì. RLS, refresh, workspace, sharing và deployment phụ thuộc Power BI Service, tenant configuration và license; kiểm chứng trong môi trường mục tiêu.
