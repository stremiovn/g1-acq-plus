# G1 ACQ Plus (`v8.0.0`) — Mô-đun SKU ẩn dùng thử miễn phí và giảm giá của Google One (iOS / Android)

> **Nguồn mã nguồn mở & Ghi nhận (Attribution & Credits)**
> - Dự án này được xây dựng mở rộng dựa trên dự án mã nguồn mở [**`crhywun/g1-acq`**](https://github.com/crhywun/g1-acq) (tác giả: [@crhywun](https://github.com/crhywun)), giữ lại kiến trúc cốt lõi của Shadowrocket về viết lại phản hồi `one.google.com`, thu thập SKU thụ động và báo cáo chẩn đoán cục bộ.
> - Cảm ơn [@cehomecambodia-lang](https://github.com/cehomecambodia-lang) đã đóng góp trong [PR #3](https://github.com/crhywun/g1-acq/pull/3) của dự án thượng nguồn: bản dùng thử miễn phí 1 tháng cho Ultra 20TB / 30TB (`g1.20tb.1month_eft.acq` / `g1.ai.ultra.1month_eft.acq`) và phương án dự phòng giảm 90% (90p) trong 3 tháng.
> - **Tính năng mới của nhánh này (`v8.0.0`)**: Thông qua `BillingClient`, quét toàn bộ hơn 15.000 tổ hợp tên ứng viên, lần đầu tiên khai phá và tích hợp **Google AI Pro (5 TB) dùng thử miễn phí \$0 trong 18 tháng / 15 tháng / 12 tháng / 12 tháng cho sinh viên**, **Google AI Plus (2 TB / 400 GB) dùng thử miễn phí \$0 trong 12 tháng**, **100 GB / 200 GB dùng thử miễn phí \$0 trong 12 tháng / 9 tháng**, v.v. với 45 gói dùng thử miễn phí và hơn 80 gói giảm giá ẩn, đồng thời bổ sung **「Bảng điều khiển chuyển đổi mục tiêu SKU bằng một cú nhấp chuột」 không cần sửa mã** vào trang báo cáo cục bộ trên Safari (`https://one.google.com/g1-sku-report`).

---

## 一、Điểm nâng cấp cốt lõi (`v8.0.0` so với bản gốc `v7.6.0`)

1. **Bổ sung SKU dùng thử miễn phí \$0 trong 18 tháng / 15 tháng / 12 tháng mở trực tiếp một lần cho Pro 5TB**:
   - Bản gốc mặc định viết lại `g1.ios.2tb.*` thành `g1.2tb.ai.12months_ip_90p` có trả phí (\$1.99/tháng × 12 tháng).
   - `v8.0.0` mặc định ưu tiên viết lại thành **`g1.2tb.ai.18months_eft` (Pro 5TB dùng thử miễn phí \$0 trong 18 tháng)** vừa được khai phá, đồng thời tích hợp sẵn 21 cấu hình SKU ẩn miễn phí/giá đặc biệt.
2. **「Chuyển đổi mục tiêu SKU bằng một cú nhấp chuột」 trên bảng điều khiển cục bộ Safari**:
   - Mở `https://one.google.com/g1-sku-report`, nhấp trực tiếp nút **「Chuyển đổi một cú nhấp」** trong bảng trên trang để chuyển đổi thời gian thực mục tiêu viết lại của `g1.ios.2tb.*` trong `$persistentStore` cục bộ trên điện thoại (hỗ trợ 18M miễn phí, 15M miễn phí, 12M miễn phí, `subs_variant`, sinh viên 12M miễn phí, 12M \$1.99, 3M \$1.99, tháng đầu \$0.99, AI Plus 2TB/400GB 12M miễn phí, v.v.), **không cần sửa bất kỳ mã JS nào hoặc cài lại mô-đun**!
3. **Giữ lại bản dùng thử miễn phí 1 tháng cho Ultra 20TB / 30TB + cơ chế tự động dự phòng giảm 90% (90p) trong 3 tháng**:
   - `g1.ios.20tb.m.v2` → mặc định `g1.20tb.1month_eft.acq` (miễn phí 1 tháng), tự động dự phòng `g1.20tb.3months_ip_90p.acq` (3 tháng đầu \$9.99/tháng).
   - `g1.ios.30tb.ai.pro.m` → mặc định `g1.ai.ultra.1month_eft.acq` (miễn phí 1 tháng), tự động dự phòng `g1.ai.ultra.3months_ip_90p.acq` (3 tháng đầu \$19.99/tháng).
4. **Kèm theo danh mục SKU đã kiểm nghiệm toàn bộ ([sku-catalog.json](sku-catalog.json))**:
   - Tập hợp hơn 130 SKU ẩn hợp lệ của Google One được phát hiện qua quét toàn bộ, cùng chi tiết đầy đủ về các giai đoạn định giá (Pricing Phases).

---

## 二、Địa chỉ cài đặt mô-đun Shadowrocket (Tên lửa nhỏ)

Trong Shadowrocket 「Mô-đun (Modules)」, nhấn nút thêm ở góc trên bên phải và thêm địa chỉ sau:

```text
https://raw.githubusercontent.com/Dgkncn/g1-acq-plus/main/g1-acq-v8.sgmodule
```
*(Tương thích với địa chỉ tên tệp cũ: `https://raw.githubusercontent.com/Dgkncn/g1-acq-plus/main/g1-acq-v7.sgmodule`)*

### Các bước cài đặt và sử dụng
1. Trong Shadowrocket 「Mô-đun」, thêm và tích chọn bật mô-đun ở trên.
2. Vào Shadowrocket **Cấu hình → dấu `(i)` bên phải cấu hình hiện tại → Giải mã HTTPS**, bật giải mã HTTPS và cài đặt, tin cậy chứng chỉ gốc của Shadowrocket (đảm bảo `one.google.com` nằm trong danh sách tên miền được giải mã).
3. Mở **Safari** truy cập bảng điều khiển cục bộ: [https://one.google.com/g1-sku-report](https://one.google.com/g1-sku-report)
   - Nếu đầu trang hiển thị **`本机脚本已接管 · v8.0.0`** nghĩa là mô-đun đã có hiệu lực.
   - Trong bảng **「Chuyển đổi một cú nhấp mục tiêu SKU ẩn 2TB / Pro 5TB」**, chọn SKU mục tiêu bạn muốn kiểm tra (mặc định là `g1.2tb.ai.18months_eft`).
4. Mở iOS **Google App (biểu tượng chữ G nhiều màu) → nhấn ảnh đại diện góc trên bên phải → Quản lý Google One**, vào trang gói **2TB / Pro** hoặc **20TB / 30TB Ultra**, mở App Store thanh toán để kiểm tra giá và chu kỳ dùng thử miễn phí hiển thị.

---

## 三、Bảng tổng quan các SKU ẩn cốt lõi được khai phá qua quét toàn bộ

### 1. Google AI Pro (5 TB) — Chuỗi dùng thử miễn phí \$0 và giá đặc biệt giảm giá

| SKU ẩn (Product ID) | Base Plan | Offer ID | Nội dung ưu đãi | Giá gia hạn gốc |
| :--- | :--- | :--- | :--- | :--- |
| **`g1.2tb.ai.18months_eft`** | `monthly` | `eft-18months` | **Dùng thử miễn phí \$0 18 tháng** (`P1Y6M`) | \$19.99/tháng |
| **`g1.2tb.ai.15months_eft`** | `monthly` | `eft-15months` | **Dùng thử miễn phí \$0 15 tháng** (`P1Y3M`) | \$19.99/tháng |
| **`g1.2tb.ai.12months_eft`** | `monthly` | `eft-12months` | **Dùng thử miễn phí \$0 12 tháng** (`P1Y`) | \$19.99/tháng |
| **`g1.2tb.ai.subs_variant`** | `monthly` | `12months-eft` / `6months-eft` / `6months-eft-2` / `6months-eft-ss-2026` | **Dùng thử miễn phí \$0 12 tháng / 6 tháng×3** | \$19.99/tháng |
| **`g1.play.2tb.ai.student`** | `monthly` | `eft-12mo` | **Kênh sinh viên dùng thử miễn phí \$0 12 tháng** (`P1Y`) | \$19.99/tháng |
| **`g1.2tb.ai.6months_eft`** | `monthly` | `eft-6months` | **Dùng thử miễn phí \$0 6 tháng** (`P6M`) | \$19.99/tháng |
| **`g1.2tb.ai.4months_eft`** | `monthly` | `eft-4months` | **Dùng thử miễn phí \$0 4 tháng** (`P4M`) | \$19.99/tháng |
| **`g1.2tb.ai.3months_eft`** | `monthly` | `eft-3months` | **Dùng thử miễn phí \$0 3 tháng** (`P3M`) | \$19.99/tháng |
| **`g1.2tb.ai.2months_eft`** | `monthly` | `eft-2months` | **Dùng thử miễn phí \$0 2 tháng** (`P2M`) | \$19.99/tháng |
| **`g1.play.2tb.ai`** | `monthly` | `eft-3mo` | **Dùng thử miễn phí \$0 3 tháng** (`P3M`) | \$19.99/tháng |
| **`g1.2tb.ai.12months_ip_90p`** | `p1m` | `ip-12mo-90p` | **12 tháng đầu giảm 90% còn \$1.99/tháng** (tổng \$23.88/năm) | \$19.99/tháng |
| **`g1.2tb.ai.12months_ip_75p`** | `p1m` | `introprice` | **12 tháng đầu giảm 75% còn \$4.99/tháng** | \$19.99/tháng |
| **`g1.2tb.ai.3months_ip_90p.acq`** | `p1m` | `introprice` | **3 tháng đầu giảm 90% còn \$1.99/tháng** (chỉ khách hàng mới chưa có đăng ký) | \$19.99/tháng |
| **`g1.2tb.ai.2months_ip_90p.acq`** | `p1m` | `introprice` | **2 tháng đầu giảm 90% còn \$1.99/tháng** (chỉ khách hàng mới chưa có đăng ký) | \$19.99/tháng |
| **`g1.2tb.ai.1month_ip_95p.acq`** | `p1m` | `introprice` | **Tháng đầu giảm 95% còn \$0.99/tháng** (chỉ khách hàng mới chưa có đăng ký) | \$19.99/tháng |

### 2. Google AI Ultra (20 TB / 30 TB) — Chuỗi dùng thử miễn phí và giảm 90% (cần tài khoản mới chưa có đăng ký)

| SKU ẩn (Product ID) | Gói áp dụng | Nội dung ưu đãi | Giá gia hạn gốc |
| :--- | :--- | :--- | :--- |
| **`g1.20tb.1month_eft.acq`** | Ultra 20TB (5x) | **Dùng thử miễn phí \$0 1 tháng** | \$99.99/tháng |
| **`g1.20tb.3months_ip_90p.acq`** | Ultra 20TB (5x) | **3 tháng đầu giảm 90% còn \$9.99/tháng** | \$99.99/tháng |
| **`g1.20tb.3months_ip_80p`** | Ultra 20TB (5x) | **3 tháng đầu giảm 80% còn \$19.99/tháng** | \$99.99/tháng |
| **`g1.20tb.3months_ip_75p.acq`** | Ultra 20TB (5x) | **3 tháng đầu giảm 75% còn \$24.99/tháng** | \$99.99/tháng |
| **`g1.ai.ultra.1month_eft.acq`** | Ultra 30TB (20x) | **Dùng thử miễn phí \$0 1 tháng** | \$199.99/tháng |
| **`g1.ai.ultra.3months_ip_90p.acq`** | Ultra 30TB (20x) | **3 tháng đầu giảm 90% còn \$19.99/tháng** | \$199.99/tháng |
| **`g1.ai.ultra.3months_ip_75p.acq`** | Ultra 30TB (20x) | **3 tháng đầu giảm 75% còn \$49.99/tháng** | \$199.99/tháng |

### 3. Google AI Plus (2 TB / 400 GB) & lưu trữ cơ bản (100 GB / 200 GB / 30 GB)

| SKU ẩn (Product ID) | Gói áp dụng | Nội dung ưu đãi | Giá gia hạn gốc |
| :--- | :--- | :--- | :--- |
| **`g1.2tb.1year_eft`** | AI Plus (2 TB) | **Dùng thử miễn phí \$0 12 tháng** (`P52W1D`) | \$9.99/tháng |
| **`g1.2tb.6months_eft`** / **`g1.2tb.subs_variant`** | AI Plus (2 TB) | **Dùng thử miễn phí \$0 6 tháng / 3 tháng** | \$9.99/tháng |
| **`g1.2tb.3months_ip_90p.acq`** | AI Plus (2 TB) | **3 tháng đầu giảm 90% còn \$0.99/tháng** | \$9.99/tháng |
| **`g1.play.helium`** / **`g1.play.helium.student`** | AI Plus (400 GB) | **Dùng thử miễn phí \$0 12 tháng / 6 tháng / 3 tháng** | \$4.99/tháng |
| **`g1.helium.12months_ip_90p`** | AI Plus (400 GB) | **12 tháng đầu giảm 90% còn \$0.49/tháng** (tổng \$5.88/năm) | \$4.99/tháng |
| **`g1.100gb.1year_eft`** / **`g1.100gb.annual.1year_eft`** | 100 GB | **Dùng thử miễn phí \$0 12 tháng** (`P52W1D`) | \$1.99/tháng hoặc \$19.99/năm |
| **`g1.100gb.9months_eft`** / **`g1.100gb.180days_eft`** | 100 GB | **Dùng thử miễn phí \$0 9 tháng / 180 ngày** | \$1.99/tháng |
| **`g1.200gb.1year_eft`** / **`g1.200gb.180days_eft`** | 200 GB | **Dùng thử miễn phí \$0 12 tháng / 180 ngày** | \$2.99/tháng |
| **`g1.30gb.3month_eft`** / **`g1.30gb.1month_eft`** | 30 GB | **Dùng thử miễn phí \$0 3 tháng / 1 tháng** | \$0.89/tháng |

---

## 四、Tuyên bố miễn trừ trách nhiệm và ghi nguồn

- Việc thay thế ID sản phẩm trong phản hồi chỉ đại diện cho việc máy khách gửi yêu cầu thanh toán SKU được chỉ định tới App Store / Google Play; việc cuối cùng có hiển thị dùng thử, chu kỳ đăng ký và số tiền trừ hay không **luôn lấy theo hiển thị của cửa sổ thanh toán gốc App Store / Google Play**.
- **Nguồn dự án gốc**: [https://github.com/crhywun/g1-acq](https://github.com/crhywun/g1-acq) (tác giả: [@crhywun](https://github.com/crhywun), người đóng góp PR #3: [@cehomecambodia-lang](https://github.com/cehomecambodia-lang)).
- Liên kết bạn bè: Cộng đồng mã nguồn mở LinuxDo(https://linux.do/)
Có bất kỳ câu hỏi nào, liên hệ Twitter: https://x.com/zixunclub
