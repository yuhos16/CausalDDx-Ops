# TASK-015 · Lock all four 600-step launches and verify training isolation

## Lock all four 600-step launches and verify training isolation · 2026-12-19T23:28:57Z

The paired configurations reproduce the same 19,200 ordered training prompts and initial adapters. Each uses 32 prompts per update with eight sampled responses per prompt, 600 updates and seed 2027. The held-out reader results have no role in these settings. The earlier calibration commitment is unchanged. The support-only control never loads an editor. Both new modes share one implementation, with no validation-based checkpoint selection.

| Run | Score | γ | Cited versus placebo | SFT SHA-256 | Recipe SHA-256 |
| --- | --- | ---: | ---: | ---: | ---: |
| q9_cvc_enh_v1 | support | 0.0 | True | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f |
| mg4_cvc_enh_v1 | support | 0.0 | True | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d |
| q9_sonly_v1 | support | 0.0 | False | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | a2b43d6436d739628117046cc316dea12ab26a9a80acc3391fbba71c11fa316c |
| mg4_sonly_v1 | support | 0.0 | False | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | f4b3761f7314a1a77ed6c720bd26c4c389b47552f113e3163adc0e87fa411747 |

### Verification

Use the projected training cache only for exact case and concept matches. Other claims use the same frozen SFT online. The policy replays the worker results after one update. Each checkpoint includes the pending asynchronous queue when more updates remain. A separate CPU audit reconstructs calibrated, duplicate and weighted scores, selection and placebo draws, contrasts and terminal gating from the recorded values. It also compares all four master partitions to the saved adapter.

| Training configuration | Reader tests | Full tests | Full log SHA-256 |
| --- | ---: | ---: | ---: |
| derm7pt_acl_v1 | 1514 | 1540 | 9517d0435862101457db54e451442d2a95238697ea8e6178a3255aa6998084e5 |
| derm7pt_v1 | 1513 | 1539 | 7826091fa16e515cce8998fa87732d81222db3648a91380bab7c0fe0132b8d40 |
| train_filtered_v1 | 1513 | 1539 | c927db1488d2153330bafd38bd846130074e777a3cafa623904debba9e3ef5da |
| original | 1513 | 1539 | 3ff1f869ae82d253ba0ce86620d149c356c1f016cc4a1ca18d62f166f5b2cb89 |

Reader release 87e6cfbf00bab2f2e92bb1bf64c6a8ab46a5c6e4. Policy release 1e2911a7d1812f3b196843067f83b79cdd6b3178. Launch plan fcda0c872ac822443babf9e0bf8dfcacca02f1b822dc8c45b38190cd1938d32c. Ordered draws 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Plan 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. Policy launch guard 188ff1ab0f890f4fc0de00cc07f402562c94243dc553b1ce34e5802a87e22d2c. Procedure differences were restricted to the editor-dependent components and their identifiers.

## Start q9_cvc_enh_v1 · 2026-12-19T23:29:19Z

The 70-hour guard registered q9_cvc_enh_v1 at 2026-12-19T23:29:17.197572+00:00 with registered training source 1e2911a7d1812f3b196843067f83b79cdd6b3178. The launch revision is 1e2911a7d1812f3b196843067f83b79cdd6b3178. Four asynchronous rollout workers and four ZeRO-2 policy ranks share the frozen order, SFT adapter, 600 updates and seed 2027. The registered settings use process coefficient 0.25 and flip coefficient 0.5 where enabled. Reader support. The paired intervention flag is True. The training recipe is 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f.
