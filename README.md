# NetGuardian AI

**Hệ thống phát hiện xâm nhập mạng thời gian thực, kết hợp Deep Learning và Gradient Boosting, giám sát đồng thời mạng doanh nghiệp và hệ sinh thái IoT.**

[Demo trực tuyến](#) · [Video demo](#) · [Model Card](docs/model-card.md) · [Kiến trúc chi tiết](docs/architecture.md)

<!-- Gợi ý: chèn 1 GIF/screenshot dashboard ở đây ngay sau khi có UI — đây là phần nhà tuyển dụng nhìn đầu tiên -->
<!-- ![dashboard-demo](docs/assets/dashboard-demo.gif) -->

---

## Vì sao dự án này tồn tại

Phần lớn giải pháp NIDS thương mại vẫn dựa vào rule tĩnh (signature-based), không phát hiện được tấn công zero-day hoặc hành vi dò quét mới. Đồng thời, ranh giới giữa mạng doanh nghiệp và mạng thiết bị IoT (camera, router, smart plug) đang mờ dần — thiết bị IoT giá rẻ thường thiếu bản vá, dễ bị biến thành botnet DDoS mà người dùng không hề hay biết.

NetGuardian AI là dự án cá nhân tôi xây dựng để giải quyết đúng bài toán này: học hành vi mạng bình thường (cả doanh nghiệp lẫn IoT) và phát hiện bất thường theo thời gian thực dựa trên luồng NetFlow — đồng thời là nơi tôi thực hành toàn bộ chu trình một hệ thống AI-driven thực tế: từ xử lý dữ liệu, huấn luyện mô hình, xây dựng backend/API, đến dashboard giám sát production-ready.

## Kết quả nổi bật

<!-- Điền số liệu thật sau khi có kết quả huấn luyện — đây là phần quan trọng nhất để CV/README thuyết phục nhà tuyển dụng -->

| Chỉ số | Kết quả |
|---|---|
| F1-score (macro, đa lớp) | _điền sau khi có kết quả_ |
| Độ trễ end-to-end (flow → cảnh báo hiển thị) | _điền sau khi benchmark_ |
| Số loại tấn công phát hiện được | 20 loại (DoS, Exploits, Brute Force, Backdoor, Botnet DDoS...) |
| Quy mô dữ liệu huấn luyện | ~76 triệu bản ghi NetFlow (NF-UQ-NIDS-v2) |

Chi tiết đầy đủ về phương pháp đánh giá, benchmark và giới hạn mô hình: xem [`docs/model-card.md`](docs/model-card.md) và [`docs/evaluation.md`](docs/evaluation.md).

## Kiến trúc hệ thống

```
NetFlow Collector (router/switch, hoặc script replay dataset)
        │
        ▼
Feature Ingestion API (Node.js/Express)
        │
        ▼
Mô hình AI (PyTorch Autoencoder + XGBoost/Random Forest)
        │
        ▼
Alert Engine (Express) — chấm điểm rủi ro, giải thích qua SHAP
        │
   ┌────┴────┐
   ▼         ▼
PostgreSQL  MongoDB
(cảnh báo,  (chuỗi thời
 quy tắc)    gian thô)
   └────┬────┘
        ▼
WebSocket / SSE (đẩy cảnh báo tức thời)
        │
        ▼
Dashboard giám sát (Next.js + Tailwind CSS)
```

Luồng xử lý chi tiết, các quyết định thiết kế (vì sao chọn NetFlow thay vì raw packet, vì sao two-stage detection...) được ghi lại tại [`docs/architecture.md`](docs/architecture.md) và [`docs/decisions/`](docs/decisions/).

## Tính năng chính

- **Phát hiện đa lớp**: phân loại 20 loại tấn công cụ thể bằng XGBoost/Random Forest
- **Phát hiện zero-day**: Autoencoder (PyTorch) học traffic bình thường, gắn cờ bất thường qua reconstruction error mà không cần biết trước loại tấn công
- **Giải thích được (Explainable AI)**: mỗi cảnh báo kèm SHAP values, chỉ rõ đặc trưng nào (port, byte rate, TCP flags...) khiến flow bị đánh dấu nghi vấn — không phải hộp đen
- **Cảnh báo thời gian thực**: WebSocket đẩy cảnh báo mới ngay khi phát sinh, không cần reload
- **Dashboard trực quan**: bản đồ nhiệt IP nguồn, biểu đồ xu hướng tấn công theo thời gian, lọc theo mức độ nghiêm trọng

## Tech stack

| Thành phần | Công nghệ | Lý do chọn |
|---|---|---|
| Frontend | Next.js, React, Tailwind CSS | SSR cho tốc độ tải nhanh, ecosystem lớn |
| Backend | Node.js, Express | Phù hợp I/O-bound (nhận flow liên tục), dễ tích hợp WebSocket |
| Database | PostgreSQL (dữ liệu có cấu trúc) + MongoDB (chuỗi thời gian) | Kết hợp đúng loại DB cho đúng loại dữ liệu, thay vì dùng một DB cho tất cả |
| AI/ML | PyTorch (Autoencoder), XGBoost, Random Forest | Two-stage detection: unsupervised cho zero-day + supervised cho độ chính xác cao trên tấn công đã biết |
| Model serving | FastAPI | Tách biệt vòng đời mô hình khỏi backend chính, dễ scale độc lập |

Toàn bộ lý do lựa chọn công nghệ được giải thích chi tiết tại [`docs/decisions/`](docs/decisions/) — phần này tôi viết theo dạng Architecture Decision Record (ADR) để ghi lại quá trình tư duy kỹ thuật, không chỉ là kết quả cuối cùng.

## Dataset

**NF-UQ-NIDS-v2** — dataset chuẩn hoá theo định dạng NetFlow v9, gộp 4 dataset benchmark (UNSW-NB15, CSE-CIC-IDS2018, ToN-IoT, BoT-IoT) để bao phủ cả mạng doanh nghiệp lẫn mạng IoT/đời thường, tránh mô hình chỉ khớp với một loại mạng hẹp.

- ~76 triệu bản ghi, 43 đặc trưng NetFlow, 20 loại tấn công
- Nguồn: [Kaggle - NF-UQ-NIDS-v2](https://www.kaggle.com/datasets/aryashah2k/nfuqnidsv2-network-intrusion-detection-dataset)
- Trích dẫn gốc: Sarhan, M., Layeghy, S., Portmann, M. (2022). *"Towards a Standard Feature Set for Network Intrusion Detection System Datasets."* Mobile Networks and Applications, 27, 357–370.

Chi tiết quá trình tiền xử lý, xử lý mất cân bằng dữ liệu: [`docs/model-card.md`](docs/model-card.md).

## Cấu trúc thư mục

```
netguardian-ai/
├── frontend/                  # Next.js dashboard
├── backend/                   # Express API
├── ml/                        # Notebook, script huấn luyện PyTorch/XGBoost
├── model-server/               # FastAPI phục vụ dự đoán
├── docs/                      # Tài liệu kỹ thuật đầy đủ (xem bên dưới)
└── README.md
```

## Tài liệu chi tiết

| File | Nội dung |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Kiến trúc hệ thống đầy đủ, sơ đồ luồng dữ liệu, trade-off thiết kế |
| [`docs/model-card.md`](docs/model-card.md) | Tài liệu mô hình AI theo chuẩn Model Card: dataset, cách huấn luyện, metrics, giới hạn |
| [`docs/evaluation.md`](docs/evaluation.md) | Kết quả benchmark chi tiết, so sánh các phương án mô hình |
| [`docs/api-reference.md`](docs/api-reference.md) | Tài liệu API endpoints |
| [`docs/decisions/`](docs/decisions/) | Architecture Decision Records — lý do đằng sau các lựa chọn kỹ thuật quan trọng |
| [`docs/roadmap.md`](docs/roadmap.md) | Lộ trình phát triển: đã làm, đang làm, dự kiến mở rộng |
| [`docs/deployment.md`](docs/deployment.md) | Hướng dẫn triển khai production |
| `CHANGELOG.md` | Lịch sử thay đổi theo phiên bản |

## Cài đặt & chạy dự án

Môi trường phát triển: **Windows 10 và Windows 11**. Yêu cầu công cụ:

- [Node.js](https://nodejs.org/) (LTS, ≥18)
- [Python](https://www.python.org/downloads/) (≥3.10) — tick **"Add Python to PATH"** khi cài
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/) (bật WSL2 backend)
- [Git for Windows](https://git-scm.com/download/win)

Lệnh dùng cho **PowerShell**:

```powershell
# Clone repository
git clone <repo-url>
cd netguardian-ai

# Backend
cd backend; npm install

# Frontend
cd ..\frontend; npm install

# Môi trường ML (khuyến nghị dùng venv để tránh xung đột package)
cd ..\ml
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Cấu hình biến môi trường
Copy-Item .env.example .env

# Chạy database (mở Docker Desktop trước)
docker compose up -d postgres mongodb

# Chạy backend
cd ..\backend; npm run dev

# Chạy frontend (terminal mới)
cd frontend; npm run dev
```

> Nếu `.\venv\Scripts\Activate.ps1` báo lỗi execution policy, mở PowerShell với quyền Administrator và chạy một lần:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

## Roadmap & định hướng phát triển

Xem [`docs/roadmap.md`](docs/roadmap.md) để biết những gì đã hoàn thành, đang làm, và kế hoạch mở rộng (CI/CD, deploy production, mở rộng sang mô hình Transformer, hỗ trợ streaming thật qua Kafka...).

## Về tác giả

Dự án cá nhân được xây dựng để thực hành toàn bộ chu trình một hệ thống AI-driven thực tế — từ network engineering, data science, đến full-stack development. Liên hệ: _[email/LinkedIn/portfolio site của bạn]_.

## License

MIT License — xem file [`LICENSE`](LICENSE).
