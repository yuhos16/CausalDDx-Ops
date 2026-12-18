# TASK-008 · Cross-score the first 200 updates on matched training prompts

## Cross-score the first 200 updates on matched training prompts · 2026-12-18T04:36:57Z

Across the first 200 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +66.64 from v4 to v6. Rewarded false present mentions changed by +20.94. On SkinCon the corresponding changes were -73.33 and -1.56. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan.

### What changed in the positive rewards

- For all Derm7pt prompts the change in rewarded false presence per 1,000 replies was +20.94 overall, +13.95 from the scoring rule, +6.84 from the generated claims and +0.16 residual.
- For free diagnosis of single-positive Derm7pt cases the change for rewarded true presence was +42.94 overall, +40.26 from the scoring rule, +10.35 from the generated claims and -7.67 residual. The corresponding false-presence change was +43.71 overall, +30.29 from the scoring rule, +13.42 from the generated claims and -0.00 residual.
- On SkinCon the change in rewarded true presence was -73.33 overall, -75.10 from the scoring rule, +0.52 from the generated claims and +1.25 residual. The corresponding false-presence change was -1.56 overall, -2.86 from the scoring rule, +1.09 from the generated claims and +0.21 residual.

### Live rewards per 1,000 training responses

Replayed both saved streams against their original claim receipts and verified the four-rank prompt order. The two count columns give positive payments over all labelled mentions of that sign and correctness, including repeat penalties. The rates and changes use all generated responses in that panel as their denominator. Multiple claims can come from one response. Never count an unlabelled claim as a contradiction. The single-positive panel overlaps free diagnosis. Derm7pt combines free diagnosis with direct checklist prompts.

| Training panel | Claim | Groups | Responses | v4 paid / claims | v6 paid / claims | v4 rate | v6 rate | Change per 1,000 and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 341 | 12800 | 1983/3143 | 2836/3775 | 154.92 | 221.56 | +66.64 [+47.45, +87.21] |
| Derm7pt | false present | 341 | 12800 | 46/571 | 314/947 | 3.59 | 24.53 | +20.94 [+12.61, +30.18] |
| Derm7pt | true absent | 341 | 12800 | 15420/19654 | 14517/18982 | 1204.69 | 1134.14 | -70.55 [-103.60, -37.58] |
| Derm7pt | false absent | 341 | 12800 | 241/2186 | 325/1861 | 18.83 | 25.39 | +6.56 [+0.39, +12.72] |
| Free diagnosis | true present | 341 | 6400 | 1294/2133 | 2087/2685 | 202.19 | 326.09 | +123.91 [+90.42, +159.94] |
| Free diagnosis | false present | 341 | 6400 | 38/398 | 267/714 | 5.94 | 41.72 | +35.78 [+21.41, +51.50] |
| Free diagnosis | true absent | 341 | 6400 | 12126/15115 | 11017/14503 | 1894.69 | 1721.41 | -173.28 [-227.34, -121.48] |
| Free diagnosis | false absent | 341 | 6400 | 138/1508 | 202/1263 | 21.56 | 31.56 | +10.00 [-0.46, +20.46] |
| Direct checklist | true present | 325 | 6400 | 689/1010 | 749/1090 | 107.66 | 117.03 | +9.38 [-1.24, +20.09] |
| Direct checklist | false present | 325 | 6400 | 8/173 | 47/233 | 1.25 | 7.34 | +6.09 [+2.17, +10.92] |
| Direct checklist | true absent | 325 | 6400 | 3294/4539 | 3500/4479 | 514.69 | 546.88 | +32.19 [+10.28, +54.13] |
| Direct checklist | false absent | 325 | 6400 | 103/678 | 123/598 | 16.09 | 19.22 | +3.12 [-1.53, +8.20] |
| Single-positive diagnosis | true present | 76 | 1304 | 27/111 | 83/159 | 20.71 | 63.65 | +42.94 [+8.23, +84.34] |
| Single-positive diagnosis | false present | 76 | 1304 | 3/91 | 60/166 | 2.30 | 46.01 | +43.71 [+12.02, +82.60] |
| Single-positive diagnosis | true absent | 76 | 1304 | 2648/3420 | 2373/3299 | 2030.67 | 1819.79 | -210.89 [-354.29, -74.48] |
| Single-positive diagnosis | false absent | 76 | 1304 | 64/280 | 87/279 | 49.08 | 66.72 | +17.64 [+0.83, +38.11] |
| SkinCon | true present | 945 | 9600 | 2858/2987 | 2154/2998 | 297.71 | 224.38 | -73.33 [-88.72, -58.19] |
| SkinCon | false present | 945 | 9600 | 119/297 | 104/345 | 12.40 | 10.83 | -1.56 [-7.80, +4.32] |
| SkinCon | true absent | 945 | 9600 | 5566/6183 | 4229/6135 | 579.79 | 440.52 | -139.27 [-160.98, -118.49] |
| SkinCon | false absent | 945 | 9600 | 8/133 | 24/122 | 0.83 | 2.50 | +1.67 [+0.31, +3.54] |
| IU-Xray | true present | 308 | 3200 | 221/440 | 222/444 | 69.06 | 69.38 | +0.31 [+0.00, +0.97] |
| IU-Xray | false present | 308 | 3200 | 0/15 | 1/18 | 0.00 | 0.31 | +0.31 [+0.00, +0.96] |
| IU-Xray | true absent | 308 | 3200 | 2671/2729 | 2272/2726 | 834.69 | 710.00 | -124.69 [-157.25, -93.27] |
| IU-Xray | false absent | 308 | 3200 | 0/16 | 0/12 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |

### Matched accounting of the difference

Let A, B be the number of rewarded mentions per 1,000 v4 replies under the v4 and v6 rules respectively, and C, D the corresponding rates on v6 replies. Each uses the same frozen measurements for a given case, concept and sign. The scoring term averages B−A and D−C. The response term averages C−A and D−B. Their sum is D−A. The residual is the live change minus D−A. The two terms share the interaction equally. This is an accounting identity on the recorded streams. It cannot identify the effect of changing rewards on a newly trained policy.

| Training panel | Claim | Scoring term | Response term | Residual | Common bank change |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | true present | +48.16 [+32.61, +64.66] | +20.35 [+14.52, +26.69] | -1.88 [-8.14, +4.87] | +68.52 [+49.55, +88.53] |
| Derm7pt | false present | +13.95 [+7.78, +20.94] | +6.84 [+4.11, +9.79] | +0.16 [-0.31, +0.77] | +20.78 [+12.44, +29.89] |
| Derm7pt | true absent | -39.73 [-71.45, -8.87] | -35.12 [-42.21, -28.34] | +4.30 [-8.01, +14.98] | -74.84 [-107.04, -43.76] |
| Derm7pt | false absent | +4.14 [-2.48, +10.55] | +1.56 [+0.12, +3.13] | +0.86 [-3.70, +4.97] | +5.70 [-1.30, +12.50] |
| Free diagnosis | true present | +83.20 [+57.52, +110.66] | +37.89 [+26.42, +50.35] | +2.81 [-7.11, +13.85] | +121.09 [+88.80, +156.00] |
| Free diagnosis | false present | +23.28 [+12.65, +35.09] | +12.03 [+7.16, +17.40] | +0.47 [-0.32, +1.64] | +35.31 [+20.94, +50.90] |
| Free diagnosis | true absent | -104.53 [-158.03, -53.20] | -70.00 [-83.66, -56.76] | +1.25 [-18.81, +17.40] | -174.53 [-227.97, -124.69] |
| Free diagnosis | false absent | +5.00 [-5.45, +15.46] | +3.28 [+0.38, +6.42] | +1.72 [-7.34, +9.93] | +8.28 [-3.23, +19.79] |
| Direct checklist | true present | +13.12 [+4.48, +22.58] | +2.81 [+1.12, +4.80] | -6.56 [-13.04, -1.10] | +15.94 [+6.61, +26.05] |
| Direct checklist | false present | +4.61 [+1.67, +8.21] | +1.64 [+0.48, +3.27] | -0.16 [-0.48, +0.00] | +6.25 [+2.29, +11.06] |
| Direct checklist | true absent | +25.08 [+4.56, +45.51] | -0.23 [-0.58, +0.08] | +7.34 [-0.92, +15.82] | +24.84 [+4.35, +45.22] |
| Direct checklist | false absent | +3.28 [-1.41, +8.53] | -0.16 [-0.40, +0.00] | +0.00 [+0.00, +0.00] | +3.12 [-1.53, +8.20] |
| Single-positive diagnosis | true present | +40.26 [+13.55, +74.71] | +10.35 [+0.92, +21.80] | -7.67 [-19.05, +0.73] | +50.61 [+18.20, +91.15] |
| Single-positive diagnosis | false present | +30.29 [+8.01, +57.92] | +13.42 [+3.36, +26.30] | -0.00 [-2.29, +2.26] | +43.71 [+12.01, +83.06] |
| Single-positive diagnosis | true absent | -128.45 [-273.65, +3.19] | -83.21 [-116.18, -49.56] | +0.77 [-17.76, +24.07] | -211.66 [-352.14, -78.24] |
| Single-positive diagnosis | false absent | +6.13 [+0.00, +14.68] | +3.07 [-5.82, +12.50] | +8.44 [+0.00, +23.89] | +9.20 [-3.01, +23.77] |
| SkinCon | true present | -75.10 [-90.28, -60.24] | +0.52 [-0.05, +1.18] | +1.25 [-1.66, +4.32] | -74.58 [-89.83, -59.65] |
| SkinCon | false present | -2.86 [-8.97, +2.76] | +1.09 [+0.53, +1.73] | +0.21 [+0.00, +0.53] | -1.77 [-7.98, +4.14] |
| SkinCon | true absent | -132.71 [-154.21, -112.17] | -0.31 [-0.79, +0.05] | -6.25 [-12.41, -0.41] | -133.02 [-154.54, -112.45] |
| SkinCon | false absent | +1.04 [+0.10, +2.29] | +0.00 [+0.00, +0.00] | +0.62 [+0.00, +1.91] | +1.04 [+0.10, +2.29] |
| IU-Xray | true present | +0.00 [+0.00, +0.00] | +0.31 [+0.00, +0.97] | +0.00 [+0.00, +0.00] | +0.31 [+0.00, +0.97] |
| IU-Xray | false present | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.31 [+0.00, +0.96] |
| IU-Xray | true absent | -124.53 [-157.09, -93.13] | -0.16 [-0.48, +0.00] | +0.00 [+0.00, +0.00] | -124.69 [-157.25, -93.27] |
| IU-Xray | false absent | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

The intervals are 2.5th and 97.5th percentiles from 10,000 paired resamples with seed 2027. Each draw keeps both streams and all questions, repetitions and mentions of an included unit. The unit is a Derm7pt case, SkinCon content group or IU-Xray study. The calculations condition on the observed training trajectories. Results are descriptive, with no resampling of optimizer runs or adjustment for multiple comparisons.

### Cross-scoring and replay sensitivity

| Training panel | Claim | A | B | C | D | v4 sign disagreements | v6 sign disagreements |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 156.33 | 196.02 | 168.20 | 224.84 | 136 | 60 |
| Derm7pt | false present | 3.67 | 11.41 | 4.30 | 24.45 | 1 | 5 |
| Derm7pt | true absent | 1205.55 | 1153.59 | 1158.20 | 1130.70 | 107 | 192 |
| Derm7pt | false absent | 19.38 | 22.42 | 19.84 | 25.08 | 9 | 46 |
| Free diagnosis | true present | 207.97 | 276.09 | 230.78 | 329.06 | 91 | 37 |
| Free diagnosis | false present | 6.09 | 18.59 | 7.34 | 41.41 | 1 | 4 |
| Free diagnosis | true absent | 1895.16 | 1766.09 | 1800.62 | 1720.62 | 69 | 121 |
| Free diagnosis | false absent | 22.66 | 25.31 | 23.59 | 30.94 | 9 | 46 |
| Direct checklist | true present | 104.69 | 115.94 | 105.62 | 120.62 | 45 | 23 |
| Direct checklist | false present | 1.25 | 4.22 | 1.25 | 7.50 | 0 | 1 |
| Direct checklist | true absent | 515.94 | 541.09 | 515.78 | 540.78 | 38 | 71 |
| Direct checklist | false absent | 16.09 | 19.53 | 16.09 | 19.22 | 0 | 0 |
| Single-positive diagnosis | true present | 16.87 | 46.01 | 16.10 | 67.48 | 5 | 7 |
| Single-positive diagnosis | false present | 3.07 | 19.94 | 3.07 | 46.78 | 1 | 1 |
| Single-positive diagnosis | true absent | 2028.37 | 1863.50 | 1908.74 | 1816.72 | 11 | 18 |
| Single-positive diagnosis | false absent | 49.08 | 52.91 | 49.85 | 58.28 | 0 | 11 |
| SkinCon | true present | 298.96 | 223.44 | 299.06 | 224.38 | 12 | 16 |
| SkinCon | false present | 12.40 | 8.54 | 12.50 | 10.62 | 0 | 2 |
| SkinCon | true absent | 576.56 | 443.96 | 576.35 | 443.54 | 47 | 67 |
| SkinCon | false absent | 0.83 | 1.88 | 0.83 | 1.88 | 0 | 6 |
| IU-Xray | true present | 69.06 | 69.06 | 69.38 | 69.38 | 0 | 0 |
| IU-Xray | false present | 0.00 | 0.31 | 0.00 | 0.31 | 0 | 0 |
| IU-Xray | true absent | 834.69 | 710.00 | 834.38 | 710.00 | 0 | 0 |
| IU-Xray | false absent | 0.00 | 0.00 | 0.00 | 0.00 | 0 | 0 |

A sign disagreement means the replay and original live reward differ on whether the paid score exceeds zero. The frozen batched reference path and live batches can differ numerically. The residual keeps those discrepancies visible. Disease prompts from Derm1M lack explicit negative labels and are outside the paired reference bank.

The v4 history had 1 format-invalid and 0 length-capped responses out of 51,200. The v6 history had 1 format-invalid and 0 length-capped responses out of 51,200. Rounded validity percentages in earlier training notes may display 100.00% when a small nonzero count is present. Ordered group digest 5a7a8af94b62dc9f7f9f2195a555c7024ebaee898034d0fbc693d328affef039. Local aggregate SHA-256 7208d31f98ba4370ead866fadf95a07dad2dd88beccf496a5456ead39b7c43d4.
