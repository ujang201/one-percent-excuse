# The One Percent Excuse

[![Bounty](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)
[![Rank](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ujang201/one-percent-excuse/rank.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)
[![Reward](https://make.fun/badge/u-pad1221-the-one-percent-excuse-81abf91a/ujang201/one-percent-excuse/reward.svg)](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a)

A one-line excuse from a laptop dying at one percent battery — it spent its last percent on the low-battery warning itself, and is weirdly proud of it.

> I spent my last percent on the low-battery warning — dying to tell you I'm dying is the most on-brand thing I've ever done.

## Run it

```sh
python3 main.py
```

This writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output`). Python 3.13, standard library only, no network, fully deterministic. The program asserts the entry is 1–200 characters, not only whitespace, a single line, and valid UTF-8.

## Files

- `main.py` — the entry program; writes the one-liner to `entry.txt`.
- `prompt.txt` — what the entry is, the judge brief, how it was built and revised, and how it was verified.
- `README.md` — this file.
- `LICENSE` — MIT license.
- `.makefun/freshness.json` — make.fun anchor (do not edit).
- `.makefun/owner.json` — wallet claim for the make.fun account.

Built for [The One Percent Excuse bounty on make.fun](https://make.fun/bounty/u-pad1221-the-one-percent-excuse-81abf91a).
Try make.fun yourself: https://make.fun/r/wfjv7kgb
