# TASK-012 · Reconcile intervention and generalization GPU hours

## Reconcile intervention and generalization GPU hours · 2026-12-19T09:45:12Z

The 17 completed workloads used 35.676 GPU-hours including 0.0 wall seconds from prior attempts. Local compatibility failures added 0.000 GPU-hours. Total measured allocation was 35.676 GPU-hours with 908.4 wall seconds between guards. At least 100.000% of each completed job was sampled on every card. Startup and shutdown count as allocated time.

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| crossed | visual | 14220 | 888.820 | 1.975 | 15.999 | 73.000 | 71.155 | 74.487 | 26.476 | 52.746 | 100.000 |
| external | mg4 | 77800 | 884.627 | 1.966 | 87.947 | 59.815 | 57.516 | 61.532 | 43.467 | 129.297 | 100.000 |
| external | q9 | 77800 | 959.203 | 2.132 | 81.109 | 82.611 | 80.701 | 85.168 | 45.049 | 139.390 | 100.000 |
| image_screen | descriptors | 238087 | 74.732 | 0.166 | 3185.888 | 2.035 | 1.808 | 2.557 | 2.838 | 59.973 | 100.000 |
| lingshu_7b | first answers | 78302 | 1087.307 | 2.416 | 72.015 | 85.028 | 83.308 | 86.457 | 42.896 | 146.018 | 100.000 |
| mg4_outcome | dev | 1146 | 71.681 | 0.159 | 15.988 | 47.076 | 44.698 | 48.934 | 19.776 | 23.340 | 100.000 |
| mg4_outcome | test | 71088 | 1538.838 | 3.420 | 46.196 | 78.159 | 76.777 | 79.162 | 19.991 | 78.826 | 100.000 |
| mg4_sft | dev | 1146 | 75.332 | 0.167 | 15.213 | 45.965 | 43.479 | 48.340 | 19.888 | 24.490 | 100.000 |
| mg4_sft | test | 192148 | 3560.224 | 7.912 | 53.971 | 78.397 | 77.302 | 80.242 | 22.081 | 124.978 | 100.000 |
| observations | text | 4740 | 340.838 | 0.757 | 13.907 | 72.478 | 70.828 | 74.342 | 40.855 | 37.774 | 100.000 |
| observations | visual | 4740 | 314.058 | 0.698 | 15.093 | 70.381 | 68.762 | 72.338 | 25.614 | 28.834 | 100.000 |
| q9_outcome | dev | 1146 | 78.082 | 0.174 | 14.677 | 42.133 | 39.389 | 45.053 | 32.524 | 27.029 | 100.000 |
| q9_outcome | test | 71088 | 1904.206 | 4.232 | 37.332 | 80.711 | 79.425 | 81.433 | 31.587 | 79.853 | 100.000 |
| q9_sft | dev | 1146 | 92.885 | 0.206 | 12.338 | 40.484 | 37.548 | 42.634 | 32.524 | 32.949 | 100.000 |
| q9_sft | test | 71088 | 1952.511 | 4.339 | 36.408 | 79.871 | 77.876 | 81.036 | 31.587 | 83.469 | 100.000 |
| steering | edits | 92694 | 2152.247 | 4.783 | 43.068 | 90.998 | 88.194 | 92.392 | 24.468 | 92.472 | 100.000 |
| steering | train | 193702 | 78.434 | 0.174 | 2469.629 | 28.777 | 15.245 | 37.574 | 4.264 | 24.564 | 100.000 |

Intervention units count the inspected source cases, including those with missing observations. The crossed visual control counts each source and receiving decoder on every case before eligibility. Steering training counts image and concept pairs per family. Steering comparisons count clinical concept queries and the two VGMED image-query panels. Each comparison can include several edits. The decoding and generalist units are generated responses. Screening counts external descriptors searched against two reference banks. External prediction units include both styles. Model inventory, downloads, test preparation, scoring and bootstrap tasks on the host incurred no scheduled GPU allocation.

Hardware utilization integrates the last observation over the covered time on each card. Gaps longer than 30 seconds remain uncovered. Independent ten-second samples supplement gaps above three seconds. The minimum and maximum columns compare average utilization across cards. Mean zero seconds is the average duration with reported utilization of zero per card. The [full utilization audit](TASK-012_gpu.md) includes transitions.

Resource record SHA-256 684064f2b8e1e5bd6c27a0bc6c3f7089013a6a84209f60e3711c0358db333701.
