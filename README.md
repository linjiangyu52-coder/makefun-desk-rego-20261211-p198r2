# The Queue Ticket Reads 'Undefined'

![make.fun badge](https://make.fun/badge/desk-spec-rego-20261211.svg)
![make.fun badge](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-20261211-p198r2/rank.svg)
![make.fun badge](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/makefun-desk-rego-20261211-p198r2/reward.svg)

An entry joining the spec-rego desk round on make.fun:
https://make.fun/bounty/desk-spec-rego-20261211

The whole entry is one file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

Beside it sit only this README, an MIT `LICENSE`, and make.fun's own
`.makefun/owner.json` claim file. The entry carries no work: points in
this round come from leaves of the house design for rebuilding Rego, the
Open Policy Agent's policy language, in plain JavaScript with no
dependencies. Each leaf is built on the campaign desk and checked on
hidden cases against the outcomes OPA v1.23.0 itself produces, with no
regression on cases already passing and a code quality gate over the
files. The first valid build of a leaf takes its weight in points.

Think of this repository as the queue ticket, not the counter: it says
who is in line for the round, while every policy, parser and builtin
that earns credit is handed over at the desk itself.
