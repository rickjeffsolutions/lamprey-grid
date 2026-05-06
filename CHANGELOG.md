# CHANGELOG

All notable changes to LampreyGrid are documented here.

---

## [2.4.1] - 2026-04-22

- Fixed a race condition in the GLFC submission queue that was causing duplicate form 86-C filings under certain multi-basin configurations (#1337). This one was embarrassing.
- Corrected lampricide dosage unit display in the treatment event summary — it was showing kg/m³ where it should have been mg/L for TFM calculations. Data was fine, display only, but still (#1341).
- Minor fixes.

---

## [2.4.0] - 2026-03-03

- Added real-time missed treatment window alerting with configurable lead times per stream segment. You can now set different thresholds for tributary vs. mainstem sites, which several of you have been asking about since basically forever (#892).
- Overhauled the federal form auto-generation pipeline — the 8-710 and 8-711 templates were updated to match the revised USFWS spec from last fall. If you've been filing manually because the old outputs looked wrong, you can switch back now.
- Performance improvements.

---

## [2.3.2] - 2025-11-14

- Patched trap placement map renderer to correctly handle overlapping assessment zones near the St. Marys corridor. Pins were stacking in a way that made it impossible to click individual sites (#441).
- Barrier assessment records can now be soft-deleted instead of permanently removed. I probably should have done this from the start.
- Updated the GLFC regex validator for agency identifier codes — apparently some Canadian co-management partners use a slightly different format and the form submission was just silently dropping those records. Fixed.

---

## [2.3.0] - 2025-09-08

- Initial release of the regulatory submission dashboard. View pending, submitted, and rejected filings in one place with direct links to the relevant treatment events. This replaces the old "just check your email" workflow that I was never proud of.
- Added CSV export for annual lampricide usage summaries formatted to match what the GLFC actually wants in their end-of-season reports (#388). Tested against real submissions.
- Stream segment metadata now supports per-site sea lamprey wounding rate history going back to the 2010 baseline assessment. Import tool is rough but it works.
- Performance improvements.