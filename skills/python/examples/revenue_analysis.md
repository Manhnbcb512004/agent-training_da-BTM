# Ví dụ: doanh thu paid với Pandas
Business scenario: tính tổng amount của đơn đã thanh toán. Input minh họa: order_id=[1,2,3], status=[paid,paid,cancelled], amount=[100,80,50].

    import pandas as pd
    orders = pd.DataFrame({"order_id":[1,2,3],
      "status":["paid","paid","cancelled"], "amount":[100.,80.,50.]})
    paid = orders.loc[orders["status"].eq("paid")].copy()
    revenue = paid["amount"].sum()
    summary = paid.groupby("status", as_index=False)["amount"].sum()

Walkthrough: boolean mask lọc hàng, copy rõ ràng, sum tổng và groupby tạo bảng tóm tắt. Expected output: revenue=180.0; summary có status paid, amount 180.0 (suy ra từ input, không phải tuyên bố chạy code). Interpretation: hai paid order tổng amount 180; cần xác minh currency/refund/duplicate. Common mistakes: không lọc cancelled, amount dạng string, join nhân bản. Cài pandas: python -m pip install pandas.
