---
title: Backend Overview
description: Architecture and structure of the YAPTIDE Flask backend.
---

The backend is a **Flask** API server that handles authentication, simulation job submission, and result retrieval.
Direct simulations are run by an **engine on Ray** in the simulation worker container; **Celery** remains for HPC
submissions. **PostgreSQL** holds the data, an S3 bucket (Garage) the result pages.

## Tech Stack

| Component | Technology |
|---|---|
| Web framework | Flask + Flask-RESTful |
| Direct simulations | Engine on a single-node Ray cluster (`ray`) |
| Task queue (HPC submits) | Celery (Redis broker) |
| Result storage | S3 (Garage) via boto3, pages as Zarr arrays |
| Database | PostgreSQL via SQLAlchemy + Flask-SQLAlchemy |
| Migrations | Flask-Migrate (Alembic) |
| Auth | JWT (PyJWT), Keycloak OIDC |
| Reverse proxy | Nginx (TLS) |
| Packaging | Poetry |

## Directory Structure

```
yaptide/
├── yaptide/
│   ├── application.py          # Flask app factory
│   ├── routes/
│   │   ├── main_routes.py      # Route registration
│   │   ├── auth_routes.py      # Native auth (register/login/refresh)
│   │   ├── keycloak_routes.py  # Keycloak SSO auth
│   │   ├── direct_routes.py    # Direct jobs: store PENDING, cancel
│   │   ├── batch_routes.py     # HPC jobs
│   │   ├── common_sim_routes.py # Job status, results, inputs, logfiles
│   │   ├── task_routes.py      # Task updates (HPC watchers)
│   │   ├── estimator_routes.py # Estimators and pages
│   │   ├── user_routes.py      # User simulation management
│   │   └── utils/              # @requires_auth, tokens, state helpers
│   ├── engine/
│   │   ├── engine.py           # The engine: database events and sweeps, Ray tasks, progress, recovery
│   │   ├── simulation.py       # run_task body, task archives, merge_and_store, PageWriter
│   │   ├── pymc.py             # Simulator commands and subprocess handling
│   │   └── progress/           # FLUKA progress monitor
│   ├── persistence/
│   │   ├── models.py           # SQLAlchemy models
│   │   ├── db_methods.py       # Database access layer (row-locked state updates)
│   │   └── result_storage.py   # Results bucket: pages, work/ task archives
│   ├── batch/
│   │   ├── batch_methods.py    # SSH connection + Slurm job management (helper worker tasks)
│   │   ├── results_merger.py   # Streaming merge of task result files
│   │   └── result_format.py    # Page → Zarr files
│   ├── utils/
│   │   ├── helper_worker.py    # Celery app of the helper worker (HPC)
│   │   ├── enums.py            # PlatformType, EntityState, InputType
│   │   └── sim_utils.py        # Simulation preparation utilities
│   └── admin/
│       ├── db_manage.py        # CLI: user management
│       └── simulators.py       # CLI: simulator binary management
├── migrations/
│   └── versions/               # Alembic migration scripts
├── tests/
│   ├── conftest.py             # Fixtures (Flask app, test client, results bucket)
│   ├── test_engine.py          # The engine on a local Ray cluster
│   ├── integration/            # Full-stack tests through the engine
│   └── ...                     # Unit tests
├── run_simulation_worker.sh    # Starts Ray, then the engine
├── pyproject.toml
├── pytest.ini
└── docker-compose.yml
```

## Core Concepts

### Flask App Factory

The app is created via `yaptide.application` using the Flask factory pattern. It initializes:
- SQLAlchemy database connection
- Flask-Migrate for schema migrations
- Flask-RESTful for REST endpoint routing
- CORS (when `FLASK_USE_CORS=true`)
- JWT secret key for token signing

### Route Registration

All routes are registered in `routes/main_routes.py`. Each route is a Flask-RESTful `Resource` class with `get()`, `post()`, `put()`, `delete()` methods.

### Simulation Worker and Helper Worker

| Container | Runs | Responsibility |
|---|---|---|
| **simulation_worker** | A single-node Ray cluster and the engine (`yaptide/engine/engine.py`) | Start pending direct simulations, run their tasks, save progress, merge results and store the pages, stop cancelled ones |
| **helper_worker** | Celery worker, queue `helper` | Submit batch jobs to HPC over SSH |

The engine reads and writes the database directly (the same `FLASK_SQLALCHEMY_DATABASE_URI` as Flask) and writes the
pages to the results bucket itself; it does not call Flask. HPC jobs still report back over HTTP (`POST /tasks`,
`POST /results`). See [Engine](/for_developers/backend/engine/).

### Data Compression

All large data (input files, simulation results, logs) is **gzip-compressed** before storage in PostgreSQL. The `compress()` and `decompress()` helpers handle this transparently.

## Key Environment Variables

| Variable | Description |
|---|---|
| `FLASK_SQLALCHEMY_DATABASE_URI` | PostgreSQL connection string |
| `CELERY_BROKER_URL` | Redis broker URL (Flask and helper worker, HPC submits) |
| `CELERY_RESULT_BACKEND` | Redis result backend URL (Flask and helper worker) |
| `BACKEND_INTERNAL_URL` | Flask URL for the helper worker's callbacks |
| `RESULTS_S3_ENDPOINT`, `RESULTS_S3_BUCKET`, `RESULTS_S3_ACCESS_KEY`, `RESULTS_S3_SECRET_KEY` | Results bucket (Flask and simulation worker) |
| `RAY_NUM_CPUS` | Tasks the simulation worker runs at once; empty means `MAX_CORES` |
| `RAY_AUTH_MODE`, `RAY_AUTH_TOKEN` | Ray runs with token auth; a token in `.env` is used, otherwise one is generated |
| `BACKEND_EXTERNAL_URL` | Public-facing URL |
| `FLASK_USE_CORS` | Enable CORS for local dev |
| `KEYCLOAK_BASE_URL` | Keycloak server URL |
| `KEYCLOAK_REALM` | Keycloak realm |
| `CERT_AUTH_URL` | PLGrid SSH cert service URL |
| `MAX_CORES` | CPU limit of the simulation worker container (and default number of parallel tasks) |
| `LOG_LEVEL_ROOT` | Logging verbosity |

## Related Pages

- [API Endpoints](/for_developers/backend/api-endpoints/) — walkthrough of all REST routes
- [Database](/for_developers/backend/database/) — data model and migrations
- [Simulation Lifecycle](/for_developers/backend/simulation-lifecycle/) — job state machine
- [Engine](/for_developers/backend/engine/) — how direct simulations run
- [Docker Deployment](/for_developers/backend/docker-deployment/) — containerized setup
