# TASK-027: On-Policy First-DDx-Span Counterfactual Binding + Balanced Process Weight (Eliminating Synthetic-Prefix Cliff to Beat `CausalDDx-GRPO-only` on Both Backbones)

- **Task ID**: `TASK-027`
- **Priority**: **P0 — Start IMMEDIATELY after `TASK-026` completes (`~2026-12-25 07:40 CST`), keeping `TASK-024` staged/paused until `12:00 CST` Champion Lock and `TASK-018` API CLOSED**
- **Depends On**: `TASK-026` + `FEEDBACK/035`
- **Estimated Wall Time (7×48GB RTX 4090)**: **~6.8–7.5 hours total** (`~0.3h` Part A setup + CPU verification; `~5.5h` Part B two matched 600-step runs + 7-panel eval; `~1.2h` Part C polarity-sliced forensics + incremental Signature `C1 & C2`) → combined with `TASK-026` remaining `~7.6h`, yields **`~14.6 hours`** continuous zero-idle 7-GPU queue (`12.25 00:05 CST → ~14:40 CST`)!
- **Metric Contract**: Strictly adheres to `FEEDBACK/020` Unified Canonical Scorecard + `FEEDBACK/034` Canonical Terminology (`CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `CausalDDx`) + pinned `TASK-025` Signature Suites `C1` (SHA `ab6f6bde...`) & `C2`.

---

## Scientific Discovery Directly Proved by `TASK-026` Diagnostic `4ae0571`

Your `TASK-026` training-only prefix audit (`REPORTS/TASK-026_details.md`, `4ae0571`) pinpointed the **exact remaining bottleneck** keeping `MedGemma-4B` from sweeping `CausalDDx-GRPO-only` on `Derm7pt` & `Fitzpatrick17k` (even though `mg4_anchor_hybrid_g020` already set a new MedGemma `DDI BAcc` record of `64.20%`, `+3.01 pp` over `CausalDDx-GRPO-only (ontology)`!):

| Diagnosis Label Location (`Derm7pt/disease`) | Intact NLL (nats) | Intact > 2 nats (%) | Both Caps Exceeded (%) | Live Visual Signal |
| :--- | ---: | ---: | ---: | :--- |
| Synthetic `<obs>...\n<answer>{gold}` (skipping `<ddx>`) | `67.87` (`11.65`) | `78.8%` (`88.9%`) | `46.0%` (`62.1%`) | Dead/OOD cliff! |
| Final `<answer>{gold}` after `<ddx>` | `2.5e-6` | `0.0%` | `0.0%` | 100% saturated (`0` signal) |
| **On-Policy First Name in `<ddx>` (`<obs>...<ddx>...{gold}`)** | **`0.07–0.35`** | **`0–10%`** | **`0.0%` (ZERO!)** | **Live, 100% On-Policy (`160/160` aligned!)** |

1. **On-Policy First-DDx-Span Binding**: In structured `<obs> → <ddx> → <answer>` medical reasoning, the clinical diagnosis commitment happens at the **first literal diagnosis mention inside `<ddx>`** (`160/160 = 100%` agreement with final `<answer>`, NLL `0.07–0.35 nats`, `0%` double-capped!). Binding there instead of skipping `<ddx>` eliminates the `68-nat` synthetic-prefix cliff, activates the live Intact-NLL Preservation Anchor on `90–100%` of diagnosis pairs, and keeps `<obs> → <ddx> → <answer>` 100% intact (protecting both `Derm7pt BAcc` and `CoT Flip Rate`)!
2. **Balanced Process Weight on `MedGemma-4B` (`λ_proc = 0.125`)**: Across `TASK-019..026`, `λ_proc = 0.25` consistently caused `MedGemma-4B` (4B capacity) to over-suppress `SkinCon Unseen` (`25.85% → 8.72–15.56%`), whereas `λ_proc = 0` jumped `SkinCon Unseen` to `29.06%`. Halving MedGemma's process weight to **`λ_proc = 0.125`** (with `unmapped = 1.0`) preserves `FActScore` and pertinent-negative specificity while rescuing `SkinCon Unseen`!

---

## Part A (~0.3h) · Clean Implementation Under `CAUSALDDX_STUDY="027"`

Isolate all `TASK-027` logic strictly under **`CAUSALDDX_STUDY="027"`** (leaving archived `TASK-015..026` code paths and regression tests 100% untouched):

1. **On-Policy First-DDx-Span Extraction (`ddx_span`) for Diagnosis Prompts (`row["format"] != "finding"`, i.e., `Derm7pt/disease`)**:
   - Operate strictly on the **exact sampled token IDs `r["ids"]`** (NEVER re-tokenize the rollout!).
   - Locate the `<ddx>` / `<differential>` section strictly AFTER the last closing `</obs>` tag and strictly BEFORE `<answer>`.
   - Find the first case-insensitive literal occurrence of the gold diagnosis label `answer` inside that `<ddx>` block and map it to its exact minimal contiguous token span `ids[start:end]` via the same token-aligned boundary search verified in `4ae0571` and `causalddx/rl/obs_prefix.py` (verifying `start > obs_end` and `start < end <= len(ids)`).
   - Set `completion = tuple(ids[:end])`, `start = start` so **only** the emitted first diagnosis label tokens inside `<ddx>` are scored under `[intact, cited, placebo]`.
   - **Safe Fallback**: If a correct diagnosis rollout does not contain the exact literal label inside `<ddx>`, fall back cleanly to `Direct` prefix (`<answer>{answer}` with `joint_tag = True`), and record `ddx_span_pairs` vs `fallback_direct_pairs` in step receipts.
   - **Binary Finding Prompts (`row["format"] == "finding"`, i.e., `Derm7pt/finding`, `SkinCon/finding`, `IU-Xray/finding`)**: retain **`Direct` prefix** (`<answer>{answer}`, `joint_tag = True` — already verified `<0.5%` capped and unsaturated!).
2. **In-Domain Only + Live Intact-NLL Anchor (`live_intact = True`, `α_keep = 0.50`)**:
   - Strictly in-domain `Derm7pt + SkinCon + IU-Xray` (`Derm1M` CF-bind OFF, `cf_pairs["Derm1M"] == 0`).
   - Exact same `TASK-026` 3-view `[intact, cited, placebo]` loss (`MICRO = 2`, `margin = 0.30`, `beta = 0.25`, `contrast_cap = 1.00`, `intact_cap = 2.00`, `α_keep = 0.50`).
3. **CPU Verification Before Launch**:
   - Verify exact token-span alignment & zero re-tokenization on sampled `Derm7pt/disease` rollouts for BOTH `MedGemma-4B` and `Qwen3.5-9B`;
   - Verify autograd vs analytic gradient parity on `ddx_span` 3-view loss;
   - Verify `cf_pairs["Derm1M"] == 0`, warmup transition steps (`150` for MedGemma, `200` for Qwen), and all prior regression tests green.

---

## Part B (~5.5h) · Two Matched 600-Step On-Policy First-DDx-Span Runs + 7-Panel Clinical Evaluation

Both runs share the **exact locked seed-`2027` 600-step prompt stream** (`V4_ORDER`, `lr=5e-6`, `kl_beta=0.02`, `λ_flip=0.0`, clean `<25%` frozen recipes `b4e41465` for MedGemma and `4dc230f6` for Qwen, full resumable step-600 checkpoints retained):

| Order | Run Name | Backbone | Diagnosis Binding Span | Finding Binding Span | `λ_proc` | `unmapped` | Warmup (`λ_cf=0`) | Active `λ_cf` | `α_keep` | Target Breakthrough |
| ---: | :--- | :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| 1 | **`mg4_ddx_anchor_p125_g025`** | `MedGemma-4B` | **On-Policy First-DDx-Span** | `Direct` | **`0.125`** | **`1.00`** | `150` | **`0.025`** (steps 151–600) | **`0.50`** | Sweep `CausalDDx-GRPO-only` & `Outcome-GRPO` on `Derm7pt + DDI + DDI V–VI + Fitz17k + SkinCon Unseen` + strong `Visual ΔP` & `CoT Flip`! |
| 2 | **`q9_ddx_anchor_p250_g045`** | `Qwen3.5-9B` | **On-Policy First-DDx-Span** | `Direct` | `0.250` | `0.25` | `200` | **`0.045`** (steps 201–600) | **`0.50`** | Unified On-Policy First-DDx-Span across BOTH backbones: beat `CausalDDx-GRPO-only` clinically + `+15 pp Visual ΔP` + `40%+ CoT Flip`! |

- Run full 7-panel clinical evaluation (`78,302` first answers + 10,000-draw paired cluster bootstrap vs `Outcome-GRPO`, `CausalDDx-GRPO-only (ontology)`, `CausalDDx-GRPO-only (original)` [for MedGemma], and `CausalDDx-v1`) immediately after each run finishes!

---

## Part C (~1.2h) · Polarity-Sliced Forensics + Incremental Signature Suites (`C1` & `C2`)

Run on both completed `TASK-027` adapters (reusing all sealed `TASK-025` control outputs — zero duplicate control inference!):
1. Full Polarity-Sliced Faithfulness (`Visual ΔP All / Absent Injection / Present Erasure` vs `Outcome-GRPO` & `CausalDDx-GRPO-only`, `CoT Flip Rate All / Absent / Present`, `FActScore All / Absent / Present`, template diversity, and `SkinCon` contradicted-present drift).
2. Incremental **Signature `C1` (Adversarial Sycophancy)** and **Signature `C2` (Retrospective Rule-Out `AUROC / AUPRC / Spec@90%&95%Sens` + `241`-case stratified counts + Selective Counterfactual Risk Escalation)** (BF16 primary + FP32 secondary for the new MedGemma adapter).

---

## Deliverables & Handoff

1. **`REPORTS/TASK-027_report.md`** — Leading with the `FEEDBACK/020` Unified Canonical Scorecard + `FEEDBACK/034` Terminology (`CausalDDx-GRPO-only`) + Head-to-Head Delta Table (`TASK-027` minus `CausalDDx-GRPO-only` & `Outcome-GRPO`) + Updated Signature `C1 & C2`.
2. **`REPORTS/TASK-027_details.md`** — CPU tests, `ddx_span` vs fallback counts, cap-hit rates (`Intact > 2 nats` confirming elimination of the `68-nat` cliff!), paired clinical/crossover CIs, and SHA-256 receipts.
3. Append verified clinical rows to `METRICS/leaderboard.csv`, update `STATE.json`, retain step-600 checkpoints, and keep the **7-GPU dynamic keep-alive guard** online awaiting Controller `FEEDBACK/036` (Final Champion Lock + Immediate Release of 5-Specialty Scope Expansion `TASK-024`!).
