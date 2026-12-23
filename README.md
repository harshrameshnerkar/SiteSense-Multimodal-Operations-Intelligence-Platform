# SiteSense — Multimodal Operations Intelligence Platform

[![CI Evaluation Gate](https://github.com/harshrameshnerkar/SiteSense-Multimodal-Operations-Intelligence-Platform/actions/workflows/ci_eval_regression_gate.yml/badge.svg)](https://github.com/harshrameshnerkar/SiteSense-Multimodal-Operations-Intelligence-Platform/actions/workflows/ci_eval_regression_gate.yml)
![Python 3.12](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.110%2B-009688?logo=fastapi&logoColor=white)
![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

**SiteSense** is an end-to-end multimodal operations, safety, and compliance intelligence platform built for warehouses, construction zones, logistics depots, and industrial facilities. It unifies **Computer Vision (YOLOv11 + ONNX detection, ResNet-50 obstacle classification, ByteTrack/IoU tracking, Shapely spatial zones)**, **OCR & document intelligence**, **Hybrid RRF + `pgvector` RAG**, **an audited ReAct AI Agent with TOON dual memory**, **5-role RBAC FastAPI services**, and a **React 19 + TypeScript** operational console inside one full-stack repository.

---

## Key Capabilities

- **Multimodal Ingestion & Quality Gates:** Single-request multi-format upload (images, multi-minute videos, PDFs, DOCX, Excel/CSV) with Laplacian blur, exposure, and SHA-256 deduplication gates, EXIF orientation normalization, PII face/text redaction, Celery/Redis async workers, and tracked fallback execution.
- **Computer Vision & Spatial Compliance:** Dual YOLO detectors (`best_2.pt`, `best_3.pt`, and CPU-optimized `best_2.onnx`) across 16 workplace safety classes, ResNet-50 obstacle classification, ByteTrack/IoU multi-object tracking, Shapely polygon/tripwire zone evaluation, and PaddleOCR/RapidOCR entity extraction.
- **Hybrid RAG & Multi-Provider LLM Failover:** Tenant-scoped policy chunking (384-d `all-MiniLM-L6-v2` embeddings stored in PostgreSQL `pgvector`), BM25 + dense Reciprocal Rank Fusion (`k = 60`), Cross-Encoder reranking, calibrated refusal gates, and automatic failover/compaction across Groq, Gemini, and Ollama.
- **Audited Agentic Layer & TOON Memory:** Bounded ReAct `SiteSenseAgent` with 6-mode routing, 11 typed tools (`get_inspections`, `query_database`, `search_policies`, `analyse_media`, `generate_report`, approval-gated `raise_ticket`, etc.), prompt-injection sanitization, dual short/long-term conversational memory (`chat_sessions.summary` & `chat_analysis`), and token/latency/cost observability.
- **Multi-Tenant RBAC Console & Automated Reporting:** Role-tailored interfaces for `super_admin`, `admin`, `manager`, `field`, and `reviewer` personas—featuring live SSE streaming chat, expandable policy citation drawers, interactive canvas zone editor, Human Review Queue, and automated inspection, per-detection, and period (`1d`–`90d`) PDF/XLSX/JSON exports.

---

## Architecture Overview

```text
+-----------------------------------------------------------------------------------+
|                     React 19 + TypeScript + Tailwind CSS v4 SPA                   |
|   Dashboards | Upload | Zone Editor | Review Queue | Intelligence Chat | Reports  |
+-----------------------------------------+-----------------------------------------+
                                          | REST + SSE (/api/v1/*)
                                          v
+-----------------------------------------------------------------------------------+
|                         FastAPI Backend API (:8000)                               |
|  Auth/RBAC (JWT) | Middleware Tracing (X-Trace-ID) | Rate Limits | Audit Events   |
+--------+--------------------+----------------------+---------------------+--------+
         |                    |                      |                     |
         v                    v                      v                     v
+----------------+   +------------------+   +-----------------+   +-----------------+
| Vision / Worker|   |   GenAI / RAG    |   |  Agentic Core   |   |  Observability  |
| - YOLO + ONNX  |   | - Chunking/Embed |   | - Tool Registry |   | - E2E Traces    |
| - ResNet-50    |   | - Hybrid Search  |   | - Query Router  |   | - Cost & p50/p95|
| - ByteTrack    |   | - Cross-Encoder  |   | - Guardrails    |   | - Drift Monitor |
| - Shapely Zones|   | - Grounded VQA   |   | - Approval Gate |   | - Golden Evals  |
| - OCR Pipeline |   | - PDF/XLSX Export|   | - TOON Memory   |   | - Rotating Logs |
+--------+-------+   +--------+---------+   +--------+--------+   +--------+--------+
         |                    |                      |                     |
         +--------------------+----------------------+---------------------+
                                          |
        +---------------------------------+---------------------------------+
        v                                 v                                 v
+-------------------+         +-----------------------+         +-------------------+
| PostgreSQL 16 +   |         |    Redis 7 Broker     |         |   MinIO S3 Store  |
| pgvector (DB+Vec) |         |  Celery & RateLimits  |         |  (Local Fallback) |
+-------------------+         +-----------------------+         +-------------------+
```

---

## Verified Evaluation & Benchmarks

All regression checks run automatically via [GitHub Actions](.github/workflows/ci_eval_regression_gate.yml) on every push and pull request:

| Component | Dataset / Scope | Measured Result | Source |
| :--- | :--- | :--- | :--- |
| **Object Detection (YOLOv11)** | 48 golden images, 16 classes (`best_3.pt`) | `72.2%` mAP@50 (`0.776` P / `0.804` R) | [ci_eval_report.json](reports/evals/ci_eval_report.json) |
| **ONNX Runtime CPU Inference** | 50 test images (`640x640`, opset 17) | `9.48 FPS` (`96.53 ms` p50, `1.11x` speedup) | [onnx_benchmark_report.md](reports/onnx_benchmark_report.md) |
| **Agent Query Router** | 13 multi-route & injection cases | `100.0%` (`13/13` matched) | [ci_eval_report.json](reports/evals/ci_eval_report.json) |
| **Structured Doc Extraction** | 32 documents × 12 typed fields | `100.0%` per-field & auto-approval | [ci_eval_report.json](reports/evals/ci_eval_report.json) |
| **Golden Sets & Harness Tests** | 48 imgs, 6 videos, 15 retrieval, 13 agent | `22/22` pytest checks passing | [test_evaluation_harness.py](backend/tests/test_evaluation_harness.py) |

---

## Repository Structure

| Path | Purpose |
| :--- | :--- |
| `backend/` | FastAPI application, SQLAlchemy models, Alembic migrations, RBAC, and async Celery workers ([backend/README.md](backend/README.md)) |
| `frontend/` | React 19 + TypeScript + Vite operational dashboard, canvas zone editor, SSE chat, and Vitest suite |
| `agentic/` | Central typed tool registry, ReAct loop, query router, guardrails, and TOON dual memory |
| `genai/` | Policy PDF/DOCX ingestion, hybrid dense + BM25 search, Cross-Encoder reranking, extraction, and versioned prompts |
| `src/` | Core computer vision tracker, Shapely spatial zone engine, OCR pipeline, and heatmap/report helpers |
| `evals/` | Golden datasets, offline/online CI regression gate, and per-suite evaluation runners |
| `docs/` | Architecture, configuration, PII policy, long-video acceptance, and operations runbook |
| `reports/` | Committed CI eval reports, ONNX benchmark metrics, and YOLO training/validation summaries |

---

## Quick Start

### Option A: Docker Compose (Full Stack)

```bash
git clone https://github.com/harshrameshnerkar/SiteSense-Multimodal-Operations-Intelligence-Platform.git
cd SiteSense-AI
docker compose up -d --build
```

- **Frontend UI:** http://localhost:5173
- **Swagger / OpenAPI Docs:** http://localhost:8000/docs
- **Health Check:** http://localhost:8000/api/v1/health
- **MinIO Console:** http://localhost:9001

> **GPU Note:** The `worker` service in [docker-compose.yml](docker-compose.yml) declares an NVIDIA GPU reservation for PyTorch/YOLO inference. On CPU-only hosts without NVIDIA Container Toolkit, remove or comment out `deploy.resources.reservations.devices` in `docker-compose.yml`.

### Option B: Local Python + Node Setup

```bash
git clone https://github.com/harshrameshnerkar/SiteSense-Multimodal-Operations-Intelligence-Platform.git
cd SiteSense-AI

python -m venv .venv
# Linux / macOS:
source .venv/bin/activate
# Windows PowerShell:
# .\.venv\Scripts\Activate.ps1

pip install -r backend/requirements.txt

cd frontend && npm ci && cd ..
```

1. Copy `backend/.env.example` to `backend/.env` and set `DATABASE_URL`, `SECRET_KEY`, and your preferred LLM key (`GROQ_API_KEY`, `GEMINI_API_KEY`, or `OLLAMA_BASE_URL`). Never commit `.env` files.
2. Seed demo sites, RBAC accounts, policies, rules, and completed inspections (optional):
   ```bash
   python backend/scripts/seed_demo.py
   ```
3. Launch the backend and frontend:
   ```bash
   python start.py
   ```

---

## Testing & Evaluation

```bash
# Backend & API suite
pytest backend/tests -q

# Vision & spatial zone suite
pytest tests -q

# Frontend tests & production build
cd frontend && npm run test:run && npm run build && cd ..

# Automated evaluation & CI regression gate
python evals/run_evals.py --offline --gate --tolerance 3.0 --baseline evals/baseline_metrics.json
```

---

## Documentation

- [docs/architecture.md](docs/architecture.md) — Core pipeline & spatial zone geometry specification
- [docs/configuration.md](docs/configuration.md) — Environment variables, model paths & thresholds
- [docs/pii_policy.md](docs/pii_policy.md) — Face/document redaction & retention controls
- [docs/runbook.md](docs/runbook.md) — Failure modes, diagnostics & recovery procedures
- [docs/testing_report.md](docs/testing_report.md) — End-to-end verification & acceptance criteria
- [Report.tex](Report.tex) — Comprehensive architecture & technical engineering report (LaTeX)
- [setup_guidelines.tex](setup_guidelines.tex) — Clean-clone deployment, environment & operations runbook (LaTeX)
- [LICENSE](LICENSE) — MIT License
