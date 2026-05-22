# Reference tables

Every ID in the Fantasy Baseball API is an integer. These are the baseball
lookup tables. **They differ from football's** — do not reuse football maps.

Contents: [Stat IDs](#stat-ids) · [Lineup-slot IDs](#lineup-slot-ids) ·
[Position IDs](#position-ids) · [Pro-team IDs](#pro-team-ids-mlb) ·
[Transaction enums](#transaction-enums) · [Message-type IDs](#message-type-ids)
· [Other enums](#other-enums)

---

## Stat IDs

The `stats` object inside a `player.stats` row maps **stat ID → value**. The
table below is the decoded map ESPN returns in `mSettings`
(`scoring_settings` → stat ID map) for a baseball league — **✅ Verified**,
reproduced exactly. The "Meaning" column expands the standard baseball
abbreviation and is editorial.

Prefixes: `B_` = batting-side version of a stat that also exists for pitching;
`P_` = pitching-side. So `B_BB` (10) is batter walks, `P_BB` (39) is walks
allowed.

### Batting

| ID | Abbrev | Meaning |
|---|---|---|
| 0 | AB | At bats |
| 1 | H | Hits |
| 2 | AVG | Batting average |
| 3 | 2B | Doubles |
| 4 | 3B | Triples |
| 5 | HR | Home runs |
| 6 | XBH | Extra-base hits |
| 7 | 1B | Singles |
| 8 | TB | Total bases |
| 9 | SLG | Slugging percentage |
| 10 | B_BB | Walks (bases on balls) |
| 11 | B_IBB | Intentional walks |
| 12 | HBP | Hit by pitch |
| 13 | SF | Sacrifice flies |
| 14 | SH | Sacrifice hits |
| 15 | SAC | Sacrifices (total) |
| 16 | PA | Plate appearances |
| 17 | OBP | On-base percentage |
| 18 | OPS | On-base plus slugging |
| 19 | RC | Runs created |
| 20 | R | Runs scored |
| 21 | RBI | Runs batted in |
| 23 | SB | Stolen bases |
| 24 | CS | Caught stealing |
| 25 | SB-CS | Net stolen bases |
| 26 | GDP | Grounded into double play |
| 27 | B_SO | Strikeouts (batter) |
| 28 | PS | Pitches seen |
| 29 | PPA | Pitches per plate appearance |
| 31 | CYC | Cycles |

### Pitching

| ID | Abbrev | Meaning |
|---|---|---|
| 32 | GP | Games pitched |
| 33 | GS | Games started |
| 34 | OUTS | Outs recorded (innings × 3) |
| 35 | TBF | Total batters faced |
| 36 | P | Pitches thrown |
| 37 | P_H | Hits allowed |
| 38 | OBA | Opponent batting average |
| 39 | P_BB | Walks allowed |
| 40 | P_IBB | Intentional walks allowed |
| 41 | WHIP | Walks + hits per inning pitched |
| 42 | HBP | Hit batsmen |
| 43 | OOBP | Opponent on-base percentage |
| 44 | P_R | Runs allowed |
| 45 | ER | Earned runs |
| 46 | P_HR | Home runs allowed |
| 47 | ERA | Earned run average |
| 48 | K | Strikeouts (pitcher) |
| 49 | K/9 | Strikeouts per nine innings |
| 50 | WP | Wild pitches |
| 51 | BLK | Balks |
| 52 | PK | Pickoffs |
| 53 | W | Wins |
| 54 | L | Losses |
| 55 | WPCT | Winning percentage |
| 56 | SVO | Save opportunities |
| 57 | SV | Saves |
| 58 | BLSV | Blown saves |
| 59 | SV% | Save percentage |
| 60 | HLD | Holds |
| 62 | CG | Complete games |
| 63 | QS | Quality starts |
| 65 | NH | No-hitters |
| 66 | PG | Perfect games |
| 83 | SVHD | Saves + holds |

### Fielding & general

| ID | Abbrev | Meaning |
|---|---|---|
| 67 | TC | Total chances |
| 68 | PO | Putouts |
| 69 | A | Assists |
| 70 | OFA | Outfield assists |
| 71 | FPCT | Fielding percentage |
| 72 | E | Errors |
| 73 | DP | Double plays turned |
| 74 | B_G_W | Batter — games in a team win |
| 75 | B_G_L | Batter — games in a team loss |
| 76 | P_G_W | Pitcher — games in a team win |
| 77 | P_G_L | Pitcher — games in a team loss |
| 81 | G | Games |
| 82 | K/BB | Strikeout-to-walk ratio |
| 99 | STARTER | Started flag |

> IDs not listed (e.g. 22, 30, 61, 64, and most of 84–98) were not present in
> the verified league's decoded map. Some appear in raw `player.stats` payloads
> but are not used as scoreable categories — treat unlisted IDs as
> league/ESPN-internal and confirm before relying on them.

### Common category sets

A category league's `scoringSettings.scoringItems[]` lists the active stat IDs.
Two widespread setups:

| Setup | Batting IDs | Pitching IDs |
|---|---|---|
| Classic 5×5 (roto) | 5 HR, 20 R, 21 RBI, 23 SB, 2 AVG | 53 W, 57 SV, 48 K, 47 ERA, 41 WHIP |
| OBP / QS variant | 5 HR, 20 R, 21 RBI, 23 SB, 17 OBP | 63 QS, 57 SV, 48 K, 47 ERA, 41 WHIP |

ERA (47) and WHIP (41) are **`isReverseItem: true`** — lower is better.

---

## Lineup-slot IDs

`lineupSlotId`, the values in `eligibleSlots`, the keys of
`rosterSettings.lineupSlotCounts`, and `filterSlotIds` in the filter header all
use **this** scheme.

| ID | Slot | Verification |
|---|---|---|
| 0 | C — Catcher | ✅ Verified |
| 1 | 1B — First base | ✅ Verified |
| 2 | 2B — Second base | ✅ Verified |
| 3 | 3B — Third base | ✅ Verified |
| 4 | SS — Shortstop | ✅ Verified |
| 5 | OF — Outfield | ✅ Verified |
| 6 | 2B/SS — Middle infield | ✅ Verified |
| 7 | 1B/3B — Corner infield | ✅ Verified |
| 8 | LF — Left field | 📚 Community |
| 9 | CF — Center field | 📚 Community |
| 10 | RF — Right field | 📚 Community |
| 11 | DH — Designated hitter | ✅ Verified |
| 12 | UTIL — Utility (any hitter) | ✅ Verified |
| 13 | P — Pitcher (generic) | ✅ Verified |
| 14 | SP — Starting pitcher | ✅ Verified |
| 15 | RP — Relief pitcher | ✅ Verified |
| 16 | BE — Bench | ✅ Verified |
| 17 | IL — Injured list | ✅ Verified |
| 18 | (auxiliary — meaning unconfirmed) | ⚠️ Unconfirmed |
| 19 | (auxiliary — meaning unconfirmed) | ⚠️ Unconfirmed |

Notes:
- `lineupSlotCounts` maps slot ID → number of that slot in the league lineup.
  A count of `0` means the slot is not used by that league.
- Slots **8/9/10** (LF/CF/RF) exist in the scheme but are unused in most
  leagues, which run a single combined OF slot (5).
- Slots **18/19** show up inside some position players' `eligibleSlots` arrays.
  They are not startable slots in standard leagues; their exact labels were not
  confirmed. Don't depend on them.
- `16` (BE) and `17` (IL) are confirmed by a verified league's
  `lineupSlotCounts` (6 bench, 4 IL).

---

## Position IDs

`defaultPositionId` and the **keys of `gamesPlayedByPosition`** use a
*different* scheme from lineup slots. This is the player's real baseball
position.

| ID | Position | Verification |
|---|---|---|
| 1 | P — Pitcher | 📚 Community |
| 2 | C — Catcher | ✅ Verified |
| 3 | 1B — First base | 📚 Community |
| 4 | 2B — Second base | 📚 Community |
| 5 | 3B — Third base | ✅ Verified |
| 6 | SS — Shortstop | 📚 Community |
| 7 | LF — Left field | 📚 Community |
| 8 | CF — Center field | 📚 Community |
| 9 | RF — Right field | 📚 Community |
| 10 | DH — Designated hitter | ✅ Verified |
| 11 | RP — Relief pitcher | 📚 Community |

> **Why two schemes?** `defaultPositionId` answers "what position is this
> player?"; `lineupSlotId` / `eligibleSlots` answer "where can this player go in
> a fantasy lineup?" A player's `eligibleSlots` is derived from
> `gamesPlayedByPosition` plus ESPN's eligibility rules. Decode each field with
> the matching table.

---

## Pro-team IDs (MLB)

`proTeamId` on a player. `0` = free agent / no MLB team. The verified league
data confirmed **5 = CLE** and **18 = HOU**; the rest is the standard community
map (**📚 Community**) and is stable year to year.

| ID | Team | ID | Team |
|---|---|---|---|
| 0 | (none / FA) | 16 | CHC — Chicago Cubs |
| 1 | BAL — Baltimore Orioles | 17 | CIN — Cincinnati Reds |
| 2 | BOS — Boston Red Sox | 18 | HOU — Houston Astros ✅ |
| 3 | LAA — Los Angeles Angels | 19 | LAD — Los Angeles Dodgers |
| 4 | CWS — Chicago White Sox | 20 | WSH — Washington Nationals |
| 5 | CLE — Cleveland Guardians ✅ | 21 | NYM — New York Mets |
| 6 | DET — Detroit Tigers | 22 | PHI — Philadelphia Phillies |
| 7 | KC — Kansas City Royals | 23 | PIT — Pittsburgh Pirates |
| 8 | MIL — Milwaukee Brewers | 24 | STL — St. Louis Cardinals |
| 9 | MIN — Minnesota Twins | 25 | SD — San Diego Padres |
| 10 | NYY — New York Yankees | 26 | SF — San Francisco Giants |
| 11 | ATH — Athletics | 27 | COL — Colorado Rockies |
| 12 | SEA — Seattle Mariners | 28 | MIA — Miami Marlins |
| 13 | TEX — Texas Rangers | 29 | ARI — Arizona Diamondbacks |
| 14 | TOR — Toronto Blue Jays | 30 | TB — Tampa Bay Rays |
| 15 | ATL — Atlanta Braves | | |

To resolve `proTeamId` authoritatively for a season, call the pro-schedule
endpoint (`?view=proTeamSchedules_wl`) — see [endpoints.md](endpoints.md).

---

## Transaction enums

Used on `mTransactions2` records. See [transactions.md](transactions.md) for how
they fit together. **✅ Verified** unless noted.

### `type` (transaction record)

| Value | Meaning |
|---|---|
| `WAIVER` | Waiver claim. |
| `ROSTER` | Roster move (lineup change, add/drop). |
| `DRAFT` | Draft pick. |
| `FUTURE_ROSTER` | Keeper / future-roster designation. |
| `TRADE_PROPOSAL` | A proposed trade. |
| `TRADE_ACCEPT` | An accepted trade. |
| `TRADE_DECLINE` | A declined trade. |

### `status`

| Value | Meaning |
|---|---|
| `EXECUTED` | Completed. |
| `PENDING` | Awaiting processing (e.g. waiver run, weekly unlock). |

### `executionType`

| Value | Meaning |
|---|---|
| `EXECUTE` | Applied immediately. |
| `PROCESS` | Queued for a scheduled processing window. |

### `items[].type` (player movement)

| Value | Meaning |
|---|---|
| `ADD` | Player added to a roster. |
| `DROP` | Player removed from a roster. |
| `LINEUP` | Lineup-slot change. |

---

## Message-type IDs

`msgTypeId` on `kona_league_communication` topics, and the values you pass to
`filterIncludeMessageTypeIds`. **📚 Community** — discovered map, not exhaustive.

| ID | Meaning | ID | Meaning |
|---|---|---|---|
| 178 | Lineup set | 188 | Added from free agency |
| 179 | Roster moved | 189 | Dropped to free agency |
| 180 | Waiver moved | 197 | Roster lock |
| 181 | Free-agent moved | 198 | Dropped to waivers |
| 183 | Dropped | 224 | Waiver claim failed |
| 184 | Trade accepted | 239 | Dropped |
| 185 | Trade processed | 244 | Traded |
| 186 | Trade declined | | |

The `espn-api` library's default activity query uses message types
`[178, 180, 179, 239, 181, 244]`.

---

## Other enums

### `acquisitionType` (roster entry) — ✅ Verified

`DRAFT`, `ADD`, `TRADE`. (No separate `WAIVER` / `FA` value — waiver and
free-agent pickups both surface as `ADD`.)

### `injuryStatus` (player)

`ACTIVE`, `NORMAL`, `DAY_TO_DAY`, `TEN_DAY_DL`, `FIFTEEN_DAY_DL`,
`SIXTY_DAY_DL`, `OUT`. (`ACTIVE`/`NORMAL` both mean "available".)

### `statSourceId` / `statSplitTypeId` (stats array)

| `statSourceId` | |
|---|---|
| 0 | Actual stats |
| 1 | Projected stats |

| `statSplitTypeId` | |
|---|---|
| 0 | Full-season total |
| 1 / 2 / 3 | Rolling recent-window splits (shorter → longer) |
| 5 | Single MLB game |
| 6 | Full-season projection split |

### `scoringType` (settings)

`H2H_CATEGORY`, `H2H_POINTS`, `ROTO`.
