# Lời giải và reasoning — Retention và cohort

## power_bi_ex01 — Beginner
Kiểm tra khóa order_id và grain; lọc paid, dùng khoảng ngày nửa mở; tính quantity × unit price rồi aggregate theo product. Kiểm tra count trước/sau join, NULL amount và reconciliation. Không gọi là net revenue nếu chưa trừ refund/discount.

## power_bi_ex02 — Intermediate
Giữ distinct order grain cho order count; join item để aggregate amount; group month/channel. Kiểm tra fanout, order không item, channel NULL, timezone và tổng reconciliation. Với Pandas kiểm cardinality merge; với Power BI dùng measure trên model đúng grain.

## power_bi_ex03 — Advanced
Tính first purchase month/customer; gán purchase vào cohort và month age; distinct count customer cohort-age. Chia cho cohort size ở age 0. Nêu calendar/timezone, dữ liệu chưa đủ quan sát, và test khách mua lặp, ngày thiếu, cohort biên.

## Review
Chấm theo rubric. Lời giải tốt giải thích giả định, grain, denominator, validation và caveat. Chấp nhận phương án khác nếu hợp lệ.
