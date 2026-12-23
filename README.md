# DS101 · Nhóm 16

## Hiệu ứng tuổi tương đối trong bóng đá châu Âu

Nhóm tái hiện [nghiên cứu của Torregrosa-Domínguez và cộng sự](https://doi.org/10.1177/17479541261467863) và mở rộng phân tích bằng mô phỏng Monte Carlo và xích Markov.

## Mục II · Tái hiện nghiên cứu

Chạy lần lượt bốn notebook. Notebook 00 tải dữ liệu Zenodo và kiểm tra tệp trước khi lọc. Xem [hướng dẫn chạy và chuyển CSV giữa các phiên Colab](notebooks/tai_hien/README.md).

- [00_Data_Preprocessing](notebooks/tai_hien/00_Data_Preprocessing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/00_Data_Preprocessing.ipynb)
- [01_RAE_Testing](notebooks/tai_hien/01_RAE_Testing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/01_RAE_Testing.ipynb)
- [02_KMeans_Clustering](notebooks/tai_hien/02_KMeans_Clustering.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/02_KMeans_Clustering.ipynb)
- [03_Market_Value_Regression](notebooks/tai_hien/03_Market_Value_Regression.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/03_Market_Value_Regression.ipynb)

## Mục III · Mô phỏng Monte Carlo

[02_monte_carlo.ipynb](notebooks/02_monte_carlo.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/02_monte_carlo.ipynb)

Chọn **Run all** để chạy độc lập 11 kịch bản, so sánh 50 cặp lứa khi giữ β cố định và hiệu chỉnh lại theo mục II. Notebook tính khoảng tin cậy 95% của ΔT và xuất Hình 4 vào `figures/mc_monte_carlo.png`. Các mốc đối chiếu đã có sẵn trong notebook.

## Nguồn dữ liệu

- **Mục II** dùng [dữ liệu nghiên cứu trên Zenodo](https://zenodo.org/records/20514146). Quý sinh được tính theo niên khóa tuyển chọn.
- **Mục III** dùng dữ liệu mô phỏng và các mốc hiệu chỉnh từ bài gốc và kết quả tái hiện.
- **Mục IV** dùng [dữ liệu Transfermarkt trên Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). Quý sinh được tính theo lịch dương. Xem [mô tả các bảng dữ liệu](https://github.com/dcaribou/transfermarkt-datasets).
