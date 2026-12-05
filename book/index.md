# Tiền xử lý dữ liệu

**Môn học:** Khai thác dữ liệu và ứng dụng
**Họ và tên:** Nguyễn Thanh Trúc 
**MSSV:** 24127137

Báo cáo thực hành khai phá dữ liệu trên 2 bộ dữ liệu:

**Dữ liệu dạng bảng:** [Giao dịch gian lận](https://www.kaggle.com/datasets/ranjitmandal/fraud-detection-dataset-csv) 

**Dữ liệu dạng văn bản:** [bộ đánh giá phim IMDb](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews).

- [Thu thập dữ liệu từ Kaggle](00_data_collecting.ipynb)
- [Khám phá dữ liệu bảng](01_EDA_tabular.ipynb)
- [Tiền xử lý dữ liệu bảng](02_preprocessing_tabular.ipynb)
- [Tiền xử lý và biểu diễn văn bản](03_text_preprocessing.ipynb)

## Pipeline EDA cho dữ liệu bảng

1. **Xác định cấu trúc và vai trò của các cột.** Đọc CSV giao dịch gốc, kiểm tra kích thước và kiểu dữ liệu. Xác định nhãn `Fraudulent`, hai mã định danh và các đặc trưng số, phân loại.
2. **Kiểm tra chất lượng dữ liệu và phân bố nhãn.** Đếm dòng trùng hoàn toàn, mã giao dịch lặp và giá trị thiếu theo cột. Đo tỷ lệ gian lận để chọn thước đo phù hợp với lớp hiếm.
3. **Khám phá phân phối và ngoại lai.** Dùng thống kê mô tả, histogram và boxplot để xem độ lệch, độ phân tán và các điểm cực trị. Kiểm định tính chuẩn của từng đặc trưng số trên các giá trị hợp lệ.
4. **Phân tích tương quan.** Dùng Pearson và Spearman trong từng lớp để kiểm tra mức liên hệ tuyến tính và đơn điệu giữa các đặc trưng số.
5. **Khảo sát cơ chế thiếu.** Trực quan hóa dữ liệu thiếu, so sánh tỷ lệ thiếu theo nhóm và dùng Chi-square để kiểm tra liên hệ giữa chỉ báo thiếu và nhãn. Kiểm định Little’s MCAR được áp dụng cho năm cột số.
6. **Chuyển kết quả EDA thành quyết định tiền xử lý.** Đối chiếu các dòng cùng mã giao dịch, thử trung vị cho số tiền lệch phải, biểu diễn giờ theo chu kỳ và đánh giá cách điền khuyết, gắn cờ ngoại lai trên dữ liệu thực nghiệm. [Notebook tiền xử lý dữ liệu bảng](02_preprocessing_tabular.ipynb)

Trên 51.000 dòng gốc, giao dịch gian lận chiếm **4,92%**. `Transaction_Amount` lệch phải mạnh, với skewness khoảng **8,45**. Chỉ báo thiếu của `Device_Used` có liên hệ với nhãn sau hiệu chỉnh Bonferroni (**p = 0,0195**). [Notebook khám phá dữ liệu bảng](01_EDA_tabular.ipynb)

## Pipeline tiền xử lý dữ liệu bảng

1. **Xử lý trùng.** Bỏ dòng trùng hoàn toàn. Với các dòng còn chung mã giao dịch, giữ dòng có nhiều giá trị đã biết hơn ở `Device_Used` và `Payment_Method`. Bước này giữ lại 50.000 giao dịch duy nhất.
2. **Chia tập để đánh giá.** Lấy mẫu 10.000 giao dịch và chia train/test theo `User_ID` để giao dịch của cùng một người không xuất hiện ở cả hai tập. Trong 5-fold CV, học lại các bước tiền xử lý và chọn đặc trưng trên phần huấn luyện của mỗi fold.
3. **Điền giá trị thiếu.** Dùng Mean cho số tiền, KNN với 5 hàng xóm trên sin/cos cho giờ giao dịch và Mode cho ba biến phân loại sau khi quy mức chưa biết về thiếu.
4. **Gắn cờ ngoại lai và co giãn.** Dùng IQR trên bốn biến số tuyến tính và giữ các giao dịch bị gắn cờ. Dùng Robust Scaling cho số tiền, Min–Max cho tuổi tài khoản và hai biến đếm, và sin/cos cho giờ giao dịch để giữ quan hệ qua nửa đêm.
5. **Mã hóa và chọn đặc trưng.** Mã hóa One-Hot cho bốn biến danh nghĩa. ANOVA + Chi-square chọn 2 trong 23 đặc trưng cho Logistic Regression, đạt **F1-macro 0,4951** trong CV và **0,5129** trên test.
6. **Thử lấy mẫu lại và xuất dữ liệu.** So sánh SMOTE, ADASYN và Random Under-sampling với baseline. Chỉ lấy mẫu lại trên train và giữ tỷ lệ lớp gốc trên test. Bản xuất `data/processed/fraud_features.csv` được tạo riêng bằng cách học lại pipeline và chọn 18 cột trên đủ 50.000 giao dịch. Bản xuất `data/processed/fraud_features_selected.csv` dùng cấu hình thắng trên mẫu để tạo hai cột đã chọn cho đủ 50.000 giao dịch. Dùng `source_row` để nối với `fraud_unique.csv`. [Notebook tiền xử lý dữ liệu bảng](02_preprocessing_tabular.ipynb)
