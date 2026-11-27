# Deviations

Places where the frozen design text and this implementation disagree, what was
ruled, and why. Every entry is one of three kinds:

- **OURS** - the code broke a rule the design text states. Needs a fix or an
  explicit, recorded exception.
- **THEIRS** - the design text contradicts itself, or contradicts the artefact it
  is describing. Needs a ruling, then the ruling becomes the baseline.
- **DRIFT** - the same object has two names in different documents. Harmless
  alone; a bug magnet once a symbol, a column or an error code has to pick one.

A deviation is never quietly corrected. It gets a line here, and the newer
ruling supersedes the older one without deleting it.

as-of: 2026-11-27

---

## BLOCKING

These stop stage 02 from being written. Nothing marked BLOCKING may be guessed at
by a coding agent, no matter how small the guess looks.

### D-01. The ledger name `FUTU_PAPER` does not exist in the code

**Kind:** DRIFT. **Status:** RULED (code wins).

The design atlas names three ledgers `FUTU_PAPER`, `ZA_SHADOW`, `ZA_ACTUAL` in
four places - the reconciliation section, the proposed-event DTO, the shadow-fee
note, and the page breakdown for stage 09.

The existing `aegis_v3` implementation uses `FUTU_SIM`, and it uses it as a
`CHECK` constraint value inside the schema:

```sql
ledger TEXT NOT NULL CHECK (ledger IN ('FUTU_SIM', 'ZA_SHADOW', 'ZA_ACTUAL'))
```

A `CHECK` value is not a rename. Changing it means a migration for every row
already written, plus every query, index and report that names the literal.

**Ruling: `FUTU_SIM`.** The code is the authority because it is the only artefact
that can prove which name was actually used by a stored row. The atlas is
paraphrase, and paraphrase loses spelling first.

**No alias is to be introduced.** A `FUTU_PAPER = FUTU_SIM` alias would make both
spellings valid forever, which is worse than either name alone. Stage 02's DDL
comment records the deviation in one line; that is the whole mitigation.

**Consequence for a reviewer coming from the atlas:** anything labelled
`FUTU_PAPER` in the design text is `FUTU_SIM` here. Read it as a synonym and stop.

---

### D-02. The `05` position-size formula is not in any frozen artefact

**Kind:** DRIFT (re-sourced). **Status:** CLOSED / UNSUPPORTED as a deviation.

This entry previously read as a THEIRS defect: it quoted a budget line

```
R = min(1%, min(0.99x, 0.015xN) x N) + stamp_duty
```

and ruled that the frozen design was dimensionally incoherent because `0.99x`
and `0.015xN` sit under one `min`, and because the outer `1%` is a ratio compared
against a currency amount.

That ruling was wrong, and the way it was wrong is worth keeping.

**The line is not in the design.** It occurs in exactly one place on this disk:
`D:\AI_Projects\AgentOne\tools\probe_budget_tmp.py`, line 5 (with the exercised
form at line 62). That file is matched by `.gitignore:115`, has no commits, and
its docstring says it *de-dimensions* an earlier draft of the `05` budget "before
any code trusts it". Its mtime is 2026-11-25 11:13 - one day **before** the atlas
SVG was rendered (2026-11-26 18:05). So it is not a transcription of the frozen
design; the frozen design is later.

Grepping the frozen corpus settles it. Counts are substring occurrences, measured
with a script rather than read by eye:

| corpus | `0.99` | `0.015` | `stamp_duty` | `0.0099` | `1.99` |
| --- | --- | --- | --- | --- | --- |
| `s81\doc_D*.txt`, 16 docs | 0 | 0 | 0 | 0 | 0 |
| atlas SVG text, 176 405 chars | 0 | 0 | 0 | 0 | 0 |
| `AgentOne\Design.md` | 0 | 1 | 0 | 3 | 4 |
| `AgentOne\tools\probe_budget_tmp.py` | 4 | 4 | 1 | 0 | 0 |

`176 405` is not the file size and not a character count of the page. It is the
length of one string: the inner text of all 3 680 `<text>` elements, in document
order, joined with `\n`, with XML entities left encoded. That is 172 726 chars of
text plus 3 679 separators, and the sum checks. Two other conventions give
two other numbers - decode the entities first and the same LF-joined string is
167 781 (the encoded surplus is 8 624 chars); keep the entities encoded but join
with no separator and it is 172 726; decode and join with no separator and it is
164 102. No token count moves between any of them: all five in the table are 0
either way, and the one non-zero name measured in the same pass (`R_cycle`, 1 hit
in `doc_D02`) is 1 either way.

The `0.015`/`0.0099`/`1.99` hits in `Design.md` are all one line, `:142`, and it is
the **fee** object `f_US(q, N) = max(1.99, min(0.0099 x q, 0.015 x N))` - currency
against currency, dimensionally sound in the document itself, and not a risk
budget. `Design-gemini-V3.md:65` carries the same fee object once
(`0.015`=1, `0.0099`=1, `1.99`=1) and also no `0.99` and no `stamp_duty`, which is
why it is a second row and not a second source. `Design.md` has no `0.99`, no
`stamp_duty` and no `min(1%`. Section numbers
there run 1, 2, 3, 4, then jump to 8: the probe's heading `05` refers to a section
that the design document this tree actually holds never had.

`0.99`, `0.015` and `stamp_duty` appear together in exactly one file on this disk
**as of the probe's mtime** - 2026-11-25 11:13, before this book existed - and
that file is the probe. Measured again on 2026-11-27 the count is three, because
the only other two hits are `docs/DEVIATIONS.md` and `STATUS.md` quoting the line
back at you. A grep a reader runs today will therefore find the probe plus two
citations rescoped to this book; it will not find a fourth file.

The probe is also not a faithful transcript of the diagram. Its `main` prints the
values `shown()` actually returns, then narrates a *different* pair in prose:

```
shown(0.05, 100000) -> 4950.0      the prose calls this "2467.5"
shown(12.0, 800)    -> 9504.0     the prose calls this "3840"
```

The prose numbers are hard-coded string literals on lines 69-70; they are not
computed, and no assertion in the file compares them with `shown()`'s return value.
`shown()` is printed on lines 67-68 and then only narrated. Every
`assert` below belongs to the currency half - `4950` and `9504` are never checked -
so the "diagram line" output is a memory of an earlier draft of the arithmetic and
not a measured claim, while the `budget()` results are.

Only the second block - `budget()`, which is all currency - actually runs against
assertions, and those are the numbers worth keeping:

```
200 sh, 100 -> 95: cap 1000.00 need 1313.42 slack -313.42   (naked stop loss
                    exactly equals the 1% cap, yet the costed need exceeds it)
100 sh, 100 -> 95: need  656.71  ok
1000 sh, same stop: need 6567.12 ok False
1 sh, 0.5 stop: naked 0.5000 need 0.9421  ok
```

That block is a sound arithmetic result for a *given* sizing rule: charging the
gap haircut and the round-trip cost to the same budget as the stop distance tightens
the position by about a third relative to a naked 1% test. It remains a probe
finding, not a specification. Nothing in the frozen artefacts defines
`RISK_PER_TRADE = 0.01` or `GAP_HAIRCUT = 0.25` as product constants (grep: 0 hits
for both in `s81\doc_D*.txt` and 0 in the SVG), and the `05` *section* is
`aegis_v8_tasks\05.md`, which is Futu read-only reconciliation - `doc_D10:3-6`,
`阶段 05：Futu 只读对账、归属与会计` - not position sizing.

**The atlas does state the budget constraint, and it states it as an
inequality.** `doc_D02:196-197`:

> quantity search ... `P_cap` the allowed entry price ceiling, `P_stress` a
> explicitly frozen stress exit price, `F_round(q)` a conservative round-trip fee
> for the channel and effective date; the stress-loss constraint is
> `q * max(P_cap - P_stress, 0) + F_round(q) <= R_cycle`; this is a planning stress
> scenario only - an actual gap, delay, fee or non-fill can lose more than budget.
> **When the stress model or the fee is unknown, do not assume zero and let it
> through.**
>
> `doc_D02:198` - q is a positive integer share count; US per verified whole share,
> HK per lot; choose a q satisfying every constraint; no positive feasible q means
> no intent is created, and `q=0` is not an order.

That is a *constraint*, not a closed form for `R`: `R_cycle` enters as a supplied
ceiling, exactly as `Design.md:161` and `Design-gemini-V3.md:71-82` say. The probe
line instead *computes* a budget from `x`, `N` and a 1% arm. Those are different
objects, and the probe's version is the one no frozen artefact endorses.

**Ruling:** superseded, and this entry is now closed as a mis-sourcing rather than
as a design defect. The frozen design is coherent on this point and is the
baseline. The probe line is scratch and is **not** a deviation to repair.
`R_cycle` stays `UNSET` for the ordinary reason - the owner has not chosen the
number - and stage 02 may not derive it from `min(1%, ...)` or from any of the
probe's constants. If stage 02 needs the constraint, it implements
`doc_D02:196-197` with `R_cycle` supplied, not this script.

**Why keep the entry at all:** because an earlier draft of this very document
called the design "dimensionally broken", quoted a `4x` spread, and asked the
owner for a ruling they did not owe anyone - all three reconstructed from memory
of a scratch file. That is the failure mode this file is meant to prevent: a
reviewer rebuilding a source from memory and then reporting the memory's bugs as
the source's. The correction is recorded rather than deleted so the next reviewer
sees the mistake, an itemised list of which claims did not survive, and the rule
that would have caught it - *a sentence of the form "the document says X" is
written after locating X, not after remembering X.*

---

### D-03. B0 parameter set: the atlas and the old YAML disagree

**Kind:** DRIFT with a real correctness consequence. **Status:** RULED (atlas wins),
remediation outstanding.

`aegis_v3/config/strategy_b0_v3_0_0.yaml` carries:

```
trend_sma: 200      pullback_sma: 50      min_weeks: 30
```

The atlas B0 definition carries:

```
SMA30w > SMA30w_(k-4)     >= 34 complete weeks
SMA20d     ATR14     low5
stop 2.5 * ATR           chase 0.5 * ATR      exit 3 * ATR or 60 days
```

These are not two parameterisations of one rule. They are two rules that share a
name, and a backtest run under the first says nothing about the second.

**Ruling:** the atlas is the baseline, because it is the document the owner
commissioned on 2026-11-26 and the yaml predates it.

**Remediation (not done):** rename the yaml to `b0_legacy_v3_0_0.yaml`, and put
its required disclaimer at the top, in the file rather than in a commit message:

> Parameter set not shared with `b0_demo`. Statistics produced under this set must
> never be compared with, pooled with, or presented alongside statistics produced
> under the atlas B0 definition.

Until that line is in the file, the file stays where it is and nothing reads it.

**Second half:** the 30-week demo window was chosen to avoid the 2024-06-10
NVDA 10:1 split. Over 30 weeks, zero splits occur in the nine-symbol set, so the
demo needs no split handling. That is a *window* property, not a *system* property.
The 200-week version does contain splits, so the demo's statistics must
carry an explicit line: "this parameter set has zero split events by
construction; it is not evidence that split handling works". Otherwise the
absence of a split bug in the demo is read as the presence of split correctness.

---

## RISKS

Recorded, not yet resolved. None of these prevents writing stage 02; each one
gets more expensive every stage it is deferred.

### D-04. `metrics.cycle_stats` has no interval, and the atlas forbids the naive one

**Kind:** OURS (omission). **Status:** OPEN.

The function reports a point win-rate and nothing else. The atlas asks for a
Wilson 95% interval, and then immediately narrows it in three ways:

1. **The denominator may not be `N_eff`.** Using the effective sample size to
   compute a Wilson interval is the standard mistake; it produces an interval
   that looks honest and is too narrow, because `N_eff` already absorbed the
   dependence the interval is meant to express.
2. **The block length must be pre-frozen.** Any block bootstrap needs a block
   length chosen before seeing the data. Choosing it after is a knob.
3. **The interval assumes independent cycles, which overlap-holding cycles are
   not.** Cycles whose positions overlap in time share market moves. A win-rate
   interval over them is not a statement about independent trials.

So the atlas's own order is: report the point estimate, and - until the
cross-block dependence is measured - **label the interval unavailable**.

**Consequence:** printing a Wilson interval now, with `n` = cycle count, would be
wrong in the direction that flatters. A too-narrow interval on a win rate reads as
"confident", which is the one error this project must not make in public.

**Not blocked on a decision.** It is blocked on work: measure the cross-block
dependence, freeze a block length in `docs/`, and only then compute.

### D-05. `edge_t264` naming - UNSUPPORTED

**Kind:** was recorded as DRIFT. **Status:** CLOSED / UNSUPPORTED (the name
does not exist in the corpus).

An earlier draft of this entry claimed the atlas uses `edge_t264` once, `t`
(close-formed candidate) elsewhere, and a third spelling in the stage 06 file.
That claim does not survive a grep. Measured over `s81\doc_D*.txt` and over the
extracted SVG text:

| token | `s81\doc_D*.txt` | SVG text |
| --- | --- | --- |
| `edge_t264` | 0 | 0 |
| `t264` | 0 | 0 |
| `T264` | 0 | 0 |

What the atlas actually names is `edge_t` (`doc_D02:171`, defined as
`technical_cond_t AND NOT technical_cond_(t-1)`) and `technical_cond_t`
(`doc_D02:170`). The `t264` suffix was never in the source; it was my own
shorthand for "the t=264 case", and over three rounds of notes it hardened into
something I then reported as a defect in a document that never contained it.

There is no drift to rule on, and no third spelling to reconcile. The names to
use are the ones in `doc_D02:170-171`. Closed, unsupported, and the failure mode is
the same as D-02's: a memory transcribed as a citation.

### D-06. `n = W + W + Z` in the trade-count section - UNSUPPORTED

**Kind:** was recorded as THEIRS. **Status:** CLOSED / UNSUPPORTED.

An earlier draft quoted the atlas as stating `n = W + W + Z` in one place, and
built a speculation on it - a typo for `W + L + Z`, or a sub-population `W` meant
to be split, or a trade count off by one bucket.

That string is not in the corpus. Measured: `W + W + Z` -> 0 hits, `W+W+Z` -> 0
hits, `W + L + Z` -> 0 hits, across `s81\doc_D*.txt` and the extracted SVG text.
The atlas does not write the trade count as an algebraic sum of win/loss/zero
buckets anywhere this project has to reproduce.

So there is nothing to reconcile, and - importantly - nothing that
was ever "wrong by one bucket". The local agent's trade count was not silently
disagreeing with a documented formula; it had been described here as disagreeing
with a formula I had invented while writing the entry.

Both D-05 and D-06 are kept in CLOSED rather than deleted because the pattern they
share is the one worth remembering: **a citation-shaped object that was never a
citation.** A name in a table, a formula in a sentence, a `W + W + Z` with a
plausible sign of a typo - each reads as evidence of something someone else wrote,
and each was mine.

### D-07. Document size disagreement

**Kind:** DRIFT, cosmetic. **Status:** CLOSED / NOT A DEVIATION (two different documents).

D01 advertises a deliverable pair:

| line | file it names | size it states |
| --- | --- | --- |
| `doc_D01:12` | `aegis_win_v8_1_final_v7_style_hires.png` | `4960 x 12680` |
| `doc_D01:14` | `aegis_win_v8_1_final_v7_style.svg` | `2480 x 6340` |

That pair is internally consistent: `4960 = 2 x 2480` and `12680 = 2 x 6340`, so the
PNG is exactly twice the SVG on both axes and the aspect ratios agree to four
decimals (0.3912 both). Nothing is wrong with the document's arithmetic.

What is wrong is the comparison an earlier draft of this entry made. It read
`doc_D01:14`, then measured the SVG in `resources\`, and reported a mismatch. But
that is a different file:

| on disk | bytes | mtime | dimensions |
| --- | --- | --- | --- |
| `resources\aegis_v8.1.png` | 7 989 824 | 2026-11-26 15:31 | 4960 x 12680 |
| `resources\aegis_v8_1_all_md_visual_atlas.svg` | 1 154 249 | 2026-11-26 18:05 | `viewBox 8640 52722` |
| `resources\feem_88D9C_2026-11-26_4942826215121934704.png` | 30 515 797 | 2026-11-26 16:53 | 8640 x 52722 |

Neither name in `doc_D01:12`/`:14` exists anywhere on this disk - a recursive search of
`D:\AI_Projects`, `D:\WorkSpace`, `Downloads`, `Desktop` and `Documents` returns nothing -
but the hires PNG *size* matches the PNG that does exist to the pixel. So the diagram
pair D01 describes is real; it is just filed under names D01 did not use.

The atlas is a **different artefact**, and its own `<desc>` says which one: "16
design and implementation Markdown documents, fully expanded in document number and
panel order". It is the text of sixteen documents set on one sheet, not the seven-layer
diagram. Comparing a text atlas against a diagram's pixel size is a category error, and
that is the whole of D-07.

So the two ratios an earlier draft computed are both true and both meaningless:

| ratio | width | height |
| --- | --- | --- |
| atlas SVG / the SVG `D01` names | 3.48 | 8.31 |
| atlas SVG / the PNG on disk | 1.74 | 4.16 |

A 3.48x / 8.31x anisotropy is not evidence of a broken re-render. It is evidence that the
two files hold different amounts of different things.

**One thing that does survive, and is worth a line:** `viewBox 8640 52722` is exactly the
pixel size of the 30 MB PNG sitting beside it. The atlas SVG is not a trace of that
PNG - it has 3 680 `<text>` elements, 458 `<rect>`, 7 `<path>`, no `<image>`, no
`data:image`, no base64, and no `@font-face`, so its text is real text at two declared
families. But the two files share a canvas to the pixel, and a reader who assumes
"vector therefore resolution-independent, therefore identical at any size" will find
that 3 680 hand-placed text nodes do not reflow. The atlas is a vector file with raster
layout. Which direction the canvas was copied in is not knowable from the files - the
PNG is 72 minutes older (16:53 vs 18:05) but nothing records what it was rendered from,
and the SVG carries no generator metadata.

Effect on this handoff book: none. No claim here rests on any of these pixel
dimensions. Closed: not a deviation. The earlier "2x the panel grid" reading was wrong on
both axes (read off one) and wrong on subject (it compared a text atlas to a
diagram).

No decision needed.

---

## CLOSED

Deviations that were found, ruled on, and implemented. Kept because the ruling is
the useful part - a future change that reopens one of these should have to argue
with the reason, not rediscover the symptom.

### D-08. Paper sizing opened without a per-cycle risk

**Kind:** OURS. **Status:** CLOSED.

`paper_sizing_allowed` was `paper_capital is not None`. A paper capital alone does
not yield a share count: there is no per-share risk to divide by. The gate would
have reported "paper sizing allowed" and then the sizer would have had to invent a
risk or divide by zero.

**Ruling implemented:** paper sizing requires paper capital **and** per-cycle risk
**and** a verified commission schedule. Drawdown is still not required for paper
- no real money moves - and FX/tax are still not required for paper, because as of
stage 09 a paper fill is modelled net of commission only.

**Why this is worth a line:** the bug is a *gate that is more permissive than the
computation behind it*. Those never fail a test that only asserts the gate opens
in a good case, and they always succeed in opening when the operator is in a
hurry.

### D-09. `REASON_DATA_PATH` was defined but never wired

**Kind:** OURS. **Status:** CLOSED in the code, half-open in the prose.

The constant existed, was exported, and appeared in no branch of
`_profile_reasons`. Nothing failed, because nothing tested that a data root inside
the source tree actually closes the gate - the test asserted the constant's
*value*, which is trivially true.

A second defect lived in the same branch's prose, and it is the one worth the
paragraph. `_data_path_isolated`'s docstring justified itself with "one has already
been seen in this repository" - naming an incident that a `git log --all
--diff-filter=A` over `*.sqlite3`, `*.sqlite`, `*.db`, `*.bak` and `market.*` in
`D:\AI_Projects\AgentOne` does not contain. No commit in that checkout's history has
ever added a database file. The gate is still correct: a committed database is a real
failure mode, `data/` is ignored at `.gitignore:44` and the seven file patterns at
`:46-52` are why, and an untracked `data\market.db` exists right now. But the
justification was a *told* incident, not a *measured* one, and a docstring is not
allowed to remember things.

**Ruling implemented, and one part is not.** `_profile_reasons` calls
`_data_path_isolated` and appends the reason; a test injects a data root under
`source_root` and asserts the reason appears and `ready is False`. That half is
wired and tested.

The other half is not. This entry used to claim the docstring "keeps the failure
mode and drops the anecdote". Re-read today, `diagnostics.py:180-182` still
says it verbatim:

```
A database written next to the sources gets committed by accident (one has
already been seen in this repository), and a committed database makes the
runtime state look reproducible when it is not.
```

So the anecdote survives, in the one place a future reader is most likely to
trust it - a docstring, which is written in the voice of someone who was there.
The rule this entry exists to record is therefore not satisfied by its own
subject: a sentence of the form "one has already been seen in this repository" is
written after locating the commit, and no commit has been located. It should be
rewritten to say what is measured - a database written beside sources *would* be
committed, because `.gitignore` ignores `data/` and not `src/` - and the anecdote,
which is true of no checkout on this disk, deleted.

**Why it is left standing for this round rather than patched:** the fix is in the
product tree, not in this book, and the product tree is at a green 76 tests with a
frozen stage 01. Editing a docstring is a zero-test-delta change that a reviewer
of this book cannot verify anyway. Recording it here is the honest move; the
reason the honest move is also the *cheap* one is the next paragraph.

The docstring's *claim* is right - a database written beside sources is a real
failure mode, and `data/` being ignored at `.gitignore:44` (with the seven file
patterns at `:46-52`) is why the gate is worth having. Only its *evidence* is a
story: "one has already been seen in this repository" names an incident that no
commit in that checkout's history contains. That distinction - right claim, told
evidence - is worth keeping visible rather than smoothing over, because it is the
same defect D-02 and D-05 were closed for, and in this case nobody had looked.

### D-10. `environ: Mapping = None` mutated as if it were a mapping

**Kind:** OURS. **Status:** CLOSED.

`_proxy_reasons` called `environ.get(...)`. When `probe_environment()` was called
without an `environ` argument, the dataclass default `None` went straight through
and raised `AttributeError`.

It passed CI because every test that touched proxy behaviour injected an
`environ`. The tests were exercising the code path they had written, not the code
path the default had written.

**Ruling implemented:** the field is `dict[str, str]` with
`field(default_factory=dict)` - a per-instance empty mapping, not a shared `None`
and not a mutable module-level default.

### D-11. `SizingMode` serialised as the class name

**Kind:** OURS. **Status:** CLOSED.

`class SizingMode(str, Enum)` - the Python < 3.11 idiom - makes
`str(SizingMode.PAPER)` return `"SizingMode.PAPER"`. Because the member is a
`str` subclass, `json.dumps` accepts it, and the wrong string goes out without any
error at all.

**Ruling implemented:** `StrEnum`. And because "the enum looks right" is not
evidence, the test asserts the serialised JSON value, not `str(member)` on an
already-fixed member.

### D-12. The credential guard rejected its own audit field

**Kind:** OURS. **Status:** CLOSED.

The guard scans key names for `credential`; the report carries an audit field named
`credential_fields_in_output` stating which credential-shaped keys were seen and
dropped. Every report therefore raised `CredentialLeakError` on itself - the guard
was correct on the letter and wrong on the intent, and the first run of the
diagnostic proved it.

**Ruling implemented:** `AUDIT_METADATA_KEYS` exempts the audit field by exact
name, not by prefix. A prefix exemption (`credential_*`) would have let
`credential_password` through, which is the actual leak.

This is the one entry where the fix is a whitelist, and the reason it is safe:
the whitelist is a single literal, tested in both directions - the audit field is
allowed, and a lookalike is refused.

### D-13. A missing config document exited 2

**Kind:** OURS. **Status:** CLOSED. **See also:** Q1, Q2 and Q3.

Inherited from the earlier reading of the task text: "no risk and no capital set
-> configuration unfinished -> 2". That reading is right about the *gates* and
wrong about the *code*. The stage 01 acceptance line runs the diagnostic in a
fresh repository, before any config file exists, and throws on a non-zero exit.

**Ruling implemented:** exit keys off *whether a document was supplied*, not off
*whether every decision inside it was made*. Bare -> 0 with all gates closed;
supplied and unfinished -> 2.

The subtle cost, and the reason this entry is not just a changelog line: the
`UNSET`-in-document case and the empty-document case were both "not complete", so
they were easy to conflate. They now behave differently, and the test that
separates them is the only thing keeping them different.

### D-14. `_is_sha256` accepted non-ASCII digits

**Kind:** OURS. **Status:** CLOSED.

```python
all(ch.isdigit() or ("a" <= ch.lower() <= "f") for ch in text)
```

`str.isdigit()` is true for the fullwidth `U+FF15` and the Arabic-Indic `U+0660`.
A 64-character string of those therefore passed as a SHA-256, and the report
claimed a lock digest for a lock that had never been hashed.

Invisible in the passing suite: every real digest is ASCII, so the bug only ever
fired on a fake, and no one was testing a fake.

**Ruling implemented:** an explicit ASCII hex-digit set, and a test that a
64-character fullwidth/Arabic-Indic string is reported `LOCK_SHA_INVALID`.

The general form of this bug - a *validator that accepts a superset because the
predicate was convenient rather than exact* - is worth watching for. `isdigit`,
`isalpha`, `isalnum` all have Unicode profiles far wider than the name suggests.
