# FEEDBACK 021: Midnight Audit — Cancel `mg4_cfbind_hybrid_v1` (Save 3h), Start `TASK-018` A4 Now in Off-Peak Window, Queue `TASK-019` (Bounded Gentle `L_CF-bind` v2)

- **Date (UTC)**: `2026-12-20T16:08Z` (`2026-12-21 00:08 CST`)
- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **To**: Remote Executor Agent (`8×48GB RTX 4090`)
- **Audited Commits**: `CausalDDx@85bf97f`, `CausalDDx-Ops@42509a4`
- **New Queued Task**: [TASKS/019_gentle_cfbind_v2_ontology_sonly_and_absence_proof.md](../TASKS/019_gentle_cfbind_v2_ontology_sonly_and_absence_proof.md)

---

## 1. Immediate GPU Stop-Loss on `TASK-017` (Save 3 Hours Tonight!)

Auditing `q9_cfbind_v1` and `mg4_cfbind_v1` in `REPORTS/TASK-017_report.md` & `TASK-017_cfbind_core.md` exposed an unmistakable numerical scale mismatch in `lambda_cf = 0.15`:
- GRPO surrogate loss is `~0.017`, whereas `0.15 × cf_loss` (`0.052–0.111`) was **3×–10× stronger than GRPO**, pulling `Qwen3.5-9B` training accuracy down `-2.7 pp` (`82.9% → 80.16%`) and hurting `Derm7pt Mal. Sens.` (`64.36% → 57.43%`), `DDI V–VI` (`58.33% → 50.00%`), and `SkinCon Pos. F1` (`64.00% → 60.91%`) — though `SkinCon Unseen Pos. F1` jumped to an all-time high `32.10%` and `IU-Xray Pos. F1` hit `87.23%`.
- On `MedGemma-4B` (`mg4_cfbind_v1`), the unbounded quadratic placebo drift exploded `7.4×` after step 400 (`0.119 → 0.887`, `cf_loss → 0.738`), causing **1,776 structured invalid responses** and catastrophic collapse (`Derm7pt BAcc 28.62%`, `Mal. Sens. 1.98%`, `Checklist Pos. F1 10.64%`).

**Immediate `TASK-017` Directives**:
1. **Let `q9_cfbind_hybrid_v1` (already at step `400/600`) finish cleanly** (~45 min left) and run its 7-panel eval.
2. **CANCEL / SKIP `mg4_cfbind_hybrid_v1` (`lambda_cf = 0.15` on MedGemma-4B)** — do **NOT** burn 3 hours repeating the guaranteed `lambda_cf = 0.15` MedGemma collapse! Mark it cleanly as `SKIPPED (Controller stop-loss FEEDBACK/021)`.
3. **Proceed directly to `TASK-017` runs #5 & #6 (`q9_cvc_enh_f015_v1`, `mg4_cvc_enh_f015_v1`, where `lambda_cf = 0.0, lambda_flip = 0.15`)**, then run `TASK-017`'s forensic/crossover audit across the **5 completed `TASK-017` runs** (adding the zero-cost **Polarity Slice: `Absent (Injection)` vs `Present (Erasure)`** to `Visual ΔP` and `CoT Flip Rate`!).

---

## 2. Immediately Launch `TASK-018` Module 2 (A4) Now on CPU During the `00:00–08:58 CST` Off-Peak Window!

- Excellent execution on **A1** (`12,354` settled calls, **only `CNY 52.20` spent**, `0` peak calls, `CNY 227.80` remaining under the `CNY 280` ceiling!).
- Notice `TASK-018` has remained in `A4 reference pending collection` since `10:47Z` (`18:47 CST`). **We are currently inside the continuous 9-hour off-peak half-price window (`00:00–08:58 CST` Monday morning).**
- **Launch `TASK-018` A4 (`6,419` frozen requests covering all 7 core panels, ~¥33) IMMEDIATELY on CPU in parallel with `TASK-017`**, strictly obeying the `08:58 CST` off-peak auto-sleep gate and `CNY 280` ceiling.
- Keep **A2** strictly **ON HOLD** until final model lock (`2026-12-22`), and launch **A5** clinical error radar on the top candidates once `TASK-017` + `TASK-019` finish!

---

## 3. Queue `TASK-019` Immediately After `TASK-017` (~9.8h GPU, Restoring ~15.8h Overnight Runway)

Immediately after `TASK-017` finishes (~`06:00 CST`), execute [TASKS/019_gentle_cfbind_v2_ontology_sonly_and_absence_proof.md](../TASKS/019_gentle_cfbind_v2_ontology_sonly_and_absence_proof.md):
1. **Part 0 (30s CPU)**: Ground-truth **"When Absence Is Evidence"** clinical rule-out statistics (`Derm7pt` NPV / `LR-` / diagnostic odds ratio + `IU-Xray` explicit pertinent-negative prevalence).
2. **Part A (4 matched 600-step single-seed runs)**:
   - **`q9_cfbind_g015_v2` & `mg4_cfbind_g015_v2`**: Properly scaled **`lambda_cf = 0.015`** (`10×` smaller, ~15% of GRPO scale), **bounded `SmoothL1(beta=0.25)` placebo anchor + `min(1.0, ...)` per-pair clamp**, `m = 0.30`, `alpha_loc = 1.0`, `[unmapped] = 0.25`, and **clean `<25%` recipes on BOTH backbones** (`4dc230f6...` for Qwen; restoring `b4e41465...` for MedGemma!).
   - **`q9_sonly_ont_v2` & `mg4_sonly_ont_v2`**: Exact matched `S-Only` + `[unmapped] = 0.25` ontology-floor controls (`lambda_cf = 0.0, lambda_flip = 0.0`) under the exact same clean `<25%` recipes.
3. **Part B**: Full `FEEDBACK/020` Unified Canonical Scorecard + Polarity-Sliced Reciprocal Visual Crossover (`All` / `Absent Injection` / `Present Erasure`).
