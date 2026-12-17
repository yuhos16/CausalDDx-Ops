# TASK-005 · Audit eight-card utilization through 2026-12-17T05:16Z

## Audit eight-card utilization through 2026-12-17T05:16Z · 2026-12-17T05:16:11Z

On all eight cards the latest time-weighted hour spans 82.65–90.71% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 78.02%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.42 | 78.02 | 82.65 | 204.21 | 87.76 | 82.65 | 80.55 | 210.04 |
| 1 | 80.45 | 80.03 | 84.80 | 204.21 | 87.75 | 84.80 | 83.19 | 210.04 |
| 2 | 79.70 | 79.28 | 84.00 | 205.21 | 87.72 | 84.00 | 82.90 | 210.03 |
| 3 | 79.53 | 79.14 | 83.83 | 204.20 | 87.74 | 83.83 | 80.28 | 210.03 |
| 4 | 84.76 | 84.40 | 89.39 | 135.13 | 87.59 | 89.39 | 89.31 | 270.04 |
| 5 | 85.90 | 85.54 | 90.59 | 134.13 | 86.96 | 90.59 | 89.80 | 270.04 |
| 6 | 86.03 | 85.73 | 90.71 | 117.11 | 87.00 | 90.71 | 89.57 | 250.03 |
| 7 | 85.54 | 85.20 | 90.14 | 117.11 | 86.97 | 90.14 | 89.57 | 270.04 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T05:16:11Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.32 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.32 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is dc94b91ca7af98edb32f21dfae7c96abae5cbfad915c0b2a2c2425637a7e9f94.
