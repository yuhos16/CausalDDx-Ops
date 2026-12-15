# TASK-002 · Additional reward range experiment

All dispatched tasks on the available data have reached their reporting milestone. The supplemental control follows the earlier declaration in the [execution record](TASK-002_execution.md). It scores the span from the first token of the concept value through the observation body, including the status. Keep the SFT adapter, 2,000 updates, prompt groups, sampling, occlusion baseline, optimizer, and inference schedule fixed. Evaluate the terminal adapter regardless of its validation curve. Use the verified placement of the frozen reference microbatches for longer responses. This affects the worker assignment only. The primary tasks retain their reported status. `STATE.json` tracks this comparison separately under `supplemental_run`.

## 2026-12-15 15:06 UTC · BLOCKED · ModuleNotFoundError: No module named 'execution_report'

Supplemental checkpoint relay failed while rendering the step 3 report. The launcher already validated the saved queue and resumed the four policy and four rollout ranks. The failed local draft was saved outside Git.

```text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/supplement/sft_status.py", line 107, in <module>
    from execution_report import execution_lines
ModuleNotFoundError: No module named 'execution_report'
```

## 2026-12-15 15:06 UTC · IN_PROGRESS · loaded report helper from its local directory

The isolated report process now explicitly searches the local utility folder. Import verification passed. Rechecking the same checkpoint and committed validation denominators from the beginning. No training inputs or optimizer settings were touched.

<!-- q9_fullstep_open_v1 start -->
## Occlusion sensitivity including the concept and status · q9_fullstep_open_v1

Last verified at 2026-12-15T21:33:25Z. Step 2,000/2,000. Duration 6.520 hours across launches. All 4 optimizer and RNG partitions are present. The 256 LoRA tensors are finite.

Latest `/225045038/CausalDDx/checkpoints/q9_fullstep_open_v1/step_0002000`. Best `/225045038/CausalDDx/checkpoints/q9_fullstep_open_v1/step_0000186`. Latest adapter SHA-256 `6310382bd10f9c4d6f57ca41343465ad06175e0f45fe6e569c7bd741b0d5f897`.

Verified step 2,000 against the shared model state, standalone export and all 4 Adam partitions. The first and second moments are finite with nonnegative second moments, all optimizer counters agree, and every rank RNG archive passes its CRC check.

All 64,000 ordered prompt groups match the independent replay through update 2,000. They produced 512,000 responses, 38,902,338 completion tokens and 446 length stops. The digest of the checked prefix is f568f9b2134555201507994e4eecba569633d41289bb715395cb467e44bf721c. The first-update mean absolute log probability difference was 0.002032. Maximum observed gradient norm 25.98513. Mean wall time per optimizer step 11.462 s, excluding setup, validation and checkpointing.

The declared additional comparison includes the concept, status and body of each observation for both scoring and local advantage assignment.

Token alignment covered 824,147 of 824,165 parsed observations. 62,920 of 64,000 prompt groups had at least one nonzero standardized advantage. Deduplication reduced frozen reference work to 441,506 distinct sequences across updates, preserving all 512,000 terms in the loss.

Mean policy-rank-zero train time 10.204 s per update and remaining synchronization or wait time 1.257 s. The mean of the per-step maximum generation times was 7.937 s. The matching mean for reference scoring on the rollout cards was 3.963 s. These phases overlap. Minimum free rollout memory was 1.40 GiB. Peak allocated policy memory was 39.79 GiB.

Across 8,000 paired worker batches, the policy rank processed both image conditions of two in six reference microbatches in 7,271 cases, four in six in 232 cases (longest response 320–415 tokens), and five in six in 497 cases (at least 416 tokens). Each remainder stayed on the paired rollout rank. There were 8 independent replays at the longer placements, each requiring exact token scores. This accounted for 166,238 distinct sequences (37.65%). The mean of the slowest policy reference calls was 2.857 s per step, included in training time. Each policy temporarily installed the frozen SFT adapter. Every checkpoint holds a fully scored pending batch until the final update.

After update 1 all four ranks rescored the entire next batch on their policy cards. Across both original and gray images, the maximum absolute difference in individual token log probabilities was 0. The largest rank mean absolute error was 0 against the prespecified 0.001 tolerance.

Mean original-minus-gray reference log probabilities, summed within each evidence span before standardization.

| Sign | Matched spans | Mean log probability difference |
|---|---:|---:|
| positive | 773,952 | 14.262862 |
| negative | 50,195 | 1.384173 |

The following means use each rollout process’s logged batches at offsets 10, 20 and so on, through the most recent consumed batch. The paired training rank receives those completions through a local socket.

| Generator GPU | Trainer GPU | Sampled batches | Generation s | Reference s |
|---:|---:|---:|---:|---:|
| 0 | 4 | 199 | 6.433 | 3.293 |
| 1 | 5 | 199 | 6.587 | 3.312 |
| 2 | 6 | 199 | 6.129 | 3.541 |
| 3 | 7 | 199 | 6.540 | 3.365 |

Independent replay rechecked all 20 published pending batches (382,408 sampled tokens) against updates 4, 187, 201, 400, 401, 596, 601, 750, 801, 951, 1001, 1138, 1201, 1337, 1401, 1532, 1601, 1728, 1801, 1925. The first was consumed after a process restart. Later comparisons re-evaluated saved queues without restarting the optimizer. Token counts, behavior versions, ordered prompt groups, outcome and format scores, evidence spans and distinct reference counts agreed with the consumed updates. Both polarity-specific log probability differences also matched on each replay.

| Step | Rolling rollout Acc % | Mean KL | Validation Acc % | Positive F1 % | Negative specificity % | Invalid |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | – | – | 88.24 | 87.16 | 89.14 | 0 |
| 3 | 27.21 | 0.000085 | 88.54 | 87.54 | 89.14 | 0 |
| 186 | 31.14 | 0.021913 | 88.85 | 88.75 | 82.86 | 0 |
| 200 | 31.98 | 0.023815 | 88.85 | 88.75 | 82.86 | 0 |
| 399 | 33.38 | 0.103200 | 88.54 | 88.62 | 81.14 | 0 |
| 400 | 33.70 | 0.103189 | 88.54 | 88.62 | 81.14 | 0 |
| 595 | 32.80 | 0.221392 | 88.24 | 88.34 | 80.57 | 0 |
| 600 | 33.67 | 0.224148 | 88.24 | 88.34 | 80.57 | 0 |
| 749 | 32.84 | 0.453722 | 88.24 | 88.34 | 80.57 | 0 |
| 800 | 31.44 | 0.458876 | 88.24 | 88.34 | 80.57 | 0 |
| 950 | 30.64 | 0.617609 | 88.54 | 88.62 | 81.14 | 0 |
| 1000 | 32.30 | 0.658290 | 88.24 | 88.34 | 80.57 | 0 |
| 1137 | 34.19 | 0.757239 | 87.93 | 88.07 | 80.00 | 0 |
| 1200 | 32.20 | 0.766507 | 87.93 | 88.07 | 80.00 | 0 |
| 1336 | 32.87 | 0.847375 | 88.54 | 88.62 | 81.14 | 0 |
| 1400 | 31.88 | 0.865984 | 88.54 | 88.62 | 81.14 | 0 |
| 1531 | 32.68 | 0.900446 | 88.85 | 88.89 | 81.71 | 0 |
| 1600 | 35.40 | 0.908118 | 88.85 | 88.89 | 81.71 | 1 |
| 1727 | 33.75 | 0.917347 | 88.54 | 88.47 | 82.29 | 0 |
| 1800 | 34.71 | 0.929766 | 88.54 | 88.47 | 82.29 | 0 |
| 1924 | 34.90 | 0.938170 | 88.24 | 88.12 | 82.29 | 0 |
| 2000 | 34.27 | 0.958802 | 88.24 | 88.12 | 82.29 | 0 |

Training statistics use the last 50 optimizer steps or all available steps if fewer. Validation metrics are over 323 fixed SkinCon prompts. They are separate from the 31,008 held-out test questions.

<!-- q9_fullstep_open_v1 end -->

## 2026-12-15T21:37:55Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | DDI full_ood_656 | raw | 656 | 44.66 | 59.36 | 44.81 | 90.06 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | raw | 207 | 35.75 | 51.63 | 35.99 | 81.25 | – | – | – | – |
| Qwen3.5-9B | DDI full_ood_656 | structured | 656 | 29.57 | 23.60 | 33.05 | 11.11 | – | – | – | – |
| Qwen3.5-9B | DDI V-VI | structured | 207 | 31.40 | 24.08 | 32.46 | 10.42 | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | raw | 720 | 39.58 | – | – | – | – | – | – | – |
| Qwen3.5-9B | MedThinkVQA test | structured | 720 | 0.00 | – | – | – | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | raw | 3000 | 75.50 | 75.50 | 75.54 | 81.80 | – | – | – | – |
| Qwen3.5-9B | Fitzpatrick17k ood_3k | structured | 3000 | 46.67 | 46.67 | 48.24 | 13.60 | – | – | – | – |

Qwen3.5-9B DDI raw at 512 tokens · 5/656 unparsed, 0 at cap.

Qwen3.5-9B DDI structured at 512 tokens · 376/656 unparsed, 9 at cap, 647 format-valid.

Qwen3.5-9B MedThinkVQA raw at 512 tokens · 0/720 unparsed, 0 at cap.

Qwen3.5-9B MedThinkVQA structured at 512 tokens · 720/720 unparsed, 1 at cap, 719 format-valid.

Qwen3.5-9B Fitzpatrick17k raw at 512 tokens · 11/3000 unparsed, 0 at cap.

Qwen3.5-9B Fitzpatrick17k structured at 512 tokens · 982/3000 unparsed, 50 at cap, 2949 format-valid.

### MedThinkVQA structured answer fields

The prompt asks for a single option letter. The first column of counts uses the original parser. For answers it rejected, compare the full answer field with the text of the options in that question after case folding and collapsing whitespace. Duplicate wording can yield multiple matches. This diagnostic reads no answer keys. A match says nothing about correctness. Every rejected answer remains an error in the benchmark.

| Qwen3.5-9B | Letter parsed | No single nonempty field | One text match | Multiple matches | No text match |
|---|---:|---:|---:|---:|---:|
| zero | 654 | 66 | 0 | 0 | 0 |
| q9_sft_open_v1 | 0 | 0 | 302 | 3 | 415 |
| q9_outcome_open_v1 | 2 | 1 | 381 | 3 | 333 |
| q9_occlusion_open_v1 | 17 | 13 | 302 | 2 | 386 |
| q9_fullstep_open_v1 | 0 | 1 | 396 | 3 | 320 |

[Audit script](https://github.com/yuhos16/CausalDDx/blob/main/scripts/audit_choice_text.py). Local count and prediction digests are in `/225045038/CausalDDx/outputs/choice_text_open.json`.


The original zero-shot and SFT score files predate some answer counters. The first diagnostic pass raised `KeyError: 'missing_answer'`. The audit now replays the same parser on every saved output and checks all previously recorded counters. The tests passed in both environments (217 each).

## 2026-12-15T21:46:56Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | SkinCon test_content_grouped | raw | 31008 | 88.33 | – | 26.35 | – | 88.18 | 50.08 | – | – |
| Qwen3.5-9B | SkinCon test_content_grouped | structured | 31008 | 88.85 | – | 26.88 | – | 88.69 | 51.40 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | raw | 607 | 97.86 | – | 63.46 | – | 98.56 | 87.62 | – | – |
| Qwen3.5-9B | IU-Xray test_explicit | structured | 607 | 98.35 | – | 64.02 | – | 99.10 | 90.20 | – | – |

Qwen3.5-9B SkinCon raw at 512 tokens · 0/31008 unparsed, 0 at cap.

Qwen3.5-9B SkinCon structured at 512 tokens · 5/31008 unparsed, 5 at cap, 31003 format-valid.

Qwen3.5-9B IU-Xray raw at 512 tokens · 0/607 unparsed, 0 at cap.

Qwen3.5-9B IU-Xray structured at 512 tokens · 0/607 unparsed, 0 at cap, 607 format-valid.

## 2026-12-15T21:58:22Z · Occlusion-FullStep-GRPO metrics (%)

| Backbone | Benchmark | Prompt | N | Acc | BAcc | Macro-F1 | Mal. Sens. | Neg. Spec. | Pos F1 | Pointing | IoU |
|---|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| Qwen3.5-9B | VGMED localization_IoU50 | raw | 12574 | 7.25 | – | – | – | – | – | 27.06 | 13.77 |
| Qwen3.5-9B | VGMED localization_IoU50 | structured | 12574 | 0.00 | – | – | – | – | – | 0.00 | 0.00 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | raw | 12574 | 5.67 | – | – | – | – | – | 25.46 | 12.79 |
| Qwen3.5-9B | VGMED localization_IoU50_coords_sensitivity | structured | 12574 | 3.40 | – | – | – | – | – | 17.26 | 8.68 |

Qwen3.5-9B VGMED raw at 512 tokens · 1654/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 12574/12574 unparsed, 102 at cap, 12472 format-valid.

Qwen3.5-9B VGMED raw at 512 tokens · 56/12574 unparsed, 0 at cap.

Qwen3.5-9B VGMED structured at 512 tokens · 4329/12574 unparsed, 78 at cap, 12496 format-valid.

### Output audit · Qwen3.5-9B · Occlusion-FullStep-GRPO

Recomputed 122,278 predictions from 56 shards and matched all 16 leaderboard rows including input identities, prediction digests, denominators and numerical values. Each table row below uses one structured output per question. Missing includes empty or ambiguous answer fields. Unrecognized means a unique nonempty value failed the original label or coordinate parser. The two columns sum to all unparsed outputs. The last column overlaps those totals.

| Task | Questions | Format valid | Missing | Unrecognized | Unparsed despite valid format |
|---|---:|---:|---:|---:|---:|
| DDI | 656 | 647 | 9 | 367 | 367 |
| MedThinkVQA | 720 | 719 | 1 | 719 | 719 |
| Fitzpatrick17k | 3,000 | 2,949 | 50 | 932 | 932 |
| SkinCon | 31,008 | 31,003 | 5 | 0 | 0 |
| IU-Xray | 607 | 607 | 0 | 0 | 0 |
| VGMED_Box | 12,574 | 12,472 | 102 | 12,472 | 12,472 |
| VGMED_Box_coords | 12,574 | 12,496 | 78 | 4,251 | 4,251 |

All unparsed responses count as errors. Voting diagnostics, when available, are reported by sample budget separately.

Across seven conditions, all 122,278 case and style pairs matched the same backbone’s zero-shot evaluation in prompt SHA-256 and actual input length. The input and label manifest hashes agree. The joint prompt digest is `6ec4a3cbf77a6441c16b44f1e6ab90e0c920a8b4bc2354afb4339cad4cf0b85d`.

## Occlusion-FullStep-GRPO compared with SFT-Only on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | SFT-Only | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 15.33 | 23.60 | +8.27 [+4.69, +11.76] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 4.68 | 11.11 | +6.43 [+0.63, +12.07] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 16.21 | 24.08 | +7.86 [+0.31, +15.30] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 10.42 | 10.42 | +0.00 [-13.04, +13.16] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 37.93 | 46.67 | +8.73 [+7.20, +10.30] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 37.93 | 46.67 | +8.73 [+7.20, +10.30] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 87.23 | 90.20 | +2.96 [-2.81, +9.17] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.64 | 99.10 | -0.54 [-1.24, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 64.41 | 51.40 | -13.01 [-14.09, -11.92] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.98 | 88.69 | -6.29 [-6.61, -5.96] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 66.88 | 55.23 | -11.65 [-12.72, -10.55] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 94.33 | 88.31 | -6.02 [-6.34, -5.67] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 36.54 | 25.41 | -11.13 [-15.80, -6.37] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 97.34 | 90.07 | -7.27 [-8.02, -6.52] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 184 | 0 | 0 | 0 | 0 | 0 | 1822 |
| all | absent | 29002 | 1820 | 1 | 5 | 0 | 0 | 0 | 27176 |
| seen | present | 1833 | 144 | 0 | 0 | 0 | 0 | 0 | 1689 |
| seen | absent | 22715 | 1363 | 1 | 5 | 0 | 0 | 0 | 21346 |
| unseen | present | 173 | 40 | 0 | 0 | 0 | 0 | 0 | 133 |
| unseen | absent | 6287 | 457 | 0 | 0 | 0 | 0 | 0 | 5830 |

On 29,002 negative annotations, the change in correct exclusions is -1,819 from switches between labels and -5 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | SFT-Only | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 54.05 | 59.36 | +5.31 [+2.96, +7.59] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 95.32 | 90.06 | -5.26 [-8.77, -2.20] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 49.29 | 51.63 | +2.34 [-3.14, +7.23] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 91.67 | 81.25 | -10.42 [-19.64, -2.22] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 70.27 | 75.50 | +5.23 [+3.70, +6.73] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 70.27 | 75.50 | +5.23 [+3.88, +6.59] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 42.22 | 39.58 | -2.64 [-4.58, -0.56] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 89.80 | 87.62 | -2.18 [-7.27, +2.77] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.46 | 98.56 | -0.90 [-1.77, -0.18] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 62.46 | 50.08 | -12.38 [-13.39, -11.37] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 94.33 | 88.18 | -6.15 [-6.47, -5.82] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 65.11 | 54.09 | -11.02 [-12.04, -10.00] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 93.73 | 87.90 | -5.83 [-6.16, -5.50] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 35.83 | 24.12 | -11.71 [-15.63, -7.81] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 96.48 | 89.18 | -7.30 [-8.03, -6.57] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 158 | 1 | 0 | 0 | 0 | 0 | 1847 |
| all | absent | 29002 | 1784 | 1 | 0 | 0 | 0 | 0 | 27217 |
| seen | present | 1833 | 127 | 1 | 0 | 0 | 0 | 0 | 1705 |
| seen | absent | 22715 | 1325 | 1 | 0 | 0 | 0 | 0 | 21389 |
| unseen | present | 173 | 31 | 0 | 0 | 0 | 0 | 0 | 142 |
| unseen | absent | 6287 | 459 | 0 | 0 | 0 | 0 | 0 | 5828 |

On 29,002 negative annotations, the change in correct exclusions is -1,783 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Occlusion-FullStep-GRPO compared with SFT-Only · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | SFT-Only % | Occlusion-FullStep-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 25.99 | 27.06 | +1.07 [+0.55, +1.61] |
| raw original | Mean IoU | 13.24 | 13.77 | +0.53 [+0.36, +0.68] |
| raw original | Acc at IoU ≥ 0.5 | 6.64 | 7.25 | +0.60 [+0.27, +0.93] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 24.22 | 25.46 | +1.23 [+0.73, +1.73] |
| raw explicit | Mean IoU | 12.32 | 12.79 | +0.47 [+0.32, +0.62] |
| raw explicit | Acc at IoU ≥ 0.5 | 5.36 | 5.67 | +0.31 [0.00, +0.62] |
| structured explicit | Pointing | 9.31 | 17.26 | +7.94 [+7.32, +8.57] |
| structured explicit | Mean IoU | 4.75 | 8.68 | +3.93 [+3.69, +4.17] |
| structured explicit | Acc at IoU ≥ 0.5 | 1.72 | 3.40 | +1.68 [+1.37, +1.99] |


## Occlusion-FullStep-GRPO compared with Outcome-GRPO on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | Outcome-GRPO | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 18.85 | 23.60 | +4.74 [+1.63, +7.87] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 7.60 | 11.11 | +3.51 [-1.70, +8.72] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 20.40 | 24.08 | +3.68 [-2.75, +9.91] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 12.50 | 10.42 | -2.08 [-13.21, +8.70] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 42.97 | 46.67 | +3.70 [+2.37, +5.07] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 42.97 | 46.67 | +3.70 [+2.36, +5.05] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.00 | 0.00 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.00 | 90.20 | +0.20 [-2.49, +3.29] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.28 | 99.10 | -0.18 [-0.56, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 59.50 | 51.40 | -8.10 [-8.82, -7.40] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 92.68 | 88.69 | -3.99 [-4.25, -3.73] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 62.28 | 55.23 | -7.06 [-7.76, -6.37] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 91.94 | 88.31 | -3.63 [-3.89, -3.36] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 32.79 | 25.41 | -7.38 [-10.46, -4.22] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 95.37 | 90.07 | -5.30 [-5.92, -4.69] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 86 | 6 | 0 | 0 | 0 | 0 | 1914 |
| all | absent | 29002 | 1175 | 22 | 4 | 0 | 1 | 0 | 27800 |
| seen | present | 1833 | 61 | 6 | 0 | 0 | 0 | 0 | 1766 |
| seen | absent | 22715 | 842 | 22 | 4 | 0 | 1 | 0 | 21846 |
| unseen | present | 173 | 25 | 0 | 0 | 0 | 0 | 0 | 148 |
| unseen | absent | 6287 | 333 | 0 | 0 | 0 | 0 | 0 | 5954 |

On 29,002 negative annotations, the change in correct exclusions is -1,153 from switches between labels and -4 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | Outcome-GRPO | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 59.07 | 59.36 | +0.29 [-0.63, +1.32] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 89.47 | 90.06 | +0.58 [+0.00, +1.90] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 51.95 | 51.63 | -0.31 [-2.17, +1.56] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 81.25 | 81.25 | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 75.00 | 75.50 | +0.50 [-0.20, +1.23] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 75.00 | 75.50 | +0.50 [-0.21, +1.23] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 40.42 | 39.58 | -0.83 [-2.50, +0.69] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.20 | 87.62 | -2.58 [-5.88, +0.00] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.10 | 98.56 | -0.54 [-1.25, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 58.01 | 50.08 | -7.93 [-8.63, -7.21] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 92.18 | 88.18 | -4.00 [-4.25, -3.74] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 61.18 | 54.09 | -7.10 [-7.79, -6.38] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 91.58 | 87.90 | -3.68 [-3.94, -3.40] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 30.50 | 24.12 | -6.37 [-9.02, -3.64] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 94.35 | 89.18 | -5.17 [-5.78, -4.58] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 76 | 7 | 0 | 0 | 0 | 0 | 1923 |
| all | absent | 29002 | 1179 | 19 | 0 | 0 | 0 | 0 | 27804 |
| seen | present | 1833 | 54 | 7 | 0 | 0 | 0 | 0 | 1772 |
| seen | absent | 22715 | 854 | 19 | 0 | 0 | 0 | 0 | 21842 |
| unseen | present | 173 | 22 | 0 | 0 | 0 | 0 | 0 | 151 |
| unseen | absent | 6287 | 325 | 0 | 0 | 0 | 0 | 0 | 5962 |

On 29,002 negative annotations, the change in correct exclusions is -1,160 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Occlusion-FullStep-GRPO compared with Outcome-GRPO · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | Outcome-GRPO % | Occlusion-FullStep-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 26.39 | 27.06 | +0.68 [+0.14, +1.19] |
| raw original | Mean IoU | 13.54 | 13.77 | +0.23 [+0.06, +0.39] |
| raw original | Acc at IoU ≥ 0.5 | 6.82 | 7.25 | +0.43 [+0.10, +0.75] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 25.97 | 25.46 | -0.51 [-1.04, +0.02] |
| raw explicit | Mean IoU | 13.36 | 12.79 | -0.57 [-0.72, -0.41] |
| raw explicit | Acc at IoU ≥ 0.5 | 6.09 | 5.67 | -0.42 [-0.75, -0.12] |
| structured explicit | Pointing | 17.18 | 17.26 | +0.08 [-0.51, +0.68] |
| structured explicit | Mean IoU | 8.82 | 8.68 | -0.13 [-0.35, +0.08] |
| structured explicit | Acc at IoU ≥ 0.5 | 3.51 | 3.40 | -0.11 [-0.44, +0.21] |


## Occlusion-FullStep-GRPO compared with Occlusion-VPMI-GRPO on Qwen3.5-9B

All score changes are in percentage points. Estimates are paired by input. The 95% percentile intervals use 10,000 resamples with seed 2027, with the same sampled units for both methods. The units are complete questions for MedThinkVQA, studies for IU-Xray, images for the dermatology classification datasets and 644 content groups for SkinCon. The estimates cover the empirical evaluation sets and exclude training randomness. Multiple comparisons are unadjusted. Unparsed outputs count as errors.

### Structured prompt

| Model | Dataset | Metric | Units | Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 32.62 | 23.60 | -9.03 [-12.86, -5.26] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 23.39 | 11.11 | -12.28 [-18.89, -5.76] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 29.82 | 24.08 | -5.74 [-12.89, +0.90] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 18.75 | 10.42 | -8.33 [-20.41, +2.44] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 57.10 | 46.67 | -10.43 [-12.03, -8.83] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 57.10 | 46.67 | -10.43 [-12.00, -8.87] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 0.83 | 0.00 | -0.83 [-1.53, -0.28] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.00 | 90.20 | +0.20 [-2.49, +3.29] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.28 | 99.10 | -0.18 [-0.56, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 54.50 | 51.40 | -3.10 [-4.00, -2.20] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 91.54 | 88.69 | -2.84 [-3.13, -2.55] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 57.50 | 55.23 | -2.27 [-3.13, -1.37] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 90.79 | 88.31 | -2.47 [-2.77, -2.17] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 27.97 | 25.41 | -2.56 [-5.39, +0.40] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 94.24 | 90.07 | -4.17 [-4.81, -3.52] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 76 | 4 | 0 | 4 | 0 | 85 | 1837 |
| all | absent | 29002 | 1058 | 13 | 4 | 225 | 1 | 149 | 27552 |
| seen | present | 1833 | 51 | 4 | 0 | 3 | 0 | 81 | 1694 |
| seen | absent | 22715 | 756 | 13 | 4 | 185 | 1 | 126 | 21630 |
| unseen | present | 173 | 25 | 0 | 0 | 1 | 0 | 4 | 143 |
| unseen | absent | 6287 | 302 | 0 | 0 | 40 | 0 | 23 | 5922 |

On 29,002 negative annotations, the change in correct exclusions is -1,045 from switches between labels and +221 from transitions involving an unparsed answer.

### Raw prompt

| Model | Dataset | Metric | Units | Occlusion-VPMI-GRPO | Occlusion-FullStep-GRPO | Change [95% interval] |
|---|---|---|---:|---:|---:|---:|
| Qwen3.5-9B | DDI | BAcc | 656 | 57.38 | 59.36 | +1.98 [+0.86, +3.11] |
| Qwen3.5-9B | DDI | Mal. Sens. | 656 | 90.64 | 90.06 | -0.58 [-1.88, +0.00] |
| Qwen3.5-9B | DDI-V-VI | BAcc | 207 | 49.84 | 51.63 | +1.79 [-1.32, +4.49] |
| Qwen3.5-9B | DDI-V-VI | Mal. Sens. | 207 | 83.33 | 81.25 | -2.08 [-7.14, +0.00] |
| Qwen3.5-9B | Fitzpatrick17k | Acc | 3000 | 72.57 | 75.50 | +2.93 [+1.97, +3.90] |
| Qwen3.5-9B | Fitzpatrick17k | BAcc | 3000 | 72.57 | 75.50 | +2.93 [+1.98, +3.88] |
| Qwen3.5-9B | MedThinkVQA | Acc | 720 | 39.31 | 39.58 | +0.28 [-1.39, +1.94] |
| Qwen3.5-9B | IU-Xray | Pos F1 | 338 | 90.20 | 87.62 | -2.58 [-6.07, +0.00] |
| Qwen3.5-9B | IU-Xray | Neg. Spec. | 338 | 99.10 | 98.56 | -0.54 [-1.24, +0.00] |
| Qwen3.5-9B | SkinCon all | Pos F1 | 644 | 57.60 | 50.08 | -7.52 [-8.22, -6.81] |
| Qwen3.5-9B | SkinCon all | Neg. Spec. | 644 | 92.10 | 88.18 | -3.92 [-4.17, -3.67] |
| Qwen3.5-9B | SkinCon seen | Pos F1 | 644 | 60.80 | 54.09 | -6.71 [-7.39, -6.01] |
| Qwen3.5-9B | SkinCon seen | Neg. Spec. | 644 | 91.51 | 87.90 | -3.61 [-3.86, -3.34] |
| Qwen3.5-9B | SkinCon unseen | Pos F1 | 644 | 30.16 | 24.12 | -6.04 [-8.60, -3.36] |
| Qwen3.5-9B | SkinCon unseen | Neg. Spec. | 644 | 94.24 | 89.18 | -5.06 [-5.65, -4.48] |

SkinCon counts below pair the same image and concept across both methods. Rows use the reference annotation. A and P stand for absent and present. X means an unparsed answer. Arrows go from the first method to the second.

| Subset | Truth | N | A → P | P → A | A → X | X → A | P → X | X → P | Unchanged |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| all | present | 2006 | 82 | 5 | 0 | 0 | 0 | 0 | 1919 |
| all | absent | 29002 | 1149 | 12 | 0 | 0 | 0 | 0 | 27841 |
| seen | present | 1833 | 60 | 5 | 0 | 0 | 0 | 0 | 1768 |
| seen | absent | 22715 | 831 | 12 | 0 | 0 | 0 | 0 | 21872 |
| unseen | present | 173 | 22 | 0 | 0 | 0 | 0 | 0 | 151 |
| unseen | absent | 6287 | 318 | 0 | 0 | 0 | 0 | 0 | 5969 |

On 29,002 negative annotations, the change in correct exclusions is -1,137 from switches between labels and +0 from transitions involving an unparsed answer.

### VGMED · Occlusion-FullStep-GRPO compared with Occlusion-VPMI-GRPO · Qwen3.5-9B

All 12,574 localized questions enter the comparison. The paired bootstrap resamples 12,252 image paths and keeps repeated queries from the same image together. Changes are in percentage points with 95% percentile intervals from 10,000 draws, seed 2027. Malformed or missing boxes receive zero. The explicit coordinate condition is exploratory.

| Prompt | Endpoint | Occlusion-VPMI-GRPO % | Occlusion-FullStep-GRPO % | Change [95% interval] |
|---|---|---:|---:|---:|
| raw original | Pointing | 26.67 | 27.06 | +0.40 [-0.14, +0.92] |
| raw original | Mean IoU | 13.90 | 13.77 | -0.13 [-0.29, +0.03] |
| raw original | Acc at IoU ≥ 0.5 | 7.09 | 7.25 | +0.16 [-0.16, +0.48] |
| structured original | Pointing | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Mean IoU | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| structured original | Acc at IoU ≥ 0.5 | 0.00 | 0.00 | 0.00 [0.00, 0.00] |
| raw explicit | Pointing | 26.31 | 25.46 | -0.85 [-1.34, -0.36] |
| raw explicit | Mean IoU | 13.63 | 12.79 | -0.84 [-0.99, -0.69] |
| raw explicit | Acc at IoU ≥ 0.5 | 6.26 | 5.67 | -0.59 [-0.90, -0.28] |
| structured explicit | Pointing | 22.25 | 17.26 | -4.99 [-5.67, -4.33] |
| structured explicit | Mean IoU | 11.17 | 8.68 | -2.48 [-2.72, -2.25] |
| structured explicit | Acc at IoU ≥ 0.5 | 4.64 | 3.40 | -1.24 [-1.59, -0.88] |


### Paired structured answers · Occlusion-FullStep-GRPO versus Outcome-GRPO

This post hoc check uses the same set of questions for each arm. The subset with two readable answers depends on the model outputs. Changes on this subset use the same image-group bootstrap as the primary analysis. It cannot estimate how the models would respond with a different token budget.

| Evaluation | Arm | Invalid | Length stops | Invalid at limit | Invalid on positives | Invalid on negatives | Positive F1 upper bound % | Specificity upper bound % |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| full | Outcome-GRPO | 0 | 0 | 0 | 0 | 0 | 59.50 | 92.68 |
| full | Occlusion-FullStep-GRPO | 5 | 5 | 5 | 0 | 5 | 51.44 | 88.71 |
| restricted | Outcome-GRPO | 0 | 0 | 0 | 0 | 0 | 59.59 | 92.80 |
| restricted | Occlusion-FullStep-GRPO | 5 | 5 | 5 | 0 | 5 | 51.36 | 88.87 |

The two bounds credit all invalid answers as correct for that arm. The primary scores continue to count them as errors. Only the following differences are conditional on having two valid binary answers.

| Evaluation | Both parsed | Image groups | Positive F1 change [95% interval], pp | Specificity change [95% interval], pp |
|---|---:|---:|---:|---:|
| full | 31,003/31,008 | 644 | -8.07 [-8.79, -7.38] | -3.98 [-4.24, -3.72] |
| restricted | 28,891/28,896 | 600 | -8.23 [-8.96, -7.53] | -3.93 [-4.20, -3.67] |


### Fixed-response reward diagnostic · q9_fullstep_open_v1

The applied range was **full**. Re-evaluated 5,120 stored responses from 640 training prompts at 20 non-final checkpoints. The two calculations below share all original and gray reference likelihoods. They differ only in which sampled tokens are scored and receive a standardized advantage. The applied range reconciles with the recorded update means and counts for both signs. The body range produced a nonzero standardized advantage in 483/640 groups and the range including concept and status did so in 626/640.

| Range | Claimed sign | Spans | Mean log difference | Mean absolute difference | Absolute difference ≤ 0.00001 | Agree with label | Negative advantage among agreeing spans | Mean standardized advantage among agreeing spans |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| body | positive | 7,754 | 0.324016 | 0.347191 | 5,489 | 1,380 | 356/1,380 | -0.01371 |
| body | negative | 435 | 0.00505387 | 0.00519351 | 358 | 154 | 44/154 | -0.03292 |
| full | positive | 7,754 | 13.7645 | 13.9909 | 0 | 1,380 | 713/1,380 | -0.07981 |
| full | negative | 435 | 1.40521 | 1.70876 | 2 | 154 | 128/154 | -0.43611 |

There were 1,548 exact name matches to explicit observations in the training annotations and 0 parsed observations without a usable token range. Agreement uses only an explicitly recorded matching sign after exact case-folded name matching. Unknown concepts do not enter these agreement counts. The mechanism check covers the training queues saved for restart and does not measure generalization. The table uses the standardized step signal before adding the outcome term or applying its weight. The descriptive 0.00001 cutoff has no effect on training.

#### Concentration of the local signal

This secondary diagnostic followed a rise in the positive mean near update 1,200 of the body run. Within each row, select the largest 1% of absolute differences, rounding the count up and preserving input order for ties. The two shares use exactly the same observations. The first divides their total magnitude by that of all raw scores in the row. The second repeats this calculation after the per-prompt standardization across both signs. A dash denotes a zero denominator. Neither share measures the total gradient.

| Range | Sign | Median absolute | Maximum absolute | Above 0.1 | Selected | Raw share % | Standardized share % |
|---|---|---:|---:|---:|---:|---:|---:|
| body | positive | 4.76837e-07 | 23.8648 | 900/7,754 | 78 | 25.480 | 4.946 |
| body | negative | 5.96046e-07 | 1.17685 | 3/435 | 5 | 99.074 | 9.926 |
| full | positive | 5.70681 | 115.098 | 7,666/7,754 | 78 | 5.549 | 1.594 |
| full | negative | 0.107532 | 29.3727 | 225/435 | 5 | 17.539 | 2.818 |

#### Changes in phrasing during training

Each row is a single saved batch of 32 prompts with eight answers each. A queue saved at step t supplies the next update. Template counts match the SFT phrasing for the generated concept and sign, ignoring case and outer whitespace after HTML unescaping. Annotation support counts exact name and sign matches. Some findings have no annotation. A change in phrasing or a higher difference in log probabilities does not establish a more accurate finding. Medians and threshold counts use the applied range.

| Update | Positive N | Template | Supported | Median absolute | Above 0.1 | Negative N | Template | Supported | Median absolute | Above 0.1 |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 4 | 465 | 465 | 216 | 2.036 | 446 | 37 | 37 | 9 | 0.1002 | 19 |
| 187 | 447 | 447 | 159 | 3.272 | 437 | 0 | 0 | 0 | – | 0 |
| 201 | 423 | 423 | 197 | 2.882 | 415 | 32 | 32 | 4 | 0.1767 | 25 |
| 400 | 413 | 413 | 109 | 3.806 | 409 | 31 | 31 | 16 | 0.006692 | 6 |
| 401 | 388 | 388 | 100 | 4.491 | 384 | 24 | 24 | 13 | 0.04603 | 8 |
| 596 | 396 | 396 | 93 | 4.045 | 394 | 19 | 19 | 8 | 0.0599 | 8 |
| 601 | 391 | 391 | 125 | 3.469 | 384 | 45 | 45 | 9 | 0.1703 | 25 |
| 750 | 410 | 407 | 81 | 4.76 | 403 | 0 | 0 | 0 | – | 0 |
| 801 | 370 | 368 | 44 | 6.948 | 364 | 4 | 4 | 0 | 0.1722 | 3 |
| 951 | 379 | 372 | 43 | 9.1 | 377 | 9 | 9 | 0 | 0.1216 | 6 |
| 1001 | 353 | 344 | 41 | 8.817 | 351 | 53 | 53 | 34 | 0.0116 | 19 |
| 1138 | 386 | 369 | 21 | 9.967 | 382 | 32 | 32 | 17 | 0.01068 | 7 |
| 1201 | 387 | 328 | 37 | 12.25 | 382 | 12 | 12 | 0 | 0.2246 | 10 |
| 1337 | 381 | 325 | 25 | 17.52 | 380 | 17 | 17 | 9 | 0.07696 | 6 |
| 1401 | 416 | 357 | 7 | 17.98 | 415 | 14 | 14 | 7 | 0.4309 | 13 |
| 1532 | 334 | 283 | 15 | 20.51 | 334 | 23 | 23 | 12 | 0.01675 | 7 |
| 1601 | 375 | 315 | 15 | 20.59 | 375 | 0 | 0 | 0 | – | 0 |
| 1728 | 344 | 290 | 13 | 23.77 | 342 | 41 | 41 | 16 | 1.464 | 24 |
| 1801 | 344 | 283 | 23 | 26.18 | 342 | 26 | 25 | 0 | 4.991 | 26 |
| 1925 | 352 | 265 | 16 | 29.54 | 350 | 16 | 16 | 0 | 6.719 | 13 |
