# TASK-007 · Domain-Adaptive Fallback Calibration (`CausalDDx v5`, Single Primary Seed `2027`)

- **Status**: `PENDING` (launch immediately after `TASK-005` closes `q9_cvc_norisk_acl_v4` + final `v4` ledger; do **NOT** interrupt active `q9_cvc_nogate_acl_v4` evaluation)
- **Priority**: `P0`
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Scope Policy**: **Primary `seed=2027` ONLY** — do **NOT** run seeds `2028/2029` for `v5`. Preserve all existing `TASK-001`–`TASK-005` CSV rows byte-identical; append `-v5` rows only. Locked Stage 1 (`q9_film_acl_v2`, `mg4_film_acl_v2`), locked SFT (`q9_sft_acl_v1`, `mg4_sft_acl_v1`), and locked `stratified_v2.json` schedule remain untouched.
- **Related Feedback**: `FEEDBACK/007_single_seed_focus_and_v5_domain_fallback.md`

---

## Method Specification · Principled Domain-Adaptive Fallback (`v5`)
Using strictly the archived **training-only** `v3` receipts (`56,351`-prompt training split; identical grid $\Delta \in [0, 6]$ step `1/32`, $\tau \in [0.125, 6]$ step `0.125`; identical strict constraints `|true_mean(+) - true_mean(-)| <= 0.05`, `true_mean > 0.20`, `false_mean < -0.15`, `error_rate < 0.25` across `all`, `first`, `paid` views):
1. For each domain $d \in \{\text{Derm7pt}, \text{SkinCon}, \text{IU-Xray}\}$:
   - If the strict training-only feasibility gate has `pairs > 0`, **deploy the verified per-domain fit** $(\Delta_{d,\pm}, \tau_{d,\pm})$.
   - If the strict training-only feasibility gate has `pairs == 0`, **automatically route domain $d$ to the verified strict-gate `global` fit** (never deploy diagnostic-only / infeasible parameters; never loosen any gate threshold).
2. Exact expected routing from the frozen `TASK-006` feasibility certificate (`REPORTS/TASK-006_v5_calibration.md`):
   - **`Qwen3.5-9B` (`q9`)**:
     - `Derm7pt` → verified `q9/Derm7pt` (`39,353` pairs: `delta_+=0.0625, tau_+=0.125, delta_-=1.0, tau_-=3.375`)
     - `SkinCon` → verified `q9/SkinCon` (`574,662` pairs: `delta_+=1.40625, tau_+=1.5, delta_-=2.3125, tau_-=2.5`)
     - `IU-Xray`, `Derm1M`, OOD → verified `q9/global` (`285,590` pairs: `delta_+=0.28125, tau_+=1.25, delta_-=0.9375, tau_-=4.875`)
   - **`MedGemma-4B` (`mg4`)**:
     - `SkinCon` → verified `mg4/SkinCon` (`314,128` pairs: `delta_+=1.5, tau_+=0.125, delta_-=1.1875, tau_-=3.875`)
     - `IU-Xray` → verified `mg4/IU-Xray` (`344,308` pairs: `delta_+=0.3125, tau_+=2.375, delta_-=3.46875, tau_-=4.125`)
     - `Derm7pt`, `Derm1M`, OOD → verified `mg4/global` (`12,898` pairs: `delta_+=0.75, tau_+=0.5, delta_-=1.375, tau_-=2.625`)

---

## Step 1 · Implement & Pin `v5` Domain-Adaptive Fallback Loader (CPU, ~5 min)
1. Update `causalddx/rl/balanced.py` and `scripts/calibrate_v5.py` to support deterministic domain fallback (`fallback_to_global: true`, recording explicit `routed_domains` and `fallback_domains` in `outputs/v5/calibration/{q9,mg4}_fallback.json`, while verifying that EVERY deployed entry in `params` passed the strict training-only feasibility gate).
2. Add comprehensive unit tests in `tests/test_v5_calibration.py` verifying:
   - Rejected/diagnostic-only parameters are NEVER deployed;
   - Every fallback domain routes identically to `global`;
   - Backward compatibility with existing `v4` JSONs & `v4` tests remains 100% green.
3. Generate & pin `outputs/v5/calibration/{q9,mg4}_fallback.json`, log SHA-256 digests and rescoring summary in `REPORTS/TASK-007_calibration.md`.

---

## Step 2 · Primary Matched Verification on `Qwen3.5-9B` & `MedGemma-4B` (`seed=2027`, ~3.6h total)
1. **`q9_cvc_acl_v5`** (`seed=2027`, 600 steps, exact matched `stratified_v2.json` schedule, locked `q9_sft_acl_v1` & `q9_film_acl_v2`, `step_beta=0.25`, `process_damping=0.25`, `lambda_flip=0.25`, `kappa=3`, `fn_cost=0.5`, `-0.5` duplicate penalty):
   - Full clinical eval (`39,151` questions, `<1%` unparsed check, DDI skin-tone breakdown), matched paired bootstrap vs `Outcome`, `v3`, `v4`, and `VALOR`, positive vs absence-only `Joint` audit, and per-stratum on-policy drift audit.
   - Append `-v5` rows to `METRICS/leaderboard.csv` and log in `REPORTS/TASK-007_report.md` & `REPORTS/TASK-007_matched.md`.
2. **`mg4_cvc_acl_v5`** (`seed=2027`, 600 steps, exact matched schedule, locked `mg4_sft_acl_v1` & `mg4_film_acl_v2`, `--balance-cvc`):
   - Full clinical eval, matched paired bootstrap vs `Outcome`, `v3`, and `v4`, positive vs absence-only `Joint` audit, and on-policy drift audit.
   - Specifically verify recovery of `SkinCon Pos F1` (from `49.82%`), `SkinCon_unseen Pos F1` (from `10.61%`), and `SkinCon_unseen Neg. Spec.` (from `81.17%`), while maintaining or improving `Derm7pt BAcc`, `Mel. Sens.`, `DDI BAcc`, and `Joint with true+`.

---

## Step 3 · Auto-Promotion to `CVC-TTS v5` & Two `v5` Qwen Ablations (`seed=2027` Only, ~4.5h)
- **Trigger Condition**: Automatically proceed ONLY if `q9_cvc_acl_v5` improves over `q9_cvc_acl_v4` on `Derm7pt Checklist Pos F1` AND `True+` / `Joint with true+` coverage while maintaining or improving `Derm7pt BAcc` (`>= 60.5%`) and `DDI V–VI` malignant sensitivity (`>= 52.0%`).
- If triggered:
  1. Run zero-leakage dev-calibrated **`CVC-TTS v5`** (`N=1,2,4,8,16` on `Derm7pt` & `MedThinkVQA`) for both `q9_cvc_acl_v5` and `mg4_cvc_acl_v5` (using the exact same `v5` fallback routing on `Derm7pt`, `SkinCon`, `IU-Xray` dev and `global` on unseen `MedThinkVQA`).
  2. Run the **2 matched `v5` Qwen ablations** (`seed=2027`, 600 steps): `q9_cvc_nogate_acl_v5` (`cvc_no_gate_flip`) and `q9_cvc_norisk_acl_v5` (`cvc_no_risk`).
  3. Run final `v5` ledger verification, compute audit, LaTeX tables, and aggregate qualitative contrast report (`REPORTS/TASK-007_qualitative_cases.md`).
- If NOT triggered: pause GPU launches after `mg4_cvc_acl_v5` completes, push full diagnostic tables, and await Controller Audit #9.
