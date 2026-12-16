# AS³ Platform — Autonomous Synthetic Space Scientist

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![React 18](https://img.shields.io/badge/React_18-61DAFB?style=flat-square&logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

Space mission telemetry monitoring and simulation workspace combining a FastAPI + PostgreSQL backend, Isolation Forest anomaly detection, CrewAI/LangChain agent workflows, and a React + Three.js orbital dashboard.

## Overview

AS³ ingests spacecraft telemetry streams, runs unsupervised anomaly detection (`scikit-learn` Isolation Forest), generates diagnostic hypotheses through a multi-agent workflow, and visualizes satellite trajectories in a React Three Fiber UI over WebSockets.

## Features

- **Telemetry & Anomaly Detection (`backend/`, `agents/`):** FastAPI REST + WebSocket backend (`/ws/{room}`) with JWT authentication, Isolation Forest anomaly scoring, and CrewAI + OpenAI hypothesis generation.
- **Retrieval Pipeline (`rag/`):** ChromaDB vector store and LangChain embeddings for mission context lookup.
- **3D Orbital Dashboard (`frontend/`):** React 18 + Vite + Tailwind CSS frontend using Three.js (`@react-three/fiber`, `@react-three/drei`) and Recharts.
- **Container & Cluster Configs:** Dockerfiles (`docker/`), Compose backend+Postgres setup (`docker-compose.yml`), and Kubernetes deployment manifest (`k8s/deployment.yaml`).

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend** | Python, FastAPI, SQLAlchemy, PostgreSQL, Pydantic, WebSockets |
| **ML & Agents** | Scikit-learn, CrewAI, LangGraph, LangChain, ChromaDB, OpenAI API |
| **Frontend** | React 18, Vite, Tailwind CSS, Three.js, Recharts |
| **Testing & Infra** | Pytest, Vitest, Docker, Kubernetes |

## Setup & Installation

```bash
git clone https://github.com/Raghunath2604/isro1.git
cd isro1
```

Copy `.env.example` to `.env` and populate `OPENAI_API_KEY`, `DATABASE_URL`, and `JWT_SECRET_KEY`.

### Backend + PostgreSQL (Docker Compose)

Note: `docker-compose.yml` starts the FastAPI backend (`:8000`) and PostgreSQL (`:5432`). Run the Vite frontend locally in a second terminal.

```bash
docker compose up --build -d
```

### Local Manual Setup

Run the backend from the **repository root** so `backend.*` module imports resolve cleanly:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
```

Start the frontend in another terminal:

```bash
cd frontend
npm install
npm run dev
```

- Swagger API docs: `http://localhost:8000/api/docs`
- Frontend dashboard: `http://localhost:3000` (Vite dev server configured in `frontend/vite.config.js` with `/api` proxy to `:8000`)

## Testing

```bash
# Backend unit tests
pytest backend/tests/ -v

# Frontend unit tests
cd frontend
npm test
```

## License

MIT — see [LICENSE](LICENSE).
