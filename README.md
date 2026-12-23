# DS101 · Nhóm 16

## Hiệu ứng tuổi tương đối trong bóng đá châu Âu

Nhóm tái hiện [nghiên cứu của Torregrosa-Domínguez và cộng sự](https://doi.org/10.1177/17479541261467863) và mở rộng phân tích bằng mô phỏng Monte Carlo và xích Markov.

[Đọc toàn văn bài báo gốc tại kho lưu trữ của Đại học CEU](https://hdl.handle.net/10637/25581) (tiếng Anh). Trên trang CEU, chọn tệp Relative_Torregrosa_IntJouSpoSciCoa_2026.pdf để tải xuống.

## Thành viên và phân công

| Thành viên | GitHub | Phần phụ trách |
|---|---|---|
| Châu Đại Hùng | [@25520619](https://github.com/25520619) | [Mục II](notebooks/tai_hien) · Tái hiện nghiên cứu gốc, kiểm định thống kê và đối chiếu kết quả |
| Nguyễn Minh Gia Bảo | [@25520148-collab](https://github.com/25520148-collab) | [Mục III](notebooks/monte_carlo) · Mô phỏng Monte Carlo và phân tích độ nhạy |
| Nguyễn Đức Nhân | [@dechnhung](https://github.com/dechnhung) | [Mục IV](notebooks/markov) · Xích Markov theo mùa giải, tổng hợp báo cáo, chuẩn bị bài trình chiếu và quản lý mã nguồn |

## Mục II · Tái hiện nghiên cứu

Trong mẫu 4.866 cầu thủ, số người sinh đầu niên khóa (Q1) gấp 1,69 lần số người sinh cuối niên khóa (Q4). Sau khi điều chỉnh theo các đặc điểm sự nghiệp và năm sinh, trung bình nhân của giá trị thị trường đỉnh ở Q4 cao hơn Q1 khoảng 13,2%.

Chạy lần lượt bốn notebook. Notebook 00 tải dữ liệu Zenodo và kiểm tra tệp trước khi lọc. Xem [hướng dẫn chạy và chuyển CSV giữa các phiên Colab](notebooks/tai_hien/README.md).

- [00_Data_Preprocessing](notebooks/tai_hien/00_Data_Preprocessing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/00_Data_Preprocessing.ipynb)
- [01_RAE_Testing](notebooks/tai_hien/01_RAE_Testing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/01_RAE_Testing.ipynb)
- [02_KMeans_Clustering](notebooks/tai_hien/02_KMeans_Clustering.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/02_KMeans_Clustering.ipynb)
- [03_Market_Value_Regression](notebooks/tai_hien/03_Market_Value_Regression.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/03_Market_Value_Regression.ipynb)

## Mục III · Mô phỏng Monte Carlo

Trong kịch bản cơ sở, tuyển chọn theo thể chất khiến Q4 còn ít cầu thủ hơn Q1 ở đội một, nhưng những người được chọn ở Q4 có tiềm năng trung bình cao hơn. Kết quả minh họa một cơ chế có thể xảy ra trong mô hình. Tỷ số Q1/Q4 đã được dùng để hiệu chỉnh nên mức khớp của tỷ số này chưa đủ để kiểm chứng mô hình.

[02_monte_carlo.ipynb](notebooks/monte_carlo/02_monte_carlo.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/monte_carlo/02_monte_carlo.ipynb)

Chọn **Run all** để chạy độc lập 11 kịch bản, so sánh 50 cặp lứa khi giữ β cố định và hiệu chỉnh lại theo mục II. Notebook tính khoảng tin cậy 95% của ΔT và xuất Hình 4 vào `figures/mc_monte_carlo.png`. Các mốc đối chiếu đã có sẵn trong notebook.

## Mục IV · Xích Markov theo mùa

1. [01_player_seasons](notebooks/markov/01_player_seasons.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/01_player_seasons.ipynb). Giải nén bộ Transfermarkt bên dưới và chọn `players.csv`, `games.csv`, `appearances.csv`, `player_valuations.csv`. Notebook tạo bảng theo mùa và tải về `markov_input.csv`.
2. [02_markov](notebooks/markov/02_markov.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/02_markov.ipynb). Tải lên `markov_input.csv` khi được hỏi. Notebook tạo hai ma trận chuyển, tính số mùa liên tục, xác suất đạt Elite hoặc Superstar, khoảng bootstrap 95% và [Hình 5](figures/markov.png).

Khi chạy cục bộ, đặt bốn CSV trong `ds101_inputs/` ở gốc dự án hoặc đặt biến môi trường `DS101_INPUT`. Chạy hai notebook theo thứ tự. Tệp trung gian và bảng kết quả nằm trong `markov_results/`.

Bản dữ liệu dùng cho báo cáo có 9.349 cầu thủ và 31.277 lượt cầu thủ–mùa. Có 17 người thiếu ngày sinh nên không xếp được quý. Dữ liệu nguồn có thể thay đổi theo lần cập nhật. Bootstrap dùng PCG64 với hạt giống 42, sắp theo mã cầu thủ tăng dần, lấy 2.000 mẫu Q1 rồi 2.000 mẫu Q4.

### Phiên bản dữ liệu Markov dùng cho báo cáo

Bốn tệp CSV có ngày sửa đổi 06/12/2026. Nhóm chạy phân tích ngày 23/12/2026. Để kiểm tra dữ liệu tải từ Kaggle có trùng với bản nhóm sử dụng hay không, hãy đối chiếu mã SHA-256 của từng tệp sau khi giải nén, trước khi chỉnh sửa.

| Tệp | SHA-256 |
|---|---|
| players.csv | b94216cf2ff8777b5eddd4fd91402c19e757b366fbdeb4f4437580c302ff2d66 |
| games.csv | c24da068cc7444e1e345c274d8d2320226cafc02186a17de2cf766eccb8ae79b |
| appearances.csv | c4ba5327f9005e4a9914c0f78c3b07132ef2cf1a4babda379bbf54ffd207ebec |
| player_valuations.csv | 9caf4ff707905f71463a04253c5ac640b3ff9575e07912fd7c50365697efa47d |

## Nguồn dữ liệu

- **Mục II** dùng [dữ liệu nghiên cứu trên Zenodo](https://zenodo.org/records/20514146). Quý sinh được tính theo niên khóa tuyển chọn.
- **Mục III** dùng dữ liệu mô phỏng và các mốc hiệu chỉnh từ bài gốc và kết quả tái hiện.
- **Mục IV** dùng [dữ liệu Transfermarkt trên Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). Quý sinh được tính theo lịch dương. Xem [mô tả các bảng dữ liệu](https://github.com/dcaribou/transfermarkt-datasets).
