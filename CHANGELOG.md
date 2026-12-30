# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
however this project does not use Semantic Versioning and there are no releases.
Instead this file uses a date-based structure.

## [Unreleased]

### Added

- Add the opt-in `ai-models.json5` preset for kagent ModelConfig updates from models.dev.

### Changed

- Update renovatebot/renovate to v44.252.8 (giantswarm/renovate-presets#155)
- Open Renovate PRs at night between 22:00 and 05:00 UTC and at any time on weekends.
- `default.json5`: Docker image pins with an Alpine release suffix (`1.27.4-alpine3.23`, `3.15-alpine3.23`, `1-alpine3.21`) use regex versioning, so they can move to a newer Alpine release (`1.27.5-alpine3.25`). Docker versioning never changes a tag suffix, so such a pin silently got no more updates once the image stopped publishing tags for its Alpine release. A move to a newer Alpine release alone (`1.27.5-alpine3.24` to `1.27.5-alpine3.25`) counts as a patch update. `node` pins of this form are no longer held back until a release line reaches LTS. `haproxy` is excluded, because its newest release line is published on an older Alpine release only.

## Unreleased

### Added

- `lang-node.json5` preset for Node repos. Renovate's own `group:nodeJs` sets a `commitMessageTopic` but no `groupName`, so each place a repo pins Node gets a separate PR, all titled "update Node.js to vX" — and merging one alone splits the version CI runs from the version the image ships. This groups them into a single PR. Extended automatically by `devctl gen renovate` for `language: node` repos.
- `deprecated.json5` preset for deprecated / low-maintenance repos: disables all routine updates (major/minor/patch/pin/digest/bump) and keeps only security/vulnerability remediation. Meant to be extended alongside `default.json5`. The `giantswarm/github` align-files workflow applies it automatically to repos marked `lifecycle: deprecated` that have `gen.ci.generate`.

### Changed

- The Lint workflow pins the Renovate version that validates the presets.
- `default.json5`: `dependencyDashboard` uses the object form (`{ "enabled": true }`) that Renovate 44.232.0 introduced. Older Renovate versions reject it.
- `lang-go.json5`: enable `osvVulnerabilityAlerts`. Renovate's gomod manager disables indirect modules by default, so a CVE in one (golang.org/x/net v0.61.0, CVE-2026-78661 and CVE-2026-97045) got no PR and failed nancy in ~30 Go repos at once. With OSV alerts Renovate opens a `[security]` PR for vulnerable modules, indirect ones included. Experimental in Renovate; indirect modules need 44.134.3 or later.
- `default.json5`: look up `dex` versions on `gsoci.azurecr.io` rather than `quay.io`. retagger no longer mirrors to `quay.io`, and the quay copy is already behind - it stops at `v2.43.1-gs1` while gsoci has up to `-gs5`, so Renovate was silently missing dex updates.
- `default.json5`: the `# repo: owner/name` annotation manager also matches a `tag:` key, so Flux `OCIRepository` (and `GitRepository`) manifests pinning `spec.ref.tag` get update PRs.
- `default.json5`: the helm v4 hold matches Helm itself only: `helm`, `*/helm` and the `helm.sh/helm/vN` Go module. `\bhelm\b` also caught `helm-unittest/helm-unittest`, `helm/chart-testing`, `helm/kind-action` and `norwoodj/helm-docs`, whose own v4 has nothing to do with Helm's.
- `default.json5`: the `-gsN` fork-suffix rule (`ignoreUnstable: false`) now admits only stable and `-gsN` / `-gs` versions through `allowedVersions`. It used to propose every pre-release of those packages as well, including the `vX.Y.Z-rc.N` release candidates every merge now cuts.
- `tests-ats.json5`: also disable per-repo updates for the uv layout of the centrally owned app-test-suite test dependencies (`**/ats/pyproject.toml`, `**/ats/uv.lock`, emitted by devctl for app-test-suite 1.x repos), and point the description at giantswarm/devctl, where the canonical files live.
- `lang-node.json5`: the rule's intent is stated once in its Renovate `description` field rather than a comment block.
- The Dockerfile `# renovate: datasource=... depName=...` annotation manager in `default.json5` now matches `ARG` names ending in `_VERSION` in addition to `_VER`.
- All three Dockerfile `managerFilePatterns` in `default.json5` now match `Dockerfile` and `Dockerfile.<ext>` (e.g. `Dockerfile.debian`, `Dockerfile.alpine`). Previously only the bare `Dockerfile` filename was scanned.
- Include all tests in Cabbage rules

### Removed

- Remove PR creation approval requirement for vendir updates.

### Fixed

- The Lint workflow prints the `github` context through an environment variable so the shell cannot evaluate its contents.

## 2026-05-27

### Added

- `default.json5` now includes a vendir `customManager` that tracks upstream refs annotated with `# renovate: datasource=... depName=...` in `vendir.yml` files. Only fires where the annotation is present; no-op everywhere else. A matching `packageRule` routes vendir updates through `prCreation: approval` on a `renovate/vendir/` branch prefix. Repos carrying an inline vendir manager can drop their local copy.
- `lang-python.json5` now applies a 14-day `minimumReleaseAge` for PyPI dependencies, matching the existing npm supply-chain delay in `default.json5`.

### Changed

- `customer-management-clusters.json5` now extends `default.json5` instead of `config:recommended`. The previously inlined `labels`, `dependencyDashboard`, `ignorePaths`, `ignoreDeps`, and helm-values `customManager` are removed, as `default.json5` already provides equivalent or broader coverage. The weekly `schedule` is retained.
- `renovate.json5` (the preset repo's own config) migrated from `config:recommended` to `default.json5`.
- `helpers:pinGitHubActionDigestsToSemver` added to `extends` in `default.json5`. All hand-authored GitHub Actions in consuming repos will be pinned to commit SHAs by Renovate (tag-only pins are a supply-chain risk per CWE-829). `zz_generated.*` workflows are already in `ignorePaths` and are unaffected.

### Removed

- `actions/setup-go` from `ignoreDeps` so it is version-managed and digest-pinned alongside other actions.

## 2026-05-13

### Changed

- `lang-go` and `lang-python` now extend `default`, which means they inherit and override our default configuration.

## 2026-05-12

### Added

- Delay npm (JS/TS) dependency updates by 14 days after publication via `minimumReleaseAge`.

## 2026-05-08

### Added

- Configure conventional commits via `semanticCommits*`.

## 2026-05-05

### Changed

- Update `actions/add-to-project` action to v2 (#90).

## 2026-04-27

### Changed

- Convert configuration to JSON5.
- Update README.

## 2026-04-26

### Changed

- Update GitHub artifact actions (#89).
- Update `actions/setup-node` action to v6 (#88).
- Update `actions/checkout` action to v6 (#87).
- Update `actions/upload-artifact` action to v4.6.2 (#86).
- Update `actions/setup-node` action to v4.4.0 (#85).
- Update `actions/download-artifact` action to v4.3.0 (#84).
- Update `actions/checkout` action to v4.3.1 (#83).

## 2026-04-25

### Added

- Add `renovate.json` to manage this repository's own dependencies (#79).

### Changed

- Update `actions/add-to-project` action to v1.0.2 (#81).
- Update `actions-ecosystem/action-add-labels` digest to `18f1af5` (#80).

## 2026-04-23

### Changed

- Align files (#78).

## 2026-04-17

### Changed

- Align files (#77).

## 2026-04-16

### Added

- Add `upstream helm/*/charts/**` to `ignorePaths` (#75).

### Changed

- Align files (#74).

### Fixed

- Use `packageRules` instead of `ignorePaths` in `disable-upstream-charts` preset (#76).

## 2026-02-03

### Changed

- Align files (#72).

## 2026-01-09

### Changed

- Align files (#71).

## 2025-12-22

### Added

- Add Renovate preset to disable `helmv3` dependencies (#70).
- Add Renovate preset to disable `helm-values` dependencies (#69).

## 2025-12-11

### Changed

- Use `github-releases` datasource for cluster release changelogs, then decouple cluster releases from the GitHub datasource to fix tag inference (#68).

## 2025-11-13

### Added

- Add exclusion for Helm v4 (#67).

## 2025-11-07

### Added

- Add Renovate preset for customer management cluster repos (#66).

### Changed

- Align files (#65).

## 2025-10-07

### Removed

- Remove Flux resource version restrictions (#64).

## 2025-09-01

### Added

- Add custom config for Cabbage (#63).

### Changed

- Align files (#61).

## 2025-08-20

### Added

- Check `.sh` files for Regex manager updates (#62).

## 2025-06-26

### Removed

- Remove grouping (#60).

## 2025-06-18

### Added

- Add mocking delete `apiextensions` (#59).

## 2025-06-17

### Added

- Add schema annotation (#58).

## 2025-06-03

### Added

- Add `packageRule` for handling our own GitHub workflow updates (#57).

## 2025-05-15

### Added

- Enable auto-merge for `architect-orb` minor releases (#56).

## 2025-04-24

### Added

- Support quoted versions (#55).
- Support `shared-configs` YAML template format (#54).
- Support `cloudnativePG` image format (#52).

### Changed

- Move CloudNativePG image to the Docker source (#53).

## 2025-02-18

### Added

- Add more deps to those with `-gs` suffix releases (#50).
- Support dep with prerelease suffix (#49).

## 2025-02-11

### Changed

- Align files (#47).

## 2025-01-30

### Added

- Extend releases for `capa`, `capz` and include `capv` and `capvcd` (#48).

## 2024-10-14

### Changed

- Update `CODEOWNERS` (#46).

## 2024-10-10

### Added

- Enable automerge for all patch upgrades (#45).

## 2024-10-03

### Added

- Match `appVersion` (#44).

## 2024-09-27

### Changed

- Exclude Flux system manifests from Kubernetes manager (#42).

### Fixed

- Tweak regex (#43).

## 2024-09-06

### Added

- Add PR body notes for e2e app test suites (#41).

## 2024-08-29

### Changed

- Disable vendir manager (#40).

## 2024-08-28

### Added

- Add Renovate validation step.

### Changed

- Migrate config syntax (#39).
- Bump Node.js to v20.15.
- Pin action versions.
- Ignore `k8s.io/client-go` releases ending in `+incompatible` (#36).

### Fixed

- Fix regex syntax (#37).

## 2024-08-13

### Added

- Support replacing env values in pod specs (#35).

## 2024-07-26

### Added

- Support Tekton param default as just version (#34).

## 2024-07-19

### Added

- Include Makefile to `capa`/`capz` releases (#32).

### Fixed

- Fix Renovate (#33).

## 2024-07-17

### Changed

- Extend releases (#31).

## 2024-07-12

### Added

- Allow Renovate to fetch CAPA releases (#30).

## 2024-07-05

### Added

- Add `controller-runtime` to k8s modules group (#29).
- Group Team Tinkerers test framework modules (#28).

### Changed

- Update `lang-go.json5` (#4).

## 2024-06-13

### Added

- Manually set the URL for the releases SDK changelog (#27).

## 2024-06-06

### Added

- Add support for Dockerfile image repo regex updates (#25).

### Changed

- Exclude `operatorkit` v8 (#26).

## 2024-06-03

### Removed

- Remove grouping of `giantswarm` Go modules (#24).

## 2024-05-31

### Changed

- Switch from `matchPackage*` to `matchDep*` (#23).

## 2024-05-24

### Changed

- Prevent updating `HelmRepository` (#22).
- Prevent updating `HelmRelease` from `helm.toolkit.fluxcd.io/v2beta1` and `ImageUpdateAutomation` from `image.toolkit.fluxcd.io/v1beta1` (#21).

## 2024-05-16

### Removed

- Remove `ignoreUnstable` package rule (#20).

## 2024-05-15

### Added

- Add `ignoreUnstable` for apps that use prereleases (#18).

### Changed

- Update `default.json5` (#19).

## 2024-04-09

### Added

- Add regex registry URL (#17).

## 2024-02-20

### Added

- Add support for `-debug` tagged container images (#16).

## 2024-02-19

### Added

- Add regex to handle `*_release` format versions (#15).

## 2024-01-11

### Added

- Add package rule for `aws-cli` (#14).

## 2023-12-19

### Added

- Auto-merge Go PRs for patch dependency upgrades (#6).

### Changed

- Update Go package group regex to be more specific (#13).

## 2023-12-07

### Added

- Include comment-based regex on image properties (#12).

## 2023-12-01

### Added

- Add source URL for `architect-orb` dependency (#11).

## 2023-11-30

### Removed

- Remove ignore deps for architect (#10).

## 2023-11-15

### Added

- Support `helm_release` resources in Terraform.

## 2023-11-09

### Added

- Group AWS SDK dependencies (#8).

## 2023-11-02

### Changed

- Handle tags with a `v` prefix (#7).

## 2023-10-27

### Changed

- Force `opsctl` to use strict semver versioning (#5).

## 2023-10-23

### Added

- Add JSON5 validate workflow (#2).

## 2023-10-20

### Added

- Add initial preset configurations (#1).

### Fixed

- Add missing comma.

## 2023-10-19

### Added

- Initial commit.
