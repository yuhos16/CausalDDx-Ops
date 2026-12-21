# TASK-019 · Verify four matched streams and the bounded pair loss

## Verify four matched streams and the bounded pair loss · 2026-12-21T09:13:40Z

All four policies use the fixed 600-step prompt stream and seed 2027. The dose is 0.015 in the two binding arms and zero for the corresponding support-only controls. All scalar flip weights are zero.

The two binding losses use a margin of 0.30, Smooth L1 with beta 0.25, a detached intact anchor and a cap of 1.0 per pair. The support-only controls omit the editor. Both reuse the strict recipes and retain 0.25 for unmapped findings in Derm7pt, SkinCon and IU-Xray, with 1.0 for Derm1M. No SFT or editor training ran. The focused suite checked gradient directions, saturation, receipt replay, reference statistics and polarity. The ACL regression suite passed 1,865 tests. Frozen design df49d5207cc01587df8d4f8826481c23dc947bf36b7733e33195ea42cfe5f048.

The binding versus ontology comparison is computed after the matching support policy completes. Every contrast uses the same first-answer evaluation and paired bootstrap with 10,000 draws. No test result selects a run.

## Start q9_cfbind_g015_v2 · 2026-12-21T09:13:59Z

The 70-hour guard registered q9_cfbind_g015_v2 at 2026-12-21T09:13:57.783455+00:00 with registered training source 60d1201a00c0637f400e714d6fe42c734674bdb6. The launch revision is 60d1201a00c0637f400e714d6fe42c734674bdb6. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25, flip coefficient 0.0 and binding coefficient 0.015. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.
