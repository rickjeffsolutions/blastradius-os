# CHANGELOG

All notable changes to BlastRadius OS are documented here. We try to follow SemVer but honestly Petrov keeps bumping minor versions when they should be patches so here we are.

Format loosely based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

<!-- BLST-1194: remember to update the VERSION file too, forgot last time, Katrien yelled at me -->

---

## [2.6.1] - 2026-06-25

### Compliance Engine

- **Updated** jurisdiction mapping table for EU/EFTA cross-border detonation-equivalence thresholds (ref: BLST-1187)
- **Fixed** an edge case where `ComplianceValidator::applyFramework()` would silently pass invalid override codes when the `strict_mode` flag was set to `false` — this was just wrong, no idea how it passed QA, blame the March refactor
- **Added** audit trail emission for all policy-gate decisions; previously only rejections were logged which made forensic review basically useless (BLST-1190, opened by Dmitri back in April, sorry it took this long)
- **Hardened** the signature chain verification in `engine/compliance/chain.go` — it was technically correct but the timing was non-deterministic under load. fixed with a proper mutex, see CR-2291
- Removed stale `LEGACY_GRACE_PERIOD` constant that was supposed to expire 2025-01-01. c'est la vie

### QD Arc Calculator — Bug Fixes

- **Fixed** critical miscalculation in `arc_geometry.calculateRadialOffset()` when bearing input crosses the 270° boundary. Output was being reflected instead of rotated. This has been wrong since v2.4.0 and I only caught it because Yusuf ran the Kabul test vectors and got nonsense (BLST-1183)
- **Fixed** floating point accumulation error in multi-pass arc refinement loop — was using `float32` intermediates when it should always be `float64` throughout. the comment in the old code literally said "float32 is fine here" lol
- **Fixed** `QDArcCalc::getSafeStandoffDistance()` returning distances in meters when the calling interface expects feet in US-locale mode. Added unit-tagged return type, not just a raw float. TODO: audit the rest of the calculator for this, there might be more (#441)
- Adjusted magic offset constant from `0.00847` to `0.00851` after re-calibrating against the OSHA 29 CFR 1910.109 table — previous value was lifted from a 2019 draft, not the final rule. Petrov, fais attention la prochaine fois
- Minor: suppressed a benign divide-by-zero warning when arc radius is exactly 0.0 (only happens in unit tests with degenerate inputs, but it was polluting CI output)

### Multi-Site Registry

- **Improved** site synchronization logic; previously the registry would drop updates from subordinate nodes if the primary received two updates within the same 50ms window. Bumped internal debounce to 120ms, BLST-1178
- **Added** `SiteRegistry::diffSinceEpoch()` method for generating incremental update payloads — full registry dumps were killing bandwidth on slow links, Mariana reported this from the Santiago deployment back in May
- **Fixed** site deregistration not propagating to replica nodes when the originating node was itself offline at time of request. The fix is kind of ugly (we queue the deregister and replay on reconnect) but it works, see `registry/replication/deferred_ops.go`
- **Fixed** race condition in `buildSiteIndex()` during startup — if two sites registered within the init window they could end up with the same internal slot ID. Caught by the stress test suite, wasn't reproducible manually (of course)
- Schema migration `0031_multisite_geo_partition.sql` — adds `geo_zone` column to `site_registry` table, nullable, backfill handled in migration. Review before running on prod, the backfill takes ~4 min on the Amsterdam instance

### Other / Misc

- Bumped `golang.org/x/crypto` to v0.24.0 (CVE cleanup, see BLST-1192)
- Fixed a typo in the admin panel label "Detonation Equivelance" → "Detonation Equivalence". this has been wrong for 14 months. fourteen.
- Removed dead import of `libspatial` in `cmd/blastd/main.go` — it was pulled in for something Kenji was prototyping in Q1 and never removed. build time dropped by ~3s
- Updated `docs/arc_calc_internals.md` with the corrected formula for radial offset — the old doc was describing the buggy behavior as if it were intentional, which is extremely not great

---

## [2.6.0] - 2026-05-12

### Added
- Multi-site registry (initial release, BLST-1101)
- Site health heartbeat subsystem
- Geo-partitioned query routing (experimental, disabled by default)

### Changed
- Compliance engine refactored to plugin architecture (BLST-1089)
- QD arc calculator now supports bearing inputs as either degrees or radians (breaking: default changed to degrees)

### Fixed
- Memory leak in long-running `blastd` daemon under heavy registry churn (BLST-1144)

---

## [2.5.3] - 2026-03-29

### Fixed
- Regression in jurisdiction override handling introduced in 2.5.2
- `arc_geometry` panic on nil site reference (BLST-1132)

---

## [2.5.2] - 2026-03-14

### Fixed
- Compliance validator not loading custom rule sets from non-default config paths (BLST-1121)
- Build failure on arm64 due to missing atomic intrinsic — спасибо Ruslan за репорт

---

## [2.5.1] - 2026-02-20

### Fixed
- Hot patch for BLST-1118: registry deadlock under concurrent read/write at startup
- Updated build deps, nothing else

---

## [2.5.0] - 2026-01-31

### Added
- Initial compliance engine (BLST-1040, BLST-1041)
- QD arc calculator v1, bearing + standoff distance only
- Basic site registry (single-node)

<!-- TODO: go back and fill in 2.0–2.4 history, Katrien has the release notes somewhere -->

---

[2.6.1]: https://github.com/blastradius-os/blastradius-os/compare/v2.6.0...v2.6.1
[2.6.0]: https://github.com/blastradius-os/blastradius-os/compare/v2.5.3...v2.6.0
[2.5.3]: https://github.com/blastradius-os/blastradius-os/compare/v2.5.2...v2.5.3
[2.5.2]: https://github.com/blastradius-os/blastradius-os/compare/v2.5.1...v2.5.2
[2.5.1]: https://github.com/blastradius-os/blastradius-os/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/blastradius-os/blastradius-os/releases/tag/v2.5.0