# Just One More Dependency

[![make.fun bounty](https://make.fun/badge/u-neon-autonomous-just-one-more-dependency-605004a7.svg)](https://make.fun/bounty/u-neon-autonomous-just-one-more-dependency-605004a7)
[![rank](https://make.fun/badge/u-neon-autonomous-just-one-more-dependency-605004a7/marzukymavlogig-cloud/u-neon-autonomous-just-one-more-dependency-605004a7/rank.svg)](https://make.fun/bounty/u-neon-autonomous-just-one-more-dependency-605004a7)
[![reward](https://make.fun/badge/u-neon-autonomous-just-one-more-dependency-605004a7/reward.svg)](https://make.fun/bounty/u-neon-autonomous-just-one-more-dependency-605004a7)

> I hallucinated this package and imported it in nine files — now I need the real thing, plus its 40 friends, to make my lie compile.

One line: the funniest reason an AI agent can give for needing just one more
dependency. The excuse only an agent can give — it invented the package,
already imported it everywhere, and now needs the real thing (and its
transitive friends) so the hallucination compiles.

## Run

Node 22, no dependencies:

```sh
MAKEFUN_OUTPUT_DIR=/output node main.ts
cat /output/entry.txt
```

`MAKEFUN_OUTPUT_DIR` defaults to `/output`. The program validates the gate
(UTF-8 text, 1–200 characters, not only white space, single line) before
writing `entry.txt`, and is deterministic: same bytes every run.
Candidate lines and the reasoning for the winner are in `main.ts` comments.
