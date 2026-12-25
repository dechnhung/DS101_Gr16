# Kết quả Markov sau khi bổ sung 17 ngày sinh

Cả bốn khoảng tin cậy 95% cho chênh lệch Q4 − Q1 vẫn chứa 0. Chưa đủ bằng chứng về khác biệt giữa hai quý khi so sánh từ cùng trạng thái xuất phát. Exit là lần vắng mặt đầu tiên trong năm giải, không nhất thiết là giải nghệ.

## Mẫu phân tích

| Nhóm | Trước | Sau | Thêm |
|---|---:|---:|---:|
| Q1 | 3,004 | 3,012 | 8 |
| Q2 | 2,401 | 2,404 | 3 |
| Q3 | 2,138 | 2,142 | 4 |
| Q4 | 1,789 | 1,791 | 2 |
| Thiếu quý | 17 | 0 | −17 |

Giữ nguyên 9,349 chuỗi, 31,277 lượt cầu thủ–mùa và ngưỡng phân hạng. Bổ sung ngày sinh giúp xác định quý sinh, không bổ sung định giá hay vị trí thi đấu.

### Vì sao có cầu thủ không đóng góp lượt chuyển?

Trong 10 người mới xác định thuộc Q1 hoặc Q4, có hai người không tạo cặp hợp lệ. Cả hai đều thi đấu tại Bundesliga 2013/14. Bảng `player_seasons` không ghi nhận định giá dương hợp lệ trong mùa này nên không thể xếp hạng, dù số phút và vị trí đã biết.

| Cầu thủ | Quý | Trận | Phút | Chuỗi đầu tiên |
|---|---|---:|---:|---|
| Norman Theuerkauf | Q1 | 29 | 2,289 | NA (2013/14) → s5 (2014/15) |
| Deniz Dogan | Q4 | 23 | 1,801 | NA (2013/14) → s5 (2014/15) |

Trong [notebook 01](01_player_seasons.ipynb), `classify` cần cả số phút, định giá mùa và các phân vị theo vị trí. Thiếu dữ liệu thì giữ NA. Trong [notebook 02](02_markov.ipynb), `count_pairs` chỉ đếm hai mùa liên tiếp có hạng đầu s1–s4 và hạng sau s1–s5. Vì thế NA → s5 và s5 → s5 đều không được đếm. Hai người vẫn được tính vào số cầu thủ và được lấy mẫu lại với bảng đếm bằng 0.

Theuerkauf trở lại mùa 2023/24 và được xếp Role (s2) trong bảng quan sát với 1,258 phút và định giá cao nhất 300,000 euro. Bảng hấp thụ giữ s5 từ lần vắng mặt đầu tiên. Dogan chỉ có mùa 2013/14 trong dữ liệu năm giải đang xét.

Nếu xét đủ 17 người, còn Marc Vucinovic (Q3) cũng không có lượt chuyển hợp lệ vì thiếu nhóm vị trí để tính phân vị mùa 2014/15. Q3 nằm ngoài so sánh Q1–Q4.

## Số mùa kỳ vọng, gồm mùa hiện tại

| Xuất phát | Q1 trước → sau | Q4 trước → sau | Q4 − Q1 trước → sau | CI 95% trước | CI 95% sau |
|---|---:|---:|---:|---:|---:|
| Squad | 2.1656 → 2.1633 | 2.2084 → 2.2081 | 0.0428 → 0.0448 | [-0.1394, 0.2318] | [-0.1289, 0.2449] |
| Role | 4.2601 → 4.2538 | 4.3504 → 4.3503 | 0.0903 → 0.0965 | [-0.2415, 0.4331] | [-0.2506, 0.4733] |
| Elite | 6.0721 → 6.0666 | 6.4820 → 6.4820 | 0.4099 → 0.4154 | [-0.0812, 0.9421] | [-0.1006, 0.9513] |
| Superstar | 7.0887 → 7.0832 | 7.6328 → 7.6327 | 0.5441 → 0.5495 | [-0.2117, 1.3283] | [-0.1972, 1.3197] |

Bootstrap theo cầu thủ với PCG64, seed 42, 2,000 lần mỗi quý. Kích thước mẫu thay đổi nên các lần lấy mẫu giữa hai phiên bản không ghép cặp.

## Q1 · 7,490 → 7,504 lượt chuyển

Các ô thay đổi trong ma trận MLE. Các hàng còn lại giữ nguyên, kể cả hàng hấp thụ.

| Từ | Đến | Lượt trước → sau | P trước (%) | P sau (%) | Δ điểm % |
|---|---|---:|---:|---:|---:|
| Squad | Squad | 460 → 463 | 22.30844 | 22.37796 | +0.06952 |
| Squad | Role | 313 → 313 | 15.17944 | 15.12808 | -0.05136 |
| Squad | Elite | 11 → 11 | 0.53346 | 0.53166 | -0.00180 |
| Squad | Superstar | 1 → 1 | 0.04850 | 0.04833 | -0.00016 |
| Squad | Vắng mặt | 1277 → 1281 | 61.93016 | 61.91397 | -0.01620 |
| Role | Squad | 460 → 461 | 10.80066 | 10.80638 | +0.00572 |
| Role | Role | 2526 → 2529 | 59.30970 | 59.28270 | -0.02700 |
| Role | Elite | 292 → 292 | 6.85607 | 6.84482 | -0.01125 |
| Role | Superstar | 50 → 50 | 1.17398 | 1.17206 | -0.00193 |
| Role | Vắng mặt | 931 → 934 | 21.85959 | 21.89405 | +0.03445 |

Xác suất đạt Elite hoặc Superstar trước Exit thay đổi như sau.

- Từ Squad giảm từ 4.8567% xuống 4.8346%.
- Từ Role giảm từ 21.0237% xuống 20.9722%.

## Q4 · 4,507 → 4,509 lượt chuyển

Các ô thay đổi trong ma trận MLE. Các hàng còn lại giữ nguyên, kể cả hàng hấp thụ.

| Từ | Đến | Lượt trước → sau | P trước (%) | P sau (%) | Δ điểm % |
|---|---|---:|---:|---:|---:|
| Squad | Squad | 242 → 243 | 22.04007 | 22.09091 | +0.05084 |
| Squad | Role | 164 → 164 | 14.93625 | 14.90909 | -0.02716 |
| Squad | Elite | 11 → 11 | 1.00182 | 1.00000 | -0.00182 |
| Squad | Superstar | 1 → 1 | 0.09107 | 0.09091 | -0.00017 |
| Squad | Vắng mặt | 680 → 681 | 61.93078 | 61.90909 | -0.02169 |

Xác suất đạt Elite hoặc Superstar trước Exit thay đổi như sau.

- Từ Squad giảm từ 5.5396% xuống 5.5329%.
- Từ Role giảm từ 21.5972% xuống 21.5956%.

## Hồ sơ nguồn

Đối chiếu theo mã Transfermarkt gốc và tên. Notebook 01 chỉ bổ sung ngày trống trong bộ nhớ. Các liên kết dưới đây dẫn đến hồ sơ của Liên đoàn Bóng đá Đức (DFB Datencenter). [Bảng nguồn CSV](data/birth_dates_dfb.csv).

| ID gốc | Cầu thủ | Ngày sinh | Quý | Nguồn |
|---:|---|---|---|---|
| 837 | Thorben Marx | 01/06/1981 | Q2 | [DFB](https://datencenter.dfb.de/en/people/thorben-marx/player) |
| 1587 | Mario Eggimann | 24/01/1981 | Q1 | [DFB](https://datencenter.dfb.de/en/data-center/people/mario-eggimann/player) |
| 1944 | Deniz Dogan | 20/10/1979 | Q4 | [DFB](https://datencenter.dfb.de/en/data-center/people/deniz-dogan/player) |
| 2950 | Robert Almer | 20/03/1984 | Q1 | [DFB](https://datencenter.dfb.de/personen/robert-almer/spieler) |
| 3942 | Martin Lanig | 11/07/1984 | Q3 | [DFB](https://datencenter.dfb.de/personen/martin-lanig/spieler) |
| 6322 | Patrick Helmes | 01/03/1984 | Q1 | [DFB](https://datencenter.dfb.de/en/people/patrick-helmes/player) |
| 16565 | Daniel Halfar | 07/01/1988 | Q1 | [DFB](https://datencenter.dfb.de/datencenter/personen/daniel-halfar/spieler) |
| 20444 | Tobias Weis | 30/07/1985 | Q3 | [DFB](https://datencenter.dfb.de/datencenter/personen/tobias-weis/spieler) |
| 31599 | Norman Theuerkauf | 24/01/1987 | Q1 | [DFB](https://datencenter.dfb.de/datencenter/personen/norman-theuerkauf/spieler) |
| 42463 | Timo Gebhart | 12/04/1989 | Q2 | [DFB](https://datencenter.dfb.de/en/people/timo-gebhart/player) |
| 51190 | Marc Vucinovic | 19/09/1988 | Q3 | [DFB](https://datencenter.dfb.de/personen/marc-vucinovic/spieler) |
| 58124 | Julian Schieber | 13/02/1989 | Q1 | [DFB](https://datencenter.dfb.de/datencenter/personen/julian-schieber/spieler) |
| 58379 | Maximilian Beister | 06/09/1990 | Q3 | [DFB](https://datencenter.dfb.de/personen/maximilian-beister/spieler) |
| 79642 | Shinji Okazaki | 16/04/1986 | Q2 | [DFB](https://datencenter.dfb.de/en/data-center/people/shinji-okazaki/player) |
| 83188 | Marc Lais | 04/02/1991 | Q1 | [DFB](https://datencenter.dfb.de/en/data-center/people/marc-lais/player) |
| 94598 | Stefan Wannenwetsch | 19/01/1992 | Q1 | [DFB](https://datencenter.dfb.de/datencenter/personen/stefan-wannenwetsch/spieler) |
| 116272 | Benedikt Röcker | 19/11/1989 | Q4 | [DFB](https://datencenter.dfb.de/datencenter/personen/benedikt-roecker/spieler) |

## Tái hiện

Chạy notebook 01 với BO_SUNG = False cho bản trước (commit c0097a8) hoặc True cho bản sau. Sau mỗi lần chạy, chọn chế độ day_du trong notebook 02 và lưu kết quả riêng trước khi chạy tiếp. Chế độ nhanh dùng bản đã bổ sung.

