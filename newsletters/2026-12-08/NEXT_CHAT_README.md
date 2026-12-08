# Edition 18 handoff (Tue Dec 8, 2026)

Edition 18 lives in `ibm-sf-intel-brief/newsletters/2026-12-08/`. It was built from Edition 17 (`../2026-12-01/`, read-only). Coverage window Dec 1 – Dec 8. All day counts are from Dec 8. Not committed.

## State
- Phases 1 to 3, the 7 seller pages, the edition `index.html`, the root hub `index.html` and Phase 4 are built and checked.
- Heat cards use fixed bands (Critical 85-94 (red), Hot 75-84 (orange), Warm below 75 (blue)); 7 scores changed for Edition 18 (see BUILD_README "Heat fix").
- Tiers: **4 Strike (Chewy, HEICO, Lennar, Lennar Mortgage) / 13 Engage / 9 Standby.**
- **Phase 4 was re-pulled live on Dec 8** (read-only, first page of each search, Director/VP/CXO, all 23 accounts; `ed14-tools/ed18_p4_refresh.py`, raw files in `live_pull_dec08/raw`). 195 contacts, 172 re-found; 3 CRM and 11 TeamLink changes applied; 2 Chewy leads added unscored (Matt Osius, Karthik Narayan). Brent Yoder (Chewy) left page 1 but is kept (not a confirmed departure). Sub-lines say "Re-checked in Sales Navigator Dec 8, 2026".
- **Not done:** a live Sales Navigator pull. It needs the user's approval and a debug Chrome on port 9222 logged in to Sales Navigator (the `account-intel-brief` skill, `contacts` mode).

## Next edition (Edition 19, about Dec 15)
1. Copy `2026-12-08` to `2026-12-15` and re-point the tools (`daycheck.py` T, `navcheck.py`, `classdiff.py`, `lib*.py`). The relabel script is `ed18_relabel.py`.
2. Rebuild Phase 1 first (one batch per ~3 accounts), then mirror to Phase 2 and 3, then the seller pages (`ed18_sellers_*.py`, `ed18_fix_*.py`), then the front pages (`ed18_index.py`), then Phase 4 (`ed18_p4.py`).
3. The user approves each batch ("go") before the next one, unless they say to keep going.

## Dates to carry into Edition 19 (re-check each, do not assume)
- Chewy Q3 Dec 9 (call 8:00 a.m. ET). If it has reported, move Chewy to Engage or Standby on the result.
- Icahn election deadline Dec 11; payout Dec 23. Keep the approach gentle; never raise the unit price or the bondholder group.
- Herc dividend record date Dec 14 (ex-date conflicts).
- HEICO Q4 Dec 15 after the close, call Dec 16. Lennar and Lennar Mortgage Q4 Dec 16 after the close, call Dec 17.
- Kforce at Truist Dec 11 and 14 (carried, not re-verified).
- RBI ex-dividend Dec 22 (data sites only). Lennar lead-plaintiff deadline Jan 11. CEO and CFO changes at Herc and NCLH on Jan 1.
- H.I.G.: MISTRAS closing date not set; Dec 7 Latin America sale report is single-source and unverified.
- SGWS FTC order: sources conflict on court approval. Ask, do not assert.

## Standing rules
- Edit only under `ibm-sf-intel-brief/` and `ed14-tools/`. Never edit `se-horizon/`, `se-horizon-site/` or older editions.
- Product name is "IBM SF Intel Brief". Never write "SE Horizon".
- Named people only in Phase 4 (exceptions: Mark Wylie as an owner page; BSS specialist first names).
- Web research with the Tavily MCP only. No curl or scripts for web data.
- Re-derive every day count from the build date. Mark unverified carried items "carried, not re-verified". Flag source conflicts; do not pick one. Deal sizes use `$X–X/yr`, not "ARR".
- Tier classes: `cu-t5` = Strike, `cu-t4` = Engage, `cu-t3` = Standby. Strike = a confirmed dated catalyst inside about 10 days. Investor-conference chats and dividend dates stay Engage.
- Do not use `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py` or the `s15_*.py` scripts. Do not re-run `ed18_sellers_blocks.py`, `ed18_fix_mmb.py` or `ed16_p3_enrich_sellers.py`.

## Tool gotchas
- `daycheck.py` misses capitalised "(46 Days)" labels and ranges such as "21 to 23 days"; it also mis-reads January dates. Also scan case-insensitively with `[0-9]+ Days?\b`.
- `classdiff.py` takes seller names (`spencer shari ...`), not file paths. `daycheck.py` takes a file path. `navcheck.py` checks every page regardless of the argument.
- macOS `sed -i` fails here; use Python or `search_and_replace`.
- The Phase 2 (2101/2102) and Phase 3 (gap 49) div offsets are inherited and should stay the same.

## Intentional leftovers (do not "fix")
- Phase 1 to 3 and Mijee / BSS pages: "Nov 17–23 scan … carried" (Citco hiring) and the Hexagon AB "carried from last week" line.
- "Edition 10 / 12 / 13 / 14" carried-from labels.
- "$12.24B last quarter" in Dycom body text (history). The current backlog is $12.911B.
- The contacts not re-found on page 1 are carried from earlier checks; page 1 only means absence is not departure.
