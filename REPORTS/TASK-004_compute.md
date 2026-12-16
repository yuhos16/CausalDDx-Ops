# TASK-004 · Measure matched training and voting costs for q9_main

## Measure matched training and voting costs for q9_main · 2026-12-16T13:20:31Z

All reported training arms used the same ordered 19,200 prompts and 153,600 samples in 600 updates. The eight-card timer includes model loading, validation, checkpoint writing and shutdown. The Occlusion timer adds both segments and excludes the suspension between them. Shared Stage 1, SFT, verifier development, pilots and clinical evaluation are outside this incremental comparison.

| Run | Elapsed min | GPU h | Mean use % | Peak GiB | Observed kWh | Min coverage % | Generated tokens | Tokens/s | Draws/s | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 Outcome | 74.46 | 9.93 | 86.65 | 44.73 | 3.391 | 100.000 | 9,025,844 | 2,020.4 | 34.4 | 0 |
| q9 CVC | 100.00 | 13.33 | 85.25 | 44.42 | 4.695 | 100.000 | 9,277,089 | 1,546.3 | 25.6 | 0 |

Board utilization and power use the preceding nvidia-smi reading within each guard interval. Intervals between readings more than three seconds apart contribute no utilization or energy estimate. Minimum coverage is the lowest observed time fraction across boards. Power integration is an estimate for the GPU boards alone. Peak memory is the highest sampled board value, including reserved allocations. Elapsed time uses the complete guard interval even when samples are missing.

Local summary /225045038/CausalDDx/outputs/acl_paper/compute_q9_main.json has SHA-256 3e74c93a25003ae42a47c5a97354547f1ed2b868791891ea9f54d37508d31ab6. Telemetry prefix digest for the applicable time range is 20cd117b130dfe10e9f173f04c376739e8a27e8ee41a47b77e3caf88d1906333.

## Measure matched training and voting costs for q9_matched · 2026-12-16T20:13:24Z

All reported training arms used the same ordered 19,200 prompts and 153,600 samples in 600 updates. The eight-card timer includes model loading, validation, checkpoint writing and shutdown. The Occlusion timer adds both segments and excludes the suspension between them. Shared Stage 1, SFT, verifier development, pilots and clinical evaluation are outside this incremental comparison.

| Run | Elapsed min | GPU h | Mean use % | Peak GiB | Observed kWh | Min coverage % | Generated tokens | Tokens/s | Draws/s | At cap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 Outcome | 74.46 | 9.93 | 86.65 | 44.73 | 3.391 | 100.000 | 9,025,844 | 2,020.4 | 34.4 | 0 |
| q9 Occlusion | 88.00 | 11.73 | 84.19 | 44.85 | 3.944 | 100.000 | 9,176,684 | 1,738.1 | 29.1 | 2 |
| q9 CVC | 100.00 | 13.33 | 85.25 | 44.42 | 4.695 | 100.000 | 9,277,089 | 1,546.3 | 25.6 | 0 |
| q9 w/o gate and flip | 95.55 | 12.74 | 82.90 | 44.41 | 4.263 | 100.000 | 9,270,629 | 1,617.0 | 26.8 | 0 |
| q9 w/o risk | 100.28 | 13.37 | 85.30 | 44.42 | 4.694 | 100.000 | 9,306,457 | 1,546.8 | 25.5 | 0 |
| q9 VALOR | 71.88 | 9.58 | 84.97 | 45.13 | 3.126 | 99.518 | 9,004,362 | 2,087.8 | 35.6 | 0 |

The following stages have gaps in the one-second data. Only independent logged readings inside those gaps supplement the primary series. Reported seconds include transitions at both edges of the gap. The remaining stages have full one-second coverage.

| Run | Fine-only coverage % | Max supplemented s per GPU | Final coverage % |
| --- | ---: | ---: | ---: |
| q9_cvc_no_gate_flip_acl_v3 | 89.9893 | 573.93 | 100.0000 |
| q9_valor_acl_v2 | 99.5178 | 3.68 | 99.5178 |

Board utilization and power use the preceding nvidia-smi reading within each guard interval. Intervals longer than three seconds in the fine stream are excluded unless bounded by a supplemental ten-second reading. Intervals adjacent to such a reading must be at most fifteen seconds long. Minimum coverage is the lowest observed time fraction across boards. Power integration is an estimate for the GPU boards alone. Peak memory is the highest sampled board value, including reserved allocations. Elapsed time uses the complete guard interval even when samples are missing.

Local summary /225045038/CausalDDx/outputs/acl_paper/compute_q9_matched.json has SHA-256 a94393ee3ffd111b05649fe8dcff247c2a76d0ecd5eec7d646e34458c856aa9b. Telemetry prefix digest for the applicable time range is 9c6f8ac8dc90a79fb2439ebc38a906d36ec8620d492fbc601514eaa26c948e10.
