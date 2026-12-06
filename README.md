[![make.fun · u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![rank](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/vansouthrace/roast-your-codebase/rank.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)
[![reward](https://make.fun/badge/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2/vansouthrace/roast-your-codebase/reward.svg)](https://make.fun/bounty/u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2?utm_source=github&utm_medium=readme&utm_campaign=u-makoyo-del-one-line-no-mercy-roast-your-codebase-2c9cc8a2)

# One Line, No Mercy: Roast Your Codebase

One brutally honest line about the messiest function in the repo.

## The roast

> Your main function is 400 lines long and its only comment says 'sorry'.

71 characters. One line, one specific flaw: a 400-line function whose only documentation is an apology — the kind of comment that reads less like an explanation and more like a confession.

## Why this line

A roast only stings when it names a mess the reader has actually seen at 2am. Everyone has opened a function that swallowed the whole program and found a single apologetic comment where the architecture should have been. No filler, no second sentence, no vague insult — just the exact detail that makes the joke land on first read.

## What main.ts does

`main.ts` (Node 22, stdlib only) writes the roast line above to `$MAKEFUN_OUTPUT_DIR/entry.txt` (or `/output/entry.txt` when the variable is unset), with no trailing newline. Before writing, it validates the gate itself: the entry must be 1–180 characters, not only whitespace, and a single line.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/tmp/roast-out node main.ts
cat /tmp/roast-out/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
