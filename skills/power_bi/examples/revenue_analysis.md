# Ví dụ: measure doanh thu paid
Business scenario: báo cáo cần tổng giá trị dòng hàng thuộc đơn Paid. Input model: FactOrderLine grain một dòng sản phẩm/đơn, Quantity, UnitPrice, OrderStatus; Date và Product dimension liên kết 1:*.

    Paid Revenue =
    CALCULATE(
        SUMX(FactOrderLine, FactOrderLine[Quantity] * FactOrderLine[UnitPrice]),
        FactOrderLine[OrderStatus] = "Paid"
    )

Walkthrough: SUMX tính biểu thức theo dòng rồi cộng; CALCULATE áp filter status trong evaluation context hiện tại; slicer tiếp tục lọc qua relationships. Expected output: scalar theo filter context, giá trị tùy dữ liệu/model. Interpretation: chưa xử lý refund, tax hay currency. Common mistakes: dùng calculated column thay measure cho slicer, sai grain, nhầm Power Query M với DAX. Service features phụ thuộc license/tenant.
