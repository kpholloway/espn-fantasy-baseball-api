# ESPN Fantasy Baseball API — Unofficial Reference

A community reference for **ESPN's undocumented Fantasy *Baseball* API** (game code
`flb`).

ESPN's Fantasy platform exposes a JSON API that powers the website and mobile
apps. It has no official documentation. The community has reverse-engineered it
fairly well — but almost entirely for **football** (`ffl`). Baseball behaves
differently in enough places (stat IDs, lineup slots, the transaction endpoint,
filter-header vocabulary) that football docs will actively mislead you.

This repo is the baseball-specific reference. Where a detail was confirmed
against a live league it is marked **✅ Verified**; where it comes from
community sources and was not independently re-checked here it is marked
**📚 Community**.

> **Disclaimer.** This is an *unofficial* reference. The API is private and
> undocumented. ESPN can change or remove any endpoint, field, or behavior at
> any time without notice. This project is not affiliated with or endorsed by
> ESPN or The Walt Disney Company. Use your own league credentials only, for
> personal use, and be considerate with request volume.

---

## Quick start

The API is read-accessible over plain HTTP GET. For a **public** league you need
no authentication at all:

```bash
# Replace 123456 with a league ID and 2026 with a season year.
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456?view=mTeam'
```

For a **private** league, send your `espn_s2` and `SWID` cookies:

```bash
curl 'https://lm-api-reads.fantasy.espn.com/apis/v3/games/flb/seasons/2026/segments/0/leagues/123456?view=mSettings' \
  -H 'Cookie: espn_s2=YOUR_ESPN_S2_VALUE; SWID={YOUR-SWID-GUID}'
```

The response is a single JSON object. What it contains depends on the `view`
parameter(s) you pass — see [views.md](views.md).

If you would rather not hand-roll requests, the
[`espn-api`](https://github.com/cwendt94/espn-api) Python library wraps all of
this (`from espn_api.baseball import League`).

---

## Contents

| Document | What's inside |
|---|---|
| [Getting started](getting-started.md) | Base URLs, game codes, authentication, current vs. historical seasons, request basics |
| [Endpoints](endpoints.md) | Every known endpoint: league, players, transactions, draft, news, pro schedule |
| [Views](views.md) | The `view` parameter — the catalog of baseball views and what each returns |
| [Filters](filters.md) | The `x-fantasy-filter` header — structure, operators, worked examples |
| [Response objects](response-objects.md) | JSON shapes: league, team, roster entry, `playerPoolEntry`, stats array, transactions |
| [Reference tables](reference-tables.md) | Stat IDs, lineup-slot IDs, position IDs, pro-team IDs, and enum values |
| [Transactions](transactions.md) | Deep dive on `mTransactions2` — the baseball transaction log, trade pairs, FAAB |
| [Gotchas](gotchas.md) | Baseball-specific pitfalls, HTTP 400 traps, rate limits, and an FAQ |

---

## The 60-second mental model

1. **One base URL, one league object.** Almost everything is a `GET` against
   one league URL. You shape the response with the `view` query parameter and
   the `x-fantasy-filter` request header.
2. **`view` selects *which* data comes back.** No view → bare league + members.
   `mRoster` adds rosters, `mSettings` adds settings, `mMatchup` adds the
   schedule, and so on. Views are additive and repeatable (`?view=mTeam&view=mRoster`).
3. **`x-fantasy-filter` selects *which rows and how many*.** It's a JSON object
   sent as an HTTP header — used to page players, filter by status, sort, and
   scope to specific IDs.
4. **Everything is an integer code.** Stats, positions, lineup slots, and pro
   teams are all integer IDs. The baseball code maps are **not the same** as
   football's. The lookup tables are in
   [reference-tables.md](reference-tables.md).
5. **Baseball is *daily*.** A `scoringPeriodId` is one calendar day. A
   `matchupPeriodId` groups a run of scoring periods into one head-to-head
   matchup. This daily granularity is why the transaction endpoint
   (`mTransactions2`) has to be queried period-by-period — see
   [transactions.md](transactions.md).

---

## Verification status

This reference blends two kinds of source material:

- **✅ Verified** — confirmed against live responses from an active 2026
  ESPN Fantasy Baseball league (a 12-team H2H-category keeper league) in
  May 2026: `mSettings`, `mRoster`, `mTransactions2`, and raw
  `playerPoolEntry` payloads.
- **📚 Community** — drawn from the [`espn-api`](https://github.com/cwendt94/espn-api)
  library source, the [`ESPN-Fantasy-Football-API`](https://github.com/mkreiser/ESPN-Fantasy-Football-API)
  project, and Steven Morse's [v3 API writeup](https://stmorse.github.io/journal/espn-fantasy-v3.html),
  then adapted for baseball. Treat these as well-supported but not re-tested
  here.

Individual tables and claims carry the marker inline.

---

## Contributing

Corrections and additions are welcome — especially confirmations or denials of
anything marked 📚, and any league configuration (points leagues, roto leagues,
non-keeper leagues) whose behavior differs from what's documented here. Open an
issue or a pull request with the endpoint, the request you sent, and the
response you got back.

When reporting a field, please **redact** your `espn_s2` / `SWID` cookies and
any personal identifiers (owner GUIDs, real names) before pasting payloads.

## License

Released into the public domain under [CC0 1.0](LICENSE). Copy, adapt, and
redistribute freely.

## Credits

Built on prior community reverse-engineering, especially
[cwendt94/espn-api](https://github.com/cwendt94/espn-api),
[mkreiser/ESPN-Fantasy-Football-API](https://github.com/mkreiser/ESPN-Fantasy-Football-API),
and [Steven Morse's API notes](https://stmorse.github.io/journal/espn-fantasy-v3.html).
