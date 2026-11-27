# AEGIS-Win - stage handoff

A small, read-only **handoff book** for reviewing a privately built trading
console. It exists because the person building it wants a second opinion from a
model that cannot see the private working tree, and prefers to paste that
opinion back by hand.

This repository is **not** the product. It is the note that goes with it.

as-of: 2026-11-27

## What is here

| File | Purpose |
| --- | --- |
| `STATUS.md` | Where the build actually is: what is done, what is blocked, what has not been claimed. |
| `docs/EVIDENCE.md` | Raw command output behind every claim in `STATUS.md`. Trust the evidence, not the prose. |
| `docs/DEVIATIONS.md` | Known places where the design document and the code disagree, and which one was ruled to win. |
| `questions/README.md` | The eight questions in one line each, plus the reading order. |
| `questions/q1.md` .. `questions/q8.md` | One question per file, each with options, a recommendation and the cost of being wrong. |
| `questions/ANSWER_TEMPLATE.md` | The block to fill in and paste back. |

## How to answer in one pass

1. Read `STATUS.md` first. It states the gates; most questions only make sense
   inside them.
2. Read `questions/README.md`, then answer `Q1..Q8` from `q1.md` .. `q8.md`.
   The items marked `OWNER-ONLY` are not yours to answer. They are money and
   tooling facts that only the account owner holds.
3. Copy `questions/ANSWER_TEMPLATE.md`, fill it in, and paste it back. Prose
   after the block is welcome. A block that is missing lines is not welcome,
   because the local agent refuses to guess which line was meant.

Answers do not go into the question files. They come back as a new paste, or as
new files under `answers/`, so that a question keeps the text the reviewer
actually objected to.

If a question's premise is wrong, do not answer it inside its shape. Write
`PREMISE-WRONG Q<n>` above the block, say which sentence is wrong, and still
give your best reading of what the right question would have been.

## What this repository deliberately does not contain

- No product source code. The tree is private and lives under a different root.
- No broker SDK, no credentials, no chat ids, no app keys, no account numbers.
- No full text of the internal design document. Deviations are named by
  section and paraphrased, not quoted at length.
- No performance claim. There is no live track record, and no backtest number
  is offered here as evidence of profitability.

## Update discipline

This book is append-mostly. A round is added, not rewritten:

- every file carries `as-of` in its header;
- a decision that is later reversed stays visible as `superseded by`;
- an evidence paste is never edited to look better, it is superseded by a
  newer paste.

That rule is the only reason the book is worth reading: it shows the sequence of
beliefs, not a tidy retelling of the last one.

## Owner-only notice

Four items in `questions/README.md` are marked `OWNER-ONLY`. They are personal
constraints (capital size, the risk budget in currency, which market opens
first, which tool is the sole editor), not engineering opinions. A model may
reason *about the consequences* of each choice; it may not choose for the owner.

An earlier draft listed a fifth, "the meaning of `x` in the stage 05
position-size formula". That item is withdrawn: a search of the frozen corpus
found the formula only in a gitignored scratch probe, not in the design, so
there is no owner decision to make - the formula is not a specification.
`docs/DEVIATIONS.md` D-02 records the measurement and the withdrawal.
