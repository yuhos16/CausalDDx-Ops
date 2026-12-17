# TASK-005 · Verify the training-only input path and both v3 receipt streams

## Verify the training-only input path and both v3 receipt streams · 2026-12-17T04:07:01Z

The receipt profiler verified both v3 training hashes. The environment wrapper had reset the Python path and corpus selection. Passing the environment after the guard fixed both errors. No optimizer or evaluation was started before validation.

~~~text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/v4/probe.py", line 1, in <module>
    from audit_acl_claims import *
ModuleNotFoundError: No module named 'audit_acl_claims'
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/v4/probe.py", line 3, in <module>
    data=indices()
         ^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_claims.py", line 96, in indices
    original, ann = truth_rows()
                    ^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_cvc_signal.py", line 44, in truth_rows
    assert len(rows) == 56351
AssertionError
~~~

## Pass both polarity gates on the two v3 training streams · 2026-12-17T04:12:06Z

Both backbones passed. Under the actual repeated-concept penalty, truthful present and absent means were +0.39983 and +0.40015 for Qwen and +0.28474 and +0.27122 for MedGemma. The ground truth comes only from the 56,351-prompt training split. All 4,800 rank receipts matched their archived hashes and training orders. No clinical evaluation or development scores entered the fit.

| Backbone | Delta + | Tau + | Delta − | Tau − | Claims | Extra concepts | Unlabeled |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| qwen3_5_9b | 0.328125 | 1.0 | 0.890625 | 5.0 | 251450 | 71 | 84595 |
| medgemma_4b | 0.765625 | 0.5 | 1.546875 | 1.875 | 273252 | 11801 | 105861 |

The v3 receipts store tanh of the signed consensus margin divided by 1.5. All entries were invertible. Applying 1.5 times the inverse hyperbolic tangent and mapping back matched every reward to within 1e-12. The signed margin is the minimum of the frozen editor shift and the two frozen SFT support terms. For each polarity we searched positive midpoints at 1/32 intervals up to 3, with temperatures from 0.125 through 6 at 0.125 intervals. The objective minimizes squared deviations from +0.40 and the squared polarity gaps across three views. Every view must have a truthful mean gap no larger than 0.05, a contradicted mean strictly below −0.15 and fewer than 25 percent of errors receiving positive credit.

| Backbone | View | Claim | True count | True mean | False count | False mean | Rewarded errors | Rewarded error % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| qwen3_5_9b | first | present | 72324 | +0.40030 | 2737 | -0.33484 | 647 | 23.639 |
| qwen3_5_9b | first | absent | 86376 | +0.40021 | 5375 | -0.18323 | 687 | 12.781 |
| qwen3_5_9b | all | present | 72362 | +0.40048 | 2737 | -0.33484 | 647 | 23.639 |
| qwen3_5_9b | all | absent | 86381 | +0.40020 | 5375 | -0.18323 | 687 | 12.781 |
| qwen3_5_9b | paid | present | 72362 | +0.39983 | 2737 | -0.33484 | 647 | 23.639 |
| qwen3_5_9b | paid | absent | 86381 | +0.40015 | 5375 | -0.18323 | 687 | 12.781 |
| medgemma_4b | first | present | 69891 | +0.29829 | 4524 | -0.39119 | 992 | 21.927 |
| medgemma_4b | first | absent | 76943 | +0.34768 | 6646 | -0.37538 | 1362 | 20.494 |
| medgemma_4b | all | present | 71098 | +0.30717 | 4547 | -0.39381 | 992 | 21.817 |
| medgemma_4b | all | absent | 84571 | +0.35426 | 7175 | -0.36021 | 1583 | 22.063 |
| medgemma_4b | paid | present | 71098 | +0.28474 | 4547 | -0.39174 | 992 | 21.817 |
| medgemma_4b | paid | absent | 84571 | +0.27122 | 7175 | -0.38456 | 1362 | 18.983 |

First counts only the first instance of a concept. All shows each occurrence with its calibrated margin score before penalties. Paid uses −0.5 on every subsequent mention regardless of polarity. Means describe the CVC reward before normalization. Unknown claims stay outside the labeled means. Historical keys used the original HTML-decoded and case-folded hashes. New responses also normalize Unicode and collapse internal whitespace. Repetitions cannot supply the diagnosis-flip key. Local credit uses the unchanged positive scale 0.25 divided by population SD plus 0.25, with zero subtraction. The gate is an in-sample training check. Actual subsequent policy claims require a new audit.

q9 calibrated file SHA-256 de2a08278787e1d6b53b79d4fa2306b96ec6c5c8f8b715c14dea256bb3c3b844. Receipt digest df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91.

mg4 calibrated file SHA-256 6fb926d126d0a3d24f4785af20d3dff520d6d11e28b9c5f52dba199068534b74. Receipt digest 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c.

The 2027 generation stream and the 600-step prompt schedule remain unchanged. Seeds 2028 and 2029 share the schedule and adapter. Their random draws occupy disjoint seed ranges to avoid overlapping child draws within eight-way vLLM sampling. The user expressly requested this paired seed replication. Both ablations remain conditional on evidence for clean Qwen gains.
