# Changelog

## [0.1.0](https://github.com/NeoTamia/java-template/compare/v0.0.1...v0.1.0) (2026-12-10)


### ✨ Features

* Add `.editorconfig` for consistent coding standards ([0e4da62](https://github.com/NeoTamia/java-template/commit/0e4da62c9df631e3edeceabe737fa967a1f9d253))
* Add CI workflows for build, lint, test, and release automation ([88fb297](https://github.com/NeoTamia/java-template/commit/88fb297da95cefc53dea5ff98354b4279e58ef5e))
* Add documentation and contribution guidelines ([a046efe](https://github.com/NeoTamia/java-template/commit/a046efe99354047f0ef58c2cb51f4521cf0569ff))
* Add initial Gradle project setup with Java template ([62a05ce](https://github.com/NeoTamia/java-template/commit/62a05ce8686329f8e872fe9557d5a4504356cf54))
* Add issue templates and configuration files ([5e5fb7c](https://github.com/NeoTamia/java-template/commit/5e5fb7c2bf9273d998f48aa5c1ba598b591fbdcb))
* Integrate JaCoCo for test coverage reporting ([228a52b](https://github.com/NeoTamia/java-template/commit/228a52b89b8489f25f1b135cfa1d4f3b7b7af204))


### 📚 Documentation

* Deprecate java-template in favor of kotlin-template ([8195cea](https://github.com/NeoTamia/java-template/commit/8195cea707379dddca655f7bff7f29fb9431f448))
* Explain how a generated project moves to kotlin-template ([8c5b788](https://github.com/NeoTamia/java-template/commit/8c5b788103c087427d37331f9b7bedfc686b2773))
* Say the template is archived and match the merged kotlin-template ([c2cae7c](https://github.com/NeoTamia/java-template/commit/c2cae7c4ec4273a7248356ac17fed80d82b0ebad))
* Send new projects to kotlin-template and explain how existing ones move ([7adc7e0](https://github.com/NeoTamia/java-template/commit/7adc7e0bc11fa8bbc10ed1a410be302093282afe))


### ♻️ Code Refactoring

* **build:** Simplify build configuration and module inclusion logic ([32a663e](https://github.com/NeoTamia/java-template/commit/32a663e42855df6009c63775601ae2dd4e1d96af))
* **build:** Unify archive name generation and simplify module naming logic ([47571a4](https://github.com/NeoTamia/java-template/commit/47571a4f37e35f8cfc4ddb49732e5550c92b2d80))


### 🔧 Build System

* **deps:** Pin neotamia/actions action to 19c096d ([#19](https://github.com/NeoTamia/java-template/issues/19)) ([49c7396](https://github.com/NeoTamia/java-template/commit/49c7396f0911ad78336d209af267f0b9e725dd7e))
* **deps:** Pin neotamia/actions action to 2bd963b ([#30](https://github.com/NeoTamia/java-template/issues/30)) ([310aff0](https://github.com/NeoTamia/java-template/commit/310aff081eb5a3138aa114cc420b9d78f9cb6245))
* **deps:** Update actions/checkout digest to de0fac2 ([#16](https://github.com/NeoTamia/java-template/issues/16)) ([ff958b5](https://github.com/NeoTamia/java-template/commit/ff958b5816f7cb2381123b4cc5868ca95823b8b7))
* **deps:** Update dependency com.diffplug.spotless:spotless-plugin-gradle to v8.10.0 ([#23](https://github.com/NeoTamia/java-template/issues/23)) ([31fe2a8](https://github.com/NeoTamia/java-template/commit/31fe2a80f4be0b65ce66d6be5697924e58ddf033))
* **deps:** Update dependency com.diffplug.spotless:spotless-plugin-gradle to v8.12.0 ([#28](https://github.com/NeoTamia/java-template/issues/28)) ([bc95ed3](https://github.com/NeoTamia/java-template/commit/bc95ed33645e98166e869aa46d378e85d5c436c2))
* **deps:** Update dependency com.diffplug.spotless:spotless-plugin-gradle to v8.4.0 ([#14](https://github.com/NeoTamia/java-template/issues/14)) ([de30bc8](https://github.com/NeoTamia/java-template/commit/de30bc8016891799521a38eb0124659fe4139dc5))
* **deps:** Update dependency com.gradleup.shadow:shadow-gradle-plugin to v9.3.1 (main) ([1f1147b](https://github.com/NeoTamia/java-template/commit/1f1147bb42011b88fc36175748cf66be5dbb367d))
* **deps:** Update dependency com.gradleup.shadow:shadow-gradle-plugin to v9.4.1 ([#18](https://github.com/NeoTamia/java-template/issues/18)) ([0648e3a](https://github.com/NeoTamia/java-template/commit/0648e3a124655b0d4fb4c262690e8d98e90b48dc))
* **deps:** Update dependency com.gradleup.shadow:shadow-gradle-plugin to v9.6.1 ([#24](https://github.com/NeoTamia/java-template/issues/24)) ([a6ed099](https://github.com/NeoTamia/java-template/commit/a6ed099b8c55346f0b593e6dd3a9622f50d1ef7f))
* **deps:** Update dependency org.junit:junit-bom to v5.14.2 ([#12](https://github.com/NeoTamia/java-template/issues/12)) ([d7e58af](https://github.com/NeoTamia/java-template/commit/d7e58af52e034da52eee76699d06e5710082094c))
* **deps:** Update dependency org.junit:junit-bom to v5.14.3 ([#17](https://github.com/NeoTamia/java-template/issues/17)) ([c9844db](https://github.com/NeoTamia/java-template/commit/c9844dba83244ba5915534236880638950a858e6))
* **deps:** Update dependency org.junit:junit-bom to v5.14.4 ([#20](https://github.com/NeoTamia/java-template/issues/20)) ([34dfdb8](https://github.com/NeoTamia/java-template/commit/34dfdb8c66085e9ebea524b10624d1dd11c167c8))
* **deps:** Update dependency org.junit:junit-bom to v5.14.5 ([#33](https://github.com/NeoTamia/java-template/issues/33)) ([291f002](https://github.com/NeoTamia/java-template/commit/291f002e9e0ece338883acebf7bfe49399a925e7))
* **deps:** Update gradle to v9.3.0 ([#13](https://github.com/NeoTamia/java-template/issues/13)) ([ba5eaaf](https://github.com/NeoTamia/java-template/commit/ba5eaafd2b02802f7697431da84b3fa9200338db))
* **deps:** Update gradle to v9.4.1 ([#15](https://github.com/NeoTamia/java-template/issues/15)) ([a642b78](https://github.com/NeoTamia/java-template/commit/a642b787f09727aafa9f9cdcb8f185dcfe92bbf1))
* **deps:** Update gradle to v9.5.0 ([#21](https://github.com/NeoTamia/java-template/issues/21)) ([50da0bd](https://github.com/NeoTamia/java-template/commit/50da0bd87879fbb45c72fbbb032b642705a89e38))
* **deps:** Update gradle to v9.7.0 ([#22](https://github.com/NeoTamia/java-template/issues/22)) ([b77c135](https://github.com/NeoTamia/java-template/commit/b77c1359f234487608f5549f8e82e586b48f0041))
* **deps:** Update gradle to v9.9.3 ([#27](https://github.com/NeoTamia/java-template/issues/27)) ([a351245](https://github.com/NeoTamia/java-template/commit/a351245a7df84e6b67f07741b039c862c6d7f93d))
* **deps:** Update neotamia/actions digest to 2bd963b ([#29](https://github.com/NeoTamia/java-template/issues/29)) ([3f66846](https://github.com/NeoTamia/java-template/commit/3f66846739f23d1bcec0d982cb3e9f219e2930d5))
* **deps:** Update stefanzweifel/git-auto-commit-action digest to d0b0110 ([#31](https://github.com/NeoTamia/java-template/issues/31)) ([47ec91d](https://github.com/NeoTamia/java-template/commit/47ec91de41b74e7fa50ec19fc95cdb2edbdd2099))


### 👷 Continuous Integration

* Exclude GitHub workflow files from template sync ([f3e67dc](https://github.com/NeoTamia/java-template/commit/f3e67dc2d809de2e4463bcf30fd57f456d600cb2))
* **project-setup:** Update actions/checkout digest ([3d27a27](https://github.com/NeoTamia/java-template/commit/3d27a27daacea4d879cf61c7a07c0a03ea5d005e))
* **project-setup:** Update stefanzweifel/git-auto-commit-action digest ([561cb7a](https://github.com/NeoTamia/java-template/commit/561cb7a0a5c39b25584d79d9c60bb39b8f34fb69))
* Pull parent template updates into this repository ([bf15cf2](https://github.com/NeoTamia/java-template/commit/bf15cf2a1b37a549737f92b6fbaff2c5251f6fef))
* **renovate:** Remove default base branch pattern from configuration ([cb3046d](https://github.com/NeoTamia/java-template/commit/cb3046d649f046f339695b31202b56ee2d5caef9))
* **setup:** Update project-setup workflow to handle camelCase and PascalCase names ([5e47219](https://github.com/NeoTamia/java-template/commit/5e472195bfacb901e1277eec27d170c5c3cf9e6e))
* Stop syncing .github/template-sync.yml into generated repos ([621cd70](https://github.com/NeoTamia/java-template/commit/621cd703bc1fbdc4aa4080bc5b92aa69712866e8))
* **test:** Update workflow to inherit secrets and enable codecov integration ([ec6dcc5](https://github.com/NeoTamia/java-template/commit/ec6dcc5b8f5e1cf9464f1c77ae30ec53eb549cc1))
* Three-way merge customized files from the parent template ([2d9386b](https://github.com/NeoTamia/java-template/commit/2d9386b5f017fe5c676a7f814ba4f22e584c3d0d))
