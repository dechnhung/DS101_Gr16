# DS101 · Nhóm 16 | Tái hiện mục II

Chạy các notebook từ đầu đến cuối theo thứ tự dưới đây. Mỗi notebook khởi tạo lại biến và đọc kết quả lưu trên đĩa.

| Tệp | Đầu vào | Kết quả |
|---|---|---|
| 00_Data_Preprocessing | [Zenodo 20514146](https://zenodo.org/records/20514146) | data_clean_4866.csv và kiểm tra tuổi |
| 01_RAE_Testing | data_clean_4866.csv | Bảng I, II và Hình 1 |
| 02_KMeans_Clustering | data_clean_4866.csv | Bảng III, Hình 2–3 và data_labeled_4866.csv |
| 03_Market_Value_Regression | data_labeled_4866.csv | Hai mô hình HC3, Welch, chẩn đoán và kiểm tra độ nhạy |

## Trên máy

Từ thư mục gốc của kho mã, tạo môi trường Python 3.14, chạy `python -m pip install -r requirements.txt` và mở thư mục notebooks/tai_hien trong VS Code hoặc Jupyter với kernel của môi trường này. Các phiên bản đã chạy trên Windows được ghi trong requirements.txt. Notebook 00 tải CSV khi chưa có tệp và kiểm tra MD5 trước khi đọc.

## Trên Google Colab

Chạy notebook 00. Trong thanh Files, tải data/data_clean_4866.csv về máy trước khi chuyển phiên. Khi chạy 01 và 02, chọn CSV này nếu được hỏi. Sau khi chạy 02, tải data/data_labeled_4866.csv để dùng cho 03. Phiên bản thư viện khác có thể cho nghiệm K-means hơi khác. Các thư mục results và figures chứa bảng và hình.

## Phạm vi

Các số liệu đối chiếu với bài báo được ghi riêng. Xem [bài báo gốc](https://doi.org/10.1177/17479541261467863). Cách lọc phục dựng được mẫu của nhóm. Chưa xác định nguyên nhân chênh lệch số đếm theo quý với bảng bài báo. Phần kiểm định theo quốc gia được lược bỏ vì không thuộc mục II và phiên bản trước đã gộp nhiều quốc gia dưới nhãn England.

Không dùng AMMV bất thường để suy luận tuổi thực tế của từng cầu thủ. Kết quả chính giữ cột nguồn để đối chiếu, kết quả phụ thay bằng hiệu năm chỉ nhằm kiểm tra độ nhạy.
