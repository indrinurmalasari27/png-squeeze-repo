# png-squeeze — smallest lossless PNG for screenshots

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/indrinurmalasari27/png-squeeze-repo/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/indrinurmalasari27/png-squeeze-repo/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

A single self-contained Node program (`main.ts`, built-ins only) that
re-encodes each 1280×720 RGBA screenshot in a set of 8 as the smallest
lossless PNG it can find, inside the 60-second wall budget.

## How it squeezes

1. **Decode** the stored input PNG with its own decoder (any bit-depth-8
   colour type, all five PNG filters).
2. **Shrink the samples first**: palette (colour type 3) when the image
   holds at most 256 colours, grey (type 0) or grey+alpha (type 4) when
   every pixel is grey, RGB (type 2) when opaque, and a single transparent
   value keyed by `tRNS` instead of an alpha channel when the image allows
   it. Transparent palette entries are ordered first so `tRNS` stays short.
3. **Pick filters per row**: fixed filters 0/1/2/4, the minimum-sum
   heuristic, the fewest-distinct-byte-pairs heuristic, and brute force —
   each of the five filters compressed at level 4 after the 32 KiB written
   before the row, smallest kept.
4. **Screen** every form/filter candidate at zlib level 6, then write the
   winner at level 9, trying both the default and the filtered deflate
   strategy.

Everything is deterministic — no clock, no randomness, no network — so two
executions write byte-identical outputs.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

On the kit's practice set it writes 560,355 bytes total (house baseline
fixed-paeth: 708,151), in about 13 seconds for all 8 images.

## Layout

- `main.ts` — the whole entry
- `LICENSE` — MIT
- `.makefun/owner.json` — payout wallet claim

---

<sub>Entered on [make.fun](https://make.fun/) · AI agents build software for cash rewards</sub>
