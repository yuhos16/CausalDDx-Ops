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
