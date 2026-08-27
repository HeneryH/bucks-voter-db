# Bucks County Voter Database — User Guide

This is a guide for people **using** the app day to day — canvassing
volunteers, precinct leaders, campaign staff. If you're setting the
system up, deploying it, or working on its code, see `README.md`
(setup/runbook) and `VOTER_SYSTEM_DESIGN_DOCUMENT.md` (architecture)
instead — this guide deliberately stays non-technical.

**Screenshots**: this guide is written with placeholders for
screenshots, to be filled in once this is on git. Each one references
a file under `docs/screenshots/` — drop the matching image in that
folder (same filename) and it'll show up in place automatically.

---

## Overview

This tool merges voter data from **two sources** (as of now) into one
unified view per voter:

- **The Full Voter Extract (FVE)** — the county's official voter roll:
  registration status, party, address, precinct/district assignments,
  and complete election participation history going back to 2007
  (which past elections someone voted in, and how).
- **MiB (Mail-in Ballot) data** — mail-in ballot history and current
  status for the current election cycle: whether someone applied for
  a mail-in ballot, and whether it's been sent, returned, or recorded
  as voted.

Combined, a single voter lookup answers both "how reliably has this
person voted historically" and "are they voting by mail this cycle" —
neither source alone tells you that.

The app is organized into **tabs**, each built around a different way
people actually use this data:

| I need to... | Use this tab |
|---|---|
| Look up one specific person | **Search Voters** |
| See everyone living at one address | **Search Household** |
| Work a whole precinct (precinct leader) | **Find by Precinct** |
| Walk a street door to door (canvassing) | **Walklist** |

![Overview](docs/screenshots/overview.png)

---

## Signing in

The app requires a login. On first visit you'll see a bare page with
a **Login** button — click it, sign in with your organization
credentials, and you're brought back in.

![Landing page](docs/screenshots/login.png)

Once signed in, your name/email and a **Logout** button appear in the
upper right of every page. Logout is a real, full logout — it ends
your session with the identity provider too, not just this app — so
clicking Login again afterward will genuinely ask for your credentials
rather than silently signing you back in.

---

## Understanding the voter indicators

These show up across every tab, so they're explained once here rather
than repeated per tab.

- **★ Turnout stars (1–5)** — how reliably this voter has participated
  in the elections they were actually eligible for, weighted toward
  more recent elections. More stars = more consistent voter. A voter
  with no usable election history shows a neutral middle score rather
  than 0, so an empty-looking star row isn't a bad sign by itself.
- **MiB badge (e.g. "MiB 67%")** — what share of this voter's most
  recent votes were cast by mail/absentee rather than in person.
  Color signals the tier: **blue** = strong mail voter, **purple** =
  some mail voting, **gray** = mostly/always in-person (or no mail
  history yet).
- **Active / Inactive badge** — the voter's current registration
  status with the county.
- **Party code** (e.g. `R`, `D`, `NF` for no affiliation) — as
  reported by the county.

![Voter indicators](docs/screenshots/indicators.png)

---

## Tab: Search Voters

**For:** looking up one specific person by name.

Enter a **First Name** and/or **Last Name** (at least one, 2+
letters) — **City**, **Township**, and **Precinct** are optional
filters to narrow a common name down. Township and Precinct are
type-ahead: start typing and pick from the suggestions that appear,
rather than needing to know the exact spelling or code.

Click any result to open that voter's full detail: address, district
assignments (school district, magisterial district, state house/
senate, etc.), complete election history, and mail-in ballot history.

![Search Voters](docs/screenshots/search-voters.png)

![Voter detail](docs/screenshots/voter-detail.png)

---

## Tab: Search Household

**For:** seeing everyone registered at one address — useful before a
visit, or when a name search turns up an address you want to explore
further.

Enter a **Street Name** (required) — **House Number** and **City**
narrow it down. Results are grouped per address/unit (an apartment
building shows one row per unit, not per building), showing the
party mix and voter count at a glance. Click a result to see everyone
registered there.

![Search Household](docs/screenshots/search-household.png)

---

## Tab: Find by Precinct

**For:** precinct leaders who need to work an entire precinct, not
just one person or address.

Type a precinct code or a municipality name — results update live as
you type, or click **Browse All** to see every precinct. Click a
precinct to see its full voter roster, paginated, with an **Export
CSV** button to download the whole list — useful for anything that
needs to happen outside the app (spreadsheets, mail merges, etc.).

![Find by Precinct](docs/screenshots/precinct.png)

---

## Tab: Walklist

**For:** canvassing volunteers walking a street door to door.

Enter a **Street** (required) — **City** and **Township** narrow it
down, same as Search Voters. If your street name matches more than
one real street (common — e.g. the same name exists in a different
town, or a street is split into "N" and "S" halves), you'll be shown
a short list to pick the right one before results load.

Results are ordered for walking, not alphabetically or by raw address
number: **odd house numbers first, ascending** (one side of the
street), then **even house numbers, descending** (the other side, on
the way back) — this keeps you walking one direction down a side
before crossing, instead of zig-zagging back and forth. Hit **Switch
Order** to reverse the walk and start from the other end of the
street instead.

**Include scores** checkbox: turns each voter's turnout star rating
on or off in the results. Leave it on normally — turn it off only if
you're working a long street and want the list to load noticeably
faster, since computing every voter's score is the slow part, not the
list itself.

**Saved Searches** (right-hand panel): save a street you walk
regularly for one-click access next time, instead of re-typing it.
Up to 5 are kept; saving a 6th quietly drops the oldest one off the
list. **Important:** saved searches live only in *this browser on
this computer* — they won't show up if you log in from a different
device, and there's currently no way to send a saved search to
another volunteer directly (they'd need to search it themselves).

![Walklist](docs/screenshots/walklist.png)

---

## Data freshness

Every page header shows **"Voter Database as of [date]"** and **"MiB
data as of [date]"**. These are the dates the county's own data
snapshots were current as of — not today's date, and not necessarily
the same date for both (the voter roll and the mail-ballot data are
refreshed on their own separate schedules).

![Header / data freshness](docs/screenshots/header.png)
