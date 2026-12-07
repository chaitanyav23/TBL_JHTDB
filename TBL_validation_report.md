# Validation report: TBL pipeline v2

*2026-12-07 · Python 3.12.4, givernylocal 3.6.4, numpy 2.5.5, h5py 3.16.0 · Windows 11*

Evidence: `validation_runs/smoke_20261207/` contains:

- the executed notebooks;
- the machine-generated `validation_report_TBL_smoke_20261207T113621.md/.json`;
- the HDF5 output, the run logs and the reproducibility record.

Every number below comes from those runs.

## Runs actually executed

| run | configuration | JHTDB requests | result |
|---|---|---|---|
| A | smoke, offline | none | 87 passed, **3 failed**, 8 skipped (first execution; failures analysed below and fixed) |
| B | smoke, **online** (testing token) | about 20 small requests | 116 passed, 0 failed, 0 skipped, 1 info |
| C | full production configuration, offline | none | 90 passed, 0 failed, 8 skipped |
| D | smoke, **online** (final code) | about 20 small requests | **116 passed, 0 failed, 0 skipped, 2 info** ← reference run |
| E | smoke, offline, synthetic legacy file | none | 90 passed, 0 failed, 8 skipped, 1 info (tests the legacy-file diagnosis) |

The executed copy of run D was made before one edit to the Section 20 legacy-diagnosis cell. That edit added the time-label message, and run E exercised it. The delivered `TBL_data_pipeline_v2.ipynb` is the final code with outputs cleared.

---

## 1 · Passed tests (run D)

| category | n | what it shows | key metric |
|---|---|---|---|
| Index bookkeeping | 31 | For x, y and z, the halo is contiguous and covers the block exactly once; native ↔ unwrapped indices, the stencil footprint, coordinates (z unwrapped by whole periods) and Σw = 0 are all consistent | exact |
| API conventions (live) | 3 | t = (ts−1)·Δt (getCutout ↔ getData), the returned coordinates, and the server **zero-padding** z > nz | exact match / zero padding detected |
| Raw data (live) | 1 | Probe block: names, coordinates, finite values, no zero planes | — |
| Weights | 8 | x/z weights equal [1,−8,0,8,−1]/12h and [−1,16,−30,16,−1]/12h²; y Fornberg weights equal the original Vandermonde weights; moment conditions hold for k = 0…4 | ≤ 1.1e-15 |
| Convergence | 8 | Measured order (first / second derivative): centred uniform 4.00 / 4.00; stretched centred 3.99 / 4.01; one-sided 3.93–3.97 / 2.93–2.97 (theory 4 / 3) | thresholds 3.7 / 2.7 |
| Pipeline (polynomial) | 5 | All 12 outputs are exact for polynomials of degree ≤ 4 on the production geometry, the active plan, 3 non-contiguous y-planes and both one-sided ends | ≤ 2.2e-12 rel. |
| Analytic functions | 4 | x⁴ + z⁴: exact to float64 round-off. sin x + y³ + cos z: equals the predicted discrete derivative to 1.6e-12; truncation 2.41e-4 vs theory 2.43e-4 | — |
| Periodic z | 5 | Through a **simulated zero-padding server**: regions at the lower seam, the upper seam, mid-domain and a single node at z = 0 are correct, and all requests stay inside [1, nz]. The original request pattern is detected as invalid | ≤ 6.2e-5 rel. (float32 input; threshold 2e-4) |
| Tensor algebra | 10 | S symmetric, Ω antisymmetric, S + Ω = A, Ω ↔ ω, ‖Ω‖² = ½\|ω\|², Q = −½A_ijA_ji, div = tr A; solid-body rotation, pure strain and simple shear give the analytic Q | ≤ 6e-14 |
| **JHTDB reference (live)** | 8 | Local derivatives vs server `fd4noint` at 24 nodes (19 adjacent to the periodic seam or the region edge), at t = 400.0 | see §4 |
| Legacy equivalence | 4 | The new code equals the transcribed original formulas on identical input | ≤ 5.9e-10 (the original's 8-digit dx/dz) |
| Reliability | 6 | Error classification; backoff sequence; permanent errors not retried; gives up after max_retries+1; HTTP 400 aborts at once; persistent 503 aborts after retries | — |
| Security | 2 | Token redacted from error messages and from URL parameters | — |
| Checkpointing | 8 | Simulated crash between writes: bitmaps correct, resume re-downloads only incomplete snapshots, raw-only snapshots recomputed offline, result **bit-identical** to an uninterrupted run, re-run is a no-op, incompatible and foreign files refused unchanged, keep_raw = False gives identical products. **Live**: re-running the completed extraction made 0 requests | exact |
| Integrity (live output) | 13 | 4/4 snapshots complete; coordinates and time correct; no NaN or zero planes; tensor identities in the stored float32 data; stored velocity equals the raw store exactly | ≤ 6.8e-8 |

Run D also hit **two transient HTTP 500s** from JHTDB, and both were retried automatically and recovered (see the run log). This is live evidence that the retry layer works.

## 2 · Failed tests

**None in the final code.** The three failures in run A were defects in the *tests*, not in the pipeline. They were diagnosed before changing anything:

1. *One-sided convergence, first and second derivative (2 tests).* The h range was too coarse for the larger error constant of one-sided stencils. A standalone study showed that the slopes approach 4 and 3 at finer h, so the one-sided cases now use 7 refinement levels. The thresholds were not loosened.
2. *Periodic single node at z = 0.* The error was normalised by the local prediction, and that is exactly 0 there because sin(0) = 0, which gave a metric of 1e285. The test now normalises by the analytic derivative amplitude.

## 3 · Tests not executed

| test | why |
|---|---|
| Full 400-snapshot extraction (66 × 1 × 65, t = 400–499.75) | Needs the user's personal token; about 235 k points per request exceeds the testing-token limit |
| Download benchmark at batch sizes 5 and 10 on the production region | Same reason. Run D benchmarked sizes 1, 2 and 4 on the smoke region only (single samples, 4.6–8.5 s per snapshot, dominated by server latency) |
| Integrity checks and visualisations on the production output | Depend on the full extraction |
| Legacy-file diagnosis on the real `TBL_integrated_finepatch.h5` | File not present on this machine; tested on a synthetic file only (run E) |
| Physical time > 400.75 | Only t = 400.0–400.75 was downloaded |

## 4 · Methods compared with JHTDB (`fd4noint`, run D, 24 nodes, t = 400.0)

| quantity | max\|ref\| | max abs error | max error / scale | seam rows max/scale | threshold |
|---|---|---|---|---|---|
| ∂(u,v,w)/∂x | 0.424 | 2.4e-8 | 5.6e-8 | 5.6e-8 | 1e-5 |
| ∂(u,v,w)/∂y | 1.18 | 4.0e-7 | 3.4e-7 | 3.4e-7 | 1e-5 |
| ∂(u,v,w)/∂z | 1.21 | 1.7e-7 | 1.4e-7 | 1.4e-7 | 1e-5 |
| ∂²/∂x² | 1.22 | 1.1e-7 | 9.3e-8 | 9.3e-8 | 1e-5 |
| **∂²/∂y²** | 8.78 | 5.0e-4 | **5.6e-5** | 5.6e-5 | 1e-3 |
| ∂²/∂z² | 10.1 | 6.5e-6 | 6.4e-7 | 6.4e-7 | 1e-5 |
| ∇²u | 19.8 | 5.0e-4 | 2.5e-5 | 2.5e-5 | 1e-3 |
| ∇p | 0.0335 | 1.7e-8 | 5.0e-7 | 5.0e-7 | 1e-5 |

- Everything except ∂²/∂y² agrees with the server to the level of float32 input. The **periodic-seam rows** agree as well as the interior, which directly confirms that the two-request seam fix works.
- On the same nodes, |∇·u|/‖∇u‖_F has a median of 2.78e-2 from the **server's** gradients and 2.78e-2 from the local ones. The non-zero divergence therefore belongs to the data and the differencing, not to this implementation.
- An earlier development probe (49 nodes) gave the same picture: 1e-7 for everything except ∂²/∂y², which was 8e-5.

## 5 · Methods validated analytically only

These were not compared with JHTDB:

- one-sided stencils at x and y domain ends (not used in the production region);
- multiple, non-contiguous y-planes;
- the derived quantities S, Ω, ω, |ω|, Q, |u| and divergence (pure algebra on A, verified by identities, linear flows and stored-data consistency);
- the upper periodic seam (k = nz−1), which was tested only against the simulated server.

## 6 · Performance, precision and storage (measured)

| item | measurement |
|---|---|
| Processing, 10 production-size snapshots | 12.3 ms for the original's 4 quantities (2.2× faster than the transcribed original at 26.7 ms); 26.6 ms for all 12 outputs. Negligible next to the network |
| Peak RAM, processing one batch of 10 | 25.6 MB (tracemalloc). Estimated JSON-parsing peak for a production batch is about 87 MB (calibrated at 114 bytes per value) |
| Live smoke extraction | 4 snapshots in 44 s: HTTP 22 s, parse 0.1 s, compute 0.002 s, HDF5 0.13 s, pauses/backoff 22 s |
| float32 vs float64 | Storing float32: about 4e-8 of scale. Computing in float32: up to 2.5e-7 (Q). Truncation proxy (5- vs 3-node): median 3.4e-3. Decision: compute float64, store float32 |
| HDF5 compression | Real velocity plane: gzip-1+shuffle 1.17×, gzip-4 1.19×, lzf 1.10×. Synthetic data overstate this (1.33×). Write cost is milliseconds per batch. Default: gzip-1 + shuffle, 10 snapshots per chunk |
| Full-run estimate | About 155 MB raw and 302 MB products (uncompressed); about 25 min of download. The duration is an **unverified** estimate taken from the original notebook's logged timings |

## 7 · Remaining uncertainties

1. **∂²/∂y² stencil** differs from JHTDB's by about 6e-5 of scale. The server formula is undocumented; the 5-point stencil is the closest of those tried.
2. **z period**: 240 vs nz·dz = 240.117. This affects only coordinate labels across the seam, not derivatives, which match the server across the seam.
3. **Server behaviour** (zero padding, ts ↔ t shift) was observed on 2026-12-07 with the testing token. Both are re-checked at the start of every run, and the run stops if the time mapping changes.
4. **Production-scale behaviour** (personal-token limits, timeouts for about 235 k-point requests, real throughput at batch size 10) has not been tested. Run the Section 11 benchmark first with `TBL_EXECUTE_EXTRACTION=0`.
5. JHTDB metadata is loaded from an unpinned GitHub branch. Its SHA-256 (`775c481c6a52…` today) is recorded in every output so that changes can be detected.
