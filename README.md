# Transitional Boundary Layer (JHTDB `transition_bl`): native-grid data pipeline

![Python 3.12 tested](https://img.shields.io/badge/python-3.12%20(tested)-blue)
![givernylocal 3.6.4](https://img.shields.io/badge/givernylocal-3.6.4-informational)
![Validation](https://img.shields.io/badge/smoke%20validation-116%20pass%20%2F%200%20fail-brightgreen)

This is a reproducible Jupyter pipeline. It downloads **native-grid** velocity and pressure from the
[Johns Hopkins Turbulence Database](https://turbulence.idies.jhu.edu/) transitional boundary-layer dataset, `transition_bl`, with
no interpolation. It then computes velocity-gradient-based flow quantities locally with fourth-order finite differences and
stores the results in resumable, self-describing HDF5 files.

> **Status:** the pipeline is implemented and validated on a small live region (4 snapshots).
> The full 400-snapshot production extraction **has not been run yet**; it needs a personal JHTDB token.
> See [Validation and limitations](#9-validation-and-limitations).

---

## 1. Project overview

**Objective.** The goal is a wall-parallel time series of the velocity-gradient tensor and the quantities derived from it in the
transitional region of a boundary layer:

| | |
|---|---|
| x | 400.0–419.2 (66 nodes) |
| z | 0.0–7.56 (65 nodes) |
| y | one plane at native index 43, y ≈ 0.506 |
| t | 400.0–499.75, 400 snapshots, Δt = 0.25 |

The data are suitable for studying vortical structures (Q-criterion, vorticity) and strain–rotation statistics during
transition.

**Motivation.** The first version, [`TBL_data_download.ipynb`](TBL_data_download.ipynb), used correct finite-difference
formulas but had two acquisition errors, documented in the [audit](TBL_data_pipeline_audit.md):

- **Periodic z was assumed to wrap on the server.** JHTDB `getCutout` returns **zeros** for z indices beyond nz, so every
  stored velocity value in the original output is zero.
- **Time labels were shifted by two frames (0.5 time units).** Cutout frame `ts` corresponds to t = (ts − 1)·Δt.

Version 2, [`TBL_data_pipeline_v2.ipynb`](TBL_data_pipeline_v2.ipynb), is a redesign that fixes these issues. It adds
reliability, checkpointing and an extensive validation suite.

## 2. Key capabilities

| Capability | Implementation |
|---|---|
| Native-grid acquisition | `givernylocal.getCutout` on the stored grid. The halo width is derived from the stencil, and requests are planned automatically. |
| Periodic z | The halo across the z seam is split into separate in-range requests and stitched together in unwrapped index space. |
| Temporal batching | Each request covers several snapshots (default 10). Requests run sequentially with a configurable pause, and a download benchmark covers batch sizes 1, 2, 5 and 10. |
| Reliability | Transient failures (HTTP 429/5xx, timeouts, connection errors) are retried with capped exponential backoff and jitter. Permanent errors fail immediately. |
| Data validation | Each block is checked for coordinates, variable names, finite values and all-zero planes, which catches the zero-padding failure mode. |
| Differentiation | Five-point Fornberg stencils: fourth order on uniform x and z, and node-specific weights on the stretched y grid. |
| Derived quantities | ∇u, ∇p, ∇²u, ω, \|ω\|, S, Ω, ∇·u (diagnostic), \|u\|, and Q. Each output can be enabled or disabled. |
| Storage | Separate HDF5 stores for raw halo blocks and products. They use chunking and gzip compression and carry their full metadata. |
| Checkpoint / resume | A per-snapshot completion bitmap is written after the data are flushed. A configuration signature means an incompatible file is refused rather than silently resumed. |
| Security | The token comes from an environment variable or `getpass` and is redacted from all logs and error messages. |

## 3. Pipeline architecture

```mermaid
flowchart TD
    A[Configuration<br/>Region · Numerics · Acquisition · Storage] --> B[Secure authentication<br/>JHTDB_AUTH_TOKEN or getpass]
    B --> C[Dataset metadata snapshot<br/>SHA-256 recorded]
    C --> D[Native grid + region selection]
    D --> E[Halo / stencil planner<br/>split periodic-z requests]
    E --> F[Live API checks<br/>time mapping · coordinates · z padding]
    F --> G[Download benchmark]
    G --> H{For each incomplete<br/>batch of snapshots}
    H --> I[getCutout segments<br/>retries + backoff]
    I --> J[Block validation]
    J --> K[(Raw HDF5 store)]
    K --> L[Finite differences + tensor algebra<br/>float64]
    L --> M[(Products HDF5 store<br/>float32)]
    M --> N[Set completion bitmap]
    N --> H
    H -->|all complete| O[Integrity checks · plots ·<br/>validation & reproducibility reports]
    V[Offline validation suite<br/>analytic · simulated server · JHTDB fd4noint] -.-> O
```

The notebook is organised in 22 sections that follow this flow: environment checks (§1) through the final report (§22).

## 4. Repository structure

| Path | Purpose |
|---|---|
| [`TBL_data_pipeline_v2.ipynb`](TBL_data_pipeline_v2.ipynb) | **Main pipeline**: configuration, acquisition, numerics, validation, storage and reporting. Delivered with outputs cleared. |
| [`TBL_data_download.ipynb`](TBL_data_download.ipynb) | Original notebook, kept for reference. **Do not use its output** (see the audit). |
| [`TBL_data_pipeline_audit.md`](TBL_data_pipeline_audit.md) | Audit of the original notebook: findings, fixes, verified API behaviour and unresolved assumptions. |
| [`TBL_validation_report.md`](TBL_validation_report.md) | What was tested, what passed or failed, what was not executed, and the comparison against JHTDB. |
| [`README_TBL_pipeline.md`](README_TBL_pipeline.md) | **Execution guide**: environment variables, token setup, workflow, resume and output reading. |
| [`validation_runs/smoke_20261207/`](validation_runs/smoke_20261207/) | Evidence from the executed validation runs (listed below). |

The evidence folder contains:

- executed notebooks for the [live smoke run](validation_runs/smoke_20261207/TBL_data_pipeline_v2_EXECUTED_smoke.ipynb) and an
  [offline run with the full configuration](validation_runs/smoke_20261207/TBL_data_pipeline_v2_EXECUTED_full_config_offline.ipynb);
- the [machine-generated validation report](validation_runs/smoke_20261207/validation_report_TBL_smoke_20261207T113621.md);
- the smoke-run HDF5 files, run logs, the JHTDB metadata snapshot and the
  [reproducibility record](validation_runs/smoke_20261207/reproducibility_TBL_smoke_20261207T113621.json).

## 5. Scientific methods

**Finite differences.** Weights for five-node stencils come from Fornberg's algorithm and are applied as vectorised sliding slices.

| Direction | Grid | Scheme |
|---|---|---|
| x | uniform, dx = 0.29221 | [1, −8, 0, 8, −1]/(12 dx) and [−1, 16, −30, 16, −1]/(12 dx²); fourth order |
| z | uniform, dz = 0.117245, periodic | same as x; the halo is taken across the periodic seam |
| y | stretched (ratio 1.007–1.022) | node-specific 5-point weights on nodes j−2…j+2. They are identical (to 1e-15) to the original Vandermonde weights. First derivative fourth order; second derivative formally ≥ 3rd order, and 4.0 measured on a smooth stretched grid |

Near non-periodic domain ends, shifted one-sided stencils are used. They are implemented and validated analytically but are
not needed for the default region. Several non-contiguous y-planes are supported.

**Periodic z.** The planner works in unwrapped index space. For the default region the z halo becomes two requests,
native 2046–2047 and 0–66, so every request stays inside [1, nz]. Coordinates across the seam are unwrapped by whole periods.

**Derived quantities.** Convention: A<sub>ij</sub> = ∂u<sub>i</sub>/∂x<sub>j</sub>. From A the pipeline computes:

- S = ½(A + Aᵀ)
- Ω = ½(A − Aᵀ)
- ω = ∇ × u
- Q = ½(‖Ω‖²<sub>F</sub> − ‖S‖²<sub>F</sub>)
- ∇·u = tr A, stored as a diagnostic

Computation is in float64 and storage is in float32.

The divergence is not zero: on real data, |∇·u|/‖∇u‖<sub>F</sub> has a median of about 2–3 %. JHTDB's own `fd4noint`
gradients give the same value at the same nodes, so this level comes from the stored data and the collocated differencing,
not from this implementation.

## 6. Installation and setup

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux/macOS: source .venv/bin/activate
pip install givernylocal==3.6.4 numpy h5py xarray requests matplotlib scipy jupyter
```

Tested versions: Python 3.12.4, givernylocal 3.6.4, numpy 2.5.5, h5py 3.16.0, xarray 2026.12.0 and matplotlib 3.11.2.
scipy is optional. The API details were verified only for givernylocal **3.6.4**.

**JHTDB token: never hard-code it.** The notebook reads it from sources in this order:

1. the `JHTDB_AUTH_TOKEN` environment variable;
2. in smoke mode only, the public testing token, which is limited to 4096 points per request;
3. a hidden `getpass` prompt.

Platform-specific commands for setting the variable without echoing it are in the
[execution guide](README_TBL_pipeline.md#2--authentication-never-hard-code-the-token).

## 7. Usage

Settings live in **Section 2** of the notebook as dataclasses: `RegionConfig`, `NumericsConfig`, `AcquisitionConfig` and
`StorageConfig`. The main run controls are environment variables:

| Variable | Values | Effect |
|---|---|---|
| `TBL_RUN_MODE` | `smoke` (default) / `full` | Tiny 5×1×6 test region with 4 snapshots, or the production region |
| `TBL_ALLOW_JHTDB_REQUESTS` | `1` / `0` | `0` runs entirely offline: analytic and simulated-server tests |
| `TBL_EXECUTE_EXTRACTION` | `1` / `0` | `0` runs all checks and benchmarks but stops before the extraction |
| `TBL_OUTPUT_DIR` | path | Output root |

Recommended sequence:

1. **Offline self-test:** `TBL_ALLOW_JHTDB_REQUESTS=0`. No network; about 15 s.
2. **Live smoke test:** the default. Uses the testing token and about 20 small requests.
3. **Full dry run:** `TBL_RUN_MODE=full` and `TBL_EXECUTE_EXTRACTION=0`. Review the download benchmark and the resource estimate.
4. **Full extraction:** `TBL_EXECUTE_EXTRACTION=1`.
5. **Resume:** re-run with the same configuration. Completed snapshots are skipped, and snapshots that have raw data but no
   products are recomputed offline. A changed configuration is refused rather than overwritten.

Commands, multi-plane setup and reading the files are covered in the [execution guide](README_TBL_pipeline.md).

## 8. Performance considerations

These are measurements from the validation runs; see the [validation report](TBL_validation_report.md#6--performance-precision-and-storage-measured).

- **Network-bound.** In the live smoke run, 4 snapshots took 44 s, of which local computation took 0.002 s and HDF5 writes 0.13 s.
  Requests are deliberately sequential so that JHTDB is not overloaded.
- **Batching.** Batch size is configurable (default 10), and the notebook benchmarks batch sizes before a full run.
  Production batch sizes have not yet been benchmarked.
- **Vectorisation.** All snapshots in a batch are differentiated together. Ten production-size snapshots take 12.3 ms for the
  original four quantities (2.2× faster than the original code) and 26.6 ms for all 12 outputs.
- **Memory.** Data are streamed to disk batch by batch. Measured processing peak: 25.6 MB per batch of 10. The estimated
  JSON-parsing peak for a production batch is about 87 MB.
- **Storage.** The default is gzip level 1 with shuffle and 10 snapshots per chunk. On a real velocity plane this gives
  1.17× compression (gzip-4: 1.19×; lzf: 1.10×). Estimated full-run size, uncompressed: about 155 MB raw and 302 MB products.

## 9. Validation and limitations

| Validation run (2026-12-07) | Result |
|---|---|
| Live smoke run: JHTDB testing token, 5×1×6 region, 4 snapshots | **116 pass · 0 fail · 0 skipped** |
| Full production configuration, offline | 90 pass · 0 fail · 8 skipped (network-dependent) |
| First offline run | 3 failures, caused by defects in the tests; fixed without loosening thresholds |

The suite covers:

- index and halo bookkeeping;
- stencil weights and convergence orders;
- exactness for polynomials of degree ≤ 4 on the production geometry;
- the analytic functions x⁴ + z⁴ and sin x + y³ + cos z;
- periodic seams through a simulated zero-padding server;
- tensor identities;
- equivalence with the original formulas;
- retry and redaction behaviour;
- crash and resume (the resumed output is bit-identical);
- integrity of the stored output.

**Comparison with JHTDB's own `fd4noint` derivatives (24 nodes, including the periodic seam).** The first derivatives
(x, y, z), ∂²/∂x², ∂²/∂z² and ∇p agree to ≤ 6.4e-7 of scale. ∂²/∂y² differs by **5.6e-5 of scale** and the Laplacian by
2.5e-5. The server's nonuniform second-derivative formula is undocumented.

**Status at a glance**

| | |
|---|---|
| ✅ Implemented and validated against JHTDB | Acquisition, periodic-z splitting, time mapping, first and second derivatives, ∇p |
| ✅ Implemented, validated analytically or offline | Derived tensors and Q, one-sided stencils, multiple y-planes, retries, resume |
| ⏳ Implemented, **not yet executed** | Full 400-snapshot extraction, production-size benchmark, diagnosis of a real legacy output file |
| ❓ Open questions ([audit §5](TBL_data_pipeline_audit.md#5--unresolved-assumptions)) | z period (240 vs nz·dz ≈ 240.117; affects coordinate labels only); the server's ∂²/∂y² stencil; server behaviour with a personal token at production request sizes |

Server behaviour (zero padding, the ts ↔ t shift) was observed with the testing token on 2026-12-07 and is re-checked at
the start of every run. The roughly 25-minute duration of a full run is an estimate, not a measurement.

## 10. Output format

Arrays are laid out as `(time, z, y, x[, component][, j])`. Snapshots that are not complete are NaN, so **always mask with
`checkpoint/snapshot_complete`**.

| File / group | Contents |
|---|---|
| `TBL_<mode>_products.h5` → `primary/` | `velocity` (…, 3), `pressure` |
| `derived/` | `velocity_gradient` (…, 3, 3), `pressure_gradient`, `velocity_laplacian`, `vorticity`, `vorticity_magnitude`, `strain_rate`, `rotation_tensor`, `divergence`, `q_criterion`, `velocity_magnitude` |
| `coordinates/`, `time/` | x, y and z with native indices; physical time `t` and the API frame index |
| `metadata/` | configuration JSON, JHTDB metadata, package versions, stencil weights and nodes |
| `checkpoint/snapshot_complete` | per-snapshot completion bitmap |
| `TBL_<mode>_raw.h5` → `raw/` | native velocity and pressure halo blocks, with download coordinates (z unwrapped across the seam) |

Root attributes record the time and index conventions, the axis order, units, z periodicity, the configuration signature
and the metadata hash. Each run also writes a log with the token redacted, a per-batch JSONL log, a validation report and
a reproducibility record.

```python
import h5py
with h5py.File("TBL_full_products.h5", "r") as h5:
    done = h5["checkpoint/snapshot_complete"][:].astype(bool)
    Q = h5["derived/q_criterion"][done]          # (nt, 65, 1, 66)
```

## 11. References and acknowledgements

The data come from the **Johns Hopkins Turbulence Database (JHTDB)**, operated by the Johns Hopkins University
(IDIES). We thank the JHTDB team for public access to the database and the `givernylocal` client. Please follow the
citation guidance on the [JHTDB website](https://turbulence.idies.jhu.edu/) and the `transition_bl` dataset page when you use these data.

- Li, Y., Perlman, E., Wan, M., *et al.* (2008). A public turbulence database cluster and applications to study Lagrangian
  evolution of velocity increments in turbulence. *Journal of Turbulence*, 9, N31.
- Perlman, E., Burns, R., Li, Y., Meneveau, C. (2007). Data exploration of turbulence simulations using a database cluster.
  *Proc. ACM/IEEE Supercomputing (SC07)*.
- Zaki, T. A. (2013). From streaks to spots and on to turbulence: exploring the dynamics of boundary layer transition.
  *Flow, Turbulence and Combustion*, 91, 451–473. (`transition_bl` dataset)
- Fornberg, B. (1988). Generation of finite difference formulas on arbitrarily spaced grids. *Mathematics of Computation*,
  51(184), 699–706.
- Hunt, J. C. R., Wray, A. A., Moin, P. (1988). Eddies, streams, and convergence zones in turbulent flows.
  *Center for Turbulence Research, Proceedings of the Summer Program*, 193–208.
