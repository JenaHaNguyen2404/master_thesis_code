# AgGoT-TS: Agentic Graph of Thoughts for Time Series

Mã nguồn, dữ liệu và kết quả thực nghiệm của luận văn thạc sĩ
**"Dự báo chuỗi thời gian bằng mạng nơ-ron và mô phỏng Monte Carlo cho quản lý tồn kho"**
(Khoa Toán – Tin, Đại học Bách khoa Hà Nội).

AgGoT-TS là một hệ đa tác tử dùng đồ thị suy luận (Graph of Thoughts) để tự động hóa quy trình từ dữ liệu đến chính
sách tồn kho. Khác với Graph of Thoughts gốc, mỗi bước suy luận không dùng mô hình ngôn ngữ lớn mà là một công cụ tính
toán: kiểm định thống kê quyết định việc biến đổi dữ liệu, các mô hình DLinear, TSMixer và iTransformer được huấn luyện
và gộp lại, rồi chính sách tồn kho $(r, Q)$ được tính và đánh giá bằng mô phỏng Monte Carlo trên ba kịch bản nhu cầu.

## Cài đặt

Yêu cầu Python 3.10 trở lên (đã chạy với Python 3.12, CPU).

```bash
pip install -r requirements.txt
```

## Chạy thực nghiệm

Chạy từ thư mục gốc của kho:

```bash
# thực nghiệm chính (khoảng 6 phút trên CPU)
python3 scripts/run_ch3.py outputs/ch3_kb

# không dùng chuẩn hóa Welford
python3 scripts/run_ch3.py outputs/ch3_kb_noWF yj,diff,sdiff

# chọn tập gộp theo tương quan sai số
AGG=corr python3 scripts/run_ch3.py outputs/ch3_kb_corr
```

Biến môi trường dùng để chạy thử nhanh: `SEEDS` (mặc định `0,1,2`), `NT` (số lần thử Optuna), `NTC` (số lần thử khi chọn
theo chi phí), `EP` (số epoch tối đa). Ví dụ: `SEEDS=0 NT=1 EP=2 python3 scripts/run_ch3.py outputs/thu`.

Tác tử điều phối dùng thời gian chạy đo được để chọn bước tiếp theo, nên không nên chạy việc nặng khác song song; kết
quả có thể khác nhẹ giữa các máy.

## Dữ liệu

`datasets/data_full_genV1.csv`: nhu cầu của một sản phẩm từ 01/2015 đến 12/2024 cùng mười biến thị trường và kinh tế
vĩ mô. Số liệu theo tháng được nội suy lên 4 kỳ mỗi tháng, được 477 kỳ và 11 biến.

| Cột | Ý nghĩa |
|---|---|
| `Month` | Thời điểm của kỳ |
| `Quantity` | Nhu cầu sản phẩm (biến cần dự báo) |
| `CompetitorQuantity` | Sản lượng của đối thủ |
| `PromotionAmount` | Chi phí khuyến mãi |
| `Construction` | Chỉ số ngành xây dựng |
| `CPI` | Chỉ số giá tiêu dùng (% thay đổi) |
| `Exports`, `Imports` | Kim ngạch xuất khẩu, nhập khẩu |
| `IPI` | Chỉ số sản xuất công nghiệp (% thay đổi) |
| `RegisteredFDI`, `DisbursedFDI` | Vốn FDI đăng ký, giải ngân |
| `RetailSales` | Tổng mức bán lẻ |

Chia theo thời gian: huấn luyện 333 kỳ, xác thực 48 kỳ, kiểm tra 96 kỳ.

## Thiết lập chính

| Nhóm | Giá trị |
|---|---|
| Dự báo | cửa sổ W = 24 kỳ, tầm dự báo H = 4 kỳ |
| Tồn kho | c_o = 50 000; c_h = 2; c_s = 5; thời gian chờ L = 2 kỳ |
| Ba kịch bản | Mid = dự báo; High, Low = dự báo ± 1,96·σ_D/√n_val (σ_D: độ lệch chuẩn nhu cầu trên tập xác thực) |
| Mô phỏng | N_MC = 500; sai số chuẩn N(0, σ_e²), dùng chung số ngẫu nhiên cho mọi mô hình |
| Đồ thị và điều phối | B = 3; η = 5; c_ucb = 0,1; λ_c = 1; Θ = 600 giây |


## Trích dẫn

Luận văn phát triển tiếp từ nghiên cứu đã được công bố:

Nguyen Thi Ngoc Anh, Nguyen Thi Xuan Hoa, Nguyen Thi Ha, Vu Hai Anh, Tran Ngoc Thang, Phuong Anh Nguyen.
*Optimizing supply chain operations using advanced Time-Series Mixer models for demand forecasting and inventory under
uncertain demand*. Expert Systems with Applications, 2026. https://doi.org/10.1016/j.eswa.2025.128955
