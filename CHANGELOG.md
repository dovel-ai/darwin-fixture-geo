# Changelog

## v0.41.0 (2027-01-02)

### Breaking changes

- `Heading` has been renamed to `Course` (`Heading` -> `Course`); its behavior is unchanged.

## v0.40.0 (2027-01-01)

### Breaking changes

- The deprecated `Blend` function has been removed; use `Interpolate` instead (`Blend` -> `Interpolate`).

## v0.39.2 (2027-01-01)

### Added

- `Interpolate`, which replaces `Blend`.

### Deprecated

- `Blend` is deprecated in favor of `Interpolate` and will be removed in the next minor release.

## v0.39.1 (2026-12-31)

### Fixed

- Distances between identical points are exactly 0.

## v0.39.0 (2026-12-31)

### Breaking changes

- `Lerp` has been renamed to `Blend` (`Lerp` -> `Blend`); its behavior is unchanged.

## v0.38.0 (2026-12-30)

### Breaking changes

- The deprecated `PointString` function has been removed; use `Render` instead (`PointString` -> `Render`).

## v0.37.2 (2026-12-30)

### Added

- `Render`, which replaces `PointString`.

### Deprecated

- `PointString` is deprecated in favor of `Render` and will be removed in the next minor release.

## v0.37.1 (2026-12-29)

### Fixed

- Bearings are returned in [0, 360) instead of (-180, 180].

## v0.37.0 (2026-12-29)

### Breaking changes

- `Format` has been renamed to `PointString` (`Format` -> `PointString`); its behavior is unchanged.

## v0.36.0 (2026-12-28)

### Breaking changes

- The deprecated `Parse` function has been removed; use `PointFromString` instead (`Parse` -> `PointFromString`).

## v0.35.2 (2026-12-28)

### Added

- `PointFromString`, which replaces `Parse`.

### Deprecated

- `Parse` is deprecated in favor of `PointFromString` and will be removed in the next minor release.

## v0.35.1 (2026-12-27)

### Fixed

- Parsing accepts surrounding whitespace.

## v0.35.0 (2026-12-27)

### Breaking changes

- `ParsePoint` has been renamed to `Parse` (`ParsePoint` -> `Parse`); its behavior is unchanged.

## v0.34.0 (2026-12-26)

### Breaking changes

- The deprecated `GreatCircleDistance` function has been removed; use `DistanceKm` instead (`GreatCircleDistance` -> `DistanceKm`).

## v0.33.2 (2026-12-26)

### Added

- `DistanceKm`, which replaces `GreatCircleDistance`.

### Deprecated

- `GreatCircleDistance` is deprecated in favor of `DistanceKm` and will be removed in the next minor release.

## v0.33.1 (2026-12-25)

### Fixed

- Longitudes are normalized to (-180, 180] so points across the antimeridian compare equal.

## v0.33.0 (2026-12-25)

### Breaking changes

- `HaversineDistance` has been renamed to `GreatCircleDistance` (`HaversineDistance` -> `GreatCircleDistance`); its behavior is unchanged.

## v0.32.0 (2026-12-24)

### Breaking changes

- The deprecated `InitialBearing` function has been removed; use `Heading` instead (`InitialBearing` -> `Heading`).

## v0.31.2 (2026-12-24)

### Added

- `Heading`, which replaces `InitialBearing`.

### Deprecated

- `InitialBearing` is deprecated in favor of `Heading` and will be removed in the next minor release.

## v0.31.1 (2026-12-23)

### Fixed

- Latitudes outside [-90, 90] are clamped before any calculation.

## v0.31.0 (2026-12-23)

### Breaking changes

- `Bearing` has been renamed to `InitialBearing` (`Bearing` -> `InitialBearing`); its behavior is unchanged.

## v0.30.0 (2026-12-22)

### Breaking changes

- The deprecated `Slerp` function has been removed; use `Lerp` instead (`Slerp` -> `Lerp`).

## v0.29.2 (2026-12-22)

### Added

- `Lerp`, which replaces `Slerp`.

### Deprecated

- `Slerp` is deprecated in favor of `Lerp` and will be removed in the next minor release.

## v0.29.1 (2026-12-21)

### Fixed

- Distances between identical points are exactly 0.

## v0.29.0 (2026-12-21)

### Breaking changes

- `Interpolate` has been renamed to `Slerp` (`Interpolate` -> `Slerp`); its behavior is unchanged.

## v0.28.0 (2026-12-20)

### Breaking changes

- The deprecated `FormatPoint` function has been removed; use `Format` instead (`FormatPoint` -> `Format`).

## v0.27.2 (2026-12-20)

### Added

- `Format`, which replaces `FormatPoint`.

### Deprecated

- `FormatPoint` is deprecated in favor of `Format` and will be removed in the next minor release.

## v0.27.1 (2026-12-19)

### Fixed

- Bearings are returned in [0, 360) instead of (-180, 180].

## v0.27.0 (2026-12-19)

### Breaking changes

- `Encode` has been renamed to `FormatPoint` (`Encode` -> `FormatPoint`); its behavior is unchanged.

## v0.26.0 (2026-12-18)

### Breaking changes

- The deprecated `ReadPoint` function has been removed; use `ParsePoint` instead (`ReadPoint` -> `ParsePoint`).

## v0.25.2 (2026-12-18)

### Added

- `ParsePoint`, which replaces `ReadPoint`.

### Deprecated

- `ReadPoint` is deprecated in favor of `ParsePoint` and will be removed in the next minor release.

## v0.25.1 (2026-12-17)

### Fixed

- Parsing accepts surrounding whitespace.

## v0.25.0 (2026-12-17)

### Breaking changes

- `Decode` has been renamed to `ReadPoint` (`Decode` -> `ReadPoint`); its behavior is unchanged.

## v0.24.0 (2026-12-16)

### Breaking changes

- The deprecated `Distance` function has been removed; use `HaversineDistance` instead (`Distance` -> `HaversineDistance`).

## v0.23.2 (2026-12-16)

### Added

- `HaversineDistance`, which replaces `Distance`.

### Deprecated

- `Distance` is deprecated in favor of `HaversineDistance` and will be removed in the next minor release.

## v0.23.1 (2026-12-15)

### Fixed

- Longitudes are normalized to (-180, 180] so points across the antimeridian compare equal.

## v0.23.0 (2026-12-14)

### Breaking changes

- `Dist` has been renamed to `Distance` (`Dist` -> `Distance`); its behavior is unchanged.

## v0.22.0 (2026-12-13)

### Breaking changes

- The deprecated `Azimuth` function has been removed; use `Bearing` instead (`Azimuth` -> `Bearing`).

## v0.21.2 (2026-12-12)

### Added

- `Bearing`, which replaces `Azimuth`.

### Deprecated

- `Azimuth` is deprecated in favor of `Bearing` and will be removed in the next minor release.

## v0.21.1 (2026-12-11)

### Fixed

- Latitudes outside [-90, 90] are clamped before any calculation.

## v0.21.0 (2026-12-10)

### Breaking changes

- `Course` has been renamed to `Azimuth` (`Course` -> `Azimuth`); its behavior is unchanged.

## v0.20.0 (2026-12-09)

### Breaking changes

- The deprecated `Blend` function has been removed; use `Interpolate` instead (`Blend` -> `Interpolate`).

## v0.19.2 (2026-12-08)

### Added

- `Interpolate`, which replaces `Blend`.

### Deprecated

- `Blend` is deprecated in favor of `Interpolate` and will be removed in the next minor release.

## v0.19.1 (2026-12-08)

### Fixed

- Distances between identical points are exactly 0.

## v0.19.0 (2026-12-07)

### Breaking changes

- `Lerp` has been renamed to `Blend` (`Lerp` -> `Blend`); its behavior is unchanged.

## v0.18.0 (2026-12-06)

### Breaking changes

- The deprecated `Render` function has been removed; use `Encode` instead (`Render` -> `Encode`).

## v0.17.2 (2026-12-06)

### Added

- `Encode`, which replaces `Render`.

### Deprecated

- `Render` is deprecated in favor of `Encode` and will be removed in the next minor release.

## v0.17.1 (2026-12-05)

### Fixed

- Bearings are returned in [0, 360) instead of (-180, 180].

## v0.17.0 (2026-12-05)

### Breaking changes

- `PointString` has been renamed to `Render` (`PointString` -> `Render`); its behavior is unchanged.

## v0.16.0 (2026-12-04)

### Breaking changes

- The deprecated `PointFromString` function has been removed; use `Decode` instead (`PointFromString` -> `Decode`).

## v0.15.2 (2026-12-03)

### Added

- `Decode`, which replaces `PointFromString`.

### Deprecated

- `PointFromString` is deprecated in favor of `Decode` and will be removed in the next minor release.

## v0.15.1 (2026-12-02)

### Fixed

- Parsing accepts surrounding whitespace.

## v0.15.0 (2026-12-01)

### Breaking changes

- `Parse` has been renamed to `PointFromString` (`Parse` -> `PointFromString`); its behavior is unchanged.

## v0.14.0 (2026-11-30)

### Breaking changes

- The deprecated `DistanceKm` function has been removed; use `Dist` instead (`DistanceKm` -> `Dist`).

## v0.13.2 (2026-11-29)

### Added

- `Dist`, which replaces `DistanceKm`.

### Deprecated

- `DistanceKm` is deprecated in favor of `Dist` and will be removed in the next minor release.

## v0.13.1 (2026-11-29)

### Fixed

- Longitudes are normalized to (-180, 180] so points across the antimeridian compare equal.

## v0.13.0 (2026-11-28)

### Breaking changes

- `GreatCircleDistance` has been renamed to `DistanceKm` (`GreatCircleDistance` -> `DistanceKm`); its behavior is unchanged.

## v0.12.0 (2026-11-28)

### Breaking changes

- The deprecated `Heading` function has been removed; use `Course` instead (`Heading` -> `Course`).

## v0.11.2 (2026-11-27)

### Added

- `Course`, which replaces `Heading`.

### Deprecated

- `Heading` is deprecated in favor of `Course` and will be removed in the next minor release.

## v0.11.1 (2026-11-27)

### Fixed

- Latitudes outside [-90, 90] are clamped before any calculation.

## v0.11.0 (2026-11-26)

### Breaking changes

- `InitialBearing` has been renamed to `Heading` (`InitialBearing` -> `Heading`); its behavior is unchanged.

## v0.10.0 (2026-11-26)

### Breaking changes

- The deprecated `Slerp` function has been removed; use `Lerp` instead (`Slerp` -> `Lerp`).

## v0.9.2 (2026-11-25)

### Added

- `Lerp`, which replaces `Slerp`.

### Deprecated

- `Slerp` is deprecated in favor of `Lerp` and will be removed in the next minor release.

## v0.9.1 (2026-11-25)

### Fixed

- Distances between identical points are exactly 0.

## v0.9.0 (2026-11-24)

### Breaking changes

- `Interpolate` has been renamed to `Slerp` (`Interpolate` -> `Slerp`); its behavior is unchanged.

## v0.8.0 (2026-11-24)

### Breaking changes

- The deprecated `Format` function has been removed; use `PointString` instead (`Format` -> `PointString`).

## v0.7.2 (2026-11-24)

### Added

- `PointString`, which replaces `Format`.

### Deprecated

- `Format` is deprecated in favor of `PointString` and will be removed in the next minor release.

## v0.7.1 (2026-11-23)

### Fixed

- Bearings are returned in [0, 360) instead of (-180, 180].

## v0.7.0 (2026-11-22)

### Breaking changes

- `FormatPoint` has been renamed to `Format` (`FormatPoint` -> `Format`); its behavior is unchanged.

## v0.6.0 (2026-11-22)

### Breaking changes

- The deprecated `ParsePoint` function has been removed; use `Parse` instead (`ParsePoint` -> `Parse`).

## v0.5.2 (2026-11-21)

### Added

- `Parse`, which replaces `ParsePoint`.

### Deprecated

- `ParsePoint` is deprecated in favor of `Parse` and will be removed in the next minor release.

## v0.5.1 (2026-11-21)

### Fixed

- Parsing accepts surrounding whitespace.

## v0.5.0 (2026-11-20)

### Breaking changes

- `Midpoint(a, b)` has been replaced by `Interpolate(a, b, fraction)` (`Midpoint` -> `Interpolate`): pass `0.5` as `fraction` for the point halfway between `a` and `b`, as `Midpoint` returned.

## v0.4.0 (2026-11-20)

### Breaking changes

- The deprecated `HaversineDistance` function has been removed; use `GreatCircleDistance` instead (`HaversineDistance` -> `GreatCircleDistance`).

## v0.3.2 (2026-11-19)

### Added

- `GreatCircleDistance`, which replaces `HaversineDistance`.

### Deprecated

- `HaversineDistance` is deprecated in favor of `GreatCircleDistance` and will be removed in the next minor release.

## v0.3.1 (2026-11-19)

### Fixed

- Longitudes are normalized to (-180, 180] so points across the antimeridian compare equal.

## v0.3.0 (2026-11-18)

### Breaking changes

- `Distance` has been renamed to `HaversineDistance` (`Distance` -> `HaversineDistance`); its behavior is unchanged.

## v0.2.0 (2026-11-18)

### Breaking changes

- The deprecated `Bearing` function has been removed; use `InitialBearing` instead (`Bearing` -> `InitialBearing`).

## v0.1.2 (2026-11-17)

### Added

- `InitialBearing`, which replaces `Bearing`.

### Deprecated

- `Bearing` is deprecated in favor of `InitialBearing` and will be removed in the next minor release.

## v0.1.1 (2026-11-17)

### Fixed

- Latitudes outside [-90, 90] are clamped before any calculation.

## v0.1.0

- First release: `Distance`, `Bearing`, `Midpoint`, `FormatPoint` and `ParsePoint`.
