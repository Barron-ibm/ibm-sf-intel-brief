# Edition 17 handoff (Tue Dec 1, 2026)

Edition 17 lives in `ibm-sf-intel-brief/newsletters/2026-12-01/`. It was built from Edition 16 (`../2026-11-23/`, read-only). Coverage window Nov 24 – Dec 1. All day counts are from Dec 1. Not committed, pushed or mirrored to `se-horizon/`.

## State
- Phases 1 to 3, the 7 seller pages, the edition `index.html` and the root hub `index.html` are built and checked.
- Tiers: **1 Strike (Chewy) / 16 Engage / 9 Standby.** Dycom is Engage; Icahn is Engage.
- **Phase 4 was refreshed from a live Sales Navigator pull on Dec 1** (193 contacts, 23 of 26 accounts; `live_pull_dec01/`). Page 1 only: 168 of the 190 carried contacts were re-found; the other 22 are carried from Nov 23 and are not re-verified. 3 new unscored contacts (Jose K., Jonathan Gough, Chadd Schwartz) show "New" in place of a score. Do not re-run `ed17_p4_refresh.py`.
- **Not done:** the live Sales Navigator pull for new contacts. It needs the user's approval and a debug Chrome on port 9222 logged in to Sales Navigator (the `account-intel-brief` skill, `contacts` mode). If run, put output in `live_pull_dec01/` and port it with a copy of `ed16_p4_refresh.py` (rename to `ed18` or `ed17_p4_refresh.py`). Do not touch the user's Sales Navigator tab beyond the pull.

## Next edition (Edition 18, about Dec 8)
1. Copy `2026-12-01` to `2026-12-08` and re-point the tools (`daycheck.py` T, `navcheck.py`, `classdiff.py`, `lib*.py`). The relabel script is `ed17_relabel.py`.
2. Rebuild Phase 1 first (one batch per ~3 accounts), then mirror to Phase 2 and 3, then the seller pages, then the front pages (`ed17_index.py` is the template), then Phase 4 (`ed17_p4.py`).
3. The user approves each batch ("go") before the next one starts. After each batch, summarise what changed, what was flagged and the checks run.

## Dates to carry into Edition 18 (re-check each, do not assume)
- Chewy Q3 Dec 9 (call 8:00 a.m. ET). If it has reported, move Chewy to Engage or Standby on the result.
- Icahn election deadline Dec 11; payout Dec 23.
- Octave Nasdaq London conference Dec 8.
- Kforce ex-dividend Dec 4; Truist conference Dec 11 and 14 (carried, not re-verified).
- MasTec $1.5B notes closing Dec 7; BK / RBI and Dycom fireside chats Dec 2.
- MISTRAS closing date not set (H.I.G.).
- Lennar earnings Dec 14–16 (not confirmed); HEICO earnings about Dec 17 (estimate); Lennar lead-plaintiff deadline Jan 11.
- CEO and CFO changes at Herc and NCLH on Jan 1.
- SGWS FTC order: sources conflict on court approval. Ask, do not assert.

## Standing rules
- Edit only under `ibm-sf-intel-brief/` and `ed14-tools/`. Never edit `se-horizon/`, `se-horizon-site/` or older editions.
- Product name is "IBM SF Intel Brief". Never write "SE Horizon".
- Named people only in Phase 4 (exceptions: Mark Wylie as an owner page; BSS specialist first names).
- Web research with the Tavily MCP only. No curl or scripts for web data.
- Re-derive every day count from the build date. Mark unverified carried items "carried, not re-verified". Flag source conflicts; do not pick one. Deal sizes use `$X–X/yr`, not "ARR".
- Tier classes: `cu-t5` = Strike, `cu-t4` = Engage, `cu-t3` = Standby. Strike = a confirmed dated catalyst inside about 10 days. Investor-conference chats and dividend dates stay Engage.
- Do not use `seller_build.py`, `seller_lib.py`, `ed14-tools/p4.py` or the `s15_*.py` scripts. Do not re-run `ed17_sellers_blocks.py`, `ed17_fix_mmb.py` or `ed16_p3_enrich_sellers.py`.

## Tool gotchas
- `daycheck.py` misses capitalised "(46 Days)" labels and ranges such as "21 to 23 days"; it also mis-reads January dates. Also scan case-insensitively with `[0-9]+ Days?\b`.
- `classdiff.py` takes seller names (`spencer shari ...`), not file paths. `daycheck.py` takes a file path. `navcheck.py` checks every page regardless of the argument.
- macOS `sed -i` fails here; use Python or `search_and_replace`.
- The Phase 2 (2101/2102) and Phase 3 (gap 49) div offsets are inherited and should stay the same.

## Intentional leftovers (do not "fix")
- Phase 1 to 3 and Mijee / BSS pages: "Nov 17–23 scan … not re-found in Nov 24 – Dec 1" (Citco hiring) and the Hexagon AB "carried from last week" line.
- "Edition 10 / 12 / 13 / 14" carried-from labels.
- "$12.24B last quarter" in Dycom body text (history). The current backlog is $12.911B.
- "carried from Nov 23" in Phase 4 section sub-lines (the 22 not re-found on page 1), and the Astek refinancing date (Nov 23).
