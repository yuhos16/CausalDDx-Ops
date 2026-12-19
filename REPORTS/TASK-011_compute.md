# TASK-011 · Reconcile new GPU allocations across all policy budgets

## Reconcile new GPU allocations across all policy budgets · 2026-12-19T04:54:21Z

Four continuations used 82.896 GPU-hours and eight fixed clinical evaluations used 14.152. Differential development used 2.011 and new inference comparisons used 30.994 GPU-hours. Total allocation was 130.053 GPU-hours on eight cards, with another 757.7 wall seconds between guards. The least-covered job and device had 100.000% of its time sampled.

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_1800 | train | 307200 | 8543.048 | 18.985 | 35.959 | 87.461 | 86.157 | 89.401 | 46.363 | 698.173 | 100.000 |
| q9_cvc_acl_1800 | train | 307200 | 10438.406 | 23.196 | 29.430 | 85.726 | 84.097 | 86.907 | 44.104 | 928.447 | 100.000 |
| mg4_outcome_acl_1800 | train | 307200 | 7907.444 | 17.572 | 38.849 | 79.053 | 70.485 | 86.979 | 41.534 | 763.321 | 100.000 |
| mg4_cvc_acl_1800 | train | 307200 | 10414.467 | 23.143 | 29.497 | 75.566 | 68.429 | 82.034 | 41.538 | 1023.911 | 100.000 |
| q9_outcome_acl_1800_s1200 | first answers | 78302 | 767.568 | 1.706 | 102.013 | 81.202 | 79.666 | 82.351 | 45.338 | 116.889 | 100.000 |
| q9_outcome_acl_1800_s1800 | first answers | 78302 | 774.448 | 1.721 | 101.107 | 80.250 | 78.698 | 82.254 | 45.154 | 125.734 | 100.000 |
| q9_cvc_acl_1800_s1200 | first answers | 78302 | 779.160 | 1.731 | 100.495 | 82.785 | 81.745 | 84.038 | 45.117 | 107.879 | 100.000 |
| q9_cvc_acl_1800_s1800 | first answers | 78302 | 776.872 | 1.726 | 100.791 | 82.389 | 81.674 | 83.057 | 45.184 | 110.640 | 100.000 |
| mg4_outcome_acl_1800_s1200 | first answers | 78302 | 808.809 | 1.797 | 96.811 | 67.625 | 66.484 | 68.818 | 47.314 | 112.248 | 100.000 |
| mg4_outcome_acl_1800_s1800 | first answers | 78302 | 826.582 | 1.837 | 94.730 | 66.837 | 65.517 | 67.855 | 47.314 | 122.117 | 100.000 |
| mg4_cvc_acl_1800_s1200 | first answers | 78302 | 819.910 | 1.822 | 95.501 | 68.381 | 66.821 | 69.664 | 46.906 | 113.723 | 100.000 |
| mg4_cvc_acl_1800_s1800 | first answers | 78302 | 815.013 | 1.811 | 96.075 | 68.043 | 67.240 | 69.599 | 46.979 | 113.862 | 100.000 |
| q9_600 | val prior | 573 | 105.087 | 0.234 | 5.453 | 10.371 | 8.941 | 11.839 | 19.131 | 39.918 | 100.000 |
| q9_600 | val draw | 1327 | 144.145 | 0.320 | 9.206 | 20.469 | 17.932 | 23.227 | 42.959 | 104.587 | 100.000 |
| q9_600 | val verify | 1327 | 93.234 | 0.207 | 14.233 | 50.577 | 45.617 | 56.093 | 19.289 | 29.562 | 100.000 |
| q9_600 | test prior | 1115 | 207.454 | 0.461 | 5.375 | 78.776 | 77.584 | 79.958 | 20.189 | 24.799 | 100.000 |
| q9_600 | test draw | 4065 | 255.112 | 0.567 | 15.934 | 56.784 | 55.921 | 57.473 | 44.150 | 98.311 | 100.000 |
| q9_600 | test verify | 4065 | 1000.709 | 2.224 | 4.062 | 90.047 | 88.138 | 92.880 | 20.328 | 58.576 | 100.000 |
| q9_600 | greedy cvc | 1115 | 164.398 | 0.365 | 6.782 | 34.157 | 33.004 | 35.061 | 43.967 | 97.842 | 100.000 |
| q9_600 | hot cvc | 17840 | 664.291 | 1.476 | 26.856 | 81.094 | 80.412 | 81.662 | 44.400 | 109.891 | 100.000 |
| q9_600 | hot outcome | 17840 | 661.177 | 1.469 | 26.982 | 80.782 | 80.029 | 81.724 | 44.400 | 112.363 | 100.000 |
| q9_600 | hot verify | 17840 | 1613.124 | 3.585 | 11.059 | 88.171 | 83.583 | 94.149 | 20.330 | 133.739 | 100.000 |
| mg4_600 | val prior | 573 | 58.230 | 0.129 | 9.840 | 18.729 | 15.568 | 21.902 | 9.611 | 20.057 | 100.000 |
| mg4_600 | val draw | 1327 | 135.193 | 0.300 | 9.816 | 13.284 | 11.977 | 14.451 | 42.289 | 107.281 | 100.000 |
| mg4_600 | val verify | 1327 | 105.035 | 0.233 | 12.634 | 51.985 | 44.779 | 60.514 | 9.773 | 35.171 | 100.000 |
| mg4_600 | test prior | 1115 | 190.753 | 0.424 | 5.845 | 77.718 | 75.828 | 79.278 | 10.475 | 25.216 | 100.000 |
| mg4_600 | test draw | 4065 | 248.160 | 0.551 | 16.381 | 47.705 | 46.579 | 50.783 | 46.596 | 107.548 | 100.000 |
| mg4_600 | test verify | 4065 | 852.375 | 1.894 | 4.769 | 84.102 | 80.470 | 87.937 | 10.654 | 69.402 | 100.000 |
| mg4_600 | greedy cvc | 1115 | 170.600 | 0.379 | 6.536 | 36.104 | 34.977 | 37.579 | 46.943 | 96.277 | 100.000 |
| mg4_600 | hot cvc | 17840 | 558.515 | 1.241 | 31.942 | 64.604 | 62.705 | 69.142 | 46.463 | 140.507 | 100.000 |
| mg4_600 | hot outcome | 17840 | 548.565 | 1.219 | 32.521 | 64.807 | 63.417 | 69.246 | 46.463 | 137.449 | 100.000 |
| mg4_600 | hot verify | 17840 | 1221.979 | 2.716 | 14.599 | 83.011 | 78.488 | 89.782 | 10.654 | 117.605 | 100.000 |
| mg4_1200 | val prior | 573 | 36.725 | 0.082 | 15.603 | 30.440 | 23.893 | 34.504 | 9.611 | 17.363 | 100.000 |
| mg4_1200 | val draw | 1327 | 124.340 | 0.276 | 10.672 | 14.587 | 13.730 | 16.423 | 42.289 | 95.579 | 100.000 |
| mg4_1200 | val verify | 1327 | 102.986 | 0.229 | 12.885 | 48.384 | 38.794 | 55.563 | 9.773 | 36.618 | 100.000 |
| mg4_1200 | test prior | 1115 | 188.401 | 0.419 | 5.918 | 78.613 | 75.385 | 82.272 | 10.494 | 23.093 | 100.000 |
| mg4_1200 | test draw | 4065 | 242.664 | 0.539 | 16.752 | 48.896 | 47.089 | 51.173 | 46.562 | 102.471 | 100.000 |
| mg4_1200 | test verify | 4065 | 770.254 | 1.712 | 5.277 | 83.269 | 78.827 | 87.219 | 10.693 | 65.268 | 100.000 |
| mg4_1200 | greedy cvc | 1115 | 170.849 | 0.380 | 6.526 | 35.844 | 34.729 | 37.459 | 46.586 | 96.680 | 100.000 |
| mg4_1200 | hot cvc | 17840 | 552.666 | 1.228 | 32.280 | 65.224 | 63.691 | 69.187 | 47.076 | 134.704 | 100.000 |
| mg4_1200 | hot outcome | 17840 | 549.564 | 1.221 | 32.462 | 64.604 | 62.827 | 69.877 | 46.580 | 138.314 | 100.000 |
| mg4_1200 | hot verify | 17840 | 1063.936 | 2.364 | 16.768 | 81.868 | 76.842 | 87.895 | 10.654 | 114.778 | 100.000 |
| mg4_1200 | standard cvc | 17840 | 540.126 | 1.200 | 33.029 | 66.590 | 64.463 | 72.649 | 46.463 | 125.136 | 100.000 |
| mg4_1200 | standard outcome | 17840 | 545.360 | 1.212 | 32.712 | 64.711 | 63.318 | 67.997 | 47.375 | 137.303 | 100.000 |
| mg4_1200 | standard verify | 17840 | 966.282 | 2.147 | 18.463 | 80.699 | 74.628 | 89.089 | 10.654 | 112.895 | 100.000 |

Training units count newly generated continuations at updates 601 through 1800. Prior and greedy units are cases. Conditional draws and probes count branches. Blind sampling and verification count draws. The historical standard draws at 600 updates are charged in the paired comparison and excluded from new work here. Clinical units count original direct and structured generations. Each failed structured parse that received a constrained retry remains an error in the primary panel. All in-job work including startup and shutdown is billed. Discarded attempts contributed 0.0 seconds. Host-side score aggregation, paired intervals, figure generation and reports have no GPU allocation.

Hardware utilization integrates the last observation over the covered time on each card. Gaps longer than 30 seconds remain uncovered. Independent ten-second samples supplement gaps above three seconds. The minimum and maximum columns compare average utilization across cards. Mean zero seconds is the average duration with reported utilization of zero per card. The [full utilization audit](TASK-011_gpu.md) includes transitions.

Resource record SHA-256 4a6f6259b23b07d5b417a38638d3a4d99c38e19338edd30688cfe41ba3a1520f.
