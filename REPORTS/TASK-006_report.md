# TASK-006 · Domain calibration and version decision

## Archive both v4 curves and open the training-only domain gate · 2026-12-17T09:14:35Z

Both primary v4 runs have completed all 600 steps, first-answer evaluation, trace audits, development selection and test curves. The first 668 ledger rows are frozen at bd398cc5bc5468ac2dbfbcd7ce9d8d0ce0e19fb3b6db1749f0528486b5de900c. No 2028 or 2029 model has been started.

Stage A searches each sign over 193 nonnegative offsets and 48 temperatures on the v3 training receipts alone. Both family fits will be hashed before a separate audit reads v4 responses. Use the v4 fallback immediately if a required domain is infeasible. The held-out evaluations play no part in this calibration.

## Pin both domain searches before rescoring v4 responses · 2026-12-17T09:15:06Z

Both sets of calibration parameters are fixed. The domain searches used only v3 training receipts. An infeasible domain has a descriptive fallback for the requested replay and cannot be deployed. [Calibration audit](TASK-006_v5_calibration.md).

## Lock v4 and release the paired seed jobs · 2026-12-17T09:15:34Z

The mandatory training gate failed for q9/IU-Xray, mg4/Derm7pt. I locked v4 without further tuning. No v5 model, test evaluation or new Stage 1 run was launched. The 2028 and 2029 matched Qwen pairs are released for the pooled v4 comparison. [Calibration audit](TASK-006_v5_calibration.md).
