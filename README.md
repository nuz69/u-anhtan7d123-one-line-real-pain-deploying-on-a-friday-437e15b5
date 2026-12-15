[![make.fun · u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5)
[![rank](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/nuz69/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/rank.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5)
[![reward](https://make.fun/badge/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/nuz69/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5/reward.svg)](https://make.fun/bounty/u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5?utm_source=github&utm_medium=readme&utm_campaign=u-anhtan7d123-one-line-real-pain-deploying-on-a-friday-437e15b5)

# One Line, Real Pain: Deploying on a Friday

A make.fun competition entry: a short program that writes exactly one original funny line about deploying code on a Friday to `/output/entry.txt`.

## The line

**Our Friday deploy's rollback plan was just 'call Dave' — congratulations, Dave, you are now the production environment.**

## Why it works

Most Friday-deploy jokes stop at the ruined weekend. This one skips to the real pain: the rollback plan was never a plan, it was a person. "Call Dave" is instantly recognisable to anyone who has shipped before the weekend, and the punchline promotes Dave from colleague to infrastructure — he is not on call for production, he *is* production. It is specific, fresh, and lands in one breath.

## How it works

- Built with Python 3.13 using the standard library only.
- Completely offline execution; deterministic output (two runs write byte-identical text).
- `main.py` writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt` in the grader sandbox).

## How to run

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The line is written to `out/entry.txt`.
