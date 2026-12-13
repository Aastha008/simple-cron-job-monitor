# Simple Cron Job Monitor

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/downloads/)
[![Framework](https://img.shields.io/badge/FastAPI-0.100%2B-009688.svg)](https://fastapi.tiangolo.com/)
[![ORM](https://img.shields.io/badge/SQLAlchemy-2.0-red.svg)](https://www.sqlalchemy.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Code Style](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

A full-stack web application and monitoring service for tracking scheduled background tasks, cron jobs, and automated maintenance scripts. Simple Cron Job Monitor receives HTTP heartbeat pings from your jobs, logs execution durations and status payloads, evaluates schedule drift using standard cron syntax, and alerts on missing or failing executions via an interactive real-time dashboard.

---

## 🎯 Problem Statement & Target Audience

### Problem Statement
Scheduled background tasks, database backups, data pipelines, and maintenance scripts frequently fail silently due to environment changes, network timeouts, credential expirations, or unhandled exceptions. Standard system logging often keeps these errors isolated on remote instances, leaving system administrators unaware of catastrophic failures until downstream applications break.

### Target Audience
* **DevOps Engineers & SysAdmins**: Monitoring nightly backups, certificate renewals, and server cleanup scripts.
* **Data Engineers**: Tracking ETL pipelines, data sync jobs, and batch processing schedules.
* **Backend Developers**: Verifying background worker tasks, queue processors, and scheduled webhooks.

---

## ✨ Key Features

* **Flexible Heartbeat Ingestion API**: Accepts both HTTP `GET` and `POST` pings containing runtime duration, exit codes, diagnostic logs, and custom status payloads.
* **Interactive Web Dashboard**: Displays real-time health statuses (`UP`, `LATE`, `DOWN`, `FAILING`), historical execution timelines, and active grace-period countdowns.
* **Cron Schedule Evaluator**: Built-in engine supporting standard 5-part cron syntax to calculate next expected execution times and detect missed runs or unexpected delays.
* **RESTful Provisioning & Management API**: Full CRUD capabilities for monitors, API token management, execution log retrieval, and analytical metric aggregation.

---

## 🏗 Architecture & System Design

Simple Cron Job Monitor uses a modular architecture combining a fast asynchronous web tier with continuous schedule health evaluation.

```
                  +--------------------------------------------------+
                  |                 Cron Job Script                  |
                  |   (curl / requests / python script pinging URL)  |
                  +------------------------+-------------------------+
                                           | HTTP GET/POST Ping
                                           v
+----------------------------------------------------------------------------------+
| Fast API Engine (`src/main.py`)                                                  |
|                                                                                  |
|  +------------------------+   +------------------------+   +-------------------+ |
|  |    Ingestion Router    |   |     REST Management    |   |   Web UI Router   | |
|  |     (`src/api.py`)     |   |      (`src/api.py`)    |   |   (`src/ui.py`)   | |
|  +-----------+------------+   +-----------+------------+   +---------+---------+ |
|              |                            |                          |           |
|              +--------------------+-------+                          |           |
|                                   v                                  v           |
|  +-----------------------------------------------------+   +-------------------+ |
|  |             Schedule & Health Core Engine           |   |   Jinja2 HTML5    | |
|  |                    (`src/core.py`)                  |   |     Templates     | |
|  |     * Croniter parser     * Status Evaluator       |   +-------------------+ |
|  +--------------------------------+--------------------+                         |
|                                   |                                              |
|                                   v                                              |
|  +-----------------------------------------------------------------------------+ |
|  |                  SQLAlchemy 2.0 ORM (`src/models.py`)                      | |
|  +--------------------------------+--------------------------------------------+ |
+-----------------------------------|----------------------------------------------+
                                    v
            +------------------------------------------------+
            |      Database Engine (`src/database.py`)       |
            |                 SQLite File                    |
            +------------------------------------------------+
```

### Module Responsibilities

| Module | Core Purpose & Responsibilities |
| :--- | :--- |
| `src/database.py` | Engine configuration, declarative base setup, and thread-safe session factory for SQLite. |
| `src/models.py` | SQLAlchemy ORM models (Monitors, PingLogs, ApiTokens) and Pydantic v2 schemas for request validation. |
| `src/core.py` | Cron expression evaluation via `croniter`, state calculation (`UP`, `LATE`, `DOWN`, `FAILING`), and heartbeat ingestion. |
| `src/api.py` | Fast REST API routes for processing inbound pings, CRUD operations, token generation, and historical analytics. |
| `src/ui.py` | Jinja2 template rendering router serving the interactive dashboard and job monitoring views. |
| `src/main.py` | Application entrypoint, server startup, automatic schema initialization, and background health polling execution. |

---

## 🛠 Technology Stack

* **Language**: Python 3.11+
* **Web Framework**: FastAPI
* **Database / ORM**: SQLite + SQLAlchemy 2.0
* **Data Validation**: Pydantic v2
* **Cron Syntax Parsing**: `croniter`
* **Templating Engine**: Jinja2
* **Frontend**: HTML5, Modern CSS, Vanilla JavaScript
* **Testing Suite**: `pytest`, `httpx`

---

## ⚙️ Installation & Virtual Environment Setup

Follow these steps to set up the development environment on your local machine:

### Prerequisites
* Python 3.11 or higher
* Git

### Step-by-Step Setup

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/your-org/simple-cron-job-monitor.git
   cd simple-cron-job-monitor
   ```

2. **Create and Activate a Virtual Environment**:
   * Linux / macOS:
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```
   * Windows (PowerShell):
     ```powershell
     python -m venv venv
     .\venv\Scripts\Activate.ps1
     ```

3. **Install Dependencies**:
   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

---

## 🧪 Environment Variables Configuration

Create a `.env` file in the root directory. You can copy the provided `.env.example` file:

```bash
cp .env.example .env
```

### Configuration Options

| Variable | Default Value | Description |
| :--- | :--- | :--- |
| `APP_ENV` | `development` | Operational mode (`development`, `production`, `testing`) |
| `DATABASE_URL` | `sqlite:///./cron_monitor.db` | SQLAlchemy connection string |
| `HOST` | `127.0.0.1` | Network interface to bind the server |
| `PORT` | `8000` | Port number to run Uvicorn |
| `DEFAULT_GRACE_PERIOD_MINUTES` | `15` | Default grace period allowed before marking late tasks as `DOWN` |
| `LOG_LEVEL` | `INFO` | Logging verbosity (`DEBUG`, `INFO`, `WARNING`, `ERROR`) |
| `SECRET_KEY` | `change-this-in-production` | Secret key for signing internal tokens and session data |

---

## 🚀 Usage

### 1. Running the Application Server

Start the application with Uvicorn:

```bash
python -m src.main
```

Alternatively, launch using Uvicorn directly with auto-reload:

```bash
uvicorn src.main:app --reload --host 127.0.0.1 --port 8000
```

Once running:
* **Interactive Dashboard**: Access `http://127.0.0.1:8000/` in your browser.
* **API Documentation (Swagger UI)**: Access `http://127.0.0.1:8000/docs`.

---

### 2. Ping Ingestion Examples

You can ping your monitors from shell scripts, cron jobs, or code using simple HTTP calls.

#### Sending a Basic HTTP GET Ping
```bash
curl -X GET "http://127.0.0.1:8000/api/v1/ping/a1b2c3d4-monitor-uuid"
```

#### Sending an HTTP POST Ping with Execution Metrics
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/ping/a1b2c3d4-monitor-uuid" \
  -H "Content-Type: application/json" \
  -d '{
    "duration": 4.25,
    "exit_code": 0,
    "output": "Backup completed successfully. 1.2GB written."
  }'
```

#### Reporting a Failed Job Run
```bash
curl -X POST "http://127.0.0.1:8000/api/v1/ping/a1b2c3d4-monitor-uuid/fail" \
  -H "Content-Type: application/json" \
  -d '{
    "duration": 1.10,
    "exit_code": 1,
    "output": "Error: Connection timed out to remote database."
  }'
```

---

### 3. Key REST API Endpoints

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/v1/monitors` | Create a new cron job monitor. |
| `GET` | `/api/v1/monitors` | List all active monitors with calculated status metrics. |
| `GET` | `/api/v1/monitors/{id}` | Retrieve details and execution stats for a monitor. |
| `PUT` | `/api/v1/monitors/{id}` | Update schedule expression, name, or grace period. |
| `DELETE` | `/api/v1/monitors/{id}` | Delete a monitor and purge associated execution history. |
| `GET/POST`| `/api/v1/ping/{uuid}` | Record a successful execution ping for a monitor. |
| `POST` | `/api/v1/ping/{uuid}/fail` | Record a failed execution payload for a monitor. |
| `GET` | `/api/v1/monitors/{id}/logs` | Fetch paginated heartbeat history logs for a monitor. |

---

## 🧪 Automated Testing Instructions

The project uses `pytest` and `httpx` for unit and integration testing.

### Run All Tests

```bash
pytest
```

### Run Tests with Verbose Output & Print Statements

```bash
pytest -vv -s
```

### Run Specific Test Suites

* **Run Core Logic & Schedule Tests**:
  ```bash
  pytest tests/test_core.py
  ```

* **Run API Route Tests**:
  ```bash
  pytest tests/test_api.py
  ```

### Test Coverage Report

Generate an HTML code coverage report:

```bash
pip install pytest-cov
pytest --cov=src --cov-report=html
```

---

## 📂 Project Structure

```
simple-cron-job-monitor/
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md
├── src/
│   ├── __init__.py
│   ├── api.py          # FastAPI REST endpoints & HTTP ping ingestion routes
│   ├── core.py         # Croniter schedule evaluator & health state calculator
│   ├── database.py     # SQLAlchemy engine setup & DB session management
│   ├── main.py         # App factory, Uvicorn server launcher & background task scheduler
│   ├── models.py       # ORM SQL Models & Pydantic request/response schemas
│   └── ui.py           # Dashboard routes & Jinja2 view renderers
└── tests/
    ├── __init__.py
    ├── test_api.py     # End-to-end testing for REST endpoints & ping handlers
    └── test_core.py    # Unit tests for schedule parsing & state transitions
```

---

## 🗺 Roadmap & Future Enhancements

- [ ] **Alert Integration Webhooks**: Native support for Slack, Discord, Microsoft Teams, and PagerDuty notifications when a monitor status shifts to `DOWN` or `FAILING`.
- [ ] **Multi-Tenancy & User Auth**: Role-based access control (RBAC), team workspaces, and OAuth2 integration.
- [ ] **PostgreSQL & MySQL Support**: Migration support for external databases using Alembic migrations.
- [ ] **Email Alerts**: SMTP/SendGrid integration for instant notification digests on missed execution windows.
- [ ] **Custom Health Rules**: Support for SLA thresholds based on execution duration ceilings.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.