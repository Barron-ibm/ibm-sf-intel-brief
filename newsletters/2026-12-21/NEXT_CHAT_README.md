# Edition 20 handoff (Mon Dec 21, 2026)

Edition 20 lives in `ibm-sf-intel-brief/newsletters/2026-12-21/`. It was built from Edition 19 (`../2026-12-14/`, read-only). Coverage window Dec 14 – Dec 21. All day counts are from Dec 21. Not committed.

## State
- Phases 1 to 4, the 7 seller pages, the edition `index.html` and the root hub `index.html` are built and checked (see `BUILD_README.md`).
- Tiers: **0 Strike / 17 Engage / 9 Standby.** HEICO, Lennar and Lennar Mortgage moved Strike to Engage because they reported (Dec 15, Dec 16).
- **Phase 4 was re-pulled live on Dec 21** (`ed14-tools/ed20_p4.py` then `ed20_p4_refresh.py --write`; raw in `live_pull_dec21/raw`, extractors in `live_pull_dec21/js`, diff `live_pull_dec21/diff.py`). 195 contacts, 156 re-found. Applied: 3 CRM, 4 TeamLink, 1 title change.
- Not applied (page-1 only): 39 contacts not re-found (25 also absent Dec 14, 14 dropped off page 1 since Dec 14). New names at page-1 edges were not added.

## Next edition (Edition 21, about Dec 28)
1. Copy `2026-12-21` to `2026-12-28` and re-point the tools (`daycheck.py` T, `navcheck.py`, `classdiff.py`, `lib*.py`). Model the relabel on `ed20_relabel.py` (plus `ed20_days.py`/`ed20_days2.py` for day counts).
2. Rebuild Phase 1 first, then mirror to Phase 2 and 3, then the seller pages (`ed20_sellers_*.py`, `ed20_fix_*.py` are the models), then the front pages (`ed20_index.py`), then Phase 4 (`ed20_p4.py`, `ed20_p4_refresh.py`, new pull in `live_pull_dec28`).
3. The user said to run to the end without per-batch approval ("go", "continue"). Phase 4 live pull needs a debug Chrome on port 9222 logged in to Sales Navigator.
4. Holiday week: expect little news. Use "no new news found Dec 21 – Dec 28" wording and keep tiers conservative.

## Dates to carry into Edition 21 (re-check each, do not assume)
- Dec 22: RBI ex-dividend (data sites only); Memorial bill first reading. Dec 23: Icahn payout (keep the approach gentle; never raise the unit price or the bondholder group).
- Jan 1: Herc and NCLH leadership changes; Bacardi markets move. After these, check whether the new CEO/CFO names are public.
- Lennar lead-plaintiff deadline Jan 11, 2027; Memorial second hearing Jan 19; Lennar Mortgage mediation Jan 27.
- Kforce buyback runs to Feb 10, 2027.
- Source conflicts to keep flagged: HEICO closing prices; Icahn CVR purchase size ($4.8B vs $4.2B); SGWS court approval.
- H.I.G.: Dec 7 Latin America sale report is single-source; sellers must not raise it. RBI $700M "Reclaim the Flame" (only $550M confirmed). Character.AI hearing unconfirmed.
- Open judgement call: Rep. Marie Paule Woodson is named in the Memorial card as bill sponsor. Decide whether to keep it under the "named people only in Phase 4" rule.

## Standing rules
- Edit only under `ibm-sf-intel-brief/` and `ed14-tools/` (plus a new `live_pull_*` folder). Never edit `se-horizon/`, `se-horizon-site/` or older editions.
- Product name is "IBM SF Intel Brief". Never write "SE Horizon".
- Named people only in Phase 4 (exceptions: Mark Wylie as an owner page; BSS specialist first names; seller owner names).
- Web research with the Tavily MCP only. No curl or scripts for web data.
- Re-derive every day count from the build date. Mark unverified carried items "carried, not re-verified". Flag source conflicts; do not pick one. Deal sizes use `$X–X/yr`, not "ARR".
- Tier classes: `cu-t5`/`t5` = Strike, `cu-t4`/`t4` = Engage, `cu-t3`/`t3` = Standby. Strike = a confirmed dated catalyst inside about 10 days. Investor-conference chats, dividend dates and analyst downgrades stay Engage.
- Do not use `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py` or the `s15_*.py` scripts. Do not re-run `ed18_fix_mmb.py`, `ed16_p3_enrich_sellers.py`, `ed18_heat_fix.py` or `ed18_sellers_angles_check.py`. Do not re-run any `ed20_*` build script when working on Edition 20 files.

## Tool gotchas
- `daycheck.py` misses capitalised "(46 Days)" labels and ranges; scan with `[0-9]+ [Dd]ays?\b` and run `ed14-tools/ed20_dayscan2.py` (checks each "(n days)" against the nearest preceding date; `ed20_dayscan.py` is noisy).
- `classdiff.py` takes seller names, not file paths. `daycheck.py` takes a file path. `navcheck.py` checks every page.
- macOS `sed -i` needs `-i ''`; Python is safer. Never run parallel `search_and_replace` or `apply_diff` on one file. zsh chokes on a bare `=====` echo.
- Live pull: page ids change if Chrome reconnects (call `list_pages`); if an extractor returns "wrong or empty page", re-navigate and re-run it (JM Family needed this).
- A background `python3 -m http.server` started from the tool may die between calls; restart it with `background: true` before opening Chrome.

## Intentional leftovers (do not "fix")
- "Nov 17–23 scan … carried" (Citco hiring); Hexagon AB "carried from last week"; "Edition 10 / 12 / 13 / 14" carried-from labels.
- "$12.24B last quarter" in Dycom body text (history).
- Valid dated events with older-looking dates (Dec 7, 8, 9, 10, 11 items, e.g. SeaWorld's Dec 8 close, the Dec 7 Folha report).
- "Strike catalyst has passed…" wording; "Back on page 1 of the Dec 8 search…" in the why-text of five unscored "New Dec 8" Phase 4 contacts.
- Contacts not re-found on page 1 are carried from earlier checks; absence from page 1 is not a departure.
