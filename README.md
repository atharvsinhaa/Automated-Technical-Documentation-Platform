<p align="center"><img src=".github/banner.svg" width="100%" alt="Automated Technical Documentation Platform: point it at a repository, get HLD, LLD and commented code back" /></p>

![Python](https://img.shields.io/badge/Python-3.11%2B-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![Angular](https://img.shields.io/badge/Angular-21-red)
![tree-sitter](https://img.shields.io/badge/tree--sitter-AST-yellow)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLM-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)
![License](https://img.shields.io/badge/License-Apache%202.0-green)

# Automated Technical Documentation Platform

> Point it at a code repository and get back a **High Level Design (HLD)**, a **Low Level Design (LLD)**, **architecture diagrams** and **commented source code**, generated from static analysis and an optional local LLM.

Built during my SDE internship at Bharti Airtel (Networks Core). Enterprise repositories often lack up-to-date design documentation, which makes onboarding and maintenance slow. This platform automates that documentation workflow.

---

## Features

- **Three input modes:** upload a zipped folder, import a public GitHub repository, or paste source code.
- **Multi-language static analysis** with tree-sitter: Python, Java, JavaScript, TypeScript, Go, Rust, C and C++, plus SQL extraction.
- **Repository intelligence:** framework, entry-point, HTTP endpoint, database-schema and architecture-pattern detection.
- **Knowledge graph** of modules, classes, functions, endpoints and data stores. It runs in memory, with Cypher export for Neo4j.
- **Semantic IR:** a language-neutral intermediate representation that the document generators consume.
- **Generated outputs:**
  - HLD (`HLD.docx` / `HLD.md`): executive summary, architecture, services, data flow, deployment
  - LLD (`LLD.docx` / `LLD.md`): module map, class and interface inventory, API endpoints, ERD, sequence flows
  - Mermaid diagrams (`.mmd`, rendered to SVG/PNG when Mermaid CLI is installed)
  - Source code with inline documentation comments (downloadable as a zip)
- **Optional local LLM (Ollama)** writes the narrative sections. Without it, the pipeline runs in deterministic mode, so no source code ever leaves the machine.
- **Angular dashboard** with dark/light theme and job progress, plus an audit-log page backed by MongoDB (optional).

---

## Architecture

```mermaid
flowchart LR
    UI[Angular UI] -->|REST /api| API[FastAPI<br/>api.py]
    API -->|background job| P[pipeline.py]
    P --> RI[Repository Intelligence]
    P --> AST[tree-sitter AST Engine]
    AST --> DEP[Dependency Extractor]
    DEP --> KG[Knowledge Graph]
    KG --> IR[Semantic IR]
    RI --> IR
    IR --> HLD[HLD Generator]
    IR --> LLD[LLD Generator]
    IR --> DIA[Mermaid Diagram Generator]
    AST --> CMT[Comment Engine]
    LLM[(Ollama LLM<br/>optional)] -.-> HLD
    LLM -.-> CMT
    HLD & LLD & DIA --> DOCX[DOCX / Markdown export]
    API --> DB[(MongoDB<br/>audit log, optional)]
```

```
.
├── ai-doc-system/              # Python backend
│   ├── api.py                  # FastAPI app (job queue, downloads, audit endpoints)
│   ├── pipeline.py             # End-to-end CLI pipeline
│   ├── db.py                   # MongoDB client (audit log)
│   ├── backend/
│   │   ├── ast_engine/                 # tree-sitter parsing, language registry
│   │   ├── universal_ast/              # language-neutral AST normalisers
│   │   ├── dependency_extractor/       # imports, calls, inheritance
│   │   ├── knowledge_graph/            # graph builder, Neo4j/Cypher export
│   │   ├── repository_intelligence/    # frameworks, endpoints, DB schema, patterns
│   │   ├── semantic_ir/ semantic_bridge/
│   │   ├── architecture_intelligence/  # domain, capability & service modelling
│   │   ├── object_model_extractor/     # LLD object model
│   │   ├── document_generator/         # HLD & LLD writers
│   │   ├── diagram_generator/          # Mermaid diagrams
│   │   ├── comment_engine/             # inline code comments
│   │   ├── llm_orchestrator/ context_builder/
│   │   └── docx_service/               # Word export
│   ├── tests/                  # pytest suite
│   └── requirements.txt
├── frontend-angular-ui/        # Angular 21 dashboard (served by nginx in Docker)
└── docker-compose.yml
```

---

## Quick start (Docker, recommended)

Requires Docker Desktop (Compose v2.24 or later).

```bash
git clone https://github.com/atharvsinhaa/Automated-Technical-Documentation-Platform.git
cd Automated-Technical-Documentation-Platform
docker compose up --build
```

| Service | URL |
|---|---|
| Web UI | http://localhost:4200 |
| API + Swagger docs | http://localhost:8000/docs |

The first start downloads the LLM (`llama3`, about 4.7 GB) through the `ollama-pull` helper container. To use a smaller model: `OLLAMA_MODEL=qwen2.5:3b docker compose up --build`.

---

## Run locally (without Docker)

### Prerequisites

| Tool | Version | Needed for |
|---|---|---|
| Python | 3.11 or newer | backend (required) |
| Node.js | 20.19+ or 22.12+ | Angular UI (required) |
| Git | any | GitHub import |
| [Ollama](https://ollama.com) | latest | LLM narratives (optional) |
| MongoDB | 6+ | audit-log page (optional) |
| Mermaid CLI (`npm i -g @mermaid-js/mermaid-cli`) | latest | rendered diagram images (optional) |

### 1. Backend

```bash
cd ai-doc-system
python3 -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env                                     # adjust if needed
uvicorn api:app --reload --port 8000
```

Optional: `ollama pull llama3` and keep `ollama serve` running. Without Ollama, jobs still finish in deterministic mode and show a warning.

### 2. Frontend

```bash
cd frontend-angular-ui
npm ci
npm start            # http://localhost:4200 (talks to http://localhost:8000)
```

### 3. Command line (no UI)

```bash
cd ai-doc-system
python pipeline.py /path/to/repo --output ./outputs/my-repo            # deterministic
python pipeline.py /path/to/repo --output ./outputs/my-repo --llm llama3 # with Ollama
```

---

## Configuration

Set in `ai-doc-system/.env` (see `.env.example`):

| Variable | Default | Purpose |
|---|---|---|
| `PORT` | `8000` | API port |
| `CORS_ORIGINS` | `http://localhost:4200` | Allowed UI origins (comma-separated) |
| `OLLAMA_HOST` | `http://localhost:11434` | Ollama server |
| `OLLAMA_MODEL` | `llama3` | Model used when the LLM is enabled |
| `OUTPUT_DIR` | `./outputs` | Where generated documents are written |
| `MONGO_URI` / `MONGO_DB_NAME` | `mongodb://localhost:27017` / `docai` | Audit-log database |

---

## REST API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/jobs` | Start a job: `{"source_type": "github" \| "code" \| "folder", "value": "...", "use_llm": false}` |
| POST | `/api/jobs/upload-folder` | Start a job from an uploaded `.zip` |
| GET | `/api/jobs/{job_id}` | Job status (`queued` → `running` → `done` / `failed`) |
| GET | `/api/jobs/{job_id}/download/hld` · `/lld` | Download the HLD / LLD document |
| GET | `/api/jobs/{job_id}/download/commented-code` | Download the commented code (zip) |
| GET | `/api/audit/logs` · `/api/audit/metrics` | Audit trail and job statistics |
| GET | `/health` | Liveness probe |

```bash
curl -X POST localhost:8000/api/jobs -H 'Content-Type: application/json' \
  -d '{"source_type":"github","value":"https://github.com/pallets/flask"}'
```

---

## Tests

```bash
cd ai-doc-system && pytest              # backend test suite (tests/)
cd frontend-angular-ui && npx ng test --watch=false
```

GitHub Actions runs both suites, plus a production build of the UI and an end-to-end pipeline smoke test, on every push. The `test_*.py` files directly inside `ai-doc-system/` are exploratory development scripts and are not part of the automated suite.

---

## Roadmap

Multi-repository analysis · Confluence/Jira export · architecture version diffing · CI/CD integration · multi-LLM support · authentication.

## License

Apache License 2.0. See [LICENSE](LICENSE).

## Author

**Atharv Sinha**, B.Tech Computer Science (AI & ML), VIT Bhopal University
