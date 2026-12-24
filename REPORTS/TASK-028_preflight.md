# TASK-028 · CPU preflight of the cross-specialty evaluation

Recorded 2026-12-24T18:09:02Z. Part B remains held for FEEDBACK-037 and both completed in-domain studies. This is an offline engineering check. No candidate was selected, no new answers were generated, and the leaderboard is unchanged. The [sealed staging contract](TASK-028_staging.md) remains in force.

## What the checks establish

- Verified four local model layouts, the historical controls and the alternative original MedGemma-4B CausalDDx-GRPO-only identity. The two CausalDDx slots remain unassigned.
- Reproduced all 43,279 registered prompt and style pairs for each model under the planned runtime. Projected token lengths agreed on all 6,719 archived PathVQA inputs for each of Qwen3.5-9B and MedGemma-4B.
- Repeated CPU image preprocessing on the 1,420 diagnostic records of RFMiD and BUSI with all four processors. The 5,680 native visual sequences matched the public dimensions and prompt expansions. The 1,419 unique byte streams include one exact duplicate pair. Both official records remain in scope.
- Exercised seven-device scheduling with simulated workers, job cancellation, damaged batches, changed references, changed clustering and blocked release. All 40 unit and integration tests passed.
- Replayed 10,458 temporary files twice using placeholders for 552,154 new response slots and 19,880 risk slots. The archive reader checked 53,752 reusable first responses against frozen control identities. No private reference was joined to these records. The temporary files were removed.
- On invented data, two implementations agreed within absolute tolerance 2e-12 for 4,340 estimates and their intervals across 29 tables with 10,000 paired cluster draws, seed 2027. A deliberately altered interval was rejected. No number from the exercise measures a model's clinical performance.

Three earlier CPU checks failed. Two exposed incorrect list and tensor assumptions in the test harness. The third caught a constant-length visual span in the placeholder generator. Explicit tensor handling and per-image dimensions resolved both issues. The original failed receipts are retained. The prior staging report describes its own archive receipt correction.

## Reproducibility

The implementation is isolated on `analysis/task028-specialty-staging`. The training checkout remains pinned for TASK-026. Both inference stages require the signed controller release, adapter identities, policy order and the complete input registry. CPU scoring also requires the immutable seals of both stages.

| Record | Digest |
| --- | --- |
| Staged input archive | 1fcfca4665442964220c8097a6c9cad153d71548cc0aa3dc33d2d4cacfbd83b8 |
| Source commit | 7461e8317665bbcbfba92ba18bb923607499046d |
| Forty specialty source files | 38c37047486660090bf36a688e9b80a99a5780ba8309b9deafbce11a740b21fc |
| Native diagnostic input check | c14a4346680824110583b82f85a579f025ac3bf5991f3e62de0aa09c15fbbc92 |
| Synthetic statistical check | c1dcd6bf0963d76b6ab898fea007ce2a22d537be95904168c60f05d2ed0098e7 |
| Ordered checks, including the three failures | 477346765eda476599653727cefce3cdc3f60afa6596104020ebe4b60ba09b0b |
