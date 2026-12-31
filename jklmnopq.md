# puhuh

puhuh is a Python utility that inspects Dockerfiles for iidfile inventory issues and returns a precise exit code.

puhuh - iidfile inventory for Dockerfiles, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m puhuh sample.docker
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
| `-` | read from stdin |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |

## Motivation

Background. A .dockerignore file controls what reaches the build context. On top of that, ADD auto-extracts local tar archives while COPY does not.

## What it catches

- Each RUN line creates a layer, so cleanup in a later line does not shrink the image.
- Build arguments declared before FROM are only visible to FROM lines.
- The latest tag is mutable and breaks reproducible builds.

## Questions

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. ADD auto-extracts local tar archives while COPY does not. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds. Shell-form CMD runs under /bin/sh -c and does not receive signals directly.

## Sample output

```
puhuh [note] instruction #1: a .dockerignore file controls what reaches the build context
puhuh [pass] instruction #2: ADD auto-extracts local tar archives while COPY does not
puhuh [pass] instruction #3: each RUN line creates a layer, so cleanup in a later line do
puhuh [repair] instruction #4: build arguments declared before FROM are only visible to FRO
puhuh [repair] instruction #5: the latest tag is mutable and breaks reproducible builds
puhuh [pass] instruction #6: shell-form CMD runs under /bin/sh -c and does not receive si
puhuh [pass] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Flags only, no config file. Ambiguity is reported, never guessed. Output is ordered and reproducible.

## History

- v0.1.0: initial tagged release.
