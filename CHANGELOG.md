# Changelog

All notable changes follow [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.1](https://github.com/heavygee/hapi-monitor/compare/v0.2.0...v0.2.1) (2026-12-20)


### Bug Fixes

* pin GitHub Actions to Node 24 majors ([#52](https://github.com/heavygee/hapi-monitor/issues/52)) ([c112243](https://github.com/heavygee/hapi-monitor/commit/c1122432bf4a83a0a4b9db224731d4bfd40fbe22))
* replace broken EndBug label-sync action ([#54](https://github.com/heavygee/hapi-monitor/issues/54)) ([649e9b0](https://github.com/heavygee/hapi-monitor/commit/649e9b02311191f2b4c2348827926650b8ef2e10))


### Performance Improvements

* **watch:** adaptive refresh, detail/build caches, --eco for tmux panes ([#44](https://github.com/heavygee/hapi-monitor/issues/44)) ([#45](https://github.com/heavygee/hapi-monitor/issues/45)) ([b90a0f6](https://github.com/heavygee/hapi-monitor/commit/b90a0f6d79a920abb8b21f80de360a76bb47a4fa))

## [Unreleased]

### Performance
- **`--watch` CPU/API load reduced for always-on tmux panes (#44).**
  Adaptive refresh: 1s when WORKING/STUCK/ZOMBIE rows exist, 5s when all
  idle. Session detail fetch tiered (attention every tick, OK 10s TTL,
  hidden INACTIVE skipped). Build-info cached 30s. Marquee repaints
  throttled when idle or with `--eco`. New flags: `--eco`, `--interval
  SEC`. Env: `HAPI_WATCH_IDLE_SEC`, `HAPI_BUILD_CACHE_SEC`,
  `HAPI_OK_DETAIL_TTL`, `HAPI_INACTIVE_DETAIL_TTL`.

## [0.2.0](https://github.com/heavygee/hapi-monitor/compare/v0.1.3...v0.2.0) (2026-06-08)


### Features

* **tui:** surface HAPI session title in idle rows so same-repo agents are distinguishable ([#42](https://github.com/heavygee/hapi-monitor/issues/42)) ([#43](https://github.com/heavygee/hapi-monitor/issues/43)) ([f7549bd](https://github.com/heavygee/hapi-monitor/commit/f7549bd33c698e2d7381126253bd14ec62883659))


### Bug Fixes

* **release-please:** drop component prefix from tag (publish chain wants v0.1.4 not hapi-monitor-v0.1.4) ([#39](https://github.com/heavygee/hapi-monitor/issues/39)) ([9518a7a](https://github.com/heavygee/hapi-monitor/commit/9518a7a439751a9671d3bb5125752271756f3814))


### Documentation

* Docs:  ([f7549bd](https://github.com/heavygee/hapi-monitor/commit/f7549bd33c698e2d7381126253bd14ec62883659))


### Continuous Integration

* **deps:** Bump googleapis/release-please-action from 4 to 5 ([#38](https://github.com/heavygee/hapi-monitor/issues/38)) ([ec25fed](https://github.com/heavygee/hapi-monitor/commit/ec25fede3af1ed3e40fd547e03b85a0c4e18722c))

## [0.1.3](https://github.com/heavygee/hapi-monitor/compare/hapi-monitor-v0.1.2...hapi-monitor-v0.1.3) (2026-06-08)


### Bug Fixes

* **release-please:** anchor to v0.1.2 commit so first PR is correct ([#34](https://github.com/heavygee/hapi-monitor/issues/34)) ([7ced2be](https://github.com/heavygee/hapi-monitor/commit/7ced2be5f7ec829dfa4c58a192602f2377d57a27))
* **release-please:** move bootstrap-sha to top level so it's actually honored ([#36](https://github.com/heavygee/hapi-monitor/issues/36)) ([db89091](https://github.com/heavygee/hapi-monitor/commit/db89091ff7bbcc3a98ab233d4dbc52a9bf6e78fa))

## [Unreleased]

### Added
- Idle rows now show the HAPI session title (`metadata.name`) in the
  NOTE column when set, falling back to the working directory when
  unset. Five agents living in `~/coding/hapi` are no longer visually
  identical - each shows its operator-set title ("upstream issue/pr
  discovery", "android watch", etc.) so they're individually
  identifiable from the monitor. Snapshot fixture
  `session-titles.json` + 2 regression assertions lock the rendering
  (#42).

## [0.1.2] - 2026-06-08

### Added
- Cursor session protocol indicator (#28). HAPI is migrating Cursor
  sessions from stream-json to ACP; metadata now carries a
  `cursorSessionProtocol` field. The monitor surfaces it so operators
  can spot legacy holdouts during the rollout: ACP rows keep the
  uppercase ` CURSOR ` badge, legacy rows render as lowercase
  ` cursor ` in dim gray AND their NOTE column gets a
  `[legacy stream-json]` marker. Width stays at 8 chars so column
  alignment holds. New `cursor-acp-mix` snapshot fixture + 3 new
  regression assertions cover the visual contract.

### Fixed
- Local machineId is now read from `~/.hapi/settings.json` (canonical)
  with optional `HAPI_LOCAL_MACHINE_ID` env-var override; the vote
  fallback now cross-checks the session's `agentSessionId[:8]` against
  the local PID's cmdline to defeat PID-space collisions, and runs
  against the full unfiltered session list so an active `--filter`
  can't blind detection. Addresses three P2 codex-review findings on
  the original #25 fix (#26).
- Sessions running on a machine other than where `hapi-monitor` itself
  runs (Windows install, second Linux box, anything multi-machine) are
  no longer auto-flagged ZOMBIE the instant they go active. `classify()`
  now takes an `is_local` parameter and skips the local PID-aliveness
  check for remote sessions, trusting the hub's `active` flag (#25).
  Also corrects stale anatomy-doc description of the attention sort
  (still said "longest thinkingAt first" after #23 made it queue-order).
- ATTENTION REQUIRED rows no longer reshuffle when agents transition
  between think cycles. Previously sorted by `thinkingAt`, which jumped
  every time an agent finished one thought and started another, making
  multi-line marquee notes basically unreadable on busy hubs. Now uses
  a stable first-seen queue: new attention rows append at the bottom,
  status transitions (WORKING→STUCK?, etc.) keep the row in place
  (only the badge changes), and rows leaving attention close the gap.
  Idle/inactive sort (alpha by project) unchanged (#23).

### Added
- Golden-frame TUI snapshot tests (`test/render-snapshot.sh`,
  `test/fixtures/*.json`, `test/snapshots/*.txt`) covering five
  scenarios: minimal, alerts, idle-only, inactive-toggle, chart-overlap.
  CI fails on output drift; `bash test/update-snapshots.sh` regenerates
  intentionally (#18).
- `HAPI_RENDER_FIXTURE` env var: load a JSON fixture, freeze time, stub
  hub I/O, emit one deterministic frame. Renders without a hub and
  without the keyboard loop - the foundation that snapshot tests sit on.
- Explicit historic-bug regression assertions in the snapshot runner -
  if any of #7, #8, #12, or #14 silently regresses the relevant
  assertion blows up even if surrounding snapshot text drifted in a
  misleading way.
- `render-snapshot` CI job promoted to a required gate alongside
  `smoke`, `shellcheck`, and the security scanners.

## [0.1.1] - 2026-06-02

### Security
- Release workflow now uses npm Trusted Publishing (OIDC) instead of a
  long-lived `NPM_TOKEN`. No bearer credentials live on the account or
  in GitHub secrets for routine publishes (#19).
- Bump runner Node to 22 and force `npm install -g npm@latest` in
  `release.yml` - npm CLI 11.5.1+ is required for tokenless OIDC
  publishes; npm 10.x signs provenance but still demands a bearer
  token for the PUT and 404s without one.
- `NPM_SETUP.md` rewritten - Trusted Publishing is the documented
  primary path; token instructions demoted to a breakglass appendix.

## [0.1.0] - 2026-06-02

### Added
- Initial extraction from `server-setup/scripts/hapi/` into a standalone repo.
- npm packaging with `bin/hapi-monitor.js` Node wrapper around the bash entrypoint.
- `npx hapi-monitor` support.
- `NPM_SETUP.md` operator doc for first-tag npm environment wiring.
- `scripts/owasp-gate.sh` local Semgrep mirror of the CI `owasp-sast` job.
- README hero logo + real TUI screenshot (`docs/logo.png`, `docs/screenshot.png`).
- `docs/anatomy.md` walks the dense TUI line by line so new operators
  can read every glyph, color, badge, and indicator without guesswork (#15).
- `scripts/lint-py.sh` shared extractor used by both `npm run lint:py`
  and CI `python-syntax` job (#9).

### Fixed
- INACTIVE section no longer overflows the viewport when toggled on
  with many idle sessions; bottom region paginates within a shared
  budget with cursor-follow on both IDLE and INACTIVE windows (#8).
- Header no longer bounces 2 lines on every refresh tick - `emit()`
  pads or clamps to exactly the viewport height so the terminal never
  scrolls (#12).
- Chart shows both `working` and `peak` series at overlap via
  alternating per-cell colors (nvtop trick) - previously the
  second-drawn series silently overwrote the first (#14).
- `npm run lint:py` works under dash (npm's `/bin/sh`); previously
  failed due to bash-only process substitution + wrong awk extractor (#9).
- Hotkey hint rendered at column 0 instead of wrapping under the
  chart column (#7).
