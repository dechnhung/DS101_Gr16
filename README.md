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

Trong mẫu 4.866 cầu thủ, số người sinh đầu niên khóa (Q1) gấp 1,69 lần số người sinh cuối niên khóa (Q4). Nhóm kiểm tra H1 và H2. Mô hình hồi quy cho H3 nằm ngoài phạm vi báo cáo.

Tải `ZENODO_updated.csv` từ [Zenodo](https://zenodo.org/records/20514146) rồi chạy lần lượt 00, 01 và 02. Xem [hướng dẫn chạy và chuyển CSV giữa các phiên Colab](notebooks/tai_hien/README.md).

- [00_Data_Preprocessing](notebooks/tai_hien/00_Data_Preprocessing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/00_Data_Preprocessing.ipynb)
- [01_RAE_Testing](notebooks/tai_hien/01_RAE_Testing.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/01_RAE_Testing.ipynb)
- [02_KMeans_Clustering](notebooks/tai_hien/02_KMeans_Clustering.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/02_KMeans_Clustering.ipynb)

**Tham khảo ngoài phạm vi báo cáo**

- [03_Market_Value_Regression](notebooks/tai_hien/03_Market_Value_Regression.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/tai_hien/03_Market_Value_Regression.ipynb)

## Mục III · Mô phỏng Monte Carlo

Trong kịch bản cơ sở, tuyển chọn theo thể chất khiến Q4 còn ít cầu thủ hơn Q1 ở đội một, nhưng những người được chọn ở Q4 có tiềm năng trung bình cao hơn. Kết quả minh họa một cơ chế có thể xảy ra trong mô hình. Tỷ số Q1/Q4 đã được dùng để hiệu chỉnh nên mức khớp của tỷ số này chưa đủ để kiểm chứng mô hình.

[02_monte_carlo.ipynb](notebooks/monte_carlo/02_monte_carlo.ipynb) · [Mở trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/monte_carlo/02_monte_carlo.ipynb)

Chọn **Run all** để chạy độc lập 11 kịch bản, so sánh 50 cặp lứa khi giữ β cố định. Notebook tính khoảng tin cậy 95% của ΔT và xuất Hình 4 vào `figures/Hinh_4_Monte_Carlo_DS101.png`. Các mốc đối chiếu đã có sẵn trong notebook.

**Đối chiếu mục III-D.** Số liệu trong báo cáo lấy từ output đã lưu trong notebook. Hai kịch bản giữ cùng β của mô hình cơ sở (0,765380859375) và cùng 50 mã lứa. Khi δ tăng từ 0 lên 0,05, ΔT tăng từ 0,132 lên 0,229 và Q1/Q4 giảm từ 1,595 xuống 1,331.

Kết quả chạy lại có thể lệch nhẹ giữa các máy dù cùng seed và phiên bản thư viện. Trong một lần kiểm tra trên Linux, β xấp xỉ 0,770 và ΔT xấp xỉ 0,135. Thứ tự các chỉ số do `np.argpartition` trả về có thể ảnh hưởng cách ghép nhiễu với cầu thủ ở vòng sau. Kết luận về chiều chênh lệch vẫn giữ nguyên.

## Mục IV · Xích Markov theo mùa

**Chạy nhanh** · [Mở notebook 02 trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/02_markov.ipynb), giữ `CHE_DO = "nhanh"` và chọn **Run all**. Notebook tự tải [chuỗi trạng thái đã thay mã cầu thủ](notebooks/markov/data/markov_input.csv) từ GitHub và kiểm tra SHA-256.

**Tái hiện đầy đủ** · [Chạy notebook 01](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/01_player_seasons.ipynb) với bốn CSV gốc. Trong [notebook 02](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/02_markov.ipynb), đổi sang `CHE_DO = "day_du"` và chọn **Run all**. Nếu dùng phiên Colab mới, tải lên `markov_input.csv` do notebook 01 tạo khi được hỏi.

Xem [hướng dẫn chạy cục bộ và cách đọc kết quả](notebooks/markov/README.md), [9 bảng đối chiếu](notebooks/markov/results) và [Hình 5](figures/markov.png).

Bản dữ liệu dùng cho báo cáo có 9.349 cầu thủ và 31.277 lượt cầu thủ–mùa. Nhóm đã [bổ sung 17 ngày sinh từ DFB](notebooks/markov/data/birth_dates_dfb.csv) để xác định quý sinh của cả 9.349 cầu thủ. Q1 có 3.012 cầu thủ với 7.504 lượt chuyển, Q4 có 1.791 cầu thủ với 4.509 lượt chuyển. Dữ liệu nguồn có thể thay đổi theo lần cập nhật. Bootstrap dùng PCG64 với hạt giống 42, sắp theo mã cầu thủ tăng dần, lấy 2.000 mẫu Q1 rồi 2.000 mẫu Q4.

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
- **Mục III** dùng dữ liệu mô phỏng và các mốc hiệu chỉnh từ bài gốc.
- **Mục IV** dùng [dữ liệu Transfermarkt trên Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). Quý sinh được tính theo lịch dương. Xem [mô tả các bảng dữ liệu](https://github.com/dcaribou/transfermarkt-datasets).
