# Audit of `TBL_data_download.ipynb` and redesign as `TBL_data_pipeline_v2.ipynb`

*Audit date: 2026-12-07 · givernylocal 3.6.4 · dataset `transition_bl`*

Server behaviour was checked against JHTDB on 2026-12-07 using the **public testing token**, with small requests only. The full 400-snapshot extraction has **not** been run (see §6). The original notebook was read and its formulas transcribed, but it was **not re-run**.

---

## 1 · Summary

| # | Severity | Finding | Status in v2 |
|---|---|---|---|
| 1 | **Critical** | The periodic z halo was requested as API z = [2047, 2115]. JHTDB does **not** wrap periodic z in `getCutout`: indices above nz = 2048 come back as **exact zeros**. So 67 of the 69 z-planes in every download were zero, every output node lies in those planes, and **all velocity, pressure and derivative values written by the original notebook are 0**. | Fixed. The z halo is split into two requests (native 2046–2047 and 0–66). Every block is checked for all-zero planes, and the original request pattern is detected and rejected (test F4). |
| 2 | **High** | Time labels are off by two frames (0.5 time units). The notebook requested `ts` 1599… and labelled them t = 400.0…, but `getCutout` frame `ts` is t = (ts−1)·Δt, so ts = 1599 is t = 399.5. Verified by matching `getCutout` against `getData(t)`, and consistent with the metadata `timeIndexShift: {getcutout: -1}`. | Fixed. t = 400.0 → ts = 1601. The mapping is re-checked against `getData` at run time and the notebook stops if it does not hold. |
| 3 | High | No retries. One HTTP 500 stops the run, and transient 500s are common: three occurred during the two online smoke runs of v2 (each about 20 small requests). | Retries with exponential backoff and jitter for 429/500/502/503/504, timeouts and connection errors. Permanent errors (4xx, size limits, data validation) fail immediately. |
| 4 | High | Resume checked only dataset shapes, so a file from a different region or time window could be silently "resumed". | Each store carries a SHA-256 signature of its full configuration plus the JHTDB metadata hash. A mismatched or foreign file raises `IncompatibleStoreError` and is left untouched. |
| 5 | Medium | Raw halo blocks were discarded. Any later change to the numerics meant downloading everything again. | A separate raw store holds the native-grid halo blocks. Products are recomputed from it offline, with no requests. |
| 6 | Medium | Shapes and crops were hard-coded (`velocity.shape == (69, 5, 70, 3)`, fixed slices). Any region change required hand-edits and risked off-by-one errors. | Halo, request segments, crops and stencils are all derived from the region and `stencil_half_width` by one planner (`build_cutout_plan`), checked by 31 bookkeeping tests. |
| 7 | Medium | givernylocal puts the token **in the request URL**, so it can appear in exception text and tracebacks. | `SecretRedactor` filters the token from every log line and from every error message raised by the request layer. Tested. |
| 8 | Low | JHTDB metadata (grid and operator definitions) is fetched from the GitHub `main` branch at run time and is not version-pinned. | A metadata snapshot is saved and its SHA-256 stored in both HDF5 files and the reproducibility record. |
| 9 | Low | Constants dx, dz and x0 were hard-coded to about 8 digits. | Taken from metadata. Differences are tiny (relative 1e-7 or less) and listed in Section 7 of the notebook. |
| 10 | Info | The finite-difference formulas (uniform x/z, Vandermonde y-weights) were **correct**. | Kept. New code matches the transcribed original to 6e-10 on the same input, which is the size of its 8-digit constants (test "Legacy equivalence"). |
| 11 | Info | The token was read with `getpass` and was not hard-coded. | Kept, with `JHTDB_AUTH_TOKEN` as the preferred non-interactive source. |

### Consequence for existing data

Any `TBL_integrated_finepatch.h5` written by the original notebook should be treated as **invalid**. Its velocity is identically zero (finding 1) and its time axis is shifted (finding 2). Section 20 of v2 checks for this if `TBL_LEGACY_FILE` points to the file. No legacy file was found on this machine (default path `~/JHTDB_project/local_cutouts/`), so that check has **not** been run on real legacy output. The conclusion comes from re-issuing the original request pattern on 2026-12-07 and from the original notebook's own test cell, which returned 0.0 at z = 2049.

---

## 2 · Verified API facts (givernylocal 3.6.4, read from source and probed)

| Fact | How established |
|---|---|
| `getCutout(cube, var, xyzt_axes_ranges, xyzt_strides)` uses 1-based inclusive ranges, sends one HTTP GET per call and returns xarray in (z, y, x, c) order, float32. | Source code + probe |
| Out-of-range z (> nz) returns zeros, not periodic data. A negative z start gives HTTP 500. | Probe |
| Cutout frame `ts` ↔ t = (ts − 1)·0.25. | Probe (getData comparison) + metadata `timeIndexShift` |
| The token is a URL query parameter. HTTP errors become a plain `Exception("HTTP Error <code>…")` with no status attribute. | Source code |
| Returned coordinates are float32-rounded (about 1e-6 relative). | Probe |
| The testing token allows at most 4096 points per request. | Metadata + v2 size guard |
| `getData(…, "fd4noint", "gradient"/"hessian"/"laplacian")` exists for velocity and pressure in `transition_bl`. | Metadata + probe |

---

## 3 · Numerical methods (v2)

- **Stencils.** Five-point stencils with weights from Fornberg's algorithm.
  - x and z (uniform): reduce exactly to [1, −8, 0, 8, −1]/(12h) and [−1, 16, −30, 16, −1]/(12h²). Fourth order, verified.
  - y (stretched, ratio 1.007–1.022): node-specific weights on nodes j−2…j+2. They equal the original Vandermonde weights to 1e-15. Fourth order for first derivatives and about fourth order for second derivatives on this smooth grid (formally ≥ 3rd).
  - Near non-periodic domain ends the stencil shifts to stay inside the domain: fourth-order one-sided first derivatives, third-order second derivatives. This is not used in the default region.
- **Periodic z.** Done in unwrapped index space. The halo across the seam is fetched as separate in-range requests and stitched, and seam coordinates are unwrapped by whole periods.
- **Tensor convention.** A[..., i, j] = ∂u_i/∂x_j, with S = ½(A + Aᵀ), Ω = ½(A − Aᵀ), ω = ∇×u, and
  Q = ½(‖Ω‖²_F − ‖S‖²_F) = −½ A_ij A_ji (identity tested).
- **Precision.** Computation is in float64 and storage in float32. The measured float32 storage error is about 4e-8 of scale, roughly 10⁵ times smaller than the truncation error (5-node vs 3-node difference: median 3e-3).
- **Divergence** is stored as a diagnostic. It is *not* expected to be zero: on real data the median |∇·u|/‖∇u‖_F is 2–3 %, and the **server's own fd4noint gradients give the same value at the same nodes**. This level therefore belongs to the stored data and collocated fourth-order differencing, not to this implementation.

---

## 4 · Known differences from server-side operators

- First derivatives (x, y, z), ∇p, ∂²/∂x² and ∂²/∂z² match JHTDB `fd4noint` to 1e-7 of scale or better.
- **∂²/∂y² differs by about 6e-5 of scale**, and the Laplacian by about 3e-5. Several alternatives were tried (3- and 4-point stencils, different node sets, a uniform-grid formula), and the 5-point Fornberg/Vandermonde stencil was by far the closest. The server's exact nonuniform second-derivative formula is not documented. This difference is **unresolved but small**: about 100 times below the 5-node vs 3-node truncation level. The acceptance threshold is 1e-3.

---

## 5 · Unresolved assumptions

1. **z period.** The metadata gives `zlims.upper = 240` and dz = 0.117244748 = 240/2047, which places node 2047 at z = 240. A periodic grid would usually have Lz = nz·dz = 240.117. v2 uses the uniform spacing dz across the seam, and the seam derivatives match the server to 1e-7, so the *index* treatment is right. Whether the physical period is 240 or 240.117 has not been confirmed with JHTDB. It affects only coordinate labels across the seam, not derivatives.
2. **Server behaviour over time.** Zero padding, the ts↔t shift and the operator definitions were observed on 2026-12-07 with the testing token. v2 re-checks the first two at the start of every run.
3. **Full-token behaviour.** Production-size requests (about 235 k points × 3 components per batch of 10) were not tested. The duration estimate (about 25 min) comes from timings logged by the original notebook, not from a measurement made here.
4. **The ∂²/∂y² stencil on the server** (§4).

---

## 6 · What was and was not executed

| Execution | Result |
|---|---|
| Offline run (smoke config, no requests) | 87 passed, 3 failed, 8 skipped. The failures were in the tests themselves and have been fixed (see the validation report). |
| Offline run (full production config, no requests) | 90 passed, 0 failed, 8 skipped (network-dependent tests skipped) |
| **Online smoke run** (testing token, 5 × 1 × 6 region, 4 snapshots, real JHTDB data) | **116 passed, 0 failed, 0 skipped, 2 info** |
| Full extraction (400 snapshots, personal token) | **Not executed.** It needs the user's personal token. |
| Legacy-file diagnosis on real legacy output | **Not executed** (file not present) |
