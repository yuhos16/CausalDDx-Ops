# TASK-017 · Counterfactual binding at fixed prompts

## Fixed comparisons · 2026-12-20T07:25:24Z

[Feedback 018](../FEEDBACK/018_phase1_core_priority_pause_t014_dispatch_t017.md) and the [study plan](../TASKS/017_phase1_cfbind_core_method_lock.md) specify six new runs with seed 2027. Earlier clinical results informed the study design. All new comparisons are exploratory. No held-out labels enter training, calibration, hyperparameter selection or stopping. All runs retain the previous training order, frozen SFT reference and frozen editor. No transfer inference or external service is part of this study.

Our working hypothesis is that a direct gradient through both edited inputs changes the decoder response at fixed text. A scalar reward also updates shared model weights through the policy gradient. The earlier crossover intervals alone cannot identify a training mechanism.

Use the existing support cache and the 0.25 information floor on unmatched concepts in the three annotated training sources. Keep Derm1M at 1.0. Reduce a failing training cutoff by 0.125 per attempt to a minimum of zero, refitting only that cell against its frozen counterpart on the original temperature grid. Report any resulting tradeoff with the false-reward threshold. The binding term uses margin 0.50 and squared placebo drift weight 0.50. The intact score is detached.

| Run | Binding weight | Scalar weight | Updates |
| --- | ---: | ---: | ---: |
| q9_cfbind_v1 | 0.15 | 0.0 | 600 |
| mg4_cfbind_v1 | 0.15 | 0.0 | 600 |
| q9_cfbind_hybrid_v1 | 0.15 | 0.1 | 600 |
| mg4_cfbind_hybrid_v1 | 0.15 | 0.1 | 600 |
| q9_cvc_enh_f015_v1 | 0.0 | 0.15 | 600 |
| mg4_cvc_enh_f015_v1 | 0.0 | 0.15 | 600 |

Each run receives seven clinical panels under two fixed prompts, with a separate retry diagnostic. Use 10,000 paired cluster draws, including direct binding versus scalar comparisons. Audit fixed-input visual effects, input sources, inversion, claim precision, calibration drift and template diversity. There is no automatic selection or transfer restart.

The earlier reader receipt is 8b3142861665d06d778649736813587f06d44540de13860c95fcada6dd753ab5. The original 65 manuscript files passed the exact check. All 1,933 previous ledger rows are unchanged at SHA-256 d8a45a948939a4fc8d88b8ea056502c30d55bb062b2d83713b7daa7a35fb1b34.

## Sign train-only calibration and record the false-reward tradeoff · 2026-12-20T07:26:48Z

The two 78,012-query training caches reproduced the strict fits. Only the MedGemma Derm7pt present cell needed a lower cutoff. Its mean supported first credit rose from 0.013937 to 0.265912. The positive-reward rate for contradicted first claims rose from 18.176% to 59.727%, exceeding the earlier 25% limit. This tradeoff follows the prespecified viability rule. It is a training calibration statistic, distinct from a clinical false-positive rate. No other cell changed. [Details](TASK-017_cfbind_core.md).

## Verify six launch configurations and decoder gradients · 2026-12-20T07:28:49Z

The CPU suite passed 120 focused checks, including an independent reconstruction of the binding loss, signed gradient directions, the detached intact score, frozen edits, duplicate weights and zero-pair rank participation. All 600 prompt batches on each backbone match both historical controls. Each run uses 19,200 prompt groups and 153,600 responses. [Details](TASK-017_cfbind_core.md).

## Start q9_cfbind_v1 · 2026-12-20T07:29:21Z

The 70-hour guard registered q9_cfbind_v1 at 2026-12-20T07:29:19.204199+00:00 with registered training source 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. The launch revision is 003fb1209d5004cc7631ce9937c6dbd8a827cd8c. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.15. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=3 elapsed=0.054h · 2026-12-20T07:33:14Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 80.99%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,339 tokens. Mean update time was 18.73 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).

## Register clinical estimates and 32 paired policy contrasts · 2026-12-20T07:34:34Z

Each new policy will be measured on the seven locked clinical panels. Each response is scored at its first answer. We report the raw and structured prompts and the separate structured closed-label retry. Structured first answers are primary on these retrospective panels. The prior [clinical protocol](TASK-013_clinical_protocol.md) defines cluster resampling, handling of invalid responses and stratification. Every signed difference below is left minus right, with a marginal 95% percentile interval from 10,000 paired draws at seed 2027. No contrast changes the deployed model or the final paper tables. The historical policies are internal references. For the two direct contrasts we subtract the new scalar arm from the binding arm, holding the calibration, training seed and ontology rule fixed. [Details](TASK-017_cfbind_core.md).

## q9_cfbind_v1 step=114 elapsed=0.529h · 2026-12-20T08:01:43Z

Verified 114 optimizer updates and 29,184 sampled responses. Mean training accuracy was 77.70%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,732,473 tokens. Mean update time was 15.46 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING. [Details](TASK-017_cfbind_core.md).
