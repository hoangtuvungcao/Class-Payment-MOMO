**# Hướng dẫn chạy demo thanh toán VNPay bằng NodeJS
**

## 0. Demo sản phẩm (Luồng thanh toán MoMo)

### 1️⃣ Bắt đầu thanh toán (Frontend gọi API)
<img src="./assets/01.png" alt="Bắt đầu thanh toán" width="500"/>

---

### 2️⃣ Chuyển sang cổng thanh toán MoMo
<img src="./assets/02.png" alt="Chuyển sang cổng MoMo" width="500"/>

---

### 3️⃣ Người dùng mở App MoMo và xác nhận thanh toán
<img src="./assets/03.jpg" alt="Vào App MoMo thanh toán" width="500"/>

---

### 4️⃣ MoMo redirect về Backend (return + IPN gửi data)
<img src="./assets/04.png" alt="MoMo trả kết quả về backend" width="500"/>


# 1. Luồng xử lý

```
User (Frontend)
   |
   | 1. Nhấn "Thanh toán"
   ▼
Backend (Server)
   | - Tạo orderId
   | - Gọi API MoMo (signature)
   | - Nhận payUrl
   ▼
Frontend
   | 2. Redirect sang payUrl (MoMo)
   ▼
MoMo Gateway (UI)
   | 3. User mở app MoMo / quét QR -> thanh toán
   |
   | Sau khi thanh toán:
   |    ├─ Redirect về returnUrl (trên browser)
   |    └─ Gửi IPN về notifyUrl (server-to-server)
   ▼
Backend
   | 4. Xác minh chữ ký, cập nhật DB
   ▼
Hoàn tất

```

---


Cảm ơn bạn đã quan tâm & chúc bạn học tập hiệu quả! Have a nice day <3!!
