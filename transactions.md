# Transactions (`mTransactions2`)

The transaction log — waivers, adds/drops, trades, draft picks, roster moves —
is the part of the baseball API that diverges most sharply from football. This
page is the deep dive. Everything here is **✅ Verified** against a live 2026
league unless marked otherwise.

---

## TL;DR

- Use **`view=mTransactions2`** on the league endpoint.
- It is a **per-day** view: pass one **`scoringPeriodId`** per request.
- Send **no `x-fantasy-filter` header**. The football filter vocabulary returns
  **HTTP 400** on baseball.
- To get a date range, **iterate** scoring periods and merge, **de-duplicating
  by transaction `id`**.
- Trades come back as **pairs** of records linked by `relatedTransactionId`.

```bash
curl '.../leagues/123456?view=mTransactions2&scoringPeriodId=58' \
  -H 'Cookie: espn_s2=...; SWID={...}'
```

---

## Why it works this way

Baseball's `scoringPeriodId` is a single calendar day. `mTransactions2` returns
the transactions **scoped to one scoring period**. There is no documented
parameter that returns "the whole season's transactions" in one call — so any
history query is inherently a loop over days.

Football avoids this because a football "period" is a whole week, so a season is
~18 periods. A baseball season is ~186 scoring periods. Plan your iteration (and
caching) accordingly.

---

## The HTTP 400 trap

The community-documented football approach sends an `x-fantasy-filter` header
naming transaction types:

```jsonc
// Works on football. Returns HTTP 400 on baseball (flb).
{ "transactions": { "filterType": { "value": ["FREEAGENT","WAIVER","WAIVER_ERROR","TRADE_ACCEPTED"] } } }
```

On `flb` this is **rejected with HTTP 400.** This was confirmed by capturing
ESPN's own web client: when you open the transaction log for a baseball league
on `fantasy.espn.com`, the client sends the `mTransactions2` request with **no
`x-fantasy-filter` header at all**.

**Do this instead:** request `mTransactions2` per period with no filter header.
An unfiltered call returns *every* transaction type for that day. Filter the
results in your own code.

> This is a concrete instance of a general rule: when a community wrapper's
> "canonical" request shape fails on baseball, capture what ESPN's own client
> sends (DevTools → Network) and copy that verbatim. The football variant is
> the most-tested one and its assumptions leak into shared docs.

---

## Record shape

Each element of the response `transactions[]` array:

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
  "isActingAsTeamOwner": false,
  "isLeagueManager": false,
  "items": [
    { "type": "ADD", "playerId": 4781491, "fromTeamId": 0, "toTeamId": 11,
      "fromLineupSlotId": -1, "toLineupSlotId": 16, "isKeeper": false }
  ]
}
```

| Field | Notes |
|---|---|
| `id` | Transaction GUID. Use it to de-dupe across period iterations. |
| `type` | `WAIVER`, `ROSTER`, `DRAFT`, `FUTURE_ROSTER`, `TRADE_PROPOSAL`, `TRADE_ACCEPT`, `TRADE_DECLINE`. |
| `status` | `EXECUTED`, `PENDING`. |
| `executionType` | `EXECUTE` (immediate) or `PROCESS` (queued for a window). |
| `isPending` | `true` while the move has not yet hit rosters. |
| `bidAmount` | **FAAB bid** in dollars for `WAIVER` records. `0` for non-waiver types and free claims. |
| `proposedDate` | Unix **ms** — when the transaction was created/proposed. |
| `processDate` | Unix **ms** — when it processed (or is scheduled to). |
| `scoringPeriodId` | The day the record belongs to. |
| `teamId` | The acting fantasy team. |
| `memberId` | The acting member's account GUID. Personal data — redact when sharing. |
| `relatedTransactionId` | Links the two halves of a trade. `null` for non-trades. |
| `items[]` | The player movement. Empty on some record types; populated on adds/drops/trades. |

### `items[]` entries

```json
{ "type": "ADD", "playerId": 4781491,
  "fromTeamId": 0, "toTeamId": 11, "isKeeper": false }
```

- `fromTeamId` / `toTeamId` — `0` means free agency / waivers. Non-zero is a
  fantasy team ID.
- For a **trade**, the populated `items[]` carries `playerId` plus the
  `fromTeamId` → `toTeamId` routing for each player moved.
- `isKeeper` flags a player moving as a keeper.

---

## Trades come in pairs

An accepted trade produces **two** `TRADE_ACCEPT` records — one per team —
linked by `relatedTransactionId` (each record's `relatedTransactionId` points at
the other's `id`, or both share one).

Baseball-specific finding, **✅ Verified**: on `flb`, the `items[]` payload comes
through **complete** — `playerId`, `fromTeamId`, and `toTeamId` are all
populated. (Some football reports describe empty trade `items[]`; that was not
observed on baseball.) Still, to reconstruct a trade safely, **collect `items[]`
from both records in the pair** and union them.

### "Accepted but not yet on rosters"

Baseball leagues commonly lock rosters weekly, so a trade can be accepted days
before it actually moves players. That limbo state looks like:

```
type = TRADE_ACCEPT
status = EXECUTED
isPending = true
executionType = PROCESS
processDate = <future timestamp>
```

The transaction log shows the trade as done; rosters (and keeper values) won't
reflect it until `processDate`. **The transaction log is the source of truth for
"has this trade been agreed to"** — don't infer it from roster state.

### Pending vs. live

| You want | Filter for |
|---|---|
| Open trade offers | `type == TRADE_PROPOSAL` and `status == PENDING` |
| Accepted, awaiting weekly unlock | `type == TRADE_ACCEPT` and `isPending == true` |
| Completed waiver claims (won bids) | `type == WAIVER`, `status == EXECUTED`, `bidAmount > 0` |

Note that canceled/failed proposals can also carry `isPending: true` in
historical data — exclude `CANCELED`/`FAILED` explicitly rather than trusting
`isPending` alone.

---

## Iterating a date range

Pseudocode for "all transactions in the last N days":

```python
import requests

def fetch_transactions(base_url, cookies, start_period, end_period):
    seen = {}                       # id -> record, de-dupes across periods
    for pid in range(start_period, end_period + 1):
        r = requests.get(base_url,
                         params={"view": "mTransactions2", "scoringPeriodId": pid},
                         cookies=cookies)            # NO x-fantasy-filter header
        r.raise_for_status()
        for txn in r.json().get("transactions", []):
            seen[txn["id"]] = txn
    return list(seen.values())
```

Practical notes:

- **Find the current period** from `status.latestScoringPeriod` (request the
  league with no view, or any view — `status` is always present).
- **Baseball runs ~1 scoring period per day**, so `days ≈ periods`. Add a small
  buffer (a few periods) on each end — a record's `proposedDate` can sit just
  outside the period it is filed under.
- **De-dupe by `id`.** The same transaction can surface under more than one
  scoring period.
- **Cache.** A full-season scan is ~186 requests. Past periods are immutable
  once processed — cache them and only re-fetch recent periods.
- **Sort by `proposedDate`** (descending) for a newest-first feed.

---

## FAAB bid amounts

`bidAmount` on `WAIVER` records is the **dollar FAAB bid** — the field football
docs often say is hard to get. On baseball `mTransactions2` it is present
directly. A winning claim is `type == WAIVER` + `status == EXECUTED` +
`bidAmount > 0`. `bidAmount == 0` with `status == EXECUTED` is a free
(uncontested) claim.

This makes `mTransactions2` the right source for reconstructing FAAB spend per
team, per player, over a season — something the older
`kona_league_communication` activity feed does **not** reliably provide for
baseball.

---

## Why not `kona_league_communication`?

ESPN's older activity feed (`view=kona_league_communication` on the
`/communication/` path) is the endpoint most football wrappers use for
"recent activity." For baseball it is unreliable — the `topics` payload is
frequently empty or sparse, so any wrapper built on it silently returns nothing.

If you only need a transaction history, skip the communication endpoint and use
`mTransactions2`. The communication feed is still the only source for
non-transaction league chatter (message-board posts), if you need that.
