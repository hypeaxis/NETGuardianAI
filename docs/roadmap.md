# Roadmap phát triển — NetGuardian AI

Đây là lộ trình phát triển dự án cá nhân, được tổ chức theo **giai đoạn/milestone** thay vì deadline cố định — vì mục tiêu là xây dựng một hệ thống chất lượng production-ready để đưa vào portfolio, không phải hoàn thành đúng hạn nộp bài. Mỗi milestone có tiêu chí hoàn thành rõ ràng để dễ theo dõi tiến độ và viết changelog.

Trạng thái: `✅ Hoàn thành` · `🔄 Đang làm` · `📋 Dự kiến`

---

## Giai đoạn 1: Nền tảng & dữ liệu

### Milestone 1.1 — Thiết lập môi trường & khám phá dữ liệu `✅ Hoàn thành`

- Khởi tạo repository với cấu trúc thư mục chuẩn, cấu hình Docker Compose (PostgreSQL + MongoDB)
- Tải dataset NF-UQ-NIDS-v2, thực hiện EDA: phân bố nhãn, tỷ lệ mất cân bằng, tương quan đặc trưng
- **Kết quả bàn giao**: notebook EDA (`ml/notebooks/01_eda.ipynb`), ghi chú đặc điểm dataset (`docs/dataset_characteristics.md`)

> Đã hoàn thành bằng dữ liệu thực có sẵn trong repo: `data/NF-UQ-NIDS-v2.csv`, kèm cấu hình Docker và environment ML ở `docker-compose.yml` và `ml/requirements.txt`.

### Milestone 1.2 — Tiền xử lý & chuẩn bị dữ liệu huấn luyện `📋`

- Lấy mẫu phân tầng ~500K-1M bản ghi, xử lý dữ liệu thiếu, encode biến phân loại, chuẩn hoá đặc trưng số
- Áp dụng kỹ thuật xử lý mất cân bằng (class weighting/SMOTE) cho các lớp tấn công hiếm
- **Kết quả bàn giao**: pipeline tiền xử lý tái sử dụng được (`ml/preprocess.py`), dữ liệu đã xử lý

---

## Giai đoạn 2: Mô hình AI

### Milestone 2.1 — Mô hình phân loại baseline `📋`

- Huấn luyện Random Forest và XGBoost cho phân loại đa lớp (20 loại tấn công + benign)
- Đánh giá bằng F1-score theo từng lớp, confusion matrix, phân tích feature importance
- **Kết quả bàn giao**: bảng so sánh hiệu năng, biểu đồ feature importance

### Milestone 2.2 — Phát hiện bất thường & mô hình two-stage `📋`

- Xây dựng Autoencoder (PyTorch) huấn luyện trên traffic bình thường, phát hiện zero-day qua reconstruction error
- So sánh hiệu năng kết hợp Autoencoder + XGBoost (two-stage) với mô hình đơn lẻ
- Tinh chỉnh hyperparameter, export mô hình cuối cùng
- **Kết quả bàn giao**: mô hình đã huấn luyện, báo cáo so sánh trong `docs/evaluation.md`

### Milestone 2.3 — Explainability (SHAP) `📋`

- Tích hợp SHAP để giải thích từng cảnh báo: đặc trưng nào (port, byte rate, TCP flags...) khiến flow bị đánh dấu nghi vấn
- **Kết quả bàn giao**: hàm sinh SHAP explanation, ví dụ minh hoạ trong `docs/model-card.md`

---

## Giai đoạn 3: Backend

### Milestone 3.1 — Database schema & API cơ bản `📋`

- Thiết kế schema PostgreSQL (`alerts`, `rules`, `users`, `network_devices`) và collection MongoDB (`raw_flows`, `feature_logs`)
- Xây dựng Express API: nhận flow record, CRUD cho alerts
- **Kết quả bàn giao**: schema hoàn chỉnh, API endpoints cơ bản, tài liệu tại `docs/api-reference.md`

### Milestone 3.2 — Model serving & Alert Engine `📋`

- Xây dựng model server (FastAPI) load mô hình, expose endpoint `/predict`
- Alert Engine: gán mức độ nghiêm trọng, khử trùng lặp cảnh báo
- Script replay dataset theo timestamp để mô phỏng traffic thời gian thực
- Cấu hình WebSocket server đẩy cảnh báo
- **Kết quả bàn giao**: pipeline hoàn chỉnh flow → predict → alert → DB → WebSocket

---

## Giai đoạn 4: Frontend

### Milestone 4.1 — Dashboard cơ bản `📋`

- Next.js + Tailwind CSS, layout chính, trang danh sách cảnh báo có lọc/tìm kiếm
- **Kết quả bàn giao**: trang `/alerts` hoạt động, kết nối API thật

### Milestone 4.2 — Realtime & trực quan hoá `📋`

- Tích hợp WebSocket client, biểu đồ xu hướng tấn công, bản đồ nhiệt IP nguồn
- Hiển thị SHAP explanation cho từng cảnh báo trên UI
- Responsive cho mobile/tablet
- **Kết quả bàn giao**: dashboard cập nhật realtime, ít nhất 3 loại biểu đồ trực quan, GIF demo cho README

---

## Giai đoạn 5: Production-readiness

### Milestone 5.1 — Kiểm thử & benchmark `📋`

- Unit test cho backend/frontend, test end-to-end
- Benchmark độ trễ end-to-end (flow → cảnh báo hiển thị), tối ưu truy vấn database
- **Kết quả bàn giao**: bộ test cơ bản, báo cáo benchmark trong `docs/evaluation.md`

### Milestone 5.2 — CI/CD & deploy `📋`

- GitHub Actions: lint, test tự động khi push/PR
- Deploy frontend (Vercel), backend (Railway/Render), model server (Render/Fly.io)
- **Kết quả bàn giao**: pipeline CI/CD hoạt động, link demo trực tuyến trong README

### Milestone 5.3 — Tài liệu & trình bày `📋`

- Hoàn thiện toàn bộ file trong `docs/`, quay video demo 2-3 phút
- Viết bài case study/blog post mô tả quá trình xây dựng — dùng để chia sẻ trên LinkedIn/portfolio site
- **Kết quả bàn giao**: docs đầy đủ, video demo, bài viết case study

---

## Định hướng phát triển tương lai (sau MVP)

Phần này thể hiện tư duy sản phẩm dài hạn — nên giữ lại trong CV/portfolio dù chưa triển khai, để cho thấy bạn hiểu hệ thống có thể mở rộng theo hướng nào:

- **Streaming thật**: thay thế script replay dataset bằng pipeline Kafka/Redis Streams để xử lý luồng NetFlow thật từ router
- **Mô hình nâng cao**: thử nghiệm kiến trúc Transformer hoặc Graph Neural Network cho dữ liệu chuỗi thời gian mạng, so sánh với baseline XGBoost
- **Federated learning**: huấn luyện phân tán trên nhiều mạng khác nhau mà không cần chia sẻ dữ liệu thô (hướng nghiên cứu XAI FL-IDS)
- **Tích hợp SIEM**: xuất cảnh báo theo chuẩn STIX/TAXII để tích hợp với các công cụ SOC khác
- **Mobile app**: ứng dụng nhận thông báo đẩy khi có cảnh báo mức độ nghiêm trọng cao
- **Đa ngôn ngữ cho dashboard**: hỗ trợ tiếng Anh để dự án dễ tiếp cận nhà tuyển dụng quốc tế hơn

## Nhật ký thay đổi

Các thay đổi cụ thể theo từng phiên bản được ghi tại [`CHANGELOG.md`](../CHANGELOG.md) ở thư mục gốc.
