# Changelog

## [0.2.11](https://github.com/flakeyard/workflow-release/compare/v0.2.10...v0.2.11) (2026-12-02)


### Bug Fixes

* retry stale commit pull-request lookup in release plan ([#133](https://github.com/flakeyard/workflow-release/issues/133)) ([cf6272c](https://github.com/flakeyard/workflow-release/commit/cf6272ce19108473b4625651381430105159cfb2))

## [0.2.10](https://github.com/flakeyard/workflow-release/compare/v0.2.9...v0.2.10) (2026-11-24)


### Bug Fixes

* **deps:** update actions/create-github-app-token action to v3.4.0 ([#124](https://github.com/flakeyard/workflow-release/issues/124)) ([f09790e](https://github.com/flakeyard/workflow-release/commit/f09790edae14fbc9e101b58299f4174ad1608ae3))

## [0.2.9](https://github.com/flakeyard/workflow-release/compare/v0.2.8...v0.2.9) (2026-11-17)


### Bug Fixes

* take the shell library from lib-actions ([#97](https://github.com/flakeyard/workflow-release/issues/97)) ([b9c8043](https://github.com/flakeyard/workflow-release/commit/b9c8043680c018940d37c239ab8a664614023813))

## [0.2.8](https://github.com/flakeyard/workflow-release/compare/v0.2.7...v0.2.8) (2026-11-15)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.3.2 ([#91](https://github.com/flakeyard/workflow-release/issues/91)) ([a9d61da](https://github.com/flakeyard/workflow-release/commit/a9d61da33e7a38854c35f604bd45e99097571cdb))
* keep the exit codes of command substitutions and of functions under set -e ([#86](https://github.com/flakeyard/workflow-release/issues/86)) ([2b86843](https://github.com/flakeyard/workflow-release/commit/2b8684377a8cfccfb96ebc77138489bcb08b3006))

## [0.2.7](https://github.com/flakeyard/workflow-release/compare/v0.2.6...v0.2.7) (2026-11-12)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.2.0 ([#64](https://github.com/flakeyard/workflow-release/issues/64)) ([2e9eb69](https://github.com/flakeyard/workflow-release/commit/2e9eb69eee0546ea58d8f029ea87999f5198e340))
* **deps:** update flakeyard/action-shell-lib action to v0.3.0 ([#67](https://github.com/flakeyard/workflow-release/issues/67)) ([3481553](https://github.com/flakeyard/workflow-release/commit/3481553002e4108b9d2c2b721e99de906f4f4e2e))
* retry transient errors of the lists of pending pull requests and of releases ([#66](https://github.com/flakeyard/workflow-release/issues/66)) ([7772c04](https://github.com/flakeyard/workflow-release/commit/7772c042c43ccc4c354d58f9dce81ef878ec0498))
* run the actions of the plan job through run-step.sh of the shell library ([#69](https://github.com/flakeyard/workflow-release/issues/69)) ([27bb053](https://github.com/flakeyard/workflow-release/commit/27bb053b44f7e808e3d659f0b3d4f3a00bf2a2d0))
* run the state, latest, rerun and dispatch actions through run-step.sh ([#71](https://github.com/flakeyard/workflow-release/issues/71)) ([bdc203d](https://github.com/flakeyard/workflow-release/commit/bdc203d02fe35e52ebcc22fa3940aeeeea019eba))
* run the token, scope, major tag and release pull request actions through run-step.sh ([#70](https://github.com/flakeyard/workflow-release/issues/70)) ([687fed2](https://github.com/flakeyard/workflow-release/commit/687fed23a8cf392dec841762e6dd6574a65c6cf1))
* update action-shell-lib to v0.3.1 and record ADR-0001 ([#68](https://github.com/flakeyard/workflow-release/issues/68)) ([95b54d1](https://github.com/flakeyard/workflow-release/commit/95b54d10eff3095b3b28aee94ceac3d9650c0399))

## [0.2.6](https://github.com/flakeyard/workflow-release/compare/v0.2.5...v0.2.6) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.1.4 ([#57](https://github.com/flakeyard/workflow-release/issues/57)) ([8a9bb23](https://github.com/flakeyard/workflow-release/commit/8a9bb2300ee456e1ddcab9fdf2bfa460aa97572e))
* release only what the approved commit holds ([#60](https://github.com/flakeyard/workflow-release/issues/60)) ([7c52651](https://github.com/flakeyard/workflow-release/commit/7c526517e7108498d3732edb0fe3ef3f255037af))
* retry transient errors of the comparison of commits and of dispatch-checks ([#59](https://github.com/flakeyard/workflow-release/issues/59)) ([0ccbf4c](https://github.com/flakeyard/workflow-release/commit/0ccbf4cf5452c3705a280ada717de1b430800dfb))

## [0.2.5](https://github.com/flakeyard/workflow-release/compare/v0.2.4...v0.2.5) (2026-11-11)


### Bug Fixes

* **deps:** update flakeyard/action-shell-lib action to v0.1.2 ([#47](https://github.com/flakeyard/workflow-release/issues/47)) ([cadf994](https://github.com/flakeyard/workflow-release/commit/cadf99456430ddb2bc3ec57fb78a6225486e33a3))
* **deps:** update flakeyard/action-shell-lib action to v0.1.3 ([#51](https://github.com/flakeyard/workflow-release/issues/51)) ([20d040a](https://github.com/flakeyard/workflow-release/commit/20d040ac1b97732f7961d4ac21a7e2605c67d509))

## [0.2.4](https://github.com/flakeyard/workflow-release/compare/v0.2.3...v0.2.4) (2026-11-10)


### Bug Fixes

* call action-shell-lib once in each job of the release workflow ([#40](https://github.com/flakeyard/workflow-release/issues/40)) ([694481a](https://github.com/flakeyard/workflow-release/commit/694481a933b359392c379e9491cb036784dbb332))
* source the report, API and contents modules from action-shell-lib ([#41](https://github.com/flakeyard/workflow-release/issues/41)) ([575b4eb](https://github.com/flakeyard/workflow-release/commit/575b4eb2a6b92e482a6bc57cb33eaeb93cc959cd))

## [0.2.3](https://github.com/flakeyard/workflow-release/compare/v0.2.2...v0.2.3) (2026-11-05)


### Bug Fixes

* let the release token write workflows so that releases can tag ([#32](https://github.com/flakeyard/workflow-release/issues/32)) ([8c3b390](https://github.com/flakeyard/workflow-release/commit/8c3b390ea75b73a37ebd70b17b4b888f3907e3e9))

## [0.2.2](https://github.com/flakeyard/workflow-release/compare/v0.2.1...v0.2.2) (2026-11-04)


### Bug Fixes

* check the version at the merge commit of a pending pull request ([#26](https://github.com/flakeyard/workflow-release/issues/26)) ([e858d39](https://github.com/flakeyard/workflow-release/commit/e858d390384989bf6e065e1553e8d572dde80802))
* keep the latest release on every branch ([#27](https://github.com/flakeyard/workflow-release/issues/27)) ([ab6075e](https://github.com/flakeyard/workflow-release/commit/ab6075e743e4bc2cc6b6cc1b5c2806af7e413c13))
* read release-please's window newest created first ([#25](https://github.com/flakeyard/workflow-release/issues/25)) ([f250657](https://github.com/flakeyard/workflow-release/commit/f250657a830d448f8dc76f50c98decbc391b11e7))
* report a release of another tag that this run created ([#24](https://github.com/flakeyard/workflow-release/issues/24)) ([e40989c](https://github.com/flakeyard/workflow-release/commit/e40989ce36fe69f47e29714ecc63446c4517f449))
* skip the release when the plan fails without an environment ([#23](https://github.com/flakeyard/workflow-release/issues/23)) ([ca563a7](https://github.com/flakeyard/workflow-release/commit/ca563a7f8edcb641d4e10452ddcf271626c898cc))

## [0.2.1](https://github.com/flakeyard/workflow-release/compare/v0.2.0...v0.2.1) (2026-11-03)


### Bug Fixes

* name test.yaml as the example check workflow ([#20](https://github.com/flakeyard/workflow-release/issues/20)) ([7fca3c6](https://github.com/flakeyard/workflow-release/commit/7fca3c65fe81a848666e5a41a816358e6e8a083c))

## [0.2.0](https://github.com/flakeyard/workflow-release/compare/v0.1.1...v0.2.0) (2026-11-02)


### Features

* check the App key where the token is created ([#11](https://github.com/flakeyard/workflow-release/issues/11)) ([cab9363](https://github.com/flakeyard/workflow-release/commit/cab9363ac02b253edf15319640fba938acbec887))
* decide whether a release is due ([#10](https://github.com/flakeyard/workflow-release/issues/10)) ([da96e84](https://github.com/flakeyard/workflow-release/commit/da96e846c1ce15522b75de71b13c278010ecb7c1))
* gate only the job that releases ([#12](https://github.com/flakeyard/workflow-release/issues/12)) ([4648ded](https://github.com/flakeyard/workflow-release/commit/4648ded71b4c7c6577f660b1747a23ec24585306))


### Bug Fixes

* abandon by reverting, no takeover without a run, skip release/v0 ([#14](https://github.com/flakeyard/workflow-release/issues/14)) ([e7d0835](https://github.com/flakeyard/workflow-release/commit/e7d0835cbefcdb7e7f76ac334d08931abcbadf6f))

## [0.1.1](https://github.com/flakeyard/workflow-release/compare/v0.1.0...v0.1.1) (2026-10-31)


### Bug Fixes

* fail when a released tag or its release cannot be read ([#2](https://github.com/flakeyard/workflow-release/issues/2)) ([faee35a](https://github.com/flakeyard/workflow-release/commit/faee35a999858b20e4d580a7673278d88981bc67))
* publish a release only in the run of its commit ([#6](https://github.com/flakeyard/workflow-release/issues/6)) ([28d7b4e](https://github.com/flakeyard/workflow-release/commit/28d7b4e52b2a51c431faa8459a01227f2dce446c))

## 0.1.0 (2026-10-28)


### Features

* follow v0 releases and document the bootstrap ([17e2111](https://github.com/flakeyard/workflow-release/commit/17e21113fff94da06546928bfa20960bf98ebf57))
* reusable release workflow ([cc4a62d](https://github.com/flakeyard/workflow-release/commit/cc4a62d9198a4ab6a37d7a8dd82c58181d2100fc))


### Bug Fixes

* address the audit and merge the run checks into preflight ([afd1486](https://github.com/flakeyard/workflow-release/commit/afd1486e5bc909dc7c28d13a5533f85774ffff57))
* address the design review ([b2aafb8](https://github.com/flakeyard/workflow-release/commit/b2aafb86d5810121b0788191376219f1af09fd15))
* recover pending release pull requests and skip branch creation ([79cd1f7](https://github.com/flakeyard/workflow-release/commit/79cd1f7ef685314d2b091089d9761e8a14cd46f9))
