# Changelog

## [0.6.2](https://github.com/seuros/causal_machines/compare/causal_machines/v0.6.1...causal_machines/v0.6.2) (2026-12-31)


### Bug Fixes

* **deps:** require magnus 0.10 and matryona-machines 0.8 ([a0f8c9f](https://github.com/seuros/causal_machines/commit/a0f8c9fb31d8379a15bef7849d3dbaa28107a55c))

## [0.6.1](https://github.com/seuros/causal_machines/compare/causal_machines/v0.6.0...causal_machines/v0.6.1) (2026-11-16)


### Bug Fixes

* fix wrapped classes at load so building a value runs no Ruby ([f94dbaf](https://github.com/seuros/causal_machines/commit/f94dbaf0302fe295327dcaf133830caf33551cc2))

## [0.6.0](https://github.com/seuros/causal_machines/compare/causal_machines/v0.5.1...causal_machines/v0.6.0) (2026-11-16)


### ⚠ BREAKING CHANGES

* make Stamp fields private and rename Page::written to gaps

### Features

* make Stamp fields private and rename Page::written to gaps ([72e7251](https://github.com/seuros/causal_machines/commit/72e72511df535122c04c82b59293b7fbb7634063))

## [0.5.1](https://github.com/seuros/causal_machines/compare/causal_machines/v0.5.0...causal_machines/v0.5.1) (2026-11-14)


### Bug Fixes

* **deps:** require matryona-machines &gt;= 0.4 ([c0738ff](https://github.com/seuros/causal_machines/commit/c0738ffd0a2e4f98d60d7ad36d0b5fa4506107b5))

## [0.5.0](https://github.com/seuros/causal_machines/compare/causal_machines/v0.4.0...causal_machines/v0.5.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona 0.3 integer_in for the missing limit

### Features

* adopt matryona 0.3 integer_in for the missing limit ([af296fc](https://github.com/seuros/causal_machines/commit/af296fc8d2d545e22594a39cf4f3bb271dd6cefc))

## [0.4.0](https://github.com/seuros/causal_machines/compare/causal_machines/v0.3.0...causal_machines/v0.4.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* adopt matryona-machines 0.2: exact readers, symbols! tables, struct-only field reads

### Features

* adopt matryona-machines 0.2: exact readers, symbols! tables, struct-only field reads ([929e75f](https://github.com/seuros/causal_machines/commit/929e75f291a4e87ee25226b0c6e05e99f284339d))

## [0.3.0](https://github.com/seuros/causal_machines/compare/causal_machines/v0.2.0...causal_machines/v0.3.0) (2026-11-14)


### ⚠ BREAKING CHANGES

* validate Page and Gap in the core, refuse unissued missing cursors, seal values, clone-then-keep stamp/release

### Features

* validate Page and Gap in the core, refuse unissued missing cursors, seal values, clone-then-keep stamp/release ([87b24f6](https://github.com/seuros/causal_machines/commit/87b24f6c6c4c295e142fdafa01de7ab5e2dee17b))

## [0.2.0](https://github.com/seuros/causal_machines/compare/causal_machines/v0.1.2...causal_machines/v0.2.0) (2026-11-13)


### ⚠ BREAKING CHANGES

* see CONVENTIONS: one exhaustive Refusal per crate, Result from every mutator, honoured idempotent repeats, Ruby mirrors the core. No compatibility aliases. check and missing can answer Conflict; the Ruby class is Causal; release answers Deliver or Obsolete values.

### Features

* check conflicts on every receive path, Conflict and Full are refusals, forget answers Forgetting ([b2867a8](https://github.com/seuros/causal_machines/commit/b2867a83677cdc2180e9b771ce36eb4ed78624a9))

## [0.1.2](https://github.com/seuros/causal_machines/compare/causal_machines/v0.1.1...causal_machines/v0.1.2) (2026-11-13)


### Features

* implement Default for Gap ([5aa1b2c](https://github.com/seuros/causal_machines/commit/5aa1b2c5029d9d45da2f1f8ca3fdfd19a659b8f7))

## [0.1.1](https://github.com/seuros/causal_machines/compare/causal_machines-v0.1.0...causal_machines/v0.1.1) (2026-11-12)


### Features

* initial extraction ([cc9d39b](https://github.com/seuros/causal_machines/commit/cc9d39b5451f58f4762377dfa5dee280be0cbd9f))
