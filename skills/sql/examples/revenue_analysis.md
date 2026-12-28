# Ví dụ: doanh thu theo sản phẩm
Business scenario: cửa hàng cần doanh thu tháng 1 từ đơn paid. Schema: orders(order_id,status,order_date), order_items(order_id,product_id,quantity,unit_price); grain là một dòng sản phẩm trong đơn.

    SELECT i.product_id, SUM(i.quantity * i.unit_price) AS gross_revenue
    FROM order_items i JOIN orders o ON o.order_id = i.order_id
    WHERE o.status = 'paid' AND o.order_date >= '2025-01-01'
      AND o.order_date < '2025-02-01'
    GROUP BY i.product_id ORDER BY gross_revenue DESC;

Walkthrough: join theo khóa, lọc trước aggregate, group theo product; half-open date range tránh nhập nhằng timestamp. Expected output: một dòng mỗi product, gross_revenue giảm dần; con số phụ thuộc input. Interpretation: tổng giá trị dòng hàng paid, chưa trừ refund/discount. Common mistakes: fanout, thiếu status filter, BETWEEN timestamp, gọi gross là net. Cú pháp date có thể khác engine.
