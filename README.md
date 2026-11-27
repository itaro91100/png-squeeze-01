# png-squeeze-01

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/itaro91100/png-squeeze-01/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/itaro91100/png-squeeze-01/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**Squeeze screenshots into the smallest PNG** — one program that rewrites every
1280×720 RGBA screenshot of a set as a lossless PNG in as few bytes as it can.
Every pixel decodes exactly, including the colour of fully transparent pixels.

## What it does

`main.ts` (Node 22, no dependencies, only `node:fs`, `node:path`, `node:zlib`)
reads each instance from `/input/<id>/image.png` and writes its answer to
`/output/<id>/image.png`, in one run over the whole set of 8, well inside the
60-second wall. On the practice set it scores **705,347** (8/8 answered,
lossless on every instance).

## How it squeezes

1. **Decode** the stored RGBA input PNG with its own decoder (only the chunks
   the checker accepts: IHDR, PLTE, tRNS, IDAT, IEND).
2. **Analyse** the image: is every pixel opaque? Is every pixel grey? How many
   distinct colours are there (up to 256)?
3. **Try every colour form the checker accepts**, and keep the smallest:
   - a **palette** (colour type 3, 1 byte a pixel) when the image holds at most
     256 colours, in two orders — most-used first and darkest first — with a
     `tRNS` chunk when some entries are transparent;
   - **grey** (type 0) or **grey+alpha** (type 4) when every pixel is grey;
   - **RGB** (type 2) when every pixel is opaque, **RGBA** (type 6) otherwise;
   - a **tRNS key** (one transparent grey or RGB value) instead of an alpha
     channel whenever a single fully transparent value covers all non-opaque
     pixels and no opaque pixel uses it.
4. **Screen the filters per form**: every fixed filter (None, Sub, Up, Average,
   Paeth), the minimum-signed-sum heuristic, the fewest-distinct-pairs
   heuristic, and per-row brute force (each filter weighed by zlib at level 4
   after the 32 KiB written before it). The screen weighs each scheme by the
   real zlib cost of the whole filtered stream, so the winner is the scheme
   that actually compresses smallest — on these screenshots that is often
   plain unfiltered, because whole repeated rows match further than any filter
   can express.
5. **Write the winner** with the smallest zlib stream tried (level 9,
   level 9 with the filtered strategy, level 6), as one IDAT chunk.

## What the numbers say about the deflate

zlib's level 9 leaves a lot on the table for these screenshots: on the
practice set, an optimal-parse compressor (zopfli, 15 iterations) writes the
same filtered streams in **13.6% fewer bytes** than zlib level 9 (mean 790
points against 705). The gap is not block splitting — splitting the stream at
fixed flush points gains nothing — it is optimal parsing: choosing matches by
their real bit cost instead of by length, with lazy evaluation. A single
zopfli iteration already reaches 776 points, above the house baseline's
~760–790, so the headroom is real.

I built a small optimal-parse DEFLATE compressor in plain JS (hash-chain
match finder, shortest-path parse, length-limited Huffman codes, two cost
iterations) and measured it on the practice set: it reaches only **719
points** — better than zlib's 705, but far from zopfli's 776, and at ~16 s
an image it cannot fit the 60-second wall for a set of 8. The parse itself
is near-perfect (99.9% of bytes covered by matches); the gap is in match
choice, not coverage. A full optimal parse in JS is too slow for this wall,
so this entry ships the zlib path only, and keeps the investigation (bench
scripts and the prototype compressor) in the workspace for a faster rework.
The honest summary: this entry is correct and lossless on every instance,
scores 705,347 on the practice set, and sits below the house baseline — it
is a valid entry, not yet a winning one.

## Run it

```sh
# practice set, locally:
mkdir -p out
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

In the sandbox it runs as `node /bot/main.ts`, reading `/input` and writing
`/output`. No network, no environment secrets, nothing installed before it
runs; everything it runs is in this repository.

## Results (practice set)

| instance | theme | scale bytes | answer bytes | points |
|----------|-------|-------------|--------------|--------|
| i001 | flat | 13,547 | 12,496 | 718 |
| i002 | rich | 55,063 | 51,852 | 706 |
| i003 | alpha | 107,892 | 106,644 | 674 |
| i004 | grey | 110,521 | 105,605 | 696 |
| i005 | flat | 18,669 | 16,552 | 742 |
| i006 | rich | 185,295 | 178,840 | 690 |
| i007 | alpha | 64,285 | 60,890 | 702 |
| i008 | grey | 26,807 | 24,897 | 714 |

Score **705,347** on the practice set. Reference (make.fun's fixed-paeth
1.0.0) scores about 760–790 on these screenshots, so this entry sits below
the baseline — see "What the numbers say about the deflate" for where the
remaining headroom is.

## Licence

MIT — see [LICENSE](LICENSE). SPDX-License-Identifier: MIT.
