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
