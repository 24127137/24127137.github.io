# Nội dung Markdown thay thế — 02_preprocessing_tabular_revised(1).ipynb

> Vị trí dùng chỉ số cell gốc bắt đầu từ 0 (90 cell). Mỗi tiêu đề “Thay cell”, “Trước cell” hoặc “Sau cell” là hướng dẫn chèn, không thuộc nội dung báo cáo. Với khoảng nhiều cell Markdown liên tiếp, thay bằng một cell Markdown. Giữ nguyên toàn bộ code và output. Số liệu lấy từ output đã lưu; các bảng Styler chỉ hiện đối tượng trong dữ liệu đọc được nên không suy diễn số liệu từng cột.

## Thay cell 0 — Giới thiệu

# Tiền xử lý dữ liệu giao dịch và phát hiện gian lận

Mục tiêu của thực nghiệm là xây dựng biểu diễn dữ liệu phù hợp cho bài toán phân loại giao dịch gian lận (`Fraudulent`). Các bước gồm điền khuyết, phát hiện ngoại lai, co giãn, mã hóa đặc trưng, lựa chọn đặc trưng và cân bằng lớp. Hiệu quả được khảo sát thông qua đặc điểm phân phối dữ liệu và kết quả phân loại của Logistic Regression có trọng số lớp.

---

## Trước cell 1–2 — Chuẩn bị môi trường

Các thư viện NumPy, pandas, SciPy, scikit-learn và imbalanced-learn hỗ trợ xử lý dữ liệu, kiểm định thống kê và thực nghiệm mô hình. Đường dẫn dữ liệu được xác định từ thư mục gốc dự án; seed được cố định để tái lập các phép chia và lấy mẫu ngẫu nhiên.

---

## Thay cell 3 — Chia dữ liệu

Dữ liệu được chia theo nhóm `User_ID` bằng GroupShuffleSplit. Mỗi người dùng chỉ xuất hiện trong một tập, giúp đánh giá khả năng dự báo trên người dùng chưa tham gia huấn luyện. Tập development được tiếp tục chia thành train và validation theo cùng nguyên tắc; toàn bộ dữ liệu được sử dụng, không lấy mẫu 10.000 giao dịch như trước.

Tỷ lệ gian lận được xác định bởi $r=N_1/N$, với $N_1$ là số giao dịch Fraud và $N$ là tổng số giao dịch.

---

## Sau cell 4 — Kết quả chia dữ liệu

Sau loại trùng, tập dữ liệu có 50.000 giao dịch, gồm 40.693 giao dịch development (81,39%) và 9.307 giao dịch holdout (18,61%). Development có 2.000 Fraud, tương ứng 4,91%. Tỷ lệ chia theo số dòng khác nhẹ so với 80/20 do đơn vị chia là người dùng. Toàn bộ development được sử dụng trong khảo sát; holdout dành cho đánh giá cấu hình cuối.

---

## Thay cell 5–6 — Điền khuyết đặc trưng số

## Milestone 2 — Xử lý giá trị thiếu

Mean, Median và Mode thay thế giá trị thiếu lần lượt bằng trung bình, trung vị và giá trị xuất hiện nhiều nhất:

$$\bar x=\frac{1}{n}\sum_{i=1}^n x_i,\qquad \tilde x=Q_{0.5}(x),\qquad m=\arg\max_v n_v.$$

Mean phù hợp với mục tiêu tối thiểu hóa sai số bình phương; Median giảm ảnh hưởng của giá trị cực trị. KNN sử dụng các quan sát gần nhất trên những tọa độ có giá trị quan sát chung. Sau chuẩn hóa, khoảng cách Euclid có hiệu chỉnh số chiều quan sát là

$$d(x,z)=\sqrt{\frac{p}{|J|}\sum_{j\in J}(x_j-z_j)^2},\qquad \hat x_j=\frac{\sum_{i\in N_k}w_ix_{ij}}{\sum_{i\in N_k}w_i},\quad w_i\propto 1/d_i.$$

MICE ước lượng lần lượt từng biến thiếu từ các biến còn lại qua nhiều vòng lặp. Thực nghiệm sử dụng năm lần điền bằng IterativeImputer (mỗi lần tối đa năm vòng, lấy mẫu hậu nghiệm) và lấy trung bình các giá trị dự đoán.

Giờ giao dịch có chu kỳ 24 giờ. Đặt $\theta_i=2\pi h_i/24$, trung bình tuần hoàn là

$$\bar h=\left[\frac{24}{2\pi}\arg\left(\sum_i e^{\mathrm i\theta_i}\right)\right]\bmod 24.$$

KNN cho giờ thực hiện điền hai tọa độ sin/cos rồi khôi phục góc bằng atan2. Cách này bảo toàn tính liền kề giữa giờ 23 và giờ 0.

---

## Thay cell 8 — Thiết kế đánh giá điền khuyết

Che ngẫu nhiên 10% số ô đang quan sát được trong development và sử dụng cùng mặt nạ cho tám cấu hình. Sai số chỉ tính trên các ô được che. Với tập ô đánh giá $M_j$ của biến $j$:

$$RMSE_j=\sqrt{\frac{1}{|M_j|}\sum_{i\in M_j}e_{ij}^2},\qquad NRMSE=\frac{1}{p}\sum_{j=1}^p\frac{RMSE_j}{s_j}.$$

$s_j$ là độ lệch chuẩn của phần dữ liệu quan sát sau che; riêng giờ sử dụng căn trung bình bình phương độ lệch tuần hoàn quanh trung bình tuần hoàn. Sai số giờ là $e=(\hat h-h+12)\bmod24-12$. NRMSE giúp các biến tiền, giờ và biến đếm có trọng số so sánh tương đương.

---

## Thay cell 10 — Kết quả điền khuyết số

Có 19.942 ô được che, gồm 3.857 ô số tiền, 3.854 ô giờ và 12.231 ô thuộc ba biến còn lại. Tất cả cấu hình đều điền hết giá trị thiếu.

| Phương pháp | RMSE gộp | NRMSE trung bình |
|---|---:|---:|
| Mean | 2023,7039 | 0,9870 |
| Median + Circular Mean | 2030,2553 | 0,9889 |
| Median | 2030,2553 | 0,9893 |
| MICE | 2292,0700 | 1,0663 |
| KNN k=10 | 2820,6903 | 1,1072 |
| KNN k=5 | 2940,7815 | 1,1410 |
| KNN k=3 | 3160,0637 | 1,1964 |
| Mode | 20806,2240 | 2,6596 |

Mean đạt sai số thấp nhất; Median và Median kết hợp trung bình tuần hoàn chỉ chênh lệch nhỏ. Khi tăng k từ 3 lên 10, KNN giảm NRMSE từ 1,1964 xuống 1,1072, cho thấy việc trung bình nhiều hàng xóm giúp giảm biến động dự đoán. MICE và KNN chưa khai thác được quan hệ giữa các biến đủ mạnh để vượt Mean trên phép đo này. NRMSE tốt nhất gần 1 cho thấy sai số khôi phục vẫn tương đương độ phân tán của dữ liệu. Mean là lựa chọn phù hợp cho số tiền theo tiêu chí sai số; KNN tuần hoàn k=5 được giữ như cấu hình cơ sở cho giờ nhằm bảo toàn cấu trúc chu kỳ. Kết quả tổng hợp không xác định k=5 là tối ưu riêng cho giờ.

---

## Thay cell 11 — Điền khuyết đặc trưng phân loại

Mode chọn danh mục phổ biến nhất. Random Sampling lấy mẫu theo phân phối thực nghiệm $P(C=c)=n_c/n$. KNN Classifier dự đoán danh mục dựa trên nhãn các hàng xóm; Random Forest kết hợp dự đoán của nhiều cây quyết định để khai thác tương tác giữa các biến.

Ba trường cần xử lý là Device_Used, Location và Payment_Method. Các chuỗi đại diện thiếu được quy về NaN. Các mô hình tái tạo danh mục sử dụng những thuộc tính còn lại, loại mã định danh và nhãn Fraud. Train và validation được tách theo User_ID.

---

## Thay cell 13 — Đánh giá khả năng khôi phục danh mục

Che 10% giá trị validation đã biết theo từng thuộc tính. Accuracy đo tỷ lệ dự đoán đúng; Macro-F1 lấy trung bình F1 của từng danh mục:

$$Accuracy=\frac{N_{\mathrm{correct}}}{N},\qquad F1_c=\frac{2P_cR_c}{P_c+R_c},\qquad F1_{\mathrm{macro}}=\frac1C\sum_{c=1}^C F1_c.$$

Macro-F1 giúp đánh giá cả các danh mục ít phổ biến thay vì chỉ tập trung vào danh mục chiếm đa số.

---

## Sau cell 14 — Kết quả tái tạo danh mục

| Thuộc tính | Accuracy cao nhất | Macro-F1 cao nhất |
|---|---|---|
| Device_Used (749 ô) | Random Sampling: 0,3632 | Random Sampling: 0,3627 |
| Location (772 ô) | Random Forest: 0,1477 | Random Forest: 0,1474 |
| Payment_Method (752 ô) | Mode: 0,2726 | Random Forest: 0,2685 |

Mode có Macro-F1 thấp (0,1487; 0,0284; 0,1071) do tập trung dự đoán một danh mục. Random Sampling phân bố dự đoán trên nhiều mức nên cải thiện Macro-F1. Random Forest đạt kết quả cao nhất trên Location, nhưng accuracy chỉ 14,77%, gần mức 12,5% của dự đoán đều trên tám địa điểm. Nhìn chung, các thuộc tính còn lại cung cấp ít tín hiệu để khôi phục danh mục bị thiếu.

---

## Thay cell 15 — Đánh giá downstream

So sánh Mode với Unknown bằng Logistic Regression có trọng số lớp. Mode thay giá trị thiếu bằng danh mục phổ biến; Unknown giữ trạng thái thiếu như một danh mục riêng. F1 Fraud đo cân bằng giữa Precision và Recall; Average Precision (AP) tổng hợp Precision theo mức tăng Recall:

$$AP=\sum_k(R_k-R_{k-1})P_k.$$

AP của bộ xếp hạng ngẫu nhiên có mức tham chiếu xấp xỉ tỷ lệ Fraud.

---

## Thay cell 17 — Kết quả downstream

Validation có 8.139 giao dịch, 372 Fraud (4,57%). Mode đạt F1 Fraud 0,0766 và AP 0,0463; Unknown đạt 0,0786 và 0,0471. Unknown nhỉnh hơn 0,0020 F1 và 0,0008 AP, cho thấy trạng thái thiếu có thể mang một lượng thông tin nhỏ. Cả hai AP đều sát tỷ lệ Fraud nền. Pipeline tiếp tục dùng Mode như cấu hình cơ sở đơn giản, mặc dù Unknown đứng đầu trong phép so sánh này.

---

## Thay cell 18–19 — Cấu hình cơ sở

Cấu hình điền khuyết sử dụng Mean cho Transaction_Amount, KNN tuần hoàn k=5 có trọng số khoảng cách cho Time_of_Transaction và Mode cho các thuộc tính phân loại. Các giá trị đại diện thiếu được chuẩn hóa về NaN trước khi điền. Mục tiêu là tạo bộ dữ liệu đầy đủ để thực hiện các khảo sát tiếp theo.

---

## Thay cell 21 — Kiểm tra sau điền

So sánh số ô thiếu của từng thuộc tính trước và sau khi áp dụng cấu hình cơ sở.

---

## Sau cell 22 — Kết quả điền khuyết

Development có 2.013 ô thiếu số tiền, 2.035 ô thiếu giờ, 1.982 ô thiếu thiết bị, 2.054 ô thiếu địa điểm và 1.975 ô thiếu phương thức thanh toán, tổng cộng 10.059 ô. Sau điền, tất cả các cột đều có số ô thiếu bằng 0. Dữ liệu giữ nguyên 40.693 giao dịch và sẵn sàng cho bước phát hiện ngoại lai.

---

## Thay cell 23 — Phát hiện ngoại lai

## Milestone 3 — Phát hiện ngoại lai

IQR sử dụng $IQR=Q_3-Q_1$ và hàng rào $[Q_1-1.5IQR,Q_3+1.5IQR]$. Một giao dịch được gắn cờ nếu ít nhất một biến tuyến tính vượt hàng rào; các biến có IQR bằng 0 được bỏ qua. Z-score sử dụng $z=(x-\mu)/\sigma$ và ngưỡng $|z|>3$.

Isolation Forest cô lập điểm bằng các phép chia ngẫu nhiên. Điểm có đường đi trung bình ngắn thường bất thường hơn:

$$s(x)=2^{-E[h(x)]/c(n)}.$$

LOF so sánh mật độ lân cận của một điểm với mật độ của hàng xóm:

$$LOF_k(x)=\frac1{|N_k(x)|}\sum_{o\in N_k(x)}\frac{lrd_k(o)}{lrd_k(x)}.$$

DBSCAN hình thành cụm từ các điểm có ít nhất `min_samples` quan sát trong bán kính $\varepsilon$; điểm không thuộc cụm được gắn nhãn nhiễu. IF, LOF và DBSCAN sử dụng bốn biến tuyến tính qua Robust Scaling và hai tọa độ giờ tuần hoàn.

Độ trùng giữa hai tập ngoại lai được đo bằng $J(A,B)=|A\cap B|/|A\cup B|$. Giá trị gần 1 biểu thị hai phương pháp gắn cờ gần như cùng tập giao dịch.

---

## Thay cell 25 — Kết quả phát hiện ngoại lai

IQR và Z-score cùng gắn cờ 412 giao dịch (1,01%); DBSCAN với eps=0,422 gắn cờ 420 (1,03%). IF ở contamination 1%, 5%, 10% lần lượt gắn cờ 407, 2.035 và 4.070 dòng. LOF với k=10, 20, 50 đều gắn cờ 2.035 dòng do cùng contamination 5%. IQR và DBSCAN ở cấu hình cơ sở có Jaccard 0,9810 (xem thực nghiệm tiếp theo), thể hiện mức đồng thuận cao. IQR được giữ vì dễ diễn giải, tỷ lệ gắn cờ thấp và có thể chuyển thành một đặc trưng nhị phân.

---

## Thay cell 26 — Độ nhạy DBSCAN

Thử `min_samples` thuộc $\{8,10,12\}$; với mỗi giá trị, lấy phân vị 90%, 95%, 97,5% của khoảng cách đến hàng xóm thứ k làm $\varepsilon$. Bán kính lớn hơn làm điều kiện kết nối mật độ dễ thỏa mãn hơn. Số cụm, số nhiễu và Jaccard với IQR được dùng để khảo sát ảnh hưởng của tham số.

---

## Thay cell 28 — Kết quả độ nhạy

Số điểm nhiễu dao động từ 413 đến 529 (1,0149–1,3000%). Với min_samples=10, tăng phân vị từ 90 lên 97,5 làm eps tăng từ 0,3980 lên 0,4484 và số nhiễu giảm từ 487 xuống 413. Jaccard với IQR đồng thời tăng từ 0,8460 lên 0,9976. Cấu hình P95/min_samples=10 tạo năm cụm, 420 điểm nhiễu và Jaccard 0,9810. Các cấu hình P97,5 có tập nhiễu gần như trùng với IQR, cho thấy nhóm ngoại lai chính khá ổn định trong vùng tham số này.

---

## Thay cell 29 — KS Statistic

Để đo tác động của việc loại các dòng ngoại lai lên phân phối từng biến, dùng hàm phân phối tích lũy thực nghiệm $\hat F(x)=n^{-1}\sum_i\mathbf1(x_i\le x)$ và thống kê Kolmogorov–Smirnov:

$$D=\sup_x|\hat F_{\rm before}(x)-\hat F_{\rm after}(x)|.$$

D biểu thị chênh lệch lớn nhất giữa hai CDF. Vì dữ liệu sau lọc là tập con của dữ liệu trước lọc, thực nghiệm tập trung vào độ lớn D; p-value được trình bày để tham khảo.

---

## Thay cell 31 — Kết quả KS

IQR, Z-score và DBSCAN đều có D lớn nhất 0,0101 tại Transaction_Amount; mức thay đổi CDF tối đa khoảng 1,01 điểm phần trăm. IF 10% gây biến động lớn nhất tại Number_of_Transactions_Last_24H (D=0,0292); LOF k=50 có D=0,0166 tại số tiền. Việc loại nhiều dòng có xu hướng làm phân phối thay đổi rõ hơn. Với IQR, các biến còn lại có D không quá 0,0004, nên ảnh hưởng tập trung vào số tiền. Pipeline giữ các giao dịch và bổ sung cờ IQR để bảo toàn thông tin về những trường hợp bất thường.

---

## Thay cell 32 — Cờ IQR

Đặc trưng $IQR\_Outlier=\mathbf1(\exists j:x_j<L_j\ \text{hoặc}\ x_j>U_j)$ biểu diễn giao dịch nằm ngoài hàng rào IQR. Cờ nhị phân được đưa vào các thực nghiệm phân loại để đo giá trị dự báo của tín hiệu bất thường.

---

## Thay cell 34 — Scaling và Levene

## Milestone 4 — Co giãn đặc trưng

Min-Max đưa dữ liệu về thang [0,1] trên tập fit; Standard Scaling chuẩn hóa theo trung bình và độ lệch chuẩn; Robust Scaling sử dụng trung vị và IQR:

$$x'_{\rm minmax}=\frac{x-x_{\min}}{x_{\max}-x_{\min}},\quad
x'_{\rm standard}=\frac{x-\mu}{\sigma},\quad
x'_{\rm robust}=\frac{x-Q_2}{Q_3-Q_1}.$$

Quantile Transform ước lượng phân vị thực nghiệm $\hat F(x)$ (500 quantile), sau đó ánh xạ thành phân phối uniform hoặc normal:

$$x'_{\rm uniform}=\hat F(x),\qquad x'_{\rm normal}=\Phi^{-1}(\hat F(x)).$$

Levene kiểm tra giả thuyết $H_0:\sigma_0^2=\sigma_1^2$ giữa Fraud và Non-Fraud. Phiên bản dùng trung vị tính $z_{ij}=|x_{ij}-\tilde x_i|$ và so sánh trung bình các độ lệch giữa nhóm:

$$W=\frac{N-g}{g-1}\frac{\sum_i n_i(\bar z_i-\bar z)^2}{\sum_i\sum_j(z_{ij}-\bar z_i)^2}.$$

Với biến đổi affine $x'=ax+b$, cả tử và mẫu của W cùng nhân $a^2$, nên thống kê không đổi. Levene được dùng để khảo sát phương sai theo lớp trước và sau biến đổi.

---

## Thay cell 36 — Kết quả Levene

Dữ liệu gốc, Min-Max, Z-score, Robust và Quantile Uniform đều có 0/4 biến với p-value dưới 0,05. Quantile Normal có 1/4 biến dưới ngưỡng. Kết quả của ba scaler affine phù hợp với tính bất biến của Levene. Quantile Normal thay đổi hình dạng phân phối nên có thể làm thay đổi tương quan phương sai giữa hai lớp. Việc chọn scaler tiếp theo dựa trên đặc điểm thang đo và phân phối từng biến.

---

## Thay cell 37 — Violin plot

Violin plot biểu diễn mật độ ước lượng của dữ liệu dọc theo trục giá trị; vùng rộng tương ứng với mật độ lớn. So sánh các violin giúp quan sát mức tập trung, độ lệch và ảnh hưởng của giá trị cực trị sau co giãn.

---

## Thay cell 39–42 — Phân tích và lựa chọn scaler

Min-Max, Standard và Robust thay đổi thang đo nhưng bảo toàn thứ tự và hình dạng tương đối của phân phối. Quantile Transform phân bố lại các giá trị theo phân vị, làm thay đổi khoảng cách giữa các quan sát; các biến đếm vẫn có những mức giá trị lặp.

Transaction_Amount được áp dụng Robust Scaling nhằm giảm ảnh hưởng của số tiền cực trị lên thang đo trung tâm. Account_Age, Previous_Fraudulent_Transactions và Number_of_Transactions_Last_24H sử dụng Min-Max để đưa các biến về thang đo tương đồng. Giờ giao dịch được xử lý riêng theo chu kỳ 24 giờ. Đây là cấu hình cơ sở được sử dụng cho các thực nghiệm tiếp theo.

---

## Thay cell 44 — Mã hóa chu kỳ

Giờ $h$ được ánh xạ lên đường tròn đơn vị:

$$x=\sin(2\pi h/24),\qquad y=\cos(2\pi h/24).$$

Khoảng cách Euclid giữa hai giờ là $d=2|\sin(\pi(h_1-h_2)/24)|$. Biểu diễn này giúp mô hình nhận biết giờ gần nhau qua mốc nửa đêm và sử dụng hai tọa độ liên tục thay cho một biến giờ tuyến tính.

---

## Thay cell 46 — Kết quả mã hóa chu kỳ

Khoảng cách giữa 23 giờ và 0 giờ bằng khoảng cách giữa 0 giờ và 1 giờ, cùng xấp xỉ 0,2611. Trên thang giờ tuyến tính, hai khoảng cách lần lượt là 23 và 1. Mã hóa sin/cos khôi phục sự tương đồng về thời gian giữa các giao dịch sát nửa đêm.

---

## Thay cell 47 — Kiểm tra các phiên bản dữ liệu

Đối chiếu kích thước và số ô thiếu của các phiên bản dữ liệu nhằm theo dõi tác động của từng bước điền khuyết, lọc ngoại lai, scaling và mã hóa chu kỳ.

---

## Thay cell 49 — Kết quả tổng hợp tiền xử lý

Tập development có 40.693 dòng; sau tạo mặt nạ có 23.990 ô thiếu trong năm biến số, gồm 4.048 ô thiếu ban đầu và 19.942 ô che bổ sung. Các phiên bản đã điền đều có 0 ô thiếu. Các phép scaling giữ nguyên số dòng; mã hóa chu kỳ tăng một chiều do thay giờ bằng sin/cos. Cấu hình cơ sở giữ toàn bộ giao dịch, bổ sung cờ IQR và sử dụng Robust/Min-Max theo nhóm biến.

---

## Thay cell 50 — Mã hóa danh mục

## Milestone 5 — Categorical Encoding

One-Hot biểu diễn mỗi danh mục bằng biến chỉ báo $x_c=\mathbf1(C=c)$; bỏ một mức tham chiếu để giảm phụ thuộc tuyến tính. Ordinal gán mỗi danh mục một số nguyên. Frequency Encoding sử dụng $f(c)=n_c/n$. Binary Encoding chuyển mã nguyên của danh mục sang các bit nhị phân, giảm số chiều khi có nhiều mức. Target Encoding biểu diễn danh mục bằng tỷ lệ Fraud có làm trơn (trình bày ở bước tiếp theo).

Các phương pháp được áp dụng cho Transaction_Type, Device_Used, Location và Payment_Method; mã định danh và nhãn không được đưa vào ma trận đầu vào.

---

## Sau cell 51 — Kết quả số mức

Train có lần lượt 5, 3, 8 và 4 mức ở bốn thuộc tính phân loại. One-Hot bỏ một mức ở mỗi thuộc tính tạo 16 chiều; Ordinal, Frequency và Target chỉ cần bốn chiều. Do số mức lớn nhất là 8, Binary Encoding được bỏ qua theo ngưỡng thực nghiệm 20 mức.

---

## Thay cell 52 — Target Encoding OOF

Với danh mục $c$, Target Encoding có làm trơn được tính bởi

$$TE(c)=\frac{n_c\bar y_c+\alpha\bar y}{n_c+\alpha},\qquad \alpha=20.$$

$\bar y_c$ là tỷ lệ Fraud trong danh mục, $\bar y$ là tỷ lệ Fraud toàn tập fit. Mức chưa gặp nhận $\bar y$. Out-of-fold (OOF) tính giá trị cho mỗi fold từ các fold huấn luyện còn lại, theo nhóm người dùng, để tránh sử dụng nhãn của chính quan sát cần mã hóa.

---

## Thay cell 54 — VIF

Variance Inflation Factor đo mức phụ thuộc tuyến tính của một đặc trưng vào các đặc trưng còn lại:

$$VIF_j=\frac1{1-R_j^2},$$

với $R_j^2$ là hệ số xác định khi hồi quy cột $j$ theo những cột mã hóa khác. VIF gần 1 biểu thị phụ thuộc tuyến tính thấp; thực nghiệm dùng ngưỡng 5 để nhận diện cột có đa cộng tuyến đáng chú ý.

---

## Thay cell 56 — Kết quả VIF

One-Hot có 16 chiều và VIF tối đa 1,6294; Ordinal, Frequency và Target OOF có bốn chiều với VIF tối đa lần lượt 1,0003; 1,0001; 1,0004. Không có cột hằng hoặc VIF vượt 5. Việc bỏ mức tham chiếu giúp One-Hot duy trì một khối đặc trưng có mức phụ thuộc tuyến tính thấp, dù số chiều lớn hơn.

---

## Thay cell 57–58 — Pipeline phân loại

So sánh encoding bằng Logistic Regression có trọng số lớp, sử dụng 5-fold StratifiedGroupKFold. Mô hình ước lượng xác suất Fraud:

$$P(y=1|x)=\frac1{1+\exp[-(w^\top x+b)]}.$$

Trọng số cân bằng lớp được tính theo $w_c=N/(2N_c)$, giúp lớp Fraud có đóng góp lớn hơn vào hàm mất mát. Transformer học Mean, Mode, KNN, scaler, hàng rào IQR và One-Hot trong `fit`; `transform` áp dụng các tham số đã học lên dữ liệu mới. Biểu diễn cơ sở có sáu đặc trưng số, một cờ IQR và 16 đặc trưng One-Hot.

---

## Thay cell 60 — Đánh giá chéo

Mỗi phương pháp sử dụng cùng năm fold và cùng mô hình. Các phép fit tiền xử lý thực hiện riêng trong từng fold; Target Encoding sử dụng thêm OOF bên trong tập fit. Báo cáo trung bình và độ lệch chuẩn của Macro-F1 và AP:

$$\bar m=\frac15\sum_{i=1}^5m_i,\qquad s_m=\sqrt{\frac{\sum_i(m_i-\bar m)^2}{4}}.$$

---

## Thay cell 62 — Kết quả Encoding

| Encoding | Macro-F1 mean ± std | AP mean |
|---|---:|---:|
| Target OOF | 0,3831 ± 0,0074 | 0,0508 |
| Frequency | 0,3820 ± 0,0054 | 0,0508 |
| Ordinal | 0,3819 ± 0,0041 | 0,0526 |
| One-Hot | 0,3799 ± 0,0096 | 0,0515 |

Target OOF đứng đầu theo Macro-F1, cao hơn One-Hot 0,0032; Ordinal đạt AP cao nhất. Chênh lệch F1 giữa các phương pháp nhỏ so với biến động giữa fold. Các bước tiếp theo vẫn dùng One-Hot làm biểu diễn cơ sở, thuận tiện cho Chi-square, diễn giải từng danh mục và đối chiếu feature selection. Vì vậy kết quả pipeline cuối là kết quả của One-Hot, không phải Target OOF.

---

## Thay cell 63 — Đánh giá cờ IQR

Tỷ lệ Fraud của nhóm gắn cờ được so sánh với nhóm còn lại. Cờ OOF được tạo bằng hàng rào học trên phần fit của từng fold. Hai cấu hình Logistic Regression có và không có cờ được đánh giá trên cùng fold để đo phần đóng góp của đặc trưng này.

---

## Thay cell 65 — Kết quả cờ IQR

Trong 32.554 giao dịch train, 341 giao dịch được gắn cờ, gồm 23 Fraud (6,74%); nhóm còn lại có 1.605 Fraud trên 32.213 giao dịch (4,98%). Tỷ lệ Fraud nhóm ngoại lai cao hơn 1,76 điểm phần trăm, tương đương khoảng 1,35 lần. Khi thêm cờ, Macro-F1 tăng từ 0,3782 lên 0,3799, AP giảm nhẹ từ 0,0516 xuống 0,0515. Cờ IQR cung cấp tín hiệu rủi ro bổ sung ở một nhóm nhỏ, với tác động trung bình lên mô hình còn khiêm tốn.

---

## Thay cell 66–67 — Feature Selection

## Milestone 6 — Lựa chọn và giảm chiều đặc trưng

ANOVA F-test xếp hạng biến số bằng tỷ lệ phương sai giữa nhóm và trong nhóm:

$$F=\frac{\sum_c n_c(\bar x_c-\bar x)^2/(g-1)}{\sum_c\sum_{i\in c}(x_i-\bar x_c)^2/(N-g)}.$$

Chi-square đánh giá các đặc trưng không âm (One-Hot và cờ IQR) bằng $\chi^2=\sum_c(O_c-E_c)^2/E_c$, trong đó $O_c$ là tổng giá trị đặc trưng quan sát theo lớp, $E_c$ là tổng kỳ vọng theo tỷ lệ lớp. Hai nhóm đặc trưng được hợp nhất và xếp theo p-value.

Mutual Information đo mức phụ thuộc giữa đặc trưng và nhãn; với biến rời rạc:

$$I(X;Y)=\sum_{x,y}p(x,y)\log\frac{p(x,y)}{p(x)p(y)}.$$

Random Forest và Gradient Boosting xếp hạng theo tổng mức giảm impurity có trọng số tại các nút sử dụng đặc trưng. RFE (Recursive Feature Elimination) huấn luyện Logistic Regression, loại đặc trưng có hệ số ít quan trọng nhất qua từng vòng và xây dựng thứ hạng.

Trong mỗi fold, toàn bộ tiền xử lý và xếp hạng được học trên phần fit. Mỗi phương pháp khảo sát từ 1 đến 22 đặc trưng; baseline giữ đủ 23. Cấu hình được xếp theo Macro-F1 trung bình, AP dùng làm tiêu chí phụ.

---

## Sau cell 68 — Kết quả lựa chọn đặc trưng

| Phương pháp | Số đặc trưng | Macro-F1 mean | Std | AP |
|---|---:|---:|---:|---:|
| RFE | 1 | 0,4964 | 0,0037 | 0,0503 |
| ANOVA + Chi-square | 1 | 0,4303 | 0,1520 | 0,0510 |
| Gradient Boosting | 1 | 0,4234 | 0,0036 | 0,0521 |
| Random Forest | 1 | 0,4234 | 0,0036 | 0,0521 |
| Mutual Information | 5 | 0,4139 | 0,0434 | 0,0532 |
| Toàn bộ | 23 | 0,3799 | 0,0096 | 0,0515 |

RFE với một đặc trưng tăng Macro-F1 thêm 0,1165 so với baseline và có độ lệch chuẩn thấp. Mutual Information với năm đặc trưng đạt AP cao nhất. ANOVA + Chi-square biến động mạnh giữa fold (std 0,1520). AP của các cấu hình đều quanh 0,05, gần tỷ lệ Fraud train 5%. Vì vậy sự cải thiện Macro-F1 của RFE chủ yếu cần được đọc cùng khả năng phát hiện lớp Fraud ở bước validation; theo quy tắc xếp hạng hiện tại, RFE một đặc trưng được chọn.

---

## Thay cell 69 — Fit cấu hình đã chọn

Sau khi chọn phương pháp và số chiều bằng CV, học lại bộ tiền xử lý và thứ hạng trên toàn bộ train. Fit Logistic Regression trên các cột được chọn rồi tính Macro-F1 trên validation 8.139 giao dịch.

---

## Thay cell 71 — Ý nghĩa thứ hạng và kết quả validation

Location_Chicago và Location_Seattle có p-value đơn biến thấp nhất (0,010612 và 0,033193). Random Forest và Gradient Boosting đều đặt Transaction_Amount ở vị trí quan trọng cao nhất (0,182829 và 0,470677). Mutual Information lớn nhất thuộc Time_of_Transaction_sin (0,001067). RFE chọn IQR_Outlier, đạt Macro-F1 0,4964 trên CV và 0,4976 trên validation. Mỗi kỹ thuật phản ánh một khía cạnh khác nhau của đặc trưng: liên hệ đơn biến, giảm impurity hoặc đóng góp trong mô hình tuyến tính. Với một cờ nhị phân, mô hình chỉ có hai mức điểm rủi ro, giúp diễn giải đơn giản nhưng giới hạn độ chi tiết khi xếp hạng giao dịch. Dòng in “Test F1-macro” ở cell 70 thực chất là kết quả validation.

---

## Thay cell 72 — PCA và t-SNE

PCA tìm các hướng trực giao có phương sai lớn nhất bằng phân rã ma trận hiệp phương sai:

$$\Sigma v_i=\lambda_i v_i,\qquad R_k=\frac{\sum_{i=1}^k\lambda_i}{\sum_{i=1}^d\lambda_i}.$$

$R_k$ là tỷ lệ phương sai tích lũy của k thành phần. t-SNE biểu diễn tương đồng lân cận bằng xác suất $p_{ij}$ trong không gian gốc và $q_{ij}$ trong không gian thấp chiều, tối ưu

$$KL(P\|Q)=\sum_{i,j}p_{ij}\log\frac{p_{ij}}{q_{ij}}.$$

Thực nghiệm PCA trên toàn train, t-SNE trên 1.500 giao dịch train với perplexity=30. Hai biểu đồ được tô màu theo nhãn để quan sát phân bố Fraud trong cấu trúc dữ liệu.

---

## Thay cell 74 — Kết quả PCA và t-SNE

PC1 giải thích 54,63% phương sai, PC2 giải thích 6,22%; hai thành phần đầu giữ tổng cộng 60,85%. Cần 17 thành phần để đạt 95% phương sai, giảm 6/23 chiều (26,09%). Phương sai tập trung đáng kể ở hướng đầu tiên, đồng thời các hướng còn lại vẫn đóng góp vào cấu trúc dữ liệu. PCA cung cấp một phương án nén 23 chiều xuống 17 chiều; t-SNE bổ sung góc nhìn về các nhóm lân cận. Trong notebook, cả hai được dùng cho khảo sát cấu trúc, còn lựa chọn đầu vào mô hình dựa trên thực nghiệm Feature Selection.

---

## Thay cell 75–76 — Mất cân bằng lớp

## Milestone 7 — Xử lý mất cân bằng lớp

SMOTE tạo điểm lớp thiểu số bằng nội suy giữa một quan sát $x_i$ và hàng xóm cùng lớp $x_j$:

$$x_{\rm new}=x_i+\lambda(x_j-x_i),\qquad \lambda\sim U(0,1).$$

ADASYN phân bổ số điểm tổng hợp theo mức khó của từng quan sát thiểu số. Nếu $r_i=\Delta_i/k$ là tỷ lệ hàng xóm thuộc lớp đa số thì số mẫu sinh tại điểm i tỷ lệ với $r_i/\sum_jr_j$. Random Under-sampling lấy ngẫu nhiên một phần lớp đa số để cân bằng số lượng hai lớp.

Các phương pháp chỉ thay đổi train; validation giữ tỷ lệ Fraud tự nhiên. So sánh trên hai tập đặc trưng (23 chiều và tập RFE một chiều) bằng Precision, Recall, Macro-F1, ROC-AUC và AP. Precision $=TP/(TP+FP)$, Recall $=TP/(TP+FN)$; ROC-AUC đo khả năng xếp hạng Fraud cao hơn Non-Fraud. Các điểm tổng hợp từ One-Hot hoặc cờ nhị phân có thể mang giá trị trung gian, được hiểu là tọa độ nội suy trong không gian đặc trưng.

---

## Thay cell 78 — Kết quả resampling

Train có 30.926 Non-Fraud và 1.628 Fraud (5,00%); validation có 7.767 Non-Fraud và 372 Fraud (4,57%). SMOTE tăng số Fraud lên 30.926; ADASYN tạo tỷ lệ gần 50%; Undersampling giữ 1.628 quan sát mỗi lớp.

| Đặc trưng | Phương pháp | Precision Fraud | Recall Fraud | Macro-F1 | ROC-AUC | AP |
|---|---|---:|---:|---:|---:|---:|
| 23 | Baseline | 0,0436 | 0,4570 | 0,3760 | 0,4915 | 0,0459 |
| 23 | SMOTE | 0,0465 | 0,4624 | 0,3898 | 0,4992 | 0,0472 |
| 23 | ADASYN | 0,0480 | 0,4489 | 0,4018 | 0,5012 | 0,0473 |
| 23 | Undersampling | 0,0486 | 0,5134 | 0,3805 | 0,5069 | 0,0469 |
| 1 | Cả bốn phương pháp | 0,0704 | 0,0134 | 0,4976 | 0,5025 | 0,0460 |

Trên 23 đặc trưng, ADASYN đạt Macro-F1 và AP cao nhất; Undersampling đạt Recall cao nhất (51,34%, khoảng 191/372 Fraud). Trên một đặc trưng, cả bốn phương pháp cho cùng kết quả: chỉ khoảng 5/372 Fraud được phát hiện. Cấu hình này đạt Macro-F1 cao hơn do hiệu quả trên lớp Non-Fraud, trong khi khả năng phát hiện Fraud thấp. AP và ROC-AUC của cả hai nhóm đều gần mức tham chiếu ngẫu nhiên. Theo quy tắc sắp xếp Macro-F1, AP rồi tên phương pháp, ADASYN với một đặc trưng được khóa; ADASYN đồng hạng với ba phương pháp còn lại ở cấu hình này.

---

## Thay cell 79 — Đánh giá holdout

Sau khi khóa phương pháp, fit lại tiền xử lý, thứ hạng RFE, ADASYN và Logistic Regression trên toàn bộ 40.693 giao dịch development. Áp dụng pipeline lên 9.307 giao dịch holdout có User_ID riêng. Các chỉ số được tính trên tỷ lệ lớp tự nhiên để phản ánh hiệu quả trên người dùng mới.

---

## Thay cell 81 — Kết quả cuối và ý nghĩa

| Chỉ số | Holdout |
|---|---:|
| Số giao dịch | 9.307 |
| Tỷ lệ Fraud | 4,94% |
| Macro-F1 | 0,4905 |
| Precision Fraud | 3,41% |
| Recall Fraud | 0,65% |
| Average Precision | 0,0493 |
| ROC-AUC | 0,4985 |

Pipeline cuối sử dụng RFE với `IQR_Outlier`, ADASYN và Logistic Regression. Macro-F1 giảm 0,0071 so với validation. Recall 0,65% tương ứng khoảng ba giao dịch Fraud được phát hiện trong khoảng 460 giao dịch Fraud; Precision 3,41% nghĩa là khoảng 3–4 trong 100 cảnh báo là Fraud thực tế. AP gần bằng tỷ lệ Fraud nền và ROC-AUC gần 0,5, cho thấy khả năng xếp hạng rủi ro rất yếu. Kết quả chính của thực nghiệm là pipeline đã chuẩn hóa được dữ liệu, nhưng cấu hình một đặc trưng được chọn theo Macro-F1 chưa phù hợp với mục tiêu phát hiện gian lận. Khi mục tiêu nghiệp vụ ưu tiên phát hiện Fraud, AP và Recall Fraud là những tiêu chí cần được chú trọng trong lần lựa chọn cấu hình tiếp theo.

---

## Thay cell 82 — Tiền xử lý toàn bộ dữ liệu

Áp dụng cấu hình Mean, KNN tuần hoàn, Mode, IQR, Robust/Min-Max và sin/cos lên toàn bộ 50.000 giao dịch để tạo dữ liệu đã xử lý phục vụ khảo sát và xuất file. Các bước này được thực hiện sau đánh giá holdout.

---

## Thay cell 84 — Kết quả tiền xử lý toàn bộ

Sau xử lý còn đủ 50.000 giao dịch, không còn ô thiếu và có 500 giao dịch gắn cờ IQR (1%). Giờ giao dịch được thay bằng hai tọa độ sin/cos. Việc giữ nguyên số dòng bảo toàn các giao dịch bất thường cho những phân tích tiếp theo.

---

## Thay cell 85 — Xuất ma trận Random Forest

Random Forest được fit trên toàn bộ dữ liệu và chọn 18 đặc trưng có độ quan trọng cao nhất từ 23 đặc trưng cơ sở. `source_row` giữ liên kết với dòng dữ liệu gốc. Tệp này phục vụ đối chiếu đặc trưng và sử dụng mô tả sau thực nghiệm.

---

## Thay cell 87 — Kết quả xuất Random Forest

Tệp `fraud_features.csv` có kích thước 50.000 × 18, giảm 5 chiều (21,74%) so với biểu diễn cơ sở. Ma trận giữ sáu đặc trưng số và 12 cột One-Hot; không chứa ID hay nhãn. Các kiểm tra trong code xác nhận chỉ mục duy nhất và giá trị hữu hạn.

---

## Thay cell 88 — Xuất tập đặc trưng đã chọn

Tập đặc trưng đã khóa được trích từ biểu diễn tiền xử lý trên toàn bộ dữ liệu, giữ đúng tên cột và chỉ mục nguồn để đối chiếu với các phương án khác.

---

## Sau cell 89 — Kết quả xuất và tổng kết

Tệp `fraud_features_selected.csv` có 50.000 dòng và một cột `IQR_Outlier`. Hai tệp CSV được tạo sau đánh giá và sử dụng bộ tiền xử lý học trên toàn dữ liệu; khi xây dựng thực nghiệm train/test mới, cần fit lại từ dữ liệu gốc theo từng tập. Kết quả lựa chọn đặc trưng cho thấy việc giảm chiều mạnh tạo mô hình đơn giản, nhưng hiệu quả phát hiện Fraud trên holdout còn thấp. Bộ 18 đặc trưng Random Forest là phương án xuất tham chiếu, không phải cấu hình thắng trong CV.
