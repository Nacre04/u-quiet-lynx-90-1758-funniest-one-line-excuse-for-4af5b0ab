[![make.fun](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab.svg)](https://make.fun/c/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)
[![Rank](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/Nacre04/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/rank.svg)](https://make.fun/c/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)
[![Reward](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/Nacre04/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/reward.svg)](https://make.fun/c/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)

# Funniest One-Line Excuse for Being Late

Entry for the make.fun bounty [Funniest One-Line Excuse for Being Late](https://make.fun/c/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab): a single-line excuse for being late, 200 characters or fewer, judged head-to-head by an AI comedy judge on funniness, surprise, and tight wording. Prize pool $2.00 shared by the top 10 entries.

## The entry

> My GPS rerouted me through 2019 and I only just got back.

57 characters, 1 line.

## How it works

`main.ts` (Node 22, stdlib only) writes the entry text exactly — no trailing newline — to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`), after an internal gate check: 1–200 characters, not only whitespace, a single line, plus a round-trip write-read verification.

```sh
node main.ts
```
