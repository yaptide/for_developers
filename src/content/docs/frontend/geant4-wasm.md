---
title: Geant4 WebAssembly
description: Running Geant4 simulations in the browser via WebAssembly.
---

YAPTIDE supports running **Geant4 simulations entirely in the browser** using a WebAssembly build of the Geant4 toolkit. This enables simulation execution without any backend infrastructure.

## Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                  Browser                                   │
│                                                                            │
│  ┌──────────┐    ┌────────────┐    ┌──────────────────┐                    │
│  │ Editor   │ →  │ Pyodide    │ →  │ Macro Splitter   │                    │
│  │ JSON     │    │ Converter  │    │ (primaries +     │                    │
│  │          │    │ .gdml +    │    │  unique RNG      │                    │
│  │          │    │ .mac files │    │  seeds per task) │                    │
│  └──────────┘    └────────────┘    └────────┬─────────┘                    │
│                                             │                              │
│                        ┌────────────────────┼────────────────────┐         │
│                        ▼                    ▼                    ▼         │
│                 ┌─────────────┐      ┌─────────────┐      ┌─────────────┐  │
│                 │ Geant4 Wasm │      │ Geant4 Wasm │ ...  │ Geant4 Wasm │  │
│                 │  Worker 1   │      │  Worker 2   │      │  Worker K   │  │
│                 └──────┬──────┘      └──────┬──────┘      └──────┬──────┘  │
│                        └────────────────────┼────────────────────┘         │
│                                             ▼                              │
│                                   ┌───────────────────┐                    │
│                                   │ Scorer File Merger│                    │
│                                   │ & Results Parser  │                    │
│                                   │  → JSRoot Plots   │                    │
│                                   └───────────────────┘                    │
└────────────────────────────────────────────────────────────────────────────┘
```

## Execution Flow

### 1. Input Generation

The Pyodide converter generates Geant4-native input files from the editor JSON:

- **`geometry.gdml`** — GDML XML describing the simulation geometry (solids, volumes, placements)
- **`run.mac`** — Geant4 macro with particle source commands (`/gps/...`), scoring mesh definitions (`/score/...`), and run commands (`/run/beamOn`)

### 2. Multi-Worker Partitioning and RNG Seeding

Each Geant4 Wasm module is compiled single-threaded (without Emscripten pthreads). To utilize multiple CPU cores in the browser, `Geant4LocalWorkerSimulationService` splits a single simulation (`jobId`) across a pool of independent Web Workers (`workers: Record<JobId, Geant4Worker[]>`):

1. **Worker count (`determineWorkerCount`)**: Defaults to `Math.max(1, Math.min(navigator.hardwareConcurrency - 1, MAX_LOCAL_GEANT4_WORKERS))`, reserving one core for UI responsiveness and capping concurrency at `MAX_LOCAL_GEANT4_WORKERS` (currently `3`) to stay within browser memory limits. Users can adjust the count via the **Number of tasks** field in `RunSimulationForm.tsx` (still clamped to `MAX_LOCAL_GEANT4_WORKERS`).
2. **Primary particle distribution (`distributePrimaries` in `services/Geant4MacroHelpers.ts`)**: Splits the total `/run/beamOn` primary count evenly across the workers, assigning any remainder particles to the first workers. Workers that would receive `0` primaries (when primaries < worker count) are not spawned.
3. **Independent RNG streams (`prepareWorkerMacro` in `services/Geant4MacroHelpers.ts`)**: Generates a unique pair of positive 32-bit cryptographic seeds via `crypto.getRandomValues()` (`generateRandomSeeds`) and injects `/random/setSeeds <seed1> <seed2>` immediately before the rewritten `/run/beamOn <workerPrimaries>` command in each worker's `run.mac`. Without distinct seeds, every worker would replay identical Monte Carlo histories.

### 3. Geant4 Wasm Workers

`Geant4Worker/` wraps the Web Worker (`geant4Worker.worker.ts`) that loads and executes the Geant4 Wasm binary in an isolated memory space:

```typescript
// Simplified per-worker flow
self.onmessage = async (event) => {
  // 1. Load Geant4 Wasm module (createWasmModule)
  // 2. Load datasets (full preloaded packages or lazy on-demand files)
  // 3. Write geometry.gdml and this worker's tailored run.mac to MEMFS
  // 4. Execute Geant4GDMRun(geometryDefinition, macroFile)
  // 5. Return requested scorer dump files via READ_FILE messages
};
```

Each worker runs independently with its own Wasm linear memory and virtual filesystem (Shared-Nothing model). Cancelling a job (`cancelJob`) cancels all workers belonging to that `jobId`.

### 4. Dataset Loading

Geant4 requires physics **datasets** (cross-section tables, etc.) to run simulations. Two loading modes are supported:

- **Partial (Lazy, default in multi-worker runs)**: Registers dataset paths with Emscripten's `FS_createLazyFile` using JSON manifests (`S3_JSON_FILES`) so only the files touched by the active simulation are fetched on demand.
- **Full (Preloaded)**: Downloads all dataset archives via `Geant4DatasetContextProvider` and caches them in the browser's IndexedDB (`EM_PRELOAD_CACHE`) for offline/cached reuse.

:::caution
Full dataset downloads total roughly 1.8 GB and are cached in IndexedDB. Because each Web Worker has its own Emscripten virtual filesystem (MEMFS), loading full datasets into multiple workers simultaneously increases memory usage significantly; lazy/partial datasets are much lighter for multi-worker runs.
:::

### 5. Progress Reporting and State Aggregation

Each Wasm worker reports its own simulated primary count back to the main thread via `Geant4SetProgressFunction` and `postMessage`:

```typescript
// In the worker
const progressCallback = (progress: number) => {
  workerPostMessage({
    type: Geant4WorkerMessageType.PROGRESS,
    data: progress
  });
};
```

`Geant4LocalWorkerSimulationService` aggregates the worker pool for each `jobId`:

- **`getJobTasksStatus(jobId)`** returns one `{ requestedPrimaries, simulatedPrimaries }` entry per worker, matching the multi-task format consumed by `taskTotals()` in the UI.
- **`getJobCombinedState(jobId)`** derives the overall job status across all workers (`FAILED` if any failed, `CANCELED` if any was canceled, `RUNNING` while any worker is still running, `COMPLETED` only once all workers finish).
- **`getJobStartTime` / `getJobEndTime`** report the earliest worker start timestamp and the latest worker completion timestamp.

### 6. Result Merging and Parsing

Once every worker in a job reaches `COMPLETED`, `hydrateResults(jobId)` aggregates and parses the outputs:

1. Finds all output filenames declared via `/score/dumpQuantityToFile` in `run.mac`.
2. Fetches each output file from every worker (`fetchResultsFile`).
3. Merges the partial scorer files with **`mergeGeant4ResultFiles`** (`services/Geant4MacroHelpers.ts`), which preserves the 3-line Geant4 header and sums `total(value)`, `total(val^2)`, and `entry` cell-by-cell across all workers for each mesh coordinate `(iX, iY, iZ)`.
4. Passes the merged files into **`Geant4ResultsFileParser`**, which normalizes summed `total(value)` columns by the job's total `numPrimaries[jobId]` and builds the standard `Estimator` → `Page` structures for JSRoot rendering.
5. Calls `markSafeForTermination()` on every worker in the job to release Wasm memory.

## Demo Mode

When `REACT_APP_TARGET=demo`, the UI runs in demo mode:

- Authentication is disabled
- Backend communication is disabled
- **Only Geant4 Wasm simulations are available**
- No job persistence (results exist only in the browser session)

This is the default mode for `npm run dev` and for the public demo deployment.

## Supported Features

### Geometry

The converter generates GDML with:
- Standard solids: `box`, `tube` (cylinder), `sphere`
- Nested volume hierarchy (recursive placement)
- Material assignments from the ICRU material database

### Scoring

The macro generator creates:
- `/score/create/` mesh scorers
- Dose, fluence, and other quantity scoring
- Beam definition via `/gps/` commands

### Limitations

- **Performance**: Each Geant4 Wasm module is single-threaded and slower than native Geant4. Parallelizing primaries across multiple Web Workers provides near-linear speedup for large primary counts, though each worker repeats `/run/initialize` (physics table construction), adding a fixed startup overhead.
- **Memory and worker cap**: Web Workers do not share memory (Shared-Nothing model). Each worker allocates its own Emscripten Wasm heap (currently fixed at `-s TOTAL_MEMORY=512MB` in the upstream `geant-web-application` build, without `ALLOW_MEMORY_GROWTH`) plus its own MEMFS virtual filesystem. Spawning too many concurrent workers can exceed the browser tab's memory/contiguous `ArrayBuffer` allocation limits (`RangeError: Array buffer allocation failed`). Concurrency is therefore capped at `MAX_LOCAL_GEANT4_WORKERS = 3`.
  - *Scaling further*: Rebuilding the Wasm binary with a smaller initial heap and dynamic growth (e.g., `-s INITIAL_MEMORY=64MB -s ALLOW_MEMORY_GROWTH=1 -s MAXIMUM_MEMORY=512MB`) or compiling multithreaded Geant4 with Emscripten pthreads (`SharedArrayBuffer` + COOP/COEP headers) would allow raising this cap to use all host CPU cores.
- **Additive merging assumption**: `mergeGeant4ResultFiles` combines worker outputs by summing `total(value)`, `total(val^2)`, and `entry` per bin before dividing by total primaries. This is exact for additive primitive scorers (dose, energy deposit, fluence), whereas ratio/weighted quantities (such as dose-averaged LET) would require weighted merging if added in the future.
- **Physics models**: The Wasm build may not include all Geant4 physics lists. Check the specific build for available models.

## Webpack Configuration

The Webpack overrides in `config-overrides.js` handle Geant4 Wasm files:

```javascript
// Ignore the .wasm file from normal bundling
config.module.rules.push({
  test: /geant4_wasm\.wasm$/,
  type: 'asset/resource'
});

// Ignore node:worker_threads (not available in browser)
config.resolve.fallback = {
  ...config.resolve.fallback,
  'worker_threads': false
};
```

## Troubleshooting

**Geant4 datasets not downloading:**
Check the browser console for network errors. The CDN URL must be accessible. Verify IndexedDB storage quota isn't exhausted.

**Simulation crashes:**
Check the browser console for Wasm memory errors (such as `RangeError: Array buffer allocation failed`). Reduce **Number of tasks** (worker count), switch to **Partial (Lazy)** datasets, reduce the number of primaries, or simplify the geometry. Each Wasm worker has a hard memory limit and occupies its own linear memory buffer.

**Slow performance:**
Increase **Number of tasks** (up to `MAX_LOCAL_GEANT4_WORKERS`) to parallelize primaries across browser Web Workers. For very large simulations, use the remote backend with SHIELD-HIT12A or FLUKA instead.
