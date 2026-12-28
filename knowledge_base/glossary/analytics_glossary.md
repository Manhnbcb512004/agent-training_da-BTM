# Glossary

| Thuật ngữ | Nghĩa dùng trong project |
|---|---|
| Grain | Ý nghĩa của một hàng trong bảng/dataset. |
| Fact | Bảng sự kiện/đo lường ở grain đã xác định. |
| Dimension | Bảng mô tả thực thể dùng lọc/nhóm fact. |
| Measure | Chỉ số được tính theo query/filter context, đặc biệt trong DAX. |
| Metric contract | Định nghĩa population, công thức, grain, time window, exclusions, owner và source. |
| Cohort | Nhóm entity cùng mốc bắt đầu theo một rule. |
| Retention | Tỷ lệ cohort còn thỏa điều kiện active tại kỳ/age đã định. |
| Churn | Mất trạng thái active theo event hoặc ngưỡng inactivity được công bố. |
| Fanout | Tăng số hàng do join cardinality/duplicate key làm lặp dữ liệu. |
| Data lineage | Dấu vết nguồn và các bước biến đổi tạo ra dữ liệu/kết quả. |
| Query folding | Power Query đẩy một số phép biến đổi về nguồn khi connector hỗ trợ. |
| Row context | Ngữ cảnh hàng hiện tại trong DAX iterator/calculated column. |
| Filter context | Tập lọc ảnh hưởng phép tính DAX. |
| Right censoring | Chưa đủ thời gian quan sát để biết outcome tương lai của cohort. |
| Reconciliation | Đối chiếu metric/tổng giữa các bước hoặc nguồn kiểm soát. |
