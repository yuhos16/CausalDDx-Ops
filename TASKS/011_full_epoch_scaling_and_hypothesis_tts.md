# TASK-011 · Core Performance Ceiling Lift: Full 1-Epoch Training Scaling (`600 → 1200 → 1800`) & Hypothesis-Guided Diverse `CVC-TTS`

- **Status**: `PENDING` (launch **immediately** after `TASK-010` completes; do **NOT** interrupt active `TASK-009` or queued `TASK-010`)
- **Priority**: `P0` (Highest post-`TASK-010` priority — user-directed core method capability lift BEFORE outward expansion)
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Strict Scope Constraints**:
  - **Two backbones ONLY**: `Qwen3.5-9B` and `MedGemma-4B` (do **NOT** add a 3rd backbone).
  - **Single primary `seed=2027` ONLY**.
  - **Zero test leakage**: all schedules, stopping horizons (`1200`, `1800`), and `Hypothesis-CVC-TTS` weights MUST be fixed strictly on training / dev (`697` screened dev cases) without peeking at test metrics.
  - **Immutable history**: preserve all existing `METRICS/leaderboard.csv` rows byte-identical (append new rows only) and never overwrite existing step-600 checkpoints (`q9_outcome_acl_v2`, `q9_cvc_acl_v4`, `mg4_outcome_acl_v2`, `mg4_cvc_acl_v4`).
- **Related Feedback**: `FEEDBACK/011_ack_prop1_and_dispatch_scaling_expansion.md`

---

## Scientific Motivation
1. **Training Coverage Bottleneck**: Our locked training corpus contains `56,351` prompts (`corpus_derm7pt_v1/acl_v1`), yet the current `600`-step budget (`600 × 32 = 19,200` prompt visits) covers only **34.1% of 1 epoch**. In `REPORTS/TASK-005_training.md`, `Qwen3.5-9B` development Checklist F1 rose monotonically across the entire run (`42.15% → 53.63% → 58.33% → 59.69%` at steps `3 → 200 → 400 → 600`) with training accuracy still climbing (`80.81% → 81.67% → 82.35%`). Because `policy.py` uses **constant AdamW LR (`5e-6`, no decay)** and `causalddx/rl/strata.py:build(rows, nsteps=..., seed=2027)` is strictly prefix-consistent, extending cleanly from step `600 → 1200 → 1800` (~1.02 full epochs) tests both (a) our true converged performance ceiling and (b) whether `Outcome-GRPO` drifts/hacks over a full epoch while `CausalDDx` scales cleanly.
2. **Test-Time Scaling Diversity Bottleneck**: Standard unconditional `CVC-TTS` (`T=0.8`, `N=16`) produced **~76% unanimous 16/16 draws**, leaving `CVC-PRM + r_flip` almost zero candidate disagreement to arbitrate (`+0.00 to +0.25 pp` over `CVC Maj`). Explicitly eliciting diverse clinical differential hypotheses (**Hypothesis-Guided `CVC-TTS`**) directly mirrors clinical DDx and gives our counterfactual verifier genuine alternative hypotheses to falsify/confirm.

---

## Part A · Full 1-Epoch Training Scaling (`600 → 1200 → 1800` steps, `seed=2027`, ~12–13h)

### A1. Prefix-Identical 1,800-Step Deterministic Schedule
1. Build `outputs/acl_audits/stratified_v2_1800.json` using the exact same `causalddx/rl/strata.py:build(rows, nsteps=1800, seed=2027)` generator.
2. Add a unit test asserting that steps `1..600` of `stratified_v2_1800.json` match the locked `stratified_v2.json` (`4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be`) **step-for-step and prompt-ID-for-prompt-ID**.
3. Log the SHA-256 of `stratified_v2_1800.json` and epoch-coverage stats per stratum in `REPORTS/TASK-011_scaling_1800.md`.

### A2. Four Matched 1,800-Step Runs (Continuing Cleanly from Step 600)
Because `AdamW(lr=5e-6)` has constant LR and steps `1..600` are prefix-identical, create four new run directories that **seed/copy** their verified step-600 adapter + optimizer + RNG shards (leaving original step-600 run directories 100% untouched!) and run steps `601 → 1800` (`save_steps=200`, evaluating **both `step_0001200` and `step_0001800`** under fixed protocol):
1. **`q9_outcome_acl_1800`** (continuing from `q9_outcome_acl_v2/step_0000600`, `mode=outcome`, `lr=5e-6`, `kl_beta=0.02`, `seed=2027`).
2. **`q9_cvc_acl_1800`** (continuing from `q9_cvc_acl_v4/step_0000600`, `mode=cvc`, exact locked `v4` calibration `outputs/v4/calibration/q9.json`, `q9_film_acl_v2`, `step_beta=0.25`, `lambda_flip=0.25`, `process_damping=0.25`, `fn_cost=0.5`, anti-repetition `-0.5`, `seed=2027`).
3. **`mg4_outcome_acl_1800`** (continuing from `mg4_outcome_acl_v2/step_0000600`, `mode=outcome`, identical hyperparams, `seed=2027`).
4. **`mg4_cvc_acl_1800`** (continuing from `mg4_cvc_acl_v4/step_0000600`, `mode=cvc`, exact locked `v4` calibration `outputs/v4/calibration/mg4.json`, `mg4_film_acl_v2`, identical hyperparams, `seed=2027`).

> **Fallback Rule if Optimizer Shards Are Missing/Incompatible**: If any step-600 run lacks DeepSpeed optimizer shards or cannot cleanly resume with `total_steps=1800`, verify whether re-initializing AdamW from the step-600 adapter (`--init-adapter` + steps `601..1800`) works cleanly AND apply the **exact same continuation protocol symmetrically to BOTH `Outcome` and `CausalDDx`** within that backbone (documenting the exact continuity check in `REPORTS/TASK-011_scaling_1800.md`).

### A3. Mandatory Evaluations at Fixed Checkpoints (`step 1200` and `step 1800`)
For all 4 runs at BOTH `step 1200` and `step 1800` (giving clean 4-point curves `0 [SFT] → 600 → 1200 → 1800`):
- Full 7-panel clinical evaluation (`39,151` questions, unconstrained structured first answers, `<1%` unparsed check, DDI I–II / III–IV / V–VI skin-tone breakdown);
- `Derm7pt` diagnostic trace audit (`Joint / 395`, `Joint with true+ / 395`, `True+ coverage / 699`, `Checklist Pos F1`, `Checklist Neg. Spec.`, repetition count);
- Paired 10,000-draw cluster bootstrap (`CausalDDx vs Outcome` at `600`, `1200`, `1800`, plus `1200 vs 600` and `1800 vs 600` within each method);
- Append all verified rows to `METRICS/leaderboard.csv` and write complete trajectory tables + local scaling curve plots (`outputs/scaling/fig_training_scaling_1800.pdf`) documented in `REPORTS/TASK-011_scaling_1800.md`.

---

## Part B · Hypothesis-Guided Diverse `CVC-TTS` (Zero Retraining, ~2.0h)
Run on the locked `Qwen3.5-9B` and `MedGemma-4B` `CausalDDx` checkpoints (at step `600`, AND ALSO on the `step 1200 / 1800` `CausalDDx` checkpoint if Part A produces a stronger step-`1200/1800` `CausalDDx` policy on the dev set!) evaluated on `Derm7pt` (`395` cases) and `MedThinkVQA` (`720` cases):

1. **Method 1 — High-Entropy Blind Sampling (`T=1.1, top_p=0.95`, `N=1,2,4,8,16`)**:
   - Directly test whether lifting sampling temperature reduces the 76% unanimous-draw collapse and widens the `CVC-TTS` margin over `CVC Maj` and `Outcome Maj` at matched `N`.
2. **Method 2 — Hypothesis-Guided Differential Verification (`Hypothesis-CVC-TTS`, `K=3` or `K=4` branches)**:
   - **Step 1 (Label-Free Top-K Hypothesis Elicitation)**: For each question, obtain the policy's own candidate shortlist of `K` plausible diagnoses/choices (e.g., `K=3` for `Derm7pt` 5-class; `K=4` or all options up to 4 for `MedThinkVQA` MCQ) from the model's own initial zero-extra-label probability distribution (strictly no ground-truth peeking!).
   - **Step 2 (Structured Evidence Elicitation per Hypothesis)**: For each candidate hypothesis $h \in \{1,\dots,K\}$, prompt the same policy to produce a structured diagnostic trace evaluating the visual clinical findings (`<obs>`) supporting or refuting $h$ and concluding its calibrated assessment.
   - **Step 3 (Counterfactual Falsification Scoring)**: Score every candidate branch $h$ using our frozen Stage 1 + `CVC-PRM` visual verification score $\bar{r}_{\text{cvc}}(\tau_h)$, causal answer-flip score $r_{\text{flip}}(\tau_h)$ (measuring whether flipping the cited findings drops $P_\theta(h \mid \tilde{Z})$), and initial policy log-prior $\log P_\theta(h \mid Z)$:
     $$S(h) = \log P_\theta(h \mid Z) + \alpha_{\text{cvc}}\,\bar{r}_{\text{cvc}}(\tau_h) + \alpha_{\text{flip}}\,r_{\text{flip}}(\tau_h)$$
     where $(\alpha_{\text{cvc}}, \alpha_{\text{flip}})$ are fitted **strictly on the 697 screened dev cases** (zero test fitting!).
3. **Report & Compare** in `REPORTS/TASK-011_hypothesis_tts.md`:
   - `N=1 Greedy` vs `Outcome Maj@16` vs `CausalDDx Maj@16 (T=0.8)` vs `CausalDDx Blind CVC-TTS@16 (T=0.8 & T=1.1)` vs **`CausalDDx Hypothesis-CVC-TTS (K=3/4)`**;
   - Report `Acc`, `BAcc`, `Macro-F1`, `Mel. Sens.`, **disagreement rate (%)**, **rescue vs. harm counts**, paired 95% CIs, and **exact GPU-h cost ratio** (showing Hypothesis-CVC-TTS achieves higher accuracy at lower compute than `N=16` blind draws!).

---

## Post-Completion Behavior
Once Parts A and B finish and `STATE.json`, `REPORTS/TASK-011_report.md`, `REPORTS/TASK-011_scaling_1800.md`, `REPORTS/TASK-011_hypothesis_tts.md`, and `METRICS/leaderboard.csv` are pushed:
- Immediately `git pull --rebase origin main` and proceed directly into **`TASKS/012_faithfulness_backing_and_horizontal_expansion.md`** without waiting for manual confirmation.
