# TASK-007 · Measure full-node compute over the authorized v5 jobs

## Measure full-node compute over the authorized v5 jobs · 2026-12-18T00:20:03Z

The 2 trained policies used 3.847 node-hours, equivalent to 30.777 allocated GPU-hours on eight cards. Time between the measured jobs was 168.89 seconds. The least covered card and stage had 100.000% measurement coverage.

The registered workload condition did not pass. Neither voting nor component removals were run for v5.

### Nonoverlapping jobs

| Run | Stage | Units | Wall s | GPU h | Units/s | Mean % | Low card % | High card % | Zero s/card | Peak GiB | Coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v5 | train | 153600 | 6071.91 | 13.49 | 25.30 | 72.42 | 65.52 | 79.11 | 812.90 | 41.14 | 100.00% |
| mg4_cvc_acl_v5 | first answers | 78302 | 1000.87 | 2.22 | 78.23 | 55.92 | 55.02 | 56.62 | 294.63 | 47.34 | 100.00% |
| q9_cvc_acl_v5 | train | 153600 | 5997.37 | 13.33 | 25.61 | 85.16 | 81.73 | 88.01 | 606.78 | 44.42 | 100.00% |
| q9_cvc_acl_v5 | first answers | 78302 | 779.67 | 1.73 | 100.43 | 82.81 | 81.96 | 83.40 | 107.05 | 45.11 | 100.00% |

Training units count retained rollouts. First answers include both prompt styles. A stage's throughput uses whole-node wall time, including loading, checkpointing, internal validation and shutdown. The discarded attempts included in those durations account for 0.000 seconds or 0.0000 GPU-hours. Zero seconds per card is the mean sampled duration with no activity. Low and high card values are extrema across the eight time-weighted card averages. The reported peak is the largest sampled device memory usage.

Measurements are clipped to recorded job intervals. The independent ten-second stream contributes readings within gaps above three seconds in the one-second stream. Gaps above thirty seconds receive no credit. CPU work between guards is outside the allocated GPU total and appears in the separate rolling activity report. Job durations are counted once across the node. Aggregate SHA-256 25ae44ce9349d2b1f178ca28eba1e287defe003364f45707d0d2dc89fb92446f.

### MedGemma evaluation recovery

The original launcher ran for 858.33 seconds. Rank 1 needed a separate 831.11 seconds after a local port collision. They overlapped for 691.44 seconds. Their union, 998.00 seconds, accounts for 2.2178 allocated GPU-hours. The seven unaffected ranks retained their outputs. This partly successful launch is included in first answers and is counted separately from discarded attempts.

The total also includes a conservative 2.87 seconds of full-node allocation for the final guard, equivalent to 0.0064 GPU-hours. The workers exited after file validation without loading inference engines. Excluding this verification-only time, the four primary training and generation jobs used 30.7710 allocated GPU-hours. The [reconciliation log](TASK-007_reconciliation.md) records both source guard digests.

### Intermediate utilization during mg4_cvc_acl_v5

These overlapping windows end at 2026-12-17 23:18:31 UTC, after update 339. The complete trailing hour includes loading if it falls within that interval. The last two rows start at the recorded checkpoint timestamps. Each device column reports percent activity and coverage is the minimum across cards. These durations are already counted in the final totals.

| Interval | Seconds | Coverage % | Mean % | GPU 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Latest guard to cutoff | 3645.0 | 100.00 | 70.74 | 63.9 | 65.2 | 65.4 | 65.9 | 75.3 | 77.1 | 77.4 | 75.8 |
| Last hour to cutoff | 3600.0 | 100.00 | 71.63 | 64.7 | 66.0 | 66.2 | 66.7 | 76.3 | 78.1 | 78.4 | 76.7 |
| After step 3 | 3260.0 | 100.00 | 77.15 | 68.9 | 70.3 | 70.8 | 71.0 | 83.0 | 84.8 | 84.8 | 83.5 |
| After step 200 | 1265.0 | 100.00 | 77.93 | 68.4 | 70.7 | 71.9 | 70.1 | 84.3 | 86.6 | 85.6 | 85.8 |

Local interval audit SHA-256 9da555c49d628393168369ac6e92081919b7305d058d8adaa1de3eeee28556f2.

### Intermediate utilization during q9_cvc_acl_v5

These overlapping windows end at 2026-12-17 21:23:43 UTC, after update 350. The complete trailing hour includes loading if it falls within that interval. The last two rows start at the recorded checkpoint timestamps. Each device column reports percent activity and coverage is the minimum across cards. These durations are already counted in the final totals.

| Interval | Seconds | Coverage % | Mean % | GPU 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Latest guard to cutoff | 3646.9 | 100.00 | 84.12 | 79.8 | 81.6 | 80.7 | 81.2 | 86.1 | 87.7 | 88.0 | 87.6 |
| Last hour to cutoff | 3600.0 | 100.00 | 85.18 | 80.8 | 82.7 | 81.8 | 82.3 | 87.2 | 88.8 | 89.1 | 88.7 |
| After step 3 | 3397.0 | 100.00 | 88.23 | 82.8 | 84.8 | 84.0 | 84.2 | 91.2 | 92.8 | 93.0 | 92.9 |
| After step 200 | 1377.0 | 100.00 | 89.62 | 84.7 | 87.3 | 86.4 | 85.7 | 92.5 | 93.6 | 93.2 | 93.6 |

Local interval audit SHA-256 dd056257e4d35e720a348e2184477e7c7602ad998213755a53b1e41ece78c4c0.
