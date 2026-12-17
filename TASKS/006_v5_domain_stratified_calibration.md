# TASK-006 · Domain-Stratified Polarity Calibration (`v5`) & Final ACL 2027 Lock

- **Status**: `PENDING` (start immediately after `mg4_cvc_acl_v4` + `CVC-TTS v4` complete; **HOLD** `v4` seeds `2028/2029` until `TASK-006` Stage B decides `v5` vs `v4`)
- **Priority**: `P0`
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Supersedes**: Only the ordering of paired seeds `2028/2029` in `TASK-005`. Does NOT modify locked Stage 1 (`q9_film_acl_v2`, `mg4_film_acl_v2`), locked SFT (`q9_sft_acl_v1`, `mg4_sft_acl_v1`), locked Outcome baselines, or any archived `v3`/`v4` rows.
- **Related Feedback**: `FEEDBACK/005_domain_stratified_calibration_v5.md`

---

## Motivation
`REPORTS/TASK-005_drift.md` revealed **Simpson's Paradox** in `v4`'s single pooled calibration:
- Global pooled `Mean true +` vs `Mean true -` balanced (`+0.437 vs +0.426`), **but** within `Derm7pt diagnosis` (`+0.146 vs +0.400`, **3.12× higher process advantage for `absent`**), `Derm7pt checklist` (`+0.113 vs +0.294`, **2.34×**), `SkinCon` (`+0.830` true+, **`59.4%` Qwen / `47.0%` MedGemma rewarded `+` errors**), and `IU-Xray` (`-0.002 vs +0.697`), individual domains remained severely miscalibrated.
- Fixing calibration per verifier domain $d \in \{\text{Derm7pt}, \text{SkinCon}, \text{IU-Xray}\}$ (with `global` fallback for `Derm1M` and unseen OOD test domains) removes this domain distortion using **only existing training-fold receipts** (zero dev/test leakage).

---

## Stage A · Training-Only Domain-Stratified Calibration Gate (CPU, ~2 min)
1. Using strictly the archived **training-only** `v3` receipts (`56,351`-prompt training split, identical hash verification as `scripts/calibrate_v4.py`), fit $(\Delta_{d,+}, \tau_{d,+}, \Delta_{d,-}, \tau_{d,-})$ independently for:
   - `Derm7pt` (combining `diagnosis` + `checklist` training claims),
   - `SkinCon` (`skin` training claims),
   - `IU-Xray` (`xray` training claims),
   - `global` (pooled fallback, identical role for `Derm1M` `risk`/`choice`/`disease` and unseen OOD domains `MedThinkVQA`/`DDI`/`Fitzpatrick17k`).
2. **Parameter Grid**:
   - $\Delta \in [0.0, 6.0]$ at `1/32` intervals (**strictly $\Delta \ge 0$** so only positive verifier consensus margins $m > \Delta \ge 0$ earn positive credit),
   - $\tau \in [0.125, 6.0]$ at `0.125` intervals,
   - Same deduplication rule (`PENALTY = -0.5` on any canonicalized repeat within a trajectory; repeats cannot serve as `r_flip` key).
3. **Hard Per-Domain Gates (strictly on training receipts, checking `first`, `all`, and `paid` views)**:
   - **`Derm7pt`** and **`SkinCon`**: `|true_mean(+) - true_mean(-)| <= 0.05` (target `+0.40`), `true_mean > 0.20`, `false_mean < -0.15`, `error_rate < 0.25` for both `present` and `absent`.
   - **`IU-Xray`**: `|true_mean(+) - true_mean(-)| <= 0.05`, `true_mean > 0.20`, `false_mean < -0.15`, and `error_rate < 0.25` whenever feasible (or `<= 0.30` strictly if `false_n < 100` makes `< 0.25` infeasible).
   - **Diagnostics to log in `REPORTS/TASK-006_v5_calibration.md`**:
     - Per-stratum (`diagnosis`, `checklist`, `skin`, `xray`, `risk`, `choice`, `disease`) rescored `Mean true +/-`, `Process true +/-`, `false_mean`, and `error_rate` on both `v3` and `v4` training receipts under the frozen `v5` fit.
     - Confirm `Derm7pt diagnosis` and `Derm7pt checklist` BOTH eliminate the 2–3× absent process skew and `SkinCon` rewarded `+` errors drop below `25%`.
   - Save pinned JSONs under `outputs/v5/calibration/{q9,mg4}.json` with full SHA-256 verification inside `causalddx/rl/balanced.py` & `cvc.py` (preserving backward compatibility with `v4` fits).

---

## Stage B · `q9_cvc_acl_v5` Controlled Verification (~1.8h, ONLY if Stage A passes)
1. Train `q9_cvc_acl_v5` (`seed=2027`, 600 steps, exact same locked `q9_sft_acl_v1`, `q9_film_acl_v2`, `stratified_v2.json` schedule, `step_beta=0.25`, `process_damping=0.25`, `lambda_flip=0.25`, `kappa=3`, `fn_cost=0.5`, `-0.5` duplicate penalty).
2. Run full clinical evaluation (`39,151` questions, `0%` unparsed check, DDI skin-tone breakdown), matched paired bootstrap vs `Outcome`, `v3`, and `v4`, positive vs. absence-only `Joint` audit, and per-stratum on-policy drift audit.
3. Log results in `REPORTS/TASK-006_q9_decision.md`.

---

## Stage C · Final ACL 2027 Lock & Full Matrix Decision Gate
- **Branch 1 — Promote `v5` (if `q9_cvc_acl_v5` cleanly improves over `q9_cvc_acl_v4` on `Derm7pt Checklist Pos F1` + `True+` / `Joint with true+` coverage while maintaining or improving headline clinical endpoints `Derm7pt BAcc`, `Mel. Sens.`, `DDI`, `Fitz17k`, `MedThinkVQA`)**:
  1. Train + evaluate **`mg4_cvc_acl_v5`** (`seed=2027`, 600 steps, ~1.8h).
  2. Train + evaluate the **2 `v5` Qwen ablations**: `q9_cvc_no_gate_flip_acl_v5` and `q9_cvc_no_risk_acl_v5` (~3.6h total).
  3. Run dev-calibrated **`CVC-TTS v5`** on `q9_cvc_acl_v5` and `mg4_cvc_acl_v5` (`N=1,2,4,8,16` on `Derm7pt` & `MedThinkVQA`, Fig. 2, ~1h).
  4. Run **paired 3-seed stability replication** on `Qwen3.5-9B` (`seeds 2028, 2029`: `q9_outcome` + `q9_cvc_acl_v5`, ~7h) + final 3-seed reconciliation & ACL camera-ready figures/tables.
- **Branch 2 — Lock `v4` (if Stage A fails OR `q9_cvc_acl_v5` does NOT meaningfully improve over `q9_cvc_acl_v4`)**:
  1. Immediately stop calibration tuning and lock **`v4`** as final.
  2. Execute the remaining `TASK-005` paired 3-seed stability runs (`seeds 2028, 2029` on `v4`, ~7h) + final reconciliation & ACL figures/tables.

---

## Hard Constraints
- Zero dev/test label leakage in calibration or TTS selection; all existing 603+ CSV rows remain byte-identical (append `-v5` rows only).
- Maintain genuine continuous 8-GPU research workload saturation (zero synthetic idle-burn scripts) and 70-hour clean checkpoint guards.
