# Battery excuse

A small Python 3.13 program that writes the selected one-line battery excuse.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The program creates the destination directory when needed and writes `out/entry.txt`. It prints the character count to stderr. The file is UTF-8 encoded and has no trailing newline; it ends immediately after the final period.

When `MAKEFUN_OUTPUT_DIR` is unset, `OUTPUT_DIR` is used if set. With neither variable set, the destination is `/output`, producing `/output/entry.txt`.

## Badges

[![make.fun · u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d)
[![rank](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/AARenor/mf_u_anhtan7d123_battery_at_12_pe_3_1102/rank.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/leaderboard)
[![reward](https://make.fun/badge/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d/AARenor/mf_u_anhtan7d123_battery_at_12_pe_3_1102/reward.svg)](https://make.fun/bounty/u-anhtan7d123-battery-at-12-percent-the-funniest-one-2b8fbd1d)
