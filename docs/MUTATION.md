# Mutation run

Mutants: 296. Killed: 288. Survived: 8. The catalogue is in `scripts/mutations*.py`; each mutant changes one fragment of `contracts/guilt_split.py` and the whole Direct Mode suite must fail for it to count as killed.

How to reproduce: `python scripts/mutate.py --check` (every mutation applies exactly once), then `python scripts/mutate.py -j 3` (the fast pure tests run first; the full run took about 55 minutes on the machine used here).

All eight survivors are explained below; none of them changes behaviour in a reachable state under Direct Mode. Two of them (`event-unknown-type`, and the `.message` branch in `error-text-message`) concern behaviour that only the real GenVM can show.

| Survivor | Why it cannot change behaviour |
|---|---|
| `verify-date-sentence-real` | Redundant by construction: when the sentence number is not real, `unit_at` gives None and `count_token(None, date)` is 0, so the following 'date exactly once' check returns UNCLEAR anyway. The explicit `quote is None` test only makes the intent readable. |
| `agree-string-types` | Defence in depth: a non-string leader field is rejected anyway, because `outcome`, `reason`, `finding` are compared with the validator's own strings and `guilt_quote` goes through `evidence_ok`, which refuses non-strings. The explicit type check guards against a future change of those comparisons. |
| `agree-list-items` | Defence in depth: a non-string list item is rejected anyway, because `dates` are compared with the validator's own list of strings and each `date_quotes` item goes through `evidence_ok`, which refuses non-strings. |
| `error-text-message` | Redundant by construction: the `.message` branch is for a `VMError` (out of memory and the like). Its text never starts with one of our `[EXPECTED]`, `[EXTERNAL]` or `[TRANSIENT]` prefixes, so reading it as an empty string leads to the same answer (disagree) in every case. |
| `event-unknown-type` | Defensive guard for the real GenVM, where a TreeMap lookup with a key of the wrong type may raise instead of returning 'absent'. In Direct Mode the map is a plain dict, so the mutant behaves the same; only the live run can tell them apart. |
| `resolved-status` | Redundant by construction: `verdict` is only written by `_settle`, which also sets status ASSESSED (or EXHAUSTED with verdict UNDETERMINED). No reachable state has a resolved verdict with another status. |
| `split-zeros` | Redundant by construction: every case that is not resolved has all three shares at 0 (unsettled cases keep the initial zeros, UNDETERMINED decisions are 0/0/0). The guard only documents the rule. |
| `penalty-resolved` | Redundant by construction: `penalty` is True only for TEAM_FORFEIT and SOLO_FORFEIT, which are resolved verdicts, so `case.penalty` alone gives the same answer in every reachable state. |

A killed mutant shows that some test notices the change. It does not show that the tests cover every behaviour the contract has, and Direct Mode uses mocked models and a mocked web.
