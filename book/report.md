# Báo cáo tổng hợp

**Môn học:** Khai thác dữ liệu và ứng dụng
**Họ và tên:** Nguyễn Thanh Trúc 
**MSSV:** 24127137

## Thiết kế thực nghiệm

| | Dữ liệu bảng - Phát hiện gian lận | Dữ liệu văn bản - Phân loại cảm xúc |
| --- | --- | --- |
| Dữ liệu gốc | 51.000 dòng, 12 cột | 50.000 đánh giá, 2 cột |
| Sau xử lý trùng | 50.000 giao dịch duy nhất, 2.460 giao dịch gian lận (4,92%) | 49.582 dòng dùng cho EDA, còn 49.576 mẫu sau khi loại thêm nội dung trùng hoặc rỗng sau chuẩn hóa |
| Phân chia | Mẫu 6.000 giao dịch, gồm 4.808 train và 1.192 test, tách theo `User_ID` | 39.660 train và 9.916 test, chia phân tầng theo cảm xúc |
| Chọn cấu hình | 5-fold CV phân tầng và tách theo người dùng cho bước chọn đặc trưng | Validation lấy từ train để chọn biểu diễn, với F1-macro làm tiêu chí chính |

F1-macro lấy trung bình F1 của từng lớp với trọng số bằng nhau. Với giao dịch, đọc thêm Precision và Recall của lớp Fraud vì điểm F1-macro có thể che khuất số cảnh báo nhầm hoặc số vụ bỏ sót. Hai bài toán có phân bố nhãn và cách chia tập khác nhau, nên mỗi điểm được diễn giải trong thiết kế tương ứng.

## Dữ liệu bảng - Dữ liệu giao dịch

### Từ bằng chứng EDA đến tiền xử lý

Có 881 bản sao trùng hoàn toàn. Trong 119 mã giao dịch vẫn lặp sau bước đó, các chênh lệch còn lại được giải quyết bằng cách giữ dòng có nhiều thông tin đã biết hơn. Số tiền lệch phải mạnh (skewness khoảng 8,45). Kiểm định Little trên năm cột số cho p ≈ 0,273, nên chưa bác bỏ MCAR ở mức 0,05. Riêng chỉ báo thiếu `Device_Used` có liên hệ với nhãn sau hiệu chỉnh Bonferroni (p = 0,0195). Sự khác biệt này là lý do thử giữ tín hiệu thiếu cho biến phân loại. Kiểm định trên các dòng gốc cần được đọc thận trọng vì có giao dịch lặp và giao dịch cùng người dùng. [Notebook EDA](01_EDA_tabular.ipynb)

| Bước | Kết quả so sánh | Lựa chọn |
| --- | --- | --- |
| Điền số | Trên cùng 2.941 ô biết trước bị che, trung bình có NRMSE trung bình thấp nhất (0,9455). Trung vị có RMSE thấp nhất cho số tiền (3.112,249), còn KNN k = 10 có RMSE tuần hoàn thấp nhất cho giờ (6,8708 giờ). | Trung vị cho số tiền và KNN trên sin/cos cho giờ. Dùng mức riêng cho ba cột phân loại có giá trị chưa biết. |
| Ngoại lai | IQR và Z-score cùng gắn cờ 50 giao dịch. DBSCAN gắn cờ 51 giao dịch và có Jaccard 0,9804 với IQR. | Gắn cờ IQR và giữ toàn bộ giao dịch, vì điểm cực trị có thể là giao dịch hợp lệ hoặc mang tín hiệu gian lận. |
| Co giãn | Min–Max nén khoảng P5–P95 của số tiền xuống [0,0054; 0,0956]. Robust cho khoảng [−0,9173; 0,9337]. | Robust cho số tiền và tuổi tài khoản, Min–Max cho hai biến đếm, sin/cos cho giờ để giữ quan hệ qua nửa đêm. |
| Mã hóa | One-Hot cho 19 cột, VIF tối đa khoảng 1,713. Ordinal, Frequency và Target cho ít cột hơn, với các giả định khác nhau về danh mục. | One-Hot phù hợp với bốn biến danh nghĩa có 4–9 mức trên train. |

RMSE gộp dễ bị chi phối bởi số tiền vì các cột có đơn vị khác nhau. Thí nghiệm che ô đo khả năng khôi phục giá trị dưới cơ chế thiếu nhân tạo. Vai trò của chỉ báo thiếu trong dự đoán gian lận được xem riêng trong notebook. Kết quả Levene giống nhau giữa các phép co giãn affine áp dụng chung cho hai lớp, nên lựa chọn scaler dựa vào hình dạng phân phối, khoảng phân vị và ý nghĩa thuộc tính. [Notebook tiền xử lý bảng](02_preprocessing_tabular.ipynb)

### Chọn đặc trưng và đánh giá lớp hiếm

| Phương pháp xếp hạng | Số đặc trưng | F1-macro 5-fold CV |
| --- | ---: | ---: |
| Random Forest | 18 | 0,4102 ± 0,0150 |
| Gradient Boosting | 10 | 0,4072 ± 0,0069 |
| Mutual Information | 10 | 0,4017 ± 0,0150 |
| RFE | 13 | 0,4004 ± 0,0131 |
| ANOVA + Chi-square | 9 | 0,3990 ± 0,0193 |
| Toàn bộ đặc trưng | 26 | 0,3956 ± 0,0133 |

Chọn 18 cột theo Random Forest rồi phân loại bằng Logistic Regression. Điểm trung bình CV tăng 0,0146 so với dùng cả 26 cột, với độ lệch chuẩn giữa các fold cùng cỡ mức tăng. PCA cần 19 thành phần để giữ 95% phương sai. Tiêu chí phương sai của PCA mô tả dữ liệu đầu vào, còn tiêu chí F1-macro phục vụ lựa chọn cho bài toán có nhãn.

| Lấy mẫu lại trên train | Precision Fraud | Recall Fraud | F1-macro test | AUC-ROC test |
| --- | ---: | ---: | ---: | ---: |
| Baseline có trọng số lớp | 0,0589 | 0,4844 | 0,4054 | 0,5279 |
| SMOTE | 0,0518 | 0,4219 | 0,3986 | 0,4725 |
| ADASYN | 0,0476 | 0,3906 | 0,3923 | 0,4867 |
| Random Under-sampling | 0,0620 | 0,5000 | 0,4122 | 0,5465 |

Random Under-sampling bắt được 32 trong 64 giao dịch Fraud trên test, song chỉ khoảng 6,2% cảnh báo là Fraud. Mức tăng F1-macro 0,0068 được ghi nhận trên một lần chia và cần xác thực thêm trước khi chọn resampler. SMOTE và ADASYN đều cho điểm thấp hơn baseline trên lần chia này. Hai phương pháp dựa trên nội suy, nên có thể tạo giá trị lẻ ở cột One-Hot hoặc cột đếm. Kết quả hiện có chỉ cho thấy hiệu năng của các cấu hình đã thử. [Notebook tiền xử lý bảng](02_preprocessing_tabular.ipynb)

## Dữ liệu văn bản - Văn bản IMDb

### Chuẩn hóa, tokenization và từ vựng

Hai lớp gần cân bằng sau loại bản sao (49,81% negative và 50,19% positive). Mann–Whitney U sau hiệu chỉnh cho p = 0,4057 với số ký tự và p = 0,0700 với số từ. Cả hai vượt ngưỡng 0,05. Độ dài vì vậy là bằng chứng yếu để phân biệt nhãn trong phân tích này. Word cloud tự vẽ bằng Matplotlib cho thấy từ chỉ chủ đề phim như `movie` và `film` phổ biến ở cả hai lớp, trong khi các từ như `bad` và `great` nổi bật ở những lớp khác nhau.

Chuẩn hóa làm số token phân biệt giảm từ 438.729 xuống 110.494. Tách từ có OOV 0,446% với trung bình 238,8 token/đánh giá. BPE đạt OOV 0% với 282,9 token, còn tách ký tự đạt 0% với 1.250,7 token. OOV theo câu nguyên văn là 97,379%, phản ánh một đơn vị so khớp khác với từ hoặc subword.

Lọc stop words tăng F1-macro của Naive Bayes từ 0,8542 lên 0,8594 trong thí nghiệm riêng. Bước lọc có thể xóa từ phủ định như `not`. Pipeline bigram giữ token này để biểu diễn các cụm như `not good`. Trong phép so sánh stemming và lemmatization, baseline chuẩn hóa đạt F1-macro CV 0,8927. Porter, Snowball và WordNet thu nhỏ từ vựng nhưng đều có điểm CV thấp hơn baseline trên mẫu này. [Notebook văn bản](06_text_preprocessing.ipynb)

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

- Với giao dịch, pipeline đánh giá học lại điền khuyết, scaler, mã hóa và chọn cột trong phần học của mỗi fold. Tập test theo người dùng được giữ riêng trong các thí nghiệm. `fraud_features.csv` là bản xuất 50.000 × 18 fit trên toàn bộ dữ liệu và có dùng nhãn để chọn cột. Khi đánh giá lại, cần học bộ chọn cột trong từng lần chia. `fraud_transactions.csv` lưu giao dịch sau xử lý trùng.
- Với IMDb, từ vựng và IDF được học trên 39.660 đánh giá train rồi áp dụng sang test. `imdb_features.npz` chứa 49.576 × 555.209 đặc trưng. `imdb_rows.csv` giữ nhãn, tập train/test và dòng gốc. `imdb_vocabulary.csv` ánh xạ cột sang bigram.
- Kết quả giao dịch phản ánh một mẫu 6.000 dòng và test chỉ có 64 giao dịch gian lận. Kết quả IMDb phản ánh một lần chia dữ liệu và các cấu hình biểu diễn đã thử. Mức độ ổn định qua các lần chia khác hoặc trên dữ liệu từ nguồn khác vẫn cần được kiểm tra.
