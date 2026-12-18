# TASK-009 · Collect both signs for q9 before opening targets

## Collect both signs for q9 before opening targets · 2026-12-18T05:53:52Z

Eight workers started q9 under the 70-hour guard at 2026-12-18T05:53:50.264277+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

## Collect both signs for mg4 before opening targets · 2026-12-18T06:19:45Z

Eight workers started mg4 under the 70-hour guard at 2026-12-18T06:19:43.414116+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

The frozen Qwen collection finished with eight validated rank indexes. An additional read-only check was registered before inspecting the evaluation labels. It uses interleaved scikit-learn ROC curves for both directions, signed AUC and zero-threshold BAcc. It also independently reconstructs the three absent AUC contrasts between full V-PMI and both CVC scores by cumulative ranks on the same paired cluster draws. The review program SHA-256 is 5cf159b5c186030c727f0ca9a0d3ec6ed8b6432f8baa0d4e78f79fb1abd1c222. After adding the check, all four supported configurations passed 639 CPU tests each. Neither score collection program nor the primary statistical procedure changed.

## Seal both verifier archives and pre-existing DermLIP predictions · 2026-12-18T06:40:55Z

Reopened and sealed 160 score shards over 137,520 directed assertions across both reference families. All identity, membership, prompt, input and score digests match. The saved DermLIP prompt pairs cover 33,773 identical dermatology questions. There is no dermatology proxy score for IU-Xray. The prediction certificate SHA-256 is cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836.

| Reference | Shards | Pairs | SFT | Editor | Training fit | Gray cache |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 80 | 34380 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 | d545450cf5162793bcb63d6e37c26c0abbbddc821495de453452b8abd41531f4 | b8941c9c32785de1029f9536edaa5b20107a05223b9ad9c7e8d654a03a913cc8 |
| mg4 | 80 | 34380 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da | 5fae282acdb99b2df7252bb28eca6898533d8543aeae8456186e289afa9d9f40 | b89fe23930f0091dfd03b8a52e6cf7bef9cb5c69baebdd0f38255c81280efc3b |

## Compare frozen step verifiers across 137520 assertions · 2026-12-18T06:44:24Z

Across the six backbone and dataset combinations, full observation V-PMI had a nonpositive mean for truthful absences in 4/6. The upper 95% limit was nonpositive in 4/6. At least half of the truthful negatives met the blank probability ≥ 0.90 condition on the whole observation in 6/6. Raw CVC had a positive mean for both truthful polarities in 3/6, and centered CVC did so in 5/6. These are descriptive counts over Qwen3.5-9B and MedGemma-4B on Derm7pt, all of SkinCon and explicit IU-Xray. Both models saw the same evaluation cases.

Across these six comparisons, absent AUC was higher for raw CVC than full V-PMI in 4/6. Paired lower limits exceeded zero in 3/6. For centered CVC the counts were 2/6 and 1/6. Full V-PMI had a lower absent AUC than present AUC with the entire interval below zero in 1/6.

### What Proposition 1 predicts

If the blank probability of a particular sequence is at least 0.90, its log-probability advantage over blank is at most −log(0.90) = 0.10536 nats, since the observed probability is at most one. This upper bound allows small positive values. It places no restriction on ranking within that interval. High blank probability on the status token also need not extend to the full observation. A GRPO advantage additionally depends on the other sampled steps and group normalization. We therefore examine each quantity separately. The same six conditions appear below. The two SkinCon subsets are reported separately in the detailed tables to avoid double counting.

| Panel | Family | V-PMI true present | V-PMI true absent | Blank ≥ 0.9 on absent, full % | Status only % | Absent AUC V-PMI | Raw | Centered |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | +1.6218 | -0.0733 | 100.00 | 100.00 | 84.71 | 84.70 | 83.27 |
| Derm7pt | mg4 | +1.7886 | -0.1545 | 86.01 | 86.01 | 81.93 | 76.14 | 77.42 |
| SkinCon | q9 | +3.3726 | -0.0446 | 90.71 | 92.89 | 95.20 | 95.39 | 88.04 |
| SkinCon | mg4 | +0.9907 | -0.0612 | 74.13 | 76.28 | 85.71 | 93.48 | 84.59 |
| IU-Xray | q9 | +1.2283 | +0.0180 | 97.66 | 97.66 | 90.35 | 96.57 | 95.15 |
| IU-Xray | mg4 | +0.7215 | +0.0143 | 97.12 | 97.12 | 90.82 | 97.76 | 96.42 |

### Frozen evaluation set

All rows are held-out finding questions. Every question has one truthful and one contradicted assertion. q9 denotes Qwen3.5-9B and mg4 denotes MedGemma-4B. The 10 unseen SkinCon findings have zero prior offsets. Column counts for centering refer to available training offsets. The MedGemma centered margin is an offline measurement only. Its training gate failed.

Both families used fixed adapters at SFT step 2,643 and locked Stage 1 operators. We verified all 137,520 directed assertions and the existing external prompt cosines before joining the labels. Source questions and evaluation templates agree modulo canonical capitalization. Case normalization changed 3230 SkinCon questions. A second lookup into the original case annotations reconciled all targets and image paths. Each interval uses the 2.5th and 97.5th percentiles of the same 10,000 paired cluster draws for the panel, seed 2027. Case sampling omits optimizer variability. Intervals have no multiplicity adjustment.

| Panel | Questions | Present | Absent | Concepts | Groups | Resampled unit | q9 centered | mg4 centered |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 2765 | 699 | 2066 | 7 | 395 | official case | 2765 | 2765 |
| SkinCon | 31008 | 2006 | 29002 | 48 | 644 | content group | 24548 | 24548 |
| SkinCon seen | 24548 | 1833 | 22715 | 38 | 644 | content group | 24548 | 24548 |
| SkinCon unseen | 6460 | 173 | 6287 | 10 | 644 | content group | 0 | 0 |
| IU-Xray | 607 | 51 | 556 | 13 | 338 | study | 206 | 206 |

### Assertion verification and the zero threshold

Scores in this table are percentages with 95% intervals. Each polarity-specific AUC compares truthful to contradicted claims of that polarity. Pooled signed AUC ranks both types of truthful assertion against both types of contradiction. Tied ranks get half a win. BAcc uses a strict score > 0 for support. No threshold was selected from evaluation labels.

V-PMI sums token log probabilities under real and gray images at the locked reference temperature 0.8, using the training parser's full observation span. A negative assertion keeps its own log ratio. DermLIP uses the original cosine of the matching assertion text and the image, averaged across the two views on Derm7pt. The proxy scores are shared across rows for the two families. IU-Xray has no DermLIP score.

For a sign y in {+1, −1}, the raw support is the smaller of the signed binary and native SFT log odds. The centered support is the signed mean after subtracting the corresponding training midpoints. The edit term is y times the drop in the frozen base model's log odds after removal for a positive claim or injection for a negative claim. Both CVC scores take the minimum of the relevant support and the edit term. These are the unscaled v4/v5 and v6 verifier margins, before reward thresholds, nonlinear scaling or repeat penalties.

| Panel | Family | Verifier | Present AUC | Absent AUC | Signed AUC | BAcc at zero |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | V-PMI | 85.00 [83.13, 86.77] | 84.71 [82.80, 86.52] | 69.43 [67.10, 71.80] | 65.59 [63.20, 68.03] |
| Derm7pt | q9 | DermLIP | 67.99 [65.63, 70.27] | 39.36 [36.92, 41.87] | 52.10 [51.50, 52.73] | 51.28 [50.89, 51.70] |
| Derm7pt | q9 | CVC raw | 85.18 [83.31, 86.97] | 84.70 [82.80, 86.49] | 89.73 [88.30, 91.07] | 79.37 [77.83, 80.92] |
| Derm7pt | q9 | CVC centered | 83.28 [81.28, 85.17] | 83.27 [81.28, 85.16] | 84.46 [82.43, 86.37] | 74.59 [72.48, 76.71] |
| Derm7pt | mg4 | V-PMI | 79.69 [77.50, 81.79] | 81.93 [79.85, 83.98] | 52.76 [50.14, 55.38] | 48.54 [46.17, 50.92] |
| Derm7pt | mg4 | DermLIP | 67.99 [65.63, 70.27] | 39.36 [36.92, 41.87] | 52.10 [51.50, 52.73] | 51.28 [50.89, 51.70] |
| Derm7pt | mg4 | CVC raw | 81.55 [79.35, 83.66] | 76.14 [73.83, 78.39] | 85.98 [84.30, 87.59] | 75.59 [73.98, 77.20] |
| Derm7pt | mg4 | CVC centered | 79.93 [77.65, 82.08] | 77.42 [75.05, 79.70] | 79.37 [76.96, 81.61] | 70.65 [68.50, 72.75] |
| SkinCon | q9 | V-PMI | 87.06 [86.51, 87.59] | 95.20 [94.56, 95.79] | 62.40 [61.46, 63.33] | 61.16 [60.22, 62.08] |
| SkinCon | q9 | DermLIP | 64.11 [62.96, 65.24] | 40.84 [39.65, 42.01] | 54.48 [53.77, 55.22] | 53.15 [52.58, 53.73] |
| SkinCon | q9 | CVC raw | 96.30 [95.91, 96.68] | 95.39 [94.90, 95.87] | 97.07 [96.92, 97.22] | 87.76 [87.44, 88.09] |
| SkinCon | q9 | CVC centered | 91.22 [90.58, 91.86] | 88.04 [87.23, 88.84] | 91.21 [90.72, 91.69] | 81.81 [81.22, 82.41] |
| SkinCon | mg4 | V-PMI | 82.55 [81.88, 83.23] | 85.71 [84.53, 86.88] | 74.40 [73.67, 75.14] | 72.89 [72.18, 73.61] |
| SkinCon | mg4 | DermLIP | 64.11 [62.96, 65.24] | 40.84 [39.65, 42.01] | 54.48 [53.77, 55.22] | 53.15 [52.58, 53.73] |
| SkinCon | mg4 | CVC raw | 94.51 [93.94, 95.06] | 93.48 [92.87, 94.10] | 94.93 [94.71, 95.15] | 87.04 [86.67, 87.41] |
| SkinCon | mg4 | CVC centered | 88.07 [87.12, 89.00] | 84.59 [83.53, 85.65] | 88.12 [87.58, 88.66] | 79.71 [79.10, 80.34] |
| SkinCon seen | q9 | V-PMI | 88.11 [87.59, 88.62] | 96.16 [95.63, 96.66] | 65.75 [64.88, 66.61] | 64.78 [63.90, 65.64] |
| SkinCon seen | q9 | DermLIP | 62.77 [61.57, 63.95] | 42.33 [41.10, 43.52] | 54.69 [54.03, 55.38] | 53.23 [52.69, 53.77] |
| SkinCon seen | q9 | CVC raw | 96.83 [96.49, 97.17] | 96.67 [96.29, 97.03] | 97.69 [97.56, 97.83] | 90.77 [90.46, 91.09] |
| SkinCon seen | q9 | CVC centered | 91.12 [90.45, 91.78] | 89.70 [88.98, 90.40] | 91.19 [90.66, 91.72] | 83.22 [82.55, 83.89] |
| SkinCon seen | mg4 | V-PMI | 83.46 [82.83, 84.08] | 87.76 [86.50, 88.96] | 77.68 [77.05, 78.30] | 76.89 [76.25, 77.51] |
| SkinCon seen | mg4 | DermLIP | 62.77 [61.57, 63.95] | 42.33 [41.10, 43.52] | 54.69 [54.03, 55.38] | 53.23 [52.69, 53.77] |
| SkinCon seen | mg4 | CVC raw | 95.31 [94.84, 95.77] | 95.18 [94.65, 95.70] | 95.64 [95.43, 95.84] | 88.98 [88.64, 89.31] |
| SkinCon seen | mg4 | CVC centered | 88.04 [87.07, 88.96] | 86.32 [85.29, 87.34] | 87.63 [86.99, 88.26] | 79.74 [79.02, 80.44] |
| SkinCon unseen | q9 | V-PMI | 87.03 [84.81, 89.14] | 83.45 [79.46, 87.16] | 49.45 [47.61, 51.25] | 47.39 [45.68, 49.11] |
| SkinCon unseen | q9 | DermLIP | 81.54 [78.01, 84.94] | 24.34 [20.31, 28.42] | 53.67 [52.67, 54.71] | 52.86 [51.98, 53.74] |
| SkinCon unseen | q9 | CVC raw | 89.03 [86.93, 90.95] | 77.25 [73.06, 81.29] | 97.13 [96.73, 97.51] | 76.33 [75.56, 77.09] |
| SkinCon unseen | q9 | CVC centered | 88.81 [86.72, 90.76] | 73.93 [69.69, 77.95] | 95.80 [95.30, 96.28] | 76.46 [75.63, 77.27] |
| SkinCon unseen | mg4 | V-PMI | 82.06 [78.99, 85.03] | 70.95 [67.42, 74.34] | 60.29 [58.65, 61.96] | 57.71 [56.25, 59.19] |
| SkinCon unseen | mg4 | DermLIP | 81.54 [78.01, 84.94] | 24.34 [20.31, 28.42] | 53.67 [52.67, 54.71] | 52.86 [51.98, 53.74] |
| SkinCon unseen | mg4 | CVC raw | 82.55 [78.69, 86.11] | 75.40 [71.51, 79.14] | 92.93 [92.22, 93.64] | 79.67 [78.71, 80.64] |
| SkinCon unseen | mg4 | CVC centered | 82.86 [79.06, 86.37] | 74.28 [70.45, 77.92] | 92.28 [91.54, 93.02] | 79.63 [78.63, 80.65] |
| IU-Xray | q9 | V-PMI | 95.33 [90.25, 98.74] | 90.35 [82.57, 96.51] | 96.08 [94.45, 97.57] | 95.72 [94.07, 97.29] |
| IU-Xray | q9 | CVC raw | 96.05 [91.32, 99.01] | 96.57 [91.78, 99.41] | 99.22 [98.38, 99.77] | 95.39 [93.84, 96.81] |
| IU-Xray | q9 | CVC centered | 93.89 [88.65, 97.58] | 95.15 [89.84, 98.86] | 98.89 [97.95, 99.57] | 94.73 [93.04, 96.31] |
| IU-Xray | mg4 | V-PMI | 94.44 [89.18, 98.17] | 90.82 [82.36, 97.50] | 96.55 [94.92, 97.96] | 96.21 [94.55, 97.69] |
| IU-Xray | mg4 | CVC raw | 97.26 [93.59, 99.46] | 97.76 [95.35, 99.47] | 99.45 [98.88, 99.85] | 97.36 [96.07, 98.51] |
| IU-Xray | mg4 | CVC centered | 96.13 [91.37, 99.12] | 96.42 [91.59, 99.43] | 99.26 [98.44, 99.82] | 97.45 [96.15, 98.60] |

### Means by claim truth and sign

True columns include paired 95% intervals. V-PMI is measured in nats, the external scores in cosine units and CVC in log-odds margins. Compare signs within units. Absolute magnitudes across scoring functions have different scales.

| Panel | Family | Verifier | True present | True absent | Absent − present | False present | False absent |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | V-PMI | +1.6218 [+1.4972, +1.7336] | -0.0733 [-0.0872, -0.0601] | -1.6950 [-1.8131, -1.5653] | -0.8517 | -0.5153 |
| Derm7pt | q9 | DermLIP | +0.2679 [+0.2591, +0.2766] | +0.1899 [+0.1839, +0.1960] | -0.0780 [-0.0882, -0.0672] | +0.1872 | +0.2313 |
| Derm7pt | q9 | CVC raw | -0.6475 [-0.7870, -0.5166] | +2.3749 [+2.1992, +2.5511] | +3.0225 [+2.7752, +3.2737] | -3.2787 | -0.6468 |
| Derm7pt | q9 | CVC centered | +0.8638 [+0.6977, +1.0176] | +1.6007 [+1.4281, +1.7710] | +0.7369 [+0.4752, +1.0096] | -1.6102 | -0.8639 |
| Derm7pt | mg4 | V-PMI | +1.7886 [+1.6883, +1.8817] | -0.1545 [-0.1750, -0.1349] | -1.9432 [-2.0460, -1.8335] | +0.5153 | -0.6166 |
| Derm7pt | mg4 | DermLIP | +0.2679 [+0.2591, +0.2766] | +0.1899 [+0.1839, +0.1960] | -0.0780 [-0.0882, -0.0672] | +0.1872 | +0.2313 |
| Derm7pt | mg4 | CVC raw | -0.5390 [-0.7000, -0.3887] | +1.3086 [+1.2290, +1.3875] | +1.8476 [+1.6568, +2.0505] | -2.7626 | -0.2639 |
| Derm7pt | mg4 | CVC centered | +0.6200 [+0.4528, +0.7801] | +0.7046 [+0.6034, +0.8021] | +0.0846 [-0.1367, +0.3126] | -1.0481 | -0.7539 |
| SkinCon | q9 | V-PMI | +3.3726 [+3.2934, +3.4525] | -0.0446 [-0.0492, -0.0399] | -3.4171 [-3.4984, -3.3362] | -0.4896 | -2.3873 |
| SkinCon | q9 | DermLIP | +0.0254 [+0.0187, +0.0320] | -0.0179 [-0.0236, -0.0120] | -0.0432 [-0.0494, -0.0372] | -0.0378 | +0.0230 |
| SkinCon | q9 | CVC raw | +1.5412 [+1.4566, +1.6283] | +2.6255 [+2.5881, +2.6637] | +1.0843 [+1.0008, +1.1661] | -5.2828 | -3.0199 |
| SkinCon | q9 | CVC centered | +1.2688 [+1.1941, +1.3431] | +1.7508 [+1.7090, +1.7933] | +0.4820 [+0.4080, +0.5579] | -2.8465 | -1.4285 |
| SkinCon | mg4 | V-PMI | +0.9907 [+0.9168, +1.0637] | -0.0612 [-0.0718, -0.0509] | -1.0520 [-1.1265, -0.9769] | -1.5587 | -2.3585 |
| SkinCon | mg4 | DermLIP | +0.0254 [+0.0187, +0.0320] | -0.0179 [-0.0236, -0.0120] | -0.0432 [-0.0494, -0.0372] | -0.0378 | +0.0230 |
| SkinCon | mg4 | CVC raw | +1.7663 [+1.6429, +1.8930] | +2.1788 [+2.1326, +2.2263] | +0.4125 [+0.2904, +0.5313] | -4.8716 | -4.6669 |
| SkinCon | mg4 | CVC centered | +1.2926 [+1.1883, +1.3967] | +1.2832 [+1.2353, +1.3317] | -0.0094 [-0.1117, +0.0919] | -2.4808 | -1.7699 |
| SkinCon seen | q9 | V-PMI | +3.3072 [+3.2268, +3.3885] | -0.0779 [-0.0831, -0.0727] | -3.3850 [-3.4670, -3.3041] | -0.7471 | -2.5586 |
| SkinCon seen | q9 | DermLIP | +0.0160 [+0.0090, +0.0228] | -0.0183 [-0.0240, -0.0124] | -0.0343 [-0.0404, -0.0282] | -0.0395 | +0.0157 |
| SkinCon seen | q9 | CVC raw | +1.7831 [+1.7042, +1.8669] | +3.3136 [+3.2674, +3.3609] | +1.5305 [+1.4494, +1.6105] | -5.4076 | -3.2176 |
| SkinCon seen | q9 | CVC centered | +1.4540 [+1.3779, +1.5305] | +2.1856 [+2.1337, +2.2385] | +0.7316 [+0.6510, +0.8128] | -2.4319 | -1.5074 |
| SkinCon seen | mg4 | V-PMI | +0.9705 [+0.8978, +1.0430] | +0.0702 [+0.0629, +0.0774] | -0.9003 [-0.9730, -0.8273] | -1.6877 | -2.4730 |
| SkinCon seen | mg4 | DermLIP | +0.0160 [+0.0090, +0.0228] | -0.0183 [-0.0240, -0.0124] | -0.0343 [-0.0404, -0.0282] | -0.0395 | +0.0157 |
| SkinCon seen | mg4 | CVC raw | +2.0491 [+1.9340, +2.1673] | +2.6623 [+2.6108, +2.7155] | +0.6133 [+0.4985, +0.7249] | -5.0495 | -4.9885 |
| SkinCon seen | mg4 | CVC centered | +1.5047 [+1.4048, +1.6059] | +1.4936 [+1.4406, +1.5472] | -0.0111 [-0.1109, +0.0877] | -2.0779 | -1.8506 |
| SkinCon unseen | q9 | V-PMI | +4.0659 [+3.8166, +4.3174] | +0.0758 [+0.0672, +0.0843] | -3.9901 [-4.2426, -3.7400] | +0.4408 | -0.5727 |
| SkinCon unseen | q9 | DermLIP | +0.1244 [+0.1043, +0.1446] | -0.0164 [-0.0226, -0.0099] | -0.1408 [-0.1620, -0.1199] | -0.0313 | +0.1011 |
| SkinCon unseen | q9 | CVC raw | -1.0220 [-1.2419, -0.8151] | +0.1394 [+0.1194, +0.1597] | +1.1614 [+0.9534, +1.3826] | -4.8322 | -0.9249 |
| SkinCon unseen | q9 | CVC centered | -0.6933 [-0.9061, -0.4914] | +0.1798 [+0.1615, +0.1984] | +0.8731 [+0.6701, +1.0889] | -4.3443 | -0.5928 |
| SkinCon unseen | mg4 | V-PMI | +1.2048 [+0.9681, +1.4252] | -0.5362 [-0.5725, -0.5012] | -1.7410 [-1.9684, -1.5002] | -1.0927 | -1.1452 |
| SkinCon unseen | mg4 | DermLIP | +0.1244 [+0.1043, +0.1446] | -0.0164 [-0.0226, -0.0099] | -0.1408 [-0.1620, -0.1199] | -0.0313 | +0.1011 |
| SkinCon unseen | mg4 | CVC raw | -1.2298 [-1.6044, -0.8857] | +0.4319 [+0.3625, +0.5046] | +1.6617 [+1.3096, +2.0487] | -4.2285 | -1.2587 |
| SkinCon unseen | mg4 | CVC centered | -0.9548 [-1.3273, -0.6108] | +0.5227 [+0.4528, +0.5956] | +1.4776 [+1.1251, +1.8597] | -3.9362 | -0.9158 |
| IU-Xray | q9 | V-PMI | +1.2283 [+0.6812, +1.6853] | +0.0180 [+0.0039, +0.0282] | -1.2103 [-1.6687, -0.6646] | -3.2338 | -2.6982 |
| IU-Xray | q9 | CVC raw | -0.8603 [-1.5306, -0.2690] | +5.4276 [+5.3124, +5.5328] | +6.2879 [+5.6778, +6.9747] | -7.0533 | -3.1544 |
| IU-Xray | q9 | CVC centered | -0.3119 [-1.0267, +0.3785] | +5.4094 [+5.2685, +5.5489] | +5.7213 [+5.0071, +6.4554] | -5.4725 | -2.6866 |
| IU-Xray | mg4 | V-PMI | +0.7215 [+0.2630, +1.1844] | +0.0143 [+0.0081, +0.0205] | -0.7072 [-1.1694, -0.2476] | -1.9545 | -2.4449 |
| IU-Xray | mg4 | CVC raw | +0.0588 [-0.9464, +0.8977] | +5.2871 [+5.1953, +5.3757] | +5.2283 [+4.3848, +6.2369] | -9.5980 | -4.1176 |
| IU-Xray | mg4 | CVC centered | +0.9136 [-0.0192, +1.7798] | +6.6597 [+6.5289, +6.7850] | +5.7461 [+4.8776, +6.6918] | -6.6882 | -3.2972 |

### Differences in verification quality

Values are differences in percentage points, first score minus second, paired within each draw. The status comparison changes the observation span only.

| Panel | Family | Contrast | Present AUC | Absent AUC | Signed AUC | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | CVC raw − V-PMI | +0.18 [-0.24, +0.61] | -0.01 [-0.41, +0.44] | +20.30 [+18.16, +22.44] | +13.78 [+11.56, +15.99] |
| Derm7pt | q9 | CVC centered − V-PMI | -1.72 [-2.39, -1.05] | -1.44 [-2.24, -0.66] | +15.04 [+13.50, +16.57] | +9.01 [+7.23, +10.81] |
| Derm7pt | q9 | CVC centered − CVC raw | -1.90 [-2.72, -1.10] | -1.43 [-2.23, -0.65] | -5.26 [-6.54, -4.06] | -4.77 [-6.24, -3.35] |
| Derm7pt | q9 | CVC raw − DermLIP | +17.19 [+14.47, +19.93] | +45.33 [+42.25, +48.26] | +37.63 [+36.18, +39.01] | +28.08 [+26.56, +29.62] |
| Derm7pt | q9 | CVC centered − DermLIP | +15.28 [+12.44, +18.10] | +43.90 [+40.77, +46.92] | +32.36 [+30.36, +34.23] | +23.31 [+21.18, +25.41] |
| Derm7pt | q9 | V-PMI − Status only | +0.02 [+0.00, +0.03] | -0.00 [-0.01, +0.00] | -0.00 [-0.01, +0.00] | -0.09 [-0.25, +0.07] |
| Derm7pt | mg4 | CVC raw − V-PMI | +1.86 [+0.76, +3.03] | -5.79 [-7.08, -4.55] | +33.22 [+30.21, +36.23] | +27.05 [+24.12, +29.87] |
| Derm7pt | mg4 | CVC centered − V-PMI | +0.24 [-0.55, +1.05] | -4.52 [-5.65, -3.44] | +26.61 [+23.97, +29.27] | +22.12 [+19.51, +24.70] |
| Derm7pt | mg4 | CVC centered − CVC raw | -1.62 [-2.56, -0.67] | +1.28 [+0.14, +2.43] | -6.61 [-8.11, -5.16] | -4.94 [-6.53, -3.42] |
| Derm7pt | mg4 | CVC raw − DermLIP | +13.56 [+10.72, +16.46] | +36.78 [+33.45, +40.00] | +33.88 [+32.20, +35.50] | +24.30 [+22.69, +25.90] |
| Derm7pt | mg4 | CVC centered − DermLIP | +11.94 [+8.99, +14.89] | +38.05 [+34.71, +41.20] | +27.26 [+24.94, +29.48] | +19.37 [+17.22, +21.48] |
| Derm7pt | mg4 | V-PMI − Status only | +0.00 [-0.03, +0.04] | +0.01 [-0.04, +0.06] | -0.01 [-0.02, +0.01] | -0.20 [-0.34, -0.07] |
| SkinCon | q9 | CVC raw − V-PMI | +9.24 [+8.74, +9.74] | +0.19 [-0.23, +0.64] | +34.68 [+33.83, +35.54] | +26.61 [+25.82, +27.42] |
| SkinCon | q9 | CVC centered − V-PMI | +4.16 [+3.58, +4.77] | -7.16 [-7.98, -6.34] | +28.81 [+28.12, +29.49] | +20.66 [+19.95, +21.37] |
| SkinCon | q9 | CVC centered − CVC raw | -5.08 [-5.57, -4.60] | -7.35 [-8.03, -6.68] | -5.87 [-6.25, -5.49] | -5.95 [-6.38, -5.53] |
| SkinCon | q9 | CVC raw − DermLIP | +32.19 [+30.96, +33.45] | +54.55 [+53.32, +55.82] | +42.59 [+41.86, +43.30] | +34.62 [+33.99, +35.24] |
| SkinCon | q9 | CVC centered − DermLIP | +27.12 [+25.88, +28.37] | +47.19 [+45.71, +48.68] | +36.73 [+35.90, +37.53] | +28.67 [+27.88, +29.45] |
| SkinCon | q9 | V-PMI − Status only | -0.21 [-0.26, -0.15] | -0.45 [-0.72, -0.21] | -0.27 [-0.33, -0.22] | -0.72 [-0.81, -0.63] |
| SkinCon | mg4 | CVC raw − V-PMI | +11.95 [+11.33, +12.59] | +7.77 [+6.77, +8.81] | +20.53 [+19.92, +21.15] | +14.15 [+13.59, +14.71] |
| SkinCon | mg4 | CVC centered − V-PMI | +5.52 [+4.76, +6.28] | -1.12 [-2.02, -0.22] | +13.73 [+13.31, +14.13] | +6.82 [+6.35, +7.28] |
| SkinCon | mg4 | CVC centered − CVC raw | -6.44 [-7.12, -5.78] | -8.89 [-9.71, -8.11] | -6.81 [-7.23, -6.39] | -7.32 [-7.78, -6.87] |
| SkinCon | mg4 | CVC raw − DermLIP | +30.40 [+29.09, +31.72] | +52.64 [+51.37, +53.96] | +40.45 [+39.72, +41.16] | +33.89 [+33.24, +34.53] |
| SkinCon | mg4 | CVC centered − DermLIP | +23.97 [+22.55, +25.38] | +43.75 [+42.15, +45.41] | +33.64 [+32.78, +34.50] | +26.57 [+25.76, +27.38] |
| SkinCon | mg4 | V-PMI − Status only | +0.80 [+0.66, +0.94] | -1.65 [-1.83, -1.45] | -0.28 [-0.39, -0.17] | -1.07 [-1.20, -0.93] |
| SkinCon seen | q9 | CVC raw − V-PMI | +8.72 [+8.25, +9.20] | +0.51 [+0.15, +0.90] | +31.95 [+31.16, +32.75] | +26.00 [+25.25, +26.78] |
| SkinCon seen | q9 | CVC centered − V-PMI | +3.01 [+2.41, +3.61] | -6.46 [-7.19, -5.72] | +25.45 [+24.87, +26.02] | +18.45 [+17.81, +19.10] |
| SkinCon seen | q9 | CVC centered − CVC raw | -5.71 [-6.29, -5.16] | -6.97 [-7.57, -6.39] | -6.50 [-6.95, -6.06] | -7.55 [-8.08, -7.02] |
| SkinCon seen | q9 | CVC raw − DermLIP | +34.07 [+32.81, +35.33] | +54.34 [+53.12, +55.60] | +43.00 [+42.32, +43.66] | +37.55 [+36.96, +38.13] |
| SkinCon seen | q9 | CVC centered − DermLIP | +28.35 [+27.10, +29.64] | +47.37 [+45.93, +48.82] | +36.50 [+35.70, +37.30] | +30.00 [+29.19, +30.82] |
| SkinCon seen | q9 | V-PMI − Status only | +0.00 [-0.00, +0.00] | -0.00 [-0.00, +0.00] | -0.02 [-0.03, -0.01] | -0.13 [-0.19, -0.08] |
| SkinCon seen | mg4 | CVC raw − V-PMI | +11.85 [+11.27, +12.43] | +7.42 [+6.33, +8.53] | +17.96 [+17.44, +18.48] | +12.09 [+11.58, +12.61] |
| SkinCon seen | mg4 | CVC centered − V-PMI | +4.58 [+3.81, +5.35] | -1.44 [-2.38, -0.49] | +9.95 [+9.58, +10.31] | +2.85 [+2.37, +3.32] |
| SkinCon seen | mg4 | CVC centered − CVC raw | -7.27 [-8.06, -6.52] | -8.86 [-9.71, -8.04] | -8.01 [-8.53, -7.48] | -9.24 [-9.81, -8.67] |
| SkinCon seen | mg4 | CVC raw − DermLIP | +32.54 [+31.23, +33.87] | +52.85 [+51.60, +54.14] | +40.95 [+40.25, +41.61] | +35.75 [+35.16, +36.36] |
| SkinCon seen | mg4 | CVC centered − DermLIP | +25.27 [+23.84, +26.68] | +43.99 [+42.38, +45.63] | +32.94 [+32.06, +33.83] | +26.51 [+25.65, +27.38] |
| SkinCon seen | mg4 | V-PMI − Status only | +0.00 [+0.00, +0.01] | -0.00 [-0.00, +0.00] | +0.01 [+0.00, +0.02] | -0.00 [-0.01, +0.01] |
| SkinCon unseen | q9 | CVC raw − V-PMI | +2.00 [+0.88, +3.10] | -6.19 [-9.50, -2.97] | +47.68 [+46.02, +49.37] | +28.94 [+27.37, +30.54] |
| SkinCon unseen | q9 | CVC centered − V-PMI | +1.78 [+0.64, +2.92] | -9.52 [-13.25, -5.89] | +46.36 [+44.73, +47.99] | +29.06 [+27.47, +30.68] |
| SkinCon unseen | q9 | CVC centered − CVC raw | -0.22 [-0.49, +0.06] | -3.33 [-4.68, -2.06] | -1.33 [-1.49, -1.18] | +0.12 [-0.15, +0.40] |
| SkinCon unseen | q9 | CVC raw − DermLIP | +7.48 [+4.13, +10.93] | +52.92 [+46.57, +59.11] | +43.46 [+42.38, +44.50] | +23.48 [+22.33, +24.61] |
| SkinCon unseen | q9 | CVC centered − DermLIP | +7.27 [+3.95, +10.70] | +49.59 [+43.25, +55.82] | +42.13 [+41.03, +43.21] | +23.60 [+22.40, +24.77] |
| SkinCon unseen | q9 | V-PMI − Status only | +0.23 [-0.37, +0.90] | -4.94 [-7.74, -2.45] | -0.92 [-1.21, -0.63] | -2.96 [-3.32, -2.57] |
| SkinCon unseen | mg4 | CVC raw − V-PMI | +0.49 [-2.41, +3.15] | +4.45 [+1.37, +7.49] | +32.64 [+31.27, +33.98] | +21.96 [+20.64, +23.27] |
| SkinCon unseen | mg4 | CVC centered − V-PMI | +0.80 [-2.04, +3.41] | +3.33 [+0.13, +6.50] | +31.99 [+30.64, +33.32] | +21.92 [+20.60, +23.25] |
| SkinCon unseen | mg4 | CVC centered − CVC raw | +0.31 [-0.03, +0.67] | -1.13 [-1.59, -0.69] | -0.65 [-0.73, -0.57] | -0.04 [-0.25, +0.18] |
| SkinCon unseen | mg4 | CVC raw − DermLIP | +1.01 [-3.57, +5.43] | +51.07 [+44.77, +57.27] | +39.26 [+38.14, +40.37] | +26.81 [+25.61, +28.02] |
| SkinCon unseen | mg4 | CVC centered − DermLIP | +1.32 [-3.20, +5.74] | +49.94 [+43.74, +56.03] | +38.61 [+37.48, +39.73] | +26.77 [+25.54, +28.01] |
| SkinCon unseen | mg4 | V-PMI − Status only | -0.36 [-2.06, +1.14] | -11.94 [-13.90, -9.87] | -2.08 [-2.63, -1.52] | -5.12 [-5.77, -4.45] |
| IU-Xray | q9 | CVC raw − V-PMI | +0.71 [-0.11, +1.99] | +6.22 [+1.47, +12.53] | +3.14 [+1.87, +4.58] | -0.33 [-1.90, +1.35] |
| IU-Xray | q9 | CVC centered − V-PMI | -1.45 [-3.08, -0.18] | +4.80 [+0.27, +10.68] | +2.81 [+1.60, +4.17] | -0.99 [-2.36, +0.48] |
| IU-Xray | q9 | CVC centered − CVC raw | -2.16 [-3.79, -0.94] | -1.42 [-3.18, -0.17] | -0.32 [-0.60, -0.11] | -0.66 [-1.56, +0.17] |
| IU-Xray | q9 | V-PMI − Status only | -0.00 [-0.01, +0.00] | -0.01 [-0.03, +0.00] | -0.00 [-0.00, +0.00] | +0.08 [+0.00, +0.25] |
| IU-Xray | mg4 | CVC raw − V-PMI | +2.83 [+0.47, +6.79] | +6.93 [+0.95, +14.61] | +2.90 [+1.61, +4.41] | +1.15 [-0.16, +2.62] |
| IU-Xray | mg4 | CVC centered − V-PMI | +1.70 [-1.12, +5.68] | +5.59 [-0.11, +13.13] | +2.71 [+1.43, +4.22] | +1.24 [+0.08, +2.63] |
| IU-Xray | mg4 | CVC centered − CVC raw | -1.13 [-2.33, -0.27] | -1.34 [-3.86, +0.02] | -0.19 [-0.47, -0.01] | +0.08 [-0.42, +0.65] |
| IU-Xray | mg4 | V-PMI − Status only | -0.03 [-0.08, +0.00] | +1.07 [-0.01, +3.43] | +0.08 [-0.00, +0.25] | +0.08 [+0.00, +0.25] |

### Within-concept and paired-query checks

The first gap is absent AUC minus present AUC in percentage points. Macro AUC weights equally only concepts with both truth classes. Preference gives the percentage of questions where the truthful assertion scores higher than its paired contradiction, counting ties as half.

| Panel | Family | Verifier | AUC gap | Eligible concepts | Macro present | Macro absent | Preference |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | V-PMI | -0.29 [-0.74, +0.15] | 7 | 84.04 | 84.07 | 65.03 |
| Derm7pt | q9 | DermLIP | -28.63 [-33.20, -23.88] | 7 | 67.64 | 39.05 | 59.06 |
| Derm7pt | q9 | CVC raw | -0.48 [-0.71, -0.27] | 7 | 84.02 | 83.75 | 81.28 |
| Derm7pt | q9 | CVC centered | -0.01 [-0.03, -0.00] | 7 | 83.87 | 83.87 | 74.59 |
| Derm7pt | mg4 | V-PMI | +2.24 [+1.42, +3.13] | 7 | 79.13 | 79.10 | 49.76 |
| Derm7pt | mg4 | DermLIP | -28.63 [-33.20, -23.88] | 7 | 67.64 | 39.05 | 59.06 |
| Derm7pt | mg4 | CVC raw | -5.41 [-6.59, -4.28] | 7 | 79.33 | 73.89 | 78.82 |
| Derm7pt | mg4 | CVC centered | -2.51 [-3.40, -1.69] | 7 | 79.14 | 76.40 | 73.40 |
| SkinCon | q9 | V-PMI | +8.14 [+7.55, +8.73] | 48 | 87.84 | 90.11 | 61.45 |
| SkinCon | q9 | DermLIP | -23.27 [-25.53, -21.08] | 48 | 76.46 | 29.14 | 62.60 |
| SkinCon | q9 | CVC raw | -0.91 [-1.14, -0.68] | 48 | 89.93 | 88.05 | 91.64 |
| SkinCon | q9 | CVC centered | -3.19 [-3.54, -2.83] | 48 | 88.59 | 87.59 | 84.95 |
| SkinCon | mg4 | V-PMI | +3.16 [+2.18, +4.12] | 48 | 84.51 | 83.05 | 73.89 |
| SkinCon | mg4 | DermLIP | -23.27 [-25.53, -21.08] | 48 | 76.46 | 29.14 | 62.60 |
| SkinCon | mg4 | CVC raw | -1.02 [-1.34, -0.70] | 48 | 84.26 | 81.51 | 90.01 |
| SkinCon | mg4 | CVC centered | -3.48 [-3.94, -3.01] | 48 | 84.71 | 81.96 | 81.84 |
| SkinCon seen | q9 | V-PMI | +8.05 [+7.55, +8.55] | 38 | 87.70 | 91.02 | 64.60 |
| SkinCon seen | q9 | DermLIP | -20.44 [-22.75, -18.15] | 38 | 75.06 | 30.24 | 63.61 |
| SkinCon seen | q9 | CVC raw | -0.17 [-0.31, -0.01] | 38 | 90.12 | 90.54 | 91.02 |
| SkinCon seen | q9 | CVC centered | -1.43 [-1.57, -1.28] | 38 | 88.53 | 90.65 | 82.72 |
| SkinCon seen | mg4 | V-PMI | +4.30 [+3.24, +5.34] | 38 | 84.88 | 84.85 | 76.87 |
| SkinCon seen | mg4 | DermLIP | -20.44 [-22.75, -18.15] | 38 | 75.06 | 30.24 | 63.61 |
| SkinCon seen | mg4 | CVC raw | -0.13 [-0.38, +0.12] | 38 | 84.81 | 83.76 | 90.21 |
| SkinCon seen | mg4 | CVC centered | -1.72 [-2.05, -1.38] | 38 | 85.32 | 84.66 | 80.05 |
| SkinCon unseen | q9 | V-PMI | -3.58 [-6.82, -0.73] | 10 | 88.38 | 86.67 | 49.49 |
| SkinCon unseen | q9 | DermLIP | -57.21 [-64.33, -49.77] | 10 | 81.81 | 24.97 | 58.79 |
| SkinCon unseen | q9 | CVC raw | -11.78 [-15.20, -8.46] | 10 | 89.22 | 78.57 | 93.99 |
| SkinCon unseen | q9 | CVC centered | -14.89 [-18.50, -11.33] | 10 | 88.79 | 75.96 | 93.43 |
| SkinCon unseen | mg4 | V-PMI | -11.11 [-14.18, -7.92] | 10 | 83.08 | 76.20 | 62.58 |
| SkinCon unseen | mg4 | DermLIP | -57.21 [-64.33, -49.77] | 10 | 81.81 | 24.97 | 58.79 |
| SkinCon unseen | mg4 | CVC raw | -7.15 [-10.02, -4.24] | 10 | 82.19 | 72.95 | 89.24 |
| SkinCon unseen | mg4 | CVC centered | -8.59 [-11.54, -5.60] | 10 | 82.43 | 71.70 | 88.63 |
| IU-Xray | q9 | V-PMI | -4.98 [-10.74, -0.67] | 6 | 66.45 | 67.26 | 95.72 |
| IU-Xray | q9 | CVC raw | +0.52 [+0.03, +1.12] | 6 | 88.87 | 81.43 | 97.03 |
| IU-Xray | q9 | CVC centered | +1.26 [+0.58, +2.09] | 6 | 83.86 | 79.53 | 96.54 |
| IU-Xray | mg4 | V-PMI | -3.61 [-9.87, +1.04] | 6 | 84.68 | 85.41 | 96.13 |
| IU-Xray | mg4 | CVC raw | +0.49 [-0.45, +2.03] | 6 | 83.85 | 80.67 | 97.69 |
| IU-Xray | mg4 | CVC centered | +0.28 [+0.02, +0.63] | 6 | 72.99 | 80.48 | 97.69 |

### Zero-threshold counts

A positive decision here means accepting an assertion of either sign. A zero score rejects it. The last two columns give the percentage of truthful assertions rejected within each polarity. A raw external cosine has no reason to use zero as a decision threshold.

| Panel | Family | Verifier | TP | FN | FP | TN | True ties | False ties | True present ≤ 0 % | True absent ≤ 0 % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | V-PMI | 1794 | 971 | 932 | 1833 | 0 | 0 | 8.30 | 44.19 |
| Derm7pt | q9 | DermLIP | 2631 | 134 | 2560 | 205 | 0 | 0 | 0.57 | 6.29 |
| Derm7pt | q9 | CVC raw | 1872 | 893 | 248 | 2517 | 57 | 44 | 67.67 | 20.33 |
| Derm7pt | q9 | CVC centered | 2049 | 716 | 689 | 2076 | 27 | 27 | 26.18 | 25.80 |
| Derm7pt | mg4 | V-PMI | 1286 | 1479 | 1367 | 1398 | 0 | 0 | 2.58 | 70.72 |
| Derm7pt | mg4 | DermLIP | 2631 | 134 | 2560 | 205 | 0 | 0 | 0.57 | 6.29 |
| Derm7pt | mg4 | CVC raw | 1845 | 920 | 430 | 2335 | 91 | 58 | 62.95 | 23.23 |
| Derm7pt | mg4 | CVC centered | 1823 | 942 | 681 | 2084 | 44 | 19 | 33.91 | 34.12 |
| SkinCon | q9 | V-PMI | 19016 | 11992 | 12098 | 18910 | 0 | 0 | 1.35 | 41.26 |
| SkinCon | q9 | DermLIP | 13489 | 17519 | 11536 | 19472 | 0 | 0 | 43.72 | 57.38 |
| SkinCon | q9 | CVC raw | 25127 | 5881 | 1707 | 29301 | 713 | 182 | 18.89 | 18.97 |
| SkinCon | q9 | CVC centered | 23911 | 7097 | 4181 | 26827 | 602 | 196 | 21.44 | 22.99 |
| SkinCon | mg4 | V-PMI | 21662 | 9346 | 7466 | 23542 | 0 | 0 | 12.91 | 31.33 |
| SkinCon | mg4 | DermLIP | 13489 | 17519 | 11536 | 19472 | 0 | 0 | 43.72 | 57.38 |
| SkinCon | mg4 | CVC raw | 24976 | 6032 | 2007 | 29001 | 542 | 193 | 21.04 | 19.34 |
| SkinCon | mg4 | CVC centered | 22848 | 8160 | 4420 | 26588 | 452 | 235 | 26.52 | 26.30 |
| SkinCon seen | q9 | V-PMI | 15940 | 8608 | 8685 | 15863 | 0 | 0 | 1.31 | 37.79 |
| SkinCon seen | q9 | DermLIP | 10639 | 13909 | 9055 | 15493 | 0 | 0 | 46.21 | 57.50 |
| SkinCon seen | q9 | CVC raw | 21605 | 2943 | 1587 | 22961 | 163 | 130 | 13.37 | 11.88 |
| SkinCon seen | q9 | CVC centered | 20236 | 4312 | 3924 | 20624 | 59 | 151 | 17.40 | 17.58 |
| SkinCon seen | mg4 | V-PMI | 18732 | 5816 | 5532 | 19016 | 0 | 0 | 12.49 | 24.60 |
| SkinCon seen | mg4 | DermLIP | 10639 | 13909 | 9055 | 15493 | 0 | 0 | 46.21 | 57.50 |
| SkinCon seen | mg4 | CVC raw | 20955 | 3593 | 1819 | 22729 | 327 | 154 | 16.64 | 14.48 |
| SkinCon seen | mg4 | CVC centered | 18728 | 5820 | 4128 | 20420 | 241 | 207 | 23.68 | 23.71 |
| SkinCon unseen | q9 | V-PMI | 3076 | 3384 | 3413 | 3047 | 0 | 0 | 1.73 | 53.78 |
| SkinCon unseen | q9 | DermLIP | 2850 | 3610 | 2481 | 3979 | 0 | 0 | 17.34 | 56.94 |
| SkinCon unseen | q9 | CVC raw | 3522 | 2938 | 120 | 6340 | 550 | 52 | 77.46 | 44.60 |
| SkinCon unseen | q9 | CVC centered | 3675 | 2785 | 257 | 6203 | 543 | 45 | 64.16 | 42.53 |
| SkinCon unseen | mg4 | V-PMI | 2930 | 3530 | 1934 | 4526 | 0 | 0 | 17.34 | 55.67 |
| SkinCon unseen | mg4 | DermLIP | 2850 | 3610 | 2481 | 3979 | 0 | 0 | 17.34 | 56.94 |
| SkinCon unseen | mg4 | CVC raw | 4021 | 2439 | 188 | 6272 | 215 | 39 | 67.63 | 36.93 |
| SkinCon unseen | mg4 | CVC centered | 4120 | 2340 | 292 | 6168 | 211 | 28 | 56.65 | 35.66 |
| IU-Xray | q9 | V-PMI | 581 | 26 | 26 | 581 | 0 | 0 | 15.69 | 3.24 |
| IU-Xray | q9 | CVC raw | 564 | 43 | 13 | 594 | 3 | 1 | 70.59 | 1.26 |
| IU-Xray | q9 | CVC centered | 563 | 44 | 20 | 587 | 2 | 0 | 62.75 | 2.16 |
| IU-Xray | mg4 | V-PMI | 583 | 24 | 22 | 585 | 0 | 0 | 17.65 | 2.70 |
| IU-Xray | mg4 | CVC raw | 587 | 20 | 12 | 595 | 1 | 0 | 29.41 | 0.90 |
| IU-Xray | mg4 | CVC centered | 589 | 18 | 13 | 594 | 1 | 0 | 25.49 | 0.90 |

### Saturation of truthful statements

Probability columns give the mean sequence probability in percent. The ceiling is the mean negative log probability under the gray reference. The last two columns are conditional V-PMI means in nats above and below the fixed 0.90 blank-probability cutoff. A dash indicates an empty group. The status and body are teacher-forced in their actual context, including the original token boundaries.

| Panel | Family | Span | Truth | Tokens | Image % | Blank % | High blank / n | Ceiling | High mean | Low mean |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | V-PMI | present | 17.10 | 37.398 | 5.204 | 0/699 | +2.9934 | — | +1.6218 |
| Derm7pt | q9 | V-PMI | absent | 18.46 | 90.078 | 95.226 | 2066/2066 | +0.0490 | -0.0733 | — |
| Derm7pt | q9 | Status only | present | 1.00 | 37.399 | 5.205 | 0/699 | +2.9933 | — | +1.6217 |
| Derm7pt | q9 | Status only | absent | 2.00 | 90.078 | 95.226 | 2066/2066 | +0.0490 | -0.0733 | — |
| Derm7pt | q9 | Body only | present | 7.55 | 99.998 | 99.989 | 699/699 | +0.0001 | +0.0001 | — |
| Derm7pt | q9 | Body only | absent | 7.88 | 100.000 | 100.000 | 2066/2066 | +0.0000 | +0.0000 | — |
| Derm7pt | mg4 | V-PMI | present | 14.71 | 42.224 | 6.071 | 0/699 | +2.9204 | — | +1.7886 |
| Derm7pt | mg4 | V-PMI | absent | 17.00 | 83.995 | 94.907 | 1777/2066 | +0.0528 | -0.1448 | -0.2144 |
| Derm7pt | mg4 | Status only | present | 1.00 | 42.308 | 6.071 | 0/699 | +2.9204 | — | +1.7906 |
| Derm7pt | mg4 | Status only | absent | 2.00 | 84.075 | 94.908 | 1777/2066 | +0.0528 | -0.1437 | -0.2139 |
| Derm7pt | mg4 | Body only | present | 6.36 | 99.985 | 99.998 | 699/699 | +0.0000 | -0.0001 | — |
| Derm7pt | mg4 | Body only | absent | 7.35 | 100.000 | 100.000 | 2066/2066 | +0.0000 | -0.0000 | — |
| SkinCon | q9 | V-PMI | present | 13.16 | 77.101 | 5.643 | 0/2006 | +3.8487 | — | +3.3726 |
| SkinCon | q9 | V-PMI | absent | 14.97 | 91.794 | 94.524 | 26307/29002 | +0.0944 | -0.1172 | +0.6646 |
| SkinCon | q9 | Status only | present | 1.00 | 77.130 | 5.652 | 0/2006 | +3.8357 | — | +3.3626 |
| SkinCon | q9 | Status only | absent | 2.00 | 92.475 | 96.333 | 26940/29002 | +0.0537 | -0.1144 | +0.4367 |
| SkinCon | q9 | Body only | present | 5.63 | 99.998 | 99.961 | 2006/2006 | +0.0004 | +0.0004 | — |
| SkinCon | q9 | Body only | absent | 6.38 | 99.908 | 99.966 | 29002/29002 | +0.0003 | -0.0006 | — |
| SkinCon | mg4 | V-PMI | present | 12.82 | 79.249 | 47.044 | 422/2006 | +1.5099 | -0.0679 | +1.2728 |
| SkinCon | mg4 | V-PMI | absent | 14.57 | 86.982 | 87.801 | 21498/29002 | +0.2294 | -0.1165 | +0.0970 |
| SkinCon | mg4 | Status only | present | 1.00 | 80.199 | 47.050 | 422/2006 | +1.5084 | -0.0677 | +1.3128 |
| SkinCon | mg4 | Status only | absent | 2.00 | 90.705 | 88.088 | 22123/29002 | +0.2261 | -0.0559 | +0.3576 |
| SkinCon | mg4 | Body only | present | 5.46 | 100.000 | 100.000 | 2006/2006 | +0.0000 | -0.0000 | — |
| SkinCon | mg4 | Body only | absent | 6.14 | 99.994 | 100.000 | 29002/29002 | +0.0000 | -0.0001 | — |
| SkinCon seen | q9 | V-PMI | present | 13.17 | 80.911 | 6.126 | 0/1833 | +3.6734 | — | +3.3072 |
| SkinCon seen | q9 | V-PMI | absent | 15.04 | 91.907 | 95.494 | 20653/22715 | +0.0668 | -0.1292 | +0.4367 |
| SkinCon seen | q9 | Status only | present | 1.00 | 80.911 | 6.126 | 0/1833 | +3.6734 | — | +3.3071 |
| SkinCon seen | q9 | Status only | absent | 2.00 | 91.908 | 95.496 | 20653/22715 | +0.0667 | -0.1292 | +0.4367 |
| SkinCon seen | q9 | Body only | present | 5.64 | 100.000 | 99.999 | 1833/1833 | +0.0000 | +0.0000 | — |
| SkinCon seen | q9 | Body only | absent | 6.43 | 99.999 | 99.999 | 22715/22715 | +0.0000 | +0.0000 | — |
| SkinCon seen | mg4 | V-PMI | present | 12.80 | 83.939 | 50.968 | 422/1833 | +1.3501 | -0.0679 | +1.2811 |
| SkinCon seen | mg4 | V-PMI | absent | 14.64 | 90.287 | 86.111 | 17079/22715 | +0.2749 | -0.0505 | +0.4362 |
| SkinCon seen | mg4 | Status only | present | 1.00 | 83.952 | 50.968 | 422/1833 | +1.3501 | -0.0677 | +1.2813 |
| SkinCon seen | mg4 | Status only | absent | 2.00 | 90.316 | 86.111 | 17079/22715 | +0.2749 | -0.0504 | +0.4375 |
| SkinCon seen | mg4 | Body only | present | 5.46 | 100.000 | 100.000 | 1833/1833 | +0.0000 | -0.0000 | — |
| SkinCon seen | mg4 | Body only | absent | 6.24 | 100.000 | 100.000 | 22715/22715 | +0.0000 | -0.0000 | — |
| SkinCon unseen | q9 | V-PMI | present | 13.01 | 36.733 | 0.528 | 0/173 | +5.7060 | — | +4.0659 |
| SkinCon unseen | q9 | V-PMI | absent | 14.70 | 91.387 | 91.016 | 5654/6287 | +0.1940 | -0.0732 | +1.4069 |
| SkinCon unseen | q9 | Status only | present | 1.00 | 37.066 | 0.629 | 0/173 | +5.5555 | — | +3.9506 |
| SkinCon unseen | q9 | Status only | absent | 2.00 | 94.521 | 99.358 | 6287/6287 | +0.0065 | -0.0655 | — |
| SkinCon unseen | q9 | Body only | present | 5.50 | 99.975 | 99.562 | 173/173 | +0.0045 | +0.0043 | — |
| SkinCon unseen | q9 | Body only | absent | 6.20 | 99.578 | 99.847 | 6287/6287 | +0.0015 | -0.0028 | — |
| SkinCon unseen | mg4 | V-PMI | present | 13.01 | 29.547 | 5.462 | 0/173 | +3.2029 | — | +1.2048 |
| SkinCon unseen | mg4 | V-PMI | absent | 14.30 | 75.040 | 93.905 | 4419/6287 | +0.0647 | -0.3713 | -0.9263 |
| SkinCon unseen | mg4 | Status only | present | 1.00 | 40.439 | 5.532 | 0/173 | +3.1849 | — | +1.5689 |
| SkinCon unseen | mg4 | Status only | absent | 2.00 | 92.114 | 95.231 | 5044/6287 | +0.0499 | -0.0743 | -0.0045 |
| SkinCon unseen | mg4 | Body only | present | 5.50 | 99.999 | 100.000 | 173/173 | +0.0000 | -0.0000 | — |
| SkinCon unseen | mg4 | Body only | absent | 5.80 | 99.972 | 99.999 | 6287/6287 | +0.0000 | -0.0003 | — |
| IU-Xray | q9 | V-PMI | present | 15.45 | 72.422 | 15.619 | 0/51 | +2.2121 | — | +1.2283 |
| IU-Xray | q9 | V-PMI | absent | 18.75 | 99.005 | 96.649 | 543/556 | +0.0346 | +0.0217 | -0.1373 |
| IU-Xray | q9 | Status only | present | 1.00 | 72.423 | 15.619 | 0/51 | +2.2121 | — | +1.2283 |
| IU-Xray | q9 | Status only | absent | 2.00 | 99.006 | 96.650 | 543/556 | +0.0345 | +0.0217 | -0.1373 |
| IU-Xray | q9 | Body only | present | 6.73 | 99.999 | 99.999 | 51/51 | +0.0000 | +0.0000 | — |
| IU-Xray | q9 | Body only | absent | 7.78 | 100.000 | 99.999 | 556/556 | +0.0000 | +0.0000 | — |
| IU-Xray | mg4 | V-PMI | present | 13.33 | 74.951 | 44.869 | 0/51 | +1.6057 | — | +0.7215 |
| IU-Xray | mg4 | V-PMI | absent | 15.44 | 99.036 | 97.787 | 540/556 | +0.0266 | +0.0063 | +0.2833 |
| IU-Xray | mg4 | Status only | present | 1.00 | 74.959 | 44.869 | 0/51 | +1.6057 | — | +0.7233 |
| IU-Xray | mg4 | Status only | absent | 2.00 | 99.044 | 97.788 | 540/556 | +0.0266 | +0.0063 | +0.2841 |
| IU-Xray | mg4 | Body only | present | 5.67 | 100.000 | 100.000 | 51/51 | +0.0000 | -0.0000 | — |
| IU-Xray | mg4 | Body only | absent | 6.49 | 100.000 | 100.000 | 556/556 | +0.0000 | +0.0000 | — |

### Span and cosine sensitivity

Full V-PMI remains the registered observation measure. The DermLIP difference subtracts the opposite text's cosine. That contrast forces equal AUCs across polarities by algebra. The primary external score uses each cosine directly.

| Panel | Family | Term | Present AUC | Absent AUC | Signed AUC | BAcc | True present | True absent |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | Status only | 84.98 | 84.71 | 69.43 | 65.68 | +1.6217 | -0.0733 |
| Derm7pt | q9 | Body only | 52.18 | 59.51 | 38.77 | 46.35 | +0.0001 | +0.0000 |
| Derm7pt | q9 | Cosine difference | 72.25 | 72.25 | 62.98 | 59.06 | +0.0367 | +0.0027 |
| Derm7pt | mg4 | Status only | 79.69 | 81.93 | 52.76 | 48.73 | +1.7906 | -0.1535 |
| Derm7pt | mg4 | Body only | 53.10 | 56.69 | 64.49 | 53.85 | -0.0001 | -0.0000 |
| Derm7pt | mg4 | Cosine difference | 72.25 | 72.25 | 62.98 | 59.06 | +0.0367 | +0.0027 |
| SkinCon | q9 | Status only | 87.27 | 95.65 | 62.67 | 61.88 | +3.3626 | -0.0752 |
| SkinCon | q9 | Body only | 37.09 | 75.72 | 23.24 | 28.69 | +0.0004 | -0.0006 |
| SkinCon | q9 | Cosine difference | 59.51 | 59.51 | 66.86 | 62.60 | +0.0023 | +0.0199 |
| SkinCon | mg4 | Status only | 81.76 | 87.36 | 74.68 | 73.96 | +1.0224 | +0.0422 |
| SkinCon | mg4 | Body only | 58.54 | 56.51 | 54.27 | 53.15 | -0.0000 | -0.0001 |
| SkinCon | mg4 | Cosine difference | 59.51 | 59.51 | 66.86 | 62.60 | +0.0023 | +0.0199 |
| SkinCon seen | q9 | Status only | 88.11 | 96.16 | 65.77 | 64.91 | +3.3071 | -0.0779 |
| SkinCon seen | q9 | Body only | 37.20 | 79.21 | 26.37 | 31.29 | +0.0000 | +0.0000 |
| SkinCon seen | q9 | Cosine difference | 59.29 | 59.29 | 68.14 | 63.61 | +0.0003 | +0.0213 |
| SkinCon seen | mg4 | Status only | 83.46 | 87.76 | 77.67 | 76.89 | +0.9708 | +0.0706 |
| SkinCon seen | mg4 | Body only | 59.13 | 59.65 | 57.79 | 54.16 | -0.0000 | -0.0000 |
| SkinCon seen | mg4 | Cosine difference | 59.29 | 59.29 | 68.14 | 63.61 | +0.0003 | +0.0213 |
| SkinCon unseen | q9 | Status only | 86.80 | 88.39 | 50.37 | 50.35 | +3.9506 | -0.0655 |
| SkinCon unseen | q9 | Body only | 50.55 | 57.25 | 12.80 | 18.82 | +0.0043 | -0.0028 |
| SkinCon unseen | q9 | Cosine difference | 66.44 | 66.44 | 62.27 | 58.79 | +0.0233 | +0.0150 |
| SkinCon unseen | mg4 | Status only | 82.42 | 82.89 | 62.38 | 62.83 | +1.5689 | -0.0605 |
| SkinCon unseen | mg4 | Body only | 48.61 | 53.57 | 40.52 | 49.32 | -0.0000 | -0.0003 |
| SkinCon unseen | mg4 | Cosine difference | 66.44 | 66.44 | 62.27 | 58.79 | +0.0233 | +0.0150 |
| IU-Xray | q9 | Status only | 95.34 | 90.36 | 96.08 | 95.63 | +1.2283 | +0.0180 |
| IU-Xray | q9 | Body only | 54.57 | 80.21 | 74.52 | 71.83 | +0.0000 | +0.0000 |
| IU-Xray | mg4 | Status only | 94.46 | 89.75 | 96.47 | 96.13 | +0.7233 | +0.0143 |
| IU-Xray | mg4 | Body only | 47.17 | 62.47 | 50.26 | 31.14 | -0.0000 | +0.0000 |

### Scoring formula components

These are pre-existing terms of the two frozen minima, reported to distinguish SFT evidence from sensitivity to the latent intervention. Every assembled score was independently reconstructed and checked. This decomposition uses no additional fitting or policy runs.

| Panel | Family | Term | Present AUC | Absent AUC | Signed AUC | BAcc | True present | True absent |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | Raw support | 85.18 | 84.70 | 89.73 | 79.37 | -0.6475 | +2.3940 |
| Derm7pt | q9 | Centered support | 83.28 | 83.28 | 84.47 | 74.59 | +0.8638 | +1.6079 |
| Derm7pt | q9 | Edit term | 74.59 | 70.56 | 65.26 | 50.20 | +7.4709 | +6.3422 |
| Derm7pt | mg4 | Raw support | 81.55 | 81.48 | 87.67 | 78.95 | -0.5374 | +1.8558 |
| Derm7pt | mg4 | Centered support | 79.99 | 79.99 | 81.67 | 73.83 | +0.6529 | +1.0443 |
| Derm7pt | mg4 | Edit term | 52.97 | 53.99 | 36.66 | 46.58 | +10.8199 | +3.9247 |
| SkinCon | q9 | Raw support | 96.33 | 96.26 | 97.95 | 91.30 | +1.5755 | +4.2587 |
| SkinCon | q9 | Centered support | 90.30 | 90.30 | 92.63 | 84.98 | +1.3537 | +2.7816 |
| SkinCon | q9 | Edit term | 83.61 | 56.29 | 67.22 | 53.61 | +5.5032 | +3.7700 |
| SkinCon | mg4 | Raw support | 94.98 | 94.88 | 96.56 | 90.67 | +2.2196 | +3.5537 |
| SkinCon | mg4 | Centered support | 87.16 | 87.16 | 89.52 | 81.63 | +1.6116 | +2.1204 |
| SkinCon | mg4 | Edit term | 76.06 | 63.22 | 70.00 | 61.19 | +5.9048 | +5.0394 |
| SkinCon seen | q9 | Raw support | 96.85 | 96.77 | 97.79 | 90.78 | +1.7985 | +4.3818 |
| SkinCon seen | q9 | Centered support | 89.79 | 89.79 | 90.42 | 82.59 | +1.5053 | +2.3566 |
| SkinCon seen | q9 | Edit term | 86.44 | 67.57 | 74.32 | 54.62 | +5.9886 | +4.7526 |
| SkinCon seen | mg4 | Raw support | 95.86 | 95.68 | 96.49 | 90.13 | +2.5043 | +3.7544 |
| SkinCon seen | mg4 | Centered support | 86.88 | 86.88 | 86.58 | 78.67 | +1.7900 | +1.8249 |
| SkinCon seen | mg4 | Edit term | 75.43 | 67.87 | 73.23 | 60.92 | +6.3918 | +6.1355 |
| SkinCon unseen | q9 | Raw support | 89.16 | 89.02 | 98.71 | 93.30 | -0.7868 | +3.8141 |
| SkinCon unseen | q9 | Centered support | 89.12 | 89.12 | 98.73 | 94.06 | -0.2518 | +4.3174 |
| SkinCon unseen | q9 | Edit term | 55.05 | 58.96 | 49.42 | 49.76 | +0.3609 | +0.2200 |
| SkinCon unseen | mg4 | Raw support | 82.22 | 83.04 | 97.57 | 92.73 | -0.7970 | +2.8284 |
| SkinCon unseen | mg4 | Centered support | 82.66 | 82.66 | 97.66 | 92.89 | -0.2789 | +3.1881 |
| SkinCon unseen | mg4 | Edit term | 67.76 | 69.92 | 64.61 | 62.22 | +0.7442 | +1.0794 |
| IU-Xray | q9 | Raw support | 96.59 | 96.72 | 99.33 | 97.20 | +1.4191 | +5.4784 |
| IU-Xray | q9 | Centered support | 95.27 | 95.27 | 99.05 | 96.54 | +2.6866 | +5.4603 |
| IU-Xray | q9 | Edit term | 42.44 | 97.16 | 94.12 | 55.52 | +1.4191 | +9.5990 |
| IU-Xray | mg4 | Raw support | 97.35 | 97.73 | 99.48 | 97.61 | +1.5735 | +5.3026 |
| IU-Xray | mg4 | Centered support | 96.42 | 96.42 | 99.31 | 97.69 | +3.1648 | +6.6852 |
| IU-Xray | mg4 | Edit term | 82.15 | 94.04 | 97.66 | 74.63 | +5.0172 | +17.6140 |

### Change from applying the edit constraint

Paired percentage points compare the final minimum with its support term alone. Differences describe the score transformation on fixed assertions. They cannot identify an effect on a newly trained policy.

| Panel | Family | Contrast | Present AUC | Absent AUC | Signed AUC | BAcc |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | q9 | CVC raw − Raw support | +0.00 [+0.00, +0.00] | -0.01 [-0.04, +0.02] | -0.00 [-0.01, +0.00] | +0.00 [+0.00, +0.00] |
| Derm7pt | q9 | CVC centered − Centered support | +0.00 [+0.00, +0.00] | -0.01 [-0.03, -0.00] | -0.01 [-0.02, -0.00] | +0.00 [+0.00, +0.00] |
| Derm7pt | mg4 | CVC raw − Raw support | -0.00 [-0.01, +0.00] | -5.34 [-6.48, -4.25] | -1.70 [-1.96, -1.42] | -3.36 [-3.92, -2.80] |
| Derm7pt | mg4 | CVC centered − Centered support | -0.06 [-0.16, +0.03] | -2.57 [-3.44, -1.77] | -2.30 [-2.60, -2.00] | -3.18 [-3.73, -2.66] |
| SkinCon | q9 | CVC raw − Raw support | -0.03 [-0.06, -0.00] | -0.87 [-1.08, -0.66] | -0.87 [-0.91, -0.84] | -3.54 [-3.67, -3.40] |
| SkinCon | q9 | CVC centered − Centered support | +0.92 [+0.80, +1.05] | -2.26 [-2.58, -1.94] | -1.42 [-1.50, -1.34] | -3.16 [-3.32, -3.01] |
| SkinCon | mg4 | CVC raw − Raw support | -0.47 [-0.66, -0.31] | -1.39 [-1.68, -1.11] | -1.63 [-1.73, -1.54] | -3.63 [-3.85, -3.42] |
| SkinCon | mg4 | CVC centered − Centered support | +0.91 [+0.66, +1.15] | -2.57 [-2.95, -2.17] | -1.40 [-1.57, -1.23] | -1.91 [-2.15, -1.67] |
| SkinCon seen | q9 | CVC raw − Raw support | -0.01 [-0.03, +0.00] | -0.10 [-0.23, +0.04] | -0.10 [-0.11, -0.08] | -0.00 [-0.01, +0.01] |
| SkinCon seen | q9 | CVC centered − Centered support | +1.33 [+1.19, +1.46] | -0.10 [-0.14, -0.06] | +0.77 [+0.69, +0.85] | +0.64 [+0.56, +0.71] |
| SkinCon seen | mg4 | CVC raw − Raw support | -0.55 [-0.66, -0.44] | -0.50 [-0.74, -0.26] | -0.85 [-0.91, -0.79] | -1.15 [-1.29, -1.02] |
| SkinCon seen | mg4 | CVC centered − Centered support | +1.16 [+0.92, +1.39] | -0.56 [-0.79, -0.32] | +1.05 [+0.91, +1.20] | +1.07 [+0.89, +1.25] |
| SkinCon unseen | q9 | CVC raw − Raw support | -0.13 [-0.38, +0.07] | -11.77 [-15.02, -8.61] | -1.58 [-1.80, -1.38] | -16.97 [-17.62, -16.32] |
| SkinCon unseen | q9 | CVC centered − Centered support | -0.30 [-0.71, +0.04] | -15.19 [-18.68, -11.73] | -2.93 [-3.25, -2.62] | -17.60 [-18.26, -16.93] |
| SkinCon unseen | mg4 | CVC raw − Raw support | +0.34 [-1.68, +1.98] | -7.64 [-10.18, -5.13] | -4.64 [-5.12, -4.17] | -13.07 [-13.80, -12.32] |
| SkinCon unseen | mg4 | CVC centered − Centered support | +0.20 [-1.94, +1.96] | -8.39 [-11.09, -5.71] | -5.38 [-5.91, -4.86] | -13.26 [-14.03, -12.47] |
| IU-Xray | q9 | CVC raw − Raw support | -0.54 [-1.02, -0.18] | -0.15 [-0.34, -0.03] | -0.11 [-0.19, -0.05] | -1.81 [-2.68, -1.02] |
| IU-Xray | q9 | CVC centered − Centered support | -1.39 [-2.19, -0.72] | -0.12 [-0.28, -0.03] | -0.16 [-0.27, -0.07] | -1.81 [-2.68, -1.02] |
| IU-Xray | mg4 | CVC raw − Raw support | -0.09 [-0.26, +0.01] | +0.02 [-0.07, +0.16] | -0.03 [-0.07, -0.01] | -0.25 [-0.64, +0.08] |
| IU-Xray | mg4 | CVC centered − Centered support | -0.28 [-0.61, -0.04] | +0.00 [-0.10, +0.12] | -0.05 [-0.09, -0.01] | -0.25 [-0.64, +0.08] |

### Sensitivity to previously flagged images

All official panels above remain primary. These six panels reuse the sealed scores and the masks from the previous input reviews. The three Derm7pt masks retain 386, 342 and 393 cases under the frozen-training, conservative and single-view rules. SkinCon excludes all 48 questions on each of 44 flagged images, keeping 602 images. Flags reflect earlier source comparisons and need not imply exposure after training data filtering. The last column gives the CVC change in absent AUC relative to full V-PMI in percentage points, with exactly paired resampling. All rankings and balanced accuracy are in percent.

| Panel | N | Groups | Family | Verifier | Present AUC | Absent AUC | Signed AUC | BAcc | True present | True absent | Absent AUC change |
| --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt frozen train | 2702 | 386 | q9 | V-PMI | 84.89 | 84.59 [82.68, 86.46] | 69.41 | 65.56 | +1.6169 | -0.0738 | — |
| Derm7pt frozen train | 2702 | 386 | q9 | DermLIP | 68.05 | 39.31 [36.81, 41.82] | 52.13 | 51.30 | +0.2679 | +0.1898 | — |
| Derm7pt frozen train | 2702 | 386 | q9 | CVC raw | 85.07 | 84.59 [82.70, 86.43] | 89.62 | 79.26 | -0.6532 | +2.3725 | -0.00 [-0.40, +0.45] |
| Derm7pt frozen train | 2702 | 386 | q9 | CVC centered | 83.18 | 83.17 [81.19, 85.10] | 84.36 | 74.50 | +0.8580 | +1.5983 | -1.42 [-2.23, -0.61] |
| Derm7pt frozen train | 2702 | 386 | mg4 | V-PMI | 79.49 | 81.71 [79.56, 83.75] | 52.70 | 48.52 | +1.7825 | -0.1555 | — |
| Derm7pt frozen train | 2702 | 386 | mg4 | DermLIP | 68.05 | 39.31 [36.81, 41.82] | 52.13 | 51.30 | +0.2679 | +0.1898 | — |
| Derm7pt frozen train | 2702 | 386 | mg4 | CVC raw | 81.27 | 75.91 [73.62, 78.17] | 85.76 | 75.43 | -0.5516 | +1.3075 | -5.79 [-7.11, -4.56] |
| Derm7pt frozen train | 2702 | 386 | mg4 | CVC centered | 79.68 | 77.15 [74.77, 79.47] | 79.12 | 70.45 | +0.6084 | +0.7019 | -4.56 [-5.67, -3.44] |
| Derm7pt conservative | 2394 | 342 | q9 | V-PMI | 84.59 | 84.37 [82.17, 86.39] | 69.07 | 65.27 | +1.6136 | -0.0755 | — |
| Derm7pt conservative | 2394 | 342 | q9 | DermLIP | 68.08 | 39.15 [36.50, 41.87] | 52.26 | 51.32 | +0.2660 | +0.1896 | — |
| Derm7pt conservative | 2394 | 342 | q9 | CVC raw | 84.83 | 84.33 [82.19, 86.33] | 89.37 | 79.01 | -0.6527 | +2.3179 | -0.04 [-0.47, +0.43] |
| Derm7pt conservative | 2394 | 342 | q9 | CVC centered | 82.70 | 82.70 [80.48, 84.80] | 83.80 | 73.77 | +0.8586 | +1.5399 | -1.67 [-2.53, -0.79] |
| Derm7pt conservative | 2394 | 342 | mg4 | V-PMI | 78.62 | 81.13 [78.81, 83.39] | 51.93 | 47.70 | +1.7723 | -0.1603 | — |
| Derm7pt conservative | 2394 | 342 | mg4 | DermLIP | 68.08 | 39.15 [36.50, 41.87] | 52.26 | 51.32 | +0.2660 | +0.1896 | — |
| Derm7pt conservative | 2394 | 342 | mg4 | CVC raw | 80.82 | 75.59 [73.03, 78.08] | 85.40 | 75.27 | -0.5519 | +1.2758 | -5.54 [-6.92, -4.17] |
| Derm7pt conservative | 2394 | 342 | mg4 | CVC centered | 79.05 | 76.81 [74.17, 79.29] | 78.38 | 69.95 | +0.6105 | +0.6664 | -4.32 [-5.52, -3.16] |
| Derm7pt single view | 2751 | 393 | q9 | V-PMI | 84.99 | 84.71 [82.76, 86.59] | 69.45 | 65.63 | +1.6232 | -0.0736 | — |
| Derm7pt single view | 2751 | 393 | q9 | DermLIP | 67.94 | 39.44 [36.98, 41.94] | 52.13 | 51.31 | +0.2680 | +0.1904 | — |
| Derm7pt single view | 2751 | 393 | q9 | CVC raw | 85.17 | 84.68 [82.77, 86.54] | 89.71 | 79.35 | -0.6460 | +2.3790 | -0.03 [-0.43, +0.42] |
| Derm7pt single view | 2751 | 393 | q9 | CVC centered | 83.30 | 83.29 [81.31, 85.27] | 84.49 | 74.63 | +0.8647 | +1.6045 | -1.42 [-2.19, -0.64] |
| Derm7pt single view | 2751 | 393 | mg4 | V-PMI | 79.78 | 81.96 [79.87, 84.01] | 52.87 | 48.64 | +1.7891 | -0.1539 | — |
| Derm7pt single view | 2751 | 393 | mg4 | DermLIP | 67.94 | 39.44 [36.98, 41.94] | 52.13 | 51.31 | +0.2680 | +0.1904 | — |
| Derm7pt single view | 2751 | 393 | mg4 | CVC raw | 81.57 | 76.16 [73.90, 78.43] | 85.99 | 75.59 | -0.5397 | +1.3147 | -5.80 [-7.11, -4.55] |
| Derm7pt single view | 2751 | 393 | mg4 | CVC centered | 79.98 | 77.45 [75.13, 79.78] | 79.44 | 70.67 | +0.6198 | +0.7096 | -4.52 [-5.62, -3.41] |
| SkinCon restricted | 28896 | 600 | q9 | V-PMI | 87.12 | 95.17 [94.48, 95.82] | 62.57 | 61.32 | +3.3559 | -0.0434 | — |
| SkinCon restricted | 28896 | 600 | q9 | DermLIP | 64.01 | 40.85 [39.60, 42.07] | 54.45 | 53.12 | +0.0261 | -0.0171 | — |
| SkinCon restricted | 28896 | 600 | q9 | CVC raw | 96.36 | 95.47 [94.96, 95.96] | 97.12 | 87.87 | +1.5543 | +2.6319 | +0.30 [-0.14, +0.77] |
| SkinCon restricted | 28896 | 600 | q9 | CVC centered | 91.21 | 87.99 [87.15, 88.83] | 91.28 | 81.91 | +1.2586 | +1.7586 | -7.17 [-8.03, -6.31] |
| SkinCon restricted | 28896 | 600 | mg4 | V-PMI | 82.58 | 85.78 [84.54, 87.00] | 74.52 | 73.03 | +0.9693 | -0.0608 | — |
| SkinCon restricted | 28896 | 600 | mg4 | DermLIP | 64.01 | 40.85 [39.60, 42.07] | 54.45 | 53.12 | +0.0261 | -0.0171 | — |
| SkinCon restricted | 28896 | 600 | mg4 | CVC raw | 94.60 | 93.55 [92.91, 94.19] | 94.93 | 87.11 | +1.7998 | +2.1832 | +7.78 [+6.73, +8.86] |
| SkinCon restricted | 28896 | 600 | mg4 | CVC centered | 88.17 | 84.65 [83.54, 85.75] | 88.15 | 79.73 | +1.3061 | +1.2875 | -1.12 [-2.08, -0.18] |
| SkinCon restricted seen | 22876 | 600 | q9 | V-PMI | 88.12 | 96.13 [95.57, 96.66] | 65.85 | 64.89 | +3.2876 | -0.0769 | — |
| SkinCon restricted seen | 22876 | 600 | q9 | DermLIP | 62.61 | 42.42 [41.13, 43.68] | 54.66 | 53.21 | +0.0166 | -0.0174 | — |
| SkinCon restricted seen | 22876 | 600 | q9 | CVC raw | 96.86 | 96.69 [96.29, 97.06] | 97.72 | 90.84 | +1.7919 | +3.3199 | +0.55 [+0.18, +0.97] |
| SkinCon restricted seen | 22876 | 600 | q9 | CVC centered | 91.05 | 89.63 [88.88, 90.35] | 91.24 | 83.28 | +1.4384 | +2.1941 | -6.51 [-7.26, -5.75] |
| SkinCon restricted seen | 22876 | 600 | mg4 | V-PMI | 83.44 | 87.76 [86.45, 89.04] | 77.71 | 76.94 | +0.9485 | +0.0687 | — |
| SkinCon restricted seen | 22876 | 600 | mg4 | DermLIP | 62.61 | 42.42 [41.13, 43.68] | 54.66 | 53.21 | +0.0166 | -0.0174 | — |
| SkinCon restricted seen | 22876 | 600 | mg4 | CVC raw | 95.36 | 95.23 [94.68, 95.76] | 95.63 | 89.00 | +2.0794 | +2.6648 | +7.47 [+6.34, +8.64] |
| SkinCon restricted seen | 22876 | 600 | mg4 | CVC centered | 88.10 | 86.38 [85.29, 87.44] | 87.64 | 79.68 | +1.5159 | +1.4962 | -1.38 [-2.35, -0.39] |
| SkinCon restricted unseen | 6020 | 600 | q9 | V-PMI | 87.42 | 83.09 [78.76, 87.10] | 49.91 | 47.75 | +4.0951 | +0.0773 | — |
| SkinCon restricted unseen | 6020 | 600 | q9 | DermLIP | 82.25 | 23.15 [19.04, 27.39] | 53.69 | 52.79 | +0.1287 | -0.0159 | — |
| SkinCon restricted unseen | 6020 | 600 | q9 | CVC raw | 89.25 | 78.42 [73.98, 82.66] | 97.26 | 76.55 | -1.0180 | +0.1460 | -4.68 [-7.96, -1.46] |
| SkinCon restricted unseen | 6020 | 600 | q9 | CVC centered | 89.04 | 75.03 [70.65, 79.36] | 95.99 | 76.73 | -0.6875 | +0.1853 | -8.07 [-11.70, -4.35] |
| SkinCon restricted unseen | 6020 | 600 | mg4 | V-PMI | 82.21 | 71.55 [67.72, 75.14] | 60.84 | 58.16 | +1.1948 | -0.5288 | — |
| SkinCon restricted unseen | 6020 | 600 | mg4 | DermLIP | 82.25 | 23.15 [19.04, 27.39] | 53.69 | 52.79 | +0.1287 | -0.0159 | — |
| SkinCon restricted unseen | 6020 | 600 | mg4 | CVC raw | 82.87 | 75.13 [70.96, 79.09] | 93.02 | 79.95 | -1.2284 | +0.4432 | +3.58 [+0.30, +6.90] |
| SkinCon restricted unseen | 6020 | 600 | mg4 | CVC centered | 83.07 | 74.04 [69.98, 77.93] | 92.37 | 79.94 | -0.9655 | +0.5335 | +2.49 [-0.85, +5.93] |

The Derm7pt review SHA-256 is 46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189. The SkinCon review SHA-256 is b4f0d1ca77e7be97cee798fd23b613f3d4b9dd83873f61e29a99a0c5b49fdcca.

### Independent arithmetic check

The second reader rebuilt each margin directly from the sealed log probabilities and the original training offsets. It interleaved the two assertions in sample ID order and used scikit-learn to verify 304 point estimates across 38 model, panel and method combinations. For the three comparisons between raw CVC, centered CVC and V-PMI, an independent cumulative rank calculation reproduced all 30 absent AUC intervals from the same 10,000 cluster draws. Maximum absolute difference across the point estimates and interval limits was 4.44e-16 in the original units. This checks arithmetic on the same observations. It provides no additional independent data.


### Reproduction files

| Local file | SHA-256 |
| --- | ---: |
| outputs/prop1/sealed.json | cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836 |
| outputs/prop1/summary.json | 56729f3aa588c6d906f7c97a78e3c46d3f036a4df5bff78605ec0f17c685786c |
| outputs/paper/fig3_prop1_verifier_auc.pdf | cb464f64322eb2e301e45a83faa5a1abf5aed43045e8d2258d4fb8b7a6b1eeff |
| scripts/verify_story_aucs.py | 5cf159b5c186030c727f0ca9a0d3ec6ed8b6432f8baa0d4e78f79fb1abd1c222 |
| scripts/score_prop1.py | f17a4ef1f3491d0c1bfc0b8d55b354464789df06d9448273760cdad51edf5e38 |
| scripts/prop1_metrics.py | 8b8afebd862a00b40db9cbbee8a6150715d99f63622d117f17ac75cfc9624e79 |
| scripts/prop1_cohorts.py | 2fdf66ff0475597118b86153709ac8da155504ad4b533cb6817efab32d073ddb |
| scripts/plot_prop1.py | ce7a2a4affdd85b66ebfe0066ca15504d184fe54b297b3db80577aca7f502aa3 |
