## Milestone 0 — Project Setup
- [x] Khởi tạo GitHub repository cá nhân
- [ ] Thiết lập môi trường Python và requirements.txt — Cố định phiên bản thư viện.
- [ ] Khởi tạo Jupyter Book — Cấu hình mục lục và các chương.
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
- [ ] Tạo mask MCAR 10% trên giá trị đã biết — Dùng cùng mask để so sánh công bằng.
- [ ] Mean Imputation
- [ ] Median Imputation
- [ ] Mode Imputation
- [ ] KNN Imputation — k = 3, 5, 10.
- [ ] MICE Imputation
- [ ] Tính RMSE và lập bảng so sánh — Đối với biến số; biến phân loại nên có metric riêng.
- [ ] Chọn phương pháp điền khuyết cho từng thuộc tính — Giải thích bằng kết quả thực nghiệm.

## Milestone 3 — Tabular: Outlier Detection
- [ ] IQR
- [ ] Z-score
- [ ] Isolation Forest — contamination = 0.01, 0.05, 0.1.
- [ ] Local Outlier Factor (LOF) — n_neighbors = 10, 20, 50.
- [ ] DBSCAN — Giải thích cách chọn eps và min_samples.
- [ ] So sánh số lượng và tỷ lệ outlier
- [ ] Tính Jaccard similarity — Đo mức độ trùng lặp giữa các phương pháp.
- [ ] Thực hiện KS test — So sánh phân phối trước và sau khi loại outlier.
- [ ] Quyết định cách xử lý outlier — Giữ nguyên, gắn cờ hoặc loại bỏ; giải thích.

## Milestone 4 — Tabular: Scaling
- [ ] Min-Max Scaling
- [ ] Standard Scaling (Z-score)
- [ ] Robust Scaling
- [ ] Quantile Transform — Thử uniform và normal.
- [ ] Thực hiện Levene’s test — Đánh giá phương sai giữa các nhóm phù hợp.
- [ ] Vẽ violin plots — So sánh phân phối trước và sau biến đổi.
- [ ] Lựa chọn scaler phù hợp cho từng biến — Dựa trên EDA và thực nghiệm.

## Milestone 5 — Tabular: Categorical Encoding
- [ ] One-Hot Encoding
- [ ] Ordinal Encoding
- [ ] Target Encoding — Dùng cross-validation chống target leakage.
- [ ] Binary Encoding — Đặc biệt với thuộc tính có cardinality > 20.
- [ ] Frequency Encoding
- [ ] Tính VIF sau mỗi phương pháp — Kiểm tra đa cộng tuyến.
- [ ] So sánh và chọn encoding cuối cùng — Số chiều, VIF, đặc tính của biến.

## Milestone 6 — Tabular: Feature Selection & Reduction
- [ ] ANOVA F-test — Cho biến số.
- [ ] Chi-square test — Cho đặc trưng phân loại được biểu diễn phù hợp, không âm.
- [ ] Mutual Information
- [ ] Random Forest Feature Importance
- [ ] Gradient Boosting Feature Importance
- [ ] Recursive Feature Elimination với CV — RFE/RFECV.
- [ ] PCA — Explained variance và trực quan hóa.
- [ ] t-SNE — Trực quan hóa 2D theo nhãn.
- [ ] UMAP — Nếu dataset lớn.
- [ ] Đánh giá F1-score bằng 5-fold CV — Cho các phương pháp lựa chọn đặc trưng.
- [ ] Vẽ F1-score theo số lượng features
- [ ] Hoàn thiện pipeline Tabular — Kết hợp các phương pháp đã chọn, tránh leakage.

## Milestone 7 — Tabular: Class Imbalance (Nâng cao)
- [ ] Phân tích tỷ lệ các lớp
- [ ] SMOTE
- [ ] ADASYN
- [ ] Random Under-sampling
- [ ] Đánh giá trên test chưa resampling — Precision, Recall, F1-macro, AUC-ROC.
- [ ] So sánh với baseline không resampling — Giải thích data leakage.

## Milestone 8 — Text: Dataset & EDA
- [ ] Chọn dataset văn bản — ≥ 10.000 mẫu và ≥ 2 lớp. Gợi ý IMDB 50K.
- [ ] Thống kê dữ liệu và phân bố nhãn
- [ ] Phân tích độ dài văn bản theo lớp — Số từ và số ký tự.
- [ ] Mann–Whitney U test — Kiểm định chênh lệch độ dài giữa hai lớp.
- [ ] Vẽ Word Cloud theo lớp
- [ ] Lập bảng top-50 từ phổ biến theo lớp
- [ ] Tính Type-Token Ratio (TTR)
- [ ] Phân tích định luật Zipf — Log-log plot của rank và frequency.
- [ ] Tổng kết Text EDA

## Milestone 9 — Text: Normalization
- [ ] Lowercasing
- [ ] Loại bỏ HTML
- [ ] Loại bỏ URL
- [ ] Xử lý mention và hashtag
- [ ] Xử lý ký tự đặc biệt và số — Đặt điều kiện cụ thể, tránh mất thông tin.
- [ ] Chuẩn hóa khoảng trắng
- [ ] Đo thay đổi vocabulary sau từng bước
- [ ] So sánh phân phối độ dài sau từng bước
- [ ] Hoàn thiện text cleaning pipeline

## Milestone 10 — Text: Tokenization
- [ ] Word-level tokenization — NLTK hoặc spaCy.
- [ ] Sentence-level tokenization
- [ ] Character-level tokenization
- [ ] Subword tokenization (BPE) — Hugging Face Tokenizers.
- [ ] Tính vocabulary size
- [ ] Tính OOV rate trên test set — Vocabulary chỉ học trên train.
- [ ] Tính số token trung bình mỗi mẫu
- [ ] Lập bảng so sánh bốn chiến lược — Giải thích trade-off.

## Milestone 11 — Text: Stop Words
- [ ] Xây dựng pipeline loại stop words
- [ ] So sánh vocabulary trước và sau
- [ ] So sánh Mutual Information trung bình — Giữa đặc trưng từ và target.
- [ ] Đánh giá Naive Bayes trước và sau — Cùng cách chia dữ liệu và vector hóa.
- [ ] Phân tích các trường hợp mất thông tin — Ví dụ các từ phủ định.

## Milestone 12 — Text: Stemming & Lemmatization
- [ ] Porter Stemmer
- [ ] Snowball Stemmer
- [ ] WordNet Lemmatizer
- [ ] Tính collision rate từng phương pháp
- [ ] Đánh giá Logistic Regression bằng 5-fold CV — Có baseline không stemming/lemmatization.
- [ ] So sánh và lựa chọn phương pháp

## Milestone 13 — Text: Vectorization
- [ ] Bag of Words (BoW)
- [ ] TF-IDF unigram — n = 1.
- [ ] TF-IDF bigram — n = 2.
- [ ] TF-IDF trigram — n = 3.
- [ ] Huấn luyện Word2Vec trên dataset — Tạo document embeddings.
- [ ] Tính số chiều và sparsity ratio — Cho từng biểu diễn.
- [ ] Tính cosine similarity — So sánh cặp văn bản cùng lớp và khác lớp.
- [ ] Trực quan hóa t-SNE 2D — Tô màu theo nhãn.
- [ ] Tính silhouette score — Đánh giá khả năng tách lớp.
- [ ] Tổng hợp và lựa chọn biểu diễn cuối cùng
- [ ] Hoàn thiện pipeline Text

## Milestone 14 — Text: Sentence Transformer (Nâng cao)
- [ ] Tạo sentence embeddings — all-MiniLM-L6-v2.
- [ ] So sánh K-Means trên TF-IDF và embeddings — Silhouette score.
- [ ] So sánh Linear SVM — Hiệu năng phân loại giữa hai biểu diễn.
- [ ] Phân tích sự khác biệt về ngữ nghĩa

## Milestone 15 — Final Report & Submission
- [ ] Tổng hợp bảng kết quả của Tabular
- [ ] Tổng hợp bảng kết quả của Text
- [ ] Viết phân tích so sánh và thảo luận — Không chỉ liệt kê kết quả.
- [ ] Kiểm tra lý thuyết và công thức của từng kỹ thuật
- [ ] Kiểm tra toàn bộ score và p-value — Lưu trong biến Python và in kết quả.
- [ ] Kiểm tra tính tái lập và data leakage
- [ ] Hoàn thiện README — Tên, MSSV, dataset, môi trường, build, tài nguyên.
- [ ] Restart kernel và Run All — Tất cả notebook phải chạy sạch.
- [ ] Build Jupyter Book
- [ ] Deploy lên GitHub Pages
- [ ] Kiểm tra website công khai — Hình ảnh, công thức, mục lục, code và outputs.
- [ ] Nộp duy nhất link GitHub Pages lên Moodle
- [ ] Chuẩn bị vấn đáp cuối kỳ — Giải thích thuật toán, thống kê và quyết định thiết kế.