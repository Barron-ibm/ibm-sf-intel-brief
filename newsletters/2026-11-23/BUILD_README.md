# IBM SF Intel Brief — Edition 16 (Mon Nov 23, 2026) Build Notes

Territory 26 · IBM South Florida · **26 accounts** · Coverage window **Nov 17 → Nov 23, 2026**. All day counts are measured from **Nov 23**.
Source edition: `../2026-11-16/` (Edition 15, read-only). Runbook: `../../EDITION_BUILD_README.md`. Handoff for the next edition: `NEXT_CHAT_README.md`.
Not mirrored to `se-horizon/editions/`. Not committed or pushed.

## Status: BUILT AND CHECKED (Nov 23)
Tiers: 1 Strike (Dycom), 16 Engage, 9 Standby (same split as Edition 15).

## Step status
| Step | What | Status |
|---|---|---|
| 0 | Copy `2026-11-16` -> `2026-11-23` | DONE |
| 1 | Relabel Edition 15 -> 16, Nov 16 -> Nov 23 (`ed16_relabel.py`); re-point `lib*.py`, `navcheck.py`, `daycheck.py`, `classdiff.py`, `skeldiff.py` | DONE |
| 2 | Phase 1: 26 account cards in 9 batches (`ed16_p1_b1.py` to `ed16_p1_b9.py`) + global pass (`ed16_p1_global.py`: masthead, Market Pulse, edition line) | DONE |
| 3 | Phase 2: `lib3.mirror(k)` for all 26 accounts + `ed16_p2_global.py` (cover Top Plays, Quick Plays, tags) | DONE |
| 4 | Phase 3: `ed16_p3_run.py` (`p3run.run` for 26 keys, hiring overrides for 10) + `ed16_p3_fix.py` | DONE |
| 5 | Phase 4: `ed16_p4.py` (tier, hook, banner, tile counts), then `ed16_p4_refresh.py` (live Sales Navigator re-check Nov 23; 190 contacts) | DONE |
| 6 | Seller pages, step 1 (mapping): `ed16_sellers_map.py` (text-unit mapping from Phases 1-3), `ed16_sellers_days.py` (153 day counts), `ed16_sellers_fix.py`, `ed16_sellers_fix2.py` (about 70 labels), `ed16_sellers_talk.py` (one talk track per account section) | DONE |
| 6b | Seller pages, step 2 (rebuild from this week's Phase 1 facts): `ed16_spencer.py` (Spencer page, one-off: bullet order, stale 8-day / 153+ labels, Phase 3 rail hooks, thesis, This Week's Move), `ed16_sellers_rebuild.py` (all 7 pages: Phase 1 bullet lists and Phase 2 Business & Financial Signals lists rebuilt from the Phase 1 card, matched by text overlap; self-tested on Edition 15, 0 differences apart from Edition 15's own Chico's drift), `ed16_sellers_angles.py` + an inline Herc / MasTec patch (10 + 2 stale "IBM Angle" blocks rewritten from Phase 1's angle text) | DONE |
| 7 | Edition `index.html` + root `index.html` (`ed16_index.py`): Edition 16 = Latest, Edition 15 first under Previous Editions | DONE |
| 8 | Validation (below) | DONE |

## Checks run (Nov 23)
- `daycheck.py`: 0 flags on every page. An independent scan of "Month D (N days)" and "N days ago" phrases found 7 wrong counts on Phase 3 and the seller pages (SGWS "Oct 2, 45 days ago" -> 52, Chico's "Sep 22, 55 days ago" -> 62, NCLH "Oct 29, 18 days ago" -> 25, Spencer "MISTRAS vote (0 days)" -> 1 day, Mijee "Kforce J.P. Morgan (1 day)" -> past). All fixed. Remaining hits are "callable since Nov 15 (8 days)" and "posted Oct 10 (44 days)", which are correct.
- `navcheck.py`: no missing files. The `#key` anchors on `phase2.html` and its extra nav labels are the same as Edition 15 (inherited, not an error).
- Stale strings: no "Nov 10-16", "Nov 16, 2026", "Edition 15", "SE Horizon", "tomorrow, Nov 17" in any Edition 16 page. "Edition 14" remains only in the Phase 4 contact labels and two carried hooks (intended).
- `classdiff.py` on all 7 seller pages: class counts identical to Edition 15 (tiers are unchanged, so no intended differences); ids identical; divs balance.
- Talk tracks: every `c-opener-txt`, `pc-quote`, `p2-talk-track-text` and `p3-move-track` on the seller pages equals Phase 1's "What to Say" for that account.
- Div balance (open/close): `phase1.html` 1010/1010, `phase2.html` 2087/2088 (Edition 15: 2069/2070), `phase3.html` 1844/1795 (same as Edition 15), `phase4.html` 1904/1904. The one extra `</div>` in Phase 2 and the Phase 3 imbalance are inherited from Edition 15.
- Chrome: all 12 pages plus the root hub opened over a local server with no console errors or warnings (the only error was a missing `favicon.ico` on the local test server). Phase 1 shows 26 cards, tiers 1 / 16 / 9.

## Decisions and flags
- Fri Nov 20 was a broad market selloff (S&P 500 down about 3.7%). Stock drops at Herc, MasTec and Dycom are labelled as market-wide, not company news.
- Phase 4: Edition 14 contacts re-checked in Sales Navigator on Nov 23 (190 after 4 removals, 23 of 26 accounts). 168 matched live page-1 results, 21 confirmed on lead pages, 1 unverified (Russ Armbrust). No people or accounts added. Octave Intelligence, Frontline Insurance and DMAB still have no contacts.
- Phase 3 heat scores, Competitive, Spend Lens and Bets text are carried from Edition 14 and labelled "carried".
- Source conflicts flagged on cards (not resolved): Lennar Mortgage breach count (61,295 vs 348,416), Pellera headcount (3,200 vs 1,648), DMAB identity and HQ, JM Family sales ($16B / $24.7B / $15.1B), Citco assets ($1.2T vs $840B), Hexagon Mining HQ and type, H.I.G. portfolio size (100+ vs 153+), Lennar earnings date (Dec 14 / 15 / 16), SGWS headcount, Memorial / Nicklaus link.

## Week's key facts used on the front pages
Nov 24 (1 day): Dycom Q3, H.I.G. MISTRAS vote, RBI $1B notes close. Dec 2 (9 days): RBI fireside chat. Dec 8 (15 days): Octave Nasdaq London conference. Dec 9 (16 days): Chewy Q3. Jan 1 (39 days): CFO change at NCLH and CEO change at Herc. MasTec bought Murphy Corporation (about $1.25B cash, Nov 20). Citco SOC 1 and SOC 2 (Nov 18). AM Best negative outlook on a JM Family insurer (Nov 20).

## Seller-page rebuild checks (added after step 6b)
- Every seller-page `meta`, `What to Say` and `How to Sell` text unit equals the Phase 1 card (0 missing out of all 26 accounts).
- Every seller-page "IBM Angle" block was compared with its Phase 1 angle. Seven were still the Edition 15 wording and were rewritten (Burger King, Icahn, Chewy, Lennar, Pellera, SeaWorld, SGWS), plus Herc and MasTec, which had drifted. H.I.G. was fixed in `ed16_spencer.py`.
- Spencer: Phase 1 and Phase 2 bullet order now follows Phase 1; the Door Opener quote and "Hiring signals" label are no longer inside the wrong bullets; the missing "New this week" bullets (BK $1B notes and Dec 2 chat; H.I.G. MISTRAS summary and Astek) are back; "8-Day Window" labels are now "Vote Tomorrow / 1 Day".
- H.I.G. size: seller pages now say 100+ (H.I.G. Nov 23 release) with a note that earlier editions said 153+. The three "153" mentions that remain on Spencer's page are intentional source-conflict notes.
- Still carried from Edition 14 and labelled so: Competitive, Tech Spend Lens, Bets, Phase 3 heat scores. The Phase 3 H.I.G. heat card still says "150+ owned companies (count not re-verified)" because Phase 3 itself still says that.
- Checks run after the rebuild: `classdiff` (no class-count changes on any seller page), `daycheck` 0, independent day scan 0 flags, div balance equal on all 7 pages, talk-track equality 0 mismatches, stale-string grep clean, all 7 pages opened in Chrome with every phase tab shown and an empty console.

## Seller-page audit fixes (step 6c, after the rebuild)
The first rebuild still left problems that `classdiff` could not see. A second audit found and fixed them:
- `ed16_thesis_fix.py` (run once): Hazem's and BSS's Phase 3 `p3-dp-thesis` for Lennar and Pellera held a pasted bullet or quote. 4 blocks replaced with the Phase 3 thesis. Check: `/tmp/ed16_thesis.py` reports 0 mismatches.
- Day labels in capitalised form, e.g. "(46 Days)" and "- 46 Days", were missed by `daycheck.py` and the first scans. Fixed inline: NCLH CFO Jan 1 -> 39 days (Mijee, BSS), Dycom Q3 Nov 24 -> 1 Day (Mijee), Kforce J.P. Morgan Nov 17 -> "6 days ago" (Mijee), Herc CEO change Jan 1 -> 39 days (Shari, 2 places). Always scan with a case-insensitive pattern such as `[0-9]+ Days?\b`.
- `ed16_hooks_fix.py` (run once): 6 stale Phase 3 rail hooks (Chewy, Memorial, Lennar Mortgage, Pellera, JM Family, Octave Federal), 2 hero priority lines on Michael's page (Chewy, Memorial) and the Chewy "If You Wait" line (report date confirmed Dec 9). Hooks come from `PANELS` and the `hook:` lines in `phase3.html`.
- Reviewed and left as is: hooks for Chico's FAS, ODP, Hexagon Mining and Data Management Brevard. Phase 1 changed only the wording or day counts for them, and the hooks are still the live hook.
- Final checks (Nov 23): `daycheck` 0; `classdiff` no changes on all 7 pages; divs balance on all 7 seller pages; stale-string grep clean; `/tmp/ed16_unitcheck.py` 0 missing; thesis check 0 mismatches; all 7 seller pages load in Chrome with the expected card, Phase 2 page, rail hook and thesis counts. The only console message was a missing `favicon.ico` on the local test server. The remaining "Days" hits are correct ("21 to 23 days" earnings window, "49 days" lead-plaintiff deadline, "15 days" Octave London conference).

## Phase 3 enrichment (step 6d, after the audit)
`ed14-tools/ed16_p3_enrich.py` (run once, refuses a second run) adds three blocks to every one of the 26 account panels in `phase3.html`, placed between the header and the heat cards:
- **What Changed This Week**: 2 to 4 rows tagged NEW / CARRIED / QUIET / CONTEXT.
- **Key Dates**: date tiles with a Confirmed / Estimate / Deadline / Past / Timing / None set chip. Day counts are computed from Nov 23 in the script, never typed.
- **Watch-outs** (placed above This Week's Move): rows tagged CONFLICT / DON'T SAY / NOT VERIFIED / ASK.
All text is taken from this edition's Phase 1 and Phase 2 cards; no new research. CSS is appended at the end of the main `<style>` block (`wc-`, `kd-`, `wo-` classes). The seller pages' embedded Phase 3 sections do not have these blocks yet.
Checks: `daycheck.py` 0; div imbalance unchanged at 49 (inherited); all 26 panels show the three blocks with no overflow; the only console message was the local `favicon.ico` 404.
Also in this step: `phase1.html` card headers were fixed so the long status line wraps in its own column (CSS only).
