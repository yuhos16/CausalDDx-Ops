# TASK-004 · Audit eight-card utilization through 2026-12-16T07:49Z

## Audit eight-card utilization through 2026-12-16T07:49Z · 2026-12-16T07:49:51Z

On all eight cards the latest time-weighted hour spans 92.47–92.94% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.02 | 65.58 | 92.47 | 380.90 | 56.60 | 92.72 | 390.09 |
| 1 | 78.56 | 66.15 | 92.94 | 377.90 | 56.52 | 92.50 | 390.09 |
| 2 | 78.23 | 65.77 | 92.57 | 371.42 | 56.94 | 91.76 | 390.09 |
| 3 | 78.13 | 65.76 | 92.53 | 371.42 | 56.66 | 92.46 | 390.09 |
| 4 | 77.99 | 65.54 | 92.61 | 375.90 | 56.25 | 91.43 | 380.09 |
| 5 | 78.18 | 65.75 | 92.77 | 371.42 | 56.45 | 92.22 | 370.08 |
| 6 | 78.08 | 65.57 | 92.67 | 369.42 | 56.41 | 92.58 | 370.08 |
| 7 | 78.20 | 65.98 | 92.54 | 332.39 | 56.39 | 92.34 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T07:49:50Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 6f77f0a1cad95cf7e130cf31cc1ad3e749a257dd64f0030ceceb2a95f83ae79a.

## Audit eight-card utilization through 2026-12-16T08:22Z · 2026-12-16T08:22:40Z

On all eight cards the latest time-weighted hour spans 85.92–87.20% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.30 | 65.58 | 86.69 | 380.90 | 61.40 | – | 390.09 |
| 1 | 78.84 | 66.15 | 87.20 | 377.90 | 61.40 | – | 390.09 |
| 2 | 78.54 | 65.77 | 87.02 | 371.42 | 61.80 | – | 390.09 |
| 3 | 78.26 | 65.76 | 86.38 | 371.42 | 61.49 | – | 390.09 |
| 4 | 77.95 | 65.54 | 85.92 | 375.90 | 59.24 | – | 380.09 |
| 5 | 78.31 | 65.75 | 86.49 | 371.42 | 59.38 | – | 370.08 |
| 6 | 78.25 | 65.57 | 86.57 | 369.42 | 59.27 | – | 370.08 |
| 7 | 78.30 | 65.98 | 86.33 | 332.39 | 59.37 | – | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T08:22:39Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 6efe923d7d1f107506f1051556e0e7ded6faa97efbf6df0ecf9a731cff258762.

## Audit eight-card utilization through 2026-12-16T09:02Z · 2026-12-16T09:02:12Z

On all eight cards the latest time-weighted hour spans 74.69–76.45% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.31 | 65.58 | 75.23 | 380.90 | 65.97 | – | 390.09 |
| 1 | 78.06 | 66.15 | 76.33 | 377.90 | 65.97 | – | 390.09 |
| 2 | 77.51 | 65.77 | 75.35 | 371.42 | 66.25 | – | 390.09 |
| 3 | 77.53 | 65.76 | 75.74 | 371.42 | 66.10 | – | 390.09 |
| 4 | 77.14 | 65.54 | 74.69 | 375.90 | 61.74 | – | 380.09 |
| 5 | 77.86 | 65.75 | 76.45 | 371.42 | 61.62 | – | 370.08 |
| 6 | 77.68 | 65.57 | 76.05 | 369.42 | 61.41 | – | 370.08 |
| 7 | 77.85 | 65.98 | 76.42 | 332.39 | 61.63 | – | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T09:02:12Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is dd28e6b3bade412dbeef132115984e5fe8a8abf8c30ad6dffa2cd1e114da68c3.

## Audit eight-card utilization through 2026-12-16T09:55Z · 2026-12-16T09:55:44Z

On all eight cards the latest time-weighted hour spans 88.39–91.21% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.83 | 65.58 | 88.39 | 380.90 | 71.81 | 89.70 | 390.09 |
| 1 | 81.04 | 66.15 | 91.21 | 377.90 | 71.81 | 92.27 | 390.09 |
| 2 | 80.49 | 65.77 | 90.56 | 371.42 | 72.01 | 91.68 | 390.09 |
| 3 | 80.39 | 65.76 | 89.94 | 371.42 | 71.90 | 89.76 | 390.09 |
| 4 | 80.03 | 65.54 | 89.83 | 375.90 | 68.76 | 88.62 | 380.09 |
| 5 | 80.58 | 65.75 | 90.18 | 371.42 | 68.45 | 90.88 | 370.08 |
| 6 | 80.70 | 65.57 | 91.16 | 369.42 | 68.35 | 91.65 | 370.08 |
| 7 | 80.73 | 65.98 | 90.97 | 332.39 | 68.61 | 92.37 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T09:55:44Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 7ea207c08eb3fe3756139d9996b3b2f134a695b7fcd40462180b0fd38621ec45.

## Audit eight-card utilization through 2026-12-16T10:54Z · 2026-12-16T10:54:46Z

On all eight cards the latest time-weighted hour spans 66.77–70.11% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.54%. The startup and transition periods are included. Continuous low activity and a low hourly mean are different conditions.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.15 | 65.58 | 66.77 | 380.90 | 73.07 | 66.19 | 390.09 |
| 1 | 78.31 | 66.15 | 67.82 | 377.90 | 73.07 | 67.05 | 390.09 |
| 2 | 77.64 | 65.77 | 66.80 | 371.42 | 73.26 | 65.23 | 390.09 |
| 3 | 77.86 | 65.76 | 68.03 | 371.42 | 73.22 | 66.74 | 390.09 |
| 4 | 77.46 | 65.54 | 67.61 | 375.90 | 70.24 | 65.82 | 380.09 |
| 5 | 78.26 | 65.75 | 69.41 | 371.42 | 69.91 | 69.39 | 370.08 |
| 6 | 78.52 | 65.57 | 70.11 | 369.42 | 69.77 | 68.70 | 370.08 |
| 7 | 78.20 | 65.98 | 68.52 | 332.39 | 70.06 | 68.98 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T10:54:46Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 92b8e2e8ce5ad159b8f80d4dfc8a714559e8cfc7f15b73bc27c127b2ab6e4f7d.

## Audit eight-card utilization through 2026-12-16T11:35Z · 2026-12-16T11:35:58Z

On all eight cards the latest time-weighted hour spans 72.18–77.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 76.19 | 65.27 | 72.18 | 380.90 | 72.86 | 69.29 | 390.09 |
| 1 | 77.35 | 66.15 | 73.47 | 377.90 | 72.90 | 72.29 | 390.09 |
| 2 | 76.64 | 65.41 | 72.50 | 371.42 | 73.09 | 69.85 | 390.09 |
| 3 | 77.03 | 65.76 | 73.75 | 371.42 | 73.02 | 71.63 | 390.09 |
| 4 | 76.39 | 65.54 | 74.78 | 375.90 | 70.13 | 73.68 | 380.09 |
| 5 | 77.36 | 65.75 | 76.82 | 371.42 | 69.83 | 76.45 | 370.08 |
| 6 | 77.64 | 65.57 | 77.36 | 369.42 | 69.68 | 75.76 | 370.08 |
| 7 | 76.98 | 65.98 | 74.74 | 332.39 | 69.81 | 74.69 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T11:35:58Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is b2ff6a92f0b2df9b7bd732e7f35217f9f933ca46eaa4d96ddd76bf12021d5a51.

## Audit eight-card utilization through 2026-12-16T12:33Z · 2026-12-16T12:33:42Z

On all eight cards the latest time-weighted hour spans 83.51–91.46% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.28 | 65.27 | 83.51 | 380.90 | 75.62 | 83.18 | 390.09 |
| 1 | 78.55 | 66.15 | 85.40 | 377.90 | 75.66 | 84.97 | 390.09 |
| 2 | 77.83 | 65.41 | 84.56 | 371.42 | 75.81 | 83.40 | 390.09 |
| 3 | 78.24 | 65.76 | 85.09 | 371.42 | 75.75 | 87.30 | 390.09 |
| 4 | 78.39 | 65.54 | 90.08 | 375.90 | 73.41 | 89.93 | 380.09 |
| 5 | 79.41 | 65.75 | 91.46 | 371.42 | 73.05 | 92.21 | 370.08 |
| 6 | 79.63 | 65.57 | 91.39 | 369.42 | 72.97 | 91.08 | 370.08 |
| 7 | 79.05 | 65.98 | 91.26 | 332.39 | 73.04 | 92.10 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T12:33:43Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 9bc16eb76b74791d83269fc83c192dc08a8ae5176bea28f3b8b18d0d055f0c8a.

## Audit eight-card utilization through 2026-12-16T13:34Z · 2026-12-16T13:34:03Z

On all eight cards the latest time-weighted hour spans 81.42–84.86% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.83 | 65.27 | 81.42 | 380.90 | 77.09 | 79.34 | 390.09 |
| 1 | 79.14 | 66.15 | 82.97 | 377.90 | 77.14 | 82.33 | 390.09 |
| 2 | 78.40 | 65.41 | 81.99 | 371.42 | 77.24 | 81.06 | 390.09 |
| 3 | 78.85 | 65.76 | 82.78 | 371.42 | 77.23 | 83.92 | 390.09 |
| 4 | 79.13 | 65.54 | 83.90 | 375.90 | 75.28 | 82.82 | 380.09 |
| 5 | 80.11 | 65.75 | 84.66 | 371.42 | 74.92 | 84.01 | 370.08 |
| 6 | 80.33 | 65.57 | 84.86 | 369.42 | 74.89 | 83.68 | 370.08 |
| 7 | 79.75 | 65.98 | 84.28 | 332.39 | 74.86 | 85.01 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T13:34:03Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 3ef3342cd07ff4d9a65b5c1ef262809ecfb77a2451ba0cffb4062adfd36880e9.

## Audit eight-card utilization through 2026-12-16T14:33Z · 2026-12-16T14:33:55Z

On all eight cards the latest time-weighted hour spans 85.42–92.81% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 10 s series latest hour % | 10 s series longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.71 | 65.27 | 85.42 | 380.90 | 78.79 | 86.91 | 390.09 |
| 1 | 80.17 | 66.15 | 87.95 | 377.90 | 78.82 | 91.51 | 390.09 |
| 2 | 79.41 | 65.41 | 87.12 | 371.42 | 78.91 | 87.31 | 390.09 |
| 3 | 79.77 | 65.76 | 86.70 | 371.42 | 78.91 | 90.09 | 390.09 |
| 4 | 80.52 | 65.54 | 91.05 | 375.90 | 77.32 | 92.73 | 380.09 |
| 5 | 81.52 | 65.75 | 92.23 | 371.42 | 76.92 | 90.81 | 370.08 |
| 6 | 81.72 | 65.57 | 92.18 | 369.42 | 76.91 | 92.61 | 370.08 |
| 7 | 81.27 | 65.98 | 92.81 | 332.39 | 76.84 | 92.43 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T14:33:55Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest interval between fine readings was 24.02 seconds. The 1 s sampler restarted shortly after 07:45 UTC. The independent 10 s series recorded eight utilization readings in each of the intervening samples at 07:45:05 and 07:45:15 UTC, ranging from 89% to 100%. The standard sampler also restarted just after 08:03 UTC. Each series is evaluated independently. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

We retain the two records separately. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 27fa2f45a4ceb836e500c909e3bf247a236abf5b5ce7aa4cd28f7e4fa30df41d.

## Audit eight-card utilization through 2026-12-16T15:08Z · 2026-12-16T15:08:08Z

On all eight cards the latest time-weighted hour spans 78.52–83.19% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.47 | 65.27 | 78.52 | 380.90 | 79.02 | – | 81.25 | 390.09 |
| 1 | 79.84 | 66.15 | 79.80 | 377.90 | 79.09 | – | 82.71 | 390.09 |
| 2 | 79.12 | 65.41 | 79.37 | 371.42 | 79.16 | – | 79.42 | 390.09 |
| 3 | 79.56 | 65.76 | 80.07 | 371.42 | 79.15 | – | 82.12 | 390.09 |
| 4 | 80.17 | 65.54 | 81.64 | 375.90 | 77.57 | – | 82.16 | 380.09 |
| 5 | 81.14 | 65.75 | 82.48 | 371.42 | 77.21 | – | 81.97 | 370.08 |
| 6 | 81.38 | 65.57 | 82.96 | 369.42 | 77.19 | – | 84.30 | 370.08 |
| 7 | 80.96 | 65.98 | 83.19 | 332.39 | 77.14 | – | 83.60 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T15:08:09Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 488 actual readings across eight boards from the second stream, the largest interval was 10.02 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is e21d7cf212a52eaa59db595d11cb4f73be475fff53a62977836d785bfdaa5f37.

## Audit eight-card utilization through 2026-12-16T16:08Z · 2026-12-16T16:08:12Z

On all eight cards the latest time-weighted hour spans 83.44–88.91% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.28 | 65.27 | 86.70 | 380.90 | 80.27 | 86.70 | 86.19 | 390.09 |
| 1 | 80.74 | 66.15 | 88.91 | 377.90 | 80.33 | 88.91 | 89.48 | 390.09 |
| 2 | 80.05 | 65.41 | 88.47 | 371.42 | 80.39 | 88.47 | 88.72 | 390.09 |
| 3 | 80.41 | 65.76 | 88.14 | 371.42 | 80.39 | 88.14 | 86.70 | 390.09 |
| 4 | 80.51 | 65.54 | 83.64 | 375.90 | 79.05 | 83.64 | 84.87 | 380.09 |
| 5 | 81.37 | 65.75 | 83.44 | 371.42 | 78.65 | 83.44 | 84.50 | 370.08 |
| 6 | 81.70 | 65.57 | 84.66 | 369.42 | 78.63 | 84.66 | 85.63 | 370.08 |
| 7 | 81.31 | 65.98 | 84.52 | 332.39 | 78.59 | 84.52 | 85.77 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T16:08:12Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 488 actual readings across eight boards from the second stream, the largest interval was 10.02 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 2033b53b64a8c447c9033d8f06cc010c6d6966cb824502f1359e4cb5a1fbbbe3.

## Audit eight-card utilization through 2026-12-16T17:08Z · 2026-12-16T17:08:10Z

On all eight cards the latest time-weighted hour spans 79.26–81.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.28 | 65.27 | 79.29 | 380.90 | 80.83 | 79.29 | 81.92 | 390.09 |
| 1 | 80.62 | 66.15 | 79.39 | 377.90 | 80.86 | 79.39 | 81.14 | 390.09 |
| 2 | 79.97 | 65.41 | 79.26 | 371.42 | 80.94 | 79.26 | 81.88 | 390.09 |
| 3 | 80.33 | 65.76 | 79.58 | 371.42 | 80.95 | 79.58 | 80.96 | 390.09 |
| 4 | 80.50 | 65.54 | 80.43 | 375.90 | 79.69 | 80.43 | 80.74 | 380.09 |
| 5 | 81.33 | 65.75 | 80.91 | 371.42 | 79.26 | 80.91 | 81.53 | 370.08 |
| 6 | 81.67 | 65.57 | 81.36 | 369.42 | 79.25 | 81.36 | 80.13 | 370.08 |
| 7 | 81.27 | 65.98 | 80.78 | 332.39 | 79.25 | 80.78 | 81.06 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T17:08:12Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 488 actual readings across eight boards from the second stream, the largest interval was 10.02 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is f3173c483ae406fc0e863ca5e91fcce830d419b6997838351c7f4750fba1ae8a.

## Audit eight-card utilization through 2026-12-16T18:08Z · 2026-12-16T18:08:14Z

On all eight cards the latest time-weighted hour spans 85.13–91.17% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.76 | 65.27 | 85.13 | 380.90 | 81.72 | 85.13 | 85.45 | 390.09 |
| 1 | 81.19 | 66.15 | 87.58 | 377.90 | 81.75 | 87.58 | 89.32 | 390.09 |
| 2 | 80.51 | 65.41 | 86.48 | 371.42 | 81.83 | 86.48 | 88.79 | 390.09 |
| 3 | 80.85 | 65.76 | 86.62 | 371.42 | 81.83 | 86.62 | 87.68 | 390.09 |
| 4 | 81.22 | 65.54 | 89.12 | 375.90 | 80.75 | 89.12 | 90.38 | 380.09 |
| 5 | 82.12 | 65.75 | 90.92 | 371.42 | 80.29 | 90.92 | 92.63 | 370.08 |
| 6 | 82.45 | 65.57 | 91.17 | 369.42 | 80.32 | 91.17 | 92.56 | 370.08 |
| 7 | 82.05 | 65.98 | 90.79 | 332.39 | 80.29 | 90.79 | 91.10 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T18:08:14Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 488 actual readings across eight boards from the second stream, the largest interval was 10.02 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 899cb8c7c7db12e5fae57a1a044022418363f9d47f5641b22d6998cab5c700cb.

## Audit eight-card utilization through 2026-12-16T19:07Z · 2026-12-16T19:07:50Z

On all eight cards the latest time-weighted hour spans 79.69–83.63% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.93 | 65.27 | 81.92 | 380.90 | 82.08 | 82.40 | 81.52 | 390.09 |
| 1 | 81.37 | 66.15 | 83.63 | 377.90 | 82.12 | 83.63 | 83.12 | 390.09 |
| 2 | 80.61 | 65.41 | 81.90 | 371.42 | 82.16 | 81.90 | 81.80 | 390.09 |
| 3 | 81.01 | 65.76 | 83.05 | 371.42 | 82.19 | 83.05 | 84.27 | 390.09 |
| 4 | 81.10 | 65.54 | 79.69 | 375.90 | 81.24 | 79.69 | 80.79 | 380.09 |
| 5 | 82.01 | 65.75 | 80.82 | 371.42 | 80.77 | 80.82 | 81.58 | 370.08 |
| 6 | 82.41 | 65.57 | 81.94 | 369.42 | 80.84 | 81.94 | 81.55 | 370.08 |
| 7 | 81.94 | 65.98 | 80.71 | 332.39 | 80.79 | 80.71 | 80.63 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T19:07:52Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 8567cbf9c86f18124cd2e37990afb816b81626dde1eb81096b6bf542f1cdcd01.

## Audit eight-card utilization through 2026-12-16T20:07Z · 2026-12-16T20:07:33Z

On all eight cards the latest time-weighted hour spans 78.09–81.64% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.89 | 65.27 | 79.42 | 380.90 | 82.03 | 79.42 | 78.73 | 390.09 |
| 1 | 81.39 | 66.15 | 81.64 | 377.90 | 82.07 | 81.64 | 80.39 | 390.09 |
| 2 | 80.63 | 65.41 | 80.97 | 371.42 | 82.11 | 80.97 | 79.99 | 390.09 |
| 3 | 80.98 | 65.76 | 80.60 | 371.42 | 82.14 | 80.60 | 79.17 | 390.09 |
| 4 | 80.88 | 65.54 | 78.09 | 375.90 | 81.35 | 78.09 | 76.15 | 380.09 |
| 5 | 81.76 | 65.75 | 78.52 | 371.42 | 80.89 | 78.52 | 79.78 | 370.08 |
| 6 | 82.10 | 65.57 | 78.15 | 369.42 | 80.93 | 78.15 | 80.12 | 370.08 |
| 7 | 81.73 | 65.98 | 78.94 | 332.39 | 80.91 | 78.94 | 77.54 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T20:07:33Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 212081c39fd46ec686decba339a662c2a71d117dae5384630cf95c0462853776.

## Audit eight-card utilization through 2026-12-16T21:08Z · 2026-12-16T21:08:13Z

On all eight cards the latest time-weighted hour spans 81.55–83.36% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 80.10 | 65.27 | 83.03 | 380.90 | 80.90 | 83.03 | 83.35 | 390.09 |
| 1 | 81.53 | 66.15 | 83.36 | 377.90 | 80.85 | 83.36 | 84.79 | 390.09 |
| 2 | 80.76 | 65.41 | 82.54 | 371.42 | 80.82 | 82.54 | 82.60 | 390.09 |
| 3 | 81.12 | 65.76 | 82.94 | 371.42 | 80.88 | 82.94 | 83.13 | 390.09 |
| 4 | 81.01 | 65.54 | 82.78 | 375.90 | 80.13 | 82.78 | 81.32 | 380.09 |
| 5 | 81.88 | 65.75 | 83.36 | 371.42 | 79.73 | 83.36 | 84.26 | 370.08 |
| 6 | 82.07 | 65.57 | 81.55 | 369.42 | 79.70 | 81.55 | 81.25 | 370.08 |
| 7 | 81.72 | 65.98 | 81.64 | 332.39 | 79.70 | 81.64 | 81.04 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T21:08:14Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is d2030078d8cdfaa20b62dc048603c7a66cfcbd14434bbf5ee537951a19c59489.

## Audit eight-card utilization through 2026-12-16T22:08Z · 2026-12-16T22:08:09Z

On all eight cards the latest time-weighted hour spans 88.11–88.92% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 80.61 | 65.27 | 88.11 | 380.90 | 79.78 | 88.11 | 87.30 | 390.09 |
| 1 | 81.97 | 66.15 | 88.55 | 377.90 | 79.68 | 88.55 | 88.31 | 390.09 |
| 2 | 81.27 | 65.41 | 88.92 | 371.42 | 79.72 | 88.92 | 88.92 | 390.09 |
| 3 | 81.60 | 65.76 | 88.89 | 371.42 | 79.76 | 88.89 | 88.88 | 390.09 |
| 4 | 81.47 | 65.54 | 88.39 | 375.90 | 79.03 | 88.39 | 87.70 | 380.09 |
| 5 | 82.30 | 65.75 | 88.59 | 371.42 | 78.62 | 88.59 | 88.71 | 370.08 |
| 6 | 82.47 | 65.57 | 88.42 | 369.42 | 78.63 | 88.42 | 89.16 | 370.08 |
| 7 | 82.17 | 65.98 | 88.78 | 332.39 | 78.62 | 88.78 | 89.05 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T22:08:11Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is ff83cad0ef5abf72f338c5597fcad0baaa5291aae3dfd3f4c4ba34bd50e88f5f.

## Audit eight-card utilization through 2026-12-16T23:07Z · 2026-12-16T23:07:48Z

On all eight cards the latest time-weighted hour spans 71.93–75.40% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 65.27%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 80.09 | 65.27 | 71.93 | 380.90 | 79.09 | 71.93 | 72.93 | 390.09 |
| 1 | 81.47 | 66.15 | 73.52 | 377.90 | 79.05 | 73.52 | 73.80 | 390.09 |
| 2 | 80.79 | 65.41 | 73.11 | 371.42 | 79.13 | 73.11 | 73.91 | 390.09 |
| 3 | 81.11 | 65.76 | 73.31 | 371.42 | 79.19 | 73.31 | 74.34 | 390.09 |
| 4 | 81.06 | 65.54 | 74.53 | 375.90 | 78.21 | 74.53 | 72.77 | 380.09 |
| 5 | 81.89 | 65.75 | 75.40 | 371.42 | 77.77 | 75.40 | 74.93 | 370.08 |
| 6 | 82.04 | 65.57 | 75.14 | 369.42 | 77.81 | 75.14 | 76.16 | 370.08 |
| 7 | 81.75 | 65.98 | 75.10 | 332.39 | 77.88 | 75.10 | 75.78 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-16T23:07:50Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 4acd15379bcfe1595d40b7ec9e7e4812e22a3e2f6a28073da74a948493e98c1e.

## Audit eight-card utilization through 2026-12-17T00:07Z · 2026-12-17T00:07:55Z

On all eight cards the latest time-weighted hour spans 69.83–85.60% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 62.33%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 79.53 | 62.33 | 69.83 | 380.90 | 79.31 | 69.83 | 68.28 | 390.09 |
| 1 | 80.88 | 63.58 | 70.79 | 377.90 | 79.29 | 70.79 | 71.20 | 390.09 |
| 2 | 80.30 | 63.65 | 71.86 | 371.42 | 79.33 | 71.86 | 71.14 | 390.09 |
| 3 | 80.60 | 63.89 | 71.79 | 371.42 | 79.42 | 71.79 | 72.11 | 390.09 |
| 4 | 81.16 | 65.54 | 82.80 | 375.90 | 77.82 | 82.80 | 81.87 | 380.09 |
| 5 | 82.10 | 65.75 | 85.60 | 371.42 | 77.35 | 85.60 | 86.06 | 370.08 |
| 6 | 82.23 | 65.57 | 85.50 | 369.42 | 77.38 | 85.50 | 86.24 | 370.08 |
| 7 | 81.94 | 65.98 | 85.11 | 332.39 | 77.46 | 85.11 | 85.46 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T00:07:57Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 3e8280c401cbeacefa87144241554ca8aa9100d6e5326a7b2c03a3980f494459.

## Audit eight-card utilization through 2026-12-17T00:58Z · 2026-12-17T00:58:28Z

On all eight cards the latest time-weighted hour spans 61.46–70.68% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.42%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3438.00 s on GPU 0, from 2026-12-16T10:36:54Z through 2026-12-16T11:34:12Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.76 | 61.42 | 61.46 | 380.90 | 79.20 | 61.46 | 62.99 | 390.09 |
| 1 | 80.09 | 62.20 | 62.22 | 377.90 | 79.23 | 62.22 | 63.78 | 390.09 |
| 2 | 79.53 | 62.11 | 62.12 | 371.42 | 79.27 | 62.12 | 65.07 | 390.09 |
| 3 | 79.86 | 62.88 | 62.96 | 371.42 | 79.30 | 62.96 | 63.84 | 390.09 |
| 4 | 80.71 | 65.54 | 69.40 | 375.90 | 77.42 | 69.40 | 68.33 | 380.09 |
| 5 | 81.59 | 65.75 | 69.38 | 371.42 | 76.91 | 69.38 | 69.25 | 370.08 |
| 6 | 81.78 | 65.57 | 70.68 | 369.42 | 76.96 | 70.68 | 70.93 | 370.08 |
| 7 | 81.47 | 65.98 | 69.68 | 332.39 | 77.03 | 69.68 | 69.32 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T00:58:29Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 28e83595dc5f8df18d79fb684179f6656c3061f3118202aa58f53b542044edb3.

## Audit eight-card utilization through 2026-12-17T01:17Z · 2026-12-17T01:17:48Z

On all eight cards the latest time-weighted hour spans 63.29–76.73% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 3614.65 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:17:49Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.62 | 61.19 | 63.29 | 380.90 | 79.32 | 63.29 | 64.89 | 390.09 |
| 1 | 79.95 | 62.06 | 64.42 | 377.90 | 79.35 | 64.42 | 66.33 | 390.09 |
| 2 | 79.40 | 61.94 | 64.41 | 371.42 | 79.37 | 64.41 | 64.92 | 390.09 |
| 3 | 79.72 | 62.76 | 65.19 | 371.42 | 79.41 | 65.19 | 66.07 | 390.09 |
| 4 | 80.76 | 65.54 | 75.12 | 375.90 | 77.34 | 75.12 | 74.36 | 380.09 |
| 5 | 81.63 | 65.75 | 75.05 | 371.42 | 76.83 | 75.05 | 75.56 | 370.08 |
| 6 | 81.86 | 65.57 | 76.73 | 369.42 | 76.88 | 76.73 | 76.19 | 370.08 |
| 7 | 81.55 | 65.98 | 76.08 | 332.39 | 76.98 | 76.08 | 75.52 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T01:17:49Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is fa62c6e1e20b8e322c42b4c67755925841359173c8f1ee50868a6e5e1d51ec44.

## Audit eight-card utilization through 2026-12-17T01:58Z · 2026-12-17T01:58:12Z

On all eight cards the latest time-weighted hour spans 69.51–80.57% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4528.55 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:33:03Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 78.30 | 61.19 | 69.51 | 380.90 | 79.45 | 69.51 | 70.51 | 390.09 |
| 1 | 79.60 | 62.06 | 70.25 | 377.90 | 79.47 | 70.25 | 72.36 | 390.09 |
| 2 | 79.11 | 61.94 | 71.13 | 371.42 | 79.47 | 71.13 | 71.59 | 390.09 |
| 3 | 79.39 | 62.76 | 70.52 | 371.42 | 79.51 | 70.52 | 71.21 | 390.09 |
| 4 | 80.62 | 65.54 | 79.01 | 375.90 | 77.13 | 79.01 | 76.75 | 380.09 |
| 5 | 81.47 | 65.75 | 79.14 | 371.42 | 76.63 | 79.14 | 78.86 | 370.08 |
| 6 | 81.70 | 65.57 | 80.21 | 369.42 | 76.68 | 80.21 | 80.26 | 370.08 |
| 7 | 81.43 | 65.98 | 80.57 | 332.39 | 76.83 | 80.57 | 79.97 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T01:58:13Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is c8a054b5f163cf6e242a33c953500514777e409a7b1cd6d2e59a9623d32183ac.

## Audit eight-card utilization through 2026-12-17T02:59Z · 2026-12-17T02:59:05Z

On all eight cards the latest time-weighted hour spans 66.94–70.03% utilization. The longest sampled interval continuously below 70% on any card was 380.90 s. The lowest complete rolling hour since the pivot was 61.19%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 4528.55 s on GPU 0, from 2026-12-17T00:17:35Z through 2026-12-17T01:33:03Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.90 | 61.19 | 70.03 | 380.90 | 78.47 | 70.03 | 68.25 | 390.09 |
| 1 | 79.04 | 62.06 | 68.05 | 377.90 | 78.40 | 68.05 | 69.60 | 390.09 |
| 2 | 78.58 | 61.94 | 68.13 | 371.42 | 78.41 | 68.13 | 68.97 | 390.09 |
| 3 | 78.85 | 62.76 | 68.08 | 371.42 | 78.38 | 68.08 | 70.13 | 390.09 |
| 4 | 79.97 | 64.61 | 67.00 | 375.90 | 76.18 | 67.00 | 68.86 | 380.09 |
| 5 | 80.77 | 64.43 | 66.94 | 371.42 | 75.63 | 66.94 | 67.75 | 370.08 |
| 6 | 81.03 | 65.31 | 67.55 | 369.42 | 75.75 | 67.55 | 68.95 | 370.08 |
| 7 | 80.76 | 65.23 | 67.45 | 332.39 | 75.89 | 67.45 | 68.66 | 380.09 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T02:59:06Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 8ad700ff0f9354ff263b50a86804bea104358eb54e8692f50aa4980a4dfb464d.

## Audit eight-card utilization through 2026-12-17T03:33Z · 2026-12-17T03:33:16Z

On all eight cards the latest time-weighted hour spans 57.13–58.89% utilization. The longest sampled interval continuously below 70% on any card was 618.37 s. The lowest complete rolling hour since the pivot was 55.04%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 5076.91 s on GPU 1, from 2026-12-17T02:08:40Z through 2026-12-17T03:33:17Z. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention.

| GPU | Mean % | Lowest hour % | Latest hour % | Longest below 70% (s) | Memory % | 1 s only latest hour % | 10 s only latest hour % | 10 s only longest below 70% (s) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 77.17 | 57.63 | 58.36 | 616.33 | 77.32 | 58.36 | 56.49 | 740.43 |
| 1 | 78.31 | 55.96 | 58.06 | 614.33 | 77.23 | 58.06 | 59.43 | 620.07 |
| 2 | 77.88 | 56.26 | 58.89 | 618.37 | 77.25 | 58.89 | 59.50 | 620.07 |
| 3 | 78.12 | 56.20 | 58.11 | 617.37 | 77.22 | 58.11 | 59.29 | 690.08 |
| 4 | 79.20 | 55.15 | 57.13 | 612.30 | 75.08 | 57.13 | 58.67 | 620.07 |
| 5 | 80.00 | 55.04 | 57.42 | 610.50 | 74.54 | 57.42 | 58.08 | 700.11 |
| 6 | 80.23 | 55.51 | 57.57 | 617.37 | 74.64 | 57.57 | 57.68 | 700.08 |
| 7 | 79.97 | 55.42 | 57.41 | 618.37 | 74.80 | 57.41 | 59.08 | 620.07 |

The fine series starts at 2026-12-16T06:00:00Z and ends at 2026-12-17T03:33:17Z. Each sample is weighted by the elapsed interval until the next sample. Exclude gaps above 30 seconds from rolling windows. The largest raw fine interval was 573.93 seconds. After including 489 actual readings across eight boards from the second stream, the largest interval was 20.80 seconds. The independent one-second and ten-second estimates are also shown without substitution. An unavailable hour is marked with a dash. The table lists gaps over three seconds in the fine series and over thirty seconds in the standard series, with the number and range of readings across all eight cards in the other series.

| Stream | Last UTC | Next UTC | Gap s | Other stream | Readings | Min–max % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| fine | 2026-12-16T07:45:02Z | 2026-12-16T07:45:26Z | 23.96 | standard | 24 | 89–100 |
| fine | 2026-12-16T14:56:14Z | 2026-12-16T15:05:48Z | 573.87 | standard | 464 | 0–100 |
| fine | 2026-12-16T19:00:26Z | 2026-12-16T19:00:47Z | 20.80 | standard | 8 | 0–100 |
| standard | 2026-12-16T08:01:55Z | 2026-12-16T08:03:25Z | 89.68 | fine | 720 | 0–100 |

The one-second sampler exited with code zero after the 14:56:14 UTC sample on December 16. The sampler restarted at 15:05:46 UTC and produced the next complete sample at 15:05:48 UTC. Each GPU has 58 intervening readings in the ten-second log. Training continued. We retain both raw records separately and use no invented observations. Hardware activity does not measure model throughput or clinical quality.

The raw counters remain local. The aggregate SHA-256 is 61efeedba371a77224fc59be2444516c6c86bb0a93d38aad002db270f9ecfbd8.
