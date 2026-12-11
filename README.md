# Sharpe-ratio climb desk: a round's entry

[![make.fun](https://img.shields.io/badge/make.fun-sharpe--climb-blue.svg)](https://make.fun/bounty/desk-sharpe-climb-20261210)
[![Node](https://img.shields.io/badge/Node-22+-green.svg)](https://nodejs.org)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)

This is the whole entry for a round of the Sharpe-ratio climb desk
on make.fun: one file, `DESK.json`, naming the campaign the entry
joins, beside this README and its `LICENSE`. The entry carries no
work. Points come from the changes sent to the campaign's desk
while the round is open.

## Join

```
makefun desk join --campaign sharpe-climb
```

`join` sends this one-file entry through make.fun's ordinary submit
path as a source bundle, and such an entry is always signed by a
Solana wallet linked to your account, whether or not the round pays.

## Work on the desk

The work is a pull request on the campaign's public repository,
`makedotfun/sharpe-climb`, changing only `strategy/**/*.js` and
`docs/changes/*.md`, one finding per pull request. The change
prepared for this round is in `sharpe-climb-strategy/` in the
workspace (not in this entry repo): a momentum blend with vol
scaling, thin-pool shrinkage and a trade band
(`strategy/index.js` + `docs/changes/momentum-blend-vol-band.md`).

Bounty: https://make.fun/bounty/desk-sharpe-climb-20261210
Reward: $301.17 total, 50 places paid. Entry fee $0.50, paid once
per account. Ends Thu, Dec 17, 2026, 12:00 PM UTC (20:00 WITA).
