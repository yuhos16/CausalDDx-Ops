# TASK-012 · Compare signed claims on exactly the same lesion and criterion

## Compare signed claims on exactly the same lesion and criterion · 2026-12-19T05:39:55Z

The original occurrence-level precision comparison shows that the models differ in how often they assert a presence. This post-hoc check uses every policy pair from the original claim audit. It asks whether support for observations also differs when both policies address the same concept on the same lesion. The primary analysis, the intervention protocols and the leaderboard remain fixed.

The unit is one of 395 lesions and one of seven checklist findings. Apply the original sealed mapping. Within each unit and policy, collapse exact repetitions of a sign. Count a positive and a negative for the same concept as a conflict with no resolvable sign. No matched claim counts as missing. Treat neither missing mentions nor conflicts as signed absences.

Retain all 2,765 opportunities, including 699 annotated presences, in a 2 by 4 by 4 frequency table per comparison. The axes are the binary annotation and each model's status among missing, absent, present and conflicting. The shared population requires exactly one resolved sign from each policy. Report atomic precision among these paired statements, sensitivity among their annotated positives and specificity among annotated negatives. Tabulate correct and incorrect disagreements and counts specific to either policy. Populations can change between contrasts.

Reuse the exact diagnosis-stratified 10,000 complete-lesion resamples from the signed occurrence audit. Calculate percentile 95% intervals, omitting intervals if fewer than two lesions contribute or any resampled denominator vanishes. No multiplicity adjustment, optimization, retuning, retries, or changes to clinical claims. The originally published test results are known and the support set is selected by both outputs. The comparisons describe signs within that set and cannot explain all differences in the pooled precision.

Program SHA-256 bfd143634679ef5d9c2b4a528f01f80a25b3a7134153a5ec50d110be756ada18

Original summary SHA-256 639aaafd94a600995786a469e546736526bd06347d8fab12370873a011e49a40

Resample SHA-256 a3002ed9af00c6179b51aec3a8326d70b7426b417ad94d74852d8578f88af3ac
