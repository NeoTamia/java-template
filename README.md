<!-- Improved compatibility of back to top link: See: https://github.com/othneildrew/Best-README-Template/pull/73 -->
<a name="readme-top"></a>

> [!WARNING]
> **This template is archived.** Java and Kotlin projects now share a single template:
> **[NeoTamia/kotlin-template](https://github.com/NeoTamia/kotlin-template)**. Create new projects
> from it.
>
> Projects already generated from java-template move over by hand, once: see
> [Moving to kotlin-template](#moving-to-kotlin-template) below.

## Moving to kotlin-template

The two templates share no commit, so `template-sync` cannot switch a generated project over by
itself. These steps do by hand what a fresh generation from `kotlin-template` would have done.

**Before you start**, note the SHA of `NeoTamia/kotlin-template`'s `dev` branch: it is both the
version you copy in step 1 and the baseline the sync starts from in step 4.

### 1. Take the build logic from kotlin-template

Generate a throwaway project from `kotlin-template` **with your repository's name** (so the setup
writes your name into the build), then copy these into your repository:

- `buildSrc/`: **replace** the directory (delete yours first). Otherwise the old
  `<slug>-build.gradle.kts` stays and the build fails on the missing Shadow plugin.
- `gradle/`, wrapper included. This overwrites `gradle/libs.versions.toml`: add your own entries
  back.
- `build.gradle.kts`, `settings.gradle.kts`.
- `gradle.properties`, keeping your own `version=` line.
- The other files the sync manages, so future template changes merge cleanly: `.editorconfig`,
  `.github/renovate.json5`, `.github/ISSUE_TEMPLATE/`, `.github/PULL_REQUEST_TEMPLATE.md`,
  `AGENTS.md`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`.

### 2. Point `TEMPLATE_GROUP` at the package you already have

`kotlin-template`'s setup strips the `NT` prefix from the package (`NTConfig` →
`re.neotamia.config`); this template kept it. In `buildSrc/src/main/kotlin/TemplateCoordinates.kt`,
put back the package your sources declare, for example:

```kotlin
const val TEMPLATE_GROUP = "re.neotamia.ntconfig"
```

### 3. Give each module its convention

The single `<slug>-build` plugin is replaced by one convention per concern:

| Module | Plugin |
| --- | --- |
| plain Java | `id("<slug>-java")` |
| Java whose tests are Kotlin | `id("<slug>-kotlin-tests")` |
| production Kotlin that ships the stdlib | `id("<slug>-kotlin")` |
| production Kotlin whose consumers provide the stdlib | `id("<slug>-kotlin-provided")` |
| mixed Java and Kotlin (`src/main/java` and `src/main/kotlin`) | `id("<slug>-kotlin")` |

Remove `extra["publish"] = true` (no longer read) and add `id("<slug>-publish")` to the modules that
must be published: nothing is published by default any more.

The old convention built a fat JAR for every module. Only a runnable module gets one now: add
`id("<slug>-application")` after its language convention and set its main class (for a top-level
Kotlin `fun main()` in `Main.kt`, the class is `MainKt`):

```kotlin
plugins {
    id("<slug>-java")   // or id("<slug>-kotlin")
    id("<slug>-application")
}

application {
    mainClass.set("re.…")
}
```

Shadow is on the `buildSrc` classpath now: a module that still applies it directly must drop the
version, since `id("com.gradleup.shadow") version "…"` fails with "plugin is already on the
classpath".

### 4. Reconnect the sync

When a repository syncs, only `source`, `source_ref`, `prefer_branch`, `source_sha`,
`local_exclude` and `local_exclude_parent` are read from its own `.github/template-sync.yml`; the rest of the file only matters if the repository is itself a
template. The simplest is to replace the file with `kotlin-template`'s copy, then set:

```yaml
source: NeoTamia/kotlin-template
source_sha: <the kotlin-template dev SHA you copied from>
```

Delete `.github/template-sync-state.json` if you have one: it names `java-template`, and the sync
refuses a state that belongs to another template.

### 5. Add Kotlin files to the workflows

`.github/workflows/**` is never synced, so add `'**.kt'` next to `'**.java'` in the `paths:` lists
of `test.yml` and `lint.yml`.

### Then

```bash
./gradlew spotlessApply clean build
```

The first sync afterwards only records the baseline (it commits `.github/template-sync-state.json`);
from then on the daily sync brings `kotlin-template`'s changes as usual.

<!--
*** Thanks for checking out the Best-README-Template. If you have a suggestion
*** that would make this better, please fork the repo and create a pull request
*** or simply open an issue with the tag "enhancement".
*** Don't forget to give the project a star!
*** Thanks again! Now go create something AMAZING! :D
-->



<!-- PROJECT SHIELDS -->
<!--
*** I'm using markdown "reference style" links for readability.
*** Reference links are enclosed in brackets [ ] instead of parentheses ( ).
*** See the bottom of this document for the declaration of the reference variables
*** for contributors-url, forks-url, etc. This is an optional, concise syntax you may use.
*** https://www.markdownguide.org/basic-syntax/#reference-style-links
-->

<!-- PROJECT LOGO -->
<br />
<div align="center">
  <a href="https://github.com/NeoTamia/java-template">
    <img src="https://avatars.githubusercontent.com/u/210235009?s=200&v=4" alt="Logo" width="80" height="80">
  </a>

<h3 align="center">java-template</h3>

  <p align="center">
    A template for Java projects. <br />
    <br />
    <a href="https://github.com/NeoTamia/java-template/issues">Report Bug</a>
    ·
    <a href="https://github.com/NeoTamia/java-template/issues">Request Feature</a>
  </p>
</div>

<!-- TABLE OF CONTENTS -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#uses">Uses</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li>
        <a href="#usage">Usage</a>
        <ul>
            <li><a href="#running">Running</a></li>
        </ul>
    </li>
    <li>
        <a href="#build">Build</a>
    </li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#authors">Authors</a></li>
  </ol>
</details>

<!-- ABOUT THE PROJECT -->
## About The Project

This project is a template for Java projects, pre-configured with common tools and best practices.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

### Uses

* [![java][java]][java-url]
* [![gradle][gradle]][gradle-url]
* [![spotless][spotless]][spotless-url]
* [![shadow][shadow]][shadow-url]
* [![git][git]][git-url]

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- GETTING STARTED -->
## Getting Started

### Prerequisites

You will need to install some tools to run the project.

- You need [JDK 21](https://adoptium.net/temurin/releases/?version=21) or higher.
- You will need to install [Git][git-url] to clone the project.

### Installation

Clone the project and build it.

#### Clone & build

```sh
git clone git@github.com:NeoTamia/java-template.git
cd java-template
./gradlew build
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- USAGE -->
## Usage

### Running

You can run the project with the following command:

```sh
./gradlew :modules:core:run
```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- Build -->
## Build

If you need to build the project, run:

```bash
./gradlew build
```

The artifacts will be available in the `build/libs` and `modules/*/build/libs` directories.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<!-- CONTRIBUTING -->
## Contributing

Contributions are what make the open source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

Read the [contributing guide][contributing-url] to learn how to contribute to the project.

<p align="right">(<a href="#readme-top">back to top</a>)</p>


<!-- LICENSE -->
## License

Distributed under the MIT License. See [LICENSE][license-url] for more information.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Authors

<table>
    <tbody>
        <tr>
            <td align="center"><a href="https://github.com/alwyn974/"><img src="https://avatars.githubusercontent.com/u/47529956?v=4?s=100" width="100px;" alt="Alwyn974"/><br /><sub><b>Alwyn974</b></sub></a><br /></td>
        </tr>
    </tbody>
</table>


<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/NeoTamia/java-template.svg?style=for-the-badge
[contributors-url]: https://github.com/NeoTamia/java-template/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/NeoTamia/java-template.svg?style=for-the-badge
[forks-url]: https://github.com/NeoTamia/java-template/network/members
[stars-shield]: https://img.shields.io/github/stars/NeoTamia/java-template.svg?style=for-the-badge
[stars-url]: https://github.com/NeoTamia/java-template/stargazers
[issues-shield]: https://img.shields.io/github/issues/NeoTamia/java-template.svg?style=for-the-badge
[issues-url]: https://github.com/NeoTamia/java-template/issues
[license-shield]: https://img.shields.io/github/license/NeoTamia/java-template.svg?style=for-the-badge
[license-url]: https://github.com/NeoTamia/java-template/blob/master/LICENSE
[product-screenshot]: https://avatars.githubusercontent.com/u/116024069?s=200&v=4
[contributing-url]: CONTRIBUTING.md

[java]: https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white
[java-url]: https://openjdk.org/
[gradle]: https://img.shields.io/badge/gradle-%2302303A.svg?style=for-the-badge&logo=gradle&logoColor=white
[gradle-url]: https://gradle.org/
[spotless]: https://img.shields.io/badge/spotless-%23000000.svg?style=for-the-badge&logo=gradle&logoColor=white
[spotless-url]: https://github.com/diffplug/spotless
[shadow]: https://img.shields.io/badge/shadow-%23000000.svg?style=for-the-badge&logo=gradle&logoColor=white
[shadow-url]: https://github.com/GradleUp/shadow-gradle-plugin
[git]: https://img.shields.io/badge/git-%23F05032.svg?style=for-the-badge&logo=git&logoColor=white
[git-url]: https://git-scm.com/