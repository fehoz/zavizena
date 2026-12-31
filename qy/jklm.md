# hoqar

hoqar exists because sunday rollup on dates and durations kept going wrong in our scripts.

hoqar - sunday rollup for dates and durations, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: the IANA time zone database changes several times a year. Also, epoch timestamps can be seconds, milliseconds or microseconds.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx hoqar sample.time
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.time"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |

## What it catches

- Time zone abbreviations like CST are ambiguous across regions.
- ISO 8601 allows week dates and ordinal dates as well as calendar dates.
- Leap seconds exist in UTC but most systems ignore them.
- Adding a month to January 31 has no single right answer.

## Questions

**How big can inputs be?**
Inputs are processed timestamp by timestamp, so size is bounded by disk, not memory.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on dates and durations

The IANA time zone database changes several times a year. Epoch timestamps can be seconds, milliseconds or microseconds. Time zone abbreviations like CST are ambiguous across regions. ISO 8601 allows week dates and ordinal dates as well as calendar dates. Leap seconds exist in UTC but most systems ignore them. Adding a month to January 31 has no single right answer.

## Sample output

```
hoqar [note] timestamp #1: the IANA time zone database changes several times a year
hoqar [pass] timestamp #2: epoch timestamps can be seconds, milliseconds or microsecond
hoqar [pass] timestamp #3: time zone abbreviations like CST are ambiguous across region
hoqar [pass] timestamp #4: ISO 8601 allows week dates and ordinal dates as well as cale
hoqar [pass] timestamp #5: leap seconds exist in UTC but most systems ignore them
hoqar [repair] timestamp #6: adding a month to January 31 has no single right answer
hoqar [note] timestamp #7: the IANA time zone database changes several times a year
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
