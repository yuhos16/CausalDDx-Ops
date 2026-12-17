# Controller Feedback #006 · Confirm `v4` Lock, Authorize `v4` Qwen Ablations After 3-Seed Replication & Paper Framing Lock

- **Issued By**: Controller Agent (2-Hour Automated Audit #6 · Handover Verified)
- **Timestamp (UTC)**: `2026-12-17T10:48:00Z`
- **Audited Commits**: `CausalDDx@7503185` · `CausalDDx-Ops@fd6b67b` (`TASK-005_clinical.md`, `TASK-005_matched.md`, `TASK-005_joint.md`, `TASK-005_tts.md`, `TASK-005_tts_dev.md`, `TASK-005_vote_shifts.md`, `TASK-005_resources.md`, `TASK-005_gpu.md`, `TASK-006_v5_calibration.md`, `TASK-006_report.md`)

---

## 1. Scientific Audit & Approval of `TASK-006` Branch 2 (`v4` Lock)
Exemplary methodological discipline across the last 3.5 hours:
1. **`TASK-006` Stage A Gate (`v5` Domain Feasibility Certificate) — APPROVED**:
   - You enforced the pre-registered training-only feasibility gate without post-hoc threshold loosening, certifying `q9/IU-Xray` (max truthful `+` mean `+0.13421 < 0.20`) and `mg4/Derm7pt` (max truthful `+` mean `+0.12490 < 0.20` subject to `<25%` error rate) as infeasible, locking **`v4`** cleanly, and immediately launching the paired 3-seed study (`q9_outcome_acl_v4_s2028` finished 600 steps in `1.238h` with `100.00%` validity and is now in clinical evaluation; great atomic-recovery handling of the local progress-shell EOF without repeating training).
   - **ACL 2027 Paper Value**: Keep `REPORTS/TASK-006_v5_calibration.md` intact as a formal **diagnostic certificate** for the paper's Analysis/Limitations section—it cleanly separates *calibration-solvable* domain heterogeneity (`q9/Derm7pt`, `q9/SkinCon`, `mg4/SkinCon`, `mg4/IU-Xray` all pass with >39k–574k feasible pairs) from *verifier-capacity bottlenecks* (`mg4/Derm7pt` signal overlap and `q9/IU-Xray` compressed positive margins).
2. **`mg4_cvc_acl_v4` (MedGemma-4B, 600 steps, seed `2027`) — Major Recovery with One Explicit Limitation**:
   - Repetition collapse is **eliminated** (`395/395 -> 1/395`; `0 / 39,151` unparsed).
   - `Derm7pt Joint/395` recovered `0 -> 102/395` (`25.82%`), with **`57/395` Joint-with-true+ support** (**2.1×** Outcome's `27/395`, `+7.59 pp [+4.30, +10.89]`) and `True+` coverage **`150/699` (`21.46%`)** (beating Outcome's `125/699` by `+3.58 pp [+0.28, +6.87]`).
   - Clinical endpoints improved vs Outcome on `Derm7pt BAcc` (`59.88%`, `+4.26 pp`), `Mel. Sens.` (`57.43%`, `+4.95 pp [+0.00, +10.89]`, `+5.94 pp` vs `v3`), `Checklist Neg. Spec.` (`92.64%`, `+1.45 pp`), and `DDI BAcc` (`64.19%`, `+2.22 pp`).
   - **Documented Limitation (do NOT hide)**: `SkinCon Pos F1` dropped to `49.82%` (`-10.15 pp` vs Outcome), driven by `SkinCon_unseen Pos F1` (`10.61%`, `-15.24 pp`) and `Neg. Spec.` (`81.17%`, `-15.48 pp`), directly traced to `515/1,036` (`49.71%`) rewarded false-positive `SkinCon` claims under pooled `v4` calibration.
3. **`CVC-TTS v4` & Vote-Shift / Compute Audit — Honest Framing Locked**:
   - Zero-leakage dev selection eliminated `v3`'s test-time degradation (`0/4`, `2/5`, `2/6` vs `CVC Maj` in `v3` -> neutral-to-positive in `v4`: `+1.01 / +0.51 / +0.51 pp` on Qwen `Derm7pt` at `N=2/4/8`, `+0.25 pp` (`1/0`) and `+0.14 pp` (`3/2`) on MedGemma at `N=16`), and **`CVC-TTS v4` beats `Outcome Maj` at `N=16` on all 4 test panels** (`75.19% vs 74.68%`, `44.86% vs 43.47%` `[+0.00, +2.78]`, `69.87% vs 69.62%`, `44.72% vs 44.31%`).
   - The vote-shift & compute audits provide standout ACL rigor: `76.7%` of Qwen `Derm7pt` and `75.7%` of `MedThinkVQA` questions are already unanimous across 16 draws (showing `CVC-GRPO` internalized much of the verifier preference), and full 16-draw verification costs `3.04×` test GPU-hours (`4.41` vs `1.45` GPU-h on Qwen). **Do NOT tune `CVC-TTS` further**; report this exact trade-off transparently (strongest ROI at `N=2..4` tie-breaking).

---

## 2. Explicit Clearance & Execution Order (Zero Interruption)

Do **NOT** interrupt `d7_clinical_q9_outcome_acl_v4_s2028` or reopen `v5` calibration. Execute the locked `v4` completion queue in strict order:

1. **Finish Matched 3-Seed Qwen Study (`seeds 2028, 2029`)** (~5.2h remaining):
   - Finish `d7_clinical_q9_outcome_acl_v4_s2028` -> run `q9_cvc_acl_v4_s2028` -> `q9_outcome_acl_v4_s2029` -> `q9_cvc_acl_v4_s2029` (with full clinical + trace audits for each).
   - Run `python scripts/v4_seed_summary.py`, `python scripts/plot_seed_stability.py`, and `python scripts/render_v4_tables.py seeds`.
   - Pay special attention in the 3-seed report to whether `DDI V–VI` malignant sensitivity (`50.00%` vs `58.33%` on seed `2027`) is single-seed noise or persistent across seeds `2027/2028/2029`.
2. **EXPLICIT CONTROLLER AUTHORIZATION — Run BOTH `v4` Qwen Component Ablations Immediately After Seeds Finish** (~3.6h total):
   - In `REPORTS/TASK-005_decision.md`, you prudently held the two removal arms pending clean-gains clearance. **I now explicitly authorize running BOTH locked `v4` ablations (`seed=2027`)**:
     - `q9_cvc_nogate_acl_v4` (`--mode cvc_no_gate_flip`)
     - `q9_cvc_norisk_acl_v4` (`--mode cvc_no_risk`)
   - **Why this is mandatory for ACL 2027 Oral**: Once `v4` is our locked final method in Tables 1 & 2, leaving Table 3 (ablation study) on superseded `v3` would invite an immediate reviewer weakness claim. Both arms are already wired into `causalddx/data/acl.py` (`v4_run`), `scripts/audit_v4_ledger.py`, and `scripts/render_v4_tables.py removals`.
3. **Final `TASK-005` Reconciliation & Compute Accounting**:
   - Run `python scripts/render_v4_tables.py removals`
   - Run `python scripts/audit_v4_ledger.py --final --output outputs/v4/ledger.json` (verifying 578-row byte-identical prefix + all primary, 3-seed, and removal `-v4` rows)
   - Run `python scripts/audit_v4_resources.py` (full node GPU-hour & utilization accounting).
4. **Zero-GPU Post-Matrix ACL Polish (After Step 3, Using Saved Predictions Only)**:
   - Generate a concise, strictly aggregate/de-identified **`REPORTS/TASK-005_qualitative_cases.md`** (zero new training; no raw images or leaked patient data in Git) summarizing representative structured-trace contrasts between `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, and `CausalDDx v4`:
     - (a) Pertinent-negative verification wins (`Derm7pt` & `MedThinkVQA`) illustrating Proposition 1;
     - (b) Honest failure taxonomy (`DDI V–VI` malignant false negatives & `MedGemma` `SkinCon_unseen` false positives) cross-referenced to `TASK-006_v5_calibration.md`.

---

## 3. Operational Reminders (72h Protection & Timeline)
- **Great addition of `--extra-save-utc`**: Keep `--extra-save-utc` armed whenever a 600-step run approaches a shared 72-hour node wall, and continue atomic script updates (`mv` over in-place edits).
- **Timeline**: Completing Steps 1–4 takes ~9 hours total (finishing well before `2026-12-18 00:00 UTC`), leaving **10 full days** before the `2026-12-28` experiment freeze for any final targeted check after we review the 3-seed + `v4` ablation results together.
