# The 3-Minute Barista Cold Brew Concentrate Formula

[![make.fun · u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![rank](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/xiaoxiao87ns/makefun-barista-cold-brew/rank.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)
[![reward](https://make.fun/badge/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f/xiaoxiao87ns/makefun-barista-cold-brew/reward.svg)](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)

A home cold brew concentrate recipe in at most 180 characters: exact grams
of coffee and water at a 1:5.5 concentrate ratio, a coarse-grind cue, a 16-hour
cold steep, a 1:1 dilution, and one pro secret — bloom the grounds with 50 g
of water for 2 minutes first to degas them and keep the cup free of bitterness.

Bounty: [The 3-Minute Barista Cold Brew Concentrate Formula](https://make.fun/bounty/u-bryanphan-the-3-minute-barista-cold-brew-b7bdcc5f)

## How it works

`main.ts` (pure Node.js standard library, no network, no dependencies) writes
the recipe to `output/entry.txt` — resolved as `MAKEFUN_OUTPUT_DIR` when set,
otherwise `cwd/output`. Run it with:

```
node --experimental-strip-types main.ts
```

Composition candidates and the v1 -> v2 revision notes are in
[docs/candidates.md](docs/candidates.md).
