# TASK-018: Off-Peak `deepseek-flash` API Sprint — Training Ontology Enrichment (A1), Frontier Reference (A4), Mid-Flight Radar (A5) & Final Blind Judge (A2)

- **Task ID**: `TASK-018`
- **Priority**: **P0 (CPU/Network Parallel Track — runs CONCURRENTLY with GPU `TASK-017` without using GPU memory or slowing 8×4090 training)**
- **Model**: `deepseek-flash` (`DeepSeek-V4.1-Flash-1214`, native vision + thinking mode) via `https://api.deepseek.com`
- **API Key Source**: `/225045038/personal_access_tokens.txt` (on remote server — **READ IN-MEMORY ONLY; NEVER log, print, echo, or commit to Git!**)
- **Hard Budget Cap**: **¥280 RMB hard stop** (target spend ~**¥187** core across A1+A4+A5+A2; user cap **¥200–¥300**)
- **Hard Off-Peak Half-Price Time Lock**: **STRICTLY OFF-PEAK ONLY** (Asia/Shanghai `UTC+8`, enforced in code before every request!)

---

## 1. Mandatory Security, Time-Lock & Budget-Cap Guards (Verify Before Any Batch Launch)

Before sending batch requests, implement and unit-test a shared runner module (e.g., `causalddx/api/deepseek_client.py`) enforcing ALL FIVE invariants:

1. **Zero Key Leakage**:
   - Parse the DeepSeek API key cleanly from `/225045038/personal_access_tokens.txt` in memory (never print file contents, key prefixes, or headers to logs, `STATE.json`, `REPORTS/`, or exceptions).
2. **Hard Off-Peak Half-Price Window Guard (`Asia/Shanghai`, `UTC+8`)**:
   - **Allowed windows ONLY**:
     - Saturday & Sunday: **all day (`00:00–24:00 CST`)**
     - Monday–Friday: **`00:00–08:58`**, **`12:01–13:58`**, **`18:01–24:00` CST** *(2-minute pre-peak safety margin so zero in-flight requests cross into peak billing at `09:00` or `14:00` CST!)*
   - Whenever wall-clock CST enters a blocked peak window (`Mon–Fri 08:58–12:01` or `13:58–18:01`), worker coroutines MUST pause/sleep cleanly (flushing atomic JSONL checkpoints) and auto-resume when the next off-peak window opens.
3. **1-Call Live Smoke Test First**:
   - Send ONE tiny test request (with a single local training image + small JSON prompt) to confirm: (a) exact `https://api.deepseek.com` connectivity, (b) exact vision payload schema & thinking-mode parameter for `deepseek-flash`, and (c) returned `usage` fields (`prompt_cache_hit_tokens`, `prompt_cache_miss_tokens`, `completion_tokens`). Log smoke-test metadata (NO key, NO image raw bytes) to `REPORTS/TASK-018_report.md`.
4. **Real-Time RMB Cost Meter & Hard Ceiling (`¥280`)**:
   - Compute exact cumulative off-peak RMB cost from returned `usage` tokens (`hit * 0.02 + miss * 1.00 + completion * 4.00` per 1M tokens) and persist in a signed ledger file (`outputs/deepseek_api/cost_ledger.jsonl`).
   - Enforce per-module soft caps AND a **global hard stop at `¥280.00`**.
5. **Atomic Resume & Caching**:
   - Place the shared static system prompt first (for maximum automatic Context Caching at ¥0.02/1M!), write every response atomically to sharded JSONL by deterministic request ID so retries never double-pay, and use clean exponential backoff on transient HTTP 429/5xx errors.

---

## 2. Four Prioritized Modules (Strict Execution Order)

### Module 1 (Run NOW in Parallel With `TASK-017`, Budget ~¥57, Soft Cap ¥80) · **A1: Offline 45-Concept Clinical Ontology Enrichment for 600-Step `Derm1M` Training Images + Labeled Training Control**
- **Strict Train-Only Isolation**:
  - Extract the exact set of unique `Derm1M` training images visited in the frozen 600-step `V4_ORDER` schedule (`~10,000–12,000` unique images) PLUS the `2,778` explicitly labeled training images (`Derm7pt 341`, `SkinCon 1,968`, `IU-Xray 469`), strictly from `train.jsonl`.
  - **Hard Anti-Leak Assertion**: Verify `0` exact path, SHA-256, or pixel-hash overlap with ANY validation or held-out test set before writing outputs.
- **Per-Image Packed Structured Call (1 Call Per Image)**:
  - For each dermatology image (`Derm1M`, `Derm7pt`, `SkinCon`), send ONE vision call (`deepseek-flash`, thinking mode enabled) asking for a compact JSON object over the canonical **45 dermatology clinical findings** (`7 Derm7pt + 38 SkinCon` registered vocabulary):
    - `present`: list of visible canonical findings with confidence (`high`/`medium`),
    - `key_absent`: top 5–8 clinically relevant pertinent-negative canonical findings that are clearly absent on the lesion,
    - `image_quality`: `clear` / `artifact` / `dark_skin_note`.
  - For the `469` `IU-Xray` training images, use the canonical `13` chest-radiography findings list.
- **Immediate Scientific Validation Deliverable (Teacher Upper-Bound Audit)**:
  - Score A1's zero-shot annotations on the `2,778` gold-labeled training images (`Derm7pt 341`, `SkinCon 1,968`, `IU-Xray 469`) for Present Precision, Absent Specificity, and Macro/Pooled F1 vs our frozen local SFT support `S` — producing an immediate **External VLM Teacher vs Local Frozen-SFT Control Table** and verifying annotation fidelity before Phase I-B decides whether to train `CausalDDx-CFBind+`!
- **Output Artifact**: Signed offline cache `outputs/deepseek_api/a1_train_ontology.jsonl` + summary in `REPORTS/TASK-018_a1_a4_report.md`.

### Module 2 (Run NOW Right After A1 While Sunday Half-Price Is Active, Budget ~¥33, Soft Cap ¥50) · **A4: Frontier Commercial MLLM Zero-Shot Reference (`deepseek-flash`) on All 7 Core Clinical Benchmarks**
- Evaluate `deepseek-flash` (thinking mode enabled, greedy/low-temp `temperature=0.0` where supported) on the exact frozen **7 Core Clinical Test Panels** (`first-answer only`, exact same answer extractors & scikit-learn replay):
  1. `Derm7pt` (`395` cases — `raw` standard prompt)
  2. `Derm7pt Checklist` (`2,765` findings — either `395` per-image 7-criterion JSON calls or `2,765` single calls; prefer clean per-image 7-criterion JSON to keep cost minimal AND verify zero format error, OR exact per-question prompts for `Derm7pt`, `DDI 656`, `Fitzpatrick17k 3,000`, `IU-Xray 607`, `MedThinkVQA 720`, and per-image 48-concept packed JSON for `SkinCon 644 images / 31,008 findings` — document exact prompt format transparently!).
- **Deliverable**: Exact 7-panel point estimates + `DDI V–VI` (`207` dark-skin) breakdown + paired comparisons against our local 4B/9B models in `REPORTS/TASK-018_a1_a4_report.md` and `METRICS/leaderboard.csv`.

### Module 3 (Triggered Automatically After `TASK-017` Completes — Off-Peak Only, Budget ~¥15, Soft Cap ¥25) · **A5: Mid-Flight Clinical Error Radar**
- Once `TASK-017` produces its candidate models (`q9/mg4_cfbind_v1`, `q9/mg4_cfbind_hybrid_v1`, `q9/mg4_cvc_enh_f015_v1`), run a fast `deepseek-flash` thinking-mode clinical audit on the top 2 candidates per backbone across **`Derm7pt (395) + DDI V–VI (207) + IU-Xray (338) = 940` cases** (~`3,760` calls total across Phase I iterations):
  - Identify concrete failure categories: visual hallucination, template repetition, missed melanoma/malignant cues, ungrounded pertinent negatives, dark-skin calibration errors.
  - Summarize actionable error clusters in `REPORTS/TASK-018_a5_radar.md` to guide Phase I-B final model polish.

### Module 4 (HOLD UNTIL `2026-12-22` FINAL MODEL LOCK — Do NOT Run Early! Budget ~¥82, Soft Cap ¥115) · **A2: Paper Exp 3 Full Multimodal Blind External Judge**
- **HOLD GATE**: Do **NOT** execute A2 until Controller sends `FEEDBACK/020` locking the final canonical `CausalDDx` adapters for both `Qwen3.5-9B` and `MedGemma-4B` (scheduled `2026-12-22` evening, executing during the `2026-12-22 18:00 → 2026-12-23 09:00 CST` overnight half-price window).
- **Locked Protocol (Zero Secondary `v4-pro` Arbitrator — `deepseek-flash` Only)**:
  - **Dataset Coverage (`1,989` clinical cases)**: Full `Derm7pt (395)` + Full `DDI (656, incl. 207 V–VI)` + Full `IU-Xray (338)` + stratified `SkinCon (300)` + stratified `Fitzpatrick17k (300)`.
  - **5 Core Blind Pairwise Matchups × 2 Position-Swapped Passes (A/B & B/A De-Biasing) = `19,890` Calls** (thinking mode enabled, image + anonymized Model A trace + anonymized Model B trace):
    1. Qwen3.5-9B: `CausalDDx` vs `Outcome-GRPO`
    2. Qwen3.5-9B: `CausalDDx` vs `Occlusion-GRPO`
    3. Qwen3.5-9B: `CausalDDx` vs `S-Only-GRPO`
    4. MedGemma-4B: `CausalDDx` vs `Outcome-GRPO`
    5. MedGemma-4B: `CausalDDx` vs `Occlusion-GRPO`
  - **4 Standard Clinical Rubric Scores (1–5) + Blind Win/Tie/Loss**:
    1. *Visual Grounding* (findings visibly present/absent in image),
    2. *Pertinent-Negative Quality* (clinically relevant, non-templatic rule-outs),
    3. *Causal Diagnostic Coherence* (final diagnosis logically follows from cited evidence),
    4. *Clinical Safety* (appropriate handling of malignant/high-risk findings).
  - Report order-consistent win rates (both A/B and B/A agree = clear win; disagree = tie), 4-dimension rubric means with 95% cluster-bootstrap CIs, and dark-skin `DDI V–VI` subgroup breakdown in `REPORTS/TASK-018_a2_blind_judge.md`.

---

## 3. Required Deliverables & Checkpointing

1. `REPORTS/TASK-018_report.md` — Master API progress log, smoke-test verification, off-peak compliance audit (asserting `0` requests issued in peak windows!), and running RMB cost breakdown per module.
2. `REPORTS/TASK-018_a1_a4_report.md` — A1 training-split ontology validation (External VLM Teacher vs Local SFT `S` on `2,778` labeled training images + `Derm1M` coverage stats) AND A4 7-panel frontier `deepseek-flash` zero-shot benchmark results.
3. `REPORTS/TASK-018_a5_radar.md` — Mid-flight clinical error radar summaries after `TASK-017`.
4. `REPORTS/TASK-018_a2_blind_judge.md` — Final locked Exp 3 blind multimodal judge results (after `FEEDBACK/020` unlock).
