---
title: Backend Testing
description: Test structure, fixtures, and how to write tests for the YAPTIDE backend.
---

The backend uses **pytest** with SQLite databases, an in-process S3 mock and, for the engine and integration tests,
a **local Ray cluster** started by the tests themselves. No external services are required to run tests, except the
migration tests, which need PostgreSQL.

## Running Tests

```bash
cd yaptide
poetry run pytest
```

With verbose output:

```bash
poetry run pytest -v
```

Run a specific test file:

```bash
poetry run pytest tests/test_database.py
```

Run a specific test:

```bash
poetry run pytest tests/test_database.py::test_create_user -v
```

## Test Configuration

Test settings are defined in `pytest.ini`:

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
```

Key differences from production:
- **Database**: in-memory SQLite (no PostgreSQL required); the engine and integration tests use a SQLite file, which
  the Ray workers open too
- **Simulations**: run by the real engine on a local Ray cluster (`ray.init(num_cpus=2)`) instead of the worker
  container; the fake simulator in `tests/res/fake_shieldhit` (and `yaptide/fake/rfluka`) stands in for the real
  binaries where a test does not need them
- **Celery** (still used by Flask for HPC submits): `memory://` broker and `cache+memory://` backend from
  `pytest.ini` (no Redis required)
- **Results bucket**: an in-process S3 mock (moto) started for the test session, bucket `yaptide-results-test`; or a
  real S3 server, see [Results Bucket](#results-bucket)

## Fixtures

Fixtures are defined in `tests/conftest.py` and provide the test infrastructure.

### `results_bucket`

Session-wide and automatic: the backend needs a results bucket to start. Without `RESULTS_S3_ENDPOINT` set, it starts
moto's S3 server on a free local port and points `RESULTS_S3_*` at it; with it set, it uses that server. It creates
the bucket when missing, and every test starts with no result pages in it (`results_bucket_emptied`).

### `app`

Creates a Flask application configured for testing:

```python
@pytest.fixture
def app():
    # Creates app with SQLite in-memory DB
    # Applies all migrations
    # Returns the configured Flask app
```

### `client`

A Flask test client for making HTTP requests:

```python
@pytest.fixture
def client(app):
    return app.test_client()
```

### Sample Data Fixtures

Pre-built JSON payloads for simulation submission:

| Fixture | Description |
|---|---|
| `shieldhit_editor_payload` | SHIELD-HIT12A simulation from editor JSON |
| `shieldhit_files_payload` | SHIELD-HIT12A simulation from raw input files |
| `fluka_editor_payload` | FLUKA simulation from editor JSON |
| `fluka_files_payload` | FLUKA simulation from raw input files |

These fixtures load JSON from `tests/res/` resource files.

## Test Categories

### Unit Tests

| File | What it Tests |
|---|---|
| `test_main.py` | App creation, health check endpoint (`GET /`) |
| `test_database.py` | SQLAlchemy model CRUD (create, read, update, delete) |
| `test_keycloak_tokens.py` | Keycloak token validation and parsing |
| `test_encrypt_decrypt.py` | AES encryption/decryption for simulator binaries |
| `test_prepare_simulation.py` | Input conversion logic (editor JSON → simulator files) |
| `test_download_shieldhit.py` | SHIELD-HIT12A binary download from S3 |
| `test_download_fluka.py` | FLUKA binary download from S3 |
| `test_download_topas.py` | TOPAS binary download from S3 |
| `test_migrations.py` | Every migration up and down on PostgreSQL, data migrations, `prepare_database` |
| `test_engine_events.py` | The trigger's events for the engine and the listener, on PostgreSQL |
| `test_estimator_matching.py` | Estimators bound to the editor outputs by their result file (`POST /results`, `GET /results`) |
| `test_result_storage.py` | Result pages written to the bucket as Zarr, signed links in `GET /results`, replaced pages and deleted simulations removed |
| `test_result_format.py` | The Zarr page writer and reader without zstandard (gzip) and uncompressed |
| `test_result_pages_admin.py` | `db_manage` copy, clear and move of pages stored before the bucket (SQLite, or PostgreSQL with `TEST_DATABASE_URI`) |

### Engine Tests

`tests/test_engine.py` runs the engine against a local Ray cluster (module fixture `cluster`) and a SQLite file
shared with the Ray workers, which also write to the tests' results bucket. Simulations are stored through the Flask
test client as in production and the tests drive the engine's sweeps and events directly. They cover running and
storing a simulation, a simulation run by events alone, cancel and delete events, failing input, the task time limit,
recovery after a restart, FLUKA through the mock simulator, the storage cleanup and orphan sweep, the sweep after a
failed event, and the engine stopping when its listener dies. The fake simulator is a POSIX script, so these tests are skipped
on Windows.

Related unit tests: `test_job_status.py` (job state from task totals, direct and HPC), `test_final_states.py`
(final states are not overwritten, SQLite and PostgreSQL), `test_database_schema.py` (schema preparation at start),
`test_results_merger.py` (the merger, including the engine's merge from stored task archives and damaged archives).

### Integration Tests

Located in `tests/integration/`. The `direct_engine` fixture starts a local Ray cluster and runs the engine's sweep in
a background thread for the duration of a test, so `POST /jobs/direct` is picked up as in production:

| File | What it Tests |
|---|---|
| `test_run_simulation.py` | Full simulation lifecycle with SHIELD-HIT12A: submit → run on Ray → merge → retrieve results |
| `test_run_crashing_simulation.py` | A simulation whose simulator crashes ends `FAILED` |
| `test_list_simulations.py` | Listing a user's simulations |
| `test_delete_simulation.py` | Simulation and result cleanup |
| `test_users.py` | User registration, login, session management |
| `test_env_manipulation.py` | Environment variable handling |

The SHIELD-HIT12A tests need the binary: the `shieldhit_binary_installed` fixture downloads it into `bin/` (from S3
with the `S3_*` settings, otherwise the demo version) unless it is already there.

### Migration and Database Event Tests

`tests/test_migrations.py` and `tests/test_engine_events.py` need an **empty PostgreSQL database** given in
`TEST_DATABASE_URI`; without it the tests are skipped (SQLite cannot run all migrations and has no notifications).
The migration tests run every migration from an empty database to the latest revision, back down and up again, check
that the data migrations carry existing rows over, and that `prepare_database` creates a new database or upgrades a
migrated one. The event tests check which changes send events (only after commit), that `prepare_database` adds the
trigger to a database created from the models, and that the listener sweeps after (re)connecting, including after its
connection is killed. Each test leaves the database empty.

```bash
docker run -d --rm --name yaptide-test-pg -e POSTGRES_PASSWORD=pw -e POSTGRES_DB=migrations -p 55432:5432 postgres:16-alpine
TEST_DATABASE_URI=postgresql+psycopg://postgres:pw@localhost:55432/migrations poetry run pytest tests/test_migrations.py tests/test_engine_events.py
docker stop yaptide-test-pg
```

### Results Bucket

The storage tests run against moto by default. To run them, or the whole suite, against a real Garage, as deployed:

```bash
cd yaptide
AK=GK$(openssl rand -hex 12); SK=$(openssl rand -hex 32)
docker run -d --rm --name yaptide-test-garage -p 3900:3900 -v "$PWD/garage.toml:/etc/garage.toml:ro" \
  -e GARAGE_RPC_SECRET=$(openssl rand -hex 32) -e GARAGE_DEFAULT_ACCESS_KEY=$AK -e GARAGE_DEFAULT_SECRET_KEY=$SK \
  -e GARAGE_DEFAULT_BUCKET=yaptide-results-test dxflrs/garage:v2.6.0 /garage server --single-node --default-bucket
RESULTS_S3_ENDPOINT=http://127.0.0.1:3900 RESULTS_S3_ACCESS_KEY=$AK RESULTS_S3_SECRET_KEY=$SK poetry run pytest
docker stop yaptide-test-garage
```

## Writing New Tests

### Basic Pattern

```python
def test_health_check(client):
    """Test that the health check endpoint returns 200."""
    response = client.get("/")
    assert response.status_code == 200
```

### Authenticated Tests

Most endpoints require authentication. Use the login fixture:

```python
def test_submit_simulation(client):
    # Register and log in
    client.put("/auth/register", json={
        "username": "testuser",
        "password": "testpass"
    })
    client.post("/auth/login", json={
        "username": "testuser",
        "password": "testpass"
    })

    # Now authenticated via cookies
    response = client.post("/jobs/direct", json={
        "sim_data": { ... },
        "ntasks": 1,
        "sim_type": "shieldhit"
    })
    assert response.status_code == 202
```

### Database Tests

```python
def test_create_simulation(app):
    with app.app_context():
        from yaptide.persistence.models import SimulationModel, UserModel

        user = UserModel(username="test")
        db.session.add(user)
        db.session.commit()

        sim = SimulationModel(
            job_id="test-123",
            user_id=user.id,
            sim_type="shieldhit"
        )
        db.session.add(sim)
        db.session.commit()

        assert SimulationModel.query.count() == 1
```

## Pre-Commit Hooks

The project uses pre-commit for code quality:

```bash
poetry run pre-commit install
poetry run pre-commit run --all-files
```

Hooks include:
- **Ruff** — Python linting (and auto-fixes)
- `ruff-format` — Python code formatting
- Standard pre-commit hooks (trailing whitespace, end of file, etc.)
