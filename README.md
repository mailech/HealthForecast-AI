<div align="center">

<img src="docs/images/hero-banner.svg" alt="HealthForecast AI — Infosys Internship Capstone" width="100%" />

<br/><br/>

![Three.js](https://img.shields.io/badge/Three.js-0F172A?style=for-the-badge&logo=threedotjs&logoColor=white)
![React](https://img.shields.io/badge/React%20%2B%20Vite-0F172A?style=for-the-badge&logo=react&logoColor=38BDF8)
![FastAPI](https://img.shields.io/badge/FastAPI-0F172A?style=for-the-badge&logo=fastapi&logoColor=2DD4BF)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-0F172A?style=for-the-badge&logo=scikitlearn&logoColor=F59E0B)
![Docker](https://img.shields.io/badge/Docker%20Compose-0F172A?style=for-the-badge&logo=docker&logoColor=38BDF8)

**Predict 30-day hospital readmissions, visualize patient & ward risk in interactive 3D, and explain every AI decision across 4 healthcare roles.**

</div>

---

## Why This Project Exists

Unplanned 30-day hospital readmissions — especially for diabetes and cardiorenal conditions — harm patient outcomes and trigger costly regulatory penalties. **HealthForecast AI** combines a multi-model **Scikit-learn** prediction engine with **four interactive Three.js 3D digital twins** and strict **JWT Role-Based Access Control (RBAC)** so doctors, hospital administrators, researchers, and system admins each see the intelligence they need.

> **Disclaimer:** Built as an Infosys Internship capstone using de-identified / synthetic demo records and demo credentials for educational and portfolio purposes — not intended for real clinical diagnosis or treatment.

---

## System Architecture

<img src="docs/images/architecture.svg" alt="HealthForecast AI System Architecture and Docker Compose Topology" width="100%" />

- **Frontend (`frontend/`)** — React + Vite + Tailwind CSS + Three.js WebGL 3D visualizations + Web Audio API telemetry feedback. Production builds use a multi-stage Docker image served by Nginx, proxying `/api` requests to the backend over `healthforecast-net`.
- **Backend (`backend/`)** — FastAPI + Uvicorn (`:8001`) with SQLite persistence (`healthforecast.db`), JWT authentication and RBAC enforcement (`auth.py`), relational schemas (`models.py`, `database.py`), REST endpoints (`main.py`), and ML inference/retraining (`ml_engine.py`).
- **Verification (`test_system.py`)** — Automated checks covering health endpoints, JWT RBAC login across all 4 roles, simulation bounds, HIPAA de-identification, and model benchmarks.

---

## Interactive 3D Workspaces (4 Roles)

<img src="docs/images/3d-workspaces.svg" alt="Four Role-Based Interactive Three.js 3D Workspaces" width="100%" />

| Role | View & 3D Engine | What You Can Do |
| :--- | :--- | :--- |
| **Doctor / Physician** | `DoctorView.jsx` + `PatientBodyTwin3D.jsx` | Rotate the 3D holographic body twin 360°, click glowing organ nodes (*Heart, Pancreas, Kidneys, Lungs, Brain*) to inspect biomarkers, adjust **"What-If"** clinical sliders (*Stay Duration, Prior Emergencies, HbA1c*), and print a discharge mitigation plan. |
| **Hospital Administrator** | `AdminView.jsx` + `HospitalWard3D.jsx` | Monitor an isometric **16-bed 3D smart ward** with color-coded risk halos (*Green / Amber / Red*), click any bed for patient context, and track 30-day readmission KPIs and avoided penalty metrics. |
| **Healthcare Researcher** | `ResearcherView.jsx` + `CohortConstellation3D.jsx` | Explore **400+ de-identified encounters** plotted in 3D space (*X: Length of Stay, Y: Lab Complexity, Z: Prior Emergencies*), filter high-risk or rapid-recovery clusters, compare treatment protocols, and export CSV/JSON datasets. |
| **System Administrator** | `SysAdminView.jsx` + `NeuralNetwork3D.jsx` | Inspect the animated **3D neural decision matrix**, compare model benchmarks (*Accuracy, Precision, Recall, F1, ROC-AUC*), trigger 1-click retraining, switch active models, and review RBAC users & immutable audit logs. |

Also included: **`LoginPage.jsx`** (animated 3D DNA double-helix login portal with 1-click demo role selectors) and **`MilestonesView.jsx`** (Week 1–8 Infosys Internship tracker).

---

## Explainable ML Pipeline

<img src="docs/images/ml-pipeline.svg" alt="HealthForecast AI Explainable ML Pipeline" width="100%" />

- **Schema:** Based on the **Diabetes 130-US Hospitals (1999–2008)** clinical encounter schema.
- **Models:** **Random Forest**, **Gradient Boosting**, and **Calibrated Logistic Regression**.
- **Explainability:** Breaks down positive and negative risk contributors (*SHAP-style drivers*: prior emergency frequency, HbA1c severity, polypharmacy, length of stay, and cardiorenal comorbidities) instead of outputting a black-box score.
- **Metrics:** Evaluated on Accuracy (~65–72%), Precision, Recall, F1-Score, and ROC-AUC (~0.81).

---

## Infosys Internship Milestones (Weeks 1–8)

| Milestone | Timeline | Deliverables |
| :--- | :--- | :--- |
| **Milestone 1** | Weeks 1–2 | Project architecture, SQLite schema, Diabetes 130-US dataset modeling, 4-role JWT RBAC |
| **Milestone 2** | Weeks 3–4 | Readmission ML models, `PatientBodyTwin3D`, "What-If" simulator, discharge mitigation report |
| **Milestone 3** | Weeks 5–6 | `HospitalWard3D` (16 beds), `CohortConstellation3D`, treatment effectiveness analytics |
| **Milestone 4** | Weeks 7–8 | `test_system.py` verification, multi-container Docker Compose, 1-click Windows launchers, documentation |

---

## Quick Start

### Option 1 — Docker Compose (Recommended)
```bash
docker compose up --build
```
- **Frontend UI:** `http://localhost:5173` *(also served on `http://localhost:80`)*
- **Backend API & Swagger Docs:** `http://localhost:8001/docs`

### Option 2 — 1-Click Launch (Windows)
Double-click `run_all.bat` in the project root (starts backend on `:8001` and frontend on `:5173`).

### Option 3 — Manual Terminals

**Terminal 1 — Backend (`:8001`):**
```bash
cd backend
pip install -r requirements.txt
python -m uvicorn main:app --host 127.0.0.1 --port 8001 --reload
```

**Terminal 2 — Frontend (`:5173`):**
```bash
cd frontend
npm install
npm run dev
```

---

## Demo Login Credentials

Use the **1-click demo role selector** on the login page or enter:

| Role | Email | Password |
| :--- | :--- | :--- |
| **Doctor / Physician** | `doctor@healthforecast.ai` | `doctor123` |
| **Hospital Administrator** | `admin@healthforecast.ai` | `admin123` |
| **Healthcare Researcher** | `researcher@healthforecast.ai` | `research123` |
| **System Administrator** | `sysadmin@healthforecast.ai` | `sysadmin123` |

---

## Project Structure

```text
HealthForecast-AI/
├── backend/
│   ├── main.py                # FastAPI REST endpoints
│   ├── auth.py                # JWT auth & 4-role RBAC guards
│   ├── ml_engine.py           # RF / GB / LogReg training, inference & risk drivers
│   ├── models.py              # Relational SQLite models
│   ├── database.py            # DB session & seeding
│   ├── requirements.txt
│   └── Dockerfile
├── frontend/
│   ├── src/components/
│   │   ├── three/             # PatientBodyTwin3D, HospitalWard3D, CohortConstellation3D, NeuralNetwork3D
│   │   └── views/             # LoginPage, DoctorView, AdminView, ResearcherView, SysAdminView, MilestonesView
│   └── Dockerfile             # Multi-stage Node 20 -> Nginx build
├── docs/images/               # Custom SVG banner, architecture, 3D workspace & ML pipeline diagrams
├── docker-compose.yml         # Multi-container bridge network orchestration
├── test_system.py             # End-to-end automated verification script
└── run_all.bat                # 1-click Windows launcher
```
