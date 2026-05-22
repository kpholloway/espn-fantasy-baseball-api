# Gotchas & FAQ

Baseball-specific traps, common errors, and frequently asked questions. If
something "works in every football tutorial" but fails for you, start here.

---

## Baseball ≠ football

The API surface is shared across sports, but the **codes are not**. Adapting
football code to baseball requires more than swapping the game code:

| Thing | Football | Baseball |
|---|---|---|
| Game code | `ffl` | `flb` |
| Period granularity | a week | a **day** (`scoringPeriodId`) |
| Stat IDs | football map | [baseball map](reference-tables.md#stat-ids) |
| Lineup-slot IDs | football map | [baseball map](reference-tables.md#lineup-slot-ids) |
| Position IDs | football map | [baseball map](reference-tables.md#position-ids) |
| `mTransactions2` filter header | type list works | **no header — list returns HTTP 400** |

If you copied a football example and it half-works, one of these is why.

---

## Common errors

### HTTP 400 on `mTransactions2`

You sent an `x-fantasy-filter` header with a `transactions.filterType` value
list (the football pattern). Baseball rejects it. **Send no filter header** and
filter client-side. Full explanation in [transactions.md](transactions.md).

### HTTP 401 / empty private-league response

Your `espn_s2` / `SWID` cookies are missing, expired, or malformed.

- Cookies expire — re-pull them from a logged-in browser session.
- `SWID` must include the **braces**: `{XXXX-...}`.
- `espn_s2` is already URL-encoded. If your storage layer re-encodes it you get
  a double-encoded value and a `401`. Keep it verbatim.
- Confirm the account behind the cookies can actually see the league.

### HTTP 404

Usually a wrong game code (`ffl` instead of `flb`), a wrong season, or the
current-season path used for a historical year (use the `leagueHistory` form).

### A field you expect is missing

- You didn't request the `view` that populates it (rosters need `mRoster`,
  settings need `mSettings`, etc.).
- Or you requested **too many** views at once — combining views can change the
  payload. Request the view in isolation to confirm, then re-combine.

### Everything's `0.0` in a category league

`points` and `projectedPoints` (player and team) are `0.0` in every
`H2H_CATEGORY` / `ROTO` league — those formats don't accumulate points. Read the
per-stat `breakdown` / `stats` objects instead. Not a bug.

### Historical request returns a list, not an object

The `leagueHistory` URL returns a **JSON array of length one**. Take element
`[0]`. The current-season URL returns a bare object. This asymmetry is
intentional ESPN behavior.

---

## Data-quality warnings

### ESPN's projections are weak

The API returns ESPN projection rows (`statSourceId: 1`). They are present and
parseable, but widely regarded as low-quality for ranking or
rest-of-season math. The API's **actuals** (`statSourceId: 0`) are reliable —
use those. For projections, prefer a dedicated system (Steamer, ZiPS, ATC,
THE BAT/X, Depth Charts).

### The `stats` array is rows, not stats

`player.stats` is an array where **each element is one (source, split, season)
combination**, and the *stat values* are inside that element's `stats` object.
Pick the row you want by `statSourceId` + `statSplitTypeId` + `seasonId` first,
*then* read its `stats`. See [response-objects.md](response-objects.md#the-stats-array).

### Members are not teams

`members[]` are human accounts (keyed by GUID); `teams[]` are fantasy teams
(keyed by integer ID). One links to the other via `team.owners[]`. A
co-managed team has multiple members; rare edge cases have members with no team.

---

## Being a good citizen

- **No official rate limit is published, but one exists in spirit.** Space out
  requests, especially when iterating ~186 scoring periods for transactions.
  Add a short sleep between calls.
- **Cache aggressively.** Past scoring periods, completed drafts, and final
  settings don't change. Fetch once, store, and only re-poll recent data.
- **This is an unofficial, private API.** ESPN can change or remove any of it
  without notice. Don't build anything load-bearing or commercial on it, and
  don't be surprised when a field moves.
- **Credentials are personal.** Use only your own cookies, only for leagues you
  belong to, only for personal use.

---

## FAQ

**Q. Do I need an API key?**
No. Public leagues need nothing; private leagues need your own session cookies
(`espn_s2`, `SWID`). There is no key, no token, no registration.

**Q. How do I find my league ID?**
It's the `leagueId` query parameter in your league's URL on
`fantasy.espn.com`.

**Q. How far back does history go?**
The `leagueHistory` endpoint is dependable from **2018** onward. Earlier seasons
are inconsistent.

**Q. Can I read another person's league?**
If it's public, yes. If it's private, only with cookies from an account that is
a member of it. Don't try to access leagues you're not in.

**Q. What's the difference between `scoringPeriodId` and `matchupPeriodId`?**
`scoringPeriodId` is one day. `matchupPeriodId` is one head-to-head matchup,
spanning a run of scoring periods. `mSettings` →
`scheduleSettings.matchupPeriods` gives the mapping.

**Q. Why does my football code return HTTP 400 for trades?**
The `mTransactions2` filter header. See the top of this page and
[transactions.md](transactions.md).

**Q. Is there a library so I don't hand-roll this?**
Yes — [`espn-api`](https://github.com/cwendt94/espn-api) (Python,
`from espn_api.baseball import League`) wraps the read API and some writes.
This reference is useful alongside it for understanding the raw payloads and for
the baseball-specific details a general wrapper may not surface.

**Q. Can I write data (set lineups, make trades) through the API?**
Yes, ESPN supports authenticated `POST` mutations, but they are deliberately
out of scope here — see the note at the end of [endpoints.md](endpoints.md).

**Q. Is this allowed?**
Using your own cookies to read your own league for personal use is long-standing
community practice. This project is not legal advice; respect ESPN's Terms of
Service, don't redistribute credentials, and don't hammer the servers.
