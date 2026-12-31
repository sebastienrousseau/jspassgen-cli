<!-- SPDX-License-Identifier: Apache-2.0 OR MIT -->

# Changelog

All notable changes to this project are recorded here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions
advance in `0.0.1` steps in lockstep with the jspassgen suite.

## [0.0.28] - 2026-12-31

### Added

- A manual page, `man jspassgen`, which npm installs with the package.
  A test compares its options and commands with `--help`, and its version
  with `package.json`; `make man` installs the package into an empty
  folder and fails if the page is missing or has a formatting warning.

### Changed

- fast-check moves to 5.0.1 and globals to 17.15.1 (development tools).

### Security

- The minimatch override floor rises to 11.0.31, which fixes
  GHSA-p9q2-3w37-w9wr, GHSA-49wm-jrhm-7jr8, GHSA-2mvf-44v5-7m6v,
  GHSA-69rp-mmxg-f33g and GHSA-x3pc-7mcg-p4r2 in the development tools.

## [0.0.27] - 2026-12-13

### Changed

- Requires `@sebastienrousseau/jspassgen` 0.0.26, pinned exactly.

### Fixed

- Align `README.md` ecosystem publication claims and `@sebastienrousseau/jspassgen` dependency documentation with live npm registry state, and advance package metadata (`package.json`, `CITATION.cff`, `SECURITY.md`, and `SUPPORT.md`) to `0.0.27`.

## [0.0.26] - 2026-12-10

### Added

- The README's Security section links the project's [OpenSSF Best
  Practices entry](https://www.bestpractices.dev/projects/17849), which
  reached the passing level on 2026-12-09.

### Changed

- Dependabot waits 7 days after a release before it proposes an update
  (`cooldown` `default-days: 7` on every ecosystem in
  `.github/dependabot.yml`), the minimum release age applied to every
  dependency. Security updates are not delayed.
- The version moves to 0.0.26, the jspassgen suite's fifth lockstep
  version. `SECURITY.md` and `SUPPORT.md` name it the latest release,
  with 0.0.25 superseded, and the README's suite paragraph says every
  member ships at 0.0.26.
- The README demo (`.github/demo.gif`) is re-rendered with `make demo`,
  so `--version` prints 0.0.26.
- The development toolchain in `mise.toml` is pinned to Node.js 24.23.0
  instead of "24". Its bundled npm 11.21.3 honours `min-release-age`,
  the 7-day age gate on installs; "24" resolved locally to Node.js
  24.14.0, whose npm 11.9.0 ignores it. CI still tests Node.js 22
  and 24.
- The README demo and logo are served from cloudcdn.pro instead of
  raw.githubusercontent.com, because every image of the project is
  served from cloudcdn.pro: the demo from
  `https://cloudcdn.pro/jspassgen-cli/v1/images/demo-0.0.26.gif` and the
  logo from `https://cloudcdn.pro/jspassgen/v1/logos/jspassgen.svg`.
  The demo's file name carries the version it was published at, because
  cloudcdn.pro caches images for a year as immutable and a published
  file never changes; `scripts/readme-check.sh` requires that form.
  `.github/demo.gif` stays the source `make demo` renders, and the
  release model in `DEVELOPMENT.md` adds the step that publishes each
  new render under a new name.

### Security

- The release workflow's check job no longer uses the npm cache: its
  `actions/setup-node` step sets `package-manager-cache: false`, as the
  publish job already did, so a tag-triggered release cannot restore an
  npm cache another run wrote. zizmor 1.33.1 reported it as
  `cache-poisoning` (high); it now reports no findings.

## [0.0.25] - 2026-12-08

### Changed

- Requires `@sebastienrousseau/jspassgen` 0.0.25, pinned exactly, the
  suite's fourth lockstep release.
- Development tools: eslint moves from 10.15.0 to 10.16.0,
  fast-check from 4.10.2 to 4.11.0, globals from 17.14.0 to 17.15.0
  and eslint-plugin-sonarjs from 4.2.2 to 4.2.3. The sonarjs update brings in one new development
  package, aria-query 5.3.2, approved by the maintainer and recorded in
  `docs/DEPENDENCIES.md`.
- Workflow actions, each still pinned by commit SHA:
  `actions/setup-node` moves from 7.1.0 to 7.2.0,
  `github/codeql-action` from 4.39.3 to 4.39.5 and
  `ossf/scorecard-action` from 2.5.0 to 2.6.0.

### Fixed

- The README demo (`.github/demo.gif`) is re-rendered with `make demo`;
  it showed `--version` printing 0.0.22, and now prints 0.0.25.

### Security

- An npm override moves cross-spawn, reached at run time through
  jspassgen's clipboard support (clipboardy, execa), from 7.0.6 to
  7.1.2, past GHSA-ghv9-86vm-4v8m, GHSA-m6qr-m48x-3xhh and
  GHSA-w3gc-668g-rf8f. The glob and minimatch override floors rise to
  14.0.6 and 11.0.9, matching jspassgen.
- The minimatch override floor rises to 11.0.10, moving the development
  tools (c8, eslint, eslint-plugin-sonarjs, mocha) off 11.0.9 and past
  GHSA-3924-r96c-gp9w, as jspassgen 0.0.25 does.

## [0.0.24] - 2026-11-21

### Added

- Releases carry their SLSA build provenance. The release workflow
  attests every release file with `actions/attest-build-provenance`,
  signed through Sigstore and stored as a GitHub attestation, and
  attaches the bundle, listed in the release checksums, as
  `jspassgen-cli-<version>.intoto.jsonl`. Check a download with
  `gh attestation verify <file> --repo sebastienrousseau/jspassgen-cli`.
  This answers the OpenSSF Scorecard Signed-Releases check.

### Changed

- Requires `@sebastienrousseau/jspassgen` 0.0.24, pinned exactly, the
  suite's third lockstep release.

## [0.0.23] - 2026-11-20

### Added

- Property-based tests with fast-check that drive the commander program
  with generated input: integer option parsing, the exact shape of every
  generated password (chunks, length, separator) and the rejection of
  out-of-range options with nothing printed. They run in `npm test` and
  answer the OpenSSF Scorecard Fuzzing check.

### Changed

- Requires `@sebastienrousseau/jspassgen` 0.0.23, pinned exactly, the
  suite's second lockstep release.
- The prettier gate (`npm run format:check`, `make format-check`) now
  checks every file type prettier supports, not only JavaScript.
- `.github/CODEOWNERS` names the maintainer as owner of every file, so
  the `main` ruleset can require a code-owner review.
- The Node.js floor is 22.12 (`engines` in `package.json`), the floor
  `commander` 15 declares; 22.0 to 22.11 are outside that dependency's
  supported range.

### Fixed

- Seven Markdown, YAML and JSONC files that did not match the
  repository's prettier style are formatted.
- The release workflow's notes list the SHA-256 of every asset attached
  to the release, `SHA256SUMS` included; 0.0.22's notes listed only the
  tarball.
- AGENTS.md says the package is on npm since 0.0.22 instead of "once
  released", and links ADR 0001 on the core's `main` branch.
- SECURITY.md names the pushes and pull requests that run the audit,
  instead of "every push".

## [0.0.22] - 2026-11-18

The first version, at the jspassgen suite's first lockstep version.

### Added

- The `jspassgen` bin: `--version`, and `generate` for a strong password
  (`--length`, `--iteration`, `--separator`) from
  `@sebastienrousseau/jspassgen` 0.0.22, pinned exactly.
- Tests that run the bin, at 100% coverage, and a test that `bin/` and
  `src/` import no network module.
- The repository standard: community files, REUSE licensing, the
  `make check` gate, and the CI, CodeQL, DCO, docs-lint and OpenSSF
  Scorecard workflows with actions pinned by commit SHA.
