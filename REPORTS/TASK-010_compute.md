# TASK-010 · Reconcile GPU hours for the isolated no-flip ablation

## Reconcile GPU hours for the isolated no-flip ablation · 2026-12-18T12:17:27Z

Ablated training used 12.885 GPU-hours. Clinical evaluation used 1.743 GPU-hours. Total allocation was 14.628 GPU-hours on eight cards, with another 30.3 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled.

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_noflip_acl_v4 | train | 153600 | 5798.123 | 12.885 | 26.491 | 83.749 | 81.001 | 86.404 | 44.406 | 667.258 | 100.000 |
| q9_cvc_noflip_acl_v4 | first answers | 78302 | 784.516 | 1.743 | 99.809 | 81.736 | 80.648 | 82.507 | 45.125 | 115.533 | 100.000 |

Training units count continuations. Clinical units count original direct and structured generations. Each failed structured parse that received a constrained retry remains an error in the primary panel. All in-job work including startup and shutdown is billed. Discarded attempts contributed 0.0 seconds. Host-side score aggregation, paired intervals, figure generation and reports have no GPU allocation.

Hardware utilization integrates the last observation over the covered time on each card. Gaps longer than 30 seconds remain uncovered. Independent ten-second samples supplement gaps above three seconds. The minimum and maximum columns compare average utilization across cards. Mean zero seconds is the average duration with reported utilization of zero per card. The [full utilization audit](TASK-010_gpu.md) includes transitions.

Resource record SHA-256 df446c2af7d537820d2bad0a5c6c704f12f6481fd0adb2c994a68bcb2c8fb6ff.
