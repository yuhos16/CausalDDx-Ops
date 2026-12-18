# TASK-010 · Final `CausalDDx` Lock: Disentangled `r_flip` Ablation & Clean ACL 2027 Camera-Ready Export (`outputs/paper/`)

- **Status**: `PENDING` (launch **immediately** after `TASK-009` completes; do **NOT** interrupt active `TASK-009`)
- **Priority**: `P0`
- **Target Venue**: **ACL 2027 Oral** (Hard Experiment Freeze: `2026-12-28`; ARR Deadline: `2027-01-04 AoE`)
- **Locked Final Method**: `q9_cvc_acl_v4` (`Qwen3.5-9B`) & `mg4_cvc_acl_v4` (`MedGemma-4B`) on primary `seed=2027`, paired with locked Stage 1 editors (`q9_film_acl_v2`, `mg4_film_acl_v2`) and dev-calibrated `CVC-TTS`. Displayed in all camera-ready outputs strictly as **`CausalDDx`**.
- **Governing Policy**: **`CausalDDx/docs/PAPER_WRITING_GUIDELINES.md`** (Single Final Method Only; ZERO self-version comparisons; ZERO internal tag leakage; standard clinical/ML metrics only).
- **Related Feedback**: `FEEDBACK/010_lock_final_causalddx_and_dispatch_task010.md`

---

## Part A · Single Disentangled Ablation: `w/o Causal Flip (r_flip)` (`Qwen3.5-9B`, `seed=2027`, ~1.7h)
Our existing locked ablations cover `w/o (Faithfulness Gating + r_flip)` (`q9_cvc_nogate_acl_v4`) and `w/o Clinical Risk Penalty` (`q9_cvc_norisk_acl_v4`). To cleanly disentangle `r_flip` from `Faithfulness Gating` in Table 3:
1. Add clean mode `cvc_no_flip` (run name `q9_cvc_noflip_acl_v4`) in `causalddx/rl/cvc.py`, `scripts/train_grpo.py`, and `causalddx/data/acl.py` with unit tests verifying:
   - `gating=True` (Faithfulness Gating **remains active**),
   - `r_flip=0.0` (answer-flip key selection & flip reward **disabled**; `eligible_for_flip == 0`),
   - `clinical_risk=True` (`fn_cost=0.5` and parent credit **remain active**),
   - Identical locked `q9_sft_acl_v1`, `q9_film_acl_v2`, locked `v4` calibration (`outputs/v4/calibration/q9.json`), anti-repetition penalty `-0.5`, `stratified_v2.json` 600-step schedule (`4ed2dc7...`), `seed=2027`, `lr=5e-6`, `kl_beta=0.02`, `step_beta=0.25`, `process_damping=0.25`, `kappa=3`.
2. Train 600 steps under `checkpoint_guard.py --max_hours 70.0`, run full 7-panel clinical evaluation (`39,151` questions, `<1%` unparsed check, DDI skin-tone breakdown), `Derm7pt` diagnostic trace audit (`Joint / 395`, `True+ / 699`), and matched paired bootstrap vs locked `CausalDDx` (`q9_cvc_acl_v4`) and `w/o (Gating + r_flip)` (`q9_cvc_nogate_acl_v4`).
3. Append verified rows cleanly to `METRICS/leaderboard.csv` (preserving all prior rows byte-identical) and log full results in `REPORTS/TASK-010_ablation_noflip.md`.

---

## Part B · Clean Camera-Ready Paper Export (`outputs/paper/`, ~30 min CPU/render)
Build a unified, standalone camera-ready export script (e.g., `scripts/export_acl2027_paper.py` + unit tests) writing cleanly to `/225045038/CausalDDx/outputs/paper/` (kept strictly outside Git; zero weights/images/PDFs committed):

1. **Camera-Ready LaTeX Tables (`outputs/paper/tables/`)**:
   - **`table1_main.tex`**: Fully symmetric main clinical & reasoning comparison (`seed=2027`, unconstrained structured first answers, `<1%` unparsed):
     - External zero-shot references (`Qwen3.5-4B`, `HuatuoGPT-Vision-7B`, `DermLIP`);
     - **`Qwen3.5-9B`** block: `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR`, `VGRefine`, **`CausalDDx`**;
     - **`MedGemma-4B`** block: `Zero-shot`, `SFT-Only`, `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `VALOR`, **`CausalDDx`**.
     - Columns: `Derm7pt (Acc, BAcc, Mel. Sens., Joint)`, `Checklist (Pos F1, Neg. Spec.)`, `SkinCon (Pos F1, Unseen F1)`, `DDI (BAcc, V–VI BAcc/Sens.)`, `Fitz17k (BAcc)`, `MedThinkVQA (Acc)`, `IU-Xray (Pos F1)`.
   - **`table2_prop1_and_stage1.tex`**: Direct empirical proof of Proposition 1 (`TASK-009` Part A step-verifier `Present AUC`, `Absent AUC`, and truthful-claim mean for `Occlusion V-PMI` vs `DermLIP` vs `CVC-PRM` on `Derm7pt`, `SkinCon`, `IU-Xray`) + Stage 1 latent operator audit (`Flip %`, `Peer Preservation %`, `Unseen Transfer %`, `Cyclic Control %` on both backbones).
   - **`table3_ablations.tex`**: Principled single-component ablations of the locked **`CausalDDx`** (`Qwen3.5-9B`, `seed=2027`):
     - **`CausalDDx` (Full)**
     - `w/o Causal Flip (r_flip)` (`q9_cvc_noflip_acl_v4`)
     - `w/o Faithfulness Gating & r_flip` (`q9_cvc_nogate_acl_v4`)
     - `w/o Clinical Risk Penalty` (`q9_cvc_norisk_acl_v4`)
     - `w/o CVC-PRM (Outcome-GRPO)` (`q9_outcome_acl_v2`)
   - **`table4_tts_and_compute.tex`**: Zero-leakage dev-calibrated `CVC-TTS` (`N=1,2,4,8,16`) vs `CausalDDx Maj` vs `Outcome Maj` on `Derm7pt` & `MedThinkVQA` (both backbones) with transparent `GPU-h` compute ratio.
   - *(Optional Appendix table `table_app_3seed.tex`: 3-seed stability check of `Outcome-GRPO` vs `CausalDDx` on `Qwen3.5-9B` clearly labeled as Appendix stability analysis, with zero internal `v4` tags.)*

2. **Camera-Ready Vector Figures (`outputs/paper/figures/`)**:
   - `fig2_tts_scaling.pdf/.png`: Re-rendered from locked `CVC-TTS` JSONs with clean publication labels (`Outcome-GRPO Maj`, `CausalDDx Maj`, `CausalDDx (CVC-TTS)` — zero `v4` labels!).
   - `fig3_prop1_verifier_auc.pdf/.png`: Clean side-by-side `Present AUC` vs `Pertinent-Negative (Absent) AUC` bar/dot chart comparing `Occlusion V-PMI`, `DermLIP`, and `CVC-PRM` across domains & both backbones (showing ONLY the locked `CVC-PRM` curve, no `v4`/`v6` self-version curves!).
   - `fig4_grounding_maps/`: Clean Stage 1 `Presence Grounding` vs `Absence Verification` maps from `TASK-009` Part C.

3. **Mandatory Automated Camera-Ready Lint & Verification**:
   - Verify every printed number in `outputs/paper/tables/*.tex` matches `METRICS/leaderboard.csv` and verified JSON aggregates to exact rounding.
   - **Automated Leak Lint (MUST PASS with 0 hits)**: Regex-scan every `.tex`, `.csv`, `.json` label, and figure source under `outputs/paper/` to assert **ZERO** occurrences of forbidden internal strings (`\bv[1-6]\b`, `acl_v[1-6]`, `pilot_[ab]`, `TASK-00`, `q9_cvc`, `mg4_cvc`, `v4 vs`, `v5 vs`, `v6 vs`).
   - Record complete SHA-256 manifest, verified numeric summary, and lint pass certificate in `REPORTS/TASK-010_camera_ready_manifest.md` and `REPORTS/TASK-010_report.md`.

---

## Post-Completion Behavior
Once Parts A and B complete and `STATE.json`, `REPORTS/TASK-010_report.md`, `REPORTS/TASK-010_camera_ready_manifest.md`, and `METRICS/leaderboard.csv` are pushed:
- Release GPUs cleanly and enter `AGENT_SYSTEM_PROMPT.md` Rule 6 lightweight 10–15 min polling while Controller audits the final camera-ready package before issuing `[FINAL FREEZE — STOP POLLING]`.
