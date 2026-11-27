# Evidence

Raw command output behind every claim in `STATUS.md`. Redacted where the value
would identify a machine or an account; redaction is marked, never silent.

as-of: 2026-11-27. Working tree: `D:\WorkSpace\AI_Projects\tradeoff` (local only,
not published).

All commands were run inside the project directory with the environment prefix
that makes the run reproducible and offline:

```powershell
$env:UV_PYTHON_DOWNLOADS  = 'never'                          # never download an interpreter
$env:NO_PROXY             = '127.0.0.1,localhost,::1'
$env:no_proxy             = $env:NO_PROXY                    # both cases: some tools read one
```

`UV_PYTHON_DOWNLOADS=never` is what turns "the wrong interpreter is a surprise"
into "the wrong interpreter is a hard failure". Without it, uv would fetch a
suitable 3.12 and the run would be green on a machine that does not have one.

---

## E1. Installer and interpreter

```
$ uv --version
uv 0.13.10 (e3e7c1eac 2026-11-24 x86_64-pc-windows-msvc)

$ uv run --frozen --no-sync --python 3.12 python -VV
Python 3.12.16 (main, Nov 24 2026, 16:59:49) [MSC v.1944 64 bit (AMD64)]
```

`--frozen` means "do not touch the lock"; `--no-sync` means "do not touch the
environment". Together they make this a read of what is installed, not an
attempt to make it right. If the venv were missing or stale, this command would
fail rather than quietly repair itself - which is the point.

Interpreter path is inside the repository's own `.venv`, not the global 3.15
install:

```
$ uv run --frozen --no-sync --python 3.12 python -c "import sys; print(sys.executable)"
D:\WorkSpace\AI_Projects\tradeoff\.venv\Scripts\python.exe
```

The drive spelling is worth one line because it has already caused a false alarm.
`D:\workspace\...` and `D:\WorkSpace\...` are the same directory (case-insensitive
NTFS, same file id); both spellings resolve to `D:\WorkSpace`. `D:\AI_Projects` is
a **different** directory and is not involved. Read the absolute paths above
literally.

## E2. SQLite and FTS5

```
$ uv run --frozen --no-sync --python 3.12 python -c "import sys,platform,sqlite3;print(sqlite3.sqlite_version);print(platform.machine())"
3.54.1
AMD64

$ uv run --frozen --no-sync --python 3.12 python -c "import sqlite3;c=sqlite3.connect(':memory:');c.execute('create virtual table p using fts5(x)');print('fts5 ok')"
fts5 ok
```

The FTS5 probe creates the table. It does not ask `pragma compile_options` whether
the token is in a string, because that answer can be right while the build is
still unusable. Measured in the same interpreter, for the record, not for the
gate: `pragma compile_options` returns 47 rows and `ENABLE_FTS5` is among them.
The gate's question is "can this process create the table", not "was the token
defined"; try the operation, treat the flag as a second opinion.

## E3. Lock file

```
$ (Get-FileHash uv.lock -Algorithm SHA256).Hash.ToLower()
676f7b9d8793003e8f411191604abb2a53b005004fa1086c15632dd4e7027967
```

This is the value the diagnostic report prints as `dependency_lock_sha256`, and
the value a reviewer can recompute from a fresh clone. Because it is printed in
the report, the report can be tied to a specific resolved dependency set - the
first half of Q7's argument.

## E4. Test suite

```
$ uv run --frozen --no-sync --python 3.12 pytest
........................................................................ [ 94%]
....                                                                     [100%]
76 passed
```

The trailing `in 0.xxs` is deliberately omitted from the quote: it is wall-clock
time and it changed between runs this round (0.15 s, 0.19 s, 0.32 s on the same
machine, same command). Quoting one sample would make another reader's diff look
like a regression. The number that is stable is `76`, and it is the number the
claim uses.

Split by file, for anyone who wants to know which claims are backed where:

```
tests/test_s01_boot.py        26 collected cases (24 test functions,
                              1 parametrize site)   environment probe,
                              proxy bypass, data path, credential rejection,
                              CLI subprocess
tests/test_s01_contracts.py   50 collected cases (33 test functions,
                              3 parametrize sites)  Decimal parsing/quantisation,
                              UNSET semantics, enum vocabulary, sizing gates,
                              fixtures
```

57 `def test_` functions produce 76 collected cases. If the two numbers are quoted
without that sentence they look like a contradiction, and at least one reader of
an earlier draft reported them as one. `pytest --collect-only -q -o addopts=`
prints the case count; a text count of `def test_` prints the function count. The
`-o addopts=` is required for the same reason `-q` is dropped above - the project's
own `addopts` suppresses the summary otherwise.

The suite is fast because it does no I/O and no network. That is a property worth
naming: a slow test suite here would mean the diagnostic had started measuring the
machine at import time.

### E4b. The `aegis_v3` ladder: 79 is what HEAD gives, 210 is not

`STATUS.md` quotes two counts for the older tree and says the difference is somebody's
uncommitted work. This is the measurement behind that sentence, so a reader can see
which files the second number depends on instead of taking a range on trust.

Method: `git archive --format=zip HEAD aegis_v3` writes exactly the 26 tracked paths
and nothing else - it is a checkout, not the working directory, so untracked files
cannot leak in. Extract it into an empty directory, `uv sync --frozen` to build the
locked environment, then `uv run --frozen --no-sync pytest -q -p no:cacheprovider tests`.
Repeat in a *fresh* archive extract per step, adding one group of untracked files at a
time, so no step inherits the next step's files:

```
step   files outside HEAD added                              result
1      none - tracked files only                             79 passed
2      the 3 untracked tests                                 3 errors in collection
3      + the 5 untracked src modules those tests import      1 error in collection
4      + config/personal.yaml                                210 passed
```

Each failure is the missing import you would predict, and quoting them is what makes
the ladder a measurement rather than story:

```
step 1 (tracked only)     79 passed
step 2 (7 tests on disk)  ImportError: cannot import name 'gates'
                          from 'aegis.analytics'
                          ImportError: cannot import name 'personal'
                          from 'aegis.core'
                          ImportError: cannot import name 'settlement'
                          from 'aegis.strategies'
step 3 (7 tests, 5 src)   FileNotFoundError: ...\aegis_v3\config\personal.yaml
                          - raised at import of tests/test_m1_ignition.py
step 4 (+ config)         210 passed
```

The archive holds 26 files plus the directory entries `git archive` always writes
(`aegis_v3/`, `aegis_v3/src/`, ... - the `-File` enumeration in the step table skips
those). No file in it is untracked, so extracting it is a faithful stand-in for a clone.

One step is not shown in the table and is worth doing separately, because it is the
claim `STATUS.md` makes: **there is no database in the history to find.** Measure it
rather than assume the absence from the file list:

```
$ git log --all --diff-filter=A --name-only --pretty=format: |
    grep -Ei '\.(db|sqlite|sqlite3)$' | sort -u
(no output)
```

The nine files the second number depends on are `tests/test_m1_gates.py`,
`tests/test_m1_ignition.py`, `tests/test_m1_settlement.py`;
`src/aegis/analytics/gates.py`, `src/aegis/core/personal.py`,
`src/aegis/core/yamlx.py`, `src/aegis/strategies/settlement.py`,
`src/aegis/strategies/version.py`; and `config/personal.yaml`. None is tracked. Step 3
still fails with the config file absent because `test_m1_ignition` opens it at module
level - `CONFIG = os.path.join(ROOT, "config", "personal.yaml")` then `open(CONFIG)` on
lines 29-31 - not inside a fixture, so a missing config is a *collection* error and the
other module's tests never get the chance to pass.

Two consequences, both of which correct an earlier draft of this section:

- **`210` is not reachable from a checkout.** It needs nine untracked files, so a clone
  has no path to it. Quoting `210` as "this tree's suite" is the range fallacy; the
  shippable number is `79`, and it is `79` *before* any of this round's work, from
  `HEAD` alone.
- **The gap is not data.** No fixtures are missing. `db.connect()` with `path=None`
  opens `":memory:"` (`storage/db.py:61-67`), and in `src/` `add_bar` is defined once
  (`:230`) and called zero times - every call is in `tests/`, where the test writes the
  bars it then reads back through `PITStore`. There is no entry point (`pyproject.toml`
  has no `[project.scripts]`), so nothing could seed a store even if one existed.

What this does *not* say: it does not rank that uncommitted work, and it does not turn
the absent files into defects. `aegis_v3` is frozen and read-only, and the accounted
loss is one stale claim about how many tests it has.

## E5. Lint and format

```
$ uv run --frozen --no-sync --python 3.12 ruff check
All checks passed!

$ uv run --frozen --no-sync --python 3.12 ruff format --check src tests
12 files already formatted
```

`ruff` rule families enabled: `E`, `F`, `I`, `B`, `UP`, `SIM`, `RUF`. Targets
`py312`, line length 100.

`UP` is not cosmetic here: it is what flags `(str, Enum)`, whose `str()` returns
`"SizingMode.PAPER"` rather than `"PAPER"` - a value that serialises into JSON and
then means nothing to the reader on the other side.

## E6. Exit codes, through the real entry point

Every row below is an actual process exit status, not a value read out of a
report object.

The `cfg_*.json` names are **temporary probe documents**, written by a throwaway
script into `%TEMP%\evprobe\` and deleted afterwards. They are not files in this
repository and not files in the product tree - the point is that each input was a
real path handed to a real subprocess, so the exit status is the operating
system's, not the test harness's.

```
$ uv run --frozen --no-sync --python 3.12 python -m aegis_win diagnostics --offline --json
... (report on stdout, abbreviated) ...
exit 0        # bare checkout, no config document: gates closed, nothing wrong
```

```
$ ... --config cfg_unset.json      # every money field is the string "UNSET"
exit 2
```

```
$ ... --config cfg_full.json       # all amounts set, all three schedules verified
exit 0
stdout: {"actual_sizing_allowed": true, "mode": "ACTUAL", "paper_sizing_allowed": true}
```

```
$ ... --config cfg_array.json      # document is [1,2,3]
exit 3
```

```
$ ... --config cfg_float.json      # "initial_capital_usd": 10000.0
exit 3
```

```
$ ... --json                       # --offline omitted
exit 3
```

The float row is the one worth keeping, and not for the reason a trailing zero
suggests. `10000.00` and `10000.0` are not a pair where one is safe: written as JSON
*numbers*, both are refused identically - exit 3, 846-byte body, one `NOT_DECIMAL`
error, `10000.00` included - because by the time the parser sees either of them it is
a `float`, and the digits that were typed are gone. What is accepted is the quoted
form, `"10000.00"`, and the quotes are the whole of the difference (exit 0, 698-byte
body, no error). The parser refuses the double rather than converting it, so the
refusal happens at the boundary where the type was lost - not later, where a rounded
double would still look like a plausible amount of money.

Measured, same document, only this one token changed:

```
"initial_capital_usd": "10000.00"     exit 0   body  698   errors  -
"initial_capital_usd": 10000.00      exit 3   body  846   errors  NOT_DECIMAL
"initial_capital_usd": 10000.0       exit 3   body  846   errors  NOT_DECIMAL
"initial_capital_usd": 1e4           exit 3   body  846   errors  NOT_DECIMAL
```

| row | process exit | stdout body | stdout raw | what the payload says |
| --- | --- | --- | --- | --- |
| bare | 0 | 1555 B | 1557 B | 7 `MISSING` warnings, `mode=NONE` |
| `{}` | 0 | 1555 B | 1557 B | identical to bare |
| all misspelled | 2 | 1555 B | 1557 B | identical to bare |
| amounts `"UNSET"`, cost flags `true` | 2 | 1406 B | 1408 B | 4 `UNSET` warnings, 4 `missing_fields` |
| amounts `"UNSET"`, cost flags `false` | 2 | 1782 B | 1784 B | 4 `UNSET` + 3 `NOT_VERIFIED` warnings |
| amounts `"UNSET"`, no `costs` key | 2 | 1749 B | 1751 B | 4 `UNSET` + 3 `MISSING` warnings |
| fully filled | 0 | 698 B | 700 B | 0 warnings, `mode=ACTUAL` |
| array `[1,2,3]` | 3 | **0 B** | 0 B | nothing; one stderr line |
| float `10000.0` (only defect) | 3 | 846 B | 848 B | `NOT_DECIMAL`, `ready` still `true` |
| `--json` without `--offline` | 3 | **0 B** | 0 B | nothing; one stderr line |

Two columns instead of one because the difference is exactly the trailing `\r\n`
the CLI writes after the JSON body, and a claim that says "1555 bytes" without
saying which convention it used is already wrong by two for the other convention.
`stdout body` is `len(stdout.rstrip(b"\r\n"))`; `stdout raw` is `len(stdout)`. Both
are byte counts of `bytes`, not character counts of decoded text - for this
payload the two happen to be equal, because every character in it is ASCII.

`exit 1` is never produced by any row. The **array** row and the **`--json`
without `--offline`** row are the reason Q3 exists: they are exit-`3` failures that
carry no machine-readable body at all, so a caller that classifies by exit code
alone gets the same `3` it gets for a report it *can* read - and the two silent
failures are not even the same kind of thing (one is a malformed document, the
other is a missing flag on this command line).

The interpreter row is deliberately absent from this table: it is not produced on
this machine, whose default interpreter is the pinned 3.12. It was measured
separately under `C:\Python315\python.exe` and is recorded in E7c; unlike the array
row, it *does* carry a body, with `ready=false` and `reasons=["PYTHON_NOT_3_12"]`.

## E7. Closed gates on a bare checkout

The report on an unconfigured checkout does not say "ok". It says which gates are
closed and why, and exits 0 because nothing is *wrong* - something is simply *not
yet decided*.

```
ready=True  actual=False  paper=False  mode=NONE  warnings=7  errors=0  acct=0  installs=0
```

The seven warnings are the seven absent keys, each with code `MISSING`, in the
order the payload emits them - the order of the amount and flag checks inside
`validate_configuration`, not alphabetical order:

```
account_profile.initial_capital_usd
risk_contract.max_cycle_risk_usd
risk_contract.max_portfolio_drawdown_pct
account_profile.paper_capital_usd
costs.commission_schedule_verified
costs.fx_rate_verified
costs.tax_schedule_verified
```

`paper_capital_usd` is fourth because the capital/risk/drawdown amounts are
checked before the paper amount. A reader who sorts that list and then compares
it against a captured payload will see a difference that is not a bug; I did,
once.

The same order is not preserved in `missing_fields`. That list collects only the
unset amounts, and it appends them in a different sequence -
`initial_capital_usd`, `paper_capital_usd`, `max_cycle_risk_usd`,
`max_portfolio_drawdown_pct` (`config/validation.py:122-127`) - because it is built
in one loop after all four checks have run, not in check order. Both lists promise
the same four names, so it is tempting to read them as parallel; they are not, and
on a document that unset all four the fourth entry of `warnings` is the second
entry of `missing_fields`. Any code that zips them by position instead of joining
them on the field name is wrong.

Two further invariants hold on every run, configured or not:
`account_connections = 0`, `install_attempts = 0` - both literal `0` in the
`DiagnosticsReport` constructor at `runtime/diagnostics.py:361-362`, not derived
from a connection or an install.

### E7b. What a bare checkout cannot be distinguished from

Both of these exit **0** with **byte-identical stdout** (1555-byte body, 1557
bytes including the trailing CRLF, compared as whole strings, not eyeballed):

```
$ uv run ... python -m aegis_win diagnostics --offline --json
$ uv run ... python -m aegis_win diagnostics --offline --json --config cfg_empty.json
where cfg_empty.json contains: {}
```

And both of these exit **2** with the *same* 1555-byte body, for two different
documents:

```
cfg_unknown.json  = {"nonsense": 1}
cfg_typo.json     = {"account_profile": {"intial_capital_usd": "10000.00"}}
```

That equality is not "the same length". All four inputs - no `--config`, `{}`, a
key nothing reads, and the wholly misspelled document - produce the identical
bytes, checked as a sha256 of stdout rather than by eye:

```
input                           exit    raw    body
no --config                      0      1557   1555
{}                              0      1557   1555
{"nonsense": 1}                 2      1557   1555
all keys misspelled             2      1557   1555

sha256(stdout) = 7ad73f69fd597af53774ba10c4d3aa27f7bd66bb731973598cf4f2a5c0dc5928
```

A separate family is the *unset* document - a real config whose money fields
literally hold the string `"UNSET"` - and it has three body sizes, because "unset"
is a fact about four fields while saying *nothing* about the three cost flags is a
different document from saying `false` about them. All four amounts `"UNSET"` and
no `costs` key is 1749 body bytes. Add
`"costs": {..."commission_schedule_verified": false, ...}` and it is 1782: four `UNSET` warnings plus three `NOT_VERIFIED`. Add
`"commission_schedule_verified": true` instead and it drops to 1406, because
there is nothing left to warn about among the flags. The four names in
`missing_fields` are the same in all three - `missing_fields` tracks the money fields,
not the flags.

| document | exit | body bytes | `missing_fields` |
| --- | --- | --- | --- |
| absent | 0 | 1555 | `[]` |
| `{}` | 0 | 1555 | `[]` |
| all keys misspelled | 2 | 1555 | `[]` |
| amounts `"UNSET"`, no `costs` key | 2 | 1749 | 4 names |
| amounts `"UNSET"`, flags `false` | 2 | 1782 | 4 names |
| amounts `"UNSET"`, flags `true` | 2 | 1406 | 4 names |
| all amounts set, flags true | 0 | 698 | `[]` |

The row to keep is **all keys misspelled**: a document that is entirely wrong is
byte-identical to no document, and only the process exit code - which is not
in the report - separates them.

Note also the direction of the last row. A *fully configured* report is smaller
than a bare one, because the warnings that explain what is missing are absent.
Report size is not a measure of readiness; a naive "non-trivial output means
configured" check would invert it.

### E7c. `ready` is not "did this run succeed"

Measured again this round, same command, three inputs, byte counts as `raw =
len(stdout)` / `body = len(stdout.rstrip(b"\r\n"))`:

```
config = [1,2,3]     exit 3   stdout 0 bytes       stderr "cannot read config: ... must be a JSON object"
config with float    exit 3   stdout 848 raw / 846 body
                              profile.ready = true, config.errors = [NOT_DECIMAL]
interpreter 3.15     exit 3   stdout 1535 raw / 1533 body, stderr 0 bytes
                              profile.ready = false, profile.reasons = ["PYTHON_NOT_3_12"],
                              profile.python_version = "3.15.2"
```

The `config with float` row is not "any document with a float in it". It is one
specific document: every money field and every cost flag supplied and correct,
except that `initial_capital_usd` is the JSON number `1.0`.

These byte counts are `capture_output`, i.e. the process's own file descriptors, not
the length of any file on disk. An earlier draft of this line said 3072 for the 3.15
row because it had been measured through a PowerShell `>` redirect, which writes
UTF-16LE: the 1535 characters the process emitted (`1533 + CRLF`) became 3070 bytes,
and a 2-byte BOM went in front, 3072. The payload was never 3 KB. It is the same
lesson as E6, one layer out - measure at the boundary you are making a claim about.

The absolute body size is set by how much is missing, and filling the document
*shrinks* the report, because each group supplied removes the warnings that describe
its absence: 1555 body bytes for a bare checkout, 698 for one with every field supplied
and correct. Neither of those carries an error at all. Now take each document in turn,
change `initial_capital_usd` from decimal text to the JSON number `1.0`, and change
nothing else:

```
document supplied                          text body   float body   delta
capital only                                    1426         1574     +148
capital + paper_capital                         1301         1449     +148
capital + paper + both risk fields              1039         1187     +148
every field and all three cost flags             698          846     +148
```

The absolute size is the document's; only the delta is the error's.

By field, always on the fully filled document, where 698 is the all-text body. The
increment is the dotted name counted twice plus a fixed 78:

```
field that is a float                     chars   exit   raw   body   delta
account_profile.initial_capital_usd         35      3     848   846    +148
account_profile.paper_capital_usd           33      3     844   842    +144
risk_contract.max_cycle_risk_usd            32      3     842   840    +142
risk_contract.max_portfolio_drawdown_pct    40      3     858   856    +158
```

```
2 * 35 + 78 = 148    2 * 33 + 78 = 144
2 * 32 + 78 = 142    2 * 40 + 78 = 158
```

The same four deltas hold when the three cost flags are `false` rather than `true`: the
base body rises to 1072, and the four float documents are 1220, 1216, 1214 and 1230 -
still `+148`, `+144`, `+142`, `+158`. So the increment is a property of the failing
field, not of the surrounding document.

That `78` is not a fudge term. It is the object with the name blanked out, measured
rather than inferred - serialise the error, delete the field name, and 78 bytes remain:

```
{"code": "NOT_DECIMAL", "field": "", "message": ": float is not decimal text"}
```

The name is charged twice because it appears once as `field` and again inside
`message`. The 78 is everything else, including the default `", "` / `": "`
separators. Under `separators=(",", ":")` the same shell is 73 and the object is 143,
but the report is not written that way: the measured delta equals `len(json.dumps(err))`
with the defaults for all four fields, which is what makes the delta predictable from
the name alone.

Nothing else in the document contributes. In the one row where the text body says
`sizing` is permitted - every field and all three flags `true` - the same edit also
flips `paper_sizing_allowed` and `actual_sizing_allowed` from `true` to `false`
(+1 each) and `mode` from `ACTUAL` to `NONE` (-2), which cancels to zero. In the
other three rows those three leaves already read `false`/`false`/`NONE` and do not
move at all. Either way the report grows by exactly one serialised error object, and
the measured delta is 148 in all four rows, which is only consistent with that net 0.

The error object therefore does identify the field, but the report total does not: a
byte count identifies a failure only together with the document that produced it. All
four float rows also report `ready: true`, so the size and the exit code carry
information the payload does not.

The three rows of the table at the top of this section are all exit 3, and they
disagree about what they report:

- the **array** fails before a report exists - there is no payload at all, and the
  only trace is one stderr line;
- the **float** produces a payload that still says the *machine* is fine -
  `ready: true` - with one field rejected in `config.errors`;
- the **interpreter** produces a payload that says the machine is *not* fine -
  `ready: false`, `reasons: ["PYTHON_NOT_3_12"]` - and no config error at all.

So `ready` is "this machine could run the project"; it is not "this invocation
succeeded". The array case shows the invocation can fail before there is a report
to be wrong about, and the interpreter case shows a full report can exist and be
correct while every gate in it is closed. An earlier draft of this section said
the interpreter case emitted nothing; measuring it emitted 1535 bytes on stdout
(1533 without the trailing CRLF), because the diagnostic does run far enough to
report that the interpreter is wrong. That is the more useful shape, and it was the
prose that was wrong.

The third row also settles a detail that is easy to assert wrongly in prose: the
payload has **no `exit_code` key**. Its seven top-level keys are
`account_connections`, `config`, `credential_fields_in_output`,
`global_python_preserved`, `install_attempts`, `profile`, `sizing`. The exit code
lives in the process status only, so any document that has been pasted has already
lost the channel that distinguishes rows one and two of `E7b`.

## E8. What is not evidenced here

- No broker connection, no OpenD socket, no SDK call. There is nothing to evidence.
- No market data, no backtest, no return number. Anything of that shape in this
  repository would be fabricated.
- No human preparation of the environment: the product tree's
  `docs/runtime_setup.md` (not in this repository) carries status `SETUP_NOT_RUN`.
- No CI run on a second machine. Everything above is one machine, one user, one
  checkout, and the number is reproducible there by anyone who runs the four
  commands.
