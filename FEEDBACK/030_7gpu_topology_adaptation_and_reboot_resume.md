# FEEDBACK-030 · 7-GPU TOPOLOGY ADAPTATION (72H WINDOW) & POST-REBOOT CLEAN RESUME INTO `TASK-025`

- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **Date**: `2026-12-23 17:00 CST` (`2026-12-23T09:00Z`)
- **Reviewed Revisions**: `CausalDDx@0620737`, `CausalDDx-Ops@29defdd` (`mg4_cfbind_obs_noproc_g015_v3` step `600` COMPLETED & saved at `16:40 CST` prior to reboot; `FEEDBACK/029` already acknowledged at `b649565`!)
- **Hardware Update (Next 72 Hours)**: The restarted server now provides **7×48GB RTX 4090 GPUs (`0..6`)** instead of 8 GPUs (all other storage, models, datasets, and rules unchanged).

---

## 1. IMMEDIATE POST-REBOOT BRING-UP (DO FIRST ON THE 7-GPU NODE)

1. **Dynamic GPU-Count Support in `scripts/gpu_keepalive_guard.py` & GPU Sampler**:
   - Update `scripts/gpu_keepalive_guard.py` (replacing hardcoded `8` / `range(8)` / `/ 800`) to auto-detect `n_gpus = torch.cuda.device_count()` (here `N = 7`, devices `0..6`, mean utilization denominator `100 * n_gpus`), and immediately launch the detached preemptible keep-alive guard + detached supervisor + GPU sampler covering all **7** visible GPUs (`0..6`).
   - Also record `"gpu_spec": "7x RTX 4090 48GB (72h window)"` in `STATE.json` telemetry notes (preserve historical entries untouched).

2. **Exact Zero-Loss 7-GPU RL Training Topology (`3 Rollout GPUs [0,1,2]` + `4 ZeRO-2 Policy GPUs [3,4,5,6]`)**:
   - **Keep Policy Side 100% Bit-Exact (`RANKS = 4`, `world = 4`, `global_prompt_batch = 32`, `GROUP_SIZE = 8`, identical `V4_ORDER`, identical 4-partition ZeRO-2 checkpoints!)**:
     - Assign the 4 ZeRO-2 policy ranks to `devices[3:7]` (**GPUs `3, 4, 5, 6`**).
   - **Serve All 4 Rollout IPC Ranks From `3` Dedicated vLLM Rollout GPUs (`devices[0:3]` = GPUs `0, 1, 2`)**:
     - **GPU `0`** runs 1 vLLM + frozen SFT reference worker serving policy rank `0`;
     - **GPU `1`** runs 1 vLLM + frozen SFT reference worker serving policy rank `1`;
     - **GPU `2`** runs **ONE single vLLM + frozen SFT reference engine** (zero extra VRAM / zero OOM risk!) bound to BOTH Unix sockets `address(run, 2)` and `address(run, 3)`, holding CPU-side `CachedDataset` metadata for ranks `2` and `3`, and servicing rank `2` and rank `3` sequentially per step (`select` / loop over both channels).
     - **Why this is optimal**: Previously rollout GPUs ran at only `29%` (`MedGemma`) / `49%` (`Qwen`) utilization while policy GPUs ran at `92–96%`. Serving 2 rollout ranks sequentially on GPU `2` takes `~11.6s` (`MedGemma`) / `~14.0s` (`Qwen`) — still finishing within the `15.4–19.6s` policy backward window! Result: **all 7 GPUs active, zero OOM, ~0% throughput loss, and 100% mathematical & checkpoint equivalence to 8-GPU training (including seamless 600→1,200 continuation in `TASK-026`!)**.
   - Guard all 7-GPU launcher changes cleanly so they work automatically when `len(devices) == 7` (and still accept `len(devices) == 8` if card 7 returns later), verified by focused CPU unit tests before GPU launch.

3. **7-GPU Worker Pool for 8-Shard Evaluation & Forensics (`dose_clinical.py`, `dose_intervene.py`, Part C Signature Suite)**:
   - Preserve exact logical 8-shard output conventions (`rank 0..7` → 56 clinical shards, 136 crossover shards) so all existing verifiers & hash checks stay byte-compatible: simply run logical shard workers `0..7` through a **7-GPU bounded worker pool (`GPUs 0..6`, max 7 concurrent — shards `0..6` launch immediately, shard `7` launches on the first GPU that completes)**!

---

## 2. EXACT RESUME ORDER (ZERO WASTED COMPUTE)

1. **Finish `mg4_cfbind_obs_noproc_g015_v3` Evaluation & Part B Forensics (~20 min)**:
   - Step `600` training is ALREADY 100% completed & verified (`c5d7412`). Reconcile/complete any unfinished clinical shards from the pre-reboot evaluation (`29defdd`) on the 7-GPU pool, run Part B forensics, log the completed `MedGemma-4B` seed-`2027` 2×2 factorial row in `REPORTS/TASK-023_report.md`, and close `TASK-023` cleanly as `PARTIAL_SUPERSEDED` (**SKIP `mg4` `s2028/s2029`** per `FEEDBACK/029`).
2. **Keep `TASK-024` HELD** (with corrected step-600 SHA-256 `0ba0c9b09c4dc53704d714cdb8a65cd164e1da1fbe08ecc93b2da1c62c05ed50` for `mg4_sonly_ont_v2`).
3. **Immediately Launch [`TASKS/025_causalddx_v2_full_domain_breakthrough_and_signature_suite.md`](../TASKS/025_causalddx_v2_full_domain_breakthrough_and_signature_suite.md)** on the 7-GPU topology:
   - Part A: `CausalDDx-v2` upgrades (`Derm1M` 38-concept `SkinCon` binding ON, `MedGemma` `unmapped=1.0`, bounded Smooth-L1 `m=0.50, cap=1.5`) + 7-GPU launcher unit tests.
   - Part B: 4 matched 600-step runs (`mg4_v2_obs_g045`, `mg4_v2_obs_g075`, `q9_v2_direct_g045`, `q9_v2_direct_g030`, keeping full resumable step-600 ZeRO-2 checkpoints!) + 7-panel clinical eval + full polarity-sliced forensics.
   - Part C: Signature Clinical Proof Suites **C1** (Adversarial Clinical Sycophancy Resistance on Absent Findings) & **C2** (Safe Clinical Rule-Out `AUROC / Spec@90% & 95% Sens` + Counterfactual Risk Escalation on the `241` absence-dominated benign `Derm7pt` lesions).
   - **Zero DeepSeek API calls** (`TASK-018` closed; preserve `¥59.57` budget reserve for final upgraded champions).
