# Lock the combined Derm7pt controls before fitting

## Specification before fitting · 2026-12-16T05:07:59Z

The aim is to compare a supervised baseline, outcome-only GRPO and occlusion V-PMI GRPO on Qwen3.5-9B after including the late release. The [source and overlap report](TASK-001_derm7pt.md) records how the 47,688 training cases and 697 validation cases were chosen. The previous fits remain fixed. All new policies share the same data, seed 2027, prompt protocol and evaluation splits. The [preflight](https://github.com/yuhos16/CausalDDx/blob/e663638ca65c2b32c11f0c88f4eb64732abe353f/scripts/check_combined_plan.py) checked every retained Derm7pt view pair, each selected criterion, diagnosis target, sampler and resume offset. Each training example from the release has three checklist findings. Each of the seven concepts appears between 135 and 165 times. The maximum image-expanded training prefix is 373 tokens.

| Source | SFT epoch 1 | Epoch 2 | Epoch 3 | GRPO groups per arm |
| --- | ---: | ---: | ---: | ---: |
| Derm1M | 44962 | 44963 | 44963 | 60252 |
| SkinCon | 1972 | 1970 | 1969 | 2673 |
| IU-Xray | 469 | 470 | 471 | 624 |
| Derm7pt | 341 | 341 | 341 | 451 |

Three epochs at global batch 64 require 746 updates each. Each epoch repeats 56 examples to fill the last batches. The supervised fit will use eight ZeRO-2 ranks with microbatch 4, LoRA rank 32, alpha 64 and learning rate 0.0002. Use the final step 2,238 adapter as the shared starting point and frozen reference. Each reinforcement fit will draw 8 answers per group at temperature 0.8 for 2,000 updates of 32 groups, a total of 512,000 responses. Use the same 512-token limit, learning rate 0.000005, KL coefficient 0.02 and reward implementation as in the [training exclusion study](TASK-002_filtered.md). The additional occlusion reward scores the observation body under real and gray images. The scheduled prompt SHA-256 is `5348a661418496f20b1bb6f293255a4f168e848688f799bceed4bda71d03018d`. There are 451 Derm7pt prompt groups per policy. Repeated training opportunities can come from the same case.

### Endpoints

Report all published cases as the primary test. Compare the final occlusion and outcome policies on both the structured SkinCon test and the structured Derm7pt checklist. Assess the proposed combination of an increase in positive F1 and a decrease in negative specificity, with paired 95% bootstrap intervals from 10,000 resamples of complete image groups or cases. Show raw prompts and image exclusions separately. Log the five nested diagnosis vote budgets on MedThinkVQA and Derm7pt for the outcome policy. Keep every invalid response in the denominator.

The live SkinCon validation covers 323 findings. The additional Derm7pt time series covers 1,274 questions including 338 positives from 182 retained cases, with a separate record at every validation boundary. It cannot enter reward, training or model selection. The retrospective 203-case validation on the older fits is distinct. The locked plan uses final checkpoints for test comparison. Three potential Derm1M placeholders remain as in the previous matched runs. No target in this training set is a single option letter A–E, an exact benign or malignant label or a numeric coordinate array. Interpret these out-of-domain answer formats with this limitation in mind.

### Run names

| Condition | Local directory under checkpoints | Planned steps |
| --- | --- | ---: |
| SFT-Only-Combined | q9_sft_derm7pt_v1 | 2238 |
| Outcome-GRPO-Combined | q9_outcome_derm7pt_v1 | 2000 |
| Occlusion-VPMI-GRPO-Combined | q9_occlusion_derm7pt_v1 | 2000 |

All model files, case-level predictions and per-rank optimizer states stay on the server. The leaderboard method suffix is `-Combined`. Run status is tracked separately from the finished tasks under `derm7pt_followup.combined`.

## Device placement and verification · 2026-12-16T05:24:43Z

The previous outcome control took 7.442 seconds per update, of which policy workers spent 0.686 seconds waiting for the concurrent generation and reference pass. The mean of the longest frozen pass on each update was 2.496 seconds. The combined outcome arm will assign the fourth reference microbatch in each group of eight to the corresponding policy device. Applied to the 40 saved queues from the earlier training run this would move 240 out of 1,829 unique sequences to the policy devices. Those counts are a scheduling check. They contain no estimate of the new model's performance.

The [implementation](https://github.com/yuhos16/CausalDDx/blob/a132cd7dfec7deb2838b8f3a1e47c429382484bf/docs/DERM7PT.md) preserves batch contents and uses a frozen reference microbatch of two. Each paired worker temporarily installs the original supervised adapter and restores the live parameters before backpropagation. The first update using a changed adapter must reproduce the token log probabilities from a full reference replay exactly. The occlusion arm uses the previous two-condition schedule including its placement checks. The first complete saves at supervised step 50 and reinforcement step 3 will be checked while the workers stay resident. Each of the three cohort configurations passed 244 CPU tests.
