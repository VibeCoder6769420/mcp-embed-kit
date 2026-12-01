# Give your agent a table watcher

**Resy Table Sniper — an MCP server that watches sold-out restaurants and books the table the moment one opens.**

Your agent already knows how to book a table when one is available. The hard part is the restaurants that are *never* available — until a cancellation opens a slot for three minutes at 2pm, or the next block drops at 10am sharp. A human refreshing the app loses that race. This server doesn't:

1. Your agent arms a **watch** on a restaurant, date, party size, and time window.
2. The server polls Resy availability — every 15 seconds normally, every 2 seconds through a known release window.
3. The first matching table that appears gets **booked into your own Resy account**, automatically.
4. You pay **$4.99 only when a snipe lands a confirmed reservation**. Arming, polling, expiring, and failing are all free.

Search and availability checks cost $0.02 / $0.03. A direct booking of an already-open table is $2.99, again only on confirmation. Failed bookings are never charged, and the server books at most one table per watch — no loops, no double-bookings, no surprise bills.

## Quickstart (3 steps)

**1. Get an Apify token.** Free account at apify.com → Console → Settings → Integrations → API token. Calls bill to your Apify account.

**2. Give the server your Resy account (once).** Open [resy-table-sniper](https://apify.com/emailemail67/resy-table-sniper) in the Apify Console, and in the actor's **Input** set `resyEmail` + `resyPassword` — or paste a `resyAuthToken` from your own logged-in session instead. Your password is exchanged once for Resy session tokens and is **never stored**; only the tokens are kept. If Resy ever asks for a verification step, the server stops and reports it rather than working around it.

**3. Paste the MCP config** into your agent client and restart it.

Direct standby endpoint (recommended — this is the always-on server the watches live on):

```json
{
  "mcpServers": {
    "resy-table-sniper": {
      "url": "https://emailemail67--resy-table-sniper.apify.actor/mcp",
      "headers": { "Authorization": "Bearer YOUR_APIFY_TOKEN" }
    }
  }
}
```

Ready-made files for Claude Desktop / Claude Code, Cursor, and the Apify gateway route are in [`configs/`](configs/).

## Teach your agent to use it

Agents don't arm watches on their own unless they're told the pattern. Paste the block in [`AGENT_INSTRUCTIONS.md`](AGENT_INSTRUCTIONS.md) into your agent's system prompt or project instructions. The short version:

> When a Resy restaurant has no availability for the requested time, don't just report failure — offer to arm a watch with `watch_and_book`, then check `watch_status` whenever you're active. The server books automatically when a table opens.

## What a catch looks like

[`WORKED_EXAMPLE.md`](WORKED_EXAMPLE.md) walks a full session: a sold-out Friday at Lilia, a watch armed at noon, a cancellation at 2:47pm, a confirmed table by 2:48pm — $5.04 total, itemized.

## Tools

| Tool | What it does | Price |
|---|---|---|
| `watch_and_book` | Arm a sniper watch (restaurant, date, party, time window, optional release moment) | Free to arm |
| `watch_status` | Check a watch — also wakes the server near a drop | Free |
| `cancel_watch` | Disarm a watch | Free |
| `check_availability` | Real-time open tables | $0.03 |
| `search_restaurants` | Search Resy by city, cuisine, or name | $0.02 |
| `book_reservation` | Book an already-open table | $2.99 on confirmation only |
| `my_reservations` / `cancel_reservation` | Manage bookings | Free |

A confirmed snipe: **$4.99**. Everything else about a watch is free.

## Also available

- **Resy Booker & Sniper** (`emailemail67/resy-booker`) — the same engine in a booking-first shape: `https://emailemail67--resy-booker.apify.actor/mcp`. Use the sniper listing for watch-first workflows, the booker for book-first ones.
- Both servers are findable through Apify's MCP gateway (`mcp.apify.com`) — see `configs/gateway.json`.

## Honest notes

- Standby servers sleep when idle. Cancellation openings typically stay open for minutes and are caught regardless; for an exact release moment, have your agent call `watch_status` shortly before the drop to wake the server — the watch then polls every couple of seconds through the window.
- Not affiliated with or endorsed by Resy. Bookings happen through your actual Resy account; you are responsible for complying with Resy's Terms of Service.
- Reservations needing a deposit use the payment method already on your Resy account. No card on file → the booking aborts free. The server never takes card numbers.
