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

## Measure final compute and the cost of nested vote verification · 2026-12-17T20:20:45Z

The final compute review covers 8 completed policies. The eight-card guarded jobs spanned 15.567 node-hours or 124.534 allocated GPU-hours. The time between those jobs was 1929.76 s. The least covered card and stage had 100.000% measurement coverage.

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
| q9_cvc_acl_v4_s2028 | train | 153600 | 5995.22 | 13.32 | 25.62 | 85.20 | 82.03 | 88.22 | 598.22 | 44.44 | 100.00% |
| q9_cvc_acl_v4_s2028 | first answers | 78302 | 780.54 | 1.73 | 100.32 | 82.73 | 81.88 | 83.33 | 109.25 | 45.16 | 100.00% |
| q9_cvc_acl_v4_s2029 | train | 153600 | 5988.26 | 13.31 | 25.65 | 84.98 | 81.34 | 87.58 | 611.28 | 44.41 | 100.00% |
| q9_cvc_acl_v4_s2029 | first answers | 78302 | 780.39 | 1.73 | 100.34 | 82.59 | 81.32 | 83.32 | 110.25 | 44.97 | 100.00% |
| q9_cvc_nogate_acl_v4 | train | 153600 | 5764.15 | 12.81 | 26.65 | 83.42 | 80.58 | 86.22 | 677.74 | 44.41 | 100.00% |
| q9_cvc_nogate_acl_v4 | first answers | 78302 | 1028.23 | 2.28 | 76.15 | 65.11 | 63.98 | 65.83 | 311.24 | 45.34 | 100.00% |
| q9_cvc_norisk_acl_v4 | train | 153600 | 6517.96 | 14.48 | 23.57 | 80.44 | 77.12 | 83.25 | 949.27 | 44.44 | 100.00% |
| q9_cvc_norisk_acl_v4 | first answers | 78302 | 787.83 | 1.75 | 99.39 | 82.16 | 81.47 | 82.95 | 113.99 | 45.34 | 100.00% |
| q9_outcome_acl_v4_s2028 | train | 153600 | 4476.89 | 9.95 | 34.31 | 86.62 | 84.93 | 87.53 | 408.25 | 44.39 | 100.00% |
| q9_outcome_acl_v4_s2028 | first answers | 78302 | 756.23 | 1.68 | 103.54 | 82.21 | 80.72 | 83.28 | 110.05 | 44.97 | 100.00% |
| q9_outcome_acl_v4_s2029 | train | 153600 | 4479.38 | 9.95 | 34.29 | 86.87 | 85.32 | 88.16 | 402.49 | 44.38 | 100.00% |
| q9_outcome_acl_v4_s2029 | first answers | 78302 | 764.03 | 1.70 | 102.49 | 81.35 | 79.93 | 82.25 | 116.85 | 45.14 | 100.00% |

Training units count retained rollouts. Failed guard time is charged once without adding discarded examples to the numerator. First answers count both prompt styles. Draws and intervention checks count candidates. Units per second use whole-node wall time, including loading, checkpointing, internal validation and shutdown. Zero seconds per card reports the mean duration sampled at zero activity. Low card and high card summarize the per-card time averages over each job. Peak memory is the largest sampled device memory usage. Utilization is the time spent with GPU activity, and is distinct from memory allocation and accelerator throughput.

For the interrupted nogate clinical evaluation, the archived guard started at 17:49:24.912 UTC. All eight devices were still active at the final common sampling boundary at 17:59:22.636 UTC. We count that first interval as a lower bound, resume accounting at 18:05:46.423 UTC and count the 78,302 answers only once. No time between the last common reading and relaunch is charged to a GPU job. Each interval was clipped to its recorded job boundaries. Gaps longer than thirty seconds in both monitors receive no credit. The rolling-utilization report additionally includes inter-job transitions and CPU work. Full-node durations are not multiplied again by the number of workers.

Failed attempts account for 344.227 seconds or 0.7649 GPU-hours of the total. The failed norisk guard stopped before the first snapshot. The remaining rank before manual cleanup belongs to the between-job interval in the raw monitor. Local aggregate SHA-256 fdb1b8a66c82cda5ffca7848974d8b7891ec6c2e0c2da8b52fc37a27a97c8915.

### Intermediate utilization during q9_cvc_norisk_acl_v4

These overlapping windows end at 2026-12-17 19:22:55 UTC, after update 331. The complete trailing hour includes loading if it falls within that interval. The last two rows start at the recorded checkpoint timestamps. Each device column reports percent activity and coverage is the minimum across cards. These durations are already counted in the final totals.

| Interval | Seconds | Coverage % | Mean % | GPU 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Latest guard to cutoff | 3606.1 | 100.00 | 81.93 | 77.3 | 78.8 | 78.4 | 79.2 | 84.4 | 85.4 | 86.1 | 85.7 |
| Last hour to cutoff | 3600.0 | 100.00 | 82.06 | 77.5 | 79.0 | 78.5 | 79.3 | 84.6 | 85.6 | 86.3 | 85.8 |
| Including prior failed guards | 3950.3 | 100.00 | 76.24 | 72.6 | 74.0 | 73.5 | 74.5 | 77.9 | 78.8 | 79.9 | 78.8 |
| After step 3 | 3279.0 | 100.00 | 87.94 | 82.1 | 83.7 | 83.5 | 83.9 | 91.6 | 92.6 | 93.1 | 93.0 |
| After step 200 | 1222.0 | 100.00 | 89.48 | 84.3 | 86.8 | 85.9 | 85.6 | 92.8 | 92.9 | 93.6 | 94.1 |

Local interval audit SHA-256 1498f517e2ead32254ae01f6a3baae30390440a4229e865fcddfd64072480f8d.
