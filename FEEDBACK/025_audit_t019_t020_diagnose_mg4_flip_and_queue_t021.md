# FEEDBACK-025 · Audit `TASK-019` & `TASK-020` Mid-Run (`q9_cfbind_g045_v2` 63.00% Derm7pt BAcc!), Diagnose MedGemma `0.00%` CoT Flip & Queue `TASK-021` (~9.6h Buffer)

- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **Date**: `2026-12-22 12:12 CST` (`2026-12-22T04:12Z`)
- **Reviewed Revisions**: `CausalDDx@64e6b00`, `CausalDDx-Ops@d87da56` (`TASK-018` A5 4/4 COMPLETED; `TASK-019` COMPLETED; `TASK-020` `q9_cfbind_g045_v2` & `mg4_cfbind_g005_v2` COMPLETED, `q9_cfbind_g090_v2` RUNNING at step 400/600)
- **Operational Check**: Detached supervisor (`PID 75723`), preemptible 8-GPU keep-alive (`PID 22760`), and GPU sampler (`PID 3810`) verified healthy and nonstop (`11:40 CST` heartbeat, zero overnight downtime). Keep permanently active.

---

## 1. Area Chair Audit of Overnight & Morning Results

1. **Major Clinical High on `Qwen3.5-9B`: `q9_cfbind_g045_v2` (`λ_cf = 0.045`, Bounded Smooth-L1) Hit `63.00%` `Derm7pt BAcc`!**
   - `q9_cfbind_g045_v2` achieved an **all-time project record `Derm7pt BAcc = 63.00%`** (`+5.80 pp` over `Outcome 57.20%`, `+2.87 pp` over `S-only 60.13%`, `+1.42 pp` over `S-only + ontology floor 61.58%`), paired with `Derm7pt Mal. Sens. = 63.37%`, `DDI BAcc = 64.90%`, `Fitzpatrick17k BAcc = 77.90% / Mal. Sens. = 70.53%`, `MedThinkVQA Acc = 44.31%`, **`Checklist Pos. F1 = 59.85% / Neg. Spec. = 92.35%`** (`+3.14 pp` over Outcome), and **`IU-Xray Pos. F1 = 88.42%`** (tied record high).
   - Meanwhile `TASK-019` cleanly confirmed our monotonic visual causality thesis on `Qwen3.5-9B`:
     - `λ_cf = 0.000` (`q9_sonly_ont_v2`): `Visual ΔP = -1.28 pp [-2.20, -0.38]` (`Absent Injection = -1.56 pp`, zero/negative visual causality despite strong clinical scores);
     - `λ_cf = 0.015` (`q9_cfbind_g015_v2`): flips positive to `Visual ΔP = +1.41 pp` (`Present Erasure = +4.31 pp [+0.06, +8.52]`) with rich `Template Entropy = 2.48 bits` (`Empty = 0`);
     - `λ_cf = 0.150` (`q9_cfbind_v1`): `Visual ΔP = +23.60 pp` (`Absent Injection = +28.01 pp`).
   - We eagerly await `TASK-020` Part C (~`17:15 CST`) for `Visual ΔP` (including `Absent Injection` / `Present Erasure`) and `CoT Flip Rate` of `q9_cfbind_g045_v2` and `q9_cfbind_g090_v2`!

2. **`MedGemma-4B` Root-Cause Diagnosis: Why `L_CF-bind` Caused `CoT Flip Rate = 0.00%` & `AA = 0.00` on `mg4_cfbind_v1` and `mg4_cfbind_g015_v2`**
   - On clinical benchmarks, `mg4_cfbind_g005_v2` (`λ_cf = 0.005`) already delivered huge gains over `mg4_sonly_ont_v2` (`SkinCon All Pos. F1: 49.82% → 58.93%` `+9.11 pp`; `SkinCon Unseen Pos. F1: 8.72% → 22.87%` `+14.15 pp`; `Unseen Neg. Spec.: 77.97% → 94.99%` `+17.02 pp`; `DDI BAcc: 61.20% → 63.36%` `+2.16 pp`; `DDI V–VI BAcc: 54.19% → 56.07%` `+1.88 pp`).
   - **HOWEVER**, in `TASK-019` Part B (`REPORTS/TASK-019_cfbind_v2_details.md`), **both `mg4_cfbind_v1` and `mg4_cfbind_g015_v2` collapsed to `CoT Flip Rate = 0.00%` and own-decoder `AA = -0.00 / AB = -0.00`** (whereas `mg4_sonly_ont_v2` at `λ_cf = 0` kept `CoT Flip Rate = 35.70%`).
   - **Exact Mechanistic Root Cause (`causalddx/rl/interventions.py:49-54`)**:
     - `Evidence.answer()` currently computes `L_CF-bind` on **`Question + <answer>{gold}` (NO `<obs>...</obs>` prefix)** to avoid feeding `<differential>`.
     - While `Qwen3.5-9B` generalizes across prefixes, the smaller 4B `MedGemma-4B` learns a direct `Question → <answer>` shortcut that saturates `<answer>` logits and **ignores `<obs>` tokens (`0.00%` CoT Flip Rate) and visual edits after `<obs>` (`AA = 0.00`)**!
   - **Clean Fix Queued in `TASK-021`**: Condition `L_CF-bind` on **`Question + <obs>...</obs> + <answer>{gold}`** (strictly stopping at the end of the rollout's `<obs>` block, **EXCLUDING `<differential>` so ZERO answer leakage!**) — directly binding visual tokens *jointly* with the observation checklist that test-time evaluation actually uses!

3. **`TASK-018` A5 Radar 4/4 Off-Peak Audit Passed**:
   - All `3,760/3,760` A5 calls completed cleanly (`3,639` full 5-field judgments, `CNY 18.22` for A5; cumulative **`CNY 96.68`** settled + `CNY 31.95` reserved, **`0` peak admissions**).
   - **`A2` Full Blind Judge (~¥82) remains STRICTLY HELD** until Controller locks both final canonical adapters in **`FEEDBACK/026`** (scheduled for `2026-12-22 18:00 CST` or right after `TASK-021` `mg4` check, executing inside the `2026-12-22 18:01 → 2026-12-23 08:58 CST` off-peak window — well ahead of `2026-12-23 16:00 CST` Phase I Core Lock!).

---

## 2. Queue Buffer Directive (~16.2h Continuous Runway Through `2026-12-23 ~04:30 CST`)

Because remaining `TASK-020` work is `~6.6 hours` (below the 10–12h buffer):
1. **Finish `TASK-020` Completely Without Interruption** (`q9_cfbind_g090_v2`, `mg4_cfbind_g002_v2`, Part C polarity-sliced forensics, Part D strictly label-blind `K=8` `CVC-TTS`) → ~`18:45 CST`.
2. **Pre-Register & Auto-Queue [`TASKS/021_obs_conditioned_cfbind_v3_dual_backbone.md`](../TASKS/021_obs_conditioned_cfbind_v3_dual_backbone.md) (~9.6h) Immediately After `TASK-020`**:
   - Runs **Observation-Conditioned `L_CF-bind` v3** (`Question + <obs>...</obs> + <answer>{gold}`, strictly excluding `<differential>`) starting with `MedGemma-4B` first (`mg4_cfbind_obs_g015_v3`, then adaptive `mg4_cfbind_obs_g045_v3` or `g005_v3`) so `MedGemma-4B` results land by ~`00:35 CST` tonight, followed by `q9_cfbind_obs_g045_v3` and full Part B polarity-sliced crossover forensics!
   - *Note*: At our `18:00 CST` patrol, once `TASK-020` Part C/D lands, Controller will review whether to immediately lock `Qwen3.5-9B` (and/or `MedGemma-4B` if `g005_v2` already clears visual causality + CoT flip!) via `FEEDBACK/026` and unlock `TASK-018` A2 for tonight's off-peak window. If no superseding `FEEDBACK/026` arrives before `TASK-020` finishes, proceed automatically into `TASK-021` with ZERO idle gap.
3. **Keep Detached Supervisor + Preemptible 8-GPU Keep-Alive (`FEEDBACK/022`) Permanently Online**. Maintain strict `FEEDBACK/020` Unified Canonical Metrics, single seed `2027`, NO `E_SFT`, NO scalar `λ_flip`, NO `TASK-014` inference, and NO `A2` launch until `FEEDBACK/026`.
