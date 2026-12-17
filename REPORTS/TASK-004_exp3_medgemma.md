# TASK-004 · Start mg4_sft_acl_v1

## Start mg4_sft_acl_v1 · 2026-12-16T21:41:47Z

Eight ZeRO-2 ranks started the three-epoch SFT comparison on medgemma_4b. Each rank uses 8 examples per microbatch and eight workers. The global batch is 64 and the initial learning rate is 2e-4. The development-selected adapter will seed every matched RL arm. Training uses 56,351 format-diverse questions over 47,688 source cases. The 697 held-out validation items are unchanged. The first diagnostic save is at step 3.

## Verify the three-panel editor figure for mg4_film_acl_v2 · 2026-12-16T21:41:57Z

The vector graphic for mg4_film_acl_v2 was rebuilt from the locked test audit. All 21 numeric labels match the source after one-decimal rounding. The figure and source data stay local. Reproduce with scripts/plot_acl_editor.py --family mg4 --out /225045038/CausalDDx/outputs/acl_paper/fig3_medgemma.

**Proposed caption.** Independent probes and decoder response to a single latent intervention. A shows target flip, retention of other probe predictions and preservation of co-occurring findings. B compares the frozen decoder on the target intervention and a same-direction intervention on the next concept in a fixed cycle. C reports paired probe flip differences against edits to other findings in the same direction. In the bottom row of C, controls are restricted to the other nine withheld names. Bars show 95% percentile intervals from 10,000 paired case or content-group resamples. Intervals smaller than the point symbol may be hidden. The probes and binary language queries measure different conditional effects. They do not establish a change in clinical diagnostic accuracy.

**Denominators.** Unrestricted erasure on held-out names succeeds on 66/85 initially correct positive predictions (77.65%). The restricted comparison includes 34 erasures with eligible alternatives, target 67.65% versus control 55.88%, difference +11.76 pp [+2.63, +23.08]. The corresponding **injection** contrast uses 6,151 decisions, difference +26.08 pp [+25.05, +27.14]. Positive and negative counts are markedly imbalanced.

The audit digest is a7047c97d985090bb8e21955a65e216e52eb90cb85a5e241d8bdfdce766b3657. The vector PDF digest is 23a9973062971d2465520c09f58c3548a4cad298e19d82af1297da6a021e1510.

## mg4_sft_acl_v1 step=3 elapsed=0.010h · 2026-12-16T21:42:35Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 3/2,643. Peak policy memory reached 30.02 GiB on the reported rank. Elapsed time is 37.1 seconds. On the unchanged 697-case development set the token loss at step 3 is 0.55312. The minimum is 0.55312. The last training interval processed 90.7 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000003`.

## mg4_sft_acl_v1 step=200 elapsed=0.076h · 2026-12-16T21:46:28Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 200/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 272.2 seconds. On the unchanged 697-case development set the token loss at step 200 is 0.25736. The minimum is 0.25736. The last training interval processed 61.5 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000200`.

## mg4_sft_acl_v1 step=400 elapsed=0.143h · 2026-12-16T21:50:31Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 400/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 513.4 seconds. On the unchanged 697-case development set the token loss at step 400 is 0.25451. The minimum is 0.25451. The last training interval processed 41.5 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000400`.

## mg4_sft_acl_v1 step=600 elapsed=0.207h · 2026-12-16T21:54:22Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 600/2,643. Peak policy memory reached 31.42 GiB on the reported rank. Elapsed time is 745.5 seconds. On the unchanged 697-case development set the token loss at step 600 is 0.23341. The minimum is 0.23341. The last training interval processed 63.4 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000600`.

## mg4_sft_acl_v1 step=800 elapsed=0.272h · 2026-12-16T21:58:19Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 800/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 980.9 seconds. On the unchanged 697-case development set the token loss at step 800 is 0.29854. The minimum is 0.23341. The last training interval processed 57.5 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 800 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000800`.

## mg4_sft_acl_v1 step=881 elapsed=0.300h · 2026-12-16T21:59:57Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 881/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1080.8 seconds. On the unchanged 697-case development set the token loss at step 881 is 0.27015. The minimum is 0.23341. The last training interval processed 40.8 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 881 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0000881`.

## mg4_sft_acl_v1 step=1000 elapsed=0.340h · 2026-12-16T22:02:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,000/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1222.8 seconds. On the unchanged 697-case development set the token loss at step 1000 is 0.26015. The minimum is 0.23341. The last training interval processed 63.9 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1000 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001000`.

## mg4_sft_acl_v1 step=1200 elapsed=0.406h · 2026-12-16T22:06:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,200/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1463.3 seconds. On the unchanged 697-case development set the token loss at step 1200 is 0.34135. The minimum is 0.23341. The last training interval processed 59.0 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1200 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001200`.

## mg4_sft_acl_v1 step=1400 elapsed=0.472h · 2026-12-16T22:10:15Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,400/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1699.3 seconds. On the unchanged 697-case development set the token loss at step 1400 is 0.29022. The minimum is 0.23341. The last training interval processed 46.3 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1400 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001400`.

## mg4_sft_acl_v1 step=1600 elapsed=0.537h · 2026-12-16T22:14:12Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,600/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 1933.6 seconds. On the unchanged 697-case development set the token loss at step 1600 is 0.33141. The minimum is 0.23341. The last training interval processed 62.6 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1600 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001600`.

## mg4_sft_acl_v1 step=1762 elapsed=0.591h · 2026-12-16T22:17:27Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,762/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2129.1 seconds. On the unchanged 697-case development set the token loss at step 1762 is 0.29655. The minimum is 0.23341. The last training interval processed 54.5 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1762 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001762`.

## mg4_sft_acl_v1 step=1800 elapsed=0.606h · 2026-12-16T22:18:21Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 1,800/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2182.7 seconds. On the unchanged 697-case development set the token loss at step 1800 is 0.33378. The minimum is 0.23341. The last training interval processed 62.4 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 1800 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0001800`.

## mg4_sft_acl_v1 step=2000 elapsed=0.672h · 2026-12-16T22:22:14Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,000/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2417.9 seconds. On the unchanged 697-case development set the token loss at step 2000 is 0.27451. The minimum is 0.23341. The last training interval processed 62.1 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 2000 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0002000`.

## mg4_sft_acl_v1 step=2200 elapsed=0.737h · 2026-12-16T22:26:08Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,200/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2651.8 seconds. On the unchanged 697-case development set the token loss at step 2200 is 0.29904. The minimum is 0.23341. The last training interval processed 68.4 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 2200 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0002200`.

## mg4_sft_acl_v1 step=2400 elapsed=0.803h · 2026-12-16T22:30:11Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,400/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 2892.2 seconds. On the unchanged 697-case development set the token loss at step 2400 is 0.36954. The minimum is 0.23341. The last training interval processed 57.7 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 2400 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0002400`.

## mg4_sft_acl_v1 step=2600 elapsed=0.868h · 2026-12-16T22:34:02Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,600/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 3125.4 seconds. On the unchanged 697-case development set the token loss at step 2600 is 0.29016. The minimum is 0.23341. The last training interval processed 63.3 examples/s. All matched arms use the same development-selected SFT snapshot.

Verified local step 2600 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0002600`.

## mg4_sft_acl_v1 step=2643 elapsed=0.884h · 2026-12-16T22:35:13Z

Verified the sft adapter and 8 optimizer and RNG shards on the common corpus at update 2,643/2,643. Peak policy memory reached 32.57 GiB on the reported rank. Elapsed time is 3184.2 seconds. On the unchanged 697-case development set the token loss at step 2643 is 0.29212. The minimum is 0.23341. The last training interval processed 60.3 examples/s. All matched arms use the same development-selected SFT snapshot. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 2643 at `/225045038/CausalDDx/checkpoints/mg4_sft_acl_v1/step_0002643`.

## Choose mg4_sft_acl_v1 step 2643 for all matched arms · 2026-12-16T22:38:43Z

The selected initialization is **mg4_sft_acl_v1 at step 2643**. The earlier checkpoint had to improve five-way development balanced accuracy over step 2,643 and remain below 1% unparsed in every panel.

Each adapter answered 697 retained development cases, 1,274 checklist requests and 182 separate risk questions with the same images. First answers use greedy decoding and no retries. Invalid outputs are errors. No new clinical test predictions were used for this selection.

| Adapter | Dev loss | D7 acc | D7 BAcc | D7 F1 | Mel. recall | Checklist F1 | Spec. | Skin F1 | Spec. | IU F1 | Spec. | Invalid counts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v1@600 | 0.23341 | 50.55 | 27.99 | 23.31 | 0.00 | 0.00 | 100.00 | 71.73 | 97.71 | 84.21 | 100.00 | 0/0/0/0/0 |
| mg4_sft_acl_v1@2643 | 0.29212 | 57.69 | 46.24 | 35.93 | 10.71 | 45.47 | 91.45 | 86.20 | 88.00 | 95.24 | 100.00 | 0/0/0/0/0 |

Invalid counts follow the order Derm7pt diagnosis, SkinCon, IU-Xray, Derm7pt checklist and direct risk. Diagnostic F1 is macro F1. Finding scores are positive F1 and negative specificity.

### Development risk

| Adapter | Rule | TP | TN | FP | FN | Abstain | Mal. sens. | Benign spec. | BAcc |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_sft_acl_v1@600 | direct_risk | 28 | 87 | 10 | 35 | 0 | 44.44 | 89.69 | 67.07 |
| mg4_sft_acl_v1@600 | diagnosis_risk | 3 | 92 | 4 | 56 | 5 | 4.76 | 94.85 | 49.80 |
| mg4_sft_acl_v1@2643 | direct_risk | 39 | 76 | 21 | 24 | 0 | 61.90 | 78.35 | 70.13 |
| mg4_sft_acl_v1@2643 | diagnosis_risk | 19 | 90 | 5 | 43 | 3 | 30.16 | 92.78 | 61.47 |

The binary reference includes 63 melanoma or basal cell carcinoma cases and 97 nevus or seborrheic keratosis cases. The 22 heterogeneous other cases have no forced risk label. Predictions of other for an evaluable target are abstentions and reduce the corresponding class recall. The direct question uses a separate prompt. Diagnosis risk maps the unconstrained five-way decision to the same ontology.

Local development summary digests

- mg4_sft_acl_v1@600 f03a0d6e9e2127c43af3b8e107a44eccb2cd77234ff8043dfad2eda74625a557
- mg4_sft_acl_v1@2643 2ca5af1c9103b69e452e462abd61616737d972b69b54a5d67566f0625e6768be

## Register the selected MedGemma SFT evaluation · 2026-12-16T22:38:49Z

The evaluation ID mg4_sft_acl_v2 points to mg4_sft_acl_v1 at update 2,643, with adapter SHA-256 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. The physical source completed 2,643 updates under its original guard. No extra training or duplicate checkpoint was created. Use the same adapter for SFT-Only and both fresh 600-step GRPO runs. All choices used the retained development cases.

## Start mg4_outcome_acl_v2 · 2026-12-16T22:53:08Z

Four generation ranks and four ZeRO-2 optimizer ranks started outcome using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## mg4_outcome_acl_v2 step=3 elapsed=0.079h · 2026-12-16T22:58:11Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 29.41 GiB on the reported rank. Elapsed time is 285.9 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.787760 |
| valid_fraction | 1.000000 |
| n_informative | 10.333333 |
| kl | 0.000041 |
| clip_fraction | 0.000185 |
| step_s | 7.697962 |
| logp_gap | 0.001497 |
| n_generated | 15537.666667 |

SkinCon development accuracy was 87.31%, positive F1 86.29% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 45.61% and negative specificity was 91.99% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000003`.

## mg4_outcome_acl_v2 step=200 elapsed=0.444h · 2026-12-16T23:20:06Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 32.38 GiB on the reported rank. Elapsed time is 1599.1 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.766387 |
| valid_fraction | 0.999980 |
| n_informative | 7.970000 |
| kl | 0.001792 |
| clip_fraction | 0.000223 |
| step_s | 6.472244 |
| logp_gap | 0.001442 |
| n_generated | 15394.010000 |

SkinCon development accuracy was 87.93%, positive F1 87.04% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 44.66% and negative specificity was 92.63% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000200`.

## mg4_outcome_acl_v2 step=400 elapsed=0.806h · 2026-12-16T23:41:50Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 32.63 GiB on the reported rank. Elapsed time is 2902.8 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.779902 |
| valid_fraction | 0.999932 |
| n_informative | 6.977500 |
| kl | 0.003074 |
| clip_fraction | 0.000280 |
| step_s | 6.390671 |
| logp_gap | 0.001424 |
| n_generated | 15269.122500 |

SkinCon development accuracy was 87.93%, positive F1 86.87% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 50.68% and negative specificity was 89.21% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000400`.

## mg4_outcome_acl_v2 step=600 elapsed=1.163h · 2026-12-17T00:03:20Z

Verified the outcome adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 32.63 GiB on the reported rank. Elapsed time is 4186.9 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.789186 |
| valid_fraction | 0.999941 |
| n_informative | 6.190000 |
| kl | 0.003866 |
| clip_fraction | 0.000323 |
| step_s | 6.330712 |
| logp_gap | 0.001399 |
| n_generated | 15214.138333 |

SkinCon development accuracy was 87.93%, positive F1 86.87% and negative specificity 88.57% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 52.23% and negative specificity was 88.35% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_outcome_acl_v2/step_0000600`.

## Start mg4_cvc_acl_v3 · 2026-12-17T00:17:46Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is mg4_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

## mg4_cvc_acl_v3 step=3 elapsed=0.067h · 2026-12-17T00:22:04Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 3/600. Peak policy memory reached 29.43 GiB on the reported rank. Elapsed time is 240.8 seconds. The run has sampled 96 prompts and 768 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.790365 |
| valid_fraction | 1.000000 |
| n_informative | 32.000000 |
| kl | 0.000039 |
| clip_fraction | 0.000172 |
| step_s | 13.887188 |
| logp_gap | 0.001465 |
| n_generated | 15535.666667 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.345452 |
| mean_flip | 0.095734 |
| gated_rate | 0.074219 |
| fn_rate | 0.026042 |
| parent_rate | 0.007812 |

SkinCon development accuracy was 87.62%, positive F1 86.67% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 45.35% and negative specificity was 91.67% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 3 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000003`.

## mg4_cvc_acl_v3 step=37 elapsed=0.176h · 2026-12-17T00:28:37Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 37/600. Peak policy memory reached 32.40 GiB on the reported rank. Elapsed time is 632.9 seconds. The run has sampled 1,184 prompts and 9,472 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 3c9fd27d23ce1cc50754afba652a1931993f07cbb437cf474bee1e7c02528402. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.738387 |
| valid_fraction | 0.999894 |
| n_informative | 31.891892 |
| kl | 0.000939 |
| clip_fraction | 0.000200 |
| step_s | 10.574202 |
| logp_gap | 0.001521 |
| n_generated | 15707.459459 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.275736 |
| mean_flip | 0.110963 |
| gated_rate | 0.093117 |
| fn_rate | 0.033045 |
| parent_rate | 0.008552 |

SkinCon development accuracy was 87.62%, positive F1 86.67% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 45.98% and negative specificity was 92.09% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 37 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000037`.

## Record the local pause wrapper error after step 37 · 2026-12-17T00:29:00Z

The local orchestration wrapper failed its optional hold branch after a successful checkpoint. The four generation ranks and trainer returned zero. The guard and synchronized training state both show CHECKPOINTED at update 37. The local indentation is corrected. Verification of the queued rollout precedes resumption.

~~~
  File "<stdin>", line 10
    print('Planned MedGemma pause before changing placement. End the initial segment before scoring.')
    ^
IndentationError: expected an indented block after 'if' statement on line 9
~~~

## Save MedGemma CVC queues before rebalancing frozen scoring · 2026-12-17T00:29:06Z

I held MedGemma CVC at update 37 to rebalance frozen verification across the four generation and four policy ranks. All five worker processes returned zero. All four queued groups of 64 continuations, policy and reference scores, verification partitions and optimizer states are present. The checkpoint guard reports CHECKPOINTED. No update will be discarded or repeated.

Across updates 5 to 37, one step averaged 10.304 s, with 0.034 s waiting on generation. Over the 220 seconds ending at 00:26:33 UTC, generation boards averaged 65.4–67.2% utilization and policy boards averaged 84.2–88.6%. The new allocation moves only the sixth complete verifier microbatch, when available, to the generating worker. The saved rollouts retain their original placement. The first new queue will be fully rescored against an unsplit reference, with an exact match required. The prompt schedule, seeds, frozen adapter, FiLM editor, optimization and all evaluation settings are fixed. Both guard intervals count in the resource audit.

Verified local step 37 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000037`.

## Start mg4_cvc_acl_v3 · 2026-12-17T00:29:15Z

Four generation ranks and four ZeRO-2 optimizer ranks started cvc using medgemma_4b SFT update 2643. The matched comparison uses 600 updates, 19,200 prompts and 153,600 trajectories. The matched order was checked across both backbones. The global prompt batch contains 32 distinct cases, with eight draws per prompt. Microbatches are 8 for updates and 4 for the KL computation. Decoder activation recomputation is enabled above 4,864 padded tokens per minibatch. The length cap and optimizer batch are unchanged. The sign of each observation requires agreement between both frozen SFT queries. The base FiLM difference is unchanged. Process credit uses population standard deviation plus 0.25 and no mean subtraction. The frozen verifier is mg4_film_acl_v2 with calibrated_consensus_aligned evidence. Beta 0.25, tau 1.5, flip weight 0.25, gating kappa 3.0 and FN cost 0.5 apply subject to the named ablation. This continues the verified optimizer and queue checkpoint. After the previously generated queue, only the sixth frozen scoring microbatch changes location. Both devices keep identical batch shapes and evidence inputs.

Pinned schedule SHA-256 is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Six hundred updates expose 2,400 Derm7pt diagnoses, 2,400 checklist questions, 3,600 SkinCon findings, 3,600 binary risk decisions, 3,600 choices, 2,400 additional open diagnoses and 1,200 explicit radiographic findings. Diagnostic exposures include 931 nevi, 606 melanomas, 279 basal cell carcinomas, 228 seborrheic keratoses and 356 other cases counted with multiplicity.

Verified local step 37 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000037`.

## mg4_cvc_acl_v3 step=37 elapsed=0.176h · 2026-12-17T00:29:21Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 37/600. Peak policy memory reached 32.40 GiB on the reported rank. Elapsed time is 632.9 seconds. The run has sampled 1,184 prompts and 9,472 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 3c9fd27d23ce1cc50754afba652a1931993f07cbb437cf474bee1e7c02528402. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.738387 |
| valid_fraction | 0.999894 |
| n_informative | 31.891892 |
| kl | 0.000939 |
| clip_fraction | 0.000200 |
| step_s | 10.574202 |
| logp_gap | 0.001521 |
| n_generated | 15707.459459 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.275736 |
| mean_flip | 0.110963 |
| gated_rate | 0.093117 |
| fn_rate | 0.033045 |
| parent_rate | 0.008552 |

SkinCon development accuracy was 87.62%, positive F1 86.67% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 45.98% and negative specificity was 92.09% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 37 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000037`.

## Verify exact MedGemma scoring after moving one frozen microbatch · 2026-12-17T00:36:18Z

All four ranks checked 476 adapter tensors on restoration. Step 38 consumed the four saved queues with the original placement. Step 39 replayed the newly distributed verifier scores on all four optimizer ranks. Maximum absolute error was exactly zero. The first 64 prompt batches, SFT digest and snapshot indices all match the Outcome schedule.

| Steps | Mean step (s) | Wait (s) | Generated tokens per step | Policy scoring (s) | Rollout scoring (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 5–37 | 10.304 | 0.034 | 15732 | 3.904 | 2.966 |
| 40–64 | 9.529 | 0.287 | 15855 | 2.949 | 3.262 |

These are disjoint training windows with different prompt contents. Measured step time excludes initialization, transition replay, evaluation and checkpoint saves. The full allocation will include both guard intervals. Code 37b26898e826d22b4a757c795a92c40fd78f9892 implements the placement change. Four cohort settings each passed 359 tests. The guarded clinical evaluation remains scheduled only at the 600-update endpoint.

## mg4_cvc_acl_v3 step=200 elapsed=0.644h · 2026-12-17T00:57:36Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 200/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 2319.0 seconds. The run has sampled 6,400 prompts and 51,200 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.761406 |
| valid_fraction | 0.999961 |
| n_informative | 31.840000 |
| kl | 0.010479 |
| clip_fraction | 0.000236 |
| step_s | 9.700402 |
| logp_gap | 0.001352 |
| n_generated | 16175.205000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.411372 |
| mean_flip | 0.119585 |
| gated_rate | 0.059766 |
| fn_rate | 0.034746 |
| parent_rate | 0.007852 |

SkinCon development accuracy was 88.24%, positive F1 87.42% and negative specificity 87.43% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 47.17% and negative specificity was 91.45% on 1,274 decisions from 182 cases, with 1 unparsed.

Verified local step 200 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000200`.

## mg4_cvc_acl_v3 step=400 elapsed=1.128h · 2026-12-17T01:26:38Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 400/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 4061.1 seconds. The run has sampled 12,800 prompts and 102,400 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. All four queued rollouts are saved.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.775010 |
| valid_fraction | 0.999961 |
| n_informative | 31.855000 |
| kl | 0.021704 |
| clip_fraction | 0.000294 |
| step_s | 9.098859 |
| logp_gap | 0.001258 |
| n_generated | 16298.710000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.481264 |
| mean_flip | 0.124383 |
| gated_rate | 0.045723 |
| fn_rate | 0.032324 |
| parent_rate | 0.008564 |

SkinCon development accuracy was 88.54%, positive F1 87.87% and negative specificity 86.86% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 55.68% and negative specificity was 86.54% on 1,274 decisions from 182 cases, with 0 unparsed.

Verified local step 400 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000400`.

## mg4_cvc_acl_v3 step=600 elapsed=1.580h · 2026-12-17T01:53:51Z

Verified the cvc adapter and 4 optimizer and RNG shards on the common corpus at update 600/600. Peak policy memory reached 33.62 GiB on the reported rank. Elapsed time is 5689.5 seconds. The run has sampled 19,200 prompts and 153,600 trajectories. SFT adapter SHA-256 is 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535. Prompt order SHA-256 is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5.

These diagnostics are training means.

| Quantity | Mean |
| --- | ---: |
| rollout_acc | 0.783620 |
| valid_fraction | 0.999954 |
| n_informative | 31.820000 |
| kl | 0.030360 |
| clip_fraction | 0.000380 |
| step_s | 8.708992 |
| logp_gap | 0.001223 |
| n_generated | 16322.590000 |
| cvc_coverage | 1.000000 |
| mean_cvc | 0.523333 |
| mean_flip | 0.126433 |
| gated_rate | 0.039056 |
| fn_rate | 0.031471 |
| parent_rate | 0.008802 |

SkinCon development accuracy was 88.54%, positive F1 87.87% and negative specificity 86.86% on 323 prompts with 0 unparsed. Derm7pt development checklist positive F1 was 51.13% and negative specificity was 90.38% on 1,274 decisions from 182 cases, with 0 unparsed. The 70-hour guard returned zero and the final step matches the exported state.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/mg4_cvc_acl_v3/step_0000600`.

## Audit MedGemma-4B core paired comparisons · 2026-12-17T02:08:38Z

Paired contrasts use the first unconstrained structured generation on MedGemma-4B. The comparison policy is CausalDDx after 600 updates. Every clinical prompt hash matched. Every reference and comparison point was checked against the original scores. Differences are CVC minus comparator in percentage points. Intervals are unadjusted 95% paired percentiles with 10,000 replicates and seed 2027.

### SFT-Only

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 64.05 | 68.10 | +4.05 [+0.25, +8.10] |
| Derm7pt | Balanced accuracy | 395 | 395 | 43.96 | 60.03 | +16.07 [+9.32, +22.98] |
| Derm7pt | Macro F1 | 395 | 395 | 38.13 | 55.39 | +17.26 [+11.21, +23.43] |
| Derm7pt | Melanoma recall | 395 | 395 | 22.77 | 51.49 | +28.71 [+19.80, +37.62] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.59 | 51.99 | +3.40 [+1.08, +5.92] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 93.56 | 92.35 | -1.21 [-2.03, -0.40] |
| SkinCon | Positive F1 | 31008 | 644 | 56.60 | 52.90 | -3.70 [-4.38, -3.05] |
| SkinCon | Negative specificity | 31008 | 644 | 92.35 | 90.37 | -1.98 [-2.19, -1.78] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 60.47 | 60.19 | -0.29 [-0.89, +0.33] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 91.77 | 91.20 | -0.57 [-0.77, -0.37] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 21.50 | 14.57 | -6.93 [-9.63, -4.17] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 94.43 | 87.37 | -7.06 [-7.81, -6.32] |
| DDI | Accuracy | 656 | 656 | 61.28 | 66.77 | +5.49 [+1.83, +9.30] |
| DDI | Balanced accuracy | 656 | 656 | 59.24 | 63.71 | +4.47 [-0.07, +9.03] |
| DDI | Malignant recall | 656 | 656 | 54.97 | 57.31 | +2.34 [-5.71, +10.44] |
| DDI-V-VI | Accuracy | 207 | 207 | 59.90 | 66.18 | +6.28 [-0.48, +13.04] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 57.90 | 56.17 | -1.73 [-10.35, +7.05] |
| DDI-V-VI | Malignant recall | 207 | 207 | 54.17 | 37.50 | -16.67 [-32.43, -1.59] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 72.37 | 76.70 | +4.33 [+2.80, +5.87] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 72.37 | 76.70 | +4.33 [+2.82, +5.85] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 68.53 | 67.13 | -1.40 [-3.73, +0.80] |
| MedThinkVQA | Accuracy | 720 | 720 | 44.17 | 44.72 | +0.56 [-1.53, +2.64] |
| IU-Xray | Positive F1 | 607 | 338 | 85.11 | 85.11 | +0.00 [-3.65, +3.39] |
| IU-Xray | Negative specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 47 | 33 | 12 | 12 | 1 | 1 | +0.00 [-18.75, +18.75] | +0.00 |
| nevus | 219 | 301 | 220 | 207 | 178 | 0 | 29 | -13.24 [-17.81, -8.68] | -2.65 |
| melanoma | 101 | 28 | 82 | 23 | 52 | 29 | 0 | +28.71 [+19.80, +37.62] | +5.74 |
| other | 40 | 19 | 38 | 11 | 18 | 9 | 2 | +17.50 [+2.50, +32.50] | +3.50 |
| seborrheic keratosis | 19 | 0 | 22 | 0 | 9 | 9 | 0 | +47.37 [+26.32, +68.42] | +9.47 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Outcome-GRPO 600

| Dataset | Metric | Queries | Units | Base % | CVC % | Difference [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Accuracy | 395 | 395 | 69.62 | 68.10 | -1.52 [-4.30, +1.27] |
| Derm7pt | Balanced accuracy | 395 | 395 | 55.62 | 60.03 | +4.40 [-1.12, +10.47] |
| Derm7pt | Macro F1 | 395 | 395 | 54.40 | 55.39 | +0.99 [-4.09, +6.33] |
| Derm7pt | Melanoma recall | 395 | 395 | 52.48 | 51.49 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 54.26 | 51.99 | -2.27 [-4.35, -0.32] |
| Derm7pt_findings | Negative specificity | 2765 | 395 | 91.19 | 92.35 | +1.16 [+0.38, +1.97] |
| SkinCon | Positive F1 | 31008 | 644 | 59.97 | 52.90 | -7.07 [-7.86, -6.31] |
| SkinCon | Negative specificity | 31008 | 644 | 93.55 | 90.37 | -3.19 [-3.41, -2.97] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.92 | 60.19 | -2.74 [-3.34, -2.14] |
| SkinCon_seen | Negative specificity | 24548 | 644 | 92.70 | 91.20 | -1.50 [-1.67, -1.34] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.85 | 14.57 | -11.28 [-14.94, -7.67] |
| SkinCon_unseen | Negative specificity | 6460 | 644 | 96.64 | 87.37 | -9.27 [-10.11, -8.45] |
| DDI | Accuracy | 656 | 656 | 66.16 | 66.77 | +0.61 [-2.13, +3.51] |
| DDI | Balanced accuracy | 656 | 656 | 61.97 | 63.71 | +1.74 [-1.50, +5.00] |
| DDI | Malignant recall | 656 | 656 | 53.22 | 57.31 | +4.09 [-1.71, +9.73] |
| DDI-V-VI | Accuracy | 207 | 207 | 64.25 | 66.18 | +1.93 [-2.90, +7.25] |
| DDI-V-VI | Balanced accuracy | 207 | 207 | 54.91 | 56.17 | +1.26 [-5.25, +7.76] |
| DDI-V-VI | Malignant recall | 207 | 207 | 37.50 | 37.50 | +0.00 [-11.76, +11.63] |
| Fitzpatrick17k | Accuracy | 3000 | 3000 | 76.77 | 76.70 | -0.07 [-1.07, +0.93] |
| Fitzpatrick17k | Balanced accuracy | 3000 | 3000 | 76.77 | 76.70 | -0.07 [-1.07, +0.93] |
| Fitzpatrick17k | Malignant recall | 3000 | 3000 | 66.47 | 67.13 | +0.67 [-0.92, +2.25] |
| MedThinkVQA | Accuracy | 720 | 720 | 44.31 | 44.72 | +0.42 [-1.53, +2.36] |
| IU-Xray | Positive F1 | 607 | 338 | 83.33 | 85.11 | +1.77 [+0.00, +4.68] |
| IU-Xray | Negative specificity | 607 | 338 | 99.10 | 99.46 | +0.36 [+0.00, +0.91] |

| Diagnosis | Support | Base calls | CVC calls | Base correct | CVC correct | Gained | Lost | Recall difference [95% CI] | Contribution to BAcc in pp |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| basal cell carcinoma | 16 | 28 | 33 | 10 | 12 | 2 | 0 | +12.50 [+0.00, +31.25] | +2.50 |
| nevus | 219 | 242 | 220 | 189 | 178 | 2 | 13 | -5.02 [-8.68, -1.83] | -1.00 |
| melanoma | 101 | 81 | 82 | 53 | 52 | 2 | 3 | -0.99 [-4.95, +2.97] | -0.20 |
| other | 40 | 26 | 38 | 16 | 18 | 4 | 2 | +5.00 [-7.50, +17.50] | +1.00 |
| seborrheic keratosis | 19 | 18 | 22 | 7 | 9 | 3 | 1 | +10.53 [-10.53, +31.58] | +2.11 |

The class breakdown and macro F1 interval were added after the first Outcome comparison. Each contribution is the change in recall divided by five. Gained and lost count paired changes in correctness. Rare diagnoses have small denominators. The macro F1 interval resamples joint predictions within true class, retaining false positives and invalid answers.

### Trace structure

The parser marks a complete trace only when observations, a differential and an answer are present. This test is independent of whether the requested label is recognized.

| Run | D7 % | D7 checklist % | SkinCon % | DDI % | Fitz % | VQA % | IU % | V–VI unparsed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_cvc_acl_v3 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| mg4_sft_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |
| mg4_outcome_acl_v2 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 100.00 | 0/207 |

Derm7pt diagnosis comparisons are stratified by true diagnosis. Each checklist is resampled as one lesion. SkinCon keeps all questions from one of 644 content groups together. IU-Xray preserves its 338 study groups. Other units follow their dataset manifests. Patient linkage and between-seed variation are unavailable. Interval coverage is descriptive and unadjusted for multiple comparisons. The local aggregate digest is 2d1ce5f57a9b98b2b6697a28a2990336f89baf6a2426b460bffc5e173d05b095.
