# TASK-010 · Audit eight-card utilization through 2026-12-18T11:21Z

## Audit eight-card utilization through 2026-12-18T11:21Z · 2026-12-18T11:21:18Z

On all eight cards the latest time-weighted hour spans 82.29–85.98% utilization. The longest sampled interval continuously below 70% on any card was 137.10 s. The lowest complete rolling hour since TASK-010 monitoring began was 81.69%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 83.53 | 83.56 | 84.09 | 134.14 | 89.33 | 84.09 | 84.68 | 140.05 |
| 1 | 85.40 | 85.38 | 85.98 | 135.14 | 89.31 | 85.98 | 85.13 | 140.05 |
| 2 | 84.28 | 84.27 | 84.85 | 134.14 | 89.26 | 84.85 | 82.11 | 140.05 |
| 3 | 84.33 | 84.33 | 84.91 | 135.14 | 89.30 | 84.91 | 83.69 | 140.04 |
| 4 | 81.73 | 81.69 | 82.29 | 130.09 | 89.14 | 82.29 | 81.74 | 200.04 |
| 5 | 82.48 | 82.42 | 83.05 | 129.09 | 88.47 | 83.05 | 80.82 | 200.04 |
| 6 | 83.72 | 83.71 | 84.29 | 125.09 | 88.50 | 84.29 | 83.78 | 180.04 |
| 7 | 82.62 | 82.55 | 83.18 | 137.10 | 88.47 | 83.18 | 82.97 | 200.04 |

The fine series starts at 2026-12-18T10:20:54Z and ends at 2026-12-18T11:21:18Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.24 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.24 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 0f241336950749f6bd31469b9911d9b5401c26d3ab988e5f0e1c5af77bf37fd2.

## Audit eight-card utilization through 2026-12-18T12:12Z · 2026-12-18T12:17:21Z

On all eight cards the latest time-weighted hour spans 78.19–84.03% utilization. The longest sampled interval continuously below 70% on any card was 144.36 s. The lowest complete rolling hour since TASK-010 monitoring began was 78.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 82.50 | 82.14 | 82.14 | 138.16 | 87.50 | 82.14 | 81.24 | 150.02 |
| 1 | 84.29 | 83.91 | 83.91 | 139.16 | 87.64 | 83.91 | 82.64 | 150.02 |
| 2 | 83.39 | 83.22 | 83.22 | 137.16 | 87.56 | 83.22 | 82.44 | 150.02 |
| 3 | 83.85 | 84.03 | 84.03 | 143.36 | 87.67 | 84.03 | 82.81 | 150.02 |
| 4 | 79.42 | 78.19 | 78.19 | 139.16 | 87.78 | 78.19 | 79.00 | 200.04 |
| 5 | 80.53 | 79.41 | 79.41 | 140.16 | 87.35 | 79.41 | 78.88 | 200.04 |
| 6 | 81.17 | 79.60 | 79.60 | 144.36 | 87.32 | 79.60 | 80.27 | 180.04 |
| 7 | 80.17 | 78.70 | 78.70 | 139.16 | 87.35 | 78.70 | 78.74 | 200.04 |

The fine series starts at 2026-12-18T10:20:54Z and ends at 2026-12-18T12:12:45Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.26 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.26 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 70a12856e0a9222e537da4863002964b7876467c860a59688aef27b3647a1caa.
