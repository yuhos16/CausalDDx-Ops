# TASK-004 · Verify all four main Qwen policies on identical prompts

## Verify all four main Qwen policies on identical prompts · 2026-12-16T14:52:38Z

All four main Qwen policies completed. Each structured panel had <1% unparsed first answers. Derm7pt balanced accuracy was 44.28% after SFT, 57.20% for Outcome, 58.30% for Occlusion and 63.22% for CVC. Compared with Outcome, CVC gained +6.02 [+1.75, +10.98] pp. Compared with Occlusion the difference was +4.93 [-1.64, +11.66] pp, with an interval spanning zero. The two ablations, external comparisons and scaling results are separate.

All three RL arms started from the same selected SFT snapshot. Each processed 19,200 prompts in the identical order over 600 updates. Primary scores count every failed first parse as an error. Closed decoding retries and raw prompts remain separate in the leaderboard. D7 Mel denotes melanoma recall. DDI and Fitz use malignant recall. V–VI is nested within DDI. All metrics are percentages.

### Qwen3.5-9B · Unconstrained structured responses

| Arm | D7 Acc | D7 BAcc | D7 macro F1 | D7 Mel | DDI BAcc | DDI Sens | V–VI BAcc | V–VI Sens | Fitz BAcc | Fitz Sens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 70.89 | 44.28 | 44.54 | 53.47 | 59.23 | 76.61 | 55.23 | 70.83 | 74.77 | 73.07 |
| Outcome-GRPO | 74.94 | 57.20 | 55.76 | 60.40 | 64.85 | 71.35 | 59.04 | 58.33 | 77.67 | 70.20 |
| Occlusion-VPMI-GRPO | 74.43 | 58.30 | 57.49 | 63.37 | 63.26 | 65.50 | 56.03 | 47.92 | 76.70 | 68.07 |
| CausalDDx | 75.95 | 63.22 | 61.41 | 56.44 | 62.75 | 69.01 | 57.27 | 54.17 | 78.93 | 72.47 |

| Arm | Checklist F1 | Checklist Spec | SkinCon F1 | SkinCon Spec | IU F1 | IU Spec | MedThink Acc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 47.87 | 97.53 | 62.30 | 94.42 | 86.67 | 100.00 | 42.64 |
| Outcome-GRPO | 61.98 | 89.21 | 62.85 | 94.42 | 86.02 | 99.64 | 43.33 |
| Occlusion-VPMI-GRPO | 64.94 | 82.09 | 57.85 | 92.08 | 87.23 | 99.64 | 44.03 |
| CausalDDx | 57.31 | 93.71 | 62.18 | 94.08 | 86.02 | 99.64 | 45.14 |

Unparsed first answers, including the nested V–VI subgroup

| Arm | D7 / 395 | Checklist / 2,765 | Skin / 31,008 | DDI / 656 | V–VI / 207 | Fitz / 3,000 | VQA / 720 | IU / 607 | Highest % | Below 1% |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| SFT-Only | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |
| Outcome-GRPO | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.2532 | Pass |
| Occlusion-VPMI-GRPO | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.2532 | Pass |
| CausalDDx | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.0000 | Pass |


CVC changed checklist specificity by +11.62 [+10.05, +13.21] pp relative to Occlusion, with corresponding positive F1 and melanoma recall differences of -7.63 [-11.09, -4.41] and -6.93 [-13.86, -0.99] pp. SkinCon held-out concept F1 relative to Outcome changed by +3.35 [+0.27, +6.78] pp, while overall F1 changed by -0.67 [-1.16, -0.17] pp. Neither the aggregate diagnosis result nor the probe flip rate establishes more reliable melanoma screening. DDI V–VI malignant misses were 14 for SFT, 20 for Outcome, 25 for Occlusion and 22 for CVC out of 48 malignancies. See [all unadjusted paired 95% intervals](TASK-004_exp2_paired.md).

### Matched training cost

The durations below include startup, generation, updates, validation and checkpoint writes. Occlusion includes both segments with the pause removed. This comparison excludes shared preparatory work and evaluation. Eight GPU measurements covered the active training segments. The kWh figures estimate GPU board energy from samples.

| Policy | Minutes | GPU h | Mean GPU use % | kWh | Generated tokens | Length cap | Draws/s |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_outcome_acl_v2 | 74.46 | 9.93 | 86.65 | 3.391 | 9,025,844 | 0 | 34.38 |
| q9_occlusion_acl_v2 | 88.00 | 11.73 | 84.19 | 3.944 | 9,176,684 | 2 | 29.09 |
| q9_cvc_acl_v3 | 100.00 | 13.33 | 85.25 | 4.695 | 9,277,089 | 0 | 25.60 |

### Reproduction

A CPU replay accounted for 117 TASK-004 ledger rows, 341,648 generated responses from 304 shards, two retries and 33,773 probe edits. Across four main policies that includes 156,604 structured first responses with only two parse failures. The local preliminary two-page PDF contains five tables. All 144 printed decimals matched the source. No PDF, response, image or weights were sent to Git.

Leaderboard SHA-256 at this milestone was 738126bfce5b010a0ce87cd7e11436380414f82788168b6688b30456ca5ff13f.

| Local artifact | SHA-256 |
| --- | ---: |
| /225045038/CausalDDx/outputs/acl_paper/ledger_q9_core.json | e5f1e750e77f7b0b8501ce610b626390c156a92a1db19f4bf9245e4cc7114b55 |
| /225045038/CausalDDx/outputs/acl_paper/q9_core.json | 25533746ab6d27f5c6d3231f825053420e234a90bbe0658a04ca2134c2a21cdd |
| /225045038/CausalDDx/outputs/acl_paper/q9_core_manuscript.pdf | cc057fbb8b870c4416416356d35d943ece0883b882f9ac682c42c34b46a92001 |
| /225045038/CausalDDx/outputs/acl_paper/q9_core_tables.tex | d74b539304756f684e24ee4e43704e7e1ce75671c7fad60913bff2383885ae24 |
| /225045038/CausalDDx/outputs/acl_paper/compute_q9_core.json | 350e30405ef1db951093890843372381423f8e784f4bcc769206ef4ea13b26e7 |
