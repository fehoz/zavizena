# cowej

cowej is a Python utility that inspects TOML files for utc metrics issues and returns a precise exit code.

cowej - utc metrics for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m cowej sample.toml
```

From code:

```python
from main import run

code = run(["--write", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N tables |
| `-` | read from stdin |

## Motivation

The short version: dotted keys and table headers can define the same table in conflicting ways. Also, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Integers are 64-bit, so larger values must be strings.
- A table cannot be defined twice, even with the same keys.
- Inline tables cannot span multiple lines in TOML 1.0.

## Questions

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.


## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on TOML files

Dotted keys and table headers can define the same table in conflicting ways. Local date-times carry no offset and are easy to misread as UTC. Integers are 64-bit, so larger values must be strings. A table cannot be defined twice, even with the same keys. Inline tables cannot span multiple lines in TOML 1.0. Arrays of tables ([[x]]) and plain arrays look similar but behave differently.

## Sample output

```
cowej [repair] table #1: dotted keys and table headers can define the same table in c
cowej [pass] table #2: local date-times carry no offset and are easy to misread as 
cowej [note] table #3: integers are 64-bit, so larger values must be strings
cowej [pass] table #4: a table cannot be defined twice, even with the same keys
cowej [pass] table #5: inline tables cannot span multiple lines in TOML 1.0
cowej [repair] table #6: arrays of tables ([[x]]) and plain arrays look similar but b
cowej [note] table #7: dotted keys and table headers can define the same table in c
cowej [repair] table #8: local date-times carry no offset and are easy to misread as 
cowej [repair] table #9: integers are 64-bit, so larger values must be strings
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

cowej only handles utc metrics for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
