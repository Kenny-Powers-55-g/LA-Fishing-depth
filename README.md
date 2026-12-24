# LA-Fishing-depth

Water depth tiles for [OceanCast](https://kenny-powers-55-g.github.io/LA-Fishing/map.html)'s "Depth at low tide"
map layer. They're kept here, out of the main [LA-Fishing](https://github.com/Kenny-Powers-55-g/LA-Fishing)
repository, so it stays small. This repository's GitHub Pages site, `https://kenny-powers-55-g.github.io/LA-Fishing-depth/`,
has the same web address (origin) as the main site, so the map can read the pixels.

**Not for navigation.** Depths come from surveys of different ages, and bottoms move.

## Coverage

The whole Louisiana coast, 88.90-94.30 W, 28.75-30.75 N, in 59 regions of 0.45 by 0.40 degrees (6 more boxes in
that grid have no water data). Zooms 10-14 (about 10 m pixels at zoom 14), 26,370 tiles, about 410 MB. Inland, the
lower Atchafalaya Basin lakes (Six Mile, Grand, Flat, Duck and others) are included from a USGS sonar survey.

The top-level `{z}` folders and `sources.json` are the old Barataria pilot, kept until the map reads the regions.

## Format

- `index.json`: every region, with its box and the zooms it has.
- `{region}/{z}/{x}/{y}.png`: 256 px Web Mercator (XYZ) tiles, RGBA.
  - `R * 256 + G` = depth in tenths of a foot below MLLW (mean lower low water, the datum charts use). For the
    Atchafalaya lakes (sources with `"ref": "atch"`), depth below the river's usual low level instead: 2.1 ft on
    the USGS Morgan City gauge 07381600 (`refgage`), which is 0.79 ft NAVD88.
  - `B` = index into `sources.json` `sources` (the survey or model the depth came from).
  - `A` = 255 where there's a depth; 0 for land, ground dry at low tide, or no data.
- `{region}/sources.json`: `generated`, `box` [W, S, E, N], `zmin`, `zmax`, `datum` ("MLLW"), `units` ("0.1 ft"), `sources`
  (index 0 empty; each `{n: name, y: year, k: "survey" | "estimated" | "none", via}`), and `tiles` (every tile that
  exists, per zoom, as `[x, y]`).

## Sources

Per pixel, a measured survey from either source (the newer one wins), then a model estimate:

- NOAA Office of Coast Survey, [BlueTopo](https://nauticalcharts.noaa.gov/data/bluetopo.html) (public domain).
- USGS CoNED Northern Gulf of Mexico topobathymetric model, 2022 (CPRA, US Army Corps of Engineers and NOAA
  surveys; public domain).
- USGS sonar survey of the Atchafalaya Basin lakes, 2014-17 (Kroes 2022, public domain), with the lake outlines
  from the same release. Between sonar tracks the depth is filled in and marked as estimated.
- NOAA [VDatum](https://vdatum.noaa.gov/) and NOAA tide station datums for the NAVD88 to MLLW conversion.

## Rebuilding

The build script is in the main repository: `scripts/depth_build.py` (instructions at its top). Run `build`
for each region with `--out` set to a clone of this repository (add `--lakes` with the output of
`scripts/depth_lakes.py` for the Atchafalaya boxes), then `index`. Then run
`DEPTH=<this clone> node tests/check_depth.js` in the main repository, and commit and push here.
