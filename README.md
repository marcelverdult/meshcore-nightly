# meshcore-nightly

Unofficial nightly firmware builds of [MeshCore](https://github.com/meshcore-dev/MeshCore) `dev` branch.

A scheduled GitHub Actions workflow runs every night at 00:00 UTC. It checks out upstream `dev`, optionally merges a list of upstream pull requests configured in [`nightly.yml`](nightly.yml), and publishes firmware releases for the three MeshCore roles: companion, repeater, room-server.

## Downloads

Pick the role you need from the [Releases](../../releases) page. Tags follow the pattern `nightly-<role>-YYYYMMDD`. The newest 10 nightlies per role are kept; older releases are pruned automatically.

## Configuration

Edit [`nightly.yml`](nightly.yml) on `main`:

- `extra_prs`: list of upstream PR numbers to merge on top of `dev` before each build. PRs that fail to merge cleanly are skipped and recorded under "Configured PRs" below.
- `extra_pr_authors`: GitHub users whose open, non-draft upstream PRs against `dev` are merged as well, oldest first, after the `extra_prs` list.
- `retention`: number of nightly releases to retain per role.

## Suggesting upstream PRs

Want to see a specific upstream PR rolled into the next nightly? Open a PR against this repo that adds (or removes) a number in the `extra_prs` list of [`nightly.yml`](nightly.yml). A check workflow blocks PRs that touch any other file or any other config key, so PR review is mechanical: either the change is just a number in the PR list, or it isn't.

## Disclaimer

These builds track an active development branch. They may be unstable or fail to flash. The official releases live at [meshcore-dev/MeshCore](https://github.com/meshcore-dev/MeshCore/releases).

<!-- BEGIN AUTO -->

## Latest build

- **Date (UTC):** 2026-12-11 12:53
- **Upstream:** [`28fec76`](https://github.com/meshcore-dev/MeshCore/commit/28fec7631515f3dc384492b7d606aaf94f935ef3) on [`dev`](https://github.com/meshcore-dev/MeshCore/tree/dev)
- **Companion:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261211)
- **Repeater:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261211)
- **Room server:** [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261211)

## Recent builds

| Date | Companion | Repeater | Room server |
|------|-----------|----------|-------------|
| 2026-12-11 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261211) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261211) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261211) |
| 2026-12-10 | failed | failed | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261210) |
| 2026-12-09 | failed | failed | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-room-server-20261209) |
| 2026-12-05 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261205) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261205) | failed |
| 2026-12-04 | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-companion-20261204) | [ok](https://github.com/marcelverdult/meshcore-nightly/releases/tag/nightly-repeater-20261204) | failed |

## Configured PRs

- [#3510](https://github.com/meshcore-dev/MeshCore/pull/3510) Fix Heltec Mesh Solar companion build: undef NONE macro from meshsolar logger — merged
- [#3635](https://github.com/meshcore-dev/MeshCore/pull/3635) Fix IdentityStore::save() reporting success when the write failed — merged
- [#3685](https://github.com/meshcore-dev/MeshCore/pull/3685) Build LilyGo T-Lora V2.1 1.6 with -Os again instead of -O0 — merged
- [#3763](https://github.com/meshcore-dev/MeshCore/pull/3763) Write config files through a temp file and rename (nRF52, STM32) — conflict
- [#3789](https://github.com/meshcore-dev/MeshCore/pull/3789) CommonCLI: bound argument copies and the unknown key echo — conflict
- [#3794](https://github.com/meshcore-dev/MeshCore/pull/3794) Flood hop limit per payload type, default 5 hops for req, response and anonreq — merged
- [#3797](https://github.com/meshcore-dev/MeshCore/pull/3797) Clamp values loaded from /prefs.json, ignore nan and inf — merged
- [#3799](https://github.com/meshcore-dev/MeshCore/pull/3799) Save extra_sf and discovery_mod_timestamp in /prefs.json — merged
- [#3808](https://github.com/meshcore-dev/MeshCore/pull/3808) Score packets at the spreading factor the radio reports — merged
- [#3809](https://github.com/meshcore-dev/MeshCore/pull/3809) Refuse companion command frames shorter than the fields they read — merged
- [#3867](https://github.com/meshcore-dev/MeshCore/pull/3867) Drop echoes of own datagrams to a peer that shares our hash — merged
- [#4067](https://github.com/meshcore-dev/MeshCore/pull/4067) Sensor detection: stop BSEC and INA219 from claiming other chips (#3634) — merged
- [#4068](https://github.com/meshcore-dev/MeshCore/pull/4068) SX126x: verify the wake-up after SetSleep in resetAGC (fixes 6 s receive stalls) — merged

<!-- END AUTO -->
