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
