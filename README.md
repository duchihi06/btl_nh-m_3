# DỰ BÁO LƯU LƯỢNG GIAO THÔNG THEO GIỜ
### Bài tập lớn – Phân tích dữ liệu lớn | Nhóm 3

## 1. Giới thiệu dự án

Dự án xây dựng mô hình dự báo lưu lượng giao thông theo giờ dựa trên dữ liệu lịch sử và điều kiện thời tiết.

Mục tiêu chính:
- Phân tích và khám phá dữ liệu giao thông.
- Tiền xử lý dữ liệu và xây dựng các đặc trưng phục vụ dự báo.
- Thử nghiệm, đánh giá và lựa chọn mô hình học máy phù hợp.
- Xây dựng ứng dụng Demo cho phép người dùng nhập thông tin và nhận kết quả dự báo.
- Thực hiện Benchmark giữa Pandas/Scikit-learn và PySpark MLlib nhằm đánh giá hiệu năng khi quy mô dữ liệu tăng.

## 2. Dữ liệu sử dụng

Dự án sử dụng bộ dữ liệu **Metro Interstate Traffic Volume**, chứa thông tin về lưu lượng giao thông và các yếu tố liên quan.

Các nhóm thông tin chính:
- Thời gian: ngày, giờ, tháng và thứ trong tuần.
- Thời tiết: nhiệt độ, độ phủ mây và các thông tin khí tượng.
- Lưu lượng giao thông: số lượng phương tiện theo giờ.
- Các đặc trưng được xây dựng thêm trong quá trình tiền xử lý và phân tích.

Dữ liệu sau khi làm sạch được sử dụng cho quá trình phân tích, xây dựng mô hình và thực nghiệm.

## 3. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| Python | Ngôn ngữ lập trình chính |
| Pandas, NumPy | Đọc, xử lý và phân tích dữ liệu |
| Matplotlib, Seaborn | Trực quan hóa dữ liệu |
| Scikit-learn | Xây dựng, đánh giá và tinh chỉnh mô hình |
| XGBoost | Xây dựng mô hình dự báo |
| Joblib | Lưu và nạp mô hình đã huấn luyện |
| Apache Spark / PySpark MLlib | Thực nghiệm xử lý dữ liệu lớn |
| Gradio | Xây dựng giao diện Demo |
| Jupyter Notebook | Thực hiện phân tích và thực nghiệm |

## 4. Phương pháp thực hiện

### 4.1. Khám phá và tiền xử lý dữ liệu

- Khảo sát cấu trúc và đặc điểm dữ liệu.
- Kiểm tra dữ liệu thiếu, dữ liệu trùng lặp và các giá trị bất thường.
- Làm sạch dữ liệu.
- Phân tích mối quan hệ giữa các đặc trưng và lưu lượng giao thông.
- Xây dựng các đặc trưng thời gian và thời tiết phục vụ dự báo.

### 4.2. Xây dựng mô hình dự báo

Nhóm thử nghiệm và đánh giá các phương pháp:
- Seasonal Naive.
- Linear Regression.
- Ridge Regression.
- Random Forest.
- XGBoost.

Quá trình đánh giá sử dụng các chỉ số như MAE, RMSE, MAPE và R². Việc chia dữ liệu được thực hiện theo thứ tự thời gian nhằm hạn chế rò rỉ dữ liệu.

Nhóm lựa chọn XGBoost trên Bộ đặc trưng A (Lịch + Thời tiết) để tích hợp vào ứng dụng Demo.

### 4.3. Thực nghiệm dữ liệu lớn (Benchmark)

Nhóm so sánh hai nền tảng:
- Pandas kết hợp Scikit-learn.
- PySpark MLlib.

Thí nghiệm sử dụng Random Forest Regressor với các cấu hình chính được cố định:
- 50 cây quyết định.
- Độ sâu tối đa bằng 10.
- Seed bằng 42.
- Cùng dữ liệu đầu vào và 9 đặc trưng.

Bốn quy mô dữ liệu được sử dụng:

| Quy mô | Số lượng bản ghi |
|---|---:|
| x1 | 34.833 |
| x10 | 348.330 |
| x30 | 1.044.990 |
| x60 | 2.089.980 |

Các chỉ số được đo:
- Load: thời gian đọc dữ liệu.
- Prep: thời gian tiền xử lý.
- Train: thời gian huấn luyện.
- Total: tổng thời gian.
- RAM Peak: mức sử dụng RAM đỉnh.

Mỗi cấu hình được thực hiện 3 lần để tổng hợp kết quả. Dữ liệu nhân bản chỉ phục vụ đánh giá hiệu năng và tài nguyên, không sử dụng để đánh giá độ chính xác dự báo.

### 4.4. Xây dựng ứng dụng Demo

Ứng dụng được xây dựng bằng Gradio, sử dụng mô hình XGBoost đã huấn luyện và lưu bằng Joblib.

Người dùng nhập 6 thông tin:
1. Giờ trong ngày.
2. Thứ trong tuần.
3. Tháng trong năm.
4. Ngày lễ.
5. Nhiệt độ ngoài trời.
6. Độ phủ mây.

Ứng dụng trả về:
- Lưu lượng giao thông dự báo (xe/giờ).
- Cảnh báo mức độ giao thông.

Các mức cảnh báo được xác định theo ngưỡng phân vị:
- Thông thoáng: lưu lượng nhỏ hơn P50.
- Đông đúc: từ P50 đến dưới P85.
- Nguy cơ ùn tắc: lớn hơn hoặc bằng P85.

## 5. Cấu trúc thư mục dự án

```text
btl_nh-m_3/
│
├── code/
│   ├── note_01.ipynb
│   ├── note_02.ipynb
│   ├── note_03.ipynb
│   └── note_04.ipynb
│
├── data/
│   ├── raw/
│   │   └── metro_interstate_traffic_volume.csv
│   └── processed/
│       └── clean_data.parquet
│
├── demo/
│   └── app.py
│
├── figures/
│   ├── Các biểu đồ phân tích dữ liệu
│   ├── Các biểu đồ đánh giá mô hình
│   └── Các hình minh họa kết quả dự báo
│
├── models/
│   ├── best_model_xgboost.joblib
│   ├── demo_model.joblib
│   ├── demo_model_xgb_A.joblib
│   └── xgb_best.joblib
│
├── results/
│   ├── benchmark_environment.csv
│   ├── benchmark_raw_runs.csv
│   ├── benchmark.csv
│   ├── demo_scenarios_log.csv
│   ├── demo_scenarios_log.txt
│   ├── note03_evaluation_metrics.csv
│   └── table_4_2_xgboost_tuning.csv
│
├── .gitignore
└── README.md
```

*Lưu ý: Danh sách trên mô tả các file chính của dự án; một số file kết quả và hình ảnh có thể được bổ sung trong quá trình phát triển.*

## 6. Cài đặt môi trường

### 6.1. Yêu cầu

- Python đã được cài đặt.
- Git.
- Visual Studio Code hoặc IDE tương đương.
- Java và PySpark nếu muốn chạy phần Benchmark bằng Spark.

### 6.2. Clone dự án

```bash
git clone <URL_REPOSITORY>
cd btl_nh-m_3
```

Thay `<URL_REPOSITORY>` bằng địa chỉ GitHub của dự án.

### 6.3. Tạo môi trường ảo

Trên Windows:

```powershell
python -m venv .venv
```

Kích hoạt môi trường:

```powershell
.venv\Scripts\activate
```

### 6.4. Cài đặt thư viện cho Demo

```powershell
python -m pip install --upgrade pip
python -m pip install gradio joblib numpy pandas xgboost
```

Nếu muốn chạy các Notebook phân tích và Benchmark, cài thêm:

```powershell
python -m pip install jupyter ipykernel matplotlib seaborn scikit-learn pyspark
```

Đối với PySpark, cần cài đặt và cấu hình Java phù hợp với phiên bản Spark đang sử dụng.

## 7. Hướng dẫn chạy ứng dụng Demo

### Bước 1. Kiểm tra mô hình

Đảm bảo file mô hình sau tồn tại:

```text
models/demo_model.joblib
```

Ứng dụng hiện tại sử dụng file này để nạp mô hình đã huấn luyện.

### Bước 2. Chạy ứng dụng

Tại thư mục gốc dự án, mở Terminal và chạy:

```powershell
python demo/app.py
```

### Bước 3. Truy cập giao diện

Sau khi khởi chạy thành công, Gradio sẽ hiển thị địa chỉ ứng dụng trong Terminal.

Mở địa chỉ Local URL được cung cấp, thường có dạng:

```text
http://127.0.0.1:7860
```

### Bước 4. Thực hiện dự báo

- Nhập các thông tin thời gian và thời tiết.
- Nhấn Submit.
- Quan sát lưu lượng giao thông dự báo.
- Xem cảnh báo mức độ giao thông.

Ứng dụng cũng có sẵn các kịch bản mẫu để người dùng thử nghiệm nhanh.

## 8. Kết quả thực nghiệm

Dự án tạo ra các kết quả chính:
- Các biểu đồ khám phá và phân tích dữ liệu.
- Kết quả đánh giá và so sánh các mô hình dự báo.
- Mô hình XGBoost được lưu để sử dụng trong ứng dụng Demo.
- Bảng và biểu đồ Benchmark giữa Pandas/Scikit-learn và PySpark MLlib.
- Kết quả kiểm thử các kịch bản dự báo trong ứng dụng Gradio.

Các file kết quả được lưu trong thư mục `results/`, còn biểu đồ được lưu trong thư mục `figures/`.

## 9. Thành viên thực hiện

**Nhóm 3 – Đề tài: Dự báo lưu lượng giao thông theo giờ**

Danh sách thành viên và nhiệm vụ được cập nhật theo phân công chính thức của nhóm.

---

## 10. Kết luận

Dự án kết hợp các kỹ thuật phân tích dữ liệu, học máy và xử lý dữ liệu lớn để xây dựng mô hình dự báo lưu lượng giao thông theo giờ.

Thông qua việc thử nghiệm nhiều thuật toán, xây dựng ứng dụng Demo và Benchmark giữa hai nền tảng xử lý, nhóm đánh giá được khả năng ứng dụng mô hình dự báo cũng như sự khác biệt về hiệu năng giữa các công cụ trong những quy mô dữ liệu khác nhau.