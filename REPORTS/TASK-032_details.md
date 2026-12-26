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
