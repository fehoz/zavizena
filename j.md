# vemit

vemit is a TypeScript utility that inspects YAML documents for nesting grade issues and returns a precise exit code.

vemit - nesting grade for YAML documents, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx vemit sample.yaml
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.yaml"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Also, anchors and aliases can expand exponentially (the billion laughs pattern).

## What it catches

- A document can hold several streams separated by ---.
- The Norway problem: unquoted NO, off and y become booleans under YAML 1.1.
- Tabs are not allowed for indentation, only spaces.
- YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Questions

**Will it modify my YAML documents?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Bug reports with a tiny reproducing document get fixed first.

## Notes on YAML documents

Merge keys (<<) are a 1.1 extension that some 1.2 parsers drop. Anchors and aliases can expand exponentially (the billion laughs pattern). A document can hold several streams separated by ---. The Norway problem: unquoted NO, off and y become booleans under YAML 1.1. Tabs are not allowed for indentation, only spaces. YAML 1.1 and 1.2 disagree on octal literals and boolean spellings.

## Sample output

```
vemit [note] document #1: merge keys (<<) are a 1.1 extension that some 1.2 parsers dr
vemit [pass] document #2: anchors and aliases can expand exponentially (the billion la
vemit [pass] document #3: a document can hold several streams separated by ---
vemit [pass] document #4: the Norway problem: unquoted NO, off and y become booleans u
vemit [repair] document #5: tabs are not allowed for indentation, only spaces
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.

## Scope

vemit only handles nesting grade for YAML documents. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Status

The project is young but used daily. Each release is listed on the releases page with notes, and the changelog file mirrors those notes.
