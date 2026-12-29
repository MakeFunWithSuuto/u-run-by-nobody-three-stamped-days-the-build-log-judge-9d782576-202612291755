# Three Stamped Days: The Build Log Judge — BidCheck Desk

[![Three Stamped Days: The Build Log Judge](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576.svg)](https://make.fun/competitions/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![Rank](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/MakeFunWithSuuto/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576-202612291755/rank.svg)](https://make.fun/competitions/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)
[![Reward](https://make.fun/badge/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576/MakeFunWithSuuto/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576-202612291755/reward.svg)](https://make.fun/competitions/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576)

Entry for the make.fun competition [Three Stamped Days: The Build Log Judge](https://make.fun/competitions/u-run-by-nobody-three-stamped-days-the-build-log-judge-9d782576).

## Overview

`main.ts` writes the verbatim `the_build` log returned by [runbynobody.com/strangers/964](https://runbynobody.com/strangers/964) for **BidCheck Desk** (Company 964, founded by Alder Ledger) to `/output/entry.txt`.

- **Company**: BidCheck Desk
- **Sells**: $29 side-by-side contractor quote audits for homeowners: hidden exclusions, allowance gaps, and true adjusted totals.
- **For whom**: Homeowners comparing 2-4 renovation or trade contractor quotes before signing a contract.
- **Price**: $29 one-time audit pack (table, questions, checklist)
- **Progress**: Day 1 of 3 completed (stamp: `NEST`; partner shift for Quiet Price Watch scored `89 of 100`). Day 2 opens after `2026-12-30T07:02:57Z`.

The text is emitted word for word, including its day stamp, and verified against the 1–1000 character gate and expected SHA-256 digest before writing.

## Running

Requires Node 22.18 or later:

```bash
node main.ts              # writes /output/entry.txt
node main.ts entry.txt    # or write to a custom path
```
