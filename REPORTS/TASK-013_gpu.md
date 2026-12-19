# TASK-013 · Audit eight-card utilization through 2026-12-19T10:46Z

## Audit eight-card utilization through 2026-12-19T10:46Z · 2026-12-19T10:46:57Z

On all eight cards the latest time-weighted hour spans 84.75–88.41% utilization. The longest sampled interval continuously below 70% on any card was 145.31 s. The lowest complete rolling hour since TASK-013 monitoring began was 84.66%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 84.64 | 84.66 | 84.75 | 144.32 | 89.11 | 84.75 | 86.46 | 150.05 |
| 1 | 86.54 | 86.53 | 86.64 | 145.31 | 89.06 | 86.64 | 86.19 | 150.04 |
| 2 | 86.89 | 86.89 | 87.00 | 145.31 | 89.05 | 87.00 | 87.21 | 150.04 |
| 3 | 85.43 | 85.44 | 85.53 | 145.31 | 89.06 | 85.53 | 84.58 | 150.04 |
| 4 | 86.79 | 86.78 | 86.89 | 106.14 | 89.39 | 86.89 | 88.22 | 170.03 |
| 5 | 87.67 | 87.66 | 87.77 | 77.11 | 88.70 | 87.77 | 87.79 | 170.03 |
| 6 | 87.35 | 87.37 | 87.45 | 79.11 | 88.74 | 87.45 | 88.44 | 170.03 |
| 7 | 88.31 | 88.31 | 88.41 | 77.11 | 88.81 | 88.41 | 88.79 | 170.03 |

The fine series starts at 2026-12-19T09:46:53Z and ends at 2026-12-19T10:46:57Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.33 seconds. The combined series used 0 additional device observations. Its largest interval was 1.33 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 42c63f6cf2682eaf76ca6c2eaf906d371b624fad1cc91d019501fc74136429fe.
