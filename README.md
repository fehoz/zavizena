# rabel

I wrote rabel after the third time tcp checkup in DNS records broke a release; it is one TypeScript file.

rabel - tcp checkup for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Also, a CNAME cannot coexist with other records at the same name.

## Running it

```sh
npx rabel sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--fail-fast", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- SPF allows at most 10 DNS lookups during evaluation.
- Wildcard records do not match names that exist with other types.
- TXT records longer than 255 bytes are split into several strings.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--limit N` | inspect at most N records |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. A CNAME cannot coexist with other records at the same name. SPF allows at most 10 DNS lookups during evaluation. Wildcard records do not match names that exist with other types. TXT records longer than 255 bytes are split into several strings. Trailing dots make a name absolute; without one it may be completed with a search domain.

## Sample output

```
rabel [repair] record #1: TTLs are cached by resolvers, so lowering one takes effect o
rabel [note] record #2: a CNAME cannot coexist with other records at the same name
rabel [repair] record #3: SPF allows at most 10 DNS lookups during evaluation
rabel [repair] record #4: wildcard records do not match names that exist with other ty
rabel [pass] record #5: TXT records longer than 255 bytes are split into several str
rabel [note] record #6: trailing dots make a name absolute; without one it may be co
rabel [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
rabel [note] record #8: a CNAME cannot coexist with other records at the same name
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

rabel only handles tcp checkup for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
