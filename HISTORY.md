# [3.0.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v2.1.1...v3.0.0) (2026-12-03)


### Features

* **devbase:** remove RTK ([6555867](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/6555867d97011b4c7426a9c3ddc123a227b09570))


### BREAKING CHANGES

* **devbase:** the installRtk and rtkVersion options are removed and the rtk
binary is no longer installed in the container. Consumers must move from
devbase:2 to devbase:3 and drop both options if they set them; see "Migrating to
3.0.0" in the README.

## [2.1.1](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v2.1.0...v2.1.1) (2026-10-28)


### Bug Fixes

* **devbase:** repair the gh config directory's ownership after a UID remap ([9399e98](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/9399e98edfe622512a4b35e5f57fccd93e5cf117))

# [2.1.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v2.0.2...v2.1.0) (2026-10-28)


### Features

* **devbase:** persist the gh login across container rebuilds ([3911b5a](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/3911b5aaadf44052ac99659eaff733cbf6822c51))

## [2.0.2](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v2.0.1...v2.0.2) (2026-10-23)


### Bug Fixes

* **devbase:** drop the nonexistent anthropic.claude-vscode extension ([1049db9](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/1049db93a827d52ea1eea3266836983aa9ec9f42))

## [2.0.1](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v2.0.0...v2.0.1) (2026-09-09)


### Bug Fixes

* **devbase:** drop Claude Code from the Feature description ([3a8b7f7](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/3a8b7f761199c98e658db8721c7e10f0a3f29f7f))

# [2.0.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.7.1...v2.0.0) (2026-09-09)


### Features

* **devbase:** stop installing the Claude Code CLI ([d2374e7](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/d2374e7c1bb20c69eee4cbfcb7c07335c9b5a783))


### BREAKING CHANGES

* **devbase:** devbase no longer installs the Claude Code CLI. A container
built from 2.x has no `claude` on PATH unless the repository lists
ghcr.io/anthropics/devcontainer-features/claude-code:1 itself. The Claude Code
VS Code extension is unaffected — it runs its own bundled runtime. Consumers
pin devbase:1, so this reaches nobody until they change that reference to
devbase:2 and re-resolve any committed devcontainer-lock.json; see "Migrating
to 2.0.0" in README.md.

Refs RSRMID-3053.

## [1.7.1](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.7.0...v1.7.1) (2026-09-08)


### Bug Fixes

* **devbase:** report a history mount that is a directory instead of linking it ([3832475](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/3832475cbda341bda084324d6f535132c8656f12))

# [1.7.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.6.0...v1.7.0) (2026-08-28)


### Features

* **devbase:** read devEngines.packageManager for the pnpm version ([14041a2](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/14041a2c393e8d6bda9ad8108637ac46383acdca))

# [1.6.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.5.0...v1.6.0) (2026-08-28)


### Features

* **devbase:** install the pnpm the repository declared ([b38f079](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/b38f0792c51ebe0f90d1f5c397458e0ac319d075))

# [1.5.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.4.0...v1.5.0) (2026-08-21)


### Features

* **devbase:** give every container a UTF-8 locale ([447db08](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/447db0864a59b54077332d0c7161cca28867cd37))

# [1.4.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.3.0...v1.4.0) (2026-08-21)


### Features

* **devbase:** repair SSH commit signing from the forwarded agent ([ceb948a](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/ceb948a2e5e304339c7fe169483fc191e18979c0))

# [1.3.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.2.2...v1.3.0) (2026-08-19)


### Features

* **devbase:** hide node_modules in the shipped VS Code settings ([b5af6e7](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/b5af6e7af58e4ff0f1ccb7ec1eff4cb675ea1ad4))

## [1.2.2](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.2.1...v1.2.2) (2026-08-18)


### Bug Fixes

* **devbase:** stop claiming the Feature installs no runtime ([e59d5c6](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/e59d5c675d27f1aead5982caf4ae4eadbb088a18))

## [1.2.1](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.2.0...v1.2.1) (2026-08-18)


### Bug Fixes

* **devcontainer:** fail the build on a stale working-tree Feature copy ([bcdee56](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/bcdee56b5f0f744a65e5ae39801da0e6acca0d2d))

# [1.2.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.1.0...v1.2.0) (2026-08-18)


### Features

* **devbase:** depend on the node feature and drop installPnpm ([b515efc](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/b515efc8087eec98b1634065f6442da550276d4b))

# [1.1.0](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/compare/v1.0.0...v1.1.0) (2026-08-18)


### Bug Fixes

* **devbase:** bootstrap shell history instead of waiting for a file to appear ([e3bbf29](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/e3bbf29e13f88b6bbe8071e0541c9faa0656910d))


### Features

* **devbase:** install github-cli and claude-code via dependsOn ([b7c66b9](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/b7c66b97e84b63c2fc3a179db84bc97296e5afda))

# 1.0.0 (2026-08-17)


### Bug Fixes

* **devbase:** detect CI by the variable GitHub Actions actually sets ([234645f](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/234645f606b32852f8a8db055a5680a82d5e4e59))
* **devbase:** escape option values written to config.env ([1cf025c](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/1cf025c374c1dc4272cf09fd24ba629138b7c420))
* **devbase:** honour an explicitly empty timezone and globalPackages ([aad4ccc](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/aad4ccc9e1931f8c9318166413b1ae6773cd6a0c))


### Features

* **devbase:** add the devbase devcontainer Feature ([954d76b](https://github.com/centralnicgroup-opensource/rtldev-middleware-devcontainer-features/commit/954d76b5709f0d0d56d094a3f9f3ec77c4a19fc2))
