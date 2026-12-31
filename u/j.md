# xejow

xejow exists because rfc2822 recap on dates and durations kept going wrong in our scripts.

xejow - rfc2822 recap for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, leap seconds exist in UTC but most systems ignore them.

## Running it

```sh
npx xejow sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Adding a month to January 31 has no single right answer.
- Time zone abbreviations like CST are ambiguous across regions.
- Epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N timestamps |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed timestamps are flagged, not repaired.

## Helping out

Bug reports with a tiny reproducing timestamp get fixed first.

## Notes on dates and durations

The IANA time zone database changes several times a year. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer. Time zone abbreviations like CST are ambiguous across regions. Epoch timestamps can be seconds, milliseconds or microseconds. ISO 8601 allows week dates and ordinal dates as well as calendar dates.

## Sample output

```
xejow [pass] timestamp #1: the IANA time zone database changes several times a year
xejow [pass] timestamp #2: leap seconds exist in UTC but most systems ignore them
xejow [note] timestamp #3: adding a month to January 31 has no single right answer
xejow [repair] timestamp #4: time zone abbreviations like CST are ambiguous across region
xejow [repair] timestamp #5: epoch timestamps can be seconds, milliseconds or microsecond
xejow [repair] timestamp #6: ISO 8601 allows week dates and ordinal dates as well as cale
xejow [pass] timestamp #7: the IANA time zone database changes several times a year
xejow [note] timestamp #8: leap seconds exist in UTC but most systems ignore them
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

xejow only handles rfc2822 recap for dates and durations. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.

## Scope

xejow only handles rfc2822 recap for dates and durations. Anything else is left to other tools.
