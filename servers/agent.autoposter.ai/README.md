# agent.autoposter.ai: declared MCP tools

Observed by the [MCP Drift Observatory](../../README.md). We record what this server **declared** (tool names, descriptions, schemas), byte-exactly, and when that changed. Declarations, not behaviour.

**Follow changes to this server:** [Atom feed](https://github.com/mikerawsonnz/mcp-drift-observatory/commits/main/servers/agent.autoposter.ai.atom): one entry each time its declared tools change, nothing otherwise.

| Endpoint | Tools | Hash | Declared since |
|---|---|---|---|
| `https://agent.autoposter.ai/mcp` | 44 | [`89f61850e660`](b4c1ac88f1fe4ef8d46e.json) | 2026-12-18 |

## Tools at `https://agent.autoposter.ai/mcp`

- `autoposter_competitors`: `Use this when the user wants to track or compare competitor accounts on Instagram, Facebook or X. list shows tracked competitors with their…`
- `autoposter_contacts`: `Use this when the user asks about the people who comment on or message their accounts: find someone by name or handle, read their history (…`
- `autoposter_create_ad_video`: `Use this to make a video ad for a product. Two steps: step scripts (5 credits) writes 3 ad scripts from a product URL or description and li…`
- `autoposter_create_flow`: `Use this when the user wants posts made and published for them automatically every day for 30 days (e.g. "post about my bakery every day").…`
- `autoposter_create_story_video`: `Use this to make a narrated, illustrated story video. Two steps: step script (5 credits) writes the story from a premise; show it to the us…`
- `autoposter_create_upload_link`: `Creates a short-lived link where the user can upload images from their device into the Auto Poster media library. Use this when the user wa…`
- `autoposter_delete_flow`: `Use this to stop and remove a flow for good. Posts it already made stay.`
- `autoposter_delete_post`: `Deletes or cancels a draft, scheduled, or pending post by ID.`
- `autoposter_draft_comment_replies`: `Use this when the user wants AI reply suggestions written in their brand voice and knowledge base, for up to 10 comments. Costs 1 credit pe…`
- `autoposter_draft_post`: `Creates a draft post for human review. If API key lacks direct publish, post is saved as pending_approval and notifications are sent to wor…`
- `autoposter_edit_video`: `Use this on a library video: subtitles burns animated captions (5 credits/min), dub translates the speech into another language (90/min), v…`
- `autoposter_generate_image`: `Use this to make an image for a post: generate from a prompt (15 credits), edit a library image with instructions (75), upscale (5), remove…`
- `autoposter_generate_video`: `Use this to make a short AI video: text_to_video from a prompt (optionally starting from a library image), or avatar, a talking presenter f…`
- `autoposter_get_account_insights`: `Use this when the user asks how their social media is doing overall: workspace totals (followers, reach, engagement) for a date range and t…`
- `autoposter_get_analytics`: `Reads performance analytics. level 'posts' (default) returns per-post metrics (impressions, views, likes, comments, shares, saves, clicks;…`
- `autoposter_get_automations`: `Use this to see the user's inbox automations: comment-to-DM rules (keyword in a comment sends a DM), the DM assistant mode per account, AI…`
- `autoposter_get_conversation`: `Use this to read one DM thread (last 50 messages). Marks it read.`
- `autoposter_get_generation`: `Use this to check an AI job started by another autoposter tool. When it is completed, the result is saved to the media library and its medi…`
- `autoposter_get_media_upload_url`: `Only for clients that can perform an HTTP PUT or multipart POST (not chat-only clients such as Gemini): if you cannot make that request you…`
- `autoposter_get_post`: `Retrieves a single post by ID including its state (drafts, pending_approval, queued, posted) and live link receipts.`
- `autoposter_get_post_status`: `Checks delivery status of a post and returns live platform links/receipts once published.`
- `autoposter_get_rules`: `Returns platform publishing constraints including character limits, media format requirements, and guidelines.`
- `autoposter_get_time_slots`: `Use this to see an account's weekly posting times and its next free slot. Flows and queue posts use these times.`
- `autoposter_link_in_bio`: `Use this to read or edit the user's link-in-bio page (bio.autoposter.ai): action get returns the page, its links and click stats; add_link,…`
- `autoposter_list_accounts`: `Lists all connected social media accounts (LinkedIn, X (Twitter), Instagram, TikTok, YouTube, Threads, Bluesky, Pinterest, Facebook, Telegr…`
- `autoposter_list_comments`: `Use this when the user asks about comments or reviews on their posts (new comments, unanswered ones, spam, AI reply drafts). Returns the ne…`
- `autoposter_list_conversations`: `Use this when the user asks about direct messages (Instagram, Facebook, WhatsApp, Telegram, X). Newest first; canReply says if the reply wi…`
- `autoposter_list_flows`: `Use this when the user asks what is posting automatically for them. Lists autoposting flows with status, posts made and end date.`
- `autoposter_list_media`: `Lists media files (images and videos) stored in the workspace media library with public CDN URLs.`
- `autoposter_list_posts`: `Lists posts in the workspace. Supports filtering by state ('drafts', 'scheduled', 'queued', 'posted', 'failed', 'pending_approval'), captio…`
- `autoposter_make_shorts`: `Use this to cut a long library video (podcast, webinar, vlog) into vertical short clips with captions, ready for Reels, TikTok and Shorts.…`
- `autoposter_moderate_comments`: `Use this to hide, unhide, delete, mark read/unread, send an AI draft reply (approve_draft) or discard a draft, for up to 50 comments. Hide/…`
- `autoposter_plan_week`: `Use this when the user wants a week of posts like one example post. Starts a one-week plan per account: AI writes 7 posts that follow the c…`
- `autoposter_publish_draft`: `Approves and immediately publishes an existing draft or pending post. Requires an API key with direct publish permission.`
- `autoposter_reply_comment`: `Use this when the user wants to answer one comment or review publicly. Posts the reply on the platform right away. Show the reply to the us…`
- `autoposter_review_posts`: `Use this to see posts waiting for approval (from AI flows, plan-my-week, teammates or the assistant) and approve or decline them. action li…`
- `autoposter_schedule_post`: `Schedules a post for a future date/time. Automatically converts local time using workspace/user timezone into UTC. Accepts mediaUrls (publi…`
- `autoposter_send_dm`: `Use this to reply in an existing DM thread. Only works while the platform's reply window is open (canReply). On X each message costs 18 cre…`
- `autoposter_set_automation`: `Use this to change one automation at a time. target dm_rule: add, update, remove, enable or disable a comment-to-DM rule (Facebook and Inst…`
- `autoposter_set_time_slots`: `Use this to replace an account's weekly posting times. Times are HH:MM in the workspace timezone. Replaces all slots on the days given; oth…`
- `autoposter_update_flow`: `Use this to change, pause, resume or restart a flow. status: paused or active. restart: true starts an expired, completed or stopped flow f…`
- `autoposter_update_post`: `Edits an existing draft, scheduled, pending_approval or declined post in place: text, title, visibility, media, first comment / thread, or…`
- `autoposter_upload_media`: `Uploads an image or video to Auto Poster media library. Accepts a file object supplied by the client, a public image or video URL, a data U…`
- `get_profile`: `Return the profile represented by this request's authenticated credentials. The opaque id is unique within this app and remains unchanged a…`

## Changes

- 2026-12-18: [count changed, field changed, instructions changed, tool added](../../deltas/2026-12-18/b4c1ac88f1fe4ef8d46e.json): `28 tool(s) added; server instructions changed; 120 field(s) changed`
- 2026-12-14: [description changed](../../deltas/2026-12-14/b4c1ac88f1fe4ef8d46e.json): `1 field(s) changed, wording only`
- 2026-12-13: [description changed, schema changed](../../deltas/2026-12-13/b4c1ac88f1fe4ef8d46e.json): `15 field(s) changed`
- 2026-12-08: [schema changed](../../deltas/2026-12-08/b4c1ac88f1fe4ef8d46e.json): `21 field(s) changed`
- 2026-11-13: [annotation changed, description changed](../../deltas/2026-11-13/b4c1ac88f1fe4ef8d46e.json): `2 field(s) changed`
- 2026-11-07: [count changed, schema changed, tool added](../../deltas/2026-11-07/b4c1ac88f1fe4ef8d46e.json): `2 tool(s) added; 24 field(s) changed`
- 2026-11-05: [annotation changed, description changed, field changed, schema changed](../../deltas/2026-11-05/b4c1ac88f1fe4ef8d46e.json): `10 field(s) changed`
- 2026-10-30: [schema changed](../../deltas/2026-10-30/b4c1ac88f1fe4ef8d46e.json): `2 field(s) changed`
- 2026-10-10: [schema changed](../../deltas/2026-10-10/b4c1ac88f1fe4ef8d46e.json): `18 field(s) changed`
- 2026-10-09: [count changed, description changed, schema changed, tool added](../../deltas/2026-10-09/b4c1ac88f1fe4ef8d46e.json): `1 tool(s) added; 4 field(s) changed`

## Check it from your agent

Free, no key, over MCP (`https://drift.getvda.ai/mcp`) or A2A (`https://drift.getvda.ai/a2a/`): call `drift_check` with

```json
{"action": "check", "url": "https://agent.autoposter.ai/mcp"}
```

It answers whether the declaration changed, when, and the Witness seal of our observation. Every crawl's changes across all servers: [the observatory's feed on the RSS-A board](https://hub.rssa.getvda.ai/network/@getvda-mcp-drift-observa-e131.atom?via=drift-page).

_Not affiliated with this server. Generated from the archive's own data._
