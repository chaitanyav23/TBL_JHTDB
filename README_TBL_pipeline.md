# TBL pipeline v2: native-grid JHTDB `transition_bl` extraction and derived quantities

`TBL_data_pipeline_v2.ipynb` downloads native-grid u, v, w and p from JHTDB `transition_bl` with `getCutout`, with no interpolation. It then computes, locally:

- velocity gradient, pressure gradient, velocity Laplacian
- vorticity and |ω|
- strain-rate and rotation tensors
- divergence (as a diagnostic), |u|, and the Q-criterion

Results are stored in resumable, self-describing HDF5 files.

For the background and the problems found in the original notebook, see `TBL_data_pipeline_audit.md`. For what was tested, see `TBL_validation_report.md`.

> **Do not use `TBL_integrated_finepatch.h5` from the original notebook.** Its velocity is zero (periodic-z zero padding) and its time axis is shifted by 0.5. See the audit.

## 1 · Environment

Tested with Python 3.12.4 on Windows 11, using:

| package | version |
|---|---|
| givernylocal | 3.6.4 (**required**; the API details were verified for this version) |
| numpy | 2.5.5 |
| h5py | 3.16.0 |
| xarray | 2026.12.0 |
| requests | 2.34.2 |
| matplotlib | 3.11.2 |
| scipy | 1.18.1 (optional, used only for a performance comparison) |

```bash
python -m venv .venv && .venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
pip install givernylocal==3.6.4 numpy h5py xarray requests matplotlib scipy jupyter
```

Section 1 of the notebook prints the installed versions and warns if givernylocal is not 3.6.4.

## 2 · Authentication (never hard-code the token)

The token is looked up in this order:

1. The environment variable **`JHTDB_AUTH_TOKEN`** (recommended).
2. The public JHTDB testing token, used **only** in smoke mode. It is limited to 4096 points per request, and the notebook refuses larger requests with it.
3. An interactive `getpass` prompt, where input is hidden.

```powershell
# Windows PowerShell 5.1 / 7, current session only (input hidden)
$s = Read-Host -AsSecureString "JHTDB token"
$env:JHTDB_AUTH_TOKEN = [Runtime.InteropServices.Marshal]::PtrToStringBSTR([Runtime.InteropServices.Marshal]::SecureStringToBSTR($s))
```
```bash
# bash: read without echo, current shell only
read -rs JHTDB_AUTH_TOKEN && export JHTDB_AUTH_TOKEN
```

The token is stored only on the dataset object and is redacted from every log line and error message, including the request URLs that givernylocal builds. Do not put it in a `.env` file inside a synced or shared folder; this project sits in OneDrive.

## 3 · Run controls

All settings are in **Section 2 (configuration)** as frozen dataclasses: `RegionConfig`, `NumericsConfig`, `AcquisitionConfig` and `StorageConfig`. Environment variables override the run controls, so the notebook can also run headless:

| variable | default | meaning |
|---|---|---|
| `TBL_RUN_MODE` | `smoke` | `smoke` = tiny 5×1×6 region, 4 snapshots, testing token. `full` = production region. |
| `TBL_ALLOW_JHTDB_REQUESTS` | `1` | `0` runs fully offline: analytic tests and simulated-server tests only. |
| `TBL_EXECUTE_EXTRACTION` | `1` | `0` runs all checks and benchmarks but stops before the extraction in Section 19. |
| `TBL_OUTPUT_DIR` | `~/JHTDB_project/tbl_pipeline_v2` | Output root; a `<mode>/` subfolder is used. |
| `TBL_LEGACY_FILE` | `~/JHTDB_project/local_cutouts/TBL_integrated_finepatch.h5` | Original output file to diagnose in Section 20. |

Production region (the `full` defaults):

| setting | value |
|---|---|
| x | 400.0–419.2 (native 1266–1331, 66 nodes) |
| z | 0.0–7.56 (native 0–64, 65 nodes) |
| y | native index 43 (y = 0.50599) |
| time | t = 400.0–499.75, 400 snapshots, Δt = 0.25 (API `ts` 1601–2000) |
| download | batches of 10 snapshots, 1 s pause between requests, up to 6 retries with backoff 5 s × 2ⁿ (capped at 300 s, ±50 % jitter) |

**Multiple y-planes:** set `y_indices=(41, 43, 50)` (native, 0-based) in `RegionConfig`. Each plane gets its own nonuniform y-stencil, and the planes may be non-contiguous.

**Fewer outputs:** remove names from `NumericsConfig.outputs`. Only the variables and derivatives the remaining outputs need are downloaded and computed.

## 4 · Recommended workflow

1. **Offline self-test** (no network, about 15 s):
   ```bash
   TBL_RUN_MODE=smoke TBL_ALLOW_JHTDB_REQUESTS=0 jupyter nbconvert --to notebook --execute TBL_data_pipeline_v2.ipynb --output check_offline.ipynb
   ```
   ```powershell
   $env:TBL_RUN_MODE="smoke"; $env:TBL_ALLOW_JHTDB_REQUESTS="0"; jupyter nbconvert --to notebook --execute TBL_data_pipeline_v2.ipynb --output check_offline.ipynb
   ```
   Interactively, the same variables can be set before starting Jupyter, or the defaults can be edited in Section 2.
   Every check should report PASS or SKIPPED.
2. **Smoke test against JHTDB** (testing token, about 20 small requests, 2–4 min). This is the default `TBL_RUN_MODE=smoke`. It verifies:
   - the time mapping, coordinates and periodic-z behaviour on the live server;
   - local derivatives against server `fd4noint` at 24 points;
   - an end-to-end extraction into HDF5.
3. **Full run:** set `JHTDB_AUTH_TOKEN`, then `TBL_RUN_MODE=full`. First run with `TBL_EXECUTE_EXTRACTION=0`.
   - Check the Section 11 benchmark (batch sizes 1, 2, 5, 10) and the Section 17b resource estimate: about 155 MB raw and 300 MB of products uncompressed, and about 90 MB of RAM per batch.
   - Then run with `TBL_EXECUTE_EXTRACTION=1`.
   - Expected duration is about 25 min (40 batches). This is an estimate based on the original notebook's logged timings.
4. **Resume:** just run the notebook again with the same configuration. Completed snapshots are skipped. Snapshots that have raw data but no products are recomputed from the raw store without any network requests.
   - If you change anything that affects the data (region, time, stencil, outputs, dtype, compression), the existing files are **refused**, not overwritten. Choose a new `TBL_OUTPUT_DIR` or remove the files deliberately.

Do not parallelise requests. The pipeline is sequential on purpose, to avoid overloading JHTDB.

## 5 · Output files (`<TBL_OUTPUT_DIR>/<mode>/`)

| file | content |
|---|---|
| `TBL_<mode>_products.h5` | `primary/velocity`, `primary/pressure`, `derived/*` (10 quantities), `coordinates/`, `time/`, `metadata/` (stencil weights and nodes, configuration, JHTDB metadata, package versions), `checkpoint/snapshot_complete` |
| `TBL_<mode>_raw.h5` | `raw/velocity` and `raw/pressure` native halo blocks (2 nodes of halo on each side), with download coordinates including the unwrapped z across the seam |
| `jhtdb_metadata_transition_bl_<hash>.json` | Snapshot of the dataset metadata used for this run |
| `TBL_<mode>_run_<id>.log`, `TBL_<mode>_runlog.jsonl` | Run log with the token redacted, and per-batch timings and retries |
| `validation_report_*.md/.json`, `reproducibility_*.json` | Every check with its status, and file hashes plus the configuration |

Array layout: `(time, z, y, x[, component][, j])`. Tensor convention: `A[..., i, j] = ∂u_i/∂x_j`. Q = ½(‖Ω‖²_F − ‖S‖²_F).

Snapshots that are not complete are NaN. **Always mask with `checkpoint/snapshot_complete`.**

```python
import h5py, numpy as np
with h5py.File("TBL_full_products.h5", "r") as h5:
    done = h5["checkpoint/snapshot_complete"][:].astype(bool)
    t    = h5["time/t"][:][done]
    x, z = h5["coordinates/x"][:], h5["coordinates/z"][:]
    A    = h5["derived/velocity_gradient"][done]      # (nt, 65, 1, 66, 3, 3)
    Q    = h5["derived/q_criterion"][done]
    print(h5.attrs["time_convention"], h5.attrs["axis_order"])
```

## 6 · Checking the original output file

Set `TBL_LEGACY_FILE` to its path and run the notebook, offline mode is enough. Section 20 reports the fraction of stored velocity vectors that are exactly zero (1.0 means the zero-padding failure) and the physical time of its first label. This check was tested on a synthetic file in the original format, not on a real legacy file.

## 7 · Security notes

- No credentials are stored in the notebook, its outputs, logs or HDF5 attributes. An executed copy was scanned for token strings and none were found.
- Generated files (`*.h5`, logs, reports) contain no secrets, but they do contain absolute local paths. Review them before sharing.
