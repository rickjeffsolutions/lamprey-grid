# GLFC SFTP Submission Protocol & Integration Notes

**Last updated:** 2026-03-18 (mostly — Renata added the Q4 2025 outage section, I haven't reviewed it yet)
**Owner:** @bram (me) / ask Renata if I'm on PTO

---

## Overview

This doc covers everything you need to know to not completely destroy a submission cycle when touching the GLFC integration layer. It's been through four rewrites and I still hate it. The federal SFTP endpoint is documented in approximately six places, all contradictory. This is the canonical truth as far as LampreyGrid is concerned.

If you're reading this because something is on fire: skip to the **Outage Timeline** section at the bottom.

---

## SFTP Connection Details

Host: `sftp.glfc-eradication.gov`
Port: 22 (they tried to move to 2222 in 2023, failed, see outage log)
Auth: RSA key, 4096-bit minimum. They rejected our first key because "it was generated on a Tuesday." I'm not making that up. See ticket #CR-2291.

Credentials and key paths live in `.env.production`. Do NOT commit those. (I know, I know. Yevgeny already did it once in a feature branch. We rotated everything. It was a whole thing.)

Staging endpoint: `sftp-staging.glfc-eradication.gov` — this has been broken since approximately October 2024. Just test against a local mock. The mock is in `tests/fixtures/glfc_mock_sftp.py`. It's rough but it works.

---

## Directory Structure on the Remote

```
/submissions/
  incoming/
    {DISTRICT_CODE}/
      {YEAR}/
        {SUBMISSION_ID}_{TIMESTAMP}.xml
  acknowledged/
  rejected/
    (they put a rejection_reason.txt here, sometimes, when they feel like it)
  pending_review/
    (this folder appeared in 2024 with zero documentation, nobody knows what it does)
```

The `pending_review/` folder is a mystery. We've emailed the GLFC technical contact (Jeff Spandel, jspandel@glfc.org — he's responsive about 60% of the time) three times asking what triggers a file landing there versus `acknowledged/`. No answer. Current hypothesis: it's for submissions that cross a volume threshold. Don't quote me on that. TODO: follow up after treatment season ends, approx. end of September.

---

## XML Schema Versioning History

This is the part that causes the most bugs. The schema has changed seven times since we first integrated. GLFC does not send announcements. You find out when submissions start rejecting.

### v1.0 — Original (2019–2021)
The OG schema. `<TreatmentEvent>` was the root element. Flat structure, no nesting. Everything was an attribute, nothing was a child node. Wild design choice. We don't support this anymore but the deserialization code still has a `legacy_v1` path that I am scared to remove.

```xml
<!-- example v1.0 (DO NOT USE) -->
<TreatmentEvent district="MH-04" date="2020-06-12" chemical="TFM" volume_L="4400" />
```

### v1.2 — "Namespaced Surprise" (2021)
They added XML namespaces without versioning the schema. Submissions started failing silently. I found out because a fishing cooperative in Sault Ste. Marie called us — not GLFC, us — to complain their reporting wasn't showing up in the federal portal. Lost about three weeks of submissions across two districts before we caught it. Not our finest hour.

Namespace added: `xmlns:glfc="http://schemas.glfc-eradication.gov/treatment/v1"`

### v2.0 — "The Restructure" (early 2022)
Major breaking change. `<TreatmentEvent>` got nested under `<SubmissionBatch>`. New required fields: `<OperatorLicenseRef>`, `<WatershedIdentifier>` (uses their internal codes, see `src/constants/watershed_codes.py` — don't use the EPA codes, they're different and GLFC will reject silently).

Also in v2.0: the `<ChemicalComposition>` element appeared. It's required but they accept an empty tag. I asked Jeff about this. He said "it's for future use." That was 2022. It is now 2026.

### v2.1 — "Date Format Wars" (mid 2022)
They changed the accepted date format from `YYYY-MM-DD` to `MM/DD/YYYY` and then back to `YYYY-MM-DD` within the same quarter. Our XML builder has a comment in it from this era that just says `// I give up`. That comment stays. It's load-bearing emotionally.

### v2.3 — Minor field additions (2023)
Added `<StreamflowEstimate>` (optional, thankfully) and `<CoordinateSystem>` (required, accepts exactly: `"NAD83"`, `"WGS84"`, `"IGRS"` — yes, the Iraqi Geospatial Reference System is an accepted value for Great Lakes submissions, nobody knows why).

Also: `<SubmissionVersion>` attribute on the batch root became required in v2.3. If it's missing they return an error code `ERR_BATCH_MALFORMED` which is the same code they use for like eight other problems. Super helpful.

### v2.4 — "The PDF Incident" (late 2023)
This is not technically a schema change but I'm documenting it here because it affected submissions. GLFC briefly required a PDF cover sheet attached alongside the XML. This lasted six weeks. The PDF spec was faxed to our contact email as a scanned image. I still have it. It's unreadable. We built a PDF generator anyway. Then they rescinded the requirement and pretended it never happened. The PDF generator is still in `src/legacy/cover_sheet_generator.py`. Do not delete it. The Wisconsin district coordinator specifically asked us to keep generating them "just in case."

### v3.0 — Current (2024–present)
The big one. Full schema rewrite. Migration guide: there isn't one. What exists is a 47-page Word document they emailed us that contradicts itself on pages 12 and 31.

Key changes:
- Root element renamed from `<SubmissionBatch>` to `<GlfcTreatmentBatch>`
- `<OperatorLicenseRef>` is now `<LicenseIdentifier>` (same data, different tag, classic)
- Date fields now use ISO 8601 with timezone offset required. They only actually check that the offset is present, not that it's correct. We send `+00:00` for everything. Don't tell anyone.
- New required block: `<FederalReviewMetadata>` — see schema file `src/schemas/glfc_v3.xsd`
- `<ChemicalComposition>` is still empty and still required. C'est la vie.

v3.0 went live February 2024 with zero advance notice. We found out on a Monday morning when the entire submission queue started returning `ERR_SCHEMA_MISMATCH`. Migration took Renata and me four days of around-the-clock work. I will not be doing that again. We now have schema version detection on ingest — see `src/parsers/schema_detector.py`.

---

## Schema Version Detection Logic

The detector checks (in order):
1. Root element name → if `<GlfcTreatmentBatch>`, it's v3.0+
2. Namespace presence → if missing, probably v1.0 or legacy
3. `<SubmissionVersion>` attribute value if present
4. Heuristic field presence (last resort, fragile, I know)

This is not elegant. It works. JIRA-8827 tracks a proper versioning overhaul that has been "in planning" since Q3 2024.

---

## Outage Timeline: Federal Endpoint During Treatment Season

Treatment season is roughly May–September. This is when outages hurt the most because submission windows are time-sensitive under 33 U.S.C. § 1268. Missing a window can mean permit complications for the fishing cooperatives. Every outage listed here happened during this window. Make of that what you will.

### June 14, 2022 — 11 hours
SFTP host went completely unreachable. No status page (they don't have one). Found out via a bounce on a submission. Emailed Jeff. Got an out-of-office. Called the main GLFC number and reached someone named Deborah who said she'd "look into it." Service resumed with no explanation. We had queued 34 submissions during the window; all sent successfully on resume. Queue logic held up fine, this is what it's for.

### July 3–4, 2022 — ~31 hours (holiday weekend)
This one hurt. Independence Day weekend, skeleton crew everywhere including apparently at GLFC infrastructure. The submission queue backed up to 89 entries. When the endpoint came back, we overwhelmed it with a bulk send and got rate-limited (no documented rate limit, we discovered it empirically — seems to be around 8 concurrent connections). Had to add the connection throttle in `src/clients/sftp_client.py`, the `MAX_CONCURRENT` constant set to 4. Conservative but safe.

### May 9, 2023 — 3 hours
Honestly pretty minor. Except it happened at 6am during a coordinated treatment event in Lake Huron and four operators were submitting in real time. The LampreyGrid queue held everything fine but the operators were panicking. Added better status messaging to the dashboard after this one. (#441)

### June 2023 — The Port 2222 Incident
Someone at GLFC decided to migrate the SFTP service to port 2222. They sent a notice. The notice went to an email list we were not on. The migration happened on a Thursday. We found out on Monday when we realized nothing had submitted over the weekend. Spent half a day convinced it was our bug. It was not our bug. They reverted to port 22 within a week after presumably getting many angry emails from everyone. This is the incident referenced in the connection details section above.

To be clear: they migrated to 2222, we missed it, they reverted, we missed the revert announcement too. We showed up on port 2222 for about three days after they reverted. Embarrassing. Moving on.

### August 17–18, 2023 — ~19 hours
Peak treatment season. SFTP was up but authentication was broken — keys were being rejected for all submitters simultaneously. This suggested something on their end (key store issue? rotation gone wrong?). Jeff confirmed the next day that there had been an "infrastructure event." No further details. Submissions queued and sent clean on recovery.

### September 1, 2023 — 6 hours
Labor Day weekend again. See July 2022. We now have a note in our on-call runbook: treat federal holiday weekends as elevated-risk periods.

### June 3–5, 2024 — 53 hours
The worst one so far. Also happened to coincide with the v3.0 schema migration fallout (see above — we had just migrated). The endpoint was up but returning a novel error: `ERR_INTERNAL_0x44`. No documentation for this code exists. We still don't fully understand what happened. Submissions that got `ERR_INTERNAL_0x44` needed to be manually resubmitted because the files landed in `rejected/` without rejection_reason.txt. We had to contact each district coordinator individually to confirm their submissions went through on the retry. Renata managed most of this communication. She deserves a raise.

Note: this is the outage that finally got us to implement the submission receipt verification loop in `src/jobs/verify_submitted.py`. It polls `acknowledged/` and matches submission IDs. Should have built this years ago.

### May 2025 — Two separate incidents, see Renata's notes below

---

*[Renata's notes, added 2025-11-04]*

Hi, Bram said to just add stuff here so here goes.

**May 7, 2025 — ~4 hours:** Endpoint was up, accepting connections, and returning success codes — but files were not appearing in `incoming/`. We only caught this because the verification loop Bram built after the 2024 incident raised alerts. Submissions appeared to go through but were silently dropped. GLFC confirmed a "filesystem replication issue" on their end. All affected submissions had to be resent. The client list is in `ops/may2025_resubmission_batch.csv` if anyone needs it.

This is the scariest kind of outage because everything looks fine. The endpoint lies to you.

**May 22, 2025 — ~8 hours:** Standard outage, host unreachable. Less scary. Queue handled it. Worth noting: this one started at 3am and our on-call alert woke up Pavel who was on his first ever on-call rotation. He handled it correctly (checked queue status, confirmed no data loss, went back to sleep). Good job Pavel.

---

## Retry / Queue Logic

Documented more fully in `docs/submission_queue.md` but quick summary here for context:

- Exponential backoff starting at 30 seconds, cap at 20 minutes
- Max retries: 12 (covers roughly 4 hours of continuous outage before we page someone)
- After max retries: submission goes to `HELD` state and ops gets an alert
- `HELD` submissions require manual release — we do not auto-retry held items because we need a human to verify the submission is still valid (treatment timestamps can become stale if the outage is long enough, and GLFC rejects submissions where the event timestamp is > 48 hours before submission)

The 48-hour rule is documented in their v2.0 schema notes. It's enforced inconsistently. We validate on our side anyway.

---

## Contact / Escalation

1. Jeff Spandel — jspandel@glfc.org — first contact for anything technical. Response time: anywhere from 20 minutes to never.
2. GLFC main line — +1 (906) 632-8801 — for emergencies. Ask for the IT duty officer during business hours. Outside business hours, good luck.
3. If a district's treatment window is genuinely about to close and submissions aren't going through: the district coordinator can submit manually via the GLFC web portal (it exists, it's bad, but it works). Document that this happened and follow up with a formal submission once the endpoint recovers. We have done this twice.

---

## TODO / Open Questions

- [ ] Figure out what `pending_review/` is (blocked since March 2025, nobody at GLFC will answer)
- [ ] Get on the GLFC change notification email list (supposedly exists, Jeff hasn't sent us the signup link despite being asked four times — #GLFC-11 in our tracker)
- [ ] Schema v3.1 was hinted at in a March 2026 GLFC quarterly call that Renata attended. No timeline. No details. Just "enhancements coming." We should probably add a schema version alert in the submission pipeline. TODO: ask Dmitri if the version detector can emit a warning on unknown schema versions
- [ ] The PDF generator in legacy/ — either formally deprecate it or quietly keep maintaining it. The Wisconsin situation is unresolved