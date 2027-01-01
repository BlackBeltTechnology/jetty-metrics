# Jetty Metrics - Project Documentation

## Project Overview


**Repository:** BlackBeltTechnology/jetty-metrics
**License:** Apache License 2.0
**Java Version:** 21
**Build System:** Maven with Maven Wrapper (`./mvnw`), maven-bundle-plugin for OSGi, karaf-maven-plugin for features

1. Provides an OSGi Declarative Services component (`JettyConfigurator`) that instruments Apache Karaf's embedded Jetty server with Dropwizard Metrics
2. Wraps Jetty's HTTP handler with `InstrumentedHandler` from `metrics-jetty9`, capturing request rates, response times, and status code distributions
3. Registers metrics into the Sling-named `MetricRegistry` so they integrate with existing Karaf metrics infrastructure
4. Packages everything as a Karaf feature for one-step deployment via `feature:install jetty-metrics`

## Code Instructions

1. First think through the problem, read the codebase for relevant files.
2. Before you make any major changes, check in with me and I will verify the plan.
3. Please every step of the way just give me a high level explanation of what changes you made.
4. Make every task and code change you do as simple as possible. We want to avoid making any massive or complex changes. Every change should impact as little code as possible. Everything is about simplicity.
5. Maintain a documentation file that describes how the architecture of the app works inside and out.
6. Never speculate about code you have not opened. If the user references a specific file, you MUST read the file before answering. Make sure to investigate and read relevant files BEFORE answering questions about the codebase. Never make any claims about code before investigating unless you are certain of the correct answer - give grounded and hallucination-free answers.
7. For implementation use TDD (Test-Driven Development): write or update tests first to define the expected behaviour, verify they fail, then write the minimal implementation to make them pass.
8. Use DRY (Don't Repeat Yourself): extract reusable logic into separate classes, utilities, or components. If the same pattern appears in multiple places, refactor it into a shared helper.

## Directory Structure

```
jetty-metrics/
├── jetty-metrics-impl/          # OSGi bundle — core implementation
│   ├── pom.xml                  # bundle packaging, maven-bundle-plugin
│   └── src/main/java/           # JettyConfigurator component
├── jetty-metrics-karaf-features/ # Karaf feature descriptor
│   ├── pom.xml                  # feature packaging, karaf-maven-plugin
│   └── src/main/feature/        # feature.xml + required-capabilities
├── .github/workflows/           # CI/CD GitHub Actions (build, release, merge)
├── pom.xml                      # Parent POM (dependency management, profiles)
├── logback-test.xml             # Logging config for tests
└── .mvn/                        # Maven wrapper configuration
```

## Core Modules

| Module | Type | Purpose |
|--------|------|---------|
| `jetty-metrics-impl/` | OSGi `bundle` | Contains `JettyConfigurator` — an `@Component(immediate=true)` that creates an `InstrumentedHandler` wired to the Sling MetricRegistry and registers it as an OSGi `Handler` service |
| `jetty-metrics-karaf-features/` | Karaf `feature` | Defines the `jetty-metrics` feature descriptor bundling metrics-core, metrics-jetty9, sling-commons-metrics, and the impl bundle |

## Technology Stack

### Core Technologies
- **OSGi Declarative Services** (SCR) — `@Component`, `@Reference`, `@Activate`, `@Deactivate` annotations
- **Dropwizard Metrics 3.2.6** — `metrics-core` and `metrics-jetty9` for HTTP handler instrumentation
- **Apache Sling Commons Metrics 1.2.6** — provides the named `MetricRegistry` (target filter: `name=sling`)
- **Jetty 9.4.28** — the embedded HTTP server being instrumented (provided scope)
- **Apache Karaf 4.4.7** — OSGi runtime and feature deployment target
- **Lombok 1.18.34** — compile-time code generation (provided scope)
- **Google Guava 30.0-jre** — utility library

### Build & Quality
- **Maven** with `flatten-maven-plugin` for CI-friendly `${revision}` versioning
- **maven-bundle-plugin 5.1.8** for OSGi bundle generation
- **karaf-maven-plugin** for feature descriptor generation and verification
- **JUnit 5.9.1** + **Mockito 4.8.0** + **Hamcrest 2.2** for testing
- **JaCoCo 0.8.12** for code coverage
- **SonarQube** (sonar-maven-plugin 3.9.1) for static analysis
- **maven-surefire-plugin 3.5.1** with `--add-opens` for Java 21 module access

## Build Commands

```bash
# Full build (uses Maven wrapper)
./mvnw clean install

# Build skipping tests
./mvnw clean install -DskipTests

# Build a single module
./mvnw clean install -pl jetty-metrics-impl

# Run tests only
./mvnw test

# Run a single test class
./mvnw test -pl jetty-metrics-impl -Dtest=TestClassName

# Skip all non-impl modules
./mvnw clean install -DskipModules
```

### Maven Profiles

| Profile | Purpose |
|---------|---------|
| `modules` | Active by default — includes `jetty-metrics-impl` and `jetty-metrics-karaf-features` modules. Deactivate with `-DskipModules=true` |
| `sign-artifacts` | Signs artifacts with `sign-maven-plugin` for release to Maven Central |
| `release-dummy` | Deploys to a local `/tmp/` directory for testing the release process |
| `release-judong` | Deploys to the internal JuDong Nexus snapshot repository |
| `release-central` | Deploys to Maven Central via Sonatype OSSRH with auto-release |
| `generate-github-asciidoc-diagrams` | Generates PNG diagrams from AsciiDoc sources in `.github/` |
| `update-source-code-license` | Updates Apache 2.0 license headers in source files |

## Key Configuration Files

| File | Purpose |
|------|---------|
| `pom.xml` | Parent POM — dependency management, plugin configuration, all profiles |
| `jetty-metrics-impl/pom.xml` | Impl module — OSGi bundle packaging with maven-bundle-plugin |
| `jetty-metrics-karaf-features/pom.xml` | Feature module — Karaf feature packaging with feature verification |
| `jetty-metrics-karaf-features/src/main/feature/feature.xml` | Karaf feature descriptor listing all bundles to install |
| `jetty-metrics-karaf-features/src/main/feature/feature-required-capabilities.xml` | OSGi capability requirements for feature verification |
| `logback-test.xml` | Logback configuration used during test execution |
| `.mvn/wrapper/maven-wrapper.properties` | Maven wrapper version pinning |

## Development Environment

**Required:**
- Java 21 JDK
- Maven 3.8+ (or use the included `./mvnw` wrapper)

**Surefire JVM args** (configured automatically):
- `--add-opens java.base/java.lang=ALL-UNNAMED`
- `--add-opens java.base/java.util=ALL-UNNAMED`
- `--add-opens java.base/java.time=ALL-UNNAMED`

## Git Workflow

- **Main Branch:** `develop`
- **Versioning:** CI-friendly `${revision}` property, currently `1.0.0-SNAPSHOT`
- **Branch naming:** `feature/JNG-xxx_description`, `bugfix/JNG-xxx_description`, `release/x.y.z`
- **Commit rule:** Every commit must reference a JIRA ticket (`JNG-xxx`)
- **CI:** GitHub Actions workflows handle build, release, PR merging, and changelog generation

## Important Notes

1. The project has only one Java source file: `JettyConfigurator.java` in `jetty-metrics-impl`. All logic is in this single OSGi component.
2. The `@Reference(target = "(name=sling)")` filter means the component requires a MetricRegistry service with the `name=sling` property — this is provided by Apache Sling Commons Metrics at runtime.
3. The Karaf feature descriptor (`feature.xml`) uses Maven property filtering (`${project.version}`, `${dropwizard-metrics-version}`, etc.) — the `maven-resources-plugin` resolves these during build.
4. The `flatten-maven-plugin` rewrites POMs to replace `${revision}` with the actual version, enabling CI-friendly versioning where the version is set via `-Drevision=x.y.z`.
5. Integration tests (`jetty-metrics-itest`) are currently disabled in the parent POM (commented out).

## Related Documentation

- [README.md](README.md) — Project overview with architecture diagrams
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development setup and submission guidelines
- [.github/CIFLOW.md](.github/CIFLOW.md) — CI/CD pipeline and GitFlow branching documentation

<!-- dox-doctrine -->
## Documentation Update Protocol (WRITE discipline)

Per-directory `AGENTS.md` files form a tree. Each directory `AGENTS.md` is the
per-file record for the files in that directory. This module-root `AGENTS.md`
holds doctrine + architecture pointers only — never a per-file index.

**Keep the root lean.** This file loads into every agent turn — every byte costs
tokens on every turn. A verbose root file buries the rules the model must follow
(signal dilution) and measurably degrades adherence; a lean file keeps doctrine
salient. Default assumption: your update does NOT belong in the root — route it
by the table below.

**Route every doc update by kind:**

| Kind of update | Goes in |
|---|---|
| New file in a directory, or its per-file detail / change history | Nearest directory `AGENTS.md`. Add a `` | `<basename>` | <purpose> | `` row, path-alphabetical. |
| Data flow, protocol, architecture rationale | `docs/architecture.md` or a `docs/<topic>.md` |
| End-user / developer setup | `README.md` |
| Cross-cutting rule every agent needs every turn (rare) | this module-root `AGENTS.md` |

**Read before editing (chain walk).** Before editing a file, read the nearest
`AGENTS.md` chain root→leaf so you know the file's recorded purpose, contracts,
and change history. Do not edit blind.

**Update after editing (closeout pass).** After changing a file, update its row
in the nearest directory `AGENTS.md`: find the file's row, update its purpose in
place; if absent, add it in path-alphabetical order. New directory → scaffold
its `AGENTS.md`. One row per file. The purpose carries a one-line summary, key
exported symbols, contracts/invariants, and `See change: <id>` history.

**Row style (caveman).** Short declarative fragments. Drop articles. Subject →
verb → object, present tense. One fact per row. Prefer concrete tokens (paths,
symbols, env vars) over prose. Keep identifiers verbatim.

**Size rule — split an over-large directory `AGENTS.md` file-based.** pi
auto-injects a directory `AGENTS.md` on every turn when cwd sits at/below it, so
an over-large directory `AGENTS.md` is not supported. Split it file-based: a row
exceeding the length threshold promotes to a per-file `<File>.AGENTS.md`
sidecar carrying that file's full detail (including every `See change:`). The
sidecar is pull-only — its name is not `AGENTS.md`, so pi never auto-injects it
— yet it stays search-indexed (`agents` doc_type). The directory `AGENTS.md`
keeps a one-line summary plus a `→ see `<File>.AGENTS.md`` pointer. Rows within
the threshold stay verbatim (lossless).

## Finding docs (READ discipline)

`kb_*` tools are faster and cheaper than raw search — they return a one-line
purpose + key exports per file, not raw bytes. **This fires on the ACTION, not
the intent** — before you `grep`/`rg` for a symbol, `cat`/read a file to learn
what it does, or chase an import, the kb call goes first. It fires **even
mid-task when you already know the file**; knowing the file does not exempt you.
When your reflex is the left column, run the right column instead:

| You're about to… | Do this FIRST instead |
|---|---|
| `grep -rn "SymbolName" src/` — find where a fn / type / const lives | `kb_search --doc-type agents "SymbolName"` — tree indexes key exports per file |
| `grep -rn "feature\|topic" src/` — how does X work / where's X handled | `kb_search "feature topic"` |
| `cat` / read a file just to learn its purpose before editing | `kb agents <path>` — one-line purpose + exports + change history |
| chase imports / callers across files | `kb_neighbors <path\|heading>` |
| read one doc section in full | `kb_get <path> <section>` |

**Fall-through (explicit):** if the kb call returns nothing relevant, `rg` /
source read is allowed — then add the missing directory `AGENTS.md` row per the
WRITE discipline. kb does NOT replace grep; it goes first.

<!-- dox-check -->
## Pull request check for `AGENTS.md` rows

Which files need a row: files in a directory that has an `AGENTS.md`. Files in the repository root need none, and files
in an existing directory without an `AGENTS.md` need none until it gets one; never add them to this file. A new source
directory gets its own `AGENTS.md`. Without the `kb_*` tools, search with `rg` and read the files directly.

`.github/workflows/dox.yml` reports on a pull request: a changed file whose row was not updated, a deleted file that still
has a row, and in `src/` also a new file without a row, a new directory without an `AGENTS.md`, and a new row that
names a missing file. It does not ask for changes to `pom.xml` rows. With `--mode warn` in the workflow it only reports, with `--mode fail` it fails the pull request.
Run it before you push: `python3 .github/scripts/check-dox.py --base origin/develop` (`origin/master` in a repository
without `develop`).

Rows still right after the change? End a commit message with an empty line and then this line:
`Dox-Unchanged: <reason>`
It counts for every unchanged row of the pull request, so read them all first.
