# TASK-016: Contrastive Flip Dose-Response (`lambda_flip=0.15`) & Matched 3-Seed Confirmation

- **Task ID**: `TASK-016`
- **Priority**: **P1 — Execute STRICTLY AFTER `TASK-015` (including `mg4_sonly_v1` and Part C) AND `TASK-014` complete**
- **Depends On**: `TASK-015` (`COMPLETED`) AND `TASK-014` (`COMPLETED`)
- **Non-Preemption**: **DO NOT** interrupt, pause, or reorder `TASK-015` or `TASK-014`. Start `TASK-016` only after `TASK-014` finishes and commits its final verified report.
- **Estimated Wall Time (8×48GB RTX 4090)**: **~11.5 hours total** (Part A `~4.4h` + Part B `~7.1h`)
- **Hard Experiment Freeze**: `2026-12-28` (`ARR Deadline: 2027-01-04 AoE`)

---

## 1. Scientific Motivation (Directly Informed by `TASK-013` & `TASK-015`)

`TASK-015` Part 0, Part A, and `q9_sonly_v1` revealed two clean, complementary empirical findings that point to a single high-ROI follow-up study:

1. **Training-prior Shannon surprisal weighting (`w_info`) + per-domain signed calibration (`<25%` false-reward cap) delivered all-time best `Qwen3.5-9B` clinical performance in `q9_sonly_v1` (`lambda_flip = 0.0`)** — reaching `Derm7pt Acc 76.71% / Macro F1 60.70% / Mel. Sens 64.36% / BAcc 60.13%`, `Checklist Spec 93.80% / Pos F1 58.99%`, `SkinCon Pos F1 64.00% / Spec 95.13%`, `Fitzpatrick17k BAcc 78.60%`, and **completely eliminating the `DDI V–VI` dark-skin sensitivity drop (`58.33%`, matching `Outcome-GRPO` `58.33%` and recovering `+8.33 pp` over legacy `v4`)**.
2. **Adding Stage-1 FiLM contrastive visual-causal binding (`Contrastive r_flip`) at aggressive `lambda_flip = 0.50` (`q9_cvc_enh_v1`) significantly outperformed `q9_sonly_v1` on `SkinCon Pos F1` (`64.45%`, `+0.45 pp [+0.06, +0.85]`), `SkinCon Unseen Pos F1` (`29.94%`, `+2.36 pp [+0.31, +4.80]`), and `DDI Acc` (`62.20%`, `+1.68 pp [+0.00, +3.35]`)**, **but `lambda_flip = 0.50` (up to ~45% of outcome reward magnitude, firing on 90.1% of eligible Qwen traces) over-weighted single-concept counterfactual drops**, pulling `Derm7pt BAcc` down (`-4.57 pp` on Qwen; `-5.32 pp` on MedGemma) and hurting `MedGemma SkinCon Unseen` structured specificity (`74.79%`).

**Core Hypotheses Tested by `TASK-016`**:
- **H1 (Contrastive Flip Pareto Knee — Part A)**: Dialing `lambda_flip` from `0.50` down to a balanced **`0.15`** (keeping the exact frozen `TASK-015` Part 0 recipes, caches, surprisal weights, and per-domain calibration unchanged) tests the exact dose–response curve **`lambda_flip ∈ {0.0, 0.15, 0.50}`** on both backbones — isolating whether a gentle contrastive causal regularizer preserves `sonly_v1`'s peak `Derm7pt` / `DDI V–VI` clinical performance while retaining Stage-1 FiLM's `SkinCon` / `SkinCon Unseen` / `DDI` boost and positive fixed-input decoder visual-causal faithfulness.
- **H2 (3-Seed Stability & Dark-Skin Robustness — Part B)**: Directly addresses External Audit Issue #2 (where legacy `v4` had `-0.91 pp` 3-seed mean on `Derm7pt BAcc` and `-9.72 pp` 3-seed drop on `DDI V–VI Sens`) by running matched `seed ∈ {2028, 2029}` replications on `Qwen3.5-9B` for **both** `q9_sonly_v1` (`lambda_flip = 0.0`) and `q9_cvc_enh_f015_v1` (`lambda_flip = 0.15`), paired directly against the already-locked `q9_outcome_acl_v2` (`2027`) + `q9_outcome_acl_v4_s2028` (`2028`) + `q9_outcome_acl_v4_s2029` (`2029`) runs.

---

## 2. Hard Invariants (Zero Retraining, Zero Recalibration, Zero Leakage)

1. **Frozen Stage-0 SFT & Frozen Stage-1 FiLM**: Reuse the exact locked SFT adapters (`q9_sft_acl_v1/step_0002643`, `mg4_sft_acl_v1/step_0002643`) and locked Stage-1 FiLM operators (`q9_film_acl_v2`, `mg4_film_acl_v2`) verified in `causalddx/data/enhanced.py`. **Do NOT retrain SFT or Stage-1 FiLM.**
2. **Frozen `TASK-015` Part 0 Recipes & Caches**: Reuse the exact signed train-only `TASK-015` Part 0 recipes (`γ = 0.0`, per-domain `δ, τ`, Laplace information weights `w_info`) and 78,012-query caches verbatim:
   - `q9_cvc_enh`: recipe SHA-256 `4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f`
   - `mg4_cvc_enh`: recipe SHA-256 `b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d`
   - `q9_s_only`: recipe SHA-256 `a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c`
   **Do NOT refit calibration thresholds or touch held-out labels during training.**
3. **Two Backbones Only, 600 Steps Only**: Strictly `Qwen3.5-9B` and `MedGemma-4B`, `600` optimizer updates (`32` prompts/step × `8` rollouts = `19,200` prompt groups, `153,600` rollouts), `lr = 5e-6`, `kl_beta = 0.02`, `step_beta = 0.25`, `process_damping = 0.25`, `kappa = 3.0`, `fn_cost = 0.50`, `duplicate_penalty = -0.50`, `train_only = True` (no validation-based checkpoint selection).
4. **Canonical Converged Metrics & Honest Reporting**: Follow `CausalDDx/docs/PAPER_WRITING_GUIDELINES.md` and `REPORTS/TASK-013_clinical_protocol.md` (10,000 paired cluster-stratified bootstrap draws, first-answer only, all invalid predictions scored as errors, no post-hoc selection between `raw` and `structured`).
5. **Do NOT Overwrite `outputs/paper/`**: Keep `outputs/paper/` v2 frozen until the Controller reviews `TASK-015` + `TASK-014` + `TASK-016` and issues the final v3 publication-lock directive.

---

## 3. Execution Specification

### Part A · Balanced Contrastive Flip (`lambda_flip = 0.15`, `seed = 2027`, Both Backbones) — ~4.4h

#### A.1 Two Matched 600-Step Policy Runs (~3.7h including 7-panel eval)
Extend `causalddx/data/enhanced.py` (with full unit tests and receipt audits, preserving `TASK-015` runs bit-for-bit untouched) to register and run:
1. **`q9_cvc_enh_f015_v1`**: Identical to `q9_cvc_enh_v1` in every setting, ordered prompt batch (`V4_ORDER`), seed (`2027`), SFT adapter, frozen FiLM operator, and recipe, **EXCEPT `lambda_flip = 0.15`** (instead of `0.50`).
2. **`mg4_cvc_enh_f015_v1`**: Identical to `mg4_cvc_enh_v1` in every setting, ordered prompt batch (`V4_ORDER`), seed (`2027`), SFT adapter, frozen FiLM operator, and recipe, **EXCEPT `lambda_flip = 0.15`** (instead of `0.50`).

Evaluate both step-600 adapters on the locked 7 clinical panels (`39,151` questions × 2 prompt styles = `78,302` first answers + separate `structured-closed-retry` diagnostic) with independent scikit-learn replay.

Register and compute the following paired clinical contrasts (10,000 paired bootstrap draws, two-sided 95% CI, structured primary + raw & retry sensitivity checks):
- `q9_cvc_enh_f015_v1` minus `q9_outcome_acl_v2`
- `q9_cvc_enh_f015_v1` minus `q9_sonly_v1`
- `q9_cvc_enh_f015_v1` minus `q9_cvc_enh_v1`
- `q9_cvc_enh_f015_v1` minus `q9_cvc_acl_v4`
- `q9_cvc_enh_f015_v1` minus `q9_steplabel_acl_v4`
- `mg4_cvc_enh_f015_v1` minus `mg4_outcome_acl_v2`
- `mg4_cvc_enh_f015_v1` minus `mg4_sonly_v1`
- `mg4_cvc_enh_f015_v1` minus `mg4_cvc_enh_v1`
- `mg4_cvc_enh_f015_v1` minus `mg4_cvc_acl_v4`
- `mg4_cvc_enh_f015_v1` minus `mg4_steplabel_acl_v4`

#### A.2 Part A Forensic Faithfulness, Diversity & Reciprocal Crossover Audit (~0.4h)
Run the exact same `TASK-015` Part C audit suite on `q9_cvc_enh_f015_v1` and `mg4_cvc_enh_f015_v1` so all three dose–response points (`lambda_flip ∈ {0.0, 0.15, 0.50}`) are directly comparable on every mechanism metric:
1. **Derm7pt 7-Criterion Coverage & Template Diversity** (distinct concept sets, ordered template entropy, volunteered positives vs negatives across the 395 Derm7pt cases).
2. **SkinCon On-Policy Calibration Drift** (actual positive-reward rate on contradicted on-policy SkinCon claims during training/eval).
3. **FActScore Atomic Claim Precision** (overall, present precision, absent precision, matched claim counts).
4. **Pure-Text Lanham CoT Inversion Flip Rate** (on the locked Derm7pt cases).
5. **Reciprocal Visual-Edit Crossover** (exchanging both concept-selection input sources across decoders to cleanly isolate fixed-input decoder visual-causal effect from concept-selection source effect):
   - `q9_cvc_enh_f015_v1` ↔ `q9_sonly_v1` AND `q9_cvc_enh_f015_v1` ↔ `q9_outcome_acl_v2`
   - `mg4_cvc_enh_f015_v1` ↔ `mg4_sonly_v1` AND `mg4_cvc_enh_f015_v1` ↔ `mg4_outcome_acl_v2`

#### A.3 Prospective 5 Cross-Department Benchmark Extension (~0.3h)
Evaluate `q9_cvc_enh_f015_v1` and `mg4_cvc_enh_f015_v1` on the exact frozen `TASK-014` cross-department datasets already downloaded and locked on disk (`VQA-RAD`, `MMMU-Med`, `MedXpertQA-MM`, `PMC-VQA`, `OmniMedVQA` 4 unseen specialties; plus legacy `SLAKE`/`PathVQA` `raw` if evaluated in `TASK-014`), following the exact `FEEDBACK/015` prompt protocol (`raw` primary on all 5; `VQA-RAD structured` secondary; first-answer only).
- Report this as a clearly labelled `TASK-016` extension table paired against `Outcome-GRPO`, `sonly_v1`, `cvc_enh_v1`, and `cvc_acl_v4` — **do NOT alter `TASK-014`'s frozen 16-model report**.

---

### Part B · Matched 3-Seed Confirmation on `Qwen3.5-9B` (`seed = 2028, 2029`) — ~7.1h

Directly pairs against the existing locked 3-seed `Outcome-GRPO` runs (`q9_outcome_acl_v2` [seed `2027`], `q9_outcome_acl_v4_s2028` [seed `2028`], `q9_outcome_acl_v4_s2029` [seed `2029`]) and legacy `v4` 3-seed runs (`q9_cvc_acl_v4`, `q9_cvc_acl_v4_s2028`, `q9_cvc_acl_v4_s2029`).

#### B.1 Seed & Schedule Parity Requirement
For `seed ∈ {2028, 2029}`, use the **exact same per-seed prompt draw (`V4_SCHEDULE` + seed RNG) and rollout seeding convention** already used by `q9_outcome_acl_v4_s2028` and `q9_outcome_acl_v4_s2029` (verify ordered prompt batch digest matches the historical `q9_outcome_acl_v4_s2028` / `s2029` prompt sequences bit-for-bit before launch!). Keep the exact same frozen `TASK-015` Part 0 recipes and caches (no refitting per seed).

#### B.2 Four Matched 600-Step Runs (~6.9h including 7-panel eval)
Execute in order:
1. **`q9_sonly_v1_s2028`** (`Qwen3.5-9B`, `mode = s_only`, `lambda_flip = 0.0`, `seed = 2028`) + 7-panel clinical eval (`~1.65h`)
2. **`q9_sonly_v1_s2029`** (`Qwen3.5-9B`, `mode = s_only`, `lambda_flip = 0.0`, `seed = 2029`) + 7-panel clinical eval (`~1.65h`)
3. **`q9_cvc_enh_f015_s2028`** (`Qwen3.5-9B`, `mode = cvc_enh`, `lambda_flip = 0.15`, `seed = 2028`) + 7-panel clinical eval (`~1.80h`)
4. **`q9_cvc_enh_f015_s2029`** (`Qwen3.5-9B`, `mode = cvc_enh`, `lambda_flip = 0.15`, `seed = 2029`) + 7-panel clinical eval (`~1.80h`)

*(Note: Keep deterministic per-step/per-rollout tie-breaking hashes in `causalddx/rl/reader.py` compatible with `seed` or clearly documented and verified in CPU unit tests.)*

#### B.3 Complete 3-Seed Paired Stability & Diversity Summary (~0.2h)
Produce a comprehensive, zero-cherry-picking 3-seed report (`{2027, 2028, 2029}`):
1. Per-seed point estimates AND 3-seed `mean ± SD` for:
   - `q9_outcome` (`v2`, `v4_s2028`, `v4_s2029`)
   - `q9_cvc_acl_v4` (`v4`, `v4_s2028`, `v4_s2029`) [historical reference]
   - `q9_sonly_v1` (`2027`, `2028`, `2029`)
   - `q9_cvc_enh_f015` (`2027`, `2028`, `2029`)
2. Seed-matched paired differences (`mean`, per-seed deltas, and joint case×stream bootstrap 95% CIs matching `scripts/press_data.py` convention) for:
   - `q9_sonly_v1 − q9_outcome`
   - `q9_cvc_enh_f015 − q9_outcome`
   - `q9_cvc_enh_f015 − q9_sonly_v1`
   covering `Derm7pt (Acc, BAcc, Macro F1, Mel. Sens)`, `Derm7pt Checklist (Pos F1, Spec)`, `SkinCon (All/Seen/Unseen Pos F1 & Spec)`, `IU-Xray (Pos F1, Spec)`, `MedThinkVQA Acc`, `DDI (Acc, BAcc, Sens)`, `DDI V–VI (Acc, BAcc, Mal. Sens)`, and `Fitzpatrick17k (BAcc, Sens)`.
3. **3-Seed Template Diversity & Anti-Collapse Check** across all 3 seeds of `q9_sonly_v1` and `q9_cvc_enh_f015` (distinct Derm7pt concept sets, unique template counts, volunteered positive assertions per case) vs legacy `v4` (`395/395` collapse).

---

## 4. Required Deliverables & Checkpointing

Write clean, self-contained reports under `CausalDDx-Ops/REPORTS/`:
1. `REPORTS/TASK-016_report.md` — Executive summary, provenance, GPU utilization, and complete synthesis of Part A (`lambda_flip ∈ {0.0, 0.15, 0.50}` Pareto table for both backbones) and Part B (3-seed stability & dark-skin robustness).
2. `REPORTS/TASK-016_pareto_and_forensics.md` — Detailed Part A training receipts, 7-panel clinical results, 10 paired contrasts, Part A.2 forensic/crossover/Lanham/FActScore tables, and Part A.3 prospective 5-benchmark transfer extension.
3. `REPORTS/TASK-016_3seed_confirmation.md` — Detailed Part B training receipts, per-seed 7-panel results, 3-seed paired comparisons vs `Outcome-GRPO` and legacy `v4`, and 3-seed template diversity audit.
4. Append verified metric rows to `METRICS/leaderboard.csv` and update `STATE.json` cleanly at each checkpoint (`step 3, 200, 400, 600` + eval completions) so the Controller can track progress continuously.

---

## 5. Stop / Wait Policy Upon Completion

When `TASK-016` finishes and commits all verified reports:
- Set `active_status: "COMPLETED"` in `STATE.json` and run the standard idle-poll / git-pull loop waiting for Controller `FEEDBACK/018` + `TASKS/017` (expected to be the final paper-lock / `outputs/paper/` v3 build or any last targeted cross-specialty check before the `2026-12-28` freeze).
