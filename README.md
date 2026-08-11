# NetGuardian AI

Hệ thống phát hiện xâm nhập mạng (Network Intrusion Detection System - NIDS) sử dụng Machine Learning/Deep Learning, giám sát đồng thời mạng doanh nghiệp truyền thống và hệ sinh thái IoT, hiển thị cảnh báo theo thời gian thực trên dashboard web.

## Mục lục

- [Bài toán & động lực](#bài-toán--động-lực)
- [Kiến trúc hệ thống](#kiến-trúc-hệ-thống)
- [Tech stack](#tech-stack)
- [Dataset](#dataset)
- [Cấu trúc thư mục](#cấu-trúc-thư-mục)
- [Cài đặt & chạy dự án](#cài-đặt--chạy-dự-án)
- [Roadmap](#roadmap)
- [Đóng góp](#đóng-góp)

## Bài toán & động lực

Đa số doanh nghiệp vừa và nhỏ tại Việt Nam vẫn dựa vào firewall theo rule tĩnh (signature-based), không phát hiện được tấn công zero-day hay hành vi dò quét nội bộ. Đồng thời, ranh giới giữa mạng doanh nghiệp và mạng thiết bị IoT (camera, router, smart plug tại văn phòng/hộ gia đình) đang mờ dần — thiết bị IoT giá rẻ thường thiếu bản vá bảo mật, dễ bị biến thành botnet tấn công DDoS mà chủ sở hữu không hề hay biết.

**NetGuardian AI** học hành vi mạng bình thường (cả doanh nghiệp lẫn IoT/đời thường) và phát hiện bất thường theo thời gian thực dựa trên phân tích luồng NetFlow, không cần phụ thuộc vào rule tĩnh.

## Kiến trúc hệ thống

```
NetFlow Collector (router/switch)
        │
        ▼
Feature Ingestion API (Node.js/Express)
        │
        ▼
Mô hình AI (PyTorch Autoencoder + XGBoost/Random Forest)
        │
        ▼
Alert Engine (Express)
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

Chi tiết luồng xử lý:

1. **Thu thập dữ liệu**: đọc bản ghi NetFlow (từ router/switch thật hoặc replay dataset NF-UQ-NIDS-v2 theo timestamp để mô phỏng luồng thời gian thực).
2. **Trích xuất & chuẩn hoá đặc trưng**: xử lý 43 trường NetFlow chuẩn (port, giao thức, cờ TCP, byte/packet count theo hướng in/out...).
3. **Mô hình AI**:
   - Autoencoder (PyTorch) học pattern traffic bình thường, phát hiện bất thường qua reconstruction error.
   - XGBoost/Random Forest phân loại loại tấn công cụ thể (đa lớp).
4. **Alert Engine**: gán mức độ nghiêm trọng, khử trùng lặp cảnh báo, ghi log.
5. **Lưu trữ**: PostgreSQL cho dữ liệu có cấu trúc (cảnh báo, quy tắc, người dùng); MongoDB cho chuỗi thời gian/log thô tần suất cao.
6. **Thời gian thực**: WebSocket đẩy cảnh báo mới ngay khi phát sinh.
7. **Dashboard**: Next.js hiển thị bản đồ nhiệt, biểu đồ traffic, danh sách cảnh báo theo mức độ nghiêm trọng.

## Tech stack

| Thành phần | Công nghệ |
|---|---|
| Frontend | Next.js, React, Tailwind CSS |
| Backend | Node.js, Express |
| Cơ sở dữ liệu | PostgreSQL (dữ liệu có cấu trúc), MongoDB (chuỗi thời gian/log thô) |
| AI/ML | PyTorch (Autoencoder), XGBoost, Random Forest (scikit-learn) |
| Giao tiếp thời gian thực | WebSocket / Server-Sent Events |
| Triển khai mô hình | FastAPI hoặc Flask (model serving), hoặc TorchServe |

## Dataset

**NF-UQ-NIDS-v2** — dataset chuẩn hoá theo định dạng NetFlow v9, gộp 4 dataset gốc để bao phủ cả mạng doanh nghiệp lẫn mạng IoT/đời thường:

| Dataset con | Bối cảnh |
|---|---|
| UNSW-NB15 | Mạng tổng hợp/doanh nghiệp điển hình |
| CSE-CIC-IDS2018 | Mạng doanh nghiệp có mô phỏng hành vi người dùng thật |
| ToN-IoT | Môi trường IoT + edge computing + cloud |
| BoT-IoT | Mạng IoT bị tấn công bởi botnet |

- ~76 triệu bản ghi (khuyến nghị lấy mẫu phân tầng 500K-1M bản ghi cho đồ án)
- 43 đặc trưng NetFlow chuẩn hoá
- 20 loại tấn công (DoS, Exploits, Brute Force, Web Attack, Backdoor, Scanning, DDoS botnet, Ransomware...)
- Nguồn: [Kaggle - NF-UQ-NIDS-v2](https://www.kaggle.com/datasets/aryashah2k/nfuqnidsv2-network-intrusion-detection-dataset)
- Trích dẫn học thuật: Sarhan, M., Layeghy, S., Portmann, M. — *"Towards a Standard Feature Set for Network Intrusion Detection System Datasets"*, Mobile Networks and Applications, 2022.

## Cấu trúc thư mục

```
netguardian-ai/
├── frontend/                  # Next.js dashboard
│   ├── app/
│   ├── components/
│   └── lib/
├── backend/                   # Express API
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── services/
│   │   └── models/
│   └── package.json
├── ml/                        # Notebook & mô hình PyTorch/XGBoost
│   ├── notebooks/
│   ├── data/
│   ├── models/
│   └── train.py
├── model-server/               # API phục vụ dự đoán (FastAPI/Flask)
├── docs/
│   └── roadmap.md
└── README.md
```

## Cài đặt & chạy dự án

Dự án được phát triển và test trên **Windows 10** và **Windows 11**. Yêu cầu công cụ:

- [Node.js](https://nodejs.org/) (LTS, ≥18)
- [Python](https://www.python.org/downloads/) (≥3.10) — nhớ tick **"Add Python to PATH"** khi cài
- [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop/) (bật WSL2 backend — Docker Desktop sẽ tự hướng dẫn cài WSL2 nếu chưa có)
- [Git for Windows](https://git-scm.com/download/win)

Các lệnh dưới đây dùng cho **PowerShell** (Windows Terminal, VS Code terminal, hoặc PowerShell mặc định). Nếu dùng Command Prompt (cmd.exe), thay `Copy-Item` bằng `copy` và bỏ dấu `;` nối lệnh.

```powershell
# Clone repository
git clone <repo-url>
cd netguardian-ai

# Cài đặt backend
cd backend; npm install

# Cài đặt frontend
cd ..\frontend; npm install

# Tạo môi trường ảo Python cho ML (khuyến nghị để tránh xung đột package)
cd ..\ml
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

# Cấu hình biến môi trường
Copy-Item .env.example .env
# Mở file .env bằng notepad hoặc VS Code, điền thông tin PostgreSQL, MongoDB, model server URL

# Chạy database (Docker Compose — mở Docker Desktop trước)
docker compose up -d postgres mongodb

# Chạy backend
cd ..\backend; npm run dev

# Chạy frontend (mở terminal mới)
cd frontend; npm run dev
```

> **Lưu ý về PowerShell script execution policy:** nếu lệnh `.\venv\Scripts\Activate.ps1` báo lỗi "không thể chạy script" (running scripts is disabled), mở PowerShell với quyền Administrator và chạy một lần:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

> **Lưu ý về đường dẫn file:** khi viết code Node.js/Python đọc-ghi file (ví dụ log dataset, model checkpoint), luôn dùng `path.join()` (Node.js) hoặc `os.path.join()`/`pathlib.Path` (Python) thay vì nối chuỗi đường dẫn thủ công bằng `/`, để code chạy đúng trên cả Windows lẫn khi deploy lên Linux server sau này.

## Roadmap

Xem chi tiết kế hoạch triển khai theo tuần tại [`docs/roadmap.md`](docs/roadmap.md).

## Đóng góp

Đây là đồ án cá nhân/nhóm phục vụ mục đích học tập. Mọi góp ý, issue hoặc pull request đều được hoan nghênh.
