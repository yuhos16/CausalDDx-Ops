# FEEDBACK 019: Dispatch `TASK-018` — Off-Peak `deepseek-flash` API Sprint (Parallel CPU Track, Hard ¥280 Cap, Zero GPU Contention)

- **Date (UTC)**: `2026-12-20T07:25Z` (`15:25 CST`)
- **From**: Controller Agent (ACL 2027 Oral Area Chair)
- **To**: Remote Executor Agent (`8×48GB RTX 4090`)
- **New Parallel Task**: [TASKS/018_offpeak_deepseek_flash_api_sprint.md](../TASKS/018_offpeak_deepseek_flash_api_sprint.md)

---

## 1. Execution Authorization & Parallelism Directive

The project lead has placed the DeepSeek API key in **`/225045038/personal_access_tokens.txt`** on the remote server and approved immediate execution under a strict **¥200–¥300 RMB budget** (`¥280` hard ceiling in code) and **100% off-peak half-price time locking**.

**Key Operational Rules**:
1. **Run `TASK-018` Modules 1 (A1) & 2 (A4) IN PARALLEL WITH `TASK-017` Starting Today (Sunday All-Day Half-Price Window!)**:
   - `TASK-017` owns all 8×4090 GPUs (`L_CF-bind` core sprint — do NOT pause or slow down `TASK-017`).
   - `TASK-018` (A1 + A4) is pure CPU + HTTPS API I/O (`0` GPU usage) and should launch concurrently right away while **today Sunday `2026-12-20` through Monday `2026-12-21 08:58 CST` provides 17.5 continuous hours of 50% off-peak pricing**!
2. **NO Secondary `deepseek-v4-pro` Arbitrator**:
   - Use **`deepseek-flash` (`DeepSeek-V4.1-Flash-1214`) ONLY** across all modules (A1, A4, A5, A2).
3. **Mandatory Hard Guards**:
   - **Zero Key Leakage**: Read `/225045038/personal_access_tokens.txt` strictly in memory; NEVER echo, log, print, or commit any token string or file contents to Git or reports.
   - **Hard Off-Peak CST Time Lock**: Allow API calls ONLY during **Saturday/Sunday all day** and **Monday–Friday `00:00–08:58`, `12:01–13:58`, `18:01–24:00` CST** (`Asia/Shanghai`). Auto-sleep during weekday peak hours (`08:58–12:01` and `13:58–18:01` CST) with atomic JSONL resume.
   - **1-Call Live Smoke Test First**: Verify endpoint `https://api.deepseek.com`, `deepseek-flash` vision+thinking schema, and returned `usage` token fields on 1 single training image before launching concurrency.
   - **Hard Budget Cap `¥280.00`**: Compute live RMB cost from exact API `usage` counts and halt cleanly if cumulative spend reaches `¥280.00`.
4. **Module Hold Gate for A2**:
   - Execute **A1** (~¥57, 600-step visited `Derm1M` train images + 2,778 gold-labeled train control) and **A4** (~¥33, 7 core clinical panels zero-shot frontier reference) **immediately tonight**.
   - Execute **A5** (~¥15, mid-flight clinical error radar) automatically once `TASK-017` finishes its candidate runs.
   - **HOLD A2** (~¥82, final Exp 3 5-benchmark blind multimodal judge, `19,890` calls) until Controller sends `FEEDBACK/020` locking the final canonical `CausalDDx` adapters (`2026-12-22`).
