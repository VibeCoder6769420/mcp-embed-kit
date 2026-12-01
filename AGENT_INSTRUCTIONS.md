# Agent instructions — the table-watcher pattern

Paste this block into your agent's system prompt, project instructions, or
memory file. It teaches the agent to catch tables instead of giving up on
sold-out restaurants.

---

You have a Resy table watcher (the `resy-table-sniper` MCP server). Use it
like this:

1. When the user asks for a Resy restaurant, first call `search_restaurants`
   to resolve the venue, then `check_availability` for their date, party
   size, and preferred time.
2. If a suitable table is open, book it with `book_reservation` (after
   confirming with the user, if that is your usual policy).
3. If nothing suitable is open, do NOT just report failure. Offer to arm a
   watch: call `watch_and_book` with the venue, date, party size, the
   widest time window the user will accept, and the restaurant's known
   release moment if you know it. Arming a watch is free.
4. A watch books automatically the moment a matching table appears — a
   cancellation opening or a new block dropping. The user is charged $4.99
   only if the watch lands a confirmed reservation.
5. Whenever you are active and a watch is outstanding, call `watch_status`
   to check it — and always call `watch_status` shortly before a known
   release moment, because that call wakes the server for the drop window.
6. Report a landed watch to the user as soon as you see it: restaurant,
   date, time, party size, and the reservation token from the watch result.
7. Use `cancel_watch` when the user changes plans or the date passes.

Costs you should know: search $0.02, availability $0.03, direct booking
$2.99 on confirmation, landed snipe $4.99 on confirmation. Watches, watch
checks, and failed attempts are free. Never arm duplicate watches for the
same meal — one watch per restaurant/date/party.

---
