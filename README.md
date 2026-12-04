# meshcore-nightly

Unofficial nightly firmware builds of [MeshCore](https://github.com/meshcore-dev/MeshCore) `dev` branch.

A scheduled GitHub Actions workflow runs every night at 00:00 UTC. It checks out upstream `dev`, optionally merges a list of upstream pull requests configured in [`nightly.yml`](nightly.yml), and publishes firmware releases for the three MeshCore roles: companion, repeater, room-server.

## Downloads

Pick the role you need from the [Releases](../../releases) page. Tags follow the pattern `nightly-<role>-YYYYMMDD`. The newest 10 nightlies per role are kept; older releases are pruned automatically.

## Configuration

Edit [`nightly.yml`](nightly.yml) on `main`:

- `extra_prs`: list of upstream PR numbers to merge on top of `dev` before each build. PRs that fail to merge cleanly are skipped and recorded under "Configured PRs" below.
- `retention`: number of nightly releases to retain per role.

## Suggesting upstream PRs

Want to see a specific upstream PR rolled into the next nightly? Open a PR against this repo that adds (or removes) a number in the `extra_prs` list of [`nightly.yml`](nightly.yml). A check workflow blocks PRs that touch any other file or any other config key, so PR review is mechanical: either the change is just a number in the PR list, or it isn't.

## Disclaimer

These builds track an active development branch. They may be unstable or fail to flash. The official releases live at [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore/releases).

<!-- BEGIN AUTO -->

## Latest build

- **Date (UTC):** 2026-12-04 12:08
- **Upstream:** [`332c737`](https://github.com/meshcore-dev/MeshCore/commit/332c7379c2e3a5f902eb7f78c9c116de4a12803d) on [`dev`](https://github.com/meshcore-dev/MeshCore/tree/dev)
- **Companion:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261204)
- **Repeater:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261204)
- **Room server:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261204)

## Recent builds

| Date | Companion | Repeater | Room server |
|------|-----------|----------|-------------|
| 2026-12-04 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261204) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261204) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261204) |
| 2026-12-03 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261203) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261203) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261203) |
| 2026-12-02 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261202) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261202) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261202) |
| 2026-12-01 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261201) | failed | failed |
| 2026-11-30 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261130) | failed | failed |
| 2026-11-29 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261129) | failed | failed |
| 2026-11-28 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261128) | failed | failed |

<!-- END AUTO -->
