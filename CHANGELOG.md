# Changelog

All notable changes to `laranail/demo-mode` are documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-12-15

### Changed -- `laravel/framework` floor raised to 13.46

- `laravel/framework` now requires `^13.46`. Releases from 13.0.0 to 13.45.x are named by security
  advisories published on 2026-11-17, 2026-11-24, 2026-12-02 and 2026-12-09, and Composer's security
  blocking refuses them, so no installation could resolve to them anyway; the constraint now says so.

### Added

- **Views and translations also answer to `laranail/demo-mode::`**, the composer package name, over
  the same paths as `laranail-demo-mode::`, which stays for Blade tags. This comes from
  `laranail/package-tools` `v0.1.3`.

### Changed

- **A guard now keeps literal credentials out of the tests**, and every generated credential's
  purpose a single word. `NoLiteralCredentialsTest` runs package-tools' `AssertsNoLiteralCredentials`
  over `tests/`, so secret scanning has nothing to report. Requires
  `laranail/package-tools ^0.1.10`.
- `laravel/framework ^13.0` is now declared in `require`. `src/` uses `Dispatchable` from `Illuminate\Foundation`, which no `illuminate/*` component ships, so the dependency only arrived through the host application.
- **The on-demand reset route is named `laranail-demo-mode.reset`**, was `demo-mode.reset`. Route
  names share one flat registry with the host and every other package, so a bare name could be
  silently replaced. The URL (`POST {prefix}/reset`) is unchanged. Requires
  `laranail/package-tools` `^0.1.3` for `hasDeprecatedRouteNames()`.

- The PHP floor is `^8.4.1`, up from `^8.4`. `laranail/package-tools` and `laranail/console`
  are `^8.4.1`, so a resolver that took the manifest at its word and pinned the platform to
  8.4.0 could not install them. Dependabot does exactly that, and had been failing on it.

### Deprecated

- The `demo-mode.reset` route name. It still resolves through `route()` to the same URL, with one
  `E_USER_DEPRECATED` notice per process, until the next minor after 0.1. `Route::has()` and
  `routeIs()` do not see it; use `laranail-demo-mode.reset` there.

### Fixed

- The README sent vulnerability reports to `opensource@simtabi.com`, the community inbox. It now names
  `security@simtabi.com`, the dedicated disclosure address.

## [0.1.0] - 2026-07-11

Initial public release.

[Unreleased]: https://github.com/laranail/demo-mode/compare/v0.2.0...HEAD
[0.2.0]: https://github.com/laranail/demo-mode/compare/v0.1.0...v0.2.0
