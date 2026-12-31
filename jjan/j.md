# mesoh

mesoh is a Python utility that inspects geographic coordinates for meridian hotspot issues and returns a precise exit code.

mesoh - meridian hotspot for geographic coordinates, in Python


## Links

- [Releases](https://github.com/fehoz/zavizena/releases) and [wiki](https://github.com/fehoz/zavizena/wiki)

## Running it

```sh
python -m mesoh sample.geo
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.geo"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Motivation

It is easy to assume this is solved. It is not: degrees-minutes-seconds strings use several symbol conventions, while GeoJSON puts longitude before latitude, the reverse of most maps.

## Getting it

```sh
pip install git+https://github.com/fehoz/zavizena
```

Single file, standard library only. Works on Python 3.10 or newer.

## What it catches

- Ring winding order matters in GeoJSON RFC 7946.
- Polygons that cross the antimeridian need special handling.
- Distance on a sphere is not Euclidean; haversine is the usual approximation.

## Flags

| Option | Effect |
|---|---|
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--limit N` | inspect at most N points |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed points are flagged, not repaired.

## Questions

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.


## Helping out

Patches with a fixture are easy to merge.

## Notes on geographic coordinates

Degrees-minutes-seconds strings use several symbol conventions. GeoJSON puts longitude before latitude, the reverse of most maps. Ring winding order matters in GeoJSON RFC 7946. Polygons that cross the antimeridian need special handling. Distance on a sphere is not Euclidean; haversine is the usual approximation. WGS84 and web mercator coordinates look alike but are not interchangeable.

## Sample output

```
mesoh [pass] point #1: degrees-minutes-seconds strings use several symbol conventio
mesoh [note] point #2: GeoJSON puts longitude before latitude, the reverse of most 
mesoh [repair] point #3: ring winding order matters in GeoJSON RFC 7946
mesoh [repair] point #4: polygons that cross the antimeridian need special handling
mesoh [pass] point #5: distance on a sphere is not Euclidean; haversine is the usua
mesoh [note] point #6: WGS84 and web mercator coordinates look alike but are not in
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Ambiguity is reported, never guessed. Output is ordered and reproducible. Findings go to stdout, diagnostics to stderr.

## History

- v0.1.0: initial tagged release.

## Scope

mesoh only handles meridian hotspot for geographic coordinates. Anything outside that, such as converting formats or fixing unrelated problems, is left to other tools so the output stays small and predictable.
