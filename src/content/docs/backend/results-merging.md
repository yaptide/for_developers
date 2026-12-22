---
title: Results Merging
description: How the result files of a simulation's tasks are merged, one file and one estimator at a time.
---

A direct simulation runs as several tasks, and each task writes one result file for every estimator (SHIELD-HIT12A
`.bdo`, FLUKA `*_fort.*`). The merge reads these files one at a time and keeps one merged estimator in memory, so the
memory for reading them depends on the size of the largest estimator and not on the number of tasks.

| Code | Role |
|---|---|
| `yaptide/batch/results_merger.py` | Reads the files, merges them and hands on the pages |
| `merge_simulation_outputs` in `yaptide/utils/sim_utils.py` | Merges the tasks' directories into estimators, each page handed to a store function |
| `pack_results`, `merge_stored`, `merge_and_store` in `yaptide/engine/simulation.py` | Pack a task's files into an archive in the bucket; fetch, unpack and merge them, store the pages |

## From the tasks to the merge

1. A task works in a directory `yaptide_task_<simulation>_<task>` under the worker's temporary directory. When its
   simulator has written result files, the task packs them into one zstd compressed tar archive, puts it in the
   results bucket under `work/<simulation>/task_<task>.tar.zst` and removes its directory.
2. The engine's merge task (`merge_and_store`) fetches the archives and unpacks them into a temporary directory, four
   at a time. It accepts only result files directly in an archive, at most 10,000 per archive.
3. It merges the files as below and hands every merged page to `PageWriter`, which writes it to the bucket as a Zarr
   array at once; the estimators then point at the stored pages, and the simulation is marked `COMPLETED`.
4. The engine removes the archives under `work/<simulation>/`.

Since the task results pass through the bucket, the tasks and the merge need not share a file system. Archives left
behind (a crash, a failed removal) expire after 2 days by the bucket's lifecycle rule, and the engine's hourly sweep
removes those of deleted simulations. Working directories left by a stopped worker are removed when it starts again.

HPC jobs merge on the cluster (`results_merger.py` as a script, below) and send the pages to `POST /results`.

## Reading the files

Every file is read with `pymchelper`'s `fromfile` (pymchelper 2.10.0), whatever the simulator. SHIELD-HIT12A names its
result files as `detect.dat` says, so an uploaded `detect.dat` can make it write `*.BDO`. The task renames those to
`*.bdo`, the only name `pymchelper` reads as SHIELD-HIT12A's. Compressed results (`*.bdz`) cannot be read by
`pymchelper`: they are named in the simulation worker's log and not merged.
Each file read is checked, for every format: it has pages, every page holds a value for every bin its estimator
declares, and it has as many pages as the estimator's first file.

Phase-space pages (SHIELD-HIT12A's MCPL scoring) hold particles rather than values of bins. yaptide can neither show nor
download them, so they are left out, and an estimator of only such pages gives no results.

## How values are merged

Estimators are merged one after another, by name. Each page goes through the `pymchelper` aggregator for its
normalisation, as `pymchelper`'s own merge (`fromfilelist`) picks them:

| Page | Merged value |
|---|---|
| Averaged (e.g. dose, fluence, LET; all FLUKA pages) | Mean over the tasks, weighted by their primaries (`WeightedStatsAggregator`) |
| Sum (e.g. COUNT) | Sum over the tasks |
| Concatenation | The tasks' lists joined |
| No aggregation (e.g. material, density) | The first task's values |

The values are those of `pymchelper`'s own merge. For averaged pages the aggregator also computes the variance between
the tasks; the pages hold only the merged values for now, and the variance is not stored yet.

## Failures

| What happened | Result |
|---|---|
| A task left no result files | It is left out; the weights count only the tasks merged |
| Every task left no result files | The simulation fails |
| A result file is cut short, gone or has other than the bins it declares (`ResultFileError`), or a task's archive is missing or damaged | The simulation fails; no results of only some tasks are stored |

The engine then marks the simulation `FAILED`, so it does not stay in `MERGING_RUNNING`, and pages the merge already
wrote are deleted. The reason is in the simulation worker's log.

## As a script

```bash
python3 results_merger.py --output_dir OUT 'workspaces/task_*/*.bdo'
```

writes the pages as Zarr arrays to `OUT/<estimator>/<page number>/`, and `OUT/results.json` with the primaries merged,
the estimators' metadata and the size and MD5 of each object.
