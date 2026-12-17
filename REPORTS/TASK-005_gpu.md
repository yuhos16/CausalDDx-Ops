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

## Audit eight-card utilization through 2026-12-17T06:16Z · 2026-12-17T06:16:11Z

On all eight cards the latest time-weighted hour spans 78.58–81.02% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 78.02%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.50 | 78.02 | 78.58 | 204.21 | 86.81 | 78.58 | 78.88 | 210.04 |
| 1 | 80.40 | 80.03 | 80.35 | 204.21 | 86.80 | 80.35 | 78.76 | 210.04 |
| 2 | 79.67 | 79.28 | 79.65 | 205.21 | 86.79 | 79.65 | 80.21 | 210.03 |
| 3 | 80.04 | 79.14 | 80.58 | 204.20 | 86.90 | 80.58 | 81.77 | 210.03 |
| 4 | 82.37 | 79.84 | 79.86 | 135.13 | 85.47 | 79.86 | 79.66 | 270.04 |
| 5 | 83.16 | 80.26 | 80.26 | 134.13 | 84.94 | 80.26 | 79.90 | 270.04 |
| 6 | 83.60 | 80.97 | 81.02 | 117.11 | 84.92 | 81.02 | 81.12 | 250.03 |
| 7 | 82.84 | 79.94 | 79.97 | 199.20 | 85.10 | 79.97 | 80.66 | 270.04 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T06:16:10Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.32 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.32 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

No qualifying gaps.

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 3d1032db944a661fe6c6cc26b5511f875d2c8c53a604f12c171b186ea3e88c6c.

## Audit eight-card utilization through 2026-12-17T07:15Z · 2026-12-17T07:15:58Z

On all eight cards the latest time-weighted hour spans 69.60–83.73% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 66.42%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1044.53 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 75.59 | 66.42 | 69.60 | 204.21 | 86.33 | 69.60 | – | 210.04 |
| 1 | 77.18 | 67.30 | 70.55 | 204.21 | 86.39 | 70.55 | – | 210.04 |
| 2 | 76.90 | 67.94 | 71.17 | 205.21 | 86.20 | 71.17 | – | 210.03 |
| 3 | 77.28 | 68.59 | 71.58 | 204.20 | 86.37 | 71.58 | – | 210.03 |
| 4 | 82.31 | 75.74 | 82.19 | 135.13 | 81.22 | 82.19 | – | 270.04 |
| 5 | 83.35 | 77.08 | 83.73 | 134.13 | 80.54 | 83.73 | – | 270.04 |
| 6 | 83.57 | 77.45 | 83.54 | 117.11 | 80.68 | 83.54 | – | 250.03 |
| 7 | 82.92 | 76.35 | 83.06 | 199.20 | 80.89 | 83.06 | – | 270.04 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T07:15:58Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.32 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.32 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is eba97f55849e87f1dc3e3d79bd27a88c41995231779ba522336d0ad3a5730d4d.

## Audit eight-card utilization through 2026-12-17T08:13Z · 2026-12-17T08:13:44Z

On all eight cards the latest time-weighted hour spans 61.79–69.23% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 61.79%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4510.18 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 72.25 | 61.79 | 61.79 | 204.21 | 83.23 | 61.79 | 59.25 | 210.04 |
| 1 | 73.57 | 62.35 | 62.35 | 204.21 | 83.48 | 62.35 | 60.52 | 210.04 |
| 2 | 73.47 | 62.66 | 62.66 | 205.21 | 83.32 | 62.66 | 61.56 | 210.03 |
| 3 | 73.91 | 63.35 | 63.35 | 204.20 | 83.31 | 63.35 | 62.47 | 210.03 |
| 4 | 78.92 | 68.16 | 68.16 | 135.13 | 77.93 | 68.16 | 68.01 | 270.04 |
| 5 | 79.96 | 69.23 | 69.23 | 137.17 | 77.18 | 69.23 | 68.14 | 270.04 |
| 6 | 79.94 | 68.74 | 68.74 | 137.18 | 77.43 | 68.74 | 68.20 | 250.03 |
| 7 | 79.55 | 68.77 | 68.77 | 199.20 | 77.79 | 68.77 | 68.50 | 270.04 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T08:13:44Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.33 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.33 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is cfe2bb9b9d61eca667f4ce16064e158194f68876f55aa58774a90584b8d05dd0.

## Audit eight-card utilization through 2026-12-17T08:45Z · 2026-12-17T08:45:51Z

On all eight cards the latest time-weighted hour spans 70.14–73.34% utilization. The longest sampled interval continuously below 70% on any card was 205.21 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 73.72 | 60.84 | 70.37 | 204.21 | 80.07 | 70.37 | 69.32 | 210.04 |
| 1 | 75.22 | 61.38 | 71.36 | 204.21 | 80.27 | 71.36 | 70.23 | 210.04 |
| 2 | 75.25 | 61.81 | 72.20 | 205.21 | 80.17 | 72.20 | 73.12 | 210.03 |
| 3 | 75.51 | 62.41 | 72.29 | 204.20 | 80.09 | 72.29 | 72.91 | 210.03 |
| 4 | 80.27 | 67.47 | 73.34 | 135.13 | 75.47 | 73.34 | 73.16 | 270.04 |
| 5 | 81.20 | 68.41 | 73.22 | 137.17 | 74.85 | 73.22 | 73.16 | 270.04 |
| 6 | 80.58 | 67.85 | 70.14 | 137.18 | 74.81 | 70.14 | 69.10 | 250.03 |
| 7 | 80.49 | 68.17 | 71.82 | 199.20 | 75.25 | 71.82 | 71.59 | 270.04 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T08:45:51Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.33 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.33 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 2122410a4b22655806b649dc5e0017eeb90debfd4cea23a10e003bcfb4eb7eef.

## Audit eight-card utilization through 2026-12-17T09:44Z · 2026-12-17T09:44:03Z

On all eight cards the latest time-weighted hour spans 73.11–77.06% utilization. The longest sampled interval continuously below 70% on any card was 323.89 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 74.62 | 60.84 | 76.49 | 232.08 | 77.00 | 76.49 | 76.95 | 260.04 |
| 1 | 75.30 | 61.38 | 74.86 | 323.89 | 76.78 | 74.86 | 74.86 | 320.06 |
| 2 | 75.32 | 61.81 | 75.42 | 317.35 | 76.72 | 75.42 | 75.75 | 310.06 |
| 3 | 75.96 | 62.41 | 77.06 | 244.25 | 76.72 | 77.06 | 75.79 | 240.05 |
| 4 | 79.27 | 67.47 | 75.21 | 235.29 | 72.83 | 75.21 | 71.89 | 370.07 |
| 5 | 79.98 | 68.41 | 74.96 | 276.35 | 72.15 | 74.96 | 72.90 | 410.10 |
| 6 | 79.59 | 67.85 | 73.11 | 252.84 | 72.12 | 73.11 | 73.84 | 360.07 |
| 7 | 79.38 | 68.17 | 73.24 | 261.86 | 72.52 | 73.24 | 72.17 | 390.07 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T09:44:03Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.46 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.46 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 3fb05bac1196f0ad79e3cceb9e0ff153ce606542ba3364c5ded0698eab35d430.

## Audit eight-card utilization through 2026-12-17T10:55Z · 2026-12-17T10:55:26Z

On all eight cards the latest time-weighted hour spans 68.07–70.29% utilization. The longest sampled interval continuously below 70% on any card was 538.40 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 74.01 | 60.84 | 68.07 | 538.40 | 76.53 | 68.07 | 68.92 | 540.14 |
| 1 | 74.95 | 61.38 | 69.85 | 530.44 | 76.39 | 69.85 | 70.26 | 530.14 |
| 2 | 74.92 | 61.81 | 69.83 | 525.43 | 76.36 | 69.83 | 71.08 | 520.14 |
| 3 | 75.39 | 62.41 | 69.66 | 533.44 | 76.33 | 69.66 | 69.75 | 530.14 |
| 4 | 77.97 | 67.47 | 68.51 | 483.26 | 73.26 | 68.51 | 68.65 | 530.14 |
| 5 | 78.79 | 68.41 | 69.76 | 473.26 | 72.64 | 69.76 | 70.86 | 520.14 |
| 6 | 78.56 | 67.85 | 70.29 | 466.25 | 72.65 | 70.29 | 69.04 | 520.14 |
| 7 | 78.30 | 68.17 | 69.69 | 475.26 | 73.00 | 69.69 | 70.12 | 530.14 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T10:55:26Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.46 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.46 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is ca92cb3a683287004f2adfc9d9496b762d75140baf7902616b47cac34087c5cb.

## Audit eight-card utilization through 2026-12-17T11:57Z · 2026-12-17T11:57:53Z

On all eight cards the latest time-weighted hour spans 83.02–93.13% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 75.11 | 60.84 | 83.02 | 566.46 | 78.56 | 83.02 | 80.00 | 570.14 |
| 1 | 76.15 | 61.38 | 84.71 | 558.46 | 78.43 | 84.71 | 82.49 | 560.14 |
| 2 | 76.08 | 61.81 | 84.58 | 554.45 | 78.40 | 84.58 | 82.48 | 550.14 |
| 3 | 76.48 | 62.41 | 84.19 | 561.46 | 78.38 | 84.19 | 79.29 | 560.14 |
| 4 | 79.40 | 65.70 | 91.16 | 483.26 | 75.65 | 91.16 | 90.89 | 610.19 |
| 5 | 80.30 | 67.02 | 92.61 | 473.26 | 75.11 | 92.61 | 93.06 | 600.20 |
| 6 | 80.19 | 67.81 | 93.13 | 466.25 | 75.05 | 93.13 | 91.94 | 600.20 |
| 7 | 79.84 | 66.81 | 92.37 | 475.26 | 75.36 | 92.37 | 92.93 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T11:57:53Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is b184187d588ed9187937124faf7c7af40074cfe36eea376b4add406f12b21fae.

## Audit eight-card utilization through 2026-12-17T12:57Z · 2026-12-17T12:57:42Z

On all eight cards the latest time-weighted hour spans 80.14–83.01% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 75.81 | 60.84 | 81.23 | 566.46 | 79.46 | 81.23 | 82.45 | 570.14 |
| 1 | 76.89 | 61.38 | 82.70 | 558.46 | 79.35 | 82.70 | 82.83 | 560.14 |
| 2 | 76.74 | 61.81 | 81.89 | 554.45 | 79.33 | 81.89 | 82.95 | 550.14 |
| 3 | 77.22 | 62.41 | 83.01 | 561.46 | 79.32 | 83.01 | 82.48 | 560.14 |
| 4 | 79.48 | 65.70 | 80.14 | 483.26 | 76.88 | 80.14 | 78.80 | 610.19 |
| 5 | 80.44 | 67.02 | 81.56 | 473.26 | 76.40 | 81.56 | 80.36 | 600.20 |
| 6 | 80.37 | 67.81 | 81.80 | 466.25 | 76.30 | 81.80 | 80.35 | 600.20 |
| 7 | 79.96 | 66.81 | 80.97 | 475.26 | 76.65 | 80.97 | 79.95 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T12:57:42Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is f1f46298b05f0c00851bb6f1872cb7a951d319b0952ea23ca37a6bf8320fc8c2.

## Audit eight-card utilization through 2026-12-17T13:59Z · 2026-12-17T13:59:57Z

On all eight cards the latest time-weighted hour spans 88.09–91.37% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.10 | 60.84 | 88.09 | 566.46 | 80.76 | 88.09 | 86.87 | 570.14 |
| 1 | 78.41 | 61.38 | 91.17 | 558.46 | 80.65 | 91.17 | 90.02 | 560.14 |
| 2 | 78.27 | 61.81 | 91.15 | 554.45 | 80.63 | 91.15 | 93.28 | 550.14 |
| 3 | 78.60 | 62.41 | 90.23 | 561.46 | 80.63 | 90.23 | 90.39 | 560.14 |
| 4 | 80.68 | 65.70 | 90.64 | 483.26 | 78.53 | 90.64 | 90.08 | 610.19 |
| 5 | 81.58 | 67.02 | 91.10 | 473.26 | 78.10 | 91.10 | 90.99 | 600.20 |
| 6 | 81.49 | 67.81 | 90.75 | 466.25 | 77.94 | 90.75 | 89.73 | 600.20 |
| 7 | 81.19 | 66.81 | 91.37 | 475.26 | 78.25 | 91.37 | 91.45 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T13:59:58Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is d8b4d27afe3a13b09cd81708fdfe7156749418e4e71f0ee7a3750fe0509b382d.

## Audit eight-card utilization through 2026-12-17T14:59Z · 2026-12-17T14:58:59Z

On all eight cards the latest time-weighted hour spans 77.44–83.68% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.12 | 60.84 | 77.44 | 566.46 | 81.27 | 77.44 | 77.87 | 570.14 |
| 1 | 78.44 | 61.38 | 79.00 | 558.46 | 81.18 | 79.00 | 79.57 | 560.14 |
| 2 | 78.26 | 61.81 | 78.30 | 554.45 | 81.16 | 78.30 | 80.01 | 550.14 |
| 3 | 78.59 | 62.41 | 78.61 | 561.46 | 81.14 | 78.61 | 77.11 | 560.14 |
| 4 | 80.79 | 65.70 | 82.02 | 483.26 | 79.19 | 82.02 | 80.53 | 610.19 |
| 5 | 81.72 | 67.02 | 83.14 | 473.26 | 78.76 | 83.14 | 82.33 | 600.20 |
| 6 | 81.68 | 67.81 | 83.68 | 466.25 | 78.64 | 83.68 | 82.54 | 600.20 |
| 7 | 81.35 | 66.81 | 83.12 | 475.26 | 78.93 | 83.12 | 81.34 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T14:59:00Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 650217c3e3663affc817ad54d5e4f048eaba0dc4bb264d91fccdda4633dffc86.

## Audit eight-card utilization through 2026-12-17T15:58Z · 2026-12-17T15:58:15Z

On all eight cards the latest time-weighted hour spans 82.13–86.78% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.55 | 60.84 | 82.13 | 566.46 | 81.95 | 82.13 | 83.00 | 570.14 |
| 1 | 78.96 | 61.38 | 84.53 | 558.46 | 81.87 | 84.53 | 84.81 | 560.14 |
| 2 | 78.74 | 61.81 | 84.03 | 554.45 | 81.85 | 84.03 | 85.08 | 550.14 |
| 3 | 79.13 | 62.41 | 84.93 | 561.46 | 81.84 | 84.93 | 84.99 | 560.14 |
| 4 | 81.19 | 65.70 | 85.63 | 483.26 | 80.12 | 85.63 | 83.83 | 610.19 |
| 5 | 82.11 | 67.02 | 86.52 | 473.26 | 79.66 | 86.52 | 83.85 | 600.20 |
| 6 | 82.08 | 67.81 | 86.52 | 466.25 | 79.56 | 86.52 | 85.84 | 600.20 |
| 7 | 81.80 | 66.81 | 86.78 | 475.26 | 79.83 | 86.78 | 86.44 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T15:58:17Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 7ef74980ab89b8407fd5a81d086dc1e4db43abc2bf40cdf394093530a47dba40.

## Audit eight-card utilization through 2026-12-17T16:58Z · 2026-12-17T16:58:10Z

On all eight cards the latest time-weighted hour spans 75.95–78.70% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 60.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.54 | 60.84 | 77.41 | 566.46 | 81.93 | 77.41 | 74.76 | 570.14 |
| 1 | 78.94 | 61.38 | 78.70 | 558.46 | 81.86 | 78.70 | 75.50 | 560.14 |
| 2 | 78.68 | 61.81 | 78.02 | 554.45 | 81.84 | 78.02 | 76.33 | 550.14 |
| 3 | 79.06 | 62.41 | 78.30 | 561.46 | 81.84 | 78.30 | 76.75 | 560.14 |
| 4 | 80.78 | 65.70 | 75.95 | 483.26 | 80.20 | 75.95 | 75.83 | 610.19 |
| 5 | 81.64 | 67.02 | 76.09 | 473.26 | 79.77 | 76.09 | 75.90 | 600.20 |
| 6 | 81.72 | 67.81 | 77.52 | 466.25 | 79.66 | 77.52 | 77.61 | 600.20 |
| 7 | 81.41 | 66.81 | 76.80 | 475.26 | 79.92 | 76.80 | 76.15 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T16:58:11Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 1.52 seconds. After including 0 actual readings across eight boards from the second stream, the largest interval was 1.52 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 52ff0f237cd8a63357aea1033372728021e70e2390a4f9fbe1be8e37527961b5.

## Audit eight-card utilization through 2026-12-17T20:19Z · 2026-12-17T20:20:08Z

On all eight cards the latest time-weighted hour spans 82.29–86.01% utilization. The longest sampled interval continuously below 70% on any card was 566.46 s. The lowest complete rolling hour since v4 training began was 59.84%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5970.92 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.28 | 59.84 | 82.29 | 566.46 | 82.58 | 82.29 | 83.31 | 570.14 |
| 1 | 78.79 | 60.99 | 84.65 | 558.46 | 82.53 | 84.65 | 86.65 | 560.14 |
| 2 | 78.44 | 60.56 | 83.59 | 554.45 | 82.53 | 83.59 | 85.37 | 550.14 |
| 3 | 78.92 | 61.80 | 84.49 | 561.46 | 82.53 | 84.49 | 84.80 | 560.14 |
| 4 | 80.18 | 63.39 | 85.32 | 483.26 | 81.11 | 85.32 | 85.45 | 610.19 |
| 5 | 80.92 | 64.32 | 86.01 | 473.26 | 80.67 | 86.01 | 87.27 | 600.20 |
| 6 | 81.42 | 67.81 | 85.91 | 466.25 | 80.86 | 85.91 | 87.11 | 600.20 |
| 7 | 80.76 | 63.84 | 85.99 | 475.26 | 80.82 | 85.99 | 85.91 | 610.20 |

The fine series starts at 2026-12-17T04:12:52Z and ends at 2026-12-17T20:19:42Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 346.61 seconds. After including 9 actual readings across eight boards from the second stream, the largest interval was 346.59 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-17T17:59:22Z | 2026-12-17T18:05:09Z | 346.60 | standard | 8 | 0–0 |
| fine | 2026-12-17T19:00:26Z | 2026-12-17T19:00:50Z | 23.86 | standard | 8 | 0–0 |
| standard | 2026-12-17T06:28:25Z | 2026-12-17T06:32:32Z | 247.39 | fine | 1976 | 0–100 |
| standard | 2026-12-17T17:59:13Z | 2026-12-17T18:05:09Z | 355.27 | fine | 72 | 62–100 |

Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is c1425d9f067162b4899904ebbe5b54a32872a6c4cf5e17875aadab00c9f92954.
