# Feature Dictionary — Standard NetFlow Feature Set

Tài liệu này trích trực tiếp từ Bảng 1 của bài báo gốc:

> Sarhan, M., Layeghy, S., Portmann, M. (2022). "Towards a Standard Feature Set for Network Intrusion Detection System Datasets." Mobile Networks and Applications, 27, 357–370.

## Mục đích

Bài báo đề xuất một tập đặc trưng NetFlow chuẩn hóa gồm 43 thuộc tính, dùng để so sánh và hợp nhất các bộ dữ liệu NIDS trên nhiều môi trường mạng khác nhau. Theo tài liệu, đây là tập đặc trưng flow-based, lấy từ header gói tin, không phụ thuộc payload, và phù hợp cho phân tích học máy / phát hiện xâm nhập.

## 43 đặc trưng NetFlow chuẩn (Table 1)

| STT | Tên thuộc tính | Mô tả |
|---:|---|---|
| 1 | IPV4_SRC_ADDR | Địa chỉ IPv4 nguồn |
| 2 | IPV4_DST_ADDR | Địa chỉ IPv4 đích |
| 3 | L4_SRC_PORT | Số cổng nguồn ở tầng 4 |
| 4 | L4_DST_PORT | Số cổng đích ở tầng 4 |
| 5 | PROTOCOL | Mã giao thức IP |
| 6 | L7_PROTO | Giao thức lớp 7 (định danh số) |
| 7 | IN_BYTES | Tổng số byte đi vào trong flow |
| 8 | OUT_BYTES | Tổng số byte đi ra trong flow |
| 9 | IN_PKTS | Tổng số gói tin đi vào trong flow |
| 10 | OUT_PKTS | Tổng số gói tin đi ra trong flow |
| 11 | FLOW_DURATION_MILLISECONDS | Thời lượng flow tính bằng mili giây |
| 12 | TCP_FLAGS | Tổng hợp tất cả cờ TCP của flow |
| 13 | CLIENT_TCP_FLAGS | Tổng hợp tất cả cờ TCP phía client |
| 14 | SERVER_TCP_FLAGS | Tổng hợp tất cả cờ TCP phía server |
| 15 | DURATION_IN | Thời lượng luồng từ client đến server (ms) |
| 16 | DURATION_OUT | Thời lượng luồng từ server đến client (ms) |
| 17 | MIN_TTL | Giá trị TTL nhỏ nhất của flow |
| 18 | MAX_TTL | Giá trị TTL lớn nhất của flow |
| 19 | LONGEST_FLOW_PKT | Kích thước gói dài nhất trong flow (byte) |
| 20 | SHORTEST_FLOW_PKT | Kích thước gói ngắn nhất trong flow (byte) |
| 21 | MIN_IP_PKT_LEN | Độ dài nhỏ nhất của gói IP trong flow |
| 22 | MAX_IP_PKT_LEN | Độ dài lớn nhất của gói IP trong flow |
| 23 | SRC_TO_DST_SECOND_BYTES | Tốc độ byte từ source đến destination (byte/s) |
| 24 | DST_TO_SRC_SECOND_BYTES | Tốc độ byte từ destination đến source (byte/s) |
| 25 | RETRANSMITTED_IN_BYTES | Số byte TCP bị retransmit theo hướng src -> dst |
| 26 | RETRANSMITTED_IN_PKTS | Số packet TCP bị retransmit theo hướng src -> dst |
| 27 | RETRANSMITTED_OUT_BYTES | Số byte TCP bị retransmit theo hướng dst -> src |
| 28 | RETRANSMITTED_OUT_PKTS | Số packet TCP bị retransmit theo hướng dst -> src |
| 29 | SRC_TO_DST_AVG_THROUGHPUT | Băng thông trung bình từ source đến destination (bps) |
| 30 | DST_TO_SRC_AVG_THROUGHPUT | Băng thông trung bình từ destination đến source (bps) |
| 31 | NUM_PKTS_UP_TO_128_BYTES | Số packet có kích thước IP <= 128 byte |
| 32 | NUM_PKTS_128_TO_256_BYTES | Số packet có kích thước IP trong khoảng > 128 và <= 256 byte |
| 33 | NUM_PKTS_256_TO_512_BYTES | Số packet có kích thước IP trong khoảng > 256 và <= 512 byte |
| 34 | NUM_PKTS_512_TO_1024_BYTES | Số packet có kích thước IP trong khoảng > 512 và <= 1024 byte |
| 35 | NUM_PKTS_1024_TO_1514_BYTES | Số packet có kích thước IP trong khoảng > 1024 và <= 1514 byte |
| 36 | TCP_WIN_MAX_IN | Cửa sổ TCP tối đa theo hướng src -> dst |
| 37 | TCP_WIN_MAX_OUT | Cửa sổ TCP tối đa theo hướng dst -> src |
| 38 | ICMP_TYPE | Loại ICMP (ICMP type * 256 + ICMP code) |
| 39 | ICMP_IPV4_TYPE | Loại ICMP IPv4 |
| 40 | DNS_QUERY_ID | ID giao dịch truy vấn DNS |
| 41 | DNS_QUERY_TYPE | Loại truy vấn DNS (ví dụ 1=A, 2=NS, ...) |
| 42 | DNS_TTL_ANSWER | TTL của bản ghi A đầu tiên trong phản hồi DNS (nếu có) |
| 43 | FTP_COMMAND_RET_CODE | Mã trả về của lệnh FTP từ client |

## Ghi chú

- Tổng số thuộc tính: 43.
- Đây là tập đặc trưng chuẩn được đề xuất trong bài báo để chuẩn hóa dữ liệu NIDS.
- Việc dùng chung bộ đặc trưng giúp so sánh mô hình trên nhiều dataset khác nhau, đồng thời merge dữ liệu từ nhiều môi trường mạng lại với nhau.
- Trong mô hình NetGuardian AI, bộ 43 thuộc tính này là nền tảng để chuẩn hóa dữ liệu và xây dựng feature pipeline cho phát hiện xâm nhập.

## Liên kết tham khảo

- Sarhan, M., Layeghy, S., Portmann, M. (2022). Towards a Standard Feature Set for Network Intrusion Detection System Datasets.
- Tài liệu PDF tham chiếu được lưu trong: `docs/referenced paper/2101.11315v2.pdf`

