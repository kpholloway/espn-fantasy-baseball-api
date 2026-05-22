# Getting started

This page covers the base URLs, the baseball game code, authentication, and the
difference between current and historical seasons. If you can get one
authenticated `GET` to return JSON, the rest of the reference is just field
maps.

---

## Base URLs

ESPN migrated the Fantasy API's read host around **April 2024**. The current
host is `lm-api-reads.fantasy.espn.com`. The old `fantasy.espn.com` host still
answers for now and generally redirects, but new code should target the current
host. **✅ Verified** (current host in active use May 2026).

### Current season

```
https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/{SEASON}/segments/0/leagues/{LEAGUE_ID}
```

### Historical season

```
https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/leagueHistory/{LEAGUE_ID}?seasonId={SEASON}
```

Three behavioral differences worth knowing up front:

- The **current-season** URL returns a JSON **object**.
- The **historical** URL returns a JSON **array of length one** — you want
  element `[0]`. **📚 Community** (documented behavior; matches football).
- `leagueHistory` reliably serves seasons from **2018 onward**. Earlier seasons
  are inconsistent and predate parts of the v3 schema.

### Legacy host (deprecated)

```
https://fantasy.espn.com/apis/v3/games/flb/...
```

Still resolves as of this writing but should be treated as deprecated. If you
see old code or blog posts using it, swap the host.

---

## The game code: `flb`

ESPN routes each fantasy sport by a short code in the path. Baseball is `flb`
("fantasy league baseball"). For reference:

| Sport | Code |
|---|---|
| Football | `ffl` |
| **Baseball** | **`flb`** |
| Basketball | `fba` |
| Hockey | `fhl` |

**📚 Community.** The `espn-api` Python library takes the friendly sport name
`mlb` and maps it internally to the `flb` path segment.

Almost every football tutorial you find online hard-codes `ffl`. When adapting
football code for baseball, the game code is the **first** thing to change — and
changing it is not sufficient on its own, because the stat/slot/position
integer maps also differ (see [reference-tables.md](reference-tables.md)).

---

## Authentication

### Public leagues

No authentication. A plain `GET` works:

```bash
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456?view=mTeam'
```

If a league is public, you can read any of it without cookies.

### Private leagues

Private leagues require two cookies from a logged-in ESPN account that can see
the league:

| Cookie | Description |
|---|---|
| `espn_s2` | A long, URL-encoded session token. |
| `SWID` | An account GUID, **including the surrounding braces**: `{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}`. |

Send them as request cookies:

```bash
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456?view=mSettings' \
  -H 'Cookie: espn_s2=AEB...long...value; SWID={1A2B3C4D-5E6F-7A8B-9C0D-1E2F3A4B5C6D}'
```

In Python with `requests`:

```python
import requests

cookies = {"espn_s2": "AEB...long...value", "SWID": "{1A2B3C4D-...}"}
url = ("https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb"
       "/seasons/2026/segments/0/leagues/123456")
r = requests.get(url, params={"view": "mSettings"}, cookies=cookies)
data = r.json()
```

#### Finding your cookies

Log in to `fantasy.espn.com` in a browser, open DevTools → **Application**
(Chrome) or **Storage** (Firefox) → **Cookies** → `https://www.espn.com`, and
copy the `espn_s2` and `SWID` values.

#### Cookie handling notes

- **Treat `espn_s2` as a password.** Anyone holding it can act as your ESPN
  account. Never commit it, never paste it into a public issue, never put it in
  a client-side bundle.
- `espn_s2` is **URL-encoded**. If you store it somewhere that re-encodes it,
  you can end up double-encoded and get a `401`. Keep it verbatim.
- The cookies expire. A previously working request that suddenly returns `401`
  usually means you need fresh cookies, not that the endpoint changed.
- Using your own cookies to read your own league for personal use is normal
  practice in the community. Do not use them to access leagues you are not a
  member of.

---

## Request shape

Every request is an HTTP `GET`. You control the response with:

| Mechanism | Where it goes | Purpose |
|---|---|---|
| `view` | Query parameter (repeatable) | Selects which **blocks of data** appear in the response. See [views.md](views.md). |
| `scoringPeriodId` | Query parameter | Scopes day-level data (rosters, transactions, box scores). |
| `matchupPeriodId` | Query parameter | Scopes matchup-level data. |
| `x-fantasy-filter` | HTTP **header** (JSON string) | Filters, sorts, pages, and scopes rows — mostly for players and transactions. See [filters.md](filters.md). |

A representative "real" request:

```bash
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456?view=mRoster&view=mTeam&scoringPeriodId=58' \
  -H 'Cookie: espn_s2=...; SWID={...}'
```

### Headers

- `x-fantasy-filter` — optional; a JSON-encoded filter object (see
  [filters.md](filters.md)).
- A normal browser-like `User-Agent` and `Accept: application/json` are
  advisable. Requests with no headers usually still work, but a sane
  `User-Agent` reduces the chance of being treated as a bot.

### Time and period model

Baseball is a **daily** game, and this shapes the whole API:

- **`scoringPeriodId`** — one calendar day of the MLB season. Day 1 of the
  season is `scoringPeriodId` 1. Roster, box-score, and transaction data are all
  keyed by scoring period.
- **`matchupPeriodId`** — a head-to-head matchup, which spans a run of
  consecutive scoring periods (commonly a week). `mSettings` returns a
  `schedule_settings.matchupPeriods` map from each `matchupPeriodId` to its list
  of `scoringPeriodId`s. **✅ Verified.**
- **`seasonId`** — the year. Required as a query parameter on the
  `leagueHistory` (historical) URL; baked into the path on the current-season
  URL.

This is the single biggest structural difference from football, where a
"period" is a week. In baseball, "give me this week's transactions" means
iterating ~7 scoring periods — see [transactions.md](transactions.md).

---

## Your first four requests

A good way to learn a league's shape:

```bash
BASE='https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456'
AUTH='-H Cookie:espn_s2=...;SWID={...}'   # omit for public leagues

curl "$BASE"                       # league + members (no view)
curl "$BASE?view=mSettings"        # scoring categories, roster slots, rules
curl "$BASE?view=mTeam"            # teams, records, owners
curl "$BASE?view=mRoster"          # every roster, every player entry
```

From there, [views.md](views.md) tells you which view unlocks which data, and
[response-objects.md](response-objects.md) maps out the JSON you get back.
