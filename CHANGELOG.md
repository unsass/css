# Changelog

All notable changes to this project will be documented in this file. See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

## [3.3.1](https://github.com/unsass/css/compare/v3.3.0...v3.3.1) (2026-12-16)

### Bug Fixes

* **custom-properties:** keep a false fallback in create-var() ([548f16c](https://github.com/unsass/css/commit/548f16c2fa4a79a0a8dae4dc24920e0e2de4e59f))
* replace @unsass/utilities with @unsass/string to stop leaking stylelint comments ([0b3dd50](https://github.com/unsass/css/commit/0b3dd500666ad87eb5cf976c9db1eee392e214a3))

## [3.3.0](https://github.com/unsass/css/compare/v3.2.0...v3.3.0) (2026-09-19)

### Dependencies

* **deps:** require node >=22 ([f359337](https://github.com/unsass/css/commit/f3593376208e84adf6b7f0f1918a33fc1127e659))

## [3.2.0](https://github.com/unsass/css/compare/v3.1.0...v3.2.0) (2026-07-01)

### Dependencies

* **deps:** move sass from dependencies to peer/dev ([6a58e46](https://github.com/unsass/css/commit/6a58e46635c9fb98fc54e673581054a252cec8e5))

## [3.1.0](https://github.com/unsass/css/compare/v3.0.1...v3.1.0) (2026-01-03)

### Features

* feat: use the plain-CSS if() syntax ([9d372ec](https://github.com/unsass/css/commit/9d372ec))

### Dependencies

* chore(deps): bump to `sass` 1.97.1 ([736d6fa](https://github.com/unsass/css/commit/736d6fa))

## [3.0.1](https://github.com/unsass/css/compare/v3.0.0...v3.0.1) (2025-12-12)

### Dependencies

* chore(deps): bump to `sass` 1.95.0 ([c40697a](https://github.com/unsass/css/commit/c40697a))

## [3.0.0](https://github.com/unsass/css/compare/v2.3.0...v3.0.0) (2025-03-17)

* refactor: update comments ([36ed30e](https://github.com/unsass/css/commit/36ed30e))
* chore(deps)!: switch to node `>=18` ([6ff5692](https://github.com/unsass/css/commit/6ff5692))
* refactor(core)!: removed functions call in `index.scss` ([6663101](https://github.com/unsass/css/commit/6663101))


### BREAKING CHANGE

* removed functions call in `index.scss`

## [2.3.0](https://github.com/unsass/css/compare/v2.2.0...v2.3.0) (2023-03-06)


### Features

* **deps:** bump to `sass` 1.58.3 ([8364b29](https://github.com/unsass/css/commit/8364b29bb8216b6fc5fd71ea988ab504883a733d))


### Build System

* **deps:** bump to `sass` 1.56.1 ([f917fde](https://github.com/unsass/css/commit/f917fde44126a2e78a55be694a55153baf4e99aa))
* **deps:** drop node 14 for node 16 ([02623b1](https://github.com/unsass/css/commit/02623b1646893e12aa928de7fc0c5d19849f70f3))

## [2.2.0](https://github.com/unsass/css/compare/v2.1.1...v2.2.0) (2022-09-21)


### Features

* forward functions ([899e033](https://github.com/unsass/css/commit/899e03396f296e0f2d17cbe07d5a2b5b9031c2d2))

## [2.1.1](https://github.com/unsass/css/compare/v2.1.0...v2.1.1) (2022-09-13)


### Bug Fixes

* remove conditional error who create problem ([100c888](https://github.com/unsass/css/commit/100c888021db1e831245cba75cde17c89afae6ae))

## [2.1.0](https://github.com/unsass/css/compare/v2.0.3...v2.1.0) (2022-08-17)


### Features

* **selector:** add selector mixin ([391b546](https://github.com/unsass/css/commit/391b54632f6d44f8478d73632bafc0e0d786fbcf))

## [2.0.3](https://github.com/unsass/css/compare/v2.0.2...v2.0.3) (2022-08-17)


### Bug Fixes

* packages vulnerabilities ([89684dd](https://github.com/unsass/css/commit/89684dd0868b5e50d25e60ae0607abb5e11aca2a))

## [2.0.2](https://github.com/unsass/css/compare/v2.0.1...v2.0.2) (2022-06-10)


### Bug Fixes

* bad `[@use](https://github.com/use)` path on `_mixins.scss` ([686bf81](https://github.com/unsass/css/commit/686bf81818fad6fae3a909dd7a8d32cfff24a56f))

## [2.0.1](https://github.com/unsass/css/compare/v2.0.0...v2.0.1) (2022-06-10)


### Bug Fixes

* update package.json ([f09784d](https://github.com/unsass/css/commit/f09784dbfe51bcf353f447be8c160884ab10ed9a))

## [2.0.0](https://github.com/unsass/css/compare/v1.0.0...v2.0.0) (2022-06-10)


### ⚠ BREAKING CHANGES

* move `_mixins.scss` on `src` folder
* **custom properties:** add custom properties functions

### Features

* **custom properties:** add custom properties functions ([af4acf0](https://github.com/unsass/css/commit/af4acf0484b5af057f783eb4ee77b382e2993d78))


### Code Refactoring

* move `_mixins.scss` on `src` folder ([9ccb0f7](https://github.com/unsass/css/commit/9ccb0f7d4b12407585a34270e1c04e31daf4d914))

## 1.0.0 (2022-03-01)


### Features

* **declaration:** add mixin ([ca7234a](https://github.com/unsass/css/commit/ca7234a546260b0fd2862ab60d1d4593b7833b06))
