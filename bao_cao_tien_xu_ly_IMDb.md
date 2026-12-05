# Báo cáo EDA và tiền xử lý dữ liệu văn bản IMDb

**Hướng dẫn chèn:** Các nhãn `TRƯỚC cell` và `SAU cell` chỉ vị trí chèn Markdown trong notebook `03_text_preprocessing(3).ipynb`, đánh số từ 0 theo thứ tự gốc (không phải execution count). Có thể thay các Markdown cũ nằm giữa các cell code bằng nội dung tương ứng dưới đây. Mỗi khối là một cell Markdown độc lập; không sao chép dòng hướng dẫn vị trí nếu không cần. Giữ nguyên code. Các số liệu lấy từ output đã lưu, không chạy lại thực nghiệm. Công thức là phần diễn giải lý thuyết bổ sung cho phương pháp thực tế.

## Khối mở đầu — thay cell 0–2

# EDA và tiền xử lý dữ liệu văn bản

Nghiên cứu khảo sát bộ [IMDb Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) nhằm xây dựng biểu diễn đầu vào cho bài toán phân loại cảm xúc nhị phân. Mỗi mẫu gồm văn bản đánh giá `review` và nhãn `sentiment` thuộc hai lớp `positive`, `negative`.

Quy trình gồm phân tích khám phá dữ liệu (EDA), chuẩn hóa văn bản, khảo sát đơn vị token, đánh giá stop words, chuẩn hóa hình thái từ, so sánh biểu diễn văn bản và khảo sát embedding ngữ nghĩa. Mục tiêu không chỉ là giảm kích thước từ vựng mà còn đánh giá sự đánh đổi giữa bảo toàn thông tin, chi phí tính toán và hiệu năng phân loại.

### TRƯỚC cell 3 — Thiết lập môi trường

Đường dẫn dữ liệu được xác định tương đối theo thư mục gốc dự án, nhận diện bằng `pyproject.toml` và thư mục `book`. Cách tổ chức này tách dữ liệu gốc (`raw`) khỏi dữ liệu đã xử lý (`processed`), hạn chế phụ thuộc đường dẫn tuyệt đối trên máy cá nhân. Cell này chuẩn bị môi trường, không thực hiện biến đổi dữ liệu.

### TRƯỚC cell 4 — Kiểm tra chất lượng dữ liệu

Các bản ghi trùng hoàn toàn có thể làm tăng trọng số của một số đánh giá và gây rò rỉ nếu xuất hiện đồng thời ở train và test. Loại bản ghi trùng theo toàn bộ các cột và loại mẫu thiếu văn bản hoặc nhãn trước khi EDA. Với $N$ mẫu và $N_c$ mẫu lớp $c$, tỷ lệ lớp là $p_c=N_c/N$. Tỷ lệ loại mẫu là $100(N_{raw}-N_{clean})/N_{raw}$.

### SAU cell 4 — Kết quả kiểm tra

Tập gốc có 50.000 mẫu, mỗi lớp 25.000 mẫu; không có giá trị thiếu. Loại 418 dòng trùng (0,836%) còn 49.582 mẫu: 24.884 positive (50,19%) và 24.698 negative (49,81%). Chênh lệch tỷ lệ lớp nhỏ nên chưa có lý do áp dụng oversampling hay undersampling. Chia phân tầng sẽ giúp duy trì tỷ lệ này. Tuy nhiên, loại trùng toàn dòng chưa bảo đảm nội dung tương đương sau chuẩn hóa không trùng nhau, vì vậy cần kiểm tra lại trước khi chia tập.

## EDA

### TRƯỚC cell 9 — Định nghĩa độ dài và tần suất

Với văn bản $d$, đặt $L_c(d)=|d|$ là số ký tự (bao gồm khoảng trắng), $L_w(d)=|\mathrm{split}(d)|$ là số token tách theo khoảng trắng. Tần suất từ $t$ trong lớp $c$ được tính bằng $f_c(t)=\sum_{d:y_d=c}\sum_{u\in T(d)}\mathbf{1}(u=t)$.

Hai quy tắc đếm phục vụ hai mục đích khác nhau: độ dài đo trên văn bản gốc bằng `split`, còn tần suất EDA được tính sau giải mã HTML, lowercase, bỏ thẻ HTML và tách bằng regex giữ dấu nháy nội từ. Do vậy tổng token của hai phép đo không nhất thiết bằng nhau. Số ký tự Python là số code point, không phải số byte UTF-8.

### TRƯỚC cell 11 — Histogram độ dài

Histogram mật độ chia miền độ dài thành các khoảng. Với khoảng $j$ có độ rộng $h_j$, chứa $n_{cj}$ mẫu lớp $c$, chiều cao là $n_{cj}/(N_ch_j)$. Diện tích toàn bộ histogram của từng lớp xấp xỉ 1. Sử dụng 40 bins và chuẩn hóa từng lớp độc lập (`common_norm=False`) để so sánh hình dạng thay vì số lượng mẫu.

### SAU cell 11 — Phân tích phân phối

Phân phối độ dài có đuôi phải: phần lớn đánh giá tương đối ngắn nhưng tồn tại một số văn bản rất dài. Hai lớp có vùng phân phối chồng lấp đáng kể. Histogram gợi ý độ dài đơn lẻ không phải tín hiệu phân lớp mạnh; kết luận này cần được đối chiếu bằng thống kê mô tả và kiểm định thứ hạng ở cell tiếp theo. Việc dùng 40 bins có thể che khuất khác biệt nhỏ, đặc biệt ở phần đầu phân phối.

### TRƯỚC cell 15 — Thống kê và kiểm định Mann–Whitney U

Trung bình $\bar{x}=\frac1n\sum_i x_i$, độ lệch chuẩn mẫu $s=\sqrt{\frac{\sum_i(x_i-\bar{x})^2}{n-1}}$. Trung vị ít nhạy với giá trị cực đoan hơn trung bình. Boxplot biểu diễn trung vị, tứ phân vị $Q_1,Q_3$ và khoảng tứ phân vị $IQR=Q_3-Q_1$; râu mặc định kéo đến điểm quan sát trong giới hạn $1.5IQR$.

Do độ dài lệch phải, sử dụng kiểm định phi tham số Mann–Whitney U hai phía. Giả thuyết không là hai nhóm có cùng phân phối; giả thuyết đối là phân phối khác nhau theo nghĩa thứ hạng. Gộp hai nhóm, xếp hạng (đồng hạng dùng hạng trung bình), rồi tính:

$$U_1=R_1-\frac{n_1(n_1+1)}2,\qquad U_2=n_1n_2-U_1.$$

Với $R_1$ là tổng hạng nhóm thứ nhất. Hai kiểm định (số từ và số ký tự) được hiệu chỉnh Bonferroni: $p_{adj}=\min(1,2p)$; bác bỏ giả thuyết không nếu $p_{adj}<0.05$. Kiểm định không mặc nhiên là kiểm định trung vị nếu hình dạng phân phối khác nhau.

### SAU cell 15 — Kết quả độ dài

| Chỉ số | Negative | Positive |
|---|---:|---:|
| Trung bình số từ | 229,60 | 233,09 |
| Trung vị số từ | 174 | 172 |
| Trung bình ký tự | 1.294,74 | 1.326,28 |
| Trung vị ký tự | 974 | 969 |
| Số từ tối đa | 1.522 | 2.470 |
| Số ký tự tối đa | 8.969 | 13.704 |

Positive có trung bình cao hơn nhưng trung vị thấp hơn, phù hợp với ảnh hưởng của đuôi dài. Sau Bonferroni, p-value số ký tự là 0,405704 và số từ là 0,070010 (trước hiệu chỉnh 0,035005). Không bác bỏ giả thuyết không ở mức 5% cho cả hai phép đo. Xác suất ưu thế ước lượng $U/(n_1n_2)$ gần 0,5 ở cả hai chỉ số (khoảng 0,503 và 0,505), gợi ý hiệu ứng nhỏ. Không bác bỏ không có nghĩa chứng minh hai phân phối giống nhau; độ dài vẫn có thể hữu ích khi kết hợp đặc trưng khác. Ưu tiên khảo sát nội dung từ vựng thay vì dựa riêng vào độ dài.

### TRƯỚC cell 18 — Type–Token Ratio

Type là một token phân biệt; token là một lần xuất hiện. Độ đa dạng từ vựng được mô tả bằng:

$$TTR_c=\frac{|V_c|}{\sum_{t\in V_c}f_c(t)}.$$

TTR phụ thuộc mạnh vào số token của corpus: khi corpus lớn, số lần lặp tăng và TTR thường giảm. Vì vậy so sánh giữa các lớp chỉ mang tính mô tả nếu chưa kiểm soát kích thước mẫu.

### SAU cell 18 — Kết quả TTR

Negative có 79.064 type trên 5.663.355 token (TTR 1,3961%); positive có 82.890 type trên 5.796.109 token (1,4301%). Chênh lệch chỉ khoảng 0,034 điểm phần trăm. Không thể kết luận positive đa dạng ngôn ngữ hơn một cách có ý nghĩa khi chưa lấy mẫu cùng kích thước hoặc đánh giá độ biến thiên. TTR thấp ở quy mô hàng triệu token phản ánh sự lặp lại phổ biến, không đồng nghĩa nội dung nghèo nàn.

### TRƯỚC cell 21 — WordCloud

WordCloud ánh xạ tần suất sang kích thước chữ. Với $f_{max}$ là tần suất lớn nhất trong lớp, code dùng $s(t)=9+43\sqrt{f_c(t)/f_{max}}$. Căn bậc hai nén chênh lệch giữa từ rất phổ biến và từ ít phổ biến hơn. Tối đa 80 từ được xét theo thứ tự giảm dần tần suất; thuật toán tìm vị trí từ tâm ra ngoài, kiểm tra bounding box để tránh chồng lấp và bỏ từ không đặt được.

### SAU cell 21 — Phân tích WordCloud

Các từ chức năng như `the`, `a`, `and`, `of` có tần suất cao ở cả hai lớp, làm lu mờ tín hiệu cảm xúc. Cỡ chữ chuẩn hóa theo cực đại riêng từng lớp, nên không thể so trực tiếp số lượt giữa hai hình qua kích thước chữ. Từ không xuất hiện trên hình có thể do giới hạn vị trí chứ không phải không có trong corpus. Cần kết hợp bảng tần suất để kiểm chứng.

### TRƯỚC cell 23 — WordCloud sau lọc stop words

Stop words là các từ phổ biến thường mang ít thông tin chủ đề. Với danh sách $S$, tập từ hiển thị là $V'=\{t\in V:t\notin S,\ t.\mathrm{isalpha()}\}$. Phép lọc ở đây chỉ phục vụ trực quan, không thay đổi dữ liệu huấn luyện. Điều kiện `isalpha()` còn loại token chứa dấu nháy hoặc chữ số.

### SAU cell 23 — Phân tích sau lọc

Việc loại từ chức năng giúp các từ nội dung và từ đánh giá như `bad`, `great`, `love` dễ nhận thấy hơn. Tuy vậy, danh sách mặc định có thể loại cả từ phủ định; trực quan không đủ để kết luận nên lọc trong mô hình. Milestone 11 sẽ kiểm tra trực tiếp bằng phân loại cảm xúc. Cần phân biệt tác động của stop words với điều kiện chỉ giữ chữ cái.

### TRƯỚC cell 25 — Top-50 từ

Sắp xếp $f_c(t)$ giảm dần và lấy 50 từ đầu mỗi lớp. Bảng số đếm bổ sung thông tin định lượng cho WordCloud. Khi so sánh hai lớp có tổng token khác nhau, nên dùng tần suất tương đối $f_c(t)/\sum_u f_c(u)$; code hiện hiển thị số đếm tuyệt đối.

### SAU cell 25 — Phân tích từ phổ biến

`the` đứng đầu ở cả hai lớp (322.825 negative và 340.076 positive). `movie` xuất hiện 49.170 lần ở negative và 37.300 lần ở positive; `film` lần lượt 36.311 và 40.888. Các từ này phản ánh miền dữ liệu chung. `not` xuất hiện 32.065 và 28.202 lần, trong khi `good` xuất hiện 14.574 và 14.965 lần. Tần suất gần nhau của `good` cho thấy không thể gán cố định sắc thái cho một từ chỉ từ số đếm; cụm `not good` là ví dụ động lực cho n-gram. Các số đếm trên không phải phép đo khả năng dự đoán riêng của từng từ; cần kiểm tra trong mô hình.

### TRƯỚC cell 28 — Định luật Zipf

Định luật Zipf mô tả quan hệ giữa thứ hạng $r$ và tần suất $f(r)=Cr^{-\alpha}$, với trường hợp tham chiếu $\alpha=1$. Trên thang log:

$$\log_{10} f(r)=a+\beta\log_{10}r,\qquad \beta=-\alpha.$$

Code hồi quy tuyến tính với hệ số góc tự do, báo cáo $R^2=1-SSE/SST$ và $|\hat\beta+1|$. Đường tham chiếu cố định dốc -1 có hệ số chặn $a_0=\frac1{|V|}\sum_r(\log_{10}f(r)+\log_{10}r)$, giúp so sánh hình dạng ở thang tần suất phù hợp.

### SAU cell 28 — Phân tích Zipf

| Lớp | Hệ số góc | Độ lệch so với -1 | $R^2$ |
|---|---:|---:|---:|
| Negative | -1,604 | 0,604 | 0,978 |
| Positive | -1,612 | 0,612 | 0,975 |

Hai lớp có xu hướng giảm tần suất theo hạng tương tự nhau, nhưng dốc hơn đáng kể so với mốc Zipf lý tưởng. $R^2$ cao chỉ chứng tỏ hồi quy log–log tự do phù hợp, không chứng minh số mũ bằng 1 hay xác nhận phân phối power law bằng kiểm định chính thức. Các token hiếm và nhiều hạng đồng tần suất có thể ảnh hưởng phép khớp. Kết quả tạo động lực xem xét ngưỡng `min_df` và trọng số IDF, nhưng không tự xác định ngưỡng tối ưu.

## Milestone 8 — Tổng kết EDA (thay cell 30)

Dữ liệu cân bằng nhãn, không thiếu giá trị, nhưng có trùng lặp và nhiễu HTML. Độ dài không cho thấy khác biệt đủ mạnh qua kiểm định đã hiệu chỉnh. TTR và Zipf phản ánh sự lặp lại cùng đuôi từ vựng hiếm; từ chức năng chiếm ưu thế trong bảng tần suất. Vì vậy, định hướng là chuẩn hóa nhiễu, kiểm tra trùng nội dung sau chuẩn hóa, chia phân tầng, khảo sát đơn vị token và biểu diễn có khả năng giữ ngữ cảnh cục bộ. EDA thực hiện trên toàn bộ dữ liệu trước khi chia; nếu các quan sát này được dùng để lựa chọn mô hình, test không hoàn toàn độc lập với quyết định thiết kế. Nên thực hiện EDA định hướng mô hình trên train trong quy trình đánh giá nghiêm ngặt.

## Milestone 9 — Chuẩn hóa văn bản

### TRƯỚC cell 33 — Pipeline chuẩn hóa

Chuẩn hóa ánh xạ nhiều dạng bề mặt về dạng thống nhất nhằm giảm phân mảnh từ vựng. Các bước gồm giải mã thực thể HTML và lowercase, thay thẻ HTML bằng khoảng trắng, bỏ URL, bỏ mention và giữ nội dung hashtag, thu gọn khoảng trắng, bỏ số đứng riêng và lọc ký tự ngoài ASCII chữ cái, chữ số, khoảng trắng và dấu nháy đơn nội từ, cuối cùng thu gọn khoảng trắng lần nữa. Giữ hai phiên bản: `tokenization_text` còn dấu câu phục vụ tách câu, và `normalized_text` phục vụ các mô hình từ vựng.

Không nên coi chuẩn hóa là bảo toàn hoàn toàn ngữ nghĩa: uppercase, dấu chấm than, số điểm phim và dấu nháy cong có thể mang thông tin. Regex hiện không chuyển dấu nháy cong sang thẳng ở pipeline mô hình (khác EDA), nên `isn’t` có thể bị tách. Nhãn bước `Tokenizing` thực chất chỉ chuẩn hóa khoảng trắng, chưa áp dụng tokenizer NLTK/BPE.

### SAU cell 33 — Kiểm tra cài đặt

Hai assertion kiểm tra việc giữ `covid19`, `isn't`, nội dung hashtag và loại mention/số thuần; đồng thời kiểm tra phiên bản còn dấu câu. Notebook không ghi lỗi tại cell này. Các kiểm thử minh họa chưa bao phủ Unicode, HTML bất thường, URL không có tiền tố hay câu phủ định dùng dấu nháy cong.

### TRƯỚC cell 34 — Định lượng thay đổi từ vựng

Với $V_i$ là tập type sau bước $i$, số type thêm/mất lần lượt là $|V_i\setminus V_{i-1}|$ và $|V_{i-1}\setminus V_i|$. Tỷ lệ thay đổi so với gốc và tỷ lệ giữ nguyên là:

$$C_i=100\frac{|V_i\triangle V_0|}{|V_0|},\qquad R_i=100\frac{|V_i\cap V_0|}{|V_0|}.$$

Đây là so sánh tập chuỗi phân biệt, không phải tỷ lệ token bị xóa. $C_i$ có thể vượt 100% nếu có nhiều type mới. Mức giảm kích thước từ vựng là $100(1-|V_i|/|V_0|)$, khác với $C_i$.

### TRƯỚC cell 35 — Thực nghiệm theo từng bước

Áp dụng chuỗi biến đổi lên toàn bộ 49.582 đánh giá dùng cho EDA, lưu trạng thái trung gian để đo từ vựng, tổng token và độ dài trung bình theo cùng quy tắc `split`. Sau khi thống kê, chỉ giữ hai phiên bản cần cho các milestone tiếp theo.

### SAU cell 35 — Phân tích kết quả chuẩn hóa

| Bước | Vocabulary | Tổng token |
|---|---:|---:|
| Gốc | 438.729 | 11.470.804 |
| Chữ thường | 390.931 | 11.470.804 |
| Bỏ HTML | 365.396 | 11.357.094 |
| Bỏ URL | 365.226 | 11.356.912 |
| Mention/hashtag | 365.134 | 11.356.919 |
| Tokenizing | 365.134 | 11.356.919 |
| Bỏ ký tự đặc biệt/số | 110.485 | 11.397.427 |
| Khoảng trắng cuối | 110.485 | 11.397.427 |

Vocabulary giảm 74,82%, nhưng tổng token chỉ giảm khoảng 0,64%. Lowercase giảm 47.798 type ròng; bước lọc ký tự/số giảm 254.649 type ròng, dù tạo thêm 40.508 token do dấu câu được thay bằng khoảng trắng. URL và mention/hashtag chỉ tác động nhỏ lên kích thước từ vựng. Tỷ lệ thay đổi 99,61% và giữ nguyên type 12,79% không có nghĩa 99,61% nội dung bị mất; nhiều type đổi dạng bề mặt. Chưa có ablation phân loại từng bước nên không thể khẳng định mọi phép lọc đều cải thiện F1.

### TRƯỚC cell 36 — Trực quan độ dài theo bước

Biểu đồ đường theo dõi trung bình $\bar L_i=\frac1N\sum_d L_i(d)$; boxplot bổ sung trung vị và độ phân tán. Ẩn điểm ngoài râu để nhìn rõ phần trung tâm, không loại các mẫu đó khỏi phép tính thống kê.

### SAU cell 36 — Kết luận chuẩn hóa

Số từ trung bình giảm từ 231,35 xuống 229,87 (khoảng 0,64%), số ký tự từ 1.310,57 xuống 1.249,67 (khoảng 4,65%). Bước cuối chỉ thu gọn khoảng trắng nên không đổi số token tách bằng `split`. Chuẩn hóa giảm đáng kể số dạng từ cần biểu diễn mà giữ gần nguyên độ dài theo token; đây là bằng chứng về giảm phân mảnh, không phải bằng chứng trực tiếp về bảo toàn ngữ nghĩa.

## Milestone 10 — Chia tập và tokenization

### TRƯỚC cell 39 — Chia phân tầng và kiểm soát trùng lặp

Loại văn bản rỗng và giữ một mẫu cho mỗi nội dung `normalized_text`. Chia 80/20 với seed 42, stratify theo nhãn để $N_{test,c}/N_{test}\approx N_c/N$. Các bộ từ vựng học được phải fit trên train (hoặc phần huấn luyện của fold), sau đó chỉ transform validation/test. Kiểm tra giao hai tập nội dung chuẩn hóa bằng assertion.

### SAU cell 39 — Kết quả chia tập

Loại thêm 6 mẫu, còn 49.576. Train có 39.660 mẫu (19.904 positive, 19.756 negative); test có 9.916 mẫu (4.977 positive, 4.939 negative). Assertion xác nhận không có nội dung chuẩn hóa trùng chính xác giữa train và test. Chưa kiểm tra near-duplicate hoặc nhóm đánh giá cùng phim. Việc giữ bản đầu nếu hai nội dung chuẩn hóa có nhãn mâu thuẫn cũng cần được kiểm tra riêng; output không phân tách 6 mẫu theo nguyên nhân.

### TRƯỚC cell 43 — So sánh bốn chiến lược tokenization

Tokenization biến văn bản thành chuỗi đơn vị $T(d)=(t_1,\ldots,t_m)$. Word-level dùng NLTK `word_tokenize` (có thể tách `don't` thành `do`, `n't`); sentence-level dùng Punkt phân đoạn câu; character-level lấy từng ký tự kể cả khoảng trắng. BPE (Byte Pair Encoding) khởi tạo từ đơn vị ký tự rồi lặp chọn cặp liền kề có tần suất lớn nhất và gộp:

$$ (a^*,b^*)=\arg\max_{(a,b)} f(a,b). $$

Tokenizer BPE của Hugging Face dùng `Whitespace` pre-tokenizer, vocabulary mục tiêu 5.000 gồm `[UNK]`, `[PAD]`, học trên train. Đây không phải byte-level BPE với đủ 256 byte cơ sở.

Các chỉ số trên cùng đầu vào `tokenization_text`:

$$V_{train}=\bigcup_{d\in train}T(d),\quad OOV=100\frac{\sum_{d\in test}\sum_{t\in T(d)}\mathbf1[t\notin V_{train}]}{\sum_{d\in test}|T(d)|},\quad \bar L=\frac{\sum_{d\in test}|T(d)|}{N_{test}}.$$

Với BPE, OOV đếm `[UNK]` và vocabulary lấy từ tokenizer đã học. Vocabulary nhỏ giảm số đơn vị cần lưu; chuỗi ngắn có thể giảm chi phí xử lý. Các chỉ số không đo trực tiếp khả năng phân loại hay hiểu ngữ nghĩa.

### SAU cell 43 — Kết quả và lựa chọn

| Tokenizer | Vocabulary train | OOV test (%) | Token/test review |
|---|---:|---:|---:|
| Word NLTK | 130.487 | 0,710 | 265,191 |
| Sentence Punkt | 469.892 | 96,832 | 12,139 |
| Character | 155 | 0,000 | 1.288,922 |
| BPE | 5.000 | 0,000 | 319,170 |

BPE giảm vocabulary khoảng 96,17% so với NLTK word, đổi lại chuỗi dài hơn khoảng 20,35%. Character có vocabulary nhỏ nhất nhưng chuỗi dài gần 4,86 lần word. Sentence có OOV cao do câu hoàn chỉnh hiếm khi lặp chính xác; điều này không đánh giá khả năng của sentence embedding. OOV 0,000% là giá trị hiển thị làm tròn, không chứng minh khả năng bao phủ mọi văn bản mới.

BPE có sự cân bằng đáng chú ý về cấu trúc token, nhưng chưa được đưa vào cùng bộ phân loại để đo F1. Milestone 12–13 thực tế dùng tách khoảng trắng trên `normalized_text`, không dùng tokenizer NLTK hoặc BPE đã học; do đó không được diễn giải rằng BPE là tokenizer của pipeline cuối. Đây là hai nhánh thực nghiệm với mục tiêu khác nhau.

## Milestone 11 — Tác động của stop words

### TRƯỚC cell 46 — Cơ sở lý thuyết và thiết kế giả thuyết

Stop words là tập từ được loại trước khi vector hóa. Trong phân loại cảm xúc, từ phủ định (`not`, `no`), chỉ mức độ (`very`, `really`) và tương phản (`but`, `however`) có thể thay đổi sắc thái của từ nội dung. So sánh ba cấu hình: không lọc danh sách, danh sách tiếng Anh mặc định của scikit-learn, và danh sách tùy chỉnh $S_{custom}=S_{default}\setminus P$ với $P$ là tập từ được bảo vệ.

Giả thuyết H1: lọc stop words giảm từ vựng và có thể tăng MI trung bình; H2: loại các từ mang sắc thái làm giảm hiệu năng so với baseline; H3: danh sách tùy chỉnh giảm từ vựng và bảo toàn hiệu năng tốt hơn mặc định.

CountVectorizer biểu diễn văn bản bằng số lần xuất hiện $x_{dt}=f(t,d)$. Với mỗi đặc trưng $X_t$ là số lần xuất hiện (bao gồm 0) và nhãn $Y$, mutual information được tính bằng:

$$I(X_t;Y)=\sum_{x,y}p(x,y)\ln\frac{p(x,y)}{p(x)p(y)},\qquad \overline I=\frac1{|V|}\sum_{t\in V} I(X_t;Y).$$

MI đo mức phụ thuộc thống kê, không chỉ quan hệ tuyến tính. Log tự nhiên cho đơn vị nat. Code tính MI bằng bảng chéo số đếm và nhãn trên train, không nhị phân hóa sự xuất hiện từ.

Multinomial Naive Bayes dự đoán theo:

$$\hat y=\arg\max_c\left[\log P(c)+\sum_{t\in V} x_{dt}\log P(t\mid c)\right],\qquad P(t\mid c)=\frac{N_{ct}+\alpha}{\sum_uN_{cu}+\alpha |V|}.$$

$N_{ct}$ là tổng số lượt của từ $t$ trong lớp $c$; mặc định dùng smoothing $\alpha=1$. Mô hình giả định độc lập có điều kiện giữa các đơn vị từ, vì vậy chưa mô hình hóa thứ tự từ. Ba cấu hình dùng chung phép chia và regex `(?u)\b[a-z][a-z']+\b`. Baseline giữ mọi token phù hợp regex, không có nghĩa giữ mọi token gốc: từ một ký tự và một số dạng chứa số bị loại. Vocabulary và MI học trên train; hiệu năng đo trên test.

Với từng lớp $c$, $P_c=TP_c/(TP_c+FP_c)$, $R_c=TP_c/(TP_c+FN_c)$, $F1_c=2P_cR_c/(P_c+R_c)$. Macro-F1 là trung bình F1 từng lớp, không phải trung bình điều hòa của macro-precision và macro-recall. Accuracy là tỷ lệ dự đoán đúng. Các chỉ số này được sử dụng thống nhất ở những phần sau.

### TRƯỚC cell 47 — Kiểm tra cơ chế lọc phủ định

Dùng analyzer thực tế của mỗi CountVectorizer để quan sát token sau lọc trên cùng năm câu minh họa. Nếu hai câu có sắc thái khác nhau trở thành cùng chuỗi token, BoW sẽ không phân biệt được chúng từ nội dung đó. Đây là kiểm tra cơ chế, không phải phép đo độ chính xác trên corpus.

### SAU cell 47 — Phân tích ví dụ

Danh sách mặc định biến cả `the film is good` và `the film is not good` thành `[film, good]`; cả `there is suspense` và `there is no suspense` thành `[suspense]`. Danh sách tùy chỉnh giữ `not`, `no`, `very`, giúp phân biệt các ví dụ. Tuy nhiên, giữ một token phủ định không đảm bảo Naive Bayes hiểu phạm vi phủ định. Ngoài ra, analyzer regex hiện không tách từ rút gọn theo NLTK như Milestone 10; bảo vệ `n't` không tự động bảo đảm nhận diện tất cả từ phủ định rút gọn.

### TRƯỚC cell 48 — So sánh định lượng

Đánh giá ba cấu hình theo cùng quy trình fit/transform và mô hình Naive Bayes. Mức giảm từ vựng so với baseline là $100(1-|V_s|/|V_{base}|)$. Dùng MI trung bình để khảo sát tín hiệu từ riêng lẻ và Macro-F1 để đánh giá hiệu năng tổng thể. Đây là một phép chia cố định, không có cross-validation hay khoảng tin cậy.

### SAU cell 48 — Kết quả và đánh giá giả thuyết

| Cấu hình | Vocabulary | Giảm (%) | Accuracy | Precision macro | Recall macro | F1 macro |
|---|---:|---:|---:|---:|---:|---:|
| Giữ toàn bộ | 99.585 | 0 | 0,8544 | 0,8557 | 0,8545 | 0,8543 |
| Mặc định | 99.273 | 0,313 | 0,8593 | 0,8600 | 0,8594 | 0,8593 |
| Tùy chỉnh | 99.297 | 0,289 | 0,8612 | 0,8621 | 0,8613 | 0,8612 |

- **H1:** được ủng hộ về giảm vocabulary nhưng không về tăng MI. MI trung bình hiển thị khoảng $5,5\times10^{-5}$, $5,2\times10^{-5}$ và $5,3\times10^{-5}$ nat tương ứng. Giá trị trung bình được tính trên các tập đặc trưng khác nhau, nên không thể xem chênh lệch là mức thay đổi thông tin của cùng tập từ. Số chữ số hiển thị không đủ để khẳng định giá trị chính xác hơn.
- **H2:** chưa được ủng hộ ở mức hiệu năng tổng thể. Mặc định tăng F1 0,50 điểm phần trăm so với baseline, mặc dù ví dụ cho thấy mất tín hiệu phủ định. Lợi ích giảm nhiễu có thể bù mất mát ở một số câu; cần phân tích riêng nhóm câu phủ định để kiểm chứng.
- **H3:** được ủng hộ ở mức mô tả. Tùy chỉnh giữ thêm 24 type so với mặc định và tăng F1 0,19 điểm phần trăm; so với baseline tăng 0,69 điểm phần trăm. Chênh lệch nhỏ cần kiểm tra độ ổn định bằng nhiều fold hoặc bootstrap ghép cặp.

**Quyết định:** danh sách tùy chỉnh tốt nhất trong thí nghiệm Naive Bayes này. Tuy nhiên, Milestone 12–13 không áp dụng danh sách đó; không thể xem đây là quyết định đã tích hợp vào pipeline cuối. Việc so sánh cấu hình trên test cũng làm tập test tham gia lựa chọn phương pháp; nên chuyển so sánh stop words vào validation/CV trên train nếu cần đánh giá cuối độc lập.

## Milestone 12 — Stemming và Lemmatization

### TRƯỚC cell 51 — Thiết kế thực nghiệm chuẩn hóa hình thái

Stemming rút gọn từ theo quy tắc hình thái (ví dụ `playing`, `played` có thể cùng về `play`), không bắt buộc kết quả là từ có nghĩa. Lemmatization tìm dạng từ điển dựa trên từ loại và tri thức từ vựng. Porter và Snowball là các stemmer dựa trên quy tắc; WordNet lemmatizer sử dụng POS để chọn cách biến đổi phù hợp. Gộp biến thể có thể giảm chiều và tăng số lần quan sát mỗi đặc trưng, nhưng có nguy cơ over-stemming (gộp các từ khác nghĩa) hoặc under-stemming (không gộp đủ các biến thể).

So sánh **bốn** cấu hình thực tế: Baseline, Porter, Snowball, WordNet + POS. Cả bốn dùng token tách khoảng trắng trên `normalized_text`, TF-IDF với `min_df=2` và Logistic Regression $C=1$. Dùng 5-fold stratified CV, shuffle, seed 42 trên 39.660 mẫu train. Trong mỗi fold, chỉ học vocabulary và IDF từ phần huấn luyện. Tài nguyên POS tagger và WordNet được tải nếu thiếu.

Logistic Regression mô hình hóa $P(y=1\mid x)=\sigma(w^Tx+b)$, với $\sigma(z)=1/(1+e^{-z})$, tối ưu log-loss và regularization L2. Dạng mục tiêu khái quát:

$$\min_{w,b}\sum_i\log(1+e^{-y_i(w^Tx_i+b)})+\lambda\|w\|_2^2,$$

với $y_i\in\{-1,+1\}$; $C$ điều khiển nghịch với cường độ regularization. Giữ classifier cố định để quan sát tác động của chuẩn hóa từ, không phải để tìm classifier tốt nhất.

### TRƯỚC cell 52 — Cài đặt phép biến đổi và collision

Baseline ánh xạ đồng nhất $g(t)=t$. Porter/Snowball dùng $g(t)$ theo quy tắc hậu tố và hình thái; WordNet dùng $g(t,p)$, trong đó $p$ là POS suy ra từ ngữ cảnh. Code ánh xạ Penn Treebank tag bắt đầu J/V/N/R sang tính từ/động từ/danh từ/trạng từ, giữ nguyên token thuộc nhóm khác. Dùng cache để tránh tính lại cùng phép biến đổi; với WordNet, POS tagging vẫn cần thực hiện trên từng chuỗi.

Đặt $P=\{(t,g(t,p))\}$ là tập cặp phân biệt quan sát được trên train và $V_{out}=\{g(t,p)\}$ là tập dạng đầu ra. Collision được đo bằng:

$$Collision=100\frac{|P|-|V_{out}|}{|P|}.$$

Khi ánh xạ không phụ thuộc ngữ cảnh, $|P|$ bằng số type gốc; với WordNet + POS, một type có thể sinh nhiều dạng, nên collision không đồng nhất với tỷ lệ giảm vocabulary. Collision đo mức gộp chuỗi, không tự phân biệt gộp đúng hay gộp sai về ngữ nghĩa. Các nhóm collision được thu thập để kiểm tra định tính.

### TRƯỚC cell 53 — Đánh giá một fold và đo tài nguyên

TF-IDF dùng $idf(t)=\ln[(1+N)/(1+df_t)]+1$ và chuẩn hóa L2 từng văn bản (công thức chi tiết ở Milestone 13). Học trên train fold, transform validation fold, đo Accuracy, Precision, Recall và F1 macro. Đo thời gian vector hóa train, huấn luyện (giới hạn BLAS một luồng) và transform + predict validation bằng `perf_counter`.

Ma trận CSR lưu giá trị khác 0, chỉ số cột và con trỏ dòng. Bộ nhớ theo MiB:

$$M_{CSR}=\frac{bytes(data)+bytes(indices)+bytes(indptr)}{2^{20}}.$$

Đây là kích thước ba mảng CSR của ma trận train, không phải peak RAM, không bao gồm cache, vocabulary, mô hình, danh sách token hay các object Python.

### TRƯỚC cell 54 — Tổng hợp CV

Dùng cùng các fold cho mọi cấu hình để giảm ảnh hưởng ngẫu nhiên của việc chia tập. Với điểm $s_k$ trên fold $k$, báo cáo $\bar s=\frac15\sum_k s_k$ và $SD=\sqrt{\frac15\sum_k(s_k-\bar s)^2}$ (`ddof=0`). Vocabulary/collision tính trên toàn bộ train trước `min_df`; chiều đặc trưng và bộ nhớ là trung bình từng fold sau `min_df`, nên hai loại số liệu không trùng nhau. Tokenization, POS tagging và chuẩn hóa hình thái được thực hiện trước khi lặp CV; các bước này không học tham số từ nhãn hay IDF của validation fold. Tuy nhiên, thời gian preprocessing là của toàn bộ train, không phải thời gian riêng từng fold.

### TRƯỚC cell 55 — Chạy thực nghiệm và quy tắc chọn

Chạy bốn cấu hình, chọn theo Macro-F1 CV trung bình lớn nhất. So sánh thêm mức gộp từ, chiều, bộ nhớ và thời gian để đánh giá lợi ích tài nguyên. Thời gian đo trên môi trường hiện tại, không đại diện cho mọi cấu hình máy.

### SAU cell 55 — Kết quả chuẩn hóa hình thái

| Phương pháp | Vocabulary | Collision (%) | Accuracy | F1 macro | SD F1 |
|---|---:|---:|---:|---:|---:|
| Baseline | 100.580 | 0,0000 | 0,8922 | 0,8922 | 0,0023 |
| Porter | 72.715 | 27,7043 | 0,8904 | 0,8904 | 0,0016 |
| Snowball | 63.403 | 36,9626 | 0,8907 | 0,8907 | 0,0017 |
| WordNet + POS | 89.553 | 16,7661 | 0,8896 | 0,8896 | 0,0016 |

Snowball có mức gộp lớn nhất và giảm vocabulary khoảng 36,96%; Porter giảm 27,70%; WordNet giảm khoảng 10,96% vocabulary gốc (khác collision 16,77% vì POS có thể tạo nhiều dạng đầu ra). Baseline đạt F1 cao nhất; chênh lệch với Porter, Snowball và WordNet lần lượt 0,18; 0,15; 0,26 điểm phần trăm. Các chênh lệch cùng bậc với SD giữa các fold, nhưng SD không phải kiểm định chênh lệch ghép cặp. Không đủ bằng chứng để khẳng định stemming hay lemmatization luôn làm giảm chất lượng phân loại. Các dạng biến tố có thể mang tín hiệu cảm xúc hoặc gộp từ làm mất phân biệt; đây là giả thuyết cần đối chiếu nhóm collision. Code thu thập ví dụ collision nhưng lệnh display bị comment nên output không hỗ trợ kết luận về từ cụ thể.

| Phương pháp | Chiều TB/fold | NNZ TB/fold | CSR (MiB) | Tiền xử lý riêng (s) | Vector hóa (s) | Fit (s) | Inference (s) |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline | 52.639,2 | 4.364.321,8 | 50,0667 | 0 | 1,2440 | 0,3230 | 0,2766 |
| Porter | 36.256,2 | 4.238.020,8 | 48,6213 | 1,1415 | 1,1564 | 0,5131 | 0,2598 |
| Snowball | 32.624,0 | 4.202.980,8 | 48,2203 | 0,8098 | 1,1758 | 0,4549 | 0,2650 |
| WordNet + POS | 44.056,2 | 4.141.873,6 | 47,5210 | 3,1340 | 1,5225 | 0,7460 | 0,3450 |

Snowball giảm khoảng 38,02% chiều nhưng chỉ giảm khoảng 3,69% bộ nhớ CSR vì dung lượng chủ yếu phụ thuộc NNZ. WordNet giảm khoảng 5,08% CSR nhưng POS tagging riêng mất 158,9292 giây, cao hơn nhiều so với 3,1340 giây lemmatization riêng; tokenization chung mất 1,2019 giây. Giảm số chiều không bảo đảm fit nhanh hơn, như các thời gian Logistic Regression ở bảng. Tổng thời gian thực tế còn có chi phí khác chưa đo.

**Quyết định:** giữ Baseline (`best_lexical`) vì có F1 cao nhất trong CV, không tốn chi phí biến đổi hình thái và phù hợp mục tiêu phân loại hiện tại. Nếu ưu tiên giảm số chiều, Snowball là phương án đánh đổi đáng khảo sát thêm. 

## Vector hóa văn bản và phân tích không gian đặc trưng:

### TRƯỚC cell 59 — BoW, TF-IDF n-gram và Word2Vec

Vector hóa chuyển văn bản độ dài bất kỳ thành vector số cố định chiều. Tất cả phương pháp dùng văn bản làm sạch và lựa chọn hình thái `best_lexical` từ Milestone 12 (Baseline trong output hiện tại). BoW/TF-IDF dùng `tokenizer=str.split`, `token_pattern=None`, `lowercase=False`, `min_df=2`; không dùng BPE hoặc NLTK word tokenizer. `min_df=2` loại đặc trưng xuất hiện trong dưới hai văn bản train, khác với ngưỡng đếm lượt token của Word2Vec.

**Bag of Words (BoW).** Với vocabulary $V$, $x_d=(f(t_1,d),\ldots,f(t_{|V|},d))$. BoW giữ số lượt nhưng bỏ thứ tự; văn bản dài thường có norm lớn hơn, và từ phổ biến có thể chi phối vector.

**TF-IDF.** Giảm trọng số từ xuất hiện ở nhiều văn bản:

$$tf(t,d)=f(t,d),\quad idf(t)=\ln\frac{1+N}{1+df(t)}+1,\quad z_{dt}=tf(t,d)idf(t).$$

Vector đầu ra chuẩn hóa L2: $x_d=z_d/\|z_d\|_2$ nếu norm khác 0. Công thức khớp mặc định `smooth_idf=True`, `sublinear_tf=False`, `norm='l2'` của cài đặt. IDF học riêng trên phần huấn luyện.

**N-gram.** Với chuỗi $t_1,\ldots,t_m$, n-gram liên tiếp là $(t_i,\ldots,t_{i+n-1})$ với $1\le i\le m-n+1$. Unigram, bigram và trigram ở đây lần lượt là `(1,1)`, `(2,2)`, `(3,3)` — không cộng dồn các bậc. Bigram giữ cụm `not good`, trigram giữ ngữ cảnh dài hơn nhưng dễ gặp tổ hợp hiếm. Vì pipeline đã bỏ dấu câu, n-gram có thể vượt qua ranh giới câu.

**Word2Vec.** Skip-gram with negative sampling (SGNS) học vector từ trung tâm $v_w$ và vector ngữ cảnh $u_c$ bằng cách tối đa hóa mục tiêu cho một cặp dương:

$$\log\sigma(v_w^Tu_c)+\sum_{j=1}^{K}\log\sigma(-v_w^Tu_{n_j}),\quad P_n(t)=\frac{f(t)^{0.75}}{\sum_u f(u)^{0.75}}.$$

Cài đặt tự xây bằng NumPy/SciPy: vector 64 chiều, giữ từ xuất hiện ít nhất hai lượt, context offset trong khoảng $[-5,-1]\cup[1,5]$, mỗi trung tâm lấy một offset ngẫu nhiên, bỏ cặp vượt ranh giới văn bản, lấy 5 negative samples, bỏ gradient âm khi negative trùng positive. Huấn luyện 5 epoch, mỗi epoch lấy tối đa 1.000.000 vị trí trung tâm không hoàn lại trong epoch, batch 512, learning rate giảm từ 0,05 đến 0,01. Đây là phiên bản lấy mẫu SGNS, không duyệt toàn bộ cặp ngữ cảnh có thể có; chưa áp dụng subsampling từ phổ biến theo công thức Word2Vec gốc. Việc loại từ hiếm trước khi xây chuỗi cũng làm thay đổi khoảng cách giữa các từ còn lại.

Biểu diễn review bằng trung bình vector của các token có trong vocabulary:

$$x_d=\frac1{|K_d|}\sum_{t\in K_d}v_t,$$

trong đó $K_d$ là danh sách token đã biết, kể cả lặp lại; nếu rỗng trả vector 0. Mean pooling giảm chiều mạnh nhưng làm mất thứ tự, có thể làm mờ từ cảm xúc hiếm và phủ định.

### TRƯỚC cell 61 — Các chỉ số hình học

Độ thưa của ma trận dev $X\in\mathbb R^{N\times D}$:

$$Sparsity=100\left(1-\frac{NNZ(X)}{ND}\right).$$

Cosine similarity giữa hai vector khác 0:

$$\cos(x,y)=\frac{x^Ty}{\|x\|_2\|y\|_2}.$$

Code chuẩn hóa rồi tính tích vô hướng (vector 0 được giữ nguyên). So sánh trung bình cosine tối đa 500 cặp cùng lớp và 500 cặp khác lớp, lấy từ 5.000 cặp chỉ số ngẫu nhiên trên validation; loại cặp cùng chỉ số ở nhóm cùng lớp. Dùng chung cặp cho mọi biểu diễn, có thể có cặp lặp.

Silhouette với khoảng cách cosine $d=1-\cos(x,y)$:

$$s(i)=\frac{b(i)-a(i)}{\max(a(i),b(i))},$$

với $a(i)$ là khoảng cách trung bình đến các điểm cùng nhóm, $b(i)$ là khoảng cách trung bình nhỏ nhất đến nhóm khác. Giá trị gần 1 thể hiện nhóm tách rõ, gần 0 thể hiện chồng lấp; giá trị âm thể hiện điểm gần nhóm khác hơn.
### TRƯỚC cell 63 — Thiết kế validation và Linear SVM

Chia 39.660 mẫu train thành dev 75% (29.745 mẫu) và validation 25% (9.915 mẫu), phân tầng với seed 42. Mỗi vectorizer fit trên dev, transform validation; dùng cùng LinearSVC (`max_iter=10000`) để so sánh. Linear SVM học siêu phẳng $w^Tx+b=0$; mục tiêu dạng squared-hinge với L2 (mặc định của LinearSVC):

$$\min_{w,b}\frac12\|w\|_2^2+C\sum_i\max(0,1-y_i(w^Tx_i+b))^2.$$

Công thức trình bày dạng khái quát; cách xử lý intercept phụ thuộc cài đặt. Dùng Accuracy và macro-Precision/Recall/F1, chọn biểu diễn dựa vào F1 validation. Hàm `fit_final_text_pipeline` đóng gói bước chuẩn hóa văn bản, vectorizer và classifier để có thể fit lại trên toàn bộ train, nhưng định nghĩa hàm không đồng nghĩa đã chạy đánh giá test.

### TRƯỚC cell 65 — Trực quan hóa không gian đặc trưng

Với ma trận thưa nhiều chiều, TruncatedSVD giảm xuống tối đa 40 chiều bằng xấp xỉ $X\approx U_k\Sigma_kV_k^T$, không cần center ma trận. Sau đó t-SNE chiếu xuống 2 chiều, tối thiểu hóa độ lệch KL giữa phân phối lân cận ở hai không gian:

$$KL(P\|Q)=\sum_{i\ne j}p_{ij}\log\frac{p_{ij}}{q_{ij}}.$$

Word2Vec dạng dense được đưa trực tiếp vào t-SNE; perplexity tối đa 30, seed cố định. Dùng cùng tối đa 1.500 mẫu validation. t-SNE thiên về bảo toàn lân cận cục bộ; khoảng cách, diện tích và hướng của các cụm giữa các hình độc lập không so sánh trực tiếp được. TruncatedSVD có thể làm mất tín hiệu phân loại trước khi chiếu.

### TRƯỚC cell 67 — Thực nghiệm chung

Tạo các vectorizer, lấy review gốc tương ứng với train và chuẩn hóa qua `prepare_review_documents`. Chạy đánh giá trên cùng dev/validation; lưu chỉ số hình học, phân loại và vector mẫu phục vụ trực quan. `raw_test` được tạo nhưng chưa được đưa vào hàm fit/predict cuối ở milestone này.

### TRƯỚC cell 68 — Đọc kết quả hình học

So sánh số chiều và sparsity của dev, cosine cùng/khác lớp và silhouette trên validation. Chênh lệch $\Delta_{cos}=\overline{cos}_{same}-\overline{cos}_{different}$ dùng như mô tả khả năng tách theo nhãn, không phải kiểm định ý nghĩa thống kê.

### SAU cell 68 — Phân tích hình học

| Biểu diễn | Chiều | Sparsity (%) | Cosine cùng lớp | Cosine khác lớp | Silhouette |
|---|---:|---:|---:|---:|---:|
| BoW | 51.158 | 99,7313 | 0,5326 | 0,5218 | 0,0070 |
| TF-IDF unigram | 51.158 | 99,7313 | 0,1223 | 0,1180 | 0,0028 |
| TF-IDF bigram | 434.424 | 99,9593 | 0,0086 | 0,0077 | 0,0006 |
| TF-IDF trigram | 560.599 | 99,9816 | 0,0016 | 0,0013 | 0,0002 |
| Word2Vec | 64 | 0 | 0,9953 | 0,9952 | 0,0345 |

BoW và TF-IDF unigram có cùng vocabulary và vị trí khác 0; IDF thay đổi trọng số chứ không đổi cấu trúc thưa. Bigram có số chiều gấp khoảng 8,49 lần unigram, trigram khoảng 10,96 lần; độ thưa cao làm lưu CSR phù hợp hơn dense. Không thể suy ra mức RAM thực tế chỉ từ sparsity.

Word2Vec có chiều nhỏ nhất nhưng cosine cả hai nhóm gần 1, chênh lệch hiển thị chỉ 0,0001. Điều này gợi ý các vector mean pooling có hướng rất gần nhau, có thể do từ phổ biến, thành phần chung hoặc quá trình học chưa đủ; chưa đo phổ vector, norm hay ablation để xác định nguyên nhân. Silhouette của Word2Vec cao nhất nhưng vẫn chỉ 0,0345, không chứng tỏ hai lớp tách rõ. Cosine thấp ở TF-IDF n-gram phản ánh ít đặc trưng chung, không nhất thiết là tín hiệu phân loại kém.

### TRƯỚC cell 69 — Đọc hiệu năng phân loại

Dùng cùng các chỉ số phân loại đã định nghĩa ở Milestone 11 và cùng validation. Kiểm tra bảng có đủ cột để tránh đọc kết quả cũ trong kernel. F1 macro là tiêu chí lựa chọn chính vì đánh giá cân bằng hai lớp.

### SAU cell 69 — Phân tích hiệu năng

| Biểu diễn | Accuracy | Precision macro | Recall macro | F1 macro |
|---|---:|---:|---:|---:|
| BoW | 0,8606 | 0,8606 | 0,8606 | 0,8606 |
| TF-IDF unigram | 0,8884 | 0,8884 | 0,8883 | 0,8883 |
| TF-IDF bigram | 0,8968 | 0,8969 | 0,8968 | 0,8968 |
| TF-IDF trigram | 0,8726 | 0,8729 | 0,8726 | 0,8726 |
| Word2Vec | 0,6857 | 0,6859 | 0,6857 | 0,6856 |

TF-IDF unigram tăng F1 2,77 điểm phần trăm so với BoW, phù hợp giả thuyết trọng số IDF và chuẩn hóa giúp giảm ảnh hưởng từ phổ biến và độ dài. Tuy nhiên hai thay đổi cùng xuất hiện nên chưa tách được tác động riêng của IDF và L2.

Bigram đạt F1 cao nhất, hơn unigram 0,85 điểm phần trăm và trigram 2,42 điểm phần trăm. Bigram có thể giữ ngữ cảnh cục bộ đủ hữu ích, trong khi trigram xuất hiện thưa hơn; chưa có phân tích lỗi để chứng minh rằng phủ định là nguyên nhân trực tiếp. Word2Vec thấp hơn bigram 21,12 điểm phần trăm, dù silhouette cao hơn. Mean pooling và phiên bản SGNS tự cài với lấy mẫu giới hạn có thể làm mất tín hiệu; kết quả không đại diện cho mọi mô hình Word2Vec đã được tối ưu hoặc pretrained.

Các điểm là kết quả trên một validation split, không có SD hay kiểm định ghép cặp. Không so sánh trực tiếp với F1 của Milestone 12 để quy kết cải thiện do vectorizer vì thiết kế CV, classifier và tập đánh giá khác nhau.

### TRƯỚC cell 70 — Vẽ t-SNE

Vẽ các điểm validation bằng màu theo nhãn thật, dùng các hàm chiếu đã định nghĩa. Hình chỉ nhằm khảo sát khả năng tách lớp trực quan, không dùng tọa độ 2D để huấn luyện Linear SVM hay tính điểm F1.

### SAU cell 70 — Diễn giải trực quan và kết luận Milestone 13

Silhouette gần 0 ở mọi biểu diễn cho thấy không gian gốc chưa tạo hai cụm cảm xúc tách biệt rõ theo khoảng cách cosine. Vì vậy không nên kỳ vọng một biểu đồ t-SNE tạo hai cụm hoàn toàn riêng biệt, cũng không nên xếp hạng mô hình chỉ bằng hình chiếu. Kết luận lựa chọn dựa trên F1 validation thực tế.

**Biểu diễn được đề xuất:** chuẩn hóa văn bản → giữ nguyên hình thái từ → TF-IDF bigram thuần (`ngram_range=(2,2)`, `min_df=2`) → LinearSVC. Pipeline này không tích hợp BPE hoặc stop words tùy chỉnh trong code hiện tại. Kết quả xác nhận mới là F1 validation **0,8968**. Chưa có output fit lại trên 39.660 mẫu train và đánh giá đầy đủ 9.916 mẫu test. Không sử dụng số F1 test 0,9077 trong Markdown cũ làm kết quả đã xác minh. Cần gọi hàm `fit_final_text_pipeline` với factory bigram và đánh giá test sau khi cố định toàn bộ quyết định thiết kế.

## Milestone 14 — Sentence Transformer

### TRƯỚC cell 73 — Embedding ngữ nghĩa và thiết kế thực nghiệm

Sentence Transformer tạo embedding dense dựa trên mô hình Transformer pretrained, cho phép biểu diễn các cách diễn đạt khác nhau trong không gian chung. Khác với TF-IDF, mô hình có thể sử dụng thông tin ngữ cảnh từ quá trình tiền huấn luyện; khả năng biểu diễn ngữ nghĩa tổng quát không mặc nhiên đồng nghĩa phân tách cảm xúc tốt.

Dùng `sentence-transformers/all-MiniLM-L6-v2` trên CPU (mô hình pretrained, không fine-tune trong code). Vì review có thể dài, chia `normalized_text` thành đoạn không chồng lấp tối đa 120 từ theo khoảng trắng, không phải 120 token của tokenizer Transformer. Với đoạn $j$ có $m_j$ từ và embedding đơn vị $e_j$, biểu diễn review được gộp:

$$v_d=\sum_j\max(1,m_j)e_j,\qquad x_d=\frac{v_d}{\|v_d\|_2}.$$

Chuẩn hóa L2 sau tổng có trọng số cho cùng hướng với trung bình có trọng số (khi norm khác 0). Việc chia đoạn hạn chế cắt văn bản dài nhưng mất quan hệ giữa các đoạn; số từ không bảo đảm số subword luôn trong giới hạn tokenizer của mô hình. Pooling theo độ dài có thể làm loãng các câu cảm xúc quan trọng.

So sánh với TF-IDF unigram (`min_df=2`, tokenizer mặc định scikit-learn, khác `str.split` ở Milestone 13) trên cùng mẫu phân tầng 4.000 train và 1.000 test. TF-IDF học trên mẫu train. K-Means với $K=2$, `n_init=10`, seed 42, tối ưu:

$$\min_{\mu_1,\ldots,\mu_K}\sum_{i=1}^{N}\min_k\|x_i-\mu_k\|_2^2.$$

Fit K-Means trên train, predict cụm test, tính silhouette cosine theo **nhãn cụm dự đoán**, không theo nhãn cảm xúc. K-Means tối ưu khoảng cách Euclid trong khi silhouette dùng cosine; hai mục tiêu liên quan nhưng không đồng nhất. LinearSVC được fit riêng để đo Accuracy và F1 macro theo nhãn thật. Thêm ba cặp câu để khảo sát cosine: hai cặp diễn đạt gần nghĩa và một cặp khác nội dung. TF-IDF dùng câu đã làm sạch, MiniLM encode câu gốc; khác biệt tiền xử lý cần lưu ý khi so sánh.

### SAU cell 73 — Kết quả Sentence Transformer

| Biểu diễn | Silhouette K-Means (cosine) | Accuracy SVM | F1 macro SVM |
|---|---:|---:|---:|
| TF-IDF unigram | 0,013 | 0,881 | 0,8810 |
| all-MiniLM-L6-v2 | 0,064 | 0,842 | 0,8419 |

MiniLM tăng silhouette 0,051 nhưng giảm F1 3,91 điểm phần trăm so với TF-IDF. Hai silhouette đều thấp; cụm tìm được có thể phản ánh chủ đề hoặc nội dung khác với cảm xúc. Không suy ra chất lượng phân cụm theo cảm xúc chỉ từ silhouette; muốn kiểm chứng cần đối chiếu cụm với nhãn thật, ví dụ ARI/NMI. Silhouette ở đây không so sánh trực tiếp với Milestone 13 vì khác nhãn nhóm và kích thước mẫu.

| Cặp câu | Cosine TF-IDF | Cosine MiniLM |
|---|---:|---:|
| The film was a joy to watch. / I loved every minute of this movie. | 0,0000 | 0,6048 |
| The acting felt wooden. / The performances lacked emotion. | 0,0162 | 0,3245 |
| The acting felt wooden. / The soundtrack was beautiful. | 0,0238 | 0,2934 |

MiniLM cho độ tương đồng cao hơn TF-IDF ở cả ba cặp; đáng chú ý cặp thứ hai có cosine cao hơn cặp thứ ba trong MiniLM, trong khi TF-IDF có thứ tự ngược lại. Tuy nhiên, mức chênh MiniLM giữa hai cặp này chỉ 0,0311 và chỉ có ba ví dụ, nên chưa đủ để khẳng định ưu thế tổng quát về ngữ nghĩa. Kết quả phù hợp với cơ chế embedding pretrained nhưng không phải benchmark ngữ nghĩa đầy đủ.

TF-IDF có hiệu năng phân loại cao hơn trên mẫu khảo sát. Một khả năng là từ ngữ đánh giá trực tiếp giữ tín hiệu tốt hơn trong biểu diễn từ vựng, còn embedding gộp đoạn thiên về nội dung chung; cần ablation pooling, fine-tuning và nhiều mẫu để xác minh. Không so sánh trực tiếp F1 MiniLM 0,8419 với bigram 0,8968 ở Milestone 13 vì khác mẫu, kích thước train và vai trò validation/test. Các cảnh báo tqdm/Hugging Face trong output không ngăn thực nghiệm hoàn thành.

## Tổng kết và giới hạn — chèn sau cell 74 hoặc thay bằng phần tổng kết này sau đoạn phân tích trên

Kết quả cho thấy giảm kích thước biểu diễn không luôn dẫn đến cải thiện phân loại. Chuẩn hóa làm giảm 74,82% vocabulary đếm theo khoảng trắng với mức giảm số token nhỏ. BPE đạt cân bằng giữa vocabulary và độ dài chuỗi nhưng chưa được đánh giá bằng classifier. Stop words tùy chỉnh đạt F1 cao nhất trong thí nghiệm Naive Bayes riêng, còn không stemming/lemmatization đạt F1 CV cao nhất trong thí nghiệm Logistic Regression. TF-IDF bigram + Linear SVM đạt F1 validation 0,8968, cao nhất trong phép so sánh năm biểu diễn. MiniLM có silhouette cụm tốt hơn TF-IDF unigram trên mẫu nhỏ nhưng F1 phân loại thấp hơn.

Pipeline đề xuất hiện tại là làm sạch văn bản, tokenization khoảng trắng, không stemming/lemmatization, TF-IDF bigram thuần và Linear SVM. Đây là lựa chọn theo các thực nghiệm đã thực hiện, chưa phải chứng minh tối ưu toàn cục hoặc kết quả test cuối. Những hạn chế chính gồm lựa chọn stop words trên test, EDA toàn bộ dữ liệu trước khi chia, chưa khảo sát kết hợp unigram + bigram, chưa đánh giá BPE bằng classifier, chưa kiểm tra độ ổn định của so sánh vectorizer qua nhiều lần chia và chưa đánh giá pipeline cuối trên toàn bộ test. Nếu tiếp tục tối ưu, thực hiện các quyết định bằng CV/validation trên train và giữ một tập đánh giá độc lập chưa dùng cho lựa chọn.

---

## Phụ lục dành cho người chỉnh notebook (không cần đưa vào báo cáo chính)

- Thay toàn bộ nội dung Markdown cũ tương ứng với các vị trí đã chỉ định, giữ các tiêu đề Milestone một lần. Các cell code định nghĩa hàm liên tiếp không có output riêng: chỉ cần Markdown lý thuyết trước từng cell, phân tích sau cell chạy thực nghiệm thực sự. Không tạo nhận xét số liệu giả cho cell định nghĩa hàm.
- Milestone 9: đổi nhãn mô tả `Tokenizing` thành thu gọn khoảng trắng nếu sửa code/nhãn sau này; hiện báo cáo giải thích đúng chức năng thực tế.
- Milestone 10: phân biệt tokenizer khảo sát với tokenizer thực sự dùng ở các milestone sau.
- Milestone 11: không suy diễn giá trị MI nhiều chữ số hơn output; không tuyên bố stop words tùy chỉnh được tích hợp pipeline cuối.
- Milestone 12: bỏ nội dung WordNet chọn lọc danh từ/động từ vì `LEMMA_METHODS` hiện chỉ có `WordNet + POS`; chưa hiển thị ví dụ collision. POS tagging mất 158,9292 giây, không gộp nhầm vào thời gian lemmatization riêng.
- Milestone 13: Markdown cũ ghi F1 validation 0,8973, vocabulary bigram 439.336, Word2Vec 0,6353; output mới tương ứng là 0,8968, 434.424, 0,6856. Không có cell chạy đánh giá pipeline cuối trên test; số 0,9077 chưa xác minh. Word2Vec hiện lấy tối đa một triệu trung tâm mỗi epoch trong 5 epoch.
- Milestone 14: silhouette MiniLM hiển thị 0,064, F1 0,8419; dùng các số này thay mô tả cũ 0,0673 và 0,841. Không đánh đồng silhouette theo nhãn thật với silhouette theo cụm K-Means.
- Các phân tích nguyên nhân được viết dưới dạng giả thuyết có thể giải thích kết quả, không phải bằng chứng nhân quả. Báo cáo không xác minh danh sách thư viện được phép của đề bài vì yêu cầu lần này là viết nội dung theo notebook hiện có, không kiểm tra quy định bên ngoài.
