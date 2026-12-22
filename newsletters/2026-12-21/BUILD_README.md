# IBM SF Intel Brief — Edition 20 (Mon Dec 21, 2026) Build Notes

Territory 26 · IBM South Florida · **26 accounts** · Coverage window **Dec 14 → Dec 21, 2026**. All day counts are measured from **Dec 21**.
Source edition: `../2026-12-14/` (Edition 19, read-only). Runbook: `../../EDITION_BUILD_README.md`.
Not mirrored to `se-horizon/editions/`. Not committed or pushed.

## Status: COMPLETE (Dec 21), not committed

## Step status
| Step | What | Status |
|---|---|---|
| 0 | Copy `2026-12-14` -> `2026-12-21` | DONE |
| 1 | Relabel Edition 19 -> 20, Dec 14 -> Dec 21 (`ed14-tools/ed20_relabel.py`, `ed20_days.py`, `ed20_days2.py`); re-point `lib*.py`, `daycheck.py` (T = Dec 21), `navcheck.py`, `classdiff.py` | DONE |
| 2 | Phase 1 (`ed20_p1_*.py`, helper `ed20_lib.py`) | DONE |
| 3 | Phase 2 (`ed20_p2_*.py`) | DONE |
| 4 | Phase 3 (`ed20_p3_*.py`, heat scores) | DONE |
| 5 | Seller pages (7) | DONE (`ed20_sellers_map/talk/blocks/stale/days/days2/labels.py`, `ed20_fix_michael.py`, `ed20_fix_hazem_bss.py`, `ed20_fix_shari.py`, `ed20_fix_misc.py`, helpers `ed20_fixlib.py`/`ed20_fixlib2.py`) |
| 6 | Edition `index.html` + root hub | DONE (`ed20_index.py`) |
| 7 | Phase 4 live re-pull Dec 21 | DONE (`ed20_p4.py`, then `ed20_p4_refresh.py --write`) |
| 8 | Validation | DONE |

Read-only checkers safe to re-run: `ed20_sellers_orphans.py`, `ed20_sellers_carry.py`, `ed20_dayscan.py` (noisy), `ed20_dayscan2.py` (use this one).

## Tier state
**0 Strike / 17 Engage / 9 Standby.** Edition 19 had 3 / 14 / 9. HEICO, Lennar and Lennar Mortgage moved Strike to Engage because their catalysts have passed (reported Dec 15 and Dec 16). Standby: Pellera, Frontline, DMAB, ODP, ANSCO, Chico's, JM Family, Hexagon Minerals, Hexagon Federal.
Seller hero counts (Strike / Engage / Standby): BSS 0/6/5, Hazem 0/2/1, Shari 0/3/0, Mijee 0/7/8, Mark 0/2/1, Spencer 0/2/0, Michael 0/3/0.

## Key dates (from Dec 21)
RBI ex-dividend Dec 22 (1 day, data sites only). Memorial bill first reading Dec 22 (1 day). Icahn payout Dec 23 (2 days). Herc and NCLH leadership changes and Bacardi markets move Jan 1 (11 days). Lennar lead-plaintiff deadline Jan 11, 2027 (21 days). Memorial second hearing Jan 19 (29 days). Lennar Mortgage mediation Jan 27, 2027 (37 days).

## Research facts (Tavily MCP only)
- HEICO reported FQ4 on Dec 15. **Closing prices conflict between sources**; both are shown on the card.
- Lennar reported FQ4 on Dec 16. Class-action lead-plaintiff deadline Jan 11, 2027 (allegations only). Lennar Mortgage mediation Jan 27, 2027.
- Icahn: Moody's cut to B3 on Dec 15; payout Dec 23. **CVR purchase size conflicts ($4.8B vs $4.2B)**; flagged, not resolved.
- MasTec: Barclays cut to Equalweight on Dec 16.
- Kforce: 10b5-1 buyback plan adopted Dec 14 (Dec 16 to Feb 10, 2027); closed $49.07 on Dec 16; dividend paid Dec 18.
- Rep. Marie Paule Woodson is named in the Memorial card as the bill sponsor (public official in the source article). This is a judgement call; drop the name if you want the "named people only in Phase 4" rule applied strictly.

## Phase 4 live pull (Dec 21)
All 23 account searches pulled through the Chrome debug session (read-only, page 1 only, Director/VP/CXO) with `evaluate_script` and `live_pull_dec21/js/<key>.js`. Raw files in `live_pull_dec21/raw/<key>_exec.json`; `urls_all.json`, `diff.py` and `chk.py` in the same folder. JMF needed one retry because the page was mid-navigation.
- 195 contacts, **156 re-found** on page 1 (160 on Dec 14). 39 were not re-found: 25 were also absent on Dec 14, 14 were on Dec 14 page 1 but not Dec 21. All kept (page 1 only).
- Applied: 3 CRM changes (Paula Settanni, Icahn; Tony Petcou, Pellera; Brad Boyd, Kforce), 4 TeamLink changes (Kiran Hegde 10 to 11; Darrin Nelson 327 to 326; Justin Martin 12 to 18; Philip Austin 24 to 23), 1 title change (Rama Devagiri, Pellera). Nobody added or removed.
- Vikram Venneti (SGWS) and Chadd Schwartz were not re-found this week.
- Sub-lines read "Re-checked in Sales Navigator Dec 21, 2026" (23 on `phase4.html`; BSS 10, Hazem 3, Mark 3, Michael 3, Mijee 12, Shari 3, Spencer 2). Tiles read 0 / 16 / 7 on the Phase 4 page (23 of 26 accounts).

## Validation (step 8, DONE)
- `daycheck.py` 0 on all 12 edition pages plus the root `index.html`; `ed20_dayscan2.py` 0 hits (last 7 fixed: Octave "5.91%" 4 days to 11, NCLH "Jan 1" 18 Days to 11, Dycom UBS "Dec 2" 12 Days to 19).
- Phase 1: 26 cards, 0 `t5` / 17 `t4` / 9 `t3`. Phase 2 id count 37, Phase 3 id count 5 (same as Edition 19). Phase 4: 23 sections.
- `navcheck.py` passes; `classdiff.py` div balance 0 for all 7 sellers.
- No "SE Horizon" in the edition folder or root hub. "Edition 19" appears only in the root hub's Previous Editions row (intended).
- Weekday check of every "Mon/Tue … Mon DD" string is clean.
- Local server + Chrome: edition index, Phase 4, Michael's page and the root hub load with zero console messages; every link on both indexes returns 200.
