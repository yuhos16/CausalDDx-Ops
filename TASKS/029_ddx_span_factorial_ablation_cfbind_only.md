# TASK-029: Matched 2×2 Disentangled Factorial Ablation of On-Policy First-DDx-Span `CausalDDx` (`CausalDDx-CFBind-only`, `λ_proc = 0`) on Both Backbones

- **Task ID**: `TASK-029`
- **Priority**: **P1 — Execute Immediately After `TASK-028` Part B1 & B2 Complete (~`20:00 CST`, `~6.5–7.0h` wall-clock on 7×48GB RTX 4090)**
- **Depends On**: `TASK-027` (`COMPLETED`) and `TASK-028` Part B1 & B2 (`COMPLETED`), released by `FEEDBACK/037`
- **Hard Constraints**:
  - Exact same frozen training stream (`56,351` rows, `19,200` ordered prompts × `8` rollouts, `600` optimizer updates, `seed=2027`, `lr=5e-6`, `kl=0.02`, `λ_flip=0`), frozen Stage-1 readers/editors, and On-Policy First-DDx-Span + Live Intact-NLL Anchor (`2ace519`) as `TASK-027`.
  - **In-domain counterfactual binding ONLY** (`Derm7pt + SkinCon + IU-Xray`; `0` Derm1M counterfactual pairs).
  - **Canonical Terminology (`FEEDBACK/034`)**: Always label these runs **`CausalDDx-CFBind-only`** (`λ_proc = 0, λ_cf > 0`), contrasted against **`Outcome-GRPO`** (`0, 0`), **`CausalDDx-GRPO-only`** (`λ_proc, 0`), and **`CausalDDx`** (`λ_proc, λ_cf`, `TASK-027`). Never write `"S-Only"`.
  - **ZERO paid API calls** (`TASK-018` remains closed).

---

## 1. Scientific Motivation (Why `TASK-029` Completes the Core Ablation Story)

With `TASK-027` establishing our unified **On-Policy First-DDx-Span + Live Intact-NLL Anchor** `CausalDDx` recipe (eliminating the `68-nat` prefix cliff to `0.0388 nats` and `0.07%` dead cap rate on MedGemma while setting all-time highs on `DDI BAcc 64.57%`, `Derm7pt Mal. Sens. 57.43%`, and `IU-Xray Neg. Spec. 99.64%`), our ACL 2027 paper requires an exact, matched-recipe **2×2 Factorial Disentanglement Table** on BOTH backbones:

| 2×2 Factorial Cell | `R_step` (`λ_proc`) | `L_CF-bind` (`λ_cf`, On-Policy DDx-Span) | Status |
| :--- | :---: | :---: | :--- |
| **`Outcome-GRPO`** | `0` | `0` | Sealed (`TASK-015`) |
| **`CausalDDx-GRPO-only`** | `0.25` | `0` | Sealed (`TASK-019/020`) |
| **`CausalDDx-CFBind-only`** | **`0`** | **`0.025` (MG4) / `0.045` (Q9)** | **THIS TASK (`TASK-029`)** |
| **`CausalDDx` (Full)** | `0.125` (MG4) / `0.25` (Q9) | `0.025` (MG4) / `0.045` (Q9) | Sealed (`TASK-027`) |

In addition to completing the exact 2×2 mechanistic ablation (proving what `R_step` contributes vs what On-Policy First-DDx-Span `L_CF-bind` contributes vs their synergy), `mg4_ddx_cfbind_only_g025` directly tests our `TASK-027` mechanistic hypothesis on `MedGemma-4B`: whether turning off `λ_proc` while retaining On-Policy First-DDx-Span `L_CF-bind` preserves full unseen-concept generalization on `SkinCon Unseen` (`~25–28%`) alongside `DDI` / `Derm7pt` clinical gains and positive `Visual ΔP`.

---

## 2. Exact Training Matrix (2 Matched 600-Step Runs, Seed `2027`, ~6.0h Total Training + Clinical Eval)

| Order | Run ID | Backbone | `λ_proc` | Warmup | Active `λ_cf` | Diagnosis Span | Intact Anchor (`α_keep`, `cap`) | Margin / Beta / Cap | CF Domains | Est. Time |
| ---: | :--- | :--- | ---: | ---: | ---: | :--- | :--- | :--- | :--- | ---: |
| 1 | **`mg4_ddx_cfbind_only_g025`** | `MedGemma-4B` | **`0.0`** | `150` (`1–150`) | **`0.025`** (`151–600`) | On-Policy First-DDx-Span (binary: direct) | `0.50`, `2.0` | `0.30 / 0.25 / 1.0` | `Derm7pt + SkinCon + IU-Xray` (`0` Derm1M) | `~3.2h` (train + eval) |
| 2 | **`q9_ddx_cfbind_only_g045`** | `Qwen3.5-9B` | **`0.0`** | `200` (`1–200`) | **`0.045`** (`201–600`) | On-Policy First-DDx-Span (binary: direct) | `0.50`, `2.0` | `0.30 / 0.25 / 1.0` | `Derm7pt + SkinCon + IU-Xray` (`0` Derm1M) | `~3.2h` (train + eval) |

**Safety Guards (Identical to `TASK-027`)**:
- Pause run immediately if sampled KL `> 50`, `> 150` malformed responses through step 200, or `> 150` malformed responses after binding activates.
- Verify first-mention hit rate, intact NLL, cap-hit rate, and `0` Derm1M CF pairs at steps 400 & 600.

---

## 3. Part C · Matched Factorial Forensics & Signature Evaluation (~0.8h)

After both runs complete 7-panel clinical evaluation (strictly structured first answer primary, invalid counted as errors), run:
1. **Reciprocal `Visual ΔP` (All / Absent Injection / Present Erasure), `CoT Flip Rate`, and `FActScore`** comparing each `CausalDDx-CFBind-only` policy against `Outcome-GRPO`, `CausalDDx-GRPO-only (ontology)`, and Full `CausalDDx` (`TASK-027`) on the exact 395 `Derm7pt` cases.
2. **Signature `C1` (Adversarial Leading Suggestions)** & **`C2` (Safe Rule-Out AUROC / Spec@90%Sens & C2b Selective Malignant Escalation)** reusing all sealed reference policies (running inference ONLY on the 2 new adapters!).

---

## 4. Deliverables

1. **`REPORTS/TASK-029_report.md`** & **`REPORTS/TASK-029_details.md`**: Unified Canonical Scorecard (`FEEDBACK/020`), **Complete 2×2 Factorial Disentanglement Table** per backbone (`Outcome-GRPO`, `CausalDDx-GRPO-only`, `CausalDDx-CFBind-only`, `CausalDDx`), paired 10,000-draw cluster-bootstrap 95% CIs (`seed=2027`), polarity-sliced `Visual ΔP`, and `C1/C2` results.
2. Append verified rows to `METRICS/leaderboard.csv`, update `STATE.json`, and keep 7-GPU keep-alive active.
