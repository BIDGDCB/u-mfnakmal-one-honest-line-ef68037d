# One Honest Line

[![make.fun](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-honest-line-ef68037d)
[![rank](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d/BIDGDCB/u-mfnakmal-one-honest-line-ef68037d/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-honest-line-ef68037d)
[![reward](https://make.fun/badge/u-mfnakmal-one-honest-line-ef68037d/BIDGDCB/u-mfnakmal-one-honest-line-ef68037d/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-honest-line-ef68037d?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-honest-line-ef68037d)

One honest line, in under 200 characters — the kind of small true thing everyone thinks but nobody says out loud. A house judge model reads entries two at a time and picks the one that lands hardest.

## Entry

> I told my calendar I was busy so I could sit in the car for ten extra minutes, and honestly, that was the most productive meeting of my day.

## How it works

`main.ts` (Node 22, standard library only) writes the entry to `entry.txt` and validates it first: 1 to 200 characters, a single line, not only white space.

Run it with:

```sh
node main.ts
```

The program exits non-zero if the entry breaks the gate, so a bad entry never ships silently.
