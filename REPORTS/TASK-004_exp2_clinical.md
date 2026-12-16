# TASK-004 · Start q9_sft_acl_v1 clinical evaluation

## Start q9_sft_acl_v1 clinical evaluation · 2026-12-16T07:57:59Z

All eight evaluation ranks are launching for qwen3_5_9b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_sft_acl_v1. Adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd.

Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Flag lower balanced accuracy despite complete SFT formatting on Derm7pt and DDI · 2026-12-16T08:01:13Z

All eight diagnosis shards on Derm7pt and DDI are complete. The frozen scoring script found no unparsed first structured answers on either dataset. All 395 Derm7pt traces and 656 DDI traces contain observations, a differential and a valid answer. No direct retry was needed. The other tasks are still running. The public CSV will receive the jointly verified rows after all seven datasets finish.

The Qwen3.5-9B SFT endpoint has 70.89% Derm7pt accuracy versus 50.13% at zero shot. Balanced accuracy fell from 52.00% to 44.28%, and melanoma sensitivity fell from 72.28% to 53.47%. Nevus accounted for 287 of 395 SFT answers, with zero predictions of seborrheic keratosis. The 341 retained training diagnoses contain 199 nevus and 14 seborrheic keratosis cases. The class counts clarify the divergence between overall and balanced accuracy.

| Diagnosis | Reference | Zero-shot predicted | Zero-shot correct | SFT predicted | SFT correct |
| --- | ---: | ---: | ---: | ---: | ---: |
| Basal cell carcinoma | 16 | 40 | 10 | 20 | 8 |
| Melanoma | 101 | 164 | 73 | 76 | 54 |
| Nevus | 219 | 113 | 97 | 287 | 209 |
| Other | 40 | 5 | 5 | 12 | 9 |
| Seborrheic keratosis | 19 | 38 | 13 | 0 | 0 |

DDI balanced accuracy was 59.23% and malignant sensitivity was 76.61%. In the 207 V–VI cases those rates were 55.23% and 70.83%. The 697-item validation token loss was 0.20256 at its minimum on update 800 and 0.29309 at update 2,643. The common terminal adapter remains fixed. No test thresholds, prompts, weights or training samples are being changed in response to these results.


Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.
