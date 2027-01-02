# Changelog

All notable changes to this repository are documented here. The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this repository adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The `v0.1.0` tag is a baseline, not a release: it marks where versioning starts, so the first release was `0.2.0` rather than `1.0.0`. A domain release is what rebuilds the workspace, so a merged change to a member concept releases a minor version. See [CONTRIBUTING.md](CONTRIBUTING.md#releasing-maintainers).

## [Unreleased]

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.81.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.80.0...v0.81.0).**

## [0.28.0] - 2026-12-31

### Changed

- **The sidecar runs its recipes with `rust-just` 1.60.0.**

## [0.27.0] - 2026-12-27

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.80.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.78.0...v0.80.0).**

## [0.26.0] - 2026-12-22

### Added

- **The bundle keeps the run records of the two librarian runs on 2026-12-21, one that refreshed the members and one with no change.**

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.78.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.75.0...v0.78.0).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/_content.gotmpl`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/home.html`, `website/scripts/build.sh`, `website/scripts/check-links.py`, `website/scripts/prepare.sh`, `website/scripts/site-values.py`, `website/scripts/vendor.sh`, `.github/workflows/knowledge-website.yaml`, `website/layouts/exhibit.html` and `website/scripts/exhibit.py` here. The sync also wrote the template over a local edit of `website/pyproject.toml` and `website/uv.lock`.
- **The AI-LinkMO member moves to its v0.7.8 bundle release, and the gist and Knowledge Trust Ladder members ask whether they move to v0.8.2 and v0.76.0.**

## [0.25.0] - 2026-12-16

### Added

- **The bundle keeps the run records of the two librarian runs on 2026-12-14, one held and one with no change.**

## [0.24.0] - 2026-12-16

### Changed

- **The gist and Knowledge Trust Ladder members ask whether they move to their v0.8.2 and v0.72.0 bundle releases.** A person's confirmation admits each move.

## [0.23.0] - 2026-12-09

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.75.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.73.0...v0.75.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/site.js`, `website/content/browse/_content.gotmpl`, `website/hugo.toml`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/pager.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/browse/section.html`, `website/layouts/home.html`, `website/layouts/home.llms.txt`, `website/scripts/prepare.sh`, `website/scripts/vendor.sh`, `.github/workflows/knowledge-website.yaml`, `website/assets/js/browse-worker.js`, `website/assets/js/browse.js`, `website/layouts/_partials/browse-classes.html`, `website/layouts/_partials/browse-named.html`, `website/layouts/_partials/quick-start.html`, `website/layouts/browse/page.html` and `website/scripts/data-db.py` here. The sync also wrote the template over a local edit of `website/pyproject.toml` and `website/uv.lock`.

## [0.22.0] - 2026-12-08

### Fixed

- **The shell lint runs the runner image's shellcheck instead of downloading one.**

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.71.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.70.3...v0.71.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/pyproject.toml`, `website/uv.lock` and `.github/workflows/knowledge-website.yaml` here.

### Changed

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.73.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.71.0...v0.73.0), which mends the failing daily sync and brings the new website style.**

## [0.21.0] - 2026-12-01

### Changed

- **The schema-sidecar, KTL Curator and KTL Registrar members name their v0.7.0, 1.7.7 and 1.8.6 bundle releases, and the gist and Knowledge Trust Ladder members ask whether they move past v0.7.2 and v0.65.0.** Each zip's checksum and attestation were verified, and a person's confirmation admits each move.

## [0.20.2] - 2026-11-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.70.3](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.70.1...v0.70.3).** The release changed `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md` and `.lokf/scripts/knowledge-sync.sh` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml` and `.github/workflows/knowledge-sync.yaml`.
- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.70.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.69.2...v0.70.1).** The release changed `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-sync.sh` and `.lokf/m365/ktl-docent-m365.md` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-sync.yaml`.

## [0.20.1] - 2026-11-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.69.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.69.1...v0.69.2).** The release changed `.github/workflows/knowledge-sync.yaml` here.

## [0.20.0] - 2026-11-18

### Changed

- **The AI-LinkMO member names its v0.6.0 bundle release.** Its zip's checksum and attestation were verified, and a person's confirmation admits the move.

## [0.19.1] - 2026-11-18

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.69.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.69.0...v0.69.1).** The release changed `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-federate.py` and `.lokf/scripts/knowledge-sync.sh` here.

## [0.19.0] - 2026-11-18

### Changed

- **The schema-sidecar member, formerly linkml-sidecar, names its v0.6.0 release in its new namespace under lmodel.** Its zip's checksum and attestation were verified, and a person's confirmation admits the move.

## [0.18.5] - 2026-11-18

### Fixed

- **Each GitHub release carries its changelog section as its body**: semantic-release asks for the notes again after the changelog commit, and `changelog-release.mjs notes` now answers with the promoted section instead of the empty Unreleased one.

## [0.18.4] - 2026-11-18

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.69.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.66.0...v0.69.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/schema/domain.yaml`, `.lokf/m365/ktl-docent-m365.md`, `.lokf/justfile`, `website/assets/css/site.css`, `website/assets/js/graph.js`, `website/assets/js/site.js`, `website/content/_content.gotmpl`, `website/content/knowledge/_content.gotmpl`, `website/.gitignore`, `website/hugo.toml`, `website/layouts/_markup/render-blockquote.html`, `website/layouts/_markup/render-codeblock-mermaid.html`, `website/layouts/_markup/render-heading.html`, `website/layouts/_markup/render-link.html`, `website/layouts/_partials/gendoc.html`, `website/layouts/_partials/heroes.html`, `website/layouts/_partials/icon.html`, `website/layouts/_partials/markdown-file.html`, `website/layouts/_partials/nav-key.html`, `website/layouts/_partials/route.html`, `website/layouts/_partials/schema-file.html`, `website/layouts/_partials/sidebar.html`, `website/layouts/_partials/tools.html`, `website/layouts/_partials/vendor.html`, `website/layouts/baseof.html`, `website/layouts/health.html`, `website/layouts/home.badge.json`, `website/layouts/home.llms.txt`, `website/layouts/page.atom.xml`, `website/layouts/page.html`, `website/layouts/schema/section.html`, `website/pyproject.toml`, `website/scripts/build.sh`, `website/scripts/clean-html.py`, `website/scripts/prepare.sh`, `website/uv.lock`, `.github/workflows/knowledge-website.yaml`, `website/layouts/_partials/own.html`, `website/layouts/_partials/spec.html`, `website/scripts/check-svg.py`, `website/scripts/lokf-export.py`, `website/scripts/site-values.py`, `website/scripts/uv-env.sh` and `website/scripts/vendor.sh` here.
- **`just lokf-check-refs` now checks LOKF's SHACL shapes: `.lokf/pyproject.toml` asks for `lokf[build,shacl]>=0.10.0`, and `.lokf/schema/lokf.yaml` is that release's schema.**
- **A `human:` event passes the gate on an approving review only while it stands, or on that person's verified signature as committer; SECURITY.md says so.**

## [0.18.3] - 2026-11-15

### Changed

- **The release tools are in `.release/`**, outside `.github/`, where Dependabot's pull requests for them were refused.

## [0.18.2] - 2026-11-15

### Changed

- **The bundle's sidecar and the website's tools require Python 3.11 or later**, as KTL's templates do.

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.66.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.66.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.66.0`**, which the librarian installs its skill from.

## [0.18.1] - 2026-11-15

### Added

- **`scorecard.yml` publishes this repository's OpenSSF Scorecard.**
- **The README shows the CI, licence, OpenSSF Scorecard and KTL scorecard badges.**
- **`codeql.yml` scans the Python, the JavaScript and the workflows with CodeQL.**

### Security

- **The sidecar copies are at Knowledge Trust Ladder [v0.65.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/v0.65.0/CHANGELOG.md), and `.lokf/pyproject.toml` pins `ktl==0.65.0`**, which the librarian installs its skill from. The Python scripts carry no `exclude-newer` date.

## [0.18.0] - 2026-11-15

### Changed

- **The gist and Knowledge Trust Ladder members name their v0.7.2 and v0.65.0 bundle releases.** Each zip's checksum and attestation were verified, and a person's confirmation admits each move.

## [0.17.4] - 2026-11-15

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.65.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.64.0...v0.65.0).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-federate.py` and `.lokf/scripts/knowledge-sync.sh` here.

## [0.17.3] - 2026-11-15

### Fixed

- **The site at `https://w3id.org/ktl/federation/` is back, rebuilt with Hugo from the ktl-website templates.** Since the v0.64.0 sync the federation workflow builds only a Hugo site, so it deployed the workspace with no pages; `website/site.toml` now holds the old Astro site's address, title and description.

## [0.17.2] - 2026-11-15

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.64.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.61.0...v0.64.0).** The release changed `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/schema/domain.yaml`, `.lokf/m365/knowledge-m365.sh`, `.lokf/m365/ktl-docent-m365.md`, `.lokf/.gitignore` and `.lokf/justfile` here. The sync also wrote the template over a local edit of `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml` and `.github/workflows/knowledge-sync.yaml`.

## [0.17.1] - 2026-11-15

### Changed

- **The schema-sidecar member names its v0.6.0 bundle release at lmodel/schema-sidecar, in the namespace `https://w3id.org/lmodel/schema-sidecar/knowledge/`.** The zip's checksum and attestation were verified, and a person's confirmation admits the move.
- **The domain schema and its copy of LOKF core sit in `.lokf/schema/`, and the concepts and docs cite them there.**

## [0.17.0] - 2026-11-12

### Changed

- **The linkml-sidecar member names its v0.5.1 bundle release, and the Knowledge Trust Ladder member asks whether it moves past v0.56.1 to v0.61.0.** The zip's checksum and attestation were verified, and a person's confirmation admits the move.

### Fixed

- **The link check tries again before it fails.** It retries a request, paces github.com and checks the links a second time a minute later, as Knowledge Trust Ladder's does, and `lychee.toml` says where a private organisation excludes its own addresses.
- **semantic-release installs from a lockfile, with the Conventional Commits preset.** `.github/release/package-lock.json` pins every package, and a `!` now marks a breaking change, as the release check already read it.
- **`KNOWLEDGE_RUNNER` names the runner the lint and release jobs run on**, `ubuntu-latest` unless set.

## [0.16.0] - 2026-11-07

### Changed

- **The `.lokf` toolkit pins just 1.59.0, up from 1.47.0.** `just lokf-validate` and `just lokf-check-refs` pass under it.

## [0.15.0] - 2026-11-07

### Changed

- **The AI-LinkMO and linkml-sidecar members name their v0.6.0 and v0.4.0 bundle releases, and the Knowledge Trust Ladder member asks whether it moves past v0.56.1.** Each zip's checksum and attestation were verified, and a person's confirmation admits each move.

## [0.14.4] - 2026-11-04

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.61.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.59.0...v0.61.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/.gitignore`, `.lokf/justfile`, `website/scripts/config.mjs`, `website/scripts/sync.mjs` and `.github/workflows/knowledge-website.yaml` here.

## [0.14.3] - 2026-10-29

### Changed

- **The `.lokf` toolkit floor is lokf 0.9.0, and `.lokf/lokf.yaml` is its schema.** Knowledge Trust Ladder's recipes from v0.60.0 pass `--schema` to convert and serve and `--check-excerpts` to check-refs, which lokf 0.8.0 lacks. lokf 0.9.0 reads a bare-date `stale_after` as a datetime, which the 0.8.0 copy rejected.
- **A member names its checksum as LOKF core's `Checksum`, `{algorithm: sha256, checksum_value: <hex>}`, with the same digest.** The domain schema's own string `checksum` clashed with lokf 0.9.0's, so `lokf convert --schema` failed and a core export wrote each digest as an IRI; `.lokf/domain.yaml` and `knowledge-federate.py` come from Knowledge Trust Ladder's `fix/domain-host-lokf-0-9-0` ahead of its release, the schema takes sha256 alone, and the script reads both forms.
- **The federation check runs on a pull request that changes `.lokf/lokf.yaml` or `.lokf/justfile`.** It validates against the schema the justfile names, which imports that copy of LOKF core.

## [0.14.2] - 2026-10-29

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.59.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.57.0...v0.59.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/m365/ktl-docent-m365.md` and `.github/workflows/knowledge-website.yaml` here.

## [0.14.1] - 2026-10-27

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.57.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.56.2...v0.57.0).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-federate.py`, `website/package-lock.json`, `website/package.json`, `website/scripts/config.mjs` and `.github/workflows/knowledge-website.yaml` here.

## [0.14.0] - 2026-10-27

### Changed

- **The domain concept says that a `Domain` carries `unowned_targets`, `max_depth`, `sensitivity` and `private_addresses`, and that a file that fails a check stops the job and the old snapshot stays.** A person corrected it, and it waits for a confirmation.
- **The federation policy is a draft again.** A person sent it back for the librarian to review against its sources.

## [0.13.1] - 2026-10-27

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.56.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.56.1...v0.56.2).** The release changed `.lokf/scripts/knowledge-federate.py` and `.lokf/.gitignore` here.

## [0.13.0] - 2026-10-26

### Added

- **The bundle gains concepts for confirming a member change, the workspace and the domain schema, playbooks for contributing, releasing and the website, and a map of its sources.** Each is a draft until a person confirms it.

### Changed

- **The gist, Knowledge Trust Ladder, linkml-sidecar, KTL Curator and KTL Registrar members name their v0.3.13, v0.56.1, v0.3.2, 1.6.9 and 1.7.10 bundle releases, and linkml-sidecar's namespace moves to `https://w3id.org/ktl/linkml-sidecar/knowledge/`.** Each zip's checksum and attestation were verified, and a person confirmed each move.
- **The domain concept reads in plain English, and states the `fail` rule, `max_depth`, `sensitivity` and `private_addresses` as `.lokf/domain.yaml` defines them.** A person corrected it and confirmed it.

## [0.12.3] - 2026-10-26

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.56.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/v0.55.2...v0.56.1).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/scripts/knowledge-sync.sh`, `website/astro.config.mjs`, `website/package-lock.json`, `website/package.json`, `website/scripts/check-links.mjs`, `website/scripts/config.mjs`, `website/scripts/markdown-ktl.mjs`, `website/scripts/raw-html.mjs`, `website/scripts/routes.mjs`, `website/scripts/sync.mjs`, `website/src/components/ConceptCard.astro`, `website/src/components/ConceptPreviews.astro`, `website/src/components/KnowledgeGraph.astro`, `website/src/components/Mermaid.astro`, `website/src/components/Neighbourhood.astro`, `website/src/components/TrustChart.astro`, `website/src/content.config.ts`, `website/src/pages/og/[...route].ts`, `website/src/styles/catalogue.css` and `.github/workflows/knowledge-website.yaml` here.

## [0.12.2] - 2026-10-26

### Security

- **`.lokf/uv.lock` pins certifi 2026.10.23.** Earlier releases bundle emSign root certificates whose intermediate keys were compromised ([GHSA-6q48-6c7w-9gw2](https://github.com/advisories/GHSA-6q48-6c7w-9gw2)), which the `lokf` toolkit trusts through `requests`.

## [0.12.1] - 2026-10-23

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.55.2](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/600b61b91446922d12453cfbcc843a6ab86c8fd5...v0.55.2).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-sync.sh`, `website/package-lock.json` and `website/package.json` here.

## [0.12.0] - 2026-10-21

### Added

- **The linkml-sidecar bundle is a member at its v0.0.1 release.** Its zip's checksum and attestation were verified, and a person confirmed it under the admission rule.

### Changed

- **The Knowledge Trust Ladder member names its v0.55.0 bundle release.** The zip's checksum and attestation were verified, and a person confirmed the move.

## [0.11.1] - 2026-10-21

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.55.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/d5c7817f57ac4e68cd48721a309825afaacd8994...600b61b91446922d12453cfbcc843a6ab86c8fd5).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-release.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-provenance.sh`, `.lokf/scripts/knowledge-feedback.sh`, `.lokf/scripts/knowledge-apply.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/domain.yaml`, `.lokf/.gitignore` and `.lokf/justfile` here.

## [0.11.0] - 2026-10-20

### Changed

- **The graph page's full screen keeps the graph at full height and stays on when the view changes,** and its filters show counts, *All* and *None*, and how many concepts are shown. The component is ahead of the skills pin until Knowledge Trust Ladder releases the same change.

## [0.10.1] - 2026-10-19

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.53.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/2801e26f2fc99675eb395b639670ec789e49eb08...d5c7817f57ac4e68cd48721a309825afaacd8994).** The release changed `.github/workflows/knowledge-librarian.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-librarian.sh`, `.lokf/scripts/knowledge-apply.py`, `.lokf/scripts/knowledge-federate.py`, `.lokf/scripts/knowledge-sync.sh`, `.lokf/domain.yaml`, `.lokf/.gitignore`, `website/scripts/config.mjs`, `website/scripts/markdown-ktl.mjs`, `website/scripts/sync.mjs`, `website/src/components/KnowledgeGraph.astro`, `website/src/pages/graph.astro`, `.github/workflows/knowledge-website.yaml` and `website/scripts/raw-html.mjs` here.

## [0.10.0] - 2026-10-19

### Changed

- **The Knowledge Trust Ladder, AI-LinkMO and gist members name their v0.52.0, v0.4.10 and v0.3.10 bundle releases.** Each zip's checksum and attestation were verified, and a person confirmed each move.

## [0.9.0] - 2026-10-19

### Changed

- **The federation policy's diamond rule says the build stays stopped until both owners pin one release**, as KTL's federation page now says.

## [0.8.1] - 2026-10-18

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.52.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/4fd757ddf449c944da70972b10a2c3a4003ebf3e...2801e26f2fc99675eb395b639670ec789e49eb08).** The release changed `.github/workflows/knowledge-federation.yaml`, `.lokf/scripts/knowledge-conventions.sh`, `.lokf/scripts/knowledge-conventions.py`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py` and `.lokf/domain.yaml` here.

## [0.8.0] - 2026-10-18

### Changed

- **The Knowledge Trust Ladder member names its v0.50.1 bundle release.** The zip's checksum and attestation were verified, and a person confirmed the move.

## [0.7.0] - 2026-10-18

### Changed

- **The domain concept says a member is a `MemberBundle` or a `MemberDomain`, as the architecture page does.** A person corrected it and confirmed it against that page's latest edits.

## [0.6.2] - 2026-10-18

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.50.1](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/4319ca02fc122846b4f6a3175e7bfad23b0882bd...4fd757ddf449c944da70972b10a2c3a4003ebf3e).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-report.sh` and `.lokf/scripts/knowledge-sync.sh` here.

## [0.6.1] - 2026-10-18

### Fixed

- **The build takes each member as a person last confirmed it.** It built every member concept at the tag, as the 0.6.0 pages said, so a merged move or a new member joined the workspace before anyone confirmed it. A moved member is now built at its confirmed release while that confirmation stands, and a new one waits outside until confirmed. The domain's own gate policy and depth count only as confirmed too, and the pages and the figure say so again.

## [0.6.0] - 2026-10-18

### Fixed

- **The pages say when a member joins the workspace.** The architecture and curation pages and the figure said a release changes nothing until a person confirms it. The build takes every member concept on the default branch, so a release joins when its pull request merges, and the confirmation records that it belongs.

## [0.5.0] - 2026-10-18

### Added

- **KTL Curator 1.6.4 and KTL Registrar 1.7.5 join the domain as members.** Each zip's checksum and attestation were verified, and a person's confirmation admits each one.

### Changed

- **The federation policy states the value test and the diamond rule.** No admission condition changed.

## [0.4.0] - 2026-10-18

### Changed

- **The members name their newest bundle releases: Knowledge Trust Ladder v0.49.0, AI-LinkMO v0.4.9 and gist v0.3.7.** Each zip's checksum and attestation were verified, and each move waits for a person's confirmation.

## [0.3.0] - 2026-10-18

### Changed

- **The domain concept is `domains/ktl-federation`, named for the domain rather than its position.** The workspace index and every member's `isPartOf` name the new id, and the domain waits for a confirmation of its own.

## [0.2.6] - 2026-10-18

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.48.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/b7d15e5c58554d6af4b71dfe35ef2a6bfe8c45d8...4319ca02fc122846b4f6a3175e7bfad23b0882bd).** The release changed `.github/workflows/knowledge-registrar.yaml`, `.github/workflows/knowledge-federation.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md`, `.lokf/scripts/knowledge-report.sh`, `.lokf/scripts/knowledge-federate.py` and `.lokf/domain.yaml` here.

## [0.2.5] - 2026-10-17

### Security

- **The sidecar copies and the skills pin are at Knowledge Trust Ladder [v0.47.0](https://github.com/noelmcloughlin/knowledge-trust-ladder/compare/13f847f1988ec1a7f1c41f63cc3f1945c2010231...b7d15e5c58554d6af4b71dfe35ef2a6bfe8c45d8).** The release changed `.lokf/scripts/knowledge-preflight.sh`, `.lokf/scripts/knowledge-federate.py`, `.github/workflows/knowledge-sync.yaml`, `.github/PULL_REQUEST_TEMPLATE/knowledge-sync.md` and `.lokf/scripts/knowledge-sync.sh` here.

## [0.2.4] - 2026-10-17

### Security

- **The sidecar copies and the skills pin match `v0.46.0`.** The release changed `.github/workflows/knowledge-release.yaml`, `.lokf/scripts/knowledge-federate.py`, `website/package-lock.json` and `website/package.json` here; its [changelog](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/13f847f1988ec1a7f1c41f63cc3f1945c2010231/CHANGELOG.md) says how.

## [0.2.3] - 2026-10-17

### Security

- **The sidecar copies and the skills pin match `v0.45.1`.** The release changed `.lokf/scripts/knowledge-apply.py` and `.lokf/scripts/knowledge-federate.py` here; its [changelog](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/d38e52b20d99c21ff201be9252a01b1da28fff57/CHANGELOG.md) says how.

## [0.2.2] - 2026-10-16

### Security

- **The sidecar copies and the skills pin match `v0.45.0`.** The release changed `.lokf/scripts/knowledge-report.sh`, `.lokf/m365/ktl-docent-m365.md`, `website/scripts/sync.mjs`, `website/src/components/ConceptCard.astro`, `website/src/content.config.ts` and `website/src/styles/catalogue.css` here; its [changelog](https://github.com/noelmcloughlin/knowledge-trust-ladder/blob/08c13b5e30a6e0c4c6a2373658ee2c3ebbf4ae8e/CHANGELOG.md) says how.

## [0.2.1] - 2026-10-16

### Security

- **The skills pin matches `v0.44.0`.** The sidecar copies were already current, and the justfile keeps this host's domain schema.

## [0.2.0] - 2026-10-16

### Added

- The top domain of the Knowledge Trust Ladder federation, as a LOKF knowledge bundle under `.lokf/` with the namespace `https://w3id.org/ktl/federation/knowledge/`: the domain, its federation policy, and three members named by their released zips, knowledge-trust-ladder v0.43.0, ai-linkmo v0.3.2 and gist v0.3.3.
- The domain schema `.lokf/domain.yaml`, which declares `Domain`, `MemberBundle` and `ReleaseDistribution` over LOKF core, so `lokf validate` checks a member's namespace, release and checksum.
- The KTL sidecar, its registrar, librarian and release workflows, and the website.
- The federation build and its workflow, `knowledge-federation.yaml`, from the sidecar's templates: on each release the workspace is built from the members' zips, attached to the release as `workspace-<tag>.zip`, and served with the site under `/workspace/`.
- `docs/architecture.md`, the design of the domain and the workspace, with the README as its doorway.
