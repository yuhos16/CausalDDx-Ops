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

## Confirm exact norisk replay and measure live GPU utilization · 2026-12-17T18:48:59Z

The norisk retry passed the original replay checks on all four pairs. Both maximum reference error and paired verifier error were zero at update 2. An independent CPU check verified 256 adapter tensors, four optimizer partitions, four RNG archives and all four queues at step 3. Through step 116 all three comparators have identical prompt sequences, SFT weights, schedule and seed. The risk term alone is disabled. 29,696 of 29,696 training responses parsed successfully.

| Interval | Seconds | GPU h | Coverage % | Mean % | GPU 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Nogate evaluation, two intervals | 1028.23 | 2.2850 | 100.00 | 65.11 | 64.5 | 65.5 | 65.8 | 65.3 | 65.5 | 65.1 | 64.0 | 65.2 |
| Discarded norisk attempt | 344.23 | 0.7649 | 100.00 | 16.68 | 23.3 | 23.8 | 22.2 | 24.8 | 9.6 | 9.0 | 14.5 | 6.2 |
| Norisk retry through update 116 | 1494.06 | 3.3201 | 100.00 | 73.26 | 69.8 | 69.9 | 68.8 | 70.3 | 75.5 | 77.2 | 77.8 | 76.8 |
| Subset after first saved state | 1167.00 | 2.5933 | 100.00 | 87.72 | 81.1 | 81.1 | 80.7 | 81.0 | 93.1 | 95.0 | 95.1 | 94.8 |

The subset is nested inside the retry. The values are provisional, with the endpoint clipped to the training timestamp in UTC. The final accounting will use nonoverlapping full-guard intervals. The monitor launcher returned 143 while its two child samplers kept recording. Archived the original manifest, marked the monitor interruption and moved sampling to a separate guarded session. The 1 s series ends the earlier segment at 18:48:20.287 and starts the next at 18:48:22.346 UTC. The training guard stayed live throughout. The 116-step prefix has SHA-256 6f343490265e4e50a256c78c78400f2d1733cb2036c8829bf38d8287e30461eb. The last durable step remains the value from the checkpoint publisher.

## Reproduce the six locked training streams and verify split provenance · 2026-12-17T19:12:56Z

All 56,351 training prompts map to their original 47,688 source records with the same dataset and ordered image paths. The 697 development records match the sealed parent fold. We found no shared question IDs, case IDs or normalized image paths across these two folds. Patient-level independence remains unverified.

After excluding 279 source cases from the earlier candidate pool, the locked training and development folds have 48,496 and 1,066 distinct normalized paths. This check used only the parent and ACL training and validation manifests, the corresponding data and caches, and training histories. It does not address near-duplicate images or patient linkage. See [dataset inventory](../INVENTORY/DATASETS.md) for the separate image checks and exclusions. Both model caches match their own source fold in order.

A fresh reconstruction of the 600-step schedule exactly reproduced the locked file. Each update draws 32 distinct training cases. The 19,200 draws cover 16,731 distinct prompts and 12,194 distinct cases. Repeated exposure across updates is intentional. The four policy ranks and eight continuations per prompt yield 153,600 responses per run. The reconstructed per-update hashes match all six archived seed 2027 histories for Outcome, v3 and v4 on Qwen and MedGemma.

| Source | Draws | Percent of prompts |
| --- | ---: | ---: |
| Derm1M | 9600 | 50.00 |
| Derm7pt | 4800 | 25.00 |
| IU-Xray | 1200 | 6.25 |
| SkinCon | 3600 | 18.75 |

The schedule hash is 4ed2dc7e91af8aafc720fa7fe9d72739a43b0e9e1471de5fb7639fa7256e50be. The complete prompt order hash is 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Local source audit SHA-256 9ec9faa17453ee90cf5a03712d4d972b977411536212fd4903c29f75fda62003.

We separately verified the previous 793 leaderboard rows, the two historical prefixes, seven archived final adapters and 1,075,200 training responses across completed v4 runs. There were no invalid structured first answers among the 274,057 clinical questions in these seven runs. The eighth run remains in progress. At step 200 its adapter, all four optimizer, RNG and pending queue shards, and prompt prefix were verified. The first-answer ledger is unchanged until its clinical evaluation.

## Check development image identity against the evaluation inputs · 2026-12-17T19:44:25Z

The 697 development questions used to fit voting weights refer to 1,066 distinct images. None share a path, file digest or decoded pixel digest with the 23,863 evaluation inputs screened. Of 780 candidate image pairs, 26 met the geometric support rule. This separate development check used no held-out answer labels. No model, threshold, voting weight or evaluation row was changed in this retrospective audit. The original split alone does not justify an unqualified leakage-free claim.

| Input source | Evaluation images | Min. distance | Dev images ≤8 | Hash pairs | Local pairs | Unique pairs | Orientations | Supported pairs | Supported dev images |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| DDI | 656 | 10 | 0 | 0 | 25 | 25 | 35 | 0 | 0 |
| Derm7pt | 788 | 10 | 0 | 0 | 364 | 364 | 494 | 1 | 1 |
| Fitzpatrick17k | 3000 | 10 | 0 | 0 | 60 | 60 | 64 | 20 | 18 |
| IU-Xray | 676 | 4 | 72 | 123 | 18 | 141 | 264 | 0 | 0 |
| MedThinkVQA | 5845 | 6 | 6 | 6 | 6 | 12 | 21 | 0 | 0 |
| SkinCon | 646 | 12 | 0 | 0 | 14 | 14 | 16 | 5 | 4 |
| VGMED_Box | 12252 | 6 | 69 | 162 | 2 | 164 | 326 | 0 | 0 |

Distances are Hamming distances on 64-bit perceptual hashes. Columns count images or pairs, never patients. The checklist and diagnosis prompts use the same Derm7pt images. The MedThinkVQA inventory includes every image in the indexed input collection. VGMED_Box and Fitzpatrick17k are additional source inventories. The six MedThinkVQA hash candidates all involved IU-Xray development views. None of the 291 hash candidates across sources had geometric support when checked in their original and mirrored orientations.

An independent search compared 200,328 query descriptors from original and reflected development images against 2,425,791 evaluation descriptors. We reused the thresholds of the prior [Derm7pt screen](TASK-001_derm7pt.md). Each query location voted for its closest image when RootSIFT similarity reached 0.85. Five votes on one orientation triggered a full check. All hash pairs at distance eight or less went to this check regardless of votes. We took the union before counting. The geometric check required at least eight mutually matched inliers covering at least 5% of one image. Two CPU replays agreed on the complete candidate geometry digest.

The geometry flags involve Derm7pt (1 pair), SkinCon (5 pairs) and the separate Fitzpatrick17k inventory (20 pairs). The development image sets can overlap across panels. The additional search queries from development to evaluation. The previous Derm7pt validation check used the reverse direction and a different reference pool. Nearest-feature voting is directional. The unchanged historical record and this additional result can coexist.

Before using any new development labels for selection, apply the existing [whole-case exclusion rule](https://github.com/yuhos16/CausalDDx/blob/97ebcf0/docs/DERM7PT.md) to the union of hash and geometric flags over all seven input inventories, including images reached through either view. Retain the official evaluation cases. Recheck the frozen starting-point decision and earlier development voting rules without the flagged development cases. This procedure uses only image identity and fixed similarity criteria to construct the exclusion set.

One development image and 15 evaluation images had no local descriptors. All were covered by the file, pixel and perceptual checks. The feature search uses a finite number of locations per image and a single closest match per query location. Neither this screen nor the earlier training split audit can verify patient independence.

The local aggregate `outputs/acl_audits/dev_image_screen.json` has SHA-256 c998c03b6fe646d5f2eb30d3196a6ad541074f195136ba1e93b78073bcd126bd. The complete ordered geometry digest is a767e464de70c5865692c84ae055473469d64e633bb60df3b4faec854e096a0d. The frozen development SHA-256 is fa441d1491b7624909fb568425778ca69a0929ffaa023283d06c1fdcc55087ee. The replay script digest is c62a69c5c2c884bb2430e552d22a092a245786a4d2ce038bdca2d6fb6a1f83d1.

## Verify every retained v4 training snapshot and archive the digests · 2026-12-17T20:07:30Z

All eight v4 training runs have complete local states at updates 3, 200, 400 and 600, with additional time-based snapshots. We reopened 50 snapshots containing 818 files and 56,170,366,363 bytes. All 200 optimizer partitions, 200 RNG archives and 168 pending rank queues passed inspection.

| Run | Stored updates | Files | GB | Step 600 snapshot SHA-256 |
| --- | --- | ---: | ---: | ---: |
| mg4_cvc_acl_v4 | 3, 178, 200, 386, 400, 598, 600 | 115 | 16.083 | 4db9c519ae35c3156d8f30d2df47a75266229ec632f18333bc69e76954220fc0 |
| q9_cvc_acl_v4 | 3, 173, 200, 386, 400, 594, 600 | 115 | 6.526 | a1405d0acf049934fdd5d0e4e70a6d5b67b5c9e0c80120332895e1af5e71028b |
| q9_cvc_acl_v4_s2028 | 3, 172, 200, 384, 400, 596, 600 | 115 | 6.526 | e601caa92a6f191f2697bb7a91e7cfd283ab319cc7f6a8474ce7cff246282426 |
| q9_cvc_acl_v4_s2029 | 3, 171, 200, 385, 400, 597, 600 | 115 | 6.526 | 5fdf105bef34917189ff9665c1a76d4c399fe2294419038af38564fc61973d49 |
| q9_cvc_nogate_acl_v4 | 3, 186, 200, 392, 400, 598, 600 | 115 | 6.526 | ba5cb507a98214946a18a42e31f701ac86677b358ffcc307998759bd21eb50fd |
| q9_cvc_norisk_acl_v4 | 3, 171, 200, 384, 400, 588, 600 | 115 | 6.526 | 9539fbc3b1564f3f19877d4e18b64b1ff27480d6896677b559868ea3562c4120 |
| q9_outcome_acl_v4_s2028 | 3, 200, 400, 600 | 64 | 3.729 | ac4e663ddf5da18394414ba5d0ff2d796ca517ad8e6e5cc0adba3d6b3d1e4cf7 |
| q9_outcome_acl_v4_s2029 | 3, 200, 400, 600 | 64 | 3.729 | b003827e0c58d87753e5259bc55c1d48df5b65c9f93e8e2cd6bf13167d5a19e2 |

We checked Torch archive CRCs, optimizer group lengths and padding, Adam steps and moments, independent RNG state, live queue metadata and every exported adapter tensor against its trainer copy. The full snapshot digest covers relative filenames, lengths and SHA-256 digests. Terminal updates have no pending queue. These are read-only integrity checks. They do not exercise a full process restart on each stored policy. Digests computed retrospectively for the older snapshots establish a reference for future comparisons.

The local inventory `outputs/v4/checkpoint_inventory.json` has SHA-256 0d9303bba3454737db8304f912dd5e0ea365bc91ef8af10cd4c84f884ae2b707. The inspector digest is b72950b8b7549827b8ffea21a6cb9322a78ed569c54f359225c86b8a059ca80e. No model or checkpoint files were committed.
