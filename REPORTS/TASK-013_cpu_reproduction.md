# TASK-013 · Reproduce the CPU test suite in an isolated environment

## Reproduce the CPU test suite in an isolated environment · 2026-12-19T15:18:12Z

The [portable CPU kit](https://github.com/yuhos16/CausalDDx/tree/a74a78c4a9862d02828a3cd3ff40448987d193c6/docs/cpu_replay) reproduces 1,379 tests from a bare source snapshot with no local data and all 1,381 tests with the eleven registered training inputs. This follow-up to the [external audit](TASK-013_external_audit_response.md) leaves the existing study, clinical results and trained checkpoints unchanged.

### Independent replay

| Mode | Cohort | Private files | Passed | Skipped |
| --- | --- | ---: | ---: | ---: |
| source | derm7pt_acl_v1 | 0 | 1,379 | 2 |
| training | derm7pt_acl_v1 | 11 | 1,381 | 0 |
| training | derm7pt_v1 | 11 | 1,380 | 1 |
| training | original | 11 | 1,380 | 1 |
| training | train_filtered_v1 | 11 | 1,380 | 1 |

The initial 54-archive environment exposed a missing requests import in six collection paths. With the complete dependencies, an unconditional load of the registered SkinCon manifest still caused a failure in a fresh Git archive. The test now checks a permuted concept axis against an ephemeral fixture. A separate integration test retains the original registered-axis assertion. The second source-only skip is a check of all 19,200 ordered training slots. The three alternative cohorts skip only that slot check. These changes are confined to the test suite and documentation. They preserve the earlier audit and its software revision.

We downloaded 57 pinned public archives (449,111,400 bytes) and rebuilt the CPU environment offline from local files. All package versions, pip consistency, isolation and the CPU PyTorch build were verified. Each run used a fresh git archive, a separate home directory and no inherited PYTHONPATH or GPU access. We checked the training inputs before and after each replay. A second build from the extracted kit reproduced the same source-only outcome. Eight negative tests rejected modified evidence or unsafe inputs. Log digests are local to a run because elapsed times vary.

### Provenance

- Test revision d7f4a06f39ac35fb2a7057617eda35305322b65d with 526 source files. Content manifest SHA-256 5d56b775374d8b8e35c0637773f1f1eece79641cb9a5ca683e42ae492503919c.
- Instructions and reference checks at a74a78c4a9862d02828a3cd3ff40448987d193c6. Package input lock SHA-256 128acb4768b57d2c7da4c50290ddec8a57f50335c60e4c166202068afcebbee3.
- CPython 3.12.0 with PyTorch 2.10.0+cpu. Environment SHA-256 e136bba7af86845204ef455c097b44c776d19dfb84f17a96814ca2054b080bf9.
- Checks SHA-256 35d034d415e2adb8e6d46048a466c30aa001a1b02b4a7aebd1cf8a89941007b4. Standalone ZIP SHA-256 6ad0cf0287426af5d9795c98bc6720fadd4ec45f9901bebdcb169ec97bd7c3a2. The archive includes instructions, code, digests and aggregate counts. The archives of third-party packages, raw logs and private inputs remain separate.
- The CPU tests check implementation behavior. A full reproduction of the GPU study additionally requires the authorized datasets, model weights, training runtime and appropriate devices.
