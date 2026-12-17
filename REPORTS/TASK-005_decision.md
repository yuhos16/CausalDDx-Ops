# TASK-005 · Qwen meets the parsing target and improves Joint with mixed clinical results

## Qwen meets the parsing target and improves Joint with mixed clinical results · 2026-12-17T06:10:56Z

The 2027 Qwen comparison is mixed. Joint improved from 162 with Outcome and 189 with v3 to 218 of 395. Melanoma recall increased to 62.38%. Balanced accuracy rose 3.53 points against Outcome and fell 2.49 against v3. Checklist F1 fell 4.22 points against Outcome. True-present coverage remains 70/699, against 222 and 63. The TASK-005 condition of clean gains over both controls is unmet. Hold the two removal experiments. Continue MedGemma, both development-calibrated TTS curves and the explicitly requested paired seeds.

| Panel | Measure | Outcome % | v3 % | v4 % | vs Outcome pp | vs v3 pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | bacc | 57.20 | 63.22 | 60.73 | +3.53 | -2.49 |
| Derm7pt | macro_f1 | 55.76 | 61.41 | 58.18 | +2.43 | -3.23 |
| Derm7pt | mal_sens | 60.40 | 56.44 | 62.38 | +1.98 | +5.94 |
| Derm7pt_findings | pos_f1 | 61.98 | 57.31 | 57.75 | -4.22 | +0.44 |
| Derm7pt_findings | neg_spec | 89.21 | 93.71 | 93.42 | +4.21 | -0.29 |
| SkinCon | pos_f1 | 62.85 | 62.18 | 62.85 | +0.01 | +0.67 |
| SkinCon_unseen | pos_f1 | 28.28 | 31.63 | 29.01 | +0.73 | -2.62 |
| DDI | bacc | 64.85 | 62.75 | 64.95 | +0.10 | +2.20 |
| DDI | mal_sens | 71.35 | 69.01 | 67.84 | -3.51 | -1.17 |
| DDI-V-VI | mal_sens | 58.33 | 54.17 | 50.00 | -8.33 | -4.17 |
| Fitzpatrick17k | bacc | 77.67 | 78.93 | 78.27 | +0.60 | -0.67 |
| MedThinkVQA | acc | 43.33 | 45.14 | 45.14 | +1.81 | +0.00 |
| IU-Xray | pos_f1 | 86.02 | 86.02 | 86.02 | +0.00 | +0.00 |

The 24 missed malignant V–VI lesions among 48 compare with 20 for Outcome and 22 for v3. The change in V–VI sensitivity versus Outcome was −8.33 points with a paired 95% interval of [−20.00, +2.50]. All 39,151 first structured questions parsed. No closed retries were necessary. Confidence intervals for other measures appear in the [matched report](TASK-005_matched.md). These are descriptive benchmark comparisons.

The charged reward balanced on the v4 training stream (0.0114 truthful mean gap). However, 565/2,019 contradicted positive claims earned a positive reward versus 647/2,737 after rescoring v3. SkinCon accounted for 428 of these 565 errors. The reward threshold was fitted only on v3 receipts and remains unchanged. The controller's assumption of complete recovery does not hold on this seed.

Independent replay verified the 56 generated shards, 78,302 primary responses, 395 diagnosis traces and all 25 new rows. The original 578 rows remain byte-identical. The current CSV SHA-256 is 6b4fa6c09546685a629eca85146833fa118bce4f340fab183cbf939c691ea292.

## Hold the two additional seed pairs for the domain gate · 2026-12-17T07:10:14Z

Controller update ca00062 arrived during MedGemma v4 training. The model, clinical evaluation and both development and test TTS jobs will finish as scheduled. I stopped only the waiting shell for the extra seeds at 07:06 UTC. It had not launched a model or written predictions. The requested matched 2028 and 2029 pairs are now held until TASK-006 selects the policy.

The Stage A fit will use only archived v3 training receipts. Each stratum will be evaluated on v3 and v4 training responses with the selected values fixed. An infeasible hard gate locks v4 without further tuning. A passing gate permits one controlled 2027 Qwen check before the final choice. The historical CSV prefix, editors, SFT and Outcome endpoints remain fixed.

For clarity, the matched first 200 steps on MedGemma contained 281 repeated mentions in the archived v3 stream and 60 in v4. The former is the matched-prefix count. The larger historical total refers to a longer training horizon. For TTS the supplementary audit at code bf87297 distinguishes changes among tied leaders from those choosing a lower-count label. It does not change any selected weight.

## Confirm v4 and both removals after controller review · 2026-12-17T10:55:13Z

Reviewed [FEEDBACK/006](../FEEDBACK/006_confirm_v4_lock_3seed_and_ablations.md) at 7d0494a. The controller confirmed Branch 2 and explicitly authorized both matched 2027 Qwen removals immediately after the three paired streams. The domain gate, v4 coefficients, test-time weights and training endpoints remain frozen. We will report sensitivity and exact changes on the 48 malignant DDI V–VI cases for each seed.

The check for unread guidance returned code 44 after all 78,302 responses had been generated for Outcome 2028. The completed guard was reused. Scoring and paired evidence checks succeeded and the next policy started. No rollout or clinical answer was regenerated. This review pause remains in the GPU trace.

After the full ledger and cost checks, a CPU-only analysis of saved responses will summarize evidence contrasts, DDI V–VI missed malignancies and MedGemma unseen false positives in aggregate. Annotated findings and generated explanations have different evidentiary status. A reference answer on MedThinkVQA alone cannot establish the correctness of a claimed visual finding.

## Flag the reversal in 2028 Derm7pt accuracy and recurring V–VI misses · 2026-12-17T12:49:46Z

The 2028 pair changes the interpretation of the 2027 diagnostic gain. Derm7pt balanced accuracy increased by 3.53 points for 2027 but fell by 2.66 for 2028. The increase in checklist specificity, decline in checklist F1 and decline in DDI V–VI malignant sensitivity have repeated in both pairs observed so far. The third pair is in progress. No aggregate claim is locked from these two streams.

| Seed | Derm7pt BAcc | Melanoma recall | Checklist F1 | Checklist specificity | SkinCon F1 | DDI BAcc | V–VI malignant recall | Fitz BAcc | MedThink accuracy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2027 | +3.53 | +1.98 | -4.22 | +4.21 | +0.01 | +0.10 | -8.33 | +0.60 | +1.81 |
| 2028 | -2.66 | -3.96 | -4.60 | +4.07 | -0.52 | +0.19 | -14.58 | +0.60 | +0.56 |

These are paired percentage point differences from the same-seed Outcome comparison. In 2028 the number of Joint responses rose from 156 to 213 while positive criteria covered in free diagnostic traces fell from 207 to 71 of 699. The two endpoints measure different properties.

| Seed | TP Outcome / 48 | TP v4 / 48 | New FN | Recovered FN | I–IV recall change in pp | Change in V–VI minus I–IV gap in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 2027 | 28 | 24 | 6 | 2 | -1.63 | -6.71 |
| 2028 | 30 | 23 | 8 | 1 | -3.25 | -11.33 |

All of these misses were explicit benign predictions. The same 48 malignant V–VI cases occur in both streams. They cannot be counted as 96 independent examples. The complete three-pair report will include recurring versus seed-specific transitions and paired intervals. See the [per-pair replays](TASK-005_matched.md). The calibration and schedule remain fixed.

## Open the two v4 removals after freezing all three seed pairs · 2026-12-17T16:12:55Z

The three paired streams are frozen. Following explicit authorization in FEEDBACK/006, we are starting the two removals on the locked v4 method. Both use the matched prompts, seed 2027, 600 updates, the locked SFT adapter and editor, and the same pooled coefficients and repeat rule.

The first removal disables both the faithfulness gate and the direct-answer flip reward. It cannot identify separate effects for those two components. The second removes the clinical risk penalty only. Neither removal enters the three-seed comparison or changes the decision on calibration.
