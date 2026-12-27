---
title: Engine
description: How the engine in the simulation worker runs direct simulations on Ray.
---

Direct simulations are run by the **engine**: one long-lived Python process in the `yaptide_simulation_worker`
container, next to a single-node **Ray** cluster. Flask only stores a simulation in the database; the engine starts
it, runs its tasks on Ray, saves their progress, merges their results, writes the result pages to the results bucket
and stops it when it is cancelled. Flask and the engine never call each other: the database is the only thing they
share, together with the bucket. The database tells the engine what changed through Postgres notifications.

| Code | Role |
|---|---|
| `yaptide/engine/engine.py` | The engine: its loop, the Ray tasks and actors, recovery |
| `yaptide/engine/simulation.py` | What a task and the merge run: the simulator, the task archive, `merge_and_store`, `PageWriter` |
| `yaptide/engine/pymc.py`, `yaptide/engine/progress/` | Simulator commands, the subprocess and its process group, progress monitors |
| `yaptide/persistence/models.py` | The trigger sending the engine its events (`NOTIFY_ENGINE_FUNCTION`, `NOTIFY_ENGINE_TRIGGER`) |
| `yaptide/persistence/database.py` | `listen_to`: listens on a channel, connecting again whenever the connection is lost |
| `yaptide/routes/direct_routes.py` | `POST /jobs/direct` stores the simulation `PENDING`, `DELETE` sets it `CANCELED` |
| `run_simulation_worker.sh` | Starts Ray, then the engine |

```
Flask ── POST /jobs/direct ──▶ PostgreSQL ◀── sweeps, progress, states, estimators ─────────┐
                                  │ NOTIFY yaptide_engine: PENDING, CANCELED, DELETED       │
simulation_worker container       ▼                                                         │
┌─────────────────────────────────┴─────────────────────────────────────────────────────────┴─┐
│ listener (thread, own connection) ──▶ queue ◀── events: task/merge finished, state changed  │
│                                         │                                                   │
│ Engine (main process) ◀─────────────────┘                                                   │
│   │ submits                      ▲                                                          │
│   ▼                              │                                                          │
│ Ray: run_task × N (1 CPU each) ──┴── progress ──▶ ProgressInbox (actor)                     │
│   │                                                                                         │
│   │ result archive                                                                          │
│   ▼                                                                                         │
│ bucket: work/<sim>/task_<n>.tar.zst ──▶ merge_task (0 CPU) ──▶ bucket: pages (Zarr)         │
│                                                                                             │
│ StorageCleaner (actor): removes work/ objects and pages of deleted simulations              │
└─────────────────────────────────────────────────────────────────────────────────────────────┘
```

## The Loop

The engine handles one thing at a time from a single queue. Two sources put events into it:

- **Postgres**, through the [listener](#database-events): a direct simulation stored or set `PENDING`, a direct
  simulation set `CANCELED`, and a simulation of any platform deleted.
- **Ray**: a task or merge finished, a task reported a new state, the `StorageCleaner` ended a removal.

| When | Step | What it does |
|---|---|---|
| `PENDING` event | **Start** | Starts the simulation if it is still `PENDING` and not already running |
| `CANCELED` event | **Stop** | Stops the simulation's tasks or merge ([Cancel and Delete](#cancel-and-delete)) |
| `DELETED` event | **Stop and remove** | The same, then has the `StorageCleaner` remove the objects of every simulation in `"DeletedSimulation"`, result pages included |
| removal ended (`REMOVED`) | **Forget** | Clears the simulation's row in `"DeletedSimulation"`; after a failed removal, or one where the cleaner kept the objects because the id may come again, the row stays and the removal is tried again |
| task or merge finished | **Collect** | Takes the finished task results, starts the merge, finishes the simulation |
| at start, after the listener (re)connects, after a failed step | **Sweep** | Stops simulations cancelled or deleted in the database, starts `PENDING` ones, takes finished task results, removes the objects of the simulations in `"DeletedSimulation"` |
| 1 s (while something runs) | **Save progress** | Writes the task updates waiting in the `ProgressInbox` to the task rows in one bulk update; updates a failed save could not write go back to the inbox |
| on a new task state | **Save progress** | The same at once (at most twice a second), so e.g. `RUNNING` shows without waiting |
| 1 h | **Orphan sweep** | Has the `StorageCleaner` remove `work/` objects of simulations no longer in the database, and tries again the removals of `"DeletedSimulation"` that failed |

A failing step is logged and followed by one sweep before the next event, which catches what the step missed. While the database is out of reach the engine waits for it,
however long, with growing pauses (1 s, doubling up to 30 s); the tasks keep running on Ray meanwhile, and what
finished is taken once the database is back. When the engine keeps failing for a minute for another reason, it exits;
the container then stops and Docker restarts it (`restart: unless-stopped`), which brings the engine back through
[recovery](#recovery-on-start).

## A Simulation's Path

1. **Start.** The `PENDING` event (or a sweep) brings the simulation to the engine. The engine puts its input files into Ray's object store once
   and submits one `run_task` per task row (`num_cpus=1`, no retries). Ray runs as many at once as the cluster has
   CPUs (`RAY_NUM_CPUS`, by default `MAX_CORES`); the rest wait in Ray's queue.
2. **Tasks.** A task runs the simulator in `yaptide_task_<simulation>_<task>` under the temporary directory, in a
   process group of its own, and hands progress to the `ProgressInbox` actor. That actor keeps only the latest update
   of each task until the engine takes them. The task states move the simulation's state (`RUNNING` once a task runs).
   A simulator still running 10 h after it started is killed by its task, which then ends `FAILED` (time spent
   waiting for a free core does not count).
3. **Task result.** When the simulator has written result files, the task packs them into one zstd compressed tar
   archive, puts it in the results bucket under `work/<simulation>/task_<task>.tar.zst`, removes its directory and
   returns its final state. A task without result files returns its logfiles instead and ends `FAILED`.
4. **Merge.** Once every task has ended, the engine stores the logfiles of the failed ones and, if at least one task
   stored results, submits one `merge_task` (`num_cpus=0`, so it does not wait behind other simulations' tasks; no
   retries) and sets the state to `MERGING_QUEUED`. The merge (`merge_and_store`) sets `MERGING_RUNNING`, fetches and
   unpacks the archives four at a time, merges the result files one at a time
   ([Results Merging](/for_developers/backend/results-merging/)) and hands each merged page to `PageWriter`, which
   writes it to the bucket as a Zarr array at once. It then records the estimators and pages in the database and sets
   `COMPLETED`.
5. **Cleanup.** The engine removes `work/<simulation>/`.

If no task stored results, or the merge fails, the simulation is marked `FAILED` and its unfinished tasks with it; a
merge removes the pages it already wrote. A simulation cancelled while its merge runs keeps `CANCELED` and gets no
results.

## Cancel and Delete

`DELETE /jobs/direct` only sets the simulation (row-locked, so a final state reached meanwhile is kept) and its
unfinished tasks to `CANCELED`. The commit sends the `CANCELED` event; deleting a simulation
(`DELETE /user/simulations`) sends `DELETED`. On either event the engine, if it runs the simulation:

- cancels the simulation's Ray tasks (not forced: a forced cancel would kill the Ray worker process, which may already
  hold a task of another simulation). The cancel interrupts the task's wait for its simulator, which then kills the
  simulator's whole process group (`os.killpg`), including processes it started itself (e.g. FLUKA's);
- removes the working directories and the task archives under `work/<simulation>/`.

The delete also records the simulation in `"DeletedSimulation"` ([Database Events](#database-events)). On `DELETED`
the engine hands every simulation recorded there to the `StorageCleaner`, which removes its result pages
(`simulations/<id>/…`) as well ([Storage Cleanup](#storage-cleanup)). This also holds for HPC simulations, whose
pages the engine removes although it does not run them. The delete request itself only removes the rows. It is
refused while the simulation is pending or running, and a direct simulation also while it is merging: the engine's
merge would write pages after the others were removed. An HPC simulation that is merging can be deleted: a late
upload of its collect job finds no simulation, and one stuck merging could not be cancelled when its cluster is out
of reach.

## Database Events

A trigger on `"Simulation"`, `simulation_engine_events`, calls the function `notify_engine()`, which sends a
notification on the channel `yaptide_engine`. Postgres delivers it when the transaction commits, so any writer is
covered (routes, `db_manage`, psql) and a rolled-back change sends nothing.

| Change | Event |
|---|---|
| A direct simulation inserted, or its `job_state` set, to `PENDING` or `CANCELED` | `PENDING` or `CANCELED` |
| A simulation of any platform deleted | `DELETED`, and its id recorded in `"DeletedSimulation"` |

The payload is JSON: `{"simulation": <id>, "platform": "DIRECT" | "BATCH", "event": <event>}`. The states the
engine writes itself (`RUNNING`, `MERGING_QUEUED`, `MERGING_RUNNING`, `COMPLETED`, `FAILED`), other columns, and
`PENDING` or `CANCELED` of HPC simulations send nothing.

The function writes the row in `"DeletedSimulation"` in the delete's own transaction, so every delete is recorded,
whoever deletes and whether the engine runs or not; a rolled-back delete records nothing. The row stays until the
`StorageCleaner` has removed the simulation's objects. The migration `7c4e1a9d2b6f` creates the table, the function
and the trigger; a database whose tables were only created from the models gets them from `prepare_database`
([Migrations on Start](/for_developers/backend/database/#migrations-on-start)). SQLite has no notifications: there a
trigger of its own, `simulation_deleted`, only records the deletes, and the engine's sweeps remove them.

The **listener** is a thread in the engine with a connection of its own (`listen_to` in
`yaptide/persistence/database.py`): autocommit, `LISTEN yaptide_engine`, TCP keepalives (idle 30 s, interval 10 s,
3 probes) so a connection that died silently is noticed. It puts each notification into the engine's queue. After
every (re)connection it puts a sweep into the queue first, which catches what was committed while nobody listened;
a lost connection is opened again after 1 s. If the thread dies, the engine exits (checked every second) and Docker
restarts the container, so the engine never runs without events. On SQLite (local development) the listener puts a
sweep into the queue every 2 s instead.

A `DELETED` event sent while the engine is down (a restart, a deploy), or one whose step fails, is not needed: the
delete is recorded in `"DeletedSimulation"`, and the next sweep or `DELETED` event, or the hourly look, removes its
objects.

## Recovery on Start

The tasks run in the same container as the engine, so they do not survive a restart. On start the engine:

1. Sets the bucket's lifecycle rule: objects under `work/` expire after 2 days, as a backstop to its own removals.
   Only the engine's own rule (ID `work`) is replaced; other rules on the bucket are kept.
2. Removes working directories nobody wrote to for a week (`run_simulation_worker.sh` already removed those of the
   previous run).
3. Marks every direct simulation still `RUNNING`, `MERGING_QUEUED` or `MERGING_RUNNING` as `FAILED`, with its
   unfinished tasks, and removes its task archives.

The first sweep, run before any event, then starts every `PENDING` simulation, including those submitted while the
worker was down.

## Storage Cleanup

What tasks store under `work/` is removed by the engine when a simulation completes, fails or is stopped. Two backstops
catch what is left (a crash, a failed removal, a simulation deleted while its tasks were storing):

- The **`StorageCleaner`** actor removes the objects of simulations no longer in the database, one simulation at a
  time, so the engine does not wait for it. The engine hands it the simulations recorded in `"DeletedSimulation"`
  (result pages included), on every `DELETED` event, in every sweep and every hour, and those found by the hourly
  orphan sweep (`work/` objects only). Each removal of a recorded simulation ends with a `REMOVED` event, and only a
  successful one clears its row: a removal that failed, was lost with the actor or the engine (a restart), or kept
  the objects because the id may come again, is requested again. The orphan sweep only considers ids
  below the newest simulation's, and the cleaner checks the database again before removing anything (the simulation
  must be gone and its id must not come again), so an engine given an empty database, or one restored from an older
  backup, does not empty the bucket.
- The bucket's **lifecycle rule** expires everything under `work/` after 2 days.

Result pages (`simulations/<id>/…`) are removed only for a simulation recorded in `"DeletedSimulation"`, never by a
guess: neither the orphan sweep nor the lifecycle rule touches them ([Result Storage](/for_developers/backend/result-storage/#deleting)).

## Configuration

Set in `docker-compose.yml` (see [Docker Deployment](/for_developers/backend/docker-deployment/#simulation-worker)):

| Variable | Description |
|---|---|
| `FLASK_SQLALCHEMY_DATABASE_URI` | The database Flask uses; the engine and the merges read and write it directly, and the listener listens on it |
| `RESULTS_S3_BUCKET`, `RESULTS_S3_ENDPOINT`, `RESULTS_S3_ACCESS_KEY`, `RESULTS_S3_SECRET_KEY` | The results bucket, the same as Flask's: task archives and pages |
| `RAY_NUM_CPUS` | Tasks run at once; empty means `MAX_CORES`, at least 1 |
| `MAX_CORES` | CPU limit of the container |
| `RAY_AUTH_MODE` | `token`: Ray's ports are reachable from the other containers of the project, so Ray requires a token |
| `RAY_AUTH_TOKEN` | Optional, in `.env`: a fixed token; without it one is generated at start |
| `LOG_LEVEL_ROOT` | Log level of the engine (default `INFO`) |

`run_simulation_worker.sh` starts the Ray head node with a 512 MB object store (in `/dev/shm`, hence
`shm_size: 1gb`; it holds only each simulation's input), no dashboard and no usage statistics. An idle Ray worker
process costs CPU, so after 5 minutes without tasks all but one are stopped (`RAY_num_workers_soft_limit`,
`RAY_idle_worker_killing_time_threshold_ms`; `.env` may override them). Ray's own logs rotate at 50 MB per file with
2 backups (`RAY_ROTATION_MAX_BYTES`, `RAY_ROTATION_BACKUP_COUNT`); Ray's default, 512 MB with 5, would let its
periodic state dumps grow for weeks. The container's health check asks Ray's GCS (`ray health-check`) and checks that
the raylet runs.

Fixed in `engine.py`: progress saving (1 s, at once on a new task state but at most every 0.5 s), the task time limit (10 h, kept by the task
itself), the orphan sweep (1 h), the longest pause while waiting for the database (30 s) and the time the engine keeps
failing for other reasons before it exits (1 min). In `simulation.py`: the
archive's zstd level (3), the merge's unpack threads (4) and the most result files per archive (10,000).

## Tests

`tests/test_engine.py` runs the engine on a local Ray cluster, and the integration tests run it in a background thread.
`tests/test_engine_events.py` checks the trigger and the listener on PostgreSQL.
See [Testing](/for_developers/backend/testing/#engine-tests).
