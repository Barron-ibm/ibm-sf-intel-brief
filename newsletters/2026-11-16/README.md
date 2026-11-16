# IBM SF Intel Brief — Edition 15

**Monday, November 16, 2026 · IBM South Florida · Territory 26**
Coverage window: **Nov 10 – Nov 16, 2026** (built Nov 16). All day counts are measured from Nov 16.

A weekly intelligence brief for the IBM South Florida team. It covers all **26 accounts** in the territory: what happened this week, how urgent each account is, which IBM plays fit, and who to call.

Edition 15 was built from Edition 14 (`../2026-11-09/`), which was left unchanged.

---

## Start here

Open `index.html` in this folder (the Edition 15 hub), or the repo-root `index.html` (the master hub, which now points here). Every page has the same top bar: Hub, Phase 1–4, then one page per seller and the BSS team.

| Page | What it is |
|---|---|
| `index.html` | Edition 15 hub. Links to all four phases and every seller page |
| `phase1.html` | **Phase 1 · Account Radar.** 26 account cards sorted by urgency tier, with owner and brand filters |
| `phase2.html` | **Phase 2 · Intel Brief.** One deep-dive page per account: SaaS and transaction plays, tech spend, competitors |
| `phase3.html` | **Phase 3 · My Accounts.** One panel per account with heat scores and "This Week's Move", grouped by owner |
| `phase4.html` | **Phase 4 · Named Contacts.** 212 named people across 25 accounts, grouped by account owner |
| `seller-spencer.html` | Spencer Fenelon: Burger King / RBI, H.I.G. Capital |
| `seller-shari.html` | Shari Zahed: Icahn, Herc, MasTec |
| `seller-michael.html` | Michael Sanchez: HEICO, Chewy, Memorial Healthcare System |
| `seller-hazem.html` | Hazem Marzouk and Srajan Dube: Lennar, Lennar Mortgage, Pellera |
| `seller-mijee.html` | Mijee Walker: the other 15 accounts |
| `seller-mark.html` | Mark Wylie (Technology Sales Leader): NCLH, SGWS, JM Family. Mijee Walker stays the account owner |
| `seller-bss.html` | BSS specialists: the 11 shared accounts, with a brand filter |
| `LOGOS/` | Account logos used by the pages |
| `BUILD_README.md` | Build log: what was done in each batch, checks run, open questions |

The pages are plain HTML and CSS. There is no build step and nothing to install. Open them in a browser. A few pages load IBM Plex fonts from Google Fonts and fall back to system fonts when offline.

---

## Urgency tiers

| Tier | Meaning | Edition 15 count |
|---|---|---|
| **Strike** | Act this week. A dated event or open window | 1 (Dycom) |
| **Engage** | Active account with a live hook | 16 |
| **Standby** | Keep warm; wait for the next trigger | 9 |

Tier labels match across Phases 1–4 and the seller pages. Icahn and Octave moved from Strike to Engage: Icahn's Q3 follow-up window has passed, and Octave reported on Nov 12. Dycom moved from Engage to Strike because its Q3 report is confirmed for Nov 24 (8 days).

---

## Dated events in the next 10 days

| Date | Account | Event |
|---|---|---|
| Nov 17 (1 day) | Kforce | J.P. Morgan investor conference |
| Nov 18 (2 days) | SeaWorld / United Parks | IAAPA Expo presentation |
| Nov 20 (4 days) | Lennar Mortgage | Customer credit-monitoring sign-up deadline |
| Nov 24 (8 days) | H.I.G. Capital | MISTRAS shareholder vote |
| Nov 24 (8 days) | Dycom | Q3 (FY27) results before the open; ANSCO shares the date through its parent |

---

## Phase 4 contacts

- **212 contacts**, each with a Sales Navigator lead link, and a role-fit score from 0 to 100.
- **25 of 26 accounts** have contacts. **Doral Medical & Behavioral (DMAB)** has no matching Sales Navigator company, so it shows one "Not publicly verified" card and no names.
- Contacts are Director, VP and CXO level, **pulled from Sales Navigator on Nov 10, 2026**.
- **All contacts are carried from Edition 14 and were not re-pulled or re-verified for Edition 15.** They are labelled "Carried from Edition 14, not re-verified". Confirm a person is still in role before reaching out.
- Only Shari Zahed's profile links were ever opened in Chrome to check them.
- Named people appear **only in Phase 4**. Phases 1–3 use positions or account owners. Two exceptions: Mark Wylie (Technology Sales Leader) as an owner page, and the BSS specialist first names on the BSS page and in "Work with" lines.

---

## Notes on the data

- **Heat scores in Phase 3 are unchanged from Edition 14** (all 78). There is no source for new scores. Play names, deal sizes and text were updated where Edition 14 text was stale.
- Items carried over from Edition 13 or 14 that were not re-checked are marked "carried from Edition 13/14" or "not re-verified" in the text. They are not new findings.
- **Octave Federal** is a subsidiary of Octave (formerly Hexagon US Federal), not of Hexagon AB.
- **Source conflicts are flagged on the cards:** Lennar's next earnings date (Dec 14, 15 or 16), Chewy's (Dec 3 or Dec 9), Icahn's Q3 loss ($225M or $220M), the Memorial / Nicklaus Children's link, the DMAB identity, and Frontline's insurance-exchange link.
- The Sales Navigator company IDs for Octave Health Group (19035589) and Frontline Management AS (133766) are closest matches only.
- The seller pages are rebuilt from Phases 1–4 with `ed14-tools/seller_build.py`. Edition 14's `seller-*.html` pages were not used as a source.
