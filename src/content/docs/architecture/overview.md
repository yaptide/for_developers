---
title: System Overview
description: High-level architecture of the YAPTIDE platform.
---

YAPTIDE is composed of **three repositories** that work together to provide a complete simulation workflow — from geometry creation to result visualization.

## Architecture Diagram

```
┌─────────────────────────────────────────────────────────┐
│                      Browser                            │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │               React + Three.js UI                │   │
│  │                                                  │   │
│  │  ┌──────────────┐   ┌──────────────────────────┐ │   │
│  │  │  3D Editor   │   │  Pyodide Web Worker      │ │   │
│  │  │  (Three.js)  │   │  (Python Converter)      │ │   │
│  │  └──────────────┘   └──────────────────────────┘ │   │
│  │                      ┌─────────────────────────┐ │   │
│  │                      │  Geant4 Wasm Worker     │ │   │
│  │                      │  (local simulations)    │ │   │
│  │                      └─────────────────────────┘ │   │
│  └──────────────────────┬───────────────────────────┘   │
└─────────────────────────┼───────────────────────────────┘
                          │ HTTPS (REST API, result pages)
┌─────────────────────────┼───────────────────────────────┐
│                    Nginx │ :8443                        │
│                          ├──── /yaptide-results/ ───┐   │
│                  ┌───────┴───────┐                  ▼   │
│                  │  Flask API    │ :6000    ┌──────────┐│
│                  └──┬────┬────┬──┘   ──────▶│  Garage  ││
│                     │    │    │             │ (S3, the ││
│           ┌─────────┘    │    └─────┐       │  pages)  ││
│           ▼              ▼          ▼       └────▲─────┘│
│     ┌──────────┐   ┌──────────┐ ┌──────────────┐ │      │
│     │  Redis   │   │  PgSQL   │ │ helper_worker│ │      │
│     │ (broker) │   │   (DB)   │ │ (Celery, HPC)│ │      │
│     └──────────┘   └────▲─────┘ └──────────────┘ │      │
│                         │ state, progress  pages,│      │
│                         │ estimators   task data │      │
│                  ┌──────┴────────────────────────┴─┐    │
│                  │  simulation_worker              │    │
│                  │  Engine + single-node Ray       │    │
│                  │  run_task × N → merge_task      │    │
│                  └──────┬──────────────────────────┘    │
│                         │                               │
│                ┌────────┴────────────┐                  │
│                │  Simulator Binaries │                  │
│                │  SHIELD-HIT12A      │                  │
│                │  FLUKA              │                  │
│                │  TOPAS              │                  │
│                └─────────────────────┘                  │
│                                                         │
│                   Backend Server                        │
└─────────────────────────────────────────────────────────┘
                          │
                          │ SSH (Fabric)
                          ▼
                 ┌─────────────────┐
                 │  HPC Cluster    │
                 │  (PLGrid/Slurm) │
                 └─────────────────┘
```

## Component Responsibilities

### Backend (`yaptide` repository)

The backend is a **Flask** API server, an **engine on Ray** that runs direct simulations, **Celery** for HPC
submissions, **PostgreSQL** for persistence and an S3 bucket (**Garage**) for result pages.

- **REST API** — Handles authentication, job submission, status polling, and result retrieval. For a direct
  simulation it only stores the simulation as `PENDING` (and flips it to `CANCELED` on a cancel).
- **Simulation Worker** — One long-lived **engine** process next to a single-node **Ray** cluster. It finds pending
  and cancelled simulations in the database, runs each task as a Ray task (the simulator binary in a working
  directory of its own), saves the progress, merges the results and writes the pages to Garage itself. See
  [Engine](/for_developers/backend/engine/).
- **Helper Worker** — Celery worker for HPC batch job submission via SSH (PLGrid/Slurm), with Redis as its broker.
- **Garage** — S3-compatible object storage holding the result pages as Zarr arrays, and for a short time the task
  results a merge reads. The engine (direct) and Flask (HPC) write the pages, the browser reads them with signed
  links. See [Result Storage](/for_developers/backend/result-storage/).
- **Nginx** — Reverse proxy with TLS termination; passes `/yaptide-results/` to Garage.

### UI (`ui` repository)

The frontend is a **React** single-page application built with **Three.js** for 3D visualization and **MUI** for the interface. It runs entirely in the browser.

- **3D Editor** — CSG-based geometry builder with a 4-way split viewport (XY, XZ, YZ, perspective). Users place figures (boxes, cylinders, spheres), define boolean zones, assign materials, and configure detectors.
- **Pyodide Converter** — The `yaptide-converter` Python package compiled to WebAssembly via Pyodide, running in a Web Worker. Converts editor JSON to simulator input files without a server round-trip.
- **Geant4 Wasm Worker** — A full Geant4 runtime compiled to WebAssembly. Enables running Geant4 simulations entirely in the browser.
- **Result Visualization** — JSRoot (CERN ROOT) renders interactive histograms and 2D profiles.

### Converter (`converter` repository)

A standalone **Python package** that translates the editor's JSON project format into native simulator input files.

- **Input**: JSON from the 3D editor (geometry, beam, materials, scoring, physics)
- **Output**: Engine-specific files (`beam.dat`, `.inp`, `.gdml`, `.mac`)
- **Used in two contexts**: imported by the Flask backend for server-side conversion, and compiled to Wasm for in-browser use via Pyodide.

## Execution Paths

YAPTIDE supports three ways to run a simulation:

| Path | Engine | Where it Runs | How it Works |
|---|---|---|---|
| **Direct (engine on Ray)** | SHIELD-HIT12A, FLUKA | Backend server | Engine picks up the `PENDING` simulation: N Ray tasks → one merge task → pages in Garage |
| **Batch (Slurm)** | SHIELD-HIT12A, FLUKA | HPC cluster (PLGrid) | SSH → Slurm array job → watcher script → callbacks |
| **Local (Wasm)** | Geant4 | User's browser | Geant4 compiled to WebAssembly, no server needed |

:::tip
  Want to understand how data moves through these paths end-to-end? See [Data Flow](/for_developers/architecture/data-flow/).
:::

## The JSON Contract

The **editor JSON** is the canonical data format that ties all three repositories together. The UI produces it, the converter consumes it, and the backend stores it.

Top-level keys:
- `project` — title and metadata
- `beam` — particle type, energy, position, direction
- `figureManager.figures[]` — 3D solid primitives
- `zoneManager.zones[]` — boolean CSG operations on figures
- `materialManager.materials[]` — material definitions (ICRU)
- `detectorManager.detectors[]` — scoring detector geometries
- `scoringManager` — outputs, quantities, filters
- `physic` — physics model configuration

:::tip
See [Project JSON Schema](/for_developers/architecture/project-json-schema/) for the full specification.
:::

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend framework | React, TypeScript |
| 3D rendering | Three.js |
| UI components | MUI |
| Backend framework | Flask |
| Direct simulation execution | Ray (single-node cluster in the simulation worker) |
| Task queue (HPC submits) | Celery, Redis |
| Result storage | Garage (S3), Zarr |
| Database | PostgreSQL, SQLAlchemy |
| Auth | JWT, Keycloak OIDC |
| Converter | Python |
| In-browser Python | Pyodide |
| In-browser simulation | Geant4 WebAssembly |
| Result rendering | JSRoot |
| Containerization | Docker Compose |
| Reverse proxy | Nginx |
