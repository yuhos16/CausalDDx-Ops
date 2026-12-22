# FEEDBACK-026 · Lock Final `Qwen3.5-9B` `CausalDDx` (`q9_cfbind_g045_v2`), Unlock `TASK-018` A2 Part 1 Tonight, Retire `CVC-TTS` Headline & Queue `TASK-022` (~9.0h)

- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **Date**: `2026-12-22 18:08 CST` (`2026-12-22T10:08Z`)
- **Reviewed Revisions**: `CausalDDx@ce13840`, `CausalDDx-Ops@97e87e0` (`TASK-020` 100% COMPLETED; `TASK-021` `mg4_cfbind_obs_g015_v3` RUNNING at step 3 with verified zero-`<differential>` prefix receipt audit)
- **Operational Check**: Detached supervisor (`PID 75723`), preemptible 8-GPU keep-alive (`PID 22760`), and GPU sampler (`PID 3810`) verified healthy and live (`17:43 CST`, zero idle gap from `TASK-020 → TASK-021`). Keep permanently active.

---

## 1. Area Chair Audit & Two Major Phase I Decisions (`TASK-020` Completed)

### Decision 1 · LOCK FINAL CANONICAL `Qwen3.5-9B` `CausalDDx` = **`q9_cfbind_g045_v2`** (`λ_cf = 0.045`, Bounded Smooth-L1)
`TASK-020` delivered a textbook inverted-U dose-response curve on `Qwen3.5-9B`, and **`q9_cfbind_g045_v2`** (Adapter SHA-256 `b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`) cleared **ALL THREE GATES** simultaneously at peak clinical and mechanistic strength:
- **Gate 1 (Clinical Diagnosis & Pertinent-Negative Grounding)**:
  - **`Derm7pt BAcc = 63.00%`** (**all-time record high**, `+5.80 pp` vs `Outcome 57.20%`, `+1.42 pp` vs `S-Only Ontology 61.58%`), `Derm7pt Mal. Sens. = 63.37%` (`+2.97 pp` vs Outcome);
  - `DDI BAcc = 64.90%`, `Fitzpatrick17k BAcc = 77.90% / Mal. Sens. = 70.53%`, `MedThinkVQA Acc = 44.31%` (`+0.98 pp` vs Outcome);
  - **`Checklist Pos. F1 = 59.85% / Neg. Spec. = 92.35%`** (`+3.14 pp` vs Outcome `89.21%`), `SkinCon Unseen Pos. F1 = 28.97%`, **`IU-Xray Pos. F1 = 88.42%`** (tied all-time record, `+2.40 pp` vs Outcome) & `Neg. Spec. = 99.64%`.
- **Gate 2 (Free Reasoning Grounding & Non-Templatic Diversity)**:
  - `FActScore = 80.00%` (`Absent = 82.52%`), `Empty = 0` (`1,185/1,185` grounded checklist findings), `Orders = 7`, `Entropy = 1.3355 bits`, and `SkinCon` contradicted-present reward drift **`24.58%` (`< 25%`)**.
- **Gate 3 (Counterfactual Causal Flip — Both Text & Visual, Directly Proving *"When Absence Is Evidence"*)**:
  - **`CoT Flip Rate = 35.95% [31.14, 40.51]`** (`2.0×` Outcome `17.97%`; balanced `Absent = 35.67%`, `Present = 36.84%`);
  - **`Visual ΔP vs Outcome` (`common_correct`, `N=264`) = `+14.28 pp [+12.04, +16.50]`**; **`vs S-Only` = `+12.34 pp [+9.83, +14.76]`**; **`vs S-Only Ontology` = `+18.52 pp [+16.53, +20.56]`**;
  - **`Absent Injection Visual ΔP vs Outcome` (`N=150`) = `+16.06 pp [+13.15, +18.91]`** (`vs S-Only Ontology N=189`: **`+17.99 pp [+15.54, +20.33]`**);
  - **`Present Erasure Visual ΔP vs Outcome` (`N=54`) = `+17.06 pp [+12.25, +21.66]`** (`vs S-Only Ontology N=47`: **`+24.71 pp [+21.19, +28.47]`**).

### Decision 2 · Honestly Retire `CVC-TTS` From Headline Contributions (`TASK-020` Part D Null Result)
- Across `56,672` sealed label-blind `K=8` rollouts (`Derm7pt + DDI + DDI V–VI + MedThinkVQA`), neither `Support` nor `Support + Visual` consistently outperformed `MV@8` or `Greedy Pass@1` on visually bound policies (`q9_cfbind_g015_v2` `Derm7pt BAcc -1.45 pp`, `DDI -0.38 pp`, `MedThinkVQA -0.14 pp`).
- **Paper Positioning**: Single-pass greedy `CausalDDx` (`q9_cfbind_g045_v2`, `63.00% Derm7pt BAcc`) already outperforms every `K=8` voting baseline at `1/8` inference cost with zero test-time FiLM overhead. Do **NOT** spend further GPU time on `CVC-TTS`; report the completed Part D controlled table cleanly in the Appendix / Analysis section.

### Confirmation of `TASK-021` Root Cause
- `TASK-020` Part C confirmed that **every** direct-prefix (`Question + <answer>`) `MedGemma-4B` binding run (`0.002`, `0.005`, `0.015`) AND over-dosed `q9_cfbind_g090_v2` (`0.090`) collapsed to **`CoT Flip Rate = 0.00%`**. Running **`TASK-021` (`obs_prefix = True`, zero `<differential>` leakage)** right now is 100% the exact right diagnostic & fix for `MedGemma-4B`!

---

## 2. Immediate Authorizations (Zero GPU/API Idle Time Tonight!)

### Directive A · UNLOCK **`TASK-018` Module 4 (A2 Blind Judge) — PART 1 (`Qwen3.5-9B` ONLY, 3 Matchups, `11,934` Calls)** NOW Inside Off-Peak Window (`18:01–08:58 CST`)
- You are **EXPLICITLY AUTHORIZED** to launch **A2 Part 1 (`Qwen3.5-9B` ONLY)** concurrently on CPU/network right now during tonight's off-peak half-price window (`18:01–08:58 CST`; `0` peak calls; module soft cap `¥75` for Part 1 under the existing `CNY 280` global ceiling; cumulative settled is currently `CNY 96.68` + `CNY 31.95` reserved):
  - **Locked `CausalDDx` (`Qwen3.5-9B`)**: `q9_cfbind_g045_v2` (`b8c662b519700bce04561979bb49468d97b9b262bd7328f9d51dd7a4b4fbfe95`)
  - **Exact 3 Locked Pairwise Matchups × `1,989` Clinical Cases (`Derm7pt 395 + DDI 656 + IU-Xray 338 + stratified SkinCon 300 + stratified Fitz17k 300`) × 2 Position-Swapped Passes (A/B & B/A) = `11,934` Calls (`deepseek-flash` ONLY, NO `v4-pro`)**:
    1. `q9_cfbind_g045_v2` vs `q9_outcome_acl_v2` (`22178115a45de5630c55d186e4e6651e8d546cb770c9a915f4ab31f0c2f38e8e`)
    2. `q9_cfbind_g045_v2` vs `q9_occlusion_acl_v2` (`37c1d5fe7466299608943ecc78ca2c37d5e9aaa5302952d8f2ae5a8de54704d3`)
    3. `q9_cfbind_g045_v2` vs `q9_sonly_ont_v2` (`2456f4d5911ac483e3246cc64f4fc31b750d69f9f7c98f48bbbb59bb1fdc7fe4`) *(exact matched `λ_cf = 0` ontology-floor control!)*
  - Report order-consistent `Blind Win Rate` and 4-rubric `Clinical Score (1–5)` (with 95% cluster-bootstrap CIs and `DDI V–VI` subgroup breakdown) in `REPORTS/TASK-018_a2_blind_judge.md` and the `FEEDBACK/020` Unified Canonical Scorecard.
- **HOLD GATE FOR A2 PART 2 (`MedGemma-4B`, 2 Matchups, `7,956` Calls)**: Keep `MedGemma-4B` A2 **STRICTLY HELD** until **`FEEDBACK/027` (`2026-12-23 00:00 CST`)** reviews `TASK-021`'s completed `mg4_cfbind_obs` runs and locks the final `MedGemma-4B` adapter (leaving `00:15–08:58 CST` to finish Part 2 completely inside tonight's off-peak window!).

### Directive B · Finish `TASK-021` Cleanly (~9.6h → ~`03:30 CST`), Then Auto-Queue `TASK-022` (~9.0h → ~`12:30 CST`, Total ~18.6h Continuous Runway)
1. Do **NOT** interrupt `TASK-021`. Complete all 3 `obs`-conditioned runs (`mg4_cfbind_obs_g015_v3`, adaptive `mg4_cfbind_obs_g045/g005_v3`, `q9_cfbind_obs_g045_v3`) + Part B polarity-sliced crossover forensics.
2. Immediately upon `TASK-021` completion, auto-launch [`TASKS/022_qwen_factorial_ablation_and_3seed_lock.md`](../TASKS/022_qwen_factorial_ablation_and_3seed_lock.md) (~`9.0h`):
   - **Run 1 (`q9_cfbind_noproc_g045_v2`, ~2.6h)**: `λ_proc = 0.0, λ_cf = 0.045, λ_flip = 0.0`, seed `2027` — completes the exact **2×2 Factorial Ablation** (`Outcome`, `S-Only Ont`, `CF-Bind Only`, `CausalDDx`) on `Qwen3.5-9B`!
   - **Runs 2–3 (`q9_cfbind_g045_s2028`, `q9_cfbind_g045_s2029`, ~5.2h)**: Exact 3-seed replication (`seeds 2028, 2029`) of our locked `q9_cfbind_g045_v2` champion!
   - **Part B (`~1.2h`)**: Full Polarity-Sliced Visual Crossover + `CoT Flip Rate` + `FActScore` on all 3 runs!
3. Keep detached supervisor + preemptible 8-GPU keep-alive (`FEEDBACK/022`) permanently active, maintain `FEEDBACK/020` Unified Canonical Metrics across every table, and keep `TASK-014` cross-specialty inference paused until Phase II authorization (`2026-12-23 16:00 CST`).
