# TASK-005 · Verify the training-only input path and both v3 receipt streams

## Verify the training-only input path and both v3 receipt streams · 2026-12-17T04:07:01Z

The receipt profiler verified both v3 training hashes. The environment wrapper had reset the Python path and corpus selection. Passing the environment after the guard fixed both errors. No optimizer or evaluation was started before validation.

~~~text
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/v4/probe.py", line 1, in <module>
    from audit_acl_claims import *
ModuleNotFoundError: No module named 'audit_acl_claims'
Traceback (most recent call last):
  File "/225045038/.causalddx-local/session/v4/probe.py", line 3, in <module>
    data=indices()
         ^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_acl_claims.py", line 96, in indices
    original, ann = truth_rows()
                    ^^^^^^^^^^^^
  File "/225045038/CausalDDx/scripts/audit_cvc_signal.py", line 44, in truth_rows
    assert len(rows) == 56351
AssertionError
~~~
