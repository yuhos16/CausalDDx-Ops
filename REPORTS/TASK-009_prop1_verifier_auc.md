# TASK-009 · Collect both signs for q9 before opening targets

## Collect both signs for q9 before opening targets · 2026-12-18T05:53:52Z

Eight workers started q9 under the 70-hour guard at 2026-12-18T05:53:50.264277+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

## Collect both signs for mg4 before opening targets · 2026-12-18T06:19:45Z

Eight workers started mg4 under the 70-hour guard at 2026-12-18T06:19:43.414116+00:00. They score both assertions on each of 34,380 input-only questions. Each atomic shard holds at most 512 complete pairs. Retain the two reference log probabilities for each observation and the two counterfactual directions separately. The targeted scores require no training or adaptive prompts.

The frozen Qwen collection finished with eight validated rank indexes. An additional read-only check was registered before inspecting the evaluation labels. It uses interleaved scikit-learn ROC curves for both directions, signed AUC and zero-threshold BAcc. It also independently reconstructs the three absent AUC contrasts between full V-PMI and both CVC scores by cumulative ranks on the same paired cluster draws. The review program SHA-256 is 5cf159b5c186030c727f0ca9a0d3ec6ed8b6432f8baa0d4e78f79fb1abd1c222. After adding the check, all four supported configurations passed 639 CPU tests each. Neither score collection program nor the primary statistical procedure changed.
