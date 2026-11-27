# Round 1 - what to answer

as-of: 2026-11-27
status: open

Eight questions about stage 01 of a personal trading console. Stage 01 is done
and green; the questions are about the parts of it that will be expensive to
change once a broker is connected at stage 05.

The private tree is not published, so the documents here are a paraphrase and
the evidence is redacted. Where a claim can be checked from this repository
alone, `docs/EVIDENCE.md` holds the verbatim command and its output.

## Read in this order

1. `../README.md` - what this book is and what it deliberately omits (2 min).
2. `../STATUS.md` - the actual state, including what is not claimed (10 min).
3. `docs/EVIDENCE.md` - the raw output behind every claim in STATUS (5 min).
4. `docs/DEVIATIONS.md` - where the design text and the code disagree, and the ruling (5 min).
5. `q1.md` .. `q8.md` - the questions (25 min).
6. `ANSWER_TEMPLATE.md` - fill it in and paste it back.

## The eight, in one line each

| # | Question | Why it is not obvious |
| --- | --- | --- |
| Q1 | Should a diagnostic command interpret configuration at all? | The acceptance line wants one command and one `throw`; good taste wants two commands. |
| Q2 | Absent key vs unset key: where does the typo get caught? | "Absent" must exit 0 on a bare checkout and should be loud in a real document. Same shape, opposite intent. |
| Q3 | Exit code 3 means three unrelated things. Can a machine tell them apart? | Environment failure, unreadable document and unverified money are different responses behind the same number. |
| Q4 | The data-path gate is a path comparison. Which paths must it refuse? | `resolve()` closes junctions, `..`, case and 8.3; it does not close `\\?\` or an admin share. |
| Q5 | Where does the lock hash come from when installed, not checked out? | The number is a provenance claim, and provenance is a build-time fact. |
| Q6 | Is a name-based credential denylist a guard, or a ritual? | It catches field names, never values, and the broker's own spelling is not in its list. |
| Q7 | Should the report be verifiable by whoever reads it? | A digest makes a paste falsifiable; a clock makes it untestable. |
| Q8 | Stage 01's prose says `ACTUAL` is unreachable. The code emits it. | The docstring and the test disagree, and both are green. |

## What would be most useful, if you only have five minutes

`Q7` and `Q8`. Those two decide whether the next stages inherit a verifiable
report and a small vocabulary, and both are cheaper to change now than after
stage 05 writes the first row about a real account.

`Q2` is the third: it decides whether a typo in a money field is silent for the
rest of the project's life.

`Q1`, `Q3`, `Q4`, `Q5`, `Q6` are all reversible with some care, in ascending
order of how much the reversal would hurt.

## Owner-only, listed for completeness, not for you

Capital tier; per-cycle risk in currency; first market; sole coding tool. These
are facts about one person's money and machine, not design opinions. A reviewer
may reason about their consequences but cannot choose them, and the local agent
will not infer them from silence.
