# lagez

lagez exists because volume checkup on Dockerfiles kept going wrong in our scripts.

lagez - volume checkup for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Motivation

Background. Build arguments declared before FROM are only visible to FROM lines. On top of that, a .dockerignore file controls what reaches the build context.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m lagez sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--fail-fast` | stop at the first finding |

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- The latest tag is mutable and breaks reproducible builds.
- ADD auto-extracts local tar archives while COPY does not.

## Questions

**How big can inputs be?**
Inputs are processed instruction by instruction, so size is bounded by disk, not memory.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Known gaps

Speed is secondary to correct, repeatable results.

## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

Build arguments declared before FROM are only visible to FROM lines. A .dockerignore file controls what reaches the build context. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. The latest tag is mutable and breaks reproducible builds. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## Sample output

```
lagez [pass] instruction #1: build arguments declared before FROM are only visible to FRO
lagez [repair] instruction #2: a .dockerignore file controls what reaches the build context
lagez [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
lagez [repair] instruction #4: the latest tag is mutable and breaks reproducible builds
lagez [note] instruction #5: ADD auto-extracts local tar archives while COPY does not
lagez [repair] instruction #6: each RUN line creates a layer, so cleanup in a later line do
lagez [note] instruction #7: build arguments declared before FROM are only visible to FRO
lagez [repair] instruction #8: a .dockerignore file controls what reaches the build context
lagez [repair] instruction #9: shell-form CMD runs under /bin/sh -c and does not receive si
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Strict by default, with flags to loosen. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
