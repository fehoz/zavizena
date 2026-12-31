# zuqel

I wrote zuqel after the third time userns baseline in Dockerfiles broke a release; it is one Python file.

zuqel - userns baseline for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

The short version: the latest tag is mutable and breaks reproducible builds. Also, ADD auto-extracts local tar archives while COPY does not.

## Running it

```sh
python -m zuqel sample.docker
```

From code:

```python
from main import run

code = run(["--write", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- A .dockerignore file controls what reaches the build context.
- Build arguments declared before FROM are only visible to FROM lines.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--limit N` | inspect at most N instructions |
| `--silent` | suppress output; rely on the exit code |
| `--write` | save a repaired copy as <input>.fixed |
| `-` | read from stdin |

## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Bug reports with a tiny reproducing instruction get fixed first.

## Notes on Dockerfiles

The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. A .dockerignore file controls what reaches the build context. Build arguments declared before FROM are only visible to FROM lines. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
zuqel [note] instruction #1: the latest tag is mutable and breaks reproducible builds
zuqel [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
zuqel [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
zuqel [note] instruction #4: a .dockerignore file controls what reaches the build context
zuqel [pass] instruction #5: build arguments declared before FROM are only visible to FRO
zuqel [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
zuqel [note] instruction #7: the latest tag is mutable and breaks reproducible builds
zuqel [repair] instruction #8: ADD auto-extracts local tar archives while COPY does not
zuqel [note] instruction #9: each RUN line creates a layer, so cleanup in a later line do
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Flags only, no config file. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

zuqel only handles userns baseline for Dockerfiles. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
