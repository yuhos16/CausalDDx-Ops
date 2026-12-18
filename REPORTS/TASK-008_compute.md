# TASK-008 · Reconcile GPU time for reference, training and clinical work

## Reconcile GPU time for reference, training and clinical work · 2026-12-18T05:52:58Z

The two frozen reference passes used 6.331 GPU-hours. The eligible training and clinical jobs used 15.876 GPU-hours. Total allocation was 22.207 GPU-hours on eight cards, with another 132.9 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled.

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| d7_v6_reference_q9 | reference | 78012 | 1589.539 | 3.532 | 49.078 | 89.040 | 86.535 | 91.566 | 24.456 | 85.154 | 100.000 |
| d7_v6_reference_mg4 | reference | 78012 | 1259.534 | 2.799 | 61.937 | 91.089 | 89.603 | 93.231 | 12.907 | 49.849 | 100.000 |
| q9_cvc_acl_v6 | train | 153600 | 6355.410 | 14.123 | 24.168 | 84.189 | 80.052 | 88.045 | 44.520 | 712.543 | 100.000 |
| q9_cvc_acl_v6 | first answers | 78302 | 788.859 | 1.753 | 99.260 | 82.290 | 81.700 | 83.080 | 45.117 | 111.969 | 100.000 |

Reference units count labelled training positions scored under both SFT prompts and both intervention directions. Training units count continuations. Clinical units count original direct and structured generations. Each failed structured parse that received a constrained retry remains an error in the primary panel. All in-job work including startup and shutdown is billed. The reference pass for each family is included regardless of policy eligibility. Discarded attempts contributed 0.0 seconds. Host-only fits, score aggregation, paired intervals and report generation have no GPU allocation.

Hardware utilization integrates the last observation over the covered time on each card. Gaps longer than 30 seconds remain uncovered. Independent ten-second samples supplement gaps above three seconds. The minimum and maximum columns compare average utilization across cards. Mean zero seconds is the average duration with reported utilization of zero per card. The [full utilization audit](TASK-008_gpu.md) includes transitions.

Resource record SHA-256 e615230ad9877d62a242b6ef1710835abc3d4858751332dedb33cd45ab0cffd9.
