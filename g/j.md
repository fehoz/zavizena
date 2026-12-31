# tecuh

tecuh checks dates and durations for jiffy ranking problems and prints a short, stable report you can diff in CI.

tecuh - jiffy ranking for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: ISO 8601 allows week dates and ordinal dates as well as calendar dates. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx tecuh sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Epoch timestamps can be seconds, milliseconds or microseconds.
- The IANA time zone database changes several times a year.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N timestamps |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on dates and durations

ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Epoch timestamps can be seconds, milliseconds or microseconds. The IANA time zone database changes several times a year. Time zone abbreviations like CST are ambiguous across regions.

## Sample output

```
tecuh [note] timestamp #1: ISO 8601 allows week dates and ordinal dates as well as cale
tecuh [repair] timestamp #2: leap seconds exist in UTC but most systems ignore them
tecuh [note] timestamp #3: adding a month to January 31 has no single right answer
tecuh [pass] timestamp #4: epoch timestamps can be seconds, milliseconds or microsecond
tecuh [repair] timestamp #5: the IANA time zone database changes several times a year
tecuh [repair] timestamp #6: time zone abbreviations like CST are ambiguous across region
tecuh [repair] timestamp #7: ISO 8601 allows week dates and ordinal dates as well as cale
tecuh [pass] timestamp #8: leap seconds exist in UTC but most systems ignore them
tecuh [note] timestamp #9: adding a month to January 31 has no single right answer
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

tecuh only handles jiffy ranking for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
