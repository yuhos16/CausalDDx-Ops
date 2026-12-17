# TASK-004 · Specify the independent Derm7pt diagnosis trace audit

## Specify the independent Derm7pt diagnosis trace audit · 2026-12-16T10:40:59Z

The pilot evidence imbalance motivates an exploratory check of whether diagnostic reasoning expresses supported findings. It will run on CPU only after the language endpoints of each family have been frozen. The case index maps 395 diagnoses to 2,765 checklist labels. The guard verified the mapping. All 320 tests passed in each of the four cohort settings.

The [analysis plan](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#secondary-evidence-audit-on-diagnosis-prompts) uses first-pass diagnosis traces, counts each criterion once and compares to independent annotations. It reports false assertions alongside the coverage of supported findings. Three distinct supported findings correspond to the training template. The audit checks agreement with independently elicited binary predictions separately. Its confidence intervals use stratified paired case resampling. These are secondary tag-level measures. They cannot establish the validity of free-text statements or the causal basis for a decision. No additional inference, training or model selection is involved.

## Recovered the diagnosis audit publication after a transient GitHub error · 2026-12-16T10:41:17Z

The first attempt to publish the diagnosis audit protocol received an empty response from GitHub. The retry used a fresh rebase and push. I verified the committed protocol on origin/main and resynchronized both repositories. The active CVC run continued without interruption.

~~~
fatal: unable to access 'https://github.com/yuhos16/CausalDDx-Ops.git/': Empty reply from server
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/acl/milestone.py", line 80, in <module>
    milestone(None if a.run=='-' else a.run,a.title,sys.stdin.read(),status=a.status,guarded=not a.no_guard,tag=a.tag,phase=a.phase)
  File "/225045038/.causalddx-local/session/acl/milestone.py", line 76, in milestone
    push(paths,kind+' TASK-004: '+title)
  File "/225045038/.causalddx-local/session/acl/milestone.py", line 21, in push
    subprocess.run([os.environ['LOCAL']+'/safepush','[executor] '+msg],check=True)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/subprocess.py", line 571, in run
    raise CalledProcessError(retcode, process.args,
subprocess.CalledProcessError: Command '['/225045038/.causalddx-local/session/safepush', '[executor] checkpoint TASK-004: Specify the independent Derm7pt diagnosis trace audit']' returned non-zero exit status 128.
~~~

## Derm7pt diagnosis trace audit for q9 · 2026-12-16T20:33:33Z

The qwen3_5_9b CVC policy asserted 984 correct distinct findings out of 2,765 possible in the 395 first-pass Derm7pt diagnosis traces. The difference against Outcome-GRPO was +1.81 [+0.69, +2.93] percentage points with a 95% paired interval. The joint diagnosis and three-finding difference was +6.84 [+1.77, +12.15] points.

This exploratory analysis was specified after the two CVC pilots. Its clinical inputs are the previously frozen endpoints. It has no role in selecting a model. Each case has seven criteria. The denominator for positive coverage is the 699 annotated positives. False present per negative uses all 2,066 negative criteria. Repeating a claim earns no additional credit. An explicit conflict within a trace earns none. The last column requires the correct diagnosis, a complete trace, at least three distinct supported findings and no unknown, conflicting, malformed or contradicted claims. All rates are percentages.

| Arm | Cases with claims | Supported / 2,765 | Positive coverage | False present per negative | Joint / 395 |
| --- | ---: | ---: | ---: | ---: | ---: |
| sft | 395 | 31.93 | 19.46 | 1.79 | 35.44 |
| outcome | 395 | 33.78 | 31.76 | 4.84 | 41.01 |
| occlusion | 36 | 0.76 | 2.29 | 0.68 | 0.00 |
| cvc | 395 | 35.59 | 9.01 | 1.69 | 47.85 |
| valor | 395 | 14.43 | 30.76 | 18.78 | 0.00 |
| vgrefine | 395 | 31.65 | 18.31 | 1.69 | 35.19 |
| cvc_no_gate_flip | 395 | 36.89 | 11.44 | 2.27 | 51.39 |
| cvc_no_risk | 395 | 35.48 | 11.16 | 1.65 | 47.09 |

The next two error fractions condition on unambiguous expressed findings. A denominator of zero indicates no assertion of that polarity. Checklist agreement compares these assertions to separately elicited binary answers. An invalid binary answer counts as disagreement. Agreement can coexist with a shared label error. Unknowns count distinct names within each case. No prose receives a correctness judgment.

| Arm | False / present | False / absent | Unknown | Conflicts | Duplicates | Malformed tags | Checklist agreement % | Wrong agreements |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sft | 37/173 | 265/1012 | 0 | 0 | 0 | 0 | 95.78 | 274 |
| outcome | 100/322 | 151/863 | 0 | 0 | 0 | 0 | 93.59 | 206 |
| occlusion | 14/30 | 1/6 | 1088 | 0 | 1 | 43 | 88.89 | 12 |
| cvc | 35/98 | 165/1086 | 1 | 0 | 0 | 0 | 97.80 | 183 |
| valor | 388/603 | 3/187 | 395 | 0 | 0 | 0 | 45.44 | 58 |
| vgrefine | 35/163 | 275/1022 | 0 | 0 | 0 | 0 | 95.78 | 278 |
| cvc_no_gate_flip | 47/127 | 118/1058 | 0 | 0 | 0 | 0 | 98.14 | 156 |
| cvc_no_risk | 34/112 | 169/1072 | 1 | 0 | 0 | 0 | 98.23 | 191 |

Differences below are in percentage points with 95% percentile intervals from 10,000 paired draws within diagnostic strata, seed 2027. Lower false-present rates are preferable. Intervals omit training variation and have no multiplicity correction.

| CVC minus arm | Supported | Positive coverage | False present per negative | Joint |
| --- | ---: | ---: | ---: | ---: |
| sft | +3.65 [+2.71, +4.59] | -10.44 [-12.92, -7.97] | -0.10 [-0.72, +0.52] | +12.41 [+7.85, +16.96] |
| outcome | +1.81 [+0.69, +2.93] | -22.75 [-26.11, -19.37] | -3.15 [-4.08, -2.24] | +6.84 [+1.77, +12.15] |
| occlusion | +34.83 [+33.92, +35.73] | +6.72 [+4.55, +9.02] | +1.02 [+0.34, +1.72] | +47.85 [+43.29, +52.41] |
| valor | +21.16 [+19.71, +22.53] | -21.75 [-24.69, -18.76] | -17.09 [-18.53, -15.61] | +47.85 [+43.29, +52.41] |
| vgrefine | +3.94 [+2.97, +4.88] | -9.30 [-11.60, -7.11] | +0.00 [-0.62, +0.59] | +12.66 [+8.35, +17.22] |
| cvc_no_gate_flip | -1.30 [-2.03, -0.58] | -2.43 [-4.53, -0.29] | -0.58 [-1.28, +0.10] | -3.54 [-7.34, +0.25] |
| cvc_no_risk | +0.11 [-0.36, +0.58] | -2.15 [-3.60, -0.71] | +0.05 [-0.48, +0.54] | +0.76 [-2.03, +3.54] |

The aggregate replay is stored locally at /225045038/CausalDDx/outputs/acl_paper/diagnostic_q9.json. SHA-256 f621ef90c02a90a483791b260c3e899ebc52c89c6ac5bc0c62234922b8525966.

## Derm7pt diagnosis trace audit for mg4 · 2026-12-17T02:08:29Z

The medgemma_4b CVC policy asserted 706 correct distinct findings out of 2,765 possible in the 395 first-pass Derm7pt diagnosis traces. The difference against Outcome-GRPO was -8.57 [-9.55, -7.59] percentage points with a 95% paired interval. The joint diagnosis and three-finding difference was -36.46 [-41.01, -31.90] points.

This exploratory analysis was specified after the two CVC pilots. Its clinical inputs are the previously frozen endpoints. It has no role in selecting a model. Each case has seven criteria. The denominator for positive coverage is the 699 annotated positives. False present per negative uses all 2,066 negative criteria. Repeating a claim earns no additional credit. An explicit conflict within a trace earns none. The last column requires the correct diagnosis, a complete trace, at least three distinct supported findings and no unknown, conflicting, malformed or contradicted claims. All rates are percentages.

| Arm | Cases with claims | Supported / 2,765 | Positive coverage | False present per negative | Joint / 395 |
| --- | ---: | ---: | ---: | ---: | ---: |
| sft | 395 | 34.07 | 13.59 | 2.03 | 36.46 |
| outcome | 395 | 34.10 | 17.88 | 4.60 | 36.46 |
| cvc | 395 | 25.53 | 6.72 | 1.26 | 0.00 |

The next two error fractions condition on unambiguous expressed findings. A denominator of zero indicates no assertion of that polarity. Checklist agreement compares these assertions to separately elicited binary answers. An invalid binary answer counts as disagreement. Agreement can coexist with a shared label error. Unknowns count distinct names within each case. No prose receives a correctness judgment.

| Arm | False / present | False / absent | Unknown | Conflicts | Duplicates | Malformed tags | Checklist agreement % | Wrong agreements |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| sft | 42/137 | 195/1042 | 5 | 0 | 1 | 0 | 97.12 | 215 |
| outcome | 95/220 | 143/961 | 4 | 0 | 0 | 0 | 95.00 | 200 |
| cvc | 26/73 | 58/717 | 0 | 0 | 395 | 0 | 98.73 | 80 |

Differences below are in percentage points with 95% percentile intervals from 10,000 paired draws within diagnostic strata, seed 2027. Lower false-present rates are preferable. Intervals omit training variation and have no multiplicity correction.

| CVC minus arm | Supported | Positive coverage | False present per negative | Joint |
| --- | ---: | ---: | ---: | ---: |
| sft | -8.54 [-9.51, -7.56] | -6.87 [-9.54, -4.17] | -0.77 [-1.53, -0.05] | -36.46 [-40.76, -32.15] |
| outcome | -8.57 [-9.55, -7.59] | -11.16 [-13.98, -8.41] | -3.34 [-4.33, -2.37] | -36.46 [-41.01, -31.90] |

The aggregate replay is stored locally at /225045038/CausalDDx/outputs/acl_paper/diagnostic_mg4.json. SHA-256 ecd12e973e33561aaa09a440e473a617ff509b51a6def9410b0d2eaaf6c27bcc.

## Measure duplicate process credit within diagnostic answers · 2026-12-17T02:45:21Z

Each of 395 MedGemma CVC answers repeated one signed finding and had fewer than three distinct signed claims. None of the 395 Outcome answers did. This explains why the three-finding joint measure is zero for MedGemma CVC. During training 7,945 of 8,182 extra occurrences received positive process credit. Of 540 extra occurrences contradicted by training annotations, 434 received positive process credit. These figures describe an association. They cannot identify the cause of repetition.

| Model | Arm | Test answers | Parsed claims | Answers with repeats | Extra claims | Fewer than three unique signed claims | Joint |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | SFT-Only | 395 | 1185 | 0 | 0 | 0 | 140 |
| Qwen3.5-9B | Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 162 |
| Qwen3.5-9B | CausalDDx | 395 | 1185 | 0 | 0 | 0 | 189 |
| MedGemma-4B | SFT-Only | 395 | 1185 | 1 | 1 | 1 | 144 |
| MedGemma-4B | Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 144 |
| MedGemma-4B | CausalDDx | 395 | 1185 | 395 | 395 | 395 | 0 |

The audit of repeated signed claims is post hoc. A repeat requires the same normalized concept and polarity inside a single continuation. Each instance after the first counts as an extra occurrence. Across responses the count starts over. Contradictory polarities remain distinct. A signed claim is the unit of this repetition check. The joint endpoint separately requires three distinct supported concepts, a correct diagnosis, valid formatting and no unsupported, unknown or conflicting claims.

### Derm7pt diagnosis rollouts during CVC training

| Model | Responses | Contain a repeat | % | Extra claims | Positive extras | False extras | Positive false extras | Unknown extras | Mean extra credit |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 19200 | 6 | 0.03 | 6 | 6 | 0 | 0 | 0 | +0.4069 |
| MedGemma-4B | 19200 | 8182 | 42.61 | 8182 | 7945 | 540 | 434 | 1 | +0.4995 |

| Model | Updates | Responses | Contain a repeat | % | Extra claims | Positive extras | False extras | Positive false extras | Unknown extras | Mean extra credit |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen3.5-9B | 1–100 | 3200 | 0 | 0.00 | 0 | 0 | 0 | 0 | 0 | – |
| Qwen3.5-9B | 101–200 | 3200 | 3 | 0.09 | 3 | 3 | 0 | 0 | 0 | +0.5780 |
| Qwen3.5-9B | 201–300 | 3200 | 2 | 0.06 | 2 | 2 | 0 | 0 | 0 | +0.3015 |
| Qwen3.5-9B | 301–400 | 3200 | 0 | 0.00 | 0 | 0 | 0 | 0 | 0 | – |
| Qwen3.5-9B | 401–500 | 3200 | 1 | 0.03 | 1 | 1 | 0 | 0 | 0 | +0.1047 |
| Qwen3.5-9B | 501–600 | 3200 | 0 | 0.00 | 0 | 0 | 0 | 0 | 0 | – |
| MedGemma-4B | 1–100 | 3200 | 34 | 1.06 | 34 | 32 | 3 | 3 | 0 | +0.3552 |
| MedGemma-4B | 101–200 | 3200 | 201 | 6.28 | 201 | 195 | 14 | 13 | 0 | +0.3725 |
| MedGemma-4B | 201–300 | 3200 | 1315 | 41.09 | 1315 | 1290 | 75 | 68 | 0 | +0.4696 |
| MedGemma-4B | 301–400 | 3200 | 2063 | 64.47 | 2063 | 2001 | 133 | 106 | 0 | +0.4784 |
| MedGemma-4B | 401–500 | 3200 | 2238 | 69.94 | 2238 | 2157 | 160 | 121 | 1 | +0.5158 |
| MedGemma-4B | 501–600 | 3200 | 2331 | 72.84 | 2331 | 2270 | 155 | 123 | 0 | +0.5324 |

Each block contains 400 prompts with eight responses each. Training records preserve the exact signed concept keys, with outer whitespace stripped, HTML entities decoded and case folded. The clinical audit additionally folds internal whitespace. Receipt data include all scored spans. Clinical counts use the earlier parser on first structured responses. The two stages use different prompts, sampling and denominators. No training or sampling choice depends on the test counts.

Process credit is the additive term on each observation token. It uses the original standard deviation over all claims within a prompt and 0.25 damping. Values within 0.000001 of zero count as zero. These numbers exclude outcome advantages, gating of outcome advantages, span length, masking, KL and clipping. Positive local credit is insufficient to establish that repetition improved total reward. Training annotations and test answers were assessed separately.

All 4,800 rank-level receipts across the two training runs match the previous credit hashes. The first-answer source hashes agree with the earlier diagnostic review. The [replay code](https://github.com/yuhos16/CausalDDx/blob/b659580/scripts/audit_acl_repetition.py) passed 370 tests per cohort. Its local aggregate digest is 9b8a75cb716dd96ecd087ff509d27cf0ce6a2d27e847595f6531fcf671a00348.
