# The `view` parameter

`view` is a query parameter on the league endpoint that selects **which blocks
of data** the response includes. With no view you get a thin league object —
members, status, a few IDs. Each view you add populates more of the object.

```
?view=mSettings
?view=mTeam&view=mRoster          # repeatable — additive
```

Two rules to internalize:

- Views are **additive and repeatable.** Pass the same parameter multiple times.
- Combining views can change the payload. Requesting `mRoster` + `mMatchup`
  together is not always identical to requesting each alone. If a field goes
  missing, isolate the view. **📚 Community.**

---

## Baseball view catalog

| View | Returns | Verification |
|---|---|---|
| *(none)* | Bare league: `id`, `seasonId`, `segmentId`, `status`, `members[]`. | ✅ Verified |
| `mSettings` | Full league configuration — see below. | ✅ Verified |
| `mTeam` | `teams[]` with records, owners, division, abbrev, logo. | ✅ Verified |
| `mRoster` | `teams[].roster.entries[]` — every rostered player as a `playerPoolEntry`. | ✅ Verified |
| `mStandings` | Standings ordering / records. Often folded into `mTeam`. | 📚 Community |
| `mMatchup` | `schedule[]` — matchup outcomes **and** rostered players per side. | 📚 Community |
| `mMatchupScore` | Matchup scores / category breakdown per side. | 📚 Community |
| `mScoreboard` | Scoreboard view of matchups for a scoring period. | 📚 Community |
| `mBoxscore` | Box-score detail for matchups. | 📚 Community |
| `mSchedule` | Season schedule structure. | 📚 Community |
| `mDraftDetail` | `draftDetail.picks[]` — draft results, pick order, auction values. | 📚 Community |
| `mTransactions2` | `transactions[]` — the transaction log for one `scoringPeriodId`. | ✅ Verified |
| `mPendingTransactions` | Pending (unprocessed) waiver/trade transactions. | 📚 Community |
| `kona_player_info` | Rich player universe — ownership, ranks, projections, status. Used for free-agent queries. | 📚 Community |
| `kona_playercard` | One player's full card by ID (with a `filterIds` header). | 📚 Community |
| `kona_league_communication` | `topics[]` — the activity/message feed (use the `/communication/` path). | ✅ Verified (path) |
| `player_wl` / `players_wl` | Lighter-weight player lists / the player universe endpoint. | 📚 Community |
| `proTeamSchedules_wl` | MLB team list and game schedule for the season. | 📚 Community |

> The `m` prefix is ESPN-internal ("module"); `kona_*` views are a newer family.
> There is no functional difference in how you request them.

---

## What `mSettings` contains — ✅ Verified

`mSettings` is the most useful single view: it is self-describing. The response
includes a `settings` object with these sub-objects (field names as ESPN
returns them):

| Sub-object | Key contents |
|---|---|
| `scoringSettings` | `scoringType` (`H2H_CATEGORY`, `H2H_POINTS`, `ROTO`…), `scoringItems[]` (the active stat categories by `statId`), `statQualificationMinimum`. |
| `rosterSettings` | `lineupSlotCounts` (slot ID → number of slots), `positionLimits`, `lineupLocktimeType`, `isBenchUnlimited`. |
| `scheduleSettings` | `matchupPeriodCount`, `matchupPeriods` (matchup → scoring-period list), `divisions[]`, `playoffTeamCount`. |
| `acquisitionSettings` | `acquisitionBudget` (FAAB), `waiverHours`, `waiverProcessDays`, `acquisitionType`. |
| `draftSettings` | `type` (`AUCTION`/`SNAKE`), `auctionBudget`, `keeperCount`, `pickOrder`, draft dates. |
| `tradeSettings` | `deadlineDate`, `vetoVotesRequired`, `max`. |
| `financeSettings` | League fees (usually zero). |

The `scoringItems[]` array is how you learn a league's categories:

```json
"scoringItems": [
  { "statId": 20, "isReverseItem": false, "points": 1.0 },
  { "statId": 47, "isReverseItem": true,  "points": 1.0 }
]
```

`statId` maps through the stat table in
[reference-tables.md](reference-tables.md) — here `20` = Runs, `47` = ERA.
`isReverseItem: true` marks a **lower-is-better** category (ERA, WHIP).

### `scoringType` values

| Value | Meaning |
|---|---|
| `H2H_CATEGORY` | Head-to-head, category (rotisserie-style weekly). |
| `H2H_POINTS` | Head-to-head, total points. |
| `ROTO` | Season-long rotisserie. |

This matters because in **category** leagues, player and team `points` /
`projectedPoints` fields come back as `0.0` — scoring is by stat category, not
points. Read the per-stat `breakdown` instead. **✅ Verified.**

---

## Recipes

**Learn an unknown league's rules.**
`?view=mSettings` → read `scoringSettings.scoringItems[]` for categories,
`rosterSettings.lineupSlotCounts` for the lineup shape.

**Snapshot every roster on a given day.**
`?view=mRoster&view=mTeam&scoringPeriodId={DAY}` → `teams[].roster.entries[]`.

**Pull the draft.**
`?view=mDraftDetail` → `draftDetail.picks[]`.

**Find free agents at a position.**
`?view=kona_player_info` + an `x-fantasy-filter` header scoping
`filterStatus` to `["FREEAGENT","WAIVERS"]` and `filterSlotIds` to the slot —
see [filters.md](filters.md).

**One player, full detail.**
`?view=kona_playercard` + header `{"players":{"filterIds":{"value":[ID]}}}`.
