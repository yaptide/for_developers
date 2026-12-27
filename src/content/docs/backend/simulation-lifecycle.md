---
title: Simulation Lifecycle
description: Job and task state machines for YAPTIDE simulations.
---

Every simulation goes through a defined state machine. This page documents the states, transitions, and the differences between direct (engine on Ray) and batch (Slurm) execution paths.

## Job States

```
UNKNOWN ─────> PENDING ─────> RUNNING ─────> MERGING_QUEUED ─────> MERGING_RUNNING ─────> COMPLETED
                  │              │                                                           │
                  │              │                                                           │
                  └──────────────┴───────────────────────────────────────────────────────> FAILED
                  │              │
                  └──────────────┴───────────────────────────────────────────────────────> CANCELED
```

| State | Description |
|---|---|
| `UNKNOWN` | Initial state, before any processing |
| `PENDING` | Job accepted, tasks being created |
| `RUNNING` | At least one task is actively simulating |
| `MERGING_QUEUED` | All tasks ended, the merge is submitted (direct: a Ray task; HPC: the collect job) |
| `MERGING_RUNNING` | Merge task is actively averaging results |
| `COMPLETED` | Results stored, job finished successfully |
| `FAILED` | One or more tasks failed, or the merge failed |
| `CANCELED` | User or system canceled the job |

These states are defined in `utils/enums.py` as the `EntityState` enum.

## Task States

Each job contains N tasks (one per parallel simulation run). Tasks have their own state:

| State | Description |
|---|---|
| `PENDING` | Task created, waiting for a worker |
| `RUNNING` | Simulator binary is executing |
| `COMPLETED` | Simulation finished, output available |
| `FAILED` | Simulator crashed or timed out |
| `CANCELED` | Task was cancelled with its simulation |

## Direct Execution (engine on Ray)

Direct simulations are run by the engine in the simulation worker container. Flask only writes to the database; the
database notifies the engine of what changed there when the change commits. See [Engine](/for_developers/backend/engine/) for the
engine itself.

### Submission

```python
POST /jobs/direct
  → Convert editor JSON → simulator input files
  → Create CelerySimulationModel (state: PENDING), N CeleryTaskModel rows (task_id 0…N-1, state: PENDING)
    and the InputModel, in one commit
  → Return { job_id }        # nothing is queued
Engine, on the PENDING event (at once):
  → Submit run_task × N to Ray (num_cpus=1 each; Ray runs as many at once as the worker has CPUs)
```

### Task Execution

Each `run_task` Ray task:

1. Receives the input files (put once into Ray's object store per simulation) and its task id
2. Writes the input files to a working directory of its own (`yaptide_task_<simulation>_<task>` under the
   temporary directory)
3. Spawns the simulator binary (`shieldhit`, `rfluka`) as a subprocess in its own process group
4. Starts a **monitoring thread** that reads the simulator's log for progress
5. Hands progress to the engine's `ProgressInbox` actor, which keeps the latest update of each task. The engine saves
   the waiting updates to the task rows once a second, and at once (at most twice a second) when a task changes its
   state; the job state follows the task states.
6. On completion, packs its result files into one zstd tar archive, puts it in the results bucket under
   `work/<simulation>/task_<task>.tar.zst`, removes its directory and returns its final state and logfiles

### Merge Step

When every task of a simulation has ended, the engine stores the logfiles of failed tasks and submits one
`merge_task` Ray task (state `MERGING_QUEUED`, then `MERGING_RUNNING`). The merge:

1. Fetches and unpacks the task archives, four at a time, checking that they hold only result files
2. Reads the result files one at a time and **averages** them (weighted by primaries per task)
3. Writes each merged page to the results bucket as a Zarr array as it goes (`PageWriter`)
4. Records the estimators and pages in the database and sets the job state to `COMPLETED`

Afterwards the engine removes the task archives. A task without result files is left out of the merge. If no task
has any, the merge fails, or the simulation was cancelled meanwhile, the job state is set to `FAILED` (or stays
`CANCELED`) and any pages the merge wrote are deleted. See
[Results Merging](/for_developers/backend/results-merging/).

### Cancellation

```python
DELETE /jobs/direct?job_id=<id>
  → Set job state to CANCELED (row-locked: a state reached meanwhile is not overwritten)
  → Set its PENDING and RUNNING tasks to CANCELED
Engine, on the CANCELED event (at once):
  → Cancel the simulation's Ray tasks; each task kills its simulator's process group
  → Remove the working directories and the task archives under work/<simulation>/
```

A simulation deleted from the database (`DELETED` event) is stopped the same way, then its result pages are removed
too; the delete is recorded in `"DeletedSimulation"` until they are. A sweep at start and after the engine reconnects to the database catches changes made while it was not listening.

### Task Time Limit

Simulation tasks have a **10-hour limit**, kept by the task itself: a simulator still running 10 hours after it
started is killed with its process group, and the task ends as `FAILED`, whatever state the database shows for it.
Time spent waiting in Ray's queue for a free core does not count.

### Engine Restart

The engine's tasks run in the same container as the engine. When the container restarts, the engine marks every
direct simulation still `RUNNING`, `MERGING_QUEUED` or `MERGING_RUNNING` as `FAILED` and deletes its task archives;
`PENDING` simulations are started by the first sweep.

## Batch Execution (Slurm via SSH)

### Submission

```python
POST /jobs/batch
  → Create BatchSimulationModel (state: PENDING)
  → Dispatch helper_worker.submit_job task
```

The `submit_job` task on the helper worker:

1. Connects to the HPC cluster via **SSH** (using Fabric and the user's PLGrid SSH certificate from `KeycloakUserModel`)
2. Creates a remote working directory
3. Uploads:
   - Compressed simulation input files
   - A **watcher script** (monitors each array task)
   - A **data-sender script** (POSTs results back to YAPTIDE)
4. Submits a **Slurm array job**:
   ```bash
   sbatch --array=0-N-1 run_simulation.sh
   ```
5. Submits a **collect job** (depends on the array job):
   ```bash
   sbatch --dependency=afterok:<array_id> collect_results.sh
   ```
6. Stores the array and collect Slurm job IDs in `BatchSimulationModel`

### Progress Monitoring

The **watcher script** on the cluster:
- Runs alongside each array task
- Monitors simulator output (logfiles, stdout)
- POSTs progress updates to the YAPTIDE backend:
  ```
  POST /tasks
  Authorization: Bearer <simulation_update_key>
  ```

### Status Polling

When the frontend polls `GET /jobs/batch?job_id=<id>`, the backend:
1. Returns cached task states from the database
2. Optionally queries `sacct` on the cluster via SSH to update Slurm job status

### Result Collection

The **collect job** on the cluster:
1. Runs after all array tasks complete
2. Gathers output files from each task directory
3. Averages/merges results
4. POSTs the final results to `POST /results`
5. The backend stores them as `EstimatorModel` → `PageModel`

### Cancellation

```python
DELETE /jobs/batch?job_id=<id>
  → SSH to cluster
  → scancel <array_id> <collect_id>
  → Set job state to CANCELED
```

## Worker Communication

The engine writes the state, progress and results of direct simulations to the database itself. HPC jobs use
**HTTP callbacks** to report back to Flask:

| Endpoint | Who Calls It | Purpose |
|---|---|---|
| `POST /tasks` | Cluster watcher | Update task progress (primaries, estimated time) |
| `POST /results` | Collect job | Store final results (pages with their values) |
| `POST /jobs` | Helper worker / cluster | Update job-level state |

These internal endpoints are authenticated with a **simulation update key** — a 7-day JWT generated at job submission and stored (hashed) in the `SimulationModel`.

## Polling Pattern

The frontend polls for job status using this pattern:

```
1. POST /jobs/direct → { job_id }
2. Loop:
   GET /jobs/direct?job_id=<id>
   → If RUNNING: show progress bars (primaries/estimated_time per task)
   → If COMPLETED: GET /results?job_id=<id> → render plots
   → If FAILED: show error
   → If CANCELED: show cancellation notice
   Wait 2–5 seconds, repeat
```

The polling interval increases as the simulation runs longer to reduce server load.
