# DS101 · Tái hiện H1 và H2

Tải `ZENODO_updated.csv` từ [Zenodo](https://zenodo.org/records/20514146). Cài thư viện theo requirements.txt ở gốc kho mã. Chạy ba notebook sau theo thứ tự trong cùng thư mục làm việc. Trên Colab, chọn một tệp đầu vào khi được hỏi và lưu CSV từ bước 00 để dùng cho cả 01 và 02.

| Notebook | Đầu vào | Kết quả |
|---|---|---|
| [00](00_Data_Preprocessing.ipynb) | ZENODO_updated.csv | data_clean_4866.csv |
| [01](01_RAE_Testing.ipynb) | data_clean_4866.csv | Bảng I–II và fig1.png |
| [02](02_KMeans_Clustering.ipynb) | data_clean_4866.csv | Bảng III, fig2.png, fig3.png và data_labeled_4866.csv |

Nhóm giữ quý sinh của dữ liệu công bố và phân tích chung toàn mẫu. Bảng II dùng Kruskal–Wallis có hiệu chỉnh đồng hạng và hậu kiểm AMMV theo công thức (3). Sáu giá trị AMMV khác hiệu năm được giữ nguyên để đối chiếu. Cỡ mẫu trùng với bài gốc nhưng số đếm theo quý có khác biệt chưa giải thích được.

## Tham khảo ngoài phạm vi báo cáo

[03_Market_Value_Regression.ipynb](03_Market_Value_Regression.ipynb) dùng data_labeled_4866.csv để khảo sát H3. Có thể bỏ qua notebook này khi tái hiện báo cáo.

Notebook 00 đối chiếu MD5 của CSV gốc với mã do Zenodo công bố. Giữ nguyên tệp tải về trước khi chạy.
