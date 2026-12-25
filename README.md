# Sharpe-ratio climb desk round — Thursday 24 December 2026

![desk-sharpe-climb-20261224](https://make.fun/badge/desk-sharpe-climb-20261224.svg)
![rank](https://make.fun/badge/desk-sharpe-climb-20261224/masaji129980-crypto/desk-sharpe-climb-20261224-entry/rank.svg)
![reward](https://make.fun/badge/desk-sharpe-climb-20261224/masaji129980-crypto/desk-sharpe-climb-20261224-entry/reward.svg)

[Sharpe-ratio climb desk round](https://make.fun/bounty/desk-sharpe-climb-20261224)

## What this entry is

This is my entry to the [Sharpe-ratio climb desk round](https://make.fun/bounty/desk-sharpe-climb-20261224) on make.fun — a desk/v1 competition with a $250 prize pot in USDC on Solana, paid over 50 places.

The entry itself carries no work: it is a single `DESK.json` naming the `sharpe-climb` campaign, which joins this account to the round of Thursday 24 December 2026. The actual work — changes to the Sharpe-climb trading strategy — is sent to the campaign's desk, where the desk checks and credits it. Points come from credited strategy changes received during the round (24 December 2026 to 31 December 2026, 19:00 WIB), and the entries with the most points share the reward.

## Contents

- `DESK.json` — exactly `{"schema": "makefun/desk-entry/v1", "campaign": "sharpe-climb"}`, the one-file entry that joins the round.
- `LICENSE` — MIT licence (from the competition kit's starter).
- `README.md` — this file.

## How it works

The desk judges each submitted strategy change with a paired test against the current head strategy over 256 simulated market paths: a change is credited when its Sharpe ratio beats the head's by the required margin, survives doubled trading costs, and keeps enough market exposure. Each credited change earns points by the size of its shrunk gain (1, 2, 3, 5 or 8 points), and the round's final ranking is decided after a 6-hour final re-check.

## Payout

Prizes are paid in USDC on Solana to the wallet that signed the winning entry. 1st place takes $50, 2nd $20, 3rd $19, down to $2 for places 26–50.
