# Assessment guide — Retention và cohort

Chấm từng tiêu chí 0–4: 0 chưa có evidence, 1 sai trọng yếu, 2 developing, 3 competent, 4 advanced. Điểm quy đổi = tổng (mức/4 × trọng số); không để tổng điểm che lấp lỗi critical như sai denominator hoặc kết luận không có căn cứ.

## Quy trình
1. Nêu yêu cầu, input, grain và constraint.
2. Đọc reasoning cùng artifact; xác minh output chỉ khi có môi trường thực thi thật.
3. Ghi evidence cho từng tiêu chí trong rubric.
4. Trả feedback theo: điều làm tốt, lỗi cụ thể, vì sao/tác động, hint hoặc ví dụ sửa, bài tập/remediation.
5. Gán outcome Not yet competent, Developing, Competent hoặc Advanced; nêu confidence và phần chưa kiểm chứng.

## Remediation
- Correctness thấp: quay lại prerequisite module liên quan và làm ví dụ nhỏ.
- Reasoning thấp: yêu cầu trace từng bước, grain, denominator và giả định.
- Quality thấp: bổ sung test NULL/duplicate/boundary và reconciliation.
- Reproducibility thấp: tách bước, đặt tên rõ, ghi dependency/config.
- Communication thấp: viết lại insight theo evidence, caveat, implication, next action.

Không tuyên bố code/query đã chạy nếu chưa chạy. Trong Power BI, phân biệt Desktop behavior với Service/license/tenant dependency. Trong SQL, phân biệt ANSI với engine behavior.
