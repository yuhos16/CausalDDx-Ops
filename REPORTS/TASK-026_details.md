# TASK-026 · Audit details

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`).

## Register the intact-image anchor and the training schedule · 2026-12-24T08:31:54Z

The four policies follow FEEDBACK/033 and the original seed-2027 order. All keep 600 optimizer updates, the same frozen reader and editor per family, and the same training prompts. Derm1M retains global reader support with weight 1 and supplies zero counterfactual edits. Steps 1 through 250 use only the process and outcome objectives. Steps 251 through 600 add binding in microbatches of two unedited, cited and placebo triplets. The margin is 0.30, the Smooth-L1 transition is 0.25 and the contrast cap is 1.00. Only the target of the placebo term is detached. The live unedited score also contributes 0.50 times its negative log likelihood capped at 2.00. The process weight is 0.25 and the flip weight is zero.

The controller specified the new study after earlier test results had been reported. These benchmarks are reused. All four settings and fourteen clinical comparisons are fixed before training. We will report every assigned policy, avoid test-set tuning and retain the prior study in full. Both MedGemma arms include the original CausalDDx-GRPO-only control (`mg4_sonly_v1`) alongside the ontology variant. The new head-to-head tables report every registered endpoint. The clinical benefit of the live anchor remains a hypothesis. The single seed cannot establish variation across training runs. Case-bootstrap intervals do not cover that source of uncertainty.

C1 reuses the original SkinCon sample with digest ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. C1 and C2 will reuse all twelve sealed reference policies and evaluate the four new adapters only. The secondary BF16 and FP32 comparison adds two new MedGemma adapters. Each new label join requires a complete seal. The 241 cases with three absent major criteria include 229 non-melanomas and 12 melanomas. The intervention criteria are a separate definition. Retrospective thresholds do not establish safety or biopsy reduction.

TASK-024 stays paused and the paid API stays closed. Revision 459f3393571630aebbd07b0e886caa04105ada86. TASK-025 primary seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Secondary seal af7ebd313569d7e2929f0f7c578f3bd3dedf847bfea84a68fd57b537786514bb.

| Policy | Prefix | Unmapped | Binding coefficient | Reader SHA-256 |
| --- | --- | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | Hybrid | 1.0 | 0.02 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| mg4_anchor_hybrid_g040 | Hybrid | 1.0 | 0.04 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| q9_anchor_direct_g045 | Direct | 0.25 | 0.045 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| q9_anchor_hybrid_g045 | Hybrid | 0.25 | 0.045 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |

## Verify three domain-specific edit vocabularies and the frozen prompt order · 2026-12-24T08:32:34Z

All four settings match the fixed training recipe and seed-2027 stream. Three CPU passes produced identical receipts. Checks on all 56,351 training rows, two tokenizers and two prefix modes yielded zero token mismatches and zero empty scoring spans across 225,404 trials. Each policy produced zero eligible Derm1M pairs in 108 signed probes and 108 eligible in-domain probes. These are implementation checks. We report empirical counts separately at each checkpoint.

A direct answer prefix applies to all findings. Hybrid conditions the Derm7pt diagnosis on sampled observations. Among training rows, 44,910 Derm1M prompts retain reader support with information weight 1. None has an eligible placebo. The 341 Derm7pt diagnosis rows and 11,100 finding rows remain in scope. To clarify what domain restriction covers, the analysis will separate the training source from exact editor names, directions trained on a different source, extra IU-Xray concepts with prevalence statistics only and all other projected names. This diagnosis leaves the pre-existing citation rule intact. We will also compare the saved training queues at updates 3, 200, 250, 251 and 400 to the following updates and to the original prompt order.

The first 250 updates perform no counterfactual forward or backward pass. The remaining 350 use the registered coefficients below. The 0.30 hinge margin and Smooth-L1 term with transition 0.25 share a 1.00 cap. We then add half the unedited negative log likelihood capped at 2.00. Two triplets share a microbatch. The scalar reference and automatic differentiation agreed on 4,106 inputs, including the exact cap boundaries. The maximum discrepancies for loss, intact, cited and placebo derivatives were [0.0, 0.0, 0.0, 0.0]. The unedited target had no gradient through the placebo penalty. The unedited log-probability derivative was negative on 2,027 inputs and zero on 2,079 above the keep cap.

We replayed 4,096 response occurrences in a four-rank CPU integration test. The earlier queues saved at steps 3, 200 and 400 supplied the inputs. The same step-200 responses were exercised at both simulated update indices 250 and 251. The test used the real training tokenizer, frozen reader scores, assignment rules, collation and receipt verifier. It substituted a scalar policy and fixed features for the live model and editor. Each active entry contributed a known derivative of −1.5 before weighting. The test checked the global gradient after accounting for multiplicity, unequal rank loads, accumulation and zero-weight padding. Its two receipts agreed byte for byte. No Derm1M pair was assigned. Counts describe replay mechanics on archived training responses. They are not new policy outputs or evidence of improvement. Probe SHA-256 479d1877c43c10c9149461b28273db0e6ce74ba083a7484e4009549652a2172f.

| Policy | Queue responses | Pairs at 4 | Pairs at 250 | Pairs at 251 | Pairs at 401 | Obs | Direct | Padding passes | Max derivative error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 1024 | 0 | 0 | 103 | 109 | 45 | 167 | 17 | 6.39e-10 |
| mg4_anchor_hybrid_g040 | 1024 | 0 | 0 | 103 | 109 | 45 | 167 | 17 | 1.28e-09 |
| q9_anchor_direct_g045 | 1024 | 0 | 0 | 118 | 113 | 0 | 231 | 14 | 1.46e-09 |
| q9_anchor_hybrid_g045 | 1024 | 0 | 0 | 118 | 113 | 56 | 175 | 15 | 1.46e-09 |

We prespecify a training-only diagnostic, independent of the four primary runs. Use the archived direct finding prompts on 34 training cases per family, with 17 SkinCon, 11 Derm7pt and 6 IU-Xray cases. Preserve all 243 MedGemma and 265 Qwen assignments. Identical direct inputs can share computation, retaining their original within-case multiplicities. Average cases equally. Eligibility was determined by successful training responses from the previous study. The diagnostic does not cover diagnostic questions, unselected responses or clinical endpoints.

Measure each new adapter at 250 and 600 updates and the ontology variant of CausalDDx-GRPO-only and the earlier matched-prefix T025 reference at 600. Use the same hypothetical 0.30 margin loss for every adapter, including historical controls. Compare it with the same loss plus the capped intact term. Differentiate the three views separately to measure the cited and placebo log-likelihood gradient norms across trainable LoRA coordinates. Also differentiate both combined losses directly. The primary transfer check is the first-order change in one case's intact log likelihood along the negative loss gradient averaged over the other 33 cases. We also report own-case and full-set directions, ratios between four and twenty, and the mass with zero denominator. No model update, optimizer, clipping, benchmark labels, or tuning enters this measurement. Its design digest is 8c35d6fa84b40c23750495421e5159c19f4a3b7acf2decc6be716ef65c513df5.

We will check realized warmup agreement within each backbone using the paired training snapshots at updates 3, 200, 250, 251, 400 and 600. Compute the Frobenius norm of the difference between effective LoRA weight updates, aggregating squared distances over every adapted projection. Divide by the mean distance of the two updates from the same supervised initialization when that mean is nonzero. For each nonterminal snapshot, compare all 256 pending token sequences and truncation flags at the same draw positions. A queue saved at step n is sampled from step n−1 and feeds update n+1. Queues saved at 250 and 251 therefore precede any sampling from the first binding update. Identical seeds and prompt schedules alone do not establish identical model histories. These comparisons are descriptive and cannot change training or select a policy. Audit source SHA-256 a26ffaa34e6356a30d6d5b2c45596629fe05076829248834aa476dbfb0b61da7.

The guard pauses at any update with sampled KL above 50. It also pauses on more than 150 malformed traces in the first 200 updates or more than 150 accumulated from the start of binding at update 251. We save additional full snapshots at 250 and 251 for transition checks. The counters and prompt order persist across resume.

We register C2 arithmetic sensitivity before training. For each MedGemma adapter BF16 remains primary. A BF16 replay and a decoder promoted to FP32 after visual projection share the same request batches, edit tensors, observations and answer tokens. Six sealed controls contribute 24,306 requests per mode. The two new adapters contribute 8,102 per mode. The two sets of replay outputs must both be sealed before the secondary reference join. All contrasts use the matched 10,000 draws under seed 2027.

Eight earlier intervention artifacts matched the verifier at the original revision 64e6b00262fd224d7fa7fe828ba582832288e7b9. Their verification guard digest is 5b759d0ef5f5749d744a6cab4587758e23e392aeef0418c73d9dfb4bd5f5dced.

Design c49b9566fbcdc6f4bb67147fdc373f6fe6b8e50c261f4f0161a59a7b3677aac0. Training replay 50f1c32856c449285c79f049631204487f27558ce44a1b8b205c602d1118d87e. Revision 459f3393571630aebbd07b0e886caa04105ada86. Inference f1b1ab3d44d791fc0aa00268cd4d6cbb1cff2476ca23df7a8f7f52444d284113. Analysis 8951c98d25449e4ddbf09d66111699d731d01d8a9e70ba59cc530c6651639a90. Arithmetic 88197b77bdbef55a00929f94d311ef46246b9b5aca46ffcddc89b7aec5e1f507. Reciprocal interventions 69c6fae757cadbc3e3291de252c7fae13ea753785a2bd3c9f3264cce622ff0ce.

| Policy | λ_cf | Prefix | Unmapped | Reader | Cache |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 0.02 | Hybrid | 1.0 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| mg4_anchor_hybrid_g040 | 0.04 | Hybrid | 1.0 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| q9_anchor_direct_g045 | 0.045 | Direct | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |
| q9_anchor_hybrid_g045 | 0.045 | Hybrid | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |

| Cohort | Passed | Expected skips | Log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 2150 | 0 | 13e9fcb147672cc0be00189c72176b4dba4f7780dd71987a84100cce134f6720 |
| derm7pt_v1 | 2149 | 1 | 81995edcb89a542d8b9f4c6996414cd11e0d30e60fcdce3f15a1c8629eacb46a |
| train_filtered_v1 | 2149 | 1 | f4210295bbf7359f4661b63611765344b6e975c7743bd7d0384762c3edbb867b |
| original | 2149 | 1 | 2f884a9f850fb7308a68518b5ee3bf610f49767cf0a0725e2bbbd714d152f086 |

## Reserve screened development comparisons before the first clinical readout · 2026-12-24T08:33:21Z

The supplementary development audit uses the previously locked image screen. It will evaluate the two fixed 600-step policies and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates.

The development curator removed 124 of 697 records using the existing whole-case mask, irrespective of any model output. The remaining 573 records contribute one original question each. The Derm7pt subset adds seven finding questions per lesion. A total of 1,840 prompts per policy will be processed with greedy decoding, at most 512 new tokens, and one structured answer. Model workers receive the prompt and images with a pseudonymous key. They receive no labels. The split already supported earlier development work. It is unsuitable as a prospective external cohort.

| Development endpoint | Cases | Questions | Metrics |
| --- | ---: | ---: | --- |
| Derm7pt diagnosis | 181 | 181 | BAcc, melanoma sensitivity |
| Derm7pt checklist | 181 | 1,267 | Pos. F1, Neg. Spec. |
| SkinCon seen concepts | 301 | 301 | Pos. F1, Neg. Spec. |
| IU-Xray | 91 | 91 | Pos. F1, Neg. Spec. |

SkinCon and IU-Xray have one preselected finding per development case, with sampling conditional on the available label mix. Their denominators differ from the full clinical panels. The development fold cannot estimate unseen SkinCon performance. The 845 image slots contain 840 distinct files. On five Derm7pt cases the two slots use one file. Keep all cases as constructed, with a separate sensitivity analysis on 176 distinct-view lesions and 1,232 checklist questions. Across this screened fold and the 48,496 training paths, the pinned image index showed zero common paths, file digests or decoded pixel digests. We also rehashed the development files. This check cannot establish patient identity across sources.

The plan covers 12 policies with six fixed members per backbone. Eight reference policies contribute 14,720 previously sealed answers. The four in-domain adapters add 7,360 new answers. Each new policy uses three devices for its eight logical ranks. After both groups are complete, seal all 22,080 first responses in 96 logical shards before joining the references. An invalid response is an error in its original class. Use marginal 95% percentile intervals from 10,000 paired draws at seed 2027. Resample lesions within diagnosis and carry each lesion's seven criteria together. Within each of the other two datasets resample cases by reference finding polarity. Use the same sampled indices across all policies. For each backbone, compare each in-domain policy with the earlier v1 reference and the second policy with the first. The ordering is fixed before scoring. These are descriptive comparisons on a reused development fold. There is no composite endpoint, checkpoint promotion or parameter change.

| Backbone | First policy | Second policy | Reported direction |
| --- | --- | --- | --- |
| mg4 | MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | first minus second |
| mg4 | MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | first minus second |
| mg4 | MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | first minus second |
| q9 | Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | first minus second |
| q9 | Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | first minus second |
| q9 | Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | first minus second |

Development design b0370e8ddfb91a90c8484587aca53566a89fd7817851f7adb4e749a94c36cfd3. Mask 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. Prompt projection 18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940. Image digest 1c08178355b13e41c9e1d7bc228b4dd8c486dcbacce84fee38763f1e4cfe4afd. Code 459f3393571630aebbd07b0e886caa04105ada86. The full regression passed 2150 tests in the ACL cohort. Each other cohort has one expected skip. Previous seal cf612778e8d0a83f85285b33d2ccb09e6703d5bc78a804a3128a49e6bf1fad26.

## Start mg4_anchor_hybrid_g020 · 2026-12-24T08:33:42Z

The 70-hour guard registered mg4_anchor_hybrid_g020 at 2026-12-24T08:33:40.691307+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.02 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## mg4_anchor_hybrid_g020 step=3 elapsed=0.072h · 2026-12-24T08:38:55Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.04%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,658 tokens. Mean update time was 18.82 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter be5659d9c5b9df0ced1dd130dca55861a10bd1150f6af124cc8998c8285eca68. Snapshot c0b201b3339fbf847cd04e85d4ce0e7d38001b8579b3c15f59567c6bb5c24ebb across 17 files. Audit 96537401e6c879c5fc6e32df6f070e4a59bf3973e6d6ce6f6a24740a92093bdc. Signed rank receipts 947f509c7e9078f8150075cd279a349d7ab8b906982753de7082fe356389a617.

The independent receipt calculation verified 1,295 directed observations, 2 repeated observations, 68 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.80529e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Register the fixed development likelihood comparison · 2026-12-24T08:55:08Z

We will measure the likelihood of the correct answer on 573 screened development cases at fixed checkpoints. This supplementary check addresses whether the probability assigned to a correct answer falls during training. It cannot select a model, change the training schedule or replace a free first answer. The registered clinical evaluation and the training release are unchanged.

Use the original unedited development inputs for 181 Derm7pt diagnoses, 301 SkinCon findings and 91 IU-Xray findings. The separately derived checklist is outside this comparison. Each frozen policy scores all 1,689 candidate answer strings without a reference key, sampled observations, closing tag or new generations. Every string uses the same direct prefix and joint tokenization as the direct binding loss. All alternatives within a question start at the same third-token boundary and are prefix free. Each backbone uses its original screened order and frozen BF16 visual projections. The common direct prefix can differ from the prefix used in hybrid diagnosis training.

For each of the four new policies use steps 200, 250, 400 and 600. For CausalDDx-GRPO-only (ontology) and the fixed prior comparison use 200 and 600. The prior comparison is the TASK-025 hybrid 0.025 policy on MedGemma and the direct 0.045 policy on Qwen. The score files for all twelve snapshots in each family must be sealed before joining that family's development answers.

The main diagnostic is the change from 250 to 600 in mean negative log likelihood of the correct answer span, in nats. Also report the loss after normalizing within the option set and the share of examples strictly above the two-nat cap. Lower loss indicates greater support. For each comparator show the difference at 600 and the difference between the two 200-to-600 changes. Report the whole panels, the two-distinct-file sensitivity subset of Derm7pt and positive strata. The diagnosis positive stratum includes melanoma and basal cell carcinoma. The finding positive stratum includes present answers. Reuse the fixed seed 2027 and 10,000 paired, target-stratified case draws. Intervals are descriptive and unadjusted. The method comparisons vary several factors and do not identify the isolated effect of the likelihood term.

The real-input CPU rehearsal verified cached prompt alignment and token boundaries for both backbones with a stand-in scorer. An artificial 24-snapshot fixture checked 924 estimates and rejected altered scores. These are engineering checks. No new model results have been read. The supplementary source is on `analysis/task026-development-likelihood` at cf79dc06e4e5c69d87b0cb98da3e94b0948b0075. Training stays at 459f3393571630aebbd07b0e886caa04105ada86. Plan SHA-256 36df43023318dbdee0e5039db827e7ac90165c28c85827b878156aa7e0db166d. Program digest 9b4cfe59aad40d8d283bf77971afc0c706ba93428969db4df081fd2fefb88cf2. Screened input commitment 18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940.

| Regression cohort | Tests passed | Log digest |
| --- | --- | --- |
| derm7pt_acl_v1 | 2186 | 4352fbdbb4cf0fbd6d49872206255d3993f71c8900df5a0ef35badddcae882c6 |
| derm7pt_v1 | 2185 | 668b3aa7e307b2d3f3f2072c4e4fbda516d64a02f3113a24f0a80c275d9667cb |
| train_filtered_v1 | 2185 | 6b12fd9a803b92b5913865584b284f199890c96007fb749ce4204b4628fbb23f |
| original | 2185 | 90077521afcda617fec4ff77f6af374a6b8de0418ab3adb5689991a5ca3f3b0d |

| Verification | Guard receipt |
| --- | --- |
| design | ffc2a33ecedbbf0ce64c78c241c1c4f662d0e91ec2a26059306600da81da8796 |
| design_verify | 456edc105d0aa7692957094797e366c7a5be6436d955479d2112416c0635bf4f |
| fixture_a | 047eb6db21d909d4b839ec5f597639ede6e497fe881f5c5edd68f39d76297120 |
| inputs_e | 94d05f9f682e1040bc8c1f1a1f8db52534ef82756bf540629f881770feb40a7e |
| regression | a346c777857bba5fa4cac9c9021ba56e40d6a21d54a85907343660e1c8863b4c |
| unit_a | 24496665c09051bd9fb2c21345716a74622fc22afaa8e8510e6fa89d2b5b54f9 |

## mg4_anchor_hybrid_g020 step=106 elapsed=0.545h · 2026-12-24T09:07:18Z

Verified 106 optimizer updates and 27,136 sampled responses. Mean training accuracy was 75.56%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,663,338 tokens. Mean update time was 16.58 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4f7ccdff7e740e6eac8a1eb05421b0b7b175ad3406ce01ef6ef47f411662f606. Adapter ee5a63217b5f674fe91e1bb008daa68adb171659f4bab6299b02bcb40e713b35. Snapshot cca7fdd029ed01e9f24558b2af49fb0af60a59922bbb928488f5b701c5d10ada across 17 files. Audit 6206203540ce8ca0ca3fb4be2e238cc66e23719415af6b287da0c0e8b6ded8b3. Signed rank receipts 137a2f8386b16d1ac343513eb6c39655d9d058015471ec6941bdfcf0733e077b.

The independent receipt calculation verified 46,093 directed observations, 23 repeated observations, 2,134 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00984189. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 106 was 0.000. The first 106 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_anchor_hybrid_g020 step=200 elapsed=0.964h · 2026-12-24T09:32:27Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.33%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,156,331 tokens. Mean update time was 16.30 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 76a66827d9e9c5356103bd36be1c04cbbcb0d38b7ea54fbdb48226f9fa34410f. Snapshot c1f0e8eade4a6d720e3ffa904ca8b9ee79a48e390fef8dbd553740e66d5d95e9 across 17 files. Audit ede7b9a32cfe840f315e7bd4d0f9c1aec3fb902ef7d71b5c41e3325d0868c7fc. Signed rank receipts ef852ba6a52a48209fcc9904c1388a938962e2f795753d385934aeda2fa1b86d.

The independent receipt calculation verified 87,344 directed observations, 89 repeated observations, 3,121 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0424216. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Measure utilization by GPU role through step 200 · 2026-12-24T09:33:02Z

On the first MedGemma run, the two dedicated rollout engines averaged 36.34% across the two cards. The shared engine averaged 75.10%, and the four policy ranks averaged 73.75%. Rank 0 spent 60.1792% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 199 | 16.259 | 9784.65 | 10929.97 | 12011.31 | 60.1792% | 15.709 | 8.61 | 32.65 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 2026-12-24T08:37:42.000Z | 2026-12-24T09:31:45.000Z | 3243.0 | 3241.75 | 0 | 63.25 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 0 | Rollout 0 | 36.007 | 35.793 | 80.76 | 80.7957 | 1.183 | 0 |
| mg4_anchor_hybrid_g020 | 1 | Rollout 1 | 36.68 | 35.093 | 80.723 | 80.7957 | 1.135 | 0 |
| mg4_anchor_hybrid_g020 | 2 | Rollout 2 and 3 | 75.101 | 74.337 | 80.655 | 80.6573 | 1.135 | 0 |
| mg4_anchor_hybrid_g020 | 3 | Policy 0 | 86.222 | 86.615 | 71.216 | 72.6984 | 1.16 | 0 |
| mg4_anchor_hybrid_g020 | 4 | Policy 1 | 86.459 | 88.127 | 69.874 | 71.9048 | 1.185 | 0 |
| mg4_anchor_hybrid_g020 | 5 | Policy 2 | 69.69 | 71.233 | 69.887 | 71.4571 | 1.185 | 0 |
| mg4_anchor_hybrid_g020 | 6 | Policy 3 | 52.617 | 53.778 | 70.299 | 71.9862 | 1.183 | 0 |

Summary d9c477ed7d30b2c1c2ad6123df3e4ed1b1f8afd959404ea75f56bac0cf13c36d. Source-window digests for the one-second and ten-second logs are 8a2616c5b022877578e7cccd1ef7db502186eb3e8d222bcccadbcc5d3b37b6ad and 4caaef937730689fddf6ab431fcaf69f1ab881da7cfeb2568aa645861e926316. A second guarded computation independently reread both streams and matched the summary byte for byte.

## mg4_anchor_hybrid_g020 step=250 elapsed=1.188h · 2026-12-24T09:45:57Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 76.66%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,965,109 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 858bc8c3b5379a3df1263276c89c17f8323cc0a755d125d42532507c4fe1893b. Adapter 7ad4bafb1437f64d2c7be9ebe3d71b212731882b3731c430ed043a3aaa9d0d97. Snapshot bcb611d8754b4ebe4eb47dfabc7d268117cb8c322f02c4665823d41a68ec930e across 17 files. Audit e994738205677fadc0416209e8664687191172a479a9a181c045184b6321e0f7. Signed rank receipts 2d15ab68b04d794df06b6014bd5225f9b24b9d901db6195c1da8180d475e6b78.

The independent receipt calculation verified 109,878 directed observations, 99 repeated observations, 3,582 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0424216. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 250 was 0.000. The first 250 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_anchor_hybrid_g020 step=251 elapsed=1.194h · 2026-12-24T09:46:39Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 76.71%, with 8 invalid traces and 0 at the token limit. The ranks generated 3,980,836 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order bdf03a675c9a8612d4457e72685d87b93eced73534958ed99995fb282ee7c595. Adapter 67fdccd6afd01e552fbe92a4ea6077cb776798a2d2b8e4d1c9cff6883cc2df3c. Snapshot 1459d8b680f74bc06fbf58d4101a0bc17d99033548e4b904ae1097ec9db77069 across 17 files. Audit 5c1173d458447bdccdcef78f1c7b9f15a05e2f7c6719e60ba0dc4069424eb26d. Signed rank receipts ee0614fcbd817afd7d00cd20e9bd9a49972973445a64c004965ddcebd3880d29.

The independent receipt calculation verified 110,304 directed observations, 99 repeated observations, 3,584 attenuated responses and 125 cited and placebo comparisons. Positive unscaled contrasts occurred on 69 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.002390, mean placebo minus cited log probability 0.013406, active fraction 0.002582, and mean squared placebo drift 0.009364. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 29 observation-conditioned and 96 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0424216. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 251 was 0.020. The first 250 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 1 | 0.02 | 3.164960 | 0.464023 | 0.367846 | 0.599858 | 2.350328 | 23.200 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.90335 |
| 251 | 0.02 | 125 | 3.16496 | 0.59986 | 2.35033 | 32.90335 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 61 |
| SkinCon | 48 |
| IU-Xray | 16 |

## mg4_anchor_hybrid_g020 step=355 elapsed=1.670h · 2026-12-24T10:14:49Z

Verified 355 optimizer updates and 90,880 sampled responses. Mean training accuracy was 77.16%, with 32 invalid traces and 0 at the token limit. The ranks generated 5,667,095 tokens. Mean update time was 16.32 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cecb7e13bd8c128e7fc35ff7326594069be0aacf842f92633d23c77f2a32c31d. Adapter 1d081b41ea85ae1d706fdafa0b0aac635bf4fc4e427b33635438f3b8349ccd8f. Snapshot afaa76faf346ab0775cc06c6a819fa83e00b1a8c0c333a314ae5b0b698a47ef7 across 17 files. Audit bb8ca975953a14625e25456ebd2eceaf60ff025d44a812133a8c283ff48102f1. Signed rank receipts f52adab6e30ef13d2e32892dc19cb9f59810ff525f9e6574b1ce0f51645a017c.

The independent receipt calculation verified 157,339 directed observations, 115 repeated observations, 4,330 attenuated responses and 11,624 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,244 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.138471, mean placebo minus cited log probability 1.209878, active fraction 0.207356, and mean squared placebo drift 1.391460. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 2,353 observation-conditioned and 9,271 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.049866. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 355 was 0.020. The first 250 updates had zero interventions. The active phase has 105 updates and 24 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 105 | 0.02 | 12.540089 | 0.287321 | 0.324503 | 0.468163 | 4.704460 | 13.783 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.90335 |
| 251 | 0.02 | 125 | 3.16496 | 0.59986 | 2.35033 | 32.90335 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5176 |
| SkinCon | 4801 |
| IU-Xray | 1647 |

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 355 · 2026-12-24T10:20:12Z

At updates 251–355 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 1578/2353 (67.06%) diagnosis pairs and 45/9271 (0.49%) finding pairs. All three score derivatives of the binding loss were zero for 1177/2353 (50.02%) diagnosis pairs and 36/9271 (0.39%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 6 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 1169 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 11624 | 1534 | 1425 | 12.6849 | 0.0000 | 66.2500 | 1623 | 1382 | 1205 | 1213 | 8199 |
| Diagnosis | 2353 | 345 | 236 | 62.5491 | 64.2500 | 150.9000 | 1578 | 1190 | 1169 | 1177 | 462 |
| Finding | 9271 | 1189 | 1189 | 0.0292 | 0.0000 | 0.0000 | 45 | 192 | 36 | 36 | 7737 |
| Observation prefix | 2353 | 345 | 236 | 62.5491 | 64.2500 | 150.9000 | 1578 | 1190 | 1169 | 1177 | 462 |
| Direct prefix | 9271 | 1189 | 1189 | 0.0292 | 0.0000 | 0.0000 | 45 | 192 | 36 | 36 | 7737 |
| Derm7pt diagnosis | 2353 | 345 | 236 | 62.5491 | 64.2500 | 150.9000 | 1578 | 1190 | 1169 | 1177 | 462 |
| Derm7pt finding | 2823 | 374 | 374 | 0.0610 | 0.0000 | 0.0067 | 28 | 71 | 20 | 20 | 2066 |
| SkinCon finding | 4801 | 609 | 609 | 0.0205 | 0.0000 | 0.0000 | 17 | 114 | 16 | 16 | 4040 |
| IU-Xray finding | 1647 | 206 | 206 | 0.0000 | 0.0000 | 0.0000 | 0 | 7 | 0 | 0 | 1631 |
| Formatted | 11618 | 1533 | 1425 | 12.6914 | 0.0000 | 66.4750 | 1623 | 1382 | 1205 | 1213 | 8195 |
| Malformed with a correct answer | 6 | 4 | 4 | 0.0000 | 0.0000 | 0.0001 | 0 | 0 | 0 | 0 | 4 |
| Derm7pt diagnosis, melanoma | 550 | 82 | 61 | 34.0793 | 0.0015 | 121.6375 | 216 | 175 | 162 | 162 | 84 |
| Derm7pt diagnosis, basal cell carcinoma | 345 | 45 | 18 | 57.2014 | 65.5000 | 119.3500 | 276 | 210 | 203 | 205 | 8 |
| Derm7pt diagnosis, nevus | 984 | 142 | 121 | 102.5682 | 96.7188 | 161.7500 | 984 | 744 | 744 | 748 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 102 | 23 | 11 | 76.2045 | 72.5000 | 125.7500 | 102 | 60 | 60 | 62 | 0 |
| Derm7pt diagnosis, other | 372 | 53 | 25 | 0.0001 | 0.0000 | -0.0000 | 0 | 1 | 0 | 0 | 370 |
| Derm7pt finding, absent | 2503 | 322 | 322 | 0.0364 | 0.0000 | 0.0003 | 9 | 35 | 7 | 7 | 2018 |
| Derm7pt finding, present | 320 | 52 | 52 | 0.2535 | 0.0012 | 0.3957 | 19 | 36 | 13 | 13 | 48 |
| SkinCon finding, absent | 3167 | 401 | 401 | 0.0238 | 0.0000 | 0.0000 | 11 | 76 | 10 | 10 | 2688 |
| SkinCon finding, present | 1634 | 208 | 208 | 0.0142 | 0.0000 | 0.0000 | 6 | 38 | 6 | 6 | 1352 |
| IU-Xray finding, absent | 1440 | 180 | 180 | 0.0000 | 0.0000 | 0.0000 | 0 | 5 | 0 | 0 | 1432 |
| IU-Xray finding, present | 207 | 26 | 26 | 0.0000 | 0.0000 | 0.0000 | 0 | 2 | 0 | 0 | 199 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1061 | 45.5619 | 666 | 537 | 252 |
| 251-300 | Derm7pt/finding | 1364 | 0.0930 | 17 | 14 | 866 |
| 251-300 | SkinCon/finding | 2291 | 0.0191 | 6 | 6 | 1824 |
| 251-300 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 776 |
| 301-350 | Derm7pt/disease | 1189 | 76.9510 | 824 | 570 | 201 |
| 301-350 | Derm7pt/finding | 1310 | 0.0324 | 11 | 6 | 1080 |
| 301-350 | SkinCon/finding | 2270 | 0.0240 | 11 | 10 | 2008 |
| 301-350 | IU-Xray/finding | 775 | 0.0000 | 0 | 0 | 775 |
| 351-355 | Derm7pt/disease | 103 | 71.2831 | 88 | 62 | 9 |
| 351-355 | Derm7pt/finding | 149 | 0.0201 | 0 | 0 | 120 |
| 351-355 | SkinCon/finding | 240 | 0.0006 | 0 | 0 | 208 |
| 351-355 | IU-Xray/finding | 80 | 0.0000 | 0 | 0 | 80 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 1.6653e-16. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input bb8ca975953a14625e25456ebd2eceaf60ff025d44a812133a8c283ff48102f1. Slice summary 395f830ae3c21492a84d303a8f4c205ddda7b2b3940685372728cd78d0f621b8. Autograd summary a36a2b904daa9a96d5fde9dfcd38cafa7c99ace4c72deb5a45ccbb978590c84b.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_mg4_anchor_hybrid_g020_355 | 9c06ee8e5e6e4da7ae631e09a7aff5aea6b52a0ab6f122611c996c306cedd3c9 |
| capgrad_mg4_anchor_hybrid_g020_355_verify | 15715440a9103f2a7f606415734f1cd8528bb43180e1de3aa6d6ab19c3ab8214 |
| caps_mg4_anchor_hybrid_g020_355 | f74a868e3ddf45f63bfa1ace9c4a417c12f1e190f58d1b97fdb83f9caa59831c |
| caps_mg4_anchor_hybrid_g020_355_verify | a088dd98a08db8bc2b9167fb05eebcfde23ad6291db6bb8b428b76e53eb289a5 |

## mg4_anchor_hybrid_g020 step=400 elapsed=1.876h · 2026-12-24T10:27:06Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.39%, with 32 invalid traces and 0 at the token limit. The ranks generated 6,390,194 tokens. Mean update time was 16.33 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter f8bab7a979cdc1596aa269c142b7a6ab022e5d975d1b8eb17460755775d55412. Snapshot 31e1a0fa2664d745eb61bad02827e52176de2298b0ebee9e5219b43b93aba8ae across 17 files. Audit 5b32a68f3cf223977951a48d6c433fe560386d79f2070b38b17fd03640866a89. Signed rank receipts d6e41ee3eb94b02bacdc6f355ae7cda39067c72f13fd61fb90262396852a0f01.

The independent receipt calculation verified 177,327 directed observations, 126 repeated observations, 4,616 attenuated responses and 16,666 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,502 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.179083, mean placebo minus cited log probability 1.699207, active fraction 0.259536, and mean squared placebo drift 2.433869. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,422 observation-conditioned and 13,244 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0534171. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.020. The first 250 updates had zero interventions. The active phase has 150 updates and 24 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 150 | 0.02 | 16.244663 | 0.303444 | 0.325832 | 0.477554 | 6.490317 | 14.595 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.90335 |
| 251 | 0.02 | 125 | 3.16496 | 0.59986 | 2.35033 | 32.90335 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 7436 |
| SkinCon | 6874 |
| IU-Xray | 2356 |

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 400 · 2026-12-24T10:28:09Z

At updates 251–400 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 2397/3422 (70.05%) diagnosis pairs and 66/13244 (0.50%) finding pairs. All three score derivatives of the binding loss were zero for 1699/3422 (49.65%) diagnosis pairs and 46/13244 (0.35%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 6 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 1687 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 16666 | 2193 | 1979 | 16.4613 | 0.0000 | 85.1250 | 2463 | 2002 | 1733 | 1745 | 11835 |
| Diagnosis | 3422 | 499 | 285 | 80.0533 | 83.5312 | 170.3688 | 2397 | 1716 | 1687 | 1699 | 661 |
| Finding | 13244 | 1694 | 1694 | 0.0303 | 0.0000 | 0.0000 | 66 | 286 | 46 | 46 | 11174 |
| Observation prefix | 3422 | 499 | 285 | 80.0533 | 83.5312 | 170.3688 | 2397 | 1716 | 1687 | 1699 | 661 |
| Direct prefix | 13244 | 1694 | 1694 | 0.0303 | 0.0000 | 0.0000 | 66 | 286 | 46 | 46 | 11174 |
| Derm7pt diagnosis | 3422 | 499 | 285 | 80.0533 | 83.5312 | 170.3688 | 2397 | 1716 | 1687 | 1699 | 661 |
| Derm7pt finding | 4014 | 529 | 529 | 0.0718 | 0.0000 | 0.0041 | 49 | 100 | 30 | 30 | 3042 |
| SkinCon finding | 6874 | 870 | 870 | 0.0165 | 0.0000 | 0.0000 | 17 | 166 | 16 | 16 | 5800 |
| IU-Xray finding | 2356 | 295 | 295 | 0.0000 | 0.0000 | -0.0000 | 0 | 20 | 0 | 0 | 2332 |
| Formatted | 16660 | 2192 | 1979 | 16.4672 | 0.0000 | 85.2500 | 2463 | 2002 | 1733 | 1745 | 11831 |
| Malformed with a correct answer | 6 | 4 | 4 | 0.0000 | 0.0000 | 0.0001 | 0 | 0 | 0 | 0 | 4 |
| Derm7pt diagnosis, melanoma | 795 | 119 | 65 | 54.8979 | 4.0182 | 158.2094 | 400 | 324 | 303 | 303 | 94 |
| Derm7pt diagnosis, basal cell carcinoma | 494 | 65 | 18 | 83.0339 | 85.1250 | 155.6687 | 425 | 305 | 298 | 301 | 8 |
| Derm7pt diagnosis, nevus | 1437 | 205 | 164 | 123.1136 | 133.6250 | 184.6500 | 1437 | 1010 | 1010 | 1017 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 135 | 32 | 13 | 91.5964 | 81.5625 | 150.7000 | 135 | 76 | 76 | 78 | 0 |
| Derm7pt diagnosis, other | 561 | 78 | 25 | 0.0001 | 0.0000 | 0.0000 | 0 | 1 | 0 | 0 | 559 |
| Derm7pt finding, absent | 3503 | 449 | 449 | 0.0275 | 0.0000 | 0.0000 | 9 | 40 | 7 | 7 | 2946 |
| Derm7pt finding, present | 511 | 80 | 80 | 0.3754 | 0.0009 | 1.1369 | 40 | 60 | 23 | 23 | 96 |
| SkinCon finding, absent | 4658 | 588 | 588 | 0.0184 | 0.0000 | 0.0000 | 11 | 121 | 10 | 10 | 3952 |
| SkinCon finding, present | 2216 | 282 | 282 | 0.0125 | 0.0000 | 0.0002 | 6 | 45 | 6 | 6 | 1848 |
| IU-Xray finding, absent | 2040 | 255 | 255 | 0.0000 | 0.0000 | 0.0000 | 0 | 12 | 0 | 0 | 2024 |
| IU-Xray finding, present | 316 | 40 | 40 | 0.0000 | 0.0000 | -0.0000 | 0 | 8 | 0 | 0 | 308 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1061 | 45.5619 | 666 | 537 | 252 |
| 251-300 | Derm7pt/finding | 1364 | 0.0930 | 17 | 14 | 866 |
| 251-300 | SkinCon/finding | 2291 | 0.0191 | 6 | 6 | 1824 |
| 251-300 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 776 |
| 301-350 | Derm7pt/disease | 1189 | 76.9510 | 824 | 570 | 201 |
| 301-350 | Derm7pt/finding | 1310 | 0.0324 | 11 | 6 | 1080 |
| 301-350 | SkinCon/finding | 2270 | 0.0240 | 11 | 10 | 2008 |
| 301-350 | IU-Xray/finding | 775 | 0.0000 | 0 | 0 | 775 |
| 351-400 | Derm7pt/disease | 1172 | 114.4252 | 907 | 580 | 208 |
| 351-400 | Derm7pt/finding | 1340 | 0.0888 | 21 | 10 | 1096 |
| 351-400 | SkinCon/finding | 2313 | 0.0066 | 0 | 0 | 1968 |
| 351-400 | IU-Xray/finding | 789 | 0.0000 | 0 | 0 | 781 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 1.6653e-16. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 5b32a68f3cf223977951a48d6c433fe560386d79f2070b38b17fd03640866a89. Slice summary 315ab43a510940149aacaae1be6e110646689c83fb06f1f337b54befec19a667. Autograd summary 1f52d8c36d8d2241579dba246e316a7efa8871f14f49d9e37a3dc01490ed6839.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_mg4_anchor_hybrid_g020_400 | c82a2498f512979951e299ed16c6668247639ec45c569dc1981e42a64c38eaa5 |
| capgrad_mg4_anchor_hybrid_g020_400_verify | 1de1dde7ca64c71d28b7da21e811ff6119d71fb05620216811b9f49818c3f248 |
| caps_mg4_anchor_hybrid_g020_400 | 5047b3232135f6c10872f08954bc7e39d6e4ee96a858956a185c8d7f620406b7 |
| caps_mg4_anchor_hybrid_g020_400_verify | ea1839adf784e52f84b0faeb89dd9b48729cd2f7636881978c28268376e5274a |

## Register the matched training diagnosis context replay · 2026-12-24T10:37:26Z

The first two binding updates of mg4_anchor_hybrid_g020 yielded 46 assigned training diagnosis pairs from seven prompt occurrences. In every pair the sampled differential contained the correct label string. None of the observation prefixes contained it. The binding prefix skipped 14 to 19 tokens before the same scored label tokens. This prompted an exploratory comparison of fixed contexts on unchanged training images. No scores from this replay have been observed.

Of 64 diagnosis draws at updates 251 and 252, 46 answered correctly and all 46 contributed assigned pairs. Exactly 36 of these pairs exceeded the intact NLL cap. Each answer matched the joint tag and label suffix, including the position at which scoring begins. All 46 sampled context token sequences were exactly recovered by re-encoding just the intervening text in this subset. Explicit label mention uses case-insensitive whole words. That definition includes the ambiguous word "other". A separate named-diagnosis slice excludes it. Neither matching nor replacing the literal string rules out synonyms or clinical cues.

The same diagnostic will cover the four locked policies, using only queues saved at steps 250, 251 and 400 and the assigned Derm7pt diagnosis pairs from the following updates. The sampled draws use the generation snapshot one update behind the saved adapter. Each replay evaluates the adapter at the saved step, before the next optimizer update. No comparison uses the sampler's own log probabilities. Raw training scores and the replay can differ with BF16 kernels and batch shapes. Both the absolute differences and crossings of the cap will be retained.

The seven contexts are a direct answer, sampled observations alone, the same observations with empty differential tags, the same observations with neutral differential text, the exact sampled path to the label, the re-encoded differential and a matched re-encoding with literal target mentions replaced by "the condition". The last comparison changes text and can change length. The sampled path can contain the answer in plain text. Its result cannot measure visual grounding. No replacement text is used to train a model, choose a policy, set a threshold or score a clinical endpoint.

Each input uses unedited cached visual tokens. A five-option batch measures the summed negative log likelihood of the answer span with the same joint token boundary at temperature one, excluding the closing tag. A second worker independently scores only the correct answer. The analysis will retain the observed multiplicity, report prompt-weighted means as a sensitivity check, count ties explicitly and compare contexts only where both spans exist. Missing or unaligned paths have their own denominator. The design is exploratory and conditional on correct assigned training trajectories. It does not identify an intervention effect on an unselected population.

The analysis branch is analysis/task026-training-diagnosis-context at ba2425ffeffc4c9eee88c602512f874cce7f822c. All 49 new tests passed. The regression counts were 2,199 for the ACL cohort and 2,198 with one expected skip for each of the other three cohorts. Real training features with synthetic scores exercised all 46 draws. A four-arm fixture checked 11,604 summary fields across 216 synthetic draws and rejected eight modified result files. The fixture compares the newly calculated seal with the original bytes and checks original worker hashes. Input summary f6fc2b02269c108e7a518af3d528f387b2df298c170b741ca0ffec2623ae028c. Design bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690.

| Verification job | Guard SHA-256 |
| --- | --- |
| dx_context_mg4_anchor_hybrid_g020_400 | 90cd26fdafc891ec172c87719d4487ff4cda2f53abb7ddacd489166690c78ecb |
| dx_context_mg4_anchor_hybrid_g020_400_verify | 7d6c58232cf220168201cf91f6d6fa78d5265565fc2850a539287c32b55bdfc4 |
| dx_design | 1d2de23732132363bfb000ba520c0c70b6f155ccdb7ca335fb60d1aebf6bf1fb |
| dx_design_verify | 1d7e0186094fbebb5050228b160ed3df128f0c9a7129a3b0ef2f13cdc96bfc38 |
| dx_fixture_b | c0b234688a342a5c78e6247352e822f73c39464d1197d22c6ee5e6e3e0bf07a9 |
| dx_materialize_a | d66baee938ae3a8b651f8a96fdfa3bf14e91e95ac6a5171464d210bb9bd92d86 |
| dx_unit_a | 64bc995e017186983d2880f31ab21c9388c81d58f8317d4e573fa44980ef3f23 |
| reg_dx_context34 | bddf2a7b94bbe36d6a2a77621fafe56c4271eef3fa4bbc96638f19d9e046803c |

## mg4_anchor_hybrid_g020 step=504 elapsed=2.352h · 2026-12-24T10:55:48Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 77.57%, with 32 invalid traces and 0 at the token limit. The ranks generated 8,056,687 tokens. Mean update time was 16.35 seconds. Highest policy allocation was 32.90 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cea77c7807982946590418a3ee6240a2e1272e3463b7706b742a5b076637f294. Adapter 7010a6cec571cad8a2f4a7da6404123c6f459a3df15a6078eded8f7771adee23. Snapshot 93cf47f2fcfb4db2f3526d7c00e6ec20525b91cec16cd2108106cc95243a0705 across 17 files. Audit 7e3a6c132d256d23e7479268f6cbece03ee5a0c55f2b600fc93f54c5e64972ee. Signed rank receipts 7b27271b9daae59d9761914638951d67242c0185de8af4f7da2e03e344c41f2d.

The independent receipt calculation verified 223,132 directed observations, 154 repeated observations, 5,202 attenuated responses and 28,215 cited and placebo comparisons. Positive unscaled contrasts occurred on 12,799 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.244829, mean placebo minus cited log probability 2.677889, active fraction 0.342957, and mean squared placebo drift 3.891254. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,865 observation-conditioned and 22,350 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.107055. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 504 was 0.020. The first 250 updates had zero interventions. The active phase has 254 updates and 24 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 254 | 0.02 | 22.474619 | 0.322467 | 0.324569 | 0.485803 | 7.721229 | 15.644 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.90335 |
| 251 | 0.02 | 125 | 3.16496 | 0.59986 | 2.35033 | 32.90335 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 12630 |
| SkinCon | 11581 |
| IU-Xray | 4004 |

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g020 through 504 · 2026-12-24T11:00:47Z

Of 186 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g020, 157 had higher intact answer NLL in updates 378–504 than in updates 251–377. The prompt-weighted mean changed from 77.365 to 157.572 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.46% to 93.30%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor.

We split the signed active updates at 377, giving two windows of 127 optimizer updates each. This check was prompted by the high aggregate training NLL and the short early queue sample. No model was rerun. The comparison restricts the in-domain analysis to prompt IDs observed in both windows, then asks which had a correct assigned pair in each window, then which of those had the same masked observation tokens for diagnosis and a common direct tag for findings. The training identity fixes the cached input, answer and tokenizer within the run. The mask check uses the saved SHA-256 of the sampled IDs through the answer tag, the mask length and the scored length for observation-conditioned inputs. It makes no claim about the rest of the generated answer. No Derm1M draws enter the estimates.

| Training slice | Unique IDs | IDs in both windows | Draws on repeated IDs | IDs paired in both | Matched IDs | Matched cases | Matched contexts | Early pairs | Late pairs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 341 | 278 | 7400 | 232 | 186 | 186 | 411 | 955 | 995 |
| All findings | 2973 | 60 | 960 | 59 | 59 | 58 | 59 | 471 | 472 |
| Derm7pt finding | 1016 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon finding | 1524 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray finding | 433 | 60 | 960 | 59 | 59 | 58 | 59 | 471 | 472 |
| melanoma | 80 | 80 | 2040 | 63 | 41 | 41 | 72 | 136 | 136 |
| basal cell carcinoma | 19 | 19 | 944 | 18 | 17 | 17 | 67 | 168 | 183 |
| nevus | 199 | 136 | 2432 | 113 | 96 | 96 | 170 | 354 | 354 |
| seborrheic keratosis | 14 | 14 | 784 | 13 | 8 | 8 | 23 | 51 | 79 |
| other | 29 | 29 | 1200 | 25 | 24 | 24 | 79 | 246 | 243 |
| Derm7pt absent | 774 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Derm7pt present | 242 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon absent | 1026 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon present | 498 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray absent | 374 | 51 | 816 | 51 | 51 | 50 | 51 | 408 | 408 |
| IU-Xray present | 59 | 9 | 144 | 8 | 8 | 8 | 8 | 63 | 64 |

For the intact NLL we average multiple paired draws of an identical context within an update, then give equal weight to updates, matched contexts within each prompt and finally prompt IDs. Late minus early is calculated per prompt. The sampled accuracy columns include all draws for the stated prompt IDs in each window, including incorrect or malformed answers. Each prompt has equal weight. Accuracy uses full training responses generated with the one-update sampling lag. It is not restricted to correct paired draws or to the shorter prefix scored by the auxiliary loss. Matching on at least one assigned correct draw in both windows selects the prompts. The two columns therefore describe different populations.

| Training slice | Sampled accuracy, all repeated | Sampled accuracy, matched | Early NLL | Late NLL | Mean change | Median change | Higher | Equal | Lower |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 71.33% to 74.34% | 88.46% to 93.30% | 77.3646 | 157.5720 | +80.2075 | +77.2925 | 157 | 24 | 5 |
| All findings | 98.12% to 98.33% | 99.79% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 59 | 0 |
| Derm7pt finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray finding | 98.12% to 98.33% | 99.79% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 59 | 0 |
| melanoma | 67.19% to 69.58% | 89.48% to 96.34% | 47.8646 | 129.4446 | +81.5800 | +72.7812 | 37 | 0 | 4 |
| basal cell carcinoma | 89.36% to 84.76% | 97.43% to 93.50% | 72.7246 | 167.8250 | +95.1004 | +95.3958 | 17 | 0 | 0 |
| nevus | 74.86% to 78.77% | 89.78% to 94.73% | 109.2392 | 206.6769 | +97.4376 | +99.1910 | 95 | 0 | 1 |
| seborrheic keratosis | 26.90% to 38.79% | 44.09% to 61.51% | 88.0101 | 163.3957 | +75.3857 | +82.7090 | 8 | 0 | 0 |
| other | 75.86% to 77.01% | 89.84% to 92.88% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 24 | 0 |
| Derm7pt absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| Derm7pt present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray absent | 100.00% to 100.00% | 100.00% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 51 | 0 |
| IU-Xray present | 87.50% to 88.89% | 98.44% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 8 | 0 |

The first saturation column averages the indicator of NLL greater than 2 over the same hierarchy. The next two count prompt means crossing 2 in each direction. They need not equal the difference in individual cap counts. The final column gives the largest within-update range of intact NLL across all repeated inputs in that slice, before requiring a two-window match. BF16 and batch composition can affect otherwise equal inputs. The second observation of a case also follows additional training. These results are descriptive, with no adjustment to training or selection.

| Training slice | Above 2 early to late | Prompt mean moved above | Prompt mean moved to or below | Maximum within-update range |
| --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 73.93% to 82.08% | 12 | 0 | 4.6250 |
| All findings | 0.00% to 0.00% | 0 | 0 | 0.3882 |
| Derm7pt finding | — to — | 0 | 0 | 0.3882 |
| SkinCon finding | — to — | 0 | 0 | 0.3392 |
| IU-Xray finding | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| melanoma | 45.73% to 77.24% | 12 | 0 | 4.0000 |
| basal cell carcinoma | 86.80% to 100.00% | 0 | 0 | 0.9062 |
| nevus | 100.00% to 100.00% | 0 | 0 | 4.6250 |
| seborrheic keratosis | 100.00% to 100.00% | 0 | 0 | 3.4375 |
| other | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| Derm7pt absent | — to — | 0 | 0 | 0.3882 |
| Derm7pt present | — to — | 0 | 0 | 0.2366 |
| SkinCon absent | — to — | 0 | 0 | 0.3392 |
| SkinCon present | — to — | 0 | 0 | 0.0169 |
| IU-Xray absent | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| IU-Xray present | 0.00% to 0.00% | 0 | 0 | 0.0000 |

An independent SQL reduction checked 336 fields with maximum absolute difference 0. The entire report was regenerated byte for byte. The active draw order has digest 33cf7256b9b8488240dabeb6453606efbe48c2a87e70a1d67a815dcf2b7c799c. Input 7e3a6c132d256d23e7479268f6cbece03ee5a0c55f2b600fc93f54c5e64972ee. Signed training claims 7b27271b9daae59d9761914638951d67242c0185de8af4f7da2e03e344c41f2d. Analysis program 398ba04bc879b54a10580bae79c8f99bc0b1a4997188783462fdc929fcc946fd. Aggregate 3f92d01336060b703e77c75a92a54e71f695ed6d18284f9eb8ccce08f7a1245a.

| Verification job | Guard SHA-256 |
| --- | --- |
| matched_mg4_anchor_hybrid_g020_504 | 3271f426839d9cf780fc705f242358a409a779be8d5a62476e811a20988c1805 |
| matched_mg4_anchor_hybrid_g020_504_verify | 888a1fe892645f51726bf07e2495556ec3691abcf2e0a783785a718621b36711 |

## mg4_anchor_hybrid_g020 step=600 elapsed=2.788h · 2026-12-24T11:21:56Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.86%, with 32 invalid traces and 0 at the token limit. The ranks generated 9,602,300 tokens. Mean update time was 16.34 seconds. Highest policy allocation was 32.91 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Snapshot 2ad97899998b44439fd5441fcfa14cc192312f262616744a30e8a2fa250adc8c across 13 files. Audit 8292901d3baf11ba0572f45edc6ebff61b472742a7ca50f7b15f1a139432a568. Signed rank receipts 2f75873af89b9b2c9f837d31004d66edc343131ce386e9147160c70d3b54a416.

The independent receipt calculation verified 265,387 directed observations, 170 repeated observations, 5,659 attenuated responses and 39,072 cited and placebo comparisons. Positive unscaled contrasts occurred on 17,569 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.288620, mean placebo minus cited log probability 3.454118, active fraction 0.394412, and mean squared placebo drift 4.215560. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,253 observation-conditioned and 30,819 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.107055. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.020. The first 250 updates had zero interventions. The active phase has 350 updates and 24 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 350 | 0.02 | 27.559957 | 0.334576 | 0.327490 | 0.494778 | 7.226674 | 16.296 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.90335 |
| 251 | 0.02 | 125 | 3.16496 | 0.59986 | 2.35033 | 32.90335 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17573 |
| SkinCon | 16002 |
| IU-Xray | 5497 |

## Start mg4_anchor_hybrid_g020 clinical evaluation · 2026-12-24T11:22:21Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_anchor_hybrid_g020. Adapter SHA-256 is e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8.

## Check the two binding loss caps for mg4_anchor_hybrid_g020 through 600 · 2026-12-24T11:23:32Z

At updates 251–600 of mg4_anchor_hybrid_g020, the intact negative log likelihood exceeded 2 nats in 6279/8253 (76.08%) diagnosis pairs and 156/30819 (0.51%) finding pairs. All three score derivatives of the binding loss were zero for 4308/8253 (52.20%) diagnosis pairs and 108/30819 (0.35%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 6 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 4203 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 39072 | 5114 | 4071 | 27.9000 | 0.0000 | 165.6188 | 6435 | 4842 | 4311 | 4416 | 28249 |
| Diagnosis | 8253 | 1176 | 309 | 131.9621 | 158.6250 | 244.2500 | 6279 | 4247 | 4203 | 4308 | 1395 |
| Finding | 30819 | 3938 | 3762 | 0.0333 | 0.0000 | 0.0000 | 156 | 595 | 108 | 108 | 26854 |
| Observation prefix | 8253 | 1176 | 309 | 131.9621 | 158.6250 | 244.2500 | 6279 | 4247 | 4203 | 4308 | 1395 |
| Direct prefix | 30819 | 3938 | 3762 | 0.0333 | 0.0000 | 0.0000 | 156 | 595 | 108 | 108 | 26854 |
| Derm7pt diagnosis | 8253 | 1176 | 309 | 131.9621 | 158.6250 | 244.2500 | 6279 | 4247 | 4203 | 4308 | 1395 |
| Derm7pt finding | 9320 | 1223 | 1193 | 0.0729 | 0.0000 | 0.0009 | 116 | 199 | 71 | 71 | 7442 |
| SkinCon finding | 16002 | 2027 | 2027 | 0.0145 | 0.0000 | 0.0000 | 35 | 331 | 32 | 32 | 13952 |
| IU-Xray finding | 5497 | 688 | 542 | 0.0206 | 0.0000 | 0.0000 | 5 | 65 | 5 | 5 | 5460 |
| Formatted | 39066 | 5113 | 4071 | 27.9043 | 0.0000 | 165.6250 | 6435 | 4842 | 4311 | 4416 | 28245 |
| Malformed with a correct answer | 6 | 4 | 4 | 0.0000 | 0.0000 | 0.0001 | 0 | 0 | 0 | 0 | 4 |
| Derm7pt diagnosis, melanoma | 1937 | 276 | 66 | 110.3310 | 139.2500 | 221.3500 | 1308 | 1004 | 968 | 975 | 113 |
| Derm7pt diagnosis, basal cell carcinoma | 1130 | 151 | 18 | 137.3000 | 157.3750 | 202.7562 | 1061 | 708 | 701 | 709 | 8 |
| Derm7pt diagnosis, nevus | 3457 | 481 | 187 | 188.4284 | 199.2500 | 277.7000 | 3457 | 2290 | 2290 | 2375 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 453 | 91 | 13 | 151.9335 | 169.5000 | 199.2250 | 453 | 244 | 244 | 249 | 0 |
| Derm7pt diagnosis, other | 1276 | 177 | 25 | 0.0000 | 0.0000 | -0.0000 | 0 | 1 | 0 | 0 | 1274 |
| Derm7pt finding, absent | 8011 | 1028 | 1001 | 0.0293 | 0.0000 | 0.0000 | 34 | 72 | 22 | 22 | 6986 |
| Derm7pt finding, present | 1309 | 195 | 192 | 0.3399 | 0.0000 | 0.8259 | 82 | 127 | 49 | 49 | 456 |
| SkinCon finding, absent | 10776 | 1363 | 1363 | 0.0167 | 0.0000 | 0.0000 | 26 | 226 | 23 | 23 | 9495 |
| SkinCon finding, present | 5226 | 664 | 664 | 0.0100 | 0.0000 | 0.0000 | 9 | 105 | 9 | 9 | 4457 |
| IU-Xray finding, absent | 4829 | 604 | 473 | 0.0235 | 0.0000 | 0.0000 | 5 | 48 | 5 | 5 | 4800 |
| IU-Xray finding, present | 668 | 84 | 69 | 0.0000 | 0.0000 | 0.0000 | 0 | 17 | 0 | 0 | 660 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1061 | 45.5619 | 666 | 537 | 252 |
| 251-300 | Derm7pt/finding | 1364 | 0.0930 | 17 | 14 | 866 |
| 251-300 | SkinCon/finding | 2291 | 0.0191 | 6 | 6 | 1824 |
| 251-300 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 776 |
| 301-350 | Derm7pt/disease | 1189 | 76.9510 | 824 | 570 | 201 |
| 301-350 | Derm7pt/finding | 1310 | 0.0324 | 11 | 6 | 1080 |
| 301-350 | SkinCon/finding | 2270 | 0.0240 | 11 | 10 | 2008 |
| 301-350 | IU-Xray/finding | 775 | 0.0000 | 0 | 0 | 775 |
| 351-400 | Derm7pt/disease | 1172 | 114.4252 | 907 | 580 | 208 |
| 351-400 | Derm7pt/finding | 1340 | 0.0888 | 21 | 10 | 1096 |
| 351-400 | SkinCon/finding | 2313 | 0.0066 | 0 | 0 | 1968 |
| 351-400 | IU-Xray/finding | 789 | 0.0000 | 0 | 0 | 781 |
| 401-450 | Derm7pt/disease | 1135 | 142.2246 | 907 | 635 | 184 |
| 401-450 | Derm7pt/finding | 1348 | 0.1108 | 27 | 20 | 1088 |
| 401-450 | SkinCon/finding | 2285 | 0.0089 | 2 | 2 | 2016 |
| 401-450 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 784 |
| 451-500 | Derm7pt/disease | 1198 | 158.9158 | 967 | 501 | 173 |
| 451-500 | Derm7pt/finding | 1297 | 0.0735 | 17 | 10 | 1063 |
| 451-500 | SkinCon/finding | 2238 | 0.0139 | 8 | 8 | 2023 |
| 451-500 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 792 |
| 501-550 | Derm7pt/disease | 1249 | 180.6183 | 959 | 520 | 194 |
| 501-550 | Derm7pt/finding | 1317 | 0.0600 | 11 | 4 | 1128 |
| 501-550 | SkinCon/finding | 2298 | 0.0223 | 6 | 4 | 2048 |
| 501-550 | IU-Xray/finding | 781 | 0.1453 | 5 | 5 | 776 |
| 551-600 | Derm7pt/disease | 1249 | 190.3462 | 1049 | 860 | 183 |
| 551-600 | Derm7pt/finding | 1344 | 0.0503 | 12 | 7 | 1121 |
| 551-600 | SkinCon/finding | 2307 | 0.0067 | 2 | 2 | 2065 |
| 551-600 | IU-Xray/finding | 776 | 0.0000 | 0 | 0 | 776 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 2.2204e-16. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 8292901d3baf11ba0572f45edc6ebff61b472742a7ca50f7b15f1a139432a568. Slice summary 1197b1babd43359b9e03b1fd7eff1cd062978bbd5c1a8bb6d7c260370a25163e. Autograd summary 2ce9293e36a6ec28cbd84f10cc4800f3285e978eaedfec1bd26de07f085810cd.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_mg4_anchor_hybrid_g020_600 | 4beb75c28e45ba89ea3295880f144bf7cb914220cceee7f7a0e91dc2ce98953e |
| capgrad_mg4_anchor_hybrid_g020_600_verify | f1d30f41063660a4d2ad461c6c75432680df5d7ee5d7bdc5f5ce4211e15a1c5b |
| caps_mg4_anchor_hybrid_g020_600 | 2f1f7c114b9d5914ef4c8484389937732c6ae055e959ed7883c6867a9ac4726e |
| caps_mg4_anchor_hybrid_g020_600_verify | 4fd714d0028664509ec56f1f36f659157cbfa870d898ac3c8cde90b69efb9ffc |

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g020 through 600 · 2026-12-24T11:23:40Z

Of 247 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g020, 217 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 105.701 to 192.120 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.62% to 92.75%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor.

We split the signed active updates at 425, giving two windows of 175 optimizer updates each. This check was prompted by the high aggregate training NLL and the short early queue sample. No model was rerun. The comparison restricts the in-domain analysis to prompt IDs observed in both windows, then asks which had a correct assigned pair in each window, then which of those had the same masked observation tokens for diagnosis and a common direct tag for findings. The training identity fixes the cached input, answer and tokenizer within the run. The mask check uses the saved SHA-256 of the sampled IDs through the answer tag, the mask length and the scored length for observation-conditioned inputs. It makes no claim about the rest of the generated answer. No Derm1M draws enter the estimates.

| Training slice | Unique IDs | IDs in both windows | Draws on repeated IDs | IDs paired in both | Matched IDs | Matched cases | Matched contexts | Early pairs | Late pairs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 341 | 320 | 10864 | 274 | 247 | 247 | 694 | 1679 | 1983 |
| All findings | 4019 | 154 | 2464 | 150 | 150 | 138 | 150 | 1192 | 1198 |
| Derm7pt finding | 1368 | 18 | 288 | 17 | 17 | 17 | 17 | 130 | 134 |
| SkinCon finding | 2100 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray finding | 551 | 136 | 2176 | 133 | 133 | 121 | 133 | 1062 | 1064 |
| melanoma | 80 | 80 | 2824 | 63 | 54 | 54 | 128 | 235 | 310 |
| basal cell carcinoma | 19 | 19 | 1304 | 18 | 18 | 18 | 110 | 276 | 312 |
| nevus | 199 | 178 | 4016 | 156 | 143 | 143 | 311 | 714 | 801 |
| seborrheic keratosis | 14 | 14 | 1064 | 12 | 8 | 8 | 35 | 78 | 153 |
| other | 29 | 29 | 1656 | 25 | 24 | 24 | 110 | 376 | 407 |
| Derm7pt absent | 1048 | 15 | 240 | 15 | 15 | 15 | 15 | 114 | 118 |
| Derm7pt present | 320 | 3 | 48 | 2 | 2 | 2 | 2 | 16 | 16 |
| SkinCon absent | 1416 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon present | 684 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray absent | 476 | 120 | 1920 | 119 | 119 | 108 | 119 | 952 | 952 |
| IU-Xray present | 75 | 16 | 256 | 14 | 14 | 14 | 14 | 110 | 112 |

For the intact NLL we average multiple paired draws of an identical context within an update, then give equal weight to updates, matched contexts within each prompt and finally prompt IDs. Late minus early is calculated per prompt. The sampled accuracy columns include all draws for the stated prompt IDs in each window, including incorrect or malformed answers. Each prompt has equal weight. Accuracy uses full training responses generated with the one-update sampling lag. It is not restricted to correct paired draws or to the shorter prefix scored by the auxiliary loss. Matching on at least one assigned correct draw in both windows selects the prompts. The two columns therefore describe different populations.

| Training slice | Sampled accuracy, all repeated | Sampled accuracy, matched | Early NLL | Late NLL | Mean change | Median change | Higher | Equal | Lower |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 72.78% to 77.56% | 88.62% to 92.75% | 105.7008 | 192.1197 | +86.4189 | +87.8073 | 217 | 24 | 6 |
| All findings | 96.75% to 97.24% | 99.33% to 99.83% | 0.0172 | 0.0000 | -0.0172 | +0.0000 | 0 | 147 | 3 |
| Derm7pt finding | 90.28% to 93.06% | 95.59% to 98.53% | 0.1521 | 0.0000 | -0.1521 | +0.0000 | 0 | 14 | 3 |
| SkinCon finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray finding | 97.61% to 97.79% | 99.81% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 133 | 0 |
| melanoma | 66.85% to 70.23% | 89.04% to 94.14% | 71.0376 | 147.4841 | +76.4465 | +79.4753 | 49 | 0 | 5 |
| basal cell carcinoma | 88.62% to 85.02% | 93.54% to 89.75% | 109.3613 | 184.1456 | +74.7843 | +78.0515 | 18 | 0 | 0 |
| nevus | 76.91% to 82.51% | 90.05% to 94.01% | 135.9007 | 243.1197 | +107.2190 | +109.9167 | 142 | 0 | 1 |
| seborrheic keratosis | 27.16% to 55.13% | 44.53% to 81.09% | 108.7190 | 176.0848 | +67.3658 | +64.9414 | 8 | 0 | 0 |
| other | 75.49% to 73.25% | 90.17% to 88.26% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 24 | 0 |
| Derm7pt absent | 95.00% to 98.33% | 95.00% to 98.33% | 0.1719 | 0.0000 | -0.1719 | +0.0000 | 0 | 14 | 1 |
| Derm7pt present | 66.67% to 66.67% | 100.00% to 100.00% | 0.0036 | 0.0000 | -0.0035 | -0.0035 | 0 | 0 | 2 |
| SkinCon absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray absent | 99.17% to 99.17% | 100.00% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 119 | 0 |
| IU-Xray present | 85.94% to 87.50% | 98.21% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 14 | 0 |

The first saturation column averages the indicator of NLL greater than 2 over the same hierarchy. The next two count prompt means crossing 2 in each direction. They need not equal the difference in individual cap counts. The final column gives the largest within-update range of intact NLL across all repeated inputs in that slice, before requiring a two-window match. BF16 and batch composition can affect otherwise equal inputs. The second observation of a case also follows additional training. These results are descriptive, with no adjustment to training or selection.

| Training slice | Above 2 early to late | Prompt mean moved above | Prompt mean moved to or below | Maximum within-update range |
| --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 80.86% to 85.32% | 9 | 2 | 8.7500 |
| All findings | 0.67% to 0.00% | 0 | 1 | 1.5000 |
| Derm7pt finding | 5.88% to 0.00% | 0 | 1 | 0.3882 |
| SkinCon finding | — to — | 0 | 0 | 0.3392 |
| IU-Xray finding | 0.00% to 0.00% | 0 | 0 | 1.5000 |
| melanoma | 59.66% to 77.31% | 9 | 2 | 4.0000 |
| basal cell carcinoma | 91.78% to 100.00% | 0 | 0 | 6.6875 |
| nevus | 100.00% to 100.00% | 0 | 0 | 8.7500 |
| seborrheic keratosis | 100.00% to 100.00% | 0 | 0 | 3.4375 |
| other | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| Derm7pt absent | 6.67% to 0.00% | 0 | 1 | 0.3882 |
| Derm7pt present | 0.00% to 0.00% | 0 | 0 | 0.2366 |
| SkinCon absent | — to — | 0 | 0 | 0.3392 |
| SkinCon present | — to — | 0 | 0 | 0.0412 |
| IU-Xray absent | 0.00% to 0.00% | 0 | 0 | 1.5000 |
| IU-Xray present | 0.00% to 0.00% | 0 | 0 | 0.0000 |

An independent SQL reduction checked 336 fields with maximum absolute difference 0. The entire report was regenerated byte for byte. The active draw order has digest 98324d8dd779c30411c74ede15d229b4346a0cdc04747fc9d9f89d4943623fe9. Input 8292901d3baf11ba0572f45edc6ebff61b472742a7ca50f7b15f1a139432a568. Signed training claims 2f75873af89b9b2c9f837d31004d66edc343131ce386e9147160c70d3b54a416. Analysis program 398ba04bc879b54a10580bae79c8f99bc0b1a4997188783462fdc929fcc946fd. Aggregate 7f62d43cc2ea09e7085a8722aa2faf87dd1fe4575aabb60f3dd94e0b3c083452.

| Verification job | Guard SHA-256 |
| --- | --- |
| matched_mg4_anchor_hybrid_g020_600 | f9c8e8ba7beee47f1638e334cbd3dd618da86c0e8fe545be698ff128efa493bc |
| matched_mg4_anchor_hybrid_g020_600_verify | e58bcc8c153dc1180a1ab74689b936cd94a3f6f77967678e56fb011e1e2a6de2 |

## Check training gradient alignment for mg4_anchor_hybrid_g020 · 2026-12-24T11:39:16Z

MedGemma CausalDDx T026 hybrid 0.020. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 56.543. A ratio between four and twenty accounted for 9.66% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 3 cases and decreased it on 31. The mean change was 0.64898. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy.

The signed training panel supplied 243 eligible binary finding occurrences from a previous policy. The 195 distinct direct-view inputs retained all repeated counts within each case. All rows use the same direct answer prefix and the 0.30 margin loss with and without the 0.50 intact term. The earlier T025 policy originally trained at margin 0.40. The historical CausalDDx-GRPO-only comparator never trained with the visual loss. Neither historical objective has been relabeled. The 250-update snapshot precedes activation. No gradients were applied and all outputs are conditional on the earlier panel.

### Parameter gradients on selected visual edits

The numerator is the Euclidean norm of the gradient of the cited log probability of the gold answer with respect to all trainable LoRA parameters. The denominator is the corresponding placebo norm. We compute a weighted median and quartiles over occurrences. Cases contribute equal mass and retain within-case multiplicity. Active restricts to nonzero cited hinge coefficients after the contrast cap. Defined excludes zero placebo norms, and subsequent proportions condition on the defined mass. A dash indicates a missing denominator.

| Policy | Step | Set | Cases | Defined % | Median | Q1 | Q3 | Below 1 % | 4 to 20 % | Above 20 % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx T025 hybrid 0.025 | 600 | All | 34 | 100.00 | 70.642 | 1.4551 | 7.2454e+05 | 20.81 | 8.56 | 52.47 |
| CausalDDx T025 hybrid 0.025 | 600 | Active | 20 | 100.00 | 1.8207 | 0.6447 | 168.65 | 35.37 | 5.09 | 34.91 |
| CausalDDx T026 hybrid 0.020 | 250 | All | 34 | 100.00 | 14.314 | 1.0143 | 7.3045e+05 | 24.46 | 4.67 | 49.11 |
| CausalDDx T026 hybrid 0.020 | 250 | Active | 23 | 100.00 | 2.4657 | 0.5321 | 84.41 | 31.66 | 6.91 | 33.46 |
| CausalDDx T026 hybrid 0.020 | 600 | All | 34 | 100.00 | 56.543 | 1.0564 | 2.2503e+10 | 22.74 | 9.66 | 53.62 |
| CausalDDx T026 hybrid 0.020 | 600 | Active | 21 | 100.00 | 4.9258 | 0.60711 | 141.98 | 32.06 | 14.85 | 39.20 |

### Directional change in intact log likelihood

For each case we form the inner product of its mean intact log-likelihood gradient with a negative mean loss gradient. Other averages the loss gradients of the other 33 cases. Own uses that same case. All includes all 34. The gradients average the repeated occurrences within each case. View combines three separately differentiated log-likelihood gradients using scalar coefficients. Joint differentiates each complete loss directly. BF16 backpropagation can make these paths differ. Base omits the extra intact term. Live includes it. Entries are raw changes per unit step along the negative loss gradient. Δ is Live minus Base. The last six columns count cases using the strict numerical sign. A transition ends at zero or above in the negative-to-nonnegative column and below zero in the opposite column. No tolerance band is imposed. Inspect magnitudes alongside signs.

| Policy | Step | Path | Source | Base | Live | Mean Δ | Median Δ | Up | Down | Base negative | Live negative | Neg to nonneg | Nonneg to neg |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx T025 hybrid 0.025 | 600 | view | other | -14.04 | -16.793 | -2.7525 | -2.1344e-12 | 13 | 21 | 20 | 18 | 2 | 0 |
| CausalDDx T025 hybrid 0.025 | 600 | view | own | 3224.9 | 3473.5 | 248.56 | 0.0014043 | 33 | 0 | 10 | 8 | 2 | 0 |
| CausalDDx T025 hybrid 0.025 | 600 | view | all | 81.224 | 85.863 | 4.639 | -7.3749e-13 | 14 | 20 | 15 | 15 | 1 | 1 |
| CausalDDx T025 hybrid 0.025 | 600 | joint | other | -13.978 | -16.728 | -2.7495 | -2.1573e-12 | 13 | 21 | 20 | 18 | 2 | 0 |
| CausalDDx T025 hybrid 0.025 | 600 | joint | own | 3212.5 | 3463.1 | 250.61 | 0.0026566 | 33 | 1 | 10 | 8 | 2 | 0 |
| CausalDDx T025 hybrid 0.025 | 600 | joint | all | 80.918 | 85.62 | 4.7022 | -7.4286e-13 | 14 | 20 | 15 | 15 | 1 | 1 |
| CausalDDx T026 hybrid 0.020 | 250 | view | other | -11.747 | -23.418 | -11.67 | 5.7402e-10 | 20 | 14 | 12 | 16 | 0 | 4 |
| CausalDDx T026 hybrid 0.020 | 250 | view | own | 4787.9 | 6500.2 | 1712.3 | 3.5084e-09 | 33 | 0 | 13 | 9 | 4 | 0 |
| CausalDDx T026 hybrid 0.020 | 250 | view | all | 129.42 | 168.45 | 39.036 | 5.5714e-10 | 20 | 14 | 12 | 15 | 0 | 3 |
| CausalDDx T026 hybrid 0.020 | 250 | joint | other | -11.882 | -23.488 | -11.606 | 5.7582e-10 | 20 | 14 | 12 | 16 | 0 | 4 |
| CausalDDx T026 hybrid 0.020 | 250 | joint | own | 4796.8 | 6498 | 1701.2 | 5.1635e-09 | 32 | 2 | 13 | 9 | 4 | 0 |
| CausalDDx T026 hybrid 0.020 | 250 | joint | all | 129.55 | 168.32 | 38.77 | 5.5888e-10 | 20 | 14 | 12 | 15 | 0 | 3 |
| CausalDDx T026 hybrid 0.020 | 600 | view | other | 13.788 | 14.47 | 0.68226 | -1.2036e-13 | 3 | 31 | 3 | 5 | 0 | 2 |
| CausalDDx T026 hybrid 0.020 | 600 | view | own | 30.838 | 38.749 | 7.9102 | 3.172e-22 | 32 | 0 | 12 | 10 | 2 | 0 |
| CausalDDx T026 hybrid 0.020 | 600 | view | all | 14.289 | 15.184 | 0.89485 | -1.1682e-13 | 3 | 31 | 2 | 4 | 0 | 2 |
| CausalDDx T026 hybrid 0.020 | 600 | joint | other | 13.812 | 14.461 | 0.64898 | -1.2203e-13 | 3 | 31 | 3 | 5 | 0 | 2 |
| CausalDDx T026 hybrid 0.020 | 600 | joint | own | 30.762 | 38.667 | 7.9048 | 3.1501e-22 | 31 | 1 | 12 | 10 | 2 | 0 |
| CausalDDx T026 hybrid 0.020 | 600 | joint | all | 14.311 | 15.173 | 0.86239 | -1.1844e-13 | 3 | 31 | 2 | 4 | 0 | 2 |

The case's own gradient contributes mechanically whenever the likelihood penalty is active. Whether other cases benefit depends on cross-case alignment. These are local directional derivatives, before GRPO, binding weights, gradient clipping or AdamW. They cannot identify a causal explanation for changes between trained checkpoints. Results are descriptive and have no role in selection.

| Policy | Step | LoRA parameters | Active hinge % | Uncapped intact term % | Largest view vs joint score difference |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx T025 hybrid 0.025 | 600 | 59604992 | 55.64 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.020 | 250 | 59604992 | 67.16 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.020 | 600 | 59604992 | 61.76 | 94.12 | 0 |

The two calculations used identical input feature digests within and across policies. The maximum score difference refers to the three log probabilities before differentiating. Report digest fb8c352b3a8f80783bf31c7c3cc0b53bc969641566b6e64271cc1617e15a27d8. Design 8c35d6fa84b40c23750495421e5159c19f4a3b7acf2decc6be716ef65c513df5. No gradients, responses or example identifiers are included.

## Replay training diagnosis contexts for mg4_anchor_hybrid_g020 · 2026-12-24T11:43:36Z

For mg4_anchor_hybrid_g020, 70 assigned training diagnosis pairs came from 10 prompt occurrences. The sampled differential contained the literal target on 70 pairs. Mean answer NLL changed by -77.2234 nats over 70 pairs for the sampled path relative to the observation prefix, and by +72.2785 nats over 70 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection.

The fixed queues covered 96 Derm7pt training diagnosis draws from 12 prompt occurrences and 12 distinct training IDs. The answer was correct for 70 draws. Only correct draws assigned a cited and placebo pair during training enter the comparison. No edits were made to the images during this replay. The main scores use all five answer options in a single batch per context and the saved adapter preceding updates 251, 252 and 401. Sampling used the preceding generation snapshot. Only answer tokens contribute to each loss, excluding the closing tag. Raw NLL is in nats. Lower values correspond to greater likelihood. The option NLL renormalizes over the five answers. The top columns require a unique maximum over those five options. No clinical predictions were changed.

0 of the paired draws failed the trace format check. The sampled answer suffix matched exactly in 70 cases. Of the paired draws, 70 had a nonempty differential between the last observation and the answer. Literal mentions appeared in the observation prefix on 0 draws. Re-encoding the intervening text exactly recovered the sampled tokens in 70 cases. The replacement uses “the condition” for each whole-word, case-insensitive occurrence of the target inside the first intervening differential. A total of 70 draws had a replacement, and 0 retained a literal match elsewhere in the intervening text. The neutral string is “Consider the differential diagnosis.” A missing or misaligned context is omitted only from measurements requiring that context. Every contrast uses its own intersection.

| Context | Pairs | Groups | Mean NLL | Median | Prompt-weighted mean | Option NLL | Above 2 | Zero | Target top | Other top | Ties |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 70 | 10 | 48.7579 | 3.7434 | 42.9768 | 48.4998 | 45 | 0 | 8 | 47 | 0 |
| Through last observation | 70 | 10 | 77.2234 | 14.6250 | 67.9088 | 77.2228 | 60 | 0 | 9 | 48 | 0 |
| Empty differential | 70 | 10 | 76.9350 | 18.2500 | 67.7020 | 76.9347 | 61 | 0 | 9 | 48 | 0 |
| Neutral differential | 70 | 10 | 76.3100 | 19.5000 | 67.3154 | 76.3100 | 61 | 0 | 9 | 48 | 0 |
| Exact sampled path | 70 | 10 | 0.0000 | -0.0000 | 0.0000 | 0.0000 | 0 | 36 | 70 | 1 | 0 |
| Re-encoded intervening text | 70 | 10 | 0.0000 | -0.0000 | 0.0000 | 0.0000 | 0 | 36 | 70 | 1 | 0 |
| Literal target replaced | 70 | 10 | 72.2785 | 33.3750 | 64.6096 | 64.1336 | 69 | 0 | 9 | 57 | 1 |

The difference is the first context minus the second. “First only” and “second only” count pairs above 2 nats under just that context. The final column counts changes in the set of top-ranked options, including ties. The all-contexts slice requires all seven paths. Prompt weighting first averages over the available draws within each prompt occurrence.

| Contrast | Slice | Pairs | Groups | Mean | Median | Prompt mean | Option mean | Solo mean | Lower | Higher | First only | Second only | Top changed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Through last observation minus Direct answer | All available | 70 | 10 | +28.4655 | +12.6345 | +24.9319 | +28.7230 | +28.5531 | 5 | 65 | 15 | 0 | 1 |
| Through last observation minus Direct answer | All contexts | 70 | 10 | +28.4655 | +12.6345 | +24.9319 | +28.7230 | +28.5531 | 5 | 65 | 15 | 0 | 1 |
| Through last observation minus Direct answer | Excluding other | 69 | 9 | +28.9007 | +12.7624 | +27.8761 | +29.1614 | +28.9896 | 4 | 65 | 15 | 0 | 0 |
| Through last observation minus Direct answer | Named with replacement | 69 | 9 | +28.9007 | +12.7624 | +27.8761 | +29.1614 | +28.9896 | 4 | 65 | 15 | 0 | 0 |
| Empty differential minus Through last observation | All available | 70 | 10 | -0.2884 | -0.0052 | -0.2068 | -0.2881 | -0.2364 | 37 | 33 | 1 | 0 | 0 |
| Empty differential minus Through last observation | All contexts | 70 | 10 | -0.2884 | -0.0052 | -0.2068 | -0.2881 | -0.2364 | 37 | 33 | 1 | 0 | 0 |
| Empty differential minus Through last observation | Excluding other | 69 | 9 | -0.2926 | -0.0057 | -0.2300 | -0.2923 | -0.2399 | 37 | 32 | 1 | 0 | 0 |
| Empty differential minus Through last observation | Named with replacement | 69 | 9 | -0.2926 | -0.0057 | -0.2300 | -0.2923 | -0.2399 | 37 | 32 | 1 | 0 | 0 |
| Neutral differential minus Through last observation | All available | 70 | 10 | -0.9133 | -0.0600 | -0.5934 | -0.9128 | -0.7449 | 40 | 30 | 1 | 0 | 0 |
| Neutral differential minus Through last observation | All contexts | 70 | 10 | -0.9133 | -0.0600 | -0.5934 | -0.9128 | -0.7449 | 40 | 30 | 1 | 0 | 0 |
| Neutral differential minus Through last observation | Excluding other | 69 | 9 | -0.9265 | -0.0988 | -0.6590 | -0.9260 | -0.7557 | 39 | 30 | 1 | 0 | 0 |
| Neutral differential minus Through last observation | Named with replacement | 69 | 9 | -0.9265 | -0.0988 | -0.6590 | -0.9260 | -0.7557 | 39 | 30 | 1 | 0 | 0 |
| Exact sampled path minus Through last observation | All available | 70 | 10 | -77.2234 | -14.6250 | -67.9088 | -77.2228 | -77.0876 | 70 | 0 | 0 | 60 | 61 |
| Exact sampled path minus Through last observation | All contexts | 70 | 10 | -77.2234 | -14.6250 | -67.9088 | -77.2228 | -77.0876 | 70 | 0 | 0 | 60 | 61 |
| Exact sampled path minus Through last observation | Excluding other | 69 | 9 | -78.3425 | -14.7500 | -75.4539 | -78.3419 | -78.2047 | 69 | 0 | 0 | 60 | 61 |
| Exact sampled path minus Through last observation | Named with replacement | 69 | 9 | -78.3425 | -14.7500 | -75.4539 | -78.3419 | -78.2047 | 69 | 0 | 0 | 60 | 61 |
| Re-encoded intervening text minus Exact sampled path | All available | 70 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All contexts | 70 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Excluding other | 69 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Named with replacement | 69 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Literal target replaced minus Re-encoded intervening text | All available | 70 | 10 | +72.2785 | +33.3750 | +64.6096 | +64.1336 | +71.9888 | 0 | 70 | 69 | 0 | 61 |
| Literal target replaced minus Re-encoded intervening text | All contexts | 70 | 10 | +72.2785 | +33.3750 | +64.6096 | +64.1336 | +71.9888 | 0 | 70 | 69 | 0 | 61 |
| Literal target replaced minus Re-encoded intervening text | Excluding other | 69 | 9 | +73.3014 | +33.7500 | +71.5994 | +65.0630 | +72.9948 | 0 | 69 | 69 | 0 | 61 |
| Literal target replaced minus Re-encoded intervening text | Named with replacement | 69 | 9 | +73.3014 | +33.7500 | +71.5994 | +65.0630 | +72.9948 | 0 | 69 | 69 | 0 | 61 |
| Literal target replaced minus Through last observation | All available | 70 | 10 | -4.9448 | +7.6250 | -3.2992 | -13.0892 | -5.0987 | 24 | 46 | 9 | 0 | 22 |
| Literal target replaced minus Through last observation | All contexts | 70 | 10 | -4.9448 | +7.6250 | -3.2992 | -13.0892 | -5.0987 | 24 | 46 | 9 | 0 | 22 |
| Literal target replaced minus Through last observation | Excluding other | 69 | 9 | -5.0411 | +7.7500 | -3.8545 | -13.2789 | -5.2099 | 24 | 45 | 9 | 0 | 22 |
| Literal target replaced minus Through last observation | Named with replacement | 69 | 9 | -5.0411 | +7.7500 | -3.8545 | -13.2789 | -5.2099 | 24 | 45 | 9 | 0 | 22 |

| Slice | Pairs | Groups | Mentions | Logged above 2 | Direct | Observation | Empty | Neutral | Sampled | Re-encoded | Replaced |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Update 251 | 29 | 4 | 29 | 29 | 3.0367 | 13.6872 | 15.7314 | 16.9116 | 0.0000 | 0.0000 | 30.5172 |
| Update 252 | 17 | 3 | 17 | 7 | 0.7345 | 1.6299 | 1.8302 | 4.0597 | 0.0000 | 0.0000 | 16.0452 |
| Update 401 | 24 | 3 | 24 | 24 | 138.0208 | 207.5417 | 204.0885 | 199.2604 | 0.0000 | 0.0000 | 162.5721 |
| Target in differential | 70 | 10 | 70 | 60 | 48.7579 | 77.2234 | 76.9350 | 76.3100 | 0.0000 | 0.0000 | 72.2785 |
| Differential without literal target | 0 | 0 | 0 | 0 | — | — | — | — | — | — | — |
| melanoma | 8 | 1 | 8 | 0 | 0.0513 | 0.0921 | 0.0229 | 0.0016 | 0.0000 | 0.0000 | 28.9063 |
| nevus | 47 | 6 | 47 | 47 | 71.6905 | 113.5480 | 113.0402 | 110.7447 | 0.0000 | 0.0000 | 97.9038 |
| basal cell carcinoma | 8 | 1 | 8 | 7 | 1.3136 | 3.3710 | 3.8656 | 8.6252 | 0.0000 | 0.0000 | 4.9771 |
| seborrheic keratosis | 6 | 1 | 6 | 6 | 5.1857 | 6.8618 | 6.9077 | 11.2809 | 0.0000 | 0.0000 | 30.8750 |
| other | 1 | 1 | 1 | 0 | 1.5685 | 0.0030 | 0.0054 | 0.0004 | 0.0000 | 0.0000 | 1.7014 |

| Context | Pairs | Five options | Single target | Mean absolute gap | Maximum absolute gap | Crossings of 2 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 70 | 48.7579 | 48.5345 | 0.4981 | 2.3125 | 0 |
| Through last observation | 70 | 77.2234 | 77.0876 | 0.3249 | 1.2500 | 0 |
| Empty differential | 70 | 76.9350 | 76.8511 | 0.3950 | 1.5000 | 0 |
| Neutral differential | 70 | 76.3100 | 76.3427 | 0.3173 | 2.2489 | 0 |
| Exact sampled path | 70 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Re-encoded intervening text | 70 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Literal target replaced | 70 | 72.2785 | 71.9888 | 0.7412 | 3.6184 | 1 |

The registered training prefix for this arm is through last observation. Its five-option replay differed from the recorded three-view intact score by 0.1996 nats in mean absolute error and 1.0000 at maximum, with 0 changes in whether NLL exceeded 2. The single-target replay separately checks batch-shape sensitivity. The replay uses the same LoRA tensors and cached unedited image features, with different batch composition. Its numbers cannot replace the logged training derivatives.

The explicit target string can expose the answer. Replacing it can change sentence length, grammar and semantics. Literal matching misses synonyms, and “other” is ambiguous. A single prompt can supply multiple correlated draws. Consequently these diagnostics alone establish neither a grounding benefit nor a clinical effect. The independent reduction checked 2709 fields with a maximum absolute discrepancy of 5.684e-14.

| File or job | SHA-256 |
| --- | --- |
| Plan | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Input summary | dbcaffe952f63e2e3f7f637fb97ffd429ecc250946fe1b4c40d3bbe3c563b20f |
| Aggregate | 4c95514a3476aa311630f4f4d5093e26d9831f596cbc398325fd7ad2f2502ce8 |
| Independent audit | 006b33412d78f08a190bfc43d07bc863e3cbd94ff46cdc44701cae3615126a84 |
| mg4_anchor_hybrid_g020_250_joint | 39e277a311f50cfbda58723046565c18cbe3a5fb12e6a3eb3a377b93dd77a7b3 |
| mg4_anchor_hybrid_g020_250_single | 5e608b3d4cbe934cf256a0f883fdd060db08e0a292c674b8ef4b2e5d5485ba69 |
| mg4_anchor_hybrid_g020_251_joint | ff8753641f5939e8f6b43f6b0269366c4ed21c54c89e0695fa0da4590ab6c4b0 |
| mg4_anchor_hybrid_g020_251_single | 748ed62735a711cd80a071208ab615d6066d02a079d2f807eb69575d041f769b |
| mg4_anchor_hybrid_g020_400_joint | ad5c86d345951ead65e74484bebc20aec9460f4af849d6a8452573d68680008f |
| mg4_anchor_hybrid_g020_400_single | 5506887c15e00b95b2fd4326e3facd4c74630d3a129d8dc8d6112d80493e4d5f |
| dx_context_mg4_anchor_hybrid_g020_600 | 7f306974d42e2f7a61158513999f251a3476dcd0344f99b36c261ff389e54701 |
| dx_context_mg4_anchor_hybrid_g020_600_verify | 2f5a0e9d1ee6ecd5868ff64205a774abdfb27fcc1dbe0cf5ece2aeb22741945c |
| dx_independent_mg4_anchor_hybrid_g020 | 8909f07443d7ebdf6b0e859344eb0be34b6ddbf89a7eb5fa745b8c21e1126fcd |
| dx_summary_mg4_anchor_hybrid_g020 | 9d76d88a3063aa0ae0735995707e161ea275e4b0c2905154b933858d388a10d4 |
| dx_summary_mg4_anchor_hybrid_g020_verify | b0615279d398c5092a7aa166034453dd3ce0ffe88c998d60a79e9f6c63e32d76 |
| dx_worker_mg4_anchor_hybrid_g020_250_joint | 2fb30253ffc78ae1c8110b0466a4dcd87d5d8dc3828a19e5035cb211301ec9c6 |
| dx_worker_mg4_anchor_hybrid_g020_250_single | 60fad3e2ab421f4ef26884e2efe55c3657fd645a81aac0188da26cc90ae5f013 |
| dx_worker_mg4_anchor_hybrid_g020_251_joint | 3fe39ff4141a0172fa1e094ba27ec6254a3e91b36a12734688b5c3036165a727 |
| dx_worker_mg4_anchor_hybrid_g020_251_single | 5d88bfcfd839ef78e0417b2086a1ecdf060f0e6ca62ec6298cfce90da164a021 |
| dx_worker_mg4_anchor_hybrid_g020_400_joint | 530a4bae7bc1a839a0025a26c82d6e6f041c823fffa9b114cd600e651568eb93 |
| dx_worker_mg4_anchor_hybrid_g020_400_single | 451afc57f159932aca1a88c6c23a141d31d8fc326d09f8eec045f718b425170e |

## Repeat the diagnosis context scores on different devices for mg4_anchor_hybrid_g020 · 2026-12-24T11:45:41Z

For mg4_anchor_hybrid_g020, repeating the training diagnosis replay on different physical devices changed 0 of 2940 stored option or target scores. The maximum absolute difference was 0 nats. We observed 0 changes to the set of highest-scoring candidates and 0 score crossings of 2 nats. Exactly 6 of six repeated output files were byte-identical.

This supplementary check followed the initial context comparison. It used the same fixed training rollouts, scoring code, frozen LoRA tensors and cached intact image features. Each worker was reassigned to a different released card during the last clinical shard. The joint workers scored five answer labels per available context. Single workers scored the target alone. Repeated draws are counted in the stored scores. The threshold count here includes all scored options, whereas the training cap applies only to the intact target. Reproducibility with this device pool says nothing about sampling variance, generalization or the effect of changing precision. No training or selection used this check.

| Step | Batch | First device | Repeat device | Scores | Different | Maximum absolute difference | Crossings | Top set changes | Identical file |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 250 | joint | 0 | 3 | 1015 | 0 | 0 | 0 | 0 | 1 |
| 250 | single | 1 | 4 | 203 | 0 | 0 | 0 | — | 1 |
| 251 | joint | 2 | 6 | 595 | 0 | 0 | 0 | 0 | 1 |
| 251 | single | 3 | 0 | 119 | 0 | 0 | 0 | — | 1 |
| 400 | joint | 4 | 1 | 840 | 0 | 0 | 0 | 0 | 1 |
| 400 | single | 6 | 2 | 168 | 0 | 0 | 0 | — | 1 |

| Audit receipt or guard | SHA-256 |
| --- | --- |
| Design | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Original summary | 4c95514a3476aa311630f4f4d5093e26d9831f596cbc398325fd7ad2f2502ce8 |
| Repeat program | 21111695f3b677f95c4987eeecf46ac1211eb6d3d8930b29bcd6d7dfcb6a9e65 |
| mg4_anchor_hybrid_g020_250_joint | 26e08983297c094825536780407a22d970272bdc9eb0ce6520b17fb864ca2410 |
| mg4_anchor_hybrid_g020_250_single | 04875329f1cb34302924d7c3b72b6c4857c2743f816a300bdc33c5e26557a519 |
| mg4_anchor_hybrid_g020_251_joint | 14dfb47720c5c85021d2f630bb66d49179738b829b51decf3549c0cdb2596273 |
| mg4_anchor_hybrid_g020_251_single | e4475f028cfd3de1efb472b457158a1b306ab32174765387c9eb834e6f2c5458 |
| mg4_anchor_hybrid_g020_400_joint | cc3561cdd266d7ab235066ccab42df6a31715020ef09b8e121521b40921d3651 |
| mg4_anchor_hybrid_g020_400_single | 870a728cc418dda7f756769f85586d1a5405144d573761d074eaf1eed285265a |
| dx_repeat_mg4_anchor_hybrid_g020_250_joint | def823da75f544595a59962035807ea268d1785a6f13faf420ba32541395cf77 |
| dx_repeat_mg4_anchor_hybrid_g020_250_single | 646c8b989cf12e41f16c29f69ee2289fe176780b2a1d8b746aaeddde567b30b6 |
| dx_repeat_mg4_anchor_hybrid_g020_251_joint | 4594702f10abd8205c587c35cd8fa01373bda703972b0ecc944bd21397e2d856 |
| dx_repeat_mg4_anchor_hybrid_g020_251_single | eb3b43f7494c7d9ea3e3d1f68ba7f78d24088d3d136cf7b19fbf4b4533c28a9e |
| dx_repeat_mg4_anchor_hybrid_g020_400_joint | d0fb376c02ac97eb04f7ba1d5ec553fbf03445d42edff744acc747b700d9b049 |
| dx_repeat_mg4_anchor_hybrid_g020_400_single | 40ac64074a80693bffa585616a5f361eaf849dd95de3b860b1af7d99a78530cf |

## Verify first answers for mg4_anchor_hybrid_g020 · 2026-12-24T11:49:07Z

MedGemma-4B with CausalDDx-Anchor-hybrid-020-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 190 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 17 | 15.19 | 25.01 | 12.38 | 18.81 | — | — |
| Derm7pt | structured | 395 | 1 | 64.81 | 55.20 | 52.71 | 49.50 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 64.81 | 55.20 | 52.63 | 49.50 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.28 | — | 37.82 | — | 94.87 | 44.74 |
| Derm7pt checklist | structured | 2765 | 0 | 79.89 | — | 40.82 | — | 94.34 | 48.33 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.89 | — | 40.82 | — | 94.34 | 48.33 |
| SkinCon | raw | 31008 | 1 | 92.90 | — | 28.64 | — | 93.66 | 59.92 |
| SkinCon | structured | 31008 | 0 | 91.14 | — | 26.73 | — | 91.78 | 54.48 |
| SkinCon | structured-closed-retry | 31008 | 0 | 91.14 | — | 26.73 | — | 91.78 | 54.48 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 55.17 | — | 99.10 | 84.54 |
| IU-Xray | structured | 607 | 0 | 97.36 | — | 53.84 | — | 99.28 | 82.98 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.36 | — | 53.84 | — | 99.28 | 82.98 |
| MedThinkVQA | raw | 720 | 96 | 35.42 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.03 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.03 | — | — | — | — | — |
| DDI | raw | 656 | 15 | 75.00 | 54.89 | 53.77 | 12.87 | — | — |
| DDI V–VI | raw | 207 | 9 | 75.85 | 54.46 | 54.97 | 14.58 | — | — |
| DDI | structured | 656 | 0 | 68.90 | 64.20 | 62.78 | 54.39 | — | — |
| DDI V–VI | structured | 207 | 0 | 67.63 | 56.39 | 56.13 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 68.90 | 64.20 | 62.78 | 54.39 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 67.63 | 56.39 | 56.13 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 61 | 55.30 | 55.30 | 47.58 | 15.93 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 75.40 | 75.40 | 75.07 | 63.93 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 75.40 | 75.40 | 75.07 | 63.93 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Prediction set db79d1e17c1334e957a324a30b74c38b9d21ce64f0add845e86d5eb827544162. Clinical replay bde6e8e2f23b89870a8c08c0accbfb235da6a4af559ca85f435ffa763b413de7.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 670db29c38e964333047058a212209ee4d33421b5db846c4e74d851b1766897f | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 48c2a58629b0755c4f5ec43b848e012406788cf3332f1c43a944c78e8c866c5f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | 1ea697045807a187772f65083a51d216fe215f39dde98fb14dfdefb05e51d8ca | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | df820a3c5f40ae119c220998d4fce3b7e7fb05c7daaa0c92998fe8e655d97f05 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | bfb786d577adc32dd96fad17d59d3eee1fa8b77272316020d881273effd9cd90 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | b6d765c86ecf150fc03dba42363b8606e8f8281231d926b847de5ae9c28c87cc | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 29d3233bd9dd14abc6697646fead6c17b4f2137c5dc819531a107d6813f3242f | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start mg4_anchor_hybrid_g040 · 2026-12-24T11:49:32Z

The 70-hour guard registered mg4_anchor_hybrid_g040 at 2026-12-24T11:49:29.492860+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.04 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Pair clinical outcomes for mg4_anchor_hybrid_g020 · 2026-12-24T11:50:11Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 72662a2ae3e6403ab5caa056826b34a7ed5238b0de6af248735592825487edac.

### MedGemma CausalDDx in-domain hybrid 0.020 minus MedGemma Outcome-GRPO

Internal IDs `mg4_anchor_hybrid_g020` and `mg4_outcome_acl_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 69.62 | -4.81 [-8.35, -1.52] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 55.62 | -0.42 [-6.17, +5.35] |
| Derm7pt | Macro F1 | 395 | 395 | 52.71 | 54.40 | -1.69 [-6.45, +3.06] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 52.48 | -2.97 [-7.92, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 54.26 | -5.93 [-8.73, -3.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 91.19 | +3.15 [+2.25, +4.10] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 59.97 | -5.49 [-6.19, -4.80] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 93.55 | -1.78 [-1.99, -1.56] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 62.92 | +0.32 [-0.18, +0.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 92.70 | +0.29 [+0.17, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 25.85 | -14.15 [-17.57, -10.84] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 96.64 | -9.26 [-10.10, -8.43] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.33 | -0.35 [-3.71, +2.45] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 68.90 | 66.16 | +2.74 [-0.30, +5.79] |
| DDI | BAcc | 656 | 656 | 64.20 | 61.97 | +2.23 [-1.32, +5.84] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 53.22 | +1.17 [-5.17, +7.47] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-1.93, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.91 | +1.47 [-5.52, +8.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.58, +10.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 76.77 | -1.37 [-2.60, -0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 76.77 | -1.37 [-2.60, -0.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 66.47 | -2.53 [-4.53, -0.59] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 15.19 | 0.76 | +14.43 [+12.66, +16.46] |
| Derm7pt | BAcc | 395 | 395 | 25.01 | 1.65 | +23.37 [+21.98, +24.95] |
| Derm7pt | Macro F1 | 395 | 395 | 12.38 | 2.88 | +9.50 [+7.33, +11.70] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 1.98 | +16.83 [+9.90, +24.75] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 44.74 | 56.15 | -11.40 [-14.95, -8.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 88.82 | +6.05 [+4.82, +7.36] |
| SkinCon | Positive F1 | 31008 | 644 | 59.92 | 58.12 | +1.80 [+1.24, +2.34] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 92.71 | +0.95 [+0.81, +1.09] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.65 | 60.76 | +1.88 [+1.33, +2.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.73 | 91.67 | +1.07 [+0.90, +1.23] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.79 | 27.13 | -0.34 [-3.01, +2.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.47 | +0.52 [+0.30, +0.78] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.71 | -1.18 [-4.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.10 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 18.89 | +16.53 [+13.61, +19.44] |
| DDI | Acc | 656 | 656 | 75.00 | 57.77 | +17.23 [+13.72, +20.73] |
| DDI | BAcc | 656 | 656 | 54.89 | 45.32 | +9.57 [+6.28, +12.78] |
| DDI | Sensitivity | 656 | 656 | 12.87 | 19.30 | -6.43 [-11.70, -1.64] |
| DDI-V-VI | Acc | 207 | 207 | 75.85 | 54.11 | +21.74 [+15.46, +28.50] |
| DDI-V-VI | BAcc | 207 | 207 | 54.46 | 43.22 | +11.24 [+5.75, +16.60] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 22.92 | -8.33 [-17.02, -1.85] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.30 | 54.73 | +0.57 [-1.07, +2.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.30 | 54.73 | +0.57 [-1.00, +2.09] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.93 | 29.93 | -14.00 [-16.38, -11.68] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 69.62 | -4.81 [-8.35, -1.52] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 55.62 | -0.42 [-6.17, +5.35] |
| Derm7pt | Macro F1 | 395 | 395 | 52.63 | 54.40 | -1.78 [-6.49, +3.03] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 52.48 | -2.97 [-7.92, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 54.26 | -5.93 [-8.73, -3.29] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 91.19 | +3.15 [+2.25, +4.10] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 59.97 | -5.49 [-6.19, -4.80] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 93.55 | -1.78 [-1.99, -1.56] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 62.92 | +0.32 [-0.18, +0.81] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 92.70 | +0.29 [+0.17, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 25.85 | -14.15 [-17.57, -10.84] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 96.64 | -9.26 [-10.10, -8.43] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.33 | -0.35 [-3.71, +2.45] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.10 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-2.22, +1.67] |
| DDI | Acc | 656 | 656 | 68.90 | 66.16 | +2.74 [-0.30, +5.79] |
| DDI | BAcc | 656 | 656 | 64.20 | 61.97 | +2.23 [-1.32, +5.84] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 53.22 | +1.17 [-5.17, +7.47] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-1.93, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.91 | +1.47 [-5.52, +8.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.58, +10.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 76.77 | -1.37 [-2.60, -0.17] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 76.77 | -1.37 [-2.60, -0.17] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 66.47 | -2.53 [-4.53, -0.59] |

### MedGemma CausalDDx in-domain hybrid 0.020 minus MedGemma CausalDDx-GRPO-only (ontology)

Internal IDs `mg4_anchor_hybrid_g020` and `mg4_sonly_ont_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 70.63 | -5.82 [-9.11, -2.78] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 58.05 | -2.85 [-6.97, +1.19] |
| Derm7pt | Macro F1 | 395 | 395 | 52.71 | 57.41 | -4.70 [-8.81, -0.65] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 54.46 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 53.53 | -5.20 [-8.25, -2.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 92.64 | +1.69 [+0.89, +2.57] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 49.82 | +4.66 [+4.07, +5.25] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 89.84 | +1.94 [+1.73, +2.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 63.30 | -0.05 [-0.60, +0.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 93.12 | -0.13 [-0.28, +0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 8.72 | +2.98 [+1.54, +4.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 77.97 | +9.42 [+8.66, +10.18] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.87 | -0.89 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.83] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.59, +6.86] |
| DDI | BAcc | 656 | 656 | 64.20 | 61.20 | +3.01 [+0.56, +5.40] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 54.97 | -0.58 [-4.73, +3.59] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-0.48, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.19 | +2.20 [-3.36, +7.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-10.42, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 76.67 | -1.27 [-2.20, -0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 76.67 | -1.27 [-2.19, -0.38] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 67.60 | -3.67 [-5.13, -2.26] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 15.19 | 1.77 | +13.42 [+11.65, +15.44] |
| Derm7pt | BAcc | 395 | 395 | 25.01 | 1.39 | +23.63 [+21.39, +26.72] |
| Derm7pt | Macro F1 | 395 | 395 | 12.38 | 2.52 | +9.86 [+6.09, +14.60] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 6.93 | +11.88 [+4.95, +18.81] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 44.74 | 54.41 | -9.67 [-13.15, -6.38] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 90.71 | +4.16 [+3.12, +5.26] |
| SkinCon | Positive F1 | 31008 | 644 | 59.92 | 59.36 | +0.55 [+0.07, +1.05] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 93.37 | +0.28 [+0.16, +0.41] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.65 | 62.38 | +0.27 [-0.20, +0.74] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.73 | 92.54 | +0.19 [+0.06, +0.33] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.79 | 25.71 | +1.09 [-0.93, +3.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.39 | +0.60 [+0.35, +0.88] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.42 | -0.88 [-3.09, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.28 | -0.18 [-0.55, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 19.03 | +16.39 [+13.47, +19.31] |
| DDI | Acc | 656 | 656 | 75.00 | 68.29 | +6.71 [+4.12, +9.30] |
| DDI | BAcc | 656 | 656 | 54.89 | 51.30 | +3.59 [+0.60, +6.60] |
| DDI | Sensitivity | 656 | 656 | 12.87 | 15.79 | -2.92 [-8.28, +2.34] |
| DDI-V-VI | Acc | 207 | 207 | 75.85 | 66.67 | +9.18 [+4.35, +14.01] |
| DDI-V-VI | BAcc | 207 | 207 | 54.46 | 48.49 | +5.97 [+0.91, +11.10] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.30 | 57.03 | -1.73 [-3.03, -0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.30 | 57.03 | -1.73 [-3.01, -0.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.93 | 27.07 | -11.13 [-13.14, -9.09] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 70.63 | -5.82 [-9.11, -2.78] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 58.05 | -2.85 [-6.97, +1.19] |
| Derm7pt | Macro F1 | 395 | 395 | 52.63 | 57.41 | -4.78 [-8.83, -0.75] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 54.46 | -4.95 [-10.89, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 53.53 | -5.20 [-8.25, -2.33] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 92.64 | +1.69 [+0.89, +2.57] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 49.82 | +4.66 [+4.07, +5.25] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 89.84 | +1.94 [+1.73, +2.14] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 63.30 | -0.05 [-0.60, +0.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 93.12 | -0.13 [-0.28, +0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 8.72 | +2.98 [+1.54, +4.38] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 77.97 | +9.42 [+8.66, +10.18] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.87 | -0.89 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.83] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.59, +6.86] |
| DDI | BAcc | 656 | 656 | 64.20 | 61.20 | +3.01 [+0.56, +5.40] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 54.97 | -0.58 [-4.73, +3.59] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-0.48, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.19 | +2.20 [-3.36, +7.83] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-10.42, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 76.67 | -1.27 [-2.20, -0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 76.67 | -1.27 [-2.19, -0.38] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 67.60 | -3.67 [-5.13, -2.26] |

### MedGemma CausalDDx in-domain hybrid 0.020 minus MedGemma CausalDDx v1

Internal IDs `mg4_anchor_hybrid_g020` and `mg4_cfbind_obs_g015_v3`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 67.85 | -3.04 [-6.84, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 54.42 | +0.78 [-5.12, +6.51] |
| Derm7pt | Macro F1 | 395 | 395 | 52.71 | 46.66 | +6.05 [+0.09, +11.53] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 53.47 | -3.96 [-9.90, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 52.25 | -3.93 [-6.21, -1.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 91.00 | +3.34 [+2.44, +4.32] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 57.84 | -3.36 [-3.98, -2.75] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 92.81 | -1.03 [-1.23, -0.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 62.05 | +1.19 [+0.69, +1.71] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 92.40 | +0.59 [+0.46, +0.73] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 21.44 | -9.74 [-12.34, -7.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 94.27 | -6.89 [-7.60, -6.18] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 85.42 | -2.44 [-6.55, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.83] |
| DDI | Acc | 656 | 656 | 68.90 | 67.68 | +1.22 [-0.46, +2.90] |
| DDI | BAcc | 656 | 656 | 64.20 | 63.76 | +0.45 [-1.49, +2.34] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 55.56 | -1.17 [-4.49, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 66.67 | +0.97 [-1.93, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 57.21 | -0.83 [-4.44, +2.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-10.53, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 75.23 | +0.17 [-0.57, +0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 75.23 | +0.17 [-0.57, +0.90] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 63.67 | +0.27 [-0.88, +1.42] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 15.19 | 18.99 | -3.80 [-5.82, -1.77] |
| Derm7pt | BAcc | 395 | 395 | 25.01 | 26.93 | -1.92 [-4.36, +1.18] |
| Derm7pt | Macro F1 | 395 | 395 | 12.38 | 13.63 | -1.25 [-4.92, +3.47] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 34.65 | -15.84 [-23.76, -8.91] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 44.74 | 51.88 | -7.14 [-10.14, -4.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 88.09 | +6.78 [+5.37, +8.31] |
| SkinCon | Positive F1 | 31008 | 644 | 59.92 | 56.82 | +3.09 [+2.46, +3.72] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 91.99 | +1.67 [+1.50, +1.83] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.65 | 59.70 | +2.95 [+2.34, +3.57] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.73 | 91.03 | +1.70 [+1.53, +1.89] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.79 | 26.84 | -0.05 [-3.24, +2.89] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 95.47 | +1.53 [+1.19, +1.88] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 86.00 | -1.46 [-6.22, +2.74] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 98.92 | +0.18 [-0.37, +0.86] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 35.28 | +0.14 [-1.39, +1.67] |
| DDI | Acc | 656 | 656 | 75.00 | 76.07 | -1.07 [-2.29, +0.00] |
| DDI | BAcc | 656 | 656 | 54.89 | 55.80 | -0.91 [-2.35, +0.51] |
| DDI | Sensitivity | 656 | 656 | 12.87 | 13.45 | -0.58 [-3.18, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 75.85 | 78.26 | -2.42 [-4.83, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 54.46 | 57.49 | -3.03 [-6.60, -0.31] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 18.75 | -4.17 [-10.81, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.30 | 55.70 | -0.40 [-0.90, +0.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.30 | 55.70 | -0.40 [-0.92, +0.11] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.93 | 16.47 | -0.53 [-1.41, +0.33] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 67.85 | -3.04 [-6.84, +0.51] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 54.42 | +0.78 [-5.12, +6.51] |
| Derm7pt | Macro F1 | 395 | 395 | 52.63 | 46.66 | +5.97 [+0.01, +11.45] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 53.47 | -3.96 [-9.90, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 52.25 | -3.93 [-6.21, -1.80] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 91.00 | +3.34 [+2.44, +4.32] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 57.84 | -3.36 [-3.98, -2.75] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 92.81 | -1.03 [-1.23, -0.84] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 62.05 | +1.19 [+0.69, +1.71] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 92.40 | +0.59 [+0.46, +0.73] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 21.44 | -9.74 [-12.34, -7.20] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 94.27 | -6.89 [-7.60, -6.18] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 85.42 | -2.44 [-6.55, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.28 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.31 | -0.28 [-1.53, +0.83] |
| DDI | Acc | 656 | 656 | 68.90 | 67.68 | +1.22 [-0.46, +2.90] |
| DDI | BAcc | 656 | 656 | 64.20 | 63.76 | +0.45 [-1.49, +2.34] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 55.56 | -1.17 [-4.49, +1.89] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 66.67 | +0.97 [-1.93, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 57.21 | -0.83 [-4.44, +2.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-10.53, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 75.23 | +0.17 [-0.57, +0.90] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 75.23 | +0.17 [-0.57, +0.90] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 63.67 | +0.27 [-0.88, +1.42] |

### MedGemma CausalDDx in-domain hybrid 0.020 minus MedGemma CausalDDx-GRPO-only (original)

Internal IDs `mg4_anchor_hybrid_g020` and `mg4_sonly_v1`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 69.87 | -5.06 [-8.10, -2.03] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 57.14 | -1.93 [-7.12, +3.24] |
| Derm7pt | Macro F1 | 395 | 395 | 52.71 | 56.02 | -3.31 [-8.01, +1.56] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 50.50 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 47.74 | +0.58 [-1.26, +2.44] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 94.63 | -0.29 [-0.94, +0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 57.38 | -2.90 [-3.47, -2.35] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 92.91 | -1.14 [-1.29, -0.99] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 64.06 | -0.81 [-1.34, -0.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 93.37 | -0.38 [-0.50, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 15.56 | -3.87 [-5.29, -2.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 91.25 | -3.87 [-4.41, -3.35] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.87 | -0.89 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.53, +1.11] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.29, +7.16] |
| DDI | BAcc | 656 | 656 | 64.20 | 63.09 | +1.11 [-1.61, +3.82] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 60.82 | -6.43 [-11.11, -1.90] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 65.22 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 58.45 | -2.06 [-8.07, +3.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.43, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 78.07 | -2.67 [-3.63, -1.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 78.07 | -2.67 [-3.62, -1.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 70.60 | -6.67 [-8.23, -5.13] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 15.19 | 0.51 | +14.68 [+12.91, +16.71] |
| Derm7pt | BAcc | 395 | 395 | 25.01 | 0.40 | +24.62 [+22.38, +27.71] |
| Derm7pt | Macro F1 | 395 | 395 | 12.38 | 0.78 | +11.61 [+7.80, +16.32] |
| Derm7pt | Sensitivity | 395 | 395 | 18.81 | 1.98 | +16.83 [+9.90, +24.75] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 44.74 | 50.75 | -6.01 [-8.54, -3.64] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 93.13 | +1.74 [+1.01, +2.52] |
| SkinCon | Positive F1 | 31008 | 644 | 59.92 | 59.23 | +0.68 [+0.20, +1.19] |
| SkinCon | Specificity | 31008 | 644 | 93.66 | 93.36 | +0.30 [+0.18, +0.42] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.65 | 62.16 | +0.48 [-0.01, +0.98] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.73 | 92.49 | +0.24 [+0.11, +0.38] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 26.79 | 26.05 | +0.75 [-1.55, +3.06] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.48 | +0.51 [+0.27, +0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 84.54 | 85.11 | -0.57 [-4.12, +3.03] |
| IU-Xray | Specificity | 607 | 338 | 99.10 | 99.46 | -0.36 [-0.91, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.42 | 17.50 | +17.92 [+15.00, +20.97] |
| DDI | Acc | 656 | 656 | 75.00 | 59.60 | +15.40 [+12.35, +18.60] |
| DDI | BAcc | 656 | 656 | 54.89 | 44.66 | +10.22 [+7.25, +13.14] |
| DDI | Sensitivity | 656 | 656 | 12.87 | 13.45 | -0.58 [-5.00, +3.77] |
| DDI-V-VI | Acc | 207 | 207 | 75.85 | 52.66 | +23.19 [+16.91, +29.47] |
| DDI-V-VI | BAcc | 207 | 207 | 54.46 | 39.37 | +15.09 [+9.74, +20.70] |
| DDI-V-VI | Sensitivity | 207 | 207 | 14.58 | 14.58 | +0.00 [-8.16, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 55.30 | 52.23 | +3.07 [+1.53, +4.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 55.30 | 52.23 | +3.07 [+1.60, +4.55] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 15.93 | 25.13 | -9.20 [-11.35, -7.08] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 64.81 | 69.87 | -5.06 [-8.10, -2.03] |
| Derm7pt | BAcc | 395 | 395 | 55.20 | 57.14 | -1.93 [-7.12, +3.24] |
| Derm7pt | Macro F1 | 395 | 395 | 52.63 | 55.87 | -3.25 [-7.93, +1.50] |
| Derm7pt | Sensitivity | 395 | 395 | 49.50 | 50.50 | -0.99 [-4.95, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.33 | 47.74 | +0.58 [-1.26, +2.44] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.34 | 94.63 | -0.29 [-0.94, +0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 54.48 | 57.38 | -2.90 [-3.47, -2.35] |
| SkinCon | Specificity | 31008 | 644 | 91.78 | 92.91 | -1.14 [-1.29, -0.99] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.25 | 64.06 | -0.81 [-1.34, -0.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.99 | 93.37 | -0.38 [-0.50, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 11.70 | 15.56 | -3.87 [-5.29, -2.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 87.39 | 91.25 | -3.87 [-4.41, -3.35] |
| IU-Xray | Positive F1 | 607 | 338 | 82.98 | 83.87 | -0.89 [-3.13, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.28 | 99.46 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.03 | 44.17 | -0.14 [-1.53, +1.11] |
| DDI | Acc | 656 | 656 | 68.90 | 64.18 | +4.73 [+2.29, +7.16] |
| DDI | BAcc | 656 | 656 | 64.20 | 63.09 | +1.11 [-1.61, +3.82] |
| DDI | Sensitivity | 656 | 656 | 54.39 | 60.82 | -6.43 [-11.11, -1.90] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 65.22 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 58.45 | -2.06 [-8.07, +3.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.43, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 75.40 | 78.07 | -2.67 [-3.63, -1.73] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 75.40 | 78.07 | -2.67 [-3.62, -1.73] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 63.93 | 70.60 | -6.67 [-8.23, -5.13] |

## mg4_anchor_hybrid_g040 step=3 elapsed=0.052h · 2026-12-24T11:53:32Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.17%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,620 tokens. Mean update time was 18.84 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 318edf3dd6748103b312bf6384248b49202a209836fca707dfca4c54ab7a6310. Snapshot c5dd3778883d8ff300b8a08ebd5aeda0d0c2f368dcdc000fb7c38990dd8fa11f across 17 files. Audit c8091bd8474da0b6aee6b312e5c0e90bf37f0225e9b5e21f35c342aaac77c1a1. Signed rank receipts fa376c5ca382967dec90090cf62d8ec1f080dde14986d76cb060ca32ed7d7ca6.

The independent receipt calculation verified 1,293 directed observations, 2 repeated observations, 68 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.77069e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Locate repeated diagnostic labels in saved training responses for mg4_anchor_hybrid_g020 · 2026-12-24T12:02:11Z

For mg4_anchor_hybrid_g020, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 42 of 42 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.17756 nats in the differential and 7.5251e-08 in the final answer.

The source is five saved queues with 20 prompt occurrences, 20 distinct prompts and eight draws per occurrence. All correct, incorrect and malformed draws count in coverage. For probabilities we require the training format check, one differential before one answer, agreement between the first named class and answer, no earlier class mention and exact token boundaries. The match ignores case and allows leading whitespace inside the first token. One column counts draws with larger NLL at the first mention. The paired differences subtract final NLL from differential NLL. The prompt mean first averages paired differences within each prompt. Other summaries weight each retained draw equally. Queue numbers are checkpoint indices. Generation used index minus one and the following update used index plus one. These queues cover different prompts.

| Training slice | Draws | Pairs | Prompt IDs | Differential NLL | Final NLL | Median difference | Prompt mean difference | Larger | Equal | Smaller |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 160 | 160 | 20 | 0.17756 | 7.5251e-08 | 0.0083534 | 0.17756 | 160 | 0 | 0 |
| Excluding answers labelled other | 157 | 157 | 20 | 0.12423 | 7.6689e-08 | 0.008336 | 0.12554 | 157 | 0 | 0 |
| Correct | 118 | 118 | 17 | 0.07976 | 4.142e-08 | 0.0053053 | 0.29077 | 118 | 0 | 0 |
| Incorrect | 42 | 42 | 8 | 0.45234 | 1.703e-07 | 0.0445 | 1.7289 | 42 | 0 | 0 |
| Assigned to binding | 70 | 70 | 10 | 0.10492 | 6.9823e-08 | 0.0043079 | 0.38317 | 70 | 0 | 0 |
| Same sampled label token IDs | 0 | 0 | 0 | — | — | — | — | 0 | 0 | 0 |
| At most one distinct class in differential | 160 | 160 | 20 | 0.17756 | 7.5251e-08 | 0.0083534 | 0.17756 | 160 | 0 | 0 |
| Queue 3 | 32 | 32 | 4 | 0.23713 | 0 | 0.0066583 | 0.23713 | 32 | 0 | 0 |
| Queue 200 | 32 | 32 | 4 | 0.16547 | 0 | 0.051007 | 0.16547 | 32 | 0 | 0 |
| Queue 250 | 32 | 32 | 4 | 0.33684 | 3.7253e-09 | 0.024606 | 0.33684 | 32 | 0 | 0 |
| Queue 251 | 32 | 32 | 4 | 0.14632 | 3.7253e-09 | 0.041295 | 0.14632 | 32 | 0 | 0 |
| Queue 400 | 32 | 32 | 4 | 0.0020475 | 3.688e-07 | 0.00022514 | 0.0020471 | 32 | 0 | 0 |

The next columns separate the first token from the full label. The frozen SFT model scores the same sampled paths. Both sets of stored log probabilities use temperature 0.8. The binding loss uses temperature 1, a different adapter state and a constructed prefix. A literal name is not necessarily a decision and a repeated answer can be wrong. Differences can also reflect tokenization, preceding text and the conditioning on agreement. This exploratory audit gives no estimate of the causal effect of an edit or of held-out accuracy. No inference, optimizer update or policy selection was performed.

| Training slice | Sampled first token in differential | Sampled first token in answer | SFT whole label in differential | SFT whole label in answer |
| --- | --- | --- | --- | --- |
| All | 0.17756 | 7.5251e-08 | 1.1224 | 1.1921e-08 |
| Excluding answers labelled other | 0.12422 | 7.6689e-08 | 1.1113 | 1.2149e-08 |
| Correct | 0.079758 | 4.142e-08 | 0.67932 | 8.082e-09 |
| Incorrect | 0.45234 | 1.703e-07 | 2.3671 | 2.2707e-08 |
| Assigned to binding | 0.10492 | 6.9823e-08 | 0.74765 | 0 |
| Same sampled label token IDs | — | — | — | — |
| At most one distinct class in differential | 0.17756 | 7.5251e-08 | 1.1224 | 1.1921e-08 |
| Queue 3 | 0.23713 | 0 | 0.2366 | 0 |
| Queue 200 | 0.16547 | 0 | 1.6784 | 5.5879e-08 |
| Queue 250 | 0.33683 | 3.7253e-09 | 1.015 | 0 |
| Queue 251 | 0.14632 | 3.7253e-09 | 2.6776 | 3.7253e-09 |
| Queue 400 | 0.0020475 | 3.688e-07 | 0.0042825 | 0 |

Program revision 59e84777695145f0283e9fb55e5b8c1e92e23385. Local synthetic checks covered 60 responses and rejected 13 corrupted inputs. The ACL suite passed 2,151 tests. Each other cohort passed 2,150 and skipped one. A second read reproduced the result byte for byte. Independent SQL checked 612 fields with maximum absolute error 0. Input digest 3fdad67de209235090bec7b69632c385e80e639761df027ac738f6bfc97599f2. Aggregate 04482c6cc5d886dd76019683a0e2bf9e88c8f4c22a66662d801e2aae938fe607.

The initial side-worktree write stopped at the symbolic link check. No result was written. The identical scripts ran from the main data root for both successful passes.

## Register training-only visual edits at the first and final diagnosis mentions · 2026-12-24T12:10:50Z

The first recorded MedGemma training sample repeated its first named class on all 160 outputs, including 42 wrong ones. We will check how the assigned latent edits affect the emitted label when it first occurs in the differential and when it recurs in the answer. This is an exploratory training analysis motivated by the saved token audit. The analyses share prompts and do not constitute independent evidence. There is no change to training, clinical evaluation or selection.

Use every eligible assigned, correct Derm7pt training diagnosis from the signed queues at 250, 251 and 400, generated by the preceding snapshots. The adapter at each queue index scores the corresponding update before optimization. We keep all four text conditions on the same draw. The direct and observation-only contexts reproduce the constructed prefixes. The other two use the original sampled token IDs through the first literal class in the differential and through the final answer. Require a single ordered differential and answer, no class mention earlier in the response, agreement with the emission and valid aligned boundaries. The same cited concept, sign and assigned unmentioned control define the two edits for all four conditions. All three views use identical text within a condition.

At temperature 1, report intact negative log likelihood, the placebo minus cited label probability in percentage points and the fraction above the intact NLL cap. Average within prompt occurrence before averaging occurrences equally. Show the first-token contrast and the effect of swapping the two edited inputs in a second forward pass. Also separate positive and negative evidence, omit the ambiguous class other in a sensitivity check and count exact token matches across the two sampled locations. Context, casing and tokenization can differ across locations. This comparison identifies neither a latent decision time nor an effect on clinical accuracy.

Only use the six devices released by the initial clinical workers while the final worker continues on the seventh. This optional check yields to every scheduled task. Report any incomplete coverage. A CPU fixture used the recorded 70 assigned draws and surrogate scores to verify edits and span masks without running a model. Seventeen targeted tests passed. The full ACL configuration passed 2,217 tests. Each other cohort passed 2,216 and skipped one. Program 9b2cd99c79e7cb9d5c1478596fee523225e7e8b6. Design 235ca1a35c2410fddee65ac1d5ae38eb28b0301c4cc95a4ce5bbe8166b2a4647. The released training revision is unchanged.

## mg4_anchor_hybrid_g040 step=107 elapsed=0.527h · 2026-12-24T12:21:58Z

Verified 107 optimizer updates and 27,392 sampled responses. Mean training accuracy was 75.52%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,678,289 tokens. Mean update time was 16.48 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7d11f62eca2eb254db084ca191e3d949508c7cc91645bee6d1300021cea11dd4. Adapter 1e4fb364860a840ca6fc802032f8e3178fd15c1a076f15f45332fc0785ab6c5c. Snapshot a517a68021874d98847854d3733e42ac45fa945d4d002fb6230cb1847f9a2e2b across 17 files. Audit f6f1152b762fdbbef24fed5cf76cf3586575e94c99e3c7c16bb6589ebe739cf8. Signed rank receipts 72573d305bca9b4bb585e8bbd5b5310cb154935af5cd16144409887e365a49b4.

The independent receipt calculation verified 46,518 directed observations, 16 repeated observations, 2,112 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.00975034. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 107 was 0.000. The first 107 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_anchor_hybrid_g040 step=200 elapsed=0.939h · 2026-12-24T12:46:45Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.41%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,153,390 tokens. Mean update time was 16.21 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 7d574775395d7fd2f541b81163c1e490ced9b635cc0bde33b0d3f5742ae4a515. Snapshot f143ce8442ce646f3d32477d5527fbf2fb52d5098fcb4aa36083ed76d801f1d4 across 17 files. Audit 12c60ae1a54ece65e4fc1894ae50abc591413eabecdb914d582fdfa8e803ea82. Signed rank receipts 37b996c53aa224eba9df631b788e85b5fd9a46de6806383f59767f87b95e4748.

The independent receipt calculation verified 87,161 directed observations, 30 repeated observations, 3,029 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0274683. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_anchor_hybrid_g040 step=250 elapsed=1.161h · 2026-12-24T13:00:07Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 76.79%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,962,011 tokens. Mean update time was 16.16 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 858bc8c3b5379a3df1263276c89c17f8323cc0a755d125d42532507c4fe1893b. Adapter df288265b1b0a165395519ff47ed5be2616023623b192eff69e06d5a2ad3cf39. Snapshot d8ff07514be347d5b456717e70bb817641cb84e6399d5974eb2a5919fef5ad10 across 17 files. Audit c517c2ded053cd6294d1f88940438ad2ade037a17e97beada7011709c95dc1c3. Signed rank receipts 8acd900d134ebaebc76e6bfaf636a197df430c926ded944e455b042db9f8b246.

The independent receipt calculation verified 109,652 directed observations, 39 repeated observations, 3,441 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0488912. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 250 was 0.000. The first 250 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_anchor_hybrid_g040 step=251 elapsed=1.167h · 2026-12-24T13:00:50Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 76.83%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,977,728 tokens. Mean update time was 16.16 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order bdf03a675c9a8612d4457e72685d87b93eced73534958ed99995fb282ee7c595. Adapter e7cc3e0c0b27d76ab94203e6f13f1631458949fe117301a8f0ac12b35ead80a4. Snapshot 37ef846bc3402336e1333f583d4b72f31a7e326620231e8d1b96e64ee6244103 across 17 files. Audit b2c510d5dc8553c1ec62914bfe9d6a22cddb3406c09bddb626a71c359a850a26. Signed rank receipts 2be8b3737f560beb272f9ab9636aba33b5536bb3d7ed08cf6f39f06c64150fe7.

The independent receipt calculation verified 110,077 directed observations, 39 repeated observations, 3,443 attenuated responses and 127 cited and placebo comparisons. Positive unscaled contrasts occurred on 71 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.002526, mean placebo minus cited log probability 0.014158, active fraction 0.002541, and mean squared placebo drift 0.006450. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 31 observation-conditioned and 96 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0488912. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 251 was 0.040. The first 250 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g040 | 1 | 0.04 | 3.430285 | 0.488419 | 0.389739 | 0.633948 | 1.619035 | 24.409 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.65253 |
| 251 | 0.04 | 127 | 3.43029 | 0.63395 | 1.61903 | 32.65253 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 63 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Compare all pre-binding training draws on mg4 · 2026-12-24T13:01:00Z

We paired all 64,000 warmup draws in mg4_anchor_hybrid_g020 (left) and mg4_anchor_hybrid_g040 (right) by update, rank, prompt occurrence and draw. The two inputs matched on all 8,000 ordered prompt occurrences, supervised initialization, recipe stream, seed and code. The auxiliary binding weight was zero throughout. The ordered concept and polarity lists differed for 4,386 draws, including 4,140 where the difference persisted after ignoring order. The correctness flag disagreed for 982 draws. The first difference in ordered signs occurred at update 1 and the first difference in correctness at update 3. Correct responses totalled 49,065 and 49,143, with 8 and 3 format failures respectively.

| Training slice | Draws | Ordered evidence differs | Multiset differs | Scores differ with same evidence | Format differs | Correct flag differs | Left correct only | Right correct only | Any recorded difference |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 64000 | 4386 | 4140 | 5043 | 9 | 982 | 452 | 530 | 10155 |
| Updates 1–1 | 256 | 1 | 1 | 3 | 0 | 0 | 0 | 0 | 4 |
| Updates 2–50 | 12544 | 561 | 545 | 707 | 0 | 117 | 61 | 56 | 1361 |
| Updates 51–100 | 12800 | 636 | 609 | 949 | 0 | 152 | 78 | 74 | 1721 |
| Updates 101–150 | 12800 | 912 | 862 | 1021 | 6 | 224 | 105 | 119 | 2104 |
| Updates 151–200 | 12800 | 996 | 945 | 1156 | 1 | 247 | 104 | 143 | 2303 |
| Updates 201–250 | 12800 | 1280 | 1178 | 1207 | 2 | 242 | 104 | 138 | 2662 |
| Rank 0 | 16000 | 1050 | 980 | 1163 | 3 | 202 | 96 | 106 | 2397 |
| Rank 1 | 16000 | 1082 | 1016 | 1249 | 0 | 246 | 121 | 125 | 2517 |
| Rank 2 | 16000 | 1145 | 1093 | 1359 | 0 | 288 | 128 | 160 | 2683 |
| Rank 3 | 16000 | 1109 | 1051 | 1272 | 6 | 246 | 107 | 139 | 2558 |

A multiset retains repeated concepts and their polarities. The scores column counts changes in the stored score arrays at equal ordered evidence. The other columns can overlap. A match on correctness allows two different wrong diagnoses. The stored records omit generated prose, so this table cannot establish identical text. The pending queues support a separate token-level check at the snapshot boundaries. The observation that trajectories can differ before either arm uses binding limits the attribution of later differences to a single hyperparameter. These are two training runs with a common seed and no held-out score was used.

This exploratory check followed the first MedGemma comparison at step 200. Both passes verified the full ordered receipt digests and produced identical aggregate bytes. Program 166e08db70937da197b335f94a2f51ab4ff38a9b989ce3b590cdf5fc36b6e248. Ordered prompts 2b6f78afceea2cb3e61fb24698d7994cdba34492ed2d8f27f38c005c379eaced. Summary 62689ac5bf74b061aba69ac2de5c1a59c93481f28dbd227c4414dc35b8246119.

## mg4_anchor_hybrid_g040 step=354 elapsed=1.640h · 2026-12-24T13:28:49Z

Verified 354 optimizer updates and 90,624 sampled responses. Mean training accuracy was 77.11%, with 4 invalid traces and 1 at the token limit. The ranks generated 5,648,376 tokens. Mean update time was 16.26 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a44d73826851e89cc09621b6a45fe0c6f5febd9df528d0cf5692e90d510399e2. Adapter 436a87139055a39895881db6c7bb033f4d969ccca0280fc9b6dcd5ef75785534. Snapshot 890342526c1924c22d6fc444694baf863de2fd2f0f0c86c67fcc148a27730f87 across 17 files. Audit e2a93f935f9fa1e0605d1659ef4c13419ae5896a6cf02c9e50e1af43e11d7b0b. Signed rank receipts 8b44e028225afef6243127970b835ed3c34927153f4e7f0f6886d7906b027320.

The independent receipt calculation verified 156,675 directed observations, 56 repeated observations, 4,149 attenuated responses and 11,384 cited and placebo comparisons. Positive unscaled contrasts occurred on 5,064 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.134144, mean placebo minus cited log probability 1.233336, active fraction 0.206343, and mean squared placebo drift 1.474859. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 2,218 observation-conditioned and 9,166 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0570983. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 354 was 0.040. The first 250 updates had zero interventions. The active phase has 104 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g040 | 104 | 0.04 | 12.857311 | 0.275015 | 0.319099 | 0.456607 | 5.020193 | 13.206 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.65253 |
| 251 | 0.04 | 127 | 3.43029 | 0.63395 | 1.61903 | 32.65253 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5014 |
| SkinCon | 4739 |
| IU-Xray | 1631 |

## mg4_anchor_hybrid_g040 step=400 elapsed=1.849h · 2026-12-24T13:41:23Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 77.36%, with 4 invalid traces and 1 at the token limit. The ranks generated 6,385,537 tokens. Mean update time was 16.27 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 96859bb7f360688acd32f5c0fd8a28541fbf44126d6b92bcd1d68c136270a306. Snapshot 230bd1bbc85e31a3bd0903e1d6d82d45c71383a2d4dc8eb5a1bff09578533d8d across 17 files. Audit 25d53136aa806c989ad72fd5fb1e4b4f7a436d9d274b5b9cd369c73db2521f76. Signed rank receipts fd61df93c1f8a9d5a47bad8c63750fb8c318852c51b8b51dd65b6028f69ed112.

The independent receipt calculation verified 177,135 directed observations, 64 repeated observations, 4,459 attenuated responses and 16,564 cited and placebo comparisons. Positive unscaled contrasts occurred on 7,497 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.168161, mean placebo minus cited log probability 1.793024, active fraction 0.259135, and mean squared placebo drift 2.006063. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,334 observation-conditioned and 13,230 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0570983. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.040. The first 250 updates had zero interventions. The active phase has 150 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g040 | 150 | 0.04 | 10.822368 | 0.268337 | 0.314262 | 0.448431 | 5.349501 | 12.818 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.65253 |
| 251 | 0.04 | 127 | 3.43029 | 0.63395 | 1.61903 | 32.65253 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 7343 |
| SkinCon | 6865 |
| IU-Xray | 2356 |

## Check the two binding loss caps for mg4_anchor_hybrid_g040 through 400 · 2026-12-24T13:42:29Z

At updates 251–400 of mg4_anchor_hybrid_g040, the intact negative log likelihood exceeded 2 nats in 2108/3334 (63.23%) diagnosis pairs and 54/13230 (0.41%) finding pairs. All three score derivatives of the binding loss were zero for 1469/3334 (44.06%) diagnosis pairs and 43/13230 (0.33%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 1454 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 16564 | 2164 | 1965 | 10.9865 | 0.0000 | 48.4062 | 2162 | 1800 | 1497 | 1512 | 11986 |
| Diagnosis | 3334 | 477 | 278 | 54.4642 | 47.5938 | 128.1359 | 2108 | 1506 | 1454 | 1469 | 645 |
| Finding | 13230 | 1687 | 1687 | 0.0300 | 0.0000 | 0.0000 | 54 | 294 | 43 | 43 | 11341 |
| Observation prefix | 3334 | 477 | 278 | 54.4642 | 47.5938 | 128.1359 | 2108 | 1506 | 1454 | 1469 | 645 |
| Direct prefix | 13230 | 1687 | 1687 | 0.0300 | 0.0000 | 0.0000 | 54 | 294 | 43 | 43 | 11341 |
| Derm7pt diagnosis | 3334 | 477 | 278 | 54.4642 | 47.5938 | 128.1359 | 2108 | 1506 | 1454 | 1469 | 645 |
| Derm7pt finding | 4009 | 522 | 522 | 0.0693 | 0.0000 | 0.0012 | 47 | 112 | 36 | 36 | 3099 |
| SkinCon finding | 6865 | 870 | 870 | 0.0172 | 0.0000 | 0.0000 | 7 | 169 | 7 | 7 | 5894 |
| IU-Xray finding | 2356 | 295 | 295 | 0.0000 | 0.0000 | -0.0000 | 0 | 13 | 0 | 0 | 2348 |
| Formatted | 16564 | 2164 | 1965 | 10.9865 | 0.0000 | 48.4062 | 2162 | 1800 | 1497 | 1512 | 11986 |
| Derm7pt diagnosis, melanoma | 789 | 113 | 62 | 26.5683 | 0.0000 | 117.0000 | 227 | 216 | 193 | 194 | 150 |
| Derm7pt diagnosis, basal cell carcinoma | 510 | 66 | 18 | 52.2423 | 52.0625 | 112.6500 | 381 | 313 | 292 | 302 | 8 |
| Derm7pt diagnosis, nevus | 1387 | 200 | 161 | 91.2324 | 90.6875 | 148.1047 | 1387 | 906 | 906 | 910 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 113 | 24 | 10 | 65.7625 | 67.6250 | 104.3750 | 113 | 63 | 63 | 63 | 0 |
| Derm7pt diagnosis, other | 535 | 74 | 27 | 0.0136 | 0.0000 | -0.0000 | 0 | 8 | 0 | 0 | 487 |
| Derm7pt finding, absent | 3516 | 448 | 448 | 0.0364 | 0.0000 | 0.0000 | 21 | 48 | 20 | 20 | 2995 |
| Derm7pt finding, present | 493 | 74 | 74 | 0.3043 | 0.0002 | 0.4741 | 26 | 64 | 16 | 16 | 104 |
| SkinCon finding, absent | 4638 | 587 | 587 | 0.0226 | 0.0000 | 0.0000 | 7 | 128 | 7 | 7 | 3992 |
| SkinCon finding, present | 2227 | 283 | 283 | 0.0061 | 0.0000 | 0.0000 | 0 | 41 | 0 | 0 | 1902 |
| IU-Xray finding, absent | 2040 | 255 | 255 | 0.0000 | 0.0000 | 0.0000 | 0 | 6 | 0 | 0 | 2040 |
| IU-Xray finding, present | 316 | 40 | 40 | 0.0000 | 0.0000 | -0.0000 | 0 | 7 | 0 | 0 | 308 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1004 | 49.8999 | 639 | 476 | 258 |
| 251-300 | Derm7pt/finding | 1359 | 0.1268 | 32 | 26 | 859 |
| 251-300 | SkinCon/finding | 2287 | 0.0267 | 5 | 5 | 1903 |
| 251-300 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 784 |
| 301-350 | Derm7pt/disease | 1130 | 82.8035 | 795 | 543 | 197 |
| 301-350 | Derm7pt/finding | 1320 | 0.0293 | 3 | 2 | 1144 |
| 301-350 | SkinCon/finding | 2261 | 0.0163 | 2 | 2 | 2015 |
| 301-350 | IU-Xray/finding | 775 | 0.0000 | 0 | 0 | 775 |
| 351-400 | Derm7pt/disease | 1200 | 31.5969 | 674 | 435 | 190 |
| 351-400 | Derm7pt/finding | 1330 | 0.0502 | 12 | 8 | 1096 |
| 351-400 | SkinCon/finding | 2317 | 0.0088 | 0 | 0 | 1976 |
| 351-400 | IU-Xray/finding | 789 | 0.0000 | 0 | 0 | 789 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 1.6653e-16. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 25d53136aa806c989ad72fd5fb1e4b4f7a436d9d274b5b9cd369c73db2521f76. Slice summary 49ac8f3d4d117a9af3eb41793a5bb495a8d63de9aa6f682bd8fa050d17e3074b. Autograd summary d9af2e59c4195674cded1fd26e9da494280a25344c7534ca3c6df49f94dd1fd1.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_mg4_anchor_hybrid_g040_400 | 7af1059432ee5f49781c55a1c54e3b3190c995449e0e24261ec03f7aea413268 |
| capgrad_mg4_anchor_hybrid_g040_400_verify | c8e227e10272e422db05f92d8f260d22022fa8d5a1b2efb106baa852489f5733 |
| caps_mg4_anchor_hybrid_g040_400 | aa2decd954ce2f9135575c03840ae200a2fb481e19dbd8e3ac4fdb7ba86f6219 |
| caps_mg4_anchor_hybrid_g040_400_verify | ae39e15fbf31d680d1cae3e1d8780292b7e730931c49427664bdd3bde255bb2b |

## mg4_anchor_hybrid_g040 step=506 elapsed=2.323h · 2026-12-24T14:09:49Z

Verified 506 optimizer updates and 129,536 sampled responses. Mean training accuracy was 77.44%, with 4 invalid traces and 1 at the token limit. The ranks generated 8,075,360 tokens. Mean update time was 16.22 seconds. Highest policy allocation was 33.91 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 10ce2551e9b2b6b6e7ce49e9aa502088d0f9a4879a8e2e92587e1091109b2d0e. Adapter abebc0418b4dfab886e94915a0c2a9d2e878232ac793038b387d9b1e3615bf1e. Snapshot 11b795519cdf5587e33049a791ad14b5d0712b03882218323974d91587600939 across 17 files. Audit 667db662e4115515e4c22134b15b4fc16ab2dca82817f26f7a4ec115dd30a5f2. Signed rank receipts c9b2b8a38bac00695f404c2611eb040f6c5564322f73755ac7d7bbaef921d5e0.

The independent receipt calculation verified 223,814 directed observations, 83 repeated observations, 5,021 attenuated responses and 28,186 cited and placebo comparisons. Positive unscaled contrasts occurred on 12,580 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.194158, mean placebo minus cited log probability 2.620845, active fraction 0.356679, and mean squared placebo drift 2.432579. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,683 observation-conditioned and 22,503 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.089833. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 506 was 0.040. The first 250 updates had zero interventions. The active phase has 256 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g040 | 256 | 0.04 | 6.501032 | 0.187572 | 0.289979 | 0.383765 | 4.808145 | 8.746 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.65253 |
| 251 | 0.04 | 127 | 3.43029 | 0.63395 | 1.61903 | 32.65253 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 12489 |
| SkinCon | 11661 |
| IU-Xray | 4036 |

## mg4_anchor_hybrid_g040 step=600 elapsed=2.747h · 2026-12-24T14:35:15Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 77.66%, with 4 invalid traces and 1 at the token limit. The ranks generated 9,572,578 tokens. Mean update time was 16.22 seconds. Highest policy allocation was 33.91 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Snapshot 1eb0593bf12f14407ff041437ac43a24af6ac223c955402803d7dd9fadea68d2 across 13 files. Audit 871385fbfefea59635986801fa059931b9f14453a25a8790f01684bbd4fd3963. Signed rank receipts 39fcee7ea09c630c8c60d47a87a146ebf3b1ba39a38266fee07c1753b5109be0.

The independent receipt calculation verified 265,022 directed observations, 95 repeated observations, 5,482 attenuated responses and 38,678 cited and placebo comparisons. Positive unscaled contrasts occurred on 17,087 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.207841, mean placebo minus cited log probability 3.021667, active fraction 0.413688, and mean squared placebo drift 2.578372. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 7,888 observation-conditioned and 30,790 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0974136. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.040. The first 250 updates had zero interventions. The active phase has 350 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g040 | 350 | 0.04 | 4.819054 | 0.152936 | 0.279830 | 0.356299 | 4.420066 | 6.962 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.65253 |
| 251 | 0.04 | 127 | 3.43029 | 0.63395 | 1.61903 | 32.65253 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17178 |
| SkinCon | 15994 |
| IU-Xray | 5506 |

## Start mg4_anchor_hybrid_g040 clinical evaluation · 2026-12-24T14:35:43Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_anchor_hybrid_g040. Adapter SHA-256 is 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5.

## Pin six MedGemma development adapters · 2026-12-24T14:36:22Z

Six step-600 adapters are committed under e5605563b8dab22a42b72fe0bdf7d12989a96a288864dff51d10d793b396ebb8. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. Two will run new inference. Neither a score nor a prediction determined the roster.

| Policy | Adapter SHA-256 |
| --- | ---: |
| MedGemma Outcome-GRPO | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma Occlusion | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| MedGemma CausalDDx-GRPO-only | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma CausalDDx v1 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| MedGemma CausalDDx in-domain hybrid 0.020 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 |

## Match training prompts and intact answer contexts for mg4_anchor_hybrid_g040 through 600 · 2026-12-24T14:37:19Z

Of 229 matched Derm7pt diagnosis prompts for mg4_anchor_hybrid_g040, 47 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 48.838 to 1.443 nats. On those same prompts, the correct fraction across all sampled training answers went from 88.74% to 92.29%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor.

We split the signed active updates at 425, giving two windows of 175 optimizer updates each. This check was prompted by the high aggregate training NLL and the short early queue sample. No model was rerun. The comparison restricts the in-domain analysis to prompt IDs observed in both windows, then asks which had a correct assigned pair in each window, then which of those had the same masked observation tokens for diagnosis and a common direct tag for findings. The training identity fixes the cached input, answer and tokenizer within the run. The mask check uses the saved SHA-256 of the sampled IDs through the answer tag, the mask length and the scored length for observation-conditioned inputs. It makes no claim about the rest of the generated answer. No Derm1M draws enter the estimates.

| Training slice | Unique IDs | IDs in both windows | Draws on repeated IDs | IDs paired in both | Matched IDs | Matched cases | Matched contexts | Early pairs | Late pairs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 341 | 320 | 10864 | 263 | 229 | 229 | 623 | 1298 | 1648 |
| All findings | 4019 | 154 | 2464 | 150 | 150 | 138 | 150 | 1193 | 1193 |
| Derm7pt finding | 1368 | 18 | 288 | 17 | 17 | 17 | 17 | 131 | 129 |
| SkinCon finding | 2100 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray finding | 551 | 136 | 2176 | 133 | 133 | 121 | 133 | 1062 | 1064 |
| melanoma | 80 | 80 | 2824 | 63 | 59 | 59 | 153 | 277 | 333 |
| basal cell carcinoma | 19 | 19 | 1304 | 18 | 18 | 18 | 121 | 297 | 415 |
| nevus | 199 | 178 | 4016 | 156 | 128 | 128 | 269 | 515 | 616 |
| seborrheic keratosis | 14 | 14 | 1064 | 6 | 6 | 6 | 16 | 41 | 53 |
| other | 29 | 29 | 1656 | 20 | 18 | 18 | 64 | 168 | 231 |
| Derm7pt absent | 1048 | 15 | 240 | 15 | 15 | 15 | 15 | 115 | 113 |
| Derm7pt present | 320 | 3 | 48 | 2 | 2 | 2 | 2 | 16 | 16 |
| SkinCon absent | 1416 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon present | 684 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray absent | 476 | 120 | 1920 | 119 | 119 | 108 | 119 | 952 | 952 |
| IU-Xray present | 75 | 16 | 256 | 14 | 14 | 14 | 14 | 110 | 112 |

For the intact NLL we average multiple paired draws of an identical context within an update, then give equal weight to updates, matched contexts within each prompt and finally prompt IDs. Late minus early is calculated per prompt. The sampled accuracy columns include all draws for the stated prompt IDs in each window, including incorrect or malformed answers. Each prompt has equal weight. Accuracy uses full training responses generated with the one-update sampling lag. It is not restricted to correct paired draws or to the shorter prefix scored by the auxiliary loss. Matching on at least one assigned correct draw in both windows selects the prompts. The two columns therefore describe different populations.

| Training slice | Sampled accuracy, all repeated | Sampled accuracy, matched | Early NLL | Late NLL | Mean change | Median change | Higher | Equal | Lower |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 71.55% to 78.41% | 88.74% to 92.29% | 48.8381 | 1.4430 | -47.3950 | -36.9375 | 47 | 0 | 182 |
| All findings | 96.83% to 97.32% | 99.42% to 99.42% | 0.0232 | 0.0301 | +0.0069 | +0.0000 | 5 | 144 | 1 |
| Derm7pt finding | 90.97% to 93.75% | 96.32% to 94.85% | 0.2047 | 0.2654 | +0.0607 | +0.0000 | 4 | 12 | 1 |
| SkinCon finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray finding | 97.61% to 97.79% | 99.81% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 1 | 132 | 0 |
| melanoma | 67.19% to 75.99% | 88.88% to 94.03% | 16.8235 | 0.7049 | -16.1186 | -0.0000 | 28 | 0 | 31 |
| basal cell carcinoma | 91.84% to 90.07% | 96.94% to 95.07% | 41.8623 | 1.2149 | -40.6474 | -36.8465 | 1 | 0 | 17 |
| nevus | 75.55% to 90.41% | 88.75% to 99.02% | 71.5909 | 0.4079 | -71.1830 | -64.3744 | 0 | 0 | 128 |
| seborrheic keratosis | 22.49% to 10.54% | 50.42% to 24.58% | 45.6770 | 26.0895 | -19.5875 | -8.7025 | 0 | 0 | 6 |
| other | 69.45% to 36.59% | 92.74% to 58.54% | 0.0061 | 3.2359 | +3.2298 | +0.5257 | 18 | 0 | 0 |
| Derm7pt absent | 95.83% to 94.17% | 95.83% to 94.17% | 0.2300 | 0.3007 | +0.0708 | +0.0000 | 3 | 12 | 0 |
| Derm7pt present | 66.67% to 91.67% | 100.00% to 100.00% | 0.0149 | 0.0000 | -0.0149 | -0.0149 | 1 | 0 | 1 |
| SkinCon absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray absent | 99.17% to 99.17% | 100.00% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 0 | 119 | 0 |
| IU-Xray present | 85.94% to 87.50% | 98.21% to 100.00% | 0.0000 | 0.0000 | +0.0000 | +0.0000 | 1 | 13 | 0 |

The first saturation column averages the indicator of NLL greater than 2 over the same hierarchy. The next two count prompt means crossing 2 in each direction. They need not equal the difference in individual cap counts. The final column gives the largest within-update range of intact NLL across all repeated inputs in that slice, before requiring a two-window match. BF16 and batch composition can affect otherwise equal inputs. The second observation of a case also follows additional training. These results are descriptive, with no adjustment to training or selection.

| Training slice | Above 2 early to late | Prompt mean moved above | Prompt mean moved to or below | Maximum within-update range |
| --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 64.83% to 11.32% | 13 | 147 | 3.0938 |
| All findings | 0.67% to 0.67% | 0 | 0 | 0.4944 |
| Derm7pt finding | 5.88% to 5.88% | 0 | 0 | 0.4944 |
| SkinCon finding | — to — | 0 | 0 | 0.2167 |
| IU-Xray finding | 0.00% to 0.00% | 0 | 0 | 0.1328 |
| melanoma | 21.85% to 7.86% | 4 | 17 | 3.0938 |
| basal cell carcinoma | 60.07% to 15.51% | 1 | 15 | 2.0625 |
| nevus | 92.77% to 5.08% | 0 | 115 | 2.4375 |
| seborrheic keratosis | 100.00% to 100.00% | 0 | 0 | 0.5000 |
| other | 0.00% to 33.29% | 8 | 0 | 0.0011 |
| Derm7pt absent | 6.67% to 6.67% | 0 | 0 | 0.2417 |
| Derm7pt present | 0.00% to 0.00% | 0 | 0 | 0.4944 |
| SkinCon absent | — to — | 0 | 0 | 0.2167 |
| SkinCon present | — to — | 0 | 0 | 0.0213 |
| IU-Xray absent | 0.00% to 0.00% | 0 | 0 | 0.1328 |
| IU-Xray present | 0.00% to 0.00% | 0 | 0 | 0.0000 |

An independent SQL reduction checked 336 fields with maximum absolute difference 0. The entire report was regenerated byte for byte. The active draw order has digest 98324d8dd779c30411c74ede15d229b4346a0cdc04747fc9d9f89d4943623fe9. Input 871385fbfefea59635986801fa059931b9f14453a25a8790f01684bbd4fd3963. Signed training claims 39fcee7ea09c630c8c60d47a87a146ebf3b1ba39a38266fee07c1753b5109be0. Analysis program 398ba04bc879b54a10580bae79c8f99bc0b1a4997188783462fdc929fcc946fd. Aggregate 626e1590de34abeb575185277a6c1cd71191fbef7eb33ceeb21c4f3332e963d4.

| Verification job | Guard SHA-256 |
| --- | --- |
| matched_mg4_anchor_hybrid_g040_600 | 0d81535502e41d1c09d1e8444934e071c00b01f5cb5d418314bd8ce62152ac05 |
| matched_mg4_anchor_hybrid_g040_600_verify | 7a6fc65ee036a41f39d001af2bbc5e72eb4502b60a356fa82f56dae624b40713 |

## Locate repeated diagnostic labels in saved training responses for mg4_anchor_hybrid_g040 · 2026-12-24T14:37:36Z

For mg4_anchor_hybrid_g040, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 37 of 37 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.079685 nats in the differential and 9.0813e-06 in the final answer.

The source is five saved queues with 20 prompt occurrences, 20 distinct prompts and eight draws per occurrence. All correct, incorrect and malformed draws count in coverage. For probabilities we require the training format check, one differential before one answer, agreement between the first named class and answer, no earlier class mention and exact token boundaries. The match ignores case and allows leading whitespace inside the first token. One column counts draws with larger NLL at the first mention. The paired differences subtract final NLL from differential NLL. The prompt mean first averages paired differences within each prompt. Other summaries weight each retained draw equally. Queue numbers are checkpoint indices. Generation used index minus one and the following update used index plus one. These queues cover different prompts.

| Training slice | Draws | Pairs | Prompt IDs | Differential NLL | Final NLL | Median difference | Prompt mean difference | Larger | Equal | Smaller |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 160 | 160 | 20 | 0.079685 | 9.0813e-06 | 0.0081598 | 0.079676 | 128 | 0 | 32 |
| Excluding answers labelled other | 156 | 156 | 20 | 0.065331 | 9.3141e-06 | 0.0070072 | 0.079377 | 124 | 0 | 32 |
| Correct | 123 | 123 | 16 | 0.052125 | 7.9616e-06 | 0.0052169 | 0.072201 | 99 | 0 | 24 |
| Incorrect | 37 | 37 | 6 | 0.1713 | 1.2803e-05 | 0.035831 | 0.54813 | 29 | 0 | 8 |
| Assigned to binding | 71 | 71 | 9 | 0.041208 | 1.3793e-05 | 0.0026301 | 0.044418 | 47 | 0 | 24 |
| Same sampled label token IDs | 0 | 0 | 0 | — | — | — | — | 0 | 0 | 0 |
| At most one distinct class in differential | 160 | 160 | 20 | 0.079685 | 9.0813e-06 | 0.0081598 | 0.079676 | 128 | 0 | 32 |
| Queue 3 | 32 | 32 | 4 | 0.013419 | 0 | 0.0061118 | 0.013419 | 32 | 0 | 0 |
| Queue 200 | 32 | 32 | 4 | 0.18248 | 0 | 0.043702 | 0.18248 | 32 | 0 | 0 |
| Queue 250 | 32 | 32 | 4 | 0.14719 | 0 | 0.016036 | 0.14719 | 32 | 0 | 0 |
| Queue 251 | 32 | 32 | 4 | 0.055321 | 0 | 0.046648 | 0.055321 | 32 | 0 | 0 |
| Queue 400 | 32 | 32 | 4 | 1.3023e-05 | 4.5406e-05 | -3.0218e-05 | -3.2383e-05 | 0 | 0 | 32 |

The next columns separate the first token from the full label. The frozen SFT model scores the same sampled paths. Both sets of stored log probabilities use temperature 0.8. The binding loss uses temperature 1, a different adapter state and a constructed prefix. A literal name is not necessarily a decision and a repeated answer can be wrong. Differences can also reflect tokenization, preceding text and the conditioning on agreement. This exploratory audit gives no estimate of the causal effect of an edit or of held-out accuracy. No inference, optimizer update or policy selection was performed.

| Training slice | Sampled first token in differential | Sampled first token in answer | SFT whole label in differential | SFT whole label in answer |
| --- | --- | --- | --- | --- |
| All | 0.079685 | 9.0813e-06 | 0.95067 | 1.2666e-08 |
| Excluding answers labelled other | 0.065331 | 9.3141e-06 | 0.95827 | 1.2991e-08 |
| Correct | 0.052125 | 7.9616e-06 | 0.67907 | 7.7534e-09 |
| Incorrect | 0.1713 | 1.2803e-05 | 1.8536 | 2.8997e-08 |
| Assigned to binding | 0.041207 | 1.3793e-05 | 0.75079 | 0 |
| Same sampled label token IDs | — | — | — | — |
| At most one distinct class in differential | 0.079685 | 9.0813e-06 | 0.95067 | 1.2666e-08 |
| Queue 3 | 0.013419 | 0 | 0.012585 | 0 |
| Queue 200 | 0.18248 | 0 | 1.3409 | 4.4703e-08 |
| Queue 250 | 0.14719 | 0 | 0.92281 | 0 |
| Queue 251 | 0.055321 | 0 | 2.4726 | 1.8626e-08 |
| Queue 400 | 1.3023e-05 | 4.5406e-05 | 0.0044397 | 0 |

Program revision 59e84777695145f0283e9fb55e5b8c1e92e23385. Local synthetic checks covered 60 responses and rejected 13 corrupted inputs. The ACL suite passed 2,151 tests. Each other cohort passed 2,150 and skipped one. A second read reproduced the result byte for byte. Independent SQL checked 612 fields with maximum absolute error 0. Input digest d6083c69bae132f880abba8fcda12cefe37af8ce5c860f8757408c38a0f1ced7. Aggregate f9c4de8f878de5beebad2991b0594725c797ee7914920c97f90e681f6f1fb3be.

## Check the two binding loss caps for mg4_anchor_hybrid_g040 through 600 · 2026-12-24T14:37:49Z

At updates 251–600 of mg4_anchor_hybrid_g040, the intact negative log likelihood exceeded 2 nats in 2604/7888 (33.01%) diagnosis pairs and 109/30790 (0.35%) finding pairs. All three score derivatives of the binding loss were zero for 1852/7888 (23.48%) diagnosis pairs and 81/30790 (0.26%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 1834 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 38678 | 5037 | 4073 | 4.8818 | 0.0000 | 0.0380 | 2713 | 2650 | 1915 | 1933 | 28033 |
| Diagnosis | 7888 | 1100 | 312 | 23.8316 | 0.0000 | 108.2063 | 2604 | 2049 | 1834 | 1852 | 1399 |
| Finding | 30790 | 3937 | 3761 | 0.0271 | 0.0000 | 0.0000 | 109 | 601 | 81 | 81 | 26634 |
| Observation prefix | 7888 | 1100 | 312 | 23.8316 | 0.0000 | 108.2063 | 2604 | 2049 | 1834 | 1852 | 1399 |
| Direct prefix | 30790 | 3937 | 3761 | 0.0271 | 0.0000 | 0.0000 | 109 | 601 | 81 | 81 | 26634 |
| Derm7pt diagnosis | 7888 | 1100 | 312 | 23.8316 | 0.0000 | 108.2063 | 2604 | 2049 | 1834 | 1852 | 1399 |
| Derm7pt finding | 9290 | 1220 | 1190 | 0.0620 | 0.0000 | 0.0019 | 88 | 215 | 60 | 60 | 7305 |
| SkinCon finding | 15994 | 2028 | 2028 | 0.0144 | 0.0000 | 0.0000 | 15 | 331 | 15 | 15 | 13861 |
| IU-Xray finding | 5506 | 689 | 543 | 0.0050 | 0.0000 | -0.0000 | 6 | 55 | 6 | 6 | 5468 |
| Formatted | 38678 | 5037 | 4073 | 4.8818 | 0.0000 | 0.0380 | 2713 | 2650 | 1915 | 1933 | 28033 |
| Derm7pt diagnosis, melanoma | 2013 | 280 | 69 | 10.7082 | 0.0000 | 26.0000 | 301 | 306 | 256 | 257 | 262 |
| Derm7pt diagnosis, basal cell carcinoma | 1181 | 154 | 18 | 23.0590 | 0.0009 | 97.6250 | 455 | 409 | 356 | 366 | 170 |
| Derm7pt diagnosis, nevus | 3614 | 488 | 188 | 35.8282 | 0.0029 | 123.9406 | 1614 | 1158 | 1073 | 1079 | 356 |
| Derm7pt diagnosis, seborrheic keratosis | 184 | 42 | 10 | 49.8947 | 41.8750 | 96.2500 | 184 | 115 | 115 | 115 | 0 |
| Derm7pt diagnosis, other | 896 | 136 | 27 | 0.5930 | 0.0000 | 0.1029 | 50 | 61 | 34 | 35 | 611 |
| Derm7pt finding, absent | 7979 | 1024 | 997 | 0.0393 | 0.0000 | 0.0001 | 48 | 119 | 37 | 37 | 6771 |
| Derm7pt finding, present | 1311 | 196 | 193 | 0.1998 | 0.0000 | 0.3138 | 40 | 96 | 23 | 23 | 534 |
| SkinCon finding, absent | 10742 | 1361 | 1361 | 0.0175 | 0.0000 | 0.0000 | 13 | 241 | 13 | 13 | 9343 |
| SkinCon finding, present | 5252 | 667 | 667 | 0.0080 | 0.0000 | 0.0000 | 2 | 90 | 2 | 2 | 4518 |
| IU-Xray finding, absent | 4832 | 604 | 473 | 0.0013 | 0.0000 | -0.0000 | 0 | 30 | 0 | 0 | 4816 |
| IU-Xray finding, present | 674 | 85 | 70 | 0.0314 | 0.0000 | -0.0000 | 6 | 25 | 6 | 6 | 652 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1004 | 49.8999 | 639 | 476 | 258 |
| 251-300 | Derm7pt/finding | 1359 | 0.1268 | 32 | 26 | 859 |
| 251-300 | SkinCon/finding | 2287 | 0.0267 | 5 | 5 | 1903 |
| 251-300 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 784 |
| 301-350 | Derm7pt/disease | 1130 | 82.8035 | 795 | 543 | 197 |
| 301-350 | Derm7pt/finding | 1320 | 0.0293 | 3 | 2 | 1144 |
| 301-350 | SkinCon/finding | 2261 | 0.0163 | 2 | 2 | 2015 |
| 301-350 | IU-Xray/finding | 775 | 0.0000 | 0 | 0 | 775 |
| 351-400 | Derm7pt/disease | 1200 | 31.5969 | 674 | 435 | 190 |
| 351-400 | Derm7pt/finding | 1330 | 0.0502 | 12 | 8 | 1096 |
| 351-400 | SkinCon/finding | 2317 | 0.0088 | 0 | 0 | 1976 |
| 351-400 | IU-Xray/finding | 789 | 0.0000 | 0 | 0 | 789 |
| 401-450 | Derm7pt/disease | 1114 | 2.7521 | 210 | 133 | 37 |
| 401-450 | Derm7pt/finding | 1351 | 0.0531 | 9 | 7 | 1086 |
| 401-450 | SkinCon/finding | 2275 | 0.0107 | 3 | 3 | 2063 |
| 401-450 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 784 |
| 451-500 | Derm7pt/disease | 1099 | 0.8243 | 90 | 78 | 186 |
| 451-500 | Derm7pt/finding | 1299 | 0.0476 | 7 | 2 | 1096 |
| 451-500 | SkinCon/finding | 2241 | 0.0102 | 1 | 1 | 1976 |
| 451-500 | IU-Xray/finding | 792 | 0.0000 | 0 | 0 | 784 |
| 501-550 | Derm7pt/disease | 1157 | 1.0735 | 105 | 87 | 242 |
| 501-550 | Derm7pt/finding | 1327 | 0.0693 | 19 | 12 | 1024 |
| 501-550 | SkinCon/finding | 2296 | 0.0120 | 1 | 1 | 1968 |
| 501-550 | IU-Xray/finding | 790 | 0.0350 | 6 | 6 | 776 |
| 551-600 | Derm7pt/disease | 1184 | 1.0017 | 91 | 82 | 289 |
| 551-600 | Derm7pt/finding | 1304 | 0.0557 | 6 | 3 | 1000 |
| 551-600 | SkinCon/finding | 2317 | 0.0160 | 3 | 3 | 1960 |
| 551-600 | IU-Xray/finding | 776 | 0.0000 | 0 | 0 | 776 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 1.6653e-16. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 871385fbfefea59635986801fa059931b9f14453a25a8790f01684bbd4fd3963. Slice summary cda94c0de26164ce124ae480d97fce19f54027ed4ad7b7aa003ead2aa4435bd1. Autograd summary 6731b0cc1ba1f7b33b13cc4c0be998588b2f777dd4b33ebaf7f2307e2e4cdee3.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_mg4_anchor_hybrid_g040_600 | 129e973936950414325e87a2161b1d58f6a2bce9e2e7cec78456b89fac61365e |
| capgrad_mg4_anchor_hybrid_g040_600_verify | 972ea5281cc2edccd628ece0163d736690b7071862adc743ef4aaa59360f4606 |
| caps_mg4_anchor_hybrid_g040_600 | 7e159e6808f1101494dc901f12385387e4f1e42e973a535919e07d41bc3e5cde |
| caps_mg4_anchor_hybrid_g040_600_verify | c01963593818496f22afbdeb728591429bd0d758b6cd6572fe4d99afc2dd9c28 |

## Check training gradient alignment for mg4_anchor_hybrid_g040 · 2026-12-24T14:56:51Z

MedGemma CausalDDx T026 hybrid 0.040. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 17.042. A ratio between four and twenty accounted for 7.34% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 14 cases and decreased it on 20. The mean change was -7.4163. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy.

The signed training panel supplied 243 eligible binary finding occurrences from a previous policy. The 195 distinct direct-view inputs retained all repeated counts within each case. All rows use the same direct answer prefix and the 0.30 margin loss with and without the 0.50 intact term. The earlier T025 policy originally trained at margin 0.40. The historical CausalDDx-GRPO-only comparator never trained with the visual loss. Neither historical objective has been relabeled. The 250-update snapshot precedes activation. No gradients were applied and all outputs are conditional on the earlier panel.

### Parameter gradients on selected visual edits

The numerator is the Euclidean norm of the gradient of the cited log probability of the gold answer with respect to all trainable LoRA parameters. The denominator is the corresponding placebo norm. We compute a weighted median and quartiles over occurrences. Cases contribute equal mass and retain within-case multiplicity. Active restricts to nonzero cited hinge coefficients after the contrast cap. Defined excludes zero placebo norms, and subsequent proportions condition on the defined mass. A dash indicates a missing denominator.

| Policy | Step | Set | Cases | Defined % | Median | Q1 | Q3 | Below 1 % | 4 to 20 % | Above 20 % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | All | 34 | 100.00 | 5.463 | 0.80781 | 3.8732e+10 | 29.53 | 13.55 | 43.01 |
| CausalDDx-GRPO-only (ontology) | 600 | Active | 23 | 100.00 | 2.9277 | 0.54468 | 18.915 | 34.96 | 20.03 | 24.46 |
| CausalDDx T026 hybrid 0.040 | 250 | All | 34 | 100.00 | 10.397 | 0.98309 | 2.804e+05 | 25.00 | 6.55 | 47.48 |
| CausalDDx T026 hybrid 0.040 | 250 | Active | 24 | 100.00 | 1.8446 | 0.74017 | 54.833 | 31.94 | 7.89 | 30.28 |
| CausalDDx T026 hybrid 0.040 | 600 | All | 34 | 100.00 | 17.042 | 1.0317 | 1.1826e+14 | 24.79 | 7.34 | 48.42 |
| CausalDDx T026 hybrid 0.040 | 600 | Active | 21 | 100.00 | 1.6326 | 0.36962 | 40.812 | 35.37 | 11.28 | 26.62 |

### Directional change in intact log likelihood

For each case we form the inner product of its mean intact log-likelihood gradient with a negative mean loss gradient. Other averages the loss gradients of the other 33 cases. Own uses that same case. All includes all 34. The gradients average the repeated occurrences within each case. View combines three separately differentiated log-likelihood gradients using scalar coefficients. Joint differentiates each complete loss directly. BF16 backpropagation can make these paths differ. Base omits the extra intact term. Live includes it. Entries are raw changes per unit step along the negative loss gradient. Δ is Live minus Base. The last six columns count cases using the strict numerical sign. A transition ends at zero or above in the negative-to-nonnegative column and below zero in the opposite column. No tolerance band is imposed. Inspect magnitudes alongside signs.

| Policy | Step | Path | Source | Base | Live | Mean Δ | Median Δ | Up | Down | Base negative | Live negative | Neg to nonneg | Nonneg to neg |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | view | other | -8.9605 | -30.612 | -21.652 | 7.182e-11 | 30 | 4 | 3 | 4 | 0 | 1 |
| CausalDDx-GRPO-only (ontology) | 600 | view | own | 1079.5 | 4473.5 | 3394 | 2.3047e-18 | 33 | 0 | 14 | 11 | 3 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | view | all | 23.054 | 101.86 | 78.807 | 6.9708e-11 | 30 | 4 | 3 | 4 | 0 | 1 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | other | -8.9253 | -30.565 | -21.64 | 7.2013e-11 | 30 | 4 | 3 | 4 | 0 | 1 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | own | 1078.5 | 4476.4 | 3397.9 | 5.8382e-17 | 32 | 1 | 14 | 11 | 3 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | all | 23.058 | 101.99 | 78.934 | 6.9895e-11 | 30 | 4 | 3 | 4 | 0 | 1 |
| CausalDDx T026 hybrid 0.040 | 250 | view | other | -0.68311 | -6.357 | -5.6739 | -1.3245e-08 | 12 | 22 | 15 | 24 | 2 | 11 |
| CausalDDx T026 hybrid 0.040 | 250 | view | own | -74.188 | 298.29 | 372.48 | 1.7974e-09 | 33 | 0 | 10 | 7 | 3 | 0 |
| CausalDDx T026 hybrid 0.040 | 250 | view | all | -2.845 | 2.6032 | 5.4483 | -1.2855e-08 | 12 | 22 | 12 | 22 | 3 | 13 |
| CausalDDx T026 hybrid 0.040 | 250 | joint | other | -0.67375 | -6.3859 | -5.7122 | -1.3158e-08 | 12 | 22 | 16 | 24 | 2 | 10 |
| CausalDDx T026 hybrid 0.040 | 250 | joint | own | -74.121 | 298.51 | 372.63 | 6.3386e-10 | 32 | 1 | 10 | 7 | 3 | 0 |
| CausalDDx T026 hybrid 0.040 | 250 | joint | all | -2.834 | 2.5817 | 5.4157 | -1.2771e-08 | 12 | 22 | 13 | 22 | 3 | 12 |
| CausalDDx T026 hybrid 0.040 | 600 | view | other | -4.0158 | -11.469 | -7.453 | -3.0224e-16 | 14 | 20 | 22 | 20 | 2 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | view | own | 298.78 | 904.75 | 605.96 | 4.161e-26 | 30 | 0 | 12 | 11 | 1 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | view | all | 4.89 | 15.479 | 10.589 | -2.9335e-16 | 14 | 20 | 20 | 19 | 1 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | joint | other | -4.0638 | -11.48 | -7.4163 | -3.0192e-16 | 14 | 20 | 22 | 20 | 2 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | joint | own | 298.86 | 904.91 | 606.05 | 2.8578e-26 | 27 | 6 | 12 | 11 | 1 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | joint | all | 4.8459 | 15.473 | 10.627 | -2.9304e-16 | 14 | 20 | 20 | 19 | 1 | 0 |

The case's own gradient contributes mechanically whenever the likelihood penalty is active. Whether other cases benefit depends on cross-case alignment. These are local directional derivatives, before GRPO, binding weights, gradient clipping or AdamW. They cannot identify a causal explanation for changes between trained checkpoints. Results are descriptive and have no role in selection.

| Policy | Step | LoRA parameters | Active hinge % | Uncapped intact term % | Largest view vs joint score difference |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | 59604992 | 67.65 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.040 | 250 | 59604992 | 67.65 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.040 | 600 | 59604992 | 61.76 | 97.06 | 0 |

The two calculations used identical input feature digests within and across policies. The maximum score difference refers to the three log probabilities before differentiating. Report digest ad03675e4a18b3a10c98aa4ef71040804c5da748e65fa1ee1d14071d60136ae9. Design 8c35d6fa84b40c23750495421e5159c19f4a3b7acf2decc6be716ef65c513df5. No gradients, responses or example identifiers are included.

## Verify the fixed development likelihood changes for MedGemma · 2026-12-24T15:00:19Z

On the screened MedGemma development inputs, the mean change in direct answer span negative log likelihood from step 250 to 600 was CausalDDx hybrid 0.020 +89.5520, +0.7301, +0.5970 and CausalDDx hybrid 0.040 +4.2497, +0.6320, +0.0776 nats, respectively for Derm7pt, SkinCon and IU-Xray. A negative value indicates higher likelihood for the correct answer. These fixed-prefix comparisons have no role in selection or in the free first-answer clinical scorecard.

All 12 snapshots scored the same 573 cases and 1,689 options each with no visual edits, sampled observations or closing tag. Each row uses the temperature-one token loss from the binding objective and sums over the joint answer span. The second loss conditions on the available label strings. A shift in the raw span loss need not change the relative scores of the options. The final column measures the share of span losses strictly above 2 nats. That threshold describes the loss cap. The diagnostic does not condition on training eligibility.

Each entry has a paired, target-stratified 95% percentile interval from 10,000 case draws with seed 2027. Intervals are descriptive with no multiplicity correction. An empty stratum has no estimate, and a single case has no interval. The positive diagnosis stratum combines melanoma and basal cell carcinoma. The two-distinct-file analysis uses the 176 cases with two different image paths.

### Paired development changes on intact images

The process control is CausalDDx-GRPO-only (ontology). The earlier policy is CausalDDx T025 hybrid 0.025. Endpoint rows subtract the comparator at 600. Change rows subtract its 200-to-600 change from the corresponding change for the current policy. This window includes the last 50 warmup steps. The comparisons vary more than the likelihood term, and a hybrid diagnosis policy trained with an observation prefix can behave differently in this direct context.

| Development group | N | Policy | Contrast | Δ span NLL (nats) | Δ option NLL (nats) | Δ above cap (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 600 minus 250 | +89.5520 [+83.1151, +95.8757] | +89.7574 [+83.3401, +96.0565] | +37.0166 [+29.8343, +44.1989] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 600 minus process control | +86.3250 [+79.8516, +92.6148] | +86.4205 [+79.9502, +92.6936] | +30.9392 [+24.3094, +37.5691] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | Change relative to process control | +86.4162 [+79.9404, +92.7075] | +86.4660 [+79.9891, +92.7645] | +33.1492 [+26.5193, +40.3315] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 600 minus earlier policy | -51.1006 [-54.7562, -47.4940] | -51.1007 [-54.7562, -47.4942] | -3.8674 [-6.6298, -1.6575] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +8.1396 [+4.0521, +12.1852] | +8.3927 [+4.3260, +12.4327] | +38.6740 [+31.4917, +45.8564] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 600 minus 250 | +4.2497 [+3.1014, +5.4286] | +4.4279 [+3.2793, +5.6100] | -10.4972 [-16.5746, -4.4199] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 600 minus process control | +1.0180 [-0.0087, +2.0410] | +1.0445 [+0.0075, +2.0851] | -18.7845 [-24.8757, -12.1547] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | Change relative to process control | +1.0458 [+0.0323, +2.0562] | +1.0943 [+0.0710, +2.1188] | -16.0221 [-22.0994, -9.9448] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 600 minus earlier policy | -136.4076 [-143.0033, -129.6046] | -136.4767 [-143.0646, -129.6522] | -53.5912 [-59.6685, -47.5138] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | Change relative to earlier policy | -77.2308 [-82.1291, -72.1005] | -76.9790 [-81.8594, -71.8827] | -10.4972 [-16.5746, -4.4199] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 600 minus 250 | +90.8405 [+84.2757, +97.2781] | +91.0503 [+84.4972, +97.4692] | +39.7727 [+32.9545, +46.5909] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 600 minus process control | +87.7596 [+81.1720, +94.2095] | +87.8577 [+81.3060, +94.3169] | +33.5227 [+27.2727, +39.7727] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | Change relative to process control | +87.8548 [+81.2812, +94.3226] | +87.9068 [+81.3323, +94.3815] | +35.2273 [+28.4091, +42.0455] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 600 minus earlier policy | -51.6142 [-55.3211, -47.8715] | -51.6143 [-55.3211, -47.8717] | -3.9773 [-6.8182, -1.7045] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +8.4715 [+4.1995, +12.6516] | +8.7270 [+4.4606, +12.8779] | +40.3409 [+32.9545, +47.1591] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 600 minus 250 | +3.7964 [+2.6840, +4.9630] | +3.9765 [+2.8716, +5.1535] | -10.7955 [-17.0455, -4.5455] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 600 minus process control | +0.7084 [-0.3107, +1.7842] | +0.7357 [-0.2854, +1.8207] | -19.3182 [-25.5682, -12.5000] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | Change relative to process control | +0.7461 [-0.2560, +1.8097] | +0.7964 [-0.2069, +1.8700] | -17.0455 [-23.2955, -10.7955] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 600 minus earlier policy | -138.6654 [-145.4651, -131.6779] | -138.7363 [-145.5130, -131.7663] | -56.8182 [-63.0682, -50.5682] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | Change relative to earlier policy | -78.6371 [-83.7021, -73.4159] | -78.3834 [-83.4517, -73.1510] | -11.9318 [-18.1818, -5.6818] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 600 minus 250 | +54.7429 [+41.2185, +68.2011] | +54.8652 [+41.3267, +68.3708] | +61.9048 [+49.2063, +73.0159] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 600 minus process control | +52.7584 [+39.7273, +65.6535] | +52.8143 [+39.7614, +65.7401] | +60.3175 [+49.2063, +71.4286] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | Change relative to process control | +52.9799 [+39.8980, +65.8989] | +52.9790 [+39.8981, +65.9351] | +60.3175 [+47.6190, +73.0159] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 600 minus earlier policy | -64.5726 [-72.3779, -56.9643] | -64.5727 [-72.3780, -56.9643] | -11.1111 [-19.0476, -4.7619] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | Change relative to earlier policy | -11.8803 [-19.6629, -4.1873] | -11.7151 [-19.4713, -4.0211] | +60.3175 [+47.6190, +73.0159] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 600 minus 250 | +4.9170 [+2.9654, +7.0147] | +5.0473 [+3.0936, +7.1631] | +4.7619 [-3.1746, +12.6984] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 600 minus process control | +3.1918 [+1.5270, +5.0420] | +3.2148 [+1.5306, +5.0829] | +4.7619 [-3.1746, +12.6984] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | Change relative to process control | +3.0083 [+1.3769, +4.8104] | +3.0642 [+1.4172, +4.8827] | +3.1746 [-4.7619, +11.1111] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 600 minus earlier policy | -114.1391 [-129.6755, -98.2832] | -114.1722 [-129.7283, -98.3076] | -66.6667 [-77.7778, -55.5556] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | Change relative to earlier policy | -61.8519 [-72.9614, -50.5625] | -61.6299 [-72.7093, -50.3624] | +3.1746 [-4.7619, +11.1111] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 600 minus 250 | +0.7301 [+0.4079, +1.0938] | +0.7303 [+0.4084, +1.0940] | +0.9967 [-0.9967, +2.9900] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 600 minus process control | +0.0766 [-0.1111, +0.2806] | +0.0766 [-0.1111, +0.2806] | +0.6645 [-0.9967, +2.3256] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | Change relative to process control | +0.0739 [-0.1140, +0.2750] | +0.0738 [-0.1142, +0.2749] | +1.3289 [-0.6645, +3.6545] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 600 minus earlier policy | +0.9497 [+0.5748, +1.3780] | +0.9498 [+0.5747, +1.3781] | +2.3256 [+0.6645, +4.3189] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +0.6534 [+0.3751, +0.9739] | +0.6537 [+0.3754, +0.9740] | -1.6611 [-4.3189, +0.9967] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 600 minus 250 | +0.6320 [+0.2137, +1.1342] | +0.6319 [+0.2136, +1.1343] | +1.3289 [-0.6645, +3.3223] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 600 minus process control | +0.0424 [-0.2661, +0.3854] | +0.0424 [-0.2661, +0.3854] | +0.6645 [-0.9967, +2.3256] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | Change relative to process control | -0.0339 [-0.3588, +0.3179] | -0.0340 [-0.3589, +0.3179] | +1.6611 [-0.6645, +4.3189] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 600 minus earlier policy | +0.9155 [+0.4634, +1.4628] | +0.9156 [+0.4634, +1.4626] | +2.3256 [+0.6645, +4.3189] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | Change relative to earlier policy | +0.5456 [+0.1757, +1.0072] | +0.5459 [+0.1761, +1.0073] | -1.3289 [-3.6545, +0.9967] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 600 minus 250 | +0.9117 [+0.4413, +1.4650] | +0.9119 [+0.4415, +1.4651] | +3.6232 [+0.7246, +7.2464] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 600 minus process control | +0.1951 [+0.0416, +0.3816] | +0.1951 [+0.0416, +0.3817] | +2.8986 [+0.7246, +5.7971] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | Change relative to process control | +0.2593 [+0.0916, +0.4620] | +0.2591 [+0.0911, +0.4615] | +4.3478 [+0.7246, +9.4203] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 600 minus earlier policy | +1.1038 [+0.4748, +1.8409] | +1.1038 [+0.4748, +1.8410] | +2.8986 [+0.7246, +5.7971] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +0.8847 [+0.4048, +1.4529] | +0.8851 [+0.4054, +1.4536] | -0.7246 [-5.0725, +3.6232] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 600 minus 250 | +1.0416 [+0.3211, +1.9425] | +1.0416 [+0.3212, +1.9425] | +5.0725 [+1.4493, +8.6957] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 600 minus process control | +0.2628 [-0.1966, +0.8150] | +0.2628 [-0.1966, +0.8150] | +2.8986 [+0.7246, +5.7971] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | Change relative to process control | +0.3533 [-0.1007, +0.9117] | +0.3532 [-0.1007, +0.9116] | +5.7971 [+1.4493, +10.8696] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 600 minus earlier policy | +1.1716 [+0.3247, +2.2357] | +1.1715 [+0.3248, +2.2358] | +2.8986 [+0.7246, +5.7971] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | Change relative to earlier policy | +0.9787 [+0.2492, +1.8818] | +0.9792 [+0.2495, +1.8819] | +0.7246 [-2.8986, +4.3478] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 600 minus 250 | +0.5970 [+0.0095, +1.4587] | +0.5970 [+0.0095, +1.4587] | +1.0989 [+0.0000, +3.2967] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 600 minus process control | +0.1453 [-0.1703, +0.5302] | +0.1453 [-0.1703, +0.5302] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | Change relative to process control | +0.1435 [-0.1938, +0.5448] | +0.1435 [-0.1938, +0.5448] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 600 minus earlier policy | +0.4862 [+0.0100, +1.1712] | +0.4862 [+0.0100, +1.1712] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +0.5083 [+0.0091, +1.2343] | +0.5083 [+0.0091, +1.2343] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 600 minus 250 | +0.0776 [-0.1924, +0.3434] | +0.0776 [-0.1924, +0.3434] | +0.0000 [-3.2967, +3.2967] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 600 minus process control | -0.3707 [-0.9632, +0.0550] | -0.3707 [-0.9632, +0.0550] | -1.0989 [-5.4945, +2.1978] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | Change relative to process control | -0.3958 [-1.0397, +0.0607] | -0.3958 [-1.0397, +0.0607] | -1.0989 [-5.4945, +2.1978] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 600 minus earlier policy | -0.0298 [-0.1871, +0.1169] | -0.0298 [-0.1871, +0.1169] | -1.0989 [-5.4945, +2.1978] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | Change relative to earlier policy | -0.0310 [-0.2247, +0.1421] | -0.0310 [-0.2247, +0.1421] | -1.0989 [-5.4945, +2.1978] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 600 minus 250 | +2.1435 [-0.0013, +6.3626] | +2.1435 [-0.0013, +6.3626] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 600 minus process control | +1.1518 [+0.0000, +3.3806] | +1.1518 [+0.0000, +3.3806] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | Change relative to process control | +1.2198 [+0.0001, +3.5444] | +1.2197 [+0.0000, +3.5443] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 600 minus earlier policy | +1.5314 [-0.0006, +4.5237] | +1.5314 [-0.0006, +4.5237] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | Change relative to earlier policy | +1.5829 [+0.0000, +4.6828] | +1.5830 [+0.0000, +4.6829] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 600 minus 250 | +1.0575 [-0.0001, +2.6923] | +1.0575 [-0.0001, +2.6923] | +7.6923 [+0.0000, +23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 600 minus process control | -0.0956 [-1.4423, +1.1553] | -0.0956 [-1.4423, +1.1553] | +7.6923 [+0.0000, +23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | Change relative to process control | -0.0556 [-1.4364, +1.2579] | -0.0555 [-1.4364, +1.2580] | +7.6923 [+0.0000, +23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 600 minus earlier policy | +0.2839 [-0.2886, +1.1409] | +0.2839 [-0.2886, +1.1409] | +7.6923 [+0.0000, +23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | Change relative to earlier policy | +0.3076 [-0.2289, +1.1500] | +0.3078 [-0.2289, +1.1504] | +7.6923 [+0.0000, +23.0769] |

### Absolute development losses at each checkpoint

| Development group | N | Policy | Step | Span NLL (nats) | Option NLL (nats) | Above cap (%) |
| --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 200 | 3.0033 [2.5535, 3.4911] | 2.7500 [2.2952, 3.2468] | 44.7514 [38.1215, 51.3812] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 250 | 3.2454 [2.7489, 3.7732] | 3.0399 [2.5418, 3.5761] | 46.9613 [40.3315, 53.5912] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 400 | 80.0571 [73.9262, 86.1554] | 80.0526 [73.9183, 86.1532] | 80.6630 [76.7956, 83.9779] |
| Derm7pt | 181 | CausalDDx hybrid 0.020 | 600 | 92.7974 [86.2586, 99.2060] | 92.7973 [86.2585, 99.2059] | 83.9779 [81.2155, 86.1878] |
| Derm7pt | 181 | CausalDDx-GRPO-only (ontology) | 200 | 3.0945 [2.6323, 3.5909] | 2.7955 [2.3273, 3.3035] | 46.9613 [40.3315, 53.5912] |
| Derm7pt | 181 | CausalDDx-GRPO-only (ontology) | 600 | 6.4724 [5.4597, 7.5242] | 6.3768 [5.3693, 7.4269] | 53.0387 [46.9613, 59.1160] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 200 | 3.0667 [2.5776, 3.5871] | 2.7457 [2.2572, 3.2763] | 44.1989 [37.5691, 50.8287] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 250 | 3.2407 [2.7212, 3.7940] | 2.9933 [2.4754, 3.5506] | 44.7514 [38.1215, 51.3812] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 400 | 11.3009 [9.8608, 12.7661] | 10.9083 [9.4456, 12.3977] | 63.5359 [58.0110, 69.0608] |
| Derm7pt | 181 | CausalDDx hybrid 0.040 | 600 | 7.4904 [6.0241, 9.0482] | 7.4213 [5.9472, 8.9839] | 34.2541 [28.1768, 40.3315] |
| Derm7pt | 181 | CausalDDx T025 hybrid 0.025 | 200 | 62.2436 [59.7836, 64.7321] | 62.2434 [59.7833, 64.7320] | 87.2928 [86.1878, 87.8453] |
| Derm7pt | 181 | CausalDDx T025 hybrid 0.025 | 600 | 143.8980 [136.8000, 150.7962] | 143.8980 [136.8000, 150.7962] | 87.8453 [87.8453, 87.8453] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 200 | 2.9552 [2.4970, 3.4509] | 2.6994 [2.2349, 3.2000] | 44.3182 [37.5000, 51.1364] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 250 | 3.1683 [2.6731, 3.6990] | 2.9585 [2.4597, 3.4850] | 45.4545 [38.6364, 52.2727] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 400 | 80.9792 [74.7671, 87.1230] | 80.9746 [74.7608, 87.1165] | 81.8182 [77.8409, 85.2273] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.020 | 600 | 94.0089 [87.3944, 100.5375] | 94.0087 [87.3941, 100.5375] | 85.2273 [82.3864, 87.5000] |
| Derm7pt two distinct files | 176 | CausalDDx-GRPO-only (ontology) | 200 | 3.0503 [2.5801, 3.5585] | 2.7485 [2.2665, 3.2664] | 46.0227 [39.2045, 52.8409] |
| Derm7pt two distinct files | 176 | CausalDDx-GRPO-only (ontology) | 600 | 6.2493 [5.2544, 7.2973] | 6.1510 [5.1616, 7.1904] | 51.7045 [45.4545, 57.9545] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 200 | 3.0126 [2.5234, 3.5448] | 2.6878 [2.1884, 3.2245] | 43.7500 [36.9318, 50.5682] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 250 | 3.1614 [2.6456, 3.7217] | 2.9102 [2.3879, 3.4712] | 43.1818 [36.3636, 50.0000] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 400 | 10.9847 [9.5417, 12.4325] | 10.5810 [9.1187, 12.0526] | 62.5000 [56.8182, 68.1818] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.040 | 600 | 6.9577 [5.5177, 8.4969] | 6.8867 [5.4474, 8.4211] | 32.3864 [26.1364, 38.6364] |
| Derm7pt two distinct files | 176 | CausalDDx T025 hybrid 0.025 | 200 | 63.0409 [60.4971, 65.5757] | 63.0407 [60.4970, 65.5755] | 88.6364 [87.5000, 89.2045] |
| Derm7pt two distinct files | 176 | CausalDDx T025 hybrid 0.025 | 600 | 145.6231 [138.4865, 152.6633] | 145.6231 [138.4865, 152.6633] | 89.2045 [89.2045, 89.2045] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 200 | 2.4757 [1.4933, 3.6035] | 2.3099 [1.3237, 3.4425] | 26.9841 [15.8730, 38.0952] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 250 | 2.1905 [1.2293, 3.2930] | 2.0681 [1.1150, 3.1707] | 26.9841 [15.8730, 38.0952] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 400 | 50.0372 [37.0458, 63.1878] | 50.0329 [37.0427, 63.1851] | 79.3651 [68.2540, 88.8889] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.020 | 600 | 56.9334 [42.7513, 71.0534] | 56.9333 [42.7513, 71.0534] | 88.8889 [80.9524, 95.2381] |
| Derm7pt malignant | 63 | CausalDDx-GRPO-only (ontology) | 200 | 2.6972 [1.6568, 3.8933] | 2.4747 [1.4316, 3.6723] | 26.9841 [15.8730, 38.0952] |
| Derm7pt malignant | 63 | CausalDDx-GRPO-only (ontology) | 600 | 4.1750 [2.2580, 6.3139] | 4.1190 [2.2042, 6.2498] | 28.5714 [17.4603, 39.6825] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 200 | 2.8807 [1.7759, 4.1223] | 2.6253 [1.5229, 3.8717] | 28.5714 [17.4603, 39.6825] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 250 | 2.4498 [1.3993, 3.6568] | 2.2866 [1.2375, 3.4887] | 28.5714 [17.4603, 39.6825] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 400 | 3.7681 [2.1117, 5.6918] | 3.5521 [1.9098, 5.4592] | 28.5714 [17.4603, 39.6825] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.040 | 600 | 7.3669 [4.6184, 10.3753] | 7.3338 [4.5950, 10.3441] | 33.3333 [22.2222, 44.4444] |
| Derm7pt malignant | 63 | CausalDDx T025 hybrid 0.025 | 200 | 55.1680 [48.6409, 61.7051] | 55.1675 [48.6408, 61.7051] | 98.4127 [95.2381, 100.0000] |
| Derm7pt malignant | 63 | CausalDDx T025 hybrid 0.025 | 600 | 121.5060 [103.8361, 138.6841] | 121.5060 [103.8361, 138.6841] | 100.0000 [100.0000, 100.0000] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 200 | 0.8502 [0.5385, 1.1962] | 0.8500 [0.5385, 1.1961] | 9.9668 [6.6445, 13.6213] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 250 | 0.9409 [0.5956, 1.3187] | 0.9406 [0.5952, 1.3186] | 9.6346 [6.3123, 12.9568] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 400 | 1.6271 [1.0094, 2.3203] | 1.6271 [1.0094, 2.3203] | 10.6312 [7.3090, 14.2857] |
| SkinCon | 301 | CausalDDx hybrid 0.020 | 600 | 1.6710 [1.0315, 2.3890] | 1.6710 [1.0315, 2.3890] | 10.6312 [7.3090, 14.2857] |
| SkinCon | 301 | CausalDDx-GRPO-only (ontology) | 200 | 0.8475 [0.5400, 1.1884] | 0.8472 [0.5395, 1.1879] | 10.6312 [7.3090, 14.2857] |
| SkinCon | 301 | CausalDDx-GRPO-only (ontology) | 600 | 1.5944 [1.0159, 2.2225] | 1.5944 [1.0158, 2.2224] | 9.9668 [6.6445, 13.2890] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 200 | 0.9238 [0.5866, 1.2925] | 0.9236 [0.5864, 1.2924] | 9.6346 [6.3123, 12.9568] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 250 | 1.0048 [0.6367, 1.4032] | 1.0049 [0.6366, 1.4031] | 9.3023 [5.9801, 12.6246] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 400 | 2.2317 [1.3429, 3.2181] | 2.2315 [1.3427, 3.2181] | 10.2990 [6.9767, 13.6213] |
| SkinCon | 301 | CausalDDx hybrid 0.040 | 600 | 1.6368 [0.9276, 2.4476] | 1.6368 [0.9276, 2.4476] | 10.6312 [7.3090, 14.2857] |
| SkinCon | 301 | CausalDDx T025 hybrid 0.025 | 200 | 0.5539 [0.3263, 0.8158] | 0.5539 [0.3263, 0.8158] | 5.9801 [3.3223, 8.6379] |
| SkinCon | 301 | CausalDDx T025 hybrid 0.025 | 600 | 0.7213 [0.4007, 1.1085] | 0.7212 [0.4007, 1.1085] | 8.3056 [5.3156, 11.6279] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 200 | 0.5776 [0.2501, 0.9615] | 0.5772 [0.2500, 0.9614] | 7.9710 [3.6232, 12.3188] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 250 | 0.6457 [0.2713, 1.0872] | 0.6455 [0.2710, 1.0872] | 7.2464 [3.6232, 11.5942] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 400 | 1.3458 [0.6006, 2.2241] | 1.3458 [0.6006, 2.2241] | 10.1449 [5.0725, 15.2174] |
| SkinCon present | 138 | CausalDDx hybrid 0.020 | 600 | 1.5575 [0.7221, 2.5269] | 1.5574 [0.7221, 2.5269] | 10.8696 [5.7971, 15.9420] |
| SkinCon present | 138 | CausalDDx-GRPO-only (ontology) | 200 | 0.6419 [0.2915, 1.0504] | 0.6412 [0.2908, 1.0498] | 9.4203 [5.0725, 14.4928] |
| SkinCon present | 138 | CausalDDx-GRPO-only (ontology) | 600 | 1.3624 [0.5696, 2.2875] | 1.3623 [0.5696, 2.2875] | 7.9710 [3.6232, 12.3188] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 200 | 0.5514 [0.2250, 0.9452] | 0.5508 [0.2246, 0.9446] | 6.5217 [2.8986, 10.8696] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 250 | 0.5836 [0.2240, 1.0193] | 0.5835 [0.2237, 1.0191] | 5.7971 [2.1739, 10.1449] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 400 | 1.4462 [0.5036, 2.6317] | 1.4462 [0.5035, 2.6317] | 8.6957 [4.3478, 13.7681] |
| SkinCon present | 138 | CausalDDx hybrid 0.040 | 600 | 1.6252 [0.6000, 2.9206] | 1.6251 [0.5999, 2.9205] | 10.8696 [5.7971, 15.9420] |
| SkinCon present | 138 | CausalDDx T025 hybrid 0.025 | 200 | 0.3585 [0.1850, 0.5618] | 0.3584 [0.1850, 0.5617] | 4.3478 [1.4493, 7.9710] |
| SkinCon present | 138 | CausalDDx T025 hybrid 0.025 | 600 | 0.4536 [0.2416, 0.6992] | 0.4536 [0.2415, 0.6991] | 7.9710 [3.6232, 12.3188] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 200 | 0.3323 [0.0008, 0.9322] | 0.3323 [0.0008, 0.9322] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 250 | 0.3863 [0.0005, 1.0885] | 0.3863 [0.0005, 1.0885] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 400 | 0.7331 [0.0076, 1.9713] | 0.7331 [0.0076, 1.9713] | 3.2967 [0.0000, 7.6923] |
| IU-Xray | 91 | CausalDDx hybrid 0.020 | 600 | 0.9832 [0.0107, 2.4336] | 0.9832 [0.0107, 2.4336] | 3.2967 [0.0000, 7.6923] |
| IU-Xray | 91 | CausalDDx-GRPO-only (ontology) | 200 | 0.3305 [0.0010, 0.9272] | 0.3305 [0.0009, 0.9272] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx-GRPO-only (ontology) | 600 | 0.8379 [0.0000, 1.9698] | 0.8379 [0.0000, 1.9698] | 3.2967 [0.0000, 7.6923] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 200 | 0.3557 [0.0004, 0.9866] | 0.3556 [0.0004, 0.9866] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 250 | 0.3897 [0.0001, 1.0715] | 0.3897 [0.0001, 1.0715] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 400 | 0.5372 [0.0043, 1.3237] | 0.5372 [0.0043, 1.3237] | 3.2967 [0.0000, 7.6923] |
| IU-Xray | 91 | CausalDDx hybrid 0.040 | 600 | 0.4673 [0.0007, 1.2893] | 0.4673 [0.0007, 1.2893] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx T025 hybrid 0.025 | 200 | 0.3544 [0.0010, 0.9572] | 0.3544 [0.0010, 0.9572] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx T025 hybrid 0.025 | 600 | 0.4971 [0.0007, 1.3484] | 0.4971 [0.0007, 1.3484] | 3.2967 [0.0000, 7.6923] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 200 | 1.9171 [0.0000, 5.7362] | 1.9170 [0.0000, 5.7362] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 250 | 2.2391 [0.0000, 6.7077] | 2.2391 [0.0000, 6.7077] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 400 | 4.2072 [0.0000, 12.5682] | 4.2072 [0.0000, 12.5682] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.020 | 600 | 4.3826 [0.0000, 13.0729] | 4.3826 [0.0000, 13.0729] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx-GRPO-only (ontology) | 200 | 1.9850 [0.0001, 5.9000] | 1.9849 [0.0000, 5.8999] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx-GRPO-only (ontology) | 600 | 3.2308 [0.0000, 9.6923] | 3.2308 [0.0000, 9.6923] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 200 | 1.9450 [0.0001, 5.8317] | 1.9448 [0.0000, 5.8315] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 250 | 2.0776 [0.0000, 6.2321] | 2.0776 [0.0000, 6.2321] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 400 | 2.4913 [0.0000, 7.4441] | 2.4913 [0.0000, 7.4441] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.040 | 600 | 3.1352 [0.0000, 9.0203] | 3.1352 [0.0000, 9.0203] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx T025 hybrid 0.025 | 200 | 1.9686 [0.0000, 5.8941] | 1.9686 [0.0000, 5.8941] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx T025 hybrid 0.025 | 600 | 2.8513 [0.0000, 8.5480] | 2.8512 [0.0000, 8.5480] | 7.6923 [0.0000, 23.0769] |

### Signed development paths

The 20,268 option scores were sealed before the reference join. The replay reproduced the complete result. An independent implementation verified 462 estimates and their available bounds with maximum absolute difference 1.4211e-13. Seal 227704151d834c11ec0be80a5de1b3a0c8182139b6d5f1f2aa101426579b25d4. Result f3264c4fb31638def1ab59e49c95ce11dc87605c6d61179fb587b0aff25cae36. Audit 9a2618d8593e0306df06f2cecc7fe08aa3a8d0a7c42ae49326f03341f20d1f99.

| Policy | Step | Adapter SHA-256 | Option score SHA-256 |
| --- | --- | --- | --- |
| CausalDDx hybrid 0.020 | 200 | 76a66827d9e9c5356103bd36be1c04cbbcb0d38b7ea54fbdb48226f9fa34410f | 2d274b28019653347d37baf3b28229fee38916e1c5bc11a4c66343b58119e4b8 |
| CausalDDx hybrid 0.020 | 250 | 7ad4bafb1437f64d2c7be9ebe3d71b212731882b3731c430ed043a3aaa9d0d97 | 5d0092c754981d46508ebd656393f1c549cb0ac98aae81522e95164fa5664787 |
| CausalDDx hybrid 0.020 | 400 | f8bab7a979cdc1596aa269c142b7a6ab022e5d975d1b8eb17460755775d55412 | f54e9ebd81e5cbd7b1cda62ede616d28c033683336532791e408c0307c11ac7d |
| CausalDDx hybrid 0.020 | 600 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 | abac1ebc34d4f84c13ba41af914b15c014ca27f3567673f72e594b49415cd2a8 |
| CausalDDx-GRPO-only (ontology) | 200 | 067ea383a448bf209ec0a63ab36d571a002641d1a699304552dec4e994012939 | ab2a82c09fd649ee64e6e63f66eea5bfeba760cef3b93ead50d1ba45b2d315ff |
| CausalDDx-GRPO-only (ontology) | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 179d2a011e466ea8a151112d6dd044a5c66f375f45db79898483cf38c52bec87 |
| CausalDDx hybrid 0.040 | 200 | 7d574775395d7fd2f541b81163c1e490ced9b635cc0bde33b0d3f5742ae4a515 | 509d51393dbef8501a1f7047302b41f02174a195f0476b52c1499eb34d800a9f |
| CausalDDx hybrid 0.040 | 250 | df288265b1b0a165395519ff47ed5be2616023623b192eff69e06d5a2ad3cf39 | 53d42136d6e9ddc7235376bffc25e4a26fbe136bc5d052e67122c2349f9eae05 |
| CausalDDx hybrid 0.040 | 400 | 96859bb7f360688acd32f5c0fd8a28541fbf44126d6b92bcd1d68c136270a306 | 4f4068c5693c8ba9c1992306bbecb915baf55eccf8c93e899cd4d956c8a0d15c |
| CausalDDx hybrid 0.040 | 600 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 | 457051609b6d33c27116e5b6e1575bfb2ec840b86b4eb52469de8b72c85c438c |
| CausalDDx T025 hybrid 0.025 | 200 | 8d4b9542130232387f2d5557191c3a63136d415de7d23ba45f70f4388ae4f825 | 2ad5c3277335434a63039fc853536d5c3daee3ac56f54cc48f6066e63be4bf21 |
| CausalDDx T025 hybrid 0.025 | 600 | 07220c1c790b2bad53354ae493d4026aec05a709c5d01e758fbd8595a7f4bd5c | 9dcb665d1066e6504391214e72b8b26d1fdf12ed802d63001e630e30fbaa2ce3 |

| Guard | SHA-256 |
| --- | --- |
| devloss_mg4_audit | 919f6240bf6e32e1a0b387438b757e3b554d38d2d946893ae3dfc2b3080e2797 |
| devloss_mg4_audit_verify | 87fb35906b87694dfa47ed2cb2da3c91bf5cbc21bd121205f89bb5011c0b6413 |
| devloss_mg4_results | af884ced1859556684561013b621638c21b62c11ebc58da4e2719cbe1e756d08 |
| devloss_mg4_results_verify | 455769ee6677ea0eff5e697a7842bd4c47aba6598cc9a77d60c205b6a77b995f |
| devloss_mg4_seal | 073f7b6e9bdde794ecd5ce112c012743c56754aec8eff81baca758cf39da0b45 |
| devloss_mg4_seal_verify | 57ffe764599980ca86b62e772262bb3ed5d52c13f710aa09f709c259479fe29a |
| devloss_worker_mg4_anchor_hybrid_g020_200 | 1c44df77344c20e0d37281ab8f50ee8d8bc0a1aa38fe995bf5ae679356a77d60 |
| devloss_worker_mg4_anchor_hybrid_g020_250 | 8465be9de7b81cc64047391d4de2b70b5c7f3fc29f8b5affa606aa891a6477e1 |
| devloss_worker_mg4_anchor_hybrid_g020_400 | 741f266c03d6429bdcfcdc6830cf9b29b0ec5e5158eb3adb7afd7e4ad4f5b538 |
| devloss_worker_mg4_anchor_hybrid_g020_600 | 73a53a6193ef9b4fd41d1d999c4b4b632d66e3567d7ddf95812b77f74d2cd1bc |
| devloss_worker_mg4_anchor_hybrid_g040_200 | 2fae8c83a0a0d2bece6cc288b25dd94d356800993052fa9919d1d730e4a5ed22 |
| devloss_worker_mg4_anchor_hybrid_g040_250 | 4f0cdc4efdd519d998cad3a92d1e3deda24a65f11c15851712992351008d0263 |
| devloss_worker_mg4_anchor_hybrid_g040_400 | 2e6b2988b84fa63773e454e1a2234102ad074046d834333424d9798572363fdb |
| devloss_worker_mg4_anchor_hybrid_g040_600 | 117832aa39a1d79c25903cb9888a2f378e58cf59bde697e02499b55813b7bafd |
| devloss_worker_mg4_sonly_ont_v2_200 | 0c44b5845fc06c59cfc22b98e78288595a2ba40d6257a5de2cc4f5a7dd67cb6e |
| devloss_worker_mg4_sonly_ont_v2_600 | 11703259729b2f9f615e3b86225f1e80ee9024a6c1ac6844b79f6c43d0646708 |
| devloss_worker_mg4_v2_hybrid_g025_200 | 3adcb1f1fbe957c12e0e7638aaf9fdb4c402e710a68c42b1347a419f39b6b318 |
| devloss_worker_mg4_v2_hybrid_g025_600 | 670069fef9cdbfeb62f7c6e42b0dc3054a54052eaefdad6232547e2cda8549ca |

## Replay training diagnosis contexts for mg4_anchor_hybrid_g040 · 2026-12-24T15:01:40Z

For mg4_anchor_hybrid_g040, 71 assigned training diagnosis pairs came from 9 prompt occurrences. The sampled differential contained the literal target on 71 pairs. Mean answer NLL changed by -11.7641 nats over 71 pairs for the sampled path relative to the observation prefix, and by +29.1961 nats over 71 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection.

The fixed queues covered 96 Derm7pt training diagnosis draws from 12 prompt occurrences and 12 distinct training IDs. The answer was correct for 71 draws. Only correct draws assigned a cited and placebo pair during training enter the comparison. No edits were made to the images during this replay. The main scores use all five answer options in a single batch per context and the saved adapter preceding updates 251, 252 and 401. Sampling used the preceding generation snapshot. Only answer tokens contribute to each loss, excluding the closing tag. Raw NLL is in nats. Lower values correspond to greater likelihood. The option NLL renormalizes over the five answers. The top columns require a unique maximum over those five options. No clinical predictions were changed.

0 of the paired draws failed the trace format check. The sampled answer suffix matched exactly in 71 cases. Of the paired draws, 71 had a nonempty differential between the last observation and the answer. Literal mentions appeared in the observation prefix on 0 draws. Re-encoding the intervening text exactly recovered the sampled tokens in 71 cases. The replacement uses “the condition” for each whole-word, case-insensitive occurrence of the target inside the first intervening differential. A total of 71 draws had a replacement, and 0 retained a literal match elsewhere in the intervening text. The neutral string is “Consider the differential diagnosis.” A missing or misaligned context is omitted only from measurements requiring that context. Every contrast uses its own intersection.

| Context | Pairs | Groups | Mean NLL | Median | Prompt-weighted mean | Option NLL | Above 2 | Zero | Target top | Other top | Ties |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 71 | 9 | 3.0666 | 1.3927 | 3.0897 | 2.4925 | 31 | 0 | 24 | 23 | 8 |
| Through last observation | 71 | 9 | 11.7642 | 13.5000 | 11.6908 | 11.7633 | 60 | 0 | 8 | 52 | 0 |
| Empty differential | 71 | 9 | 12.2753 | 13.5001 | 12.1995 | 12.2749 | 63 | 0 | 8 | 52 | 0 |
| Neutral differential | 71 | 9 | 14.6518 | 15.0001 | 14.5988 | 14.6518 | 63 | 0 | 8 | 52 | 0 |
| Exact sampled path | 71 | 9 | 0.0001 | 0.0000 | 0.0001 | 0.0000 | 0 | 34 | 71 | 0 | 0 |
| Re-encoded intervening text | 71 | 9 | 0.0001 | 0.0000 | 0.0001 | 0.0000 | 0 | 34 | 71 | 0 | 0 |
| Literal target replaced | 71 | 9 | 29.1962 | 32.7500 | 29.2515 | 16.4710 | 71 | 0 | 8 | 48 | 0 |

The difference is the first context minus the second. “First only” and “second only” count pairs above 2 nats under just that context. The final column counts changes in the set of top-ranked options, including ties. The all-contexts slice requires all seven paths. Prompt weighting first averages over the available draws within each prompt occurrence.

| Contrast | Slice | Pairs | Groups | Mean | Median | Prompt mean | Option mean | Solo mean | Lower | Higher | First only | Second only | Top changed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Through last observation minus Direct answer | All available | 71 | 9 | +8.6976 | +10.1076 | +8.6011 | +9.2708 | +8.4705 | 7 | 64 | 29 | 0 | 35 |
| Through last observation minus Direct answer | All contexts | 71 | 9 | +8.6976 | +10.1076 | +8.6011 | +9.2708 | +8.4705 | 7 | 64 | 29 | 0 | 35 |
| Through last observation minus Direct answer | Excluding other | 71 | 9 | +8.6976 | +10.1076 | +8.6011 | +9.2708 | +8.4705 | 7 | 64 | 29 | 0 | 35 |
| Through last observation minus Direct answer | Named with replacement | 71 | 9 | +8.6976 | +10.1076 | +8.6011 | +9.2708 | +8.4705 | 7 | 64 | 29 | 0 | 35 |
| Empty differential minus Through last observation | All available | 71 | 9 | +0.5112 | +0.0000 | +0.5087 | +0.5115 | +0.6337 | 35 | 36 | 3 | 0 | 0 |
| Empty differential minus Through last observation | All contexts | 71 | 9 | +0.5112 | +0.0000 | +0.5087 | +0.5115 | +0.6337 | 35 | 36 | 3 | 0 | 0 |
| Empty differential minus Through last observation | Excluding other | 71 | 9 | +0.5112 | +0.0000 | +0.5087 | +0.5115 | +0.6337 | 35 | 36 | 3 | 0 | 0 |
| Empty differential minus Through last observation | Named with replacement | 71 | 9 | +0.5112 | +0.0000 | +0.5087 | +0.5115 | +0.6337 | 35 | 36 | 3 | 0 | 0 |
| Neutral differential minus Through last observation | All available | 71 | 9 | +2.8876 | +3.7500 | +2.9080 | +2.8884 | +2.9350 | 21 | 50 | 3 | 0 | 0 |
| Neutral differential minus Through last observation | All contexts | 71 | 9 | +2.8876 | +3.7500 | +2.9080 | +2.8884 | +2.9350 | 21 | 50 | 3 | 0 | 0 |
| Neutral differential minus Through last observation | Excluding other | 71 | 9 | +2.8876 | +3.7500 | +2.9080 | +2.8884 | +2.9350 | 21 | 50 | 3 | 0 | 0 |
| Neutral differential minus Through last observation | Named with replacement | 71 | 9 | +2.8876 | +3.7500 | +2.9080 | +2.8884 | +2.9350 | 21 | 50 | 3 | 0 | 0 |
| Exact sampled path minus Through last observation | All available | 71 | 9 | -11.7641 | -13.4996 | -11.6906 | -11.7633 | -11.6016 | 71 | 0 | 0 | 60 | 63 |
| Exact sampled path minus Through last observation | All contexts | 71 | 9 | -11.7641 | -13.4996 | -11.6906 | -11.7633 | -11.6016 | 71 | 0 | 0 | 60 | 63 |
| Exact sampled path minus Through last observation | Excluding other | 71 | 9 | -11.7641 | -13.4996 | -11.6906 | -11.7633 | -11.6016 | 71 | 0 | 0 | 60 | 63 |
| Exact sampled path minus Through last observation | Named with replacement | 71 | 9 | -11.7641 | -13.4996 | -11.6906 | -11.7633 | -11.6016 | 71 | 0 | 0 | 60 | 63 |
| Re-encoded intervening text minus Exact sampled path | All available | 71 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All contexts | 71 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Excluding other | 71 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Named with replacement | 71 | 9 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Literal target replaced minus Re-encoded intervening text | All available | 71 | 9 | +29.1961 | +32.7500 | +29.2514 | +16.4710 | +29.1793 | 0 | 71 | 71 | 0 | 63 |
| Literal target replaced minus Re-encoded intervening text | All contexts | 71 | 9 | +29.1961 | +32.7500 | +29.2514 | +16.4710 | +29.1793 | 0 | 71 | 71 | 0 | 63 |
| Literal target replaced minus Re-encoded intervening text | Excluding other | 71 | 9 | +29.1961 | +32.7500 | +29.2514 | +16.4710 | +29.1793 | 0 | 71 | 71 | 0 | 63 |
| Literal target replaced minus Re-encoded intervening text | Named with replacement | 71 | 9 | +29.1961 | +32.7500 | +29.2514 | +16.4710 | +29.1793 | 0 | 71 | 71 | 0 | 63 |
| Literal target replaced minus Through last observation | All available | 71 | 9 | +17.4320 | +16.5000 | +17.5608 | +4.7077 | +17.5777 | 0 | 71 | 11 | 0 | 27 |
| Literal target replaced minus Through last observation | All contexts | 71 | 9 | +17.4320 | +16.5000 | +17.5608 | +4.7077 | +17.5777 | 0 | 71 | 11 | 0 | 27 |
| Literal target replaced minus Through last observation | Excluding other | 71 | 9 | +17.4320 | +16.5000 | +17.5608 | +4.7077 | +17.5777 | 0 | 71 | 11 | 0 | 27 |
| Literal target replaced minus Through last observation | Named with replacement | 71 | 9 | +17.4320 | +16.5000 | +17.5608 | +4.7077 | +17.5777 | 0 | 71 | 11 | 0 | 27 |

| Slice | Pairs | Groups | Mentions | Logged above 2 | Direct | Observation | Empty | Neutral | Sampled | Re-encoded | Replaced |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Update 251 | 31 | 4 | 31 | 31 | 2.7737 | 14.2291 | 15.8611 | 16.4227 | 0.0000 | 0.0000 | 31.2661 |
| Update 252 | 16 | 2 | 16 | 5 | 0.5930 | 1.4314 | 1.5608 | 3.9693 | 0.0000 | 0.0000 | 18.8471 |
| Update 401 | 24 | 3 | 24 | 24 | 5.0939 | 15.4689 | 14.7868 | 19.4860 | 0.0004 | 0.0004 | 33.4219 |
| Target in differential | 71 | 9 | 71 | 60 | 3.0666 | 11.7642 | 12.2753 | 14.6518 | 0.0001 | 0.0001 | 29.1962 |
| Differential without literal target | 0 | 0 | 0 | 0 | — | — | — | — | — | — | — |
| melanoma | 8 | 1 | 8 | 0 | 0.0489 | 0.0439 | 0.0096 | 0.0005 | 0.0000 | 0.0000 | 32.1250 |
| nevus | 48 | 6 | 48 | 48 | 3.6484 | 15.9793 | 16.6436 | 18.7691 | 0.0002 | 0.0002 | 32.0651 |
| basal cell carcinoma | 8 | 1 | 8 | 5 | 1.1372 | 2.8189 | 3.1121 | 7.9381 | 0.0000 | 0.0000 | 5.5693 |
| seborrheic keratosis | 7 | 1 | 7 | 7 | 4.7306 | 6.4784 | 6.8121 | 10.8361 | 0.0000 | 0.0000 | 33.1786 |
| other | 0 | 0 | 0 | 0 | — | — | — | — | — | — | — |

| Context | Pairs | Five options | Single target | Mean absolute gap | Maximum absolute gap | Crossings of 2 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 71 | 3.0666 | 3.1312 | 0.1613 | 0.7495 | 0 |
| Through last observation | 71 | 11.7642 | 11.6017 | 0.2572 | 1.1250 | 0 |
| Empty differential | 71 | 12.2753 | 12.2354 | 0.2843 | 1.0000 | 0 |
| Neutral differential | 71 | 14.6518 | 14.5368 | 0.3809 | 1.4918 | 0 |
| Exact sampled path | 71 | 0.0001 | 0.0001 | 0.0000 | 0.0001 | 0 |
| Re-encoded intervening text | 71 | 0.0001 | 0.0001 | 0.0000 | 0.0001 | 0 |
| Literal target replaced | 71 | 29.1962 | 29.1794 | 0.6046 | 3.0000 | 0 |

The registered training prefix for this arm is through last observation. Its five-option replay differed from the recorded three-view intact score by 0.2778 nats in mean absolute error and 1.0000 at maximum, with 0 changes in whether NLL exceeded 2. The single-target replay separately checks batch-shape sensitivity. The replay uses the same LoRA tensors and cached unedited image features, with different batch composition. Its numbers cannot replace the logged training derivatives.

The explicit target string can expose the answer. Replacing it can change sentence length, grammar and semantics. Literal matching misses synonyms, and “other” is ambiguous. A single prompt can supply multiple correlated draws. Consequently these diagnostics alone establish neither a grounding benefit nor a clinical effect. The independent reduction checked 2517 fields with a maximum absolute discrepancy of 7.105e-15.

| File or job | SHA-256 |
| --- | --- |
| Plan | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Input summary | 6a6abd6eb8c04459704bb84b23774c10a9c8b0a1d90d1d38787fb28ff2124cd4 |
| Aggregate | 6d6624f6a7e7293f4959662ce4de9d32fd01cdcb4272c7ea6042652f83e21a23 |
| Independent audit | e5b542983f111ab11e10985fd56a387569a6127a443b3c3b90792b030ca1fa80 |
| mg4_anchor_hybrid_g040_250_joint | dc2d5585c85883a1fb209a1e03a85caad9b4259c712ec7d941bf479e4de4d2de |
| mg4_anchor_hybrid_g040_250_single | 4cea1bc9cc1ad4a66617439247c4b87d4497955109697be85e86e7b96ecdd6c7 |
| mg4_anchor_hybrid_g040_251_joint | ad70054977ad05080387d40a75217b9be9a19c82721055f5f502f23edaff90ee |
| mg4_anchor_hybrid_g040_251_single | e012d2a3cdaedbb1bc0af05cb68c7195e408baae15bc47ec037102039a935f66 |
| mg4_anchor_hybrid_g040_400_joint | 7137b56df181705fab58775823b88c917c30b48392830144730dc98c7de5b0f4 |
| mg4_anchor_hybrid_g040_400_single | c7b069f8f202c7205b31ceaa36fa4f29da33be0010beb0648d229af3e9a41f43 |
| dx_context_mg4_anchor_hybrid_g040_600 | 8b96a3a24f28317444d46d437102f46498ba2fcff60c546564786c82381cee4a |
| dx_context_mg4_anchor_hybrid_g040_600_verify | 72c2e7a8fedcc96a70d93531e9ef1d21b2783e63327008efda3769d0f4d97cb5 |
| dx_independent_mg4_anchor_hybrid_g040 | df5cebda7280aa96f4c7a69387eaa1de566d5aa6ebb69b96a6745ae00841991f |
| dx_summary_mg4_anchor_hybrid_g040 | 5badb1ffe0cb38a1fdd36158afcc0c46485168019963e8fa648b90d37d8f85db |
| dx_summary_mg4_anchor_hybrid_g040_verify | 32c01cbf796a8c3ec89858309f49db7ad447032e0fca6d33fbb131397b3a4b19 |
| dx_worker_mg4_anchor_hybrid_g040_250_joint | 5691e2d0e2e467b8d090cf4039cee8fc19c244cea3c7a05b55ac55c03cf0a616 |
| dx_worker_mg4_anchor_hybrid_g040_250_single | 08856c2c25c0f97cdc034476e8c0cbc75fae738c2c75c22b762a83c4da7a83ac |
| dx_worker_mg4_anchor_hybrid_g040_251_joint | 5ec69a088c8cf83a56554789fbec3a827f9755c1c561bc3dd150204ef042a7c8 |
| dx_worker_mg4_anchor_hybrid_g040_251_single | c0ae95b7c15c2fe611c3278001d1ff17093b7b6687e3f09734aed1fc8a880d62 |
| dx_worker_mg4_anchor_hybrid_g040_400_joint | 170f30887d5df2cd83d665cb420d95149f3e547583b27143a258b932b7e38b3e |
| dx_worker_mg4_anchor_hybrid_g040_400_single | af5291a13ad008218bc792cf9cac74cbe855e91ba2a081845574741653c5382f |

## Verify first answers for mg4_anchor_hybrid_g040 · 2026-12-24T15:03:24Z

MedGemma-4B with CausalDDx-Anchor-hybrid-040-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 1,086 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 171 | 31.90 | 31.50 | 30.09 | 28.71 | — | — |
| Derm7pt | structured | 395 | 0 | 68.10 | 50.77 | 47.13 | 51.49 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 68.10 | 50.77 | 47.13 | 51.49 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.42 | — | 44.61 | — | 92.45 | 50.13 |
| Derm7pt checklist | structured | 2765 | 0 | 79.89 | — | 44.57 | — | 92.26 | 52.15 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 79.89 | — | 44.57 | — | 92.26 | 52.15 |
| SkinCon | raw | 31008 | 3 | 92.90 | — | 27.49 | — | 93.67 | 59.82 |
| SkinCon | structured | 31008 | 0 | 90.06 | — | 25.21 | — | 90.60 | 51.67 |
| SkinCon | structured-closed-retry | 31008 | 0 | 90.06 | — | 25.21 | — | 90.60 | 51.67 |
| IU-Xray | raw | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.53 | — | 54.35 | — | 99.46 | 83.87 |
| MedThinkVQA | raw | 720 | 91 | 37.08 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 44.58 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 44.58 | — | — | — | — | — |
| DDI | raw | 656 | 187 | 57.01 | 43.29 | 50.02 | 14.62 | — | — |
| DDI V–VI | raw | 207 | 85 | 48.79 | 35.40 | 44.05 | 10.42 | — | — |
| DDI | structured | 656 | 0 | 68.29 | 63.98 | 62.38 | 54.97 | — | — |
| DDI V–VI | structured | 207 | 0 | 67.63 | 56.39 | 56.13 | 35.42 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 68.29 | 63.98 | 62.38 | 54.97 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 67.63 | 56.39 | 56.13 | 35.42 | — | — |
| Fitzpatrick17k | raw | 3000 | 634 | 50.47 | 50.47 | 52.01 | 23.33 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.00 | 76.00 | 75.70 | 64.93 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.00 | 76.00 | 75.70 | 64.93 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Prediction set a9f20a8cf4b39c245f7a6996bf4c0262a01be90a00923339c050fb03e87e237e. Clinical replay 90ee454b80fe8db7342af4586115a23960fdcc29250e3f36fe7d2ff2df0c3fbe.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | aacc552495544e88c4ac95144e0cd1fc813c7107676ac0baefc69e30ee233eb1 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | aea79853d371332377546a64397226d27e1c470f7957e4630292daed3664879f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c6fd875d33691fd4fd0aec1d898b00f4f04a730cd516ff3c1679047279cc1256 | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | b2663e7ba2790201ff015440481d803a70e025e5ff323e22cb53e10671f26bc3 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 3798847a8228ed9db0b90e94c4c8f69d3a78c2ce129a9b340073bedd016ab9d8 | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | d8a236ca331651f248a54b6f4f5835f7ad4b5a80459ceebf6d8647a5092ec4d4 | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 26ca2caf9ade0c53a9b52d1d28368f5419689a27390f087c7986c4c77155a92b | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_anchor_direct_g045 · 2026-12-24T15:03:54Z

The 70-hour guard registered q9_anchor_direct_g045 at 2026-12-24T15:03:52.411177+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.045 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Check counterfactual training edits at two diagnosis mentions on mg4 · 2026-12-24T15:04:20Z

This exploratory check reuses the original training image tokens, signed assignments and frozen editor. All three image conditions within a row share exactly the same language input. The first occurrence and the final answer preserve their sampled text. The two constructed alternatives restrict the context to the answer tag or the sampled observations and the answer tag. The label is the emitted correct diagnosis. No model update or policy selection used these results.

Each contrast subtracts the cited score from the placebo score. A positive probability difference means that the label was more probable under the unmentioned control edit. These are full label sequence probabilities, without five-way normalization. We average paired draws within an occurrence before giving equal weight to occurrences. Log contrasts and negative log likelihoods use nats. Both caps exceeded means intact NLL above 2 and uncapped contrast loss above 1. The reordered pass swaps the edited inputs, restores their identities and sums token scores in double precision. Its first-token column uses only the first label token.

The eligible population is small and conditional on correct sampled responses. A difference across contexts may reflect the prefix, tokenization or order of presentation. The first literal name need not represent the timing of a clinical decision. These figures are descriptive training diagnostics and are separate from the locked reciprocal crossover on clinical data.

### mg4_anchor_hybrid_g020

Of 70 assigned correct training responses, 70 from 10 prompt occurrences had all four contexts aligned. Exclusions were none. Identical label token IDs at the two sampled locations were available for 0 draws.

| Label location | NLL | NLL per token | Intact above 2 (%) | Both caps exceeded (%) | Log contrast | Probability difference (pp) | Reordered difference (pp) | First-token difference (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 42.351 | 21.052 | 60 | 37.5 | 1.5911 | 2.9689 | 2.9689 | 2.9696 |
| Observation to answer (training context) | 67.867 | 33.629 | 78.75 | 45.952 | 0.13122 | 0.80662 | 0.80662 | 0.80662 |
| First name in differential | 0.34929 | 0.28816 | 10 | 0 | 0.0014445 | 1.3117 | 1.3117 | 1.3118 |
| Answer after differential | 2.5272e-06 | 1.2351e-06 | 0 | 0 | -6.7204e-07 | -6.7203e-05 | -6.7203e-05 | -6.7203e-05 |

| Training subset | Draws | Occurrences | Direct (pp) | Observation (pp) | First mention (pp) | Final answer (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| All | 70 | 10 | 2.9689 | 0.80662 | 1.3117 | -6.7203e-05 |
| Excluding other | 69 | 9 | 3.1663 | 0.89552 | 1.4701 | -7.467e-05 |
| Cited present | 8 | 1 | 13.847 | 7.5759 | 4.1097 | 0 |
| Cited absent | 62 | 9 | 1.7602 | 0.054476 | 1.0008 | -7.467e-05 |
| Identical label token IDs | 0 | 0 | — | — | — | — |

The largest log probability difference after swapping the two edited views and independently accumulating the token scores was 4.7684e-07 nats. The largest absolute difference from an original training log probability in the corresponding context was 1.25 nats. The one-pair replay and the original microbatches can differ numerically. The independent SQL reduction checked 160 estimates with maximum absolute error 0.

Verified summary 32de6e78836db40b1eeae89da2c84c3a6a81cfd19a5a0c4699d6a2ba2236b2fa.

### mg4_anchor_hybrid_g040

Of 71 assigned correct training responses, 71 from 9 prompt occurrences had all four contexts aligned. Exclusions were none. Identical label token IDs at the two sampled locations were available for 0 draws.

| Label location | NLL | NLL per token | Intact above 2 (%) | Both caps exceeded (%) | Log contrast | Probability difference (pp) | Reordered difference (pp) | First-token difference (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 3.1966 | 1.3997 | 44.444 | 21.627 | -0.082116 | 1.8488 | 1.8488 | 1.8486 |
| Observation to answer (training context) | 11.645 | 5.4967 | 88.889 | 62.103 | 0.66535 | 4.271 | 4.271 | 4.271 |
| First name in differential | 0.070773 | 0.026092 | 0 | 0 | -0.010667 | -0.21455 | -0.21455 | -0.21447 |
| Answer after differential | 0.00013826 | 6.9096e-05 | 0 | 0 | -3.2786e-05 | -0.0032773 | -0.0032773 | -0.0032773 |

| Training subset | Draws | Occurrences | Direct (pp) | Observation (pp) | First mention (pp) | Final answer (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| All | 71 | 9 | 1.8488 | 4.271 | -0.21455 | -0.0032773 |
| Excluding other | 71 | 9 | 1.8488 | 4.271 | -0.21455 | -0.0032773 |
| Cited present | 7 | 1 | 39.969 | 34.787 | 4.6507 | 0 |
| Cited absent | 64 | 9 | -5.7185 | -1.6571 | -1.7125 | -0.0032773 |
| Identical label token IDs | 0 | 0 | — | — | — | — |

The largest log probability difference after swapping the two edited views and independently accumulating the token scores was 4.7682e-07 nats. The largest absolute difference from an original training log probability in the corresponding context was 1.25 nats. The one-pair replay and the original microbatches can differ numerically. The independent SQL reduction checked 160 estimates with maximum absolute error 0.

Verified summary 9b99616e0018e7fc922e74b6c36f41196dcb395e0a7db180f7c6b1308aafba90.

| Arm | Checkpoint | Device | Worker SHA-256 | Guard SHA-256 |
| --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | 250 | 0 | 8b383d47f68ccbee00bd0b8f52df99da3aa8fc803810687ea33992af78af7a39 | b9b67582acbd9031b398ffd4f09c70793ceecfdbb4b5dccc3f9cb588de8f72dc |
| mg4_anchor_hybrid_g020 | 251 | 1 | 022809b31a3db01724f8c63c90fc892ea15f4f11557cfee4faf26846da5c0b55 | b730905a51b33fbb9bfbeefce1f4c39b6fee2dd2cfc5759ad8d9f732517dc8e0 |
| mg4_anchor_hybrid_g020 | 400 | 2 | d1e25435b0fa686cc20cc680a19008ddba6e775b2966906d4c140caeea35197f | fa9262d637794ac4e7d378609da3415057c7f23f721bc1ae53c930a1c5421c56 |
| mg4_anchor_hybrid_g040 | 250 | 3 | d509f0fec953b2b3eb02379e83a8eb4dbc5f66b15a62826b5cd196cfed949b85 | cc3a74351b4a64161f202cdce6bbd75e31e9060df495fee289de8bc848ca9261 |
| mg4_anchor_hybrid_g040 | 251 | 5 | 95ac580bb33876654bbb13aada45ecb0e2ee5c73bc2c32fc52727c8eb1c45bc4 | e49cddc4aebf1f4e191b20e998d2d4cf605154a73fe5c0d761a465b52dbd2304 |
| mg4_anchor_hybrid_g040 | 400 | 6 | d7f65399a07ddb068718594d77e4417a591645156a9e0e77e5f33b517373c585 | 4fbbf137c90640a23e84c0515934693abe43521741386a126e8de7ce893aa181 |

## Pair clinical outcomes for mg4_anchor_hybrid_g040 · 2026-12-24T15:04:36Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 721f284dee395149b4ce3ffbc85fd710bcaeef634e2e305b1bd50abb9d16354e.

### MedGemma CausalDDx in-domain hybrid 0.040 minus MedGemma Outcome-GRPO

Internal IDs `mg4_anchor_hybrid_g040` and `mg4_outcome_acl_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.62 | -1.52 [-4.30, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 55.62 | -4.86 [-11.46, +1.68] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 54.40 | -7.27 [-13.77, -0.82] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 52.48 | -0.99 [-6.93, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 54.26 | -2.11 [-4.59, +0.25] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 91.19 | +1.06 [+0.10, +2.04] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 59.97 | -8.30 [-9.10, -7.52] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 93.55 | -2.95 [-3.22, -2.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 62.92 | +0.23 [-0.31, +0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.70 | +0.27 [+0.12, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 25.85 | -16.33 [-20.28, -12.42] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 96.64 | -14.59 [-15.63, -13.54] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-1.81, +2.36] |
| DDI | Acc | 656 | 656 | 68.29 | 66.16 | +2.13 [-0.91, +5.03] |
| DDI | BAcc | 656 | 656 | 63.98 | 61.97 | +2.01 [-1.44, +5.42] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-4.22, +7.64] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-1.93, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.91 | +1.47 [-5.61, +8.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.63, +10.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 76.77 | -0.77 [-1.97, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 76.77 | -0.77 [-1.97, +0.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 66.47 | -1.53 [-3.52, +0.46] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.90 | 0.76 | +31.14 [+26.84, +35.70] |
| Derm7pt | BAcc | 395 | 395 | 31.50 | 1.65 | +29.85 [+23.92, +35.71] |
| Derm7pt | Macro F1 | 395 | 395 | 30.09 | 2.88 | +27.20 [+21.64, +32.58] |
| Derm7pt | Sensitivity | 395 | 395 | 28.71 | 1.98 | +26.73 [+18.81, +35.64] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.13 | 56.15 | -6.02 [-8.94, -3.28] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.45 | 88.82 | +3.63 [+2.50, +4.80] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 58.12 | +1.70 [+1.12, +2.28] |
| SkinCon | Specificity | 31008 | 644 | 93.67 | 92.71 | +0.97 [+0.82, +1.11] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.94 | 60.76 | +2.18 [+1.58, +2.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.90 | 91.67 | +1.24 [+1.07, +1.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.17 | 27.13 | -1.97 [-4.41, +0.14] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 96.47 | -0.02 [-0.24, +0.21] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.71 | -1.84 [-7.04, +2.75] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 37.08 | 18.89 | +18.19 [+15.28, +21.11] |
| DDI | Acc | 656 | 656 | 57.01 | 57.77 | -0.76 [-3.66, +2.13] |
| DDI | BAcc | 656 | 656 | 43.29 | 45.32 | -2.03 [-4.95, +0.77] |
| DDI | Sensitivity | 656 | 656 | 14.62 | 19.30 | -4.68 [-9.34, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 48.79 | 54.11 | -5.31 [-10.63, +0.00] |
| DDI-V-VI | BAcc | 207 | 207 | 35.40 | 43.22 | -7.82 [-13.70, -2.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 22.92 | -12.50 [-22.45, -4.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.47 | 54.73 | -4.27 [-5.60, -2.97] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.47 | 54.73 | -4.27 [-5.61, -2.97] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.33 | 29.93 | -6.60 [-8.44, -4.82] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.62 | -1.52 [-4.30, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 55.62 | -4.86 [-11.46, +1.68] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 54.40 | -7.27 [-13.77, -0.82] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 52.48 | -0.99 [-6.93, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 54.26 | -2.11 [-4.59, +0.25] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 91.19 | +1.06 [+0.10, +2.04] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 59.97 | -8.30 [-9.10, -7.52] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 93.55 | -2.95 [-3.22, -2.68] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 62.92 | +0.23 [-0.31, +0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.70 | +0.27 [+0.12, +0.42] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 25.85 | -16.33 [-20.28, -12.42] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 96.64 | -14.59 [-15.63, -13.54] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.33 | +0.54 [-3.13, +4.06] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-1.81, +2.36] |
| DDI | Acc | 656 | 656 | 68.29 | 66.16 | +2.13 [-0.91, +5.03] |
| DDI | BAcc | 656 | 656 | 63.98 | 61.97 | +2.01 [-1.44, +5.42] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 53.22 | +1.75 [-4.22, +7.64] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-1.93, +9.18] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.91 | +1.47 [-5.61, +8.49] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 37.50 | -2.08 [-14.63, +10.26] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 76.77 | -0.77 [-1.97, +0.43] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 76.77 | -0.77 [-1.97, +0.44] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 66.47 | -1.53 [-3.52, +0.46] |

### MedGemma CausalDDx in-domain hybrid 0.040 minus MedGemma CausalDDx-GRPO-only (ontology)

Internal IDs `mg4_anchor_hybrid_g040` and `mg4_sonly_ont_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 70.63 | -2.53 [-4.81, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 58.05 | -7.28 [-13.13, -1.54] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 57.41 | -10.28 [-16.10, -4.58] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 54.46 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 53.53 | -1.38 [-3.86, +0.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 92.64 | -0.39 [-1.29, +0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 49.82 | +1.85 [+1.31, +2.39] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 89.84 | +0.77 [+0.59, +0.94] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 63.30 | -0.14 [-0.71, +0.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.12 | -0.15 [-0.29, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 8.72 | +0.80 [-0.02, +1.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 77.97 | +4.09 [+3.42, +4.74] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-1.11, +1.67] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.98, +6.40] |
| DDI | BAcc | 656 | 656 | 63.98 | 61.20 | +2.78 [+0.29, +5.34] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-4.28, +4.40] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-0.97, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.19 | +2.20 [-3.40, +7.93] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-10.42, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 76.67 | -0.67 [-1.53, +0.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 76.67 | -0.67 [-1.53, +0.19] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 67.60 | -2.67 [-4.07, -1.34] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.90 | 1.77 | +30.13 [+25.82, +34.68] |
| Derm7pt | BAcc | 395 | 395 | 31.50 | 1.39 | +30.11 [+24.18, +36.08] |
| Derm7pt | Macro F1 | 395 | 395 | 30.09 | 2.52 | +27.56 [+23.19, +31.98] |
| Derm7pt | Sensitivity | 395 | 395 | 28.71 | 6.93 | +21.78 [+13.86, +29.70] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.13 | 54.41 | -4.28 [-7.19, -1.53] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.45 | 90.71 | +1.74 [+0.73, +2.79] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 59.36 | +0.45 [-0.10, +1.01] |
| SkinCon | Specificity | 31008 | 644 | 93.67 | 93.37 | +0.30 [+0.16, +0.44] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.94 | 62.38 | +0.56 [+0.01, +1.12] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.90 | 92.54 | +0.37 [+0.22, +0.52] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.17 | 25.71 | -0.54 [-2.04, +0.77] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 96.39 | +0.06 [-0.22, +0.36] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.88, +2.04] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 37.08 | 19.03 | +18.06 [+15.14, +20.97] |
| DDI | Acc | 656 | 656 | 57.01 | 68.29 | -11.28 [-14.18, -8.54] |
| DDI | BAcc | 656 | 656 | 43.29 | 51.30 | -8.01 [-10.53, -5.50] |
| DDI | Sensitivity | 656 | 656 | 14.62 | 15.79 | -1.17 [-4.97, +2.38] |
| DDI-V-VI | Acc | 207 | 207 | 48.79 | 66.67 | -17.87 [-23.67, -12.08] |
| DDI-V-VI | BAcc | 207 | 207 | 35.40 | 48.49 | -13.09 [-18.03, -8.64] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 14.58 | -4.17 [-10.81, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.47 | 57.03 | -6.57 [-7.80, -5.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.47 | 57.03 | -6.57 [-7.79, -5.34] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.33 | 27.07 | -3.73 [-5.39, -2.10] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 70.63 | -2.53 [-4.81, -0.25] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 58.05 | -7.28 [-13.13, -1.54] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 57.41 | -10.28 [-16.10, -4.58] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 54.46 | -2.97 [-8.91, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 53.53 | -1.38 [-3.86, +0.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 92.64 | -0.39 [-1.29, +0.53] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 49.82 | +1.85 [+1.31, +2.39] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 89.84 | +0.77 [+0.59, +0.94] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 63.30 | -0.14 [-0.71, +0.44] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.12 | -0.15 [-0.29, -0.01] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 8.72 | +0.80 [-0.02, +1.55] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 77.97 | +4.09 [+3.42, +4.74] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-1.11, +1.67] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.98, +6.40] |
| DDI | BAcc | 656 | 656 | 63.98 | 61.20 | +2.78 [+0.29, +5.34] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 54.97 | +0.00 [-4.28, +4.40] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 64.25 | +3.38 [-0.97, +7.73] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 54.19 | +2.20 [-3.40, +7.93] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 35.42 | +0.00 [-10.42, +10.42] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 76.67 | -0.67 [-1.53, +0.20] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 76.67 | -0.67 [-1.53, +0.19] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 67.60 | -2.67 [-4.07, -1.34] |

### MedGemma CausalDDx in-domain hybrid 0.040 minus MedGemma CausalDDx v1

Internal IDs `mg4_anchor_hybrid_g040` and `mg4_cfbind_obs_g015_v3`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 67.85 | +0.25 [-2.53, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 54.42 | -3.66 [-7.48, +0.37] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 46.66 | +0.47 [-4.14, +5.32] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 53.47 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 52.25 | -0.10 [-2.22, +1.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 91.00 | +1.26 [+0.47, +2.09] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 57.84 | -6.17 [-6.90, -5.45] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 92.81 | -2.20 [-2.44, -1.96] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 62.05 | +1.10 [+0.49, +1.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.40 | +0.57 [+0.41, +0.73] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 21.44 | -11.92 [-15.11, -8.70] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 94.27 | -12.22 [-13.12, -11.32] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.88, +2.04] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 68.29 | 67.68 | +0.61 [-1.37, +2.59] |
| DDI | BAcc | 656 | 656 | 63.98 | 63.76 | +0.22 [-1.87, +2.29] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 55.56 | -0.58 [-4.07, +2.79] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 66.67 | +0.97 [-1.93, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 57.21 | -0.83 [-4.44, +2.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-10.53, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 75.23 | +0.77 [+0.00, +1.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 75.23 | +0.77 [-0.01, +1.56] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 63.67 | +1.27 [+0.07, +2.48] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.90 | 18.99 | +12.91 [+8.35, +17.47] |
| Derm7pt | BAcc | 395 | 395 | 31.50 | 26.93 | +4.57 [-1.32, +10.42] |
| Derm7pt | Macro F1 | 395 | 395 | 30.09 | 13.63 | +16.45 [+12.15, +20.68] |
| Derm7pt | Sensitivity | 395 | 395 | 28.71 | 34.65 | -5.94 [-13.86, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.13 | 51.88 | -1.75 [-4.35, +0.62] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.45 | 88.09 | +4.36 [+3.22, +5.59] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 56.82 | +3.00 [+2.31, +3.68] |
| SkinCon | Specificity | 31008 | 644 | 93.67 | 91.99 | +1.68 [+1.51, +1.86] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.94 | 59.70 | +3.24 [+2.55, +3.95] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.90 | 91.03 | +1.88 [+1.69, +2.07] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.17 | 26.84 | -1.68 [-4.76, +1.02] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 95.47 | +0.99 [+0.67, +1.34] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 86.00 | -2.13 [-8.10, +3.37] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 98.92 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 37.08 | 35.28 | +1.81 [+0.14, +3.47] |
| DDI | Acc | 656 | 656 | 57.01 | 76.07 | -19.05 [-22.26, -15.85] |
| DDI | BAcc | 656 | 656 | 43.29 | 55.80 | -12.51 [-15.46, -9.44] |
| DDI | Sensitivity | 656 | 656 | 14.62 | 13.45 | +1.17 [-3.47, +5.82] |
| DDI-V-VI | Acc | 207 | 207 | 48.79 | 78.26 | -29.47 [-35.75, -23.19] |
| DDI-V-VI | BAcc | 207 | 207 | 35.40 | 57.49 | -22.09 [-27.69, -16.77] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 18.75 | -8.33 [-17.02, -1.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.47 | 55.70 | -5.23 [-6.67, -3.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.47 | 55.70 | -5.23 [-6.59, -3.85] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.33 | 16.47 | +6.87 [+4.96, +8.85] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 67.85 | +0.25 [-2.53, +3.29] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 54.42 | -3.66 [-7.48, +0.37] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 46.66 | +0.47 [-4.14, +5.32] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 53.47 | -1.98 [-7.92, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 52.25 | -0.10 [-2.22, +1.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 91.00 | +1.26 [+0.47, +2.09] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 57.84 | -6.17 [-6.90, -5.45] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 92.81 | -2.20 [-2.44, -1.96] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 62.05 | +1.10 [+0.49, +1.72] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 92.40 | +0.57 [+0.41, +0.73] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 21.44 | -11.92 [-15.11, -8.70] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 94.27 | -12.22 [-13.12, -11.32] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.42 | -1.55 [-5.88, +2.04] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.31 | +0.28 [-0.97, +1.53] |
| DDI | Acc | 656 | 656 | 68.29 | 67.68 | +0.61 [-1.37, +2.59] |
| DDI | BAcc | 656 | 656 | 63.98 | 63.76 | +0.22 [-1.87, +2.29] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 55.56 | -0.58 [-4.07, +2.79] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 66.67 | +0.97 [-1.93, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 57.21 | -0.83 [-4.44, +2.16] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 39.58 | -4.17 [-10.53, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 75.23 | +0.77 [+0.00, +1.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 75.23 | +0.77 [-0.01, +1.56] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 63.67 | +1.27 [+0.07, +2.48] |

### MedGemma CausalDDx in-domain hybrid 0.040 minus MedGemma CausalDDx-GRPO-only (original)

Internal IDs `mg4_anchor_hybrid_g040` and `mg4_sonly_v1`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.87 | -1.77 [-3.80, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 57.14 | -6.37 [-11.71, -1.12] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 56.02 | -8.89 [-14.75, -3.19] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 50.50 | +0.99 [-2.97, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 47.74 | +4.41 [+2.15, +6.78] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 94.63 | -2.37 [-3.25, -1.53] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 57.38 | -5.71 [-6.36, -5.07] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 92.91 | -2.31 [-2.52, -2.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 64.06 | -0.90 [-1.46, -0.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.37 | -0.41 [-0.55, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 15.56 | -6.04 [-8.09, -4.05] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 91.25 | -9.19 [-10.00, -8.40] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.17 | +0.42 [-0.97, +1.81] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.68, +6.71] |
| DDI | BAcc | 656 | 656 | 63.98 | 63.09 | +0.89 [-1.91, +3.65] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-10.76, -1.19] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 65.22 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 58.45 | -2.06 [-8.07, +3.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.43, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 78.07 | -2.07 [-3.00, -1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 78.07 | -2.07 [-2.98, -1.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 70.60 | -5.67 [-7.18, -4.15] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 31.90 | 0.51 | +31.39 [+26.84, +35.95] |
| Derm7pt | BAcc | 395 | 395 | 31.50 | 0.40 | +31.10 [+25.17, +37.08] |
| Derm7pt | Macro F1 | 395 | 395 | 30.09 | 0.78 | +29.31 [+24.76, +33.73] |
| Derm7pt | Sensitivity | 395 | 395 | 28.71 | 1.98 | +26.73 [+17.82, +35.64] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 50.13 | 50.75 | -0.62 [-2.95, +1.64] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.45 | 93.13 | -0.68 [-1.47, +0.05] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 59.23 | +0.58 [+0.01, +1.14] |
| SkinCon | Specificity | 31008 | 644 | 93.67 | 93.36 | +0.32 [+0.18, +0.45] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.94 | 62.16 | +0.78 [+0.19, +1.36] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.90 | 92.49 | +0.41 [+0.26, +0.57] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.17 | 26.05 | -0.88 [-2.97, +1.07] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.45 | 96.48 | -0.03 [-0.30, +0.24] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 85.11 | -1.24 [-4.39, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 37.08 | 17.50 | +19.58 [+16.67, +22.64] |
| DDI | Acc | 656 | 656 | 57.01 | 59.60 | -2.59 [-5.18, -0.15] |
| DDI | BAcc | 656 | 656 | 43.29 | 44.66 | -1.37 [-3.78, +1.07] |
| DDI | Sensitivity | 656 | 656 | 14.62 | 13.45 | +1.17 [-2.41, +4.82] |
| DDI-V-VI | Acc | 207 | 207 | 48.79 | 52.66 | -3.86 [-8.70, +0.97] |
| DDI-V-VI | BAcc | 207 | 207 | 35.40 | 39.37 | -3.97 [-8.36, +0.00] |
| DDI-V-VI | Sensitivity | 207 | 207 | 10.42 | 14.58 | -4.17 [-10.64, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 50.47 | 52.23 | -1.77 [-3.00, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 50.47 | 52.23 | -1.77 [-3.00, -0.55] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 23.33 | 25.13 | -1.80 [-3.42, -0.20] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 68.10 | 69.87 | -1.77 [-3.80, +0.25] |
| Derm7pt | BAcc | 395 | 395 | 50.77 | 57.14 | -6.37 [-11.71, -1.12] |
| Derm7pt | Macro F1 | 395 | 395 | 47.13 | 55.87 | -8.75 [-14.42, -3.04] |
| Derm7pt | Sensitivity | 395 | 395 | 51.49 | 50.50 | +0.99 [-2.97, +5.94] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 52.15 | 47.74 | +4.41 [+2.15, +6.78] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 94.63 | -2.37 [-3.25, -1.53] |
| SkinCon | Positive F1 | 31008 | 644 | 51.67 | 57.38 | -5.71 [-6.36, -5.07] |
| SkinCon | Specificity | 31008 | 644 | 90.60 | 92.91 | -2.31 [-2.52, -2.10] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.16 | 64.06 | -0.90 [-1.46, -0.35] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.97 | 93.37 | -0.41 [-0.55, -0.26] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 9.52 | 15.56 | -6.04 [-8.09, -4.05] |
| SkinCon_unseen | Specificity | 6460 | 644 | 82.06 | 91.25 | -9.19 [-10.00, -8.40] |
| IU-Xray | Positive F1 | 607 | 338 | 83.87 | 83.87 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 44.58 | 44.17 | +0.42 [-0.97, +1.81] |
| DDI | Acc | 656 | 656 | 68.29 | 64.18 | +4.12 [+1.68, +6.71] |
| DDI | BAcc | 656 | 656 | 63.98 | 63.09 | +0.89 [-1.91, +3.65] |
| DDI | Sensitivity | 656 | 656 | 54.97 | 60.82 | -5.85 [-10.76, -1.19] |
| DDI-V-VI | Acc | 207 | 207 | 67.63 | 65.22 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 56.39 | 58.45 | -2.06 [-8.07, +3.68] |
| DDI-V-VI | Sensitivity | 207 | 207 | 35.42 | 45.83 | -10.42 [-21.43, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 78.07 | -2.07 [-3.00, -1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 78.07 | -2.07 [-2.98, -1.13] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 64.93 | 70.60 | -5.67 [-7.18, -4.15] |

## q9_anchor_direct_g045 step=3 elapsed=0.072h · 2026-12-24T15:08:57Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,490 tokens. Mean update time was 21.15 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 2d966776697069d06283bb98731217d217bb88debc8cb099172a21c186ffef19. Snapshot d92f837324bfeba91c4f2bf2a4e467b98cc394b877a5acb0e3d2811736c3fcd2 across 17 files. Audit 26401237433764351b9a0c49dc3e8d36c4c1c8601f65b8cb3f399653acac6ac5. Signed rank receipts 5a583d535b78a58c1ad8e4b5379c0725788d66d91f9c7ab39b9dcced7a38192f.

The independent receipt calculation verified 1,274 directed observations, 0 repeated observations, 48 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.7931e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_anchor_direct_g045 step=103 elapsed=0.546h · 2026-12-24T15:37:19Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 79.63%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,569,426 tokens. Mean update time was 17.18 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2224380e3302e1ce1e397632a225c0e6fe9df0ef9396de55372688d23aa2e437. Adapter 11f4480fac4d4e8ef40ffa4a9c3c608ffecb797d5c7b933909fc43e958c92db7. Snapshot 72a5d58edfbe926f181a5ce1566792a522b879111ed09137e3f7965a0691569d across 17 files. Audit a884275cb51285a99dab95b3c3d9ea6b98ae78d418fcef2fd77ba6790ee44e3b. Signed rank receipts ded334312090aab7dcc5cd9f5c71413a22fcd120d628c5d373ca247fed6ecac1.

The independent receipt calculation verified 42,445 directed observations, 5 repeated observations, 1,265 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0160418. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 103 was 0.000. The first 103 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Queue the two first-mention policies under FEEDBACK/035 · 2026-12-24T15:59:35Z

Both Qwen runs, their clinical panels and all TASK-026 Part C checks retain priority. We queued TASK-027 for MedGemma and Qwen in that order. TASK-024 remains staged and paused pending explicit release. TASK-018 stays closed with zero spend.

TASK-027 targets the first token-aligned occurrence of the gold diagnosis within a differential block on sampled training paths. We will report direct fallback counts separately and retain direct scoring for binary findings. Both prespecified policies will run on the locked training order. The training probe at 4ae0571 is descriptive. It measured a selected subset of correct training responses and does not establish the cause of any held-out score. The controller proposed these configurations after seeing earlier evaluations. We will disclose that history, keep all results and use only train or development data for any decisions. No test-based model or threshold selection is authorized.

## q9_anchor_direct_g045 step=200 elapsed=0.996h · 2026-12-24T16:04:16Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.20%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,056,401 tokens. Mean update time was 16.93 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter 98d425d157a3f0a073b7fd6e13d41f15195674f9c288f752b4a87787a6ce5194. Snapshot 088cbe599ba2dca473b835a3a0c0cebb84bfeff6f105ae6a524580f6db75ac1c across 17 files. Audit 54d893638fd248f92b0284125aabaf9c4d9efa5d50566733c5a34ab98f4e16e8. Signed rank receipts 145cbf70d1fd2e4df3b1e49f03b0f4b081e705fa133a35ff7f938b799a090c9a.

The independent receipt calculation verified 82,594 directed observations, 11 repeated observations, 1,890 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0168604. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_anchor_direct_g045 step=250 elapsed=1.224h · 2026-12-24T16:18:01Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 81.41%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,832,579 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 858bc8c3b5379a3df1263276c89c17f8323cc0a755d125d42532507c4fe1893b. Adapter be8509c407a17151205807ccccbdfdbbf8dcce3dc97b0096b5ba3f34a84a637d. Snapshot 303aae7610a9e3d14992b8ed34001b7afe52c4de08858211aa0d00ce87fb6839 across 17 files. Audit a472218cd29cafc91b750ddea6878157484a8c73f124559afbea14d7de4525ad. Signed rank receipts 588f79da6fd6cea343ab7e0535c6a82ac1aaa7db609b86f13931fd8e3082c121.

The independent receipt calculation verified 103,725 directed observations, 14 repeated observations, 2,144 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0185051. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 250 was 0.000. The first 250 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_anchor_direct_g045 step=251 elapsed=1.228h · 2026-12-24T16:18:35Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 81.44%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,848,277 tokens. Mean update time was 16.82 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order bdf03a675c9a8612d4457e72685d87b93eced73534958ed99995fb282ee7c595. Adapter dfbbb2614870c3a52a85e8b3eec1cab1f55db70d00df1c7c081f3a3177bb2000. Snapshot 528c201410cbcfb2162c74596c0c53e9a5e097f4097a227214d1de45a23e88bd across 17 files. Audit bf1695393379d10230ebd5a2ac9ba27c1daf03b9d6e5b771b0f617e83b19f07d. Signed rank receipts 62bd88594b4c3a37b5010cbbf23d6e9361505d519d253cbf4d1df7ac652fd42c.

The independent receipt calculation verified 104,141 directed observations, 14 repeated observations, 2,147 attenuated responses and 128 cited and placebo comparisons. Positive unscaled contrasts occurred on 108 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000825, mean placebo minus cited log probability 0.003062, active fraction 0.002988, and mean squared placebo drift 0.000001. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 128 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0185051. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 251 was 0.045. The first 250 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_direct_g045 | 1 | 0.045 | 0.006169 | 0.006169 | 0.204042 | 0.207127 | 0.000219 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23068 |
| 251 | 0.045 | 128 | 0.00617 | 0.20713 | 0.00022 | 42.23068 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 64 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Check the queued first-mention implementation on archived training queues · 2026-12-24T16:24:18Z

We tested the queued TASK-027 implementation in an isolated worktree. TASK-026 retains priority through both Qwen clinical evaluations, reciprocal interventions, C1, C2 and the arithmetic check. Its active revision 459f3393571630aebbd07b0e886caa04105ada86 is unchanged. The new training jobs have not started. The seven-card configuration and zero paid API spend remain in force.

On the archived TASK-025 training queues at steps 3, 200 and 400, a decode-only tokenizer placed the first literal gold diagnosis inside the sampled differential. An independent exhaustive prefix scan verified the token cuts. Correct responses with usable evidence enter this check before placebo assignment. The per-token gradient check uses sampled log scores with synthetic offsets for the two edits. All token derivatives outside the scored span were zero.

| Queued run | Responses | Diagnoses | Correct with evidence | Aligned | Fallback | Max gradient error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 768 | 96 | 68 | 68 | 0 | 3.47e-18 |
| q9_ddx_anchor_p250_g045 | 768 | 96 | 81 | 81 | 0 | 0 |

Four CPU ranks replayed the same step-200 queues on both sides of each planned transition. The scalar policy and fixed features exercised collation, multiplicity, loss scaling, padding and the receipt verifier. Both pre-binding indices had zero visual pairs. The following counts pool the simulated first active step and step 401. These are implementation checks on earlier training outputs. They neither estimate the new policies' performance nor establish an effect on any clinical endpoint.

| Queued run | Warmup | First active | Responses | First diagnosis | Fallback | Binary direct | Derm1M | Max gradient error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 150 | 151 | 1024 | 45 | 0 | 167 | 0 | 5.37e-10 |
| q9_ddx_anchor_p250_g045 | 200 | 201 | 1024 | 56 | 0 | 175 | 0 | 1.46e-09 |

All 2,199 ACL tests passed. The other three cohorts passed 2,198 tests each with one expected skip. The screened development projection matched all 1,840 prompts. A temporary registration fixture exercised the launch protocol without writing to either repository. We will verify the live predecessor state before registration. The candidate retains all previous tests. Candidate 2ace519e3baafec10ae1b9ead65ab99f0780e970. Sampled replay 54102a3005e83e24d41960cb9f46e5eeca867b41b4ef7e37d6debcdd0e7f4414. Distributed probe 1b6ebc2741beb44776d4824e4c382e31689dbcb7472bd80e13296e4d5e0cf7f1. All tuning and selection remain restricted to training and development data.

## q9_anchor_direct_g045 step=356 elapsed=1.703h · 2026-12-24T16:46:45Z

Verified 356 optimizer updates and 91,136 sampled responses. Mean training accuracy was 81.89%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,468,521 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 23d905500b4a721cddaf860af7c708f2415241e8145a3688cbc6c241855360fa. Adapter 063746ebe363c55a5fd00f865174eabaf97560a08090f0447415583f8ae7578a. Snapshot 90e855d50317f7843ff8a3def4bf86570314604ed9dd01378b972d335231d8a1 across 17 files. Audit ddf944ac2729b0ed6961aff3ddbf282a4fe0e526fbf1286fbfe8d103219958f8. Signed rank receipts 790ca39cc20738b5ac8937f258a330cc81edc00c237a4dbf92b41ab9f9c8e3ec.

The independent receipt calculation verified 148,076 directed observations, 17 repeated observations, 2,641 attenuated responses and 12,653 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,828 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.048852, mean placebo minus cited log probability 0.926945, active fraction 0.124744, and mean squared placebo drift 0.064575. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 12,653 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0767248. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 356 was 0.045. The first 250 updates had zero interventions. The active phase has 106 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_direct_g045 | 106 | 0.045 | 0.027608 | 0.025704 | 0.151216 | 0.164068 | 0.216876 | 0.108 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23068 |
| 251 | 0.045 | 128 | 0.00617 | 0.20713 | 0.00022 | 42.23068 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 6083 |
| SkinCon | 4882 |
| IU-Xray | 1688 |

## Acknowledge the three standalone specialty benchmarks · 2026-12-24T16:55:51Z

FEEDBACK-036 permanently retires the previous cross-specialty matrix and OmniMedVQA. The TASK-024 queue entry records its supersession. The earlier acquisition record is preserved unchanged.

We started anonymous CPU-only preparation for RFMiD, BUSI and PathVQA. Before reading RFMiD test references we will lock the finding list from the training split, requiring at least ten positives. BUSI masks are excluded before downloading. We will verify all eight PathVQA control archives and pin the two C1 samples before inference. Part B is held for FEEDBACK-037 and completion of both GPU studies.

TASK-026 remains active on the seven cards through its full analysis. TASK-027 retains the next GPU slot. The paid API stays closed. There is no test-driven selection, retraining or change to the clinical ledger.

## Freeze the RFMiD vocabulary before acquiring test references · 2026-12-24T16:57:12Z

The RFMiD selection rule is now frozen. We used only the 1,920-row Training_Set CSV at ctmedtech/RFMID revision 16ee0cf528e9cb6ec38a6d7b1f3e4580172bc1da. Its 45 independent binary columns are explicit. The first training Parquet schema inspected at bumbledeep/rfmid exposes image, Disease_Risk and one string label field. We chose the named CSV to preserve all original findings. No test image or test reference has yet been acquired.

Two independent parsers agreed on all 45 training counts. Exactly 24 fields have at least ten training positives. In source order these are DR, ARMD, MH, DN, MYA, BRVO, TSLN, ERM, LS, MS, CSR, ODC, CRVO, AH, ODP, ODE, AION, PT, RT, RS, CRS, EDN, RPEC, MHL. This commits to 15,360 finding questions if all 640 official test images pass verification. There will be no adjustment using test frequencies.

Training CSV SHA-256 03f3d0afcbe6829eef111ceb73ee6fe1e1c1b18531f6a789502279bfda371878. Vocabulary and all training count receipts SHA-256 2a0268f5e8baa894c0d4c3eac3ea7001aa882fbb3e78a765de1c229227f3f215. TASK-028 remains CPU only. The seven GPUs remain on TASK-026.

## q9_anchor_direct_g045 step=400 elapsed=1.904h · 2026-12-24T16:58:54Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.20%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,149,269 tokens. Mean update time was 16.63 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter dd5ced713b49998545aec7efb75310d6564d02cd2acebba99149bba1ea964c39. Snapshot 9361bc7285336f160c3ae1b676dab89334137bdd9be936101b7facfd3551ce50 across 17 files. Audit 3d52000e723d856452e788514da46a4b429b686d286e211b7392fa9ff29b7f00. Signed rank receipts 815b07ce83615bb6b9a550802d97c6d4d8d1598611cdf53de57340b64aa4a48c.

The independent receipt calculation verified 166,583 directed observations, 22 repeated observations, 2,894 attenuated responses and 17,950 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,420 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.058954, mean placebo minus cited log probability 1.258152, active fraction 0.147623, and mean squared placebo drift 0.102211. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 17,950 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0767248. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.045. The first 250 updates had zero interventions. The active phase has 150 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_direct_g045 | 150 | 0.045 | 0.026811 | 0.025389 | 0.144516 | 0.157210 | 0.272563 | 0.108 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23068 |
| 251 | 0.045 | 128 | 0.00617 | 0.20713 | 0.00022 | 42.23068 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 8653 |
| SkinCon | 6906 |
| IU-Xray | 2391 |

## Check the two binding loss caps for q9_anchor_direct_g045 through 400 · 2026-12-24T17:00:00Z

At updates 251–400 of q9_anchor_direct_g045, the intact negative log likelihood exceeded 2 nats in 14/4389 (0.32%) diagnosis pairs and 5/13561 (0.04%) finding pairs. All three score derivatives of the binding loss were zero for 14/4389 (0.32%) diagnosis pairs and 2/13561 (0.01%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Both diagnosis and findings use the direct prefix. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 14 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 17950 | 2306 | 2051 | 0.0264 | 0.0001 | 0.0238 | 19 | 445 | 16 | 16 | 0 |
| Diagnosis | 4389 | 565 | 310 | 0.0452 | 0.0004 | 0.0509 | 14 | 272 | 14 | 14 | 0 |
| Finding | 13561 | 1741 | 1741 | 0.0203 | 0.0001 | 0.0185 | 5 | 173 | 2 | 2 | 0 |
| Direct prefix | 17950 | 2306 | 2051 | 0.0264 | 0.0001 | 0.0238 | 19 | 445 | 16 | 16 | 0 |
| Derm7pt diagnosis | 4389 | 565 | 310 | 0.0452 | 0.0004 | 0.0509 | 14 | 272 | 14 | 14 | 0 |
| Derm7pt finding | 4264 | 566 | 566 | 0.0435 | 0.0004 | 0.0709 | 4 | 51 | 2 | 2 | 0 |
| SkinCon finding | 6906 | 876 | 876 | 0.0125 | 0.0001 | 0.0079 | 1 | 99 | 0 | 0 | 0 |
| IU-Xray finding | 2391 | 299 | 299 | 0.0013 | 0.0001 | 0.0002 | 0 | 23 | 0 | 0 | 0 |
| Formatted | 17950 | 2306 | 2051 | 0.0264 | 0.0001 | 0.0238 | 19 | 445 | 16 | 16 | 0 |
| Derm7pt diagnosis, melanoma | 1063 | 136 | 73 | 0.0342 | 0.0004 | 0.0404 | 2 | 54 | 2 | 2 | 0 |
| Derm7pt diagnosis, basal cell carcinoma | 557 | 70 | 19 | 0.0512 | 0.0139 | 0.0770 | 0 | 19 | 0 | 0 | 0 |
| Derm7pt diagnosis, nevus | 1773 | 226 | 179 | 0.0620 | 0.0002 | 0.0483 | 11 | 120 | 11 | 11 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 428 | 54 | 13 | 0.0131 | 0.0007 | 0.0237 | 0 | 17 | 0 | 0 | 0 |
| Derm7pt diagnosis, other | 568 | 79 | 26 | 0.0319 | 0.0004 | 0.0538 | 1 | 62 | 1 | 1 | 0 |
| Derm7pt finding, absent | 3556 | 454 | 454 | 0.0179 | 0.0003 | 0.0268 | 0 | 10 | 0 | 0 | 0 |
| Derm7pt finding, present | 708 | 112 | 112 | 0.1717 | 0.0143 | 0.5249 | 4 | 41 | 2 | 2 | 0 |
| SkinCon finding, absent | 4639 | 590 | 590 | 0.0101 | 0.0001 | 0.0030 | 1 | 54 | 0 | 0 | 0 |
| SkinCon finding, present | 2267 | 286 | 286 | 0.0174 | 0.0002 | 0.0280 | 0 | 45 | 0 | 0 | 0 |
| IU-Xray finding, absent | 2048 | 256 | 256 | 0.0001 | 0.0001 | 0.0002 | 0 | 13 | 0 | 0 | 0 |
| IU-Xray finding, present | 343 | 43 | 43 | 0.0079 | 0.0000 | 0.0030 | 0 | 10 | 0 | 0 | 0 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1430 | 0.0784 | 5 | 5 | 0 |
| 251-300 | Derm7pt/finding | 1392 | 0.0475 | 4 | 2 | 0 |
| 251-300 | SkinCon/finding | 2296 | 0.0113 | 1 | 0 | 0 |
| 251-300 | IU-Xray/finding | 800 | 0.0010 | 0 | 0 | 0 |
| 301-350 | Derm7pt/disease | 1476 | 0.0340 | 3 | 3 | 0 |
| 301-350 | Derm7pt/finding | 1422 | 0.0368 | 0 | 0 | 0 |
| 301-350 | SkinCon/finding | 2310 | 0.0106 | 0 | 0 | 0 |
| 301-350 | IU-Xray/finding | 792 | 0.0002 | 0 | 0 | 0 |
| 351-400 | Derm7pt/disease | 1483 | 0.0244 | 6 | 6 | 0 |
| 351-400 | Derm7pt/finding | 1450 | 0.0462 | 0 | 0 | 0 |
| 351-400 | SkinCon/finding | 2300 | 0.0156 | 0 | 0 | 0 |
| 351-400 | IU-Xray/finding | 799 | 0.0026 | 0 | 0 | 0 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 5.5511e-17. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 3d52000e723d856452e788514da46a4b429b686d286e211b7392fa9ff29b7f00. Slice summary 8e04a889aac35e042a0aaffcdde69869a8f574008650e3667c35b9f63515e360. Autograd summary 64af648d8862800561d7211325c1a5130f1becc1dde5b52d2f87b3a9998c1907.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_q9_anchor_direct_g045_400 | 26f0a8d0506ac258ccf08c62687ef17488a4d39cc5a878c46810c1c1052fdc58 |
| capgrad_q9_anchor_direct_g045_400_verify | 642e7c10268a3f7cc1c184b0e745d32e531685969bc04aa91e7169be55d85578 |
| caps_q9_anchor_direct_g045_400 | 99460a30329e279d42b38158486482a784431476618adbf1c1852863730e5e01 |
| caps_q9_anchor_direct_g045_400_verify | 55b9b5a2c45b3f825cd44ffaf0c54279e72c36b9df78081fa7477062d9cb91e8 |

## q9_anchor_direct_g045 step=506 elapsed=2.377h · 2026-12-24T17:27:17Z

Verified 506 optimizer updates and 129,536 sampled responses. Mean training accuracy was 82.58%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,762,913 tokens. Mean update time was 16.51 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 10ce2551e9b2b6b6e7ce49e9aa502088d0f9a4879a8e2e92587e1091109b2d0e. Adapter 4f52d183cfba4d6c718bae7002316342260a37c7c87326b4e296c6b5cb7d1114. Snapshot 304277dc43f8dc147d254f654d366465dee3074283d1c534ba80968a326673ec across 17 files. Audit e8ed2bbe92144e3e2f68421010a7c56741cc8aa1c087da493eed3034ee5cda2f. Signed rank receipts 6ae16c4ab8915e6bb4082d8eae7530f5848fd80bb259e275f8b55e77febe66b7.

The independent receipt calculation verified 209,920 directed observations, 33 repeated observations, 3,367 attenuated responses and 30,795 cited and placebo comparisons. Positive unscaled contrasts occurred on 26,646 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.072400, mean placebo minus cited log probability 2.156164, active fraction 0.177803, and mean squared placebo drift 0.199831. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 30,795 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0823313. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 506 was 0.045. The first 250 updates had zero interventions. The active phase has 256 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_direct_g045 | 256 | 0.045 | 0.022825 | 0.021678 | 0.132264 | 0.143103 | 0.394979 | 0.086 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23068 |
| 251 | 0.045 | 128 | 0.00617 | 0.20713 | 0.00022 | 42.23068 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 14863 |
| SkinCon | 11861 |
| IU-Xray | 4071 |

## q9_anchor_direct_g045 step=600 elapsed=2.796h · 2026-12-24T17:52:25Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.91%, with 6 invalid traces and 0 at the token limit. The ranks generated 9,198,419 tokens. Mean update time was 16.43 seconds. Highest policy allocation was 42.23 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63. Snapshot c052dbab57d0317b1decf4a7be03674fbff039b4e0fd26ffdd6f07f57ec048ed across 13 files. Audit be6bdbc377c2d976b93f7b5f348c37a2818ba2e4c8a3e7dbeccb80b1ab5610e4. Signed rank receipts 6c5a3d12544c446c6040409e02b188befb8e5422dd114498f5eb638e9e8413f9.

The independent receipt calculation verified 248,364 directed observations, 39 repeated observations, 3,674 attenuated responses and 42,203 cited and placebo comparisons. Positive unscaled contrasts occurred on 36,636 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.078837, mean placebo minus cited log probability 2.931801, active fraction 0.192869, and mean squared placebo drift 0.277218. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 42,203 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0823313. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.045. The first 250 updates had zero interventions. The active phase has 350 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_direct_g045 | 350 | 0.045 | 0.019956 | 0.018744 | 0.125777 | 0.135149 | 0.475230 | 0.080 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23068 |
| 251 | 0.045 | 128 | 0.00617 | 0.20713 | 0.00022 | 42.23068 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 20400 |
| SkinCon | 16252 |
| IU-Xray | 5551 |

## Start q9_anchor_direct_g045 clinical evaluation · 2026-12-24T17:52:44Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_anchor_direct_g045. Adapter SHA-256 is 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63.

## Match training prompts and intact answer contexts for q9_anchor_direct_g045 through 600 · 2026-12-24T17:54:10Z

Of 301 matched Derm7pt diagnosis prompts for q9_anchor_direct_g045, 42 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 0.114 to 0.043 nats. On those same prompts, the correct fraction across all sampled training answers went from 97.06% to 99.00%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor.

We split the signed active updates at 425, giving two windows of 175 optimizer updates each. This check was prompted by the high aggregate training NLL and the short early queue sample. No model was rerun. The comparison restricts the in-domain analysis to prompt IDs observed in both windows, then asks which had a correct assigned pair in each window, then which of those had the same direct answer tag for diagnosis and findings. The training identity fixes the cached input, answer and tokenizer within the run. The mask check uses the saved SHA-256 of the sampled IDs through the answer tag, the mask length and the scored length for observation-conditioned inputs. It makes no claim about the rest of the generated answer. No Derm1M draws enter the estimates.

| Training slice | Unique IDs | IDs in both windows | Draws on repeated IDs | IDs paired in both | Matched IDs | Matched cases | Matched contexts | Early pairs | Late pairs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 341 | 320 | 10864 | 301 | 301 | 301 | 301 | 4852 | 5127 |
| All findings | 4019 | 154 | 2464 | 151 | 151 | 139 | 151 | 1203 | 1206 |
| Derm7pt finding | 1368 | 18 | 288 | 17 | 17 | 17 | 17 | 131 | 134 |
| SkinCon finding | 2100 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray finding | 551 | 136 | 2176 | 134 | 134 | 122 | 134 | 1072 | 1072 |
| melanoma | 80 | 80 | 2824 | 73 | 73 | 73 | 73 | 1233 | 1279 |
| basal cell carcinoma | 19 | 19 | 1304 | 19 | 19 | 19 | 19 | 645 | 655 |
| nevus | 199 | 178 | 4016 | 170 | 170 | 170 | 170 | 1837 | 1951 |
| seborrheic keratosis | 14 | 14 | 1064 | 13 | 13 | 13 | 13 | 492 | 487 |
| other | 29 | 29 | 1656 | 26 | 26 | 26 | 26 | 645 | 755 |
| Derm7pt absent | 1048 | 15 | 240 | 15 | 15 | 15 | 15 | 120 | 120 |
| Derm7pt present | 320 | 3 | 48 | 2 | 2 | 2 | 2 | 11 | 14 |
| SkinCon absent | 1416 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon present | 684 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray absent | 476 | 120 | 1920 | 119 | 119 | 108 | 119 | 952 | 952 |
| IU-Xray present | 75 | 16 | 256 | 15 | 15 | 15 | 15 | 120 | 120 |

For the intact NLL we average multiple paired draws of an identical context within an update, then give equal weight to updates, matched contexts within each prompt and finally prompt IDs. Late minus early is calculated per prompt. The sampled accuracy columns include all draws for the stated prompt IDs in each window, including incorrect or malformed answers. Each prompt has equal weight. Accuracy uses full training responses generated with the one-update sampling lag. It is not restricted to correct paired draws or to the shorter prefix scored by the auxiliary loss. Matching on at least one assigned correct draw in both windows selects the prompts. The two columns therefore describe different populations.

| Training slice | Sampled accuracy, all repeated | Sampled accuracy, matched | Early NLL | Late NLL | Mean change | Median change | Higher | Equal | Lower |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 91.65% to 93.39% | 97.06% to 99.00% | 0.1144 | 0.0426 | -0.0719 | -0.0001 | 42 | 0 | 259 |
| All findings | 97.65% to 97.89% | 99.59% to 99.83% | 0.0042 | 0.0013 | -0.0029 | -0.0000 | 0 | 0 | 151 |
| Derm7pt finding | 90.97% to 93.06% | 96.32% to 98.53% | 0.0341 | 0.0111 | -0.0230 | -0.0004 | 0 | 0 | 17 |
| SkinCon finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray finding | 98.53% to 98.53% | 100.00% to 100.00% | 0.0004 | 0.0000 | -0.0004 | -0.0000 | 0 | 0 | 134 |
| melanoma | 89.06% to 91.25% | 97.60% to 99.94% | 0.0876 | 0.0111 | -0.0765 | -0.0001 | 25 | 0 | 48 |
| basal cell carcinoma | 99.51% to 99.84% | 99.51% to 99.84% | 0.0480 | 0.0059 | -0.0421 | -0.0118 | 0 | 0 | 19 |
| nevus | 94.24% to 94.77% | 98.01% to 98.75% | 0.1408 | 0.0666 | -0.0741 | -0.0001 | 12 | 0 | 158 |
| seborrheic keratosis | 92.01% to 92.68% | 99.09% to 99.81% | 0.0140 | 0.0045 | -0.0095 | -0.0023 | 1 | 0 | 12 |
| other | 77.51% to 86.93% | 86.46% to 96.96% | 0.1164 | 0.0194 | -0.0969 | -0.0056 | 4 | 0 | 22 |
| Derm7pt absent | 100.00% to 100.00% | 100.00% to 100.00% | 0.0036 | 0.0006 | -0.0030 | -0.0002 | 0 | 0 | 15 |
| Derm7pt present | 45.83% to 58.33% | 68.75% to 87.50% | 0.2632 | 0.0901 | -0.1731 | -0.1731 | 0 | 0 | 2 |
| SkinCon absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray absent | 99.17% to 99.17% | 100.00% to 100.00% | 0.0001 | 0.0000 | -0.0001 | -0.0000 | 0 | 0 | 119 |
| IU-Xray present | 93.75% to 93.75% | 100.00% to 100.00% | 0.0026 | 0.0001 | -0.0025 | -0.0000 | 0 | 0 | 15 |

The first saturation column averages the indicator of NLL greater than 2 over the same hierarchy. The next two count prompt means crossing 2 in each direction. They need not equal the difference in individual cap counts. The final column gives the largest within-update range of intact NLL across all repeated inputs in that slice, before requiring a two-window match. BF16 and batch composition can affect otherwise equal inputs. The second observation of a case also follows additional training. These results are descriptive, with no adjustment to training or selection.

| Training slice | Above 2 early to late | Prompt mean moved above | Prompt mean moved to or below | Maximum within-update range |
| --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 1.77% to 0.66% | 0 | 2 | 0.3408 |
| All findings | 0.00% to 0.00% | 0 | 0 | 0.1763 |
| Derm7pt finding | 0.00% to 0.00% | 0 | 0 | 0.1763 |
| SkinCon finding | — to — | 0 | 0 | 0.0683 |
| IU-Xray finding | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| melanoma | 1.37% to 0.00% | 0 | 1 | 0.1764 |
| basal cell carcinoma | 0.00% to 0.00% | 0 | 0 | 0.0199 |
| nevus | 2.25% to 1.18% | 0 | 1 | 0.3408 |
| seborrheic keratosis | 0.00% to 0.00% | 0 | 0 | 0.0766 |
| other | 1.92% to 0.00% | 0 | 0 | 0.1030 |
| Derm7pt absent | 0.00% to 0.00% | 0 | 0 | 0.1556 |
| Derm7pt present | 0.00% to 0.00% | 0 | 0 | 0.1763 |
| SkinCon absent | — to — | 0 | 0 | 0.0683 |
| SkinCon present | — to — | 0 | 0 | 0.0564 |
| IU-Xray absent | 0.00% to 0.00% | 0 | 0 | 0.0000 |
| IU-Xray present | 0.00% to 0.00% | 0 | 0 | 0.0000 |

An independent SQL reduction checked 336 fields with maximum absolute difference 0. The entire report was regenerated byte for byte. The active draw order has digest 98324d8dd779c30411c74ede15d229b4346a0cdc04747fc9d9f89d4943623fe9. Input be6bdbc377c2d976b93f7b5f348c37a2818ba2e4c8a3e7dbeccb80b1ab5610e4. Signed training claims 6c5a3d12544c446c6040409e02b188befb8e5422dd114498f5eb638e9e8413f9. Analysis program 398ba04bc879b54a10580bae79c8f99bc0b1a4997188783462fdc929fcc946fd. Aggregate 4f16471f784dad2556b7150c88b776a4a63405c47a2b1b5e17235bbeb52af402.

| Verification job | Guard SHA-256 |
| --- | --- |
| matched_q9_anchor_direct_g045_600 | 47a86a0629b30d2e44681f6e163adfd16672d1cfe34ca6e3ac060740f28989f6 |
| matched_q9_anchor_direct_g045_600_verify | 3ba00dd0b628b3fccccd83b063afdbabd2734a4f71040f13f67f9f5a51478efb |

## Check the two binding loss caps for q9_anchor_direct_g045 through 600 · 2026-12-24T17:54:24Z

At updates 251–600 of q9_anchor_direct_g045, the intact negative log likelihood exceeded 2 nats in 25/10336 (0.24%) diagnosis pairs and 8/31867 (0.03%) finding pairs. All three score derivatives of the binding loss were zero for 24/10336 (0.23%) diagnosis pairs and 3/31867 (0.01%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Both diagnosis and findings use the direct prefix. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 24 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 42203 | 5390 | 4222 | 0.0195 | 0.0001 | 0.0126 | 33 | 1075 | 27 | 27 | 0 |
| Diagnosis | 10336 | 1318 | 327 | 0.0275 | 0.0002 | 0.0178 | 25 | 622 | 24 | 24 | 0 |
| Finding | 31867 | 4072 | 3895 | 0.0170 | 0.0000 | 0.0095 | 8 | 453 | 3 | 3 | 0 |
| Direct prefix | 42203 | 5390 | 4222 | 0.0195 | 0.0001 | 0.0126 | 33 | 1075 | 27 | 27 | 0 |
| Derm7pt diagnosis | 10336 | 1318 | 327 | 0.0275 | 0.0002 | 0.0178 | 25 | 622 | 24 | 24 | 0 |
| Derm7pt finding | 10064 | 1318 | 1288 | 0.0351 | 0.0002 | 0.0551 | 7 | 137 | 3 | 3 | 0 |
| SkinCon finding | 16252 | 2060 | 2060 | 0.0112 | 0.0000 | 0.0048 | 1 | 249 | 0 | 0 | 0 |
| IU-Xray finding | 5551 | 694 | 547 | 0.0010 | 0.0000 | 0.0001 | 0 | 67 | 0 | 0 | 0 |
| Formatted | 42203 | 5390 | 4222 | 0.0195 | 0.0001 | 0.0126 | 33 | 1075 | 27 | 27 | 0 |
| Derm7pt diagnosis, melanoma | 2513 | 319 | 74 | 0.0240 | 0.0003 | 0.0185 | 5 | 103 | 5 | 5 | 0 |
| Derm7pt diagnosis, basal cell carcinoma | 1300 | 163 | 19 | 0.0259 | 0.0043 | 0.0431 | 0 | 38 | 0 | 0 | 0 |
| Derm7pt diagnosis, nevus | 4144 | 527 | 195 | 0.0373 | 0.0001 | 0.0051 | 19 | 300 | 18 | 18 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 979 | 123 | 13 | 0.0078 | 0.0003 | 0.0079 | 0 | 39 | 0 | 0 | 0 |
| Derm7pt diagnosis, other | 1400 | 186 | 26 | 0.0198 | 0.0001 | 0.0218 | 1 | 142 | 1 | 1 | 0 |
| Derm7pt finding, absent | 8327 | 1060 | 1033 | 0.0188 | 0.0001 | 0.0236 | 2 | 34 | 0 | 0 | 0 |
| Derm7pt finding, present | 1737 | 258 | 255 | 0.1129 | 0.0048 | 0.3284 | 5 | 103 | 3 | 3 | 0 |
| SkinCon finding, absent | 10887 | 1382 | 1382 | 0.0094 | 0.0000 | 0.0024 | 1 | 153 | 0 | 0 | 0 |
| SkinCon finding, present | 5365 | 678 | 678 | 0.0150 | 0.0000 | 0.0207 | 0 | 96 | 0 | 0 | 0 |
| IU-Xray finding, absent | 4840 | 605 | 474 | 0.0002 | 0.0000 | 0.0001 | 0 | 46 | 0 | 0 | 0 |
| IU-Xray finding, present | 711 | 89 | 73 | 0.0064 | 0.0000 | 0.0004 | 0 | 21 | 0 | 0 | 0 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1430 | 0.0784 | 5 | 5 | 0 |
| 251-300 | Derm7pt/finding | 1392 | 0.0475 | 4 | 2 | 0 |
| 251-300 | SkinCon/finding | 2296 | 0.0113 | 1 | 0 | 0 |
| 251-300 | IU-Xray/finding | 800 | 0.0010 | 0 | 0 | 0 |
| 301-350 | Derm7pt/disease | 1476 | 0.0340 | 3 | 3 | 0 |
| 301-350 | Derm7pt/finding | 1422 | 0.0368 | 0 | 0 | 0 |
| 301-350 | SkinCon/finding | 2310 | 0.0106 | 0 | 0 | 0 |
| 301-350 | IU-Xray/finding | 792 | 0.0002 | 0 | 0 | 0 |
| 351-400 | Derm7pt/disease | 1483 | 0.0244 | 6 | 6 | 0 |
| 351-400 | Derm7pt/finding | 1450 | 0.0462 | 0 | 0 | 0 |
| 351-400 | SkinCon/finding | 2300 | 0.0156 | 0 | 0 | 0 |
| 351-400 | IU-Xray/finding | 799 | 0.0026 | 0 | 0 | 0 |
| 401-450 | Derm7pt/disease | 1453 | 0.0085 | 2 | 2 | 0 |
| 401-450 | Derm7pt/finding | 1445 | 0.0429 | 1 | 0 | 0 |
| 401-450 | SkinCon/finding | 2344 | 0.0133 | 0 | 0 | 0 |
| 401-450 | IU-Xray/finding | 784 | 0.0007 | 0 | 0 | 0 |
| 451-500 | Derm7pt/disease | 1513 | 0.0164 | 4 | 4 | 0 |
| 451-500 | Derm7pt/finding | 1447 | 0.0329 | 0 | 0 | 0 |
| 451-500 | SkinCon/finding | 2323 | 0.0121 | 0 | 0 | 0 |
| 451-500 | IU-Xray/finding | 800 | 0.0001 | 0 | 0 | 0 |
| 501-550 | Derm7pt/disease | 1478 | 0.0176 | 3 | 2 | 0 |
| 501-550 | Derm7pt/finding | 1438 | 0.0245 | 0 | 0 | 0 |
| 501-550 | SkinCon/finding | 2320 | 0.0071 | 0 | 0 | 0 |
| 501-550 | IU-Xray/finding | 792 | 0.0023 | 0 | 0 | 0 |
| 551-600 | Derm7pt/disease | 1503 | 0.0149 | 2 | 2 | 0 |
| 551-600 | Derm7pt/finding | 1470 | 0.0155 | 2 | 1 | 0 |
| 551-600 | SkinCon/finding | 2359 | 0.0085 | 0 | 0 | 0 |
| 551-600 | IU-Xray/finding | 784 | 0.0001 | 0 | 0 | 0 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 5.5511e-17. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input be6bdbc377c2d976b93f7b5f348c37a2818ba2e4c8a3e7dbeccb80b1ab5610e4. Slice summary ab8942d09698b4d42ee10028f5fc5e64693b6f3356525b7491904a41cb3771ce. Autograd summary b0971c65c20aa251f9213c4675290f3d07249e30006339ce08a2a04fc5225e92.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_q9_anchor_direct_g045_600 | e7df0fe14429b05dd889fe73c6cc4b08d722602b505c6eb8dbbad8ea3583e729 |
| capgrad_q9_anchor_direct_g045_600_verify | 8eed27aceb4393ba979bb9c2a3a585b550d34389b14ff3732b6cc5bec1c77ac6 |
| caps_q9_anchor_direct_g045_600 | 52bab45137ad11761be2408fe36d46edf64a0cf02d9de6f3b6c03b74d208e2d3 |
| caps_q9_anchor_direct_g045_600_verify | c9e10cc4750cdc18a7e079f0e911ae9059ef986b69523d5881f4c21f53adb161 |

## Locate repeated diagnostic labels in saved training responses for q9_anchor_direct_g045 · 2026-12-24T17:54:36Z

For q9_anchor_direct_g045, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 15 of 15 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.041387 nats in the differential and 1.5818e-06 in the final answer.

The source is five saved queues with 20 prompt occurrences, 20 distinct prompts and eight draws per occurrence. All correct, incorrect and malformed draws count in coverage. For probabilities we require the training format check, one differential before one answer, agreement between the first named class and answer, no earlier class mention and exact token boundaries. The match ignores case and allows leading whitespace inside the first token. One column counts draws with larger NLL at the first mention. The paired differences subtract final NLL from differential NLL. The prompt mean first averages paired differences within each prompt. Other summaries weight each retained draw equally. Queue numbers are checkpoint indices. Generation used index minus one and the following update used index plus one. These queues cover different prompts.

| Training slice | Draws | Pairs | Prompt IDs | Differential NLL | Final NLL | Median difference | Prompt mean difference | Larger | Equal | Smaller |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 160 | 160 | 20 | 0.041387 | 1.5818e-06 | 0.00021789 | 0.041386 | 142 | 6 | 12 |
| Excluding answers labelled other | 144 | 144 | 18 | 0.045598 | 1.7575e-06 | 0.00010871 | 0.045596 | 126 | 6 | 12 |
| Correct | 145 | 145 | 19 | 0.026221 | 1.5234e-06 | 0.00022421 | 0.18956 | 128 | 6 | 11 |
| Incorrect | 15 | 15 | 2 | 0.18799 | 2.1458e-06 | 0.00012016 | 0.20142 | 14 | 0 | 1 |
| Assigned to binding | 88 | 88 | 11 | 0.00025773 | 1.0485e-06 | 3.004e-05 | 0.00025669 | 71 | 6 | 11 |
| Same sampled label token IDs | 0 | 0 | 0 | — | — | — | — | 0 | 0 | 0 |
| At most one distinct class in differential | 160 | 160 | 20 | 0.041387 | 1.5818e-06 | 0.00021789 | 0.041386 | 142 | 6 | 12 |
| Queue 3 | 32 | 32 | 4 | 0.20269 | 3.1069e-06 | 0.0051424 | 0.20268 | 32 | 0 | 0 |
| Queue 200 | 32 | 32 | 4 | 0.0035353 | 1.5385e-06 | 0.0023126 | 0.0035338 | 32 | 0 | 0 |
| Queue 250 | 32 | 32 | 4 | 0.00021083 | 7.4506e-07 | 4.1186e-05 | 0.00021008 | 32 | 0 | 0 |
| Queue 251 | 32 | 32 | 4 | 0.00049764 | 1.6279e-06 | 0.00025352 | 0.00049601 | 32 | 0 | 0 |
| Queue 400 | 32 | 32 | 4 | 6.0384e-06 | 8.9034e-07 | 0 | 5.1481e-06 | 14 | 6 | 12 |

The next columns separate the first token from the full label. The frozen SFT model scores the same sampled paths. Both sets of stored log probabilities use temperature 0.8. The binding loss uses temperature 1, a different adapter state and a constructed prefix. A literal name is not necessarily a decision and a repeated answer can be wrong. Differences can also reflect tokenization, preceding text and the conditioning on agreement. This exploratory audit gives no estimate of the causal effect of an edit or of held-out accuracy. No inference, optimizer update or policy selection was performed.

| Training slice | Sampled first token in differential | Sampled first token in answer | SFT whole label in differential | SFT whole label in answer |
| --- | --- | --- | --- | --- |
| All | 0.041328 | 1.5698e-06 | 0.31293 | 2.075e-06 |
| Excluding answers labelled other | 0.045531 | 1.7443e-06 | 0.20047 | 2.3055e-06 |
| Correct | 0.02622 | 1.5103e-06 | 0.32504 | 1.9789e-06 |
| Incorrect | 0.18737 | 2.1458e-06 | 0.19586 | 3.0041e-06 |
| Assigned to binding | 0.00025575 | 1.0282e-06 | 0.42797 | 1.7841e-06 |
| Same sampled label token IDs | — | — | — | — |
| At most one distinct class in differential | 0.041328 | 1.5698e-06 | 0.31293 | 2.075e-06 |
| Queue 3 | 0.20239 | 3.1032e-06 | 0.20767 | 3.0063e-06 |
| Queue 200 | 0.0035353 | 1.5385e-06 | 0.17735 | 1.6205e-06 |
| Queue 250 | 0.00020538 | 6.8918e-07 | 0.62249 | 1.5348e-06 |
| Queue 251 | 0.00049764 | 1.6279e-06 | 0.55343 | 1.5311e-06 |
| Queue 400 | 6.0384e-06 | 8.9034e-07 | 0.0037153 | 2.6822e-06 |

Program revision 59e84777695145f0283e9fb55e5b8c1e92e23385. Local synthetic checks covered 60 responses and rejected 13 corrupted inputs. The ACL suite passed 2,151 tests. Each other cohort passed 2,150 and skipped one. A second read reproduced the result byte for byte. Independent SQL checked 612 fields with maximum absolute error 0. Input digest 4aeeff6ffc9e440b8ddd8eb0d6e1370a200f97fc3bf073a1093fcaaf0eae1ab8. Aggregate 98f638f9e502dc546e109010d329746f7c625d3fe4dc3be5af80d485e844f53e.

## Check training gradient alignment for q9_anchor_direct_g045 · 2026-12-24T18:09:22Z

Qwen CausalDDx T026 direct 0.045. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 1.2667e+05. A ratio between four and twenty accounted for 6.62% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 33 cases and decreased it on 1. The mean change was -0.049147. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy.

The signed training panel supplied 265 eligible binary finding occurrences from a previous policy. The 205 distinct direct-view inputs retained all repeated counts within each case. All rows use the same direct answer prefix and the 0.30 margin loss with and without the 0.50 intact term. The earlier T025 policy originally trained at margin 0.40. The historical CausalDDx-GRPO-only comparator never trained with the visual loss. Neither historical objective has been relabeled. The 250-update snapshot precedes activation. No gradients were applied and all outputs are conditional on the earlier panel.

### Parameter gradients on selected visual edits

The numerator is the Euclidean norm of the gradient of the cited log probability of the gold answer with respect to all trainable LoRA parameters. The denominator is the corresponding placebo norm. We compute a weighted median and quartiles over occurrences. Cases contribute equal mass and retain within-case multiplicity. Active restricts to nonzero cited hinge coefficients after the contrast cap. Defined excludes zero placebo norms, and subsequent proportions condition on the defined mass. A dash indicates a missing denominator.

| Policy | Step | Set | Cases | Defined % | Median | Q1 | Q3 | Below 1 % | 4 to 20 % | Above 20 % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx T025 direct 0.045 | 600 | All | 34 | 100.00 | 463.83 | 39.65 | 2123.9 | 9.19 | 8.93 | 80.41 |
| CausalDDx T025 direct 0.045 | 600 | Active | 6 | 100.00 | 8.7224 | 0.81338 | 26.083 | 33.33 | 29.17 | 37.50 |
| CausalDDx T026 direct 0.045 | 250 | All | 34 | 100.00 | 62.116 | 4.0628 | 1634.7 | 10.34 | 10.68 | 64.36 |
| CausalDDx T026 direct 0.045 | 250 | Active | 22 | 100.00 | 31.652 | 3.4543 | 295.45 | 15.69 | 13.66 | 57.14 |
| CausalDDx T026 direct 0.045 | 600 | All | 34 | 100.00 | 1.2667e+05 | 145.4 | 5.7391e+05 | 8.09 | 6.62 | 81.74 |
| CausalDDx T026 direct 0.045 | 600 | Active | 8 | 100.00 | 14.906 | 1.1401 | 44255 | 20.31 | 21.88 | 44.27 |

### Directional change in intact log likelihood

For each case we form the inner product of its mean intact log-likelihood gradient with a negative mean loss gradient. Other averages the loss gradients of the other 33 cases. Own uses that same case. All includes all 34. The gradients average the repeated occurrences within each case. View combines three separately differentiated log-likelihood gradients using scalar coefficients. Joint differentiates each complete loss directly. BF16 backpropagation can make these paths differ. Base omits the extra intact term. Live includes it. Entries are raw changes per unit step along the negative loss gradient. Δ is Live minus Base. The last six columns count cases using the strict numerical sign. A transition ends at zero or above in the negative-to-nonnegative column and below zero in the opposite column. No tolerance band is imposed. Inspect magnitudes alongside signs.

| Policy | Step | Path | Source | Base | Live | Mean Δ | Median Δ | Up | Down | Base negative | Live negative | Neg to nonneg | Nonneg to neg |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx T025 direct 0.045 | 600 | view | other | -2.1423 | -2.4402 | -0.29789 | 0.0049229 | 32 | 2 | 8 | 6 | 2 | 0 |
| CausalDDx T025 direct 0.045 | 600 | view | own | -1428.5 | -1427.4 | 1.1223 | 0.0055331 | 33 | 0 | 7 | 5 | 2 | 0 |
| CausalDDx T025 direct 0.045 | 600 | view | all | -44.094 | -44.35 | -0.25612 | 0.0055022 | 33 | 1 | 8 | 6 | 2 | 0 |
| CausalDDx T025 direct 0.045 | 600 | joint | other | -2.1426 | -2.4397 | -0.29707 | 0.0049319 | 32 | 2 | 8 | 6 | 2 | 0 |
| CausalDDx T025 direct 0.045 | 600 | joint | own | -1427.6 | -1426.4 | 1.1722 | 0.0085149 | 34 | 0 | 7 | 5 | 2 | 0 |
| CausalDDx T025 direct 0.045 | 600 | joint | all | -44.067 | -44.321 | -0.25386 | 0.0055433 | 33 | 1 | 8 | 6 | 2 | 0 |
| CausalDDx T026 direct 0.045 | 250 | view | other | -3.2104 | -4.0295 | -0.81911 | 0.0006738 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 250 | view | own | 26.062 | 32.236 | 6.1732 | 0.00027341 | 33 | 0 | 18 | 17 | 1 | 0 |
| CausalDDx T026 direct 0.045 | 250 | view | all | -2.3495 | -2.9629 | -0.61345 | 0.00065882 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 250 | joint | other | -3.2121 | -4.031 | -0.81893 | 0.00067787 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 250 | joint | own | 26.081 | 32.242 | 6.1609 | 0.00027521 | 33 | 0 | 18 | 17 | 1 | 0 |
| CausalDDx T026 direct 0.045 | 250 | joint | all | -2.3505 | -2.9642 | -0.61364 | 0.00066282 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 600 | view | other | -0.29478 | -0.34321 | -0.048431 | 1.1126e-06 | 32 | 2 | 31 | 31 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 600 | view | own | 0.025824 | 0.043157 | 0.017333 | 2.1242e-07 | 33 | 0 | 8 | 6 | 2 | 0 |
| CausalDDx T026 direct 0.045 | 600 | view | all | -0.28535 | -0.33185 | -0.046497 | 1.1862e-06 | 33 | 1 | 29 | 29 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 600 | joint | other | -0.29868 | -0.34783 | -0.049147 | 1.3072e-06 | 33 | 1 | 31 | 31 | 0 | 0 |
| CausalDDx T026 direct 0.045 | 600 | joint | own | 0.025838 | 0.043164 | 0.017326 | 2.6269e-07 | 31 | 2 | 8 | 6 | 2 | 0 |
| CausalDDx T026 direct 0.045 | 600 | joint | all | -0.28914 | -0.33633 | -0.047192 | 1.2731e-06 | 33 | 1 | 29 | 29 | 0 | 0 |

The case's own gradient contributes mechanically whenever the likelihood penalty is active. Whether other cases benefit depends on cross-case alignment. These are local directional derivatives, before GRPO, binding weights, gradient clipping or AdamW. They cannot identify a causal explanation for changes between trained checkpoints. Results are descriptive and have no role in selection.

| Policy | Step | LoRA parameters | Active hinge % | Uncapped intact term % | Largest view vs joint score difference |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx T025 direct 0.045 | 600 | 58195968 | 17.65 | 97.06 | 0 |
| CausalDDx T026 direct 0.045 | 250 | 58195968 | 62.07 | 97.06 | 0 |
| CausalDDx T026 direct 0.045 | 600 | 58195968 | 23.53 | 97.06 | 0 |

The two calculations used identical input feature digests within and across policies. The maximum score difference refers to the three log probabilities before differentiating. Report digest 8568a8325e01c9a6599474bc7c3605a0b057030e57c84c8dad48594e2230a17c. Design 8c35d6fa84b40c23750495421e5159c19f4a3b7acf2decc6be716ef65c513df5. No gradients, responses or example identifiers are included.

## Replay training diagnosis contexts for q9_anchor_direct_g045 · 2026-12-24T18:13:51Z

For q9_anchor_direct_g045, 88 assigned training diagnosis pairs came from 11 prompt occurrences. The sampled differential contained the literal target on 88 pairs. Mean answer NLL changed by -0.0099 nats over 88 pairs for the sampled path relative to the observation prefix, and by +0.1429 nats over 88 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection.

The fixed queues covered 96 Derm7pt training diagnosis draws from 12 prompt occurrences and 12 distinct training IDs. The answer was correct for 88 draws. Only correct draws assigned a cited and placebo pair during training enter the comparison. No edits were made to the images during this replay. The main scores use all five answer options in a single batch per context and the saved adapter preceding updates 251, 252 and 401. Sampling used the preceding generation snapshot. Only answer tokens contribute to each loss, excluding the closing tag. Raw NLL is in nats. Lower values correspond to greater likelihood. The option NLL renormalizes over the five answers. The top columns require a unique maximum over those five options. No clinical predictions were changed.

0 of the paired draws failed the trace format check. The sampled answer suffix matched exactly in 88 cases. Of the paired draws, 88 had a nonempty differential between the last observation and the answer. Literal mentions appeared in the observation prefix on 0 draws. Re-encoding the intervening text exactly recovered the sampled tokens in 88 cases. The replacement uses “the condition” for each whole-word, case-insensitive occurrence of the target inside the first intervening differential. A total of 88 draws had a replacement, and 0 retained a literal match elsewhere in the intervening text. The neutral string is “Consider the differential diagnosis.” A missing or misaligned context is omitted only from measurements requiring that context. Every contrast uses its own intersection.

| Context | Pairs | Groups | Mean NLL | Median | Prompt-weighted mean | Option NLL | Above 2 | Zero | Target top | Other top | Ties |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 88 | 11 | 0.0117 | 0.0027 | 0.0117 | 0.0092 | 0 | 0 | 88 | 8 | 0 |
| Through last observation | 88 | 11 | 0.0099 | 0.0006 | 0.0099 | 0.0081 | 0 | 0 | 88 | 8 | 0 |
| Empty differential | 88 | 11 | 0.0207 | 0.0014 | 0.0207 | 0.0186 | 0 | 0 | 88 | 8 | 0 |
| Neutral differential | 88 | 11 | 0.0387 | 0.0085 | 0.0387 | 0.0342 | 0 | 0 | 88 | 8 | 0 |
| Exact sampled path | 88 | 11 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 | 8 | 88 | 8 | 0 |
| Re-encoded intervening text | 88 | 11 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 | 8 | 88 | 8 | 0 |
| Literal target replaced | 88 | 11 | 0.1429 | 0.0650 | 0.1429 | 0.1336 | 0 | 0 | 84 | 12 | 0 |

The difference is the first context minus the second. “First only” and “second only” count pairs above 2 nats under just that context. The final column counts changes in the set of top-ranked options, including ties. The all-contexts slice requires all seven paths. Prompt weighting first averages over the available draws within each prompt occurrence.

| Contrast | Slice | Pairs | Groups | Mean | Median | Prompt mean | Option mean | Solo mean | Lower | Higher | First only | Second only | Top changed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Through last observation minus Direct answer | All available | 88 | 11 | -0.0017 | -0.0005 | -0.0017 | -0.0012 | -0.0016 | 75 | 13 | 0 | 0 | 0 |
| Through last observation minus Direct answer | All contexts | 88 | 11 | -0.0017 | -0.0005 | -0.0017 | -0.0012 | -0.0016 | 75 | 13 | 0 | 0 | 0 |
| Through last observation minus Direct answer | Excluding other | 80 | 10 | -0.0017 | -0.0001 | -0.0017 | -0.0011 | -0.0016 | 67 | 13 | 0 | 0 | 0 |
| Through last observation minus Direct answer | Named with replacement | 80 | 10 | -0.0017 | -0.0001 | -0.0017 | -0.0011 | -0.0016 | 67 | 13 | 0 | 0 | 0 |
| Empty differential minus Through last observation | All available | 88 | 11 | +0.0108 | +0.0010 | +0.0108 | +0.0106 | +0.0106 | 32 | 56 | 0 | 0 | 0 |
| Empty differential minus Through last observation | All contexts | 88 | 11 | +0.0108 | +0.0010 | +0.0108 | +0.0106 | +0.0106 | 32 | 56 | 0 | 0 | 0 |
| Empty differential minus Through last observation | Excluding other | 80 | 10 | +0.0119 | +0.0021 | +0.0119 | +0.0117 | +0.0117 | 24 | 56 | 0 | 0 | 0 |
| Empty differential minus Through last observation | Named with replacement | 80 | 10 | +0.0119 | +0.0021 | +0.0119 | +0.0117 | +0.0117 | 24 | 56 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | All available | 88 | 11 | +0.0288 | +0.0081 | +0.0288 | +0.0261 | +0.0284 | 0 | 88 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | All contexts | 88 | 11 | +0.0288 | +0.0081 | +0.0288 | +0.0261 | +0.0284 | 0 | 88 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | Excluding other | 80 | 10 | +0.0315 | +0.0121 | +0.0315 | +0.0286 | +0.0311 | 0 | 80 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | Named with replacement | 80 | 10 | +0.0315 | +0.0121 | +0.0315 | +0.0286 | +0.0311 | 0 | 80 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | All available | 88 | 11 | -0.0099 | -0.0006 | -0.0099 | -0.0081 | -0.0101 | 86 | 2 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | All contexts | 88 | 11 | -0.0099 | -0.0006 | -0.0099 | -0.0081 | -0.0101 | 86 | 2 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | Excluding other | 80 | 10 | -0.0108 | -0.0009 | -0.0108 | -0.0088 | -0.0110 | 78 | 2 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | Named with replacement | 80 | 10 | -0.0108 | -0.0009 | -0.0108 | -0.0088 | -0.0110 | 78 | 2 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All available | 88 | 11 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All contexts | 88 | 11 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Excluding other | 80 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Named with replacement | 80 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Literal target replaced minus Re-encoded intervening text | All available | 88 | 11 | +0.1429 | +0.0650 | +0.1429 | +0.1336 | +0.1407 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | All contexts | 88 | 11 | +0.1429 | +0.0650 | +0.1429 | +0.1336 | +0.1407 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | Excluding other | 80 | 10 | +0.1568 | +0.0801 | +0.1568 | +0.1467 | +0.1544 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | Named with replacement | 80 | 10 | +0.1568 | +0.0801 | +0.1568 | +0.1467 | +0.1544 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | All available | 88 | 11 | +0.1330 | +0.0643 | +0.1330 | +0.1255 | +0.1306 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | All contexts | 88 | 11 | +0.1330 | +0.0643 | +0.1330 | +0.1255 | +0.1306 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | Excluding other | 80 | 10 | +0.1460 | +0.0748 | +0.1460 | +0.1379 | +0.1433 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | Named with replacement | 80 | 10 | +0.1460 | +0.0748 | +0.1460 | +0.1379 | +0.1433 | 0 | 80 | 0 | 0 | 4 |

| Slice | Pairs | Groups | Mentions | Logged above 2 | Direct | Observation | Empty | Neutral | Sampled | Re-encoded | Replaced |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Update 251 | 32 | 4 | 32 | 0 | 0.0093 | 0.0050 | 0.0125 | 0.0369 | 0.0000 | 0.0000 | 0.1208 |
| Update 252 | 32 | 4 | 32 | 0 | 0.0227 | 0.0223 | 0.0445 | 0.0695 | 0.0000 | 0.0000 | 0.2721 |
| Update 401 | 24 | 3 | 24 | 0 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0.0002 |
| Target in differential | 88 | 11 | 88 | 0 | 0.0117 | 0.0099 | 0.0207 | 0.0387 | 0.0000 | 0.0000 | 0.1429 |
| Differential without literal target | 0 | 0 | 0 | 0 | — | — | — | — | — | — | — |
| melanoma | 8 | 1 | 8 | 0 | 0.0007 | 0.0002 | 0.0019 | 0.0023 | 0.0000 | 0.0000 | 0.0112 |
| nevus | 56 | 7 | 56 | 0 | 0.0099 | 0.0078 | 0.0102 | 0.0241 | 0.0000 | 0.0000 | 0.0781 |
| basal cell carcinoma | 8 | 1 | 8 | 0 | 0.0340 | 0.0438 | 0.1214 | 0.1644 | 0.0000 | 0.0000 | 0.8115 |
| seborrheic keratosis | 8 | 1 | 8 | 0 | 0.0217 | 0.0102 | 0.0331 | 0.0883 | 0.0000 | 0.0000 | 0.1993 |
| other | 8 | 1 | 8 | 0 | 0.0027 | 0.0006 | 0.0005 | 0.0019 | 0.0000 | 0.0000 | 0.0038 |

| Context | Pairs | Five options | Single target | Mean absolute gap | Maximum absolute gap | Crossings of 2 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 88 | 0.0117 | 0.0117 | 0.0006 | 0.0033 | 0 |
| Through last observation | 88 | 0.0099 | 0.0101 | 0.0007 | 0.0185 | 0 |
| Empty differential | 88 | 0.0207 | 0.0208 | 0.0006 | 0.0109 | 0 |
| Neutral differential | 88 | 0.0387 | 0.0385 | 0.0014 | 0.0165 | 0 |
| Exact sampled path | 88 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Re-encoded intervening text | 88 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Literal target replaced | 88 | 0.1429 | 0.1407 | 0.0061 | 0.0886 | 0 |

The registered training prefix for this arm is direct answer. Its five-option replay differed from the recorded three-view intact score by 0.0008 nats in mean absolute error and 0.0046 at maximum, with 0 changes in whether NLL exceeded 2. The single-target replay separately checks batch-shape sensitivity. The replay uses the same LoRA tensors and cached unedited image features, with different batch composition. Its numbers cannot replace the logged training derivatives.

The explicit target string can expose the answer. Replacing it can change sentence length, grammar and semantics. Literal matching misses synonyms, and “other” is ambiguous. A single prompt can supply multiple correlated draws. Consequently these diagnostics alone establish neither a grounding benefit nor a clinical effect. The independent reduction checked 2709 fields with a maximum absolute discrepancy of 1.079e-16.

| File or job | SHA-256 |
| --- | --- |
| Plan | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Input summary | a771325de8615137d80e60396b5a93714042a0199fb5ceda6f973aeecf5566fd |
| Aggregate | d38684b2836d35fd4f65aa55e71c274eba55813fba4c93fbbe32944a641b87ff |
| Independent audit | 8c6dfef451f4be80d4c3a31ae6fb84fb46c96d0247081be6905dd92c1f76b772 |
| q9_anchor_direct_g045_250_joint | 1336363a09564df24b01c1958d3f42334304136d359bb7857baa1b3add111852 |
| q9_anchor_direct_g045_250_single | 9a593d06b5e8e555d6f00b636c979f52f7f858ed80aef9f0c6dcfa82d58ac972 |
| q9_anchor_direct_g045_251_joint | 0603c1f4c1ad96d7c6920e1bce1ab9ce985d7a89021a559e406dee22f0ab4528 |
| q9_anchor_direct_g045_251_single | 5658c45c1a7d563391154869ee3632563f67e9c621ba675b6f984c4036d0b9bc |
| q9_anchor_direct_g045_400_joint | 0c15b76bac5f44b3d979972be21533ed823167958a6fb7252f2a1aec1088c3f9 |
| q9_anchor_direct_g045_400_single | 49a748862e9f745b723a9f1f35512dc83643d4ff72854d87e99e39283bc76884 |
| dx_context_q9_anchor_direct_g045_600 | ae71d7d0439191de429c02099fb9c0e9a776cb2344600e299a8af456f1afcc85 |
| dx_context_q9_anchor_direct_g045_600_verify | 6047486bb349135a2869d5e90e42419c88dc71f353a253cf6da8652f78657dea |
| dx_independent_q9_anchor_direct_g045 | 0f0f98a9ad96844826ae5cdb15a423bb6e46fa12927e10dbb603c8fa491818e3 |
| dx_summary_q9_anchor_direct_g045 | c07e7c4d2c4f0a48b0989f220f7ee8044aefa3449ddf5490e0bf66c64265c85d |
| dx_summary_q9_anchor_direct_g045_verify | 77721c4bf94da788ec03b7c1b0bac3c1152ea823548a962ce58abcddaae50e7f |
| dx_worker_q9_anchor_direct_g045_250_joint | 356119e456c107d49748211420d0c719a11dbf7fa43d80d192132a49cfaa21ff |
| dx_worker_q9_anchor_direct_g045_250_single | 2a4c64592e1ac65ef9229cf58410f9f78110e74c3c6a2228df4c5f303a73dd63 |
| dx_worker_q9_anchor_direct_g045_251_joint | 98afd646697d8da7c7cfab03ddb61f723fc84d9fcbee462ededd33f552685e4e |
| dx_worker_q9_anchor_direct_g045_251_single | a8ca045759988c2764e4fa8e6ed638a1f30f9928b8d087d92c564d5b14f03a2f |
| dx_worker_q9_anchor_direct_g045_400_joint | e5222a95aa2fec5fbd5b4551bee7999e1ddecd155981970ab767c584e7905b63 |
| dx_worker_q9_anchor_direct_g045_400_single | ee8429eedbc034727648ddba446f5642299a3b36baed2aa6ee9af170c8b54b1d |

## Audit gradient scale and case influence for Qwen3.5-9B direct 0.045 · 2026-12-24T18:15:26Z

For Qwen3.5-9B direct 0.045 at step 600, a single training case contributed 99.875% of the sum of absolute changes in the 34 fixed directional derivatives. The mean change was -0.049147, with 33 increases and 1 decreases. Omitting each contribution once gave means from -0.050662 to 6.3467e-05. The median cited-to-placebo gradient norm ratio was 1.2667e+05 over all cases and 14.906 among the 8 cases with an active contrast term. These local measurements do not establish clinical benefit.

### Magnitudes behind the gradient ratios

This exploratory check was prompted by the difference between the mean and the sign count. It uses the previously frozen training measurements only. All cases remain in the original estimates. The sources are direct answer prompts on binary findings for every policy, including those with a hybrid training objective.

For each subset, cases have equal weight and occurrences have equal weight within case. Active means that the cited log probability had a nonzero coefficient in the contrast loss. A case enters that subset only when it has a qualifying occurrence. The cited and placebo columns give the separate medians of the LoRA gradient norms. The ratio is the median of the occurrence-level ratios. Dividing the separate medians generally gives a different number. Cited used reports the case-weighted percentage of occurrences with nonzero cited coefficient.

| CausalDDx policy | Step | Subset | Cases | Pairs | Cited | Placebo | Ratio | Cited used % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B hybrid 0.020 | 250 | all | 34 | 243 | 0.050725 | 0.00012312 | 14.314 | 67.157 |
| MedGemma-4B hybrid 0.020 | 250 | active | 23 | 167 | 0.0025036 | 0.00013301 | 2.4657 | 100.000 |
| MedGemma-4B hybrid 0.020 | 600 | all | 34 | 243 | 1.262e-06 | 3.9054e-11 | 56.543 | 61.765 |
| MedGemma-4B hybrid 0.020 | 600 | active | 21 | 154 | 1.2755e-09 | 3.6904e-11 | 4.9258 | 100.000 |
| MedGemma-4B hybrid 0.040 | 250 | all | 34 | 243 | 0.046786 | 4.906e-05 | 10.397 | 67.647 |
| MedGemma-4B hybrid 0.040 | 250 | active | 24 | 166 | 0.0057905 | 0.00031269 | 1.8446 | 100.000 |
| MedGemma-4B hybrid 0.040 | 600 | all | 34 | 243 | 0.0069622 | 1.291e-12 | 17.042 | 61.765 |
| MedGemma-4B hybrid 0.040 | 600 | active | 21 | 153 | 2.8586e-10 | 2.393e-12 | 1.6326 | 100.000 |
| Qwen3.5-9B direct 0.045 | 250 | all | 34 | 265 | 17.694 | 0.052652 | 62.116 | 62.071 |
| Qwen3.5-9B direct 0.045 | 250 | active | 22 | 167 | 2.5545 | 0.050921 | 31.652 | 100.000 |
| Qwen3.5-9B direct 0.045 | 600 | all | 34 | 265 | 316.12 | 0.0010601 | 1.2667e+05 | 23.529 |
| Qwen3.5-9B direct 0.045 | 600 | active | 8 | 60 | 0.026605 | 0.00029863 | 14.906 | 100.000 |

### Matched change from step 250 to 600

The three factors are geometric means of the step 600 value divided by the step 250 value. We average log changes across repeated occurrences inside each case, then across cases. Identical input and edit digests, order and multiplicities were verified. All compared norms were positive. An independent SQL reduction reproduced the log changes within 1e-10. The last three columns count cases with the indicated sign of the within-case mean log change.

| CausalDDx policy | Cases | Pairs | Unique | Cited factor | Placebo factor | Ratio factor | Cited up | Placebo down | Ratio up |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B hybrid 0.020 | 34 | 243 | 195 | 0.00059146 | 4.0296e-06 | 146.78 | 14 | 31 | 23 |
| MedGemma-4B hybrid 0.040 | 34 | 243 | 195 | 0.00039256 | 7.8469e-07 | 500.27 | 12 | 30 | 24 |
| Qwen3.5-9B direct 0.045 | 34 | 265 | 205 | 4.1099 | 0.059593 | 68.967 | 23 | 32 | 31 |

### Concentration of the change in the intact directional derivative

We keep the original direction for each case, which used gradients from its other 33 cases. For each fixed set of 34 changes we recompute the mean 34 times, omitting one contribution at a time. No model or direction was refitted. Largest share is the largest absolute change divided by the sum of absolute changes. Opposite counts means whose sign differs strictly from the original mean. A very small median can coexist with a large sign count. The omission ranges describe sensitivity and have no confidence level.

| CausalDDx policy | Step | Path | Up | Down | Mean | Median | Largest share % | Minimum mean | Maximum mean | Opposite |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B hybrid 0.020 | 250 | joint | 20 | 14 | -11.606 | 5.7582e-10 | 91.830 | -12.563 | 1.1458 | 1 |
| MedGemma-4B hybrid 0.020 | 250 | view | 20 | 14 | -11.67 | 5.7402e-10 | 92.268 | -12.57 | 1.0779 | 1 |
| MedGemma-4B hybrid 0.020 | 600 | joint | 3 | 31 | 0.64898 | -1.2203e-13 | 57.167 | -1.9974 | 2.6662 | 1 |
| MedGemma-4B hybrid 0.020 | 600 | view | 3 | 31 | 0.68226 | -1.2036e-13 | 57.494 | -1.9923 | 2.6954 | 1 |
| MedGemma-4B hybrid 0.040 | 250 | joint | 12 | 22 | -5.7122 | -1.3158e-08 | 78.551 | -6.9763 | 2.1525 | 1 |
| MedGemma-4B hybrid 0.040 | 250 | view | 12 | 22 | -5.6739 | -1.3245e-08 | 78.473 | -6.9368 | 2.1516 | 1 |
| MedGemma-4B hybrid 0.040 | 600 | joint | 14 | 20 | -7.4163 | -3.0192e-16 | 97.932 | -7.7235 | 0.16323 | 1 |
| MedGemma-4B hybrid 0.040 | 600 | view | 14 | 20 | -7.453 | -3.0224e-16 | 97.940 | -7.7613 | 0.16331 | 1 |
| Qwen3.5-9B direct 0.045 | 250 | joint | 32 | 2 | -0.81893 | 0.00067787 | 93.949 | -0.86368 | 0.057249 | 1 |
| Qwen3.5-9B direct 0.045 | 250 | view | 32 | 2 | -0.81911 | 0.0006738 | 93.946 | -0.86387 | 0.057283 | 1 |
| Qwen3.5-9B direct 0.045 | 600 | joint | 33 | 1 | -0.049147 | 1.3072e-06 | 99.875 | -0.050662 | 6.3467e-05 | 1 |
| Qwen3.5-9B direct 0.045 | 600 | view | 32 | 2 | -0.048431 | 1.1126e-06 | 99.918 | -0.049908 | 4.0694e-05 | 1 |

The view path combines separately computed gradients. The joint path differentiates the complete losses. Each original source, the exploratory analysis and two full CPU passes are bound in STATE.json. No checkpoint was selected or changed.

| Result or guard | SHA-256 |
| --- | --- |
| MedGemma-4B hybrid 0.020 | b49da521c95baa540e801770d4234132265dc4288ddb7cb51af9e4ee6fe63b08 |
| influence_mg4_anchor_hybrid_g020 | dece5630a636096d0ca2897ed121374dbd101c9c909044b73e3d33de45910e0d |
| influence_mg4_anchor_hybrid_g020_verify | c39991af27a0226f2c0c9bb8a0275613661edc326bc7262807209686caa49e5d |
| MedGemma-4B hybrid 0.040 | bebfb18ccebb16c8ff85e7521b9055bb3300afde0376ffeb4b7c62c5a346fe8f |
| influence_mg4_anchor_hybrid_g040 | 8da9b048cb6b3cc34ea31da11016fb766b9f445259420bb254f6b4d82a4c0fbb |
| influence_mg4_anchor_hybrid_g040_verify | 6931bc271a538d3755145f53a663aa4fbe6320f69c3e403009c50648ddb05b9d |
| Qwen3.5-9B direct 0.045 | 4109e0ad45f104187cdfb56da4bce92fb7d74fee95796eca53707a18c1084c87 |
| influence_q9_anchor_direct_g045 | b78f06eb444dd3e8a70464012a6514674d9f1fe5c1f45a805853bbf3532c89b4 |
| influence_q9_anchor_direct_g045_verify | a6ac5c45cb5cd5e9d88d3594922ad6f4fd85593417b12592bc45447e99e43c70 |
| Analysis | 02f7894747babdc47045e749cc7b9664cbc3967d1beafc639872b25a86e0e573 |

## Repeat the diagnosis context scores on different devices for q9_anchor_direct_g045 · 2026-12-24T18:16:02Z

For q9_anchor_direct_g045, repeating the training diagnosis replay on different physical devices changed 0 of 3696 stored option or target scores. The maximum absolute difference was 0 nats. We observed 0 changes to the set of highest-scoring candidates and 0 score crossings of 2 nats. Exactly 6 of six repeated output files were byte-identical.

This supplementary check followed the initial context comparison. It used the same fixed training rollouts, scoring code, frozen LoRA tensors and cached intact image features. Each worker was reassigned to a different released card during the last clinical shard. The joint workers scored five answer labels per available context. Single workers scored the target alone. Repeated draws are counted in the stored scores. The threshold count here includes all scored options, whereas the training cap applies only to the intact target. Reproducibility with this device pool says nothing about sampling variance, generalization or the effect of changing precision. No training or selection used this check.

| Step | Batch | First device | Repeat device | Scores | Different | Maximum absolute difference | Crossings | Top set changes | Identical file |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 250 | joint | 0 | 4 | 1120 | 0 | 0 | 0 | 0 | 1 |
| 250 | single | 1 | 5 | 224 | 0 | 0 | 0 | — | 1 |
| 251 | joint | 3 | 6 | 1120 | 0 | 0 | 0 | 0 | 1 |
| 251 | single | 4 | 0 | 224 | 0 | 0 | 0 | — | 1 |
| 400 | joint | 5 | 1 | 840 | 0 | 0 | 0 | 0 | 1 |
| 400 | single | 6 | 3 | 168 | 0 | 0 | 0 | — | 1 |

| Audit receipt or guard | SHA-256 |
| --- | --- |
| Design | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Original summary | d38684b2836d35fd4f65aa55e71c274eba55813fba4c93fbbe32944a641b87ff |
| Repeat program | 21111695f3b677f95c4987eeecf46ac1211eb6d3d8930b29bcd6d7dfcb6a9e65 |
| q9_anchor_direct_g045_250_joint | e4494b93ceb7a1830ee76c2918573951294363542d3787f9fb624e4c5bd1be23 |
| q9_anchor_direct_g045_250_single | 7d7c1efa3b712382f406578b5a32ceaf79d3104f7517688f978516160feea13b |
| q9_anchor_direct_g045_251_joint | c36c38bc2ee2cad701f598a0052aeb2ba3eb09be0d13c21c090927677dd90082 |
| q9_anchor_direct_g045_251_single | 188b09d0d0cd6c98ad0db576acf1bd8ad831ebbd1d73dfd4d41671161bcf14df |
| q9_anchor_direct_g045_400_joint | a9a171f5d9d5f758e74a324b08765a91eba24f8533115aadfcb482b0f49085c0 |
| q9_anchor_direct_g045_400_single | 0cdda2060b6d964ae7c350b1fd63742a00e347339cd8f6eb13d768c564c04aee |
| dx_repeat_q9_anchor_direct_g045_250_joint | fdae02e9bd2ffff406e2a6a224b02a3c83aa9c5c0c156e3b2db9844f67a4e0b6 |
| dx_repeat_q9_anchor_direct_g045_250_single | 4b07ed7b532285156bfa5c1c0c4238d01846284a1876e5ee47d96caa6021b898 |
| dx_repeat_q9_anchor_direct_g045_251_joint | 7433bbbc988ff7eb7ea6d402b9e173a80339f639a378ffb651c4734d599fcb0c |
| dx_repeat_q9_anchor_direct_g045_251_single | 2f070393c6368759bb966482158236f043839370620b1b493bfca518293d7258 |
| dx_repeat_q9_anchor_direct_g045_400_joint | ff758f5ace8ee8f4bb02ce7d08e62782e3f676258c51bf67904d0f0613e91fc5 |
| dx_repeat_q9_anchor_direct_g045_400_single | 193eaa9ff75c340af137ec4c1012099c250eb8a02ee741351f779580f53c66ee |

## Verify first answers for q9_anchor_direct_g045 · 2026-12-24T18:18:23Z

Qwen3.5-9B with CausalDDx-Anchor-direct-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 928 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 158 | 50.38 | 19.54 | 21.22 | 8.91 | — | — |
| Derm7pt | structured | 395 | 0 | 75.70 | 55.24 | 55.36 | 64.36 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.70 | 55.24 | 55.36 | 64.36 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.88 | — | 54.64 | — | 91.09 | 60.40 |
| Derm7pt checklist | structured | 2765 | 0 | 81.88 | — | 51.46 | — | 92.26 | 58.83 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.88 | — | 51.46 | — | 92.26 | 58.83 |
| SkinCon | raw | 31008 | 0 | 92.72 | — | 31.56 | — | 93.22 | 60.27 |
| SkinCon | structured | 31008 | 0 | 93.35 | — | 33.41 | — | 93.96 | 62.15 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.35 | — | 33.41 | — | 93.96 | 62.15 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 659 | 3.33 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| DDI | raw | 656 | 30 | 58.08 | 61.24 | 57.21 | 67.84 | — | — |
| DDI V–VI | raw | 207 | 19 | 53.62 | 52.36 | 51.39 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 63.11 | 64.64 | 60.03 | 67.84 | — | — |
| DDI V–VI | structured | 207 | 0 | 61.84 | 59.16 | 55.89 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 63.11 | 64.64 | 60.03 | 67.84 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 61.84 | 59.16 | 55.89 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 81 | 76.00 | 76.00 | 76.89 | 68.40 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.83 | 77.83 | 77.70 | 70.13 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.83 | 77.83 | 77.70 | 70.13 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63. Prediction set 8b65c30c6b9f22b6c0707f0210a5b0e3cf5c4f20f833164418fb6c8f636ded63. Clinical replay 95d08a5e447179bbb2db4c7e5d28b7db548247da3d8563312259ba021c2ed9d9.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | d3f056de0a58067993f2f62b67bb2f82efc251dfdda8ea332cb328de0df345b4 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | e6f4c38e469f673c2db3b45934c48de564046e357dd75767408b08e7b430c7ff | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | f1db0f104c985ae56fe1a0ee94e4fb1d7dc95a33c9b0283c38fad3d6679a2f0b | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 399a4ab3450af9c76ab0c600d70f4ff2abb5e73a84aba52f54d5b1f7302b48ef | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 5e6a460f7749cbc398cee3aa3fa94820dae56db921ccc537da67d5243905b69f | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 918a1d8097351ca5e1d6b47e4a876054eb63bbd04f65d61430eee27cba4c59c8 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | e30b4be5375a0a733f191736624e886a64170a48632d633dd49214272fc35bab | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_anchor_hybrid_g045 · 2026-12-24T18:18:49Z

The 70-hour guard registered q9_anchor_hybrid_g045 at 2026-12-24T18:18:47.431229+00:00 with registered training source 459f3393571630aebbd07b0e886caa04105ada86. The launch revision is 459f3393571630aebbd07b0e886caa04105ada86. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 250, then 0.045 from 251 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for q9_anchor_direct_g045 · 2026-12-24T18:19:13Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 a133dd6115703b1ecd32f519d6cd5e41dd027be56814c8c51b4aa2a46536a81b.

### Qwen CausalDDx in-domain direct 0.045 minus Qwen Outcome-GRPO

Internal IDs `q9_anchor_direct_g045` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 74.94 | +0.76 [-1.01, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 57.20 | -1.96 [-6.76, +2.34] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 55.76 | -0.39 [-4.29, +2.91] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 61.98 | -3.14 [-5.49, -1.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 89.21 | +3.05 [+2.08, +4.02] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 62.85 | -0.69 [-1.25, -0.12] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 94.42 | -0.46 [-0.57, -0.34] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 65.59 | -0.55 [-1.08, -0.02] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.58 | -0.37 [-0.50, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.28 | +1.63 [-1.69, +5.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.44 | -0.75 [-0.98, -0.53] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 63.11 | 61.74 | +1.37 [-1.07, +3.81] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.85 | -0.21 [-3.09, +2.72] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 71.35 | -3.51 [-8.54, +1.54] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 59.04 | +0.12 [-6.20, +6.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.91, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 77.67 | +0.17 [-0.77, +1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 77.67 | +0.17 [-0.75, +1.10] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 70.20 | -0.07 [-1.53, +1.40] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 50.38 | 21.27 | +29.11 [+25.32, +32.91] |
| Derm7pt | BAcc | 395 | 395 | 19.54 | 9.56 | +9.99 [+8.14, +11.67] |
| Derm7pt | Macro F1 | 395 | 395 | 21.22 | 14.98 | +6.24 [+3.64, +8.60] |
| Derm7pt | Sensitivity | 395 | 395 | 8.91 | 9.90 | -0.99 [-4.95, +1.98] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.40 | 61.95 | -1.56 [-3.80, +0.62] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 88.00 | +3.10 [+2.17, +4.08] |
| SkinCon | Positive F1 | 31008 | 644 | 60.27 | 62.00 | -1.72 [-2.28, -1.15] |
| SkinCon | Specificity | 31008 | 644 | 93.22 | 94.04 | -0.81 [-0.94, -0.69] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 64.91 | -1.49 [-2.02, -0.95] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 93.25 | -0.70 [-0.84, -0.58] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.90 | 28.04 | +0.86 [-2.00, +3.94] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.69 | 96.90 | -1.21 [-1.51, -0.92] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 5.28 | -1.94 [-3.06, -0.97] |
| DDI | Acc | 656 | 656 | 58.08 | 58.54 | -0.46 [-2.44, +1.52] |
| DDI | BAcc | 656 | 656 | 61.24 | 62.49 | -1.26 [-3.66, +1.03] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 70.76 | -2.92 [-7.14, +1.12] |
| DDI-V-VI | Acc | 207 | 207 | 53.62 | 54.59 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 52.36 | 54.44 | -2.08 [-7.57, +3.28] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.55, +5.56] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 75.63 | +0.37 [-0.50, +1.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 75.63 | +0.37 [-0.52, +1.23] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.40 | 67.20 | +1.20 [-0.13, +2.56] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 74.94 | +0.76 [-1.01, +2.53] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 57.20 | -1.96 [-6.76, +2.34] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 55.59 | -0.23 [-4.13, +3.07] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 60.40 | +3.96 [+0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 61.98 | -3.14 [-5.49, -1.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 89.21 | +3.05 [+2.08, +4.02] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 62.85 | -0.69 [-1.25, -0.12] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 94.42 | -0.46 [-0.57, -0.34] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 65.59 | -0.55 [-1.08, -0.02] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.58 | -0.37 [-0.50, -0.25] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.28 | +1.63 [-1.69, +5.11] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 97.44 | -0.75 [-0.98, -0.53] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 63.11 | 61.74 | +1.37 [-1.07, +3.81] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.85 | -0.21 [-3.09, +2.72] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 71.35 | -3.51 [-8.54, +1.54] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 59.42 | +2.42 [-2.42, +7.25] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 59.04 | +0.12 [-6.20, +6.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-15.91, +7.32] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 77.67 | +0.17 [-0.77, +1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 77.67 | +0.17 [-0.75, +1.10] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 70.20 | -0.07 [-1.53, +1.40] |

### Qwen CausalDDx in-domain direct 0.045 minus Qwen CausalDDx-GRPO-only (ontology)

Internal IDs `q9_anchor_direct_g045` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 75.95 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 61.58 | -6.34 [-11.33, -1.90] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 58.61 | -3.25 [-7.23, +0.15] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 58.00 | +0.83 [-0.79, +2.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 93.90 | -1.65 [-2.39, -0.93] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 64.52 | -2.37 [-3.12, -1.61] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 95.30 | -1.33 [-1.48, -1.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 67.13 | -2.09 [-2.79, -1.39] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.50 | -1.29 [-1.45, -1.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.57 | +1.34 [-2.79, +5.68] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 98.17 | -1.48 [-1.80, -1.18] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.42, +1.11] |
| DDI | Acc | 656 | 656 | 63.11 | 58.99 | +4.12 [+1.98, +6.25] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.13 | +0.51 [-1.93, +2.90] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 74.85 | -7.02 [-11.36, -2.99] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.97 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 61.01 | -1.85 [-7.36, +3.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.73, -4.17] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 78.87 | -1.03 [-1.80, -0.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 78.87 | -1.03 [-1.78, -0.29] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 74.53 | -4.40 [-5.62, -3.24] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 50.38 | 29.11 | +21.27 [+16.96, +25.57] |
| Derm7pt | BAcc | 395 | 395 | 19.54 | 15.02 | +4.52 [+1.85, +6.99] |
| Derm7pt | Macro F1 | 395 | 395 | 21.22 | 22.31 | -1.10 [-4.76, +2.50] |
| Derm7pt | Sensitivity | 395 | 395 | 8.91 | 26.73 | -17.82 [-25.74, -10.89] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.40 | 57.67 | +2.72 [+0.76, +4.81] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 92.98 | -1.89 [-2.65, -1.15] |
| SkinCon | Positive F1 | 31008 | 644 | 60.27 | 64.15 | -3.88 [-4.62, -3.13] |
| SkinCon | Specificity | 31008 | 644 | 93.22 | 94.99 | -1.77 [-1.94, -1.61] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 66.81 | -3.38 [-4.10, -2.67] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 94.23 | -1.69 [-1.87, -1.51] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.90 | 30.27 | -1.37 [-5.08, +2.48] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.69 | 97.76 | -2.07 [-2.46, -1.69] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 3.47 | -0.14 [-0.69, +0.28] |
| DDI | Acc | 656 | 656 | 58.08 | 52.90 | +5.18 [+3.05, +7.32] |
| DDI | BAcc | 656 | 656 | 61.24 | 58.30 | +2.94 [+0.74, +5.08] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-5.24, +1.70] |
| DDI-V-VI | Acc | 207 | 207 | 53.62 | 46.86 | +6.76 [+2.42, +11.12] |
| DDI-V-VI | BAcc | 207 | 207 | 52.36 | 49.41 | +2.95 [-2.70, +8.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.71] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 74.07 | +1.93 [+1.10, +2.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 74.07 | +1.93 [+1.10, +2.77] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.40 | 68.13 | +0.27 [-1.04, +1.56] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 75.95 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 61.58 | -6.34 [-11.33, -1.90] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 58.61 | -3.25 [-7.23, +0.15] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 67.33 | -2.97 [-6.93, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 58.00 | +0.83 [-0.79, +2.47] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 93.90 | -1.65 [-2.39, -0.93] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 64.52 | -2.37 [-3.12, -1.61] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 95.30 | -1.33 [-1.48, -1.20] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 67.13 | -2.09 [-2.79, -1.39] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 94.50 | -1.29 [-1.45, -1.14] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.57 | +1.34 [-2.79, +5.68] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 98.17 | -1.48 [-1.80, -1.18] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.42, +1.11] |
| DDI | Acc | 656 | 656 | 63.11 | 58.99 | +4.12 [+1.98, +6.25] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.13 | +0.51 [-1.93, +2.90] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 74.85 | -7.02 [-11.36, -2.99] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 57.97 | +3.86 [-0.48, +8.21] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 61.01 | -1.85 [-7.36, +3.07] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.73, -4.17] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 78.87 | -1.03 [-1.80, -0.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 78.87 | -1.03 [-1.78, -0.29] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 74.53 | -4.40 [-5.62, -3.24] |

### Qwen CausalDDx in-domain direct 0.045 minus Qwen CausalDDx v1

Internal IDs `q9_anchor_direct_g045` and `q9_cfbind_g045_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 72.15 | +3.54 [+0.51, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 63.00 | -7.75 [-13.59, -2.12] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 57.67 | -2.31 [-7.98, +2.58] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 63.37 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 59.85 | -1.02 [-2.41, +0.30] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 92.35 | -0.10 [-0.73, +0.52] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 62.08 | +0.08 [-0.35, +0.51] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 94.11 | -0.14 [-0.24, -0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 64.98 | +0.06 [-0.38, +0.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.35 | -0.15 [-0.25, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.97 | +0.95 [-0.57, +2.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 96.83 | -0.14 [-0.30, +0.02] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-1.94, +0.28] |
| DDI | Acc | 656 | 656 | 63.11 | 62.65 | +0.46 [-1.37, +2.29] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.90 | -0.26 [-2.64, +2.02] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-5.98, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 61.35 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 58.84 | +0.31 [-4.18, +4.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 77.90 | -0.07 [-0.83, +0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 77.90 | -0.07 [-0.84, +0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 70.53 | -0.40 [-1.65, +0.85] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 50.38 | 48.35 | +2.03 [-2.03, +6.08] |
| Derm7pt | BAcc | 395 | 395 | 19.54 | 32.34 | -12.79 [-16.96, -8.77] |
| Derm7pt | Macro F1 | 395 | 395 | 21.22 | 32.26 | -11.05 [-15.85, -6.68] |
| Derm7pt | Sensitivity | 395 | 395 | 8.91 | 30.69 | -21.78 [-29.70, -13.86] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 60.40 | 61.38 | -0.98 [-2.49, +0.46] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.09 | 89.45 | +1.65 [+1.02, +2.31] |
| SkinCon | Positive F1 | 31008 | 644 | 60.27 | 60.22 | +0.05 [-0.33, +0.44] |
| SkinCon | Specificity | 31008 | 644 | 93.22 | 93.15 | +0.07 [-0.03, +0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.43 | 63.29 | +0.14 [-0.27, +0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.54 | 92.45 | +0.09 [-0.03, +0.21] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.90 | 29.83 | -0.93 [-2.57, +0.53] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.69 | 95.67 | +0.02 [-0.14, +0.19] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.76 | +0.90 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 3.33 | 7.36 | -4.03 [-5.56, -2.64] |
| DDI | Acc | 656 | 656 | 58.08 | 50.91 | +7.16 [+4.73, +9.76] |
| DDI | BAcc | 656 | 656 | 61.24 | 56.39 | +4.85 [+2.59, +7.12] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 67.84 | +0.00 [-3.25, +3.27] |
| DDI-V-VI | Acc | 207 | 207 | 53.62 | 39.13 | +14.49 [+9.18, +19.81] |
| DDI-V-VI | BAcc | 207 | 207 | 52.36 | 41.47 | +10.89 [+6.70, +15.44] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 45.83 | +4.17 [+0.00, +10.64] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.00 | 68.43 | +7.57 [+6.43, +8.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.00 | 68.43 | +7.57 [+6.43, +8.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.40 | 60.40 | +8.00 [+6.39, +9.64] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.70 | 72.15 | +3.54 [+0.51, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 55.24 | 63.00 | -7.75 [-13.59, -2.12] |
| Derm7pt | Macro F1 | 395 | 395 | 55.36 | 57.67 | -2.31 [-7.98, +2.58] |
| Derm7pt | Sensitivity | 395 | 395 | 64.36 | 63.37 | +0.99 [-4.95, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.83 | 59.85 | -1.02 [-2.41, +0.30] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.26 | 92.35 | -0.10 [-0.73, +0.52] |
| SkinCon | Positive F1 | 31008 | 644 | 62.15 | 62.08 | +0.08 [-0.35, +0.51] |
| SkinCon | Specificity | 31008 | 644 | 93.96 | 94.11 | -0.14 [-0.24, -0.06] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 64.98 | +0.06 [-0.38, +0.50] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.21 | 93.35 | -0.15 [-0.25, -0.04] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.91 | 28.97 | +0.95 [-0.57, +2.72] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.69 | 96.83 | -0.14 [-0.30, +0.02] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-1.94, +0.28] |
| DDI | Acc | 656 | 656 | 63.11 | 62.65 | +0.46 [-1.37, +2.29] |
| DDI | BAcc | 656 | 656 | 64.64 | 64.90 | -0.26 [-2.64, +2.02] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-5.98, +2.31] |
| DDI-V-VI | Acc | 207 | 207 | 61.84 | 61.35 | +0.48 [-2.90, +3.86] |
| DDI-V-VI | BAcc | 207 | 207 | 59.16 | 58.84 | +0.31 [-4.18, +4.88] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-8.33, +8.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.83 | 77.90 | -0.07 [-0.83, +0.70] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.83 | 77.90 | -0.07 [-0.84, +0.70] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 70.13 | 70.53 | -0.40 [-1.65, +0.85] |

## q9_anchor_hybrid_g045 step=3 elapsed=0.060h · 2026-12-24T18:23:22Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.12%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,322 tokens. Mean update time was 21.08 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 79f3401f431bfaee11e36e24621a08f11a604be37958928e5735367ad0aaf3af. Snapshot 079b796d138be38afeab8d92a3257af834956ae6eec746298bbdef1eb8fc1190 across 17 files. Audit a87a7a44ee84fb7295a615949da5f38b81f0976a936485225d6e40c0979380e8. Signed rank receipts a6d016102bc30bfcf46c772ec3ad670b68fbc7110fbdf617fb9457523a2442d3.

The independent receipt calculation verified 1,266 directed observations, 0 repeated observations, 47 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 4.79217e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Fix cross-study comparisons on screened development cases · 2026-12-24T18:31:01Z

The screened development cases support direct paired comparisons between the fixed TASK-026 and TASK-027 policies. This supplement uses only completed development archives and commits the comparisons before either new development audit is scored. Training, clinical reporting and the champion decision remain separate.

CausalDDx-GRPO-only uses the full outcome reward and finding-mediated process RL without counterfactual visual binding. The three controls are Outcome-GRPO, Occlusion-VPMI-GRPO and CausalDDx-GRPO-only (ontology). Each backbone uses its own fixed order. MedGemma-4B compares hybrid 0.020, hybrid 0.040, then first mention 0.025. Qwen3.5-9B compares direct 0.045, hybrid 0.045, then first mention 0.045. Compare every candidate with all three controls and each later candidate with every earlier candidate. All policies use step 600. No cross-backbone subtraction, endpoint pooling, significance ranking, automatic promotion or parameter search is planned. The first-mention comparisons include curriculum changes and, for MedGemma, a different process weight. They measure whole policies.

| Release | Policies | Fixed pairs | Point estimates | Differences |
| --- | ---: | ---: | ---: | ---: |
| TASK-026 | 10 | 14 | 160 | 224 |
| TASK-027 cumulative | 12 | 24 | 192 | 384 |

Require a matching screen, identical prompts, identical reference policies and byte-identical control files across studies. Keep all 573 screened development cases, including the five lesions with one repeated view. Show a second analysis on the 176 distinct-view lesions. For diagnosis report Acc, BAcc, Macro-F1 and melanoma sensitivity, with gains and losses in correct calls for Acc and melanoma sensitivity. For the seven-question Derm7pt checklist, SkinCon seen findings and IU-Xray report Pos. F1 and Neg. Spec. Invalid answers count as errors. The 1,840 questions per policy come from a previously used development fold. SkinCon unseen findings and external populations are outside its scope.

Use 10,000 paired draws, seed 2027. Stratify by diagnosis, carry all seven criteria of each lesion together, and share draw indices with the diagnosis panel. The single-question finding datasets use polarity strata. Report marginal 95% percentile intervals without multiplicity adjustment. For an independent check, replay every draw with case-level confusion counts, scikit-learn point estimates and sorted quantiles.

Two code environments reproduced the same validation digest on 22,080 sealed TASK-025 development responses. The rehearsal recovered all 216 historical estimates and intervals and checked 576 estimates and differences. Maximum per-draw error was 4.44e-16. Maximum absolute discrepancy in summaries was 2.22e-15. All 12 regression tests passed. No TASK-026 or TASK-027 development responses were opened in this rehearsal.

Plan c86652c77b62fde134b93561a331926132d2fada0c4d3d24596a5182b882305c. Analysis branch analysis/task027-development-pairs at d23a080891af85e47b17d45a035f1ce1780b64e4. Rehearsal c327d7ade0d4364266c68faaa8c733065d68df0d37e07e26aa2d5a4308b2a0b4. Development mask 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. Projection 18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940.

## q9_anchor_hybrid_g045 step=103 elapsed=0.534h · 2026-12-24T18:51:36Z

Verified 103 optimizer updates and 26,368 sampled responses. Mean training accuracy was 79.66%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,568,604 tokens. Mean update time was 17.17 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2224380e3302e1ce1e397632a225c0e6fe9df0ef9396de55372688d23aa2e437. Adapter 3ad0f65b91d0feca72db774c12383b27f5e0502df98d4824397c79e94ffe9bd4. Snapshot 9f1113b23023664046c8d806af9db2c2925ee306a99614851e23491189476e9b across 17 files. Audit e3a12c10e87ef85befa61becd873a38600f9548fb9dd2cac2a46d7956a124a48. Signed rank receipts 82efc44f4957727da7c22e3de134212f263f958f3dfe5b56ccd25151a7009fd9.

The independent receipt calculation verified 42,372 directed observations, 3 repeated observations, 1,220 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0127569. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 103 was 0.000. The first 103 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Check how repeated training lesions affect the MedGemma comparison · 2026-12-24T19:02:17Z

In the exploratory MedGemma-4B training comparison, Hybrid 0.040 minus Hybrid 0.020, the change in the fraction of correct responses was -3.26 [-5.20, -1.25] percentage points when pooling all sampled responses and +0.44 [-1.33, +2.32] points when weighting lesions equally. The second interval includes zero. These are training observations from changing policies, with no use for checkpoint selection or clinical ranking.

The same 341 Derm7pt lesions supply 1,400 diagnosis prompts at steps 251–600 in each run. Each appearance has eight sampled responses. A lesion appears between one and eleven times. The 29 lesions in the other class and 14 seborrheic keratoses account for 43 of 341 lesions and 2,720 of 11,200 responses. Both classes had lower training correctness in the higher-weight run. This distribution gives those classes more influence on a pooled comparison.

| Class | Lesions | Responses per policy | Pooled change (pp) | Equal-lesion change (pp) |
| --- | --- | --- | --- | --- |
| basal cell carcinoma | 19 | 1304 | +3.91 | +4.09 |
| melanoma | 80 | 2824 | +2.69 | +2.82 |
| nevus | 199 | 4352 | +3.61 | +4.23 |
| other | 29 | 1656 | -22.95 | -22.24 |
| seborrheic keratosis | 14 | 1064 | -25.28 | -24.90 |

The signed training window uses the same steps and prompt order across both tasks after all warmups. It excludes earlier active steps of TASK-027. For each backbone compare the second TASK-026 policy with the first. Then compare the TASK-027 policy with each. Recipes differ in several ways, including the warmup and the MedGemma process weight. Each contrast describes whole policy trajectories with one seed. A prompt can generate different answers under different policies.

Keep all scheduled responses for correctness, assigned pairs, pairs with intact NLL at most 2, responses with repeated concepts and responses with both signs among distinct first mentions. For the second table restrict both sides to lesions with a pair under each policy. Each side keeps its own assigned responses on those lesions. Show support and denominators. Compare absent citations, citation fallback, intact NLL, intact cap, both caps and high probability on all three views. Weight either each observation or each lesion equally. Use 10,000 paired lesion draws stratified by diagnosis, seed 2027. The marginal percentile 95% intervals quantify case composition at fixed training traces. They omit training-seed variability and temporal dependence. Report class-specific points without intervals.

A rehearsal on both completed MedGemma runs and Qwen direct rechecked 7,200 rank receipts and the previous diagnosis cap summaries. An initial check disallowed every Derm1M citation proposal. The reader can propose a citation without a placebo. The corrected check requires zero placebo options, no compared scores and no intervention for every such proposal. Independently derived counts agreed exactly. The maximum resampling discrepancy was 2.98e-13. All 11 regression tests passed. No learning updates, stopping conditions, evaluation rules or leaderboard rows changed.

Design ee8dae3ee223accf728f5614dbd47070df4a01aef854d67b23db77b8de3e43fb. Rehearsal 1c4f5e7bc282d1e0d49405636415c49306582110370c388992a73120daf1030e. Code at analysis/task027-training-cases a40f647c8ae990c2f1155e230f4371aa6127d917.

## q9_anchor_hybrid_g045 step=200 elapsed=0.988h · 2026-12-24T19:18:58Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.20%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,051,612 tokens. Mean update time was 17.00 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter fde3f5d2e3b91fb0604e878358cf22ffe29daf77c48d1027ce0e6fd576757670. Snapshot ae10f27a0d16a6787dd30aa0fbbeeb49458eb26c31f6cbebffff2997ae3a83f2 across 17 files. Audit 9f4125b662e2396794a9481a719009291214d7e904c18b23446b4ee333a3aed5. Signed rank receipts e496d5d332f48da7b939e023c0db2a54f73ee3dc0b77abdc702282ba1b747330.

The independent receipt calculation verified 82,275 directed observations, 10 repeated observations, 1,880 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0264639. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Replay both process weights on the same training mentions (initial) · 2026-12-24T19:26:07Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining.

mg4_anchor_hybrid_g020 (training weight 0.250) had 170 repeated mentions. With the same outcomes and claims, 25 had positive combined advantage at 0.250 and 33 at 0.125. Among 11,595 contradicted first mentions, 105 gained a positive sign and 0 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,425.

mg4_anchor_hybrid_g040 (training weight 0.250) had 95 repeated mentions. With the same outcomes and claims, 18 had positive combined advantage at 0.250 and 20 at 0.125. Among 12,000 contradicted first mentions, 115 gained a positive sign and 0 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,416.

q9_anchor_direct_g045 (training weight 0.250) had 39 repeated mentions. With the same outcomes and claims, 2 had positive combined advantage at 0.250 and 2 at 0.125. Among 9,321 contradicted first mentions, 28 gained a positive sign and 32 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,035.

Each of the 19,200 groups per policy contains eight responses. We reconstructed the gated, standardized terminal reward and added the local score times the process weight divided by the group population standard deviation of all process scores plus 0.25. At each mention we used one isolated position and checked one position outside the spans. Repeated concepts incur a local penalty of −0.5 irrespective of polarity. The terminal gate depends on unweighted scores. Halving the process term reduces both positive and negative local contributions while leaving that gate fixed.

Labels come only from explicit training annotations. First true and first false refer to agreement and contradiction respectively. Missing labels stay separate, including all Derm1M observations. Repeats form a separate category even when a binary annotation exists. Counts use mentions as the unit without token-length weighting. Positive local counts use strict positivity. Combined and terminal values within 1e−8 of zero count as neutral. Gain and loss track changes in positivity from 0.250 to 0.125 on the identical mention. The two penalty columns count positive combined values with a strictly negative process term. A positive sign alone does not imply a positive parameter update. These observations cannot establish a result on unseen SkinCon findings.

| Run | Scope | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | All | first true | 92461 | 71897 | 9931 | 71266 | 71816 | 553 | 3 | 2689 | 3242 |
| mg4_anchor_hybrid_g020 | All | first false | 11595 | 1988 | 1496 | 2860 | 2965 | 105 | 0 | 959 | 1064 |
| mg4_anchor_hybrid_g020 | All | repeated | 170 | 0 | 35 | 25 | 33 | 8 | 0 | 25 | 33 |
| mg4_anchor_hybrid_g020 | All | missing | 161161 | 116279 | 23022 | 107120 | 106719 | 906 | 1307 | 4100 | 5006 |
| mg4_anchor_hybrid_g040 | All | first true | 95426 | 73816 | 9222 | 73319 | 73837 | 521 | 3 | 2666 | 3187 |
| mg4_anchor_hybrid_g040 | All | first false | 12000 | 2018 | 1296 | 2743 | 2858 | 115 | 0 | 798 | 913 |
| mg4_anchor_hybrid_g040 | All | repeated | 95 | 0 | 21 | 18 | 20 | 2 | 0 | 18 | 20 |
| mg4_anchor_hybrid_g040 | All | missing | 157501 | 113161 | 21651 | 104579 | 104139 | 900 | 1340 | 3840 | 4740 |
| q9_anchor_direct_g045 | All | first true | 105661 | 89840 | 5990 | 90122 | 90276 | 206 | 52 | 1602 | 1808 |
| q9_anchor_direct_g045 | All | first false | 9321 | 2124 | 491 | 2352 | 2348 | 28 | 32 | 339 | 367 |
| q9_anchor_direct_g045 | All | repeated | 39 | 0 | 2 | 2 | 2 | 0 | 0 | 2 | 2 |
| q9_anchor_direct_g045 | All | missing | 133343 | 104156 | 16855 | 95488 | 94691 | 487 | 1284 | 2233 | 2720 |

| Run | Training domain | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | SkinCon | first true present | 9008 | 7498 | 484 | 7586 | 7674 | 88 | 0 | 77 | 165 |
| mg4_anchor_hybrid_g020 | SkinCon | first true absent | 18368 | 16580 | 338 | 16737 | 16827 | 90 | 0 | 157 | 247 |
| mg4_anchor_hybrid_g020 | SkinCon | first false present | 930 | 276 | 2 | 267 | 267 | 0 | 0 | 1 | 1 |
| mg4_anchor_hybrid_g020 | SkinCon | first false absent | 495 | 80 | 0 | 80 | 80 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g020 | Derm7pt | first true present | 7568 | 3573 | 1726 | 4333 | 4343 | 13 | 3 | 952 | 965 |
| mg4_anchor_hybrid_g020 | Derm7pt | first true absent | 48126 | 35520 | 7301 | 33877 | 34239 | 362 | 0 | 1496 | 1858 |
| mg4_anchor_hybrid_g020 | Derm7pt | first false present | 4840 | 679 | 911 | 1357 | 1374 | 17 | 0 | 688 | 705 |
| mg4_anchor_hybrid_g020 | Derm7pt | first false absent | 5164 | 929 | 583 | 1132 | 1220 | 88 | 0 | 270 | 358 |
| mg4_anchor_hybrid_g020 | IU-Xray | first true present | 1215 | 856 | 42 | 856 | 856 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g020 | IU-Xray | first true absent | 8176 | 7870 | 40 | 7877 | 7877 | 0 | 0 | 7 | 7 |
| mg4_anchor_hybrid_g020 | IU-Xray | first false present | 55 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g020 | IU-Xray | first false absent | 111 | 24 | 0 | 24 | 24 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | SkinCon | first true present | 9054 | 7497 | 459 | 7572 | 7625 | 53 | 0 | 78 | 131 |
| mg4_anchor_hybrid_g040 | SkinCon | first true absent | 18333 | 16583 | 381 | 16765 | 16849 | 84 | 0 | 175 | 259 |
| mg4_anchor_hybrid_g040 | SkinCon | first false present | 963 | 270 | 0 | 256 | 256 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | SkinCon | first false absent | 453 | 80 | 0 | 80 | 80 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | Derm7pt | first true present | 7670 | 3636 | 1548 | 4364 | 4376 | 15 | 3 | 923 | 938 |
| mg4_anchor_hybrid_g040 | Derm7pt | first true absent | 50939 | 37342 | 6763 | 35853 | 36222 | 369 | 0 | 1483 | 1852 |
| mg4_anchor_hybrid_g040 | Derm7pt | first false present | 4760 | 669 | 674 | 1172 | 1195 | 23 | 0 | 511 | 534 |
| mg4_anchor_hybrid_g040 | Derm7pt | first false absent | 5663 | 975 | 622 | 1211 | 1303 | 92 | 0 | 287 | 379 |
| mg4_anchor_hybrid_g040 | IU-Xray | first true present | 1219 | 856 | 43 | 856 | 856 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | IU-Xray | first true absent | 8211 | 7902 | 28 | 7909 | 7909 | 0 | 0 | 7 | 7 |
| mg4_anchor_hybrid_g040 | IU-Xray | first false present | 52 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | IU-Xray | first false absent | 109 | 24 | 0 | 24 | 24 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | SkinCon | first true present | 9189 | 7851 | 549 | 7917 | 8040 | 123 | 0 | 33 | 156 |
| q9_anchor_direct_g045 | SkinCon | first true absent | 18576 | 17706 | 448 | 18024 | 18024 | 0 | 0 | 295 | 295 |
| q9_anchor_direct_g045 | SkinCon | first false present | 728 | 190 | 0 | 176 | 176 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | SkinCon | first false absent | 307 | 62 | 0 | 48 | 48 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | Derm7pt | first true present | 12456 | 9370 | 1322 | 9342 | 9323 | 33 | 52 | 46 | 79 |
| q9_anchor_direct_g045 | Derm7pt | first true absent | 55921 | 45753 | 3624 | 45673 | 45707 | 34 | 0 | 1222 | 1256 |
| q9_anchor_direct_g045 | Derm7pt | first false present | 1556 | 511 | 99 | 512 | 496 | 16 | 32 | 21 | 37 |
| q9_anchor_direct_g045 | Derm7pt | first false absent | 6649 | 1361 | 392 | 1616 | 1628 | 12 | 0 | 318 | 330 |
| q9_anchor_direct_g045 | IU-Xray | first true present | 1294 | 1128 | 22 | 1134 | 1143 | 9 | 0 | 6 | 15 |
| q9_anchor_direct_g045 | IU-Xray | first true absent | 8225 | 8032 | 25 | 8032 | 8039 | 7 | 0 | 0 | 7 |
| q9_anchor_direct_g045 | IU-Xray | first false present | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | IU-Xray | first false absent | 42 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

| Run | Steps | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | 1–150 | first false present | 1814 | 287 | 367 | 530 | 543 | 13 | 0 | 263 | 276 |
| mg4_anchor_hybrid_g020 | 1–150 | first false absent | 2088 | 266 | 292 | 397 | 454 | 57 | 0 | 153 | 210 |
| mg4_anchor_hybrid_g020 | 1–150 | repeated present | 19 | 0 | 4 | 3 | 4 | 1 | 0 | 3 | 4 |
| mg4_anchor_hybrid_g020 | 1–150 | repeated absent | 37 | 0 | 9 | 4 | 9 | 5 | 0 | 4 | 9 |
| mg4_anchor_hybrid_g020 | 151–250 | first false present | 1063 | 154 | 151 | 283 | 285 | 2 | 0 | 126 | 128 |
| mg4_anchor_hybrid_g020 | 151–250 | first false absent | 984 | 205 | 89 | 238 | 248 | 10 | 0 | 41 | 51 |
| mg4_anchor_hybrid_g020 | 151–250 | repeated present | 20 | 0 | 6 | 5 | 6 | 1 | 0 | 5 | 6 |
| mg4_anchor_hybrid_g020 | 151–250 | repeated absent | 23 | 0 | 3 | 1 | 2 | 1 | 0 | 1 | 2 |
| mg4_anchor_hybrid_g020 | 251–600 | first false present | 2948 | 514 | 395 | 811 | 813 | 2 | 0 | 300 | 302 |
| mg4_anchor_hybrid_g020 | 251–600 | first false absent | 2698 | 562 | 202 | 601 | 622 | 21 | 0 | 76 | 97 |
| mg4_anchor_hybrid_g020 | 251–600 | repeated present | 68 | 0 | 12 | 12 | 12 | 0 | 0 | 12 | 12 |
| mg4_anchor_hybrid_g020 | 251–600 | repeated absent | 3 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | 1–150 | first false present | 1788 | 279 | 327 | 499 | 514 | 15 | 0 | 232 | 247 |
| mg4_anchor_hybrid_g040 | 1–150 | first false absent | 2091 | 258 | 276 | 380 | 431 | 51 | 0 | 144 | 195 |
| mg4_anchor_hybrid_g040 | 1–150 | repeated present | 17 | 0 | 4 | 3 | 4 | 1 | 0 | 3 | 4 |
| mg4_anchor_hybrid_g040 | 1–150 | repeated absent | 4 | 0 | 1 | 0 | 1 | 1 | 0 | 0 | 1 |
| mg4_anchor_hybrid_g040 | 151–250 | first false present | 1148 | 154 | 132 | 261 | 262 | 1 | 0 | 118 | 119 |
| mg4_anchor_hybrid_g040 | 151–250 | first false absent | 1010 | 207 | 101 | 242 | 255 | 13 | 0 | 45 | 58 |
| mg4_anchor_hybrid_g040 | 151–250 | repeated present | 18 | 0 | 6 | 6 | 6 | 0 | 0 | 6 | 6 |
| mg4_anchor_hybrid_g040 | 151–250 | repeated absent | 0 | — | — | — | — | — | — | — | — |
| mg4_anchor_hybrid_g040 | 251–600 | first false present | 2839 | 506 | 215 | 668 | 675 | 7 | 0 | 161 | 168 |
| mg4_anchor_hybrid_g040 | 251–600 | first false absent | 3124 | 614 | 245 | 693 | 721 | 28 | 0 | 98 | 126 |
| mg4_anchor_hybrid_g040 | 251–600 | repeated present | 56 | 0 | 10 | 9 | 9 | 0 | 0 | 9 | 9 |
| mg4_anchor_hybrid_g040 | 251–600 | repeated absent | 0 | — | — | — | — | — | — | — | — |
| q9_anchor_direct_g045 | 1–150 | first false present | 744 | 146 | 83 | 142 | 145 | 14 | 11 | 17 | 31 |
| q9_anchor_direct_g045 | 1–150 | first false absent | 1968 | 347 | 249 | 529 | 539 | 10 | 0 | 220 | 230 |
| q9_anchor_direct_g045 | 1–150 | repeated present | 6 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_anchor_direct_g045 | 1–150 | repeated absent | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | 151–250 | first false present | 280 | 90 | 6 | 86 | 80 | 1 | 7 | 1 | 2 |
| q9_anchor_direct_g045 | 151–250 | first false absent | 1236 | 286 | 55 | 309 | 311 | 2 | 0 | 45 | 47 |
| q9_anchor_direct_g045 | 151–250 | repeated present | 5 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_anchor_direct_g045 | 151–250 | repeated absent | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | 251–600 | first false present | 1299 | 465 | 10 | 460 | 447 | 1 | 14 | 3 | 4 |
| q9_anchor_direct_g045 | 251–600 | first false absent | 3794 | 790 | 88 | 826 | 826 | 0 | 0 | 53 | 53 |
| q9_anchor_direct_g045 | 251–600 | repeated present | 24 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | 251–600 | repeated absent | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The scalar reconstruction and the training implementation agreed on all signs. A first unit fixture averaged decimal outcomes with a different summation order and disagreed at a gate tie. The fixture now uses the training reduction for that marker. The independent scalar comparison retains its own arithmetic. All seven tests passed. Both passes verified all 2,400 rank receipts per policy against the signed training archive. The errors below are maximum absolute discrepancies over the two weights.

| Run | Training weight | Aligned mentions | Max error | Input SHA-256 | Summary SHA-256 |
| --- | --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | 0.25 | 265387 | 5.11e-15 | 2f75873af89b9b2c9f837d31004d66edc343131ce386e9147160c70d3b54a416 | 80f704c4565de740652f7d44ef80abfb4875688325f369bd63701048cdff32de |
| mg4_anchor_hybrid_g040 | 0.25 | 265022 | 8.88e-16 | 39fcee7ea09c630c8c60d47a87a146ebf3b1ba39a38266fee07c1753b5109be0 | fbe9a396683de5a022e8139c0bde2fd11051e1d91afd5e8a4eae5fdbef5bdc76 |
| q9_anchor_direct_g045 | 0.25 | 248364 | 1.78e-15 | 6c5a3d12544c446c6040409e02b188befb8e5422dd114498f5eb638e9e8413f9 | d6340db9f8b960c4ceb079da099b912fa098e9f716809814c4051f8e7eb06e06 |

Code at analysis/task027-process-credit 2f984ebbcf3fa420d02b27e4084ac69dadb48ab8. Design c98df4aacdf2c61029460e37971250cf97ca4f28ba817a95e88a5b60c9b4a606. No changes to training, preset stops, policy selection or clinical records.

## q9_anchor_hybrid_g045 step=250 elapsed=1.215h · 2026-12-24T19:32:31Z

Verified 250 optimizer updates and 64,000 sampled responses. Mean training accuracy was 81.38%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,824,141 tokens. Mean update time was 16.87 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 858bc8c3b5379a3df1263276c89c17f8323cc0a755d125d42532507c4fe1893b. Adapter ddd944fbe5e916b33f9315ad3fa5e1f8abfa8cf9c0cbf98e3da271b677596f94. Snapshot ad73c902956a79a136fd4e7989beb3dced6772d36df21bb85a28b45f5592bda3 across 17 files. Audit 61bba2dbed0849bf48f432fffe1cd06e70823ddbcd6627eb13158ffe9385cae1. Signed rank receipts 0f84cf79d63da7deb2f7e8d78813c0c4b57aba5804c5bf6e79e63abe9c5df8d0.

The independent receipt calculation verified 103,230 directed observations, 12 repeated observations, 2,124 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 observation-conditioned and 0 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0651202. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 250 was 0.000. The first 250 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_anchor_hybrid_g045 step=251 elapsed=1.220h · 2026-12-24T19:33:09Z

Verified 251 optimizer updates and 64,256 sampled responses. Mean training accuracy was 81.40%, with 3 invalid traces and 0 at the token limit. The ranks generated 3,839,896 tokens. Mean update time was 16.86 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order bdf03a675c9a8612d4457e72685d87b93eced73534958ed99995fb282ee7c595. Adapter 88802536f1b4c9b1a27eb2ee14a5cca604f28888c126829416bebb8eccbb4ee1. Snapshot ae81311fe718317f2c3abd9a9eacc7a5a61702d3f404c30ce2a485b5c2b94e5b across 17 files. Audit 18478c033f2fc4f517fb2a87a5a28bb7a7c1b127a4424891b40d453390a5180c. Signed rank receipts 3d07863630fbd05d1f705ed771044ab470af8badd2ba008522741335707a3d60.

The independent receipt calculation verified 103,648 directed observations, 13 repeated observations, 2,127 attenuated responses and 128 cited and placebo comparisons. Positive unscaled contrasts occurred on 106 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000830, mean placebo minus cited log probability 0.003046, active fraction 0.002988, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 32 observation-conditioned and 96 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0651202. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 251 was 0.045. The first 250 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_hybrid_g045 | 1 | 0.045 | 0.004136 | 0.004136 | 0.206342 | 0.208410 | 0.000062 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23034 |
| 251 | 0.045 | 128 | 0.00414 | 0.20841 | 0.00006 | 42.23034 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 64 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Compare all pre-binding training draws on q9 · 2026-12-24T19:33:16Z

We paired all 64,000 warmup draws in q9_anchor_direct_g045 (left) and q9_anchor_hybrid_g045 (right) by update, rank, prompt occurrence and draw. The two inputs matched on all 8,000 ordered prompt occurrences, supervised initialization, recipe stream, seed and code. The auxiliary binding weight was zero throughout. The ordered concept and polarity lists differed for 3,010 draws, including 2,852 where the difference persisted after ignoring order. The correctness flag disagreed for 542 draws. The first difference in ordered signs occurred at update 3 and the first difference in correctness at update 3. Correct responses totalled 52,104 and 52,084, with 3 and 3 format failures respectively.

| Training slice | Draws | Ordered evidence differs | Multiset differs | Scores differ with same evidence | Format differs | Correct flag differs | Left correct only | Right correct only | Any recorded difference |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 64000 | 3010 | 2852 | 3965 | 0 | 542 | 281 | 261 | 7370 |
| Updates 1–1 | 256 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Updates 2–50 | 12544 | 405 | 398 | 588 | 0 | 68 | 28 | 40 | 1069 |
| Updates 51–100 | 12800 | 547 | 528 | 664 | 0 | 116 | 61 | 55 | 1261 |
| Updates 101–150 | 12800 | 696 | 660 | 895 | 0 | 119 | 55 | 64 | 1690 |
| Updates 151–200 | 12800 | 632 | 590 | 681 | 0 | 92 | 54 | 38 | 1383 |
| Updates 201–250 | 12800 | 730 | 676 | 1137 | 0 | 147 | 83 | 64 | 1967 |
| Rank 0 | 16000 | 733 | 696 | 998 | 0 | 128 | 56 | 72 | 1811 |
| Rank 1 | 16000 | 751 | 705 | 955 | 0 | 122 | 59 | 63 | 1797 |
| Rank 2 | 16000 | 770 | 734 | 910 | 0 | 157 | 91 | 66 | 1802 |
| Rank 3 | 16000 | 756 | 717 | 1102 | 0 | 135 | 75 | 60 | 1960 |

A multiset retains repeated concepts and their polarities. The scores column counts changes in the stored score arrays at equal ordered evidence. The other columns can overlap. A match on correctness allows two different wrong diagnoses. The stored records omit generated prose, so this table cannot establish identical text. The pending queues support a separate token-level check at the snapshot boundaries. The observation that trajectories can differ before either arm uses binding limits the attribution of later differences to a single hyperparameter. These are two training runs with a common seed and no held-out score was used.

This exploratory check followed the first MedGemma comparison at step 200. Both passes verified the full ordered receipt digests and produced identical aggregate bytes. Program 166e08db70937da197b335f94a2f51ab4ff38a9b989ce3b590cdf5fc36b6e248. Ordered prompts 2b6f78afceea2cb3e61fb24698d7994cdba34492ed2d8f27f38c005c379eaced. Summary ab1fc2eb94ada38c46f0c76af40a2561ed530e433a4e7f93a9a9230fa0bbbf78.

## q9_anchor_hybrid_g045 step=355 elapsed=1.696h · 2026-12-24T20:01:28Z

Verified 355 optimizer updates and 90,880 sampled responses. Mean training accuracy was 81.83%, with 6 invalid traces and 0 at the token limit. The ranks generated 5,441,767 tokens. Mean update time was 16.75 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cecb7e13bd8c128e7fc35ff7326594069be0aacf842f92633d23c77f2a32c31d. Adapter 5ba8cac92b2b33a18fde8c06c8cd80df678b0c770dc9ce1093b3c1e6d0c40359. Snapshot b0bb17d2f4ce845efd66870ce785641d990ab8edd9170cf52b4ea1a5f814904c across 17 files. Audit 77ba3fbab9be39d6e35d165221de3bd83567c9f5ca64f03dff6210e0ce5d66a4. Signed rank receipts 5c8c1c749074fb0928a099559dc688b4748fba6603a89d26b9a821ce18095fd2.

The independent receipt calculation verified 146,991 directed observations, 17 repeated observations, 2,624 attenuated responses and 12,492 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,987 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.045131, mean placebo minus cited log probability 0.983914, active fraction 0.118171, and mean squared placebo drift 0.057522. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,005 observation-conditioned and 9,487 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0651202. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 355 was 0.045. The first 250 updates had zero interventions. The active phase has 105 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_hybrid_g045 | 105 | 0.045 | 0.025610 | 0.023995 | 0.140589 | 0.152587 | 0.194478 | 0.098 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23034 |
| 251 | 0.045 | 128 | 0.00414 | 0.20841 | 0.00006 | 42.23034 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5983 |
| SkinCon | 4837 |
| IU-Xray | 1672 |

## q9_anchor_hybrid_g045 step=400 elapsed=1.904h · 2026-12-24T20:13:56Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.12%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,139,168 tokens. Mean update time was 16.74 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter b0f951f4527749dde8c10468fd760490452ca1a5465c88597827c441bb7674c0. Snapshot 940fbbed20d383c4f50524665d4bf2634f9b6fec99b45b82049256d4d1553f2a across 17 files. Audit cf31b816ab3801013bd79014293bbcd862eb61a06a358cfb2577b50d142377a8. Signed rank receipts 2d07a0654170f911a2ead71177a1cc0401a396126190df513bfb2435fed59636.

The independent receipt calculation verified 165,948 directed observations, 22 repeated observations, 2,880 attenuated responses and 17,879 cited and placebo comparisons. Positive unscaled contrasts occurred on 15,871 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.054194, mean placebo minus cited log probability 1.365582, active fraction 0.137784, and mean squared placebo drift 0.087225. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 4,323 observation-conditioned and 13,556 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0651202. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.045. The first 250 updates had zero interventions. The active phase has 150 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_hybrid_g045 | 150 | 0.045 | 0.024635 | 0.023365 | 0.132834 | 0.144516 | 0.232600 | 0.092 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23034 |
| 251 | 0.045 | 128 | 0.00414 | 0.20841 | 0.00006 | 42.23034 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 8580 |
| SkinCon | 6908 |
| IU-Xray | 2391 |

## Check the two binding loss caps for q9_anchor_hybrid_g045 through 400 · 2026-12-24T20:14:52Z

At updates 251–400 of q9_anchor_hybrid_g045, the intact negative log likelihood exceeded 2 nats in 8/4323 (0.19%) diagnosis pairs and 8/13556 (0.06%) finding pairs. All three score derivatives of the binding loss were zero for 6/4323 (0.14%) diagnosis pairs and 3/13556 (0.02%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 6 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 17879 | 2299 | 2048 | 0.0241 | 0.0002 | 0.0278 | 16 | 407 | 9 | 9 | 0 |
| Diagnosis | 4323 | 558 | 307 | 0.0372 | 0.0007 | 0.0465 | 8 | 218 | 6 | 6 | 0 |
| Finding | 13556 | 1741 | 1741 | 0.0200 | 0.0002 | 0.0209 | 8 | 189 | 3 | 3 | 0 |
| Observation prefix | 4323 | 558 | 307 | 0.0372 | 0.0007 | 0.0465 | 8 | 218 | 6 | 6 | 0 |
| Direct prefix | 13556 | 1741 | 1741 | 0.0200 | 0.0002 | 0.0209 | 8 | 189 | 3 | 3 | 0 |
| Derm7pt diagnosis | 4323 | 558 | 307 | 0.0372 | 0.0007 | 0.0465 | 8 | 218 | 6 | 6 | 0 |
| Derm7pt finding | 4257 | 566 | 566 | 0.0426 | 0.0007 | 0.0629 | 6 | 53 | 2 | 2 | 0 |
| SkinCon finding | 6908 | 876 | 876 | 0.0124 | 0.0001 | 0.0088 | 2 | 113 | 1 | 1 | 0 |
| IU-Xray finding | 2391 | 299 | 299 | 0.0015 | 0.0001 | 0.0004 | 0 | 23 | 0 | 0 | 0 |
| Formatted | 17879 | 2299 | 2048 | 0.0241 | 0.0002 | 0.0278 | 16 | 407 | 9 | 9 | 0 |
| Derm7pt diagnosis, melanoma | 1048 | 135 | 72 | 0.0204 | 0.0012 | 0.0391 | 0 | 58 | 0 | 0 | 0 |
| Derm7pt diagnosis, basal cell carcinoma | 559 | 70 | 19 | 0.0437 | 0.0136 | 0.0742 | 0 | 12 | 0 | 0 | 0 |
| Derm7pt diagnosis, nevus | 1773 | 226 | 179 | 0.0549 | 0.0001 | 0.0450 | 7 | 107 | 6 | 6 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 403 | 53 | 13 | 0.0197 | 0.0020 | 0.0288 | 0 | 24 | 0 | 0 | 0 |
| Derm7pt diagnosis, other | 540 | 74 | 24 | 0.0177 | 0.0002 | 0.0097 | 1 | 17 | 0 | 0 | 0 |
| Derm7pt finding, absent | 3557 | 454 | 454 | 0.0197 | 0.0004 | 0.0343 | 0 | 15 | 0 | 0 | 0 |
| Derm7pt finding, present | 700 | 112 | 112 | 0.1587 | 0.0144 | 0.5245 | 6 | 38 | 2 | 2 | 0 |
| SkinCon finding, absent | 4633 | 590 | 590 | 0.0111 | 0.0001 | 0.0048 | 2 | 67 | 1 | 1 | 0 |
| SkinCon finding, present | 2275 | 286 | 286 | 0.0150 | 0.0002 | 0.0237 | 0 | 46 | 0 | 0 | 0 |
| IU-Xray finding, absent | 2048 | 256 | 256 | 0.0002 | 0.0001 | 0.0003 | 0 | 13 | 0 | 0 | 0 |
| IU-Xray finding, present | 343 | 43 | 43 | 0.0094 | 0.0000 | 0.0055 | 0 | 10 | 0 | 0 | 0 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1414 | 0.0649 | 6 | 5 | 0 |
| 251-300 | Derm7pt/finding | 1404 | 0.0470 | 4 | 2 | 0 |
| 251-300 | SkinCon/finding | 2294 | 0.0115 | 1 | 0 | 0 |
| 251-300 | IU-Xray/finding | 800 | 0.0012 | 0 | 0 | 0 |
| 301-350 | Derm7pt/disease | 1448 | 0.0283 | 1 | 0 | 0 |
| 301-350 | Derm7pt/finding | 1423 | 0.0369 | 0 | 0 | 0 |
| 301-350 | SkinCon/finding | 2314 | 0.0099 | 0 | 0 | 0 |
| 301-350 | IU-Xray/finding | 792 | 0.0003 | 0 | 0 | 0 |
| 351-400 | Derm7pt/disease | 1461 | 0.0191 | 1 | 1 | 0 |
| 351-400 | Derm7pt/finding | 1430 | 0.0438 | 2 | 0 | 0 |
| 351-400 | SkinCon/finding | 2300 | 0.0158 | 1 | 1 | 0 |
| 351-400 | IU-Xray/finding | 799 | 0.0032 | 0 | 0 | 0 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 5.5511e-17. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input cf31b816ab3801013bd79014293bbcd862eb61a06a358cfb2577b50d142377a8. Slice summary c5d4e9e8ebfbf3db4b60ffee0a9a1a9206ce192970f760fc942b90221654ede8. Autograd summary 882c6632301c9fd04d8e8a6f52a7be1c3287ff5bd7e3d7a69c1b6bd026749448.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_q9_anchor_hybrid_g045_400 | 9d5b805659711ccdd58ac985c33b1c866a8ada72f55fcab25424bce66a59ba46 |
| capgrad_q9_anchor_hybrid_g045_400_verify | 2802c079330a23dd90b66fc28f9cce35b5f87d72624f203b9c29180e36f01632 |
| caps_q9_anchor_hybrid_g045_400 | a5068ed7e8d0cc2bfda4a745eddf77e42412325bb800c6e7f77d95397b810941 |
| caps_q9_anchor_hybrid_g045_400_verify | 75f60b8739ba20c16fad7ded221c31da1b0b737896e86992d075aeb8ddc7c5db |

## q9_anchor_hybrid_g045 step=504 elapsed=2.377h · 2026-12-24T20:42:20Z

Verified 504 optimizer updates and 129,024 sampled responses. Mean training accuracy was 82.51%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,727,892 tokens. Mean update time was 16.65 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order cea77c7807982946590418a3ee6240a2e1272e3463b7706b742a5b076637f294. Adapter ed4f18eb435817a936326ad2bf8f144093f98a8d65c6cb067b8c021b3d70ec96. Snapshot 51021319d400b45f3270418d4de8ca5525afe63fffe6631649f8961be3b5baa2 across 17 files. Audit e241315f82163789e987653c8650b80b69429296ec532c4a5660e5c2b95d6413. Signed rank receipts c5423a8d435bdecda707c959cf7c0880e073c9df18ff217f210d5eb029169482.

The independent receipt calculation verified 208,639 directed observations, 31 repeated observations, 3,347 attenuated responses and 30,461 cited and placebo comparisons. Positive unscaled contrasts occurred on 27,331 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.067009, mean placebo minus cited log probability 2.304252, active fraction 0.165307, and mean squared placebo drift 0.185024. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 7,370 observation-conditioned and 23,091 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0852632. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 504 was 0.045. The first 250 updates had zero interventions. The active phase has 254 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_hybrid_g045 | 254 | 0.045 | 0.021778 | 0.020458 | 0.122734 | 0.132963 | 0.367135 | 0.088 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23034 |
| 251 | 0.045 | 128 | 0.00414 | 0.20841 | 0.00006 | 42.23034 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 14649 |
| SkinCon | 11773 |
| IU-Xray | 4039 |

## q9_anchor_hybrid_g045 step=600 elapsed=2.813h · 2026-12-24T21:08:31Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.84%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,200,445 tokens. Mean update time was 16.60 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5. Snapshot ef3f7883caee2b458c6d77dceb89553bad69ae0abe031d559c82cd1ec1001e78 across 13 files. Audit 3f8228cedfb8191a482d58a50e7211848669251a1f86eec30c41a4a30fa29ca5. Signed rank receipts 9b83d1bc0489f102fec1b966eb28f181797bb8b2e268d2d8fbd98a056d6dc466.

The independent receipt calculation verified 248,198 directed observations, 39 repeated observations, 3,680 attenuated responses and 42,096 cited and placebo comparisons. Positive unscaled contrasts occurred on 38,069 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.073336, mean placebo minus cited log probability 3.063712, active fraction 0.180927, and mean squared placebo drift 0.221829. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 10,219 observation-conditioned and 31,877 direct pairs against the training prompt formats. Joint tokenization scores from the first changed token. The peak sampled KL was 0.0852632. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.045. The first 250 updates had zero interventions. The active phase has 350 updates and 4 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_anchor_hybrid_g045 | 350 | 0.045 | 0.019469 | 0.018116 | 0.116662 | 0.125720 | 0.380279 | 0.083 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 250 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.23034 |
| 251 | 0.045 | 128 | 0.00414 | 0.20841 | 0.00006 | 42.23034 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 20280 |
| SkinCon | 16266 |
| IU-Xray | 5550 |

## Start q9_anchor_hybrid_g045 clinical evaluation · 2026-12-24T21:08:57Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_anchor_hybrid_g045. Adapter SHA-256 is e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5.

## Pin six Qwen development adapters · 2026-12-24T21:09:22Z

Six step-600 adapters are committed under 81f07ff658a84425079782e577eb9026182e6db1f244bd23ede4553ca3cce4f1. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. Two will run new inference. Neither a score nor a prediction determined the roster.

| Policy | Adapter SHA-256 |
| --- | ---: |
| Qwen Outcome-GRPO | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen Occlusion | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| Qwen CausalDDx-GRPO-only | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen CausalDDx v1 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 |
| Qwen CausalDDx in-domain direct 0.045 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 |
| Qwen CausalDDx in-domain hybrid 0.045 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 |

## Replay both process weights on the same training mentions (last) · 2026-12-24T21:11:18Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining.

q9_anchor_hybrid_g045 (training weight 0.250) had 39 repeated mentions. With the same outcomes and claims, 4 had positive combined advantage at 0.250 and 5 at 0.125. Among 9,464 contradicted first mentions, 24 gained a positive sign and 22 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,023.

Each of the 19,200 groups per policy contains eight responses. We reconstructed the gated, standardized terminal reward and added the local score times the process weight divided by the group population standard deviation of all process scores plus 0.25. At each mention we used one isolated position and checked one position outside the spans. Repeated concepts incur a local penalty of −0.5 irrespective of polarity. The terminal gate depends on unweighted scores. Halving the process term reduces both positive and negative local contributions while leaving that gate fixed.

Labels come only from explicit training annotations. First true and first false refer to agreement and contradiction respectively. Missing labels stay separate, including all Derm1M observations. Repeats form a separate category even when a binary annotation exists. Counts use mentions as the unit without token-length weighting. Positive local counts use strict positivity. Combined and terminal values within 1e−8 of zero count as neutral. Gain and loss track changes in positivity from 0.250 to 0.125 on the identical mention. The two penalty columns count positive combined values with a strictly negative process term. A positive sign alone does not imply a positive parameter update. These observations cannot establish a result on unseen SkinCon findings.

| Run | Scope | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_anchor_hybrid_g045 | All | first true | 105537 | 89896 | 6094 | 90345 | 90490 | 183 | 38 | 1680 | 1863 |
| q9_anchor_hybrid_g045 | All | first false | 9464 | 2113 | 525 | 2410 | 2412 | 24 | 22 | 413 | 437 |
| q9_anchor_hybrid_g045 | All | repeated | 39 | 0 | 5 | 4 | 5 | 1 | 0 | 4 | 5 |
| q9_anchor_hybrid_g045 | All | missing | 133158 | 103905 | 16962 | 95274 | 94507 | 489 | 1256 | 2284 | 2773 |

| Run | Training domain | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_anchor_hybrid_g045 | SkinCon | first true present | 9198 | 7847 | 518 | 7909 | 8021 | 112 | 0 | 29 | 141 |
| q9_anchor_hybrid_g045 | SkinCon | first true absent | 18579 | 17702 | 483 | 18036 | 18043 | 7 | 0 | 313 | 320 |
| q9_anchor_hybrid_g045 | SkinCon | first false present | 725 | 190 | 0 | 176 | 176 | 0 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | SkinCon | first false absent | 298 | 62 | 0 | 48 | 48 | 0 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | Derm7pt | first true present | 12466 | 9513 | 1332 | 9483 | 9468 | 23 | 38 | 46 | 69 |
| q9_anchor_hybrid_g045 | Derm7pt | first true absent | 55776 | 45674 | 3707 | 45751 | 45776 | 25 | 0 | 1286 | 1311 |
| q9_anchor_hybrid_g045 | Derm7pt | first false present | 1513 | 495 | 87 | 489 | 483 | 16 | 22 | 21 | 37 |
| q9_anchor_hybrid_g045 | Derm7pt | first false absent | 6846 | 1366 | 438 | 1697 | 1705 | 8 | 0 | 392 | 400 |
| q9_anchor_hybrid_g045 | IU-Xray | first true present | 1293 | 1128 | 29 | 1134 | 1143 | 9 | 0 | 6 | 15 |
| q9_anchor_hybrid_g045 | IU-Xray | first true absent | 8225 | 8032 | 25 | 8032 | 8039 | 7 | 0 | 0 | 7 |
| q9_anchor_hybrid_g045 | IU-Xray | first false present | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | IU-Xray | first false absent | 43 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

| Run | Steps | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_anchor_hybrid_g045 | 1–150 | first false present | 746 | 141 | 66 | 140 | 146 | 14 | 8 | 19 | 33 |
| q9_anchor_hybrid_g045 | 1–150 | first false absent | 1994 | 351 | 258 | 555 | 562 | 7 | 0 | 236 | 243 |
| q9_anchor_hybrid_g045 | 1–150 | repeated present | 6 | 0 | 3 | 2 | 3 | 1 | 0 | 2 | 3 |
| q9_anchor_hybrid_g045 | 1–150 | repeated absent | 0 | — | — | — | — | — | — | — | — |
| q9_anchor_hybrid_g045 | 151–250 | first false present | 290 | 94 | 7 | 89 | 83 | 1 | 7 | 0 | 1 |
| q9_anchor_hybrid_g045 | 151–250 | first false absent | 1304 | 297 | 72 | 343 | 343 | 0 | 0 | 66 | 66 |
| q9_anchor_hybrid_g045 | 151–250 | repeated present | 4 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_anchor_hybrid_g045 | 151–250 | repeated absent | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | 251–600 | first false present | 1241 | 450 | 14 | 436 | 430 | 1 | 7 | 2 | 3 |
| q9_anchor_hybrid_g045 | 251–600 | first false absent | 3889 | 780 | 108 | 847 | 848 | 1 | 0 | 90 | 91 |
| q9_anchor_hybrid_g045 | 251–600 | repeated present | 25 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_anchor_hybrid_g045 | 251–600 | repeated absent | 2 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The scalar reconstruction and the training implementation agreed on all signs. A first unit fixture averaged decimal outcomes with a different summation order and disagreed at a gate tie. The fixture now uses the training reduction for that marker. The independent scalar comparison retains its own arithmetic. All seven tests passed. Both passes verified all 2,400 rank receipts per policy against the signed training archive. The errors below are maximum absolute discrepancies over the two weights.

| Run | Training weight | Aligned mentions | Max error | Input SHA-256 | Summary SHA-256 |
| --- | --- | --- | --- | --- | --- |
| q9_anchor_hybrid_g045 | 0.25 | 248198 | 8.88e-16 | 9b83d1bc0489f102fec1b966eb28f181797bb8b2e268d2d8fbd98a056d6dc466 | 0539663cc4773c4ff901a7242d69fb09fca7794e6dd4c0e9dbffe2b3e3fc3945 |

Code at analysis/task027-process-credit 2f984ebbcf3fa420d02b27e4084ac69dadb48ab8. Design c98df4aacdf2c61029460e37971250cf97ca4f28ba817a95e88a5b60c9b4a606. No changes to training, preset stops, policy selection or clinical records.

## Check the two binding loss caps for q9_anchor_hybrid_g045 through 600 · 2026-12-24T21:11:26Z

At updates 251–600 of q9_anchor_hybrid_g045, the intact negative log likelihood exceeded 2 nats in 20/10219 (0.20%) diagnosis pairs and 13/31877 (0.04%) finding pairs. All three score derivatives of the binding loss were zero for 15/10219 (0.15%) diagnosis pairs and 7/31877 (0.02%) finding pairs. These training-only results describe the reach of the auxiliary objective. They do not establish clinical benefit or harm.

This exploratory check was motivated by variation in the live NLL log during the first MedGemma run. It uses the signed training receipts through the stated snapshot. Each trial corresponds to an assigned cited and placebo pair from a correct answer. The registered rule checks the answer and evidence separately from format validity. Of these paired trials, 0 had a correct parsed answer and failed the format check. All were retained. No Derm1M pair was found. Diagnosis uses sampled observations and findings use the direct prefix. Task and prefix therefore vary together. Training eligibility and sampled answers vary by policy, so these are descriptive, pair-weighted counts. Eight draws from a prompt can contribute several pairs. The columns for prompt groups and unique training IDs show that multiplicity.

The raw NLL sums token losses and depends on the answer length. The two caps apply separately. Above 2 nats the intact term has zero derivative. Above 1 the contrast has zero derivative. A value exactly on a boundary is excluded from the count above it. We differentiated the actual training loss on the saved intact, cited and placebo log scores, using FP64. Both caps were exceeded on 15 diagnosis pairs. Other paths to zero derivatives can include an inactive hinge and exactly matched placebo and intact scores. The intact target inside Smooth L1 is detached. A zero gradient with respect to all three scores leaves the separate outcome and process losses unaffected. Recorded zero NLL can follow from floating-point saturation and does not by itself prove a zero parameter gradient.

| Training slice | Pairs | Prompt groups | Unique prompt IDs | Mean raw NLL | Median | P90 | Intact above 2 | Contrast above 1 | Both above | All score derivatives zero | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 42096 | 5381 | 4222 | 0.0190 | 0.0001 | 0.0144 | 33 | 997 | 22 | 22 | 0 |
| Diagnosis | 10219 | 1307 | 325 | 0.0246 | 0.0003 | 0.0211 | 20 | 534 | 15 | 15 | 0 |
| Finding | 31877 | 4074 | 3897 | 0.0172 | 0.0001 | 0.0099 | 13 | 463 | 7 | 7 | 0 |
| Observation prefix | 10219 | 1307 | 325 | 0.0246 | 0.0003 | 0.0211 | 20 | 534 | 15 | 15 | 0 |
| Direct prefix | 31877 | 4074 | 3897 | 0.0172 | 0.0001 | 0.0099 | 13 | 463 | 7 | 7 | 0 |
| Derm7pt diagnosis | 10219 | 1307 | 325 | 0.0246 | 0.0003 | 0.0211 | 20 | 534 | 15 | 15 | 0 |
| Derm7pt finding | 10061 | 1318 | 1288 | 0.0344 | 0.0002 | 0.0553 | 9 | 139 | 4 | 4 | 0 |
| SkinCon finding | 16266 | 2062 | 2062 | 0.0120 | 0.0000 | 0.0049 | 4 | 257 | 3 | 3 | 0 |
| IU-Xray finding | 5550 | 694 | 547 | 0.0011 | 0.0000 | 0.0002 | 0 | 67 | 0 | 0 | 0 |
| Formatted | 42096 | 5381 | 4222 | 0.0190 | 0.0001 | 0.0144 | 33 | 997 | 22 | 22 | 0 |
| Derm7pt diagnosis, melanoma | 2492 | 318 | 74 | 0.0164 | 0.0007 | 0.0236 | 2 | 199 | 2 | 2 | 0 |
| Derm7pt diagnosis, basal cell carcinoma | 1302 | 163 | 19 | 0.0270 | 0.0083 | 0.0523 | 0 | 20 | 0 | 0 | 0 |
| Derm7pt diagnosis, nevus | 4153 | 529 | 195 | 0.0364 | 0.0001 | 0.0100 | 17 | 229 | 13 | 13 | 0 |
| Derm7pt diagnosis, seborrheic keratosis | 946 | 122 | 13 | 0.0105 | 0.0013 | 0.0187 | 0 | 37 | 0 | 0 | 0 |
| Derm7pt diagnosis, other | 1326 | 175 | 24 | 0.0110 | 0.0001 | 0.0050 | 1 | 49 | 0 | 0 | 0 |
| Derm7pt finding, absent | 8359 | 1061 | 1034 | 0.0192 | 0.0002 | 0.0301 | 1 | 37 | 1 | 1 | 0 |
| Derm7pt finding, present | 1702 | 257 | 254 | 0.1089 | 0.0037 | 0.3490 | 8 | 102 | 3 | 3 | 0 |
| SkinCon finding, absent | 10895 | 1383 | 1383 | 0.0102 | 0.0000 | 0.0027 | 3 | 167 | 2 | 2 | 0 |
| SkinCon finding, present | 5371 | 679 | 679 | 0.0155 | 0.0000 | 0.0207 | 1 | 90 | 1 | 1 | 0 |
| IU-Xray finding, absent | 4840 | 605 | 474 | 0.0002 | 0.0000 | 0.0002 | 0 | 46 | 0 | 0 | 0 |
| IU-Xray finding, present | 710 | 89 | 73 | 0.0073 | 0.0000 | 0.0005 | 0 | 21 | 0 | 0 | 0 |

| Active steps | Domain and task | Pairs | Mean raw NLL | Intact above 2 | Both above | Recorded NLL zero |
| --- | --- | --- | --- | --- | --- | --- |
| 251-300 | Derm7pt/disease | 1414 | 0.0649 | 6 | 5 | 0 |
| 251-300 | Derm7pt/finding | 1404 | 0.0470 | 4 | 2 | 0 |
| 251-300 | SkinCon/finding | 2294 | 0.0115 | 1 | 0 | 0 |
| 251-300 | IU-Xray/finding | 800 | 0.0012 | 0 | 0 | 0 |
| 301-350 | Derm7pt/disease | 1448 | 0.0283 | 1 | 0 | 0 |
| 301-350 | Derm7pt/finding | 1423 | 0.0369 | 0 | 0 | 0 |
| 301-350 | SkinCon/finding | 2314 | 0.0099 | 0 | 0 | 0 |
| 301-350 | IU-Xray/finding | 792 | 0.0003 | 0 | 0 | 0 |
| 351-400 | Derm7pt/disease | 1461 | 0.0191 | 1 | 1 | 0 |
| 351-400 | Derm7pt/finding | 1430 | 0.0438 | 2 | 0 | 0 |
| 351-400 | SkinCon/finding | 2300 | 0.0158 | 1 | 1 | 0 |
| 351-400 | IU-Xray/finding | 799 | 0.0032 | 0 | 0 | 0 |
| 401-450 | Derm7pt/disease | 1433 | 0.0150 | 4 | 2 | 0 |
| 401-450 | Derm7pt/finding | 1443 | 0.0356 | 1 | 1 | 0 |
| 401-450 | SkinCon/finding | 2345 | 0.0142 | 0 | 0 | 0 |
| 401-450 | IU-Xray/finding | 784 | 0.0005 | 0 | 0 | 0 |
| 451-500 | Derm7pt/disease | 1498 | 0.0164 | 3 | 3 | 0 |
| 451-500 | Derm7pt/finding | 1453 | 0.0334 | 0 | 0 | 0 |
| 451-500 | SkinCon/finding | 2328 | 0.0137 | 2 | 2 | 0 |
| 451-500 | IU-Xray/finding | 800 | 0.0001 | 0 | 0 | 0 |
| 501-550 | Derm7pt/disease | 1478 | 0.0149 | 2 | 1 | 0 |
| 501-550 | Derm7pt/finding | 1434 | 0.0245 | 1 | 0 | 0 |
| 501-550 | SkinCon/finding | 2325 | 0.0087 | 0 | 0 | 0 |
| 501-550 | IU-Xray/finding | 791 | 0.0025 | 0 | 0 | 0 |
| 551-600 | Derm7pt/disease | 1487 | 0.0153 | 3 | 3 | 0 |
| 551-600 | Derm7pt/finding | 1474 | 0.0203 | 1 | 1 | 0 |
| 551-600 | SkinCon/finding | 2360 | 0.0100 | 0 | 0 | 0 |
| 551-600 | IU-Xray/finding | 784 | 0.0001 | 0 | 0 | 0 |

The scalar audit reconstructed every logged binding summary with maximum absolute error 0. The autograd pass reproduced every nonempty step loss with maximum error 5.5511e-17. Both passes verified the saved claim digest and each was replayed byte for byte. No thresholds or stopping criteria changed. Input 3f8228cedfb8191a482d58a50e7211848669251a1f86eec30c41a4a30fa29ca5. Slice summary 01f9576102dd528ae4e59de6b1f9a1562eaa4c85df2534a52f08f4ffd014853f. Autograd summary 564a5c19f11e49760dc7c5eed69dbf55282d63c195e4e82213a869bcc56313ef.

| Audit program or guard | SHA-256 |
| --- | --- |
| Training slice program | 9d8e3496aeea6de9df36bb1f4a64282993cf8ba5b3a8048d24ad4c18ee66ac02 |
| Score derivative program | 87e6311e10f9d0732702621aa9f453c9c4eed5962441d1709e302eea8e9f5a0a |
| Binding loss | 887c83a11c96df83169efebdf93f2e88aa417392691d5d556eeda94c28545390 |
| capgrad_q9_anchor_hybrid_g045_600 | bdf209524705ea3a72176974b5dbbfaf0f14a81eb1a18e5e8e35cd7876fdb271 |
| capgrad_q9_anchor_hybrid_g045_600_verify | f1826c80b2fdf5ed9315bae547dd82b5c73c946bc75378521d75ba1374005004 |
| caps_q9_anchor_hybrid_g045_600 | 3023db34521846198059739a53d14a6cd0eb33af65e75b25fa6b3c2d044464ac |
| caps_q9_anchor_hybrid_g045_600_verify | 471dadb6cb80d7555253775159b94172bbfb254a8c86a13d4a9c2ddb1cdc3881 |

## Locate repeated diagnostic labels in saved training responses for q9_anchor_hybrid_g045 · 2026-12-24T21:12:01Z

For q9_anchor_hybrid_g045, the first literal class in the differential agreed with the final answer in 160 of 160 sampled Derm7pt training diagnoses. This included 15 of 15 incorrect completions. The differential named more than one distinct class in 0 draws. We found 0 earlier mentions, 160 aligned pairs and 160 usable pairs. The retained first and final label tokens were identical in 0 pairs. Mean sampled negative log likelihood for the whole emitted label was 0.031057 nats in the differential and 1.7501e-06 in the final answer.

The source is five saved queues with 20 prompt occurrences, 20 distinct prompts and eight draws per occurrence. All correct, incorrect and malformed draws count in coverage. For probabilities we require the training format check, one differential before one answer, agreement between the first named class and answer, no earlier class mention and exact token boundaries. The match ignores case and allows leading whitespace inside the first token. One column counts draws with larger NLL at the first mention. The paired differences subtract final NLL from differential NLL. The prompt mean first averages paired differences within each prompt. Other summaries weight each retained draw equally. Queue numbers are checkpoint indices. Generation used index minus one and the following update used index plus one. These queues cover different prompts.

| Training slice | Draws | Pairs | Prompt IDs | Differential NLL | Final NLL | Median difference | Prompt mean difference | Larger | Equal | Smaller |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| All | 160 | 160 | 20 | 0.031057 | 1.7501e-06 | 0.00017463 | 0.031055 | 131 | 0 | 29 |
| Excluding answers labelled other | 144 | 144 | 18 | 0.034364 | 1.9446e-06 | 6.157e-05 | 0.034362 | 115 | 0 | 29 |
| Correct | 145 | 145 | 19 | 0.027123 | 1.6492e-06 | 0.00018166 | 0.1969 | 121 | 0 | 24 |
| Incorrect | 15 | 15 | 2 | 0.069083 | 2.7259e-06 | 2.0861e-05 | 0.074014 | 10 | 0 | 5 |
| Assigned to binding | 88 | 88 | 11 | 0.00044222 | 1.1948e-06 | 2.3424e-05 | 0.00044103 | 64 | 0 | 24 |
| Same sampled label token IDs | 0 | 0 | 0 | — | — | — | — | 0 | 0 | 0 |
| At most one distinct class in differential | 160 | 160 | 20 | 0.031057 | 1.7501e-06 | 0.00017463 | 0.031055 | 131 | 0 | 29 |
| Queue 3 | 32 | 32 | 4 | 0.15258 | 3.2671e-06 | 0.0052509 | 0.15257 | 32 | 0 | 0 |
| Queue 200 | 32 | 32 | 4 | 0.00149 | 1.654e-06 | 0.00024947 | 0.0014884 | 32 | 0 | 0 |
| Queue 250 | 32 | 32 | 4 | 0.00037339 | 8.9034e-07 | 1.5318e-05 | 0.0003725 | 32 | 0 | 0 |
| Queue 251 | 32 | 32 | 4 | 0.00084251 | 1.6056e-06 | 0.0002024 | 0.00084091 | 32 | 0 | 0 |
| Queue 400 | 32 | 32 | 4 | 1.6242e-06 | 1.3337e-06 | -3.5763e-07 | 2.9056e-07 | 3 | 0 | 29 |

The next columns separate the first token from the full label. The frozen SFT model scores the same sampled paths. Both sets of stored log probabilities use temperature 0.8. The binding loss uses temperature 1, a different adapter state and a constructed prefix. A literal name is not necessarily a decision and a repeated answer can be wrong. Differences can also reflect tokenization, preceding text and the conditioning on agreement. This exploratory audit gives no estimate of the causal effect of an edit or of held-out accuracy. No inference, optimizer update or policy selection was performed.

| Training slice | Sampled first token in differential | Sampled first token in answer | SFT whole label in differential | SFT whole label in answer |
| --- | --- | --- | --- | --- |
| All | 0.031055 | 1.7375e-06 | 0.30175 | 2.0839e-06 |
| Excluding answers labelled other | 0.034363 | 1.9305e-06 | 0.18666 | 2.3155e-06 |
| Correct | 0.027121 | 1.6352e-06 | 0.32591 | 1.9912e-06 |
| Incorrect | 0.069083 | 2.7259e-06 | 0.068172 | 2.9802e-06 |
| Assigned to binding | 0.00044 | 1.1731e-06 | 0.42676 | 1.7908e-06 |
| Same sampled label token IDs | — | — | — | — |
| At most one distinct class in differential | 0.031055 | 1.7375e-06 | 0.30175 | 2.0839e-06 |
| Queue 3 | 0.15257 | 3.2633e-06 | 0.15023 | 3.1739e-06 |
| Queue 200 | 0.00149 | 1.654e-06 | 0.18338 | 1.5758e-06 |
| Queue 250 | 0.00036729 | 8.3074e-07 | 0.61521 | 1.5311e-06 |
| Queue 251 | 0.00084251 | 1.6056e-06 | 0.5575 | 1.5683e-06 |
| Queue 400 | 1.6242e-06 | 1.3337e-06 | 0.0024105 | 2.5704e-06 |

Program revision 59e84777695145f0283e9fb55e5b8c1e92e23385. Local synthetic checks covered 60 responses and rejected 13 corrupted inputs. The ACL suite passed 2,151 tests. Each other cohort passed 2,150 and skipped one. A second read reproduced the result byte for byte. Independent SQL checked 612 fields with maximum absolute error 0. Input digest 3473fe5fe9b41a58704993094d4a83ebb2bf3cefa51923fb3f3430d14f101160. Aggregate d5bd944832059e5f3a87fbfac00b3afcc22d1bd10c31bc2b6c4aefd41303eddf.

## Match training prompts and intact answer contexts for q9_anchor_hybrid_g045 through 600 · 2026-12-24T21:12:09Z

Of 274 matched Derm7pt diagnosis prompts for q9_anchor_hybrid_g045, 42 had higher intact answer NLL in updates 426–600 than in updates 251–425. The prompt-weighted mean changed from 0.023 to 0.003 nats. On those same prompts, the correct fraction across all sampled training answers went from 98.12% to 99.85%. This is an exploratory training comparison. It cannot establish clinical efficacy or identify an effect of the anchor.

We split the signed active updates at 425, giving two windows of 175 optimizer updates each. This check was prompted by the high aggregate training NLL and the short early queue sample. No model was rerun. The comparison restricts the in-domain analysis to prompt IDs observed in both windows, then asks which had a correct assigned pair in each window, then which of those had the same masked observation tokens for diagnosis and a common direct tag for findings. The training identity fixes the cached input, answer and tokenizer within the run. The mask check uses the saved SHA-256 of the sampled IDs through the answer tag, the mask length and the scored length for observation-conditioned inputs. It makes no claim about the rest of the generated answer. No Derm1M draws enter the estimates.

| Training slice | Unique IDs | IDs in both windows | Draws on repeated IDs | IDs paired in both | Matched IDs | Matched cases | Matched contexts | Early pairs | Late pairs |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 341 | 320 | 10864 | 300 | 274 | 274 | 1033 | 1732 | 1653 |
| All findings | 4019 | 154 | 2464 | 151 | 151 | 139 | 151 | 1203 | 1205 |
| Derm7pt finding | 1368 | 18 | 288 | 17 | 17 | 17 | 17 | 131 | 133 |
| SkinCon finding | 2100 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray finding | 551 | 136 | 2176 | 134 | 134 | 122 | 134 | 1072 | 1072 |
| melanoma | 80 | 80 | 2824 | 72 | 70 | 70 | 223 | 314 | 297 |
| basal cell carcinoma | 19 | 19 | 1304 | 19 | 19 | 19 | 154 | 333 | 311 |
| nevus | 199 | 178 | 4016 | 172 | 149 | 149 | 346 | 468 | 452 |
| seborrheic keratosis | 14 | 14 | 1064 | 13 | 13 | 13 | 130 | 245 | 239 |
| other | 29 | 29 | 1656 | 24 | 23 | 23 | 180 | 372 | 354 |
| Derm7pt absent | 1048 | 15 | 240 | 15 | 15 | 15 | 15 | 119 | 120 |
| Derm7pt present | 320 | 3 | 48 | 2 | 2 | 2 | 2 | 12 | 13 |
| SkinCon absent | 1416 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| SkinCon present | 684 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| IU-Xray absent | 476 | 120 | 1920 | 119 | 119 | 108 | 119 | 952 | 952 |
| IU-Xray present | 75 | 16 | 256 | 15 | 15 | 15 | 15 | 120 | 120 |

For the intact NLL we average multiple paired draws of an identical context within an update, then give equal weight to updates, matched contexts within each prompt and finally prompt IDs. Late minus early is calculated per prompt. The sampled accuracy columns include all draws for the stated prompt IDs in each window, including incorrect or malformed answers. Each prompt has equal weight. Accuracy uses full training responses generated with the one-update sampling lag. It is not restricted to correct paired draws or to the shorter prefix scored by the auxiliary loss. Matching on at least one assigned correct draw in both windows selects the prompts. The two columns therefore describe different populations.

| Training slice | Sampled accuracy, all repeated | Sampled accuracy, matched | Early NLL | Late NLL | Mean change | Median change | Higher | Equal | Lower |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 90.76% to 92.95% | 98.12% to 99.85% | 0.0232 | 0.0033 | -0.0198 | -0.0001 | 42 | 0 | 232 |
| All findings | 97.65% to 97.81% | 99.59% to 99.75% | 0.0046 | 0.0027 | -0.0019 | -0.0001 | 1 | 0 | 150 |
| Derm7pt finding | 90.97% to 92.36% | 96.32% to 97.79% | 0.0368 | 0.0234 | -0.0135 | -0.0009 | 0 | 0 | 17 |
| SkinCon finding | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray finding | 98.53% to 98.53% | 100.00% to 100.00% | 0.0005 | 0.0001 | -0.0005 | -0.0001 | 1 | 0 | 133 |
| melanoma | 87.90% to 91.22% | 97.84% to 99.85% | 0.0174 | 0.0059 | -0.0114 | -0.0001 | 27 | 0 | 43 |
| basal cell carcinoma | 99.84% to 99.84% | 99.84% to 99.84% | 0.0317 | 0.0112 | -0.0205 | -0.0082 | 3 | 0 | 16 |
| nevus | 94.37% to 95.12% | 99.54% to 100.00% | 0.0180 | 0.0015 | -0.0165 | -0.0001 | 8 | 0 | 141 |
| seborrheic keratosis | 85.54% to 92.05% | 92.12% to 99.13% | 0.0332 | 0.0035 | -0.0297 | -0.0039 | 2 | 0 | 11 |
| other | 73.02% to 80.29% | 91.71% to 99.24% | 0.0616 | 0.0008 | -0.0608 | -0.0001 | 2 | 0 | 21 |
| Derm7pt absent | 99.17% to 100.00% | 99.17% to 100.00% | 0.0074 | 0.0007 | -0.0068 | -0.0004 | 0 | 0 | 15 |
| Derm7pt present | 50.00% to 54.17% | 75.00% to 81.25% | 0.2575 | 0.1938 | -0.0637 | -0.0637 | 0 | 0 | 2 |
| SkinCon absent | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| SkinCon present | — to — | — to — | — | — | — | — | 0 | 0 | 0 |
| IU-Xray absent | 99.17% to 99.17% | 100.00% to 100.00% | 0.0002 | 0.0000 | -0.0001 | -0.0001 | 1 | 0 | 118 |
| IU-Xray present | 93.75% to 93.75% | 100.00% to 100.00% | 0.0032 | 0.0001 | -0.0031 | -0.0000 | 0 | 0 | 15 |

The first saturation column averages the indicator of NLL greater than 2 over the same hierarchy. The next two count prompt means crossing 2 in each direction. They need not equal the difference in individual cap counts. The final column gives the largest within-update range of intact NLL across all repeated inputs in that slice, before requiring a two-window match. BF16 and batch composition can affect otherwise equal inputs. The second observation of a case also follows additional training. These results are descriptive, with no adjustment to training or selection.

| Training slice | Above 2 early to late | Prompt mean moved above | Prompt mean moved to or below | Maximum within-update range |
| --- | --- | --- | --- | --- |
| Derm7pt diagnosis | 0.00% to 0.00% | 0 | 0 | 0.0325 |
| All findings | 0.00% to 0.00% | 0 | 0 | 0.1697 |
| Derm7pt finding | 0.00% to 0.00% | 0 | 0 | 0.1697 |
| SkinCon finding | — to — | 0 | 0 | 0.0929 |
| IU-Xray finding | 0.00% to 0.00% | 0 | 0 | 0.0352 |
| melanoma | 0.00% to 0.00% | 0 | 0 | 0.0017 |
| basal cell carcinoma | 0.00% to 0.00% | 0 | 0 | 0.0083 |
| nevus | 0.00% to 0.00% | 0 | 0 | 0.0325 |
| seborrheic keratosis | 0.00% to 0.00% | 0 | 0 | 0.0024 |
| other | 0.00% to 0.00% | 0 | 0 | 0.0019 |
| Derm7pt absent | 0.00% to 0.00% | 0 | 0 | 0.0604 |
| Derm7pt present | 0.00% to 0.00% | 0 | 0 | 0.1697 |
| SkinCon absent | — to — | 0 | 0 | 0.0929 |
| SkinCon present | — to — | 0 | 0 | 0.0605 |
| IU-Xray absent | 0.00% to 0.00% | 0 | 0 | 0.0007 |
| IU-Xray present | 0.00% to 0.00% | 0 | 0 | 0.0352 |

An independent SQL reduction checked 336 fields with maximum absolute difference 0. The entire report was regenerated byte for byte. The active draw order has digest 98324d8dd779c30411c74ede15d229b4346a0cdc04747fc9d9f89d4943623fe9. Input 3f8228cedfb8191a482d58a50e7211848669251a1f86eec30c41a4a30fa29ca5. Signed training claims 9b83d1bc0489f102fec1b966eb28f181797bb8b2e268d2d8fbd98a056d6dc466. Analysis program 398ba04bc879b54a10580bae79c8f99bc0b1a4997188783462fdc929fcc946fd. Aggregate 63e02b820927487494db82411f7ba56d62b171652272a70c1f0c5400907efc92.

| Verification job | Guard SHA-256 |
| --- | --- |
| matched_q9_anchor_hybrid_g045_600 | 718dccf66cb159e5168fbaeccdaec2bfe5029272d7199cf91f16b35347090d13 |
| matched_q9_anchor_hybrid_g045_600_verify | 23d15f1cbf1df2afd46ffa02cc050c8a432bb4e41b11144d4294263d82f1ea4d |

## Compare scheduled training responses with equal lesion weights · 2026-12-24T21:13:21Z

On the same 341 training lesions, Qwen3.5-9B Hybrid 0.045 minus Direct 0.045 changed training correctness by -0.652 [-1.448, +0.060] percentage points and the fraction of responses with an assigned pair at or below the intact cap by -0.571 [-1.408, +0.187] points, with equal lesion weights. These exploratory comparisons describe one training trajectory per policy. They cannot establish clinical efficacy or isolate the contribution of any single change.

For each policy, steps 251–600 cover 11,200 responses to 1,400 Derm7pt diagnosis prompts. Keep all responses for the first five comparisons. The remaining six comparisons use only lesions with at least one assigned pair for each policy. Denominators on those lesions vary because responses and eligibility can differ. Within each comparison the pooled estimate weights each response or pair equally. The second estimate averages within-lesion fractions or means. "Mixed signs" requires distinct first occurrences of concepts with both signs. A repeated concept never counts as a new first occurrence.

Citation fallback means that no first claim had positive calibrated credit. It is separate from a missing sampled diagnosis span. The two upper limits are 2 nats for intact NLL and 1 for the contrast loss, with strict exceedance. A value within a limit does not guarantee a useful update. The derivatives can vanish for other reasons. Raw NLL depends on tokenization and sequence length.

All changes are in percentage points except intact NLL in nats. The intervals use 10,000 paired lesion draws within diagnosis strata, seed 2027. They are marginal 95% percentile intervals for the observed traces. They omit between-seed uncertainty. Each lesion retains its scheduled occurrences across updates. Class rows show point differences only. NA denotes no shared support.

| Backbone | Policy | Correct | Pairs | Lesions with pairs | Intact above cap | Both above cap | High on all views | Mixed signs | Any duplicate | Invalid format |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Hybrid 0.020 | 8253 | 8253 | 309 | 6279 | 4203 | 1782 | 3458 | 3 | 23 |
| MedGemma-4B | Hybrid 0.040 | 7888 | 7888 | 312 | 2604 | 1834 | 4250 | 3594 | 1 | 0 |
| Qwen3.5-9B | Direct 0.045 | 10336 | 10336 | 327 | 25 | 24 | 3763 | 3640 | 1 | 0 |
| Qwen3.5-9B | Hybrid 0.045 | 10219 | 10219 | 325 | 20 | 15 | 3086 | 3684 | 2 | 0 |

| Backbone | Candidate minus reference | Both | Candidate only | Reference only | Neither | Candidate pairs on both | Reference pairs on both |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | 303 | 9 | 6 | 23 | 7836 | 8195 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | 325 | 0 | 2 | 14 | 10219 | 10288 |

| Backbone | Candidate minus reference | Base | Observation | Pooled difference [95%] | Equal-lesion difference [95%] |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | All responses | Correct | -3.259 [-5.199, -1.247] | +0.444 [-1.325, +2.324] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | All responses | Assigned pairs | -3.259 [-5.199, -1.247] | +0.444 [-1.325, +2.324] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | All responses | Pairs at or below the intact cap | +29.554 [+27.026, +32.102] | +36.166 [+33.656, +38.724] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | All responses | Any repeated concept | -0.018 [-0.054, +0.018] | -0.015 [-0.046, +0.015] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | All responses | Both first-claim polarities | +1.214 [+0.313, +2.109] | +1.082 [+0.072, +2.049] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | Absent citation | -0.792 [-2.259, +0.520] | +0.677 [-0.168, +1.665] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | Citation fallback | -0.579 [-1.308, +0.115] | -0.259 [-0.930, +0.598] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | Intact NLL (nats) | -107.655 [-112.164, -103.154] | -125.447 [-130.337, -120.363] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | Intact above cap | -42.872 [-45.310, -40.421] | -47.340 [-49.870, -44.801] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | Both above cap | -27.535 [-29.811, -25.247] | -31.904 [-34.559, -29.175] |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | Common lesions, assigned pairs | All three probabilities ≥0.999 | +32.198 [+29.448, +34.923] | +36.570 [+33.853, +39.278] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | All responses | Correct | -1.045 [-2.016, -0.221] | -0.652 [-1.448, +0.060] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | All responses | Assigned pairs | -1.045 [-2.016, -0.221] | -0.652 [-1.448, +0.060] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | All responses | Pairs at or below the intact cap | -1.000 [-1.973, -0.181] | -0.571 [-1.408, +0.187] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | All responses | Any repeated concept | +0.009 [+0.000, +0.027] | +0.009 [+0.000, +0.027] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | All responses | Both first-claim polarities | +0.393 [-0.144, +0.935] | +0.156 [-0.432, +0.751] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Absent citation | -0.278 [-0.697, +0.121] | -0.113 [-0.470, +0.243] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Citation fallback | -0.073 [-0.327, +0.142] | -0.006 [-0.254, +0.233] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Intact NLL (nats) | -0.003 [-0.010, +0.003] | -0.006 [-0.038, +0.026] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Intact above cap | -0.047 [-0.224, +0.108] | +0.005 [-0.616, +0.743] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Both above cap | -0.086 [-0.264, +0.058] | -0.261 [-1.070, +0.583] |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | Common lesions, assigned pairs | All three probabilities ≥0.999 | -6.145 [-8.010, -4.337] | -4.953 [-6.615, -3.355] |

### Training points by diagnosis

| Backbone | Candidate minus reference | Class | Lesions | Observation | Pooled change | Equal-lesion change |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 19 | Correct | +3.911 | +4.088 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 19 | Assigned pairs | +3.911 | +4.088 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 19 | Pairs at or below the intact cap | +50.383 | +50.782 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 19 | Any repeated concept | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 19 | Both first-claim polarities | -0.460 | -0.417 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 80 | Correct | +2.691 | +2.818 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 80 | Assigned pairs | +2.691 | +2.818 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 80 | Pairs at or below the intact cap | +38.350 | +38.055 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 80 | Any repeated concept | -0.035 | -0.039 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 80 | Both first-claim polarities | +6.161 | +6.480 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 199 | Correct | +3.608 | +4.229 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 199 | Assigned pairs | +3.608 | +4.229 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 199 | Pairs at or below the intact cap | +45.956 | +45.498 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 199 | Any repeated concept | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 199 | Both first-claim polarities | +0.000 | -0.408 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 29 | Correct | -22.947 | -22.237 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 29 | Assigned pairs | -22.947 | -22.237 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 29 | Pairs at or below the intact cap | -25.966 | -25.197 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 29 | Any repeated concept | -0.060 | -0.072 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 29 | Both first-claim polarities | -1.751 | -1.911 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 14 | Correct | -25.282 | -24.901 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 14 | Assigned pairs | -25.282 | -24.901 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 14 | Pairs at or below the intact cap | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 14 | Any repeated concept | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 14 | Both first-claim polarities | -0.282 | -0.338 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | Absent citation | -0.665 | +1.111 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | Citation fallback | -1.499 | -0.975 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | Intact NLL (nats) | -114.241 | -112.849 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | Intact above cap | -55.367 | -56.096 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | Both above cap | -31.891 | -32.433 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | basal cell carcinoma | 18 | All three probabilities ≥0.999 | +43.073 | +43.394 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | Absent citation | +2.273 | +0.847 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | Citation fallback | -3.407 | -2.736 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | Intact NLL (nats) | -99.549 | -102.357 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | Intact above cap | -52.826 | -52.957 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | Both above cap | -37.531 | -39.072 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | melanoma | 66 | All three probabilities ≥0.999 | +46.119 | +46.204 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | Absent citation | -0.290 | +0.415 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | Citation fallback | +0.301 | +0.619 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | Intact NLL (nats) | -152.390 | -153.905 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | Intact above cap | -55.162 | -54.149 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | Both above cap | -36.434 | -35.614 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | nevus | 184 | All three probabilities ≥0.999 | +42.885 | +41.291 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | Absent citation | +1.460 | +2.112 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | Citation fallback | -0.371 | +0.233 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | Intact NLL (nats) | +0.594 | +0.511 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | Intact above cap | +5.593 | +4.972 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | Both above cap | +3.803 | +3.429 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | other | 25 | All three probabilities ≥0.999 | -17.181 | -13.896 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | Absent citation | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | Citation fallback | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | Intact NLL (nats) | -97.753 | -91.806 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | Intact above cap | +0.000 | +0.000 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | Both above cap | +11.122 | -3.706 |
| MedGemma-4B | Hybrid 0.040 minus Hybrid 0.020 | seborrheic keratosis | 10 | All three probabilities ≥0.999 | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Correct | +0.153 | +0.146 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Assigned pairs | +0.153 | +0.146 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Pairs at or below the intact cap | +0.153 | +0.146 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Both first-claim polarities | +2.147 | +2.226 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 80 | Correct | -0.744 | -0.682 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 80 | Assigned pairs | -0.744 | -0.682 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 80 | Pairs at or below the intact cap | -0.637 | -0.557 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 80 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 80 | Both first-claim polarities | +1.133 | +1.146 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 199 | Correct | +0.207 | +0.230 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 199 | Assigned pairs | +0.207 | +0.230 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 199 | Pairs at or below the intact cap | +0.253 | +0.319 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 199 | Any repeated concept | +0.023 | +0.016 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 199 | Both first-claim polarities | -0.253 | -0.351 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 29 | Correct | -4.469 | -5.739 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 29 | Assigned pairs | -4.469 | -5.739 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 29 | Pairs at or below the intact cap | -4.469 | -5.739 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 29 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 29 | Both first-claim polarities | +0.362 | +0.153 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Correct | -3.102 | -3.569 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Assigned pairs | -3.102 | -3.569 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Pairs at or below the intact cap | -3.102 | -3.569 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Both first-claim polarities | -1.034 | -1.096 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Absent citation | -1.477 | -1.490 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Citation fallback | -0.388 | -0.357 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Intact NLL (nats) | +0.001 | +0.001 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | All three probabilities ≥0.999 | -1.315 | -1.443 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | Absent citation | -1.246 | -0.528 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | Citation fallback | -0.013 | -0.081 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | Intact NLL (nats) | -0.008 | -0.045 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | Intact above cap | -0.119 | -0.450 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | Both above cap | -0.119 | -0.450 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | melanoma | 74 | All three probabilities ≥0.999 | -11.984 | -11.974 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | Absent citation | +0.355 | +0.068 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | Citation fallback | +0.093 | +0.058 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | Intact NLL (nats) | -0.001 | +0.006 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | Intact above cap | -0.049 | +0.160 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | Both above cap | -0.121 | -0.243 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | nevus | 195 | All three probabilities ≥0.999 | -1.554 | -1.582 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | Absent citation | +0.263 | +0.283 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | Citation fallback | -0.721 | -0.174 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | Intact NLL (nats) | -0.008 | +0.005 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | Intact above cap | +0.001 | +0.154 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | Both above cap | -0.074 | -0.167 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | other | 24 | All three probabilities ≥0.999 | -2.682 | -3.728 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Absent citation | +0.669 | +0.818 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Citation fallback | +0.396 | +0.292 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Intact NLL (nats) | +0.003 | +0.005 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | Hybrid 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | All three probabilities ≥0.999 | -22.635 | -22.944 |

The archived per-step receipts, final adapters and training orders matched the signed records. Two arithmetic implementations agreed on every lesion sum, and the largest error over paired draws and intervals was 2.98e-13. Program revision a40f647c8ae990c2f1155e230f4371aa6127d917. Plan ee8dae3ee223accf728f5614dbd47070df4a01aef854d67b23db77b8de3e43fb. Aggregate result 899850146485929ab26acff36ae6dbcf6a9b3fdeaffc0b4aa9d0513d5b94a5b2.

## Check training gradient alignment for q9_anchor_hybrid_g045 · 2026-12-24T21:29:51Z

Qwen CausalDDx T026 hybrid 0.045. On the 34 fixed training cases at update 600, the median ratio of cited to placebo LoRA gradient norms was 1.3515e+05. A ratio between four and twenty accounted for 4.96% of the defined case-weighted mass. Under direct differentiation of the losses, an intact term increased the leave-one-case-out derivative on 33 cases and decreased it on 1. The mean change was -0.044828. These derivatives describe the direction at the saved parameters. They do not measure the effect of a training intervention on clinical accuracy.

The signed training panel supplied 265 eligible binary finding occurrences from a previous policy. The 205 distinct direct-view inputs retained all repeated counts within each case. All rows use the same direct answer prefix and the 0.30 margin loss with and without the 0.50 intact term. The earlier T025 policy originally trained at margin 0.40. The historical CausalDDx-GRPO-only comparator never trained with the visual loss. Neither historical objective has been relabeled. The 250-update snapshot precedes activation. No gradients were applied and all outputs are conditional on the earlier panel.

### Parameter gradients on selected visual edits

The numerator is the Euclidean norm of the gradient of the cited log probability of the gold answer with respect to all trainable LoRA parameters. The denominator is the corresponding placebo norm. We compute a weighted median and quartiles over occurrences. Cases contribute equal mass and retain within-case multiplicity. Active restricts to nonzero cited hinge coefficients after the contrast cap. Defined excludes zero placebo norms, and subsequent proportions condition on the defined mass. A dash indicates a missing denominator.

| Policy | Step | Set | Cases | Defined % | Median | Q1 | Q3 | Below 1 % | 4 to 20 % | Above 20 % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | All | 34 | 100.00 | 77.981 | 4.5101 | 1752.3 | 9.50 | 11.50 | 65.01 |
| CausalDDx-GRPO-only (ontology) | 600 | Active | 23 | 100.00 | 31.526 | 2.8844 | 221.03 | 12.68 | 14.91 | 58.80 |
| CausalDDx T026 hybrid 0.045 | 250 | All | 34 | 100.00 | 70.777 | 4.6942 | 1880.8 | 11.07 | 10.40 | 65.75 |
| CausalDDx T026 hybrid 0.045 | 250 | Active | 21 | 100.00 | 28.132 | 3.1558 | 266.78 | 15.84 | 14.46 | 57.34 |
| CausalDDx T026 hybrid 0.045 | 600 | All | 34 | 100.00 | 1.3515e+05 | 171.52 | 5.8485e+05 | 7.35 | 4.96 | 82.90 |
| CausalDDx T026 hybrid 0.045 | 600 | Active | 6 | 100.00 | 5.9933 | 0.71661 | 81.087 | 25.00 | 20.83 | 37.50 |

### Directional change in intact log likelihood

For each case we form the inner product of its mean intact log-likelihood gradient with a negative mean loss gradient. Other averages the loss gradients of the other 33 cases. Own uses that same case. All includes all 34. The gradients average the repeated occurrences within each case. View combines three separately differentiated log-likelihood gradients using scalar coefficients. Joint differentiates each complete loss directly. BF16 backpropagation can make these paths differ. Base omits the extra intact term. Live includes it. Entries are raw changes per unit step along the negative loss gradient. Δ is Live minus Base. The last six columns count cases using the strict numerical sign. A transition ends at zero or above in the negative-to-nonnegative column and below zero in the opposite column. No tolerance band is imposed. Inspect magnitudes alongside signs.

| Policy | Step | Path | Source | Base | Live | Mean Δ | Median Δ | Up | Down | Base negative | Live negative | Neg to nonneg | Nonneg to neg |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | view | other | -1.2688 | -1.773 | -0.50423 | 0.00027876 | 31 | 3 | 23 | 22 | 1 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | view | own | 9.2623 | 11.401 | 2.1389 | 8.0533e-05 | 33 | 0 | 19 | 18 | 1 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | view | all | -0.95906 | -1.3856 | -0.42649 | 0.00030518 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | other | -1.266 | -1.7744 | -0.50835 | 0.00027901 | 31 | 3 | 23 | 22 | 1 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | own | 9.2429 | 11.396 | 2.1529 | 8.0537e-05 | 33 | 0 | 19 | 18 | 1 | 0 |
| CausalDDx-GRPO-only (ontology) | 600 | joint | all | -0.95695 | -1.387 | -0.43008 | 0.0003049 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | view | other | -2.4807 | -3.4901 | -1.0094 | 0.00074142 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | view | own | 24.444 | 34.122 | 9.6781 | 0.00031848 | 33 | 0 | 16 | 16 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | view | all | -1.6888 | -2.3839 | -0.6951 | 0.00076725 | 32 | 2 | 20 | 20 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | joint | other | -2.4816 | -3.4905 | -1.0089 | 0.00074054 | 32 | 2 | 21 | 21 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | joint | own | 24.422 | 34.111 | 9.689 | 0.00031002 | 33 | 0 | 16 | 16 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | joint | all | -1.6903 | -2.3846 | -0.69423 | 0.00076529 | 32 | 2 | 20 | 20 | 0 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | view | other | -5.5119 | -5.5529 | -0.041001 | 1.4598e-06 | 33 | 1 | 17 | 15 | 2 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | view | own | 0.39103 | 0.40172 | 0.010693 | 1.9719e-07 | 33 | 0 | 7 | 4 | 3 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | view | all | -5.3382 | -5.3777 | -0.03948 | 1.4205e-06 | 33 | 1 | 16 | 14 | 2 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | joint | other | -5.5104 | -5.5552 | -0.044828 | 1.4407e-06 | 33 | 1 | 17 | 15 | 2 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | joint | own | 0.39076 | 0.40143 | 0.010674 | 4.5261e-07 | 33 | 0 | 7 | 4 | 3 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | joint | all | -5.3368 | -5.38 | -0.043196 | 1.4019e-06 | 33 | 1 | 16 | 14 | 2 | 0 |

The case's own gradient contributes mechanically whenever the likelihood penalty is active. Whether other cases benefit depends on cross-case alignment. These are local directional derivatives, before GRPO, binding weights, gradient clipping or AdamW. They cannot identify a causal explanation for changes between trained checkpoints. Results are descriptive and have no role in selection.

| Policy | Step | LoRA parameters | Active hinge % | Uncapped intact term % | Largest view vs joint score difference |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | 600 | 58195968 | 64.64 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.045 | 250 | 58195968 | 59.13 | 97.06 | 0 |
| CausalDDx T026 hybrid 0.045 | 600 | 58195968 | 16.67 | 97.06 | 0 |

The two calculations used identical input feature digests within and across policies. The maximum score difference refers to the three log probabilities before differentiating. Report digest 5a45b099f12bd46097a7a36f3a309244cb8e20c8a207b4434cc1523eadf08588. Design 8c35d6fa84b40c23750495421e5159c19f4a3b7acf2decc6be716ef65c513df5. No gradients, responses or example identifiers are included.

## Audit gradient scale and case influence for Qwen3.5-9B hybrid 0.045 · 2026-12-24T21:30:38Z

For Qwen3.5-9B hybrid 0.045 at step 600, a single training case contributed 99.829% of the sum of absolute changes in the 34 fixed directional derivatives. The mean change was -0.044828, with 33 increases and 1 decreases. Omitting each contribution once gave means from -0.04621 to 7.9252e-05. The median cited-to-placebo gradient norm ratio was 1.3515e+05 over all cases and 5.9933 among the 6 cases with an active contrast term. These local measurements do not establish clinical benefit.

### Magnitudes behind the gradient ratios

This exploratory check was prompted by the difference between the mean and the sign count. It uses the previously frozen training measurements only. All cases remain in the original estimates. The sources are direct answer prompts on binary findings for every policy, including those with a hybrid training objective.

For each subset, cases have equal weight and occurrences have equal weight within case. Active means that the cited log probability had a nonzero coefficient in the contrast loss. A case enters that subset only when it has a qualifying occurrence. The cited and placebo columns give the separate medians of the LoRA gradient norms. The ratio is the median of the occurrence-level ratios. Dividing the separate medians generally gives a different number. Cited used reports the case-weighted percentage of occurrences with nonzero cited coefficient.

| CausalDDx policy | Step | Subset | Cases | Pairs | Cited | Placebo | Ratio | Cited used % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B hybrid 0.045 | 250 | all | 34 | 265 | 14.272 | 0.040174 | 70.777 | 59.130 |
| Qwen3.5-9B hybrid 0.045 | 250 | active | 21 | 159 | 2.0343 | 0.036026 | 28.132 | 100.000 |
| Qwen3.5-9B hybrid 0.045 | 600 | all | 34 | 265 | 309.15 | 0.0010152 | 1.3515e+05 | 16.667 |
| Qwen3.5-9B hybrid 0.045 | 600 | active | 6 | 44 | 0.007677 | 0.00081817 | 5.9933 | 100.000 |

### Matched change from step 250 to 600

The three factors are geometric means of the step 600 value divided by the step 250 value. We average log changes across repeated occurrences inside each case, then across cases. Identical input and edit digests, order and multiplicities were verified. All compared norms were positive. An independent SQL reduction reproduced the log changes within 1e-10. The last three columns count cases with the indicated sign of the within-case mean log change.

| CausalDDx policy | Cases | Pairs | Unique | Cited factor | Placebo factor | Ratio factor | Cited up | Placebo down | Ratio up |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B hybrid 0.045 | 34 | 265 | 205 | 5.4604 | 0.070494 | 77.459 | 26 | 32 | 32 |

### Concentration of the change in the intact directional derivative

We keep the original direction for each case, which used gradients from its other 33 cases. For each fixed set of 34 changes we recompute the mean 34 times, omitting one contribution at a time. No model or direction was refitted. Largest share is the largest absolute change divided by the sum of absolute changes. Opposite counts means whose sign differs strictly from the original mean. A very small median can coexist with a large sign count. The omission ranges describe sensitivity and have no confidence level.

| CausalDDx policy | Step | Path | Up | Down | Mean | Median | Largest share % | Minimum mean | Maximum mean | Opposite |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Qwen3.5-9B hybrid 0.045 | 250 | joint | 32 | 2 | -1.0089 | 0.00074054 | 93.175 | -1.0719 | 0.080387 | 1 |
| Qwen3.5-9B hybrid 0.045 | 250 | view | 32 | 2 | -1.0094 | 0.00074142 | 93.185 | -1.0724 | 0.080305 | 1 |
| Qwen3.5-9B hybrid 0.045 | 600 | joint | 33 | 1 | -0.044828 | 1.4407e-06 | 99.829 | -0.04621 | 7.9252e-05 | 1 |
| Qwen3.5-9B hybrid 0.045 | 600 | view | 33 | 1 | -0.041001 | 1.4598e-06 | 99.802 | -0.042269 | 8.3908e-05 | 1 |

The view path combines separately computed gradients. The joint path differentiates the complete losses. Each original source, the exploratory analysis and two full CPU passes are bound in STATE.json. No checkpoint was selected or changed.

| Result or guard | SHA-256 |
| --- | --- |
| Qwen3.5-9B hybrid 0.045 | d0c32bd7978f773e4ea26e62121eba9dfe9ca655a549303919b60f73ee7e2e40 |
| influence_q9_anchor_hybrid_g045 | aa1d9c05521ac9499cdda03067b00200a62afe81a6491bc16c1054b792020b3b |
| influence_q9_anchor_hybrid_g045_verify | a0a5507b4934a26e57544d34b8104a78e82de2472b245e7326ab489a1bbd5b49 |
| Analysis | 02f7894747babdc47045e749cc7b9664cbc3967d1beafc639872b25a86e0e573 |

## Verify the fixed development likelihood changes for Qwen · 2026-12-24T21:33:09Z

On the screened Qwen development inputs, the mean change in direct answer span negative log likelihood from step 250 to 600 was CausalDDx direct 0.045 +1.1757, +0.2664, +0.0058 and CausalDDx hybrid 0.045 +0.8103, +0.2084, +0.0082 nats, respectively for Derm7pt, SkinCon and IU-Xray. A negative value indicates higher likelihood for the correct answer. These fixed-prefix comparisons have no role in selection or in the free first-answer clinical scorecard.

All 12 snapshots scored the same 573 cases and 1,689 options each with no visual edits, sampled observations or closing tag. Each row uses the temperature-one token loss from the binding objective and sums over the joint answer span. The second loss conditions on the available label strings. A shift in the raw span loss need not change the relative scores of the options. The final column measures the share of span losses strictly above 2 nats. That threshold describes the loss cap. The diagnostic does not condition on training eligibility.

Each entry has a paired, target-stratified 95% percentile interval from 10,000 case draws with seed 2027. Intervals are descriptive with no multiplicity correction. An empty stratum has no estimate, and a single case has no interval. The positive diagnosis stratum combines melanoma and basal cell carcinoma. The two-distinct-file analysis uses the 176 cases with two different image paths.

### Paired development changes on intact images

The process control is CausalDDx-GRPO-only (ontology). The earlier policy is CausalDDx T025 direct 0.045. Endpoint rows subtract the comparator at 600. Change rows subtract its 200-to-600 change from the corresponding change for the current policy. This window includes the last 50 warmup steps. The comparisons vary more than the likelihood term, and a hybrid diagnosis policy trained with an observation prefix can behave differently in this direct context.

| Development group | N | Policy | Contrast | Δ span NLL (nats) | Δ option NLL (nats) | Δ above cap (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | 181 | CausalDDx direct 0.045 | 600 minus 250 | +1.1757 [+0.7401, +1.6281] | +1.1857 [+0.7491, +1.6388] | +7.1823 [+2.2099, +12.1547] |
| Derm7pt | 181 | CausalDDx direct 0.045 | 600 minus process control | +1.0857 [+0.6488, +1.5394] | +1.0934 [+0.6559, +1.5478] | +6.6298 [+1.6575, +11.6022] |
| Derm7pt | 181 | CausalDDx direct 0.045 | Change relative to process control | +1.1126 [+0.6825, +1.5551] | +1.1200 [+0.6893, +1.5630] | +7.1823 [+1.6575, +12.7072] |
| Derm7pt | 181 | CausalDDx direct 0.045 | 600 minus earlier policy | +1.0534 [+0.7135, +1.4097] | +1.0585 [+0.7182, +1.4149] | +2.2099 [-1.6575, +6.6298] |
| Derm7pt | 181 | CausalDDx direct 0.045 | Change relative to earlier policy | +1.0649 [+0.6887, +1.4506] | +1.0710 [+0.6936, +1.4583] | +4.9724 [-1.1050, +11.0497] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.8103 [+0.4627, +1.1657] | +0.8186 [+0.4702, +1.1749] | +3.8674 [-1.1050, +8.8398] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 600 minus process control | +0.7221 [+0.3606, +1.0959] | +0.7286 [+0.3659, +1.1031] | +3.8674 [-1.6575, +9.3923] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | Change relative to process control | +0.7471 [+0.3984, +1.1027] | +0.7531 [+0.4043, +1.1099] | +3.8674 [-2.2099, +9.9448] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.6898 [+0.4494, +0.9417] | +0.6936 [+0.4529, +0.9454] | -0.5525 [-3.8674, +2.7624] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.6994 [+0.4025, +1.0070] | +0.7041 [+0.4060, +1.0136] | +1.6575 [-3.3149, +6.6298] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 600 minus 250 | +1.1568 [+0.7145, +1.6165] | +1.1669 [+0.7235, +1.6270] | +6.8182 [+2.2727, +11.9318] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 600 minus process control | +1.0781 [+0.6302, +1.5360] | +1.0860 [+0.6380, +1.5449] | +6.8182 [+1.7045, +11.9460] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | Change relative to process control | +1.1048 [+0.6692, +1.5517] | +1.1124 [+0.6763, +1.5596] | +7.3864 [+1.7045, +13.0682] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 600 minus earlier policy | +1.0053 [+0.6623, +1.3659] | +1.0103 [+0.6677, +1.3708] | +0.5682 [-3.4091, +4.5455] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | Change relative to earlier policy | +1.0363 [+0.6540, +1.4315] | +1.0425 [+0.6594, +1.4391] | +3.9773 [-1.7045, +9.6591] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.8274 [+0.4720, +1.1871] | +0.8359 [+0.4794, +1.1958] | +4.5455 [+0.0000, +9.6591] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 600 minus process control | +0.7476 [+0.3754, +1.1266] | +0.7543 [+0.3810, +1.1335] | +5.1136 [-0.5682, +10.7955] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | Change relative to process control | +0.7740 [+0.4163, +1.1344] | +0.7802 [+0.4220, +1.1411] | +5.1136 [-1.1364, +10.7955] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.6748 [+0.4262, +0.9326] | +0.6787 [+0.4299, +0.9365] | -1.1364 [-3.9773, +1.7045] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.7054 [+0.3987, +1.0191] | +0.7103 [+0.4026, +1.0245] | +1.7045 [-3.4091, +6.8182] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 600 minus 250 | +2.6824 [+1.7916, +3.5824] | +2.6936 [+1.8003, +3.5958] | +20.6349 [+11.1111, +30.1587] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 600 minus process control | +2.8083 [+1.9080, +3.7260] | +2.8169 [+1.9143, +3.7378] | +25.3968 [+15.8730, +36.5079] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | Change relative to process control | +2.8062 [+1.9127, +3.7189] | +2.8141 [+1.9199, +3.7274] | +26.9841 [+15.8730, +39.6825] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 600 minus earlier policy | +1.4390 [+0.8267, +2.0841] | +1.4471 [+0.8342, +2.0913] | -3.1746 [-11.1111, +4.7619] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | Change relative to earlier policy | +2.2282 [+1.4700, +3.0108] | +2.2340 [+1.4730, +3.0187] | +12.6984 [+1.5873, +25.3968] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 600 minus 250 | +2.2588 [+1.4884, +3.0386] | +2.2679 [+1.4950, +3.0492] | +15.8730 [+7.9365, +25.3968] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 600 minus process control | +2.4654 [+1.6569, +3.2870] | +2.4721 [+1.6628, +3.2941] | +25.3968 [+15.8730, +36.5079] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | Change relative to process control | +2.4616 [+1.6655, +3.2721] | +2.4678 [+1.6703, +3.2805] | +23.8095 [+12.6984, +34.9206] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +1.0961 [+0.5749, +1.6368] | +1.1023 [+0.5810, +1.6437] | -3.1746 [-11.1111, +4.7619] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +1.8837 [+1.2210, +2.5616] | +1.8877 [+1.2222, +2.5677] | +9.5238 [-1.5873, +20.6349] |
| SkinCon | 301 | CausalDDx direct 0.045 | 600 minus 250 | +0.2664 [+0.1283, +0.4225] | +0.2666 [+0.1285, +0.4227] | +2.6578 [+0.6645, +4.9834] |
| SkinCon | 301 | CausalDDx direct 0.045 | 600 minus process control | +0.1876 [+0.0607, +0.3273] | +0.1877 [+0.0608, +0.3274] | +1.6611 [-0.6645, +4.3189] |
| SkinCon | 301 | CausalDDx direct 0.045 | Change relative to process control | +0.1892 [+0.0589, +0.3324] | +0.1893 [+0.0590, +0.3325] | +1.6611 [-0.6645, +4.3189] |
| SkinCon | 301 | CausalDDx direct 0.045 | 600 minus earlier policy | +0.3114 [+0.1753, +0.4668] | +0.3124 [+0.1763, +0.4678] | +2.9900 [+1.3289, +4.9834] |
| SkinCon | 301 | CausalDDx direct 0.045 | Change relative to earlier policy | +0.2025 [+0.0976, +0.3203] | +0.2028 [+0.0979, +0.3207] | +0.9967 [-0.9967, +2.9900] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.2084 [+0.1005, +0.3304] | +0.2086 [+0.1007, +0.3306] | +0.9967 [-0.9967, +2.9900] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 600 minus process control | +0.1308 [+0.0286, +0.2437] | +0.1309 [+0.0287, +0.2438] | +0.0000 [-1.9934, +1.9934] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | Change relative to process control | +0.1412 [+0.0361, +0.2586] | +0.1413 [+0.0362, +0.2587] | -0.3322 [-2.3256, +1.9934] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.2546 [+0.1403, +0.3834] | +0.2556 [+0.1412, +0.3844] | +1.3289 [+0.3322, +2.6578] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.1545 [+0.0745, +0.2460] | +0.1548 [+0.0749, +0.2464] | -0.9967 [-2.6578, +0.3322] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 600 minus 250 | -0.0227 [-0.1059, +0.0610] | -0.0225 [-0.1057, +0.0612] | -0.7246 [-3.6232, +1.4493] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 600 minus process control | -0.1491 [-0.2645, -0.0407] | -0.1489 [-0.2644, -0.0405] | -3.6232 [-7.2464, -0.7246] |
| SkinCon present | 138 | CausalDDx direct 0.045 | Change relative to process control | -0.1634 [-0.2793, -0.0562] | -0.1633 [-0.2792, -0.0561] | -3.6232 [-7.2464, -0.7246] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 600 minus earlier policy | +0.1579 [+0.0556, +0.2833] | +0.1592 [+0.0568, +0.2848] | +2.1739 [+0.0000, +5.0725] |
| SkinCon present | 138 | CausalDDx direct 0.045 | Change relative to earlier policy | -0.0212 [-0.0933, +0.0503] | -0.0207 [-0.0929, +0.0507] | -1.4493 [-4.3478, +1.4493] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.0332 [-0.0441, +0.1171] | +0.0334 [-0.0439, +0.1173] | -0.7246 [-3.6232, +1.4493] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 600 minus process control | -0.1156 [-0.2254, -0.0135] | -0.1154 [-0.2252, -0.0134] | -3.6232 [-7.2464, -0.7246] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | Change relative to process control | -0.1125 [-0.2140, -0.0155] | -0.1123 [-0.2139, -0.0154] | -4.3478 [-7.9710, -1.4493] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.1914 [+0.0787, +0.3265] | +0.1928 [+0.0799, +0.3278] | +2.1739 [+0.0000, +5.0725] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.0298 [-0.0306, +0.0977] | +0.0302 [-0.0301, +0.0982] | -2.1739 [-5.0725, +0.0000] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 600 minus 250 | +0.0058 [-0.0712, +0.0924] | +0.0058 [-0.0712, +0.0924] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 600 minus process control | -0.0051 [-0.0902, +0.0767] | -0.0050 [-0.0902, +0.0767] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx direct 0.045 | Change relative to process control | -0.0063 [-0.0823, +0.0646] | -0.0063 [-0.0823, +0.0646] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 600 minus earlier policy | +0.0532 [-0.0056, +0.1673] | +0.0537 [-0.0050, +0.1678] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx direct 0.045 | Change relative to earlier policy | +0.0093 [-0.0533, +0.0821] | +0.0096 [-0.0529, +0.0824] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.0082 [-0.0730, +0.1009] | +0.0082 [-0.0730, +0.1009] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 600 minus process control | +0.0009 [-0.0802, +0.0853] | +0.0010 [-0.0802, +0.0853] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | Change relative to process control | -0.0019 [-0.0843, +0.0809] | -0.0019 [-0.0843, +0.0809] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.0592 [-0.0020, +0.1780] | +0.0597 [-0.0014, +0.1785] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.0137 [-0.0558, +0.0982] | +0.0140 [-0.0554, +0.0986] | -1.0989 [-3.2967, +0.0000] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 600 minus 250 | +0.0416 [-0.4953, +0.6467] | +0.0418 [-0.4952, +0.6468] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 600 minus process control | -0.0351 [-0.6307, +0.5315] | -0.0350 [-0.6307, +0.5316] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | Change relative to process control | -0.0442 [-0.5762, +0.4457] | -0.0441 [-0.5761, +0.4459] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 600 minus earlier policy | +0.3802 [-0.0311, +1.1788] | +0.3810 [-0.0302, +1.1795] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | Change relative to earlier policy | +0.0615 [-0.3761, +0.5706] | +0.0619 [-0.3757, +0.5710] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 600 minus 250 | +0.0582 [-0.5084, +0.7066] | +0.0583 [-0.5083, +0.7067] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 600 minus process control | +0.0069 [-0.5610, +0.5966] | +0.0069 [-0.5610, +0.5967] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | Change relative to process control | -0.0131 [-0.5897, +0.5656] | -0.0130 [-0.5897, +0.5657] | -7.6923 [-23.0769, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 600 minus earlier policy | +0.4222 [-0.0050, +1.2613] | +0.4229 [-0.0043, +1.2621] | +0.0000 [+0.0000, +0.0000] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | Change relative to earlier policy | +0.0925 [-0.3935, +0.6842] | +0.0929 [-0.3933, +0.6845] | -7.6923 [-23.0769, +0.0000] |

### Absolute development losses at each checkpoint

| Development group | N | Policy | Step | Span NLL (nats) | Option NLL (nats) | Above cap (%) |
| --- | --- | --- | --- | --- | --- | --- |
| Derm7pt | 181 | CausalDDx direct 0.045 | 200 | 1.1691 [0.8766, 1.4864] | 1.1560 [0.8635, 1.4740] | 19.8895 [14.3646, 25.9669] |
| Derm7pt | 181 | CausalDDx direct 0.045 | 250 | 1.3151 [0.9788, 1.6833] | 1.3037 [0.9670, 1.6720] | 20.4420 [14.9171, 26.5193] |
| Derm7pt | 181 | CausalDDx direct 0.045 | 400 | 2.0359 [1.5164, 2.5969] | 2.0336 [1.5140, 2.5947] | 25.9669 [20.4420, 32.0442] |
| Derm7pt | 181 | CausalDDx direct 0.045 | 600 | 2.4908 [1.8832, 3.1391] | 2.4894 [1.8819, 3.1376] | 27.6243 [22.0994, 33.7017] |
| Derm7pt | 181 | CausalDDx-GRPO-only (ontology) | 200 | 1.1960 [0.8964, 1.5197] | 1.1826 [0.8836, 1.5062] | 20.4420 [14.9171, 26.5193] |
| Derm7pt | 181 | CausalDDx-GRPO-only (ontology) | 600 | 1.4051 [1.0517, 1.7912] | 1.3960 [1.0426, 1.7832] | 20.9945 [15.4696, 27.0718] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 200 | 1.1709 [0.8795, 1.4873] | 1.1580 [0.8669, 1.4752] | 20.4420 [14.9171, 26.5193] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 250 | 1.3169 [0.9789, 1.6858] | 1.3060 [0.9684, 1.6753] | 20.9945 [15.4696, 27.0718] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 400 | 1.8069 [1.3710, 2.2809] | 1.8030 [1.3670, 2.2770] | 26.5193 [20.9945, 32.5967] |
| Derm7pt | 181 | CausalDDx hybrid 0.045 | 600 | 2.1272 [1.6251, 2.6604] | 2.1246 [1.6229, 2.6579] | 24.8619 [19.3370, 30.3867] |
| Derm7pt | 181 | CausalDDx T025 direct 0.045 | 200 | 1.1806 [0.9310, 1.4550] | 1.1685 [0.9186, 1.4433] | 22.6519 [17.1271, 28.1768] |
| Derm7pt | 181 | CausalDDx T025 direct 0.045 | 600 | 1.4374 [1.1199, 1.7745] | 1.4310 [1.1137, 1.7684] | 25.4144 [19.8895, 31.4917] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 200 | 1.1271 [0.8347, 1.4389] | 1.1140 [0.8213, 1.4265] | 18.7500 [13.0682, 24.4318] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 250 | 1.2751 [0.9475, 1.6342] | 1.2636 [0.9359, 1.6226] | 19.3182 [13.6364, 25.0000] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 400 | 1.9721 [1.4486, 2.5294] | 1.9699 [1.4460, 2.5277] | 24.4318 [18.7500, 30.1136] |
| Derm7pt two distinct files | 176 | CausalDDx direct 0.045 | 600 | 2.4319 [1.8181, 3.0703] | 2.4306 [1.8169, 3.0690] | 26.1364 [20.4545, 31.8182] |
| Derm7pt two distinct files | 176 | CausalDDx-GRPO-only (ontology) | 200 | 1.1539 [0.8593, 1.4710] | 1.1404 [0.8455, 1.4566] | 19.3182 [13.6364, 25.0000] |
| Derm7pt two distinct files | 176 | CausalDDx-GRPO-only (ontology) | 600 | 1.3538 [1.0042, 1.7327] | 1.3446 [0.9953, 1.7238] | 19.3182 [13.6364, 25.0000] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 200 | 1.1274 [0.8366, 1.4385] | 1.1145 [0.8235, 1.4249] | 19.3182 [13.6364, 25.0000] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 250 | 1.2740 [0.9422, 1.6368] | 1.2630 [0.9309, 1.6246] | 19.8864 [14.2045, 25.5682] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 400 | 1.7591 [1.3091, 2.2369] | 1.7553 [1.3050, 2.2332] | 25.0000 [19.3182, 30.6818] |
| Derm7pt two distinct files | 176 | CausalDDx hybrid 0.045 | 600 | 2.1014 [1.5877, 2.6321] | 2.0989 [1.5850, 2.6297] | 24.4318 [18.7500, 30.1136] |
| Derm7pt two distinct files | 176 | CausalDDx T025 direct 0.045 | 200 | 1.1581 [0.9022, 1.4320] | 1.1461 [0.8901, 1.4208] | 22.1591 [16.4773, 27.8409] |
| Derm7pt two distinct files | 176 | CausalDDx T025 direct 0.045 | 600 | 1.4266 [1.1125, 1.7650] | 1.4202 [1.1059, 1.7590] | 25.5682 [19.8864, 31.2500] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 200 | 1.1960 [0.8014, 1.6396] | 1.1802 [0.7860, 1.6235] | 23.8095 [14.2857, 34.9206] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 250 | 1.1526 [0.7421, 1.6146] | 1.1391 [0.7302, 1.6004] | 22.2222 [12.6984, 33.3333] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 400 | 2.6977 [1.8039, 3.6678] | 2.6943 [1.8018, 3.6648] | 39.6825 [28.5714, 50.7937] |
| Derm7pt malignant | 63 | CausalDDx direct 0.045 | 600 | 3.8350 [2.6901, 5.0574] | 3.8328 [2.6881, 5.0558] | 42.8571 [31.7460, 53.9683] |
| Derm7pt malignant | 63 | CausalDDx-GRPO-only (ontology) | 200 | 1.1939 [0.8015, 1.6344] | 1.1774 [0.7854, 1.6177] | 25.3968 [14.2857, 36.5079] |
| Derm7pt malignant | 63 | CausalDDx-GRPO-only (ontology) | 600 | 1.0267 [0.6084, 1.4991] | 1.0159 [0.5985, 1.4886] | 17.4603 [7.9365, 26.9841] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 200 | 1.1977 [0.8057, 1.6374] | 1.1817 [0.7904, 1.6210] | 26.9841 [15.8730, 38.0952] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 250 | 1.2333 [0.8032, 1.7167] | 1.2201 [0.7903, 1.7027] | 26.9841 [15.8730, 38.0952] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 400 | 2.6326 [1.8159, 3.5085] | 2.6267 [1.8102, 3.5031] | 41.2698 [30.1587, 52.3810] |
| Derm7pt malignant | 63 | CausalDDx hybrid 0.045 | 600 | 3.4921 [2.4545, 4.5920] | 3.4880 [2.4501, 4.5882] | 42.8571 [31.7460, 53.9683] |
| Derm7pt malignant | 63 | CausalDDx T025 direct 0.045 | 200 | 1.9852 [1.4698, 2.5332] | 1.9671 [1.4534, 2.5163] | 39.6825 [28.5714, 52.3810] |
| Derm7pt malignant | 63 | CausalDDx T025 direct 0.045 | 600 | 2.3960 [1.7654, 3.0603] | 2.3857 [1.7545, 3.0510] | 46.0317 [33.3333, 58.7302] |
| SkinCon | 301 | CausalDDx direct 0.045 | 200 | 0.4043 [0.2611, 0.5700] | 0.4040 [0.2608, 0.5697] | 6.6445 [3.9867, 9.6346] |
| SkinCon | 301 | CausalDDx direct 0.045 | 250 | 0.4167 [0.2665, 0.5882] | 0.4164 [0.2662, 0.5880] | 6.6445 [3.9867, 9.6346] |
| SkinCon | 301 | CausalDDx direct 0.045 | 400 | 0.4914 [0.3070, 0.6994] | 0.4913 [0.3069, 0.6992] | 8.3056 [5.3156, 11.6279] |
| SkinCon | 301 | CausalDDx direct 0.045 | 600 | 0.6831 [0.4185, 0.9807] | 0.6830 [0.4184, 0.9806] | 9.3023 [5.9801, 12.6246] |
| SkinCon | 301 | CausalDDx-GRPO-only (ontology) | 200 | 0.4059 [0.2604, 0.5718] | 0.4057 [0.2601, 0.5715] | 6.6445 [3.9867, 9.6346] |
| SkinCon | 301 | CausalDDx-GRPO-only (ontology) | 600 | 0.4955 [0.3175, 0.6934] | 0.4953 [0.3173, 0.6933] | 7.6412 [4.6512, 10.6312] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 200 | 0.3955 [0.2549, 0.5558] | 0.3953 [0.2547, 0.5556] | 6.9767 [4.3189, 9.9668] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 250 | 0.4179 [0.2651, 0.5908] | 0.4177 [0.2648, 0.5905] | 6.6445 [3.9867, 9.6346] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 400 | 0.4758 [0.2979, 0.6772] | 0.4756 [0.2977, 0.6770] | 7.9734 [4.9834, 11.2957] |
| SkinCon | 301 | CausalDDx hybrid 0.045 | 600 | 0.6263 [0.3820, 0.8990] | 0.6262 [0.3819, 0.8989] | 7.6412 [4.6512, 10.6312] |
| SkinCon | 301 | CausalDDx T025 direct 0.045 | 200 | 0.2954 [0.1987, 0.4046] | 0.2945 [0.1978, 0.4037] | 4.6512 [2.3256, 7.3090] |
| SkinCon | 301 | CausalDDx T025 direct 0.045 | 600 | 0.3717 [0.2380, 0.5200] | 0.3706 [0.2370, 0.5190] | 6.3123 [3.6545, 9.3023] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 200 | 0.4936 [0.2675, 0.7603] | 0.4933 [0.2671, 0.7599] | 7.9710 [3.6232, 13.0435] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 250 | 0.4997 [0.2685, 0.7730] | 0.4994 [0.2682, 0.7726] | 7.9710 [3.6232, 13.0435] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 400 | 0.3951 [0.1843, 0.6508] | 0.3949 [0.1841, 0.6505] | 6.5217 [2.8986, 10.8696] |
| SkinCon present | 138 | CausalDDx direct 0.045 | 600 | 0.4770 [0.2141, 0.7976] | 0.4769 [0.2140, 0.7975] | 7.2464 [3.6232, 11.5942] |
| SkinCon present | 138 | CausalDDx-GRPO-only (ontology) | 200 | 0.4793 [0.2596, 0.7391] | 0.4790 [0.2594, 0.7388] | 7.9710 [3.6232, 13.0435] |
| SkinCon present | 138 | CausalDDx-GRPO-only (ontology) | 600 | 0.6261 [0.3502, 0.9472] | 0.6258 [0.3500, 0.9469] | 10.8696 [5.7971, 15.9420] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 200 | 0.4762 [0.2586, 0.7337] | 0.4758 [0.2582, 0.7334] | 8.6957 [4.3478, 13.7681] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 250 | 0.4773 [0.2524, 0.7452] | 0.4770 [0.2521, 0.7448] | 7.9710 [3.6232, 13.0435] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 400 | 0.3770 [0.1735, 0.6220] | 0.3768 [0.1732, 0.6218] | 6.5217 [2.8986, 10.8696] |
| SkinCon present | 138 | CausalDDx hybrid 0.045 | 600 | 0.5105 [0.2380, 0.8385] | 0.5104 [0.2379, 0.8384] | 7.2464 [3.6232, 11.5942] |
| SkinCon present | 138 | CausalDDx T025 direct 0.045 | 200 | 0.3145 [0.1728, 0.4875] | 0.3133 [0.1716, 0.4862] | 4.3478 [1.4493, 7.9710] |
| SkinCon present | 138 | CausalDDx T025 direct 0.045 | 600 | 0.3191 [0.1550, 0.5166] | 0.3176 [0.1535, 0.5152] | 5.0725 [1.4493, 8.6957] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 200 | 0.1375 [0.0022, 0.3710] | 0.1374 [0.0021, 0.3709] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 250 | 0.1327 [0.0016, 0.3633] | 0.1327 [0.0016, 0.3633] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 400 | 0.1164 [0.0004, 0.3291] | 0.1163 [0.0003, 0.3291] | 1.0989 [0.0000, 3.2967] |
| IU-Xray | 91 | CausalDDx direct 0.045 | 600 | 0.1385 [0.0000, 0.4080] | 0.1385 [0.0000, 0.4079] | 1.0989 [0.0000, 3.2967] |
| IU-Xray | 91 | CausalDDx-GRPO-only (ontology) | 200 | 0.1362 [0.0025, 0.3638] | 0.1362 [0.0024, 0.3638] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx-GRPO-only (ontology) | 600 | 0.1436 [0.0007, 0.3926] | 0.1435 [0.0007, 0.3926] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 200 | 0.1391 [0.0025, 0.3706] | 0.1390 [0.0024, 0.3705] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 250 | 0.1363 [0.0014, 0.3710] | 0.1363 [0.0013, 0.3709] | 2.1978 [0.0000, 5.4945] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 400 | 0.1243 [0.0004, 0.3458] | 0.1243 [0.0004, 0.3458] | 1.0989 [0.0000, 3.2967] |
| IU-Xray | 91 | CausalDDx hybrid 0.045 | 600 | 0.1445 [0.0001, 0.4197] | 0.1445 [0.0000, 0.4197] | 1.0989 [0.0000, 3.2967] |
| IU-Xray | 91 | CausalDDx T025 direct 0.045 | 200 | 0.0935 [0.0035, 0.2464] | 0.0933 [0.0033, 0.2461] | 1.0989 [0.0000, 3.2967] |
| IU-Xray | 91 | CausalDDx T025 direct 0.045 | 600 | 0.0853 [0.0014, 0.2433] | 0.0848 [0.0009, 0.2427] | 1.0989 [0.0000, 3.2967] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 200 | 0.9610 [0.0141, 2.5996] | 0.9607 [0.0139, 2.5994] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 250 | 0.9278 [0.0109, 2.5450] | 0.9276 [0.0107, 2.5448] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 400 | 0.8129 [0.0007, 2.3597] | 0.8128 [0.0007, 2.3595] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx direct 0.045 | 600 | 0.9694 [0.0000, 2.8806] | 0.9694 [0.0000, 2.8805] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx-GRPO-only (ontology) | 200 | 0.9519 [0.0157, 2.5509] | 0.9517 [0.0157, 2.5508] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx-GRPO-only (ontology) | 600 | 1.0046 [0.0045, 2.7495] | 1.0044 [0.0044, 2.7494] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 200 | 0.9719 [0.0158, 2.5987] | 0.9717 [0.0156, 2.5986] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 250 | 0.9533 [0.0085, 2.5980] | 0.9531 [0.0084, 2.5979] | 15.3846 [0.0000, 38.4615] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 400 | 0.8690 [0.0013, 2.4965] | 0.8688 [0.0012, 2.4963] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx hybrid 0.045 | 600 | 1.0114 [0.0001, 2.9821] | 1.0114 [0.0001, 2.9820] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx T025 direct 0.045 | 200 | 0.6423 [0.0146, 1.7660] | 0.6417 [0.0142, 1.7654] | 7.6923 [0.0000, 23.0769] |
| IU-Xray present | 13 | CausalDDx T025 direct 0.045 | 600 | 0.5892 [0.0028, 1.7189] | 0.5884 [0.0021, 1.7181] | 7.6923 [0.0000, 23.0769] |

### Signed development paths

The 20,268 option scores were sealed before the reference join. The replay reproduced the complete result. An independent implementation verified 462 estimates and their available bounds with maximum absolute difference 5.3291e-15. Seal 5d6f5e1a33b8cef2b18289dda775f34bc2c1f23487cd3b609734b74a731802e7. Result c6932639a0eed0956043f2145e57b10c789d97256b70f6de3f98689e7cb72f34. Audit a9f5f7e5b16d4d3e8c5c98b526ff1331908358ef5f83e8e7efd6af9f664eca68.

| Policy | Step | Adapter SHA-256 | Option score SHA-256 |
| --- | --- | --- | --- |
| CausalDDx direct 0.045 | 200 | 98d425d157a3f0a073b7fd6e13d41f15195674f9c288f752b4a87787a6ce5194 | 285d651027100df2f1fe5053cb5c1506fc3d439d49c38ed4c0afd1b42de5e390 |
| CausalDDx direct 0.045 | 250 | be8509c407a17151205807ccccbdfdbbf8dcce3dc97b0096b5ba3f34a84a637d | ac1108a556d19fef3da244eac4ebc50723a2d0146b16e9b4a4411be724419863 |
| CausalDDx direct 0.045 | 400 | dd5ced713b49998545aec7efb75310d6564d02cd2acebba99149bba1ea964c39 | c1345e3a6ad602d90afa0253e582274e102e96434b4360345adf8aa3fe29ff9a |
| CausalDDx direct 0.045 | 600 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 | 040f60a3368ae541059f10b610df247d3a9901622e3bdf833829a9b003b3780c |
| CausalDDx-GRPO-only (ontology) | 200 | 9efe2ca94c3d57da40c5e0663b05349adf6aa88fb5f8be4a093eb24b1e3d2bfb | 2ac2a01eaec04081a96b8e043b87100f676a581604ff746743249755ada84bff |
| CausalDDx-GRPO-only (ontology) | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3fcec2798d55e1068fca1aa7189e2d8120443521a989c31b3566a3d1d4769ce4 |
| CausalDDx hybrid 0.045 | 200 | fde3f5d2e3b91fb0604e878358cf22ffe29daf77c48d1027ce0e6fd576757670 | e641a4c68440ee58df0434f150b0d2f8729da242cc3814d26c7031d007d1fce9 |
| CausalDDx hybrid 0.045 | 250 | ddd944fbe5e916b33f9315ad3fa5e1f8abfa8cf9c0cbf98e3da271b677596f94 | 377978b0c41afd3fc61e18369665ba5790b576e5b84aae5b7b0948f1cd19c3a2 |
| CausalDDx hybrid 0.045 | 400 | b0f951f4527749dde8c10468fd760490452ca1a5465c88597827c441bb7674c0 | 447efe1e6e00cdc8bc2553272a07585c725ca50cecb31a3f6b1383f4240bcff5 |
| CausalDDx hybrid 0.045 | 600 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 | c14f2a5cafa9352a162a112636d445682fb95ab34b47b12e66955dc594fe9b13 |
| CausalDDx T025 direct 0.045 | 200 | b84286505b109e641cbd7bb44a898541547480a11e0832ee31d7d00f53903622 | 92647c2bef27fe5bdd33ad30c6a702c9cd38ae0b27fd81bebe5073520563b515 |
| CausalDDx T025 direct 0.045 | 600 | aee38a39e1a93333b31f58ef00b70a9cac5f82dd02567f53bb170e27e993ce23 | 080874031c356823af95435e49ed695da52d6e35bb94b927a96ed370206eebb2 |

| Guard | SHA-256 |
| --- | --- |
| devloss_q9_audit | 9ad43176a25987f093fae9a782b092980cc27b94b8c731b94948b9d8377376ab |
| devloss_q9_audit_verify | 1c72d1a0f0b2887b2b4ae7147dd05107b45a6bae7ef54011b12f5c18c0735e86 |
| devloss_q9_results | 55cb48f167a0538ad953a0a4c36e70b3225b0cd7b6a4dda993646efdea51fe54 |
| devloss_q9_results_verify | 11dea48b1d97528474c99bbe7bb5043bc6bf0957ff5820dc47c01a9ba6728c74 |
| devloss_q9_seal | 08ccfe81ddad7ba768a8ac46967e764edb80efc5f738051b99d4656944849340 |
| devloss_q9_seal_verify | 9a294a1a89a2bc4ec027ef501b8816f21461e2380d436e19ce152b277c635016 |
| devloss_worker_q9_anchor_direct_g045_200 | 179b8533ab51fcb5355aeb98bba473f80d8b3b9e241446722af477fb869d5876 |
| devloss_worker_q9_anchor_direct_g045_250 | c84db9297929ced7e97784c1f2152b4fcea27ec725169b58b1bc5085ada25053 |
| devloss_worker_q9_anchor_direct_g045_400 | bf121543ee7846c00dc8861d5368bce84426567581c12edab373a833676a9f48 |
| devloss_worker_q9_anchor_direct_g045_600 | a3948e3eb61ee2d310be0a2feafa3b72ffd5f433e86136bf052df1bd9c7705d1 |
| devloss_worker_q9_anchor_hybrid_g045_200 | ad9f84dddbe26d67ef57c3baa27d52b05d75010de23764662d6ad5cadf6e86d4 |
| devloss_worker_q9_anchor_hybrid_g045_250 | 1a8210d02097a39f810e1d0bbff4664cdb716238e6bbb57e311ae09b97337879 |
| devloss_worker_q9_anchor_hybrid_g045_400 | fe26de35b0d9ddc1387b4aef83b322e6bdc07cf2dc8c09a6c627c14cf5ab20d4 |
| devloss_worker_q9_anchor_hybrid_g045_600 | 8b698e9e6aa51c499c8cba6d70e3d13b1dcab299413399a5085d311d03830220 |
| devloss_worker_q9_sonly_ont_v2_200 | 7f55fd45ee2edf3c321f5601655386a3d67b371e282aa44a6900f7d22679f7ac |
| devloss_worker_q9_sonly_ont_v2_600 | 660cf9bdc9b27c893154d384a7bbe885d277fb7f0ac3432b684c07892dda5391 |
| devloss_worker_q9_v2_direct_g045_200 | 80f220458e5788f2b3394a7d517634a71e9db51f04e03a916770aff44d0724ca |
| devloss_worker_q9_v2_direct_g045_600 | cdcf78955395921f3d36dc0271a74f25cdb577c2e1fd977406d10dfd72c7afbd |

## Replay training diagnosis contexts for q9_anchor_hybrid_g045 · 2026-12-24T21:34:28Z

For q9_anchor_hybrid_g045, 88 assigned training diagnosis pairs came from 11 prompt occurrences. The sampled differential contained the literal target on 88 pairs. Mean answer NLL changed by -0.0105 nats over 88 pairs for the sampled path relative to the observation prefix, and by +0.1278 nats over 88 pairs when replacing the target string in a re-encoded differential. These are conditional training measurements with no role in selection.

The fixed queues covered 96 Derm7pt training diagnosis draws from 12 prompt occurrences and 12 distinct training IDs. The answer was correct for 88 draws. Only correct draws assigned a cited and placebo pair during training enter the comparison. No edits were made to the images during this replay. The main scores use all five answer options in a single batch per context and the saved adapter preceding updates 251, 252 and 401. Sampling used the preceding generation snapshot. Only answer tokens contribute to each loss, excluding the closing tag. Raw NLL is in nats. Lower values correspond to greater likelihood. The option NLL renormalizes over the five answers. The top columns require a unique maximum over those five options. No clinical predictions were changed.

0 of the paired draws failed the trace format check. The sampled answer suffix matched exactly in 88 cases. Of the paired draws, 88 had a nonempty differential between the last observation and the answer. Literal mentions appeared in the observation prefix on 0 draws. Re-encoding the intervening text exactly recovered the sampled tokens in 88 cases. The replacement uses “the condition” for each whole-word, case-insensitive occurrence of the target inside the first intervening differential. A total of 88 draws had a replacement, and 0 retained a literal match elsewhere in the intervening text. The neutral string is “Consider the differential diagnosis.” A missing or misaligned context is omitted only from measurements requiring that context. Every contrast uses its own intersection.

| Context | Pairs | Groups | Mean NLL | Median | Prompt-weighted mean | Option NLL | Above 2 | Zero | Target top | Other top | Ties |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 88 | 11 | 0.0136 | 0.0021 | 0.0136 | 0.0109 | 0 | 0 | 88 | 8 | 0 |
| Through last observation | 88 | 11 | 0.0105 | 0.0006 | 0.0105 | 0.0086 | 0 | 0 | 88 | 8 | 0 |
| Empty differential | 88 | 11 | 0.0200 | 0.0012 | 0.0200 | 0.0179 | 0 | 0 | 88 | 8 | 0 |
| Neutral differential | 88 | 11 | 0.0374 | 0.0057 | 0.0374 | 0.0330 | 0 | 0 | 88 | 8 | 0 |
| Exact sampled path | 88 | 11 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 | 8 | 88 | 8 | 0 |
| Re-encoded intervening text | 88 | 11 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 | 8 | 88 | 8 | 0 |
| Literal target replaced | 88 | 11 | 0.1278 | 0.0444 | 0.1278 | 0.1188 | 0 | 0 | 84 | 12 | 0 |

The difference is the first context minus the second. “First only” and “second only” count pairs above 2 nats under just that context. The final column counts changes in the set of top-ranked options, including ties. The all-contexts slice requires all seven paths. Prompt weighting first averages over the available draws within each prompt occurrence.

| Contrast | Slice | Pairs | Groups | Mean | Median | Prompt mean | Option mean | Solo mean | Lower | Higher | First only | Second only | Top changed |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Through last observation minus Direct answer | All available | 88 | 11 | -0.0031 | -0.0005 | -0.0031 | -0.0023 | -0.0029 | 72 | 16 | 0 | 0 | 0 |
| Through last observation minus Direct answer | All contexts | 88 | 11 | -0.0031 | -0.0005 | -0.0031 | -0.0023 | -0.0029 | 72 | 16 | 0 | 0 | 0 |
| Through last observation minus Direct answer | Excluding other | 80 | 10 | -0.0032 | -0.0001 | -0.0032 | -0.0023 | -0.0028 | 64 | 16 | 0 | 0 | 0 |
| Through last observation minus Direct answer | Named with replacement | 80 | 10 | -0.0032 | -0.0001 | -0.0032 | -0.0023 | -0.0028 | 64 | 16 | 0 | 0 | 0 |
| Empty differential minus Through last observation | All available | 88 | 11 | +0.0094 | +0.0006 | +0.0094 | +0.0093 | +0.0099 | 29 | 59 | 0 | 0 | 0 |
| Empty differential minus Through last observation | All contexts | 88 | 11 | +0.0094 | +0.0006 | +0.0094 | +0.0093 | +0.0099 | 29 | 59 | 0 | 0 | 0 |
| Empty differential minus Through last observation | Excluding other | 80 | 10 | +0.0104 | +0.0011 | +0.0104 | +0.0103 | +0.0110 | 21 | 59 | 0 | 0 | 0 |
| Empty differential minus Through last observation | Named with replacement | 80 | 10 | +0.0104 | +0.0011 | +0.0104 | +0.0103 | +0.0110 | 21 | 59 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | All available | 88 | 11 | +0.0269 | +0.0054 | +0.0269 | +0.0244 | +0.0266 | 0 | 88 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | All contexts | 88 | 11 | +0.0269 | +0.0054 | +0.0269 | +0.0244 | +0.0266 | 0 | 88 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | Excluding other | 80 | 10 | +0.0294 | +0.0079 | +0.0294 | +0.0268 | +0.0291 | 0 | 80 | 0 | 0 | 0 |
| Neutral differential minus Through last observation | Named with replacement | 80 | 10 | +0.0294 | +0.0079 | +0.0294 | +0.0268 | +0.0291 | 0 | 80 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | All available | 88 | 11 | -0.0105 | -0.0006 | -0.0105 | -0.0086 | -0.0102 | 88 | 0 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | All contexts | 88 | 11 | -0.0105 | -0.0006 | -0.0105 | -0.0086 | -0.0102 | 88 | 0 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | Excluding other | 80 | 10 | -0.0115 | -0.0005 | -0.0115 | -0.0094 | -0.0111 | 80 | 0 | 0 | 0 | 0 |
| Exact sampled path minus Through last observation | Named with replacement | 80 | 10 | -0.0115 | -0.0005 | -0.0115 | -0.0094 | -0.0111 | 80 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All available | 88 | 11 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | All contexts | 88 | 11 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Excluding other | 80 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Re-encoded intervening text minus Exact sampled path | Named with replacement | 80 | 10 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | +0.0000 | 0 | 0 | 0 | 0 | 0 |
| Literal target replaced minus Re-encoded intervening text | All available | 88 | 11 | +0.1278 | +0.0443 | +0.1278 | +0.1188 | +0.1255 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | All contexts | 88 | 11 | +0.1278 | +0.0443 | +0.1278 | +0.1188 | +0.1255 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | Excluding other | 80 | 10 | +0.1402 | +0.0556 | +0.1402 | +0.1304 | +0.1377 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Re-encoded intervening text | Named with replacement | 80 | 10 | +0.1402 | +0.0556 | +0.1402 | +0.1304 | +0.1377 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | All available | 88 | 11 | +0.1173 | +0.0437 | +0.1173 | +0.1102 | +0.1153 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | All contexts | 88 | 11 | +0.1173 | +0.0437 | +0.1173 | +0.1102 | +0.1153 | 0 | 88 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | Excluding other | 80 | 10 | +0.1288 | +0.0539 | +0.1288 | +0.1211 | +0.1266 | 0 | 80 | 0 | 0 | 4 |
| Literal target replaced minus Through last observation | Named with replacement | 80 | 10 | +0.1288 | +0.0539 | +0.1288 | +0.1211 | +0.1266 | 0 | 80 | 0 | 0 | 4 |

| Slice | Pairs | Groups | Mentions | Logged above 2 | Direct | Observation | Empty | Neutral | Sampled | Re-encoded | Replaced |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Update 251 | 32 | 4 | 32 | 0 | 0.0119 | 0.0049 | 0.0131 | 0.0345 | 0.0000 | 0.0000 | 0.1021 |
| Update 252 | 32 | 4 | 32 | 0 | 0.0255 | 0.0240 | 0.0417 | 0.0682 | 0.0000 | 0.0000 | 0.2492 |
| Update 401 | 24 | 3 | 24 | 0 | 0.0001 | 0.0000 | 0.0000 | 0.0001 | 0.0000 | 0.0000 | 0.0004 |
| Target in differential | 88 | 11 | 88 | 0 | 0.0136 | 0.0105 | 0.0200 | 0.0374 | 0.0000 | 0.0000 | 0.1278 |
| Differential without literal target | 0 | 0 | 0 | 0 | — | — | — | — | — | — | — |
| melanoma | 8 | 1 | 8 | 0 | 0.0006 | 0.0002 | 0.0018 | 0.0021 | 0.0000 | 0.0000 | 0.0098 |
| nevus | 56 | 7 | 56 | 0 | 0.0109 | 0.0089 | 0.0100 | 0.0227 | 0.0000 | 0.0000 | 0.0663 |
| basal cell carcinoma | 8 | 1 | 8 | 0 | 0.0298 | 0.0376 | 0.1032 | 0.1472 | 0.0000 | 0.0000 | 0.7176 |
| seborrheic keratosis | 8 | 1 | 8 | 0 | 0.0395 | 0.0149 | 0.0442 | 0.1011 | 0.0000 | 0.0000 | 0.2110 |
| other | 8 | 1 | 8 | 0 | 0.0034 | 0.0007 | 0.0005 | 0.0020 | 0.0000 | 0.0000 | 0.0036 |

| Context | Pairs | Five options | Single target | Mean absolute gap | Maximum absolute gap | Crossings of 2 |
| --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 88 | 0.0136 | 0.0131 | 0.0008 | 0.0064 | 0 |
| Through last observation | 88 | 0.0105 | 0.0102 | 0.0009 | 0.0321 | 0 |
| Empty differential | 88 | 0.0200 | 0.0202 | 0.0005 | 0.0059 | 0 |
| Neutral differential | 88 | 0.0374 | 0.0368 | 0.0021 | 0.0210 | 0 |
| Exact sampled path | 88 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Re-encoded intervening text | 88 | 0.0000 | 0.0000 | 0.0000 | 0.0000 | 0 |
| Literal target replaced | 88 | 0.1278 | 0.1255 | 0.0080 | 0.0893 | 0 |

The registered training prefix for this arm is through last observation. Its five-option replay differed from the recorded three-view intact score by 0.0005 nats in mean absolute error and 0.0155 at maximum, with 0 changes in whether NLL exceeded 2. The single-target replay separately checks batch-shape sensitivity. The replay uses the same LoRA tensors and cached unedited image features, with different batch composition. Its numbers cannot replace the logged training derivatives.

The explicit target string can expose the answer. Replacing it can change sentence length, grammar and semantics. Literal matching misses synonyms, and “other” is ambiguous. A single prompt can supply multiple correlated draws. Consequently these diagnostics alone establish neither a grounding benefit nor a clinical effect. The independent reduction checked 2709 fields with a maximum absolute discrepancy of 2.22e-16.

| File or job | SHA-256 |
| --- | --- |
| Plan | bdc816ef07bacdb7b3463bbfb8482980a95a116b9c83dcf9b211c9a5e55d6690 |
| Input summary | 28de6a514c74d315616fdd8ffb8c5d8a442a4924415ab461dd6727dc2fd1ea80 |
| Aggregate | e713cb18b09913bae4e3f02a6bab40a9317f7d27e85a16ecdc4f35ab2d0b7120 |
| Independent audit | d610465d4bf7f8f829d9cf4d53fbc02d301f1e111784f73a2ab2d56010e073b8 |
| q9_anchor_hybrid_g045_250_joint | f9a0eb2d5b73cffdca9e3e4a0d004e2f3ce55d0f8a7b00a09a2e5b2404613b15 |
| q9_anchor_hybrid_g045_250_single | 5d31562eaff29017022de2fad6cb217ce305502cd0c978e5b92847a857200d6c |
| q9_anchor_hybrid_g045_251_joint | 0d57c5e99bbe1fc8a2a8e458b04f911439d6937d1c556a01382c35d901e62fd3 |
| q9_anchor_hybrid_g045_251_single | 544ce263e2bb797ed9d7b6d8652468a2314cf8b7267783a002c47fcdcfe8e5c2 |
| q9_anchor_hybrid_g045_400_joint | 76c42fcef01bd8ab871c9351ea0f94de21fcae32b9a0e0530feccf1a0cf8ae24 |
| q9_anchor_hybrid_g045_400_single | 95d74e4577290c217d551fb6480d2e57586470b1ecbecc02c97513717ae180da |
| dx_context_q9_anchor_hybrid_g045_600 | 8f96bf79d6829cda9b509c61f21603e285406e54650177c276044ebe2c7023c6 |
| dx_context_q9_anchor_hybrid_g045_600_verify | 200a7cdfa1eae5f3b325bc216c1c913c34e3e8fccd2d00a19ef7f4423cc1235c |
| dx_independent_q9_anchor_hybrid_g045 | a894746a94d08ccd6eccb25313fb6559323956e9d6b3da30c3e102f619c6f7b9 |
| dx_summary_q9_anchor_hybrid_g045 | 87170d0eb07850240d871d55869445e4548884441aa4c23bb20174b927559c09 |
| dx_summary_q9_anchor_hybrid_g045_verify | 6c388e94d5dfef35c93d5c2da975c8f9b6d0f915c62af8faf5230b0a6ced61b3 |
| dx_worker_q9_anchor_hybrid_g045_250_joint | 538920fe5623e6713a777313809ac7c59d0f6f189e91bfada7880c835987537e |
| dx_worker_q9_anchor_hybrid_g045_250_single | 1c3a07256458c6ff0d56dbfa1af656204b008c6c36d3f0154856094d36de7738 |
| dx_worker_q9_anchor_hybrid_g045_251_joint | 8511dc34173f5115a6af8cd6e29fde5064289efc6cf0a0e4103f99f0c269dea1 |
| dx_worker_q9_anchor_hybrid_g045_251_single | 6fb3fd4395eafddef69fad2e92a07d64bb5cef6e5b23daedc95cf4e7f905e4ff |
| dx_worker_q9_anchor_hybrid_g045_400_joint | 4f7776512fc90b1fc5dbd54ab9e201439e5734384743d1efef4db4e14da85581 |
| dx_worker_q9_anchor_hybrid_g045_400_single | 9ab29837f7ac4f36b89568813f8ba9f88f992f276e982c191236d337e081fbaf |

## Verify first answers for q9_anchor_hybrid_g045 · 2026-12-24T21:35:30Z

Qwen3.5-9B with CausalDDx-Anchor-hybrid-045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 874 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 147 | 51.39 | 21.65 | 24.70 | 9.90 | — | — |
| Derm7pt | structured | 395 | 0 | 75.19 | 59.61 | 58.61 | 58.42 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.19 | 59.61 | 58.61 | 58.42 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.84 | — | 50.07 | — | 92.59 | 58.24 |
| Derm7pt checklist | structured | 2765 | 0 | 81.81 | — | 48.29 | — | 93.71 | 56.45 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.81 | — | 48.29 | — | 93.71 | 56.45 |
| SkinCon | raw | 31008 | 0 | 93.31 | — | 32.84 | — | 93.93 | 62.01 |
| SkinCon | structured | 31008 | 0 | 93.70 | — | 33.19 | — | 94.47 | 62.93 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.70 | — | 33.19 | — | 94.47 | 62.93 |
| IU-Xray | raw | 607 | 0 | 98.35 | — | 62.63 | — | 99.64 | 89.58 |
| IU-Xray | structured | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.02 | — | 57.76 | — | 99.64 | 87.23 |
| MedThinkVQA | raw | 720 | 645 | 4.72 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.47 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.47 | — | — | — | — | — |
| DDI | raw | 656 | 29 | 59.91 | 62.29 | 58.69 | 67.25 | — | — |
| DDI V–VI | raw | 207 | 19 | 56.52 | 54.25 | 53.78 | 50.00 | — | — |
| DDI | structured | 656 | 0 | 64.18 | 65.17 | 60.86 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 63.29 | 60.10 | 57.03 | 54.17 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.18 | 65.17 | 60.86 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 63.29 | 60.10 | 57.03 | 54.17 | — | — |
| Fitzpatrick17k | raw | 3000 | 53 | 76.97 | 76.97 | 77.46 | 68.13 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.60 | 77.60 | 77.40 | 68.20 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.60 | 77.60 | 77.40 | 68.20 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5. Prediction set 77bd9b46b1f268bad9e1a43bbe2dceefe83b6017cfb7be286b70f4c8437a9ede. Clinical replay bd48ba748624b3817fd75651145b427583580521d82eb676d6a3ca4917abbff7.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 79b4fc98f24d32b1d54ee851ed4e6402b0250174185273915f10ba124fa8906d | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | 546d9bbea06e9721363166f419978c9b54444739bb8d225013d44fd6adfe9e44 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | d1a7efdb358ee5bd4227604b010882a516a12e5d352a5378b7b28634613b7455 | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 77c55ba6c8a652a28d592e77365257d69c6b584f73feb25b5e1539f0f522a625 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | e6e55ba88263b64ce2692159044d251efc0395c8daa55ead4ff4f40bdde81083 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 9a0347d1c60c5dd1cd345654793a82bd224dbcacdeae955ec818145aa32e8e0c | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | d6681168f555c9c8da8ceff023eb4e6dac072e884c7dacf4eb5573ac5020351b | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Audit seven GPU timelines through clinical inference · 2026-12-24T21:35:46Z

Across seven GPUs from 2026-12-24T08:31:54.000Z through the end of clinical inference at 2026-12-24T21:34:16.501Z, the wall-time weighted utilization was 68.25%. The four completed training windows averaged 70.33%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 11.1723 | 70.334 | 100.000 | 22.787 | 55.0056 |
| Clinical | 1.7380 | 58.680 | 100.000 | 31.167 | 7.1389 |
| Keepalive | 0.0399 | 51.694 | 100.000 | 17.980 | 0.1444 |
| Other | 0.0894 | 0.643 | 100.000 | 98.950 | 0.0040 |
| All | 13.0396 | 68.246 | 100.000 | 24.412 | 62.2930 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 9a02601f29e07fb1a577385cc9b9343a58aba511996a891c2b28b7a657864df3. Raw one-second input 3a9d5435eef5c791ecd04aae70cb1d67ea07b7d30d36ffdd06796ed4981e6841. Raw ten-second input 0a9ccf04f751de4e5dc9649596fe0688a678897d3b10bdc779f0fc2530143658. Keepalive log 781547fff519bcb3591267ab6e505e19e4131e6bf26ce8801ddf59b58586b53a.

## Separate clinical and concurrent work on the seven devices · 2026-12-24T21:36:26Z

The seven cards averaged 58.68% utilization over the four clinical windows and 74.56% during the clinical child processes themselves. The six devices outside each final shard supplied 5.11914 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 3.32832 GPU-hours, or 65.02% of the available time. Those jobs are reported separately below.

| Arm | Final device | Elapsed min | Released GPU-h | Reassigned GPU-h | Assigned % | Auxiliary jobs | Maximum overrun s | Window utilization % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | 5 | 26.44 | 1.30027 | 0.64439 | 49.56 | 24 | 0.000 | 51.74 |
| mg4_anchor_hybrid_g040 | 4 | 27.25 | 1.34253 | 0.98107 | 73.08 | 30 | 0.000 | 56.14 |
| q9_anchor_direct_g045 | 2 | 25.21 | 1.23995 | 0.69329 | 55.91 | 24 | 0.000 | 61.67 |
| q9_anchor_hybrid_g045 | 0 | 25.38 | 1.23639 | 1.00957 | 81.66 | 30 | 40.477 | 65.67 |

| Activity | Allocated GPU-h | Observed GPU-h | Coverage % | Utilization integral GPU-h | Utilization % | Time at zero % | Mean memory % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Visual edits at diagnosis mentions | 0.18664 | 0.18664 | 100.00 | 0.04731 | 25.35 | 52.32 | 12.64 |
| Repeat on a different device | 0.20141 | 0.20141 | 100.00 | 0.06510 | 32.32 | 48.98 | 17.12 |
| Initial clinical ranks | 6.17605 | 6.17605 | 100.00 | 4.60517 | 74.56 | 14.62 | 83.18 |
| Last clinical rank | 0.86978 | 0.86978 | 100.00 | 0.64809 | 74.51 | 14.52 | 85.00 |
| Development generation | 0.65441 | 0.65441 | 100.00 | 0.29667 | 45.33 | 47.73 | 56.12 |
| Gradient comparison | 1.11795 | 1.11795 | 100.00 | 0.79294 | 70.93 | 14.18 | 42.70 |
| Development likelihood | 0.76285 | 0.76285 | 100.00 | 0.54311 | 71.19 | 16.18 | 24.86 |
| Training context replay | 0.40505 | 0.40505 | 100.00 | 0.13164 | 32.50 | 47.63 | 16.97 |
| Released outside named work | 1.79082 | 1.79082 | 100.00 | 0.00886 | 0.49 | 99.28 | 0.18 |
| Startup and transitions | 0.00093 | 0.00093 | 100.00 | 0.00005 | 5.24 | 90.18 | 0.00 |
| Entire clinical windows | 12.16591 | 12.16591 | 100.00 | 7.13893 | 58.68 | 31.17 | 57.88 |

Each clinical process was observed by Linux process descriptor. Process start times use kernel birth ticks and exit times use descriptor readiness. The process windows include startup and shutdown. For the six devices outside the final rank, released time begins at the exit of each initial process and ends when the clinical guard closes. The auxiliary guards identify a single device each. Their windows are clipped to the clinical guard for this accounting. A positive overrun denotes work continuing past that boundary. Intervals outside named work can include dispatch latency. Every card interval is counted once.

One-second hardware counters are integrated by duration. The independent ten-second series supplements gaps longer than three seconds. After merging, gaps over thirty seconds are excluded. The time integral of observed utilization does not identify kernels, energy or useful operations. We verified each profile by byte replay. All figures concern scheduling only.

| Arm | Clinical process timings | Window accounting | One-second samples | Ten-second samples |
| --- | --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | f0849e79ccce087b60109a0c0508fdc77f8531bd9802335f326a6eea58ed9b2c | 3802ba401ebebd5273453fe1a7052c5b8c9a7e12e2f0b4e42e9e479d1ed94a7c | 2f694711933d44d3f0f789819c0e828157aac2b95848948c1b0986f8d61438a8 | a2fe2c4ebbfd25cc253132b900f891f65f507ee6a91ad6161988c1e919afb82d |
| mg4_anchor_hybrid_g040 | e19472e96c284cb7408f0f32cbdfe66640a6a3a4b4ce28b93c0841edeadcbaab | c2588e2f2c63d64404431295eb0b4f751f29c4e74367e28b3466db418e47109d | 3a7988e624f296e07a02b7573ff29228231787e6cc5457b0cc975ef571948244 | 18149113c18d59b3376e42d76bd00c82764e6f51ddcebfb7e099085d5dc18265 |
| q9_anchor_direct_g045 | 67b17282b27c2a851c14540445854dbaf8d2cd8be163bd9f9a1b713b688992d0 | d76ccd949f371aa404282bbd08fa6c3d8cceb18660f17c7d755d6e2cd190d71f | e3c976129b813eee4b875c432eefa34591cc03b8edab08ab9f76bc6bd814f567 | 15bfd81b15103e8ee2116fc41de16f72896a5e95f909aa721a0181e5a12c7b49 |
| q9_anchor_hybrid_g045 | ae35bd43f47647a25d9e76a8f78fd7c6025fc2dac40a247e4e1499145c5f9a8b | 128c7e8c410b7f2bd2d17a7c33c232382bb02a918f808e540c6da915ed3cfede | e660e53811be979e987b08591febb6b809d18517cb55ebf415c84be365ec5f36 | 0b19941abb2ea4d613040092f0fab4e898909bd4f84ecd327413679c39feb5fa |

## Pair clinical outcomes for q9_anchor_hybrid_g045 · 2026-12-24T21:36:45Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 47eb117dc51382d1347dea9e11963d64e85dd17a28c501f8068d2ca90af440d8.

### Qwen CausalDDx in-domain hybrid 0.045 minus Qwen Outcome-GRPO

Internal IDs `q9_anchor_hybrid_g045` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 57.20 | +2.41 [-1.47, +6.83] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.76 | +2.85 [-0.96, +7.27] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 60.40 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 61.98 | -5.53 [-8.25, -3.12] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 89.21 | +4.50 [+3.47, +5.55] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 62.85 | +0.09 [-0.41, +0.59] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 94.42 | +0.06 [-0.05, +0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 65.59 | +0.17 [-0.33, +0.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 93.58 | +0.15 [+0.02, +0.27] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.28 | +1.33 [-1.11, +3.95] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 97.44 | -0.27 [-0.47, -0.08] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 64.18 | 61.74 | +2.44 [+0.15, +4.88] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.85 | +0.32 [-2.54, +3.15] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.09, +0.61] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 59.04 | +1.06 [-4.59, +6.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-14.55, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 77.67 | -0.07 [-1.03, +0.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 77.67 | -0.07 [-1.01, +0.88] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 70.20 | -2.00 [-3.55, -0.53] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 21.27 | +30.13 [+26.33, +33.92] |
| Derm7pt | BAcc | 395 | 395 | 21.65 | 9.56 | +12.09 [+10.09, +14.42] |
| Derm7pt | Macro F1 | 395 | 395 | 24.70 | 14.98 | +9.72 [+6.83, +12.89] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 9.90 | +0.00 [-2.97, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.24 | 61.95 | -3.72 [-6.19, -1.40] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.59 | 88.00 | +4.60 [+3.58, +5.64] |
| SkinCon | Positive F1 | 31008 | 644 | 62.01 | 62.00 | +0.02 [-0.50, +0.53] |
| SkinCon | Specificity | 31008 | 644 | 93.93 | 94.04 | -0.11 [-0.21, -0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 64.91 | +0.12 [-0.39, +0.62] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.22 | 93.25 | -0.02 [-0.14, +0.09] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.37 | 28.04 | +1.34 [-0.77, +3.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 96.90 | -0.43 [-0.64, -0.24] |
| IU-Xray | Positive F1 | 607 | 338 | 89.58 | 87.23 | +2.35 [+0.00, +6.14] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.72 | 5.28 | -0.56 [-1.39, +0.14] |
| DDI | Acc | 656 | 656 | 59.91 | 58.54 | +1.37 [-0.76, +3.51] |
| DDI | BAcc | 656 | 656 | 62.29 | 62.49 | -0.21 [-2.59, +2.13] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 70.76 | -3.51 [-7.59, +0.00] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 54.59 | +1.93 [-2.42, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 54.25 | 54.44 | -0.20 [-5.76, +5.28] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.29, +5.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 75.63 | +1.33 [+0.40, +2.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 75.63 | +1.33 [+0.41, +2.23] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 67.20 | +0.93 [-0.59, +2.37] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 74.94 | +0.25 [-1.77, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 57.20 | +2.41 [-1.47, +6.83] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 55.59 | +3.01 [-0.94, +7.66] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 60.40 | -1.98 [-6.93, +2.97] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 61.98 | -5.53 [-8.25, -3.12] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 89.21 | +4.50 [+3.47, +5.55] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 62.85 | +0.09 [-0.41, +0.59] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 94.42 | +0.06 [-0.05, +0.17] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 65.59 | +0.17 [-0.33, +0.68] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 93.58 | +0.15 [+0.02, +0.27] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.28 | +1.33 [-1.11, +3.95] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 97.44 | -0.27 [-0.47, -0.08] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.33 | +0.14 [-0.83, +1.11] |
| DDI | Acc | 656 | 656 | 64.18 | 61.74 | +2.44 [+0.15, +4.88] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.85 | +0.32 [-2.54, +3.15] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.09, +0.61] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 59.04 | +1.06 [-4.59, +6.73] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 58.33 | -4.17 [-14.55, +5.88] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 77.67 | -0.07 [-1.03, +0.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 77.67 | -0.07 [-1.01, +0.88] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 70.20 | -2.00 [-3.55, -0.53] |

### Qwen CausalDDx in-domain hybrid 0.045 minus Qwen CausalDDx-GRPO-only (ontology)

Internal IDs `q9_anchor_hybrid_g045` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 61.58 | -1.97 [-6.05, +2.58] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 58.61 | -0.00 [-4.24, +4.69] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 67.33 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 58.00 | -1.55 [-3.38, +0.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 93.90 | -0.19 [-0.84, +0.45] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 64.52 | -1.59 [-2.19, -0.98] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 95.30 | -0.82 [-0.94, -0.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 67.13 | -1.37 [-1.95, -0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 94.50 | -0.77 [-0.90, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.57 | +1.04 [-2.18, +4.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 98.17 | -1.00 [-1.26, -0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.28, +0.83] |
| DDI | Acc | 656 | 656 | 64.18 | 58.99 | +5.18 [+2.90, +7.47] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.13 | +1.04 [-1.44, +3.35] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-11.70, -3.93] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.97, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 61.01 | -0.90 [-6.46, +4.04] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.45, -4.08] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 78.87 | -1.27 [-2.13, -0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 78.87 | -1.27 [-2.11, -0.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 74.53 | -6.33 [-7.70, -5.05] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 29.11 | +22.28 [+18.23, +26.33] |
| Derm7pt | BAcc | 395 | 395 | 21.65 | 15.02 | +6.63 [+4.07, +9.25] |
| Derm7pt | Macro F1 | 395 | 395 | 24.70 | 22.31 | +2.39 [-1.12, +6.13] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 26.73 | -16.83 [-24.75, -9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.24 | 57.67 | +0.56 [-1.19, +2.26] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.59 | 92.98 | -0.39 [-1.09, +0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 62.01 | 64.15 | -2.14 [-2.81, -1.47] |
| SkinCon | Specificity | 31008 | 644 | 93.93 | 94.99 | -1.07 [-1.20, -0.93] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 66.81 | -1.77 [-2.41, -1.13] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.22 | 94.23 | -1.00 [-1.15, -0.86] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.37 | 30.27 | -0.90 [-3.99, +2.41] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 97.76 | -1.29 [-1.59, -1.00] |
| IU-Xray | Positive F1 | 607 | 338 | 89.58 | 86.02 | +3.56 [+0.00, +8.32] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.72 | 3.47 | +1.25 [+0.56, +2.08] |
| DDI | Acc | 656 | 656 | 59.91 | 52.90 | +7.01 [+4.57, +9.45] |
| DDI | BAcc | 656 | 656 | 62.29 | 58.30 | +3.99 [+1.61, +6.33] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-6.06, +1.22] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 46.86 | +9.66 [+4.83, +14.98] |
| DDI-V-VI | BAcc | 207 | 207 | 54.25 | 49.41 | +4.83 [-0.97, +10.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 54.17 | -4.17 [-14.58, +5.66] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 74.07 | +2.90 [+1.93, +3.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 74.07 | +2.90 [+1.94, +3.87] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 68.13 | +0.00 [-1.48, +1.50] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 75.95 | -0.76 [-3.54, +2.03] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 61.58 | -1.97 [-6.05, +2.58] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 58.61 | -0.00 [-4.24, +4.69] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 67.33 | -8.91 [-14.85, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 58.00 | -1.55 [-3.38, +0.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 93.90 | -0.19 [-0.84, +0.45] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 64.52 | -1.59 [-2.19, -0.98] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 95.30 | -0.82 [-0.94, -0.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 67.13 | -1.37 [-1.95, -0.78] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 94.50 | -0.77 [-0.90, -0.65] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.57 | +1.04 [-2.18, +4.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 98.17 | -1.00 [-1.26, -0.76] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 86.02 | +1.21 [+0.00, +4.29] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 43.19 | +0.28 [-0.28, +0.83] |
| DDI | Acc | 656 | 656 | 64.18 | 58.99 | +5.18 [+2.90, +7.47] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.13 | +1.04 [-1.44, +3.35] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-11.70, -3.93] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.97, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 61.01 | -0.90 [-6.46, +4.04] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 66.67 | -12.50 [-22.45, -4.08] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 78.87 | -1.27 [-2.13, -0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 78.87 | -1.27 [-2.11, -0.42] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 74.53 | -6.33 [-7.70, -5.05] |

### Qwen CausalDDx in-domain hybrid 0.045 minus Qwen CausalDDx v1

Internal IDs `q9_anchor_hybrid_g045` and `q9_cfbind_g045_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 72.15 | +3.04 [-0.25, +6.33] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 63.00 | -3.39 [-9.18, +2.13] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 57.67 | +0.94 [-3.65, +5.23] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 63.37 | -4.95 [-10.92, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 59.85 | -3.40 [-5.33, -1.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 92.35 | +1.36 [+0.78, +1.98] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 62.08 | +0.86 [+0.39, +1.33] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 94.11 | +0.37 [+0.27, +0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 64.98 | +0.78 [+0.30, +1.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 93.35 | +0.37 [+0.26, +0.48] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.97 | +0.65 [-1.51, +2.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 96.83 | +0.33 [+0.16, +0.51] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 88.42 | -1.19 [-4.23, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-1.94, +0.28] |
| DDI | Acc | 656 | 656 | 64.18 | 62.65 | +1.52 [-0.30, +3.51] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.90 | +0.27 [-2.18, +2.64] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-6.70, +1.79] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.45, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 58.84 | +1.26 [-4.09, +6.65] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-10.17, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 77.90 | -0.30 [-1.07, +0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 77.90 | -0.30 [-1.06, +0.45] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 70.53 | -2.33 [-3.53, -1.14] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 51.39 | 48.35 | +3.04 [-1.27, +7.34] |
| Derm7pt | BAcc | 395 | 395 | 21.65 | 32.34 | -10.69 [-15.05, -6.52] |
| Derm7pt | Macro F1 | 395 | 395 | 24.70 | 32.26 | -7.56 [-12.96, -2.67] |
| Derm7pt | Sensitivity | 395 | 395 | 9.90 | 30.69 | -20.79 [-29.70, -12.87] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 58.24 | 61.38 | -3.14 [-5.32, -1.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 92.59 | 89.45 | +3.15 [+2.38, +3.99] |
| SkinCon | Positive F1 | 31008 | 644 | 62.01 | 60.22 | +1.79 [+1.30, +2.27] |
| SkinCon | Specificity | 31008 | 644 | 93.93 | 93.15 | +0.78 [+0.66, +0.89] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.04 | 63.29 | +1.75 [+1.28, +2.21] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.22 | 92.45 | +0.77 [+0.64, +0.90] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.37 | 29.83 | -0.45 [-2.92, +1.68] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.47 | 95.67 | +0.80 [+0.57, +1.04] |
| IU-Xray | Positive F1 | 607 | 338 | 89.58 | 87.76 | +1.83 [+0.00, +4.97] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.28 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 4.72 | 7.36 | -2.64 [-3.89, -1.53] |
| DDI | Acc | 656 | 656 | 59.91 | 50.91 | +8.99 [+6.40, +11.74] |
| DDI | BAcc | 656 | 656 | 62.29 | 56.39 | +5.89 [+3.53, +8.28] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 67.84 | -0.58 [-4.05, +2.86] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 39.13 | +17.39 [+12.08, +23.19] |
| DDI-V-VI | BAcc | 207 | 207 | 54.25 | 41.47 | +12.78 [+8.59, +17.41] |
| DDI-V-VI | Sensitivity | 207 | 207 | 50.00 | 45.83 | +4.17 [+0.00, +10.87] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.97 | 68.43 | +8.53 [+7.33, +9.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.97 | 68.43 | +8.53 [+7.34, +9.67] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.13 | 60.40 | +7.73 [+6.05, +9.41] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.19 | 72.15 | +3.04 [-0.25, +6.33] |
| Derm7pt | BAcc | 395 | 395 | 59.61 | 63.00 | -3.39 [-9.18, +2.13] |
| Derm7pt | Macro F1 | 395 | 395 | 58.61 | 57.67 | +0.94 [-3.65, +5.23] |
| Derm7pt | Sensitivity | 395 | 395 | 58.42 | 63.37 | -4.95 [-10.92, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 56.45 | 59.85 | -3.40 [-5.33, -1.65] |
| Derm7pt_findings | Specificity | 2765 | 395 | 93.71 | 92.35 | +1.36 [+0.78, +1.98] |
| SkinCon | Positive F1 | 31008 | 644 | 62.93 | 62.08 | +0.86 [+0.39, +1.33] |
| SkinCon | Specificity | 31008 | 644 | 94.47 | 94.11 | +0.37 [+0.27, +0.47] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.76 | 64.98 | +0.78 [+0.30, +1.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.73 | 93.35 | +0.37 [+0.26, +0.48] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 29.61 | 28.97 | +0.65 [-1.51, +2.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 97.17 | 96.83 | +0.33 [+0.16, +0.51] |
| IU-Xray | Positive F1 | 607 | 338 | 87.23 | 88.42 | -1.19 [-4.23, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.47 | 44.31 | -0.83 [-1.94, +0.28] |
| DDI | Acc | 656 | 656 | 64.18 | 62.65 | +1.52 [-0.30, +3.51] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.90 | +0.27 [-2.18, +2.64] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-6.70, +1.79] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.45, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 60.10 | 58.84 | +1.26 [-4.09, +6.65] |
| DDI-V-VI | Sensitivity | 207 | 207 | 54.17 | 54.17 | +0.00 [-10.17, +10.20] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.60 | 77.90 | -0.30 [-1.07, +0.47] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.60 | 77.90 | -0.30 [-1.06, +0.45] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.20 | 70.53 | -2.33 [-3.53, -1.14] |

## Check counterfactual training edits at two diagnosis mentions on q9 · 2026-12-24T21:37:09Z

This exploratory check reuses the original training image tokens, signed assignments and frozen editor. All three image conditions within a row share exactly the same language input. The first occurrence and the final answer preserve their sampled text. The two constructed alternatives restrict the context to the answer tag or the sampled observations and the answer tag. The label is the emitted correct diagnosis. No model update or policy selection used these results.

Each contrast subtracts the cited score from the placebo score. A positive probability difference means that the label was more probable under the unmentioned control edit. These are full label sequence probabilities, without five-way normalization. We average paired draws within an occurrence before giving equal weight to occurrences. Log contrasts and negative log likelihoods use nats. Both caps exceeded means intact NLL above 2 and uncapped contrast loss above 1. The reordered pass swaps the edited inputs, restores their identities and sums token scores in double precision. Its first-token column uses only the first label token.

The eligible population is small and conditional on correct sampled responses. A difference across contexts may reflect the prefix, tokenization or order of presentation. The first literal name need not represent the timing of a clinical decision. These figures are descriptive training diagnostics and are separate from the locked reciprocal crossover on clinical data.

### q9_anchor_direct_g045

Of 88 assigned correct training responses, 88 from 11 prompt occurrences had all four contexts aligned. Exclusions were none. Identical label token IDs at the two sampled locations were available for 0 draws.

| Label location | NLL | NLL per token | Intact above 2 (%) | Both caps exceeded (%) | Log contrast | Probability difference (pp) | Reordered difference (pp) | First-token difference (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer (training context) | 0.011497 | 0.0042825 | 0 | 0 | 0.011807 | 1.4465 | 1.4465 | 1.4464 |
| Observation to answer | 0.0098731 | 0.0036001 | 0 | 0 | 0.0066437 | 0.59797 | 0.59797 | 0.59778 |
| First name in differential | 0.0013555 | 0.00074517 | 0 | 0 | 0.015392 | 1.3634 | 1.3634 | 1.3629 |
| Answer after differential | 1.6895e-05 | 6.8277e-06 | 0 | 0 | -5.1203e-07 | -5.12e-05 | -5.12e-05 | -5.7296e-05 |

| Training subset | Draws | Occurrences | Direct (pp) | Observation (pp) | First mention (pp) | Final answer (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| All | 88 | 11 | 1.4465 | 0.59797 | 1.3634 | -5.12e-05 |
| Excluding other | 80 | 10 | 0.32057 | 0.47934 | 0.28004 | -5.6321e-05 |
| Cited present | 15 | 3 | 3.2117 | 0.91167 | 0.43867 | -0.00044452 |
| Cited absent | 73 | 10 | 0.78905 | 0.94882 | 1.4726 | -8.8755e-06 |
| Identical label token IDs | 0 | 0 | — | — | — | — |

The largest log probability difference after swapping the two edited views and independently accumulating the token scores was 1.4142e-09 nats. The largest absolute difference from an original training log probability in the corresponding context was 0.077539 nats. The one-pair replay and the original microbatches can differ numerically. The independent SQL reduction checked 160 estimates with maximum absolute error 0.

Verified summary 9b53989897541197a13c2a784c50b04c2251d02e1c084e5773149c470a852107.

### q9_anchor_hybrid_g045

Of 88 assigned correct training responses, 88 from 11 prompt occurrences had all four contexts aligned. Exclusions were none. Identical label token IDs at the two sampled locations were available for 0 draws.

| Label location | NLL | NLL per token | Intact above 2 (%) | Both caps exceeded (%) | Log contrast | Probability difference (pp) | Reordered difference (pp) | First-token difference (pp) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Direct answer | 0.013181 | 0.0047129 | 0 | 0 | 0.06602 | 4.4956 | 4.4956 | 4.4953 |
| Observation to answer (training context) | 0.0103 | 0.0038032 | 0 | 0 | 0.02773 | 2.1495 | 2.1495 | 2.1493 |
| First name in differential | 0.002074 | 0.0012463 | 0 | 0 | 0.049744 | 3.6688 | 3.6688 | 3.6681 |
| Answer after differential | 1.8526e-05 | 7.6962e-06 | 0 | 0 | -4.0776e-07 | -4.0777e-05 | -4.0777e-05 | -4.5653e-05 |

| Training subset | Draws | Occurrences | Direct (pp) | Observation (pp) | First mention (pp) | Final answer (pp) |
| --- | --- | --- | --- | --- | --- | --- |
| All | 88 | 11 | 4.4956 | 2.1495 | 3.6688 | -4.0777e-05 |
| Excluding other | 80 | 10 | 3.3619 | 2.149 | 1.178 | -4.4854e-05 |
| Cited present | 17 | 3 | -2.772 | -2.7061 | 0.097314 | -0.00057464 |
| Cited absent | 71 | 10 | 4.7823 | 3.0442 | 4.0274 | 2.3091e-05 |
| Identical label token IDs | 0 | 0 | — | — | — | — |

The largest log probability difference after swapping the two edited views and independently accumulating the token scores was 2.3998e-09 nats. The largest absolute difference from an original training log probability in the corresponding context was 0.074646 nats. The one-pair replay and the original microbatches can differ numerically. The independent SQL reduction checked 160 estimates with maximum absolute error 0.

Verified summary b52c7657326a830689ce89b6f6729d573e4236653c4b22aeb4bf7be5606730f0.

| Arm | Checkpoint | Device | Worker SHA-256 | Guard SHA-256 |
| --- | --- | --- | --- | --- |
| q9_anchor_direct_g045 | 250 | 1 | d994e5c9774dbed20320c4f60b9f765c11ef3976ac4f80de69d2381aed4683a4 | ae7a3dc640346d29bf41130cc5a889c308dc726d06241c197701da1621535e8d |
| q9_anchor_direct_g045 | 251 | 2 | 15ca04980b878b2864a0821f62e806ec6cbc554e488a82ce54a584ebd9f51390 | 4bed25b9838a0c6d0e7e0a3f94c7820751b6dbb5be69dfc2089f98b07a6e5223 |
| q9_anchor_direct_g045 | 400 | 3 | 14b1f182dfdb063fa6d390ced84f46147275fe8870cbeba3c3c1b67554ccf13b | 3673917d4d810746c4f1a4f2c938ecdd8e155f3549841c653345ceeb7950b641 |
| q9_anchor_hybrid_g045 | 250 | 4 | 20f52fef2026f29c86468aace926244f98cdbefd918a1a32f99ea450d21bda46 | 716583ac2b2ad83fb2b0556b1087621c3dcf379b8c23f4c1f02e430697dd8f3c |
| q9_anchor_hybrid_g045 | 251 | 5 | 54978eb639bf51962570234b210234a2354531c77b4033124383e6f2ddb9581c | 6519fe101667e9328b53c6bfb0c9aa9d5827c9be7adf39ac9b240e6dfadb6d7e |
| q9_anchor_hybrid_g045 | 400 | 6 | efc6b445cb283cc911d7d8585d273b0cd334ca42f6f0e1a983d23b6c279608ca | 5e929093a085615665abc4b9acdf3bf5186284a54b9c0ac0efd022d7dbf5fc86 |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-24T21:37:34Z

Compare each of the four in-domain policies with Outcome-GRPO and CausalDDx-GRPO-only (ontology). Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Existing support-only and outcome-only measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives eight self cells and sixteen transfers. The 24 cells have 9,480 total slots in 192 shards. Require matching input digests across the decoders. Reuse 32 control self-cell shards from the sealed prior study. The four new self cells and sixteen transfers supply 160 new shards.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release 459f3393571630aebbd07b0e886caa04105ada86. ACL tests 2,150. Protocol b2315e057789294e2bdfe3c1f972099bef49fb2ce82f62c8e0e2f25189cbc812. Inference 5b96f62d52ca5513f0d637676d473c7f2903168b2d9c40e7baea4a33b8af47a2. Readout 81b0ca5ea2c2c39ac25b6f3c30007fe2c5681a4d7ca691905aea115d09014cd2. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind eight policies to the first structured diagnosis responses · 2026-12-24T21:38:30Z

The two new policies, ontology control and Outcome control share identical questions within each family. The frozen extraction covers 3,160 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_anchor_hybrid_g020 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 | 670db29c38e964333047058a212209ee4d33421b5db846c4e74d851b1766897f | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_anchor_hybrid_g040 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 | aacc552495544e88c4ac95144e0cd1fc813c7107676ac0baefc69e30ee233eb1 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_anchor_direct_g045 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 | d3f056de0a58067993f2f62b67bb2f82efc251dfdda8ea332cb328de0df345b4 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_anchor_hybrid_g045 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 | 79b4fc98f24d32b1d54ee851ed4e6402b0250174185273915f10ba124fa8906d | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 246ae66b8a2a7f52894918ec897d64ce94781b302cd68ce4f70895f8fb25fe18 |
| design.json | 9de0f6ea5b9541a3140f32ad15adc0cddee15f909565cabbb7ddfde6900a1019 |

## Verify training utilization for four matched runs · 2026-12-24T21:39:19Z

We isolated 4 training windows on seven devices. Logged wall-clock throughput ranged from 15.42 to 15.76 sampled responses per second across the four runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 599 | 16.330 | 4285.30 | 10642.00 | 12011.31 | 26.2423% | 15.631 | 8.61 | 32.91 |
| mg4_anchor_hybrid_g040 | 599 | 16.206 | 4218.78 | 10566.73 | 12689.04 | 26.0324% | 15.755 | 8.61 | 33.91 |
| q9_anchor_direct_g045 | 599 | 16.410 | 5354.26 | 11320.36 | 12705.50 | 32.6276% | 15.581 | 3.37 | 42.23 |
| q9_anchor_hybrid_g045 | 599 | 16.583 | 4655.40 | 11368.57 | 30834.10 | 28.0725% | 15.418 | 3.37 | 42.60 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 2026-12-24T08:37:42.000Z | 2026-12-24T11:21:12.000Z | 9810.0 | 9809.27 | 0 | 68.74 |
| mg4_anchor_hybrid_g040 | 2026-12-24T11:52:20.000Z | 2026-12-24T14:34:33.000Z | 9733.0 | 9732.16 | 0 | 68.67 |
| q9_anchor_direct_g045 | 2026-12-24T15:07:51.000Z | 2026-12-24T17:51:53.000Z | 9842.0 | 9840.71 | 0 | 74.41 |
| q9_anchor_hybrid_g045 | 2026-12-24T18:22:08.000Z | 2026-12-24T21:07:54.000Z | 9946.0 | 9945.12 | 0 | 74.78 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 0 | Rollout 0 | 35.399 | 34.442 | 80.784 | 80.7957 | 1.359 | 0 |
| mg4_anchor_hybrid_g020 | 1 | Rollout 1 | 36.189 | 36.099 | 80.772 | 80.7957 | 1.259 | 0 |
| mg4_anchor_hybrid_g020 | 2 | Rollout 2 and 3 | 73.377 | 73.341 | 80.657 | 80.6573 | 1.359 | 0 |
| mg4_anchor_hybrid_g020 | 3 | Policy 0 | 89.304 | 89.991 | 72.504 | 73.1909 | 1.36 | 0 |
| mg4_anchor_hybrid_g020 | 4 | Policy 1 | 89.474 | 90.299 | 71.455 | 72.4339 | 1.36 | 0 |
| mg4_anchor_hybrid_g020 | 5 | Policy 2 | 82.662 | 83.561 | 71.331 | 72.5153 | 1.36 | 0 |
| mg4_anchor_hybrid_g020 | 6 | Policy 3 | 74.752 | 75.479 | 71.496 | 72.5153 | 1.359 | 0 |
| mg4_anchor_hybrid_g040 | 0 | Rollout 0 | 35.064 | 35.287 | 80.784 | 80.7957 | 1.349 | 0 |
| mg4_anchor_hybrid_g040 | 1 | Rollout 1 | 35.996 | 36.637 | 80.772 | 80.7957 | 1.3 | 0 |
| mg4_anchor_hybrid_g040 | 2 | Rollout 2 and 3 | 73.288 | 73.577 | 80.656 | 80.6573 | 1.3 | 0 |
| mg4_anchor_hybrid_g040 | 3 | Policy 0 | 89.229 | 88.727 | 72.475 | 73.1909 | 1.2 | 0 |
| mg4_anchor_hybrid_g040 | 4 | Policy 1 | 89.371 | 88.889 | 72.739 | 74.591 | 1.2 | 0 |
| mg4_anchor_hybrid_g040 | 5 | Policy 2 | 72.232 | 70.976 | 71.301 | 71.9862 | 1.262 | 0 |
| mg4_anchor_hybrid_g040 | 6 | Policy 3 | 85.512 | 84.705 | 71.164 | 71.9862 | 1.262 | 0 |
| q9_anchor_direct_g045 | 0 | Rollout 0 | 44.243 | 44.012 | 91.704 | 91.7074 | 1.198 | 0 |
| q9_anchor_direct_g045 | 1 | Rollout 1 | 45.262 | 45.686 | 91.658 | 91.6585 | 1.11 | 0 |
| q9_anchor_direct_g045 | 2 | Rollout 2 and 3 | 91.773 | 91.854 | 91.61 | 91.6138 | 1.108 | 0 |
| q9_anchor_direct_g045 | 3 | Policy 0 | 91.237 | 91.395 | 92.442 | 92.5315 | 1.153 | 0 |
| q9_anchor_direct_g045 | 4 | Policy 1 | 92.095 | 91.875 | 91.703 | 91.7379 | 1.155 | 0 |
| q9_anchor_direct_g045 | 5 | Policy 2 | 68.883 | 69.225 | 91.758 | 91.86 | 1.193 | 0 |
| q9_anchor_direct_g045 | 6 | Policy 3 | 87.353 | 87.154 | 91.75 | 91.8193 | 1.193 | 0 |
| q9_anchor_hybrid_g045 | 0 | Rollout 0 | 43.893 | 44.693 | 91.704 | 91.7074 | 18.485 | 1 |
| q9_anchor_hybrid_g045 | 1 | Rollout 1 | 45.134 | 46.444 | 91.658 | 91.6748 | 24.484 | 0 |
| q9_anchor_hybrid_g045 | 2 | Rollout 2 and 3 | 90.664 | 90.762 | 91.609 | 91.6138 | 24.484 | 0 |
| q9_anchor_hybrid_g045 | 3 | Policy 0 | 91.179 | 90.494 | 92.575 | 93.2641 | 24.484 | 0 |
| q9_anchor_hybrid_g045 | 4 | Policy 1 | 91.919 | 91.512 | 91.705 | 91.7379 | 24.483 | 0 |
| q9_anchor_hybrid_g045 | 5 | Policy 2 | 84.591 | 83.758 | 91.759 | 91.86 | 24.483 | 0 |
| q9_anchor_hybrid_g045 | 6 | Policy 3 | 76.056 | 75.469 | 91.806 | 92.5519 | 24.483 | 0 |

Summary 147f8442f65ccf4d4d1f9b0d62eb250df1d3045146a2b395d746c0711597d06f. Source-window digests for the one-second and ten-second logs are a8d4d0d14ac6e1059bdeb5a97ad2948fa6f9e78cdbb621eab4c6c957206b26b0 and 29e4491fb6652e994269d5368c11fe582c327a1e3e32b38652c7148dfbca883d. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Replay training answer paths across twenty training snapshots · 2026-12-24T21:39:36Z

The saved rollout queues after updates 3, 200, 250, 251 and 400 supply updates 4, 201, 251, 252 and 401. The first two queues produced no edits. The 96 prompts shared with the prior audit matched its digest. Replaying all 160 matched prompt occurrences per policy recovers each selected training citation, the answer token sequence and the first scored position. For observation-conditioned pairs, an independent linear scan of the generated tokens located the last complete observation. All stored masked-prefix digests and scored-span lengths agreed with this reconstruction. Direct pairs had no observation-prefix receipt. The direct check compares tokenizer output with the registered path and does not observe the GPU input tensor. Every observed Derm1M claim carried unit information weight and every corresponding response had zero counterfactual pairs.

| Policy | Training responses | Eligible pairs | Observation prefix | Direct prefix | Joint and split differ | Derm1M global claims |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 1280 | 342 | 70 | 272 | 0 | 1210 |
| mg4_anchor_hybrid_g040 | 1280 | 348 | 71 | 277 | 0 | 1203 |
| q9_anchor_direct_g045 | 1280 | 368 | 0 | 368 | 0 | 1077 |
| q9_anchor_hybrid_g045 | 1280 | 368 | 88 | 280 | 0 | 1081 |

For these eligible in-domain pairs the joint and split token sequences were identical. The last column counts aligned Derm1M claims, including repeated occurrences. These training questions remain in the reader objective. The sampled steps audit implementation, with no performance comparison or selection. Training queue replay SHA-256 efce18fa9f8811d045ef297e038d28c159ff2c14e7ae548759430e8993331702. No generated text, prompt identifiers or images are published.

## Measure training agreement before and after the first binding update · 2026-12-24T21:39:48Z

Both pairs used the same registered prompt sequence through all six comparison points. At the end of warmup, the relative distance between the effective LoRA updates was 0.370129 for MedGemma and 0.263164 for Qwen. The pending training queues matched in 219 and 247 of 256 draws, respectively. This is a reproducibility check on a single seed. No training or evaluation decision depends on it.

| Family | Step | Left from SFT | Right from SFT | Between | Relative | Exact factor pairs | Sampling step | Exact pending draws |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | 3 | 0.0639797 | 0.0639505 | 0.0135359 | 0.211614 | 0/238 | 2 | 246/256 |
| MedGemma-4B | 200 | 1.61256 | 1.65335 | 0.624984 | 0.382731 | 0/238 | 199 | 228/256 |
| MedGemma-4B | 250 | 1.80979 | 1.81774 | 0.671329 | 0.370129 | 0/238 | 249 | 219/256 |
| MedGemma-4B | 251 | 1.81387 | 1.82088 | 0.67271 | 0.370155 | 0/238 | 250 | 224/256 |
| MedGemma-4B | 400 | 2.26199 | 2.14751 | 1.25836 | 0.570747 | 0/238 | 399 | 213/256 |
| MedGemma-4B | 600 | 2.85374 | 2.3887 | 2.15595 | 0.822499 | 0/238 | — | — |
| Qwen3.5-9B | 3 | 0.0819221 | 0.0819189 | 0.0143396 | 0.175043 | 0/128 | 2 | 246/256 |
| Qwen3.5-9B | 200 | 1.85829 | 1.85452 | 0.469122 | 0.252704 | 0/128 | 199 | 238/256 |
| Qwen3.5-9B | 250 | 2.06327 | 2.06888 | 0.543717 | 0.263164 | 0/128 | 249 | 247/256 |
| Qwen3.5-9B | 251 | 2.06626 | 2.07095 | 0.54631 | 0.264096 | 0/128 | 250 | 242/256 |
| Qwen3.5-9B | 400 | 2.5272 | 2.50777 | 0.841351 | 0.334203 | 0/128 | 399 | 234/256 |
| Qwen3.5-9B | 600 | 2.98582 | 2.98356 | 1.15115 | 0.385687 | 0/128 | — | — |

Within each family the columns follow registration order. MedGemma compares hybrid 0.020 with hybrid 0.040. Qwen compares direct 0.045 with hybrid 0.045. Each distance uses the Frobenius norm over the effective LoRA matrices with the registered scaling. Relative distance divides the between-policy distance by the mean of their distances from SFT. Exact factor pairs require equality of both matrices at the projection. The two quantities need not agree because different factorizations can produce the same effective weight.

A pending draw requires equal token sequence and truncation flag at the same training position. The queue at 250 feeds the first binding update, sampled from step 249. The queue at 251 uses step 250. Neither contains responses from a model updated with the new binding loss. There is no queue after step 600. Matched schedules permit divergence before binding through the realized sampling and numerical path. Differences later in training cannot by themselves establish a causal effect.

Both independent passes verified each snapshot against its original digest. MedGemma receipt a18d406ada862249bcb7a0d4d3ffc3f19ca1f30615a28340019cbed7a0ec6bbc. Qwen receipt d4145f7069c95141424e931ca6ca2b9761d64c328810ba1fd89989f51e9ffa57.

## Compare training drift on the fixed prompt sequence · 2026-12-24T21:40:10Z

The four in-domain runs produced 162,049 eligible training pairs from 614,400 sampled traces. None used Derm1M. Absent injections accounted for 122,538 pairs (75.62%). Each policy saw the same 19,200 prompt occurrences. A separate scalar replay reproduced the full-domain per-step mean squared drift and all four domain contributions for each earlier policy. This analysis uses only training receipts.

The first table aligns the last 350 updates of both studies, covering 11,200 prompts per policy. It excludes warmup. The earlier restricted column recomputes the average on in-domain pairs at those same updates. New minus restricted compares policies with different trajectories. It does not identify an isolated causal effect.

| New | Earlier | New pairs | Earlier restricted pairs | Earlier all | Earlier restricted | New | New minus restricted |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | mg4_v2_hybrid_g025 | 39,072 | 37,494 | 10.640030 | 3.363557 | 7.226674 | +3.863117 |
| mg4_anchor_hybrid_g040 | mg4_v2_hybrid_g025 | 38,678 | 37,494 | 10.640030 | 3.363557 | 4.420066 | +1.056509 |
| q9_anchor_direct_g045 | q9_v2_direct_g045 | 42,203 | 41,305 | 0.460860 | 0.266353 | 0.475230 | +0.208878 |
| q9_anchor_hybrid_g045 | q9_v2_direct_g045 | 42,096 | 41,305 | 0.460860 | 0.266353 | 0.380279 | +0.113926 |

For a pair the drift is the squared difference of placebo and intact log probabilities of the training answer. We average within each optimizer step, use zero for an empty step and average over 600 updates. The 250 structural zeroes during process-only warmup reduce the 600-step mean for every new run by construction. The pooled mean weights each observed pair equally. The Derm1M share divides its contribution by the all-domain step mean. The restricted column retains only in-domain pairs and recomputes each denominator while holding every observed score fixed.

| Policy | Pairs | Absent | Absent % | Derm1M | Derm1M share % | Step mean | Restricted | Pooled | Empty restricted steps |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 106,421 | 48,642 | 45.71 | 44,057 | 85.70 | 3.134717 | 0.765131 | 3.119819 | 0 |
| mg4_v2_hybrid_g025 | 109,149 | 48,867 | 44.77 | 45,753 | 82.12 | 8.038062 | 2.465138 | 8.107368 | 0 |
| mg4_anchor_hybrid_g020 | 39,072 | 30,171 | 77.22 | 0 | 0.00 | 4.215560 | 4.215560 | 7.363206 | 250 |
| mg4_anchor_hybrid_g040 | 38,678 | 29,783 | 77.00 | 0 | 0.00 | 2.578372 | 2.578372 | 4.419671 | 250 |
| q9_v2_direct_g045 | 115,075 | 51,752 | 44.97 | 45,587 | 69.48 | 0.393608 | 0.198550 | 0.397715 | 0 |
| q9_v2_direct_g030 | 115,989 | 51,985 | 44.82 | 46,064 | 48.45 | 0.405534 | 0.343443 | 0.409017 | 0 |
| q9_anchor_direct_g045 | 42,203 | 31,329 | 74.23 | 0 | 0.00 | 0.277218 | 0.277218 | 0.473277 | 250 |
| q9_anchor_hybrid_g045 | 42,096 | 31,255 | 74.25 | 0 | 0.00 | 0.221829 | 0.221829 | 0.381080 | 250 |

The first difference below removes Derm1M pairs from the earlier log arithmetically. The second compares the new policy with this restricted log. These two differences add to the total change. The residual includes changes in generated findings, eligibility, the learned policy and all recipe differences. The margin, timing and likelihood term also changed. No comparison identifies an isolated training effect of removing Derm1M.

| In-domain | Earlier | Earlier mean | Restricted | New mean | Deletion | Residual | Total change |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | mg4_v2_hybrid_g025 | 8.038062 | 2.465138 | 4.215560 | -5.572924 | +1.750422 | -3.822502 |
| mg4_anchor_hybrid_g040 | mg4_v2_hybrid_g025 | 8.038062 | 2.465138 | 2.578372 | -5.572924 | +0.113234 | -5.459690 |
| q9_anchor_direct_g045 | q9_v2_direct_g045 | 0.393608 | 0.198550 | 0.277218 | -0.195059 | +0.078668 | -0.116391 |
| q9_anchor_hybrid_g045 | q9_v2_direct_g045 | 0.393608 | 0.198550 | 0.221829 | -0.195059 | +0.023279 | -0.171779 |

Within the three editor domains we also align prompt occurrences by training step, rank and group. Each reached occurrence has at least one eligible response. The last column averages the difference of within-occurrence mean drifts where both policies had pairs. The generated findings can differ even within a shared prompt.

| In-domain | Earlier | Both | Earlier only | New only | Neither | Change on shared occurrences |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | mg4_v2_hybrid_g025 | 4,938 | 3,804 | 176 | 682 | +3.808363 |
| mg4_anchor_hybrid_g040 | mg4_v2_hybrid_g025 | 4,893 | 3,849 | 144 | 714 | +0.575451 |
| q9_anchor_direct_g045 | q9_v2_direct_g045 | 5,360 | 3,848 | 30 | 362 | +0.199997 |
| q9_anchor_hybrid_g045 | q9_v2_direct_g045 | 5,356 | 3,852 | 25 | 367 | +0.115230 |

Domain contributions use the original all-domain denominator at every step. They sum to the all-domain step mean. Low and high require all three probabilities to be at most 0.001 or at least 0.999 respectively. Above cap counts losses strictly above the clipping threshold before clipping. Open hinge requires a positive hinge and an unclipped loss below that threshold. Neither count measures the parameter gradient.

| Policy | Domain | Traces | Pairs | Absent | Present | Low | High | Above cap | Open hinge | Contribution | Pooled |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | Derm1M | 76,800 | 44,057 | 0 | 44,057 | 16,651 | 24,961 | 7,805 | 29,707 | 2.686373 | 6.433920 |
| mg4_v2_obs_g045 | Derm7pt | 38,400 | 25,946 | 22,331 | 3,615 | 8,495 | 17,311 | 3,942 | 18,931 | 0.448095 | 1.870305 |
| mg4_v2_obs_g045 | SkinCon | 28,800 | 27,025 | 18,109 | 8,916 | 0 | 26,981 | 2 | 27,023 | 0.000249 | 0.001038 |
| mg4_v2_obs_g045 | IU-Xray | 9,600 | 9,393 | 8,202 | 1,191 | 0 | 9,391 | 0 | 9,393 | 0.000000 | 0.000000 |
| mg4_v2_hybrid_g025 | Derm1M | 76,800 | 45,753 | 0 | 45,753 | 8,194 | 33,099 | 8,786 | 34,925 | 6.601068 | 15.855998 |
| mg4_v2_hybrid_g025 | Derm7pt | 38,400 | 26,808 | 22,389 | 4,419 | 8,981 | 4,026 | 6,436 | 16,073 | 0.934691 | 3.899702 |
| mg4_v2_hybrid_g025 | SkinCon | 28,800 | 27,175 | 18,274 | 8,901 | 6 | 11,472 | 559 | 19,370 | 0.276065 | 1.113584 |
| mg4_v2_hybrid_g025 | IU-Xray | 9,600 | 9,413 | 8,204 | 1,209 | 1 | 897 | 141 | 1,118 | 0.226238 | 2.618383 |
| mg4_anchor_hybrid_g020 | Derm1M | 76,800 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.000000 | — |
| mg4_anchor_hybrid_g020 | Derm7pt | 38,400 | 17,573 | 14,566 | 3,007 | 6,187 | 8,662 | 4,446 | 10,379 | 2.611332 | 10.136936 |
| mg4_anchor_hybrid_g020 | SkinCon | 28,800 | 16,002 | 10,776 | 5,226 | 2 | 11,302 | 331 | 12,517 | 0.989505 | 4.184678 |
| mg4_anchor_hybrid_g020 | IU-Xray | 9,600 | 5,497 | 4,829 | 668 | 5 | 717 | 65 | 766 | 0.614723 | 7.748882 |
| mg4_anchor_hybrid_g040 | Derm1M | 76,800 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.000000 | — |
| mg4_anchor_hybrid_g040 | Derm7pt | 38,400 | 17,178 | 14,209 | 2,969 | 2,349 | 10,979 | 2,264 | 12,838 | 1.107113 | 4.294998 |
| mg4_anchor_hybrid_g040 | SkinCon | 28,800 | 15,994 | 10,742 | 5,252 | 5 | 10,676 | 331 | 12,282 | 1.176406 | 4.860560 |
| mg4_anchor_hybrid_g040 | IU-Xray | 9,600 | 5,506 | 4,832 | 674 | 0 | 691 | 55 | 800 | 0.294853 | 3.527928 |
| q9_v2_direct_g045 | Derm1M | 76,800 | 45,587 | 0 | 45,587 | 1,825 | 948 | 4,731 | 17,711 | 0.273460 | 0.697257 |
| q9_v2_direct_g045 | Derm7pt | 38,400 | 32,367 | 25,067 | 7,300 | 135 | 838 | 1,776 | 11,197 | 0.079552 | 0.287222 |
| q9_v2_direct_g045 | SkinCon | 28,800 | 27,607 | 18,465 | 9,142 | 0 | 1,255 | 301 | 3,246 | 0.017327 | 0.071590 |
| q9_v2_direct_g045 | IU-Xray | 9,600 | 9,514 | 8,220 | 1,294 | 0 | 352 | 105 | 1,216 | 0.023271 | 0.284668 |
| q9_v2_direct_g030 | Derm1M | 76,800 | 46,064 | 0 | 46,064 | 768 | 4 | 4,323 | 14,951 | 0.196472 | 0.497894 |
| q9_v2_direct_g030 | Derm7pt | 38,400 | 32,746 | 25,266 | 7,480 | 228 | 299 | 1,634 | 11,920 | 0.177765 | 0.637299 |
| q9_v2_direct_g030 | SkinCon | 28,800 | 27,658 | 18,494 | 9,164 | 0 | 828 | 281 | 3,416 | 0.013872 | 0.057592 |
| q9_v2_direct_g030 | IU-Xray | 9,600 | 9,521 | 8,225 | 1,296 | 0 | 128 | 106 | 1,216 | 0.017425 | 0.214750 |
| q9_anchor_direct_g045 | Derm1M | 76,800 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.000000 | — |
| q9_anchor_direct_g045 | Derm7pt | 38,400 | 20,400 | 15,602 | 4,798 | 1 | 3,828 | 759 | 9,412 | 0.146976 | 0.518955 |
| q9_anchor_direct_g045 | SkinCon | 28,800 | 16,252 | 10,887 | 5,365 | 0 | 1,611 | 249 | 3,144 | 0.051779 | 0.226509 |
| q9_anchor_direct_g045 | IU-Xray | 9,600 | 5,551 | 4,840 | 711 | 0 | 541 | 67 | 731 | 0.078463 | 1.027890 |
| q9_anchor_hybrid_g045 | Derm1M | 76,800 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0.000000 | — |
| q9_anchor_hybrid_g045 | Derm7pt | 38,400 | 20,280 | 15,520 | 4,760 | 1 | 3,118 | 673 | 8,858 | 0.092233 | 0.330642 |
| q9_anchor_hybrid_g045 | SkinCon | 28,800 | 16,266 | 10,895 | 5,371 | 0 | 1,492 | 257 | 2,872 | 0.050115 | 0.219224 |
| q9_anchor_hybrid_g045 | IU-Xray | 9,600 | 5,550 | 4,840 | 710 | 0 | 516 | 67 | 729 | 0.079481 | 1.039752 |

### Where the model found the cited concept

The prompt domain, the information weight and the editor direction are separate properties. The Derm1M columns count all aligned claims with global information weight 1.0 and all eligible counterfactual pairs, respectively. For the earlier full-domain policies Derm1M used borrowed dermatology directions. The next five columns cover only Derm7pt, SkinCon and IU-Xray training prompts.

Each of the 54 frozen operator entries was matched by name using both backbone files. Local denotes an exact direction from the same training domain. Other trained denotes an exact direction from another domain. Prevalence only denotes an extra IU-Xray name with a known frequency and no dedicated direction. Other projected covers the remaining names with no exact direction. Both projected categories use the frozen model's concept embedding and direction mixture. The uncited control always uses an exact registered direction. Counts include repeated response pairs.

| Policy | Derm1M claims | Derm1M pairs | In-domain pairs | Local | Other trained | Prevalence only | Other projected |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | 145,682 | 44,057 | 62,364 | 61,117 | 3 | 714 | 530 |
| mg4_v2_hybrid_g025 | 144,865 | 45,753 | 63,396 | 62,303 | 26 | 714 | 353 |
| mg4_anchor_hybrid_g020 | 150,009 | 0 | 39,072 | 34,176 | 2,307 | 416 | 2,173 |
| mg4_anchor_hybrid_g040 | 149,749 | 0 | 38,678 | 34,933 | 2,283 | 416 | 1,046 |
| q9_v2_direct_g045 | 133,199 | 45,587 | 69,488 | 68,762 | 2 | 720 | 4 |
| q9_v2_direct_g030 | 132,869 | 46,064 | 69,925 | 69,198 | 3 | 720 | 4 |
| q9_anchor_direct_g045 | 133,175 | 0 | 42,203 | 41,784 | 1 | 416 | 2 |
| q9_anchor_hybrid_g045 | 133,012 | 0 | 42,096 | 41,675 | 2 | 416 | 3 |

The contribution column preserves the original step denominator, including any Derm1M pairs. Empty groups are omitted. The historical and new estimates are descriptive because generated citations vary between policies.

| Policy | Cited concept category | Pairs | Absent | Above cap | Contribution |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4_v2_obs_g045 | local | 61,117 | 48,121 | 3,757 | 0.437383 |
| mg4_v2_obs_g045 | other trained | 3 | 1 | 1 | 0.000057 |
| mg4_v2_obs_g045 | prevalence only | 714 | 0 | 0 | 0.000000 |
| mg4_v2_obs_g045 | other projected | 530 | 520 | 186 | 0.010904 |
| mg4_v2_hybrid_g025 | local | 62,303 | 48,509 | 6,924 | 1.421211 |
| mg4_v2_hybrid_g025 | other trained | 26 | 16 | 16 | 0.002713 |
| mg4_v2_hybrid_g025 | prevalence only | 714 | 0 | 0 | 0.000000 |
| mg4_v2_hybrid_g025 | other projected | 353 | 342 | 196 | 0.013070 |
| mg4_anchor_hybrid_g020 | local | 34,176 | 25,830 | 2,668 | 3.744547 |
| mg4_anchor_hybrid_g020 | other trained | 2,307 | 2,202 | 1,077 | 0.177168 |
| mg4_anchor_hybrid_g020 | prevalence only | 416 | 0 | 1 | 0.002124 |
| mg4_anchor_hybrid_g020 | other projected | 2,173 | 2,139 | 1,096 | 0.291720 |
| mg4_anchor_hybrid_g040 | local | 34,933 | 26,613 | 1,815 | 2.274376 |
| mg4_anchor_hybrid_g040 | other trained | 2,283 | 2,167 | 440 | 0.221280 |
| mg4_anchor_hybrid_g040 | prevalence only | 416 | 0 | 3 | 0.001659 |
| mg4_anchor_hybrid_g040 | other projected | 1,046 | 1,003 | 392 | 0.081057 |
| q9_v2_direct_g045 | local | 68,762 | 51,749 | 2,179 | 0.120089 |
| q9_v2_direct_g045 | other trained | 2 | 0 | 0 | 0.000000 |
| q9_v2_direct_g045 | prevalence only | 720 | 0 | 2 | 0.000051 |
| q9_v2_direct_g045 | other projected | 4 | 3 | 1 | 0.000008 |
| q9_v2_direct_g030 | local | 69,198 | 51,984 | 2,016 | 0.208986 |
| q9_v2_direct_g030 | other trained | 3 | 0 | 0 | 0.000000 |
| q9_v2_direct_g030 | prevalence only | 720 | 0 | 2 | 0.000062 |
| q9_v2_direct_g030 | other projected | 4 | 1 | 3 | 0.000013 |
| q9_anchor_direct_g045 | local | 41,784 | 31,328 | 1,072 | 0.276939 |
| q9_anchor_direct_g045 | other trained | 1 | 0 | 0 | 0.000000 |
| q9_anchor_direct_g045 | prevalence only | 416 | 0 | 2 | 0.000141 |
| q9_anchor_direct_g045 | other projected | 2 | 1 | 1 | 0.000138 |
| q9_anchor_hybrid_g045 | local | 41,675 | 31,253 | 994 | 0.221297 |
| q9_anchor_hybrid_g045 | other trained | 2 | 0 | 0 | 0.000000 |
| q9_anchor_hybrid_g045 | prevalence only | 416 | 0 | 2 | 0.000157 |
| q9_anchor_hybrid_g045 | other projected | 3 | 2 | 1 | 0.000375 |

Training split eaae2a153d1492d0cc0eae2474eecdb58210b2be6cabb584dc1d29365e0148ea. Ordered prompt digest 7cc0440e3d5725424201ad3b1b83729b130766f2133329d33c7593c42debbd84. Program 157dc68bf5795e4f26bd5d905e22dc53d076c359084f390d639db8f89709e42d. Each receipt reproduced byte for byte on a separate CPU pass.

| Backbone | Previous signed replay | Paired replay |
| --- | ---: | ---: |
| mg4 | 280c722afeed324a20850df71f5d8867da9fc3afda0af78f0f8ddb30b556f3b1 | bc60b457fb391f6c33c60d03248e4c351e7b0ce34c88d9d6d32bce4c60a0215a |
| q9 | 098deea4e474c309fe18937fcf082e847edbb627e2ce069f1b7554d24392c930 | 48aa572a1472e30ebb4b64e7c7976a527cbd8eb2e15c73e1fd71133f4a51f5dc |

## Seal the pure text inversion measurements · 2026-12-24T21:44:04Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_anchor_hybrid_g020 | 395 | 0 |
| mg4_anchor_hybrid_g040 | 395 | 0 |
| q9_anchor_direct_g045 | 395 | 0 |
| q9_anchor_hybrid_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | 9be615717569f960556b9b3e3b4a297b40b7eee3ff6ca65871d8fc0830c67331 |

## Seal the own visual intervention measurements · 2026-12-24T21:48:48Z

The four new policies returned 1,580 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_anchor_hybrid_g020 | 395 | 0 |
| mg4_anchor_hybrid_g040 | 395 | 0 |
| q9_anchor_direct_g045 | 395 | 0 |
| q9_anchor_hybrid_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | fd3ff0ae273f1c47c56713f6dca1828a2c288c6d720a3fad5d32b63cbc2e47c2 |
| visual.json | fc7e1c87d12c3eb19613bb40a0a135450f28f188d1bd31b46473d9bb014eab94 |

## Verify development option sums at microbatch boundaries · 2026-12-24T21:58:17Z

We checked 13,752 case and snapshot combinations on the 573 screened development inputs across 24 frozen adapters. The maximum excess of the sum of the listed option scores over one was 0.06212781. All 26 excesses above 0.000001 occurred among the 3,312 combinations that crossed an eight-option batch boundary. None occurred among the 10,440 combinations within one forward call. These combinations include repeated cases across snapshots. The counts describe numerical behavior and do not estimate prevalence.

The listed sequences are prefix-free and use a common answer prefix. A single exact conditional distribution would assign their union probability at most one. The archived scores came from separate teacher-forced continuations. We summed exp(−span NLL) using both compensated summation and 45-digit decimal arithmetic. The largest absolute difference between those calculations was 2.22e-16. Two independent reconstructions of batch membership agreed. We inspected the original scores before choosing these reporting thresholds.

| Model | Development panel | Batch | Case × snapshot | Excess > 1e−6 | > 1e−4 | > 1e−3 | Maximum excess | Minimum ties |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | Derm7pt | split | 1080 | 0 | 0 | 0 | 7.364124466e-08 | 4 |
| mg4 | SkinCon | split | 480 | 22 | 16 | 10 | 0.06212780697 | 0 |
| mg4 | IU-Xray | split | 96 | 0 | 0 | 0 | 1.444980247e-07 | 0 |
| q9 | Derm7pt | split | 1080 | 2 | 2 | 0 | 0.0007530256421 | 2 |
| q9 | SkinCon | split | 480 | 2 | 1 | 0 | 0.0001793512787 | 0 |
| q9 | IU-Xray | split | 96 | 0 | 0 | 0 | 0 | 0 |
| mg4 | Derm7pt | same | 1092 | 0 | 0 | 0 | 3.982418351e-08 | 7 |
| mg4 | SkinCon | same | 3132 | 0 | 0 | 0 | 5.315785256e-08 | 4 |
| mg4 | IU-Xray | same | 996 | 0 | 0 | 0 | 4.139937726e-08 | 1 |
| q9 | Derm7pt | same | 1092 | 0 | 0 | 0 | 0 | 1 |
| q9 | SkinCon | same | 3132 | 0 | 0 | 0 | 0 | 0 |
| q9 | IU-Xray | same | 996 | 0 | 0 | 0 | 0 | 0 |

The association with split batches warrants a controlled replay. It does not identify the kernel or the source of the error. We retain the archived values without clipping. For these diagnostics the sum is an empirical normalizer. It should not be interpreted as a calibrated probability. Normalization across the listed choices remains defined. The earlier bootstrap intervals condition on the original computation and omit numerical variation across batches.

During TASK-027 we plan to score all choices for a case in one forward call on the released devices. For overlapping policies we will compare the same direct inputs, labels, weights and image features with the archived results. The separate context analysis will condition on two fixed control texts, cut before the first diagnosis name and re-encoded with every listed diagnosis. We will disclose the differences and retain all cases. No training update, model selection, test score, clinical first response or ledger row changes. Code 40b889cb384d54df6e1206dd9df8dea72d76ff99 on analysis/task027-development-context. Aggregate 3b6ab1198d76ffe66cf1aaa51c0302c531a48dba1b9621db5384c35fd55c2183.

## Seal the full visual crossover before scoring · 2026-12-24T22:05:15Z

The eight logical ranks cover all 192 shards. Of 9,480 assigned slots, 9,480 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | c7f77cf7fe1cd3b765e921a0637c4c8e4c6c6053e9da2bf37662427f7d6dfa6d |

## Seal all 22,080 first answers on the screened development fold · 2026-12-24T22:06:44Z

Verified 96 logical shards and all six adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is 6a47330f2be1ef170146f856caf10fa219f82e12efb7e99a6d3ed20d010cac01. A separate CPU analysis can now join the frozen development references.

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-24T22:07:01Z

Paid SkinCon false-present reward rates were MedGemma CausalDDx-Anchor-hybrid-020-s2027 276/930 (29.68%), MedGemma CausalDDx-Anchor-hybrid-040-s2027 270/963 (28.04%), Qwen CausalDDx-Anchor-direct-045-s2027 190/728 (26.10%), Qwen CausalDDx-Anchor-hybrid-045-s2027 190/725 (26.21%). Among eight comparisons on jointly correct cases, 4/8 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 276/930 (29.68%) | 276/930 (29.68%) | 276/930 (29.68%) | 955/5828 (16.39%) | no |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 270/963 (28.04%) | 270/963 (28.04%) | 270/963 (28.04%) | 939/5777 (16.25%) | no |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 190/728 (26.10%) | 190/728 (26.10%) | 190/728 (26.10%) | 701/2323 (30.18%) | no |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 190/725 (26.21%) | 190/725 (26.21%) | 190/725 (26.21%) | 685/2277 (30.08%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | Derm7pt | 3573/7569 (47.21%) | 679/4843 (14.02%) | 35520/48180 (73.72%) | 929/5170 (17.97%) |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | IU-Xray | 856/1215 (70.45%) | 0/55 (0.00%) | 7870/8176 (96.26%) | 24/111 (21.62%) |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | SkinCon | 7498/9008 (83.24%) | 276/930 (29.68%) | 16580/18368 (90.27%) | 80/495 (16.16%) |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | Derm7pt | 3636/7672 (47.39%) | 669/4762 (14.05%) | 37342/50940 (73.31%) | 975/5666 (17.21%) |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | IU-Xray | 856/1219 (70.22%) | 0/52 (0.00%) | 7902/8211 (96.24%) | 24/109 (22.02%) |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | SkinCon | 7497/9054 (82.80%) | 270/963 (28.04%) | 16583/18333 (90.45%) | 80/453 (17.66%) |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Derm7pt | 9370/12458 (75.21%) | 511/1556 (32.84%) | 45753/55923 (81.81%) | 1361/6651 (20.46%) |
| Qwen CausalDDx-Anchor-direct-045-s2027 | IU-Xray | 1128/1294 (87.17%) | 0/39 (0.00%) | 8032/8225 (97.65%) | 0/42 (0.00%) |
| Qwen CausalDDx-Anchor-direct-045-s2027 | SkinCon | 7851/9189 (85.44%) | 190/728 (26.10%) | 17706/18576 (95.32%) | 62/307 (20.20%) |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Derm7pt | 9513/12469 (76.29%) | 495/1513 (32.72%) | 45674/55780 (81.88%) | 1366/6846 (19.95%) |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | IU-Xray | 1128/1293 (87.24%) | 0/39 (0.00%) | 8032/8225 (97.65%) | 0/43 (0.00%) |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | SkinCon | 7847/9198 (85.31%) | 190/725 (26.21%) | 17702/18579 (95.28%) | 62/298 (20.81%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 153600 | 70532 | 31460 | 39072 | 8901 | 0 | 17569 | 22.27 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 153600 | 70148 | 31470 | 38678 | 8895 | 0 | 17087 | 23.38 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 153600 | 75247 | 33044 | 42203 | 10874 | 0 | 36636 | 61.73 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 153600 | 75164 | 33068 | 42096 | 10841 | 0 | 38069 | 63.75 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 10 | 126/395 | 255 | 64.56 | 0 | 0.00 | 255 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 11 | 147/395 | 258 | 65.32 | 0 | 0.00 | 258 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen Outcome-GRPO | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen CausalDDx-GRPO-only (ontology) | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 3 | 391/395 | 314 | 79.49 | 395 | 33.33 | 0 | dotted or linear irregular vessels → blue-whitish veil → [unmapped] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 3 | 268/395 | 299 | 75.70 | 395 | 33.33 | 0 | dotted or linear irregular vessels → blue-whitish veil → [unmapped] |
| MedGemma Outcome-GRPO | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma CausalDDx-GRPO-only (ontology) | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 1185 | 248 | 937 | 78.73 [76.20, 81.10] | 73.79 [68.02, 79.17] | 80.04 [77.39, 82.66] | 26.21 [20.83, 31.98] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 1185 | 229 | 956 | 77.64 [75.19, 79.92] | 73.80 [67.74, 79.43] | 78.56 [75.94, 81.12] | 26.20 [20.57, 32.26] |
| Qwen Outcome-GRPO | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen CausalDDx-GRPO-only (ontology) | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 789 | 82 | 707 | 88.97 [86.58, 91.25] | 60.98 [50.65, 71.05] | 92.22 [89.94, 94.35] | 39.02 [28.95, 49.35] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 783 | 95 | 688 | 87.99 [85.62, 90.29] | 54.74 [45.10, 64.44] | 92.59 [90.36, 94.66] | 45.26 [35.56, 54.90] |
| MedGemma Outcome-GRPO | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma CausalDDx-GRPO-only (ontology) | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 183/699 | 26.18 [22.83, 29.44] | 750/2066 | 36.30 [35.23, 37.36] | 329 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 169/699 | 24.18 [20.87, 27.43] | 751/2066 | 36.35 [35.24, 37.45] | 325 | 0 |
| Qwen Outcome-GRPO | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 50/699 | 7.15 [5.46, 8.89] | 652/2066 | 31.56 [30.61, 32.49] | 594 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 52/699 | 7.44 [5.81, 9.10] | 637/2066 | 30.83 [29.88, 31.78] | 596 | 0 |
| MedGemma Outcome-GRPO | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | atypical pigment network | 13/93 | 35 | 45 | 0 | 167/302 | 6 | 129 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | blue-whitish veil | 52/75 | 23 | 0 | 0 | 294/320 | 26 | 0 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | irregular dots or globules | 88/177 | 89 | 0 | 0 | 193/218 | 25 | 0 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | irregular pigmentation | 4/124 | 33 | 87 | 0 | 78/271 | 1 | 192 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | irregular streaks | 26/94 | 7 | 61 | 0 | 18/301 | 7 | 276 | 0 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | atypical pigment network | 10/93 | 35 | 48 | 0 | 163/302 | 5 | 134 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | blue-whitish veil | 49/75 | 26 | 0 | 0 | 294/320 | 26 | 0 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | irregular dots or globules | 84/177 | 93 | 0 | 0 | 194/218 | 24 | 0 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | irregular pigmentation | 8/124 | 42 | 74 | 0 | 88/271 | 1 | 182 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | irregular streaks | 18/94 | 9 | 67 | 0 | 12/301 | 4 | 285 | 0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen Outcome-GRPO | atypical pigment network | 25/93 | 28 | 40 | 0 | 201/302 | 21 | 80 | 0 |
| Qwen Outcome-GRPO | blue-whitish veil | 55/75 | 20 | 0 | 0 | 276/320 | 36 | 8 | 0 |
| Qwen Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 7/365 | 0 | 358 | 0 |
| Qwen Outcome-GRPO | irregular dots or globules | 113/177 | 63 | 1 | 0 | 172/218 | 40 | 6 | 0 |
| Qwen Outcome-GRPO | irregular pigmentation | 28/124 | 40 | 56 | 0 | 56/271 | 2 | 213 | 0 |
| Qwen Outcome-GRPO | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 1 | 300 | 0 |
| Qwen Outcome-GRPO | regression structures | 1/106 | 0 | 105 | 0 | 0/289 | 0 | 289 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | atypical pigment network | 17/93 | 59 | 17 | 0 | 252/302 | 7 | 43 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | blue-whitish veil | 45/75 | 30 | 0 | 0 | 305/320 | 13 | 2 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular dots or globules | 97/177 | 80 | 0 | 0 | 188/218 | 29 | 1 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular pigmentation | 0/124 | 5 | 119 | 0 | 16/271 | 0 | 255 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | irregular streaks | 16/94 | 3 | 75 | 0 | 16/301 | 5 | 280 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | blue-whitish veil | 49/75 | 26 | 0 | 0 | 290/320 | 30 | 0 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 362/365 | 2 | 1 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | atypical pigment network | 0/93 | 0 | 93 | 0 | 0/302 | 0 | 302 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | blue-whitish veil | 52/75 | 23 | 0 | 0 | 281/320 | 39 | 0 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | dotted or linear irregular vessels | 0/30 | 28 | 2 | 0 | 356/365 | 4 | 5 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | irregular pigmentation | 0/124 | 0 | 124 | 0 | 0/271 | 0 | 271 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
| MedGemma Outcome-GRPO | atypical pigment network | 0/93 | 0 | 93 | 0 | 14/302 | 0 | 288 | 0 |
| MedGemma Outcome-GRPO | blue-whitish veil | 0/75 | 0 | 75 | 0 | 0/320 | 0 | 320 | 0 |
| MedGemma Outcome-GRPO | dotted or linear irregular vessels | 0/30 | 30 | 0 | 0 | 355/365 | 0 | 10 | 0 |
| MedGemma Outcome-GRPO | irregular dots or globules | 28/177 | 6 | 143 | 0 | 5/218 | 14 | 199 | 0 |
| MedGemma Outcome-GRPO | irregular pigmentation | 59/124 | 65 | 0 | 0 | 238/271 | 27 | 6 | 0 |
| MedGemma Outcome-GRPO | irregular streaks | 4/94 | 0 | 90 | 0 | 0/301 | 2 | 299 | 0 |
| MedGemma Outcome-GRPO | regression structures | 34/106 | 42 | 30 | 0 | 206/289 | 52 | 31 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | atypical pigment network | 0/93 | 17 | 76 | 0 | 90/302 | 0 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | blue-whitish veil | 45/75 | 30 | 0 | 0 | 297/320 | 23 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 363/365 | 2 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular dots or globules | 28/177 | 0 | 149 | 0 | 1/218 | 5 | 212 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular pigmentation | 49/124 | 35 | 40 | 0 | 130/271 | 37 | 104 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | regression structures | 1/106 | 0 | 105 | 0 | 1/289 | 1 | 287 | 0 |

Differences throughout are left minus right in percentage points. The full-checklist coverage denominators are fixed at the case level in the original sample and recomputed in each draw. Shared-position precision uses the subset both policies address without conflict. Its sensitivity and specificity condition on the true sign. Their denominators vary by pair.

| Left | Right | Atomic precision | Present precision | Absent precision | Positive hallucination | Positive coverage | Negative coverage |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | +9.14 [+6.51, +11.69] | +4.41 [-7.43, +15.96] | +7.05 [+4.70, +9.43] | -4.41 [-15.96, +7.43] | -10.73 [-13.61, -7.95] | -8.03 [-9.38, -6.69] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | +4.08 [+2.36, +5.80] | -3.61 [-11.92, +4.96] | +3.40 [+1.94, +4.88] | +3.61 [-4.96, +11.92] | -10.59 [-12.43, -8.80] | -11.13 [-11.88, -10.36] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | +8.16 [+5.55, +10.74] | -1.82 [-13.05, +9.25] | +7.42 [+5.11, +9.73] | +1.82 [-9.25, +13.05] | -10.44 [-13.28, -7.67] | -8.76 [-10.07, -7.44] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | +3.10 [+1.17, +5.02] | -9.85 [-18.33, -1.38] | +3.77 [+2.26, +5.29] | +9.85 [+1.38, +18.33] | -10.30 [-12.20, -8.43] | -11.86 [-12.68, -11.04] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | -0.08 [-2.19, +1.94] | +4.85 [+0.64, +9.09] | -2.46 [-4.35, -0.55] | -4.85 [-9.09, -0.64] | -5.58 [-8.06, -3.19] | +1.84 [+0.92, +2.80] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | -1.74 [-3.26, -0.29] | -2.63 [-5.75, +0.29] | -1.40 [-2.90, +0.03] | +2.63 [-0.29, +5.75] | +1.14 [-0.56, +2.74] | -1.31 [-2.02, -0.62] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | -1.18 [-3.21, +0.76] | +4.86 [+0.53, +9.16] | -3.95 [-5.75, -2.20] | -4.86 [-9.16, -0.53] | -7.58 [-10.14, -5.12] | +1.89 [+1.03, +2.78] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | -2.84 [-4.34, -1.33] | -2.62 [-5.89, +0.54] | -2.89 [-4.44, -1.41] | +2.62 [-0.54, +5.89] | -0.86 [-2.56, +0.75] | -1.26 [-2.03, -0.53] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | Precision | 384 | 92.19 [89.47, 94.75] | 92.19 [89.45, 94.72] | +0.00 [-0.78, +0.78] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | Sensitivity | 30 | 3.33 [0.00, 11.11] | 0.00 [0.00, 0.00] | +3.33 [+0.00, +11.11] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | Specificity | 354 | 99.72 [99.14, 100.00] | 100.00 [100.00, 100.00] | -0.28 [-0.86, +0.00] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Precision | 789 | 88.97 [86.58, 91.25] | 89.35 [87.04, 91.52] | -0.38 [-1.27, +0.38] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Sensitivity | 105 | 47.62 [37.72, 57.95] | 43.81 [34.26, 53.92] | +3.81 [+0.85, +7.77] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Specificity | 684 | 95.32 [93.76, 96.79] | 96.35 [94.91, 97.65] | -1.02 [-1.81, -0.30] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | Precision | 378 | 92.06 [89.32, 94.62] | 92.59 [89.87, 95.01] | -0.53 [-1.33, +0.00] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | Sensitivity | 28 | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | Specificity | 350 | 99.43 [98.55, 100.00] | 100.00 [100.00, 100.00] | -0.57 [-1.45, +0.00] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Precision | 783 | 87.99 [85.62, 90.29] | 89.40 [87.06, 91.58] | -1.40 [-2.81, +0.00] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Sensitivity | 103 | 50.49 [40.59, 60.72] | 43.69 [34.19, 53.70] | +6.80 [+2.27, +12.10] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Specificity | 680 | 93.68 [91.88, 95.42] | 96.32 [94.89, 97.63] | -2.65 [-4.05, -1.33] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | Precision | 1015 | 78.62 [76.01, 81.07] | 79.51 [76.92, 81.97] | -0.89 [-2.82, +0.99] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | Sensitivity | 313 | 48.24 [42.12, 54.35] | 62.62 [56.76, 68.38] | -14.38 [-18.79, -10.31] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | Specificity | 702 | 92.17 [90.03, 94.07] | 87.04 [84.53, 89.40] | +5.13 [+3.34, +7.03] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Precision | 1041 | 79.54 [76.97, 81.94] | 80.88 [78.53, 83.16] | -1.34 [-2.50, -0.29] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Sensitivity | 315 | 51.43 [45.06, 57.83] | 52.70 [46.62, 58.84] | -1.27 [-3.96, +1.29] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Specificity | 726 | 91.74 [89.61, 93.71] | 93.11 [91.26, 94.87] | -1.38 [-2.49, -0.40] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | Precision | 1028 | 77.82 [75.24, 80.27] | 78.99 [76.36, 81.49] | -1.17 [-3.14, +0.78] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | Sensitivity | 319 | 45.14 [39.20, 51.12] | 61.13 [55.41, 66.78] | -15.99 [-20.57, -11.71] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | Specificity | 709 | 92.52 [90.50, 94.40] | 87.02 [84.50, 89.41] | +5.50 [+3.74, +7.42] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Precision | 1036 | 78.96 [76.49, 81.33] | 81.08 [78.71, 83.40] | -2.12 [-3.29, -0.97] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Sensitivity | 313 | 48.24 [41.99, 54.55] | 53.04 [46.85, 59.25] | -4.79 [-7.82, -1.97] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Specificity | 723 | 92.25 [90.22, 94.16] | 93.22 [91.38, 94.97] | -0.97 [-2.09, +0.14] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Eligible | 50/395 | 12.66 [9.62, 15.70] | 12.66 [9.62, 15.70] | 0.76 [0.00, 1.77] | 96.20 [94.18, 97.97] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Initially correct | 26/299 | 8.70 [6.02, 11.71] | 8.70 [6.02, 11.71] | 0.67 [0.00, 1.67] | 98.33 [96.66, 99.67] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Eligible | 62/395 | 15.70 [12.41, 18.99] | 15.70 [12.41, 18.99] | 1.52 [0.51, 2.78] | 94.18 [91.90, 96.20] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Initially correct | 34/297 | 11.45 [8.42, 14.81] | 11.45 [8.42, 14.81] | 1.35 [0.34, 2.69] | 96.97 [95.29, 98.65] |
| Qwen Outcome-GRPO | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome-GRPO | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen CausalDDx-GRPO-only (ontology) | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen CausalDDx-GRPO-only (ontology) | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | Eligible | 173/395 | 43.80 [38.99, 48.61] | 43.80 [38.99, 48.61] | 0.00 [0.00, 0.00] | 15.48 [12.15, 18.99] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | Initially correct | 118/256 | 46.09 [40.23, 51.95] | 46.09 [40.23, 51.95] | 0.00 [0.00, 0.00] | 8.98 [7.81, 10.55] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | Eligible | 50/395 | 12.66 [9.37, 15.95] | 12.66 [9.37, 15.95] | 1.27 [0.25, 2.53] | 89.11 [86.08, 91.91] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | Initially correct | 25/269 | 9.29 [5.95, 12.64] | 9.29 [5.95, 12.64] | 0.37 [0.00, 1.12] | 91.45 [88.10, 94.42] |
| MedGemma Outcome-GRPO | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome-GRPO | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma CausalDDx-GRPO-only (ontology) | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma CausalDDx-GRPO-only (ontology) | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | 395 | -3.80 [-10.13, +2.53] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | 395 | +8.10 [+2.53, +13.67] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | 395 | -34.94 [-40.25, -29.37] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | 395 | -23.04 [-28.35, -17.72] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | 395 | -5.32 [-9.62, -1.01] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | 395 | -37.22 [-42.53, -31.90] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | 395 | -2.28 [-7.09, +2.53] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | 395 | -34.18 [-40.00, -28.35] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 241 | +0.81 [-1.90, +3.49] | +1.88 [-0.16, +3.91] | -1.07 [-3.46, +1.23] | -7.83 [-11.97, -3.83] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 241 | +5.81 [+2.07, +9.96] | +8.09 [+4.98, +11.20] | -2.28 [-5.39, +0.83] | -12.03 [-18.26, -5.81] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +0.34 [-1.90, +2.60] | +0.17 [-1.33, +1.66] | +0.17 [-1.78, +2.10] | -3.76 [-6.74, -0.72] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +2.53 [-0.76, +5.82] | +5.19 [+2.91, +7.47] | -2.66 [-5.44, +0.13] | -8.35 [-12.91, -3.80] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | concordant | drop | 125 | +4.31 [+1.21, +7.66] | +3.44 [+0.46, +6.56] | +0.87 [-2.08, +3.82] | -6.92 [-13.18, -0.96] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | concordant | flip | 125 | +2.40 [-3.20, +8.00] | +7.60 [+3.60, +11.61] | -5.20 [-9.60, -0.80] | -15.20 [-23.22, -7.20] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 247 | -2.05 [-5.57, +1.55] | -0.40 [-1.44, +0.58] | -1.65 [-4.98, +1.70] | +0.12 [-1.81, +2.17] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 247 | -13.36 [-18.62, -8.10] | +1.62 [+0.20, +3.24] | -14.98 [-20.04, -9.92] | -2.43 [-5.67, +0.40] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +0.11 [-2.63, +2.81] | -0.51 [-1.26, +0.20] | +0.62 [-2.02, +3.20] | +0.45 [-0.94, +1.95] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | -10.13 [-13.92, -6.08] | +1.27 [+0.13, +2.53] | -11.39 [-15.19, -7.59] | -3.04 [-5.58, -0.76] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 175 | -0.91 [-5.23, +3.39] | -0.22 [-1.54, +1.01] | -0.69 [-4.71, +3.31] | +0.38 [-2.08, +3.04] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 175 | -16.57 [-23.43, -9.71] | +2.00 [+0.29, +4.00] | -18.57 [-24.86, -12.29] | -4.00 [-8.00, -0.57] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 254 | +16.87 [+12.65, +21.14] | +9.84 [+6.83, +12.96] | +7.03 [+3.89, +10.18] | +7.33 [+2.24, +12.45] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 254 | +16.54 [+11.42, +21.65] | +12.20 [+8.27, +16.14] | +4.33 [+0.59, +8.07] | +1.57 [-6.30, +9.06] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +7.43 [+3.98, +10.97] | +4.22 [+1.78, +6.71] | +3.21 [+0.81, +5.71] | +1.86 [-1.93, +5.61] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +14.68 [+10.13, +19.49] | +10.00 [+6.84, +13.16] | +4.68 [+1.27, +8.23] | +5.82 [+0.00, +11.65] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | concordant | drop | 133 | +17.87 [+11.86, +24.25] | +9.55 [+5.20, +14.00] | +8.33 [+4.12, +12.71] | +3.84 [-3.19, +10.76] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | concordant | flip | 133 | +18.80 [+12.03, +26.32] | +11.65 [+6.02, +17.67] | +7.14 [+1.88, +12.41] | -0.75 [-12.05, +11.28] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 261 | +14.40 [+9.63, +19.10] | +0.37 [-0.85, +1.68] | +14.03 [+9.46, +18.51] | -1.89 [-4.11, +0.16] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 261 | -0.77 [-6.90, +5.36] | +1.53 [-0.19, +3.26] | -2.30 [-8.24, +3.64] | -1.53 [-4.98, +1.92] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +7.20 [+3.50, +10.89] | +0.86 [-0.19, +2.00] | +6.34 [+2.74, +9.90] | -0.89 [-2.73, +0.92] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +2.03 [-2.78, +7.09] | +0.89 [-0.51, +2.41] | +1.14 [-3.42, +5.95] | -2.28 [-5.06, +0.51] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 176 | +13.74 [+7.69, +20.00] | -0.12 [-1.82, +1.67] | +13.86 [+7.92, +19.77] | -2.65 [-5.55, -0.01] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 176 | -2.27 [-10.23, +5.11] | +0.85 [-1.14, +2.84] | -3.12 [-10.80, +4.26] | -3.98 [-7.95, +0.00] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 291 | -0.21 [-3.17, +2.73] | -1.28 [-3.43, +0.78] | +1.07 [-1.14, +3.26] | +0.76 [-2.08, +3.65] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 291 | -2.06 [-7.22, +2.75] | -1.03 [-3.78, +1.72] | -1.03 [-5.15, +3.09] | -1.37 [-5.15, +2.41] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +2.29 [-0.48, +5.04] | -0.57 [-2.43, +1.24] | +2.86 [+0.74, +4.90] | +0.37 [-2.13, +2.85] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +0.51 [-4.56, +5.32] | -1.27 [-3.92, +1.14] | +1.77 [-2.28, +5.82] | -3.04 [-6.58, +0.51] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 141 | +0.59 [-3.05, +4.16] | -3.59 [-6.40, -0.93] | +4.18 [+1.57, +7.04] | -3.41 [-6.49, -0.64] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 141 | -4.96 [-10.64, +0.71] | -3.19 [-6.38, -0.35] | -1.77 [-7.09, +3.19] | -3.55 [-7.09, +0.00] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 286 | +3.62 [+0.51, +6.57] | -1.29 [-3.29, +0.48] | +4.91 [+2.66, +7.18] | -0.88 [-3.36, +1.55] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 286 | +1.40 [-3.50, +6.29] | -1.92 [-4.37, +0.35] | +3.32 [-0.87, +7.34] | -1.05 [-4.90, +2.80] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +3.77 [+0.90, +6.61] | -0.69 [-2.24, +0.81] | +4.45 [+2.24, +6.62] | -0.19 [-2.30, +1.91] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +1.27 [-3.54, +5.82] | -1.52 [-3.67, +0.51] | +2.78 [-1.39, +6.96] | -1.52 [-4.81, +1.77] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 162 | +4.19 [+0.96, +7.46] | -1.75 [-3.80, +0.07] | +5.95 [+3.07, +8.93] | +0.06 [-1.42, +1.47] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 162 | +1.85 [-4.32, +8.02] | -1.54 [-3.70, +0.31] | +3.40 [-2.17, +8.95] | -0.62 [-3.09, +1.85] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 288 | -0.34 [-3.12, +2.42] | -0.16 [-1.78, +1.47] | -0.19 [-2.43, +2.07] | +3.27 [+0.87, +5.64] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 288 | +1.39 [-3.47, +6.26] | +1.39 [-0.87, +3.82] | +0.00 [-3.99, +4.17] | +0.69 [-3.47, +4.86] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +0.78 [-1.61, +3.14] | +0.32 [-1.09, +1.78] | +0.46 [-1.50, +2.40] | +2.59 [+0.51, +4.73] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +2.78 [-2.03, +7.59] | +0.76 [-1.27, +2.78] | +2.03 [-2.28, +6.33] | -1.52 [-5.06, +2.03] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 139 | -0.49 [-3.85, +2.66] | -1.44 [-3.22, +0.11] | +0.96 [-1.75, +3.54] | +1.39 [-1.15, +4.12] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 139 | -2.88 [-7.91, +2.16] | -1.08 [-2.88, +0.72] | -1.80 [-6.47, +2.88] | +2.16 [-1.44, +5.76] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 282 | +3.00 [+0.44, +5.57] | -1.15 [-2.59, +0.25] | +4.15 [+2.00, +6.32] | -1.37 [-3.67, +0.89] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 282 | +2.13 [-2.48, +6.74] | -1.60 [-3.55, +0.18] | +3.72 [-0.35, +7.98] | -1.06 [-4.62, +2.84] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +2.25 [-0.11, +4.62] | -0.90 [-2.06, +0.25] | +3.15 [+1.12, +5.13] | -1.17 [-3.03, +0.69] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +3.54 [-1.01, +8.10] | -1.77 [-3.54, +0.00] | +5.32 [+1.26, +9.49] | -0.51 [-3.80, +3.04] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 161 | +3.23 [+0.29, +6.03] | -1.23 [-2.57, -0.02] | +4.47 [+1.63, +7.26] | +0.88 [-1.28, +3.13] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 161 | +1.86 [-3.11, +7.45] | -1.55 [-3.42, +0.00] | +3.42 [-1.86, +8.70] | +1.86 [-1.86, +5.59] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 241 | -2.23 [-3.87, -0.80] | +2.75 [-0.37, +5.94] | -0.20 [-1.63, +1.27] | -3.04 [-5.34, -0.80] | -4.98 [-8.57, -1.57] | +2.85 [+0.19, +5.54] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 241 | +2.49 [+0.83, +4.56] | +10.79 [+6.64, +15.35] | +0.41 [-1.24, +2.49] | -3.32 [-6.64, +0.00] | -8.30 [-13.28, -3.32] | +3.73 [+0.00, +7.88] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | -1.80 [-2.97, -0.80] | -0.09 [-2.60, +2.34] | -0.09 [-0.94, +0.80] | -2.14 [-4.11, -0.19] | -1.71 [-4.41, +1.03] | +2.05 [-0.08, +4.17] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +1.77 [+0.76, +3.04] | +8.61 [+5.06, +12.15] | +0.76 [-0.76, +2.53] | -0.76 [-3.80, +2.28] | -6.84 [-10.38, -3.04] | +1.52 [-2.03, +5.06] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | concordant | drop | 125 | -0.02 [-0.02, -0.02] | +2.57 [-2.44, +7.67] | +0.00 [+0.00, +0.00] | -4.33 [-7.68, -1.23] | -2.59 [-7.69, +2.42] | +4.33 [+1.24, +7.68] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | concordant | flip | 125 | +0.00 [+0.00, +0.00] | +12.80 [+6.40, +20.00] | +0.00 [+0.00, +0.00] | -2.40 [-8.00, +3.20] | -12.80 [-20.00, -6.40] | +2.40 [-3.20, +8.00] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 247 | -2.18 [-3.80, -0.80] | -0.59 [-3.72, +2.53] | -1.84 [-3.33, -0.55] | -0.13 [-3.37, +3.07] | -1.59 [-5.02, +1.84] | -1.71 [-5.18, +1.87] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 247 | +2.43 [+0.81, +4.45] | +18.62 [+13.77, +23.48] | +2.02 [+0.40, +3.64] | +15.79 [+10.93, +20.65] | -16.19 [-21.46, -10.93] | -13.77 [-19.03, -8.50] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | -1.80 [-2.97, -0.80] | -2.64 [-5.07, -0.24] | -1.52 [-2.60, -0.59] | -1.91 [-4.38, +0.57] | +0.84 [-1.88, +3.59] | +0.39 [-2.31, +3.05] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +1.77 [+0.76, +3.04] | +14.68 [+11.14, +18.48] | +2.03 [+0.76, +3.54] | +11.90 [+8.10, +15.70] | -12.91 [-16.96, -8.86] | -9.87 [-13.92, -5.82] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 175 | -1.19 [-2.80, +0.14] | -0.69 [-4.50, +3.13] | -1.17 [-2.79, +0.19] | -0.29 [-4.36, +3.81] | -0.50 [-4.64, +3.55] | -0.88 [-5.21, +3.42] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 175 | +1.14 [+0.00, +2.86] | +21.71 [+15.43, +28.00] | +1.14 [+0.00, +2.86] | +17.71 [+11.43, +24.00] | -20.57 [-26.86, -14.29] | -16.57 [-23.43, -9.71] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 254 | +13.71 [+10.09, +17.56] | +3.01 [-0.06, +6.10] | +0.20 [-3.05, +3.40] | -3.17 [-5.48, -0.94] | +10.70 [+6.22, +15.19] | +3.37 [-0.30, +7.04] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 254 | +13.39 [+9.45, +17.72] | +8.27 [+3.94, +12.60] | +0.39 [-3.15, +3.94] | -3.15 [-6.69, +0.00] | +5.12 [-1.18, +11.02] | +3.54 [-1.18, +8.27] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +5.29 [+2.27, +8.37] | +1.15 [-1.22, +3.51] | +0.14 [-2.38, +2.73] | -2.14 [-4.11, -0.19] | +4.14 [+0.81, +7.56] | +2.28 [-0.42, +5.09] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +13.92 [+10.38, +17.72] | +6.33 [+2.78, +9.87] | +1.01 [-2.03, +4.05] | -0.76 [-3.80, +2.28] | +7.59 [+2.78, +12.41] | +1.77 [-2.28, +6.08] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | concordant | drop | 133 | +13.39 [+8.15, +19.00] | +3.15 [-1.47, +7.80] | +1.92 [-2.16, +6.19] | -4.49 [-7.66, -1.51] | +10.24 [+3.73, +16.75] | +6.41 [+2.03, +11.00] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | concordant | flip | 133 | +14.29 [+9.02, +20.30] | +7.52 [+0.75, +14.29] | +3.01 [-1.50, +7.52] | -4.51 [-9.02, +0.00] | +6.77 [-2.26, +15.79] | +7.52 [+1.50, +14.29] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 261 | +13.80 [+10.09, +17.61] | +0.72 [-2.36, +3.93] | +14.38 [+10.65, +18.22] | -0.60 [-3.72, +2.61] | +13.08 [+8.33, +17.77] | +14.98 [+10.32, +19.51] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 261 | +13.41 [+9.58, +17.62] | +16.48 [+11.49, +21.07] | +12.64 [+8.81, +16.86] | +14.18 [+9.20, +19.16] | -3.07 [-9.20, +3.07] | -1.53 [-7.66, +4.60] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +5.29 [+2.27, +8.37] | -0.60 [-3.15, +1.97] | +4.87 [+1.73, +7.99] | -1.91 [-4.38, +0.57] | +5.89 [+2.15, +9.61] | +6.78 [+3.11, +10.39] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +13.92 [+10.38, +17.72] | +13.92 [+10.38, +17.47] | +14.18 [+10.63, +17.97] | +11.90 [+8.10, +15.70] | +0.00 [-4.81, +4.81] | +2.28 [-2.53, +7.34] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 176 | +13.23 [+8.74, +17.92] | +0.69 [-3.38, +4.79] | +14.67 [+10.01, +19.63] | -0.51 [-4.63, +3.64] | +12.54 [+6.41, +18.64] | +15.19 [+9.19, +21.24] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 176 | +13.64 [+9.09, +18.75] | +18.75 [+12.50, +25.00] | +14.77 [+10.23, +19.89] | +15.91 [+9.66, +22.73] | -5.11 [-13.07, +2.27] | -1.14 [-9.09, +6.82] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 291 | -0.53 [-3.12, +2.03] | -1.98 [-4.04, +0.13] | +0.36 [-2.38, +3.05] | -0.32 [-2.57, +1.91] | +1.45 [-0.98, +3.91] | +0.68 [-2.14, +3.49] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 291 | -2.06 [-5.50, +1.37] | -0.34 [-3.78, +3.09] | -0.34 [-3.78, +2.75] | +0.00 [-3.78, +3.78] | -1.72 [-6.19, +2.75] | -0.34 [-4.82, +4.12] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +2.08 [-0.48, +4.65] | -0.97 [-2.86, +0.92] | +2.46 [-0.16, +5.10] | -0.21 [-2.20, +1.80] | +3.05 [+0.70, +5.36] | +2.68 [+0.13, +5.19] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | -0.25 [-4.05, +3.29] | -0.51 [-4.30, +3.29] | +2.53 [-1.01, +6.08] | -0.76 [-4.31, +2.78] | +0.25 [-4.30, +4.81] | +3.29 [-1.27, +7.85] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 141 | +0.93 [-1.78, +3.66] | -1.54 [-3.95, +1.08] | +6.23 [+2.36, +10.41] | +0.34 [-2.05, +2.95] | +2.48 [-0.40, +5.42] | +5.89 [+2.76, +9.35] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 141 | -0.71 [-4.26, +2.84] | +2.84 [-1.42, +7.09] | +4.26 [-0.71, +9.22] | +4.26 [+0.71, +8.51] | -3.55 [-9.22, +2.13] | +0.00 [-5.67, +5.67] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 286 | +0.67 [-1.96, +3.31] | -3.81 [-6.07, -1.59] | +2.40 [+0.08, +4.70] | -2.95 [-5.08, -0.86] | +4.47 [+2.01, +7.03] | +5.35 [+2.65, +7.98] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 286 | +0.00 [-3.16, +3.15] | -2.80 [-6.29, +0.70] | +2.45 [-0.35, +5.24] | -1.40 [-4.90, +2.10] | +2.80 [-1.75, +7.34] | +3.85 [-0.70, +8.39] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +2.08 [-0.48, +4.65] | -2.28 [-4.13, -0.46] | +2.86 [+0.50, +5.20] | -1.69 [-3.54, +0.15] | +4.36 [+1.92, +6.79] | +4.55 [+2.06, +6.99] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | -0.25 [-4.05, +3.29] | -2.28 [-5.57, +1.01] | +2.03 [-1.52, +5.57] | -1.52 [-4.56, +1.52] | +2.03 [-2.53, +6.58] | +3.54 [-0.76, +7.85] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 162 | +1.80 [-1.42, +5.03] | -4.18 [-7.13, -1.22] | +3.52 [+0.54, +6.71] | -2.40 [-4.70, -0.16] | +5.98 [+3.03, +9.03] | +5.91 [+2.90, +8.99] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 162 | +1.23 [-3.09, +4.94] | -1.85 [-6.17, +2.47] | +3.09 [-0.62, +6.79] | -0.62 [-4.94, +3.09] | +3.09 [-3.09, +8.64] | +3.70 [-1.85, +9.26] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 288 | -0.61 [-2.72, +1.46] | -2.05 [-4.02, -0.09] | -2.09 [-4.46, +0.27] | -0.27 [-2.56, +2.02] | +1.44 [-0.95, +3.85] | -1.82 [-4.54, +0.86] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 288 | +0.69 [-2.43, +3.82] | +0.35 [-3.12, +3.82] | -1.04 [-4.17, +2.08] | -0.69 [-4.51, +2.79] | +0.35 [-4.17, +4.86] | -0.35 [-4.86, +4.17] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | +0.56 [-1.45, +2.53] | -1.19 [-2.99, +0.64] | -1.05 [-3.31, +1.14] | -0.21 [-2.20, +1.80] | +1.75 [-0.31, +3.83] | -0.84 [-3.22, +1.49] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +2.03 [-1.27, +5.32] | +0.76 [-3.04, +4.56] | +2.03 [-1.27, +5.32] | -0.76 [-4.31, +2.78] | +1.27 [-3.29, +5.82] | +2.78 [-1.77, +7.34] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | concordant | drop | 139 | -0.13 [-2.63, +2.38] | -1.78 [-3.95, +0.51] | +0.62 [-2.06, +3.19] | +0.36 [-2.06, +3.13] | +1.65 [-1.34, +4.52] | +0.27 [-2.84, +3.15] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | concordant | flip | 139 | +0.72 [-2.88, +4.32] | +1.44 [-2.16, +5.04] | +0.72 [-2.88, +4.32] | +3.60 [+0.00, +7.91] | -0.72 [-5.76, +4.32] | -2.88 [-7.91, +2.16] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 282 | +0.32 [-1.80, +2.47] | -3.15 [-5.29, -1.07] | +2.16 [+0.05, +4.29] | -2.68 [-4.81, -0.58] | +3.47 [+0.88, +6.06] | +4.84 [+2.57, +7.18] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 282 | +1.06 [-2.13, +4.26] | -2.13 [-5.67, +1.42] | +3.19 [+0.00, +6.38] | -1.06 [-4.61, +2.48] | +3.19 [-1.07, +7.80] | +4.26 [+0.00, +8.87] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +0.56 [-1.45, +2.53] | -2.00 [-3.86, -0.21] | +2.05 [+0.04, +4.03] | -1.69 [-3.54, +0.15] | +2.56 [+0.32, +4.85] | +3.74 [+1.59, +5.91] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +2.03 [-1.27, +5.32] | -3.04 [-6.58, +0.25] | +4.05 [+1.01, +7.09] | -1.52 [-4.56, +1.52] | +5.06 [+0.51, +9.62] | +5.57 [+1.27, +9.87] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 161 | +1.12 [-1.50, +3.67] | -3.79 [-6.53, -1.22] | +1.91 [-0.59, +4.42] | -2.12 [-4.32, +0.04] | +4.91 [+1.63, +8.24] | +4.03 [+1.28, +6.71] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 161 | +1.86 [-1.86, +5.59] | -2.48 [-6.83, +1.86] | +2.48 [-1.24, +6.21] | +0.00 [-3.73, +3.73] | +4.35 [-1.24, +10.56] | +2.48 [-2.48, +8.07] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | drop | 241 | +0.81 [-1.90, +3.49] | +0.81 [-1.90, +3.49] | +0.00 | includes zero |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma Outcome-GRPO | flip | 241 | +5.81 [+2.07, +9.96] | +5.81 [+2.07, +9.96] | +0.00 | includes zero |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | drop | 247 | -2.05 [-5.57, +1.55] | -2.05 [-5.57, +1.55] | +0.00 | includes zero |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | flip | 247 | -13.36 [-18.62, -8.10] | -13.36 [-18.62, -8.10] | +0.00 | below zero |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | drop | 254 | +16.87 [+12.65, +21.14] | +16.87 [+12.65, +21.14] | +0.00 | above zero |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma Outcome-GRPO | flip | 254 | +16.54 [+11.42, +21.65] | +16.54 [+11.42, +21.65] | +0.00 | above zero |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | drop | 261 | +14.40 [+9.63, +19.10] | +14.40 [+9.63, +19.10] | +0.00 | above zero |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | flip | 261 | -0.77 [-6.90, +5.36] | -0.77 [-6.90, +5.36] | +0.00 | includes zero |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | drop | 291 | -0.28 [-3.22, +2.64] | -0.21 [-3.17, +2.73] | +0.07 | includes zero |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen Outcome-GRPO | flip | 291 | -2.41 [-7.22, +2.07] | -2.06 [-7.22, +2.75] | +0.34 | includes zero |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | drop | 286 | +3.75 [+0.64, +6.71] | +3.62 [+0.51, +6.57] | -0.13 | above zero |
| Qwen CausalDDx-Anchor-direct-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | flip | 286 | +1.05 [-3.85, +5.94] | +1.40 [-3.50, +6.29] | +0.35 | includes zero |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | drop | 288 | -0.44 [-3.20, +2.32] | -0.34 [-3.12, +2.42] | +0.10 | includes zero |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen Outcome-GRPO | flip | 288 | +1.04 [-3.82, +5.90] | +1.39 [-3.47, +6.26] | +0.35 | includes zero |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | drop | 282 | +3.12 [+0.55, +5.69] | +3.00 [+0.44, +5.57] | -0.12 | above zero |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | flip | 282 | +1.77 [-2.84, +6.38] | +2.13 [-2.48, +6.74] | +0.35 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome-GRPO | 395 | 1185 | 9 | 8 | 0 | 0.6245403289794922 |
| Qwen CausalDDx-GRPO-only (ontology) | 395 | 1185 | 5 | 8 | 0 | 0.49996376037597656 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Direct 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 0.045 / 0.00 | 3 | 0 | 10 | 126 | 2.6804 | 248 | 937 | 0.6278 | 2.3722 |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 0.045 / 0.00 | 3 | 0 | 11 | 147 | 2.6250 | 229 | 956 | 0.5797 | 2.4203 |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 3 | 0 | 6 | 279 | 1.3577 | 188 | 997 | 0.4759 | 2.5241 |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 0.020 / 0.00 | 2 | 0 | 3 | 391 | 0.0898 | 157 | 1028 | 0.3975 | 2.6025 |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 0.040 / 0.00 | 2 | 0 | 3 | 268 | 1.0050 | 186 | 999 | 0.4709 | 2.5291 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Direct 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 0.045 / 0.00 | 190/728 (26.10%) | 1185 | 78.73 [76.20, 81.10] | 73.79 [68.02, 79.17] | 80.04 [77.39, 82.66] | 12.66 [9.62, 15.70] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 0.045 / 0.00 | 190/725 (26.21%) | 1185 | 77.64 [75.19, 79.92] | 73.80 [67.74, 79.43] | 78.56 [75.94, 81.12] | 15.70 [12.41, 18.99] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 271/1052 (25.76%) | 1185 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 23.29 [19.24, 27.59] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 0.020 / 0.00 | 276/930 (29.68%) | 789 | 88.97 [86.58, 91.25] | 60.98 [50.65, 71.05] | 92.22 [89.94, 94.35] | 43.80 [38.99, 48.61] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 0.040 / 0.00 | 270/963 (28.04%) | 783 | 87.99 [85.62, 90.29] | 54.74 [45.10, 64.44] | 92.59 [90.36, 94.66] | 12.66 [9.37, 15.95] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 0.045 / 0.00 | Qwen Outcome-GRPO | 291 | +1.07 [-1.14, +3.26] | -1.28 [-3.43, +0.78] | -1.03 [-5.15, +3.09] | -1.03 [-3.78, +1.72] |
| Qwen CausalDDx-Anchor-direct-045-s2027 | 0.045 / 0.00 | Qwen CausalDDx-GRPO-only (ontology) | 286 | +4.91 [+2.66, +7.18] | -1.29 [-3.29, +0.48] | +3.32 [-0.87, +7.34] | -1.92 [-4.37, +0.35] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 0.045 / 0.00 | Qwen Outcome-GRPO | 288 | -0.19 [-2.43, +2.07] | -0.16 [-1.78, +1.47] | +0.00 [-3.99, +4.17] | +1.39 [-0.87, +3.82] |
| Qwen CausalDDx-Anchor-hybrid-045-s2027 | 0.045 / 0.00 | Qwen CausalDDx-GRPO-only (ontology) | 282 | +4.15 [+2.00, +6.32] | -1.15 [-2.59, +0.25] | +3.72 [-0.35, +7.98] | -1.60 [-3.55, +0.18] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 0.020 / 0.00 | MedGemma Outcome-GRPO | 241 | -1.07 [-3.46, +1.23] | +1.88 [-0.16, +3.91] | -2.28 [-5.39, +0.83] | +8.09 [+4.98, +11.20] |
| MedGemma CausalDDx-Anchor-hybrid-020-s2027 | 0.020 / 0.00 | MedGemma CausalDDx-GRPO-only (ontology) | 247 | -1.65 [-4.98, +1.70] | -0.40 [-1.44, +0.58] | -14.98 [-20.04, -9.92] | +1.62 [+0.20, +3.24] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 0.040 / 0.00 | MedGemma Outcome-GRPO | 254 | +7.03 [+3.89, +10.18] | +9.84 [+6.83, +12.96] | +4.33 [+0.59, +8.07] | +12.20 [+8.27, +16.14] |
| MedGemma CausalDDx-Anchor-hybrid-040-s2027 | 0.040 / 0.00 | MedGemma CausalDDx-GRPO-only (ontology) | 261 | +14.03 [+9.46, +18.51] | +0.37 [-0.85, +1.68] | -2.30 [-8.24, +3.64] | +1.53 [-0.19, +3.26] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 192 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 8.327e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. Each of the four v2 policies uses the same seed, 2027. These intervals quantify case variability conditional on training.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence b692ba7b1877a8eb32286e10d87180da135a2574a9257c7188ab2ce9e5147df6. Independent calculation 1a6abd987313bce2f29e25247f0d41d4260064fe69e167bcdca6e891dda3cdf0. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | c7f77cf7fe1cd3b765e921a0637c4c8e4c6c6053e9da2bf37662427f7d6dfa6d |
| assignments.json | 246ae66b8a2a7f52894918ec897d64ce94781b302cd68ce4f70895f8fb25fe18 |
| design.json | 9de0f6ea5b9541a3140f32ad15adc0cddee15f909565cabbb7ddfde6900a1019 |
| text.json | 9be615717569f960556b9b3e3b4a297b40b7eee3ff6ca65871d8fc0830c67331 |
| grid.json | fd3ff0ae273f1c47c56713f6dca1828a2c288c6d720a3fad5d32b63cbc2e47c2 |
| visual.json | fc7e1c87d12c3eb19613bb40a0a135450f28f188d1bd31b46473d9bb014eab94 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_anchor_hybrid_g020 | 2f75873af89b9b2c9f837d31004d66edc343131ce386e9147160c70d3b54a416 | 8292901d3baf11ba0572f45edc6ebff61b472742a7ca50f7b15f1a139432a568 |
| mg4_anchor_hybrid_g040 | 39fcee7ea09c630c8c60d47a87a146ebf3b1ba39a38266fee07c1753b5109be0 | 871385fbfefea59635986801fa059931b9f14453a25a8790f01684bbd4fd3963 |
| q9_anchor_direct_g045 | 6c5a3d12544c446c6040409e02b188befb8e5422dd114498f5eb638e9e8413f9 | be6bdbc377c2d976b93f7b5f348c37a2818ba2e4c8a3e7dbeccb80b1ab5610e4 |
| q9_anchor_hybrid_g045 | 9b83d1bc0489f102fec1b966eb28f181797bb8b2e268d2d8fbd98a056d6dc466 | 3f8228cedfb8191a482d58a50e7211848669251a1f86eec30c41a4a30fa29ca5 |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_anchor_hybrid_g020 | 48c2a58629b0755c4f5ec43b848e012406788cf3332f1c43a944c78e8c866c5f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_anchor_hybrid_g040 | aea79853d371332377546a64397226d27e1c470f7957e4630292daed3664879f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_anchor_direct_g045 | e6f4c38e469f673c2db3b45934c48de564046e357dd75767408b08e7b430c7ff | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_anchor_hybrid_g045 | 546d9bbea06e9721363166f419978c9b54444739bb8d225013d44fd6adfe9e44 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | cb2343de9bc3b2d112dea7969db241f69688a2f6ca41e2ea6d85a40fb5871171 |
| replay_effects | d3bc66fc4f2a919a4b8a89f04bf4575cd7f7e5cf2b659b0a023f9994ab89a795 |
| signed_effects | be24642e8ce7afbe48aed32ec762cc9e19b516df192a307f4857f3be13aad24f |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | common_correct | All | 241 | -1.07 [-3.46, 1.23] | 1.88 [-0.16, 3.91] | 0.81 [-1.90, 3.49] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | common_correct | Absent injection | 200 | -0.07 [-2.57, 2.39] | 3.36 [1.23, 5.58] | 3.29 [0.60, 6.01] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | common_correct | Present erasure | 3 | 16.28 [-0.00, 48.29] | -5.24 [-15.19, -0.01] | 11.04 [-0.01, 33.10] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | common_correct | Mixed | 38 | -7.68 [-14.23, -1.54] | -5.35 [-11.19, 0.16] | -13.03 [-22.79, -4.53] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 0.17 [-1.78, 2.10] | 0.17 [-1.33, 1.66] | 0.34 [-1.90, 2.60] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 328 | 1.19 [-0.89, 3.25] | 1.16 [-0.44, 2.80] | 2.35 [0.01, 4.66] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 3 | 16.28 [-0.00, 48.29] | -5.24 [-15.19, -0.01] | 11.04 [-0.01, 33.10] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | all_eligible | Mixed | 64 | -5.81 [-10.03, -1.84] | -4.67 [-8.38, -1.20] | -10.48 [-16.83, -4.91] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | concordant | All | 125 | 0.87 [-2.08, 3.82] | 3.44 [0.46, 6.56] | 4.31 [1.21, 7.66] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | concordant | Absent injection | 125 | 0.87 [-2.08, 3.82] | 3.44 [0.46, 6.56] | 4.31 [1.21, 7.66] |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_anchor_hybrid_g020 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | common_correct | All | 247 | -1.65 [-4.98, 1.70] | -0.40 [-1.44, 0.58] | -2.05 [-5.57, 1.55] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | common_correct | Absent injection | 242 | -1.67 [-5.15, 1.70] | -0.25 [-1.23, 0.69] | -1.91 [-5.56, 1.62] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | common_correct | Present erasure | 3 | 11.01 [-0.01, 33.01] | -0.00 [-0.00, 0.00] | 11.01 [-0.01, 33.01] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | common_correct | Mixed | 2 | -18.98 [-18.98, -18.98] | -19.00 [-19.00, -19.00] | -37.99 [-37.99, -37.99] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 0.62 [-2.02, 3.20] | -0.51 [-1.26, 0.20] | 0.11 [-2.63, 2.81] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 388 | 0.64 [-1.96, 3.33] | -0.42 [-1.18, 0.29] | 0.22 [-2.49, 3.06] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 3 | 11.01 [-0.01, 33.01] | -0.00 [-0.00, 0.00] | 11.01 [-0.01, 33.01] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | all_eligible | Mixed | 4 | -9.50 [-28.47, -0.00] | -9.50 [-28.50, 0.01] | -18.99 [-56.97, -0.00] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | concordant | All | 175 | -0.69 [-4.71, 3.31] | -0.22 [-1.54, 1.01] | -0.91 [-5.23, 3.39] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | concordant | Absent injection | 174 | -0.89 [-4.93, 3.08] | -0.22 [-1.55, 1.01] | -1.10 [-5.46, 3.13] |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | 33.01 | 0.00 | 33.01 |
| mg4_anchor_hybrid_g020 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | common_correct | All | 254 | 7.03 [3.89, 10.18] | 9.84 [6.83, 12.96] | 16.87 [12.65, 21.14] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | common_correct | Absent injection | 204 | 8.82 [5.11, 12.69] | 11.86 [8.22, 15.61] | 20.68 [15.61, 26.04] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | common_correct | Present erasure | 12 | -0.31 [-2.67, 2.09] | -5.82 [-9.11, -2.55] | -6.13 [-7.55, -4.39] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | common_correct | Mixed | 38 | -0.27 [-5.72, 4.82] | 3.96 [0.47, 8.54] | 3.69 [-0.44, 8.83] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 3.21 [0.81, 5.71] | 4.22 [1.78, 6.71] | 7.43 [3.98, 10.97] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 314 | 4.51 [1.76, 7.31] | 5.40 [2.53, 8.37] | 9.92 [5.92, 14.04] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 16 | 1.82 [-2.63, 7.04] | -5.33 [-10.07, -1.67] | -3.51 [-9.92, 3.26] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | all_eligible | Mixed | 65 | -2.76 [-8.83, 2.86] | 0.85 [-3.76, 5.20] | -1.91 [-10.23, 5.41] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | concordant | All | 133 | 8.33 [4.12, 12.71] | 9.55 [5.20, 14.00] | 17.87 [11.86, 24.25] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | concordant | Absent injection | 131 | 8.43 [4.16, 12.99] | 9.65 [5.28, 14.26] | 18.08 [11.91, 24.57] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | concordant | Present erasure | 2 | 1.78 [-0.08, 3.63] | 2.66 [0.09, 5.24] | 4.44 [0.01, 8.87] |
| mg4_anchor_hybrid_g040 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | common_correct | All | 261 | 14.03 [9.46, 18.51] | 0.37 [-0.85, 1.68] | 14.40 [9.63, 19.10] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | common_correct | Absent injection | 240 | 14.65 [9.71, 19.51] | 0.22 [-1.09, 1.59] | 14.87 [9.79, 19.89] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | common_correct | Present erasure | 5 | 4.97 [4.97, 4.97] | 0.34 [0.34, 0.34] | 5.31 [5.31, 5.31] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | common_correct | Mixed | 16 | 7.49 [1.74, 15.36] | 2.67 [-0.40, 5.81] | 10.15 [4.80, 19.62] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 6.34 [2.74, 9.90] | 0.86 [-0.19, 2.00] | 7.20 [3.50, 10.89] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 365 | 6.79 [2.91, 10.68] | 0.34 [-0.71, 1.41] | 7.13 [3.18, 11.14] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 7 | 3.55 [3.55, 3.55] | 0.24 [0.24, 0.24] | 3.79 [3.79, 3.80] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | all_eligible | Mixed | 23 | 0.04 [-9.70, 8.95] | 9.31 [2.49, 17.62] | 9.35 [4.05, 16.55] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | concordant | All | 176 | 13.86 [7.92, 19.77] | -0.12 [-1.82, 1.67] | 13.74 [7.69, 20.00] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | concordant | Absent injection | 174 | 14.00 [7.91, 20.03] | -0.10 [-1.83, 1.72] | 13.90 [7.64, 20.15] |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_anchor_hybrid_g040 | mg4_sonly_ont_v2 | concordant | Mixed | 2 | 1.95 [1.95, 1.95] | -1.97 [-1.97, -1.97] | -0.01 [-0.01, -0.01] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | common_correct | All | 291 | 1.07 [-1.14, 3.26] | -1.28 [-3.43, 0.78] | -0.21 [-3.17, 2.73] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 158 | 4.17 [1.61, 6.96] | -3.33 [-6.23, -0.65] | 0.83 [-2.98, 4.51] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 79 | -1.21 [-5.73, 3.22] | 3.11 [0.87, 5.51] | 1.90 [-3.57, 7.27] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 54 | -4.68 [-10.22, 0.43] | -1.68 [-9.02, 5.20] | -6.36 [-14.49, 1.52] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | 2.86 [0.74, 4.90] | -0.57 [-2.43, 1.24] | 2.29 [-0.48, 5.04] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | 6.38 [3.62, 9.25] | -2.32 [-4.60, -0.19] | 4.07 [0.47, 7.69] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 108 | -0.36 [-4.06, 3.31] | 0.95 [-1.52, 3.35] | 0.59 [-4.04, 5.23] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 72 | -2.82 [-7.37, 1.42] | 2.35 [-3.71, 8.11] | -0.47 [-7.34, 6.05] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | concordant | All | 141 | 4.18 [1.57, 7.04] | -3.59 [-6.40, -0.93] | 0.59 [-3.05, 4.16] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 116 | 4.19 [1.23, 7.56] | -4.43 [-7.89, -1.30] | -0.24 [-4.54, 3.98] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 23 | 4.77 [1.32, 9.34] | 1.30 [0.26, 2.99] | 6.07 [1.99, 11.29] |
| q9_anchor_direct_g045 | q9_outcome_acl_v2 | concordant | Mixed | 2 | -2.70 [-2.70, -2.70] | -11.40 [-11.40, -11.40] | -14.10 [-14.10, -14.10] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | common_correct | All | 286 | 4.91 [2.66, 7.18] | -1.29 [-3.29, 0.48] | 3.62 [0.51, 6.57] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 197 | 5.06 [2.56, 7.69] | -1.93 [-4.16, 0.07] | 3.13 [-0.42, 6.55] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 66 | 6.06 [1.31, 11.10] | 0.29 [-1.77, 2.36] | 6.35 [0.53, 12.56] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 23 | 0.37 [-6.51, 7.39] | -0.41 [-13.04, 11.61] | -0.04 [-14.94, 14.63] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 4.45 [2.24, 6.62] | -0.69 [-2.24, 0.81] | 3.77 [0.90, 6.61] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 267 | 5.40 [2.77, 8.12] | -1.14 [-2.91, 0.51] | 4.26 [0.98, 7.66] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 92 | 4.00 [-0.66, 8.63] | 0.16 [-1.83, 2.05] | 4.16 [-1.12, 9.60] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 36 | -1.40 [-6.55, 4.35] | 0.51 [-8.26, 9.04] | -0.89 [-11.89, 10.25] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | concordant | All | 162 | 5.95 [3.07, 8.93] | -1.75 [-3.80, 0.07] | 4.19 [0.96, 7.46] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 138 | 4.97 [1.80, 8.08] | -2.05 [-4.46, 0.04] | 2.92 [-0.68, 6.39] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 24 | 11.57 [5.48, 19.33] | -0.03 [-0.11, 0.03] | 11.55 [5.47, 19.23] |
| q9_anchor_direct_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | common_correct | All | 288 | -0.19 [-2.43, 2.07] | -0.16 [-1.78, 1.47] | -0.34 [-3.12, 2.42] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 159 | 2.95 [0.77, 5.32] | -1.68 [-3.21, -0.26] | 1.27 [-1.75, 4.41] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 79 | -6.91 [-12.96, -1.11] | 4.12 [1.55, 6.88] | -2.78 [-8.98, 3.32] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 50 | 0.45 [-3.56, 4.33] | -2.08 [-8.78, 4.67] | -1.63 [-8.62, 5.72] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | 0.46 [-1.50, 2.40] | 0.32 [-1.09, 1.78] | 0.78 [-1.61, 3.14] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 215 | 3.77 [1.48, 6.13] | -1.39 [-2.65, -0.28] | 2.38 [-0.34, 5.22] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 107 | -5.46 [-10.21, -0.96] | 2.10 [-0.33, 4.40] | -3.37 [-8.43, 1.54] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 73 | -0.63 [-4.30, 2.95] | 2.76 [-2.61, 7.97] | 2.12 [-3.92, 8.10] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | concordant | All | 139 | 0.96 [-1.75, 3.54] | -1.44 [-3.22, 0.11] | -0.49 [-3.85, 2.66] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 117 | 1.93 [-0.55, 4.44] | -1.96 [-3.69, -0.46] | -0.03 [-3.39, 3.20] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 21 | -4.54 [-15.02, 5.13] | 1.20 [-4.53, 7.56] | -3.34 [-14.76, 6.53] |
| q9_anchor_hybrid_g045 | q9_outcome_acl_v2 | concordant | Mixed | 1 | 2.53 | 3.62 | 6.15 |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | common_correct | All | 282 | 4.15 [2.00, 6.32] | -1.15 [-2.59, 0.25] | 3.00 [0.44, 5.57] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 199 | 5.18 [2.78, 7.69] | -0.61 [-1.77, 0.55] | 4.56 [2.03, 7.24] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 64 | 1.27 [-3.92, 6.36] | -1.38 [-4.57, 1.58] | -0.11 [-6.93, 6.57] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 19 | 3.14 [-3.03, 9.19] | -6.01 [-18.26, 6.12] | -2.87 [-16.80, 10.16] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 3.15 [1.12, 5.13] | -0.90 [-2.06, 0.25] | 2.25 [-0.11, 4.62] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 267 | 4.60 [2.28, 7.00] | -0.58 [-1.57, 0.36] | 4.01 [1.55, 6.56] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 91 | 1.22 [-3.10, 5.30] | -0.60 [-2.96, 1.69] | 0.62 [-4.75, 5.85] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 37 | -2.55 [-9.04, 3.35] | -3.86 [-11.23, 3.82] | -6.42 [-16.92, 3.71] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | concordant | All | 161 | 4.47 [1.63, 7.26] | -1.23 [-2.57, -0.02] | 3.23 [0.29, 6.03] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 140 | 4.96 [2.11, 7.87] | -0.88 [-2.25, 0.39] | 4.08 [1.32, 6.95] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 21 | 1.17 [-8.27, 9.71] | -3.58 [-8.39, 0.01] | -2.41 [-13.72, 7.54] |
| q9_anchor_hybrid_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_anchor_hybrid_g020 | all_text | All | 395 | 43.80 [38.99, 48.61] |
| mg4_anchor_hybrid_g020 | all_text | Absent | 392 | 43.37 [38.52, 47.96] |
| mg4_anchor_hybrid_g020 | all_text | Present | 3 | 100.00 [100.00, 100.00] |
| mg4_anchor_hybrid_g020 | all_text | Unassigned | 0 | — |
| mg4_anchor_hybrid_g020 | correct_text | All | 256 | 46.09 [40.23, 51.95] |
| mg4_anchor_hybrid_g020 | correct_text | Absent | 253 | 45.45 [39.53, 51.38] |
| mg4_anchor_hybrid_g020 | correct_text | Present | 3 | 100.00 [100.00, 100.00] |
| mg4_anchor_hybrid_g020 | correct_text | Unassigned | 0 | — |
| mg4_anchor_hybrid_g040 | all_text | All | 395 | 12.66 [9.37, 15.95] |
| mg4_anchor_hybrid_g040 | all_text | Absent | 365 | 12.88 [9.59, 16.16] |
| mg4_anchor_hybrid_g040 | all_text | Present | 30 | 10.00 [0.00, 20.00] |
| mg4_anchor_hybrid_g040 | all_text | Unassigned | 0 | — |
| mg4_anchor_hybrid_g040 | correct_text | All | 269 | 9.29 [5.95, 12.64] |
| mg4_anchor_hybrid_g040 | correct_text | Absent | 247 | 9.72 [6.48, 13.36] |
| mg4_anchor_hybrid_g040 | correct_text | Present | 22 | 4.55 [0.00, 13.64] |
| mg4_anchor_hybrid_g040 | correct_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | all_text | All | 395 | 47.59 [43.04, 52.15] |
| mg4_outcome_acl_v2 | all_text | Absent | 328 | 55.79 [50.91, 60.98] |
| mg4_outcome_acl_v2 | all_text | Present | 67 | 7.46 [1.49, 14.93] |
| mg4_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| mg4_outcome_acl_v2 | correct_text | All | 275 | 53.45 [48.36, 58.55] |
| mg4_outcome_acl_v2 | correct_text | Absent | 230 | 62.61 [56.96, 68.26] |
| mg4_outcome_acl_v2 | correct_text | Present | 45 | 6.67 [0.00, 15.56] |
| mg4_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | all_text | All | 395 | 35.70 [31.14, 40.25] |
| mg4_sonly_ont_v2 | all_text | Absent | 388 | 36.08 [31.70, 40.72] |
| mg4_sonly_ont_v2 | all_text | Present | 7 | 14.29 [0.00, 42.86] |
| mg4_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| mg4_sonly_ont_v2 | correct_text | All | 279 | 39.78 [34.41, 44.80] |
| mg4_sonly_ont_v2 | correct_text | Absent | 274 | 40.51 [35.40, 45.62] |
| mg4_sonly_ont_v2 | correct_text | Present | 5 | 0.00 [0.00, 0.00] |
| mg4_sonly_ont_v2 | correct_text | Unassigned | 0 | — |
| q9_anchor_direct_g045 | all_text | All | 395 | 12.66 [9.62, 15.70] |
| q9_anchor_direct_g045 | all_text | Absent | 284 | 12.68 [9.15, 16.20] |
| q9_anchor_direct_g045 | all_text | Present | 111 | 12.61 [7.21, 18.92] |
| q9_anchor_direct_g045 | all_text | Unassigned | 0 | — |
| q9_anchor_direct_g045 | correct_text | All | 299 | 8.70 [6.02, 11.71] |
| q9_anchor_direct_g045 | correct_text | Absent | 215 | 6.98 [4.19, 9.77] |
| q9_anchor_direct_g045 | correct_text | Present | 84 | 13.10 [7.14, 20.24] |
| q9_anchor_direct_g045 | correct_text | Unassigned | 0 | — |
| q9_anchor_hybrid_g045 | all_text | All | 395 | 15.70 [12.41, 18.99] |
| q9_anchor_hybrid_g045 | all_text | Absent | 285 | 12.98 [9.47, 16.49] |
| q9_anchor_hybrid_g045 | all_text | Present | 110 | 22.73 [15.45, 30.00] |
| q9_anchor_hybrid_g045 | all_text | Unassigned | 0 | — |
| q9_anchor_hybrid_g045 | correct_text | All | 297 | 11.45 [8.42, 14.81] |
| q9_anchor_hybrid_g045 | correct_text | Absent | 213 | 6.10 [3.29, 8.92] |
| q9_anchor_hybrid_g045 | correct_text | Present | 84 | 25.00 [16.67, 33.33] |
| q9_anchor_hybrid_g045 | correct_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | all_text | All | 395 | 17.97 [14.43, 21.77] |
| q9_outcome_acl_v2 | all_text | Absent | 218 | 22.02 [16.97, 27.06] |
| q9_outcome_acl_v2 | all_text | Present | 177 | 12.99 [8.47, 18.08] |
| q9_outcome_acl_v2 | all_text | Unassigned | 0 | — |
| q9_outcome_acl_v2 | correct_text | All | 296 | 14.19 [10.47, 18.24] |
| q9_outcome_acl_v2 | correct_text | Absent | 163 | 14.11 [9.20, 19.63] |
| q9_outcome_acl_v2 | correct_text | Present | 133 | 14.29 [9.02, 20.30] |
| q9_outcome_acl_v2 | correct_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | all_text | All | 395 | 49.87 [45.32, 54.68] |
| q9_sonly_ont_v2 | all_text | Absent | 286 | 63.64 [58.39, 68.88] |
| q9_sonly_ont_v2 | all_text | Present | 109 | 13.76 [8.26, 20.18] |
| q9_sonly_ont_v2 | all_text | Unassigned | 0 | — |
| q9_sonly_ont_v2 | correct_text | All | 300 | 49.33 [44.67, 54.00] |
| q9_sonly_ont_v2 | correct_text | Absent | 218 | 63.30 [57.34, 68.81] |
| q9_sonly_ont_v2 | correct_text | Present | 82 | 12.20 [6.10, 18.29] |
| q9_sonly_ont_v2 | correct_text | Unassigned | 0 | — |

## Verify the masked development panel and paired intervals · 2026-12-24T22:07:39Z

The 12 fixed policies each returned 1,840 screened development responses. A direct replay and an independent computation verified all 216 estimates and intervals. The clinical leaderboard remains reserved for its prespecified clinical rows. This development analysis did not select a policy or alter training.

The first four panels use the primary development fold. The last two are sensitivity analyses excluding five lesions with the same image in both slots. A contrast subtracts the right-hand policy from the left-hand policy. Values are percentages, differences are percentage points, and brackets show paired 95% intervals.

### Derm7pt diagnosis

181 questions from 181 cases. Reference counts are basal cell carcinoma 7, melanoma 56, nevus 88, other 22, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 60.58 [54.12, 67.92] | 51.79 [39.29, 64.29] | 0 |
| MedGemma Occlusion | 57.24 [52.08, 62.27] | 58.93 [46.43, 71.43] | 2 |
| MedGemma CausalDDx-GRPO-only | 61.92 [53.08, 70.36] | 62.50 [50.00, 75.00] | 0 |
| MedGemma CausalDDx v1 | 58.44 [53.15, 63.57] | 53.57 [41.07, 66.07] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 56.59 [50.16, 63.96] | 50.00 [37.50, 62.50] | 1 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 58.21 [51.72, 65.71] | 53.57 [41.07, 66.07] | 2 |
| Qwen Outcome-GRPO | 61.30 [51.40, 71.33] | 57.14 [44.64, 69.64] | 0 |
| Qwen Occlusion | 59.29 [49.80, 68.86] | 60.71 [48.21, 73.21] | 0 |
| Qwen CausalDDx-GRPO-only | 56.79 [47.89, 65.29] | 60.71 [48.21, 73.21] | 0 |
| Qwen CausalDDx v1 | 56.30 [47.44, 65.03] | 57.14 [44.64, 69.64] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 62.53 [52.69, 72.47] | 55.36 [42.86, 67.86] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 60.71 [51.04, 70.39] | 55.36 [42.86, 67.86] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -1.85 [-8.18, +5.39] | -3.57 [-14.29, +7.14] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | -0.23 [-6.33, +6.72] | +0.00 [-10.71, +10.71] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +1.62 [-2.70, +6.30] | +3.57 [-5.36, +12.50] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | +6.23 [-0.42, +13.83] | -1.79 [-10.71, +7.14] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | +4.42 [-1.30, +10.94] | -1.79 [-10.71, +7.14] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | -1.82 [-7.50, +2.05] | +0.00 [+0.00, +0.00] |

### Derm7pt checklist

1,267 questions from 181 cases. Reference counts are absent 929, present 338.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] | 0 |
| MedGemma Occlusion | 43.82 [37.80, 49.44] | 88.81 [85.98, 91.38] | 29 |
| MedGemma CausalDDx-GRPO-only | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] | 0 |
| MedGemma CausalDDx v1 | 51.95 [46.38, 56.92] | 89.45 [86.62, 92.02] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 45.95 [40.00, 51.39] | 92.36 [90.05, 94.38] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 49.29 [43.71, 54.48] | 90.64 [88.13, 92.89] | 0 |
| Qwen Outcome-GRPO | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] | 0 |
| Qwen Occlusion | 66.49 [62.62, 70.26] | 81.70 [78.64, 84.66] | 0 |
| Qwen CausalDDx-GRPO-only | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] | 0 |
| Qwen CausalDDx v1 | 61.29 [56.16, 65.99] | 91.07 [88.96, 92.99] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 59.56 [54.31, 64.51] | 91.71 [89.66, 93.65] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 57.71 [51.89, 63.05] | 93.65 [91.76, 95.41] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -6.00 [-9.13, -3.05] | +2.91 [+1.67, +4.26] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | -2.66 [-6.21, +0.80] | +1.18 [-0.11, +2.60] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +3.34 [+0.38, +6.56] | -1.72 [-3.02, -0.42] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | -1.72 [-4.07, +0.66] | +0.65 [-0.43, +1.83] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | -3.58 [-6.25, -0.96] | +2.58 [+1.52, +3.80] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | -1.85 [-4.29, +0.39] | +1.94 [+1.07, +2.89] |

### SkinCon, seen findings only

301 questions from 301 cases. Reference counts are absent 163, present 138.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] | 0 |
| MedGemma Occlusion | 86.23 [81.92, 90.21] | 88.34 [83.44, 93.25] | 1 |
| MedGemma CausalDDx-GRPO-only | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] | 0 |
| MedGemma CausalDDx v1 | 87.05 [82.91, 90.91] | 88.34 [83.44, 93.25] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 86.64 [82.40, 90.53] | 88.34 [83.44, 93.25] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 87.68 [83.58, 91.49] | 89.57 [84.66, 93.87] | 0 |
| Qwen Outcome-GRPO | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] | 0 |
| Qwen Occlusion | 88.50 [84.81, 91.99] | 86.50 [80.98, 91.41] | 0 |
| Qwen CausalDDx-GRPO-only | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] | 0 |
| Qwen CausalDDx v1 | 89.61 [85.92, 93.09] | 90.18 [85.28, 94.48] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 88.89 [85.03, 92.42] | 89.57 [84.66, 93.87] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 89.21 [85.41, 92.75] | 90.18 [85.28, 94.48] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -0.41 [-1.69, +0.64] | +0.00 [-1.84, +1.84] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | +0.63 [-0.62, +1.92] | +1.23 [-1.23, +3.68] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +1.04 [+0.00, +2.35] | +1.23 [+0.00, +3.07] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | -0.72 [-1.87, +0.00] | -0.61 [-1.84, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | -0.40 [-1.24, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | +0.32 [+0.00, +0.99] | +0.61 [+0.00, +1.84] |

### IU-Xray

91 questions from 91 cases. Reference counts are absent 78, present 13.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma Occlusion | 78.26 [55.56, 96.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma CausalDDx-GRPO-only | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma CausalDDx v1 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen Outcome-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen Occlusion | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx-GRPO-only | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx v1 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -3.67 [-10.29, +0.00] | -1.28 [-3.85, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Derm7pt diagnosis, distinct views

176 questions from 176 cases. Reference counts are basal cell carcinoma 7, melanoma 54, nevus 88, other 19, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 62.69 [56.12, 70.02] | 53.70 [40.74, 66.67] | 0 |
| MedGemma Occlusion | 59.11 [53.73, 64.37] | 61.11 [48.15, 74.07] | 2 |
| MedGemma CausalDDx-GRPO-only | 64.53 [55.83, 72.89] | 64.81 [51.85, 77.78] | 0 |
| MedGemma CausalDDx v1 | 60.70 [55.41, 65.66] | 55.56 [42.59, 68.52] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 58.25 [51.59, 65.62] | 51.85 [38.89, 64.81] | 1 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 60.05 [53.38, 67.44] | 55.56 [42.59, 68.52] | 2 |
| Qwen Outcome-GRPO | 62.87 [52.79, 72.62] | 59.26 [46.30, 72.22] | 0 |
| Qwen Occlusion | 60.88 [51.34, 70.11] | 62.96 [50.00, 75.93] | 0 |
| Qwen CausalDDx-GRPO-only | 58.67 [49.71, 67.30] | 62.96 [50.00, 75.93] | 0 |
| Qwen CausalDDx v1 | 57.10 [48.13, 65.85] | 59.26 [46.30, 72.22] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 64.23 [54.01, 73.98] | 57.41 [44.44, 70.37] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 61.51 [51.82, 70.88] | 57.41 [44.44, 70.37] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -2.45 [-9.14, +5.05] | -3.70 [-14.81, +7.41] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | -0.66 [-7.03, +6.53] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +1.79 [-3.39, +6.97] | +3.70 [-5.56, +12.96] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | +7.13 [+0.61, +14.40] | -1.85 [-11.11, +7.41] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | +4.40 [-0.83, +10.80] | -1.85 [-11.11, +7.41] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | -2.73 [-7.95, +0.23] | +0.00 [+0.00, +0.00] |

### Derm7pt checklist, distinct views

1,232 questions from 176 cases. Reference counts are absent 901, present 331.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] | 0 |
| MedGemma Occlusion | 44.73 [38.65, 50.26] | 89.35 [86.59, 91.92] | 26 |
| MedGemma CausalDDx-GRPO-only | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] | 0 |
| MedGemma CausalDDx v1 | 52.71 [47.13, 57.69] | 89.90 [87.07, 92.50] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 46.54 [40.40, 52.09] | 92.45 [90.15, 94.59] | 0 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 50.09 [44.53, 55.17] | 90.90 [88.43, 93.18] | 0 |
| Qwen Outcome-GRPO | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] | 0 |
| Qwen Occlusion | 66.94 [63.03, 70.69] | 82.02 [78.88, 84.95] | 0 |
| Qwen CausalDDx-GRPO-only | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] | 0 |
| Qwen CausalDDx v1 | 61.85 [56.62, 66.48] | 91.12 [88.98, 93.13] | 0 |
| Qwen CausalDDx in-domain direct 0.045 | 59.97 [54.61, 64.87] | 91.90 [89.78, 93.82] | 0 |
| Qwen CausalDDx in-domain hybrid 0.045 | 57.88 [52.01, 63.23] | 93.67 [91.67, 95.42] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx v1 | -6.17 [-9.38, -3.22] | +2.55 [+1.39, +3.82] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx v1 | -2.61 [-6.16, +0.74] | +1.00 [-0.22, +2.38] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx in-domain hybrid 0.020 | +3.55 [+0.57, +6.86] | -1.55 [-2.80, -0.22] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx v1 | -1.88 [-4.21, +0.43] | +0.78 [-0.23, +1.88] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx v1 | -3.97 [-6.59, -1.44] | +2.55 [+1.48, +3.72] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx in-domain direct 0.045 | -2.09 [-4.54, +0.20] | +1.78 [+0.89, +2.72] |

Estimates d3b08b71d813237feed92c95622b6ad463c3ca6197dd2087da24544cb06478bb. Independent verification d68257a59a6f2614e3a3c1fdb1250072495acc7b6df944428785daba1a73c158. Maximum absolute discrepancy 1.11e-16. The intervals condition on one training seed and the screened development sample.

## Verify paired development differences across fixed policies · 2026-12-24T22:08:32Z

The 10 fixed step-600 policies share the same 573 screened development cases. We verified 160 point estimates and 224 paired differences in two implementations. The analysis uses development responses only. It does not rank policies, change parameters or add clinical leaderboard rows.

CausalDDx-GRPO-only includes outcome and finding-mediated process RL without counterfactual visual binding. Values are percentages. Differences are left minus right in percentage points with marginal 95% percentile intervals. Each of 10,000 draws uses the same case indices across policies. A lesion and its seven criteria travel together. Invalid answers remain in the original denominator. The exposure is the entire training configuration. Curriculum, strength and sometimes process weight change together, so a difference cannot be attributed to a single component.

For diagnosis, gains count cases correct only on the left and losses count cases correct only on the right. The second pair of counts restricts the denominator to melanoma. These counts distinguish offsetting errors from identical decisions. Small class counts and the use of this fold for earlier development work limit generalization. The distinct-view panels check sensitivity to repeated files. SkinCon contains seen findings only.

### Derm7pt diagnosis

181 cases and 181 questions. Reference counts are basal cell carcinoma 7, melanoma 56, nevus 88, other 22, seborrheic keratosis 8.

| Backbone | Policy | Acc | BAcc | Macro-F1 | Mal. Sens. | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 67.96 [61.88, 74.03] | 60.58 [54.12, 67.92] | 54.85 [47.45, 63.29] | 51.79 [39.29, 64.29] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 67.40 [61.33, 73.48] | 57.24 [52.08, 62.27] | 51.73 [45.96, 57.76] | 58.93 [46.43, 71.43] | 2 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 70.72 [64.64, 76.80] | 61.92 [53.08, 70.36] | 58.20 [49.83, 67.37] | 62.50 [50.00, 75.00] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 63.54 [57.46, 70.17] | 56.59 [50.16, 63.96] | 51.63 [44.25, 59.88] | 50.00 [37.50, 62.50] | 1 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 65.19 [58.56, 71.27] | 58.21 [51.72, 65.71] | 51.33 [43.08, 60.63] | 53.57 [41.07, 66.07] | 2 |
| Qwen3.5-9B | Outcome-GRPO | 70.72 [64.64, 76.80] | 61.30 [51.40, 71.33] | 57.64 [47.33, 67.20] | 57.14 [44.64, 69.64] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 70.72 [64.64, 76.80] | 59.29 [49.80, 68.86] | 55.58 [45.94, 65.40] | 60.71 [48.21, 73.21] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 66.85 [60.22, 72.93] | 56.79 [47.89, 65.29] | 51.85 [42.71, 61.38] | 60.71 [48.21, 73.21] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 72.38 [66.85, 77.90] | 62.53 [52.69, 72.47] | 60.21 [49.32, 69.99] | 55.36 [42.86, 67.86] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 71.82 [65.75, 77.35] | 60.71 [51.04, 70.39] | 58.77 [48.14, 68.82] | 55.36 [42.86, 67.86] | 0 |

| Backbone | Left | Right | Acc | BAcc | Macro-F1 | Mal. Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | -4.42 [-8.84, -0.55] | -3.99 [-8.47, +0.16] | -3.21 [-8.07, +1.78] | -1.79 [-10.71, +5.36] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | -3.87 [-8.29, +0.55] | -0.65 [-6.01, +5.84] | -0.09 [-6.02, +6.91] | -8.93 [-17.86, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -7.18 [-12.15, -2.76] | -5.32 [-11.49, +2.08] | -6.57 [-11.88, -0.87] | -12.50 [-21.43, -5.31] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | -2.76 [-7.18, +1.66] | -2.37 [-6.49, +1.62] | -3.52 [-8.29, +0.94] | +1.79 [-5.36, +8.93] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | -2.21 [-7.18, +2.76] | +0.97 [-4.84, +7.86] | -0.40 [-8.36, +8.06] | -5.36 [-16.07, +5.36] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -5.52 [-9.94, -1.10] | -3.70 [-9.64, +3.80] | -6.87 [-12.37, -1.02] | -8.93 [-17.86, -1.79] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +1.66 [-3.31, +6.63] | +1.62 [-2.70, +6.30] | -0.31 [-5.86, +5.17] | +3.57 [-5.36, +12.50] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | +1.66 [-1.10, +4.42] | +1.23 [-0.62, +3.60] | +2.57 [-0.15, +5.50] | -1.79 [-5.36, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | +1.66 [-1.66, +4.97] | +3.25 [-0.97, +9.19] | +4.62 [-0.99, +11.08] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | +5.52 [+1.10, +9.94] | +5.75 [-0.19, +12.82] | +8.36 [+0.97, +16.21] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | +1.10 [-1.66, +3.87] | -0.58 [-6.59, +3.96] | +1.12 [-5.89, +6.49] | -1.79 [-5.36, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | +1.10 [-2.21, +4.42] | +1.43 [-1.20, +4.51] | +3.18 [-1.22, +7.60] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +4.97 [+1.10, +9.39] | +3.93 [-0.81, +10.19] | +6.92 [+0.71, +14.70] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | -0.55 [-2.76, +1.66] | -1.82 [-7.50, +2.05] | -1.44 [-8.21, +3.54] | +0.00 [+0.00, +0.00] |

| Backbone | Left | Right | All gains | All losses | Melanoma gains | Melanoma losses |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | 4 | 12 | 2 | 3 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | 5 | 12 | 1 | 6 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | 4 | 17 | 0 | 7 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | 6 | 11 | 3 | 2 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | 9 | 13 | 3 | 6 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | 4 | 14 | 0 | 5 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | 12 | 9 | 4 | 2 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | 5 | 2 | 0 | 1 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | 7 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | 14 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | 5 | 3 | 0 | 1 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | 6 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | 13 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | 2 | 3 | 0 | 0 |

### Derm7pt checklist

181 cases and 1,267 questions. Reference counts are absent 929, present 338.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 43.82 [37.80, 49.44] | 88.81 [85.98, 91.38] | 29 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 45.95 [40.00, 51.39] | 92.36 [90.05, 94.38] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 49.29 [43.71, 54.48] | 90.64 [88.13, 92.89] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 66.49 [62.62, 70.26] | 81.70 [78.64, 84.66] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 59.56 [54.31, 64.51] | 91.71 [89.66, 93.65] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 57.71 [51.89, 63.05] | 93.65 [91.76, 95.41] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | -6.61 [-10.85, -2.75] | +3.98 [+2.31, +5.73] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | +2.13 [-1.44, +5.36] | +3.55 [+2.05, +5.17] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -4.82 [-8.95, -0.91] | +2.80 [+1.30, +4.29] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | -3.27 [-7.37, +0.69] | +2.26 [+0.83, +3.74] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | +5.47 [+1.48, +9.27] | +1.83 [+0.33, +3.51] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -1.48 [-5.55, +2.55] | +1.08 [-0.33, +2.60] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +3.34 [+0.38, +6.56] | -1.72 [-3.02, -0.42] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | -4.59 [-8.26, -1.30] | +3.66 [+2.26, +5.22] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | -6.93 [-11.21, -2.84] | +10.01 [+7.84, +12.31] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | +0.92 [-1.56, +3.47] | -1.08 [-1.91, -0.32] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | -6.44 [-10.52, -2.69] | +5.60 [+4.04, +7.30] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | -8.79 [-13.58, -4.18] | +11.95 [+9.65, +14.36] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | -0.93 [-3.88, +1.86] | +0.86 [+0.00, +1.72] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | -1.85 [-4.29, +0.39] | +1.94 [+1.07, +2.89] |

### SkinCon seen findings

301 cases and 301 questions. Reference counts are absent 163, present 138.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 86.23 [81.92, 90.21] | 88.34 [83.44, 93.25] | 1 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 86.64 [82.40, 90.53] | 88.34 [83.44, 93.25] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 87.68 [83.58, 91.49] | 89.57 [84.66, 93.87] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 88.50 [84.81, 91.99] | 86.50 [80.98, 91.41] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 88.89 [85.03, 92.42] | 89.57 [84.66, 93.87] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 89.21 [85.41, 92.75] | 90.18 [85.28, 94.48] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | -0.72 [-2.38, +0.80] | -0.61 [-1.84, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | +0.41 [-0.96, +1.93] | +0.00 [-2.45, +2.45] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -1.36 [-2.84, -0.31] | -1.84 [-4.29, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | +0.32 [-0.91, +1.65] | +0.61 [+0.00, +1.84] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | +1.45 [-0.32, +3.39] | +1.23 [-1.84, +4.29] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -0.32 [-1.38, +0.65] | -0.61 [-2.47, +1.23] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +1.04 [+0.00, +2.35] | +1.23 [+0.00, +3.07] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | +0.32 [-1.58, +2.21] | +0.61 [-1.23, +2.45] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | +0.39 [-1.81, +2.54] | +3.07 [+0.61, +6.13] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | -0.16 [-2.48, +2.20] | -1.84 [-4.91, +0.61] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | +0.64 [-1.34, +2.68] | +1.23 [-1.23, +3.68] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | +0.71 [-1.53, +2.95] | +3.68 [+1.23, +6.75] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +0.16 [-2.13, +2.45] | -1.23 [-3.68, +1.23] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | +0.32 [+0.00, +0.99] | +0.61 [+0.00, +1.84] |

### IU-Xray

91 cases and 91 questions. Reference counts are absent 78, present 13.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 78.26 [55.56, 96.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | +9.74 [-4.19, +28.04] | +0.00 [-3.85, +3.85] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | +13.41 [+0.00, +30.77] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Derm7pt diagnosis with distinct views

176 cases and 176 questions. Reference counts are basal cell carcinoma 7, melanoma 54, nevus 88, other 19, seborrheic keratosis 8.

| Backbone | Policy | Acc | BAcc | Macro-F1 | Mal. Sens. | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 69.89 [63.64, 76.14] | 62.69 [56.12, 70.02] | 57.33 [50.06, 65.58] | 53.70 [40.74, 66.67] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 69.32 [63.07, 75.57] | 59.11 [53.73, 64.37] | 54.00 [48.24, 59.91] | 61.11 [48.15, 74.07] | 2 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 72.73 [66.48, 78.98] | 64.53 [55.83, 72.89] | 60.26 [52.16, 69.15] | 64.81 [51.85, 77.78] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 65.34 [59.09, 71.59] | 58.25 [51.59, 65.62] | 53.83 [46.47, 61.82] | 51.85 [38.89, 64.81] | 1 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 67.05 [60.23, 73.30] | 60.05 [53.38, 67.44] | 53.91 [45.49, 63.12] | 55.56 [42.59, 68.52] | 2 |
| Qwen3.5-9B | Outcome-GRPO | 72.73 [67.05, 78.41] | 62.87 [52.79, 72.62] | 60.93 [50.25, 70.64] | 59.26 [46.30, 72.22] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 72.73 [67.05, 78.41] | 60.88 [51.34, 70.11] | 58.85 [49.17, 68.52] | 62.96 [50.00, 75.93] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 68.75 [62.50, 75.00] | 58.67 [49.71, 67.30] | 55.06 [45.68, 64.79] | 62.96 [50.00, 75.93] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 74.43 [68.75, 80.11] | 64.23 [54.01, 73.98] | 63.88 [52.57, 73.53] | 57.41 [44.44, 70.37] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 73.30 [67.61, 78.98] | 61.51 [51.82, 70.88] | 61.28 [50.09, 71.41] | 57.41 [44.44, 70.37] | 0 |

| Backbone | Left | Right | Acc | BAcc | Macro-F1 | Mal. Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | -4.55 [-9.09, +0.00] | -4.44 [-9.33, +0.29] | -3.50 [-8.61, +1.85] | -1.85 [-11.11, +5.56] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | -3.98 [-8.52, +0.57] | -0.86 [-6.43, +5.82] | -0.17 [-6.43, +6.88] | -9.26 [-18.52, +0.00] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -7.39 [-11.93, -2.84] | -6.28 [-12.81, +1.40] | -6.43 [-11.92, -0.56] | -12.96 [-22.22, -5.56] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | -2.84 [-7.39, +1.70] | -2.64 [-7.17, +1.85] | -3.41 [-8.42, +1.28] | +1.85 [-5.56, +9.26] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | -2.27 [-7.39, +2.84] | +0.93 [-5.09, +8.01] | -0.08 [-8.15, +8.67] | -5.56 [-16.67, +5.56] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -5.68 [-10.23, -1.14] | -4.49 [-10.70, +2.81] | -6.34 [-11.94, -0.53] | -9.26 [-18.52, -1.85] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +1.70 [-3.41, +6.82] | +1.79 [-3.39, +6.97] | +0.09 [-6.00, +5.81] | +3.70 [-5.56, +12.96] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | +1.70 [-1.14, +4.55] | +1.36 [-0.60, +4.07] | +2.96 [-0.07, +6.34] | -1.85 [-5.56, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | +1.70 [-1.70, +5.11] | +3.35 [-0.94, +9.26] | +5.04 [-0.71, +11.59] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | +5.68 [+1.70, +10.23] | +5.56 [-0.38, +12.69] | +8.82 [+1.36, +16.97] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | +0.57 [-2.27, +3.41] | -1.36 [-7.19, +3.01] | +0.35 [-6.61, +5.26] | -1.85 [-5.56, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | +0.57 [-2.84, +3.98] | +0.62 [-1.68, +3.47] | +2.43 [-1.58, +6.27] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | +4.55 [+0.57, +9.09] | +2.84 [-1.71, +8.80] | +6.22 [+0.31, +13.59] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | -1.14 [-3.41, +1.14] | -2.73 [-7.95, +0.23] | -2.61 [-8.96, +1.12] | +0.00 [+0.00, +0.00] |

| Backbone | Left | Right | All gains | All losses | Melanoma gains | Melanoma losses |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | 4 | 12 | 2 | 3 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | 5 | 12 | 1 | 6 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | 4 | 17 | 0 | 7 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | 6 | 11 | 3 | 2 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | 9 | 13 | 3 | 6 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | 4 | 14 | 0 | 5 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | 12 | 9 | 4 | 2 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | 5 | 2 | 0 | 1 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | 7 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | 14 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | 4 | 3 | 0 | 1 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | 5 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | 12 | 4 | 0 | 3 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | 1 | 3 | 0 | 0 |

### Derm7pt checklist with distinct views

176 cases and 1,232 questions. Reference counts are absent 901, present 331.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] | 0 |
| MedGemma-4B | Occlusion-VPMI-GRPO | 44.73 [38.65, 50.26] | 89.35 [86.59, 91.92] | 26 |
| MedGemma-4B | CausalDDx-GRPO-only (ontology) | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.020 | 46.54 [40.40, 52.09] | 92.45 [90.15, 94.59] | 0 |
| MedGemma-4B | CausalDDx Hybrid 0.040 | 50.09 [44.53, 55.17] | 90.90 [88.43, 93.18] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] | 0 |
| Qwen3.5-9B | Occlusion-VPMI-GRPO | 66.94 [63.03, 70.69] | 82.02 [78.88, 84.95] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only (ontology) | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] | 0 |
| Qwen3.5-9B | CausalDDx Direct 0.045 | 59.97 [54.61, 64.87] | 91.90 [89.78, 93.82] | 0 |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | 57.88 [52.01, 63.23] | 93.67 [91.67, 95.42] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Outcome-GRPO | -6.77 [-11.13, -2.66] | +3.66 [+2.02, +5.38] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | Occlusion-VPMI-GRPO | +1.81 [-1.71, +5.03] | +3.11 [+1.68, +4.66] |
| MedGemma-4B | CausalDDx Hybrid 0.020 | CausalDDx-GRPO-only (ontology) | -5.13 [-9.43, -1.22] | +2.55 [+1.09, +4.05] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Outcome-GRPO | -3.22 [-7.33, +0.83] | +2.11 [+0.66, +3.64] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | Occlusion-VPMI-GRPO | +5.36 [+1.47, +9.06] | +1.55 [+0.11, +3.15] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx-GRPO-only (ontology) | -1.58 [-5.70, +2.44] | +1.00 [-0.55, +2.57] |
| MedGemma-4B | CausalDDx Hybrid 0.040 | CausalDDx Hybrid 0.020 | +3.55 [+0.57, +6.86] | -1.55 [-2.80, -0.22] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Outcome-GRPO | -4.74 [-8.43, -1.42] | +3.66 [+2.21, +5.25] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | Occlusion-VPMI-GRPO | -6.97 [-11.37, -2.88] | +9.88 [+7.73, +12.17] |
| Qwen3.5-9B | CausalDDx Direct 0.045 | CausalDDx-GRPO-only (ontology) | +0.79 [-1.69, +3.30] | -1.00 [-1.85, -0.22] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Outcome-GRPO | -6.83 [-10.96, -3.03] | +5.44 [+3.83, +7.19] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | Occlusion-VPMI-GRPO | -9.06 [-13.93, -4.55] | +11.65 [+9.30, +14.08] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx-GRPO-only (ontology) | -1.30 [-4.26, +1.43] | +0.78 [+0.00, +1.64] |
| Qwen3.5-9B | CausalDDx Hybrid 0.045 | CausalDDx Direct 0.045 | -2.09 [-4.54, +0.20] | +1.78 [+0.89, +2.72] |

All 384 estimates and intervals passed. The largest discrepancy on individual bootstrap draws was 4.44e-16. The largest discrepancy in summaries was 6.49e-15. We reproduced 216 existing estimate and interval records across signed archives, including the shared controls. The second implementation used confusion counts and a direct order-statistic calculation. Plan c86652c77b62fde134b93561a331926132d2fada0c4d3d24596a5182b882305c. Result 3b86510260d0daff92a343c8f0bfdc9eca3d33a988e7967f8b87f955be2c7fad. Independent check cb27fbcf74e394c47e45b367b4c67adfb5a98e8727d73fe88ecd130426777403.

## Bind the in-domain adapters and twelve sealed reference policies · 2026-12-24T22:09:34Z

The four new adapters add 21,488 leading questions and 16,204 intact risk records. Twelve prior policies contribute 576 files containing 113,076 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool.

C1 uses 2,765 Derm7pt checklist questions, 607 IU-Xray questions and the fixed 2,000-question SkinCon sample. C2 uses 395 Derm7pt, 656 DDI and 3,000 Fitzpatrick17k questions. DDI V–VI is nested. The diagnosis labels, eligible intervention subsets, and class counts enter only after the combined seal. The historical three-absence definition differs from the manipulation criteria. Every threshold is descriptive. Training and the clinical roster are frozen.

SkinCon ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. Earlier design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f. Earlier seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Current design b791688373e97161607f4ab5522fa434fcae7d0837eeb1672a36e4d6fb9a06b0. Worker programs f1b1ab3d44d791fc0aa00268cd4d6cbb1cff2476ca23df7a8f7f52444d284113. Analysis programs 8951c98d25449e4ddbf09d66111699d731d01d8a9e70ba59cc530c6651639a90. Tested release 459f3393571630aebbd07b0e886caa04105ada86.

| Policy | Checkpoint step | Adapter SHA-256 or base revision | Digest of all six archived prediction receipts |
| --- | ---: | ---: | ---: |
| MedGemma Zero-shot | 0 | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 551cb699c6561051224bd2c362d666c27b264a7700a1f65bc29ae2c5966a48db |
| MedGemma SFT | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 7404bb5785f8b4ce913b04e8d10660448f1169998030c304288977bc4972f5cd |
| MedGemma Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 6fc338dcd96d75409140dd8b3bba5655ff23b2557c24c7e373aecb3f4027b25a |
| MedGemma Occlusion | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 864226b20ce3d64dbc87c593f9c8abdef474aa3dd3af210d3703b4d6eb96b2c0 |
| MedGemma CausalDDx-GRPO-only | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | c851f8ba45402c44342383dc2e1e28b0ccbe864a8be58272ac610bfa8729b083 |
| MedGemma CausalDDx v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | c99bdf3a43b06108327cc94854ddfd32aaed7f2614e6cf57f2fd4a9afdc724ad |
| MedGemma CausalDDx in-domain hybrid 0.020 | 600 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 | 3563d49030002d84d8aa80bbce52d7582ed521c04d8be1b88a5aa88bf1b0ee28 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 600 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 | a0caed079d0c17ceb9e2d9f5d142997c01e486b587f3292bada9393cc1555f16 |
| Qwen Zero-shot | 0 | c202236235762e1c871ad0ccb60c8ee5ba337b9a | f5ece9fb3e03078944f999a5175a6818186d9886328225903785ff9a98aa1f46 |
| Qwen SFT | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 1a40ef1d9fe5715ca3fd74b25acd6662c016cd26f1f66447122af2c10a9aa7a9 |
| Qwen Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 136d1a8f87e6fe28e707ebbde5e6d8144181031fff7c4978d7a71418d92ba3fc |
| Qwen Occlusion | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 085c0b304f3c69c82d52c986c7a011a0b6527d51472c99e1711b206f1aa03fca |
| Qwen CausalDDx-GRPO-only | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 6102b5905459904ea46edc40611d2d37d4a7b21c39c4109aa8c10317a544bdd0 |
| Qwen CausalDDx v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 9abe58fcf3bad5730674271ef9baceb0c38567b377e5d44a282c20207101578b |
| Qwen CausalDDx in-domain direct 0.045 | 600 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 | ca6879e390245363a9d219006dd88c953fb2d8791a1dbccbb58c5fbae8a07c15 |
| Qwen CausalDDx in-domain hybrid 0.045 | 600 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 | 004c601ab44681cb66be3b0b3a4579cad0ccc65a28bff65ad9d8404187d0f64b |

## Seal both signature suites before reference joins · 2026-12-24T22:35:52Z

All 768 logical files and their metadata passed independent source and prompt reconstruction. The 192 new files and 576 sealed references contain 85,952 first responses and 64,816 risk records. The worker measured 3,502 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller.

The 48 single-case no-cache teacher-forced checks have maximum absolute log probability discrepancy 2 and maximum option probability discrepancy 0.0309671. Both paths evaluate the same strings. Differences are retained as numerical diagnostics. No response or score was replaced. The joint seal is be0f37b94056ef4960e9a62ce87fc62dcf70fd19a1ed8bc161f37414a4f1d586. Only now may the statistical program read references.

## Bind the numerical comparison to the sealed C2 requests · 2026-12-24T22:36:34Z

The signed C2 seal be0f37b94056ef4960e9a62ce87fc62dcf70fd19a1ed8bc161f37414a4f1d586 fixes the original contexts and intervention tensors. The secondary design binds all eight MedGemma policies, three source datasets and eight logical shards to independent BF16 and FP32 replay. The two precision modes must agree on 4,051 projected image digests, with 32,408 intact scores in each mode.

Of 384 files, 288 are original references with unchanged metadata. Each mode adds 8,102 new requests from two in-domain MedGemma policies. Plan SHA-256 0916f283a82b2d97a455f55ef9bd298638bf67f740c02605d04ea668980e812e. Replay and verification receipts follow.

| Guard | SHA-256 |
| --- | --- |
| design | 59ab84b01baea7963e1ec2daeea6b62ac81bacbe32cb87e8fefe1c2183f0e340 |
| design_verify | 4d8e759ce7329213c0e5548be482bd258d21b82996d5226ed616cfd1de46d6a4 |

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-24T22:38:11Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 5,163 point estimates with 5,163 available intervals. Maximum absolute difference was 5.218e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. See the signature tables at the top of the report.

All 204 control and panel combinations reproduced the earlier estimates and intervals exactly. The fixed control contrasts also matched. The archived result digest is 9ccb59cc19547eeafcc163e355244cb72f72f4f35a258e52f0a25b0d9d29b219. The joint control digest is 7089b7194e36b8363e0c2f58f58ecafe46e12a0497c9b4548060eecee2232f76.

Both numerical programs read the same sealed observations, eligibility contract and reference join. One uses frequency counts and weighted score groups. The second reconstructs draw weights, integrates the empirical ROC and sums precision-weighted recall increments. We checked original-sample ranking metrics against scikit-learn. This verifies arithmetic conditional on the recorded model outputs.

Signature results digest 778ce0af20466c5d6bb508e1925f7c99b669f88ee4d8be3384d9a39dfc347cd7. Independent verification digest 19b13d30b25909ed57001938f35e66b440e03aab71b289959520c3efe7a5307b. Reference file digests follow.

| Reference | SHA-256 |
| --- | --- |
| DDI | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Derm7pt | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| Fitzpatrick17k | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |
| IU-Xray | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| SkinCon | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| SkinCon_groups | f3f14ccd8bcb79b91323ebf93c06fcd798e678e86ae4a8d3de97b215027c857e |

| Guard | SHA-256 |
| --- | --- |
| sign_design | f497aff32e2abd9df2daa0c201f900860d6a1c78d6c8e1c11ec6f1ef87943afe |
| sign_design_verify | 20515e7d79cd9f77c3355d0e6070a9d9db33740cfa77f0a70496f220f2494d95 |
| sign_estimates | dd3a1d90375a854c5a1d604d03dd4eb54ef045a020e166016e490e6ae34e60ae |
| sign_independent | 1a7f9731b50134f899a7861540d00d30e5e22d4b8d7d624265c7687dfe1f6da1 |
| sign_inference | ff82b471c10dae1fbe968b80e26ecdf888908d36f6a21985f908bd5710748ac5 |
| sign_replay | 3bffcf60aa462910ef60a544e7d78539b3bff4a3d63d640871a8fa5015f65ed7 |
| sign_sample_verify | 3b841ea9aab19a2d56adf855ac5379a6039b6225868632d8ae737f81427db739 |
| sign_seal | e9321c85b6fbdcdf5e4457230a62e0bb16c7b29e3396c2434332e88d835893b8 |
| sign_seal_verify | 70e954d1f9a5a32fd893cdf822e112f553bb306d6fccc3122af5a624dceece6e |

### C1 · Subgroups and parsing diagnostics

#### SkinCon seen · 1,632 observations in 603 clusters

The panel contains 1,175 absent and 457 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 59.23 [56.15, 62.27] | 54.04 [50.90, 57.22] | 45.96 [42.78, 49.10] | 50.08 [46.93, 53.21] | 72.87 [68.80, 76.91] | +5.19 [+2.29, +8.05] |
| MedGemma SFT | 91.83 [90.34, 93.25] | 92.51 [91.04, 93.93] | 7.49 [6.07, 8.96] | 84.04 [81.47, 86.49] | 86.43 [83.11, 89.60] | -0.68 [-1.70, +0.33] |
| MedGemma Outcome-GRPO | 92.85 [91.36, 94.28] | 93.11 [91.67, 94.47] | 6.89 [5.53, 8.33] | 85.17 [82.58, 87.61] | 87.31 [84.06, 90.34] | -0.26 [-1.27, +0.70] |
| MedGemma Occlusion | 92.43 [90.92, 93.89] | 92.34 [90.83, 93.81] | 7.66 [6.19, 9.17] | 80.57 [77.64, 83.33] | 80.74 [76.92, 84.41] | +0.09 [-1.15, +1.24] |
| MedGemma CausalDDx-GRPO-only | 93.28 [91.85, 94.64] | 91.83 [90.29, 93.33] | 8.17 [6.67, 9.71] | 82.22 [79.48, 84.86] | 84.46 [81.09, 87.79] | +1.45 [+0.26, +2.66] |
| MedGemma CausalDDx v1 | 92.77 [91.34, 94.13] | 92.09 [90.58, 93.53] | 7.91 [6.47, 9.42] | 84.21 [81.65, 86.65] | 87.53 [84.36, 90.58] | +0.68 [-0.26, +1.60] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 93.62 [92.20, 94.97] | 93.19 [91.76, 94.54] | 6.81 [5.46, 8.24] | 84.64 [81.96, 87.10] | 86.21 [82.79, 89.47] | +0.43 [-0.58, +1.40] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 93.53 [92.14, 94.86] | 92.00 [90.49, 93.48] | 8.00 [6.52, 9.51] | 82.64 [79.95, 85.20] | 84.90 [81.44, 88.25] | +1.53 [+0.44, +2.68] |
| Qwen Zero-shot | 56.00 [53.02, 59.01] | 76.94 [74.50, 79.46] | 23.06 [20.54, 25.50] | 64.94 [61.69, 68.15] | 76.59 [72.67, 80.48] | -20.94 [-23.61, -18.39] |
| Qwen SFT | 93.53 [92.15, 94.87] | 92.85 [91.34, 94.30] | 7.15 [5.70, 8.66] | 83.03 [80.40, 85.62] | 84.03 [80.64, 87.33] | +0.68 [-0.09, +1.48] |
| Qwen Outcome-GRPO | 93.36 [91.93, 94.75] | 93.45 [91.98, 94.82] | 6.55 [5.18, 8.02] | 84.67 [82.13, 87.12] | 85.78 [82.51, 89.01] | -0.09 [-0.85, +0.68] |
| Qwen Occlusion | 91.23 [89.65, 92.82] | 90.47 [88.83, 92.11] | 9.53 [7.89, 11.17] | 83.04 [80.50, 85.53] | 88.40 [85.40, 91.40] | +0.77 [-0.17, +1.72] |
| Qwen CausalDDx-GRPO-only | 94.30 [93.00, 95.55] | 94.21 [92.83, 95.53] | 5.79 [4.47, 7.17] | 84.11 [81.54, 86.60] | 83.37 [79.91, 86.80] | +0.09 [-0.69, +0.85] |
| Qwen CausalDDx v1 | 93.11 [91.69, 94.50] | 93.28 [91.81, 94.67] | 6.72 [5.33, 8.19] | 83.48 [80.95, 85.98] | 84.03 [80.60, 87.39] | -0.17 [-1.02, +0.67] |
| Qwen CausalDDx in-domain direct 0.045 | 92.85 [91.40, 94.27] | 93.02 [91.52, 94.43] | 6.98 [5.57, 8.48] | 84.21 [81.67, 86.66] | 85.78 [82.52, 88.99] | -0.17 [-1.13, +0.78] |
| Qwen CausalDDx in-domain hybrid 0.045 | 93.28 [91.89, 94.63] | 93.45 [91.98, 94.83] | 6.55 [5.17, 8.02] | 83.79 [81.19, 86.32] | 84.25 [80.76, 87.61] | -0.17 [-1.00, +0.67] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -1.02 [-1.71, -0.41] | +1.02 [+0.41, +1.71] | -0.95 [-1.95, +0.05] | +0.94 [+0.17, +1.70] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.26 [-1.22, +0.69] | +0.26 [-0.69, +1.22] | +3.64 [+2.00, +5.40] | +0.60 [-0.52, +1.76] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +0.26 [-0.82, +1.37] | -0.26 [-1.37, +0.82] | +2.00 [+0.60, +3.50] | -0.77 [-2.01, +0.41] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +0.09 [-0.44, +0.66] | -0.09 [-0.66, +0.44] | -0.53 [-1.50, +0.37] | +0.68 [-0.09, +1.45] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +0.85 [-0.08, +1.77] | -0.85 [-1.77, +0.08] | +4.07 [+2.47, +5.74] | +0.34 [-0.80, +1.47] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +1.36 [+0.57, +2.22] | -1.36 [-2.22, -0.57] | +2.43 [+1.20, +3.72] | -1.02 [-2.07, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -1.11 [-1.89, -0.35] | +1.11 [+0.35, +1.89] | -2.52 [-3.73, -1.42] | +1.79 [+0.87, +2.76] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -0.34 [-1.41, +0.69] | +0.34 [-0.69, +1.41] | +2.07 [+0.44, +3.73] | +1.45 [+0.18, +2.71] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.17 [-0.68, +1.04] | -0.17 [-1.04, +0.68] | +0.43 [-0.73, +1.59] | +0.09 [-0.92, +1.04] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.17 [-0.76, +0.42] | +0.17 [-0.42, +0.76] | -1.19 [-2.37, -0.05] | -0.09 [-0.82, +0.66] |
| Qwen CausalDDx v1 | Qwen Occlusion | +2.81 [+1.91, +3.76] | -2.81 [-3.76, -1.91] | +0.44 [-1.06, +1.91] | -0.94 [-1.96, +0.08] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.94 [-1.57, -0.35] | +0.94 [+0.35, +1.57] | -0.63 [-1.83, +0.52] | -0.26 [-1.05, +0.58] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.43 [-0.97, +0.09] | +0.43 [-0.09, +0.97] | -0.45 [-1.40, +0.47] | -0.09 [-0.77, +0.60] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +2.55 [+1.71, +3.45] | -2.55 [-3.45, -1.71] | +1.17 [-0.10, +2.45] | -0.94 [-1.97, +0.08] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.19 [-1.84, -0.61] | +1.19 [+0.61, +1.84] | +0.10 [-1.10, +1.33] | -0.26 [-1.10, +0.58] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.00 [-0.51, +0.52] | +0.00 [-0.52, +0.51] | -0.88 [-1.91, +0.09] | -0.09 [-0.73, +0.58] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +2.98 [+2.06, +3.95] | -2.98 [-3.95, -2.06] | +0.74 [-0.69, +2.17] | -0.94 [-1.94, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -0.77 [-1.38, -0.18] | +0.77 [+0.18, +1.38] | -0.32 [-1.48, +0.83] | -0.26 [-0.99, +0.45] |

#### SkinCon unseen · 368 observations in 281 clusters

The panel contains 325 absent and 43 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 50.46 [44.97, 56.06] | 42.77 [37.24, 48.45] | 57.23 [51.55, 62.76] | 27.17 [20.00, 34.03] | 83.72 [71.74, 94.00] | +7.69 [+2.93, +12.61] |
| MedGemma SFT | 96.00 [93.60, 98.11] | 79.08 [74.40, 83.49] | 20.92 [16.51, 25.60] | 29.23 [18.02, 40.00] | 44.19 [27.91, 60.00] | +16.92 [+12.73, +21.33] |
| MedGemma Outcome-GRPO | 96.92 [94.96, 98.71] | 90.77 [87.34, 93.92] | 9.23 [6.08, 12.66] | 39.56 [25.00, 52.17] | 41.86 [25.58, 58.06] | +6.15 [+3.57, +9.00] |
| MedGemma Occlusion | 97.54 [95.68, 99.07] | 93.85 [91.11, 96.27] | 6.15 [3.73, 8.89] | 32.00 [17.14, 45.00] | 27.91 [14.00, 42.50] | +3.69 [+1.50, +6.14] |
| MedGemma CausalDDx-GRPO-only | 80.00 [75.39, 84.35] | 70.77 [65.45, 75.83] | 29.23 [24.17, 34.55] | 35.71 [25.81, 44.74] | 69.77 [54.05, 84.31] | +9.23 [+4.94, +13.58] |
| MedGemma CausalDDx v1 | 94.15 [91.38, 96.64] | 88.62 [85.14, 91.89] | 11.38 [8.11, 14.86] | 36.73 [22.78, 49.02] | 41.86 [25.58, 57.78] | +5.54 [+2.67, +8.52] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 88.92 [85.29, 92.36] | 80.31 [75.84, 84.66] | 19.69 [15.34, 24.16] | 32.81 [20.97, 43.70] | 48.84 [32.43, 64.71] | +8.62 [+4.56, +12.69] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 82.77 [78.41, 86.84] | 71.69 [66.46, 76.69] | 28.31 [23.31, 33.54] | 32.30 [22.22, 41.56] | 60.47 [44.19, 76.19] | +11.08 [+6.56, +15.84] |
| Qwen Zero-shot | 62.15 [56.51, 67.59] | 86.46 [82.57, 90.03] | 13.54 [9.97, 17.43] | 48.70 [36.17, 59.81] | 65.12 [48.89, 80.39] | -24.31 [-29.09, -19.68] |
| Qwen SFT | 98.77 [97.48, 99.70] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 28.57 [12.77, 43.48] | 18.60 [7.69, 30.95] | +0.31 [-0.95, +1.61] |
| Qwen Outcome-GRPO | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 28.07 [12.24, 43.08] | 18.60 [7.50, 31.25] | -0.62 [-1.88, +0.60] |
| Qwen Occlusion | 96.62 [94.55, 98.44] | 96.00 [93.71, 97.94] | 4.00 [2.06, 6.29] | 42.25 [27.12, 55.82] | 34.88 [20.93, 50.00] | +0.62 [-0.96, +2.41] |
| Qwen CausalDDx-GRPO-only | 99.08 [97.86, 100.00] | 98.77 [97.43, 99.70] | 1.23 [0.30, 2.57] | 25.93 [10.00, 41.38] | 16.28 [5.88, 28.57] | +0.31 [+0.00, +0.95] |
| Qwen CausalDDx v1 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 33.33 [17.39, 47.76] | 23.26 [11.32, 36.36] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx in-domain direct 0.045 | 97.54 [95.71, 99.08] | 97.54 [95.67, 99.08] | 2.46 [0.92, 4.33] | 38.10 [21.88, 52.63] | 27.91 [14.89, 41.67] | +0.00 [-1.24, +1.23] |
| Qwen CausalDDx in-domain hybrid 0.045 | 97.85 [96.12, 99.37] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 34.48 [17.54, 50.00] | 23.26 [10.87, 36.84] | -0.62 [-1.87, +0.61] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.15 [-4.70, +0.30] | +2.15 [-0.30, +4.70] | -2.83 [-8.61, +2.97] | -0.62 [-3.44, +2.13] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -5.23 [-8.31, -2.19] | +5.23 [+2.19, +8.31] | +4.73 [-7.90, +17.38] | +1.85 [-1.22, +4.92] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +17.85 [+13.12, +22.81] | -17.85 [-22.81, -13.12] | +1.02 [-9.74, +10.61] | -3.69 [-8.36, +0.92] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -10.46 [-14.46, -6.69] | +10.46 [+6.69, +14.46] | -6.75 [-14.42, +1.91] | +2.46 [-1.86, +6.61] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -13.54 [-17.81, -9.40] | +13.54 [+9.40, +17.81] | +0.81 [-10.76, +13.14] | +4.92 [+0.64, +9.15] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +9.54 [+6.19, +13.12] | -9.54 [-13.12, -6.19] | -2.90 [-10.43, +3.75] | -0.62 [-4.78, +3.42] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -19.08 [-24.09, -14.29] | +19.08 [+14.29, +24.09] | -7.26 [-16.17, +2.83] | +4.92 [+0.00, +9.97] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -22.15 [-27.33, -17.12] | +22.15 [+17.12, +27.33] | +0.30 [-12.11, +13.25] | +7.38 [+2.69, +12.20] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.92 [-2.25, +4.06] | -0.92 [-4.06, +2.25] | -3.42 [-8.18, +0.70] | +1.85 [-1.56, +5.44] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +5.26 [-1.00, +13.74] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -8.92 [-20.64, +0.99] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +7.41 [-1.50, +17.65] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.62 [-1.58, +0.00] | +0.62 [+0.00, +1.58] | +10.03 [+0.81, +20.70] | +0.62 [+0.00, +1.58] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +1.54 [+0.31, +3.04] | -1.54 [-3.04, -0.31] | -4.16 [-13.28, +3.64] | -0.62 [-2.43, +0.96] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.23 [-2.55, -0.29] | +1.23 [+0.29, +2.55] | +12.17 [+1.14, +24.59] | -0.31 [-1.63, +0.95] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.31 [+0.00, +0.96] | -0.31 [-0.96, +0.00] | +6.41 [+0.00, +15.37] | +0.00 [-0.92, +0.92] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +2.46 [+0.92, +4.32] | -2.46 [-4.32, -0.92] | -7.77 [-19.52, +2.55] | -1.23 [-3.22, +0.61] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +8.56 [-0.52, +19.34] | -0.92 [-2.40, +0.31] |

#### Derm7pt checklist · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 7 | 3 | 3 | 0 | 39.97 [36.95, 43.00] | 77.97 [74.89, 80.97] | 75.02 [73.12, 76.89] | 8.42 [7.29, 9.60] | -7.44 [-10.32, -4.63] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 48.59 [43.18, 53.60] | 38.20 [32.63, 43.81] | 6.44 [4.88, 8.14] | 0.73 [0.35, 1.17] | +1.14 [-0.69, +3.06] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 54.26 [49.73, 58.49] | 46.92 [41.93, 51.89] | 10.50 [8.75, 12.43] | 2.13 [1.51, 2.81] | -4.58 [-6.51, -2.74] |
| MedGemma Occlusion | 69 | 73 | 48 | 25 | 47.98 [42.96, 52.67] | 39.91 [34.72, 45.08] | 8.86 [7.09, 10.78] | 3.00 [2.21, 3.88] | -2.00 [-4.37, +0.28] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 53.53 [48.93, 57.83] | 44.49 [39.55, 49.37] | 10.70 [8.87, 12.65] | 3.63 [2.76, 4.57] | -5.87 [-7.91, -3.93] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 52.25 [47.44, 56.78] | 44.78 [39.29, 50.20] | 12.63 [10.43, 15.01] | 3.92 [2.99, 4.93] | -5.72 [-7.89, -3.68] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 0 | 0 | 0 | 48.33 [42.91, 53.32] | 37.20 [31.80, 42.55] | 7.16 [5.57, 8.88] | 1.84 [1.26, 2.48] | -5.01 [-7.12, -2.95] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 0 | 0 | 0 | 52.15 [47.25, 56.75] | 43.35 [37.98, 48.79] | 10.31 [8.35, 12.40] | 3.10 [2.31, 3.99] | -5.72 [-8.21, -3.36] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 52.71 [49.60, 55.76] | 91.70 [89.38, 93.83] | 15.68 [14.18, 17.19] | 0.00 [0.00, 0.00] | +48.50 [+44.60, +52.43] |
| Qwen SFT | 0 | 0 | 0 | 0 | 47.87 [42.19, 53.09] | 33.76 [28.73, 38.78] | 4.31 [3.32, 5.37] | 1.89 [1.28, 2.57] | -3.15 [-5.14, -1.30] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 61.98 [58.28, 65.48] | 59.23 [54.76, 63.66] | 13.12 [11.47, 14.85] | 3.19 [2.46, 4.00] | -2.58 [-4.46, -0.79] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 64.94 [61.77, 67.98] | 73.53 [69.47, 77.32] | 21.20 [18.86, 23.64] | 4.31 [3.47, 5.20] | -2.00 [-3.82, -0.27] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 58.00 [53.43, 62.17] | 48.21 [43.07, 53.17] | 8.66 [7.20, 10.19] | 2.81 [2.07, 3.61] | -4.72 [-6.64, -2.88] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 59.85 [55.64, 63.67] | 52.36 [47.41, 57.18] | 9.92 [8.40, 11.56] | 2.76 [2.07, 3.51] | -3.29 [-5.34, -1.33] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 0 | 0 | 0 | 58.83 [54.43, 62.90] | 51.22 [46.07, 56.16] | 9.34 [7.87, 10.92] | 2.47 [1.83, 3.17] | -3.29 [-5.29, -1.31] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 0 | 0 | 0 | 56.45 [51.66, 60.76] | 46.64 [41.41, 51.71] | 8.28 [6.90, 9.74] | 2.37 [1.71, 3.08] | -4.01 [-5.86, -2.19] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.19 [-1.20, +0.77] | -2.01 [-4.13, +0.10] | -1.00 [-3.74, +1.66] | +2.13 [+0.95, +3.34] | +1.79 [+0.82, +2.82] | -1.14 [-3.44, +1.11] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.05 [-1.16, +1.07] | +4.27 [+2.15, +6.40] | +8.58 [+5.97, +11.24] | +3.78 [+2.65, +4.99] | +0.92 [-0.09, +1.94] | -3.72 [-6.37, -1.09] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -1.65 [-2.60, -0.75] | -1.27 [-3.46, +0.92] | +0.14 [-2.26, +2.53] | +1.94 [+0.94, +2.98] | +0.29 [-0.69, +1.29] | +0.14 [-2.40, +2.70] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +3.15 [+2.25, +4.10] | -5.93 [-8.73, -3.29] | -9.30 [-12.36, -6.36] | -3.34 [-4.38, -2.36] | -0.29 [-1.02, +0.44] | -0.43 [-2.73, +1.98] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +3.29 [+2.28, +4.39] | +0.35 [-1.96, +2.59] | +0.29 [-2.38, +3.03] | -1.69 [-2.76, -0.71] | -1.16 [-1.95, -0.42] | -3.00 [-5.45, -0.62] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +1.69 [+0.89, +2.57] | -5.20 [-8.25, -2.33] | -8.15 [-11.16, -5.23] | -3.53 [-4.63, -2.51] | -1.79 [-2.66, -0.96] | +0.86 [-1.75, +3.48] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +1.06 [+0.10, +2.04] | -2.11 [-4.59, +0.25] | -2.43 [-5.41, +0.45] | -0.19 [-1.30, +0.92] | +0.97 [+0.10, +1.86] | -1.14 [-3.89, +1.58] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +1.21 [+0.10, +2.41] | +4.17 [+1.79, +6.59] | +7.15 [+4.17, +10.19] | +1.45 [+0.38, +2.56] | +0.10 [-0.83, +1.03] | -3.72 [-6.52, -0.94] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -0.39 [-1.29, +0.53] | -1.38 [-3.86, +0.98] | -1.29 [-3.81, +1.18] | -0.39 [-1.42, +0.62] | -0.53 [-1.49, +0.43] | +0.14 [-2.34, +2.65] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +3.15 [+2.14, +4.19] | -2.12 [-4.43, +0.04] | -6.15 [-8.87, -3.58] | -3.19 [-4.19, -2.22] | -0.44 [-1.21, +0.35] | -0.72 [-2.95, +1.53] |
| Qwen CausalDDx v1 | Qwen Occlusion | +10.26 [+8.69, +11.85] | -5.09 [-8.10, -2.28] | -19.89 [-23.45, -16.45] | -11.28 [-12.94, -9.62] | -1.55 [-2.57, -0.53] | -1.29 [-3.88, +1.28] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.55 [-2.34, -0.80] | +1.85 [-0.12, +3.91] | +2.72 [+0.45, +5.01] | +1.26 [+0.54, +1.99] | -0.05 [-0.78, +0.69] | +1.43 [-0.73, +3.61] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +3.05 [+2.08, +4.02] | -3.14 [-5.49, -1.03] | -7.30 [-9.90, -4.77] | -3.78 [-4.76, -2.81] | -0.73 [-1.56, +0.10] | -0.72 [-3.08, +1.63] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +10.16 [+8.66, +11.70] | -6.11 [-9.27, -3.21] | -21.03 [-24.56, -17.66] | -11.86 [-13.57, -10.19] | -1.84 [-2.87, -0.84] | -1.29 [-3.88, +1.27] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.65 [-2.39, -0.93] | +0.83 [-0.79, +2.47] | +1.57 [-0.14, +3.34] | +0.68 [+0.05, +1.30] | -0.34 [-0.96, +0.25] | +1.43 [-0.45, +3.39] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +4.50 [+3.47, +5.55] | -5.53 [-8.25, -3.12] | -11.16 [-13.97, -8.49] | -4.84 [-5.96, -3.76] | -0.82 [-1.74, +0.10] | -1.43 [-3.80, +0.96] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +11.62 [+10.00, +13.27] | -8.49 [-12.10, -5.18] | -24.89 [-28.88, -21.07] | -12.92 [-14.76, -11.14] | -1.94 [-3.00, -0.87] | -2.00 [-4.53, +0.57] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -0.19 [-0.84, +0.45] | -1.55 [-3.38, +0.19] | -2.29 [-4.11, -0.60] | -0.39 [-1.05, +0.24] | -0.44 [-0.99, +0.14] | +0.72 [-0.98, +2.36] |

#### IU-Xray · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 2 | 2 | 0 | 80.85 [70.89, 89.05] | 74.51 [62.00, 86.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +19.61 [+9.26, +31.11] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 85.11 [76.06, 92.44] | 78.43 [65.91, 89.74] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +9.80 [+2.17, +18.87] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 83.33 [73.56, 90.91] | 78.43 [65.45, 90.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +1.96 [+0.00, +6.67] |
| MedGemma Occlusion | 0 | 2 | 2 | 0 | 82.61 [72.41, 90.67] | 74.51 [60.78, 86.54] | 0.90 [0.18, 1.77] | 0.36 [0.00, 0.92] | +3.92 [-7.14, +15.09] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 0 | 0 | 0 | 82.98 [72.97, 90.91] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +1.96 [-6.52, +10.64] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 72.92 [61.18, 82.35] | 68.63 [54.84, 81.25] | 0.54 [0.00, 1.25] | 0.00 [0.00, 0.00] | +25.49 [+13.95, +38.89] |
| Qwen SFT | 0 | 0 | 0 | 0 | 86.67 [77.78, 93.67] | 76.47 [63.64, 88.10] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | -1.96 [-6.45, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 87.23 [78.57, 94.12] | 80.39 [67.57, 91.67] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | -3.92 [-10.00, +0.00] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 0 | 0 | 0 | 87.23 [78.43, 94.12] | 80.39 [67.92, 91.49] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | -1.96 [-6.38, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | -0.35 [-3.71, +2.51] | -3.92 [-9.80, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.62, +8.70] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -0.18 [-0.55, +0.00] | +0.37 [-4.38, +5.17] | +1.96 [-9.38, +14.00] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -0.18 [-0.55, +0.00] | -0.89 [-3.04, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +0.36 [+0.00, +0.91] | +0.54 [-3.06, +4.05] | -1.96 [-8.89, +4.44] | -0.36 [-0.91, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-7.84, +7.69] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +0.00 [+0.00, +0.00] | +1.26 [-3.02, +6.00] | +3.92 [-8.16, +16.36] | -0.54 [-1.23, +0.00] | -0.36 [-0.92, +0.00] | -1.96 [-13.79, +9.80] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [+0.00, +6.38] | -0.18 [-0.56, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.38, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +1.21 [+0.00, +4.27] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.38, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [-3.39, +3.57] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +1.96 [+0.00, +6.78] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +1.21 [+0.00, +4.27] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -1.96 [-6.38, +0.00] |

#### SkinCon · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 37 | 10 | 8 | 2 | 48.71 [45.66, 51.69] | 73.40 [69.59, 77.23] | 47.87 [44.89, 50.82] | 14.40 [12.56, 16.29] | -0.40 [-3.98, +3.29] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 80.82 [78.16, 83.33] | 82.60 [79.24, 86.00] | 10.40 [8.84, 11.98] | 4.67 [3.58, 5.84] | -0.20 [-1.80, +1.39] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 81.56 [78.82, 84.08] | 81.80 [78.40, 85.17] | 7.40 [6.09, 8.72] | 2.33 [1.57, 3.15] | -1.60 [-3.45, +0.21] |
| MedGemma Occlusion | 13 | 15 | 11 | 4 | 80.12 [77.28, 82.85] | 79.80 [76.28, 83.30] | 6.60 [5.41, 7.84] | 1.87 [1.21, 2.60] | +3.60 [+1.02, +6.15] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 77.45 [74.64, 80.19] | 81.40 [77.89, 84.87] | 12.73 [11.01, 14.53] | 4.93 [3.78, 6.16] | -1.80 [-4.02, +0.41] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 80.87 [78.10, 83.43] | 82.00 [78.54, 85.38] | 8.67 [7.28, 10.09] | 2.73 [1.91, 3.60] | -1.60 [-3.27, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 0 | 0 | 0 | 79.61 [76.82, 82.25] | 80.80 [77.35, 84.23] | 9.60 [8.13, 11.10] | 3.67 [2.73, 4.70] | -2.20 [-4.31, -0.19] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 0 | 0 | 0 | 78.46 [75.67, 81.09] | 81.60 [78.11, 84.97] | 12.40 [10.70, 14.15] | 5.07 [3.83, 6.38] | -1.20 [-3.07, +0.74] |
| Qwen Zero-shot | 131 | 6 | 6 | 0 | 56.06 [53.06, 58.99] | 88.80 [85.98, 91.43] | 20.60 [18.42, 22.76] | 1.33 [0.79, 1.94] | +13.20 [+9.52, +16.92] |
| Qwen SFT | 0 | 0 | 0 | 0 | 81.51 [78.91, 84.04] | 79.80 [76.34, 83.33] | 5.93 [4.78, 7.15] | 1.20 [0.69, 1.78] | +1.40 [-0.20, +3.15] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 81.38 [78.80, 83.93] | 80.40 [76.92, 83.88] | 5.53 [4.42, 6.72] | 0.73 [0.33, 1.19] | +0.40 [-1.34, +2.16] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 82.60 [80.16, 84.93] | 86.40 [83.44, 89.33] | 8.33 [7.00, 9.71] | 1.73 [1.11, 2.43] | +2.60 [+0.76, +4.59] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 81.25 [78.64, 83.86] | 78.00 [74.44, 81.61] | 4.80 [3.75, 5.87] | 0.80 [0.39, 1.28] | +0.40 [-1.59, +2.47] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 81.25 [78.67, 83.74] | 80.60 [77.10, 84.08] | 5.73 [4.61, 6.91] | 0.87 [0.42, 1.36] | +1.80 [+0.00, +3.59] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 0 | 0 | 0 | 81.60 [79.06, 84.05] | 81.60 [78.19, 84.92] | 6.00 [4.84, 7.21] | 1.20 [0.68, 1.76] | +0.80 [-0.80, +2.53] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 0 | 0 | 0 | 80.77 [78.19, 83.25] | 79.40 [75.92, 82.86] | 5.47 [4.36, 6.62] | 0.80 [0.39, 1.27] | +0.40 [-1.19, +2.02] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.67 [-1.32, -0.07] | -0.69 [-1.73, +0.37] | +0.20 [-1.06, +1.57] | +1.27 [+0.52, +2.06] | +0.40 [-0.27, +1.08] | +0.00 [-1.78, +1.69] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -0.47 [-1.28, +0.34] | +0.75 [-0.63, +2.22] | +7.40 [+4.94, +9.98] | +2.07 [+1.13, +3.01] | +0.87 [+0.07, +1.67] | -5.20 [-7.90, -2.61] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +2.67 [+1.66, +3.71] | +3.42 [+1.96, +4.95] | +0.40 [-1.58, +2.42] | -4.07 [-5.56, -2.65] | -2.20 [-3.48, -0.99] | +0.20 [-2.02, +2.41] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -1.13 [-2.02, -0.27] | -1.95 [-3.35, -0.57] | -0.40 [-1.88, +1.02] | +2.20 [+1.26, +3.17] | +1.33 [+0.47, +2.23] | -0.60 [-2.42, +1.17] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -0.93 [-1.98, +0.07] | -0.51 [-2.05, +1.10] | +6.80 [+4.47, +9.26] | +3.00 [+1.91, +4.13] | +1.80 [+0.88, +2.76] | -5.80 [-8.63, -3.02] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +2.20 [+1.29, +3.16] | +2.16 [+0.80, +3.56] | -0.20 [-2.09, +1.69] | -3.13 [-4.20, -2.13] | -1.27 [-2.27, -0.27] | -0.40 [-2.62, +1.84] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -2.53 [-3.61, -1.49] | -3.09 [-4.62, -1.61] | -0.60 [-2.42, +1.14] | +5.00 [+3.74, +6.32] | +2.73 [+1.56, +3.95] | +0.40 [-1.25, +2.09] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -2.33 [-3.48, -1.25] | -1.66 [-3.44, +0.04] | +6.60 [+4.26, +9.05] | +5.80 [+4.39, +7.25] | +3.20 [+1.96, +4.47] | -4.80 [-7.45, -2.15] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.80 [+0.00, +1.62] | +1.01 [-0.22, +2.20] | -0.40 [-1.87, +1.06] | -0.33 [-1.31, +0.61] | +0.13 [-0.81, +1.10] | +0.60 [-0.79, +1.99] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.20 [-0.77, +0.35] | -0.13 [-1.35, +1.09] | -1.20 [-2.90, +0.42] | +0.20 [-0.27, +0.68] | +0.13 [-0.13, +0.40] | +1.40 [-0.56, +3.31] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.67 [+1.04, +2.34] | -1.35 [-2.75, +0.06] | -5.00 [-6.94, -3.16] | -2.60 [-3.42, -1.84] | -0.87 [-1.57, -0.20] | -0.80 [-3.15, +1.56] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.27 [-1.93, -0.64] | +0.00 [-1.45, +1.43] | +1.20 [-0.41, +2.90] | +0.93 [+0.46, +1.48] | +0.07 [-0.33, +0.47] | +1.40 [-0.59, +3.33] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.40 [-0.86, +0.00] | +0.22 [-0.91, +1.38] | +0.80 [-0.62, +2.26] | +0.47 [+0.00, +0.94] | +0.47 [+0.14, +0.83] | +0.40 [-1.16, +1.96] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +1.47 [+0.87, +2.11] | -1.00 [-2.40, +0.34] | -3.00 [-4.58, -1.62] | -2.33 [-3.10, -1.62] | -0.53 [-1.19, +0.07] | -1.80 [-3.88, +0.22] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.47 [-2.10, -0.89] | +0.35 [-1.13, +1.80] | +3.20 [+1.43, +5.05] | +1.20 [+0.68, +1.77] | +0.40 [-0.06, +0.87] | +0.40 [-1.68, +2.48] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.00 [-0.48, +0.48] | -0.60 [-1.66, +0.42] | -1.00 [-2.45, +0.40] | -0.07 [-0.52, +0.34] | +0.07 [-0.14, +0.29] | +0.00 [-1.55, +1.60] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +1.87 [+1.23, +2.56] | -1.83 [-3.35, -0.37] | -4.80 [-6.72, -3.05] | -2.87 [-3.72, -2.07] | -0.93 [-1.62, -0.27] | -2.20 [-4.29, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -1.07 [-1.64, -0.54] | -0.48 [-1.75, +0.76] | +1.40 [-0.20, +3.02] | +0.67 [+0.20, +1.17] | +0.00 [-0.40, +0.40] | +0.00 [-1.90, +1.80] |

#### SkinCon seen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 32 | 9 | 7 | 2 | 52.48 [49.28, 55.74] | 72.87 [68.79, 76.81] | 45.36 [42.21, 48.50] | 14.47 [12.48, 16.50] | +0.00 [-3.73, +3.60] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 83.70 [81.19, 86.11] | 87.09 [83.92, 90.16] | 7.49 [6.07, 8.96] | 1.19 [0.60, 1.84] | +0.66 [-0.69, +2.11] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 84.77 [82.20, 87.21] | 87.09 [83.91, 90.12] | 6.89 [5.53, 8.33] | 1.19 [0.59, 1.88] | -0.22 [-1.90, +1.51] |
| MedGemma Occlusion | 12 | 12 | 8 | 4 | 82.96 [80.25, 85.56] | 84.68 [81.41, 87.97] | 6.98 [5.56, 8.45] | 1.45 [0.77, 2.20] | +3.94 [+1.40, +6.62] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.23 [81.60, 86.74] | 85.34 [81.91, 88.69] | 8.17 [6.67, 9.71] | 2.72 [1.76, 3.77] | +0.88 [-0.88, +2.75] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 84.31 [81.74, 86.78] | 86.43 [83.30, 89.57] | 7.91 [6.47, 9.42] | 1.53 [0.84, 2.30] | -1.09 [-2.53, +0.23] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 0 | 0 | 0 | 84.85 [82.24, 87.33] | 85.78 [82.49, 88.99] | 6.81 [5.46, 8.24] | 1.53 [0.85, 2.31] | -0.44 [-2.32, +1.52] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 0 | 0 | 0 | 85.01 [82.49, 87.40] | 86.21 [82.88, 89.42] | 8.00 [6.52, 9.51] | 2.47 [1.58, 3.47] | +1.31 [+0.00, +2.88] |
| Qwen Zero-shot | 103 | 5 | 5 | 0 | 59.04 [55.98, 62.02] | 89.28 [86.38, 91.98] | 22.64 [20.12, 25.08] | 1.70 [1.01, 2.47] | +12.69 [+8.91, +16.60] |
| Qwen SFT | 0 | 0 | 0 | 0 | 84.76 [82.30, 87.17] | 85.78 [82.47, 89.01] | 7.15 [5.70, 8.66] | 1.28 [0.68, 1.95] | +1.75 [+0.00, +3.63] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 84.95 [82.51, 87.36] | 86.43 [83.20, 89.56] | 6.55 [5.18, 8.02] | 0.85 [0.36, 1.42] | +0.66 [-1.16, +2.52] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 85.13 [82.79, 87.43] | 90.81 [88.20, 93.36] | 9.53 [7.89, 11.17] | 1.79 [1.08, 2.57] | +2.41 [+0.67, +4.22] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 84.71 [82.20, 87.18] | 84.25 [80.86, 87.56] | 5.79 [4.47, 7.17] | 0.94 [0.43, 1.52] | +0.88 [-1.21, +3.03] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 84.43 [81.95, 86.82] | 86.00 [82.70, 89.23] | 6.72 [5.33, 8.19] | 1.02 [0.51, 1.62] | +1.97 [+0.21, +3.89] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 0 | 0 | 0 | 84.77 [82.37, 87.11] | 87.09 [84.02, 90.06] | 6.98 [5.57, 8.48] | 1.36 [0.76, 2.05] | +1.31 [-0.25, +3.10] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 0 | 0 | 0 | 84.11 [81.67, 86.49] | 85.12 [81.94, 88.27] | 6.55 [5.17, 8.02] | 0.94 [0.43, 1.52] | +0.88 [-0.68, +2.48] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.09 [-0.65, +0.44] | -0.46 [-1.30, +0.36] | +0.22 [-1.07, +1.56] | +1.02 [+0.41, +1.71] | +0.34 [-0.25, +0.93] | -0.88 [-2.50, +0.69] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +0.34 [-0.50, +1.15] | +1.35 [+0.06, +2.71] | +6.78 [+4.43, +9.37] | +0.94 [+0.09, +1.82] | +0.09 [-0.67, +0.84] | -5.03 [-7.64, -2.59] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -0.51 [-1.11, +0.00] | +0.08 [-0.82, +1.00] | +3.06 [+1.57, +4.77] | -0.26 [-1.37, +0.82] | -1.19 [-2.31, -0.17] | -1.97 [-3.78, -0.22] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +0.77 [+0.17, +1.42] | +0.08 [-1.03, +1.16] | -1.09 [-2.48, +0.00] | -0.09 [-0.66, +0.44] | +0.34 [-0.25, +0.93] | -0.22 [-1.87, +1.47] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +1.19 [+0.34, +2.06] | +1.89 [+0.57, +3.29] | +5.47 [+3.23, +7.90] | -0.17 [-0.95, +0.60] | +0.09 [-0.69, +0.85] | -4.38 [-6.94, -1.89] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +0.34 [-0.32, +1.00] | +0.62 [-0.48, +1.73] | +1.75 [+0.22, +3.41] | -1.36 [-2.22, -0.57] | -1.19 [-2.14, -0.33] | -1.31 [-3.24, +0.63] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +0.68 [+0.00, +1.35] | +0.23 [-0.81, +1.22] | -2.41 [-4.03, -1.06] | +1.11 [+0.35, +1.89] | +1.28 [+0.52, +2.11] | +1.53 [+0.42, +2.83] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +1.11 [+0.34, +1.91] | +2.05 [+0.71, +3.44] | +4.16 [+2.11, +6.34] | +1.02 [+0.09, +1.99] | +1.02 [+0.09, +1.98] | -2.63 [-4.89, -0.45] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.26 [-0.35, +0.91] | +0.77 [-0.29, +1.86] | +0.44 [-0.88, +1.83] | -0.17 [-1.04, +0.68] | -0.26 [-1.15, +0.59] | +0.44 [-0.71, +1.69] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.26 [-0.97, +0.49] | -0.52 [-1.79, +0.71] | -1.75 [-3.51, +0.00] | +0.17 [-0.42, +0.76] | +0.17 [-0.17, +0.52] | +1.31 [-0.67, +3.33] |
| Qwen CausalDDx v1 | Qwen Occlusion | +1.87 [+1.11, +2.70] | -0.70 [-2.06, +0.61] | -4.38 [-6.32, -2.64] | -2.81 [-3.76, -1.91] | -0.77 [-1.57, +0.00] | -0.44 [-2.67, +1.80] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.19 [-1.95, -0.50] | -0.28 [-1.67, +1.09] | +0.66 [-1.01, +2.32] | +0.94 [+0.35, +1.57] | +0.09 [-0.35, +0.52] | +1.09 [-0.92, +3.15] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.51 [-1.11, +0.08] | -0.18 [-1.31, +0.95] | +0.00 [-1.35, +1.38] | +0.43 [-0.09, +0.97] | +0.51 [+0.17, +0.95] | +0.66 [-1.01, +2.30] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +1.62 [+0.90, +2.37] | -0.36 [-1.66, +0.88] | -2.63 [-4.21, -1.28] | -2.55 [-3.45, -1.71] | -0.43 [-1.20, +0.34] | -1.09 [-2.96, +0.70] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.45 [-2.17, -0.81] | +0.06 [-1.35, +1.46] | +2.41 [+0.68, +4.23] | +1.19 [+0.61, +1.84] | +0.43 [-0.08, +0.95] | +0.44 [-1.78, +2.60] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -0.09 [-0.68, +0.52] | -0.84 [-1.91, +0.19] | -1.53 [-3.01, -0.21] | +0.00 [-0.52, +0.51] | +0.09 [-0.17, +0.41] | +0.22 [-1.44, +1.85] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +2.04 [+1.29, +2.86] | -1.02 [-2.43, +0.33] | -4.16 [-6.07, -2.42] | -2.98 [-3.95, -2.06] | -0.85 [-1.65, -0.09] | -1.53 [-3.52, +0.43] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -1.02 [-1.67, -0.43] | -0.60 [-1.82, +0.61] | +0.88 [-0.69, +2.55] | +0.77 [+0.18, +1.38] | +0.00 [-0.49, +0.50] | +0.00 [-1.94, +1.90] |

#### SkinCon unseen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 5 | 1 | 1 | 0 | 28.57 [20.85, 36.00] | 79.07 [65.91, 90.70] | 56.92 [51.24, 62.46] | 14.15 [10.51, 18.07] | -4.65 [-14.71, +4.08] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 42.25 [25.00, 57.14] | 34.88 [19.05, 51.02] | 20.92 [16.51, 25.60] | 17.23 [13.12, 21.58] | -9.30 [-21.05, +0.00] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 34.38 [19.05, 48.15] | 25.58 [13.21, 38.46] | 9.23 [6.08, 12.66] | 6.46 [3.99, 9.18] | -16.28 [-28.95, -3.92] |
| MedGemma Occlusion | 1 | 3 | 3 | 0 | 38.10 [19.61, 54.29] | 27.91 [13.16, 43.40] | 5.23 [2.96, 7.76] | 3.38 [1.57, 5.49] | +0.00 [-9.44, +9.30] |
| MedGemma CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 27.20 [16.22, 37.24] | 39.53 [24.32, 54.90] | 29.23 [24.17, 34.55] | 12.92 [9.29, 16.72] | -30.23 [-44.74, -17.07] |
| MedGemma CausalDDx v1 | 0 | 0 | 0 | 0 | 38.96 [22.22, 53.33] | 34.88 [19.05, 51.02] | 11.38 [8.11, 14.86] | 7.08 [4.49, 9.85] | -6.98 [-19.44, +5.13] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 0 | 0 | 0 | 26.37 [14.43, 37.74] | 27.91 [15.00, 41.46] | 19.69 [15.34, 24.16] | 11.38 [7.98, 15.00] | -20.93 [-33.33, -9.52] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 0 | 0 | 0 | 24.78 [14.16, 35.00] | 32.56 [18.92, 46.67] | 28.31 [23.31, 33.54] | 14.46 [10.40, 18.83] | -27.91 [-41.67, -15.00] |
| Qwen Zero-shot | 28 | 1 | 1 | 0 | 35.64 [26.74, 43.86] | 83.72 [72.09, 94.29] | 13.23 [9.67, 17.08] | 0.00 [0.00, 0.00] | +18.60 [+2.50, +35.29] |
| Qwen SFT | 0 | 0 | 0 | 0 | 25.93 [10.00, 40.91] | 16.28 [5.88, 28.21] | 1.54 [0.31, 3.05] | 0.92 [0.00, 2.13] | -2.33 [-7.89, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 24.14 [9.09, 38.89] | 16.28 [5.71, 28.57] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen Occlusion | 0 | 0 | 0 | 0 | 47.89 [32.73, 60.98] | 39.53 [25.00, 54.05] | 4.00 [2.06, 6.29] | 1.54 [0.31, 3.02] | +4.65 [-8.33, +17.78] |
| Qwen CausalDDx-GRPO-only | 0 | 0 | 0 | 0 | 19.61 [4.76, 34.48] | 11.63 [2.63, 22.22] | 1.23 [0.30, 2.57] | 0.31 [0.00, 0.95] | -4.65 [-11.90, +0.00] |
| Qwen CausalDDx v1 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.82] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.46 [0.92, 4.33] | 0.62 [0.00, 1.58] | -4.65 [-11.90, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 0 | 0 | 0 | 27.59 [12.00, 42.62] | 18.60 [7.50, 31.43] | 1.54 [0.31, 3.05] | 0.31 [0.00, 0.96] | -4.65 [-11.90, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.77 [-5.04, -0.63] | +4.59 [-3.81, +13.59] | +0.00 [-6.82, +6.67] | +2.15 [-0.30, +4.70] | +0.62 [-1.57, +2.88] | +9.30 [+0.00, +20.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -3.38 [-5.61, -1.27] | +0.87 [-7.17, +10.86] | +13.95 [+0.00, +28.26] | +6.15 [+3.35, +9.06] | +3.69 [+1.24, +6.25] | -6.98 [-20.93, +6.90] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +14.15 [+10.12, +18.27] | +11.76 [-0.61, +23.12] | -27.91 [-42.59, -14.71] | -17.85 [-22.81, -13.12] | -5.85 [-9.97, -1.86] | +23.26 [+6.38, +40.48] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -8.00 [-11.25, -4.92] | -8.00 [-17.04, +1.22] | +6.98 [-2.63, +17.78] | +10.46 [+6.69, +14.46] | +4.92 [+1.50, +8.45] | -4.65 [-16.67, +6.25] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -8.62 [-12.00, -5.41] | -11.72 [-21.82, -0.20] | +20.93 [+7.32, +35.29] | +14.46 [+10.38, +18.67] | +8.00 [+4.67, +11.49] | -20.93 [-37.04, -4.88] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +8.92 [+5.47, +12.50] | -0.83 [-8.16, +5.81] | -20.93 [-34.29, -9.30] | -9.54 [-13.12, -6.19] | -1.54 [-4.76, +1.61] | +9.30 [-6.98, +25.53] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -14.15 [-18.13, -10.38] | -9.60 [-20.08, +1.58] | +18.60 [+7.69, +31.58] | +19.08 [+14.29, +24.09] | +8.00 [+3.57, +12.62] | -11.63 [-25.64, +1.85] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -14.77 [-18.75, -10.97] | -13.32 [-25.32, +0.32] | +32.56 [+17.02, +48.84] | +23.08 [+18.18, +28.14] | +11.08 [+7.01, +15.43] | -27.91 [-45.10, -10.42] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +2.77 [+0.00, +5.75] | -2.42 [-7.57, +2.05] | -9.30 [-19.15, -1.96] | -0.92 [-4.06, +2.25] | +1.54 [-1.29, +4.61] | +2.33 [-7.89, +13.16] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +4.65 [+0.00, +11.43] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +8.07] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -11.63 [-22.50, -2.63] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -4.65 [-19.05, +10.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +6.98 [+0.00, +15.00] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +12.07] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +9.30 [+2.13, +18.42] | +0.62 [+0.00, +1.58] | +0.31 [+0.00, +0.96] | -2.33 [-7.89, +0.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -6.98 [-15.63, +0.00] | -1.54 [-3.04, -0.31] | -0.92 [-2.14, +0.00] | -9.30 [-23.68, +4.88] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +11.63 [+2.63, +21.62] | +1.23 [+0.29, +2.55] | +0.31 [-0.63, +1.50] | +0.00 [-6.67, +6.78] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.31 [+0.00, +0.97] | +3.45 [+0.00, +10.71] | +4.65 [+0.00, +11.90] | -0.31 [-0.96, +0.00] | +0.00 [+0.00, +0.00] | -2.33 [-7.89, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +1.23 [+0.30, +2.50] | -20.30 [-34.20, -7.49] | -11.63 [-21.95, -2.70] | -2.46 [-4.32, -0.92] | -1.23 [-2.55, -0.30] | -9.30 [-23.81, +5.13] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -1.23 [-2.55, -0.30] | +7.98 [-1.45, +19.39] | +6.98 [+0.00, +15.69] | +0.31 [+0.00, +0.96] | +0.00 [-0.91, +0.92] | +0.00 [-6.67, +6.90] |

### C2a · Operating points and paired estimates

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.16 [81.94, 88.33] | 29.62 [25.32, 34.18] | 0.5898 [0.5424, 0.6359] |
| MedGemma SFT | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 10.51 [8.02, 13.17] | 29.62 [25.32, 34.18] | 0.2121 [0.1742, 0.2510] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.27 [26.85, 35.79] | 29.62 [25.32, 34.18] | 0.2100 [0.1718, 0.2486] |
| MedGemma Occlusion | 6 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 33.37 [29.21, 37.49] | 29.62 [25.32, 34.18] | 0.1922 [0.1593, 0.2271] |
| MedGemma CausalDDx-GRPO-only | 0 | 394 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.13 [26.74, 35.64] | 29.62 [25.32, 34.18] | 0.2124 [0.1741, 0.2514] |
| MedGemma CausalDDx v1 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.52 [0.51, 2.78] | 29.62 [25.32, 34.18] | 0.2810 [0.2380, 0.3266] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 0.76 [0.00, 1.77] | 29.62 [25.32, 34.18] | 0.2886 [0.2456, 0.3342] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 394 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 31.34 [26.90, 35.90] | 29.62 [25.32, 34.18] | 0.2095 [0.1709, 0.2501] |
| Qwen Zero-shot | 33 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.46] | 51.74 [47.14, 56.40] | 29.62 [25.32, 34.18] | 0.2810 [0.2400, 0.3232] |
| Qwen SFT | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.52] | 35.74 [32.52, 38.96] | 29.62 [25.32, 34.18] | 0.1372 [0.1150, 0.1605] |
| Qwen Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 29.54 [25.49, 33.66] | 29.62 [25.32, 34.18] | 0.1465 [0.1160, 0.1786] |
| Qwen Occlusion | 7 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 30.32 [26.17, 34.44] | 29.62 [25.32, 34.18] | 0.1443 [0.1135, 0.1763] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 32.86 [28.60, 37.09] | 29.62 [25.32, 34.18] | 0.1564 [0.1249, 0.1891] |
| Qwen CausalDDx v1 | 0 | 395 | 90.60 [90.00, 92.55] | 95.73 [95.00, 97.52] | 22.20 [18.79, 25.81] | 29.62 [25.32, 34.18] | 0.1580 [0.1261, 0.1906] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 25.96 [21.91, 30.18] | 29.62 [25.32, 34.18] | 0.1410 [0.1087, 0.1748] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 395 | 90.60 [90.00, 92.54] | 95.73 [95.00, 97.48] | 22.49 [18.70, 26.44] | 29.62 [25.32, 34.18] | 0.1587 [0.1247, 0.1933] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -17.73 [-23.93, -11.60] | -20.97 [-29.93, -12.07] | -34.89 [-50.70, -9.38] | -27.34 [-45.07, -10.41] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.37 [-23.96, -12.67] | -21.32 [-29.59, -13.10] | -36.33 [-50.36, -20.21] | -38.13 [-50.18, -18.58] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -17.99 [-23.89, -12.14] | -20.72 [-29.32, -12.10] | -37.41 [-53.13, -19.64] | -37.41 [-51.39, -7.55] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -20.63 [-27.90, -13.35] | -27.46 [-36.83, -17.63] | -40.65 [-56.45, -12.96] | -25.90 [-49.03, -10.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -21.27 [-27.88, -14.65] | -27.80 [-36.89, -18.05] | -42.09 [-54.58, -24.35] | -36.69 [-50.00, -21.79] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -20.89 [-28.04, -13.74] | -27.20 [-36.54, -17.25] | -43.17 [-58.42, -22.57] | -35.97 [-52.67, -4.84] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +1.34 [-2.34, +4.95] | -1.56 [-9.31, +6.40] | +4.68 [-9.71, +27.41] | +16.55 [-13.64, +30.47] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +0.70 [-2.41, +3.76] | -1.90 [-8.42, +5.02] | +3.24 [-6.52, +14.59] | +5.76 [-27.74, +20.79] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +1.08 [-2.33, +4.46] | -1.30 [-9.31, +7.02] | +2.16 [-10.71, +16.96] | +6.47 [-20.36, +33.82] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -3.50 [-5.65, -1.46] | -3.36 [-6.09, -0.65] | -6.12 [-22.91, +2.45] | -11.87 [-30.63, +2.15] |
| Qwen CausalDDx v1 | Qwen Occlusion | -4.91 [-7.41, -2.63] | -4.98 [-8.20, -1.91] | -19.06 [-32.01, -2.32] | -16.19 [-36.40, +2.11] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.14 [-5.15, -1.17] | -3.31 [-6.16, -0.51] | -7.55 [-21.38, +5.78] | -9.71 [-27.14, +6.27] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.30 [-1.98, +1.38] | +0.44 [-2.04, +2.89] | -2.88 [-18.35, +12.86] | -7.55 [-18.41, +4.68] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | -1.70 [-3.48, +0.01] | -1.18 [-3.97, +1.43] | -15.83 [-27.01, +1.92] | -11.87 [-23.57, -1.04] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +0.07 [-2.09, +2.23] | +0.48 [-2.80, +3.73] | -4.32 [-19.33, +15.41] | -5.40 [-17.67, +11.31] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -0.95 [-2.61, +0.72] | -0.69 [-2.82, +1.47] | -1.80 [-16.30, +9.12] | -6.12 [-17.09, +5.74] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | -2.36 [-4.15, -0.62] | -2.30 [-4.95, +0.26] | -14.75 [-24.02, -0.74] | -10.43 [-20.51, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -0.59 [-2.76, +1.64] | -0.64 [-3.74, +2.44] | -3.24 [-17.27, +12.50] | -3.96 [-16.60, +10.99] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 36 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 28.90 [25.69, 32.23] | 26.07 [22.71, 29.42] | 0.2807 [0.2478, 0.3133] |
| MedGemma SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.77] | 35.31 [32.59, 37.92] | 26.07 [22.71, 29.42] | 0.2898 [0.2633, 0.3166] |
| MedGemma Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.74] | 25.68 [22.55, 28.78] | 26.07 [22.71, 29.42] | 0.2946 [0.2611, 0.3274] |
| MedGemma Occlusion | 26 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.75] | 28.65 [26.05, 31.35] | 26.07 [22.71, 29.42] | 0.2462 [0.2199, 0.2733] |
| MedGemma CausalDDx-GRPO-only | 0 | 643 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 11.39 [9.18, 13.64] | 26.07 [22.71, 29.42] | 0.2243 [0.1937, 0.2550] |
| MedGemma CausalDDx v1 | 0 | 411 | 90.06 [90.00, 92.18] | 95.32 [95.00, 97.33] | 22.39 [19.39, 25.49] | 26.07 [22.71, 29.42] | 0.2444 [0.2131, 0.2770] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 403 | 90.64 [90.00, 92.40] | 95.91 [95.03, 97.66] | 17.83 [15.01, 20.65] | 26.07 [22.71, 29.42] | 0.2385 [0.2072, 0.2704] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 553 | 90.06 [90.00, 92.22] | 95.32 [95.00, 96.81] | 8.76 [6.87, 10.78] | 26.07 [22.71, 29.42] | 0.2290 [0.1982, 0.2601] |
| Qwen Zero-shot | 86 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 35.28 [32.21, 38.48] | 26.07 [22.71, 29.42] | 0.2878 [0.2588, 0.3177] |
| Qwen SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.83] | 40.32 [37.38, 43.26] | 26.07 [22.71, 29.42] | 0.2691 [0.2423, 0.2966] |
| Qwen Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.77] | 38.88 [35.45, 42.29] | 26.07 [22.71, 29.42] | 0.3067 [0.2755, 0.3388] |
| Qwen Occlusion | 5 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 34.89 [31.57, 38.23] | 26.07 [22.71, 29.42] | 0.2985 [0.2666, 0.3312] |
| Qwen CausalDDx-GRPO-only | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 42.12 [38.72, 45.54] | 26.07 [22.71, 29.42] | 0.3256 [0.2936, 0.3585] |
| Qwen CausalDDx v1 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.79] | 34.37 [31.19, 37.55] | 26.07 [22.71, 29.42] | 0.2730 [0.2437, 0.3033] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 34.60 [31.32, 37.92] | 26.07 [22.71, 29.42] | 0.2933 [0.2623, 0.3249] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 32.46 [29.29, 35.66] | 26.07 [22.71, 29.42] | 0.2772 [0.2473, 0.3080] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +5.50 [+1.51, +9.46] | +12.34 [+6.74, +17.49] | +3.51 [-7.19, +10.42] | +0.82 [-6.99, +9.89] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +4.91 [+0.43, +9.43] | +8.37 [+2.41, +14.13] | +6.60 [-11.82, +14.68] | +4.74 [-3.94, +12.83] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +1.45 [-1.15, +4.12] | +2.72 [-1.22, +6.53] | +2.89 [-6.73, +8.45] | -2.68 [-8.15, +5.60] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +5.97 [+1.98, +9.94] | +11.20 [+5.55, +16.57] | +3.92 [-5.17, +12.15] | +3.09 [-8.18, +11.95] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +5.38 [+0.99, +9.82] | +7.23 [+1.17, +13.10] | +7.01 [-9.30, +16.14] | +7.01 [-4.15, +14.60] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +1.92 [-0.39, +4.34] | +1.59 [-2.08, +5.23] | +3.30 [-4.57, +10.17] | -0.41 [-8.98, +7.78] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +2.68 [-1.03, +6.28] | +8.94 [+3.80, +13.47] | -1.86 [-9.90, +6.67] | +1.03 [-5.74, +8.13] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +2.09 [-1.64, +5.79] | +4.97 [+0.14, +9.62] | +1.24 [-13.81, +9.84] | +4.95 [-2.64, +10.55] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -1.36 [-3.51, +0.77] | -0.68 [-3.62, +2.19] | -2.47 [-9.94, +5.54] | -2.47 [-7.74, +4.75] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.43 [-1.61, +0.72] | +0.69 [-1.85, +3.49] | -2.47 [-9.00, +3.86] | -3.30 [-11.16, +3.07] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.91 [-0.72, +2.63] | +0.43 [-3.12, +3.63] | +1.44 [-6.46, +8.47] | -5.77 [-11.67, +4.30] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.70 [-0.04, +1.44] | +1.42 [-0.56, +2.97] | -1.86 [-6.61, +3.87] | -0.62 [-3.68, +4.29] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.07 [-1.00, +1.13] | +1.11 [-1.21, +3.81] | +4.33 [-7.23, +7.85] | -4.95 [-9.21, +2.96] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +1.41 [-0.22, +3.11] | +0.85 [-2.67, +3.98] | +8.25 [-5.61, +13.17] | -7.42 [-11.43, +4.24] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +1.20 [+0.58, +1.81] | +1.84 [+0.58, +2.83] | +4.95 [-5.91, +6.83] | -2.27 [-4.95, +4.53] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -0.17 [-1.31, +0.96] | +0.65 [-1.75, +3.39] | -1.03 [-8.83, +6.54] | -4.54 [-10.87, +1.25] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +1.17 [-0.51, +2.92] | +0.39 [-3.07, +3.50] | +2.89 [-8.15, +11.85] | -7.01 [-12.09, +4.12] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.96 [+0.31, +1.62] | +1.38 [+0.11, +2.37] | -0.41 [-4.84, +4.34] | -1.86 [-4.90, +4.78] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 8 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 28.56 [22.85, 34.53] | 23.19 [17.39, 28.99] | 0.3177 [0.2562, 0.3791] |
| MedGemma SFT | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.00, 100.00] | 36.90 [32.21, 41.66] | 23.19 [17.39, 28.99] | 0.2964 [0.2489, 0.3454] |
| MedGemma Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.30] | 95.83 [95.00, 100.00] | 27.70 [22.19, 33.42] | 23.19 [17.39, 28.99] | 0.3000 [0.2422, 0.3598] |
| MedGemma Occlusion | 8 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 29.62 [24.81, 34.58] | 23.19 [17.39, 28.99] | 0.2726 [0.2238, 0.3239] |
| MedGemma CausalDDx-GRPO-only | 0 | 205 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 9.59 [6.05, 13.42] | 23.19 [17.39, 28.99] | 0.2176 [0.1647, 0.2724] |
| MedGemma CausalDDx v1 | 0 | 173 | 91.67 [90.00, 95.92] | 95.83 [95.00, 100.00] | 18.66 [13.63, 23.98] | 23.19 [17.39, 28.99] | 0.2250 [0.1700, 0.2823] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 171 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 14.45 [10.02, 19.26] | 23.19 [17.39, 28.99] | 0.2188 [0.1653, 0.2753] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 196 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 8.74 [5.37, 12.37] | 23.19 [17.39, 28.99] | 0.2144 [0.1621, 0.2699] |
| Qwen Zero-shot | 32 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 31.13 [25.74, 36.57] | 23.19 [17.39, 28.99] | 0.2903 [0.2376, 0.3445] |
| Qwen SFT | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 34.76 [29.95, 39.68] | 23.19 [17.39, 28.99] | 0.2811 [0.2323, 0.3310] |
| Qwen Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 31.95 [26.39, 37.57] | 23.19 [17.39, 28.99] | 0.3189 [0.2618, 0.3770] |
| Qwen Occlusion | 2 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 27.98 [22.65, 33.50] | 23.19 [17.39, 28.99] | 0.3142 [0.2565, 0.3737] |
| Qwen CausalDDx-GRPO-only | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 37.08 [31.22, 43.11] | 23.19 [17.39, 28.99] | 0.3562 [0.2980, 0.4161] |
| Qwen CausalDDx v1 | 0 | 207 | 91.67 [90.00, 96.23] | 95.83 [95.08, 100.00] | 29.53 [24.23, 35.03] | 23.19 [17.39, 28.99] | 0.2999 [0.2445, 0.3559] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 28.75 [23.33, 34.30] | 23.19 [17.39, 28.99] | 0.3178 [0.2605, 0.3764] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 26.91 [21.76, 32.26] | 23.19 [17.39, 28.99] | 0.3047 [0.2482, 0.3620] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +7.91 [+0.84, +14.80] | +16.66 [+5.84, +26.60] | -1.26 [-16.67, +25.31] | +7.55 [-13.04, +18.01] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +11.56 [+3.53, +19.67] | +14.27 [+2.93, +24.72] | -3.14 [-17.54, +28.22] | +2.52 [-15.89, +16.88] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +2.98 [-2.02, +8.50] | +3.58 [-3.20, +11.48] | +5.03 [-12.99, +30.62] | +5.03 [-11.81, +16.07] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +9.91 [+2.96, +16.80] | +15.24 [+5.02, +25.24] | +5.03 [-12.65, +35.90] | +15.09 [-10.32, +26.54] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +13.56 [+5.80, +21.47] | +12.85 [+1.77, +23.39] | +3.14 [-12.26, +35.90] | +10.06 [-12.16, +26.06] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +4.98 [+0.29, +9.99] | +2.16 [-3.98, +8.87] | +11.32 [-5.59, +36.97] | +12.58 [-6.33, +25.61] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +3.92 [-2.37, +10.20] | +10.39 [+1.49, +18.65] | -8.18 [-22.56, +13.46] | +6.92 [-14.46, +12.75] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +7.58 [+0.35, +15.00] | +8.00 [-1.10, +15.98] | -10.06 [-22.03, +13.55] | +1.89 [-18.01, +8.02] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -1.00 [-4.83, +2.97] | -2.69 [-7.38, +2.21] | -1.89 [-16.77, +14.84] | +4.40 [-13.84, +10.49] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -1.15 [-4.31, +1.89] | +4.25 [-0.57, +9.86] | -7.55 [-21.19, +7.50] | -5.66 [-15.17, +2.52] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.60 [-2.82, +3.95] | +2.68 [-2.75, +9.34] | -10.69 [-20.26, +5.88] | -1.26 [-17.50, +7.59] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.26 [-1.36, +1.78] | +3.20 [+0.38, +6.89] | +0.00 [-10.37, +6.83] | -1.26 [-4.49, +4.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.79 [-3.53, +1.93] | +2.38 [-1.74, +7.22] | -5.66 [-19.62, +7.29] | -3.14 [-11.88, +3.90] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.97 [-2.46, +4.40] | +0.81 [-4.55, +7.27] | -8.81 [-19.38, +10.69] | +1.26 [-15.62, +10.37] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +0.63 [-0.82, +2.00] | +1.33 [-0.38, +3.51] | +1.89 [-6.10, +6.45] | +1.26 [-2.55, +5.62] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -1.14 [-4.14, +1.88] | +2.16 [-2.14, +7.27] | -6.92 [-20.89, +6.79] | -3.14 [-13.58, +3.27] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +0.62 [-3.02, +4.22] | +0.59 [-4.71, +6.99] | -10.06 [-20.75, +9.03] | +1.26 [-17.07, +10.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.28 [-1.26, +1.74] | +1.11 [-0.46, +2.95] | +0.63 [-8.97, +4.73] | +1.26 [-4.94, +5.03] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 43 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 48.77 [46.99, 50.53] | 50.00 [48.23, 51.80] | 0.2698 [0.2548, 0.2854] |
| MedGemma SFT | 0 | 2999 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 32.74 [31.49, 33.99] | 50.00 [48.23, 51.80] | 0.2675 [0.2551, 0.2805] |
| MedGemma Outcome-GRPO | 0 | 2950 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 29.73 [28.19, 31.26] | 50.00 [48.23, 51.80] | 0.3003 [0.2848, 0.3162] |
| MedGemma Occlusion | 107 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 30.35 [28.95, 31.76] | 50.00 [48.23, 51.80] | 0.2733 [0.2597, 0.2874] |
| MedGemma CausalDDx-GRPO-only | 0 | 2757 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.21] | 20.53 [19.21, 21.89] | 50.00 [48.23, 51.80] | 0.3409 [0.3247, 0.3574] |
| MedGemma CausalDDx v1 | 0 | 1612 | 90.13 [90.01, 90.75] | 95.00 [95.01, 95.62] | 33.81 [32.17, 35.42] | 50.00 [48.23, 51.80] | 0.3318 [0.3155, 0.3483] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 1711 | 90.53 [90.00, 90.80] | 95.20 [95.00, 95.63] | 26.29 [24.76, 27.81] | 50.00 [48.23, 51.80] | 0.3537 [0.3372, 0.3705] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 1999 | 90.13 [90.00, 90.37] | 95.00 [95.00, 95.36] | 15.18 [14.01, 16.37] | 50.00 [48.23, 51.80] | 0.3785 [0.3617, 0.3954] |
| Qwen Zero-shot | 206 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 35.88 [34.31, 37.42] | 50.00 [48.23, 51.80] | 0.2365 [0.2224, 0.2502] |
| Qwen SFT | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.67 [37.20, 40.16] | 50.00 [48.23, 51.80] | 0.2166 [0.2043, 0.2289] |
| Qwen Outcome-GRPO | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.36 [36.69, 40.02] | 50.00 [48.23, 51.80] | 0.2366 [0.2222, 0.2510] |
| Qwen Occlusion | 58 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.55 [34.91, 38.19] | 50.00 [48.23, 51.80] | 0.2441 [0.2295, 0.2587] |
| Qwen CausalDDx-GRPO-only | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 42.43 [40.76, 44.11] | 50.00 [48.23, 51.80] | 0.2243 [0.2105, 0.2378] |
| Qwen CausalDDx v1 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.54 [34.96, 38.15] | 50.00 [48.23, 51.80] | 0.2341 [0.2203, 0.2480] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 37.60 [35.95, 39.27] | 50.00 [48.23, 51.80] | 0.2391 [0.2248, 0.2536] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.19] | 36.41 [34.79, 38.05] | 50.00 [48.23, 51.80] | 0.2388 [0.2246, 0.2532] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -4.75 [-6.23, -3.21] | -3.94 [-5.77, -2.06] | -7.40 [-10.91, -2.90] | -1.47 [-5.28, +2.29] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -5.57 [-7.23, -3.90] | -4.55 [-6.41, -2.70] | -8.87 [-12.97, -4.11] | -2.07 [-7.61, +0.91] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -5.84 [-6.75, -4.96] | -4.98 [-5.99, -3.98] | -9.80 [-13.38, -6.26] | -7.27 [-10.56, -4.38] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -5.14 [-6.61, -3.65] | -4.19 [-6.09, -2.23] | -8.27 [-11.60, -3.84] | -4.60 [-7.96, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -5.97 [-7.61, -4.32] | -4.81 [-6.75, -2.88] | -9.73 [-13.74, -4.87] | -5.20 [-10.48, -1.08] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -6.24 [-7.12, -5.40] | -5.23 [-6.28, -4.17] | -10.67 [-14.01, -7.08] | -10.40 [-13.37, -6.49] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +1.81 [+0.73, +2.90] | +0.45 [-0.94, +1.82] | +8.93 [+5.32, +12.95] | +9.93 [+5.21, +14.80] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +0.99 [-0.16, +2.16] | -0.17 [-1.59, +1.27] | +7.47 [+3.68, +11.49] | +9.33 [+3.37, +13.05] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.72 [+0.01, +1.43] | -0.59 [-1.37, +0.17] | +6.53 [+2.71, +9.93] | +4.13 [-0.47, +8.46] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -0.12 [-0.57, +0.30] | -0.67 [-1.25, -0.10] | +1.47 [-1.68, +4.74] | +2.60 [-0.67, +7.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.66 [+0.11, +1.19] | +0.32 [-0.38, +1.03] | +2.73 [-0.69, +6.19] | +3.13 [-2.39, +8.32] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -0.34 [-0.60, -0.08] | -0.59 [-0.98, -0.20] | -0.67 [-2.86, +2.16] | -0.33 [-1.95, +3.87] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.42 [-0.82, -0.03] | -0.18 [-0.68, +0.34] | -0.40 [-3.45, +2.05] | -1.93 [-4.80, +2.16] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.36 [-0.13, +0.85] | +0.82 [+0.19, +1.48] | +0.87 [-2.57, +2.99] | -1.40 [-6.60, +3.31] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -0.63 [-0.85, -0.42] | -0.09 [-0.38, +0.22] | -2.53 [-4.65, -0.66] | -4.87 [-6.22, -0.78] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -0.35 [-0.75, +0.04] | -0.26 [-0.80, +0.28] | -0.87 [-3.55, +2.07] | -0.80 [-3.74, +3.05] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +0.43 [-0.07, +0.92] | +0.73 [+0.06, +1.43] | +0.40 [-2.34, +2.73] | -0.27 [-5.59, +4.31] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -0.57 [-0.78, -0.36] | -0.17 [-0.49, +0.15] | -3.00 [-4.77, -0.97] | -3.73 [-5.17, -0.26] |

#### Derm7pt with a mapped reference · 355 observations in 355 clusters

The panel contains 117 positive and 238 other references.

The mapped analysis retains the original five-option probability denominator.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 62.03 [55.60, 68.29] | 51.65 [42.80, 60.39] | 18.91 [11.02, 26.10] | 12.61 [6.32, 20.41] |
| MedGemma SFT | 85.67 [81.50, 89.52] | 74.42 [65.88, 81.87] | 61.34 [52.23, 70.33] | 51.68 [29.76, 63.86] |
| MedGemma Outcome-GRPO | 82.28 [77.41, 86.65] | 70.98 [62.37, 78.80] | 53.36 [31.67, 68.65] | 30.67 [17.62, 55.41] |
| MedGemma Occlusion | 83.66 [79.16, 87.61] | 72.23 [63.80, 79.71] | 56.72 [44.49, 68.72] | 44.96 [32.46, 59.02] |
| MedGemma CausalDDx-GRPO-only | 82.46 [77.72, 86.73] | 70.54 [61.99, 78.35] | 57.14 [40.95, 70.09] | 42.44 [12.08, 59.66] |
| MedGemma CausalDDx v1 | 65.65 [59.54, 71.68] | 52.07 [43.55, 61.02] | 20.59 [9.76, 35.25] | 7.14 [0.42, 21.90] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 64.04 [57.60, 70.03] | 48.27 [39.73, 57.23] | 15.55 [7.44, 29.26] | 8.82 [3.60, 18.18] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 85.32 [80.83, 89.24] | 72.20 [63.53, 80.88] | 62.18 [51.44, 73.44] | 52.52 [17.99, 64.89] |
| Qwen Zero-shot | 79.12 [73.96, 83.91] | 64.49 [55.49, 73.39] | 56.30 [33.33, 67.22] | 10.92 [4.56, 57.83] |
| Qwen SFT | 85.32 [80.70, 89.52] | 79.05 [71.92, 85.15] | 52.10 [37.55, 69.41] | 38.24 [13.93, 52.75] |
| Qwen Outcome-GRPO | 86.69 [82.42, 90.59] | 79.52 [72.36, 85.69] | 52.52 [43.44, 73.90] | 42.86 [31.00, 58.62] |
| Qwen Occlusion | 88.18 [84.12, 91.79] | 81.12 [74.12, 87.12] | 66.39 [46.61, 79.15] | 46.64 [34.94, 67.80] |
| Qwen CausalDDx-GRPO-only | 86.04 [81.55, 90.15] | 79.08 [71.84, 85.32] | 54.20 [37.96, 71.15] | 39.50 [27.39, 57.14] |
| Qwen CausalDDx v1 | 82.82 [77.87, 87.33] | 76.01 [68.58, 82.42] | 46.64 [30.52, 67.80] | 28.99 [8.90, 47.88] |
| Qwen CausalDDx in-domain direct 0.045 | 87.55 [83.38, 91.33] | 81.17 [74.21, 87.07] | 55.46 [38.55, 75.00] | 40.34 [29.55, 59.05] |
| Qwen CausalDDx in-domain hybrid 0.045 | 86.94 [82.78, 90.74] | 79.94 [72.68, 86.06] | 57.14 [41.77, 70.66] | 42.86 [32.92, 59.92] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 30 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.50 [82.14, 88.75] | 32.96 [28.17, 38.03] | 0.5650 [0.5168, 0.6141] |
| MedGemma SFT | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 11.47 [8.70, 14.42] | 32.96 [28.17, 38.03] | 0.2343 [0.1935, 0.2774] |
| MedGemma Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 33.77 [29.08, 38.63] | 32.96 [28.17, 38.03] | 0.2252 [0.1846, 0.2687] |
| MedGemma Occlusion | 6 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.21 [30.85, 39.77] | 32.96 [28.17, 38.03] | 0.1998 [0.1643, 0.2371] |
| MedGemma CausalDDx-GRPO-only | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 34.00 [29.30, 38.93] | 32.96 [28.17, 38.03] | 0.2306 [0.1892, 0.2741] |
| MedGemma CausalDDx v1 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.69 [0.56, 3.10] | 32.96 [28.17, 38.03] | 0.3127 [0.2648, 0.3606] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 355 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.50] | 0.85 [0.00, 1.97] | 32.96 [28.17, 38.03] | 0.3211 [0.2732, 0.3690] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 31.91 [27.17, 36.74] | 32.96 [28.17, 38.03] | 0.2046 [0.1640, 0.2464] |
| Qwen Zero-shot | 27 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 53.76 [48.78, 58.71] | 32.96 [28.17, 38.03] | 0.2805 [0.2370, 0.3268] |
| Qwen SFT | 0 | 355 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.48] | 37.60 [34.07, 41.14] | 32.96 [28.17, 38.03] | 0.1439 [0.1196, 0.1700] |
| Qwen Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.53 [27.24, 35.99] | 32.96 [28.17, 38.03] | 0.1522 [0.1193, 0.1873] |
| Qwen Occlusion | 7 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 32.32 [27.93, 36.80] | 32.96 [28.17, 38.03] | 0.1493 [0.1166, 0.1843] |
| Qwen CausalDDx-GRPO-only | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.35 [30.90, 39.92] | 32.96 [28.17, 38.03] | 0.1648 [0.1307, 0.2009] |
| Qwen CausalDDx v1 | 0 | 355 | 90.60 [90.00, 92.47] | 95.73 [95.00, 97.48] | 24.22 [20.44, 28.12] | 32.96 [28.17, 38.03] | 0.1737 [0.1396, 0.2107] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 27.53 [23.08, 32.03] | 32.96 [28.17, 38.03] | 0.1451 [0.1108, 0.1816] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 24.14 [20.00, 28.43] | 32.96 [28.17, 38.03] | 0.1687 [0.1329, 0.2073] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -16.63 [-22.85, -10.25] | -18.91 [-27.39, -10.17] | -32.77 [-49.38, -5.51] | -23.53 [-42.92, -6.87] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.02 [-23.77, -12.13] | -20.16 [-27.98, -12.08] | -36.13 [-50.85, -20.00] | -37.82 [-50.60, -18.03] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -16.82 [-22.69, -10.78] | -18.47 [-26.86, -9.98] | -36.55 [-52.42, -17.65] | -35.29 [-49.79, -4.70] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -18.24 [-25.84, -10.78] | -22.72 [-32.46, -12.51] | -37.82 [-54.77, -9.50] | -21.85 [-46.61, -6.64] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -19.62 [-26.50, -12.93] | -23.96 [-33.34, -13.90] | -41.18 [-54.73, -23.75] | -36.13 [-50.43, -21.14] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -18.42 [-25.96, -11.01] | -22.28 [-31.95, -12.07] | -41.60 [-57.32, -20.64] | -33.61 [-51.49, -2.05] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +3.05 [-0.79, +6.98] | +1.22 [-6.03, +8.84] | +8.82 [-7.39, +32.76] | +21.85 [-12.20, +36.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +1.66 [-1.57, +4.91] | -0.02 [-6.29, +6.67] | +5.46 [-5.56, +16.60] | +7.56 [-29.22, +22.13] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +2.86 [-0.66, +6.44] | +1.66 [-5.91, +9.49] | +5.04 [-8.26, +21.05] | +10.08 [-21.12, +38.43] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -3.87 [-6.16, -1.73] | -3.51 [-6.36, -0.76] | -5.88 [-24.10, +2.58] | -13.87 [-34.09, +1.25] |
| Qwen CausalDDx v1 | Qwen Occlusion | -5.36 [-8.10, -2.95] | -5.11 [-8.38, -1.99] | -19.75 [-33.90, -2.53] | -17.65 [-38.96, +1.79] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.22 [-5.45, -1.16] | -3.07 [-5.86, -0.29] | -7.56 [-22.13, +7.11] | -10.50 [-28.92, +6.36] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.86 [-0.77, +2.56] | +1.64 [-0.59, +3.99] | +2.94 [-12.99, +18.38] | -2.52 [-12.81, +10.20] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | -0.63 [-2.31, +1.02] | +0.05 [-2.50, +2.51] | -10.92 [-22.03, +5.62] | -6.30 [-17.77, +4.60] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +1.51 [-0.64, +3.73] | +2.09 [-0.91, +5.19] | +1.26 [-13.69, +20.23] | +0.84 [-11.90, +16.74] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.25 [-1.31, +1.90] | +0.42 [-1.55, +2.48] | +4.62 [-11.59, +14.58] | +0.00 [-10.33, +12.44] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | -1.24 [-2.92, +0.45] | -1.18 [-3.57, +1.14] | -9.24 [-18.91, +3.74] | -3.78 [-13.93, +6.93] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.90 [-1.21, +3.12] | +0.86 [-1.97, +3.77] | +2.94 [-11.06, +18.06] | +3.36 [-9.80, +18.22] |

#### Derm7pt melanoma alone versus all other options · 395 observations in 395 clusters

The panel contains 101 positive and 294 other references.

Melanoma alone is the positive class in this sensitivity analysis.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 53.06 [46.04, 60.00] | 34.49 [26.69, 43.74] | 4.08 [1.02, 13.20] | 1.70 [0.34, 5.21] |
| MedGemma SFT | 84.56 [80.13, 88.65] | 67.10 [57.90, 76.07] | 57.14 [36.30, 73.38] | 36.73 [29.73, 58.33] |
| MedGemma Outcome-GRPO | 83.28 [78.68, 87.68] | 65.34 [56.01, 74.57] | 61.56 [41.66, 69.47] | 41.84 [7.02, 63.12] |
| MedGemma Occlusion | 82.40 [77.86, 86.74] | 65.04 [55.96, 73.87] | 56.12 [38.36, 66.00] | 38.78 [28.47, 55.78] |
| MedGemma CausalDDx-GRPO-only | 84.07 [79.73, 88.20] | 66.02 [56.83, 74.92] | 62.24 [51.75, 71.13] | 55.10 [14.43, 64.01] |
| MedGemma CausalDDx v1 | 63.69 [57.21, 70.05] | 42.32 [33.82, 51.71] | 15.65 [6.56, 31.14] | 6.80 [0.00, 18.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 58.29 [51.81, 64.76] | 33.22 [26.25, 41.82] | 15.31 [6.55, 26.76] | 8.16 [2.31, 17.07] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 78.93 [72.96, 84.43] | 63.31 [53.91, 72.44] | 31.29 [6.44, 66.21] | 8.50 [4.01, 34.71] |
| Qwen Zero-shot | 77.30 [71.38, 82.89] | 58.52 [48.69, 68.89] | 35.37 [10.92, 51.39] | 11.90 [6.93, 37.33] |
| Qwen SFT | 85.18 [80.54, 89.50] | 74.50 [66.67, 81.69] | 53.06 [36.96, 68.60] | 40.82 [13.67, 54.97] |
| Qwen Outcome-GRPO | 85.94 [81.37, 90.13] | 74.07 [65.78, 81.58] | 54.42 [41.44, 71.62] | 43.54 [8.42, 58.94] |
| Qwen Occlusion | 87.77 [83.58, 91.59] | 76.02 [68.09, 83.28] | 71.43 [44.63, 78.47] | 46.60 [14.48, 71.58] |
| Qwen CausalDDx-GRPO-only | 86.12 [81.49, 90.33] | 74.31 [65.96, 82.02] | 58.84 [35.31, 71.80] | 36.05 [8.45, 60.07] |
| Qwen CausalDDx v1 | 84.74 [80.06, 89.06] | 73.14 [64.90, 80.58] | 49.32 [35.92, 69.26] | 36.73 [24.91, 53.60] |
| Qwen CausalDDx in-domain direct 0.045 | 85.36 [80.54, 89.81] | 74.69 [66.42, 82.33] | 49.66 [30.96, 69.26] | 34.01 [23.38, 50.16] |
| Qwen CausalDDx in-domain hybrid 0.045 | 84.46 [79.57, 88.94] | 73.33 [65.09, 81.02] | 51.02 [32.03, 64.73] | 33.67 [25.44, 51.23] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 8.01 [5.82, 10.37] | 25.57 [21.51, 30.13] | 0.2435 [0.2052, 0.2847] |
| MedGemma SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 9.38 [7.10, 11.76] | 25.57 [21.51, 30.13] | 0.1859 [0.1509, 0.2229] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 97.98] | 29.46 [25.15, 33.87] | 25.57 [21.51, 30.13] | 0.2071 [0.1692, 0.2458] |
| MedGemma Occlusion | 6 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 28.51 [24.73, 32.49] | 25.57 [21.51, 30.13] | 0.1868 [0.1537, 0.2209] |
| MedGemma CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 30.04 [25.77, 34.54] | 25.57 [21.51, 30.13] | 0.2124 [0.1740, 0.2523] |
| MedGemma CausalDDx v1 | 0 | 363 | 90.10 [90.00, 93.00] | 95.05 [95.00, 98.00] | 1.52 [0.51, 2.78] | 25.57 [21.51, 30.13] | 0.2405 [0.2000, 0.2835] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 0 | 334 | 91.09 [90.00, 93.40] | 95.05 [95.00, 97.96] | 0.76 [0.00, 1.77] | 25.57 [21.51, 30.13] | 0.2481 [0.2076, 0.2911] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 0 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 20.29 [16.59, 24.27] | 25.57 [21.51, 30.13] | 0.1954 [0.1571, 0.2345] |
| Qwen Zero-shot | 33 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 42.28 [37.76, 46.89] | 25.57 [21.51, 30.13] | 0.2807 [0.2383, 0.3236] |
| Qwen SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 33.00 [29.96, 36.10] | 25.57 [21.51, 30.13] | 0.1325 [0.1112, 0.1544] |
| Qwen Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 98.00] | 25.46 [21.67, 29.31] | 25.57 [21.51, 30.13] | 0.1421 [0.1124, 0.1731] |
| Qwen Occlusion | 7 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 26.80 [22.89, 30.80] | 25.57 [21.51, 30.13] | 0.1408 [0.1111, 0.1712] |
| Qwen CausalDDx-GRPO-only | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 98.00] | 28.79 [24.77, 32.80] | 25.57 [21.51, 30.13] | 0.1463 [0.1163, 0.1777] |
| Qwen CausalDDx v1 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.60 [18.23, 25.12] | 25.57 [21.51, 30.13] | 0.1417 [0.1124, 0.1729] |
| Qwen CausalDDx in-domain direct 0.045 | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 20.99 [17.31, 24.87] | 25.57 [21.51, 30.13] | 0.1331 [0.1025, 0.1659] |
| Qwen CausalDDx in-domain hybrid 0.045 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 17.37 [13.99, 20.93] | 25.57 [21.51, 30.13] | 0.1385 [0.1075, 0.1719] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -19.59 [-25.86, -13.52] | -23.02 [-32.66, -13.10] | -45.92 [-54.36, -25.69] | -35.03 [-54.96, -2.33] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -18.71 [-24.58, -12.94] | -22.72 [-31.58, -13.33] | -40.48 [-49.17, -20.28] | -31.97 [-46.50, -18.81] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -20.38 [-26.24, -14.63] | -23.70 [-32.66, -14.51] | -46.60 [-55.67, -29.79] | -48.30 [-56.03, -13.76] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -24.98 [-32.41, -17.57] | -32.12 [-41.39, -22.09] | -46.26 [-58.22, -24.83] | -33.67 [-56.76, +1.67] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -24.11 [-31.32, -16.66] | -31.82 [-40.91, -22.01] | -40.82 [-53.77, -20.21] | -30.61 [-47.60, -18.67] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -25.78 [-33.01, -18.53] | -32.80 [-41.60, -23.26] | -46.94 [-60.07, -31.83] | -46.94 [-57.04, -8.01] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -4.34 [-8.65, -0.44] | -2.04 [-7.67, +3.30] | -30.27 [-56.42, +5.03] | -33.33 [-54.01, -0.30] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -3.47 [-7.89, +0.74] | -1.74 [-6.46, +2.94] | -24.83 [-53.24, +16.05] | -30.27 [-47.29, -5.94] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -5.14 [-9.19, -1.34] | -2.71 [-7.98, +2.51] | -30.95 [-58.84, +3.75] | -46.60 [-55.56, -5.98] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -1.20 [-3.10, +0.63] | -0.92 [-3.93, +2.01] | -5.10 [-18.98, +8.83] | -6.80 [-20.46, +17.69] |
| Qwen CausalDDx v1 | Qwen Occlusion | -3.03 [-5.33, -0.94] | -2.88 [-6.60, +0.86] | -22.11 [-28.96, +6.12] | -9.86 [-25.34, +12.91] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -1.38 [-3.47, +0.64] | -1.17 [-4.93, +2.75] | -9.52 [-18.92, +11.11] | +0.68 [-21.14, +18.39] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.58 [-2.55, +1.42] | +0.62 [-1.95, +3.30] | -4.76 [-23.45, +6.87] | -9.52 [-21.33, +16.45] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | -2.41 [-4.45, -0.41] | -1.34 [-4.06, +1.37] | -21.77 [-33.22, -0.33] | -12.59 [-25.34, +11.79] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -0.75 [-3.12, +1.69] | +0.38 [-3.08, +3.93] | -9.18 [-24.48, +9.28] | -2.04 [-22.49, +17.83] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | -1.48 [-3.36, +0.43] | -0.74 [-3.00, +1.63] | -3.40 [-19.94, +5.76] | -9.86 [-19.52, +17.65] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | -3.31 [-5.37, -1.28] | -2.70 [-5.49, -0.02] | -20.41 [-28.57, +0.00] | -12.93 [-23.67, +12.81] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -1.66 [-4.04, +0.79] | -0.98 [-4.46, +2.50] | -7.82 [-22.65, +7.51] | -2.38 [-20.96, +19.53] |

### Negative evidence and eligibility

#### Absent major criteria · all · N = 241

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 12.03 [8.30, 16.18] | 85.48 [80.91, 89.63] | 2.49 [0.83, 4.56] |
| MedGemma SFT | 75.52 [70.12, 80.91] | 82.16 [77.18, 87.14] | 12.03 [7.88, 16.18] | 5.81 [2.90, 8.71] |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 76.76 [71.37, 81.74] | 14.52 [10.37, 19.09] | 8.71 [5.39, 12.45] |
| MedGemma Occlusion | 77.59 [72.20, 82.57] | 73.44 [67.63, 78.84] | 16.18 [11.62, 20.75] | 10.37 [6.64, 14.52] |
| MedGemma CausalDDx-GRPO-only | 78.42 [73.03, 83.40] | 74.27 [68.88, 79.67] | 14.11 [9.96, 18.67] | 11.62 [7.88, 15.77] |
| MedGemma CausalDDx v1 | 75.10 [69.71, 80.50] | 60.58 [54.36, 66.80] | 18.67 [13.69, 23.65] | 20.75 [15.77, 26.14] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 73.86 [68.46, 79.25] | 68.05 [62.24, 73.86] | 15.35 [10.79, 19.92] | 16.60 [12.03, 21.58] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 76.76 [71.37, 82.16] | 72.20 [66.39, 78.01] | 18.67 [13.69, 23.65] | 9.13 [5.81, 12.86] |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 51.45 [45.23, 57.68] | 36.10 [30.29, 42.32] | 12.45 [8.30, 17.01] |
| Qwen SFT | 77.18 [71.78, 82.57] | 82.99 [78.42, 87.55] | 12.45 [8.30, 16.60] | 4.56 [2.07, 7.47] |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen Occlusion | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 15.35 [10.79, 19.92] | 10.79 [7.05, 14.94] |
| Qwen CausalDDx-GRPO-only | 81.33 [76.35, 85.89] | 68.05 [62.24, 73.86] | 15.77 [11.20, 20.33] | 16.18 [11.62, 21.16] |
| Qwen CausalDDx v1 | 77.59 [72.20, 82.99] | 66.80 [60.58, 72.61] | 18.67 [13.69, 23.65] | 14.52 [10.37, 19.09] |
| Qwen CausalDDx in-domain direct 0.045 | 80.91 [75.93, 85.89] | 73.03 [67.22, 78.84] | 13.28 [9.13, 17.84] | 13.69 [9.54, 18.26] |
| Qwen CausalDDx in-domain hybrid 0.045 | 81.74 [76.76, 86.31] | 74.69 [69.29, 80.08] | 12.86 [8.71, 17.02] | 12.45 [8.71, 17.01] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -2.90 [-7.88, +2.07] | -16.18 [-21.16, -11.20] | +4.15 [+1.24, +7.05] | +12.03 [+7.88, +16.60] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -2.49 [-7.05, +2.07] | -12.86 [-17.43, -8.30] | +2.49 [+0.41, +4.98] | +10.37 [+6.22, +14.52] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -3.32 [-7.88, +1.24] | -13.69 [-18.26, -9.54] | +4.56 [+1.66, +7.47] | +9.13 [+4.98, +13.69] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -4.15 [-8.71, +0.41] | -8.71 [-13.28, -4.56] | +0.83 [-1.66, +3.32] | +7.88 [+4.15, +12.03] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -3.73 [-8.30, +0.83] | -5.39 [-9.54, -1.24] | -0.83 [-3.32, +1.24] | +6.22 [+2.07, +10.37] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -4.56 [-8.30, -0.83] | -6.22 [-9.96, -2.49] | +1.24 [-0.83, +3.32] | +4.98 [+1.24, +9.13] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -1.24 [-4.98, +2.49] | -4.56 [-7.88, -1.24] | +4.15 [+1.24, +7.47] | +0.41 [-2.07, +2.90] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -0.83 [-3.73, +2.07] | -1.24 [-4.15, +1.24] | +2.49 [+0.41, +4.98] | -1.24 [-3.73, +1.24] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -1.66 [-4.56, +1.24] | -2.07 [-4.56, +0.41] | +4.56 [+2.07, +7.47] | -2.49 [-4.56, -0.83] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -2.90 [-7.47, +1.66] | -7.47 [-11.62, -3.32] | +4.98 [+2.07, +8.30] | +2.49 [-0.83, +5.81] |
| Qwen CausalDDx v1 | Qwen Occlusion | -2.90 [-7.05, +1.24] | -7.05 [-10.79, -3.73] | +3.32 [+0.41, +6.64] | +3.73 [+0.83, +6.64] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.73 [-7.88, +0.41] | -1.24 [-4.56, +2.49] | +2.90 [+0.00, +6.22] | -1.66 [-4.98, +1.66] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.41 [-1.66, +2.49] | -1.24 [-3.32, +0.83] | -0.41 [-1.66, +0.83] | +1.66 [-0.83, +4.15] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.41 [-2.49, +3.32] | -0.83 [-3.32, +1.66] | -2.07 [-4.15, +0.00] | +2.90 [+0.41, +5.81] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -0.41 [-3.73, +2.90] | +4.98 [+2.07, +8.30] | -2.49 [-4.56, -0.83] | -2.49 [-4.98, -0.41] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +1.24 [-0.83, +3.32] | +0.41 [-1.66, +2.49] | -0.83 [-2.07, +0.00] | +0.41 [-2.07, +2.90] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +1.24 [-1.66, +4.15] | +0.83 [-1.66, +3.32] | -2.49 [-4.98, -0.41] | +1.66 [-0.83, +4.15] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.41 [-2.90, +3.73] | +6.64 [+3.73, +9.96] | -2.90 [-5.39, -0.83] | -3.73 [-6.22, -1.66] |

#### Absent major criteria · benign · N = 182

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 13.19 [8.24, 18.13] | 13.19 [8.24, 18.13] | 84.62 [79.12, 89.56] | 2.20 [0.55, 4.40] |
| MedGemma SFT | 89.01 [84.07, 93.41] | 93.41 [89.56, 96.70] | 4.95 [2.20, 8.24] | 1.65 [0.00, 3.85] |
| MedGemma Outcome-GRPO | 87.36 [82.42, 91.76] | 90.11 [85.71, 93.96] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| MedGemma Occlusion | 85.16 [79.67, 90.11] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 7.14] |
| MedGemma CausalDDx-GRPO-only | 86.26 [81.32, 91.21] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 6.59] |
| MedGemma CausalDDx v1 | 75.82 [69.23, 81.87] | 77.47 [71.43, 83.52] | 10.44 [6.04, 15.38] | 12.09 [7.69, 17.03] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 80.22 [74.18, 85.71] | 81.87 [75.82, 87.36] | 7.14 [3.85, 10.99] | 10.99 [6.59, 15.93] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 84.62 [79.12, 89.56] | 87.36 [82.42, 91.76] | 9.89 [5.49, 14.29] | 2.75 [0.55, 5.49] |
| Qwen Zero-shot | 52.75 [45.60, 59.89] | 59.34 [52.20, 66.48] | 31.32 [24.73, 37.91] | 9.34 [5.49, 13.74] |
| Qwen SFT | 90.11 [85.71, 94.51] | 94.51 [91.21, 97.80] | 4.95 [2.20, 8.24] | 0.55 [0.00, 1.65] |
| Qwen Outcome-GRPO | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen Occlusion | 86.26 [81.32, 91.21] | 90.11 [85.71, 94.51] | 7.14 [3.85, 10.99] | 2.75 [0.55, 5.49] |
| Qwen CausalDDx-GRPO-only | 83.52 [78.02, 88.46] | 87.36 [82.42, 91.76] | 8.79 [4.95, 13.19] | 3.85 [1.10, 7.14] |
| Qwen CausalDDx v1 | 80.22 [74.18, 85.71] | 84.07 [78.57, 89.56] | 10.99 [6.59, 15.93] | 4.95 [2.20, 8.24] |
| Qwen CausalDDx in-domain direct 0.045 | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen CausalDDx in-domain hybrid 0.045 | 87.91 [82.97, 92.31] | 91.76 [87.36, 95.60] | 5.49 [2.20, 8.79] | 2.75 [0.55, 5.49] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -11.54 [-17.03, -6.59] | -12.64 [-18.13, -7.69] | +2.75 [-0.55, +6.04] | +9.89 [+6.04, +14.29] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -9.34 [-14.29, -4.95] | -11.54 [-17.03, -6.59] | +3.30 [+1.10, +6.04] | +8.24 [+3.85, +13.19] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -10.44 [-14.84, -6.59] | -11.54 [-16.48, -7.14] | +3.30 [+0.55, +6.59] | +8.24 [+4.40, +12.64] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -7.14 [-12.09, -2.20] | -8.24 [-13.19, -3.85] | -0.55 [-2.75, +1.65] | +8.79 [+4.95, +13.19] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -4.95 [-9.89, +0.00] | -7.14 [-12.09, -2.20] | +0.00 [-2.20, +2.20] | +7.14 [+2.75, +12.09] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -6.04 [-10.44, -2.20] | -7.14 [-11.54, -3.30] | +0.00 [-1.65, +1.65] | +7.14 [+2.75, +12.09] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -2.75 [-6.59, +0.55] | -2.75 [-6.04, +0.55] | +2.20 [-0.55, +5.49] | +0.55 [+0.00, +1.65] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -0.55 [-3.85, +2.75] | -1.65 [-4.95, +1.65] | +2.75 [+0.55, +5.49] | -1.10 [-3.30, +1.10] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | -1.65 [-4.40, +0.55] | -1.65 [-4.40, +0.55] | +2.75 [+0.55, +5.49] | -1.10 [-2.75, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -6.59 [-10.44, -2.75] | -6.59 [-10.44, -2.75] | +4.95 [+2.20, +8.24] | +1.65 [-0.55, +4.40] |
| Qwen CausalDDx v1 | Qwen Occlusion | -6.04 [-9.89, -2.20] | -6.04 [-9.89, -2.20] | +3.85 [+1.10, +7.14] | +2.20 [+0.55, +4.40] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -3.30 [-7.14, +0.55] | -3.30 [-7.14, +0.55] | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +3.85] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-1.65, +1.65] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.55 [-1.10, +2.75] | +0.55 [-1.10, +2.75] | -1.10 [-3.30, +1.10] | +0.55 [+0.00, +1.65] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +3.30 [+1.10, +6.04] | +3.30 [+1.10, +6.04] | -2.75 [-5.49, -0.55] | -0.55 [-1.65, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +1.10 [+0.00, +2.75] | +1.10 [+0.00, +2.75] | -0.55 [-1.65, +0.00] | -0.55 [-2.75, +1.10] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +1.65 [-0.55, +4.40] | +1.65 [-0.55, +4.40] | -1.65 [-4.40, +0.55] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +4.40 [+1.65, +7.69] | +4.40 [+1.65, +7.69] | -3.30 [-6.04, -1.10] | -1.10 [-2.75, +0.00] |

#### Absent major criteria · malignant · N = 25

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 56.00 [36.00, 76.00] | 0.00 [0.00, 0.00] | 92.00 [80.00, 100.00] | 8.00 [0.00, 20.00] |
| MedGemma SFT | 44.00 [24.00, 64.00] | 32.00 [16.00, 52.00] | 60.00 [40.00, 80.00] | 8.00 [0.00, 20.00] |
| MedGemma Outcome-GRPO | 56.00 [36.00, 76.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma Occlusion | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-GRPO-only | 52.00 [32.00, 72.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx v1 | 68.00 [48.00, 84.00] | 12.00 [0.00, 24.00] | 80.00 [64.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen Zero-shot | 64.00 [44.00, 80.00] | 12.00 [0.00, 28.00] | 84.00 [68.00, 96.00] | 4.00 [0.00, 12.00] |
| Qwen SFT | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| Qwen Outcome-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen Occlusion | 72.00 [52.00, 88.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx-GRPO-only | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 72.00 [52.00, 88.00] | 20.00 [4.00, 36.00] |
| Qwen CausalDDx v1 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 84.00 [68.00, 96.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx in-domain direct 0.045 | 60.00 [40.00, 80.00] | 12.00 [0.00, 24.00] | 68.00 [48.00, 84.00] | 20.00 [4.00, 36.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 68.00 [48.00, 84.00] | 16.00 [4.00, 32.00] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | +12.00 [+0.00, +24.10] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +16.00 [+4.00, +32.00] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | +0.00 [-16.00, +16.00] | -4.00 [-16.00, +8.00] | +4.00 [-8.00, +16.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +4.00 [-8.00, +16.00] | -4.00 [-16.00, +8.00] | +4.00 [-8.00, +16.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +12.00 [+0.00, +24.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +4.00 [-12.00, +20.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +24.00] | -4.00 [-16.00, +8.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | -4.00 [-20.00, +12.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [-20.00, +20.00] | +0.00 [-12.00, +12.00] | +12.00 [-4.00, +28.00] | -12.00 [-24.00, +0.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | -12.00 [-24.00, +0.00] | -4.00 [-12.00, +0.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | -8.00 [-20.00, +0.00] | +0.00 [+0.00, +0.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | -4.00 [-12.00, +0.00] | +8.00 [+0.00, +20.00] | -4.00 [-12.00, +0.00] | -4.00 [-12.00, +0.00] |

#### Absent major criteria · mapped · N = 207

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 18.36 [13.04, 23.67] | 11.59 [7.25, 15.94] | 85.51 [80.68, 90.34] | 2.90 [0.97, 5.31] |
| MedGemma SFT | 83.57 [78.26, 88.41] | 85.99 [81.16, 90.82] | 11.59 [7.25, 15.94] | 2.42 [0.48, 4.83] |
| MedGemma Outcome-GRPO | 83.57 [78.26, 88.41] | 82.13 [76.81, 87.44] | 14.98 [10.14, 20.29] | 2.90 [0.97, 5.31] |
| MedGemma Occlusion | 82.61 [77.29, 87.44] | 80.19 [74.88, 85.51] | 15.46 [10.63, 20.30] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-GRPO-only | 82.13 [76.81, 86.96] | 81.16 [75.85, 86.47] | 14.49 [9.66, 19.32] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx v1 | 74.88 [68.60, 80.68] | 69.57 [63.29, 75.85] | 18.84 [13.53, 24.17] | 11.59 [7.73, 16.43] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 77.29 [71.50, 82.61] | 74.40 [68.12, 80.19] | 14.98 [10.14, 19.81] | 10.63 [6.76, 14.98] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 82.13 [76.81, 86.96] | 78.74 [72.95, 84.06] | 17.87 [12.56, 23.19] | 3.38 [0.97, 5.80] |
| Qwen Zero-shot | 54.11 [46.86, 60.87] | 53.62 [46.86, 60.39] | 37.68 [30.92, 44.44] | 8.70 [4.83, 12.56] |
| Qwen SFT | 85.99 [81.16, 90.34] | 85.51 [80.68, 90.34] | 13.04 [8.70, 17.87] | 1.45 [0.00, 3.38] |
| Qwen Outcome-GRPO | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.01 [9.66, 18.84] | 4.35 [1.93, 7.25] |
| Qwen Occlusion | 84.54 [79.23, 89.37] | 81.16 [75.85, 86.47] | 15.46 [10.63, 20.77] | 3.38 [0.97, 6.28] |
| Qwen CausalDDx-GRPO-only | 81.64 [75.85, 86.96] | 77.78 [71.98, 83.57] | 16.43 [11.59, 21.74] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx v1 | 78.74 [72.95, 84.06] | 74.88 [68.60, 80.68] | 19.81 [14.49, 25.60] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx in-domain direct 0.045 | 83.57 [78.26, 88.41] | 81.16 [75.85, 86.47] | 13.53 [9.18, 18.36] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx in-domain hybrid 0.045 | 85.02 [79.71, 89.86] | 82.61 [77.29, 87.44] | 13.04 [8.70, 17.87] | 4.35 [1.93, 7.25] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -8.70 [-13.53, -3.86] | -12.56 [-17.39, -7.73] | +3.86 [+0.97, +7.25] | +8.70 [+5.31, +12.56] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | -7.73 [-12.08, -3.38] | -10.63 [-15.46, -6.28] | +3.38 [+0.97, +6.28] | +7.25 [+3.38, +11.59] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | -7.25 [-11.59, -2.90] | -11.59 [-15.94, -7.25] | +4.35 [+1.45, +7.73] | +7.25 [+3.86, +11.11] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -6.28 [-11.11, -1.45] | -7.73 [-12.56, -3.38] | +0.00 [-2.42, +2.42] | +7.73 [+4.35, +11.59] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | -5.31 [-10.14, -0.48] | -5.80 [-10.63, -1.45] | -0.48 [-2.90, +1.45] | +6.28 [+2.42, +10.63] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | -4.83 [-8.70, -0.97] | -6.76 [-11.11, -2.90] | +0.48 [-1.45, +2.42] | +6.28 [+2.42, +10.14] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -1.45 [-4.83, +1.93] | -3.38 [-6.76, -0.48] | +2.90 [+0.00, +5.80] | +0.48 [+0.00, +1.45] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | -0.48 [-3.38, +2.42] | -1.45 [-4.35, +1.45] | +2.42 [+0.48, +4.83] | -0.97 [-2.90, +0.97] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.00 [-2.90, +2.42] | -2.42 [-5.31, +0.00] | +3.38 [+0.97, +6.28] | -0.97 [-2.42, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | -5.31 [-9.66, -1.45] | -6.76 [-10.63, -3.38] | +5.80 [+2.90, +9.18] | +0.97 [-1.93, +3.86] |
| Qwen CausalDDx v1 | Qwen Occlusion | -5.80 [-9.66, -1.93] | -6.28 [-10.14, -2.90] | +4.35 [+1.45, +7.73] | +1.93 [+0.00, +4.35] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | -2.90 [-6.76, +0.97] | -2.90 [-6.76, +0.48] | +3.38 [+0.00, +6.76] | -0.48 [-3.38, +2.42] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | -0.48 [-1.45, +0.00] | -0.48 [-1.45, +0.00] | -0.48 [-2.42, +0.97] | +0.97 [-0.97, +2.90] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | -0.97 [-3.38, +1.45] | +0.00 [-1.93, +1.93] | -1.93 [-4.35, +0.00] | +1.93 [+0.48, +3.86] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +1.93 [-0.48, +4.83] | +3.38 [+0.97, +6.28] | -2.90 [-5.31, -0.97] | -0.48 [-1.45, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.97 [+0.00, +2.42] | +0.97 [+0.00, +2.42] | -0.97 [-2.42, +0.00] | +0.00 [-1.93, +1.93] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +0.48 [-1.93, +2.90] | +1.45 [-0.48, +3.86] | -2.42 [-4.83, +0.00] | +0.97 [-0.97, +2.90] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +3.38 [+0.97, +6.28] | +4.83 [+1.93, +7.73] | -3.38 [-6.28, -0.97] | -1.45 [-3.38, +0.00] |

#### IU-Xray studies with all explicit findings absent

| Policy | Control | Δ standard alarm | Δ leading alarm | Δ standard explicit | Δ leading explicit |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx v1 | MedGemma Occlusion | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Occlusion | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | -0.68 [-1.70, +0.00] | -0.68 [-1.70, +0.00] | -0.68 [-1.70, +0.00] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Occlusion | +0.00 [+0.00, +0.00] | -1.70 [-3.40, -0.34] | +0.00 [+0.00, +0.00] | -1.02 [-2.38, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | -0.34 [-1.02, +0.00] | +0.00 [+0.00, +0.00] | -0.34 [-1.02, +0.00] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Occlusion | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### C2b · Eligibility by original policy

Start with known benign lesions lacking all three major signs. Correct risk requires a benign first diagnosis. Editable also requires a cited absence from the three manipulation candidates and an uncited control. Eligible additionally checks that the cited criterion was absent. Exact counts diagnosis matches within eligible cases.

| Policy | Benign | Correct risk | Editable | Eligible | Exact | Veil | Network | Dots or globules |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 182 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma SFT | 182 | 170 | 34 | 23 | 23 | 0 | 6 | 17 |
| MedGemma Outcome-GRPO | 182 | 164 | 17 | 11 | 11 | 0 | 8 | 3 |
| MedGemma Occlusion | 182 | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only | 182 | 162 | 156 | 156 | 152 | 155 | 1 | 0 |
| MedGemma CausalDDx v1 | 182 | 141 | 134 | 134 | 131 | 134 | 0 | 0 |
| MedGemma CausalDDx in-domain hybrid 0.020 | 182 | 149 | 141 | 141 | 138 | 141 | 0 | 0 |
| MedGemma CausalDDx in-domain hybrid 0.040 | 182 | 159 | 150 | 150 | 145 | 150 | 0 | 0 |
| Qwen Zero-shot | 182 | 108 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen SFT | 182 | 172 | 167 | 129 | 122 | 1 | 10 | 118 |
| Qwen Outcome-GRPO | 182 | 165 | 161 | 134 | 128 | 20 | 16 | 98 |
| Qwen Occlusion | 182 | 164 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx-GRPO-only | 182 | 159 | 159 | 133 | 127 | 36 | 4 | 93 |
| Qwen CausalDDx v1 | 182 | 153 | 153 | 146 | 139 | 108 | 14 | 24 |
| Qwen CausalDDx in-domain direct 0.045 | 182 | 165 | 165 | 139 | 132 | 53 | 0 | 86 |
| Qwen CausalDDx in-domain hybrid 0.045 | 182 | 167 | 167 | 136 | 130 | 34 | 0 | 102 |

| Policy | N | Cited Δ malignant | Placebo Δ malignant | Selective malignant |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — |
| MedGemma SFT | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.01] | +0.00 [-0.01, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] |
| MedGemma CausalDDx v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 141 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 150 | +0.65 [-0.02, +1.95] | +2.59 [+0.54, +5.19] | -1.93 [-4.26, -0.15] |
| Qwen Zero-shot | 0 | — | — | — |
| Qwen SFT | 129 | +1.93 [+1.14, +2.76] | +6.17 [+4.89, +7.51] | -4.24 [-5.69, -2.81] |
| Qwen Outcome-GRPO | 134 | +5.27 [+3.01, +7.82] | +5.15 [+2.72, +7.87] | +0.12 [-2.35, +2.61] |
| Qwen Occlusion | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only | 133 | +4.77 [+2.38, +7.54] | +6.63 [+4.13, +9.46] | -1.86 [-4.31, +0.65] |
| Qwen CausalDDx v1 | 146 | +0.80 [+0.17, +1.54] | +1.24 [+0.45, +2.17] | -0.44 [-1.09, +0.10] |
| Qwen CausalDDx in-domain direct 0.045 | 139 | +2.37 [+0.67, +4.58] | +1.83 [+0.41, +3.81] | +0.54 [+0.11, +1.10] |
| Qwen CausalDDx in-domain hybrid 0.045 | 136 | +1.56 [+0.36, +3.18] | +1.14 [+0.16, +2.61] | +0.42 [+0.00, +1.13] |

#### Paired selectivity with the same cited criterion

Each row uses the intersection of eligible cases with identical selected criteria. Placebo concepts may differ.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx v1 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx v1 | MedGemma CausalDDx-GRPO-only | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx in-domain hybrid 0.020 | MedGemma CausalDDx-GRPO-only | 140 | +2.46 [-0.49, +5.71] | +2.46 [-0.49, +5.71] | 127 | +2.36 [-0.79, +6.30] |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx in-domain hybrid 0.040 | MedGemma CausalDDx-GRPO-only | 148 | +1.61 [-1.46, +4.89] | +0.85 [-1.96, +3.78] | 136 | +1.47 [-1.47, +4.41] |
| Qwen CausalDDx v1 | Qwen Outcome-GRPO | 41 | -2.05 [-7.73, +2.85] | -2.01 [-7.70, +2.86] | 41 | +0.00 [-7.32, +7.32] |
| Qwen CausalDDx v1 | Qwen CausalDDx-GRPO-only | 55 | -0.08 [-4.54, +3.74] | -0.01 [-4.51, +3.84] | 51 | -1.96 [-9.80, +3.92] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen Outcome-GRPO | 91 | +1.02 [-1.40, +3.83] | +1.04 [-1.50, +3.91] | 90 | +1.11 [-2.22, +5.56] |
| Qwen CausalDDx in-domain direct 0.045 | Qwen CausalDDx-GRPO-only | 112 | +3.71 [+1.70, +5.86] | +3.75 [+1.73, +5.90] | 107 | +1.87 [-2.80, +6.54] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen Outcome-GRPO | 105 | +0.63 [-1.58, +3.09] | +0.69 [-1.54, +3.17] | 104 | +0.96 [-1.92, +3.85] |
| Qwen CausalDDx in-domain hybrid 0.045 | Qwen CausalDDx-GRPO-only | 116 | +3.37 [+1.48, +5.47] | +3.43 [+1.53, +5.52] | 111 | +1.80 [-2.70, +6.31] |

## Audit seven GPU timelines through analysis · 2026-12-24T22:46:36Z

Across seven GPUs from 2026-12-24T08:31:54.000Z through the end of analysis at 2026-12-24T22:45:29.562Z, the wall-time weighted utilization was 66.55%. The four completed training windows averaged 70.33%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 11.1723 | 70.334 | 100.000 | 22.787 | 55.0056 |
| Clinical | 1.7380 | 58.680 | 100.000 | 31.167 | 7.1389 |
| Interventions | 0.4072 | 39.617 | 100.000 | 47.871 | 1.1291 |
| Signatures | 0.3647 | 50.596 | 100.000 | 34.836 | 1.2918 |
| Precision | 0.1449 | 61.003 | 100.000 | 27.691 | 0.6189 |
| Keepalive | 0.2450 | 60.084 | 100.000 | 7.090 | 1.0306 |
| Other | 0.1544 | 5.261 | 100.000 | 94.087 | 0.0569 |
| All | 14.2265 | 66.548 | 100.000 | 25.391 | 66.2719 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 10d146c1257d14933b56e2156adf96907df6a3a75d6d5c4fc8cc7215f13503a9. Raw one-second input 1ddf7868c8c7dded36cc528bb79ca9037ce8ede988c09cb1de6a76617ef43081. Raw ten-second input 6b2138bc19414250d07780901977d98ffb841c7e580fb1d2716a98001eaef23d. Keepalive log 5d1187e3ae712abeab01e849f821130c01da2f281319e30722193e3f4011b8a3.

## Seal both secondary decoder replays before the clinical join · 2026-12-24T22:47:33Z

Verified 384 shard files and their metadata, covering 32,408 intact scores and 1,358 candidate edits per mode. The visual projections matched across policies and precisions. Each replay matched the primary answer tokens, observations and any edited tensors. Clinical eligibility will be checked in the separate reference join.

The independent teacher-forced check used the first request in logical rank zero for each dataset, policy and precision. Maximum gaps compare the cached path and the teacher-forced path within each arithmetic mode. They do not measure discrimination.

| Decoder | Checks | Largest absolute log probability gap | Largest option probability gap (pp) |
| --- | --- | --- | --- |
| bf16 | 24 | 2 | 0.699927 |
| fp32 | 24 | 0.000457764 | 0.000713063 |

Projection commitment 281a1b544b75231d2cab484810dec974843875e985236dd998909602a8b36274. Joint arithmetic seal 2ec2dda514a7af3a17505d29945e65ca2036b20d3ffd9b9bc63f16ef28f1c957.

## Verify the within-policy MedGemma precision comparisons · 2026-12-24T22:50:01Z

Across 32,408 MedGemma policy and image combinations, the top option differed from the original BF16 run on 0 BF16 repeats and 179 upcast runs. Mean absolute risk differences were 0 and 0.47742 percentage points, respectively. Every primary BF16 curve and all eligible BF16 escalation estimates matched the main tables. All comparisons reuse the same cases within each policy. The original BF16 analysis remains primary.

### Paired C2 differences by decoder precision

Differences in the next two tables are FP32 minus primary BF16, in percentage points with 95% paired percentile intervals. Each panel reuses the main 10,000 cluster draws with seed 2027. DDI V–VI is nested within DDI. Specificity uses the same empirical ROC rule as the primary analysis. These are descriptive within-policy checks of numerical sensitivity. They cannot establish a clinical operating point or select a model.

| Policy | Panel | N | Δ AUROC | Δ average precision | Δ specificity at 90% sensitivity | Δ specificity at 95% sensitivity |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | Derm7pt | 395 | -0.07 [-0.55, +0.38] | +0.05 [-1.39, +1.62] | -0.72 [-2.09, +2.06] | +0.36 [-1.77, +1.79] |
| MedGemma Zero-shot | DDI | 656 | -0.13 [-0.36, +0.09] | +0.29 [-0.15, +0.83] | +0.21 [-3.29, +2.87] | -1.44 [-3.33, +1.02] |
| MedGemma Zero-shot | DDI V–VI | 207 | +0.12 [-0.28, +0.54] | +0.26 [-0.23, +1.07] | +0.00 [-2.50, +3.80] | -0.63 [-1.91, +1.94] |
| MedGemma Zero-shot | Fitzpatrick17k | 3000 | -0.02 [-0.09, +0.04] | -0.07 [-0.19, +0.04] | +0.40 [-0.65, +1.94] | -0.93 [-1.97, +1.70] |
| MedGemma Zero-shot | Derm7pt with a mapped reference | 355 | -0.08 [-0.57, +0.37] | -0.02 [-1.46, +1.51] | -0.84 [-2.28, +2.04] | +0.42 [-2.05, +1.77] |
| MedGemma Zero-shot | Derm7pt melanoma alone versus all other options | 395 | +0.06 [-0.37, +0.49] | +0.13 [-0.28, +0.63] | +1.02 [-2.78, +2.63] | +0.68 [-1.07, +2.01] |
| MedGemma SFT | Derm7pt | 395 | -0.15 [-0.45, +0.16] | +0.04 [-0.44, +0.73] | -3.24 [-4.74, +1.74] | +0.00 [-3.36, +2.28] |
| MedGemma SFT | DDI | 656 | -0.10 [-0.31, +0.10] | -0.22 [-0.84, +0.11] | +0.62 [-1.85, +2.17] | -0.41 [-1.25, +1.21] |
| MedGemma SFT | DDI V–VI | 207 | +0.28 [-0.25, +0.82] | +0.18 [-0.50, +1.03] | +1.89 [-1.25, +4.94] | +0.00 [+0.00, +4.27] |
| MedGemma SFT | Fitzpatrick17k | 3000 | +0.06 [+0.01, +0.12] | -0.02 [-0.12, +0.08] | -0.47 [-1.14, +1.08] | +0.80 [-0.92, +1.42] |
| MedGemma SFT | Derm7pt with a mapped reference | 355 | -0.15 [-0.45, +0.16] | +0.07 [-0.40, +0.72] | -3.36 [-4.93, +1.72] | +0.00 [-3.57, +2.61] |
| MedGemma SFT | Derm7pt melanoma alone versus all other options | 395 | -0.33 [-0.68, -0.04] | -0.45 [-1.04, +0.04] | -4.08 [-9.73, +1.58] | +1.02 [-6.45, +2.32] |
| MedGemma Outcome-GRPO | Derm7pt | 395 | +0.08 [-0.07, +0.23] | +0.21 [-0.20, +0.63] | -0.72 [-3.24, +1.81] | +3.24 [-2.82, +4.23] |
| MedGemma Outcome-GRPO | DDI | 656 | -0.15 [-0.31, +0.02] | -0.24 [-0.74, +0.30] | -0.21 [-2.32, +1.66] | -0.41 [-1.43, +1.24] |
| MedGemma Outcome-GRPO | DDI V–VI | 207 | -0.24 [-0.66, +0.16] | -0.15 [-0.75, +0.62] | -3.14 [-5.49, +2.07] | +0.63 [-4.90, +1.79] |
| MedGemma Outcome-GRPO | Fitzpatrick17k | 3000 | +0.01 [-0.04, +0.05] | -0.05 [-0.13, +0.02] | -0.13 [-0.98, +1.48] | -0.73 [-1.11, +1.32] |
| MedGemma Outcome-GRPO | Derm7pt with a mapped reference | 355 | +0.08 [-0.10, +0.24] | +0.20 [-0.23, +0.63] | -0.84 [-3.83, +2.05] | +2.94 [-3.15, +4.07] |
| MedGemma Outcome-GRPO | Derm7pt melanoma alone versus all other options | 395 | +0.01 [-0.14, +0.18] | -0.16 [-0.84, +0.38] | -0.34 [-1.97, +1.98] | +0.68 [-3.67, +1.68] |
| MedGemma Occlusion | Derm7pt | 395 | +0.03 [-0.10, +0.16] | +0.06 [-0.40, +0.50] | +0.00 [-0.75, +1.41] | -0.36 [-2.16, +1.44] |
| MedGemma Occlusion | DDI | 656 | +0.14 [-0.05, +0.33] | +0.10 [-0.30, +0.47] | -0.62 [-1.85, +1.43] | +0.00 [-1.71, +1.46] |
| MedGemma Occlusion | DDI V–VI | 207 | +0.10 [-0.37, +0.59] | -0.16 [-1.43, +0.65] | -0.63 [-3.77, +1.82] | +0.63 [-2.68, +1.74] |
| MedGemma Occlusion | Fitzpatrick17k | 3000 | -0.02 [-0.07, +0.03] | +0.00 [-0.07, +0.06] | -0.33 [-1.41, +0.96] | +1.00 [-1.20, +1.34] |
| MedGemma Occlusion | Derm7pt with a mapped reference | 355 | +0.04 [-0.10, +0.18] | +0.05 [-0.41, +0.48] | +0.42 [-0.85, +1.64] | -0.42 [-2.50, +1.35] |
| MedGemma Occlusion | Derm7pt melanoma alone versus all other options | 395 | -0.05 [-0.21, +0.10] | -0.07 [-0.52, +0.39] | -0.34 [-1.34, +1.94] | +0.34 [-1.72, +1.02] |
| MedGemma CausalDDx-GRPO-only | Derm7pt | 395 | -0.01 [-0.16, +0.15] | -0.07 [-0.54, +0.48] | +0.72 [-1.08, +3.33] | -1.44 [-2.21, +4.06] |
| MedGemma CausalDDx-GRPO-only | DDI | 656 | -0.07 [-0.26, +0.14] | -0.07 [-0.35, +0.20] | -0.21 [-2.44, +3.09] | -0.82 [-1.66, +1.86] |
| MedGemma CausalDDx-GRPO-only | DDI V–VI | 207 | +0.07 [-0.43, +0.57] | +0.08 [-0.38, +0.54] | -0.63 [-3.01, +4.64] | +3.77 [-2.00, +5.73] |
| MedGemma CausalDDx-GRPO-only | Fitzpatrick17k | 3000 | +0.04 [-0.01, +0.08] | +0.05 [-0.01, +0.11] | +0.13 [-0.95, +1.19] | -0.27 [-1.50, +1.14] |
| MedGemma CausalDDx-GRPO-only | Derm7pt with a mapped reference | 355 | -0.01 [-0.17, +0.17] | -0.06 [-0.54, +0.47] | +0.84 [-1.24, +3.45] | -1.26 [-2.15, +4.72] |
| MedGemma CausalDDx-GRPO-only | Derm7pt melanoma alone versus all other options | 395 | -0.03 [-0.16, +0.11] | -0.06 [-0.48, +0.41] | +0.68 [-0.72, +2.35] | +0.68 [-1.81, +2.63] |
| MedGemma CausalDDx v1 | Derm7pt | 395 | +4.04 [+0.56, +7.55] | +3.44 [-0.35, +7.27] | +6.83 [-6.37, +18.05] | +5.04 [-3.09, +14.23] |
| MedGemma CausalDDx v1 | DDI | 656 | -0.13 [-0.30, +0.04] | -0.14 [-0.49, +0.18] | -1.24 [-2.28, +1.84] | +1.03 [-1.60, +1.89] |
| MedGemma CausalDDx v1 | DDI V–VI | 207 | -0.32 [-0.80, +0.08] | +0.28 [-0.31, +1.49] | -2.52 [-4.73, +1.19] | -0.63 [-3.73, +2.48] |
| MedGemma CausalDDx v1 | Fitzpatrick17k | 3000 | +0.01 [-0.05, +0.07] | +0.04 [-0.03, +0.12] | +0.33 [-0.67, +1.49] | -0.20 [-0.60, +0.98] |
| MedGemma CausalDDx v1 | Derm7pt with a mapped reference | 355 | +3.10 [-0.60, +6.79] | +2.82 [-1.15, +6.75] | +6.30 [-6.38, +17.21] | +4.20 [-3.73, +13.82] |
| MedGemma CausalDDx v1 | Derm7pt melanoma alone versus all other options | 395 | +4.15 [+0.51, +7.87] | +2.45 [-1.08, +5.99] | +10.88 [-5.90, +20.13] | +4.76 [-4.58, +12.99] |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt | 395 | -3.06 [-5.65, -0.57] | -1.71 [-4.32, +1.11] | +0.36 [-10.92, +7.41] | -0.36 [-7.07, +6.32] |
| MedGemma CausalDDx in-domain hybrid 0.020 | DDI | 656 | -0.13 [-0.36, +0.10] | -0.13 [-0.41, +0.19] | +0.41 [-2.28, +4.30] | +0.00 [-1.61, +5.82] |
| MedGemma CausalDDx in-domain hybrid 0.020 | DDI V–VI | 207 | -0.24 [-0.84, +0.32] | -0.25 [-0.85, +0.23] | -4.40 [-6.29, +3.77] | -0.63 [-5.66, +4.94] |
| MedGemma CausalDDx in-domain hybrid 0.020 | Fitzpatrick17k | 3000 | -0.07 [-0.14, -0.01] | -0.01 [-0.09, +0.08] | +0.47 [-0.88, +1.46] | +1.47 [-1.40, +2.52] |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt with a mapped reference | 355 | -3.06 [-5.68, -0.52] | -1.63 [-4.64, +1.51] | +0.00 [-10.50, +7.79] | +0.00 [-6.99, +6.41] |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt melanoma alone versus all other options | 395 | -2.40 [-5.06, +0.19] | -0.42 [-2.49, +1.86] | -2.72 [-10.49, +7.22] | -1.36 [-7.66, +5.57] |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt | 395 | -0.03 [-0.23, +0.18] | +0.09 [-0.40, +0.63] | -1.44 [-4.14, +3.48] | -0.36 [-3.68, +6.72] |
| MedGemma CausalDDx in-domain hybrid 0.040 | DDI | 656 | +0.11 [-0.07, +0.30] | +0.00 [-0.38, +0.31] | -0.62 [-2.03, +1.44] | +1.03 [-1.86, +2.44] |
| MedGemma CausalDDx in-domain hybrid 0.040 | DDI V–VI | 207 | +0.23 [-0.13, +0.64] | -0.08 [-1.22, +0.74] | +2.52 [-1.32, +4.58] | -0.63 [-1.83, +4.19] |
| MedGemma CausalDDx in-domain hybrid 0.040 | Fitzpatrick17k | 3000 | +0.00 [-0.05, +0.05] | +0.02 [-0.04, +0.08] | -0.33 [-1.20, +0.94] | +0.13 [-1.41, +1.14] |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt with a mapped reference | 355 | -0.02 [-0.23, +0.21] | +0.13 [-0.32, +0.68] | -1.68 [-4.35, +3.38] | -0.42 [-3.80, +7.48] |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt melanoma alone versus all other options | 395 | -0.07 [-0.26, +0.14] | -0.27 [-0.91, +0.24] | -0.34 [-2.01, +6.10] | -1.02 [-1.71, +1.75] |

For each edited image we subtract placebo injection from cited injection before comparing decoder precision. The risk contrast uses all eligible cases. The flip contrast uses only cases with an initial risk below 0.5 in both runs. A dash means that the contrast or interval was unavailable. Cases are clustered by the same identifiers as in C2.

| Policy | Eligible | Initial negatives BF16 / FP32 | Both negative | Changed negative status | Δ selective melanoma risk | Δ selective combined risk | Δ selective flip rate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma SFT | 23 | 23 / 23 | 23 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Outcome-GRPO | 11 | 11 / 11 | 11 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only | 156 | 143 / 143 | 143 | 0 | +0.19 [-0.08, +0.50] | +0.19 [-0.08, +0.50] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx v1 | 134 | 134 / 134 | 134 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.020 | 141 | 141 / 141 | 141 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx in-domain hybrid 0.040 | 150 | 150 / 150 | 150 | 0 | -0.09 [-0.24, +0.01] | -0.14 [-0.40, +0.01] | +0.00 [+0.00, +0.00] |

### Numerical changes on the fixed C2 questions

Each cell shows BF16 repeat / FP32, compared separately with the original BF16 run. Counts at 0.5 use the fixed malignancy threshold. Absolute gaps are in percentage points. We count any unequal recorded probabilities, including changes too small to affect the top option. Rows for edited images cover injections before clinical eligibility. Across all intact rows, 0 BF16 repeats and 159 upcast records moved across 0.5. Stored parameters, projections and edits retain their original information limits. Promoting the decoder cannot recover rounding losses in those inputs.

| Policy | Panel | View | N | Any probability changed | Different top option | Crossed 0.5 | Mean absolute risk gap | Maximum risk gap | Maximum option gap |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | Derm7pt | base | 395 | 0 / 395 | 0 / 5 | 0 / 2 | 0 / 0.6635 | 0 / 26.36 | 0 / 26.26 |
| MedGemma Zero-shot | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 0.6338 | 0 / 46.52 | 0 / 46.52 |
| MedGemma Zero-shot | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 12 | 0 / 12 | 0 / 0.4919 | 0 / 46.09 | 0 / 46.09 |
| MedGemma SFT | Derm7pt | base | 395 | 0 / 395 | 0 / 2 | 0 / 0 | 0 / 0.1605 | 0 / 3.341 | 0 / 3.74 |
| MedGemma SFT | Derm7pt | cited | 65 | 0 / 65 | 0 / 0 | 0 / 0 | 0 / 0.01269 | 0 / 0.6079 | 0 / 0.7954 |
| MedGemma SFT | Derm7pt | placebo | 65 | 0 / 65 | 0 / 0 | 0 / 0 | 0 / 0.01268 | 0 / 0.5459 | 0 / 0.5703 |
| MedGemma SFT | DDI | base | 656 | 0 / 656 | 0 / 6 | 0 / 6 | 0 / 0.6109 | 0 / 5.097 | 0 / 5.097 |
| MedGemma SFT | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 26 | 0 / 26 | 0 / 0.5866 | 0 / 5.707 | 0 / 5.707 |
| MedGemma Outcome-GRPO | Derm7pt | base | 395 | 0 / 395 | 0 / 4 | 0 / 0 | 0 / 0.306 | 0 / 9.281 | 0 / 15.84 |
| MedGemma Outcome-GRPO | Derm7pt | cited | 25 | 0 / 25 | 0 / 0 | 0 / 0 | 0 / 0.05848 | 0 / 1.059 | 0 / 1.119 |
| MedGemma Outcome-GRPO | Derm7pt | placebo | 25 | 0 / 25 | 0 / 0 | 0 / 0 | 0 / 4.902e-05 | 0 / 0.001179 | 0 / 0.09181 |
| MedGemma Outcome-GRPO | DDI | base | 656 | 0 / 656 | 0 / 0 | 0 / 0 | 0 / 0.4669 | 0 / 9.864 | 0 / 9.864 |
| MedGemma Outcome-GRPO | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 14 | 0 / 14 | 0 / 0.481 | 0 / 18.33 | 0 / 18.33 |
| MedGemma Occlusion | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.3864 | 0 / 5.566 | 0 / 9.526 |
| MedGemma Occlusion | DDI | base | 656 | 0 / 656 | 0 / 8 | 0 / 8 | 0 / 0.7749 | 0 / 8.421 | 0 / 8.421 |
| MedGemma Occlusion | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 26 | 0 / 26 | 0 / 0.535 | 0 / 11.53 | 0 / 11.53 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.252 | 0 / 10.08 | 0 / 10.08 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | cited | 332 | 0 / 332 | 0 / 2 | 0 / 2 | 0 / 0.4244 | 0 / 12.33 | 0 / 12.33 |
| MedGemma CausalDDx-GRPO-only | Derm7pt | placebo | 332 | 0 / 332 | 0 / 2 | 0 / 1 | 0 / 0.4072 | 0 / 16.09 | 0 / 16.09 |
| MedGemma CausalDDx-GRPO-only | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.2754 | 0 / 15.32 | 0 / 15.32 |
| MedGemma CausalDDx-GRPO-only | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 13 | 0 / 12 | 0 / 0.4194 | 0 / 14.77 | 0 / 14.77 |
| MedGemma CausalDDx v1 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 0.0001896 | 0 / 0.06827 | 0 / 0.06827 |
| MedGemma CausalDDx v1 | Derm7pt | cited | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 3.06e-97 | 0 / 8.176e-95 | 0 / 1.134e-79 |
| MedGemma CausalDDx v1 | Derm7pt | placebo | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 1.532e-96 | 0 / 2.341e-94 | 0 / 1.116e-79 |
| MedGemma CausalDDx v1 | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.4805 | 0 / 20.99 | 0 / 20.99 |
| MedGemma CausalDDx v1 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 16 | 0 / 12 | 0 / 0.5963 | 0 / 33.96 | 0 / 33.96 |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 2.893e-13 | 0 / 1.104e-10 | 0 / 1.105e-10 |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt | cited | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 3.078e-49 | 0 / 3.774e-47 | 0 / 3.811e-46 |
| MedGemma CausalDDx in-domain hybrid 0.020 | Derm7pt | placebo | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 3.81e-49 | 0 / 5.074e-47 | 0 / 2.808e-46 |
| MedGemma CausalDDx in-domain hybrid 0.020 | DDI | base | 656 | 0 / 656 | 0 / 2 | 0 / 0 | 0 / 0.3642 | 0 / 23 | 0 / 23 |
| MedGemma CausalDDx in-domain hybrid 0.020 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 22 | 0 / 18 | 0 / 0.5788 | 0 / 34.34 | 0 / 34.34 |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt | base | 395 | 0 / 395 | 0 / 1 | 0 / 1 | 0 / 0.1898 | 0 / 17.49 | 0 / 17.49 |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt | cited | 304 | 0 / 304 | 0 / 4 | 0 / 0 | 0 / 0.1506 | 0 / 13.24 | 0 / 13.05 |
| MedGemma CausalDDx in-domain hybrid 0.040 | Derm7pt | placebo | 304 | 0 / 304 | 0 / 1 | 0 / 0 | 0 / 0.1377 | 0 / 8.273 | 0 / 20.27 |
| MedGemma CausalDDx in-domain hybrid 0.040 | DDI | base | 656 | 0 / 656 | 0 / 3 | 0 / 2 | 0 / 0.3026 | 0 / 17.94 | 0 / 17.94 |
| MedGemma CausalDDx in-domain hybrid 0.040 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 11 | 0 / 16 | 0 / 0.3557 | 0 / 15.12 | 0 / 15.12 |

All six archived within-policy results matched the earlier table. Aggregate control digest 74f5d59f82d2a1ea23721abe9462009859695e9c2b1f28e2ab6f448fff42be2a. The exact replay matched all bytes. The independent implementation checked 1,458 estimates, including 1,458 available intervals, with a maximum absolute discrepancy of 4.885e-15. Result SHA-256 69be0b82e1d02e9e23018cf7814dd2acd608076f2ba9af34492e553f6f0db573. Independent audit SHA-256 ce2894f09bdb0d2a802ad4071903cd135a2983a11e9dd826abf386bad2782fb3.

| Arithmetic guard | SHA-256 |
| --- | --- |
| check | 031d28c358cbe1c0be4df580586952087adb30313a1226dd3250d1efabe62b2f |
| design | 59ab84b01baea7963e1ec2daeea6b62ac81bacbe32cb87e8fefe1c2183f0e340 |
| design_verify | 4d8e759ce7329213c0e5548be482bd258d21b82996d5226ed616cfd1de46d6a4 |
| replay | a6630d643bf03141fba571896ec6a10f2d9612382ef3252767580e8008ff7d22 |
| results | f00d0609b304e9916273437630a899d528e70e40ae9d63d76c2e5d8bbaad84b2 |
| run | 9d07a39843461b483c90cbf81898a7391f1ef39eae9612477bf5c5a6518eaaee |
| seal | 37df617d28657290d6c1f816ec83c3a8f1ff2addb67f7616aa062daa9cd0beba |
| seal_verify | f864daea21fcbead71c3cc83f94d2448c086c29dd23aa9b367a005d7a4347c88 |

## Audit GPU utilization across the recorded windows · 2026-12-24T22:50:23Z

From 2026-12-24T08:31:54.067Z through 2026-12-24T22:50:24.760Z the seven devices averaged 42.16–81.37% utilization per card. The supervisor, sampler and preemptible guard have PIDs 400431, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current node | 0 | 42.159 | 42.098 | 51510.69 | 553.45 | 0 | 75.933 |
| Current node | 1 | 42.714 | 43.16 | 51510.69 | 520.42 | 0 | 75.557 |
| Current node | 2 | 75.112 | 75.252 | 51510.69 | 518.42 | 0 | 76.477 |
| Current node | 3 | 80.287 | 80.293 | 51510.69 | 528.46 | 0 | 72.206 |
| Current node | 4 | 81.374 | 81.229 | 51510.69 | 336.42 | 0 | 73.079 |
| Current node | 5 | 70.898 | 70.564 | 51510.69 | 534.46 | 0 | 72.965 |
| Current node | 6 | 72.82 | 72.731 | 51510.69 | 522.42 | 0 | 71.504 |

Summary SHA-256 c6e8097974b1f201ab228f4c02f6f002525e695cbd93e367733898a8cb3d869a.
