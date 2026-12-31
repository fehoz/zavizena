# laxaj

I wrote laxaj after the third time ksk overview in DNS records broke a release; it is one TypeScript file.

laxaj - ksk overview for DNS records, in TypeScript


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
npm install github:fehoz/zavizena
```

Single file, standard library only. Works on Node 20 or newer.

## Running it

```sh
npx laxaj sample.dns
```

From code:

```ts
import { run } from "./index";

process.exitCode = run(["--write", "sample.dns"]);
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--write` | save a repaired copy as <input>.fixed |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Motivation

Background. TXT records longer than 255 bytes are split into several strings. On top of that, SPF allows at most 10 DNS lookups during evaluation.

## What it catches

- TTLs are cached by resolvers, so lowering one takes effect only after the old TTL.
- Trailing dots make a name absolute; without one it may be completed with a search domain.
- Wildcard records do not match names that exist with other types.
- A CNAME cannot coexist with other records at the same name.

## Questions

**Will it modify my DNS records?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Bug reports with a tiny reproducing record get fixed first.

## Notes on DNS records

TXT records longer than 255 bytes are split into several strings. SPF allows at most 10 DNS lookups during evaluation. TTLs are cached by resolvers, so lowering one takes effect only after the old TTL. Trailing dots make a name absolute; without one it may be completed with a search domain. Wildcard records do not match names that exist with other types. A CNAME cannot coexist with other records at the same name.

## Sample output

```
laxaj [pass] record #1: TXT records longer than 255 bytes are split into several str
laxaj [note] record #2: SPF allows at most 10 DNS lookups during evaluation
laxaj [pass] record #3: TTLs are cached by resolvers, so lowering one takes effect o
laxaj [repair] record #4: trailing dots make a name absolute; without one it may be co
laxaj [note] record #5: wildcard records do not match names that exist with other ty
laxaj [pass] record #6: a CNAME cannot coexist with other records at the same name
laxaj [note] record #7: TXT records longer than 255 bytes are split into several str
laxaj [repair] record #8: SPF allows at most 10 DNS lookups during evaluation
laxaj [repair] record #9: TTLs are cached by resolvers, so lowering one takes effect o
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
