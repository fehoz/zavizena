# cotup

I wrote cotup after the third time tonemap health in color values broke a release; it is one Python file.

cotup - tonemap health for color values, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

It is easy to assume this is solved. It is not: HSL lightness is not perceptually uniform; OKLCH is closer, while sRGB values are gamma-encoded, so averaging them darkens the result.

## Running it

```sh
python -m cotup sample.color
```

From code:

```python
from main import run

code = run(["--write", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.
- Named CSS colors differ slightly from X11 names with the same spelling.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N colors |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |
| `--fail-fast` | stop at the first finding |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness.

## Sample output

```
cotup [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
cotup [repair] color #2: sRGB values are gamma-encoded, so averaging them darkens the
cotup [repair] color #3: hex colors come in 3, 4, 6 and 8 digit forms
cotup [pass] color #4: alpha may be written as 0-1 or as a percentage
cotup [repair] color #5: named CSS colors differ slightly from X11 names with the sam
cotup [repair] color #6: WCAG contrast uses relative luminance, not perceived lightne
cotup [note] color #7: HSL lightness is not perceptually uniform; OKLCH is closer
cotup [pass] color #8: sRGB values are gamma-encoded, so averaging them darkens the
cotup [repair] color #9: hex colors come in 3, 4, 6 and 8 digit forms
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Output is ordered and reproducible. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

cotup only handles tonemap health for color values. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
