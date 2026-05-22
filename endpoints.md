# Endpoints

The Fantasy Baseball API is small. Most of what you'll ever do is one endpoint —
the **league endpoint** — varied by the `view` parameter. A handful of auxiliary
endpoints cover the global player universe, news, and the pro (MLB) schedule.

All paths below assume the current read host:

```
https://lm-api-reads.fantasy.espn.com
```

Notation: `{SEASON}` is a year, `{LEAGUE_ID}` a league ID, `{PLAYER_ID}` an
ESPN player ID, `{SCORING_PERIOD}` a day-of-season integer.

---

## 1. League endpoint (primary) — ✅ Verified

```
GET /apis/v3/games/flb/seasons/{SEASON}/segments/0/leagues/{LEAGUE_ID}
```

The workhorse. Returns one league object; the `view` parameter(s) decide which
data blocks are populated. Historical seasons use the `leagueHistory` form (see
[getting-started.md](getting-started.md)).

| Query parameter | Type | Notes |
|---|---|---|
| `view` | string, repeatable | Selects data blocks. See [views.md](views.md). |
| `scoringPeriodId` | int | Scopes day-level data (rosters, box scores, transactions). |
| `matchupPeriodId` | int | Scopes matchup-level data. |

Plus the `x-fantasy-filter` header for row-level filtering ([filters.md](filters.md)).

Common view combinations:

| Goal | Request |
|---|---|
| League settings & rules | `?view=mSettings` |
| Teams, records, owners | `?view=mTeam` |
| All rosters | `?view=mRoster` |
| Standings | `?view=mStandings` *(or `mTeam`)* |
| A week's matchups & scores | `?view=mMatchup&view=mMatchupScore&scoringPeriodId={SCORING_PERIOD}` |
| Box scores | `?view=mScoreboard&view=mMatchupScore&scoringPeriodId={SCORING_PERIOD}` |
| Free agents / player universe | `?view=kona_player_info` + filter header |
| Draft results | `?view=mDraftDetail` |
| Transaction log (one day) | `?view=mTransactions2&scoringPeriodId={SCORING_PERIOD}` |

> Requesting two views at once can return a **different** payload than
> concatenating the two single-view responses. When a field you expect is
> missing, try the view alone, then in combination. **📚 Community.**

---

## 2. League communication / activity — ✅ Verified (path)

```
GET /apis/v3/games/flb/seasons/{SEASON}/segments/0/leagues/{LEAGUE_ID}/communication/?view=kona_league_communication
```

Note the extra `/communication/` path segment. Returns a `topics` array — the
message-board-style activity feed (adds, drops, trades). Driven by an
`x-fantasy-filter` header on `topics` (see [filters.md](filters.md)).

> ⚠️ For baseball, this endpoint is an unreliable way to get a transaction
> history — the `topics` payload is frequently empty or sparse. Use
> **`mTransactions2`** on the league endpoint instead. See
> [transactions.md](transactions.md).

---

## 3. Player universe — 📚 Community

```
GET /apis/v3/games/flb/seasons/{SEASON}/players?scoringPeriodId=0&view=players_wl
```

The global pool of MLB players for a season, independent of any league. Useful
for building an ID → name map. Large response; page it with an `x-fantasy-filter`
header on `players`.

For player data **inside a league context** (ownership %, draft ranks, ratings,
projections), prefer the league endpoint with `view=kona_player_info` or
`view=kona_playercard` — see [views.md](views.md).

---

## 4. Player card — 📚 Community

A single player's detailed card. Request it on the league endpoint:

```
GET /apis/v3/games/flb/seasons/{SEASON}/segments/0/leagues/{LEAGUE_ID}?view=kona_playercard
```

with the header:

```
x-fantasy-filter: {"players":{"filterIds":{"value":[{PLAYER_ID}]}}}
```

Returns the full `playerPoolEntry` for the requested ID(s) — the same rich
object documented in [response-objects.md](response-objects.md).

---

## 5. Player news — 📚 Community

```
GET https://site.api.espn.com/apis/fantasy/v2/games/flb/news/players?playerId={PLAYER_ID}
```

Note the **different host** (`site.api.espn.com`) and the `v2` path. Returns
recent news/blurb items for a player. No auth required.

---

## 6. Pro (MLB) schedule & teams — 📚 Community

```
GET /apis/v3/games/flb/seasons/{SEASON}?view=proTeamSchedules_wl
```

The MLB team list and game schedule for the season — used to know which real
games map to which `scoringPeriodId`, and to resolve `proTeamId` values. See the
`proTeamId` table in [reference-tables.md](reference-tables.md).

---

## Endpoint summary

| # | Endpoint | Auth for private league | Verification |
|---|---|---|---|
| 1 | League endpoint (`/leagues/{id}` + `view`) | cookies | ✅ Verified |
| 2 | League communication (`/communication/`) | cookies | ✅ Verified (path) |
| 3 | Player universe (`/players`) | not required | 📚 Community |
| 4 | Player card (`view=kona_playercard`) | cookies | 📚 Community |
| 5 | Player news (`site.api.espn.com`) | not required | 📚 Community |
| 6 | Pro schedule (`view=proTeamSchedules_wl`) | not required | 📚 Community |

### Write actions

This reference is **read-focused**. ESPN's roster/lineup/trade mutations go
through authenticated `POST` requests to a transaction endpoint and are not
documented here, because they are easy to get wrong and carry real consequences
for your league. If you need to automate moves, use a maintained wrapper that
implements the write path and its safeguards rather than hand-rolling `POST`s.
