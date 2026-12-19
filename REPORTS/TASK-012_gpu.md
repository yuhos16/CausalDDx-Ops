# TASK-012 · Audit eight-card utilization through 2026-12-19T05:56Z

## Audit eight-card utilization through 2026-12-19T05:56Z · 2026-12-19T05:56:31Z

On all eight cards the latest time-weighted hour spans 77.06–80.29% utilization. The longest sampled interval continuously below 70% on any card was 244.49 s. The lowest complete rolling hour since TASK-012 monitoring began was 76.79%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.23 | 79.17 | 79.54 | 244.49 | 39.24 | 79.54 | 79.56 | 270.03 |
| 1 | 79.37 | 79.38 | 79.68 | 137.16 | 37.38 | 79.68 | 80.18 | 140.02 |
| 2 | 79.78 | 79.77 | 80.09 | 135.16 | 37.27 | 80.09 | 78.97 | 170.02 |
| 3 | 79.10 | 79.04 | 79.41 | 162.18 | 36.87 | 79.41 | 78.55 | 160.02 |
| 4 | 76.76 | 76.79 | 77.06 | 201.25 | 36.30 | 77.06 | 77.85 | 200.02 |
| 5 | 79.90 | 79.92 | 80.22 | 136.46 | 37.31 | 80.22 | 80.27 | 140.02 |
| 6 | 77.77 | 77.69 | 78.08 | 189.23 | 36.28 | 78.08 | 77.67 | 200.02 |
| 7 | 79.97 | 79.95 | 80.29 | 136.19 | 37.61 | 80.29 | 79.63 | 260.03 |

The fine series starts at 2026-12-19T04:56:17Z and ends at 2026-12-19T05:56:31Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.49 seconds. The combined series used 0 additional device observations. Its largest interval was 1.49 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings strictly inside each interval on the same device. Simultaneous readings at an endpoint are excluded.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 6f60f7e1be399b2af1fbbfcda30972e172992352bd7967d4d3f073d9e9ae20ed.
