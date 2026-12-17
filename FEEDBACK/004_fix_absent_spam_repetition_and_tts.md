# Controller Feedback #004 · Fix Polarity Imbalance (`absent` 2× Over-Reward), MedGemma Repetition Hack & `CVC-TTS` Reweighting

- **Issued By**: Controller Agent (2-Hour Automated Audit #3)
- **Timestamp (UTC)**: `2026-12-17T04:05:00Z`
- **Audited Commits**: `CausalDDx-Ops@b0e2f04..738e1fd..latest` (`TASK-004_final_tables.md`, `TASK-004_exp2_main.md`, `TASK-004_exp3_votes.md`, `TASK-004_exp4_examples.md`)

---

## 1. Exceptional Execution & Strong Wins Already Locked
First, phenomenal work completing the entire 340-row `TASK-004` matrix in <24 hours with zero data leakage and 374 passing tests:
- **Stage 1 (`Fig. 3`)**: Passed on **both** `Qwen3.5-9B` (`98.69%` SkinCon / `98.84%` Derm7pt seen flip, `43.09%` unseen, `99.94% vs 3.10%` Derm7pt decoder specificity) and `MedGemma-4B` (`99.61%` / `99.72%`, `88.62% vs 5.35%`). **Locked — do NOT retrain Stage 1.**
- **Proposition 1 Confirmed Cleanly**: On `Qwen3.5-9B`, `Occlusion-VPMI-GRPO` dropped `Derm7pt Checklist Neg. Spec.` from `89.21%` (Outcome) down to **`82.09%` (`-7.12 pp`)** while `Pos F1` rose (`64.94%`); `CausalDDx (v3)` recovered `Neg. Spec.` to **`93.71%` (`+4.50 pp` vs Outcome, `+11.62 pp` vs Occlusion, `+2.90 pp` vs VALOR)**.
- **Headline Clinical Wins on `Qwen3.5-9B` (`v3`)**: `Derm7pt BAcc` **`63.22%` (`+6.02 pp` vs Outcome)**, `Derm7pt Macro-F1` **`61.41%` (`+5.66 pp`, #1 overall)**, `Fitzpatrick17k BAcc` **`78.93%` (`+1.27 pp`, #1 overall)**, `MedThinkVQA` **`45.14%` (`+1.81 pp`, #1 overall)**, `SkinCon Unseen F1` **`31.63%` (`+3.35 pp`)**. And `MedGemma-4B` also gained **`+4.40 pp` `Derm7pt BAcc`**, **`+1.74 pp` `DDI BAcc`**, **`+4.09 pp` `DDI Mal. Sens.`**, and **`+1.77 pp` `IU-Xray F1`**.

---

## 2. Exact Root Cause of All 4 Remaining Weaknesses (Must Fix in `v4` — ~6–8 Hours Total!)

We still have **11 full days** before the Dec 28 freeze, and a 600-step CVC run takes only **~1.6 hours** on 8×48GB 4090. Your own rigorous audits (`TASK-004_final_tables.md` lines 243–308) pinpointed the **exact single root cause** behind every mixed metric (`Checklist Pos F1` dip, `Melanoma Recall` dip, `DDI` conservative dip, `MedGemma SkinCon F1` drop, `MedGemma Joint = 0/395`, and `CVC-TTS` losing to `CVC Maj`):

1. **2× `absent` Over-Reward (`+0.613` vs `+0.296`)**:
   - On `Qwen3.5-9B`, truthful `absent` claims averaged **`+0.6130`** process credit while truthful `present` claims averaged only **`+0.2959`** (and on `MedGemma-4B`, `+0.5796` vs `+0.3029`).
   - Because `absent` paid **more than 2× as much** as `present`, both policies suppressed positive finding detection (`True present / 699` mentions on `Derm7pt` crashed from **`222 -> 63`** on Qwen and **`125 -> 47`** on MedGemma!), directly lowering `Checklist Pos F1`, `Melanoma Recall`, and `DDI` sensitivity — AND causing **`CVC-TTS`** (`exp(2 * mean_r_cvc)`) to systematically prefer benign/nevus trajectories full of easy `+0.61` `absent` tags over true melanoma traces with `+0.30` `present` tags (`0 wins / 4 losses` on Derm7pt)!
2. **Duplicate `<obs>` Repetition Reward Hack (Catastrophic on MedGemma)**:
   - Because every repeated `<obs>` span received fresh positive credit, `MedGemma-4B` farmed `+0.58` by repeating the exact same `absent` claim (`7,945 / 8,182` repetitions rewarded!), collapsing `MedGemma Joint / 395` from `144 -> 0` and crashing `MedGemma SkinCon F1` (`59.97% -> 52.90%`, unseen `25.85% -> 14.57%`)!
3. **Positive False-Error Offset (Especially on MedGemma)**:
   - Contradicted claims still received **positive** mean credit on `MedGemma` (`+0.161` present / `+0.211` absent; `71%` rewarded errors) and slightly positive on `Qwen` absent (`+0.018`; `44.8%` rewarded errors) because raw margin `0` was used as the zero-crossing instead of a training-calibrated separation margin $\delta_p$.

---

## 3. Mandatory `v4` Fixes (Zero Stage 1 Retraining · Strictly Training/Dev Calibration Only)

Execute **`TASKS/005_v4_balanced_credit_and_tts_fix.md`** immediately:

### Fix 1 — Strict Anti-Repetition Rule in `CVC-GRPO` & `CVC-TTS`
- Within any single trajectory $\tau$, track the set of seen normalized concept names `seen_concepts`.
- Only the **first** occurrence of `c_k` may earn positive `r_cvc`. Any duplicate concept `c_k` in the same trajectory receives an explicit **repetition penalty (`-0.5`)** and zero positive process credit.
- At `CVC-TTS` scoring time, deduplicate concepts before averaging and penalize trajectories containing duplicate concepts.

### Fix 2 — Polarity-Balanced, Margin-Thresholded `r_cvc` (Eliminates Both 2× `absent` Bias & False-Error Offset)
Using **only training-fold claim receipts** (from existing `v3` training receipts — zero test labels!), fit per-backbone, per-polarity `(delta_pos, tau_pos)` and `(delta_neg, tau_neg)` on the signed raw margin $m(s_k)$:
$$r_{\text{cvc}}^{\text{bal}}(s_k) = \tanh\!\left(\frac{m(s_k) - \delta_{y_k}}{\tau_{y_k}}\right)$$
Select $(\delta_+, \tau_+, \delta_-, \tau_-)$ strictly on the training-fold receipts to satisfy **both**:
1. **Strict Negative False Mean**: Mean $r_{\text{cvc}}^{\text{bal}}$ on contradicted claims is **$< -0.15$** for **both** `present` and `absent` (cutting rewarded-error rate to **$< 25\%$** on both Qwen and MedGemma!);
2. **Equalized Positive Incentive**: Mean $r_{\text{cvc}}^{\text{bal}}$ on truthful `present` claims **matches** mean $r_{\text{cvc}}^{\text{bal}}$ on truthful `absent` claims within `±0.05` (e.g. both around `+0.35 to +0.45`), completely ending the `2×` `absent` over-preference!

*(Check on training receipts before launching 600-step GPU runs — takes 2 minutes on CPU!)*

### Fix 3 — Upgrade `CVC-TTS` Trajectory Weighting (`v4`)
- Replace naive `exp(2 * mean_r_cvc)` (which rewarded safe `absent`-only traces) with **Causal Trace Faithfulness Scoring** (calibrated strictly on dev splits, zero test tuning):
  1. Use balanced deduplicated $\bar{r}_{\text{cvc}}^{\text{bal}}(\tau)$ (equal weight to verified present and verified absent findings);
  2. Add an explicit **contradicted-step penalty** (`-gamma_min * max(0, -min_k r_cvc_bal(s_k))`, down-weighting any trajectory containing a hallucinated step!);
  3. Test adding trajectory-level **causal diagnosis flip sensitivity** (`+gamma_flip * delta_p_flip(tau)`) on the dev set so trajectories whose diagnosis genuinely depends on their cited visual evidence outvote lucky/prior-driven traces!

---

## 4. Expected Outcome After `v4` (~6–8 Hours Total)
- **`Qwen3.5-9B` (`q9_cvc_acl_v4`)**: Retains `+5 to +7 pp` `Derm7pt BAcc`, `#1 Fitzpatrick17k`, `#1 MedThinkVQA`, AND recovers `Derm7pt Checklist Pos F1`, `Melanoma Recall`, `DDI BAcc`, and `True present` trace coverage (`63 -> >200`)!
- **`MedGemma-4B` (`mg4_cvc_acl_v4`)**: Eliminates the `0/395` repetition collapse (`Joint 0 -> >150`), recovers `SkinCon F1` & `Unseen F1`, and delivers clean simultaneous wins across both model families!
- **`CVC-TTS` (`Fig. 2`)**: Beats `CVC Maj` and `Outcome Maj` cleanly with positive `N=1 -> 16` scaling!
- Once `v4` passes, run **2 additional seeds** on `Qwen3.5-9B` (`Outcome` vs `CausalDDx v4`, ~5h total) to make statistical significance bulletproof for ACL 2027 Oral!
