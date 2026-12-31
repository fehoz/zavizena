# golir

I wrote golir after the third time munsell inventory in color values broke a release; it is one Python file.

golir - munsell inventory for color values, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m golir sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--fail-fast` | stop at the first finding |
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |

## Motivation

Background. Hex colors come in 3, 4, 6 and 8 digit forms. On top of that, alpha may be written as 0-1 or as a percentage.

## What it catches

- SRGB values are gamma-encoded, so averaging them darkens the result.
- HSL lightness is not perceptually uniform; OKLCH is closer.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Questions

**How big can inputs be?**
Inputs are processed color by color, so size is bounded by disk, not memory.

**Will it modify my color values?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Bug reports with a tiny reproducing color get fixed first.

## Notes on color values

Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. SRGB values are gamma-encoded, so averaging them darkens the result. HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
golir [note] color #1: hex colors come in 3, 4, 6 and 8 digit forms
golir [repair] color #2: alpha may be written as 0-1 or as a percentage
golir [pass] color #3: sRGB values are gamma-encoded, so averaging them darkens the
golir [repair] color #4: HSL lightness is not perceptually uniform; OKLCH is closer
golir [repair] color #5: named CSS colors differ slightly from X11 names with the sam
golir [note] color #6: WCAG contrast uses relative luminance, not perceived lightne
golir [note] color #7: hex colors come in 3, 4, 6 and 8 digit forms
golir [pass] color #8: alpha may be written as 0-1 or as a percentage
golir [repair] color #9: sRGB values are gamma-encoded, so averaging them darkens the
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Output is ordered and reproducible. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.

## Scope

golir only handles munsell inventory for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
