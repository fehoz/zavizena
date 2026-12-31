# fiquh

I wrote fiquh after the third time skip recap in version strings broke a release; it is one TypeScript file.

fiquh - skip recap for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx fiquh sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |

## Motivation

The short version: build metadata after + is ignored for precedence. Also, pre-release versions sort before the release with the same core version.

## What it catches

- Leading zeros in numeric fields are invalid.
- Caret ranges treat 0.x versions differently from 1.x and above.
- Numeric pre-release identifiers compare numerically, others lexically.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Build metadata after + is ignored for precedence. Pre-release versions sort before the release with the same core version. Leading zeros in numeric fields are invalid. Caret ranges treat 0.x versions differently from 1.x and above. Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar.

## Sample output

```
fiquh [repair] version #1: build metadata after + is ignored for precedence
fiquh [repair] version #2: pre-release versions sort before the release with the same c
fiquh [repair] version #3: leading zeros in numeric fields are invalid
fiquh [repair] version #4: caret ranges treat 0.x versions differently from 1.x and abo
fiquh [pass] version #5: numeric pre-release identifiers compare numerically, others 
fiquh [note] version #6: a leading v is common in tags but not part of the semver gra
fiquh [note] version #7: build metadata after + is ignored for precedence
fiquh [pass] version #8: pre-release versions sort before the release with the same c
fiquh [repair] version #9: leading zeros in numeric fields are invalid
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

fiquh only handles skip recap for version strings. Anything else is left to other tools.
