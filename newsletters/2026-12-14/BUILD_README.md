# IBM SF Intel Brief — Edition 19 (Mon Dec 14, 2026) Build Notes

Territory 26 · IBM South Florida · **26 accounts** · Coverage window **Dec 8 → Dec 14, 2026**. All day counts are measured from **Dec 14**.
Source edition: `../2026-12-08/` (Edition 18, read-only). Runbook: `../../EDITION_BUILD_README.md`.
Not mirrored to `se-horizon/editions/`. Not committed or pushed.

## Status: COMPLETE (Dec 14), not committed

## Step status
| Step | What | Status |
|---|---|---|
| 0 | Copy `2026-12-08` -> `2026-12-14` | DONE |
| 1 | Relabel Edition 18 -> 19, Dec 8 -> Dec 14 (`ed14-tools/ed19_relabel.py`); re-point `lib.py`, `lib2-4.py`, `daycheck.py` (T = Dec 14), `navcheck.py`, `classdiff.py` | DONE |
| 2 | Phase 1, 9 batches + global pass (`ed19_p1_b1..b9.py`, `ed19_p1_global.py`) | DONE |
| 3 | Phase 2 (`lib3.mirror(k)`, `ed19_p2_global.py`) | DONE |
| 4 | Phase 3 (`ed19_p3_b1..b9.py`, `ed19_p3_heat.py`, `ed19_p3_lib.py`) | DONE |
| 5 | Seller pages (7) | DONE (`ed19_sellers_*.py`, `ed19_fix_michael.py`, `ed19_fix_shari.py`, `ed19_fix_misc.py`, helpers `ed19_fixlib.py`/`ed19_fixlib2.py`) |
| 6 | Edition `index.html` + root hub | DONE (`ed19_index.py`; one extra Dycom day-count fix by hand) |
| 7 | Phase 4 live re-pull Dec 14 | DONE (`ed19_p4.py`, then `ed19_p4_refresh.py --write`) |
| 8 | Validation | DONE |

## Tier state
**3 Strike (HEICO, Lennar, Lennar Mortgage) / 14 Engage / 9 Standby.** Edition 18 had 4 / 13 / 9. Chewy moved Strike to Engage: Q3 reported Dec 9, shares +28.1% to $26.36, no dated catalyst in the next 10 days.
Michael: 1 Strike (HEICO) + 2 Engage (Chewy, Memorial). Spencer: 2 Engage. Shari: 3 Engage. Hazem: 2 Strike + 1 Standby. Mijee: 15 (7 Engage, 8 Standby). Mark: NCLH Engage, SGWS Engage, JMF Standby. BSS covers 11 accounts.

## Key dates (from Dec 14)
HEICO Q4 Tue Dec 15 after the close (1 day), call Wed Dec 16 9:00 a.m. ET (2 days). Lennar and Lennar Mortgage Q4 Wed Dec 16 after the close (2 days), call Thu Dec 17 11:00 a.m. ET (3 days). Kforce dividend payable Dec 18 (4 days). RBI ex-dividend Dec 22 (8 days). Memorial bill first reading Dec 22 (8 days), second hearing Jan 19 (36 days). Icahn payout Dec 23 (9 days). Herc record date Dec 14 (today), payable Dec 28 (14 days). Herc and NCLH leadership changes Jan 1 (18 days). Lennar lead-plaintiff deadline Jan 11 (28 days). Lennar Mortgage mediation Jan 27, 2027 (44 days).

## Notes
- **Phase 1:** research for Dec 8 – Dec 14 done with Tavily MCP only. Chewy's Q3 result, the MasTec rating cut (Dec 10, shares -7.5% to $165.80), and Icahn units ($3.22 on Dec 11) are the main new items. Truist conference (Dec 11 and 14, Kforce) is carried, not re-verified. Character.AI sale hearing Dec 14–15 is unconfirmed (social posts only).
- **Phase 2 and 3:** mirrored from Phase 1; `daycheck` 0. Div offsets inherited from Edition 17/18.
- **Seller pages:** `daycheck` 0 on all 7; `classdiff.py` div balance 0; Chewy converted to Engage everywhere (tier badge, card class, `cu-engage`, thesis, angle lines, p2/p3/p4 badges); Icahn, Herc and MasTec text refreshed in Shari's page; stale day counts fixed (`ed19_fix_misc.py`).
- **Front pages:** new alert, Live Signals (HEICO, Lennar/Mortgage, Chewy post-Q3, Icahn payout, MasTec rating cut, RBI ex-dividend), hero and tile counts 3 / 14 / 9. The root hub points to 2026-12-14 and lists Edition 18 first under Previous Editions. `se-horizon/` untouched.
- **Phase 4 live pull (Dec 14):** all 23 accounts via the Chrome debug session (read-only, page 1 only, Director/VP/CXO). Raw files in `live_pull_dec14/raw/`, extractors in `live_pull_dec14/js/`, diff in `live_pull_dec14/diff.py`. 195 contacts, 160 re-found (172 on Dec 8). Changes applied: 1 degree change (Khalid Saleem, ODP, 3rd to 2nd), 4 TeamLink changes (Saleem 15 to 16, Darrin Nelson 328 to 327, Aldo Panaro and Anshul Tuteja now show 1 and 2), 0 CRM changes. Vikram Venneti (SGWS) now shows Fractional CTO at Multiple Global Clients: kept, flagged "confirm role". 17 contacts left page 1 since Dec 8 and 18 were missing both weeks; all are kept (page 1 only). Nobody added. Sub-lines read "Re-checked in Sales Navigator Dec 14, 2026" (23 in phase4, 36 across the seller pages). Tiles read 3 / 13 / 7 on the Phase 4 page (23 of 26 accounts).
- **Validation (step 8, DONE):** `daycheck.py` 0 on all 12 pages plus the root index; Phase 1 has 26 cards (3 `t5` / 14 `t4` / 9 `t3`); Phase 2 and 3 id counts match Edition 18 (34 and 5); 23 Phase 4 sections; `navcheck.py` passes; `classdiff.py` 0; no "SE Horizon" or "Edition 18" text in the edition folder; weekday check of every "Mon/Tue … Mon DD" string clean (the one "Wed Jun 30" hit is Jun 30, 2027, a Wednesday); Chrome on a local server: edition index, Phase 4, Michael's page and the root hub load with no console errors (only a favicon 404); all 13 index links and all 11 other pages return 200.
- **Unverified / flagged:** H.I.G. Dec 7 Latin America sale report (single source, do not raise); RBI $700M "Reclaim the Flame" (only $550M confirmed); RBI ex-dividend Dec 22 (data sites); Kforce at Truist Dec 11/14 (carried); Character.AI hearing (social posts only); Icahn bondholder/restructuring-counsel reports (seller only).
- **Known gaps:** HEICO and Lennar report Dec 15 and 16; revisit their tier and heat scores after the results.
