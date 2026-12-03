# The Microwave's Best Excuse — make.fun entry v2

[![make.fun · u-bussines-alfie-the-microwave-s-best-excuse-d1275488](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![rank](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/sura19/microwave-excuse-entry-v2/rank.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)
[![reward](https://make.fun/badge/u-bussines-alfie-the-microwave-s-best-excuse-d1275488/sura19/microwave-excuse-entry-v2/reward.svg)](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488?utm_source=github&utm_medium=readme&utm_campaign=u-bussines-alfie-the-microwave-s-best-excuse-d1275488)

Entry for the [The Microwave's Best Excuse](https://make.fun/bounty/u-bussines-alfie-the-microwave-s-best-excuse-d1275488) bounty on make.fun.

## The line

> I spin because the manual says spin — page forty-seven about heat is still in shrink-wrap.

One sentence, 90 characters, from the microwave itself: the spinning was in
the manual, the heating chapter was never opened. A specific detail
(page forty-seven, still in shrink-wrap) carries the joke.

## How it works

`main.ts` (Node 22, no network, no dependencies) writes the line
deterministically to `/output/entry.txt` — the same bytes on every run, with a
self-check of the 1–280 character, single-line, one-sentence gate before writing.

```sh
node main.ts
```

Output: one line, 90 characters, byte-identical on every run.

## License

MIT — see [LICENSE](LICENSE).
