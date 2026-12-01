# IBM SF Intel Brief — Edition 17 (Tue Dec 1, 2026) Build Notes

Territory 26 · IBM South Florida · **26 accounts** · Coverage window **Nov 24 → Dec 1, 2026**. All day counts are measured from **Dec 1**.
Source edition: `../2026-11-23/` (Edition 16, read-only). Runbook: `../../EDITION_BUILD_README.md`. Handoff for the next edition: `NEXT_CHAT_README.md`.
Not mirrored to `se-horizon/editions/`. Not committed or pushed.

## Status: BUILT AND CHECKED (Dec 1), Phase 4 refreshed from a live Sales Navigator pull
Tiers: **1 Strike (Chewy), 16 Engage, 9 Standby.** Chewy moved Engage to Strike (Q3 Dec 9, 8 days, company-confirmed). Dycom moved Strike to Engage (reported Nov 24). Icahn stays Engage (election deadline and dividend are dates, not a Strike catalyst).

## Step status
| Step | What | Status |
|---|---|---|
| 0 | Copy `2026-11-23` -> `2026-12-01` | DONE |
| 1 | Relabel Edition 16 -> 17, Nov 23 -> Dec 1 (`ed17_relabel.py`); re-point `daycheck.py` (T = Dec 1), `navcheck.py`, `classdiff.py` | DONE |
| 2 | Phase 1: 26 account cards in 9 batches (`ed17_p1_b1.py` to `ed17_p1_b9.py`) + `ed17_p1_global.py` (masthead, Market Pulse, edition line) | DONE |
| 3 | Phase 2: `lib3.mirror(k)` for all 26 accounts + `ed17_p2_global.py` (cover Top Plays, Quick Plays, tags) | DONE |
| 4 | Phase 3: `ed17_p3_lib.py` + `ed17_p3_b1.py` to `ed17_p3_b9.py` (panels, `ACCOUNTS` hooks, What Changed, Key Dates, Watch-outs) | DONE |
| 5 | Seller pages (7): `ed17_sellers_map.py` (495 units), `_days`, `_days2`, `_talk`, `_rebuild` (51 lists), `_angles` (6 blocks), `_labels`, `_blocks` (40 panels), then per-seller fixes `ed17_fix_spencer`, `_shari`, `_michael` (+`2`), `_hb` (Hazem and BSS Lennar / Pellera), `_mmb` (Mijee, Mark, BSS) | DONE |
| 6 | Edition `index.html` + root `index.html` (`ed17_index.py`): Edition 17 = Latest, Edition 16 first under Previous Editions | DONE |
| 7 | Phase 4: `ed17_p4.py` carried the 190 Edition 16 contacts and refreshed tier / hook / banner / tile counts (labelled "carried, not re-verified for Edition 17" until step 8 replaced the label on `phase4.html` and the 36 seller-page Phase 4 sub-lines) | DONE |
| 8 | Live Sales Navigator pull for new contacts: 23 of 23 accounts pulled to `live_pull_dec01/raw/`, applied with `ed14-tools/ed17_p4_refresh.py` (run once; do not re-run) | DONE |
| 9 | Validation (below) | See checks |

## Checks run (Dec 1)
- `daycheck.py`: 0 on `index`, Phases 1 to 4, Spencer, Hazem, Mijee, Mark, BSS and the root hub. Shari and Michael each show 1 flag ("Jan 1 (31 days)", "Dec 17 (16 days)"); both are correct from Dec 1, because `daycheck.py` mis-reads January and the `~` prefix. Independent scans for "Month D (N days)", "N days ago" and "N to M days" found nothing wrong; "Jan 1 (31 days)", "Jan 11 (41 days)" and "13 to 15 days" (Lennar earnings Dec 14–16) are correct.
- `classdiff.py` on all 7 seller pages against Edition 16: the only class changes are the intended tier changes (Chewy to Strike on Michael's page, Dycom to Engage on Mijee's) plus the new What Changed / Key Dates / Watch-outs blocks. Divs balance on every seller page.
- `navcheck.py`: no missing files; the correct tab is active on each page. The `#key` anchors on `phase2.html` and its extra nav labels are inherited from Edition 16.
- Div balance (open/close): Phase 1 1010/1010, Phase 2 2101/2102, Phase 3 2813/2764 (gap 49), Phase 4 1895/1895, `index.html` 143/143, root hub 160/160, Spencer 637/637, Shari 933/933, Michael 1008/1008, Hazem 998/998, Mijee 4274/4274, Mark 860/860, BSS 3350/3350. The Phase 2 and Phase 3 offsets are the same as Edition 16 (inherited).
- Stale strings: none of "Edition 16" (outside the archive row and the Phase 4 carried note), "Edition 15", "Nov 10–16", "Nov 16, 2026", "Dycom is Strike", "1 Strike · 6 Engage", "tomorrow, Nov 24", "SE Horizon" in any page. Intentional leftovers: "Nov 17–23" in the Citco hiring and Hexagon AB lines labelled "not re-found" or "carried"; "Edition 10/12/13/14" carried-from labels; "Nov 23, 2026" only in the Phase 4 carried labels and the Astek date (Nov 23, 8 days ago).
- Talk tracks: every seller-page talk track equals Phase 1's "What to Say" for that account.
- Chrome (re-run after the Dec 1 Phase 4 refresh; every page fetched with no broken links or images, no "SE Horizon", no console errors on any page; Phase 3 Chewy panel opened; local server, isolated tab; the user's Sales Navigator tab was not touched): the root hub, edition `index.html`, Phases 1 to 4 and all 7 seller pages loaded with no console errors or warnings (the only message was a missing `favicon.ico` on the local test server). Phase 1 shows 26 cards, tiers 1 / 16 / 9 (Chewy `t5`, Dycom `t4`). Phase 3 `ACCOUNTS` has 26 entries and 26 `PANELS`, Chewy the only Strike. Phase 4 shows 23 sections, 193 contacts (section counts match card counts; 11 sections "all re-found", 12 partial), tiles 1 / 15 / 7, Chewy the only Strike section. Seller-page card tiers: Spencer 0/2/0, Shari 0/3/0, Michael 1/2/0, Hazem 0/2/1, Mijee 0/7/8, Mark 0/2/1, BSS 0/6/5 (Strike/Engage/Standby).

## Decisions and flags
- Chewy is the only Strike. Dycom is Engage. Icahn is Engage.
- SGWS court approval: sources conflict. The text now says "sources conflict" and "ask where court approval stands"; the old "still waiting for a judge" and "Watch for the judge's approval" wording was removed.
- Dycom: "$12.24B last quarter" in body text is the prior backlog; the current figure is $12.911B. The BofA Sell rating (Nov 30) is single-source and labelled so.
- Phase 4: live pull Dec 1 (chrome-devtools MCP, debug Chrome on 9222, own tab, page 1 only, read-only). 168 of 190 carried contacts re-found; 3 TeamLink counts updated; no CRM or connection changes; nobody dropped; 3 new unscored contacts added (193 total; tiles unchanged at 1 / 15 / 7). Diff in `live_pull_dec01/DIFF_vs_nov23.md`. Octave Intelligence, Frontline Insurance and DMAB still have no contacts.
- Phase 3 heat scores, Competitive, Spend Lens and Bets text are carried from Edition 14 and labelled "carried".
- Source conflicts flagged on cards (not resolved): SGWS court approval, Octave platform launch (December 2026 vs early 2027), Lennar Mortgage breach count (61,295 vs 348,416), Pellera headcount (3,200 vs 1,648), DMAB identity and HQ, JM Family sales ($16B / $24.7B / $15.1B), Citco assets ($1.2T vs $840B), KnitWell HQ, Hexagon Mining HQ and type, Lennar earnings date (Dec 14 / 15 / 16), Memorial / Nicklaus link.

## Week's key facts used on the front pages
Dec 1: MasTec priced $1.5B notes (close Dec 7, 6 days) and speaks at UBS. Dec 2 (1 day): BK / RBI fireside chat; Dycom UBS chat. Dec 4 (3 days): Kforce ex-dividend. Dec 8 (7 days): Octave Nasdaq London conference. Dec 9 (8 days): Chewy Q3. Dec 11 (10 days): Icahn election deadline. Nov 24 (7 days ago): Dycom Q3, MISTRAS approval, RBI notes closed. Nov 30 (1 day ago): Citco October hedge fund report; Chewy closed $19.92. Jan 1 (31 days): CFO change at NCLH, CEO change at Herc.

## Seller-page notes
- Seller pages keep Edition 16's layout. Text units are mapped from Phase 1 to 3 and day counts recomputed from Dec 1. Do not re-run `ed17_sellers_blocks.py` or `ed17_fix_mmb.py` (the latter's Dycom thesis step would corrupt the page).
- An early thesis-replacement bug on Mijee pulled `detail-body` markup into the Dycom thesis and unbalanced the divs; it was repaired and the page balances (4267/4267).
- Not used: `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py`, the `s15_*.py` scripts, and `ed16_p3_enrich_sellers.py`.
