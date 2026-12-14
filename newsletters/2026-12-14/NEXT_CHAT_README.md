# Edition 19 handoff (Mon Dec 14, 2026)

Edition 19 lives in `ibm-sf-intel-brief/newsletters/2026-12-14/`. It was built from Edition 18 (`../2026-12-08/`, read-only). Coverage window Dec 8 – Dec 14. All day counts are from Dec 14. Not committed.

## State
- Phases 1 to 4, the 7 seller pages, the edition `index.html` and the root hub `index.html` are built and checked.
- Tiers: **3 Strike (HEICO, Lennar, Lennar Mortgage) / 14 Engage / 9 Standby.** Chewy moved Strike to Engage because it reported Q3 on Dec 9 (shares up 28.1% to $26.36).
- **Phase 4 was re-pulled live on Dec 14** (read-only, first page of each search, Director/VP/CXO, all 23 accounts; `ed14-tools/ed19_p4.py` then `ed19_p4_refresh.py --write`; raw files in `live_pull_dec14/raw`, extractors in `live_pull_dec14/js`, diff by `live_pull_dec14/diff.py`). 195 contacts, 160 re-found (172 on Dec 8). Nobody added or removed.
- Phase 4 changes applied: Khalid Saleem (ODP) 3rd to 2nd degree and TeamLink 15 to 16; Darrin Nelson (Pellera) TeamLink 328 to 327; Aldo Panaro (HEICO) now shows 1 TeamLink; Anshul Tuteja (NCLH) now shows 2 TeamLink. Vikram Venneti (SGWS) shows as Fractional CTO, Multiple Global Clients in Sales Navigator; kept and flagged "confirm role before outreach".
- Not applied (page-1 only, so not confirmed): 17 contacts that were on the Dec 8 first page and are not on the Dec 14 one (e.g. Diane Cavuoto, Jose K., Aric Zhang, Jessica F., Tony Petcou, Bharathi Sampangi, Zahra Lakhani, Chadd Schwartz, Manoj Khabe, Jonathan Gough). About 79 people new to page 1 were not added (none are in the Edition 14 list). Tom Mitchell (Pellera, In CRM to Not in CRM) is not a listed contact, so nothing changed.

## Next edition (Edition 20, about Dec 21)
1. Copy `2026-12-14` to `2026-12-21` and re-point the tools (`daycheck.py` T, `navcheck.py`, `classdiff.py`, `lib*.py`). Model the relabel on `ed19_relabel.py`.
2. Rebuild Phase 1 first (one batch per ~3 accounts), then mirror to Phase 2 and 3, then the seller pages (`ed19_sellers_*.py`, `ed19_fix_*.py`), then the front pages (`ed19_index.py`), then Phase 4 (`ed19_p4.py`, `ed19_p4_refresh.py`, plus a new pull in `live_pull_dec21`).
3. The user approves each batch ("go") unless they say to keep going. Phase 4 live pull needs the user's approval and a debug Chrome on port 9222 logged in to Sales Navigator.

## Dates to carry into Edition 20 (re-check each, do not assume)
- HEICO Q4 Dec 15 after the close, call Dec 16 at 9:00 a.m. ET. Lennar and Lennar Mortgage Q4 Dec 16 after the close, call Dec 17 at 11:00 a.m. ET. After they report, move each to Engage or Standby on the result.
- Kforce dividend payable Dec 18. RBI ex-dividend Dec 22 ($0.65, data sites only). Memorial bill first reading Dec 22, second hearing Jan 19.
- Icahn payout Dec 23 (election deadline passed Dec 11; units closed $3.22 on Dec 11). Keep the approach gentle; never raise the unit price or the bondholder group.
- Herc dividend payable Dec 28 (record and ex-date Dec 14). CEO and CFO changes at Herc and NCLH on Jan 1.
- Lennar lead-plaintiff deadline Jan 11. Lennar Mortgage mediation Jan 27, 2027.
- MasTec: a bank cut its rating to Neutral Dec 10, shares fell 7.5% to $165.80; $1.5B notes closed Dec 7.
- Kforce at Truist Dec 11 and 14 is carried, not re-verified. Character.AI sale hearing Dec 14–15 is unconfirmed (social posts only).
- H.I.G.: MISTRAS closing date not set; Dec 7 Latin America sale report is single-source and unverified.
- SGWS FTC order: sources conflict on court approval. Ask, do not assert.

## Standing rules
- Edit only under `ibm-sf-intel-brief/` and `ed14-tools/`. Never edit `se-horizon/`, `se-horizon-site/` or older editions.
- Product name is "IBM SF Intel Brief". Never write "SE Horizon".
- Named people only in Phase 4 (exceptions: Mark Wylie as an owner page; BSS specialist first names; seller owner names).
- Web research with the Tavily MCP only. No curl or scripts for web data.
- Re-derive every day count from the build date. Mark unverified carried items "carried, not re-verified". Flag source conflicts; do not pick one. Deal sizes use `$X–X/yr`, not "ARR".
- Tier classes: `cu-t5`/`t5` = Strike, `cu-t4`/`t4` = Engage, `cu-t3`/`t3` = Standby. Strike = a confirmed dated catalyst inside about 10 days. Investor-conference chats, dividend dates and analyst downgrades stay Engage.
- Do not use `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py` or the `s15_*.py` scripts. Do not re-run `ed18_fix_mmb.py`, `ed16_p3_enrich_sellers.py`, `ed18_heat_fix.py` or `ed18_sellers_angles_check.py`.

## Tool gotchas
- `daycheck.py` misses capitalised "(46 Days)" labels and ranges; scan case-insensitively with `[0-9]+ [Dd]ays?\b`. `ed14-tools/ed19_dayscan.py` checks "Mon DD … (N days)" against the build date (it reports a few false positives: 2027 dates and cross-phrase matches).
- `classdiff.py` takes seller names, not file paths. `daycheck.py` takes a file path. `navcheck.py` checks every page.
- macOS `sed -i` needs `-i ''`; Python is safer. Never run parallel `search_and_replace` or `apply_diff` on one file. zsh chokes on a bare `=====` echo.
- The live pull: the page id changes if Chrome reconnects (call `list_pages`); if an extractor returns "wrong or empty page", re-navigate and re-run it (JM Family needed this).
- The Phase 2 and Phase 3 div offsets are inherited and should stay the same.

## Intentional leftovers (do not "fix")
- "Nov 17–23 scan … carried" (Citco hiring); Hexagon AB "carried from last week"; "Edition 10 / 12 / 13 / 14" carried-from labels.
- "$12.24B last quarter" in Dycom body text (history).
- Valid dated events with older-looking dates (Dec 8 SeaWorld close and London presentation, Dec 7, Dec 9, Dec 11 items).
- Contacts not re-found on page 1 are carried from earlier checks; page 1 only means absence is not departure.
