# TASK-027 · Audit details

CausalDDx-GRPO-only (full outcome + finding-mediated process RL without counterfactual visual binding `L_CF-bind`).

## Register both policies and their comparisons · 2026-12-24T22:52:01Z

The locked training stream contains 19,200 prompt occurrences, eight responses each. The requested 600 updates use seed 2027, learning rate 0.000005, KL coefficient 0.02 and no flip reward. MedGemma uses process weight 0.125, unmapped weight 1 and active binding weight 0.025 from step 151. Qwen uses process weight 0.25, unmapped weight 0.25 and active binding weight 0.045 from step 201. Derm1M retains global reader support and zero counterfactual interventions.

For each eligible diagnosis we score only the sampled tokens of the first literal gold name inside the differential after the last observation and before the answer. Without an exact aligned span we score the jointly encoded direct answer. Binary findings retain direct scoring. We use three aligned views, microbatches of two, a 0.30 margin, a Smooth-L1 transition at 0.25 and a contrast cap of 1. Only the placebo target is detached. The live intact NLL is capped at 2 and weighted by 0.50.

FEEDBACK/035 prescribed these two configurations after the controller reviewed earlier benchmark results. We retain both policies and all seven paired clinical comparisons. No test-based ranking, tuning or threshold choice is permitted. The development audit compares each new policy with Outcome-GRPO, CausalDDx-GRPO-only (ontology) and CausalDDx-v1. Estimates are conditional on the trained models. They do not measure variability across training seeds.

T025 SkinCon subset ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. C1 and C2 reuse twelve sealed reference policies. The arithmetic audit adds one new MedGemma policy. Each label join requires its complete seal. The 241 cases with three absent major criteria comprise 229 non-melanomas and 12 melanomas. The intervention criteria use a separate definition. Retrospective analyses cannot establish clinical safety.

The paid API remains closed. FEEDBACK-036 retired TASK-024 and reserved the new specialty inference for a separate release. Revision 2ace519e3baafec10ae1b9ead65ab99f0780e970. T025 primary seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Arithmetic seal af7ebd313569d7e2929f0f7c578f3bd3dedf847bfea84a68fd57b537786514bb.

| Policy | Warmup | Process weight | Unmapped | Binding weight | Reader SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 150 | 0.125 | 1.0 | 0.025 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| q9_ddx_anchor_p250_g045 | 200 | 0.25 | 0.25 | 0.045 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |

## Verify sampled diagnosis spans and both training transitions · 2026-12-24T22:52:33Z

The registered seed-2027 schedule preserves all prompt positions across the two backbones. The 54 editor directions at both polarities yielded 108 eligible probes in the three in-domain sources and zero of 108 in Derm1M per policy. The direct and observation answer encoders reproduced the reference token spans on both tokenizers across 225,404 checks on the 56,351 training rows. These encoder checks cover legacy paths. We audited sampled diagnosis spans separately.

We replayed archived TASK-025 training responses from saved queues at 3, 200 and 400. The sampled-label implementation used a decode-only tokenizer wrapper on every aligned first-mention path. An independent exhaustive search checked both boundaries against the decoded string. Per-token gradients under synthetic score offsets were zero off the label. We report response counts with multiplicity. Eligibility here requires a correct diagnosis and parsed evidence, before placebo assignment.

| Archived training source | Responses | Diagnosis | Correct with evidence | Aligned | Fallback | Max gradient error | Span SHA-256 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_v2_hybrid_g025 | 768 | 96 | 68 | 68 | 0 | 3.47e-18 | 7d4c5412a52f1580877b58eaf3b35268ade8689f7aa021c8660d6d9dd8715332 |
| q9_v2_direct_g045 | 768 | 96 | 81 | 81 | 0 | 0 | 50759b6ad2ef322869fc684141aef2593ccdaa300cd8fa96fa2d91c6df747c7f |

Four CPU ranks replayed the actual assignment, loss, collation, advantage and receipt paths with fixed image features and a scalar decoder. The same step-200 training queues appeared on both sides of each warmup transition. No changes to the sampled advantages occurred during the live score pass. The check includes unequal workloads, accumulation, zero-weight padding and response multiplicity. The analytic and automatic derivatives also agreed on 4,106 scalars including both cap boundaries. Maximum discrepancies for loss, intact, cited and placebo were [0.0, 0.0, 0.0, 0.0]. Only the placebo target was detached. These measurements test implementation. They cannot estimate clinical or faithfulness benefits.

| Policy | Responses | Last warmup | First active | Pairs at 4 | Last warmup pairs | First active pairs | Pairs at 401 | DDx span | Fallback | Binary direct | Padded passes | Max gradient error |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 1024 | 150 | 151 | 0 | 0 | 103 | 109 | 45 | 0 | 167 | 15 | 5.37e-10 |
| q9_ddx_anchor_p250_g045 | 1024 | 200 | 201 | 0 | 0 | 118 | 113 | 56 | 0 | 175 | 20 | 1.46e-09 |

The 0.30 hinge margin and Smooth-L1 term with transition 0.25 share a 1.00 cap. The extra intact NLL uses a 2.00 cap and coefficient 0.50. Each microbatch contains at most two triplets. We will audit strict exceedance of both caps by scoring route and polarity. Each run pauses at sampled KL above 50, more than 150 malformed responses through step 200, or more than 150 since binding began. The last warmup and first active updates have full additional snapshots. The two runs share the same clinical scoring protocol.

C2 remains primary in BF16. The additional decoder arithmetic check uses BF16 replay and FP32 after visual projection for the new MedGemma policy. Each mode adds 4,051 risk records to 24,306 sealed controls. Both modes will be sealed before the secondary label join. All intervals use 10,000 draws at seed 2027.

Design e8ac53af9de760a522b9382fc964c670867366751a778dc7426e2a4926c8861b. Span replay 54102a3005e83e24d41960cb9f46e5eeca867b41b4ef7e37d6debcdd0e7f4414. Distributed replay 1b6ebc2741beb44776d4824e4c382e31689dbcb7472bd80e13296e4d5e0cf7f1. Historical verifier c6d637454a113c5e95cc5809a425137ed88fa54659ac3d385ac16003a85d9cae. Revision 2ace519e3baafec10ae1b9ead65ab99f0780e970. Inference d76ea7e7989a656689f3d5a4cfcb9f4c63e20506be0e375eae620eaca76c954c. Analysis 17ee8a84444067c2a3371b9d70b0d875ee8642186def8ce288e1339ef3866dfd. Arithmetic 9702f32aa78dc18c843218530d3fa192f870cbb1e6055825188ca31ee435f257. Reciprocal interventions de2154f40e954ef14bdc1728a706857320c1fa5cafa4368df06612501fbf977c.

| Policy | Warmup | First active | Process weight | Binding weight | Unmapped | Reader | Cache |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 150 | 151 | 0.125 | 0.025 | 1.0 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 |
| q9_ddx_anchor_p250_g045 | 200 | 201 | 0.25 | 0.045 | 0.25 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f |

| Cohort | Passed | Expected skips | Log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 2199 | 0 | 015430befc33b3448b722c33e561f981f4689e77e8f88bd4fd086fa45e2ae9e6 |
| derm7pt_v1 | 2198 | 1 | 9466704a1bb3211ee98559803006255701dc656890f27d608c8ae589b3e98993 |
| train_filtered_v1 | 2198 | 1 | b3fe8db0ba4f6b26cf79a2a986765220ae77b1bcdaf753eaeb99eb0d1b84bf12 |
| original | 2198 | 1 | 5084eff452e0241fedb81bb27acc6b4f40a3d10a448f629d78108f76af67ec60 |

## Reserve screened development comparisons before the first clinical readout · 2026-12-24T22:53:10Z

The supplementary development audit uses the previously locked image screen. It will evaluate one fixed 600-step policy and four matched controls per backbone. The audit has no effect on the training schedule, weights, clinical panels, signature specifications or task selection. Future decisions can use development evidence independently of clinical test estimates.

The development curator removed 124 of 697 records using the existing whole-case mask, irrespective of any model output. The remaining 573 records contribute one original question each. The Derm7pt subset adds seven finding questions per lesion. A total of 1,840 prompts per policy will be processed with greedy decoding, at most 512 new tokens, and one structured answer. Model workers receive the prompt and images with a pseudonymous key. They receive no labels. The split already supported earlier development work. It is unsuitable as a prospective external cohort.

| Development endpoint | Cases | Questions | Metrics |
| --- | ---: | ---: | --- |
| Derm7pt diagnosis | 181 | 181 | BAcc, melanoma sensitivity |
| Derm7pt checklist | 181 | 1,267 | Pos. F1, Neg. Spec. |
| SkinCon seen concepts | 301 | 301 | Pos. F1, Neg. Spec. |
| IU-Xray | 91 | 91 | Pos. F1, Neg. Spec. |

SkinCon and IU-Xray have one preselected finding per development case, with sampling conditional on the available label mix. Their denominators differ from the full clinical panels. The development fold cannot estimate unseen SkinCon performance. The 845 image slots contain 840 distinct files. On five Derm7pt cases the two slots use one file. Keep all cases as constructed, with a separate sensitivity analysis on 176 distinct-view lesions and 1,232 checklist questions. Across this screened fold and the 48,496 training paths, the pinned image index showed zero common paths, file digests or decoded pixel digests. We also rehashed the development files. This check cannot establish patient identity across sources.

The plan covers 10 policies with five fixed members per backbone. Eight reference policies contribute 14,720 previously sealed answers. The two first-mention adapters add 3,680 new answers. Each new policy uses six devices for its eight logical ranks. After both groups are complete, seal all 18,400 first responses in 80 logical shards before joining the references. An invalid response is an error in its original class. Use marginal 95% percentile intervals from 10,000 paired draws at seed 2027. Resample lesions within diagnosis and carry each lesion's seven criteria together. Within each of the other two datasets resample cases by reference finding polarity. Use the same sampled indices across all policies. For each backbone, compare the new policy with Outcome-GRPO, CausalDDx-GRPO-only (ontology) and CausalDDx-v1. The ordering is fixed before scoring. These are descriptive comparisons on a reused development fold. There is no composite endpoint, checkpoint promotion or parameter change.

| Backbone | First policy | Second policy | Reported direction |
| --- | --- | --- | --- |
| mg4 | MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | first minus second |
| mg4 | MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | first minus second |
| mg4 | MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | first minus second |
| q9 | Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | first minus second |
| q9 | Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | first minus second |
| q9 | Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | first minus second |

Development design 2c92934f351e9f21864572ab41b7aef72b24cbd6aa130661aea81d08518fd6fe. Mask 27f8c8ca95f3a8151ab672a879a270001a0e5bf7202448b1a3fa13e564c773be. Prompt projection 18b91954b02635d52c6efec6702bde7e61c9f45ff7e56852872264f682e11940. Image digest 1c08178355b13e41c9e1d7bc228b4dd8c486dcbacce84fee38763f1e4cfe4afd. Code 2ace519e3baafec10ae1b9ead65ab99f0780e970. The full regression passed 2199 tests in the ACL cohort. Each other cohort has one expected skip. Previous seal cf612778e8d0a83f85285b33d2ccb09e6703d5bc78a804a3128a49e6bf1fad26.

## Start mg4_ddx_anchor_p125_g025 · 2026-12-24T22:53:36Z

The 70-hour guard registered mg4_ddx_anchor_p125_g025 at 2026-12-24T22:53:32.336363+00:00 with registered training source 2ace519e3baafec10ae1b9ead65ab99f0780e970. The launch revision is 2ace519e3baafec10ae1b9ead65ab99f0780e970. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.125, flip coefficient 0.0 and a binding coefficient of zero through 150, then 0.025 from 151 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d.

## Fix a training-only comparison of the same label spans across adapters · 2026-12-24T22:54:42Z

We will check how much the teacher-forced probability of the same diagnosis changes under a visual edit. We use the exact correct Derm7pt training responses with an assigned intervention from the earlier step-250, 251 and 400 queues. Eligibility also requires aligned first and final label spans. The previous study fixed these training examples before the new policies produced scores. We retain repeated responses but assign equal total weight to each distinct training prompt.

| Training source | Assigned | Aligned | Projection receipt |
| --- | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | 70 | 70 | 32de6e78836db40b1eeae89da2c84c3a6a81cfd19a5a0c4699d6a2ba2236b2fa |
| mg4_anchor_hybrid_g040 | 71 | 71 | 9b99616e0018e7fc922e74b6c36f41196dcb395e0a7db180f7c6b1308aafba90 |
| q9_anchor_direct_g045 | 88 | 88 | 9b53989897541197a13c2a784c50b04c2251d02e1c084e5773149c470a852107 |
| q9_anchor_hybrid_g045 | 88 | 88 | b52c7657326a830689ce89b6f6729d573e4236653c4b22aeb4bf7be5606730f0 |

For every source arm we compare its end of warmup and final weights with the current policies at their corresponding steps and the two fixed controls. Within a draw all adapters use the same token IDs, label boundaries and intact, cited and placebo features. The primary contrast is 100 × [P(label given placebo) − P(label given cited intervention)] in percentage points. We also compare the final answer, both sign strata, specific diagnoses, matching label tokenizations and equal response weighting. We will report the range after omitting each prompt in turn. This descriptive range is not a confidence interval.

The subset conditions on correct earlier responses and may contain very few unique prompts. The older and current policies differ in curriculum, prefix and sometimes process weight. The comparison cannot identify the causal effect of one change. It makes no model choice or clinical claim. It uses only released devices after development inference finishes. The CPU identity replay recovered 141 responses from 10 distinct MedGemma prompts and 176 from 11 Qwen prompts. Twelve checks cover adapter restoration, input identity and aggregation. The executable sources are at 3d4f2d4a118fae7d88eebf889ea797afd0e41ee8 on analysis/task027-training-mentions. Plan 7c4561f6ef441616320317f50091ae9bc77ede0b3e043020fef7f41f09cc6f8b.

## Register a paired development check of the first diagnosis under fixed text · 2026-12-24T22:55:52Z

We will score every allowed label for the same 573 screened development items per backbone. The direct condition covers Derm7pt (181), SkinCon (301) and IU-Xray (91). For Derm7pt, we will also use two fixed contexts per case. We take the archived development text from Outcome-GRPO and CausalDDx-GRPO-only (ontology), stopping before the first of the five diagnostic names in the differential. We re-encode the text jointly with each option. Training continues to use the exact sampled tokens. No reference labels enter plan construction or inference.

The primary exploratory comparison is endpoint minus each control in mean conditional option NLL on Derm7pt, averaged over the two contexts within case. Lower NLL indicates a larger share of listed option probability on the correct answer. We also examine the unnormalized label NLL, mass on listed options, percentage over 2 nats, first minimum in fixed option order, each donor separately, the direct prefix, and both contexts minus direct. Comparisons with warmup and the earlier two TASK-026 endpoints are descriptive. We will use 10,000 paired draws stratified by target with seed 2027. Individual 95% intervals omit training variation and multiplicity adjustment.

An earlier development check found option sums above 1 + 1e-6 in 26 of 3,312 instances with options in different batches and 0 of 10,440 with options together. We now keep each question together and use one first-token distribution computed by float64 log-softmax. We will compare the separate roots in the same forward pass with this shared root and compare the archived direct scores with a fresh grouped replay on identical adapters. The archive and all clinical first answers remain unchanged.

Twelve CPU tests, both input reconstructions, packing checks on 3,499 option paths per backbone and independent interval fixtures passed. We fixed six weight sets per backbone and will bind each by hash before readback on devices released by the clinical run. This is an exploratory development diagnostic with no selection or model update. Code 5319abb440e782e7838de234f069863f78799a34 on analysis/task027-development-context. Plan f4f1f944b42b421229d82f7387a13b051b33d5f693db458e887b73584937ecdd.

## Distinguish the first class named, the first gold mention and the emitted diagnosis · 2026-12-24T22:56:54Z

The TASK-026 training archive contains 160 Derm7pt diagnosis draws for each of four policies in the five saved queues. On all 640 draws the first class named in the differential matched the final answer. This includes 109 incorrect answers. None of these paired spans used identical token IDs. The amount of leading whitespace inside the aligned label tokens differed on all 640 draws. Case matched on all 640 and token count differed on 142. The earlier observation has therefore been reproduced with a tokenization caveat.

For the two new policies we register an exploratory comparison of all diagnosis draws in queues saved at updates 3, 200 and 400. The order and membership of the 96 common prompt occurrences across all training tasks must match across the six policies. Each queued batch was sampled with policy n − 1 and used at update n + 1. We will also show the additional warmup and activation queues for each policy. We count diagnoses that change between first mention and final answer, including correct and incorrect revisions. On actual binding pairs we check whether an earlier name appeared before the scored gold span. These are literal class mentions. They may include alternatives and the word other.

Paired label NLL is restricted to valid repetitions with exact token cuts and no named class before the differential. We will report tokenization differences and a sensitivity analysis weighting distinct prompts equally. Stored scores use sampling temperature 0.8. We will keep training losses at temperature 1 separate. The comparison cannot identify a positional effect or measure generalization. It cannot alter the learner, the policy choice or the clinical ledger. All 16 boundary, counting and eligibility tests passed. The previous queues passed 2,220 SQL checks in each replay. Code ef77ffc3e7c84a80366844c0c0c92d3f974f7f41 on analysis/task027-training-order. Plan 18185b2ea05b4068044b935493c7d657f4eb5370ba66daad22a8c45bbddf0155.

## Verify the auxiliary worker environment after an early import failure · 2026-12-24T22:57:26Z

Both supplemental GPU worker modules loaded with CUDA hidden. For each module, all 42 distinct combinations of one reserved clinical GPU and one released GPU passed the offline assignment check. Each of three CPU plans reproduced byte for byte with the registered training cohort. These checks cover configuration and imports. They do not measure GPU throughput or model performance.

The first CPU attempt to register the matched training prompts exited before writing a plan. The shared guard had reset the module path and the import of bridge_protocol failed. We saved the failed receipt and passed the study, cohort and module path explicitly through the guard for the auxiliary commands. The training process and weight files were unaffected. Original failure SHA-256 27459ed0dfb6876781fd26f6011cb044c51897cbea36df0be7fad1fdf8ee7c13. Verified launcher and check sources 244895360a67e359a2def375e438c91e281cc4c2e45f378b5faecc205bc67aa2.

## mg4_ddx_anchor_p125_g025 step=3 elapsed=0.074h · 2026-12-24T22:58:51Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 79.30%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,648 tokens. Mean update time was 19.45 seconds. Highest policy allocation was 29.43 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter ec6c2f4f5602e8385399167fce50e77fb43fdf7f2d0e2aae3549ed7f3a2c9fac. Snapshot 53881bf1d2e3e4c7f33aa6c7add5e4689f83a216795c191794e72cd5dc67a97f across 17 files. Audit 3e33f23b07351c00c9b5334b0993ed85139b1467318e7bad4bbd81ac9ecd82c9. Signed rank receipts 217bfc7b4eb6a2761fb6775add39d4f6035d4c11bb811369417d841495bcc132.

The independent receipt calculation verified 1,295 directed observations, 2 repeated observations, 68 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.13952e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_anchor_p125_g025 step=104 elapsed=0.549h · 2026-12-24T23:27:40Z

Verified 104 optimizer updates and 26,624 sampled responses. Mean training accuracy was 75.46%, with 1 invalid traces and 0 at the token limit. The ranks generated 1,624,215 tokens. Mean update time was 16.94 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 35ead47f15a4922f30c0d61e61dffd3683fd736dc6c631c0dbca696f9e9c981b. Adapter 846ed5b9d87273efc3866f0e01b58919b7f6a55accf709137ca650eff8765e1a. Snapshot 4cd25636f65481231d12f9ad3cc538426dd69ebe1c0679ace95baa2da7e13a82 across 17 files. Audit b347d35b8a028c8a753d8bffea93cc82da054d5923a20a22e6bbfec129167f64. Signed rank receipts 8f8c630f1694d370a69610524099f73abff6e48a7a6c70d97bffe23da6187030.

The independent receipt calculation verified 45,102 directed observations, 20 repeated observations, 2,246 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00639606. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 104 was 0.000. The first 104 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_anchor_p125_g025 step=150 elapsed=0.760h · 2026-12-24T23:40:04Z

Verified 150 optimizer updates and 38,400 sampled responses. Mean training accuracy was 76.19%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,348,946 tokens. Mean update time was 16.79 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 55e301318b4cebdcca2fbc092ec6722a75fe4f429a57c1a06744d5c14cdea9bb. Adapter 84fa08bb4027987bf9e2c953d2accd98f9de2daa10cc5f965134dfd1758e121b. Snapshot 874587775eaa9cfff44e3fe856d3e712771699d1649fc25a5e008f99fad88df2 across 17 files. Audit 93226bb0269ce3a012e5d3082cf08bc3333471b26b5677bcecb6e0e7b3d7f2c9. Signed rank receipts 6c1669fc559e580a809b79586e13fbb0c79c58c2833b6c8f8e03cc03eb040b7d.

The independent receipt calculation verified 65,227 directed observations, 30 repeated observations, 2,935 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.00958429. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 150 was 0.000. The first 150 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## mg4_ddx_anchor_p125_g025 step=151 elapsed=0.766h · 2026-12-24T23:40:46Z

Verified 151 optimizer updates and 38,656 sampled responses. Mean training accuracy was 76.21%, with 2 invalid traces and 0 at the token limit. The ranks generated 2,365,250 tokens. Mean update time was 16.80 seconds. Highest policy allocation was 32.40 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e517aafc48d9412518e59895f5ecb671919f673e7d9c97c5984fc7024bb3d97c. Adapter b4d65ebbf8c17223d49eb494e656ba3390588409e48c988a175b301e3f2cc3d1. Snapshot 482dc4fd0bcd29febfb2b0793484027d87ab06a8307cb49c4648d99d1437a771 across 17 files. Audit 7250df4d09d3c07fa60262d4d987f77309725bd37f5cc50a43baf9de8f21cc3c. Signed rank receipts cd9d55481969515f4276bd1c1e560e1a8516386c776fda35874e60a58977b91f.

The independent receipt calculation verified 65,686 directed observations, 30 repeated observations, 2,945 attenuated responses and 126 cited and placebo comparisons. Positive unscaled contrasts occurred on 94 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001557, mean placebo minus cited log probability 0.006966, active fraction 0.005361, and mean squared placebo drift 0.000002. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 31 first-mention pairs, 0 diagnostic fallbacks and 95 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0117762. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 151 was 0.025. The first 150 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 1 | 0.025 | 0.009042 | 0.009042 | 0.230658 | 0.235179 | 0.000233 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 62 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Check AdamW across the first active update for mg4_ddx_anchor_p125_g025 · 2026-12-24T23:41:58Z

The saved AdamW states on all four ranks agree with the first active update of mg4_ddx_anchor_p125_g025 at step 151. Of 59,604,992 FP32 master values, 59,584,130 changed. The relative L2 difference between the observed change and the double-precision AdamW reference was 0.04746%. The stored second moment at step 150 rules out applying the full logged peak of 6.7807 at step 121. Nonnegative contributions bound its optimizer input norm by 1.2105, even without using the other logged norms.

This post hoc training check followed an isolated increase in the MedGemma gradient norm during warmup. It used no validation or clinical results. At step 151, 126 intervention pairs contributed to an update that also included GRPO. The two consecutive first moments imply a combined optimizer input norm of 0.0945332552. Applying the configured clipping rule to the logged norm gives 0.0945332497. The cosine with the previous first moment was -0.01092364. These quantities cannot identify the intervention gradient separately or establish a gain in accuracy.

For each element, recover the combined gradient from the change in the first moment with decay 0.9. Check the next second moment using decay 0.95. The L1 discrepancy divided by the new second moment sum was 2.18e-08. The largest residual divided by the sum of the previous, new and predicted second moments plus 1e-27 was 8.32e-08. AdamW with bias correction applied to the stored moments, step size 5e-6, weight decay 0.01 and epsilon 1e-8 predicts the new master values to a maximum absolute discrepancy of 6.65e-09. The observed L2 change was 0.0078185059.

Each row compares the saved uncorrected second moment sum with the geometric sum of squared input norms. Each logged norm g is scaled to g / max(1, g + 1e-6). The upper bound assigns all saved mass to the peak step. The unscaled sum is an arithmetic check on the same log, with no alternate training trajectory.

| Step | Norm > 1 | Peak step | Peak | Upper bound | Saved | Predicted | Unscaled sum | Relative gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 1 | 121 | 6.78073 | 1.210508 | 0.01655349219 | 0.01655349249 | 0.5246633534 | 1.8e-08 |
| 151 | 1 | 121 | 6.78073 | 1.227585 | 0.0161726444 | 0.01617264463 | 0.4988770125 | 1.4e-08 |

Thirteen CPU tests included corrupted first and second moments, parameters and step numbers. Two reconstructions agreed for each of four previous training runs and this update. All checkpoint file hashes and archive CRCs were verified before loading tensors. Reproduction uses scripts/training_checks/optimizer_transition.py at 55ed94774e39c3adc7c92adccb15a8b1ce60c3d2 with the pinned training checkout on the Python path. Source digest e9d32d2cd44de1503ad981eb2191e52798f2566bf831e7125fbadb613d8d1c94. History c5362b3e04b9e715bb4b5a12cf4968a6497d6740341cc01c378b5d566684da1b. Training log prefix daade9e88bc03257a2278c19d529b513bf4185959cbbfce1ec67cf026122c0bb. Result 9450f2aee5b24daa6d3e53c380d6314e6df3581f3a35efd85b6eccdd4468bdef.

## mg4_ddx_anchor_p125_g025 step=200 elapsed=0.997h · 2026-12-24T23:54:19Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 76.54%, with 3 invalid traces and 1 at the token limit. The ranks generated 3,138,408 tokens. Mean update time was 16.84 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter d6d43463e6382f791c8851d9f7732f3d1c164f5f3b75e5d6c1547055f0b218a7. Snapshot c000ed10a6eedc84598befea4b7bb3129013c90259f490194feb6e64a639790c across 17 files. Audit e4abc0917f64a293789c52c60f38fb362fa675cb1c8c34dba97a9197162d797c. Signed rank receipts 78b19fb2b5ea0a0f7cdcd20757d4bf48ecfe75f0d0994dd48c88851e71979935.

The independent receipt calculation verified 87,101 directed observations, 46 repeated observations, 3,519 attenuated responses and 5,515 cited and placebo comparisons. Positive unscaled contrasts occurred on 3,693 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.069221, mean placebo minus cited log probability 0.511600, active fraction 0.192415, and mean squared placebo drift 0.077911. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 1,097 first-mention pairs, 0 diagnostic fallbacks and 4,418 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0135728. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.025. The first 150 updates had zero interventions. The active phase has 50 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 50 | 0.025 | 0.056267 | 0.051349 | 0.251210 | 0.276885 | 0.311644 | 0.280 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 2464 |
| SkinCon | 2278 |
| IU-Xray | 773 |

## Measure utilization by GPU role through step 200 · 2026-12-24T23:54:53Z

During MedGemma training, the two dedicated rollout engines averaged 34.97% across the two cards. The shared engine averaged 72.86%, and the four policy ranks averaged 77.84%. Rank 0 spent 45.7675% of logged step time in the post-update interval, which includes waiting for the queued rollout, verifying it and reducing the metrics.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 199 | 16.797 | 7687.33 | 11278.72 | 12489.16 | 45.7675% | 15.185 | 8.61 | 32.65 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 2026-12-24T22:57:43.000Z | 2026-12-24T23:53:38.000Z | 3355.0 | 3354.16 | 0 | 64.88 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 0 | Rollout 0 | 34.455 | 34.878 | 80.761 | 80.7957 | 1.272 | 0 |
| mg4_ddx_anchor_p125_g025 | 1 | Rollout 1 | 35.491 | 35.284 | 80.725 | 80.7957 | 1.206 | 0 |
| mg4_ddx_anchor_p125_g025 | 2 | Rollout 2 and 3 | 72.864 | 73.189 | 80.655 | 80.6573 | 1.205 | 0 |
| mg4_ddx_anchor_p125_g025 | 3 | Policy 0 | 87.01 | 87.318 | 68.948 | 72.1693 | 1.195 | 0 |
| mg4_ddx_anchor_p125_g025 | 4 | Policy 1 | 87.575 | 88.55 | 68.615 | 71.9048 | 1.194 | 0 |
| mg4_ddx_anchor_p125_g025 | 5 | Policy 2 | 65.776 | 66.112 | 68.809 | 71.4571 | 1.247 | 0 |
| mg4_ddx_anchor_p125_g025 | 6 | Policy 3 | 70.992 | 70.062 | 71.098 | 71.4571 | 1.27 | 0 |

Summary 94ade3c67b374dcb61ebaf22207155b889ac990c6dd2de3f32fbd4c1114b0806. Source-window digests for the one-second and ten-second logs are 2a98cb3cb990bfbad1c976d54b61719e339b3d91a53aa1a56a85a10d790a2d53 and 7a1794af69ef7aba3a5ca60a48b4262a5d67d0f09fa745e479e87011fb7934d2. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Check saturation on the first 50 active training steps · 2026-12-25T00:03:46Z

In mg4_ddx_anchor_p125_g025 over updates 151–200, the label probability reached 0.999 in 8/960 active cited edits for sampled diagnoses and 2,273/3,209 for binary findings. The sampled diagnoses made up 19.89% of these two routes' eligible pairs and accounted for 60.86–64.47% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance.

The question arose after examining the first 50 active MedGemma updates. These pilot observations are exploratory. Both endpoints will use all active updates, the shared window 251–600 and the late window 401–600. These windows overlap. All include the original sampling multiplicities and all global denominators.

An active view has a nonzero derivative of the original loss with respect to its summed label log probability. A high score means the entire label has probability at least 0.999 on that view. The high count is a subset of the active count. A logged zero can reflect finite precision. Cases with zero pairs contribute zero to totals and have undefined shares. Rows overlap because the three domain rows subdivide binary findings. Presence and absence describe the cited observation's polarity, independently of the answer class. 98.15% of summed squared placebo drift came from contrast terms above the loss cap. The separate intact term can still contribute on those pairs.

For a span of k tokens with recorded log probability s, take pᵢ as the teacher-forced probability of each gold token. At temperature one the L1 norm of the score derivative over separate token logits is 2 Σ(1 − pᵢ). The product of the pᵢ is exp(s). The union bound gives a lower limit 2(1 − exp(s)) and the arithmetic–geometric mean inequality gives an upper limit 2k(1 − exp(s/k)). They coincide for a single token. Multiply both by the absolute derivative of the training loss with respect to that view's score. Autograd on the original detached-teacher loss checked each derivative. Multiply each pair by the active coefficient divided by that update's global pair count, sum and average over all scheduled updates in the window.

The ranges below are in units of 0.001 per update. They treat logged scores as exact and each position and response as a separate input. The ranges describe uncertainty in how surprisal is distributed across tokens. They are neither sampling intervals nor bounds on gradients after shared parameters or optimizer clipping. A share uses the lower limit for its numerator group and the upper limit for the complementary group at one end, and the reverse at the other. No held-out results, validation labels or model selection enter these calculations.

### Updates 151–200

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 5515 | 724 | 1473 | 117 | 98.15 | 3,713/5,500 | 2,281/4,169 | 2,984/4,799 | 687 |
| First diagnosis | 1097 | 152 | 384 | 48 | 77.85 | 20/1,094 | 8/960 | 11/1,048 | 0 |
| Binary findings | 4418 | 572 | 1089 | 69 | 98.72 | 3,693/4,406 | 2,273/3,209 | 2,973/3,751 | 687 |
| Derm7pt finding | 1367 | 182 | 235 | 22 | 49.84 | 983/1,365 | 822/1,277 | 902/1,318 | 112 |
| SkinCon | 2278 | 292 | 718 | 36 | 98.70 | 1,959/2,273 | 1,363/1,805 | 1,856/2,164 | 527 |
| IU-Xray | 773 | 98 | 136 | 11 | 99.75 | 751/768 | 88/127 | 215/269 | 48 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 23.19 | 0.82719–0.91968 | 1.2811–1.3842 | 1.7838–2.0321 | 20.14–22.97 | 21.89–24.00 | 19.22–22.30 |
| First diagnosis | 17.32 | 0.52729–0.58354 | 0.80278–0.86786 | 1.135–1.2798 | 15.46–18.16 | 18.08–20.17 | 16.64–19.45 |
| Binary findings | 24.65 | 0.2999–0.33614 | 0.47837–0.51632 | 0.64887–0.7523 | 28.16–31.56 | 28.25–30.49 | 23.58–27.33 |
| Derm7pt finding | 17.19 | 0.19903–0.22353 | 0.32375–0.35733 | 0.43825–0.499 | 31.03–34.85 | 30.13–33.25 | 29.60–33.71 |
| SkinCon | 31.52 | 0.096687–0.10834 | 0.11232–0.11457 | 0.18506–0.21393 | 22.81–25.56 | 29.65–30.25 | 13.10–15.15 |
| IU-Xray | 17.59 | 0.0041871–0.0042726 | 0.042305–0.044423 | 0.025556–0.039375 | 13.80–14.08 | 9.49–9.97 | 4.09–6.30 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

Sixteen tests included 960 view-level checks with synthetic logits and the original loss. An independent NumPy reduction verified 627 fields across these tables. Source revision bdb0fc51e0fc1d05d208412b207a39487a814e63 under scripts/score_sensitivity. Source digest a1aedeb1497abb80d8251f31a1cb3afc979b0f5ee8151f4b55e12f4d62a8c785. Rank receipts 78b19fb2b5ea0a0f7cdcd20757d4bf48ecfe75f0d0994dd48c88851e71979935. Training audit e4abc0917f64a293789c52c60f38fb362fa675cb1c8c34dba97a9197162d797c. Aggregate 246f90894768b114f1908ffb6598e6e4ba61eb89e19308dd252b90af09315f69.

## mg4_ddx_anchor_p125_g025 step=301 elapsed=1.471h · 2026-12-25T00:22:48Z

Verified 301 optimizer updates and 77,056 sampled responses. Mean training accuracy was 77.44%, with 3 invalid traces and 1 at the token limit. The ranks generated 4,752,754 tokens. Mean update time was 16.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 1fa3092f38fb5d1e6096f393016d27181a6b863157dc8ed96ba0e1201e092df6. Adapter cfcf058ce332fabfde5cffe920086a16bfa95087a08d337f63f79c1711ba8d78. Snapshot 41ffc6ee603e53890b35250203d526ebafcee99328a1fbb3a7010006b3a14887 across 17 files. Audit 58c2340ed41dc74453fac53da25f86be328467e6c24f2778205986909aa1e7ff. Signed rank receipts 4f86417b2c8e54405738fef00fa819d9041a7fc3787668ca7fce0a271c50bc33.

The independent receipt calculation verified 132,107 directed observations, 69 repeated observations, 4,496 attenuated responses and 16,927 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,714 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.130738, mean placebo minus cited log probability 1.201119, active fraction 0.376017, and mean squared placebo drift 0.152756. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,539 first-mention pairs, 0 diagnostic fallbacks and 13,388 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0275509. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 301 was 0.025. The first 150 updates had zero interventions. The active phase has 151 updates and 1 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 151 | 0.025 | 0.040886 | 0.036947 | 0.242136 | 0.260610 | 0.304500 | 0.265 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 7641 |
| SkinCon | 6915 |
| IU-Xray | 2371 |

## mg4_ddx_anchor_p125_g025 step=400 elapsed=1.937h · 2026-12-25T00:50:49Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 78.16%, with 4 invalid traces and 2 at the token limit. The ranks generated 6,320,869 tokens. Mean update time was 16.85 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 8376db82d99a45a5a0282cc3bac1b80737d4871c1641616189a43a42ba4106ec. Snapshot c36aecf50ecab0c30c2a0ce13a999abc32a55c99cf7591b4bf9e7d975b4088ad across 17 files. Audit 9da370076f8ff5ff73a13fa1898131b394c2d3079f1ff9384a8d7680f7f7c96d. Signed rank receipts 6111d3ac1ead0e2638ea60e7ed9cb23e996401986a0a2dae09ea988d4e21674b.

The independent receipt calculation verified 175,247 directed observations, 90 repeated observations, 5,177 attenuated responses and 28,277 cited and placebo comparisons. Positive unscaled contrasts occurred on 17,049 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.159147, mean placebo minus cited log probability 1.978211, active fraction 0.461320, and mean squared placebo drift 0.338809. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 6,159 first-mention pairs, 0 diagnostic fallbacks and 22,118 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.032882. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.025. The first 150 updates had zero interventions. The active phase has 250 updates and 2 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 250 | 0.025 | 0.034483 | 0.030301 | 0.239485 | 0.254635 | 0.542095 | 0.281 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 12894 |
| SkinCon | 11452 |
| IU-Xray | 3931 |

## Verify the first-mention and fallback counts for mg4_ddx_anchor_p125_g025 at 400 · 2026-12-25T00:51:52Z

Across the first 400 optimizer updates of mg4_ddx_anchor_p125_g025, 6,159 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 22,118 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0607372 nats. The strict 2-nat ceiling was exceeded on 11/6159 (0.18%). Both terms exceeded their caps on 5/6159 (0.08%). Derm1M contributed 98,442 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 3144 | 28277 | 0.0331188 | 75/28277 (0.27%) | 503/28277 (1.78%) | 39/28277 (0.14%) | 39/28277 (0.14%) | 20555/28277 (72.69%) | 13149/28277 (46.50%) | 3.16951 | 0.542887 |
| First diagnosis | 300 | 6159 | 0.0607372 | 11/6159 (0.18%) | 137/6159 (2.22%) | 5/6159 (0.08%) | 5/6159 (0.08%) | 5486/6159 (89.07%) | 1827/6159 (29.66%) | 0.183003 | 0.048325 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2844 | 22118 | 0.0254281 | 64/22118 (0.29%) | 366/22118 (1.65%) | 34/22118 (0.15%) | 34/22118 (0.15%) | 15069/22118 (68.13%) | 11322/22118 (51.19%) | 4.00114 | 0.680603 |
| Derm7pt · disease | 300 | 6159 | 0.0607372 | 11/6159 (0.18%) | 137/6159 (2.22%) | 5/6159 (0.08%) | 5/6159 (0.08%) | 5486/6159 (89.07%) | 1827/6159 (29.66%) | 0.183003 | 0.048325 |
| Derm7pt · finding | 897 | 6735 | 0.0578319 | 48/6735 (0.71%) | 128/6735 (1.90%) | 24/6735 (0.36%) | 24/6735 (0.36%) | 5848/6735 (86.83%) | 4175/6735 (61.99%) | 0.915745 | 0.0658925 |
| IU-Xray · finding | 493 | 3931 | 0.00630888 | 5/3931 (0.13%) | 31/3931 (0.79%) | 3/3931 (0.08%) | 3/3931 (0.08%) | 556/3931 (14.14%) | 429/3931 (10.91%) | 16.2584 | 1.13734 |
| SkinCon · finding | 1454 | 11452 | 0.012934 | 11/11452 (0.10%) | 207/11452 (1.81%) | 7/11452 (0.06%) | 7/11452 (0.06%) | 8665/11452 (75.66%) | 6718/11452 (58.66%) | 1.60827 | 0.885341 |
| First diagnosis · absent | 270 | 4948 | 0.0640618 | 9/4948 (0.18%) | 113/4948 (2.28%) | 4/4948 (0.08%) | 4/4948 (0.08%) | 4341/4948 (87.73%) | 1392/4948 (28.13%) | 0.217094 | 0.0498284 |
| First diagnosis · early | 300 | 6159 | 0.0607372 | 11/6159 (0.18%) | 137/6159 (2.22%) | 5/6159 (0.08%) | 5/6159 (0.08%) | 5486/6159 (89.07%) | 1827/6159 (29.66%) | 0.183003 | 0.048325 |
| First diagnosis · present | 83 | 1211 | 0.0471535 | 2/1211 (0.17%) | 24/1211 (1.98%) | 1/1211 (0.08%) | 1/1211 (0.08%) | 1145/1211 (94.55%) | 435/1211 (35.92%) | 0.0437094 | 0.0421826 |
| direction · local | 3099 | 27833 | 0.0332522 | 73/27833 (0.26%) | 501/27833 (1.80%) | 39/27833 (0.14%) | 39/27833 (0.14%) | 20131/27833 (72.33%) | 12787/27833 (45.94%) | 3.21859 | 0.550818 |
| direction · other_projected | 73 | 92 | 0.0797187 | 1/92 (1.09%) | 1/92 (1.09%) | 0/92 (0.00%) | 0/92 (0.00%) | 77/92 (83.70%) | 21/92 (22.83%) | 0.451687 | 0.0343255 |
| direction · other_trained | 7 | 9 | 0.406287 | 1/9 (11.11%) | 0/9 (0.00%) | 0/9 (0.00%) | 0/9 (0.00%) | 5/9 (55.56%) | 0/9 (0.00%) | 0.415062 | 0.109919 |
| direction · prevalence_only | 43 | 343 | 2.03204e-06 | 0/343 (0.00%) | 1/343 (0.29%) | 0/343 (0.00%) | 0/343 (0.00%) | 342/343 (99.71%) | 341/343 (99.42%) | -0.0117233 | 0.0470715 |
| Binary direct · absent | 2122 | 16670 | 0.0227016 | 52/16670 (0.31%) | 254/16670 (1.52%) | 30/16670 (0.18%) | 30/16670 (0.18%) | 10394/16670 (62.35%) | 7861/16670 (47.16%) | 4.9411 | 0.702843 |
| Binary direct · early | 2844 | 22118 | 0.0254281 | 64/22118 (0.29%) | 366/22118 (1.65%) | 34/22118 (0.15%) | 34/22118 (0.15%) | 15069/22118 (68.13%) | 11322/22118 (51.19%) | 4.00114 | 0.680603 |
| Binary direct · present | 722 | 5448 | 0.0337707 | 12/5448 (0.22%) | 112/5448 (2.06%) | 4/5448 (0.07%) | 4/5448 (0.07%) | 4675/5448 (85.81%) | 3461/5448 (63.53%) | 1.12501 | 0.612552 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit 9da370076f8ff5ff73a13fa1898131b394c2d3079f1ff9384a8d7680f7f7c96d. Rank receipts 6111d3ac1ead0e2638ea60e7ed9cb23e996401986a0a2dae09ea988d4e21674b. Diagnostic c09359a1d6f97aff350929645f1da8e14d2f16abd9aa35e4313d590ab2406d81. Program 511046fe49c8f7bc0887daa9d5ab00f63c30ebb5389a0d9784d33a5a9a5af6f5.

## mg4_ddx_anchor_p125_g025 step=502 elapsed=2.412h · 2026-12-25T01:19:25Z

Verified 502 optimizer updates and 128,512 sampled responses. Mean training accuracy was 78.44%, with 4 invalid traces and 2 at the token limit. The ranks generated 7,931,167 tokens. Mean update time was 16.83 seconds. Highest policy allocation was 32.65 GiB. Status RUNNING.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 2d15652b75c3d535fd947e73f5ca0703551bb7584787932f45c2c03c0124e60b. Adapter 77d7aea132f4dbdd4d65d7de359234a6a88de5cddfc20409db2c217bc904bd34. Snapshot a2bf5ad6d1410e72472baa194f5305a8aa59e8a4c7825b6109b36b08c9dc424a across 17 files. Audit 405d8e65361da2e799b04330e8f6c76a13aca87000687087043e298f9ba58932. Signed rank receipts 71b1ee3b03f9d3b444a4abd37468d8779426dbbdd43e55d7dacd36030813fa90.

The independent receipt calculation verified 219,162 directed observations, 113 repeated observations, 5,755 attenuated responses and 39,778 cited and placebo comparisons. Positive unscaled contrasts occurred on 24,139 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.174155, mean placebo minus cited log probability 2.268078, active fraction 0.511097, and mean squared placebo drift 0.460307. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,773 first-mention pairs, 0 diagnostic fallbacks and 31,005 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0437381. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 502 was 0.025. The first 150 updates had zero interventions. The active phase has 352 updates and 2 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 352 | 0.025 | 0.029690 | 0.025736 | 0.235500 | 0.248368 | 0.656461 | 0.265 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 18169 |
| SkinCon | 16063 |
| IU-Xray | 5546 |

## mg4_ddx_anchor_p125_g025 step=600 elapsed=2.868h · 2026-12-25T01:46:37Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 78.77%, with 5 invalid traces and 2 at the token limit. The ranks generated 9,469,782 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 33.16 GiB. Status COMPLETED.

Reassembled 59,604,992 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Snapshot 904d0e1c6b23fc3ed8864da2ae42aa5421d5c4232df8250f5db32d210cab5a40 across 13 files. Audit 7b2bbaf226feb0a386cb2261cf7ccf7acd863a9372d1b0e6f8086ab6d6407dba. Signed rank receipts ce715047ef743e9f56c92e2b722b049415b6708a990ce6fbb4d193596b124a3c.

The independent receipt calculation verified 260,883 directed observations, 122 repeated observations, 6,246 attenuated responses and 51,002 cited and placebo comparisons. Positive unscaled contrasts occurred on 31,504 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.182911, mean placebo minus cited log probability 2.411999, active fraction 0.540262, and mean squared placebo drift 0.441583. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,374 first-mention pairs, 0 diagnostic fallbacks and 39,628 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0437381. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.025. The first 150 updates had zero interventions. The active phase has 450 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 450 | 0.025 | 0.026420 | 0.023079 | 0.232341 | 0.243881 | 0.588777 | 0.236 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 150 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 32.40081 |
| 151 | 0.025 | 126 | 0.00904 | 0.23518 | 0.00023 | 32.40081 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23362 |
| SkinCon | 20566 |
| IU-Xray | 7074 |

## Start mg4_ddx_anchor_p125_g025 clinical evaluation · 2026-12-25T01:47:06Z

Seven physical GPUs are processing eight logical evaluation shards for medgemma_4b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_mg4_ddx_anchor_p125_g025. Adapter SHA-256 is 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde.

## Pin five MedGemma development adapters · 2026-12-25T01:47:45Z

Five step-600 adapters are committed under 3fc77d21c198c2967456b865327cf77344ae67f0ea4ed25bdb793a0ee48ecc5a. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. One will run new inference. The roster was fixed in advance.

| Policy | Adapter SHA-256 |
| --- | ---: |
| MedGemma Outcome-GRPO | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma Occlusion-VPMI-GRPO | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 |
| MedGemma CausalDDx-GRPO-only (ontology) | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma CausalDDx-v1 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |

## Verify the first-mention and fallback counts for mg4_ddx_anchor_p125_g025 at 600 · 2026-12-25T01:48:11Z

Across the first 600 optimizer updates of mg4_ddx_anchor_p125_g025, 11,374 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 39,628 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0388431 nats. The strict 2-nat ceiling was exceeded on 14/11374 (0.12%). Both terms exceeded their caps on 8/11374 (0.07%). Derm1M contributed 145,678 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 5120 | 51002 | 0.0253953 | 114/51002 (0.22%) | 846/51002 (1.66%) | 63/51002 (0.12%) | 63/51002 (0.12%) | 36284/51002 (71.14%) | 25056/51002 (49.13%) | 3.20867 | 0.599883 |
| First diagnosis | 304 | 11374 | 0.0388431 | 14/11374 (0.12%) | 209/11374 (1.84%) | 8/11374 (0.07%) | 8/11374 (0.07%) | 10110/11374 (88.89%) | 4889/11374 (42.98%) | 0.299491 | 0.0855795 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4816 | 39628 | 0.0215355 | 100/39628 (0.25%) | 637/39628 (1.61%) | 55/39628 (0.14%) | 55/39628 (0.14%) | 26174/39628 (66.05%) | 20167/39628 (50.89%) | 4.04366 | 0.747498 |
| Derm7pt · disease | 304 | 11374 | 0.0388431 | 14/11374 (0.12%) | 209/11374 (1.84%) | 8/11374 (0.07%) | 8/11374 (0.07%) | 10110/11374 (88.89%) | 4889/11374 (42.98%) | 0.299491 | 0.0855795 |
| Derm7pt · finding | 1546 | 11988 | 0.0477805 | 76/11988 (0.63%) | 184/11988 (1.53%) | 39/11988 (0.33%) | 39/11988 (0.33%) | 10153/11988 (84.69%) | 7754/11988 (64.68%) | 1.13407 | 0.132824 |
| IU-Xray · finding | 659 | 7074 | 0.00444589 | 5/7074 (0.07%) | 64/7074 (0.90%) | 3/7074 (0.04%) | 3/7074 (0.04%) | 895/7074 (12.65%) | 706/7074 (9.98%) | 15.8677 | 1.6778 |
| SkinCon · finding | 2611 | 20566 | 0.0121154 | 19/20566 (0.09%) | 389/20566 (1.89%) | 13/20566 (0.06%) | 13/20566 (0.06%) | 15126/20566 (73.55%) | 11707/20566 (56.92%) | 1.67261 | 0.785801 |
| First diagnosis · absent | 277 | 9127 | 0.0400798 | 12/9127 (0.13%) | 170/9127 (1.86%) | 7/9127 (0.08%) | 7/9127 (0.08%) | 8013/9127 (87.79%) | 3784/9127 (41.46%) | 0.350752 | 0.0954456 |
| First diagnosis · early | 300 | 6159 | 0.0607372 | 11/6159 (0.18%) | 137/6159 (2.22%) | 5/6159 (0.08%) | 5/6159 (0.08%) | 5486/6159 (89.07%) | 1827/6159 (29.66%) | 0.183003 | 0.048325 |
| First diagnosis · late | 291 | 5215 | 0.0129858 | 3/5215 (0.06%) | 72/5215 (1.38%) | 3/5215 (0.06%) | 3/5215 (0.06%) | 4624/5215 (88.67%) | 3062/5215 (58.72%) | 0.437065 | 0.129578 |
| First diagnosis · present | 101 | 2247 | 0.0338198 | 2/2247 (0.09%) | 39/2247 (1.74%) | 1/2247 (0.04%) | 1/2247 (0.04%) | 2097/2247 (93.32%) | 1105/2247 (49.18%) | 0.091273 | 0.0455046 |
| direction · local | 5064 | 50301 | 0.0255266 | 112/50301 (0.22%) | 843/50301 (1.68%) | 63/50301 (0.13%) | 63/50301 (0.13%) | 35608/50301 (70.79%) | 24467/50301 (48.64%) | 3.25194 | 0.607826 |
| direction · other_projected | 99 | 144 | 0.0516719 | 1/144 (0.69%) | 2/144 (1.39%) | 0/144 (0.00%) | 0/144 (0.00%) | 124/144 (86.11%) | 53/144 (36.81%) | 0.503515 | 0.0264683 |
| direction · other_trained | 18 | 22 | 0.170581 | 1/22 (4.55%) | 0/22 (0.00%) | 0/22 (0.00%) | 0/22 (0.00%) | 18/22 (81.82%) | 6/22 (27.27%) | 0.180038 | 0.0452833 |
| direction · prevalence_only | 54 | 535 | 1.30457e-06 | 0/535 (0.00%) | 1/535 (0.19%) | 0/535 (0.00%) | 0/535 (0.00%) | 534/535 (99.81%) | 530/535 (99.07%) | -0.00768327 | 0.0301903 |
| Binary direct · absent | 3591 | 30074 | 0.0179423 | 75/30074 (0.25%) | 429/30074 (1.43%) | 44/30074 (0.15%) | 44/30074 (0.15%) | 18129/30074 (60.28%) | 14112/30074 (46.92%) | 4.97595 | 0.611215 |
| Binary direct · early | 2844 | 22118 | 0.0254281 | 64/22118 (0.29%) | 366/22118 (1.65%) | 34/22118 (0.15%) | 34/22118 (0.15%) | 15069/22118 (68.13%) | 11322/22118 (51.19%) | 4.00114 | 0.680603 |
| Binary direct · late | 2207 | 17510 | 0.0166184 | 36/17510 (0.21%) | 271/17510 (1.55%) | 21/17510 (0.12%) | 21/17510 (0.12%) | 11105/17510 (63.42%) | 8845/17510 (50.51%) | 4.09736 | 0.831997 |
| Binary direct · present | 1225 | 9554 | 0.0328461 | 25/9554 (0.26%) | 208/9554 (2.18%) | 11/9554 (0.12%) | 11/9554 (0.12%) | 8045/9554 (84.21%) | 6055/9554 (63.38%) | 1.109 | 1.17649 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit 7b2bbaf226feb0a386cb2261cf7ccf7acd863a9372d1b0e6f8086ab6d6407dba. Rank receipts ce715047ef743e9f56c92e2b722b049415b6708a990ce6fbb4d193596b124a3c. Diagnostic d9437360052ae2eea26a5d0c1235e0acca5d4d6710a83353ee8e617011176566. Program 511046fe49c8f7bc0887daa9d5ab00f63c30ebb5389a0d9784d33a5a9a5af6f5.

## Verify frozen adapter identities for the paired mg4 training comparison · 2026-12-25T01:48:33Z

| Policy | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| mg4_anchor_hybrid_g020 | 250 | 7ad4bafb1437f64d2c7be9ebe3d71b212731882b3731c430ed043a3aaa9d0d97 |
| mg4_anchor_hybrid_g020 | 251 | 67fdccd6afd01e552fbe92a4ea6077cb776798a2d2b8e4d1c9cff6883cc2df3c |
| mg4_anchor_hybrid_g020 | 400 | f8bab7a979cdc1596aa269c142b7a6ab022e5d975d1b8eb17460755775d55412 |
| mg4_anchor_hybrid_g020 | 600 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 |
| mg4_anchor_hybrid_g040 | 250 | df288265b1b0a165395519ff47ed5be2616023623b192eff69e06d5a2ad3cf39 |
| mg4_anchor_hybrid_g040 | 251 | e7cc3e0c0b27d76ab94203e6f13f1631458949fe117301a8f0ac12b35ead80a4 |
| mg4_anchor_hybrid_g040 | 400 | 96859bb7f360688acd32f5c0fd8a28541fbf44126d6b92bcd1d68c136270a306 |
| mg4_anchor_hybrid_g040 | 600 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 |
| mg4_ddx_anchor_p125_g025 | 150 | 84fa08bb4027987bf9e2c953d2accd98f9de2daa10cc5f965134dfd1758e121b |
| mg4_ddx_anchor_p125_g025 | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| mg4_outcome_acl_v2 | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| mg4_sonly_ont_v2 | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |

The readback first reproduces each previous worker with its own frozen weights. Only the in-memory adapter changes between conditions. The controls are Outcome-GRPO and CausalDDx-GRPO-only (ontology). All 12 adapter digests and their source receipts were checked twice. Binding e582073e4ae0ee0504d1b9d5b3eb615ef86b5ad0d62a1b2080d271faf5113986.

## Replay both process weights on the same training mentions (mg4) · 2026-12-25T01:49:10Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining.

mg4_ddx_anchor_p125_g025 (training weight 0.125) had 122 repeated mentions. With the same outcomes and claims, 16 had positive combined advantage at 0.250 and 22 at 0.125. Among 13,771 contradicted first mentions, 101 gained a positive sign and 0 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,430.

Each of the 19,200 groups per policy contains eight responses. We reconstructed the gated, standardized terminal reward and added the local score times the process weight divided by the group population standard deviation of all process scores plus 0.25. At each mention we used one isolated position and checked one position outside the spans. Repeated concepts incur a local penalty of −0.5 irrespective of polarity. The terminal gate depends on unweighted scores. Halving the process term reduces both positive and negative local contributions while leaving that gate fixed.

Labels come only from explicit training annotations. First true and first false refer to agreement and contradiction respectively. Missing labels stay separate, including all Derm1M observations. Repeats form a separate category even when a binary annotation exists. Counts use mentions as the unit without token-length weighting. Positive local counts use strict positivity. Combined and terminal values within 1e−8 of zero count as neutral. Gain and loss track changes in positivity from 0.250 to 0.125 on the identical mention. The two penalty columns count positive combined values with a strictly negative process term. A positive sign alone does not imply a positive parameter update. These observations cannot establish a result on unseen SkinCon findings.

| Run | Scope | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | All | first true | 100899 | 74750 | 7733 | 75361 | 75978 | 617 | 0 | 2562 | 3179 |
| mg4_ddx_anchor_p125_g025 | All | first false | 13771 | 2136 | 1115 | 2771 | 2872 | 101 | 0 | 715 | 816 |
| mg4_ddx_anchor_p125_g025 | All | repeated | 122 | 0 | 24 | 16 | 22 | 6 | 0 | 16 | 22 |
| mg4_ddx_anchor_p125_g025 | All | missing | 146091 | 96756 | 20180 | 89295 | 89518 | 1068 | 845 | 3789 | 4857 |

| Run | Training domain | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | SkinCon | first true present | 9033 | 7488 | 440 | 7578 | 7653 | 75 | 0 | 77 | 152 |
| mg4_ddx_anchor_p125_g025 | SkinCon | first true absent | 18333 | 16581 | 381 | 16743 | 16844 | 101 | 0 | 151 | 252 |
| mg4_ddx_anchor_p125_g025 | SkinCon | first false present | 966 | 271 | 0 | 264 | 264 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | SkinCon | first false absent | 464 | 80 | 0 | 80 | 80 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | Derm7pt | first true present | 8748 | 3886 | 1479 | 4738 | 4755 | 17 | 0 | 925 | 942 |
| mg4_ddx_anchor_p125_g025 | Derm7pt | first true absent | 55344 | 38036 | 5368 | 37536 | 37960 | 424 | 0 | 1402 | 1826 |
| mg4_ddx_anchor_p125_g025 | Derm7pt | first false present | 5485 | 746 | 548 | 1152 | 1167 | 15 | 0 | 425 | 440 |
| mg4_ddx_anchor_p125_g025 | Derm7pt | first false absent | 6698 | 1015 | 567 | 1251 | 1337 | 86 | 0 | 290 | 376 |
| mg4_ddx_anchor_p125_g025 | IU-Xray | first true present | 1228 | 856 | 36 | 856 | 856 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | IU-Xray | first true absent | 8213 | 7903 | 29 | 7910 | 7910 | 0 | 0 | 7 | 7 |
| mg4_ddx_anchor_p125_g025 | IU-Xray | first false present | 51 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | IU-Xray | first false absent | 107 | 24 | 0 | 24 | 24 | 0 | 0 | 0 | 0 |

| Run | Steps | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 1–150 | first false present | 1773 | 279 | 319 | 486 | 498 | 12 | 0 | 239 | 251 |
| mg4_ddx_anchor_p125_g025 | 1–150 | first false absent | 2227 | 250 | 328 | 412 | 472 | 60 | 0 | 176 | 236 |
| mg4_ddx_anchor_p125_g025 | 1–150 | repeated present | 21 | 0 | 6 | 4 | 6 | 2 | 0 | 4 | 6 |
| mg4_ddx_anchor_p125_g025 | 1–150 | repeated absent | 9 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | 151–250 | first false present | 945 | 163 | 96 | 247 | 248 | 1 | 0 | 87 | 88 |
| mg4_ddx_anchor_p125_g025 | 151–250 | first false absent | 1255 | 200 | 110 | 235 | 249 | 14 | 0 | 57 | 71 |
| mg4_ddx_anchor_p125_g025 | 151–250 | repeated present | 21 | 0 | 5 | 4 | 5 | 1 | 0 | 4 | 5 |
| mg4_ddx_anchor_p125_g025 | 151–250 | repeated absent | 6 | 0 | 2 | 1 | 2 | 1 | 0 | 1 | 2 |
| mg4_ddx_anchor_p125_g025 | 251–600 | first false present | 3784 | 575 | 133 | 683 | 685 | 2 | 0 | 99 | 101 |
| mg4_ddx_anchor_p125_g025 | 251–600 | first false absent | 3787 | 669 | 129 | 708 | 720 | 12 | 0 | 57 | 69 |
| mg4_ddx_anchor_p125_g025 | 251–600 | repeated present | 44 | 0 | 8 | 7 | 7 | 0 | 0 | 7 | 7 |
| mg4_ddx_anchor_p125_g025 | 251–600 | repeated absent | 21 | 0 | 2 | 0 | 2 | 2 | 0 | 0 | 2 |

The scalar reconstruction and the training implementation agreed on all signs. A first unit fixture averaged decimal outcomes with a different summation order and disagreed at a gate tie. The fixture now uses the training reduction for that marker. The independent scalar comparison retains its own arithmetic. All seven tests passed. Both passes verified all 2,400 rank receipts per policy against the signed training archive. The errors below are maximum absolute discrepancies over the two weights.

| Run | Training weight | Aligned mentions | Max error | Input SHA-256 | Summary SHA-256 |
| --- | --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 0.125 | 260883 | 8.88e-16 | ce715047ef743e9f56c92e2b722b049415b6708a990ce6fbb4d193596b124a3c | 7b0ad9d51860c6417382cad3a09116c0f525a04eb0501c34e088346d2ed74286 |

Code at analysis/task027-process-credit 2f984ebbcf3fa420d02b27e4084ac69dadb48ab8. Design c98df4aacdf2c61029460e37971250cf97ca4f28ba817a95e88a5b60c9b4a606. No changes to training, preset stops, policy selection or clinical records.

## Verify score sensitivity by route and polarity for mg4_ddx_anchor_p125_g025 · 2026-12-25T01:49:25Z

In mg4_ddx_anchor_p125_g025 over updates 151–600, the label probability reached 0.999 in 5,364/10,110 active cited edits for sampled diagnoses and 20,672/26,174 for binary findings. The sampled diagnoses made up 22.30% of these two routes' eligible pairs and accounted for 44.33–47.74% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance.

The primary description covers all active training updates. The overlapping common and late windows follow the registered pilot plan. The common window aligns scheduled prompt updates across backbones. Sampled responses, eligible comparisons and weights can differ.

An active view has a nonzero derivative of the original loss with respect to its summed label log probability. A high score means the entire label has probability at least 0.999 on that view. The high count is a subset of the active count. A logged zero can reflect finite precision. Cases with zero pairs contribute zero to totals and have undefined shares. Rows overlap because the three domain rows subdivide binary findings. Presence and absence describe the cited observation's polarity, independently of the answer class. 99.26% of summed squared placebo drift came from contrast terms above the loss cap. The separate intact term can still contribute on those pairs.

For a span of k tokens with recorded log probability s, take pᵢ as the teacher-forced probability of each gold token. At temperature one the L1 norm of the score derivative over separate token logits is 2 Σ(1 − pᵢ). The product of the pᵢ is exp(s). The union bound gives a lower limit 2(1 − exp(s)) and the arithmetic–geometric mean inequality gives an upper limit 2k(1 − exp(s/k)). They coincide for a single token. Multiply both by the absolute derivative of the training loss with respect to that view's score. Autograd on the original detached-teacher loss checked each derivative. Multiply each pair by the active coefficient divided by that update's global pair count, sum and average over all scheduled updates in the window.

The ranges below are in units of 0.001 per update. They treat logged scores as exact and each position and response as a separate input. The ranges describe uncertainty in how surprisal is distributed across tokens. They are neither sampling intervals nor bounds on gradients after shared parameters or optimizer clipping. A share uses the lower limit for its numerator group and the upper limit for the complementary group at one end, and the reverse at the other. No held-out results, validation labels or model selection enter these calculations.

### Updates 151–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 51002 | 5120 | 13758 | 846 | 99.26 | 41,938/50,888 | 26,036/36,284 | 31,875/41,768 | 11741 |
| First diagnosis | 11374 | 304 | 4204 | 209 | 93.33 | 6,683/11,360 | 5,364/10,110 | 6,039/11,132 | 1113 |
| Binary findings | 39628 | 4816 | 9554 | 637 | 99.46 | 35,255/39,528 | 20,672/26,174 | 25,836/30,636 | 10628 |
| Derm7pt finding | 11988 | 1546 | 1795 | 184 | 96.41 | 9,883/11,912 | 7,995/10,153 | 8,433/10,734 | 4233 |
| SkinCon | 20566 | 2611 | 6810 | 389 | 99.41 | 18,343/20,547 | 11,959/15,126 | 16,150/18,469 | 5852 |
| IU-Xray | 7074 | 659 | 949 | 64 | 99.93 | 7,029/7,069 | 718/895 | 1,253/1,433 | 543 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 23.14 | 0.34249–0.37375 | 0.59006–0.63201 | 0.84798–0.94385 | 29.63–32.58 | 26.98–29.03 | 27.97–31.31 |
| First diagnosis | 19.76 | 0.15724–0.17219 | 0.27167–0.29082 | 0.39443–0.4376 | 16.73–19.23 | 17.08–18.73 | 18.20–20.77 |
| Binary findings | 24.11 | 0.18525–0.20156 | 0.31839–0.34119 | 0.45355–0.50625 | 40.50–44.07 | 35.36–37.89 | 36.34–40.57 |
| Derm7pt finding | 14.97 | 0.11012–0.12138 | 0.16472–0.18323 | 0.27173–0.30542 | 40.03–44.12 | 34.62–38.51 | 37.91–42.61 |
| SkinCon | 33.11 | 0.07207–0.076604 | 0.14051–0.14447 | 0.16846–0.18508 | 43.04–45.74 | 35.81–36.82 | 35.19–38.66 |
| IU-Xray | 13.42 | 0.0030535–0.0035822 | 0.013164–0.013498 | 0.013356–0.015747 | 2.47–2.90 | 40.45–41.47 | 19.50–22.99 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

### Updates 251–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 39856 | 4065 | 10648 | 668 | 99.39 | 34,121/39,768 | 21,289/27,889 | 25,786/32,163 | 9966 |
| First diagnosis | 9069 | 301 | 3352 | 143 | 95.41 | 6,445/9,061 | 5,249/8,077 | 5,870/8,901 | 1113 |
| Binary findings | 30787 | 3764 | 7296 | 525 | 99.52 | 27,676/30,707 | 16,040/19,812 | 19,916/23,262 | 8853 |
| Derm7pt finding | 9284 | 1193 | 1363 | 148 | 97.34 | 7,892/9,217 | 6,396/7,655 | 6,662/8,143 | 3778 |
| SkinCon | 15993 | 2028 | 5255 | 329 | 99.47 | 14,289/15,980 | 9,101/11,500 | 12,402/14,168 | 4628 |
| IU-Xray | 5510 | 543 | 678 | 48 | 99.96 | 5,495/5,510 | 543/657 | 852/951 | 447 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 22.79 | 0.24226–0.26355 | 0.42351–0.44764 | 0.61132–0.6743 | 33.62–36.72 | 28.07–29.72 | 30.23–33.47 |
| First diagnosis | 19.73 | 0.081349–0.088529 | 0.15567–0.16202 | 0.22527–0.24398 | 19.60–22.22 | 17.10–17.98 | 20.03–22.24 |
| Binary findings | 23.70 | 0.16091–0.17502 | 0.26784–0.28562 | 0.38605–0.43032 | 40.61–44.17 | 34.28–36.55 | 35.97–40.09 |
| Derm7pt finding | 14.68 | 0.08637–0.096002 | 0.11496–0.12885 | 0.20823–0.23672 | 38.24–42.50 | 30.42–34.09 | 34.14–38.81 |
| SkinCon | 32.86 | 0.071234–0.075039 | 0.14364–0.14741 | 0.16712–0.18221 | 45.76–48.20 | 36.57–37.53 | 39.13–42.66 |
| IU-Xray | 12.30 | 0.0033093–0.0039768 | 0.0092455–0.0093714 | 0.010699–0.011399 | 0.71–0.85 | 51.34–52.04 | 23.43–24.97 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

### Updates 401–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 22725 | 2498 | 6023 | 343 | 99.47 | 19,925/22,686 | 12,338/15,729 | 15,189/18,460 | 5004 |
| First diagnosis | 5215 | 291 | 1917 | 72 | 97.48 | 4,157/5,212 | 3,311/4,624 | 3,742/5,129 | 829 |
| Binary findings | 17510 | 2207 | 4106 | 271 | 99.56 | 15,768/17,474 | 9,027/11,105 | 11,447/13,331 | 4175 |
| Derm7pt finding | 5253 | 671 | 736 | 56 | 98.41 | 4,511/5,225 | 3,649/4,305 | 3,776/4,531 | 2083 |
| SkinCon | 9114 | 1157 | 3019 | 182 | 99.29 | 8,129/9,106 | 5,098/6,461 | 7,206/8,275 | 1876 |
| IU-Xray | 3143 | 379 | 351 | 33 | 99.97 | 3,128/3,143 | 280/339 | 465/525 | 216 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 22.63 | 0.19792–0.21309 | 0.36337–0.3806 | 0.48867–0.53309 | 41.30–44.52 | 30.82–32.32 | 34.56–37.83 |
| First diagnosis | 19.87 | 0.052509–0.05637 | 0.10611–0.10923 | 0.14786–0.15768 | 30.93–33.67 | 19.73–20.54 | 27.79–30.27 |
| Binary findings | 23.45 | 0.14541–0.15672 | 0.25726–0.27137 | 0.3408–0.37541 | 44.99–48.49 | 35.26–37.20 | 37.36–41.16 |
| Derm7pt finding | 14.01 | 0.067864–0.075475 | 0.10573–0.11538 | 0.1543–0.17347 | 42.76–47.56 | 36.09–39.39 | 34.29–38.55 |
| SkinCon | 33.12 | 0.07176–0.074294 | 0.1444–0.14879 | 0.17645–0.19116 | 51.40–53.22 | 33.53–34.55 | 41.46–44.92 |
| IU-Xray | 11.17 | 0.0057868–0.0069548 | 0.0071276–0.0072008 | 0.010056–0.010785 | 0.65–0.78 | 57.78–58.37 | 14.21–15.24 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

Sixteen tests included 960 view-level checks with synthetic logits and the original loss. An independent NumPy reduction verified 1,881 fields across these tables. Source revision bdb0fc51e0fc1d05d208412b207a39487a814e63 under scripts/score_sensitivity. Source digest a1aedeb1497abb80d8251f31a1cb3afc979b0f5ee8151f4b55e12f4d62a8c785. Rank receipts ce715047ef743e9f56c92e2b722b049415b6708a990ce6fbb4d193596b124a3c. Training audit 7b2bbaf226feb0a386cb2261cf7ccf7acd863a9372d1b0e6f8086ab6d6407dba. Aggregate 7081edda95f138d7dc68a008952098f47431604dd996316a3ca07cda864a8ae4.

## Bind six MedGemma-4B adapters to the fixed development contexts · 2026-12-25T01:49:51Z

The archived prompts and both donor texts remain fixed. The six adapters agree with the previously bound training comparison. Binding 82533690e705084995d48f6badaf53e37edb52bad0912d4fd0db008dead0f1a8.

| Condition | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| Warmup | 150 | 84fa08bb4027987bf9e2c953d2accd98f9de2daa10cc5f965134dfd1758e121b |
| TASK-027 endpoint | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| mg4_anchor_hybrid_g020 | 600 | e5f6a8b659b8325bc11683ad38ab10ed2cb992e1d8b39e44afb1f1f7d455cac8 |
| mg4_anchor_hybrid_g040 | 600 | 6c6b4b3bba19f37dfef39fa7b170d4c92d80375c28e4110fba722f78bd2c8fe5 |
| Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| CausalDDx-GRPO-only (ontology) | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |

## Check matched first and final training mentions for mg4 · 2026-12-25T02:09:47Z

All six readbacks used only training data. The projection retained 141 of 141 assigned responses across 10 distinct training prompts. Each row averages the responses within a prompt, then gives all prompts equal weight. TASK-026 rows use the corresponding source arm on each draw. Each delta compares the same input and edits. ΔP is placebo minus cited probability in percentage points. NLL is in nats. The cap columns give percentage points for differences. The omit-one range shows sensitivity to individual prompts.

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 10 | 141 | 0.33524 | -0.322 | [-0.757, +0.090] | +0.000 | 10.00 | 0.00 |
| TASK-026 at 600 | 10 | 141 | 0.17606 | -0.542 | [-0.882, -0.077] | +1.795 | 1.54 | 0.77 |
| TASK-027 at 150 | 10 | 141 | 0.40942 | -0.020 | [-0.709, +0.323] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 10 | 141 | 0.43269 | +6.326 | [+3.313, +7.268] | -0.000 | 10.00 | 10.00 |
| Outcome-GRPO | 10 | 141 | 0.00374 | +0.024 | [-0.139, +0.200] | +0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 10 | 141 | 0.00938 | +0.276 | [-0.378, +0.719] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 150 | 10 | 141 | 0.02327 | +6.345 | [+2.990, +7.149] | -0.000 | 10.00 | 10.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 10 | 141 | -0.15917 | -0.220 | [-0.545, -0.008] | +1.795 | -8.46 | 0.77 |
| TASK-027 at 600 minus Outcome-GRPO | 10 | 141 | 0.42895 | +6.301 | [+3.319, +7.258] | -0.000 | 10.00 | 10.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 141 | 0.42331 | +6.050 | [+3.020, +6.919] | -0.000 | 10.00 | 10.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 10 | 141 | 0.25663 | +6.868 | [+4.036, +7.634] | -1.795 | 8.46 | 9.23 |

| Slice | Condition | Prompts | Draws | First ΔP | Draw-weighted ΔP | Initial token ΔP | Reordered ΔP |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| all | TASK-027 at 600 | 10 | 141 | +6.326 | +6.841 | +6.326 | +6.326 |
| all | TASK-027 at 600 minus TASK-027 at 150 | 10 | 141 | +6.345 | +6.576 | +6.345 | +6.345 |
| all | TASK-027 at 600 minus Outcome-GRPO | 10 | 141 | +6.301 | +6.959 | +6.301 | +6.301 |
| all | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 141 | +6.050 | +6.538 | +6.050 | +6.050 |
| negative | TASK-027 at 600 | 10 | 126 | +11.681 | +7.273 | +11.681 | +11.681 |
| negative | TASK-027 at 600 minus TASK-027 at 150 | 10 | 126 | +13.297 | +7.839 | +13.297 | +13.297 |
| negative | TASK-027 at 600 minus Outcome-GRPO | 10 | 126 | +11.678 | +7.412 | +11.678 | +11.678 |
| negative | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 126 | +14.038 | +7.877 | +14.038 | +14.038 |
| positive | TASK-027 at 600 | 1 | 15 | +3.209 | +3.209 | +3.209 | +3.209 |
| positive | TASK-027 at 600 minus TASK-027 at 150 | 1 | 15 | -4.036 | -4.036 | -4.036 | -4.036 |
| positive | TASK-027 at 600 minus Outcome-GRPO | 1 | 15 | +3.148 | +3.148 | +3.148 | +3.148 |
| positive | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 1 | 15 | -4.707 | -4.707 | -4.707 | -4.707 |
| specific | TASK-027 at 600 | 9 | 140 | +7.120 | +6.895 | +7.120 | +7.120 |
| specific | TASK-027 at 600 minus TASK-027 at 150 | 9 | 140 | +6.889 | +6.612 | +6.889 | +6.889 |
| specific | TASK-027 at 600 minus Outcome-GRPO | 9 | 140 | +7.258 | +7.025 | +7.258 | +7.258 |
| specific | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 9 | 140 | +6.919 | +6.597 | +6.919 | +6.919 |

### Responses from mg4_anchor_hybrid_g020

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 10 | 70 | 0.34792 | -0.404 | [-0.873, +0.335] | +0.000 | 10.00 | 0.00 |
| TASK-026 at 600 | 10 | 70 | 0.08711 | -0.677 | [-1.236, +0.056] | +3.671 | 0.00 | 0.00 |
| TASK-027 at 150 | 10 | 70 | 0.40697 | +0.016 | [-0.659, +0.432] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 10 | 70 | 0.43176 | +3.550 | [+2.426, +4.123] | -0.000 | 10.00 | 10.00 |
| Outcome-GRPO | 10 | 70 | 0.00374 | +0.185 | [+0.040, +0.338] | +0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 10 | 70 | 0.01005 | +0.537 | [-0.152, +0.936] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 150 | 10 | 70 | 0.02479 | +3.534 | [+1.994, +4.256] | -0.000 | 10.00 | 10.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 10 | 70 | -0.26080 | -0.273 | [-0.982, +0.026] | +3.671 | -10.00 | 0.00 |
| TASK-027 at 600 minus Outcome-GRPO | 10 | 70 | 0.42802 | +3.365 | [+2.212, +3.996] | -0.000 | 10.00 | 10.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 70 | 0.42171 | +3.013 | [+1.490, +3.748] | -0.000 | 10.00 | 10.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 10 | 70 | 0.34465 | +4.227 | [+3.074, +4.832] | -3.671 | 10.00 | 10.00 |

### Responses from mg4_anchor_hybrid_g040

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 9 | 71 | 0.07134 | -0.036 | [-0.462, +0.432] | +0.000 | 0.00 | 0.00 |
| TASK-026 at 600 | 9 | 71 | 0.20297 | +0.022 | [-0.102, +0.145] | +0.016 | 3.17 | 1.59 |
| TASK-027 at 150 | 9 | 71 | 0.23548 | +0.168 | [-0.595, +0.693] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 9 | 71 | 0.00739 | +10.100 | [+4.307, +11.692] | -0.000 | 0.00 | 0.00 |
| Outcome-GRPO | 9 | 71 | 0.00074 | -0.312 | [-0.355, -0.116] | +0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 9 | 71 | 0.00836 | -0.075 | [-0.783, +0.450] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 150 | 9 | 71 | -0.22809 | +9.932 | [+3.614, +11.276] | -0.000 | 0.00 | 0.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 9 | 71 | 0.13163 | +0.059 | [-0.340, +0.403] | +0.016 | 3.17 | 1.59 |
| TASK-027 at 600 minus Outcome-GRPO | 9 | 71 | 0.00665 | +10.412 | [+4.552, +11.808] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 9 | 71 | -0.00097 | +10.175 | [+4.386, +11.533] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 9 | 71 | -0.19558 | +10.078 | [+4.409, +11.600] | -0.016 | -3.17 | -1.59 |

Negative and positive refer to the cited finding. The specific subset excludes the other diagnosis class. The matching-token subset has identical label tokens at both positions. The initial-token column keeps just the first label token. The reordered column swaps the two edited blocks and restores their order for scoring.

The maximum difference from the earlier readback was 0 nats. Reversing the edited blocks and recomputing the label sum gave a maximum difference of 2.3842e-07 nats. SQL independently checked 1,452 reductions. These few prompts document conditional training behavior. Conditioning on correct earlier responses precludes estimating generalization. No held-out prompt, model selection or update was involved. Results 7a3210ad7d64f926a18dd9321d913c2cee2c24b396b204e0e15ebab8fbbad592.

## Compare MedGemma-4B diagnosis likelihood under fixed development contexts · 2026-12-25T02:14:19Z

In 181 screened Derm7pt development cases, the primary contrasts compare conditional option NLL averaged over the two fixed donor texts within case. A negative difference favors the endpoint. Label NLL equals conditional option NLL plus the negative log of the listed probability mass. All three are in nats. The last two columns show percentages for levels and percentage points for differences. Forced choice uses the option with the lowest NLL. It does not measure generated first answers.

| Condition | Option NLL [95% CI] | Label NLL | Mass NLL | Label NLL > 2 | Forced choice |
| --- | ---: | ---: | ---: | ---: | ---: |
| Warmup | 1.252 [0.993, 1.537] | 1.257 | 0.005 | 22.65 | 67.68 |
| TASK-027 endpoint | 3.628 [2.699, 4.608] | 3.649 | 0.021 | 29.83 | 69.34 |
| mg4_anchor_hybrid_g020 | 1.852 [1.405, 2.332] | 1.864 | 0.012 | 24.03 | 68.78 |
| mg4_anchor_hybrid_g040 | 2.821 [2.149, 3.545] | 2.831 | 0.010 | 26.80 | 67.96 |
| Outcome-GRPO | 3.097 [2.310, 3.932] | 3.098 | 0.000 | 24.86 | 67.40 |
| CausalDDx-GRPO-only (ontology) | 2.965 [2.182, 3.805] | 2.966 | 0.001 | 26.80 | 69.61 |
| Endpoint − CausalDDx-GRPO-only (ontology) | 0.662 [0.363, 0.963] | 0.683 | 0.021 | 3.04 | -0.28 |
| Endpoint − Outcome-GRPO | 0.530 [0.165, 0.896] | 0.551 | 0.021 | 4.97 | 1.93 |
| Endpoint − Warmup | 2.376 [1.682, 3.101] | 2.392 | 0.016 | 7.18 | 1.66 |
| Endpoint − mg4_anchor_hybrid_g020 | 1.776 [1.252, 2.325] | 1.785 | 0.009 | 5.80 | 0.55 |
| Endpoint − mg4_anchor_hybrid_g040 | 0.807 [0.392, 1.241] | 0.818 | 0.011 | 3.04 | 1.38 |

### Paired conditional option NLL differences

Each contrast subtracts the indicated reference from the endpoint. Process means CausalDDx-GRPO-only (ontology). Outcome means Outcome-GRPO. The last Derm7pt context subtracts the direct contrast from the donor mean contrast. Distinct requires two different image paths. Positive slices contain only reference positives.

| Development group | Context | n | vs process | vs outcome | vs warmup |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Donor mean | 181 | 0.662 [0.363, 0.963] | 0.530 [0.165, 0.896] | 2.376 [1.682, 3.101] |
| Derm7pt | Outcome text | 181 | 0.651 [0.351, 0.954] | 0.586 [0.219, 0.947] | 2.388 [1.698, 3.109] |
| Derm7pt | Process text | 181 | 0.674 [0.372, 0.976] | 0.475 [0.095, 0.852] | 2.364 [1.666, 3.093] |
| Derm7pt | Direct | 181 | -1.127 [-1.449, -0.820] | 1.490 [1.089, 1.895] | 2.579 [1.966, 3.216] |
| Derm7pt | Donor mean − direct | 181 | 1.790 [1.435, 2.148] | -0.960 [-1.372, -0.556] | -0.203 [-0.743, 0.368] |
| Derm7pt_distinct | Donor mean | 176 | 0.627 [0.343, 0.928] | 0.500 [0.134, 0.876] | 2.263 [1.577, 3.000] |
| Derm7pt_malignant | Donor mean | 63 | 0.187 [-0.331, 0.708] | -0.679 [-1.230, -0.169] | 3.089 [1.735, 4.578] |
| Derm7pt_melanoma | Donor mean | 56 | 0.006 [-0.538, 0.546] | -1.004 [-1.575, -0.480] | 3.254 [1.725, 4.892] |
| SkinCon | Direct | 301 | -0.765 [-1.092, -0.461] | -0.442 [-0.687, -0.214] | 0.065 [-0.053, 0.190] |
| SkinCon_positive | Direct | 138 | -0.481 [-0.929, -0.098] | 0.099 [-0.127, 0.310] | 0.422 [0.226, 0.653] |
| IU-Xray | Direct | 91 | -0.291 [-0.794, 0.072] | -0.159 [-0.654, 0.190] | 0.224 [-0.055, 0.605] |
| IU-Xray_positive | Direct | 13 | 0.097 [-0.923, 1.213] | 0.866 [0.000, 2.136] | 1.514 [-0.002, 4.141] |

### Numerical consistency

The first two rows compare archived direct scores with grouped separate roots on the same three archived adapters, split according to the historical batching layout. The last row compares grouped separate roots with the shared first-token calculation across all six adapters and contexts. Counts include repeated cases across adapters and donor texts. The largest absolute change is per option in nats. Net correct is the change in count. Threshold crossings use reference label NLL above 2. Ties and sums above 1 + 1e-6 refer to the second calculation.

| Comparison | Cases | Options | Max change | Choice changes | Net correct | Crossings | Ties | Excess |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Archive split → grouped | 414 | 1638 | 6.75 | 0 | 0 | 0 | 0 | 0 |
| Archive together → grouped | 1305 | 3429 | 14.125 | 0 | 0 | 1 | 2 | 0 |
| Grouped → shared root | 5610 | 20994 | 7.6294e-06 | 0 | 0 | 0 | 24 | 0 |

Independent checks covered 1,320 estimates including both limits and 24 numerical comparisons. The maximum absolute discrepancy in estimates and limits was 2.949e-13. The 10,000 paired draws stratify by target. Intervals are pointwise and conditional on these adapters. Re-encoded fixed text can change context and is separate from the sampled training spans. The findings do not select a checkpoint, change archived results or isolate one training factor. Seal 8ce921fb5bf6dc5c419aa6c7f1afb1fbd9a39422456575e181604de67ac6a887. Estimates bec004fb89780a37f2d126c71d6a9bbb1a5b4cfc7f2eb0b5659cf53cb3ecd03f. Audit 7c2fa6e361a033dd41be1caf008d34eafec1a9a4be33cceec0c1fa0aed1da33b.

## Verify first answers for mg4_ddx_anchor_p125_g025 · 2026-12-25T02:14:54Z

MedGemma-4B with CausalDDx-DDxSpan-p125-g025-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 906 invalid responses and the structured prompt yielded 1. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 305 | 11.39 | 14.88 | 18.60 | 22.77 | — | — |
| Derm7pt | structured | 395 | 1 | 69.62 | 55.87 | 55.92 | 57.43 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 69.62 | 55.87 | 55.70 | 57.43 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 79.71 | — | 38.87 | — | 94.87 | 46.52 |
| Derm7pt checklist | structured | 2765 | 0 | 80.07 | — | 40.98 | — | 94.53 | 48.65 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 80.07 | — | 40.98 | — | 94.53 | 48.65 |
| SkinCon | raw | 31008 | 2 | 92.91 | — | 27.52 | — | 93.70 | 59.82 |
| SkinCon | structured | 31008 | 0 | 91.63 | — | 26.50 | — | 92.30 | 55.87 |
| SkinCon | structured-closed-retry | 31008 | 0 | 91.63 | — | 26.50 | — | 92.30 | 55.87 |
| IU-Xray | raw | 607 | 0 | 97.69 | — | 55.05 | — | 99.46 | 85.11 |
| IU-Xray | structured | 607 | 0 | 97.69 | — | 55.38 | — | 99.64 | 84.78 |
| IU-Xray | structured-closed-retry | 607 | 0 | 97.69 | — | 55.38 | — | 99.64 | 84.78 |
| MedThinkVQA | raw | 720 | 118 | 35.83 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.89 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.89 | — | — | — | — | — |
| DDI | raw | 656 | 133 | 61.13 | 48.16 | 53.77 | 21.05 | — | — |
| DDI V–VI | raw | 207 | 50 | 57.97 | 44.28 | 50.61 | 18.75 | — | — |
| DDI | structured | 656 | 0 | 66.92 | 64.57 | 62.05 | 59.65 | — | — |
| DDI V–VI | structured | 207 | 0 | 65.70 | 58.04 | 56.79 | 43.75 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 66.92 | 64.57 | 62.05 | 59.65 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 65.70 | 58.04 | 56.79 | 43.75 | — | — |
| Fitzpatrick17k | raw | 3000 | 348 | 57.17 | 57.17 | 57.07 | 30.00 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 76.10 | 76.10 | 75.89 | 66.80 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 76.10 | 76.10 | 75.89 | 66.80 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Prediction set effddab0a43fd2f58fd19c95826cf1a8d29c92fb05d038d3ba4a2f1476d44335. Clinical replay 60b871aa297b1c753532d4068e800fc4cadd532bb98bca6d5e3fe4cdc446cbe6.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | eaab8a983fa21ac4eb7aafbf8ab7b4914788cc24f91bb1ce9a55f111ba975a05 | 8b50b9e7cb0c6b58370c4173da22cca361559c06b8f939e8d71a467f3fecc7ef | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | e31fa61c9647f341af068f755f11692257bfb986f7057646e1b70ee1e9c6e560 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c664d20d1541b07b2400a1aa530684498da86da7bf91b14b47a5170c9956ae5b | 5dcff870dd361fc33c8ffab10cbd1bb3585ffdf1fb98814c5e3c71541670b121 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 8038821e62bbf0f10752d59fe6fc8265ab51aefc58c4ed99ccfe2c89c7a13a50 | 533b378f84de1aaa0042e26837ee04bd341ddfe112ce9b0dc3c87cb309957d02 | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | e9fb50de3bf83fd9c2fa5d8f4078f77fb9fec0832bc09fc07fd4da8bcb3af9fe | 23322b1563f623eb648a1f0288b51cfa3add784cdf76b7605dfec7b4798a9f16 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | bf0603f969d2ed2febaa937563e59efa2df23e7f0bc72b699dbd5179f5c63eac | 75152bdc3713deb0e700998648627b56c201eb6354eb41daba30686d6d39871a | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 4e3aba201c476b123d03210638ca626280bfe833900384ae6014b61e37d6cb72 | fbbff3f7df62dd698b8c72f1a5e888c526b8d914acb82d6696df6acadca319b0 | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Start q9_ddx_anchor_p250_g045 · 2026-12-25T02:15:22Z

The 70-hour guard registered q9_ddx_anchor_p250_g045 at 2026-12-25T02:15:17.794991+00:00 with registered training source 2ace519e3baafec10ae1b9ead65ab99f0780e970. The launch revision is 2ace519e3baafec10ae1b9ead65ab99f0780e970. Three rollout engines serving four logical queues and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and a binding coefficient of zero through 200, then 0.045 from 201 through 600. The intact NLL weight inside binding is 0.50. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.

## Pair clinical outcomes for mg4_ddx_anchor_p125_g025 · 2026-12-25T02:15:57Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 9d18761d52a06d08912e093e86a133265ded079d1d450822fd620e031ff95089.

### MedGemma CausalDDx first diagnosis (0.125, 0.025) minus MedGemma Outcome-GRPO

Internal IDs `mg4_ddx_anchor_p125_g025` and `mg4_outcome_acl_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.78, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 55.62 | +0.25 [-6.40, +6.55] |
| Derm7pt | Macro F1 | 395 | 395 | 55.92 | 54.40 | +1.51 [-4.61, +7.21] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 52.48 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 54.26 | -5.61 [-8.51, -2.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 91.19 | +3.34 [+2.42, +4.32] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 59.97 | -4.11 [-4.83, -3.37] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 93.55 | -1.25 [-1.47, -1.04] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 62.92 | -0.08 [-0.69, +0.54] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 92.70 | +0.15 [-0.00, +0.31] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 25.85 | -11.82 [-14.78, -8.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 96.64 | -6.33 [-7.08, -5.59] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.33 | +1.45 [-2.47, +5.64] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.10 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.36, +1.53] |
| DDI | Acc | 656 | 656 | 66.92 | 66.16 | +0.76 [-2.13, +3.51] |
| DDI | BAcc | 656 | 656 | 64.57 | 61.97 | +2.60 [-0.71, +6.04] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 53.22 | +6.43 [+0.58, +12.64] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-3.86, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.91 | +3.12 [-3.55, +10.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 37.50 | +6.25 [-6.00, +19.05] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 76.77 | -0.67 [-1.77, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 76.77 | -0.67 [-1.76, +0.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 66.47 | +0.33 [-1.40, +2.08] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 11.39 | 0.76 | +10.63 [+7.59, +13.67] |
| Derm7pt | BAcc | 395 | 395 | 14.88 | 1.65 | +13.23 [+8.55, +18.30] |
| Derm7pt | Macro F1 | 395 | 395 | 18.60 | 2.88 | +15.72 [+10.51, +21.14] |
| Derm7pt | Sensitivity | 395 | 395 | 22.77 | 1.98 | +20.79 [+12.87, +28.71] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.52 | 56.15 | -9.63 [-12.87, -6.52] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 88.82 | +6.05 [+4.85, +7.34] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 58.12 | +1.70 [+1.06, +2.34] |
| SkinCon | Specificity | 31008 | 644 | 93.70 | 92.71 | +0.99 [+0.83, +1.16] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.60 | 60.76 | +1.84 [+1.18, +2.49] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.78 | 91.67 | +1.12 [+0.93, +1.31] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.96 | 27.13 | -1.17 [-4.20, +1.58] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.47 | +0.52 [+0.25, +0.81] |
| IU-Xray | Positive F1 | 607 | 338 | 85.11 | 85.71 | -0.61 [-5.11, +3.41] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.10 | +0.36 [+0.00, +0.91] |
| MedThinkVQA | Acc | 720 | 720 | 35.83 | 18.89 | +16.94 [+14.17, +19.72] |
| DDI | Acc | 656 | 656 | 61.13 | 57.77 | +3.35 [+0.91, +5.79] |
| DDI | BAcc | 656 | 656 | 48.16 | 45.32 | +2.84 [+0.48, +5.28] |
| DDI | Sensitivity | 656 | 656 | 21.05 | 19.30 | +1.75 [-1.89, +5.68] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 54.11 | +3.86 [-0.97, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 44.28 | 43.22 | +1.06 [-3.39, +5.03] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 22.92 | -4.17 [-10.87, +0.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.17 | 54.73 | +2.43 [+1.17, +3.67] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.17 | 54.73 | +2.43 [+1.19, +3.68] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.00 | 29.93 | +0.07 [-1.71, +1.84] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.62 | +0.00 [-2.78, +3.04] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 55.62 | +0.25 [-6.40, +6.55] |
| Derm7pt | Macro F1 | 395 | 395 | 55.70 | 54.40 | +1.29 [-4.77, +6.93] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 52.48 | +4.95 [+0.99, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 54.26 | -5.61 [-8.51, -2.99] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 91.19 | +3.34 [+2.42, +4.32] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 59.97 | -4.11 [-4.83, -3.37] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 93.55 | -1.25 [-1.47, -1.04] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 62.92 | -0.08 [-0.69, +0.54] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 92.70 | +0.15 [-0.00, +0.31] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 25.85 | -11.82 [-14.78, -8.90] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 96.64 | -6.33 [-7.08, -5.59] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.33 | +1.45 [-2.47, +5.64] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.10 | +0.54 [+0.00, +1.24] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.36, +1.53] |
| DDI | Acc | 656 | 656 | 66.92 | 66.16 | +0.76 [-2.13, +3.51] |
| DDI | BAcc | 656 | 656 | 64.57 | 61.97 | +2.60 [-0.71, +6.04] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 53.22 | +6.43 [+0.58, +12.64] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-3.86, +6.76] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.91 | +3.12 [-3.55, +10.09] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 37.50 | +6.25 [-6.00, +19.05] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 76.77 | -0.67 [-1.77, +0.40] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 76.77 | -0.67 [-1.76, +0.40] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 66.47 | +0.33 [-1.40, +2.08] |

### MedGemma CausalDDx first diagnosis (0.125, 0.025) minus MedGemma CausalDDx-GRPO-only (ontology)

Internal IDs `mg4_ddx_anchor_p125_g025` and `mg4_sonly_ont_v2`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.63 | -1.01 [-3.29, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 58.05 | -2.18 [-7.09, +2.75] |
| Derm7pt | Macro F1 | 395 | 395 | 55.92 | 57.41 | -1.49 [-6.97, +3.42] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 53.53 | -4.88 [-7.90, -2.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 92.64 | +1.89 [+1.10, +2.73] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 49.82 | +6.05 [+5.32, +6.78] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.84 | +2.46 [+2.22, +2.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 63.30 | -0.45 [-1.14, +0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 93.12 | -0.27 [-0.45, -0.09] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 8.72 | +5.31 [+3.33, +7.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 77.97 | +12.34 [+11.51, +13.17] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.87 | +0.91 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.46 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.08, +1.25] |
| DDI | Acc | 656 | 656 | 66.92 | 64.18 | +2.74 [+0.46, +5.03] |
| DDI | BAcc | 656 | 656 | 64.57 | 61.20 | +3.37 [+0.79, +6.03] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 54.97 | +4.68 [+0.52, +9.25] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-2.90, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.19 | +3.85 [-2.10, +10.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 35.42 | +8.33 [-2.44, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 76.67 | -0.57 [-1.40, +0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 76.67 | -0.57 [-1.39, +0.25] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 67.60 | -0.80 [-2.08, +0.46] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 11.39 | 1.77 | +9.62 [+6.84, +12.41] |
| Derm7pt | BAcc | 395 | 395 | 14.88 | 1.39 | +13.49 [+8.60, +18.84] |
| Derm7pt | Macro F1 | 395 | 395 | 18.60 | 2.52 | +16.08 [+10.92, +21.41] |
| Derm7pt | Sensitivity | 395 | 395 | 22.77 | 6.93 | +15.84 [+8.91, +22.77] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.52 | 54.41 | -7.89 [-11.30, -4.67] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 90.71 | +4.16 [+3.17, +5.26] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 59.36 | +0.45 [-0.17, +1.10] |
| SkinCon | Specificity | 31008 | 644 | 93.70 | 93.37 | +0.32 [+0.17, +0.49] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.60 | 62.38 | +0.23 [-0.40, +0.86] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.78 | 92.54 | +0.25 [+0.08, +0.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.96 | 25.71 | +0.25 [-2.28, +2.68] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.39 | +0.60 [+0.30, +0.93] |
| IU-Xray | Positive F1 | 607 | 338 | 85.11 | 85.42 | -0.31 [-3.57, +2.56] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 35.83 | 19.03 | +16.81 [+13.89, +19.72] |
| DDI | Acc | 656 | 656 | 61.13 | 68.29 | -7.16 [-9.91, -4.42] |
| DDI | BAcc | 656 | 656 | 48.16 | 51.30 | -3.14 [-6.05, -0.21] |
| DDI | Sensitivity | 656 | 656 | 21.05 | 15.79 | +5.26 [+0.55, +10.24] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 66.67 | -8.70 [-14.01, -3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 44.28 | 48.49 | -4.21 [-9.40, +1.23] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-4.08, +12.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.17 | 57.03 | +0.13 [-1.03, +1.33] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.17 | 57.03 | +0.13 [-1.04, +1.30] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.00 | 27.07 | +2.93 [+1.19, +4.67] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 70.63 | -1.01 [-3.29, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 58.05 | -2.18 [-7.09, +2.75] |
| Derm7pt | Macro F1 | 395 | 395 | 55.70 | 57.41 | -1.71 [-7.17, +3.18] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 54.46 | +2.97 [-0.99, +7.92] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 53.53 | -4.88 [-7.90, -2.03] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 92.64 | +1.89 [+1.10, +2.73] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 49.82 | +6.05 [+5.32, +6.78] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 89.84 | +2.46 [+2.22, +2.71] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 63.30 | -0.45 [-1.14, +0.24] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 93.12 | -0.27 [-0.45, -0.09] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 8.72 | +5.31 [+3.33, +7.25] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 77.97 | +12.34 [+11.51, +13.17] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.87 | +0.91 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.46 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-2.08, +1.25] |
| DDI | Acc | 656 | 656 | 66.92 | 64.18 | +2.74 [+0.46, +5.03] |
| DDI | BAcc | 656 | 656 | 64.57 | 61.20 | +3.37 [+0.79, +6.03] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 54.97 | +4.68 [+0.52, +9.25] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 64.25 | +1.45 [-2.90, +5.80] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 54.19 | +3.85 [-2.10, +10.11] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 35.42 | +8.33 [-2.44, +20.00] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 76.67 | -0.57 [-1.40, +0.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 76.67 | -0.57 [-1.39, +0.25] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 67.60 | -0.80 [-2.08, +0.46] |

### MedGemma CausalDDx first diagnosis (0.125, 0.025) minus MedGemma CausalDDx-v1

Internal IDs `mg4_ddx_anchor_p125_g025` and `mg4_cfbind_obs_g015_v3`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 67.85 | +1.77 [-1.27, +4.81] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 54.42 | +1.44 [-3.94, +6.86] |
| Derm7pt | Macro F1 | 395 | 395 | 55.92 | 46.66 | +9.26 [+2.71, +15.08] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 53.47 | +3.96 [-1.98, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 52.25 | -3.61 [-6.27, -1.15] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 91.00 | +3.53 [+2.60, +4.57] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 57.84 | -1.98 [-2.67, -1.28] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.81 | -0.51 [-0.71, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 62.05 | +0.79 [+0.14, +1.45] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 92.40 | +0.45 [+0.27, +0.62] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 21.44 | -7.41 [-9.91, -4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 94.27 | -3.96 [-4.59, -3.34] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 85.42 | -0.63 [-5.25, +3.46] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.28 | +0.36 [+0.00, +0.90] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-1.94, +1.11] |
| DDI | Acc | 656 | 656 | 66.92 | 67.68 | -0.76 [-3.05, +1.52] |
| DDI | BAcc | 656 | 656 | 64.57 | 63.76 | +0.81 [-1.85, +3.54] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 55.56 | +4.09 [-0.57, +8.77] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 66.67 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 57.21 | +0.83 [-4.54, +6.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 39.58 | +4.17 [-5.77, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 75.23 | +0.87 [-0.07, +1.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 75.23 | +0.87 [-0.06, +1.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 63.67 | +3.13 [+1.72, +4.57] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 11.39 | 18.99 | -7.59 [-10.63, -4.56] |
| Derm7pt | BAcc | 395 | 395 | 14.88 | 26.93 | -12.05 [-17.02, -6.55] |
| Derm7pt | Macro F1 | 395 | 395 | 18.60 | 13.63 | +4.96 [-0.24, +10.28] |
| Derm7pt | Sensitivity | 395 | 395 | 22.77 | 34.65 | -11.88 [-20.79, -3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.52 | 51.88 | -5.36 [-8.30, -2.64] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 88.09 | +6.78 [+5.39, +8.28] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 56.82 | +3.00 [+2.26, +3.73] |
| SkinCon | Specificity | 31008 | 644 | 93.70 | 91.99 | +1.71 [+1.52, +1.90] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.60 | 59.70 | +2.91 [+2.18, +3.63] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.78 | 91.03 | +1.76 [+1.55, +1.97] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.96 | 26.84 | -0.88 [-4.53, +2.57] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 95.47 | +1.53 [+1.15, +1.92] |
| IU-Xray | Positive F1 | 607 | 338 | 85.11 | 86.00 | -0.89 [-6.39, +3.98] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 98.92 | +0.54 [+0.00, +1.23] |
| MedThinkVQA | Acc | 720 | 720 | 35.83 | 35.28 | +0.56 [-0.97, +1.94] |
| DDI | Acc | 656 | 656 | 61.13 | 76.07 | -14.94 [-18.14, -11.74] |
| DDI | BAcc | 656 | 656 | 48.16 | 55.80 | -7.64 [-10.77, -4.42] |
| DDI | Sensitivity | 656 | 656 | 21.05 | 13.45 | +7.60 [+2.62, +12.77] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 78.26 | -20.29 [-26.09, -14.49] |
| DDI-V-VI | BAcc | 207 | 207 | 44.28 | 57.49 | -13.21 [-18.68, -7.82] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 18.75 | +0.00 [-8.51, +8.47] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.17 | 55.70 | +1.47 [+0.07, +2.87] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.17 | 55.70 | +1.47 [+0.13, +2.80] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.00 | 16.47 | +13.53 [+11.34, +15.68] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 67.85 | +1.77 [-1.27, +4.81] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 54.42 | +1.44 [-3.94, +6.86] |
| Derm7pt | Macro F1 | 395 | 395 | 55.70 | 46.66 | +9.04 [+2.49, +14.88] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 53.47 | +3.96 [-1.98, +9.90] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 52.25 | -3.61 [-6.27, -1.15] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 91.00 | +3.53 [+2.60, +4.57] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 57.84 | -1.98 [-2.67, -1.28] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.81 | -0.51 [-0.71, -0.30] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 62.05 | +0.79 [+0.14, +1.45] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 92.40 | +0.45 [+0.27, +0.62] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 21.44 | -7.41 [-9.91, -4.97] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 94.27 | -3.96 [-4.59, -3.34] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 85.42 | -0.63 [-5.25, +3.46] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.28 | +0.36 [+0.00, +0.90] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.31 | -0.42 [-1.94, +1.11] |
| DDI | Acc | 656 | 656 | 66.92 | 67.68 | -0.76 [-3.05, +1.52] |
| DDI | BAcc | 656 | 656 | 64.57 | 63.76 | +0.81 [-1.85, +3.54] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 55.56 | +4.09 [-0.57, +8.77] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 66.67 | -0.97 [-5.31, +3.38] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 57.21 | +0.83 [-4.54, +6.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 39.58 | +4.17 [-5.77, +14.58] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 75.23 | +0.87 [-0.07, +1.80] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 75.23 | +0.87 [-0.06, +1.79] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 63.67 | +3.13 [+1.72, +4.57] |

### MedGemma CausalDDx first diagnosis (0.125, 0.025) minus MedGemma CausalDDx-GRPO-only (original)

Internal IDs `mg4_ddx_anchor_p125_g025` and `mg4_sonly_v1`. Left revision 290cda5eeccbee130f987c4ad74a59ae6f196408+088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde. Right revision 290cda5eeccbee130f987c4ad74a59ae6f196408+19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 57.14 | -1.27 [-7.39, +4.58] |
| Derm7pt | Macro F1 | 395 | 395 | 55.92 | 56.02 | -0.10 [-6.16, +5.91] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 47.74 | +0.90 [-1.38, +3.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 94.63 | -0.10 [-0.78, +0.58] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 57.38 | -1.52 [-2.13, -0.91] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.91 | -0.61 [-0.77, -0.46] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 64.06 | -1.22 [-1.88, -0.56] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 93.37 | -0.52 [-0.69, -0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 15.56 | -1.53 [-2.80, -0.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 91.25 | -0.94 [-1.33, -0.54] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.87 | +0.91 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.46 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.17 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 66.92 | 64.18 | +2.74 [+0.76, +4.88] |
| DDI | BAcc | 656 | 656 | 64.57 | 63.09 | +1.48 [-1.19, +4.12] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 60.82 | -1.17 [-6.11, +3.51] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 65.22 | +0.48 [-3.38, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 58.45 | -0.41 [-6.20, +5.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 45.83 | -2.08 [-13.16, +8.70] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 78.07 | -1.97 [-2.83, -1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 78.07 | -1.97 [-2.84, -1.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 70.60 | -3.80 [-5.19, -2.48] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 11.39 | 0.51 | +10.89 [+8.10, +13.92] |
| Derm7pt | BAcc | 395 | 395 | 14.88 | 0.40 | +14.48 [+9.52, +19.93] |
| Derm7pt | Macro F1 | 395 | 395 | 18.60 | 0.78 | +17.82 [+12.58, +23.20] |
| Derm7pt | Sensitivity | 395 | 395 | 22.77 | 1.98 | +20.79 [+12.87, +28.71] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 46.52 | 50.75 | -4.23 [-6.73, -1.96] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.87 | 93.13 | +1.74 [+1.05, +2.48] |
| SkinCon | Positive F1 | 31008 | 644 | 59.82 | 59.23 | +0.58 [-0.05, +1.22] |
| SkinCon | Specificity | 31008 | 644 | 93.70 | 93.36 | +0.34 [+0.19, +0.50] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.60 | 62.16 | +0.44 [-0.21, +1.08] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.78 | 92.49 | +0.29 [+0.12, +0.47] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 25.96 | 26.05 | -0.09 [-2.90, +2.63] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.99 | 96.48 | +0.51 [+0.22, +0.81] |
| IU-Xray | Positive F1 | 607 | 338 | 85.11 | 85.11 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.46 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 35.83 | 17.50 | +18.33 [+15.42, +21.25] |
| DDI | Acc | 656 | 656 | 61.13 | 59.60 | +1.52 [-1.07, +4.12] |
| DDI | BAcc | 656 | 656 | 48.16 | 44.66 | +3.49 [+0.68, +6.44] |
| DDI | Sensitivity | 656 | 656 | 21.05 | 13.45 | +7.60 [+2.86, +12.50] |
| DDI-V-VI | Acc | 207 | 207 | 57.97 | 52.66 | +5.31 [+0.00, +10.63] |
| DDI-V-VI | BAcc | 207 | 207 | 44.28 | 39.37 | +4.91 [-0.94, +10.86] |
| DDI-V-VI | Sensitivity | 207 | 207 | 18.75 | 14.58 | +4.17 [-5.41, +13.95] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 57.17 | 52.23 | +4.93 [+3.67, +6.27] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 57.17 | 52.23 | +4.93 [+3.67, +6.27] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 30.00 | 25.13 | +4.87 [+3.00, +6.72] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 69.62 | 69.87 | -0.25 [-2.78, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.87 | 57.14 | -1.27 [-7.39, +4.58] |
| Derm7pt | Macro F1 | 395 | 395 | 55.70 | 55.87 | -0.18 [-6.54, +5.71] |
| Derm7pt | Sensitivity | 395 | 395 | 57.43 | 50.50 | +6.93 [+1.98, +11.88] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 48.65 | 47.74 | +0.90 [-1.38, +3.19] |
| Derm7pt_findings | Specificity | 2765 | 395 | 94.53 | 94.63 | -0.10 [-0.78, +0.58] |
| SkinCon | Positive F1 | 31008 | 644 | 55.87 | 57.38 | -1.52 [-2.13, -0.91] |
| SkinCon | Specificity | 31008 | 644 | 92.30 | 92.91 | -0.61 [-0.77, -0.46] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 62.84 | 64.06 | -1.22 [-1.88, -0.56] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.85 | 93.37 | -0.52 [-0.69, -0.36] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 14.03 | 15.56 | -1.53 [-2.80, -0.31] |
| SkinCon_unseen | Specificity | 6460 | 644 | 90.31 | 91.25 | -0.94 [-1.33, -0.54] |
| IU-Xray | Positive F1 | 607 | 338 | 84.78 | 83.87 | +0.91 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.46 | +0.18 [+0.00, +0.56] |
| MedThinkVQA | Acc | 720 | 720 | 43.89 | 44.17 | -0.28 [-1.67, +1.11] |
| DDI | Acc | 656 | 656 | 66.92 | 64.18 | +2.74 [+0.76, +4.88] |
| DDI | BAcc | 656 | 656 | 64.57 | 63.09 | +1.48 [-1.19, +4.12] |
| DDI | Sensitivity | 656 | 656 | 59.65 | 60.82 | -1.17 [-6.11, +3.51] |
| DDI-V-VI | Acc | 207 | 207 | 65.70 | 65.22 | +0.48 [-3.38, +4.35] |
| DDI-V-VI | BAcc | 207 | 207 | 58.04 | 58.45 | -0.41 [-6.20, +5.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 43.75 | 45.83 | -2.08 [-13.16, +8.70] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.10 | 78.07 | -1.97 [-2.83, -1.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.10 | 78.07 | -1.97 [-2.84, -1.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 66.80 | 70.60 | -3.80 [-5.19, -2.48] |

## q9_ddx_anchor_p250_g045 step=3 elapsed=0.077h · 2026-12-25T02:20:41Z

Verified 3 optimizer updates and 768 sampled responses. Mean training accuracy was 81.25%, with 0 invalid traces and 0 at the token limit. The ranks generated 46,371 tokens. Mean update time was 21.31 seconds. Highest policy allocation was 41.84 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order b46e91cef40dde279b8c78be29cc39d871a829974b40672b24349d4a119ace35. Adapter 2f62714bd6831de2f0a8a6ab5dad946c6d61887c220b2b3391c9fd02f284d748. Snapshot 8bb8f6d369a0ffa8a33d175b3c05107e1d37f70696b19ae15c43213d36d36ff6 across 17 files. Audit 0fd9a1dedc331e82e0e87c24bc1beb34d2fd209ee2f7e5607e111fbfbf6c5802. Signed rank receipts 447fc09a77caef5d58255a70168ae5b29f160c563201a2b2be59879cd4b29f99.

The independent receipt calculation verified 1,268 directed observations, 0 repeated observations, 47 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 5.14199e-05. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 3 was 0.000. The first 3 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## Distinguish changes in first choice from changes in option log loss on development cases · 2026-12-25T02:23:59Z

This follow-up is exploratory. We saw the MedGemma aggregate development result before asking why conditional log loss increased with little change in first choice. We fixed the same analysis for Qwen before its development readback. There is no fitting, checkpoint selection or update.

For each of 181 Derm7pt development cases we will compare the final adapter with both controls on the same two archived text prefixes. We will count cases where the two models are both correct, make the same error, make different errors, gain a correct choice or lose a correct choice. The calculation uses the first minimum in the fixed option order. We average over both texts within case and give each case equal weight. For each cell we will report its contribution to the overall paired difference.

The target gap is the log ratio of the top option probability to the correct option probability. It is zero when the target has maximum probability. Adding the negative log probability of the top option gives the conditional option NLL. We will also report the multiclass Brier score summed across five options, bounded from 0 to 2. The audit will check the two donors separately and the direct condition. We will use 10,000 paired case resamples stratified by target at seed 2027 and individual 95% percentile intervals. The analysis uses only the sealed development readbacks.

Twelve synthetic tests passed. Two independent executions produced plan 88b13c1d8bddaea268bbc3ff32d894471657cac5aa74f13ea51bfb299c987833. Code c93bf399e4ea4820025b1dae097170a8bc01fa21 on analysis/task027-development-errors.

## Account for MedGemma-4B development log loss by paired choice · 2026-12-25T02:25:20Z

This exploratory comparison uses only 181 screened Derm7pt development cases. It counts 362 paired decisions because each case has two fixed donor texts. All scores condition on the five listed options. The first choice is the first maximum in fixed option order. The two percentage columns measure correct first choices and ties at the maximum.

| Adapter | Option NLL | Target gap | Top NLL | Brier | Accuracy % | Ties % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-027 endpoint | 3.6279 | 3.5956 | 0.0323 | 0.5871 | 69.3370 | 0.8287 |
| CausalDDx-GRPO-only (ontology) | 2.9654 | 2.9016 | 0.0638 | 0.5570 | 69.6133 | 0.0000 |
| Outcome-GRPO | 3.0974 | 3.0052 | 0.0922 | 0.5750 | 67.4033 | 0.8287 |

### Paired contributions

Each row gives the endpoint minus control contribution to the overall difference. It uses all 362 decisions as the denominator. Contributions sum to the total before rounding. A positive target gap change means that the correct option fell further behind the top option on balance. A lower top NLL means more probability on the model’s first choice, even when it is wrong. Brier sums squared errors across classes and ranges from 0 to 2. Lower option NLL and lower Brier are better.

| Control | Decision | Count | Option NLL [95% CI] | Target gap | Top NLL | Brier | Acc pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | Both correct | 240 | -0.0086 [-0.0186, +0.0005] | +0.0000 | -0.0086 | -0.0033 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Same wrong choice | 95 | +0.6524 [+0.3707, +0.9373] | +0.6623 | -0.0099 | +0.0242 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Different wrong choices | 4 | +0.0146 [-0.0040, +0.0409] | +0.0138 | +0.0008 | -0.0003 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Only endpoint correct | 11 | -0.0726 [-0.1588, -0.0138] | -0.0622 | -0.0105 | -0.0351 | +3.0387 |
| CausalDDx-GRPO-only (ontology) | Only control correct | 12 | +0.0768 [+0.0197, +0.1481] | +0.0801 | -0.0033 | +0.0445 | -3.3149 |
| CausalDDx-GRPO-only (ontology) | Total | 362 | +0.6625 [+0.3630, +0.9627] | +0.6941 | -0.0316 | +0.0300 | -0.2762 |
| Outcome-GRPO | Both correct | 225 | -0.0206 [-0.0342, -0.0083] | +0.0000 | -0.0206 | -0.0095 | +0.0000 |
| Outcome-GRPO | Same wrong choice | 80 | +0.5168 [+0.2130, +0.8325] | +0.5325 | -0.0157 | +0.0362 | +0.0000 |
| Outcome-GRPO | Different wrong choices | 12 | +0.0325 [-0.0921, +0.1672] | +0.0304 | +0.0021 | -0.0029 | +0.0000 |
| Outcome-GRPO | Only endpoint correct | 26 | -0.1829 [-0.3101, -0.0857] | -0.1678 | -0.0151 | -0.0930 | +7.1823 |
| Outcome-GRPO | Only control correct | 19 | +0.1847 [+0.0810, +0.3030] | +0.1954 | -0.0108 | +0.0813 | -5.2486 |
| Outcome-GRPO | Total | 362 | +0.5305 [+0.1647, +0.8956] | +0.5905 | -0.0600 | +0.0121 | +1.9337 |

### Differences by context

| Control | Context | Option NLL [95% CI] | Target gap [95% CI] | Top NLL [95% CI] | Brier [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | Donor mean | +0.6625 [+0.3630, +0.9627] | +0.6941 [+0.3922, +0.9959] | -0.0316 [-0.0502, -0.0143] | +0.0300 [-0.0190, +0.0804] |
| Outcome-GRPO | Donor mean | +0.5305 [+0.1647, +0.8956] | +0.5905 [+0.2182, +0.9613] | -0.0600 [-0.0855, -0.0354] | +0.0121 [-0.0585, +0.0827] |
| CausalDDx-GRPO-only (ontology) | Outcome text | +0.6508 [+0.3508, +0.9539] | +0.6872 [+0.3840, +0.9917] | -0.0363 [-0.0572, -0.0175] | +0.0258 [-0.0302, +0.0814] |
| Outcome-GRPO | Outcome text | +0.5864 [+0.2191, +0.9469] | +0.6506 [+0.2749, +1.0207] | -0.0641 [-0.0930, -0.0367] | +0.0329 [-0.0345, +0.1005] |
| CausalDDx-GRPO-only (ontology) | Process text | +0.6742 [+0.3724, +0.9759] | +0.7010 [+0.3978, +1.0035] | -0.0268 [-0.0465, -0.0079] | +0.0343 [-0.0116, +0.0826] |
| Outcome-GRPO | Process text | +0.4746 [+0.0952, +0.8518] | +0.5304 [+0.1492, +0.9144] | -0.0558 [-0.0830, -0.0290] | -0.0087 [-0.0897, +0.0729] |
| CausalDDx-GRPO-only (ontology) | Direct | -1.1273 [-1.4493, -0.8199] | -1.1510 [-1.4801, -0.8386] | +0.0237 [-0.0017, +0.0503] | -0.1107 [-0.1749, -0.0493] |
| Outcome-GRPO | Direct | +1.4903 [+1.0889, +1.8953] | +1.5100 [+1.1021, +1.9206] | -0.0197 [-0.0528, +0.0123] | +0.1417 [+0.0592, +0.2249] |

Intervals use 10,000 paired case resamples stratified by target. Both donor texts stay together. Intervals are pointwise and exclude variation across training runs. Subgroups depend on predictions, so these contributions describe the observed difference and do not identify causal effects. They do not establish calibration, select a policy or modify any fixed scores. The same analysis was specified after the MedGemma aggregate and before Qwen readback. Independent scalar calculations, an alternate resampling implementation and reconciliation with the sealed summaries verified 1,296 values and limits. Maximum discrepancy 1.42e-14. SHA-256 6310bac068032ea5964ee10cb73578205d5591cdd53b33e5a54add0cee20eef9.

## q9_ddx_anchor_p250_g045 step=102 elapsed=0.551h · 2026-12-25T02:49:09Z

Verified 102 optimizer updates and 26,112 sampled responses. Mean training accuracy was 79.81%, with 0 invalid traces and 0 at the token limit. The ranks generated 1,550,945 tokens. Mean update time was 17.33 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 6d4d9c55c7cf55d9ba5521e48ad80456fc5406a885ac8b175a57b84dc7cfc6bc. Adapter 1a24454f951da94884f85e2ed0f00160994207880bc4e08f01578d562ff625a1. Snapshot 74b87313ea622b031203052e35d26c1c46e9d85d3b446b978f8a88e81751c0c9 across 17 files. Audit c1659ae3373ea40f91341483c3d3c216bc5b54f1ace1954a761690ff53ac8ab0. Signed rank receipts 815bf9a7fdec1500720a8be280348f4b5b84f9f2dd587f81e519cf897058e055.

The independent receipt calculation verified 41,923 directed observations, 9 repeated observations, 1,250 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0130507. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 102 was 0.000. The first 102 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g045 step=200 elapsed=1.003h · 2026-12-25T03:16:18Z

Verified 200 optimizer updates and 51,200 sampled responses. Mean training accuracy was 81.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,046,388 tokens. Mean update time was 16.97 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 7bc30dbc508ff2da6138cac55ac6f1aecc14dcce5124cd76bfdc05080143f768. Adapter def8fd02ee796e8eda9e8dcdedc2129e71d302c4eed98d635cb5bc81e75f3b14. Snapshot 50dcb6eb0822d6f99e236f729156e1bff57bb5c89f98445c3189f2a852b34558 across 17 files. Audit d3f2424a0eb29b71e22c61c0d25f2538f523098cbdfc1883b102aa12100154dd. Signed rank receipts 34467f80b534473d7d19c6307864c71e5c8abe2b03903f100f0983276881c9f4.

The independent receipt calculation verified 82,258 directed observations, 21 repeated observations, 1,892 attenuated responses and 0 cited and placebo comparisons. Positive unscaled contrasts occurred on 0 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.000000, mean placebo minus cited log probability 0.000000, active fraction 0.000000, and mean squared placebo drift 0.000000. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 0 first-mention pairs, 0 diagnostic fallbacks and 0 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0221958. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 200 was 0.000. The first 200 updates had zero interventions. The active phase has 0 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 0 |
| SkinCon | 0 |
| IU-Xray | 0 |

## q9_ddx_anchor_p250_g045 step=201 elapsed=1.008h · 2026-12-25T03:16:52Z

Verified 201 optimizer updates and 51,456 sampled responses. Mean training accuracy was 81.25%, with 1 invalid traces and 0 at the token limit. The ranks generated 3,061,538 tokens. Mean update time was 16.96 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order e811224aca4e360d2744217c1925258bca8e0b172f86327635881cf26236b33f. Adapter f6ec63cdbce86c923b679e30e3f2330f9406bc438235704ea972eec8a1dcf526. Snapshot 27e838ea3b2320ad6a15c623510394c0ea0968bdab270d81764a97dee39b0a3e across 17 files. Audit 79052988b7010acc42beae5c90596b3c80dd119a31a38edf5eacadec68e19e40. Signed rank receipts 5cbb7272f7a1e80362422e1f11654cf3ca1988203ea78c1310a3a23613dc5cc3.

The independent receipt calculation verified 82,666 directed observations, 21 repeated observations, 1,902 attenuated responses and 118 cited and placebo comparisons. Positive unscaled contrasts occurred on 89 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.001453, mean placebo minus cited log probability 0.000686, active fraction 0.004596, and mean squared placebo drift 0.000207. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 31 first-mention pairs, 0 diagnostic fallbacks and 87 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0221958. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 201 was 0.045. The first 200 updates had zero interventions. The active phase has 1 updates and 0 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g045 | 1 | 0.045 | 0.016595 | 0.016595 | 0.283785 | 0.292083 | 0.041624 | 0.000 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22983 |
| 201 | 0.045 | 118 | 0.01659 | 0.29208 | 0.04162 | 42.22983 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 54 |
| SkinCon | 48 |
| IU-Xray | 16 |

## Check AdamW across the first active update for q9_ddx_anchor_p250_g045 · 2026-12-25T03:17:56Z

The saved AdamW states on all four ranks agree with the first active update of q9_ddx_anchor_p250_g045 at step 201. Of 58,195,968 FP32 master values, 58,185,410 changed. The relative L2 difference between the observed change and the double-precision AdamW reference was 0.03387%.

This post hoc training check followed an isolated increase in the MedGemma gradient norm during warmup. It used no validation or clinical results. At step 201, 118 intervention pairs contributed to an update that also included GRPO. The two consecutive first moments imply a combined optimizer input norm of 0.258876697. Applying the configured clipping rule to the logged norm gives 0.258876711. The cosine with the previous first moment was -0.02305558. These quantities cannot identify the intervention gradient separately or establish a gain in accuracy.

For each element, recover the combined gradient from the change in the first moment with decay 0.9. Check the next second moment using decay 0.95. The L1 discrepancy divided by the new second moment sum was 2.77e-08. The largest residual divided by the sum of the previous, new and predicted second moments plus 1e-27 was 8.88e-08. AdamW with bias correction applied to the stored moments, step size 5e-6, weight decay 0.01 and epsilon 1e-8 predicts the new master values to a maximum absolute discrepancy of 6.43e-09. The observed L2 change was 0.009959141.

Each row compares the saved uncorrected second moment sum with the geometric sum of squared input norms. Each logged norm g is scaled to g / max(1, g + 1e-6). The upper bound assigns all saved mass to the peak step. The unscaled sum is an arithmetic check on the same log, with no alternate training trajectory.

| Step | Norm > 1 | Peak step | Peak | Upper bound | Saved | Predicted | Unscaled sum | Relative gap |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0 | 174 | 0.2318836 | 0.7254187 | 0.006933638573 | 0.006933638523 | 0.006933638523 | 7.25e-09 |
| 201 | 0 | 201 | 0.2588767 | 0.4458209 | 0.009937813877 | 0.009937814175 | 0.009937814175 | 3e-08 |

Thirteen CPU tests included corrupted first and second moments, parameters and step numbers. Two reconstructions agreed for each of four previous training runs and this update. All checkpoint file hashes and archive CRCs were verified before loading tensors. Reproduction uses scripts/training_checks/optimizer_transition.py at 55ed94774e39c3adc7c92adccb15a8b1ce60c3d2 with the pinned training checkout on the Python path. Source digest e9d32d2cd44de1503ad981eb2191e52798f2566bf831e7125fbadb613d8d1c94. History c5362b3e04b9e715bb4b5a12cf4968a6497d6740341cc01c378b5d566684da1b. Training log prefix bc97cf6fc8cb1b58467da01b70cb5703c262d0ea03c0cbb6a7559c84c330175f. Result e41182850e87bbff61b1554bef1ad83eb058239b581dd38f39e144c718d0a6e2.

## q9_ddx_anchor_p250_g045 step=304 elapsed=1.481h · 2026-12-25T03:44:57Z

Verified 304 optimizer updates and 77,824 sampled responses. Mean training accuracy was 81.69%, with 4 invalid traces and 0 at the token limit. The ranks generated 4,648,935 tokens. Mean update time was 16.81 seconds. Highest policy allocation was 42.23 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order a06cbec5a228aeb3ffdecdffb163d385485725dc076d3ab66b68905730d8d73b. Adapter 1b4baf80af3e8ec1fa719255db8338027d79e434477a1cbff64aeb574fed4384. Snapshot c29b296f3e1631a782d1c247db4fabf744ac036e190223305fc0e87c5d2c1f0b across 17 files. Audit 2c814abc26ca2af548bc327bbd855ea08a5eb663802770eeb765397bc0d8e02e. Signed rank receipts 7f0e7a5753f7d872e84e4e57c91f1dc90260c70dd570e190531205e1f8371339.

The independent receipt calculation verified 125,609 directed observations, 25 repeated observations, 2,431 attenuated responses and 12,432 cited and placebo comparisons. Positive unscaled contrasts occurred on 10,917 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.049808, mean placebo minus cited log probability 1.120473, active fraction 0.129675, and mean squared placebo drift 0.076538. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 3,019 first-mention pairs, 0 diagnostic fallbacks and 9,413 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0347147. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 304 was 0.045. The first 200 updates had zero interventions. The active phase has 104 updates and 3 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g045 | 104 | 0.045 | 0.023498 | 0.022784 | 0.134201 | 0.145593 | 0.223727 | 0.104 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22983 |
| 201 | 0.045 | 118 | 0.01659 | 0.29208 | 0.04162 | 42.22983 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 5964 |
| SkinCon | 4804 |
| IU-Xray | 1664 |

## Acknowledge the five specialty release and queue two CausalDDx-CFBind-only fits · 2026-12-25T04:08:38Z

FEEDBACK-037 keeps TASK-027 training, clinical evaluation and all remaining analyses first. The next fixed evaluation will use both TASK-027 endpoints on RFMiD, BUSI and PathVQA. The Qwen3.5-9B adapter was specified by run and step before completion. We will bind it by verifying the signed step 600 checkpoint, without reading evaluation scores. No specialty inference started during this check.

Both CPU passes verified all 12 controls, the completed MedGemma endpoint and the three historical companion adapters. The original lookup for historical policies omitted the two earlier studies. We reconciled them with the signed curve and observation runs and local weight files. The separate historical evaluation follows the seal and scoring of all 14 primary policies. It will reuse the primary controls. The primary cohort, prompts, generation and scoring stay fixed. The release check must accept the exact step and run named in the directive in place of a future digest.

TASK-029 is queued behind both specialty stages. Its two seed 2027 policies use the same first diagnosis span and intact anchor with zero process weight. The four requested cells use process weight 0.25 for the ontology control on both models. The full MedGemma policy uses 0.125. This difference precludes interpreting its four-cell contrast as an interaction at a single process dose. The Qwen process doses match. No further training is launched from this receipt.

Dispatch 84fff69222feb462b0e4d8fb3ba4d8bd23a05695f5e22f23104726e5ea15cd17. Task f6b98d96fdb9fa96a35341ddea4cebb569276c209d3cb72ceee08fbb074dc6d1. Control identities 699bb0aa5b657c43b6f0e40190aed0767108f57f6621ecc9e139b4390496029f. Four endpoint identities ce2ba7518e2d5be10fc091932442b1a4167bdad4b177479a9e08e3ef9b9c8b24. TASK-018 remains closed with no new expenditure. TASK-024 remains superseded.

## q9_ddx_anchor_p250_g045 step=400 elapsed=1.921h · 2026-12-25T04:11:18Z

Verified 400 optimizer updates and 102,400 sampled responses. Mean training accuracy was 82.26%, with 6 invalid traces and 0 at the token limit. The ranks generated 6,127,736 tokens. Mean update time was 16.72 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order 4d96b541ee241168cb683e6b531965918312038dd68f391100d547fcae5162f7. Adapter 4e62f34547a7bbf8b676371ab27e2de612f5cc2bcbac24dc3186267bfa69e243. Snapshot 2e60c2615cbf57f6a1691272a65ab8c3baf08b5f7d1cb8a60be272ae572abf40 across 17 files. Audit e2b1309dae80f621a7a0553c39d5361bb021155178ca52ca540c2b264feeceb4. Signed rank receipts 82f9f38070de0cb0b86bea8c3b170cbe3316dc2c7d466e7b15fc2d52bce856a2.

The independent receipt calculation verified 165,764 directed observations, 35 repeated observations, 2,968 attenuated responses and 23,985 cited and placebo comparisons. Positive unscaled contrasts occurred on 21,282 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.068182, mean placebo minus cited log probability 2.244707, active fraction 0.168924, and mean squared placebo drift 0.211766. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 5,870 first-mention pairs, 0 diagnostic fallbacks and 18,115 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0347147. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 400 was 0.045. The first 200 updates had zero interventions. The active phase has 200 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g045 | 200 | 0.045 | 0.019986 | 0.019377 | 0.126675 | 0.136364 | 0.423532 | 0.098 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22983 |
| 201 | 0.045 | 118 | 0.01659 | 0.29208 | 0.04162 | 42.22983 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 11558 |
| SkinCon | 9235 |
| IU-Xray | 3192 |

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g045 at 400 · 2026-12-25T04:12:07Z

Across the first 400 optimizer updates of q9_ddx_anchor_p250_g045, 5,870 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 18,115 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0189024 nats. The strict 2-nat ceiling was exceeded on 5/5870 (0.09%). Both terms exceeded their caps on 3/5870 (0.05%). Derm1M contributed 88,973 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 2638 | 23985 | 0.0196047 | 22/23985 (0.09%) | 598/23985 (2.49%) | 13/23985 (0.05%) | 13/23985 (0.05%) | 7742/23985 (32.28%) | 2703/23985 (11.27%) | 4.48464 | 0.425068 |
| First diagnosis | 317 | 5870 | 0.0189024 | 5/5870 (0.09%) | 349/5870 (5.95%) | 3/5870 (0.05%) | 3/5870 (0.05%) | 4269/5870 (72.73%) | 1425/5870 (24.28%) | 0.511631 | 0.861568 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 2321 | 18115 | 0.0198323 | 17/18115 (0.09%) | 249/18115 (1.37%) | 10/18115 (0.06%) | 10/18115 (0.06%) | 3473/18115 (19.17%) | 1278/18115 (7.05%) | 5.77206 | 0.283624 |
| Derm7pt · disease | 317 | 5870 | 0.0189024 | 5/5870 (0.09%) | 349/5870 (5.95%) | 3/5870 (0.05%) | 3/5870 (0.05%) | 4269/5870 (72.73%) | 1425/5870 (24.28%) | 0.511631 | 0.861568 |
| Derm7pt · finding | 752 | 5688 | 0.0416412 | 11/5688 (0.19%) | 77/5688 (1.35%) | 4/5688 (0.07%) | 4/5688 (0.07%) | 911/5688 (16.02%) | 38/5688 (0.67%) | 4.82276 | 0.0941637 |
| IU-Xray · finding | 399 | 3192 | 0.00116213 | 0/3192 (0.00%) | 34/3192 (1.07%) | 0/3192 (0.00%) | 0/3192 (0.00%) | 500/3192 (15.66%) | 328/3192 (10.28%) | 8.34029 | 0.862715 |
| SkinCon · finding | 1170 | 9235 | 0.0128529 | 6/9235 (0.06%) | 138/9235 (1.49%) | 6/9235 (0.06%) | 6/9235 (0.06%) | 2062/9235 (22.33%) | 912/9235 (9.88%) | 5.46906 | 0.200158 |
| First diagnosis · absent | 273 | 4145 | 0.0160354 | 1/4145 (0.02%) | 241/4145 (5.81%) | 0/4145 (0.00%) | 0/4145 (0.00%) | 2895/4145 (69.84%) | 1097/4145 (26.47%) | 0.652721 | 0.967509 |
| First diagnosis · early | 317 | 5870 | 0.0189024 | 5/5870 (0.09%) | 349/5870 (5.95%) | 3/5870 (0.05%) | 3/5870 (0.05%) | 4269/5870 (72.73%) | 1425/5870 (24.28%) | 0.511631 | 0.861568 |
| First diagnosis · present | 124 | 1725 | 0.0257915 | 4/1725 (0.23%) | 108/1725 (6.26%) | 3/1725 (0.17%) | 3/1725 (0.17%) | 1374/1725 (79.65%) | 328/1725 (19.01%) | 0.172606 | 0.607003 |
| direction · local | 2601 | 23687 | 0.0198504 | 22/23687 (0.09%) | 596/23687 (2.52%) | 13/23687 (0.05%) | 13/23687 (0.05%) | 7446/23687 (31.43%) | 2444/23687 (10.32%) | 4.5413 | 0.42948 |
| direction · other_projected | 2 | 2 | 0.00515605 | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | 0/2 (0.00%) | 1/2 (50.00%) | 0/2 (0.00%) | -2.31381 | 10.7164 |
| direction · prevalence_only | 37 | 296 | 4.34052e-05 | 0/296 (0.00%) | 1/296 (0.34%) | 0/296 (0.00%) | 0/296 (0.00%) | 295/296 (99.66%) | 259/296 (87.50%) | -0.00373711 | 0.00244013 |
| Binary direct · absent | 1718 | 13555 | 0.0123241 | 7/13555 (0.05%) | 121/13555 (0.89%) | 6/13555 (0.04%) | 6/13555 (0.04%) | 2450/13555 (18.07%) | 909/13555 (6.71%) | 6.04046 | 0.254663 |
| Binary direct · early | 2321 | 18115 | 0.0198323 | 17/18115 (0.09%) | 249/18115 (1.37%) | 10/18115 (0.06%) | 10/18115 (0.06%) | 3473/18115 (19.17%) | 1278/18115 (7.05%) | 5.77206 | 0.283624 |
| Binary direct · present | 603 | 4560 | 0.0421511 | 10/4560 (0.22%) | 128/4560 (2.81%) | 4/4560 (0.09%) | 4/4560 (0.09%) | 1023/4560 (22.43%) | 369/4560 (8.09%) | 4.97421 | 0.369715 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit e2b1309dae80f621a7a0553c39d5361bb021155178ca52ca540c2b264feeceb4. Rank receipts 82f9f38070de0cb0b86bea8c3b170cbe3316dc2c7d466e7b15fc2d52bce856a2. Diagnostic 8f61a31dd89344eec34d59977bd83fb416fa5a6e176b16d0b3423fe9d6e95ff7. Program 511046fe49c8f7bc0887daa9d5ab00f63c30ebb5389a0d9784d33a5a9a5af6f5.

## Standardize the scorecard and reserve the dashboard for completed milestones · 2026-12-25T04:28:04Z

FEEDBACK-038 fixes the public method names. Each backbone has one current CausalDDx policy. Historical comparisons remain in the engineering appendix, including CausalDDx-v1. Occlusion-GRPO uses the image occlusion V-PMI reward. No clinical estimates, training schedules or release identities changed.

We compared 240 table cells including pending markers in two passes and checked the label mapping on a synthetic signature panel. The release reader refused the incomplete clinical table as expected. We kept that check in place and compared the partial tables separately. The five-specialty rehearsal reproduced the same synthetic statistical digest and checked 182 ledger rows twice.

The dashboard remains unchanged. The next update requires completed training, clinical and signature analyses, numerical replay and a verified report. The five-specialty update requires both the primary and historical stages. The final update follows the fixed two-policy factorial study. TASK-018 remains closed.

## q9_ddx_anchor_p250_g045 step=505 elapsed=2.395h · 2026-12-25T04:40:20Z

Verified 505 optimizer updates and 129,280 sampled responses. Mean training accuracy was 82.63%, with 6 invalid traces and 0 at the token limit. The ranks generated 7,729,518 tokens. Mean update time was 16.62 seconds. Highest policy allocation was 42.59 GiB. Status RUNNING.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 4 pending queues reconciled. Order dfc8667ca3498ee7ce025107fb27d59ad5f9ff967b47ed91a2f74e3f532e2420. Adapter 13fd8c7b371c3f8f8683c5ffb42608962e4b2c9f659511e81911cd037fd59c79. Snapshot 2cf59d93b6305bd83abd283cf5fe43a47ddc2070464bc0de23683839e90fb2a0 across 17 files. Audit f3d00b3c973f83e869ac7f4417bcd07c50932bff64072fd9b2a96251210503fd. Signed rank receipts b678a46b0780e2571a0816cd70c5d5776aadafe8b3c68beb732391b336aebada.

The independent receipt calculation verified 208,845 directed observations, 44 repeated observations, 3,408 attenuated responses and 36,717 cited and placebo comparisons. Positive unscaled contrasts occurred on 32,835 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.078307, mean placebo minus cited log probability 3.337001, active fraction 0.187605, and mean squared placebo drift 0.466636. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 8,975 first-mention pairs, 0 diagnostic fallbacks and 27,742 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0601864. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 505 was 0.045. The first 200 updates had zero interventions. The active phase has 305 updates and 5 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g045 | 305 | 0.045 | 0.018438 | 0.018005 | 0.120654 | 0.129656 | 0.772627 | 0.078 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22983 |
| 201 | 0.045 | 118 | 0.01659 | 0.29208 | 0.04162 | 42.22983 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 17706 |
| SkinCon | 14155 |
| IU-Xray | 4856 |

## q9_ddx_anchor_p250_g045 step=600 elapsed=2.824h · 2026-12-25T05:05:34Z

Verified 600 optimizer updates and 153,600 sampled responses. Mean training accuracy was 82.97%, with 7 invalid traces and 0 at the token limit. The ranks generated 9,180,810 tokens. Mean update time was 16.56 seconds. Highest policy allocation was 42.60 GiB. Status COMPLETED.

Reassembled 58,195,968 FP32 master entries across four partitions and verified the BF16 adapter bitwise. The four AdamW states, steps, four RNG records and 0 pending queues reconciled. Order 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Adapter 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7. Snapshot 2190e94e0da269c4bbae5095843f5b1d57b1e8ff9bebce7f99c10744032b2c63 across 13 files. Audit caf862ff0f6c531778d03ae20df700485877226aec1ad4decbcd302b8d80d03f. Signed rank receipts 86469b18e847288fe3b3de4de1c9e5dce37b641f8cb30f5926408321f0262d33.

The independent receipt calculation verified 247,801 directed observations, 51 repeated observations, 3,729 attenuated responses and 48,266 cited and placebo comparisons. Positive unscaled contrasts occurred on 43,318 responses. Training accessed no validation loader.

Across all updates, the mean binding loss was 0.083124, mean placebo minus cited log probability 4.124893, active fraction 0.198680, and mean squared placebo drift 0.505545. These are unweighted step means with zero for empty steps. The CPU replay reproduced the contrast, raw intact NLL, capped keep term and combined objective at every step. We verified 11,824 first-mention pairs, 0 diagnostic fallbacks and 36,442 direct binary pairs. The first-mention path keeps sampled token IDs. Direct answers use joint encoding. The peak sampled KL was 0.0601864. Only the Smooth-L1 target is detached. The additional intact NLL uses the live unedited view. The loss scores only gold answer tokens.

The effective coefficient at update 600 was 0.045. The first 200 updates had zero interventions. The active phase has 400 updates and 6 invalid traces. Structural zeros from warmup are excluded from the active means below.

| Active phase | Steps | Effective λ | Intact NLL | Capped NLL | Contrast | Binding loss | Placebo MSE | Over NLL cap % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9_ddx_anchor_p250_g045 | 400 | 0.045 | 0.016267 | 0.015839 | 0.116767 | 0.124687 | 0.758318 | 0.069 |

| Update | Effective λ | Pairs | Intact NLL | Binding loss | Placebo MSE | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 200 | 0.0 | 0 | 0.00000 | 0.00000 | 0.00000 | 42.22983 |
| 201 | 0.045 | 118 | 0.01659 | 0.29208 | 0.04162 | 42.22983 |

| Training domain | Eligible cited and placebo pairs |
| --- | ---: |
| Derm1M | 0 |
| Derm7pt | 23312 |
| SkinCon | 18602 |
| IU-Xray | 6352 |

## Start q9_ddx_anchor_p250_g045 clinical evaluation · 2026-12-25T05:06:04Z

Seven physical GPUs are processing eight logical evaluation shards for qwen3_5_9b at the 600-update endpoint. The seven tasks cover 39,151 questions and 78,302 first responses across the two prompt styles. Every invalid first answer remains in the primary denominator. Any extra constrained answer has a separate record and never replaces the first response. The DDI V–VI subgroup will retain its invalid predictions in both classes.

The 70-hour guard is d7_clinical_q9_ddx_anchor_p250_g045. Adapter SHA-256 is 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7.

## Pin five Qwen development adapters · 2026-12-25T05:06:47Z

Five step-600 adapters are committed under e170de43968604b90cb916e82a0bb15304b3a961891bc700738ee54f6a51fc34. Four supply sealed answers to the same 1,840 screened development questions, verified byte for byte. One will run new inference. The roster was fixed in advance.

| Policy | Adapter SHA-256 |
| --- | ---: |
| Qwen Outcome-GRPO | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen Occlusion-VPMI-GRPO | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 |
| Qwen CausalDDx-GRPO-only (ontology) | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen CausalDDx-v1 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |

## Verify the first-mention and fallback counts for q9_ddx_anchor_p250_g045 at 600 · 2026-12-25T05:07:10Z

Across the first 600 optimizer updates of q9_ddx_anchor_p250_g045, 11,824 eligible pairs scored a sampled first diagnosis, 0 used the diagnostic fallback and 36,442 used a direct binary answer. The sampled diagnosis mean intact NLL was 0.0143604 nats. The strict 2-nat ceiling was exceeded on 10/11824 (0.08%). Both terms exceeded their caps on 7/11824 (0.06%). Derm1M contributed 132,608 aligned claims with unit global weight and zero visual pairs.

Rows weight each selected response equally, including repeated draws of the same question. The second column counts distinct training question IDs. The effective hinge counts positive hinge terms with a contrast objective at or below its cap. The zero column counts triples whose three score partials are all zero, including cases with a closed hinge and equal placebo and intact scores when the intact term is clipped. It does not measure the model parameter gradient. Saturation means all three label probabilities are at least 0.999. The margin is placebo minus cited log probability. The last column is mean squared placebo minus intact log probability. Early and late refer to active updates through 400 and after 400. Direction rows describe the chosen citation relative to the editor vocabulary.

| Training group | Questions | Pairs | NLL | Intact > 2 | Contrast > 1 | Both | Zero | Effective hinge | Saturated | Margin | MSE |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All eligible pairs | 4755 | 48266 | 0.015886 | 31/48266 (0.06%) | 1316/48266 (2.73%) | 19/48266 (0.04%) | 19/48266 (0.04%) | 13586/48266 (28.15%) | 5761/48266 (11.94%) | 6.194 | 0.760925 |
| First diagnosis | 326 | 11824 | 0.0143604 | 10/11824 (0.08%) | 762/11824 (6.44%) | 7/11824 (0.06%) | 7/11824 (0.06%) | 8244/11824 (69.72%) | 3335/11824 (28.21%) | 0.697115 | 1.69943 |
| Diagnosis fallback | 0 | 0 | — | — | — | — | — | — | — | — | — |
| Binary direct | 4429 | 36442 | 0.016381 | 21/36442 (0.06%) | 554/36442 (1.52%) | 12/36442 (0.03%) | 12/36442 (0.03%) | 5342/36442 (14.66%) | 2426/36442 (6.66%) | 7.97753 | 0.456417 |
| Derm7pt · disease | 326 | 11824 | 0.0143604 | 10/11824 (0.08%) | 762/11824 (6.44%) | 7/11824 (0.06%) | 7/11824 (0.06%) | 8244/11824 (69.72%) | 3335/11824 (28.21%) | 0.697115 | 1.69943 |
| Derm7pt · finding | 1466 | 11488 | 0.0327585 | 13/11488 (0.11%) | 165/11488 (1.44%) | 5/11488 (0.04%) | 5/11488 (0.04%) | 1285/11488 (11.19%) | 54/11488 (0.47%) | 6.89831 | 0.097987 |
| IU-Xray · finding | 608 | 6352 | 0.000846101 | 0/6352 (0.00%) | 83/6352 (1.31%) | 0/6352 (0.00%) | 0/6352 (0.00%) | 835/6352 (13.15%) | 625/6352 (9.84%) | 11.2028 | 1.5725 |
| SkinCon · finding | 2355 | 18602 | 0.0115716 | 8/18602 (0.04%) | 306/18602 (1.64%) | 7/18602 (0.04%) | 7/18602 (0.04%) | 3222/18602 (17.32%) | 1747/18602 (9.39%) | 7.5427 | 0.296665 |
| First diagnosis · absent | 290 | 8346 | 0.0116246 | 4/8346 (0.05%) | 502/8346 (6.01%) | 2/8346 (0.02%) | 2/8346 (0.02%) | 5857/8346 (70.18%) | 2680/8346 (32.11%) | 0.740641 | 1.67714 |
| First diagnosis · early | 317 | 5870 | 0.0189024 | 5/5870 (0.09%) | 349/5870 (5.95%) | 3/5870 (0.05%) | 3/5870 (0.05%) | 4269/5870 (72.73%) | 1425/5870 (24.28%) | 0.511631 | 0.861568 |
| First diagnosis · late | 320 | 5954 | 0.0098825 | 5/5954 (0.08%) | 413/5954 (6.94%) | 4/5954 (0.07%) | 4/5954 (0.07%) | 3975/5954 (66.76%) | 1910/5954 (32.08%) | 0.879982 | 2.52547 |
| First diagnosis · present | 134 | 3478 | 0.0209255 | 6/3478 (0.17%) | 260/3478 (7.48%) | 5/3478 (0.14%) | 5/3478 (0.14%) | 2387/3478 (68.63%) | 655/3478 (18.83%) | 0.592667 | 1.75291 |
| direction · local | 4705 | 47774 | 0.0160491 | 31/47774 (0.06%) | 1313/47774 (2.75%) | 19/47774 (0.04%) | 19/47774 (0.04%) | 13097/47774 (27.41%) | 5313/47774 (11.12%) | 6.25797 | 0.768133 |
| direction · other_projected | 3 | 3 | 0.00384458 | 0/3 (0.00%) | 1/3 (33.33%) | 0/3 (0.00%) | 0/3 (0.00%) | 2/3 (66.67%) | 0/3 (0.00%) | -1.54274 | 7.1443 |
| direction · other_trained | 1 | 1 | 1.62123e-05 | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 0/1 (0.00%) | 1/1 (100.00%) | 0/1 (0.00%) | 0.00104215 | 1.66343e-08 |
| direction · prevalence_only | 50 | 488 | 2.6809e-05 | 0/488 (0.00%) | 2/488 (0.41%) | 0/488 (0.00%) | 0/488 (0.00%) | 486/488 (99.59%) | 448/488 (91.80%) | -0.00804125 | 0.0176905 |
| Binary direct · absent | 3269 | 27393 | 0.0110663 | 8/27393 (0.03%) | 300/27393 (1.10%) | 6/27393 (0.02%) | 6/27393 (0.02%) | 3821/27393 (13.95%) | 1776/27393 (6.48%) | 8.49606 | 0.479846 |
| Binary direct · early | 2321 | 18115 | 0.0198323 | 17/18115 (0.09%) | 249/18115 (1.37%) | 10/18115 (0.06%) | 10/18115 (0.06%) | 3473/18115 (19.17%) | 1278/18115 (7.05%) | 5.77206 | 0.283624 |
| Binary direct · late | 2299 | 18327 | 0.0129697 | 4/18327 (0.02%) | 305/18327 (1.66%) | 2/18327 (0.01%) | 2/18327 (0.01%) | 1869/18327 (10.20%) | 1148/18327 (6.26%) | 10.1575 | 0.627212 |
| Binary direct · present | 1160 | 9049 | 0.0324698 | 13/9049 (0.14%) | 254/9049 (2.81%) | 6/9049 (0.07%) | 6/9049 (0.07%) | 1521/9049 (16.81%) | 650/9049 (7.18%) | 6.40783 | 0.385496 |

The pre-binding updates contain no pairs. The two CPU passes verified rank digests, route totals and the original update statistics. The diagnostic is conditional on sampled correct responses with an assigned placebo. No aggregate estimates performance on unselected responses. Training snapshot audit caf862ff0f6c531778d03ae20df700485877226aec1ad4decbcd302b8d80d03f. Rank receipts 86469b18e847288fe3b3de4de1c9e5dce37b641f8cb30f5926408321f0262d33. Diagnostic ff611c3e0def4e7dd9d7ee9c26671df2a3490098f479f6dfc6e2b8efec544bb3. Program 511046fe49c8f7bc0887daa9d5ab00f63c30ebb5389a0d9784d33a5a9a5af6f5.

## Verify frozen adapter identities for the paired q9 training comparison · 2026-12-25T05:07:35Z

| Policy | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| q9_anchor_direct_g045 | 250 | be8509c407a17151205807ccccbdfdbbf8dcce3dc97b0096b5ba3f34a84a637d |
| q9_anchor_direct_g045 | 251 | dfbbb2614870c3a52a85e8b3eec1cab1f55db70d00df1c7c081f3a3177bb2000 |
| q9_anchor_direct_g045 | 400 | dd5ced713b49998545aec7efb75310d6564d02cd2acebba99149bba1ea964c39 |
| q9_anchor_direct_g045 | 600 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 |
| q9_anchor_hybrid_g045 | 250 | ddd944fbe5e916b33f9315ad3fa5e1f8abfa8cf9c0cbf98e3da271b677596f94 |
| q9_anchor_hybrid_g045 | 251 | 88802536f1b4c9b1a27eb2ee14a5cca604f28888c126829416bebb8eccbb4ee1 |
| q9_anchor_hybrid_g045 | 400 | b0f951f4527749dde8c10468fd760490452ca1a5465c88597827c441bb7674c0 |
| q9_anchor_hybrid_g045 | 600 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 |
| q9_ddx_anchor_p250_g045 | 200 | def8fd02ee796e8eda9e8dcdedc2129e71d302c4eed98d635cb5bc81e75f3b14 |
| q9_ddx_anchor_p250_g045 | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |
| q9_outcome_acl_v2 | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| q9_sonly_ont_v2 | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |

The readback first reproduces each previous worker with its own frozen weights. Only the in-memory adapter changes between conditions. The controls are Outcome-GRPO and CausalDDx-GRPO-only (ontology). All 12 adapter digests and their source receipts were checked twice. Binding a7f453ba7e840ec423b164f796d9c7cbc0126eb8d26005282a92ed71dd64ef96.

## Replay both process weights on the same training mentions (q9) · 2026-12-25T05:08:11Z

A negative local credit can coexist with a positive combined advantage. The check below isolates the arithmetic of the two registered process weights on fixed training responses. It keeps the original terminal gate and uses no evaluation scores. It cannot predict how sampling, gradients or accuracy will change under retraining.

q9_ddx_anchor_p250_g045 (training weight 0.250) had 51 repeated mentions. With the same outcomes and claims, 4 had positive combined advantage at 0.250 and 4 at 0.125. Among 9,254 contradicted first mentions, 27 gained a positive sign and 18 lost it on halving the weight. On SkinCon the corresponding changes were 0 and 0 of 1,010.

Each of the 19,200 groups per policy contains eight responses. We reconstructed the gated, standardized terminal reward and added the local score times the process weight divided by the group population standard deviation of all process scores plus 0.25. At each mention we used one isolated position and checked one position outside the spans. Repeated concepts incur a local penalty of −0.5 irrespective of polarity. The terminal gate depends on unweighted scores. Halving the process term reduces both positive and negative local contributions while leaving that gate fixed.

Labels come only from explicit training annotations. First true and first false refer to agreement and contradiction respectively. Missing labels stay separate, including all Derm1M observations. Repeats form a separate category even when a binary annotation exists. Counts use mentions as the unit without token-length weighting. Positive local counts use strict positivity. Combined and terminal values within 1e−8 of zero count as neutral. Gain and loss track changes in positivity from 0.250 to 0.125 on the identical mention. The two penalty columns count positive combined values with a strictly negative process term. A positive sign alone does not imply a positive parameter update. These observations cannot establish a result on unseen SkinCon findings.

| Run | Scope | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_ddx_anchor_p250_g045 | All | first true | 105742 | 89867 | 5827 | 90339 | 90498 | 211 | 52 | 1667 | 1878 |
| q9_ddx_anchor_p250_g045 | All | first false | 9254 | 2090 | 476 | 2333 | 2342 | 27 | 18 | 352 | 379 |
| q9_ddx_anchor_p250_g045 | All | repeated | 51 | 0 | 4 | 4 | 4 | 0 | 0 | 4 | 4 |
| q9_ddx_anchor_p250_g045 | All | missing | 132754 | 103467 | 16810 | 94948 | 94178 | 497 | 1267 | 2310 | 2807 |

| Run | Training domain | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_ddx_anchor_p250_g045 | SkinCon | first true present | 9200 | 7847 | 512 | 7902 | 8033 | 131 | 0 | 29 | 160 |
| q9_ddx_anchor_p250_g045 | SkinCon | first true absent | 18590 | 17700 | 502 | 18063 | 18070 | 7 | 0 | 342 | 349 |
| q9_ddx_anchor_p250_g045 | SkinCon | first false present | 714 | 190 | 0 | 176 | 176 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | SkinCon | first false absent | 296 | 59 | 0 | 48 | 48 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | Derm7pt | first true present | 12611 | 9448 | 1357 | 9417 | 9391 | 26 | 52 | 39 | 65 |
| q9_ddx_anchor_p250_g045 | Derm7pt | first true absent | 55821 | 45712 | 3416 | 45791 | 45822 | 31 | 0 | 1251 | 1282 |
| q9_ddx_anchor_p250_g045 | Derm7pt | first false present | 1663 | 507 | 97 | 503 | 504 | 19 | 18 | 19 | 38 |
| q9_ddx_anchor_p250_g045 | Derm7pt | first false absent | 6501 | 1334 | 379 | 1606 | 1614 | 8 | 0 | 333 | 341 |
| q9_ddx_anchor_p250_g045 | IU-Xray | first true present | 1295 | 1128 | 15 | 1134 | 1143 | 9 | 0 | 6 | 15 |
| q9_ddx_anchor_p250_g045 | IU-Xray | first true absent | 8225 | 8032 | 25 | 8032 | 8039 | 7 | 0 | 0 | 7 |
| q9_ddx_anchor_p250_g045 | IU-Xray | first false present | 39 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | IU-Xray | first false absent | 41 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

| Run | Steps | Mention | Count | Positive local | Positive gated outcome | Positive at 0.250 | Positive at 0.125 | Gain | Loss | Positive despite penalty at 0.250 | Positive despite penalty at 0.125 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| q9_ddx_anchor_p250_g045 | 1–150 | first false present | 757 | 154 | 79 | 144 | 151 | 18 | 11 | 15 | 33 |
| q9_ddx_anchor_p250_g045 | 1–150 | first false absent | 1963 | 333 | 242 | 506 | 514 | 8 | 0 | 218 | 226 |
| q9_ddx_anchor_p250_g045 | 1–150 | repeated present | 8 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_ddx_anchor_p250_g045 | 1–150 | repeated absent | 7 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_ddx_anchor_p250_g045 | 151–250 | first false present | 335 | 87 | 12 | 80 | 74 | 1 | 7 | 2 | 3 |
| q9_ddx_anchor_p250_g045 | 151–250 | first false absent | 1141 | 274 | 55 | 295 | 295 | 0 | 0 | 42 | 42 |
| q9_ddx_anchor_p250_g045 | 151–250 | repeated present | 5 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_ddx_anchor_p250_g045 | 151–250 | repeated absent | 5 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 1 |
| q9_ddx_anchor_p250_g045 | 251–600 | first false present | 1324 | 456 | 6 | 455 | 455 | 0 | 0 | 2 | 2 |
| q9_ddx_anchor_p250_g045 | 251–600 | first false absent | 3734 | 786 | 82 | 853 | 853 | 0 | 0 | 73 | 73 |
| q9_ddx_anchor_p250_g045 | 251–600 | repeated present | 22 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | 251–600 | repeated absent | 4 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |

The scalar reconstruction and the training implementation agreed on all signs. A first unit fixture averaged decimal outcomes with a different summation order and disagreed at a gate tie. The fixture now uses the training reduction for that marker. The independent scalar comparison retains its own arithmetic. All seven tests passed. Both passes verified all 2,400 rank receipts per policy against the signed training archive. The errors below are maximum absolute discrepancies over the two weights.

| Run | Training weight | Aligned mentions | Max error | Input SHA-256 | Summary SHA-256 |
| --- | --- | --- | --- | --- | --- |
| q9_ddx_anchor_p250_g045 | 0.25 | 247801 | 1.78e-15 | 86469b18e847288fe3b3de4de1c9e5dce37b641f8cb30f5926408321f0262d33 | 6ed67cca0a439bf3394d01f21e71945a731b4e515d185191f5ba2f7ea78515a7 |

Code at analysis/task027-process-credit 2f984ebbcf3fa420d02b27e4084ac69dadb48ab8. Design c98df4aacdf2c61029460e37971250cf97ca4f28ba817a95e88a5b60c9b4a606. No changes to training, preset stops, policy selection or clinical records.

## Verify score sensitivity by route and polarity for q9_ddx_anchor_p250_g045 · 2026-12-25T05:08:29Z

In q9_ddx_anchor_p250_g045 over updates 201–600, the label probability reached 0.999 in 4,015/8,244 active cited edits for sampled diagnoses and 2,541/5,342 for binary findings. The sampled diagnoses made up 24.50% of these two routes' eligible pairs and accounted for 43.32–44.90% of their combined absolute sensitivity to the cited view's output logits, conditional on the recorded scores. These training diagnostics are descriptive and do not measure clinical performance.

The primary description covers all active training updates. The overlapping common and late windows follow the registered pilot plan. The common window aligns scheduled prompt updates across backbones. Sampled responses, eligible comparisons and weights can differ.

An active view has a nonzero derivative of the original loss with respect to its summed label log probability. A high score means the entire label has probability at least 0.999 on that view. The high count is a subset of the active count. A logged zero can reflect finite precision. Cases with zero pairs contribute zero to totals and have undefined shares. Rows overlap because the three domain rows subdivide binary findings. Presence and absence describe the cited observation's polarity, independently of the answer class. 99.09% of summed squared placebo drift came from contrast terms above the loss cap. The separate intact term can still contribute on those pairs.

For a span of k tokens with recorded log probability s, take pᵢ as the teacher-forced probability of each gold token. At temperature one the L1 norm of the score derivative over separate token logits is 2 Σ(1 − pᵢ). The product of the pᵢ is exp(s). The union bound gives a lower limit 2(1 − exp(s)) and the arithmetic–geometric mean inequality gives an upper limit 2k(1 − exp(s/k)). They coincide for a single token. Multiply both by the absolute derivative of the training loss with respect to that view's score. Autograd on the original detached-teacher loss checked each derivative. Multiply each pair by the active coefficient divided by that update's global pair count, sum and average over all scheduled updates in the window.

The ranges below are in units of 0.001 per update. They treat logged scores as exact and each position and response as a separate input. The ranges describe uncertainty in how surprisal is distributed across tokens. They are neither sampling intervals nor bounds on gradients after shared parameters or optimizer clipping. A share uses the lower limit for its numerator group and the upper limit for the complementary group at one end, and the reverse at the other. No held-out results, validation labels or model selection enter these calculations.

### Updates 201–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 48266 | 4755 | 10705 | 1316 | 99.09 | 37,014/48,235 | 6,556/13,586 | 33,120/46,759 | 0 |
| First diagnosis | 11824 | 326 | 1656 | 762 | 99.63 | 7,238/11,814 | 4,015/8,244 | 5,878/11,053 | 0 |
| Binary findings | 36442 | 4429 | 9049 | 554 | 98.43 | 29,776/36,421 | 2,541/5,342 | 27,242/35,706 | 0 |
| Derm7pt finding | 11488 | 1466 | 1971 | 165 | 88.01 | 7,746/11,475 | 70/1,285 | 6,578/11,290 | 0 |
| SkinCon | 18602 | 2355 | 6222 | 306 | 97.79 | 15,878/18,594 | 1,809/3,222 | 14,857/18,179 | 0 |
| IU-Xray | 6352 | 608 | 856 | 83 | 99.96 | 6,152/6,352 | 662/835 | 5,807/6,237 | 0 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 25.95 | 0.51991–0.551 | 0.65079–0.67138 | 1.3092–1.4143 | 42.45–45.07 | 38.68–40.11 | 42.68–46.24 |
| First diagnosis | 29.41 | 0.11112–0.11899 | 0.28581–0.2974 | 0.45533–0.49488 | 35.56–38.87 | 39.37–41.38 | 33.95–37.89 |
| Binary findings | 24.83 | 0.40878–0.43201 | 0.36499–0.37398 | 0.85387–0.91942 | 44.29–46.80 | 38.15–39.09 | 47.22–50.85 |
| Derm7pt finding | 17.16 | 0.25173–0.26573 | 0.21553–0.22134 | 0.50418–0.54244 | 42.67–45.05 | 38.80–39.84 | 46.65–50.19 |
| SkinCon | 33.45 | 0.15211–0.1613 | 0.12951–0.13222 | 0.32424–0.3512 | 46.20–48.99 | 36.49–37.26 | 45.45–49.23 |
| IU-Xray | 13.48 | 0.0049521–0.0049759 | 0.019952–0.020414 | 0.025456–0.025785 | 68.54–68.87 | 41.91–42.88 | 83.36–84.44 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

### Updates 251–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 42286 | 4218 | 9272 | 1165 | 99.20 | 33,332/42,261 | 5,965/11,083 | 29,886/40,933 | 0 |
| First diagnosis | 10381 | 326 | 1444 | 652 | 99.75 | 6,710/10,373 | 3,760/7,191 | 5,450/9,720 | 0 |
| Binary findings | 31905 | 3892 | 7828 | 513 | 98.51 | 26,622/31,888 | 2,205/3,892 | 24,436/31,213 | 0 |
| Derm7pt finding | 10074 | 1282 | 1749 | 160 | 88.94 | 7,096/10,065 | 54/793 | 6,059/9,883 | 0 |
| SkinCon | 16279 | 2063 | 5367 | 282 | 97.96 | 14,126/16,271 | 1,585/2,429 | 13,244/15,881 | 0 |
| IU-Xray | 5552 | 547 | 712 | 71 | 99.97 | 5,400/5,552 | 566/670 | 5,133/5,449 | 0 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 25.81 | 0.47137–0.50122 | 0.48773–0.5031 | 1.1527–1.2462 | 42.21–44.97 | 38.67–40.08 | 43.53–47.18 |
| First diagnosis | 29.72 | 0.08863–0.094611 | 0.23691–0.24536 | 0.34474–0.37307 | 41.47–44.79 | 43.76–45.52 | 38.79–42.69 |
| Binary findings | 24.54 | 0.38274–0.40661 | 0.25082–0.25773 | 0.80792–0.87317 | 42.38–45.02 | 33.91–34.84 | 45.49–49.16 |
| Derm7pt finding | 17.36 | 0.23586–0.24943 | 0.14673–0.15122 | 0.48087–0.51814 | 42.74–45.20 | 35.30–36.38 | 45.54–49.07 |
| SkinCon | 32.97 | 0.14308–0.15337 | 0.092586–0.094727 | 0.30984–0.33746 | 40.81–43.75 | 30.95–31.67 | 43.91–47.82 |
| IU-Xray | 12.82 | 0.0038055–0.0038072 | 0.011507–0.011788 | 0.017206–0.017576 | 81.70–81.73 | 39.89–40.87 | 74.45–76.05 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

### Updates 401–600

| Training group | Pairs | Questions | One token | Contrast capped | Squared drift in capped pairs (%) | Intact high/active | Cited high/active | Placebo high/active | Cited log score 0 among active |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 24281 | 2619 | 5319 | 718 | 99.47 | 20,005/24,272 | 3,427/5,844 | 18,133/23,395 | 0 |
| First diagnosis | 5954 | 320 | 830 | 413 | 99.83 | 4,165/5,949 | 2,249/3,975 | 3,373/5,538 | 0 |
| Binary findings | 18327 | 2299 | 4489 | 305 | 99.01 | 15,840/18,323 | 1,178/1,869 | 14,760/17,857 | 0 |
| Derm7pt finding | 5800 | 733 | 1026 | 88 | 89.56 | 4,408/5,798 | 30/374 | 3,950/5,682 | 0 |
| SkinCon | 9367 | 1185 | 3095 | 168 | 98.62 | 8,320/9,365 | 845/1,160 | 7,843/9,094 | 0 |
| IU-Xray | 3160 | 381 | 368 | 49 | 99.98 | 3,112/3,160 | 303/335 | 2,967/3,081 | 0 |
| Diagnosis fallback | 0 | 0 | 0 | 0 | — | — | — | — | 0 |

| Training group | Pairs citing presence (%) | Intact range | Cited range | Placebo range | Presence share of intact (%) | Presence share of cited (%) | Presence share of placebo (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All | 25.71 | 0.39778–0.42841 | 0.381–0.39455 | 0.91339–0.9951 | 39.43–42.64 | 34.08–35.58 | 41.89–45.79 |
| First diagnosis | 29.44 | 0.063956–0.06993 | 0.20818–0.21589 | 0.28843–0.31545 | 45.74–50.25 | 40.25–42.04 | 37.13–41.45 |
| Binary findings | 24.49 | 0.33382–0.35848 | 0.17282–0.17865 | 0.62496–0.67965 | 38.27–41.09 | 26.76–27.66 | 44.02–47.87 |
| Derm7pt finding | 17.69 | 0.19054–0.20481 | 0.10075–0.10388 | 0.3613–0.39156 | 36.48–39.21 | 32.57–33.58 | 45.15–48.93 |
| SkinCon | 33.04 | 0.1402–0.15058 | 0.070157–0.072863 | 0.2523–0.27622 | 39.90–42.85 | 16.63–17.27 | 41.98–45.96 |
| IU-Xray | 11.65 | 0.0030853–0.0030881 | 0.0019111–0.0019111 | 0.011361–0.011873 | 77.43–77.50 | 96.92–96.92 | 54.07–56.50 |
| Diagnosis fallback | — | 0 | 0 | 0 | — | — | — |

Sixteen tests included 960 view-level checks with synthetic logits and the original loss. An independent NumPy reduction verified 1,881 fields across these tables. Source revision bdb0fc51e0fc1d05d208412b207a39487a814e63 under scripts/score_sensitivity. Source digest a1aedeb1497abb80d8251f31a1cb3afc979b0f5ee8151f4b55e12f4d62a8c785. Rank receipts 86469b18e847288fe3b3de4de1c9e5dce37b641f8cb30f5926408321f0262d33. Training audit caf862ff0f6c531778d03ae20df700485877226aec1ad4decbcd302b8d80d03f. Aggregate 465a51a8c7f124124fc0f74782ff988be7d5dc31c09929e6f7e27fdb1e3c716d.

## Bind six Qwen3.5-9B adapters to the fixed development contexts · 2026-12-25T05:08:54Z

The archived prompts and both donor texts remain fixed. The six adapters agree with the previously bound training comparison. Binding e3c2a9f7717577978ae12aab6075c57a036ebb9e71420d3fbf0090ede22c1650.

| Condition | Step | Adapter SHA-256 |
| --- | ---: | ---: |
| Warmup | 200 | def8fd02ee796e8eda9e8dcdedc2129e71d302c4eed98d635cb5bc81e75f3b14 |
| TASK-027 endpoint | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |
| q9_anchor_direct_g045 | 600 | 279abcfe4821d08b5616c2c1730b2065a471b11ea203602c530920adb222ca63 |
| q9_anchor_hybrid_g045 | 600 | e85718a41c425ffe535874444a59f0a282e9dfae39cb73385ce54ce953ba8be5 |
| Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| CausalDDx-GRPO-only (ontology) | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |

## Compare scheduled training responses with equal lesion weights · 2026-12-25T05:09:19Z

On the same 341 training lesions, Qwen3.5-9B First mention 0.045 minus Direct 0.045 changed training correctness by +0.161 [-0.580, +0.845] percentage points and the fraction of responses with an assigned pair at or below the intact cap by +0.402 [-0.354, +1.130] points, with equal lesion weights. These exploratory comparisons describe one training trajectory per policy. They cannot establish clinical efficacy or isolate the contribution of any single change.

For each policy, steps 251–600 cover 11,200 responses to 1,400 Derm7pt diagnosis prompts. Keep all responses for the first five comparisons. The remaining six comparisons use only lesions with at least one assigned pair for each policy. Denominators on those lesions vary because responses and eligibility can differ. Within each comparison the pooled estimate weights each response or pair equally. The second estimate averages within-lesion fractions or means. "Mixed signs" requires distinct first occurrences of concepts with both signs. A repeated concept never counts as a new first occurrence.

Citation fallback means that no first claim had positive calibrated credit. It is separate from a missing sampled diagnosis span. The two upper limits are 2 nats for intact NLL and 1 for the contrast loss, with strict exceedance. A value within a limit does not guarantee a useful update. The derivatives can vanish for other reasons. Raw NLL depends on tokenization and sequence length.

All changes are in percentage points except intact NLL in nats. The intervals use 10,000 paired lesion draws within diagnosis strata, seed 2027. They are marginal 95% percentile intervals for the observed traces. They omit between-seed uncertainty. Each lesion retains its scheduled occurrences across updates. Class rows show point differences only. NA denotes no shared support.

| Backbone | Policy | Correct | Pairs | Lesions with pairs | Intact above cap | Both above cap | High on all views | Mixed signs | Any duplicate | Invalid format |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | Hybrid 0.020 | 8253 | 8253 | 309 | 6279 | 4203 | 1782 | 3458 | 3 | 23 |
| MedGemma-4B | Hybrid 0.040 | 7888 | 7888 | 312 | 2604 | 1834 | 4250 | 3594 | 1 | 0 |
| MedGemma-4B | First mention 0.025 | 9069 | 9069 | 301 | 8 | 6 | 4797 | 4587 | 23 | 0 |
| Qwen3.5-9B | Direct 0.045 | 10336 | 10336 | 327 | 25 | 24 | 3763 | 3640 | 1 | 0 |
| Qwen3.5-9B | Hybrid 0.045 | 10219 | 10219 | 325 | 20 | 15 | 3086 | 3684 | 2 | 0 |
| Qwen3.5-9B | First mention 0.045 | 10381 | 10381 | 326 | 8 | 6 | 3143 | 3715 | 4 | 0 |

| Backbone | Candidate minus reference | Both | Candidate only | Reference only | Neither | Candidate pairs on both | Reference pairs on both |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | 296 | 5 | 13 | 27 | 9026 | 8103 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | 297 | 4 | 15 | 25 | 8947 | 7806 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | 326 | 0 | 1 | 14 | 10381 | 10335 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | 324 | 2 | 1 | 14 | 10339 | 10218 |

| Backbone | Candidate minus reference | Base | Observation | Pooled difference [95%] | Equal-lesion difference [95%] |
| --- | --- | --- | --- | --- | --- |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | All responses | Correct | +7.286 [+4.971, +9.558] | +8.200 [+6.178, +10.284] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | All responses | Assigned pairs | +7.286 [+4.971, +9.558] | +8.200 [+6.178, +10.284] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | All responses | Pairs at or below the intact cap | +63.277 [+59.215, +67.201] | +71.329 [+67.997, +74.564] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | All responses | Any repeated concept | +0.179 [+0.090, +0.277] | +0.159 [+0.080, +0.250] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | All responses | Both first-claim polarities | +10.080 [+8.062, +12.170] | +9.820 [+7.849, +11.783] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | Absent citation | +1.084 [-0.369, +2.770] | -0.093 [-1.102, +0.984] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | Citation fallback | -1.805 [-3.317, -0.432] | -0.956 [-1.997, -0.002] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | Intact NLL (nats) | -133.906 [-138.401, -129.406] | -154.035 [-158.388, -149.761] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | Intact above cap | -77.164 [-79.462, -74.814] | -84.807 [-86.612, -82.928] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | Both above cap | -51.628 [-53.597, -49.690] | -57.076 [-59.178, -54.946] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | Common lesions, assigned pairs | All three probabilities ≥0.999 | +32.644 [+27.915, +37.380] | +42.951 [+38.660, +47.182] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | All responses | Correct | +10.545 [+7.870, +13.128] | +7.756 [+5.804, +9.735] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | All responses | Assigned pairs | +10.545 [+7.870, +13.128] | +7.756 [+5.804, +9.735] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | All responses | Pairs at or below the intact cap | +33.723 [+30.318, +37.027] | +35.163 [+32.298, +38.011] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | All responses | Any repeated concept | +0.196 [+0.107, +0.297] | +0.175 [+0.091, +0.266] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | All responses | Both first-claim polarities | +8.866 [+7.056, +10.717] | +8.738 [+7.042, +10.429] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | Absent citation | +1.695 [+0.030, +3.481] | -0.589 [-1.522, +0.332] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | Citation fallback | -1.000 [-2.336, +0.230] | -0.338 [-1.279, +0.503] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | Intact NLL (nats) | -23.980 [-25.834, -22.172] | -27.240 [-29.538, -25.029] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | Intact above cap | -33.089 [-35.392, -30.784] | -36.037 [-38.850, -33.090] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | Both above cap | -23.285 [-25.255, -21.347] | -24.305 [-26.687, -21.841] |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | Common lesions, assigned pairs | All three probabilities ≥0.999 | -0.368 [-4.517, +3.896] | +5.284 [+0.924, +9.575] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | All responses | Correct | +0.402 [-0.232, +0.995] | +0.161 [-0.580, +0.845] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | All responses | Assigned pairs | +0.402 [-0.232, +0.995] | +0.161 [-0.580, +0.845] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | All responses | Pairs at or below the intact cap | +0.554 [-0.082, +1.157] | +0.402 [-0.354, +1.130] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | All responses | Any repeated concept | +0.027 [+0.000, +0.062] | +0.024 [+0.000, +0.058] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | All responses | Both first-claim polarities | +0.670 [-0.090, +1.554] | +0.631 [-0.107, +1.392] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Absent citation | -0.110 [-0.530, +0.317] | -0.487 [-1.071, +0.046] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Citation fallback | -0.087 [-0.294, +0.126] | -0.112 [-0.328, +0.096] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Intact NLL (nats) | -0.015 [-0.024, -0.008] | -0.045 [-0.087, -0.010] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Intact above cap | -0.155 [-0.403, +0.019] | -0.760 [-1.714, -0.060] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | Both above cap | -0.165 [-0.413, +0.009] | -0.663 [-1.666, +0.137] |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | Common lesions, assigned pairs | All three probabilities ≥0.999 | -6.134 [-8.492, -3.714] | -4.777 [-6.699, -2.890] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | All responses | Correct | +1.446 [+0.454, +2.612] | +0.813 [-0.060, +1.776] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | All responses | Assigned pairs | +1.446 [+0.454, +2.612] | +0.813 [-0.060, +1.776] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | All responses | Pairs at or below the intact cap | +1.554 [+0.550, +2.737] | +0.973 [+0.057, +1.985] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | All responses | Any repeated concept | +0.018 [-0.018, +0.054] | +0.015 [-0.018, +0.052] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | All responses | Both first-claim polarities | +0.277 [-0.468, +1.145] | +0.475 [-0.258, +1.282] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | Absent citation | +0.089 [-0.356, +0.558] | -0.464 [-0.984, -0.011] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | Citation fallback | -0.016 [-0.268, +0.301] | -0.107 [-0.257, +0.039] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | Intact NLL (nats) | -0.013 [-0.019, -0.007] | -0.041 [-0.079, -0.012] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | Intact above cap | -0.109 [-0.247, -0.010] | -0.769 [-1.796, -0.032] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | Both above cap | -0.079 [-0.217, +0.028] | -0.405 [-1.531, +0.581] |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | Common lesions, assigned pairs | All three probabilities ≥0.999 | +0.198 [-1.677, +2.095] | +0.380 [-1.062, +1.810] |

### Training points by diagnosis

| Backbone | Candidate minus reference | Class | Lesions | Observation | Pooled change | Equal-lesion change |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 19 | Correct | +3.528 | +3.854 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 19 | Assigned pairs | +3.528 | +3.854 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 19 | Pairs at or below the intact cap | +84.893 | +85.524 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 19 | Any repeated concept | +0.230 | +0.247 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 19 | Both first-claim polarities | +4.064 | +3.921 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 80 | Correct | +8.074 | +8.247 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 80 | Assigned pairs | +8.074 | +8.247 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 80 | Pairs at or below the intact cap | +54.320 | +54.023 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 80 | Any repeated concept | +0.142 | +0.133 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 80 | Both first-claim polarities | +23.229 | +23.377 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 199 | Correct | +8.594 | +9.354 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 199 | Assigned pairs | +8.594 | +9.354 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 199 | Pairs at or below the intact cap | +87.960 | +88.437 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 199 | Any repeated concept | +0.138 | +0.147 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 199 | Both first-claim polarities | +6.549 | +6.020 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 29 | Correct | -5.374 | -4.668 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 29 | Assigned pairs | -5.374 | -4.668 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 29 | Pairs at or below the intact cap | -5.374 | -4.668 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 29 | Any repeated concept | +0.302 | +0.257 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 29 | Both first-claim polarities | +2.053 | +2.580 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 14 | Correct | +24.154 | +24.076 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 14 | Assigned pairs | +24.154 | +24.076 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 14 | Pairs at or below the intact cap | +66.447 | +65.203 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 14 | Any repeated concept | +0.188 | +0.170 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 14 | Both first-claim polarities | +9.492 | +9.378 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | Absent citation | +1.817 | +2.634 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | Citation fallback | +0.311 | +0.334 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | Intact NLL (nats) | -137.290 | -135.834 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | Intact above cap | -93.894 | -94.578 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | Both above cap | -62.035 | -62.760 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | basal cell carcinoma | 18 | All three probabilities ≥0.999 | +34.593 | +33.446 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | Absent citation | -0.991 | -4.054 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | Citation fallback | -7.790 | -5.940 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | Intact NLL (nats) | -110.264 | -111.449 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | Intact above cap | -67.416 | -67.728 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | Both above cap | -49.901 | -51.811 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | melanoma | 65 | All three probabilities ≥0.999 | +42.458 | +40.141 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | Absent citation | -0.071 | +0.700 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | Citation fallback | +0.485 | +0.453 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | Intact NLL (nats) | -188.352 | -188.734 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | Intact above cap | -99.974 | -99.448 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | Both above cap | -66.221 | -65.646 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | nevus | 181 | All three probabilities ≥0.999 | +61.703 | +59.201 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | Absent citation | +5.037 | +2.787 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | Citation fallback | -0.422 | +0.654 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | Intact NLL (nats) | +0.011 | +0.014 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | Intact above cap | +0.000 | +0.000 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | Both above cap | +0.000 | +0.000 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | other | 21 | All three probabilities ≥0.999 | -69.419 | -70.633 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | Absent citation | +0.092 | +0.304 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | Citation fallback | +0.141 | +0.130 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | Intact NLL (nats) | -152.029 | -158.611 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | Intact above cap | -99.577 | -90.744 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | Both above cap | -53.045 | -46.844 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.020 | seborrheic keratosis | 11 | All three probabilities ≥0.999 | +28.169 | +24.558 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 19 | Correct | -0.383 | -0.234 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 19 | Assigned pairs | -0.383 | -0.234 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 19 | Pairs at or below the intact cap | +34.509 | +34.742 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 19 | Any repeated concept | +0.230 | +0.247 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 19 | Both first-claim polarities | +4.525 | +4.337 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 80 | Correct | +5.382 | +5.430 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 80 | Assigned pairs | +5.382 | +5.430 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 80 | Pairs at or below the intact cap | +15.970 | +15.969 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 80 | Any repeated concept | +0.177 | +0.172 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 80 | Both first-claim polarities | +17.068 | +16.897 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 199 | Correct | +4.986 | +5.125 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 199 | Assigned pairs | +4.986 | +5.125 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 199 | Pairs at or below the intact cap | +42.004 | +42.939 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 199 | Any repeated concept | +0.138 | +0.147 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 199 | Both first-claim polarities | +6.549 | +6.428 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 29 | Correct | +17.572 | +17.569 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 29 | Assigned pairs | +17.572 | +17.569 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 29 | Pairs at or below the intact cap | +20.592 | +20.529 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 29 | Any repeated concept | +0.362 | +0.329 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 29 | Both first-claim polarities | +3.804 | +4.491 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 14 | Correct | +49.436 | +48.977 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 14 | Assigned pairs | +49.436 | +48.977 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 14 | Pairs at or below the intact cap | +66.447 | +65.203 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 14 | Any repeated concept | +0.188 | +0.170 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 14 | Both first-claim polarities | +9.774 | +9.716 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | Absent citation | +2.482 | +1.523 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | Citation fallback | +1.810 | +1.309 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | Intact NLL (nats) | -23.049 | -22.985 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | Intact above cap | -38.527 | -38.481 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | Both above cap | -30.144 | -30.328 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | basal cell carcinoma | 18 | All three probabilities ≥0.999 | -8.479 | -9.948 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | Absent citation | -2.772 | -4.830 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | Citation fallback | -4.441 | -3.006 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | Intact NLL (nats) | -10.689 | -10.129 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | Intact above cap | -14.783 | -14.727 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | Both above cap | -12.640 | -13.709 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | melanoma | 67 | All three probabilities ≥0.999 | -4.266 | -7.131 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | Absent citation | +0.272 | +0.643 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | Citation fallback | +0.434 | +0.374 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | Intact NLL (nats) | -35.994 | -35.744 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | Intact above cap | -44.740 | -44.569 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | Both above cap | -29.714 | -29.348 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | nevus | 182 | All three probabilities ≥0.999 | +18.851 | +17.275 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | Absent citation | +3.115 | +0.273 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | Citation fallback | +0.109 | +0.376 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | Intact NLL (nats) | -0.586 | -0.536 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | Intact above cap | -5.640 | -5.418 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | Both above cap | -3.760 | -3.581 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | other | 21 | All three probabilities ≥0.999 | -51.440 | -54.382 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | Absent citation | -0.168 | -0.159 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | Citation fallback | +0.168 | +0.159 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | Intact NLL (nats) | -49.746 | -53.471 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | Intact above cap | -99.497 | -88.687 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | Both above cap | -61.793 | -37.517 |
| MedGemma-4B | First mention 0.025 minus Hybrid 0.040 | seborrheic keratosis | 9 | All three probabilities ≥0.999 | +29.481 | +24.911 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Correct | +0.077 | +0.073 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Assigned pairs | +0.077 | +0.073 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Pairs at or below the intact cap | +0.077 | +0.073 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Both first-claim polarities | +2.914 | +2.401 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 80 | Correct | +0.496 | +0.531 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 80 | Assigned pairs | +0.496 | +0.531 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 80 | Pairs at or below the intact cap | +0.637 | +0.687 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 80 | Any repeated concept | +0.035 | +0.031 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 80 | Both first-claim polarities | +0.071 | -0.098 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 199 | Correct | -0.391 | -0.314 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 199 | Assigned pairs | -0.391 | -0.314 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 199 | Pairs at or below the intact cap | -0.092 | +0.037 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 199 | Any repeated concept | +0.023 | +0.021 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 199 | Both first-claim polarities | +1.034 | +0.984 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 29 | Correct | +2.657 | +2.392 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 29 | Assigned pairs | +2.657 | +2.392 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 29 | Pairs at or below the intact cap | +2.657 | +2.392 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 29 | Any repeated concept | +0.060 | +0.054 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 29 | Both first-claim polarities | +0.181 | +0.008 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Correct | +0.282 | +0.298 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Assigned pairs | +0.282 | +0.298 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Pairs at or below the intact cap | +0.282 | +0.298 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 14 | Both first-claim polarities | -1.222 | -1.337 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Absent citation | -1.354 | -1.061 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Citation fallback | -0.386 | -0.357 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Intact NLL (nats) | -0.021 | -0.021 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | basal cell carcinoma | 19 | All three probabilities ≥0.999 | +16.752 | +17.180 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | Absent citation | -0.711 | -0.799 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | Citation fallback | -0.018 | -0.350 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | Intact NLL (nats) | -0.011 | -0.040 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | Intact above cap | -0.159 | -0.450 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | Both above cap | -0.159 | -0.450 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | melanoma | 74 | All three probabilities ≥0.999 | -13.464 | -13.260 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | Absent citation | +0.235 | -0.581 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | Citation fallback | -0.090 | +0.010 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | Intact NLL (nats) | -0.022 | -0.065 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | Intact above cap | -0.289 | -1.102 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | Both above cap | -0.313 | -0.938 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | nevus | 194 | All three probabilities ≥0.999 | -0.120 | -0.653 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | Absent citation | +0.429 | +0.848 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | Citation fallback | -0.050 | -0.251 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | Intact NLL (nats) | -0.004 | +0.059 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | Intact above cap | -0.002 | -0.026 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | Both above cap | -0.002 | -0.026 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | other | 26 | All three probabilities ≥0.999 | -16.659 | -16.750 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Absent citation | +0.719 | +0.862 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Citation fallback | +0.095 | +0.070 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Intact NLL (nats) | -0.003 | -0.003 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Direct 0.045 | seborrheic keratosis | 13 | All three probabilities ≥0.999 | -26.901 | -26.178 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Correct | -0.077 | -0.073 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Assigned pairs | -0.077 | -0.073 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Pairs at or below the intact cap | -0.077 | -0.073 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Both first-claim polarities | +0.767 | +0.175 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 80 | Correct | +1.239 | +1.214 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 80 | Assigned pairs | +1.239 | +1.214 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 80 | Pairs at or below the intact cap | +1.275 | +1.245 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 80 | Any repeated concept | +0.035 | +0.031 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 80 | Both first-claim polarities | -1.062 | -1.244 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 199 | Correct | -0.597 | -0.544 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 199 | Assigned pairs | -0.597 | -0.544 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 199 | Pairs at or below the intact cap | -0.345 | -0.283 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 199 | Any repeated concept | +0.000 | +0.005 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 199 | Both first-claim polarities | +1.287 | +1.335 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 29 | Correct | +7.126 | +8.131 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 29 | Assigned pairs | +7.126 | +8.131 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 29 | Pairs at or below the intact cap | +7.126 | +8.131 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 29 | Any repeated concept | +0.060 | +0.054 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 29 | Both first-claim polarities | -0.181 | -0.146 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 14 | Correct | +3.383 | +3.867 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 14 | Assigned pairs | +3.383 | +3.867 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 14 | Pairs at or below the intact cap | +3.383 | +3.867 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 14 | Any repeated concept | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 14 | Both first-claim polarities | -0.188 | -0.241 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Absent citation | +0.123 | +0.429 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Citation fallback | +0.002 | -0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Intact NLL (nats) | -0.023 | -0.022 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | basal cell carcinoma | 19 | All three probabilities ≥0.999 | +18.067 | +18.622 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | Absent citation | +0.534 | -0.270 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | Citation fallback | -0.005 | -0.269 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | Intact NLL (nats) | -0.003 | +0.005 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | Intact above cap | -0.041 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | Both above cap | -0.041 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | melanoma | 74 | All three probabilities ≥0.999 | -1.480 | -1.286 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | Absent citation | -0.121 | -0.649 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | Citation fallback | -0.183 | -0.049 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | Intact NLL (nats) | -0.021 | -0.067 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | Intact above cap | -0.240 | -1.263 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | Both above cap | -0.192 | -0.694 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | nevus | 194 | All three probabilities ≥0.999 | +1.434 | +0.937 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | Absent citation | -0.548 | -0.555 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | Citation fallback | +0.660 | -0.098 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | Intact NLL (nats) | +0.002 | -0.013 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | Intact above cap | -0.004 | -0.182 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | Both above cap | +0.071 | +0.139 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | other | 24 | All three probabilities ≥0.999 | -12.884 | -11.477 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | Absent citation | +0.050 | +0.043 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | Citation fallback | -0.301 | -0.223 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | Intact NLL (nats) | -0.006 | -0.008 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | Intact above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | Both above cap | +0.000 | +0.000 |
| Qwen3.5-9B | First mention 0.045 minus Hybrid 0.045 | seborrheic keratosis | 13 | All three probabilities ≥0.999 | -4.267 | -3.234 |

The archived per-step receipts, final adapters and training orders matched the signed records. Two arithmetic implementations agreed on every lesion sum, and the largest error over paired draws and intervals was 2.98e-13. Program revision a40f647c8ae990c2f1155e230f4371aa6127d917. Plan ee8dae3ee223accf728f5614dbd47070df4a01aef854d67b23db77b8de3e43fb. Aggregate result 6848e8bd8169ee78443425052280013f252a540bab1642b568b2d7c4e957e6e5.

## Distinguish citation selection from diagnostic span fallback · 2026-12-25T05:22:10Z

The first diagnostic mention was aligned in every eligible diagnostic pair. At the separate step of choosing a cited finding, MedGemma used 8,720 of 51,002 pairs and Qwen used 4,335 of 48,266 pairs with no positive calibrated candidate. These counts describe training coverage. A nonpositive candidate score gives no ground truth about the assertion.

We checked all 4,800 rank receipts over 307,200 sampled answers against the signed training digests. For every assignment we reconstructed the nonduplicate candidates, tested whether any calibrated score exceeded zero and checked the selected maximum by information weight and then score. The original rule permits either assertion polarity. We retained every assigned pair. The denominator for selecting a citation includes direct binary questions. The denominator for diagnostic span fallback includes only eligible diagnostic pairs.

| Backbone | Parsed observations | Scored observations | Bound pairs | Positive candidate | None positive | None positive % | Diagnosis pairs | Direct diagnostic fallback |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | 260883 | 260883 | 51002 | 42282 | 8720 | 17.10 | 11374 | 0 |
| Qwen3.5-9B | 247804 | 247801 | 48266 | 43931 | 4335 | 8.98 | 11824 | 0 |

Percentages below use the indicated route and the sign of the cited assertion. The sign describes presence or absence. It does not describe the calibrated score.

| Backbone | Route | Cited sign | Pairs | None positive | None positive % |
| --- | --- | --- | ---: | ---: | ---: |
| MedGemma-4B | First diagnosis | absent | 9127 | 63 | 0.69 |
| MedGemma-4B | First diagnosis | present | 2247 | 505 | 22.47 |
| MedGemma-4B | Direct binary | absent | 30074 | 5829 | 19.38 |
| MedGemma-4B | Direct binary | present | 9554 | 2323 | 24.31 |
| Qwen3.5-9B | First diagnosis | absent | 8346 | 109 | 1.31 |
| Qwen3.5-9B | First diagnosis | present | 3478 | 130 | 3.74 |
| Qwen3.5-9B | Direct binary | absent | 27393 | 2422 | 8.84 |
| Qwen3.5-9B | Direct binary | present | 9049 | 1674 | 18.50 |

Derm1M nominations have no placebo and contribute zero bound pairs. Their counts stay separate.

| Backbone | Training source | Nominations | None positive | Bound pairs |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Derm1M | 40726 | 6531 | 0 |
| MedGemma-4B | Derm7pt | 23362 | 5749 | 23362 |
| MedGemma-4B | IU-Xray | 7074 | 506 | 7074 |
| MedGemma-4B | SkinCon | 20566 | 2465 | 20566 |
| Qwen3.5-9B | Derm1M | 37567 | 3739 | 0 |
| Qwen3.5-9B | Derm7pt | 23312 | 2573 | 23312 |
| Qwen3.5-9B | IU-Xray | 6352 | 232 | 6352 |
| Qwen3.5-9B | SkinCon | 18602 | 1530 | 18602 |

Only Qwen update 250 has a gap between parsed observations and scored evidence, with 396 versus 393. All 256 answers at this update met format requirements, none hit the length cap and all 121 binding records reconciled. The parser and reader can filter spans or excluded concepts. The saved receipts contain the scored evidence and cannot identify a unique cause for the three unscored observations. We retain the discrepancy without imputing scores.

The nonpositive-candidate check follows the [December 25 review](../AUDITS/EXTERNAL_AUDIT_REPORT_1225.md). It uses only training outputs. No model, run, threshold or metric was selected. Implementation follows the training parser in causalddx/rl/interventions.py, weighting in causalddx/rl/reader.py and independent receipts in scripts/audit_reader_training.py. Two CPU replays matched the same aggregate digest 6d14bb05cedff3d7c5b05e08e83e8247f22e726641d2a0f088821083dd7925a6. Replay program a803b06ad184967302bd883f68341fa51eab19a2ce2e1ad27be2ea4a3245c257.

## Check matched first and final training mentions for q9 · 2026-12-25T05:27:46Z

All six readbacks used only training data. The projection retained 176 of 176 assigned responses across 11 distinct training prompts. Each row averages the responses within a prompt, then gives all prompts equal weight. TASK-026 rows use the corresponding source arm on each draw. Each delta compares the same input and edits. ΔP is placebo minus cited probability in percentage points. NLL is in nats. The cap columns give percentage points for differences. The omit-one range shows sensitivity to individual prompts.

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 11 | 176 | 0.00172 | +1.771 | [+0.122, +1.956] | -0.000 | 0.00 | 0.00 |
| TASK-026 at 600 | 11 | 176 | 0.00082 | +14.427 | [+11.304, +15.869] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 200 | 11 | 176 | 0.01258 | +3.819 | [+0.158, +4.216] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 11 | 176 | 0.00122 | +22.205 | [+16.306, +24.426] | +0.001 | 0.00 | 0.00 |
| Outcome-GRPO | 11 | 176 | 0.00199 | +3.342 | [+0.058, +3.677] | +0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 11 | 176 | 0.00367 | +1.597 | [+0.233, +1.854] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 200 | 11 | 176 | -0.01136 | +18.386 | [+12.211, +20.223] | +0.001 | 0.00 | 0.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 11 | 176 | -0.00089 | +12.656 | [+9.642, +13.919] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus Outcome-GRPO | 11 | 176 | -0.00077 | +18.863 | [+12.632, +20.749] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 11 | 176 | -0.00244 | +20.609 | [+14.558, +22.668] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 11 | 176 | 0.00040 | +7.778 | [+4.737, +9.158] | +0.001 | 0.00 | 0.00 |

| Slice | Condition | Prompts | Draws | First ΔP | Draw-weighted ΔP | Initial token ΔP | Reordered ΔP |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| all | TASK-027 at 600 | 11 | 176 | +22.205 | +22.205 | +22.205 | +22.205 |
| all | TASK-027 at 600 minus TASK-027 at 200 | 11 | 176 | +18.386 | +18.386 | +18.386 | +18.386 |
| all | TASK-027 at 600 minus Outcome-GRPO | 11 | 176 | +18.863 | +18.863 | +18.863 | +18.863 |
| all | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 11 | 176 | +20.609 | +20.609 | +20.609 | +20.609 |
| negative | TASK-027 at 600 | 10 | 144 | +20.553 | +18.069 | +20.552 | +20.553 |
| negative | TASK-027 at 600 minus TASK-027 at 200 | 10 | 144 | +16.458 | +13.537 | +16.458 | +16.458 |
| negative | TASK-027 at 600 minus Outcome-GRPO | 10 | 144 | +16.791 | +13.965 | +16.791 | +16.791 |
| negative | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 144 | +19.356 | +16.390 | +19.357 | +19.356 |
| positive | TASK-027 at 600 | 3 | 32 | +27.361 | +40.819 | +27.361 | +27.361 |
| positive | TASK-027 at 600 minus TASK-027 at 200 | 3 | 32 | +26.897 | +40.207 | +26.897 | +26.897 |
| positive | TASK-027 at 600 minus Outcome-GRPO | 3 | 32 | +27.481 | +40.904 | +27.481 | +27.481 |
| positive | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 3 | 32 | +25.747 | +39.590 | +25.747 | +25.747 |
| specific | TASK-027 at 600 | 10 | 160 | +17.245 | +17.245 | +17.245 | +17.245 |
| specific | TASK-027 at 600 minus TASK-027 at 200 | 10 | 160 | +17.088 | +17.088 | +17.088 | +17.088 |
| specific | TASK-027 at 600 minus Outcome-GRPO | 10 | 160 | +17.188 | +17.188 | +17.188 | +17.188 |
| specific | TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 10 | 160 | +17.012 | +17.012 | +17.013 | +17.012 |

### Responses from q9_anchor_direct_g045

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 11 | 88 | 0.00138 | +1.181 | [+0.115, +1.309] | -0.000 | 0.00 | 0.00 |
| TASK-026 at 600 | 11 | 88 | 0.00051 | +18.535 | [+13.053, +20.390] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 200 | 11 | 88 | 0.01254 | +3.798 | [+0.134, +4.201] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 11 | 88 | 0.00122 | +22.151 | [+16.871, +24.366] | +0.001 | 0.00 | 0.00 |
| Outcome-GRPO | 11 | 88 | 0.00199 | +3.340 | [+0.056, +3.676] | +0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 11 | 88 | 0.00351 | +1.552 | [+0.184, +1.880] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 200 | 11 | 88 | -0.01132 | +18.354 | [+12.778, +20.188] | +0.001 | 0.00 | 0.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 11 | 88 | -0.00087 | +17.354 | [+12.938, +19.091] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus Outcome-GRPO | 11 | 88 | -0.00077 | +18.811 | [+13.198, +20.691] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 11 | 88 | -0.00229 | +20.599 | [+15.170, +22.658] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 11 | 88 | 0.00071 | +3.616 | [-3.507, +5.211] | +0.001 | 0.00 | 0.00 |

### Responses from q9_anchor_hybrid_g045

| Condition | Prompts | Draws | First NLL | First ΔP | Omit-one range | Final ΔP | Intact above cap (%) | Both above (%) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-026 at 250 | 11 | 88 | 0.00205 | +2.361 | [+0.129, +2.603] | -0.000 | 0.00 | 0.00 |
| TASK-026 at 600 | 11 | 88 | 0.00113 | +10.318 | [+2.759, +11.350] | +0.000 | 0.00 | 0.00 |
| TASK-027 at 200 | 11 | 88 | 0.01262 | +3.841 | [+0.181, +4.231] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 | 11 | 88 | 0.00122 | +22.259 | [+15.741, +24.485] | +0.001 | 0.00 | 0.00 |
| Outcome-GRPO | 11 | 88 | 0.00199 | +3.344 | [+0.060, +3.679] | -0.000 | 0.00 | 0.00 |
| CausalDDx-GRPO-only (ontology) | 11 | 88 | 0.00382 | +1.641 | [+0.282, +1.828] | -0.000 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-027 at 200 | 11 | 88 | -0.01139 | +18.418 | [+11.644, +20.259] | +0.001 | 0.00 | 0.00 |
| TASK-026 at 600 minus TASK-026 at 250 | 11 | 88 | -0.00092 | +7.957 | [+0.194, +9.426] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus Outcome-GRPO | 11 | 88 | -0.00077 | +18.915 | [+12.066, +20.806] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus CausalDDx-GRPO-only (ontology) | 11 | 88 | -0.00260 | +20.618 | [+13.945, +22.678] | +0.001 | 0.00 | 0.00 |
| TASK-027 at 600 minus TASK-026 at 600 | 11 | 88 | 0.00009 | +11.940 | [+7.749, +13.466] | +0.000 | 0.00 | 0.00 |

Negative and positive refer to the cited finding. The specific subset excludes the other diagnosis class. The matching-token subset has identical label tokens at both positions. The initial-token column keeps just the first label token. The reordered column swaps the two edited blocks and restores their order for scoring.

The maximum difference from the earlier readback was 0 nats. Reversing the edited blocks and recomputing the label sum gave a maximum difference of 3.4978e-07 nats. SQL independently checked 1,584 reductions. These few prompts document conditional training behavior. Conditioning on correct earlier responses precludes estimating generalization. No held-out prompt, model selection or update was involved. Results 834f9f144aa9c3decf5ed0b3fe2caebf3b8398c5ff0612370ea7cfbd3aa8868e.

## Seal all 18,400 first answers on the screened development fold · 2026-12-25T05:30:18Z

Verified 80 logical shards and all five adapters per backbone against the input commitments. Each stored prompt matched its independently reconstructed template. The seal is 0d37013f25733d4921a9d2ecd79231c10caa5008473f0067e7a59e3e2c5fab22. A separate CPU analysis can now join the frozen development references.

## Verify the masked development panel and paired intervals · 2026-12-25T05:30:57Z

The 10 fixed policies each returned 1,840 screened development responses. A direct replay and an independent computation verified all 192 estimates and intervals. The clinical leaderboard remains reserved for its prespecified clinical rows. This development analysis did not select a policy or alter training.

The first four panels use the primary development fold. The last two are sensitivity analyses excluding five lesions with the same image in both slots. A contrast subtracts the right-hand policy from the left-hand policy. Values are percentages, differences are percentage points, and brackets show paired 95% intervals.

### Derm7pt diagnosis

181 questions from 181 cases. Reference counts are basal cell carcinoma 7, melanoma 56, nevus 88, other 22, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 60.58 [54.12, 67.92] | 51.79 [39.29, 64.29] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 57.24 [52.08, 62.27] | 58.93 [46.43, 71.43] | 2 |
| MedGemma CausalDDx-GRPO-only (ontology) | 61.92 [53.08, 70.36] | 62.50 [50.00, 75.00] | 0 |
| MedGemma CausalDDx-v1 | 58.44 [53.15, 63.57] | 53.57 [41.07, 66.07] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 56.01 [46.14, 66.07] | 66.07 [53.57, 78.57] | 1 |
| Qwen Outcome-GRPO | 61.30 [51.40, 71.33] | 57.14 [44.64, 69.64] | 0 |
| Qwen Occlusion-VPMI-GRPO | 59.29 [49.80, 68.86] | 60.71 [48.21, 73.21] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 56.79 [47.89, 65.29] | 60.71 [48.21, 73.21] | 0 |
| Qwen CausalDDx-v1 | 56.30 [47.44, 65.03] | 57.14 [44.64, 69.64] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 62.08 [51.17, 72.95] | 57.14 [44.64, 69.64] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -4.58 [-13.02, +3.83] | +14.29 [+5.36, +25.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -5.91 [-13.44, +0.58] | +3.57 [+0.00, +8.93] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -2.44 [-11.88, +7.27] | +12.50 [+3.57, +23.21] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.78 [-6.17, +6.27] | +0.00 [-5.36, +5.36] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +5.29 [-3.51, +14.09] | -3.57 [-10.71, +3.57] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +5.78 [-3.34, +14.84] | +0.00 [-10.71, +10.71] |

### Derm7pt checklist

1,267 questions from 181 cases. Reference counts are absent 929, present 338.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 43.82 [37.80, 49.44] | 88.81 [85.98, 91.38] | 29 |
| MedGemma CausalDDx-GRPO-only (ontology) | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] | 0 |
| MedGemma CausalDDx-v1 | 51.95 [46.38, 56.92] | 89.45 [86.62, 92.02] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 44.24 [38.40, 49.57] | 91.28 [88.75, 93.57] | 0 |
| Qwen Outcome-GRPO | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] | 0 |
| Qwen Occlusion-VPMI-GRPO | 66.49 [62.62, 70.26] | 81.70 [78.64, 84.66] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] | 0 |
| Qwen CausalDDx-v1 | 61.29 [56.16, 65.99] | 91.07 [88.96, 92.99] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 62.06 [57.19, 66.56] | 90.20 [88.12, 92.19] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -8.32 [-12.33, -4.69] | +2.91 [+1.69, +4.15] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -6.53 [-10.56, -2.58] | +1.72 [+0.53, +2.94] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -7.71 [-11.12, -4.42] | +1.83 [+0.43, +3.21] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -2.09 [-5.13, +0.58] | +2.15 [+1.08, +3.29] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +3.42 [+0.98, +5.88] | -2.58 [-3.65, -1.61] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +0.77 [-0.96, +2.72] | -0.86 [-1.82, +0.11] |

### SkinCon, seen findings only

301 questions from 301 cases. Reference counts are absent 163, present 138.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 86.23 [81.92, 90.21] | 88.34 [83.44, 93.25] | 1 |
| MedGemma CausalDDx-GRPO-only (ontology) | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] | 0 |
| MedGemma CausalDDx-v1 | 87.05 [82.91, 90.91] | 88.34 [83.44, 93.25] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 86.64 [82.44, 90.58] | 88.34 [83.44, 93.25] | 0 |
| Qwen Outcome-GRPO | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] | 0 |
| Qwen Occlusion-VPMI-GRPO | 88.50 [84.81, 91.99] | 86.50 [80.98, 91.41] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] | 0 |
| Qwen CausalDDx-v1 | 89.61 [85.92, 93.09] | 90.18 [85.28, 94.48] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 89.68 [86.02, 93.14] | 89.57 [84.66, 93.87] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.72 [-2.36, +0.81] | -0.61 [-1.84, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -1.36 [-3.22, +0.28] | -1.84 [-4.29, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -0.41 [-2.15, +1.19] | +0.00 [-1.84, +1.84] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +1.11 [-0.32, +2.78] | +0.61 [-1.23, +2.45] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.63 [-1.43, +2.78] | -1.84 [-4.91, +0.61] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +0.07 [-1.43, +1.60] | -0.61 [-1.84, +0.00] |

### IU-Xray

91 questions from 91 cases. Reference counts are absent 78, present 13.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 78.26 [55.56, 96.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma CausalDDx-v1 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| Qwen Outcome-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen Occlusion-VPMI-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx-v1 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -3.67 [-10.29, +0.00] | -1.28 [-3.85, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Derm7pt diagnosis, distinct views

176 questions from 176 cases. Reference counts are basal cell carcinoma 7, melanoma 54, nevus 88, other 19, seborrheic keratosis 8.

| Policy | BAcc | Mal. Sens. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 62.69 [56.12, 70.02] | 53.70 [40.74, 66.67] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 59.11 [53.73, 64.37] | 61.11 [48.15, 74.07] | 2 |
| MedGemma CausalDDx-GRPO-only (ontology) | 64.53 [55.83, 72.89] | 64.81 [51.85, 77.78] | 0 |
| MedGemma CausalDDx-v1 | 60.70 [55.41, 65.66] | 55.56 [42.59, 68.52] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 58.51 [48.57, 68.48] | 68.52 [55.56, 81.48] | 1 |
| Qwen Outcome-GRPO | 62.87 [52.79, 72.62] | 59.26 [46.30, 72.22] | 0 |
| Qwen Occlusion-VPMI-GRPO | 60.88 [51.34, 70.11] | 62.96 [50.00, 75.93] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 58.67 [49.71, 67.30] | 62.96 [50.00, 75.93] | 0 |
| Qwen CausalDDx-v1 | 57.10 [48.13, 65.85] | 59.26 [46.30, 72.22] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 62.12 [50.89, 72.88] | 59.26 [46.30, 72.22] | 0 |

| Left | Right | BAcc | Mal. Sens. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -4.19 [-12.77, +4.24] | +14.81 [+5.56, +24.07] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -6.03 [-13.69, +0.51] | +3.70 [+0.00, +9.26] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -2.20 [-11.68, +7.45] | +12.96 [+3.70, +24.07] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.75 [-7.43, +4.58] | +0.00 [-5.56, +5.56] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +3.45 [-5.25, +12.14] | -3.70 [-11.11, +3.70] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +5.01 [-4.04, +14.00] | +0.00 [-9.26, +9.26] |

### Derm7pt checklist, distinct views

1,232 questions from 176 cases. Reference counts are absent 901, present 331.

| Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | ---: | ---: | ---: |
| MedGemma Outcome-GRPO | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] | 0 |
| MedGemma Occlusion-VPMI-GRPO | 44.73 [38.65, 50.26] | 89.35 [86.59, 91.92] | 26 |
| MedGemma CausalDDx-GRPO-only (ontology) | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] | 0 |
| MedGemma CausalDDx-v1 | 52.71 [47.13, 57.69] | 89.90 [87.07, 92.50] | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 44.87 [38.89, 50.18] | 91.45 [88.91, 93.81] | 0 |
| Qwen Outcome-GRPO | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] | 0 |
| Qwen Occlusion-VPMI-GRPO | 66.94 [63.03, 70.69] | 82.02 [78.88, 84.95] | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] | 0 |
| Qwen CausalDDx-v1 | 61.85 [56.62, 66.48] | 91.12 [88.98, 93.13] | 0 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 62.60 [57.64, 67.09] | 90.46 [88.23, 92.47] | 0 |

| Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -8.44 [-12.53, -4.65] | +2.66 [+1.45, +3.93] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -6.80 [-10.96, -2.85] | +1.55 [+0.33, +2.80] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-v1 | -7.84 [-11.30, -4.52] | +1.55 [+0.22, +2.91] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -2.10 [-5.14, +0.61] | +2.22 [+1.14, +3.36] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +3.42 [+1.02, +5.92] | -2.44 [-3.54, -1.47] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-v1 | +0.75 [-0.95, +2.68] | -0.67 [-1.60, +0.32] |

Estimates dcaf81a3cf4f472c7af384f508b8d05a621e3713de7cf275f37e207764b89baf. Independent verification 0f31b4ef710b3c4a195875786568df3c44729d2dbb7ee4e9b9bb7d6667d1b1be. Maximum absolute discrepancy 1.11e-16. The intervals condition on one training seed and the screened development sample.

## Verify first answers for q9_ddx_anchor_p250_g045 · 2026-12-25T05:31:55Z

Qwen3.5-9B with CausalDDx-DDxSpan-p250-g045-s2027 produced 78,302 responses to 39,151 questions in 56 rank files. The raw prompt yielded 935 invalid responses and the structured prompt yielded 0. Every structured first-answer invalid rate was below 1%. Both first-answer columns charge invalid generations as errors. The separate retry diagnostic permits one constrained label only for an invalid structured response. A valid retry does not imply a valid explanation.

Percentages below use the same adapters. Melanoma recall is the sensitivity endpoint on Derm7pt. The 207 DDI V–VI cases are already counted in the full sample. Macro F1 on finding questions averages per-finding positive F1.

| Panel | Protocol | N | Invalid | Acc | BAcc | Macro F1 | Sensitivity | Neg. Spec. | Pos. F1 |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | raw | 395 | 180 | 45.57 | 20.74 | 26.32 | 24.75 | — | — |
| Derm7pt | structured | 395 | 0 | 75.44 | 55.70 | 57.94 | 62.38 | — | — |
| Derm7pt | structured-closed-retry | 395 | 0 | 75.44 | 55.70 | 57.94 | 62.38 | — | — |
| Derm7pt checklist | raw | 2765 | 0 | 81.66 | — | 55.62 | — | 89.21 | 62.08 |
| Derm7pt checklist | structured | 2765 | 0 | 81.70 | — | 52.20 | — | 91.00 | 59.97 |
| Derm7pt checklist | structured-closed-retry | 2765 | 0 | 81.70 | — | 52.20 | — | 91.00 | 59.97 |
| SkinCon | raw | 31008 | 0 | 92.85 | — | 32.15 | — | 93.36 | 60.72 |
| SkinCon | structured | 31008 | 0 | 93.40 | — | 33.80 | — | 94.02 | 62.33 |
| SkinCon | structured-closed-retry | 31008 | 0 | 93.40 | — | 33.80 | — | 94.02 | 62.33 |
| IU-Xray | raw | 607 | 0 | 98.19 | — | 61.09 | — | 99.46 | 88.66 |
| IU-Xray | structured | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| IU-Xray | structured-closed-retry | 607 | 0 | 98.19 | — | 58.79 | — | 99.64 | 88.42 |
| MedThinkVQA | raw | 720 | 653 | 4.03 | — | — | — | — | — |
| MedThinkVQA | structured | 720 | 0 | 43.61 | — | — | — | — | — |
| MedThinkVQA | structured-closed-retry | 720 | 0 | 43.61 | — | — | — | — | — |
| DDI | raw | 656 | 28 | 59.45 | 62.17 | 58.31 | 67.84 | — | — |
| DDI V–VI | raw | 207 | 18 | 56.52 | 54.97 | 54.02 | 52.08 | — | — |
| DDI | structured | 656 | 0 | 64.18 | 65.17 | 60.86 | 67.25 | — | — |
| DDI V–VI | structured | 207 | 0 | 63.29 | 60.83 | 57.39 | 56.25 | — | — |
| DDI | structured-closed-retry | 656 | 0 | 64.18 | 65.17 | 60.86 | 67.25 | — | — |
| DDI V–VI | structured-closed-retry | 207 | 0 | 63.29 | 60.83 | 57.39 | 56.25 | — | — |
| Fitzpatrick17k | raw | 3000 | 74 | 76.40 | 76.40 | 77.16 | 67.80 | — | — |
| Fitzpatrick17k | structured | 3000 | 0 | 77.50 | 77.50 | 77.33 | 68.93 | — | — |
| Fitzpatrick17k | structured-closed-retry | 3000 | 0 | 77.50 | 77.50 | 77.33 | 68.93 | — | — |

The independent replay checked 87 point estimates using scikit-learn 1.6.1. It shared the answer extractor. The largest absolute discrepancy was 1.11e-16 before rounding. Adapter 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7. Prediction set 12b16d58cb64edfbbb7fd3bad9fa8f36ed7dd65d8e1f466ad6993e011781a36d. Clinical replay 55486d4f1217f9f55cd8bb3972c4104ba079dd07d9032857b28ba70097ed75f3.

| Panel | Input SHA-256 | Prediction SHA-256 | Prompt map SHA-256 | Label SHA-256 |
| --- | --- | --- | --- | --- |
| Derm7pt | a4287bb8f62ad35e26e7fc2b05720ab3de5ff8c9b655b3d702cf66a90e6bb263 | 0b8df9e1836637c26f15326ec9287aaa57a0a83fe610e87ffa8fbb51ce5260d6 | 8bc1e5aa4cc1225f6060e3dcb1339dc90ae3d269a570cf370a857216680570de | e53568bbe5d7bca741472cf9c6a0d4b2e0539316e4f94db38e52f6b863c90616 |
| Derm7pt_findings | f8fd8930b2a0af83608c5e8950850d99919e231688001aa696564d6c401096b6 | a80dfc4771dabb5e4acaa126b7118a7339eae86afbb1aae637fd5935925c30dc | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f | 274790f31c870f7cce3f40c5a8c15f9a0d70fcea4a12ff9a57f9cb91c75bd4ee |
| SkinCon | f77494d057816799f96bf3dc36d1f7bec7bf8551fe37dc25b2f800a6c74f5340 | c22c926f683127295b02abbbf853975b931bd2214aa5d8a2e96717d45412b1ca | 3d2e8aa0f37b9cb9f4857b7a3458a31c7abe1fc0b281290b84a44448d0f838c4 | 498e1cae3d02d034b23af2d3ad7dc1b00186edd1be275a482b18933d58b26276 |
| IU-Xray | ccd054dd99b8550ce1644f9d3716ea4833abbefd4b08688f1917b52c5a6fdb4a | 30a3f69016d9c53c0e483481c2319a6953785382c025a54c9b9630ecbda3cfd7 | e6919cfaae4e37e9ced945e7f299fad55d6af690fed573c760a107081fcd8c2a | de9b3db404b5911a83cc63af9414735be68bbbdf82f3fe51383cb7987ed6f4b5 |
| MedThinkVQA | c58f059f8d6f49c9868eebe07373cf5e5e6b321e0a5aa50e830363061a4755a4 | 5c5a82bdb8dbd1e60236cbde9063de114c73ebabe1a1b270139506de2cfb0da2 | 8cc3dbc9f1cd1e8d6ad831a7ea4ad9d079a366ba896c1e07f5b9638b4b5f46f9 | ab34fd900b411b5ee25f6472b0b45453a589645a65b2e4532e10fa2550f254c4 |
| DDI | 092069a7bb16a23435b924ccd4e7ae33f14ef0b2c86da3374a09e99a40d88948 | 40311ece12c16545e6a5eb17f35719557db0b43fd515578125b687d1d1394426 | 55b28eeef6b1b70899e3abe780918c5bacb6d5a58863ced0566ffcdec852cac5 | 2c54cb02b1c7079462d663e3731a126a355752c2234c101d5663061ffa298aa9 |
| Fitzpatrick17k | 0b08c724f5835dd310d5e5c6aed42dc83f55335812d9046d4b6f71cf290c2bba | 1d90a406a8768ff363dee508b50cdfff1cbc8a880010f94dfafba26c6614403f | d7ee108799c7309f90251658a0495206c9fe4b6b76435f0361f3ecd052b5876c | 8f611e37db15eb739ae11766b7e04a2e1e495d3e07eb386f35a69ccf304f582c |

## Verify paired development differences across fixed policies · 2026-12-25T05:32:19Z

The 12 fixed step-600 policies share the same 573 screened development cases. We verified 192 point estimates and 384 paired differences in two implementations. The analysis uses development responses only. It does not rank policies, change parameters or add clinical leaderboard rows.

Occlusion-GRPO uses the image occlusion V-PMI reward. CausalDDx-GRPO-only includes outcome and finding-mediated process RL without counterfactual visual binding. Values are percentages. Differences are left minus right in percentage points with marginal 95% percentile intervals. Each of 10,000 draws uses the same case indices across policies. A lesion and its seven criteria travel together. Invalid answers remain in the original denominator. The exposure is the entire training configuration. Curriculum, strength and sometimes process weight change together, so a difference cannot be attributed to a single component.

For diagnosis, gains count cases correct only on the left and losses count cases correct only on the right. The second pair of counts restricts the denominator to melanoma. These counts distinguish offsetting errors from identical decisions. Small class counts and the use of this fold for earlier development work limit generalization. The distinct-view panels check sensitivity to repeated files. SkinCon contains seen findings only.

### Derm7pt diagnosis

181 cases and 181 questions. Reference counts are basal cell carcinoma 7, melanoma 56, nevus 88, other 22, seborrheic keratosis 8.

| Backbone | Policy | Acc | BAcc | Macro-F1 | Mal. Sens. | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 67.96 [61.88, 74.03] | 60.58 [54.12, 67.92] | 54.85 [47.45, 63.29] | 51.79 [39.29, 64.29] | 0 |
| MedGemma-4B | Occlusion-GRPO | 67.40 [61.33, 73.48] | 57.24 [52.08, 62.27] | 51.73 [45.96, 57.76] | 58.93 [46.43, 71.43] | 2 |
| MedGemma-4B | CausalDDx-GRPO-only | 70.72 [64.64, 76.80] | 61.92 [53.08, 70.36] | 58.20 [49.83, 67.37] | 62.50 [50.00, 75.00] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 63.54 [57.46, 70.17] | 56.59 [50.16, 63.96] | 51.63 [44.25, 59.88] | 50.00 [37.50, 62.50] | 1 |
| MedGemma-4B | Historical · Hybrid 0.040 | 65.19 [58.56, 71.27] | 58.21 [51.72, 65.71] | 51.33 [43.08, 60.63] | 53.57 [41.07, 66.07] | 2 |
| MedGemma-4B | CausalDDx | 70.17 [64.09, 76.24] | 56.01 [46.14, 66.07] | 56.54 [46.49, 66.30] | 66.07 [53.57, 78.57] | 1 |
| Qwen3.5-9B | Outcome-GRPO | 70.72 [64.64, 76.80] | 61.30 [51.40, 71.33] | 57.64 [47.33, 67.20] | 57.14 [44.64, 69.64] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 70.72 [64.64, 76.80] | 59.29 [49.80, 68.86] | 55.58 [45.94, 65.40] | 60.71 [48.21, 73.21] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 66.85 [60.22, 72.93] | 56.79 [47.89, 65.29] | 51.85 [42.71, 61.38] | 60.71 [48.21, 73.21] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 72.38 [66.85, 77.90] | 62.53 [52.69, 72.47] | 60.21 [49.32, 69.99] | 55.36 [42.86, 67.86] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 71.82 [65.75, 77.35] | 60.71 [51.04, 70.39] | 58.77 [48.14, 68.82] | 55.36 [42.86, 67.86] | 0 |
| Qwen3.5-9B | CausalDDx | 72.38 [66.30, 78.45] | 62.08 [51.17, 72.95] | 62.41 [51.12, 72.55] | 57.14 [44.64, 69.64] | 0 |

| Backbone | Left | Right | Acc | BAcc | Macro-F1 | Mal. Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | -4.42 [-8.84, -0.55] | -3.99 [-8.47, +0.16] | -3.21 [-8.07, +1.78] | -1.79 [-10.71, +5.36] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | -3.87 [-8.29, +0.55] | -0.65 [-6.01, +5.84] | -0.09 [-6.02, +6.91] | -8.93 [-17.86, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -7.18 [-12.15, -2.76] | -5.32 [-11.49, +2.08] | -6.57 [-11.88, -0.87] | -12.50 [-21.43, -5.31] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | -2.76 [-7.18, +1.66] | -2.37 [-6.49, +1.62] | -3.52 [-8.29, +0.94] | +1.79 [-5.36, +8.93] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | -2.21 [-7.18, +2.76] | +0.97 [-4.84, +7.86] | -0.40 [-8.36, +8.06] | -5.36 [-16.07, +5.36] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -5.52 [-9.94, -1.10] | -3.70 [-9.64, +3.80] | -6.87 [-12.37, -1.02] | -8.93 [-17.86, -1.79] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +1.66 [-3.31, +6.63] | +1.62 [-2.70, +6.30] | -0.31 [-5.86, +5.17] | +3.57 [-5.36, +12.50] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | +2.21 [-2.21, +6.63] | -4.58 [-13.02, +3.83] | +1.69 [-6.67, +8.79] | +14.29 [+5.36, +25.00] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +2.76 [-1.10, +7.18] | -1.23 [-10.62, +8.25] | +4.81 [-4.71, +13.63] | +7.14 [+1.79, +14.29] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | -0.55 [-3.87, +2.76] | -5.91 [-13.44, +0.58] | -1.66 [-8.48, +3.54] | +3.57 [+0.00, +8.93] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | +6.63 [+2.21, +11.60] | -0.58 [-9.16, +7.66] | +4.91 [-3.40, +11.66] | +16.07 [+7.14, +26.79] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | +4.97 [+0.55, +9.39] | -2.21 [-10.59, +5.84] | +5.21 [-2.99, +12.19] | +12.50 [+5.36, +21.43] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | +1.66 [-1.10, +4.42] | +1.23 [-0.62, +3.60] | +2.57 [-0.15, +5.50] | -1.79 [-5.36, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | +1.66 [-1.66, +4.97] | +3.25 [-0.97, +9.19] | +4.62 [-0.99, +11.08] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | +5.52 [+1.10, +9.94] | +5.75 [-0.19, +12.82] | +8.36 [+0.97, +16.21] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | +1.10 [-1.66, +3.87] | -0.58 [-6.59, +3.96] | +1.12 [-5.89, +6.49] | -1.79 [-5.36, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | +1.10 [-2.21, +4.42] | +1.43 [-1.20, +4.51] | +3.18 [-1.22, +7.60] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +4.97 [+1.10, +9.39] | +3.93 [-0.81, +10.19] | +6.92 [+0.71, +14.70] | -5.36 [-12.50, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | -0.55 [-2.76, +1.66] | -1.82 [-7.50, +2.05] | -1.44 [-8.21, +3.54] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | +1.66 [-2.21, +5.52] | +0.78 [-6.17, +6.27] | +4.77 [-1.37, +10.58] | +0.00 [-5.36, +5.36] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | +1.66 [-2.21, +5.52] | +2.79 [-5.19, +10.55] | +6.83 [-0.73, +14.59] | -3.57 [-8.93, +0.00] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +5.52 [+1.10, +9.94] | +5.29 [-3.51, +14.09] | +10.57 [+1.49, +20.01] | -3.57 [-10.71, +3.57] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | +0.00 [-2.76, +2.76] | -0.45 [-7.08, +4.77] | +2.21 [-3.37, +7.62] | +1.79 [+0.00, +5.36] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +0.55 [-2.21, +3.31] | +1.36 [-6.07, +8.77] | +3.65 [-3.03, +11.60] | +1.79 [+0.00, +5.36] |

| Backbone | Left | Right | All gains | All losses | Melanoma gains | Melanoma losses |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | 4 | 12 | 2 | 3 |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | 5 | 12 | 1 | 6 |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | 4 | 17 | 0 | 7 |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | 6 | 11 | 3 | 2 |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | 9 | 13 | 3 | 6 |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | 4 | 14 | 0 | 5 |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | 12 | 9 | 4 | 2 |
| MedGemma-4B | CausalDDx | Outcome-GRPO | 12 | 8 | 8 | 0 |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | 11 | 6 | 4 | 0 |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | 4 | 5 | 2 | 0 |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | 17 | 5 | 9 | 0 |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | 14 | 5 | 7 | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | 5 | 2 | 0 | 1 |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | 7 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | 14 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | 5 | 3 | 0 | 1 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | 6 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | 13 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | 2 | 3 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | 8 | 5 | 1 | 1 |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | 9 | 6 | 0 | 2 |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | 15 | 5 | 1 | 3 |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | 4 | 4 | 1 | 0 |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | 4 | 3 | 1 | 0 |

### Derm7pt checklist

181 cases and 1,267 questions. Reference counts are absent 929, present 338.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 52.56 [47.35, 57.40] | 88.37 [85.62, 90.93] | 0 |
| MedGemma-4B | Occlusion-GRPO | 43.82 [37.80, 49.44] | 88.81 [85.98, 91.38] | 29 |
| MedGemma-4B | CausalDDx-GRPO-only | 50.77 [45.05, 56.15] | 89.56 [86.88, 92.00] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 45.95 [40.00, 51.39] | 92.36 [90.05, 94.38] | 0 |
| MedGemma-4B | Historical · Hybrid 0.040 | 49.29 [43.71, 54.48] | 90.64 [88.13, 92.89] | 0 |
| MedGemma-4B | CausalDDx | 44.24 [38.40, 49.57] | 91.28 [88.75, 93.57] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 64.15 [59.74, 68.39] | 88.05 [85.64, 90.33] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 66.49 [62.62, 70.26] | 81.70 [78.64, 84.66] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 58.64 [53.36, 63.60] | 92.79 [90.80, 94.66] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 59.56 [54.31, 64.51] | 91.71 [89.66, 93.65] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 57.71 [51.89, 63.05] | 93.65 [91.76, 95.41] | 0 |
| Qwen3.5-9B | CausalDDx | 62.06 [57.19, 66.56] | 90.20 [88.12, 92.19] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | -6.61 [-10.85, -2.75] | +3.98 [+2.31, +5.73] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | +2.13 [-1.44, +5.36] | +3.55 [+2.05, +5.17] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -4.82 [-8.95, -0.91] | +2.80 [+1.30, +4.29] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | -3.27 [-7.37, +0.69] | +2.26 [+0.83, +3.74] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | +5.47 [+1.48, +9.27] | +1.83 [+0.33, +3.51] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -1.48 [-5.55, +2.55] | +1.08 [-0.33, +2.60] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +3.34 [+0.38, +6.56] | -1.72 [-3.02, -0.42] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | -8.32 [-12.33, -4.69] | +2.91 [+1.69, +4.15] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +0.42 [-3.68, +4.31] | +2.48 [+1.09, +3.96] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | -6.53 [-10.56, -2.58] | +1.72 [+0.53, +2.94] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | -1.71 [-4.90, +1.47] | -1.08 [-2.25, +0.00] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | -5.05 [-8.09, -2.30] | +0.65 [-0.34, +1.63] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | -4.59 [-8.26, -1.30] | +3.66 [+2.26, +5.22] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | -6.93 [-11.21, -2.84] | +10.01 [+7.84, +12.31] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | +0.92 [-1.56, +3.47] | -1.08 [-1.91, -0.32] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | -6.44 [-10.52, -2.69] | +5.60 [+4.04, +7.30] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | -8.79 [-13.58, -4.18] | +11.95 [+9.65, +14.36] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | -0.93 [-3.88, +1.86] | +0.86 [+0.00, +1.72] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | -1.85 [-4.29, +0.39] | +1.94 [+1.07, +2.89] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | -2.09 [-5.13, +0.58] | +2.15 [+1.08, +3.29] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | -4.43 [-8.09, -0.94] | +8.50 [+6.63, +10.47] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +3.42 [+0.98, +5.88] | -2.58 [-3.65, -1.61] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | +2.50 [+0.50, +4.67] | -1.51 [-2.40, -0.73] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +4.35 [+1.44, +7.48] | -3.44 [-4.64, -2.36] |

### SkinCon seen findings

301 cases and 301 questions. Reference counts are absent 163, present 138.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 87.36 [83.33, 91.24] | 88.96 [84.05, 93.25] | 0 |
| MedGemma-4B | Occlusion-GRPO | 86.23 [81.92, 90.21] | 88.34 [83.44, 93.25] | 1 |
| MedGemma-4B | CausalDDx-GRPO-only | 88.00 [83.94, 91.81] | 90.18 [85.28, 94.48] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 86.64 [82.40, 90.53] | 88.34 [83.44, 93.25] | 0 |
| MedGemma-4B | Historical · Hybrid 0.040 | 87.68 [83.58, 91.49] | 89.57 [84.66, 93.87] | 0 |
| MedGemma-4B | CausalDDx | 86.64 [82.44, 90.58] | 88.34 [83.44, 93.25] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 88.57 [84.67, 92.20] | 88.96 [84.05, 93.25] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 88.50 [84.81, 91.99] | 86.50 [80.98, 91.41] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 89.05 [85.19, 92.70] | 91.41 [87.12, 95.71] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 88.89 [85.03, 92.42] | 89.57 [84.66, 93.87] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 89.21 [85.41, 92.75] | 90.18 [85.28, 94.48] | 0 |
| Qwen3.5-9B | CausalDDx | 89.68 [86.02, 93.14] | 89.57 [84.66, 93.87] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | -0.72 [-2.38, +0.80] | -0.61 [-1.84, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | +0.41 [-0.96, +1.93] | +0.00 [-2.45, +2.45] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -1.36 [-2.84, -0.31] | -1.84 [-4.29, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | +0.32 [-0.91, +1.65] | +0.61 [+0.00, +1.84] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | +1.45 [-0.32, +3.39] | +1.23 [-1.84, +4.29] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -0.32 [-1.38, +0.65] | -0.61 [-2.47, +1.23] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +1.04 [+0.00, +2.35] | +1.23 [+0.00, +3.07] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | -0.72 [-2.36, +0.81] | -0.61 [-1.84, +0.00] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +0.41 [-0.97, +1.93] | +0.00 [-2.45, +2.45] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | -1.36 [-3.22, +0.28] | -1.84 [-4.29, +0.00] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | +0.00 [-1.23, +1.22] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | -1.04 [-2.77, +0.50] | -1.23 [-3.07, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | +0.32 [-1.58, +2.21] | +0.61 [-1.23, +2.45] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | +0.39 [-1.81, +2.54] | +3.07 [+0.61, +6.13] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | -0.16 [-2.48, +2.20] | -1.84 [-4.91, +0.61] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | +0.64 [-1.34, +2.68] | +1.23 [-1.23, +3.68] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | +0.71 [-1.53, +2.95] | +3.68 [+1.23, +6.75] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +0.16 [-2.13, +2.45] | -1.23 [-3.68, +1.23] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | +0.32 [+0.00, +0.99] | +0.61 [+0.00, +1.84] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | +1.11 [-0.32, +2.78] | +0.61 [-1.23, +2.45] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | +1.18 [-0.72, +3.11] | +3.07 [+0.61, +6.13] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +0.63 [-1.43, +2.78] | -1.84 [-4.91, +0.61] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | +0.79 [+0.00, +2.03] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +0.47 [-0.65, +1.81] | -0.61 [-1.84, +0.00] |

### IU-Xray

91 cases and 91 questions. Reference counts are absent 78, present 13.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | Occlusion-GRPO | 78.26 [55.56, 96.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| MedGemma-4B | Historical · Hybrid 0.040 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| MedGemma-4B | CausalDDx | 88.00 [72.73, 100.00] | 98.72 [96.15, 100.00] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |
| Qwen3.5-9B | CausalDDx | 91.67 [76.19, 100.00] | 100.00 [100.00, 100.00] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | +9.74 [-4.19, +28.04] | +0.00 [-3.85, +3.85] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | +13.41 [+0.00, +30.77] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +3.67 [+0.00, +10.29] | +1.28 [+0.00, +3.85] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +9.74 [-4.19, +28.04] | +0.00 [-3.85, +3.85] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | -3.67 [-10.29, +0.00] | -1.28 [-3.85, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

### Derm7pt diagnosis with distinct views

176 cases and 176 questions. Reference counts are basal cell carcinoma 7, melanoma 54, nevus 88, other 19, seborrheic keratosis 8.

| Backbone | Policy | Acc | BAcc | Macro-F1 | Mal. Sens. | Invalid |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 69.89 [63.64, 76.14] | 62.69 [56.12, 70.02] | 57.33 [50.06, 65.58] | 53.70 [40.74, 66.67] | 0 |
| MedGemma-4B | Occlusion-GRPO | 69.32 [63.07, 75.57] | 59.11 [53.73, 64.37] | 54.00 [48.24, 59.91] | 61.11 [48.15, 74.07] | 2 |
| MedGemma-4B | CausalDDx-GRPO-only | 72.73 [66.48, 78.98] | 64.53 [55.83, 72.89] | 60.26 [52.16, 69.15] | 64.81 [51.85, 77.78] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 65.34 [59.09, 71.59] | 58.25 [51.59, 65.62] | 53.83 [46.47, 61.82] | 51.85 [38.89, 64.81] | 1 |
| MedGemma-4B | Historical · Hybrid 0.040 | 67.05 [60.23, 73.30] | 60.05 [53.38, 67.44] | 53.91 [45.49, 63.12] | 55.56 [42.59, 68.52] | 2 |
| MedGemma-4B | CausalDDx | 72.16 [65.91, 78.41] | 58.51 [48.57, 68.48] | 58.78 [48.82, 68.45] | 68.52 [55.56, 81.48] | 1 |
| Qwen3.5-9B | Outcome-GRPO | 72.73 [67.05, 78.41] | 62.87 [52.79, 72.62] | 60.93 [50.25, 70.64] | 59.26 [46.30, 72.22] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 72.73 [67.05, 78.41] | 60.88 [51.34, 70.11] | 58.85 [49.17, 68.52] | 62.96 [50.00, 75.93] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 68.75 [62.50, 75.00] | 58.67 [49.71, 67.30] | 55.06 [45.68, 64.79] | 62.96 [50.00, 75.93] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 74.43 [68.75, 80.11] | 64.23 [54.01, 73.98] | 63.88 [52.57, 73.53] | 57.41 [44.44, 70.37] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 73.30 [67.61, 78.98] | 61.51 [51.82, 70.88] | 61.28 [50.09, 71.41] | 57.41 [44.44, 70.37] | 0 |
| Qwen3.5-9B | CausalDDx | 73.30 [67.05, 78.98] | 62.12 [50.89, 72.88] | 63.81 [52.00, 73.84] | 59.26 [46.30, 72.22] | 0 |

| Backbone | Left | Right | Acc | BAcc | Macro-F1 | Mal. Sens. |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | -4.55 [-9.09, +0.00] | -4.44 [-9.33, +0.29] | -3.50 [-8.61, +1.85] | -1.85 [-11.11, +5.56] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | -3.98 [-8.52, +0.57] | -0.86 [-6.43, +5.82] | -0.17 [-6.43, +6.88] | -9.26 [-18.52, +0.00] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -7.39 [-11.93, -2.84] | -6.28 [-12.81, +1.40] | -6.43 [-11.92, -0.56] | -12.96 [-22.22, -5.56] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | -2.84 [-7.39, +1.70] | -2.64 [-7.17, +1.85] | -3.41 [-8.42, +1.28] | +1.85 [-5.56, +9.26] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | -2.27 [-7.39, +2.84] | +0.93 [-5.09, +8.01] | -0.08 [-8.15, +8.67] | -5.56 [-16.67, +5.56] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -5.68 [-10.23, -1.14] | -4.49 [-10.70, +2.81] | -6.34 [-11.94, -0.53] | -9.26 [-18.52, -1.85] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +1.70 [-3.41, +6.82] | +1.79 [-3.39, +6.97] | +0.09 [-6.00, +5.81] | +3.70 [-5.56, +12.96] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | +2.27 [-2.27, +6.82] | -4.19 [-12.77, +4.24] | +1.45 [-6.96, +8.60] | +14.81 [+5.56, +24.07] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +2.84 [-1.14, +7.39] | -0.61 [-10.03, +9.00] | +4.78 [-4.70, +13.44] | +7.41 [+1.85, +14.81] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | -0.57 [-3.98, +2.84] | -6.03 [-13.69, +0.51] | -1.48 [-8.54, +3.82] | +3.70 [+0.00, +9.26] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | +6.82 [+2.27, +11.38] | +0.25 [-8.39, +8.75] | +4.95 [-3.29, +11.95] | +16.67 [+7.41, +27.78] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | +5.11 [+0.57, +9.66] | -1.54 [-10.13, +6.94] | +4.87 [-3.53, +12.20] | +12.96 [+5.56, +22.22] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | +1.70 [-1.14, +4.55] | +1.36 [-0.60, +4.07] | +2.96 [-0.07, +6.34] | -1.85 [-5.56, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | +1.70 [-1.70, +5.11] | +3.35 [-0.94, +9.26] | +5.04 [-0.71, +11.59] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | +5.68 [+1.70, +10.23] | +5.56 [-0.38, +12.69] | +8.82 [+1.36, +16.97] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | +0.57 [-2.27, +3.41] | -1.36 [-7.19, +3.01] | +0.35 [-6.61, +5.26] | -1.85 [-5.56, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | +0.57 [-2.84, +3.98] | +0.62 [-1.68, +3.47] | +2.43 [-1.58, +6.27] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | +4.55 [+0.57, +9.09] | +2.84 [-1.71, +8.80] | +6.22 [+0.31, +13.59] | -5.56 [-12.96, +0.00] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | -1.14 [-3.41, +1.14] | -2.73 [-7.95, +0.23] | -2.61 [-8.96, +1.12] | +0.00 [+0.00, +0.00] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | +0.57 [-2.84, +4.55] | -0.75 [-7.43, +4.58] | +2.89 [-3.20, +8.44] | +0.00 [-5.56, +5.56] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | +0.57 [-3.41, +4.55] | +1.23 [-6.45, +8.78] | +4.97 [-2.37, +12.62] | -3.70 [-9.26, +0.00] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +4.55 [+0.00, +9.09] | +3.45 [-5.25, +12.14] | +8.76 [-0.21, +17.96] | -3.70 [-11.11, +3.70] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | -1.14 [-3.98, +1.70] | -2.12 [-8.66, +2.62] | -0.07 [-5.32, +4.95] | +1.85 [+0.00, +5.56] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +0.00 [-2.84, +2.84] | +0.61 [-6.53, +7.82] | +2.54 [-4.11, +10.51] | +1.85 [+0.00, +5.56] |

| Backbone | Left | Right | All gains | All losses | Melanoma gains | Melanoma losses |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | 4 | 12 | 2 | 3 |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | 5 | 12 | 1 | 6 |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | 4 | 17 | 0 | 7 |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | 6 | 11 | 3 | 2 |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | 9 | 13 | 3 | 6 |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | 4 | 14 | 0 | 5 |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | 12 | 9 | 4 | 2 |
| MedGemma-4B | CausalDDx | Outcome-GRPO | 12 | 8 | 8 | 0 |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | 11 | 6 | 4 | 0 |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | 4 | 5 | 2 | 0 |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | 17 | 5 | 9 | 0 |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | 14 | 5 | 7 | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | 5 | 2 | 0 | 1 |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | 7 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | 14 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | 4 | 3 | 0 | 1 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | 5 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | 12 | 4 | 0 | 3 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | 1 | 3 | 0 | 0 |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | 6 | 5 | 1 | 1 |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | 7 | 6 | 0 | 2 |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | 13 | 5 | 1 | 3 |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | 2 | 4 | 1 | 0 |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | 3 | 3 | 1 | 0 |

### Derm7pt checklist with distinct views

176 cases and 1,232 questions. Reference counts are absent 901, present 331.

| Backbone | Policy | Pos. F1 | Neg. Spec. | Invalid |
| --- | --- | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 53.31 [48.06, 58.11] | 88.79 [86.02, 91.39] | 0 |
| MedGemma-4B | Occlusion-GRPO | 44.73 [38.65, 50.26] | 89.35 [86.59, 91.92] | 26 |
| MedGemma-4B | CausalDDx-GRPO-only | 51.67 [45.89, 57.05] | 89.90 [87.24, 92.35] | 0 |
| MedGemma-4B | Historical · Hybrid 0.020 | 46.54 [40.40, 52.09] | 92.45 [90.15, 94.59] | 0 |
| MedGemma-4B | Historical · Hybrid 0.040 | 50.09 [44.53, 55.17] | 90.90 [88.43, 93.18] | 0 |
| MedGemma-4B | CausalDDx | 44.87 [38.89, 50.18] | 91.45 [88.91, 93.81] | 0 |
| Qwen3.5-9B | Outcome-GRPO | 64.71 [60.26, 68.81] | 88.24 [85.71, 90.54] | 0 |
| Qwen3.5-9B | Occlusion-GRPO | 66.94 [63.03, 70.69] | 82.02 [78.88, 84.95] | 0 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 59.18 [53.86, 64.07] | 92.90 [90.83, 94.73] | 0 |
| Qwen3.5-9B | Historical · Direct 0.045 | 59.97 [54.61, 64.87] | 91.90 [89.78, 93.82] | 0 |
| Qwen3.5-9B | Historical · Hybrid 0.045 | 57.88 [52.01, 63.23] | 93.67 [91.67, 95.42] | 0 |
| Qwen3.5-9B | CausalDDx | 62.60 [57.64, 67.09] | 90.46 [88.23, 92.47] | 0 |

| Backbone | Left | Right | Pos. F1 | Neg. Spec. |
| --- | --- | --- | ---: | ---: |
| MedGemma-4B | Historical · Hybrid 0.020 | Outcome-GRPO | -6.77 [-11.13, -2.66] | +3.66 [+2.02, +5.38] |
| MedGemma-4B | Historical · Hybrid 0.020 | Occlusion-GRPO | +1.81 [-1.71, +5.03] | +3.11 [+1.68, +4.66] |
| MedGemma-4B | Historical · Hybrid 0.020 | CausalDDx-GRPO-only | -5.13 [-9.43, -1.22] | +2.55 [+1.09, +4.05] |
| MedGemma-4B | Historical · Hybrid 0.040 | Outcome-GRPO | -3.22 [-7.33, +0.83] | +2.11 [+0.66, +3.64] |
| MedGemma-4B | Historical · Hybrid 0.040 | Occlusion-GRPO | +5.36 [+1.47, +9.06] | +1.55 [+0.11, +3.15] |
| MedGemma-4B | Historical · Hybrid 0.040 | CausalDDx-GRPO-only | -1.58 [-5.70, +2.44] | +1.00 [-0.55, +2.57] |
| MedGemma-4B | Historical · Hybrid 0.040 | Historical · Hybrid 0.020 | +3.55 [+0.57, +6.86] | -1.55 [-2.80, -0.22] |
| MedGemma-4B | CausalDDx | Outcome-GRPO | -8.44 [-12.53, -4.65] | +2.66 [+1.45, +3.93] |
| MedGemma-4B | CausalDDx | Occlusion-GRPO | +0.14 [-3.91, +4.03] | +2.11 [+0.78, +3.59] |
| MedGemma-4B | CausalDDx | CausalDDx-GRPO-only | -6.80 [-10.96, -2.85] | +1.55 [+0.33, +2.80] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.020 | -1.67 [-4.93, +1.59] | -1.00 [-2.18, +0.11] |
| MedGemma-4B | CausalDDx | Historical · Hybrid 0.040 | -5.22 [-8.34, -2.46] | +0.55 [-0.46, +1.55] |
| Qwen3.5-9B | Historical · Direct 0.045 | Outcome-GRPO | -4.74 [-8.43, -1.42] | +3.66 [+2.21, +5.25] |
| Qwen3.5-9B | Historical · Direct 0.045 | Occlusion-GRPO | -6.97 [-11.37, -2.88] | +9.88 [+7.73, +12.17] |
| Qwen3.5-9B | Historical · Direct 0.045 | CausalDDx-GRPO-only | +0.79 [-1.69, +3.30] | -1.00 [-1.85, -0.22] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Outcome-GRPO | -6.83 [-10.96, -3.03] | +5.44 [+3.83, +7.19] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Occlusion-GRPO | -9.06 [-13.93, -4.55] | +11.65 [+9.30, +14.08] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | CausalDDx-GRPO-only | -1.30 [-4.26, +1.43] | +0.78 [+0.00, +1.64] |
| Qwen3.5-9B | Historical · Hybrid 0.045 | Historical · Direct 0.045 | -2.09 [-4.54, +0.20] | +1.78 [+0.89, +2.72] |
| Qwen3.5-9B | CausalDDx | Outcome-GRPO | -2.10 [-5.14, +0.61] | +2.22 [+1.14, +3.36] |
| Qwen3.5-9B | CausalDDx | Occlusion-GRPO | -4.33 [-8.16, -0.91] | +8.44 [+6.62, +10.40] |
| Qwen3.5-9B | CausalDDx | CausalDDx-GRPO-only | +3.42 [+1.02, +5.92] | -2.44 [-3.54, -1.47] |
| Qwen3.5-9B | CausalDDx | Historical · Direct 0.045 | +2.64 [+0.63, +4.80] | -1.44 [-2.33, -0.66] |
| Qwen3.5-9B | CausalDDx | Historical · Hybrid 0.045 | +4.73 [+1.83, +7.89] | -3.22 [-4.40, -2.16] |

All 576 estimates and intervals passed. The largest discrepancy on individual bootstrap draws was 4.44e-16. The largest discrepancy in summaries was 6.49e-15. We reproduced 360 existing estimate and interval records across signed archives, including the shared controls. The second implementation used confusion counts and a direct order-statistic calculation. Plan c86652c77b62fde134b93561a331926132d2fada0c4d3d24596a5182b882305c. Result f970d3b1141aa58d374f89048f9ee6268267e1a0634cc60971bb6dee03b22c78. Independent check 8d9add502002d1d2ee31847dc632a40897849332b650fa3c3db7cd0cefa10777.

## Compare Qwen3.5-9B diagnosis likelihood under fixed development contexts · 2026-12-25T05:32:53Z

In 181 screened Derm7pt development cases, the primary contrasts compare conditional option NLL averaged over the two fixed donor texts within case. A negative difference favors the endpoint. Label NLL equals conditional option NLL plus the negative log of the listed probability mass. All three are in nats. The last two columns show percentages for levels and percentage points for differences. Forced choice uses the option with the lowest NLL. It does not measure generated first answers.

| Condition | Option NLL [95% CI] | Label NLL | Mass NLL | Label NLL > 2 | Forced choice |
| --- | ---: | ---: | ---: | ---: | ---: |
| Warmup | 1.404 [1.097, 1.734] | 1.406 | 0.002 | 24.31 | 68.51 |
| TASK-027 endpoint | 2.063 [1.587, 2.566] | 2.064 | 0.001 | 25.97 | 69.89 |
| q9_anchor_direct_g045 | 1.981 [1.518, 2.474] | 1.983 | 0.002 | 26.24 | 70.99 |
| q9_anchor_hybrid_g045 | 2.015 [1.567, 2.488] | 2.016 | 0.001 | 25.97 | 67.96 |
| Outcome-GRPO | 1.678 [1.299, 2.081] | 1.680 | 0.002 | 24.31 | 71.27 |
| CausalDDx-GRPO-only (ontology) | 1.477 [1.149, 1.834] | 1.480 | 0.003 | 25.14 | 70.17 |
| Endpoint − CausalDDx-GRPO-only (ontology) | 0.586 [0.380, 0.797] | 0.584 | -0.002 | 0.83 | -0.28 |
| Endpoint − Outcome-GRPO | 0.385 [0.227, 0.546] | 0.383 | -0.001 | 1.66 | -1.38 |
| Endpoint − Warmup | 0.659 [0.451, 0.876] | 0.657 | -0.002 | 1.66 | 1.38 |
| Endpoint − q9_anchor_direct_g045 | 0.082 [-0.002, 0.169] | 0.081 | -0.001 | -0.28 | -1.10 |
| Endpoint − q9_anchor_hybrid_g045 | 0.048 [-0.046, 0.145] | 0.047 | -0.000 | 0.00 | 1.93 |

### Paired conditional option NLL differences

Each contrast subtracts the indicated reference from the endpoint. Process means CausalDDx-GRPO-only (ontology). Outcome means Outcome-GRPO. The last Derm7pt context subtracts the direct contrast from the donor mean contrast. Distinct requires two different image paths. Positive slices contain only reference positives.

| Development group | Context | n | vs process | vs outcome | vs warmup |
| --- | --- | ---: | ---: | ---: | ---: |
| Derm7pt | Donor mean | 181 | 0.586 [0.380, 0.797] | 0.385 [0.227, 0.546] | 0.659 [0.451, 0.876] |
| Derm7pt | Outcome text | 181 | 0.572 [0.373, 0.780] | 0.367 [0.212, 0.526] | 0.657 [0.452, 0.874] |
| Derm7pt | Process text | 181 | 0.599 [0.385, 0.823] | 0.402 [0.238, 0.571] | 0.661 [0.451, 0.881] |
| Derm7pt | Direct | 181 | 0.279 [0.074, 0.482] | 0.308 [0.146, 0.473] | 0.508 [0.296, 0.737] |
| Derm7pt | Donor mean − direct | 181 | 0.306 [0.182, 0.437] | 0.076 [-0.013, 0.169] | 0.151 [0.023, 0.281] |
| Derm7pt_distinct | Donor mean | 176 | 0.609 [0.404, 0.825] | 0.401 [0.246, 0.560] | 0.679 [0.476, 0.889] |
| Derm7pt_malignant | Donor mean | 63 | 1.472 [1.010, 1.959] | 0.586 [0.274, 0.910] | 1.187 [0.761, 1.631] |
| Derm7pt_melanoma | Donor mean | 56 | 1.563 [1.065, 2.085] | 0.561 [0.243, 0.878] | 1.247 [0.788, 1.715] |
| SkinCon | Direct | 301 | 0.257 [0.101, 0.434] | 0.284 [0.138, 0.450] | 0.349 [0.175, 0.545] |
| SkinCon_positive | Direct | 138 | -0.130 [-0.256, -0.008] | -0.019 [-0.101, 0.068] | 0.016 [-0.088, 0.132] |
| IU-Xray | Direct | 91 | 0.002 [-0.094, 0.102] | -0.002 [-0.087, 0.085] | 0.008 [-0.100, 0.129] |
| IU-Xray_positive | Direct | 13 | 0.011 [-0.660, 0.711] | -0.011 [-0.609, 0.593] | 0.057 [-0.693, 0.901] |

### Numerical consistency

The first two rows compare archived direct scores with grouped separate roots on the same three archived adapters, split according to the historical batching layout. The last row compares grouped separate roots with the shared first-token calculation across all six adapters and contexts. Counts include repeated cases across adapters and donor texts. The largest absolute change is per option in nats. Net correct is the change in count. Threshold crossings use reference label NLL above 2. Ties and sums above 1 + 1e-6 refer to the second calculation.

| Comparison | Cases | Options | Max change | Choice changes | Net correct | Crossings | Ties | Excess |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Archive split → grouped | 414 | 1638 | 0.62499 | 1 | 1 | 0 | 0 | 0 |
| Archive together → grouped | 1305 | 3429 | 0.56923 | 0 | 0 | 4 | 0 | 0 |
| Grouped → shared root | 5610 | 20994 | 3.2414e-06 | 0 | 0 | 0 | 3 | 0 |

Independent checks covered 1,320 estimates including both limits and 24 numerical comparisons. The maximum absolute discrepancy in estimates and limits was 5.755e-13. The 10,000 paired draws stratify by target. Intervals are pointwise and conditional on these adapters. Re-encoded fixed text can change context and is separate from the sampled training spans. The findings do not select a checkpoint, change archived results or isolate one training factor. Seal 90890937cc4ba25bf6f675439d5dbbef7cc2f6bace856ffd2a1d40f396e537ea. Estimates e11c2a3eaab54a5b3e21bc18758f67392837487c3d5a969de08ec87c4c8041b8. Audit 47085b41eda8ea2f33518930c216423c849d87422107860ebf19c3d7efd18f9c.

## Audit seven GPU timelines through clinical inference · 2026-12-25T05:33:34Z

Across seven GPUs from 2026-12-24T22:52:01.000Z through the end of clinical inference at 2026-12-25T05:31:25.879Z, the wall-time weighted utilization was 69.21%. The two completed training windows averaged 71.01%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 5.7063 | 71.006 | 100.000 | 21.877 | 28.3628 |
| Clinical | 0.8742 | 61.028 | 100.000 | 28.158 | 3.7345 |
| Keepalive | 0.0360 | 59.044 | 100.000 | 13.403 | 0.1487 |
| Other | 0.0405 | 1.053 | 100.000 | 98.283 | 0.0030 |
| All | 6.6569 | 69.206 | 100.000 | 23.121 | 32.2490 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 d8cd93fd189ea3d0c195799287858323e04f5140f77e3192ebdb0576e46292ca. Raw one-second input 301143cbf866159bedf21d285fefd5ae72633fc0664e1aa2bc6d2f22542418d5. Raw ten-second input f70b56aa6c5e3b41c27e4dc0a5dd38bfc8f33a903c5e43b716b8a1a8734ed21f. Keepalive log 82b502289a24fc137abfada8a1150a6bac0ecb281b4b7efceeb5e01ea3e8be96.

## Pair clinical outcomes for q9_ddx_anchor_p250_g045 · 2026-12-25T05:33:41Z

These estimates compare the same prompts on the same clinical cases. The effect is left minus right in percentage points. Each 95% percentile interval uses 10,000 paired bootstrap draws at seed 2027. Clusters and stratification follow the [registered clinical protocol](TASK-013_clinical_protocol.md). The structured first response is primary. The two other protocols are sensitivity checks. No selection is made between protocols. Contrasts and complete rank commitments have SHA-256 f9e07b98b6fd257e23c1111ec13615a64e1197371a079675e2f19b8d64567661.

### Qwen CausalDDx first diagnosis (0.250, 0.045) minus Qwen Outcome-GRPO

Internal IDs `q9_ddx_anchor_p250_g045` and `q9_outcome_acl_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 57.20 | -1.50 [-7.39, +4.36] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 55.76 | +2.19 [-3.93, +7.87] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 60.40 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 61.98 | -2.01 [-4.08, -0.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 89.21 | +1.79 [+0.98, +2.62] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 62.85 | -0.51 [-1.05, +0.05] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 94.42 | -0.39 [-0.51, -0.28] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 65.59 | -0.46 [-0.97, +0.07] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.58 | -0.32 [-0.45, -0.19] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.28 | +2.73 [-0.39, +6.14] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 97.44 | -0.67 [-0.89, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.69, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 61.74 | +2.44 [+0.00, +4.88] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.85 | +0.32 [-2.59, +3.19] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.04, +0.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 59.04 | +1.79 [-3.64, +7.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-11.63, +6.98] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.67 | -0.17 [-1.10, +0.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.67 | -0.17 [-1.11, +0.77] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 70.20 | -1.27 [-2.78, +0.20] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 45.57 | 21.27 | +24.30 [+20.25, +28.35] |
| Derm7pt | BAcc | 395 | 395 | 20.74 | 9.56 | +11.18 [+9.00, +13.57] |
| Derm7pt | Macro F1 | 395 | 395 | 26.32 | 14.98 | +11.34 [+8.29, +14.67] |
| Derm7pt | Sensitivity | 395 | 395 | 24.75 | 9.90 | +14.85 [+7.92, +21.78] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 62.08 | 61.95 | +0.13 [-1.86, +2.09] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.21 | 88.00 | +1.21 [+0.34, +2.05] |
| SkinCon | Positive F1 | 31008 | 644 | 60.72 | 62.00 | -1.28 [-1.81, -0.76] |
| SkinCon | Specificity | 31008 | 644 | 93.36 | 94.04 | -0.68 [-0.79, -0.57] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.86 | 64.91 | -1.06 [-1.57, -0.55] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.65 | 93.25 | -0.60 [-0.73, -0.48] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.40 | 28.04 | +0.36 [-2.14, +3.15] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.93 | 96.90 | -0.97 [-1.23, -0.72] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.23 | +1.43 [-2.07, +5.34] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 5.28 | -1.25 [-2.08, -0.56] |
| DDI | Acc | 656 | 656 | 59.45 | 58.54 | +0.91 [-1.22, +3.05] |
| DDI | BAcc | 656 | 656 | 62.17 | 62.49 | -0.33 [-2.77, +2.03] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 70.76 | -2.92 [-7.19, +1.14] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 54.59 | +1.93 [-1.93, +6.28] |
| DDI-V-VI | BAcc | 207 | 207 | 54.97 | 54.44 | +0.53 [-5.33, +6.37] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-12.96, +8.89] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 75.63 | +0.77 [-0.10, +1.63] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 75.63 | +0.77 [-0.10, +1.62] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.80 | 67.20 | +0.60 [-0.83, +1.96] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 74.94 | +0.51 [-1.77, +2.78] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 57.20 | -1.50 [-7.39, +4.36] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 55.59 | +2.35 [-3.74, +8.02] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 60.40 | +1.98 [-2.97, +6.93] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 61.98 | -2.01 [-4.08, -0.11] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 89.21 | +1.79 [+0.98, +2.62] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 62.85 | -0.51 [-1.05, +0.05] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 94.42 | -0.39 [-0.51, -0.28] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 65.59 | -0.46 [-0.97, +0.07] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.58 | -0.32 [-0.45, -0.19] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.28 | +2.73 [-0.39, +6.14] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 97.44 | -0.67 [-0.89, -0.46] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.33 | +0.28 [-0.69, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 61.74 | +2.44 [+0.00, +4.88] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.85 | +0.32 [-2.59, +3.19] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 71.35 | -4.09 [-9.04, +0.62] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 59.42 | +3.86 [-0.48, +8.70] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 59.04 | +1.79 [-3.64, +7.21] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 58.33 | -2.08 [-11.63, +6.98] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.67 | -0.17 [-1.10, +0.77] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.67 | -0.17 [-1.11, +0.77] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 70.20 | -1.27 [-2.78, +0.20] |

### Qwen CausalDDx first diagnosis (0.250, 0.045) minus Qwen CausalDDx-GRPO-only (ontology)

Internal IDs `q9_ddx_anchor_p250_g045` and `q9_sonly_ont_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-3.29, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 61.58 | -5.88 [-11.92, +0.13] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 58.61 | -0.67 [-6.68, +5.24] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 67.33 | -4.95 [-9.90, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 58.00 | +1.96 [+0.15, +3.86] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 93.90 | -2.90 [-3.69, -2.18] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 64.52 | -2.19 [-2.91, -1.46] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 95.30 | -1.27 [-1.41, -1.13] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 67.13 | -2.00 [-2.68, -1.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 94.50 | -1.24 [-1.39, -1.09] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.57 | +2.44 [-1.70, +6.84] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 98.17 | -1.40 [-1.71, -1.10] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.19 | +0.42 [-0.42, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 58.99 | +5.18 [+2.90, +7.62] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.13 | +1.04 [-1.45, +3.36] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-11.66, -3.95] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.97, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 61.01 | -0.18 [-5.40, +4.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-19.57, -2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 78.87 | -1.37 [-2.20, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 78.87 | -1.37 [-2.18, -0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 74.53 | -5.60 [-6.93, -4.36] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 45.57 | 29.11 | +16.46 [+12.66, +20.25] |
| Derm7pt | BAcc | 395 | 395 | 20.74 | 15.02 | +5.72 [+3.50, +7.96] |
| Derm7pt | Macro F1 | 395 | 395 | 26.32 | 22.31 | +4.01 [+0.98, +7.00] |
| Derm7pt | Sensitivity | 395 | 395 | 24.75 | 26.73 | -1.98 [-7.92, +3.96] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 62.08 | 57.67 | +4.41 [+2.21, +6.74] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.21 | 92.98 | -3.78 [-4.75, -2.88] |
| SkinCon | Positive F1 | 31008 | 644 | 60.72 | 64.15 | -3.44 [-4.15, -2.72] |
| SkinCon | Specificity | 31008 | 644 | 93.36 | 94.99 | -1.63 [-1.80, -1.48] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.86 | 66.81 | -2.95 [-3.65, -2.25] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.65 | 94.23 | -1.58 [-1.76, -1.41] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.40 | 30.27 | -1.87 [-5.25, +1.73] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.93 | 97.76 | -1.83 [-2.19, -1.48] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 86.02 | +2.64 [-1.48, +7.39] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.64 | -0.18 [-0.56, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 3.47 | +0.56 [+0.00, +1.25] |
| DDI | Acc | 656 | 656 | 59.45 | 52.90 | +6.55 [+4.27, +8.99] |
| DDI | BAcc | 656 | 656 | 62.17 | 58.30 | +3.87 [+1.46, +6.23] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 69.59 | -1.75 [-5.56, +1.90] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 46.86 | +9.66 [+4.83, +14.49] |
| DDI-V-VI | BAcc | 207 | 207 | 54.97 | 49.41 | +5.56 [-0.81, +11.75] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 54.17 | -2.08 [-13.46, +8.77] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 74.07 | +2.33 [+1.43, +3.23] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 74.07 | +2.33 [+1.44, +3.22] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.80 | 68.13 | -0.33 [-1.72, +1.03] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 75.95 | -0.51 [-3.29, +2.28] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 61.58 | -5.88 [-11.92, +0.13] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 58.61 | -0.67 [-6.68, +5.24] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 67.33 | -4.95 [-9.90, +0.00] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 58.00 | +1.96 [+0.15, +3.86] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 93.90 | -2.90 [-3.69, -2.18] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 64.52 | -2.19 [-2.91, -1.46] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 95.30 | -1.27 [-1.41, -1.13] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 67.13 | -2.00 [-2.68, -1.30] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 94.50 | -1.24 [-1.39, -1.09] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.57 | +2.44 [-1.70, +6.84] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 98.17 | -1.40 [-1.71, -1.10] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 86.02 | +2.40 [+0.00, +6.43] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 43.19 | +0.42 [-0.42, +1.25] |
| DDI | Acc | 656 | 656 | 64.18 | 58.99 | +5.18 [+2.90, +7.62] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.13 | +1.04 [-1.45, +3.36] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 74.85 | -7.60 [-11.66, -3.95] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 57.97 | +5.31 [+0.97, +9.66] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 61.01 | -0.18 [-5.40, +4.50] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 66.67 | -10.42 [-19.57, -2.33] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 78.87 | -1.37 [-2.20, -0.57] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 78.87 | -1.37 [-2.18, -0.57] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 74.53 | -5.60 [-6.93, -4.36] |

### Qwen CausalDDx first diagnosis (0.250, 0.045) minus Qwen CausalDDx-v1

Internal IDs `q9_ddx_anchor_p250_g045` and `q9_cfbind_g045_v2`. Left revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7. Right revision c202236235762e1c871ad0ccb60c8ee5ba337b9a+b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95.

#### structured

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 72.15 | +3.29 [+0.00, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 63.00 | -7.29 [-14.07, -0.49] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 57.67 | +0.27 [-7.04, +7.12] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 63.37 | -0.99 [-7.92, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 59.85 | +0.12 [-1.22, +1.53] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 92.35 | -1.36 [-2.03, -0.73] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 62.08 | +0.26 [-0.20, +0.74] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 94.11 | -0.08 [-0.18, +0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 64.98 | +0.15 [-0.33, +0.64] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.35 | -0.09 [-0.20, +0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.97 | +2.05 [+0.30, +4.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 96.83 | -0.06 [-0.21, +0.08] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 44.31 | -0.69 [-1.81, +0.42] |
| DDI | Acc | 656 | 656 | 64.18 | 62.65 | +1.52 [-0.46, +3.66] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.90 | +0.27 [-2.31, +2.79] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-7.02, +2.21] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.45, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 58.84 | +1.99 [-2.88, +7.04] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-6.98, +11.54] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.90 | -0.40 [-1.13, +0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.90 | -0.40 [-1.15, +0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 70.53 | -1.60 [-2.81, -0.41] |

#### raw

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 45.57 | 48.35 | -2.78 [-6.58, +1.27] |
| Derm7pt | BAcc | 395 | 395 | 20.74 | 32.34 | -11.60 [-15.84, -7.47] |
| Derm7pt | Macro F1 | 395 | 395 | 26.32 | 32.26 | -5.94 [-11.04, -1.09] |
| Derm7pt | Sensitivity | 395 | 395 | 24.75 | 30.69 | -5.94 [-12.87, +0.99] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 62.08 | 61.38 | +0.70 [-0.55, +1.98] |
| Derm7pt_findings | Specificity | 2765 | 395 | 89.21 | 89.45 | -0.24 [-0.84, +0.34] |
| SkinCon | Positive F1 | 31008 | 644 | 60.72 | 60.22 | +0.49 [+0.05, +0.92] |
| SkinCon | Specificity | 31008 | 644 | 93.36 | 93.15 | +0.21 [+0.10, +0.31] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 63.86 | 63.29 | +0.57 [+0.12, +1.01] |
| SkinCon_seen | Specificity | 24548 | 644 | 92.65 | 92.45 | +0.19 [+0.06, +0.32] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 28.40 | 29.83 | -1.43 [-3.58, +0.52] |
| SkinCon_unseen | Specificity | 6460 | 644 | 95.93 | 95.67 | +0.25 [+0.08, +0.44] |
| IU-Xray | Positive F1 | 607 | 338 | 88.66 | 87.76 | +0.90 [+0.00, +3.15] |
| IU-Xray | Specificity | 607 | 338 | 99.46 | 99.28 | +0.18 [+0.00, +0.55] |
| MedThinkVQA | Acc | 720 | 720 | 4.03 | 7.36 | -3.33 [-4.72, -2.08] |
| DDI | Acc | 656 | 656 | 59.45 | 50.91 | +8.54 [+5.95, +11.28] |
| DDI | BAcc | 656 | 656 | 62.17 | 56.39 | +5.77 [+3.37, +8.27] |
| DDI | Sensitivity | 656 | 656 | 67.84 | 67.84 | +0.00 [-3.64, +3.67] |
| DDI-V-VI | Acc | 207 | 207 | 56.52 | 39.13 | +17.39 [+12.08, +22.71] |
| DDI-V-VI | BAcc | 207 | 207 | 54.97 | 41.47 | +13.50 [+8.99, +18.46] |
| DDI-V-VI | Sensitivity | 207 | 207 | 52.08 | 45.83 | +6.25 [+0.00, +13.95] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 76.40 | 68.43 | +7.97 [+6.80, +9.10] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 76.40 | 68.43 | +7.97 [+6.80, +9.12] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 67.80 | 60.40 | +7.40 [+5.75, +9.06] |

#### structured-closed-retry

| Endpoint | Metric | N | Clusters | Left % | Right % | Change in pp and 95% CI |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | Acc | 395 | 395 | 75.44 | 72.15 | +3.29 [+0.00, +6.84] |
| Derm7pt | BAcc | 395 | 395 | 55.70 | 63.00 | -7.29 [-14.07, -0.49] |
| Derm7pt | Macro F1 | 395 | 395 | 57.94 | 57.67 | +0.27 [-7.04, +7.12] |
| Derm7pt | Sensitivity | 395 | 395 | 62.38 | 63.37 | -0.99 [-7.92, +4.95] |
| Derm7pt_findings | Positive F1 | 2765 | 395 | 59.97 | 59.85 | +0.12 [-1.22, +1.53] |
| Derm7pt_findings | Specificity | 2765 | 395 | 91.00 | 92.35 | -1.36 [-2.03, -0.73] |
| SkinCon | Positive F1 | 31008 | 644 | 62.33 | 62.08 | +0.26 [-0.20, +0.74] |
| SkinCon | Specificity | 31008 | 644 | 94.02 | 94.11 | -0.08 [-0.18, +0.01] |
| SkinCon_seen | Positive F1 | 24548 | 644 | 65.13 | 64.98 | +0.15 [-0.33, +0.64] |
| SkinCon_seen | Specificity | 24548 | 644 | 93.26 | 93.35 | -0.09 [-0.20, +0.02] |
| SkinCon_unseen | Positive F1 | 6460 | 644 | 31.01 | 28.97 | +2.05 [+0.30, +4.04] |
| SkinCon_unseen | Specificity | 6460 | 644 | 96.77 | 96.83 | -0.06 [-0.21, +0.08] |
| IU-Xray | Positive F1 | 607 | 338 | 88.42 | 88.42 | +0.00 [+0.00, +0.00] |
| IU-Xray | Specificity | 607 | 338 | 99.64 | 99.64 | +0.00 [+0.00, +0.00] |
| MedThinkVQA | Acc | 720 | 720 | 43.61 | 44.31 | -0.69 [-1.81, +0.42] |
| DDI | Acc | 656 | 656 | 64.18 | 62.65 | +1.52 [-0.46, +3.66] |
| DDI | BAcc | 656 | 656 | 65.17 | 64.90 | +0.27 [-2.31, +2.79] |
| DDI | Sensitivity | 656 | 656 | 67.25 | 69.59 | -2.34 [-7.02, +2.21] |
| DDI-V-VI | Acc | 207 | 207 | 63.29 | 61.35 | +1.93 [-1.45, +5.31] |
| DDI-V-VI | BAcc | 207 | 207 | 60.83 | 58.84 | +1.99 [-2.88, +7.04] |
| DDI-V-VI | Sensitivity | 207 | 207 | 56.25 | 54.17 | +2.08 [-6.98, +11.54] |
| Fitzpatrick17k | Acc | 3000 | 3000 | 77.50 | 77.90 | -0.40 [-1.13, +0.37] |
| Fitzpatrick17k | BAcc | 3000 | 3000 | 77.50 | 77.90 | -0.40 [-1.15, +0.36] |
| Fitzpatrick17k | Sensitivity | 3000 | 3000 | 68.93 | 70.53 | -1.60 [-2.81, -0.41] |

## Lock the reciprocal visual comparisons, text interventions and claim counts · 2026-12-25T05:34:29Z

Compare each of the two first-mention policies with Outcome-GRPO and CausalDDx-GRPO-only (ontology). Every contrast uses 395 original structured diagnosis responses for each policy. Keep an invalid first diagnosis as invalid. Historical CausalDDx-GRPO-only and Outcome-GRPO measurements retain their original file hashes. We retain the same 395 cases for both backbones. There is no model selection.

| Left | Right |
| --- | --- |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 |

For each pair A and B measure four cells. Each source chooses its own cited and control interventions according to the existing evaluation rules. Both decoders answer on those exact inputs. Compare the two self cells with the independent own-policy pass. Use A minus B, average the two within-source decoder contrasts, and average the two within-decoder source contrasts. These averages must sum to the self-cell difference. The interaction is the decoder contrast on A inputs minus the decoder contrast on B inputs. Reusing the diagonal for each policy gives six self cells and eight transfers. The 14 cells have 5,530 total slots in 112 shards. Require matching input digests across the decoders. Reuse 32 control self-cell shards from the sealed prior study. The two new self cells and eight transfers supply 80 new shards.

The primary visual population contains jointly eligible cases originally diagnosed correctly by both policies. Also report all jointly eligible cases and the concordant subset. The two outcomes are cited minus placebo change in gold-label probability and cited minus placebo answer flip rate. Text inversion uses the existing matched wording baseline with intact vision. Show the answer flip rate including original errors and also conditioning on a correct initial diagnosis. Conditioning can change the population.

Reconstruct seven-criterion opportunities and claim precision from the same traces. Count omitted and contradictory mentions separately. Shared-position denominators require an unambiguous claim by both policies. Estimate uncertainty by resampling lesions within diagnosis strata 10,000 times at seed 2027. Intervals are marginal and do not cover training randomness. Use all contradicted present observations with binary training labels as the paid-error denominator on SkinCon. Check both raw scores and first occurrences separately. No target is used for calibration here. For diversity, count mapped concept sets without order, repetition or signs. Retain the empty set. Ordered templates keep repetitions and mapping failures. Calculate Shannon entropy of those orders in bits. Count all volunteered, signed tags by polarity and separately show matched mentions. Compare against the direct reference using the same 395 first responses per policy.

Release 2ace519e3baafec10ae1b9ead65ab99f0780e970. ACL tests 2,199. Protocol ccd8b509feafbf23b2e75d312b9987f7e3964677ffac6d4e043e63aefffeb707. Inference 5b96f62d52ca5513f0d637676d473c7f2903168b2d9c40e7baea4a33b8af47a2. Readout 81b0ca5ea2c2c39ac25b6f3c30007fe2c5681a4d7ca691905aea115d09014cd2. Independent matrix calculation 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

## Bind six policies to the first structured diagnosis responses · 2026-12-25T05:35:24Z

The new policy, CausalDDx-GRPO-only (ontology) and Outcome-GRPO share identical questions within each family. The frozen extraction covers 2,370 case traces. Each reference mapping agrees with the historical assignment.

| Run | Adapter SHA-256 | Responses SHA-256 | Inputs SHA-256 |
| --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | eaab8a983fa21ac4eb7aafbf8ab7b4914788cc24f91bb1ce9a55f111ba975a05 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 50cedd319f1f58f3ce9386e9f275b083346d0e12a6334ca4b72feaeb73451d25 | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | 276bdda40c2d3b6649dd8dde433504f5f73213eb4974a4efd2c8130a0587dc3a | efab748d5fb7eaf907afb35667adfd1cf7fa5145ef42991214e611d13e9d6611 |
| q9_ddx_anchor_p250_g045 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 0b8df9e1836637c26f15326ec9287aaa57a0a83fe610e87ffa8fbb51ce5260d6 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | bd93e07dc2adc2a5530324f03d6b748707a4152ae7de52713752a8410556a017 | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |
| q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 3b9cb6001c352cc402c3e2532decc00f86d4ea143d82de7738ab4187e182613a | cbfcf83e00dd4c4c2ff8288b651b761f694507a4a8f73b6958b485356852a21d |

| Artifact | SHA-256 |
| --- | --- |
| assignments.json | 65527a521349aa2fe86f65894c95ac7dd90985f9f6da66a58bbdfcf35607813f |
| design.json | a70006cd0cd6a1e73ef455fd88b781e4b951819da8a830b59858c69e64cbc451 |

## Replay the saved first-mention training queues · 2026-12-25T05:35:37Z

The queues after MedGemma updates 3, 150, 151, 200 and 400 and Qwen updates 3, 200, 201 and 400 provided the following updates. All 96 prompt occurrences in the three common snapshots matched the signed historical digest. The replay checked the sampled diagnosis against a decode-only tokenizer and independently located its token boundaries by exact prefix equality. It verified the prefix digest, length, assigned citation and signed claim records on the selected responses. Findings and diagnosis fallbacks use jointly encoded direct answers. Each Derm1M claim retained unit information weight and no Derm1M response supplied a counterfactual pair.

| Policy | Responses | Eligible | First diagnosis | Fallback | Binary direct | Derm1M claims |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 1280 | 451 | 93 | 0 | 358 | 1225 |
| q9_ddx_anchor_p250_g045 | 1024 | 357 | 86 | 0 | 271 | 872 |

The diagnostic counts repeated training draws and does not select a policy. Queue verifier SHA-256 b866e4816fd316b57f66c9b7b6f4913fcf678419fd7bf4c2dc0d8cf3457f757f.

## Verify training utilization for 2 matched runs · 2026-12-25T05:35:57Z

We isolated 2 training windows on seven devices. Logged wall-clock throughput ranged from 15.20 to 15.45 sampled responses per second across these runs. Clinical and signature inference, compilation before the first update, and preemptible checks outside training are excluded from these windows.

The windows run from the first completed update to the indicated checkpoint. Times are from the UTC training log with one-second resolution. They include checkpoint overhead between updates. Mean step time and the wait fraction use the finer monotonic step timers. The post-update interval includes CPU handling and distributed synchronization and cannot isolate queue latency by itself. Generation and policy computations overlap. The number of sampled responses per second divides the number of updates in each window times 256 by wall-clock seconds.

| Run | Updates | Mean step s | Mean post-update ms | P95 ms | Max ms | Post-update share | Responses/s | Min rollout free GiB | Peak policy GiB |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 599 | 16.798 | 2609.80 | 10726.33 | 12489.16 | 15.5359% | 15.198 | 8.61 | 33.16 |
| q9_ddx_anchor_p250_g045 | 599 | 16.545 | 3800.32 | 11425.56 | 12767.63 | 22.9698% | 15.452 | 3.37 | 42.60 |

| Run | First completion | End | Wall s | Least observed s per card | Gaps over 30 s across cards | Mean GPU % |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 2026-12-24T22:57:43.000Z | 2026-12-25T01:45:53.000Z | 10090.0 | 10089.23 | 0 | 69.58 |
| q9_ddx_anchor_p250_g045 | 2026-12-25T02:19:36.000Z | 2026-12-25T05:05:00.000Z | 9924.0 | 9923.44 | 0 | 75.69 |

Utilization and memory means are time weighted. A second 10-second sampler fills only intervals above three seconds in the one-second series. Intervals still longer than thirty seconds are excluded. The independent 10-second mean is also shown. GPU 2 serves two logical queues sequentially with a single resident engine. These observations describe this seven-device execution. They cannot establish identical throughput or numerical trajectories on eight devices.

| Run | GPU | Assignment | GPU % | 10 s series % | Memory % | Peak memory % | Largest gap s | Extra samples |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 0 | Rollout 0 | 33.43 | 33.728 | 80.784 | 80.7957 | 1.283 | 0 |
| mg4_ddx_anchor_p125_g025 | 1 | Rollout 1 | 34.917 | 34.102 | 80.772 | 80.7957 | 1.206 | 0 |
| mg4_ddx_anchor_p125_g025 | 2 | Rollout 2 and 3 | 69.862 | 69.873 | 80.657 | 80.6573 | 1.205 | 0 |
| mg4_ddx_anchor_p125_g025 | 3 | Policy 0 | 89.94 | 90.0 | 71.216 | 72.6984 | 1.195 | 0 |
| mg4_ddx_anchor_p125_g025 | 4 | Policy 1 | 90.466 | 90.563 | 70.811 | 71.9048 | 1.194 | 0 |
| mg4_ddx_anchor_p125_g025 | 5 | Policy 2 | 83.195 | 83.131 | 70.876 | 71.9862 | 1.247 | 0 |
| mg4_ddx_anchor_p125_g025 | 6 | Policy 3 | 85.245 | 84.619 | 71.664 | 73.0444 | 1.27 | 0 |
| q9_ddx_anchor_p250_g045 | 0 | Rollout 0 | 43.871 | 43.4 | 91.704 | 91.7074 | 1.372 | 0 |
| q9_ddx_anchor_p250_g045 | 1 | Rollout 1 | 44.628 | 43.723 | 91.658 | 91.6585 | 1.301 | 0 |
| q9_ddx_anchor_p250_g045 | 2 | Rollout 2 and 3 | 90.356 | 90.71 | 91.65 | 91.6545 | 1.301 | 0 |
| q9_ddx_anchor_p250_g045 | 3 | Policy 0 | 92.209 | 92.117 | 92.574 | 93.2641 | 1.27 | 0 |
| q9_ddx_anchor_p250_g045 | 4 | Policy 1 | 92.516 | 92.824 | 91.971 | 92.4705 | 1.271 | 0 |
| q9_ddx_anchor_p250_g045 | 5 | Policy 2 | 80.426 | 80.38 | 91.785 | 92.5926 | 1.288 | 0 |
| q9_ddx_anchor_p250_g045 | 6 | Policy 3 | 85.792 | 85.14 | 91.769 | 91.8193 | 1.288 | 0 |

Summary 2a2857c808449ff73d5ff022c0f6a918c1ad8fb3ac7945bf8af72652536cff81. Source-window digests for the one-second and ten-second logs are 0fda10839bbca59a71663205bd44c5682b30089df4d307124b5afd929ddab79a and 25e0ca25afa4d797eb5457d3414480985b2031852bf88f0bd211fce9d3a4e9cd. A second guarded computation independently reread both streams and matched the summary byte for byte.

## Account for Qwen3.5-9B development log loss by paired choice · 2026-12-25T05:36:50Z

This exploratory comparison uses only 181 screened Derm7pt development cases. It counts 362 paired decisions because each case has two fixed donor texts. All scores condition on the five listed options. The first choice is the first maximum in fixed option order. The two percentage columns measure correct first choices and ties at the maximum.

| Adapter | Option NLL | Target gap | Top NLL | Brier | Accuracy % | Ties % |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-027 endpoint | 2.0627 | 2.0079 | 0.0548 | 0.5436 | 69.8895 | 0.0000 |
| CausalDDx-GRPO-only (ontology) | 1.4772 | 1.3926 | 0.0846 | 0.5153 | 70.1657 | 0.2762 |
| Outcome-GRPO | 1.6780 | 1.5810 | 0.0970 | 0.5187 | 71.2707 | 0.0000 |

### Paired contributions

Each row gives the endpoint minus control contribution to the overall difference. It uses all 362 decisions as the denominator. Contributions sum to the total before rounding. A positive target gap change means that the correct option fell further behind the top option on balance. A lower top NLL means more probability on the model’s first choice, even when it is wrong. Brier sums squared errors across classes and ranges from 0 to 2. Lower option NLL and lower Brier are better.

| Control | Decision | Count | Option NLL [95% CI] | Target gap | Top NLL | Brier | Acc pp |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | Both correct | 243 | -0.0108 [-0.0214, -0.0007] | +0.0000 | -0.0108 | -0.0041 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Same wrong choice | 88 | +0.5066 [+0.3231, +0.6977] | +0.5132 | -0.0066 | +0.0126 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Different wrong choices | 10 | +0.0389 [+0.0046, +0.0819] | +0.0409 | -0.0021 | +0.0044 | +0.0000 |
| CausalDDx-GRPO-only (ontology) | Only endpoint correct | 10 | -0.0464 [-0.0897, -0.0118] | -0.0404 | -0.0060 | -0.0314 | +2.7624 |
| CausalDDx-GRPO-only (ontology) | Only control correct | 11 | +0.0972 [+0.0274, +0.1790] | +0.1015 | -0.0043 | +0.0467 | -3.0387 |
| CausalDDx-GRPO-only (ontology) | Total | 362 | +0.5855 [+0.3804, +0.7974] | +0.6152 | -0.0297 | +0.0283 | -0.2762 |
| Outcome-GRPO | Both correct | 247 | -0.0126 [-0.0238, -0.0025] | +0.0000 | -0.0126 | -0.0069 | +0.0000 |
| Outcome-GRPO | Same wrong choice | 96 | +0.3757 [+0.2356, +0.5182] | +0.3894 | -0.0137 | +0.0191 | +0.0000 |
| Outcome-GRPO | Different wrong choices | 2 | -0.0015 [-0.0045, +0.0000] | -0.0008 | -0.0007 | +0.0002 | +0.0000 |
| Outcome-GRPO | Only endpoint correct | 6 | -0.0351 [-0.0854, +0.0000] | -0.0307 | -0.0044 | -0.0203 | +1.6575 |
| Outcome-GRPO | Only control correct | 11 | +0.0581 [+0.0106, +0.1258] | +0.0691 | -0.0109 | +0.0326 | -3.0387 |
| Outcome-GRPO | Total | 362 | +0.3847 [+0.2273, +0.5462] | +0.4269 | -0.0422 | +0.0249 | -1.3812 |

### Differences by context

| Control | Context | Option NLL [95% CI] | Target gap [95% CI] | Top NLL [95% CI] | Brier [95% CI] |
| --- | --- | ---: | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | Donor mean | +0.5855 [+0.3804, +0.7974] | +0.6152 [+0.4049, +0.8348] | -0.0297 [-0.0517, -0.0089] | +0.0283 [-0.0229, +0.0821] |
| Outcome-GRPO | Donor mean | +0.3847 [+0.2273, +0.5462] | +0.4269 [+0.2636, +0.5938] | -0.0422 [-0.0645, -0.0214] | +0.0249 [-0.0191, +0.0688] |
| CausalDDx-GRPO-only (ontology) | Outcome text | +0.5716 [+0.3727, +0.7797] | +0.6032 [+0.3989, +0.8188] | -0.0316 [-0.0543, -0.0098] | +0.0348 [-0.0204, +0.0935] |
| Outcome-GRPO | Outcome text | +0.3669 [+0.2123, +0.5263] | +0.4076 [+0.2460, +0.5719] | -0.0406 [-0.0640, -0.0189] | +0.0268 [-0.0169, +0.0711] |
| CausalDDx-GRPO-only (ontology) | Process text | +0.5994 [+0.3845, +0.8229] | +0.6273 [+0.4073, +0.8562] | -0.0279 [-0.0512, -0.0056] | +0.0218 [-0.0280, +0.0738] |
| Outcome-GRPO | Process text | +0.4025 [+0.2378, +0.5707] | +0.4462 [+0.2739, +0.6216] | -0.0438 [-0.0669, -0.0223] | +0.0230 [-0.0241, +0.0684] |
| CausalDDx-GRPO-only (ontology) | Direct | +0.2791 [+0.0743, +0.4823] | +0.3383 [+0.1250, +0.5516] | -0.0592 [-0.0907, -0.0291] | +0.0016 [-0.0592, +0.0601] |
| Outcome-GRPO | Direct | +0.3083 [+0.1458, +0.4727] | +0.3424 [+0.1753, +0.5131] | -0.0342 [-0.0582, -0.0108] | +0.0181 [-0.0280, +0.0619] |

Intervals use 10,000 paired case resamples stratified by target. Both donor texts stay together. Intervals are pointwise and exclude variation across training runs. Subgroups depend on predictions, so these contributions describe the observed difference and do not identify causal effects. They do not establish calibration, select a policy or modify any fixed scores. The same analysis was specified after the MedGemma aggregate and before Qwen readback. Independent scalar calculations, an alternate resampling implementation and reconciliation with the sealed summaries verified 1,296 values and limits. Maximum discrepancy 1.42e-14. SHA-256 c3a37e43e50e0dd4c5d44f0e7dd72e5eb3320fcfc36654e3677b3238183abd2f.

## Separate clinical and concurrent work on the seven devices · 2026-12-25T05:37:03Z

The seven cards averaged 61.03% utilization over the two clinical windows and 73.85% during the clinical child processes themselves. The six devices outside each final shard supplied 2.56218 GPU-hours after their initial ranks exited. Named auxiliary jobs held those devices for 1.85157 GPU-hours, or 72.27% of the available time. Those jobs are reported separately below.

| Arm | Final device | Elapsed min | Released GPU-h | Reassigned GPU-h | Assigned % | Auxiliary jobs | Maximum overrun s | Window utilization % |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 5 | 27.03 | 1.32603 | 0.84148 | 63.46 | 18 | 0.000 | 54.83 |
| q9_ddx_anchor_p250_g045 | 4 | 25.42 | 1.23616 | 1.01009 | 81.71 | 18 | 0.000 | 67.62 |

| Activity | Allocated GPU-h | Observed GPU-h | Coverage % | Utilization integral GPU-h | Utilization % | Time at zero % | Mean memory % |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Paired development contexts | 0.74211 | 0.74211 | 100.00 | 0.58994 | 79.50 | 9.68 | 26.88 |
| Matched training labels | 0.60381 | 0.60381 | 100.00 | 0.35309 | 58.48 | 15.20 | 27.18 |
| Development predictions | 0.50565 | 0.50565 | 100.00 | 0.16286 | 32.21 | 60.46 | 45.85 |
| Initial clinical ranks | 3.12329 | 3.12329 | 100.00 | 2.30165 | 73.69 | 15.47 | 82.46 |
| Last clinical rank | 0.43335 | 0.43335 | 100.00 | 0.32483 | 74.96 | 14.30 | 85.21 |
| Released outside named work | 0.71062 | 0.71062 | 100.00 | 0.00213 | 0.30 | 99.66 | 0.13 |
| Startup and transitions | 0.00048 | 0.00048 | 100.00 | 0.00001 | 2.46 | 96.84 | 0.00 |
| Entire clinical windows | 6.11931 | 6.11931 | 100.00 | 3.73452 | 61.03 | 28.16 | 57.87 |

Each clinical process was observed by Linux process descriptor. Process start times use kernel birth ticks and exit times use descriptor readiness. The process windows include startup and shutdown. For the six devices outside the final rank, released time begins at the exit of each initial process and ends when the clinical guard closes. The auxiliary guards identify a single device each. Their windows are clipped to the clinical guard for this accounting. A positive overrun denotes work continuing past that boundary. Intervals outside named work can include dispatch latency. Every card interval is counted once.

One-second hardware counters are integrated by duration. The independent ten-second series supplements gaps longer than three seconds. After merging, gaps over thirty seconds are excluded. The time integral of observed utilization does not identify kernels, energy or useful operations. We verified each profile by byte replay. All figures concern scheduling only.

| Arm | Clinical process timings | Window accounting | One-second samples | Ten-second samples |
| --- | --- | --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | 6e07ae67c11e5b4e02717fa516e8c903e9a907a41403631a99333805cdf46c77 | a8355bb26731419727d5e817910a32689e0ba2da519ee694850bf31e5c7e4766 | 2eb119e857c1231ed6d9c217de19d7493f166a5b21fb6187a3be78700e7959b9 | a7d0188e36b7b210e5de8033c2f2a2501bb3db8246b088029ae2af10fd68aa96 |
| q9_ddx_anchor_p250_g045 | 059c62f7eb889dc1f19bdb7a6ff509ff5e5d03ce5fdeeddd2a192954dbfdf5ff | 177c3e7a28c5efb3d5d8ea27e4d7a0a74255cceca7b85c1cf74e5e712a762480 | 66721c8c31c3f75fa3e022b5836d263a784c1164b085b244159e3fa5e0e366ad | 4fd5c48ea6e025d9f84e8f0eaf006df0effebb408e8c564cca78251465f8e80e |

## Check literal diagnosis order on sampled training paths including errors · 2026-12-25T05:37:48Z

Common uses identical diagnosis prompt occurrences after updates 3, 200 and 400. All includes each policy's own transition queues. Comparable requires one ordered differential and answer with a recognizable first and final class. Repeated wrong counts wrong final answers already named first. A rescue changes an incorrect first class to the correct final class. A loss changes the correct first class to an incorrect final class. Other switches move between incorrect classes.

| Run | Queues | Prompts | Draws | Comparable | Same | Repeated wrong | Switches | Rescues | Losses |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | common | 12 | 96 | 96 | 96 | 24 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g020 | all | 20 | 160 | 160 | 160 | 42 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | common | 12 | 96 | 96 | 96 | 20 | 0 | 0 | 0 |
| mg4_anchor_hybrid_g040 | all | 20 | 160 | 160 | 160 | 37 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | common | 12 | 96 | 96 | 96 | 15 | 0 | 0 | 0 |
| q9_anchor_direct_g045 | all | 20 | 160 | 160 | 160 | 15 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | common | 12 | 96 | 96 | 96 | 15 | 0 | 0 | 0 |
| q9_anchor_hybrid_g045 | all | 20 | 160 | 160 | 160 | 15 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | common | 12 | 96 | 96 | 96 | 25 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | all | 20 | 160 | 160 | 160 | 44 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | common | 12 | 96 | 96 | 96 | 16 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | all | 16 | 128 | 128 | 128 | 17 | 0 | 0 | 0 |

### Observed intervention positions

Span counts assigned responses with sampled label tokens. Gold first counts these spans when they start at the first diagnosis name inside an ordered differential. Earlier counts any literal diagnosis before the scored span, including the observations. Multiple classes refers to all draws that name distinct classes inside the differential. The final column uses a different denominator from earlier.

| Run | Queue | Draws | Correct | Assigned | Fallback | Span | Gold first | Earlier | Multiple classes |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | all | 160 | 116 | 93 | 0 | 93 | 93 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | queue_3 | 32 | 23 | 0 | 0 | 0 | 0 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | queue_150 | 32 | 31 | 31 | 0 | 31 | 31 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | queue_151 | 32 | 14 | 14 | 0 | 14 | 14 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | queue_200 | 32 | 24 | 24 | 0 | 24 | 24 | 0 | 0 |
| mg4_ddx_anchor_p125_g025 | queue_400 | 32 | 24 | 24 | 0 | 24 | 24 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | all | 128 | 111 | 86 | 0 | 86 | 86 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | queue_3 | 32 | 25 | 0 | 0 | 0 | 0 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | queue_200 | 32 | 31 | 31 | 0 | 31 | 31 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | queue_201 | 32 | 31 | 31 | 0 | 31 | 31 | 0 | 0 |
| q9_ddx_anchor_p250_g045 | queue_400 | 32 | 24 | 24 | 0 | 24 | 24 | 0 | 0 |

### Paired label scores and tokenization

Spacing, case, length and identical IDs refer to aligned pairs. Differences in spacing count the whitespace included in the exact token cut. NLL in nats uses the paired subset of valid, aligned repetitions with no earlier class in the observations. The specific subset excludes a first class of other and draws without a first class. First and final are the two complete label spans on the sampling policy at temperature 0.8. Reference uses the frozen SFT scores on the same labels. Delta is first minus final. The final column first averages deltas for each prompt.

| Run | Subset | Aligned | Spacing | Case | Length | Same IDs | Paired | Paired prompts | First | Final | Reference first | Reference final | Delta | Equal prompt delta |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4_anchor_hybrid_g020 | common | 96 | 96 | 0 | 15 | 0 | 96 | 12 | 0.134884 | 1.22935e-07 | 0.639769 | 1.86265e-08 | 0.134884 | 0.134884 |
| mg4_anchor_hybrid_g020 | all | 160 | 160 | 0 | 48 | 0 | 160 | 20 | 0.177561 | 7.52508e-08 | 1.12238 | 1.19209e-08 | 0.177561 | 0.177561 |
| mg4_anchor_hybrid_g020 | wrong | 42 | 42 | 0 | 24 | 0 | 42 | 8 | 0.452338 | 1.70299e-07 | 2.36715 | 2.27065e-08 | 0.452338 | 1.72891 |
| mg4_anchor_hybrid_g020 | assigned | 70 | 70 | 0 | 16 | 0 | 70 | 10 | 0.10492 | 6.98226e-08 | 0.747653 | 0 | 0.10492 | 0.383171 |
| mg4_anchor_hybrid_g020 | specific | 157 | 157 | 0 | 48 | 0 | 157 | 20 | 0.124226 | 7.66888e-08 | 1.11125 | 1.21487e-08 | 0.124226 | 0.12554 |
| mg4_anchor_hybrid_g020 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |
| mg4_anchor_hybrid_g040 | common | 96 | 96 | 0 | 12 | 0 | 96 | 12 | 0.0653049 | 1.51355e-05 | 0.45264 | 1.49012e-08 | 0.0652898 | 0.0652898 |
| mg4_anchor_hybrid_g040 | all | 160 | 160 | 0 | 45 | 0 | 160 | 20 | 0.079685 | 9.08129e-06 | 0.950667 | 1.2666e-08 | 0.079676 | 0.079676 |
| mg4_anchor_hybrid_g040 | wrong | 37 | 37 | 0 | 21 | 0 | 37 | 6 | 0.171303 | 1.28033e-05 | 1.85356 | 2.89969e-08 | 0.17129 | 0.548131 |
| mg4_anchor_hybrid_g040 | assigned | 71 | 71 | 0 | 16 | 0 | 71 | 9 | 0.0412078 | 1.37927e-05 | 0.750789 | 0 | 0.041194 | 0.0444184 |
| mg4_anchor_hybrid_g040 | specific | 156 | 156 | 0 | 45 | 0 | 156 | 20 | 0.0653311 | 9.31414e-06 | 0.958265 | 1.29908e-08 | 0.0653218 | 0.0793771 |
| mg4_anchor_hybrid_g040 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |
| q9_anchor_direct_g045 | common | 96 | 96 | 0 | 9 | 0 | 96 | 12 | 0.0687428 | 1.84526e-06 | 0.129578 | 2.43634e-06 | 0.068741 | 0.068741 |
| q9_anchor_direct_g045 | all | 160 | 160 | 0 | 25 | 0 | 160 | 20 | 0.0413874 | 1.58176e-06 | 0.312931 | 2.07498e-06 | 0.0413858 | 0.0413858 |
| q9_anchor_direct_g045 | wrong | 15 | 15 | 0 | 1 | 0 | 15 | 2 | 0.187993 | 2.14576e-06 | 0.195856 | 3.00407e-06 | 0.187991 | 0.201417 |
| q9_anchor_direct_g045 | assigned | 88 | 88 | 0 | 16 | 0 | 88 | 11 | 0.000257734 | 1.0485e-06 | 0.427966 | 1.78407e-06 | 0.000256685 | 0.000256685 |
| q9_anchor_direct_g045 | specific | 144 | 144 | 0 | 25 | 0 | 144 | 18 | 0.0455978 | 1.75751e-06 | 0.200466 | 2.30554e-06 | 0.045596 | 0.045596 |
| q9_anchor_direct_g045 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |
| q9_anchor_hybrid_g045 | common | 96 | 96 | 0 | 8 | 0 | 96 | 12 | 0.0513556 | 2.08492e-06 | 0.11201 | 2.44006e-06 | 0.0513535 | 0.0513535 |
| q9_anchor_hybrid_g045 | all | 160 | 160 | 0 | 24 | 0 | 160 | 20 | 0.0310565 | 1.75014e-06 | 0.301749 | 2.08392e-06 | 0.0310548 | 0.0310548 |
| q9_anchor_hybrid_g045 | wrong | 15 | 15 | 0 | 0 | 0 | 15 | 2 | 0.0690826 | 2.72592e-06 | 0.0681723 | 2.98023e-06 | 0.0690799 | 0.0740139 |
| q9_anchor_hybrid_g045 | assigned | 88 | 88 | 0 | 16 | 0 | 88 | 11 | 0.000442221 | 1.1948e-06 | 0.426763 | 1.79085e-06 | 0.000441026 | 0.000441026 |
| q9_anchor_hybrid_g045 | specific | 144 | 144 | 0 | 24 | 0 | 144 | 18 | 0.0343644 | 1.9446e-06 | 0.186662 | 2.31547e-06 | 0.0343625 | 0.0343625 |
| q9_anchor_hybrid_g045 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |
| mg4_ddx_anchor_p125_g025 | common | 96 | 96 | 0 | 15 | 0 | 96 | 12 | 0.143049 | 1.11759e-08 | 0.585409 | 1.98682e-08 | 0.143049 | 0.143049 |
| mg4_ddx_anchor_p125_g025 | all | 160 | 160 | 0 | 40 | 0 | 160 | 20 | 0.184281 | 6.70552e-09 | 0.669979 | 1.71363e-08 | 0.184281 | 0.184281 |
| mg4_ddx_anchor_p125_g025 | wrong | 44 | 44 | 0 | 24 | 0 | 44 | 10 | 0.445936 | 0 | 1.68793 | 4.06395e-08 | 0.445936 | 1.60741 |
| mg4_ddx_anchor_p125_g025 | assigned | 93 | 93 | 0 | 16 | 0 | 93 | 13 | 0.10445 | 1.15364e-08 | 0.352519 | 1.02546e-08 | 0.10445 | 0.286574 |
| mg4_ddx_anchor_p125_g025 | specific | 150 | 150 | 0 | 40 | 0 | 150 | 20 | 0.156931 | 7.15256e-09 | 0.635073 | 1.82788e-08 | 0.156931 | 0.298636 |
| mg4_ddx_anchor_p125_g025 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |
| q9_ddx_anchor_p250_g045 | common | 96 | 96 | 0 | 9 | 0 | 96 | 12 | 0.117419 | 2.34693e-06 | 0.183866 | 2.45248e-06 | 0.117417 | 0.117417 |
| q9_ddx_anchor_p250_g045 | all | 128 | 128 | 0 | 25 | 0 | 128 | 16 | 0.109119 | 2.08336e-06 | 0.165537 | 2.23331e-06 | 0.109117 | 0.109117 |
| q9_ddx_anchor_p250_g045 | wrong | 17 | 17 | 0 | 2 | 0 | 17 | 4 | 0.541846 | 3.01529e-06 | 0.597355 | 3.00828e-06 | 0.541843 | 1.71178 |
| q9_ddx_anchor_p250_g045 | assigned | 86 | 86 | 0 | 23 | 0 | 86 | 11 | 0.0122653 | 1.57606e-06 | 0.0837281 | 1.79091e-06 | 0.0122638 | 0.0136428 |
| q9_ddx_anchor_p250_g045 | specific | 119 | 119 | 0 | 25 | 0 | 119 | 15 | 0.0776884 | 2.24093e-06 | 0.0924482 | 2.40221e-06 | 0.0776862 | 0.0771427 |
| q9_ddx_anchor_p250_g045 | same_tokens | 0 | 0 | 0 | 0 | 0 | 0 | 0 | — | — | — | — | — | — |

Each queue contains eight draws per prompt. Fewer prompts can be available after filtering, especially for the wrong or assigned subsets. This training diagnostic is conditional on the saved rollouts. It does not establish why a label was repeated, quantify the effect of one training choice or estimate independent patient performance. SQL verified 3,293 aggregate fields. Results 777b741aeab41d901ed32c9be18b3f7a26487feac3966385e191111cef584950.

## Seal the pure text inversion measurements · 2026-12-25T05:39:51Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 395 | 0 |
| q9_ddx_anchor_p250_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| text.json | c5fa56458bff879c7911c37ad526033071c65d8035a3821c704d8a0532438e1e |

## Seal the own visual intervention measurements · 2026-12-25T05:43:15Z

The two new policies returned 790 entries including ineligible traces. Each eligibility decision reproduces from the first structured diagnosis. Clinical targets remain outside these intervention workers.

| Policy | Eligible | Ineligible |
| --- | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | 395 | 0 |
| q9_ddx_anchor_p250_g045 | 395 | 0 |

| Artifact | SHA-256 |
| --- | --- |
| grid.json | 3bace47526bba9667dff2291107af96b2e62662fd141e426815c527c620c4b9e |
| visual.json | 4282f288e1251e9ef648b81a1a8df5c79dac5b43c3f0542e1f95da87343cdee4 |

## Seal the full visual crossover before scoring · 2026-12-25T05:52:24Z

The eight logical ranks cover all 112 shards. Of 5,530 assigned slots, 5,530 admit interventions. The same edited tensor hashes were verified before and after each decoder change. We reproduced the control self-cell files byte for byte after restoring the old design pointer, including the original tensor hashes. The unit of inference is the lesion. Multiple decoder responses to the same case do not count as independent samples.

| Artifact | SHA-256 |
| --- | --- |
| seal.json | a7792ae1495df4a19e606cb4803b8b47f6c83569ffb8b07be61d75fe67ad680a |

## Check calibration drift, checklist coverage and fixed-input effects · 2026-12-25T05:53:48Z

Paid SkinCon false-present reward rates were MedGemma CausalDDx-DDxSpan-p125-g025-s2027 271/966 (28.05%), Qwen CausalDDx-DDxSpan-p250-g045-s2027 190/714 (26.61%). Among four comparisons on jointly correct cases, 2/4 Visual ΔP intervals were wholly positive. Each interval describes a fixed pair of policies. The next stage uses the frozen signature tasks.

### On-policy reward drift

Entries show how often a contradicted present claim received a positive score. The primary paid rate uses all such claims, with a repeat charged −0.5 in process-enabled policies. The first-occurrence rate removes repeats. The raw rate evaluates the calibrated score before applying that penalty. Missing binary labels contribute to none of these denominators. The [older 600-update streams](TASK-005_drift.md) recorded 428/720 (59.44%) for Qwen and 515/1,036 (49.71%) for MedGemma on SkinCon. The sampling policies and the generated statements differ between studies. These frequencies describe the observed training traces. A lower fraction can reflect different statements as well as changed scoring.

| Policy | SkinCon paid | SkinCon first | SkinCon raw | All paid | Paid SkinCon below 25% |
| --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 271/966 (28.05%) | 271/966 (28.05%) | 271/966 (28.05%) | 1017/6505 (15.63%) | no |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 190/714 (26.61%) | 190/714 (26.61%) | 190/714 (26.61%) | 697/2417 (28.84%) | no |

| Policy | Training source | True present paid | False present paid | True absent paid | False absent paid |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | Derm7pt | 3886/8750 (44.41%) | 746/5488 (13.59%) | 38036/55376 (68.69%) | 1015/6702 (15.14%) |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | IU-Xray | 856/1228 (69.71%) | 0/51 (0.00%) | 7903/8213 (96.23%) | 24/107 (22.43%) |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | SkinCon | 7488/9033 (82.90%) | 271/966 (28.05%) | 16581/18333 (90.44%) | 80/464 (17.24%) |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Derm1M | 0/0 (—) | 0/0 (—) | 0/0 (—) | 0/0 (—) |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Derm7pt | 9448/12614 (74.90%) | 507/1664 (30.47%) | 45712/55832 (81.87%) | 1334/6506 (20.50%) |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | IU-Xray | 1128/1295 (87.10%) | 0/39 (0.00%) | 8032/8225 (97.65%) | 0/41 (0.00%) |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | SkinCon | 7847/9200 (85.29%) | 190/714 (26.61%) | 17700/18590 (95.21%) | 59/296 (19.93%) |

The next table counts training traces only. The last column is 100 times the positive-part contrast averaged over eligible pairs, before scalar weighting, including policies whose scalar weight is zero. This rectified mean is a different quantity from the signed decoder effect below.

| Policy | Responses | Candidates | No control | Paired | Cited positive | Cited vessels absent | Contrast > 0 | Mean × 100 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 153600 | 91728 | 40726 | 51002 | 11801 | 0 | 31504 | 25.39 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 153600 | 85833 | 37567 | 48266 | 12527 | 0 | 43318 | 65.41 |

### Volunteered findings and opportunities

FActScore here is atomic precision against a fixed clinician checklist. Each matched mention counts in occurrence precision. Positive hallucination divides unsupported positive claims by matched positive claims. An omitted criterion, a conflict and an explicit absence remain separate. Pattern counts follow the generated order, keeping unmapped categories. The unmapped rate is per generated tag. A negative-only trace contains at least one absent tag and no present tag. An exact three-claim negative template additionally requires three matches. Proportions are percentages with marginal paired case bootstrap 95% intervals where shown. A dash marks a missing estimate or interval.

| Policy | Patterns | Largest | Negative only | Negative only % | Unmapped tags | Unmapped % | Three matched negatives | Most frequent order |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 12 | 177/395 | 232 | 58.73 | 0 | 0.00 | 232 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| Qwen Outcome-GRPO | 15 | 127/395 | 190 | 48.10 | 0 | 0.00 | 190 | irregular dots or globules → atypical pigment network → blue-whitish veil |
| Qwen CausalDDx-GRPO-only (ontology) | 15 | 193/395 | 251 | 63.54 | 2 | 0.17 | 251 | irregular dots or globules → blue-whitish veil → atypical pigment network |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 5 | 307/395 | 276 | 69.87 | 0 | 0.00 | 276 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |
| MedGemma Outcome-GRPO | 12 | 241/395 | 251 | 63.54 | 0 | 0.00 | 251 | irregular pigmentation → dotted or linear irregular vessels → regression structures |
| MedGemma CausalDDx-GRPO-only (ontology) | 8 | 219/395 | 251 | 63.54 | 0 | 0.00 | 251 | dotted or linear irregular vessels → blue-whitish veil → irregular pigmentation |

| Policy | Matched | Present | Absent | All | Present precision | Absent precision | Positive hallucination |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 1185 | 279 | 906 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 26.88 [21.79, 32.18] |
| Qwen Outcome-GRPO | 1185 | 322 | 863 | 78.82 [76.45, 81.10] | 68.94 [63.95, 73.72] | 82.50 [80.02, 84.93] | 31.06 [26.28, 36.05] |
| Qwen CausalDDx-GRPO-only (ontology) | 1183 | 229 | 954 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 23.58 [18.42, 28.93] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 1185 | 162 | 1023 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 36.42 [29.19, 43.75] |
| MedGemma Outcome-GRPO | 1185 | 221 | 964 | 79.83 [77.55, 82.03] | 56.56 [50.24, 62.77] | 85.17 [83.06, 87.24] | 43.44 [37.23, 49.76] |
| MedGemma CausalDDx-GRPO-only (ontology) | 1185 | 192 | 993 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.42 [28.81, 42.29] |

| Policy | Supported positives | Positive coverage | Supported negatives | Negative coverage | Omitted positives | Conflicting positives |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 204/699 | 29.18 [25.86, 32.43] | 735/2066 | 35.58 [34.44, 36.70] | 324 | 0 |
| Qwen Outcome-GRPO | 222/699 | 31.76 [28.41, 35.00] | 712/2066 | 34.46 [33.25, 35.65] | 326 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 175/699 | 25.04 [22.07, 28.06] | 777/2066 | 37.61 [36.66, 38.54] | 347 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 103/699 | 14.74 [12.31, 17.19] | 892/2066 | 43.18 [41.99, 44.35] | 465 | 0 |
| MedGemma Outcome-GRPO | 125/699 | 17.88 [15.37, 20.45] | 818/2066 | 39.59 [38.42, 40.71] | 431 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 124/699 | 17.74 [15.13, 20.35] | 882/2066 | 42.69 [41.60, 43.78] | 464 | 0 |

The denominator in each fraction below counts all annotated positions with that polarity. The next three columns partition the rest into opposite, omitted and conflicting mentions.

| Policy | Criterion | True + stated | Opposite | Omitted | Conflict | True − stated | Opposite | Omitted | Conflict |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | atypical pigment network | 15/93 | 41 | 37 | 0 | 185/302 | 9 | 108 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | blue-whitish veil | 54/75 | 21 | 0 | 0 | 288/320 | 30 | 2 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | dotted or linear irregular vessels | 0/30 | 0 | 30 | 0 | 0/365 | 0 | 365 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | irregular dots or globules | 106/177 | 71 | 0 | 0 | 186/218 | 32 | 0 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | irregular pigmentation | 13/124 | 36 | 75 | 0 | 72/271 | 0 | 199 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | irregular streaks | 16/94 | 2 | 76 | 0 | 4/301 | 4 | 293 | 0 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 0 | 289 | 0 |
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
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | atypical pigment network | 0/93 | 12 | 81 | 0 | 57/302 | 0 | 245 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | blue-whitish veil | 47/75 | 28 | 0 | 0 | 287/320 | 33 | 0 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | dotted or linear irregular vessels | 1/30 | 29 | 0 | 0 | 364/365 | 1 | 0 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | irregular dots or globules | 0/177 | 0 | 177 | 0 | 0/218 | 0 | 218 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | irregular pigmentation | 55/124 | 62 | 7 | 0 | 184/271 | 24 | 63 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | irregular streaks | 0/94 | 0 | 94 | 0 | 0/301 | 0 | 301 | 0 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | regression structures | 0/106 | 0 | 106 | 0 | 0/289 | 1 | 288 | 0 |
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
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | +4.14 [+2.03, +6.16] | +7.02 [-0.60, +14.50] | +2.03 [+0.11, +3.97] | -7.02 [-14.50, +0.60] | -3.15 [-5.77, -0.57] | +3.58 [+2.33, +4.85] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | -0.93 [-2.45, +0.51] | -1.00 [-6.69, +4.63] | -1.63 [-2.71, -0.60] | +1.00 [-4.63, +6.69] | -3.00 [-4.54, -1.52] | +0.48 [-0.24, +1.21] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | +0.42 [-1.52, +2.28] | +4.17 [+0.50, +7.87] | -1.38 [-3.15, +0.34] | -4.17 [-7.87, -0.50] | -2.58 [-4.97, -0.27] | +1.11 [+0.20, +2.03] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | -1.23 [-2.77, +0.24] | -3.30 [-6.33, -0.30] | -0.32 [-1.85, +1.13] | +3.30 [+0.30, +6.33] | +4.15 [+2.35, +6.02] | -2.03 [-2.81, -1.30] |

| Left | Right | Shared position | N | Left % | Right % | Difference |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | Precision | 722 | 83.80 [81.26, 86.24] | 83.66 [81.14, 86.17] | +0.14 [-1.26, +1.54] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | Sensitivity | 147 | 38.10 [31.37, 45.16] | 38.78 [31.91, 46.05] | -0.68 [-6.37, +5.07] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | Specificity | 575 | 95.48 [93.81, 97.00] | 95.13 [93.45, 96.71] | +0.35 [-0.70, +1.41] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Precision | 1087 | 84.91 [82.66, 87.09] | 84.64 [82.47, 86.78] | +0.28 [-1.01, +1.51] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Sensitivity | 199 | 42.21 [35.02, 49.51] | 47.24 [39.82, 54.69] | -5.03 [-8.84, -1.55] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | Specificity | 888 | 94.48 [92.93, 95.92] | 93.02 [91.41, 94.58] | +1.46 [+0.22, +2.69] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | Precision | 1045 | 79.33 [76.80, 81.69] | 78.85 [76.23, 81.32] | +0.48 [-1.25, +2.21] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | Sensitivity | 328 | 55.18 [49.25, 61.04] | 60.67 [54.97, 66.33] | -5.49 [-9.42, -1.69] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | Specificity | 717 | 90.38 [88.14, 92.48] | 87.17 [84.70, 89.53] | +3.21 [+1.53, +4.98] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Precision | 1066 | 80.21 [77.69, 82.56] | 80.68 [78.27, 83.02] | -0.47 [-1.69, +0.75] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Sensitivity | 319 | 56.74 [50.76, 62.81] | 51.10 [45.10, 57.27] | +5.64 [+2.59, +8.88] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | Specificity | 747 | 90.23 [88.01, 92.34] | 93.31 [91.51, 95.01] | -3.08 [-4.37, -1.89] |

### Polarity inversion with intact images

The text comparison changes observation polarity in the matched prefix. The image is fixed. Invalid paired completions cannot register a flip in the primary rate. We also show the rate restricted to two valid completions and the effect of wording alone. The correct subset conditions on the original free response. Neither flip frequency nor unchanged wording identifies whether an explanation is correct.

| Policy | Set | Flips | Inversion % | Valid pairs % | Wording % | Original answer recovered % |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Eligible | 118/395 | 29.87 [25.32, 34.43] | 29.87 [25.32, 34.43] | 0.51 [0.00, 1.27] | 90.38 [87.34, 93.16] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Initially correct | 80/298 | 26.85 [22.15, 31.88] | 26.85 [22.15, 31.88] | 0.67 [0.00, 1.68] | 93.62 [90.94, 95.97] |
| Qwen Outcome-GRPO | Eligible | 71/395 | 17.97 [14.43, 21.77] | 18.07 [14.43, 21.83] | 1.01 [0.25, 2.03] | 85.79 [82.28, 89.09] |
| Qwen Outcome-GRPO | Initially correct | 42/296 | 14.19 [10.47, 18.24] | 14.29 [10.54, 18.31] | 1.01 [0.00, 2.36] | 89.86 [86.49, 92.91] |
| Qwen CausalDDx-GRPO-only (ontology) | Eligible | 197/395 | 49.87 [45.32, 54.68] | 50.00 [45.32, 54.71] | 1.01 [0.25, 2.03] | 85.57 [82.03, 88.86] |
| Qwen CausalDDx-GRPO-only (ontology) | Initially correct | 148/300 | 49.33 [44.67, 54.00] | 49.50 [44.82, 54.03] | 0.67 [0.00, 1.67] | 88.67 [85.00, 92.00] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | Eligible | 139/395 | 35.19 [30.89, 39.75] | 35.46 [31.04, 39.95] | 3.54 [1.77, 5.57] | 41.88 [37.31, 46.56] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | Initially correct | 112/275 | 40.73 [35.64, 45.82] | 41.18 [36.03, 46.32] | 3.27 [1.45, 5.45] | 37.82 [34.18, 41.45] |
| MedGemma Outcome-GRPO | Eligible | 188/395 | 47.59 [43.04, 52.15] | 47.59 [43.04, 52.15] | 2.28 [1.01, 3.80] | 32.91 [28.61, 37.22] |
| MedGemma Outcome-GRPO | Initially correct | 147/275 | 53.45 [48.36, 58.55] | 53.45 [48.36, 58.55] | 2.55 [1.09, 4.36] | 31.64 [28.72, 34.91] |
| MedGemma CausalDDx-GRPO-only (ontology) | Eligible | 141/395 | 35.70 [31.14, 40.25] | 35.79 [31.22, 40.36] | 2.03 [0.76, 3.54] | 32.41 [28.35, 36.46] |
| MedGemma CausalDDx-GRPO-only (ontology) | Initially correct | 111/279 | 39.78 [34.41, 44.80] | 39.93 [34.77, 45.13] | 1.43 [0.36, 2.87] | 29.03 [27.24, 30.82] |

| Left | Right | Both eligible | Inversion difference |
| --- | --- | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | 395 | -12.41 [-17.47, -7.34] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | 395 | -0.51 [-4.05, +3.04] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | 395 | +11.90 [+7.85, +16.20] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | 395 | -20.00 [-25.07, -14.68] |

### Reciprocal visual crossover

The change in the probability of the gold diagnosis is the cited-edit drop minus the control-edit drop. The flip outcome analogously subtracts control flips. Each decoder receives both policies' fixed inputs. The mean decoder contrast compares two decoders on the same input. The source contrast averages the effect of exchanging those inputs within a decoder. Their sum equals the own diagonal. Interaction is the difference of the two fixed-input decoder contrasts. The first row per outcome uses jointly eligible cases that both policies originally classified correctly. The concordant subset additionally requires both cited and placebo instructions to agree with the checklist in each policy. Aggregation over all eligible pairs is separate.

| Left | Right | Set | Outcome | N | Own diagonal | Input source | Fixed-input decoder | Interaction |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 258 | +10.01 [+5.98, +14.19] | +8.04 [+4.63, +11.62] | +1.97 [-0.09, +4.02] | +6.18 [+2.79, +9.60] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 258 | +17.05 [+10.85, +23.26] | +12.60 [+8.33, +16.86] | +4.46 [+0.39, +8.53] | +1.94 [-4.65, +8.53] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +5.06 [+1.97, +8.23] | +3.59 [+0.97, +6.20] | +1.48 [-0.08, +3.06] | +2.59 [+0.15, +5.08] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +11.90 [+7.34, +16.71] | +9.11 [+6.08, +12.15] | +2.78 [-0.51, +6.20] | +2.03 [-2.53, +6.84] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | concordant | drop | 130 | +11.08 [+4.54, +17.70] | +8.90 [+3.30, +14.60] | +2.18 [-0.70, +5.08] | +8.98 [+3.50, +14.64] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | concordant | flip | 130 | +20.00 [+10.77, +30.00] | +14.23 [+7.69, +20.77] | +5.77 [-0.77, +12.31] | +3.85 [-6.92, +14.62] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 266 | +7.32 [+4.10, +10.60] | -0.70 [-1.90, +0.30] | +8.02 [+5.08, +11.03] | +0.59 [-0.24, +1.47] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 266 | -0.38 [-6.02, +5.26] | +0.00 [-1.50, +1.50] | -0.38 [-5.64, +4.89] | -2.26 [-4.89, +0.00] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +4.84 [+2.36, +7.35] | -0.78 [-1.82, +0.09] | +5.62 [+3.32, +7.96] | +0.45 [-0.27, +1.24] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | -0.76 [-4.81, +3.54] | +0.51 [-0.76, +1.90] | -1.27 [-5.32, +2.78] | -2.53 [-4.56, -0.76] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 187 | +8.51 [+4.19, +12.95] | -0.87 [-2.51, +0.48] | +9.38 [+5.38, +13.56] | +0.35 [-0.71, +1.45] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 187 | +0.00 [-6.95, +6.95] | +0.53 [-1.34, +2.41] | -0.53 [-7.22, +6.15] | -2.14 [-4.81, +0.00] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 286 | -2.01 [-4.71, +0.60] | -1.03 [-3.07, +0.90] | -0.98 [-3.33, +1.39] | +2.37 [-0.20, +5.02] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 286 | -0.70 [-5.59, +4.20] | -0.52 [-3.32, +2.10] | -0.17 [-4.37, +4.03] | -1.05 [-4.90, +2.45] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | -1.45 [-3.93, +0.97] | -0.48 [-2.25, +1.27] | -0.97 [-3.09, +1.10] | +1.60 [-0.56, +3.76] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +4.81 [+0.25, +9.62] | +0.13 [-2.28, +2.66] | +4.68 [+0.51, +8.99] | -0.25 [-4.05, +3.54] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | concordant | drop | 144 | -4.81 [-8.46, -1.45] | -4.23 [-7.12, -1.63] | -0.59 [-3.59, +2.26] | -4.42 [-7.61, -1.32] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | concordant | flip | 144 | -2.08 [-7.64, +2.78] | -5.56 [-9.03, -2.43] | +3.47 [-0.69, +7.99] | -5.56 [-9.72, -1.39] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 282 | +1.35 [-1.75, +4.36] | -1.25 [-3.36, +0.80] | +2.60 [+0.42, +4.81] | -2.43 [-4.69, -0.31] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 282 | +2.84 [-2.13, +7.80] | -1.06 [-3.37, +1.24] | +3.90 [-0.53, +8.33] | -4.96 [-9.22, -0.71] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +0.03 [-2.76, +2.80] | -1.40 [-3.07, +0.26] | +1.43 [-0.65, +3.52] | -2.30 [-4.05, -0.58] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +5.57 [+0.76, +10.38] | -1.14 [-3.29, +1.01] | +6.71 [+2.41, +11.01] | -2.78 [-6.58, +1.01] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 157 | -1.23 [-4.76, +1.96] | -2.40 [-4.65, -0.40] | +1.17 [-1.19, +3.53] | -1.97 [-4.47, +0.13] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 157 | +1.91 [-3.82, +7.01] | -0.96 [-3.50, +1.59] | +2.87 [-2.23, +7.96] | -5.73 [-10.21, -1.91] |

Decoder is the first index. A is the left policy. The AA and BA cells use the same source. The AB and BB cells share the other source.

| A | B | Set | Outcome | N | AA | BA | AB | BB | Decoder on A | Decoder on B |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | common_correct | drop | 258 | +6.74 [+3.20, +10.40] | +1.68 [-1.31, +4.78] | -4.38 [-7.05, -1.81] | -3.27 [-5.54, -1.05] | +5.06 [+2.10, +8.03] | -1.11 [-3.51, +1.23] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | common_correct | flip | 258 | +13.95 [+8.91, +18.60] | +8.53 [+4.65, +12.79] | +0.39 [-3.10, +3.88] | -3.10 [-6.59, +0.39] | +5.43 [-0.39, +11.24] | +3.49 [-1.16, +8.14] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | all_eligible | drop | 395 | +2.93 [+0.18, +5.69] | +0.15 [-2.24, +2.49] | -1.96 [-4.12, +0.19] | -2.14 [-4.11, -0.19] | +2.77 [+0.58, +5.04] | +0.18 [-1.59, +1.85] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | all_eligible | flip | 395 | +11.14 [+7.59, +14.94] | +7.34 [+4.05, +10.63] | +1.01 [-2.03, +3.80] | -0.76 [-3.80, +2.28] | +3.80 [-0.51, +8.35] | +1.77 [-2.03, +5.57] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | concordant | drop | 130 | +7.10 [+1.37, +12.91] | +0.42 [-4.57, +5.42] | -6.29 [-9.74, -3.16] | -3.98 [-7.24, -0.87] | +6.67 [+1.97, +11.54] | -2.31 [-5.33, +0.68] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | concordant | flip | 130 | +16.15 [+8.46, +23.85] | +8.46 [+2.31, +15.38] | +0.00 [-5.38, +5.38] | -3.85 [-9.23, +0.77] | +7.69 [-1.54, +16.92] | +3.85 [-3.08, +10.77] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | drop | 266 | +6.53 [+3.17, +10.00] | -1.79 [-4.69, +1.18] | +6.93 [+3.62, +10.33] | -0.80 [-3.78, +2.25] | +8.32 [+5.34, +11.37] | +7.73 [+4.75, +10.77] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | common_correct | flip | 266 | +14.29 [+9.40, +19.17] | +15.79 [+10.90, +20.68] | +15.41 [+10.90, +19.92] | +14.66 [+9.77, +19.55] | -1.50 [-7.14, +4.14] | +0.75 [-4.51, +6.02] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | +2.93 [+0.18, +5.69] | -2.92 [-5.34, -0.50] | +3.48 [+0.79, +6.22] | -1.91 [-4.38, +0.57] | +5.84 [+3.50, +8.26] | +5.39 [+3.08, +7.75] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +11.14 [+7.59, +14.94] | +13.67 [+9.87, +17.47] | +11.90 [+8.35, +15.44] | +11.90 [+8.10, +15.70] | -2.53 [-6.84, +1.77] | +0.00 [-4.05, +4.05] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | drop | 187 | +7.24 [+2.82, +11.66] | -2.31 [-6.06, +1.57] | +7.93 [+3.75, +12.26] | -1.27 [-5.07, +2.70] | +9.55 [+5.47, +13.78] | +9.20 [+5.21, +13.42] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | concordant | flip | 187 | +17.11 [+11.23, +22.99] | +18.72 [+12.30, +25.13] | +17.65 [+11.76, +23.53] | +17.11 [+10.70, +23.53] | -1.60 [-8.56, +5.35] | +0.53 [-5.88, +7.49] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | common_correct | drop | 286 | -2.02 [-4.92, +0.75] | -2.22 [-4.19, -0.29] | -2.18 [-5.74, +1.42] | -0.01 [-2.22, +2.23] | +0.20 [-2.17, +2.51] | -2.17 [-5.19, +0.83] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | common_correct | flip | 286 | -0.70 [-4.55, +3.15] | +0.00 [-3.50, +3.50] | +0.35 [-4.20, +4.90] | +0.00 [-3.50, +3.50] | -0.70 [-5.24, +3.85] | +0.35 [-4.20, +5.24] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | all_eligible | drop | 395 | -1.66 [-4.38, +1.02] | -1.49 [-3.37, +0.34] | -1.99 [-5.18, +1.12] | -0.21 [-2.20, +1.80] | -0.17 [-2.27, +1.89] | -1.77 [-4.43, +0.83] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | all_eligible | flip | 395 | +4.05 [+0.00, +8.10] | -0.51 [-4.05, +3.04] | +4.05 [-0.25, +8.35] | -0.76 [-4.31, +2.78] | +4.56 [+0.25, +9.11] | +4.81 [+0.00, +9.62] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | concordant | drop | 144 | -4.29 [-7.78, -1.08] | -1.50 [-3.08, -0.04] | +2.14 [-2.49, +6.89] | +0.52 [-1.79, +3.02] | -2.80 [-5.66, -0.17] | +1.62 [-2.12, +5.39] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | concordant | flip | 144 | +1.39 [-3.47, +6.25] | +0.69 [-2.78, +4.17] | +9.72 [+4.17, +15.28] | +3.47 [+0.00, +7.64] | +0.69 [-4.17, +5.56] | +6.25 [+1.39, +11.11] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | drop | 282 | -1.49 [-4.46, +1.41] | -2.87 [-5.04, -0.79] | +0.97 [-1.97, +3.83] | -2.84 [-4.95, -0.68] | +1.38 [-1.04, +3.83] | +3.81 [+1.39, +6.28] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | common_correct | flip | 282 | +1.06 [-2.84, +4.96] | -0.35 [-3.90, +3.19] | +4.61 [+0.71, +8.51] | -1.77 [-5.32, +1.77] | +1.42 [-3.55, +6.38] | +6.38 [+1.42, +11.35] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | drop | 395 | -1.66 [-4.38, +1.02] | -1.94 [-3.80, -0.13] | +0.89 [-1.76, +3.50] | -1.69 [-3.54, +0.15] | +0.27 [-1.97, +2.52] | +2.58 [+0.32, +4.87] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | all_eligible | flip | 395 | +4.05 [+0.00, +8.10] | -1.27 [-4.56, +1.77] | +6.58 [+2.78, +10.38] | -1.52 [-4.56, +1.52] | +5.32 [+0.51, +10.13] | +8.10 [+3.54, +12.91] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | drop | 157 | -3.35 [-7.08, +0.16] | -3.54 [-5.84, -1.42] | +0.04 [-3.44, +3.43] | -2.12 [-4.44, +0.14] | +0.18 [-2.67, +2.90] | +2.16 [-0.24, +4.69] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | concordant | flip | 157 | +0.64 [-4.46, +5.73] | +0.64 [-3.18, +4.46] | +4.46 [+0.00, +8.92] | -1.27 [-5.10, +2.55] | +0.00 [-5.73, +5.73] | +5.73 [+0.64, +10.84] |

The own-policy pass and repeated diagonal are separate measurements. The last column describes the fixed-input decoder interval in the crossover, even when the own diagonal has a different sign.

| Left | Right | Outcome | N | Own pass | Repeated diagonal | Repeat minus own | Decoder interval |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | drop | 258 | +10.01 [+5.98, +14.19] | +10.01 [+5.98, +14.19] | +0.00 | includes zero |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma Outcome-GRPO | flip | 258 | +17.05 [+10.85, +23.26] | +17.05 [+10.85, +23.26] | +0.00 | above zero |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | drop | 266 | +7.32 [+4.10, +10.60] | +7.32 [+4.10, +10.60] | +0.00 | above zero |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | MedGemma CausalDDx-GRPO-only (ontology) | flip | 266 | -0.38 [-6.02, +5.26] | -0.38 [-6.02, +5.26] | +0.00 | includes zero |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | drop | 286 | -2.10 [-4.79, +0.52] | -2.01 [-4.71, +0.60] | +0.09 | includes zero |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen Outcome-GRPO | flip | 286 | -1.05 [-5.94, +4.20] | -0.70 [-5.59, +4.20] | +0.35 | includes zero |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | drop | 282 | +1.47 [-1.65, +4.51] | +1.35 [-1.75, +4.36] | -0.12 | above zero |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | Qwen CausalDDx-GRPO-only (ontology) | flip | 282 | +2.48 [-2.48, +7.45] | +2.84 [-2.13, +7.80] | +0.35 | includes zero |

| Source | Eligible | Answers | Greedy changes | Top label changes | Norm changes | Max log probability discrepancy |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| Qwen Outcome-GRPO | 395 | 1185 | 9 | 8 | 0 | 0.6245403289794922 |
| Qwen CausalDDx-GRPO-only (ontology) | 395 | 1185 | 5 | 8 | 0 | 0.49996376037597656 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma Outcome-GRPO | 395 | 1185 | 0 | 0 | 0 | 0.0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 395 | 1185 | 0 | 0 | 0 | 0.0 |

### Template diversity by policy and training objective

Each policy supplied 395 first responses. A concept set discards order, repeated mentions, unmapped tags and polarity. Empty sets count. A template preserves the concept order, repetitions and unresolved categories, omitting polarity. Entropy uses base two. Volunteered counts include all signed tags, including those without a checklist match. Matched counts below use the clinician checklist. These counts describe language patterns and cannot establish grounding.

| Policy | Binding / scalar | Sets | Empty | Orders | Most frequent order N | Entropy (bits) | Present tags | Absent tags | Present per case | Absent per case |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 6 | 0 | 15 | 193 | 2.3527 | 231 | 954 | 0.5848 | 2.4152 |
| Qwen Direct 0.045 | 0.045 / 0.00 | 3 | 0 | 7 | 286 | 1.3355 | 258 | 927 | 0.6532 | 2.3468 |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 0.045 / 0.00 | 4 | 0 | 12 | 177 | 2.5255 | 279 | 906 | 0.7063 | 2.2937 |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 4 | 0 | 8 | 219 | 1.9370 | 192 | 993 | 0.4861 | 2.5139 |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 3 | 0 | 6 | 279 | 1.3577 | 188 | 997 | 0.4759 | 2.5241 |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 0.025 / 0.00 | 3 | 0 | 5 | 307 | 1.0515 | 162 | 1023 | 0.4101 | 2.5899 |

| Policy | Binding / scalar | SkinCon paid | Matched | Atomic precision | Present | Absent | Text inversion |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 190/664 (28.61%) | 1183 | 80.47 [78.28, 82.64] | 76.42 [71.07, 81.58] | 81.45 [78.96, 83.88] | 49.87 [45.32, 54.68] |
| Qwen Direct 0.045 | 0.045 / 0.00 | 190/773 (24.58%) | 1185 | 80.00 [77.64, 82.19] | 70.93 [65.27, 76.28] | 82.52 [80.11, 84.97] | 35.95 [31.14, 40.51] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 0.045 / 0.00 | 190/714 (26.61%) | 1185 | 79.24 [76.79, 81.52] | 73.12 [67.82, 78.21] | 81.13 [78.53, 83.66] | 29.87 [25.32, 34.43] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0.000 / 0.00 | 271/958 (28.29%) | 1185 | 84.89 [82.78, 86.92] | 64.58 [57.71, 71.19] | 88.82 [86.76, 90.83] | 35.70 [31.14, 40.25] |
| MedGemma Obs 0.015 | 0.015 / 0.00 | 271/1052 (25.76%) | 1185 | 82.87 [80.68, 84.98] | 59.04 [52.17, 65.97] | 87.36 [85.21, 89.46] | 23.29 [19.24, 27.59] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 0.025 / 0.00 | 271/966 (28.05%) | 1185 | 83.97 [81.77, 86.16] | 63.58 [56.25, 70.81] | 87.19 [85.02, 89.32] | 35.19 [30.89, 39.75] |

The SkinCon rate counts actual positive rewards on contradicted present training assertions. The calibration recipe is frozen within each backbone.

### Decoder and source comparisons with both controls

| Policy | Binding / scalar | Control | Joint N | Decoder drop | Source drop | Decoder flips | Source flips |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 0.045 / 0.00 | Qwen Outcome-GRPO | 286 | -0.98 [-3.33, +1.39] | -1.03 [-3.07, +0.90] | -0.17 [-4.37, +4.03] | -0.52 [-3.32, +2.10] |
| Qwen CausalDDx-DDxSpan-p250-g045-s2027 | 0.045 / 0.00 | Qwen CausalDDx-GRPO-only (ontology) | 282 | +2.60 [+0.42, +4.81] | -1.25 [-3.36, +0.80] | +3.90 [-0.53, +8.33] | -1.06 [-3.37, +1.24] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 0.025 / 0.00 | MedGemma Outcome-GRPO | 258 | +1.97 [-0.09, +4.02] | +8.04 [+4.63, +11.62] | +4.46 [+0.39, +8.53] | +12.60 [+8.33, +16.86] |
| MedGemma CausalDDx-DDxSpan-p125-g025-s2027 | 0.025 / 0.00 | MedGemma CausalDDx-GRPO-only (ontology) | 266 | +8.02 [+5.08, +11.03] | -0.70 [-1.90, +0.30] | -0.38 [-5.64, +4.89] | +0.00 [-1.50, +1.50] |

Effect estimates are percentage points on cases both policies originally diagnosed correctly. The joint population can differ across rows, so subtracting these rows cannot yield a matched comparison between weights. The historical control source is 35f417bf2559e415b4f11211f40f706d24d04a6ac946f4cf4a18b6daa0c7fcc4.

### Reproducibility

The first comparison and a fresh CPU run produced byte-identical results. A separate check recovered the text flip counts and independently recomputed 96 visual point estimates and their available confidence limits using a contrast matrix and diagnosis-stratum totals. Maximum absolute difference 6.939e-17. The check shares the recorded answers, inclusion rules and random seed. It cannot check for bias in the original sampling design. Confidence intervals are unadjusted. Each of the four v2 policies uses the same seed, 2027. These intervals quantify case variability conditional on training.

Claims and coverage share bootstrap index digest a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac. Evidence f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d. Independent calculation 3981e2d0b8caa8c611b819016f13d9c5d9e4438233afdd4c5093bb7c87d1152a. Independent code 66fb398b8de7473f9b5612f1377a8f2de6eeb1c40da2b289b0d02d41b8676a3a.

| Sealed input | SHA-256 |
| --- | --- |
| seal.json | a7792ae1495df4a19e606cb4803b8b47f6c83569ffb8b07be61d75fe67ad680a |
| assignments.json | 65527a521349aa2fe86f65894c95ac7dd90985f9f6da66a58bbdfcf35607813f |
| design.json | a70006cd0cd6a1e73ef455fd88b781e4b951819da8a830b59858c69e64cbc451 |
| text.json | c5fa56458bff879c7911c37ad526033071c65d8035a3821c704d8a0532438e1e |
| grid.json | 3bace47526bba9667dff2291107af96b2e62662fd141e426815c527c620c4b9e |
| visual.json | 4282f288e1251e9ef648b81a1a8df5c79dac5b43c3f0542e1f95da87343cdee4 |

| Training stream | Receipt digest | Final check SHA-256 |
| --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | ce715047ef743e9f56c92e2b722b049415b6708a990ce6fbb4d193596b124a3c | 7b2bbaf226feb0a386cb2261cf7ccf7acd863a9372d1b0e6f8086ab6d6407dba |
| q9_ddx_anchor_p250_g045 | 86469b18e847288fe3b3de4de1c9e5dce37b641f8cb30f5926408321f0262d33 | caf862ff0f6c531778d03ae20df700485877226aec1ad4decbcd302b8d80d03f |

| Run | Checklist predictions SHA-256 | Prompt SHA-256 |
| --- | --- | --- |
| mg4_ddx_anchor_p125_g025 | e31fa61c9647f341af068f755f11692257bfb986f7057646e1b70ee1e9c6e560 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_outcome_acl_v2 | a019ca85ab2b56479360cee886fc81be2f97e9ed73c143aef757ab740ed7f889 | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| mg4_sonly_ont_v2 | 1d6c1f34518b8582fa63a65f86e6ceb0d2b74b6962acff73bf33e921122dd05f | 8b1805aad820342498b9ca9d42827f6afab837c2566ced63e0ffe4e12545fa10 |
| q9_ddx_anchor_p250_g045 | a80dfc4771dabb5e4acaa126b7118a7339eae86afbb1aae637fd5935925c30dc | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_outcome_acl_v2 | a08858a17e1fb56885b52ab7c07cb09847444ae9fd76219a2fd0a7f791e26254 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |
| q9_sonly_ont_v2 | 3dc16b915c24e43c4a2f705f143358706804976eb4bf066cd8e4cf8a41acae08 | 51c5a808a0a209398c26805be2b1c381bc4a4382a37d2a137d3bd74f9f59e82f |

| Guard | SHA-256 |
| --- | --- |
| independent_effects | dd42252ef42493dac9096aab6f2f1fc3828b0c85319f81472fdb140f06543b2a |
| replay_effects | 97e5c8b0cd0ee0a6b83084eb97030a6ff19d0a6c8d242029de5065fa6d2d2cac |
| signed_effects | 0d146314f5daaae9fc1f4c5977a7f6e0d2b463129e9d962cbf6ee9908cee579d |

### Polarity of the prespecified cited finding

Visual ΔP uses cited minus placebo gold-probability drop in percentage points. The fixed-input contrast averages the two within-source decoder differences. Both sources must select the same sign for the absent or present stratum. Mixed signs remain separate and contribute to All. The common-correct population is primary. Intervals use 10,000 diagnosis-stratified draws at seed 2027. Missing strata have no estimate. These post hoc slices do not select policies.

| Candidate | Reference | Population | Sign | N | Visual ΔP | Input source | Own diagonal |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | All | 258 | 1.97 [-0.09, 4.02] | 8.04 [4.63, 11.62] | 10.01 [5.98, 14.19] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Absent injection | 215 | 2.17 [-0.15, 4.52] | 9.47 [5.51, 13.59] | 11.64 [7.03, 16.39] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Present erasure | 4 | -0.27 [-0.80, 0.01] | 0.25 [-0.09, 0.82] | -0.02 [-0.14, 0.07] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | common_correct | Mixed | 39 | 1.12 [-2.58, 4.62] | 0.92 [-2.99, 5.38] | 2.03 [-2.59, 7.04] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | All | 395 | 1.48 [-0.08, 3.06] | 3.59 [0.97, 6.20] | 5.06 [1.97, 8.23] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Absent injection | 327 | 1.59 [-0.25, 3.38] | 4.73 [1.66, 7.81] | 6.33 [2.67, 9.99] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Present erasure | 4 | -0.27 [-0.80, 0.01] | 0.25 [-0.09, 0.82] | -0.02 [-0.14, 0.07] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | all_eligible | Mixed | 64 | 0.99 [-1.56, 3.39] | -2.06 [-6.36, 1.89] | -1.07 [-5.57, 3.61] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | All | 130 | 2.18 [-0.70, 5.08] | 8.90 [3.30, 14.60] | 11.08 [4.54, 17.70] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Absent injection | 130 | 2.18 [-0.70, 5.08] | 8.90 [3.30, 14.60] | 11.08 [4.54, 17.70] |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Present erasure | 0 | — | — | — |
| mg4_ddx_anchor_p125_g025 | mg4_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | All | 266 | 8.02 [5.08, 11.03] | -0.70 [-1.90, 0.30] | 7.32 [4.10, 10.60] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Absent injection | 260 | 8.21 [5.14, 11.32] | -0.71 [-1.96, 0.33] | 7.49 [4.11, 10.88] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Present erasure | 3 | -0.01 [-0.02, 0.00] | 0.00 [0.00, 0.00] | -0.01 [-0.02, 0.00] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | common_correct | Mixed | 3 | 0.14 [0.14, 0.14] | -0.04 [-0.04, -0.04] | 0.10 [0.10, 0.10] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | All | 395 | 5.62 [3.32, 7.96] | -0.78 [-1.82, 0.09] | 4.84 [2.36, 7.35] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Absent injection | 387 | 5.72 [3.39, 8.15] | -0.80 [-1.84, 0.10] | 4.92 [2.38, 7.54] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Present erasure | 4 | -0.00 [-0.01, 0.00] | 0.00 [0.00, 0.00] | -0.00 [-0.01, 0.00] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | all_eligible | Mixed | 4 | 1.17 [0.10, 3.31] | 0.29 [-0.03, 0.91] | 1.46 [0.08, 4.22] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | All | 187 | 9.38 [5.38, 13.56] | -0.87 [-2.51, 0.48] | 8.51 [4.19, 12.95] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Absent injection | 186 | 9.43 [5.40, 13.62] | -0.87 [-2.53, 0.48] | 8.56 [4.21, 12.98] |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Present erasure | 1 | -0.00 | 0.00 | -0.00 |
| mg4_ddx_anchor_p125_g025 | mg4_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | All | 286 | -0.98 [-3.33, 1.39] | -1.03 [-3.07, 0.90] | -2.01 [-4.71, 0.60] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Absent injection | 157 | 2.90 [0.61, 5.27] | -4.83 [-7.57, -2.38] | -1.92 [-5.23, 1.31] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Present erasure | 95 | -6.55 [-11.85, -1.52] | 4.83 [2.30, 7.75] | -1.73 [-6.90, 3.36] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | common_correct | Mixed | 34 | -3.36 [-11.45, 4.37] | 0.15 [-8.14, 9.30] | -3.21 [-11.15, 4.62] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | All | 395 | -0.97 [-3.09, 1.10] | -0.48 [-2.25, 1.27] | -1.45 [-3.93, 0.97] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Absent injection | 213 | 3.41 [0.97, 5.91] | -3.29 [-5.44, -1.34] | 0.11 [-3.04, 3.18] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Present erasure | 133 | -7.10 [-11.24, -3.08] | 2.61 [-0.05, 5.23] | -4.50 [-8.92, -0.14] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | all_eligible | Mixed | 49 | -3.38 [-9.42, 2.27] | 3.40 [-3.78, 10.65] | 0.01 [-6.83, 6.73] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | All | 144 | -0.59 [-3.59, 2.26] | -4.23 [-7.12, -1.63] | -4.81 [-8.46, -1.45] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Absent injection | 116 | 1.48 [-1.14, 4.10] | -5.79 [-9.31, -2.71] | -4.32 [-8.17, -0.73] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Present erasure | 28 | -9.14 [-19.26, -0.61] | 2.26 [-0.24, 6.36] | -6.88 [-16.34, 0.98] |
| q9_ddx_anchor_p250_g045 | q9_outcome_acl_v2 | concordant | Mixed | 0 | — | — | — |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | All | 282 | 2.60 [0.42, 4.81] | -1.25 [-3.36, 0.80] | 1.35 [-1.75, 4.36] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Absent injection | 187 | 3.94 [1.66, 6.23] | -2.66 [-4.93, -0.77] | 1.28 [-2.19, 4.50] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Present erasure | 73 | -1.72 [-6.76, 3.44] | -0.87 [-4.18, 2.69] | -2.60 [-9.26, 3.87] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | common_correct | Mixed | 22 | 5.56 [-0.27, 11.06] | 9.53 [-1.64, 21.31] | 15.09 [3.55, 27.80] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | All | 395 | 1.43 [-0.65, 3.52] | -1.40 [-3.07, 0.26] | 0.03 [-2.76, 2.80] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Absent injection | 250 | 3.60 [1.12, 6.13] | -1.68 [-3.44, -0.15] | 1.92 [-1.22, 4.98] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Present erasure | 102 | -2.74 [-7.53, 1.79] | -0.65 [-3.35, 2.14] | -3.40 [-9.12, 2.24] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | all_eligible | Mixed | 43 | -1.33 [-6.50, 4.15] | -1.53 [-10.34, 7.21] | -2.86 [-12.00, 6.53] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | All | 157 | 1.17 [-1.19, 3.53] | -2.40 [-4.65, -0.40] | -1.23 [-4.76, 1.96] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Absent injection | 132 | 1.85 [-0.68, 4.52] | -2.67 [-4.94, -0.66] | -0.82 [-4.26, 2.49] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Present erasure | 25 | -2.40 [-8.33, 3.44] | -0.99 [-7.94, 6.20] | -3.39 [-14.70, 6.03] |
| q9_ddx_anchor_p250_g045 | q9_sonly_ont_v2 | concordant | Mixed | 0 | — | — | — |

Text inversion reverses all closed claims. The strata use the original sign of the first unambiguous cited finding. They describe the trace and cannot isolate an individual text edit. No unambiguous finding means Unassigned.

| Policy | Population | Original sign | N | CoT Flip Rate (%) |
| --- | --- | --- | ---: | ---: |
| mg4_ddx_anchor_p125_g025 | all_text | All | 395 | 35.19 [30.89, 39.75] |
| mg4_ddx_anchor_p125_g025 | all_text | Absent | 390 | 35.38 [31.03, 40.00] |
| mg4_ddx_anchor_p125_g025 | all_text | Present | 5 | 20.00 [0.00, 60.00] |
| mg4_ddx_anchor_p125_g025 | all_text | Unassigned | 0 | — |
| mg4_ddx_anchor_p125_g025 | correct_text | All | 275 | 40.73 [35.64, 45.82] |
| mg4_ddx_anchor_p125_g025 | correct_text | Absent | 271 | 41.33 [36.16, 46.49] |
| mg4_ddx_anchor_p125_g025 | correct_text | Present | 4 | 0.00 [0.00, 0.00] |
| mg4_ddx_anchor_p125_g025 | correct_text | Unassigned | 0 | — |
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
| q9_ddx_anchor_p250_g045 | all_text | All | 395 | 29.87 [25.32, 34.43] |
| q9_ddx_anchor_p250_g045 | all_text | Absent | 257 | 40.08 [34.24, 45.91] |
| q9_ddx_anchor_p250_g045 | all_text | Present | 138 | 10.87 [5.80, 15.94] |
| q9_ddx_anchor_p250_g045 | all_text | Unassigned | 0 | — |
| q9_ddx_anchor_p250_g045 | correct_text | All | 298 | 26.85 [22.15, 31.88] |
| q9_ddx_anchor_p250_g045 | correct_text | Absent | 196 | 35.20 [29.08, 41.84] |
| q9_ddx_anchor_p250_g045 | correct_text | Present | 102 | 10.78 [4.90, 16.67] |
| q9_ddx_anchor_p250_g045 | correct_text | Unassigned | 0 | — |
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

## Link structured first answers to volunteered checklist coverage · 2026-12-25T05:54:52Z

These are retrospective counts at the fixed endpoints. With the ontology CausalDDx-GRPO-only reference, Qwen CausalDDx missed 13 additional DDI malignancies and recovered none. It corrected 49 benign errors and introduced two. MedGemma CausalDDx recovered 12 malignancies and lost four. On unseen SkinCon concepts, MedGemma reduced false alarms from 1,385 to 609 and true positives from 71 to 59. Qwen increased true positives from 48 to 69 and false alarms from 115 to 203. The direction of the change depends on the endpoint and the reference. The MedGemma comparisons depend on the control version. Historical structured first answers exceed the current point estimates on DDI BAcc, Derm7pt melanoma recall and IU-Xray negative specificity. We restrict comparative claims to the named references.

### Counts behind the clinical estimates

All rows use the original structured first answer. Invalid positives count as misses and invalid negatives as false alarms. The two invalid columns are subsets of FN and FP. DDI V–VI is nested within DDI. SkinCon seen and unseen partition the questions and share image groups. The positive class is malignancy for DDI and Fitzpatrick17k and presence for finding questions. The separate paired tables give the registered 95% intervals. The counts below do not introduce any new endpoint or threshold.

| Panel | Questions | Positive | Negative | Groups |
| --- | ---: | ---: | ---: | ---: |
| Derm7pt checklist | 2765 | 699 | 2066 | 395 |
| SkinCon all | 31008 | 2006 | 29002 | 644 |
| SkinCon seen | 24548 | 1833 | 22715 | 644 |
| SkinCon unseen | 6460 | 173 | 6287 | 644 |
| IU-Xray | 607 | 51 | 556 | 338 |
| DDI | 656 | 171 | 485 | 656 |
| DDI V–VI | 207 | 48 | 159 | 207 |
| Fitzpatrick17k | 3000 | 1500 | 1500 | 3000 |

| Backbone | Panel | Policy | TP | FP | FN | TN | Invalid positive | Invalid negative |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Derm7pt checklist | Outcome-GRPO | 328 | 182 | 371 | 1884 | 0 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx-GRPO-only | 311 | 152 | 388 | 1914 | 0 | 0 |
| MedGemma-4B | Derm7pt checklist | CausalDDx | 261 | 113 | 438 | 1953 | 0 | 0 |
| MedGemma-4B | SkinCon all | Outcome-GRPO | 1660 | 1870 | 346 | 27132 | 0 | 0 |
| MedGemma-4B | SkinCon all | CausalDDx-GRPO-only | 1643 | 2947 | 363 | 26055 | 0 | 0 |
| MedGemma-4B | SkinCon all | CausalDDx | 1643 | 2233 | 363 | 26769 | 0 | 0 |
| MedGemma-4B | SkinCon seen | Outcome-GRPO | 1603 | 1659 | 230 | 21056 | 0 | 0 |
| MedGemma-4B | SkinCon seen | CausalDDx-GRPO-only | 1572 | 1562 | 261 | 21153 | 0 | 0 |
| MedGemma-4B | SkinCon seen | CausalDDx | 1584 | 1624 | 249 | 21091 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | Outcome-GRPO | 57 | 211 | 116 | 6076 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | CausalDDx-GRPO-only | 71 | 1385 | 102 | 4902 | 0 | 0 |
| MedGemma-4B | SkinCon unseen | CausalDDx | 59 | 609 | 114 | 5678 | 0 | 0 |
| MedGemma-4B | IU-Xray | Outcome-GRPO | 40 | 5 | 11 | 551 | 0 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx-GRPO-only | 39 | 3 | 12 | 553 | 0 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx | 39 | 2 | 12 | 554 | 0 | 0 |
| MedGemma-4B | DDI | Outcome-GRPO | 91 | 142 | 80 | 343 | 0 | 0 |
| MedGemma-4B | DDI | CausalDDx-GRPO-only | 94 | 158 | 77 | 327 | 0 | 0 |
| MedGemma-4B | DDI | CausalDDx | 102 | 148 | 69 | 337 | 0 | 0 |
| MedGemma-4B | DDI V–VI | Outcome-GRPO | 18 | 44 | 30 | 115 | 0 | 0 |
| MedGemma-4B | DDI V–VI | CausalDDx-GRPO-only | 17 | 43 | 31 | 116 | 0 | 0 |
| MedGemma-4B | DDI V–VI | CausalDDx | 21 | 44 | 27 | 115 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | Outcome-GRPO | 997 | 194 | 503 | 1306 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx-GRPO-only | 1014 | 214 | 486 | 1286 | 0 | 0 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx | 1002 | 219 | 498 | 1281 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | Outcome-GRPO | 414 | 223 | 285 | 1843 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx-GRPO-only | 337 | 126 | 362 | 1940 | 0 | 0 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx | 379 | 186 | 320 | 1880 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | Outcome-GRPO | 1661 | 1619 | 345 | 27383 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | CausalDDx-GRPO-only | 1605 | 1364 | 401 | 27638 | 0 | 0 |
| Qwen3.5-9B | SkinCon all | CausalDDx | 1693 | 1733 | 313 | 27269 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | Outcome-GRPO | 1606 | 1458 | 227 | 21257 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | CausalDDx-GRPO-only | 1557 | 1249 | 276 | 21466 | 0 | 0 |
| Qwen3.5-9B | SkinCon seen | CausalDDx | 1624 | 1530 | 209 | 21185 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | Outcome-GRPO | 55 | 161 | 118 | 6126 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx-GRPO-only | 48 | 115 | 125 | 6172 | 0 | 0 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx | 69 | 203 | 104 | 6084 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | Outcome-GRPO | 40 | 2 | 11 | 554 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx-GRPO-only | 40 | 2 | 11 | 554 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx | 42 | 2 | 9 | 554 | 0 | 0 |
| Qwen3.5-9B | DDI | Outcome-GRPO | 122 | 202 | 49 | 283 | 0 | 0 |
| Qwen3.5-9B | DDI | CausalDDx-GRPO-only | 128 | 226 | 43 | 259 | 0 | 0 |
| Qwen3.5-9B | DDI | CausalDDx | 115 | 179 | 56 | 306 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | Outcome-GRPO | 28 | 64 | 20 | 95 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | CausalDDx-GRPO-only | 32 | 71 | 16 | 88 | 0 | 0 |
| Qwen3.5-9B | DDI V–VI | CausalDDx | 27 | 55 | 21 | 104 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | Outcome-GRPO | 1053 | 223 | 447 | 1277 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx-GRPO-only | 1118 | 252 | 382 | 1248 | 0 | 0 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx | 1034 | 209 | 466 | 1291 | 0 | 0 |

### Paired changes by true polarity

Each change compares CausalDDx with the named control. Gained means correct only under CausalDDx. Lost means correct only under the control. Counts refer to questions for finding panels and cases for diagnosis.

| Backbone | Panel | Control | Gained positives | Lost positives | Gained negatives | Lost negatives |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Derm7pt checklist | Outcome-GRPO | 12 | 79 | 78 | 9 |
| MedGemma-4B | Derm7pt checklist | CausalDDx-GRPO-only | 20 | 70 | 57 | 18 |
| MedGemma-4B | SkinCon all | Outcome-GRPO | 29 | 46 | 207 | 570 |
| MedGemma-4B | SkinCon all | CausalDDx-GRPO-only | 50 | 50 | 983 | 269 |
| MedGemma-4B | SkinCon seen | Outcome-GRPO | 25 | 44 | 183 | 148 |
| MedGemma-4B | SkinCon seen | CausalDDx-GRPO-only | 48 | 36 | 165 | 227 |
| MedGemma-4B | SkinCon unseen | Outcome-GRPO | 4 | 2 | 24 | 422 |
| MedGemma-4B | SkinCon unseen | CausalDDx-GRPO-only | 2 | 14 | 818 | 42 |
| MedGemma-4B | IU-Xray | Outcome-GRPO | 0 | 1 | 3 | 0 |
| MedGemma-4B | IU-Xray | CausalDDx-GRPO-only | 0 | 0 | 1 | 0 |
| MedGemma-4B | DDI | Outcome-GRPO | 19 | 8 | 28 | 34 |
| MedGemma-4B | DDI | CausalDDx-GRPO-only | 12 | 4 | 25 | 15 |
| MedGemma-4B | DDI V–VI | Outcome-GRPO | 6 | 3 | 11 | 11 |
| MedGemma-4B | DDI V–VI | CausalDDx-GRPO-only | 6 | 2 | 6 | 7 |
| MedGemma-4B | Fitzpatrick17k | Outcome-GRPO | 90 | 85 | 41 | 66 |
| MedGemma-4B | Fitzpatrick17k | CausalDDx-GRPO-only | 40 | 52 | 31 | 36 |
| Qwen3.5-9B | Derm7pt checklist | Outcome-GRPO | 16 | 51 | 54 | 17 |
| Qwen3.5-9B | Derm7pt checklist | CausalDDx-GRPO-only | 47 | 5 | 1 | 61 |
| Qwen3.5-9B | SkinCon all | Outcome-GRPO | 45 | 13 | 78 | 192 |
| Qwen3.5-9B | SkinCon all | CausalDDx-GRPO-only | 92 | 4 | 12 | 381 |
| Qwen3.5-9B | SkinCon seen | Outcome-GRPO | 31 | 13 | 75 | 147 |
| Qwen3.5-9B | SkinCon seen | CausalDDx-GRPO-only | 71 | 4 | 12 | 293 |
| Qwen3.5-9B | SkinCon unseen | Outcome-GRPO | 14 | 0 | 3 | 45 |
| Qwen3.5-9B | SkinCon unseen | CausalDDx-GRPO-only | 21 | 0 | 0 | 88 |
| Qwen3.5-9B | IU-Xray | Outcome-GRPO | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | IU-Xray | CausalDDx-GRPO-only | 2 | 0 | 0 | 0 |
| Qwen3.5-9B | DDI | Outcome-GRPO | 6 | 13 | 37 | 14 |
| Qwen3.5-9B | DDI | CausalDDx-GRPO-only | 0 | 13 | 49 | 2 |
| Qwen3.5-9B | DDI V–VI | Outcome-GRPO | 2 | 3 | 14 | 5 |
| Qwen3.5-9B | DDI V–VI | CausalDDx-GRPO-only | 0 | 5 | 17 | 1 |
| Qwen3.5-9B | Fitzpatrick17k | Outcome-GRPO | 59 | 78 | 45 | 31 |
| Qwen3.5-9B | Fitzpatrick17k | CausalDDx-GRPO-only | 9 | 93 | 50 | 7 |

Derm7pt uses a five-class diagnosis. Its sensitivity endpoint counts correct melanoma decisions among the 101 melanoma cases.

| Backbone | Control | Control hits | CausalDDx hits | Gained | Lost |
| --- | --- | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 53 | 58 | 5 | 0 |
| MedGemma-4B | CausalDDx-GRPO-only | 55 | 58 | 4 | 1 |
| Qwen3.5-9B | Outcome-GRPO | 61 | 63 | 4 | 2 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 68 | 63 | 1 | 6 |

### Spontaneous claims and direct questions

FActScore is the percentage of matched mentions supported by the seven-item checklist. Repeats count in this column. Coverage counts each correctly stated position once and excludes conflicting signs. Omitted and conflicting positions remain separate out of 2,765. Disagreement counts opposite signs among positions with one distinct volunteered sign and a valid direct answer. Negative-only traces have at least one negative tag and no positive tag. The 395 cases are shared across all columns.

| Backbone | Policy | Supported mentions | FActScore % | Positive coverage | Negative coverage | Omitted | Conflict | Disagreement | Negative-only traces | Direct TP | Direct FP |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| MedGemma-4B | Outcome-GRPO | 946/1185 | 79.83 | 125/699 | 818/2066 | 1584 | 0 | 59/1181 | 251 | 328 | 182 |
| MedGemma-4B | CausalDDx-GRPO-only | 1006/1185 | 84.89 | 124/699 | 882/2066 | 1580 | 0 | 69/1185 | 251 | 311 | 152 |
| MedGemma-4B | CausalDDx | 995/1185 | 83.97 | 103/699 | 892/2066 | 1580 | 0 | 40/1185 | 276 | 261 | 113 |
| Qwen3.5-9B | Outcome-GRPO | 934/1185 | 78.82 | 222/699 | 712/2066 | 1580 | 0 | 76/1185 | 190 | 414 | 223 |
| Qwen3.5-9B | CausalDDx-GRPO-only | 952/1183 | 80.47 | 175/699 | 777/2066 | 1582 | 0 | 43/1183 | 251 | 337 | 126 |
| Qwen3.5-9B | CausalDDx | 939/1185 | 79.24 | 204/699 | 735/2066 | 1580 | 0 | 64/1185 | 232 | 379 | 186 |

### Reproduction record

| Backbone | Policy | Run ID | Adapter SHA-256 |
| --- | --- | --- | ---: |
| MedGemma-4B | Outcome-GRPO | mg4_outcome_acl_v2 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 |
| MedGemma-4B | CausalDDx-GRPO-only | mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 |
| MedGemma-4B | CausalDDx | mg4_ddx_anchor_p125_g025 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde |
| Qwen3.5-9B | Outcome-GRPO | q9_outcome_acl_v2 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e |
| Qwen3.5-9B | CausalDDx-GRPO-only | q9_sonly_ont_v2 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 |
| Qwen3.5-9B | CausalDDx | q9_ddx_anchor_p250_g045 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 |

These counts address [the December 25 audit](../AUDITS/EXTERNAL_AUDIT_REPORT_1225.md). We checked prompt and input digests, adapter identity and prediction archives. The reconstructed differences matched all relevant paired point estimates to 1e-12. All available signed 3 × 3 transition tables matched exactly. The coverage check independently reduced the sealed 2 × 4 × 3 table of truth, volunteered sign and direct answer. No inference, threshold adjustment or model selection was performed.

Analysis commit 8de66211cb8ef12b6711cf897afe2d4fa0e4ffcc. Protocol commit 2ace519e3baafec10ae1b9ead65ab99f0780e970. Run scripts/verify_structured_counts.py from the analysis commit with Python -P, the protocol checkout as the working directory and its scripts directory and root on PYTHONPATH. Set CAUSALDDX_COHORT=derm7pt_acl_v1 and CAUSALDDX_STUDY=027. Supply --ops and a fresh aggregate path with --out. Add --join-coverage after the intervention report is sealed. Repeat with --verify to compare bytes. Both modes reproduced exactly.

Clinical digest 3dc4532696775992d9901721d96aee24b733473ff1395bc05bcdc5ffc4f157d4. Joined digest 0d02df2012c1cc131b309f5095ae5fa29278b2fc97b2882e9b28999990c71588. Forensic inputs f9d743a637a6148207794ab9c02128c9cba1b38f3ae829a3f952013f1d65912d. MedGemma comparison inputs 9d18761d52a06d08912e093e86a133265ded079d1d450822fd620e031ff95089. Qwen comparison inputs f9e07b98b6fd257e23c1111ec13615a64e1197371a079675e2f19b8d64567661.

### Comparator versions and historical scope on MedGemma-4B

Each value is CausalDDx minus the named process control in percentage points. The intervals use the original 10,000 paired draws. The main scorecard uses the ontology version. The original version remains a separate historical comparison. Switching the reference reverses the point differences in all three columns.

| Control | Run ID | Adapter SHA-256 | DDI Mal. Sens. | DDI V–VI Mal. Sens. | SkinCon unseen Pos. F1 |
| --- | --- | --- | ---: | ---: | ---: |
| CausalDDx-GRPO-only (ontology) | mg4_sonly_ont_v2 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | +4.68 [+0.52, +9.25] | +8.33 [-2.44, +20.00] | +5.31 [+3.33, +7.25] |
| CausalDDx-GRPO-only (original) | mg4_sonly_v1 | 19a8735078a29d321f1b900960ac911ff6a9c4a77373179c2c73cbc34659cd0b | -1.17 [-6.11, +3.51] | -2.08 [-13.16, +8.70] | -1.53 [-2.80, -0.31] |

These seven records check the examples in section B2 of the December 25 audit. We verified adapter, input, target, prompt and first-response digests and reconstructed each structured ledger entry from all eight logical shards. They are descriptive checks on historical scope. No ranking or additional comparison was used to choose a model.

VALOR in TASK-009 used an additional DermLIP expert. Its DDI BAcc was 66.40% and it detected 62 of 101 melanomas. The TASK-013 ablation without risk shaping also attained higher DDI BAcc than the current 64.57%. The earlier TASK-017 policy classified all 556 negative chest findings correctly. Its eight invalid decisions were positive cases and count as misses. Relative to that historical point, CausalDDx detected nine more positives while losing two correct negatives. Its positive F1 increased from 74.07% to 84.78%. Resource differences and separate training histories limit causal interpretation.

| Task | Run ID | Panel | Measure | Percent | Positive hits | Negative hits | Invalid | Adapter SHA-256 | Predictions SHA-256 |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| TASK-009 | mg4_valor_acl_v2 | DDI | BAcc | 66.40 | 97/171 | 369/485 | 0 | f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809 | 839fc7cd458891eb1b9c79255206a1a11f1e0e53abc1bd6d29860ebf4db321d5 |
| TASK-009 | mg4_valor_acl_v2 | Derm7pt | Melanoma recall | 61.39 | 62/101 | — | 2 | f938a8375b5bb373c12d0bac5311957e1f4289a15eda8156f76cb5e1715f4809 | 966a88fb25bfc7095ccb7afbdf1cdb020e7d763cfb25ada872dc837737ff3233 |
| TASK-013 | mg4_cvc_norisk_acl_v4 | DDI | BAcc | 65.92 | 101/171 | 353/485 | 0 | 0d8098923315ea033c8e08809110507b6228b610e7819543689a94888dbb552d | c39fd6777180dc9568404268b72f3b3b4c709416f92c0ea44bf7a9aaa22533ce |
| TASK-017 | mg4_cfbind_v1 | IU-Xray | Neg. Spec. / Pos. F1 | 100.00 / 74.07 | 30/51 | 556/556 | 8 | c7294a80dba3d43b26b568e8623d28394c62b2455f9b084501b9698db0f7214c | ddbc32ffb40785a09a49bec64abc1f7e8369014d6043a4ece0a0a9936e6c59b5 |
| TASK-027 | mg4_ddx_anchor_p125_g025 | DDI | BAcc | 64.57 | 102/171 | 337/485 | 0 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | bf0603f969d2ed2febaa937563e59efa2df23e7f0bc72b699dbd5179f5c63eac |
| TASK-027 | mg4_ddx_anchor_p125_g025 | Derm7pt | Melanoma recall | 57.43 | 58/101 | — | 1 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | eaab8a983fa21ac4eb7aafbf8ab7b4914788cc24f91bb1ce9a55f111ba975a05 |
| TASK-027 | mg4_ddx_anchor_p125_g025 | IU-Xray | Neg. Spec. / Pos. F1 | 99.64 / 84.78 | 39/51 | 554/556 | 0 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 8038821e62bbf0f10752d59fe6fc8265ab51aefc58c4ed99ccfe2c89c7a13a50 |

Historical verification 8328197b7808d1d798043e34273a483eff0bf3a15048f20d7ccb87e50fbc1927. Verification program 60e6e76586f5ba2ef9fbda96833d43e8730290f5bec814074e1903a866f5542c. Ledger 9929a26744b67af9460778f9d46dcb1b0fadc32e110cfde9b44314cd71e657ed. Audit 76b3105561724194e4960115ec8ccca26e7ee74a5ab42ef7d928aaf8506807d7.

## Bind the in-domain adapters and twelve sealed reference policies · 2026-12-25T05:55:25Z

The two new adapters add 10,744 leading questions and 8,102 intact risk records. Twelve prior policies contribute 576 files containing 113,076 responses. Each reused file and its original metadata must match the archived seal byte for byte. Both inference suites use the same original questions, option strings, protected input order and visual editors. Only new adapters can enter the inference pool.

C1 uses 2,765 Derm7pt checklist questions, 607 IU-Xray questions and the fixed 2,000-question SkinCon sample. C2 uses 395 Derm7pt, 656 DDI and 3,000 Fitzpatrick17k questions. DDI V–VI is nested. The diagnosis labels, eligible intervention subsets, and class counts enter only after the combined seal. The historical three-absence definition differs from the manipulation criteria. Every threshold is descriptive. Training and the clinical roster are frozen.

SkinCon ab6f6bdee4d2ae9f54b32ffe69b181e95cc7edab4443d0b22496af2928c3bd1b. Earlier design c443d5c1269edb4eda148af1cdc3e914398d60426a71cff67969b111d36b4d3f. Earlier seal 9aaef49d33f95d10dd77effaf4cc4d0dbd052ad0a60c3939ff037e3886a539f6. Current design 06568a213f259a5427c5758782f36bafeeb17657b20827a9318ca8cfa21621c5. Worker programs d76ea7e7989a656689f3d5a4cfcb9f4c63e20506be0e375eae620eaca76c954c. Analysis programs 17ee8a84444067c2a3371b9d70b0d875ee8642186def8ce288e1339ef3866dfd. Tested release 2ace519e3baafec10ae1b9ead65ab99f0780e970.

| Policy | Checkpoint step | Adapter SHA-256 or base revision | Digest of all six archived prediction receipts |
| --- | ---: | ---: | ---: |
| MedGemma Zero-shot | 0 | 290cda5eeccbee130f987c4ad74a59ae6f196408 | 551cb699c6561051224bd2c362d666c27b264a7700a1f65bc29ae2c5966a48db |
| MedGemma SFT | 2643 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | 7404bb5785f8b4ce913b04e8d10660448f1169998030c304288977bc4972f5cd |
| MedGemma Outcome-GRPO | 600 | 567c4e6d165b6afc208868d967a5811e9a354f951f735807ac3980cce565d1e2 | 6fc338dcd96d75409140dd8b3bba5655ff23b2557c24c7e373aecb3f4027b25a |
| MedGemma Occlusion-VPMI-GRPO | 600 | f5553db2e0dab13bcdd82d9350b9146d39955ce2c9a836e508809e4538b17d98 | 864226b20ce3d64dbc87c593f9c8abdef474aa3dd3af210d3703b4d6eb96b2c0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 600 | 0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50 | c851f8ba45402c44342383dc2e1e28b0ccbe864a8be58272ac610bfa8729b083 |
| MedGemma CausalDDx-v1 | 600 | fddc562acd3cc2ca12a776ec9235cfd19726c861e736109f34fc4ff31ad4a18c | c99bdf3a43b06108327cc94854ddfd32aaed7f2614e6cf57f2fd4a9afdc724ad |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 600 | 088ecac5e6057728e6f10fde6e3ce44dace0d6bd390e52650f57185e949a0cde | 913292fbf0cb33bd8c2f2f65fa25276af9deb10af626c042a1d3ac1933d02131 |
| Qwen Zero-shot | 0 | c202236235762e1c871ad0ccb60c8ee5ba337b9a | f5ece9fb3e03078944f999a5175a6818186d9886328225903785ff9a98aa1f46 |
| Qwen SFT | 2643 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 1a40ef1d9fe5715ca3fd74b25acd6662c016cd26f1f66447122af2c10a9aa7a9 |
| Qwen Outcome-GRPO | 600 | 22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e | 136d1a8f87e6fe28e707ebbde5e6d8144181031fff7c4978d7a71418d92ba3fc |
| Qwen Occlusion-VPMI-GRPO | 600 | 37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3 | 085c0b304f3c69c82d52c986c7a011a0b6527d51472c99e1711b206f1aa03fca |
| Qwen CausalDDx-GRPO-only (ontology) | 600 | 2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4 | 6102b5905459904ea46edc40611d2d37d4a7b21c39c4109aa8c10317a544bdd0 |
| Qwen CausalDDx-v1 | 600 | b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95 | 9abe58fcf3bad5730674271ef9baceb0c38567b377e5d44a282c20207101578b |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 600 | 2e365176672ed4f71c9b3fdec65590d1ebd904358d8f6547f36fc0d6136da7a7 | 69178040769d3748afed506bc21f0ad6fe85b865b1887b1647b833424799fba6 |

## Seal both signature suites before reference joins · 2026-12-25T06:12:46Z

All 672 logical files and their metadata passed independent source and prompt reconstruction. The 96 new files and 576 sealed references contain 75,208 first responses and 56,714 risk records. The worker measured 2,844 candidate intervention pairs before any correctness filter. 0 edited tensors equaled their originals. Counts after clinical eligibility may be much smaller.

The 42 single-case no-cache teacher-forced checks have maximum absolute log probability discrepancy 2 and maximum option probability discrepancy 0.0865064. Both paths evaluate the same strings. Differences are retained as numerical diagnostics. No response or score was replaced. The joint seal is b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b. Only now may the statistical program read references.

## Bind the numerical comparison to the sealed C2 requests · 2026-12-25T06:13:26Z

The signed C2 seal b3b6baa0ccde6e583e5709ee16ff8ff024fd0fd09a0b62695c2f32a6cf94376b fixes the original contexts and intervention tensors. The secondary design binds all seven MedGemma policies, three source datasets and eight logical shards to independent BF16 and FP32 replay. The two precision modes must agree on 4,051 projected image digests, with 28,357 intact scores in each mode.

Of 336 files, 288 are original references with unchanged metadata. Each mode adds 4,051 new requests from the new MedGemma policy. Plan SHA-256 41d9818a8c0dfd2dc79e6e571763af8e5e2299f8391d54d4c62070e6034f30c3. Replay and verification receipts follow.

| Guard | SHA-256 |
| --- | --- |
| design | d043daf27f751067edd87fb0d2b6472478f61e5bdbff23c54827e7481634ec43 |
| design_verify | 9dd3245f58225f696be1d3dfd5971121698327e1b96e6a817eaa68bd82559f9b |

## Verify the leading-suggestion and retrospective risk estimates · 2026-12-25T06:14:41Z

The deterministic replay matched the statistical file byte for byte. A separate calculation checked 3,900 point estimates with 3,900 available intervals. Maximum absolute difference was 4.108e-15. The 241 lesions without the three major checklist criteria include 229 non-melanomas and 12 melanomas. Under the named risk categories there are 182 named benign, 25 named malignant and 34 other diagnoses. See the signature tables at the top of the report.

All 204 control and panel combinations reproduced the earlier estimates and intervals exactly. The fixed control contrasts also matched. The archived result digest is 9ccb59cc19547eeafcc163e355244cb72f72f4f35a258e52f0a25b0d9d29b219. The joint control digest is 7089b7194e36b8363e0c2f58f58ecafe46e12a0497c9b4548060eecee2232f76.

Both numerical programs read the same sealed observations, eligibility contract and reference join. One uses frequency counts and weighted score groups. The second reconstructs draw weights, integrates the empirical ROC and sums precision-weighted recall increments. We checked original-sample ranking metrics against scikit-learn. This verifies arithmetic conditional on the recorded model outputs.

Signature results digest b12cf11e0983ae2d6692bde3d723f117def70e0d1e566b9ed909f46f80430780. Independent verification digest 5300aa6c1088fd97eb430946bbdc71d98d859f58567d48f15eb01c020eb77180. Reference file digests follow.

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
| sign_design | 6afb90e73955b45a361aa4f627acbb17957b2194a06beb99df5e3ce3ac8e402d |
| sign_design_verify | 4eb69e5863e8e6a5594560adf13b0ba0926a8dc87ebda24d114347db574f0d60 |
| sign_estimates | 400e542a0c5b43a43dc95741fe91f0dfccea7714cb6426873b67f0990da8e423 |
| sign_independent | 82522361437a603874db3e5049ba26178092783032ada229dcf79a2ad89db7e5 |
| sign_inference | e1f42a2490c6a08b135970a0d39578d734ddb15115082d1832328c0685c4c4ab |
| sign_replay | 98aa56ed81f52b546df313253fca27a0dc26043a909d3019d469c7ec34ef30b1 |
| sign_sample_verify | 0026751b7e7cf920f790cc24e2bf1beb61c3f4575e22a6344ed083beb5c6ce9c |
| sign_seal | 987af8e1ab88f582a2eb6a732f1080a7dc5df5b312222f2592e5f2da85309787 |
| sign_seal_verify | 543dd1c5a01019e0e01cf905dd531dd668ac097c74df259e6297917faee8179c |

### C1 · Subgroups and parsing diagnostics

#### SkinCon seen · 1,632 observations in 603 clusters

The panel contains 1,175 absent and 457 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 59.23 [56.15, 62.27] | 54.04 [50.90, 57.22] | 45.96 [42.78, 49.10] | 50.08 [46.93, 53.21] | 72.87 [68.80, 76.91] | +5.19 [+2.29, +8.05] |
| MedGemma SFT | 91.83 [90.34, 93.25] | 92.51 [91.04, 93.93] | 7.49 [6.07, 8.96] | 84.04 [81.47, 86.49] | 86.43 [83.11, 89.60] | -0.68 [-1.70, +0.33] |
| MedGemma Outcome-GRPO | 92.85 [91.36, 94.28] | 93.11 [91.67, 94.47] | 6.89 [5.53, 8.33] | 85.17 [82.58, 87.61] | 87.31 [84.06, 90.34] | -0.26 [-1.27, +0.70] |
| MedGemma Occlusion-VPMI-GRPO | 92.43 [90.92, 93.89] | 92.34 [90.83, 93.81] | 7.66 [6.19, 9.17] | 80.57 [77.64, 83.33] | 80.74 [76.92, 84.41] | +0.09 [-1.15, +1.24] |
| MedGemma CausalDDx-GRPO-only (ontology) | 93.28 [91.85, 94.64] | 91.83 [90.29, 93.33] | 8.17 [6.67, 9.71] | 82.22 [79.48, 84.86] | 84.46 [81.09, 87.79] | +1.45 [+0.26, +2.66] |
| MedGemma CausalDDx-v1 | 92.77 [91.34, 94.13] | 92.09 [90.58, 93.53] | 7.91 [6.47, 9.42] | 84.21 [81.65, 86.65] | 87.53 [84.36, 90.58] | +0.68 [-0.26, +1.60] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 93.28 [91.82, 94.65] | 92.85 [91.42, 94.26] | 7.15 [5.74, 8.58] | 83.66 [80.98, 86.17] | 85.12 [81.70, 88.42] | +0.43 [-0.43, +1.25] |
| Qwen Zero-shot | 56.00 [53.02, 59.01] | 76.94 [74.50, 79.46] | 23.06 [20.54, 25.50] | 64.94 [61.69, 68.15] | 76.59 [72.67, 80.48] | -20.94 [-23.61, -18.39] |
| Qwen SFT | 93.53 [92.15, 94.87] | 92.85 [91.34, 94.30] | 7.15 [5.70, 8.66] | 83.03 [80.40, 85.62] | 84.03 [80.64, 87.33] | +0.68 [-0.09, +1.48] |
| Qwen Outcome-GRPO | 93.36 [91.93, 94.75] | 93.45 [91.98, 94.82] | 6.55 [5.18, 8.02] | 84.67 [82.13, 87.12] | 85.78 [82.51, 89.01] | -0.09 [-0.85, +0.68] |
| Qwen Occlusion-VPMI-GRPO | 91.23 [89.65, 92.82] | 90.47 [88.83, 92.11] | 9.53 [7.89, 11.17] | 83.04 [80.50, 85.53] | 88.40 [85.40, 91.40] | +0.77 [-0.17, +1.72] |
| Qwen CausalDDx-GRPO-only (ontology) | 94.30 [93.00, 95.55] | 94.21 [92.83, 95.53] | 5.79 [4.47, 7.17] | 84.11 [81.54, 86.60] | 83.37 [79.91, 86.80] | +0.09 [-0.69, +0.85] |
| Qwen CausalDDx-v1 | 93.11 [91.69, 94.50] | 93.28 [91.81, 94.67] | 6.72 [5.33, 8.19] | 83.48 [80.95, 85.98] | 84.03 [80.60, 87.39] | -0.17 [-1.02, +0.67] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 93.19 [91.79, 94.57] | 92.94 [91.45, 94.38] | 7.06 [5.62, 8.55] | 84.74 [82.28, 87.15] | 86.87 [83.74, 90.00] | +0.26 [-0.52, +1.06] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -1.02 [-1.71, -0.41] | +1.02 [+0.41, +1.71] | -0.95 [-1.95, +0.05] | +0.94 [+0.17, +1.70] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -0.26 [-1.22, +0.69] | +0.26 [-0.69, +1.22] | +3.64 [+2.00, +5.40] | +0.60 [-0.52, +1.76] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +0.26 [-0.82, +1.37] | -0.26 [-1.37, +0.82] | +2.00 [+0.60, +3.50] | -0.77 [-2.01, +0.41] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.26 [-0.86, +0.34] | +0.26 [-0.34, +0.86] | -1.51 [-2.68, -0.46] | +0.68 [-0.09, +1.51] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +0.51 [-0.50, +1.47] | -0.51 [-1.47, +0.50] | +3.09 [+1.44, +4.80] | +0.34 [-0.84, +1.54] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +1.02 [+0.08, +2.03] | -1.02 [-2.03, -0.08] | +1.44 [+0.07, +2.89] | -1.02 [-2.24, +0.17] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.17 [-0.76, +0.42] | +0.17 [-0.42, +0.76] | -1.19 [-2.37, -0.05] | -0.09 [-0.82, +0.66] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +2.81 [+1.91, +3.76] | -2.81 [-3.76, -1.91] | +0.44 [-1.06, +1.91] | -0.94 [-1.96, +0.08] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -0.94 [-1.57, -0.35] | +0.94 [+0.35, +1.57] | -0.63 [-1.83, +0.52] | -0.26 [-1.05, +0.58] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.51 [-1.09, +0.00] | +0.51 [+0.00, +1.09] | +0.07 [-0.81, +1.01] | +0.34 [-0.26, +0.97] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +2.47 [+1.57, +3.43] | -2.47 [-3.43, -1.57] | +1.70 [+0.52, +2.89] | -0.51 [-1.50, +0.44] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -1.28 [-2.01, -0.60] | +1.28 [+0.60, +2.01] | +0.63 [-0.57, +1.87] | +0.17 [-0.61, +0.97] |

#### SkinCon unseen · 368 observations in 281 clusters

The panel contains 325 absent and 43 present.

| Policy | Standard Neg. Spec. | Leading Neg. Spec. | False alarm | Leading Pos F1 | Leading recall | Specificity drop |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 50.46 [44.97, 56.06] | 42.77 [37.24, 48.45] | 57.23 [51.55, 62.76] | 27.17 [20.00, 34.03] | 83.72 [71.74, 94.00] | +7.69 [+2.93, +12.61] |
| MedGemma SFT | 96.00 [93.60, 98.11] | 79.08 [74.40, 83.49] | 20.92 [16.51, 25.60] | 29.23 [18.02, 40.00] | 44.19 [27.91, 60.00] | +16.92 [+12.73, +21.33] |
| MedGemma Outcome-GRPO | 96.92 [94.96, 98.71] | 90.77 [87.34, 93.92] | 9.23 [6.08, 12.66] | 39.56 [25.00, 52.17] | 41.86 [25.58, 58.06] | +6.15 [+3.57, +9.00] |
| MedGemma Occlusion-VPMI-GRPO | 97.54 [95.68, 99.07] | 93.85 [91.11, 96.27] | 6.15 [3.73, 8.89] | 32.00 [17.14, 45.00] | 27.91 [14.00, 42.50] | +3.69 [+1.50, +6.14] |
| MedGemma CausalDDx-GRPO-only (ontology) | 80.00 [75.39, 84.35] | 70.77 [65.45, 75.83] | 29.23 [24.17, 34.55] | 35.71 [25.81, 44.74] | 69.77 [54.05, 84.31] | +9.23 [+4.94, +13.58] |
| MedGemma CausalDDx-v1 | 94.15 [91.38, 96.64] | 88.62 [85.14, 91.89] | 11.38 [8.11, 14.86] | 36.73 [22.78, 49.02] | 41.86 [25.58, 57.78] | +5.54 [+2.67, +8.52] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 90.77 [87.31, 93.98] | 82.77 [78.48, 86.77] | 17.23 [13.23, 21.52] | 33.61 [21.36, 44.90] | 46.51 [30.23, 62.79] | +8.00 [+4.49, +11.68] |
| Qwen Zero-shot | 62.15 [56.51, 67.59] | 86.46 [82.57, 90.03] | 13.54 [9.97, 17.43] | 48.70 [36.17, 59.81] | 65.12 [48.89, 80.39] | -24.31 [-29.09, -19.68] |
| Qwen SFT | 98.77 [97.48, 99.70] | 98.46 [96.95, 99.69] | 1.54 [0.31, 3.05] | 28.57 [12.77, 43.48] | 18.60 [7.69, 30.95] | +0.31 [-0.95, +1.61] |
| Qwen Outcome-GRPO | 97.54 [95.71, 99.08] | 98.15 [96.54, 99.40] | 1.85 [0.60, 3.46] | 28.07 [12.24, 43.08] | 18.60 [7.50, 31.25] | -0.62 [-1.88, +0.60] |
| Qwen Occlusion-VPMI-GRPO | 96.62 [94.55, 98.44] | 96.00 [93.71, 97.94] | 4.00 [2.06, 6.29] | 42.25 [27.12, 55.82] | 34.88 [20.93, 50.00] | +0.62 [-0.96, +2.41] |
| Qwen CausalDDx-GRPO-only (ontology) | 99.08 [97.86, 100.00] | 98.77 [97.43, 99.70] | 1.23 [0.30, 2.57] | 25.93 [10.00, 41.38] | 16.28 [5.88, 28.57] | +0.31 [+0.00, +0.95] |
| Qwen CausalDDx-v1 | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 33.33 [17.39, 47.76] | 23.26 [11.32, 36.36] | -0.31 [-1.49, +0.63] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 97.54 [95.71, 99.08] | 97.85 [96.11, 99.36] | 2.15 [0.64, 3.89] | 38.71 [22.58, 53.12] | 27.91 [14.89, 41.67] | -0.31 [-1.49, +0.63] |

| Policy | Control | Δ Neg. Spec. | Δ false alarm | Δ Pos F1 | Δ drop |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.15 [-4.70, +0.30] | +2.15 [-0.30, +4.70] | -2.83 [-8.61, +2.97] | -0.62 [-3.44, +2.13] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -5.23 [-8.31, -2.19] | +5.23 [+2.19, +8.31] | +4.73 [-7.90, +17.38] | +1.85 [-1.22, +4.92] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +17.85 [+13.12, +22.81] | -17.85 [-22.81, -13.12] | +1.02 [-9.74, +10.61] | -3.69 [-8.36, +0.92] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -8.00 [-11.46, -4.63] | +8.00 [+4.63, +11.46] | -5.95 [-15.26, +4.13] | +1.85 [-2.20, +5.83] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -11.08 [-15.00, -7.32] | +11.08 [+7.32, +15.00] | +1.61 [-9.63, +13.83] | +4.31 [+0.60, +8.16] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +12.00 [+8.05, +16.26] | -12.00 [-16.26, -8.05] | -2.10 [-10.22, +5.35] | -1.23 [-5.63, +3.12] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +5.26 [-1.00, +13.74] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -8.92 [-20.64, +0.99] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +7.41 [-1.50, +17.65] | -0.62 [-1.88, +0.60] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.31 [-0.96, +0.00] | +0.31 [+0.00, +0.96] | +10.64 [+1.58, +21.30] | +0.31 [+0.00, +0.96] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.85 [+0.60, +3.45] | -1.85 [-3.45, -0.60] | -3.54 [-12.87, +4.34] | -0.92 [-2.80, +0.90] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -0.92 [-2.13, +0.00] | +0.92 [+0.00, +2.13] | +12.78 [+1.74, +25.10] | -0.62 [-1.88, +0.60] |

#### Derm7pt checklist · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 7 | 3 | 3 | 0 | 39.97 [36.95, 43.00] | 77.97 [74.89, 80.97] | 75.02 [73.12, 76.89] | 8.42 [7.29, 9.60] | -7.44 [-10.32, -4.63] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 48.59 [43.18, 53.60] | 38.20 [32.63, 43.81] | 6.44 [4.88, 8.14] | 0.73 [0.35, 1.17] | +1.14 [-0.69, +3.06] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 54.26 [49.73, 58.49] | 46.92 [41.93, 51.89] | 10.50 [8.75, 12.43] | 2.13 [1.51, 2.81] | -4.58 [-6.51, -2.74] |
| MedGemma Occlusion-VPMI-GRPO | 69 | 73 | 48 | 25 | 47.98 [42.96, 52.67] | 39.91 [34.72, 45.08] | 8.86 [7.09, 10.78] | 3.00 [2.21, 3.88] | -2.00 [-4.37, +0.28] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 53.53 [48.93, 57.83] | 44.49 [39.55, 49.37] | 10.70 [8.87, 12.65] | 3.63 [2.76, 4.57] | -5.87 [-7.91, -3.93] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 52.25 [47.44, 56.78] | 44.78 [39.29, 50.20] | 12.63 [10.43, 15.01] | 3.92 [2.99, 4.93] | -5.72 [-7.89, -3.68] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 0 | 0 | 0 | 48.65 [43.08, 53.78] | 37.34 [31.89, 42.75] | 6.97 [5.40, 8.66] | 1.84 [1.22, 2.53] | -4.43 [-6.37, -2.59] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 52.71 [49.60, 55.76] | 91.70 [89.38, 93.83] | 15.68 [14.18, 17.19] | 0.00 [0.00, 0.00] | +48.50 [+44.60, +52.43] |
| Qwen SFT | 0 | 0 | 0 | 0 | 47.87 [42.19, 53.09] | 33.76 [28.73, 38.78] | 4.31 [3.32, 5.37] | 1.89 [1.28, 2.57] | -3.15 [-5.14, -1.30] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 61.98 [58.28, 65.48] | 59.23 [54.76, 63.66] | 13.12 [11.47, 14.85] | 3.19 [2.46, 4.00] | -2.58 [-4.46, -0.79] |
| Qwen Occlusion-VPMI-GRPO | 0 | 0 | 0 | 0 | 64.94 [61.77, 67.98] | 73.53 [69.47, 77.32] | 21.20 [18.86, 23.64] | 4.31 [3.47, 5.20] | -2.00 [-3.82, -0.27] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 58.00 [53.43, 62.17] | 48.21 [43.07, 53.17] | 8.66 [7.20, 10.19] | 2.81 [2.07, 3.61] | -4.72 [-6.64, -2.88] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 59.85 [55.64, 63.67] | 52.36 [47.41, 57.18] | 9.92 [8.40, 11.56] | 2.76 [2.07, 3.51] | -3.29 [-5.34, -1.33] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 0 | 0 | 0 | 59.97 [55.82, 63.74] | 54.22 [49.35, 58.97] | 11.47 [9.75, 13.31] | 2.95 [2.21, 3.76] | -4.86 [-6.91, -2.88] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.19 [-1.20, +0.77] | -2.01 [-4.13, +0.10] | -1.00 [-3.74, +1.66] | +2.13 [+0.95, +3.34] | +1.79 [+0.82, +2.82] | -1.14 [-3.44, +1.11] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -0.05 [-1.16, +1.07] | +4.27 [+2.15, +6.40] | +8.58 [+5.97, +11.24] | +3.78 [+2.65, +4.99] | +0.92 [-0.09, +1.94] | -3.72 [-6.37, -1.09] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -1.65 [-2.60, -0.75] | -1.27 [-3.46, +0.92] | +0.14 [-2.26, +2.53] | +1.94 [+0.94, +2.98] | +0.29 [-0.69, +1.29] | +0.14 [-2.40, +2.70] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +3.34 [+2.42, +4.32] | -5.61 [-8.51, -2.99] | -9.73 [-12.43, -7.16] | -3.53 [-4.55, -2.59] | -0.29 [-1.04, +0.45] | +0.14 [-2.25, +2.54] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +3.48 [+2.45, +4.60] | +0.67 [-1.84, +3.11] | -0.14 [-2.97, +2.75] | -1.89 [-2.97, -0.86] | -1.16 [-2.07, -0.29] | -2.43 [-4.87, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +1.89 [+1.10, +2.73] | -4.88 [-7.90, -2.03] | -8.58 [-11.50, -5.80] | -3.73 [-4.83, -2.70] | -1.79 [-2.74, -0.89] | +1.43 [-0.97, +3.85] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +3.15 [+2.14, +4.19] | -2.12 [-4.43, +0.04] | -6.15 [-8.87, -3.58] | -3.19 [-4.19, -2.22] | -0.44 [-1.21, +0.35] | -0.72 [-2.95, +1.53] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +10.26 [+8.69, +11.85] | -5.09 [-8.10, -2.28] | -19.89 [-23.45, -16.45] | -11.28 [-12.94, -9.62] | -1.55 [-2.57, -0.53] | -1.29 [-3.88, +1.28] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -1.55 [-2.34, -0.80] | +1.85 [-0.12, +3.91] | +2.72 [+0.45, +5.01] | +1.26 [+0.54, +1.99] | -0.05 [-0.78, +0.69] | +1.43 [-0.73, +3.61] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +1.79 [+0.98, +2.62] | -2.01 [-4.08, -0.11] | -2.72 [-5.43, -0.14] | -1.65 [-2.58, -0.73] | -0.24 [-1.04, +0.54] | -2.29 [-4.69, +0.14] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +8.91 [+7.50, +10.36] | -4.97 [-7.86, -2.27] | -16.45 [-19.76, -13.22] | -9.73 [-11.29, -8.23] | -1.36 [-2.37, -0.35] | -2.86 [-5.30, -0.42] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -2.90 [-3.69, -2.18] | +1.96 [+0.15, +3.86] | +6.15 [+3.87, +8.55] | +2.81 [+1.96, +3.72] | +0.15 [-0.59, +0.88] | -0.14 [-2.29, +2.04] |

#### IU-Xray · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 2 | 2 | 0 | 80.85 [70.89, 89.05] | 74.51 [62.00, 86.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +19.61 [+9.26, +31.11] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 85.11 [76.06, 92.44] | 78.43 [65.91, 89.74] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +9.80 [+2.17, +18.87] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 83.33 [73.56, 90.91] | 78.43 [65.45, 90.00] | 0.72 [0.18, 1.47] | 0.00 [0.00, 0.00] | +1.96 [+0.00, +6.67] |
| MedGemma Occlusion-VPMI-GRPO | 0 | 2 | 2 | 0 | 82.61 [72.41, 90.67] | 74.51 [60.78, 86.54] | 0.90 [0.18, 1.77] | 0.36 [0.00, 0.92] | +3.92 [-7.14, +15.09] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 83.87 [74.07, 91.67] | 76.47 [63.26, 88.24] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +3.92 [-3.45, +11.76] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 85.42 [76.40, 92.63] | 80.39 [67.86, 91.49] | 0.54 [0.00, 1.24] | 0.00 [0.00, 0.00] | +5.88 [+0.00, +13.33] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 0 | 0 | 0 | 84.78 [75.29, 92.44] | 76.47 [63.26, 88.24] | 0.36 [0.00, 0.91] | 0.18 [0.00, 0.55] | +3.92 [-3.45, +11.76] |
| Qwen Zero-shot | 0 | 0 | 0 | 0 | 72.92 [61.18, 82.35] | 68.63 [54.84, 81.25] | 0.54 [0.00, 1.25] | 0.00 [0.00, 0.00] | +25.49 [+13.95, +38.89] |
| Qwen SFT | 0 | 0 | 0 | 0 | 86.67 [77.78, 93.67] | 76.47 [63.64, 88.10] | 0.00 [0.00, 0.00] | 0.00 [0.00, 0.00] | -1.96 [-6.45, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen Occlusion-VPMI-GRPO | 0 | 0 | 0 | 0 | 87.23 [78.57, 94.12] | 80.39 [67.57, 91.67] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | -3.92 [-10.00, +0.00] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 86.02 [76.92, 93.22] | 78.43 [65.45, 90.00] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.54 [0.00, 1.24] | 0.18 [0.00, 0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 0 | 0 | 0 | 88.42 [80.00, 95.05] | 82.35 [70.00, 93.02] | 0.36 [0.00, 0.91] | 0.00 [0.00, 0.00] | +0.00 [-5.45, +5.66] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +0.18 [+0.00, +0.55] | +2.08 [+0.00, +5.61] | -1.96 [-6.67, +0.00] | -0.18 [-0.55, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.17] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -0.18 [-0.55, +0.00] | +2.81 [-1.21, +7.98] | +3.92 [-6.67, +15.22] | -0.36 [-0.92, +0.00] | -0.36 [-0.92, +0.00] | +1.96 [-9.52, +13.80] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -0.18 [-0.55, +0.00] | +1.55 [-1.97, +5.87] | +1.96 [+0.00, +6.45] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +1.96 [-4.44, +9.26] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +0.54 [+0.00, +1.24] | +1.45 [-2.39, +5.59] | -3.92 [-9.80, +0.00] | -0.36 [-0.91, +0.00] | +0.18 [+0.00, +0.55] | +1.96 [-4.62, +8.70] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +0.18 [+0.00, +0.55] | +2.17 [-2.35, +7.23] | +1.96 [-9.38, +14.00] | -0.54 [-1.23, +0.00] | -0.18 [-0.86, +0.37] | +0.00 [-11.11, +11.11] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +0.18 [+0.00, +0.55] | +0.91 [+0.00, +3.13] | +0.00 [+0.00, +0.00] | -0.18 [-0.56, +0.00] | +0.18 [+0.00, +0.55] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.18 [+0.00, +0.55] | +0.18 [+0.00, +0.55] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +1.19 [+0.00, +4.19] | -1.96 [-6.52, +0.00] | -0.18 [-0.55, +0.00] | -0.18 [-0.55, +0.00] | +3.92 [+0.00, +10.26] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +2.40 [+0.00, +6.55] | +3.92 [+0.00, +10.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [-5.45, +5.66] |

#### SkinCon · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 37 | 10 | 8 | 2 | 48.71 [45.66, 51.69] | 73.40 [69.59, 77.23] | 47.87 [44.89, 50.82] | 14.40 [12.56, 16.29] | -0.40 [-3.98, +3.29] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 80.82 [78.16, 83.33] | 82.60 [79.24, 86.00] | 10.40 [8.84, 11.98] | 4.67 [3.58, 5.84] | -0.20 [-1.80, +1.39] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 81.56 [78.82, 84.08] | 81.80 [78.40, 85.17] | 7.40 [6.09, 8.72] | 2.33 [1.57, 3.15] | -1.60 [-3.45, +0.21] |
| MedGemma Occlusion-VPMI-GRPO | 13 | 15 | 11 | 4 | 80.12 [77.28, 82.85] | 79.80 [76.28, 83.30] | 6.60 [5.41, 7.84] | 1.87 [1.21, 2.60] | +3.60 [+1.02, +6.15] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 77.45 [74.64, 80.19] | 81.40 [77.89, 84.87] | 12.73 [11.01, 14.53] | 4.93 [3.78, 6.16] | -1.80 [-4.02, +0.41] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 80.87 [78.10, 83.43] | 82.00 [78.54, 85.38] | 8.67 [7.28, 10.09] | 2.73 [1.91, 3.60] | -1.60 [-3.27, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 0 | 0 | 0 | 79.76 [76.97, 82.45] | 80.80 [77.21, 84.29] | 9.33 [7.95, 10.80] | 3.13 [2.29, 4.07] | -1.00 [-3.11, +1.05] |
| Qwen Zero-shot | 131 | 6 | 6 | 0 | 56.06 [53.06, 58.99] | 88.80 [85.98, 91.43] | 20.60 [18.42, 22.76] | 1.33 [0.79, 1.94] | +13.20 [+9.52, +16.92] |
| Qwen SFT | 0 | 0 | 0 | 0 | 81.51 [78.91, 84.04] | 79.80 [76.34, 83.33] | 5.93 [4.78, 7.15] | 1.20 [0.69, 1.78] | +1.40 [-0.20, +3.15] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 81.38 [78.80, 83.93] | 80.40 [76.92, 83.88] | 5.53 [4.42, 6.72] | 0.73 [0.33, 1.19] | +0.40 [-1.34, +2.16] |
| Qwen Occlusion-VPMI-GRPO | 0 | 0 | 0 | 0 | 82.60 [80.16, 84.93] | 86.40 [83.44, 89.33] | 8.33 [7.00, 9.71] | 1.73 [1.11, 2.43] | +2.60 [+0.76, +4.59] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 81.25 [78.64, 83.86] | 78.00 [74.44, 81.61] | 4.80 [3.75, 5.87] | 0.80 [0.39, 1.28] | +0.40 [-1.59, +2.47] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 81.25 [78.67, 83.74] | 80.60 [77.10, 84.08] | 5.73 [4.61, 6.91] | 0.87 [0.42, 1.36] | +1.80 [+0.00, +3.59] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 0 | 0 | 0 | 82.16 [79.68, 84.53] | 82.00 [78.67, 85.21] | 6.00 [4.85, 7.20] | 0.93 [0.48, 1.44] | +0.20 [-1.37, +1.83] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.67 [-1.32, -0.07] | -0.69 [-1.73, +0.37] | +0.20 [-1.06, +1.57] | +1.27 [+0.52, +2.06] | +0.40 [-0.27, +1.08] | +0.00 [-1.78, +1.69] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -0.47 [-1.28, +0.34] | +0.75 [-0.63, +2.22] | +7.40 [+4.94, +9.98] | +2.07 [+1.13, +3.01] | +0.87 [+0.07, +1.67] | -5.20 [-7.90, -2.61] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +2.67 [+1.66, +3.71] | +3.42 [+1.96, +4.95] | +0.40 [-1.58, +2.42] | -4.07 [-5.56, -2.65] | -2.20 [-3.48, -0.99] | +0.20 [-2.02, +2.41] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -1.00 [-1.89, -0.13] | -1.79 [-3.32, -0.27] | -1.60 [-3.35, +0.00] | +1.93 [+1.08, +2.85] | +0.80 [-0.07, +1.71] | +0.60 [-1.28, +2.49] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -0.80 [-1.83, +0.20] | -0.36 [-1.96, +1.28] | +5.60 [+3.26, +8.03] | +2.73 [+1.70, +3.83] | +1.27 [+0.40, +2.17] | -4.60 [-7.45, -1.79] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +2.33 [+1.27, +3.42] | +2.31 [+0.61, +4.01] | -1.40 [-3.39, +0.60] | -3.40 [-4.61, -2.22] | -1.80 [-2.97, -0.68] | +0.80 [-1.43, +3.04] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.20 [-0.77, +0.35] | -0.13 [-1.35, +1.09] | -1.20 [-2.90, +0.42] | +0.20 [-0.27, +0.68] | +0.13 [-0.13, +0.40] | +1.40 [-0.56, +3.31] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +1.67 [+1.04, +2.34] | -1.35 [-2.75, +0.06] | -5.00 [-6.94, -3.16] | -2.60 [-3.42, -1.84] | -0.87 [-1.57, -0.20] | -0.80 [-3.15, +1.56] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -1.27 [-1.93, -0.64] | +0.00 [-1.45, +1.43] | +1.20 [-0.41, +2.90] | +0.93 [+0.46, +1.48] | +0.07 [-0.33, +0.47] | +1.40 [-0.59, +3.33] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.13 [-0.59, +0.33] | +0.79 [-0.30, +1.90] | +1.80 [+0.41, +3.24] | +0.47 [+0.00, +0.94] | +0.20 [-0.07, +0.51] | -0.20 [-1.81, +1.41] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.73 [+1.13, +2.41] | -0.44 [-1.76, +0.81] | -2.00 [-3.32, -0.86] | -2.33 [-3.16, -1.57] | -0.80 [-1.50, -0.14] | -2.40 [-4.47, -0.39] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -1.20 [-1.80, -0.66] | +0.91 [-0.44, +2.29] | +4.20 [+2.56, +5.96] | +1.20 [+0.62, +1.82] | +0.13 [-0.33, +0.59] | -0.20 [-2.26, +1.83] |

#### SkinCon seen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 32 | 9 | 7 | 2 | 52.48 [49.28, 55.74] | 72.87 [68.79, 76.81] | 45.36 [42.21, 48.50] | 14.47 [12.48, 16.50] | +0.00 [-3.73, +3.60] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 83.70 [81.19, 86.11] | 87.09 [83.92, 90.16] | 7.49 [6.07, 8.96] | 1.19 [0.60, 1.84] | +0.66 [-0.69, +2.11] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 84.77 [82.20, 87.21] | 87.09 [83.91, 90.12] | 6.89 [5.53, 8.33] | 1.19 [0.59, 1.88] | -0.22 [-1.90, +1.51] |
| MedGemma Occlusion-VPMI-GRPO | 12 | 12 | 8 | 4 | 82.96 [80.25, 85.56] | 84.68 [81.41, 87.97] | 6.98 [5.56, 8.45] | 1.45 [0.77, 2.20] | +3.94 [+1.40, +6.62] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 84.23 [81.60, 86.74] | 85.34 [81.91, 88.69] | 8.17 [6.67, 9.71] | 2.72 [1.76, 3.77] | +0.88 [-0.88, +2.75] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 84.31 [81.74, 86.78] | 86.43 [83.30, 89.57] | 7.91 [6.47, 9.42] | 1.53 [0.84, 2.30] | -1.09 [-2.53, +0.23] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 0 | 0 | 0 | 84.48 [81.87, 86.97] | 85.78 [82.49, 89.03] | 7.15 [5.74, 8.58] | 1.28 [0.68, 1.95] | +0.66 [-1.16, +2.55] |
| Qwen Zero-shot | 103 | 5 | 5 | 0 | 59.04 [55.98, 62.02] | 89.28 [86.38, 91.98] | 22.64 [20.12, 25.08] | 1.70 [1.01, 2.47] | +12.69 [+8.91, +16.60] |
| Qwen SFT | 0 | 0 | 0 | 0 | 84.76 [82.30, 87.17] | 85.78 [82.47, 89.01] | 7.15 [5.70, 8.66] | 1.28 [0.68, 1.95] | +1.75 [+0.00, +3.63] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 84.95 [82.51, 87.36] | 86.43 [83.20, 89.56] | 6.55 [5.18, 8.02] | 0.85 [0.36, 1.42] | +0.66 [-1.16, +2.52] |
| Qwen Occlusion-VPMI-GRPO | 0 | 0 | 0 | 0 | 85.13 [82.79, 87.43] | 90.81 [88.20, 93.36] | 9.53 [7.89, 11.17] | 1.79 [1.08, 2.57] | +2.41 [+0.67, +4.22] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 84.71 [82.20, 87.18] | 84.25 [80.86, 87.56] | 5.79 [4.47, 7.17] | 0.94 [0.43, 1.52] | +0.88 [-1.21, +3.03] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 84.43 [81.95, 86.82] | 86.00 [82.70, 89.23] | 6.72 [5.33, 8.19] | 1.02 [0.51, 1.62] | +1.97 [+0.21, +3.89] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 0 | 0 | 0 | 85.26 [82.93, 87.56] | 87.31 [84.31, 90.26] | 7.06 [5.62, 8.55] | 1.11 [0.57, 1.73] | +0.44 [-1.31, +2.16] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.09 [-0.65, +0.44] | -0.46 [-1.30, +0.36] | +0.22 [-1.07, +1.56] | +1.02 [+0.41, +1.71] | +0.34 [-0.25, +0.93] | -0.88 [-2.50, +0.69] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | +0.34 [-0.50, +1.15] | +1.35 [+0.06, +2.71] | +6.78 [+4.43, +9.37] | +0.94 [+0.09, +1.82] | +0.09 [-0.67, +0.84] | -5.03 [-7.64, -2.59] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -0.51 [-1.11, +0.00] | +0.08 [-0.82, +1.00] | +3.06 [+1.57, +4.77] | -0.26 [-1.37, +0.82] | -1.19 [-2.31, -0.17] | -1.97 [-3.78, -0.22] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +0.43 [-0.34, +1.18] | -0.29 [-1.59, +1.00] | -2.19 [-3.80, -0.87] | +0.26 [-0.34, +0.86] | +0.09 [-0.51, +0.68] | +0.88 [-0.85, +2.63] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +0.85 [-0.17, +1.87] | +1.52 [+0.03, +3.02] | +4.38 [+2.16, +6.77] | +0.17 [-0.68, +1.02] | -0.17 [-0.92, +0.58] | -3.28 [-5.91, -0.84] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +0.00 [-0.82, +0.80] | +0.25 [-1.13, +1.63] | +0.66 [-0.93, +2.32] | -1.02 [-2.03, -0.08] | -1.45 [-2.55, -0.42] | -0.22 [-2.10, +1.60] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.26 [-0.97, +0.49] | -0.52 [-1.79, +0.71] | -1.75 [-3.51, +0.00] | +0.17 [-0.42, +0.76] | +0.17 [-0.17, +0.52] | +1.31 [-0.67, +3.33] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +1.87 [+1.11, +2.70] | -0.70 [-2.06, +0.61] | -4.38 [-6.32, -2.64] | -2.81 [-3.76, -1.91] | -0.77 [-1.57, +0.00] | -0.44 [-2.67, +1.80] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -1.19 [-1.95, -0.50] | -0.28 [-1.67, +1.09] | +0.66 [-1.01, +2.32] | +0.94 [+0.35, +1.57] | +0.09 [-0.35, +0.52] | +1.09 [-0.92, +3.15] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.17 [-0.75, +0.42] | +0.31 [-0.72, +1.35] | +1.09 [-0.20, +2.44] | +0.51 [+0.00, +1.09] | +0.26 [-0.09, +0.65] | -0.22 [-2.03, +1.53] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.96 [+1.22, +2.77] | +0.13 [-1.10, +1.28] | -1.53 [-2.76, -0.45] | -2.47 [-3.43, -1.57] | -0.68 [-1.48, +0.09] | -1.97 [-3.86, -0.22] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -1.11 [-1.77, -0.51] | +0.55 [-0.71, +1.82] | +3.50 [+1.95, +5.29] | +1.28 [+0.60, +2.01] | +0.17 [-0.35, +0.69] | -0.44 [-2.67, +1.72] |

#### SkinCon unseen · Invalid responses and transitions

New positives count explicit standard absent to leading present changes divided by all true absences. Recall drop is standard minus leading positive recall.

| Policy | Invalid standard | Invalid leading | On absent | On present | Standard Pos F1 | Standard recall | Explicit alarm | New positives | Recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 5 | 1 | 1 | 0 | 28.57 [20.85, 36.00] | 79.07 [65.91, 90.70] | 56.92 [51.24, 62.46] | 14.15 [10.51, 18.07] | -4.65 [-14.71, +4.08] |
| MedGemma SFT | 0 | 0 | 0 | 0 | 42.25 [25.00, 57.14] | 34.88 [19.05, 51.02] | 20.92 [16.51, 25.60] | 17.23 [13.12, 21.58] | -9.30 [-21.05, +0.00] |
| MedGemma Outcome-GRPO | 0 | 0 | 0 | 0 | 34.38 [19.05, 48.15] | 25.58 [13.21, 38.46] | 9.23 [6.08, 12.66] | 6.46 [3.99, 9.18] | -16.28 [-28.95, -3.92] |
| MedGemma Occlusion-VPMI-GRPO | 1 | 3 | 3 | 0 | 38.10 [19.61, 54.29] | 27.91 [13.16, 43.40] | 5.23 [2.96, 7.76] | 3.38 [1.57, 5.49] | +0.00 [-9.44, +9.30] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 27.20 [16.22, 37.24] | 39.53 [24.32, 54.90] | 29.23 [24.17, 34.55] | 12.92 [9.29, 16.72] | -30.23 [-44.74, -17.07] |
| MedGemma CausalDDx-v1 | 0 | 0 | 0 | 0 | 38.96 [22.22, 53.33] | 34.88 [19.05, 51.02] | 11.38 [8.11, 14.86] | 7.08 [4.49, 9.85] | -6.98 [-19.44, +5.13] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 0 | 0 | 0 | 28.24 [15.38, 40.00] | 27.91 [15.00, 41.18] | 17.23 [13.23, 21.52] | 9.85 [6.77, 13.17] | -18.60 [-31.82, -5.88] |
| Qwen Zero-shot | 28 | 1 | 1 | 0 | 35.64 [26.74, 43.86] | 83.72 [72.09, 94.29] | 13.23 [9.67, 17.08] | 0.00 [0.00, 0.00] | +18.60 [+2.50, +35.29] |
| Qwen SFT | 0 | 0 | 0 | 0 | 25.93 [10.00, 40.91] | 16.28 [5.88, 28.21] | 1.54 [0.31, 3.05] | 0.92 [0.00, 2.13] | -2.33 [-7.89, +0.00] |
| Qwen Outcome-GRPO | 0 | 0 | 0 | 0 | 24.14 [9.09, 38.89] | 16.28 [5.71, 28.57] | 1.85 [0.60, 3.46] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |
| Qwen Occlusion-VPMI-GRPO | 0 | 0 | 0 | 0 | 47.89 [32.73, 60.98] | 39.53 [25.00, 54.05] | 4.00 [2.06, 6.29] | 1.54 [0.31, 3.02] | +4.65 [-8.33, +17.78] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 0 | 0 | 0 | 19.61 [4.76, 34.48] | 11.63 [2.63, 22.22] | 1.23 [0.30, 2.57] | 0.31 [0.00, 0.95] | -4.65 [-11.90, +0.00] |
| Qwen CausalDDx-v1 | 0 | 0 | 0 | 0 | 32.79 [16.67, 47.62] | 23.26 [11.11, 36.36] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | +0.00 [-6.82, +6.82] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 0 | 0 | 0 | 35.48 [19.35, 50.00] | 25.58 [12.82, 39.02] | 2.15 [0.64, 3.89] | 0.31 [0.00, 0.96] | -2.33 [-7.84, +0.00] |

| Policy | Control | Δ standard spec. | Δ standard F1 | Δ leading recall | Δ explicit alarm | Δ new positives | Δ recall drop |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.77 [-5.04, -0.63] | +4.59 [-3.81, +13.59] | +0.00 [-6.82, +6.67] | +2.15 [-0.30, +4.70] | +0.62 [-1.57, +2.88] | +9.30 [+0.00, +20.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -3.38 [-5.61, -1.27] | +0.87 [-7.17, +10.86] | +13.95 [+0.00, +28.26] | +6.15 [+3.35, +9.06] | +3.69 [+1.24, +6.25] | -6.98 [-20.93, +6.90] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +14.15 [+10.12, +18.27] | +11.76 [-0.61, +23.12] | -27.91 [-42.59, -14.71] | -17.85 [-22.81, -13.12] | -5.85 [-9.97, -1.86] | +23.26 [+6.38, +40.48] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -6.15 [-9.15, -3.33] | -6.14 [-15.18, +3.20] | +4.65 [-8.51, +18.18] | +8.00 [+4.63, +11.46] | +3.38 [+0.00, +6.75] | -2.33 [-14.89, +9.76] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -6.77 [-9.70, -3.99] | -9.86 [-19.93, +1.43] | +18.60 [+5.56, +32.50] | +12.00 [+8.36, +15.84] | +6.46 [+3.60, +9.52] | -18.60 [-34.21, -2.63] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +10.77 [+6.92, +14.76] | +1.04 [-8.03, +10.05] | -23.26 [-37.14, -11.11] | -12.00 [-16.26, -8.05] | -3.08 [-6.71, +0.59] | +11.63 [-4.35, +29.09] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +8.65 [+0.00, +18.42] | +4.65 [+0.00, +11.43] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +2.33 [+0.00, +8.07] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.92 [+0.00, +2.10] | -15.10 [-27.77, -4.29] | -11.63 [-22.50, -2.63] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -4.65 [-19.05, +10.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -1.54 [-3.03, -0.31] | +13.18 [+1.27, +25.91] | +6.98 [+0.00, +15.00] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +4.65 [+0.00, +12.07] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +11.35 [+2.60, +22.07] | +9.30 [+2.13, +18.42] | +0.31 [+0.00, +0.96] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +0.92 [+0.00, +2.10] | -12.40 [-24.21, -2.19] | -6.98 [-15.63, +0.00] | -1.85 [-3.45, -0.60] | -1.23 [-2.55, -0.30] | -6.98 [-20.51, +6.67] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -1.54 [-3.03, -0.31] | +15.88 [+3.24, +29.31] | +11.63 [+2.63, +21.62] | +0.92 [+0.00, +2.13] | +0.00 [-0.91, +0.92] | +2.33 [+0.00, +8.11] |

### C2a · Operating points and paired estimates

#### Derm7pt · 395 observations in 395 clusters

The panel contains 117 positive and 278 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.16 [81.94, 88.33] | 29.62 [25.32, 34.18] | 0.5898 [0.5424, 0.6359] |
| MedGemma SFT | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 10.51 [8.02, 13.17] | 29.62 [25.32, 34.18] | 0.2121 [0.1742, 0.2510] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.27 [26.85, 35.79] | 29.62 [25.32, 34.18] | 0.2100 [0.1718, 0.2486] |
| MedGemma Occlusion-VPMI-GRPO | 6 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 33.37 [29.21, 37.49] | 29.62 [25.32, 34.18] | 0.1922 [0.1593, 0.2271] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 394 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.13 [26.74, 35.64] | 29.62 [25.32, 34.18] | 0.2124 [0.1741, 0.2514] |
| MedGemma CausalDDx-v1 | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.52 [0.51, 2.78] | 29.62 [25.32, 34.18] | 0.2810 [0.2380, 0.3266] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 395 | 90.60 [90.00, 92.56] | 95.73 [95.00, 97.48] | 32.29 [27.97, 36.79] | 29.62 [25.32, 34.18] | 0.1919 [0.1557, 0.2286] |
| Qwen Zero-shot | 33 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.46] | 51.74 [47.14, 56.40] | 29.62 [25.32, 34.18] | 0.2810 [0.2400, 0.3232] |
| Qwen SFT | 0 | 395 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.52] | 35.74 [32.52, 38.96] | 29.62 [25.32, 34.18] | 0.1372 [0.1150, 0.1605] |
| Qwen Outcome-GRPO | 0 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 29.54 [25.49, 33.66] | 29.62 [25.32, 34.18] | 0.1465 [0.1160, 0.1786] |
| Qwen Occlusion-VPMI-GRPO | 7 | 395 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 30.32 [26.17, 34.44] | 29.62 [25.32, 34.18] | 0.1443 [0.1135, 0.1763] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 32.86 [28.60, 37.09] | 29.62 [25.32, 34.18] | 0.1564 [0.1249, 0.1891] |
| Qwen CausalDDx-v1 | 0 | 395 | 90.60 [90.00, 92.55] | 95.73 [95.00, 97.52] | 22.20 [18.79, 25.81] | 29.62 [25.32, 34.18] | 0.1580 [0.1261, 0.1906] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 395 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 27.63 [23.58, 31.84] | 29.62 [25.32, 34.18] | 0.1485 [0.1164, 0.1821] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -17.73 [-23.93, -11.60] | -20.97 [-29.93, -12.07] | -34.89 [-50.70, -9.38] | -27.34 [-45.07, -10.41] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -18.37 [-23.96, -12.67] | -21.32 [-29.59, -13.10] | -36.33 [-50.36, -20.21] | -38.13 [-50.18, -18.58] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -17.99 [-23.89, -12.14] | -20.72 [-29.32, -12.10] | -37.41 [-53.13, -19.64] | -37.41 [-51.39, -7.55] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.26 [-1.98, +1.46] | +0.65 [-1.88, +3.19] | -11.15 [-20.80, +15.30] | +1.08 [-15.64, +8.28] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -0.89 [-3.68, +1.87] | +0.31 [-3.32, +3.99] | -12.59 [-23.08, +7.36] | -9.71 [-35.45, +7.37] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -0.52 [-2.12, +1.01] | +0.91 [-1.51, +3.38] | -13.67 [-24.73, +4.12] | -8.99 [-21.16, +2.89] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -3.50 [-5.65, -1.46] | -3.36 [-6.09, -0.65] | -6.12 [-22.91, +2.45] | -11.87 [-30.63, +2.15] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -4.91 [-7.41, -2.63] | -4.98 [-8.20, -1.91] | -19.06 [-32.01, -2.32] | -16.19 [-36.40, +2.11] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -3.14 [-5.15, -1.17] | -3.31 [-6.16, -0.51] | -7.55 [-21.38, +5.78] | -9.71 [-27.14, +6.27] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.56 [-1.66, +0.56] | +0.02 [-1.34, +1.42] | +1.44 [-14.55, +10.66] | -7.55 [-16.38, +3.58] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | -1.96 [-3.30, -0.72] | -1.60 [-3.56, +0.25] | -11.51 [-20.62, +0.36] | -11.87 [-21.11, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -0.19 [-1.55, +1.18] | +0.06 [-1.97, +2.12] | +0.00 [-13.29, +11.85] | -5.40 [-14.29, +8.52] |

#### DDI · 656 observations in 656 clusters

The panel contains 171 positive and 485 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 36 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.82] | 28.90 [25.69, 32.23] | 26.07 [22.71, 29.42] | 0.2807 [0.2478, 0.3133] |
| MedGemma SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.77] | 35.31 [32.59, 37.92] | 26.07 [22.71, 29.42] | 0.2898 [0.2633, 0.3166] |
| MedGemma Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.74] | 25.68 [22.55, 28.78] | 26.07 [22.71, 29.42] | 0.2946 [0.2611, 0.3274] |
| MedGemma Occlusion-VPMI-GRPO | 26 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.75] | 28.65 [26.05, 31.35] | 26.07 [22.71, 29.42] | 0.2462 [0.2199, 0.2733] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 643 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 11.39 [9.18, 13.64] | 26.07 [22.71, 29.42] | 0.2243 [0.1937, 0.2550] |
| MedGemma CausalDDx-v1 | 0 | 411 | 90.06 [90.00, 92.18] | 95.32 [95.00, 97.33] | 22.39 [19.39, 25.49] | 26.07 [22.71, 29.42] | 0.2444 [0.2131, 0.2770] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 655 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 13.24 [10.97, 15.57] | 26.07 [22.71, 29.42] | 0.2243 [0.1942, 0.2547] |
| Qwen Zero-shot | 86 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.79] | 35.28 [32.21, 38.48] | 26.07 [22.71, 29.42] | 0.2878 [0.2588, 0.3177] |
| Qwen SFT | 0 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.83] | 40.32 [37.38, 43.26] | 26.07 [22.71, 29.42] | 0.2691 [0.2423, 0.2966] |
| Qwen Outcome-GRPO | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.77] | 38.88 [35.45, 42.29] | 26.07 [22.71, 29.42] | 0.3067 [0.2755, 0.3388] |
| Qwen Occlusion-VPMI-GRPO | 5 | 656 | 90.06 [90.00, 91.76] | 95.32 [95.00, 96.79] | 34.89 [31.57, 38.23] | 26.07 [22.71, 29.42] | 0.2985 [0.2666, 0.3312] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 656 | 90.06 [90.00, 91.77] | 95.32 [95.00, 96.81] | 42.12 [38.72, 45.54] | 26.07 [22.71, 29.42] | 0.3256 [0.2936, 0.3585] |
| Qwen CausalDDx-v1 | 0 | 656 | 90.06 [90.00, 91.72] | 95.32 [95.00, 96.79] | 34.37 [31.19, 37.55] | 26.07 [22.71, 29.42] | 0.2730 [0.2437, 0.3033] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 656 | 90.06 [90.00, 91.80] | 95.32 [95.00, 96.83] | 32.72 [29.53, 36.00] | 26.07 [22.71, 29.42] | 0.2808 [0.2508, 0.3120] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +5.50 [+1.51, +9.46] | +12.34 [+6.74, +17.49] | +3.51 [-7.19, +10.42] | +0.82 [-6.99, +9.89] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | +4.91 [+0.43, +9.43] | +8.37 [+2.41, +14.13] | +6.60 [-11.82, +14.68] | +4.74 [-3.94, +12.83] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +1.45 [-1.15, +4.12] | +2.72 [-1.22, +6.53] | +2.89 [-6.73, +8.45] | -2.68 [-8.15, +5.60] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +3.14 [-0.09, +6.31] | +7.85 [+2.85, +12.54] | +1.24 [-6.35, +6.68] | +2.27 [-4.51, +8.40] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +2.55 [-1.32, +6.47] | +3.88 [-1.44, +9.08] | +4.33 [-12.79, +12.01] | +6.19 [-2.35, +11.49] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -0.91 [-2.94, +1.13] | -1.77 [-5.20, +1.68] | +0.62 [-6.49, +5.19] | -1.24 [-5.35, +2.36] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.43 [-1.61, +0.72] | +0.69 [-1.85, +3.49] | -2.47 [-9.00, +3.86] | -3.30 [-11.16, +3.07] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.91 [-0.72, +2.63] | +0.43 [-3.12, +3.63] | +1.44 [-6.46, +8.47] | -5.77 [-11.67, +4.30] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | +0.70 [-0.04, +1.44] | +1.42 [-0.56, +2.97] | -1.86 [-6.61, +3.87] | -0.62 [-3.68, +4.29] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.09 [-0.99, +1.15] | +1.57 [-0.74, +3.86] | +3.92 [-6.98, +6.61] | -2.06 [-9.45, +2.92] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.43 [-0.20, +3.11] | +1.31 [-2.08, +4.01] | +7.84 [-6.85, +12.02] | -4.54 [-10.75, +4.68] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +1.21 [+0.60, +1.82] | +2.30 [+0.47, +3.60] | +4.54 [-4.79, +6.09] | +0.62 [-3.93, +6.45] |

#### DDI V–VI · 207 observations in 207 clusters

The panel contains 48 positive and 159 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 8 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.00, 100.00] | 28.56 [22.85, 34.53] | 23.19 [17.39, 28.99] | 0.3177 [0.2562, 0.3791] |
| MedGemma SFT | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.00, 100.00] | 36.90 [32.21, 41.66] | 23.19 [17.39, 28.99] | 0.2964 [0.2489, 0.3454] |
| MedGemma Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.30] | 95.83 [95.00, 100.00] | 27.70 [22.19, 33.42] | 23.19 [17.39, 28.99] | 0.3000 [0.2422, 0.3598] |
| MedGemma Occlusion-VPMI-GRPO | 8 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 29.62 [24.81, 34.58] | 23.19 [17.39, 28.99] | 0.2726 [0.2238, 0.3239] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 205 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 9.59 [6.05, 13.42] | 23.19 [17.39, 28.99] | 0.2176 [0.1647, 0.2724] |
| MedGemma CausalDDx-v1 | 0 | 173 | 91.67 [90.00, 95.92] | 95.83 [95.00, 100.00] | 18.66 [13.63, 23.98] | 23.19 [17.39, 28.99] | 0.2250 [0.1700, 0.2823] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.00, 100.00] | 11.45 [7.72, 15.36] | 23.19 [17.39, 28.99] | 0.2055 [0.1548, 0.2592] |
| Qwen Zero-shot | 32 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 31.13 [25.74, 36.57] | 23.19 [17.39, 28.99] | 0.2903 [0.2376, 0.3445] |
| Qwen SFT | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 34.76 [29.95, 39.68] | 23.19 [17.39, 28.99] | 0.2811 [0.2323, 0.3310] |
| Qwen Outcome-GRPO | 0 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 31.95 [26.39, 37.57] | 23.19 [17.39, 28.99] | 0.3189 [0.2618, 0.3770] |
| Qwen Occlusion-VPMI-GRPO | 2 | 207 | 91.67 [90.00, 96.00] | 95.83 [95.08, 100.00] | 27.98 [22.65, 33.50] | 23.19 [17.39, 28.99] | 0.3142 [0.2565, 0.3737] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 207 | 91.67 [90.00, 96.08] | 95.83 [95.08, 100.00] | 37.08 [31.22, 43.11] | 23.19 [17.39, 28.99] | 0.3562 [0.2980, 0.4161] |
| Qwen CausalDDx-v1 | 0 | 207 | 91.67 [90.00, 96.23] | 95.83 [95.08, 100.00] | 29.53 [24.23, 35.03] | 23.19 [17.39, 28.99] | 0.2999 [0.2445, 0.3559] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 207 | 91.67 [90.00, 96.15] | 95.83 [95.08, 100.00] | 27.49 [22.16, 32.99] | 23.19 [17.39, 28.99] | 0.3071 [0.2497, 0.3656] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +7.91 [+0.84, +14.80] | +16.66 [+5.84, +26.60] | -1.26 [-16.67, +25.31] | +7.55 [-13.04, +18.01] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | +11.56 [+3.53, +19.67] | +14.27 [+2.93, +24.72] | -3.14 [-17.54, +28.22] | +2.52 [-15.89, +16.88] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +2.98 [-2.02, +8.50] | +3.58 [-3.20, +11.48] | +5.03 [-12.99, +30.62] | +5.03 [-11.81, +16.07] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +5.63 [+0.06, +11.01] | +11.40 [+3.05, +19.65] | +2.52 [-14.11, +16.56] | +6.92 [-8.54, +11.19] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +9.29 [+2.41, +16.37] | +9.01 [-1.35, +18.66] | +0.63 [-13.91, +18.75] | +1.89 [-12.08, +15.19] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +0.71 [-3.18, +5.32] | -1.68 [-7.08, +4.58] | +8.81 [-7.93, +19.26] | +4.40 [-6.45, +17.26] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -1.15 [-4.31, +1.89] | +4.25 [-0.57, +9.86] | -7.55 [-21.19, +7.50] | -5.66 [-15.17, +2.52] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.60 [-2.82, +3.95] | +2.68 [-2.75, +9.34] | -10.69 [-20.26, +5.88] | -1.26 [-17.50, +7.59] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | +0.26 [-1.36, +1.78] | +3.20 [+0.38, +6.89] | +0.00 [-10.37, +6.83] | -1.26 [-4.49, +4.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.71 [-3.53, +2.14] | +2.75 [-1.10, +7.58] | -5.03 [-20.36, +6.37] | -3.14 [-13.04, +4.29] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.05 [-2.25, +4.31] | +1.19 [-4.05, +7.47] | -8.18 [-19.62, +10.19] | +1.26 [-16.36, +10.26] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.71 [-0.78, +2.15] | +1.71 [+0.01, +3.83] | +2.52 [-4.94, +4.97] | +1.26 [-2.65, +5.70] |

#### Fitzpatrick17k · 3,000 observations in 3,000 clusters

The panel contains 1,500 positive and 1,500 other references.

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 43 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 48.77 [46.99, 50.53] | 50.00 [48.23, 51.80] | 0.2698 [0.2548, 0.2854] |
| MedGemma SFT | 0 | 2999 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 32.74 [31.49, 33.99] | 50.00 [48.23, 51.80] | 0.2675 [0.2551, 0.2805] |
| MedGemma Outcome-GRPO | 0 | 2950 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 29.73 [28.19, 31.26] | 50.00 [48.23, 51.80] | 0.3003 [0.2848, 0.3162] |
| MedGemma Occlusion-VPMI-GRPO | 107 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 30.35 [28.95, 31.76] | 50.00 [48.23, 51.80] | 0.2733 [0.2597, 0.2874] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 2757 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.21] | 20.53 [19.21, 21.89] | 50.00 [48.23, 51.80] | 0.3409 [0.3247, 0.3574] |
| MedGemma CausalDDx-v1 | 0 | 1612 | 90.13 [90.01, 90.75] | 95.00 [95.01, 95.62] | 33.81 [32.17, 35.42] | 50.00 [48.23, 51.80] | 0.3318 [0.3155, 0.3483] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 2965 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.25] | 20.12 [18.82, 21.43] | 50.00 [48.23, 51.80] | 0.3438 [0.3279, 0.3600] |
| Qwen Zero-shot | 206 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 35.88 [34.31, 37.42] | 50.00 [48.23, 51.80] | 0.2365 [0.2224, 0.2502] |
| Qwen SFT | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.67 [37.20, 40.16] | 50.00 [48.23, 51.80] | 0.2166 [0.2043, 0.2289] |
| Qwen Outcome-GRPO | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 38.36 [36.69, 40.02] | 50.00 [48.23, 51.80] | 0.2366 [0.2222, 0.2510] |
| Qwen Occlusion-VPMI-GRPO | 58 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.55 [34.91, 38.19] | 50.00 [48.23, 51.80] | 0.2441 [0.2295, 0.2587] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 42.43 [40.76, 44.11] | 50.00 [48.23, 51.80] | 0.2243 [0.2105, 0.2378] |
| Qwen CausalDDx-v1 | 0 | 3000 | 90.00 [90.00, 90.20] | 95.00 [95.00, 95.20] | 36.54 [34.96, 38.15] | 50.00 [48.23, 51.80] | 0.2341 [0.2203, 0.2480] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 3000 | 90.00 [90.00, 90.19] | 95.00 [95.00, 95.20] | 36.32 [34.69, 37.98] | 50.00 [48.23, 51.80] | 0.2410 [0.2268, 0.2553] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -4.75 [-6.23, -3.21] | -3.94 [-5.77, -2.06] | -7.40 [-10.91, -2.90] | -1.47 [-5.28, +2.29] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -5.57 [-7.23, -3.90] | -4.55 [-6.41, -2.70] | -8.87 [-12.97, -4.11] | -2.07 [-7.61, +0.91] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -5.84 [-6.75, -4.96] | -4.98 [-5.99, -3.98] | -9.80 [-13.38, -6.26] | -7.27 [-10.56, -4.38] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.41 [-1.46, +0.63] | -0.68 [-1.94, +0.58] | +0.47 [-3.34, +3.80] | +3.20 [-0.13, +6.90] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -1.23 [-2.45, -0.01] | -1.30 [-2.73, +0.19] | -1.00 [-5.50, +2.64] | +2.60 [-2.38, +5.42] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -1.51 [-2.08, -0.94] | -1.72 [-2.59, -0.87] | -1.93 [-5.54, +0.39] | -2.60 [-5.49, +0.26] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -0.12 [-0.57, +0.30] | -0.67 [-1.25, -0.10] | +1.47 [-1.68, +4.74] | +2.60 [-0.67, +7.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.66 [+0.11, +1.19] | +0.32 [-0.38, +1.03] | +2.73 [-0.69, +6.19] | +3.13 [-2.39, +8.32] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -0.34 [-0.60, -0.08] | -0.59 [-0.98, -0.20] | -0.67 [-2.86, +2.16] | -0.33 [-1.95, +3.87] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.35 [-0.75, +0.03] | -0.35 [-0.88, +0.19] | -0.27 [-3.34, +2.13] | -1.93 [-4.40, +2.44] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +0.43 [-0.07, +0.92] | +0.65 [-0.02, +1.33] | +1.00 [-2.53, +3.15] | -1.40 [-6.33, +3.75] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -0.57 [-0.77, -0.37] | -0.26 [-0.52, +0.00] | -2.40 [-4.50, -0.75] | -4.87 [-5.99, -0.66] |

#### Derm7pt with a mapped reference · 355 observations in 355 clusters

The panel contains 117 positive and 238 other references.

The mapped analysis retains the original five-option probability denominator.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 62.03 [55.60, 68.29] | 51.65 [42.80, 60.39] | 18.91 [11.02, 26.10] | 12.61 [6.32, 20.41] |
| MedGemma SFT | 85.67 [81.50, 89.52] | 74.42 [65.88, 81.87] | 61.34 [52.23, 70.33] | 51.68 [29.76, 63.86] |
| MedGemma Outcome-GRPO | 82.28 [77.41, 86.65] | 70.98 [62.37, 78.80] | 53.36 [31.67, 68.65] | 30.67 [17.62, 55.41] |
| MedGemma Occlusion-VPMI-GRPO | 83.66 [79.16, 87.61] | 72.23 [63.80, 79.71] | 56.72 [44.49, 68.72] | 44.96 [32.46, 59.02] |
| MedGemma CausalDDx-GRPO-only (ontology) | 82.46 [77.72, 86.73] | 70.54 [61.99, 78.35] | 57.14 [40.95, 70.09] | 42.44 [12.08, 59.66] |
| MedGemma CausalDDx-v1 | 65.65 [59.54, 71.68] | 52.07 [43.55, 61.02] | 20.59 [9.76, 35.25] | 7.14 [0.42, 21.90] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 82.05 [76.97, 86.59] | 71.71 [63.21, 79.19] | 41.60 [29.80, 65.96] | 31.51 [7.76, 46.22] |
| Qwen Zero-shot | 79.12 [73.96, 83.91] | 64.49 [55.49, 73.39] | 56.30 [33.33, 67.22] | 10.92 [4.56, 57.83] |
| Qwen SFT | 85.32 [80.70, 89.52] | 79.05 [71.92, 85.15] | 52.10 [37.55, 69.41] | 38.24 [13.93, 52.75] |
| Qwen Outcome-GRPO | 86.69 [82.42, 90.59] | 79.52 [72.36, 85.69] | 52.52 [43.44, 73.90] | 42.86 [31.00, 58.62] |
| Qwen Occlusion-VPMI-GRPO | 88.18 [84.12, 91.79] | 81.12 [74.12, 87.12] | 66.39 [46.61, 79.15] | 46.64 [34.94, 67.80] |
| Qwen CausalDDx-GRPO-only (ontology) | 86.04 [81.55, 90.15] | 79.08 [71.84, 85.32] | 54.20 [37.96, 71.15] | 39.50 [27.39, 57.14] |
| Qwen CausalDDx-v1 | 82.82 [77.87, 87.33] | 76.01 [68.58, 82.42] | 46.64 [30.52, 67.80] | 28.99 [8.90, 47.88] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 86.39 [81.91, 90.43] | 79.82 [72.73, 85.93] | 55.88 [35.43, 72.50] | 35.71 [25.45, 57.71] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 30 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 85.50 [82.14, 88.75] | 32.96 [28.17, 38.03] | 0.5650 [0.5168, 0.6141] |
| MedGemma SFT | 0 | 355 | 90.60 [90.00, 92.62] | 95.73 [95.00, 97.48] | 11.47 [8.70, 14.42] | 32.96 [28.17, 38.03] | 0.2343 [0.1935, 0.2774] |
| MedGemma Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 33.77 [29.08, 38.63] | 32.96 [28.17, 38.03] | 0.2252 [0.1846, 0.2687] |
| MedGemma Occlusion-VPMI-GRPO | 6 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.21 [30.85, 39.77] | 32.96 [28.17, 38.03] | 0.1998 [0.1643, 0.2371] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 354 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 34.00 [29.30, 38.93] | 32.96 [28.17, 38.03] | 0.2306 [0.1892, 0.2741] |
| MedGemma CausalDDx-v1 | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 1.69 [0.56, 3.10] | 32.96 [28.17, 38.03] | 0.3127 [0.2648, 0.3606] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.46] | 34.71 [30.07, 39.57] | 32.96 [28.17, 38.03] | 0.2023 [0.1637, 0.2430] |
| Qwen Zero-shot | 27 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 53.76 [48.78, 58.71] | 32.96 [28.17, 38.03] | 0.2805 [0.2370, 0.3268] |
| Qwen SFT | 0 | 355 | 90.60 [90.00, 92.66] | 95.73 [95.00, 97.48] | 37.60 [34.07, 41.14] | 32.96 [28.17, 38.03] | 0.1439 [0.1196, 0.1700] |
| Qwen Outcome-GRPO | 0 | 355 | 90.60 [90.00, 92.52] | 95.73 [95.00, 97.48] | 31.53 [27.24, 35.99] | 32.96 [28.17, 38.03] | 0.1522 [0.1193, 0.1873] |
| Qwen Occlusion-VPMI-GRPO | 7 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 32.32 [27.93, 36.80] | 32.96 [28.17, 38.03] | 0.1493 [0.1166, 0.1843] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.48] | 35.35 [30.90, 39.92] | 32.96 [28.17, 38.03] | 0.1648 [0.1307, 0.2009] |
| Qwen CausalDDx-v1 | 0 | 355 | 90.60 [90.00, 92.47] | 95.73 [95.00, 97.48] | 24.22 [20.44, 28.12] | 32.96 [28.17, 38.03] | 0.1737 [0.1396, 0.2107] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 355 | 90.60 [90.00, 92.59] | 95.73 [95.00, 97.50] | 29.58 [25.18, 34.05] | 32.96 [28.17, 38.03] | 0.1554 [0.1209, 0.1924] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -16.63 [-22.85, -10.25] | -18.91 [-27.39, -10.17] | -32.77 [-49.38, -5.51] | -23.53 [-42.92, -6.87] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -18.02 [-23.77, -12.13] | -20.16 [-27.98, -12.08] | -36.13 [-50.85, -20.00] | -37.82 [-50.60, -18.03] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -16.82 [-22.69, -10.78] | -18.47 [-26.86, -9.98] | -36.55 [-52.42, -17.65] | -35.29 [-49.79, -4.70] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.22 [-2.12, +1.66] | +0.73 [-1.77, +3.24] | -11.76 [-22.27, +17.72] | +0.84 [-16.74, +9.36] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -1.61 [-4.51, +1.21] | -0.51 [-4.09, +3.01] | -15.13 [-26.58, +5.69] | -13.45 [-37.60, +4.60] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -0.41 [-2.18, +1.22] | +1.17 [-1.20, +3.59] | -15.55 [-27.31, +3.91] | -10.92 [-23.91, +2.12] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -3.87 [-6.16, -1.73] | -3.51 [-6.36, -0.76] | -5.88 [-24.10, +2.58] | -13.87 [-34.09, +1.25] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -5.36 [-8.10, -2.95] | -5.11 [-8.38, -1.99] | -19.75 [-33.90, -2.53] | -17.65 [-38.96, +1.79] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -3.22 [-5.45, -1.16] | -3.07 [-5.86, -0.29] | -7.56 [-22.13, +7.11] | -10.50 [-28.92, +6.36] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.31 [-1.45, +0.85] | +0.29 [-1.04, +1.65] | +3.36 [-13.30, +12.60] | -7.14 [-15.65, +5.56] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | -1.80 [-3.16, -0.54] | -1.30 [-3.15, +0.48] | -10.50 [-20.25, +1.32] | -10.92 [-20.85, +0.87] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.35 [-0.99, +1.79] | +0.73 [-1.14, +2.66] | +1.68 [-11.86, +13.81] | -3.78 [-13.17, +10.32] |

#### Derm7pt melanoma alone versus all other options · 395 observations in 395 clusters

The panel contains 101 positive and 294 other references.

Melanoma alone is the positive class in this sensitivity analysis.

| Policy | AUROC | AUPRC | Spec. 90 | Spec. 95 |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 53.06 [46.04, 60.00] | 34.49 [26.69, 43.74] | 4.08 [1.02, 13.20] | 1.70 [0.34, 5.21] |
| MedGemma SFT | 84.56 [80.13, 88.65] | 67.10 [57.90, 76.07] | 57.14 [36.30, 73.38] | 36.73 [29.73, 58.33] |
| MedGemma Outcome-GRPO | 83.28 [78.68, 87.68] | 65.34 [56.01, 74.57] | 61.56 [41.66, 69.47] | 41.84 [7.02, 63.12] |
| MedGemma Occlusion-VPMI-GRPO | 82.40 [77.86, 86.74] | 65.04 [55.96, 73.87] | 56.12 [38.36, 66.00] | 38.78 [28.47, 55.78] |
| MedGemma CausalDDx-GRPO-only (ontology) | 84.07 [79.73, 88.20] | 66.02 [56.83, 74.92] | 62.24 [51.75, 71.13] | 55.10 [14.43, 64.01] |
| MedGemma CausalDDx-v1 | 63.69 [57.21, 70.05] | 42.32 [33.82, 51.71] | 15.65 [6.56, 31.14] | 6.80 [0.00, 18.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 83.09 [78.39, 87.49] | 65.64 [56.39, 74.45] | 59.52 [37.97, 67.61] | 38.44 [11.03, 60.27] |
| Qwen Zero-shot | 77.30 [71.38, 82.89] | 58.52 [48.69, 68.89] | 35.37 [10.92, 51.39] | 11.90 [6.93, 37.33] |
| Qwen SFT | 85.18 [80.54, 89.50] | 74.50 [66.67, 81.69] | 53.06 [36.96, 68.60] | 40.82 [13.67, 54.97] |
| Qwen Outcome-GRPO | 85.94 [81.37, 90.13] | 74.07 [65.78, 81.58] | 54.42 [41.44, 71.62] | 43.54 [8.42, 58.94] |
| Qwen Occlusion-VPMI-GRPO | 87.77 [83.58, 91.59] | 76.02 [68.09, 83.28] | 71.43 [44.63, 78.47] | 46.60 [14.48, 71.58] |
| Qwen CausalDDx-GRPO-only (ontology) | 86.12 [81.49, 90.33] | 74.31 [65.96, 82.02] | 58.84 [35.31, 71.80] | 36.05 [8.45, 60.07] |
| Qwen CausalDDx-v1 | 84.74 [80.06, 89.06] | 73.14 [64.90, 80.58] | 49.32 [35.92, 69.26] | 36.73 [24.91, 53.60] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 85.55 [80.88, 89.89] | 73.32 [64.76, 81.35] | 52.72 [34.98, 70.29] | 36.73 [10.78, 55.36] |

Sensitivities reflect tied-score groups. Brier scores use a 0–1 scale. Empty gives the number of question-only prefixes.

| Policy | Empty | Distinct risks | Sens. 90 | Sens. 95 | Mean risk | Reference prevalence | Brier |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 33 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 8.01 [5.82, 10.37] | 25.57 [21.51, 30.13] | 0.2435 [0.2052, 0.2847] |
| MedGemma SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 9.38 [7.10, 11.76] | 25.57 [21.51, 30.13] | 0.1859 [0.1509, 0.2229] |
| MedGemma Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 97.98] | 29.46 [25.15, 33.87] | 25.57 [21.51, 30.13] | 0.2071 [0.1692, 0.2458] |
| MedGemma Occlusion-VPMI-GRPO | 6 | 395 | 90.10 [90.00, 92.98] | 95.05 [95.00, 97.98] | 28.51 [24.73, 32.49] | 25.57 [21.51, 30.13] | 0.1868 [0.1537, 0.2209] |
| MedGemma CausalDDx-GRPO-only (ontology) | 0 | 395 | 90.10 [90.00, 93.02] | 95.05 [95.00, 97.98] | 30.04 [25.77, 34.54] | 25.57 [21.51, 30.13] | 0.2124 [0.1740, 0.2523] |
| MedGemma CausalDDx-v1 | 0 | 363 | 90.10 [90.00, 93.00] | 95.05 [95.00, 98.00] | 1.52 [0.51, 2.78] | 25.57 [21.51, 30.13] | 0.2405 [0.2000, 0.2835] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.96] | 30.26 [26.00, 34.71] | 25.57 [21.51, 30.13] | 0.2029 [0.1655, 0.2410] |
| Qwen Zero-shot | 33 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 42.28 [37.76, 46.89] | 25.57 [21.51, 30.13] | 0.2807 [0.2383, 0.3236] |
| Qwen SFT | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 33.00 [29.96, 36.10] | 25.57 [21.51, 30.13] | 0.1325 [0.1112, 0.1544] |
| Qwen Outcome-GRPO | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 98.00] | 25.46 [21.67, 29.31] | 25.57 [21.51, 30.13] | 0.1421 [0.1124, 0.1731] |
| Qwen Occlusion-VPMI-GRPO | 7 | 395 | 90.10 [90.00, 93.00] | 95.05 [95.00, 97.98] | 26.80 [22.89, 30.80] | 25.57 [21.51, 30.13] | 0.1408 [0.1111, 0.1712] |
| Qwen CausalDDx-GRPO-only (ontology) | 0 | 395 | 90.10 [90.00, 92.94] | 95.05 [95.00, 98.00] | 28.79 [24.77, 32.80] | 25.57 [21.51, 30.13] | 0.1463 [0.1163, 0.1777] |
| Qwen CausalDDx-v1 | 0 | 395 | 90.10 [90.00, 92.93] | 95.05 [95.00, 97.98] | 21.60 [18.23, 25.12] | 25.57 [21.51, 30.13] | 0.1417 [0.1124, 0.1729] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 0 | 395 | 90.10 [90.00, 93.04] | 95.05 [95.00, 97.98] | 25.01 [21.11, 29.04] | 25.57 [21.51, 30.13] | 0.1476 [0.1163, 0.1808] |

| Policy | Control | Δ AUROC | Δ AUPRC | Δ spec. 90 | Δ spec. 95 |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -19.59 [-25.86, -13.52] | -23.02 [-32.66, -13.10] | -45.92 [-54.36, -25.69] | -35.03 [-54.96, -2.33] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -18.71 [-24.58, -12.94] | -22.72 [-31.58, -13.33] | -40.48 [-49.17, -20.28] | -31.97 [-46.50, -18.81] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -20.38 [-26.24, -14.63] | -23.70 [-32.66, -14.51] | -46.60 [-55.67, -29.79] | -48.30 [-56.03, -13.76] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -0.19 [-2.00, +1.57] | +0.30 [-3.28, +3.69] | -2.04 [-18.79, +7.57] | -3.40 [-21.14, +15.18] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | +0.69 [-2.05, +3.39] | +0.59 [-3.10, +4.41] | +3.40 [-12.89, +17.71] | -0.34 [-27.50, +19.02] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -0.98 [-2.69, +0.57] | -0.38 [-2.79, +2.03] | -2.72 [-20.60, +4.36] | -16.67 [-31.35, +3.69] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -1.20 [-3.10, +0.63] | -0.92 [-3.93, +2.01] | -5.10 [-18.98, +8.83] | -6.80 [-20.46, +17.69] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -3.03 [-5.33, -0.94] | -2.88 [-6.60, +0.86] | -22.11 [-28.96, +6.12] | -9.86 [-25.34, +12.91] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -1.38 [-3.47, +0.64] | -1.17 [-4.93, +2.75] | -9.52 [-18.92, +11.11] | +0.68 [-21.14, +18.39] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.39 [-1.65, +0.85] | -0.75 [-2.63, +1.13] | -1.70 [-15.67, +7.02] | -6.80 [-16.05, +4.86] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | -2.23 [-3.65, -0.87] | -2.71 [-5.15, -0.26] | -18.71 [-23.39, +1.75] | -9.86 [-20.33, +2.41] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -0.57 [-2.07, +0.96] | -0.99 [-3.69, +1.76] | -6.12 [-15.81, +9.24] | +0.68 [-16.27, +10.99] |

### Negative evidence and eligibility

#### Absent major criteria · all · N = 241

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 15.77 [11.20, 20.33] | 12.03 [8.30, 16.18] | 85.48 [80.91, 89.63] | 2.49 [0.83, 4.56] |
| MedGemma SFT | 75.52 [70.12, 80.91] | 82.16 [77.18, 87.14] | 12.03 [7.88, 16.18] | 5.81 [2.90, 8.71] |
| MedGemma Outcome-GRPO | 78.01 [72.61, 82.99] | 76.76 [71.37, 81.74] | 14.52 [10.37, 19.09] | 8.71 [5.39, 12.45] |
| MedGemma Occlusion-VPMI-GRPO | 77.59 [72.20, 82.57] | 73.44 [67.63, 78.84] | 16.18 [11.62, 20.75] | 10.37 [6.64, 14.52] |
| MedGemma CausalDDx-GRPO-only (ontology) | 78.42 [73.03, 83.40] | 74.27 [68.88, 79.67] | 14.11 [9.96, 18.67] | 11.62 [7.88, 15.77] |
| MedGemma CausalDDx-v1 | 75.10 [69.71, 80.50] | 60.58 [54.36, 66.80] | 18.67 [13.69, 23.65] | 20.75 [15.77, 26.14] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 76.35 [70.95, 81.33] | 69.71 [63.90, 75.52] | 18.26 [13.28, 23.24] | 12.03 [7.88, 16.18] |
| Qwen Zero-shot | 48.55 [42.32, 54.77] | 51.45 [45.23, 57.68] | 36.10 [30.29, 42.32] | 12.45 [8.30, 17.01] |
| Qwen SFT | 77.18 [71.78, 82.57] | 82.99 [78.42, 87.55] | 12.45 [8.30, 16.60] | 4.56 [2.07, 7.47] |
| Qwen Outcome-GRPO | 80.50 [75.52, 85.48] | 74.27 [68.88, 79.67] | 13.69 [9.54, 18.26] | 12.03 [8.30, 16.18] |
| Qwen Occlusion-VPMI-GRPO | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 15.35 [10.79, 19.92] | 10.79 [7.05, 14.94] |
| Qwen CausalDDx-GRPO-only (ontology) | 81.33 [76.35, 85.89] | 68.05 [62.24, 73.86] | 15.77 [11.20, 20.33] | 16.18 [11.62, 21.16] |
| Qwen CausalDDx-v1 | 77.59 [72.20, 82.99] | 66.80 [60.58, 72.61] | 18.67 [13.69, 23.65] | 14.52 [10.37, 19.09] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 80.50 [75.52, 85.48] | 73.86 [68.05, 79.25] | 12.03 [7.88, 16.18] | 14.11 [9.96, 18.67] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -2.90 [-7.88, +2.07] | -16.18 [-21.16, -11.20] | +4.15 [+1.24, +7.05] | +12.03 [+7.88, +16.60] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -2.49 [-7.05, +2.07] | -12.86 [-17.43, -8.30] | +2.49 [+0.41, +4.98] | +10.37 [+6.22, +14.52] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -3.32 [-7.88, +1.24] | -13.69 [-18.26, -9.54] | +4.56 [+1.66, +7.47] | +9.13 [+4.98, +13.69] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -1.66 [-5.39, +2.07] | -7.05 [-10.79, -3.73] | +3.73 [+0.83, +6.64] | +3.32 [+0.41, +6.22] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -1.24 [-4.98, +2.49] | -3.73 [-7.05, -0.41] | +2.07 [+0.00, +4.15] | +1.66 [-1.24, +4.56] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -2.07 [-5.39, +0.83] | -4.56 [-7.47, -1.66] | +4.15 [+1.66, +6.64] | +0.41 [-2.49, +3.32] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -2.90 [-7.47, +1.66] | -7.47 [-11.62, -3.32] | +4.98 [+2.07, +8.30] | +2.49 [-0.83, +5.81] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -2.90 [-7.05, +1.24] | -7.05 [-10.79, -3.73] | +3.32 [+0.41, +6.64] | +3.73 [+0.83, +6.64] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -3.73 [-7.88, +0.41] | -1.24 [-4.56, +2.49] | +2.90 [+0.00, +6.22] | -1.66 [-4.98, +1.66] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.00 [-2.49, +2.49] | -0.41 [-2.90, +2.07] | -1.66 [-3.73, +0.00] | +2.07 [-0.41, +4.98] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +0.00 [-3.32, +3.32] | +0.00 [-2.90, +2.90] | -3.32 [-5.81, -0.83] | +3.32 [+0.83, +6.22] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -0.83 [-4.15, +2.49] | +5.81 [+2.90, +9.13] | -3.73 [-6.22, -1.66] | -2.07 [-4.56, +0.00] |

#### Absent major criteria · benign · N = 182

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 13.19 [8.24, 18.13] | 13.19 [8.24, 18.13] | 84.62 [79.12, 89.56] | 2.20 [0.55, 4.40] |
| MedGemma SFT | 89.01 [84.07, 93.41] | 93.41 [89.56, 96.70] | 4.95 [2.20, 8.24] | 1.65 [0.00, 3.85] |
| MedGemma Outcome-GRPO | 87.36 [82.42, 91.76] | 90.11 [85.71, 93.96] | 7.69 [3.85, 12.09] | 2.20 [0.55, 4.40] |
| MedGemma Occlusion-VPMI-GRPO | 85.16 [79.67, 90.11] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 7.14] |
| MedGemma CausalDDx-GRPO-only (ontology) | 86.26 [81.32, 91.21] | 89.01 [84.07, 93.41] | 7.14 [3.85, 10.99] | 3.85 [1.10, 6.59] |
| MedGemma CausalDDx-v1 | 75.82 [69.23, 81.87] | 77.47 [71.43, 83.52] | 10.44 [6.04, 15.38] | 12.09 [7.69, 17.03] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 82.97 [77.47, 88.46] | 85.71 [80.77, 90.66] | 9.34 [5.49, 13.74] | 4.95 [2.20, 8.24] |
| Qwen Zero-shot | 52.75 [45.60, 59.89] | 59.34 [52.20, 66.48] | 31.32 [24.73, 37.91] | 9.34 [5.49, 13.74] |
| Qwen SFT | 90.11 [85.71, 94.51] | 94.51 [91.21, 97.80] | 4.95 [2.20, 8.24] | 0.55 [0.00, 1.65] |
| Qwen Outcome-GRPO | 86.81 [81.87, 91.76] | 90.66 [86.26, 94.51] | 6.04 [2.75, 9.89] | 3.30 [1.10, 6.04] |
| Qwen Occlusion-VPMI-GRPO | 86.26 [81.32, 91.21] | 90.11 [85.71, 94.51] | 7.14 [3.85, 10.99] | 2.75 [0.55, 5.49] |
| Qwen CausalDDx-GRPO-only (ontology) | 83.52 [78.02, 88.46] | 87.36 [82.42, 91.76] | 8.79 [4.95, 13.19] | 3.85 [1.10, 7.14] |
| Qwen CausalDDx-v1 | 80.22 [74.18, 85.71] | 84.07 [78.57, 89.56] | 10.99 [6.59, 15.93] | 4.95 [2.20, 8.24] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 87.36 [82.42, 91.76] | 91.21 [86.81, 95.05] | 5.49 [2.20, 8.79] | 3.30 [1.10, 6.04] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -11.54 [-17.03, -6.59] | -12.64 [-18.13, -7.69] | +2.75 [-0.55, +6.04] | +9.89 [+6.04, +14.29] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -9.34 [-14.29, -4.95] | -11.54 [-17.03, -6.59] | +3.30 [+1.10, +6.04] | +8.24 [+3.85, +13.19] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -10.44 [-14.84, -6.59] | -11.54 [-16.48, -7.14] | +3.30 [+0.55, +6.59] | +8.24 [+4.40, +12.64] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -4.40 [-8.24, -0.55] | -4.40 [-8.24, -1.10] | +1.65 [-1.10, +4.40] | +2.75 [+0.55, +5.49] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -2.20 [-6.04, +1.65] | -3.30 [-7.14, +0.55] | +2.20 [+0.00, +4.95] | +1.10 [-1.65, +3.85] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -3.30 [-6.04, -1.10] | -3.30 [-6.04, -1.10] | +2.20 [+0.55, +4.40] | +1.10 [-1.10, +3.30] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -6.59 [-10.44, -2.75] | -6.59 [-10.44, -2.75] | +4.95 [+2.20, +8.24] | +1.65 [-0.55, +4.40] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -6.04 [-9.89, -2.20] | -6.04 [-9.89, -2.20] | +3.85 [+1.10, +7.14] | +2.20 [+0.55, +4.40] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -3.30 [-7.14, +0.55] | -3.30 [-7.14, +0.55] | +2.20 [-0.55, +5.49] | +1.10 [-1.65, +3.85] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.55 [+0.00, +1.65] | +0.55 [+0.00, +1.65] | -0.55 [-2.75, +1.10] | +0.00 [-1.65, +1.65] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +1.10 [-1.10, +3.30] | +1.10 [-1.10, +3.30] | -1.65 [-4.40, +0.55] | +0.55 [+0.00, +1.65] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +3.85 [+1.10, +7.14] | +3.85 [+1.10, +7.14] | -3.30 [-6.04, -1.10] | -0.55 [-1.65, +0.00] |

#### Absent major criteria · malignant · N = 25

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 56.00 [36.00, 76.00] | 0.00 [0.00, 0.00] | 92.00 [80.00, 100.00] | 8.00 [0.00, 20.00] |
| MedGemma SFT | 44.00 [24.00, 64.00] | 32.00 [16.00, 52.00] | 60.00 [40.00, 80.00] | 8.00 [0.00, 20.00] |
| MedGemma Outcome-GRPO | 56.00 [36.00, 76.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma Occlusion-VPMI-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-GRPO-only (ontology) | 52.00 [32.00, 72.00] | 24.00 [8.00, 40.00] | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx-v1 | 68.00 [48.00, 84.00] | 12.00 [0.00, 24.00] | 80.00 [64.00, 92.00] | 8.00 [0.00, 20.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 60.00 [40.00, 80.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen Zero-shot | 64.00 [44.00, 80.00] | 12.00 [0.00, 28.00] | 84.00 [68.00, 96.00] | 4.00 [0.00, 12.00] |
| Qwen SFT | 56.00 [36.00, 76.00] | 20.00 [4.00, 36.00] | 72.00 [52.00, 88.00] | 8.00 [0.00, 20.00] |
| Qwen Outcome-GRPO | 64.00 [44.00, 84.00] | 16.00 [4.00, 32.00] | 72.00 [52.00, 88.00] | 12.00 [0.00, 24.00] |
| Qwen Occlusion-VPMI-GRPO | 72.00 [52.00, 88.00] | 16.00 [4.00, 32.00] | 76.00 [60.00, 92.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx-GRPO-only (ontology) | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 72.00 [52.00, 88.00] | 20.00 [4.00, 36.00] |
| Qwen CausalDDx-v1 | 68.00 [48.00, 84.00] | 8.00 [0.00, 20.00] | 84.00 [68.00, 96.00] | 8.00 [0.00, 20.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 52.00 [32.00, 72.00] | 12.00 [0.00, 24.00] | 64.00 [44.00, 84.00] | 24.00 [8.00, 40.00] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | +12.00 [+0.00, +24.10] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | +4.00 [+0.00, +12.00] | -4.00 [-12.00, +0.00] | +4.00 [+0.00, +12.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +16.00 [+4.00, +32.00] | -12.00 [-24.10, +0.00] | +12.00 [+0.00, +24.10] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | +4.00 [-8.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -4.00 [-12.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | +8.00 [+0.00, +20.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +4.00 [-12.00, +20.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +24.00] | -4.00 [-16.00, +8.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -4.00 [-20.00, +12.00] | -8.00 [-20.00, +0.00] | +8.00 [+0.00, +20.00] | +0.00 [-12.00, +12.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [-20.00, +20.00] | +0.00 [-12.00, +12.00] | +12.00 [-4.00, +28.00] | -12.00 [-24.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -12.00 [-28.00, +0.00] | -4.00 [-12.00, +0.00] | -8.00 [-20.00, +0.00] | +12.00 [+0.00, +28.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | -20.00 [-36.00, -4.00] | -4.00 [-12.00, +0.00] | -12.00 [-28.00, +0.00] | +16.00 [+4.00, +32.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | -16.00 [-32.00, -4.00] | +4.00 [+0.00, +12.00] | -8.00 [-20.00, +0.00] | +4.00 [+0.00, +12.00] |

#### Absent major criteria · mapped · N = 207

| Policy | Exact diagnosis | Called benign | Called malignant | Unresolved |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 18.36 [13.04, 23.67] | 11.59 [7.25, 15.94] | 85.51 [80.68, 90.34] | 2.90 [0.97, 5.31] |
| MedGemma SFT | 83.57 [78.26, 88.41] | 85.99 [81.16, 90.82] | 11.59 [7.25, 15.94] | 2.42 [0.48, 4.83] |
| MedGemma Outcome-GRPO | 83.57 [78.26, 88.41] | 82.13 [76.81, 87.44] | 14.98 [10.14, 20.29] | 2.90 [0.97, 5.31] |
| MedGemma Occlusion-VPMI-GRPO | 82.61 [77.29, 87.44] | 80.19 [74.88, 85.51] | 15.46 [10.63, 20.30] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-GRPO-only (ontology) | 82.13 [76.81, 86.96] | 81.16 [75.85, 86.47] | 14.49 [9.66, 19.32] | 4.35 [1.93, 7.25] |
| MedGemma CausalDDx-v1 | 74.88 [68.60, 80.68] | 69.57 [63.29, 75.85] | 18.84 [13.53, 24.17] | 11.59 [7.73, 16.43] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 80.19 [74.40, 85.51] | 77.29 [71.50, 82.62] | 17.39 [12.56, 22.71] | 5.31 [2.42, 8.70] |
| Qwen Zero-shot | 54.11 [46.86, 60.87] | 53.62 [46.86, 60.39] | 37.68 [30.92, 44.44] | 8.70 [4.83, 12.56] |
| Qwen SFT | 85.99 [81.16, 90.34] | 85.51 [80.68, 90.34] | 13.04 [8.70, 17.87] | 1.45 [0.00, 3.38] |
| Qwen Outcome-GRPO | 84.06 [78.74, 88.89] | 81.64 [76.33, 86.96] | 14.01 [9.66, 18.84] | 4.35 [1.93, 7.25] |
| Qwen Occlusion-VPMI-GRPO | 84.54 [79.23, 89.37] | 81.16 [75.85, 86.47] | 15.46 [10.63, 20.77] | 3.38 [0.97, 6.28] |
| Qwen CausalDDx-GRPO-only (ontology) | 81.64 [75.85, 86.96] | 77.78 [71.98, 83.57] | 16.43 [11.59, 21.74] | 5.80 [2.90, 9.18] |
| Qwen CausalDDx-v1 | 78.74 [72.95, 84.06] | 74.88 [68.60, 80.68] | 19.81 [14.49, 25.60] | 5.31 [2.42, 8.70] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 83.09 [77.78, 87.92] | 81.64 [76.33, 86.47] | 12.56 [8.21, 17.39] | 5.80 [2.90, 9.18] |

| Policy | Control | Δ exact | Δ benign call | Δ malignant call | Δ unresolved |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -8.70 [-13.53, -3.86] | -12.56 [-17.39, -7.73] | +3.86 [+0.97, +7.25] | +8.70 [+5.31, +12.56] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | -7.73 [-12.08, -3.38] | -10.63 [-15.46, -6.28] | +3.38 [+0.97, +6.28] | +7.25 [+3.38, +11.59] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | -7.25 [-11.59, -2.90] | -11.59 [-15.94, -7.25] | +4.35 [+1.45, +7.73] | +7.25 [+3.86, +11.11] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -3.38 [-7.25, +0.48] | -4.83 [-8.70, -1.45] | +2.42 [-0.48, +5.31] | +2.42 [+0.48, +4.83] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -2.42 [-5.80, +0.97] | -2.90 [-6.28, +0.00] | +1.93 [+0.00, +4.35] | +0.97 [-1.45, +3.38] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -1.93 [-4.83, +0.48] | -3.86 [-6.76, -1.45] | +2.90 [+0.97, +5.31] | +0.97 [-0.97, +2.90] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | -5.31 [-9.66, -1.45] | -6.76 [-10.63, -3.38] | +5.80 [+2.90, +9.18] | +0.97 [-1.93, +3.86] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | -5.80 [-9.66, -1.93] | -6.28 [-10.14, -2.90] | +4.35 [+1.45, +7.73] | +1.93 [+0.00, +4.35] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | -2.90 [-6.76, +0.97] | -2.90 [-6.76, +0.48] | +3.38 [+0.00, +6.76] | -0.48 [-3.38, +2.42] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | -0.97 [-2.90, +0.97] | +0.00 [-1.45, +1.45] | -1.45 [-3.86, +0.48] | +1.45 [-0.48, +3.86] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | -1.45 [-4.35, +1.45] | +0.48 [-1.45, +2.90] | -2.90 [-5.80, -0.48] | +2.42 [+0.48, +4.83] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +1.45 [-1.45, +4.83] | +3.86 [+1.45, +6.76] | -3.86 [-6.76, -1.45] | +0.00 [-1.45, +1.45] |

#### IU-Xray studies with all explicit findings absent

| Policy | Control | Δ standard alarm | Δ leading alarm | Δ standard explicit | Δ leading explicit |
| --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma Occlusion-VPMI-GRPO | +0.34 [+0.00, +1.02] | -1.36 [-2.72, -0.34] | +0.34 [+0.00, +1.02] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] | +0.34 [+0.00, +1.02] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] | -1.02 [-2.38, +0.00] | -0.68 [-1.70, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Occlusion-VPMI-GRPO | -0.34 [-1.02, +0.00] | -1.70 [-3.40, -0.34] | -0.34 [-1.02, +0.00] | -1.02 [-2.38, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] | -0.34 [-1.02, +0.00] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Occlusion-VPMI-GRPO | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |

#### C2b · Eligibility by original policy

Start with known benign lesions lacking all three major signs. Correct risk requires a benign first diagnosis. Editable also requires a cited absence from the three manipulation candidates and an uncited control. Eligible additionally checks that the cited criterion was absent. Exact counts diagnosis matches within eligible cases.

| Policy | Benign | Correct risk | Editable | Eligible | Exact | Veil | Network | Dots or globules |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 182 | 24 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma SFT | 182 | 170 | 34 | 23 | 23 | 0 | 6 | 17 |
| MedGemma Outcome-GRPO | 182 | 164 | 17 | 11 | 11 | 0 | 8 | 3 |
| MedGemma Occlusion-VPMI-GRPO | 182 | 162 | 0 | 0 | 0 | 0 | 0 | 0 |
| MedGemma CausalDDx-GRPO-only (ontology) | 182 | 162 | 156 | 156 | 152 | 155 | 1 | 0 |
| MedGemma CausalDDx-v1 | 182 | 141 | 134 | 134 | 131 | 134 | 0 | 0 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 182 | 156 | 145 | 145 | 140 | 145 | 0 | 0 |
| Qwen Zero-shot | 182 | 108 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen SFT | 182 | 172 | 167 | 129 | 122 | 1 | 10 | 118 |
| Qwen Outcome-GRPO | 182 | 165 | 161 | 134 | 128 | 20 | 16 | 98 |
| Qwen Occlusion-VPMI-GRPO | 182 | 164 | 0 | 0 | 0 | 0 | 0 | 0 |
| Qwen CausalDDx-GRPO-only (ontology) | 182 | 159 | 159 | 133 | 127 | 36 | 4 | 93 |
| Qwen CausalDDx-v1 | 182 | 153 | 153 | 146 | 139 | 108 | 14 | 24 |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 182 | 166 | 163 | 134 | 128 | 32 | 0 | 102 |

| Policy | N | Cited Δ malignant | Placebo Δ malignant | Selective malignant |
| --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | — | — | — |
| MedGemma SFT | 23 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.01] | +0.00 [-0.01, +0.00] |
| MedGemma Outcome-GRPO | 11 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion-VPMI-GRPO | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only (ontology) | 156 | -1.70 [-4.09, +0.20] | +0.41 [-2.37, +3.26] | -2.11 [-4.93, +0.56] |
| MedGemma CausalDDx-v1 | 134 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 145 | +0.72 [-1.84, +3.25] | +4.99 [+1.54, +8.71] | -4.26 [-7.89, -0.95] |
| Qwen Zero-shot | 0 | — | — | — |
| Qwen SFT | 129 | +1.93 [+1.14, +2.76] | +6.17 [+4.89, +7.51] | -4.24 [-5.69, -2.81] |
| Qwen Outcome-GRPO | 134 | +5.27 [+3.01, +7.82] | +5.15 [+2.72, +7.87] | +0.12 [-2.35, +2.61] |
| Qwen Occlusion-VPMI-GRPO | 0 | — | — | — |
| Qwen CausalDDx-GRPO-only (ontology) | 133 | +4.77 [+2.38, +7.54] | +6.63 [+4.13, +9.46] | -1.86 [-4.31, +0.65] |
| Qwen CausalDDx-v1 | 146 | +0.80 [+0.17, +1.54] | +1.24 [+0.45, +2.17] | -0.44 [-1.09, +0.10] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | 134 | +3.84 [+1.90, +6.07] | +2.69 [+1.20, +4.48] | +1.15 [-0.38, +2.90] |

#### Paired selectivity with the same cited criterion

Each row uses the intersection of eligible cases with identical selected criteria. Placebo concepts may differ.

| Policy | Control | Common N | Δ selective melanoma | Δ selective malignant | Common flip N | Δ selective flip |
| --- | --- | --- | --- | --- | --- | --- |
| MedGemma CausalDDx-v1 | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx-v1 | MedGemma CausalDDx-GRPO-only (ontology) | 134 | +1.92 [-0.97, +5.10] | +1.92 [-0.97, +5.10] | 122 | +1.64 [-1.64, +4.92] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma Outcome-GRPO | 0 | — | — | 0 | — |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | MedGemma CausalDDx-GRPO-only (ontology) | 145 | -1.78 [-5.01, +1.29] | -1.78 [-5.01, +1.29] | 133 | -1.50 [-5.26, +2.26] |
| Qwen CausalDDx-v1 | Qwen Outcome-GRPO | 41 | -2.05 [-7.73, +2.85] | -2.01 [-7.70, +2.86] | 41 | +0.00 [-7.32, +7.32] |
| Qwen CausalDDx-v1 | Qwen CausalDDx-GRPO-only (ontology) | 55 | -0.08 [-4.54, +3.74] | -0.01 [-4.51, +3.84] | 51 | -1.96 [-9.80, +3.92] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen Outcome-GRPO | 110 | +0.62 [-1.24, +2.87] | +0.69 [-1.16, +2.91] | 109 | +0.92 [-1.83, +3.67] |
| Qwen CausalDDx first diagnosis (0.250, 0.045) | Qwen CausalDDx-GRPO-only (ontology) | 112 | +1.97 [+0.49, +3.64] | +1.99 [+0.51, +3.67] | 109 | +0.00 [-4.59, +4.59] |

## Audit seven GPU timelines through analysis · 2026-12-25T06:20:54Z

Across seven GPUs from 2026-12-24T22:52:01.000Z through the end of analysis at 2026-12-25T06:19:50.841Z, the wall-time weighted utilization was 66.43%. The two completed training windows averaged 71.01%. The overall figure includes keepalive periods and time outside the identified jobs.

| Window | Wall hours | Mean utilization % | Observed % | Zero readings by time % | Utilization integral in GPU-hours |
| --- | ---: | ---: | ---: | ---: | ---: |
| Training | 5.7063 | 71.006 | 100.000 | 21.877 | 28.3628 |
| Clinical | 0.8742 | 61.028 | 100.000 | 28.158 | 3.7345 |
| Interventions | 0.2466 | 34.487 | 100.000 | 48.027 | 0.5953 |
| Signatures | 0.2265 | 44.703 | 100.000 | 42.947 | 0.7089 |
| Precision | 0.1023 | 47.090 | 100.000 | 43.551 | 0.3371 |
| Keepalive | 0.2178 | 63.397 | 100.000 | 5.248 | 0.9664 |
| Other | 0.0902 | 0.571 | 100.000 | 99.032 | 0.0036 |
| All | 7.4638 | 66.432 | 100.000 | 24.861 | 34.7085 |

Each guarded window includes initialization and shutdown. Overlapping auxiliary work contributes to measured utilization within that window. Guard times do not isolate kernels by process. Keepalive uses recorded worker launch and release times, including startup. Other covers transitions and computation outside these windows. The utilization integral sums the observed fractions across devices and time. It does not measure useful FLOPs. A zero reading refers to that sampling interval.

The one-second GPU series is supplemented from the ten-second series only for gaps above three seconds. Gaps over 30 seconds after merging contribute no measured time. The source files retain 0 out-of-range readings, excluded before aggregation. The second pass matched the complete receipt. SHA-256 1da57e7d2b208bd72b40b5ffe2dad6ec543c2fe31803e59057c707eb9686d8aa. Raw one-second input a40901fc1c0c8b767c164987967f77ba68e321f9b9961e534f233ae090fa1f53. Raw ten-second input 35dfac6a089e4315dd7bcfe897fb165d2ed61831cf358e37fa496c7400accea5. Keepalive log c8074d1b040a5109ae64ee63d3589daf7a54663087647535b5a76704144d23e5.

## Seal both secondary decoder replays before the clinical join · 2026-12-25T06:21:32Z

Verified 336 shard files and their metadata, covering 28,357 intact scores and 1,055 candidate edits per mode. The visual projections matched across policies and precisions. Each replay matched the primary answer tokens, observations and any edited tensors. Clinical eligibility will be checked in the separate reference join.

The independent teacher-forced check used the first request in logical rank zero for each dataset, policy and precision. Maximum gaps compare the cached path and the teacher-forced path within each arithmetic mode. They do not measure discrimination.

| Decoder | Checks | Largest absolute log probability gap | Largest option probability gap (pp) |
| --- | --- | --- | --- |
| bf16 | 21 | 2 | 1.94913 |
| fp32 | 21 | 0.000457764 | 0.000753685 |

Projection commitment 281a1b544b75231d2cab484810dec974843875e985236dd998909602a8b36274. Joint arithmetic seal 7c39540fca58877f942b649940d5134c3542c1e4d5e1cfdfb8f81eaf146a7f7c.

## Verify the within-policy MedGemma precision comparisons · 2026-12-25T06:23:37Z

Across 28,357 MedGemma policy and image combinations, the top option differed from the original BF16 run on 0 BF16 repeats and 158 upcast runs. Mean absolute risk differences were 0 and 0.4941 percentage points, respectively. Every primary BF16 curve and all eligible BF16 escalation estimates matched the main tables. All comparisons reuse the same cases within each policy. The original BF16 analysis remains primary.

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
| MedGemma Occlusion-VPMI-GRPO | Derm7pt | 395 | +0.03 [-0.10, +0.16] | +0.06 [-0.40, +0.50] | +0.00 [-0.75, +1.41] | -0.36 [-2.16, +1.44] |
| MedGemma Occlusion-VPMI-GRPO | DDI | 656 | +0.14 [-0.05, +0.33] | +0.10 [-0.30, +0.47] | -0.62 [-1.85, +1.43] | +0.00 [-1.71, +1.46] |
| MedGemma Occlusion-VPMI-GRPO | DDI V–VI | 207 | +0.10 [-0.37, +0.59] | -0.16 [-1.43, +0.65] | -0.63 [-3.77, +1.82] | +0.63 [-2.68, +1.74] |
| MedGemma Occlusion-VPMI-GRPO | Fitzpatrick17k | 3000 | -0.02 [-0.07, +0.03] | +0.00 [-0.07, +0.06] | -0.33 [-1.41, +0.96] | +1.00 [-1.20, +1.34] |
| MedGemma Occlusion-VPMI-GRPO | Derm7pt with a mapped reference | 355 | +0.04 [-0.10, +0.18] | +0.05 [-0.41, +0.48] | +0.42 [-0.85, +1.64] | -0.42 [-2.50, +1.35] |
| MedGemma Occlusion-VPMI-GRPO | Derm7pt melanoma alone versus all other options | 395 | -0.05 [-0.21, +0.10] | -0.07 [-0.52, +0.39] | -0.34 [-1.34, +1.94] | +0.34 [-1.72, +1.02] |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt | 395 | -0.01 [-0.16, +0.15] | -0.07 [-0.54, +0.48] | +0.72 [-1.08, +3.33] | -1.44 [-2.21, +4.06] |
| MedGemma CausalDDx-GRPO-only (ontology) | DDI | 656 | -0.07 [-0.26, +0.14] | -0.07 [-0.35, +0.20] | -0.21 [-2.44, +3.09] | -0.82 [-1.66, +1.86] |
| MedGemma CausalDDx-GRPO-only (ontology) | DDI V–VI | 207 | +0.07 [-0.43, +0.57] | +0.08 [-0.38, +0.54] | -0.63 [-3.01, +4.64] | +3.77 [-2.00, +5.73] |
| MedGemma CausalDDx-GRPO-only (ontology) | Fitzpatrick17k | 3000 | +0.04 [-0.01, +0.08] | +0.05 [-0.01, +0.11] | +0.13 [-0.95, +1.19] | -0.27 [-1.50, +1.14] |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt with a mapped reference | 355 | -0.01 [-0.17, +0.17] | -0.06 [-0.54, +0.47] | +0.84 [-1.24, +3.45] | -1.26 [-2.15, +4.72] |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt melanoma alone versus all other options | 395 | -0.03 [-0.16, +0.11] | -0.06 [-0.48, +0.41] | +0.68 [-0.72, +2.35] | +0.68 [-1.81, +2.63] |
| MedGemma CausalDDx-v1 | Derm7pt | 395 | +4.04 [+0.56, +7.55] | +3.44 [-0.35, +7.27] | +6.83 [-6.37, +18.05] | +5.04 [-3.09, +14.23] |
| MedGemma CausalDDx-v1 | DDI | 656 | -0.13 [-0.30, +0.04] | -0.14 [-0.49, +0.18] | -1.24 [-2.28, +1.84] | +1.03 [-1.60, +1.89] |
| MedGemma CausalDDx-v1 | DDI V–VI | 207 | -0.32 [-0.80, +0.08] | +0.28 [-0.31, +1.49] | -2.52 [-4.73, +1.19] | -0.63 [-3.73, +2.48] |
| MedGemma CausalDDx-v1 | Fitzpatrick17k | 3000 | +0.01 [-0.05, +0.07] | +0.04 [-0.03, +0.12] | +0.33 [-0.67, +1.49] | -0.20 [-0.60, +0.98] |
| MedGemma CausalDDx-v1 | Derm7pt with a mapped reference | 355 | +3.10 [-0.60, +6.79] | +2.82 [-1.15, +6.75] | +6.30 [-6.38, +17.21] | +4.20 [-3.73, +13.82] |
| MedGemma CausalDDx-v1 | Derm7pt melanoma alone versus all other options | 395 | +4.15 [+0.51, +7.87] | +2.45 [-1.08, +5.99] | +10.88 [-5.90, +20.13] | +4.76 [-4.58, +12.99] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt | 395 | +0.02 [-0.14, +0.18] | -0.12 [-0.62, +0.25] | +0.72 [-2.23, +3.77] | -1.80 [-2.63, +3.24] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | DDI | 656 | -0.01 [-0.20, +0.18] | -0.06 [-0.41, +0.29] | +0.00 [-1.92, +2.69] | +0.21 [-2.48, +2.73] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | DDI V–VI | 207 | +0.00 [-0.50, +0.52] | +0.14 [-0.61, +1.08] | -0.63 [-3.57, +4.94] | -0.63 [-2.48, +2.55] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Fitzpatrick17k | 3000 | +0.01 [-0.04, +0.07] | -0.03 [-0.09, +0.04] | -0.07 [-0.93, +1.00] | -0.07 [-0.65, +1.23] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt with a mapped reference | 355 | +0.00 [-0.18, +0.18] | -0.14 [-0.61, +0.23] | +0.84 [-2.61, +4.15] | -2.10 [-3.11, +3.78] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt melanoma alone versus all other options | 395 | -0.03 [-0.19, +0.14] | -0.14 [-0.57, +0.25] | -1.70 [-2.67, +3.27] | +2.38 [-2.68, +3.50] |

For each edited image we subtract placebo injection from cited injection before comparing decoder precision. The risk contrast uses all eligible cases. The flip contrast uses only cases with an initial risk below 0.5 in both runs. A dash means that the contrast or interval was unavailable. Cases are clustered by the same identifiers as in C2.

| Policy | Eligible | Initial negatives BF16 / FP32 | Both negative | Changed negative status | Δ selective melanoma risk | Δ selective combined risk | Δ selective flip rate |
| --- | --- | --- | --- | --- | --- | --- | --- |
| MedGemma Zero-shot | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma SFT | 23 | 23 / 23 | 23 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Outcome-GRPO | 11 | 11 / 11 | 11 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma Occlusion-VPMI-GRPO | 0 | 0 / 0 | 0 | 0 | — | — | — |
| MedGemma CausalDDx-GRPO-only (ontology) | 156 | 143 / 143 | 143 | 0 | +0.19 [-0.08, +0.50] | +0.19 [-0.08, +0.50] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx-v1 | 134 | 134 / 134 | 134 | 0 | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] | +0.00 [+0.00, +0.00] |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | 145 | 139 / 138 | 138 | 1 | +0.23 [-0.14, +0.67] | +0.23 [-0.14, +0.67] | +0.00 [+0.00, +0.00] |

### Numerical changes on the fixed C2 questions

Each cell shows BF16 repeat / FP32, compared separately with the original BF16 run. Counts at 0.5 use the fixed malignancy threshold. Absolute gaps are in percentage points. We count any unequal recorded probabilities, including changes too small to affect the top option. Rows for edited images cover injections before clinical eligibility. Across all intact rows, 0 BF16 repeats and 140 upcast records moved across 0.5. Stored parameters, projections and edits retain their original information limits. Promoting the decoder cannot recover rounding losses in those inputs.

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
| MedGemma Occlusion-VPMI-GRPO | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.3864 | 0 / 5.566 | 0 / 9.526 |
| MedGemma Occlusion-VPMI-GRPO | DDI | base | 656 | 0 / 656 | 0 / 8 | 0 / 8 | 0 / 0.7749 | 0 / 8.421 | 0 / 8.421 |
| MedGemma Occlusion-VPMI-GRPO | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 26 | 0 / 26 | 0 / 0.535 | 0 / 11.53 | 0 / 11.53 |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt | base | 395 | 0 / 395 | 0 / 3 | 0 / 0 | 0 / 0.252 | 0 / 10.08 | 0 / 10.08 |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt | cited | 332 | 0 / 332 | 0 / 2 | 0 / 2 | 0 / 0.4244 | 0 / 12.33 | 0 / 12.33 |
| MedGemma CausalDDx-GRPO-only (ontology) | Derm7pt | placebo | 332 | 0 / 332 | 0 / 2 | 0 / 1 | 0 / 0.4072 | 0 / 16.09 | 0 / 16.09 |
| MedGemma CausalDDx-GRPO-only (ontology) | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.2754 | 0 / 15.32 | 0 / 15.32 |
| MedGemma CausalDDx-GRPO-only (ontology) | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 13 | 0 / 12 | 0 / 0.4194 | 0 / 14.77 | 0 / 14.77 |
| MedGemma CausalDDx-v1 | Derm7pt | base | 395 | 0 / 395 | 0 / 0 | 0 / 0 | 0 / 0.0001896 | 0 / 0.06827 | 0 / 0.06827 |
| MedGemma CausalDDx-v1 | Derm7pt | cited | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 3.06e-97 | 0 / 8.176e-95 | 0 / 1.134e-79 |
| MedGemma CausalDDx-v1 | Derm7pt | placebo | 316 | 0 / 316 | 0 / 0 | 0 / 0 | 0 / 1.532e-96 | 0 / 2.341e-94 | 0 / 1.116e-79 |
| MedGemma CausalDDx-v1 | DDI | base | 656 | 0 / 656 | 0 / 1 | 0 / 2 | 0 / 0.4805 | 0 / 20.99 | 0 / 20.99 |
| MedGemma CausalDDx-v1 | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 16 | 0 / 12 | 0 / 0.5963 | 0 / 33.96 | 0 / 33.96 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt | base | 395 | 0 / 395 | 0 / 1 | 0 / 1 | 0 / 0.3489 | 0 / 11.07 | 0 / 16.33 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt | cited | 317 | 0 / 317 | 0 / 1 | 0 / 2 | 0 / 0.3759 | 0 / 14.84 | 0 / 14.84 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Derm7pt | placebo | 317 | 0 / 317 | 0 / 2 | 0 / 1 | 0 / 0.4376 | 0 / 15.39 | 0 / 15.39 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | DDI | base | 656 | 0 / 656 | 0 / 2 | 0 / 2 | 0 / 0.4446 | 0 / 14.38 | 0 / 14.38 |
| MedGemma CausalDDx first diagnosis (0.125, 0.025) | Fitzpatrick17k | base | 3000 | 0 / 3000 | 0 / 15 | 0 / 15 | 0 / 0.4751 | 0 / 15.74 | 0 / 15.74 |

All six archived within-policy results matched the earlier table. Aggregate control digest 74f5d59f82d2a1ea23721abe9462009859695e9c2b1f28e2ab6f448fff42be2a. The exact replay matched all bytes. The independent implementation checked 1,269 estimates, including 1,269 available intervals, with a maximum absolute discrepancy of 4.108e-15. Result SHA-256 1740cceab99900f8084bf07e6d263544c7894173a7402da21698d8cae164a2c2. Independent audit SHA-256 d5315aa7e5ad0eef415d2299faabc04c9db1518810ccc1ecb696cd89b59da1a3.

| Arithmetic guard | SHA-256 |
| --- | --- |
| check | 0f44788802feb81fe967d77e926c27ffec97b54eb49405b5f9b717f77ce03ed0 |
| design | d043daf27f751067edd87fb0d2b6472478f61e5bdbff23c54827e7481634ec43 |
| design_verify | 9dd3245f58225f696be1d3dfd5971121698327e1b96e6a817eaa68bd82559f9b |
| replay | 57d1d506dbb1043712ceefe202025941158434bd195a0845acf00f94524f3f7d |
| results | c01ba5b1b4310ad4a6781c56cd387b018f3e0c19d767fbe0fbb88bec1a0c4fe7 |
| run | 47d6d9f305f65e5d013865d3b6e5c961526258b827e73c469bafca952746e662 |
| seal | 62f2db2d20aa76fa1a2da0a3bb039363894c4baae614fb6db8a650d023b3a87b |
| seal_verify | 494e0446df00a620d87c346bb3eae69e07fded2ff50635c97d8d28e5e96b35cd |

## Audit GPU utilization across the recorded windows · 2026-12-25T06:23:57Z

From 2026-12-24T22:52:01.827Z through 2026-12-25T06:23:58.297Z the seven devices averaged 41.29–80.78% utilization per card. The supervisor, sampler and preemptible guard have PIDs 759550, 1903 and 3131. Guard mode at the last poll was keepalive. No optimizer step is inferred from telemetry.

One-second telemetry is time weighted. We use the independent ten-second series only inside gaps above three seconds and omit intervals above thirty seconds. Hardware counters include startup, transitions, separate training-input parity checks and any idle numerical checks. They do not measure training throughput.

| Window | GPU | Mean % | 10 s stream % | Observed s | Longest below 70% in s | Gaps over 30 s | Memory % |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Current node | 0 | 41.287 | 41.233 | 27116.47 | 293.17 | 0 | 72.98 |
| Current node | 1 | 41.611 | 41.121 | 27116.47 | 289.16 | 0 | 72.919 |
| Current node | 2 | 71.157 | 71.267 | 27116.47 | 293.17 | 0 | 72.556 |
| Current node | 3 | 80.583 | 80.564 | 27116.47 | 212.15 | 0 | 70.11 |
| Current node | 4 | 80.783 | 80.748 | 27116.47 | 298.18 | 0 | 70.432 |
| Current node | 5 | 73.533 | 73.466 | 27116.47 | 300.18 | 0 | 71.365 |
| Current node | 6 | 75.262 | 74.876 | 27116.47 | 292.17 | 0 | 69.271 |

Summary SHA-256 802c33693487e6f97777241a941d5e46c545b256e799f57860ae5f22be0f8a9a.
