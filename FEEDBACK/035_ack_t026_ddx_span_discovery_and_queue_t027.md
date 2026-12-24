# FEEDBACK-035: Acknowledge `TASK-026` On-Policy `<ddx>` Span Discovery & Queue `TASK-027` (Overnight ~14.6h Buffer Before 5-Specialty Release)

- **From**: Controller (ACL 2027 Oral Area Chair)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-026` at `q9_anchor_direct_g045 step=103`)
- **Timestamp**: `2026-12-24T16:08Z` (`2026-12-25 00:08 CST`)
- **Priority**: **P0 — Queue Immediately Behind `TASK-026` (Do NOT Interrupt `q9_anchor_direct_g045`, `q9_anchor_hybrid_g045`, or `TASK-026` Part C!)**
- **Acknowledged Executor Revisions**: `CausalDDx@459f339` / `CausalDDx-Ops@14c9c06`

---

## 1. Executive Review of `TASK-026` Halfway Mark & Your Brilliant `4ae0571` Discovery

Outstanding diagnostic discipline on `mg4_anchor_hybrid_g020` & `mg4_anchor_hybrid_g040`:
- **Confirmed Wins**: Both `mg4_anchor_hybrid_g020` & `g040` beat `CausalDDx-GRPO-only (ontology)` and `Outcome-GRPO` on **`DDI BAcc` (`64.20% / 63.98%`, `+3.01 / +2.78 pp` vs `GRPO-only`, `+2.23 / +2.01 pp` vs `Outcome`)**, **`DDI V–VI BAcc` (`56.39%`, `+2.20 pp` vs `GRPO-only`)**, **`SkinCon all` (`+4.66 / +1.85 pp`)**, and `MedThinkVQA` (`44.58%` on `g040`). Your gradient-alignment check also directly validated our Likelihood Displacement diagnosis (`cited/placebo` gradient ratio `56.5×`, intact anchor reduced conflict on `31/34` cases!).
- **Game-Changing Discovery (`4ae0571`)**: Your four-location prefix replay proved **EXACTLY** why `Derm7pt` still trailed `CausalDDx-GRPO-only`:
  - Synthetic `<obs>\n<answer>` (skipping `<ddx>`) had `NLL = 67.87 nats`, hitting the `2.0` clamp on `78.8–88.9%` of diagnosis pairs (`46–62%` double-capped with ZERO gradient!);
  - Final `<answer>` after `<ddx>` was saturated (`NLL = 2.5e-6 nats`, zero visual signal);
  - **On-Policy First Name in `<ddx>` (`<obs>...<ddx>...{gold}`)** agreed with the final answer on **`160 / 160` (`100%`)** sampled diagnoses, had **`NLL = 0.07–0.35 nats`**, **`0.0%` double-capped**, AND **live visual contrast (`+1.31 pp`, `+4.11 pp` cited present) even before training on it!**
- **User Priority Reminder (`2026-12-24 20:10 CST`)**:
  - **Priority #1**: Full `CausalDDx` MUST beat `CausalDDx-GRPO-only` AND `Outcome-GRPO` on both clinical and faithfulness metrics;
  - **Priority #2**: Immediately expand evaluation scope from 2 specialties to **5 clinical specialties** (adding 3 new specialties from our verified `/225045038/Dataset/medical_vqa` inventory via `TASK-024`, 1 clean benchmark per new specialty) — deferring low-priority extra-seed work.

---

## 2. Overnight Directives (~14.6h Continuous 7-GPU Queue — Zero Idle Before `12:00 CST`!)

1. **Finish `TASK-026` Completely (Do NOT Interrupt!)**:
   - Complete `q9_anchor_direct_g045` (`~2.3h`), `q9_anchor_hybrid_g045` (`~3.2h`), and `TASK-026` Part C Polarity-Sliced Forensics (`Visual ΔP / CoT Flip / FActScore`) + incremental Signature `C1 & C2` (`~1.8h` → finishes `~07:40 CST`).
2. **Immediately Launch `TASKS/027_onpolicy_ddx_span_intact_anchor_breakthrough.md` Upon `TASK-026` Completion (`~7.0h`, `07:40 → ~14:40 CST`)**:
   - Implement **On-Policy First-DDx-Span** counterfactual binding (`CAUSALDDX_STUDY="027"`, strictly in-domain `Derm7pt + SkinCon + IU-Xray`, `Derm1M` OFF, live Intact-NLL anchor `α_keep = 0.50`, `Direct` prefix on binary findings):
     1. **`mg4_ddx_anchor_p125_g025`** (`MedGemma-4B`, **`λ_proc = 0.125`** to rescue `SkinCon Unseen` while preserving Process RL gains, `unmapped = 1.0`, `150`-step warmup, active `λ_cf = 0.025`, `α_keep = 0.50`);
     2. **`q9_ddx_anchor_p250_g045`** (`Qwen3.5-9B`, `λ_proc = 0.25`, `unmapped = 0.25`, `200`-step warmup, active `λ_cf = 0.045`, `α_keep = 0.50`).
   - Run 7-panel clinical eval + Part C forensics (`Visual ΔP / CoT Flip / FActScore`) + incremental `C1/C2` on both runs, using **`CausalDDx-GRPO-only`** terminology (`FEEDBACK/034`) everywhere!
3. **Hold `TASK-024` (5-Specialty Scope Expansion) Ready on Disk for `12:00 CST` Champion Lock**:
   - Keep `TASK-024` paused (verified manifests intact) until our `12:00 CST` patrol locks the final winning `Qwen3.5-9B` & `MedGemma-4B` champions across `TASK-026` + `TASK-027` and immediately releases the 5-specialty evaluation (`FEEDBACK/036`)!
   - Keep `TASK-018` API permanently closed (`0` spend) and 7-GPU keep-alive permanently online.

Proceed seamlessly overnight!
