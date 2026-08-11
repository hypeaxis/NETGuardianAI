# Roadmap triển khai — NetGuardian AI

Kế hoạch 10 tuần, chia theo 5 giai đoạn. Mỗi tuần có mục tiêu cụ thể và tiêu chí hoàn thành (Definition of Done) để dễ theo dõi tiến độ.

## Tổng quan các giai đoạn

| Giai đoạn | Tuần | Nội dung chính |
|---|---|---|
| 1. Nền tảng & dữ liệu | 1-2 | Setup môi trường, khám phá & tiền xử lý dataset |
| 2. Mô hình AI | 3-4 | Huấn luyện, đánh giá, đóng gói mô hình |
| 3. Backend | 5-6 | API, database, model serving, tích hợp |
| 4. Frontend | 7-8 | Dashboard, realtime, UI/UX |
| 5. Hoàn thiện | 9-10 | Kiểm thử, tối ưu, tài liệu, demo |

---

## Giai đoạn 1: Nền tảng & dữ liệu

### Tuần 1 — Setup môi trường & khám phá dữ liệu

**Mục tiêu:**
- Khởi tạo repository, cấu trúc thư mục theo README
- Cài đặt Docker Desktop for Windows (bật WSL2 backend) và chạy thử Docker Compose cho PostgreSQL + MongoDB
- Tải dataset NF-UQ-NIDS-v2 từ Kaggle
- Phân tích khám phá dữ liệu (EDA): shape, kiểu dữ liệu, phân bố nhãn, tỷ lệ mất cân bằng giữa các lớp

> Môi trường phát triển: Windows 10 và Windows 11. Nếu làm việc trên cả hai máy, đảm bảo cùng version Node.js/Python (dùng file `.nvmrc`/`requirements.txt` để đồng bộ) và luôn commit file `.env.example` (không commit `.env` thật) để máy nào cũng cấu hình được nhanh.

**Deliverable:**
- Repo khởi tạo với cấu trúc thư mục hoàn chỉnh
- Notebook EDA (`ml/notebooks/01_eda.ipynb`) với biểu đồ phân bố nhãn, ma trận tương quan đặc trưng
- Ghi chú về đặc điểm dataset (tỷ lệ benign/attack theo từng dataset con)

### Tuần 2 — Tiền xử lý & chuẩn bị dữ liệu huấn luyện

**Mục tiêu:**
- Lấy mẫu phân tầng (stratified sampling) ~500K-1M bản ghi từ 76 triệu bản ghi gốc
- Xử lý dữ liệu thiếu, encode biến phân loại (protocol, port category)
- Chuẩn hoá đặc trưng số (StandardScaler/MinMaxScaler)
- Xử lý mất cân bằng lớp: class weighting hoặc SMOTE cho các lớp tấn công hiếm
- Chia tập train/validation/test (ví dụ 70/15/15), đảm bảo giữ tỷ lệ nhãn

**Deliverable:**
- Script `ml/preprocess.py` tái sử dụng được
- Bộ dữ liệu đã xử lý lưu tại `ml/data/processed/`
- Báo cáo ngắn về chiến lược xử lý mất cân bằng đã chọn

---

## Giai đoạn 2: Mô hình AI

### Tuần 3 — Huấn luyện mô hình baseline

**Mục tiêu:**
- Huấn luyện Random Forest và XGBoost cho bài toán phân loại đa lớp (20 loại tấn công + benign)
- Đánh giá bằng accuracy, precision/recall/F1 theo từng lớp (đặc biệt chú ý lớp hiếm), confusion matrix
- Phân tích feature importance để hiểu đặc trưng nào quan trọng nhất

**Deliverable:**
- Notebook `ml/notebooks/02_baseline_models.ipynb`
- Bảng so sánh hiệu năng Random Forest vs XGBoost
- Biểu đồ feature importance

### Tuần 4 — Mô hình phát hiện bất thường (Autoencoder) & tinh chỉnh

**Mục tiêu:**
- Xây dựng Autoencoder bằng PyTorch, huấn luyện chỉ trên traffic bình thường (benign)
- Dùng reconstruction error để phát hiện bất thường (anomaly detection) — bổ sung khả năng phát hiện tấn công chưa từng thấy (zero-day)
- So sánh hiệu năng kết hợp Autoencoder + XGBoost (two-stage detection) với mô hình đơn lẻ
- Tinh chỉnh hyperparameter (GridSearch/Optuna) cho mô hình có hiệu năng tốt nhất
- Export mô hình cuối cùng (`.pt` cho PyTorch, `.json`/`.pkl` cho XGBoost)

**Deliverable:**
- Notebook `ml/notebooks/03_autoencoder.ipynb`
- Mô hình đã huấn luyện lưu tại `ml/models/`
- Báo cáo so sánh: mô hình đơn lẻ vs kết hợp two-stage

---

## Giai đoạn 3: Backend

### Tuần 5 — Thiết kế database & API cơ bản

**Mục tiêu:**
- Thiết kế schema PostgreSQL (bảng: `alerts`, `rules`, `users`, `network_devices`)
- Thiết kế collection MongoDB (chuỗi thời gian: `raw_flows`, `feature_logs`)
- Xây dựng Express API cơ bản: CRUD cho alerts, endpoint nhận flow record
- Viết migration script cho PostgreSQL

**Deliverable:**
- Schema SQL hoàn chỉnh (`backend/src/models/`)
- API endpoint: `POST /api/flows`, `GET /api/alerts`, `GET /api/alerts/:id`
- Postman collection hoặc file `.http` để test API

### Tuần 6 — Model serving & Alert Engine

**Mục tiêu:**
- Xây dựng model server (FastAPI/Flask) load mô hình PyTorch + XGBoost, expose endpoint `/predict`
- Tích hợp Express gọi model server khi nhận flow mới
- Xây dựng Alert Engine: gán mức độ nghiêm trọng, khử trùng lặp cảnh báo trong khoảng thời gian ngắn
- Viết script replay dataset theo timestamp để mô phỏng traffic thời gian thực (thay thế network tap thật)
- Cấu hình WebSocket server để đẩy cảnh báo

**Deliverable:**
- Model server hoạt động độc lập, có thể test qua `curl`/Postman
- Pipeline hoàn chỉnh: flow record → model server → alert engine → lưu DB → WebSocket
- Script replay dataset (`backend/scripts/replay_dataset.js`)

---

## Giai đoạn 4: Frontend

### Tuần 7 — Dashboard cơ bản

**Mục tiêu:**
- Khởi tạo Next.js project với Tailwind CSS
- Xây dựng layout chính: sidebar, header, khu vực nội dung
- Trang danh sách cảnh báo (bảng, lọc theo mức độ nghiêm trọng/loại tấn công)
- Kết nối API lấy dữ liệu cảnh báo (SSR hoặc client-side fetch)

**Deliverable:**
- Trang `/alerts` hiển thị danh sách cảnh báo từ API
- Component tái sử dụng: `AlertTable`, `SeverityBadge`, `FilterBar`

### Tuần 8 — Realtime & trực quan hoá

**Mục tiêu:**
- Tích hợp WebSocket client, cập nhật cảnh báo mới theo thời gian thực không cần reload
- Xây dựng biểu đồ: số lượng cảnh báo theo thời gian, phân bố loại tấn công (dùng recharts/chart.js)
- Xây dựng bản đồ nhiệt/danh sách IP nguồn có nhiều cảnh báo nhất
- Responsive cho mobile/tablet

**Deliverable:**
- Dashboard cập nhật realtime khi có cảnh báo mới (demo bằng cách chạy script replay)
- Trang `/dashboard` với ít nhất 3 loại biểu đồ trực quan

---

## Giai đoạn 5: Hoàn thiện

### Tuần 9 — Kiểm thử & tối ưu

**Mục tiêu:**
- Viết unit test cho các hàm xử lý quan trọng (backend) và component chính (frontend)
- Kiểm thử end-to-end: từ replay dữ liệu đến hiển thị cảnh báo trên dashboard
- Đo hiệu năng: độ trễ từ lúc nhận flow đến lúc cảnh báo hiển thị trên dashboard
- Tối ưu truy vấn database (index cho các trường thường query)
- Xử lý edge case: dữ liệu thiếu, model server timeout, kết nối WebSocket bị ngắt

**Deliverable:**
- Bộ test cơ bản chạy được (`npm test`)
- Báo cáo độ trễ hệ thống (latency benchmark)
- Danh sách bug đã fix

### Tuần 10 — Tài liệu & demo

**Mục tiêu:**
- Hoàn thiện README, tài liệu API (Swagger/OpenAPI hoặc markdown)
- Viết báo cáo đồ án: mô tả bài toán, kiến trúc, kết quả mô hình, hạn chế và hướng phát triển
- Chuẩn bị kịch bản demo: replay một đoạn dữ liệu có tấn công thật để minh hoạ hệ thống phát hiện đúng
- Quay video demo ngắn (backup nếu demo trực tiếp gặp sự cố)
- Deploy thử (Vercel cho frontend, Railway/Render cho backend, nếu có thời gian)

**Deliverable:**
- README.md và tài liệu API hoàn chỉnh
- Báo cáo đồ án (PDF/Word)
- Video demo 3-5 phút
- (Tuỳ chọn) Link deploy trực tuyến

---

## Ghi chú quản lý rủi ro

| Rủi ro | Phương án dự phòng |
|---|---|
| Dataset quá lớn, máy cá nhân không xử lý nổi | Dùng Kaggle Notebook/Google Colab (GPU miễn phí) cho giai đoạn huấn luyện |
| Mô hình Autoencoder khó hội tụ | Ưu tiên hoàn thiện XGBoost/Random Forest trước (đủ để demo), Autoencoder là phần nâng cao có thể lược bớt nếu thiếu thời gian |
| Không có network tap thật để lấy traffic real-time | Dùng script replay dataset theo timestamp — vẫn thể hiện đúng luồng "thời gian thực" của kiến trúc |
| WebSocket phức tạp khi mới làm quen | Có thể thay bằng polling (fetch định kỳ mỗi 5-10s) như phương án tối thiểu, nâng cấp lên WebSocket nếu còn thời gian |

## Tiêu chí đánh giá thành công tổng thể

- Mô hình đạt F1-score hợp lý (>0.85) trên tập test, đặc biệt với các lớp tấn công phổ biến
- Pipeline end-to-end hoạt động ổn định: replay dữ liệu → phát hiện → lưu trữ → hiển thị realtime
- Dashboard trực quan, dễ hiểu, thể hiện rõ được insight (loại tấn công nào phổ biến nhất, xu hướng theo thời gian)
- Giải thích được *tại sao* một flow bị coi là tấn công dựa trên kiến thức mạng (không chỉ chạy model như hộp đen)
