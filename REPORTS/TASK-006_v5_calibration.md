# TASK-006 · Domain calibration on archived training responses

## Pin both domain searches before rescoring v4 responses · 2026-12-17T09:15:06Z

Both sets of calibration parameters are fixed. The domain searches used only v3 training receipts. An infeasible domain has a descriptive fallback for the requested replay and cannot be deployed.

| Family | Domain | Status | Feasible pairs | Positive offset | Positive temperature | Negative offset | Negative temperature |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| q9 | Derm7pt | eligible | 39353 | 0.0625 | 0.125 | 1.0 | 3.375 |
| q9 | SkinCon | eligible | 574662 | 1.40625 | 1.5 | 2.3125 | 2.5 |
| q9 | IU-Xray | diagnostic only | 0 | 0.0 | 1.5 | 3.125 | 5.125 |
| q9 | global | eligible | 285590 | 0.28125 | 1.25 | 0.9375 | 4.875 |
| mg4 | Derm7pt | diagnostic only | 0 | 0.5 | 0.125 | 1.375 | 0.125 |
| mg4 | SkinCon | eligible | 314128 | 1.5 | 0.125 | 1.1875 | 3.875 |
| mg4 | IU-Xray | eligible | 344308 | 0.3125 | 2.375 | 3.46875 | 4.125 |
| mg4 | global | eligible | 12898 | 0.75 | 0.5 | 1.375 | 2.625 |

q9 calibration SHA-256 33328f52867169206bbe29b77454a20e7e03488c8fc45f7d6c907a7490b733a9. Source receipts SHA-256 df744cc4abcd728fe433dfd4f88d86eaefdc6ba18f62d929b8ecc0a6a4c4ef91.

mg4 calibration SHA-256 4e5dbe2a22cb0e628963ccc127d8cd9cb36fe68f5c8e604459b6fff7b3462e99. Source receipts SHA-256 905c39512f1898894d89453b7c0d067f5a3fd12e854a34b665876a0bdf4ff69c.
