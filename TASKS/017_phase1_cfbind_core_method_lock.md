# TASK-017: Phase I-A Core Breakthrough — Differentiable Counterfactual Visual Binding (`L_CF-bind`), Ontology Fix & Dual-Backbone Core Lock

- **Task ID**: `TASK-017`
- **Priority**: **P0 — PREEMPTS `TASK-014` inference AND supersedes `TASK-016` ordering**
- **Trigger Condition**: Start **immediately** after `TASK-014` finishes pinning/validating its current dataset archive (pause `TASK-014` inference and defer both `TASK-014` inference and `TASK-016` Part B 3-seed replications until after the `2026-12-23 16:00 CST` core-lock milestone).
- **Estimated Wall Time (8×48GB RTX 4090)**: **~13.5–14.5 hours total** (6 matched 600-step single-seed runs + 7-panel eval + full reciprocal visual crossover & forensic audit)
- **Core Lock Deadline**: `2026-12-23 16:00 CST` (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **API Dependency**: **NONE** (100% local 8×4090 GPU; the off-peak-only `deepseek-flash` modules A1/A2/A4/A5 will follow in `FEEDBACK/019` once the API key path is mounted).

---

## 1. Scientific Diagnosis From `TASK-015` Part C (`2c0aff3`)

`TASK-015` Part C gave us three decisive findings:
1. **Major Wins**:
   - Per-domain calibration cut `SkinCon` contradicted-present reward drift in half (`59.44% → 29.60%` on Qwen; `49.71% → 28.69%` on MedGemma; `0.00%` on IU-Xray).
   - Both `q9_sonly_v1` and `mg4_sonly_v1` completely fixed dark-skin `DDI V–VI` sensitivity (`58.33%` matching Outcome on Qwen; `45.83%` beating Outcome by `+8.33 pp` and legacy `v4` by `+14.58 pp` on MedGemma) and hit all-time best `Fitzpatrick17k` (`78.60%` / `78.07%`).
   - `q9_cvc_enh_v1` drove pure-text `Lanham CoT Flip` to `51.90%` (`+33.92 pp` over Outcome, `+36.71 pp` over S-Only) and all-time best `SkinCon Pos F1` (`64.45%`, `Unseen +2.36 pp` vs S-Only).
2. **Two Exact Root Failure Modes Solved by `TASK-017`**:
   - **Root Cause A (Why `Fixed-input decoder` visual crossover was `0/4` positive even at `lambda_flip = 0.50`)**: In GRPO, scalar `r_flip` is evaluated under `@torch.no_grad()`, so $\nabla_\theta \mathcal{L}_{\text{GRPO}}$ **never backpropagates through the edited visual tokens $z_{\text{cited}}$ vs $z_{\text{placebo}}$**. Scalar RL can only optimize which text tokens the policy emits (`Input source` effect + `360/395` template collapse to 2 patterns), not the decoder's visual-to-diagnosis attention weights on a fixed input!
   - **Root Cause B (`[unmapped]` escape + MedGemma Derm7pt over-thresholding)**:
     - In `causalddx/rl/reader.py`, `information()` returned `1.0` for any concept missing from `counts[domain]`, while frequent registered negatives got `0.25–0.35`, causing `q9_sonly_v1` to escape into `[unmapped] → [unmapped] → [unmapped]` (`172/395`, only `232/1185` matched checklist mentions).
     - On `MedGemma · Derm7pt · present`, the strict `<25%` false-reward cap forced `δ = 0.625` where `True mean first = +0.0139` (`True mean uniform = -0.1274`), suppressing `mg4_sonly_v1` `Derm7pt Checklist Pos F1` to `47.74%`.

---

## 2. Three Surgical Algorithmic Upgrades (Zero SFT / Zero Stage-1 FiLM Retraining)

All frozen Stage-0 SFT adapters (`q9_sft_acl_v1/step_0002643`, `mg4_sft_acl_v1/step_0002643`), frozen Stage-1 FiLM operators (`q9_film_acl_v2`, `mg4_film_acl_v2`), frozen `78,012`-query training reader caches (`γ = 0.0`, support `S` only — `E_SFT` permanently retired), 600-step horizon, and `seed = 2027` (`V4_ORDER`) remain strictly unchanged.

### Upgrade 1 · Ontology-Aligned Unmapped Floor (`causalddx/rl/reader.py`)
In `information(counts, domain, concept, sign)`:
- When `domain in DOMAINS` (`Derm7pt`, `SkinCon`, `IU-Xray`) and `canonical(concept) not in counts[domain]`, return **`0.25`** (the same minimum floor as low-information filler, instead of `1.0`).
- Keep `domain == "Derm1M"` at `1.0` (unchanged until offline `Derm1M` concept ontology annotations are ready in Phase I-B).
- Effect: eliminates `[unmapped]` reward arbitrage while preserving true training-prior Shannon surprisal `w_info ∈ [0.25, 2.0]` across all registered clinical findings.

### Upgrade 2 · Universal Train-Only Calibration Viability Floor (`True mean first >= 0.20`)
Strictly on the existing frozen `78,012`-query training fold (ZERO held-out label access, reusing the exact `TASK-015` Part 0 training receipts):
- For every `(backbone, domain, polarity)` calibration cell, enforce a universal viability guard: after selecting the smallest `δ >= 0` meeting `<25%` contradicted positive-reward rate, verify that the resulting `True mean first >= 0.20`.
- If `True mean first < 0.20`, minimally step `δ` downward in `0.125` increments (re-fitting `τ ∈ [0.125, 6.0]` on the identical objective at each step) until `True mean first >= 0.20` (floor `δ >= 0.0`).
- Note: By `REPORTS/TASK-015_esft_verifier_audit.md`, every Qwen cell (`0.368–0.616`) and every other MedGemma cell (`0.224–0.455`) already satisfies `>= 0.20` and remains **bit-for-bit identical**; ONLY `MedGemma · Derm7pt · present` (`0.0139`) is cleanly restored to positive viability. Record the new signed MedGemma recipe SHA-256 and calibration table in `REPORTS/TASK-017_cfbind_core.md`.

### Upgrade 3 · Differentiable Counterfactual Visual Binding Loss (`L_CF-bind`)
Directly inside the Stage-2 ZeRO-2 policy update (`scripts/reader_policy.py` / `grpo_policy.py`), add a differentiable auxiliary loss over the already-selected eligible `(cited, placebo)` intervention pairs `P` in the current rank batch (correct rollouts with a verified high-information cited concept `c+` and an uncited same-domain placebo concept `c-`, using the exact same deterministic `reader.select()` logic as `TASK-015`):

$$\mathcal{L}_{\text{CF-bind}}(\theta) = \frac{1}{|P|}\sum_{(q_{\text{cited}}, q_{\text{placebo}})\in P} \left[ \underbrace{\text{ReLU}\!\left(m - \big(\ell_\theta(q_{\text{placebo}}) - \ell_\theta(q_{\text{cited}})\big)\right)}_{\text{Cited-vs-Placebo Visual Causal Margin}} + \alpha_{\text{loc}}\underbrace{\big(\ell_\theta(q_{\text{placebo}}) - \text{sg}(\ell_\theta(q_{\text{intact}}))\big)^2}_{\text{Placebo Invariance Anchor}} \right]$$

where:
- $\ell_\theta(q) = \sum_{t \in y^*} \log \pi_\theta(y^*_t \mid z, x, o, y^*_{<t})$ is the exact summed gold-answer log-probability under teacher-forced prefix `(x, o)` matching `reader_runtime.py:297`.
- Stage-1 FiLM latent edits `z_cited` and `z_placebo` are computed under `torch.no_grad()` (frozen Stage-1 FiLM operator — zero FiLM weight updates), and **gradients flow ONLY into the trainable policy LoRA weights $\theta$**.
- Stop-gradient $\text{sg}(\ell_\theta(q_{\text{intact}}))$ reuses the intact log-probability already computed (or computed under `torch.no_grad()`), anchoring placebo edits to leave the diagnosis invariant so the policy cannot cheat by inflating $\ell_\theta(q_{\text{placebo}})$.
- Fixed hyperparameters (no tuning on held-out):
  - `m = 0.50` (log-prob margin; $\approx 39\%$ relative gold-prob drop under cited vs placebo visual edit)
  - `alpha_loc = 0.50`
  - `lambda_cf = 0.15` (total step objective: $\mathcal{L}_{\text{GRPO}} + \lambda_{\text{cf}} \mathcal{L}_{\text{CF-bind}}$)
- **Memory & ZeRO-2 Safety**:
  - Micro-batch `L_CF-bind` pairs (`cf_micro <= 2` or `4`, respecting `checkpoint_above` activation checkpointing) and accumulate gradients into DeepSpeed `engine` **within the same optimizer step** (ensure every rank participates cleanly even if `|P| = 0` on a rank, by syncing `has_pairs` or passing a zero-weighted dummy scalar so ZeRO-2 gradient reduction never hangs!).
  - Log `cf_loss`, `cf_margin_mean`, `cf_active_frac`, `cf_placebo_drift`, and `cf_pairs` at every step in `train.jsonl` and verify bitwise CPU receipt + gradient-flow unit tests before launching GPU training.

---

## 3. Phase I-A Experiment Matrix (6 Matched 600-Step Runs, Single Seed `2027`)

Execute all 6 runs in the exact order below (each `600` steps, `seed = 2027`, identical `V4_ORDER`, `lr = 5e-6`, `kl_beta = 0.02`, `step_beta = 0.25`, `kappa = 3.0`, `fn_cost = 0.50`, `duplicate_penalty = -0.50`, `train_only = True`):

| Order | Run Name | Backbone | Upgrades 1 & 2 | `lambda_cf` (`L_CF-bind`) | Scalar `lambda_flip` | Purpose |
| ---: | :--- | :--- | :---: | ---: | ---: | :--- |
| 1 | **`q9_cfbind_v1`** | Qwen3.5-9B | Yes | **`0.15`** | `0.00` | Primary candidate (pure differentiable visual causal binding) |
| 2 | **`mg4_cfbind_v1`** | MedGemma-4B | Yes | **`0.15`** | `0.00` | Primary candidate on 2nd backbone |
| 3 | **`q9_cfbind_hybrid_v1`** | Qwen3.5-9B | Yes | **`0.15`** | **`0.10`** | Hybrid (differentiable binding + gentle scalar contrast) |
| 4 | **`mg4_cfbind_hybrid_v1`** | MedGemma-4B | Yes | **`0.15`** | **`0.10`** | Hybrid on 2nd backbone |
| 5 | **`q9_cvc_enh_f015_v1`** | Qwen3.5-9B | Yes | `0.00` | **`0.15`** | Pure scalar `r_flip` control (isolates `L_CF-bind` vs scalar RL!) |
| 6 | **`mg4_cvc_enh_f015_v1`** | MedGemma-4B | Yes | `0.00` | **`0.15`** | Pure scalar `r_flip` control on 2nd backbone |

*(Estimated runtime: ~1.85–2.05h per run including 7-panel eval × 6 runs ≈ 11.8h + ~1.8h Part C forensic audit ≈ **13.6 hours total**.)*

---

## 4. Mandatory Clinical & Mechanistic Evaluation Suite

For **every** one of the 6 runs:
1. **7 Core Clinical Benchmarks** (`39,151` questions × 2 prompts = `78,302` first answers + separate `structured-closed-retry`, identical `TASK-013_clinical_protocol.md`, 10,000 paired bootstrap draws):
   - Paired contrasts vs `Outcome-GRPO` (`q9_outcome_acl_v2` / `mg4_outcome_acl_v2`), `S-Only-GRPO` (`q9_sonly_v1` / `mg4_sonly_v1`), legacy `v4` (`q9_cvc_acl_v4` / `mg4_cvc_acl_v4`), and `Step-Label-GRPO` (`q9_steplabel_acl_v4` / `mg4_steplabel_acl_v4`), plus `cfbind_v1` vs `cvc_enh_f015_v1` (directly quantifying differentiable `L_CF-bind` vs scalar RL `r_flip`!).
2. **Full Mechanistic & Faithfulness Forensic Suite** (identical protocol to `TASK-015` Part C):
   - **Reciprocal Visual-Edit Crossover** (all 6 new policies paired against their backbone's `Outcome-GRPO` AND `S-Only-GRPO`, explicitly reporting `Own diagonal`, `Input source`, and **`Fixed-input decoder` 95% CI** on `common_correct`, `all_eligible`, and `concordant` subsets!);
   - **Pure-Text Lanham CoT Polarity Inversion Flip Rate** (with wording control);
   - **FActScore Atomic Precision** (Overall, Present Precision, Absent Precision, Positive Hallucination);
   - **Derm7pt 7-Criterion Coverage & Template Diversity** (distinct patterns, largest pattern count, `[unmapped]` rate, negative-only rate, volunteered positive coverage);
   - **SkinCon On-Policy Calibration Drift** (paid contradicted-present reward rate).

---

## 5. Required Deliverables & Handoff

1. `REPORTS/TASK-017_report.md` — Executive summary comparing all 6 new policies against `Outcome`, `S-Only`, `v4`, and `TASK-015` `cvc_enh_v1` across the converged canonical metrics (clinical + dark-skin + visual crossover `Fixed-input decoder` + Lanham + FActScore + diversity), plus 8-GPU utilization audit.
2. `REPORTS/TASK-017_cfbind_core.md` — Full unit-test proofs, calibration table, training receipts (`cf_loss`, `cf_margin_mean`, `cf_placebo_drift`), clinical point estimates, paired bootstrap tables, and full reciprocal visual crossover tables.
3. Append verified rows to `METRICS/leaderboard.csv` and update `STATE.json` cleanly at checkpoints (`step 3, 200, 400, 600` + evals).
4. **Do NOT overwrite `outputs/paper/` v2** and **do NOT resume `TASK-014` or run `TASK-016` Part B** automatically without Controller's Phase I-B review — upon `TASK-017` completion, enter standard idle-poll waiting for `FEEDBACK/019` (which will arrive with our Phase I-B core-lock & off-peak `deepseek-flash` API directives!).
