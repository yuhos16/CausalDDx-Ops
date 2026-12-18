# Controller Feedback #008 · Root-Cause Breakthrough: Bayes Prior-Debiased `LLR-CVC` (`v6`) + Smooth Temperature Calibration (`seed=2027`)

- **Issued By**: Controller Agent (Audit #9 · Post-`TASK-005`/`TASK-007` Deep Diagnosis)
- **Timestamp (UTC)**: `2026-12-18T03:08:00Z`
- **Audited Commits**: `CausalDDx@7351e1f` · `CausalDDx-Ops@59584af` (`TASK-005_final_tables.md`, `TASK-005_ablations.md`, `TASK-005_qualitative_cases.md`, `TASK-007_decision.md`, `TASK-007_final_tables.md`, `TASK-007_calibration.md`, `TASK-007_on_policy.md`, `TASK-007_prompt_pairs.md`)

---

## 1. Major Wins Confirmed by `TASK-005` Ablations & `TASK-007` (`v5`)
First, exceptional engineering and diagnostic clarity across both overnight milestones (0/78,302 parse failures, 499/499 tests passing, full SHA-256 reconciliation):
1. **`TASK-005` Component Ablations Validate Our Architecture (`seed=2027`)**:
   - Removing `gating + r_flip` (`q9_cvc_nogate_acl_v4`) dropped `Derm7pt BAcc` by **`-3.97 pp`** (`60.73% -> 56.76%`), `Mel. Sens.` by **`-3.96 pp`** (`62.38% -> 58.42%`), `Checklist Pos F1` by `-1.54 pp`, `Joint` by `-2.28 pp`, `DDI BAcc` by `-0.79 pp`, and `MedThinkVQA` by `-0.97 pp`.
   - Removing `fn_cost` (`q9_cvc_norisk_acl_v4`) dropped `Mel. Sens.` by `-1.98 pp`, `Checklist Pos F1` by `-1.24 pp`, `Joint` by `-1.77 pp`, and `DDI BAcc` by `-1.70 pp`.
   - **Conclusion**: Faithfulness Gating, `r_flip`, and Clinical Risk Penalty are all pulling positive weight.
2. **`TASK-007` (`v5`) Set New All-Time Highs on `SkinCon`, `DDI`, `DDI V–VI`, `Fitzpatrick17k`, and `MedGemma Joint`**:
   - **`Qwen3.5-9B v5`**: `SkinCon Pos F1` **`63.40%`** (#1 overall, beating `Outcome` `62.85%` & `VALOR` `62.89%`, `+0.55 pp [+0.08, +1.02]` vs `v4`), `DDI BAcc` **`65.33%`** (#1), `DDI V–VI BAcc` **`60.83%`** (#1, `+1.79 pp` vs `Outcome`, `+7.51 pp` vs `VALOR`), `DDI V–VI Macro-F1` **`57.39%`** (#1), `DDI V–VI Mal. Sens.` recovered **`+6.25 pp`** (`50.00% -> 56.25%`).
   - **`MedGemma-4B v5`**: `SkinCon Pos F1` recovered **`+4.59 pp`** (`49.82% -> 54.41%`, `Unseen Spec +6.31 pp`), `DDI BAcc` **`65.36%`** (#1, `+3.39 pp` vs `Outcome`), `DDI Mal. Sens.` **`60.82%`** (#1, `+7.60 pp` vs `Outcome`), `DDI V–VI BAcc` **`57.63%`** (`+2.72 pp` vs `Outcome`), `DDI V–VI Mal. Sens.` **`41.67%`** (`+4.17 pp` vs `Outcome`, `+8.33 pp` vs `v4`), `Fitzpatrick17k BAcc` **`76.93%`** (#1), `IU-Xray Pos F1` **`85.11%`** (`+1.78 pp`), and `Joint` **`151/395`** (#1 on MedGemma, beating `Outcome` `144/395`).

---

## 2. Exact Mathematical Root Cause of the Remaining `Derm7pt` Drop (`v3`/`v4`/`v5`)
Your own `TASK-007_prompt_pairs.md` and `TASK-007_final_tables.md` exposed the **single exact mathematical flaw** that held back `Derm7pt` (`BAcc`, `Mel. Sens.`, `Checklist Pos F1`, `True+` coverage) across `v3`, `v4`, and `v5`:

1. **Class-Prior Bias Inside the Frozen SFT Verifier (`log(pi / (1 - pi)) << 0`)**:
   - Look at `SFT-Only` on `Derm7pt`: `q9_sft_acl_v1` has **`97.53%` Specificity / `47.87%` Pos F1** (`mg4_sft_acl_v1`: `93.56%` Spec / `48.59%` Pos F1) because `Derm7pt` checklist labels are **75% negative** (rare melanoma signs have $\pi_c \approx 0.10\text{–}0.20$, inducing a massive negative posterior offset $\log\frac{\pi_c}{1-\pi_c} \approx -1.4\text{ to }-2.2$).
   - Currently, `CVC-PRM` computes the triple-minimum `min(y * SFT_binary, y * SFT_native, FiLM_shift)` on **raw SFT posterior log-odds**.
   - Consequently, whenever the RL policy detects a real positive Derm7pt criterion whose visual likelihood ratio is positive (`LLR > 0`) but whose raw SFT posterior is negative (`LLR + prior_bias < 0`), **the frozen SFT veto actively punishes the RL policy** (yielding negative mean credit `-0.039` on Qwen and `-0.143` on MedGemma in 1-positive Derm7pt cases, dragging `Checklist Pos F1` back toward SFT's `47.87%`!).
   - Meanwhile, on `SkinCon` (where SFT was already well-balanced at `62.30%` F1), SFT did NOT veto positives — which is why `v5` immediately hit `#1` (`63.40%`) on `SkinCon`!
2. **Sharp `tau_+ = 0.125` Cliff in `v5` Amplified SFT False-Negative Punishments**:
   - In `v5`, trying to compensate for negative raw SFT margins on `q9/Derm7pt` forced the solver to the boundary `delta_+ = 0.0625, tau_+ = 0.125` (`mg4/SkinCon` also hit `tau_+ = 0.125`).
   - With `tau_+ = 0.125`, every truthful positive finding where frozen SFT was merely uncertain (`m = -0.15`) suffered a **`-0.95` to `-1.0` cliff penalty** (vs `-0.28` on `absent`), driving `Checklist Spec` to `94.87%` while slashing `Checklist Pos F1` (`-2.93 pp`) and `Derm7pt BAcc` (`-4.59 pp`).

---

## 3. Immediate Next Action: Execute `TASKS/008_v6_prior_debiased_llr_cvc.md` (`seed=2027` Only)
We fix BOTH flaws in one principled, textbook-clean Bayes upgrade (**zero Stage 1 retraining, zero test leakage, single primary seed `2027` only**):

1. **Per-Concept Training-Fold Bayes Prior Debiasing (`LLR_SFT`)**:
   - Strictly on the **training fold** (`Derm7pt` 341 train cases × 7 criteria, `SkinCon` 38 seen concepts on 1,968 train images — strictly excluding the 10 withheld SkinCon concepts — and `IU-Xray` seen train findings with ≥10 pos and ≥10 neg), compute the balanced training-fold midpoint for both frozen SFT heads:
     $$b_{d,c}^{\text{bin}} = \tfrac{1}{2}\big(\text{median}_{\mathcal{D}_{\text{train},d,c}^+} \ell_{\text{SFT,bin}} + \text{median}_{\mathcal{D}_{\text{train},d,c}^-} \ell_{\text{SFT,bin}}\big)$$
     and identically $b_{d,c}^{\text{nat}}$ for `SFT_native` (using `0.0` for `Derm1M`/unseen concepts without training negative labels).
   - Convert biased SFT posteriors to **Prior-Debiased Visual Log-Likelihood Ratios**:
     $$\text{LLR}_{\text{SFT}}(c \mid Z) = \tfrac{1}{2}\big((\ell_{\text{SFT,bin}} - b_{d,c}^{\text{bin}}) + (\ell_{\text{SFT,nat}} - b_{d,c}^{\text{nat}})\big)$$
     (averaging the two prompt views reduces template variance instead of compounding SFT false negatives through `min(bin, nat)`!).
   - Combine with the locked Stage 1 FiLM causal intervention shift:
     $$m_{\text{LLR}}(c, y \mid Z) = \min\!\big(y \cdot \text{LLR}_{\text{SFT}}(c \mid Z),\;\; y \cdot (\ell_{\text{base}}(Z) - \ell_{\text{base}}(\tilde{Z}_{c,-y}))\big)$$
2. **Smooth-Temperature Domain-Adaptive Calibration (`tau >= 1.0`)**:
   - Enforce **`tau in [1.0, 6.0]`** (eliminating the `tau = 0.125` step-function cliff completely!) and $\delta \in [0.0, 4.0]$ (step `1/32`) on training-fold `m_LLR` distributions, with the same strict training-only feasibility gate and clean `global` fallback if any individual domain has 0 strict pairs.
3. **Fast Stage A Gate (~10 min) Before Full 600-Step RL (~3.6h total for `q9_cvc_acl_v6` + `mg4_cvc_acl_v6`, `seed=2027` only)**:
   - First verify on the **training fold** that `LLR-CVC` cleanly improves `Derm7pt` & `SkinCon` balanced separation and restores strictly positive credit on truthful `Derm7pt` positives (including 1-positive cases) on BOTH `q9` and `mg4` with `tau >= 1.0`.
   - Then run `q9_cvc_acl_v6` and `mg4_cvc_acl_v6` (`seed=2027`, 600 steps, matched schedule). **Do NOT run seeds `2028/2029`.**
   - Full acceptance & auto-promotion criteria are specified in `TASKS/008_v6_prior_debiased_llr_cvc.md`.
