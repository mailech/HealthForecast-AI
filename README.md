# 🏥 HealthForecast AI — Hospital Readmission Prediction & Patient Risk Intelligence System

[![React](https://img.shields.io/badge/Frontend-React_18-06b6d4?style=for-the-badge&logo=react)](https://reactjs.org/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI-10b981?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![scikit-learn](https://img.shields.io/badge/ML-RandomForest_Scikit--Learn-f59e0b?style=for-the-badge&logo=scikit-learn)](https://scikit-learn.org/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind_CSS-3b82f6?style=for-the-badge&logo=tailwindcss)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-purple.svg?style=for-the-badge)](LICENSE)

An enterprise-grade, clinical AI analytics platform designed to predict 30-day hospital readmissions, identify high-risk inpatient cohorts, automate LACE index scoring, and provide actionable post-discharge care interventions.

---

## 📌 Executive Summary & Clinical Problem Statement

Hospital readmission within 30 days of discharge represents a major clinical challenge and financial burden ($26B+ annual penalties under the CMS Hospital Readmissions Reduction Program). **HealthForecast AI** bridges clinical data and machine learning to flag vulnerable patients before discharge, empowering care managers with personalized risk mitigation strategies.

---

## ✨ Key Features

- 🧠 **Machine Learning Risk Engine**: Trained on the **Diabetes 130-US Hospitals (Kaggle/UCI)** clinical dataset features (`time_in_hospital`, `num_lab_procedures`, `num_procedures`, `num_medications`, `number_outpatient`, `number_emergency`, `number_inpatient`, `number_diagnoses`) using `RandomForestClassifier` serialized as `.joblib` artifacts.
- 📊 **Executive Intelligence Dashboard**: Real-time readmission KPI cards, high-risk priority alerts stream, and interactive Recharts visualizations.
- 🩺 **Patient Management Hub**: Filter cohorts by department or risk level, perform multi-attribute searches, inspect clinical event timelines, and register new patients.
- ⚡ **AI Risk Predictor Tool**: Interactive clinical calculator returning instant readmission probability (0–100%), animated SVG risk gauge, SHAP-style feature importance breakdown, and recommended interventions.
- 💊 **Treatment Intelligence**: Recovery trajectory graphs comparing AI-guided navigation against standard protocol care.
- 📄 **Clinical Audit & PDF Export Center**: Generate departmental audits, inspect built-in PDF document previews, and trigger CSV exports.
- 🛡️ **Role-Based Authentication & Access Control**: Secure JWT authentication supporting Doctor, Hospital Administrator, and System Administrator personas with specialized, dynamic UI rendering.
- ⚙️ **System Administration Portal**: Dedicated admin infrastructure control panel featuring live database telemetry, user/role management, system audit logs, and AI model metadata inspection.
- 🔍 **Global Patient Search & Clinical Notifications**: Interactive navigation bar providing real-time multi-attribute patient lookup and dynamic system alerts.

---

## 🛠️ Technology Stack

| Layer | Technologies Used |
| :--- | :--- |
| **Frontend** | React 18, Vite, Tailwind CSS, Recharts, Lucide Icons, React Router v6, Axios |
| **Backend** | Python 3.10+, FastAPI, SQLAlchemy, Pydantic v2, Python-Jose (JWT), Passlib |
| **Machine Learning** | Scikit-learn (RandomForest), Pandas, NumPy, Joblib |
| **Database** | PostgreSQL (Dockerized) with SQLAlchemy ORM |
| **Containerization** | Docker, Docker Compose |

---

## 📁 Repository Structure

```
HealthForecastAI/
├── backend/
│   ├── app/
│   │   ├── api/          # Routers for Auth, Patients, Predict, Dashboard, Analytics, Reports, Admin
│   │   ├── auth/         # JWT verification, RBAC & password hashing
│   │   ├── database/     # SQLAlchemy engine & PostgreSQL/SQLite config
│   │   ├── models/       # Database ORM tables
│   │   ├── schemas/      # Pydantic request/response models
│   │   ├── services/     # Risk Scoring Service, Audit Service & rule engine
│   │   ├── ml/           # Serialized model loader (.joblib) & metadata.json
│   │   └── main.py       # FastAPI app entrypoint
│   └── requirements.txt
├── ml/
│   └── train_model.py    # Model training, evaluation & joblib artifact exporter
├── frontend/
│   ├── src/
│   │   ├── components/   # Navbar, Sidebar, Footer, RiskGauge, KPICard, Modal, Toast
│   │   ├── context/      # AuthContext & PatientContext
│   │   ├── pages/        # Landing, Login, Dashboard, Patients, PatientDetail, Predict, Treatment, Analytics, Reports, SystemAdmin, Profile, 404
│   │   ├── services/     # Axios API client with offline fallback mock engine
│   │   ├── App.jsx
│   │   ├── index.css     # Glassmorphism utilities & Tailwind directives
│   │   └── main.jsx
│   ├── package.json
│   ├── vite.config.js
│   └── tailwind.config.js
├── docker/
│   ├── Dockerfile.backend
│   └── Dockerfile.frontend
├── docker-compose.yml
├── .gitignore
├── LICENSE
└── README.md
```

---

## 🚀 Quickstart & Installation

### Option 1: Standalone Frontend Execution (Easiest Demo)

The React frontend includes a built-in offline mock engine so you can run and test the complete UI without starting the backend:

```bash
cd frontend
npm install
npm run dev
```
Open [http://localhost:3000](http://localhost:3000) in your browser.

---

### Option 2: Full-Stack Execution (Backend + Frontend + ML Model)

#### 1. Train the ML Model Artifacts
```bash
# From project root
python -m venv venv
# On Windows:
venv\Scripts\activate
# On Linux/macOS:
source venv/bin/activate

pip install -r backend/requirements.txt
python ml/train_model.py
```

#### 2. Start the FastAPI Backend Server
```bash
cd backend
uvicorn app.main:app --reload --port 8000
```
- Interactive API Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

#### 3. Start the React Frontend Application
```bash
cd ../frontend
npm install
npm run dev
```

---

### Option 3: Docker Compose Deployment

```bash
docker compose up --build
```
- Frontend: [http://localhost](http://localhost)
- Backend API Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 📡 API Reference Summary

| Method | Endpoint | Description | Access |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/v1/auth/login` | Authenticate user & obtain JWT | Public |
| `POST` | `/api/v1/auth/register` | Register new user | Public |
| `GET` | `/api/v1/dashboard` | Retrieve Executive Dashboard metrics & alerts | Authenticated |
| `GET` | `/api/v1/patients` | Query patient cohort list with filters | Authenticated |
| `POST` | `/api/v1/patients` | Register new inpatient & compute initial risk | Authenticated (Doctor) |
| `POST` | `/api/v1/predict` | Execute ML readmission risk score model | Authenticated |
| `GET` | `/api/v1/analytics` | Fetch hospital departmental readmission analytics | Authenticated |
| `GET` | `/api/v1/reports` | List generated clinical audit reports | Authenticated |
| `GET` | `/api/v1/admin/system-status` | Inspect database connection & ML model metadata | System Administrator |
| `GET` / `POST` | `/api/v1/admin/users` | List or create platform users & roles | System Administrator |
| `PUT` | `/api/v1/admin/users/{user_id}` | Update user name, email, role, or hospital | System Administrator |
| `GET` | `/api/v1/admin/logs` | View system audit trail logs | System Administrator |

---

## 📄 License

This project is open-source and released under the [MIT License](LICENSE).
