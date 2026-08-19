# Đặc điểm dataset NF-UQ-NIDS-v2

## 1. Nguồn dữ liệu
Dataset hiện có trong repo: `data/NF-UQ-NIDS-v2.csv`

Đây là phiên bản NetFlow chuẩn hóa theo bài báo tham khảo:

> Sarhan, M., Layeghy, S., Portmann, M. (2022). "Towards a Standard Feature Set for Network Intrusion Detection System Datasets."

## 2. Cấu trúc dữ liệu
Dataset hiện có bao gồm 46 cột:
- 43 cột đặc trưng NetFlow theo chuẩn
- 1 cột nhãn binary: `Label`
- 1 cột nhãn chi tiết: `Attack`
- 1 cột nguồn dataset: `Dataset`

Các cột thuộc tính chuẩn bao gồm các nhóm như:
- thông tin định danh luồng: `IPV4_SRC_ADDR`, `IPV4_DST_ADDR`, `L4_SRC_PORT`, `L4_DST_PORT`, `PROTOCOL`
- thông lượng: `IN_BYTES`, `OUT_BYTES`, `IN_PKTS`, `OUT_PKTS`
- thời lượng và TTL: `FLOW_DURATION_MILLISECONDS`, `DURATION_IN`, `DURATION_OUT`, `MIN_TTL`, `MAX_TTL`
- thông tin TCP: `TCP_FLAGS`, `CLIENT_TCP_FLAGS`, `SERVER_TCP_FLAGS`, `TCP_WIN_MAX_IN`, `TCP_WIN_MAX_OUT`
- thông tin retransmission và throughput: `RETRANSMITTED_*`, `SRC_TO_DST_SECOND_BYTES`, `DST_TO_SRC_SECOND_BYTES`
- kích thước gói và phân bố packet size
- ICMP, DNS, FTP metadata

## 3. Kết quả kiểm tra sơ bộ trên dataset
Kiểm tra bằng Python cho thấy:
- số dòng: 75,987,976 (theo mô tả gốc của dataset)
- số cột: 46
- số feature số học chuẩn: 43
- không phát hiện dữ liệu thiếu tổng thể trong các cột chính

## 4. Đặc điểm quan sát
- Dataset là dữ liệu NetFlow, nên phù hợp cho phát hiện xâm nhập theo luồng mạng hơn là packet capture thô.
- Tập dữ liệu có tính mất cân bằng rõ rệt giữa lớp benign và lớp tấn công; đây là đặc điểm rất thường gặp trong NIDS.
- `Attack` chứa các loại tấn công cụ thể (DoS, DDoS, Brute Force, Injection, Reconnaissance, ...), giúp thực hiện phân loại đa lớp.
- `Label` là nhãn nhị phân (benign / attack), phục vụ bài toán binary classification.
- `Dataset` cung cấp nguồn gốc dữ liệu, rất hữu ích khi cần so sánh hoặc hợp nhất nhiều môi trường mạng.

## 5. Ý nghĩa cho Milestone 1.1
Dataset này đáp ứng được mục tiêu của giai đoạn 1.1 vì:
- có sẵn dữ liệu chuẩn NetFlow trong repo
- khớp với tập đặc trưng chuẩn 43 thuộc tính
- phù hợp để tiến hành EDA, phân tích mất cân bằng và chuẩn bị pipeline tiền xử lý cho giai đoạn sau

## 6. Kết quả bàn giao
- Dataset chuẩn đã sẵn sàng ở `data/NF-UQ-NIDS-v2.csv`
- Notebook EDA đầu tiên được tạo tại `ml/notebooks/01_eda.ipynb`
- Ghi chú đặc điểm dataset được lưu tại file này
