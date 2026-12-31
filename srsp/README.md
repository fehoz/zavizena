# tumoj

tumoj exists because tracking health on URLs kept going wrong in our scripts.

tumoj - tracking health for URLs, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

Background. Percent-encoding is case-insensitive in hex digits but many tools compare bytes. On top of that, query parameter order is not significant to most servers but breaks naive caching.

## Running it

```sh
python -m tumoj sample.url
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.url"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- A path of /a/../b normalizes to /b, which some proxies skip.
- Default ports (80, 443) are usually dropped in canonical form.
- Internationalized domain names are compared in punycode form.
- The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--format ndjson` | one JSON object per finding |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Only the common dialects are covered; exotic ones are reported as unknown.

## Helping out

Patches with a fixture are easy to merge.

## Notes on URLs

Percent-encoding is case-insensitive in hex digits but many tools compare bytes. Query parameter order is not significant to most servers but breaks naive caching. A path of /a/../b normalizes to /b, which some proxies skip. Default ports (80, 443) are usually dropped in canonical form. Internationalized domain names are compared in punycode form. The WHATWG URL standard and RFC 3986 parse some inputs differently.

## Sample output

```
tumoj [note] URL #1: percent-encoding is case-insensitive in hex digits but many 
tumoj [note] URL #2: query parameter order is not significant to most servers but
tumoj [pass] URL #3: a path of /a/../b normalizes to /b, which some proxies skip
tumoj [pass] URL #4: default ports (80, 443) are usually dropped in canonical for
tumoj [note] URL #5: internationalized domain names are compared in punycode form
tumoj [repair] URL #6: the WHATWG URL standard and RFC 3986 parse some inputs diffe
tumoj [repair] URL #7: percent-encoding is case-insensitive in hex digits but many 
tumoj [repair] URL #8: query parameter order is not significant to most servers but
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

tumoj only handles tracking health for URLs. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
