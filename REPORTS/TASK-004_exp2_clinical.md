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
