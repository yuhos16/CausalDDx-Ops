# TASK-013 · Reconcile control training and evaluation costs

## Reconcile control training and evaluation costs · 2026-12-19T22:17:46Z

The 20 verified eight-card jobs used 97.506 GPU-hours including 0.0 wall seconds from earlier attempts. At least 100.000% of each job was sampled on each device. The guard intervals include model loading and shutdown. There were 1007.7 wall seconds between the first launch and last exit outside those intervals.

| GPU workload | GPU h |
| --- | ---: |
| updates | 82.873 |
| first answers | 12.507 |
| text | 1.039 |
| visual | 0.218 |
| gates | 0.056 |
| reciprocal | 0.814 |

| Job | Stage | Units | Seconds | GPU h | Units/s | Mean % | Min % | Max % | Peak GiB | Mean zero s | Coverage % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| horizon | text | 1580 | 173.035 | 0.385 | 9.131 | 49.974 | 47.994 | 52.553 | 32.649 | 36.740 | 100.000 |
| label | text | 790 | 110.638 | 0.246 | 7.140 | 42.675 | 41.749 | 43.845 | 24.900 | 34.731 | 100.000 |
| label | visual | 790 | 97.987 | 0.218 | 8.062 | 43.336 | 40.162 | 46.507 | 25.341 | 28.777 | 100.000 |
| maps | gates | 5530 | 25.123 | 0.056 | 220.113 | 2.098 | 0.955 | 2.952 | 2.383 | 20.957 | 100.000 |
| mg4_cvc_noflip_acl_v4 | first answers | 78302 | 829.431 | 1.843 | 94.404 | 67.164 | 66.234 | 67.758 | 47.146 | 117.306 | 100.000 |
| mg4_cvc_noflip_acl_v4 | updates | 153600 | 5702.546 | 12.672 | 26.935 | 73.809 | 68.505 | 78.272 | 41.138 | 707.641 | 100.000 |
| mg4_cvc_nogate_acl_v4 | first answers | 78302 | 826.812 | 1.837 | 94.703 | 66.455 | 64.289 | 67.927 | 47.146 | 122.060 | 100.000 |
| mg4_cvc_nogate_acl_v4 | updates | 153600 | 5620.192 | 12.489 | 27.330 | 74.243 | 68.767 | 78.717 | 41.302 | 669.055 | 100.000 |
| mg4_cvc_norisk_acl_v4 | first answers | 78302 | 826.063 | 1.836 | 94.789 | 67.570 | 66.767 | 69.158 | 47.305 | 118.972 | 100.000 |
| mg4_cvc_norisk_acl_v4 | updates | 153600 | 5979.021 | 13.287 | 25.690 | 74.457 | 67.606 | 81.267 | 41.138 | 686.458 | 100.000 |
| mg4_steplabel_acl_v4 | first answers | 78302 | 819.863 | 1.822 | 95.506 | 66.853 | 65.812 | 68.586 | 46.750 | 121.062 | 100.000 |
| mg4_steplabel_acl_v4 | updates | 153600 | 3885.852 | 8.635 | 39.528 | 78.891 | 69.529 | 87.331 | 38.751 | 368.291 | 100.000 |
| q9_cvc_beta050_acl_v4 | first answers | 78302 | 789.311 | 1.754 | 99.203 | 82.262 | 81.396 | 83.323 | 45.145 | 112.924 | 100.000 |
| q9_cvc_beta050_acl_v4 | updates | 153600 | 5794.842 | 12.877 | 26.506 | 84.670 | 82.127 | 86.758 | 44.436 | 602.133 | 100.000 |
| q9_cvc_flip050_acl_v4 | first answers | 78302 | 777.415 | 1.728 | 100.721 | 82.650 | 81.538 | 84.102 | 45.145 | 108.269 | 100.000 |
| q9_cvc_flip050_acl_v4 | updates | 153600 | 6038.042 | 13.418 | 25.439 | 84.982 | 81.071 | 88.015 | 44.406 | 618.062 | 100.000 |
| q9_steplabel_acl_v4 | first answers | 78302 | 759.101 | 1.687 | 103.151 | 81.765 | 80.550 | 82.739 | 44.799 | 111.096 | 100.000 |
| q9_steplabel_acl_v4 | updates | 153600 | 4272.255 | 9.494 | 35.953 | 87.134 | 85.223 | 88.616 | 44.391 | 361.087 | 100.000 |
| reciprocal | reciprocal | 5530 | 366.182 | 0.814 | 15.102 | 68.166 | 65.247 | 69.850 | 26.476 | 35.572 | 100.000 |
| weights | text | 1185 | 184.001 | 0.409 | 6.440 | 42.728 | 41.768 | 44.441 | 24.859 | 35.809 | 100.000 |

The original 19 jobs used 96.692 GPU-hours. The reciprocal visual check added 0.814 GPU-hours on 5,530 case and adapter assignments. Each eligible assignment covers three answer conditions. The 19 original job records match the original accounting procedure field by field.

Training units count sampled responses, 32 prompts per update and eight responses per prompt. Each clinical group covers raw and structured free generations on 39,151 questions. The conditional label recovery costs are included in the job but add no free responses. Text and visual interventions count all original cases, including ineligible cases. Gate recovery uses the two frozen Derm7pt operators. The previous VGMED queries were checked on CPU. Scoring, bootstrap inference, rendering and verification runs were CPU-only.

The [device audit](TASK-013_gpu.md) includes launch and transition intervals. The per-stage averages use the most recent device observation until the following sample. Independent ten-second samples supplement gaps above three seconds. Intervals exceeding 30 seconds remain uncovered. The minimum and maximum compare average utilization across cards. Throughput uses the measured eight-card wall time.

Resource receipt SHA-256 6e57a06b92f97117d189f03c214669766f6693cbc2fea0a0e9646107f5d69fed.
