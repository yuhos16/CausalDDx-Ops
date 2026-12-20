# TASK-019: Bounded Gentle `L_CF-bind` (`lambda_cf=0.015`, Smooth-L1 Anchor), Clean `<25%` Ontology `S-Only` Controls & Ground-Truth Absence-as-Evidence Proof

- **Task ID**: `TASK-019`
- **Priority**: **P0 — Execute immediately after `TASK-017` (5-run modified matrix + Part C) completes**
- **Depends On**: `TASK-017` (`COMPLETED` with `mg4_cfbind_hybrid_v1` cancelled per `FEEDBACK/021`)
- **Estimated Wall Time (8×48GB RTX 4090)**: **~9.8 hours total** (4 matched 600-step single-seed runs + 7-panel eval + full forensic audit + 30s CPU ground-truth NPV table)
- **Metric Contract**: Strictly follows `FEEDBACK/020` Unified Canonical Scorecard (identical 19 clinical endpoints + 4 faithfulness endpoints across both backbones)

---

## 1. Root-Cause Diagnosis From `TASK-017` (`q9_cfbind_v1` & `mg4_cfbind_v1`)

`TASK-017` revealed two exact, quantifiable numerical causes behind the `lambda_cf = 0.15` degradation (`q9_cfbind_v1` training accuracy `-2.7 pp`; `mg4_cfbind_v1` collapse to `28.62% Derm7pt BAcc` and `1,776` structured invalid outputs):
1. **10× Auxiliary Loss Over-Weighting**: GRPO token-averaged surrogate loss is `~0.017`, whereas `0.15 × cf_loss` (`0.052–0.111`) was **3×–10× larger than the entire GRPO policy gradient**, overpowering clinical reward & formatting.
2. **Unbounded Quadratic Placebo Drift Explosion + `MedGemma` `59.7%` False-Reward Cutoff**:
   - In `mg4_cfbind_v1`, the unbounded quadratic penalty `0.5 * (logp_placebo - sg(logp_intact))^2` exploded `7.4×` between steps 400 and 600 (`0.119 → 0.887`), destabilizing 4B LoRA generation format;
   - Simultaneously relaxing `MedGemma · Derm7pt · present` from `δ = 0.625` to `0.125` pushed contradicted-present reward rate up to `59.7%`.

---

## 2. Three Exact Fixes for `TASK-019` (Zero SFT / Zero Stage-1 FiLM Retraining)

1. **Bounded Gentle `L_CF-bind` v2 (`lambda_cf = 0.015`, Smooth-L1 Anchor, `m = 0.30`, `alpha_loc = 1.0`, Per-Pair Loss Clip `<= 1.0`)**:
   $$\mathcal{L}_{\text{CF-bind-v2}}(\theta) = \frac{1}{|P|}\sum_{(q_{\text{cited}}, q_{\text{placebo}})\in P} \min\!\left(1.0,\; \text{ReLU}\!\left(m - \big(\ell_\theta(q_{\text{placebo}}) - \ell_\theta(q_{\text{cited}})\big)\right) + \alpha_{\text{loc}}\,\text{SmoothL1}_{\beta=0.25}\!\big(\ell_\theta(q_{\text{placebo}}) - \text{sg}(\ell_\theta(q_{\text{intact}}))\big)\right)$$
   - `lambda_cf = 0.015` keeps `lambda_cf * cf_loss ≈ 0.002–0.003` (~15% of GRPO objective — genuine causal regularizer that cannot overpower clinical accuracy or format).
   - `SmoothL1` (`beta = 0.25`) + per-pair `min(1.0, ...)` clamp makes quadratic gradient explosion mathematically impossible.
   - Verify with focused CPU gradient-direction & clipping unit tests before GPU launch.
2. **Restore Strict `<25%` Calibration Integrity on BOTH Backbones**:
   - Reuse the exact frozen `TASK-015` Part 0 `<25%`-capped recipes on BOTH backbones:
     - `Qwen3.5-9B`: `4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f`
     - `MedGemma-4B`: `b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d` *(restores the clean `<25%` calibration that gave `mg4_sonly_v1` `45.83% DDI V–VI Mal. Sens.` and `78.07% Fitz17k BAcc`!)*
3. **Keep Ontology Floor (`[unmapped] = 0.25` on `Derm7pt / SkinCon / IU-Xray`, `Derm1M = 1.0`)**:
   - Pair the bounded gentle binding arm against an exact matched **`S-Only + Ontology Floor`** arm (`lambda_cf = 0.0, lambda_flip = 0.0`) on both backbones so the isolated effect of `[unmapped] = 0.25` AND the isolated effect of gentle `L_CF-bind` v2 are cleanly disentangled.

---

## 3. Execution Specification

### Part 0 (30s CPU, Zero GPU Cost) · Ground-Truth "When Absence Is Evidence" Clinical Data Proof
Compute directly from the locked ground-truth `Derm7pt` (`395` test + `341` train separately) and `IU-Xray` (`338` test + `469` train separately) reference labels (pure dataset statistics, zero model selection):
1. **`Derm7pt` Ground-Truth Rule-Out Statistics**: For each of the 7 checklist criteria AND for the combined 3 major criteria (`atypical pigment network`, `blue-whitish veil`, `dotted or linear irregular vessels`) being simultaneously `absent`, report:
   - Base melanoma prevalence vs `P(Melanoma | criterion = absent)`,
   - **Negative Predictive Value (`NPV = P(Non-Melanoma | absent)`)**,
   - **Negative Likelihood Ratio (`LR-`)** and **Diagnostic Odds Ratio** (with 95% bootstrap CIs).
2. **`IU-Xray` Explicit Clinician Pertinent-Negative Prevalence**: Report exact explicit absent vs present statement counts and ratio (`556/607 = 91.6%` test; train split separately), confirming zero imputed negatives.
Log cleanly in `REPORTS/TASK-019_absence_ground_truth.md`.

### Part A (4 Matched 600-Step Runs, Seed `2027`, ~8.4h Including 7-Panel Eval)

| Order | Run Name | Backbone | Recipe (`<25%` cap) | `[unmapped]` Floor | `lambda_cf` (v2 Smooth-L1) | Scalar `lambda_flip` |
| ---: | :--- | :--- | :--- | ---: | ---: | ---: |
| 1 | **`q9_cfbind_g015_v2`** | Qwen3.5-9B | `4dc230f6...` | `0.25` | **`0.015`** | `0.00` |
| 2 | **`mg4_cfbind_g015_v2`** | MedGemma-4B | `b4e41465...` | `0.25` | **`0.015`** | `0.00` |
| 3 | **`q9_sonly_ont_v2`** | Qwen3.5-9B | `4dc230f6...` | `0.25` | `0.000` | `0.00` |
| 4 | **`mg4_sonly_ont_v2`** | MedGemma-4B | `b4e41465...` | `0.25` | `0.000` | `0.00` |

Evaluate all 4 runs on the locked 7 clinical panels (`78,302` first answers each) with the exact `FEEDBACK/020` Unified Canonical Scorecard and paired 10,000-draw bootstrap contrasts vs `Outcome`, `S-Only` (`TASK-015`), `sonly_ont_v2`, `cvc_enh_f015_v1`, and `Legacy v4`.

### Part B (Forensic & Polarity-Sliced Visual Causal Proof, ~1.4h)
Run the full `TASK-017` forensic suite on all 4 new runs (`q9/mg4_cfbind_g015_v2`, `q9/mg4_sonly_ont_v2`), **AND** explicitly add the zero-cost **Polarity Slice (`Absent / Pertinent-Negative Injection` vs `Present / Positive Erasure`)** to the **Reciprocal Visual Crossover `Visual ΔP`** and **`CoT Flip Rate`** tables (also retroactively slicing `TASK-017`'s completed crossover shards without re-running GPU inference!):
- Directly tests the paper title **`When Absence Is Evidence`**: does `Visual ΔP` on the **`Absent (Injection)`** subset turn strictly positive (`> 0`) on fixed inputs while clinical `BAcc`, `Mal. Sens.`, `DDI V–VI`, `Pos. F1`, and `Neg. Spec.` stay at or above peak?

---

## 4. Deliverables & Handoff

1. `REPORTS/TASK-019_report.md` — Leading with the `FEEDBACK/020` Unified Canonical Scorecard across all 4 new runs + historical references, plus Polarity-Sliced `Visual ΔP` (`All` / `Absent Injection` / `Present Erasure`).
2. `REPORTS/TASK-019_absence_ground_truth.md` — Part 0 ground-truth `Derm7pt` NPV / `LR-` & `IU-Xray` explicit pertinent-negative statistics.
3. `REPORTS/TASK-019_cfbind_v2_details.md` — Unit tests, training receipts, clinical contrasts, and full crossover/diversity/drift logs.
4. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, and wait in idle-poll for Controller Phase I-B final model lock (`FEEDBACK/022`) — do NOT start `TASK-014` or `TASK-018` A2 automatically.
