# TASK-012 · Mechanism and generalization

## Frozen intervention design · 2026-12-19T04:56:09Z

The [paired observation study](TASK-012_faithfulness_audit.md) starts with two frozen model families and six locked policies per family. Its separate CPU claim replay spans 18 policies and 20 paired contrasts. It preserves all 1366 earlier ledger rows and the initial paper package. Next come the global steering control, three generalist zero-shot references, inference controls and non-dermatology checks. No new RL backbone or reward tuning is authorized. Historical ledger SHA-256 5a2e720e1b0c6f5fe4f60f4cf437f055ed9d2b736515b8105ff9d4c75222e120.

## Collect text interventions · 2026-12-19T04:56:23Z

Eight ranks started at 2026-12-19T04:56:21.492559+00:00. The observation test measures sensitivity to polarity changes under matched wording and saves a separate continuation with the original observation tags. All interventions share their original image and question. No Stage 1 operator is loaded. [Details](TASK-012_faithfulness_audit.md).

## Collect visual interventions · 2026-12-19T05:02:18Z

Eight ranks started at 2026-12-19T05:02:16.746094+00:00. The text-only edits are sealed under SHA-256 f0d42d2a31dca7ffe189ce4421bd40227b60d752033b45bd1a90bdf14ce4da9c. The second path measures changes to the answer after edits to the visual input. It uses the original question with no generated rationale. Eligibility has no access to clinical targets. [Details](TASK-012_faithfulness_audit.md).

## Compare polarity inversion and visual edits and audit signed factual claims · 2026-12-19T05:08:33Z

Both intervention paths cover twelve fixed policies with 395 source cases per policy. All 4,740 source decisions were checked against the original scoring archive. The two seals cover 192 independent files. A separate 18-policy replay covers 7,110 structured first answers with the same phrase-matching rule. The ledger adds only the twelve clinical continuations using the original observation tags. The changes under intervention have no corresponding new patient labels. [Details](TASK-012_faithfulness_audit.md).

## Match the realized visual perturbation on training cases · 2026-12-19T05:08:53Z

The global linear control adds the same vector to every projected visual token. Its direction is the unit vector from the average negative training representation to the average positive one. Each image contributes its mean token vector once. Check all 341 paired Derm7pt and 1,968 SkinCon training IDs against the locked training corpus. Seven checklist and 38 seen SkinCon findings use the full explicit annotations on those training IDs, matching the original editor. [Details](TASK-012_stage1_vs_linear_steering.md).

## Lock global amplitudes before the paired audit · 2026-12-19T05:10:33Z

All 110 concept amplitudes were set on training representations. The ratio is realized linear RMS divided by realized FiLM RMS on the same training examples. It can differ from one after rounding. Both models keep their exact gallery and frozen classifier identities. Calibration SHA-256 a5d657b498d4ec2ae7ab86b0d258081225ff996fd170bfaff2ea821a782283b1. [Details](TASK-012_stage1_vs_linear_steering.md).

## Check forced-answer recovery, edit size and agreement on visual instructions · 2026-12-19T05:11:35Z

After seeing the primary tables, we identified two limits on interpretation. At 600 updates the wording-matched forced answer reproduced the original diagnosis on 87.09% of valid original Qwen answers and 37.72% of MedGemma answers. Across the two policies, 411 of 413 case-policy pairs with two concordant starting annotations involved injection of an absent finding. The same case may count in both policies. Changes in the model answer do not, by themselves, validate its explanation. [Details](TASK-012_faithfulness_audit.md).

## Recover all primary effects from disjoint intervention groups · 2026-12-19T05:15:05Z

A read-only CPU replay of the existing predictions recovered every original count and unrounded effect from its disjoint cells. It covers all 12 policies, all 12 visual contrasts and 132 cells. It does not change the earlier tables or ledger. These exploratory results follow the primary results. The percentages use the original reference diagnosis throughout. [Details](TASK-012_faithfulness_audit.md).

## Hold the visual inputs fixed across recipients of each instruction · 2026-12-19T05:16:01Z

The existing audit found little natural overlap in visual instructions. Among 600-update policies with both original answers correct, Qwen CausalDDx and Outcome used the same cited concept, uncited concept and direction in 0 of 290 cases. MedGemma shared these choices in 7 of 260. A diagonal comparison therefore mixes what the policy cites with its response to an edit. Both the primary results and this limitation were known before the following supplemental design. [Details](TASK-012_faithfulness_audit.md).

## Lock all reciprocal assignments before scoring · 2026-12-19T05:21:41Z

The 36 assignments are locked. Each of the 12 sources supplies a within-policy replay. The 24 additional assignments reuse those same physical inputs for the other policies in the original comparisons. The intervention command for a case comes from the source policy only. The decoder receives the same question and no generated observation prefix. There are 14,220 case slots before applying the original eligibility flags. [Details](TASK-012_faithfulness_audit.md).

## Compare signed claims on exactly the same lesion and criterion · 2026-12-19T05:39:55Z

The original occurrence-level precision comparison shows that the models differ in how often they assert a presence. This post-hoc check uses every policy pair from the original claim audit. It asks whether support for observations also differs when both policies address the same concept on the same lesion. The primary analysis, the intervention protocols and the leaderboard remain fixed. [Details](TASK-012_shared_claims.md).

## Reconcile all shared and omitted checklist opportunities · 2026-12-19T05:40:15Z

All 20 comparisons were recomputed on shared lesion and criterion pairs. The tables retain the sign and outcome of every disagreement, separate annotated positives and negatives, and show both sides of the coverage change. A high precision among a policy's chosen claims can coexist with lower sensitivity on findings addressed by both policies. This analysis does not change the primary support rule. [Details](TASK-012_shared_claims.md).

## Audit the spatial and linear edits with common readouts · 2026-12-19T05:47:30Z

Both policies use identical test features, sign choices, readout coefficients, prompt templates, verbalizers and cyclic alternative concepts. The comparison covers 33,773 checklist and SkinCon queries per backbone. Both directions were sealed before opening the labels. The separately frozen decoder was queried for the unedited input and four edit conditions in each direction. These are interventions on model representations with no patient outcome interpretation. [Details](TASK-012_stage1_vs_linear_steering.md).

## Score identical visual tensors with the assigned decoders · 2026-12-19T05:47:48Z

Eight ranks started at 2026-12-19T05:47:43.951095+00:00. Each worker checks the input hash both before and after every receiving adapter. Completed receipts are immutable and incomplete ranks can replay the original assignment. [Details](TASK-012_faithfulness_audit.md).

## Audit eight-card utilization through 2026-12-19T05:56Z · 2026-12-19T05:56:31Z

On all eight cards the latest time-weighted hour spans 77.06–80.29% utilization. The longest sampled interval continuously below 70% on any card was 244.49 s. The lowest complete rolling hour since TASK-012 monitoring began was 76.79%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 0.00 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-012_gpu.md).

## Check clinical editor counts and paired intervals from each rank · 2026-12-19T05:59:23Z

A second implementation directly counted the polarity and peer events from the 32 sealed clinical readout shards. Across 67,546 target queries, all paired event totals agreed. The maximum difference across 208 rate contrasts and their 416 interval endpoints was 1.11e-16. This includes the original and exclusion-sensitive cohorts on both model families. [Details](TASK-012_stage1_vs_linear_steering.md).

## Cross the same unedited, cited and placebo tensors with both decoders · 2026-12-19T06:04:02Z

The eight workers completed all 288 shards. Of 14,220 source, decoder and case combinations, 14,139 were eligible and yielded three answers each. All recipients of a source shared verified BF16 tensor contents, input tokens, sequence lengths, case order and batch boundaries. The new seal preceded the target join. Earlier clinical results were already known. The study leaves the primary tables and leaderboard unchanged. [Details](TASK-012_faithfulness_audit.md).

## Validate three local medical references · 2026-12-19T06:04:49Z

The compatibility audit checked the three specified local model paths. 1 of three passed structural and native input checks. Each eligible reference must also render all views and generate successfully before any result is admitted. A failed or partial run cannot stand in for a clinical score. No reference received an adapter or a clinical calibration pass. [Details](TASK-012_horizontal_and_ood.md).

## Start Lingshu-7B zero-shot evaluation · 2026-12-19T06:05:03Z

Eight workers use the original clinical questions and both fixed prompt styles. No labels enter the inference process. Each worker runs synthetic one-view and two-view checks before opening the evaluation input manifests. Model manifest digest e7bf49cb87fd3f280f307ad8284ebf9570c841fbb0d25ec0ad4b7d88824c0b56. [Details](TASK-012_horizontal_and_ood.md).

## Confirm the 600-step budget and queue the next study · 2026-12-19T06:10:27Z

We read [the new feedback](../FEEDBACK/013_lock_600step_audit_t011_t012_and_dispatch_t013.md) and [the next assignment](../TASKS/013_steplabel_control_mg4_ablations_sensitivity_and_paper_v2.md). The locked method remains CausalDDx on two families at 600 updates with standard CVC-TTS at temperature 0.8. Longer horizons and the label-prior inference comparison remain analyses. Historical test results were visible to the controller. No additional model selection, weight calibration or training seed is planned.

Lingshu is running across eight devices. The two documented reference incompatibilities remain explicit. We will finish decoding and external comparisons and reconcile the ledger before starting the queued training runs. CPU preparation can proceed in parallel. We will keep the shared-claim, free-answer recovery and fixed-input intervention checks alongside marginal effects. Outcome-GRPO at the zero process weight is a reference with multiple components absent. It cannot by itself isolate the effect of changing a single scalar. The two new weights remain prespecified robustness tests regardless of their results.

## Queue the evaluation-only cross-specialty comparison · 2026-12-19T06:22:08Z

We read [the new guidance](../FEEDBACK/014_dispatch_task014_cross_department_benchmarks.md) and [the expanded evaluation](../TASKS/014_cross_department_medical_benchmarks.md). The order remains the current comparisons, the seven matched training runs and consolidated export, then cross-specialty inference. The five additional sources will receive separate eligibility checks, identical reference isolation and clustered paired contrasts. Any access or schema failure will be retained with its diagnostic and excluded from the scored matrix. The later draft will leave the consolidated tables intact.

CPU preflight recovered the exact 19,200 ordered training slots, 56,351 prompt mappings and 78,012 explicit binary annotations. The source files give 341 paired cases with seven labels, 1,968 SkinCon cases with 38 seen labels and 469 chest studies with 841 explicit labels. The supervised step control will have no development loader or editor. Its requested contradiction flag uses any explicitly incorrect signed finding, including a contradiction on a repeated mention. It applies the same sigmoid to positive outcome advantages. The locked visual model uses mean step support. We will replay both trigger decisions on the supervised traces and quantify their differences. No training has started in the queued tasks.

## Score Lingshu-7B on the seven fixed clinical tasks · 2026-12-19T06:23:30Z

The 56 output shards contain 78,302 first responses. Unparsed totals are 966 of 39,151 structured answers and 12 of 39,151 raw answers. The 207 dark skin tone DDI cases overlap the overall DDI sample. The subset is excluded from these totals. Unparsed responses count as errors. We report all fixed endpoints, including any above the format review threshold. [Details](TASK-012_horizontal_and_ood.md).

## Freeze blank-view contrasts and the matched MedGemma head protocol · 2026-12-19T06:23:55Z

Four frozen SFT or Outcome adapters will each use one strength from 0.5 and 1.0. The selection criterion is mean domain accuracy on the 573 screened development items with ties favoring 0.5. Count all unparsed decisions as errors. Clinical test answers and sample scores play no role. Both initial policies use step 2,643. Both Outcome policies use step 600. The seven-panel MedGemma attention baseline uses only the SFT weights. [Details](TASK-012_horizontal_and_ood.md).

## Collect dev decoding responses for q9_sft · 2026-12-19T06:24:10Z

Eight ranks started at 2026-12-19T06:24:08.725298+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Collect dev decoding responses for q9_outcome · 2026-12-19T06:25:48Z

Eight ranks started at 2026-12-19T06:25:46.567466+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Collect dev decoding responses for mg4_sft · 2026-12-19T06:27:11Z

Eight ranks started at 2026-12-19T06:27:09.595604+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Collect dev decoding responses for mg4_outcome · 2026-12-19T06:28:32Z

Eight ranks started at 2026-12-19T06:28:29.970369+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Lock four development strengths and the COCO head ranking · 2026-12-19T06:30:12Z

All 4,584 development responses were sealed before choosing the four strengths. The MedGemma attention reference used 126 COCO pairs. Its layer sixteen mask type is sliding attention. Head ranking used 40 full-context candidates. Selected layer and head pairs below use zero-based coordinates. The applied intervention layer number is one-based. Accuracy is in percent with the number of unparsed responses in parentheses. [Details](TASK-012_horizontal_and_ood.md).

## Collect test decoding responses for q9_sft · 2026-12-19T06:30:26Z

Eight ranks started at 2026-12-19T06:30:25.132234+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Round the locked visual effects once from the original probabilities · 2026-12-19T06:49:35Z

For the two-decimal paper export, the Qwen3.5-9B visual gap is **+3.40 [+1.23, +5.60] pp**. The three-decimal display in the earlier report is correct at that precision. Rounding its display again changes the point and lower limit by 0.01 pp. Please use the underlying probability values for Tables 2b and 2c. The main policies, estimates, 10,000 paired draws and all historical scores stay fixed. [Details](TASK-012_faithfulness_audit.md).

## Distinguish the illustrated finding from the first cited visual edit · 2026-12-19T06:55:31Z

The designated example has a **-60.42 pp cited-minus-placebo gap**, opposite the positive aggregate mean. Please separate the blue-whitish veil illustration from the first-citation visual audit in Fig. 1. We retained the originally chosen example and all conditional results. No further case search or generation was run. [Details](TASK-012_faithfulness_audit.md).

## Audit eight-card utilization through 2026-12-19T06:56Z · 2026-12-19T06:56:36Z

On all eight cards the latest time-weighted hour spans 70.44–72.43% utilization. The longest sampled interval continuously below 70% on any card was 301.99 s. The lowest complete rolling hour since TASK-012 monitoring began was 65.99%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1075.05 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-012_gpu.md).

## Collect test decoding responses for q9_outcome · 2026-12-19T07:03:05Z

Eight ranks started at 2026-12-19T07:03:03.536833+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Collect test decoding responses for mg4_sft · 2026-12-19T07:34:54Z

Eight ranks started at 2026-12-19T07:34:52.824253+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Audit eight-card utilization through 2026-12-19T07:56Z · 2026-12-19T07:56:35Z

On all eight cards the latest time-weighted hour spans 75.38–78.92% utilization. The longest sampled interval continuously below 70% on any card was 301.99 s. The lowest complete rolling hour since TASK-012 monitoring began was 65.99%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1075.05 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-012_gpu.md).

## Collect test decoding responses for mg4_outcome · 2026-12-19T08:34:20Z

Eight ranks started at 2026-12-19T08:34:18.233336+00:00. The design digest is c545c63ee3cbc181c22bf4d3e46af4617a1678172812507ed6b968518c95f675. The input split and policy are fixed before request generation. No test outcomes enter this process. [Details](TASK-012_horizontal_and_ood.md).

## Audit eight-card utilization through 2026-12-19T08:56Z · 2026-12-19T08:56:40Z

On all eight cards the latest time-weighted hour spans 78.95–81.56% utilization. The longest sampled interval continuously below 70% on any card was 301.99 s. The lowest complete rolling hour since TASK-012 monitoring began was 65.99%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 1075.05 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-012_gpu.md).

## Seal 405412 first answers before the label join · 2026-12-19T09:00:25Z

The four blank-view panels contain 142,176 structured responses in total. Each is paired with a clean greedy Transformers response. MedGemma SFT also supplies a structured and raw attention comparison on all 39,151 questions per style, with clean structured outputs reused where the panels overlap. The registered question identifiers, prompt hashes, token counts, grids and batch order matched across interventions. Test seal 1bf557165adc8cd28ec56cc14fb4fdef25dab06231c4001553aed658f23d4808. Selection 63ec80b2a2832a4f821d7c0b2353c3488bffa2479c36857e61d86d7d0b30e1f4. [Details](TASK-012_horizontal_and_ood.md).

## Pair clinical decoding conditions on q9_sft · 2026-12-19T09:01:44Z

The Qwen3.5-9B source q9_sft_acl_v1 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af. [Details](TASK-012_horizontal_and_ood.md).

## Pair clinical decoding conditions on q9_outcome · 2026-12-19T09:01:57Z

The Qwen3.5-9B source q9_outcome_acl_v2 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af. [Details](TASK-012_horizontal_and_ood.md).

## Pair clinical decoding conditions on mg4_sft · 2026-12-19T09:02:10Z

The MedGemma-4B source mg4_sft_acl_v2 used development-selected alpha 1.0 and the fixed plausibility threshold 0.1. A total of 38 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af. [Details](TASK-012_horizontal_and_ood.md).

## Pair clinical decoding conditions on mg4_outcome · 2026-12-19T09:02:23Z

The MedGemma-4B source mg4_outcome_acl_v2 used development-selected alpha 0.5 and the fixed plausibility threshold 0.1. A total of 12 verified clinical records enter the ledger. The paired comparison uses clean greedy decoding in the same Transformers implementation. Specificity changes include both explicit false positives and invalid answers. Their signs are empirical and cannot be deduced from the verifier bound. Score SHA-256 b86d21f9b17a6c78df6f0d2428e27f8098118f451582b25097db1e9e75cd01af. [Details](TASK-012_horizontal_and_ood.md).

## Freeze external VQA sources, image screening and all ten policies · 2026-12-19T09:07:57Z

Use the original model, SFT, Outcome, occlusion and CausalDDx policies for both model families. The three RL policies use the locked 600-update adapters, with no inference weight fitting or checkpoint selection. Test data supply questions and images only. We record responses under both the structured and the raw instructions. Generation is greedy, unconstrained, with a 512-token limit. All predictions must be sealed before opening the reference file for scoring. Design SHA-256 444aa5bc45cfd5e52feff7996baacebe40a49053daf8678a59604c55e74aa016. Code a039f0184e0110618d3d179cf41a716662f3990e. [Details](TASK-012_horizontal_and_ood.md).

## Collect matched external VQA decisions for Qwen3.5-9B · 2026-12-19T09:08:14Z

Eight workers started with the same 7,780 input questions per policy. Each prompt has an identical image and instruction across every policy within its style. Guard d7_t012_ood_q9 began at 2026-12-19T09:08:12.571298+00:00. [Details](TASK-012_horizontal_and_ood.md).

## Recheck all 954 input images and 47,282,148 perceptual distances · 2026-12-19T09:09:59Z

One PathVQA JPEG associated with eight questions raised a truncated-read warning in the TIFF metadata reader. Both passes verified all upstream file hashes and strictly decoded all 954 JPEGs with truncated-image loading disabled. Every image had an end marker and the expected dimensions in two readers. The image that raised the warning had byte-identical RGB values in Pillow and OpenCV. No responses, labels or scores were needed for this audit. [Details](TASK-012_horizontal_and_ood.md).

## Collect matched external VQA decisions for MedGemma-4B · 2026-12-19T09:24:21Z

Eight workers started with the same 7,780 input questions per policy. Each prompt has an identical image and instruction across every policy within its style. Guard d7_t012_ood_mg4 began at 2026-12-19T09:24:19.238797+00:00. [Details](TASK-012_horizontal_and_ood.md).

## Seal all external predictions before checking reference answers · 2026-12-19T09:39:31Z

Checked 155,600 predictions from 160 shards, including input IDs and order, recomputed prompt SHA-256, policy revisions, lengths, task membership and paired coverage. Seal SHA-256 4cc09e3919f06ecdce326bd11b3981530eb8e08f83f907c018c31ab0afe9fa42. [Details](TASK-012_horizontal_and_ood.md).

## Report PathVQA first answers for Qwen3.5-9B · 2026-12-19T09:40:24Z

The full input list contains 6,719 questions with 0 missing references. The complete scored set has 6,719 decisions on 858 distinct RGB images per method and style. Screening retains 6,687 decisions on 854 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong. [Details](TASK-012_horizontal_and_ood.md).

## Report PathVQA first answers for MedGemma-4B · 2026-12-19T09:40:38Z

The full input list contains 6,719 questions with 0 missing references. The complete scored set has 6,719 decisions on 858 distinct RGB images per method and style. Screening retains 6,687 decisions on 854 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong. [Details](TASK-012_horizontal_and_ood.md).

## Report SLAKE first answers for Qwen3.5-9B · 2026-12-19T09:40:51Z

The full input list contains 1,061 questions with 0 missing references. The complete scored set has 1,061 decisions on 96 distinct RGB images per method and style. Screening retains 1,039 decisions on 94 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong. [Details](TASK-012_horizontal_and_ood.md).

## Report SLAKE first answers for MedGemma-4B · 2026-12-19T09:41:05Z

The full input list contains 1,061 questions with 0 missing references. The complete scored set has 1,061 decisions on 96 distinct RGB images per method and style. Screening retains 1,039 decisions on 94 images. Nested subsets can overlap. Exact match rates and binary metrics are percentages. A flag means at least one percent of answers could not be parsed under the declared rules. No positive transfer or noninferiority is presumed. Open strings can be valid but wrong. [Details](TASK-012_horizontal_and_ood.md).

## Separate invalid decisions and valid errors on all 155600 external first answers · 2026-12-19T09:42:39Z

Structured CausalDDx scored lower than zero-shot on both external datasets and both backbones. On MedGemma, 1,707 of the 1,711 invalid PathVQA responses and all 115 invalid SLAKE responses had a nonempty answer outside the required yes/no vocabulary. None of those invalid responses hit the length cap. Qwen had nine and zero invalid responses, respectively. There is no uniform evidence of preserved cross-modality performance. [Details](TASK-012_horizontal_and_ood.md).

## Audit eight-card utilization through 2026-12-19T09:41Z · 2026-12-19T09:45:05Z

On all eight cards the latest time-weighted hour spans 61.32–63.18% utilization. The longest sampled interval continuously below 70% on any card was 652.12 s. The lowest complete rolling hour since TASK-012 monitoring began was 61.32%. The startup and transition periods are included. The activity estimates use the fine stream supplemented by independent ten-second readings strictly inside gaps exceeding three seconds. As a separate check, the longest period with a trailing one-hour average below 70% was 2100.97 s across the eight GPUs. I integrated at all sample and one-hour-offset boundaries and interpolated threshold crossings under the same sample-and-hold convention. [Details](TASK-012_gpu.md).

## Reconcile intervention and generalization GPU hours · 2026-12-19T09:45:12Z

The 17 completed workloads used 35.676 GPU-hours including 0.0 wall seconds from prior attempts. Local compatibility failures added 0.000 GPU-hours. Total measured allocation was 35.676 GPU-hours with 908.4 wall seconds between guards. At least 100.000% of each completed job was sampled on every card. Startup and shutdown count as allocated time. [Details](TASK-012_compute.md).
