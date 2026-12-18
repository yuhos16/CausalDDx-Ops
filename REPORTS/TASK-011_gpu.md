# TASK-011 · Audit eight-card utilization through 2026-12-18T13:21Z

## Audit eight-card utilization through 2026-12-18T13:21Z · 2026-12-18T13:21:42Z

On all eight cards the latest time-weighted hour spans 84.63–89.18% utilization. The longest sampled interval continuously below 70% on any card was 146.16 s. The lowest complete rolling hour since TASK-011 monitoring began was 83.28%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 85.64 | 85.59 | 86.99 | 146.16 | 89.06 | 86.99 | 88.07 | 150.04 |
| 1 | 87.80 | 87.74 | 89.18 | 146.16 | 89.17 | 89.18 | 89.88 | 150.04 |
| 2 | 86.89 | 86.88 | 88.26 | 146.15 | 89.06 | 88.26 | 88.88 | 150.04 |
| 3 | 86.29 | 86.18 | 87.65 | 146.15 | 89.16 | 87.65 | 88.98 | 150.03 |
| 4 | 83.40 | 83.28 | 84.63 | 114.08 | 90.16 | 84.63 | 84.69 | 170.03 |
| 5 | 84.28 | 84.25 | 85.53 | 81.05 | 89.07 | 85.53 | 83.26 | 170.03 |
| 6 | 84.55 | 84.48 | 85.81 | 83.05 | 88.86 | 85.81 | 84.19 | 170.02 |
| 7 | 84.56 | 84.49 | 85.83 | 83.05 | 88.85 | 85.83 | 84.69 | 170.02 |

The fine series starts at 2026-12-18T12:20:45Z and ends at 2026-12-18T13:21:42Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.34 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.34 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 982742c6f41ca2e12ce40adad4c0c6f45982bc05793505437f72b513525b5471.
