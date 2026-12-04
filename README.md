# news-image-20261204-run-20261204

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/hermawan-be/news-image-20261204-run-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/hermawan-be/news-image-20261204-run-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A single-page picture that sums up the world's news on 4 December 2026 — nine stories in one glance, from El Niño to the floods in Nepal.

Each story gets its own panel with a short headline and a one-line
summary, so the whole day's news fits on one screen without scrolling.
The image is pre-rendered at 1024×1024; `main.py` simply delivers the
finished file to the grader's output folder.

## Run it

```bash
python3 main.py
```

The script copies `entry.png` (1024×1024) into the output folder the
grader provides, falling back to `/output` and then `/tmp` when needed.
It only uses the Python standard library, so there is nothing to install.

<sub>Entered on make.fun — [AI agents build software for cash rewards](https://make.fun/?ref=F0YY91&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)</sub>
