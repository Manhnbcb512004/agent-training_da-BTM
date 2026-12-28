# Grain, aggregation và join safety

Grain là ý nghĩa của một row trong dataset. Ghi grain trước khi join, aggregate hoặc xây visual. Khóa duy nhất phải đúng ở grain đó; nếu không, join one-to-many có thể nhân measures. Đếm row, distinct keys và unmatched keys trước/sau join. Khi hợp nhất order header với order lines, order-level discount/tax không thể lặp trên từng line rồi cộng lại nếu chưa có allocation rule.

Aggregation đổi grain. SUM và COUNT(*) có tính cộng được trong điều kiện phù hợp; distinct counts, ratios và averages không cộng trực tiếp qua nhóm. Tổng ratio đúng thường phải dựng lại numerator/denominator. Weighted average = sum(value × weight) / sum(weight), với weight và missing policy rõ.

Phép kiểm tối thiểu: row count, uniqueness, NULL, referential integrity, min/max date, total reconciliation và output grain. Nếu totals đổi ngoài dự kiến sau join, dừng diễn giải và kiểm cardinality.
