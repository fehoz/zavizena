# wizux

wizux checks email addresses and headers for dane listing problems and prints a short, stable report you can diff in CI.

wizux - dane listing for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: header lines must be folded under 998 characters. Also, the local part is case-sensitive by spec but almost never in practice.

## Running it

```sh
python -m wizux sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Display names with commas must be quoted.
- A valid syntax says nothing about whether the mailbox exists.
- Plus addressing (user+tag) is supported by many providers but not all.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N addresss |

## Known gaps

Malformed addresss are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on email addresses and headers

Header lines must be folded under 998 characters. The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. A valid syntax says nothing about whether the mailbox exists. Plus addressing (user+tag) is supported by many providers but not all. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
wizux [note] address #1: header lines must be folded under 998 characters
wizux [repair] address #2: the local part is case-sensitive by spec but almost never in
wizux [note] address #3: display names with commas must be quoted
wizux [note] address #4: a valid syntax says nothing about whether the mailbox exists
wizux [pass] address #5: plus addressing (user+tag) is supported by many providers bu
wizux [repair] address #6: internationalized addresses need SMTPUTF8 support end to end
wizux [note] address #7: header lines must be folded under 998 characters
wizux [note] address #8: the local part is case-sensitive by spec but almost never in
wizux [note] address #9: display names with commas must be quoted
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

wizux only handles dane listing for email addresses and headers. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
