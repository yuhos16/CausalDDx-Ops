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

## Recover the clinical evaluation wrapper without restarting its eight active workers · 2026-12-16T08:04:05Z

The terminal reported exit 143 for the clinical evaluation shell without any associated stderr or Python traceback. The external 10-second sampler separately returned 0 after 08:01:55 UTC and was restarted at 08:03:25. The independent 1-second stream covers that interval. At 08:03:33 all eight VLLM engines were still active on devices 0–7, the original inference parent was reparented to PID 1 and its status file retained RUNNING. The SFT checkpoint at step 2643 is intact.

The original workers will finish their unique shards under a replacement deadline monitor. Then the same manifest will be resumed under the normal guard, which skips recorded predictions and fills only missing pairs. A successful new guard and complete scoring replay are required before publication or transition. No original exit status will be inferred from the presence of predictions. There is no outstanding action for the controller.


Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Eight active workers verified and original deadline monitor restored · 2026-12-16T08:04:59Z

The original inference process and all eight separate workers are producing predictions. At 08:04:25 UTC all 16,286 responses outside SkinCon were present, with zero unconstrained structured parse errors. A monitoring helper initially failed before attaching.

```text
Traceback (most recent call last):
  File "<stdin>", line 15, in <module>
AttributeError: module 'os' has no attribute 'pidfd_open'
```

The replacement checks the original process identity and absolute deadline using /proc, with the original start time retained. Parent exit codes are kept distinct from subsequent guarded replays. Future policy launches use an isolated process group with a finite exit receipt. All generated records and checks remain local pending whole-panel replay.


Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Reconcile 48 completed clinical shards on CPU before final scoring · 2026-12-16T08:07:51Z

The six complete panels passed a label-free preflight on all eight ranks. This compares the revision and adapter digest, input hash, exact prompt specification, source identifiers, both answer styles and uniqueness. The same check will run on the complete panel before a model is allocated on recovery. Any missing predictions still require inference.

Two helper imports initially resolved an unrelated installed package with the same name. Their complete errors were as follows.

```text
Traceback:
../miniconda3/envs/verl/lib/python3.12/importlib/__init__.py:90: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
tests/test_acl_resume.py:6: in <module>
    from scripts import eval_zeroshot as runner
E   ImportError: cannot import name 'eval_zeroshot' from 'scripts' (/225045038/verl/scripts/__init__.py)

Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/acl/check_clinical.py", line 5, in <module>
    from scripts.eval_zeroshot import clinical_complete
ModuleNotFoundError: No module named 'scripts.eval_zeroshot'
```

The corrected helpers prepend the specific repository scripts directory. The original-cohort test suite now passes 291 checks. The six-panel replay returned zero in the ACL environment. No production inference code, prompt, prediction or dataset was changed by the errors.


Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Start q9_sft_acl_v1 clinical evaluation · 2026-12-16T08:10:51Z

All eight evaluation ranks are launching for qwen3_5_9b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_sft_acl_v1. Adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd.

Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Verify q9_sft_acl_v1 clinical endpoints · 2026-12-16T08:11:00Z

The Qwen3.5-9B SFT-Only evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 19.24 | 11.81 | 17.08 | 37.62 | – | – |
| Derm7pt official_test_diagnosis | structured | 70.89 | 44.28 | 44.54 | 53.47 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 70.89 | 44.28 | 44.54 | 53.47 | – | – |
| Derm7pt official_test_checklist | raw | 81.41 | – | 41.79 | – | 96.85 | 49.31 |
| Derm7pt official_test_checklist | structured | 81.41 | – | 40.58 | – | 97.53 | 47.87 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.41 | – | 40.58 | – | 97.53 | 47.87 |
| SkinCon test_content_grouped | raw | 93.30 | – | 33.25 | – | 94.03 | 61.53 |
| SkinCon test_content_grouped | structured | 93.60 | – | 33.63 | – | 94.42 | 62.30 |
| SkinCon test_content_grouped | structured-closed-retry | 93.60 | – | 33.63 | – | 94.42 | 62.30 |
| DDI full_ood_656 | raw | 40.85 | 50.35 | 45.37 | 70.18 | – | – |
| DDI V-VI | raw | 35.75 | 44.36 | 42.31 | 60.42 | – | – |
| DDI full_ood_656 | structured | 50.91 | 59.23 | 50.32 | 76.61 | – | – |
| DDI V-VI | structured | 46.86 | 55.23 | 45.80 | 70.83 | – | – |
| DDI full_ood_656 | structured-closed-retry | 50.91 | 59.23 | 50.32 | 76.61 | – | – |
| DDI V-VI | structured-closed-retry | 46.86 | 55.23 | 45.80 | 70.83 | – | – |
| Fitzpatrick17k ood_3k | raw | 66.43 | 66.43 | 71.43 | 61.07 | – | – |
| Fitzpatrick17k ood_3k | structured | 74.77 | 74.77 | 74.76 | 73.07 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 74.77 | 74.77 | 74.76 | 73.07 | – | – |
| MedThinkVQA test | raw | 8.89 | – | – | – | – | – |
| MedThinkVQA test | structured | 42.64 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 42.64 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.73 | – | 99.46 | 85.11 |
| IU-Xray test_explicit | structured | 98.02 | – | 57.44 | – | 100.00 | 86.67 |
| IU-Xray test_explicit | structured-closed-retry | 98.02 | – | 57.44 | – | 100.00 | 86.67 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. The scored data remain under /225045038/CausalDDx/outputs/q9_sft_acl_v1_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 131 | 40 | 0 | 282 | 203 | 0 | 76.61 | 41.86 |
| I–II | 208 | 39 | 10 | 0 | 97 | 62 | 0 | 79.59 | 38.99 |
| III–IV | 241 | 58 | 16 | 0 | 89 | 78 | 0 | 78.38 | 46.71 |
| V–VI | 207 | 34 | 14 | 0 | 96 | 63 | 0 | 70.83 | 39.62 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Start q9_outcome_acl_v2 clinical evaluation · 2026-12-16T09:59:13Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_outcome_acl_v2. Adapter SHA-256 is 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000600`.

## Verify q9_outcome_acl_v2 clinical endpoints · 2026-12-16T10:11:46Z

The Qwen3.5-9B Outcome-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 21.27 | 9.56 | 14.98 | 9.90 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.94 | 57.20 | 55.76 | 60.40 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.94 | 57.20 | 55.59 | 60.40 | – | – |
| Derm7pt official_test_checklist | raw | 81.12 | – | 53.94 | – | 88.00 | 61.95 |
| Derm7pt official_test_checklist | structured | 81.63 | – | 53.16 | – | 89.21 | 61.98 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.63 | – | 53.16 | – | 89.21 | 61.98 |
| SkinCon test_content_grouped | raw | 93.37 | – | 33.26 | – | 94.04 | 62.00 |
| SkinCon test_content_grouped | structured | 93.67 | – | 33.95 | – | 94.42 | 62.85 |
| SkinCon test_content_grouped | structured-closed-retry | 93.67 | – | 33.95 | – | 94.42 | 62.85 |
| DDI full_ood_656 | raw | 58.54 | 62.49 | 57.79 | 70.76 | – | – |
| DDI V-VI | raw | 54.59 | 54.44 | 52.94 | 54.17 | – | – |
| DDI full_ood_656 | structured | 61.74 | 64.85 | 59.29 | 71.35 | – | – |
| DDI V-VI | structured | 59.42 | 59.04 | 54.67 | 58.33 | – | – |
| DDI full_ood_656 | structured-closed-retry | 61.74 | 64.85 | 59.29 | 71.35 | – | – |
| DDI V-VI | structured-closed-retry | 59.42 | 59.04 | 54.67 | 58.33 | – | – |
| Fitzpatrick17k ood_3k | raw | 75.63 | 75.63 | 76.75 | 67.20 | – | – |
| Fitzpatrick17k ood_3k | structured | 77.67 | 77.67 | 77.54 | 70.20 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 77.67 | 77.67 | 77.54 | 70.20 | – | – |
| MedThinkVQA test | raw | 5.28 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.33 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.33 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 58.29 | – | 99.64 | 87.23 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e. The scored data remain under /225045038/CausalDDx/outputs/q9_outcome_acl_v2_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 122 | 49 | 0 | 202 | 283 | 0 | 71.35 | 58.35 |
| I–II | 208 | 37 | 12 | 0 | 81 | 78 | 0 | 75.51 | 49.06 |
| III–IV | 241 | 57 | 17 | 0 | 57 | 110 | 0 | 77.03 | 65.87 |
| V–VI | 207 | 28 | 20 | 0 | 64 | 95 | 0 | 58.33 | 59.75 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000600`.

## Start q9_cvc_acl_v3 clinical evaluation · 2026-12-16T13:04:07Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_acl_v3. Adapter SHA-256 is 3ebf2671219eebb18104c9629ace0033a275aec22f45b5dcece66c0fd9f132c4.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Verify q9_cvc_acl_v3 clinical endpoints · 2026-12-16T13:16:58Z

The Qwen3.5-9B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 9.11 | 4.02 | 7.10 | 2.97 | – | – |
| Derm7pt official_test_diagnosis | structured | 75.95 | 63.22 | 61.41 | 56.44 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 75.95 | 63.22 | 61.41 | 56.44 | – | – |
| Derm7pt official_test_checklist | raw | 81.99 | – | 48.88 | – | 92.98 | 58.15 |
| Derm7pt official_test_checklist | structured | 82.06 | – | 48.07 | – | 93.71 | 57.31 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.06 | – | 48.07 | – | 93.71 | 57.31 |
| SkinCon test_content_grouped | raw | 93.17 | – | 34.68 | – | 93.76 | 61.59 |
| SkinCon test_content_grouped | structured | 93.41 | – | 34.12 | – | 94.08 | 62.18 |
| SkinCon test_content_grouped | structured-closed-retry | 93.41 | – | 34.12 | – | 94.08 | 62.18 |
| DDI full_ood_656 | raw | 54.57 | 59.81 | 54.22 | 70.76 | – | – |
| DDI V-VI | raw | 50.72 | 51.20 | 49.02 | 52.08 | – | – |
| DDI full_ood_656 | structured | 59.76 | 62.75 | 57.34 | 69.01 | – | – |
| DDI V-VI | structured | 58.94 | 57.27 | 53.64 | 54.17 | – | – |
| DDI full_ood_656 | structured-closed-retry | 59.76 | 62.75 | 57.34 | 69.01 | – | – |
| DDI V-VI | structured-closed-retry | 58.94 | 57.27 | 53.64 | 54.17 | – | – |
| Fitzpatrick17k ood_3k | raw | 76.07 | 76.07 | 77.27 | 70.27 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.93 | 78.93 | 78.84 | 72.47 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.93 | 78.93 | 78.84 | 72.47 | – | – |
| MedThinkVQA test | raw | 1.67 | – | – | – | – | – |
| MedThinkVQA test | structured | 45.14 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 45.14 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 3ebf2671219eebb18104c9629ace0033a275aec22f45b5dcece66c0fd9f132c4. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_acl_v3_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 118 | 53 | 0 | 211 | 274 | 0 | 69.01 | 56.49 |
| I–II | 208 | 37 | 12 | 0 | 88 | 71 | 0 | 75.51 | 44.65 |
| III–IV | 241 | 55 | 19 | 0 | 60 | 107 | 0 | 74.32 | 64.07 |
| V–VI | 207 | 26 | 22 | 0 | 63 | 96 | 0 | 54.17 | 60.38 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Start q9_occlusion_acl_v2 clinical evaluation · 2026-12-16T14:37:59Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_occlusion_acl_v2. Adapter SHA-256 is 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000600`.

## Verify q9_occlusion_acl_v2 clinical endpoints · 2026-12-16T14:50:49Z

The Qwen3.5-9B Occlusion-VPMI-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 26.84 | 10.96 | 15.50 | 11.88 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.43 | 58.30 | 57.49 | 63.37 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.68 | 58.50 | 57.63 | 64.36 | – | – |
| Derm7pt official_test_checklist | raw | 79.64 | – | 61.54 | – | 81.80 | 64.52 |
| Derm7pt official_test_checklist | structured | 79.93 | – | 62.16 | – | 82.09 | 64.94 |
| Derm7pt official_test_checklist | structured-closed-retry | 79.93 | – | 62.16 | – | 82.09 | 64.94 |
| SkinCon test_content_grouped | raw | 91.66 | – | 30.15 | – | 91.96 | 57.52 |
| SkinCon test_content_grouped | structured | 91.77 | – | 30.60 | – | 92.08 | 57.85 |
| SkinCon test_content_grouped | structured-closed-retry | 91.77 | – | 30.60 | – | 92.08 | 57.85 |
| DDI full_ood_656 | raw | 56.10 | 61.22 | 55.05 | 71.93 | – | – |
| DDI V-VI | raw | 53.62 | 55.99 | 51.27 | 60.42 | – | – |
| DDI full_ood_656 | structured | 62.20 | 63.26 | 58.97 | 65.50 | – | – |
| DDI V-VI | structured | 60.39 | 56.03 | 53.63 | 47.92 | – | – |
| DDI full_ood_656 | structured-closed-retry | 62.20 | 63.26 | 58.97 | 65.50 | – | – |
| DDI V-VI | structured-closed-retry | 60.39 | 56.03 | 53.63 | 47.92 | – | – |
| Fitzpatrick17k ood_3k | raw | 76.47 | 76.47 | 77.03 | 69.07 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.70 | 76.70 | 76.53 | 68.07 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.70 | 76.70 | 76.53 | 68.07 | – | – |
| MedThinkVQA test | raw | 3.47 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.03 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.03 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 61.09 | – | 99.46 | 88.66 |
| IU-Xray test_explicit | structured | 98.02 | – | 58.29 | – | 99.64 | 87.23 |
| IU-Xray test_explicit | structured-closed-retry | 98.02 | – | 58.29 | – | 99.64 | 87.23 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3. The scored data remain under /225045038/CausalDDx/outputs/q9_occlusion_acl_v2_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 112 | 59 | 0 | 189 | 296 | 0 | 65.50 | 61.03 |
| I–II | 208 | 34 | 15 | 0 | 77 | 82 | 0 | 69.39 | 51.57 |
| III–IV | 241 | 55 | 19 | 0 | 55 | 112 | 0 | 74.32 | 67.07 |
| V–VI | 207 | 23 | 25 | 0 | 57 | 102 | 0 | 47.92 | 64.15 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000600`.

## Start q9_cvc_no_gate_flip_acl_v3 clinical evaluation · 2026-12-16T16:26:55Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_no_gate_flip_acl_v3. Adapter SHA-256 is 4e249e6ce95a76a36bcf4112d41d8fefab1806ecb9e5aa3e82e1fd6fe0065e8f.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000600`.

## Verify q9_cvc_no_gate_flip_acl_v3 clinical endpoints · 2026-12-16T16:39:53Z

The Qwen3.5-9B CVC w/o Faithfulness Gating and r_flip 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 10.63 | 5.19 | 9.12 | 4.95 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.68 | 58.67 | 57.79 | 58.42 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.68 | 58.67 | 57.79 | 58.42 | – | – |
| Derm7pt official_test_checklist | raw | 81.74 | – | 51.06 | – | 91.72 | 59.11 |
| Derm7pt official_test_checklist | structured | 81.74 | – | 49.33 | – | 92.55 | 57.95 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.74 | – | 49.33 | – | 92.55 | 57.95 |
| SkinCon test_content_grouped | raw | 93.48 | – | 33.61 | – | 94.13 | 62.50 |
| SkinCon test_content_grouped | structured | 93.71 | – | 34.06 | – | 94.43 | 63.11 |
| SkinCon test_content_grouped | structured-closed-retry | 93.71 | – | 34.06 | – | 94.43 | 63.11 |
| DDI full_ood_656 | raw | 57.47 | 61.01 | 57.64 | 68.42 | – | – |
| DDI V-VI | raw | 51.69 | 51.83 | 51.62 | 52.08 | – | – |
| DDI full_ood_656 | structured | 62.80 | 64.62 | 59.85 | 68.42 | – | – |
| DDI V-VI | structured | 61.35 | 58.12 | 55.15 | 52.08 | – | – |
| DDI full_ood_656 | structured-closed-retry | 62.80 | 64.62 | 59.85 | 68.42 | – | – |
| DDI V-VI | structured-closed-retry | 61.35 | 58.12 | 55.15 | 52.08 | – | – |
| Fitzpatrick17k ood_3k | raw | 74.67 | 74.67 | 76.38 | 65.87 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.67 | 78.67 | 78.54 | 71.00 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.67 | 78.67 | 78.54 | 71.00 | – | – |
| MedThinkVQA test | raw | 2.92 | – | – | – | – | – |
| MedThinkVQA test | structured | 43.61 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 43.61 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.19 | – | 58.79 | – | 99.64 | 88.42 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 4e249e6ce95a76a36bcf4112d41d8fefab1806ecb9e5aa3e82e1fd6fe0065e8f. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_no_gate_flip_acl_v3_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 117 | 54 | 0 | 190 | 295 | 0 | 68.42 | 60.82 |
| I–II | 208 | 35 | 14 | 0 | 86 | 73 | 0 | 71.43 | 45.91 |
| III–IV | 241 | 57 | 17 | 0 | 47 | 120 | 0 | 77.03 | 71.86 |
| V–VI | 207 | 25 | 23 | 0 | 57 | 102 | 0 | 52.08 | 64.15 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000600`.

## Start q9_cvc_no_risk_acl_v3 clinical evaluation · 2026-12-16T18:20:43Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_cvc_no_risk_acl_v3. Adapter SHA-256 is d677a9e931d391bffb22e58915475e947b73dc4fc89f938674fcbed4e256dec8.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000600`.

## Verify q9_cvc_no_risk_acl_v3 clinical endpoints · 2026-12-16T18:33:40Z

The Qwen3.5-9B CVC w/o Clinical Risk Penalty 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 7.59 | 3.36 | 6.05 | 1.98 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.94 | 61.56 | 57.98 | 58.42 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.94 | 61.56 | 57.98 | 58.42 | – | – |
| Derm7pt official_test_checklist | raw | 81.30 | – | 49.04 | – | 91.24 | 58.41 |
| Derm7pt official_test_checklist | structured | 81.99 | – | 49.48 | – | 92.40 | 58.98 |
| Derm7pt official_test_checklist | structured-closed-retry | 81.99 | – | 49.48 | – | 92.40 | 58.98 |
| SkinCon test_content_grouped | raw | 93.09 | – | 34.21 | – | 93.65 | 61.39 |
| SkinCon test_content_grouped | structured | 93.34 | – | 34.18 | – | 93.97 | 62.06 |
| SkinCon test_content_grouped | structured-closed-retry | 93.34 | – | 34.18 | – | 93.97 | 62.06 |
| DDI full_ood_656 | raw | 53.51 | 59.09 | 53.94 | 70.76 | – | – |
| DDI V-VI | raw | 49.76 | 52.75 | 50.02 | 58.33 | – | – |
| DDI full_ood_656 | structured | 59.76 | 62.37 | 57.21 | 67.84 | – | – |
| DDI V-VI | structured | 58.45 | 56.23 | 52.91 | 52.08 | – | – |
| DDI full_ood_656 | structured-closed-retry | 59.76 | 62.37 | 57.21 | 67.84 | – | – |
| DDI V-VI | structured-closed-retry | 58.45 | 56.23 | 52.91 | 52.08 | – | – |
| Fitzpatrick17k ood_3k | raw | 74.87 | 74.87 | 76.93 | 68.20 | – | – |
| Fitzpatrick17k ood_3k | structured | 78.70 | 78.70 | 78.59 | 71.47 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 78.70 | 78.70 | 78.59 | 71.47 | – | – |
| MedThinkVQA test | raw | 1.81 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.44 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.44 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is d677a9e931d391bffb22e58915475e947b73dc4fc89f938674fcbed4e256dec8. The scored data remain under /225045038/CausalDDx/outputs/q9_cvc_no_risk_acl_v3_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 116 | 55 | 0 | 209 | 276 | 0 | 67.84 | 56.91 |
| I–II | 208 | 36 | 13 | 0 | 87 | 72 | 0 | 73.47 | 45.28 |
| III–IV | 241 | 55 | 19 | 0 | 59 | 108 | 0 | 74.32 | 64.67 |
| V–VI | 207 | 25 | 23 | 0 | 63 | 96 | 0 | 52.08 | 60.38 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000600`.

## Start q9_valor_acl_v2 clinical evaluation · 2026-12-16T19:46:05Z

All eight evaluation ranks are launching for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_q9_valor_acl_v2. Adapter SHA-256 is f1501422015c8e3f03ef6fdedb3260d9e903f24642d1ab4fc5097d814cc5fe31.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000600`.

## Verify q9_valor_acl_v2 clinical endpoints · 2026-12-16T19:58:54Z

The Qwen3.5-9B VALOR (DermLIP) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 20.51 | 7.82 | 11.56 | 3.96 | – | – |
| Derm7pt official_test_diagnosis | structured | 74.43 | 63.82 | 59.76 | 63.37 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 74.43 | 63.82 | 59.58 | 63.37 | – | – |
| Derm7pt official_test_checklist | raw | 82.13 | – | 54.88 | – | 90.17 | 62.29 |
| Derm7pt official_test_checklist | structured | 82.57 | – | 55.49 | – | 90.80 | 62.81 |
| Derm7pt official_test_checklist | structured-closed-retry | 82.57 | – | 55.49 | – | 90.80 | 62.81 |
| SkinCon test_content_grouped | raw | 93.52 | – | 31.96 | – | 94.24 | 62.40 |
| SkinCon test_content_grouped | structured | 93.68 | – | 31.86 | – | 94.42 | 62.89 |
| SkinCon test_content_grouped | structured-closed-retry | 93.68 | – | 31.86 | – | 94.42 | 62.89 |
| DDI full_ood_656 | raw | 62.50 | 64.04 | 60.01 | 67.25 | – | – |
| DDI V-VI | raw | 57.00 | 52.38 | 51.47 | 43.75 | – | – |
| DDI full_ood_656 | structured | 63.87 | 64.40 | 60.37 | 65.50 | – | – |
| DDI V-VI | structured | 58.45 | 53.32 | 51.37 | 43.75 | – | – |
| DDI full_ood_656 | structured-closed-retry | 63.87 | 64.40 | 60.37 | 65.50 | – | – |
| DDI V-VI | structured-closed-retry | 58.45 | 53.32 | 51.37 | 43.75 | – | – |
| Fitzpatrick17k ood_3k | raw | 75.70 | 75.70 | 76.17 | 67.13 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.13 | 76.13 | 75.91 | 66.53 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.13 | 76.13 | 75.91 | 66.53 | – | – |
| MedThinkVQA test | raw | 3.06 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.31 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.31 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 98.02 | – | 57.76 | – | 99.64 | 87.23 |
| IU-Xray test_explicit | structured | 97.86 | – | 57.26 | – | 99.64 | 86.02 |
| IU-Xray test_explicit | structured-closed-retry | 97.86 | – | 57.26 | – | 99.64 | 86.02 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 1 | 395 | 0.25 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is f1501422015c8e3f03ef6fdedb3260d9e903f24642d1ab4fc5097d814cc5fe31. The scored data remain under /225045038/CausalDDx/outputs/q9_valor_acl_v2_eval/qwen3_5_9b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 1 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 112 | 59 | 0 | 178 | 307 | 0 | 65.50 | 63.30 |
| I–II | 208 | 34 | 15 | 0 | 71 | 88 | 0 | 69.39 | 55.35 |
| III–IV | 241 | 57 | 17 | 0 | 48 | 119 | 0 | 77.03 | 71.26 |
| V–VI | 207 | 21 | 27 | 0 | 59 | 100 | 0 | 43.75 | 62.89 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000600`.

## Start mg4_sft_acl_v2 clinical evaluation · 2026-12-16T22:38:58Z

All eight evaluation ranks are launching for medgemma_4b at the 2,643-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_sft_acl_v2. Adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535.

## Verify mg4_sft_acl_v2 clinical endpoints · 2026-12-16T22:52:54Z

The MedGemma-4B SFT-Only evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 1.77 | 4.12 | 4.35 | 0.00 | – | – |
| Derm7pt official_test_diagnosis | structured | 64.05 | 43.96 | 38.13 | 22.77 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 64.05 | 43.96 | 38.13 | 22.77 | – | – |
| Derm7pt official_test_checklist | raw | 78.26 | – | 40.48 | – | 92.55 | 45.61 |
| Derm7pt official_test_checklist | structured | 79.57 | – | 41.18 | – | 93.56 | 48.59 |
| Derm7pt official_test_checklist | structured-closed-retry | 79.57 | – | 41.18 | – | 93.56 | 48.59 |
| SkinCon test_content_grouped | raw | 92.48 | – | 27.89 | – | 93.16 | 58.74 |
| SkinCon test_content_grouped | structured | 91.75 | – | 25.32 | – | 92.35 | 56.60 |
| SkinCon test_content_grouped | structured-closed-retry | 91.75 | – | 25.32 | – | 92.35 | 56.60 |
| DDI full_ood_656 | raw | 49.70 | 36.45 | 43.73 | 8.77 | – | – |
| DDI V-VI | raw | 39.13 | 29.11 | 39.57 | 10.42 | – | – |
| DDI full_ood_656 | structured | 61.28 | 59.24 | 56.67 | 54.97 | – | – |
| DDI V-VI | structured | 59.90 | 57.90 | 54.38 | 54.17 | – | – |
| DDI full_ood_656 | structured-closed-retry | 61.28 | 59.24 | 56.67 | 54.97 | – | – |
| DDI V-VI | structured-closed-retry | 59.90 | 57.90 | 54.38 | 54.17 | – | – |
| Fitzpatrick17k ood_3k | raw | 38.60 | 38.60 | 39.53 | 8.87 | – | – |
| Fitzpatrick17k ood_3k | structured | 72.37 | 72.37 | 72.33 | 68.53 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 72.37 | 72.37 | 72.33 | 68.53 | – | – |
| MedThinkVQA test | raw | 29.03 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.17 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.17 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.53 | – | 54.95 | – | 99.28 | 84.21 |
| IU-Xray test_explicit | structured | 97.69 | – | 55.51 | – | 99.46 | 85.11 |
| IU-Xray test_explicit | structured-closed-retry | 97.69 | – | 55.51 | – | 99.46 | 85.11 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. The scored data remain under /225045038/CausalDDx/outputs/mg4_sft_acl_v2_eval/medgemma_4b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 94 | 77 | 0 | 177 | 308 | 0 | 54.97 | 63.51 |
| I–II | 208 | 21 | 28 | 0 | 48 | 111 | 0 | 42.86 | 69.81 |
| III–IV | 241 | 47 | 27 | 0 | 68 | 99 | 0 | 63.51 | 59.28 |
| V–VI | 207 | 26 | 22 | 0 | 61 | 98 | 0 | 54.17 | 61.64 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

## Start mg4_outcome_acl_v2 clinical evaluation · 2026-12-17T00:03:37Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_outcome_acl_v2. Adapter SHA-256 is 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000600`.

## Verify mg4_outcome_acl_v2 clinical endpoints · 2026-12-17T00:17:35Z

The MedGemma-4B Outcome-GRPO 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 0.76 | 1.65 | 2.88 | 1.98 | – | – |
| Derm7pt official_test_diagnosis | structured | 69.62 | 55.62 | 54.40 | 52.48 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 69.62 | 55.62 | 54.40 | 52.48 | – | – |
| Derm7pt official_test_checklist | raw | 79.49 | – | 47.82 | – | 88.82 | 56.15 |
| Derm7pt official_test_checklist | structured | 80.00 | – | 44.60 | – | 91.19 | 54.26 |
| Derm7pt official_test_checklist | structured-closed-retry | 80.00 | – | 44.60 | – | 91.19 | 54.26 |
| SkinCon test_content_grouped | raw | 92.15 | – | 28.58 | – | 92.71 | 58.12 |
| SkinCon test_content_grouped | structured | 92.85 | – | 29.01 | – | 93.55 | 59.97 |
| SkinCon test_content_grouped | structured-closed-retry | 92.85 | – | 29.01 | – | 93.55 | 59.97 |
| DDI full_ood_656 | raw | 57.77 | 45.32 | 52.40 | 19.30 | – | – |
| DDI V-VI | raw | 54.11 | 43.22 | 52.49 | 22.92 | – | – |
| DDI full_ood_656 | structured | 66.16 | 61.97 | 60.30 | 53.22 | – | – |
| DDI V-VI | structured | 64.25 | 54.91 | 54.19 | 37.50 | – | – |
| DDI full_ood_656 | structured-closed-retry | 66.16 | 61.97 | 60.30 | 53.22 | – | – |
| DDI V-VI | structured-closed-retry | 64.25 | 54.91 | 54.19 | 37.50 | – | – |
| Fitzpatrick17k ood_3k | raw | 54.73 | 54.73 | 57.21 | 29.93 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.77 | 76.77 | 76.52 | 66.47 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.77 | 76.77 | 76.52 | 66.47 | – | – |
| MedThinkVQA test | raw | 18.89 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.31 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.31 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.98 | – | 99.10 | 85.71 |
| IU-Xray test_explicit | structured | 97.36 | – | 54.19 | – | 99.10 | 83.33 |
| IU-Xray test_explicit | structured-closed-retry | 97.36 | – | 54.19 | – | 99.10 | 83.33 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2. The scored data remain under /225045038/CausalDDx/outputs/mg4_outcome_acl_v2_eval/medgemma_4b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 91 | 80 | 0 | 142 | 343 | 0 | 53.22 | 70.72 |
| I–II | 208 | 24 | 25 | 0 | 47 | 112 | 0 | 48.98 | 70.44 |
| III–IV | 241 | 49 | 25 | 0 | 51 | 116 | 0 | 66.22 | 69.46 |
| V–VI | 207 | 18 | 30 | 0 | 44 | 115 | 0 | 37.50 | 72.33 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000600`.

## Start mg4_cvc_acl_v3 clinical evaluation · 2026-12-17T01:54:11Z

All eight evaluation ranks are launching for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will have explicit false negatives and invalid predictions listed separately.

The 70-hour guard is d7_clinical_mg4_cvc_acl_v3. Adapter SHA-256 is 1dcb5fd4efd595091dcf646702f2bdb675cdcc6b0d9a403e270c9c69b9a3bfaa.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.

## Verify mg4_cvc_acl_v3 clinical endpoints · 2026-12-17T02:08:08Z

The MedGemma-4B CausalDDx (CVC-GRPO) 600 evaluation verified 78,302 generated responses, 56 shards and 24 score rows. All structured unparsed rates are below 1%.

### Clinical results in percent

| Task | Prompt or budget | Acc | BAcc | Macro F1 | Melanoma or malignant sensitivity | Negative specificity | Positive F1 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt official_test_diagnosis | raw | 1.27 | 2.04 | 3.75 | 3.96 | – | – |
| Derm7pt official_test_diagnosis | structured | 68.10 | 60.03 | 55.39 | 51.49 | – | – |
| Derm7pt official_test_diagnosis | structured-closed-retry | 68.10 | 60.03 | 55.39 | 51.49 | – | – |
| Derm7pt official_test_checklist | raw | 79.31 | – | 45.06 | – | 90.76 | 52.65 |
| Derm7pt official_test_checklist | structured | 79.89 | – | 43.27 | – | 92.35 | 51.99 |
| Derm7pt official_test_checklist | structured-closed-retry | 79.89 | – | 43.27 | – | 92.35 | 51.99 |
| SkinCon test_content_grouped | raw | 90.87 | – | 28.54 | – | 91.16 | 55.13 |
| SkinCon test_content_grouped | structured | 90.09 | – | 27.68 | – | 90.37 | 52.90 |
| SkinCon test_content_grouped | structured-closed-retry | 90.09 | – | 27.68 | – | 90.37 | 52.90 |
| DDI full_ood_656 | raw | 63.72 | 47.07 | 50.90 | 12.28 | – | – |
| DDI V-VI | raw | 62.32 | 44.93 | 49.77 | 12.50 | – | – |
| DDI full_ood_656 | structured | 66.77 | 63.71 | 61.53 | 57.31 | – | – |
| DDI V-VI | structured | 66.18 | 56.17 | 55.62 | 37.50 | – | – |
| DDI full_ood_656 | structured-closed-retry | 66.77 | 63.71 | 61.53 | 57.31 | – | – |
| DDI V-VI | structured-closed-retry | 66.18 | 56.17 | 55.62 | 37.50 | – | – |
| Fitzpatrick17k ood_3k | raw | 51.90 | 51.90 | 51.55 | 21.00 | – | – |
| Fitzpatrick17k ood_3k | structured | 76.70 | 76.70 | 76.48 | 67.13 | – | – |
| Fitzpatrick17k ood_3k | structured-closed-retry | 76.70 | 76.70 | 76.48 | 67.13 | – | – |
| MedThinkVQA test | raw | 17.36 | – | – | – | – | – |
| MedThinkVQA test | structured | 44.72 | – | – | – | – | – |
| MedThinkVQA test | structured-closed-retry | 44.72 | – | – | – | – | – |
| IU-Xray test_explicit | raw | 97.69 | – | 55.52 | – | 99.28 | 85.42 |
| IU-Xray test_explicit | structured | 97.69 | – | 55.05 | – | 99.46 | 85.11 |
| IU-Xray test_explicit | structured-closed-retry | 97.69 | – | 55.05 | – | 99.46 | 85.11 |

### Unconstrained structured decoding

| Dataset | Unparsed | Total | Unparsed % |
| --- | ---: | ---: | ---: |
| Derm7pt | 0 | 395 | 0.00 |
| Derm7pt_findings | 0 | 2765 | 0.00 |
| SkinCon | 0 | 31008 | 0.00 |
| DDI | 0 | 656 | 0.00 |
| Fitzpatrick17k | 0 | 3000 | 0.00 |
| MedThinkVQA | 0 | 720 | 0.00 |
| IU-Xray | 0 | 607 | 0.00 |
| DDI-V-VI | 0 | 207 | 0.00 |

Unparsed responses remain in the denominator. The Derm7pt diagnosis metric uses melanoma as the sensitivity endpoint. Its seven explicit criteria are evaluated separately. IU-Xray includes only explicitly mentioned findings. Shared patient identities are unavailable. The adapter digest is 1dcb5fd4efd595091dcf646702f2bdb675cdcc6b0d9a403e270c9c69b9a3bfaa. The scored data remain under /225045038/CausalDDx/outputs/mg4_cvc_acl_v3_eval/medgemma_4b on the server.

The primary structured result scores the first generated trace with every invalid response counted as an error. In a separate condition the model made 0 additional constrained, image-conditioned label decisions after a failed parse. Answer validity in the latter condition is guaranteed by its vocabulary. No new reasoning trace was credited. The denominator is unchanged.

### DDI first-pass decisions by skin tone

| Group | N | TP | Explicit FN | Invalid positive | FP | TN | Invalid negative | Sensitivity % | Specificity % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 656 | 98 | 73 | 0 | 145 | 340 | 0 | 57.31 | 70.10 |
| I–II | 208 | 25 | 24 | 0 | 52 | 107 | 0 | 51.02 | 67.30 |
| III–IV | 241 | 55 | 19 | 0 | 53 | 114 | 0 | 74.32 | 68.26 |
| V–VI | 207 | 18 | 30 | 0 | 40 | 119 | 0 | 37.50 | 74.84 |

Invalid responses are recorded separately. They reduce recall in the corresponding class. An explicit false negative is a malignant case assigned the benign label. The 207 V–VI cases form the prespecified subgroup. The two other strata are descriptive.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.
