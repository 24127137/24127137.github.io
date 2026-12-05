# Báo cáo khai thác dữ liệu và ứng dụng

**Họ và tên:** Nguyễn Thanh Trúc  
**MSSV:** 24127137

# Chương 1. Giới thiệu

## 1.1. Bối cảnh và mục tiêu

Tiền xử lý là bước chuyển dữ liệu thu thập được thành biểu diễn phù hợp với thuật toán khai thác dữ liệu. Chất lượng của biểu diễn phụ thuộc không chỉ vào việc loại bỏ lỗi mà còn vào khả năng duy trì thông tin liên quan đến nhiệm vụ dự báo. Một phép biến đổi có thể giảm số chiều hoặc làm dữ liệu đồng nhất hơn nhưng đồng thời làm mất tín hiệu quan trọng. Vì vậy, nghiên cứu này khảo sát các kỹ thuật tiền xử lý bằng cả thống kê mô tả và thực nghiệm phân loại, thay vì lựa chọn phương pháp chỉ dựa trên đặc tính lý thuyết.

## 1.2. Hai bài toán nghiên cứu

Bài toán thứ nhất sử dụng dữ liệu giao dịch để phát hiện gian lận. Dữ liệu chứa cả thuộc tính số và danh mục, có giá trị thiếu, giao dịch trùng, ngoại lai và mất cân bằng nhãn nghiêm trọng. Bài toán thứ hai sử dụng đánh giá phim IMDb để phân loại cảm xúc tích cực và tiêu cực. Khó khăn chính ở đây là nhiễu văn bản, từ vựng lớn và sự phụ thuộc của cảm xúc vào ngữ cảnh. Hai bài toán cùng là phân loại nhị phân nhưng đòi hỏi những chiến lược biểu diễn khác nhau.

## 1.3. Phương pháp thực nghiệm chung

Quy trình nghiên cứu bắt đầu bằng EDA để xác định vấn đề, tiếp theo là khảo sát nhiều kỹ thuật trên cùng điều kiện đánh giá, lựa chọn cấu hình và đánh giá trên tập giữ lại. Dữ liệu giao dịch được chia theo `User_ID` nhằm tránh việc một người dùng xuất hiện đồng thời trong tập học và tập đánh giá. Văn bản được chia phân tầng theo nhãn sau khi xử lý trùng nội dung chuẩn hóa. Các tham số tiền xử lý phục vụ mô hình phải được học trên tập huấn luyện, sau đó áp dụng lên dữ liệu validation hoặc test.

Với mỗi lớp $c$, Precision và Recall lần lượt đo tỷ lệ dự đoán đúng trong số dự đoán thuộc lớp đó và tỷ lệ nhận diện đúng trong số mẫu thực tế thuộc lớp đó. Macro-F1 cho các lớp trọng số bằng nhau:

$$P_c=\frac{TP_c}{TP_c+FP_c},\qquad R_c=\frac{TP_c}{TP_c+FN_c},\qquad F1_{macro}=\frac{1}{C}\sum_{c=1}^C\frac{2P_cR_c}{P_c+R_c}.$$

Average Precision (AP) tổng hợp Precision theo mức tăng Recall, $AP=\sum_k(R_k-R_{k-1})P_k$. ROC-AUC đo khả năng xếp một mẫu dương cao hơn một mẫu âm. Với lớp hiếm, AP có mức tham chiếu ngẫu nhiên gần tỷ lệ lớp dương, nên giúp đặt kết quả vào đúng bối cảnh. Macro-F1 được dùng làm tiêu chí lựa chọn chính trong các thực nghiệm hiện tại; riêng phát hiện gian lận cần đọc thêm Recall và AP để đánh giá khả năng phát hiện lớp hiếm.

![Quy trình nghiên cứu từ EDA đến đánh giá mô hình](./img/workflow.png)

# Phần I. Dữ liệu bảng

# Chương 2. Phân tích khám phá dữ liệu

## 2.1. Giới thiệu tập dữ liệu và chất lượng dữ liệu

Tập gốc gồm 51.000 dòng và 12 cột. `Transaction_ID` xác định giao dịch, `User_ID` xác định người dùng; nhãn `Fraudulent` nhận giá trị 0 hoặc 1. Năm biến số mô tả số tiền, giờ, lịch sử gian lận, tuổi tài khoản và số giao dịch trong 24 giờ. Bốn biến danh mục mô tả loại giao dịch, thiết bị, địa điểm và phương thức thanh toán. Hai mã định danh phục vụ truy vết và chia nhóm, không được sử dụng trực tiếp như đặc trưng dự báo.

## 2.2. Dữ liệu trùng lặp

Có 881 bản sao hoàn toàn và 119 mã giao dịch còn lặp sau khi bỏ các bản sao này. Sự khác biệt giữa các dòng cùng mã chỉ nằm ở thiết bị và phương thức thanh toán. Sau khi coi các giá trị đại diện chưa biết là thiếu, không có trường hợp hai giá trị đã biết mâu thuẫn. Do đó, nghiên cứu ưu tiên giữ dòng chứa nhiều thông tin hợp lệ hơn, với điểm đầy đủ $s_i=\sum_{j\in C}\mathbf{1}(x_{ij}\text{ đã biết})$. Nếu hòa, giữ dòng xuất hiện trước. Cách xử lý này bảo toàn một bản ghi nguồn thay vì ghép các trường thành một bản ghi mới.

Kết quả còn 50.000 giao dịch duy nhất, gồm 2.460 Fraud (4,92%). Tỷ lệ này cho thấy Accuracy có thể đạt 95,08% ngay cả khi dự đoán toàn bộ là Non-Fraud. Vì thế, đánh giá cần tập trung thêm vào lớp gian lận.

## 2.3. Giá trị thiếu và cơ chế thiếu

Năm cột có giá trị thiếu với tỷ lệ xấp xỉ 5%. Hai biến số là số tiền và giờ giao dịch; ba biến danh mục là thiết bị, địa điểm và phương thức thanh toán. Tỷ lệ thiếu tương đối đồng đều theo loại giao dịch, nhưng sự đồng đều về tỷ lệ không đủ để xác định cơ chế thiếu.

![Ma trận giá trị thiếu và tỷ lệ thiếu theo loại giao dịch](./img/missing.png)

MCAR mô tả trường hợp xác suất thiếu độc lập với dữ liệu; MAR cho phép xác suất thiếu phụ thuộc vào thông tin quan sát được; MNAR cho phép sự phụ thuộc vào chính thông tin chưa quan sát. Kiểm định Little đánh giá giả thuyết MCAR bằng cách nhóm các quan sát theo mẫu thiếu, ước lượng trung bình và hiệp phương sai bằng EM, rồi tổng hợp khoảng cách Mahalanobis giữa trung bình nhóm và trung bình chung:

$$D^2=\sum_g n_g(\bar x_{g,o}-\hat\mu_o)^T\hat\Sigma_{oo}^{-1}(\bar x_{g,o}-\hat\mu_o).$$

Trên năm biến số của tập gốc, thống kê đạt 13,319 với 11 bậc tự do và p = 0,273. Sau loại trùng, p tăng lên 0,357. Cả hai đều chưa bác bỏ MCAR ở mức 5%, tạo cơ sở khảo sát phương pháp che ngẫu nhiên khi đánh giá điền khuyết. Tuy nhiên, kết quả chỉ áp dụng cho nhóm biến số được kiểm định và còn chịu ảnh hưởng của sự phụ thuộc giữa giao dịch cùng người dùng.

Ở nhóm biến danh mục, kiểm định Chi-square trên chỉ báo thiếu cho thấy `Device_Used` thiếu ở 6,06% Fraud so với 4,79% Non-Fraud. Sau hiệu chỉnh Bonferroni cho năm kiểm định, p = 0,0195. Điều này tạo động lực thử hai cách xử lý: thay giá trị thiếu bằng danh mục phổ biến hoặc giữ trạng thái thiếu thành danh mục riêng.

## 2.4. Phân phối và tương quan

Số tiền có trung bình 2.997,15, trung vị 2.523,43 và skewness 8,44. Khoảng cách giữa trung bình và trung vị cùng đuôi phải dài cho thấy một số giao dịch lớn ảnh hưởng đáng kể lên thống kê trung tâm. Bốn biến còn lại có skewness gần 0 và excess kurtosis khoảng -1,2. Kiểm định D’Agostino–Pearson kết hợp độ lệch và độ nhọn ($K^2=Z_{skew}^2+Z_{kurt}^2$); kết quả mô tả trong notebook cho thấy cả năm biến bác bỏ giả thuyết chuẩn. Với dữ liệu lớn và biến đếm rời rạc, điều này không nhất thiết đòi hỏi biến đổi về phân phối chuẩn.

![Histogram phân phối các đặc trưng số](./img/tabular_distribution.png)

Pearson đo liên hệ tuyến tính, còn Spearman đo liên hệ đơn điệu thông qua thứ hạng. Với ngưỡng sàng lọc $|r|>0,7$, notebook không tìm thấy cặp đặc trưng số tương quan mạnh trong từng lớp. Việc loại biến dựa đơn thuần vào tương quan vì thế chưa có cơ sở; các phương pháp lựa chọn đặc trưng dựa trên nhãn sẽ được khảo sát ở chương 6.

![Ma trận tương quan Pearson và Spearman theo lớp](./img/tabular_correlation.png)

## 2.5. Ngoại lai và định hướng tiền xử lý

Boxplot sau Min-Max cho thấy số tiền tập trung trong vùng nhỏ, trong khi các điểm cực trị nằm xa phần trung tâm. Quy tắc IQR gắn cờ 500 giao dịch, tương ứng 1% tập sạch, tất cả do số tiền. Giao dịch có số tiền lớn vẫn có thể hợp lệ; do đó chiến lược phù hợp để khảo sát là giữ dữ liệu và bổ sung dấu hiệu bất thường. Các phát hiện khác dẫn đến việc thử Mean và Median cho số tiền, mã hóa chu kỳ cho giờ, Robust Scaling cho biến lệch mạnh và đánh giá riêng lớp Fraud.

![Boxplot các đặc trưng số sau Min-Max phục vụ EDA](./img/tabular_eda_boxplot.png)

# Chương 3. Xử lý giá trị thiếu

## 3.1. Thiết kế thực nghiệm

Tập sạch được chia thành development 40.693 và holdout 9.307 giao dịch theo nhóm người dùng. Development tiếp tục chia thành train 32.554 và validation 8.139 giao dịch. Holdout dành cho đánh giá cấu hình đã khóa. Phép khảo sát điền khuyết số che ngẫu nhiên 10% ô đã quan sát trong development; các phương pháp dùng chung mặt nạ gồm 19.942 ô. Cách thiết kế này cho phép so sánh trực tiếp dự đoán với giá trị đã biết.

## 3.2. Phương pháp điền khuyết số và giờ tuần hoàn

Mean tối thiểu hóa tổng sai số bình phương khi dùng một hằng số thay thế; Median tối thiểu hóa tổng sai số tuyệt đối và ít nhạy với cực trị. Mode dùng giá trị xuất hiện nhiều nhất, phù hợp hơn với biến rời rạc hoặc danh mục. KNN dự đoán từ các quan sát tương tự, sử dụng khoảng cách Euclid hiệu chỉnh theo số tọa độ quan sát chung $J$:

$$d(x,z)=\sqrt{\frac{p}{|J|}\sum_{j\in J}(x_j-z_j)^2},\qquad \hat x_j=\frac{\sum_{i\in N_k}w_ix_{ij}}{\sum_{i\in N_k}w_i}.$$

KNN dùng trọng số nghịch đảo khoảng cách sau chuẩn hóa; MICE ước lượng luân phiên từng biến từ các biến còn lại. Notebook dùng IterativeImputer với năm lần điền, tối đa năm vòng mỗi lần và lấy trung bình dự đoán. MICE có khả năng khai thác quan hệ đa biến nhưng đòi hỏi các biến quan sát chứa thông tin hữu ích về biến bị thiếu.

Giờ giao dịch không phù hợp với khoảng cách tuyến tính qua nửa đêm. Trung bình tuần hoàn được tính bằng $\bar h=[24\arg(\sum_i e^{2\pi \mathrm{i}h_i/24})/(2\pi)]\bmod 24$. KNN tuần hoàn điền hai tọa độ sin/cos rồi dùng atan2 để phục hồi giờ, nhờ đó 23 giờ và 0 giờ được xem là gần nhau.

## 3.3. So sánh chất lượng điền khuyết

RMSE gộp dễ bị số tiền chi phối vì độ lớn của nó vượt xa giờ và biến đếm. Để so sánh công bằng hơn, NRMSE chuẩn hóa sai số từng biến bằng độ lệch chuẩn rồi lấy trung bình:

$$RMSE_j=\sqrt{\frac{1}{|M_j|}\sum_{i\in M_j}e_{ij}^2},\qquad NRMSE=\frac1p\sum_j\frac{RMSE_j}{s_j}.$$

Riêng giờ dùng sai số tuần hoàn $e=(\hat h-h+12)\bmod24-12$ và thang phân tán tuần hoàn. Kết quả Mean có NRMSE 0,9870, Median 0,9893, Median kết hợp Circular Mean 0,9889. MICE đạt 1,0663; KNN giảm từ 1,1964 tại k=3 xuống 1,1072 tại k=10. Mode đạt 2,6596, kém nhất.

Mean đạt kết quả tốt dù số tiền lệch mạnh, phù hợp với mục tiêu sai số bình phương. KNN cải thiện khi tăng số hàng xóm, có thể do trung bình nhiều quan sát giảm biến động dự đoán. Việc các phương pháp phức tạp không vượt Mean gợi ý quan hệ giữa các biến chưa đủ hữu ích để phục hồi giá trị thiếu trong thiết kế này. NRMSE gần 1 cũng cho thấy sai số còn lớn so với độ phân tán tự nhiên.

![So sánh RMSE và NRMSE của các phương pháp điền khuyết](./img/tabular_imputation_comparison.png)

## 3.4. Điền khuyết danh mục và đánh giá downstream

Mode giữ danh mục phổ biến, Random Sampling lấy theo phân phối thực nghiệm, KNN Classifier và Random Forest dự đoán danh mục từ các thuộc tính còn lại. Nhãn Fraud và mã định danh không tham gia dự đoán danh mục. Che 10% giá trị đã biết trong validation, đánh giá bằng Accuracy và Macro-F1 để tránh ưu tiên quá mức danh mục phổ biến.

Random Sampling đạt Macro-F1 0,3627 cho thiết bị; Random Forest đạt 0,1474 cho địa điểm và 0,2685 cho phương thức thanh toán. Địa điểm có tám mức nhưng Accuracy tốt nhất chỉ 14,77%, gần mốc dự đoán đều 12,5%. Điều này cho thấy việc khôi phục đúng danh mục khá khó. Mode thường có Macro-F1 thấp vì chỉ tập trung vào một mức.

Khôi phục đúng danh mục và cải thiện dự báo Fraud là hai mục tiêu khác nhau. Thử nghiệm downstream so sánh Mode với Unknown bằng Logistic Regression có trọng số lớp. Mode đạt F1 Fraud 0,0766 và AP 0,0463; Unknown nhỉnh hơn với 0,0786 và 0,0471. Chênh lệch nhỏ so với mức AP tham chiếu 0,0457 của validation. Pipeline vẫn giữ Mode như cấu hình cơ sở đơn giản; đây là lựa chọn thiết kế, không phải phương pháp thắng downstream.

## 3.5. Cấu hình được sử dụng

Nghiên cứu sử dụng Mean cho số tiền, Circular KNN k=5 có trọng số khoảng cách cho giờ và Mode cho danh mục. Kết quả tổng hợp chưa xác định k=5 tối ưu riêng cho giờ; lựa chọn này ưu tiên biểu diễn tuần hoàn. Sau điền, 10.059 ô thiếu trên development được xử lý hết mà không làm mất giao dịch. Bộ dữ liệu đầy đủ là đầu vào của bước khảo sát ngoại lai.

# Chương 4. Phát hiện và xử lý ngoại lai

## 4.1. Các phương pháp phát hiện

IQR phát hiện điểm nằm ngoài $[Q_1-1,5IQR,Q_3+1,5IQR]$, trong khi Z-score sử dụng ngưỡng $|(x-\mu)/\sigma|>3$. IQR dựa trên phần trung tâm phân phối nên ít bị cực trị làm dịch chuyển ngưỡng. Isolation Forest cô lập điểm bằng phân hoạch ngẫu nhiên; điểm có đường đi ngắn nhận điểm bất thường lớn, $s(x)=2^{-E[h(x)]/c(n)}$. LOF so sánh mật độ địa phương của một điểm với hàng xóm, còn DBSCAN xem những điểm không kết nối được vào cụm mật độ là nhiễu. Các phương pháp đa biến sử dụng dữ liệu đã Robust Scaling và tọa độ giờ tuần hoàn.

## 4.2. So sánh kết quả và độ nhạy

IQR và Z-score cùng gắn cờ 412 giao dịch development; DBSCAN gắn cờ 420. Isolation Forest ở contamination 1%, 5%, 10% lần lượt gắn cờ 407, 2.035 và 4.070 giao dịch. LOF với k=10, 20, 50 đều gắn cờ 2.035 do contamination cố định 5%. Vì vậy, số lượng ngoại lai của IF và LOF chịu ảnh hưởng trực tiếp bởi tham số; không thể xem số lượng nhiều hơn là khả năng phát hiện tốt hơn.

Mức đồng thuận được đo bằng Jaccard $J(A,B)=|A\cap B|/|A\cup B|$. Với DBSCAN, bán kính được xác định từ phân vị khoảng cách hàng xóm thứ k. Khi min_samples=10 và phân vị tăng từ 90 lên 97,5, eps tăng từ 0,3980 lên 0,4484; số điểm nhiễu giảm từ 487 xuống 413 và Jaccard với IQR tăng từ 0,8460 lên 0,9976. Cấu hình phân vị 95% tạo năm cụm và Jaccard 0,9810. Xu hướng này phù hợp với cơ chế DBSCAN: tăng bán kính làm điều kiện kết nối mật độ dễ thỏa mãn, giảm số điểm bị tách khỏi cụm.

![So sánh tập ngoại lai và độ nhạy DBSCAN](./img/tabular_outlier_sensitivity.png)

## 4.3. Ảnh hưởng của loại ngoại lai lên phân phối

Thống kê KS đo chênh lệch lớn nhất giữa hai hàm phân phối tích lũy thực nghiệm, $D=\sup_x|\hat F_{before}(x)-\hat F_{after}(x)|$. Vì tập sau lọc là tập con của tập trước lọc, trọng tâm phân tích là độ lớn D thay vì diễn giải p-value như hai mẫu độc lập. IQR, Z-score và DBSCAN có D lớn nhất 0,0101 ở số tiền; IF 10% đạt D=0,0292 ở số giao dịch 24 giờ. IQR tác động rất ít đến các biến còn lại (D không quá 0,0004). Việc lọc mạnh hơn có thể làm thay đổi cấu trúc dữ liệu mà không chắc đem lại lợi ích dự báo.

## 4.4. Lựa chọn chiến lược và giá trị dự báo

Pipeline giữ toàn bộ giao dịch và tạo `IQR_Outlier` bằng chỉ báo có ít nhất một biến tuyến tính vượt hàng rào IQR. Trên train, cờ được tạo OOF từ các hàng rào học trong từng fold. Tỷ lệ Fraud của nhóm ngoại lai là 6,74% (23/341), cao hơn 4,98% của nhóm còn lại. Khi bổ sung cờ, Macro-F1 tăng từ 0,3782 lên 0,3799 nhưng AP giảm nhẹ từ 0,0516 xuống 0,0515. Cờ có khả năng mô tả một nhóm rủi ro nhỏ, song tác động trung bình lên mô hình còn hạn chế. Lý do giữ IQR là tính đơn giản, mức đồng thuận cao với DBSCAN và khả năng giữ lại những giao dịch cực trị thay vì xóa chúng.

# Chương 5. Co giãn và mã hóa đặc trưng

## 5.1. So sánh các phương pháp co giãn

Min-Max đưa giá trị vào thang [0,1] trên tập fit; Standard Scaling dùng trung bình và độ lệch chuẩn; Robust Scaling dùng trung vị và IQR:

$$x'_{minmax}=\frac{x-x_{min}}{x_{max}-x_{min}},\quad x'_{standard}=\frac{x-\mu}{\sigma},\quad x'_{robust}=\frac{x-Q_2}{Q_3-Q_1}.$$

Ba phép biến đổi là affine, bảo toàn thứ tự và hình dạng tương đối. Quantile Transform ánh xạ theo phân vị thực nghiệm, $x'_{uniform}=\hat F(x)$ hoặc $x'_{normal}=\Phi^{-1}(\hat F(x))$, với 500 quantile trong thực nghiệm. Phương pháp này thay đổi khoảng cách giữa quan sát, có thể làm giảm ảnh hưởng đuôi dài nhưng các biến đếm vẫn có nhiều giá trị trùng.

## 5.2. Kiểm định Levene và phân tích trực quan

Levene kiểm tra giả thuyết phương sai giữa Fraud và Non-Fraud bằng nhau. Phiên bản dùng trung vị xét $z_{ij}=|x_{ij}-\tilde x_i|$ rồi so sánh trung bình độ lệch giữa các nhóm:

$$W=\frac{N-g}{g-1}\frac{\sum_i n_i(\bar z_i-\bar z)^2}{\sum_i\sum_j(z_{ij}-\bar z_i)^2}.$$

Khi áp dụng phép affine $ax+b$, tử và mẫu cùng nhân $a^2$, nên W không đổi. Kết quả dữ liệu gốc, Min-Max, Standard, Robust và Quantile Uniform đều có 0/4 biến với p dưới 0,05; Quantile Normal có 1/4. Do đó Levene giúp khảo sát quan hệ phương sai giữa lớp, không phải tiêu chí xếp hạng scaler. Violin plot bổ sung góc nhìn về mật độ, mức tập trung và tác động của cực trị.

![Violin plot trước và sau các phương pháp co giãn](./img/tabular_scaling_violin.png)

Robust được dùng cho số tiền để hạn chế sự nén phần trung tâm bởi cực trị; Min-Max dùng cho tuổi tài khoản và hai biến đếm có miền hữu hạn. Đây là lựa chọn dựa trên đặc điểm dữ liệu, không phải kết quả một cuộc so sánh F1 giữa các scaler.

## 5.3. Mã hóa chu kỳ

Giờ được chuyển thành hai tọa độ $\sin(2\pi h/24)$ và $\cos(2\pi h/24)$. Khoảng cách giữa 23 và 0 giờ cũng như giữa 0 và 1 giờ đều bằng khoảng 0,2611, thay vì 23 và 1 như biểu diễn tuyến tính. Nhờ đó mô hình sử dụng khoảng cách phù hợp hơn với tính chất thời gian.

![Mã hóa giờ giao dịch trên đường tròn đơn vị](./img/tabular_cyclic_hour.png)

## 5.4. Mã hóa danh mục

One-Hot tạo biến chỉ báo $x_c=\mathbf1(C=c)$; Ordinal gán mã nguyên, Frequency dùng $n_c/n$. Ordinal có thể tạo thứ tự nhân tạo cho danh mục không có thứ bậc, còn Frequency có thể gộp các danh mục cùng tần suất. Target Encoding sử dụng tỷ lệ Fraud có làm trơn:

$$TE(c)=\frac{n_c\bar y_c+20\bar y}{n_c+20}.$$

Target Encoding được thực hiện OOF theo nhóm người dùng để tránh dùng nhãn của chính dòng đang mã hóa. Binary Encoding có thể giảm chiều nhưng được bỏ qua vì số mức lớn nhất chỉ là tám. Bốn biến danh mục có 5, 3, 8 và 4 mức; One-Hot bỏ một mức tham chiếu mỗi biến tạo 16 cột, các phương pháp còn lại tạo bốn cột.

## 5.5. Đa cộng tuyến và đánh giá phân loại

VIF được định nghĩa $VIF_j=1/(1-R_j^2)$, với $R_j^2$ từ hồi quy cột j theo các cột còn lại. One-Hot có VIF tối đa 1,6294; ba phương pháp còn lại có VIF gần 1. Không cột nào vượt ngưỡng 5 trong khối mã hóa, nên việc tăng số chiều của One-Hot không đi kèm đa cộng tuyến nghiêm trọng theo phép đo này.

Logistic Regression ước lượng $P(y=1|x)=1/(1+e^{-(w^Tx+b)})$ với trọng số lớp $w_c=N/(2N_c)$. So sánh dùng cùng năm fold StratifiedGroupKFold, học tiền xử lý riêng trong phần fit của từng fold.

| Encoding | Macro-F1 CV | AP CV |
|---|---:|---:|
| Target OOF | 0,3831 ± 0,0074 | 0,0508 |
| Frequency | 0,3820 ± 0,0054 | 0,0508 |
| Ordinal | 0,3819 ± 0,0041 | 0,0526 |
| One-Hot | 0,3799 ± 0,0096 | 0,0515 |

Target OOF đứng đầu theo Macro-F1 nhưng chỉ hơn One-Hot 0,0032, nhỏ so với độ biến động giữa các fold. Ordinal lại có AP cao nhất. Với số mức danh mục thấp, One-Hot có lợi thế diễn giải từng mức và cung cấp đặc trưng không âm cho Chi-square. Do đó One-Hot được sử dụng trong các bước tiếp theo, với tổng cộng 23 chiều gồm sáu biến số, một cờ IQR và 16 biến chỉ báo. Các kết quả phân loại cuối thuộc biểu diễn One-Hot.

# Chương 6. Lựa chọn đặc trưng và giảm chiều

## 6.1. Cơ sở phương pháp

Feature Selection giữ một tập con của các đặc trưng ban đầu, thuận tiện diễn giải. Feature Extraction tạo tọa độ mới bằng phép biến đổi, có thể giữ cấu trúc tổng thể trong số chiều thấp hơn. Nghiên cứu khảo sát cả hai nhưng chọn đầu vào mô hình bằng Feature Selection.

ANOVA F-test xếp biến số theo tỷ lệ biến thiên giữa lớp và trong lớp:

$$F=\frac{\sum_c n_c(\bar x_c-\bar x)^2/(g-1)}{\sum_c\sum_{i\in c}(x_i-\bar x_c)^2/(N-g)}.$$

Chi-square đánh giá khối One-Hot và cờ IQR không âm bằng $\chi^2=\sum_c(O_c-E_c)^2/E_c$; hai nhóm được hợp nhất theo p-value. Mutual Information đo mức phụ thuộc với nhãn, $I(X;Y)=\sum_{x,y}p(x,y)\log[p(x,y)/(p(x)p(y))]$ đối với biến rời rạc. Random Forest và Gradient Boosting dùng mức giảm impurity có trọng số; RFE loại dần đặc trưng có hệ số Logistic Regression ít quan trọng nhất. Các kỹ thuật này đo những khía cạnh khác nhau nên thứ hạng không nhất thiết giống nhau.

## 6.2. Thiết kế và kết quả thực nghiệm

Mỗi fold học lại tiền xử lý và bộ xếp hạng trên phần fit, khảo sát từ 1 đến 22 đặc trưng; baseline giữ 23. Chọn cấu hình theo Macro-F1 trung bình, AP là tiêu chí phụ. Độ lệch chuẩn giữa năm fold phản ánh mức biến động của kết quả.

| Phương pháp | Số chiều | Macro-F1 CV | AP CV |
|---|---:|---:|---:|
| RFE | 1 | 0,4964 ± 0,0037 | 0,0503 |
| ANOVA + Chi-square | 1 | 0,4303 ± 0,1520 | 0,0510 |
| Gradient Boosting | 1 | 0,4234 ± 0,0036 | 0,0521 |
| Random Forest | 1 | 0,4234 ± 0,0036 | 0,0521 |
| Mutual Information | 5 | 0,4139 ± 0,0434 | 0,0532 |
| Toàn bộ | 23 | 0,3799 ± 0,0096 | 0,0515 |

![Đường cong Macro-F1 theo số lượng đặc trưng](./img/tabular_feature_selection_cv.png)

RFE một chiều có Macro-F1 cao nhất và biến động thấp. ANOVA + Chi-square có độ lệch chuẩn lớn, phản ánh độ nhạy với các fold. Mutual Information năm chiều đạt AP tốt nhất, cho thấy kết luận về phương pháp tốt nhất phụ thuộc thước đo. AP của mọi cấu hình đều gần tỷ lệ Fraud train 5%, nên mức tăng Macro-F1 cần được xem cùng khả năng phát hiện lớp hiếm.

## 6.3. Thứ hạng và lựa chọn đặc trưng

Hai biến địa điểm Chicago và Seattle có p-value đơn biến thấp nhất; Random Forest và Gradient Boosting đặt số tiền ở vị trí đầu; Mutual Information ưu tiên sin của giờ. Những kết quả này lần lượt phản ánh liên hệ đơn biến, lợi ích chia nút và sự phụ thuộc thông tin. RFE chọn `IQR_Outlier` và đạt Macro-F1 0,4976 trên validation. Một cờ nhị phân giúp mô hình dễ diễn giải nhưng chỉ tạo hai mức điểm rủi ro. Việc lựa chọn này tuân theo tiêu chí CV hiện tại; chương sau xem xét liệu nó có đáp ứng mục tiêu phát hiện gian lận hay không.

## 6.4. PCA và t-SNE

PCA tìm các hướng trực giao có phương sai lớn nhất thông qua $\Sigma v_i=\lambda_i v_i$. Tỷ lệ phương sai tích lũy của k thành phần là $R_k=\sum_{i=1}^k\lambda_i/\sum_{i=1}^d\lambda_i$. Hai thành phần đầu giữ 60,85% phương sai (PC1 54,63%; PC2 6,22%). Để giữ 95% cần 17 thành phần, giảm khoảng 26% so với 23 chiều. Kết quả cho thấy phương sai tập trung vào hướng đầu nhưng vẫn phân bố đáng kể trên nhiều hướng khác.

 t-SNE mô hình hóa độ tương đồng lân cận bằng các phân phối $P,Q$ rồi tối ưu $KL(P\|Q)=\sum_{ij}p_{ij}\log(p_{ij}/q_{ij})$. Thực nghiệm dùng 1.500 giao dịch train, perplexity 30. PCA và t-SNE hỗ trợ quan sát cấu trúc dữ liệu từ hai góc nhìn: phương sai toàn cục và lân cận cục bộ. Trong pipeline này, chúng được dùng cho khảo sát thay vì thay thế tập đặc trưng đã chọn.

![Phương sai tích lũy PCA và trực quan hóa PCA, t-SNE](./img/tabular_pca_tsne.png)

# Chương 7. Mất cân bằng lớp và đánh giá pipeline

## 7.1. Các phương pháp cân bằng

Train có 30.926 Non-Fraud và 1.628 Fraud; validation có 7.767 Non-Fraud và 372 Fraud. Random Under-sampling giảm lớp đa số xuống bằng lớp thiểu số, tiết kiệm tính toán nhưng bỏ nhiều thông tin. SMOTE nội suy giữa một mẫu thiểu số và hàng xóm cùng lớp:

$$x_{new}=x_i+\lambda(x_j-x_i),\qquad \lambda\sim U(0,1).$$

ADASYN phân bổ nhiều mẫu tổng hợp hơn quanh các điểm thiểu số có nhiều hàng xóm đa số. Nếu $r_i=\Delta_i/k$, tỷ lệ mẫu sinh tại điểm i tỷ lệ với $r_i/\sum_jr_j$. Hai kỹ thuật mở rộng dữ liệu thay vì bỏ mẫu, nhưng nội suy trên One-Hot có thể sinh tọa độ trung gian không tương ứng danh mục thực. Trong nghiên cứu, các tọa độ này được dùng như giá trị số cho mô hình.

## 7.2. So sánh trước và sau lựa chọn đặc trưng

Các phép cân bằng chỉ áp dụng trên train, validation giữ tỷ lệ Fraud tự nhiên. SMOTE cân bằng chính xác hai lớp; ADASYN tạo tỷ lệ gần 50%; Undersampling giữ 1.628 mẫu mỗi lớp.

| Tập đặc trưng | Phương pháp | Precision Fraud | Recall Fraud | Macro-F1 | AP | ROC-AUC |
|---|---|---:|---:|---:|---:|---:|
| 23 chiều | Baseline | 0,0436 | 0,4570 | 0,3760 | 0,0459 | 0,4915 |
| 23 chiều | SMOTE | 0,0465 | 0,4624 | 0,3898 | 0,0472 | 0,4992 |
| 23 chiều | ADASYN | 0,0480 | 0,4489 | 0,4018 | 0,0473 | 0,5012 |
| 23 chiều | Undersampling | 0,0486 | 0,5134 | 0,3805 | 0,0469 | 0,5069 |
| 1 chiều | Cả bốn phương pháp | 0,0704 | 0,0134 | 0,4976 | 0,0460 | 0,5025 |

![So sánh Recall, Macro-F1 và AP trước và sau lựa chọn đặc trưng](./img/tabular_resampling_comparison.png)

Trên toàn bộ đặc trưng, ADASYN có Macro-F1 và AP cao nhất, trong khi Undersampling nhận diện nhiều Fraud nhất (khoảng 191/372). Vì Precision chỉ gần 5%, việc tăng Recall đi kèm số lượng cảnh báo sai lớn. SMOTE cải thiện cả Macro-F1 và AP so với baseline nhưng mức tăng nhỏ. Như vậy nếu chọn riêng trong không gian 23 chiều theo tiêu chí hiện tại thì ADASYN đứng đầu; nếu ưu tiên Recall thì Undersampling đáng được khảo sát thêm.

Sau RFE, mọi kỹ thuật cho cùng kết quả tại độ chính xác báo cáo. Lý do có thể giải thích từ cấu trúc đầu vào: chỉ còn cờ nhị phân, nên số kiểu quan sát rất hạn chế; nội suy khó bổ sung thông tin phân biệt thực sự. Macro-F1 tăng nhưng Recall giảm còn 1,34%, chỉ phát hiện khoảng năm Fraud. Sự cải thiện chủ yếu đến từ phân loại Non-Fraud. Việc chọn phương pháp trước và sau giảm chiều vì vậy cần tách riêng; không nên mặc định một phương pháp resampling luôn thắng trên mọi biểu diễn.

## 7.3. Đánh giá holdout

Notebook khóa cấu hình theo Macro-F1, AP rồi tên phương pháp; ADASYN với một đặc trưng được chọn do đồng hạng với các phương pháp khác ở cấu hình này. Tiền xử lý, thứ hạng và mô hình được fit lại trên development, sau đó đánh giá 9.307 giao dịch holdout.

| Macro-F1 | Precision Fraud | Recall Fraud | AP | ROC-AUC |
|---:|---:|---:|---:|---:|
| 0,4905 | 0,0341 | 0,0065 | 0,0493 | 0,4985 |

Macro-F1 giảm nhẹ so với validation, nhưng chỉ khoảng ba trong khoảng 460 giao dịch Fraud được phát hiện. AP gần tỷ lệ Fraud 4,94% và ROC-AUC gần 0,5. Kết quả cho thấy pipeline hoàn thành nhiệm vụ chuẩn hóa dữ liệu nhưng chưa tạo được mô hình hữu ích cho phát hiện gian lận. Trong thực nghiệm tiếp theo, nên dùng AP làm tiêu chí chọn cấu hình, kết hợp Recall tại mức Precision chấp nhận được hoặc chi phí cảnh báo. Đây là hướng đề xuất, chưa phải một thực nghiệm đã chạy.

## 7.4. Pipeline và dữ liệu đầu ra

![Pipeline dữ liệu bảng từ dữ liệu gốc đến holdout và xuất đặc trưng](./img/tabular_pipeline.png)

Sau đánh giá, notebook xử lý toàn bộ 50.000 giao dịch, không còn ô thiếu và có 500 giao dịch gắn cờ IQR. Tệp `fraud_features.csv` gồm 18 đặc trưng do Random Forest chọn từ 23 chiều, gồm sáu biến số và 12 biến One-Hot; tệp `fraud_features_selected.csv` gồm một cột `IQR_Outlier`. Cả hai giữ `source_row` để truy vết. Bộ 18 chiều là bản xuất tham chiếu, khác với cấu hình thắng CV. Vì các bản xuất học trên toàn dữ liệu và có dùng nhãn để chọn đặc trưng, khi đánh giá mô hình mới cần fit lại từ dữ liệu nguồn trong từng tập huấn luyện.

# Phần II. Dữ liệu văn bản

# Chương 8. Phân tích khám phá dữ liệu văn bản

## 8.1. Chất lượng dữ liệu và phân bố lớp

IMDb Dataset of 50K Movie Reviews gồm `review` và `sentiment`, mỗi lớp có 25.000 mẫu ban đầu. Không có giá trị thiếu; bỏ 418 bản sao hoàn toàn còn 49.582 mẫu, trong đó positive chiếm 50,19%. Khác dữ liệu giao dịch, lớp gần cân bằng nên chưa cần resampling. Chia phân tầng giúp duy trì tỷ lệ lớp trong các tập thực nghiệm.

## 8.2. Độ dài và kiểm định thống kê

Độ dài được đo bằng số ký tự và số token tách khoảng trắng. Hai lớp đều có đuôi phải, nhiều đánh giá ngắn và một số rất dài. Positive có trung bình 233,09 từ so với 229,60 của negative, nhưng trung vị lại thấp hơn (172 so với 174). Trung bình bị ảnh hưởng bởi đuôi dài, vì vậy cần đọc cùng trung vị và phân phối.

![Histogram và boxplot độ dài đánh giá theo nhãn](./img/text_length_distribution.png)

Mann–Whitney U là kiểm định phi tham số dựa trên thứ hạng, phù hợp với phân phối lệch. Với tổng hạng $R_1$, $U_1=R_1-n_1(n_1+1)/2$. Hai phép kiểm định được hiệu chỉnh Bonferroni $p_{adj}=\min(1,2p)$. P-value sau hiệu chỉnh là 0,4057 cho ký tự và 0,0700 cho từ. Cả hai chưa bác bỏ giả thuyết không ở mức 5%; riêng số từ có p trước hiệu chỉnh 0,0350, cho thấy tầm quan trọng của kiểm soát nhiều kiểm định. Chênh lệch thứ hạng nhỏ khiến độ dài không phải tín hiệu đơn lẻ mạnh, nên nghiên cứu tập trung vào nội dung từ vựng.

## 8.3. Độ đa dạng từ vựng và Word Cloud

Type–Token Ratio được tính bằng $TTR=|V|/N_{token}$. Negative có TTR 1,3961%, positive 1,4301%. Chênh lệch khoảng 0,034 điểm phần trăm, nhỏ và còn phụ thuộc quy mô corpus. TTR thấp trên hàng triệu token phản ánh sự lặp lại của từ phổ biến.

Word Cloud trước lọc chủ yếu hiển thị từ chức năng như `the`, `and`, `of`; sau lọc, từ chỉ chủ đề như `movie`, `film` và từ biểu đạt cảm xúc như `bad`, `great`, `love` dễ nhận thấy hơn. Cỡ chữ được chuẩn hóa theo tần suất lớn nhất riêng từng lớp, nên bảng tần suất được dùng bổ sung để so sánh. Đáng chú ý, `good` xuất hiện gần tương đương giữa hai lớp, gợi ý cảm xúc phụ thuộc ngữ cảnh sử dụng, chẳng hạn `not good`.

![Word Cloud trước và sau lọc từ phổ biến](./img/text_wordcloud.png)

## 8.4. Định luật Zipf

Zipf mô tả quan hệ $f(r)=Cr^{-\alpha}$ giữa tần suất và thứ hạng; trên thang log có dạng tuyến tính với độ dốc $-\alpha$. Hồi quy tự do của negative và positive lần lượt cho độ dốc -1,604 và -1,612, với $R^2$ 0,978 và 0,975. Hai lớp có xu hướng giảm tần suất tương tự và dốc hơn mốc lý tưởng -1. Điều này gợi ý từ vựng có đuôi hiếm lớn, tạo động lực dùng ngưỡng tần suất tài liệu và IDF để kiểm soát biểu diễn. R² cao phản ánh độ phù hợp của đường hồi quy log–log, không phải kiểm định chính thức phân phối power law.

![Quan hệ log tần suất và log thứ hạng từ theo lớp](./img/text_zipf.png)

# Chương 9. Chuẩn hóa văn bản và Tokenization

## 9.1. Pipeline chuẩn hóa

Chuẩn hóa giảm phân mảnh từ vựng do khác biệt chữ hoa, HTML và ký tự nhiễu. Pipeline giải mã HTML, chuyển chữ thường, thay thẻ HTML bằng khoảng trắng, bỏ URL và mention, giữ nội dung hashtag, bỏ số thuần và ký tự ngoài tập cho phép, cuối cùng chuẩn hóa khoảng trắng. Hai phiên bản được giữ lại: `tokenization_text` còn dấu câu để khảo sát tách câu, và `normalized_text` phục vụ mô hình từ vựng. Dấu nháy nội từ và chữ số nằm trong từ được giữ theo quy tắc của notebook. Việc bỏ dấu câu và số điểm phim có thể làm mất sắc thái nên hiệu quả phải được xem xét trong nhiệm vụ phân loại.

![Các bước chuẩn hóa văn bản IMDb](./img/text_normalization_pipeline.png)

## 9.2. Tác động lên từ vựng và độ dài

Từ vựng đếm theo khoảng trắng giảm từ 438.729 xuống 110.485 (74,82%), trong khi tổng token chỉ giảm 0,64%. Lowercase làm giảm ròng 47.798 type, còn bước lọc ký tự và số thuần giảm ròng 254.649 type. Bước lọc này đồng thời tạo thêm token do dấu câu được thay bằng khoảng trắng. Vì vậy, giảm số type không đồng nghĩa với xóa cùng tỷ lệ nội dung. Số từ trung bình chỉ giảm từ 231,35 xuống 229,87, số ký tự giảm khoảng 4,65%. Kết quả cho thấy chuẩn hóa chủ yếu hợp nhất các dạng bề mặt thay vì làm ngắn mạnh văn bản.

![Biến động kích thước từ vựng và độ dài qua các bước chuẩn hóa](./img/text_normalization_statistics.png)

Sau bỏ thêm sáu mẫu trùng nội dung chuẩn hóa hoặc rỗng, còn 49.576 đánh giá. Train gồm 39.660 và test 9.916 mẫu. Assertion xác nhận không có nội dung chuẩn hóa trùng chính xác giữa hai tập; các trường hợp gần trùng hoặc cùng phim chưa được kiểm tra.

## 9.3. Các chiến lược Tokenization

Word-level chia theo từ, dễ diễn giải nhưng từ vựng lớn. Sentence-level chia thành câu hoàn chỉnh, phù hợp khi cần đơn vị ngữ cảnh dài. Character-level dùng từng ký tự, có từ vựng nhỏ nhưng chuỗi dài. BPE bắt đầu từ ký tự rồi lặp gộp cặp đơn vị liền kề có tần suất cao nhất, $(a^*,b^*)=\arg\max_{a,b} f(a,b)$. Notebook dùng BPE với Whitespace pre-tokenizer và mục tiêu 5.000 token, học trên train.

OOV đo tỷ lệ token test không có trong từ vựng train; độ dài chuỗi và kích thước từ vựng là hai tiêu chí bổ sung vì OOV thấp có thể đổi lại chi phí xử lý chuỗi dài.

| Tokenizer | Vocabulary train | OOV test (%) | Token trung bình/test review |
|---|---:|---:|---:|
| Word NLTK | 130.487 | 0,710 | 265,191 |
| Sentence Punkt | 469.892 | 96,832 | 12,139 |
| Character | 155 | ≈0 | 1.288,922 |
| BPE | 5.000 | ≈0 | 319,170 |

BPE giảm khoảng 96% từ vựng so với word-level nhưng chỉ tăng chiều dài chuỗi khoảng 20%. Character có chuỗi dài gần 4,86 lần word, còn sentence có OOV cao do câu hoàn chỉnh hiếm khi lặp nguyên văn. Mỗi đơn vị phù hợp với một mục tiêu khác nhau; BPE cân bằng độ bao phủ và kích thước từ vựng đáng chú ý. Tuy nhiên, thực nghiệm BoW và TF-IDF tiếp theo dùng analyzer tách từ của vectorizer trên văn bản chuẩn hóa, không dùng tokenizer BPE. Vì thế, kết quả OOV của BPE là kết quả khảo sát riêng, không phải thành phần của pipeline phân loại cuối.

# Chương 10. Lọc từ và chuẩn hóa hình thái

## 10.1. Stop Words và thông tin cảm xúc

Loại stop words nhằm giảm các từ xuất hiện phổ biến nhưng ít khả năng phân biệt. Trong phân loại cảm xúc, một số từ chức năng lại đóng vai trò phủ định hoặc chỉ mức độ. Ví dụ, danh sách mặc định khiến `the film is good` và `the film is not good` cùng trở thành `[film, good]`; danh sách tùy chỉnh giữ `not`, `no` và `very`, duy trì khác biệt giữa các cụm từ. Đây là cơ sở xây dựng giả thuyết lọc tùy chỉnh phù hợp hơn lọc mặc định.

Ba cấu hình được đánh giá bằng CountVectorizer và Naive Bayes. Mutual Information trung bình mô tả sự phụ thuộc của từng đặc trưng vào nhãn; kích thước từ vựng đo lợi ích giảm chiều, còn Macro-F1 đánh giá trực tiếp nhiệm vụ.

| Cấu hình | Vocabulary | MI trung bình | Macro-F1 |
|---|---:|---:|---:|
| Giữ toàn bộ | 99.585 | 0,000055 | 0,8543 |
| Mặc định | 99.273 | 0,000052 | 0,8593 |
| Tùy chỉnh | 99.297 | 0,000053 | 0,8612 |

Lọc mặc định và tùy chỉnh chỉ giảm khoảng 0,3% từ vựng nhưng đều cải thiện F1. Lọc tùy chỉnh nhỉnh hơn mặc định 0,0019, phù hợp với ví dụ bảo toàn phủ định. MI trung bình giảm nhẹ dù F1 tăng, cho thấy tiêu chí đơn biến trung bình không phản ánh đầy đủ lợi ích của cả tập đặc trưng. Kết quả ủng hộ việc giữ từ phủ định, nhưng chưa xác lập lợi ích của mọi danh sách lọc trên mọi biểu diễn. Các cấu hình vector hóa về sau cần được mô tả theo đúng code riêng thay vì giả định tự động kế thừa bộ lọc thắng.

## 10.2. Stemming và Lemmatization

Stemming rút gọn từ bằng quy tắc hậu tố, có thể tạo chuỗi không phải từ hoàn chỉnh. Porter và Snowball có mức gộp khác nhau. Lemmatization dựa trên từ điển và từ loại POS nhằm đưa từ về dạng cơ sở phù hợp ngữ pháp. WordNet + POS đòi hỏi thêm bước gán nhãn từ loại, tăng chi phí xử lý. Vocabulary collision xảy ra khi nhiều dạng từ khác nhau ánh xạ về cùng dạng; hiện tượng này có thể giảm phân mảnh nhưng cũng làm mất sự phân biệt hữu ích.

## 10.3. So sánh hiệu năng và chi phí

Thực nghiệm sử dụng cùng năm fold và TF-IDF, đánh giá Macro-F1 CV kết hợp số chiều, dung lượng ma trận và thời gian.

| Phương pháp | Vocabulary | Collision (%) | Macro-F1 CV | Bộ nhớ ma trận trung bình (MB) |
|---|---:|---:|---:|---:|
| Baseline | 100.580 | 0 | 0,8922 | 50,07 |
| Porter | 72.715 | 27,70 | 0,8904 | 48,62 |
| Snowball | 63.403 | 36,96 | 0,8907 | 48,22 |
| WordNet + POS | 89.553 | 16,77 | 0,8896 | 47,52 |

Snowball giảm từ vựng nhiều nhất, nhưng mức tiết kiệm bộ nhớ ma trận nhỏ hơn nhiều do lưu trữ thưa phụ thuộc số phần tử khác 0, không chỉ số chiều. WordNet giảm khoảng 10,96% kích thước từ vựng, khác với tỷ lệ collision 16,77%; thời gian gán POS ghi nhận khoảng 175 giây. Baseline đạt F1 cao nhất, song chênh lệch giữa các cấu hình chỉ khoảng 0,0015–0,0026 và gần độ biến động giữa fold. Lựa chọn giữ nguyên hình thái vì thế vừa phù hợp tiêu chí CV vừa tránh chi phí bổ sung. Không có thực nghiệm WordNet chọn lọc trong bảng output mới, nên báo cáo không sử dụng kết quả biến thể đó từ bản cũ.

![So sánh F1, số chiều và tài nguyên của chuẩn hóa hình thái](./img/text_morphology_comparison.png)

# Chương 11. Biểu diễn và vector hóa văn bản

## 11.1. Cơ sở lý thuyết

Bag of Words biểu diễn văn bản bằng số lần xuất hiện của mỗi từ. Phương pháp đơn giản và giữ thông tin tần suất nhưng bỏ thứ tự. TF-IDF giảm trọng số của từ xuất hiện trong nhiều tài liệu, sử dụng công thức $idf(t)=\ln[(1+N)/(1+df_t)]+1$; tích TF và IDF được chuẩn hóa L2 theo văn bản. N-gram bổ sung chuỗi từ liên tiếp, giúp mô hình nhận ra ngữ cảnh cục bộ như `not good`, đổi lại số chiều tăng nhanh.

Word2Vec học vector từ thông qua quan hệ ngữ cảnh. Biểu diễn văn bản trong notebook là trung bình các vector từ, tạo vector dense 64 chiều. Mean Pooling giúp kích thước cố định và gọn nhưng làm giảm vai trò thứ tự từ và có thể pha loãng những cụm từ mang cảm xúc.

## 11.2. Thiết kế đánh giá

Train 39.660 mẫu được chia thành dev 29.745 và validation 9.915 mẫu theo nhãn. Các vectorizer học trên dev rồi transform validation, dùng chung điều kiện đánh giá. Sparsity được tính $100(1-NNZ/(ND))$. Cosine Similarity đo góc giữa vector, $\cos(x,y)=x^Ty/(\|x\|\|y\|)$. Silhouette theo nhãn đo mức độ gần với nhóm cùng nhãn so với nhóm khác; với khoảng cách trung bình a trong nhóm và b tới nhóm gần nhất, $s=(b-a)/\max(a,b)$.

## 11.3. So sánh hình học và hiệu năng phân loại

| Biểu diễn | Số chiều | Sparsity (%) | Silhouette theo nhãn | Macro-F1 validation |
|---|---:|---:|---:|---:|
| BoW | 51.158 | 99,7313 | 0,0070 | 0,8606 |
| TF-IDF unigram | 51.158 | 99,7313 | 0,0028 | 0,8883 |
| TF-IDF bigram | 434.424 | 99,9593 | 0,0006 | 0,8968 |
| TF-IDF trigram | 560.599 | 99,9816 | 0,0002 | 0,8726 |
| Word2Vec | 64 | 0 | 0,0371 | 0,7488 |

TF-IDF unigram tăng 2,77 điểm phần trăm F1 so với BoW mà không tăng số chiều, cho thấy trọng số từ và chuẩn hóa hữu ích trong cấu hình này. Bigram tiếp tục tăng 0,85 điểm phần trăm, nhờ có khả năng biểu diễn ngữ cảnh ngắn. Tuy nhiên số chiều tăng khoảng 8,49 lần. Trigram mở rộng ngữ cảnh hơn nhưng F1 giảm 2,42 điểm phần trăm so với bigram; các cụm dài có thể hiếm hơn và khó ước lượng ổn định. Đây là cách giải thích phù hợp với độ thưa quan sát được, chưa phải phép đo trực tiếp nguyên nhân giảm F1.

Word2Vec có số chiều rất thấp nhưng F1 kém nhất. Cosine cùng lớp 0,9930 và khác lớp 0,9927 gần như bằng nhau, gợi ý các vector trung bình có hướng tương tự bất kể nhãn. TF-IDF bigram có cosine nhỏ hơn nhiều do không gian thưa, nhưng vẫn cung cấp các tọa độ từ vựng hữu ích cho bộ phân loại tuyến tính. Silhouette theo nhãn của Word2Vec cao nhất trong năm phương pháp, trong khi F1 thấp nhất; hai thước đo nhấn mạnh các tính chất khác nhau của biểu diễn. Vì vậy, lựa chọn dựa trên mục tiêu phân loại ưu tiên F1 hơn Silhouette.

![So sánh số chiều, độ thưa và Macro-F1 của các biểu diễn](./img/text_vectorization_comparison.png)

## 11.4. Trực quan hóa và lựa chọn pipeline

Với ma trận thưa, TruncatedSVD xấp xỉ $X\approx U_k\Sigma_kV_k^T$ mà không cần center toàn bộ ma trận. Notebook giảm tới 40 chiều trước t-SNE để trực quan hóa validation. Hình giúp khảo sát quan hệ lân cận và mức trộn giữa hai nhãn; các chỉ số hình học trong không gian gốc và kết quả phân loại bổ sung cho góc nhìn này.

![Trực quan hóa t-SNE của năm biểu diễn văn bản](./img/text_vectorization_tsne.png)

TF-IDF bigram được chọn vì đạt F1 validation cao nhất. Pipeline chuẩn hóa, TF-IDF bigram và Linear SVM được fit trên train đầy đủ, đạt Accuracy và Macro-F1 0,9070 trên 9.916 mẫu test, Precision macro 0,9073 và Recall macro 0,9070. Sự gần nhau của các chỉ số phù hợp với phân bố lớp cân bằng. Ma trận rất thưa phù hợp với lưu trữ CSR, giảm chi phí so với biểu diễn dense cùng số chiều.

# Chương 12. Biểu diễn ngữ nghĩa với Sentence Transformer

## 12.1. Động lực và phương pháp

TF-IDF dựa vào sự xuất hiện của từ và cụm từ, nên hai câu diễn đạt cùng ý nhưng dùng từ khác nhau có thể nhận cosine thấp. Sentence Transformer ánh xạ văn bản vào vector dense dựa trên mô hình Transformer pretrained; notebook dùng `all-MiniLM-L6-v2`. Thực nghiệm khảo sát cả tương đồng ngữ nghĩa, phân cụm K-Means và phân loại Linear SVM trên cùng mẫu 4.000 train, 1.000 test. Đây là thí nghiệm riêng, không so trực tiếp điểm với pipeline bigram huấn luyện trên toàn bộ train.

## 12.2. Tương đồng và hiệu năng

Hai câu `The film was a joy to watch.` và `I loved every minute of this movie.` có cosine TF-IDF bằng 0 nhưng MiniLM đạt 0,6048. Cặp câu về diễn xuất thiếu cảm xúc cũng có cosine MiniLM 0,3245 so với 0,0162 của TF-IDF. Ví dụ này minh họa khả năng liên hệ câu có ít từ chung.

| Biểu diễn | Silhouette K-Means (cosine) | Macro-F1 Linear SVM |
|---|---:|---:|
| TF-IDF unigram | 0,013 | 0,8810 |
| MiniLM | 0,064 | 0,8419 |

MiniLM cải thiện Silhouette 0,051 nhưng giảm F1 3,91 điểm phần trăm. Cụm K-Means được hình thành từ cấu trúc embedding không giám sát, có thể phản ánh chủ đề hoặc nội dung phim; trong khi bộ phân loại cần phân biệt sắc thái tích cực và tiêu cực. Do đó khả năng nhóm nội dung tương tự và khả năng dự báo cảm xúc là hai mục tiêu khác nhau. Trong cấu hình thử nghiệm hiện tại, TF-IDF phù hợp hơn với phân loại cảm xúc; MiniLM vẫn là hướng đáng khảo sát khi nhiệm vụ ưu tiên tìm kiếm ngữ nghĩa hoặc có mô hình được tinh chỉnh cho cảm xúc.

![So sánh cosine của các cặp câu và kết quả TF-IDF với MiniLM](./img/text_sentence_transformer_comparison.png)

## 12.3. Pipeline văn bản được chọn

![Pipeline chuẩn hóa, TF-IDF bigram và Linear SVM](./img/text_final_pipeline.png)

Pipeline cuối ưu tiên chuẩn hóa nhiễu, giữ hình thái từ và sử dụng TF-IDF bigram. Các thực nghiệm tokenizer, stop words và embedding cung cấp cơ sở thảo luận riêng về độ bao phủ, thông tin ngữ cảnh và tài nguyên; không phải tất cả phương pháp thắng ở từng khảo sát đều được ghép vào pipeline cuối.

# Chương 13. Tổng kết và thảo luận chung

## 13.1. Tổng hợp kết quả

Dữ liệu bảng được xử lý trùng, điền khuyết, gắn cờ ngoại lai, co giãn và mã hóa thành 23 đặc trưng. Lựa chọn đặc trưng theo Macro-F1 dẫn đến mô hình một cờ IQR, đạt Macro-F1 holdout 0,4905 nhưng Recall Fraud 0,0065 và AP 0,0493. Đây là kết quả quan trọng vì nó chỉ ra sự không phù hợp giữa tiêu chí lựa chọn hiện tại và mục tiêu phát hiện lớp hiếm. Tiền xử lý có thể cải thiện chất lượng kỹ thuật của dữ liệu, nhưng khả năng dự báo còn phụ thuộc vào thông tin thực sự có trong các thuộc tính.

Dữ liệu văn bản giảm đáng kể kích thước từ vựng qua chuẩn hóa, không cần cân bằng lớp. TF-IDF bigram đạt Macro-F1 test 0,9070, cao hơn các biểu diễn khác trong bước lựa chọn validation. Việc bổ sung ngữ cảnh cục bộ có lợi trong khi tăng n-gram đến trigram hoặc chuẩn hóa hình thái mạnh không đem lại cải thiện tương ứng. Kết quả cho thấy giảm chiều không phải mục tiêu duy nhất; cấu trúc thông tin được giữ lại có vai trò quyết định.

## 13.2. Bài học từ thực nghiệm

Cần phân biệt mục tiêu trung gian với mục tiêu cuối. NRMSE đánh giá khôi phục giá trị, VIF đo đa cộng tuyến, PCA đo phương sai, Silhouette đo cấu trúc cụm, còn F1 và AP đánh giá dự báo. Một kỹ thuật tốt theo tiêu chí trung gian có thể không đem lại lợi ích cho nhiệm vụ cuối. Việc lựa chọn tiêu chí cần xuất phát từ đặc điểm lớp và chi phí sai lầm. Đối với gian lận, bỏ sót và cảnh báo sai là hai vấn đề phải cân nhắc đồng thời; với IMDb cân bằng lớp, Macro-F1 là tiêu chí tổng hợp phù hợp hơn.

## 13.3. Hạn chế và hướng phát triển

EDA được thực hiện trên toàn bộ dữ liệu trước khi chia, nên holdout độc lập đối với các bước fit và lựa chọn cấu hình trong code nhưng không hoàn toàn độc lập với các định hướng hình thành từ EDA. Little và Chi-square trên giao dịch cũng chưa điều chỉnh phụ thuộc giữa các quan sát cùng người dùng. Phép che ô ngẫu nhiên chủ yếu mô phỏng MCAR và chưa khảo sát đầy đủ các cơ chế thiếu khác. Với giao dịch, cần đánh giá lại lựa chọn đặc trưng và resampling theo AP hoặc tiêu chí chi phí, kiểm tra nhiều lần chia nhóm và khảo sát thêm đặc trưng có ý nghĩa nghiệp vụ. Với văn bản, cần kiểm tra near-duplicate, độ ổn định qua các lần chia khác và khả năng tổng quát sang nguồn đánh giá mới. Thực nghiệm MiniLM chỉ sử dụng mẫu nhỏ và mô hình pretrained, do đó hướng tinh chỉnh embedding cho cảm xúc cần được đánh giá riêng.

## 13.4. Kết luận

Nghiên cứu xây dựng và so sánh các quy trình tiền xử lý cho hai loại dữ liệu khác nhau. Các kết quả nhấn mạnh rằng lựa chọn kỹ thuật cần dựa trên bản chất dữ liệu, thiết kế đánh giá nhất quán và mục tiêu ứng dụng. Việc phối hợp phân tích thống kê, đánh giá mô hình và phân tích chi phí biểu diễn giúp xác định cấu hình phù hợp hơn so với lựa chọn dựa trên một chỉ số đơn lẻ.

---

## Nguồn thực nghiệm

- `01_EDA_tabular(1).ipynb`: chương 2.
- `02_preprocessing_tabular(3).ipynb`: chương 3–7.
- `03_text_preprocessing(4).ipynb`: chương 8–12.
- `report.md`: thông tin hành chính và tham khảo bố cục cũ; số liệu được thay bằng output notebook mới.

## Ghi chú bổ sung hình ảnh

Các đường dẫn `./img/*.png` là vị trí chèn ảnh dự kiến, chưa chứa ảnh. Hình pipeline và hình so sánh tổng hợp cần dựng từ quy trình hoặc bảng số liệu; các hình histogram, boxplot, Word Cloud, PCA, t-SNE và đường cong CV có thể lấy từ output notebook tương ứng. Báo cáo sử dụng output đã lưu, không chạy lại thực nghiệm. Các kết quả chỉ xuất hiện dưới dạng đối tượng Styler không được suy diễn thành số liệu chi tiết.
