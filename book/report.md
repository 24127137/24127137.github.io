# Báo cáo tổng hợp

**Môn học:** Khai thác dữ liệu và ứng dụng
**Họ và tên:** Nguyễn Thanh Trúc 
**MSSV:** 24127137

## Thiết kế thực nghiệm

| | Dữ liệu bảng - Phát hiện gian lận | Dữ liệu văn bản - Phân loại cảm xúc |
| --- | --- | --- |
| Dữ liệu gốc | 51.000 dòng, 12 cột | 50.000 đánh giá, 2 cột |
| Sau xử lý trùng | 50.000 giao dịch duy nhất, 2.460 giao dịch gian lận (4,92%) | 49.582 dòng dùng cho EDA, còn 49.576 mẫu sau khi loại thêm nội dung trùng hoặc rỗng sau chuẩn hóa |
| Phân chia | Mẫu 10.000 giao dịch, gồm 8.006 train và 1.994 test, tách theo `User_ID` | 39.660 train và 9.916 test, chia phân tầng theo cảm xúc |
| Chọn cấu hình | 5-fold CV phân tầng và tách theo người dùng cho bước chọn đặc trưng | Validation lấy từ train để chọn biểu diễn, với F1-macro làm tiêu chí chính |

F1-macro lấy trung bình F1 của từng lớp với trọng số bằng nhau. Với giao dịch, đọc thêm Precision và Recall của lớp Fraud vì điểm F1-macro có thể che khuất số cảnh báo nhầm hoặc số vụ bỏ sót. Hai bài toán có phân bố nhãn và cách chia tập khác nhau, nên mỗi điểm được diễn giải trong thiết kế tương ứng.

## Dữ liệu bảng - Dữ liệu giao dịch

### Từ bằng chứng EDA đến tiền xử lý

Có 881 bản sao trùng hoàn toàn. Trong 119 mã giao dịch vẫn lặp sau bước đó, các chênh lệch còn lại được giải quyết bằng cách giữ dòng có nhiều thông tin đã biết hơn. Số tiền lệch phải mạnh (skewness khoảng 8,45). Kiểm định Little trên năm cột số cho p ≈ 0,273, nên chưa bác bỏ MCAR ở mức 0,05. Riêng chỉ báo thiếu `Device_Used` có liên hệ với nhãn sau hiệu chỉnh Bonferroni (p = 0,0195). Sự khác biệt này là lý do thử giữ tín hiệu thiếu cho biến phân loại. Kiểm định trên các dòng gốc cần được đọc thận trọng vì có giao dịch lặp và giao dịch cùng người dùng. [Notebook EDA](01_EDA_tabular.ipynb)

| Bước | Kết quả so sánh | Lựa chọn |
| --- | --- | --- |
| Điền khuyết | Mean có RMSE số tiền thấp nhất (4.871,549) và KNN k = 5 có RMSE giờ thấp nhất (6,8753 giờ). Mode có F1 Fraud 0,1002 và AP 0,0660 trong so sánh biến phân loại. | Dùng Mean, KNN k = 5 trên sin/cos và Mode sau khi quy các mức chưa biết về thiếu. |
| Ngoại lai | IQR và Z-score cùng gắn cờ 93 giao dịch. DBSCAN gắn cờ 95 giao dịch và có Jaccard 0,9789 với IQR. | Gắn cờ IQR và giữ toàn bộ giao dịch, vì điểm cực trị có thể là giao dịch hợp lệ hoặc mang tín hiệu gian lận. |
| Co giãn | Min-Max nén khoảng P5–P95 của số tiền xuống [0,0057–0,0957]. Robust đặt trung vị ở 0 và IQR ở 1. Tuổi tài khoản có miền hữu hạn và phân phối tương đối ổn định. | Robust cho số tiền, Min–Max cho tuổi tài khoản và hai biến đếm, sin/cos cho giờ để giữ quan hệ qua nửa đêm. |
| Mã hóa | One-Hot cho 16 cột sau điền Mode, với VIF tối đa 1,6353. | Chọn One-Hot theo 5-fold CV, với F1-macro 0,4038 và AP 0,0617. |

RMSE gộp dễ bị chi phối bởi số tiền vì các cột có đơn vị khác nhau. Phép che ô mô phỏng thiếu MCAR. Tập test theo người dùng đã được dùng để so sánh cách điền biến phân loại, nên kết quả test sau đó mang tính mô tả cho lần chia này. [Notebook tiền xử lý bảng](02_preprocessing_tabular.ipynb)

### Chọn đặc trưng và đánh giá lớp hiếm

| Phương pháp xếp hạng | Số đặc trưng | F1-macro 5-fold CV |
| --- | ---: | ---: |
| ANOVA + Chi-square | 2 | 0,4951 ± 0,0492 |
| RFE | 3 | 0,4599 ± 0,1020 |
| Mutual Information | 3 | 0,4576 ± 0,0488 |
| Gradient Boosting | 8 | 0,4238 ± 0,0142 |
| Random Forest | 18 | 0,4164 ± 0,0036 |
| Toàn bộ | 23 | 0,4038 ± 0,0066 |

Trên mẫu 10.000, ANOVA + Chi-square đứng đầu CV với 2 đặc trưng. PCA cần 17 thành phần để giữ 95% phương sai.

Tập test có **97/1.994** giao dịch Fraud (4,86%). Bảng dưới đây tổng hợp kết quả khi chỉ lấy mẫu lại trên train.

| Cấu hình | Precision Fraud | Recall Fraud | F1-macro | AUC-ROC |
| --- | ---: | ---: | ---: | ---: |
| Baseline | 0,0749 | 0,1753 | 0,5129 | 0,5342 |
| SMOTE | 0,0749 | 0,1753 | 0,5129 | 0,5342 |
| ADASYN | 0,0749 | 0,1753 | 0,5129 | 0,5342 |
| Random Under-sampling | 0,0494 | 0,8866 | 0,1589 | 0,5342 |

F1-macro cao nhất ở độ chính xác báo cáo là **0,5129** (Baseline, SMOTE, ADASYN).

## Dữ liệu văn bản - Văn bản IMDb

### Chuẩn hóa, tokenization và từ vựng

Hai lớp gần cân bằng sau loại bản sao (49,81% negative và 50,19% positive). Mann-Whitney U sau hiệu chỉnh cho p = 0,4057 với số ký tự và p = 0,0700 với số từ. Cả hai vượt ngưỡng 0,05. Độ dài vì vậy là bằng chứng yếu để phân biệt nhãn trong phân tích này. Word cloud tự vẽ bằng Matplotlib cho thấy từ chỉ chủ đề phim như `movie` và `film` phổ biến ở cả hai lớp, trong khi các từ như `bad` và `great` nổi bật ở những lớp khác nhau.

Chuẩn hóa làm số token phân biệt giảm từ 438.729 xuống 110.485. Trên văn bản còn dấu câu, tách từ có OOV 0,7103% với trung bình 265,2 token mỗi đánh giá. Tách ký tự và BPE có OOV lần lượt khoảng 0,00006% và 0,00025%. OOV theo câu là 96,8315%, phản ánh một đơn vị so khớp khác với từ hoặc subword.

Trong thí nghiệm Naive Bayes, F1-macro tăng từ 0,8543 ở baseline lên 0,8593 với danh sách mặc định và 0,8612 với danh sách tùy chỉnh giữ từ phủ định và từ chỉ mức độ. Hai cấu hình lọc giảm khoảng 0,3% từ vựng và làm MI trung bình giảm nhẹ. Danh sách mặc định có thể xóa từ phủ định như `not`. Pipeline bigram giữ token này để biểu diễn các cụm như `not good`. Trong phép so sánh stemming và lemmatization, Baseline đứng đầu với F1-macro CV 0,8922. WordNet + POS và WordNet chọn lọc đạt lần lượt 0,8896 và 0,8902. Biến thể chọn lọc giữ nguyên tính từ và trạng từ. [Notebook văn bản](06_text_preprocessing.ipynb)

### So sánh biểu diễn

| Biểu diễn | Số chiều trong phép so sánh | F1-macro validation |
| --- | ---: | ---: |
| BoW | 47.960 | 0,8598 |
| TF-IDF unigram | 47.960 | 0,8874 |
| TF-IDF bigram | 439.336 | 0,8973 |
| TF-IDF trigram | 522.305 | 0,8689 |
| Word2Vec | 64 | 0,6338 |

Bigram tăng khoảng 0,0099 F1-macro so với unigram và giữ thứ tự hai từ liên tiếp. Đổi lại, số cột tăng hơn chín lần trong phép so sánh. Tỷ lệ phần tử bằng 0 là 99,96%, phù hợp lưu CSR. Trigram mở rộng ngữ cảnh nhưng có nhiều cột hơn và điểm thấp hơn. Word2Vec trung bình theo đánh giá cho biểu diễn gọn nhất, với điểm thấp nhất ở cấu hình thử nghiệm. Pipeline chuẩn hóa → TF-IDF bigram → Linear SVM đạt **F1-macro 0,9077** trên 9.916 đánh giá test.

Trên thí nghiệm riêng dùng chung 4.000 train và 1.000 test, MiniLM có silhouette K-Means cao hơn TF-IDF unigram (0,0673 so với 0,0130), còn TF-IDF unigram có F1-macro cao hơn (0,881 so với 0,841). Hai thước đo trả lời hai câu hỏi khác nhau. Silhouette đo độ kết nhóm của các cụm K-Means, còn F1-macro đo khả năng dự đoán nhãn cảm xúc. Các ví dụ diễn đạt tương đương cho thấy MiniLM có thể gán độ tương đồng cao khi hai câu dùng ít từ giống nhau. [Notebook văn bản](06_text_preprocessing.ipynb)

## Dữ liệu đầu ra và giới hạn đánh giá

- Với giao dịch, pipeline đánh giá học lại điền khuyết, scaler, mã hóa và chọn cột trong phần học của mỗi fold. Tập test theo người dùng nằm ngoài việc fit pipeline và đã được tham khảo khi chọn cách điền biến phân loại. `fraud_features.csv` là bản xuất 50.000 × 18 fit trên toàn bộ dữ liệu và có dùng nhãn để chọn cột. Khi đánh giá lại, cần học bộ chọn cột trong từng lần chia. `fraud_unique.csv` lưu giao dịch sau xử lý trùng.
- Với IMDb, từ vựng và IDF được học trên 39.660 đánh giá train rồi áp dụng sang test. `imdb_features.npz` chứa 49.576 × 555.209 đặc trưng. `imdb_rows.csv` giữ nhãn, tập train/test và dòng gốc. `imdb_vocabulary.csv` ánh xạ cột sang bigram.
- Kết quả giao dịch phản ánh một mẫu 10.000 dòng và test chỉ có 97 giao dịch gian lận. Kết quả IMDb phản ánh một lần chia dữ liệu và các cấu hình biểu diễn đã thử. Mức độ ổn định qua các lần chia khác hoặc trên dữ liệu từ nguồn khác vẫn cần được kiểm tra.
