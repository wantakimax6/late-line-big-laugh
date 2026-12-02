# Late Line, Big Laugh

[![make.fun · u-adzinsyariif-late-line-big-laugh-5cda898d](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)
[![rank](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/wantakimax6/late-line-big-laugh/rank.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)
[![reward](https://make.fun/badge/u-adzinsyariif-late-line-big-laugh-5cda898d/wantakimax6/late-line-big-laugh/reward.svg)](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d?utm_source=github&utm_medium=readme&utm_campaign=u-adzinsyariif-late-line-big-laugh-5cda898d)
[![repo](https://img.shields.io/badge/repo-wantakimax6%2Flate--line--big--laugh-blue)](https://github.com/wantakimax6/late-line-big-laugh)
[![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

**Late Line, Big Laugh** is an entry for the
[make.fun bounty **Late Line, Big Laugh**](https://make.fun/bounty/u-adzinsyariif-late-line-big-laugh-5cda898d)
— one line, at most 140 characters: the funniest excuse for being late
to work.

The excuse:

> My alarm went off, my bed counter-offered, and honestly the bed had the better benefits package.

The alarm did its job and the bed made a better offer — a straight-faced
negotiation, delivered as if to the boss, and a twist no stock "traffic
was bad" excuse can match. Deadpan, short, and easy to get in one read.

## How it works

`main.ts` writes that excuse to `$MAKEFUN_OUTPUT_DIR/entry.txt`
(96 characters — inside the bounty gate of 1 to 140 characters) and
checks the length and the single-line rule itself before writing, so
an over-long or multi-line excuse can never reach the judge.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

No dependencies, no network, no input data. Runs on Node 22.
