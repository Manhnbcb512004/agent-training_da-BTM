# Khái niệm cốt lõi — SQL Analytics

## Grain trước phép tính
Grain mô tả một hàng đại diện cho gì. Ghi rõ grain của mỗi bảng trước join hoặc aggregate; nếu một order có nhiều item, join có thể nhân hàng. So sánh count và khóa duy nhất trước/sau phép nối.

## Logical query reasoning
WHERE lọc hàng đầu vào, GROUP BY tạo nhóm, HAVING lọc nhóm, SELECT biểu diễn kết quả. Window function tính trên cửa sổ hàng mà không gộp grain như GROUP BY. Trình bày theo logic dữ liệu, không dựa riêng vào thứ tự chữ trong truy vấn.

## NULL và ba giá trị logic
NULL biểu thị thiếu/không xác định; phép so sánh với NULL thường không cho TRUE/FALSE thông thường. Dùng IS NULL/IS NOT NULL và quyết định rõ cách aggregate xử lý thiếu. NULL trong join không khớp bằng phép bằng thông thường.

## Join cardinality
Một-một, một-nhiều và nhiều-nhiều tạo số hàng khác nhau. Trước aggregate, xác minh khóa và uniqueness; FULL/RIGHT JOIN không được hỗ trợ đồng nhất ở mọi engine. CROSS JOIN tạo tích Descartes.

## Metric contract
Mỗi metric cần population, numerator, denominator, time window, grain, currency và quy tắc status/refund. Cohort retention cần cohort definition và denominator theo cohort; tăng trưởng cần kỳ so sánh và quy tắc cho baseline bằng 0.

## Window ordering và frame
PARTITION BY chia nhóm; ORDER BY xác định thứ tự; frame xác định hàng tham gia. Tie handling ROW_NUMBER/RANK/DENSE_RANK khác nhau. LAST_VALUE và running metrics cần frame được xem xét rõ ràng.

## Portability và optimization
ANSI SQL làm nền; LIMIT, date arithmetic, recursive CTE, NULL ordering, execution plans và index behavior phụ thuộc engine. Đọc EXPLAIN/query plan và đo trước/sau trên dữ liệu phù hợp; không khẳng định index luôn tăng tốc.
