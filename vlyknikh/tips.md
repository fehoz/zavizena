# nezer

nezer is a TypeScript utility that inspects version strings for upgrade findings issues and returns a precise exit code.

nezer - upgrade findings for version strings, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: numeric pre-release identifiers compare numerically, others lexically. Also, a leading v is common in tags but not part of the semver grammar.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx nezer sample.semver
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.semver"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N versions |
| `--silent` | suppress output; rely on the exit code |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Caret ranges treat 0.x versions differently from 1.x and above.
- Leading zeros in numeric fields are invalid.
- Pre-release versions sort before the release with the same core version.

## Questions

**How big can inputs be?**
Inputs are processed version by version, so size is bounded by disk, not memory.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Known gaps

Malformed versions are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing version get fixed first.

## Notes on version strings

Numeric pre-release identifiers compare numerically, others lexically. A leading v is common in tags but not part of the semver grammar. Caret ranges treat 0.x versions differently from 1.x and above. Leading zeros in numeric fields are invalid. Pre-release versions sort before the release with the same core version. Build metadata after + is ignored for precedence.

## Sample output

```
nezer [pass] version #1: numeric pre-release identifiers compare numerically, others 
nezer [pass] version #2: a leading v is common in tags but not part of the semver gra
nezer [repair] version #3: caret ranges treat 0.x versions differently from 1.x and abo
nezer [pass] version #4: leading zeros in numeric fields are invalid
nezer [pass] version #5: pre-release versions sort before the release with the same c
nezer [note] version #6: build metadata after + is ignored for precedence
nezer [pass] version #7: numeric pre-release identifiers compare numerically, others 
nezer [pass] version #8: a leading v is common in tags but not part of the semver gra
nezer [note] version #9: caret ranges treat 0.x versions differently from 1.x and abo
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.
