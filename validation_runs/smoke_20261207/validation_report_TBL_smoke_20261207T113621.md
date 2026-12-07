# Validation report — run 20261207T113621 (smoke)

PASS 116 · FAIL 0 · SKIPPED 0 · INFO 2

| status | category | test | metric | threshold | details |
|---|---|---|---|---|---|
| PASS | Index bookkeeping | x: dl contiguous (unwrapped) |  |  |  |
| PASS | Index bookkeeping | x: dl_native == dl_unwrapped mod n |  |  |  |
| PASS | Index bookkeeping | x: no duplicated native nodes |  |  |  |
| PASS | Index bookkeeping | x: dl_native within [0, n) |  |  |  |
| PASS | Index bookkeeping | x: out_local maps to out_native |  |  |  |
| PASS | Index bookkeeping | x: stencils inside block |  |  |  |
| PASS | Index bookkeeping | x: coords == native coords |  |  |  |
| PASS | Index bookkeeping | x: segments consistent |  |  |  |
| PASS | Index bookkeeping | x: segments cover block exactly once |  |  |  |
| PASS | Index bookkeeping | x: sum(w1)=0, sum(w2)=0 |  |  |  |
| PASS | Index bookkeeping | y: dl contiguous (unwrapped) |  |  |  |
| PASS | Index bookkeeping | y: dl_native == dl_unwrapped mod n |  |  |  |
| PASS | Index bookkeeping | y: no duplicated native nodes |  |  |  |
| PASS | Index bookkeeping | y: dl_native within [0, n) |  |  |  |
| PASS | Index bookkeeping | y: out_local maps to out_native |  |  |  |
| PASS | Index bookkeeping | y: stencils inside block |  |  |  |
| PASS | Index bookkeeping | y: coords == native coords |  |  |  |
| PASS | Index bookkeeping | y: segments consistent |  |  |  |
| PASS | Index bookkeeping | y: segments cover block exactly once |  |  |  |
| PASS | Index bookkeeping | y: sum(w1)=0, sum(w2)=0 |  |  |  |
| PASS | Index bookkeeping | z: dl contiguous (unwrapped) |  |  |  |
| PASS | Index bookkeeping | z: dl_native == dl_unwrapped mod n |  |  |  |
| PASS | Index bookkeeping | z: no duplicated native nodes |  |  |  |
| PASS | Index bookkeeping | z: dl_native within [0, n) |  |  |  |
| PASS | Index bookkeeping | z: out_local maps to out_native |  |  |  |
| PASS | Index bookkeeping | z: stencils inside block |  |  |  |
| PASS | Index bookkeeping | z: coords == native coords + whole periods |  |  |  |
| PASS | Index bookkeeping | z: unwrapped spacing continuous |  |  |  |
| PASS | Index bookkeeping | z: segments consistent |  |  |  |
| PASS | Index bookkeeping | z: segments cover block exactly once |  |  |  |
| PASS | Index bookkeeping | z: sum(w1)=0, sum(w2)=0 |  |  |  |
| PASS | API conventions | returned coordinates |  |  | server (400.15695, 0.505992, 0.234490) vs grid (400.15695, 0.505992, 0.234489) |
| PASS | API conventions | time mapping t=(ts-1)*dt |  |  | getData(t=400.0) equals cutout ts=[1601]; expected [1601] |
| PASS | API conventions | periodic z behaviour |  |  | server ZERO-PADS z indices > nz (no periodic wrap) -> split requests are required (implemented) |
| PASS | Raw data | probe block passed validation (coords, names, no zero planes, finite) |  |  |  |
| PASS | Weights | x centred w1 == [1,-8,0,8,-1]/(12dx) | 1.110e-16 | 1.0e-12 |  |
| PASS | Weights | x centred w2 == [-1,16,-30,16,-1]/(12dx^2) | 5.921e-17 | 1.0e-12 |  |
| PASS | Weights | z centred w1 == [1,-8,0,8,-1]/(12dz) | 0.000e+00 | 1.0e-12 |  |
| PASS | Weights | y Fornberg == original Vandermonde (d=1) | 1.067e-15 | 1.0e-08 |  |
| PASS | Weights | y moment conditions sum w (y-y0)^k = k! delta(k,1), k=0..4 | 3.013e-16 | 1.0e-09 |  |
| PASS | Weights | y Fornberg == original Vandermonde (d=2) | 8.050e-16 | 1.0e-08 |  |
| PASS | Weights | y moment conditions sum w (y-y0)^k = k! delta(k,2), k=0..4 | 8.882e-16 | 1.0e-09 |  |
| PASS | Weights | y stencil centred on output node (nodes j-2..j+2) |  |  | nodes [41, 42, 43, 44, 45], y0=0.505992223329912 |
| PASS | Convergence | uniform centred: first-derivative order | 3.999e+00 | 3.7e+00 |  |
| PASS | Convergence | uniform centred: second-derivative order | 3.999e+00 | 3.7e+00 |  |
| PASS | Convergence | uniform one-sided (0..4): first-derivative order | 3.925e+00 | 3.7e+00 |  |
| PASS | Convergence | uniform one-sided (0..4): second-derivative order | 2.929e+00 | 2.7e+00 |  |
| PASS | Convergence | uniform one-sided (-1..3): first-derivative order | 3.965e+00 | 3.7e+00 |  |
| PASS | Convergence | uniform one-sided (-1..3): second-derivative order | 2.973e+00 | 2.7e+00 |  |
| PASS | Convergence | smoothly stretched centred: first-derivative order | 3.989e+00 | 3.7e+00 |  |
| PASS | Convergence | smoothly stretched centred: second-derivative order | 4.006e+00 | 2.7e+00 |  |
| PASS | Pipeline (polynomial) | production geometry (unwrapped z halo coords): all 12 outputs exact for degree<=4 polynomials | 1.492e-14 | 1.0e-09 |  |
| PASS | Pipeline (polynomial) | active plan (smoke): all 12 outputs exact for degree<=4 polynomials | 1.397e-14 | 1.0e-09 |  |
| PASS | Pipeline (polynomial) | three non-contiguous y planes: all 12 outputs exact for degree<=4 polynomials | 2.202e-13 | 1.0e-09 |  |
| PASS | Analytic functions | f = x^4 + z^4: df/dx exact up to float64 round-off | 4.169e-05 | 4.4e-04 | (absolute error vs. round-off bound) |
| PASS | Analytic functions | f = x^4 + z^4: df/dz exact up to float64 round-off | 5.799e-05 | 3.5e-04 | (absolute error vs. round-off bound) |
| PASS | Analytic functions | f = x^4 + z^4: d2f/dx2 + d2f/dz2 exact up to float64 round-off | 8.607e-02 | 4.8e-01 | (absolute error vs. round-off bound) |
| PASS | Analytic functions | f = sin x + y^3 + cos z: equals predicted discrete derivatives | 1.633e-12 | 1.0e-09 |  |
| PASS | Periodic z | region at lower seam z=0 (production): output == discrete-derivative prediction, all requests inside [1, nz] | 6.213e-05 | 2.0e-04 | segments [(2046, 2047, 0), (0, 66, 2)], 4 requests |
| PASS | Periodic z | region ending at upper seam (k = nz-1): output == discrete-derivative prediction, all requests inside [1, nz] | 6.213e-05 | 2.0e-04 | segments [(1981, 2047, 0), (0, 1, 67)], 4 requests |
| PASS | Periodic z | mid-domain region (no wrap): output == discrete-derivative prediction, all requests inside [1, nz] | 6.150e-05 | 2.0e-04 | segments [(998, 1066, 0)], 2 requests |
| PASS | Periodic z | single node at z=0: output == discrete-derivative prediction, all requests inside [1, nz] | 3.819e-05 | 2.0e-04 | segments [(2046, 2047, 0), (0, 2, 2)], 4 requests |
| PASS | Periodic z | original z-range [2047, 2115] (zero padded) is rejected |  |  | velocity: 67 all-zero z-plane(s) (first at local z index 2, time slot 0); this is server zero padding of an ou |
| PASS | Pipeline (polynomial) | one-sided: x start / wall-adjacent y: all 12 outputs exact for degree<=4 polynomials | 2.023e-14 | 1.0e-09 |  |
| PASS | Pipeline (polynomial) | one-sided: x end / top y: all 12 outputs exact for degree<=4 polynomials | 2.249e-12 | 1.0e-09 |  |
| PASS | Tensor algebra | S symmetric (exact) |  |  |  |
| PASS | Tensor algebra | Omega antisymmetric (exact) |  |  |  |
| PASS | Tensor algebra | S + Omega == A | 1.333e-16 | 1.0e-15 |  |
| PASS | Tensor algebra | Omega_ij == -1/2 eps_ijk omega_k |  |  |  |
| PASS | Tensor algebra | ||Omega||^2 == |omega|^2 / 2 |  |  |  |
| PASS | Tensor algebra | Q == -1/2 A_ij A_ji | 2.392e-16 | 1.0e-13 |  |
| PASS | Tensor algebra | divergence == trace(A) |  |  |  |
| PASS | Tensor algebra | linear flow, solid-body rotation (Q = Omega0^2) | 6.251e-14 | 1.0e-10 |  |
| PASS | Tensor algebra | linear flow, planar pure strain (Q = -a^2) | 1.149e-14 | 1.0e-10 |  |
| PASS | Tensor algebra | linear flow, simple shear (Q = 0) | 0.000e+00 | 1.0e-10 |  |
| INFO | JHTDB reference | |div u| / ||grad u||_F from SERVER gradients (same nodes) | 2.782e-02 |  | median; local median 2.78e-02 -> the divergence level is a property of the stored data + 4th-order collocated differencing, not of this implementation |
| PASS | JHTDB reference | d(u,v,w)/dx vs server fd4noint | 5.582e-08 | 1.0e-05 |  |
| PASS | JHTDB reference | d(u,v,w)/dy vs server fd4noint | 3.383e-07 | 1.0e-05 |  |
| PASS | JHTDB reference | d(u,v,w)/dz vs server fd4noint | 1.432e-07 | 1.0e-05 |  |
| PASS | JHTDB reference | d2(u,v,w)/dx2 vs server fd4noint | 9.346e-08 | 1.0e-05 |  |
| PASS | JHTDB reference | d2(u,v,w)/dy2 vs server fd4noint | 5.649e-05 | 1.0e-03 |  |
| PASS | JHTDB reference | d2(u,v,w)/dz2 vs server fd4noint | 6.443e-07 | 1.0e-05 |  |
| PASS | JHTDB reference | laplacian(u,v,w) vs server fd4noint | 2.528e-05 | 1.0e-03 |  |
| PASS | JHTDB reference | grad p vs server fd4noint | 5.019e-07 | 1.0e-05 |  |
| PASS | Legacy equivalence | velocity: new == original formulas on identical input | 0.000e+00 | 1.0e-08 | (differences = original's hard-coded dx/dz digits and float rounding order) |
| PASS | Legacy equivalence | velocity_gradient: new == original formulas on identical input | 5.886e-10 | 1.0e-08 | (differences = original's hard-coded dx/dz digits and float rounding order) |
| PASS | Legacy equivalence | pressure_gradient: new == original formulas on identical input | 4.863e-10 | 1.0e-08 | (differences = original's hard-coded dx/dz digits and float rounding order) |
| PASS | Legacy equivalence | velocity_laplacian: new == original formulas on identical input | 1.584e-10 | 1.0e-08 | (differences = original's hard-coded dx/dz digits and float rounding order) |
| PASS | Reliability | error classification (HTTP 429/5xx, timeouts, JSON retried; 4xx, limits, validation not) |  |  |  |
| PASS | Reliability | transient errors retried with capped exponential backoff |  |  | sleeps [1.0, 2.0, 3.0] |
| PASS | Reliability | permanent error not retried |  |  | 1 attempt(s) |
| PASS | Reliability | persistent transient error gives up after max_retries+1 attempts |  |  | 5 attempts |
| PASS | Security | token redacted from error messages |  |  |  |
| PASS | Security | generic token= URL parameter redacted |  |  |  |
| PASS | Checkpointing | crash: products marked only for the fully written batch, raw for both |  |  |  |
| PASS | Checkpointing | resume re-downloads only incomplete raw snapshots |  |  | new requests for ts [1607]; batch sources ['raw', 'download'] |
| PASS | Checkpointing | resumed products bit-identical to uninterrupted run (partial garbage overwritten) |  |  |  |
| PASS | Checkpointing | completed run: re-running does nothing |  |  |  |
| PASS | Checkpointing | incompatible configuration refused, file unchanged |  |  | test_raw.h5 was created with a different configuration (signature 146d48c1ee64 vs current 2a5bb3cf591f). Differences: ['download_native.z: f |
| PASS | Checkpointing | foreign/unsigned file refused |  |  |  |
| PASS | Reliability | permanent HTTP 400 aborts without retry |  |  | 1 request(s) |
| PASS | Reliability | persistent HTTP 503 aborts after retries |  |  | 4 request(s) |
| PASS | Checkpointing | keep_raw=False gives identical products |  |  |  |
| PASS | Checkpointing | live store: re-running a complete extraction makes no requests |  |  |  |
| PASS | Integrity | all snapshots complete |  |  | 4/4 |
| PASS | Integrity | coordinates and time axis match the configuration |  |  |  |
| PASS | Integrity | no NaN/Inf in completed snapshots |  |  |  |
| PASS | Integrity | no all-zero planes in stored velocity (original-notebook failure mode) |  |  | 0 zero planes |
| PASS | Integrity | strain tensor exactly symmetric | 0.000e+00 | 0.0e+00 |  |
| PASS | Integrity | rotation tensor exactly antisymmetric | 0.000e+00 | 0.0e+00 |  |
| PASS | Integrity | S + Omega == A (float32 rounding) | 3.890e-08 | 4.8e-07 |  |
| PASS | Integrity | vorticity consistent with A | 6.807e-08 | 4.8e-07 |  |
| PASS | Integrity | divergence == trace(A) | 1.459e-08 | 4.8e-07 |  |
| PASS | Integrity | Q consistent with stored S, Omega | 1.994e-08 | 4.8e-07 |  |
| PASS | Integrity | |u| consistent with u | 4.741e-08 | 4.8e-07 |  |
| PASS | Integrity | |omega| consistent with omega | 6.438e-08 | 4.8e-07 |  |
| PASS | Integrity | stored velocity == raw store values at output nodes (exact) | 0.000e+00 |  |  |
| INFO | Physical consistency | |div u| / ||grad u||_F | 2.284e-02 |  | median; mean 2.66e-02, 95th pct 6.37e-02, 99th pct 7.86e-02, max 8.08e-02 |
