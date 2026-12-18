# TASK-007 · Audit eight-card utilization through 2026-12-18T00:17Z

## Audit eight-card utilization through 2026-12-18T00:17Z · 2026-12-18T00:20:11Z

On all eight cards the latest time-weighted hour spans 62.00–71.69% utilization. The longest sampled interval continuously below 70% on any card was 318.32 s. The lowest complete rolling hour since v5 monitoring began was 61.98%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5795.19 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 70.54 | 61.98 | 62.00 | 318.32 | 82.23 | 62.00 | 63.47 | 340.13 |
| 1 | 72.14 | 63.31 | 63.89 | 318.32 | 82.76 | 63.89 | 66.43 | 330.14 |
| 2 | 71.86 | 63.48 | 64.03 | 283.26 | 82.48 | 64.03 | 65.01 | 340.09 |
| 3 | 72.34 | 64.04 | 64.19 | 318.31 | 82.40 | 64.19 | 66.02 | 340.09 |
| 4 | 77.31 | 69.77 | 69.77 | 252.39 | 76.83 | 69.77 | 72.98 | 390.10 |
| 5 | 78.69 | 70.71 | 70.71 | 251.38 | 76.43 | 70.71 | 70.79 | 390.10 |
| 6 | 79.03 | 71.69 | 71.69 | 250.38 | 76.22 | 71.69 | 71.25 | 390.10 |
| 7 | 78.13 | 70.35 | 70.35 | 236.23 | 76.93 | 70.35 | 72.13 | 400.10 |

The fine series starts at 2026-12-17T20:19:44Z and ends at 2026-12-18T00:17:43Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.51 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.51 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is ad2336eba93ced2655a0f1c4d1df8712e82d3d5ad9573612a1d5874b40102bd4.
