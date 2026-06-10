# DataFlow Pro 📊

**DataFlow Pro** is an internal data analyst platform that empowers analysts to upload, clean, visualize, and export CSV datasets — all through an intuitive browser-based interface. It combines a React + TypeScript frontend with a Python FastAPI backend and PostgreSQL database to deliver a full-cycle data workflow automation experience. 

use link to access aplication : https://uwzyghlmtftlm.kimi.page/

---

## ✨ Key Features

### 1. 🧹 Smart Cleansing Wizard
Upload a CSV and run an automated anomaly scan that detects:
- **Null / missing values** — with fill strategies (mean, median, mode, or drop)
- **Duplicate rows** — one-click deduplication
- **Type mismatches** — e.g., text in numeric columns
- **Statistical outliers** — via Z-score detection

Every cleansing action creates a **version snapshot**, enabling full undo/rollback at any point.

### 2. 📈 One-Click Auto-Dashboard
After cleaning, click **"Generate Dashboard"** to receive 3–5 automatically chosen charts based on your data's column types:
- Line charts for time-series columns
- Bar charts for numeric comparisons
- Pie charts for low-cardinality categories
- Scatter plots for correlations

Charts are rendered interactively using **Recharts** and **Chart.js**.

### 3. 🔍 Natural Language Search
Type plain English questions like _"Show top 10 sales in 2024"_ and the system translates them to SQL and returns results as a chart or table — powered by a rule-based NLP pipeline with fuzzy column name matching.

### 4. 📄 Executive PDF Export
Generate professional PDF reports with selected charts and summaries using async background processing (Celery + WeasyPrint). Reports include customizable headers, logos, and three template styles: Executive Summary, Detailed Analysis, and Minimal.

### 5. 🗂️ Version History & Rollback
Every dataset change is stored as an immutable snapshot. Browse a full version timeline and roll back to any previous state instantly.

### 6. 👥 Projects & Collaboration
Organize datasets into shared **project workspaces** with role-based access control (owner / editor / viewer).

---

## 🏗️ Architecture Overview

```
┌──────────────────────────────────┐
│  React SPA (TypeScript + Vite)   │   ← Frontend
│  shadcn/ui · Recharts · jsPDF    │
└──────────────┬───────────────────┘
               │ HTTP/REST (JSON + multipart)
┌──────────────▼───────────────────┐
│  Python FastAPI                  │   ← Backend API
│  JWT Auth · Celery · Pandas      │
└──────────────┬───────────────────┘
               │ SQLAlchemy (asyncpg)
┌──────────────▼───────────────────┐
│  PostgreSQL 15+                  │   ← Database
│  10 tables · JSONB · Full-text   │
└──────────────────────────────────┘
               +
┌──────────────────────────────────┐
│  File Storage (S3 / MinIO)       │   ← CSV & Report files
│  Redis (Celery broker + cache)   │
└──────────────────────────────────┘
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, TypeScript, Vite, Tailwind CSS, shadcn/ui |
| **Charts** | Recharts, Chart.js (react-chartjs-2) |
| **Data Grid** | TanStack Table |
| **CSV Parsing** | PapaParse (client-side), Pandas (server-side) |
| **PDF Export** | jsPDF (client), WeasyPrint / ReportLab (server) |
| **Backend** | Python FastAPI, SQLAlchemy 2.0 (async), asyncpg |
| **Data Processing** | Pandas 2.0+, NumPy, SciPy |
| **Task Queue** | Celery + Redis |
| **Database** | PostgreSQL 15+ |
| **File Storage** | AWS S3 / MinIO |
| **Auth** | JWT (OAuth2 password flow), bcrypt |
| **Testing** | pytest (backend), Jest + Playwright (frontend) |

---

## 📁 Project Structure

```
├── app/                        # React frontend
│   ├── src/
│   │   ├── sections/           # Page sections (one per feature)
│   │   │   ├── DataUpload.tsx
│   │   │   ├── CleansingWizard.tsx
│   │   │   ├── AutoDashboard.tsx
│   │   │   ├── NLSearchPanel.tsx
│   │   │   ├── ExportPanel.tsx
│   │   │   ├── DataExplorer.tsx
│   │   │   ├── VersionHistory.tsx
│   │   │   └── Sidebar.tsx
│   │   ├── components/ui/      # shadcn/ui component library (40+ components)
│   │   ├── hooks/              # useDataStore, use-mobile
│   │   ├── lib/                # dataProcessor.ts, utils.ts
│   │   ├── types/              # TypeScript type definitions
│   │   └── App.tsx
│   ├── package.json
│   └── vite.config.ts
│
└── documents/                  # Architecture & planning docs
    ├── 01_database_schema.sql      # PostgreSQL schema (10 tables)
    ├── 02_system_architecture.md   # Full architecture + data flow diagrams
    ├── 03_backend_api.py           # FastAPI backend implementation
    └── 04_development_roadmap.md   # 16-week phased development plan
```

---

## 🗄️ Database Schema

The PostgreSQL schema includes **10 tables**:

| Table | Purpose |
|---|---|
| `users` | Analyst accounts with RBAC (analyst / admin / viewer) |
| `projects` | Workspace containers per analyst or team |
| `project_collaborators` | Many-to-many project membership with roles |
| `datasets` | Uploaded CSV file metadata + current version pointer |
| `dataset_versions` | Immutable snapshots for every cleansing action |
| `anomaly_reports` | Scan results: null counts, duplicates, outliers |
| `saved_queries` | Natural language query history per dataset |
| `chart_configurations` | Auto-generated and custom chart settings |
| `export_jobs` | Async PDF/CSV export job tracking |
| `activity_log` | Full audit trail for all data mutations |

---

## 🚀 Getting Started

### Prerequisites
- Node.js 20+
- Python 3.11+
- PostgreSQL 15+
- Redis
- (Optional) MinIO for local S3-compatible storage

### Frontend

```bash
cd app
npm install
npm run dev
```

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt

# Set environment variables
cp .env.example .env

# Run database migrations
psql -U postgres -f documents/01_database_schema.sql

# Start FastAPI
uvicorn main:app --reload

# Start Celery worker (separate terminal)
celery -A tasks worker --loglevel=info
```

---

## 📋 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/auth/login` | User authentication |
| POST | `/auth/register` | User registration |
| GET/POST | `/projects` | List / create projects |
| POST | `/datasets/upload` | Upload CSV file |
| POST | `/datasets/{id}/scan` | Run anomaly detection |
| POST | `/datasets/{id}/cleanse` | Apply a cleansing action |
| POST | `/datasets/{id}/rollback` | Rollback to version N |
| GET | `/datasets/{id}/versions` | Version history |
| GET | `/datasets/{id}/charts` | Auto-generated chart configs |
| POST | `/query/natural` | Natural language → SQL |
| POST | `/export/pdf` | Trigger async PDF export |
| GET | `/export/{id}/status` | Check export job progress |
| GET | `/export/{id}/download` | Download exported file |

---

## 🗓️ Development Roadmap

The project follows an **8-phase, 16-week plan**:

| Phase | Weeks | Focus |
|---|---|---|
| 1 | 1–3 | Foundation: auth, file upload, CSV parsing |
| 2 | 4–5 | Smart Cleansing Wizard + version history |
| 3 | 6–7 | Auto-Dashboard + chart interactions |
| 4 | 8–9 | Natural Language Search |
| 5 | 10–11 | PDF Export + Excel export |
| 6 | 12–13 | Projects & Collaboration |
| 7 | 14–15 | Performance, caching, security audit |
| 8 | 16 | Production deployment + launch |

---

## 🔒 Security

- JWT token-based authentication (OAuth2 password flow)
- Bcrypt password hashing
- Row-Level Security (RLS) in PostgreSQL for multi-tenancy
- AES-256 encryption at rest for uploaded files
- Input sanitization on all natural language queries
- Rate limiting via SlowAPI
- HTTPS/TLS 1.3 for all API communication

---

## 📈 Future Roadmap (v1.1–v2.0)

- **v1.1** — Scheduled data refreshes, API connectors (Salesforce, HubSpot)
- **v1.2** — Advanced chart types: heatmap, boxplot, funnel, annotations
- **v1.3** — LLM-powered NL queries (GPT-4 / Claude API integration)
- **v2.0** — Real-time collaboration via WebSocket, live dashboard sharing
- **v2.1** — ML-based anomaly detection, time-series forecasting (Prophet/ARIMA)

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License. See `LICENSE` for details.
