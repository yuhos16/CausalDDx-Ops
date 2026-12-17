# TASK-004 · Lock paired illustration protocol and verify 3,767 reconstructed requests

## Lock paired illustration protocol and verify 3,767 reconstructed requests · 2026-12-16T07:38:01Z

The Qwen tokenizer and native image processor recovered the literal prompt hashes and expanded lengths of all 395 diagnosis, 2,765 checklist and 607 IU-Xray structured prompts. Both image views were retained. A sample of 29 gray references reproduced the native visual grid. All 280 tests passed for each of four cohort settings. The protocol is fixed before any generation with the new SFT or CVC checkpoint.

The [selection rules](https://github.com/yuhos16/CausalDDx/blob/52c22ac/docs/ACL_EXAMPLES.md) require a held-constant prompt, a target edit and an equally directed edit of another finding. Separate free trace generation from a direct label comparison. The blind sweep derives polarity from model answers only. An isolated CPU step joins labels, counts every exclusion and looks for a coherent original decision and an unchanged control. Selected examples must replay at a controlled batch size. The signed local map compares presence and absence logits after a one-patch replacement. Concept attention is shown separately. No images, individual cases, labels, model files or generated traces accompany this report.

This is a protocol and input verification milestone. There are no claimable clinical flips until the matched CVC endpoint and illustrative sweeps finish.


Verified local step 1400 at `/225045038/CausalDDx/checkpoints/q9_sft_acl_v1/step_0001400`.

## Verify every registered numerical result and round-trip aggregate figures · 2026-12-17T02:47:58Z

The final numerical audit passed on the calibrated matrix. It reconciled 340 new rows with 760 prediction shards and 961,122 predictions. It separately checked 67,546 edited readouts, 35,680 verified draws and three direct retries. These are overlapping stages, not independent sample counts. First structured answers remain the primary clinical comparison. Only three of 430,661 were unparsed.

The four [aggregate panels](TASK-004_plot_data.md) were rebuilt from both Git checkouts with the original model and data inputs excluded. All four PNG hashes matched the exported figures byte for byte. Each of the 348 printed decimal values in the ten compiled tables matched its LaTeX source in order. The report preview rechecked the FEEDBACK 003 revision, CVC reference digests, adapters and matched plan.

Local table files are /225045038/CausalDDx/outputs/acl_paper/acl_tables.tex and /225045038/CausalDDx/outputs/acl_paper/acl_manuscript.pdf. Their hashes are 04d903b9460eace980b8ea1e6aa3316a93f39466c0a879469ee3d21c9cd18167 and 68814b643025c5baf6a2a2cd179b590e9fa7c27be250196720ad3e4f599e8402. The ledger digest is c20eef76da55e8a042470c73c645b9819897435bfac6b344b12ad8538fd3dacf. The independent count summary is 00252dd071afb370255c8cc24e1c82e79f197cea44dca13c4e1967bb92069577. The Qwen controlled illustration sweep is the current GPU stage. The engine-matched VGRefine check follows without replacing any registered clinical row.

## Reproduce controlled qualitative flips and verify local Fig. 4 · 2026-12-17T02:53:13Z

The blind sweep evaluated all eligible controls before the independent label join. Both selected illustrations reproduced in a batch of three. The masks and original images stay on the host.

| Dataset | Cases or prompts | Requests | Off-axis | No polarity | Eligible | Coherent original | Greedy flip | Direct flip | Both with finding | Candidate cases or prompts |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | 395 | 2765 | 0 | 0 | 2765 | 1323 | 31 | 39 | 9 | 40 |
| IU-Xray | 607 | 607 | 24 | 0 | 583 | 570 | 278 | 270 | 270 | 278 |

The two flip columns count matched cases or prompts with correct original answers, coherent direction, a target change and a stable control. These columns overlap. The stricter column requires both outcomes and the requested finding polarity change under the finding question. Derm7pt contributes seven requests per lesion. Each of the 607 IU-Xray requests corresponds to one explicitly labeled finding. Multiple chest queries can refer to the same study.

| Dataset | Free flip replayed | Direct flip replayed | Finding flip replayed | Patches | Unchanged decisions out of three |
| --- | ---: | ---: | ---: | ---: | ---: |
| Derm7pt | yes | yes | yes | 768 | 3 |
| IU-Xray | yes | yes | yes | 528 | 3 |

The three comparisons are the full generated response, the direct diagnosis branch and the direct finding branch. For IU-Xray the two direct measures use the identical binary question. A direct decision uses the allowed first tokens in the answer vocabulary. A direct-only flip does not establish a change in free generation. The signed visual maps measure log-odds changes after a gray reference replaces one projected patch. The attention weights are shown independently.

This is post-hoc selection. It does not demonstrate a causal effect on patients. The [method and reproducibility commands](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_EXAMPLES.md) describe the selection order and interventions.

Local Fig. 4 PDF SHA-256 is 2cbad277f4d836a5fdd87601c2e050caf8977276f612abb43f50760ab89c4ca7. Local PNG SHA-256 is a362e8f7c6d4004527195d66d1abff702aa30875f8e9bcf28b055bc3a585debb. Files stay in /225045038/CausalDDx/outputs/acl_paper/private. No individual case records are included in Git.

Verified local step 600 at `/225045038/CausalDDx/checkpoints/q9_cvc_acl_v3/step_0000600`.

## Fix the alternative-axis check for the two existing illustrations · 2026-12-17T03:03:19Z

The selected lesion and chest illustrations, model parameters, prompts and primary tables are fixed. The first comparison used the next concept alphabetically. A post-hoc check will replace that concept with every alternative under the same direction. Evaluate all 2,765 eligible lesion requests and 583 eligible radiographic requests. Keep the 1,323 and 570 previously coherent requests in their original denominators. Report the target flip minus the mean over other axes and count flips where every other axis preserves the original. No example will be changed after this check.

The [analysis plan](https://github.com/yuhos16/CausalDDx/blob/main/docs/ACL_EXAMPLES.md#sensitivity-to-the-choice-of-control) includes paired intervals and the original-versus-replay comparison. The supplementary experiment follows the matched engine check.

## Stop the supplementary control sweep at its first response unpacking error · 2026-12-17T03:09:14Z

The additional full control sweep failed in the first batch while consuming a generation record. No accepted result has changed. The completed single-control examples and VGRefine comparison remain intact.

~~~text
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 372, in <module>
    main()
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 357, in main
    execute(root, meta, models, domain, rank)
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 196, in execute
    answers = classify(models, group, domain)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 101, in classify
    free = [extract(domain, text, "structured") for text, _ in outputs]
                                                    ^^^^^^^
ValueError: too many values to unpack (expected 2)
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 372, in <module>
    main()
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 357, in main
    execute(root, meta, models, domain, rank)
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 196, in execute
    answers = classify(models, group, domain)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 101, in classify
    free = [extract(domain, text, "structured") for text, _ in outputs]
                                                    ^^^^^^^
ValueError: too many values to unpack (expected 2)
Traceback (most recent call last):
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 372, in <module>
    main()
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/utils/_contextlib.py", line 124, in decorate_context
    return func(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 357, in main
    execute(root, meta, models, domain, rank)
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 196, in execute
    answers = classify(models, group, domain)
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_controls.py", line 101, in classify
    free = [extract(domain, text, "structured") for text, _ in outputs]
                                                    ^^^^^^^
ValueError: too many values to unpack (expected 2)
W1217 03:06:52.051000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541851 closing signal SIGTERM
W1217 03:06:52.052000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541852 closing signal SIGTERM
W1217 03:06:52.053000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541853 closing signal SIGTERM
W1217 03:06:52.054000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541854 closing signal SIGTERM
W1217 03:06:52.054000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541855 closing signal SIGTERM
W1217 03:06:52.054000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541856 closing signal SIGTERM
W1217 03:06:52.055000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:1010] Sending process 541857 closing signal SIGTERM
E1217 03:06:55.838000 541845 site-packages/torch/distributed/elastic/multiprocessing/api.py:984] failed (exitcode: 1) local_rank: 0 (pid: 541850) of binary: /225045038/miniconda3/envs/verl/bin/python3.12
Traceback (most recent call last):
  File "/225045038/miniconda3/envs/verl/bin/torchrun", line 6, in <module>
    sys.exit(main())
             ^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/elastic/multiprocessing/errors/__init__.py", line 362, in wrapper
    return f(*args, **kwargs)
           ^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 991, in main
    run(args)
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/run.py", line 982, in run
    elastic_launch(
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 170, in __call__
    return launch_agent(self._config, self._entrypoint, list(args))
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/225045038/miniconda3/envs/verl/lib/python3.12/site-packages/torch/distributed/launcher/api.py", line 317, in launch_agent
    raise ChildFailedError(
torch.distributed.elastic.multiprocessing.errors.ChildFailedError:
============================================================
scripts/audit_acl_controls.py FAILED
------------------------------------------------------------
Failures:
[1]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 1 (local_rank: 1)
  exitcode  : -15 (pid: 541851)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541851
[2]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 2 (local_rank: 2)
  exitcode  : -15 (pid: 541852)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541852
[3]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 3 (local_rank: 3)
  exitcode  : -15 (pid: 541853)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541853
[4]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 4 (local_rank: 4)
  exitcode  : -15 (pid: 541854)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541854
[5]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 5 (local_rank: 5)
  exitcode  : 1 (pid: 541855)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
[6]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 6 (local_rank: 6)
  exitcode  : -15 (pid: 541856)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541856
[7]:
  time      : 2026-12-17_03:06:55
  host      : ab9ll68fkp0m0-0
  rank      : 7 (local_rank: 7)
  exitcode  : -15 (pid: 541857)
  error_file: <N/A>
  traceback : Signal 15 (SIGTERM) received by PID 541857
------------------------------------------------------------
Root Cause (first observed failure):
[0]:
  time      : 2026-12-17_03:06:52
  host      : ab9ll68fkp0m0-0
  rank      : 0 (local_rank: 0)
  exitcode  : 1 (pid: 541850)
  error_file: <N/A>
  traceback : To enable traceback see: https://pytorch.org/docs/stable/elastic/errors.html
============================================================
~~~

## Retry the supplementary comparison with three-field generation records · 2026-12-17T03:16:21Z

The generator returns text, finish reason and length. The supplement now reads all three fields. The original run wrote zero complete groups on any rank. The four targeted regression tests passed for each of four cohorts, including a full structured mock generation. Retrying the same experiment on all eight cards with unchanged selection hashes.

## Check the recovered panel generation on all eight ranks · 2026-12-17T03:23:32Z

The repaired all-axis comparison has written 245 complete lesion panels across all eight ranks. The first invocation failed before writing any complete panel. Its original log is retained. The updated full suite passes 374 tests in each of four configurations. The engine control and all matched training and clinical endpoints are complete. The remaining work is the control comparison and final freeze.
