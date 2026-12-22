# IBM SF Intel Brief — Edition 20

**Monday, December 21, 2026 · IBM South Florida · Territory 26**
Coverage window: **Dec 14 – Dec 21, 2026** (built Dec 21). All day counts are measured from Dec 21.

A weekly intelligence brief for the IBM South Florida team. It covers all **26 accounts** in the territory: what happened this week, how urgent each account is, which IBM plays fit, and who to call.

Edition 20 was built from Edition 19 (`../2026-12-14/`), which was left unchanged.

---

## Start here

Open `index.html` in this folder (the Edition 20 hub), or the repo-root `index.html` (the master hub, which now points here). Every page has the same top bar: Hub, Phase 1–4, then one page per seller.

| Page | What it is |
|---|---|
| `index.html` | Edition 20 hub. Links to all four phases and every seller page |
| `phase1.html` | **Phase 1 · Account Radar.** 26 account cards grouped by owner, with urgency tiers and owner and brand filters |
| `phase2.html` | **Phase 2 · Intel Brief.** One deep-dive page per account: SaaS and transaction plays, tech spend, competitors |
| `phase3.html` | **Phase 3 · My Accounts.** One panel per account with heat scores and "This Week's Move", grouped by owner |
| `phase4.html` | **Phase 4 · Named Contacts.** 195 named people across 23 accounts (re-checked in Sales Navigator Dec 21, first page of each search), grouped by account owner |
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

| Tier | Meaning | Edition 20 count |
|---|---|---|
| **Strike** | Act this week. A confirmed dated catalyst inside about 10 days | 0 |
| **Engage** | Active account with a live hook | 17 |
| **Standby** | Keep warm; wait for the next trigger | 9 (Pellera, Frontline, DMAB, ODP, ANSCO, Chico's, JM Family, Hexagon Minerals, Hexagon Federal) |

Edition 19 had 3 Strike / 14 Engage / 9 Standby. **HEICO, Lennar and Lennar Mortgage moved Strike to Engage:** their catalysts have passed (HEICO reported Q4 on Dec 15, Lennar on Dec 16). Nothing in the next 10 days is a confirmed catalyst that needs action this week, so there is no Strike. Investor-conference chats, dividend dates and analyst downgrades stay Engage.

---

## Dated events in the next 10 days (and just past)

| Date | Account | Event |
|---|---|---|
| Dec 22 (1 day) | RBI; Memorial | RBI ex-dividend (data sites only); Memorial bill first reading |
| Dec 23 (2 days) | Icahn | Unit-or-cash payout |
| Jan 1 (11 days) | Herc; NCLH; Bacardi | Leadership changes at Herc and NCLH; Bacardi markets move |

Just past: HEICO reported FQ4 on Dec 15; Lennar reported FQ4 on Dec 16; Moody's cut Icahn to B3 on Dec 15; Barclays cut MasTec to Equalweight on Dec 16; Kforce adopted a 10b5-1 buyback plan on Dec 14 (runs Dec 16 to Feb 10, 2027) and paid its dividend Dec 18. Later: Lennar lead-plaintiff deadline Jan 11, 2027 (21 days, allegations only), Memorial second hearing Jan 19 (29 days), Lennar Mortgage mediation Jan 27, 2027 (37 days).

---

## Phase 4 contacts

- **195 contacts**, each with a Sales Navigator lead link. **156 were re-found on page 1 on Dec 21** (160 on Dec 14); the rest are carried from earlier checks. **23 of 26 accounts** have contacts. **Octave Intelligence, Frontline Insurance and Data Management Brevard (DMAB)** have none.
- **Re-pulled live for Edition 20** (read-only, first page of each search, Director/VP/CXO). Since Dec 14: three CRM changes (Paula Settanni at Icahn, Tony Petcou at Pellera, Brad Boyd at Kforce), four TeamLink changes (Kiran Hegde, Chewy, 10 to 11; Darrin Nelson, Pellera, 327 to 326; Justin Martin, NCLH, 12 to 18; Philip Austin, JM Family, 24 to 23) and one title change (Rama Devagiri, Pellera, now Director - Strategic Alliances and Solutions). Nobody was added or removed. Contacts missing from page 1 are not confirmed departures.
- Tier chips and hooks were refreshed from Phase 1 (0 Strike / 16 Engage / 7 Standby on this page, which has 23 of 26 accounts).
- Named people appear **only in Phase 4**. Phases 1–3 use positions or account owners. Exceptions: Mark Wylie (Technology Sales Leader) as an owner page, the BSS specialist first names, and seller owner names.

---

## Notes on the data

- **Heat scores in Phase 3 use fixed bands (Critical 85-94 (red), Hot 75-84 (orange), Warm below 75 (blue)).** Competitive, Tech Spend Lens and Bets text carried from earlier editions is labelled so.
- Items carried over that were not re-checked are marked "carried" or "not re-verified".
- **Source conflicts are flagged on the cards, not resolved:** HEICO closing prices after the Dec 15 report; the Icahn CVR purchase size ($4.8B vs $4.2B); SGWS court approval; Octave platform launch date; and others carried from earlier editions.
- **Icahn:** bondholder-group and restructuring-counsel reports are for the seller only. Do not raise them with the customer.
- Some "Nov 17–23" wording remains on purpose (Citco hiring and one Hexagon AB item, carried).
- The seven seller pages keep Edition 19's layout and text units. Phase 1–3 text was mapped into them and day counts were recomputed from Dec 21 with `ed14-tools/ed20_sellers_*.py` and `ed20_fix_*.py`.
