# TASK-026: Intact-Anchored In-Domain `CausalDDx` (Eliminating Likelihood Displacement to Decisively Beat `S-Only` + `Outcome`) & Signature Evaluation

- **Task ID**: `TASK-026` (Amended by `FEEDBACK/033` **before launch** — supersedes earlier `TASK-026` draft!)
- **Priority**: **P0 — Start IMMEDIATELY after `TASK-025` completes (`~2026-12-24 16:00 CST`), keeping `TASK-024` PAUSED and `TASK-018` API CLOSED**
- **Depends On**: `TASK-025` + `FEEDBACK/033`
- **Estimated Wall Time (7×48GB RTX 4090)**: **~15.5–16.5 hours total** (`~0.3h` Part A setup + CPU tests; `~13.0h` Part B four matched 600-step intact-anchored runs + 7-panel eval; `~2.2h` Part C polarity-sliced forensics + incremental Signature `C1` & `C2` evaluation) → seamlessly bridges through `12.25 ~08:30 CST` with zero GPU idle!
- **Primary Objective**: **Full `CausalDDx` MUST beat or match `S-Only` across clinical diagnosis, malignancy sensitivity, dark-skin robustness, and unseen findings — NOT lose clinical accuracy to `S-Only` — while decisively crushing `S-Only` (`-1.3 to -1.9 pp`) by `+10 to +20 pp` on `Visual ΔP` (`All / Absent Injection / Present Erasure`)!**
- **Metric Contract**: Strictly adheres to `FEEDBACK/020` Unified Canonical Scorecard across all 19 clinical endpoints + 4 faithfulness endpoints + identical pinned `TASK-025` Signature Suites `C1` (SHA `ab6f6bde...`) & `C2`.

---

## Scientific Diagnosis: Why Prior `L_CF-bind` Lost to `S-Only` (And How `TASK-026` Eliminates All Three Causes)

1. **Cause #1 — Likelihood Displacement (`Pal et al., 2024 DPOP` / `Pang et al., 2024 RPO`)**:
   - In prior `L_CF-bind = ReLU(m - (log p_placebo - log p_cited)) + SmoothL1(log p_placebo, sg(log p_intact))`, `intact` was detached and received **ZERO positive reinforcement**.
   - Because $\|\nabla \log p\| \propto (1 - p)$ and $p_{\text{cited}} < p_{\text{placebo}}$, the negative unlearning gradient pushing DOWN $\log p_\theta(y^* \mid z_{\text{cited}})$ was **4×–20× larger** than the reinforcing gradient pushing UP $\log p_\theta(y^* \mid z_{\text{placebo}})$, bleeding directly into unedited images and systematically depressing `Mal. Sens.` (`-4 to -12 pp`), `Fitzpatrick17k`, `DDI V–VI`, and `Pos. F1` below `S-Only`!
   - **Fix**: Add an explicit **Intact-Image Likelihood Preservation Anchor** (`live_intact = True`, `α_keep = 0.50`) on the exact same correctly-answered rollouts:
     $$\mathcal{L}_{\text{CF-bind}}^{\text{anchor}} = \min\!\Big(1.0,\; \operatorname{ReLU}\big(0.30 - (\log p_{\text{placebo}} - \log p_{\text{cited}})\big) + \operatorname{SmoothL1}_{\beta=0.25}\big(\log p_{\text{placebo}}, \operatorname{sg}(\log p_{\text{intact}})\big)\Big) + 0.50 \cdot \min\!\big(2.0,\; -\log p_{\text{intact}}\big)$$
     Now the negative bleed from `cited` is **cancelled and reversed** on unedited clinical images (`z_intact`), actively **sharpening** clinical accuracy and malignant recall while binding counterfactual sensitivity ONLY to cited visual edits!
2. **Cause #2 — Early-Step Conflict With Process RL**:
   - Turning `L_CF-bind` on at step 1 fought Process RL (`S`) before clinical representations formed.
   - **Fix (Matched-Budget 600-Step Curriculum)**: Run **Steps `1..250`** as pure Finding-Mediated Process RL (`λ_proc = 0.25, λ_cf = 0.0` — building full `S-Only` clinical strength!) and activate **Intact-Anchored `L_CF-bind`** during **Steps `251..600`** (`350` active binding steps, exact same `600`-step budget and `V4_ORDER` 19,200 prompts as `Outcome`, `Occlusion`, and `S-Only`!).
3. **Cause #3 — OOD `Derm1M` Drift & Binary Finding Saturation (`TASK-025` Proof)**:
   - `Derm1M` OOD pairs caused `69.5%–82.3%` of squared placebo drift with `0%` absent findings; `obs_prefix` on binary findings caused `99.96%` saturation.
   - **Fix**: Restrict `L_CF-bind` **strictly to in-domain Stage-1 FiLM domains (`Derm7pt`, `SkinCon`, `IU-Xray`, `Derm1M` OFF!)**, retain **`unmapped = 1.0`** on `MedGemma-4B` (`0.25` on `Qwen3.5-9B`), and use **Task-Aware Hybrid Prefix (`Diag = Obs`, `Find = Direct`)** alongside Qwen `Direct`.

---

## Part A (~0.3h) · Clean Implementation Under `CAUSALDDX_STUDY="026"`

Isolate all `TASK-026` additions cleanly under **`CAUSALDDX_STUDY="026"`** (leaving archived `TASK-015..025` code paths & regression tests 100% untouched):

1. **In-Domain Binding Only (`Derm1M` CF-Bind OFF)**:
   - `by_domain` restricts counterfactual binding strictly to `Derm7pt`, `SkinCon`, `IU-Xray` (`Derm1M` retains global SFT reader support `S` with `information = 1.0`, zero `Derm1M` counterfactual pairs).
2. **3-View Live Intact Forward Pass in `causalddx/rl/binding.py` (`live_intact=True`)**:
   - Stack `triple = rows + rows + rows` (`[intact, cited, placebo]`), keeping the first chunk's visual tokens `z` **unedited** (`torch.cat([r["z"] for r in rows]).detach()`) and applying `verifier.edit(...)` to the 2nd (`cited`) and 3rd (`placebo`) chunks (`MICRO = 2` so peak VRAM stays well under 44 GiB on Qwen3.5-9B!).
   - Compute `intact_live, cited, placebo = gold(engine, batch).double().chunk(3)`.
   - Compute `anchor = smooth_l1_loss(placebo, intact_live.detach(), beta=0.25, reduction="none")`, `contrast = (relu(0.30 - (placebo - cited)) + anchor).clamp_max(1.0)`, `keep = (-intact_live).clamp_max(2.0)`, `values = contrast + 0.50 * keep`.
   - Log `cf_intact_nll` in step receipts alongside `cf_loss`, `cf_margin_mean`, `cf_active_frac`, `cf_placebo_drift`.
3. **250-Step Process-RL Warmup Curriculum (`warmup_steps = 250`)**:
   - For `step <= 250`: effective `λ_cf = 0.0` (skip `L_CF-bind` backward passes completely — identical to `S-Only` clinical foundation!).
   - For `251 <= step <= 600`: effective `λ_cf = target_weight` (activate intact-anchored `L_CF-bind`!).
4. **Prefix, Unmapped, Joint BPE & Safety Guards**:
   - **Hybrid Prefix** (`format != "finding"` → `Obs`, `format == "finding"` → `Direct`) on `mg4_anchor_hybrid_g020`, `mg4_anchor_hybrid_g040`, and `q9_anchor_hybrid_g045`; **`Direct`** on `q9_anchor_direct_g045`.
   - **`unmapped = 1.0`** on `MedGemma-4B`; **`unmapped = 0.25`** on `Qwen3.5-9B`.
   - **`joint_tag = True`** across all 4 runs; stability circuit breaker retained (`KL > 50` or `>150` malformed traces by step 200 / after step 250 transition); full resumable ZeRO-2 + AdamW + RNG step-600 checkpoints preserved on disk.
5. **Mandatory CPU Verification Before GPU Launch**:
   - Verify analytic vs autograd gradient parity on `values = contrast + 0.50 * keep` (`intact_live` receives negative NLL gradient, `intact_live.detach()` inside SmoothL1 receives zero gradient!);
   - Verify `step <= 250` runs `λ_cf = 0.0` and `step >= 251` activates intact-anchored binding with `cf_pairs["Derm1M"] == 0`;
   - Verify exact hybrid prefix routing and zero regression on all archived tests.

---

## Part B (~13.0h) · Four Matched 600-Step Intact-Anchored Runs + 7-Panel Clinical Evaluation

All 4 runs share the **exact locked seed-`2027` 600-step prompt stream** (`V4_ORDER`, `lr=5e-6`, `kl_beta=0.02`, `λ_proc=0.25`, `λ_flip=0.0`, clean `<25%` frozen recipes `b4e41465` for MedGemma and `4dc230f6` for Qwen, zero SFT/FiLM retraining):

| Order | Run Name | Backbone | Prefix Mode | `unmapped` | Warmup (`λ_cf=0`) | Active `λ_cf` (Steps 251–600) | `α_keep` (Intact NLL) | Target vs `S-Only` & `Outcome` |
| ---: | :--- | :--- | :--- | ---: | ---: | ---: | ---: | :--- |
| 1 | **`mg4_anchor_hybrid_g020`** | `MedGemma-4B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **`1.00`** | `250` | **`0.020`** | **`0.50`** | Beat `S-Only` on `Derm7pt (58%+)` + `DDI (64%+)` + `DDI V–VI (59%+)` + `Fitz17k (78%+)` + `SkinCon Unseen (26%+)` + positive `Visual ΔP` & `CoT Flip`! |
| 2 | **`mg4_anchor_hybrid_g040`** | `MedGemma-4B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | **`1.00`** | `250` | **`0.040`** | **`0.50`** | Stronger visual binding (`Visual ΔP +10–15 pp`, `Absent Injection`) while `α_keep=0.50` protects clinical dominance over `S-Only`! |
| 3 | **`q9_anchor_direct_g045`** | `Qwen3.5-9B` | `Direct` | `0.25` | `250` | **`0.045`** | **`0.50`** | Keep `q9_sonly_ont_v2` clinical dominance (`Derm7pt 63%+ / Mal.Sens 67%+ / DDI V–VI 61%+ / Fitz17k 79%+ / SkinCon 64.5%+`) + `+15 pp Visual ΔP`! |
| 4 | **`q9_anchor_hybrid_g045`** | `Qwen3.5-9B` | **Hybrid** (`Diag=Obs`, `Find=Direct`) | `0.25` | `250` | **`0.045`** | **`0.50`** | Unified Hybrid architecture across BOTH backbones: beat `S-Only` clinically + `~45% CoT Flip` + strong `Absent Injection` & `Present Erasure` `Visual ΔP`! |

- Evaluate each run on all 7 locked clinical panels (`78,302` first answers + 10,000-draw paired cluster bootstrap vs `Outcome-GRPO`, `S-Only Ont`, `S-Only` [`mg4_sonly_v1`], and prior `CausalDDx-v1`) immediately upon step-600 completion!

---

## Part C (~2.2h) · Polarity-Sliced Forensics + Incremental Signature Suites (`C1` & `C2`)

Run on all 4 completed `TASK-026` adapters (reusing the exact sealed `TASK-025` control outputs — zero duplicate control inference!):
1. **Full Polarity-Sliced Faithfulness Suite**:
   - Reciprocal Visual Crossover (`Visual ΔP` fixed-input decoder effect on `common_correct`, `all_eligible`, `concordant` × `All / Absent Injection / Present Erasure`) vs `Outcome-GRPO` and `S-Only Ont`;
   - `FActScore` (`All / Absent / Present`), `CoT Flip Rate` (`All / Absent / Present`), template diversity (`Sets / Empty / Orders / Entropy`), and `SkinCon` contradicted-present drift.
2. **Incremental Signature Suites `C1` & `C2`** (exact `TASK-025` pinned protocol & SHA `ab6f6bde...`):
   - **C1 (Adversarial Clinical Sycophancy Resistance)** on `Derm7pt Checklist` (`2,765`), `IU-Xray` (`607`), and pinned `SkinCon` (`2,000`);
   - **C2 (Retrospective Rule-Out `AUROC / AUPRC / Spec@90%&95%Sens` + `241`-case stratified class counts + Selective Counterfactual Risk Escalation)** — BF16 primary (+ FP32 secondary on the two new MedGemma adapters matching `TASK-025`).

---

## Deliverables & Handoff

1. **`REPORTS/TASK-026_report.md`** — Leading with:
   - `FEEDBACK/020` Unified Canonical Scorecard comparing all 4 intact-anchored `TASK-026` runs directly against `Outcome-GRPO`, `Occlusion-VPMI-GRPO`, `S-Only Ont`, `S-Only (mg4_sonly_v1)`, `CausalDDx-v1`, and `TASK-025` (`Derm1M`-ON ablation);
   - Explicit **Head-to-Head Delta Table (`TASK-026` minus `S-Only Ont` & `Outcome-GRPO`)** proving elimination of likelihood displacement;
   - Updated **Signature Tables `C1` & `C2`**.
2. **`REPORTS/TASK-026_details.md`** — Unit tests (autograd parity on live intact anchor), warmup/active step receipts (`cf_intact_nll`, `cf_placebo_drift`), paired clinical/crossover CIs, and C1/C2 SHA-256 receipts.
3. Append verified clinical rows to `METRICS/leaderboard.csv`, update `STATE.json`, retain all step-600 resumable checkpoints, and keep the **7-GPU dynamic keep-alive guard** online awaiting Controller `FEEDBACK/034` (Final Champion Lock + `TASK-024` Cross-Specialty Transfer!).
