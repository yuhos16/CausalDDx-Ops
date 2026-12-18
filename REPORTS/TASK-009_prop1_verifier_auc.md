# TASK-009 · Collect both signs for q9 before opening targets

## Collect both signs for q9 before opening targets · 2026-12-18T05:53:52Z

Eight workers started q9 under the 70-hour guard at 2026-12-18T05:53:50.264277+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

## Collect both signs for mg4 before opening targets · 2026-12-18T06:19:45Z

Eight workers started mg4 under the 70-hour guard at 2026-12-18T06:19:43.414116+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

The frozen Qwen collection finished with eight validated rank indexes. An additional read-only check was registered before inspecting the evaluation labels. It uses interleaved scikit-learn ROC curves for both directions, signed AUC and zero-threshold BAcc. It also independently reconstructs the three absent AUC contrasts between full V-PMI and both CVC scores by cumulative ranks on the same paired cluster draws. The review program SHA-256 is 5cf159b5c186030c727f0ca9a0d3ec6ed8b6432f8baa0d4e78f79fb1abd1c222. After adding the check, all four supported configurations passed 639 CPU tests each. Neither score collection program nor the primary statistical procedure changed.

## Seal both verifier archives and pre-existing DermLIP predictions · 2026-12-18T06:40:55Z

Reopened and sealed 160 score shards over 137,520 directed assertions across both reference families. All identity, membership, prompt, input and score digests match. The saved DermLIP prompt pairs cover 33,773 identical dermatology questions. There is no dermatology proxy score for IU-Xray. The prediction certificate SHA-256 is cbd4a9f1dd368c0875606aede59750011c300c2d9baf9d23928b2160fc981836.

| Reference | Shards | Pairs | SFT | Editor | Training fit | Gray cache |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | 80 | 34380 | 58967920ce1abdfafe8318447d5cc015dbdf78bcc113fad0d0e53f4f0b4d29dd | c0c4a7b9e5b10aeb2d1befb5680437f753fb1f963579ae4890c1241c9db901a2 | d545450cf5162793bcb63d6e37c26c0abbbddc821495de453452b8abd41531f4 | b8941c9c32785de1029f9536edaa5b20107a05223b9ad9c7e8d654a03a913cc8 |
| mg4 | 80 | 34380 | 4a82e00de8f9aef2c36d81f26586ed90a1b30e5342db81f85dba599c30389535 | ca5228bff651d9756b12a8d3e51f7e6471067464175916f7fcf6cc386d5391da | 5fae282acdb99b2df7252bb28eca6898533d8543aeae8456186e289afa9d9f40 | b89fe23930f0091dfd03b8a52e6cf7bef9cb5c69baebdd0f38255c81280efc3b |
