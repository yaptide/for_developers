---
title: Data Flow
description: End-to-end flow of a simulation through the YAPTIDE system.
---

This page traces the lifecycle of a simulation from geometry creation to result visualization, covering all three execution paths.

## High-Level Flow

```
User creates geometry  →  Editor JSON  →  Converter  →  Simulator input files
                                                               │
                           ┌───────────────────────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         Direct        Batch         Local
         (Ray engine)  (Slurm/SSH)   (Geant4 Wasm)
              │            │            │
              ▼            ▼            ▼
         Simulator runs on their respective platforms
              │            │            │
              └────────────┼────────────┘
                           │
                           ▼
                    Results stored/returned
                           │
                           ▼
                    UI renders plots (JSRoot)
```

## Step 1: Scene Construction

The user works in the **3D Editor** (Three.js viewport) to build a simulation scene:

1. **Add figures** — boxes, cylinders, spheres with position, rotation, and dimensions.
2. **Define zones** — boolean operations (union, intersection, subtraction) on figures. Each zone is assigned a material.
3. **Configure beam** — particle type, energy, position, direction, sigma, divergence.
4. **Set up detectors** — scoring geometries (cylindrical, mesh, zone-based, or global).
5. **Define outputs** — which quantities to score (dose, fluence, LET), with optional particle filters.
6. **Physics settings** — energy loss model, nuclear reactions, multiple scattering.

The editor continuously serializes this scene into the **editor JSON** format. This JSON is auto-saved to `localStorage`.

## Step 2: Format Conversion

Before a simulation can run, the editor JSON must be converted to the target simulator's native input format.

**Server-side** (Direct and Batch paths):
```python
from converter.api import get_parser_from_str, run_parser

parser = get_parser_from_str("shieldhit")  # or "fluka", "geant4", "topas"
files_dict = run_parser(parser, json_data, output_dir=Path("./out"))
# files_dict = {"beam.dat": "...", "mat.dat": "...", "geo.dat": "...", "detect.dat": "..."}
```

**Client-side** (input file preview and Geant4 Wasm path):
The same converter runs in the browser via **Pyodide** (Python compiled to WebAssembly). The Pyodide Web Worker calls `converter.api.run_parser` and returns the generated files to the UI thread via `comlink`.

## Step 3a: Direct Execution (engine on Ray)

Used for SHIELD-HIT12A and FLUKA when running on the backend server.

```
POST /jobs/direct
  body: { sim_data, ntasks, sim_type: "shieldhit" }
```

1. Flask stores a `CelerySimulationModel` row in state `PENDING`, its N `CeleryTaskModel` rows and the input in one
   commit, and returns. Nothing is queued: Flask does not talk to the simulation worker.
2. The commit sends a `PENDING` notification from Postgres to the **engine** in the simulation worker, which
   submits N `run_task` Ray tasks, one CPU each; Ray runs as many at once as the worker has CPUs
   ([Database Events](/for_developers/backend/engine/#database-events)).
3. Each task:
   - Writes input files to a working directory of its own
   - Spawns the simulator binary as a subprocess in its own process group
   - Monitors progress via a background thread reading the simulator's log
   - Reports progress to the engine's `ProgressInbox` actor; the engine writes it to the task rows (at most once a
     second, at once when a task changes state)
   - Packs its result files into one zstd tar archive and puts it in the results bucket under
     `work/<simulation>/task_<n>.tar.zst`
4. When all N tasks have ended, one **merge task** (`merge_task`) runs:
   - Fetches and unpacks the task archives (four at a time) and averages the result files one at a time
     ([Results Merging](/for_developers/backend/results-merging/))
   - Writes each merged page to the results bucket as a Zarr array as it goes, then records the estimators and
     pages in the database (`EstimatorModel` → `PageModel` → `PageObjectModel`) and marks the simulation
     `COMPLETED`. The results never travel through Flask.
   - The engine then removes the task archives under `work/<simulation>/`.
5. Job state transitions: `PENDING → RUNNING → MERGING_QUEUED → MERGING_RUNNING → COMPLETED`

**Cancel**: `DELETE /jobs/direct` only sets the state to `CANCELED`; the commit notifies the engine, which stops
the simulation's Ray tasks and their simulators. See [Engine](/for_developers/backend/engine/#cancel-and-delete).

**Delete**: `DELETE /user/simulations` removes the simulation's rows; the database records the delete in
`"DeletedSimulation"` and notifies the engine, which removes its objects in the results bucket, result pages included,
and then clears the record.

**Polling**: The UI polls `GET /jobs/direct?job_id=<id>` at intervals; the state and progress come from the task
rows the engine writes.

## Step 3b: Batch Execution (Slurm via SSH)

Used for SHIELD-HIT12A and FLUKA on HPC clusters (e.g., PLGrid).

```
POST /jobs/batch
  body: { sim_data, ntasks, sim_type: "shieldhit", batch_options: { cluster_name: "ares" } }
```

1. Flask creates a `BatchSimulationModel` row.
2. The **helper worker** picks up a `submit_job` Celery task and:
   - Connects to the cluster via SSH using the user's PLGrid certificate (stored in `KeycloakUserModel`)
   - Uploads input files as a compressed archive
   - Uploads watcher and data-sender scripts
   - Submits a **Slurm array job** (`sbatch`) + a collect job
3. The cluster's **watcher script** monitors each array task and POSTs progress back to the YAPTIDE backend.
4. When all array tasks finish, the **collect job** gathers results and POSTs them to `POST /results`, which stores
   them as for direct execution.

**Polling**: The UI polls `GET /jobs/batch?job_id=<id>`. The backend also checks cluster status via `sacct` over SSH.

## Step 3c: Local Execution (Geant4 Wasm)

Used for Geant4 simulations. Runs entirely in the browser — no backend required.

1. The Pyodide converter generates `geometry.gdml` and `run.mac`.
2. `Geant4LocalWorkerSimulationService` splits the total primary count across up to `MAX_LOCAL_GEANT4_WORKERS` (currently `3`) parallel **Geant4 Wasm Workers** and injects unique `/random/setSeeds` pairs into each worker's `run.mac` (`Geant4MacroHelpers.ts`).
3. Each worker executes its portion of the simulation in an isolated WebAssembly instance and reports task progress independently.
4. Once all workers finish, partial scorer output files are summed cell-by-cell (`mergeGeant4ResultFiles`) and parsed by `Geant4ResultsFileParser`.
5. Results are rendered directly — no server round-trip.

:::note
  This path works in **demo mode** (`REACT_APP_TARGET=demo`), making it possible to run Geant4 simulations without any backend or authentication.
:::

## Step 4: Result Visualization

Regardless of the execution path, results follow the same structure:

- **Estimators** — named result containers (e.g., `detector_dose`, `mesh_fluence`)
- **Pages** — individual scoring dimensions within an estimator (e.g., energy bins, spatial slices)

Each page is a Zarr v3 array in the results bucket: its values (float32) in one shard, and its axes, unit and
metadata as attributes of its `zarr.json`. The database keeps the page's `page_name`, `page_dimension` and where it is
stored (`PageObjectModel`).

`GET /results` answers with **signed links** to each page's objects, never with the values. The browser fetches them
from nginx (`/yaptide-results/`), which passes them to the bucket; result data does not go through Flask. See
[Result Storage](/for_developers/backend/result-storage/) and
[Results Loading](/for_developers/frontend/results-loading/).

The UI renders results using **JSRoot** (CERN ROOT's JavaScript library):
- 1D histograms (e.g., Bragg peak depth-dose curves)
- 2D color maps (e.g., spatial dose distributions)
- Interactive zoom, pan, and cursor readout
- CSV export

## Data Persistence

Simulation data is stored in PostgreSQL with gzip compression, except the result pages, which are kept in the S3
bucket.

| Data | Storage |
|---|---|
| Input files (JSON or raw) | `InputModel.compressed_data` |
| Estimator metadata | `EstimatorModel` (name, filename) |
| Result pages | Zarr arrays in the results bucket; `PageModel` + `PageObjectModel` (key, size, format) |
| Simulation logs | `LogfilesModel.compressed_data` |
| Job state and metadata | `SimulationModel` + `TaskModel` |

:::note
  The model names above refer to SQLAlchemy models defined in [`yaptide/persistence/models.py`](https://github.com/yaptide/yaptide/blob/master/yaptide/persistence/models.py).
:::
