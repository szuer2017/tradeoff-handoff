# Status

as-of: 2026-11-27
scope: stage 01 of 10 (environment lock + offline diagnostics + type contracts)
verdict: **stage 01 code complete and green; stage 02 not started; no executable
share count exists and none can exist yet.**

---

## 1. What the product is

A personal trading console. One operator, one machine (Windows), long-only US
equities, a small number of symbols. It is not a fund, not a service, not a
strategy marketplace. Every design decision below follows from that: when the
user count is one, "just add an override" is how you lose the money.

The design document splits it into ten stages. The first one is deliberately
boring: prove which interpreter you are running, prove the database can do
full-text search, and freeze the vocabulary (what `UNSET` means, what states an
order can be in). No market data, no broker, no orders.

## 2. Where the build actually is

| Stage | Name | State |
| --- | --- | --- |
| 01 | Windows env, offline diagnostics, Decimal + state DTOs | **done, 76 tests green** |
| 02 | Two databases, immutable snapshots, recoverable transactions | not started |
| 03 | Calendar + Bar/Quote separated-state data | not started |
| 04 | Core Actor, durable pause, iPhone recovery | not started |
| 05 | Futu read-only reconciliation, attribution, accounting | not started |
| 06 | B0 rule, conservative backtest, freeze, holdout, shadow | not started |
| 07 | Adapter offline safety + engineering paper probe | not started |
| 08 | Human-authorized single-champion forward simulation | not started |
| 09 | Three ledgers, manual fill receipts, five pages | not started |
| 10 | Material ingestion, statistics, controlled release | not started |

There is no live trading, no paper trading, no connected account. An earlier,
unrelated tree (`aegis_v3`) exists on the same disk, is frozen read-only, and is
kept as a regression reference: **79** tests pass under its four *tracked* test
files; **210** is what that same directory collects, because the three untracked
test files are sitting in it together with the untracked modules and config they
import. Nothing imports it. It is not the product and it is not counted above. The
gap is worth stating rather than rounding: the number a reader reproduces depends on
whether they run the checkout or the checkout plus somebody's uncommitted work.

Here is that ladder measured rather than reasoned; the commands and the raw
pytest failure lines are in `docs/EVIDENCE.md` section E4b. Take only the files
git actually tracks for `aegis_v3` (26 of them), run `uv sync --frozen` to resolve
the pinned lock, then pytest:

| step | added | result |
| --- | --- | --- |
| 1 | nothing - tracked files only | **79 passed** |
| 2 | the 3 untracked test files | 3 collection errors |
| 3 | + the 5 untracked `src` modules they import | 1 collection error |
| 4 | + the untracked `config\personal.yaml` | **210 passed** |

So `79` is the honest number for a clean checkout: **it is reproducible from HEAD
alone**, not from this working directory, which is the only place the other 131 can
run. `210` needs nine files no clone receives - three tests, five source modules
(`analytics\gates.py`, `core\personal.py`, `core\yamlx.py`, `strategies\settlement.py`,
`strategies\version.py`), and one config document. Copy the tests across without
the modules and collection stops; copy the modules across without the config and
it stops again, because `test_m1_ignition` reads `config\personal.yaml` at import
time (its lines 29-31) rather than inside a fixture.

The 131 is not a data question; it is uncommitted source. The tests build what
they read in an in-memory database - `db.connect()` with no path opens `":memory:"` -
and in `src\` `add_bar` has no caller at all; its only call sites are in `tests\`,
where each test writes the bars it then reads back through the PIT store. There is
no entry point either (no `[project.scripts]`), so nothing populates a store for you.
A checkout does not have "an empty database" that the tests need filled; it has no
database, and the tests make their own.

## 3. What stage 01 actually establishes

### 3.1 Environment is pinned, not assumed

`.python-version` is `3.12`. `pyproject.toml` declares
`requires-python = ">=3.12,<3.15"` - the upper bound is not decoration: the
machine's *global* interpreter is 3.15 and must never be borrowed by this
project. The venv is separate; the system `PATH` is unchanged; global 3.15 still
holds only its stock `pip`.

Measured, not asserted:

| fact | value |
| --- | --- |
| uv | `0.13.10 (e3e7c1eac 2026-11-24 x86_64-pc-windows-msvc)` |
| interpreter | `3.12.16 (main, Nov 24 2026) [MSC v.1944 64 bit (AMD64)]` |
| architecture | `AMD64` |
| SQLite | `3.54.1`, FTS5 virtual table creates successfully |
| `uv.lock` SHA-256 | `676f7b9d8793003e8f411191604abb2a53b005004fa1086c15632dd4e7027967` |

Runtime dependencies: **none**. Dev group: `pytest`, `ruff`. This was a
deliberate refusal - the stage does not install pandas, numpy, talib, futu, or
any backtesting framework, because an unused dependency that is present is a
dependency that will quietly be used later.

### 3.2 The diagnostic gate distinguishes "nothing configured" from "not finished"

`python -m aegis_win diagnostics --offline --json` returns a JSON report and one
of three exit codes. The interesting case is the one the original task text
creates by accident:

```
bare                             -> exit 0   (report everything, gates closed)
supplied document, decisions open -> exit 2   (configuration unfinished)
environment / contract broken     -> exit 3   (exit 1 is never used)
```

The acceptance one-liner in the task text runs `diagnostics --offline --json` in
a **freshly created repository** and throws if the exit code is not 0. There is
no config document at that moment. So "no configuration file" cannot be reported
as "configuration incomplete", or stage 01 fails its own first line. It took
one wrong implementation to notice this: the first version keyed off "does the
document contain an `UNSET`", which made the empty document ambiguous. The fix
is to key off *whether a document was supplied at all*, which is a fact the
caller knows and the validator does not.

**That fix is narrower than it sounds, and the file should say so.** It separates
*supplied-with-decisions* from *supplied-empty-or-absent*. It does not separate
*supplied-empty* from *absent*: `{}` and no `--config` at all produce
byte-identical stdout (1555 bytes each measured as `rstrip(b"\r\n")`; 1557
including the trailing CRLF the CLI writes) and both exit 0. Nor does it separate
*absent* from *supplied-with-every-key-misspelled*: a document containing only
`{"account_profile": {"intial_capital_usd": "10000.00"}}`, or only
`{"nonsense": 1}`, emits the same 1555 bytes as a bare checkout. The only
difference is the exit code - 0 for absent, 2 for the two typos - which is not
in the payload at all.

So "the exit code says whether a human still owes the tool a decision" is true
for a machine and false for a reader: the report a human is handed cannot
distinguish "you have configured nothing" from "you configured something and
every key in it is wrong". That distinction currently lives only in the process
status, and the process status is gone by the time the report is pasted.

Both states still print the closed gates. The exit code says whether a human
still owes the tool a decision; the payload says which decision - but only when
the decision's key name actually survives validation.

### 3.3 Decimal is the only money type, and text is the only wire form

`parse_decimal_text` accepts a canonical decimal string or a `Decimal`, and
raises `TypeError` for everything else - notably `float` and `bool`
(`bool` is an `int`, `int` is not money). It rejects `NaN`, `Infinity`,
exponents, thousands separators, and whitespace-padded digits.

`quantize_money` uses an explicit `ROUND_HALF_UP`. Python's default is
`ROUND_HALF_EVEN`, which would quietly price `0.005` as `0.00` and disagree with
every broker statement the owner will ever reconcile against.

Precision is preserved as written: `"123.4500"` parses to a `Decimal` whose
string form is `123.4500`. Stage 02 stores money and share ratios as
fixed-length exact `TEXT` through a `TypeDecorator`; the converter refuses a
`float` by raising, rather than by coercing it and hoping.

### 3.4 Sizing has three modes and no shortcut between them

```
NONE    -> nothing may be sized
PAPER   -> a share count may be printed, labelled paper
ACTUAL  -> a share count may be printed, for real money
```

Actual sizing requires: a supplied capital, a supplied per-cycle risk, a
drawdown limit, and *all three* cost schedules (commission, FX, tax) verified. A
missing verification is treated as an unverified schedule, never as "probably
fine".

Paper sizing requires: a supplied paper capital, a supplied per-cycle risk, and
the commission schedule. The first draft demanded only paper capital, which is
wrong in a way that produces numbers: without a cycle risk you cannot divide by
per-share risk, and the code would have either guessed a risk or divided by a
zero it had invented. Paper mode also does not need the drawdown limit, because
no real money is at stake - but it does need the commission schedule, because
as of stage 09 a paper fill is still modelled net of it.

`UNSET` never collapses to `0`. Zero capital and unset capital are different
facts, and only one of them means "you cannot trade".

These enums are `StrEnum`, not `class X(str, Enum)`. The latter is obsolete in
3.12 (ruff `UP042`) and, more importantly, `str(X.A)` yields `"X.A"` rather than
`"A"` - a value that will eventually be written into a JSON payload and
read back by nothing.

**The docstring contradicts the code, and this is inside stage 01.** The comment
above `SizingMode` says "stage 01 can never emit `ACTUAL`: no real capital, fee,
FX or tax figure has been verified". But `run_diagnostics` emits `ACTUAL`
whenever the caller injects a config document in which every amount parses and
all three cost flags are `true`, and there is a green test that asserts exactly
that:

| location | says |
| --- | --- |
| `contracts.py:54` | "Stage 01 can never emit `ACTUAL`" |
| `diagnostics.py:334-342` | `actual_open = ready and validation.actual_sizing_allowed and not contract_errors`; `mode = "ACTUAL"` when true |
| `tests/test_s01_boot.py:238-243` | `test_fully_verified_config_opens_actual_sizing` asserts `mode == "ACTUAL"` and exit 0 |

The tempting reconciliation is that the docstring means *the CLI on a bare
checkout* and the code means *the function given a document*. That reading is
available, and it is why both survived review - but it is not what the docstring
says. It says stage 01, without qualification, and the CLI accepts
`--config`, so stage 01 is exactly what can pass them.

The stronger reading is that the docstring is **right about the world and the code
is wrong about the word "verified"**. Look at what the gate actually checks:

```
costs.commission_schedule_verified: true
costs.fx_rate_verified:            true
costs.tax_schedule_verified:       true
```

That is not a fee schedule. It is a boolean, typed by whoever wrote the JSON,
saying that one exists. Nothing in the diagnostic reads a rate, compares it to a
broker sheet, records who verified it or when. So the sentence "no real capital,
fee, FX or tax figure has been verified" is *still true* of a fully-populated
document - and the code emits `ACTUAL` anyway, because it mistook a promise for a
proof.

Under that reading the docstring is not stale prose to be deleted. It is the
specification, and `diagnostics.py:334` is the line that fails to meet it. Either
the three flags become evidence (a signed schedule with an effective date, hashed
into the report) or `ACTUAL` becomes unreachable until they do.

So this is the sharpest version of Q8: the value is not "unreachable", as stage
01's own prose says. It is reachable today, through the one path the suite tests on
purpose, and the suite is green about it. The question is not whether `ACTUAL`
should exist in the enum. It is whether a `bool` should be allowed to stand where
the docstring demands a verification.

## 4. What has been *measured* this round

See `docs/EVIDENCE.md` for verbatim command output. Summary:

```
uv run --frozen --no-sync --python 3.12 pytest   -> 76 passed
uv run --frozen --no-sync --python 3.12 ruff check    -> All checks passed!
uv run --frozen --no-sync --python 3.12 ruff format --check src tests
                                                 -> 12 files already formatted
```

The command is written without `-q` on purpose: `pyproject.toml` already sets
`addopts = "-q --strict-markers"`, and a second `-q` on the command line becomes
`-qq`, which suppresses the very summary line the evidence is supposed to quote.
That mistake happened once in this round and was caught by the output being
empty, not by anyone re-reading the flag.

Exit codes, exercised through the real CLI rather than through the test double:

| input | exit | stdout (body / raw bytes) |
| --- | --- | --- |
| no config | 0 | full report, 7 `MISSING` warnings (1555 / 1557) |
| config `{}` | 0 | **byte-identical** to the row above (1555 / 1557) |
| config with all amounts `UNSET`, cost flags `true` | 2 | report, 4 `UNSET` warnings (1406 / 1408) |
| ... cost flags `false` | 2 | 4 `UNSET` + 3 `NOT_VERIFIED` (1782 / 1784) |
| ... `costs` key absent | 2 | 4 `UNSET` + 3 `MISSING` (1749 / 1751) |
| config with every key misspelled | 2 | **byte-identical** to the bare row (1555 / 1557) |
| config fully filled | 0 | `mode=ACTUAL`, 0 warnings (698 / 700) |
| config is a JSON array | 3 | **zero bytes**; one line on stderr |
| config fully filled, except capital is `10000.0` | 3 | report, `NOT_DECIMAL`, `ready=true` (846 / 848) |
| `--json` without `--offline` | 3 | **zero bytes**; one line on stderr |

Three facts from that table drive Q1, Q2 and Q3:

1. `{}` and no `--config` are indistinguishable in stdout. The "supplied vs
   absent" fix therefore only separates *has decisions* from *no decisions*.
2. A document whose every key is misspelled is byte-identical to a bare
   checkout, and the only difference - exit 2 - is not in the payload. A
   human reading two pasted reports cannot tell "nothing configured" from
   "everything configured wrongly".
3. Exit `3` is not one thing. Interpreter/environment failure, an unreadable
   document and a bad money type all produce it, and they do not agree on the
   payload: the interpreter case emits a full report with `ready=false`, the bad
   money type emits a report with `ready=true` and one `NOT_DECIMAL` error, and
   the non-object document emits **nothing at all** - zero bytes on stdout,
   one line on stderr. A caller that reads only the exit code cannot tell which
   of the three it is holding, and a caller that reads only the report cannot see
   the third one.

## 5. What is NOT done, and must not be implied

- **No share count is producible.** The three personal figures
  (`initial_capital_usd`, `max_cycle_risk_usd`, `max_portfolio_drawdown_pct`)
  have never been supplied. The product tree contains no config directory and no
  config file at all, so on a bare checkout the report carries seven `MISSING`
  warnings and an empty `missing_fields`; a document that writes the literal
  string `"UNSET"` into them carries four `UNSET` warnings and four names in
  `missing_fields`, and exits 2. Either way actual sizing is closed, and until
  real numbers are supplied the tool can only emit research and backtest
  statistics - never "buy N shares".
- **`docs/runtime_setup.md` is `SETUP_NOT_RUN`** (that file is in the product
  tree, not in this book). The numbers in it were measured
  by the agent; the human preparation record (operator, date, install source,
  wall time) is empty. The distinction is enforced by the document itself
  because an agent that has read the version string will happily claim it
  installed the machine.
- **Stage 02 does not exist.** There are no tables, no migrations, no database
  file. `docs/` holds one document; `src/` holds ten modules in four packages.
- **The B0 parameters from the old tree disagree with the atlas** (200/50/30
  weeks vs 30 weeks / `SMA20d` / `ATR14` / `low5`). The atlas wins. The old yaml
  must be renamed and archived with an explicit "statistics not shared" line
  before any code reads it. This has not been done yet.
- **The `05` position-size formula is a scratch transcription, not a frozen
  artefact.** I checked this by searching the frozen corpus, not by memory. The
  line `R = min(1%, min(0.99x, 0.015xN) x N) + stamp_duty + levy` occurs in
  exactly one file on this disk outside this book:
  `D:\AI_Projects\AgentOne\tools\probe_budget_tmp.py` itself (line 5, with the
  exercised form at line 62), not counting copies quoted in this book. That file
  is gitignored (`.gitignore:115`), was never committed, and its mtime is
  2026-11-25 11:13 - **one day before**
  the atlas SVG was generated (2026-11-26 18:05). Grepping the 16 atlas
  documents for `0.99`, `0.015`, `stamp_duty`, `0.0099` and `1.99` returns **0
  hits**; grepping the rendered SVG for the same returns **0**. So the formula
  is not something the design says and the code failed to implement. It is
  something a probe script wrote down while de-dimensioning an earlier draft of
  the design, and the frozen artefacts never carried it forward.

  What the design actually says is `Design.md:152-161`: the per-cycle risk budget
  is *spent* by four terms added together - the loss at a stress exit price, the
  entry fee, the estimated exit fee, and the FX and slippage reserve - and their
  sum must stay at or below the allowed per-cycle risk amount (`Design.md:152-153`).
  Line 159 adds that the stress-price loss includes gap and human-latency
  scenarios, so it is not the loss computed at the stop price. Line 161 states
  that no executable share count is produced until capital, per-cycle loss
  tolerance and acceptable drawdown are supplied
  (see `Design.md:152-161`; the Chinese is the owner's, the carrier is mine).

  `Design-gemini-V3.md:71-82` restates the same inequality as
  `Stress_Price_Loss(q) + Entry_Fee(q) + Est_Exit_Fee(q) + FX_Slippage_Buffer(q)
  <= R_max` and adds five hard gates (settled cash, lot size,
  `SKIP_COST_INEFFICIENT`, common-risk exposure, earnings-window policy).

  The specific US fee *object* is a different thing again, at `Design.md:139`
  and `:142`: `f_US(q, N) = max(1.99, min(0.0099 x q, 0.015 x N))` - currency
  against currency, dimensionally sound, and not a budget. The HK platform fee
  at `:149` is a third object, again not a budget.

  Consequence: `R_cycle` is `UNSET` because **the owner has not chosen a risk
  number**, not because a formula is broken and needs repair. Stage 02 must
  write the inequality and a supplied `R_max`; it must not resurrect the probe
  line. See `docs/DEVIATIONS.md` D-02, which is now corrected.

- **D-09 is closed in the code and half-open in the prose.** The gate is wired and
  tested; the docstring at `diagnostics.py:180-182` still justifies itself with
  "one has already been seen in this repository", and no commit in the checkout's
  history ever added a database file. A reviewer following this book into the
  product tree will find the sentence the book says was removed. See
  `docs/DEVIATIONS.md` D-09.

## 6. The one thing that worries me most

The build is green and the gates are closed, which is the correct state, and it
is also the state in which it is easiest to be wrong. 76 tests do not say the
design is sound. They say ten source files - four of them bare `__init__.py`,
so six that do work - and three fixture files agree with each other, and all of
them were written by the same agent reading the same document. If that reading
misrepresents the broker's behaviour, every test passes and the first live order
still fails.

Note what the fixtures do *not* do. There are three of them, and they are
small - a wrong interpreter, an offline session with `UNSET` capital, a Decimal
parse. They pin the examples that were already understood. Nothing in the suite
pins the boundaries, which is why every finding in this round's questions came
from a probe run outside the suite rather than from a red test.

The countermeasure in the next stage is not more tests. It is an **immutable
snapshot whose restore is verified against a byte hash**, plus a **write path
that refuses to proceed when the snapshot does not match** - so the honest
failure mode becomes "it stopped" rather than "it continued from the wrong
state". That is a design claim, not a measured one, until stage 02's restore
test actually runs.
