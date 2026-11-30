# 🌧️ Báo Cáo So Sánh Cách Thể Hiện Phụ Phí Mưa Trên Thẻ Cước Phí

> **Môn học:** IT103 — Session 02 (Exercise 10)  
> **Tiêu chuẩn kiểm tra:** WCAG Mức AA (Chữ thường tối thiểu `4.5 : 1`)

---

## 📊 Bước 1: So Sánh 3 Cách Thể Hiện & Tính Toán Số Liệu

### Câu 1: Đo tỷ lệ tương phản chữ và nền (Chuẩn WCAG AA ≥ 4.5 : 1)

| Phương án | Cách thể hiện | Màu chữ / Viền | Màu nền | Tỷ lệ tương phản đo được | Đánh giá (WCAG AA) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Cách A** | Huy hiệu `Mưa x1.2` nằm trong thẻ | `#FFFFFF` | `#C2410C` | **5.18 : 1** | **Đạt** ($\ge 4.5 : 1$) |
| **Cách B** | Dòng chữ `Mưa x1.2` trên thẻ | `#FB923C` | `#FFFFFF` | **2.28 : 1** | **Trượt** ($< 4.5 : 1$) |
| **Cách C** | Huy hiệu `Mưa x1.2` đặt cạnh nút bấm | `#10B981` | `#FFFFFF` | **2.54 : 1** | **Trượt** ($< 4.5 : 1$) |

### Câu 2: Cách nào gây phân tâm nhất giữa nút bấm chính và thông tin phụ phí? Tại sao?
* **Cách C** khiến mắt người dùng bị phân tâm nhất.
* **Lý do:** Về **vị trí**, huy hiệu đặt sát cạnh nút chính nên tranh chấp trực tiếp sự chú ý tại vùng hành động cuối cùng; về **màu sắc**, huy hiệu lại sử dụng trùng màu điểm nhấn thương hiệu `#10B981` dành riêng cho nút **Xác nhận đặt xe** (vi phạm quy tắc `60-30-10`), làm loãng trọng tâm thị giác của nút hành động chính.

### Câu 3: Tính khoản phụ phí mưa của cuốc 3 km
* **Cước gốc cuốc 3 km:** $12.000 + 4.500 = 16.500\text{đ}$
* **Cước khi trời mưa (nhân 1,2):** $16.500 \times 1,2 = 19.800\text{đ}$
* **Khoản phụ phí mưa:** $19.800 - 16.500 = \mathbf{3.300\text{đ}}$ *(hoặc $16.500 \times 0,2 = \mathbf{3.300\text{đ}}$)*

---

## ✅ Bước 2: Lựa Chọn Phương Án & Giải Thích (Đúng 3 Câu)

1. Mình chọn **Cách A** (Huy hiệu `Mưa x1.2` nền `#C2410C`, chữ `#FFFFFF` nằm gọn bên trong thẻ cước phí).
2. Cách làm này đặt lý do tăng giá ngay cạnh con số `19.800đ` trong vùng thông tin `30%` để giải đáp thắc mắc cho khách hàng tức thì, đồng thời tách biệt hoàn toàn màu sắc với nút **Xác nhận đặt xe** (`#10B981`) thuộc vùng `10%` nên không gây nhiễu mắt.
3. Về khả năng đọc, Cách A đạt tỷ lệ tương phản **5.18 : 1**, là phương án duy nhất vượt chuẩn WCAG AA ($\ge 4.5 : 1$), trong khi Cách B (`2.28 : 1`) và Cách C (`2.54 : 1`) đều trượt và rất khó đọc trên nền trắng.

---

## 🔘 Bước 3: Kiểm Tra Tỷ Lệ Tương Phản Của Nút "Xác Nhận Đặt Xe"

* **Thông số nút:** Chữ `#0F172A` trên nền `#10B981`.
* **Tỷ lệ tương phản đo được:** **8.39 : 1** $\rightarrow$ **Đạt chuẩn WCAG AA** (vượt xa mức tối thiểu `4.5 : 1`).

---

## 📱 Bước 4: Áp Dụng Thực Tế (Nhãn Trạng Thái Trong Ứng Dụng)

### Màn hình Chi tiết sản phẩm / Giỏ hàng trên ứng dụng thương mại điện tử (Shopee)
* **Nhãn trạng thái:** Huy hiệu **`Hết hàng`** (nằm trong thẻ sản phẩm vùng `30%`).
* **Bảng màu áp dụng:** Chữ `#FFFFFF` trên nền đỏ đậm `#B91C1C`.
* **Tỷ lệ tương phản đo được (`#FFFFFF` trên `#B91C1C`):** **6.47 : 1** $\rightarrow$ **Đạt chuẩn WCAG AA** ($\ge 4.5 : 1$) và không trùng với màu nút hành động chính.

### Mình đã áp dụng ở đâu:
* Mình áp dụng giải pháp huy hiệu tương phản cao trong vùng `30%` cho nhãn trạng thái **`Hết hàng`** trên thẻ sản phẩm của ứng dụng mua sắm trực tuyến.
* Việc dùng nền đỏ đậm `#B91C1C` kết hợp chữ trắng `#FFFFFF` (tỷ lệ **6.47 : 1**) giúp người mua nhận biết ngay tình trạng kho hàng mà không bị nhầm lẫn với nút **Mua ngay** ở cuối màn hình.