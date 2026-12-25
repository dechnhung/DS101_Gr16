# Hạng mùa trước có giúp dự báo lần vắng mặt đầu tiên?

**Câu trả lời ngắn khi bảo vệ.** Trong nhóm đang ở Role, tỷ lệ vắng mặt mùa sau cao hơn khi mùa trước ở Squad so với Elite. Vì vậy, xích bậc một là mô hình xấp xỉ. Các kỳ vọng ở mục IV được tính dưới giả định mô hình. Không thể suy ra rằng lịch sử thi đấu không quan trọng.

## Phép kiểm tra bổ sung

Xét ba mùa liền nhau. Giữ cố định mùa giữa ở Role. Chỉ xét mùa cuối có trạng thái hợp lệ và so sánh hai hạng mùa đầu. Mỗi phân số là số bộ ba kết thúc bằng s5 trên tổng số bộ ba hợp lệ. Một cầu thủ có thể đóng góp nhiều bộ ba.

| Quý | Squad → Role → Exit | Elite → Role → Exit | Hiệu tỷ lệ (điểm phần trăm) | Khoảng bootstrap 95% |
|---|---:|---:|---:|---:|
| Q1 | 73/289 = 25.26% | 39/332 = 11.75% | +13.51 | [7.42, 19.60] |
| Q4 | 36/157 = 22.93% | 19/203 = 9.36% | +13.57 | [5.70, 21.43] |

Mỗi quý lấy mẫu có hoàn lại 2,000 lần theo cầu thủ. Giữ cả hai nhóm lượt chuyển của cùng một người trong mỗi lần lấy mẫu. Khoảng phân vị đo bất định của hiệu tỷ lệ trong từng quý. Khoảng này khác khoảng của hiệu số mùa Q4 trừ Q1 ở mục IV.

**Giới hạn.** Đây là so sánh khám phá, chọn sau khi xem dữ liệu, chưa hiệu chỉnh cho nhiều phép thử. Tuổi, kinh nghiệm và mùa giải có thể liên quan đến cả lịch sử lẫn khả năng vắng mặt. Kết quả đặt nghi vấn về giả định bậc một, chưa phải kiểm định tổng thể hay bằng chứng nhân quả. Có thể kiểm tra thêm trên các mùa giữ lại, so sánh dự báo có và không có thông tin mùa trước.

## Tái lập từ thư mục notebooks/markov

Chạy đoạn Python dưới đây với [dữ liệu của báo cáo](data/markov_input.csv). Các hạng s1, s2, s3 lần lượt là Squad, Role và Elite.

```python
import numpy as np
import pandas as pd
from pathlib import Path

d = pd.read_csv(Path("data/markov_input.csv"), keep_default_na=False)
years = [str(y) for y in range(2012, 2024)]
for q in [1, 4]:
    a = d.loc[d.quarter == q].sort_values("player_id")[years].to_numpy()
    blocks = []
    for prev in ["s1", "s3"]:
        valid = ((a[:, :-2] == prev) & (a[:, 1:-1] == "s2")
                 & np.isin(a[:, 2:], ["s1", "s2", "s3", "s4", "s5"]))
        blocks.extend([(valid & (a[:, 2:] == "s5")).sum(1), valid.sum(1)])
    counts = np.array(blocks).T
    rng = np.random.default_rng(42)
    n = len(counts)
    x, y, z, w = np.concatenate([
        counts[rng.integers(n, size=(40, n))].sum(1) for _ in range(50)
    ]).T
    assert (y > 0).all() and (w > 0).all()
    print(q, counts.sum(0), np.percentile(100*(x/y-z/w), [2.5, 97.5]))
```
