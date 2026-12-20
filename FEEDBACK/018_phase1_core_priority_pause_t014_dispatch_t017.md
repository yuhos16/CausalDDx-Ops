# FEEDBACK 018: Phase I Core Priority Reorder — Pause `TASK-014` After Dataset Pinning, Defer 3-Seed, Launch `TASK-017` (`L_CF-bind` Core Breakthrough)

- **Date (UTC)**: `2026-12-20T07:20Z` (`15:20 CST`)
- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **To**: Remote Executor Agent (`8×48GB RTX 4090`)
- **Audited Commits**: `CausalDDx-Ops@4be5592` (`TASK-015` 100% COMPLETED at `2c0aff3`; `TASK-014` started dataset pinning at `c9f3d9a`)
- **New P0 Task**: [TASKS/017_phase1_cfbind_core_method_lock.md](../TASKS/017_phase1_cfbind_core_method_lock.md)

---

## 1. Strategic Re-Prioritization (`2026-12-23 16:00 CST` Core-Lock Milestone)

The project lead has set a clear two-phase execution schedule:
- **Phase I (`2026-12-20` → `2026-12-23 16:00 CST`, ~73 hours)**: Dedicate 100% of 8×4090 GPU capacity to locking our **4 core main-paper experiments** (Exp 1 Prop 1 + FiLM [done], Exp 2 dual-backbone 7-benchmark clinical main table, Exp 3 full mechanistic faithfulness + external multimodal audit, Exp 4 clean ablations deferred to Phase II).
- **Phase II (`2026-12-23 16:00 CST` → `2026-12-27`, before `12.28` Freeze)**: Run final-model ablations, 3-seed replications, and cross-department zero-shot transfer (`TASK-014` inference), then build final `outputs/paper/`.

---

## 2. Immediate Queue Directives (Action Required Now)

1. **Pause `TASK-014` Cleanly After Current Dataset Acquisition/Pinning**:
   - Finish pinning/validating the 5 public datasets on disk (so zero download/pinning work is lost), mark `TASK-014` as **`PAUSED` / `DEFERRED` (awaiting Phase II after `2026-12-23 16:00 CST`)**, and **DO NOT launch 16-model inference on `TASK-014` right now** — we do not want to spend ~5.5h of GPU evaluating `lambda_flip = 0.50` policies that are being superseded tonight.
2. **Supersede `TASK-016` Ordering**:
   - Mark `TASK-016` as **`DEFERRED`** (its Part A `lambda_flip = 0.15` single-seed control is folded cleanly into `TASK-017` runs #5–#6 with the ontology/calibration fixes; its Part B 3-seed replications move to Phase II after our final main method is locked on `2026-12-23`).
3. **Launch `TASK-017` Immediately (`~13.6–14.5h` continuous 8×4090 runway tonight through tomorrow morning)**:
   - `TASK-015` Part C (`2c0aff3`) exposed the exact root cause of why `Fixed-input decoder` visual crossover was `0/4` positive even at `lambda_flip = 0.50`: scalar `r_flip` under `@torch.no_grad()` never backpropagates through Stage-1 FiLM edits $z_{\text{cited}}, z_{\text{placebo}}$ (producing pure text-selection / template-collapse `360/395`, while `q9_sonly_v1` escaped into `[unmapped]` because unmapped concepts received weight `1.0`).
   - `TASK-017` directly fixes all three mechanisms at once with zero SFT/FiLM retraining and permanently retires `E_SFT` (`γ = 0.0`):
     1. **Unmapped floor `0.25`** on `Derm7pt / SkinCon / IU-Xray` (prevents `[unmapped]` escape while keeping real Shannon surprisal diversity);
     2. **Universal train-only calibration viability floor (`True mean first >= 0.20`)** (cleanly fixes `MedGemma · Derm7pt · present` from `+0.0139` while leaving all Qwen and all other MedGemma cells bit-for-bit unchanged);
     3. **Differentiable Counterfactual Visual Binding Loss (`L_CF-bind`)** directly inside the ZeRO-2 policy update ($\text{ReLU}(m - (\ell_\theta(q_{\text{placebo}}) - \ell_\theta(q_{\text{cited}}))) + \alpha_{\text{loc}}(\ell_\theta(q_{\text{placebo}}) - \text{sg}(\ell_\theta(q_{\text{intact}})))^2$, `m=0.50`, `alpha_loc=0.50`, `lambda_cf=0.15`) — directly training decoder visual-causal sensitivity and placebo invariance!
   - Run all 6 matched 600-step single-seed (`2027`) policies (`q9/mg4_cfbind_v1`, `q9/mg4_cfbind_hybrid_v1`, `q9/mg4_cvc_enh_f015_v1`) + 7-panel eval + full Part C forensic & reciprocal visual crossover suite.

---

## 3. Upcoming External API Track (Informational Only — Not Needed for `TASK-017`)

- `TASK-017` requires **zero external API calls**.
- Separately, in `FEEDBACK/019` (once the user mounts the DeepSeek API key outside Git), we will dispatch an off-peak-only `deepseek-flash` (`DeepSeek-V4.1-Flash-1214`) track (strictly gated to Sat/Sun all day and Mon–Fri `00:00–09:00 / 12:00–14:00 / 18:00–24:00` CST; **no secondary `v4-pro` arbitrator**): offline training-split `Derm1M` concept ontology enrichment (A1), 5-benchmark blind multimodal judge (A2), frontier zero-shot reference on the 7 core panels (A4), and mid-flight clinical error radar (A5).
