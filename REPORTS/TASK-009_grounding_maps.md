# TASK-009 · Collect paired Stage 1 spatial maps without targets

## Collect paired Stage 1 spatial maps without targets · 2026-12-18T10:10:16Z

Both locked FiLM operators enter the 8-way spatial audit on 12,574 VGMED region questions and 2,765 paired Derm7pt queries per model. Collect original attention, rotated-concept attention, attention after removal and injection, and the spatial norms of the two realized token changes. The collection process requires exact identity between the original attention under both directions at fixed image and concept. The eight workers started at 2026-12-18T10:10:14.239789+00:00.

## Separate shared attention from edit effects on 30678 spatial queries · 2026-12-18T10:19:12Z

Original attention agreed exactly for removal and injection on all 30,678 model-query pairs. On 12,574 VGMED region questions the pointing hit rates versus image center were q9 14.12 versus 19.80% and mg4 10.63 versus 19.80%. Derm7pt has no reference lesion mask. Its labeled strata describe where the editor reads when a finding is present or absent. Only VGMED has independent spatial annotations here.

At fixed visual tokens and concept, the operator reads attention before it chooses an edit direction. For a truthful positive we then remove evidence. For a truthful negative we inject it. A shared attention map cannot show two different pre-edit search patterns caused by sign. The measurements below distinguish original concentration, changes between concepts, and responses to the actual edits. None by itself shows that an absence has been verified.

### Inputs and units

Both frozen Stage 1 FiLM operators used eight ranks. Each retained one archive per rank per dataset. All 32 archives were validated against the same 15,339 questions per model and sealed before joining reference regions and checklist labels. Model q9 denotes Qwen3.5-9B and mg4 denotes MedGemma-4B. VGMED contains 13,962 source records. The 1,388 outside the original boxed panel do not count as negatives. The three earlier geometric overlap flags are excluded only in the restricted analysis. Two of them concern dermoscopy. Derm7pt contains the same 395 clinical and dermoscopic image pairs for all seven criteria.

The first scoring attempt stopped at ZIP decompression during concurrent archive reads. A serial pass reproduced all 1,014 individual skin mask hashes. The rerun used one archive reader and parallel image processing. It checked each member against the original digest before decoding. The sealed predictions and previously fixed examples remained unchanged. The failed guard record has SHA-256 c2e9edaff5b7c66017124a885bc36f5e7da21f5e4e9a860cdc5aa63380d0c6f7. The corrected reader has SHA-256 b19888635a838701b141d071151e505c9121b4ab2432a2dd158f77af7b11b288.

Scores are percentages. Subtractions are in percentage points. Intervals are percentile limits from 10,000 jointly resampled images or cases within a panel with seed 2027. They describe case sampling for fixed operators. All concentration estimates integrate mass over visual cells. The most attended 10% uses fractional weight on the boundary cell. The effective area is the inverse sum of squared probabilities divided by grid size. Under uniform attention those two statistics are 10% and 100%.


### VGMED localization against simple controls

Pointing uses the center of the first maximum cell and a hit in any reference rectangle. Its control is the image center. IoU uses the best reference overlap with the tight rectangle surrounding all cells at half the maximum or higher. Its control is the whole image. Each change subtracts the corresponding spatial control on the same images.

| Family | Panel | N | Images | Pointing | Center | Change | IoU | Full frame | Change |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | All | 12574 | 12252 | 14.12 [13.51, 14.75] | 19.80 | -5.68 [-6.54, -4.81] | 6.09 [5.89, 6.29] | 4.80 | +1.28 [+1.09, +1.47] |
| q9 | Restricted | 12571 | 12250 | 14.11 [13.50, 14.73] | 19.79 | -5.68 [-6.55, -4.81] | 6.09 [5.88, 6.30] | 4.80 | +1.29 [+1.10, +1.48] |
| q9 | Dermoscopy | 1014 | 833 | 21.89 [18.89, 24.98] | 89.55 | -67.65 [-71.30, -63.92] | 15.63 [14.41, 16.84] | 11.82 | +3.81 [+2.67, +4.94] |
| q9 | Dermoscopy restricted | 1012 | 832 | 21.74 [18.69, 24.70] | 89.53 | -67.79 [-71.44, -64.12] | 15.66 [14.46, 16.90] | 11.79 | +3.86 [+2.75, +4.99] |
| mg4 | All | 12574 | 12252 | 10.63 [10.10, 11.17] | 19.80 | -9.17 [-10.06, -8.27] | 7.35 [7.16, 7.55] | 4.80 | +2.55 [+2.40, +2.70] |
| mg4 | Restricted | 12571 | 12250 | 10.64 [10.12, 11.18] | 19.79 | -9.16 [-10.05, -8.24] | 7.35 [7.15, 7.55] | 4.80 | +2.55 [+2.40, +2.70] |
| mg4 | Dermoscopy | 1014 | 833 | 0.69 [0.20, 1.26] | 89.55 | -88.86 [-91.10, -86.49] | 12.04 [11.46, 12.61] | 11.82 | +0.22 [+0.11, +0.33] |
| mg4 | Dermoscopy restricted | 1012 | 832 | 0.69 [0.20, 1.27] | 89.53 | -88.83 [-91.05, -86.47] | 12.01 [11.45, 12.58] | 11.79 | +0.22 [+0.10, +0.32] |

### Peak ties and threshold geometry

Tied peaks can change the hit rate. Uniform peak averages over tied maximum cells. Grid averages over all cells. The last two columns record how often the threshold includes every cell and how often the resulting rectangle spans the frame.

| Family | Panel | N | Images | Tied peaks | Constant map | Uniform peak | Grid | All above threshold | Full rectangle |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | All | 12574 | 12252 | 0.00 | 0.00 | 14.12 | 4.86 | 0.00 | 0.03 |
| q9 | Restricted | 12571 | 12250 | 0.00 | 0.00 | 14.11 | 4.86 | 0.00 | 0.03 |
| q9 | Dermoscopy | 1014 | 833 | 0.00 | 0.00 | 21.89 | 11.84 | 0.00 | 0.00 |
| q9 | Dermoscopy restricted | 1012 | 832 | 0.00 | 0.00 | 21.74 | 11.82 | 0.00 | 0.00 |
| mg4 | All | 12574 | 12252 | 0.00 | 0.00 | 10.63 | 4.83 | 0.00 | 25.65 |
| mg4 | Restricted | 12571 | 12250 | 0.00 | 0.00 | 10.64 | 4.82 | 0.00 | 25.65 |
| mg4 | Dermoscopy | 1014 | 833 | 0.00 | 0.00 | 0.69 | 11.83 | 0.00 | 81.46 |
| mg4 | Dermoscopy restricted | 1012 | 832 | 0.00 | 0.00 | 0.69 | 11.80 | 0.00 | 81.62 |

### Attention over annotated rectangles

Box mass integrates attention against the fraction of each cell covered by the union of reference boxes. Excess subtracts that union's share of the image. The query contrast subtracts the result using the next concept in cyclic alphabetical order on the same image. The control concept is unrelated to the comparison label and may also occur in the image.

| Family | Panel | N | Images | Box area | Mass | Excess | Query contrast | Top 10% mass | Effective area |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | All | 12574 | 12252 | 4.82 | 11.65 | +6.825 [+6.569, +7.074] | -2.601 [-2.856, -2.342] | 75.842 [75.493, 76.183] | 12.341 [12.126, 12.558] |
| q9 | Restricted | 12571 | 12250 | 4.82 | 11.64 | +6.821 [+6.567, +7.078] | -2.600 [-2.860, -2.344] | 75.842 [75.498, 76.178] | 12.341 [12.126, 12.559] |
| q9 | Dermoscopy | 1014 | 833 | 11.82 | 19.93 | +8.117 [+7.374, +8.889] | -25.507 [-26.917, -24.068] | 64.240 [63.656, 64.818] | 14.170 [13.726, 14.631] |
| q9 | Dermoscopy restricted | 1012 | 832 | 11.79 | 19.87 | +8.081 [+7.338, +8.835] | -25.524 [-26.946, -24.108] | 64.233 [63.641, 64.826] | 14.176 [13.722, 14.637] |
| mg4 | All | 12574 | 12252 | 4.82 | 6.47 | +1.650 [+1.541, +1.762] | -1.489 [-1.709, -1.269] | 31.114 [30.829, 31.404] | 61.022 [60.545, 61.493] |
| mg4 | Restricted | 12571 | 12250 | 4.82 | 6.47 | +1.652 [+1.542, +1.765] | -1.485 [-1.712, -1.263] | 31.113 [30.835, 31.403] | 61.025 [60.551, 61.493] |
| mg4 | Dermoscopy | 1014 | 833 | 11.82 | 5.68 | -6.137 [-6.377, -5.891] | -31.709 [-32.710, -30.716] | 24.605 [24.410, 24.800] | 68.558 [68.127, 68.985] |
| mg4 | Dermoscopy restricted | 1012 | 832 | 11.79 | 5.66 | -6.129 [-6.370, -5.891] | -31.711 [-32.719, -30.701] | 24.607 [24.409, 24.801] | 68.555 [68.124, 68.992] |

### Dermoscopy masks

These rows use the actual lesion masks after checking image and mask identity, dimensions and archive digests. Coverage uses fractional projected cells. The mask status counts are verified 1014.

| Family | Panel | N | Images | Mask area | Mass | Excess | Query contrast |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Dermoscopy | 1014 | 833 | 8.23 | 10.88 | +2.649 [+2.119, +3.194] | -24.431 [-25.769, -23.078] |
| q9 | Dermoscopy restricted | 1012 | 832 | 8.21 | 10.87 | +2.657 [+2.126, +3.194] | -24.388 [-25.722, -23.074] |
| mg4 | Dermoscopy | 1014 | 833 | 8.23 | 3.16 | -5.073 [-5.285, -4.860] | -26.993 [-27.915, -26.094] |
| mg4 | Dermoscopy restricted | 1012 | 832 | 8.21 | 3.15 | -5.064 [-5.272, -4.854] | -26.990 [-27.903, -26.074] |

### Derm7pt by annotated finding

Concentration pools both image views. The uniform share is the dermoscopic token count divided by total token count. Excess is the additional attention assignable to dermoscopy above that share. The last column renormalizes attention within the dermoscopy view.

| Family | Annotation | N | Cases | Top 10% mass | Effective area | Uniform share | Dermoscopy mass | Excess | Dermoscopy top 10% |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | all | 2765 | 395 | 97.181 [97.025, 97.334] | 2.191 [2.126, 2.258] | 50.00 | 68.45 [65.92, 71.02] | +18.451 [+15.922, +21.023] | 95.384 [95.156, 95.605] |
| q9 | present | 699 | 273 | 97.734 [97.461, 97.998] | 2.045 [1.930, 2.164] | 50.00 | 74.21 [70.87, 77.52] | +24.207 [+20.873, +27.519] | 96.263 [95.893, 96.623] |
| q9 | absent | 2066 | 393 | 96.994 [96.815, 97.169] | 2.240 [2.167, 2.314] | 50.00 | 66.50 [63.77, 69.24] | +16.503 [+13.769, +19.240] | 95.086 [94.833, 95.334] |
| mg4 | all | 2765 | 395 | 42.179 [41.654, 42.706] | 37.835 [37.186, 38.504] | 50.00 | 62.82 [62.12, 63.49] | +12.815 [+12.116, +13.490] | 39.237 [38.665, 39.802] |
| mg4 | present | 699 | 273 | 45.460 [44.494, 46.411] | 33.571 [32.422, 34.749] | 50.00 | 65.63 [64.49, 66.76] | +15.627 [+14.491, +16.761] | 41.596 [40.660, 42.551] |
| mg4 | absent | 2066 | 393 | 41.068 [40.534, 41.622] | 39.278 [38.561, 39.971] | 50.00 | 61.86 [61.16, 62.57] | +11.864 [+11.160, +12.570] | 38.438 [37.871, 39.027] |

### Independent check of the image-only proxy

Derm7pt lacks annotated lesion regions. For a secondary comparison we selected the largest dark connected area using a fixed luminance rule inside a circular aperture. The rule returned an empty area in 0/395 Derm7pt images. All empty cases remain. To quantify the proxy's limitations, compare it on the separate VGMED skin panel against true masks and a center disk of identical area. The difference uses IoU. Performance on VGMED does not establish accuracy on Derm7pt.

| VGMED | N | Images | Empty % | Proxy IoU | Proxy Dice | Disk IoU | Disk Dice | IoU change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Full | 1014 | 833 | 2.76 | 49.93 [47.53, 52.30] | 58.74 [56.25, 61.21] | 37.66 | 50.15 | +12.26 [+10.49, +14.08] |
| Restricted | 1012 | 832 | 2.77 | 49.85 [47.50, 52.30] | 58.66 [56.20, 61.20] | 37.60 | 50.09 | +12.24 [+10.43, +14.08] |

### Derm7pt proxy overlap

The figures below use only the dermoscopic view, renormalized to unit mass. Excess subtracts proxy area. Query contrast subtracts the mass from the rotated concept. These are descriptive proxy measurements, unsuitable as ground-truth localization scores.

| Family | Annotation | N | Cases | Proxy area | Mass | Excess | Query contrast |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | all | 2765 | 395 | 20.83 | 59.01 | +38.177 [+36.010, +40.406] | -0.000 [-0.000, +0.000] |
| q9 | present | 699 | 273 | 25.28 | 67.19 | +41.908 [+38.768, +44.888] | +3.502 [+1.707, +5.307] |
| q9 | absent | 2066 | 393 | 19.33 | 56.25 | +36.915 [+34.484, +39.287] | -1.185 [-1.810, -0.574] |
| mg4 | all | 2765 | 395 | 20.83 | 39.62 | +18.788 [+17.721, +19.881] | -0.000 [-0.000, +0.000] |
| mg4 | present | 699 | 273 | 25.28 | 49.28 | +23.998 [+22.169, +25.804] | +2.553 [+1.516, +3.591] |
| mg4 | absent | 2066 | 393 | 19.33 | 36.36 | +17.026 [+15.968, +18.087] | -0.864 [-1.249, -0.490] |

### Pre-edit invariance and post-edit differences

Each distance is half the sum of absolute differences between unit-mass grids. Query changes the concept before any intervention. Post compares a second read after removal versus injection. Energy compares normalized token-wise L2 norms of the realized BF16 changes. The next columns compare each post-edit read with the original attention. The final columns count cases with a strictly decreased Stage 1 presence score after removal or a strictly increased score after injection, including ties as failures. These checks describe behavior of the editor itself.

| Family | Panel | N | Query distance | Post distance | Energy distance | Removal distance | Injection distance | Score decreased % | Score increased % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | VGMED | 12574 | 45.3591 [45.0252, 45.6924] | 25.9139 [25.4100, 26.4449] | 2.6490 [2.6377, 2.6603] | 20.3655 | 21.3006 | 100.00 | 100.00 |
| q9 | Derm7pt all | 2765 | 68.7604 [67.8863, 69.6092] | 8.4513 [8.2087, 8.6938] | 2.5323 [2.5106, 2.5542] | 20.2955 | 19.7151 | 100.00 | 100.00 |
| q9 | Derm7pt present | 699 | 66.3606 [64.6243, 68.0068] | 6.8590 [6.4036, 7.3197] | 2.8837 [2.8102, 2.9586] | 16.8991 | 17.0649 | 100.00 | 100.00 |
| q9 | Derm7pt absent | 2066 | 69.5724 [68.6279, 70.5090] | 8.9900 [8.7067, 9.2764] | 2.4134 [2.3819, 2.4455] | 21.4446 | 20.6117 | 100.00 | 100.00 |
| mg4 | VGMED | 12574 | 30.3270 [30.0649, 30.5979] | 4.9760 [4.8530, 5.1032] | 5.0644 [5.0254, 5.1039] | 3.9026 | 5.7155 | 100.00 | 100.00 |
| mg4 | Derm7pt all | 2765 | 34.9550 [34.6633, 35.2470] | 4.4951 [4.3943, 4.5985] | 3.5789 [3.5433, 3.6160] | 2.7548 | 4.1615 | 100.00 | 100.00 |
| mg4 | Derm7pt present | 699 | 34.3925 [33.7880, 35.0019] | 4.2336 [3.9913, 4.4897] | 3.7544 [3.6264, 3.8865] | 2.5917 | 3.7810 | 100.00 | 100.00 |
| mg4 | Derm7pt absent | 2066 | 35.1452 [34.7947, 35.5101] | 4.5836 [4.4584, 4.7112] | 3.5196 [3.4660, 3.5734] | 2.8100 | 4.2903 | 100.00 | 100.00 |

### Within each mixed Derm7pt case

Average the measurements over present concepts, then subtract the average over absent concepts in the same case. Each mixed case gets equal weight. The last column instead gives the distance between the two mean original attention maps, which is nonnegative by construction. Concept identity changes within each case. Annotation strata do not isolate the effect of direction.

| Family | Mixed cases | Top 10% mass | Effective area | Dermoscopy mass | Proxy excess | Query distance | Post distance | Energy distance | Between concepts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 271 | +0.5056 [+0.1538, +0.8419] | -0.0773 [-0.2285, +0.0750] | +2.0367 [-0.4675, +4.5855] | +2.9663 [+0.7030, +5.2664] | -3.7458 [-5.8811, -1.5972] | -2.4606 [-3.1208, -1.7699] | +0.6672 [+0.5349, +0.8052] | 51.2330 [49.5284, 52.9877] |
| mg4 | 271 | +3.8737 [+2.8716, +4.8950] | -4.9680 [-6.3829, -3.5581] | +1.4479 [+0.4304, +2.4974] | +5.5484 [+4.3863, +6.7230] | -1.3366 [-2.3549, -0.3218] | -0.0713 [-0.4434, +0.3125] | +0.4673 [+0.2362, +0.7079] | 23.1460 [22.4607, 23.8216] |

### Within each Derm7pt concept

Present minus absent uses different cases for each fixed concept. The mean row weights all seven concept differences equally.

| Family | Concept | Present | Absent | Top 10% mass | Effective area | Dermoscopy mass | Proxy excess | Query distance | Post distance | Energy distance |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | atypical pigment network | 93 | 302 | +2.4960 | -0.7881 | +8.9074 | +5.4657 | -2.1708 | -2.0748 | +0.0690 |
| q9 | blue-whitish veil | 75 | 320 | +1.7037 | -0.4277 | +8.0969 | +0.9685 | +1.0911 | -2.2957 | +0.0069 |
| q9 | dotted or linear irregular vessels | 30 | 365 | +0.0644 | +0.0188 | +11.1490 | -5.0549 | +3.2967 | +0.6331 | -0.0644 |
| q9 | irregular dots or globules | 177 | 218 | +0.4222 | -0.1597 | +8.9526 | +0.2478 | -2.7667 | -0.9183 | -0.0117 |
| q9 | irregular pigmentation | 124 | 271 | +0.2546 | +0.0039 | +12.1304 | +5.2944 | +1.0000 | -0.9136 | -0.0223 |
| q9 | irregular streaks | 94 | 301 | -0.0401 | -0.1297 | +6.4179 | +2.1407 | -4.2652 | +0.1007 | +0.1868 |
| q9 | regression structures | 106 | 289 | +0.4905 | +0.0190 | +7.4175 | +8.1129 | +0.2830 | -0.3876 | -0.0838 |
| q9 | Unweighted mean | — | — | +0.7702 | -0.2091 | +9.0103 | +2.4536 | -0.5046 | -0.8366 | +0.0115 |
| mg4 | atypical pigment network | 93 | 302 | +1.6382 | -2.3280 | +1.7686 | +1.4277 | +0.1966 | -0.1787 | +0.0641 |
| mg4 | blue-whitish veil | 75 | 320 | +5.6745 | -9.1351 | +1.6637 | +7.4920 | +2.2684 | +0.6956 | -0.1181 |
| mg4 | dotted or linear irregular vessels | 30 | 365 | +2.4157 | -4.6463 | +6.9558 | -1.1490 | -3.4013 | -0.0730 | +0.0024 |
| mg4 | irregular dots or globules | 177 | 218 | +3.8173 | -4.9470 | +3.5441 | +5.3460 | -2.3508 | -0.3590 | +0.0062 |
| mg4 | irregular pigmentation | 124 | 271 | +2.7949 | -2.2298 | +4.5055 | +9.8506 | -2.1813 | -1.7448 | +0.0034 |
| mg4 | irregular streaks | 94 | 301 | +4.1112 | -3.0735 | +3.4805 | +5.9641 | +2.4586 | -1.6507 | -0.0294 |
| mg4 | regression structures | 106 | 289 | +0.5921 | -1.3672 | +2.7491 | -0.3593 | -0.6125 | -0.0750 | -0.5174 |
| mg4 | Unweighted mean | — | — | +3.0063 | -3.9610 | +3.5239 | +4.0817 | -0.5175 | -0.4837 | -0.0841 |

### Pre-existing case exclusions

The earlier review masks apply to the same fixed questions and operators. The final three columns show within-case present minus absent changes in each restricted cohort.

| Family | Exclusion rule | Cases | Top 10% mass | Proxy excess | Mixed | Top change | Proxy change | Post distance change |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | frozen train | 386 | 97.193 [97.035, 97.347] | +38.215 [+35.989, +40.376] | 266 | +0.4819 [+0.1325, +0.8261] | +2.7695 [+0.4894, +5.0875] | -2.4899 [-3.1573, -1.7903] |
| q9 | conservative | 342 | 97.163 [96.997, 97.327] | +37.963 [+35.617, +40.311] | 236 | +0.4291 [+0.0420, +0.8054] | +2.8184 [+0.3467, +5.2966] | -2.3974 [-3.1154, -1.6440] |
| q9 | single view | 393 | 97.178 [97.020, 97.329] | +38.246 [+36.056, +40.399] | 269 | +0.5034 [+0.1591, +0.8365] | +2.8888 [+0.6006, +5.1917] | -2.4468 [-3.1195, -1.7426] |
| mg4 | frozen train | 386 | 42.144 [41.611, 42.675] | +18.654 [+17.592, +19.697] | 266 | +3.8337 [+2.8121, +4.8371] | +5.4688 [+4.2771, +6.6579] | -0.0979 [-0.4648, +0.2738] |
| mg4 | conservative | 342 | 41.845 [41.300, 42.402] | +18.101 [+16.996, +19.229] | 236 | +3.5668 [+2.4750, +4.6609] | +5.4306 [+4.1529, +6.6887] | -0.0482 [-0.4478, +0.3525] |
| mg4 | single view | 393 | 42.206 [41.679, 42.729] | +18.836 [+17.777, +19.878] | 269 | +3.9310 [+2.9354, +4.9474] | +5.5505 [+4.3790, +6.7269] | -0.0653 [-0.4407, +0.3135] |

### Figure manifest

The four publication figures stay in outputs/paper/fig4_grounding_maps/. The review containing photographs stays separately under outputs/story/spatial/restricted/. No raw image is in the publication directory. Select examples by minimum SHA-256 in the declared stratum. The main page contrasts two concepts on one mixed case. The atlas contrasts two cases per concept on seven pages. The separate direction page holds the original inputs fixed. The VGMED page contains a reference region. The photo review is restricted to the server. Files containing raw photographs must stay there. No plot or example data were committed.

| File | Pages | Bytes | Content | SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| fig4_grounding_maps.pdf | 1 | 170202 | vector maps | dc8fa9a1df281c59f1548250bb704a95be6be97e5d281d76cdb1da4c784bc0a8 |
| fig4_checklist_atlas.pdf | 7 | 614791 | vector maps | 4a270bd87821c689a8467ec335c084b4ac0ea845aa7c7d4c540e38522e184a2c |
| fig4_vgmed_reference.pdf | 1 | 117845 | reference mask | 7b3e10087ceb1447bee9924d0cbd8bf46428f42a8568c60afc715afa95bc4a4e |
| fig4_direction_contrasts.pdf | 1 | 178294 | vector maps | c88a3a855efe68baedb9e1fe8f07a91251db550cac5e7b5d4739e02e9672bdb4 |
| local_review_restricted.pdf | 1 | 2388817 | restricted review only | 45376cb28b13d8e5844e419eebe0e3f9bc1bb10eeb3f81d1628bf097464f2e92 |

### Local audit record

These digests bind aggregate measurements, withheld examples, the input seal and the figure manifest.

| Path | SHA-256 |
| --- | ---: |
| outputs/story/spatial/sealed.json | 45c634bcea4a426402c7eaf838e4f92adda12266d62d444ae958f52e94c1425d |
| outputs/story/spatial/summary.json | d081ca9c23653dc4822e4a34aaa0b53693e34c3a51d812b1f4e83c213fd5ac1d |
| outputs/story/spatial/examples.json | 03e0d35b81e1fca6a0b425e7856ac7dff168103603678c0a2f33d882909acc98 |
| outputs/story/spatial/display.json | cf087ed725ad1674fb625c406131af09284eac06ac0bc655a1a90569edbf69a7 |
| outputs/story/spatial/figure_manifest.json | e04ca704da452ddcb62e8858c428a3cbc940323d805feb0cbb6969d3cd7bd438 |
| outputs/paper/fig4_grounding_maps/manifest.json | 018a8eea558b009e634a449f0d62bb05baf8cd5b5f391e96f14d104db6f89e25 |
| q9 Stage 1 operator | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 |
| mg4 Stage 1 operator | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da |

### Figure 1 numerical replay

The single-case CPU export predates this independent batched GPU pass. Each difference compares spatial values on the same eight-by-eight grid after the identical area-overlap and maximum normalization. The two grids cover the displayed crop and the original second view. The source asset remains unchanged. Replay SHA-256 042601ad231f085d9342c151c6e3c4f5c69bee45a667d0661ec64051923f809e.

| Map | Pearson correlation | Mean absolute difference | Maximum absolute difference | Same peak |
| --- | ---: | ---: | ---: | ---: |
| crop_attention_weights | 0.99999949 | 0.00007506 | 0.00095916 | True |
| crop_edit_delta_norm | 0.99999987 | 0.00008515 | 0.00070174 | True |
| full_attention_weights | 0.99999969 | 0.00004221 | 0.00079039 | True |
| full_edit_delta_norm | 0.99999974 | 0.00008691 | 0.00078430 | True |
