# Tiền xử lý dữ liệu

Nguyễn Thanh Trúc · MSSV **24127137** · Môn Khai thác dữ liệu và ứng dụng

Dự án khảo sát và tiền xử lý hai bộ dữ liệu cho hai bài toán phân loại. Mỗi notebook ghi lại mã, biểu đồ và kết quả thực nghiệm. [Trang mở đầu Jupyter Book](book/index.md) và [báo cáo tổng hợp](book/report.md).

## Dữ liệu

| Bộ dữ liệu | Tệp trong `data/raw/` | Kích thước và nhãn |
| --- | --- | --- |
| [Fraud Detection Dataset](https://www.kaggle.com/datasets/ranjitmandal/fraud-detection-dataset-csv) | `Fraud Detection Dataset.csv` | 51.000 dòng, 12 cột. Nhãn nhị phân `Fraudulent`. |
| [IMDb Dataset of 50K Movie Reviews](https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews) | `IMDB Dataset.csv` | 50.000 đánh giá tiếng Anh. Cột `review` chứa nội dung, cột `sentiment` chứa nhãn `positive` hoặc `negative`. |

[Notebook thu thập dữ liệu](book/00_data_collecting.ipynb) tải hai tệp từ Kaggle. Có thể tải thủ công theo các liên kết trên rồi đặt CSV vào `data/raw/` với đúng tên tệp.

`data/processed/` chứa giao dịch đã xử lý trùng (`fraud_transactions.csv`), ma trận đặc trưng giao dịch (`fraud_features.csv`) và ma trận IMDb dạng CSR (`imdb_features.npz`) cùng tệp ánh xạ dòng và từ vựng (`imdb_rows.csv`, `imdb_vocabulary.csv`). Notebook tiền xử lý tạo các tệp này khi chạy.

## Hướng dẫn cài đặt môi trường và build book

Dự án dùng Python 3.14 và `uv`. Build HTML cần Node.js và npm. Đã kiểm tra với Node.js 24.

Chạy từ thư mục gốc:

```bash
uv sync --locked
uv run --locked jupyter-book build --html --strict
```

Nội dung nằm trong `book/`, với mục lục khai báo trong `myst.yml`. Bản HTML xuất tại `_build/html/`. Lệnh build dùng các kết quả đã lưu trong notebook. Để xem tại máy, chạy `uv run --locked python -m http.server --directory _build/html` rồi mở `http://localhost:8000`.

`pyproject.toml` khai báo các phụ thuộc trực tiếp và `uv.lock` khóa cả phụ thuộc gián tiếp. Sau khi chỉnh `pyproject.toml`, cập nhật lockfile và xuất lại `requirements.txt`:

```bash
uv lock
{
  printf '%s\n' '--extra-index-url https://download.pytorch.org/whl/cpu'
  uv export --locked --no-emit-project --quiet --no-hashes
} > requirements.txt
```

Dòng chỉ mục bổ sung cho phép pip tải đúng bản PyTorch CPU đã khóa cho Linux và Windows. Nếu dùng pip, chạy `python -m pip install -r requirements.txt` trong môi trường Python 3.14.

## Chạy lại notebook

Sau khi đồng bộ môi trường, chọn kernel từ `.venv` trong IDE. Nếu chưa có hai CSV, chạy notebook thu thập trước. Sau đó chạy lần lượt `01_EDA_tabular.ipynb`, `02_preprocessing_tabular.ipynb` và `06_text_preprocessing.ipynb` trong `book/`. Phần văn bản dùng bộ dữ liệu NLTK `punkt_tab`, `wordnet` và tải trọng số MiniLM từ Hugging Face khi chạy lần đầu.

## Tài nguyên ngoài

- [Jupyter Book 2](https://jupyterbook.org/)
- [Tài liệu khóa và đồng bộ môi trường bằng uv](https://docs.astral.sh/uv/concepts/projects/sync/)
- [Thẻ mô hình all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
