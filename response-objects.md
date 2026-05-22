# Response objects

The JSON shapes you get back from the league endpoint. Field names are exactly
as ESPN returns them. Examples are real payloads from a live 2026 league
(**✅ Verified**) with identifiers replaced by placeholders.

Contents: [League](#league-object) · [Member](#member-object) ·
[Team](#team-object) · [Roster entry](#roster-entry) ·
[playerPoolEntry](#playerpoolentry) · [player](#player-object) ·
[stats array](#the-stats-array) · [Transaction](#transaction-object)

---

## League object

The top level of every league-endpoint response. Which child blocks are
populated depends on the `view`(s) you sent.

```json
{
  "id": 123456,
  "seasonId": 2026,
  "segmentId": 0,
  "scoringPeriodId": 58,
  "status": { "currentMatchupPeriod": 9, "isActive": true,
              "latestScoringPeriod": 58, "finalScoringPeriod": 186 },
  "settings": { "...": "present when view=mSettings" },
  "teams":    [ "...": "present when view=mTeam / mRoster" ],
  "members":  [ "..." ],
  "schedule": [ "...": "present when view=mMatchup" ],
  "transactions": [ "...": "present when view=mTransactions2" ],
  "draftDetail": { "...": "present when view=mDraftDetail" }
}
```

`status.scoringPeriodId` / `latestScoringPeriod` tell you the current day of the
season — useful as the upper bound when iterating periods.

---

## Member object

A league member (a human account). Distinct from a *team*.

```json
{
  "id": "{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}",
  "displayName": "someuser",
  "firstName": "First",
  "lastName": "Last"
}
```

The `id` is the account **GUID** (the `SWID`-style identifier). It is what links
a member to a team via `team.owners[]` and to a transaction via
`transaction.memberId`. **Treat member GUIDs and names as personal data** — redact
them when sharing payloads.

---

## Team object

Present with `view=mTeam` or `view=mRoster`, in `teams[]`.

```json
{
  "id": 5,
  "abbrev": "ABC",
  "name": "Team Name",
  "location": "Team",
  "nickname": "Name",
  "divisionId": 1,
  "logo": "https://...",
  "owners": ["{XXXXXXXX-...}"],
  "record": {
    "overall": { "wins": 32, "losses": 25, "ties": 3,
                 "pointsFor": 0.0, "pointsAgainst": 0.0 }
  },
  "roster": { "entries": [ "...": "present when view=mRoster" ] }
}
```

Notes:
- `id` is the **team ID** (1-based). Stable within a season; this is what you
  pass as `teamId` elsewhere.
- In an `H2H_CATEGORY` league, `pointsFor` / `pointsAgainst` are `0.0` for every
  team — category leagues don't accumulate points. **✅ Verified.**
- Some payloads split the name into `location` + `nickname`; others carry a
  combined `name`. Handle both.

---

## Roster entry

Inside `team.roster.entries[]` (from `view=mRoster`). One per rostered player.

```json
{
  "playerId": 32801,
  "lineupSlotId": 3,
  "acquisitionType": "DRAFT",
  "acquisitionDate": 1774320349166,
  "injuryStatus": "NORMAL",
  "status": "NORMAL",
  "pendingTransactionIds": [],
  "playerPoolEntry": { "...": "see below" }
}
```

| Field | Notes |
|---|---|
| `lineupSlotId` | Where the player is **currently slotted** — not their eligibility. See slot table in [reference-tables.md](reference-tables.md). |
| `acquisitionType` | `DRAFT`, `ADD`, or `TRADE`. **✅ Verified** — these three values seen; no separate `WAIVER`/`FA`. |
| `acquisitionDate` | Unix **milliseconds**. |
| `pendingTransactionIds` | Non-empty if the player is involved in an unprocessed transaction. |

---

## playerPoolEntry

The rich per-player object. Appears nested in roster entries, and is the top
level of a `kona_playercard` response.

```json
{
  "id": 32801,
  "onTeamId": 5,
  "status": "ONTEAM",
  "keeperValue": 0,
  "keeperValueFuture": 65,
  "lineupLocked": true,
  "rosterLocked": true,
  "tradeLocked": false,
  "player": { "...": "see below" },
  "ratings": {
    "0": { "positionalRanking": 1, "totalRanking": 5, "totalRating": 11.54 }
  }
}
```

| Field | Notes |
|---|---|
| `onTeamId` | Fantasy team that owns the player; `0` / absent if a free agent. |
| `status` | `ONTEAM`, `FREEAGENT`, `WAIVERS`. |
| `keeperValue` | Keeper cost **this** season (keeper leagues). |
| `keeperValueFuture` | Keeper cost **next** season. |
| `ratings` | Keyed by stat-split type ID (see [the stats array](#the-stats-array)); ESPN's positional and overall player ranking. |

---

## player object

The actual baseball player, inside `playerPoolEntry.player`.

```json
{
  "id": 32801,
  "fullName": "Player Name",
  "firstName": "Player",
  "lastName": "Name",
  "active": true,
  "defaultPositionId": 5,
  "eligibleSlots": [3, 7, 19, 11, 12, 16, 17],
  "proTeamId": 5,
  "injured": false,
  "injuryStatus": "ACTIVE",
  "droppable": false,
  "gamesPlayedByPosition": { "5": 39, "10": 12 },
  "ownership": {
    "percentOwned": 99.82,
    "percentStarted": 98.74,
    "percentChange": 0.0,
    "averageDraftPosition": 6.63,
    "auctionValueAverage": 56.66
  },
  "draftRanksByRankType": {
    "STANDARD": { "rank": 5, "auctionValue": 61, "rankType": "STANDARD" },
    "ROTO":     { "rank": 3, "auctionValue": 63, "rankType": "ROTO" }
  },
  "seasonOutlook": "Free-text scouting/outlook paragraph...",
  "lastNewsDate": 1779331788000,
  "stats": [ "...": "see below" ]
}
```

| Field | Notes |
|---|---|
| `defaultPositionId` | The player's primary position — a **position ID**, *not* a lineup-slot ID. Different scheme. See [reference-tables.md](reference-tables.md). |
| `eligibleSlots` | Array of **lineup-slot IDs** the player qualifies for. |
| `gamesPlayedByPosition` | Map of **position ID** → games played there. Drives multi-position eligibility. |
| `proTeamId` | MLB team — see the `proTeamId` table. `0` = no team / free agent. |
| `ownership` | League-wide ESPN signals: `percentOwned`, `percentStarted`, `percentChange`, `averageDraftPosition`, `auctionValueAverage`. |
| `draftRanksByRankType` | Preseason ranks, split into `STANDARD` and `ROTO`. |
| `injuryStatus` | Granular: `ACTIVE`, `NORMAL`, `DAY_TO_DAY`, `TEN_DAY_DL`, `FIFTEEN_DAY_DL`, `SIXTY_DAY_DL`, `OUT`. |

> **defaultPositionId vs. lineupSlotId vs. eligibleSlots** — three different
> things. `defaultPositionId` and `gamesPlayedByPosition` keys use the
> *position* scheme; `lineupSlotId` and `eligibleSlots` use the *lineup-slot*
> scheme. Mixing them up is the most common baseball parsing bug. Both tables
> are in [reference-tables.md](reference-tables.md).

---

## The stats array

`player.stats` is an array of stat rows. **Each row is one (source, split,
season) combination** — not one stat. This trips up everyone.

```json
{
  "id": "002026",
  "seasonId": 2026,
  "scoringPeriodId": 0,
  "statSourceId": 0,
  "statSplitTypeId": 0,
  "externalId": "2026",
  "stats": { "5": 8.0, "17": 0.361, "20": 30.0, "21": 24.0, "23": 20.0 }
}
```

The inner `stats` object maps **stat ID → value** — decode it with the stat
table in [reference-tables.md](reference-tables.md). Here: 8 HR, .361 OBP,
30 R, 24 RBI, 20 SB.

Two fields tell you *what kind* of row it is:

| Field | Values | Meaning |
|---|---|---|
| `statSourceId` | `0` | **Actual** — real stats that happened. |
| | `1` | **Projected** — ESPN's projection. |
| `statSplitTypeId` | `0` | Full-season total. |
| | `1` / `2` / `3` | Rolling recent-window splits (shorter → longer windows). |
| | `5` | A single MLB game (`externalId` is that game's ID). |
| | `6` | Full-season projection split. |

The `id` field is a concatenation: `{statSourceId}{statSplitTypeId}{seasonId}` —
e.g. `"002026"` = actual, season total, 2026; `"162026"` = projected, split 6,
2026. **✅ Verified** (id encoding observed across many rows).

To get **season-to-date actuals**, find the row with `statSourceId: 0`,
`statSplitTypeId: 0`, `seasonId:` current year. To get the **full-season
projection**, find `statSourceId: 1`.

> ⚠️ ESPN's projection rows are present in the API but are widely considered
> low-quality. If you are doing rest-of-season analysis, treat ESPN projections
> with heavy skepticism and prefer a dedicated projection system. Use the API's
> `statSourceId: 0` rows for **actuals** — those are trustworthy.

---

## Transaction object

From `view=mTransactions2`, in `transactions[]`. Covered in depth in
[transactions.md](transactions.md); the shape:

```json
{
  "id": "1a2b3c4d-1111-4abc-8def-000000000001",
  "type": "WAIVER",
  "status": "EXECUTED",
  "executionType": "EXECUTE",
  "isPending": false,
  "bidAmount": 7,
  "scoringPeriodId": 58,
  "proposedDate": 1779416714759,
  "processDate": 1779420000000,
  "teamId": 11,
  "memberId": "{XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX}",
  "relatedTransactionId": null,
  "rating": 0,
  "items": [
    { "type": "ADD", "playerId": 4781491, "fromTeamId": 0, "toTeamId": 11,
      "fromLineupSlotId": -1, "toLineupSlotId": 16, "isKeeper": false }
  ]
}
```

`items[]` is the player-movement payload — empty on some record types,
populated on adds/drops/trades. `id` and `relatedTransactionId` are GUIDs (note:
**not** the same kind of ID as a player or team). See
[transactions.md](transactions.md) for `type`/`status` enums and how trade
pairs work.
