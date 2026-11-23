# IBM SF Intel Brief — Edition 16

**Monday, November 23, 2026 · IBM South Florida · Territory 26**
Coverage window: **Nov 17 – Nov 23, 2026** (built Nov 23). All day counts are measured from Nov 23.

A weekly intelligence brief for the IBM South Florida team. It covers all **26 accounts** in the territory: what happened this week, how urgent each account is, which IBM plays fit, and who to call.

Edition 16 was built from Edition 15 (`../2026-11-16/`), which was left unchanged.

---

## Start here

Open `index.html` in this folder (the Edition 16 hub), or the repo-root `index.html` (the master hub, which now points here). Every page has the same top bar: Hub, Phase 1–4, then one page per seller.

| Page | What it is |
|---|---|
| `index.html` | Edition 16 hub. Links to all four phases and every seller page |
| `phase1.html` | **Phase 1 · Account Radar.** 26 account cards grouped by owner, with urgency tiers and owner and brand filters |
| `phase2.html` | **Phase 2 · Intel Brief.** One deep-dive page per account: SaaS and transaction plays, tech spend, competitors |
| `phase3.html` | **Phase 3 · My Accounts.** One panel per account with heat scores and "This Week's Move", grouped by owner |
| `phase4.html` | **Phase 4 · Named Contacts.** 190 named people across 23 accounts, grouped by account owner |
| `seller-spencer.html` | Spencer Fenelon: Burger King / RBI, H.I.G. Capital |
| `seller-shari.html` | Shari Zahed: Icahn, Herc, MasTec |
| `seller-michael.html` | Michael Sanchez: HEICO, Chewy, Memorial Healthcare System |
| `seller-hazem.html` | Hazem Marzouk and Srajan Dube: Lennar, Lennar Mortgage, Pellera |
| `seller-mijee.html` | Mijee Walker: the other 15 accounts |
| `seller-mark.html` | Mark Wylie (Technology Sales Leader): NCLH, SGWS, JM Family. Mijee Walker stays the account owner |
| `seller-bss.html` | BSS specialists: the 11 shared accounts, with a brand filter |
| `LOGOS/` | Account logos used by the pages |
| `BUILD_README.md` | Build log: what was done in each step, checks run |
| `NEXT_CHAT_README.md` | Handoff notes for the next edition |

The pages are plain HTML and CSS. There is no build step and nothing to install. Open them in a browser. A few pages load IBM Plex fonts from Google Fonts and fall back to system fonts when offline.

---

## Urgency tiers

| Tier | Meaning | Edition 16 count |
|---|---|---|
| **Strike** | Act this week. A dated event or open window | 1 (Dycom) |
| **Engage** | Active account with a live hook | 16 |
| **Standby** | Keep warm; wait for the next trigger | 9 |

The tier split is the same as Edition 15. Dycom stays the only Strike: its Q3 report is tomorrow, Nov 24 (1 day), and the stock fell 7.1% on Nov 20.

**Market backdrop:** Fri Nov 20 was a broad market selloff (S&P 500 down about 3.7%). Herc fell about 11.5%, MasTec 10% to 12% and Dycom 7.1% that day with no company-specific cause found. The cards say so; do not present those drops as company news.

---

## Dated events in the next 10 days (and just past)

| Date | Account | Event |
|---|---|---|
| Nov 24 (1 day) | Dycom | Q3 (FY27) results before the open, call 9:00 a.m. ET; ANSCO shares the date through its parent |
| Nov 24 (1 day) | H.I.G. Capital | MISTRAS shareholder vote |
| Nov 24 (1 day, about) | Burger King / RBI | $1B senior secured notes close (priced Nov 17) |
| Dec 2 (9 days) | Burger King / RBI | CEO and CFO fireside chat |

Just past: Kforce at J.P. Morgan (Nov 17), SeaWorld at IAAPA (Nov 18), the Lennar Mortgage credit-monitoring deadline (Nov 20). Next dated items after 10 days: Octave Nasdaq London conference Dec 8 (15 days), Chewy Q3 Dec 9 (16 days, company-confirmed), CEO and CFO changes at Herc and NCLH on Jan 1 (39 days). Lennar earnings (Dec 14–16) and the Lennar lead-plaintiff deadline (Jan 11, 49 days) are not company-confirmed or are allegations-only; the cards say so.

---

## Phase 4 contacts

- **190 contacts**, each with a Sales Navigator lead link, and a role-fit score from 0 to 100.
- **23 of 26 accounts** have contacts. **Octave Intelligence, Frontline Insurance and Data Management Brevard (DMAB)** have none; Sales Navigator matches for earlier editions were different companies.
- Contacts are Director, VP and CXO level and were **re-checked in Sales Navigator on Nov 23, 2026**. 168 appeared in the live first-page results (CRM status, connection degree and TeamLink refreshed); 21 more were confirmed in role on their lead pages; 1 (Russ Armbrust) could not be confirmed because his lead page did not load.
- **Four contacts were removed** because they have left the account: Jeff Greenfield (Chewy), Maneesh Kapoor (Pellera), Eric Duffek (Kforce), Katie LaPiere (Chico's). Ben Locke (Lennar) was re-titled to VP, Marketing & Inside Sales. **No people or accounts were added**, and only page 1 (up to 25 leads) of each search was read, so other current leaders may be missing. Confirm a person is still in role before reaching out.
- Named people appear **only in Phase 4**. Phases 1–3 use positions or account owners. Exceptions: Mark Wylie (Technology Sales Leader) as an owner page, and the BSS specialist first names on the BSS page and in "Work with" lines.

---

## Notes on the data

- **Heat scores in Phase 3 are unchanged from Edition 14** (all 78). There is no source for new scores. Competitive, Tech Spend Lens and Bets text is carried from Edition 14 and labelled so.
- Items carried over from earlier editions that were not re-checked are marked "carried" or "not re-verified" in the text. They are not new findings.
- **Octave Federal** is a subsidiary of Octave (formerly Hexagon US Federal), not of Hexagon AB.
- **Source conflicts are flagged on the cards:** Lennar Mortgage's breach count (61,295 vs 348,416), Pellera's headcount (3,200 vs 1,648), the DMAB identity and headquarters, JM Family's sales ($16B vs $24.7B vs $15.1B), Citco's assets ($1.2T vs $840B), Hexagon Mining's headquarters and company type, H.I.G.'s portfolio size ("100+" per its Nov 23 release; earlier editions said "153+"), Lennar's next earnings (Dec 14, 15 or 16), SGWS headcount, and the Memorial / Nicklaus Children's link.
- The seven seller pages keep Edition 15's layout and text units. Phase 1–3 text was mapped into them and day counts were recomputed from Nov 23 with `ed14-tools/ed16_sellers_*.py`.
