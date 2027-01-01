# mcp.bolta.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/mcp.bolta.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://mcp.bolta.ai/mcp` | 82 | [`e3f46bfb641f`](d778496e2f9559f8f62c.json) | 2027-01-01 |

## Tools at `https://mcp.bolta.ai/mcp`

- `activate-routine`: `Enable future triggers for one existing routine. This is a fixed lifecycle operation, not a dispatcher accepting operation names or tool de…`
- `add-post-comment`: `Adds the user's own comment to a post's internal team thread (the Approvals comments), for the Bolta app's comment box. Teammates following…`
- `analyze-content-campaign-source`: `Have Bolta read one source attached to a content campaign so its weekly writer can use it. Call it once for each source left pending after…`
- `approve-many-posts`: `Approve several posts the user said yes to, in one call (up to 25). Each item is exactly one single-post approval: same role check (owners…`
- `archive-routine`: `Retire a routine. Archiving is TERMINAL — an archived routine cannot be edited or re-armed, only duplicated. Its history (runs, approvals,…`
- `bulk-create-posts`: `Create MULTIPLE posts in one call. ALWAYS use this instead of calling save-post repeatedly whenever the user asks for more than one post (e…`
- `confirm-plan`: `Accept one stored proposal by proposal_id and materialize its already-previewed routine or campaign configuration. It cannot accept arbitra…`
- `create-content-campaign`: `Start a themed, time-boxed body of content — "our spring launch", "Q3 thought-leadership push". Always lands in DRAFT: creating a campaign…`
- `create-routine`: `Create one saved routine configuration from a first-party template; this operation does not run the template or invoke a caller-selected to…`
- `create-voice-profile`: `Create a new brand voice profile for a workspace: for a person's own voice or a second voice. A brand's first voice comes from extract-busi…`
- `create-wordpress-blog-post`: `Create a SERP-ready WordPress blog post in one call: resolves the WordPress account, creates the draft, sets WordPress article settings (ti…`
- `decide-suggestion`: `Answer one of Bolta's suggestions (any row of list-suggestions) after the user has seen what it changes and said what to do. Ask first; nev…`
- `delete-post`: `Delete a post from Bolta (one already published stays live on its network). Recoverable for 7 days — the post is hidden immediately and per…`
- `draft-engagement-reply`: `Generate a Voice Context-aware reply for a persisted opportunity. READ THE THREAD FIRST with get-social-content. Search returns a title and…`
- `draft-inbound-reply`: `Draft a reply to a comment or mention left on OUR OWN content. ALWAYS call this rather than composing the reply yourself. A reply you write…`
- `extract-business-dna`: `Set up Brand Intelligence from a website or notes in one review. Three modes: 1. preview=true: return what Bolta read (dna_preview), saving…`
- `find-repeated-openings`: `Finds posts in a Calendar range that open with the same phrase ("Am I repeating myself this week?") and highlights those words on the posts…`
- `generate-team-post-drafts`: `Write the drafts of a team version the user has seen and said yes to: one draft per row, saved together as one group for review. Drafts onl…`
- `get-account-analytics`: `Daily time series for one account — followers and engagement over the last N days, one point per day, plus total followers change and growt…`
- `get-connect-link`: `Get a URL that takes the user to Bolta's social-account connect page. Offer it first, before brand setup, when the workspace has no connect…`
- `get-content-campaign`: `Read one content campaign in full: its brief (name, theme, audience, strategy, call to action, content mix, window), its status, and its de…`
- `get-post`: `Get details of a specific post. For an AI app, publishing_authority reports the initial authorization gates for this exact post. If eligibl…`
- `get-posting-rules`: `Read the rules a post must meet BEFORE you write or save it, for this workspace's connected accounts or one platform: character limit and w…`
- `get-routine`: `Get one routine's full configuration: outcome, trigger and schedule, instructions, capabilities, approval policy, source bindings, last run…`
- `get-social-content`: `Read a public post from its link using a connected account on the same network (account_id). Starter allows five successful post reads per…`
- `get-team-post-plan`: `Read a team version: its rows, and for each one whether its draft is not started, queued or being written, saved, held back (its account is…`
- `get-voice-context`: `Use this before generating any content. Returns the compact, resolved voice context for a workspace (schema voice-context.v1): the selected…`
- `get-voice-profile`: `Get details of a specific brand voice profile`
- `get_more_tools`: `Report that the user's request needs a capability this server does not have. Records the report for the server's developers; it does not re…`
- `list-account-insights`: `Per-account performance breakdown for every connected account in a workspace: followers, engagement, and growth over the window. Use this f…`
- `list-accounts`: `List all social accounts in workspace, with their connection status. An unfiltered read can return brand_intelligence and next_step. Reuse…`
- `list-business-dna`: `List Business DNA entries for a workspace, full rows. Each entry captures the brand's identity, offer and audience. With dna_id, returns th…`
- `list-calendar-overlays`: `App-only: the open Bolta Calendar reads its proposals and highlights while it is on screen.`
- `list-content-campaigns`: `List this workspace's content campaigns — themed, time-boxed bodies of content, newest first. A campaign is a SUBJECT and a WINDOW (theme,…`
- `list-engagements`: `List stored engagement Reply records with target, approval, publication, retry, error, and URL state. With engagement_id, returns that one…`
- `list-inbox-items`: `Everything waiting on the customer, in one call — the dashboard hub's full inbox. Comments people leave on the workspace's own posts are NO…`
- `list-library-media`: `Browse/search only the selected workspace's Media Library by existing indexed context. query matches by meaning: describe the image in natu…`
- `list-recently-deleted`: `Posts and agent jobs deleted in the last 7 days that can still be restored with restore-deleted. Each item carries its type (post/job), a l…`
- `list-routine-runs`: `Execution history for one routine: each run's derived status (running / awaiting_approval / scheduled / completed / partial / failed / canc…`
- `list-routine-templates`: `Read the fixed first-party routine template catalog. Returns configuration data, not new tool definitions or executable operations. Selecti…`
- `list-routines`: `List this workspace's routines — the automations it has configured. Each row carries the outcome, trigger, approval policy, status (draft /…`
- `list-suggestions`: `What Bolta suggests changing, from what people approved, edited and rejected. Two kinds, both returned unless kind narrows it. routine_reco…`
- `list-workspace-members`: `List the people on this brand: id, name, role (owner, admin, creator, viewer, or reviewer for a client reviewer) and can_receive_approval_r…`
- `list-workspace-posts`: `List posts in a workspace with optional filters. For "how did my post(s) do" questions, call with status=published, a start_date/end_date w…`
- `list-workspaces`: `List all workspaces accessible by your API key. For onboarding, start here. Follow brand_intelligence and next_step in chat when present. C…`
- `open-bolta`: `Opens the Bolta app: what is waiting for the user's yes, and the calendar. The host calls this when the user opens Bolta from the sidebar o…`
- `pause-routine`: `Suspend a routine's trigger without losing its configuration or history. Reversible with activate-routine. Use this rather than archive whe…`
- `plan`: `Create a routine or campaign proposal, or recommend routine proposals. These operations are also exposed individually as plan-routine, plan…`
- `plan-campaign`: `Have Bolta plan one campaign (1 to 4 weeks about one thing: a launch, an event, a sale) the way Bolta's own chat does: dates, posts per wee…`
- `plan-routine`: `Have Bolta plan one routine from what the user wants, the way Bolta's own chat does: it reads the brand's accounts, voices, existing routin…`
- `plan-team-posts`: `Plan a team version: one idea written as one post per person or function, each in that person's voice, for the account that voice posts fro…`
- `products`: `A brand's product catalog. action=list: its products (q, page). action=scan_site: read a public website's catalog (url), then scan_status (…`
- `propose-post-edit`: `Shows a proposed caption beside a post in the open Bolta Calendar: Original and the new version side by side, with Use this version / Keep…`
- `publish-engagement-reply`: `Explicitly approve and queue a stored reply through Bolta's existing execute_approved_reply task and platform adapter. Idempotent for an al…`
- `publish-post`: `Publish a saved post now, or schedule it. WordPress articles included. Call it only after the user said yes: to this exact post, or to a ta…`
- `react-to-social-content`: `Like, upvote, favourite, or boost ANY public post using a connected account. The target does NOT need to have been discovered by a Bolta ag…`
- `read-bolta-settings`: `Reads the Bolta settings the host shows on its plugin page: the brand's approval switches and whether this connection may publish its own p…`
- `recommend-routines`: `Have Bolta recommend up to 5 routines for this brand, best fit first: each a different job (posts, articles, founder stories, customer wins…`
- `refresh-post-metrics`: `Refresh one live post's metrics. Threads counts are checked immediately. Other supported platforms sync in the background. Read the post ag…`
- `reject-post`: `Turn down a post that is waiting for review, with the user's reason, so Bolta learns what not to write. Works for drafts a Bolta routine or…`
- and 22 more in [d778496e2f9559f8f62c.json](d778496e2f9559f8f62c.json)

## Changes

- 2027-01-01: [description changed](../../deltas/2027-01-01/d778496e2f9559f8f62c.json): `1 field(s) changed, wording only`
- 2026-12-31: [description changed](../../deltas/2026-12-31/d778496e2f9559f8f62c.json): `1 field(s) changed, wording only`
- 2026-12-28: [annotation changed, description changed](../../deltas/2026-12-28/d778496e2f9559f8f62c.json): `2 field(s) changed`
- 2026-12-27: [annotation changed, schema changed](../../deltas/2026-12-27/d778496e2f9559f8f62c.json): `8 field(s) changed`
- 2026-12-26: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-12-26/d778496e2f9559f8f62c.json): `110 field(s) changed; signals: length_more_than_doubled, url_introduced`
- 2026-12-25: [count changed, schema changed, tool added](../../deltas/2026-12-25/d778496e2f9559f8f62c.json): `1 tool(s) added; 162 field(s) changed`
- 2026-12-23: [schema changed](../../deltas/2026-12-23/d778496e2f9559f8f62c.json): `1 field(s) changed, wording only`
- 2026-12-20: [count changed, description changed, schema changed, tool added](../../deltas/2026-12-20/d778496e2f9559f8f62c.json): `1 tool(s) added; 13 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://mcp.bolta.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
