# Mental Health Depression Prediction

**Kaggle Playground Series - Season 4, Episode 11**

Dự án này tập trung vào việc xây dựng mô hình Machine Learning để dự đoán chứng trầm cảm (Depression) dựa trên bộ dữ liệu **Mental Health in Tech Survey**.

## Nhóm Thực Hiện: SonicT2All
- 23122009 - Bàng Mỹ Linh
- 23122015 - Nguyễn Gia Bảo
- 23122018 - Lại Nguyễn Hồng Thanh
- 23122019 - Phan Huỳnh Châu Thịnh
- 23120080 - Nguyễn Ngọc Như Quỳnh

## Cấu Trúc Thư Mục
- `data/`: Chứa các dữ liệu raw và processed, bao gồm cả file `Submission.csv`.
- `notebooks/`: Chứa các Jupyter Notebook của dự án.
  - `01-eda.ipynb`: Phân Tích Khám Phá Dữ Liệu (EDA) toàn diện trên bộ dữ liệu (Phân tích missing values, features số, features phân loại, feature importance).
  - `02-preprocessing-feature-engineering.ipynb`: Tiền xử lý dữ liệu và tạo đặc trưng (Data Cleaning, Handling Missing Values, Encoding, Feature Engineering).
  - `03-modeling.ipynb`: Huấn luyện các mô hình Machine Learning, bao gồm CatBoost, XGBoost, LightGBM và AutoGluon. Tối ưu hóa siêu tham số bằng Optuna và xử lý mất cân bằng dữ liệu (SMOTE).

## Cài Đặt Môi Trường
Để chạy các notebook trong dự án này, vui lòng cài đặt các thư viện yêu cầu thông qua `requirements.txt`:
```bash
pip install -r requirements.txt
```

## Kết Quả Đạt Được
- **Phase 1: EDA**: Tìm ra các tương quan quan trọng giữa các nhóm độ tuổi, áp lực học tập/công việc và mức độ trầm cảm.
- **Phase 2: Preprocessing**: Làm sạch và kỹ thuật đặc trưng tốt, xử lý hiệu quả các dữ liệu khuyết thiếu không ngẫu nhiên (MNAR).
- **Phase 3: Modeling**: Các mô hình Gradient Boosting kết hợp với ngưỡng tối ưu (Threshold Optimization) và xử lý mất cân bằng lớp giúp cải thiện độ chính xác phân loại bệnh trầm cảm.
