# Best practices dùng chung

- Chốt grain và metric definition trước query/model/visual.
- Lưu raw inputs hoặc provenance; không sửa nguồn âm thầm.
- Đặt tên biểu đạt business meaning, type, unit và period.
- Xử lý missing/duplicates theo business policy, ghi số lượng ảnh hưởng.
- Kiểm join cardinality, denominator, boundary dates và zero baseline.
- Đối chiếu detail với aggregate; tách test data giả lập khỏi dữ liệu thật.
- Với SQL, phân biệt ANSI và engine-specific behavior; đo plan trên workload đại diện.
- Với Python, pin dependencies trong môi trường thực tế, kiểm schema và tránh hidden state.
- Với Power BI, ưu tiên star schema; phân biệt M/DAX; kiểm filter behavior và Service/license dependencies.
- Trình bày evidence, interpretation, recommendation và caveat riêng biệt.
- Không tuyên bố code/query đã chạy nếu không có execution evidence.
