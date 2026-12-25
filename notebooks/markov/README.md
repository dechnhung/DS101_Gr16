# Xích Markov theo mùa giải

## Chạy nhanh từ dữ liệu của báo cáo

[Mở notebook 02 trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/02_markov.ipynb), giữ `CHE_DO = "nhanh"` ở ô mã đầu tiên rồi chọn **Run all**. Khi chạy từ bản sao của kho mã, notebook đọc [data/markov_input.csv](data/markov_input.csv). Nếu tệp này không có, notebook tải từ GitHub. Chế độ nhanh kiểm tra SHA-256 và không ghi đè tệp trung gian của notebook 01.

## Tái hiện từ bốn CSV gốc

1. Tải [bộ dữ liệu Transfermarkt trên Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores), giải nén và kiểm tra [mã SHA-256 của bốn tệp](../../README.md#phiên-bản-dữ-liệu-markov-dùng-cho-báo-cáo).
2. [Chạy notebook 01 trên Colab](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/01_player_seasons.ipynb) với `players.csv`, `games.csv`, `appearances.csv` và `player_valuations.csv`. Giữ lại tệp `markov_input.csv` vừa xuất.
3. [Mở notebook 02](https://colab.research.google.com/github/dechnhung/DS101_Gr16/blob/main/notebooks/markov/02_markov.ipynb), đặt `CHE_DO = "day_du"` rồi chọn **Run all**. Notebook ưu tiên `markov_results/markov_input.csv` trong phiên hiện tại. Nếu chưa có, Colab yêu cầu tải tệp từ bước 2 lên. Khi đổi bộ dữ liệu, hãy chạy lại notebook 01 hoặc mở phiên Colab mới để tránh dùng tệp cũ.

### Chạy cục bộ

Cài các thư viện trong [requirements.txt](../../requirements.txt). Mở [01_player_seasons](01_player_seasons.ipynb) hoặc [02_markov](02_markov.ipynb) trong Jupyter với thư mục làm việc là gốc dự án hoặc `notebooks/markov/`. Để chạy đầy đủ, đặt bốn CSV trong `ds101_inputs/` ở gốc dự án hoặc đặt biến môi trường `DS101_INPUT` trỏ tới thư mục chứa chúng. Chạy 01 rồi 02 ở chế độ `day_du`. Nếu thiếu tệp trung gian, chế độ này dừng và báo lỗi.

## Dữ liệu và kết quả

Từ 31,277 lượt cầu thủ–mùa, notebook 01 tạo 9,349 chuỗi. Trong bản công khai, `player_id` là số thứ tự 1–9,349 theo mã gốc tăng dần. Tệp chỉ lưu số thứ tự, 12 mùa từ 2012/13 đến 2023/24 và quý sinh theo lịch dương. Đã [bổ sung 17 ngày sinh từ DFB](So_sanh_quy_sinh.md) cho các ô trống, đủ 9,349 quý sinh. Bảng [nguồn](data/birth_dates_dfb.csv) dùng mã gốc, không ghép trực tiếp với số thứ tự trong bản công khai. Việc thay mã giữ nguyên thứ tự lấy mẫu và không bảo đảm ẩn danh tuyệt đối.

Các trạng thái s1–s4 lần lượt là Squad Player, Role Player, Consolidated Elite và Superstar. s5 biểu thị lần vắng mặt đầu tiên và mọi mùa sau đó. Ô trống đứng trước lần ra sân đầu tiên. NA là mùa thiếu dữ liệu phân hạng. Không nối lượt chuyển qua mùa thiếu.

Hai chế độ ghi kết quả vào `markov_results/` và đồ thị vào `figures/markov.png`. [Thư mục results](results) lưu các bảng tham chiếu cố định để so sánh với lần chạy mới.

| Tệp tham chiếu | Nội dung |
|---|---|
| [season_coverage](results/season_coverage.csv), [thresholds](results/thresholds.csv) | Độ phủ theo giải và mùa, ngưỡng phân hạng theo vị trí và mùa từ notebook 01 |
| [Q1_counts](results/Q1_counts.csv), [Q4_counts](results/Q4_counts.csv) | 7,504 lượt chuyển Q1 và 4,509 lượt chuyển Q4 |
| [Q1_P](results/Q1_P.csv), [Q4_P](results/Q4_P.csv) | Ma trận xác suất chuyển ở Bảng VI và VII, gồm hàng hấp thụ |
| [Q1_summary](results/Q1_summary.csv), [Q4_summary](results/Q4_summary.csv) | Ma trận cơ bản, số mùa kỳ vọng và xác suất đạt Elite hoặc Superstar trước lần vắng mặt đầu tiên |
| [markov_ci](results/markov_ci.csv) | Chênh lệch số mùa Q4 trừ Q1 và khoảng tin cậy bootstrap 95% |

Notebook 02 lấy mẫu lại theo cầu thủ, dùng PCG64 với hạt giống 42, lấy 2,000 mẫu Q1 rồi 2,000 mẫu Q4. Tệp `bootstrap_delta.csv` lưu chênh lệch ở từng lần lấy mẫu. Với dữ liệu báo cáo, cả bốn khoảng đều chứa 0.

### Tài liệu đối chiếu

- [Ảnh hưởng của 17 ngày sinh được bổ sung](So_sanh_quy_sinh.md)
- [Kiểm tra bổ sung về hạng mùa trước](Kiem_tra_lich_su.md)
