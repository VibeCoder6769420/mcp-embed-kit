# Worked example — a Friday table at Carbone, caught by a watch

An illustrative end-to-end session using the sniper's real tools and prices.
The user wants Carbone on Friday for 2, sometime between 6 and 9pm.
It's Tuesday noon. Carbone is, as always, sold out.

## The session

**1. Resolve the venue** — `search_restaurants`

```json
{ "query": "Carbone", "city": "New York" }
→ [ { "venue_id": 6194, "name": "Carbone", "neighborhood": "Greenwich Village", ... } ]
```
Charge: $0.02 (results returned).

**2. Check the obvious** — `check_availability`

```json
{ "venue_id": 6194, "date": "2026-11-20", "party_size": 2 }
→ { "slots": [], "note": "No open tables for this date/party size." }
```
Charge: $0.03. Sold out, as expected.

**3. Arm the watch** — `watch_and_book`

```json
{
  "venue_id": 6194,
  "date": "2026-11-20",
  "party_size": 2,
  "time_window": { "start": "18:00", "end": "21:00" }
}
→ { "watch_id": "w_8f3ka2", "status": "armed",
    "note": "Polling every 15s. Books automatically on the first match." }
```
Charge: free. The user goes back to their life.

**4. The catch.** Friday, 2:47pm: someone cancels a 7:15pm table. On its next
poll the server sees the slot, runs the booking against the user's Resy
account, and gets a confirmation.

**5. The report** — next time the agent is active, `watch_status` returns:

```json
{ "watch_id": "w_8f3ka2", "status": "booked",
  "reservation": { "venue": "Carbone", "date": "2026-11-20",
                   "time": "19:15", "party_size": 2,
                   "token": "…" } }
```

## What it cost

| Step | Charge |
|---|---|
| Search | $0.02 |
| Availability check | $0.03 |
| Watch (armed Tuesday, polled ~3 days) | free |
| **Snipe — confirmed booking** | **$4.99** |
| **Total** | **$5.04** |

If no table had ever opened, the total would have been **$0.05** — the watch
expires silently and costs nothing.

## The drop variant

Same flow, one extra field: if the restaurant releases its next block at a
known moment, pass it as the watch's drop time. Polling tightens to every
2 seconds from 3 minutes before the release until 15 minutes after, and the
booking fires inside the first seconds of the drop — the race a human with a
refresh button loses.
