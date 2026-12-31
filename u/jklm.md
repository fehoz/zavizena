# kazuv

I wrote kazuv after the third time binint survey in TOML files broke a release; it is one Python file.

kazuv - binint survey for TOML files, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m kazuv sample.toml
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.toml"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N tables |

## Motivation

The short version: inline tables cannot span multiple lines in TOML 1.0. Also, local date-times carry no offset and are easy to misread as UTC.

## What it catches

- Dotted keys and table headers can define the same table in conflicting ways.
- Arrays of tables ([[x]]) and plain arrays look similar but behave differently.
- A table cannot be defined twice, even with the same keys.
- Integers are 64-bit, so larger values must be strings.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my TOML files?**
No. `--write` creates a separate file and leaves the original alone.

**How big can inputs be?**
Inputs are processed table by table, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on TOML files

Inline tables cannot span multiple lines in TOML 1.0. Local date-times carry no offset and are easy to misread as UTC. Dotted keys and table headers can define the same table in conflicting ways. Arrays of tables ([[x]]) and plain arrays look similar but behave differently. A table cannot be defined twice, even with the same keys. Integers are 64-bit, so larger values must be strings.

## Sample output

```
kazuv [note] table #1: inline tables cannot span multiple lines in TOML 1.0
kazuv [pass] table #2: local date-times carry no offset and are easy to misread as 
kazuv [pass] table #3: dotted keys and table headers can define the same table in c
kazuv [pass] table #4: arrays of tables ([[x]]) and plain arrays look similar but b
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

kazuv only handles binint survey for TOML files. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
