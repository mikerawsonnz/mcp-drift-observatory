# divisi.africa: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/divisi.africa.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://divisi.africa/mcp` | 34 | [`a97d42628934`](e5e7fb4da22c649c0642.json) | 2027-01-01 |

## Tools at `https://divisi.africa/mcp`

- `add_task`: `Add a task to a farm, due on 'due_date' (within a year back or two years ahead), optionally for one crop or batch ('unit', a name or id). I…`
- `add_unit`: `Add something the person grows or keeps, the way the app does, and Divisi schedules its tasks. 'what' is in their words: a crop ("maize"),…`
- `add_zone`: `Add a field, pen, pond or apiary to a farm. A name already used gets a number added. Only farm owners and managers can add one.`
- `ask_agronomist`: `Ask Divisi's agronomists, experts and other farmers by posting the question in Community as the person. It is public and free; answers come…`
- `create_listing`: `Use when the person wants to sell something, sell a crop or batch from their farm, or ask to buy something: it goes on the Market for anyon…`
- `farm_report`: `Use first when the person asks how their farm is doing, what needs them or how the money stands. Per farm: weather and warnings; every crop…`
- `find_crops`: `Crops that suit a place, best first, with when to plant each. Give a town or district name ("Chipata", "Kitale"). The list comes in two sec…`
- `find_events`: `Upcoming field days, trainings and meetups, soonest first: near a town, district (within 'radius_km', at most 200), or online. 'search' mat…`
- `find_experts`: `Verified agronomists, vets and advisers on Divisi, best first: who they are, what they know and where they are. 'crop' keeps those who know…`
- `find_market`: `Where a market is and when it runs. Give a market's 'name' ("Mbare Musika", "Mile 12", "Wakulima"; spelling and the word market do not matt…`
- `identify_problem`: `Which pests or diseases might explain what a farmer sees on a crop: candidates from that crop's Divisi guide, best match first, each with h…`
- `inbox`: `The person's message conversations, newest first, each with who it is with, how many messages are unread and the last message. 'search' mat…`
- `log_work`: `Write work done, money in or out, or both, into the farm records, in the person's words. 'unit' names the crop or batch it was for (its nam…`
- `make_offer`: `Offer to buy from (or sell to) a listing as the person: 'quantity' of its unit at 'price_per_unit' in major units. A buyer chooses how to p…`
- `manage_listing`: `Keep one of the person's listings up to date: 'renew' keeps it on the Market (with 'quantity_available', how many are left now), 'sold' tak…`
- `market_prices`: `The typical price range Divisi has seen for a product near a place, per 'unit' ("kg", "50 kg bag", "crate"), from listings, deals and publi…`
- `move_tasks`: `Move a crop's or batch's tasks that are not done so the first of them falls on 'start_on', keeping the gaps between them: when planting sli…`
- `my_deals`: `The person's Market deals that are still going, as buyer and seller, most recently changed first ('include_finished' adds closed ones): wha…`
- `my_money`: `Use for what the person has, is owed or must pay in Divisi: to spend or withdraw, coming from sales, on its way to their bank or phone, owe…`
- `my_requests`: `The services the person has asked Divisi for and still wants, newest first: waiting, reminders set, and what has reached their area (with w…`
- `plan_season`: `Write the person's own season plan for one crop or batch ('unit', a name or id): the tasks they want and when. Divisi dates each one from p…`
- `read_guide`: `The summary of Divisi's guide to one crop, pest or disease, named in any language: for a crop, its overview, key facts, season stages and t…`
- `read_thread`: `The messages in one of the person's conversations, newest first, 30 a page. Only conversations they are in can be read.`
- `record_sale`: `Use when some of a listing was sold outside Divisi (at the gate, on WhatsApp): what is left on the listing goes down and the money goes int…`
- `request_service`: `Use when the person needs seed, a loan, cover, a tractor, a vet or other help where they farm, or no longer needs it ('drop_request_id'). D…`
- `respond_to_offer`: `Answer an offer the person received: 'accept' (makes a deal), 'decline', or 'counter' with another 'price_per_unit' (and 'quantity', the sa…`
- `review_deal`: `Use to rate the other person on a finished deal ('deal_id', 'stars'), or to answer a rating someone gave the person ('review_id', 'reply',…`
- `rsvp`: `Use to take the person's place at an event, or give it up when they cannot go (the next one waiting gets it). A full event puts them on its…`
- `save_farm`: `Use to add a farm the person owns, or rename, describe or move one. Say where as a town or district: its centre is used until the exact spo…`
- `search_market`: `Find Market listings: produce and inputs for sale ('kind' SALE) or what people want to buy (WANTED), near a town or district (within 'radiu…`
- `send_message`: `Send a text message as the person: into a conversation they are in ('conversation_id'), or to a person ('to_person_id'), which opens or reu…`
- `update_deal`: `Use to move one of the person's deals on. A seller: 'more_time' (once) to deliver a deal paid through Divisi. A buyer: 'problem' ('missing'…`
- `update_task`: `Look after a task: mark it done ('done', with an optional 'note' of what was done and the 'day', today if left out), move it to another 'du…`
- `when_to_plant`: `When to plant one crop at one place: the planting window open now or next, the other seasons in the year, when harvest falls (for a long-te…`

## Changes

- 2027-01-01: [annotation changed, count changed, description changed, field changed, instructions changed, schema changed, tool added, tool removed](../../deltas/2027-01-01/e5e7fb4da22c649c0642.json): `2 tool(s) added; 9 tool(s) removed; server instructions changed; 2891 field(s) changed; signals: length_more_than_doubled`
- 2026-12-30: [count changed, description changed, schema changed, tool removed](../../deltas/2026-12-30/e5e7fb4da22c649c0642.json): `6 tool(s) removed; 76 field(s) changed; signals: length_more_than_doubled`
- 2026-12-26: [description changed, instructions changed, schema changed](../../deltas/2026-12-26/e5e7fb4da22c649c0642.json): `server instructions changed; 95 field(s) changed`
- 2026-12-16: [schema changed](../../deltas/2026-12-16/e5e7fb4da22c649c0642.json): `2 field(s) changed; signals: length_more_than_doubled`
- 2026-12-12: [description changed](../../deltas/2026-12-12/e5e7fb4da22c649c0642.json): `1 field(s) changed, wording only`
- 2026-12-10: [description changed, schema changed](../../deltas/2026-12-10/e5e7fb4da22c649c0642.json): `9 field(s) changed, wording only`
- 2026-12-07: [annotation changed, description changed, schema changed, tool added, tool removed](../../deltas/2026-12-07/e5e7fb4da22c649c0642.json): `1 tool(s) added; 1 tool(s) removed; 55 field(s) changed`
- 2026-12-01: [annotation changed, description changed, schema changed](../../deltas/2026-12-01/e5e7fb4da22c649c0642.json): `383 field(s) changed; signals: imperative_language_introduced, length_more_than_doubled` **(notable)**

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://divisi.africa/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
