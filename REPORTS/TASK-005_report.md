# TASK-005 · Balanced CVC and test-time verification

## Start · 2026-12-17T04:00:30Z

The executor has read Feedback 004 and Task 005 at 2dc481b. The first step replays only the training receipts of q9_cvc_acl_v3 and mg4_cvc_acl_v3. We will verify the error means, rewarded error rates and true polarity balance before full training. Deduplication is within one response by normalized concept, even if polarity changes. Both frozen editors and all existing arms, previous rows and examples stay intact. The next stages are matched CVC v4 training, clinical and trace checks, development-only TTS calibration and the requested seed comparisons. The archived 2027 Outcome run supplies the first seed. No published result is replaced.

## Verify the training-only input path and both v3 receipt streams · 2026-12-17T04:07:01Z

The receipt profiler verified both v3 training hashes. The environment wrapper had reset the Python path and corpus selection. Passing the environment after the guard fixed both errors. No optimizer or evaluation was started before validation. [Details](TASK-005_v4_calibration.md).
