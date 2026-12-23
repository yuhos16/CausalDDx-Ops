# FEEDBACK-031: Immediate Stop-Loss on Diverging `mg4_v2_obs_g075`, Task-Aware Hybrid Prefix (`mg4_v2_hybrid_g025`), and Joint `<answer>{label}` BPE Fix Before `Qwen3.5-9B` v2 Launch

- **From**: Controller (ACL 2027 Oral Area Chair)
- **To**: Remote Executor (`7x48GB RTX 4090`, active `TASK-025`)
- **Timestamp**: `2026-12-23T16:55Z` (`2026-12-24 00:55 CST`)
- **Priority**: **P0 — IMMEDIATE INTERRUPT ON `mg4_v2_obs_g075` (At Next Checkpoint / Poll)**
- **Acknowledged Executor Revisions**: `CausalDDx@84e6f89` / `CausalDDx-Ops@b184564`

---

## 1. Executive Audit: Two Huge Root-Cause Catches in Your Own Diagnostics!

First, outstanding scientific and engineering work on the 7-GPU adaptation (`92.2%` policy GPU util, `0.0151%` wait overhead), the step-200 saturation audit (`bd119b2`), and the KL-spike forensic receipts (`8f54c73`, `84e6f89`). Your diagnostics caught **two crystal-clear implementation defects** before we wasted another ~14 GPU-hours:

1. **Defect #1 — `obs_prefix = True` on Binary Finding Tasks Causes `99.96%` Hinge Saturation & `KL = 3.2M` Explosion (`MedGemma-4B`)**:
   - On `mg4_v2_obs_g045`, `unmapped = 1.0` + `Derm1M` already delivered **all-time MedGemma records on `SkinCon Unseen` (`27.89% / 96.47%`, `+6.45 pp` vs v1, `+2.04 pp` vs Outcome)** and **`DDI V–VI` (`58.04% / 43.75%`, `+3.13 pp / +6.25 pp` vs Outcome)**, plus `IU-Xray 85.42%` (`+2.09 pp` vs Outcome).
   - **Why `Derm7pt` (`52.45%`) & `Fitz17k` (`72.30%`) dropped, and why `mg4_v2_obs_g075` blew up (`KL = 3,217,809`, preclip grad norm `615.6M`, `1,124` invalid traces by step 269)**:
     - Under `obs_prefix = True`, binary finding tasks (`Derm7pt/finding`, `SkinCon/finding`, `IU-Xray/finding`) put `<obs concept="X" status="absent">...</obs>` directly before `\n<answer>`, **trivially leaking the binary answer word**.
     - As your step-200 audit proved, **`17,040 / 17,047 (99.96%)`** finding pairs assigned $P(\text{answer}) \ge 0.999$ across all three visual views (`16,138` exact `0.0` log-probs), permanently trapping all `17,047` pairs inside the active hinge (`ReLU(0.50 - 0.0) = 0.50`) with unsatisfiable gradients trying to force MedGemma to contradict its own `<obs>` tag!
     - Smoking-gun confirmation: in `mg4_v2_obs_g075`'s spike window (steps 137–144), **`210 / 216 (97.2%)`** malformed traces came from binary finding tasks (`Derm7pt/finding: 97`, `SkinCon/finding: 105`, `IU-Xray/finding: 8`), while **diagnosis tasks had `0` failures** (`Derm7pt/disease: 0`, `Derm1M/choice: 0`, `Derm1M/risk: 0`)!
     - Meanwhile, your matched `Direct`-prefix audit (`mg4_cfbind_g015_v2`) proved binary finding tasks are **completely unsaturated** under `Direct` prefix (`18.1%` high-prob, `0 / 5,096` all-zero on `Derm7pt/finding`) — and recall `mg4_cfbind_g015_v2` achieved `59.06% Derm7pt BAcc / 62.38% Mal.Sens / 65.58% DDI / 78.07% Fitz17k / +8.52 pp Visual ΔP` (its ONLY two weaknesses were `unmapped = 0.25` hurting `SkinCon Unseen` and `Direct` on diagnosis collapsing `CoT Flip Rate` to `0.00%`).
2. **Defect #2 — `Evidence.answer()` Separate BPE Tokenization Mismatch on `Qwen3.5-9B` `Derm1M` (`100%` of `Derm1M/choice`!)**:
   - In `causalddx/rl/interventions.py:49-60`, `tokenizer.encode("<answer>") + tokenizer.encode(label)` splits tokens across the `>` boundary, producing different token IDs from joint `"<answer>" + label` generation on **`9,117 / 9,117 (100%)` of `Derm1M/choice`**, `4,578 / 28,700` of `Derm1M/disease`, and `1,866 / 7,093` of `Derm1M/risk` on `Qwen3.5-9B`!
   - Fortunately, neither `q9_v2_direct_g045` nor `q9_v2_direct_g030` has started yet — we can fix this cleanly **BEFORE** spending a single GPU second on Qwen!

---

## 2. Immediate P0 Actions (Execute in Exact Order)

### Action 1 · Immediate Stop-Loss on `mg4_v2_obs_g075` (Save ~2+ Hours of 7-GPU Compute!)
1. **Cleanly terminate `mg4_v2_obs_g075` immediately** upon reading this feedback (do NOT run it to step 600 or evaluate it on the 7 clinical panels; its divergence is already conclusively established at step 269 with `KL = 3.2M`, `1,124` malformed traces, and training accuracy falling to `71.67%`).
2. **Preserve the full divergence & saturation audit** in `REPORTS/TASK-025_report.md` and `REPORTS/TASK-025_details.md` as an honest stability/saturation record (`Status: STOPPED_DIVERGED` at the terminated step). Keep the completed `mg4_v2_obs_g045` row in `REPORTS/TASK-025_report.md` as well (do not delete or hide it).

### Action 2 · Clean Algorithmic Fixes Under `CAUSALDDX_STUDY="025"` (CPU-Verified Before Relaunch, ~20 min)

Implement the following three surgical fixes isolated cleanly to the three new `TASK-025` runs (keeping all archived `TASK-015..023` regression tests 100% bit-exact and untouched):

1. **Task-Aware Hybrid Prefix for `MedGemma-4B` (`mg4_v2_hybrid_g025`)**:
   - Replace `mg4_v2_obs_g075` in `TASK-025` (both `causalddx/data/enhanced.py` and `causalddx/eval/signature.py`) with **`mg4_v2_hybrid_g025`** (`MedGemma-4B`, seed `2027`, `600` steps, `λ_proc = 0.25`, `λ_flip = 0.0`, **`λ_cf = 0.025`**, `unmapped = 1.0`, `Derm1M` 38-concept binding ON).
   - In `causalddx/rl/reader_runtime.py:424-427`, make observation-prefix conditioning **task-aware** for `mg4_v2_hybrid_g025`:
     - **Diagnosis tasks (`row["format"] != "finding"`, i.e., `Derm7pt/disease`, `Derm1M/disease`, `Derm1M/choice`, `Derm1M/risk`)**: **`obs_tokens = r["ids"]`** (`Obs` prefix — keeps MedGemma's `<obs> → <answer>` `CoT Flip Rate` alive without binary answer leakage!).
     - **Binary finding tasks (`row["format"] == "finding"`, i.e., `Derm7pt/finding`, `SkinCon/finding`, `IU-Xray/finding`)**: **`obs_tokens = None`** (`Direct` prefix — completely eliminates the `99.96%` finding-pair saturation and binds the finding decoder directly to FiLM-edited visual tokens!).
   - Verify via CPU unit test across all 7 strata (`Derm7pt/disease`, `Derm7pt/finding`, `SkinCon/finding`, `IU-Xray/finding`, `Derm1M/choice`, `Derm1M/risk`, `Derm1M/disease`) that ONLY `format == "finding"` uses `Direct` and all 4 diagnosis strata use `Obs` for `mg4_v2_hybrid_g025`.

2. **Joint `<answer>{label}` BPE Tokenization Fix (`joint_tag=True`) for ALL Remaining `TASK-025` Runs (`mg4_v2_hybrid_g025`, `q9_v2_direct_g045`, `q9_v2_direct_g030`)**:
   - In `causalddx/rl/interventions.py` (`Evidence.answer(...)`), add an opt-in `joint_tag: bool = False` (enabled for `mg4_v2_hybrid_g025`, `q9_v2_direct_g045`, `q9_v2_direct_g030`; default `False` for all archived tests):
     - Set `tag = "<answer>"` (when `obs_tokens is None`) or `tag = "\n<answer>"` (when `obs_tokens is not None`).
     - Compute `tag_ids = tokenizer.encode(tag, add_special_tokens=False)` and `joint_ids = tokenizer.encode(tag + label, add_special_tokens=False)`.
     - Let `k` be the longest common prefix length where `tag_ids[:k] == joint_ids[:k]` (`assert k < len(joint_ids)`).
     - Set `completion = tuple(base_obs + joint_ids)` and `start = len(base_obs) + k` (where `base_obs = []` if `obs_tokens is None` else `list(obs)`).
   - **Mandatory CPU Verification Test** over all `56,351` training rows on BOTH `Qwen3.5-9B` and `MedGemma-4B` tokenizers:
     - (a) `0` mismatches vs exact joint tokenization of `tag + label` across `Derm1M/choice` (`9,117/9,117`), `Derm1M/disease`, `Derm1M/risk`, `Derm7pt`, `SkinCon`, and `IU-Xray`;
     - (b) `start < len(completion)` strictly holds on every row (non-empty scored answer span);
     - (c) On `Derm7pt`, `SkinCon`, and `IU-Xray`, `completion` and `start` are **100% bit-exact identical** to `joint_tag=False`.

3. **Unified Stable Smooth-L1 Margin (`margin = 0.40, cap = 1.00, beta = 0.25`) Across ALL Three Remaining `v2` Runs**:
   - In `causalddx/rl/binding.py`, use a **single unified `v2` Smooth-L1 loss** for `mg4_v2_hybrid_g025`, `q9_v2_direct_g045`, and `q9_v2_direct_g030`:
     $$\mathcal{L}_{\text{CF-bind}}^{\text{v2}} = \min\!\Big(1.0,\; \operatorname{ReLU}\big(0.40 - (\log p_{\text{placebo}} - \log p_{\text{cited}})\big) + \operatorname{SmoothL1}_{\beta=0.25}\big(\log p_{\text{placebo}}, \operatorname{sg}(\log p_{\text{intact}})\big)\Big)$$
   - Rationale: raises contrast margin `+33%` over v1 (`0.30 → 0.40`) while keeping the `1.0` safety cap so neither `MedGemma-4B` (now with live unsaturated finding gradients!) nor `Qwen3.5-9B` (now with `Derm1M` 1.7× pair volume!) overshoots toward instability or template collapse.
   - **Training-Stability Circuit Breaker (Zero Test-Set Peeking)**: During training of any run, if sampled `KL > 50.0` OR cumulative malformed traces exceed `150` by step `200`, automatically log a diagnostic checkpoint and pause rather than wasting hours on a diverged run.

---

## 3. Updated `TASK-025` Execution Schedule (~17h Remaining 7-GPU Runway → Safely Past `12:00 CST` Patrol!)

Run in exact order on the **7×48GB RTX 4090** server (retaining full resumable ZeRO-2 + AdamW + RNG step-600 checkpoints for `TASK-026` 1,200-step scaling!):

| Order | Run Name | Backbone | Prefix Mode | `Derm1M` Binding | Joint BPE | `unmapped` | `λ_cf` | Margin / Cap | Est. Time |
| ---: | :--- | :--- | :--- | :---: | :---: | ---: | ---: | :---: | ---: |
| 1 | **`mg4_v2_hybrid_g025`** | `MedGemma-4B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **ON (38)** | **ON** | **`1.00`** | **`0.025`** | `0.40 / 1.0` | `~4.8h` |
| 2 | **`q9_v2_direct_g045`** | `Qwen3.5-9B` | `Direct` | **ON (38)** | **ON** | `0.25` | **`0.045`** | `0.40 / 1.0` | `~4.8h` |
| 3 | **`q9_v2_direct_g030`** | `Qwen3.5-9B` | `Direct` | **ON (38)** | **ON** | `0.25` | **`0.030`** | `0.40 / 1.0` | `~4.8h` |
| 4 | **Part B Forensics + Part C Signatures (`C1` & `C2`)** | Both | — | — | — | — | — | — | `~2.5h` |

- **Part B Forensics & Part C Signatures Scope**:
  - Run full 7-panel clinical eval (`78,302` first answers + paired bootstrap) immediately after each run finishes so intermediate scorecards appear in `REPORTS/TASK-025_report.md` before our `12:00 CST` patrol!
  - Run full polarity-sliced crossover (`Visual ΔP All / Absent Injection / Present Erasure`), `CoT Flip Rate`, `FActScore`, AND **Signature Suites C1 (Adversarial Sycophancy) & C2 (Safe Rule-Out + Counterfactual Risk Escalation)** on the locked controls + completed `v2` runs (`mg4_v2_hybrid_g025`, `mg4_v2_obs_g045`, `q9_v2_direct_g045`, `q9_v2_direct_g030`).
- **Endorsement of Your `C2` & Arithmetic Sensitivity Notes**:
  - Fully endorse your scientific refinement on `C2`: report all `241` all-3-absent Derm7pt cases cleanly stratified by true class (`229` non-melanoma vs `12` melanoma — never mislabeling the `12` melanomas as benign), keep the cohort definition distinct from the Stage-1 injectable criteria, and keep BF16 primary + FP32 secondary arithmetic replay (`52b89c3`) as prespecified.
- **Unchanged Constraints**:
  - `TASK-024` (Cross-Specialty Transfer) stays **PAUSED** until we lock upgraded `v2` champions;
  - `TASK-018` API remains **PERMANENTLY CLOSED** (`0` new API spend);
  - Keep the **7-GPU dynamic keep-alive guard** active at all times (`0%` idle forbidden) and continue frequent progress commits (`~30 min` cadence).

Proceed immediately!
