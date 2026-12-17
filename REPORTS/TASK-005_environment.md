# TASK-005 · Aggregate plot preflight failed in the training interpreter

## Aggregate plot preflight failed in the training interpreter · 2026-12-17T06:26:06Z

The optional aggregate panel renderer stopped in the Python 3.12 training environment, which lacks Matplotlib. MedGemma training remains active on all eight cards. The local system Python 3.10 has Matplotlib 3.9 and will run the plotting job separately.

~~~text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/plot_v4_clinical.py", line 129, in <module>
    main()
  File "/225045038/CausalDDx/scripts/plot_v4_clinical.py", line 120, in main
    import matplotlib
ModuleNotFoundError: No module named 'matplotlib'
~~~

## Restore aggregate plotting with the existing system interpreter · 2026-12-17T06:26:25Z

The aggregate-only plots now render under the installed system Python 3.10 and Matplotlib 3.9. A SHA-256 function compatible with that interpreter verifies the local summaries and rendered files. The rerun exited successfully with two PDF and two PNG files. All eight training ranks continued during plot recovery. No training package, parameter, input or score changed.

## MedGemma step 400 comparison reached a pending receipt summary · 2026-12-17T07:18:52Z

The optional MedGemma training comparison at step 400 reached its dependency before the matching receipt audit had committed the JSON file. The receipt audit has since completed. GPU training and checkpoints were unaffected. The comparison will be replayed from the same 400-step prefix.

~~~text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/audit_v4_drift.py", line 230, in <module>
    main()
  File "/225045038/CausalDDx/scripts/audit_v4_drift.py", line 209, in main
    new, b = collect(v4_run(args.tag, "cvc"), fit, data, formats, args.steps, False)
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_v4_drift.py", line 161, in collect
    report = read(BASE / "train" / f"{run}_{steps}.json")
             ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/causalddx/data/acl.py", line 47, in read
    return json.loads(path.read_text())
                      ^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/pathlib.py", line 1028, in read_text
    with self.open(mode='r', encoding=encoding, errors=errors) as f:
         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/pathlib.py", line 1014, in open
    return io.open(self, mode, buffering, encoding, errors, newline)
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
FileNotFoundError: [Errno 2] No such file or directory: '/225045038/CausalDDx/outputs/v4/train/mg4_cvc_acl_v4_400.json'
~~~

## PDF validator counted the TeX row-spacing setting · 2026-12-17T08:11:13Z

The PDF check counted the LaTeX row-spacing factor 1.08 among the 162 clinical values. The separate numeric validation therefore stopped with one extra decimal. Both models and all evaluation jobs remain unaffected.

~~~text
Traceback (most recent call last):
  File "<stdin>", line 14, in <module>
AssertionError: 163
~~~

## Checkpoint reporter exited after publishing Outcome seed 2028 · 2026-12-17T10:33:51Z

The 600-step training guard completed with exit code 0. The checkpoint and the final state were already published in d894437. The separate local progress shell reported a parse error after its last push and the enclosing wrapper exited with 5, pausing the launch of the evaluation.

~~~text
/225045038/.causalddx-local/session/v4/progress: line 25: unexpected EOF while looking for matching `''
~~~

## Resume the paired comparison from its completed adapter · 2026-12-17T10:33:57Z

The current on-disk progress script and all dependent runners pass bash syntax checks. The reporter had been edited during the run. Its earlier shell retained a stale file offset after executing the here-document. The guard has exit code zero and the published final checkpoint remains intact. Resuming directly at the 2028 first-answer evaluation without repeating training. Future edits to live runners will use atomic file replacement.

## Separate alignment totals in the seed credit appendix · 2026-12-17T16:11:06Z

All six first-answer replays and the paired seed resampling completed. An additional reporting assertion assumed every observed tag had aligned token credit. Checking the receipt counts before publishing the table.

~~~text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/v4/seeds_note.py", line 129, in <module>
    assert h["counts"]["responses"]==153600 and h["counts"]["observations"]==h["counts"]["aligned"]
AssertionError
~~~

## Reconcile one unaligned training tag before publishing the seed appendix · 2026-12-17T16:11:24Z

The 2029 run logged 263,189 observed tags and 263,188 aligned receipt scores. The 2027 and 2028 totals agree exactly within each stream. The reporting check now applies the same observed ≥ aligned invariant as scripts/audit_v4_training.py and additionally verifies equality to the summed paid entries. Both counts are printed. No reward, prediction or calibration was changed. The original seed summary is reused.

## Confirm all saved prediction prefixes after restart · 2026-12-17T18:13:21Z

The guarded nogate evaluation finished successfully. All 50,462 rows present at restart are byte-identical across 56 shard prefixes. Exactly 27,840 additional responses were appended, all to SkinCon, for 78,302 overall. The original and resumed commands are identical. We preserved both local manifests and the per-file prefix hashes to audit the two intervals without charging for the restart gap.

The expanded CPU inspection verified the exact exported adapter against the saved training module, all four ZeRO-2 partitions including optimizer steps and finite moments, all per-rank Python, NumPy, CPU and CUDA RNG records, and the queued update at step 200. It also passed at step 600. The guard now records atomic live checkpoint changes in the local resume manifest. Training uses the original 200-step cadence plus periodic and terminal saves.

## Preserve failed numerical replay before the first norisk snapshot · 2026-12-17T18:23:11Z

At update 2 the cross-device checks rejected the first attempt. The maximum paired score difference on rank 0 was 0.25. One rank had a mean token log-probability difference of 0.001097823. The outcome reference requires exact equality. No threshold or experimental parameter was changed.

The guard recorded 344.227 seconds, or 0.7649 allocated GPU-hours. One update was discarded. No restartable checkpoint or first-answer evaluation existed. A rank that outlived the launcher was identified from its job environment and redirected log, then removed before verifying all cards free. The guarded cost will be included in the resource total. The sampler also records the inter-job interval.

The archived failed guard has SHA-256 a9f47d9ae7f2b2dd261b72484ee0385c202ec311c0720d878d6b60e07b558dcc. The next 70-hour guard uses the identical argument vector, locked SFT and seed 2027 with the populated local kernel cache. Successful replay and the first saved state must be checked before treating the run as valid.
