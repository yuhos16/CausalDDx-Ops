# TASK-009 · Audit eight-card utilization through 2026-12-18T06:55Z

## Audit eight-card utilization through 2026-12-18T06:55Z · 2026-12-18T06:55:37Z

On all eight cards the latest time-weighted hour spans 78.51–82.59% utilization. The longest sampled interval continuously below 70% on any card was 239.77 s. The lowest complete rolling hour since TASK-009 monitoring began was 78.10%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.80 | 78.10 | 78.51 | 239.77 | 43.61 | 78.51 | 78.87 | 240.15 |
| 1 | 79.35 | 79.69 | 80.17 | 212.41 | 43.89 | 80.17 | 80.63 | 240.15 |
| 2 | 79.72 | 80.09 | 80.61 | 169.52 | 44.03 | 80.61 | 80.13 | 190.13 |
| 3 | 79.56 | 79.92 | 80.41 | 212.41 | 43.73 | 80.41 | 80.62 | 210.13 |
| 4 | 80.50 | 80.30 | 81.38 | 188.91 | 39.92 | 81.38 | 81.10 | 180.03 |
| 5 | 81.44 | 81.11 | 82.35 | 169.52 | 39.50 | 82.35 | 83.28 | 170.02 |
| 6 | 81.24 | 80.91 | 82.19 | 177.77 | 39.59 | 82.19 | 82.94 | 170.02 |
| 7 | 81.72 | 81.44 | 82.59 | 159.11 | 39.49 | 82.59 | 82.39 | 150.02 |

The fine series starts at 2026-12-18T05:53:47Z and ends at 2026-12-18T06:55:36Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.40 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.40 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is ad1d29af7d6940aa1de1cfe88a4458814cd6596adb1afdb93cde7ec198d09728.
