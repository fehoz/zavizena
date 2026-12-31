# xegeg

I wrote xegeg after the third time stub leak in DNS records broke a release; it is one TypeScript file.

xegeg - stub leak for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

It is easy to assume this is solved. It is not: TTLs are cached by resolvers, so lowering one takes effect only after the old TTL, while wildcard records do not match names that exist with other types.

## Running it

```sh
npx xegeg sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--format ndjson", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Trailing dots make a name absolute; without one it may be completed with a search domain.
- TXT records longer than 255 bytes are split into several strings.
- SPF allows at most 10 DNS lookups during evaluation.

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `--limit N` | inspect at most N records |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed records are flagged, not repaired.

## Helping out

Patches with a fixture are easy to merge.

## Notes on DNS records

TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Wildcard records do not match names that exist with other types. Trailing dots make a name absolute; without one it may be completed with a search domain. TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. A CNAME cannot coexist with other records at the same name.

## Sample output

```
xegeg [pass] record #1: TTLs are cached by resolvers, so lowering one takes effect o
xegeg [note] record #2: wildcard records do not match names that exist with other ty
xegeg [note] record #3: trailing dots make a name absolute; without one it may be co
xegeg [repair] record #4: TXT records longer than 255 bytes are split into several str
xegeg [repair] record #5: SPF allows at most 10 DNS lookups during evaluation
xegeg [note] record #6: a CNAME cannot coexist with other records at the same name
xegeg [repair] record #7: TTLs are cached by resolvers, so lowering one takes effect o
xegeg [pass] record #8: wildcard records do not match names that exist with other ty
xegeg [repair] record #9: trailing dots make a name absolute; without one it may be co
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr. Flags only, no config file.

## History

- v0.1.0: initial tagged release.

## Scope

xegeg only handles stub leak for DNS records. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
