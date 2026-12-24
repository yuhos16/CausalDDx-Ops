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
