# TASK-005 · Measure primary compute and the cost of nested vote verification

## Measure primary compute and the cost of nested vote verification · 2026-12-17T09:15:00Z

The primary compute review covers 2 completed policies. The eight-card guarded jobs spanned 4.978 node-hours or 39.825 allocated GPU-hours. The time between those jobs was 151.12 s. The least covered card and stage had 100.000% measurement coverage.

### Cost at sixteen sampled answers per question

| Run | Dev draws and checks (GPU h) | Test draws (GPU h) | Extra checks (GPU h) | Total test (GPU h) | Test cost ratio |
| --- | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 0.723 | 1.201 | 2.444 | 3.645 | 3.035 |
| q9_cvc_acl_v4 | 0.710 | 1.446 | 2.961 | 4.408 | 3.048 |

The same-policy majority and weighted decisions share the 17,840 sampled answers per model. The cost ratio compares end-to-end GPU jobs for all test draws and their interventions with the cost of generating those draws alone. The development work is separate. CPU voting, bootstraps, time between jobs and prior Outcome responses are excluded. All five budgets were replayed as prefixes. Shorter budgets have no separate measured runtime.

### Nonoverlapping jobs

| Run | Stage | Units | Wall s | GPU h | Units/s | Mean % | Low card % | High card % | Zero s/card | Peak GiB | Coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | train | 153600 | 5986.73 | 13.30 | 25.66 | 74.19 | 67.52 | 80.45 | 688.51 | 41.05 | 100.00% |
| mg4_cvc_acl_v4 | first answers | 78302 | 828.19 | 1.84 | 94.55 | 67.43 | 66.16 | 68.18 | 115.57 | 47.30 | 100.00% |
| mg4_cvc_acl_v4 | dev draws | 11152 | 197.14 | 0.44 | 56.57 | 38.54 | 36.85 | 39.96 | 97.79 | 41.27 | 100.00% |
| mg4_cvc_acl_v4 | dev checks | 11152 | 128.02 | 0.28 | 87.11 | 54.10 | 44.74 | 59.39 | 39.25 | 13.22 | 100.00% |
| mg4_cvc_acl_v4 | test draws | 17840 | 540.51 | 1.20 | 33.01 | 66.59 | 65.35 | 71.48 | 124.00 | 47.38 | 100.00% |
| mg4_cvc_acl_v4 | test checks | 17840 | 1099.71 | 2.44 | 16.22 | 81.71 | 78.26 | 89.28 | 116.03 | 14.10 | 100.00% |
| q9_cvc_acl_v4 | train | 153600 | 6058.22 | 13.46 | 25.35 | 84.13 | 80.84 | 86.64 | 669.42 | 44.39 | 100.00% |
| q9_cvc_acl_v4 | first answers | 78302 | 779.63 | 1.73 | 100.43 | 82.95 | 82.08 | 84.30 | 106.56 | 45.12 | 100.00% |
| q9_cvc_acl_v4 | dev draws | 11152 | 216.84 | 0.48 | 51.43 | 52.96 | 51.15 | 54.38 | 92.63 | 42.92 | 100.00% |
| q9_cvc_acl_v4 | dev checks | 11152 | 102.73 | 0.23 | 108.56 | 42.03 | 37.30 | 45.89 | 38.29 | 22.66 | 100.00% |
| q9_cvc_acl_v4 | test draws | 17840 | 650.77 | 1.45 | 27.41 | 82.49 | 81.95 | 83.36 | 98.63 | 44.40 | 100.00% |
| q9_cvc_acl_v4 | test checks | 17840 | 1332.63 | 2.96 | 13.39 | 87.00 | 82.56 | 92.26 | 119.20 | 23.76 | 100.00% |

Training units count completed rollouts. First answers count both prompt styles. Draws and intervention checks count candidates. Units per second use whole-node wall time, including loading, checkpointing, internal validation and shutdown. Zero seconds per card reports the mean duration sampled at zero activity. Low card and high card summarize the per-card time averages over each job. Peak memory is the largest sampled device memory usage. Utilization is the time spent with GPU activity, and is distinct from memory allocation and accelerator throughput.

Each interval was clipped to its recorded job boundaries. Gaps longer than thirty seconds in both monitors receive no credit. The rolling-utilization report additionally includes inter-job transitions and CPU work. Full-node durations are not multiplied again by the number of workers.

Local aggregate SHA-256 65a7d446ea20d9c7ddc42882ffe8a56aed6c85ba64554c1b32239981224c0f09.
