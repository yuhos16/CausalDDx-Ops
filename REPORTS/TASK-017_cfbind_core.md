# TASK-017 · Sign train-only calibration and record the false-reward tradeoff

## Sign train-only calibration and record the false-reward tradeoff · 2026-12-20T07:26:48Z

The two 78,012-query training caches reproduced the strict fits. Only the MedGemma Derm7pt present cell needed a lower cutoff. Its mean supported first credit rose from 0.013937 to 0.265912. The positive-reward rate for contradicted first claims rose from 18.176% to 59.727%, exceeding the earlier 25% limit. This tradeoff follows the prespecified viability rule. It is a training calibration statistic, distinct from a clinical false-positive rate. No other cell changed.

The original objective penalizes distance from 0.4 in the uniform and first views and disagreement between polarities. Each 0.125 decrement reoptimizes the failing temperature over 48 values with the already viable opposite cell held fixed. All other settings and cached training scores are frozen. Global denotes the pooled fallback. Paid includes duplicate penalties. No evaluation labels contributed to this decision. All 38 focused calibration checks passed under guard 36bf844e273b03fca947b2fbf12d165ffb7cb3e924910cf199cb31764c0df45c. Revision 5c2a8bb7851f43a08b0d2dbaba975312b01ddba4.

| Backbone | Training source | Claim | Delta | Tau | Supported first mean | Supported uniform mean | False positive reward uniform % | All % | First % | Paid % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | present | 0.0 | 0.125 | 0.474798 | 0.018039 | 0.940 | 23.850 | 23.850 | 23.850 |
| q9 | Derm7pt | absent | 0.375 | 6.0 | 0.367646 | 0.311778 | 8.651 | 24.071 | 24.071 | 24.071 |
| q9 | SkinCon | present | 1.0 | 1.5 | 0.553703 | 0.415821 | 2.312 | 23.544 | 23.544 | 23.544 |
| q9 | SkinCon | absent | 0.0 | 6.0 | 0.616255 | 0.552822 | 4.438 | 22.892 | 22.892 | 22.892 |
| q9 | IU-Xray | present | 1.25 | 3.125 | 0.417329 | 0.391551 | 0.000 | 0.000 | 0.000 | 0.000 |
| q9 | IU-Xray | absent | 2.75 | 6.0 | 0.410160 | 0.405568 | 0.000 | 0.000 | 0.000 | 0.000 |
| q9 | global | present | 0.25 | 2.125 | 0.378883 | 0.492912 | 4.733 | 24.808 | 24.808 | 24.808 |
| q9 | global | absent | 0.375 | 6.0 | 0.442729 | 0.512414 | 3.746 | 23.963 | 23.963 | 23.963 |
| mg4 | Derm7pt | present | 0.125 | 2.0 | 0.265912 | -0.095444 | 4.975 | 59.410 | 59.727 | 59.322 |
| mg4 | Derm7pt | absent | 1.625 | 4.25 | 0.223977 | 0.050022 | 5.709 | 17.220 | 16.231 | 14.946 |
| mg4 | SkinCon | present | 1.625 | 2.625 | 0.454685 | 0.318750 | 2.585 | 24.705 | 24.705 | 24.705 |
| mg4 | SkinCon | absent | 1.375 | 6.0 | 0.441662 | 0.348308 | 3.211 | 21.164 | 21.164 | 21.164 |
| mg4 | IU-Xray | present | 2.25 | 0.375 | 0.437788 | 0.320083 | 0.000 | 0.000 | 0.000 | 0.000 |
| mg4 | IU-Xray | absent | 3.25 | 4.75 | 0.396902 | 0.388920 | 1.600 | 21.239 | 21.239 | 21.239 |
| mg4 | global | present | 0.875 | 2.375 | 0.373447 | 0.424576 | 4.304 | 18.848 | 18.943 | 18.848 |
| mg4 | global | absent | 1.625 | 3.75 | 0.372368 | 0.424079 | 3.138 | 17.937 | 17.078 | 15.819 |

### Conditional refits

| Backbone | Training source | Claim | Delta | Tau | Supported first mean | Supported uniform mean | False positive reward uniform % | All % | First % | Paid % |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| mg4 | Derm7pt | present | 0.625 | 6.0 | 0.013937 | -0.127426 | 1.216 | 18.053 | 18.176 | 18.053 |
| mg4 | Derm7pt | present | 0.5 | 6.0 | 0.034558 | -0.107606 | 2.156 | 32.979 | 33.175 | 32.950 |
| mg4 | Derm7pt | present | 0.375 | 6.0 | 0.055150 | -0.087708 | 3.261 | 48.171 | 48.441 | 48.112 |
| mg4 | Derm7pt | present | 0.25 | 5.625 | 0.080634 | -0.071644 | 4.367 | 56.254 | 56.549 | 56.165 |
| mg4 | Derm7pt | present | 0.125 | 2.0 | 0.265912 | -0.095444 | 4.975 | 59.410 | 59.727 | 59.322 |

| Backbone | Recipe SHA-256 | Previous recipe | Support cache | Fit certificate | Guard |
| --- | ---: | ---: | ---: | ---: | ---: |
| q9 | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | 4dc230f68120bb1054cadb49c827ee2077ba530e6aa050474ca528dd32638c0f | f76a9d65ed16e63b353f1d8cbac839c42d7e40b87f0d0c9b3a1cf3b014e91f4f | ccbd4ba409a5776f07210af7b5e30cbad4ad07988c2b46d84ce4bdc302fe79e0 | 7404e95dd632f57344a38c2e8f7bba51cca646adaf4e87f189ac1a1f094d88bf |
| mg4 | cd782a93824ed3ab2d91f7723201f23e8688dc0014c983b6a868c77e868b08c6 | b4e4146540e200c69c03dc9b0810cc42edb684b46d02211bbadc7179afd8c62d | a4f4c6e92d4cd85249c4e7d20df69829cc3ccb4220b3db102dfc6ee90f52b604 | 68077ae19f38806372751b8f854b723b236e02eb5990689172f598ca98d8c272 | f1f8d194fb26594143e481644f36bcc9d982f90d8a09fb9d8c10eeb3dd25069f |
