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
