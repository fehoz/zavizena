# defat

defat exists because ehlo sample on email addresses and headers kept going wrong in our scripts.

defat - ehlo sample for email addresses and headers, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: the local part is case-sensitive by spec but almost never in practice. Also, display names with commas must be quoted.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m defat sample.email
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.email"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N addresss |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## What it catches

- Plus addressing (user+tag) is supported by many providers but not all.
- A valid syntax says nothing about whether the mailbox exists.
- Header lines must be folded under 998 characters.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my email addresses and headers?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on email addresses and headers

The local part is case-sensitive by spec but almost never in practice. Display names with commas must be quoted. Plus addressing (user+tag) is supported by many providers but not all. A valid syntax says nothing about whether the mailbox exists. Header lines must be folded under 998 characters. Internationalized addresses need SMTPUTF8 support end to end.

## Sample output

```
defat [pass] address #1: the local part is case-sensitive by spec but almost never in
defat [repair] address #2: display names with commas must be quoted
defat [note] address #3: plus addressing (user+tag) is supported by many providers bu
defat [pass] address #4: a valid syntax says nothing about whether the mailbox exists
defat [pass] address #5: header lines must be folded under 998 characters
defat [pass] address #6: internationalized addresses need SMTPUTF8 support end to end
defat [note] address #7: the local part is case-sensitive by spec but almost never in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Flags only, no config file. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

defat only handles ehlo sample for email addresses and headers. Anything else is left to other tools.
