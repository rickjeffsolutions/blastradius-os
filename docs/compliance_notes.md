# BlastRadius OS — Compliance Reference Notes
## CFR 555 / IME 4th Ed / ATF 5400.7
### last updated: ~jan 2026, needs another pass before Q2 demo

---

> **NOTE TO SELF**: these are developer context notes, NOT legal advice. antes de usar esto en producción habla con Marcus primero. seriously.

---

## 27 CFR Part 555 — Commerce in Explosives

### Key sections we actually care about

**555.11** — Definitions. The one that matters most for the distance table logic. "Explosive materials" covers three categories: explosives, blasting agents, detonators. Our IME lookup has to handle all three differently. Currently we only handle the first two cleanly — see BLAST-114.

**555.109** — Table of Distances. THIS IS THE CORE OF EVERYTHING. The Inhabited Building Distance (IBD) calculations are in here. The formula isn't linear, it's based on NEW (Net Explosive Weight) and uses cube-root scaling. Important: donor/receptor pairing matters. We were doing this wrong until February — ask Yusuf about the v0.2 regression.

The columns in the federal table:
- Inhabited building distances (IBD)
- Public highway distances (HD)
- Separate magazine distances (SMD)

We interpolate between table rows using cube-root scaling (Hopkinson-Cranz). The spreadsheets that customers used to use were just doing linear interpolation between rows and that was technically non-compliant. That's the whole pitch.

```
IBD = k * W^(1/3)
```

where k = 70 for unbarricaded, 40 for barricaded. These constants show up everywhere in the codebase, don't change them without checking with someone who has read the actual CFR text recently. // TODO: expose these as named constants not magic numbers — BLAST-221

**555.206** — Storage. Magazine type matters for distance calculation. Type I through Type V have different barricading assumptions. The UI currently shows a dropdown but we don't actually validate the magazine type against the distance outputs yet. this is a bug, not a feature gap. BLAST-189.

**555.218** — Natural barricades. This is the annoying one. If there's a "natural barricade" (hill, dense woods, etc.) you can use barricaded distances even without a constructed barricade. We have a checkbox for this in the UI but I'm not sure we're doing anything with it in the calculation engine. check `src/engine/barricade_factor.ts` — fairly sure the natural_barricade flag is being ignored as of main. 파악해야 함.

---

## IME 4th Edition — Safety Library for Explosives Hazards

This is the industry bible. We had to buy three copies because Dmitri spilled coffee on two of them.

### Table 7 vs CFR 555.109

IME tables and federal tables give *different* numbers and are both legally valid in different contexts. Some state AHJs (Authorities Having Jurisdiction) require IME, some require CFR, some require whichever is MORE conservative. We need to support both and let the user specify. Current behavior: we default to CFR 555. This is probably fine for most users but Montana and Oregon both use IME as baseline — tracked in BLAST-97 which has been open since March 14.

IME uses "HD 1.0" through "HD 1.6" classifications for explosives. The mapping from UNID hazard class to IME HD class is in `src/data/hd_mappings.json`. That file was hand-transcribed from the book so... treat it with appropriate skepticism. Fatima spot-checked about 60% of it.

### Quantity-Distance (Q-D) Concepts

- **K factor**: varies by HD class. HD 1.1 uses K=40/70 (barricaded/unbarricaded). HD 1.3 uses different values entirely. Don't conflate them.
- **Fragment hazard**: IME adds fragment distance tables that CFR doesn't have in the same form. We're punting on this for v1.0. It's in the backlog. // honestly fragment modeling is a whole separate product

### Donor-Receptor Pairs

This is where the spreadsheet problem really shows up. You have N storage locations and each pair has potentially different distances. That's N^2 pairs. For a large quarry or mine site this gets insane fast. The whole reason BlastRadius exists.

Current engine: does pairwise calculation, uses the worst-case (unbarricaded) unless user specifies otherwise for a given pair. We should probably warn users when they have > 50 pairs because the UI table gets ugly. // c'est mon problème pour demain

---

## BATFE ATF Form 5400.7 — Annual Report

This is the one customers hate filling out. It asks for:
- Total quantity on hand (by type, in pounds)
- Number of transactions
- License/permit holder info

We're not trying to generate this form automatically in v1.0. But the data we collect *should* be sufficient to populate it if we want to do that later. The schema in `src/models/inventory.ts` was designed with 5400.7 fields in mind — see comments in that file.

One thing: the "explosive materials" definition for 5400.7 purposes is slightly different than for 555.11 purposes. ANFO is classified differently in different contexts. I think we handle this correctly but I haven't verified it carefully. // TODO: verify ANFO classification logic before demo to Redstone Arsenal contact — this HAS to be right

---

## State-Level Variations (partial, definitely incomplete)

| State | Notes |
|-------|-------|
| CA | CalOSHA Title 8 adds requirements on top of federal. We don't support CA-specific rules yet. |
| TX | Generally follows federal but Railroad Commission has jurisdiction for oil & gas sites. Weird edge case. |
| WV | Historically lenient, mines are major customers. Double-check any WV user assumptions. |
| MT | IME preferred by AHJ. See BLAST-97. |
| OR | Same as MT basically. |
| AK | Remote sites, transportation distance adds complexity we haven't modeled at all. |

This table is definitely not comprehensive. If a customer is in a state not listed here, tell them to verify with their local AHJ. We are not responsible for state-level compliance gaps — put that in the ToS somewhere, ask legal. (do we have legal? ask Priya)

---

## Open Questions / Known Gaps

- [ ] Natural barricade flag is possibly ignored — BLAST-189 or related
- [ ] IME vs CFR toggle — BLAST-97 (open since March 14, no owner)
- [ ] Fragment hazard modeling — punted to post-v1.0
- [ ] Form 5400.7 auto-generation — nice to have
- [ ] ANFO classification edge case — VERIFY BEFORE DEMO
- [ ] Magazine type validation against distance outputs — BLAST-189
- [ ] State-specific rules — CA and TX are the priority given customer pipeline

## Things That Are Correct (probably)

- Cube-root scaling implementation in `engine/qd_calc.ts` — checked against hand calculations, matches CFR table to within rounding
- HD class mappings for common commercial explosives (ANFO, emulsions, NG-based) — Fatima verified
- Barricaded vs unbarricaded k-factor switching — works, but natural barricade path may be broken (see above)

---

*дальше разберёмся — нужно сначала выпустить демо*