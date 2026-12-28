# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.19.7](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.6...v1.19.7) (2026-12-27)


### Bug Fixes

* **deps:** address dependency security alerts ([#120](https://github.com/arlequins/template-knowledge-agent/issues/120)) ([87ab6ce](https://github.com/arlequins/template-knowledge-agent/commit/87ab6cef52e2aae95670b1c84809e6077504167f))
* **deps:** secure remaining dependencies ([#121](https://github.com/arlequins/template-knowledge-agent/issues/121)) ([8f27afd](https://github.com/arlequins/template-knowledge-agent/commit/8f27afd97b04e7964d5b838923810a547208cbfd))


### Documentation

* add Japanese and Korean implementation guide ([#115](https://github.com/arlequins/template-knowledge-agent/issues/115)) ([e0ca3ba](https://github.com/arlequins/template-knowledge-agent/commit/e0ca3ba7e53958fcc24cbae1d0a11df878bfa20d))
* clarify starter scope and local verification ([#122](https://github.com/arlequins/template-knowledge-agent/issues/122)) ([9694fcc](https://github.com/arlequins/template-knowledge-agent/commit/9694fcc5aecd09f6b0cf69f4b1fb3e8052ea7c35))

## [1.19.6](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.5...v1.19.6) (2026-12-12)


### Bug Fixes

* bump next from 16.4.1 to 16.4.5 in /examples/pilot/repository ([#111](https://github.com/arlequins/template-knowledge-agent/issues/111)) ([b051a4c](https://github.com/arlequins/template-knowledge-agent/commit/b051a4cceebc000cda039daaecf5c8fb5ae59329))
* **deps:** patch web and transitive dependencies ([#114](https://github.com/arlequins/template-knowledge-agent/issues/114)) ([35d2a44](https://github.com/arlequins/template-knowledge-agent/commit/35d2a441d0bd10c32fecb6d3b190a6ebd8dfd274))

## [1.19.5](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.4...v1.19.5) (2026-11-09)


### Bug Fixes

* **cache:** bypass oversized S3 cache writes ([#107](https://github.com/arlequins/template-knowledge-agent/issues/107)) ([77b918e](https://github.com/arlequins/template-knowledge-agent/commit/77b918e557679cc31f177c4a37802f9dc879c0c6))

## [1.19.4](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.3...v1.19.4) (2026-10-31)


### Bug Fixes

* **deps:** resolve remaining Dependabot vulnerabilities ([#105](https://github.com/arlequins/template-knowledge-agent/issues/105)) ([b385e84](https://github.com/arlequins/template-knowledge-agent/commit/b385e84b590632becfc52d67cfb10780e08dab14))

## [1.19.3](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.2...v1.19.3) (2026-10-31)


### Continuous Integration

* synchronize verified dependency graph snapshots ([#103](https://github.com/arlequins/template-knowledge-agent/issues/103)) ([a97442c](https://github.com/arlequins/template-knowledge-agent/commit/a97442c3d8de933861ca528228714ed36a693906))

## [1.19.2](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.1...v1.19.2) (2026-10-31)


### Bug Fixes

* repair dependency security checks and integrate updates ([#85](https://github.com/arlequins/template-knowledge-agent/issues/85)) ([6c1604c](https://github.com/arlequins/template-knowledge-agent/commit/6c1604c6b4d980a81bb150f6388a93c303a30ef7))

## [1.19.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.19.0...v1.19.1) (2026-09-10)


### Bug Fixes

* **ci:** skip unconfigured sandbox endpoints ([#92](https://github.com/arlequins/template-knowledge-agent/issues/92)) ([468c9f7](https://github.com/arlequins/template-knowledge-agent/commit/468c9f780d575fad31119de6a92e25002460cc8e))

## [1.19.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.18.0...v1.19.0) (2026-09-08)


### Features

* **agent:** add authenticated answer replay and evidence evaluation ([#89](https://github.com/arlequins/template-knowledge-agent/issues/89)) ([c55bd61](https://github.com/arlequins/template-knowledge-agent/commit/c55bd61781ee6fbc99ad34e7a578493624c221dd))

## [1.18.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.17.0...v1.18.0) (2026-09-07)


### Features

* **template:** add agent conformance platform ([#86](https://github.com/arlequins/template-knowledge-agent/issues/86)) ([8a6be29](https://github.com/arlequins/template-knowledge-agent/commit/8a6be293707d36b43f2ab9271547c69015bba410))


### Bug Fixes

* **template:** decouple API tests from release version ([#88](https://github.com/arlequins/template-knowledge-agent/issues/88)) ([552b4d0](https://github.com/arlequins/template-knowledge-agent/commit/552b4d022de8f78200cd7160ebebaf274da17eb0))

## [1.17.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.16.1...v1.17.0) (2026-09-01)


### Features

* **agent:** add production readiness contracts ([#83](https://github.com/arlequins/template-knowledge-agent/issues/83)) ([fd8dd35](https://github.com/arlequins/template-knowledge-agent/commit/fd8dd35a6bf8a768e17589785de9e25d3f12e020))

## [1.16.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.16.0...v1.16.1) (2026-08-31)


### Bug Fixes

* **agent:** bound behavior-pack manifest loading ([#81](https://github.com/arlequins/template-knowledge-agent/issues/81)) ([04ae93f](https://github.com/arlequins/template-knowledge-agent/commit/04ae93f98e71f035a11cae54d634b0500ce1f125))

## [1.16.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.15.0...v1.16.0) (2026-08-31)


### Features

* **agent:** surface invalid behavior-pack status ([#79](https://github.com/arlequins/template-knowledge-agent/issues/79)) ([3710798](https://github.com/arlequins/template-knowledge-agent/commit/3710798facda5581238c416197e055ffbbf4c9b9))

## [1.15.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.14.0...v1.15.0) (2026-08-30)


### Features

* **agent:** expose tuning runtime provenance ([#77](https://github.com/arlequins/template-knowledge-agent/issues/77)) ([1818c88](https://github.com/arlequins/template-knowledge-agent/commit/1818c883dcdb651c2c1bc261901feef038bb727d))

## [1.14.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.13.1...v1.14.0) (2026-08-29)


### Features

* **tuning:** harden behavior-pack promotion ([#75](https://github.com/arlequins/template-knowledge-agent/issues/75)) ([21b4ec5](https://github.com/arlequins/template-knowledge-agent/commit/21b4ec5da1d7ace7b30479b971aabdd915955948))

## [1.13.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.13.0...v1.13.1) (2026-08-29)


### Bug Fixes

* **template:** accept pnpm argument separator ([#73](https://github.com/arlequins/template-knowledge-agent/issues/73)) ([5d4d4db](https://github.com/arlequins/template-knowledge-agent/commit/5d4d4db3b3445776143272105e7b54f2f6bcd9aa))

## [1.13.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.12.0...v1.13.0) (2026-08-29)


### Features

* **agent:** guard repeated model output and qualify derived repos ([#71](https://github.com/arlequins/template-knowledge-agent/issues/71)) ([15d45b5](https://github.com/arlequins/template-knowledge-agent/commit/15d45b56b00781b3ccd1960b9eb2c8208dd75cc2))

## [1.12.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.7...v1.12.0) (2026-08-29)


### Features

* **chat:** improve conversation discovery and lifecycle ([#64](https://github.com/arlequins/template-knowledge-agent/issues/64)) ([c62da5f](https://github.com/arlequins/template-knowledge-agent/commit/c62da5fc7d48e9758b308aff20f5573268197f8f))

## [1.11.7](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.6...v1.11.7) (2026-08-29)


### Bug Fixes

* **security:** centralize workspace dependency overrides ([#62](https://github.com/arlequins/template-knowledge-agent/issues/62)) ([0276c70](https://github.com/arlequins/template-knowledge-agent/commit/0276c70ad59a232c1f38a0fa3b0788f5ee83e7ce))

## [1.11.6](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.5...v1.11.6) (2026-08-29)


### Bug Fixes

* **security:** preserve workspace dependency overrides ([d31d86f](https://github.com/arlequins/template-knowledge-agent/commit/d31d86fc1657f97ff853ab784839106f997decf1))

## [1.11.5](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.4...v1.11.5) (2026-08-29)


### Bug Fixes

* **security:** pin vulnerable transitive dependencies ([2a118df](https://github.com/arlequins/template-knowledge-agent/commit/2a118dff3ff5d8236f8e584bbd0ff883467c3b47))

## [1.11.4](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.3...v1.11.4) (2026-08-28)


### Bug Fixes

* **template:** align feature catalog and docs ([#55](https://github.com/arlequins/template-knowledge-agent/issues/55)) ([74c3688](https://github.com/arlequins/template-knowledge-agent/commit/74c3688f3ba6b3c46c224b1175786511d99fa1c7))

## [1.11.3](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.2...v1.11.3) (2026-08-28)


### Bug Fixes

* **template:** scope create target option ([#53](https://github.com/arlequins/template-knowledge-agent/issues/53)) ([e3b38b3](https://github.com/arlequins/template-knowledge-agent/commit/e3b38b344b94f452ba3e7c236287076dba1e1439))

## [1.11.2](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.1...v1.11.2) (2026-08-28)


### Bug Fixes

* **template:** reject unknown initializer flags ([#51](https://github.com/arlequins/template-knowledge-agent/issues/51)) ([1ce73c2](https://github.com/arlequins/template-knowledge-agent/commit/1ce73c2e98249c8ebbae68643851ae319a6bbb5d))

## [1.11.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.11.0...v1.11.1) (2026-08-28)


### Code Refactoring

* **generators:** remove obsolete domain templates ([#49](https://github.com/arlequins/template-knowledge-agent/issues/49)) ([6e4e8b8](https://github.com/arlequins/template-knowledge-agent/commit/6e4e8b87ab504ff82e9375088a57b7ca1d1c1ec3))

## [1.11.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.10.1...v1.11.0) (2026-08-28)


### Features

* **architecture:** establish feature-sliced clean architecture ([#48](https://github.com/arlequins/template-knowledge-agent/issues/48)) ([0cee875](https://github.com/arlequins/template-knowledge-agent/commit/0cee8756bf4471a340712fa92c5b56521175b0de))
* **web:** add safe embedded chat contract ([#46](https://github.com/arlequins/template-knowledge-agent/issues/46)) ([ce5bc88](https://github.com/arlequins/template-knowledge-agent/commit/ce5bc888b3eed48241243d014e3cf17fc2b4e8b3))

## [1.10.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.10.0...v1.10.1) (2026-08-27)


### Bug Fixes

* validate Google auth separately in template doctor ([#44](https://github.com/arlequins/template-knowledge-agent/issues/44)) ([fa3ec7e](https://github.com/arlequins/template-knowledge-agent/commit/fa3ec7e8f83c92f4cb28cf4f6b381f03cc70c310))


### Tests

* template-init ([fa3ec7e](https://github.com/arlequins/template-knowledge-agent/commit/fa3ec7e8f83c92f4cb28cf4f6b381f03cc70c310))

## [1.10.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.9.0...v1.10.0) (2026-08-27)


### Features

* fail closed for MCP tool contracts ([#42](https://github.com/arlequins/template-knowledge-agent/issues/42)) ([9f100a7](https://github.com/arlequins/template-knowledge-agent/commit/9f100a7fc6f66774e58db398117fe94a514da42f))

## [1.9.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.8.1...v1.9.0) (2026-08-27)


### Features

* bridge live capabilities and strengthen answer gates ([be18bcf](https://github.com/arlequins/template-knowledge-agent/commit/be18bcfaf2a284522f19cfe4c49e2c4b2487a0a8))

## [1.8.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.8.0...v1.8.1) (2026-08-26)


### Documentation

* record MCP and alerting readiness ([c152913](https://github.com/arlequins/template-knowledge-agent/commit/c1529135e91680fee14e6ad3e5a7df143573da5b))

## [1.8.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.7.0...v1.8.0) (2026-08-26)


### Features

* add guarded MCP server endpoint ([9b4cf16](https://github.com/arlequins/template-knowledge-agent/commit/9b4cf16407b0b5a84d96659fc8a12b416ce3cdfe))
* add redacted pipeline alert adapter ([eee152e](https://github.com/arlequins/template-knowledge-agent/commit/eee152e1afc17261cf5d61cb43b0c88ee08fc3cc))

## [1.7.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.6.0...v1.7.0) (2026-08-26)


### Features

* add analyzer and retention foundations ([#32](https://github.com/arlequins/template-knowledge-agent/issues/32)) ([0b1e411](https://github.com/arlequins/template-knowledge-agent/commit/0b1e411211ed9bf6ce2b2e0ec7cd48aad2b2f8a4))
* add deterministic model routing and pilot evaluation ([#28](https://github.com/arlequins/template-knowledge-agent/issues/28)) ([2440923](https://github.com/arlequins/template-knowledge-agent/commit/244092385042d4d187b9c63359e66bcefcaa5bda))
* add reusable privacy redaction helpers ([#29](https://github.com/arlequins/template-knowledge-agent/issues/29)) ([33335d7](https://github.com/arlequins/template-knowledge-agent/commit/33335d7a5b64735b0361cf9844066c9d6e0bef26))
* connect runtime model selection port ([#33](https://github.com/arlequins/template-knowledge-agent/issues/33)) ([9256ee6](https://github.com/arlequins/template-knowledge-agent/commit/9256ee6f00ddb60a911595fa42f57ffe251729ec))


### Documentation

* document runtime model selection ([#34](https://github.com/arlequins/template-knowledge-agent/issues/34)) ([39dac53](https://github.com/arlequins/template-knowledge-agent/commit/39dac53c34400653cfcb6622ce94759a61661eeb))

## [1.6.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.5.0...v1.6.0) (2026-08-26)


### Features

* record model runtime metadata in tuning manifests ([#26](https://github.com/arlequins/template-knowledge-agent/issues/26)) ([5d3abc7](https://github.com/arlequins/template-knowledge-agent/commit/5d3abc7bbeb3f8d965a8683076356800fd4a84c4))

## [1.5.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.4.0...v1.5.0) (2026-08-26)


### Features

* automate feedback tuning promotion loop ([#24](https://github.com/arlequins/template-knowledge-agent/issues/24)) ([8431904](https://github.com/arlequins/template-knowledge-agent/commit/843190438e741dd65b996378978d570b39bd065b))

## [1.4.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.3.0...v1.4.0) (2026-08-26)


### Features

* export approved investigations into tuning packs ([#22](https://github.com/arlequins/template-knowledge-agent/issues/22)) ([f0cc8ad](https://github.com/arlequins/template-knowledge-agent/commit/f0cc8ad5ba20fa2c00cc2b7cf52449cf74338a6f))

## [1.3.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.2.0...v1.3.0) (2026-08-26)


### Features

* add reviewed feedback promotion loop ([#20](https://github.com/arlequins/template-knowledge-agent/issues/20)) ([93bb175](https://github.com/arlequins/template-knowledge-agent/commit/93bb175a7e012226d388f7f2c44c1b6f7b551018))

## [1.2.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.1.2...v1.2.0) (2026-08-26)


### Features

* add Luna-assisted tuning kit ([#18](https://github.com/arlequins/template-knowledge-agent/issues/18)) ([5198ce6](https://github.com/arlequins/template-knowledge-agent/commit/5198ce6fa626a66e2791594a1784040491985233))

## [1.1.2](https://github.com/arlequins/template-knowledge-agent/compare/v1.1.1...v1.1.2) (2026-08-25)


### Bug Fixes

* **security:** protect personal live capability results ([#16](https://github.com/arlequins/template-knowledge-agent/issues/16)) ([1b95de6](https://github.com/arlequins/template-knowledge-agent/commit/1b95de60b67252838cd710004272d231c15c37f2))

## [1.1.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.1.0...v1.1.1) (2026-08-25)


### Bug Fixes

* **docs:** publish multilingual EC2 tuning guide ([#14](https://github.com/arlequins/template-knowledge-agent/issues/14)) ([8047ecc](https://github.com/arlequins/template-knowledge-agent/commit/8047ecc941a298f02f63f73d8021efb723070955))

## [1.1.0](https://github.com/arlequins/template-knowledge-agent/compare/v1.0.2...v1.1.0) (2026-08-24)


### Features

* add derived repository pilot and live capabilities ([#11](https://github.com/arlequins/template-knowledge-agent/issues/11)) ([7888a8b](https://github.com/arlequins/template-knowledge-agent/commit/7888a8bd9dda92bc0717a3d629a6a24b248619dd))

## [1.0.2](https://github.com/arlequins/template-knowledge-agent/compare/v1.0.1...v1.0.2) (2026-08-24)


### Bug Fixes

* **ci:** verify release-created tags ([#9](https://github.com/arlequins/template-knowledge-agent/issues/9)) ([67821bb](https://github.com/arlequins/template-knowledge-agent/commit/67821bb5842c4dc8859f66d8d1663a735eef79e2))

## [1.0.1](https://github.com/arlequins/template-knowledge-agent/compare/v1.0.0...v1.0.1) (2026-08-24)


### Bug Fixes

* **ci:** keep one gated release workflow ([#7](https://github.com/arlequins/template-knowledge-agent/issues/7)) ([ee3d426](https://github.com/arlequins/template-knowledge-agent/commit/ee3d426995d95db8b25ba3157431d87d1211894b))

## 1.0.0 (2026-08-24)


### Features

* add local OpenAI knowledge agent runtime ([#3](https://github.com/arlequins/template-knowledge-agent/issues/3)) ([7eef618](https://github.com/arlequins/template-knowledge-agent/commit/7eef618a72ec97b077fe45398e2917c52517d8f6))

## [Unreleased]

- Bootstrap repository governance, architecture, and the local knowledge-agent runtime.

The imported runtime's earlier development history remains available in Git.
