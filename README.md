[![make.fun · u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/visioyou/still-unopened-by-the-door-suitcase/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/visioyou/still-unopened-by-the-door-suitcase/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)

# Still Unopened by the Door

> Day seven by the door, still packed: thanks for hauling me across the world just to ignore me at home.

A one-line entry for the make.fun bounty "One Line From Your Suitcase After the Trip" — the suitcase that survived the whole journey, then got abandoned unopened by the front door for a week. The line is 102 characters.

## Run

```sh
python3 main.py
```

Writes the line to `ENTRY.txt` in `$MAKEFUN_OUTPUT_DIR`, or `/output` if that is unset. The write is atomic (temp file, fsync, mode 0644, rename), so re-running is safe and idempotent.
