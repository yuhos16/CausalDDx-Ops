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

## Cross-score the first 400 updates on matched training prompts · 2026-12-18T05:05:53Z

Across the first 400 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +77.19 from v4 to v6. Rewarded false present mentions changed by +29.38. On SkinCon the corresponding changes were -72.24 and -6.25. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan.

### What changed in the positive rewards

- For all Derm7pt prompts the change in rewarded false presence per 1,000 replies was +29.38 overall, +18.79 from the scoring rule, +10.66 from the generated claims and -0.08 residual.
- For free diagnosis of single-positive Derm7pt cases the change for rewarded true presence was +63.45 overall, +46.73 from the scoring rule, +22.04 from the generated claims and -5.32 residual. The corresponding false-presence change was +63.45 overall, +43.88 from the scoring rule, +20.33 from the generated claims and -0.76 residual.
- On SkinCon the change in rewarded true presence was -72.24 overall, -72.08 from the scoring rule, +0.47 from the generated claims and -0.62 residual. The corresponding false-presence change was -6.25 overall, -7.34 from the scoring rule, +0.99 from the generated claims and +0.10 residual.

### Live rewards per 1,000 training responses

Replayed both saved streams against their original claim receipts and verified the four-rank prompt order. The two count columns give positive payments over all labelled mentions of that sign and correctness, including repeat penalties. The rates and changes use all generated responses in that panel as their denominator. Multiple claims can come from one response. Never count an unlabelled claim as a contradiction. The single-positive panel overlaps free diagnosis. Derm7pt combines free diagnosis with direct checklist prompts.

| Training panel | Claim | Groups | Responses | v4 paid / claims | v6 paid / claims | v4 rate | v6 rate | Change per 1,000 and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 341 | 25600 | 3721/5990 | 5697/7468 | 145.35 | 222.54 | +77.19 [+56.35, +99.53] |
| Derm7pt | false present | 341 | 25600 | 89/966 | 841/1895 | 3.48 | 32.85 | +29.38 [+18.64, +40.99] |
| Derm7pt | true absent | 341 | 25600 | 32197/40195 | 29531/38639 | 1257.70 | 1153.55 | -104.14 [-138.07, -70.98] |
| Derm7pt | false absent | 341 | 25600 | 407/3970 | 597/3122 | 15.90 | 23.32 | +7.42 [+1.87, +13.40] |
| Free diagnosis | true present | 341 | 12800 | 2538/4135 | 4249/5399 | 198.28 | 331.95 | +133.67 [+97.82, +172.15] |
| Free diagnosis | false present | 341 | 12800 | 65/633 | 694/1412 | 5.08 | 54.22 | +49.14 [+31.25, +68.31] |
| Free diagnosis | true absent | 341 | 12800 | 25391/30888 | 22472/29482 | 1983.67 | 1755.62 | -228.05 [-284.99, -173.27] |
| Free diagnosis | false absent | 341 | 12800 | 248/2666 | 378/2032 | 19.38 | 29.53 | +10.16 [+0.90, +20.13] |
| Direct checklist | true present | 341 | 12800 | 1183/1855 | 1448/2069 | 92.42 | 113.12 | +20.70 [+11.94, +30.12] |
| Direct checklist | false present | 341 | 12800 | 24/333 | 147/483 | 1.88 | 11.48 | +9.61 [+5.33, +14.40] |
| Direct checklist | true absent | 341 | 12800 | 6806/9307 | 7059/9157 | 531.72 | 551.48 | +19.77 [+5.66, +34.35] |
| Direct checklist | false absent | 341 | 12800 | 159/1304 | 219/1090 | 12.42 | 17.11 | +4.69 [+0.60, +9.38] |
| Single-positive diagnosis | true present | 76 | 2632 | 32/166 | 199/333 | 12.16 | 75.61 | +63.45 [+26.41, +108.08] |
| Single-positive diagnosis | false present | 76 | 2632 | 3/144 | 170/326 | 1.14 | 64.59 | +63.45 [+18.49, +116.17] |
| Single-positive diagnosis | true absent | 76 | 2632 | 5647/7055 | 4871/6732 | 2145.52 | 1850.68 | -294.83 [-435.05, -157.63] |
| Single-positive diagnosis | false absent | 76 | 2632 | 127/515 | 171/488 | 48.25 | 64.97 | +16.72 [+4.24, +33.14] |
| SkinCon | true present | 1488 | 19200 | 5915/6116 | 4528/6133 | 308.07 | 235.83 | -72.24 [-83.73, -61.69] |
| SkinCon | false present | 1488 | 19200 | 299/559 | 179/626 | 15.57 | 9.32 | -6.25 [-10.94, -1.79] |
| SkinCon | true absent | 1488 | 19200 | 11062/12297 | 8763/12230 | 576.15 | 456.41 | -119.74 [-134.24, -105.21] |
| SkinCon | false absent | 1488 | 19200 | 16/228 | 45/211 | 0.83 | 2.34 | +1.51 [-0.10, +3.27] |
| IU-Xray | true present | 460 | 6400 | 429/926 | 466/928 | 67.03 | 72.81 | +5.78 [+1.38, +11.41] |
| IU-Xray | false present | 460 | 6400 | 0/15 | 1/18 | 0.00 | 0.16 | +0.16 [+0.00, +0.48] |
| IU-Xray | true absent | 460 | 6400 | 5335/5433 | 4448/5430 | 833.59 | 695.00 | -138.59 [-161.09, -117.05] |
| IU-Xray | false absent | 460 | 6400 | 8/26 | 0/24 | 1.25 | 0.00 | -1.25 [-3.84, +0.00] |

### Matched accounting of the difference

Let A, B be the number of rewarded mentions per 1,000 v4 replies under the v4 and v6 rules respectively, and C, D the corresponding rates on v6 replies. Each uses the same frozen measurements for a given case, concept and sign. The scoring term averages B−A and D−C. The response term averages C−A and D−B. Their sum is D−A. The residual is the live change minus D−A. The two terms share the interaction equally. This is an accounting identity on the recorded streams. It cannot identify the effect of changing rewards on a newly trained policy.

| Training panel | Claim | Scoring term | Response term | Residual | Common bank change |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | true present | +58.75 [+41.40, +76.93] | +20.98 [+14.64, +27.82] | -2.54 [-7.84, +3.31] | +79.73 [+58.92, +102.01] |
| Derm7pt | false present | +18.79 [+11.20, +27.28] | +10.66 [+6.67, +14.94] | -0.08 [-0.61, +0.34] | +29.45 [+18.72, +40.98] |
| Derm7pt | true absent | -65.27 [-99.05, -33.20] | -40.86 [-48.03, -33.75] | +1.99 [-8.97, +11.12] | -106.13 [-139.50, -74.44] |
| Derm7pt | false absent | +4.43 [-1.10, +10.14] | +1.97 [+0.84, +3.22] | +1.02 [-3.87, +5.74] | +6.41 [+0.40, +12.57] |
| Free diagnosis | true present | +96.29 [+67.83, +127.14] | +37.38 [+25.44, +50.38] | +0.00 [-8.90, +9.72] | +133.67 [+98.26, +171.98] |
| Free diagnosis | false present | +31.33 [+18.53, +45.21] | +17.73 [+11.12, +24.89] | +0.08 [-0.63, +0.77] | +49.06 [+31.13, +68.09] |
| Free diagnosis | true absent | -146.25 [-203.64, -91.23] | -81.56 [-95.63, -67.41] | -0.23 [-19.68, +15.33] | -227.81 [-283.92, -174.28] |
| Free diagnosis | false absent | +3.48 [-5.85, +12.46] | +4.02 [+1.76, +6.56] | +2.66 [-5.90, +11.98] | +7.50 [-2.74, +17.48] |
| Direct checklist | true present | +21.21 [+13.24, +29.49] | +4.57 [+2.70, +6.72] | -5.08 [-9.21, -1.24] | +25.78 [+16.93, +35.29] |
| Direct checklist | false present | +6.25 [+3.18, +9.65] | +3.59 [+1.91, +5.46] | -0.23 [-0.63, +0.00] | +9.84 [+5.52, +14.66] |
| Direct checklist | true absent | +15.70 [+1.99, +29.60] | -0.16 [-0.35, +0.00] | +4.22 [-0.61, +9.18] | +15.55 [+1.85, +29.48] |
| Direct checklist | false absent | +5.39 [+1.67, +9.99] | -0.08 [-0.20, +0.00] | -0.62 [-3.07, +1.27] | +5.31 [+1.63, +9.85] |
| Single-positive diagnosis | true present | +46.73 [+19.23, +80.44] | +22.04 [+9.49, +37.42] | -5.32 [-15.89, +2.06] | +68.77 [+32.35, +112.85] |
| Single-positive diagnosis | false present | +43.88 [+12.71, +81.73] | +20.33 [+5.61, +38.03] | -0.76 [-3.50, +1.08] | +64.21 [+19.64, +117.00] |
| Single-positive diagnosis | true absent | -196.43 [-347.96, -54.69] | -99.92 [-136.84, -62.14] | +1.52 [-11.20, +16.20] | -296.35 [-435.33, -161.51] |
| Single-positive diagnosis | false absent | +6.84 [+0.00, +16.51] | +5.70 [+0.00, +12.46] | +4.18 [+0.00, +11.98] | +12.54 [+1.64, +26.90] |
| SkinCon | true present | -72.08 [-83.38, -61.59] | +0.47 [+0.00, +0.98] | -0.62 [-2.98, +1.65] | -71.61 [-83.04, -61.06] |
| SkinCon | false present | -7.34 [-11.85, -3.09] | +0.99 [+0.48, +1.61] | +0.10 [+0.00, +0.26] | -6.35 [-11.03, -1.92] |
| SkinCon | true absent | -117.89 [-132.21, -103.37] | +0.03 [-0.26, +0.29] | -1.88 [-5.41, +1.69] | -117.86 [-132.13, -103.40] |
| SkinCon | false absent | +1.07 [-0.38, +2.59] | +0.13 [+0.00, +0.34] | +0.31 [+0.00, +0.95] | +1.20 [-0.32, +2.82] |
| IU-Xray | true present | +7.03 [+2.04, +13.49] | +0.00 [-0.47, +0.47] | -1.25 [-3.87, +0.00] | +7.03 [+2.04, +13.39] |
| IU-Xray | false present | +0.16 [+0.00, +0.48] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.16 [+0.00, +0.48] |
| IU-Xray | true absent | -137.27 [-159.76, -115.85] | -0.08 [-0.24, +0.00] | -1.25 [-3.82, +0.00] | -137.34 [-159.80, -115.93] |
| IU-Xray | false absent | -1.25 [-3.84, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.25 [-3.84, +0.00] |

The intervals are 2.5th and 97.5th percentiles from 10,000 paired resamples with seed 2027. Each draw keeps both streams and all questions, repetitions and mentions of an included unit. The unit is a Derm7pt case, SkinCon content group or IU-Xray study. The calculations condition on the observed training trajectories. Results are descriptive, with no resampling of optimizer runs or adjustment for multiple comparisons.

### Cross-scoring and replay sensitivity

| Training panel | Claim | A | B | C | D | v4 sign disagreements | v6 sign disagreements |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 145.86 | 192.30 | 154.53 | 225.59 | 221 | 124 |
| Derm7pt | false present | 3.52 | 12.42 | 4.30 | 32.97 | 1 | 9 |
| Derm7pt | true absent | 1258.01 | 1176.45 | 1200.86 | 1151.88 | 144 | 381 |
| Derm7pt | false absent | 16.72 | 20.12 | 17.66 | 23.12 | 25 | 109 |
| Free diagnosis | true present | 202.03 | 277.81 | 218.91 | 335.70 | 160 | 78 |
| Free diagnosis | false present | 5.16 | 20.31 | 6.72 | 54.22 | 1 | 6 |
| Free diagnosis | true absent | 1983.67 | 1804.84 | 1869.53 | 1755.86 | 106 | 271 |
| Free diagnosis | false absent | 21.02 | 22.34 | 22.89 | 28.52 | 25 | 85 |
| Direct checklist | true present | 89.69 | 106.80 | 90.16 | 115.47 | 61 | 46 |
| Direct checklist | false present | 1.88 | 4.53 | 1.88 | 11.72 | 0 | 3 |
| Direct checklist | true absent | 532.34 | 548.05 | 532.19 | 547.89 | 38 | 110 |
| Direct checklist | false absent | 12.42 | 17.89 | 12.42 | 17.73 | 0 | 24 |
| Single-positive diagnosis | true present | 10.26 | 40.65 | 15.96 | 79.03 | 5 | 17 |
| Single-positive diagnosis | false present | 1.52 | 25.08 | 1.52 | 65.73 | 1 | 3 |
| Single-positive diagnosis | true absent | 2143.24 | 1900.46 | 1996.96 | 1846.88 | 16 | 28 |
| Single-positive diagnosis | false absent | 48.25 | 52.43 | 51.29 | 60.79 | 0 | 11 |
| SkinCon | true present | 308.70 | 236.09 | 308.65 | 237.08 | 12 | 56 |
| SkinCon | false present | 15.57 | 7.24 | 15.57 | 9.22 | 0 | 2 |
| SkinCon | true absent | 574.95 | 456.93 | 574.84 | 457.08 | 71 | 83 |
| SkinCon | false absent | 0.83 | 1.77 | 0.83 | 2.03 | 0 | 6 |
| IU-Xray | true present | 67.03 | 74.22 | 67.19 | 74.06 | 0 | 8 |
| IU-Xray | false present | 0.00 | 0.16 | 0.00 | 0.16 | 0 | 0 |
| IU-Xray | true absent | 833.59 | 696.25 | 833.44 | 696.25 | 0 | 8 |
| IU-Xray | false absent | 1.25 | 0.00 | 1.25 | 0.00 | 0 | 0 |

A sign disagreement means the replay and original live reward differ on whether the paid score exceeds zero. The frozen batched reference path and live batches can differ numerically. The residual keeps those discrepancies visible. Disease prompts from Derm1M lack explicit negative labels and are outside the paired reference bank.

The v4 history had 5 format-invalid and 0 length-capped responses out of 102,400. The v6 history had 6 format-invalid and 0 length-capped responses out of 102,400. Rounded validity percentages in earlier training notes may display 100.00% when a small nonzero count is present. Ordered group digest 2fd1208a95b62fc9a9e2c9776faadcfaecfa17fa62b2290458590a29ca92eefc. Local aggregate SHA-256 e7613ef592e5b0ad93e6e5fd48fb87d3e9f549253ec20d616a2c968d01ad1cec.

## Cross-score the first 600 updates on matched training prompts · 2026-12-18T05:39:18Z

Across the first 600 updates the number of rewarded correct present mentions per 1,000 Derm7pt training responses changed by +82.66 from v4 to v6. Rewarded false present mentions changed by +32.21. On SkinCon the corresponding changes were -74.90 and -7.22. Repeated mentions incur −0.5 under both rules. These observations do not change the registered training or evaluation plan.

### What changed in the positive rewards

- For all Derm7pt prompts the change in rewarded false presence per 1,000 replies was +32.21 overall, +19.87 from the scoring rule, +12.40 from the generated claims and -0.05 residual.
- For free diagnosis of single-positive Derm7pt cases the change for rewarded true presence was +66.53 overall, +45.87 from the scoring rule, +26.46 from the generated claims and -5.80 residual. The corresponding false-presence change was +84.93 overall, +54.69 from the scoring rule, +30.75 from the generated claims and -0.50 residual.
- On SkinCon the change in rewarded true presence was -74.90 overall, -74.97 from the scoring rule, +0.17 from the generated claims and -0.10 residual. The corresponding false-presence change was -7.22 overall, -8.23 from the scoring rule, +0.66 from the generated claims and +0.35 residual.

### Live rewards per 1,000 training responses

Replayed both saved streams against their original claim receipts and verified the four-rank prompt order. The two count columns give positive payments over all labelled mentions of that sign and correctness, including repeat penalties. The rates and changes use all generated responses in that panel as their denominator. Multiple claims can come from one response. Never count an unlabelled claim as a contradiction. The single-positive panel overlaps free diagnosis. Derm7pt combines free diagnosis with direct checklist prompts.

| Training panel | Claim | Groups | Responses | v4 paid / claims | v6 paid / claims | v4 rate | v6 rate | Change per 1,000 and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 341 | 38400 | 5430/8865 | 8604/11330 | 141.41 | 224.06 | +82.66 [+61.26, +105.10] |
| Derm7pt | false present | 341 | 38400 | 137/1263 | 1374/2831 | 3.57 | 35.78 | +32.21 [+20.27, +44.72] |
| Derm7pt | true absent | 341 | 38400 | 49317/60963 | 43868/57392 | 1284.30 | 1142.40 | -141.90 [-176.51, -107.99] |
| Derm7pt | false absent | 341 | 38400 | 573/5606 | 911/4341 | 14.92 | 23.72 | +8.80 [+2.59, +15.52] |
| Free diagnosis | true present | 341 | 19200 | 3746/6060 | 6460/8199 | 195.10 | 336.46 | +141.35 [+104.52, +180.84] |
| Free diagnosis | false present | 341 | 19200 | 90/789 | 1170/2162 | 4.69 | 60.94 | +56.25 [+35.45, +78.15] |
| Free diagnosis | true absent | 341 | 19200 | 38951/46869 | 33025/43493 | 2028.70 | 1720.05 | -308.65 [-367.32, -250.60] |
| Free diagnosis | false absent | 341 | 19200 | 358/3780 | 572/2841 | 18.65 | 29.79 | +11.15 [+1.96, +21.08] |
| Direct checklist | true present | 341 | 19200 | 1684/2805 | 2144/3131 | 87.71 | 111.67 | +23.96 [+16.08, +32.25] |
| Direct checklist | false present | 341 | 19200 | 47/474 | 204/669 | 2.45 | 10.62 | +8.18 [+4.69, +11.83] |
| Direct checklist | true absent | 341 | 19200 | 10366/14094 | 10843/13899 | 539.90 | 564.74 | +24.84 [+13.20, +36.59] |
| Direct checklist | false absent | 341 | 19200 | 215/1826 | 339/1500 | 11.20 | 17.66 | +6.46 [+2.39, +11.05] |
| Single-positive diagnosis | true present | 76 | 3968 | 41/227 | 305/517 | 10.33 | 76.86 | +66.53 [+29.60, +111.90] |
| Single-positive diagnosis | false present | 76 | 3968 | 3/187 | 340/569 | 0.76 | 85.69 | +84.93 [+26.37, +152.00] |
| Single-positive diagnosis | true absent | 76 | 3968 | 8753/10748 | 7191/9932 | 2205.90 | 1812.25 | -393.65 [-533.94, -255.76] |
| Single-positive diagnosis | false absent | 76 | 3968 | 188/723 | 252/729 | 47.38 | 63.51 | +16.13 [+5.49, +30.35] |
| SkinCon | true present | 1776 | 28800 | 8906/9195 | 6749/9191 | 309.24 | 234.34 | -74.90 [-84.13, -65.86] |
| SkinCon | false present | 1776 | 28800 | 428/720 | 220/790 | 14.86 | 7.64 | -7.22 [-10.87, -3.53] |
| SkinCon | true absent | 1776 | 28800 | 16702/18584 | 13101/18514 | 579.93 | 454.90 | -125.03 [-137.05, -113.12] |
| SkinCon | false absent | 1776 | 28800 | 16/301 | 76/305 | 0.56 | 2.64 | +2.08 [+0.66, +3.68] |
| IU-Xray | true present | 469 | 9600 | 597/1287 | 658/1296 | 62.19 | 68.54 | +6.35 [+1.93, +11.86] |
| IU-Xray | false present | 469 | 9600 | 0/36 | 1/42 | 0.00 | 0.10 | +0.10 [+0.00, +0.32] |
| IU-Xray | true absent | 469 | 9600 | 8087/8228 | 6712/8222 | 842.40 | 699.17 | -143.23 [-167.16, -120.27] |
| IU-Xray | false absent | 469 | 9600 | 24/49 | 0/40 | 2.50 | 0.00 | -2.50 [-6.80, +0.00] |

### Matched accounting of the difference

Let A, B be the number of rewarded mentions per 1,000 v4 replies under the v4 and v6 rules respectively, and C, D the corresponding rates on v6 replies. Each uses the same frozen measurements for a given case, concept and sign. The scoring term averages B−A and D−C. The response term averages C−A and D−B. Their sum is D−A. The residual is the live change minus D−A. The two terms share the interaction equally. This is an accounting identity on the recorded streams. It cannot identify the effect of changing rewards on a newly trained policy.

| Training panel | Claim | Scoring term | Response term | Residual | Common bank change |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | true present | +60.21 [+42.91, +78.77] | +23.49 [+16.86, +30.72] | -1.04 [-6.61, +5.36] | +83.70 [+62.45, +106.10] |
| Derm7pt | false present | +19.87 [+11.92, +28.61] | +12.40 [+7.68, +17.43] | -0.05 [-0.40, +0.23] | +32.27 [+20.34, +44.71] |
| Derm7pt | true absent | -70.21 [-103.74, -38.00] | -73.15 [-84.18, -62.63] | +1.46 [-9.17, +10.09] | -143.36 [-178.00, -110.32] |
| Derm7pt | false absent | +5.13 [-0.17, +10.45] | +2.66 [+1.08, +4.47] | +1.02 [-3.52, +5.68] | +7.79 [+1.62, +14.15] |
| Free diagnosis | true present | +98.44 [+69.96, +129.57] | +42.45 [+29.89, +56.18] | +0.47 [-8.46, +10.52] | +140.89 [+104.52, +179.80] |
| Free diagnosis | false present | +34.40 [+20.69, +49.29] | +21.80 [+13.36, +30.79] | +0.05 [-0.42, +0.51] | +56.20 [+35.40, +78.13] |
| Free diagnosis | true absent | -162.03 [-219.99, -105.86] | -146.30 [-166.96, -126.05] | -0.31 [-19.68, +15.00] | -308.33 [-367.71, -251.99] |
| Free diagnosis | false absent | +3.67 [-4.42, +11.83] | +5.44 [+2.33, +9.00] | +2.03 [-5.77, +10.29] | +9.11 [-0.55, +18.87] |
| Direct checklist | true present | +21.98 [+14.92, +29.24] | +4.53 [+2.93, +6.28] | -2.55 [-6.28, +1.45] | +26.51 [+18.80, +34.61] |
| Direct checklist | false present | +5.34 [+2.72, +8.09] | +2.99 [+1.72, +4.36] | -0.16 [-0.42, +0.00] | +8.33 [+4.85, +12.02] |
| Direct checklist | true absent | +21.61 [+10.37, +32.99] | +0.00 [-0.23, +0.34] | +3.23 [-0.78, +7.41] | +21.61 [+10.29, +33.00] |
| Direct checklist | false absent | +6.59 [+2.90, +10.83] | -0.13 [-0.31, +0.00] | +0.00 [-1.67, +1.67] | +6.46 [+2.76, +10.70] |
| Single-positive diagnosis | true present | +45.87 [+17.39, +81.36] | +26.46 [+12.89, +43.18] | -5.80 [-16.99, +1.67] | +72.33 [+35.63, +117.44] |
| Single-positive diagnosis | false present | +54.69 [+16.41, +99.49] | +30.75 [+8.19, +57.08] | -0.50 [-2.32, +0.72] | +85.43 [+27.05, +152.51] |
| Single-positive diagnosis | true absent | -218.25 [-366.28, -76.74] | -178.43 [-224.79, -132.38] | +3.02 [-16.32, +24.58] | -396.67 [-535.79, -258.69] |
| Single-positive diagnosis | false absent | +6.30 [+0.00, +14.99] | +8.32 [+2.55, +15.31] | +1.51 [+0.00, +4.60] | +14.62 [+4.21, +28.51] |
| SkinCon | true present | -74.97 [-84.05, -66.15] | +0.17 [-0.46, +0.92] | -0.10 [-2.30, +2.10] | -74.79 [-83.94, -65.85] |
| SkinCon | false present | -8.23 [-11.80, -4.66] | +0.66 [+0.12, +1.24] | +0.35 [+0.00, +0.96] | -7.57 [-11.26, -3.84] |
| SkinCon | true absent | -123.63 [-135.59, -112.15] | +0.12 [-0.12, +0.37] | -1.53 [-4.39, +1.37] | -123.51 [-135.51, -111.96] |
| SkinCon | false absent | +1.41 [+0.26, +2.66] | +0.47 [+0.14, +0.89] | +0.21 [+0.00, +0.63] | +1.87 [+0.52, +3.43] |
| IU-Xray | true present | +6.35 [+1.74, +11.93] | -0.00 [-0.31, +0.31] | +0.00 [-2.49, +2.49] | +6.35 [+1.90, +11.88] |
| IU-Xray | false present | +0.10 [+0.00, +0.32] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.10 [+0.00, +0.32] |
| IU-Xray | true absent | -140.68 [-164.62, -117.63] | -0.05 [-0.16, +0.00] | -2.50 [-6.71, +0.00] | -140.73 [-164.62, -117.68] |
| IU-Xray | false absent | -2.50 [-6.80, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -2.50 [-6.80, +0.00] |

The intervals are 2.5th and 97.5th percentiles from 10,000 paired resamples with seed 2027. Each draw keeps both streams and all questions, repetitions and mentions of an included unit. The unit is a Derm7pt case, SkinCon content group or IU-Xray study. The calculations condition on the observed training trajectories. Results are descriptive, with no resampling of optimizer runs or adjustment for multiple comparisons.

### Cross-scoring and replay sensitivity

| Training panel | Claim | A | B | C | D | v4 sign disagreements | v6 sign disagreements |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | true present | 142.97 | 190.49 | 153.78 | 226.67 | 342 | 188 |
| Derm7pt | false present | 3.59 | 12.14 | 4.66 | 35.86 | 1 | 9 |
| Derm7pt | true absent | 1284.35 | 1193.88 | 1190.94 | 1140.99 | 200 | 540 |
| Derm7pt | false absent | 15.49 | 19.27 | 16.80 | 23.28 | 40 | 149 |
| Free diagnosis | true present | 199.22 | 276.51 | 220.52 | 340.10 | 233 | 110 |
| Free diagnosis | false present | 4.74 | 19.48 | 6.88 | 60.94 | 1 | 6 |
| Free diagnosis | true absent | 2027.97 | 1825.57 | 1841.30 | 1719.64 | 154 | 398 |
| Free diagnosis | false absent | 19.79 | 20.78 | 22.55 | 28.91 | 40 | 117 |
| Direct checklist | true present | 86.72 | 104.48 | 87.03 | 113.23 | 109 | 78 |
| Direct checklist | false present | 2.45 | 4.79 | 2.45 | 10.78 | 0 | 3 |
| Direct checklist | true absent | 540.73 | 562.19 | 540.57 | 562.34 | 46 | 142 |
| Direct checklist | false absent | 11.20 | 17.76 | 11.04 | 17.66 | 0 | 32 |
| Single-positive diagnosis | true present | 8.82 | 39.57 | 20.16 | 81.15 | 6 | 29 |
| Single-positive diagnosis | false present | 1.01 | 25.96 | 2.02 | 86.44 | 1 | 3 |
| Single-positive diagnosis | true absent | 2200.60 | 1923.39 | 1963.21 | 1803.93 | 31 | 59 |
| Single-positive diagnosis | false absent | 45.61 | 49.14 | 51.16 | 60.23 | 7 | 13 |
| SkinCon | true present | 310.24 | 234.55 | 309.69 | 235.45 | 43 | 96 |
| SkinCon | false present | 14.86 | 5.73 | 14.62 | 7.29 | 0 | 10 |
| SkinCon | true absent | 579.41 | 455.59 | 579.34 | 455.90 | 95 | 131 |
| SkinCon | false absent | 0.56 | 1.49 | 0.56 | 2.43 | 0 | 6 |
| IU-Xray | true present | 63.02 | 69.48 | 63.12 | 69.38 | 8 | 8 |
| IU-Xray | false present | 0.00 | 0.10 | 0.00 | 0.10 | 0 | 0 |
| IU-Xray | true absent | 842.40 | 701.67 | 842.29 | 701.67 | 0 | 24 |
| IU-Xray | false absent | 2.50 | 0.00 | 2.50 | 0.00 | 0 | 0 |

A sign disagreement means the replay and original live reward differ on whether the paid score exceeds zero. The frozen batched reference path and live batches can differ numerically. The residual keeps those discrepancies visible. Disease prompts from Derm1M lack explicit negative labels and are outside the paired reference bank.

The v4 history had 8 format-invalid and 0 length-capped responses out of 153,600. The v6 history had 8 format-invalid and 0 length-capped responses out of 153,600. Rounded validity percentages in earlier training notes may display 100.00% when a small nonzero count is present. Ordered group digest 0528b8a3ea4bd9535551c11851baf12e2d9fe0de54d7d43cee4f527dd93eb0b2. Local aggregate SHA-256 a4d9ecd5292b93b4f086acea59665e8e3c0556f2d639dfebc2938842815f856d.
