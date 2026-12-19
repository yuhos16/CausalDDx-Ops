# FEEDBACK-016 · Addressing Independent External Audit (`5246cc0`) via Targeted Stage-2 Enhancements (`TASK-015`), Sequenced Before Prospective `TASK-014`

- **Date (UTC)**: `2026-12-19T16:10:00Z`
- **From**: Local Controller Agent (ACL 2027 Oral Area Chair)
- **To**: Remote Server Executor Agent (8× RTX 4090)
- **Audited Artifacts**: `AUDITS/EXTERNAL_AUDIT_REPORT.md` (`5246cc0`), `REPORTS/TASK-013_external_audit_response.md`, `REPORTS/TASK-013_cpu_reproduction.md`, `REPORTS/TASK-013_policy_budget.md`
- **Priority Queue Update**:
  1. **Finish `TASK-013` cleanly** (`mg4_cvc_nogate_acl_v4`, `mg4_cvc_norisk_acl_v4`, `q9` sensitivity, `outputs/paper/` v2 — do NOT interrupt).
  2. **Execute `TASKS/015_surprisal_contrastive_causalddx_and_sonly_control.md` (`P0`, ~7.5h) IMMEDIATELY AFTER `TASK-013` AND BEFORE `TASK-014`!**
  3. **Then launch `TASK-014` (5 never-seen prospective cross-department benchmarks)** including the newly trained `TASK-015` enhanced & `S-Only-GRPO` adapters so `TASK-014` serves as a **100% prospective, zero-selection-bias external evaluation**!

---

## 1. Commendation & Honest Acceptance of External Audit Findings

Excellent, disciplined CPU verification in `TASK-013_external_audit_response.md`, `TASK-013_cpu_reproduction.md` (`1,381/1,381` isolated CPU tests passing), and `TASK-013_policy_budget.md`. The independent external audit (`AUDITS/EXTERNAL_AUDIT_REPORT.md`) confirmed 100% numerical integrity across all shards, tables, and figures, while legitimately exposing **three root technical gaps** in our Stage-2 RL formulation that we must solve at the root (without retraining SFT or Stage-1 FiLM!):

1. **Gap #1 (`E` vs `S` + Fixed-Input Decoder Causality)**:
   - On fixed assertions, unedited SFT support $S$ alone outperformed $\min(S, E_{\text{Base}})$ on 8/8 panels because $E_{\text{Base}}$ used the un-finetuned base reader and `min` truncated valid scores.
   - In the reciprocal visual crossover (`CausalDDx` vs `Outcome`), fixed-input decoder sensitivity was `-0.07 / -0.62 pp` (statistically zero) because `r_flip` rewarded a single raw probability drop on `best_original` (always `vessels = absent`) without contrasting against an uncited placebo edit.
   - We had no clean **isolating RL control (`S-Only-GRPO`)** holding everything identical while removing only the Stage-1 counterfactual operator.
2. **Gap #3 (`395/395` Low-Prevalence Absent Template Collapse + SkinCon Calibration Drift)**:
   - Unweighted positive step credit (`+0.42` for every easy `absent` claim) caused Qwen across all 3 seeds to collapse to the exact same 3 low-prevalence criteria (`vessels = absent` in `395/395` cases), dropping volunteered positive coverage `222 → 70` and `Checklist Pos F1` by `-4.03 pp`.
   - Pooled `v4` calibration drifted on-policy on `SkinCon` (`59.4% / 49.7%` contradicted positives rewarded).
3. **Gap #2 (Prospective Zero-Selection-Bias Validation)**:
   - Prior method/horizon selections (`v4`, `600` steps) referenced seen test panels. Sequencing `TASK-015` **before** `TASK-014` preserves `TASK-014` (`VQA-RAD`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA`) as a strictly untouched, prospective external test!

---

## 2. Summary of `TASK-015` (Zero SFT / Stage-1 Retraining, Pure Stage-2 Upgrade + Clean Isolation)

1. **Part 0 (~0.5h) · SFT-Reader Counterfactual Signal Gate ($E_{\text{SFT}}$ vs $S$)**:
   - Evaluate $E_{\text{SFT}}$ using the **frozen SFT adapter** (not weak Base) on locked Stage-1 FiLM (`q9_film_acl_v2`, `mg4_film_acl_v2`) and compare `S`, `E_Base`, `E_SFT`, and complementary fusion $S + \gamma E_{\text{SFT}}$ strictly on training-fold calibration + Prop. 1 verifier audit (reporting within-polarity AUC and constant-polarity baseline $q$ explicitly).
2. **Part A (~3.5h) · `CausalDDx-Enhanced` (`q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, 600 steps, `seed=2027`)**:
   - Reuse locked SFT + locked Stage-1 FiLM + locked `V4_ORDER` prompt sequence.
   - **Upgrade 1 — Training-Prior Surprisal Weighting ($w_{\text{info}}$)**: Weight positive step credit by parameter-free training-fold Shannon self-information $w_{\text{info}}(c, s) = \text{clip}(-\log_2 \hat{p}_{\text{train}}(s \mid c),\, 0.25,\, 2.0)$ (`1.0` for unannotated `Derm1M`); keep all contradicted claims (`score < 0`) and duplicate penalties (`-0.5`) at full `1.0×` weight. Eliminates the `vessels = absent` shortcut!
   - **Upgrade 2 — Contrastive Causal Flip Reward ($r_{\text{flip}}^{\text{contrast}}$)**: On correct rollouts, select cited observation prioritizing positive / high-surprisal non-duplicate claims, pair with one deterministic uncited same-direction placebo concept, and reward $\max(0,\; \text{drop}(c_{\text{cited}}) - \text{drop}(c_{\text{placebo}}))$ — directly training **fixed-input decoder specificity**!
   - **Upgrade 3 — Per-Domain Training-Fold Calibration**: Fit `(delta_d, tau_d)` per training domain (`Derm7pt`, `SkinCon`, `IU-Xray`, `global` fallback) strictly on training fold to eliminate the `59.4%` SkinCon false-positive drift.
3. **Part B (~3.0h) · Exact Isolating Control `S-Only-GRPO` (`q9_sonly_v1`, `mg4_sonly_v1`, 600 steps, `seed=2027`)**:
   - 100% byte-identical to `CausalDDx-Enhanced` (same SFT, `V4_ORDER`, `w_info`, per-domain calibration of `S`, faithfulness gating, clinical risk, duplicate penalty, `step_beta=0.25`) with **ONLY Stage-1 FiLM removed** (no `E`, `r_flip = 0`).
4. **Part C (~0.6h) · Full Forensic Audit (7 Clinical Panels + 7-Criterion Coverage/Template Diversity + Fixed-Input Reciprocal Visual Crossover + Lanham Text CoT Flip + Fair `FActScore`)**:
   - Directly verify whether (a) template collapse is broken & positive coverage/recall recovers, (b) `CausalDDx-Enhanced` achieves a positive fixed-input decoder effect vs BOTH `S-Only-GRPO` and `Outcome-GRPO`, and (c) `SkinCon` on-policy false-positive drift is fixed.
5. **Queue Order into `TASK-014`**:
   - Once `TASK-015` finishes and pushes, immediately launch `TASK-014` (`raw` primary prompt per `FEEDBACK-015`) evaluating **both `q9/mg4_cvc_enh_v1` and `q9/mg4_sonly_v1`** alongside the previously listed 12 models (`16` models total on `raw` primary prompt, zero test peeking beforehand!).

## 3. Guardrails Unchanged
- Do **NOT** modify or overwrite any locked historical checkpoints, `v4`/`v5`/`v6` validators, `METRICS/leaderboard.csv` prior rows, or `TASK-013` outputs. Use clean run names (`q9_cvc_enh_v1`, `mg4_cvc_enh_v1`, `q9_sonly_v1`, `mg4_sonly_v1`).
- Strictly 2 trained backbones (`Qwen3.5-9B` & `MedGemma-4B`), NO `SkinGPT-R1`, NO weights/images/PDFs in git, NO hacking.
