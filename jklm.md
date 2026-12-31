# qijub

I wrote qijub after the third time dimension roster in measured quantities broke a release; it is one TypeScript file.

qijub - dimension roster for measured quantities, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

It is easy to assume this is solved. It is not: floating-point rounding makes repeated unit conversion drift, while the abbreviation m can mean metre or minute depending on context.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx qijub sample.units
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.units"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N quantitys |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## What it catches

- Fahrenheit-Celsius conversion has an offset, so ratios do not survive it.
- Dimensionless ratios still need a stated base to compare.
- KB means 1000 bytes and KiB means 1024, and tools mix them freely.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Will it modify my measured quantities?**
No. `--write` creates a separate file and leaves the original alone.


## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on measured quantities

Floating-point rounding makes repeated unit conversion drift. The abbreviation m can mean metre or minute depending on context. Fahrenheit-Celsius conversion has an offset, so ratios do not survive it. Dimensionless ratios still need a stated base to compare. KB means 1000 bytes and KiB means 1024, and tools mix them freely. US customary and imperial gallons differ by about 20 percent.

## Sample output

```
qijub [note] quantity #1: floating-point rounding makes repeated unit conversion drift
qijub [repair] quantity #2: the abbreviation m can mean metre or minute depending on con
qijub [pass] quantity #3: Fahrenheit-Celsius conversion has an offset, so ratios do no
qijub [note] quantity #4: dimensionless ratios still need a stated base to compare
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

qijub only handles dimension roster for measured quantities. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
