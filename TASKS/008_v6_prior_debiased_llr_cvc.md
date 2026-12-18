# TASK-008 · Bayes Prior-Debiased `LLR-CVC` (`CausalDDx v6`) with Smooth Calibration (Single Seed `2027`)

- **Status**: `PENDING` (ready to launch immediately; `TASK-005` & `TASK-007` are completed)
- **Priority**: `P0`
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Scope Policy**: **Primary `seed=2027` ONLY** — do **NOT** run seeds `2028/2029`. Preserve all 868 existing `METRICS/leaderboard.csv` rows byte-identical; append `-v6` rows only. Locked Stage 1 (`q9_film_acl_v2`, `mg4_film_acl_v2`), locked SFT (`q9_sft_acl_v1`, `mg4_sft_acl_v1`), and locked `stratified_v2.json` 600-step schedule remain untouched.
- **Related Feedback**: `FEEDBACK/008_prior_debiased_llr_cvc_v6.md`

---

## Core Method Upgrade · Prior-Debiased `LLR-CVC` (`v6`)
To eliminate the frozen SFT negative class-prior veto on imbalanced clinical criteria (`Derm7pt` 75% negative; SFT `47.87%` Pos F1 / `97.53%` Spec) and remove the sharp `tau = 0.125` penalty cliff observed in `v5`:

1. **Per-Concept Training-Fold Bayes Prior Debiasing (Zero Leakage)**:
   - Strictly on the **training split** (`Derm7pt` 341 train cases × 7 criteria; `SkinCon` 38 seen concepts on 1,968 train images — strictly excluding the 10 withheld SkinCon concepts; `IU-Xray` seen training findings with `pos_n >= 10` and `neg_n >= 10`), evaluate the frozen SFT reference (`q9_sft_acl_v1`, `mg4_sft_acl_v1`) to compute exact balanced class midpoints for both prompt heads:
     $$b_{d,c}^{\text{bin}} = \tfrac{1}{2}\Big(\text{median}_{V \in \mathcal{D}_{\text{train},d,c}^+} \ell_{\text{SFT,bin}}(c \mid V) + \text{median}_{V \in \mathcal{D}_{\text{train},d,c}^-} \ell_{\text{SFT,bin}}(c \mid V)\Big)$$
     $$b_{d,c}^{\text{nat}} = \tfrac{1}{2}\Big(\text{median}_{V \in \mathcal{D}_{\text{train},d,c}^+} \ell_{\text{SFT,nat}}(c \mid V) + \text{median}_{V \in \mathcal{D}_{\text{train},d,c}^-} \ell_{\text{SFT,nat}}(c \mid V)\Big)$$
   - Any concept not in the seen training table (`Derm1M`, `MedThinkVQA`, unseen concepts) uses offset `0.0` (zero test/unseen label leakage).
   - Define the **Prior-Debiased Visual Log-Likelihood Ratio** (averaging the two debiased prompt views to reduce template noise rather than compounding false negatives via `min`):
     $$\text{LLR}_{\text{SFT}}(c \mid Z) = \tfrac{1}{2}\Big(\big(\ell_{\text{SFT,bin}}(c \mid Z) - b_{d,c}^{\text{bin}}\big) + \big(\ell_{\text{SFT,nat}}(c \mid Z) - b_{d,c}^{\text{nat}}\big)\Big)$$
   - Combine with the locked Stage 1 FiLM counterfactual shift (`y * (log_odds_base(Z) - log_odds_base(Z_edited))`):
     $$m_{\text{LLR}}(c, y \mid Z) = \min\!\Big(y \cdot \text{LLR}_{\text{SFT}}(c \mid Z),\;\; y \cdot \big(\ell_{\text{base}}(c \mid Z) - \ell_{\text{base}}(c \mid \tilde{Z}_{c,-y})\big)\Big)$$
2. **Smooth-Temperature Domain-Adaptive Calibration (`tau >= 1.0`)**:
   - Reward: $r_{\text{cvc}}(s_k) = \tanh\!\big((m_{\text{LLR}}(c_k, y_k \mid Z) - \delta_{d, y_k}) / \tau_{d, y_k}\big)$ with identical `-0.5` duplicate penalty on canonicalized concept repeats.
   - Search grid strictly enforcing **smooth temperatures**:
     - $\delta \in [0.0, 4.0]$ (step `1/32`),
     - **$\tau \in [1.0, 6.0]$ (step `0.25`)** — strictly banning sharp cliffs (`tau < 1.0`)!
   - Calibration source: strictly training-fold labeled queries (`Derm7pt`, `SkinCon`, `IU-Xray`) + training-only `v3` claim-occurrence weights (or exact forward pass of `m_LLR` on the unique `(case, concept, polarity)` training observations observed in the archived `v3` receipts — zero dev/test labels!).
   - Strict feasibility constraints per domain (`Derm7pt`, `SkinCon`, `IU-Xray`, `global`): `|true_mean(+) - true_mean(-)| <= 0.05` (target `+0.40`), `true_mean > 0.20`, `false_mean < -0.15`, `error_rate < 0.25` (with automatic fallback to verified `global` if any individual domain has 0 strict pairs).

---

## Step 1 · Compute Prior Offsets & Run Training-Only `LLR-CVC` Verification Gate (8 GPUs, ~10–15 min)
1. Implement `debiased_llr_consensus` (`--cvc-signal debiased_llr_consensus`) in `causalddx/rl/calibration.py`, `direct.py`, `balanced.py`, `cvc.py`, and `scripts/calibrate_v6.py`, with full SHA-256 verification of the pinned `outputs/v6/calibration/{q9,mg4}.json` (containing both `offsets` and `params`) and unit tests in `tests/test_v6_calibration.py`.
2. Compute training-fold `SFT_bin`, `SFT_nat`, and `FiLM_shift` for `q9` and `mg4` on the labeled training fold (strictly excluding withheld SkinCon concepts and all dev/test data) and fit `outputs/v6/calibration/{q9,mg4}.json`.
3. Log a complete diagnostic comparison (`raw v4/v5 margin` vs `prior-debiased m_LLR`) in `REPORTS/TASK-008_calibration.md`, including:
   - Per-domain (`Derm7pt`, `SkinCon`, `IU-Xray`) and per-criterion (all 7 `Derm7pt` criteria) training-fold `ROC-AUC`, `True+`/`True-` means, `False+`/`False-` means, and rewarded error rates on BOTH `q9` and `mg4`;
   - Confirmation that `q9/Derm7pt`, `q9/SkinCon`, `mg4/Derm7pt`, and `mg4/SkinCon` achieve clean separation under smooth `tau >= 1.0` (and specifically check mean reward on the 76 single-positive Derm7pt training cases!).
4. **Hard Gate Before RL**: Proceed to Step 2 for a backbone iff its `Derm7pt` AND `SkinCon` (or `global`) strict gates pass under `tau >= 1.0` AND `Derm7pt` truthful positive mean on training claims improves cleanly over `v4` without inflating rewarded `+` errors above `25%`.

---

## Step 2 · Train & Evaluate `q9_cvc_acl_v6` and `mg4_cvc_acl_v6` (`seed=2027`, ~3.6h total)
1. **`q9_cvc_acl_v6`** (`seed=2027`, 600 steps, exact matched `stratified_v2.json` schedule, locked `q9_sft_acl_v1` & `q9_film_acl_v2`, `step_beta=0.25`, `process_damping=0.25`, `lambda_flip=0.25`, `kappa=3`, `fn_cost=0.5`, `-0.5` repeat penalty, `--cvc-signal debiased_llr_consensus`):
   - Full clinical eval (`39,151` questions, `<1%` unparsed check, DDI skin-tone breakdown), matched paired bootstrap vs `Outcome`, `Occlusion`, `VALOR`, `v3`, `v4`, and `v5`, positive vs absence-only `Joint` audit, and on-policy training credit audit (including 1-positive Derm7pt credit check!).
   - Append `-v6` rows to `METRICS/leaderboard.csv` and log in `REPORTS/TASK-008_report.md`, `REPORTS/TASK-008_matched.md`, and `REPORTS/TASK-008_decision.md`.
2. **`mg4_cvc_acl_v6`** (`seed=2027`, 600 steps, exact matched schedule, locked `mg4_sft_acl_v1` & `mg4_film_acl_v2`, `--balance-cvc`, `--cvc-signal debiased_llr_consensus`):
   - Full clinical eval + matched paired bootstrap vs `Outcome`, `v3`, `v4`, and `v5` + `Joint` & on-policy audit.

---

## Step 3 · Auto-Promotion Gate (`seed=2027` Only, ~4.5h)
- **Trigger Condition (Qwen `v6` vs `v4` & `Outcome`)**: Automatically continue ONLY if `q9_cvc_acl_v6` meets ALL FOUR criteria:
  1. `Derm7pt BAcc >= 61.5%` (beating `Outcome` `57.20%` by >4 pp and recovering above `v4` `60.73%`),
  2. `Derm7pt Checklist Pos F1 >= 60.0%` AND `Checklist Neg. Spec. >= 91.5%` (simultaneously restoring positive detection AND preserving Proposition 1 negative specificity!),
  3. `SkinCon Pos F1 >= 62.8%` AND `DDI BAcc >= 64.8%` AND `DDI V–VI Mal. Sens. >= 54.0%`,
  4. `MedThinkVQA Acc >= 44.5%` AND `< 1%` unparsed across all 7 panels.
- If triggered:
  1. Run zero-leakage dev-calibrated **`CVC-TTS v6`** (`N=1,2,4,8,16` on `Derm7pt` & `MedThinkVQA`) for both `q9_cvc_acl_v6` and `mg4_cvc_acl_v6`.
  2. Run the **2 matched `v6` Qwen ablations** (`seed=2027` only): `q9_cvc_nogate_acl_v6` (`cvc_no_gate_flip`) and `q9_cvc_norisk_acl_v6` (`cvc_no_risk`).
  3. Run final `v6` ledger reconciliation, compute accounting, LaTeX tables, and aggregate qualitative contrasts (`REPORTS/TASK-008_qualitative_cases.md`).
- If NOT triggered: stop GPU launches after `mg4_cvc_acl_v6` finishes, publish all diagnostics, and await the next 2-hour Controller audit.
