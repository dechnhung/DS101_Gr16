# DS101 · Nhóm 16

## Hiệu ứng tuổi tương đối trong bóng đá châu Âu

Nhóm tái hiện [nghiên cứu của Torregrosa-Domínguez và cộng sự](https://doi.org/10.1177/17479541261467863) và mở rộng phân tích bằng mô phỏng Monte Carlo và xích Markov.

**Trạng thái:** Nhóm đã chuẩn bị cấu trúc dự án. Các notebook và hướng dẫn chạy trên Google Colab sẽ được bổ sung sau.

## Cấu trúc dự án

| Đường dẫn | Nội dung |
| --- | --- |
| [notebooks/](notebooks/) | Notebook Google Colab cho từng phần của tiểu luận |
| [figures/](figures/) | Biểu đồ xuất từ các notebook |
| [requirements.txt](requirements.txt) | Danh sách thư viện Python sẽ được cập nhật khi kiểm tra mã nguồn |

## Các notebook dự kiến

| Mục | Tệp trong `notebooks/` | Mục tiêu |
| --- | --- | --- |
| II | `01_Replication.ipynb` | Tái hiện phân bố quý sinh, phân cụm hồ sơ sự nghiệp và phân tích giá trị thị trường đỉnh. |
| III | `02_Monte_Carlo.ipynb` | Khảo sát ảnh hưởng của việc ưu tiên thể chất khi tuyển cầu thủ trẻ. |
| IV | `03_Markov_Chain.ipynb` | Ước lượng xác suất chuyển hạng và số mùa thi đấu liên tục trước lần vắng mặt đầu tiên. |

## Nguồn dữ liệu

- **Mục II** dùng [dữ liệu nghiên cứu trên Zenodo](https://zenodo.org/records/20514146). Quý sinh được tính theo niên khóa tuyển chọn.
- **Mục III** dùng dữ liệu mô phỏng và các mốc hiệu chỉnh từ bài gốc và kết quả tái hiện.
- **Mục IV** dùng [dữ liệu Transfermarkt trên Kaggle](https://www.kaggle.com/datasets/davidcariboo/player-scores). Quý sinh được tính theo lịch dương. Xem [mô tả các bảng dữ liệu](https://github.com/dcaribou/transfermarkt-datasets).
