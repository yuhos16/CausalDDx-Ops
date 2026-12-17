# TASK-005 · Balanced CVC and test-time verification

## Start · 2026-12-17T04:00:30Z

The executor has read Feedback 004 and Task 005 at 2dc481b. The first step replays only the training receipts of q9_cvc_acl_v3 and mg4_cvc_acl_v3. We will verify the error means, rewarded error rates and true polarity balance before full training. Deduplication is within one response by normalized concept, even if polarity changes. Both frozen editors and all existing arms, previous rows and examples stay intact. The next stages are matched CVC v4 training, clinical and trace checks, development-only TTS calibration and the requested seed comparisons. The archived 2027 Outcome run supplies the first seed. No published result is replaced.

## Verify the training-only input path and both v3 receipt streams · 2026-12-17T04:07:01Z

The receipt profiler verified both v3 training hashes. The environment wrapper had reset the Python path and corpus selection. Passing the environment after the guard fixed both errors. No optimizer or evaluation was started before validation. [Details](TASK-005_v4_calibration.md).

## Pass both polarity gates on the two v3 training streams · 2026-12-17T04:12:06Z

Both backbones passed. Under the actual repeated-concept penalty, truthful present and absent means were +0.39983 and +0.40015 for Qwen and +0.28474 and +0.27122 for MedGemma. The ground truth comes only from the 56,351-prompt training split. All 4,800 rank receipts matched their archived hashes and training orders. No clinical evaluation or development scores entered the fit. [Details](TASK-005_v4_calibration.md).
