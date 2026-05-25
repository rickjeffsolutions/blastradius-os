# CHANGELOG

All notable changes to BlastRadius OS will be noted here. Dates are when I actually pushed the release, not when I thought I would.

---

## [2.4.1] - 2026-05-08

- Hotfix for QD arc rendering bug that was clipping inhibited magazine exclusion zones at site boundaries — only showed up if you had more than one Class II magazine past the 1250ft threshold (#1337)
- Fixed license renewal reminder windows not accounting for ATF Form 5400.29 multi-site edge cases when facilities share a single FEL
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Reworked the quantity-distance compliance engine to handle sympathetic detonation overlaps across adjacent magazines; the old logic was just wrong for certain K-factor configurations and I'm honestly surprised nobody filed a bug sooner (#892)
- IME siting diagram export now generates proper dimensioned arcs for both inhabited building distance and public traffic route calculations in a single pass — no more running the report twice
- Added bulk import for parcel geometry via GeoJSON; DXF support is still on the roadmap but at least you're not hand-entering coordinates anymore
- Performance improvements

---

## [2.3.2] - 2026-02-01

- Patched occupancy classification lookup that was silently falling back to Type 2 construction defaults for any building flagged as temporary (#441)
- Storage location delta reporting now correctly diffs against the prior quarter's submitted inventory rather than the calendar year baseline — this was causing inspectors to see phantom discrepancies on the printed summary

---

## [2.2.0] - 2025-09-14

- Initial multi-site license tracking dashboard; you can now see renewal windows across all your operations in one view instead of juggling a spreadsheet alongside the app
- BATFE annual report prefill pulls directly from your current magazine inventory and rounds down per 27 CFR 555.205 like it's supposed to
- Minimum separation distance calculations now respect topographic shielding coefficients from uploaded site survey data — flat-earth mode is still the default if you don't have a survey on file
- Various UI tweaks and minor fixes throughout the siting diagram editor