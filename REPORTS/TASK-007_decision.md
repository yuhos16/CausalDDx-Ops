# TASK-007 · Check the five registered Qwen conditions after both backbones

## Check the five registered Qwen conditions after both backbones · 2026-12-18T00:17:29Z

The prespecified follow-up condition failed. Conditions missed on Qwen include Checklist positive F1, True positive criteria, Joint with a true positive, Derm7pt BAcc. Stop GPU launches after both fixed policies. Publish the audits and await further controller guidance. MedGemma improved 3/3 SkinCon recovery measures and held or improved 1/4 diagnosis, melanoma, DDI and positive Joint measures relative to v4.

### Qwen workload rule

| Endpoint | Requirement | v4 | v5 | Met |
| --- | --- | ---: | ---: | ---: |
| Checklist positive F1 | Strict increase | 57.75 | 54.82 | No |
| True positive criteria | Strict increase | 70/699 | 68/699 | No |
| Joint with a true positive | Strict increase | 31/395 | 27/395 | No |
| Derm7pt BAcc | At least 60.5% | 60.73 | 56.14 | No |
| DDI V–VI malignant recall | At least 52.0% | 24/48 | 27/48 | Yes |

Decisions use unrounded values and the same evaluation units. DDI V–VI has 48 positive cases, so at least 25 true positives are necessary. This is a resource-allocation rule. No training schedule, checkpoint, reward parameter or voting rule is selected with these scores. Both full endpoint matrices remain reported.

### v5 relative to the pooled v4 policy

| Metric | Qwen v4 % | Qwen v5 % | Change and 95% interval (pp) | MedGemma v4 % | MedGemma v5 % | Change and 95% interval (pp) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Diagnosis BAcc | 60.73 | 56.14 | -4.59 [-7.98, -1.05] | 59.88 | 56.01 | -3.87 [-8.21, -0.16] |
| Melanoma recall | 62.38 | 56.44 | -5.94 [-10.89, -1.98] | 57.43 | 56.44 | -0.99 [-4.95, +1.98] |
| Checklist positive F1 | 57.75 | 54.82 | -2.93 [-4.67, -1.28] | 52.39 | 48.69 | -3.69 [-5.34, -2.02] |
| Trace positive coverage | 10.01 | 9.73 | -0.29 [-1.01, +0.42] | 21.46 | 16.02 | -5.44 [-7.44, -3.50] |
| Joint with a true positive | 7.85 | 6.84 | -1.01 [-2.53, +0.51] | 14.43 | 9.62 | -4.81 [-7.59, -2.28] |
| SkinCon positive F1 | 62.85 | 63.40 | +0.55 [+0.08, +1.02] | 49.82 | 54.41 | +4.59 [+4.11, +5.07] |
| Unseen positive F1 | 29.01 | 29.89 | +0.88 [-0.73, +2.21] | 10.61 | 12.87 | +2.26 [+1.01, +3.48] |
| Unseen specificity | 97.41 | 97.77 | +0.37 [+0.22, +0.52] | 81.17 | 87.48 | +6.31 [+5.72, +6.93] |
| DDI BAcc | 64.95 | 65.33 | +0.38 [-1.85, +2.64] | 64.19 | 65.36 | +1.17 [-1.29, +3.71] |
| DDI V–VI malignant recall | 50.00 | 56.25 | +6.25 [-2.22, +15.69] | 33.33 | 41.67 | +8.33 [+0.00, +18.75] |

One fixed training stream and 10,000 paired draws per comparison. Intervals reflect case sampling only. They do not address training variability or repeated examination of benchmarks. [Detailed paired results](TASK-007_matched.md) include Outcome and v3 on both backbones and VALOR on Qwen. [On-policy audit](TASK-007_on_policy.md) separates changes on fixed training responses from the shift in generated claims. The first-answer audit counted 0 Qwen and 0 MedGemma invalid responses out of 39,151 per model. Workload SHA-256 1e489874f6fdb98a221db56dc55c238ebdf5c38a8a3280287e079b71baa9df12.
