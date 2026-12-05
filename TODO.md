## Milestone 0 — Project Setup
- [x] Khởi tạo GitHub repository cá nhân
- [x] Thiết lập môi trường Python và requirements.txt — Python 3.14, các thư viện được khóa bằng uv và xuất sang requirements.txt.
- [x] Khởi tạo Jupyter Book — Mục lục trong myst.yml trỏ đến các chương trong book/.
- [ ] Thiết lập random seed và cấu hình dùng chung
- [x] Xây dựng code tự động tải dataset — Kaggle hoặc Hugging Face.

## Milestone 1 — Tabular: Dataset & EDA
- [x] Chọn và kiểm tra dataset — ≥ 10.000 records, ≥ 10 thuộc tính, có biến số và phân loại, ít nhất một cột thiếu ≥ 5%.
- [x] Mô tả dataset và ý nghĩa các thuộc tính — Xác định target, numerical và categorical features.
- [x] Thống kê mô tả — Shape, dtype, missing, duplicate, mean, median, std, skewness.
- [x] Kiểm định phân phối từng biến số — Shapiro–Wilk nếu n ≤ 5.000; D’Agostino–Pearson nếu n > 5.000.
- [x] Vẽ Pearson và Spearman heatmap — Xác định các cặp có |r| > 0.7.
- [x] Trực quan hóa missing values bằng missingno — Missing data matrix.
- [x] Thực hiện Little’s MCAR test — Báo cáo p-value và diễn giải MCAR, MAR, MNAR.
- [x] Tổng kết EDA — Đề xuất hướng tiền xử lý dựa trên bằng chứng.

## Milestone 2 — Tabular: Missing Values
- [x] Tạo mask MCAR 10% trên giá trị đã biết — Che đúng 4.901/49.010 ô số đã biết trên mẫu 10.000 giao dịch. Các phương pháp số dùng chung mask.
- [x] Mean Imputation — Trung bình số học trên các cột số.
- [x] Median Imputation — Trung vị trên các cột số.
- [x] Mode Imputation — Mode trên các cột số.
- [x] KNN Imputation — Đã thử k = 3, 5, 10. Riêng giờ giao dịch dùng biểu diễn sin/cos khi điền.
- [x] MICE Imputation — Dùng `IterativeImputer` với năm lần lấy mẫu hậu nghiệm. Lưu từng lần điền và lấy trung bình dự đoán để chấm.
- [x] Tính RMSE và lập bảng so sánh — Đã có RMSE theo từng cột số và NRMSE trung bình. Đã thêm mask test 10% trên các danh mục đã biết cho `Device_Used`, `Location` và `Payment_Method`. So sánh Mode, Random Sampling, KNN Classifier và Random Forest Classifier bằng Accuracy và Macro-F1. So sánh Unknown với Mode bằng F1 Fraud và PR-AUC (AP). Unknown dùng `Unknown Device` cho `Device_Used`, `Unknown` cho `Location` và `Invalid Method` cho `Payment_Method`.
- [x] Chọn phương pháp điền khuyết cho từng thuộc tính — Dùng Mean cho số tiền, KNN k = 5 trên sin/cos cho giờ và Mode cho các biến phân loại sau khi quy mức chưa biết về thiếu.

**Ghi chú rà soát**
- Mẫu còn 0 ô NaN sau điền. Giá trị `Unknown Device` và `Invalid Method` đã xuất hiện trong dữ liệu trước khi điền và từng được xem là chưa biết khi xử lý trùng. Thí nghiệm phân loại quy các giá trị này và `Unknown` về thiếu trong bản sao trước khi tạo mặt nạ. Pipeline quy các mức này về thiếu trước khi điền Mode.
- RMSE gộp trộn các đơn vị nên dễ bị chi phối bởi số tiền. Khi chọn phương pháp, ưu tiên RMSE theo cột và dùng NRMSE trung bình để đối chiếu tổng thể. Trung bình tuần hoàn là baseline bổ sung cho giờ giao dịch.
- Xử lý giao dịch trùng và xuất CSV là bước chuẩn bị đầu vào. Phát hiện ngoại lai, co giãn, tạo cột sin/cos đầu ra và pipeline toàn bộ thuộc các bước khác. Sin/cos dùng bên trong KNN vẫn là một phần của thử nghiệm điền giờ.

## Milestone 3 — Tabular: Outlier Detection
- [x] IQR — Dùng bốn cột số tuyến tính.
- [x] Z-score — Dùng bốn cột số tuyến tính.
- [x] Isolation Forest — contamination = 0.01, 0.05, 0.1.
- [x] Local Outlier Factor (LOF) — n_neighbors = 10, 20, 50.
- [x] DBSCAN — Đã thử 9 cấu hình (8, 10, 12 điểm × P90, P95, P97,5). Dùng 10 điểm và P95 (`eps≈0,598`) để đối chiếu: 95 điểm nhiễu, Jaccard với IQR là 0,9789. P97,5 cho 93 điểm nhiễu và Jaccard 1,0000.
- [x] So sánh số lượng và tỷ lệ outlier
- [x] Tính Jaccard similarity — Đo mức độ trùng lặp giữa các phương pháp.
- [x] Thực hiện KS test — Đã tính KS D cho 45 cặp phương pháp–thuộc tính. P-value chỉ để tham khảo vì tập sau lọc là tập con của tập trước lọc và một số biến rời rạc.
- [x] Quyết định cách xử lý outlier — Chọn gắn cờ IQR và giữ toàn bộ giao dịch. Trên mẫu, IQR gắn cờ đúng cùng 93 dòng với Z-score và có Jaccard 0,9789 với DBSCAN.

Isolation Forest, LOF và DBSCAN dùng giờ giao dịch dưới dạng sin/cos trên cùng thang đo. IQR và Z-score bỏ qua giờ giao dịch.

## Milestone 4 — Tabular: Scaling
- [x] Min-Max Scaling
- [x] Standard Scaling (Z-score)
- [x] Robust Scaling
- [x] Quantile Transform — Đã thử cả uniform và normal.
- [x] Thực hiện Levene’s test — Dùng trung vị làm tâm, so sánh phương sai giữa Fraud và Non-Fraud.
- [x] Vẽ violin plots — Đã có biểu đồ dữ liệu gốc và năm phép biến đổi.
- [x] Lựa chọn scaler phù hợp cho từng biến — Đã đối chiếu min, P5, trung vị, P95, max, IQR và số mức theo từng cột. Chọn Robust cho số tiền, Min–Max cho tuổi tài khoản và hai biến đếm. Giờ giao dịch dùng sin/cos cùng thang đo và được trình bày riêng.
- Ghi chú Levene: Min–Max, Z-score và Robust dùng phép biến đổi affine chung cho hai lớp, nên p-value giống dữ liệu gốc. Kết luận chọn scaler dựa trên phân phối và đặc tính từng cột.

## Milestone 5 — Tabular: Categorical Encoding
- [x] One-Hot Encoding — Đã có One-Hot trong mô hình ở Milestone 2. Milestone 5 thêm so sánh trực tiếp và bỏ một mức tham chiếu mỗi thuộc tính.
- [x] Ordinal Encoding — Mã nguyên theo mức, dùng làm đối chiếu cho các biến danh nghĩa.
- [x] Target Encoding — Giá trị ngoài fold trên train bằng 5-fold theo nhóm `User_ID`, có làm trơn. Test dùng thống kê từ toàn bộ train.
- Binary Encoding — Chỉ thử với thuộc tính có hơn 20 mức trên train. Bỏ qua trên dữ liệu hiện tại vì bốn thuộc tính có 3–8 mức.
- [x] Frequency Encoding — Học tần suất từ train.
- [x] Tính VIF sau mỗi phương pháp — Có VIF theo cột và bảng tổng hợp trên khối đặc trưng đã mã hóa của train. Không có VIF vượt 5.
- [x] So sánh và chọn encoding cuối cùng — Chọn One-Hot qua 5-fold CV theo người dùng. F1-macro 0,4038, AP 0,0617 và VIF cao nhất 1,6353.

## Milestone 6 — Tabular: Feature Selection & Reduction
- [x] ANOVA F-test — Tính thống kê và p-value cho sáu đặc trưng số sau tiền xử lý.
- [x] Chi-square test — Tính thống kê và p-value cho One-Hot và cờ IQR nhị phân. Kết hợp với ANOVA để xếp hạng theo p-value.
- [x] Mutual Information — Phân biệt đặc trưng liên tục và rời rạc.
- [x] Random Forest Feature Importance — Xếp hạng theo độ giảm impurity.
- [x] Gradient Boosting Feature Importance — Xếp hạng theo độ giảm impurity.
- [x] Recursive Feature Elimination với CV — Chạy RFE trong từng fold và chọn số cột theo F1-macro 5-fold. Mốc tốt nhất của RFE là 3 cột.
- [x] PCA — Có phương sai giải thích và biểu đồ. Cần 17 thành phần để giữ ít nhất 95% phương sai.
- [x] t-SNE — Có biểu đồ 2D theo nhãn trên 1.500 dòng train.
- UMAP — Bỏ khỏi phạm vi theo yêu cầu.
- [x] Đánh giá F1-score bằng 5-fold CV — Phân tầng theo nhãn và tách theo `User_ID`. Tiền xử lý và xếp hạng được học lại trong từng fold.
- [x] Vẽ F1-score theo số lượng features — Có đường F1-macro trung bình theo số cột và baseline toàn bộ 23 cột.
- [x] Hoàn thiện pipeline Tabular — ANOVA + Chi-square chọn 2 đặc trưng cho Logistic Regression. F1-macro CV 0,4951 và test 0,5129. Bản xuất cố định fit Random Forest trên 50.000 giao dịch để giữ 18 cột.

## Milestone 7 — Tabular: Class Imbalance (Nâng cao)
- [x] Phân tích tỷ lệ các lớp — Fraud chiếm 4,92% sau loại trùng, 5,08% trong train và 4,86% trong test.
- [x] SMOTE — Dùng 5 hàng xóm trên train, đạt 50,00% Fraud.
- [x] ADASYN — Dùng 5 hàng xóm trên train, đạt khoảng 50,48% Fraud.
- [x] Random Under-sampling — Giữ 407 giao dịch mỗi lớp trong train.
- [x] Đánh giá trên test chưa resampling — Báo cáo Precision và Recall của Fraud, F1-macro và AUC-ROC trên cùng tập test gồm 1.994 giao dịch.
- [x] So sánh với baseline không resampling — F1-macro test cao nhất là 0,5129 (Baseline, SMOTE, ADASYN).

## Milestone 8 — Text: Dataset & EDA
- [x] Chọn dataset văn bản — IMDb Movie Reviews có 50.000 đánh giá tiếng Anh thuộc hai lớp cảm xúc. Sau loại 418 dòng trùng hoàn toàn, còn 49.582 mẫu dùng cho EDA.
- [x] Thống kê dữ liệu và phân bố nhãn
- [x] Phân tích độ dài văn bản theo lớp — Số từ và số ký tự.
- [x] Mann–Whitney U test — Kiểm định chênh lệch độ dài giữa hai lớp.
- [x] Vẽ word cloud theo lớp bằng Matplotlib — Đặt từ dựa trên kích thước khung chữ để tránh chồng lấp, trước và sau lọc stop words.
- [x] Lập bảng top-50 từ phổ biến theo lớp
- [x] Tính Type-Token Ratio (TTR)
- [x] Phân tích định luật Zipf — Log-log plot của rank và frequency.
- [x] Tổng kết Text EDA

**Rà soát:** Thống kê và biểu đồ được cập nhật theo IMDb. Bảng tần suất từ, TTR và Zipf dùng văn bản đã bỏ thẻ HTML.

## Milestone 9 — Text: Normalization
- [x] Lowercasing
- [x] Loại bỏ HTML
- [x] Loại bỏ URL
- [x] Xử lý mention và hashtag
- [x] Xử lý ký tự đặc biệt và số — Đặt điều kiện cụ thể, tránh mất thông tin.
- [x] Chuẩn hóa khoảng trắng
- [x] Đo thay đổi vocabulary sau từng bước
- [x] So sánh phân phối độ dài sau từng bước
- [x] Hoàn thiện text cleaning pipeline

**Rà soát:** Đã bổ sung hàm chuẩn hóa tái sử dụng, sửa quy tắc để giữ chữ ghép số như `covid19`, và thêm số token thêm/mất cùng boxplot độ dài qua từng bước.

## Milestone 10 — Text: Tokenization
- [x] Word-level tokenization — NLTK hoặc spaCy.
- [x] Sentence-level tokenization
- [x] Character-level tokenization
- [x] Subword tokenization (BPE) — Hugging Face Tokenizers.
- [x] Tính vocabulary size
- [x] Tính OOV rate trên test set — Vocabulary chỉ học trên train.
- [x] Tính số token trung bình mỗi mẫu
- [x] Lập bảng so sánh bốn chiến lược — Giải thích trade-off.

**Rà soát:** Đã bổ sung phân tích ưu nhược điểm. Cả bốn tokenizer dùng tokenization_text còn dấu câu và lấy kích thước từ vựng BPE trực tiếp từ tokenizer.

## Milestone 11 — Text: Stop Words
- [x] Xây dựng pipeline loại stop words
- [x] So sánh vocabulary trước và sau
- [x] So sánh Mutual Information trung bình — Giữa đặc trưng từ và target.
- [x] Đánh giá Naive Bayes trước và sau — Cùng cách chia dữ liệu và vector hóa.
- [x] Phân tích các trường hợp mất thông tin — Ví dụ các từ phủ định.

**Rà soát:** Đã đặt H1–H3 và so sánh baseline, danh sách mặc định và danh sách tùy chỉnh trên cùng tập chia. F1-macro lần lượt là 0,8543, 0,8593 và 0,8612. Hai danh sách làm giảm từ vựng và MI trung bình trên lần chia này.

## Milestone 12 — Text: Stemming & Lemmatization
- [x] Porter Stemmer
- [x] Snowball Stemmer
- [x] WordNet Lemmatizer — Gán POS theo ngữ cảnh và thử cấu hình chọn lọc chỉ lemmatize danh từ, động từ.
- [x] Tính collision rate từng phương pháp — Dùng cùng tokenizer với TF-IDF và báo cáo ví dụ từ bị gộp.
- [x] Đánh giá Logistic Regression bằng 5-fold CV — Báo cáo Accuracy và F1-macro trung bình ± SD cùng chênh lệch so với baseline.
- [x] So sánh và lựa chọn phương pháp

**Rà soát:** Baseline có F1-macro CV cao nhất (0,8922). Chọn theo điểm trung bình CV. WordNet dùng corpus và mô hình POS tiếng Anh của NLTK.

## Milestone 13 — Text: Vectorization
- [x] Bag of Words (BoW)
- [x] TF-IDF unigram — n = 1.
- [x] TF-IDF bigram — n = 2.
- [x] TF-IDF trigram — n = 3.
- [x] Huấn luyện Word2Vec trên dataset — Tạo document embeddings.
- [x] Tính số chiều và sparsity ratio — Cho từng biểu diễn.
- [x] Tính cosine similarity — So sánh cặp văn bản cùng lớp và khác lớp.
- [x] Trực quan hóa t-SNE 2D — Tô màu theo nhãn.
- [x] Tính silhouette score — Đánh giá khả năng tách lớp.
- [x] Tổng hợp và lựa chọn biểu diễn cuối cùng — TF-IDF bigram có F1-macro validation cao nhất (0,8973).
- [x] Hoàn thiện pipeline Text — Chuẩn hóa, TF-IDF bigram và Linear SVM đạt F1-macro test 0,9077.
- [x] Lưu dữ liệu IMDb đã xử lý — `data/processed/imdb_features.npz` chứa ma trận CSR 49.576 × 555.209. `imdb_rows.csv` chứa dòng gốc, nhãn và tập dữ liệu. `imdb_vocabulary.csv` ánh xạ cột sang bigram.

**Rà soát:** Đã bổ sung BoW, TF-IDF ba bậc và Word2Vec skip-gram. Đo số chiều, sparsity, cosine, silhouette và trực quan hóa t-SNE. Chọn biểu diễn trên validation rồi huấn luyện lại pipeline trên train.

## Milestone 14 — Text: Sentence Transformer (Nâng cao)
- [x] Tạo sentence embeddings — all-MiniLM-L6-v2.
- [x] So sánh K-Means trên TF-IDF và embeddings — Silhouette score.
- [x] So sánh Linear SVM — Hiệu năng phân loại giữa hai biểu diễn.
- [x] Phân tích sự khác biệt về ngữ nghĩa

**Rà soát:** Đã bổ sung MiniLM, so sánh K-Means và Linear SVM với TF-IDF, cùng ví dụ đối chiếu cosine cho các cặp diễn đạt lại. So sánh trên cùng mẫu phân tầng gồm 4.000 đánh giá train và 1.000 đánh giá test. Lần chạy đầu cần tải mô hình từ Hugging Face.

## Milestone 15 — Final Report & Submission
- [x] Tổng hợp bảng kết quả của Tabular
- [x] Tổng hợp bảng kết quả của Text
- [x] Viết phân tích so sánh và thảo luận — Không chỉ liệt kê kết quả.
- [ ] Kiểm tra lý thuyết và công thức của từng kỹ thuật
- [ ] Kiểm tra toàn bộ score và p-value — Lưu trong biến Python và in kết quả.
- [ ] Kiểm tra tính tái lập và data leakage
- [x] Hoàn thiện README — Tên, MSSV, dataset, môi trường, build, tài nguyên.
- [ ] Restart kernel và Run All — Tất cả notebook phải chạy sạch.
- [x] Build Jupyter Book — Build HTML với chế độ strict thành công.
- [ ] Deploy lên GitHub Pages
- [ ] Kiểm tra website công khai — Hình ảnh, công thức, mục lục, code và outputs.
- [ ] Nộp duy nhất link GitHub Pages lên Moodle
- [ ] Chuẩn bị vấn đáp cuối kỳ — Giải thích thuật toán, thống kê và quyết định thiết kế.