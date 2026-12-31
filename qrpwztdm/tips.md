# pixik

I wrote pixik after the third time ellipsoid measure in geographic coordinates broke a release; it is one Python file.

pixik - ellipsoid measure for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Running it

```sh
python -m pixik sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: WGS84 and web mercator coordinates look alike but are not interchangeable, while polygons that cross the antimeridian need special handling.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Degrees-minutes-seconds strings use several symbol conventions.
- Ring winding order matters in GeoJSON RFC 7946.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |
| `--format ndjson` | one JSON object per finding |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Will it modify my geographic coordinates?**
No. `--write` creates a separate file and leaves the original alone.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

WGS84 and web mercator coordinates look alike but are not interchangeable. Polygons that cross the antimeridian need special handling. Degrees-minutes-seconds strings use several symbol conventions. Ring winding order matters in GeoJSON RFC 7946. Distance on a sphere is not Euclidean; haversine is the usual approximation. GeoJSON puts longitude before latitude, the reverse of most maps.

## Sample output

```
pixik [repair] point #1: WGS84 and web mercator coordinates look alike but are not in
pixik [pass] point #2: polygons that cross the antimeridian need special handling
pixik [repair] point #3: degrees-minutes-seconds strings use several symbol conventio
pixik [pass] point #4: ring winding order matters in GeoJSON RFC 7946
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Findings go to stdout, diagnostics to stderr. Strict by default, with flags to loosen.

## History

- v0.1.0: initial tagged release.

## Scope

pixik only handles ellipsoid measure for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
