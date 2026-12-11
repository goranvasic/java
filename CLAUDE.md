# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository layout

This is a multi-project repo where each top-level directory (currently just
`maven-semver/`) is an independent Maven module with its own `pom.xml`,
`README.md`, and `Dockerfile`. There is no parent/aggregator POM — always
`cd` into the specific project directory before running Maven commands.

## maven-semver

A minimal Java 25 app (`com.example.mavensemver.HelloWorld`) that prints
`Hello World` and exits. Its purpose is to exercise the release pipeline
(SemVer git tags → GitHub Actions → versioned JAR → Docker image → GHCR +
GitHub release), not application logic — most changes to this project touch
the build/release plumbing rather than `HelloWorld.java`.

Requires JDK 25 and Maven 4 (`mvn --version` should report Maven 4.x). The
build uses Maven's `${revision}` property (`pom.xml` uses POM 4.1.0 schema)
to template the artifact version instead of a `release:prepare`-style flow.

Commands (run from `maven-semver/`):

```sh
mvn verify                              # build + run tests
java -jar target/maven-semver-1.0.0.jar # run the default-version JAR
mvn -Drevision=1.2.0 verify             # build a JAR for a specific version
```

Docker (Linux container mode):

```sh
mvn verify
docker build --tag maven-semver:local .
docker run --rm maven-semver:local
```

The `Dockerfile`'s `JAR_FILE` build arg must match the JAR actually produced
by the `mvn verify` above (default `target/maven-semver-1.0.0.jar`, or
`target/maven-semver-$RELEASE_VERSION.jar` when built with `-Drevision`).

### Release flow

Releases are driven entirely by pushing an annotated `vMAJOR.MINOR.PATCH[-pre][+build]`
tag to `origin`, matched against the SemVer regex in
`.github/workflows/maven-semver-release.yml`:

```sh
git fetch origin
git tag -a v1.2.0 -m "Release maven-semver 1.2.0" origin/main
git push origin refs/tags/v1.2.0
```

This triggers `.github/workflows/maven-semver-release.yml`, which:
1. Validates the tag against the SemVer pattern and derives `RELEASE_VERSION` (tag minus leading `v`).
2. Runs `mvn -Drevision=$RELEASE_VERSION verify` to produce `target/maven-semver-$RELEASE_VERSION.jar`.
3. Builds and pushes a Docker image to `ghcr.io/goranvasic/maven-semver:<tag>` (`+` replaced with `_`; if the resulting tag exceeds 128 chars, falls back to `sha256-<hash>`).
4. Publishes a GitHub release for the tag (marked prerelease if the version has a `-` prerelease component), with the image reference in the release notes.

The plain CI workflow (`.github/workflows/maven-semver.yml`) just runs
`mvn verify` on pushes to `main` and on PRs. Both workflows share Java/Maven
setup via the composite action in `.github/actions/setup-maven-semver/`,
which installs Temurin JDK 25 and a checksum-verified Maven 4 distribution
(update `MAVEN_VERSION`/`MAVEN_SHA512` together if bumping Maven).

When changing the release workflow, keep the `JAR_FILE` build-arg logic,
the image-tag sanitization, and the SemVer validation regex consistent with
each other and with `README.md`'s documented release steps.
