# Edition 16 handoff (Mon Nov 23, 2026)

**State: Edition 16 is built and checked. Nothing is committed, pushed or mirrored to `se-horizon/`.**
Folder: `ibm-sf-intel-brief/newsletters/2026-11-23/`. The root hub (`ibm-sf-intel-brief/index.html`) opens Edition 16; Edition 15 is first under Previous Editions.
Build log and checks: `BUILD_README.md`. Summary for readers: `README.md`.

## How Edition 16 was built (use the same method for Edition 17)
Edition 16 is Edition 15 copied and patched. The seven seller pages were first mapped (Phase 1-3 text swapped into the Edition 15 seller pages, then day counts and labels fixed) and then rebuilt from this week's Phase 1 facts: bullet lists, IBM Angle blocks, talk tracks, labels (see `BUILD_README.md`, step 6b). Scripts are in `ed14-tools/`:
- `ed16_relabel.py` (global relabel), `ed16_p1_b1.py` to `ed16_p1_b9.py` (Phase 1 cards), `ed16_p1_global.py`, `ed16_p2_global.py` (Phase 2 cover and Quick Plays; `lib3.mirror(k)` mirrors each Phase 1 card into Phase 2), `ed16_p3_run.py` + `ed16_p3_fix.py` (Phase 3), `ed16_p4.py` (Phase 4 tiers and counts).
- Sellers, step 2 (run after step 1): `ed16_spencer.py` (one-off), `ed16_sellers_rebuild.py EDITION_DIR [--write]` (reusable; run it with `2026-11-16` first as a self-test, it should report 0 differences apart from Chico's), `ed16_sellers_angles.py` (one-off, Edition 16 text). For Edition 17 the rebuild script is the reusable part; the angle and Spencer scripts need new text.
- Sellers, step 1: `ed16_sellers_map.py` (aligns Edition 15 vs 16 Phase 1-3 text units and swaps them into the seller pages), `ed16_sellers_days.py` (recomputes "(N days)"), `ed16_sellers_fix.py`, `ed16_sellers_fix2.py` (literal label replacements; these are specific to Edition 16 text and must be rewritten for Edition 17), `ed16_sellers_talk.py` (repairs the four talk-track elements so each account section holds exactly one, equal to Phase 1's "What to Say").
- Front pages: `ed16_index.py`.
- Checkers: `daycheck.py`, `navcheck.py`, `classdiff.py NAME...`, `skeldiff.py NAME [max]`.
- For Edition 17: copy this folder to `2026-11-30`, then re-point `lib.py`, `lib2.py`, `lib3.py`, `lib4.py`, `navcheck.py`, `daycheck.py`, `classdiff.py`, `skeldiff.py` to the new folder and date (T = Nov 30), and copy the `ed16_*.py` scripts to `ed17_*.py`. Do not use `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py` or the `s15_*.py` seller scripts (they point at paths that no longer exist).
- The seller-page mapper can double a talk track when a Phase 1 "What to Say" paragraph splits. After mapping, always run the talk-track check: every `c-opener-txt`, `pc-quote`, `p2-talk-track-text` and `p3-move-track` must equal the Phase 1 quote, one per account section, and `classdiff.py` must show no class-count changes.
- `daycheck.py` does not catch every wrong count. It missed "Oct 2, 45 days ago" and similar. Also run an independent scan of "Month D (N days)" and "N days ago" phrases against the edition date. Forward events read "(N days)"; past events read "N days ago" or "callable since ... (N days)".

## Rules that still apply
1. Edit only under `ibm-sf-intel-brief/` and `ed14-tools/`. Never edit `se-horizon/`, `se-horizon-site/` or any older edition folder. Edition 15 (`newsletters/2026-11-16/`) is read-only. Do not commit or push unless asked.
2. Product name is "IBM SF Intel Brief". Never write "SE Horizon".
3. Web research uses the Tavily MCP only.
4. Re-derive every day count from the edition date. Mark unverified carried items "carried, not re-verified". Flag source conflicts; do not pick one.
5. Named people appear only in Phase 4 (plus owner pages and BSS first names).
6. Do not add a Security brand or seller names to Phases 1-3.

## What is done
- 26 accounts: 1 Strike (Dycom), 16 Engage, 9 Standby. Phases 1-3 researched for Nov 17-23.
- Phase 4: 190 contacts (Edition 14 list, re-checked in Sales Navigator Nov 23, 4 removed), 23 of 26 accounts, tiers 1 / 15 / 7 on that page.
- Front pages, root hub and all 7 seller pages updated.
- Checked: `daycheck` 0; `navcheck` no missing files; stale-string scan clean; seller class counts identical to Edition 15; all 12 pages plus root hub opened in Chrome with no console errors.

## Dated events carried into Edition 17
- Nov 24: Dycom Q3 before the open (call 9:00 a.m. ET), H.I.G. MISTRAS vote, RBI $1B notes close (about). Check results and outcomes first; Dycom may move out of Strike and ANSCO follows its parent.
- Dec 2: RBI CEO and CFO fireside chat. Dec 8: Octave Nasdaq London conference. Dec 9: Chewy Q3 (company-confirmed, before market open). Dec 4: Kforce ex-dividend. Dec 11 and 14: Kforce at Truist conference.
- Dec 14-16: Lennar earnings (not confirmed; sources conflict). Jan 1: NCLH CFO change, Herc CEO change, Bacardi-Reyes market move at SGWS. Jan 11: Lennar lead-plaintiff deadline (class action, allegations only).
- Fri Nov 20 was a broad market selloff (S&P 500 down about 3.7%). Check whether Herc, MasTec, Dycom, NCLH and Icahn recovered before calling a drop "company news".

## What is open (deferred, nothing changed)
1. The 78 Phase 3 heat scores are still the Edition 14 scores. Competitive, Spend Lens and Bets text is carried from Edition 14.
2. Phase 4 contacts were re-checked on Nov 23 (first page of a Director/VP/CXO search per account only, no practitioner or data/AI keyword passes, no new people added; see step 6f).
3. Source conflicts flagged on cards: Lennar Mortgage breach count (61,295 vs 348,416), Pellera headcount (3,200 vs 1,648), DMAB identity and HQ, JM Family sales ($16B / $24.7B / $15.1B), Citco assets ($1.2T vs $840B), Hexagon Mining HQ and company type, H.I.G. portfolio size (100+ vs 153+), Lennar earnings date, SGWS headcount, Memorial / Nicklaus link.
4. Whether to promote Kforce, Lennar Mortgage or ANSCO to Strike.
5. BSS first names (Alyssa, Gavin, William, Rick, Kevin) appear outside Phase 4, which breaks the "named people only in Phase 4" rule. Other named people on hub and seller pages: the Burger King / RBI CEO and CFO references and Herc CEO, as in Edition 15.
6. Phase 2 Quick Plays table lists 8 of 26 accounts.
7. Inherited markup quirks, same as Edition 15: `phase2.html` has one extra `</div>` (2087/2088), `phase3.html` is 1844/1795, and `navcheck.py` lists the `#key` anchors on `phase2.html` as "missing" (they are anchors, not files).

## Audit fixes after the rebuild (step 6c)
Also run once: `ed16_thesis_fix.py` (wrong Phase 3 thesis for Lennar and Pellera on Hazem and BSS) and `ed16_hooks_fix.py` (6 rail hooks, 2 hero lines, 1 Play Caller line). Capitalised day labels such as "(46 Days)" are missed by `daycheck.py`; scan with a case-insensitive pattern. See `BUILD_README.md` step 6c.

## Phase 3 enrichment (step 6d, after the audit)
`ed14-tools/ed16_p3_enrich.py` (run once, refuses a second run) adds three blocks to every one of the 26 account panels in `phase3.html`, placed between the header and the heat cards:
- **What Changed This Week**: 2 to 4 rows tagged NEW / CARRIED / QUIET / CONTEXT.
- **Key Dates**: date tiles with a Confirmed / Estimate / Deadline / Past / Timing / None set chip. Day counts are computed from Nov 23 in the script, never typed.
- **Watch-outs** (placed above This Week's Move): rows tagged CONFLICT / DON'T SAY / NOT VERIFIED / ASK.
All text is taken from this edition's Phase 1 and Phase 2 cards; no new research. CSS is appended at the end of the main `<style>` block (`wc-`, `kd-`, `wo-` classes). The seller pages' embedded Phase 3 sections do not have these blocks yet.
Checks: `daycheck.py` 0; div imbalance unchanged at 49 (inherited); all 26 panels show the three blocks with no overflow; the only console message was the local `favicon.ico` 404.
Also in this step: `phase1.html` card headers were fixed so the long status line wraps in its own column (CSS only).

## Step 6e: Phase 3 blocks on the seller pages, plus a Sales Navigator account pull
- `ed14-tools/ed16_p3_enrich_sellers.py` (run once, refuses a second run) added What Changed / Key Dates / Watch-outs to every Phase 3 panel embedded in the 7 seller pages (Spencer 2, Shari 3, Michael 3, Hazem 3, Mijee 15, Mark 3, BSS 11 panels). It reuses the same data and renderers as `ed16_p3_enrich.py`, so the text matches `phase3.html`. CSS is appended before the first `</style>` in each page.
- Checks: `daycheck.py` 0 on all 7 pages; stale-string scan 0; panel counts confirmed in Chrome (no overflow, no console errors on Hazem, Mijee, BSS); Spencer, Shari, Michael and Mark checked by element counts and a Shari screenshot.
- Sales Navigator pull (read only, page 1, nothing saved or messaged): Account search, Region = Miami-Fort Lauderdale Area, 240K+ results, 25 shown. Saved to `live_pull_nov23/new_accounts_miami_ftl_nov23.csv` at the repo root. Not added to any newsletter page. The "Discover new accounts" feed was mostly IBM subsidiaries and non-US firms, so it was not used.
- Nothing committed or pushed.

## Step 6f: Phase 4 refresh (Nov 23)
- Live pull: Sales Navigator People search per account (Current company = carried SNav ID, Seniority = Director + VP + CXO), page 1, up to 25 leads, read-only. Raw output in `live_pull_nov23/raw/{key}_exec.json`; extractor `live_pull_nov23/p4_extract.js`; lead-page checks in `live_pull_nov23/verify_results.json`.
- `ed14-tools/ed16_p4_refresh.py` (run once with `--write`; it refuses a second run) updated `phase4.html` and the Phase 4 panels on all 7 seller pages: CRM tags (9 on Phase 4), TeamLink counts (10), 4 contacts removed (Jeff Greenfield, Maneesh Kapoor, Eric Duffek, Katie LaPiere), Ben Locke re-titled, one Best Entry reassigned, per-account counts, banner, caveat, tiles, hub tiles and README.
- Result: 194 -> 190 contacts. 168 appeared in live results; 21 of the 22 that did not were confirmed in role on their lead pages; Russ Armbrust (Hexagon Mining) is flagged "not re-verified" because his lead page rendered blank twice.
- Limits: one executive-level pass only (no practitioner pass, no data/AI keyword passes). Scores were not re-computed. About 13 to 21 people per account in the live top 25 are not on the page and were not scored. For the 22 contacts that did not appear on page 1, CRM/degree/TeamLink are still from Nov 10. Sales Navigator tags differ from the old ones in places (e.g. "In CRM" vs "Not in CRM"), so treat CRM tags as the live button text.
- Nothing committed or pushed.
