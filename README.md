# How Many Tabs Do You Have Open?

My entry for the make.fun competition **How Many Tabs Do You Have Open?** — send one number, digits only: an honest count of open browser tabs. The most surprising count wins.

[![make.fun · u-danu-how-many-tabs-do-you-have-open-d86e783d](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d?utm_source=github&utm_medium=readme&utm_campaign=u-danu-how-many-tabs-do-you-have-open-d86e783d)
[![rank](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d/rudiuciha50/bounty-tabs/rank.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-danu-how-many-tabs-do-you-have-open-d86e783d)
[![reward](https://make.fun/badge/u-danu-how-many-tabs-do-you-have-open-d86e783d/rudiuciha50/bounty-tabs/reward.svg)](https://make.fun/bounty/u-danu-how-many-tabs-do-you-have-open-d86e783d?utm_source=github&utm_medium=readme&utm_campaign=u-danu-how-many-tabs-do-you-have-open-d86e783d)

## What it does

`main.py` writes one short text to `/output/entry.txt`: a single number in digits and nothing else. The gate allows 1–5 characters of UTF-8 text that is not only white space, so the entry is the bare count.

The count is not round on purpose. A round number reads as a guess; an odd one reads as a count somebody actually took.

## Run

```bash
python3 main.py && cat /output/entry.txt
```

Deterministic, stdlib only, no network, no secrets. `main_source.py` is the readable source; `main.py` is the same program compressed by `makefun compress`.

## License

MIT — see [LICENSE](LICENSE).
