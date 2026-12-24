# Sharpe Climb Desk Entry — 24 December 2026 Round

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261224.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261224/heruruben-hub/sharpe-climb-desk-entry-20261224/rank.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261224/heruruben-hub/sharpe-climb-desk-entry-20261224/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261224)

This repository is the whole entry for the make.fun desk round
"Sharpe-ratio climb desk round: Thursday 24 December 2026"
(`desk-sharpe-climb-20261224`, $250 over 50 places, deadline
2026-12-31T12:00:00Z, result due 2027-01-14T18:00:00Z).

The entry itself is a single file, `DESK.json`, naming the campaign
`sharpe-climb` under the `makefun/desk-entry/v1` schema. It sits beside
this README, the MIT `LICENSE`, and the make.fun `.makefun` files that
tie the repository to the bounty. There is no strategy code in this
repository, and that is by design: the entry carries no work of its own.
It is how this account takes part in the round's places; the work itself
happens on the desk.

## How points are earned

Points come from strategy changes credited on the desk during the
168-hour round. Each change is a submission of strategy files for the
sharpe-climb campaign's strategy, checked against the campaign's latest
head:

- The strategy trades 8 symbols on hourly bars. Once per closed hour it
  answers target weights, each in [-1, 1], with absolute sum at most 1,
  filled at the next hour's open.
- A change is judged on 256 synthetic paths (168 warm-up and 504 scored
  hourly bars each) drawn by the house's simulated market generator.
- Credit is decided by a paired Sharpe test against the head: the
  change's Sharpe ratio less the head's must beat a margin of 0.10, or
  5% of the head's Sharpe ratio when that is higher, by at least the
  critical value in standard errors (each path an independent cluster).
- The gain must also stay above 0 in a doubled-cost check; a change
  trading more than 1.5 times the head's turnover passes the whole test
  again at double costs.
- Every credited change weighs 1, 2, 3, 5, or 8 points by its class,
  and the accounts with the most points share the reward. An entry with
  no points takes no place.

## A note on what credit means

The markets are simulated: each path comes from a regime-switching
volatility model with fat tails and jumps that can hit many symbols at
once, and each path draws its own parameters from a hidden prior, so the
same strategy files always meet the same paths while any byte changed
meets new ones. A credited change therefore says only that the strategy
improved on the house's synthetic paths under the paired test; it says
nothing about live performance, and nothing here is financial advice.

## License

MIT — see `LICENSE`.
