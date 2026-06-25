# Changelog

All notable changes to LampreyGrid will be documented here.
Format loosely follows keepachangelog.com — loosely because I keep forgetting.

<!-- last touched 2026-06-25, v2.7.1 patch, see GH issue #814 and the GLFC submission fiasco from last Tuesday -->

---

## [2.7.1] - 2026-06-25

### Fixed

- **Trap tracking**: station coordinates were silently dropping the negative sign on longitudes west of the prime meridian. So. Every station in the Great Lakes basin. Fixed in `grid/trap_registry.go`. Honestly no idea how this passed QA in 2.7.0, Petra is going to lose her mind when she sees this
- **Lampricide scheduling**: cron window calculation was off by exactly one week for streams that cross DST boundaries — this has been lurking since the v2.4.x refactor. Added explicit UTC pinning in `scheduler/treatment_window.go`. TODO: write a real test for this, not just my janky shell script
- **GLFC submission pipeline**: XML serializer was emitting `<streamSegmentId>` nodes in the wrong order relative to `<treatmentDate>` — GLFC validator was rejecting the whole batch silently (!!!). No error in the logs, nothing. Just... gone. Fixed ordering in `glfc/submit.go`. Added a validation pass before we POST now. CR-2291
- Fixed a nil pointer dereference in `cmd/batch_import.go` when a trap record has no associated watershed. Should've been caught in #779 but wasn't
- `LarvaeCountRecord.Normalize()` was rounding to 2 decimal places instead of 4, breaking density comparisons against the USGS reference data. Quick fix but this affected like 6 months of reports — need to flag downstream consumers. ask Dmitri

### Changed

- Bumped minimum Go version to 1.22.3 (was 1.21, which had that scheduler memory thing)
- GLFC batch endpoint timeout raised from 30s to 90s — their staging server is slow as hell lately
- Trap status enum now includes `DECOMMISSIONED_PENDING_REVIEW` — JIRA-8827, requested by the field team in April

### Added

- Basic dry-run flag for `lamprey submit-glfc` so you can validate the payload without actually sending it (`--dry-run`). Should've been there from day one tbh
- Logging now includes the stream segment ID in every lampricide event line — makes grepping production logs much less miserable

### Notes

- v2.7.0 hotfix was supposed to cover the longitude thing. it did not. hence this
- ne pas déployer sur prod un vendredi (a note for myself, blocked since May 9, see ops calendar)

---

## [2.7.0] - 2026-05-30

### Added

- Full GLFC 2026 XML schema support — took longer than expected because the spec PDF has typos in it. three of them. confirmed with the GLFC portal team
- Multi-stream batch lampricide scheduling via `scheduler/batch.go`
- `TrapCluster` abstraction for grouping physically adjacent trap stations
- Watershed boundary import from NHD shapefile (experimental, `--feature=nhd-import`)

### Fixed

- Race condition in concurrent trap reads when the sync worker and API handler hit the same record. Added mutex in `grid/store.go`, line 334. TODO: look at whether we even need the sync worker anymore
- Date parsing was accepting `MM/DD/YY` formats from older import files and silently mangling century. Now strict ISO 8601 only, with a loud error

### Removed

- Dropped the old CSV export path (`/api/v1/export/csv`) — nobody's used it since 2024 based on the nginx logs. If someone complains, Fatima said it's fine

---

## [2.6.4] - 2026-03-11

### Fixed

- Hotfix: lampricide dosage unit conversion was using lbs/acre instead of kg/ha for stream segments flagged with metric units. This one hurt. #801
- Fixed broken auth token refresh in the GLFC submission client — tokens were expiring mid-batch and failing silently (same theme, different file)

---

## [2.6.3] - 2026-02-04

### Changed

- Scheduler now retries failed GLFC submits up to 3x with exponential backoff
- Bumped `golang.org/x/net` to address CVE-2025-something, see Dependabot PR #67

### Fixed

- Trap import CLI was ignoring the `--watershed` flag entirely. oops. fixed in `cmd/import.go`
- Occasional panic on startup when config file has trailing commas (not valid JSON, yes I know, someone on the field team is using Notepad)

---

## [2.6.2] - 2026-01-19

### Fixed

- Memory leak in the long-running stream monitor goroutine — it was allocating a new ticker every reconnect without stopping the old one. Running fine since the fix went out Jan 20, Petra confirmed
- `api/handlers/trap.go`: response was returning HTTP 200 with an error body on failed creates. changed to 422

---

## [2.6.0] - 2025-12-01

### Added

- Initial GLFC electronic submission support (beta) — see `glfc/` package
- Lampricide treatment scheduling engine, first version
- Trap grid map visualization endpoint (`/api/v1/map/traps`) returns GeoJSON
- Config validation on startup so you don't get cryptic panics 10 minutes into a long import

### Changed

- Overhauled trap_registry storage layer — SQLite for local dev, Postgres for prod. Migration script in `migrations/006_trap_registry.sql`
- Stream segment IDs now use COMID from NHDPlus instead of our internal sequential IDs. breaking change, migration required

---

## [2.5.x] - 2025 (various)

I stopped keeping detailed notes for 2.5 patches. There were a lot of them. Most were fixes to the old trap import pipeline that we've since replaced. The git log has the gory details.

---

## [2.0.0] - 2025-06-14

First versioned release after the rewrite. Original codebase was a Python script that Yannick wrote in 2019 that somehow became load-bearing. We don't talk about it.