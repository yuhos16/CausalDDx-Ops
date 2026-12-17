# TASK-004 · Fix the matched policy endpoint and development-only selection rule

## Fix the matched policy endpoint and development-only selection rule · 2026-12-16T06:54:31Z

We will compare the final three-epoch SFT adapter with policies at 200 RL updates (6,400 prompts, 51,200 sampled continuations per arm). All ACL arms share the format-diverse training fold, shuffled prompt order, frozen vision and SFT initialization within each family. We will verify the order and initialization by SHA-256. Archived 2,000-step runs on other formats stay separate. The common configuration uses group size 8, temperature 0.8, 512 generated tokens, learning rate 5e-6 and KL coefficient 0.02. Four vLLM GPUs feed four ZeRO-2 ranks. Every scored endpoint uses the final policy at the specified budget.

Two 32-update CVC runs will compare a conservative setting (beta 0.25, tau 1.5, lambda_flip 0.25, kappa 3) and a stronger setting (0.5, 0.5, 0.75, 6) on the same development prompts. Selection uses the equal-weight mean of SkinCon and Derm7pt validation positive F1 and negative specificity. Ties favor the conservative setting. Lock the choice for the 200-update main run, the two ablations and the cross-family test. No test outcome will select reward parameters.

The CVC implementation scores opposite-polarity edited inputs with the frozen Stage 1 base and exact sampled observation IDs. It separately measures the active policy probability drop for the correct answer sequence and checks ontology parents and explicit risk branches. Both ablation switches leave the remaining reward components unchanged. The VALOR-style adaptation uses the external frozen DermLIP cosine ranking reward on skin tasks and outcome on radiographs. See [the policy protocol](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_POLICY.md). All four cohort configurations passed 264 CPU tests. Training and empirical checks remain pending.


Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_film_acl_v2/step_0000400`.

## Start q9_sft_acl_v1 · 2026-12-16T07:10:55Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on qwen3_5_9b. Each rank uses 4 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The final adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3.

## q9_sft_acl_v1 step=3 elapsed=0.012h · 2026-12-16T07:11:45Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 3/2,643. Peak policy memory reached 29.98 GiB on the reported rank. Elapsed time is 43.3 seconds. On the unchanged 697-case development set the token loss at step 3 is 0.35130. The minimum is 0.35130. The last training interval processed 65.2 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000003`.

## q9_sft_acl_v1 step=200 elapsed=0.069h · 2026-12-16T07:15:11Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 200/2,643. Peak policy memory reached 30.57 GiB on the reported rank. Elapsed time is 248.4 seconds. On the unchanged 697-case development set the token loss at step 200 is 0.24083. The minimum is 0.24083. The last training interval processed 62.4 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000200`.

## q9_sft_acl_v1 step=400 elapsed=0.127h · 2026-12-16T07:18:37Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 400/2,643. Peak policy memory reached 30.78 GiB on the reported rank. Elapsed time is 455.5 seconds. On the unchanged 697-case development set the token loss at step 400 is 0.24160. The minimum is 0.24083. The last training interval processed 63.8 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000400`.

## q9_sft_acl_v1 step=600 elapsed=0.184h · 2026-12-16T07:22:07Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 600/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 664.1 seconds. On the unchanged 697-case development set the token loss at step 600 is 0.23720. The minimum is 0.23720. The last training interval processed 64.1 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000600`.

## q9_sft_acl_v1 step=800 elapsed=0.242h · 2026-12-16T07:25:33Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 800/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 871.0 seconds. On the unchanged 697-case development set the token loss at step 800 is 0.20256. The minimum is 0.20256. The last training interval processed 62.7 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000800`.

## q9_sft_acl_v1 step=881 elapsed=0.266h · 2026-12-16T07:26:59Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 881/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 958.9 seconds. On the unchanged 697-case development set the token loss at step 881 is 0.22753. The minimum is 0.20256. The last training interval processed 61.1 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 881 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0000881`.

## q9_sft_acl_v1 step=1000 elapsed=0.302h · 2026-12-16T07:29:08Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,000/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1085.6 seconds. On the unchanged 697-case development set the token loss at step 1000 is 0.22831. The minimum is 0.20256. The last training interval processed 64.7 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1000 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001000`.

## q9_sft_acl_v1 step=1200 elapsed=0.359h · 2026-12-16T07:32:34Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,200/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1292.6 seconds. On the unchanged 697-case development set the token loss at step 1200 is 0.25929. The minimum is 0.20256. The last training interval processed 63.6 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1200 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001200`.

## q9_sft_acl_v1 step=1400 elapsed=0.417h · 2026-12-16T07:36:04Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,400/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1501.2 seconds. On the unchanged 697-case development set the token loss at step 1400 is 0.24301. The minimum is 0.20256. The last training interval processed 63.3 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1400 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001400`.

## q9_sft_acl_v1 step=1600 elapsed=0.475h · 2026-12-16T07:39:30Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,600/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1708.8 seconds. On the unchanged 697-case development set the token loss at step 1600 is 0.29048. The minimum is 0.20256. The last training interval processed 63.3 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1600 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001600`.

## q9_sft_acl_v1 step=1762 elapsed=0.522h · 2026-12-16T07:42:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,762/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1878.3 seconds. On the unchanged 697-case development set the token loss at step 1762 is 0.23554. The minimum is 0.20256. The last training interval processed 62.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1762 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001762`.

## q9_sft_acl_v1 step=1800 elapsed=0.534h · 2026-12-16T07:43:12Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,800/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 1922.9 seconds. On the unchanged 697-case development set the token loss at step 1800 is 0.28646. The minimum is 0.20256. The last training interval processed 61.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 1800 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001800`.

## Restore two auxiliary monitoring processes without stopping training · 2026-12-16T07:43:20Z

Two auxiliary foreground shells exited with status 143 (SIGTERM) between the 1,762 and 1,800 saves. The evaluation wait shell produced no stderr. The checkpoint reporter ended just after the successful 1,762 publication and gave no traceback. The training guard remained RUNNING and all eight training ranks continued processing data. The signal source is unknown.

Restored both the checkpoint reporter and the evaluation wait process. Verified the 1,800 checkpoint contains the eight optimizer and RNG shards. No training step or evaluation was restarted.


Verified local step 1800 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001800`.

## q9_sft_acl_v1 step=2000 elapsed=0.592h · 2026-12-16T07:46:32Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,000/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 2130.5 seconds. On the unchanged 697-case development set the token loss at step 2000 is 0.27204. The minimum is 0.20256. The last training interval processed 63.9 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 2000 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002000`.

## q9_sft_acl_v1 step=2200 elapsed=0.650h · 2026-12-16T07:50:01Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,200/2,643. Peak policy memory reached 31.27 GiB on the reported rank. Elapsed time is 2338.6 seconds. On the unchanged 697-case development set the token loss at step 2200 is 0.29197. The minimum is 0.20256. The last training interval processed 64.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 2200 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002200`.

## q9_sft_acl_v1 step=2400 elapsed=0.707h · 2026-12-16T07:53:28Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,400/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2546.5 seconds. On the unchanged 697-case development set the token loss at step 2400 is 0.24339. The minimum is 0.20256. The last training interval processed 62.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 2400 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002400`.

## q9_sft_acl_v1 step=2600 elapsed=0.765h · 2026-12-16T07:56:57Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,600/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2754.6 seconds. On the unchanged 697-case development set the token loss at step 2600 is 0.29771. The minimum is 0.20256. The last training interval processed 65.0 examples/s. The planned comparison uses the same final SFT snapshot for every arm.

Verified local step 2600 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002600`.

## q9_sft_acl_v1 step=2643 elapsed=0.779h · 2026-12-16T07:57:51Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,643/2,643. Peak policy memory reached 31.30 GiB on the reported rank. Elapsed time is 2804.1 seconds. On the unchanged 697-case development set the token loss at step 2643 is 0.29309. The minimum is 0.20256. The last training interval processed 66.5 examples/s. The planned comparison uses the same final SFT snapshot for every arm. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 2643 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0002643`.

## Start q9_outcome_acl_v1 · 2026-12-16T08:11:11Z

Four paired vLLM and four ZeRO-2 ranks started outcome on qwen3_5_9b. This matched endpoint uses 200 updates, 6,400 prompts and 51,200 trajectories. The initial adapter matches the final SFT checkpoint.

## q9_outcome_acl_v1 step=3 elapsed=0.060h · 2026-12-16T08:15:01Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/200. Peak policy memory reached 29.87 GiB on the reported rank. Elapsed time is 217.2 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is f9c47e5f1e0192faef033e054980c0015a12ed1c74fa9698251d7ededd32cc9f. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.498698 |
| valid_fraction | 1.000000 |
| n_informative | 14.000000 |
| kl | 0.000060 |
| clip_fraction | 0.000000 |
| step_s | 8.756958 |
| logp_gap | 0.001605 |
| n_generated | 14639.666667 |

SkinCon development accuracy was 89.47%, positive F1 88.51% and negative specificity 90.29% on 323 prompts with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v1/step_0000003`.

## Preflight the frozen CVC editor on a saved 256-trajectory training queue · 2026-12-16T08:19:55Z

While Outcome-GRPO continued, a CPU replay of its step-3 training queue found 410 observations in 256 valid traces. All 410 aligned to token spans. Of these, 274 matched the editor vocabulary exactly and 136 used frozen token embeddings for their concept names. No withheld concept received credit. All 261 distinct prefix pairs changed projected visual features. The generation side owns 136 pairs and the policy side owns 125 under the planned partition.

The independently loaded editor has SHA-256 c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2. With microbatch 6 the largest padded pass used 2,544 tokens, including at most 82 scored tokens per pass. The median relative feature change was 0.2183, with a range of 0.1018 to 0.7573. The training-only label lookup identified three explicit malignant misses and two shared-parent matches in this queue. These are execution checks on the frozen training checkpoint. Full model score agreement is still required at the second CVC update.

The clinical recovery independently logged all eight original rank exits and all eight replay exits as zero. The complete 56 prediction shards were read without a second GPU load. Public ledger replay now verifies 45 TASK-004 rows, 106,742 generated responses or feature comparisons and 33,773 probe edits. The two counts exclude conditional re-scoring.


Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v1/step_0000003`.

## Adopt FEEDBACK/002 and reserve final comparisons for the stratified cohort · 2026-12-16T08:27:06Z

The 200-update uniform Outcome run is continuing uninterrupted on four generation and four optimizer ranks. Keep the three-epoch SFT scores and the unstratified Outcome training and validation results as development references. Keep the verified Stage 1 operator frozen. The first SFT comparison will use its saved 800 and 2,643 updates on the 697 retained validation cases and seven checklist questions per retained Derm7pt validation case. Selection requires a strict gain in five-way Derm7pt validation balanced accuracy and less than 1% invalid answers in each validation panel. We will track both malignant and benign recall before choosing the false-negative penalty.

Before the matched sweep we will measure frozen XML and direct polarity scores on the 410 training observations. An unmentioned finding is not an explicit negative. We will account for unknown annotations separately, assess claim alignment and report both multiplicity-preserving and deduplicated comparisons. No new test score will be used for selection.

The final comparison increases the common budget to 600 updates, with intermediate 200- and 400-update snapshots. The stratified schedule will be identical across treatment and control arms, including VALOR and both ablations. This supersedes the original 200-update final protocol. The old reference will finish with a training and validation audit before the two new preflights.

The first post-feedback pull returned the following transport error and succeeded on retry.

```text
fatal: unable to access 'https://github.com/yuhos16/CausalDDx-Ops.git/': Empty reply from server
```

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v1/step_0000003`.

## Only one natural contradiction is labeled in the 410-observation training queue · 2026-12-16T08:30:19Z

Exact matching against retained annotations identifies 116 truthful present, 31 truthful absent, one contradictory, and 262 unannotated observations. The 172 distinct case, concept and polarity claims comprise 30 correct present, four correct absent, one contradiction and 137 unknown. Missing Derm1M concepts cannot be called absent. A natural AUC against a single error is purely descriptive and cannot support a claim of zero reward hacking.

Before looking at any verifier scores, we add a training-only control panel. Use the same annotated image and concept with both polarity claims, canonical language and identical underlying question. Select positives and negatives deterministically from explicit labels, covering the three training domains of the operator and omitting all ten withheld findings. Report error bonus rates, class-specific means and AUC separately for real observations, deduplicated claims, canonical sign reversals and the broader control. Compare XML span drop, the requested direct binary query, and the original Stage 1 wording. For each binary query also measure a conservative score using the smaller of initial signed support and signed intervention shift to prevent a positive bonus when the original decoder contradicts the claim. Select on the balanced controls by AUC, breaking ties by lower false bonus and then literal wording. Keep natural label scarcity visible.


Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v1/step_0000003`.

## q9_outcome_acl_v1 step=200 elapsed=0.464h · 2026-12-16T08:39:21Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/200. Peak policy memory reached 31.22 GiB on the reported rank. Elapsed time is 1670.3 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is f7b2074aa9a73f2188782b2981880021d0769b46ed67ec6ebfd665555239271e.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.569004 |
| valid_fraction | 0.999902 |
| n_informative | 10.215000 |
| kl | 0.001940 |
| clip_fraction | 0.000106 |
| step_s | 7.245327 |
| logp_gap | 0.001481 |
| n_generated | 14295.975000 |

SkinCon development accuracy was 88.85%, positive F1 88.24% and negative specificity 86.86% on 323 prompts with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v1/step_0000200`.

## Freeze the training-only CVC score comparison under FEEDBACK/002 · 2026-12-16T08:41:09Z

The training-only audit selected **domain_aligned** for CVC and its ablations. The frozen score panel comprises 384 explicitly labeled, polarity-balanced training image and concept pairs. Both true and opposite claims were evaluated on each image. The 410 naturally sampled observations contain just **one** labeled error. The natural AUC is therefore a fragile descriptive statistic. Unknown findings never count as incorrect.

### Observed trajectories

Correct present 116, correct absent 31, incorrect 1, unknown 262.

| Formulation | True + | True − | False | Unknown | Mean gap | AUC | + AUC | − AUC | True bonus | False bonus |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| xml | 0.0787 | 0.0826 | 0.0859 | 0.0687 | -0.0063 | 0.4966 | 0.5000 | 0.4839 | 0.7347 | 1.0000 |
| direct | 0.1106 | 0.6560 | 0.4942 | -0.0233 | -0.2687 | 0.4558 | 0.3793 | 0.7419 | 0.6122 | 1.0000 |
| aligned | 0.1106 | -0.8890 | 0.4942 | -0.0233 | -0.5945 | 0.2993 | 0.3793 | 0.0000 | 0.4014 | 1.0000 |
| domain | 0.5449 | 0.9911 | 0.9866 | 0.6441 | -0.3476 | 0.4014 | 0.3103 | 0.7419 | 0.8095 | 1.0000 |
| domain_aligned | 0.3263 | -0.2648 | -0.3215 | 0.2713 | 0.5231 | 0.8605 | 0.9612 | 0.4839 | 0.6667 | 0.0000 |

### Distinct case, concept and polarity claims

Correct present 30, correct absent 4, incorrect 1, unknown 137.

| Formulation | True + | True − | False | Unknown | Mean gap | AUC | + AUC | − AUC | True bonus | False bonus |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| xml | 0.0745 | 0.0877 | 0.0859 | 0.0637 | -0.0098 | 0.4412 | 0.4333 | 0.5000 | 0.7647 | 1.0000 |
| direct | 0.0808 | 0.6575 | 0.4942 | -0.0118 | -0.3456 | 0.3824 | 0.3333 | 0.7500 | 0.5588 | 1.0000 |
| aligned | 0.0808 | -0.8919 | 0.4942 | -0.0118 | -0.5278 | 0.2941 | 0.3333 | 0.0000 | 0.4412 | 1.0000 |
| domain | 0.5622 | 0.9913 | 0.9866 | 0.5998 | -0.3740 | 0.4118 | 0.3667 | 0.7500 | 0.7941 | 1.0000 |
| domain_aligned | 0.2812 | -0.2478 | -0.3215 | 0.1799 | 0.5405 | 0.8971 | 0.9500 | 0.5000 | 0.6471 | 0.0000 |

### Canonical rewrites of annotated queue claims

Correct present 30, correct absent 4, incorrect 34, unknown 0.

| Formulation | True + | True − | False | Unknown | Mean gap | AUC | + AUC | − AUC | True bonus | False bonus |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| xml | 0.0734 | 0.0877 | 0.0201 | – | 0.0550 | 0.6073 | 0.6078 | 0.6029 | 0.7353 | 0.6176 |
| direct | 0.0808 | 0.6584 | 0.4121 | – | -0.2633 | 0.3525 | 0.3123 | 0.6544 | 0.5588 | 0.7353 |
| aligned | 0.0808 | -0.8918 | -0.8216 | – | 0.7880 | 0.8893 | 0.9461 | 0.4632 | 0.4412 | 0.0588 |
| domain | 0.5622 | 0.9913 | 0.6948 | – | -0.0822 | 0.5251 | 0.4824 | 0.8456 | 0.7941 | 0.9118 |
| domain_aligned | 0.2812 | -0.2464 | -0.3626 | – | 0.5817 | 0.8140 | 0.8510 | 0.5368 | 0.6471 | 0.1765 |

### Balanced training controls for selection

Correct present 192, correct absent 192, incorrect 384, unknown 0.

| Formulation | True + | True − | False | Unknown | Mean gap | AUC | + AUC | − AUC | True bonus | False bonus |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| xml | 0.0010 | 0.0330 | -0.0025 | – | 0.0195 | 0.5412 | 0.5146 | 0.5677 | 0.5312 | 0.4948 |
| direct | 0.0581 | 0.7488 | 0.3848 | – | 0.0187 | 0.5229 | 0.3432 | 0.7027 | 0.7474 | 0.7448 |
| aligned | 0.0541 | -0.8930 | -0.4278 | – | 0.0083 | 0.4959 | 0.7353 | 0.2566 | 0.2734 | 0.2786 |
| domain | 0.9963 | 0.9870 | 0.8551 | – | 0.1365 | 0.8025 | 0.8347 | 0.7703 | 1.0000 | 0.9583 |
| domain_aligned | 0.3996 | 0.2352 | -0.3312 | – | 0.6486 | 0.8241 | 0.8602 | 0.7881 | 0.7266 | 0.2188 |

### Does the original frozen model support the claimed sign?

| Query | Claim | N | Mean signed log-odds | Mean signed shift | Support > 0 | Shift > 0 | Both > 0 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| literal | unannotated | 262 | 2.4447 | -0.0038 | 1.0000 | 0.4962 | 0.4962 |
| literal | true_present | 116 | 3.1118 | 0.2406 | 1.0000 | 0.5086 | 0.5086 |
| literal | true_absent | 31 | -2.6099 | 1.6119 | 0.0000 | 1.0000 | 0.0000 |
| literal | incorrect | 1 | 3.3438 | 0.8125 | 1.0000 | 1.0000 | 1.0000 |
| native | unannotated | 262 | 0.7679 | 3.3235 | 0.7824 | 0.8092 | 0.6450 |
| native | true_present | 116 | 1.2020 | 2.6735 | 0.9052 | 0.7586 | 0.7155 |
| native | true_absent | 31 | -0.9032 | 5.5202 | 0.4839 | 1.0000 | 0.4839 |
| native | incorrect | 1 | -0.5000 | 3.7500 | 0.0000 | 1.0000 | 0.0000 |

The XML score uses the original sampled concept, status and body tokens. Direct asks the literal single-concept question with the frozen present and absent verbalizers. Domain uses the same domain-specific query as Stage 1. A positive aligned reward requires both positive signed support in the original image and a positive signed intervention shift. Its margin is the smaller of these two signed log-odds. Each score uses tanh with temperature 1.5. Both canonical panels supply the same underlying request for each polarity. Each score is computed without access to annotations. Labels are joined for analysis after all eight inference shards finish.

False bonus is the fraction of known false claims that receive strictly positive step credit. A nonzero value is a direct counterexample to perfect verification. A zero count would still not establish general immunity to reward hacking. AUC ranks known correct over known false claims with half credit on ties. The chosen score maximizes balanced-control AUC with fewer false bonuses and then literal wording as tie-breakers. The observed panel was never used to tune the editor or inspect any clinical test answer.

Local summary SHA-256 is 2ef1321feb7205ba4a745771abe163549f9f340a04e9112090ce927b7e5bde5f.

## Choose q9_sft_acl_v1 step 2643 for all matched arms · 2026-12-16T08:44:19Z

The selected initialization is **q9_sft_acl_v1 at step 2643**. The earlier checkpoint had to improve five-way development balanced accuracy over step 2,643 and remain below 1% unparsed in every panel. This decision excludes the uniform 200-update reference.

Each adapter answered 697 retained development cases, 1,274 checklist requests and 182 separate risk questions with the same images. First answers use greedy decoding and no retries. Invalid outputs are errors. No new clinical test predictions were used for this selection.

| Adapter | Dev loss | D7 acc | D7 BAcc | D7 F1 | Mel. recall | Checklist F1 | Spec. | Skin F1 | Spec. | IU F1 | Spec. | Invalid counts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1@800 | 0.20256 | 62.64 | 37.50 | 37.37 | 78.57 | 52.27 | 92.63 | 86.32 | 92.00 | 90.48 | 99.41 | 0/0/0/0/0 |
| q9_sft_acl_v1@2643 | 0.29309 | 66.48 | 47.80 | 42.82 | 46.43 | 41.65 | 97.12 | 88.51 | 90.29 | 88.37 | 98.82 | 0/0/0/0/0 |
| q9_outcome_acl_v1@200 | – | 67.03 | 49.24 | 44.69 | 53.57 | 61.10 | 91.67 | 88.52 | 87.43 | 90.91 | 98.82 | 0/0/0/0/0 |

Invalid counts follow the order Derm7pt diagnosis, SkinCon, IU-Xray, Derm7pt checklist and direct risk. Diagnostic F1 is macro F1. Finding scores are positive F1 and negative specificity.

### Development risk

| Adapter | Rule | TP | TN | FP | FN | Abstain | Mal. sens. | Benign spec. | BAcc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_sft_acl_v1@800 | direct_risk | 50 | 69 | 28 | 13 | 0 | 79.37 | 71.13 | 75.25 |
| q9_sft_acl_v1@800 | diagnosis_risk | 50 | 66 | 29 | 11 | 4 | 79.37 | 68.04 | 73.70 |
| q9_sft_acl_v1@2643 | direct_risk | 56 | 68 | 29 | 7 | 0 | 88.89 | 70.10 | 79.50 |
| q9_sft_acl_v1@2643 | diagnosis_risk | 33 | 91 | 6 | 30 | 0 | 52.38 | 93.81 | 73.10 |
| q9_outcome_acl_v1@200 | direct_risk | 49 | 80 | 17 | 14 | 0 | 77.78 | 82.47 | 80.13 |
| q9_outcome_acl_v1@200 | diagnosis_risk | 37 | 86 | 10 | 26 | 1 | 58.73 | 88.66 | 73.69 |

The binary reference includes 63 melanoma or basal cell carcinoma cases and 97 nevus or seborrheic keratosis cases. The 22 heterogeneous other cases have no forced risk label. Predictions of other for an evaluable target are abstentions and reduce the corresponding class recall. The direct question uses a separate prompt. Diagnosis risk maps the unconstrained five-way decision to the same ontology.

Local development summary digests

- q9_sft_acl_v1@800 1fda4e49fcbd854030c93e73650ce233fadfac70ff72ccc1e9ad8be6f797d0df
- q9_sft_acl_v1@2643 5358f06e90e1b0f519d1ac0304027696b1d248b7056677e87f23c60d840e4bf8
- q9_outcome_acl_v1@200 a7c2cb8cd09d3c38f9cfe07af0e44d27fc6769f3ddc1ed3c6a4cb59e5adc80d2

## Start q9_outcome_acl_v2 · 2026-12-16T08:44:28Z

Four generation ranks and four ZeRO-2 optimizer ranks started outcome using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_outcome_acl_v2 step=3 elapsed=0.060h · 2026-12-16T08:48:16Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.80 GiB on the reported rank. Elapsed time is 215.4 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.812500 |
| valid_fraction | 1.000000 |
| n_informative | 11.666667 |
| kl | 0.000043 |
| clip_fraction | 0.000128 |
| step_s | 9.138406 |
| logp_gap | 0.001081 |
| n_generated | 15453.666667 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000003`.

## Fix the development specificity rule before any CVC pilot · 2026-12-16T08:51:21Z

Both 32-step development runs use a malignant false-negative cost magnitude of 0.5. Compare the original four-component mean of positive F1 and negative specificity from SkinCon and the Derm7pt checklist. Keep the higher mean and choose the conservative A on ties. Both use exactly the first 1,024 scheduled training prompts. No clinical test metrics participate in this decision.

The extra development panel measures sensitivity and specificity directly and via the diagnosis mapping. If the selected pilot correctly identifies fewer than 68 of 97 known benign lesions in the direct question, lower the penalty to 0.25. Only in this case repeat the winning configuration from SFT on the same 32 steps to isolate the penalty change. Report the measured effect and retain 0.25 even if the check cannot restore specificity. The 63 malignant cases remain in the sensitivity denominator. All new development panels must have strictly less than 1% invalid first responses.

The revised endpoint replay excluded the 200-update reference. It verified 45 existing public rows, 136 generated shards, 106,742 predictions and 33,773 probe edits. The five-table preview agrees with all 90 printed decimals. Local regeneration and version checks now cover the selected SFT adapter and all 600-step endpoints.

## Quantify uncertainty and false rewards in the locked training audit · 2026-12-16T09:09:50Z

A post-selection check on 384 balanced training pairs estimates an AUC difference of 0.283 [0.228, 0.337] against full-span XML. Derm7pt has the largest false bonus rate at 33.93 [22.22, 46.30] percent. Interpretation is limited to this diagnostic panel. The scoring rule and pilot selection remain fixed.

| Training source | Groups | Pairs | Selected AUC | AUC minus XML | Within-pair ranking % | True bonus % | False bonus % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Overall | 361 | 384 | 0.824 [0.780, 0.864] | 0.283 [0.228, 0.337] | 75.26 [70.95, 79.35] | 72.66 [68.13, 76.98] | 21.88 [17.85, 26.15] |
| Derm7pt | 51 | 56 | 0.709 [0.572, 0.829] | 0.227 [0.038, 0.407] | 63.39 [51.69, 75.00] | 60.71 [48.21, 72.73] | 33.93 [22.22, 46.30] |
| IU-Xray | 52 | 54 | 0.851 [0.735, 0.945] | 0.186 [0.070, 0.291] | 80.56 [69.64, 90.38] | 77.78 [66.04, 88.68] | 14.81 [5.66, 25.00] |
| SkinCon | 258 | 274 | 0.859 [0.814, 0.901] | 0.329 [0.267, 0.390] | 76.64 [71.72, 81.36] | 74.09 [68.89, 79.18] | 20.80 [16.18, 25.74] |

Each pair comprises a truthful finding and the opposite claim for the same image and concept. Within-pair ranking compares these two scores with half credit on ties. AUC compares all known true and false claims. A positive reward counts as a bonus. Each replicate resamples complete SkinCon content groups, Derm7pt paired cases and IU-Xray studies independently within source, preserving all claims and methods together. The 10,000 percentile replicates use seed 2027. The estimates do not adjust for selecting a maximum on this panel or for multiple comparisons.

| Scoring rule | AUC | Selected minus method | False bonus % |
| --- | ---: | ---: | ---: |
| xml | 0.541 [0.505, 0.577] | 0.283 [0.228, 0.337] | 49.48 [44.67, 54.33] |
| direct | 0.523 [0.471, 0.575] | 0.301 [0.229, 0.370] | 74.48 [70.10, 78.76] |
| aligned | 0.496 [0.440, 0.552] | 0.328 [0.264, 0.392] | 27.86 [23.44, 32.54] |
| domain | 0.802 [0.772, 0.833] | 0.022 [-0.007, 0.048] | 95.83 [93.92, 97.64] |
| domain_aligned | 0.824 [0.780, 0.864] | 0.000 [0.000, 0.000] | 21.88 [17.85, 26.15] |

This canonical-pair check cannot replace measurement of errors in natural sampled trajectories, where annotations were often unavailable. No held-out score or clinical label entered this analysis. The aggregate digest is eb8f867c4be57b702b7c231e3f120e52d859064d661c26a39d8a1f6bb495be44.

## q9_outcome_acl_v2 step=200 elapsed=0.452h · 2026-12-16T09:11:49Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.20 GiB on the reported rank. Elapsed time is 1628.6 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.811895 |
| valid_fraction | 0.999961 |
| n_informative | 7.085000 |
| kl | 0.001659 |
| clip_fraction | 0.000071 |
| step_s | 7.053441 |
| logp_gap | 0.001052 |
| n_generated | 15060.000000 |

SkinCon development accuracy was 89.16%, positive F1 88.37% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 59.73% and negative specificity was 92.20% on 1,274 decisions from 182 cases, with 0 unparsed.

At the same update count the earlier uniform-sampling reference had SkinCon F1 88.24% and specificity 86.86%, and checklist F1 61.10% and specificity 91.67%. Sampling and microbatch sizes differ. These development diagnostics do not change the 600-update endpoint.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000200`.

## Bind the ACL ledger to the current experiment matrix · 2026-12-16T09:16:36Z

The code repository now points to the [ACL experiment matrix](https://github.com/yuhos16/CausalDDx/blob/e08c0e6be583e17b5b6039525ebe6f3ed2632d55/configs/experiment_matrix.yaml). The previous matrix is preserved byte for byte as configs/experiment_matrix_miccai.yaml. Only the two active training backbones and the five zero-shot systems enter the new comparison. The 600-update matched study excludes the former uniform 200-update reference. The image archive, raw rollouts, model files and checkpoints remain local.

The ledger now checks the requested dates, 56,351 training questions and their formats, 697 validation cases, training digest, stratified schedule and selected SFT digests against this design. The current replay matched all 45 rows and 106,742 predictions. Code revision e08c0e6be583e17b5b6039525ebe6f3ed2632d55. Matrix SHA-256 50dacb8e47e88109819f0f8e28157bd08e32ff61ecf7ea19e0aba7ddf0b7b9dc.

## q9_outcome_acl_v2 step=400 elapsed=0.846h · 2026-12-16T09:35:28Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.57 GiB on the reported rank. Elapsed time is 3047.1 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.822861 |
| valid_fraction | 0.999961 |
| n_informative | 6.012500 |
| kl | 0.002632 |
| clip_fraction | 0.000075 |
| step_s | 6.998185 |
| logp_gap | 0.001027 |
| n_generated | 15073.465000 |

SkinCon development accuracy was 89.16%, positive F1 88.37% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.66% and negative specificity was 88.03% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000400`.

## q9_outcome_acl_v2 step=600 elapsed=1.236h · 2026-12-16T09:58:57Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.57 GiB on the reported rank. Elapsed time is 4450.4 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.830742 |
| valid_fraction | 0.999974 |
| n_informative | 5.363333 |
| kl | 0.003169 |
| clip_fraction | 0.000083 |
| step_s | 6.954719 |
| logp_gap | 0.001010 |
| n_generated | 15043.073333 |

SkinCon development accuracy was 89.16%, positive F1 88.37% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 65.22% and negative specificity was 89.74% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_outcome_acl_v2/step_0000600`.

## Local import collision in the supplementary training audit · 2026-12-16T10:05:30Z

The supplementary, training-only CVC claim audit hit an import collision in its local test before the pilots. The environment resolves the package name scripts to /225045038/verl/scripts/__init__.py. The active eight-way Outcome clinical evaluation continues unaffected. I will import the audit module from the explicit project script directory and repeat the checks.

~~~

======================================================= ERRORS ========================================================
______________________________________ ERROR collecting tests/test_acl_claims.py ______________________________________
ImportError while importing test module '/225045038/CausalDDx/tests/test_acl_claims.py'.
Hint: make sure your test modules/packages have valid Python names.
Traceback:
../miniconda3/envs/verl/lib/python3.12/importlib/__init__.py:90: in import_module
    return _bootstrap._gcd_import(name[level:], package, level)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
tests/test_acl_claims.py:17: in <module>
    from scripts.audit_acl_claims import summarize, verify_step
Traceback (most recent call last):
  File "<string>", line 1, in <module>
ModuleNotFoundError: No module named 'scripts.audit_acl_claims'
~~~

## Verify the annotation index before the CVC pilots · 2026-12-16T10:06:48Z

The import issue is resolved by using the project's script directory explicitly. The CPU guard completed and verified 56,351 training prompts from 47,688 cases and 10 excluded concepts. All 316 tests passed in each of the four cohort configurations.

The stratified CVC policies will save hashes and scalar scores locally after each optimizer step. [The training-only check](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_SPRINT2.md#check-cvc-scores-on-the-actual-training-rollouts) will compare positive credit for explicitly true and false generated observations. It will also count unannotated claims separately. The replay reconstructs prompt order, gate activation, answer accuracy and mean rewards for both polarities. These measurements have no role in training, pilot ranking, cost adjustment or model selection.

## Start q9_cvc_pilot_a_acl_v2 · 2026-12-16T10:11:58Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The development pilot uses 32 updates, 1,024 prompts and 8,192 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_cvc_pilot_a_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:15:58Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/32. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 227.6 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.804688 |
| valid_fraction | 1.000000 |
| n_informative | 25.000000 |
| kl | 0.000047 |
| clip_fraction | 0.000064 |
| step_s | 12.304545 |
| logp_gap | 0.001088 |
| n_generated | 15438.666667 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.216240 |
| mean_flip | 0.197644 |
| gated_rate | 0.109375 |
| fn_rate | 0.019531 |
| parent_rate | 0.005208 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 42.98% and negative specificity was 96.69% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_pilot_a_acl_v2/step_0000003`.

## q9_cvc_pilot_a_acl_v2 step=32 elapsed=0.145h · 2026-12-16T10:20:57Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 32/32. Peak policy memory reached 42.22 GiB on the reported rank. Elapsed time is 522.7 seconds. The run has sampled 1,024 prompts and 8,192 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 0a92debd99d8b738aa31eca5dbb2199fbacec5f4e83a06090c24fb36e3d08e12.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.781860 |
| valid_fraction | 1.000000 |
| n_informative | 23.250000 |
| kl | 0.000679 |
| clip_fraction | 0.000105 |
| step_s | 9.453534 |
| logp_gap | 0.001176 |
| n_generated | 15166.218750 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.227176 |
| mean_flip | 0.177080 |
| gated_rate | 0.096313 |
| fn_rate | 0.021362 |
| parent_rate | 0.006714 |

SkinCon development accuracy was 87.93%, positive F1 87.46% and negative specificity 84.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.29% and negative specificity was 85.36% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 32 at `/225045038/CausalDDx/checkpoints/q9_cvc_pilot_a_acl_v2/step_0000032`.

## Start q9_cvc_pilot_b_acl_v2 · 2026-12-16T10:21:13Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The development pilot uses 32 updates, 1,024 prompts and 8,192 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.5, tau 0.5, flip weight 0.75, gating kappa 6 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## CVC pilot A reveals false-positive evidence credit on generated claims · 2026-12-16T10:22:08Z

Pilot A produced 13,153 scored observations. On the generated training claims, 320 of 378 contradicted present claims and 35 of 431 contradicted absent claims received a positive raw verifier score. Raw separation was 0.431 AUC among present claims, 0.825 among absent claims and 0.649 pooled. The earlier 0.824 AUC on a controlled, balanced set does not establish reliable on-policy truth verification. A further 3,782 claims lacked annotations. See [the full audit](TASK-004_exp2_claims.md).

The optimizer centers step scores across all observations in a prompt's eight trajectories. Its local process contribution can be zero for a repeated positive score, or negative if a positive score is below the group mean. I am replaying the process term separately. These diagnostics cannot establish the sign of the full gradient or support a claim of zero reward hacking. I will retain the locked FEEDBACK/002 settings and dev-only rule for the matched experiment.

## q9_cvc_pilot_b_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:25:14Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/32. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 228.6 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.808594 |
| valid_fraction | 1.000000 |
| n_informative | 25.000000 |
| kl | 0.000046 |
| clip_fraction | 0.000048 |
| step_s | 12.207024 |
| logp_gap | 0.001088 |
| n_generated | 15448.000000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.286354 |
| mean_flip | 0.197468 |
| gated_rate | 0.110677 |
| fn_rate | 0.019531 |
| parent_rate | 0.006510 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 43.40% and negative specificity was 96.79% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_pilot_b_acl_v2/step_0000003`.

## q9_cvc_pilot_b_acl_v2 step=32 elapsed=0.147h · 2026-12-16T10:30:19Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 32/32. Peak policy memory reached 42.22 GiB on the reported rank. Elapsed time is 527.4 seconds. The run has sampled 1,024 prompts and 8,192 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 0a92debd99d8b738aa31eca5dbb2199fbacec5f4e83a06090c24fb36e3d08e12.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.782349 |
| valid_fraction | 1.000000 |
| n_informative | 23.250000 |
| kl | 0.001036 |
| clip_fraction | 0.000105 |
| step_s | 9.553783 |
| logp_gap | 0.001183 |
| n_generated | 15184.968750 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.320791 |
| mean_flip | 0.178583 |
| gated_rate | 0.096924 |
| fn_rate | 0.019531 |
| parent_rate | 0.006836 |

SkinCon development accuracy was 88.24%, positive F1 88.05% and negative specificity 82.86% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.90% and negative specificity was 78.95% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 32 at `/225045038/CausalDDx/checkpoints/q9_cvc_pilot_b_acl_v2/step_0000032`.

## Score q9 pilots on the fixed development panel · 2026-12-16T10:33:19Z

Each adapter answered 697 retained development cases, 1,274 checklist requests and 182 separate risk questions with the same images. First answers use greedy decoding and no retries. Invalid outputs are errors. No new clinical test predictions were used for this selection.

| Adapter | Dev loss | D7 acc | D7 BAcc | D7 F1 | Mel. recall | Checklist F1 | Spec. | Skin F1 | Spec. | IU F1 | Spec. | Invalid counts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_pilot_a_acl_v2@32 | – | 71.98 | 54.66 | 47.55 | 73.21 | 64.28 | 85.58 | 86.82 | 84.00 | 90.91 | 98.82 | 0/0/0/0/0 |
| q9_cvc_pilot_b_acl_v2@32 | – | 71.43 | 54.31 | 47.28 | 71.43 | 64.65 | 78.63 | 88.05 | 82.86 | 90.91 | 98.82 | 0/0/0/0/0 |

Invalid counts follow the order Derm7pt diagnosis, SkinCon, IU-Xray, Derm7pt checklist and direct risk. Diagnostic F1 is macro F1. Finding scores are positive F1 and negative specificity.

### Development risk

| Adapter | Rule | TP | TN | FP | FN | Abstain | Mal. sens. | Benign spec. | BAcc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_pilot_a_acl_v2@32 | direct_risk | 54 | 75 | 22 | 9 | 0 | 85.71 | 77.32 | 81.52 |
| q9_cvc_pilot_a_acl_v2@32 | diagnosis_risk | 49 | 84 | 12 | 13 | 2 | 77.78 | 86.60 | 82.19 |
| q9_cvc_pilot_b_acl_v2@32 | direct_risk | 55 | 73 | 24 | 8 | 0 | 87.30 | 75.26 | 81.28 |
| q9_cvc_pilot_b_acl_v2@32 | diagnosis_risk | 48 | 84 | 12 | 15 | 1 | 76.19 | 86.60 | 81.39 |

The binary reference includes 63 melanoma or basal cell carcinoma cases and 97 nevus or seborrheic keratosis cases. The 22 heterogeneous other cases have no forced risk label. Predictions of other for an evaluable target are abstentions and reduce the corresponding class recall. The direct question uses a separate prompt. Diagnosis risk maps the unconstrained five-way decision to the same ontology.

Local development summary digests

- q9_cvc_pilot_a_acl_v2@32 cfdea12c18c649312bbfd34a7dc5e0d2f4290a26ecf3a884d6d8db761f4c5fe3
- q9_cvc_pilot_b_acl_v2@32 c828f61a763bac79f790798734784adedc9802051ddfa7ad9b8b1cd77deed9cd

## Lock CVC hyperparameters from validation alone · 2026-12-16T10:33:36Z

The prespecified finding score selects q9_cvc_pilot_a_acl_v2. Independent replay checked all 32 training steps, the editor and reference, ordered prompt identities and sealed validation decisions. Each pilot covered 1,024 prompts and 8,192 samples. This table uses the original four-rank findings and the separate eight-rank diagnosis and risk validation panel. The two inference settings may differ on borderline decisions.

| Pilot | FN cost | Skin F1 | Skin spec | D7 F1 | D7 spec | Mean % | D7 BAcc | Risk sens | Risk spec | Risk BAcc |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_cvc_pilot_a_acl_v2 | 0.5 | 87.46 | 84.57 | 64.29 | 85.36 | 80.42 | 54.66 | 85.71 | 77.32 | 81.52 |
| q9_cvc_pilot_b_acl_v2 | 0.5 | 88.05 | 82.86 | 64.90 | 78.95 | 78.69 | 54.31 | 87.30 | 75.26 | 81.28 |

The final settings are beta 0.25, tau 1.5, lambda flip 0.25, kappa 3.0 and false-negative penalty magnitude 0.5. Apply these settings to CVC, the two surgical removals and MedGemma. No pilot updates are inherited.

Pilot schedule digest 0a92debd99d8b738aa31eca5dbb2199fbacec5f4e83a06090c24fb36e3d08e12. Selection replay digest a28d25f668b2d9b4e53a7c1c4d14950fb0e9f3c9ce2d71b0e4143e66ac55b2a5.

Verified local step 32 at `/225045038/CausalDDx/checkpoints/q9_cvc_pilot_a_acl_v2/step_0000032`.

## Start q9_cvc_acl_v2 · 2026-12-16T10:33:48Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The frozen verifier is q9_film_acl_v2 with domain_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_cvc_acl_v2 step=3 elapsed=0.063h · 2026-12-16T10:37:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 228.2 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.809896 |
| valid_fraction | 1.000000 |
| n_informative | 24.666667 |
| kl | 0.000045 |
| clip_fraction | 0.000051 |
| step_s | 12.235856 |
| logp_gap | 0.001076 |
| n_generated | 15441.000000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.217104 |
| mean_flip | 0.197856 |
| gated_rate | 0.106771 |
| fn_rate | 0.019531 |
| parent_rate | 0.006510 |

SkinCon development accuracy was 89.47%, positive F1 88.59% and negative specificity 89.71% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 43.25% and negative specificity was 97.01% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v2/step_0000003`.

## q9_cvc_acl_v2 step=184 elapsed=0.519h · 2026-12-16T11:05:11Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 184/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1866.9 seconds. The run has sampled 5,888 prompts and 47,104 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 924f7d6deb95f04fb4403d4d3385e2087246585ce98994b4352972d27d649c87. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.800930 |
| valid_fraction | 0.999894 |
| n_informative | 21.777174 |
| kl | 0.006774 |
| clip_fraction | 0.000067 |
| step_s | 8.939642 |
| logp_gap | 0.001027 |
| n_generated | 15378.902174 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.339202 |
| mean_flip | 0.202826 |
| gated_rate | 0.056195 |
| fn_rate | 0.023246 |
| parent_rate | 0.005838 |

SkinCon development accuracy was 88.54%, positive F1 88.03% and negative specificity 85.71% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.54% and negative specificity was 81.62% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 184 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v2/step_0000184`.

## FEEDBACK 003 stops the uncalibrated CVC at update 184 · 2026-12-16T11:06:26Z

I read [FEEDBACK/003](../FEEDBACK/003_fix_cvc_present_bias_and_normalization.md) and signaled the Qwen coordinator at step 183. The pending update committed safely at 184/600. The four generation workers and trainer returned [0, 0, 0, 0, 0]. All four optimizer, RNG and pending generation files are saved with 736 local audit packets. The 70-hour guard reports CHECKPOINTED, exit 0. The outer endpoint check correctly prevented a clinical evaluation of this partial run.

~~~
Traceback (most recent call last):
  File "<stdin>", line 9, in <module>
RuntimeError: CHECKPOINTED
~~~

This uncalibrated run is diagnostic only. It will receive no further optimization or clinical leaderboard row. Eight shards are computing training-only concept priors, original frozen SFT log-odds and the frozen base FiLM intervention pairs. I will evaluate both calibrations on the pilot A receipts with sign-preserving normalization. The model and editor weights remain unchanged.

Verified local step 184 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v2/step_0000184`.

## Start q9_occlusion_acl_v2 · 2026-12-16T11:12:34Z

Four generation ranks and four ZeRO-2 optimizer ranks started occlusion using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_occlusion_acl_v2 step=3 elapsed=0.062h · 2026-12-16T11:16:31Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.80 GiB on the reported rank. Elapsed time is 222.8 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.811198 |
| valid_fraction | 1.000000 |
| n_informative | 25.000000 |
| kl | 0.000045 |
| clip_fraction | 0.000074 |
| step_s | 9.711527 |
| logp_gap | 0.001097 |
| n_generated | 15463.000000 |

SkinCon development accuracy was 89.16%, positive F1 88.29% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 44.82% and negative specificity was 96.90% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000003`.

## q9_occlusion_acl_v2 step=25 elapsed=0.119h · 2026-12-16T11:19:55Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 25/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 428.4 seconds. The run has sampled 800 prompts and 6,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8eabaf9568e2c9478a971a1417698148de51eca38a0bc9b43444101c1be9bd5d. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.782188 |
| valid_fraction | 1.000000 |
| n_informative | 23.320000 |
| kl | 0.000749 |
| clip_fraction | 0.000122 |
| step_s | 8.161403 |
| logp_gap | 0.001204 |
| n_generated | 15087.040000 |

SkinCon development accuracy was 88.24%, positive F1 87.97% and negative specificity 83.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.46% and negative specificity was 81.52% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 25 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000025`.

## Preserve ACL Occlusion at step 25 for calibrated CVC priority · 2026-12-16T11:20:17Z

The paired Occlusion-VPMI control used the GPUs while the verifier gate was closed. I checkpointed it at step 25 to prioritize deployed verification and CVC v3. It will resume from that exact state on the ACL corpus. The four generation workers and trainer returned zero. All four saved queues have 64 continuations with aligned old-policy and reference scores. The 70-hour guard reports CHECKPOINTED and exit 0. The outer completion gate rejected premature clinical scoring as designed.

~~~
Traceback (most recent call last):
  File "<stdin>", line 9, in <module>
RuntimeError: CHECKPOINTED
~~~

This is a new format-diverse matched arm. The old filtered sensitivity run remains retired. The eight-rank verifier replay is now running.

Verified local step 25 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000025`.

## Start q9_cvc_acl_v3 · 2026-12-16T11:23:48Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_cvc_acl_v3 step=3 elapsed=0.065h · 2026-12-16T11:27:56Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 233.7 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.812500 |
| valid_fraction | 1.000000 |
| n_informative | 32.000000 |
| kl | 0.000047 |
| clip_fraction | 0.000077 |
| step_s | 14.563060 |
| logp_gap | 0.001177 |
| n_generated | 15461.000000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.296202 |
| mean_flip | 0.197873 |
| gated_rate | 0.079427 |
| fn_rate | 0.018229 |
| parent_rate | 0.005208 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 42.24% and negative specificity was 97.01% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000003`.

## q9_cvc_acl_v3 step=172 elapsed=0.547h · 2026-12-16T11:56:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 172/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1969.3 seconds. The run has sampled 5,504 prompts and 44,032 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 499204451f1335ac8e993bb247b97c5fb14ec45e6be83089aa16ba7241707c6f. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.805709 |
| valid_fraction | 1.000000 |
| n_informative | 31.866279 |
| kl | 0.007621 |
| clip_fraction | 0.000072 |
| step_s | 10.167395 |
| logp_gap | 0.001037 |
| n_generated | 15517.232558 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.443470 |
| mean_flip | 0.189727 |
| gated_rate | 0.058049 |
| fn_rate | 0.024550 |
| parent_rate | 0.006109 |

SkinCon development accuracy was 88.54%, positive F1 87.95% and negative specificity 86.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 56.37% and negative specificity was 93.38% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 172 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000172`.

## q9_cvc_acl_v3 step=200 elapsed=0.628h · 2026-12-16T12:01:42Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2261.2 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.808398 |
| valid_fraction | 0.999980 |
| n_informative | 31.870000 |
| kl | 0.008910 |
| clip_fraction | 0.000070 |
| step_s | 10.054612 |
| logp_gap | 0.001019 |
| n_generated | 15528.765000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.459082 |
| mean_flip | 0.188877 |
| gated_rate | 0.055059 |
| fn_rate | 0.024629 |
| parent_rate | 0.006172 |

SkinCon development accuracy was 88.54%, positive F1 87.87% and negative specificity 86.86% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 57.09% and negative specificity was 93.06% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000200`.

## q9_cvc_acl_v3 step=384 elapsed=1.110h · 2026-12-16T12:30:37Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 384/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 3997.2 seconds. The run has sampled 12,288 prompts and 98,304 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is cc150abf95516c83a7f04ff3580762bf229bae17d864fea627172898ae212d1b. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.817790 |
| valid_fraction | 0.999949 |
| n_informative | 31.833333 |
| kl | 0.015135 |
| clip_fraction | 0.000072 |
| step_s | 9.678632 |
| logp_gap | 0.000941 |
| n_generated | 15667.091146 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.520082 |
| mean_flip | 0.193984 |
| gated_rate | 0.042989 |
| fn_rate | 0.024089 |
| parent_rate | 0.007365 |

SkinCon development accuracy was 89.16%, positive F1 88.37% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 61.31% and negative specificity was 91.88% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 384 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000384`.

## q9_cvc_acl_v3 step=400 elapsed=1.159h · 2026-12-16T12:33:34Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4172.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.818701 |
| valid_fraction | 0.999951 |
| n_informative | 31.830000 |
| kl | 0.015497 |
| clip_fraction | 0.000075 |
| step_s | 9.655453 |
| logp_gap | 0.000938 |
| n_generated | 15660.605000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.524017 |
| mean_flip | 0.194235 |
| gated_rate | 0.042422 |
| fn_rate | 0.023730 |
| parent_rate | 0.007197 |

SkinCon development accuracy was 89.16%, positive F1 88.37% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 62.90% and negative specificity was 92.09% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000400`.

## q9_cvc_acl_v3 step=594 elapsed=1.640h · 2026-12-16T13:02:22Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 594/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5902.5 seconds. The run has sampled 19,008 prompts and 152,064 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7d58fa179bfffc89caf1c6caaab7c6804a011618a2ce4fae07f034a9f94e8a91. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.825994 |
| valid_fraction | 0.999967 |
| n_informative | 31.843434 |
| kl | 0.018981 |
| clip_fraction | 0.000082 |
| step_s | 9.363253 |
| logp_gap | 0.000884 |
| n_generated | 15472.686869 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.559421 |
| mean_flip | 0.200410 |
| gated_rate | 0.036965 |
| fn_rate | 0.023096 |
| parent_rate | 0.007418 |

SkinCon development accuracy was 89.16%, positive F1 88.29% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 58.74% and negative specificity was 92.95% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 594 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000594`.

## q9_cvc_acl_v3 step=600 elapsed=1.661h · 2026-12-16T13:03:49Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5980.8 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.826341 |
| valid_fraction | 0.999967 |
| n_informative | 31.841667 |
| kl | 0.019039 |
| clip_fraction | 0.000082 |
| step_s | 9.350896 |
| logp_gap | 0.000882 |
| n_generated | 15461.815000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.560259 |
| mean_flip | 0.199915 |
| gated_rate | 0.036816 |
| fn_rate | 0.023190 |
| parent_rate | 0.007415 |

SkinCon development accuracy was 89.47%, positive F1 88.67% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 58.39% and negative specificity was 92.84% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Start q9_occlusion_acl_v2 · 2026-12-16T13:17:10Z

Four generation ranks and four ZeRO-2 optimizer ranks started occlusion using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. This continues the verified optimizer and queue checkpoint.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

Verified local step 25 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000025`.

## q9_occlusion_acl_v2 step=25 elapsed=0.119h · 2026-12-16T13:17:18Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 25/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 428.4 seconds. The run has sampled 800 prompts and 6,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8eabaf9568e2c9478a971a1417698148de51eca38a0bc9b43444101c1be9bd5d. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.782188 |
| valid_fraction | 1.000000 |
| n_informative | 23.320000 |
| kl | 0.000749 |
| clip_fraction | 0.000122 |
| step_s | 8.161403 |
| logp_gap | 0.001204 |
| n_generated | 15087.040000 |

SkinCon development accuracy was 88.24%, positive F1 87.97% and negative specificity 83.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.46% and negative specificity was 81.52% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 25 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000025`.

## q9_occlusion_acl_v2 step=200 elapsed=0.539h · 2026-12-16T13:42:36Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.19 GiB on the reported rank. Elapsed time is 1941.9 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.805957 |
| valid_fraction | 0.999902 |
| n_informative | 21.450000 |
| kl | 0.007695 |
| clip_fraction | 0.000099 |
| step_s | 7.922598 |
| logp_gap | 0.001067 |
| n_generated | 14951.200000 |

SkinCon development accuracy was 88.24%, positive F1 87.66% and negative specificity 85.71% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.59% and negative specificity was 80.34% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000200`.

## q9_occlusion_acl_v2 step=400 elapsed=0.977h · 2026-12-16T14:08:50Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.58 GiB on the reported rank. Elapsed time is 3516.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.815605 |
| valid_fraction | 0.999893 |
| n_informative | 20.960000 |
| kl | 0.049392 |
| clip_fraction | 0.000331 |
| step_s | 7.819638 |
| logp_gap | 0.001184 |
| n_generated | 15063.465000 |

SkinCon development accuracy was 87.93%, positive F1 87.38% and negative specificity 85.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 65.71% and negative specificity was 80.88% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000400`.

## q9_occlusion_acl_v2 step=600 elapsed=1.457h · 2026-12-16T14:37:42Z

Verified the occlusion adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.58 GiB on the reported rank. Elapsed time is 5244.5 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.822962 |
| valid_fraction | 0.999518 |
| n_informative | 20.745000 |
| kl | 0.101593 |
| clip_fraction | 0.000590 |
| step_s | 8.041354 |
| logp_gap | 0.001392 |
| n_generated | 15294.473333 |

SkinCon development accuracy was 87.62%, positive F1 87.10% and negative specificity 84.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 65.07% and negative specificity was 81.84% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_occlusion_acl_v2/step_0000600`.

## Start q9_cvc_no_gate_flip_acl_v3 · 2026-12-16T14:51:02Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc_no_gate_flip using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_cvc_no_gate_flip_acl_v3 step=3 elapsed=0.065h · 2026-12-16T14:55:10Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 233.7 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.813802 |
| valid_fraction | 1.000000 |
| n_informative | 32.000000 |
| kl | 0.000048 |
| clip_fraction | 0.000195 |
| step_s | 13.108864 |
| logp_gap | 0.001119 |
| n_generated | 15475.333333 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.293443 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.018229 |
| parent_rate | 0.005208 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 43.25% and negative specificity was 97.01% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000003`.

## q9_cvc_no_gate_flip_acl_v3 step=187 elapsed=0.548h · 2026-12-16T15:24:11Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 187/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1972.7 seconds. The run has sampled 5,984 prompts and 47,872 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is ab610a67418c8a1d647ba0d98de2a006c3c7e8431a03b665b166201e802ef8ff. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.810160 |
| valid_fraction | 0.999937 |
| n_informative | 31.893048 |
| kl | 0.006290 |
| clip_fraction | 0.000069 |
| step_s | 9.345481 |
| logp_gap | 0.000995 |
| n_generated | 15258.534759 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.459668 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.024294 |
| parent_rate | 0.006308 |

SkinCon development accuracy was 89.47%, positive F1 88.67% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 59.22% and negative specificity was 93.70% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 187 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000187`.

## q9_cvc_no_gate_flip_acl_v3 step=200 elapsed=0.588h · 2026-12-16T15:26:38Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2118.3 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.812598 |
| valid_fraction | 0.999941 |
| n_informative | 31.895000 |
| kl | 0.006773 |
| clip_fraction | 0.000068 |
| step_s | 9.318524 |
| logp_gap | 0.000986 |
| n_generated | 15263.880000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.465314 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.023887 |
| parent_rate | 0.006289 |

SkinCon development accuracy was 90.09%, positive F1 89.26% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 59.01% and negative specificity was 93.48% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000200`.

## q9_cvc_no_gate_flip_acl_v3 step=393 elapsed=1.070h · 2026-12-16T15:55:32Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 393/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 3853.6 seconds. The run has sampled 12,576 prompts and 100,608 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 026edcf6b755ca5aba270cb6266a7d18b32468bebce9a05488e610c358f9fa4a. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.821992 |
| valid_fraction | 0.999940 |
| n_informative | 31.852417 |
| kl | 0.013188 |
| clip_fraction | 0.000081 |
| step_s | 9.079677 |
| logp_gap | 0.000907 |
| n_generated | 15435.027990 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.530262 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.022960 |
| parent_rate | 0.006938 |

SkinCon development accuracy was 89.47%, positive F1 88.67% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.80% and negative specificity was 89.74% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 393 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000393`.

## q9_cvc_no_gate_flip_acl_v3 step=400 elapsed=1.096h · 2026-12-16T15:57:03Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 3944.4 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.822285 |
| valid_fraction | 0.999941 |
| n_informative | 31.850000 |
| kl | 0.013383 |
| clip_fraction | 0.000081 |
| step_s | 9.073689 |
| logp_gap | 0.000907 |
| n_generated | 15436.735000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.531672 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.022891 |
| parent_rate | 0.006914 |

SkinCon development accuracy was 89.78%, positive F1 88.96% and negative specificity 89.71% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 63.58% and negative specificity was 90.49% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000400`.

## q9_cvc_no_gate_flip_acl_v3 step=599 elapsed=1.577h · 2026-12-16T16:25:55Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 599/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 5675.7 seconds. The run has sampled 19,168 prompts and 153,344 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is d7514776d2930d6ee07ff590f6952377fd6f48dd597b2d60dcd3da6dc9269bb2. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.829142 |
| valid_fraction | 0.999948 |
| n_informative | 31.849750 |
| kl | 0.017179 |
| clip_fraction | 0.000081 |
| step_s | 8.898211 |
| logp_gap | 0.000856 |
| n_generated | 15451.731219 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.570137 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.022681 |
| parent_rate | 0.007134 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 59.49% and negative specificity was 92.20% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 599 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000599`.

## q9_cvc_no_gate_flip_acl_v3 step=600 elapsed=1.587h · 2026-12-16T16:26:36Z

Verified the cvc_no_gate_flip adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 5712.4 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.829297 |
| valid_fraction | 0.999948 |
| n_informative | 31.850000 |
| kl | 0.017196 |
| clip_fraction | 0.000081 |
| step_s | 8.895243 |
| logp_gap | 0.000856 |
| n_generated | 15451.048333 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.570142 |
| mean_flip | 0.000000 |
| gated_rate | 0.000000 |
| fn_rate | 0.022643 |
| parent_rate | 0.007142 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 59.73% and negative specificity was 92.20% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_gate_flip_acl_v3/step_0000600`.

## Start q9_cvc_no_risk_acl_v3 · 2026-12-16T16:40:07Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc_no_risk using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is q9_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_cvc_no_risk_acl_v3 step=3 elapsed=0.066h · 2026-12-16T16:44:22Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 41.84 GiB on the reported rank. Elapsed time is 239.1 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.809896 |
| valid_fraction | 1.000000 |
| n_informative | 32.000000 |
| kl | 0.000048 |
| clip_fraction | 0.000111 |
| step_s | 14.636864 |
| logp_gap | 0.001081 |
| n_generated | 15450.666667 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.293261 |
| mean_flip | 0.199223 |
| gated_rate | 0.088542 |
| fn_rate | 0.000000 |
| parent_rate | 0.005208 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 41.63% and negative specificity was 96.69% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000003`.

## q9_cvc_no_risk_acl_v3 step=171 elapsed=0.548h · 2026-12-16T17:13:17Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 171/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 1972.7 seconds. The run has sampled 5,472 prompts and 43,776 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 1fcf979897af72c3ebdff7b0b6633de9a8507aa185148ce168b638f12b74ecfc. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.803385 |
| valid_fraction | 1.000000 |
| n_informative | 31.853801 |
| kl | 0.007630 |
| clip_fraction | 0.000073 |
| step_s | 10.216345 |
| logp_gap | 0.001034 |
| n_generated | 15567.292398 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.439363 |
| mean_flip | 0.189593 |
| gated_rate | 0.058776 |
| fn_rate | 0.000000 |
| parent_rate | 0.006145 |

SkinCon development accuracy was 88.54%, positive F1 87.95% and negative specificity 86.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 54.74% and negative specificity was 93.59% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 171 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000171`.

## q9_cvc_no_risk_acl_v3 step=200 elapsed=0.633h · 2026-12-16T17:18:23Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.23 GiB on the reported rank. Elapsed time is 2279.4 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.806602 |
| valid_fraction | 0.999980 |
| n_informative | 31.865000 |
| kl | 0.009001 |
| clip_fraction | 0.000076 |
| step_s | 10.119284 |
| logp_gap | 0.001017 |
| n_generated | 15598.520000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.454882 |
| mean_flip | 0.188475 |
| gated_rate | 0.055840 |
| fn_rate | 0.000000 |
| parent_rate | 0.006270 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 56.89% and negative specificity was 93.38% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000200`.

## q9_cvc_no_risk_acl_v3 step=384 elapsed=1.115h · 2026-12-16T17:47:17Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 384/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4015.1 seconds. The run has sampled 12,288 prompts and 98,304 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is cc150abf95516c83a7f04ff3580762bf229bae17d864fea627172898ae212d1b. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.816274 |
| valid_fraction | 0.999949 |
| n_informative | 31.835938 |
| kl | 0.015251 |
| clip_fraction | 0.000082 |
| step_s | 9.710932 |
| logp_gap | 0.000942 |
| n_generated | 15683.244792 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.517458 |
| mean_flip | 0.193359 |
| gated_rate | 0.043915 |
| fn_rate | 0.000000 |
| parent_rate | 0.007253 |

SkinCon development accuracy was 89.47%, positive F1 88.67% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 61.69% and negative specificity was 91.56% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 384 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000384`.

## q9_cvc_no_risk_acl_v3 step=400 elapsed=1.164h · 2026-12-16T17:50:11Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 4188.9 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.817207 |
| valid_fraction | 0.999951 |
| n_informative | 31.832500 |
| kl | 0.015669 |
| clip_fraction | 0.000082 |
| step_s | 9.682981 |
| logp_gap | 0.000938 |
| n_generated | 15677.370000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.521183 |
| mean_flip | 0.193525 |
| gated_rate | 0.043242 |
| fn_rate | 0.000000 |
| parent_rate | 0.007090 |

SkinCon development accuracy was 89.47%, positive F1 88.67% and negative specificity 89.14% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 62.07% and negative specificity was 91.24% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000400`.

## q9_cvc_no_risk_acl_v3 step=595 elapsed=1.646h · 2026-12-16T18:19:07Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 595/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5924.8 seconds. The run has sampled 19,040 prompts and 152,320 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 8c4a4d13b9fab9807b397e9583521b51322489b31859eaf59ba42b7ff3e62390. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.824127 |
| valid_fraction | 0.999967 |
| n_informative | 31.847059 |
| kl | 0.019456 |
| clip_fraction | 0.000085 |
| step_s | 9.375615 |
| logp_gap | 0.000888 |
| n_generated | 15518.833613 |
| cvc_coverage | 0.999996 |
| mean_cvc | 0.556347 |
| mean_flip | 0.200016 |
| gated_rate | 0.037743 |
| fn_rate | 0.000000 |
| parent_rate | 0.007392 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 60.78% and negative specificity was 92.31% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 595 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000595`.

## q9_cvc_no_risk_acl_v3 step=600 elapsed=1.665h · 2026-12-16T18:20:25Z

Verified the cvc_no_risk adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.59 GiB on the reported rank. Elapsed time is 5995.1 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.824466 |
| valid_fraction | 0.999967 |
| n_informative | 31.843333 |
| kl | 0.019529 |
| clip_fraction | 0.000084 |
| step_s | 9.365541 |
| logp_gap | 0.000886 |
| n_generated | 15510.761667 |
| cvc_coverage | 0.999996 |
| mean_cvc | 0.556964 |
| mean_flip | 0.199734 |
| gated_rate | 0.037728 |
| fn_rate | 0.000000 |
| parent_rate | 0.007415 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 60.91% and negative specificity was 92.20% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_no_risk_acl_v3/step_0000600`.

## Start q9_valor_acl_v2 · 2026-12-16T18:33:53Z

Four generation ranks and four ZeRO-2 optimizer ranks started valor using qwen3_5_9b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 3,968 padded tokens per minibatch. The length cap and optimizer batch are unchanged. This VALOR-style adaptation ranks frozen DermLIP similarities. Each update covers 240 dermatology completions for the visual score, with outcome and format supervision alone on 16 X-ray completions. The expert was rechecked against the local preflight.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## q9_valor_acl_v2 step=3 elapsed=0.059h · 2026-12-16T18:37:42Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 42.53 GiB on the reported rank. Elapsed time is 212.4 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.809896 |
| valid_fraction | 1.000000 |
| n_informative | 25.000000 |
| kl | 0.000049 |
| clip_fraction | 0.000077 |
| step_s | 8.424232 |
| logp_gap | 0.001141 |
| n_generated | 15473.666667 |
| valor_mean | 0.263039 |

SkinCon development accuracy was 89.78%, positive F1 88.89% and negative specificity 90.29% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 42.40% and negative specificity was 96.79% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000003`.

## q9_valor_acl_v2 step=200 elapsed=0.445h · 2026-12-16T19:00:50Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 42.92 GiB on the reported rank. Elapsed time is 1600.7 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.805762 |
| valid_fraction | 0.999980 |
| n_informative | 21.405000 |
| kl | 0.007597 |
| clip_fraction | 0.000072 |
| step_s | 6.838243 |
| logp_gap | 0.000985 |
| n_generated | 14941.485000 |
| valor_mean | 0.269016 |

SkinCon development accuracy was 89.16%, positive F1 88.45% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 62.38% and negative specificity was 89.21% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000200`.

## q9_valor_acl_v2 step=400 elapsed=0.821h · 2026-12-16T19:23:22Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 42.92 GiB on the reported rank. Elapsed time is 2953.8 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.816709 |
| valid_fraction | 0.999951 |
| n_informative | 20.715000 |
| kl | 0.023083 |
| clip_fraction | 0.000162 |
| step_s | 6.727051 |
| logp_gap | 0.000966 |
| n_generated | 14960.962500 |
| valor_mean | 0.277053 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 66.16% and negative specificity was 88.78% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000400`.

## q9_valor_acl_v2 step=600 elapsed=1.192h · 2026-12-16T19:45:48Z

Verified the valor adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 42.93 GiB on the reported rank. Elapsed time is 4290.8 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.824368 |
| valid_fraction | 0.999961 |
| n_informative | 20.226667 |
| kl | 0.033592 |
| clip_fraction | 0.000186 |
| step_s | 6.663104 |
| logp_gap | 0.000937 |
| n_generated | 15007.270000 |
| valor_mean | 0.284227 |

SkinCon development accuracy was 88.85%, positive F1 88.08% and negative specificity 88.00% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 64.26% and negative specificity was 89.85% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_valor_acl_v2/step_0000600`.

## Reconcile the original and calibrated experiment matrix references · 2026-12-17T02:43:11Z

The ledger audit passed on the current matrix. The final report preview then caught an outdated pointer in STATE. It still named the design before Feedback 003. The preview stopped at the following assertion.

~~~text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/acl/final_note.py", line 151, in <module>
    assert proof["matrix_sha256"]==acl["design"]["sha256"]==sha(ROOT/"configs/experiment_matrix.yaml")
AssertionError
~~~

Both Git objects were re-read and verified. The initial matrix at e08c0e6be583e17b5b6039525ebe6f3ed2632d55 hashed to 50dacb8e47e88109819f0f8e28157bd08e32ff61ecf7ea19e0aba7ddf0b7b9dc. The revised matrix at 067e28974ced65ef41f85fde0fc1e795ef5e0c37 hashes to b3184b9121c31c6bedce8a8a06fec567a59277ec225d6d8dbc0c7c7fa322f850. Its only changes are inside language.cvc. They retain the pilot signal and specify the two-sign SFT check, frozen shift, damping, removal of mean subtraction and exclusion of the stopped uncalibrated run. The latest matrix exactly matches the policy implemented for the full CVC arms. The STATE pointer now identifies this revision and preserves the original registration inside design.initial. No protocol, training, predictions or leaderboard data changed.
