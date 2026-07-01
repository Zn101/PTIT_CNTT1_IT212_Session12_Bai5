
---

# BÀI 5: Bài Tập Sáng Tạo - Xây Dựng Workflow Tích Hợp

### 1. Phân tích & Thiết kế luồng xử lý (Business Flow Design)

**1.1. Xác định Dữ liệu (Input / Output):**
* **Input (Đầu vào):** * `double orderAmount`: Giá trị đơn hàng (VNĐ).
    * `LocalDate purchaseDate`: Ngày mua hàng (Để xác định ngày thường hay cuối tuần).
    * `boolean isVip`: Trạng thái hạng thành viên của khách hàng (Có phải VIP hay không).
* **Output (Đầu ra):** * `int loyaltyPoints`: Tổng số điểm thưởng khách hàng nhận được (Chỉ lấy phần nguyên).

**1.2. Sơ đồ luồng xử lý (ASCII Flowchart):**

```text
[Khách hàng mua hàng]
      │
      ▼
(1) KIỂM TRA ĐẦU VÀO (Validation)
  ├─ Nếu orderAmount < 0 ───► Ném lỗi IllegalArgumentException
  └─ Nếu hợp lệ ────────────► Tiếp tục
      │
      ▼
(2) TÍNH ĐIỂM CƠ BẢN (Base Points)
  │ Công thức: orderAmount / 100,000 (Lấy phần nguyên)
  ▼
(3) XÉT DUYỆT NGÀY MUA (Weekend Bonus)
  ├─ Nếu là Thứ 7 hoặc Chủ Nhật ──► Điểm tạm tính = Điểm cơ bản * 2
  └─ Nếu là Ngày thường ──────────► Điểm tạm tính = Điểm cơ bản
      │
      ▼
(4) XÉT DUYỆT HẠNG THÀNH VIÊN (VIP Bonus)
  ├─ Nếu isVip == true ───────────► Điểm tổng = Điểm tạm tính * 1.2
  └─ Nếu isVip == false ──────────► Điểm tổng = Điểm tạm tính
      │
      ▼
[Trả về (int) Điểm tổng]