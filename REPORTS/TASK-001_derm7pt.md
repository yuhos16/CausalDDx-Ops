# Derm7pt · Official release follow-up

## Source verification · 2026-12-16T04:28:29Z

The user supplied the authorized release. Access is resolved. The original ZIP had 159,200,586 bytes with SHA-256 `e1c92eeef6bc22973dce611ad42ede5d94f39000af6243911d338086550354cf`. All 2,020 files passed CRC and byte-level SHA-256 checks during extraction. All 2,013 JPEGs decoded successfully. The source archive was removed after validation. Local data stay at `/225045038/Dataset/Derm7pt`, linked from `/225045038/CausalDDx/data/Derm7pt`. The included terms allow academic research and prohibit image redistribution.

The 1,011 cases partition into 413 training, 203 validation and 395 test cases by the published row indices. All 2,022 paths resolve. Nine cases reference the same file for both views. These are paired input slots with 2,013 distinct files. The existing registered fits and evaluation splits remain fixed.

## Initial overlap check · 2026-12-16T04:28:29Z

The first nearest-neighbor check included earlier sources. Only 80 of the 299 nearest neighbors involve a Derm7pt path. This is a candidate screen, not a finding of 299 duplicates. Reconcile the masks before enabling the new manifests. Command run on CPU in the project environment with five OpenMP threads.

```text
python scripts/prepare_derm7pt.py
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/prepare_derm7pt.py", line 174, in <module>
    main()
  File "/225045038/CausalDDx/scripts/prepare_derm7pt.py", line 160, in main
    hashes = audit(list(itertools.chain.from_iterable(records.values())))
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/prepare_derm7pt.py", line 138, in audit
    raise ValueError(
ValueError: 299 possible train/holdout matches, reconcile before rebuilding
```

## Image review complete · 2026-12-16T04:47:02Z

The [registered procedure](https://github.com/yuhos16/CausalDDx/blob/c4653b92cf7dc6800ccca3da4133a05c0845f9ca/docs/DERM7PT.md) uses the actual case manifests. The original 299 flags were nearest-neighbor alarms across an overinclusive inventory. The table below enumerates pairs in each requested direction. It includes all hash candidates and independently verified geometric matches. The counts have different denominators from that alarm. This screening does not establish patient independence.

| Compared images | Identical files | Identical pixels | Hash distance ≤8 | Geometric support | Union |
|---|---:|---:|---:|---:|---:|
| Official training vs validation and test | 0 | 0 | 55 | 18 | 73 |
| Official validation vs test | 0 | 0 | 19 | 4 | 23 |
| Earlier training vs all Derm7pt | 0 | 0 | 23 | 4 | 27 |
| Earlier held-out vs all Derm7pt | 0 | 0 | 85 | 0 | 85 |

There were 3,330,011,006,077 descriptor comparisons and 10,213 candidate orientations checked at higher resolution. Of the four matches with geometric support against the earlier training set, two are test-image pairs, one involves validation and one involves training. All 1,011 recomputed checklist scores equal the published scores. The 395 official test cases include 101 melanomas and 699 positive annotations out of 2,765 checklist questions.

Retain the full official results. The separate sensitivity calculations cover 386 cases after removing possible matches to an earlier training image, 342 after the combined training and validation exclusions, and 393 after omitting the two same-file test pairs. Cases can be present on several exclusion lists. The lock SHA-256 is `46c9ba6aed5a7687dd6da1b9a492feae9fdfedc15403d4c4fd00567e5a03f189`.

## Follow-up plan

Queue the five zero-shot backbones, with a separate paired cosine protocol for DermLIP, followed by seven frozen adapters. Compare both prompt styles for diagnosis and each criterion. Run the five nested voting budgets on diagnosis for both outcome policies. Validation curves use 52 saved snapshots and the 203 official validation cases. These are retrospective checks. Probe all three already frozen Stage 1 operators with seven newly fitted training-only classifiers per backbone. These late evaluations cannot retroactively add Derm7pt to any existing training cohort. The registered SkinCon refit continues on its predeclared data.

The combined corpus at `/225045038/CausalDDx/data/corpus_derm7pt_v1` uses 341 official Derm7pt training examples and 182 validation examples after removing entire flagged cases. It also removes 25 previous training examples. Total training cases are 47,688 and validation cases are 697. No exact file, pixel, path or perceptual hash matches within distance eight remain across training and held-out sources. Three duplicate pixel groups are repeated views within single cases, with no conflicting targets. The ten held-out SkinCon concepts have zero text hits. The training SHA-256 is `c2616afad172ed30aea457ee45e3353ab4f1d805c3f09fef4eff8f01558656a1`. This describes a new input version. Training and inference results are recorded only after validation.
