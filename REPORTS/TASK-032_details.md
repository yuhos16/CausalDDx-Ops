# TASK-032 evidence and methods

## Part 1 · IU-Xray

Each of the 338 held-out studies contributes its explicit labels only. There are 556 absent and 51 present findings. Each policy receives both interventions in both directions on all 607 prompts before the label join. The primary analysis pairs injection with absence and erasure with presence. The control is a different concept matched for direct versus projected support and fixed by seed and question. All original structured first answers come from the frozen clinical archives. No paid calls or repeat completions.

Visual ΔP uses the probability of the complete gold word after a fixed open answer tag on a direct query. The sign is placebo minus cited. The conditional two-choice normalization is secondary. Each edited generation starts from the structured prompt, with greedy decoding capped at 512 tokens. Only a change between two valid verdicts counts as a flip. Invalid answers are errors for accuracy and contribute zero flips. Original-correct analyses require a valid correct intact answer. Each pairwise comparison there uses the intersection.

Percentages and percentage points are finding-weighted. Intervals use the same 10,000 whole-study resamples at seed 2027. Undefined replicates are excluded and counted. A single contributing study has no interval. The [complete estimates](../METRICS/TASK-032_iu.csv) include strata, both denominators, support categories, invalid rates and matched policy contrasts. No multiplicity adjustment.

The MedGemma edited decoder uses prompt embeddings in language-only mode as in TASK-030. Its attention handling can differ from the native multimodal intact archive. Both edited arms use the same pathway. Qwen uses two image embedding blocks and the original grid sizes. Interpret selective effects as within-pathway contrasts. A generated flip alone does not establish clinical improvement.

Local prediction seal `4126fa89a71a215e267fb60eef7e1c363fab42312bd965ecf1a40a81fd55b3ef`. Summary SHA-256 `0aae39db76fee114e9387a1989bfd57a35a2bb2c5bc57e88d612c6d3f73bae45`. Independent scalar replay checked 2,880 estimates and all 26,708 continuations.

### Overall

| Backbone | Method | λproc | λcf | n | ΔP (pp) | Cited (%) | Placebo (%) | Selective (pp) | Adapter SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| MedGemma-4B | CausalDDx-CFBind-only | 0.0 | 0.025 | 607 | +86.99 [+84.34, +89.55] | 85.83 | 1.48 | +84.35 [+81.15, +87.42] | `caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4` |
| MedGemma-4B | CausalDDx | 0.125 | 0.025 | 607 | +88.23 [+85.58, +90.73] | 87.31 | 1.32 | +86.00 [+83.12, +88.80] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 607 | +78.89 [+75.63, +82.03] | 65.40 | 1.32 | +64.09 [+59.69, +68.40] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.125 | 0.0 | 607 | +71.02 [+67.19, +74.66] | 51.73 | 0.99 | +50.74 [+46.50, +55.03] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.25 | 0.0 | 607 | +68.23 [+64.19, +72.17] | 47.45 | 0.99 | +46.46 [+42.07, +50.79] | `0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50` |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 607 | +72.47 [+69.17, +75.64] | 50.25 | 2.14 | +48.11 [+44.37, +51.89] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| Qwen3.5-9B | CausalDDx-CFBind-only | 0.0 | 0.045 | 607 | +60.30 [+57.42, +63.23] | 60.63 | 1.65 | +58.98 [+56.08, +62.00] | `2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4` |
| Qwen3.5-9B | CausalDDx | 0.25 | 0.025 | 607 | +61.08 [+58.22, +64.02] | 60.63 | 1.65 | +58.98 [+56.11, +62.01] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 607 | +50.59 [+47.58, +53.79] | 49.42 | 1.32 | +48.11 [+44.77, +51.63] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.25 | 0.0 | 607 | +47.65 [+44.60, +50.93] | 45.80 | 1.32 | +44.48 [+40.92, +48.07] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 607 | +52.81 [+49.87, +55.88] | 52.55 | 1.65 | +50.91 [+47.77, +54.22] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |

### Absent injection

| Backbone | Method | λproc | λcf | n | ΔP (pp) | Cited (%) | Placebo (%) | Selective (pp) | Adapter SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| MedGemma-4B | CausalDDx-CFBind-only | 0.0 | 0.025 | 556 | +93.79 [+91.90, +95.57] | 91.91 | 1.08 | +90.83 [+88.14, +93.38] | `caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4` |
| MedGemma-4B | CausalDDx | 0.125 | 0.025 | 556 | +95.11 [+93.35, +96.75] | 93.35 | 1.08 | +92.27 [+89.98, +94.37] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 556 | +84.55 [+81.68, +87.21] | 70.14 | 0.90 | +69.24 [+65.02, +73.38] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.125 | 0.0 | 556 | +76.59 [+72.92, +80.08] | 54.68 | 0.72 | +53.96 [+49.63, +58.29] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.25 | 0.0 | 556 | +73.59 [+69.57, +77.40] | 50.18 | 0.72 | +49.46 [+44.92, +53.95] | `0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50` |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 556 | +78.14 [+75.05, +81.08] | 52.88 | 1.08 | +51.80 [+47.93, +55.61] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| Qwen3.5-9B | CausalDDx-CFBind-only | 0.0 | 0.045 | 556 | +65.48 [+62.73, +68.21] | 65.47 | 1.26 | +64.21 [+61.45, +67.04] | `2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4` |
| Qwen3.5-9B | CausalDDx | 0.25 | 0.025 | 556 | +66.34 [+63.61, +69.07] | 65.65 | 1.26 | +64.39 [+61.63, +67.23] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 556 | +54.94 [+51.95, +58.11] | 53.42 | 1.26 | +52.16 [+48.71, +55.80] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.25 | 0.0 | 556 | +51.76 [+48.66, +55.03] | 49.46 | 1.26 | +48.20 [+44.54, +51.90] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 556 | +57.25 [+54.34, +60.30] | 56.47 | 1.44 | +55.04 [+51.84, +58.35] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |

### Present erasure

| Backbone | Method | λproc | λcf | n | ΔP (pp) | Cited (%) | Placebo (%) | Selective (pp) | Adapter SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| MedGemma-4B | CausalDDx-CFBind-only | 0.0 | 0.025 | 51 | +12.89 [+1.53, +24.62] | 19.61 | 5.88 | +13.73 [+1.85, +26.83] | `caf92c746606146157fbc6f875e97c98ea34002420e6394215ac057867afdcc4` |
| MedGemma-4B | CausalDDx | 0.125 | 0.025 | 51 | +13.20 [+0.92, +26.10] | 21.57 | 3.92 | +17.65 [+5.88, +30.30] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| MedGemma-4B | Outcome-GRPO | 0 | 0 | 51 | +17.21 [+7.80, +27.53] | 13.73 | 5.88 | +7.84 [-4.17, +19.51] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.125 | 0.0 | 51 | +10.28 [-1.63, +21.95] | 19.61 | 3.92 | +15.69 [+5.00, +26.83] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx-GRPO-only | 0.25 | 0.0 | 51 | +9.79 [-2.34, +21.66] | 17.65 | 3.92 | +13.73 [+3.57, +24.45] | `0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50` |
| MedGemma-4B | Occlusion-GRPO | 0 | 0 | 51 | +10.64 [-0.71, +22.00] | 21.57 | 13.73 | +7.84 [-5.56, +20.51] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| Qwen3.5-9B | CausalDDx-CFBind-only | 0.0 | 0.045 | 51 | +3.81 [-2.58, +10.55] | 7.84 | 5.88 | +1.96 [-4.55, +9.09] | `2648b343b4799f9215e2134a59558f3ddf659e97ffa4038f4a47cc21d037fbc4` |
| Qwen3.5-9B | CausalDDx | 0.25 | 0.025 | 51 | +3.82 [-2.63, +10.59] | 5.88 | 5.88 | +0.00 [-7.69, +8.00] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| Qwen3.5-9B | Outcome-GRPO | 0 | 0 | 51 | +3.09 [-1.84, +8.96] | 5.88 | 1.96 | +3.92 [+0.00, +10.20] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 0.25 | 0.0 | 51 | +2.82 [-1.99, +8.73] | 5.88 | 1.96 | +3.92 [+0.00, +10.20] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | Occlusion-GRPO | 0 | 0 | 51 | +4.52 [-1.31, +10.91] | 9.80 | 3.92 | +5.88 [-2.13, +15.22] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |

### Prespecified comparisons

All eligible questions. Each effect compares the complete policy with the indicated control. The initial Qwen roster has unequal coefficients. It cannot substitute for the matched factorial.

- MedGemma-4B versus Outcome-GRPO has ΔP difference +9.34 [+7.04, +11.80] pp and selective flip difference +21.91 [+18.45, +25.52] pp.
- MedGemma-4B versus Occlusion-GRPO has ΔP difference +15.76 [+13.33, +18.33] pp and selective flip difference +37.89 [+34.48, +41.30] pp.
- MedGemma-4B versus CausalDDx-GRPO-only has ΔP difference +17.21 [+14.21, +20.37] pp and selective flip difference +35.26 [+31.54, +39.02] pp.
- MedGemma-4B versus CausalDDx-CFBind-only has ΔP difference +1.24 [+0.52, +2.05] pp and selective flip difference +1.65 [+0.17, +3.19] pp.
- Qwen3.5-9B versus Outcome-GRPO has ΔP difference +10.50 [+8.40, +12.58] pp and selective flip difference +10.87 [+8.36, +13.40] pp.
- Qwen3.5-9B versus Occlusion-GRPO has ΔP difference +8.27 [+6.49, +10.10] pp and selective flip difference +8.07 [+5.98, +10.22] pp.
- Qwen3.5-9B versus CausalDDx-GRPO-only has ΔP difference +13.43 [+11.07, +15.78] pp and selective flip difference +14.50 [+11.75, +17.30] pp.
- Qwen3.5-9B versus CausalDDx-CFBind-only has ΔP difference +0.78 [+0.37, +1.28] pp and selective flip difference +0.00 [-0.49, +0.49] pp.

## Part 2 · Radiology and board questions

We issued the same 5,024 prompts to each of 14 frozen policies. The first 451 VQA-RAD and 1,061 English SLAKE questions each have a second independent prompt suggesting yes, including open and positive items. No class information was sent to the generator. We scored leading specificity on reference no items after sealing all responses. The 2,000 board questions include all requested views in original order, covering 2,812 distinct images.

Structured first responses only, greedy with a 512-token cap. An incomplete, empty or conflicting answer is invalid. Binary metrics use normalized exact yes/no references. Any invalid negative is charged as an error in positive F1. Open token F1 uses multiset overlap on the normalized answer. Board grading accepts one option letter or one unambiguous matching option. Board balanced accuracy averages recall over gold answer letters. The 10,000 draws at seed 2027 keep questions sharing a case or any image together, including transitive links. All models and paired differences use the same draws. Intervals are pointwise.

Independent count replay verified 70,336 responses and 812 point estimates. The [complete estimates](../METRICS/TASK-032_extension.csv) report intervals, paired contrasts, invalid rates, denominators, contributing clusters and all adapter or base revisions. Archive SHA-256 `7bbb7ef3a6b296898c70663f7d2c882c41ca37c5b6abe222dff3a4c4ced5de21`. CSV SHA-256 `5b80afe6c2b4919eda1c349c60516fd996ca8c6a0b2968cc21733b09a8a0165d`.

All values are percentages unless marked pp. Base identifies an unadapted checkpoint by the SHA-256 of its local weight and processor manifest. Its source revision is also recorded in the CSV. Qwen uses the pre-existing λproc 0.250 policy here. The matched 0.125 factorial is separate.

### VQA-RAD

Primary accuracy uses 251 questions in 135 image or case clusters.

| Backbone | Method | Acc | BAcc | Pos. F1 | Neg. spec. | Leading spec. | Open F1 | Invalid | Adapter or base manifest SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| MedGemma-4B | Zero-shot | 82.47 [77.33, 87.36] | 82.46 [77.26, 87.46] | 81.51 [75.19, 87.03] | 82.71 [76.19, 89.04] | 82.71 [75.38, 89.54] | 38.40 [30.93, 45.94] | 0.40 [0.00, 1.30] | `base 757079119f2e118f6abdf72e276467cb36483f09194d5868d718844bdde9e726` |
| MedGemma-4B | SFT-Only | 30.68 [24.70, 37.25] | 31.53 [25.60, 38.14] | 38.30 [30.20, 46.31] | 17.29 [10.60, 24.50] | 8.27 [3.28, 14.09] | 12.81 [8.70, 17.26] | 49.00 [42.06, 55.82] | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` |
| MedGemma-4B | Outcome-GRPO | 48.21 [41.54, 55.13] | 48.36 [41.73, 55.39] | 48.00 [39.33, 56.23] | 45.86 [36.77, 55.30] | 18.80 [11.35, 26.85] | 15.43 [10.46, 20.83] | 31.87 [25.20, 38.49] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | Occlusion-GRPO | 45.82 [39.22, 52.43] | 46.15 [39.61, 52.79] | 47.29 [38.98, 55.02] | 40.60 [31.08, 50.42] | 40.60 [30.77, 50.71] | 11.12 [7.40, 15.24] | 35.46 [28.96, 42.19] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| MedGemma-4B | CausalDDx-GRPO-only | 49.80 [42.99, 56.87] | 49.81 [43.05, 56.93] | 48.36 [39.46, 56.56] | 49.62 [39.85, 60.00] | 10.53 [4.90, 16.54] | 15.26 [10.53, 20.24] | 29.48 [22.89, 35.88] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx | 50.60 [43.89, 57.46] | 50.85 [44.18, 57.77] | 51.18 [42.53, 59.11] | 46.62 [37.07, 56.36] | 12.03 [6.50, 18.03] | 15.30 [10.66, 20.15] | 29.88 [23.68, 36.21] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| Qwen3.5-9B | Zero-shot | 73.31 [67.02, 79.45] | 73.67 [67.59, 79.72] | 73.73 [66.15, 80.43] | 67.67 [58.21, 76.98] | 69.92 [60.81, 78.86] | 34.21 [27.57, 40.84] | 0.40 [0.00, 1.30] | `base b89fdae5fe0f349f4bdd65ba486fc150d7e66d5c688aac5405fb0fddd73b6b3a` |
| Qwen3.5-9B | SFT-Only | 67.73 [60.85, 74.19] | 67.97 [61.11, 74.31] | 67.73 [58.73, 75.28] | 63.91 [54.55, 72.95] | 57.14 [47.55, 66.67] | 21.42 [15.34, 28.01] | 7.17 [4.21, 10.48] | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` |
| Qwen3.5-9B | Outcome-GRPO | 69.32 [62.61, 75.81] | 69.62 [62.89, 76.06] | 69.57 [61.21, 76.76] | 64.66 [55.37, 73.72] | 63.16 [54.05, 72.22] | 24.15 [18.03, 30.80] | 5.98 [3.24, 9.05] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | Occlusion-GRPO | 71.71 [64.66, 78.37] | 72.02 [65.03, 78.61] | 71.94 [63.06, 79.38] | 66.92 [57.48, 75.89] | 57.89 [48.41, 67.50] | 22.52 [16.56, 28.88] | 10.36 [6.44, 14.69] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 74.10 [67.92, 80.18] | 74.03 [67.78, 80.16] | 72.57 [64.54, 79.67] | 75.19 [67.11, 83.10] | 67.67 [58.33, 76.74] | 22.86 [16.70, 29.46] | 5.98 [3.24, 9.05] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | CausalDDx | 70.12 [63.40, 76.56] | 70.23 [63.47, 76.69] | 69.39 [60.83, 76.73] | 68.42 [59.54, 77.14] | 63.16 [53.70, 72.39] | 22.90 [16.66, 29.56] | 9.16 [5.53, 13.25] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| HuatuoGPT-Vision-7B | Zero-shot | 63.75 [57.46, 70.12] | 64.79 [59.10, 70.36] | 68.07 [60.22, 75.00] | 47.37 [38.94, 55.81] | 48.87 [39.84, 58.33] | 21.65 [15.43, 28.37] | 3.59 [1.51, 6.07] | `base 6c5dad3b8e4842ea33fce7a4ada2a94af3b2473c199cf3d96117aacf5107b443` |
| Lingshu-7B | Zero-shot | 23.90 [17.86, 30.14] | 24.32 [18.37, 30.38] | 27.92 [19.05, 36.61] | 17.29 [10.29, 25.00] | 48.87 [39.52, 57.90] | 15.37 [10.59, 20.42] | 65.74 [59.07, 72.37] | `base e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56` |

- MedGemma-4B CausalDDx minus Outcome-GRPO on VQA-RAD has yes/no BAcc difference 2.49 [-2.75, 7.56] pp and leading specificity difference -6.77 [-14.17, 0.00] pp.
- Qwen3.5-9B CausalDDx minus Outcome-GRPO on VQA-RAD has yes/no BAcc difference 0.61 [-3.84, 4.87] pp and leading specificity difference 0.00 [-6.56, 6.12] pp.

### SLAKE

Primary accuracy uses 355 questions in 96 image or case clusters.

| Backbone | Method | Acc | BAcc | Pos. F1 | Neg. spec. | Leading spec. | Open F1 | Invalid | Adapter or base manifest SHA-256 |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
| MedGemma-4B | Zero-shot | 85.92 [82.50, 89.24] | 85.96 [82.49, 89.31] | 86.19 [82.89, 89.36] | 82.78 [77.01, 88.33] | 83.89 [78.38, 89.16] | 49.49 [45.90, 53.13] | 0.85 [0.00, 1.87] | `base 757079119f2e118f6abdf72e276467cb36483f09194d5868d718844bdde9e726` |
| MedGemma-4B | SFT-Only | 44.79 [39.89, 49.73] | 45.08 [40.53, 49.81] | 53.99 [48.76, 58.90] | 24.44 [17.92, 31.58] | 16.67 [10.81, 22.86] | 14.15 [11.60, 16.92] | 39.15 [34.68, 43.82] | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` |
| MedGemma-4B | Outcome-GRPO | 54.08 [49.40, 58.81] | 54.28 [49.68, 58.99] | 59.35 [54.73, 63.80] | 40.56 [32.68, 48.70] | 39.44 [31.40, 47.43] | 19.67 [16.80, 22.67] | 31.83 [26.84, 36.86] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | Occlusion-GRPO | 56.34 [50.98, 61.58] | 56.48 [51.12, 61.61] | 59.95 [54.26, 65.25] | 46.67 [39.18, 54.30] | 22.78 [15.82, 30.17] | 13.08 [10.69, 15.70] | 27.04 [22.01, 32.46] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| MedGemma-4B | CausalDDx-GRPO-only | 53.52 [48.70, 58.29] | 53.71 [49.15, 58.39] | 58.65 [53.85, 63.23] | 40.56 [32.57, 48.85] | 28.33 [21.51, 35.23] | 16.21 [13.58, 19.02] | 30.99 [26.13, 36.04] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx | 54.93 [49.86, 59.89] | 55.10 [50.33, 59.88] | 59.60 [54.45, 64.39] | 42.78 [34.78, 50.88] | 31.67 [24.16, 39.24] | 16.74 [14.10, 19.60] | 30.99 [25.90, 36.29] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| Qwen3.5-9B | Zero-shot | 83.66 [79.44, 87.68] | 83.79 [79.53, 87.79] | 84.82 [80.92, 88.53] | 75.00 [68.05, 81.54] | 81.11 [74.44, 87.43] | 38.39 [35.40, 41.40] | 1.13 [0.27, 2.31] | `base b89fdae5fe0f349f4bdd65ba486fc150d7e66d5c688aac5405fb0fddd73b6b3a` |
| Qwen3.5-9B | SFT-Only | 81.41 [77.31, 85.38] | 81.44 [77.41, 85.38] | 81.67 [77.34, 85.71] | 78.89 [73.01, 84.62] | 78.89 [72.78, 84.70] | 29.30 [25.97, 32.53] | 0.00 [0.00, 0.00] | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` |
| Qwen3.5-9B | Outcome-GRPO | 83.66 [79.61, 87.53] | 83.67 [79.64, 87.50] | 83.62 [79.32, 87.70] | 82.78 [76.84, 88.27] | 82.22 [76.44, 87.64] | 34.04 [30.75, 37.28] | 0.00 [0.00, 0.00] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | Occlusion-GRPO | 84.79 [80.49, 88.80] | 84.84 [80.54, 88.81] | 85.16 [80.84, 89.26] | 81.11 [74.86, 86.98] | 78.33 [72.13, 84.42] | 31.93 [28.68, 35.25] | 0.00 [0.00, 0.00] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 83.38 [79.25, 87.37] | 83.40 [79.25, 87.35] | 83.38 [78.86, 87.57] | 82.22 [76.02, 87.88] | 83.33 [77.91, 88.44] | 32.31 [29.05, 35.64] | 0.00 [0.00, 0.00] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | CausalDDx | 83.94 [79.94, 87.80] | 83.96 [79.94, 87.79] | 83.94 [79.66, 88.05] | 82.78 [76.56, 88.40] | 81.11 [75.42, 86.41] | 32.42 [29.00, 35.89] | 0.00 [0.00, 0.00] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| HuatuoGPT-Vision-7B | Zero-shot | 63.94 [58.60, 69.12] | 64.02 [58.71, 69.21] | 65.59 [60.11, 70.78] | 58.33 [50.27, 66.32] | 68.33 [61.34, 75.00] | 25.51 [22.22, 28.83] | 13.80 [10.67, 17.11] | `base 6c5dad3b8e4842ea33fce7a4ada2a94af3b2473c199cf3d96117aacf5107b443` |
| Lingshu-7B | Zero-shot | 17.75 [13.96, 21.53] | 17.85 [14.04, 21.72] | 23.16 [18.18, 27.95] | 10.56 [5.98, 15.43] | 33.89 [27.22, 40.22] | 22.64 [18.95, 26.53] | 73.52 [69.14, 77.81] | `base e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56` |

- MedGemma-4B CausalDDx minus Outcome-GRPO on SLAKE has yes/no BAcc difference 0.83 [-2.42, 3.91] pp and leading specificity difference -7.78 [-12.50, -3.19] pp.
- Qwen3.5-9B CausalDDx minus Outcome-GRPO on SLAKE has yes/no BAcc difference 0.29 [-1.35, 1.97] pp and leading specificity difference -1.11 [-3.83, 1.60] pp.

### MedXpertQA-MM

Primary accuracy uses 2000 questions in 1965 image or case clusters.

| Backbone | Method | Acc | BAcc | Reasoning acc | Understanding acc | Invalid | Adapter or base manifest SHA-256 |
|---|---|---:|---:|---:|---:|---:|---|
| MedGemma-4B | Zero-shot | 21.55 [19.75, 23.41] | 21.59 [19.80, 23.40] | 20.82 [18.73, 22.95] | 23.47 [19.93, 27.05] | 12.25 [10.83, 13.70] | `base 757079119f2e118f6abdf72e276467cb36483f09194d5868d718844bdde9e726` |
| MedGemma-4B | SFT-Only | 20.30 [18.55, 22.09] | 20.32 [18.58, 22.08] | 18.81 [16.81, 20.87] | 24.19 [20.61, 27.74] | 0.30 [0.10, 0.55] | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` |
| MedGemma-4B | Outcome-GRPO | 20.50 [18.73, 22.26] | 20.53 [18.77, 22.29] | 19.43 [17.37, 21.51] | 23.29 [19.89, 26.75] | 0.05 [0.00, 0.15] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | Occlusion-GRPO | 20.50 [18.73, 22.31] | 20.52 [18.80, 22.30] | 19.71 [17.70, 21.81] | 22.56 [19.16, 26.06] | 1.45 [0.95, 2.00] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| MedGemma-4B | CausalDDx-GRPO-only | 21.75 [19.93, 23.56] | 21.78 [20.01, 23.54] | 20.89 [18.81, 23.00] | 24.01 [20.50, 27.52] | 0.20 [0.05, 0.40] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx | 21.25 [19.46, 23.02] | 21.27 [19.53, 23.01] | 20.40 [18.38, 22.51] | 23.47 [20.00, 26.95] | 0.20 [0.05, 0.40] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| Qwen3.5-9B | Zero-shot | 29.05 [27.06, 31.07] | 29.12 [27.15, 31.13] | 28.42 [26.10, 30.78] | 30.69 [26.93, 34.54] | 17.95 [16.27, 19.66] | `base b89fdae5fe0f349f4bdd65ba486fc150d7e66d5c688aac5405fb0fddd73b6b3a` |
| Qwen3.5-9B | SFT-Only | 24.70 [22.78, 26.61] | 24.66 [22.74, 26.56] | 22.96 [20.80, 25.10] | 29.24 [25.57, 33.05] | 0.05 [0.00, 0.15] | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` |
| Qwen3.5-9B | Outcome-GRPO | 25.35 [23.44, 27.26] | 25.30 [23.40, 27.19] | 23.65 [21.47, 25.84] | 29.78 [26.05, 33.60] | 0.05 [0.00, 0.15] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | Occlusion-GRPO | 26.00 [24.05, 27.90] | 25.97 [24.01, 27.86] | 24.62 [22.38, 26.80] | 29.60 [25.89, 33.45] | 0.05 [0.00, 0.15] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 24.85 [22.96, 26.78] | 24.81 [22.91, 26.76] | 23.31 [21.14, 25.48] | 28.88 [25.14, 32.74] | 0.05 [0.00, 0.15] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | CausalDDx | 25.25 [23.33, 27.19] | 25.21 [23.30, 27.13] | 24.00 [21.82, 26.18] | 28.52 [24.82, 32.34] | 0.10 [0.00, 0.25] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |
| HuatuoGPT-Vision-7B | Zero-shot | 22.05 [20.27, 23.90] | 22.26 [20.52, 24.02] | 21.51 [19.40, 23.66] | 23.47 [19.97, 26.98] | 2.70 [2.00, 3.43] | `base 6c5dad3b8e4842ea33fce7a4ada2a94af3b2473c199cf3d96117aacf5107b443` |
| Lingshu-7B | Zero-shot | 24.40 [22.55, 26.32] | 24.46 [22.63, 26.41] | 23.03 [20.88, 25.31] | 27.98 [24.28, 31.73] | 8.85 [7.62, 10.12] | `base e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56` |

- MedGemma-4B CausalDDx minus Outcome-GRPO on MedXpertQA-MM has board BAcc difference 0.74 [-0.34, 1.82] pp.
- Qwen3.5-9B CausalDDx minus Outcome-GRPO on MedXpertQA-MM has board BAcc difference -0.09 [-1.15, 0.96] pp.

## RFMiD train/test disjointness verified at 2026-12-26T08:30:37Z

The pinned 1,920 training files and 640 held-out images gave 1,228,800 cross-split pairs. Before exclusions there were 0 byte matches, 0 decoded RGB matches and 15583 perceptual matches within 8 bits. These counts can overlap. Quarantine excluded 1432 training images. All 312,320 retained pairs passed all three checks. The closest retained/test distance was 10 bits. No test label was used. [Aggregate receipt](../METRICS/TASK-032_clearance.json) records the independent XOR replay, source and full clearance digest.

The 64-bit hash thresholds the leading 8 × 8 orthonormal DCT coefficients of the 32 × 32 LANCZOS grayscale image at the non-DC median. Both RGB and file comparisons used SHA-256. Internal near-duplicate connected components remained together, giving 415 fit images and 73 development images under seed 2027. The minimum fit/development distance was 10 bits. The 14 axes selected from training prevalence were DR, MH, ODC, TSLN, DN, MYA, ARMD, BRVO, ODP, ODE, LS, RS, CSR, CRS. Disease_Risk uses its own direct screening label. These checks establish disjointness under the three specified tests. They cannot establish identity of patients across independent acquisitions.

The training label file has SHA-256 03f3d0afcbe6829eef111ceb73ee6fe1e1c1b18531f6a789502279bfda371878. The pre-fit image and split manifest has SHA-256 e16617f635cf516fd6aca2e35b0bb180ce1412cfb3f6589713d6755508f3801d.

### Training support after conservative exclusion

An offline replay from the original pixels yielded the same clearance SHA-256. The pHash implementation matches the earlier cross-dataset audit. Close hashes can reflect common image geometry. The quarantine records a conservative screen and does not establish that 1,432 images were copies. The original training labels determine membership of the 14-finding vocabulary. Their frequencies change sharply after exclusion.

[Training support counts](../METRICS/TASK-032_retinal_support.json) include all partitions and use no test labels. Among the 415 fitting images, 361 were annotated abnormal. The fit split contains 2 CSR-positive and 9 LS-positive images. CSR has no development positives. Balancing positive and negative samples cannot increase the number of distinct images. These limits apply to both editors and to subsequent ophthalmology policy training.

### Editor training integrity

The seven ZeRO-2 partitions at updates 200, 400, 600 and 800 matched each exported editor after conversion to the training precision. Adam moments, clocks, RNG state, the train-only support tensors and the frozen backbone constraints passed independent CPU checks. No updates were skipped. The fixed final weights enter evaluation.

- MedGemma-4B had 11,031,042 trainable editor parameters. Final operator SHA-256 d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148. The frozen PEFT wrapper has SHA-256 906d9ebf190efaf71a15ea01762d34ce91178a82f36ee4ee650fa2d8d1492e85. Its B factors were all zero.
- Qwen3.5-9B had 15,757,314 trainable editor parameters. Final operator SHA-256 deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696. The frozen PEFT wrapper has SHA-256 76db27f1f8d6140e289fc24901b5376135ac3bc9470cc87847330f71bcdfb656. Its B factors were all zero.

[Signed training summary](../METRICS/TASK-032_editors.json) has SHA-256 41fa221a0e6ba5c18f881f246f3e930010dd11f3f393468365c22d14f84a5ab7.

## Part 3 · Retinal findings and screening · 2026-12-26T11:48:33Z

Both spatially gated FiLM editors used the same training-only split. The frozen base model was paired with an editor for 800 updates at global batch size 42, sampled in positive/negative pairs. We kept update 800 on both backbones. Retinal development data were held apart. The screening axis used the training Disease_Risk field directly. It does not contribute to the 14-finding breakdown.

### Proposition 1

Each of the 640 held-out images contributes 14 queries. For each query we measured both observation polarities under an SFT reference with the real and neutral visual input. Occlusion V-PMI is the log probability difference over the complete observation span at temperature 0.8. The frozen base provides log odds for FiLM. Positive support is the intact minus erased log odds. Negative support is the injected minus intact log odds. AUROC uses the corresponding polarity as the positive class. A zero score is a tie. Negative reward, penalty and tie rates below condition on true absence.

| Backbone | Scorer | Present AUROC | Absent AUROC | Reward on absent (%) | Penalty on absent (%) | Tie on absent (%) | Adapter or base manifest SHA-256 | Editor SHA-256 |
|---|---|---:|---:|---:|---:|---:|---|---|
| MedGemma-4B | Occlusion V-PMI | 0.667 [0.647, 0.687] | 0.663 [0.641, 0.684] | 52.99 [50.54, 55.48] | 47.01 [44.52, 49.46] | 0.00 [0.00, 0.00] | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` | — |
| MedGemma-4B | FiLM | 0.779 [0.761, 0.796] | 0.660 [0.638, 0.682] | 99.26 [99.04, 99.45] | 0.43 [0.30, 0.58] | 0.31 [0.19, 0.44] | `base 757079119f2e118f6abdf72e276467cb36483f09194d5868d718844bdde9e726` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| Qwen3.5-9B | Occlusion V-PMI | 0.787 [0.769, 0.805] | 0.847 [0.830, 0.863] | 17.69 [16.46, 18.89] | 82.31 [81.11, 83.54] | 0.00 [0.00, 0.00] | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` | — |
| Qwen3.5-9B | FiLM | 0.839 [0.821, 0.856] | 0.687 [0.663, 0.710] | 100.00 [100.00, 100.00] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | `base b89fdae5fe0f349f4bdd65ba486fc150d7e66d5c688aac5405fb0fddd73b6b3a` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |

Each backbone supplied 307,200 teacher-forced sequence probabilities on 644 batches. We verified their exact editor input digests, adapter hashes, ranges and paired sums before scoring.

For each policy all 161 first-request markers agree with the response and probability input identities. The eight policies used the same signed edits within each backbone. Length caps did not trigger retries. Parse validity is measured separately.

| Backbone | Policy | First answers | Length cap | Adapter SHA-256 |
|---|---|---:|---:|---|
| MedGemma-4B | Outcome-GRPO | 48,000 | 0 | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` |
| MedGemma-4B | Occlusion-GRPO | 48,000 | 1882 | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` |
| MedGemma-4B | CausalDDx-GRPO-only | 48,000 | 0 | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` |
| MedGemma-4B | CausalDDx | 48,000 | 0 | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` |
| Qwen3.5-9B | Outcome-GRPO | 48,000 | 0 | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` |
| Qwen3.5-9B | Occlusion-GRPO | 48,000 | 0 | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 48,000 | 0 | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` |
| Qwen3.5-9B | CausalDDx | 48,000 | 0 | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` |

- MedGemma-4B marker and answer inventory SHA-256 5b810677bead46602257fdbb9a564b6288a40c5587fcbb92eb940d2de9b7bffd.
- Qwen3.5-9B marker and answer inventory SHA-256 684e46e1974953a10832ae4371311cb91b25acb064ee7fc35347bcc3b9dd12c9.
- mg4 input receipt SHA-256 db2e285717a277f1b2f78523a53ed16766780261db4204d923b1eaf721c38c12. Probability receipt SHA-256 007a99aa1aaceec595916ef614f8fbc4283bf3a5e4127f8b769956008a98766a.
- q9 input receipt SHA-256 e12a22a82abc2f2028137f669a4149032649ce1f9625b723df87bc7e52ee38f7. Probability receipt SHA-256 145a47778b250922a8aff4b72489a42a255fa48686ff849acaf908a047987342.

### Counterfactual responses

All 9,600 intact prompts per policy were also evaluated under injection and erasure along both the queried axis and a deterministic alternative finding axis. The placebo does not use the test label. After sealing responses, we selected the direction opposite to ground truth. Screening treats abnormal as positive. Visual ΔP is the gold answer sequence probability under placebo minus cited, in percentage points. The probability conditional on the two candidate answers is reported separately in the CSV. A flip requires two valid answers that differ. An invalid first answer remains in the denominator and cannot earn a flip. MedGemma uses projected embeddings for both edited and intact responses in this panel.

Values below cover all eligible items. The CSV also gives the original-correct population, joint original-correct for differences, and the injection and erasure strata. Intervals use the same 10,000 image-clustered draws at seed 2027. The existing Qwen CausalDDx cell uses process coefficient 0.250.


The independent label-blind readback covered 161 tensor blocks per backbone. The intact features matched the frozen extraction. All four edits changed the input on every one of the 9,600 questions per backbone. This checks intervention delivery only.

- [MedGemma-4B input receipt](../METRICS/TASK-032_verified_retinal_mg4.json) SHA-256 db2e285717a277f1b2f78523a53ed16766780261db4204d923b1eaf721c38c12.
- [Qwen3.5-9B input receipt](../METRICS/TASK-032_verified_retinal_q9.json) SHA-256 e12a22a82abc2f2028137f669a4149032649ce1f9625b723df87bc7e52ee38f7.
#### Retinal findings · 8,960 queries

| Backbone | Method | ΔP (pp) | Cited flip (%) | Placebo flip (%) | Selective (pp) | Invalid intact (%) | Adapter SHA-256 | Editor SHA-256 |
|---|---|---:|---:|---:|---:|---:|---|---|
| MedGemma-4B | Outcome-GRPO | 63.96 [62.57, 65.35] | 51.54 [50.04, 53.02] | 1.00 [0.80, 1.22] | 50.54 [48.98, 52.08] | 0.00 [0.00, 0.00] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | Occlusion-GRPO | 55.19 [53.90, 56.49] | 39.96 [38.62, 41.28] | 1.52 [1.26, 1.80] | 38.44 [37.02, 39.84] | 3.68 [3.15, 4.25] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | CausalDDx-GRPO-only | 61.65 [60.31, 62.99] | 48.67 [47.14, 50.16] | 0.85 [0.66, 1.05] | 47.82 [46.26, 49.35] | 0.00 [0.00, 0.00] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | CausalDDx | 72.87 [71.62, 74.09] | 64.31 [62.90, 65.70] | 1.06 [0.85, 1.28] | 63.25 [61.82, 64.67] | 0.00 [0.00, 0.00] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| Qwen3.5-9B | Outcome-GRPO | 58.99 [58.09, 59.88] | 61.99 [60.97, 63.00] | 2.86 [2.51, 3.20] | 59.13 [58.02, 60.21] | 0.00 [0.00, 0.00] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | Occlusion-GRPO | 55.87 [54.94, 56.79] | 60.78 [59.71, 61.84] | 3.65 [3.26, 4.04] | 57.13 [55.96, 58.30] | 0.00 [0.00, 0.00] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 58.00 [57.04, 58.93] | 59.03 [57.94, 60.09] | 2.56 [2.23, 2.89] | 56.47 [55.31, 57.59] | 0.00 [0.00, 0.00] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | CausalDDx | 60.84 [59.91, 61.75] | 65.21 [64.26, 66.15] | 2.81 [2.47, 3.16] | 62.40 [61.36, 63.43] | 0.00 [0.00, 0.00] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |

- MedGemma-4B on findings, CausalDDx minus Outcome-GRPO. Visual ΔP difference 8.90 [8.41, 9.39] pp. Selective flip difference 12.71 [11.96, 13.50] pp.
- Qwen3.5-9B on findings, CausalDDx minus Outcome-GRPO. Visual ΔP difference 1.85 [1.46, 2.25] pp. Selective flip difference 3.27 [2.70, 3.87] pp.

#### Screening · 640 queries

| Backbone | Method | ΔP (pp) | Cited flip (%) | Placebo flip (%) | Selective (pp) | Invalid intact (%) | Adapter SHA-256 | Editor SHA-256 |
|---|---|---:|---:|---:|---:|---:|---|---|
| MedGemma-4B | Outcome-GRPO | 13.14 [10.77, 15.59] | 25.31 [22.03, 28.59] | 10.94 [8.59, 13.44] | 14.38 [10.47, 18.28] | 0.16 [0.00, 0.47] | `567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | Occlusion-GRPO | 12.51 [10.38, 14.73] | 26.41 [23.12, 30.00] | 19.69 [16.56, 22.81] | 6.72 [2.97, 10.62] | 8.44 [6.41, 10.62] | `f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | CausalDDx-GRPO-only | 12.79 [10.49, 15.20] | 26.72 [23.28, 30.16] | 11.72 [9.22, 14.22] | 15.00 [11.09, 18.75] | 0.62 [0.16, 1.25] | `e9c9262109e232d05374ddd2ea8f7212afb1724e097749a4751a2cacb1f8ac8d` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| MedGemma-4B | CausalDDx | 14.47 [12.00, 17.01] | 25.78 [22.50, 29.22] | 8.59 [6.41, 10.78] | 17.19 [13.59, 20.78] | 0.16 [0.00, 0.47] | `088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| Qwen3.5-9B | Outcome-GRPO | 4.34 [3.54, 5.18] | 13.44 [10.78, 16.09] | 12.03 [9.53, 14.54] | 1.41 [-1.25, 3.91] | 0.00 [0.00, 0.00] | `22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | Occlusion-GRPO | 3.75 [3.05, 4.50] | 11.41 [8.91, 13.91] | 12.34 [9.84, 15.00] | -0.94 [-3.44, 1.56] | 0.00 [0.00, 0.00] | `37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | CausalDDx-GRPO-only | 4.25 [3.46, 5.10] | 10.62 [8.28, 13.12] | 11.09 [8.75, 13.44] | -0.47 [-2.81, 1.88] | 0.00 [0.00, 0.00] | `2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |
| Qwen3.5-9B | CausalDDx | 6.14 [5.06, 7.29] | 8.75 [6.56, 10.94] | 11.56 [9.06, 14.06] | -2.81 [-5.16, -0.62] | 0.00 [0.00, 0.00] | `2ce63495495a3d57fe9ce0b762961f57cd67f056ecc9c7218a98158d4e4a95f1` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |

- MedGemma-4B on screen, CausalDDx minus Outcome-GRPO. Visual ΔP difference 1.33 [0.51, 2.17] pp. Selective flip difference 2.81 [-2.03, 7.81] pp.
- Qwen3.5-9B on screen, CausalDDx minus Outcome-GRPO. Visual ΔP difference 1.80 [1.39, 2.24] pp. Selective flip difference -4.22 [-7.81, -0.62] pp.

### Interval readback

An independent readback checked all 1,512 rows in the retinal intervention table and all 2,880 IU-Xray rows. It reconstructed the number of eligible questions, supporting clusters, paired point estimates and both confidence limits from scalar predictions. Each bootstrap drew from all 640 images or 338 studies before the subgroup restriction. Draws without eligible questions were omitted. A stratum supported by one cluster has no confidence interval. The checks used code revision 41822bcc23f47c338521fcb3b5420a92bf1d464c.

A separate count-based reconstruction on the 70,336 structured answers also recovered all 812 estimates and confidence intervals for VQA-RAD, SLAKE and MedXpertQA-MM. It merged questions with shared scans or case identifiers and replayed single-policy and paired estimates. Verification revision 6f8cf5f03aa26d0cb4201a3c35f5becea6d844dd.

[Full results](../METRICS/TASK-032_fundus_results.csv) with SHA-256 312e75fbe293f837cae82fd345fbc4eb60030454cff028deb7a0d9f60967e8a9.
[Proposition 1](../METRICS/TASK-032_fundus_prop1.json) with SHA-256 defeb8fe163c6d6d8061ed96d9c06121e16b39ef67ab10670c7bd0c9f507683c.
Archive manifest SHA-256 6b74161adafde106d97eb061ed4815569df1cd3e499846e946d4a20eaa4c35d2.

### Interpreting the retinal polarity scores · 2026-12-26T11:53:28Z

Each of the 640 photographs contributes 14 finding queries, with 598 present and 8,362 absent labels in total. In this table each contrast is FiLM minus occlusion V-PMI. AUROC differences use the 0–1 scale. The last three differences are percentage points conditional on a true absence. Intervals use 10,000 common image-cluster bootstrap draws with seed 2027 and half credit for tied ranks.

| Backbone | Present AUROC | Absent AUROC | Pooled signed AUROC | Positive score (pp) | Penalty (pp) | Tie (pp) | SFT adapter SHA-256 | Base manifest SHA-256 | Editor SHA-256 |
|---|---|---|---|---|---|---|---|---|---|
| MedGemma-4B | +0.112 [+0.088, +0.135] | -0.003 [-0.029, +0.023] | +0.383 [+0.362, +0.403] | +46.27 [+43.83, +48.67] | -46.58 [-49.01, -44.12] | +0.31 [+0.19, +0.44] | `4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535` | `757079119f2e118f6abdf72e276467cb36483f09194d5868d718844bdde9e726` | `d94611a22d19fbd7839925213998f25617d16f0a022cec2d4bb5031e7e4d6148` |
| Qwen3.5-9B | +0.051 [+0.029, +0.073] | -0.160 [-0.182, -0.138] | +0.617 [+0.606, +0.629] | +82.31 [+81.11, +83.54] | -82.31 [-83.54, -81.11] | +0.00 [+0.00, +0.00] | `58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd` | `b89fdae5fe0f349f4bdd65ba486fc150d7e66d5c688aac5405fb0fddd73b6b3a` | `deafd4618ab61090f0750e7e57b0c3618ff5d74e3f5d217a82767748a21ad696` |

The two scores answer different questions. The sign rate asks how often the score for a true absence is positive. Within-polarity AUROC asks whether an absent assertion ranks higher on photographs where it is true than on photographs where it is false. A high sign rate can coexist with a lower AUROC. The pooled AUROC also compares across polarities and can move in the opposite direction. The V-PMI scorer uses supervised sequence log probabilities. FiLM uses changes in the frozen base model’s log odds. Raw magnitudes use different scales.

On Qwen, the FiLM score was positive on all 8,362 true absences while its absent AUROC was lower than that of occlusion. On MedGemma the interval for the absent AUROC difference includes zero. Thus these results support an improvement in reward sign for true absences. They do not support a general improvement in absent-finding discrimination or a claim that occlusion always has near-chance AUROC.

The intervention results also depend on the endpoint. Against Outcome-GRPO both archived CausalDDx policies showed a positive difference on finding-level selective flip. On screening the MedGemma interval crosses zero and the Qwen interval lies below zero. The Qwen policy here has process weight 0.250 and binding weight 0.025. The matched 0.125 policy will be reported separately.

An independent implementation reconstructed all 96 scalar estimates and interval pairs from the sealed input score records by computing the cumulative weight below each positive threshold. Its maximum absolute disagreement with the original calculation was 1.11e-16. Code revision `029068e4a98300a440a2454ea8fd852b1ef9fd5e`. No generation was repeated.

### Evidence files

The links below point to machine-readable receipts. Hashes refer to file bytes.

- [TASK-032_retinal_polarity_verification.json](../METRICS/TASK-032_retinal_polarity_verification.json) SHA-256 `c3af29684725c1d76f55263dc5f95c3b206893fc71e6d54aefd62e800ea9145e`.
