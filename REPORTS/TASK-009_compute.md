# TASK-009 · Reconcile GPU time for verification, training, evaluations and spatial maps

## Reconcile GPU time for verification, training, evaluations and spatial maps · 2026-12-18T10:19:47Z

The paired verifier study used 5.893 GPU-hours. The matched MedGemma training and clinical evaluations used 27.623 GPU-hours, and collection of the spatial maps used 0.272 GPU-hours. Total allocation was 33.788 GPU-hours on eight cards, with another 301.7 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled.

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| d7_t009_verifier_q9 | paired verification | 34380 | 1420.356 | 3.156 | 24.205 | 93.531 | 92.009 | 95.081 | 24.254 | 56.102 | 100.000 |
| d7_t009_verifier_mg4 | paired verification | 34380 | 1231.575 | 2.737 | 27.915 | 88.784 | 87.270 | 90.844 | 12.753 | 59.764 | 100.000 |
| mg4_occlusion_acl_v2 | train | 153600 | 6743.322 | 14.985 | 22.778 | 73.743 | 60.014 | 87.379 | 41.042 | 1136.591 | 100.000 |
| mg4_occlusion_acl_v2 | first answers | 78302 | 1010.942 | 2.247 | 77.454 | 67.524 | 66.280 | 68.801 | 47.324 | 131.325 | 100.000 |
| mg4_valor_acl_v2 | train | 153600 | 3865.216 | 8.589 | 39.739 | 74.237 | 68.514 | 79.571 | 41.042 | 517.509 | 100.000 |
| mg4_valor_acl_v2 | first answers | 78302 | 810.823 | 1.802 | 96.571 | 66.646 | 65.284 | 68.555 | 46.988 | 122.332 | 100.000 |
| d7_t009_maps | spatial queries | 30678 | 122.349 | 0.272 | 250.741 | 2.874 | 1.708 | 4.032 | 2.219 | 108.918 | 100.000 |

Verification units count different questions, each scored with both signs, both SFT prompts and both intervention directions. Spatial units count queries on each editor including the control concept. Training units count continuations. Clinical units count original direct and structured generations. Each failed structured parse that received a constrained retry remains an error in the primary panel. All in-job work including startup and shutdown is billed. All map and verifier jobs include both families. The archived DermLIP cosine scores add no new accelerator time. Discarded attempts contributed 0.0 seconds. Host-side score aggregation, paired intervals, figure generation and reports have no GPU allocation.

Hardware utilization integrates the last observation over the covered time on each card. Gaps longer than 30 seconds remain uncovered. Independent ten-second samples supplement gaps above three seconds. The minimum and maximum columns compare average utilization across cards. Mean zero seconds is the average duration with reported utilization of zero per card. The [full utilization audit](TASK-009_gpu.md) includes transitions.

Resource record SHA-256 c6da5da279072a470da5a6c06bd24fc870a60d19573e2b9d74320ad45b3b4a1a.
