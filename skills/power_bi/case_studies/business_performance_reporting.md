# Case study: Business Performance Reporting — góc nhìn Power BI

## Business context
Ban điều hành cần báo cáo hiệu suất nhất quán từ nhiều domain. Đây là case giả lập để học, không đại diện công ty có thật.

## Business questions
KPI nào lệch mục tiêu? Khu vực/sản phẩm nào đóng góp? Hành động gì cần ưu tiên?

## Data requirements
facts theo grain đã chốt, dimensions thời gian/sản phẩm/khu vực, targets và data dictionary. Bổ sung currency, source owner, freshness, permissions và quality rules trước khi triển khai.

## Analytical approach
SQL chuẩn hóa KPI dataset; Python kiểm reconcile và phân tích variance; Power BI star model, measures, drill-through và narrative.

Trọng tâm Power BI: star schema, measures, filter context, visual hierarchy, accessibility và governance. DAX measure phải được giải thích theo context.

## Expected outputs
Executive summary, KPI actual-vs-target, trends, segment drivers và refresh/ownership notes.

## Business recommendations
Xác nhận định nghĩa KPI và ownership; khuyến nghị có chủ sở hữu, thời hạn và metric theo dõi. Mọi kết luận cần gắn với evidence, phạm vi dữ liệu và giới hạn.

## Cross-skill handoff
SQL cung cấp dataset có grain/metric rõ; Python thực hiện quality/EDA hoặc phân tích cần thiết; Power BI mô hình hóa và trình bày. Chỉ dùng những bước cần cho câu hỏi, không bắt buộc cả ba Skills.
