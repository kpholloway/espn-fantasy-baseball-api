# The `x-fantasy-filter` header

Where `view` decides *which blocks* of data you get,
`x-fantasy-filter` decides *which rows, sorted how, and how many*. It is the
mechanism for paging players, scoping to specific IDs, filtering by status, and
sorting.

It is an **HTTP request header**, not a query parameter. Its value is a
**JSON object encoded as a string**.

```python
import json, requests

filt = {"players": {"limit": 50,
                     "sortPercOwned": {"sortPriority": 1, "sortAsc": False}}}
headers = {"x-fantasy-filter": json.dumps(filt)}
r = requests.get(url, params={"view": "kona_player_info"}, headers=headers)
```

```bash
curl '.../leagues/123456?view=kona_player_info' \
  -H 'x-fantasy-filter: {"players":{"limit":50,"sortPercOwned":{"sortPriority":1,"sortAsc":false}}}'
```

---

## Structure

The filter is a JSON object whose **top-level key names the entity** you are
filtering. The entity key must match the data the `view` produces:

| Top-level key | Pairs with view(s) |
|---|---|
| `players` | `kona_player_info`, `kona_playercard`, `player_wl` |
| `transactions` | `mTransactions2` *(see the baseball warning below)* |
| `topics` | `kona_league_communication` |
| `schedule` | `mMatchup`, `mMatchupScore`, `mScoreboard` |

Inside the entity object you place **clauses**. Clauses fall into four families:

| Clause family | Shape | Purpose |
|---|---|---|
| `filter…` | `{"value": [ ... ]}` | Keep only rows matching the listed values. |
| `sort…` | `{"sortPriority": int, "sortAsc": bool, "value"?: string}` | Order the rows. Lower `sortPriority` wins ties. |
| `limit` | integer | Maximum rows returned. |
| `offset` | integer | Rows to skip — combine with `limit` to page. |

Clause names are specific strings (`filterStatus`, `filterSlotIds`,
`filterIds`, `sortPercOwned`, …). They are not freeform; unknown clause names
are ignored, and some malformed ones cause a hard `400` (see
[gotchas.md](gotchas.md)).

---

## Worked examples

All examples below are **📚 Community** — taken from the `espn-api` library's
request construction — except where noted.

### Free agents at a position

Players who are free agents or on waivers, top 50 by ownership:

```json
{
  "players": {
    "filterStatus":   { "value": ["FREEAGENT", "WAIVERS"] },
    "filterSlotIds":  { "value": [5] },
    "limit": 50,
    "sortPercOwned":   { "sortPriority": 1,   "sortAsc": false },
    "sortDraftRanks":  { "sortPriority": 100, "sortAsc": true, "value": "STANDARD" }
  }
}
```

`filterSlotIds` takes **lineup-slot IDs** — `5` is OF; see the slot table in
[reference-tables.md](reference-tables.md). `filterStatus` accepts
`FREEAGENT`, `WAIVERS`, and `ONTEAM`.

### One specific player (player card)

```json
{ "players": { "filterIds": { "value": [32801] } } }
```

Pair with `view=kona_playercard`. `filterIds` takes ESPN **player IDs**.

### Paging the player universe

```json
{ "players": { "limit": 100, "offset": 200 } }
```

Third page of 100. Increase `offset` by `limit` each call until you get fewer
rows than `limit`.

### Matchups for a matchup period

```json
{ "schedule": { "filterMatchupPeriodIds": { "value": [7] } } }
```

Pair with `view=mMatchup` / `mMatchupScore`.

### Activity topics (message feed)

```json
{
  "topics": {
    "filterType": { "value": ["ACTIVITY_TRANSACTIONS"] },
    "limit": 25,
    "limitPerMessageSet": { "value": 25 },
    "offset": 0,
    "sortMessageDate": { "sortPriority": 1, "sortAsc": false },
    "sortFor":         { "sortPriority": 2, "sortAsc": false },
    "filterIncludeMessageTypeIds": { "value": [178, 180, 179, 239, 181, 244] }
  }
}
```

Pair with `view=kona_league_communication` on the `/communication/` path.
`filterIncludeMessageTypeIds` takes **message-type IDs** — see the message-type
table in [reference-tables.md](reference-tables.md).

---

## ⚠️ The baseball transactions trap — ✅ Verified

This is the single most important baseball-specific finding in this reference.

For **football**, the well-documented way to query `mTransactions2` is with a
`transactions` filter listing transaction types:

```json
{ "transactions": { "filterType": { "value": ["FREEAGENT","WAIVER","WAIVER_ERROR","TRADE_ACCEPTED"] } } }
```

**On baseball (`flb`), sending that header returns HTTP 400.** The football
filter-type vocabulary is rejected by the baseball endpoint. Confirmed by
capturing ESPN's own web client traffic: when you browse the transaction log on
`fantasy.espn.com` for a baseball league, the client sends **no
`x-fantasy-filter` header at all** on the `mTransactions2` request.

**The working approach for baseball:** request `mTransactions2` with **no
filter header**, one `scoringPeriodId` at a time. An unfiltered per-period call
returns *all* transaction types for that day. Filter client-side. Full detail in
[transactions.md](transactions.md).

```bash
# Correct for baseball — no x-fantasy-filter header:
curl '.../leagues/123456?view=mTransactions2&scoringPeriodId=58' \
  -H 'Cookie: espn_s2=...; SWID={...}'
```

---

## Tips

- **Encode it properly.** The header value must be valid JSON. In Python use
  `json.dumps()`; don't build the string by hand.
- **Booleans are JSON booleans** — `true`/`false`, lowercase, unquoted.
- **`sortPriority` orders multiple sorts.** Lower number = applied first.
- **Discover filters by eavesdropping.** Open DevTools → Network on
  `fantasy.espn.com`, interact with the page, and inspect the
  `x-fantasy-filter` header ESPN's own client sends. That capture is the
  ground truth for any view — and, as the trap above shows, it can differ from
  what community football docs claim.
