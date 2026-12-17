# TASK-007 · Pin six eligible fits and two pooled fallbacks

## Pin six eligible fits and two pooled fallbacks · 2026-12-17T20:22:39Z

The strict grid reproduced all six eligible sources and both zero-pair cells. Qwen uses its pooled training fit for IU-Xray. MedGemma uses its pooled fit for Derm7pt. Both use the pooled fit for Derm1M and unseen domains. We selected parameters exclusively on the archived v3 training labels. The v4 replay below did not change them.

### Deployment

| Model | Domain | Strict pairs | Source | Delta + | Tau + | Delta − | Tau − |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | 39,353 | Derm7pt | 0.0625 | 0.125 | 1 | 3.375 |
| q9 | SkinCon | 574,662 | SkinCon | 1.40625 | 1.5 | 2.3125 | 2.5 |
| q9 | IU-Xray | 0 | global | 0.28125 | 1.25 | 0.9375 | 4.875 |
| q9 | global | 285,590 | global | 0.28125 | 1.25 | 0.9375 | 4.875 |
| mg4 | Derm7pt | 0 | global | 0.75 | 0.5 | 1.375 | 2.625 |
| mg4 | SkinCon | 314,128 | SkinCon | 1.5 | 0.125 | 1.1875 | 3.875 |
| mg4 | IU-Xray | 344,308 | IU-Xray | 0.3125 | 2.375 | 3.46875 | 4.125 |
| mg4 | global | 12,898 | global | 0.75 | 0.5 | 1.375 | 2.625 |

The grid has 193 offsets from 0 to 6 in increments of 1/32 and 48 temperatures from 1/8 to 6 in increments of 1/8. The solver checked 9,264 choices per polarity. A source requires at least one feasible pair on all mentions, first mentions and paid rewards. Repeated mentions of the same normalized concept within one answer cost −0.5. On every view both true means must exceed 0.20 and their absolute difference must be at most 0.05. Both false means must be below −0.15, with strictly fewer than one in four errors rewarded. No small-sample exception was enabled. Rejected local cells contain no usable coefficients.

### Eligibility on the source population

| Model | Fit | View | True + | True − | Gap | False + | False − | Rewarded false + | Rewarded false − |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | all | +0.3995 | +0.3997 | 0.0002 | -0.5507 | -0.2839 | 451/1891 (23.85%) | 451/5085 (8.87%) |
| q9 | Derm7pt | first | +0.3996 | +0.3998 | 0.0002 | -0.5507 | -0.2839 | 451/1891 (23.85%) | 451/5085 (8.87%) |
| q9 | Derm7pt | paid | +0.3994 | +0.3997 | 0.0003 | -0.5507 | -0.2839 | 451/1891 (23.85%) | 451/5085 (8.87%) |
| q9 | SkinCon | all | +0.4001 | +0.3999 | 0.0002 | -0.4403 | -0.7595 | 120/807 (14.87%) | 8/249 (3.21%) |
| q9 | SkinCon | first | +0.4001 | +0.3999 | 0.0002 | -0.4403 | -0.7595 | 120/807 (14.87%) | 8/249 (3.21%) |
| q9 | SkinCon | paid | +0.4001 | +0.3999 | 0.0002 | -0.4403 | -0.7595 | 120/807 (14.87%) | 8/249 (3.21%) |
| q9 | global | all | +0.4002 | +0.3999 | 0.0003 | -0.2659 | -0.1964 | 647/2737 (23.64%) | 687/5375 (12.78%) |
| q9 | global | first | +0.4000 | +0.3999 | 0.0001 | -0.2659 | -0.1964 | 647/2737 (23.64%) | 687/5375 (12.78%) |
| q9 | global | paid | +0.3995 | +0.3999 | 0.0003 | -0.2659 | -0.1964 | 647/2737 (23.64%) | 687/5375 (12.78%) |
| mg4 | SkinCon | all | +0.3820 | +0.3909 | 0.0089 | -0.4645 | -0.2163 | 256/1101 (23.25%) | 80/378 (21.16%) |
| mg4 | SkinCon | first | +0.3820 | +0.3909 | 0.0089 | -0.4645 | -0.2163 | 256/1101 (23.25%) | 80/378 (21.16%) |
| mg4 | SkinCon | paid | +0.3820 | +0.3909 | 0.0089 | -0.4645 | -0.2163 | 256/1101 (23.25%) | 80/378 (21.16%) |
| mg4 | IU-Xray | all | +0.3991 | +0.3995 | 0.0004 | -0.3874 | -0.2900 | 0/56 (0.00%) | 24/113 (21.24%) |
| mg4 | IU-Xray | first | +0.3991 | +0.3995 | 0.0004 | -0.3874 | -0.2900 | 0/56 (0.00%) | 24/113 (21.24%) |
| mg4 | IU-Xray | paid | +0.3991 | +0.3995 | 0.0004 | -0.3874 | -0.2900 | 0/56 (0.00%) | 24/113 (21.24%) |
| mg4 | global | all | +0.3136 | +0.3577 | 0.0441 | -0.3800 | -0.2345 | 992/4547 (21.82%) | 1734/7175 (24.17%) |
| mg4 | global | first | +0.3048 | +0.3543 | 0.0495 | -0.3773 | -0.2464 | 992/4524 (21.93%) | 1513/6646 (22.77%) |
| mg4 | global | paid | +0.2911 | +0.2772 | 0.0139 | -0.3779 | -0.2651 | 992/4547 (21.82%) | 1513/7175 (21.09%) |

### Routed rewards on each training stream

A pooled certificate covers its source population. It does not imply local feasibility on a rejected domain. A dash denotes an empty annotated cell. The overall line includes unlabelled prompts in the replay, with means and error rates computed on annotated claims only.

| Model | Stream | Target | Labelled | True + | True − | Rewarded false + | Rewarded false − |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | v3 | Derm7pt | 76689 | +0.3994 | +0.3997 | 451/1891 (23.85%) | 451/5085 (8.87%) |
| q9 | v3 | SkinCon | 28800 | +0.4001 | +0.3999 | 120/807 (14.87%) | 8/249 (3.21%) |
| q9 | v3 | IU-Xray | 9600 | +0.0236 | +0.7025 | 0/39 (0.00%) | 24/41 (58.54%) |
| q9 | v3 | overall | 166855 | +0.3937 | +0.4286 | 571/2737 (20.86%) | 483/5375 (8.99%) |
| q9 | v4 | Derm7pt | 76697 | +0.5207 | +0.4474 | 321/1263 (25.42%) | 404/5606 (7.21%) |
| q9 | v4 | SkinCon | 28800 | +0.4053 | +0.3939 | 120/720 (16.67%) | 8/301 (2.66%) |
| q9 | v4 | IU-Xray | 9600 | +0.0262 | +0.7022 | 0/36 (0.00%) | 24/49 (48.98%) |
| q9 | v4 | overall | 168203 | +0.4287 | +0.4599 | 441/2019 (21.84%) | 436/5956 (7.32%) |
| mg4 | v3 | Derm7pt | 74626 | -0.0235 | +0.1483 | 481/3390 (14.19%) | 1361/6684 (20.36%) |
| mg4 | v3 | SkinCon | 28800 | +0.3820 | +0.3909 | 256/1101 (23.25%) | 80/378 (21.16%) |
| mg4 | v3 | IU-Xray | 9600 | +0.3991 | +0.3995 | 0/56 (0.00%) | 24/113 (21.24%) |
| mg4 | v3 | overall | 167391 | +0.2610 | +0.2249 | 737/4547 (16.21%) | 1465/7175 (20.42%) |
| mg4 | v4 | Derm7pt | 70670 | -0.0069 | +0.2297 | 518/3606 (14.36%) | 1428/6792 (21.02%) |
| mg4 | v4 | SkinCon | 28805 | +0.3873 | +0.3871 | 260/1036 (25.10%) | 88/417 (21.10%) |
| mg4 | v4 | IU-Xray | 9599 | +0.4044 | +0.3997 | 0/55 (0.00%) | 24/125 (19.20%) |
| mg4 | v4 | overall | 163232 | +0.2771 | +0.2836 | 778/4697 (16.56%) | 1540/7334 (21.00%) |

### Hold v4 responses fixed and change the scoring rule

| Model | Format | Claims | True + v4 | True + routed | True − v4 | True − routed | Rewarded false + v4 | Rewarded false + routed | Saturated | Max width |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | risk | 57217 | +0.4223 | +0.4186 | — | — | — | — | 0 | 0.000000 |
| q9 | checklist | 19199 | +0.1127 | +0.5088 | +0.2939 | +0.3455 | 47/474 (9.92%) | 118/474 (24.89%) | 0 | 0.000000 |
| q9 | skin | 28800 | +0.8302 | +0.4053 | +0.4702 | +0.3939 | 428/720 (59.44%) | 120/720 (16.67%) | 0 | 0.000000 |
| q9 | diagnosis | 57601 | +0.1458 | +0.5262 | +0.4003 | +0.4780 | 90/789 (11.41%) | 203/789 (25.73%) | 0 | 0.000000 |
| q9 | choice | 56950 | +0.3732 | +0.3722 | — | — | — | — | 0 | 0.000000 |
| q9 | disease | 36494 | +0.5510 | +0.5451 | — | — | — | — | 0 | 0.000000 |
| q9 | xray | 9600 | -0.0019 | +0.0262 | +0.6965 | +0.7022 | 0/36 (0.00%) | 0/36 (0.00%) | 0 | 0.000000 |
| mg4 | risk | 61956 | +0.2192 | +0.2251 | — | — | — | — | 132 | 0.000000 |
| mg4 | checklist | 19199 | -0.0423 | -0.0251 | -0.0675 | +0.0092 | 118/1067 (11.06%) | 118/1067 (11.06%) | 0 | 0.000000 |
| mg4 | skin | 28812 | +0.6141 | +0.3873 | +0.4044 | +0.3871 | 515/1036 (49.71%) | 260/1036 (25.10%) | 0 | 0.000000 |
| mg4 | diagnosis | 57598 | -0.0149 | +0.0011 | +0.3058 | +0.3054 | 400/2539 (15.75%) | 400/2539 (15.75%) | 2 | 0.000000 |
| mg4 | choice | 62303 | +0.2652 | +0.2702 | — | — | — | — | 98 | 0.000000 |
| mg4 | disease | 38449 | +0.4365 | +0.4413 | — | — | — | — | 68 | 0.000000 |
| mg4 | xray | 9602 | +0.4216 | +0.4044 | +0.9328 | +0.3997 | 0/55 (0.00%) | 0/55 (0.00%) | 16 | 0.001107 |

For an exactly saturated first mention the stored v4 reward bounds the latent margin on one side. Rescoring uses the nearest representable interior reward. Max width bounds the possible error from censoring that margin. Direct v5 training measurements will be reported separately.

### Immutable inputs and outputs

| Model | Claims | Unknown truth | Repeats | Training receipt SHA-256 |
| --- | ---: | ---: | ---: | ---: |
| q9 | 251450 | 84595 | 71 | df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91 |
| mg4 | 273252 | 105861 | 11801 | 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c |

| Model | Original certificate SHA-256 | Fallback SHA-256 |
| --- | ---: | ---: |
| q9 | 33328f52867169206bbe29b77454a20e7e03488c8fc45f7d6c907a7490b733a9 | e9d6b06f2668f3c05a74826f1cc57993b438d083ee0c5cca2d931ce3ed345dcb |
| mg4 | 4e5dbe2a22cb0e628963ccc127d8cd9cb36fe68f5c8e604459b6fff7b3462e99 | 9c0117ef46b81ef81a9d46b69665b2337d01d33ce7eef848d9b00d99190f84a4 |

The training split has 56,351 prompts. All streams have the same schedule digest 610727f0562c592cd33a7d5894beb4aff0904371b7d62907f2e68b6b60bc94f5. Verification SHA-256 917aefc269036b114e71f287638c33e274fb230d2dc621b7b757f7f312678917. The original TASK-006 certificate and decision remain archived.
