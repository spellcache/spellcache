# Changelog

## [0.5.1](https://github.com/spellcache/spellcache/compare/v0.5.0...v0.5.1) (2026-12-01)


### Bug Fixes

* **deps:** patch vulnerable transitive dependencies ([#84](https://github.com/spellcache/spellcache/issues/84)) ([2bbdbdf](https://github.com/spellcache/spellcache/commit/2bbdbdf721c9d48209381b39873f2ccffe6594b5))

## [0.5.0](https://github.com/spellcache/spellcache/compare/v0.4.0...v0.5.0) (2026-10-13)


### Features

* **web:** animate the first-player roll and name the right seat ([#50](https://github.com/spellcache/spellcache/issues/50)) ([a0bfe59](https://github.com/spellcache/spellcache/commit/a0bfe59f3e905e9724fa4154d89f4e19098f4438))


### Bug Fixes

* **web:** allow partner and background commander pairs ([#38](https://github.com/spellcache/spellcache/issues/38)) ([bf1d031](https://github.com/spellcache/spellcache/commit/bf1d03195a1ff5a6dc4d3a0bc49581a97a73a76d))
* **web:** show when a deck is dismantled ([#46](https://github.com/spellcache/spellcache/issues/46)) ([823a3a7](https://github.com/spellcache/spellcache/commit/823a3a73f63c0d780d09aa5154630df489894ecf))

## [0.4.0](https://github.com/spellcache/spellcache/compare/v0.3.1...v0.4.0) (2026-10-13)


### Features

* add a one-command installer ([#45](https://github.com/spellcache/spellcache/issues/45)) ([68fd53f](https://github.com/spellcache/spellcache/commit/68fd53f296a739b5df641271cfe4c4d2a62a3e4a))
* **android:** add a card scanner with batch review ([#42](https://github.com/spellcache/spellcache/issues/42)) ([5345ab5](https://github.com/spellcache/spellcache/commit/5345ab55a661993fc8120eff304f98c6c3744755))

## [0.3.1](https://github.com/spellcache/spellcache/compare/v0.3.0...v0.3.1) (2026-10-11)


### Bug Fixes

* **ci:** build arm64 images on native runners ([#36](https://github.com/spellcache/spellcache/issues/36)) ([8c4cb98](https://github.com/spellcache/spellcache/commit/8c4cb9827ef7181326d5a502764c64c7ee68c30f))

## [0.3.0](https://github.com/spellcache/spellcache/compare/v0.2.0...v0.3.0) (2026-10-11)


### ⚠ BREAKING CHANGES

* **deploy:** harden containers, Valkey and backup restore ([#33](https://github.com/spellcache/spellcache/issues/33))

### Features

* quality-of-life fixes for card lists, sheets and Android back ([#17](https://github.com/spellcache/spellcache/issues/17)) ([e496cbd](https://github.com/spellcache/spellcache/commit/e496cbdb59a7cba23eb166e1196fc8c6ac4f81f4))
* **web:** add playtest tool ([#11](https://github.com/spellcache/spellcache/issues/11)) ([1b052d9](https://github.com/spellcache/spellcache/commit/1b052d95dec332824ffb6fa0d443d87b517be91d))
* **web:** add trading mode for in-person and account trades ([#12](https://github.com/spellcache/spellcache/issues/12)) ([78d26a4](https://github.com/spellcache/spellcache/commit/78d26a4d61d22bafe4acabd628e51093e37a2df5))
* **web:** pick the edition of a card when adding or editing it ([#16](https://github.com/spellcache/spellcache/issues/16)) ([9f4ac56](https://github.com/spellcache/spellcache/commit/9f4ac563232527c16e5e53854562918a7cdc26f8))
* **web:** show set icons next to card set lines ([#18](https://github.com/spellcache/spellcache/issues/18)) ([fab6c90](https://github.com/spellcache/spellcache/commit/fab6c9003a0ca4696d514677d7865353e237d3d8))


### Bug Fixes

* add a nonce CSP and stop exposing usernames and backups ([#35](https://github.com/spellcache/spellcache/issues/35)) ([e860083](https://github.com/spellcache/spellcache/commit/e860083701ec7f01e42b84ccec35620867e6d6ad))
* **android:** keep the launch logo while the instance loads ([#14](https://github.com/spellcache/spellcache/issues/14)) ([794fcd8](https://github.com/spellcache/spellcache/commit/794fcd83bdcf68980d306e01d4919a9ef2f07d0d))
* **deploy:** harden containers, Valkey and backup restore ([#33](https://github.com/spellcache/spellcache/issues/33)) ([0e2e1b4](https://github.com/spellcache/spellcache/commit/0e2e1b4c02e497bd8d3404da04807513bb0313b0))
* harden sign-in, imports, quantities and image proxy ([#32](https://github.com/spellcache/spellcache/issues/32)) ([282d441](https://github.com/spellcache/spellcache/commit/282d441d7c2c605b1a99da04ad0263897ee93e42))
* **web:** count binder cards and any printing as owned ([#10](https://github.com/spellcache/spellcache/issues/10)) ([7947f21](https://github.com/spellcache/spellcache/commit/7947f21caba941a7165ff6b9d2d8a3764f6f742c))

## [0.2.0](https://github.com/spellcache/spellcache/compare/v0.1.0...v0.2.0) (2026-10-09)


### Features

* **android:** add a debug build that runs against the local dev server ([#6](https://github.com/spellcache/spellcache/issues/6)) ([e38cbec](https://github.com/spellcache/spellcache/commit/e38cbec1db1730cab663568d99094c9fa1b0221d))


### Bug Fixes

* fit the app layout to Android phones ([#8](https://github.com/spellcache/spellcache/issues/8)) ([d5de526](https://github.com/spellcache/spellcache/commit/d5de526fc89c7ae46f6171e652b1e14a7c2d9aae))

## [0.1.0](https://github.com/spellcache/spellcache/compare/v0.1.0...v0.1.0) (2026-10-09)


### Features

* initial commit ([5889b04](https://github.com/spellcache/spellcache/commit/5889b04bb95c9bb98359cfdcef6ea31be39a25aa))
