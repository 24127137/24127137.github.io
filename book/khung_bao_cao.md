# Báo cáo khai thác dữ liệu và ứng dụng

## Chương 1. Giới thiệu
### 1.1. Bối cảnh và mục tiêu
### 1.2. Hai bài toán và tập dữ liệu
### 1.3. Thiết kế thực nghiệm chung, phân chia dữ liệu và tiêu chí đánh giá

# Phần I. Khảo sát và tiền xử lý dữ liệu bảng

## Chương 2. Phân tích khám phá dữ liệu (EDA)
### 2.1. Giới thiệu tập dữ liệu và các thuộc tính
### 2.2. Phân tích chất lượng dữ liệu
### 2.3. Phát hiện và xử lý dữ liệu trùng lặp
### 2.4. Phân tích giá trị thiếu và cơ chế thiếu
### 2.5. Phân phối và thống kê mô tả
### 2.6. Tương quan Pearson và Spearman
### 2.7. Khảo sát ngoại lai
### 2.8. Tổng hợp phát hiện và định hướng tiền xử lý

Trọng tâm: liên kết các phát hiện EDA với quyết định tiền xử lý, thay vì liệt kê thống kê riêng lẻ. Phân tích Little MCAR, chỉ báo thiếu theo nhãn, tính tuần hoàn của giờ và phân phối lệch phải của số tiền.

## Chương 3. Xử lý giá trị thiếu
### 3.1. Cơ sở lý thuyết về dữ liệu thiếu
### 3.2. Điền khuyết đặc trưng số
### 3.3. Xử lý đặc trưng tuần hoàn
### 3.4. Thiết kế thực nghiệm che giá trị ngẫu nhiên
### 3.5. So sánh Mean, Median, Mode, KNN và MICE
### 3.6. Điền khuyết đặc trưng phân loại
### 3.7. So sánh khả năng khôi phục danh mục
### 3.8. Đánh giá ảnh hưởng đến mô hình phân loại
### 3.9. Thảo luận và lựa chọn cấu hình

Trọng tâm: RMSE và NRMSE, tác động của k, sự khác biệt giữa mục tiêu tái tạo dữ liệu và dự báo nhãn; lý do dùng Mean, Circular KNN và Mode, đối chiếu với kết quả thực tế.

## Chương 4. Phát hiện và xử lý ngoại lai
### 4.1. Bản chất ngoại lai trong giao dịch
### 4.2. IQR và Z-score
### 4.3. Isolation Forest
### 4.4. LOF và DBSCAN
### 4.5. So sánh số lượng và mức đồng thuận (Jaccard)
### 4.6. Độ nhạy tham số DBSCAN
### 4.7. Biến đổi phân phối bằng KS Statistic
### 4.8. Giá trị dự báo của cờ IQR
### 4.9. Thảo luận và lựa chọn chiến lược

Trọng tâm: phân biệt ngoại lai thống kê và gian lận, giải thích lý do gắn cờ thay vì loại dòng.

## Chương 5. Co giãn và mã hóa đặc trưng
### 5.1. Vai trò của co giãn
### 5.2. Min-Max, Standard và Robust Scaling
### 5.3. Quantile Transformation
### 5.4. Phân tích phương sai bằng Levene
### 5.5. So sánh phân phối sau co giãn
### 5.6. Lựa chọn scaler theo thuộc tính
### 5.7. Mã hóa thời gian sin/cos
### 5.8. One-Hot, Ordinal, Frequency và Target Encoding OOF
### 5.9. Đa cộng tuyến và VIF
### 5.10. So sánh hiệu năng phân loại
### 5.11. Thảo luận và lựa chọn biểu diễn

Trọng tâm: sự đánh đổi giữa thông tin, số chiều, khả năng diễn giải và hiệu năng; phân biệt lựa chọn One-Hot làm biểu diễn cơ sở với kết quả xếp hạng CV.

## Chương 6. Lựa chọn đặc trưng và giảm chiều
### 6.1. Mục tiêu giảm chiều
### 6.2. Feature Selection và Feature Extraction
### 6.3. Filter: ANOVA, Chi-square, Mutual Information
### 6.4. Xếp hạng dựa trên cây: Random Forest và Gradient Boosting
### 6.5. Wrapper: RFE
### 6.6. Thiết kế thực nghiệm lựa chọn số đặc trưng
### 6.7. So sánh hiệu năng và độ ổn định
### 6.8. Phân tích mức độ quan trọng của đặc trưng
### 6.9. PCA
### 6.10. t-SNE
### 6.11. Thảo luận và lựa chọn tập đặc trưng

Trọng tâm: giải thích khác biệt giữa các thứ hạng, đường hiệu năng theo số chiều, phương sai PCA và tín hiệu dự báo Fraud.

## Chương 7. Xử lý mất cân bằng lớp và đánh giá pipeline
### 7.1. Đặc điểm mất cân bằng lớp
### 7.2. Tiêu chí đánh giá
### 7.3. Random Under-sampling
### 7.4. SMOTE
### 7.5. ADASYN
### 7.6. Thực nghiệm trên toàn bộ đặc trưng
### 7.7. Thực nghiệm trên tập đặc trưng đã chọn
### 7.8. Ảnh hưởng của Feature Selection đến Resampling
### 7.9. Khóa cấu hình và đánh giá Holdout
### 7.10. Pipeline và dữ liệu đầu ra
### 7.11. Thảo luận và hạn chế

Trọng tâm: so sánh resampling trước và sau giảm chiều, đọc Macro-F1 cùng Precision, Recall Fraud, AP và ROC-AUC. Phân biệt pipeline đánh giá với dữ liệu xuất fit trên toàn bộ tập.

# Phần II. Khảo sát và tiền xử lý dữ liệu văn bản

## Chương 8. Phân tích khám phá dữ liệu văn bản
### 8.1. Giới thiệu IMDb
### 8.2. Chất lượng dữ liệu và phân bố nhãn
### 8.3. Phân tích độ dài
### 8.4. Mann–Whitney U và hiệu chỉnh Bonferroni
### 8.5. Type–Token Ratio
### 8.6. Word Cloud
### 8.7. Tần suất từ trước và sau lọc
### 8.8. Định luật Zipf
### 8.9. Tổng hợp phát hiện và định hướng

Trọng tâm: phân biệt từ chủ đề và từ cảm xúc; giải thích độ dài, độ đa dạng và phân bố tần suất từ.

## Chương 9. Chuẩn hóa văn bản và Tokenization
### 9.1. Vai trò chuẩn hóa
### 9.2. Pipeline chuẩn hóa
### 9.3. Ảnh hưởng từng bước đến từ vựng
### 9.4. Sự thay đổi độ dài văn bản
### 9.5. Word Tokenization
### 9.6. Sentence Tokenization
### 9.7. Character Tokenization
### 9.8. Subword và BPE
### 9.9. So sánh Vocabulary, OOV và độ dài chuỗi
### 9.10. Thảo luận và lựa chọn chiến lược

Trọng tâm: đánh đổi giữa từ vựng, độ dài và khả năng bao phủ; phân biệt tokenizer được khảo sát với tokenizer thực sự dùng trong vector hóa.

## Chương 10. Lọc từ và chuẩn hóa hình thái
### 10.1. Vai trò Stop Words
### 10.2. Danh sách mặc định và tùy chỉnh
### 10.3. Từ phủ định và từ chỉ mức độ
### 10.4. Mutual Information
### 10.5. Đánh giá giả thuyết về Stop Words
### 10.6. Porter và Snowball Stemming
### 10.7. WordNet Lemmatization và POS Tagging
### 10.8. Vocabulary Collision
### 10.9. So sánh số chiều, bộ nhớ và thời gian
### 10.10. So sánh hiệu năng phân loại
### 10.11. Thảo luận và lựa chọn cấu hình

Trọng tâm: bảo toàn sắc thái cảm xúc, chi phí biến đổi và lý do giữ Baseline trong thực nghiệm hình thái; không đồng nhất cấu hình tốt nhất của thực nghiệm riêng với pipeline cuối.

## Chương 11. Biểu diễn và vector hóa văn bản
### 11.1. Bài toán biểu diễn vector
### 11.2. Bag of Words
### 11.3. TF-IDF
### 11.4. Unigram, Bigram và Trigram
### 11.5. Word2Vec và Mean Pooling
### 11.6. Thiết kế thực nghiệm
### 11.7. Số chiều và độ thưa
### 11.8. Cosine Similarity và Silhouette
### 11.9. Trực quan hóa không gian đặc trưng
### 11.10. So sánh hiệu năng phân loại
### 11.11. Thảo luận và lựa chọn biểu diễn

Trọng tâm: trọng số từ, ngữ cảnh cục bộ, chi phí N-gram, CSR, sự khác biệt giữa cấu trúc hình học và hiệu năng phân loại.

## Chương 12. Biểu diễn ngữ nghĩa với Sentence Transformer
### 12.1. Hạn chế của biểu diễn từ vựng
### 12.2. Sentence Embedding
### 12.3. MiniLM
### 12.4. Thiết kế thực nghiệm với TF-IDF
### 12.5. Tương đồng ngữ nghĩa
### 12.6. Khả năng phân cụm
### 12.7. Hiệu năng phân loại cảm xúc
### 12.8. Thảo luận sự đánh đổi
### 12.9. Tổng hợp pipeline văn bản

Trọng tâm: phân biệt mục tiêu phân cụm, tương đồng ngữ nghĩa và dự báo cảm xúc; so sánh trong cùng thiết kế mẫu.

## Chương 13. Tổng kết và thảo luận chung
### 13.1. Tổng hợp dữ liệu bảng
### 13.2. Tổng hợp dữ liệu văn bản
### 13.3. So sánh đặc điểm tiền xử lý hai loại dữ liệu
### 13.4. Bài học lựa chọn kỹ thuật và tiêu chí
### 13.5. Hạn chế thực nghiệm
### 13.6. Hướng phát triển
### 13.7. Kết luận

---

## Quy ước biên soạn (ghi chú, không thuộc nội dung báo cáo)

- Mỗi chương triển khai theo mạch: vấn đề, lý thuyết và công thức cần thiết, thiết kế thực nghiệm, so sánh, diễn giải, quyết định.
- Dùng heading cho mục chính; chữ đậm cho nhãn kết quả hoặc quyết định; văn bản thường cho phân tích. Ưu tiên đoạn văn, bảng tổng hợp chọn lọc và hình có giá trị giải thích.
- Không sao chép code hay toàn bộ output; chỉ trích số liệu có giá trị cho lập luận. Phân biệt kết quả đo được và giả thuyết giải thích.
- Nguồn chính: `01_EDA_tabular(1).ipynb` (chương 2); `02_preprocessing_tabular(3).ipynb` (chương 3–7); `03_text_preprocessing(4).ipynb` (chương 8–12). Chương 1 và 13 tổng hợp cả ba. `report.md` là tài liệu tham khảo cũ, không dùng để thay thế kết quả mới.
- Khi viết chi tiết, đối chiếu output thực tế; một số markdown của notebook bảng vẫn ghi cần cập nhật sau khi chạy. Không mặc định kết quả từ báo cáo cũ là kết quả hiện tại.
