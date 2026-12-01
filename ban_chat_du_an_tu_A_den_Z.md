# Cẩm Nang Bản Chất Dự Án Từ A Đến Z (Học Chủ Động Theo Chuỗi Nhân – Quả)
## Đề tài 3: Dự báo Lưu lượng Giao thông theo Giờ (*UCI Metro Interstate Traffic Volume — ID 492*)

> **Cách học hiệu quả nhất với tài liệu này:**
> 1. **Nhấn `Ctrl + Shift + V` trên VS Code** để mở chế độ Xem trước Markdown — toàn bộ **10 biểu đồ** của dự án sẽ hiển thị trực tiếp ngay trong bài và các **hộp đáp án tự kiểm tra** có thể bấm mở/đóng gọn gàng.
> 2. **Học theo đúng chuỗi 6 bước cốt lõi (+ 2 bước mở rộng):**
>    `1. Thu thập & Khảo sát tổng quát` $\rightarrow$ `2. Phân tích EDA (5 biểu đồ) & Kết luận bệnh án` $\rightarrow$ `3. Tiền xử lý & Làm sạch từng bước` $\rightarrow$ `4. Tạo đặc trưng & Đóng gói Parquet/JSON` $\rightarrow$ `5. Mô hình hóa (5 mô hình & Tinh chỉnh)` $\rightarrow$ `6. Đánh giá (4 thông số & Phân tích lỗi)` $\rightarrow$ `7. Thực nghiệm Big Data PySpark` $\rightarrow$ `8. Ứng dụng Web Demo Gradio`.
> 3. **Dừng lại 15 giây ở mỗi khung `🧠 Tự tư duy trước khi đi tiếp`:** Hãy tự trả lời trong đầu trước khi bấm mở phần gợi ý đáp án. Trả lời trôi chảy được hết các câu hỏi này là bạn đã làm chủ 100% dự án từ code đến bảo vệ!

---

## MỞ ĐẦU: TỪ ĐIỂN NHANH CÁC THUẬT NGỮ CỐT LÕI (ĐỌC 1 PHÚT ĐỂ KHÔNG BỊ VẤP CHỮ)

| Nhóm | Thuật ngữ | Hiểu bằng tiếng đời thường trong 1 câu |
| :--- | :--- | :--- |
| **Dữ liệu & Thống kê** | **Bản ghi (`Row`) & Thuộc tính (`Column`)** | Mỗi dòng ngang là **1 giờ đồng hồ** trên cao tốc; mỗi cột dọc là một loại thông tin (chia làm đầu vào $X$ và đáp án cần đoán $y$ = `traffic_volume`). |
| | **Giá trị khuyết (`NaN / Null`)** | Ô bị bỏ trống không có số liệu (do mất điện cảm biến, hoặc phần mềm đọc nhầm chữ `'None'` thành ô trống). |
| | **Ngoại lai (`Outlier`)** | Con số vọt ra quá xa đám đông: có loại do **hỏng máy đo** (phải xóa), có loại là **giờ cao điểm thật** (cấm xóa). |
| | **`Mean`, `Median (50%)`, `Q1 (25%)`, `Q3 (75%)`, `IQR`** | Xếp số liệu từ nhỏ đến lớn: `Mean` là trung bình cộng; `Median` là số đứng chính giữa hàng; `IQR = Q3 - Q1` là khoảng chứa 50% số liệu phổ biến ở giữa. |
| | **`Std` (Độ lệch chuẩn)** | Đo mức độ nhảy múa thất thường quanh trung bình (`Std` nhỏ = đều đặn; `Std` vọt lớn = biến động dữ dội hoặc bên trong đang lẫn số lỗi cực đại). |
| | **Tương quan `Pearson r` & Đa cộng tuyến** | `Pearson r` (`-1` đến `+1`) đo quan hệ **đường thẳng** giữa 2 cột. *Đa cộng tuyến* là nhiều cột đầu vào trùng lặp thông tin với nhau làm phương trình đường thẳng bị rối. |
| **Xử lý & Đặc trưng** | **Chuỗi thời gian (`Time Series`) & `Data Leakage`** | Dữ liệu đo nối tiếp theo đồng hồ. Luật sắt: **cấm xáo trộn thứ tự, cấm lấy tương lai đoán quá khứ** (vi phạm gọi là *Rò rỉ dữ liệu — `Data Leakage`*). |
| | **`Reindex` vs Nội suy (`Interpolate`)** | `Reindex` là dựng sẵn khung lịch đủ từng giờ để giờ mất điện hiện rõ thành `NaN`; *Nội suy* là tự bịa con số giả điền vào ô `NaN`. |
| | **`One-Hot Encoding` vs `Label Encoding`** | `One-Hot` tách 1 cột chữ (11 kiểu thời tiết) thành 11 công tắc `0/1` bình đẳng; `Label Encoding` gán số thứ tự `1, 2, 3...` dễ gây hiểu nhầm lớn bé. |
| | **Biến trễ (`Lag`) & Trung bình trượt (`Rolling`)** | `Lag` là lấy lượng xe của $k$ giờ trước đó; `Rolling` là lấy trung bình cộng của vài giờ liên tiếp ngay trước đó. |
| **Mô hình & Đánh giá** | **Hồi quy (`Regression`)** | Bài toán dự báo ra một **con số cụ thể** (bao nhiêu chiếc xe/giờ), khác với Phân loại (đoán nhãn Có/Không). |
| | **`Train` / `Test` / `Overfitting` / `Underfitting`** | `Train` là sách ôn bài; `Test` là đề thi thật. Học tủ sách ôn mà thi thật điểm thấp là `Overfitting` (quá khớp); học mãi không hiểu quy luật là `Underfitting` (thiếu khớp). |
| | **`Bagging` (`Random Forest`) vs `Boosting` (`XGBoost`)** | `Bagging` trồng nhiều cây **song song độc lập** rồi lấy trung bình; `Boosting` trồng nhiều cây **nối đuôi nhau**, cây sau chuyên sửa lỗi của cây trước. |

---

# PHẦN 1: THU THẬP DỮ LIỆU & KHẢO SÁT TỔNG QUÁT (`Đầu Note 01`)

## 1.1. Bộ dữ liệu này là gì, lấy từ đâu và được tạo ra ngoài đời thực như thế nào?
Muốn hiểu tại sao dữ liệu lại có lỗi, trước hết phải biết **nó sinh ra từ đâu ngoài đời thực**:

* **Tên & nguồn gốc:** *Metro Interstate Traffic Volume* (mã **ID 492** trên kho dữ liệu học máy quốc tế **UCI Machine Learning Repository**), lưu tại [data/raw/metro_interstate_traffic_volume.csv](file:///d:/big%20data/btl_nhóm_3/data/raw/metro_interstate_traffic_volume.csv).
* **Bối cảnh địa lý:** Đo trên tuyến đường cao tốc liên bang **I-94** (làn chạy hướng Tây nối thành phố Minneapolis sang St. Paul, bang Minnesota, Mỹ — vùng giáp Canada nổi tiếng có mùa đông âm `20–30°C` và nhiều bão tuyết).
* **Cách ghép tạo thành bảng (từ 3 nguồn độc lập):**
  1. **Nguồn 1 — Cảm biến mặt đường ATR 301 (Sở Giao thông Minnesota):** Vòng cảm ứng từ dưới lòng đường đếm tổng số ô tô chạy qua trong từng tiếng đồng hồ $\rightarrow$ sinh ra cột mốc giờ **`date_time`** và cột đáp án **`traffic_volume`**.
  2. **Nguồn 2 — Đài khí tượng OpenWeatherMap:** Ghi nhận thời tiết khu vực theo từng giờ $\rightarrow$ ghép thêm 6 cột: **`temp`**, **`rain_1h`**, **`snow_1h`**, **`clouds_all`**, **`weather_main`**, **`weather_description`**.
  3. **Nguồn 3 — Lịch nghỉ lễ của Mỹ và bang Minnesota:** Ghép thêm cột **`holiday`**.
* **Quy mô & khoảng thời gian:** Kéo dài gần tròn **6 năm** (`02/10/2012 09:00:00` đến `30/09/2018 23:00:00`), tổng cộng **`48.204` dòng** và **`9` cột**.

### Ý nghĩa chi tiết 9 cột gốc:

| STT | Tên cột | Kiểu dữ liệu | Ý nghĩa & đơn vị thực tế | Vai trò |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **`date_time`** | Ngày giờ | Mốc thời gian ghi nhận (theo từng giờ). | Xương sống chuỗi thời gian |
| 2 | **`traffic_volume`** | Số nguyên | Tổng số ô tô qua trạm trong 1 giờ (`0 – 7.280` xe/giờ). | **Biến mục tiêu ($y$ — Đáp án cần dự báo)** |
| 3 | **`holiday`** | Chữ (Phân loại) | Tên 11 ngày lễ lớn (*Christmas Day, Labor Day...*); ngày thường file CSV gốc ghi chữ `'None'`. | Đầu vào (Lịch lễ) |
| 4 | **`temp`** | Số thực | Nhiệt độ không khí theo đơn vị vật lý **độ Kelvin (K)** (`0°C = 273,15 K`). | Đầu vào (Thời tiết) |
| 5 | **`rain_1h`** | Số thực | Lượng mưa rơi trong giờ đó (đơn vị: `mm`). | Đầu vào (Thời tiết) |
| 6 | **`snow_1h`** | Số thực | Lượng tuyết rơi trong giờ đó (đơn vị: `mm`). | Đầu vào (Thời tiết) |
| 7 | **`clouds_all`** | Số nguyên | Độ phủ mây trên bầu trời (`0%` trời quang $\rightarrow$ `100%` kín mây). | Đầu vào (Thời tiết) |
| 8 | **`weather_main`** | Chữ (Phân loại) | **11 nhóm** thời tiết chính (*Clear, Clouds, Rain, Snow, Fog, Mist, Haze, Drizzle, Smoke, Squall, Thunderstorm*). | Đầu vào (Thời tiết) |
| 9 | **`weather_description`** | Chữ (Phân loại) | **38 câu mô tả chi tiết** nhỏ hơn của `weather_main` (*light rain, heavy snow...*). | Đầu vào thô (trùng thông tin) |

> **🧠 Tự tư duy trước khi đi tiếp (Mục 1.1):**
> Bộ dữ liệu này được ghép từ **3 nguồn khác nhau** (cảm biến đếm xe + bản tin thời tiết + lịch lễ). Theo bạn, chính việc ghép 3 nguồn này dễ gây ra rắc rối gì cho bảng dữ liệu?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Khi ghép nhiều nguồn độc lập vào cùng một mốc giờ `date_time`:
> 1. Nếu trong cùng **1 giờ**, đài khí tượng ghi nhận tới 2–6 hiện tượng thời tiết cùng lúc (vừa mưa, vừa sương mù, vừa tuyết) rồi ghép vào 1 dòng đếm xe $\rightarrow$ sinh ra **nhiều dòng bị lặp trùng mốc giờ `date_time`**!
> 2. Cảm biến mặt đường có thể bị mất điện/bảo trì làm **đứt quãng mất hàng nghìn giờ**, hoặc cảm biến thời tiết bị lỗi ghi số vô lý (`0 K`, mưa gần `10.000 mm`).
> 3. Nguồn lịch lễ có thể chỉ gắn tên lễ ở đúng `00:00` đầu ngày thay vì gắn đủ cả 24 giờ.
> </details>

---

## 1.2. Khảo sát dữ liệu tổng quát là làm những gì? (`Cell 1 → Cell 3 Note 01`)

Trước khi vẽ bất kỳ biểu đồ nào, ta phải chạy **khảo sát bảng tổng quát** trên `48.204` dòng thô trong [code/note_01.ipynb](file:///d:/big%20data/btl_nhóm_3/code/note_01.ipynb) bằng 4 nhóm phép đo cơ bản:

| Phép đo tổng quát | Nó đo cái gì? | Công dụng để bắt lỗi gì? |
| :--- | :--- | :--- |
| **`shape`, `info`, `Min/Max date_time`, `nunique`** | Đếm kích thước bảng, kiểu dữ liệu từng cột, ngày bắt đầu–kết thúc và số mốc giờ duy nhất thực có. | So sánh **số giờ chuẩn theo lịch** với **số giờ thực có** xem trạm đo có bị mất điện/khuyết giờ không. |
| **`isna()` (Đếm ô trống `NaN`)** | Đếm xem mỗi cột có bao nhiêu ô bị bỏ trống và chiếm bao nhiêu `%`. | Phát hiện cột bị khuyết dữ liệu hoặc cột có chuỗi `'None'` bị phần mềm đọc nhầm thành `NaN`. |
| **`duplicated()` (Đếm trùng lặp)** | Kiểm tra 2 mức: **(a)** trùng hệt cả 9 cột, và **(b)** trùng riêng cột mốc giờ `date_time`. | Phát hiện bản ghi nhân đúp làm sai bước nhảy 1 giờ và làm nặng trọng số giả các giờ mưa bão. |
| **`describe()` (`Mean`, `Median/50%`, `Min`, `Max`, `Std`, `25%`, `75%`)** | Thống kê toàn cảnh giá trị nhỏ nhất, lớn nhất, trung tâm và độ biến động của các cột số. | **"Máy dò mìn" tìm lỗi cảm biến nhanh nhất:** liếc `Min`/`Max` và `Std` là bắt quả tang ngay số phi vật lý! |

### Kết quả thực tế khi chạy 3 bảng khảo sát tổng quát trên dữ liệu gốc:
1. **Kiểm tra khung thời gian (`Cell 1`):** Từ `02/10/2012 09:00` đến `30/09/2018 23:00`, theo lịch đồng hồ liên tục phải có **`52.551` giờ**, nhưng `nunique` cột `date_time` chỉ có **`40.575` giờ** $\rightarrow$ trạm cảm biến bị gián đoạn **mất `11.976` giờ** (nặng nhất giai đoạn 2014–2015 mất liền nhiều tháng).
2. **Kiểm tra ô trống `isna()` (`Cell 2`):** 8/9 cột không trống ô nào (`0%`), duy nhất cột **`holiday`** báo `NaN` tới **`48.143` dòng (`99,87%`)**, chỉ có `61` dòng có chữ. Soi giờ của `61` dòng này thì thấy **100% chỉ ghi đúng ở `00:00:00` nửa đêm**, còn 23 tiếng ban ngày (`01:00–23:00`) của chính ngày lễ đó lại bị bỏ trống!
3. **Kiểm tra trùng lặp `duplicated()` (`Cell 2`):** Có **`17` dòng** trùng giống hệt cả 9 cột, và tổng cộng **`7.629` dòng** trùng mốc giờ `date_time` (ví dụ `2013-04-18 22:00` lặp thành 6 dòng có cùng `traffic_volume = 1.532`, chỉ khác chữ mô tả thời tiết).
4. **Kiểm tra thống kê `describe()` (`Cell 3`):**
   * **`temp`:** `Min = 0,00 K` (tức **`-273,15°C`** — độ không tuyệt đối ngoài vũ trụ!), đếm ra có **`10` dòng** lỗi này.
   * **`rain_1h`:** `Max = 9.831,30 mm/giờ` (gần 10 mét nước mưa trong 1 tiếng, làm `Std` bị kéo vọt lên **`44,79 mm`**!), đếm ra có **`1` dòng** lỗi này.
   * **`traffic_volume` (`0 → 7.280`), `snow_1h` (`0 → 0,51 mm`), `clouds_all` (`0 → 100%`):** Đều nằm trong ngưỡng vật lý bình thường.

> **🧠 Tự tư duy trước khi đi tiếp (Mục 1.2):**
> Tại sao file gốc có **`48.204` dòng**, nhưng khi tính số giờ bị thiếu so với lịch chuẩn `52.551` giờ, ta lại lấy `52.551 - 40.575 = 11.976` giờ chứ **KHÔNG** lấy `52.551 - 48.204`?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Bởi vì trong `48.204` dòng gốc có tới **`7.629` dòng bị lặp trùng mốc giờ** (nhiều dòng cùng ghi chung 1 giờ đồng hồ). Nếu trừ thẳng `48.204`, ta sẽ bị đánh lừa tưởng chỉ thiếu ít giờ. Phải đếm số mốc giờ duy nhất (`nunique = 40.575`) mới thấy đúng thực tế là đang thiếu **`11.976` giờ** (và sau khi bỏ tiếp 11 dòng hỏng cảm biến ở bước làm sạch, tổng số giờ khuyết trên lưới 52.551 giờ là **`11.987` giờ**).
> </details>

---

# PHẦN 2: PHÂN TÍCH KHÁM PHÁ DỮ LIỆU (`EDA` — 5 BIỂU ĐỒ) & KẾT LUẬN BỆNH ÁN (`Cell 4 → Cell 8 Note 01`)

## 2.1. `EDA` là gì và tại sao khảo sát bảng xong vẫn phải vẽ 5 biểu đồ?
* **`EDA` (`Exploratory Data Analysis`)** là quá trình "chụp X-quang bằng hình ảnh" để biến hàng chục nghìn con số khô khan thành trực giác hình học *trước khi* sửa dữ liệu và huấn luyện mô hình.
* **2 công dụng cốt lõi:**
  1. **Kiểm chứng & phát hiện thêm lỗi dữ liệu** mà nhìn bảng thống kê dễ bỏ sót (ví dụ: xác nhận `traffic_volume` có ngoại lai không, soi trực quan hậu quả của lỗi `holiday` chỉ ghi lúc `00:00`).
  2. **Nhìn thấu quy luật vận hành của giao thông** (phân bố 2 đỉnh, đường cong chữ M, chênh lệch cuối tuần/ngày lễ, tương tác Thứ × Giờ, quán tính quá khứ) để làm căn cứ khoa học cho **Bước 4 (Tạo đặc trưng)** và **Bước 5 (Chọn mô hình)**.
* *(Lưu ý kỹ thuật nhỏ: Trước khi vẽ 5 hình ở `Note 01`, nhóm chỉ tạo một bản sao tạm mỗi giờ 1 dòng trong RAM để biểu đồ không bị tính đúp các giờ mưa bão, chứ **chưa sửa hay lưu file dữ liệu gốc** — mọi thao tác làm sạch chính thức đều nằm ở `Note 02`.)*

---

## 2.2. Đọc hiểu tường tận bản chất của từng Hình trong 5 Hình EDA

### 📊 HÌNH EDA 1 (`Cell 4`): `Histogram + KDE` (Trái) & `Boxplot` (Phải) của `traffic_volume`
![Hình EDA 1 - Phân bố lưu lượng giao thông](figures/fig_eda1_distribution.png)

* **Cách hiểu hình này:**
  * **Hình trái (`Histogram + KDE`):** Trục ngang chia lưu lượng xe từ `0` đến `7.280` thành từng khoảng; cột xanh càng cao nghĩa là có càng nhiều giờ đạt mức xe đó; đường cong mượt `KDE` vẽ ôm theo hình dáng đám đông.
  * **Hình phải (`Boxplot` — Biểu đồ hộp có 2 râu):** Chiếc hộp màu xanh gói gọn 50% giờ phổ biến nhất (`Q1` đến `Q3`), vạch giữa hộp là Trung vị (`3.427` xe); hai sợi "râu" đánh dấu biên độ bình thường tối đa — bất kỳ điểm nào bất thường vượt quá râu sẽ bị chấm đen văng ra ngoài.
* **Bản chất của hình này suy ra cái gì?**
  1. **Dữ liệu có phân phối 2 đỉnh (`Bimodal`) — tách thành 2 "thế giới" rõ rệt:** Bướu trái quanh **`200 – 800` xe/giờ** (ban đêm vắng xe) và bướu phải quanh **`4.200 – 5.800` xe/giờ** (ban ngày đông xe). Số trung bình (`3.291` xe) lại rơi vào hõm trũng ít gặp ở giữa $\rightarrow$ **Suy ra:** Không thể dự báo bằng cách đoán cào bằng gần mức trung bình; yếu tố tách biệt Ngày/Đêm là tối quan trọng.
  2. **Biến mục tiêu `traffic_volume` sạch bóng ngoại lai:** Hai râu `Boxplot` phủ trọn từ `0` đến `7.280` xe, **không có lấy 1 chấm đen ngoại lai nào** $\rightarrow$ **Suy ra:** Các giờ đông trên `6.000–7.280` xe là giờ cao điểm thật, sang bước tiền xử lý **tuyệt đối KHÔNG được lọc bỏ ngoại lai trên cột `traffic_volume`**.

> **🧠 Tự tư duy trước khi đi tiếp (Hình EDA 1):**
> Nếu một bạn cùng lớp bảo: *"Thấy `traffic_volume` có nhiều giờ lên tới `7.280` xe cao gấp đôi trung bình `3.291` xe, thôi xóa bớt mấy giờ trên `6.500` xe đi cho mô hình dễ học"*. Bạn sẽ dùng Hình EDA 1 phản biện thế nào?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Phản biện 2 ý: (1) Trên **Boxplot (Hình EDA 1 phải)** không có bất kỳ điểm ngoại lai nào vượt râu — các mức `6.500–7.280` xe là giờ cao điểm đi làm hoàn toàn hợp lệ; (2) Mục tiêu lớn nhất của bài toán dự báo giao thông chính là **cảnh báo đúng lúc sắp tắc đường**, nếu xóa mất các giờ đông nhất thì mô hình sẽ mù tịt đúng lúc cần nó nhất!
> </details>

---

### 📊 HÌNH EDA 2 (`Cell 5`): Biểu đồ đường Lưu lượng trung bình theo 24 Giờ — Ngày thường vs Cuối tuần
![Hình EDA 2 - Lưu lượng theo giờ Ngày thường vs Cuối tuần](figures/fig_eda2_hourly_weekday_weekend.png)

* **Cách hiểu hình này:**
  * Trục ngang là 24 giờ trong ngày (`0h → 23h`), trục dọc là lượng xe trung bình.
  * **Đường màu xanh:** Trung bình của các ngày đi làm (Thứ 2 – Thứ 6). **Đường màu cam:** Trung bình của Cuối tuần (Thứ 7 – Chủ Nhật). Dải bóng mờ bao quanh mỗi đường là độ dao động `±1 Std`. Hai dải tô hồng đánh dấu khung giờ cao điểm sáng/chiều.
* **Bản chất của hình này suy ra cái gì?**
  1. **Ngày đi làm có dáng chữ M hai đỉnh nhọn (Phi tuyến mạnh):** Lưu lượng vọt lên đỉnh 1 lúc **`7h – 9h` sáng (`~5.700 – 6.000` xe)**, chùng nhẹ buổi trưa, rồi vọt lên đỉnh 2 lúc **`16h – 18h` chiều (`> 6.000` xe)** trước khi lao dốc về đêm.
  2. **Cuối tuần đổi hình thái hoàn toàn:** Mất sạch đỉnh cao điểm sáng (7h–8h chỉ còn `~1.800` xe), thay bằng **1 đỉnh tròn thoải duy nhất vào trưa–chiều (`12h – 16h`, `~4.300` xe)** $\rightarrow$ **Suy ra:** Cùng là `8h sáng`, nhưng Ngày thường và Cuối tuần chênh nhau tới gần `4.000` xe! Mô hình bắt buộc phải biết **mấy giờ**, **có phải cuối tuần không**, và **có phải giờ cao điểm ngày đi làm không**.
  3. **Tính khép kín vòng tròn 24 giờ:** Lưu lượng lúc `23h` đêm (`~1.100` xe) nối tiếp rất mượt sang `0h` sáng (`~830` xe) $\rightarrow$ **Suy ra:** Giờ `23` và giờ `0` đứng sát cạnh nhau chứ không cách xa nhau!

> **🧠 Tự tư duy trước khi đi tiếp (Hình EDA 2):**
> Nhìn đường màu xanh hình chữ M trên Hình EDA 2, theo bạn một phương trình đường thẳng đơn giản kiểu `Số xe = a × Giờ + b` có dự báo đúng được không? Vì sao?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> **Không thể dự báo đúng!** Vì đường thẳng chỉ có thể đi lên mãi hoặc đi xuống mãi theo `Giờ`, trong khi lưu lượng thực tế đi xuống lúc `0h–3h`, vọt lên lúc `7h`, chùng xuống lúc `10h`, vọt tiếp lúc `16h` rồi lại lao dốc về `23h`. Hơn nữa, đường thẳng không thể tự đổi hình dạng từ "chữ M 2 đỉnh" sang "1 đỉnh tròn" khi gặp cuối tuần. Điều này dự báo trước rằng ở Bước 5, **mô hình đường thẳng sẽ yếu hơn hẳn mô hình cây**!
> </details>

---

### 📊 HÌNH EDA 3 (`Cell 6`): Biểu đồ hộp phân nhóm (`Grouped Boxplot`) theo Thời tiết & Ngày lễ
![Hình EDA 3 - Ảnh hưởng Thời tiết và Ngày lễ](figures/fig_eda3_weather_holiday.png)

* **Cách hiểu hình này:**
  * Thay vì gom chung vào 1 chiếc hộp, ta tách riêng từng nhóm điều kiện để đặt các hộp `Boxplot` cạnh nhau so sánh mặt bằng lưu lượng:
    * **Hình trái:** So sánh 11 nhóm thời tiết chính trong cột `weather_main`.
    * **Hình phải:** So sánh 3 loại ngày (**Ngày thường** vs **Cuối tuần** vs **Ngày lễ**) riêng trong khung giờ ban ngày (`7h – 18h`).
* **Bản chất của hình này suy ra cái gì?**
  1. **Thời tiết xấu kéo sụt lưu lượng xe (Hình trái):** Khi trời quang, mây nhẹ (`Clouds`, `Haze`, `Clear`), trung vị đạt cao nhất (`~3.400 – 3.700` xe); nhưng khi gặp **Tuyết (`Snow`), Sương mù (`Fog`), Gió bão (`Squall`), Giông (`Thunderstorm`)**, cả chiếc hộp sụt xuống rõ rệt do người dân ngại ra đường và xe chạy chậm hơn $\rightarrow$ **Suy ra:** Cột `weather_main` (11 nhóm gọn gàng) thực sự chứa tín hiệu quan trọng; còn cột `weather_description` (38 câu mô tả vụn vặt) là dư thừa thông tin.
  2. **Chứng minh trực quan lỗi ngày lễ và sức ảnh hưởng cực lớn của ngày lễ (Hình phải):** Nếu không sửa lỗi cột `holiday` chỉ ghi lúc `00:00` đêm thì khung ban ngày `7h–18h` sẽ chẳng có giờ lễ nào cả! Còn khi lan truyền nhãn lễ đúng ra cả 24 giờ, hộp **Ngày lễ (trung vị `~3.300` xe)** tụt xuống thấp nhất — thấp hơn cả **Cuối tuần (`~3.800` xe)** và thấp hơn tới `~1.700` xe so với **Ngày làm việc (`~5.000` xe)** $\rightarrow$ **Suy ra:** Bắt buộc phải khôi phục và lan truyền nhãn ngày lễ đủ 24 giờ ở bước tiền xử lý!

> **🧠 Tự tư duy trước khi đi tiếp (Hình EDA 3):**
> Tại sao ở Hình EDA 3 bên phải, người vẽ lại **lọc riêng khung ban ngày `7h – 18h`** để so sánh Ngày thường – Cuối tuần – Ngày lễ, thay vì gộp chung cả 24 giờ?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Vì vào ban đêm (`0h–5h`), dù là Ngày thường, Cuối tuần hay Ngày lễ thì đường đều vắng như nhau (vài trăm xe). Lọc khung ban ngày `7h–18h` giúp phóng đại rõ sự khác biệt thật sự khi người dân đi làm vs nghỉ lễ, đồng thời **phơi bày ngay lập tức lỗi của dữ liệu gốc** (nếu không lan truyền nhãn lễ từ `00:00` sang ban ngày thì cột Ngày lễ ở khung `7h–18h` sẽ trống rỗng!).
> </details>

---

### 📊 HÌNH EDA 4 (`Cell 7`): Bản đồ nhiệt (`Heatmap`) Lưu lượng trung bình theo Thứ × Giờ
![Hình EDA 4 - Heatmap Thứ và Giờ](figures/fig_eda4_heatmap_day_hour.png)

* **Cách hiểu hình này:**
  * Là bảng lưới **7 hàng (Thứ Hai $\rightarrow$ Chủ Nhật) × 24 cột (`0h → 23h`) = 168 ô**. Con số trong mỗi ô là lượng xe trung bình của đúng Thứ đó – Giờ đó; màu tô theo mức độ đông: **vàng nhạt** (vắng tanh) $\rightarrow$ **cam** (đông vừa) $\rightarrow$ **đỏ sẫm** (đông nghẹt).
* **Bản chất của hình này suy ra cái gì?**
  1. **Tương tác chéo phi tuyến `Thứ × Giờ`:** Hai mảng đỏ sẫm chỉ xuất hiện khi thỏa mãn **đồng thời 2 điều kiện** (nằm trong Thứ 2–Thứ 6 **VÀ** nằm trong `6h–8h` hoặc `15h–17h`), đỉnh cao nhất tuần là `16h Thứ Tư (6.414 xe)` và `16h Thứ Ba (6.389 xe)`.
  2. **Sự khác biệt tinh tế giữa từng thứ lẻ (điều mà Hình EDA 2 gộp chung không thấy):** Chiều **Thứ Sáu** đông sớm từ `14h` và tối Thứ Sáu – Thứ Bảy thức muộn hơn; sáng **Chủ Nhật** vắng hơn hẳn sáng **Thứ Bảy** $\rightarrow$ **Suy ra:** Ngoài việc phân biệt Ngày thường/Cuối tuần, vẫn phải giữ cột chi tiết từng thứ trong tuần (`0 → 6`) và cần mô hình có khả năng **rẽ nhánh điều kiện chéo (`Nếu Thứ = ... VÀ Giờ = ...`)**.

> **🧠 Tự tư duy trước khi đi tiếp (Hình EDA 4):**
> Đã có Hình EDA 2 (so sánh Ngày thường vs Cuối tuần theo 24 giờ) rồi, vẽ thêm Hình EDA 4 (`Heatmap 7×24`) cho ta biết thêm thông tin mới nào?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Hình EDA 2 gộp 5 ngày đi làm vào 1 đường và gộp Thứ Bảy – Chủ Nhật vào 1 đường. Còn `Heatmap` tách rõ từng ngày lẻ trong tuần để thấy: **Thứ Sáu** khác Thứ Hai–Thứ Năm (tan tầm sớm, tối đông muộn), **Thứ Bảy** khác **Chủ Nhật** (sáng Chủ Nhật vắng nhất tuần), và chỉ rõ đỉnh nóng nhất rơi vào `16h Thứ Ba–Thứ Tư`. Nhờ đó ta biết phải giữ biến `day_of_week` (7 giá trị) chứ không chỉ dùng mỗi `is_weekend`.
> </details>

---

### 📊 HÌNH EDA 5 (`Cell 8`): Ma trận Tương quan `Pearson` (Trái) & Biểu đồ Tự tương quan `ACF` (Phải)
![Hình EDA 5 - Tương quan và Tự tương quan](figures/fig_eda5_correlation_autocorr.png)

* **Cách hiểu hình này:**
  * **Hình trái (`Pearson Correlation`):** Chấm điểm mối quan hệ **đường thẳng** giữa từng cặp cột số từ `-1` đến `+1`. Gần `0` nghĩa là không có quan hệ đường thẳng (nhưng *vẫn có thể có quan hệ đường cong phi tuyến*!).
  * **Hình phải (`ACF — Autocorrelation Function`):** Đo độ giống nhau giữa lượng xe **giờ hiện tại** với chính lượng xe của **1 giờ trước (`Lag 1`), 2 giờ trước (`Lag 2`), ..., 48 giờ trước (`Lag 48`)**. Cột càng cao lên gần `+1` nghĩa là quá khứ ở độ trễ đó càng giống hiện tại.
* **Bản chất của hình này suy ra cái gì?**
  1. **Các biến số thô có tương quan đường thẳng cực yếu (Hình trái):** `hour` chỉ `+0,35`, `temp` chỉ `+0,13`, `clouds_all = +0,04`, `rain_1h = 0,00`, `snow_1h = 0,00`, `day_of_week = -0,15` $\rightarrow$ **Suy ra:** Nếu bê nguyên các biến số thô đưa vào mô hình đường thẳng, kết quả chắc chắn sẽ kém vì quan hệ thật là **đường cong / rẽ nhánh**!
  2. **Quán tính thời gian & chu kỳ 24h cực mạnh (Hình phải):**
     * **Đỉnh `Lag 1h = +0,92`:** Lượng xe 1 giờ trước quyết định rất mạnh lượng xe giờ này (quán tính dòng xe trên cao tốc).
     * **Đáy `Lag 12h = -0,60`:** Cách nhau 12 tiếng thì ngày ngược pha đêm.
     * **Đỉnh `Lag 24h = +0,83` & `Lag 48h = +0,77`:** Quy luật giao thông lặp lại cực đều theo chu kỳ 24 giờ $\rightarrow$ **Suy ra:** Lấy lịch sử lượng xe `1 giờ trước`, `vài giờ liền trước`, và `24 giờ hôm qua` sẽ là "vũ khí hạng nặng" để dự báo — **nhưng CHỈ được phép lấy sau khi đã khử trùng và dựng lại lịch giờ liên tục ở bước Tiền xử lý**!

> **🧠 Tự tư duy trước khi đi tiếp (Hình EDA 5):**
> Tại sao Hình EDA 2 cho thấy `hour` (giờ trong ngày) điều khiển gần như toàn bộ lượng xe (từ 300 lên 6.000 xe), nhưng trên Ma trận `Pearson` (Hình EDA 5 trái), hệ số tương quan giữa `hour` và `traffic_volume` lại chỉ đạt có **`+0,35`**?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Vì `Pearson` chỉ đo **quan hệ đường thẳng tăng đều hoặc giảm đều**. Trong khi `hour` tăng từ `0 → 16` thì xe tăng, nhưng từ `17 → 23` giờ càng tăng thì xe lại **lao dốc giảm mạnh**! Nửa đầu tăng và nửa sau giảm triệt tiêu lẫn nhau khiến điểm đường thẳng `Pearson` tụt xuống chỉ còn `+0,35` — đây là bằng chứng rõ nhất cho thấy cần biến đổi `hour` sang vòng tròn lượng giác (`hour_sin`, `hour_cos`) và dùng mô hình phi tuyến!
> </details>

---

## 2.3. KẾT LUẬN TỔNG QUÁT TỪ BƯỚC THU THẬP & EDA ("BỆNH ÁN DỮ LIỆU THÔ")

Tổng hợp toàn bộ **Khảo sát tổng quát (Phần 1)** và **5 Hình EDA (Phần 2)**, ta chốt danh sách **5 vấn đề & quy luật gốc** để bàn giao trực tiếp sang **Bước 3 (Tiền xử lý)** và **Bước 4 (Tạo đặc trưng)**:

| STT | Lỗi / Đặc điểm rút ra từ Thu thập & EDA | Bằng chứng cụ thể | Bàn giao xử lý ở Bước sau |
| :-: | :--- | :--- | :--- |
| **1** | **Lỗi `NaN` giả & lệch giờ cột `holiday`** | `48.143` ô `NaN` (`99,87%`) do chữ `'None'` bị đọc nhầm; `61` dòng lễ chỉ gắn ở đúng `00:00`, mất nhãn lễ ở 23 giờ ban ngày (Hình EDA 3). | **Bước 3.1:** Đổi `NaN` $\rightarrow$ `'None'`, trích danh sách `53` ngày lễ *trước khi* xóa trùng giờ. **Bước 4:** Lan truyền cờ lễ cho đủ 24 giờ. |
| **2** | **Lỗi trùng lặp bản ghi & trùng mốc giờ `date_time`** | `17` dòng trùng cả 9 cột và **`7.629` dòng** trùng mốc giờ `date_time` (do 1 giờ có nhiều bản tin thời tiết). | **Bước 3.2:** Sắp xếp ổn định `mergesort` và giữ đúng 1 dòng đầu tiên cho mỗi mốc giờ (`48.204 → 40.575`). |
| **3** | **Đơn vị độ Kelvin & `11` dòng lỗi cảm biến vật lý** | `temp` ở độ K khó đọc và có **`10` dòng `0 K (-273,15°C)`**; `rain_1h` có **`1` dòng `9.831,3 mm/giờ`** đẩy `Std` lên `44,79 mm`. | **Bước 3.3:** Đổi `temp` sang độ C (`°C`) và lọc đúng 11 dòng vượt ngưỡng vật lý (`40.575 → 40.564`). |
| **4** | **Lỗi đứt gãy chuỗi thời gian (khuyết hàng nghìn giờ)** | Khung lịch chuẩn `52.551` giờ nhưng thực có `40.575` giờ (`40.564` sau lọc lỗi) $\rightarrow$ **thiếu `11.987` giờ (`22,81%`)**, có đợt mất liền nhiều tháng (2014–2015). | **Bước 3.4:** Dựng lưới chuẩn `52.551` giờ bằng `reindex`, tuyệt đối không bịa số nội suy và không dịch dòng trực tiếp; tính biến trễ trên lưới rồi `dropna` (`40.564 → 34.833`). |
| **5** | **Quy luật cốt lõi của dữ liệu sạch** | `traffic_volume` phân phối 2 đỉnh nhưng **0 ngoại lai** (EDA 1); dáng chữ M + vòng tròn 24h + khác biệt cuối tuần/lễ (EDA 2, 3); tương tác chéo Thứ × Giờ (EDA 4); `weather_description` trùng `weather_main`; quán tính `Lag 1h (+0,92)` & `Lag 24h (+0,83)` (EDA 5). | **Bước 3.3:** Giữ nguyên 100% `traffic_volume`. **Bước 4:** Biến toàn bộ quy luật này thành **26 đặc trưng số** chia làm Bộ A & Bộ B; xóa `weather_description` và `year`. |

> **🧠 Tự tư duy trước khi sang Bước 3 (Kết luận EDA):**
> Trong 4 lỗi dữ liệu trên, tại sao ta bắt buộc phải **trích danh sách ngày lễ (`Lỗi 1`) TRƯỚC KHI xóa trùng mốc giờ (`Lỗi 2`)**, và phải **lọc `11` dòng lỗi cảm biến (`Lỗi 3`) TRƯỚC KHI dựng lưới giờ & tạo biến trễ (`Lỗi 4`)**?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> 1. Nếu xóa trùng giờ trước, lỡ vào lúc `00:00` ngày lễ có 2 dòng trùng giờ mà dòng đầu ghi `'None'`, dòng sau ghi tên ngày lễ thì ta sẽ vô tình **xóa mất ngày lễ đó**! Trích danh sách 53 ngày lễ trước giúp bảo toàn 100% ngày lễ.
> 2. Nếu dựng lưới trước rồi mới xóa 11 dòng hỏng cảm biến sau thì lưới lại bị thủng lỗ mới; lọc 11 dòng lỗi trước rồi trải lên lưới `52.551` giờ giúp toàn bộ `11.987` giờ khuyết được gom sạch vào một bước đồng nhất.
> </details>

---

# PHẦN 3: TIỀN XỬ LÝ & LÀM SẠCH DỮ LIỆU CHI TIẾT TỪNG BƯỚC (`Cell 1 → Cell 4 Note 02`)

Dựa sát vào Bảng Bệnh Án ở Mục 2.3, toàn bộ quá trình làm sạch trong [code/note_02.ipynb](file:///d:/big%20data/btl_nhóm_3/code/note_02.ipynb) đi qua **4 trạm xử lý tuần tự**, biến bảng thô thành bảng sạch tuyệt đối:

```text
48.204 dòng thô  ──(Bước 3.1 & 3.2: Lưu 53 ngày lễ + Khử 7.629 trùng giờ)──▶  40.575 mốc giờ duy nhất
                 ──(Bước 3.3: Đổi °C + Lọc 11 dòng lỗi cảm biến vật lý) ──▶  40.564 giờ hợp lệ
                 ──(Bước 3.4: Reindex lưới 52.551h + Tính trễ + dropna) ──▶  34.833 dòng sạch hoàn chỉnh (0% NaN)
```

---

## 3.1. Bước làm sạch 1: Chuẩn hóa `holiday` & Lưu tập `53` ngày lễ (`Cell 1 Note 02`)
* **Làm cụ thể như thế nào?**
  1. Đổi toàn bộ `48.143` ô `NaN` trong cột `holiday` trả về lại đúng chuỗi gốc `"None"` và cắt khoảng trắng thừa: `.fillna("None").astype(str).str.strip()`.
  2. Lọc toàn bộ `61` dòng có `holiday != "None"`, cắt bỏ phần giờ-phút-giây bằng `.dt.normalize()` để rút ra tập hợp **`53` ngày lễ duy nhất (`holiday_days`)** lưu riêng ra một biến.
* **Tại sao KHÔNG dùng cách khác?**
  * ❌ *Xóa cột `holiday` vì thấy trống 99,87%:* Sai nghiêm trọng! Vì `NaN` chỉ là chữ `'None'` bị hiểu nhầm, xóa cột này là vứt mất tín hiệu làm giảm gần `1.700` xe vào ban ngày (Hình EDA 3).
  * ❌ *Chỉ điền `"None"` rồi để nguyên:* Sai vì 23 tiếng ban ngày (`01:00–23:00`) của ngày lễ vẫn bị coi như ngày đi làm bình thường!

> **🧠 Tự tư duy trước khi đi tiếp (Bước 3.1):**
> Tại sao có tới `61` dòng có tên ngày lễ, nhưng khi gom theo ngày (`dt.normalize()`) lại chỉ còn **`53` ngày lễ duy nhất**?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Bởi vì một số mốc `00:00:00` của ngày lễ bị **trùng mốc giờ** (ví dụ nửa đêm Giáng Sinh có 2 bản tin thời tiết tuyết/mây khác nhau nên lặp thành 2 dòng cùng ghi `"Christmas Day"`). Khi lấy ngày duy nhất (`set`), 61 dòng đó quy về đúng **`53` ngày lễ thật sự** trong suốt 6 năm (`2012–2018`).
> </details>

---

## 3.2. Bước làm sạch 2: Sắp xếp ổn định & Khử `7.629` dòng trùng mốc giờ (`Cell 2 Note 02`)
* **Làm cụ thể như thế nào?**
  1. Sắp xếp bảng theo thứ tự thời gian tăng dần của `date_time` bằng thuật toán sắp xếp ổn định **`kind="mergesort"`** (giữ nguyên thứ tự xuất hiện ban đầu của các dòng có cùng mốc giờ).
  2. Khử trùng theo cột khóa thời gian: `drop_duplicates(subset=["date_time"], keep="first")` $\rightarrow$ loại bỏ **`7.629` dòng** lặp giờ, đưa bảng từ `48.204` dòng xuống còn **`40.575` dòng** và kiểm tra khẳng định `assert df["date_time"].is_unique`.
* **Tại sao KHÔNG dùng cách khác?**
  * ❌ *Chỉ xóa `17` dòng trùng hệt cả 9 cột:* Vẫn còn `7.612` dòng trùng mốc giờ, khiến 1 giờ mưa tuyết bị tính đúp 4–6 lần khi học và làm hỏng hoàn toàn bước nhảy 1 giờ của chuỗi thời gian.
  * ❌ *Nối gộp các chữ thời tiết trong cùng 1 giờ lại (ví dụ `"Rain+Mist+Snow"`):* Tạo ra hàng trăm tổ hợp nhãn thời tiết lai ghép cực hiếm khiến mô hình bị loãng dữ liệu.

> **🧠 Tự tư duy trước khi đi tiếp (Bước 3.2):**
> Khi xóa `7.629` dòng trùng `date_time` và chỉ giữ lại dòng đầu tiên (`keep="first"`), ta có làm mất thông tin lượng xe `traffic_volume` của giờ đó không?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> **Không hề mất!** Vì cảm biến mặt đường chỉ đếm **1 con số `traffic_volume` duy nhất** cho cả giờ đó; các dòng lặp chỉ là do nhiều bản tin thời tiết phụ ghép chung vào cùng một con số `traffic_volume` giống hệt nhau.
> </details>

---

## 3.3. Bước làm sạch 3: Đổi đơn vị nhiệt độ `°C` & Lọc `11` ngoại lai lỗi cảm biến (`Cell 3 Note 02`)
* **Làm cụ thể như thế nào?**
  1. Đổi nhiệt độ từ Kelvin sang độ C bằng phép trừ tuyến tính: `temp_c = temp - 273.15` (giữ nguyên hình dạng phân bố, giúp người đọc dễ kiểm soát ngưỡng nhiệt độ thật).
  2. Áp dụng **ngưỡng vật lý chắc chắn 100% là hỏng cảm biến**:
     * Loại bỏ dòng có **`temp_c <= -50°C`** $\rightarrow$ xóa đúng **`10` dòng** `-273,15°C` (`Min` trở về **`-29,76°C`**, khớp mùa đông Minnesota).
     * Loại bỏ dòng có **`rain_1h >= 500 mm`** $\rightarrow$ xóa đúng **`1` dòng** `9.831,3 mm` (`Max` trở về **`55,63 mm`**, kéo `Std` mưa từ **`48,81`** tụt về **`0,77 mm`**).
  3. **Giữ nguyên 100% cột `traffic_volume`** (`0 – 7.280` xe/giờ).
  4. Tổng cộng bỏ đúng `11` dòng (`0,03%` dữ liệu), bảng còn **`40.564` dòng**.
* **Tại sao KHÔNG dùng lọc ngoại lai thống kê tự động (`IQR` hoặc `Z-score`)?**
  * ❌ Với `rain_1h` và `snow_1h`, hơn 85% số giờ trong năm trời không mưa không tuyết nên $Q_1 = Q_3 = 0 \Rightarrow \text{IQR} = 0$! Nếu áp công thức `IQR`, máy sẽ coi **mọi giờ có mưa/tuyết (> 0 mm) đều là ngoại lai và xóa sạch sành sanh 100% các giờ mưa tuyết**!
  * ❌ Với `temp_c` và `traffic_volume`, `IQR/Z-score` có thể cắt nhầm những ngày mùa đông lạnh thật sự hoặc các giờ cao điểm đông xe thật sự.

> **🧠 Tự tư duy trước khi đi tiếp (Bước 3.3):**
> Thay vì xóa `11` dòng hỏng cảm biến đó, tại sao ta không thay `10` dòng `-273,15°C` bằng nhiệt độ trung bình cả năm (khoảng `8°C`) để giữ lại 11 dòng?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Có 2 lý do: (1) Nếu giờ hỏng cảm biến rơi vào mùa đông âm `15°C` mà ta nhét nhiệt độ trung bình cả năm `8°C` vào thì sẽ **bịa sai hoàn toàn bối cảnh thời tiết thật** của giờ đó; (2) `11` dòng trên `40.575` dòng chỉ chiếm **`0,03%`** — quá nhỏ để ảnh hưởng đến kích thước dữ liệu, nên xóa bỏ sạch sẽ an toàn và trung thực hơn nhiều!
> </details>

---

## 3.4. Bước làm sạch 4: Dựng lưới giờ chuẩn `52.551` giờ (`Reindex`) xử lý `11.987` giờ khuyết (`Cell 4 Note 02`)
Đây là bước **ăn điểm kỹ thuật cao nhất** trong toàn bộ khâu tiền xử lý chuỗi thời gian!

* **Làm cụ thể như thế nào?**
  1. Tạo một trục thời gian chuẩn cách đều đúng 1 tiếng (`freq="h"`) từ `2012-10-02 09:00` đến `2018-09-30 23:00` $\rightarrow$ dài đúng **`52.551` giờ**.
  2. Dùng lệnh `.set_index("date_time").reindex(full_idx)` để ốp `40.564` dòng thật vào đúng ô giờ trên khung lịch này $\rightarrow$ toàn bộ **`11.987` giờ bị mất điện/bảo trì (`22,81%`)** tự động hiện nguyên hình thành các dòng `NaN` đứng đúng chỗ bị khuyết.
  3. Tính toán các đặc trưng quá khứ (`1 giờ trước`, `24 giờ trước`, `trung bình 3 giờ trước`) **trực tiếp trên lưới `52.551` giờ này**. Nếu đúng 1 giờ trước hoặc 24 giờ trước bị mất điện (`NaN`), giá trị quá khứ sẽ nhận `NaN` trung thực chứ không lấy nhầm giờ khác.
  4. Cuối cùng gọi `dropna()` để lọc bỏ:
     * `11.987` dòng trống (vốn không có số đo thật).
     * `5.731` dòng nằm ngay rìa sau các đợt mất điện (vì thiếu số đo thật của 1h, 3h hoặc 24h liền trước).
     * $\rightarrow$ Thu được tập sạch cuối cùng **`34.833` dòng** (**100% số đo thật, `0` giá trị khuyết, khớp đồng nhất cho mọi mô hình**).
* **Tại sao KHÔNG dùng 2 cách làm sai phổ biến?**
  * ❌ *Cách sai 1 — Không `reindex`, cứ `.shift(1)` hay `.shift(24)` thẳng trên `40.564` dòng:* Khi trạm mất điện từ `11h` đến `14h`, dòng `10h` nằm sát ngay trên dòng `15h` $\rightarrow$ `.shift(1)` sẽ lấy nhầm lượng xe của `10h` (5 tiếng trước!) gán làm "1 giờ trước" cho `15h`! Thực tế kiểm chứng nếu dịch trực tiếp sẽ làm **sai lệch tới `11.743` dòng** khi lùi 24 bước!
  * ❌ *Cách sai 2 — Dùng Nội suy (`interpolate`) hay kéo giá trị cũ đắp sang (`ffill`) lấp đầy `11.987` giờ trống:* Vì giai đoạn `2014–2015` trạm đo nghỉ bảo trì liền nhiều tuần lễ, nội suy sẽ **tự bịa ra gần `12.000` giờ giao thông ảo không hề tồn tại**, làm méo mó hoàn toàn quy luật học và chấm điểm giả tạo!

> **🧠 Tự tư duy trước khi đi tiếp (Bước 3.4):**
> Sau bước `dropna()`, số dòng giảm từ `40.564` xuống còn `34.833` (giảm đi `5.731` dòng có số đo thật). Có bị "phí" dữ liệu quá không và tại sao chấp nhận bỏ `5.731` dòng này?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Không hề phí — đây là sự đánh đổi bắt buộc để đảm bảo **độ trung thực tuyệt đối và công bằng khi đối sánh mô hình**:
> 1. `5.731` dòng đó nằm ngay sau các lỗ hổng mất điện nên thiếu ít nhất 1 trong 3 giá trị `lag_1h`, `lag_24h` hoặc `roll_3h` thật. Thay vì bịa số giả điền vào, ta giữ đúng `34.833` dòng có đủ 100% quan sát thật.
> 2. Dùng chung chính xác `34.833` dòng sạch này cho cả Bộ A và Bộ B giúp so sánh mọi mô hình trên **cùng một tập dữ liệu chuẩn mực duy nhất**!
> </details>

---

# PHẦN 4: KỸ THUẬT TẠO ĐẶC TRƯNG (`Feature Engineering`) & ĐÓNG GÓI `.parquet` / `.json` (`Cuối Note 02`)

**Tạo đặc trưng là gì?** Máy tính không có mắt để nhìn biểu đồ chữ M hay bảng Heatmap như con người; nó chỉ hiểu được **các cột con số**. Tạo đặc trưng chính là biến toàn bộ **các quy luật ta phát hiện được ở Phần 2 (EDA)** thành **26 cột con số đầu vào** sắc nét để mô hình học được dễ nhất!

---

## 4.1. Giải mã chi tiết 26 Đặc trưng: TẠI SAO sinh ra — Sinh ra NHƯ THẾ NÀO — Để LÀM CÁI GÌ?

### 🔹 Nhóm 1: Đặc trưng Lịch & Chu kỳ (`8` biến)

| Tên đặc trưng | Tại sao lại sinh ra? (Từ EDA nào?) | Sinh ra NHƯ THẾ NÀO? (Công thức / cách tạo) | Sinh ra để LÀM CÁI GÌ? |
| :--- | :--- | :--- | :--- |
| **`hour`** (`0–23`) | Từ **EDA 1 & 2**: Lượng xe biến thiên dữ dội theo từng tiếng trong ngày (đêm `300` vs ngày `6.000`). | Trích phần giờ từ cột `date_time`: `dt.hour`. | Cho mô hình biết chính xác đang là mấy giờ trong ngày để chia ngưỡng Ngày/Đêm và các khung cao điểm. |
| **`day_of_week`** (`0–6`) | Từ **EDA 4**: Thứ Sáu tan tầm sớm, sáng Chủ Nhật vắng nhất tuần — từng thứ có nét riêng. | Trích thứ từ `date_time`: `dt.dayofweek` (`0` = Thứ Hai ... `6` = Chủ Nhật). | Giúp mô hình phân biệt hành vi đi lại tinh tế giữa từng ngày lẻ trong tuần. |
| **`month`** (`1–12`) | Dữ liệu kéo dài 6 năm ở Minnesota có mùa đông tuyết lạnh và mùa hè ấm áp khác nhau. | Trích tháng từ `date_time`: `dt.month`. | Giúp mô hình nắm bắt quy luật mùa vụ giao thông trong năm. |
| **`is_weekend`** (`0/1`) | Từ **EDA 2**: Đường Ngày thường (chữ M 2 đỉnh) khác hẳn đường Cuối tuần (1 đỉnh thoải). | Gán `1` nếu `day_of_week >= 5` (Thứ 7, CN), ngược lại `0`. | Tạo "công tắc bật/tắt" rõ ràng giúp mọi mô hình tách riêng ngay lập tức 2 chế độ Ngày đi làm và Cuối tuần. |
| **`is_holiday`** (`0/1`) | Từ **EDA 3**: Cột `holiday` gốc chỉ gắn lúc `00:00`, trong khi ngày lễ kéo lượng xe ban ngày sụt mạnh (`5.000 → 3.300`). | So sánh ngày (`dt.normalize()`) của từng dòng với tập **`53` ngày lễ** (`holiday_days`) đã lưu ở Bước 3.1 $\rightarrow$ bật `1` cho **đủ cả 24 giờ** ngày lễ, ngày thường `0`. | Sửa triệt để lỗi lệch giờ lễ và báo cho mô hình biết cả 24 tiếng hôm đó là ngày nghỉ lễ. |
| **`is_rush_hour`** (`0/1`) | Từ **EDA 2 & 4**: Hai đỉnh nhọn chữ M chỉ xảy ra khi **VỪA** rơi vào `7–9h` hoặc `16–18h`, **VỪA** là ngày làm việc bình thường. | Biến tương tác thủ công: nhận `1` khi `hour` thuộc `[7,8,9,16,17,18]` **VÀ** `is_weekend == 0` **VÀ** `is_holiday == 0`; ngược lại `0`. | Chỉ điểm trực tiếp đúng 2 vùng đỉnh kẹt xe cho mô hình (đặc biệt giúp mô hình đường thẳng nhận ra cao điểm mà không bật nhầm vào sáng cuối tuần hay ngày lễ!). |
| **`hour_sin` & `hour_cos`** (`-1` đến `+1`) | Từ **EDA 2 & 5**: Trên đồng hồ, `23h` đêm sát cạnh `0h` sáng, nhưng nếu chỉ viết số `23` và `0` thì máy tưởng chúng cách xa nhau nhất ngày! | Chiếu giờ lên vòng tròn lượng giác 24h:<br>$\text{hour\_sin} = \sin(2\pi \cdot \text{hour}/24)$<br>$\text{hour\_cos} = \cos(2\pi \cdot \text{hour}/24)$ | Giúp máy hiểu bản chất **tuần hoàn khép kín** của thời gian (`23h` nối mượt sang `0h`) và giúp `hour_cos` đạt tương quan tuyến tính cực mạnh (**`-0,77`**) với chu kỳ Ngày–Đêm! |

* **Tại sao chủ động KHÔNG tạo / LOẠI BỎ cột `year` (năm)?**
  * Vì tập `Train` là `2012–2017` còn tập `Test` là `2018` (giá trị mới hoàn toàn chưa từng xuất hiện khi học). Các mô hình cây quyết định không biết ngoại suy vượt ngoài năm `2017` nên giữ `year` vừa vô ích cho năm `2018` vừa dễ gây học vẹt theo từng năm cũ!

---

### 🔹 Nhóm 2: Đặc trưng Thời tiết (`15` biến)

| Tên đặc trưng | Tại sao lại sinh ra? | Sinh ra NHƯ THẾ NÀO? | Sinh ra để LÀM CÁI GÌ? |
| :--- | :--- | :--- | :--- |
| **`temp_c`, `rain_1h`, `snow_1h`, `clouds_all`** (`4` biến) | Từ **Bước 1 & 3**: Phản ánh cường độ thời tiết vật lý theo mức độ liên tục (`°C`, `mm`, `%`). | Lấy `temp_c` đã đổi từ Kelvin sang `°C` và 3 cột định lượng đã lọc sạch ngoại lai. | Cho mô hình biết mức độ lạnh sâu, mưa to/nhỏ, tuyết dày/mỏng hay trời âm u tác động đến dòng xe. |
| **`wm_Clear`, `wm_Clouds`, ..., `wm_Thunderstorm`** (`11` biến nhị phân `0/1`) | Từ **EDA 3**: Trạng thái thời tiết (`Snow`, `Fog`, `Squall`, `Thunderstorm`...) kéo lưu lượng giảm rõ rệt, nhưng mô hình toán học không đọc được chữ! | Dùng **`One-Hot Encoding`** (`pd.get_dummies`) tách cột chữ `weather_main` (11 loại) thành **11 cột công tắc `0/1`** độc lập. | Giúp mô hình đo tác động riêng của từng loại thời tiết mà **không bị hiểu nhầm thứ tự lớn bé** như cách gán số `1, 2, 3, 4` (`Label Encoding` dễ làm máy hiểu sai rằng `Snow = 4` lớn gấp 4 lần `Clear = 1`!). |

* **Tại sao chủ động LOẠI BỎ cột `weather_description` (38 nhãn)?**
  * Vì 38 mô tả nhỏ chỉ là chi tiết lặp lại của 11 nhóm `weather_main`. Nếu `One-Hot` cả hai cột sẽ sinh thêm 38 cột thưa thớt, gây **đa cộng tuyến (trùng lặp thông tin)** làm rối mô hình tuyến tính và dễ gây quá khớp.

> 👉 **BỘ ĐẶC TRƯNG A (`23` biến) = Nhóm 1 (`8` biến Lịch) + Nhóm 2 (`15` biến Thời tiết):**
> * **Dùng cho kịch bản nào?** **Dự báo lập kế hoạch dài hạn** (dự báo trước nhiều ngày/tuần khi ta chỉ biết lịch và dự báo thời tiết, *chưa biết số xe 1 giờ trước*), và là nền tảng cho **App Web Demo**.

---

### 🔹 Nhóm 3: Đặc trưng Trễ & Trung bình trượt (`3` biến lịch sử lưu lượng)

Được tính **ngay trên lưới chuẩn `52.551` giờ** ở Bước 3.4 để đảm bảo lệch đúng 1 tiếng / 24 tiếng đồng hồ thật:

| Tên đặc trưng | Tại sao lại sinh ra? (Từ EDA nào?) | Sinh ra NHƯ THẾ NÀO? (Code cụ thể) | Sinh ra để LÀM CÁI GÌ? |
| :--- | :--- | :--- | :--- |
| **`lag_1h`** | Từ **EDA 5 (`ACF`)**: Độ tự tương quan ở độ trễ 1 giờ cao nhất toàn bảng (**`+0,92`**). | `traffic_volume.shift(1)` — kéo cột số xe tụt xuống **1 dòng** trên lưới 52.551h để lấy lượng xe đúng **1 giờ liền trước ($y_{t-1}$)**. | Bắt trọn **quán tính tức thời** của dòng xe (1 giờ trước đang tắc hay đang vắng thì giờ này nối tiếp rất sát). |
| **`lag_24h`** | Từ **EDA 5 (`ACF`)**: Chu kỳ lặp 24 giờ cực mạnh (**`+0,83`**). | `traffic_volume.shift(24)` — kéo tụt xuống **24 dòng** trên lưới 52.551h để lấy lượng xe **cùng giờ ngày hôm qua ($y_{t-24}$)**. | Cung cấp **mỏ neo chu kỳ ngày** giúp mô hình biết mặt bằng lưu lượng của đúng khung giờ đó 1 ngày trước. |
| **`roll_3h`** | Lượng xe 1 giờ đơn lẻ đôi lúc bị nhiễu cục bộ tăng/giảm bất thường. | `traffic_volume.shift(1).rolling(3).mean()` — **bắt buộc `.shift(1)` trước** rồi mới lấy trung bình 3 giờ liền kề $(y_{t-3}+y_{t-2}+y_{t-1})/3$. | **Làm mượt xu hướng 3 giờ gần nhất** (xe đang trên đà tăng lên cao điểm hay đang trên đà vãn dần). Đặt `.shift(1)` trước là luật sắt để **chống rò rỉ đáp án $y_t$ (`Data Leakage`)**! |

> 👉 **BỘ ĐẶC TRƯNG B (`26` biến) = Bộ A (`23` biến) + Nhóm 3 (`3` biến Trễ):**
> * **Dùng cho kịch bản nào?** **Vận hành cảnh báo ngắn hạn trực tuyến** (dự báo trước 1 giờ tại trạm điều hành đã có cảm biến truyền số xe vừa đo xong), đồng thời dùng đối sánh với Bộ A để đo xem lịch sử lưu lượng giúp giảm bao nhiêu `%` sai số (`RQ1`).

### Kiểm chứng trực quan hiệu quả của Bước Tạo đặc trưng:
![Hình tương quan các đặc trưng mới tạo](figures/fig_feature_correlation.png)
* **Nhìn biểu đồ thanh bên phải:** Ở Hình EDA 5 trước khi tạo đặc trưng, cột thô mạnh nhất chỉ đạt `+0,35` (`hour`). Sau khi qua Bước 4, các đặc trưng mới tạo nhảy vọt độ tương quan với `traffic_volume`: **`lag_1h (+0,91)`**, **`lag_24h (+0,86)`**, **`hour_cos (-0,77)`**, **`roll_3h (+0,76)`**, **`is_rush_hour (+0,53)`** — chứng minh tạo đặc trưng đã chuyển hóa cực kỳ thành công quy luật ẩn thành tín hiệu sáng rõ!

> **🧠 Tự tư duy trước khi đi tiếp (Mục 4.1):**
> Trong công thức `roll_3h = traffic_volume.shift(1).rolling(3).mean()`, nếu ai đó quên mất `.shift(1)` mà viết thẳng thành `traffic_volume.rolling(3).mean()` thì chuyện kinh khủng gì sẽ xảy ra?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Nếu quên `.shift(1)`, cửa sổ `rolling(3)` tại thời điểm $t$ sẽ cộng trung bình của **$(y_{t-2} + y_{t-1} + y_t) / 3$** — tức là nhét thẳng **chính đáp án $y_t$ đang cần đi đoán** vào bên trong biến đầu vào $X$! Mô hình sẽ gian lận nhìn thấy trước đáp án (**Data Leakage**), điểm kiểm tra ảo lên tới `99,9%` nhưng ra thực tế không chạy được vì lúc cần đoán $y_t$ thì làm gì đã có $y_t$!
> </details>

---

## 4.2. Cầu nối sang Mô hình hóa: Tại sao phải xuất ra CẢ 2 FILE `.parquet` và `.json`?

Cuối `Note 02`, nhóm không xuất `.csv` mà đóng gói 2 file đi cặp trong thư mục `data/processed/`:
1. **[clean_data.parquet](file:///d:/big%20data/btl_nhóm_3/data/processed/clean_data.parquet) (`34.833 × 30` cột, nặng `0,5 MB`):**
   * Gồm `26` cột Bộ B + `traffic_volume` + `date_time` + `2` cột chữ gốc (`weather_main`, `holiday` giữ lại để phân tích lỗi ở Bước 6).
   * **Tại sao chọn `.parquet` thay vì `.csv`?** (1) Bảo toàn 100% kiểu dữ liệu `datetime64`, `int64`, `float64`, `str` (không bao giờ lặp lại lỗi đọc chữ `"None"` thành `NaN` như CSV!); (2) Lưu hướng cột nén nhẹ hơn CSV 5–10 lần; (3) Là định dạng chuẩn tối ưu nhất cho `PySpark` ở Note 4.
2. **[clean_data.json](file:///d:/big%20data/btl_nhóm_3/data/processed/clean_data.json) (`88` dòng cấu hình):**
   * Lưu "bản hợp đồng dùng chung" gồm: danh sách chính xác `23` cột `FEATURES_A`, `26` cột `FEATURES_B` và mốc chia tập `"TEST_START": "2018-01-01"`.
   * **Tại sao cần thêm `.json`?** Để tách biệt **Dữ liệu** (`.parquet`) và **Cấu hình cột** (`.json`), đảm bảo Note 3, Note 4 và Web Demo đọc chung **một thứ tự cột và một mốc chia tập duy nhất**, không bao giờ bị lệch hay gõ sai tên cột!

> **🧠 Tự tư duy trước khi sang Bước 5 (Mục 4.2):**
> Nếu ở cuối Note 2 ta lưu bảng sạch ra file `.csv` rồi sang Note 3 dùng `pd.read_csv()` đọc lên, lỗi cũ nào ở Phần 1 có thể tự động quay trở lại?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Có 2 lỗi quay lại ngay: (1) Cột `date_time` bị biến ngược về dạng chuỗi văn bản `object` phải ép kiểu lại; (2) Chuỗi `"None"` trong cột `holiday` sẽ **lại bị `pd.read_csv()` tự động hiểu nhầm thành `NaN`** một lần nữa! Lưu `.parquet` chặn đứng cả hai lỗi này.
> </details>

---

# PHẦN 5: MÔ HÌNH HÓA — CHIA TẬP, GIẢI MÃ CHI TIẾT 5 MÔ HÌNH & TINH CHỈNH SIÊU THAM SỐ (`Cell 1 → Cell 3 Note 03`)

File [code/note_03.ipynb](file:///d:/big%20data/btl_nhóm_3/code/note_03.ipynb) nhận dữ liệu sạch từ `clean_data.parquet` + `clean_data.json` để trả lời **2 câu hỏi nghiên cứu lớn**:
* **`RQ1`:** Khi bổ sung 3 đặc trưng trễ (**Bộ B** so với **Bộ A**), sai số dự báo giảm được bao nhiêu `%`?
* **`RQ2`:** Trong 5 phương pháp từ đơn giản đến nâng cao, mô hình nào phù hợp và chính xác nhất cho dự báo lưu lượng giao thông theo giờ?

---

## 5.1. Nguyên tắc Chia tập `Train / Test` theo mốc thời gian (`Cell 1 Note 03`)
* **Cách chia:** Cắt dọc bảng `34.833` dòng tại ranh giới giao thừa **`01/01/2018 00:00:00`**:
  * **Tập Huấn luyện (`Train` — để máy học):** `2012 – 2017` (`28.353` dòng — **`81,4%`**).
  * **Tập Kiểm tra (`Test` — đề thi thật):** Toàn bộ năm `2018` (`6.480` dòng — **`18,6%`**).
* **Tại sao BẮT BUỘC chia theo mốc thời gian mà CẤM chia trộn ngẫu nhiên (`train_test_split(shuffle=True)`)?**
  * Nếu bốc ngẫu nhiên từng giờ, dòng `09:00` ngày mai có thể lọt vào tập `Train` (mang theo `lag_1h` chính là số xe của `08:00`!) trong khi dòng `08:00` nằm ở tập `Test` $\rightarrow$ mô hình đã nhìn trộm đáp án tương lai (**`Data Leakage`**). Cắt thẳng tại `01/01/2018` ép mô hình học hoàn toàn từ quá khứ để thi trên 1 năm tương lai mới tinh chưa từng thấy!

> **🧠 Tự tư duy trước khi đi tiếp (Mục 5.1):**
> Ngoài việc chống rò rỉ dữ liệu, việc lấy trọn giai đoạn `2018` (`6.480` giờ — khoảng 9 tháng) làm tập `Test` có lợi ích gì so với việc chỉ cắt 1 tuần cuối cùng làm tập `Test`?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Nếu chỉ cắt 1 tuần cuối (ví dụ tuần tháng 9 mùa thu mát mẻ), ta sẽ không biết mô hình chạy vào **mùa đông tuyết rơi** hay **dịp nghỉ Tết Dương lịch, Quốc khánh** tốt hay dở. Lấy trọn năm `2018` (`6.480` giờ) bao phủ đủ cả mùa đông băng tuyết, mùa xuân, mùa hè, mùa thu và nhiều ngày lễ lớn giúp kết quả đánh giá mang tính khách quan và tin cậy cao nhất!
> </details>

---

## 5.2. Giải thích chi tiết 5 Mô hình: Là gì — Hoạt động ra sao — Tác dụng gì — Tại sao dùng nó trong bài toán này?

5 mô hình trong dự án **không hề chọn ngẫu nhiên**, mà được thiết kế thành **một bậc thang khoa học gồm 5 nấc**: mỗi mô hình đứng sau ra đời để giải quyết đúng điểm yếu chí mạng của mô hình đứng trước!

---

### 🥉 MÔ HÌNH 1: `Seasonal Naive Baseline` (Mô hình cơ sở ngây thơ theo chu kỳ 24 giờ)
* **1. Nó LÀ GÌ?**
  * Không phải thuật toán học máy phức tạp, mà là quy tắc chép lịch sử đơn giản nhất: *"Hôm qua vào giờ này có bao nhiêu xe thì hôm nay vào giờ này đoán y hệt bấy nhiêu xe!"* ($\hat{y}_t = y_{t-24} = \text{lag\_24h}$).
* **2. Hoạt động ra sao?**
  * Ví dụ `08:00` sáng hôm qua có `5.600` xe $\rightarrow$ phán ngay `08:00` sáng hôm nay cũng `5.600` xe, bỏ qua hoàn toàn thứ trong tuần, ngày lễ và thời tiết.
* **3. Tác dụng trong dự án là gì?**
  * Đóng vai trò làm **"Mốc sàn / Vạch xuất phát (`Baseline`)"** đạt `MAE = 568,37` xe/giờ (`R² = 0,7251`).
* **4. Tại sao ĐƯA nó vào bài toán này?**
  * Trong Khoa học Dữ liệu, không thể tự khoe *"mô hình AI của tôi đạt `MAE = 138` xe là rất giỏi"* khi chưa có mốc so sánh! Đặt `Baseline` ở nấc 1 giúp chứng minh: bất kỳ thuật toán AI nào tệ hơn `568,37` xe là thất bại, còn thắng sâu hơn `568,37` xe mới chứng tỏ AI thực sự mang lại giá trị vượt trội so với cách đoán thủ công.
* **5. Điểm yếu chí mạng:** Bị **lệch pha 1 ngày** mỗi khi chuyển chế độ (sáng Thứ Bảy chép nhầm cảnh kẹt xe sáng Thứ Sáu; ngày đi làm `02/01` chép nhầm cảnh vắng xe ngày Tết `01/01` $\rightarrow$ sai hàng nghìn xe!).

---

### 📐 MÔ HÌNH 2: `Linear Regression` (Hồi quy tuyến tính bội — `OLS` kèm `StandardScaler`)
* **1. Nó LÀ GÌ?**
  * Là thuật toán học máy nền tảng nhất, giả định lượng xe là một **phương trình đường thẳng (tổ hợp cộng bậc nhất)** của tất cả các biến đầu vào:
    $$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_p x_p$$
* **2. Hoạt động ra sao?**
  * Trước khi học, đi qua bộ chuẩn hóa **`StandardScaler`** (đưa các cột có thang đo khác nhau như `°C`, `%`, `mm`, `xe` về cùng trung bình `0`, độ lệch chuẩn `1`). Sau đó thuật toán Bình phương tối thiểu (`OLS`) giải phương trình tìm bộ trọng số $\beta_j$ sao cho tổng bình phương sai số nhỏ nhất.
* **3. Tác dụng trong dự án là gì?**
  * Đại diện cho **nhóm mô hình tuyến tính cơ bản**: chạy cực nhanh (`< 0,05` giây), công thức minh bạch, dùng để **kiểm định giả thuyết xem quy luật giao thông có giải được bằng đường thẳng hay không**.
* **4. Tại sao ĐƯA nó vào bài toán này?**
  * Là bài kiểm tra thực nghiệm trực tiếp cho phát hiện ở Hình EDA 2 & 5! Kết quả chứng minh đúng như EDA dự đoán:
    * Trên **Bộ A** (không có biến trễ), `Linear Regression` đạt `MAE = 631,51` xe — **thua cả `Baseline` (`568,37`)** vì đường thẳng không bẻ cong thành chữ M và không bắt được tương tác chéo `Giờ × Thứ`.
    * Trên **Bộ B** (có thêm `lag_1h`, `lag_24h`, `roll_3h`), sai số giảm mạnh xuống `MAE = 353,76` xe nhờ bám vào quán tính tuyến tính của `lag_1h`.
* **5. Điểm yếu chí mạng:** Không học được đường cong phi tuyến và rất dễ bị **"nổ trọng số"** do **đa cộng tuyến** (khi các cột đầu vào có liên hệ chặt với nhau như `11` cột `wm_*` hay cặp `lag_1h` và `roll_3h`).

---

### 🛡️ MÔ HÌNH 3: `Ridge Regression` (Hồi quy tuyến tính điều chuẩn `L2`)
* **1. Nó LÀ GÌ?**
  * Về cốt lõi vẫn là phương trình đường thẳng như `Linear Regression`, nhưng được gắn thêm **cơ chế phạt (phanh hãm) `L2`** (trong bài chọn hệ số phạt `alpha = 10.0`).
* **2. Hoạt động ra sao?**
  * Thay vì chỉ tối thiểu hóa sai số dự báo, `Ridge` tối thiểu hóa:
    $$\text{Hàm mục tiêu} = \text{Tổng bình phương sai số} + \alpha \sum_{j=1}^{p} \beta_j^2$$
  * Hễ có 2 biến trùng lặp thông tin làm `OLS` định kéo hệ số này lên `+1.000.000` và hệ số kia xuống `-1.000.000`, cụm phạt $\alpha \sum \beta_j^2$ lập tức phình khổng lồ để ép mọi hệ số co gọn lại ổn định!
* **3. Tác dụng trong dự án là gì?**
  * Làm **chuẩn đối sánh tuyến tính ổn định (chữa bệnh đa cộng tuyến)** cho Bộ B (đạt `MAE = 353,61` xe, `R² = 0,9416`, thắng xa `Baseline`).
* **4. Tại sao ĐƯA nó vào bài toán này?**
  * Vì bộ đặc trưng của ta chắc chắn có đa cộng tuyến (`11` cột One-Hot thời tiết có tổng luôn bằng `1`; `lag_1h` và `roll_3h` tương quan rất cao). Đưa `Ridge` vào cạnh `Linear` để chứng minh một điều sâu sắc: **kể cả khi đã sửa triệt để lỗi đa cộng tuyến bằng điều chuẩn `L2`, mô hình đường thẳng vẫn bị "đụng trần" ở mức `~631` xe (Bộ A) và `~353` xe (Bộ B)** $\rightarrow$ khẳng định muốn bứt phá phải chuyển sang **họ Mô hình Cây phi tuyến**!

---

### 🌲 MÔ HÌNH 4: `Random Forest Regressor` (Rừng ngẫu nhiên — Cơ chế `Bagging` song song)
* **1. Nó LÀ GÌ?**
  * Là mô hình tập hợp nhiều **Cây quyết định (`Decision Tree`)** theo cơ chế **`Bagging` (Hội đồng chuyên gia bỏ phiếu song song)**. Mỗi cây là một chuỗi câu hỏi rẽ nhánh `Nếu ... Thì ...` giống hệt tư duy con người (ví dụ: *Nếu `hour` thuộc `7–9h` VÀ `is_weekend == 0` VÀ `lag_1h > 4500` VÀ `wm_Snow == 0` $\rightarrow$ phán `~5.900` xe*).
* **2. Hoạt động ra sao?**
  * Trồng cùng lúc **`100` cây quyết định độc lập song song** (`n_estimators = 100`, độ sâu `max_depth = 12`). Để 100 cây không nghĩ giống hệt nhau: (a) mỗi cây học trên một giỏ dữ liệu bốc mẫu ngẫu nhiên có hoàn lại (*Bootstrap*), và (b) tại mỗi nhánh rẽ, mỗi cây chỉ nhìn ngẫu nhiên **`1/3` số cột đặc trưng** (`max_features = 1/3`).
  * Khi dự báo, cả 100 cây cùng phán rồi **lấy trung bình cộng của 100 cây** làm kết quả cuối!
* **3. Tác dụng trong dự án là gì?**
  * Đại diện tiêu biểu của nhóm **cây phi tuyến giảm phương sai (`Bagging`)**:
    * Phá tan giới hạn đường thẳng: ở **Bộ A**, kéo sai số tụt gần **3 lần** từ `631` xe xuống **`229,66` xe (`R² = 0,9625`)**; ở **Bộ B**, kéo xuống **`143,95` xe (`R² = 0,9871`)** *(trên cấu hình đối sánh báo cáo: `213,64` xe, `R² = 0,9760`)*.
    * Vì 100 cây độc lập hoàn toàn nên chia tải song song cực dễ $\rightarrow$ được chọn làm mô hình chuẩn đo tốc độ phân tán **PySpark ở Bước 7 (`Note 04`)**.
* **4. Tại sao ĐƯA nó vào bài toán này?**
  * Vì Hình EDA 2 & 4 đã chỉ rõ giao thông là bài toán **tương tác chéo `Giờ × Thứ × Lễ × Thời tiết`** — đúng sở trường số 1 của rẽ nhánh cây! Đồng thời ghép 100 cây giúp khắc phục bệnh dễ học tủ (`Overfitting`) của 1 cây đơn lẻ.
* **5. Điểm hạn chế nhẹ:** Vì 100 cây trồng độc lập không trao đổi kinh nghiệm với nhau, nên ở những tình huống khó mà cả rừng cùng đoán hơi lệch về một phía, phép trung bình cộng không tự sửa sâu thêm được.

---

### 🚀 MÔ HÌNH 5: `XGBoost Regressor` (`Extreme Gradient Boosting` — Cơ chế `Boosting` nối tiếp sửa sai)
* **1. Nó LÀ GÌ?**
  * Cũng xây từ hàng trăm Cây quyết định, nhưng nâng cấp lên cơ chế **`Gradient Boosting` (dây chuyền sửa lỗi nối tiếp)** kèm tối ưu toán học bậc hai và lực phanh chống học vẹt (`L1/L2`).
* **2. Hoạt động ra sao?**
  * Thay vì 100 cây chạy độc lập như `Random Forest`, `XGBoost` xếp **`200 – 300` cây nối đuôi nhau**:
    * **Cây 1** đoán thử trước $\rightarrow$ giả sử thực tế `6.000` xe, Cây 1 đoán `5.300` xe $\rightarrow$ còn sai sót **`+700` xe** (gọi là **Phần dư / Residual**).
    * **Cây 2** không học lại `6.000` xe từ đầu mà **chuyên tâm học đúng bảng lỗi `+700` xe** đó để đoán bù phần thiếu (nhân với tốc độ học nhỏ `learning_rate = 0,05` để đi từng bước chắc chắn không bị lố đà).
    * **Cây 3, 4, ..., 200** cứ thế gọt mỏng dần phần sai số còn sót lại cho đến khi khớp cực sát thực tế!
* **3. Tác dụng trong dự án là gì?**
  * Là **mô hình chủ lực vô địch toàn dự án**: đứng số 1 ở cả **Bộ A (`MAE = 223,66` xe $\rightarrow$ dùng cho Web Demo)** lẫn **Bộ B (`MAE = 143,49` $\rightarrow$ tinh chỉnh xuống `138,83` xe, `R² = 98,78%`)**, đồng thời cung cấp biểu đồ **`Feature Importance`** giải thích rõ biến nào đóng góp nhiều nhất.
* **4. Tại sao ĐƯA nó vào bài toán này?**
  * Trên dữ liệu dạng bảng (`Tabular Data`) đã chế biến đặc trưng kỹ lưỡng như đề tài này, `XGBoost` là chuẩn vàng công nghiệp vì vừa bắt được mọi tương tác phi tuyến như `Random Forest`, vừa liên tục **giảm sâu độ lệch tâm (`Bias`)** nhờ cơ chế cây sau sửa lỗi cây trước, lại có cơ chế phạt chống quá khớp (`subsample`, `colsample_bytree`, `reg_lambda`).

---

### 📋 Bảng đối chiếu nhanh 5 Mô hình (Nhớ trong 30 giây!)

| STT | Mô hình | Họ thuật toán | Cơ chế cốt lõi 1 câu | Vai trò trong đề tài |
| :-: | :--- | :--- | :--- | :--- |
| 1 | **`Seasonal Naive`** | Mốc sàn (`Baseline`) | Chép nguyên số xe 24h hôm trước (`lag_24h`). | Vạch xuất phát để đo giá trị thật của AI. |
| 2 | **`Linear Regression`** | Tuyến tính cơ bản | Cộng trừ đường thẳng (`OLS` + `StandardScaler`). | Kiểm chứng giới hạn đường thẳng trên dữ liệu phi tuyến. |
| 3 | **`Ridge Regression`** | Tuyến tính điều chuẩn | Đường thẳng gắn phanh phạt `L2` (`alpha=10`). | Khắc phục đa cộng tuyến, lập chuẩn tuyến tính ổn định. |
| 4 | **`Random Forest`** | Cây song song (`Bagging`) | 100 cây hỏi-đáp độc lập lấy trung bình cộng. | Bứt phá phi tuyến, giảm dao động, làm chuẩn đo `PySpark`. |
| 5 | **`XGBoost`** *(Vô địch)* | Cây nối tiếp (`Boosting`) | 200–300 cây nối đuôi, cây sau chuyên sửa lỗi cây trước. | Mô hình chính xác nhất cho cả Bộ A, Bộ B và giải thích biến. |

---

## 5.3. Tại sao chọn hệ 5 mô hình này mà KHÔNG dùng các mô hình khác (`ARIMA`, `KNN`, `SVR`, `LSTM`)?

Đây là câu hỏi cực kỳ phổ biến khi chấm bảo vệ — hãy nhớ đúng 3 lý do thực tế từ chính dữ liệu của ta:
1. ❌ **Không dùng `ARIMA / SARIMA`:** `ARIMA` đòi hỏi chuỗi thời gian phải **liên tục đều đặn không đứt gãy**, trong khi dữ liệu cao tốc I-94 bị mất điện **thủng lỗ tới `11.987` giờ (`22,81%`)**! Hơn nữa `ARIMA` truyền thống rất yếu khi phải xử lý đồng thời `23` biến ngoại sinh (11 loại thời tiết, lễ, tương tác phi tuyến).
2. ❌ **Không dùng `KNN` hay `SVM (SVR)`:** Cả hai phải tính khoảng cách hình học giữa hàng chục nghìn điểm dữ liệu (chậm rất nhanh khi mở rộng dữ liệu lớn) và khoảng cách hình học hoạt động kém khi trộn lẫn `14` cột công tắc nhị phân `0/1` với các biến số thực.
3. ❌ **Không dùng `Deep Learning (LSTM / GRU)`:**
   * Thứ nhất, `LSTM` cần các chuỗi cửa sổ liên tiếp dài không bị ngắt quãng — dữ liệu khuyết `22,81%` sẽ làm gãy mạch chuỗi đầu vào của `LSTM`.
   * Thứ hai, với bài toán **dữ liệu dạng bảng cỡ ~35.000 dòng** đã có đặc trưng mạnh (`lag_1h`, `lag_24h`, `roll_3h`, `hour_cos`, `is_rush_hour`), nhiều nghiên cứu chuẩn mực khẳng định **Tree Boosting (`XGBoost`) đạt độ chính xác cao tương đương hoặc vượt `Deep Learning`**, chạy nhanh gấp hàng chục lần chỉ trên CPU thường, không cần GPU, và **dễ giải thích (`Feature Importance`)** hơn hẳn "hộp đen" mạng nơ-ron!

---

## 5.4. Tinh chỉnh siêu tham số `XGBoost` (`Cell 3 Note 03`)
* **Siêu tham số là gì?** Là các "nút vặn thiết kế" ta cài đặt *trước khi* máy học (như số lượng cây, độ sâu mỗi cây, tốc độ học).
* **Quy trình tinh chỉnh chuẩn mực (tuyệt đối không chạm tập `Test` 2018):**
  1. Dùng **`TimeSeriesSplit(n_splits=4)`** chia nội bộ tập `Train` (`2012–2017`) thành **4 vòng thi thử mở rộng dần theo chiều thời gian** (luôn học quá khứ $\rightarrow$ thi khúc liền kề sau đó, cấm dùng `K-Fold` xáo trộn!).
  2. Dùng **`RandomizedSearchCV`** tự động thử nghiệm các tổ hợp nút vặn qua 4 vòng thi đó để tìm cấu hình tối ưu **`CFG-41`**:
     * `n_estimators = 200` *(hoặc `300` ở bản chạy `note_03`)*: Số cây nối tiếp sửa lỗi.
     * `max_depth = 8`: Mỗi cây hỏi sâu tối đa 8 tầng — vừa đủ bắt tổ hợp `Giờ × Thứ × Lễ × Thời tiết × Lag` mà không quá sâu gây học tủ.
     * `learning_rate = 0.05`: Bước học nhỏ (`5%`) giúp hội tụ mịn màng, không bị vọt lố.
     * `subsample = 0.8` & `colsample_bytree = 0.8`: Mỗi cây chỉ dùng ngẫu nhiên `80%` số dòng và `80%` số cột $\rightarrow$ chống học vẹt (`Overfitting`).

> **🧠 Tự tư duy trước khi sang Bước 6 (Phần 5):**
> 1. Tại sao ở **Bộ A** (chưa có biến trễ), `Linear Regression` sai tới `631` xe, nhưng `Random Forest` và `XGBoost` dùng đúng cùng 23 cột Bộ A đó lại chỉ sai có `~224` xe?
> 2. Tại sao khi tinh chỉnh siêu tham số `XGBoost`, ta phải dùng `TimeSeriesSplit(4)` bên trong tập `Train` chứ không chạy thử các bộ tham số thẳng lên tập `Test` năm 2018 rồi chọn bộ nào điểm cao nhất?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> 1. Vì `Linear Regression` chỉ cộng trừ theo một đường thẳng duy nhất nên bó tay trước đường cong chữ M và tương tác chéo `Giờ × Thứ`. Ngược lại, `Random Forest` và `XGBoost` đặt câu hỏi rẽ nhánh *"Nếu `hour` thuộc `7–9h` VÀ `is_weekend == 0`..."* nên cắt mảnh gọn gàng từng ô trong bảng Heatmap mà không cần biến trễ!
> 2. Nếu nhìn vào tập `Test` (2018) để chỉnh nút vặn thì tập `Test` biến thành tập ôn bài (**rò rỉ thông tin kiểm định — Test Leakage**), khiến điểm báo cáo cao giả tạo cho riêng năm 2018 nhưng kém tin cậy trên năm 2019! Dùng `TimeSeriesSplit(4)` trong `Train` giữ cho tập `Test` 2018 hoàn toàn "sạch" như đề thi thật.
> </details>

---

# PHẦN 6: ĐÁNH GIÁ MÔ HÌNH — HIỂU 4 THÔNG SỐ, ĐỌC KẾT QUẢ & PHÂN TÍCH LỖI (`Cell 1, 2, 4, 5, 6, 7 Note 03`)

## 6.1. Giải mã 4 Thông số đánh giá: Ý nghĩa là gì — Mục đích đánh giá gì — Tại sao phải đánh giá như thế?

Khi cho mô hình dự đoán ra $\hat{y}_i$ trên `6.480` giờ năm 2018 và so với số xe thật $y_i$, ta **KHÔNG dùng 1 chỉ số duy nhất** mà bắt buộc đánh giá đồng thời bằng **4 thông số bổ trợ lẫn nhau**:

| Thông số | Công thức & Bản chất | Ý nghĩa con số (Ví dụ thực tế của `XGBoost`) | Mục đích đánh giá điều gì? | Tại sao PHẢI có thông số này? |
| :--- | :--- | :--- | :--- | :--- |
| **1. `MAE`** *(Sai số tuyệt đối trung bình — đơn vị: `xe/giờ`)* | $\frac{1}{n}\sum \|y_i - \hat{y}_i\|$ — Cộng hết độ lệch (bỏ dấu âm) rồi chia trung bình. | `MAE = 138,83` $\Rightarrow$ Trung bình mỗi giờ mô hình chỉ đoán lệch khoảng **`139` chiếc xe** (trên con đường rộng 5.000–6.000 xe!). *Càng nhỏ càng giỏi.* | Đo **mức sai lệch trung bình trực quan nhất** theo đúng đơn vị chiếc xe/giờ. | Giúp người quản lý giao thông hiểu ngay độ chính xác ngoài đời thực, không bị méo quá mức bởi 1–2 sự cố tai nạn đột xuất. |
| **2. `RMSE`** *(Căn sai số bình phương trung bình — đơn vị: `xe/giờ`)* | $\sqrt{\frac{1}{n}\sum (y_i - \hat{y}_i)^2}$ — **Bình phương** độ lệch trước rồi mới lấy trung bình và khai căn. | `RMSE = 217,64` (so với `Baseline` lên tới `1.032,94`!). *Càng nhỏ càng giỏi.* | **Phạt cực nặng các cú đoán sai lớn** (vì sai `1.000` xe bình phương lên thành `1.000.000`, gấp 10.000 lần sai `10` xe!). | Nếu chỉ nhìn `MAE`, một mô hình đoán đúng 95% giờ thường nhưng thỉnh thoảng "đoán hố" lệch 3.000 xe lúc kẹt xe vẫn có `MAE` đẹp! `RMSE` giúp **bắt quả tang rủi ro đoán sai nghiêm trọng**. |
| **3. `MAPE`** *(Sai số phần trăm tuyệt đối trung bình — đơn vị: `%`, lọc $y_i > 100$)* | $\frac{100\%}{n}\sum \frac{\|y_i - \hat{y}_i\|}{y_i}$ *(chỉ tính trên các giờ $y_i > 100$)*. | `MAPE = 5,60%` $\Rightarrow$ Trung bình độ lệch chỉ bằng **`5,6%`** quy mô dòng xe thực tế! *Càng nhỏ càng giỏi.* | Đo **sai số tương đối theo tỷ lệ phần trăm** (không phụ thuộc đường nhỏ hay đường lớn). | **Tại sao PHẢI lọc `y_true > 100`?** Lúc 2–3h sáng đường vắng chỉ có `5` xe, nếu mô hình đoán `25` xe (chỉ lệch `20` xe — quá nhỏ!), nhưng đem chia `20 / 5 = 400%` sẽ làm nổ tung `MAPE` sai bản chất! Lọc `y > 100` giữ phép chia trung thực. |
| **4. `R²`** *(Hệ số xác định — thang tối đa `1,0` hay `100%`)* | $1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$ — So sai số của mô hình với sai số khi cứ đoán đại bằng số trung bình $\bar{y}$. | `R² = 0,9878` $\Rightarrow$ Mô hình nắm bắt và giải thích được **`98,78%`** quy luật lên xuống của giao thông! *Càng sát `1,0` càng giỏi.* | Đo **mức độ ăn khớp tổng thể** của mô hình trên thang chuẩn hóa dễ so sánh ngang với các nghiên cứu khác. | `MAE = 139` xe là tốt hay xấu còn tùy đường có 200 xe hay 7.000 xe; còn nhìn `R² = 0,9878` ai cũng biết ngay mô hình giải thích gần trọn vẹn quy luật! |

> **🧠 Tự tư duy trước khi đi tiếp (Mục 6.1):**
> Giả sử Mô hình X có `MAE = 140`, `RMSE = 215`; còn Mô hình Y có `MAE = 138`, `RMSE = 650`. Nhìn hai cặp số này bạn suy ra Mô hình Y đang mắc vấn đề gì và bạn nên chọn mô hình nào?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Khoảng cách giữa `RMSE (650)` và `MAE (138)` của Mô hình Y quá lớn chứng tỏ **Mô hình Y thường xuyên gặp những pha đoán trật lất cực kỳ nặng** (lệch hàng nghìn xe ở một số khung giờ nhạy cảm), còn Mô hình X ổn định và an toàn hơn hẳn (`RMSE = 215` sát `MAE = 140`). Trong vận hành thực tế nên chọn **Mô hình X** — đó chính là lý do ta phải xem cả `MAE` lẫn `RMSE`!
> </details>

---

## 6.2. Đọc Bảng Kết Quả Tổng Hợp (`Test 2018` — `6.480` giờ)

| Mô hình | Bộ A (`23` biến — Lịch + Thời tiết) | Bộ B (`26` biến — Thêm `lag_1h, lag_24h, roll_3h`) |
| :--- | :--- | :--- |
| **0. `Seasonal Naive Baseline`** | *(Chỉ dùng `lag_24h`)* | `MAE = 568,37` \| `RMSE = 1.032,94` \| `MAPE = 25,08%` \| `R² = 0,7251` |
| **1. `Linear Regression`** | `MAE = 631,51` \| `RMSE = 858,01` \| `R² = 0,8103` | `MAE = 353,76` \| `RMSE = 475,66` \| `MAPE = 21,18%` \| `R² = 0,9417` |
| **2. `Ridge Regression`** | `MAE = 631,54` \| `RMSE = 858,02` \| `R² = 0,8103` | `MAE = 353,61` \| `RMSE = 475,92` \| `MAPE = 21,17%` \| `R² = 0,9416` |
| **3. `Random Forest`** | `MAE = 229,66` \| `RMSE = 381,66` \| `R² = 0,9625` | `MAE = 143,95` *(Báo cáo: `213,64`)* \| `R² = 0,9871` *(Báo cáo: `0,9760`)* |
| **4. `XGBoost` (Mặc định)** | **`MAE = 223,66`** \| `RMSE = 371,72` \| **`R² = 0,9644`** | `MAE = 143,49` \| `RMSE = 221,75` \| `MAPE = 5,84%` \| `R² = 0,9873` |
| **5. `XGBoost` (Tinh chỉnh `CFG-41`)** | — | **`MAE = 138,83`** \| **`RMSE = 217,64`** \| **`MAPE = 5,60%`** \| **`R² = 0,9878`** |

*(Ghi chú đồng bộ số liệu: Bản chạy 200 cây `CFG-41` trong Báo cáo/Slide đạt `MAE = 138,83; RMSE = 217,64; MAPE = 5,60%; R² = 0,9878`; bản chạy 300 cây trong `note_03.ipynb` đạt `MAE = 138,88; RMSE = 217,05; MAPE = 5,61%; R² = 0,9879` — gần như đồng nhất tuyệt đối.)*

### 3 kết luận vàng rút ra từ Bảng kết quả (Trả lời thẳng `RQ1` & `RQ2`):
1. **Trả lời `RQ1` (Giá trị của 3 biến trễ — Bộ A $\rightarrow$ Bộ B):** Bổ sung `lag_1h, lag_24h, roll_3h` giúp **giảm `36% – 44%` sai số `MAE`** đồng loạt trên mọi mô hình (`Linear/Ridge`: `631 → 353`; `XGBoost`: `223,66 → 138,83`).
2. **Trả lời `RQ2` (Cây phi tuyến thắng tuyệt đối Đường thẳng):** Ở Bộ A, mô hình cây giảm sai số gần **3 lần** so với tuyến tính (`~224` vs `~631`). Ở Bộ B, **`XGBoost (CFG-41)` vô địch tuyệt đối** trên mọi thước đo — **giảm `75,6%` sai số `MAE`** so với `Baseline` (`568,37 → 138,83`).
3. **Giá trị ứng dụng kép:** Dù không có biến trễ, `XGBoost` trên Bộ A vẫn đạt `R² = 96,44%` (`MAE = 223,66`) — đủ chính xác để vận hành ứng dụng **Web Demo dự báo dài hạn**!

---

## 6.3. Đọc hiểu 3 Biểu đồ Đánh giá & Phân tích lỗi chuyên sâu (`Cell 4, 5, 6 Note 03`)

Một dự án chuẩn khoa học không dừng lại ở bảng điểm trung bình, mà phải soi sâu bằng 3 góc nhìn: **(1) Dự báo theo thời gian thực có ôm sát không? (2) Mô hình dựa vào biến nào? (3) Mô hình hay sai ở đâu và tại sao?**

### 📈 HÌNH 4.1 (`Cell 4`): Đồ thị Dự báo 7 ngày liên tiếp đầu năm `2018` (`01/01 → 08/01/2018`)
![Dự báo 7 ngày liên tiếp năm 2018](figures/note03_forecast_7_days.png)
* **Cách đọc & ý nghĩa:**
  * Đường **đen liền nét** là số xe thực tế; đường **đỏ đứt nét** là `XGBoost (Tuned)`; đường **xanh/nét mờ** là `Seasonal Naive Baseline`.
  * **Chỗ ăn điểm nhất:** Ngày `01/01/2018` là Tết Dương lịch nên đường đen thấp hẳn xuống. Sang ngày `02/01` (người dân đi làm lại), `Baseline` bị **lệch pha thảm hại** vì lấy nhầm số vắng xe của ngày Tết `01/01` đắp sang! Sang Thứ Bảy `06/01`, `Baseline` lại lệch pha tiếp vì bê nhầm cảnh kẹt xe Thứ Sáu sang! Trong khi đó, đường **`XGBoost`** nhờ hiểu rõ cờ `is_holiday` và `is_weekend` nên **chuyển pha lập tức, ôm khít từng đỉnh cao điểm và từng đáy đêm**!

---

### 🔍 HÌNH 4.2 (`Cell 5`): Top 15 Đặc trưng quan trọng nhất (`Feature Importance` theo `Gain`)
![Top 15 đặc trưng quan trọng nhất của XGBoost](figures/hinh_4_2_feature_importance.png)
* **Cách đọc & ý nghĩa:**
  * Mở "hộp đen" của `XGBoost` để xem mỗi cột đặc trưng đóng góp bao nhiêu `%` sức mạnh giảm sai số (`Gain`) trên toàn bộ hàng trăm cây quyết định.
  * **Áp đảo tuyệt đối ở Top đầu:** **`hour_cos`** (chu kỳ Ngày–Đêm) và **`lag_1h`** (quán tính 1 giờ sát trước) chiếm tỷ trọng lớn nhất — khẳng định trực tiếp phát hiện của Hình EDA 2 và Hình EDA 5!
  * **Nhóm bổ trợ quan trọng ngay sau đó:** `hour`, `lag_24h`, `is_rush_hour`, `hour_sin`, `roll_3h`, `is_weekend`, `day_of_week`, `is_holiday` (tạo khung lịch giao thông) và các biến thời tiết khắc nghiệt (`wm_Snow`, `wm_Haze`, `wm_Mist`, `temp_c`).

---

### 🩺 HÌNH 4.3 (`Cell 6`): Phân tích Sai số Chuyên sâu 4 Chiều (Tìm đúng giới hạn của mô hình)
![Phân tích sai số theo giờ và thời tiết](figures/note03_error_analysis_hour_weather.png)
* **Chiều 1 — Theo 24 giờ trong ngày (Hình trái):**
  * Khung đêm **`01:00 – 04:00` sáng:** Lưu lượng thấp và đều đặn nên mô hình đoán cực chuẩn (`MAE < 50` xe/giờ).
  * Khung cao điểm (`07:00`, `16:00`) sai số tăng nhẹ theo quy mô xe, và **đỉnh sai số rơi vào `22:00` đêm** (`MAE ≈ 238`, `RMSE ≈ 330–357` xe) — do `22h` đêm hay xuất hiện dòng xe tan sự kiện thể thao/hòa nhạc bất chợt hoặc đóng làn sửa đường ban đêm!
* **Chiều 2 — Theo thời tiết (Hình phải):**
  * Thời tiết cực đoan như **Tuyết (`Snow`)** hoặc **Khói mù (`Smoke`)** có sai số lớn hơn trời quang vì băng tuyết làm dòng xe giảm tốc hoặc ùn ứ đột ngột.
* **Chiều 3 — Ngày lễ vs Ngày thường:**
  * Ngày lễ (`164` giờ Test, `MAE = 151,05` xe) có sai số cao hơn một chút so với ngày thường (`6.316` giờ Test, `MAE = 138,56` xe) vì số mẫu ngày lễ ít và mỗi ngày lễ có lịch đi chơi hơi khác nhau.
* **Chiều 4 — Top 5 mốc giờ sai số cực đại:**
  * Rơi vào các **sự cố đột xuất ngoài phạm vi dữ liệu đầu vào** — tiêu biểu như trưa `21/05/2018 13:00` lượng xe thực tế đột ngột tụt xuống `1.996` xe trong khi thông thường giờ đó là `4.650` xe (do tai nạn hoặc đóng làn thi công mà bộ dữ liệu chỉ có lịch + thời tiết, không có camera/cảnh báo tai nạn!).

> **🧠 Tự tư duy trước khi sang Bước 7 (Phần 6):**
> Nếu giáo viên hỏi: *"Tại sao mô hình của em đạt `R² = 98,78%` rất cao rồi nhưng vào lúc `22:00` đêm hoặc trưa `21/05/2018` vẫn bị đoán lệch tới hơn 2.000 xe? Có phải mô hình em bị lỗi không?"* — Bạn sẽ trả lời thế nào?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> **Không phải mô hình bị lỗi**, mà đó là **giới hạn tự nhiên của tập đặc trưng đầu vào**! Dữ liệu UCI 492 chỉ cung cấp Lịch biểu, Thời tiết và Lịch sử lưu lượng — **không có** thông tin về tai nạn đột xuất, đóng làn bảo trì hay lịch hòa nhạc/trận đấu thể thao kết thúc lúc 22h đêm. Việc tự mình phát hiện ra 4 chiều sai số này còn gợi mở hướng phát triển thực tế: tích hợp thêm dữ liệu sự cố giao thông (như Waze/Google Maps) và lịch sự kiện địa phương!
> </details>

---

## 6.4. Đóng gói mô hình & Ngưỡng cảnh báo (`Cell 7 Note 03`)
* Cuối `Note 03`, nhóm đóng gói 2 mô hình ra file nhị phân `.joblib` để dùng lại ngay mà không phải huấn luyện lại:
  1. **`best_model_xgboost.joblib`** (Bộ B `26` biến — phục vụ trạm vận hành trực tuyến).
  2. **`demo_model_xgb_A.joblib`** (Bộ A `23` biến — dự báo dài hạn không cần biến trễ).
* Kèm 2 **ngưỡng cảnh báo tính hoàn toàn từ tập `y_train`** (không chạm `y_test`):
  * 🟢 **`< 3.356` xe/giờ (`< P50` — dưới trung vị):** Thông thoáng.
  * 🟡 **`3.356 – 5.483` xe/giờ (`P50 → P85`):** Đông đúc.
  * 🔴 **`>= 5.484` xe/giờ (`>= P85` — Top 15% giờ căng thẳng nhất lịch sử):** Nguy cơ ùn tắc cao.

---

# PHẦN 7 (MỞ RỘNG): THỰC NGHIỆM DỮ LIỆU LỚN (`PySpark MLlib` vs `pandas/scikit-learn` — `Note 04`)

## 7.1. Mục đích & Cách thiết kế thực nghiệm
* File sạch của 1 trạm đo chỉ có `34.833` dòng (`~0,5 MB`), nằm gọn trong RAM laptop. Để kiểm chứng bài toán mở rộng lên hàng chục trạm cảm biến thành phố, `Note 04` nhân bản dữ liệu lên **4 mức quy mô: `x1` (`35K` dòng), `x10` (`348K`), `x30` (`1,04M`), `x60` (`2,09M` dòng — `58,56 MB`)** có cộng nhiễu nhỏ hợp lý.
* Cả hai hệ thống **`pandas/scikit-learn`** (đơn máy) và **`PySpark MLlib` (`local[*]`)** (phân tán 12 luồng CPU) đều chạy cùng bài toán chuẩn: **`RandomForest` 50 cây, sâu 10, lặp 3 lần** và đo **Thời gian chạy + Đỉnh RAM**.

## 7.2. Đọc Hình Benchmark & Bài học cốt lõi của môn Big Data
![Kết quả Benchmark PySpark vs pandas/scikit-learn](figures/fig_res_benchmark.png)

1. **Ở quy mô nhỏ đến `2,09M` dòng (`58,56 MB`) trên 1 máy đơn:** `pandas/scikit-learn` nhanh hơn (`0,56s → 76,26s`) so với `PySpark` (`16,23s → 106,54s`) vì `PySpark` chịu **chi phí thủ tục khởi động/điều phối (`Overhead` ~15s)** của `JVM`, lập đồ thị `DAG` và chia phân vùng.
2. **Nhưng về khả năng mở rộng (`Scalability`):** Khi dữ liệu tăng **60 lần**, thời gian của `pandas/sklearn` phình gấp **`135,5 lần`**, còn `PySpark` chỉ tăng **`6,6 lần`** (thu hẹp khoảng cách từ chậm hơn **`28,83 lần`** xuống còn **`1,40 lần`**)!
3. **Nguyên tắc chọn công nghệ thực tế:** Dữ liệu nhỏ nằm gọn RAM 1 máy $\rightarrow$ dùng **`pandas/sklearn/XGBoost`** cho nhanh, gọn; dữ liệu hàng trăm GB – hàng TB vượt RAM 1 máy (khiến `pandas` sập `OutOfMemory`) $\rightarrow$ bắt buộc dùng **`PySpark`** để chia tải trên cụm nhiều máy chủ!

> **🧠 Tự tư duy trước khi đi tiếp (Phần 7):**
> Nhìn hình thấy `PySpark` chạy chậm hơn `pandas/sklearn` ở cả 4 mốc (`x1` đến `x60`), vậy tại sao trong thực tế các tập đoàn công nghệ vẫn phải dùng `PySpark`?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Vì thí nghiệm chạy trên **1 chiếc laptop đơn** với tối đa `58,56 MB` (vừa vặn trong RAM 8 GB). Khi dữ liệu mở rộng lên hàng trăm triệu dòng / hàng trăm GB vượt quá RAM của 1 máy tính, `pandas/sklearn` sẽ **tràn bộ nhớ và sập hoàn toàn**, còn `PySpark` có độ dốc tăng thời gian rất phẳng (`chỉ tăng 6,6 lần khi dữ liệu tăng 60 lần`), hỗ trợ tràn ổ cứng (`Disk Spill`) và chạy song song trên cả cụm nhiều máy chủ!
> </details>

---

# PHẦN 8 (MỞ RỘNG): ỨNG DỤNG WEB DEMO DỰ BÁO TRỰC TIẾP (`demo/app.py`)

* **Tại sao Web Demo dùng mô hình Bộ A (`10` biến cốt lõi — `models/demo_model.joblib`, `MAE = 225,63`, `R² = 96,38%`) thay vì Bộ B?**
  * Vì khi người dân hoặc cán bộ giao thông muốn tra cứu trước: *"8h sáng Thứ Ba tuần sau trời 15°C có tắc không?"*, họ **chưa thể biết số xe lúc 7h sáng tuần sau (`lag_1h`)**!
* **Thiết kế giao diện thông minh trên `Gradio` ([demo/app.py](file:///d:/big%20data/btl_nhóm_3/demo/app.py)):**
  * Người dùng chỉ cần nhập **6 thông số đời thường**: Giờ (`0–23`), Thứ (`T2–CN`), Tháng (`1–12`), Ngày lễ (`Có/Không`), Nhiệt độ (`°C`), Độ phủ mây (`%`).
  * Bên dưới hậu trường, code tự tính thêm **4 đặc trưng phái sinh** (`is_weekend`, `is_rush_hour`, `hour_sin`, `hour_cos`) cho đủ `10` biến, gọi `XGBoost` dự báo trong `0,01` giây và đổi số xe sang 3 mức cảnh báo `P50 / P85`:
    1. *8h sáng Thứ Ba thường, 15°C, mây 40%* $\rightarrow$ **`5.887` xe/giờ** (🔴 **Nguy cơ ùn tắc**).
    2. *3h sáng Thứ Ba thường, 10°C, mây 20%* $\rightarrow$ **`345` xe/giờ** (🟢 **Thông thoáng**).
    3. *15h chiều Chủ Nhật, 18°C, mây 30%* $\rightarrow$ **`4.319` xe/giờ** (🟡 **Đông đúc**).
    4. *8h sáng Thứ Ba **Ngày lễ**, 15°C, mây 40%* $\rightarrow$ **`4.450` xe/giờ** (🟡 **Đông đúc** — giảm hơn `1.400` xe so với ngày thường!).

> **🧠 Tự tư duy cuối bài (Phần 8):**
> Ở kịch bản 1 và kịch bản 4 trên App Demo, cùng là **8h sáng Thứ Ba, 15°C, mây 40%**, chỉ bấm tích thêm ô **Ngày lễ** mà số xe dự báo tự động giảm hơn `1.400` xe (`5.887 → 4.450`). Bên dưới hậu trường, có **2 biến đặc trưng nào** đã tự động đổi giá trị khi ta tích ô Ngày lễ?
>
> <details>
> <summary>👉 Bấm để xem gợi ý đáp án</summary>
>
> Có **2 biến** cùng đổi giá trị ngay lập tức:
> 1. **`is_holiday`** đổi từ `0` $\rightarrow$ **`1`**.
> 2. **`is_rush_hour`** (giờ cao điểm ngày đi làm) tự động tắt từ `1` $\rightarrow$ **`0`** (vì ngày lễ người dân không đi làm giờ hành chính)! Nhờ đó `XGBoost` giảm dự báo cực chuẩn khớp với quy luật thực tế!
> </details>
