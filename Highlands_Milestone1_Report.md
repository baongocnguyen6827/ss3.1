# BÁO CÁO PHÂN TÍCH DỮ LIỆU KHÁM PHÁ & ĐỀ XUẤT HÀNH ĐỘNG (MILESTONE 1)

**Đơn vị:** Bộ phận Phân tích Dữ liệu (Data Analytics) — Highlands Coffee  
**Kính gửi:** Ban Điều hành Highlands Coffee (Công ty CP Quốc tế Giao Khát Vọng)  
**Phạm vi dữ liệu:** 480 đơn hàng tại 20 cửa hàng (`HL_001`–`HL_020`) & 93 bản ghi thời tiết 3 miền — Tháng 10/2024  
**Tệp dữ liệu đầu ra:** `highlands_store_orders_clean.csv` | `highlands_univariate_summary.csv` | `charts/`

---

## TÓM TẮT ĐIỀU HÀNH (EXECUTIVE SUMMARY — MINTO PYRAMID)

> **Kết luận cốt lõi:** Dữ liệu giao dịch và thời tiết tháng 10/2024 hoàn toàn sạch, toàn vẹn 100% và khớp tuyệt đối với các chỉ số đối soát doanh thu/sản lượng chuẩn (**29,883,000 VNĐ**; **681 ly**; **AOV = 62,256 VNĐ**). Động lực tăng trưởng doanh thu của Highlands Coffee đang phụ thuộc mạnh vào **đơn mua nhóm ($\ge 2$ ly)** và **dòng sản phẩm biên giá cao (`Freeze`, `Tea`)**, trong khi năng lực bán hàng chịu áp lực tập trung lớn vào **2 khung giờ vàng** và **tổn thất lưu lượng rõ rệt vào ngày mưa ($r = -0.8326$)**. Triển khai đồng bộ **4 sáng kiến ưu tiên** (Combo Upsell, Upsize M→L, tối ưu ca giờ cao điểm, khuyến mãi Delivery ngày mưa) ước tính giúp **tăng doanh thu +8.53% đến +15.81%** (nâng AOV lên **67,565 – 72,098 VNĐ**).

1. **Cơ cấu chi tiêu lệch phải mạnh ($G_1 = +2.06$):** 70.83% là đơn lẻ 1 ly (Median = `49,000 VNĐ`), nhưng chỉ 29.17% đơn mua $\ge 2$ ly đã tạo ra **50.13% tổng doanh thu** — dư địa kích cầu đơn nhóm cực lớn.
2. **Đòn bẩy biên doanh thu thuộc về `Freeze` & `Tea`:** Hai dòng này mang về **68.87% doanh thu**; riêng `Freeze` chỉ chiếm **27.17% sản lượng** nhưng đóng góp tới **35.68% doanh thu** (AOV `78,970 VNĐ`).
3. **Điểm nghẽn vận hành & thời tiết:** Hơn một nửa số đơn (**51.67%–52.08%**) dồn vào 4 giờ cao điểm (`07:00–09:00` & `14:00–16:00`), còn ngày mưa làm chỉ số lưu lượng khách (`peak_footfall_index`) giảm trung bình **−18.85%**.

---

## PHẦN 1: TÓM TẮT PHƯƠNG PHÁP & KẾT QUẢ TÍNH TOÁN

### 1.1. Quy trình tiền kiểm tra, làm sạch & đối soát Control Totals

Toàn bộ dữ liệu được kiểm toán và xử lý 100% bằng Python (`3.12.11`) trong môi trường Sandbox:
- **Kiểm tra cấu trúc & chất lượng:** Quét Null/NaN, trùng lặp dòng/khóa chính (`order_id`, `(record_date, region)`), định dạng ngày giờ, khoảng trắng thừa, dấu phẩy cột tiền tệ, tính đúng đắn của công thức `total_amount_vnd = quantity * unit_price_vnd` và tính chính xác của `is_weekend` so với lịch tháng 10/2024.
- **Kết quả làm sạch:** Cả 2 tệp gốc đều đạt **0 lỗi thiếu dữ liệu, 0 trùng lặp, 0 lỗi định dạng, 0 giao dịch âm/lệch công thức**. Đã chuẩn hóa kiểu `datetime` (`YYYY-MM-DD HH:MM:SS`) và kiểu số nguyên (`int`) cho các trường số, bảo toàn **480/480 giao dịch hợp lệ** vào `highlands_store_orders_clean.csv`. *(Ghi chú nhỏ về dữ liệu: `DATA_DICTIONARY.md` chưa có bảng Schema 2.2 cho tệp thời tiết; dòng `Bakery` vẫn gán `size` S/M/L dù đồng giá, và `Banh Mi Que Patê` có dấu tiếng Việt khác với 9 sản phẩm không dấu còn lại).*

#### Bảng Đối soát Control Totals

| Tệp dữ liệu | Chỉ tiêu đối soát | Chuẩn đặc tả | Thực tế Python | Kết quả |
| :--- | :--- | :---: | :---: | :---: |
| `highlands_store_orders_clean.csv` | Số bản ghi (Rows) | 480 | **480** | **KHỚP 100%** |
| `highlands_store_orders_clean.csv` | `SUM(total_amount_vnd)` | 29,883,000 VNĐ | **29,883,000 VNĐ** | **KHỚP 100%** |
| `highlands_store_orders_clean.csv` | `SUM(quantity)` | 681 ly | **681 ly** | **KHỚP 100%** |
| `highlands_store_orders_clean.csv` | AOV (Giá trị đơn TB) | 62,256 VNĐ | **62,256.25 VNĐ** ($\approx$ 62,256) | **KHỚP 100%** |
| `highlands_daily_weather.csv` | Số bản ghi (Rows) | 93 | **93** | **KHỚP 100%** |
| `highlands_daily_weather.csv` | Nhiệt độ TB 3 miền (Bắc / Trung / Nam) | ~24.3 / ~26.7 / ~28.7°C | **24.33 / 26.74 / 28.72°C** | **KHỚP 100%** |
| `highlands_daily_weather.csv` | Pearson $r$ (`rainfall_mm` vs `peak_footfall_index`) | $\approx -0.72$ | **$-0.8326$** ($\approx -0.83$) | **Cùng chiều, chặt hơn*** |

> *Giải trình chỉ số $r = -0.8326$ vs $\approx -0.72$: Miền Bắc ($r = -0.6843$) và Miền Nam ($r = -0.6849$) sát mốc $-0.72$, nhưng Miền Trung ($r = -0.9187$) xuất hiện đợt mưa lớn tháng 10 (đỉnh `45.1 mm` ngày `2024-10-30`, footfall giảm sâu còn `48.1`) kéo tương quan toàn quốc lên $-0.8326$.*

---

### 1.2. Bảng Thống kê mô tả đơn biến (`total_amount_vnd` & `quantity`)

| Chỉ tiêu thống kê | `total_amount_vnd` (VNĐ) | `quantity` (ly/đơn) |
| :--- | :---: | :---: |
| **Count / Sum** | 480 đơn / 29,883,000 VNĐ | 480 đơn / 681 ly |
| **Mean (Trung bình)** | **62,256.25** | **1.4188** |
| **Median (Trung vị — Q2)** | **49,000.00** | **1.0000** |
| **Mode (Yếu vị)** | **49,000** (88 đơn — 18.33%) | **1** (340 đơn — 70.83%) |
| **Min – Max (Range)** | 19,000 – 260,000 (241,000) | 1 – 4 (3) |
| **Std / Variance (`ddof=1`)** | 39,112.32 / 1,529,773,447.29 | 0.7519 / 0.5654 |
| **Q1 (25%) – Q3 (75%) / IQR** | 38,000 – 70,000 / **32,000** | 1.0 – 2.0 / **1.0** |
| **Ngưỡng ngoại lai IQR (`Q3 + 1.5×IQR`)** | **> 118,000 VNĐ** | **> 3.5 ly** (tức 4 ly) |
| **Skewness ($G_1$) / Kurtosis ($G_2$)** | **+2.0632** / **+5.6471** | **+1.8911** / **+3.0178** |
| **Số đơn ngoại lai IQR (% tổng đơn)** | **37 đơn (7.71%)** — 20.36% doanh thu | **16 đơn (3.33%)** — 10.07% doanh thu |

---

### 1.3. Biểu đồ trực quan phân tích đơn biến & cơ cấu

![Biểu đồ 1: Phân phối giá trị đơn hàng total_amount_vnd (Histogram & Boxplot)](charts/chart1_aov_distribution.png)

![Biểu đồ 2: Phân phối tần suất số lượng ly trên mỗi đơn hàng (quantity)](charts/chart2_quantity_distribution.png)

![Biểu đồ 3: So sánh Tỷ trọng Sản lượng (%) vs Tỷ trọng Doanh thu (%) theo nhóm sản phẩm](charts/chart3_category_contribution.png)

---

## PHẦN 2: NHẬN ĐỊNH CHUYÊN SÂU KÈM MINH CHỨNG SỐ LIỆU (BUSINESS INSIGHTS)

### 2.1. Phân phối giá trị đơn hàng lệch phải mạnh — Đơn nhóm là "động cơ kéo AOV"
- **Kết luận:** Mức chi tiêu đại trà của khách hàng Highlands tập trung ở phân khúc phổ thông `38,000–70,000 VNĐ` (50% số đơn nằm trong khoảng IQR này, Median = Mode = `49,000 VNĐ`), nhưng **AOV (`62,256 VNĐ`) bị kéo cao hơn Median +27.1% (`+13,256 VNĐ`)** do hiệu ứng đuôi phải từ các đơn mua nhóm.
- **Minh chứng số liệu:**
  - **90.62% giao dịch** rơi vào nhóm đơn 1–2 ly: cụ thể đơn 1 ly chiếm **70.83%** (340 đơn, 49.87% doanh thu) và đơn 2 ly chiếm **19.79%** (95 đơn, 27.62% doanh thu).
  - Ngược lại, chỉ **29.17% đơn mua từ 2 ly trở lên** (140 đơn) đã mang về **50.13% tổng doanh thu** (`14,979,000 VNĐ`).
  - Riêng **37 đơn ngoại lai (`> 118,000 VNĐ`, chiếm 7.71% số đơn)** — chủ yếu là đơn nhóm 3–4 ly dòng `Freeze` (18 đơn) và `Tea` (13 đơn), đỉnh điểm 4 đơn `260,000 VNĐ` (4 ly Freeze size L × `65,000 VNĐ`) — đóng góp tới **20.36% tổng doanh thu** (`6,084,000 VNĐ`). Đáng chú ý, khách `Walk-in` sở hữu AOV cao nhất hệ thống (`67,413 VNĐ`, 4/5 đơn lớn nhất là khách `Walk-in` trả ví điện tử) nhưng chưa được chuyển đổi vào hệ sinh thái thành viên.

### 2.2. Đòn bẩy biên doanh thu: `Freeze` dẫn đầu giá trị, `Tea` dẫn đầu lưu lượng, `Size L` giàu biên lợi nhuận
- **Kết luận:** Cơ cấu sản phẩm cho thấy sự phân hóa rõ rệt giữa nhóm "kéo doanh thu/biên giá" (`Freeze`) và nhóm "kéo lưu lượng" (`Tea`, `Traditional Coffee`, `Bakery`), đồng thời `Size M` đang là mỏ vàng để nâng size lên `Size L`.
- **Minh chứng số liệu:**
  - **`Freeze` — Đầu tàu biên doanh thu:** Chỉ chiếm **27.17% sản lượng toàn menu** (185/681 ly; tương đương **34.77% sản lượng đồ uống** nếu loại `Bakery`) nhưng dẫn đầu tuyệt đối với **35.68% tổng doanh thu** (`10,661,000 VNĐ`; **41.68% doanh thu đồ uống** — sát cấu trúc biên cao ~28% sản lượng / ~38% doanh thu trong đặc tả). Chênh lệch tỷ trọng doanh thu vượt sản lượng **+8.51 điểm %** nhờ doanh thu bình quân đạt `57,627 VNĐ/ly` (AOV `78,970 VNĐ`).
  - **`Tea` — Đầu tàu lưu lượng:** Dẫn đầu về cả số đơn (**30.00%** — 144 đơn) lẫn sản lượng (**30.40%** — 207 ly; **38.91%** nhóm đồ uống, sát mốc ~32% đặc tả), đóng góp **33.19% doanh thu** (`9,919,000 VNĐ`, AOV `68,882 VNĐ`). Cộng gộp `Freeze + Tea` chiếm tới **68.87% tổng doanh thu**.
  - **`Traditional Coffee` & `Bakery` — Nhóm giá thấp cần bán kèm:** `Traditional Coffee` chiếm **20.56% sản lượng toàn menu** (`26.32%` nhóm đồ uống, thấp hơn ước lượng ~30% do sự hiện diện của `Bakery` chiếm `21.88%` sản lượng) và chỉ tạo **16.73% doanh thu** (AOV `49,505 VNĐ`). `Bakery` có doanh thu/đơn vị thấp nhất (`28,879 VNĐ`, AOV `43,030 VNĐ`), phù hợp làm sản phẩm bán kèm (add-on) thay vì bán lẻ đơn chiếc.
  - **Dư địa Upsize `M → L`:** `Size M` chiếm gần một nửa số đơn (**47.50%** — 228 đơn; 176 đơn đồ uống), trong khi `Size L` mới chiếm **24.17%** số đơn nhưng đóng góp **29.07% doanh thu** (AOV riêng đồ uống Size L đạt `81,117 VNĐ`, cao hơn Size M **+20.3%** trong khi giá bán chỉ nhỉnh hơn `4,000–6,000 VNĐ/ly`).

### 2.3. Áp lực vận hành tại 2 khung giờ vàng & Rủi ro sụt giảm lưu lượng ngày mưa
- **Kết luận:** Hệ thống cửa hàng đối mặt song song hai rủi ro vận hành: quá tải cục bộ vào 4 giờ cao điểm sáng/chiều và sụt giảm lưu lượng nghiêm trọng vào ngày mưa, đặc biệt tại khu vực Miền Trung.
- **Minh chứng số liệu:**
  - **Áp lực giờ cao điểm:** Hai khung giờ vàng Sáng (`07:00–09:00`: **130 đơn — 27.08%**) và Chiều (`14:00–16:00`: **118 đơn — 24.58%**) cộng gộp chiếm **51.67% tổng số đơn** (`248/480` đơn; **52.08%** nếu tính gồm mốc đúng `09:00`/`16:00`, sát ngưỡng tham chiếu `~54%`), tạo ra **15,192,000 VNĐ** (`50.84%` doanh thu) chỉ trong 4/16 giờ mở cửa. Đỉnh nghẽn tập trung ở `08:00–08:59` (**75 đơn — 15.62%**) và `14:00–14:59` (**67 đơn — 13.96%**).
  - **Rủi ro thời tiết:** Trên 93 ngày-miền tháng 10/2024, lượng mưa (`rainfall_mm`) và lưu lượng khách (`peak_footfall_index`) có **tương quan nghịch rất chặt ($r = -0.8326$**, mạnh hơn mốc tham chiếu $\approx -0.72$). Trong **21 ngày mưa** (`22.58%` thời gian), chỉ số footfall trung bình tụt xuống **81.80** so với **100.79** ở ngày không mưa (**giảm −18.85%**, và giảm **−21.74%** so với ngày nắng `104.52`). Nghiêm trọng nhất tại Miền Trung ($r = -0.9187$), khi ngày mưa bão `2024-10-30` (`45.1 mm`) khiến footfall rơi xuống đáy **48.1** (mất hơn một nửa lượng khách tại quán).

---

## PHẦN 3: KHUYẾN NGHỊ HÀNH ĐỘNG CHO BAN ĐIỀU HÀNH HIGHLANDS COFFEE

Dựa trên số liệu định lượng tháng 10/2024 (nền mẫu **480 đơn / 29,883,000 VNĐ / AOV 62,256 VNĐ**), Bộ phận Phân tích Dữ liệu đề xuất **4 sáng kiến trọng tâm** theo thứ tự ưu tiên **P1 → P3** nhằm tối ưu hóa AOV, bảo vệ công suất giờ vàng và bù đắp rủi ro thời tiết:

### Bảng Kế hoạch Hành động (Action Plan)

| Thứ tự ưu tiên | Sáng kiến hành động | Nguồn lực cần thiết | Tác động tài chính kỳ vọng *(định lượng trên nền mẫu 29.88 triệu VNĐ & quy đổi %)* |
| :---: | :--- | :--- | :--- |
| **P1** *(Triển khai ngay)* | **1. Chiến dịch Combo Upsell "Đơn 1 ly → Đơn nhóm / Kèm Bánh":**<br>• Ra mắt Combo *Cà phê/Trà + Bánh Mì Que Patê* (giá ưu đãi bán kèm) và Combo Văn phòng *Mua 2–3 ly Freeze/Tea tặng ưu đãi* vào khung sáng & chiều.<br>• Mục tiêu chuyển đổi 15% trong 340 đơn lẻ 1 ly (51 đơn). | • **Marketing & Menu:** Thiết kế POSM tại quầy, cài đặt mã Combo trên hệ thống POS.<br>• **Vận hành:** Đào tạo kịch bản mời mua kèm (30 phút/cửa hàng).<br>• **Chi phí:** Thấp (chủ yếu chiết khấu biên 5–10% trên bánh/ly thứ 2). | • **+969,000 đến +2,235,585 VNĐ** *(tăng **+3.24% đến +7.48%** tổng doanh thu)*<br>• **AOV tăng thêm:** `+2,019` đến `+4,657 VNĐ/đơn`<br>*(Kịch bản thận trọng: 51 đơn thêm Bánh 19k; lạc quan: thêm ly thứ 2 TB 43.8k)*. |
| **P1** *(Triển khai ngay)* | **2. Chương trình Upsize chuẩn hóa `Size M → Size L` (trọng tâm `Freeze` & `Tea`):**<br>• Áp dụng câu hỏi mặc định tại quầy (*"Anh/chị thêm 6,000đ lên size L dùng thoải mái hơn nhé?"*) cho tệp 176 đơn đồ uống Size M (243 ly).<br>• Tặng đặc quyền miễn phí nâng size định kỳ cho hạng `Silver`/`Gold`/`Diamond`. | • **Vận hành & Nhân sự:** Cập nhật kịch bản thu ngân, gắn KPI tỷ lệ Upsize theo ca.<br>• **POS/CRM:** Thêm nút nhắc Upsize trên màn hình bán hàng & voucher trên App.<br>• **Chi phí:** Rất thấp (giá vốn nguyên liệu nâng size thấp hơn nhiều phần chênh giá bán `4k–6k`). | • **+349,500 đến +489,300 VNĐ** *(tăng **+1.17% đến +1.64%** tổng doanh thu)*<br>• **AOV tăng thêm:** `+728` đến `+1,019 VNĐ/đơn`<br>*(Với tỷ lệ chuyển đổi 25%–35% trên tổng dư địa nâng size M→L là 1,398,000 VNĐ; biên lợi nhuận gộp rất cao)*. |
| **P2** *(Ngắn hạn: 1–2 tháng)* | **3. Tối ưu ca làm việc & luồng phục vụ 2 khung giờ vàng (`07:00–09:00` & `14:00–16:00`):**<br>• Tái cơ cấu lịch trực tăng nhân sự bán thời gian (part-time) tập trung khung `07:30–09:30` và `13:45–15:45`.<br>• Mở làn nhận đơn đặt trước qua App (Click & Collect) và chuẩn bị sẵn nguyên liệu nền cho top sản phẩm bán chạy (`Freeze`, `Tra Thanh Dao`, `Phin`). | • **Quản lý cửa hàng & HR:** Lập biểu đồ nhân sự động theo giờ (Dynamic Scheduling) tại 20 cửa hàng.<br>• **IT/App:** Tối ưu tính năng đặt trước nhận tại quầy & thanh toán QR nhanh.<br>• **Chi phí:** Trung bình (tái phân bổ quỹ lương từ giờ thấp điểm `18:00–22:00` sang giờ cao điểm). | • **+759,600 đến +1,215,360 VNĐ** *(tăng **+2.54% đến +4.07%** tổng doanh thu)*<br>• **Cơ sở:** Giảm khách bỏ hàng do chờ lâu, tăng công suất xử lý +5% đến +8% (+12 đến +20 đơn) trên nền doanh thu giờ cao điểm `15,192,000 VNĐ`. |
| **P3** *(Trung hạn: Quý tới)* | **4. Tự động hóa khuyến mãi Giao hàng (Delivery/App) theo thời tiết mưa & Chuyển đổi `Walk-in` QR Loyalty:**<br>• Tích hợp kích hoạt Flash Voucher Freeship/Giảm ship trên App & đối tác giao hàng (GrabFood, ShopeeFood) ngay khi dự báo mưa `> 10 mm` (ưu tiên Miền Trung).<br>• Gắn QR tích điểm 1 chạm ngay màn hình thanh toán ZaloPay/Momo/VNPay để giữ chân tệp `Walk-in` AOV cao (`67,413 VNĐ`). | • **Digital Marketing & CRM:** Kết nối API dự báo thời tiết/quy trình kích hoạt voucher theo vùng.<br>• **Đối tác Delivery & Ví điện tử:** Đồng tài trợ mã Freeship ngày mưa & luồng đăng ký thành viên nhanh.<br>• **Chi phí:** Trung bình (ngân sách trợ giá ship 10k–15k/đơn cho đơn từ `100,000 VNĐ`). | • **+470,207 đến +783,679 VNĐ** *(tăng **+1.57% đến +2.62%** tổng doanh thu)* nhờ thu hồi **30%–50%** doanh thu hụt do mưa *(ước tính thất thoát `~1,567,357 VNĐ` khi footfall giảm −18.85% trong 22.58% số ngày mưa)*.<br>• *Cộng thêm tiềm năng dài hạn:* **+652,560 đến +978,840 VNĐ** (+2.18%–3.28%) nếu tăng 8%–12% tần suất quay lại của tệp `Walk-in`. |

### Tổng hợp tác động tài chính kỳ vọng (4 sáng kiến chính)
- **Tăng trưởng doanh thu ước tính:** **+8.53% đến +15.81%** (tương đương **+2,548,307 đến +4,723,924 VNĐ** trên tập mẫu 29.88 triệu VNĐ — chưa tính đóng góp lặp lại dài hạn từ chuyển đổi `Walk-in` Loyalty).
- **AOV mục tiêu sau triển khai:** Tăng từ **62,256 VNĐ** lên khoảng **67,565 – 72,098 VNĐ/đơn** (+5,309 đến +9,842 VNĐ/đơn).
- **Lộ trình kiểm chứng:** Đề xuất thí điểm **P1 + P2** trong 30 ngày tại nhóm 5 cửa hàng có lưu lượng lớn (như `HL_010`, `HL_003`, `HL_005`) theo phương pháp A/B Testing (so sánh nhóm thí điểm vs nhóm đối chứng) trước khi nhân rộng toàn hệ thống.
